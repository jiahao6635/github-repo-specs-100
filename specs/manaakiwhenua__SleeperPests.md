# manaakiwhenua/SleeperPests — Reimplementation Specification

- **Rank**: 90
- **Repository**: `manaakiwhenua/SleeperPests`
- **URL**: https://github.com/manaakiwhenua/SleeperPests
- **Commit / Snapshot**: `674e6e4ae8d6361ccc2fd4d03a49ac6edea02981` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`manaakiwhenua/SleeperPests` implements the `INApest` family of stochastic spatial-temporal biosecurity simulators in R for modeling invasive ("sleeper") pest spread, local population dynamics, surveillance detection, social information diffusion, and management intervention across agricultural landscapes and spatial grids. Developed by Manaaki Whenua Landcare Research, the codebase evolved from wrappers around `INAscene()` in the external `INA` package into self-contained native R simulation engines.

Core capabilities include:

- **Presence-absence network spread (`INApest`, `INApestParallel`)**: Simulates binary node infestation, surveillance detection, social awareness diffusion (`SEAM`), short-distance dispersal (`SDDprob`), long-distance dispersal (`LDDprob`), external introductions, and eradication across landscape networks.
- **Metapopulation and stage-structured spread (`INApestMeta` family)**: Tracks local abundance across nodes, optional multiple land-use strata, and optional life-stage transition matrices, supporting pluggable `LocalDynamics` hooks, fourth-order Runge-Kutta (RK4) continuous-time ODE sub-models, and post-mortality `FecundityReduction`.
- **Spatial point models (`INApestMetaPoint`, `INApestPointTransitionMatrix`)**: Native base-R numeric grid engines with spatial habitat and management schedules requiring no runtime GIS packages.
- **Biosecurity extensions and case studies**: Biocontrol, pathogen spread, analytical approximations, Proof-of-Freedom (PoF), Probability-of-Absence (PoA), regional New Zealand Chilean needle grass simulations, tomato red spider mite metapopulation modeling, and deterministic repeatability harnesses.

**Scope boundaries and non-goals**: The repository is a script-sourced R library, validation suite, and research workflow collection. It does not expose an HTTP service, database schema, compiled native binary, or CRAN package manifest (`DESCRIPTION` and `NAMESPACE` are absent at the repository root).

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 459 R files (~15.22 MB of R code) alongside static HTML technical reports (7 files, ~14.68 MB), auxiliary Python repeatability automation (11 files, ~86.8 KB), and minor PowerShell, JavaScript, CSS, and Bash scripts.

- **Primary Runtime**: Native R executed interactively or via `Rscript`. Multi-worker parallel validation requires at least 2 CPU cores for point-model PSOCK tests and at least 3 detected cores for metapopulation PSOCK validation.
- **Archival Deterministic Runtime**: Single-core WebR (R 4.6 compiled to WebAssembly) orchestrated via Python Playwright with Chromium or Chrome for byte-for-byte reproduction of single-core archived evidence CSVs.

| Dependency | Ecosystem | Scope | Role and Observed Usage |
| :--- | :--- | :--- | :--- |
| `base`, `stats`, `utils` | Base R | Core engines and tests | Matrix operations, stochastic draws, `sd()`, `quantile()`, `capture.output()`, CSV IO |
| `parallel` | Base R | Parallel engines and harness | `detectCores()` core-count dispatch and PSOCK worker clusters |
| `graphics`, `grDevices` | Base R | Repeatability plotting | PNG figure generation (`png()`, `plot()`, `barplot()`, `arrows()`) |
| `INA` (`https://github.com/GarrettLab/INA`) | GitHub R (not on CRAN) | Legacy engines only | Provides `INAscene()` for historical wrappers; eliminated in current native engines |
| `tidyverse`, `dplyr`, `ggplot2` | CRAN R | Case studies and heatmaps | Data wrangling in Blind River scripts; point and polygon invasion maps |
| `boot`, `abind`, `actuar`, `igraph` | CRAN R | Blind River case studies | Multi-array binding (`abind`), dispersal distributions (`actuar`), social networks (`igraph`) |
| `sf`, `plyr` | CRAN R | Regional geospatial maps | Shapefile reading (`sf::st_read`), decimal rounding (`plyr::round_any`) |
| Python + Playwright + Chromium or Chrome | Python | Archival repeatability | Executes retained WebR runtime to regenerate archived single-core outputs |

## 3. Architecture, Directory Layout, and Module Structure

The repository is organized into four functional tiers: (1) core simulation source modules under the core function directory, (2) dated release snapshots, handoff copies, and a modular `SimEngine` layout, (3) the `FecundityReduction` repeatability and validation bundle, and (4) Chilean needle grass regional case-study scripts and map renderers.

| Subsystem | Representative Exact File Paths | Responsibility |
| :--- | :--- | :--- |
| Repository root metadata | `README.md`, `.gitignore`, `.gitattributes`, `.Rhistory` | Architecture overview, repository ignore and attribute rules |
| Presence-absence engines | `INApest INApestMeta core function code/INApest.R`, `INApest INApestMeta core function code/INApestParallel.R` | Native serial and PSOCK-parallel occupancy spread simulators |
| Legacy `INAscene` wrappers | `INApest INapestMeta core function code/INApestINAscene.R`, `INApest INApestMeta core function code/INApestParallelInAScene.R` | Historical wrappers delegating simulation steps to `INA::INAscene()` |
| Metapopulation engines | `INApest INApestMeta core function code/INApestMeta.r`, `INApest INApestMeta core function code/INApestMetaParallel.r`, `INApest INApestMeta core function code/INApestMetaMultipleLandUse.r`, `INApest INApestMeta core function code/INApestMetaParallelMultipleLandUse.r` | Serial and parallel local-abundance and multi-land-use metapopulation models |
| Stage transition-matrix engines | `INApest INApestMeta core function code/INApestMetaTransitionMatrix.r`, `INApest INApestMeta core function code/INApestMetaTransitionMatrixParallel.r`, `INApest INApestMeta core function code/INApestMetaTransitionMatrixMultipleLandUse.R` | Age or life-stage matrix projection models with optional stage-transition movement |
| Continuous and RK4 local dynamics | `INApest INApestMeta core function code/INApestContinuousLocalDynamics.R`, `INApest INApestMeta core function code/INApestMetaRK4LocalDynamics.R`, `INApest INApestMeta core function code/INApestMetaRK4CoupledBiologyLocalDynamics.R`, `INApest INApestMeta core function code/INApestMetaRK4HostPathogenLocalDynamics.R`, `INApest INApestMeta core function code/INApestMLURK4LocalDynamics.R`, `INApest INApestMeta core function code/INApestMLURK4CoupledBiologyLocalDynamics.R`, `INApest INApestMeta core function code/INApestMLURK4HostPathogenLocalDynamics.R`, `INApest INApestMeta core function code/INApestMLUTMRK4.R` | RK4 ODE integrators for single-species, coupled biology, host-pathogen, and multi-land-use transition-matrix local dynamics |
| Point-based spatial engines | `INApest INApestMeta core function code/INApestMetaPoint.R`, `INApest INApestMeta core function code/INApestMetaPointParallel.R`, `INApest INApestMeta core function code/INApestMetaPointContinuousBiology.R`, `INApest INApestMeta core function code/INApestPointTransitionMatrix.R`, `INApest INApestMeta core function code/INApestPointTransitionMatrixParallel.R`, `INApest INApestMeta core function code/INApestPointTransitionMatrixContinuousBiology.R`, `INApest INApestMeta core function code/INApestPointPathogen.R`, `INApest_Point_Models_2026-08-19/README.md` | Native base-R grid invasion models (`INApestMetaPoint`, alias `INApestPoint`, and `INApestPointTransitionMatrix`) with habitat and management schedules |
| Biocontrol, pathogen, analytical, PoF, PoA | `INApest INApestMeta core function code/INApestBiocontrol.R`, `INApest INApestMeta core function code/INApestBiocontrolPointAdapter.R`, `INApest INApestMeta core function code/INApestPathogen.R`, `INApest INApestMeta core function code/INApestPathogenPoF.R`, `INApest INApestMeta core function code/INApestPathogenTransitionMatrix.R`, `INApest INApestMeta core function code/INApestAnalytical.R`, `INApest INApestMeta core function code/INApestProofOfFreedom.R`, `INApest INApestMeta core function code/INApestPoA.R`, `INApest INApestMeta core function code/INApestPoAVertebrate.R` | Biocontrol interactions, pathogen transmission, analytical approximations, Proof-of-Freedom, and vertebrate or general Probability-of-Absence models |
| Dated snapshots and handoffs | `INApest INApestMeta core function code/SimEngine/R/INApest.R`, `INApest INApestMeta core function code/INApest_ALL_CURRENT_SOURCE_20260928/R/INApest.R`, `INApest INApestMeta core function code/INApestAnalytical_ObservationHistory_v1.0_GITHUB_HANDOFF_20260929/INApestAnalytical.R`, `INApest INApestMeta core function code/INApest_latest_source_GitHub_handoff_2026-08-27/supporting_analytical_modules_NOT_REQUIRED_FOR_RUNTIME/INApestMLUPathogenAnalyticalModule.R`, `INApest INApestMeta core function code/POA validation 1-9-2026/definitive_source/INApest.R` | Frozen release archives, validated patches, and documentation bundles |
| Repeatability and validation suite | `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R` through `06_reproduce_scientific_results_serial.R`, `native_psock_validation_original.R`, `validation_fecundity_reduction_original.R`, `FecundityReduction_repeatability_report.html` | Automated single-core archival checks, serial scientific table regeneration, multi-worker PSOCK z-test validation, and base-R figure generation |
| Case studies and geospatial heatmaps | `Chilean needle grass/Code used in Neobiota ms/A0_Mainline Batch File.R`, `Chilean needle grass/Code used in SLMACC final report/A0_Mainline Batch File.R`, `Chilean needle grass/Test Code and Data/Scripts/INApest.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestHeatMaps.R`, `Chilean needle grass/Test Code and Data/Scripts/INA_Function_Plot_InfestationHeatMaps_V03.R` | Regional New Zealand farm-network experiments, seedbank eradication modeling, and GIS heatmap visualization |

Note the legacy folder-name capitalization difference in `INApest INapestMeta core function code/INApestINAscene.R` (lowercase `a` in `INapestMeta`) versus the canonical `INApest INApestMeta core function code` hierarchy.

## 4. Entry Points and Execution Flow

Execution enters the system through four distinct pathways, all driven by R scripts sourcing function files into the global environment.

1. **Direct Library Invocation**: A caller sources one or more engine files (such as `INApest INApestMeta core function code/INApest.R` or `INApest INApestMeta core function code/INApestMeta.r`), constructs parameter vectors, dispersal matrices, and initial state arrays, and calls the simulation function directly.
2. **Repeatability Master Orchestrator**: `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R` sets `INAPEST_BUNDLE_ROOT`, queries `parallel::detectCores()`, and branches automatically:
   - **Single-core branch (`is.na(cores) || cores <= 1L`)**: Sets `INAPEST_TEST_OUT` to the rerun output folder, then executes `01_validate_fecundity_reduction_current.R` -> `02_current_meta_serial_parallel_smoke.R` -> `03_compare_archived_and_rerun.R` -> `04_plot_results.R`.
   - **Multi-core branch (`cores > 1L`)**: Sets `INAPEST_TEST_OUT` to the native serial reproduction output folder, executes `06_reproduce_scientific_results_serial.R` -> `04_plot_results.R`, and instructs the operator to invoke `05_native_psock_validation_current.R` separately to exercise true multi-worker PSOCK clusters.
3. **Regional Case-Study Batch Drivers**: `Chilean needle grass/Code used in Neobiota ms/A0_Mainline Batch File.R`, `Chilean needle grass/Code used in SLMACC final report/A0_Mainline Batch File.R`, and scenario scripts (`Chilean needle grass/Test Code and Data/Scripts/ExternalInfo TestingMay2025.R`, `ExternalInvasion TestingMay2025.R`, `INA__BlindRiver_NoLDDParallel.R`, `INA__BlindRiver_SocialNetworksParallel.R`, `INApestParallelTestingMay2025.R`) compute biological parameters (such as seedbank-decline eradication rates), load regional farm adjacency matrices, invoke `INApest` or `INApestParallel`, and write per-scenario outputs into `OutputDir`.
4. **Visualization Renderers**: `04_plot_results.R` renders base-R summary figures from CSV tables; `Chilean needle grass/Test Code and Data/Scripts/INApestHeatMaps.R` and `Chilean needle grass/Test Code and Data/Scripts/INA_Function_Plot_InfestationHeatMaps_V03.R` render annual invasion probability maps from simulation matrices and shapefiles.

```text
Caller Script (batch driver or 00_run_all.R)
  -> source(engine file) + load dispersal, habitat, and management inputs
  -> INApest*() entry function
       |-- Validate input dimensions, bounds [0, 1], and optional *SD parameters
       |-- Dispatch Nperm realizations (serial loop OR PSOCK worker cluster)
       |     -> Per realization p = 1..Nperm:
       |          -> Initialize invasion (InitialInvasion or InitBioP) and info (InitialInfo or InitInfoP)
       |          -> For timestep t = 1..Ntimesteps:
       |               1. Surveillance detection (DetectionProb) + social/external info (SEAM, ExternalInfoProb)
       |               2. Management adoption (ManageProb) -> mortality/eradication (EradicationProb)
       |               3. LocalDynamics / default_meta_ld (post-mortality FecundityReduction, RK4, or stage matrix)
       |               4. Dispersal (SDDprob, LDDprob attenuated by SpreadReduction) + ExternalInvProb
       |               5. Environmental establishment (EnvEstabProb), carrying capacity (nodeK, k_is_0, maxinteger)
       -> Assemble multi-dimensional output tensor + write results to OutputDir / CSV / PNG
```

## 5. Core Data Models, Schemas, and State

All simulation state resides in base-R numeric vectors, matrices, and N-dimensional arrays.

### Network, Spatial, and Ecological Inputs

- **`SDDprob` (`N x N` numeric matrix)**: Short-distance biophysical dispersal probabilities between `N` nodes (farms or patches), each entry in `[0, 1]`.
- **`LDDprob` (`N x N` numeric matrix) and `lddrate` (numeric)**: Long-distance dispersal connectivity matrix and rate parameter.
- **`SEAM` (`N x N` numeric matrix or scalar `0`)**: Socioeconomic adjacency matrix governing peer-to-peer information transfer probabilities between nodes.
- **`EnvEstabProb` (`N` vector or `N x T` matrix)**: Environmental establishment probability per node, optionally time-varying over `T = Ntimesteps` for climate-change scenarios.
- **`nodeK` (`N` vector) and `k_is_0` (logical or index vector)**: Node carrying capacities and explicit indicators for uninhabitable zero-capacity nodes.
- **Point-model spatial inputs (`INApestMetaPoint`, `INApestPointTransitionMatrix`)**: Native base-R numeric grids and temporal spatial schedules representing habitat suitability and spatial management modifiers.

### Polymorphic Parameterization Contract

Management, surveillance, and biological modifiers accept progressively richer dimensions that broadcast across unindexed axes:

| Parameter | Accepted Shapes | Domain and Semantics |
| :--- | :--- | :--- |
| `DetectionProb`, `ManageProb`, `SpreadReduction` | Scalar, `N` vector, or `N x T` matrix | Probabilities or proportional reductions in `[0, 1]` |
| `EradicationProb` | Scalar, `N` vector, `T` vector, or `N x T` matrix | Annual eradication probability under management in `[0, 1]` |
| `DetectionSD`, `ManageSD`, `EradicationSD`, `SpreadReductionSD` | `NULL`, scalar, or `N` vector | Optional stochastic dispersion around corresponding mean probabilities |
| `ExternalInfoProb`, `ExternalInvProb` | Scalar, `N` vector, or `N x T` matrix | External information arrival or external propagule pressure per timestep |
| `FecundityReduction` (Ordinary Meta) | Scalar, `N` vector, or `N x T` matrix | Default `0`; post-mortality fecundity reduction in `[0, 1]` where managed |
| `FecundityReduction` (Multiple Land Use) | Scalar, `L` land-use vector, `N x L` matrix, or `N x L x T` array | Broadcast over nodes `N`, land uses `L`, and timesteps `T` |
| `FecundityReduction` (Transition Matrix) | Scalar, `N` vector, `S` stage vector, `N x T` matrix, or `N x S x T` array | Broadcast over nodes `N`, life stages `S`, and timesteps `T` |
| `InitialInvasion` vs `InitBioP` | Binary `N` vector (`0` or `1`) vs scalar proportion in `[0, 1]` | Mutually alternative initial infestation specification (`InitialInvasion = NA` activates `InitBioP`) |
| `InitialInfo` vs `InitInfoP` | Binary `N` vector (`0` or `1`) vs scalar proportion in `[0, 1]` | Mutually alternative initial awareness specification |

### Simulation Output Tensors and Validation CSV Schemas

```r
# Core simulation state tensors returned across Nperm realizations (T = Ntimesteps)
# 1. Ordinary Meta (INApestMeta, INApestMetaParallel):
#    array[node = 1..N, timestep = 1..T, perm = 1..Nperm]
# 2. Multiple-Land-Use Meta (INApestMetaMultipleLandUse, Parallel variant):
#    array[node = 1..N, landuse = 1..L, timestep = 1..T, perm = 1..Nperm]
# 3. Transition-Matrix Meta (INApestMetaTransitionMatrix, Parallel variant):
#    array[node = 1..N, stage = 1..S, timestep = 1..T, perm = 1..Nperm]
# 4. Presence-Absence Heatmap Input (InvasionProbs):
#    matrix[node = 1..N, year = 1..Ntimesteps]  # mean occupancy probability in [0, 1]

# Repeatability CSV table schemas consumed by 04_plot_results.R
# mortality_by_fecundity_results.csv:
#   mortality (num), fecundity_reduction (num), final_population_mean (num), q05 (num), q95 (num)
# landuse_mortality_fecundity_results.csv:
#   mortality (num), pattern (chr), node1_LU1_mean (num), node2_LU2_mean (num),
#   node3_LU3_mean (num), FR_LU1 (num), FR_LU2 (num), FR_LU3 (num)
```

### Key State Invariants

1. **Independence of management mechanisms**: `FecundityReduction` is applied strictly *after* survival and management mortality and *only* at nodes or strata where `managing` is active; it is decoupled from mortality and from `SpreadReduction`.
2. **Zero-default backward compatibility**: Setting `FecundityReduction = 0` preserves exact prior behavior across all Meta regression cases.
3. **Capacity and integer bounds**: Nodes flagged by `k_is_0` cannot sustain local abundance, and discrete counts are clamped at `maxinteger` to prevent 32-bit R integer overflow.
4. **Permutation independence**: Realizations `1..Nperm` share static input tensors and execute independently, enabling embarrassingly parallel execution over permutations.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

The repository provides an R function API, `Rscript` CLI execution entry points, and file-based CSV, shapefile, PNG, and HTML IO contracts. No HTTP routes, network sockets, or RPC servers exist in this repository.

### Primary R Programmatic Interfaces

| Function or Hook | Defining or Exercising Module | Signature and Contract |
| :--- | :--- | :--- |
| `INApest()`, `INApestParallel()`, `INApestNoINAScene()`, `INApestParallelNoINAscene()` | `INApest INApestMeta core function code/INApest.R`, `Chilean needle grass/Test Code and Data/Scripts/INApest.R`, `INApestParallel.R` | `(ModelName, Nperm, Ntimesteps, DetectionProb, DetectionSD = NULL, ManageProb, ManageSD = NULL, EradicationProb, EradicationSD = NULL, SpreadReduction, SpreadReductionSD = NULL, InitialInvasion, InitBioP, InitialInfo, InitInfoP, EnvEstabProb, SDDprob, SEAM, LDDprob, OutputDir, ...)` |
| `default_meta_ld()` (current 13-arg `LocalDynamics` hook) | `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/02_current_meta_serial_parallel_smoke.R` | `(sddprob, nodepropaguleproduction, nodeenvestabprob, n, lddprob, lddrate, k_is_0, nodeK, nodepropaguleestablishment, nodespreadreduction, nodefecundityreduction, managing, maxinteger)` |
| Legacy 12-arg `LocalDynamics` adapter | `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/02_current_meta_serial_parallel_smoke.R` | Same parameters as `default_meta_ld()` omitting `nodefecundityreduction`; delegates with `nodefecundityreduction = 0` |
| `INApestMetaPoint()` (alias `INApestPoint()`) | `INApest INApestMeta core function code/INApestMetaPoint.R`, `INApest_Point_Models_2026-08-19/README.md` | Canonical point-based analogue of `INApestMeta()` operating on base-R numeric grids and spatial schedules |
| `INApestPointTransitionMatrix()` | `INApest INApestMeta core function code/INApestPointTransitionMatrix.R` | Stage-structured point engine supporting optional spatial movement during adjacent stage progression |
| Heatmap plotters (2 functions) | `Chilean needle grass/Test Code and Data/Scripts/INApestHeatMaps.R` | `(ShapeObject, InvasionProbs, ImageDir)` and `(XY, InvasionProbs, ImageDir)` exporting per-year ggplot2 maps over `[0, 1]` |
| Cartographic regional renderer | `Chilean needle grass/Test Code and Data/Scripts/INA_Function_Plot_InfestationHeatMaps_V03.R` | Batch wrapper `(Nyears, InvasionProbResults, ImageDir, FarmPolygons, TitleStem, FileNameStem, Coastline, Hillshade, Regions, ...)` plus 11 map, palette, and axis helpers |

### CLI Invocations and File IO Protocols

| Invocation | Required Context | Output Artifacts and Exit Semantics |
| :--- | :--- | :--- |
| `Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R` | Native R (`INAPEST_BUNDLE_ROOT` configured) | Writes CSVs to `INAPEST_TEST_OUT`, renders two PNG plots, prints `PASS:` summary on exit `0` |
| `Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/05_native_psock_validation_current.R` | Native R with >= 3 cores | Forces multi-worker PSOCK clusters and validates serial versus parallel `z <= 4` agreement |
| `Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/06_reproduce_scientific_results_serial.R` | Native R | Regenerates scientific CSV tables serially and verifies `all.equal(..., check.attributes = FALSE)` against archived CSVs |
| `Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/04_plot_results.R` | `INAPEST_BUNDLE_ROOT` and `INAPEST_TEST_OUT` | Reads `mortality_by_fecundity_results.csv` and `landuse_mortality_fecundity_results.csv`; writes two base-R PNG plots (1400x900 and 1200x800 at 160 dpi) |

Static HTML reports (such as `INApest_FecundityReduction_repeatability_bundle_2026-08-19/FecundityReduction_repeatability_report.html`) serve as self-contained human-readable technical deliverables with embedded visual outputs.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Presence-Absence Invasion Dynamics (`INApest`)

Modern `INApest()` implementations execute the former `INAscene()` algorithm natively in R without calling the `INA` package. For each realization `p = 1..Nperm`:

1. **Initialization**: Populate binary node infestation vector from `InitialInvasion` (or random draw governed by `InitBioP`) and awareness vector from `InitialInfo` (or `InitInfoP`). Draw node-level probabilities if `*SD` arguments are non-null.
2. **Detection and Information Spread**: At timestep `t`, infested nodes are detected according to `DetectionProb[, t]`. Awareness spreads from informed nodes across `SEAM`, augmented by `ExternalInfoProb` (scalar, vector, or `N x T` matrix).
3. **Management and Eradication**: Informed nodes adopt management with probability `ManageProb[, t]`. Managed infested nodes are eradicated with probability `EradicationProb[, t]`, in addition to any background local extinction probability.
4. **Dispersal and Establishment**: Surviving infested nodes disperse to target nodes via `SDDprob` and `LDDprob`, with outgoing spread probability from managed source nodes multiplied by `(1 - SpreadReduction[, t])`. External invasion pressure (`ExternalInvProb`) adds exogenous arrivals. Newly colonized nodes establish with probability `EnvEstabProb[, t]`.
5. **Persistence**: Results across realizations and timesteps are aggregated into occupancy probability matrices and written under `OutputDir` prefixed by `ModelName`.

### 7.2 Metapopulation Local Dynamics and `FecundityReduction`

Within `INApestMeta` and its multi-land-use and transition-matrix variants, each discrete timestep applies survival, management mortality, and local reproduction via `default_meta_ld()` (or a user-supplied `LocalDynamics` function):

1. **Survival and Management Mortality**: Apply baseline survival and management-induced mortality to current abundance vector `n`.
2. **Post-Mortality Reproduction**: Compute per-capita propagule output from `nodepropaguleproduction`. Wherever `managing` is active, scale per-capita fecundity by `(1 - nodefecundityreduction)`. Unmanaged nodes receive zero fecundity reduction.
3. **Propagule Dispersal and Establishment**: Route propagules through `sddprob` and `lddprob` (governed by `lddrate`), attenuating outgoing dispersal from managed sources via `nodespreadreduction`. Filter arriving propagules by `nodepropaguleestablishment` and `nodeenvestabprob`.
4. **Capacity and Overflow Clamping**: Zero out abundance where `k_is_0` is true, constrain abundance by carrying capacity `nodeK`, and cap discrete integer values at `maxinteger`.
5. **Specialized Dynamics Extensions**:
   - **Transition-matrix engines**: Multiply stage vectors by stage transition matrices, apply stage-indexed `FecundityReduction`, and allow optional movement between locations during adjacent stage transitions.
   - **Continuous-time RK4 modules**: Integrate ODE right-hand sides (single-species, coupled biology, host-pathogen, and multi-land-use transition-matrix variants) across each timestep interval via fourth-order Runge-Kutta.
   - **Point models**: Evaluate spatial dispersal kernels, habitat grids, and spatial management schedules natively on base-R numeric matrices.

### 7.3 Parallel Execution and Monte Carlo Statistical Verification

Parallel variants distribute the `1..Nperm` realization loop across a `parallel` PSOCK cluster. When `parallel::detectCores()` returns `NA` or `<= 1L` (such as inside WebR WebAssembly), parallel functions fall back to sequential execution, preserving exact single-core RNG reproducibility. On multi-core hosts, worker RNG streams intentionally differ from single-core streams, so `05_native_psock_validation_current.R` and `native_psock_validation_original.R` verify statistical agreement rather than realization identity:

```r
# Dimension-agnostic tensor summary and serial vs PSOCK z-test
summarise_tensor <- function(x, time_dim, perm_dim, timestep) {
  perm_n <- dim(x)[perm_dim]
  vals <- vapply(seq_len(perm_n), function(i) {
    idx <- rep(list(TRUE), length(dim(x)))
    idx[[time_dim]] <- timestep
    idx[[perm_dim]] <- i
    sum(do.call(`[`, c(list(x), idx, list(drop = TRUE))))
  }, numeric(1))
  c(mean = mean(vals), se = stats::sd(vals) / sqrt(length(vals)))
}

compare_serial_parallel <- function(s, p) {
  denom <- sqrt(s["se"]^2 + p["se"]^2)
  z <- if (denom == 0) ifelse(s["mean"] == p["mean"], 0, Inf) else abs(s["mean"] - p["mean"]) / denom
  c(serial_mean = s["mean"], parallel_mean = p["mean"], z = z, pass = z <= 4)
}
```

Single-core repeatability verification in `03_compare_archived_and_rerun.R` asserts strict byte-level line equality (`identical(readLines(a), readLines(b))`) across all archived evidence CSVs, while `06_reproduce_scientific_results_serial.R` asserts numeric table equality (`isTRUE(all.equal(a, b, check.attributes = FALSE))`) with deterministic seeding (`set.seed(20260818L)`).

### 7.4 Chilean Needle Grass Seedbank Eradication Calibration

Regional Blind River scripts (`INA__BlindRiver_NoLDDParallel.R`, `INA__BlindRiver_SocialNetworksParallel.R`, `INA__BlindRiver_TestingApril2023.R`) derive `EradicationProb` deterministically from a glyphosate seedbank-depletion model before invoking `INApest`:

```r
Ntimesteps <- 80; Nseeds <- numeric(Ntimesteps); N0 <- 1500
SeedBankLoss <- 0.61; Germination <- 0.064
for (i in seq_len(Ntimesteps)) {
  Nseeds[i] <- N0 * (1 - (SeedBankLoss + Germination))
  N0 <- Nseeds[i]
}
# Effective eradication when density drops below 1 seed per hectare (1e-4 per m^2)
EradicationYear <- length(Nseeds[Nseeds > 1 / 10^4])  # 14 years
EradicationProb <- 1 - (1 - 0.95)^(1 / EradicationYear)
CompleteDetectionProb <- 0.25  # 50% farmer ID confidence * 50% full patch detection
EradicationProb <- EradicationProb * CompleteDetectionProb
```

Benchmarking notes in the Blind River scripts record roughly a 3-fold speedup on Marlborough farm networks using 8 cores, with negligible runtime difference after removing `INAscene()`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Controls

| Variable or Setting | Scope | Default or Observed Value | Behavior |
| :--- | :--- | :--- | :--- |
| `INAPEST_BUNDLE_ROOT` | `00_run_all.R`, `04_plot_results.R` | Hardcoded Windows path in `00_run_all.R`; `"."` fallback in `04_plot_results.R` | Root directory for reading CSV inputs and writing rerun results and figures |
| `INAPEST_TEST_OUT` | `00_run_all.R`, `01`, `04`, `06` | Rerun or native serial reproduction directory | Destination directory for generated validation CSV tables |
| `parallel::detectCores()` | `00_run_all.R`, parallel engines | Host CPU count | Selects single-core archived path (`<= 1L`) versus multi-core serial + PSOCK split |
| RNG seeds (`set.seed`) | Validation and test scripts | `20260818L` (repeatability), `42` (ExternalInfo and ExternalInvasion tests) | Deterministic realization seeding per scenario call |
| `memory.limit(size = 600000)` | Legacy April 2023 Blind River scripts | `600000` MB (Windows only) | Legacy R memory cap override for large regional arrays |
| NZ regional council list | Regional Chilean needle grass scripts | 15 codes (`AUCK`, `EBOP`, `CANT`, `OTAG`, `GISB`, `WAIK`, `HBAY`, `MNWG`, `WELL`, `MARL`, `STHL`, `NRTH`, `TNKI`, `TASM`, `NELS`) | Indexes regional shapefiles and output folders (`region = 10` selects `MARL`) |

### Error Handling and Edge Cases

- **Input validation assertions**: Validation scripts (`01_validate_fecundity_reduction_current.R`, `02_current_meta_serial_parallel_smoke.R`, `06_reproduce_scientific_results_serial.R`) wrap invalid-input probes with `tryCatch(..., error = function(e) conditionMessage(e))` to confirm deterministic rejection of malformed `FecundityReduction` shapes and out-of-range parameters.
- **Filesystem safety**: `04_plot_results.R` calls `normalizePath(..., mustWork = TRUE)` to fail fast on missing bundle roots, while output directories are created idempotently with `dir.create(..., recursive = TRUE, showWarnings = FALSE)`.
- **Debug guardrails**: The development runner in `Chilean needle grass/Test Code and Data/Scripts/INA_Function_Plot_InfestationHeatMaps_V03.R` raises an explicit runtime `warning("This function is for development and debugging only.", call. = TRUE)`.
- **Zero-variance boundary**: In serial versus parallel z-tests, when `denom == 0`, exact mean equality yields `z = 0` (`pass = TRUE`) while any discrepancy yields `z = Inf` (`pass = FALSE`).
- **Portability caveats**: `00_run_all.R` embeds a hardcoded Windows OneDrive `bundle_root`, and `INA_Function_Plot_InfestationHeatMaps_V03.R` defaults spatial layer loaders (`fun.map.coastline`, `fun.map.hillshade`, `fun.map.region`) to internal network drive GIS paths. Reimplementations must parameterize all base paths via environment variables or function arguments.
- **Single-core WebAssembly constraints**: WebR cannot spawn multi-process PSOCK workers; parallel entry points must detect single-core environments and fall back cleanly to sequential execution.

### Packaging and Deployment

Code is distributed as raw R source scripts alongside frozen dated handoff snapshots (`INApest INApestMeta core function code/INApest_ALL_CURRENT_SOURCE_20260928/R/INApest.R`, `INApest INApestMeta core function code/SimEngine/R/INApest.R`, and `INApest INApestMeta core function code/INApest_pathogen_definitive_sources_GitHub_2026-09-04/github_upload/INApest INApestMeta core function code/INApest.R`) rather than a built R tarball. Output logs during batch tests are silenced with `invisible(capture.output(do.call(fun, args)))`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

No compilation step is required for native R execution. Before running the repeatability pipeline on non-Windows hosts, update `bundle_root` in `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R` to the local checkout path or run the individual scripts with `INAPEST_BUNDLE_ROOT` and `INAPEST_TEST_OUT` exported:

```bash
# 1. Run full native repeatability orchestrator (auto-selects single-core or multi-core branch)
Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R

# 2. Run native serial scientific reproduction directly
Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/06_reproduce_scientific_results_serial.R

# 3. Validate true multi-worker PSOCK statistical agreement (requires >= 3 CPU cores)
Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/05_native_psock_validation_current.R

# 4. Regenerate base-R demonstration PNG figures from CSV outputs
Rscript INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/04_plot_results.R
```

### Ordered Reimplementation Roadmap

1. **Parameter Normalization Layer**: Implement dimension validation and broadcasting for scalar, node-vector, land-use, stage, and time-indexed arrays (Section 5), enforcing `[0, 1]` bounds and descriptive `stop()` messages for invalid shapes.
2. **Presence-Absence Engine (`INApest`)**: Implement the native timestep loop (Section 7.1) supporting `SDDprob`, `LDDprob`, `SEAM`, `EnvEstabProb`, `ExternalInfoProb`, `ExternalInvProb`, local extinction, `*SD` uncertainty, and `InitialInvasion` or `InitBioP` initialization.
3. **Metapopulation and `LocalDynamics` Engines**: Implement `INApestMeta`, `INApestMetaMultipleLandUse`, and `INApestMetaTransitionMatrix` with `default_meta_ld()` (Section 7.2), strict post-mortality `FecundityReduction`, `k_is_0` and `maxinteger` guards, backward-compatible 12-argument `LocalDynamics` hook detection, and RK4 continuous-time ODE integrators.
4. **Point and Biosecurity Extension Modules**: Implement base-R spatial-grid point models (`INApestMetaPoint`, alias `INApestPoint`, `INApestPointTransitionMatrix`) with habitat and management schedules, followed by biocontrol, pathogen, Proof-of-Freedom, Probability-of-Absence, and analytical modules.
5. **PSOCK Parallel Wrappers**: Wrap realization loops using `parallel` PSOCK clusters with automatic single-core fallback when `detectCores() <= 1L`.
6. **Validation and Visualization Suite**: Port the repeatability tests (exact single-core text comparison, `FecundityReduction = 0` regression parity, `z <= 4` serial versus PSOCK agreement), base-R figure scripts, and ggplot2 or cartographic heatmap renderers.

### Grounded Source Provenance

- **Root and release documentation inspected**: `README.md`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/README.md`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/results/README.md`, `INApest_Point_Models_2026-08-19/README.md`, `INApest_analytical_programmed_stop_update_2026-08-14/README.md`, `INApest_corrected_source_release_2026-08-17/README.md`, `INApest_programmed_info_stop_update_R_tested/README.md`, `INApest_temporal_connectivity_update/README.md`, `INApest INApestMeta core function code/SimEngine/README.md`, `INApest INApestMeta core function code/INApest_ALL_CURRENT_SOURCE_20260928/README.md`, `INApest INApestMeta core function code/INApest_latest_source_GitHub_handoff_2026-08-27/README_FIRST.md`, `INApest INApestMeta core function code/INApest_latest_source_files_2026-08-19/README.txt`, `INApest INApestMeta core function code/INApest_pathogen_definitive_sources_GitHub_2026-09-04/README_GITHUB_UPLOAD.md`, `INApest INApestMeta core function code/INApest_temporal_connectivity_update/README.md`, `INApest INApestMeta core function code/POA validation 1-9-2026/README_FIRST.md`.
- **Repeatability and validation scripts inspected**: `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/00_run_all.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/01_validate_fecundity_reduction_current.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/02_current_meta_serial_parallel_smoke.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/03_compare_archived_and_rerun.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/04_plot_results.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/05_native_psock_validation_current.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/06_reproduce_scientific_results_serial.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/native_psock_validation_original.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/scripts/validation_fecundity_reduction_original.R`, `INApest_FecundityReduction_repeatability_bundle_2026-08-19/FecundityReduction_repeatability_report.html`.
- **Chilean needle grass scripts inspected**: `Chilean needle grass/Code used in Neobiota ms/A0_Mainline Batch File.R`, `Chilean needle grass/Code used in SLMACC final report/A0_Mainline Batch File.R`, `Chilean needle grass/Test Code and Data/Scripts/ExternalInfo TestingMay2025.R`, `Chilean needle grass/Test Code and Data/Scripts/ExternalInvasion TestingMay2025.R`, `Chilean needle grass/Test Code and Data/Scripts/INA_Function_Plot_InfestationHeatMaps_V03.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_NoLDDParallel.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_SocialNetworksParallel.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingApril2023.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingApril2023Parallel.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingApril2023ParallelNoINAScene.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingApril2023v2.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingAugust2023ExternalInfo.R`, `Chilean needle grass/Test Code and Data/Scripts/INA__BlindRiver_TestingAugust2023ParallelNoINAScene.R`, `Chilean needle grass/Test Code and Data/Scripts/INApest.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestHeatMaps.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestNoINAScene.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestParallel.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestParallelNoINAscene.R`, `Chilean needle grass/Test Code and Data/Scripts/INApestParallelTestingMay2025.R`.
- **Core engine tree and snapshots verified**: `INApest INApestMeta core function code/INApest.R`, `INApestParallel.R`, `INApestParallelInAScene.R`, `INApestMeta.r`, `INApestMetaParallel.r`, `INApestMetaMultipleLandUse.r`, `INApestMetaParallelMultipleLandUse.r`, `INApestMetaTransitionMatrix.r`, `INApestMetaTransitionMatrixParallel.r`, `INApestMetaTransitionMatrixMultipleLandUse.R`, `INApestContinuousLocalDynamics.R`, `INApestMetaRK4LocalDynamics.R`, `INApestMetaRK4CoupledBiologyLocalDynamics.R`, `INApestMetaRK4HostPathogenLocalDynamics.R`, `INApestMLURK4LocalDynamics.R`, `INApestMLURK4CoupledBiologyLocalDynamics.R`, `INApestMLURK4HostPathogenLocalDynamics.R`, `INApestMLUTMRK4.R`, `INApestMetaPoint.R`, `INApestMetaPointParallel.R`, `INApestMetaPointContinuousBiology.R`, `INApestPointTransitionMatrix.R`, `INApestPointTransitionMatrixParallel.R`, `INApestPointTransitionMatrixContinuousBiology.R`, `INApestPointPathogen.R`, `INApestBiocontrol.R`, `INApestBiocontrolPointAdapter.R`, `INApestPathogen.R`, `INApestPathogenPoF.R`, `INApestPathogenTransitionMatrix.R`, `INApestAnalytical.R`, `INApestProofOfFreedom.R`, `INApestPoA.R`, `INApestPoAVertebrate.R`, `INApest INapestMeta core function code/INApestINAscene.R`, `INApest INApestMeta core function code/INApest_definitive_pathogen_functions_2026-08-25_validated_patch/pof_patch_updated/src/INApest.R`, `INApest INApestMeta core function code/INApest_latest_source_files_2026-08-19/INApest.R`, `INApest INApestMeta core function code/INApest_temporal_connectivity_update/modified/INApest.R`, `INApest INApestMeta core function code/Oldversions/INApest.R`, `INApest INApestMeta core function code/archive 25-08-26/INApest.R`, `INApest INApestMeta core function code/INApest INApestMeta core function code/INApest.R`.
- **Grounded symbols**: `INApest`, `INApestParallel`, `INApestMeta`, `INApestMetaParallel`, `INApestMetaMultipleLandUse`, `INApestMetaParallelMultipleLandUse`, `INApestMetaTransitionMatrix`, `INApestMetaTransitionMatrixParallel`, `INApestMetaPoint`, `INApestPoint`, `INApestPointTransitionMatrix`, `INAscene`, `default_meta_ld`, `LocalDynamics`, `FecundityReduction`, `SpreadReduction`, `DetectionProb`, `DetectionSD`, `ManageProb`, `ManageSD`, `EradicationProb`, `EradicationSD`, `InitialInvasion`, `InitBioP`, `InitialInfo`, `InitInfoP`, `ExternalInfoProb`, `ExternalInfoProbMatrix`, `ExternalInvProb`, `ExternalInvProbMatrix`, `EnvEstabProb`, `SDDprob`, `LDDprob`, `SEAM`, `OutputDir`, `ModelName`, `Nperm`, `Ntimesteps`, `INAPEST_BUNDLE_ROOT`, `INAPEST_TEST_OUT`, `fun.map.breaks`, `fun.map.coastline`, `fun.map.hillshade`, `fun.map.region`, `fun.string.exp`, `add.alpha`.