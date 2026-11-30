# itchyshin/DRModels.jl — Reimplementation Specification

- **Rank**: 56
- **Repository**: `itchyshin/DRModels.jl`
- **URL**: https://github.com/itchyshin/DRModels.jl
- **Commit / Snapshot**: `be38f5d160b60af0ab9d9c1c949c8636d669d4b2` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`DRModels.jl` (version `0.8.2`, MIT license) is a standalone Julia package for **distributional regression** (location-scale and multi-parameter generalized linear mixed models) serving as the Julia digital twin of the R package `drmTMB` and a sister package to `GLLVModels.jl`. Unlike mean-only regression frameworks, `DRModels.jl` attaches separate linear and mixed-effect formulas to multiple parameters of a response distribution: location (`mu`), log residual standard deviation (`sigma`, analogous to `dispformula` in `glmmTMB` 1.1.9+), residual correlation (`rho12`) for bivariate responses, Student-t tail degrees of freedom (`nu`), count zero-inflation (`zi`) or hurdle (`hu`) components, and random-effect scale regression (`sd(...)`).

**Core capabilities:**
- 15 response families (`Gaussian`, `Student`, `SkewNormal`, `Poisson`, `NegBinomial2`, `TruncatedNegBinomial2`, `TruncatedPoisson`, `Beta`, `BetaBinomial`, `Binomial`, `Gamma`, `LogNormal`, `ZeroOneBeta`, `Tweedie`, `CumulativeLogit`).
- Ordinary random intercepts, random slopes (including `q = 2`, `q = 3`, and `q = 4`), crossed and nested grouping structures, and meta-analysis with known sampling variances (`meta_V`).
- Structured random effects backed by relatedness matrices (`relmat`), pedigrees (`animal`), phylogenies (`phylo`), and spatial coordinates (`spatial`).
- High-performance sparse `q = 4` phylogenetic location-scale model (PLSM) achieving near-`O(p)` scaling up to 10,000 species and 2.18x speedup over `drmTMB`.

**Explicit non-goals and boundaries:**
- No R runtime dependency; parity with `drmTMB` is verified out-of-band via test and parity harnesses.
- No HTTP server, database engine, or standalone CLI binary; the package is strictly an in-process Julia modeling library with an optional Makie plotting extension.
- Specific route restrictions apply per family (for example, Gaussian structured `q = 2` SD regression currently omits REML, missing responses, BLUP export, labelled correlation `rho`, sparse paths, and `phylo` or `spatial` providers per `DESIGN-gaussian-q2.md`).

## 2. Tech Stack, Runtime, and Dependencies

The primary implementation language is Julia (4,461,363 bytes across core library and test code), accompanied by R (449,455 bytes) and Python (341,472 bytes) parity and tooling scripts. Runtime requirement declared in `Project.toml` is **Julia 1.10 or later**.

| Dependency | Kind | Compat (`Project.toml`) | Role in `DRModels.jl` |
|---|---|---|---|
| `Distributions` | Core | `0.25` | Response family densities, `Chisq`, `ccdf`, parametric simulation |
| `ForwardDiff` | Core | `0.10, 1` | Forward-mode AD for gradients, Hessians, bias correction, `Optim` `:forward` |
| `LinearAlgebra` | Stdlib | `1.10` | Cholesky, `Symmetric`, `Diagonal`, `logdet`, `isposdef`, triangular solves |
| `Optim` | Core | `1.7` | `LBFGS`, `BFGS`, `LineSearches.BackTracking`, convergence and option handling |
| `Printf` | Stdlib | `1.10` | Formatted diagnostic and boundary-warning output (`@sprintf`) |
| `QuadGK` | Core | `2` | Adaptive Gauss-Kronrod quadrature (`src/associate_pairs.jl`) |
| `Random` | Stdlib | `1.10` | `default_rng`, `MersenneTwister`, `Xoshiro`, bootstrap and simulation seeding |
| `SparseArrays` | Stdlib | `1.10` | `SparseMatrixCSC` phylogenetic precision matrices (`Q_cond`) and sparse Hessians |
| `SpecialFunctions` | Core | `2` | Log-gamma, log-factorial, and special functions in likelihood kernels |
| `Statistics` | Stdlib | `1.10` | Sample standard deviation, quantiles, and bootstrap summaries |
| `StatsAPI` | Core | `1` | Statistical model traits and verbs (`weights`, `coef`, `fitted`, `predict`, `loglik`) |
| `StatsModels` | Core | `0.7` | `@formula`, `ConstantTerm`, `lrtest`, design matrix construction |
| `Tables` | Core | `1` | Agnostic tabular ingestion (`NamedTuple` of vectors, `DataFrame`, CSV tables) |
| `AlgebraOfGraphics` | Weakdep | `0.13` | Optional visualization extension `DRModelsMakieExt` |
| `Makie` | Weakdep | `0.24` | Optional visualization extension `DRModelsMakieExt` |

Auxiliary Julia environments are isolated in `test/Project.toml`, `docs/Project.toml`, and `bench/Project.toml`. Code formatting uses `JuliaFormatter` pinned in `.JuliaFormatter.toml` (`style = "blue"`, `margin = 92`, `indent = 4`, `remove_extra_newlines = true`), applied strictly file-by-file.

## 3. Architecture, Directory Layout, and Module Structure

`DRModels.jl` organizes its modeling frontend, likelihood engines, numerical integrators, and post-fit diagnostics inside a single top-level Julia module (`src/DRModels.jl`) backed by modular files grouped by family, numerical approximation, and inference layer.

| Path | Responsibility |
|---|---|
| `Project.toml` | Package identity (`DRModels`, UUID `6c755ef2-eed4-4cdd-aafe-b639090bd215`, v`0.8.2`), dependencies, `DRModelsMakieExt` |
| `src/DRModels.jl` | Top-level module aggregating submodules and exporting formulas, families, `drm`, priors, sparse q=4 PLSM, controls, prepared joint models, and inference accessors |
| `src/control.jl` | `DRMControl`, `DRMControlReport`, `_ControlScope`, preflight validation (`_ctl_preflight`), prior-weight checks, and R-migration keyword diagnostics |
| `src/design_rank.jl` | Design matrix rank diagnostics and collinearity guards |
| `src/adaptive_ghq.jl` | Multi-dimensional and crossed Adaptive Gauss-Hermite Quadrature (`_AGHQRule`, `_aghq_marginal_loglik`, `_crossed_aghq_loglik`, `_optimize_corr_ranef`) |
| `src/aghq_1d.jl` | 1-D Liu-Pierce AGHQ (`_aghq_1d_logint`) and stabilized Poisson random-intercept mode and quadrature (`_poisson_group_mode`, `_poisson_group_aghq_logint`) |
| `src/binomial_sd_regression.jl` | Binomial Laplace SD-regression engines (crossed, `phylo`, `phylogenetic_interaction`, `animal`, `relmat`, `spatial`, `q = 2` correlated and independent) plus marginal simulation and `predict` |
| `src/bivariate_lognormal.jl` | Bivariate `LogNormal` adapter delegating to bivariate `Gaussian` on logged responses with exact Jacobian correction, `fitted`, and `_simulate_once` |
| `src/bivariate_student.jl` | Bivariate `Student` residual model with `logm2` `nu` link, `rho12` link, partial-missingness masking, and parametric simulation |
| `src/coevolution_q.jl` | General `q`-trait sparse coevolution engine (`CoevoProblem`, log-Cholesky covariance maps, sparse Hessian assembly, exact marginal likelihood, `fit_coevolution`) |
| `src/coevo_accessors.jl` | Post-fit `q = 4` among-axis covariance accessors (`coevolution_cor`, `coevolution_vc`, `coevolution_summary`) |
| `src/bootstrap_q4_phylo.jl` | Parametric bootstrap for `q = 4` phylogenetic `Sigma_a` (`bootstrap_sigma_a`) using `kron(Q_cond, Sigma_a^-1)` Cholesky sampling |
| `src/boundary_diagnostics.jl` | Variance-boundary detection (`_variance_boundary`), internal clamp warnings (`_warn_at_clamp`, `_warn_laplace_clamp`), and safe warning wrappers |
| `src/chibar.jl` | Mixture chi-bar-squared p-values (`chibar_pvalue`) and guarded boundary likelihood-ratio tests (`lrt_boundary`) |
| `src/ci_args.jl` | Confidence-level and bootstrap replicate validators, boundary-pinning share detectors, and row-level bootstrap status reporting |
| `src/beta.jl`, `src/betabinomial.jl`, `src/binomial.jl` | Response-family likelihood and distribution adapters importing `Distributions` |
| `src/associate_pairs.jl`, `src/bias_correct.jl`, `src/bridge.jl`, `src/comparison.jl` | Pairwise association quadrature (`QuadGK`), AD bias correction (`ForwardDiff`), formula and result bridge (`StatsModels`), and model comparison (`lrtest`, `weights`) |
| `DESIGN-gaussian-q2.md`, `DESIGN-gaussian-q3q4.md`, `DESIGN-joint-sigma.md`, `DESIGN-structured-sigma.md` | Mathematical and algorithmic design contracts for Gaussian structured `q = 2`, ordinary `q = 3` and `q = 4` SD regression, joint `sigma`, and structured `sigma` routes |
| `docs/CONTRACT.md`, `docs/design/capability-status.md`, `docs/design/gaussian-structured-sigma-reml.md`, `docs/design/timing-protocol.md`, `docs/design/visual-identity.md` | Behavioral contracts, family-structure capability matrix, REML route specifications, benchmarking protocol, and visual styling |
| `test/README.md`, `test/data/README.md`, `test/parity/README.md`, `tools/ranef-sd-prior-oracle/README.md`, `src/experimental/README.md`, `news/README.md` | Test organization, fixture data, `drmTMB` parity verification, random-effect prior oracle tooling, experimental module boundaries, and release notes |

Development decisions and route audits are documented chronologically across 22 dev logs under `docs/dev-log/2026-06-06-locscale-exact-gradient.md` through `docs/dev-log/2026-11-09-nongauss-indep-design.md`.

## 4. Entry Points and Execution Flow

`DRModels.jl` exposes four primary programmatic entry surfaces exported from `src/DRModels.jl`:

1. **Formula-driven model fitting (`drm`)**: Users construct a `DrmFormula` or `BivariateDrmFormula` with `bf(@formula(...), ...)` (or `drm_formula`), choose a family constructor (e.g., `Gaussian()`, `Binomial()`, `LogNormal()`, `Student()`), and call `drm(formula, family; data, ...)`.
2. **Low-level sparse coevolution and `q = 4` PLSM engines**: Direct construction of `CoevoProblem` (`make_coevo_problem`, `make_coevo_problem_from_precision`, `make_coevo_problem_from_covariance`) followed by `fit_coevolution`, or `AugProblem` (`make_problem`) followed by `fit_q4_sparse_tmb` or `fit_q4_sparse_fisherz`.
3. **Prepared joint models**: `prepared_joint_model` producing `PreparedJointModel` or `PreparedFiniteJointModel` instances that yield `PreparedJointFit` or `PreparedFiniteJointFit`.
4. **Post-fit inference and diagnostics**: `coef`, `coeftable`, `fitted`, `predict`, `loglik`, `gradient`, `hessian`, `control_info`, `lrt_boundary`, `chibar_pvalue`, `coevolution_cor`, `coevolution_vc`, `coevolution_summary`, `bootstrap_sigma_a`, `r2_constant_sigma`, and `mf_coef`, `mf_aic`, `mf_bic`, `mf_fitted`, `mf_summary`.

```text
bf(@formula(y ~ ...), @formula(sigma ~ ...)) -> DrmFormula or BivariateDrmFormula
  -> drm(f, fam; data, control, priors, tree, K, A, Ainv, coords, meta_V, ...)
     1. Preflight: _ctl_preflight(_ControlScope, f, fam), _check_prior_weights, resolve_priors
     2. Route Dispatch: inspect family, bivariate vs univariate, random-effect structure, sd(...) targets
        |- Gaussian exact marginal (fixed, Woodbury q=3..4, dense q=2 structured, sparse q=4 PLSM)
        |- Bivariate LogNormal -> _check_positive_response -> _with_logged_responses -> Gaussian -> _lognormal_jacobian_shift
        |- Bivariate Student -> _fit_bivariate_residual (6 parameter blocks, partial-missingness mask)
        |- Non-Gaussian random effects -> AGHQ (_aghq_1d_logint, _aghq_marginal_loglik, _crossed_aghq_loglik)
        `- Binomial SD regression -> Laplace (_fit_binomial_crossed_sd_laplace, _fit_binomial_animal_q2_laplace, ...)
     3. Outer Optimization: Optim.LBFGS or Optim.BFGS (+ ForwardDiff or exact gradients, multi_start, fallback)
     4. Post-fit Diagnostics: SEs via Hessian, _warn_variance_boundary, _warn_laplace_clamp -> DrmFit{F}
```

## 5. Core Data Models, Schemas, and State

`DRModels.jl` maintains immutable problem specifications, mutable optimization caches, and typed fit records. No external persistent database schema exists; all state resides in in-memory Julia structs and tabular data passed via `Tables`.

```julia
# Control configuration and execution report (src/control.jl)
struct DRMControl
    maxit::Union{Nothing, Int}          # positive Int or nothing
    start::Union{Nothing, Vector{Float64}}
    multi_start::Int                    # default 1
    se::Bool                            # default true
    seed::Int                           # default 1 (seeds Random.Xoshiro)
    jitter::Float64                     # default 0.5
    optimizer::Symbol                   # :default, :bfgs, or :lbfgs
end

# Multi-trait sparse coevolution problem (src/coevolution_q.jl)
struct CoevoProblem
    # Encapsulates trait count q, response matrix Y, fixed-effect design X,
    # and observation-to-node mapping for sparse precision Q_cond::SparseMatrixCSC
end

# AGHQ quadrature specification and diagnostic isolation (src/adaptive_ghq.jl)
struct _AGHQRule            # q::Int >= 1, K::Int >= 1, quadrature nodes and weights
struct _AGHQWhitenedDesign  # whitened design coordinates for q=2 and multi-D AGHQ
struct _AGHQDiagnosticObjective # wraps objective with a private warm-start cache
```

**Core modeling structures and state invariants:**

| Type | Key Fields and Structure | State Invariants |
|---|---|---|
| `DrmFormula`, `BivariateDrmFormula` | `forms` mapping parameter symbols (`:mu`, `:sigma`, `:mu1`, `:mu2`, `:sigma1`, `:sigma2`, `:rho12`, `:nu`, `sd(...)` targets) to RHS terms; `response1`, `response2` for bivariate models | SD target descriptors carry `(level, dpar, block)`; `BivariateDrmFormula` defaults omitted `:nu` RHS to `ConstantTerm(1)` for `Student` |
| `DrmFit{F}` | `family::F`, `blocks` (ordered `(Symbol => UnitRange)`), `coefnames` (`(Symbol, String)` pairs), `means::Dict`, `scales::Dict`, `ranef`, `nll`, `reml_loglik::Float64`, `iterations::Int` | `reml_loglik` is `NaN` for ML fits; `iterations == -1` denotes unset iteration count; bivariate `LogNormal` and `Student` fits populate `:mu1`, `:mu2`, `:sigma1`, `:sigma2`, `:rho12` (plus `:nu` for `Student`) |
| `fit.ranef` (q=4 coevolution) | `NamedTuple` storing `Sigma_a` (4x4 `Matrix{Float64}`), `axes` (4 `Symbol`s: `:mu1`, `:mu2`, `:sigma1`, `:sigma2`), `Q_cond` (sparse precision), `phy::AugmentedPhy`, `species` | `_coevo_sigma_a` asserts `size(Sigma_a) == (4, 4)` and presence of `:axes`; ordinary Gaussian fits instead store `AbstractDict` with `:resd` block entries |
| `DRMControl` & `_ControlScope` | Optimization tolerances, start vector, `multi_start`, `seed`, `jitter`, `optimizer`; mutable `_ControlScope` | `maxit` must be a positive integer or `nothing`; `start` is converted to `Vector{Float64}`; `_ControlScope` enforces preflight checks before objective evaluation |
| `DRMControlReport` | Holds originating `DRMControl` and `lls::Vector` of multi-start log-likelihoods | Returned via `control_info` to audit convergence across starts |
| `bcache::AbstractMatrix{Float64}` | Per-group latent mode warm-start matrix (`q x G`) passed into `_aghq_marginal_loglik` | Mutated in place by `_aghq_update_cache!`; reset to `0.0` on `AssertionError` recovery; never shared with `_AGHQDiagnosticObjective` |
| `AugProblem` & `PreparedJointModel` | Augmented phylogenetic problem (`AugmentedPhy` tip and internal nodes) and precompiled joint model structures | Enables sparse precision representation without dense `p x p` inversion |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

`DRModels.jl` provides an in-process Julia package API and has no CLI binary, network protocol, or HTTP routes. Optional plotting hooks are loaded dynamically via Julia package extension `DRModelsMakieExt` when both `Makie` and `AlgebraOfGraphics` are imported. Developer tooling configuration in `.mcp.json` and `.cursor/mcp.json` registers a local `graft` MCP command (`graft mcp`) for repository maintenance only and is not part of the runtime library.

### Primary Public Julia API (`src/DRModels.jl`)

| Category | Exported Symbols | Contract and Behavior |
|---|---|---|
| Formula & Fitting | `@formula`, `poly`, `bf`, `drm_formula`, `drm` | Builds distributional formula specs from `StatsModels` expressions and fits against any `Tables`-compatible `data` source |
| Response Families | `Gaussian`, `Student`, `SkewNormal`, `Poisson`, `NegBinomial2`, `TruncatedNegBinomial2`, `TruncatedPoisson`, `Beta`, `BetaBinomial`, `Binomial`, `Gamma`, `LogNormal`, `ZeroOneBeta`, `Tweedie`, `CumulativeLogit` | Parameterize likelihood kernels, link functions, dispersion parameters, and family-specific post-fit methods (`fitted`, `predict`, `_simulate_once`) |
| Priors | `AbstractDrmPrior`, `drm_priors`, `drm_prior_normal`, `drm_prior_ridge`, `drm_prior_sd_gamma`, `resolve_priors` | Regularizing priors on fixed effects and random-effect SDs; resolved before optimization |
| Optimization Control | `DRMControl`, `DRMControlReport`, `control_info`, `gradient`, `hessian` | Controls optimizer (`:default`, `:bfgs`, `:lbfgs`), iteration cap, multi-start jittering, SE calculation, and derivative queries |
| Sparse q=4 PLSM & Coevolution | `AugProblem`, `make_problem`, `fit_q4_sparse_tmb`, `fit_q4_sparse_fisherz`, `marginal_and_exact_grad`, `marginal_nll`, `lc_metric`, `fz_DRD`, `fz_R`, `CoevoProblem`, `make_coevo_problem`, `make_coevo_problem_from_precision`, `make_coevo_problem_from_covariance`, `fit_coevolution` | Direct matrix and phylogeny interfaces for sparse multi-trait coevolution and bivariate phylogenetic location-scale estimation |
| Prepared Joint Models | `PreparedJointModel`, `PreparedJointFit`, `PreparedFiniteJointModel`, `PreparedFiniteJointFit`, `prepared_joint_model` | Pre-assembled joint model descriptors for repeated evaluation and fitting |
| Post-Fit & Inference | `coef`, `coeftable`, `fitted`, `predict`, `loglik`, `chibar_pvalue`, `lrt_boundary`, `coevolution_cor`, `coevolution_vc`, `coevolution_summary`, `bootstrap_sigma_a`, `r2_constant_sigma`, `mf_coef`, `mf_aic`, `mf_bic`, `mf_fitted`, `mf_summary` | Parameter extraction, Wald tables (`Estimate`, `Std.Error`, `z`, `Pr(>|z|)`, 95% CIs), boundary LRT, q=4 summaries, parametric bootstrap, and R-squared |

### Key Function Signatures and Status Contracts

```julia
# Core distributional regression fit (README.md, src/DRModels.jl)
fit = drm(bf(@formula(growth ~ 1 + habitat + temperature),
             @formula(sigma ~ 1 + habitat)),
          Gaussian(); data = (; growth, habitat, temperature))

# Boundary LRT for variance components (src/chibar.jl)
chibar_pvalue(stat::Real, q::Integer = 1) -> Float64
lrt_boundary(fit_full::DrmFit, fit_reduced::DrmFit; q::Integer = 1) ->
    NamedTuple{(:statistic, :q, :pvalue, :pvalue_naive)}

# q=4 phylogenetic parametric bootstrap and coevolution accessors
bootstrap_sigma_a(fit::DrmFit; data, B::Real = 300, level::Real = 0.95,
                  rng = Random.default_rng(), failures::Symbol = :warn,
                  check_converged::Bool = true, q4_g_tol::Real = 1e-3,
                  q4_iterations::Int = 300)
coevolution_cor(fit::DrmFit); coevolution_vc(fit::DrmFit); coevolution_summary(fit::DrmFit)
```

**Formula DSL tokens and structured providers:**
- Distribution parameter LHS tokens: response symbol (`mu`), `sigma`, `rho12`, `nu`, `zi`, `hu`.
- Random-effect terms: ordinary `(1 | g)` and `(1 + x + z | g)`; structured `animal(...)` (provider `A` or `Ainv`), `relmat(...)` (provider `K`), `phylo(...)` (provider `tree`, `tree1`, `tree2`), `spatial(...)` (provider `coords`).
- Random-effect SD regression targets: `sd(group, level) ~ ...`, `sd(pair, phylogenetic_interaction) ~ ...`, and `coef(intercept)` with `coef(slope)` targets in Gaussian structured `q = 2` models.
- Bootstrap status strings (`src/ci_args.jl`): `_bootstrap_status` and `_bridge_bootstrap_status` classify replicate outcomes cleanly per coefficient (for example, marking `bootstrap_at_boundary` only on pinned coefficients rather than tainting unpinned rows).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Exact Marginal Gaussian Engines (`DESIGN-gaussian-q2.md`, `DESIGN-gaussian-q3q4.md`)

1. **Ordinary `q = 3` and `q = 4` random slopes with coefficient SD regression (`DESIGN-gaussian-q3q4.md`)**:
   - Group coefficient vector `b_g ~ N(0, Sigma_g)` with `Sigma_g = D(w_g) * R * D(w_g)` and `D(w_g) = diag(exp(Z_k[g, :] * a_k))`. Members without an `sd(...)` formula retain a scalar constant SD.
   - Correlation matrix `R` uses TMB `UNSTRUCTURED_CORR_t(theta)` parameterization: `q * (q - 1) / 2` strictly-lower entries populate unit-diagonal lower-triangular `L`, forming `Sigma0 = L * L'` and row-normalized `R = scale(Sigma0)`.
   - Per-group marginal likelihood applies the Woodbury identity with `L_g = D_g * L_c` (`L_c = cholesky(R)`), `S = diag(sigma^2)`, `M = L_g' * U_g' * S^-1 * U_g * L_g`:
     `logdet(V) = logdet(S) + logdet(I + M)` and `V^-1 * r = S^-1 * r - S^-1 * U_g * L_g * (I + M)^-1 * L_g' * U_g' * S^-1 * r`, yielding `O(n * q^2 + G * q^3)` cost per evaluation.
2. **Structured `q = 2` intercept-slope SD regression (`DESIGN-gaussian-q2.md`)**:
   - Uncorrelated `f0, f1 iid N(0, C)` with raw `C` (`A` or `K`), `s_k = exp(Z_k * a_k)`, exact marginal covariance `V = diag(sigma^2) + (w0 * w0') .* (D0 * C * D0)[g, g] + (w1 * w1') .* (D1 * C * D1)[g, g]` where `w0 = 1`, `w1 = x`.
   - Evaluated by dense `n x n` Cholesky with `ForwardDiff` and `Optim.LBFGS` over `(beta, beta_sigma, a0, a1)` at `O(n^3)` cost (hard cap `n <= 5000`).

### 7.2 Adaptive Gauss-Hermite Quadrature (`src/adaptive_ghq.jl`, `src/aghq_1d.jl`)

- **1-D Liu-Pierce AGHQ (`_aghq_1d_logint`)**: Validates `dim == 1`, `k >= 1`, and strict log-concavity (`hess < 0`), sets `sigma = 1 / sqrt(-hess)`, evaluates `logf` at `mode + sqrt(2) * sigma * z_i` using `_gauss_hermite(k)`, and sums in log-space.
- **Poisson random-intercept AGHQ (`_poisson_group_mode`, `_poisson_group_aghq_logint`)**: Computes a primal initial mode `b0` using `logsumexp` to solve `sy - b * inv_sigma2 - sum(exp(eta0[i] + b)) = 0`, then executes 3 dual-number-propagating Newton iterations so `ForwardDiff` captures implicit mode derivatives `db / dtheta`. Any non-finite mode, non-negative curvature, or non-finite integral returns `_AGHQ_PENALTY_LOGINT = -1e8` so the outer line search backs off cleanly.
- **Multi-D and Crossed AGHQ (`_aghq_group_logint`, `_aghq_marginal_loglik`, `_crossed_aghq_loglik`)**:

```julia
# Multi-D group AGHQ and robust optimizer recovery (src/adaptive_ghq.jl)
function _aghq_marginal_loglik(ll, members, eta0, Zre, L, rule, bcache; count_resets = true)
    tot = nothing
    for (gi, idx) in enumerate(members)
        isempty(idx) && continue
        # Dispatch q == 2 whitened path or standard lower-triangular Linv path
        v, bhat = _aghq_group_logint(ll, idx, eta0, Zre, L, rule, view(bcache, :, gi))
        _aghq_update_cache!(bcache, gi, bhat; count_resets = count_resets)
        tot = tot === nothing ? v : tot + v
    end
    return tot === nothing ? zero(eltype(eta0)) : tot
end

# Outer optimization with cache-reset BackTracking recovery (_optimize_corr_ranef):
# 1. Try Optim.LBFGS() with autodiff = :forward and g_tol.
# 2. On AssertionError: zero bcache, run _safe_objective(nll) with BackTracking().
# 3. If still unconverged, polish from minimizer(r1) with default Optim.LBFGS().
```

- Crossed two-factor AGHQ (`_crossed_aghq_loglik`) enforces `rule_g.q == 1` and `rule_h.q == Hh`, finds the joint mode `(ug, uh)` via block-Schur Newton steps (`_crossed_aghq_derivs`, `_crossed_aghq_schur`, `_crossed_aghq_newton`, `maxiter = 200`, `tol = 1e-10`), and integrates nested 1-D inner groups inside the `Hh`-dimensional outer quadrature grid.

### 7.3 Binomial SD-Regression Laplace Engines (`src/binomial_sd_regression.jl`)

- Supports logit, probit (`_binomial_probit_v123`), and cloglog (`_binomial_cloglog_v123`) links via unified 1st, 2nd, and 3rd derivative evaluator `_binomial_link_v123` and `_laplace_d12`.
- Parameterizes `q`-dimensional partial correlations with bounded transforms (`_binomial_stable_sech`, `_binomial_bounded_partial`) into Cholesky factors (`_binomial_partial_correlation_cholesky`) and pairwise correlations (`_binomial_pairwise_correlations`).
- Each route (crossed `_fit_binomial_crossed_sd_laplace`, phylogenetic interaction `_fit_binomial_phylo_interaction_sd_laplace`, and `q = 2` related `_fit_binomial_animal_q2_laplace`) validates positive definiteness of precision `Q` via `cholesky(Symmetric(Q); check = false)`, computes exact binomial log-combinatorial constants via `_logfactorial`, solves the inner mode by damped Newton (`mode`, `_binomial_animal_q2_mode`, `newton_parts`), evaluates the Laplace marginal NLL (`eval_laplace`, `_binomial_animal_q2_laplace`), and supplies analytical or implicit-differentiation gradients (`grad!`).
- Marginal prediction (`predict`) constructs a simulator (`_marginal_simulator_build`, `_binomial_animal_q2_sd_marginal_simulator`, `_binomial_animal_q2_correlated_fields`, `_binomial_animal_q2_eta`) to integrate latent fields on the response scale.

### 7.4 Bivariate LogNormal, Bivariate Student, and Sparse Coevolution

- **Bivariate `LogNormal` (`src/bivariate_lognormal.jl`)**: Checks strict positivity on observed cells (`_check_positive_response`), replaces observed `y1` and `y2` with `log(y1)` and `log(y2)` (`_with_logged_responses`), runs the bivariate `Gaussian` optimizer, and shifts `nll` by `+jac` and `reml_loglik` by `-jac` where `jac = sum(log(y_k[i]))` over observed entries (`_lognormal_jacobian_shift`). `fitted` computes `exp.(mu_k .+ 0.5 .* sigma_k .^ 2)`; `_simulate_once` draws correlated log-scale normals and exponentiates.
- **Bivariate `Student` (`src/bivariate_student.jl`)**: `_fit_bivariate_residual` models 6 design blocks (`mu1`, `mu2`, `sigma1`, `sigma2`, `nu`, `rho12`) under partial-missingness masks (`obs1`, `obs2`). Degrees of freedom use `nu = 2 + exp(eta_nu)` (`logm2` link enforcing `nu > 2` and finite variance); correlation uses `rho = RHO_GUARD * tanh(eta_r)`. `_simulate_once` multiplies correlated standard normals by `sqrt(nu_i / Chisq(nu_i))`.
- **Sparse `q`-Trait Coevolution and `q = 4` Bootstrap (`src/coevolution_q.jl`, `src/bootstrap_q4_phylo.jl`)**:
  - `CoevoProblem` maps unconstrained vectors to Cholesky and covariance matrices via log-Cholesky (`lc_to_chol`, `lc_to_cov`, `cov_to_lc`), rejects numerically singular `q = 2` states consistently with REML boundaries, assembles sparse `coevo_Huu` and `coevo_rhs`, and evaluates exact sparse marginal likelihood (`coevo_marginal_cov`, `coevo_marginal`) for `fit_coevolution`.
  - `bootstrap_sigma_a` computes `Fchol` of `kron(Q_cond, Sigma_a^-1)` via `_q4_re_prior_chol` (adding a minimal ridge only if bare inversion fails near `sigma`-collapse and reporting any nonzero ridge). Each replicate `run_one!(b)` uses an independent `MersenneTwister(seeds[b])`, solves `Fchol.UP \ randn(rr, size(Fchol, 1))`, reshapes to `4 x length(keep)`, slices tip rows `Uleaf = U[:, leaf_pos]`, refits, and summarizes finite replicates via `_q4_boot_row` (returning `std_error = 0.0` when `allequal(v)`, `NaN` when fewer than 2 draws succeed) and `_q4_cor_offdiag` (clamped to `[-1.0, 1.0]`, `NaN` on collapsed axes).

### 7.5 Boundary LRT and Diagnostics (`src/chibar.jl`, `src/boundary_diagnostics.jl`)

- `chibar_pvalue(stat, q)` clamps `s = max(float(stat), 0.0)` and computes `0.5 * ccdf(Chisq(1), s)` for `q = 1` (mixture `0.5 * Chi2(0) + 0.5 * Chi2(1)`) or `0.5 * ccdf(Chisq(1), s) + 0.25 * ccdf(Chisq(2), s)` for `q = 2` (mixture `0.25 * Chi2(0) + 0.5 * Chi2(1) + 0.25 * Chi2(2)`).
- `lrt_boundary` runs five sequential comparability guards (`_reml_compare_guard`, `_sentinel_compare_guard`, `_marginal_compare_guard`, `_map_compare_guard`, `_nobs_compare_guard`) and warns on unconverged fits (`_unconverged_compare_warn`) before computing `2 * (loglik(fit_full) - loglik(fit_reduced))`.
- `_variance_boundary` checks homoscedastic `Gaussian` fits containing a `:resd` structured SD block (excluding SD-regression blocks) for collapsed residual or structured SDs relative to `_VARIANCE_BOUNDARY_RATIO`. `_warn_at_clamp` and `_warn_laplace_clamp` flag fits that converged on a flat internal clamp region.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Control Surface

| Mechanism | Source File | Key Settings and Behavior |
|---|---|---|
| `DRMControl` | `src/control.jl` | `maxit` (`Int` or `nothing`), `start` (`Vector{Float64}` or `nothing`), `multi_start = 1`, `se = true`, `seed = 1`, `jitter = 0.5`, `optimizer = :default` (`:bfgs`, `:lbfgs`) |
| Formatter Rules | `.JuliaFormatter.toml` | `style = "blue"`, `margin = 92`, `indent = 4`, `remove_extra_newlines = true` (file-scoped application only) |
| Coverage Policy | `codecov.yml` | Informational project and patch checks, `carryforward = true`, flag `julia-linux-1` |
| Parity Pinning | `LOOP/source-pins.json` | Records `drmjl_base`, `drmtmb_base`, `julia_manifest_sha256`, and `lease_id` for `drmTMB` numerical parity verification |
| Optional Extension | `Project.toml` | `DRModelsMakieExt` activates automatically when `AlgebraOfGraphics` and `Makie` are loaded |

### Error Taxonomy and Edge-Case Handling

- **Argument and domain validation (`ArgumentError`, `DimensionMismatch`)**:
  - Invalid `DRMControl` fields (`maxit` non-positive, invalid prior weights via `_check_prior_weights`, unsupported R-style keywords diagnosed by `_kw_advice` and `_kw_r_note`).
  - Non-positive observed values in bivariate `LogNormal` (`_check_positive_response` instructs users to use `Gaussian()` on pre-logged data if zeros are genuine measurements).
  - Non-positive-definite precision matrices `Q` in Binomial Laplace routes, rank-deficient SD designs or constant-`x` identical designs in Gaussian structured `q = 2`, wrong SD target arity (e.g., phylogenetic-interaction requiring exactly one `sd(pair, phylogenetic_interaction) ~ ...` formula), and `chibar_pvalue` calls with `q` outside `{1, 2}`.
  - Dimension checks in AGHQ: `_aghq_require_1d` rejects `dim != 1`; `_aghq_group_logint` asserts `size(L) == (q, q)`; `_crossed_aghq_loglik` asserts `rule_g.q == 1` and `rule_h.q == Hh`.
  - Missing `Sigma_a` or non-4x4 matrix in `_coevo_sigma_a` throws a descriptive `ErrorException`; requesting conditional `fitted` on a random-effects `LogNormal` fit without stored modes throws `ArgumentError`.
- **Numerical edge cases and resilience**:
  - Underflowing or non-finite diagonals of `L` in `_aghq_group_logint` and non-concave or overflowing Poisson posteriors (`_AGHQ_PENALTY_LOGINT = -1e8`) keep outer line search well-behaved while ensuring penalized optima are rejected rather than silently returned.
  - `_optimize_corr_ranef` catches `AssertionError`, clears `bcache`, retries with `BackTracking()`, and optionally polishes with `LBFGS()`.
  - `_boundary_diagnostic_failed` rethrows `InterruptException` and emits an explicit `@warn` for other errors so skipped boundary checks are never mistaken for clean fits. `_without_boundary_warnings` suppresses duplicate warnings during internal bootstrap refits.
  - `_q4_re_prior_chol` adds a vanishing ridge only when `Sigma_a` collapses near singularity, preserving byte-identical draws on well-conditioned matrices.
- **Packaging and distribution**: Installed directly from GitHub via `Pkg.add(url = "https://github.com/itchyshin/DRModels.jl")` (unregistered 0.x package); pure Julia code requires no native compiler toolchain or R installation.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```julia
# 1. Install or develop locally (Julia >= 1.10)
using Pkg
Pkg.develop(path = ".")          # or Pkg.add(url = "https://github.com/itchyshin/DRModels.jl")
Pkg.instantiate()

# 2. Run the package test suite (uses Project.toml and test/Project.toml)
Pkg.test()

# 3. File-scoped formatting (per .JuliaFormatter.toml; never run repo-wide)
using JuliaFormatter
format("src/adaptive_ghq.jl")

# 4. Smoke run (from README.md)
using DRModels, Random
Random.seed!(1)
n = 120; habitat = repeat(["forest", "grassland"]; inner = n ÷ 2); temperature = randn(n)
growth = (1 .+ 0.6 .* (habitat .== "grassland") .+ 0.4 .* temperature) .+
         exp.(-0.5 .+ 0.45 .* (habitat .== "grassland")) .* randn(n)
fit = drm(bf(@formula(growth ~ 1 + habitat + temperature), @formula(sigma ~ 1 + habitat)),
          Gaussian(); data = (; growth, habitat, temperature))
coeftable(fit)
```

### Ordered Reimplementation Roadmap

1. **Package scaffold and formula frontend**: Implement `Project.toml`, `src/DRModels.jl`, `DrmFormula`, `BivariateDrmFormula`, `bf`, `drm_formula`, `DRMControl`, `DRMControlReport`, `_ControlScope`, preflight checks (`src/control.jl`), design rank checks (`src/design_rank.jl`), and prior constructors (`AbstractDrmPrior`, `drm_priors`, `resolve_priors`).
2. **Core univariate fixed-effect and exact Gaussian routes**: Implement `DrmFit{F}`, response family types (`Gaussian`, `Student`, `SkewNormal`, `Poisson`, `NegBinomial2`, `TruncatedNegBinomial2`, `TruncatedPoisson`, `Beta`, `BetaBinomial`, `Binomial`, `Gamma`, `LogNormal`, `ZeroOneBeta`, `Tweedie`, `CumulativeLogit`), `Optim` (`LBFGS` and `BFGS`) with `ForwardDiff`, Wald `coeftable`, and Gaussian Woodbury (`DESIGN-gaussian-q3q4.md`) and dense structured `q = 2` (`DESIGN-gaussian-q2.md`) engines.
3. **Bivariate and sparse coevolution engines**: Build `src/bivariate_lognormal.jl` (log-response wrapper + exact Jacobian), `src/bivariate_student.jl` (`logm2` `nu` + `tanh` `rho12` + missingness masks), `src/coevolution_q.jl` (`CoevoProblem`, log-Cholesky parameterization, sparse `coevo_Huu` and `coevo_marginal`), the sparse `q = 4` `AugProblem` PLSM engine, `src/coevo_accessors.jl`, and `src/bootstrap_q4_phylo.jl`.
4. **Latent integration engines**: Implement 1-D Liu-Pierce AGHQ (`src/aghq_1d.jl`), multi-D and crossed Schur-Newton AGHQ with isolated diagnostic caching (`src/adaptive_ghq.jl`), and Binomial Laplace SD-regression routes plus marginal `predict` (`src/binomial_sd_regression.jl`).
5. **Inference, diagnostics, and verification**: Implement `src/chibar.jl` (`chibar_pvalue`, `lrt_boundary`), `src/boundary_diagnostics.jl`, `src/ci_args.jl`, `src/bias_correct.jl`, `src/associate_pairs.jl`, `src/bridge.jl`, `src/comparison.jl`, and validate against `docs/CONTRACT.md`, `docs/design/capability-status.md`, and `test/parity/README.md`.

### Grounded Source Provenance

- **Core manifests and configs**: `Project.toml`, `.JuliaFormatter.toml`, `codecov.yml`, `.mcp.json`, `.claude/settings.json`, `.cursor/hooks.json`, `.cursor/mcp.json`, `.github/labels.yml`, `LOOP/source-pins.json`, `bench/Project.toml`, `docs/Project.toml`, `test/Project.toml`.
- **Documentation and design specs**: `README.md`, `CONTRIBUTING.md`, `DESIGN-gaussian-q2.md`, `DESIGN-gaussian-q3q4.md`, `DESIGN-joint-sigma.md`, `DESIGN-structured-sigma.md`, `docs/CONTRACT.md`, `docs/design/capability-status.md`, `docs/design/gaussian-structured-sigma-reml.md`, `docs/design/timing-protocol.md`, `docs/design/visual-identity.md`, `news/README.md`, `src/experimental/README.md`, `test/README.md`, `test/data/README.md`, `test/parity/README.md`, `tools/ranef-sd-prior-oracle/README.md`, and dev logs `docs/dev-log/2026-06-06-locscale-exact-gradient.md` through `docs/dev-log/2026-11-09-nongauss-indep-design.md`.
- **Source modules**: `src/DRModels.jl`, `src/adaptive_ghq.jl`, `src/aghq_1d.jl`, `src/associate_pairs.jl`, `src/beta.jl`, `src/betabinomial.jl`, `src/bias_correct.jl`, `src/binomial.jl`, `src/binomial_sd_regression.jl`, `src/bivariate_lognormal.jl`, `src/bivariate_student.jl`, `src/bootstrap_q4_phylo.jl`, `src/boundary_diagnostics.jl`, `src/bridge.jl`, `src/chibar.jl`, `src/ci_args.jl`, `src/coevo_accessors.jl`, `src/coevolution_q.jl`, `src/comparison.jl`, `src/control.jl`, `src/design_rank.jl`.
- **Key grounded symbols**: `drm`, `bf`, `drm_formula`, `DRMControl`, `DRMControlReport`, `_ControlScope`, `_ctl_preflight`, `_AGHQRule`, `_AGHQWhitenedDesign`, `_AGHQDiagnosticObjective`, `_aghq_1d_logint`, `_poisson_group_mode`, `_poisson_group_aghq_logint`, `_aghq_group_logint`, `_aghq_marginal_loglik`, `_optimize_corr_ranef`, `_crossed_aghq_loglik`, `_fit_binomial_crossed_sd_laplace`, `_fit_binomial_phylo_interaction_sd_laplace`, `_fit_binomial_animal_q2_laplace`, `_binomial_animal_q2_sd_marginal_simulator`, `_lognormal_jacobian_shift`, `_fit_bivariate_residual`, `CoevoProblem`, `make_coevo_problem`, `coevo_Huu`, `coevo_marginal_cov`, `fit_coevolution`, `coevolution_cor`, `coevolution_vc`, `coevolution_summary`, `bootstrap_sigma_a`, `_q4_re_prior_chol`, `chibar_pvalue`, `lrt_boundary`, `_variance_boundary`, `_warn_laplace_clamp`, `_finish_bootstrap_status`, `_bridge_bootstrap_status`, `AugProblem`, `fit_q4_sparse_tmb`, `fit_q4_sparse_fisherz`, `PreparedJointModel`.