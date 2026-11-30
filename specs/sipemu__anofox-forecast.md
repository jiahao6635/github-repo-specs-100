# sipemu/anofox-forecast — Reimplementation Specification

- **Rank**: 98
- **Repository**: `sipemu/anofox-forecast`
- **URL**: https://github.com/sipemu/anofox-forecast
- **Commit / Snapshot**: `372cf44acdc1d3b0e7b14bf8969e012adb332c98` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`anofox-forecast` (crate version `0.23.0`, MIT licensed) is a pure-Rust time series forecasting and statistical analysis library designed for native execution, WebAssembly browser deployments, and embedded analytical engines such as SQL extensions. It unifies more than 50 forecasting models, 76+ statistical feature extractors, seasonality and trend decomposition, changepoint detection, sequential error monitoring, hierarchical forecast reconciliation, probabilistic postprocessing, forecastability triage, and streaming multivariate anomaly detection behind a composable Rust trait architecture.

**Core Capabilities:**
- **Forecasting & Selection**: ARIMA, SARIMA, AutoARIMA, exponential smoothing (SES, Holt, Holt-Winters, ETS, AutoETS), Theta variants, intermittent demand (Croston, ADIDA, TSB, IMAPA), TBATS, MFLES, MSTL, GARCH, VAR, Kalman state-space, recursive regression backends, distributional Laplace forecasters, automatic model selection (`AutoForecast`), and ensembling (`AutoEnsemble`).
- **Batch & Hierarchical Scale**: Multi-series batch execution with shared computation (`batch::auto_ets`, `batch::ets`, `batch::mfles`, `GlobalETS`, `GlobalAutoETS`, `GlobalCroston`, `GlobalTheta`) and sparse hierarchical reconciliation (`HierarchyTree`, `MinTraceVariance`, `MinTraceStruct`).
- **Uncertainty & Diagnostics**: Conformal prediction, IDR, QRA, bootstrapping, cross-validation, residual diagnostics, and streaming Mahalanobis anomaly detection over forecast-error parades.

**Explicit Scope and Non-Goals:**
- Pure library crate (`src/lib.rs`) with a companion WASM binding crate (`crates/anofox-forecast-js/Cargo.toml`) and benchmark harness (`crates/anofox-bench-harness/Cargo.toml`); it ships no HTTP server, database daemon, or interactive CLI runtime.
- Multi-threaded execution via `rayon` is opt-in (`parallel` feature) and explicitly disallowed on `wasm32` targets via a compile-time error in `src/lib.rs`.
- Large external benchmark corpora are excluded from crate publication (`Cargo.toml`) to respect the 10 MB crates.io archive limit.

## 2. Tech Stack, Runtime, and Dependencies

The project is a Cargo workspace (`resolver = "2"`, Rust edition `2021`) validated in `.planning/baselines/coverage.json` on `rustc 1.97.0` with `cargo-llvm-cov 0.8.4`. Auxiliary validation suites use Python (`validation/pyproject.toml`), C++ (`validation/cpp_theta_reference/README.md`), and JavaScript packaging (`crates/anofox-forecast-js/package.json`, `js/package.json`). Release builds enable thin LTO (`lto = "thin"`) and `codegen-units = 1` (`Cargo.toml`).

| Dependency | Version | Scope | Role |
| :--- | :--- | :--- | :--- |
| `chrono` | `0.4` (`serde`) | Required | UTC timestamps (`DateTime<Utc>`, `Duration`, `TimeZone`) |
| `trueno` | `0.8` | Required | SIMD `Vector` backend wrapped by `src/simd.rs` |
| `statrs` | `0.18` | Required | Statistical distributions and special functions |
| `thiserror` | `2.0` | Required | `ForecastError` error derivation (`src/error.rs`) |
| `rand` | `0.8.6` | Required | PRNG for bootstrap and stochastic routines |
| `anofox-statistics` | `0.4` | Required | Core statistical tests and helpers |
| `lbfgs` | `0.3` | Required | L-BFGS numerical parameter optimization |
| `faer` | `0.23` (`std`, `linalg`) | Optional (`postprocess`) | Dense linear algebra for postprocessing |
| `anofox-regression` | `0.7` | Optional (`postprocess`) | 11 regression backends and AID demand classifier |
| `rayon` | `1.10` | Optional (`parallel`) | Data-parallel model search and batch execution |
| `fdars-core` | `0.9` | Optional (`seasonal-detection`) | Periodicity detection routines |
| `serde`, `serde_json`, `bincode` | `1.0`, `1.0`, `1.3` | Optional (`serde`) | JSON and binary model serialization |
| `getrandom` | `0.2` (`js`) | Target `wasm32` | Browser entropy source for WebAssembly |
| `approx`, `criterion`, `proptest` | `0.5`, `0.5`, `1.5` | Dev | Numerical assertions, Criterion benchmarks, property tests |

**Feature Flags (`Cargo.toml`):**
- `default = ["postprocess"]`: Enables `faer` and `anofox-regression`.
- `parallel`: Enables `rayon`; rejected on `wasm32`.
- `js`: Enables the `js` feature on `getrandom` for browser builds.
- `forecastability`: Exposes `crate::forecastability`.
- `seasonal-detection`: Enables `fdars-core`.
- `serde`: Enables `serde`, `serde_json`, and `bincode` model persistence.
- `distributional`: Enables `LaplaceForecaster`, `MultiScaleLaplace`, `SmartForecaster`, and `HierarchicalLaplace`.
- `anomaly = ["distributional"]`: Exposes `crate::anomaly` streaming Mahalanobis detector.

## 3. Architecture, Directory Layout, and Module Structure

The repository uses a three-member Cargo workspace (`Cargo.toml`): the core Rust library (`src/lib.rs`), WebAssembly JavaScript bindings (`crates/anofox-forecast-js/Cargo.toml`), and a benchmark harness (`crates/anofox-bench-harness/Cargo.toml`). Within `src/lib.rs`, 17 public top-level modules form a layered architecture from zero-dependency error and SIMD primitives up to forecasting models, batch orchestration, postprocessing, and streaming anomaly detection.

| Path or Module | Feature Gate | Responsibility |
| :--- | :--- | :--- |
| `src/lib.rs` | Always | Crate root, clippy configuration, WASM `parallel` compile guard, 17 module declarations, `prelude` re-exports |
| `src/error.rs` | Always | `ForecastError` enum and crate-wide `Result<T>` alias |
| `src/simd.rs` | Always | `f64` SIMD vector API over `trueno::Vector` (`f32` lanes) with scalar fallback for L1 distance |
| `src/batch.rs` | Always (`rayon` if `parallel`) | Multi-series batch `auto_ets`, `ets`, and Cholesky-cached `mfles` with synthetic `make_timestamps` |
| `src/anomaly/mod.rs` | `anomaly` | Streaming anomaly detection facade re-exporting `Parade` and Mahalanobis types |
| `src/anomaly/parade.rs` | `anomaly` | `Parade` ring buffer computing multi-horizon PIT and standard-normal surprises from `LaplaceForecaster` |
| `src/anomaly/mahalanobis.rs` | `anomaly` | `MahalanobisConfig`, `ScatterMode`, `AnomalyOutput`, `MahalanobisScorer`, `MahalanobisDetector` |
| `src/anomaly/linalg.rs` | `anomaly` | Flat row-major `cholesky`, `mahal2`, `top_eig`, `top_factors`, and `solve_sym` |
| `src/anomaly/chi2.rs` | `anomaly` | Incomplete gamma `gser`, `gcf`, fractional-DOF `chi2_sf`, bisection `chi2_ppf`, and `lgamma_lanczos` |
| `src/anomaly/gpd.rs` | `anomaly` | Peaks-Over-Threshold GPD PWM estimator (`gpd_fit_pwm`) and survival function (`gpd_sf`) |
| `crate::core`, `crate::transform`, `crate::features` | Always | `TimeSeries`, `Forecast`, `ForecastConstraint`, `Pipeline`, 76+ feature extractors, `FeatureGenerator` |
| `crate::models`, `crate::seasonality`, `crate::hierarchy` | Always | `Forecaster` trait, 50+ models, STL and MSTL decomposition, filters, `HierarchyTree` reconciliation |
| `crate::changepoint`, `crate::detection`, `crate::monitor` | Always | `Cost` and `Detector` changepoint framework, `welch_periodogram`, online error monitoring |
| `crate::utils`, `crate::validation` | Always | `cross_validate`, `bootstrap_forecast`, `calculate_metrics`, `diagnose_residuals` |
| `crate::postprocess`, `crate::forecastability` | `postprocess`, `forecastability` | Conformal, IDR, QRA, normal, historical postprocessing; pre-modeling forecastability triage |
| `crates/anofox-forecast-js/Cargo.toml`, `js/package.json` | WASM | WebAssembly bindings and npm package configuration (`crates/anofox-forecast-js/package.json`) |
| `crates/anofox-bench-harness/Cargo.toml`, `benches/baseline_suite.rs` | Bench | Criterion suites (`benches/arima_benchmark.rs`, `benches/bootstrap_benchmark.rs`) and `.planning/baselines/criterion.json` |
| `validation/pyproject.toml`, `scripts/generate_nixtla_reference.py` | Validation | Reference parity fixtures (`validation/data/statsforecast_reference.json`, `tests/data/m4_outliers.json`) |

## 4. Entry Points and Execution Flow

Because `anofox-forecast` is a library crate, consumers enter through five primary integration flows:

1. **Crate Prelude & Single-Series Forecasting (`src/lib.rs`)**: Callers import `anofox_forecast::prelude::*`, construct a `TimeSeries`, instantiate any `Forecaster` implementation (such as `AutoForecast`, `AutoETS`, `HoltWinters`, `RegressionForecaster`, or `LaplaceForecaster`), invoke `fit(&series)` followed by `predict(horizon)` (or `fit_predict`), optionally apply `ForecastConstraint` yielding `ConstrainedForecast`, and wrap point predictions in `PostProcessor` (`postprocess` feature) or inspect residuals via `diagnose_residuals`.
2. **Model Registry & Automated Selection (`src/lib.rs`, `README.md`)**: `AutoForecast::builder()` configures candidate families (ARIMA, ETS, Theta) and seasonal period, evaluates candidates using `cross_validate` (parallelized when `parallel` is enabled), and selects the winner or builds top-K combinations via `AutoEnsemble` and `ensemble_best_k`. `ModelRegistry` stores heterogeneous `BoxedForecaster` instances evaluated side-by-side via `compare_models` and `compare_registry`.
3. **Batch Multi-Series Pipeline (`src/batch.rs`)**: Callers pass `&[Vec<f64>]` to `batch::auto_ets`, `batch::ets`, or `batch::mfles`. Each entry point resolves `horizon.unwrap_or(period)`, synthesizes aligned UTC timestamps via `make_timestamps(n)`, shares invariant matrix or candidate setup across series, and dispatches per-series fitting across `rayon` parallel iterators when `parallel` is active (or sequential iterators otherwise).
4. **Streaming Anomaly Detection (`src/anomaly/mod.rs`)**: Callers construct a `LaplaceForecaster`, configure `MahalanobisConfig::new(k)`, and initialize `MahalanobisDetector::fit_and_wrap(base, &train, cfg)`. On each incoming scalar `y`, `observe(y)` drives `Parade::observe` to mature `1..=k`-step forecast surprises and passes the resulting z-vector and 1-step negative log probability to `MahalanobisScorer::score_z`, updating `AnomalyOutput`.
5. **Browser WebAssembly Binding (`crates/anofox-forecast-js/Cargo.toml`, `README.md`)**: JavaScript callers asynchronously initialize WASM via `await init()`, construct `new TimeSeries(values)`, instantiate `new AutoForecaster()` or `AutoEnsembleForecaster`, call `model.fit(ts)` and `model.predict(h)`, and read `forecast.values`.

```text
Caller Input (&[f64] or TimeSeries)
  |-- Single Series --> Forecaster::fit -> Forecaster::predict -> Forecast -> PostProcessor
  |-- Multi-Series  --> batch::{auto_ets, ets, mfles} -> make_timestamps -> [rayon] -> Vec<Result<Forecast>>
  |-- Streaming     --> LaplaceForecaster -> Parade::observe -> MahalanobisScorer::score_z -> AnomalyOutput
  +-- Browser WASM  --> init() -> JS TimeSeries -> AutoForecaster::{fit, predict} -> forecast.values
```

## 5. Core Data Models, Schemas, and State

### Core Forecasting & Postprocessing Models
- **`TimeSeries`** (`crate::core`, re-exported in `src/lib.rs`): Holds aligned `chrono::DateTime<Utc>` timestamps (`timestamps()`), primary target values (`primary_values()`), and optional exogenous regressor columns (`TimeSeries::univariate` constructs single-target series).
- **`Forecast`, `ForecastConstraint`, `ConstrainedForecast`** (`crate::core`): Point forecast vectors with optional prediction interval bounds and post-hoc constraint enforcement.
- **`Forecaster`** (`crate::models`): Core model trait exposing `fit`, `predict`, `fit_predict`, and optional `exog_coefficients` and `serde` JSON hooks (`to_json`, `from_json`). `BoxedForecaster` provides dynamic dispatch for `ModelRegistry`.
- **ETS & Validation Configs**: `ETSSpec` (error, trend, seasonal specification), `ModelPool` (`Reduced`, `Complete`, `DampedTrendOnly`, `MatchErrorSeasonal`), `CVConfig`, `CVResults`, `BootstrapConfig`, `AccuracyMetrics`, and `ResidualDiagnostics`.
- **Postprocessing Types (`postprocess` feature)**: `PointForecasts`, `PredictionIntervals`, `QuantileForecasts`, `BacktestConfig`, `ConformalMethod`, `PostProcessor`, and paired predictor-result types (`ConformalPredictor` + `ConformalResult`, `IDRPredictor` + `IDRResult`, `QRAPredictor`, `NormalPredictor` + `NormalResult`, `HistoricalSimulator` + `HistoricalSimResult`).

### Streaming Anomaly State Contracts (`src/anomaly/mahalanobis.rs`, `src/anomaly/parade.rs`)

```rust
pub enum ScatterMode { /* Shrinkage or low-rank factor regularization */ }

pub struct MahalanobisConfig { /* k, alpha, scatter, guard_p, pot_level */ }

#[derive(Clone, Copy, Debug, Default)]
pub struct AnomalyOutput {
    pub d2: Option<f64>, // None during warmup or after blank()
    // calibrated chi-square and GPD tail p-values and anomaly indicators
}

pub struct Parade {
    // base: LaplaceForecaster, k: usize, ring: VecDeque<Vec<GaussianMixture>>,
    // z: Vec<Option<f64>>, pit: Vec<Option<f64>>, pending_one_step: Option<GaussianMixture>
}

pub struct MahalanobisScorer {
    // cfg: MahalanobisConfig, k_effective: usize, streaming mu, Sigma,
    // null moments, POT exceedance buffer, last: AnomalyOutput
}

pub struct MahalanobisDetector { /* parade: Parade, scorer: MahalanobisScorer */ }
```

**State Invariants:**
- **Parade Warmup**: For horizon `k` (typical `1..32`), `Parade::z()` and `Parade::pit()` have length `k`; index `m - 1` holds the `m`-step-ahead surprise issued `m` ticks earlier and remains `None` until `m` ticks have elapsed. Consequently, `MahalanobisDetector` yields `d2: None` for the first `k - 1` ticks (`detector_warmup_returns_none`).
- **Non-Finite Isolation**: When `Parade::observe(y)` receives `NaN` or infinite `y`, the observation is skipped without corrupting `LaplaceForecaster` or the `VecDeque` ring buffer, and `MahalanobisScorer::blank()` clears current-tick output.
- **Concatenated Z-Bank Support**: `MahalanobisScorer::with_k(k_effective, cfg)` decouples vector length from `cfg.k` so multi-engine detectors can score concatenated `num_engines * k` z-vectors.

### Reference Fixture and Baseline Schemas
- **Coverage Baseline (`.planning/baselines/coverage.json`)**: JSON object with `provenance` (`git_sha`, `timestamp_iso`, `rustc_version`, `cargo_llvm_cov_version`, `host_cpu`, `host_os`, `active_features`) and `coverage` (`metric = "line"`, `invocation`, `lines_total = 77767`, `lines_covered = 71112`, `lines_percent = 91.44`, `ratchet_floor_percent = 90.4`).
- **Criterion Baseline (`.planning/baselines/criterion.json`)**: JSON object with `provenance` and `benchmarks` array of `{ name, profile, median_ns, mad_ns }` covering 13+ benchmark scenarios (including `auto_arima_fit_predict_n200`, `auto_ets_fit_predict_n200_p12`, `auto_theta_fit_predict_n200`, `naive_fit_predict_n200`, `croston_fit_predict_n200`, `auto_ensemble_fit_predict_n200`, `laplace_fit_predict_n200`, plus `batch100` variants).
- **Accuracy & Exogenous Reference Fixtures**: JSON datasets in `validation/data/statsforecast_reference.json`, `validation/data/outlier_sf_reference.json`, `tests/data/m4_outliers.json`, `tests/reference/arima_exog_reference.json`, `tests/reference/mfles_exog_reference.json`, `tests/reference/naive_exog_reference.json`, and `tests/reference/test_data_exog.json`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

`anofox-forecast` has no network server, HTTP routes, or standalone CLI binary; its external interfaces consist of the Rust library API, the WebAssembly JavaScript package API, `serde` model serialization formats, and offline validation scripts.

### Public Rust API Surface (Inspected Modules)

| Module File | Symbol | Exact Signature or Contract |
| :--- | :--- | :--- |
| `src/error.rs` | `ForecastError`, `Result` | `pub enum ForecastError { EmptyData, InsufficientData { needed, got, hint }, ... }` (`Clone`, `PartialEq`, `thiserror::Error`) |
| `src/batch.rs` | `auto_ets` | `pub fn auto_ets(values: &[Vec<f64>], period: usize, horizon: Option<usize>, pool: Option<ModelPool>) -> Vec<Result<(Forecast, ETSSpec)>>` |
| `src/batch.rs` | `ets` | `pub fn ets(values: &[Vec<f64>], spec: ETSSpec, period: usize, horizon: Option<usize>) -> Vec<Result<Forecast>>` |
| `src/batch.rs` | `mfles` | `pub fn mfles(values: &[Vec<f64>], period: usize, horizon: Option<usize>) -> Vec<Result<Forecast>>` |
| `src/simd.rs` | Reductions | `sum`, `sum_of_squares`, `dot`, `mean`, `variance`, `variance_sample`, `stddev`, `max`, `min` (`&[f64] -> f64`) |
| `src/simd.rs` | Distances & Ops | `squared_distance`, `l1_distance`, `add`, `sub`, `mul`, `div`, `scale`, `correlation`, `autocorrelation`, `zscore`, `minmax_normalize` |
| `src/anomaly/parade.rs` | `Parade` | `wrap(base, k)`, `fit_and_wrap(base, series, k)`, `observe(y)`, `z()`, `pit()`, `k()`, `forecast_dist(h)`, `base()`, `pending_one_step()` |
| `src/anomaly/mahalanobis.rs` | `MahalanobisConfig` | `new(k)`, `with_alpha(f64)`, `with_scatter(ScatterMode)`, `with_guard_p(f64)`, `with_pot_level(f64)` |
| `src/anomaly/mahalanobis.rs` | `MahalanobisScorer` | `new(cfg)`, `with_k(k_effective, cfg)`, `score_z(z, nlp) -> AnomalyOutput`, `blank()`, `last() -> &AnomalyOutput` |
| `src/anomaly/mahalanobis.rs` | `MahalanobisDetector` | `fit_and_wrap(base, series, cfg)`, `observe(y)`, `state() -> &AnomalyOutput` |
| `src/anomaly/chi2.rs` | Chi-Square | `pub fn chi2_sf(x: f64, dof: f64) -> f64`; `pub fn chi2_ppf(p: f64, dof: f64) -> f64` |
| `src/anomaly/gpd.rs` | GPD Tail | `pub fn gpd_fit_pwm(exceedances: &[f64]) -> (f64, f64)`; `pub fn gpd_sf(e: f64, gamma: f64, sigma: f64) -> f64` |
| `src/anomaly/linalg.rs` | Small-Matrix LA | `cholesky(a, n, jitter)`, `mahal2(l, v)`, `top_eig(a, n)`, `top_factors(a, n, r)`, `solve_sym(a, b)` |

### WebAssembly JavaScript & Serialization Interfaces
- **JavaScript API** (`crates/anofox-forecast-js/Cargo.toml`, `crates/anofox-forecast-js/package.json`, `js/package.json`, `README.md`): Published as the npm package `anofox-forecast` under the `sipemu` scope. Exports async `init()`, `TimeSeries(values: number[])`, `AutoForecaster`, and `AutoEnsembleForecaster`, exposing `fit(ts)`, `predict(horizon)`, and `forecast.values`.
- **Serialization Protocol (`serde` feature)**: Models implement `to_json()` and `from_json()` via `serde_json`, with optional compact binary encoding via `bincode`.
- **Offline Reference Generation Scripts**: Python utilities `scripts/generate_nixtla_reference.py`, `scripts/generate_ruptures_fixtures.py`, `scripts/fred_laplace_bakeoff.py`, and `scripts/m5_laplace_bakeoff.py` generate and compare cross-library reference JSON artifacts.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Streaming Multi-Horizon Mahalanobis Anomaly Detection
Implemented across `src/anomaly/parade.rs`, `src/anomaly/mahalanobis.rs`, `src/anomaly/linalg.rs`, `src/anomaly/chi2.rs`, and `src/anomaly/gpd.rs` (documented in `docs/ANOMALY_PLAN.md`), the detector monitors multi-step forecast calibration in constant memory per tick:

```rust
fn detector_tick(parade: &mut Parade, scorer: &mut MahalanobisScorer, y: f64) -> Result<AnomalyOutput> {
    if !y.is_finite() {
        scorer.blank();
        return Ok(*scorer.last());
    }
    let nlp = parade.pending_one_step().map(|dist| neg_log_prob(dist, y));
    parade.observe(y)?; // matures PIT and z[0..k], updates LaplaceForecaster, pushes new k-vector
    if parade.z().iter().any(|opt| opt.is_none()) {
        scorer.blank(); // warmup: wait until all k horizons mature
        return Ok(*scorer.last());
    }
    let z_vec: Vec<f64> = parade.z().iter().map(|opt| opt.unwrap()).collect();
    Ok(scorer.score_z(&z_vec, nlp))
}
```

1. **Parade Surprise Extraction (`src/anomaly/parade.rs`)**: At each finite observation `y`, for every horizon `m` in `1..=k` whose predictive `GaussianMixture` issued `m` ticks ago sits in the `VecDeque`, evaluate the mixture CDF to obtain the probability integral transform `pit[m - 1]` (distributed `Uniform(0, 1)` under calibration) and transform it via `standard_normal_quantile` into standard-normal surprise `z[m - 1]`. Mixture moments use `mixture_moments`: `mean = sum(w_i * mu_i)` and `std = sqrt(sum(w_i * (sigma_i^2 + mu_i^2)) - mean^2)`. Then feed `y` into `base` (`LaplaceForecaster`) and enqueue `base.forecast_dist(k)`.
2. **Mahalanobis Distance & Scatter Regularization (`src/anomaly/mahalanobis.rs`, `src/anomaly/linalg.rs`)**: `MahalanobisScorer::compute_d2` centers `v = z - mu` and evaluates `d2 = v^T * Sigma^-1 * v` under the configured `ScatterMode` to stabilize near-singular covariance:
   - `cholesky(a, n, jitter)` computes lower-triangular `L` (`L * L^T ~= A`), clamping diagonal pivots with `jitter` if needed.
   - `mahal2(l, v)` solves `L * u = v` by forward substitution and returns `||u||^2`, avoiding explicit matrix inversion.
   - `top_factors(a, n, r)` extracts up to `r` dominant eigenpairs via deflated power iteration (`top_eig`, initialized with a deterministic uniform vector plus small index tilt to break ties) and terminates early once an eigenvalue drops below `0.01` of the mean diagonal.
   - `solve_sym` solves small symmetric positive-definite linear systems via Cholesky plus forward and back substitution.
3. **Chi-Square & Peaks-Over-Threshold Tail Calibration (`src/anomaly/chi2.rs`, `src/anomaly/gpd.rs`)**:
   - `chi2_sf(x, dof)` computes upper-tail probability `Q(dof * 0.5, x * 0.5)` using regularized lower incomplete gamma series `gser(a, x)` when `x < a + 1.0` and continued fraction `gcf(a, x)` when `x >= a + 1.0`, supporting fractional `dof`. `chi2_ppf(p, dof)` inverts `1.0 - chi2_sf(x, dof) = p` via bisection to `< 1e-6` error. Log-gamma `lgamma` wraps OS math intrinsics on Unix and Windows and falls back to Cody-Hillstrom 9-term `lgamma_lanczos` (`G = 7.0`, reflection formula for `x < 0.5`) on WASM and other targets.
   - Extreme `d2` exceedances above the POT threshold (`pot_level`) fit a Generalized Pareto Distribution `(gamma, sigma)` via Hosking-Wallis probability-weighted moments (`gpd_fit_pwm`, clamping `gamma` for numerical stability). `gpd_sf(e, gamma, sigma)` evaluates `exp(-e / sigma)` near `gamma == 0`, `(1.0 + gamma * e / sigma)^(-1.0 / gamma)` otherwise, and `0.0` beyond finite upper support `sigma / |gamma|` when `gamma < 0`.
4. **Huberized State Update**: After scoring `z` (and optionally combining the 1-step `nlp` deep-evidence channel), `score_z` down-weights anomalous updates via `alpha` and `guard_p` before updating running `mu`, `Sigma`, and null moments so outliers do not poison the baseline distribution.

### 7.2 SIMD Vector Acceleration (`src/simd.rs`)
Public routines accept `&[f64]` slices, convert inputs via `to_f32` into `trueno::Vector` (`f32` SIMD lanes), execute vectorized reductions or element-wise arithmetic, and convert vector outputs back via `to_f64`. Exceptions and invariants:
- `l1_distance` intentionally uses scalar `f64` arithmetic because `f64` to `f32` conversion overhead outweighs SIMD gains for `sum(|a[i] - b[i]|)`.
- Slice lengths that are not multiples of 4 (tested at 3, 5, 7, 9, 13, 23) handle scalar tails cleanly; `f32` accumulation guarantees `< 1e-4` agreement with naive `f64` reference formulas for `correlation` and `autocorrelation`.
- `variance` uses divisor `n`; `variance_sample` applies Bessel correction `n - 1`; `stddev` is `variance(data).sqrt()`.

### 7.3 Batch Forecasting and Shared Factorization (`src/batch.rs`)
- **`batch::mfles`**: Short-circuits empty input slices; reads shared series length `n = values[0].len()` and `h = horizon.unwrap_or(period)`; builds the Fourier design matrix `X`, computes `X^T * X`, and computes its Cholesky factor once across the entire batch, saving `O(k^2 * n)` operations per series (`k = 2 * fourier_order`).
- **`batch::auto_ets` & `batch::ets`**: Build deterministic daily timestamps via `make_timestamps(n)` anchored at `2020-01-01T00:00:00Z`. `auto_ets` shares candidate specification generation under `pool.unwrap_or(ModelPool::Complete)` while fitting each series independently; `ets` bypasses selection entirely. Both switch between `rayon` parallel iteration (`parallel` feature) and sequential iteration at compile time.

### 7.4 Forecasting Model Families & Leakage Guards (`README.md`, `src/lib.rs`)
- **`RegressionForecaster`**: Wraps 11 `anofox-regression` backends (OLS, Ridge, ElasticNet, Quantile, WLS, RLS, Tweedie, Poisson, BLS, NNLS, Dynamic) with auto-lag selection (AIC and BIC), differencing, and recursive multi-step rollouts; `RecursiveFeature` recomputes rolling statistics (mean, std, var, min, max, median, sum, EWM) from the rolling history buffer at every step with an enforced `lag >= 1` leakage guard.
- **Decomposition & Filters**: `Stl` (`StlBuilder`) accelerates LOESS smoothing using running-sum moving averages and precomputed tricube kernels; companion decompositions include `MSTL`, `FourierSeasonality`, `DummySeasonality`, `SeasonalDifference`, `HodrickPrescottFilter`, `cf_filter`, `bk_filter`, `hamilton_filter`, `fractional_difference`, `find_min_fractional_d`, `PiecewiseLinearTrend`, `PolynomialTrend`, `ExponentialTrend`, and `LogisticTrend`.
- **Hierarchical Reconciliation**: `HierarchyTree` supports bottom-up, top-down, MiddleOut, MinTrace OLS, MinTrace Shrink (Ledoit-Wolf), and sparse `MinTraceVariance` and `MinTraceStruct` reconciliation avoiding dense `N * N` covariance matrices for 100k+ series.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters and Policies

| Source File | Setting or Knob | Default or Policy | Effect |
| :--- | :--- | :--- | :--- |
| `Cargo.toml` | `default` features | `["postprocess"]` | Enables `faer` and `anofox-regression`; `parallel`, `serde`, `distributional`, `anomaly`, `forecastability`, `seasonal-detection`, `js` are opt-in |
| `src/anomaly/mahalanobis.rs` | `MahalanobisConfig` | `k`, `alpha`, `scatter`, `guard_p`, `pot_level` | Controls parade horizon, EWMA rate, scatter regularization, Huber guard probability, and POT exceedance level |
| `codecov.yml` | Coverage gates | Project `auto` (1% threshold), patch `70%` | Enforces CI coverage stability alongside `.planning/baselines/coverage.json` ratchet floor `90.4%` |
| `deny.toml` | Supply-chain audit | Permissive licenses only; crates.io only | Denies copyleft and unknown registries; warns on duplicate versions; ignores 4 tracked advisories (`RUSTSEC-2024-0436`, `RUSTSEC-2025-0141`, `RUSTSEC-2026-0204`, `RUSTSEC-2026-0543`) |
| `.beads/config.yaml`, `.planning/config.json` | Repo workflow state | `.beads/metadata.json` (`beads.db`, `issues.jsonl`) | Issue tracking and agentic planning metadata; overridable via `BD_*` and `BEADS_*` environment variables |

### Error Taxonomy and Edge-Case Handling
- **Typed Error Contract (`src/error.rs`)**: `ForecastError` derives `thiserror::Error`, `Debug`, `Clone`, and `PartialEq`, returning descriptive messages (e.g., `ForecastError::EmptyData` formats as `"empty input data"`; `ForecastError::InsufficientData { needed, got, hint }` formats as `"insufficient data: need at least {needed}, got {got}"` plus optional hint).
- **Panic vs `Result` Boundaries**: High-level model fitting, batch routines, and `Parade` return `Result<T, ForecastError>`. Low-level element-wise SIMD primitives in `src/simd.rs` (`add`, `sub`, `mul`, `div`, `dot`, `correlation`) panic on mismatched input slice lengths.
- **Boundary Conditions**:
  - `simd::zscore(&[])` returns empty `Vec`; `simd::zscore(&[x])` returns `vec![x]` unchanged.
  - `batch::mfles(&[], period, horizon)` returns an empty `Vec`.
  - `chi2_sf(0.0, dof)` returns `1.0`; `chi2_sf(f64::INFINITY, dof)` returns `0.0`.
  - `gpd_sf` clamps probabilities beyond negative-shape finite support `sigma / |gamma|` to `0.0`.
  - `Parade::observe` ignores non-finite values without advancing state corruption.
  - Compiling with `--features parallel` for `wasm32` fails immediately via `compile_error!` in `src/lib.rs`.

### Packaging and Continuous Integration
Six GitHub Actions workflows automate verification and release: `.github/workflows/ci.yml` (build, clippy, unit and integration tests, coverage), `.github/workflows/accuracy.yml` (statistical parity checks against `validation/data/statsforecast_reference.json` and `tests/reference/arima_exog_reference.json`), `.github/workflows/bench.yml` (Criterion comparisons against `.planning/baselines/criterion.json`), `.github/workflows/wasm-size.yml` (WASM footprint against `.planning/baselines/wasm_size.json`), `.github/workflows/npm.yml` (npm package release per `docs/npm_release.md`), and `.github/workflows/deploy-playground.yml` (browser demo deployment).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Test, Benchmark, and Audit Commands

```bash
# Default build and test suite (postprocess enabled by default)
cargo test --package anofox-forecast

# Full feature matrix test (matches .planning/baselines/coverage.json active_features)
cargo test --package anofox-forecast --all-features

# Line coverage verification (ratchet floor 90.4%)
cargo llvm-cov --package anofox-forecast --all-features --json --summary-only

# Supply-chain license and advisory audit (deny.toml)
cargo deny check

# Criterion benchmarks (benches/baseline_suite.rs, benches/arima_benchmark.rs)
cargo bench --bench baseline_suite

# WASM compilation check (must omit parallel feature; enable js feature)
cargo check --package anofox-forecast --target wasm32-unknown-unknown --no-default-features --features js,postprocess
```

Additional developer tasks and example runners (such as `--example quickstart`, `--example anomaly_detection --features anomaly`, and `--example serialization --features serde` declared in `Cargo.toml`) are orchestrated through `Makefile`.

### Ordered Reimplementation Steps
1. **Scaffold Workspace & Core Primitives**: Create `Cargo.toml` with the 9 feature flags, `src/error.rs` (`ForecastError`, `Result`), `src/lib.rs` (module tree, WASM `compile_error!`, `prelude`), and `crate::core` (`TimeSeries`, `Forecast`, `ForecastConstraint`).
2. **Implement SIMD & Math Foundations**: Build `src/simd.rs` wrapping `trueno::Vector` (`to_f32`, `to_f64`, reductions, distances with scalar `l1_distance`, element-wise ops, `correlation`, `autocorrelation`, `zscore`, `minmax_normalize`) and validate non-multiple-of-4 slice lengths.
3. **Implement Decomposition, Features, and Model Trait**: Build `crate::features`, `crate::transform`, `crate::seasonality` (`Stl`, `MSTL`, filters, trends), and the `Forecaster` trait across baseline, exponential smoothing (`ETS`, `AutoETS`), ARIMA, Theta, intermittent demand, MFLES, and `RegressionForecaster` (`lag >= 1` guard).
4. **Add Batch Orchestration & Hierarchy**: Implement `src/batch.rs` (`make_timestamps`, `auto_ets`, `ets`, Cholesky-cached `mfles`) with conditional `rayon` parallelism, plus `crate::hierarchy` (`HierarchyTree`, sparse MinTrace).
5. **Add Evaluation, Postprocessing, and Distributional Forecasters**: Implement `crate::utils` (`cross_validate`, `bootstrap_forecast`, `calculate_metrics`), `crate::validation` (`diagnose_residuals`), `crate::postprocess` (`ConformalPredictor`, `IDRPredictor`, `QRAPredictor`), and `LaplaceForecaster` (`distributional`).
6. **Implement Streaming Anomaly Stack**: Build `src/anomaly/chi2.rs`, `src/anomaly/gpd.rs`, `src/anomaly/linalg.rs`, `src/anomaly/parade.rs`, `src/anomaly/mahalanobis.rs`, and `src/anomaly/mod.rs`, verifying SciPy chi-square parity, PWM GPD recovery, Cholesky reconstruction, and `k - 1` tick warmup invariants.
7. **Wire WASM Bindings & Cross-Library Verification**: Implement `crates/anofox-forecast-js/Cargo.toml` and `crates/anofox-forecast-js/package.json`, run `benches/baseline_suite.rs` and `crates/anofox-bench-harness/Cargo.toml`, and validate numerical parity against `validation/data/statsforecast_reference.json`, `tests/data/m4_outliers.json`, and `tests/reference/arima_exog_reference.json`.

### Grounded Source Provenance
- **Manifests & Configs**: `Cargo.toml`, `crates/anofox-forecast-js/Cargo.toml`, `crates/anofox-forecast-js/package.json`, `crates/anofox-bench-harness/Cargo.toml`, `js/package.json`, `validation/pyproject.toml`, `Makefile`, `codecov.yml`, `deny.toml`, `.beads/config.yaml`, `.beads/metadata.json`, `.planning/config.json`, `.planning/baselines/coverage.json`, `.planning/baselines/criterion.json`, `.planning/baselines/wasm_size.json`.
- **Inspected Rust Modules & Symbols**: `src/lib.rs` (`prelude`, `ForecastError`, `Result`); `src/error.rs` (`ForecastError`, `error_messages_are_descriptive`, `errors_are_clonable_and_comparable`); `src/batch.rs` (`make_timestamps`, `auto_ets`, `ets`, `mfles`); `src/simd.rs` (`to_f32`, `to_f64`, `sum`, `sum_of_squares`, `dot`, `mean`, `variance`, `variance_sample`, `stddev`, `max`, `min`, `squared_distance`, `l1_distance`, `add`, `sub`, `mul`, `div`, `scale`, `correlation`, `autocorrelation`, `zscore`, `minmax_normalize`); `src/anomaly/mod.rs`; `src/anomaly/chi2.rs` (`gser`, `gcf`, `chi2_sf`, `chi2_ppf`, `lgamma`, `lgamma_lanczos`); `src/anomaly/gpd.rs` (`gpd_fit_pwm`, `gpd_sf`); `src/anomaly/linalg.rs` (`cholesky`, `mahal2`, `top_eig`, `top_factors`, `solve_sym`); `src/anomaly/parade.rs` (`Parade`, `wrap`, `fit_and_wrap`, `observe`, `z`, `pit`, `k`, `forecast_dist`, `base`, `pending_one_step`, `mixture_moments`); `src/anomaly/mahalanobis.rs` (`ScatterMode`, `MahalanobisConfig`, `with_alpha`, `with_scatter`, `with_guard_p`, `with_pot_level`, `AnomalyOutput`, `MahalanobisScorer`, `with_k`, `score_z`, `blank`, `last`, `compute_d2`, `MahalanobisDetector`).
- **Docs, Benches, Scripts, CI, & Fixtures**: `README.md`, `docs/API_REFERENCE.md`, `docs/ANOMALY_PLAN.md`, `docs/SOTA_POSITIONING.md`, `docs/npm_release.md`, `benches/arima_benchmark.rs`, `benches/baseline_suite.rs`, `benches/bootstrap_benchmark.rs`, `scripts/generate_nixtla_reference.py`, `scripts/generate_ruptures_fixtures.py`, `scripts/fred_laplace_bakeoff.py`, `scripts/m5_laplace_bakeoff.py`, `tests/data/m4_outliers.json`, `tests/reference/arima_exog_reference.json`, `tests/reference/mfles_exog_reference.json`, `tests/reference/naive_exog_reference.json`, `tests/reference/test_data_exog.json`, `validation/data/statsforecast_reference.json`, `validation/data/outlier_sf_reference.json`, `validation/cpp_theta_reference/README.md`, `.github/workflows/ci.yml`, `.github/workflows/accuracy.yml`, `.github/workflows/bench.yml`, `.github/workflows/wasm-size.yml`, `.github/workflows/npm.yml`, `.github/workflows/deploy-playground.yml`.