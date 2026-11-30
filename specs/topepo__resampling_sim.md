# topepo/resampling_sim — Reimplementation Specification

- **Rank**: 28
- **Repository**: `topepo/resampling_sim`
- **URL**: https://github.com/topepo/resampling_sim
- **Commit / Snapshot**: `e995731a413960ff2fe17ba6686fae990c3b5e3b` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`topepo/resampling_sim` is an offline Monte Carlo simulation benchmark written in R (MIT license, `LICENSE`) that empirically quantifies the statistical bias and precision (variance) of resampling performance estimators relative to near-exact generalization performance (`README.md`).

Core capabilities implemented in the repository:
- Generates synthetic nonlinear binary classification datasets per random seed (`SEED`) from a fixed quadratic logistic regression data-generating process (`f`), pairing a 200-row training set (`sim_tr`) with a 50-row test set (`sim_te`) and a 1,000,000-row ground-truth reference set (`sim_big`).
- Evaluates two contrasting classifier regimes: a high-variance interpolating 1-nearest-neighbor model (`new_knn_template.R`) and a smooth natural-spline logistic regression model (`new_logistic_template.R`).
- Sweeps repeated stratified V-fold cross-validation, bootstrap estimators (`standard`, `632`, and `632+` plus randomized no-information baselines), stratified Monte Carlo cross-validation, and validation splits across four classification metrics (`brier_class`, `roc_auc`, `accuracy`, `kap`).
- Materializes standalone per-seed simulation scripts via template substitution (`make_files.R`) and aggregates saved binary results (`summaries.R`) into consolidated output (`resampling_var_bias.RData`).

Explicit non-goals: this repository is not an installable R package, web service, interactive dashboard, or general-purpose resampling library; it contains no HTTP server, database, or packaged test suite.

## 2. Tech Stack, Runtime, and Dependencies

- **Primary Runtime**: R (requires `dplyr >= 1.1.0` for the `.by` argument in `summarize()`, and POSIX `fork()` support for `doMC` on Linux and macOS).
- **Project Metadata**: RStudio project wrapper (`resampling_sim.Rproj`); repository telemetry reports 1,005 R files (5,355,232 bytes) and 1 Shell script (38,414 bytes) across 8,011 total files (132,336 KB), with no package manifest or lockfile committed.
- **Bootstrap Estimator Contract**: `new_knn_template.R` and `new_logistic_template.R` invoke `attr(tmp_rs, "estimator") <- "632+"`, `collect_metrics(tmp_boot, estimator = ...)` with `"standard"`, `"632"`, and `"632+"`, and `.estimator == "randomized"` rows inside `.metrics`. Reimplementing on standard CRAN `tune` requires either a development build of `tune` and `rsample` implementing those extensions or a custom estimator layer (specified in Section 7).

| Dependency | Import Mechanism | Role in Simulation |
|---|---|---|
| `tidymodels` | `library(tidymodels)` | Loads core modeling stack: `recipes`, `parsnip`, `workflows`, `rsample`, `tune`, `yardstick`, `dplyr`, `tidyr`, `rlang`, `modeldata`, and `tidymodels_prefer()` |
| `modeldata` | `modeldata::sim_logistic()` | Generates synthetic binary classification data from R formula expression `f` |
| `kknn` | Implicit `parsnip` engine | Default backend for `nearest_neighbor(neighbors = 1, weight_func = "triangular")` |
| `splines2` | Implicit `recipes` backend | Computes natural cubic spline basis for `step_spline_natural(A, B, deg_free = 4)` |
| `doMC` | `library(doMC)` | Registers fork-based multicore `foreach` parallel backend (`registerDoMC()`) |
| `parallel` | `parallel::detectCores()` | Detects logical CPU count for worker registration |
| `foreach` | `require(foreach)` | Parallel outer replicate loop (`%dopar%`) in `template.R` and internal `tune` execution |
| `glue` | `library(glue)` | Interpolates zero-padded `chr_seed` into per-stage RData output filenames |
| `sessioninfo` | `library(sessioninfo)` | Loaded by templates to support runtime environment logging |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a three-stage batch pipeline: **template generation** (`make_files.R`), **embarrassingly parallel per-seed execution** (instantiated seed scripts such as `files/sim_knn_1.R` through `files/sim_knn_340.R`), and **fault-tolerant aggregation** (`summaries.R` feeding `resampling_var_bias.RData`). Each per-seed script operates independently on local disk with stage-level RData checkpointing, eliminating inter-process coordination between seeds while exploiting node-local multicore parallelism via `doMC`.

Two generations of simulation templates coexist in the repository root:
1. **Earlier Brier-only design (`template.R`)**: evaluates only `brier_class` on `lr_spline_wflow`, saves resample predictions (`save_pred = TRUE`) to compute the `.632+` no-information rate manually, and parallelizes across `times = 10` outer resampling replicates via `foreach %dopar%`.
2. **Current multi-metric design (`new_knn_template.R`, `new_logistic_template.R`)**: evaluates four metrics (`brier_class`, `roc_auc`, `accuracy`, `kap`), delegates `.632`, `.632+`, and randomized baselines directly to `fit_resamples()` and `collect_metrics()`, writes one RData checkpoint per resampling family, and scales across seeds `1` through `1000`.

| Repository Path | Component Role | Key Responsibilities and Exports |
|---|---|---|
| `make_files.R` | Script generator | Defines `function(x, template)` (line 13) to substitute `SEED` and write per-seed R scripts |
| `new_knn_template.R` | Active kNN template | Parameterized (`SEED`) simulation pipeline for normalized 1-NN classification |
| `new_logistic_template.R` | Active logistic template | Parameterized (`SEED`) simulation pipeline for 4-df natural-spline logistic regression |
| `template.R` | Legacy Brier template | Defines replicate runner `function(rs, times = 10)` (line 56) and `measure_brier` (`function(i, rs, wflow)`, line 76) |
| `files/sim_knn_1.R`, `files/sim_knn_103.R` .. `files/sim_knn_340.R` | Materialized seed scripts | 130 indexed kNN scripts in `referenced_paths` (part of 1,000 generated seed scripts matching `1:1000`) with literal integer seeds substituted |
| `summaries.R` | Result aggregator | Defines `function(x, nm = NULL)` (line 23) to load RData files safely and extract target tibbles |
| `resampling_var_bias.RData` | Consolidated output | Top-level persisted RData archive holding aggregated resampling bias and variance results |
| `resampling_sim.Rproj` | IDE configuration | RStudio project definition file |
| `README.md`, `LICENSE`, `.gitignore` | Repository metadata | Project description, MIT license text, and git ignore rules |

## 4. Entry Points and Execution Flow

All entry points are top-level R scripts invoked directly from the command line or an interactive R session; there is no daemon, router, or CLI argument parser.

### Primary Entry Points
1. **Batch script generation (`make_files.R`)**: Reads a template (`new_knn_template.R`, `new_logistic_template.R`, or `template.R`) into a character vector and maps `function(x, template)` across a grid of seed and target path pairs (`x$seed`, `x$file`).
2. **Per-seed simulation execution (`files/sim_knn_1.R`, `files/sim_knn_103.R`, and sibling materialized scripts)**: Self-contained worker scripts with hardcoded integer seeds. Each script initializes parallel workers, draws synthetic datasets, fits full-data holdout baselines, runs all resampling sweeps, and writes RData checkpoints into the current working directory.
3. **Post-simulation aggregation (`summaries.R`)**: Iterates over completed RData output files using `function(x, nm = NULL)` to load objects into an isolated function frame and bind them into summary datasets such as `resampling_var_bias.RData`.

### End-to-End Call Flow
```text
make_files.R :: function(x, template)
  └─ gsub("SEED", x$seed, template) -> cat(..., file = x$file)
       └─ writes per-seed script (e.g., files/sim_knn_1.R)

Per-seed script (from new_knn_template.R or new_logistic_template.R)
  1. library(tidymodels, doMC, sessioninfo, glue) -> tidymodels_prefer()
  2. registerDoMC(cores = parallel::detectCores(logical = TRUE))
  3. set.seed(SEED) -> format chr_seed ("0001".."1000") -> set.seed(SEED + 1)
  4. sim_tr(200) -> sim_new(1000) -> sim_te(50) -> sim_big(10^6)
  5. fit(wflow, sim_tr) -> augment(sim_te, sim_big) -> cls_met() -> save holdout
  6. V-fold loop (10 reps x 4 folds) -> fit_resamples() -> save rs_v_fold
  7. Bootstrap loop (10 B sizes, apparent=TRUE, attr="632+") -> save rs_boot, rs_boot_permute
  8. MC-CV loop (10 B sizes x 5 retain_pct) -> fit_resamples() -> save rs_mc_cv
  9. Validation loop (5 retain_pct) -> accumulate rs_val

summaries.R :: function(x, nm = NULL)
  └─ load(x) in local env -> discover ^rs_ or use nm -> try(get(nm)) -> bind_rows
       └─ persists aggregated metrics (resampling_var_bias.RData)
```

## 5. Core Data Models, Schemas, and State

### Synthetic Dataset Schema
Every call to `modeldata::sim_logistic(num_samples, f)` produces a `tibble` with three columns:
- `A` (`double`): standard normal predictor drawn independently.
- `B` (`double`): standard normal predictor drawn independently.
- `class` (`factor`, 2 levels: `"one"`, `"two"`): binary outcome sampled from logistic probabilities induced by `f`, with `"one"` as the positive event class. Augmented prediction frames append `.pred_class` (`factor`), `.pred_one` (`double`), and `.pred_two` (`double`).

### Persisted Result Schemas
Each simulation script writes four distinct RData checkpoints (plus validation-set output). Column names and types are determined by `yardstick::metric_set()`, `tune::collect_metrics()`, and explicit `dplyr::mutate()` additions:

| Object Name | Rows per Seed | Exact Columns and Types | Semantic Invariants |
|---|---|---|---|
| `test_res` | 4 | `.metric` (chr), `.estimator` (chr), `.estimate` (dbl), `method` (chr), `n` (dbl), `std_err` (dbl), `seed` (int), `model` (chr) | `method == "Test Set"`, `n == 1`, `std_err == NA_real_`, evaluated on 50-row `sim_te` |
| `big_res` | 4 | Same 8 columns as `test_res` | `method == "Large Sample"`, `n == 1`, `std_err == NA_real_`, ground truth on 1,000,000-row `sim_big` |
| `rs_v_fold` | 160 | `.metric` (chr), `.estimator` (chr), `mean` (dbl), `n` (int), `std_err` (dbl), `.config` (chr), `repeats` (int), `folds` (dbl), `estimator` (chr), `seed` (int), `model` (chr) | 10 `repeats` (`1..10`) by 4 `folds` (`5, 10, 15, 20`) by 4 metrics; `estimator == "standard"` |
| `rs_boot` | 120 | `.metric` (chr), `.estimator` (chr), `mean` (dbl), `n` (int), `std_err` (dbl), `.config` (chr), `times` (dbl), `seed` (int), `model` (chr) | 10 `times` (`10..100` step 10) by 3 bootstrap estimators (`standard`, `632`, `632+`) by 4 metrics |
| `rs_boot_permute` | 40 | `.metric` (chr), `randomized` (dbl), `times` (dbl), `seed` (int), `model` (chr) | Mean of `.estimate` grouped by `.metric` where `.estimator == "randomized"` |
| `rs_mc_cv` | 200 | `.metric` (chr), `.estimator` (chr), `mean` (dbl), `n` (int), `std_err` (dbl), `.config` (chr), `retain` (dbl), `times` (dbl), `estimator` (chr), `seed` (int), `model` (chr) | 10 `times` (`10..100` step 10) by 5 `retain` (`0.5..0.9`) by 4 metrics; `estimator == "standard"` |
| `rs_val` | 20 (5 splits x 4 metrics) | Initialized to `NULL`, iterated across `retain_pct` (`0.5..0.9`) | Single-split validation counterpart to `rs_mc_cv` |
| `res` (`template.R`) | `times * resamples` | `.metric` (`"brier_class"`), `.estimator`, `.estimate`, `id`, `replicate` (zero-padded chr), `large_est` (`big_res$brier`), `seed` (`chr_seed`) | Unaggregated (`summarize = FALSE`) per-resample Brier scores across `times = 10` replicates |

### Checkpoint Naming and State Invariants
```r
# Exact RData persistence expressions in new_knn_template.R (model = "knn")
# and new_logistic_template.R (model = "logistic")
save(test_res, big_res, file = file.path(glue("holdout_knn_{chr_seed}.RData")))
save(rs_v_fold, file = file.path(glue("v_fold_knn_{chr_seed}.RData")))
save(rs_boot, rs_boot_permute, file = file.path(glue("boot_knn_{chr_seed}.RData")))
save(rs_mc_cv, file = file.path(glue("mc_cv_knn_{chr_seed}.RData")))

save(test_res, big_res, file = file.path(glue("holdout_logistic_{chr_seed}.RData")))
save(rs_v_fold, file = file.path(glue("v_fold_logistic_{chr_seed}.RData")))
save(rs_boot, rs_boot_permute, file = file.path(glue("boot_logistic_{chr_seed}.RData")))
save(rs_mc_cv, file = file.path(glue("mc_cv_logistic_{chr_seed}.RData")))
```
Key invariants:
- **Zero-padded seed key**: `chr_seed <- gsub(" ", "0", format(1:1000)[SEED])` guarantees lexicographically sortable 4-character identifiers (`"0001"` through `"1000"`).
- **PRNG stream ordering**: `set.seed(SEED + 1)` governs four consecutive calls (`sim_tr`, `sim_new`, `sim_te`, `sim_big`). Although `sim_new` (1,000 rows) is not fitted or scored in the active templates, omitting its generation shifts PRNG state and alters `sim_te`, `sim_big`, and all downstream splits.
- **Schema asymmetry**: Holdout tibbles (`test_res`, `big_res`) carry point estimate column `.estimate`, whereas resampled tibbles (`rs_v_fold`, `rs_boot`, `rs_mc_cv`) carry aggregated column `mean`; downstream aggregation in `summaries.R` must align `.estimate` and `mean` when computing bias (`mean - big_est`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository exposes no HTTP endpoints, RPC APIs, sockets, or network protocols. All interfaces consist of CLI R script executions, internal R function signatures, and RData binary file contracts.

### CLI Invocation Interface

| Command Pattern | Working Directory Expectation | Inputs | Outputs and Exit Status |
|---|---|---|---|
| `Rscript make_files.R` | Repository root | Template files (`new_knn_template.R`, `new_logistic_template.R`, or `template.R`) | Writes materialized seed scripts (e.g., `files/sim_knn_1.R`); exits `0` on success, non-zero on write error |
| `Rscript files/sim_knn_1.R` | Desired output directory (or root) | None (all constants and seed baked into script) | Writes holdout, V-fold, bootstrap, MC-CV, and validation RData files into `getwd()`; exits `0` on completion |
| `Rscript summaries.R` | Directory containing per-seed RData files | Saved RData checkpoint files | Loads, binds, and summarizes metrics (ultimately producing `resampling_var_bias.RData`); exits `0` on success |

### Internal Function Contracts

| Source File & Line | Signature | Arguments & Preconditions | Return Value & Side Effects |
|---|---|---|---|
| `make_files.R` (line 13) | `function(x, template)` | `x`: named list or 1-row data frame with `x$seed` and `x$file`; `template`: character vector of template lines | Replaces all literal `"SEED"` substrings via `gsub`, writes newline-delimited file to `x$file`, returns `invisible(NULL)` |
| `summaries.R` (line 23) | `function(x, nm = NULL)` | `x`: file path to an RData archive; `nm`: optional single character object name | Loads `x` into local frame; if `is.null(nm)`, runs `ls(pattern = "^rs_")`; returns `get(nm)` or `NULL` on `try-error` |
| `template.R` (line 56) | `function(rs, times = 10)` | `rs`: unevaluated R call producing an `rset` object (captured via `match.call()$rs`); `times`: positive integer replicate count | Sets seed `SEED + 2`, dispatches `1:times` parallel calls to `measure_brier(i, cl, lr_spline_wflow)` via `foreach %dopar%`, attaches `large_est`, `seed`, and zero-padded `replicate` |
| `template.R` (line 76) | `measure_brier` (`function(i, rs, wflow)`) | `i`: integer replicate index; `rs`: captured call expression; `wflow`: fitted-ready `workflow` | Evaluates `rlang::eval_tidy(rs)`, executes `fit_resamples()` for `brier_class` with `save_pred = TRUE`, collects unaggregated metrics with `replicate = i`, and computes `.632+` no-information rate |

### Serialization Protocol
All intermediate and final data exchange uses R's native `save()` and `load()` binary RData format (compressed by default in R), addressed via `file.path(glue(...))` relative to the process working directory. No JSON, CSV, Parquet, or IPC wire formats are used.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Synthetic Data-Generating Process (DGP)
Both model templates share an identical nonlinear binary logistic DGP:
- Predictors $A, B \sim \mathcal{N}(0, 1)$ independently.
- Linear predictor expression: `f <- expr(-1 - 4 * A - 2 * B - 0.2 * A^2 + 1 * B^2)`.
- Event probability: $p(A, B) = \text{logit}^{-1}(-1 - 4A - 2B - 0.2A^2 + B^2)$, yielding `class` $\in \{\text{"one"}, \text{"two"}\}$.
- Four independent samples are drawn sequentially after `set.seed(SEED + 1)`: `sim_tr` (200), `sim_new` (1,000), `sim_te` (50), `sim_big` (1,000,000).

### 2. Model Specifications and Leakage Control
Preprocessing steps are encapsulated inside `workflows::workflow()` so parameter estimation (means, standard deviations, spline knot locations and basis transformations) is refit strictly on each resample's analysis split:
- **kNN pipeline (`new_knn_template.R`)**: `recipe(class ~ A + B, data = sim_tr) %>% step_normalize(A, B)` paired with `nearest_neighbor(neighbors = 1, weight_func = "triangular") %>% set_mode("classification")`. Note that variable names (`knn_spline_rec`, `knn_spline_wflow`) retain `_spline_` by template inheritance even though no spline step is applied. With $k = 1$, training observations match themselves at zero distance, producing extreme overfitting (near-zero apparent error) that stresses bootstrap bias correction.
- **Logistic spline pipeline (`new_logistic_template.R`)**: `recipe(class ~ A + B, data = sim_tr) %>% step_spline_natural(A, B, deg_free = 4)` paired with `logistic_reg()` (default `glm` engine). Four natural spline degrees of freedom per predictor closely approximate the true quadratic surface with low variance.

### 3. Classification Metric Evaluation
`cls_met <- metric_set(brier_class, roc_auc, accuracy, kap)` evaluates probability calibration (`brier_class`, minimized), rank discrimination (`roc_auc`, maximized), hard classification accuracy (`accuracy`, maximized), and chance-corrected agreement (`kap`, maximized). Holdout ground truth fits once on `sim_tr` and predicts on `sim_te` and `sim_big` via `augment()`.

### 4. Resampling Sweeps and Bootstrap `.632` and `.632+` Logic
Each seed script executes four resampling families sequentially on `sim_tr`:
1. **Repeated Stratified V-Fold CV**: nested loop over `reps` $\in \{1..10\}$ and `v_val` $\in \{5, 10, 15, 20\}$ calling `vfold_cv(sim_tr, repeats = reps, v = v_val, strata = class)` (40 configurations, 2,750 model fits per seed).
2. **Bootstrapping (`standard`, `632`, `632+`)**: loop over `B` $\in \{10, 20, \dots, 100\}$ calling `bootstraps(sim_tr, times = iters, apparent = TRUE)` (unstratified; 10 configurations, 560 model fits including apparent splits). For each `iters`:
   - `standard`: out-of-bag (OOB) mean metric $\widehat{M}_{\text{oob}}$ across the `iters` bootstrap resamples (excluding the apparent split).
   - `632`: Efron's fixed convex combination of apparent metric $M_{\text{app}}$ (fit and scored on full `sim_tr`) and OOB metric:
     $$\widehat{M}_{632} = 0.368 \cdot M_{\text{app}} + 0.632 \cdot \widehat{M}_{\text{oob}}$$
   - `632+`: Efron and Tibshirani's adaptive overfitting-adjusted combination using the no-information rate $\hat{\gamma}$ (estimated via randomized outcome-prediction pairings, recorded per metric in `rs_boot_permute`):
     - For loss metrics (`brier_class`, lower is better): relative overfitting rate $\hat{R} = (\widehat{M}_{\text{oob}} - M_{\text{app}}) \text{ divided by } (\hat{\gamma} - M_{\text{app}})$, truncated to $[0, 1]$ (setting $\hat{R} = 0$ when $\widehat{M}_{\text{oob}} \le M_{\text{app}}$ or $\hat{\gamma} \le M_{\text{app}}$, and capping $\widehat{M}_{\text{oob}}'$ at $\hat{\gamma}$ when $\widehat{M}_{\text{oob}} > \hat{\gamma}$).
     - For maximization metrics (`roc_auc`, `accuracy`, `kap`, higher is better): signs invert identically so $\hat{R} = (M_{\text{app}} - \widehat{M}_{\text{oob}}) \text{ divided by } (M_{\text{app}} - \hat{\gamma})$, clamped to $[0, 1]$.
     - Weight $\hat{w} = 0.632 \text{ divided by } (1 - 0.368 \cdot \hat{R}) \in [0.632, 1.0]$, yielding $\widehat{M}_{632+} = (1 - \hat{w}) \cdot M_{\text{app}} + \hat{w} \cdot \widehat{M}_{\text{oob}}'$.
3. **Stratified Monte Carlo CV**: nested loop over `iters` $\in \{10, 20, \dots, 100\}$ and `pct` $\in \{0.5, 0.6, 0.7, 0.8, 0.9\}$ calling `mc_cv(sim_tr, times = iters, prop = pct, strata = class)` (50 configurations, 2,750 model fits per seed).
4. **Validation Set**: initializes `rs_val <- NULL` and iterates `for (pct in retain_pct)` (`0.5` through `0.9`) to evaluate single stratified validation splits (matching the 1-split boundary case of Monte Carlo CV).

### 5. Per-Seed Execution Pseudocode
```r
run_seed <- function(SEED, model_type) {
  registerDoMC(cores = parallel::detectCores(logical = TRUE))
  chr_seed <- gsub(" ", "0", format(1:1000)[SEED])
  set.seed(SEED + 1)
  sim_tr <- sim_logistic(200, f); sim_new <- sim_logistic(1000, f)
  sim_te <- sim_logistic(50, f);  sim_big <- sim_logistic(10^6, f)
  wflow <- build_workflow(model_type, sim_tr)
  full_fit <- fit(wflow, sim_tr)
  save_holdout(full_fit, sim_te, sim_big, SEED, model_type, chr_seed)
  for (reps in 1:10) for (v in c(5, 10, 15, 20))
    append_vfold(wflow, vfold_cv(sim_tr, repeats = reps, v = v, strata = class))
  save_vfold(chr_seed, model_type)
  for (iters in (1:10) * 10) {
    rs <- bootstraps(sim_tr, times = iters, apparent = TRUE)
    attr(rs, "estimator") <- "632+"
    collect_boot_all_three_and_randomized(wflow, rs, iters)
  }
  save_boot(chr_seed, model_type)
  for (iters in (1:10) * 10) for (pct in c(0.5, 0.6, 0.7, 0.8, 0.9))
    append_mccv(wflow, mc_cv(sim_tr, times = iters, prop = pct, strata = class))
  save_mccv(chr_seed, model_type)
}
```

### 6. Concurrency and Parallelism Rules
- Active templates construct each `rset` sequentially on the parent process (preserving deterministic PRNG split assignments) and rely on `tune::fit_resamples()` dispatching fold fits over `doMC` fork workers.
- Legacy `template.R` invokes `foreach(i = 1:times, .combine = dplyr::bind_rows) %dopar% measure_brier(...)` while also passing `control_resamples(allow_par = TRUE, save_pred = TRUE)`, enabling outer-loop replicate parallelism and inner-loop resample parallelism simultaneously.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters
No environment variables or external configuration files are read; all parameters are compile-time template constants:

| Parameter | Value in Templates | Controlling File(s) | Effect |
|---|---|---|---|
| `SEED` | Integer `1` through `1000` | `make_files.R`, `new_knn_template.R`, `new_logistic_template.R`, `template.R` | Seeds PRNG (`SEED`, `SEED + 1`, `SEED + 2`) and derives 4-digit `chr_seed` |
| `cores` | `parallel::detectCores(logical = TRUE)` | `new_knn_template.R`, `new_logistic_template.R` | Registers all logical host threads with `doMC` |
| Sample sizes | `200`, `1000`, `50`, `10^6` | `new_knn_template.R`, `new_logistic_template.R` | Row counts for `sim_tr`, `sim_new`, `sim_te`, `sim_big` |
| V-fold grid | `reps = 1:10`, `v_val = c(5, 10, 15, 20)` | `new_knn_template.R`, `new_logistic_template.R` | 40 repeated stratified CV configurations |
| Bootstrap & MC-CV sizes | `B = (1:10) * 10`, `retain_pct = c(0.5, 0.6, 0.7, 0.8, 0.9)` | `new_knn_template.R`, `new_logistic_template.R` | 10 bootstrap sizes and 50 MC-CV configurations |
| Model hyperparameters | kNN: `neighbors = 1`, `weight_func = "triangular"`; Logistic: `deg_free = 4` | `new_knn_template.R`, `new_logistic_template.R` | Fixes model bias-variance contrast |
| Legacy replicates | `times = 10` | `template.R` | Number of outer resampling replicates per scheme |

### Error Taxonomy and Edge Cases
- **Silent multi-match hazard in `summaries.R`**: When `nm = NULL`, `ls(pattern = "^rs_")` discovers object names automatically. Because bootstrap checkpoint files store **two** matching objects (`rs_boot` and `rs_boot_permute`), `nm` has length 2, causing `get(nm)` to fail in modern R (`>= 4.2`) and `try(..., silent = TRUE)` to return `NULL` silently. Callers must pass `nm = "rs_boot"` or `nm = "rs_boot_permute"` explicitly for bootstrap files, and `nm = "test_res"` or `nm = "big_res"` for holdout files.
- **Uncaught I/O failure in `summaries.R`**: `load(x)` executes before `try(get(nm), silent = TRUE)`, so missing or truncated RData files raise an uncaught error rather than returning `NULL`.
- **Seed range boundary**: `format(1:1000)[SEED]` evaluates to `NA_character_` if `SEED < 1` or `SEED > 1000`, corrupting output filenames unless generalized (e.g., `sprintf("%04d", SEED)`).
- **Platform portability**: `doMC` depends on POSIX `fork()` and is unavailable on Windows; cross-platform reimplementations should substitute `doParallel` or `future` with `doFuture` (noting PSOCK workers require explicit package and object exports).
- **Resource contention and oversubscription**: Each seed script claims `detectCores(logical = TRUE)` cores and scores `sim_big` (1,000,000 rows) in memory. Running multiple seed scripts simultaneously on one node causes CPU thrashing and high RAM pressure; batch schedulers should either run one seed script per node or cap `registerDoMC(cores = ...)` per worker process.
- **Small assessment fold degeneracy**: At `v_val = 20` on `n = 200` (10 assessment rows per fold) or `retain_pct = 0.9` (20 assessment rows), `strata = class` prevents single-class assessment folds that would yield `NA` for `roc_auc` or `kap`. Unstratified `bootstraps` rely on the expected ~36.8% OOB fraction (~74 rows) to retain both classes, though rare degenerate resamples can still produce warnings.
- **Deployment topology**: Designed for batch execution on Linux or macOS workstations and HPC clusters (consistent with the 1 detected Shell script driving batch dispatch of the generated per-seed scripts).

## 9. Build, Run, Test, and Reimplementation Guide

### Running the Pipeline
There is no build or compilation step. Execute scripts directly from the repository root with R installed:
```bash
# 1. Install CRAN dependencies (plus a .632/.632+ capable tune/rsample build or custom collector)
Rscript -e 'install.packages(c("tidymodels", "kknn", "splines2", "doMC", "foreach", "glue", "sessioninfo"))'

# 2. Materialize per-seed scripts from templates
Rscript make_files.R

# 3. Execute a single generated seed worker (outputs RData files to current directory)
Rscript files/sim_knn_1.R

# 4. Aggregate persisted per-seed RData files into summary outputs
Rscript summaries.R
```

### Ordered Reimplementation Steps
1. **Implement the DGP and seed formatter**: Replicate `f <- expr(-1 - 4 * A - 2 * B - 0.2 * A^2 + 1 * B^2)` with `modeldata::sim_logistic()`, preserving the exact `set.seed(SEED + 1)` call and four-dataset draw sequence (`200`, `1000`, `50`, `10^6`), plus zero-padded 4-digit `chr_seed`.
2. **Implement both workflows and metric suite**: Build the normalized 1-NN workflow (`neighbors = 1`, `weight_func = "triangular"`) and 4-df natural-spline `logistic_reg()` workflow with `metric_set(brier_class, roc_auc, accuracy, kap)`.
3. **Implement `.632` and `.632+` bootstrap estimation**: Either bind against a `tune` build supporting `attr(tmp_rs, "estimator") <- "632+"` and `collect_metrics(..., estimator = ...)` or implement an explicit collector computing apparent error, OOB mean, randomized no-information baseline $\hat{\gamma}$, relative overfitting rate $\hat{R}$, and weighted `.632` and `.632+` estimates for both loss and gain metrics.
4. **Implement the sweep runner and checkpointing**: Run holdout, repeated stratified V-fold CV (`1:10` x `{5,10,15,20}`), bootstrap (`10..100` step 10), stratified MC-CV (`10..100` step 10 x `{0.5..0.9}`), and validation-set (`{0.5..0.9}`) sweeps, saving stage checkpoints with exact column schemas.
5. **Implement template generator and aggregator**: Recreate `make_files.R` (`gsub("SEED", ...)` writer) and `summaries.R` (isolated `load()` plus safe `get()` extraction), fixing the multi-object `^rs_` edge case by specifying explicit `nm` per checkpoint type.
6. **Verify with deterministic smoke tests**:
   - Confirm exact row counts for `SEED = 1`: `test_res` (4), `big_res` (4), `rs_v_fold` (160), `rs_boot` (120), `rs_boot_permute` (40), `rs_mc_cv` (200).
   - Confirm PRNG determinism across repeated runs of `files/sim_knn_1.R` on identical splits.
   - Confirm statistical invariants: 1-NN apparent accuracy equals `1.0` (apparent `brier_class` near `0`), `.632` falls strictly between apparent and standard OOB values, `.632+` shifts closer to OOB for 1-NN than for spline logistic regression, and multi-seed means track `big_res`.

### Grounded Source Provenance
- **Inspected Root Paths**: `.gitignore`, `LICENSE`, `README.md`, `make_files.R`, `new_knn_template.R`, `new_logistic_template.R`, `resampling_sim.Rproj`, `resampling_var_bias.RData`, `summaries.R`, `template.R`.
- **Inspected Materialized Seed Script Paths (excerpted in bundle)**: `files/sim_knn_1.R`, `files/sim_knn_103.R`, `files/sim_knn_104.R`, `files/sim_knn_105.R`, `files/sim_knn_108.R`, `files/sim_knn_109.R`, `files/sim_knn_110.R`, `files/sim_knn_111.R`, `files/sim_knn_112.R`, `files/sim_knn_115.R`, `files/sim_knn_116.R`, `files/sim_knn_117.R`, `files/sim_knn_119.R`, `files/sim_knn_121.R`, `files/sim_knn_124.R`, `files/sim_knn_126.R`, `files/sim_knn_127.R`, `files/sim_knn_128.R`, `files/sim_knn_129.R`, `files/sim_knn_130.R`, `files/sim_knn_132.R`, `files/sim_knn_133.R`, `files/sim_knn_135.R`, `files/sim_knn_138.R`, `files/sim_knn_139.R` (alongside 105 additional indexed paths through `files/sim_knn_340.R` in `referenced_paths`).
- **Inspected Symbols and Core Identifiers**: `function(x, template)` (`make_files.R`), `function(x, nm = NULL)` (`summaries.R`), `function(rs, times = 10)` and `function(i, rs, wflow)` invoked as `measure_brier` (`template.R`), plus template objects `SEED`, `chr_seed`, `f`, `sim_tr`, `sim_new`, `sim_te`, `sim_big`, `cls_met`, `knn_spline_rec`, `knn_spec`, `knn_spline_wflow`, `knn_spline_fit`, `lr_spline_rec`, `lr_spline_wflow`, `lr_spline_fit`, `test_res`, `big_res`, `rs_v_fold`, `B`, `rs_boot`, `rs_boot_permute`, `retain_pct`, `rs_mc_cv`, and `rs_val`.