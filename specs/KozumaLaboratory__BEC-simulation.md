# KozumaLaboratory/BEC-simulation — Reimplementation Specification

- **Rank**: 86
- **Repository**: `KozumaLaboratory/BEC-simulation`
- **URL**: https://github.com/KozumaLaboratory/BEC-simulation
- **Commit / Snapshot**: `54f7188a2273278ccb3c4cea5bf585929b8515f8` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`SpinorBEC.jl` (`KozumaLaboratory/BEC-simulation`) is a general-purpose Julia physics simulation package for solving the spinor Gross–Pitaevskii equation (GPE) for Bose–Einstein condensates with arbitrary integer spin $F$ ($2F + 1$ Zeeman sublevels) in 1D, 2D, and 3D on CPU and CUDA GPU hardware. Spatial dimensionality $N$ is handled parametrically through Julia type parameters and `CartesianIndices` without dimension-specific solver forks.

Core capabilities include:
- Arbitrary-$F$ spin algebra, Clebsch–Gordan higher-rank tensor interactions ($S = 0, 4, 6, \ldots$), and polyhedral state classification verified through $F = 12$, targeting $^{151}\text{Eu}$ ($F = 6$, 13 components) alongside $^{162}\text{Dy}$, $^{87}\text{Rb}$, alkalis, alkaline earths, Yb, Cr, Er, and metastable $\text{He}^*$.
- Composable physics terms: kinetic, optical and magnetic traps, linear and quadratic Zeeman, spatially varying magnetic fields, contact ($c_0, c_1$), 6-FFT dipolar interactions (periodic, zero-padded, quasi-2D), beyond-mean-field Lee–Huang–Yang (LHY) corrections, Raman coupling, light shifts, Coriolis rotation, magnetic gradients, and three-body or dipolar loss.
- Multiple equations of motion (`spinor`, Larmor-following `rotating_basis`, `binary`, `scalar_egpe`) and composable step modifiers (stochastic GPE `sgpe`, `projected_gp`, `photon_scattering`, `absorbing_boundary`, `adaptive_dt`, and Truncated Wigner Approximation `twa` ensembles).
- Self-contained validation via redundant reference oracles, automated architectural state documentation (`docs/STATE.md`), and manuscript figure emitters.

**Explicit Non-Goals**: Experiment authoring in YAML or TOML is unsupported; runs are defined exclusively as typed Julia `PipelineConfig` code. Generated JSON snapshots exist solely to record resolved conditions for provenance and resumption. The core package embeds neither a database nor a standing HTTP API server.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly Julia (MIT licensed, 1,742 Julia files) with auxiliary Bash (122 files, e.g., `scripts/build_paper_latex.sh`), Python (79 files for manuscript plotting emitters), and TypeScript tooling. `Manifest.toml` (format `2.0`, project hash `c3b7d576fff41e48df10996faa74ae6871446ae2`) pins **Julia `1.12.6`**, and `.JuliaFormatter.toml` enforces Blue style (4-space indentation, 100-column margin, Unix line endings, `always_for_in = true`, `trailing_comma = true`).

| Dependency | Version (`Manifest.toml`) | Role |
|---|---|---|
| `FFTW`, `AbstractFFTs` | `1.10.0`, `1.5.0` | CPU spectral transforms (`FFTW_jll` `3.3.11+0`, optional `MKL_jll` `2025.2.0+0`) |
| `LinearAlgebra` | `1.12.0` (stdlib) | Dense spinor algebra backed by `OpenBLAS_jll` `0.3.29+0` |
| `CUDA`, `KernelAbstractions`, `GPUArrays` | `5.11.0`, `0.9.41`, `11.4.1` | Native GPU kernels, CUFFT, `Adapt` `4.5.2`, `Atomix` `1.1.3`, `BFloat16s` `0.6.1`, `NVTX` `1.0.3` |
| `JLD2`, `FileIO`, `CodecZlib`, `CodecZstd` | `0.5.15`, `1.18.0`, `0.7.8`, `0.8.7` | Compressed binary checkpoints, wavefunctions, and column-density frame archives |
| `JSON`, `Parsers`, `OrderedCollections` | `0.21.4`, `2.8.3`, `1.8.1` | Run-snapshot serialization (`config.json`) and campaign result aggregation |
| `LogExpFunctions`, `OpenSpecFun_jll` | `0.3.29`, `0.5.6+0` | Special functions (including quasi-2D `erfcx` DDI kernel) |
| `Random123`, `RandomNumbers` | `1.7.1`, `1.6.0` | Deterministic seeded RNG streams for TWA and stochastic GPE trajectories |
| `PrecompileTools`, `PackageCompiler` | `1.3.3`, `2.3.0` | Startup precompilation (`src/precompile.jl`) and production sysimage builds |
| `BenchmarkTools`, `PrettyTables`, `LaTeXStrings` | `1.8.0`, `3.3.2`, `1.4.0` | Performance baselines (`bench/baseline.json`) and formatted diagnostics |
| `DelimitedFiles`, `Printf`, `Dates`, `Test`, `Pkg`, `InteractiveUtils` | Julia `1.11.0`–`1.12.1` stdlibs | TSV and CSV table handling, CLI reporting, reflection, and tiered testing |

Optional package extensions support CUDA, Makie visualization, HTTP integration, and VTK export. `StaticArrays` provides fixed-size `SMatrix` spin operators.

## 3. Architecture, Directory Layout, and Module Structure

`src/SpinorBEC.jl` is a thin top-level umbrella (~100 LOC) that loads subsystem umbrellas in strict dependency order so every component compiles against a single flat package namespace while keeping concerns modular. Layer 1 (`src/model.jl`, `src/model/specs.jl`) represents resolved physics as an immutable value (`Model`) mediating between Julia experiment definitions and runtime `Workspace` construction so that parameter parsing occurs in exactly one place. Note that `docs/reference/architecture.md` is a historical snapshot frozen on 2026-05-11; `docs/STATE.md` (generated by `scripts/generate_state.jl`) and `docs/index.md` are the authoritative live indexes.

| File Path | Subsystem & Responsibilities |
|---|---|
| `src/SpinorBEC.jl` | Root module umbrella; imports `JSON`; exports hardware calibration API and re-exports subsystem public surfaces |
| `src/foundation.jl` | Dependency-ordered core types: `_realdot`, waveforms, `Grid`, `AbstractPotential`, spin and atom structs, interactions, Zeeman, FFT caches, DDI buffers, `Workspace`, Clebsch–Gordan, uniform spin rotation |
| `src/hamiltonian.jl` | Contact `c`–`g` coefficient algebra, spin-mixing and singlet-pair and tensor kernels, 6-FFT and padded DDI, LHY tables and `full_bdg`, trap, Zeeman, magnetic gradient, Raman, loss, and `H_TERMS_CANONICAL_ORDER` |
| `src/solvers.jl` | ITP ground-state solver (adaptive, checkpointed, multistart, $J_z$-constrained), Sobolev-preconditioned LBFGS, real-time Strang and Yoshida integrators, adaptive `dt`, 1D and 2D continuation, TWA, binary GP |
| `src/analysis.jl` | Density, spin, energy, currents, vorticity, phase-twist superfluid fraction $f_s$, 3D vortex lines, stripe FFTs, dipolar TF aspect ratio, Sinatra TWA diagnostics, Majorana stars, TOF, topology, Bogoliubov scans |
| `src/model.jl`, `src/model/specs.jl` | Layer 1 resolved physics `Model` value types, single-path `config_to_model` resolution, `Admission` tracking, and `make_workspace(::Model)` realization |
| `src/workflow/validation/specs.jl`, `src/workflow/experiments/analyzers/spectroscopy.jl` | Declarative workflow validation specifications and spectroscopy experiment analyzers |
| `src/validation.jl` | Gated-redundancy diff oracles (`reference_rhs`, `dumb_reference`), validation matrix, and Matsui Fig. 4B reporting |
| `src/manuscript.jl` | Figure-rendering subsystem emitting CSV, Python, and TikZ outputs keyed by `(paper, FIG-N)` |
| `src/precompile.jl` | `PrecompileTools` workload caching common method specializations |
| `scripts/cli.jl`, `scripts/generate_state.jl`, `scripts/preflight_invariants.jl`, `scripts/reduce_result_backlog.jl` | CLI dispatcher, code-derived `docs/STATE.md` generator, fast invariant checker, and safe JLD2 backlog pruner |
| `scripts/build_sysimage.jl`, `scripts/build_sysimage_full.jl`, `scripts/build_sysimage_matsui.jl`, `scripts/_sysimage_precompile_full.jl`, `scripts/_sysimage_precompile_matsui.jl` | `PackageCompiler` builders and realistic precompile workloads (CPU, full CUDA, and Matsui Fig. 4B production paths) |
| `scripts/klaus2022_reproduce.jl`, `scripts/klaus2022_reanalyse.jl` | $^{162}\text{Dy}$ magnetostir stripe reproduction and single-pass offline FFT reanalysis |
| `scripts/eu_adiabatic_window.jl`, `scripts/eu_kappa_edh_winding.jl`, `scripts/eu_adiabatic_ramp_protocol.jl`, `scripts/eu_bscan_pinned_continuation.jl`, `scripts/eu_kappa_ramp_protocol.jl`, `scripts/eu_torque_protocol.jl` | $^{151}\text{Eu}$ ($F = 6$) adiabaticity bounds, EdH vortex winding extraction, ramp, continuation, and torque drivers |
| `scripts/eu334/ed_growth_probe.jl`, `scripts/eu334/window.jl`, `scripts/eu334/classify.jl`, `scripts/eu334/nucleate.jl`, `scripts/eu334/nucleation_bifurcation.jl`, `scripts/eu_hysteresis/loop_width.jl`, `scripts/eu_hysteresis/branch_continuation.jl`, `scripts/eu_hysteresis/branch_stability.jl` | $^{151}\text{Eu}$ nucleation growth probes, reference window comparison, and self-calibrating hysteresis loop-width pipelines |
| `refs/klaus2022.toml`, `refs/matsui2025.toml`, `refs/miyazawa2021.toml`, `refs/tsubame4_points.toml`, `bench/baseline.json`, `scripts/build_paper_latex.sh` | Experimental literature parameter tables, TSUBAME4 cluster points, benchmark baselines, and LaTeX manuscript builder |
| `docs/STATE.md`, `docs/index.md`, `docs/api/index.md`, `docs/architecture/rotating_basis.md`, `docs/architecture/sweep_view.md`, `docs/campaign/prior_art/architecture_pruning.md`, `docs/manuscript/README.md`, `runs/README.md`, `CONTRIBUTING.md` | Live architecture specs, campaign manifests (`runs/eu151_edh_v2/README.md`, `runs/eu_barnett_redo/README.md`, `runs/eu_robust_factorial/README.md`, `runs/klaus_quench_long_time_ensemble/README.md`, `runs/l4_k3_ladder/README.md`, `runs/matsui_fit/README.md`, `runs/measurement_R3x_eu/README.md`, `runs/saito_li_torus/README.md`, `runs/verification_suite/README.md`, `runs/yan_li_saito_f1_torus_gs/README.md`, `runs/yls_barnett_f6/README.md`), and historical archive notes (`docs/archive/README.md`) |

## 4. Entry Points and Execution Flow

The package exposes two primary execution surfaces: an embedded Julia experiment API and operational CLI scripts.

1. **Julia Library API (`src/SpinorBEC.jl`)**:
   - **High-level experiment pipeline**: Construct `PipelineConfig([GroundStateStep(...), DynamicsStep(...)])`, wrap with `Experiment(cfg)`, inspect via `inspect_config(cfg)`, execute via `run!(exp)` (or broadcast `run!.(experiments)` for sweeps), query observables such as `Fz_t(exp)`, and serialize a resumable snapshot via `write_run!(exp)`. Standalone Julia definition files or saved JSON snapshots execute via `run_experiment(path)`.
   - **Low-level solver API**: Build `GridConfig` -> `make_grid` -> `spin_matrices(F)` -> `InteractionParams` -> `ZeemanParams` -> `SimParams` -> `make_workspace` (or `make_workspace(::Model)`), then call `find_ground_state`, `find_ground_state_lbfgs`, `split_step!`, or `run_simulation!`.
   - **Manuscript API (`src/manuscript.jl`)**: `render_manuscript_figure` and `list_manuscript_figures`.
2. **CLI and Campaign Scripts**:
   - `scripts/cli.jl`: General operational entry point (including `figure ...` subcommands for manuscript rendering).
   - `scripts/generate_state.jl`: `main()` introspects `src/SpinorBEC.jl` and peer source trees to regenerate or verify (`--check`) `docs/STATE.md`.
   - `scripts/preflight_invariants.jl`: Runs fast physics invariants on `_tiny_polar_ws_1d` before larger jobs.
   - `scripts/reduce_result_backlog.jl`: `main()` audits and optionally deletes stale `result.jld2` payloads under a target root.
   - Campaign runners: `scripts/klaus2022_reproduce.jl`, `scripts/klaus2022_reanalyse.jl`, `scripts/eu_adiabatic_window.jl`, `scripts/eu_kappa_edh_winding.jl`, `scripts/eu334/ed_growth_probe.jl`, `scripts/eu334/window.jl`, `scripts/eu_hysteresis/loop_width.jl`, and CUDA protocol scripts (`scripts/eu_adiabatic_ramp_protocol.jl`, `scripts/eu_bscan_pinned_continuation.jl`, `scripts/eu_kappa_ramp_protocol.jl`, `scripts/eu_torque_protocol.jl`).

```text
PipelineConfig([GroundStateStep, DynamicsStep, ...])
  -> inspect_config & LHY domain validation
  -> config_to_model (src/model.jl) ==> Model(GridSpec, PotentialSpec, ZeemanSpec, DDISpec, LHYSpec)
  -> make_workspace(::Model) ==> Workspace(Grid, SpinMatrices, FFTPlans, DDIBuffers, caches, psi)
  -> Ground state: find_ground_state (ITP) or find_ground_state_lbfgs (Sobolev LBFGS)
  -> Real-time dynamics: run_simulation! ==> split_step! over H_TERMS_CANONICAL_ORDER
  -> Persist: JLD2 wavefunctions & frames + JSON resolved snapshot (write_run!)
  -> Analyze & render: ObservableDefinition reductions, stripe & winding analyzers, manuscript figures
```

## 5. Core Data Models, Schemas, and State

All internal calculations execute in dimensionless harmonic-oscillator units ($\hbar = m = \omega_{\text{ref}} = 1$). The `Units` submodule supplies SI constants ($\hbar$, AMU, Bohr radius, Bohr magneton, $\mu_0$, $k_B$) and `DimensionlessScales` for physical conversion.

| Model Category | Types & Key Fields | Invariants & Role |
|---|---|---|
| Spatial Grid (`src/foundation.jl`) | `GridConfig{N}` (`n_pts::NTuple{N,Int}`, `box::NTuple{N,Float64}`), `Grid{N}` (`x`, `k`, `dx`, `dk`, `k_squared`), `AbstractBackend` | `n_pts` must be positive even integers; `x` is origin-centered over $[-0.5 L + 0.5 dx, 0.5 L - 0.5 dx]$; `k` uses `FFTW.fftfreq` |
| Spin & Atom (`src/foundation.jl`) | `SpinSystem` (`F`, `2F + 1`, `m = F:-1:-F`), `SpinMatrices` (`Fx`, `Fy`, `Fz` as `SMatrix`), `AtomSpecies` (mass, `F`, scattering lengths, `mu_mag`) | Supports arbitrary integer $F$; populated from `ATOM_REGISTRY` and presets (e.g., `eu151_preset`, `Rb87`) |
| Potentials & Fields (`src/foundation.jl`) | `AbstractPotential` (12 trap, beam, lattice, gradient subtypes), `ZeemanParams(p, q)`, `SpatialZeemanField`, `LightShift`, `Waveform` | Every `AbstractPotential` subtype implements `evaluate_potential(pot, grid) -> Array{Float64, N}`; `SpatialZeemanField` encodes arbitrary $\mathbf{B}(\mathbf{r})$ |
| Interactions & Buffers (`src/foundation.jl`) | `InteractionParams` (`c::Dict{Int, Float64}` for `0 => c0, 1 => c1, ...`), `DDIParams`, `DDIBuffers`, `DDIPaddedContext`, `LossParams`, `TensorInteractionCache` | Preallocated work arrays prevent inner-loop heap allocations on CPU and CUDA |
| Simulation & Solver State (`src/foundation.jl`) | `SimParams` (`dt`, `n_steps`, `imaginary_time`, `normalize_every`, `rotating_frame_omega`), `SimState`, `FFTPlans`, `BatchedKineticCache`, `CoriolisCache`, `AbsorbingBoundary`, `AdaptiveDtParams`, `IntegratorConfig`, `TWAConfig`, `Workspace` | `Workspace` aggregates wavefunction `psi` (shape `(n_1, ..., n_N, 2F + 1)`), grid, plans, potentials, and term caches; `workspace_T` selects element precision (`Float64` or mixed `Float32` on GPU) |
| Results & Diagnostics (`src/foundation.jl`) | `SimulationResult`, `EnsembleResult`, `TOFParams`, `BdGResult`, `InstabilityMap`, `RotonParams`, `ObservableDefinition` | `ObservableDefinition` binds a time-series key, window predicate (`:predicate`), reduction (`:mean`, `:first`, `:final`), and boundary policy |
| Layer 1 Resolved Physics (`src/model.jl`, `src/model/specs.jl`) | `Model`, `GridSpec`, `PotentialSpec`, `ZeemanSpec`, `DDISpec`, `LHYSpec`, `Admission(allowed::Bool, tag::Symbol)` | Single canonical physics IR; realized directly to runtime objects via `make_workspace(::Model)`; measured across 429 configs (351 admitted) |
| Hardware Calibration (`src/SpinorBEC.jl`) | `CalibrationSet`, `CoilCalibration`, `FORTCalibration`, `RabiCalibration`, `CalibrationHistory`, `DEFAULT_CALIBRATION` | Maps laboratory hardware units (coil mV, FORT mW, Rabi mW) to Gauss, trap Hz, and rad per second, with time-series interpolation |
| Validation Exceptions | `DegenerateDerivation <: Exception` (`scripts/generate_state.jl`), `BlindMetric <: Exception` (`scripts/eu_hysteresis/loop_width.jl`) | Enforce non-empty state-doc derivations and calibrated synthetic control separation |

```julia
# Core workspace and Layer 1 realization contract (pseudocode signature view)
abstract type AbstractPotential end
evaluate_potential(pot::AbstractPotential, grid::Grid{N}) -> Array{Float64, N}

struct Model
    grid::GridSpec; potential::PotentialSpec; zeeman::ZeemanSpec
    ddi::DDISpec; lhy::LHYSpec  # plus atom, interactions, and loss specs
end

config_to_model(step::GroundStateStep) -> Model
make_workspace(m::Model; backend=CPUBackend()) -> Workspace
make_workspace(; grid, atom, interactions, zeeman, potential, sim_params,
                 ddi=nothing, lhy=nothing, loss=nothing) -> Workspace

# Unit-norm invariant during imaginary time (normalize_every >= 1):
# sum(abs2, psi) * cell_volume(grid) == 1.0  (dimensionless unit-norm epoch)
# Energy and gradient inner product (blocked for numerical stability):
# _realdot(a, b) == real(dot(a, b))
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Core execution operates locally or on HPC clusters through Julia APIs, CLI scripts, and file-based artifacts rather than network endpoints (HTTP integration is isolated in an optional package extension).

### Public Julia API Surface

| Domain | Exported Symbols | Contract |
|---|---|---|
| Experiment Pipeline | `PipelineConfig`, `GroundStateStep`, `DynamicsStep`, `Experiment`, `run!`, `write_run!`, `run_experiment`, `inspect_config`, `Fz_t` | Author typed multi-step runs in Julia, validate before launch, execute in-process, persist resumable JSON snapshots and JLD2 state, reject stale cached results |
| Solvers & Builders | `make_grid`, `spin_matrices`, `make_fft_plans`, `make_workspace`, `find_ground_state`, `find_ground_state_lbfgs`, `split_step!`, `run_simulation!`, `eu151_preset` | Construct parametric workspaces and run ITP, LBFGS, real-time, rotating-basis, binary, or TWA propagations |
| Calibration (`src/SpinorBEC.jl`) | `load_calibration`, `apply_calibration!`, `coil_mv_to_gauss`, `fort_mw_to_trap_hz`, `rabi_mw_to_rad_s`, `load_calibration_history`, `load_calibration_csv`, `interpolate_calibration` | Load lab calibration JSON or CSV histories, interpolate to measurement timestamps, and apply physical conversions |
| Analysis & Manuscript | `winding_number_field`, `residual_image`, `stripe_spectrum`, `stripe_metrics`, `adiabaticity_trajectory`, `cell_volume`, `ObservableDefinition`, `render_manuscript_figure`, `list_manuscript_figures` | Compute topological, spectral, and adiabatic observables; emit reproducible CSV, Python, and TikZ figure bundles |

### CLI Entry Points and Exit Contracts

| Script | Invocation & Arguments | Behavior & Exit Status |
|---|---|---|
| `scripts/cli.jl` | `julia --project=. scripts/cli.jl figure ...` | Dispatches operational subcommands including manuscript figure generation via `src/manuscript.jl` |
| `scripts/generate_state.jl` | `julia --project=. scripts/generate_state.jl [--check]` | Regenerates `docs/STATE.md` from live reflection; under `--check`, exits `0` when current and `1` when stale or missing; throws `DegenerateDerivation` if any section degenerates |
| `scripts/reduce_result_backlog.jl` | `julia --project=. scripts/reduce_result_backlog.jl <root> [--apply]` | Scans `<root>` for `result.jld2`; dry run by default, deletes only with `--apply`; skips directories active within `QUIET_S` seconds |
| `scripts/eu_hysteresis/loop_width.jl` | `julia --project=. scripts/eu_hysteresis/loop_width.jl [--selftest] [--window=W] [--depth=D] <dirs...>` | Detects forward and return branch conversions, pairs hysteresis loops, writes TSV summaries; exits error via `BlindMetric` if controls fail |
| `scripts/klaus2022_reproduce.jl` | `julia --project=. scripts/klaus2022_reproduce.jl <arm>` | Executes `ar_ramp`, `stripes`, or `control` arms for $^{162}\text{Dy}$ `scalar_egpe`, saving per-seed JSON metrics and JLD2 column-density frames |
| `scripts/klaus2022_reanalyse.jl` | `main(; results, frames)` | Performs single-pass FFT stripe reanalysis over saved JLD2 frames and verifies `ObservableDefinition` reductions against direct averages (`reference_disagreement` within `REF_RTOL`) |
| `scripts/preflight_invariants.jl` | `julia --project=. scripts/preflight_invariants.jl` | Runs fast `Test` invariant suite on 1D polar spinor workspaces; non-zero exit on assertion failure |

### Persistence and Interchange Formats

- **JLD2 Binary Archives**: Full spinor wavefunctions (`psi::Array{ComplexF64}` in `result.jld2` and `*_final.jld2`), plus 2D time-series frames (`times`, `column_density`, `dx`, `dy` in `*_frames.jld2`).
- **JSON Snapshots and Reports**: Resolved run conditions (`config.json` via `write_run!`) and arm result summaries parsed via `JSON.parsefile` (e.g., `cloud_diameter_aho`, `k_lo`, `k_hi`).
- **Delimited & TOML Reference Tables**: Tab-separated merged libraries (`library.csv` parsed by `lib_rows` with columns `grid`, `κ`, `branch`), TSV branch matrices (`read_tsv_matrix`, `write_tsv`), and literature parameter files (`refs/klaus2022.toml`, `refs/matsui2025.toml`, `refs/miyazawa2021.toml`, `refs/tsubame4_points.toml`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Single-Source-of-Truth Hamiltonian & Split-Step Integration
Every Hamiltonian term in `H_TERMS_CANONICAL_ORDER` (`src/hamiltonian.jl`) declares its physical sign convention once in a single coefficient function from which its propagator, energy functional, and gradient are derived. Time evolution (`split_step!` in `src/solvers.jl`) applies second-order Strang or higher-order Yoshida operator splitting: half-step real-space nonlinear and spinor updates sandwich full-step momentum-space kinetic propagation $\exp(-i \Delta t \, k^2 / 2)$ executed via batched FFTW or CUFFT plans. Composable modifiers wrap each step orthogonally: `sgpe` injects growth and energy-damping reservoir noise, `projected_gp` projects onto conserved particle number, `loss` applies non-Hermitian three-body or dipolar decay, `absorbing_boundary` damps edge reflections, `adaptive_dt` adjusts step size via `step_change` or `richardson` extrapolation, and `twa` wraps an entire step in an ensemble of Wigner-sampled trajectories.

### 2. Larmor-Following Rotating-Basis Solver
When magnetic field orientation $\hat{\mathbf{B}}(t)$ rotates at frequencies comparable to or exceeding $\omega_{\text{ref}}$ (magnetostir protocols, `docs/architecture/rotating_basis.md`), laboratory-frame split-step solvers require prohibitively tiny $\Delta t$ to resolve Larmor precession. Setting `kind = :rotating_basis` transforms the spinor into a frame co-rotating with $\hat{\mathbf{B}}(t)$ using `apply_uniform_spin_rotation!`, absorbing the fast Larmor phase analytically so $\Delta t$ scales only with trap and interaction frequencies.

### 3. Dipolar Convolution and 5-Stage Euler Spinor Rotation
DDI (`src/hamiltonian.jl`) computes local spin densities $\mathbf{F}(\mathbf{r})$ from $\psi$, executes 6 FFTs (3 forward, 3 inverse) convolving $\mathbf{F}(\mathbf{k})$ with the dipolar $Q$-tensor in momentum space to form the effective dipolar field $\mathbf{B}_{\text{ddi}}(\mathbf{r})$, and evolves spinor components via a 5-stage Euler spinor rotation (whose rotation cache is reused by contact spin-mixing kernels). Non-periodic geometries use zero-padded grids (`DDIPaddedContext`); quasi-2D traps substitute the analytical `erfcx` dipolar kernel.

### 4. Beyond-Mean-Field LHY Dispatch & Validity Gating
LHY corrections are explicitly chosen rather than implicitly assumed: `scalar` and `quasi_2d` single-component limits, analytical closed forms for polar contact, polar dipolar, ferromagnetic contact, ferromagnetic dipolar, `icosahedral` ($F = 6$), and `full_bdg` (numerical Bogoliubov zero-point integral supporting any $F$ and spinor). For inhomogeneous textures, `spatial` tabulates LHY energy against $|\langle \mathbf{F} \rangle| / F$ and reports its residual. Validity checkers warn by default and refuse under `strict` on regime mismatches (such as `icosahedral` at $F \neq 6$ or two-channel forms at $F = 6$, which err by 30 to 70 percent), and abort at table build if closed forms become non-finite.

### 5. Ground-State Solvers and Parameter Continuation
- **Imaginary-Time Propagation (`find_ground_state`)**: Replaces $t \to -i\tau$, renormalizes `psi` every `normalize_every` steps to unit norm, supports adaptive step scaling, periodic JLD2 checkpointing, multistart initializations (`init_psi_*`), and $J_z$-constrained projections.
- **LBFGS (`find_ground_state_lbfgs`)**: Minimizes the exact discrete energy functional using term gradients, Sobolev preconditioning, blocked inner products (`_realdot`), and Wolfe-style line search.
- **Continuation**: 1D and 2D scans, phase-boundary tracing, pseudo-arclength continuation, and triple-point location across interaction or magnetic-field sweeps.

### 6. Gated-Redundancy Oracle Validation
`src/validation.jl` maintains two intentionally redundant Hamiltonian implementations—`reference_rhs` (term-by-term $H\psi$ and energies) and `dumb_reference` (unoptimized master oracle). Automated test gates verify: (a) finite-difference gradient agreement against energy for every Hermitian slot in `H_TERMS_CANONICAL_ORDER`, asserting complete slot coverage; (b) isolated per-term GPU-versus-CPU parity so zero-contributing terms cannot mask missing CUDA kernels; and (c) full production stack agreement against `dumb_reference`.

### 7. Campaign Analysis Algorithms
- **Klaus-2022 Stripe Metrics (`scripts/klaus2022_reproduce.jl`, `scripts/klaus2022_reanalyse.jl`)**: Subtract a Gaussian background (`residual_image(col; sigma_px=4.0)`), take the 2D FFT (`stripe_spectrum`), extract peak wavevector and orientation within $[k_{\text{lo}}, k_{\text{hi}}]$ (`stripe_metrics`), measure angular misalignment $\bmod(\theta_{\text{peak}} - (\varphi(t) + \pi / 2), \pi)$ relative to rotating field azimuth $\varphi(t)$, and compute $N_{\text{stripes}} = \overline{k_{\text{mode}}} \, D / (2 \pi)$.
- **Adiabaticity Bounds & EdH Winding (`scripts/eu_adiabatic_window.jl`, `scripts/eu_kappa_edh_winding.jl`)**: `larmor_bound` samples `adiabaticity_trajectory` over 2,000 ramp points and sets required ramp time $T_{\text{req}} = \text{target} / \min_{i \ge 2} \text{ratio}_i$; `zero_crossing` linearly interpolates sign changes; `component_winding` evaluates `winding_number_field` above `THRESH * max(|psi_c|^2)` on the mid-plane $k_z = \lfloor N_z / 2 \rfloor + 1$.
- **Hysteresis Loop Calibration (`scripts/eu_hysteresis/loop_width.jl`)**: `calibrate` validates `conversion` and `slope_ratio` against synthetic canted step controls (`controls`) before `analyse_dir`, `loops`, and `verdict` quantify experimental branch hysteresis.

```julia
# Core Strang split-step & validated ground-state pseudocode
function split_step!(ws::Workspace, dt::Float64; imaginary_time::Bool=false)
    step = imaginary_time ? (-im * dt) : dt
    apply_local_and_spin_terms!(ws, 0.5 * step)     # trap, Zeeman, contact, DDI, LHY, Raman, tensor
    fft_forward!(ws.fft_plans, ws.psi)
    ws.psi .*= exp.(-im * step * 0.5 .* ws.grid.k_squared)
    fft_inverse!(ws.fft_plans, ws.psi)
    apply_local_and_spin_terms!(ws, 0.5 * step)     # DDI uses 6 FFTs + 5-stage Euler rotation
    apply_modifiers!(ws, dt)                        # loss, ABC, sgpe, projected_gp
    if imaginary_time && (ws.state.step % ws.sim.normalize_every == 0)
        ws.psi ./= sqrt(sum(abs2, ws.psi) * cell_volume(ws.grid))
    end
end
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

| Configuration Knob | Scope & Default | Purpose |
|---|---|---|
| `SPINORBEC_TEST_TIER` | Test runner (`fast`, `ci`, `oracles`, `integration`, `full`, `physics`) | Selects tiered test coverage depth |
| `SPINORBEC_TEST_WORKERS` | Test runner (`auto` or integer) | Launches $N$ independent parallel Julia test worker processes (~2x speedup on 4 cores) |
| `LD_LIBRARY_PATH` | Runtime environment (WSL2 GPU hosts) | Exposes WSL2 CUDA driver libraries to `CUDA.jl` |
| `ED_N`, `ED_BOX` | `scripts/eu334/ed_growth_probe.jl` (`24`, `10.0`) | Overrides cubic grid resolution and box extent for scale-sensitivity probes |
| `RESULT_TAG`, `KLAUS_RESULTS`, `WIGNER_SEED` | `scripts/klaus2022_reproduce.jl` | Disambiguates concurrent multi-seed JSON and JLD2 outputs and seeds Wigner noise |
| `.JuliaFormatter.toml` | Repository-wide formatting | Enforces Blue style, 100-column margin, Unix newlines, trailing commas |

### Error Handling and Boundary Invariants
- **Input & Cache Integrity**: `run_experiment` refuses unsupported YAML or TOML experiment files and refuses stale cached results when resolved conditions diverge from the saved JSON snapshot.
- **Physical & Numerical Guards**: `GridConfig{N}` rejects odd or non-positive grid dimensions; `scripts/eu334/ed_growth_probe.jl` asserts Nyquist resolution $\pi / \min(dx) > K_{\text{cut}}$; LHY table builders fail immediately on non-finite expressions rather than injecting NaNs into `psi`; `zero_crossing` skips non-finite samples and returns `nothing` if no sign change occurs.
- **Contract Exceptions**: `scripts/generate_state.jl` raises `DegenerateDerivation` via `assert_nondegenerate` if code-reflection extractors produce empty tables; `scripts/eu_hysteresis/loop_width.jl` raises `BlindMetric` when synthetic controls fail separation checks.
- **Concurrency & IO Safety**: `_save_frames` tags JLD2 frame outputs by `RESULT_TAG` so parallel cluster seed jobs never overwrite a shared file; `_is_live` in `scripts/reduce_result_backlog.jl` treats any directory modified within `QUIET_S` seconds (or throwing filesystem errors during walk) as active and refuses deletion.
- **GPU Precision Tradeoff**: Large 3D CUDA runs support a mixed-precision `Float32` path via `workspace_T` while keeping `Float64` default accuracy for parity verification and ground-state convergence.

### Packaging and Deployment
Production cluster campaigns (such as TSUBAME4 points in `refs/tsubame4_points.toml`) eliminate Julia JIT startup overhead by compiling targeted sysimages using `PackageCompiler` via `scripts/build_sysimage.jl`, `scripts/build_sysimage_full.jl` (with `scripts/_sysimage_precompile_full.jl`), and `scripts/build_sysimage_matsui.jl` (with `scripts/_sysimage_precompile_matsui.jl` executing a minimal 3-step B-ramp, padded-DDI, analyzer, and JLD2 save pipeline). Manuscript builds invoke `scripts/build_paper_latex.sh`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Instantiate pinned Julia 1.12.6 dependencies (Project.toml and Manifest.toml)
julia --project=. -e 'using Pkg; Pkg.instantiate()'

# 2. Run fast tiered test suite (single process or parallel workers)
SPINORBEC_TEST_TIER=fast julia --project=. -e 'using Pkg; Pkg.test()'
SPINORBEC_TEST_WORKERS=auto SPINORBEC_TEST_TIER=fast julia --project=. -e 'using Pkg; Pkg.test()'

# 3. Verify preflight invariants and code-derived state documentation
julia --project=. scripts/preflight_invariants.jl
julia --project=. scripts/generate_state.jl --check

# 4. Run hysteresis detector self-test and dry-run backlog cleanup
julia --project=. scripts/eu_hysteresis/loop_width.jl --selftest
julia --project=. scripts/reduce_result_backlog.jl runs

# 5. Build optional production sysimage (standard, full CUDA, or Matsui path)
julia --project=. scripts/build_sysimage.jl
julia --project=. scripts/build_sysimage_matsui.jl
```

### Ordered Reimplementation Steps

1. **Foundation & Units (`src/foundation.jl`)**: Implement SI `Units`, centered parametric `GridConfig{N}` and `Grid{N}` with `FFTW.fftfreq`, `SpinSystem` and `SMatrix` `SpinMatrices` for arbitrary $F$, Clebsch–Gordan tables, `AbstractPotential` subtypes, `ATOM_REGISTRY`, `_realdot`, `apply_uniform_spin_rotation!`, and `Workspace` with CPU and CUDA backend dispatch.
2. **Canonical Hamiltonian Terms (`src/hamiltonian.jl`)**: Define `H_TERMS_CANONICAL_ORDER` and one-declaration term modules (contact, singlet-pair, higher-rank tensor, 6-FFT and zero-padded and quasi-2D DDI with 5-stage Euler spinor rotation, all LHY modes plus `full_bdg` with domain validators, trap, Zeeman, spatial Zeeman, magnetic gradient, Raman, light shift, Coriolis, loss).
3. **Gated Validation Oracles (`src/validation.jl`)**: Implement independent `reference_rhs` and `dumb_reference` evaluators; enforce finite-difference energy-versus-gradient checks across every Hermitian slot and per-term GPU-versus-CPU parity tests.
4. **Solvers & Continuation (`src/solvers.jl`)**: Implement Strang and Yoshida `split_step!`, `rotating_basis` co-rotating frame, `binary` and `scalar_egpe` variants, composable step modifiers (`sgpe`, `projected_gp`, `absorbing_boundary`, `adaptive_dt`, `twa`), checkpointed adaptive ITP, Sobolev-preconditioned LBFGS, and 1D and 2D continuation drivers.
5. **Layer 1 Model & Experiment Runner (`src/model.jl`, `src/model/specs.jl`, `src/workflow/validation/specs.jl`)**: Build immutable `Model` specs, single-path `config_to_model` resolution with `Admission` records, `make_workspace(::Model)`, `PipelineConfig` steps, JSON snapshot caching with stale-cache refusal, and calibration loaders (`src/SpinorBEC.jl`).
6. **Analysis & Manuscript Pipelines (`src/analysis.jl`, `src/workflow/experiments/analyzers/spectroscopy.jl`, `src/manuscript.jl`)**: Implement spin, energy, current, superfluid fraction, 3D vortex extraction, stripe FFTs, adiabaticity trajectories, Majorana polyhedral classifiers, Bogoliubov scans, `ObservableDefinition`, and CSV, Python, and TikZ figure emitters.
7. **CLI, Docs Drift Gate & Packaging (`scripts/cli.jl`, `scripts/generate_state.jl`, `src/precompile.jl`)**: Wire operational CLI subcommands, code-reflecting `docs/STATE.md` verification, `PrecompileTools` workloads, and `PackageCompiler` sysimage scripts.

### Grounded Source Provenance

- **Inspected Repository Paths**: `.JuliaFormatter.toml`, `CONTRIBUTING.md`, `Manifest.toml`, `Project.toml`, `README.md`, `bench/baseline.json`, `docs/STATE.md`, `docs/api/index.md`, `docs/architecture/rotating_basis.md`, `docs/architecture/sweep_view.md`, `docs/archive/AUDIT_BUG4.md`, `docs/archive/MEASUREMENT_CAMPAIGN_PHASE2.md`, `docs/archive/README.md`, `docs/archive/hamiltonian_layered_architecture_arc_2026-06-05.md`, `docs/archive/integrator_modernization_status_2026-05.md`, `docs/archive/klaus_quench_protocol_pivot_2026-05-26.md`, `docs/archive/north_star_phase_diagram_plan_2026-06-02.md`, `docs/archive/phase15_zeeman_levels.md`, `docs/campaign/prior_art/architecture_pruning.md`, `docs/index.md`, `docs/manuscript/README.md`, `docs/reference/architecture.md`, `refs/klaus2022.toml`, `refs/matsui2025.toml`, `refs/miyazawa2021.toml`, `refs/tsubame4_points.toml`, `runs/README.md`, `runs/eu151_edh_v2/README.md`, `runs/eu_barnett_redo/README.md`, `runs/eu_robust_factorial/README.md`, `runs/klaus_quench_long_time_ensemble/README.md`, `runs/l4_k3_ladder/README.md`, `runs/matsui_fit/README.md`, `runs/measurement_R3x_eu/README.md`, `runs/saito_li_torus/README.md`, `runs/verification_suite/README.md`, `runs/yan_li_saito_f1_torus_gs/README.md`, `runs/yls_barnett_f6/README.md`, `scripts/_sysimage_precompile_full.jl`, `scripts/_sysimage_precompile_matsui.jl`, `scripts/build_paper_latex.sh`, `scripts/build_sysimage.jl`, `scripts/build_sysimage_full.jl`, `scripts/build_sysimage_matsui.jl`, `scripts/cli.jl`, `scripts/eu334/classify.jl`, `scripts/eu334/ed_growth_probe.jl`, `scripts/eu334/nucleate.jl`, `scripts/eu334/nucleation_bifurcation.jl`, `scripts/eu334/window.jl`, `scripts/eu_adiabatic_ramp_protocol.jl`, `scripts/eu_adiabatic_window.jl`, `scripts/eu_bscan_pinned_continuation.jl`, `scripts/eu_hysteresis/branch_continuation.jl`, `scripts/eu_hysteresis/branch_stability.jl`, `scripts/eu_hysteresis/loop_width.jl`, `scripts/eu_kappa_edh_winding.jl`, `scripts/eu_kappa_ramp_protocol.jl`, `scripts/eu_torque_protocol.jl`, `scripts/generate_state.jl`, `scripts/klaus2022_reanalyse.jl`, `scripts/klaus2022_reproduce.jl`, `scripts/kz/README.md`, `scripts/mcp/README.md`, `scripts/preflight_invariants.jl`, `scripts/reduce_result_backlog.jl`, `src/SpinorBEC.jl`, `src/analysis.jl`, `src/foundation.jl`, `src/hamiltonian.jl`, `src/manuscript.jl`, `src/model.jl`, `src/model/specs.jl`, `src/precompile.jl`, `src/solvers.jl`, `src/validation.jl`, `src/workflow/experiments/analyzers/spectroscopy.jl`, `src/workflow/validation/specs.jl`.
- **Grounded Symbols**: `_write_julia_fixture`, `lib_rows`, `spin_scalars_at`, `zero_crossing`, `larmor_bound`, `component_winding`, `lineno`, `funcbody`, `split_step_chain`, `ham_terms`, `sign_declaration`, `bfield_converters`, `schema_surface`, `retired_keys`, `tier_counts`, `ladder`, `limit_markers`, `solver_surface`, `gs_exit_contract`, `admission_facts`, `callsites`, `identity_keys`, `gs_knob_defaults`, `sigdefault`, `yamlfallback`, `specdefault`, `introspected`, `coverage`, `DegenerateDerivation`, `extension_table`, `assert_nondegenerate`, `render`, `main`, `frame_metrics`, `frames_payload`, `window_observables`, `summarise`, `summarise_from`, `reference_disagreement`, `gs_step`, `run_arm`, `arm_ar_ramp`, `stripe_frames`, `arm_stripes`, `_save_frames`, `_tiny_polar_ws_1d`, `_is_live`, `ground_mode`, `arm`, `load_cell`, `state_scalars`, `band_edges`, `read_tsv_matrix`, `write_tsv`, `BlindMetric`, `conversion`, `slope_ratio`, `controls`, `calibrate`, `ratio_demo`, `manifest_rows`, `load_branches`, `branch_at`, `analyse_dir`, `loops`, `verdict`.