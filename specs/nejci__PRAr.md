# nejci/PRAr — Reimplementation Specification

- **Rank**: 17
- **Repository**: `nejci/PRAr`
- **URL**: https://github.com/nejci/PRAr
- **Commit / Snapshot**: `5eae71e248b35dfc025fc3825410fc2959673f67` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`nejci/PRAr` implements **Partition Relevance Analysis with the reduction step (PRAr)** for weighted cluster ensembles, serving as the reference codebase for the paper *Weighted Cluster Ensemble Based on Partition Relevance Analysis With Reduction Step*. Standard unweighted cluster ensembles degrade when low-quality base partitions pollute consensus, while conventional Partition Relevance Analysis (PRA) suffers when correlated or noisy internal Cluster Validity Indices (CVIs) skew partition weights. PRAr introduces an unsupervised feature-reduction stage between CVI unification and partition weight aggregation.

Core capabilities include:
- Loading, registering, and reversibly normalizing tabular datasets via the bundled pre-release **Pepelka** MATLAB clustering toolbox.
- Generating diverse clustering ensembles with optional subsampling and feature deletion, including self-tuning spectral clustering and Normalized Cuts with native C++ sparse-matrix acceleration.
- Evaluating internal CVIs, unifying their polarity and scale into a Partition Relevance Matrix (`PRM`), pruning redundant CVIs via unsupervised feature reduction, computing per-partition weights, and executing weighted consensus clustering.
- Evaluating consensus partitions with external validity indices (including Adjusted Mutual Information, Adjusted Rand Index, B-Cubed, and Variation of Information) and running a seven-stage experimental benchmark coupled with Python violin plots and Bayesian statistical comparisons.

Explicit non-goals: this repository is an offline scientific batch-computing suite; it provides no HTTP server, network RPC interface, database layer, streaming ingestion, or packaged desktop installer.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly MATLAB (4.22 MB) backed by C++ (694 KB) and C (243 KB) MATLAB MEX extensions, plus three Python 3 presentation and statistical analysis scripts and LaTeX table generators. Verified reference platform from `README.md`: MATLAB R2019b and Python 3.8.2 on Windows 10.

| Layer | Component or Package | Source Manifest or File | Role |
| :--- | :--- | :--- | :--- |
| Primary Runtime | MATLAB (R2019b reference) + Parallel Computing Toolbox | `README.md`, `Pepelka/core/pool_init.m` | Executes Pepelka toolbox, PRAr weighting, consensus clustering, and `parfor` workers |
| Analysis Runtime | Python 3 (3.8.2 reference) | `README.md`, `requirements.txt` | Runs statistical tests and figure generation invoked from MATLAB experiment steps |
| Python Stats | `baycomp`, `numpy` | `requirements.txt`, `experiment/BayesianAnalysis.py` | Bayesian comparison of algorithm AMI scores across `GENE` and `REAL` datasets |
| Python Plotting | `seaborn`, `matplotlib` | `requirements.txt`, `experiment/plotViolins.py` | Violin plots summarizing experimental clustering performance distributions |
| Native Graph Lib | `libmbgl` (Boost Graph Library 1.36 headers via `BOOST_DIR`) | `Pepelka/misc/matlab_BGL/libmbgl/libmbgl.sln`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile` | C++ graph algorithms (components, layouts, max flow, shortest paths) for MATLAB |
| Native MEX Kernels | C++ sparse linear algebra and affinity; C Gabriel graph | `Pepelka/methods/NC/a_times_b_cmplx.cpp`, `Pepelka/methods/SPECLS/dist2aff.cpp`, `Pepelka/validation/indexDNmod/MEX/gabriel.c` | Accelerates Normalized Cuts, spectral local scaling, and modified Dunn index |
| Document Toolchain | `latex`, `bibtex`, `dvips` | `Pepelka/misc/SpectraLib/doc/makefile`, `example/latexTable.m` | Compiles SpectraLib docs and formats PRAr matrices (`V`, `U`, `R`) into LaTeX tables |
| Licensing | MIT License; VChooseK attribution | `LICENSE`, `Pepelka/credits/license_VChooseK.txt` | Repository licensing and third-party combinatorial credit |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a layered scientific pipeline architecture: repository bootstrap scripts initialize MATLAB paths for the bundled Pepelka toolbox; Pepelka provides modular core primitives, clustering methods, native MEX backends, and validation extensions; and top-level demo and experiment harnesses orchestrate full benchmarks and shell out to Python for Bayesian reporting.

| Architectural Layer | Exact Repository Files | Responsibilities |
| :--- | :--- | :--- |
| Bootstrap and Metadata | `setup.m`, `Pepelka/setup.m`, `README.md`, `requirements.txt`, `LICENSE`, `.gitignore` | Configures MATLAB search paths, injects Pepelka root into `Pepelka/core/pplk_homeDir.m`, declares Python dependencies |
| Pepelka Data, Math, and Pool Primitives | `Pepelka/core/pplk_homeDir.m`, `Pepelka/core/pplk_setParamsDefault.m`, `Pepelka/core/pplk_loadData.m`, `Pepelka/core/pplk_normalize.m`, `Pepelka/core/pplk_dimEstimation.m`, `Pepelka/core/pplk_dist2sim.m`, `Pepelka/core/sqdistance2.m`, `Pepelka/core/nchoose2.m`, `Pepelka/core/pplk_nchoosek2.m`, `Pepelka/core/pool_init.m`, `Pepelka/core/pool_close.m`, `Pepelka/datasets/datasets_names.txt` | Path resolution, default clusterer configs, dataset registry lookup, reversible normalization, dimensionality estimation, distance and combinatorial kernels, parallel pool lifecycle |
| Pepelka Clustering, Ensembles, and PRAr Core | `Pepelka/core/pplk_runClusterer.m`, `Pepelka/core/pplk_runClustererDel.m`, `Pepelka/core/pplk_genEns.m`, `Pepelka/core/pplk_diversityEns.m`, `Pepelka/core/pplk_validInt.m`, `Pepelka/core/pplk_validExt.m`, `Pepelka/core/pplk_unifyPRM.m`, `Pepelka/core/pplk_featureReduce.m`, `Pepelka/core/pplk_weightPRM.m`, `Pepelka/core/pplk_partitionRelevance.m`, `Pepelka/core/pplk_consEns.m` | Single clustering, feature-deletion clustering, ensemble generation, diversity scoring, internal and external CVIs, PRM unification, CVI feature reduction, partition weighting, consensus aggregation |
| Pepelka Visualization and Demo | `Pepelka/core/pplk_scatterPlot.m`, `Pepelka/core/pplk_profilePlot.m`, `Pepelka/core/pplk_validPlot.m`, `Pepelka/core/pplk_validPlotMulti.m`, `Pepelka/core/pplk_demo.m` | Cluster scatter and profile plots, single-method and multi-method CVI curves, end-to-end Pepelka demonstration |
| Clustering Methods and MEX Backends | `Pepelka/methods/SPECLS/SPECLS.m`, `Pepelka/methods/SPECLS/SPECLS2.m`, `Pepelka/methods/SPECLS/SPECLS3.m`, `Pepelka/methods/SPECLS/SPECLS_eigv.m`, `Pepelka/methods/SPECLS/SPECLSorig.m`, `Pepelka/methods/SPECLS/dist2aff.cpp`, `Pepelka/methods/NC/a_times_b_cmplx.cpp`, `Pepelka/methods/NC/affinityic.cpp`, `Pepelka/methods/NC/cimgnbmap.cpp`, `Pepelka/methods/NC/mex_w_times_x_symmetric.cpp`, `Pepelka/methods/NC/sparsifyc.cpp`, `Pepelka/methods/NC/spmtimesd.cpp` | Self-tuning local-scaling spectral clustering variants (`SPECLS`, `SPECLS2`), affinity construction, and Normalized Cuts sparse CSC and CSR C++ MEX kernels |
| Validation Extensions | `Pepelka/validation/BCUBED/bCubedCluster.m`, `Pepelka/validation/BCUBED/bCubedClusterRecall.m`, `Pepelka/validation/BCUBED/bCubedElement.m`, `Pepelka/validation/indexDNmod/MEX/gabriel.c`, `Pepelka/validation/voi2.m`, `Pepelka/validation/voi3.m` | B-Cubed cluster and element metrics, Gabriel graph MEX kernel for modified Dunn index, and Variation of Information |
| Third-Party Spectral and Graph Libs | `Pepelka/misc/SpectraLib/demo/spectral_demo.m`, `Pepelka/misc/SpectraLib/doc/makefile`, `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl.h`, `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl_types.h`, `Pepelka/misc/matlab_BGL/libmbgl/components.cc`, `Pepelka/misc/matlab_BGL/libmbgl/crm_graph.hpp`, `Pepelka/misc/matlab_BGL/libmbgl/layouts.cc`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_util.hpp`, `Pepelka/misc/matlab_BGL/libmbgl/max_flow.cc`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl.sln`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile` | Bundled SpectraLib demo and documentation build plus C++ `matlab_BGL` graph wrapper and test harness |
| Worked PRAr Example | `example/demo_PRAr.m`, `example/latexTable.m`, `example/V_tab.tex`, `example/U_tab.tex`, `example/R_tab.tex` | Demonstrates PRAr workflow and exports raw (`V`), unified (`U`), and reduced (`R`) PRM LaTeX tables |
| Paper Experiment Harness | `experiment/runExperiment.m`, `experiment/step1_config.m`, `experiment/step2_gatherWithProtocols.m`, `experiment/step3_exportScores.m`, `experiment/step4_runPyPlotViolins.m`, `experiment/step5_runPyBayesAnalysis.m`, `experiment/step6_PRAr_heatmaps.m`, `experiment/step7_createTables.m`, `experiment/preparePRArConfig.m`, `experiment/consensusFunction.m`, `experiment/consensusFunction_parfor.m`, `experiment/renameAlgorithms.m`, `experiment/data.py`, `experiment/plotViolins.py`, `experiment/BayesianAnalysis.py` | Seven-stage reproducible benchmark pipeline, serial and `parfor` consensus execution, algorithm label mapping, AMI score export, Python visualization and Bayesian testing, heatmap and LaTeX table generation |

## 4. Entry Points and Execution Flow

Five distinct entry points drive setup, interactive exploration, benchmark reproduction, Python post-processing, and direct library calls:

1. **Workspace Initialization**: `setup.m` (delegating to `Pepelka/setup.m`) adds repository directories to the MATLAB path and rewrites the path marker inside `Pepelka/core/pplk_homeDir.m` so toolbox subpaths resolve reliably.
2. **PRAr and Toolbox Demos**:
   - `example/demo_PRAr.m`: illustrates ensemble generation, PRAr weighting, weighted consensus clustering, and LaTeX table formatting via `example/latexTable.m` (producing artifacts matching `example/V_tab.tex`, `example/U_tab.tex`, and `example/R_tab.tex`).
   - `Pepelka/core/pplk_demo.m` (`pplk_demo`): loads the artificial ring dataset via `pplk_loadData`, visualizes ground truth via `pplk_scatterPlot`, and compares consensus methods such as `'STREHL-CSPA'` and `'LCE-CTS-SL'`.
   - `Pepelka/misc/SpectraLib/demo/spectral_demo.m`: demonstrates bundled SpectraLib spectral clustering.
3. **Full Experimental Reproduction**: `experiment/runExperiment.m` drives an ordered seven-step pipeline:
   - `experiment/step1_config.m` builds experiment grids using `experiment/preparePRArConfig.m` and display mappings via `experiment/renameAlgorithms.m`.
   - `experiment/step2_gatherWithProtocols.m` computes consensus partitions via `experiment/consensusFunction.m` (serial) or `experiment/consensusFunction_parfor.m` (parallel) and collects results under `average`, `best`, and `crossValid` evaluation protocols.
   - `experiment/step3_exportScores.m` writes per-protocol AMI score files for `GENE` and `REAL` suites into the `baycomp` import text files.
   - `experiment/step4_runPyPlotViolins.m` invokes `experiment/plotViolins.py` (which loads exported tables through `experiment/data.py`).
   - `experiment/step5_runPyBayesAnalysis.m` invokes `experiment/BayesianAnalysis.py` (using `experiment/data.py` and `baycomp`).
   - `experiment/step6_PRAr_heatmaps.m` renders PRAr weight and index heatmaps in MATLAB.
   - `experiment/step7_createTables.m` produces summary LaTeX tables.
4. **Programmatic Library Entry Points**: External MATLAB callers invoke `pplk_loadData`, `pplk_normalize`, `pplk_genEns`, `pplk_partitionRelevance`, `pplk_consEns`, and `pplk_validExt` directly.

```text
setup.m -> Pepelka/setup.m -> writes pplkPath in Pepelka/core/pplk_homeDir.m
                                   |
experiment/runExperiment.m         v
  step1_config.m (preparePRArConfig.m, renameAlgorithms.m)
  -> step2_gatherWithProtocols.m
       -> consensusFunction.m | consensusFunction_parfor.m (pool_init)
            -> pplk_loadData -> pplk_normalize -> pplk_genEns (pplk_runClusterer)
            -> pplk_partitionRelevance
                 -> pplk_validInt -> pplk_unifyPRM -> pplk_featureReduce -> pplk_weightPRM
            -> pplk_consEns -> pplk_validExt (ami, nmi, ARI, RI)
  -> step3_exportScores.m -> scores-{GENE,REAL}-AMI-{average,best,crossValid}.txt
  -> step4_runPyPlotViolins.m  -> experiment/plotViolins.py (experiment/data.py)
  -> step5_runPyBayesAnalysis.m -> experiment/BayesianAnalysis.py (experiment/data.py, baycomp)
  -> step6_PRAr_heatmaps.m -> step7_createTables.m
```

## 5. Core Data Models, Schemas, and State

All MATLAB algorithms exchange dense numeric matrices, cell arrays, and option structs rather than custom classes. The table below specifies the canonical in-memory schemas and invariants across Pepelka and PRAr.

| Entity | Representation and Shape | Fields, Types, and Invariants | Primary Producer or Consumer |
| :--- | :--- | :--- | :--- |
| Input Data `data` | `double [N x D]` | `N` samples (rows) by `D` features (columns); finite real values expected (non-finite filtered in `norm_histeqC_do`) | `pplk_loadData`, `pplk_normalize`, `pplk_genEns`, `pplk_validInt`, `SPECLS` |
| Ground Truth `labelsT` | `int [N x 1]` | Positive integer cluster IDs aligned row-wise with `data`; `kT = length(unique(labelsT))` | `pplk_loadData`, `pplk_validExt`, `pplk_demo` |
| Ensemble `labelsEns` | `int [N x E]` | `E` base clusterings stored in columns; `N` matches `size(data, 1)` | `pplk_genEns`, `pplk_diversityEns`, `pplk_partitionRelevance`, `pplk_consEns` |
| Ensemble Spec `methods` | `cell [M x 4]` | Row tuple `{methodName, repetitions, k, mode}` defining `M` clusterer groups | `pplk_genEns` |
| Raw CVI Matrix `V` | `double [E x M_cvi]` | Entry `(i, j)` holds internal CVI `j` for base partition `i`; optionally passed precomputed via `options.CVImat` | `pplk_validInt`, `pplk_unifyPRM`, `pplk_partitionRelevance`, `example/V_tab.tex` |
| Polarity Mask `mask` | `logical [1 x M_cvi]` | `1` marks min-optimal CVIs requiring polarity reversal; `0` marks max-optimal CVIs | `pplk_unifyPRM` |
| Unified and Reduced `PRM` | `double [E x M_cvi]` then `[E x k]` | Unified higher-is-better scores (`PRM`), optionally scaled to `[0, 1]`, reduced to `k <= M_cvi` columns with index vector `featInd` | `pplk_unifyPRM`, `pplk_featureReduce`, `pplk_weightPRM`, `example/U_tab.tex`, `example/R_tab.tex` |
| Partition `weights` | `double [E x 1]` or `[E x M_cvi]` | Non-negative partition relevance weights; sums to `1` under standard weighters, unnormalized under `*2` variants; matrix when `weightMode` is `'single'` | `pplk_weightPRM`, `pplk_partitionRelevance`, `pplk_consEns` |
| Consensus `labelsCons` | `int [N x 1]` | Final cluster assignment vector paired with scalar `numClust` | `pplk_consEns`, `pplk_validExt` |
| Normalization State `sNorm` | MATLAB `struct` | Stores method identifier and reversible parameter payload `p` (e.g., `[mean; std]` for `norm_zscore_init`, bin boundaries for `norm_histeqC_init`) | `pplk_normalize`, `som_norm_variable` |
| Default Params `params` | MATLAB `struct` | Clusterer parameter defaults plus `params.subsampling` configuration | `pplk_setParamsDefault`, `pplk_genEns`, `pplk_runClusterer` |
| Dataset Registry | Tab-delimited text (`\t`, `\r\n`) | Two string columns `[relativePath, datasetName]`; unique case-insensitive match invariant (`sum(mask) == 1`) | `Pepelka/datasets/datasets_names.txt`, `data_getNameTable`, `data_name2path`, `data_path2name` |
| Baycomp Score Tables | Text files (6 benchmark files) | Exported AMI score tables partitioned by benchmark suite (`GENE`, `REAL`) and protocol (`average`, `best`, `crossValid`) | `experiment/step3_exportScores.m`, `experiment/data.py`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-average.txt` (and 5 siblings) |

### Native C ABI Data Models (`matlab_BGL`)

`Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl_types.h` and `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl.h` define index width and visitor callback structs bridging MATLAB arrays to C++ Boost Graph Library traversals:

```c
/* Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl_types.h */
#ifdef MATLAB_BGL_LARGE_ARRAYS
typedef size_t mbglIndex;
typedef mbglIndex mbglDegreeType;
#else
typedef int mbglIndex;
typedef unsigned int mbglDegreeType;
#endif

/* Callback and layout descriptors in matlab_bgl.h */
typedef struct bfs_visitor_funcs_t;
typedef struct dfs_visitor_funcs_t;
typedef struct dijkstra_visitor_funcs_t;
typedef struct astar_visitor_funcs_t;
typedef struct bellman_ford_visitor_funcs_t;
typedef enum   gursoy_atun_layout_topology_t;
```

### Persistent and Runtime State Invariants

- **Path State**: `Pepelka/core/pplk_homeDir.m` holds a mutable source-level string `pplkPath = '';` bracketed by `%%%FIELD-PATH%%%` markers updated during setup.
- **Parallel Pool Singleton**: `pool_init` queries `gcp('nocreate')` and maintains a single MATLAB worker pool matching requested `num_threads`, torn down via `Pepelka/core/pool_close.m`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Because this repository has no HTTP, REST, or RPC endpoints, its external interfaces comprise the Pepelka MATLAB function API, C++ sparse-matrix MEX kernels, file-based MATLAB-to-Python exchange contracts, and native build targets.

### Pepelka Core and Spectral MATLAB API

| Function Signature | Defining File | Contract Summary |
| :--- | :--- | :--- |
| `pplkPath = pplk_homeDir(subFolder)` | `Pepelka/core/pplk_homeDir.m` | Returns Pepelka subfolder path (`'core'` default) |
| `params = pplk_setParamsDefault()` | `Pepelka/core/pplk_setParamsDefault.m` | Returns default parameter struct for clustering algorithms |
| `[data, labelsT, info] = pplk_loadData(datasetName)` | `Pepelka/core/pplk_loadData.m` | Loads dataset by filename, registry name, or legacy integer ID |
| `sD = pplk_normalize(sD, method, comps)` | `Pepelka/core/pplk_normalize.m` | Applies or reverts SOM-compatible normalization on matrix or struct |
| `dimEst = pplk_dimEstimation(data, method)` | `Pepelka/core/pplk_dimEstimation.m` | Intrinsic dimensionality (`'CorrDim'`, `'NearNbDim'`, `'GMST'`, `'PackingNumbers'`, `'EigValue'`) |
| `D = sqdistance2(A, B)` | `Pepelka/core/sqdistance2.m` | Vectorized pairwise squared Euclidean distances (1-arg or 2-arg) |
| `S = pplk_dist2sim(D, method, isGraph, sigma, order)` | `Pepelka/core/pplk_dist2sim.m` | Distance-to-similarity conversion (`'lin'`, `'lin2'`, `'ncut'`, `'gauss'`, `'gauss2'`, `'gauss3'`) |
| `Y = nchoose2(X)` and `c = pplk_nchoosek2(n, k)` | `Pepelka/core/nchoose2.m`, `Pepelka/core/pplk_nchoosek2.m` | Fast 2-element combinations and vectorized binomial coefficients |
| `pool_init(num_threads)` | `Pepelka/core/pool_init.m` | Starts or resizes MATLAB parallel pool (`NUMBER_OF_PROCESSORS - 2` default) |
| `[labels, moreInfo] = pplk_runClusterer(methodName, data, K, nRuns, params)` | `Pepelka/core/pplk_runClusterer.m` | Executes a single clustering algorithm for `nRuns` repetitions |
| `[labels, moreInfo] = pplk_runClustererDel(methodName, data, K, nRuns, params)` | `Pepelka/core/pplk_runClustererDel.m` | Runs single clustering algorithm with column deletion |
| `[labelsEns, moreInfo] = pplk_genEns(data, methods, params)` | `Pepelka/core/pplk_genEns.m` | Generates `[N x E]` ensemble from `M x 4` spec cell with optional subsampling |
| `[dvrsMean, dvrsSpread, dvrsComb1, dvrsComb2, accu] = pplk_diversityEns(labelsEns, labelsRef, method, measures)` | `Pepelka/core/pplk_diversityEns.m` | Pairwise (`'PW'`) or reference-based non-pairwise (`'NPW'`) ensemble diversity |
| `[validInt, list] = pplk_validInt(data, labels, methods, options)` | `Pepelka/core/pplk_validInt.m` | Computes internal CVIs (e.g., `'DN'`, `'SIL'`, `'WR'`, DB, CH, Dunn, KL, Han) |
| `[validExt, list, moreInfo] = pplk_validExt(labelsT, labelsCons, methods, options)` | `Pepelka/core/pplk_validExt.m` | Computes external CVIs (`'RI'`, `'ARI'`, `nmi`, `ami`, `ADCO`, confusion matrix `getcm`) |
| `PRM = pplk_unifyPRM(V, mask, method)` | `Pepelka/core/pplk_unifyPRM.m` | Aligns polarity via `mask` and scales CVI matrix `V` (`'range'` default) |
| `[dataR, featInd] = pplk_featureReduce(data, method, k, varargin)` | `Pepelka/core/pplk_featureReduce.m` | Unsupervised CVI feature selection and extraction (`'FSFS'`, `'LS'`, `'SPEC'`) |
| `weights = pplk_weightPRM(PRM, weightMethod, weightMode)` | `Pepelka/core/pplk_weightPRM.m` | Aggregates `PRM` rows into partition relevance weights |
| `[weights, PRM, featInd] = pplk_partitionRelevance(data, labelsEns, indicesList, unifyMethod, reduceMethod, weightMethod, weightMode, options)` | `Pepelka/core/pplk_partitionRelevance.m` | End-to-end PRAr orchestrator returning weights, `PRM`, and selected CVI indices |
| `[labelsCons, numClust, moreInfo] = pplk_consEns(labelsEns, K, method, params)` | `Pepelka/core/pplk_consEns.m` | Computes consensus clustering (e.g., `'BCE'`, `'STREHL-CSPA'`, `'LCE-CTS-SL'`) |
| `[labels, numClust, info] = SPECLS(data, K, Knn, mode, KMruns, KMiters)` | `Pepelka/methods/SPECLS/SPECLS.m` | Local-scaling spectral clustering (`'LS'` or `'RLS'` rotation mode) |
| `[labels, numClust, distBest, distHist] = SPECLS2(eigv, K, mode)` | `Pepelka/methods/SPECLS/SPECLS2.m` | Precomputed-eigenvector local-scaling spectral clustering (`'LS'` mode only) |
| `pplk_scatterPlot`, `pplk_profilePlot`, `pplk_validPlot`, `pplk_validPlotMulti` | `Pepelka/core/pplk_scatterPlot.m`, `Pepelka/core/pplk_profilePlot.m`, `Pepelka/core/pplk_validPlot.m`, `Pepelka/core/pplk_validPlotMulti.m` | Visualization of partitions, feature profiles, and validity curves |

### Native Sparse Linear Algebra Interface (`Pepelka/methods/NC/a_times_b_cmplx.cpp`)

The Normalized Cuts backend exposes 13 double-precision sparse linear algebra routines operating on Compressed Sparse Column (`CSC`) and Compressed Sparse Row (`CSR`) buffers (`val`, `indx`, `pntrb`) for real, complex, symmetric, triangular-solve, and dense-matrix products:
- Scaled matvec (`c = alpha * A * b + c` style): `CSC_VecMult_CaABC_double`, `CSR_VecMult_CaABC_double` (uses `mwIndex` pointers).
- Standard real and complex matvec: `CSC_VecMult_CAB_double`, `CSC_CmplxVecMult_CAB_double`, `CSR_VecMult_CAB_double`, `CSR_CmplxVecMult_CAB_double`.
- Symmetric CSR real and complex matvec: `CSRsymm_VecMult_CAB_double`, `CSRsymm_CmplxVecMult_CAB_double`.
- Lower and upper diagonal triangular solves: `CSC_VecTriangSlvLD_CAB_double`, `CSC_VecTriangSlvUD_CAB_double`, `CSR_VecTriangSlvLD_CAB_double`, `CSR_VecTriangSlvUD_CAB_double`.
- Dense matrix product: `CSC_MatMult_CAB_double(m, n, k, val, indx, pntrb, b, ldb, c, ldc)`.

### File-Based Interchange Protocols

- **MATLAB to Python Score Interchange**: `experiment/step3_exportScores.m` writes six AMI score files: `experiment/4-presentation/baycomp-import/scores-GENE-AMI-average.txt`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-best.txt`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-crossValid.txt`, `experiment/4-presentation/baycomp-import/scores-REAL-AMI-average.txt`, `experiment/4-presentation/baycomp-import/scores-REAL-AMI-best.txt`, and `experiment/4-presentation/baycomp-import/scores-REAL-AMI-crossValid.txt`. `experiment/step4_runPyPlotViolins.m` and `experiment/step5_runPyBayesAnalysis.m` invoke `experiment/plotViolins.py` and `experiment/BayesianAnalysis.py`, both reading these files through `experiment/data.py`.
- **LaTeX Export Protocol**: `example/latexTable.m` and `experiment/step7_createTables.m` serialize numeric matrices into `.tex` tabular files (`example/V_tab.tex`, `example/U_tab.tex`, `example/R_tab.tex`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Partition Relevance Analysis with Reduction Step (PRAr)

`pplk_partitionRelevance` executes a deterministic four-stage pipeline transforming base partitions `labelsEns` (`[N x E]`) into relevance weights:

```text
function [weights, PRM, featInd] = pplk_partitionRelevance(
    data, labelsEns, indicesList, unifyMethod, reduceMethod, weightMethod, weightMode, options):
  1. if options.CVImat exists:
       V = options.CVImat                    # allows data = []
     else:
       [V, mask] = pplk_validInt(data, labelsEns, indicesList, options)
  2. PRM = pplk_unifyPRM(V, mask, unifyMethod)
       # Reverses columns where mask(j) == 1, then scales each column:
       # 'range' (default [0,1]), 'minmax', 'range0', 'range1', 'pos', 'prob', 'rank', 'rank10'
  3. if reduceMethod is active:
       [PRM, featInd] = pplk_featureReduce(PRM, reduceMethod, k, options)
       # Unsupervised selection or extraction: 'FSFS', 'LS', 'SPEC'
     else:
       featInd = 1 : size(PRM, 2)
  4. weights = pplk_weightPRM(PRM, weightMethod, weightMode)
       # Aggregates rows of PRM into [E x 1] weights (or [E x k] if single mode)
  return weights, PRM, featInd
```

- **Stage 1 — Internal CVI Computation (`pplk_validInt`)**: Converts integer label vectors to cluster cells (`ind2cluster`), computes deviation and sum-of-squares indices (`valid_internal_deviation` returning `[DB, CH, Dunn, KL, Han, st]`), computes total (`T`), within-group (`W`), and between-group (`B`) sum-of-squares plus centroid diameter (`Sintra`) and linkage distance (`Sinter`) via `valid_sumsqures`, and Pearson-correlation equivalents via `valid_sumpearson` and `similarity_pearsonC`.
- **Stage 2 — PRM Unification (`pplk_unifyPRM`)**: Aligns index orientation so larger values represent stronger clusterings (`mask` flags indices to invert). Supports eight scaling modes: `'minmax'` (`value_i / max` for max-like, `min / value_i` for min-like), `'range'` (linearly normalized to `[0, 1]`, default), `'range0'` (shifted to start at `0`), `'range1'` (shifted to end at `1`), `'pos'` (shifts negative-valued indices to start at `0`), `'prob'` (columns sum to `1`), `'rank'` (`1` for poorest up to `E`), and `'rank10'` (ranks mapped to `[0, 1]` with `1` highest).
- **Stage 3 — Feature Reduction (`pplk_featureReduce`)**: Eliminates uninformative or redundant CVI columns from `PRM` using unsupervised methods including `'FSFS'` (Feature Selection using Feature Similarity, Mitra et al. 2002), `'LS'` (Laplacian Score, He et al. 2005), and `'SPEC'` (Spectral Feature Selection, Zhao and Liu 2007), outputting reduced matrix `dataR` and column index vector `featInd`.
- **Stage 4 — Weight Aggregation (`pplk_weightPRM`)**: Dispatches across eleven weight functions:
  - `wMean`: row mean of `PRM` per partition.
  - `wMin` and `wMax`: ratio of per-partition min or max index value to the sum across partitions.
  - `wDiff` and `wDiff2`: mirrored min-max spread ratio preferring partitions with stable scores across indices.
  - `wVegaPonsCLK` and `wVegaPonsCLK2`: Clustering with Lack of Knowledge (no prior preference over CVIs).
  - `wVegaPonsCBK` and `wVegaPonsCBK2`: Clustering with Background Knowledge (measures proximity of a partition's `[0, 1]` index vector to the per-index maximum across all partitions).
  - `wRankAggreg` and `wRankAggreg2`: rank aggregation parameterized by `weightMode`.
  - Functions suffixed with `2` (`wVegaPonsCLK2`, `wVegaPonsCBK2`, `wRankAggreg2`) omit final normalization by `sum(weights)`.

### 7.2 Ensemble Generation and Subsampling (`pplk_genEns`, `get_sub_size`)

`pplk_genEns` iterates over the `M x 4` `methods` table `{methodName, repetitions, k, mode}`, executing `pplk_runClusterer` (or column-deleting `pplk_runClustererDel`) and concatenating resulting column vectors into `labelsEns`. When `params.subsampling` is enabled, `get_sub_size(data_dim_size, subsmpl_size)` determines the sample or feature subset size:
- `'rand'` selects `randi(data_dim_size, 1)`.
- A numeric scalar `< 1` computes `round(subsmpl_size * data_dim_size)`.
- A numeric 2-element interval `[a, b]` with `a < 1` samples a random fraction within `[a, b]` scaled by `data_dim_size`.

### 7.3 Self-Tuning Spectral Clustering (`SPECLS`, `SPECLS2`)

`Pepelka/methods/SPECLS/SPECLS.m` implements Zelnik-Manor and Perona (2004) self-tuning spectral clustering with hard-coded upper search cap `MAX_CLUSTERS_AUTO = 50`:

```text
function [labels, numClust, info] = SPECLS(data, K, Knn, mode, KMruns, KMiters):
  N = size(data, 1)
  if K is empty: K = 2 : min(50, ceil(sqrt(N)))
  Knn = min(default(Knn, 7), N - 1)
  mode = default(mode, 'RLS' if vector(K) else 'LS')
  if vector(K) and mode == 'LS': warn('pplk:SPECLS'); mode = 'RLS'
  KMruns = default(KMruns, 20); KMiters = default(KMiters, 10)
  data = data - column_mean(data)
  data = data / max(abs(data(:)))
  D = squared_euclidean_dist(data, data)
  A_LS = locally_scaled_affinity(D, Knn); diag(A_LS) = 0
  if upper(mode) == 'LS':
    labels = locally_scaled_graph_cut(A_LS, K, KMruns, KMiters)
  elif upper(mode) == 'RLS':
    [clustCell, bestIdx, timeRotate] = eigenvector_rotation(A_LS, K, 1)
    labels = assign_cell_clusters_to_vector(clustCell{bestIdx}, N)
    info.timeRotate = timeRotate
  else: error('Wrong mode!')
  numClust = max(labels)
```

`Pepelka/methods/SPECLS/SPECLS2.m` (`SPECLS2(eigv, K, mode)`) accepts precomputed eigenvectors `eigv`, bypassing normalization and affinity construction; it executes only `'LS'` mode (returning `[labels, numClust, distBest, distHist]`) and raises an error for `'RLS'`.

### 7.4 Reversible Normalization, Distance Transforms, and External Validation

- **Reversible Normalization (`pplk_normalize`, `som_norm_variable`)**: Supports `'init'`, `'do'`, and `'undo'` across ten transformation families: variance (`norm_variance_init`) and `[0, 1]` range (`norm_scale01_init`) sharing `norm_scale_do` and `norm_scale_undo`; log (`norm_log_init`, `norm_log_do`, `norm_log_undo`); logistic (`norm_logistic_init`, `norm_logistic_do`, `norm_logistic_undo`); discrete histogram equalization (`norm_histeqD_init`, `norm_histeqD_do`, `norm_histeqD_undo`); continuous piecewise-linear histogram equalization (`norm_histeqC_init`, `norm_histeqC_do`, `norm_histeqC_undo`), which maps values inside `[p(i), p(i+1)]` linearly and linearly extrapolates finite values outside `[p(1), p(end)]` before scaling by `lims - 1` on inversion; custom eval (`norm_eval_init`, `norm_eval_do`, `norm_eval_undo`); vector norm (`norm_norm_init`, `norm_norm_do`, `norm_norm_undo`); z-score (`norm_zscore_init`, `norm_zscore_do`, `norm_zscore_undo`, storing mean in `p(1, :)` and standard deviation in `p(2, :)`); ratio-preserving proportional `[0, 1]` scaling (`norm_propor_init`, `norm_propor_do`, `norm_propor_undo`) scaling all columns by the largest feature range; and max-distance scaling (`norm_maxdist_init`, `norm_maxdist_do`, `norm_maxdist_undo`).
- **Distances and Combinatorics**: `sqdistance2` computes pairwise squared Euclidean distances via Gram expansion (`S + S' - 2 * (A * A')`, mean-centered for single-matrix input). `pplk_dist2sim` converts distance `D` to similarity `S` via `'lin'`, `'lin2'`, `'ncut'` (`exp(-(D ./ sigma) .^ order)`), `'gauss'` (default `sigma` equal to half the distance range), `'gauss2'`, or `'gauss3'`, preserving exact zeros when `isGraph == 1`. `pplk_nchoosek2` exploits binomial symmetry (`k = n - k` when `k > n / 2`) with `tolerance = 1e15`.
- **External Validation (`pplk_validExt`)**: Builds contingency tables (`Contingency`) and confusion matrices (`getcm`), computes `'RI'`, `'ARI'`, Normalized Mutual Information (`nmi`: `I(x, y) / sqrt(H(x) * H(y))` using natural logarithm `log`), Adjusted Mutual Information (`ami`: `AMI_max` accepting contingency table or positive-integer labels plus optional `MI`, `Ha`, `Hb`), and density-profile similarity (`ADCO(data, c1, c2, q)`). Supplementary external metrics live in `Pepelka/validation/BCUBED/bCubedCluster.m`, `Pepelka/validation/BCUBED/bCubedClusterRecall.m`, `Pepelka/validation/BCUBED/bCubedElement.m`, `Pepelka/validation/voi2.m`, and `Pepelka/validation/voi3.m`.
- **Concurrency Model**: `experiment/consensusFunction_parfor.m` parallelizes consensus evaluations across MATLAB workers initialized by `pool_init`, whereas `experiment/consensusFunction.m` runs serially. No cross-worker mutable shared state is required; worker cleanup occurs in `Pepelka/core/pool_close.m`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters and Environment Variables

| Configuration Mechanism | File | Default or Behavior |
| :--- | :--- | :--- |
| `NUMBER_OF_PROCESSORS` env var | `Pepelka/core/pool_init.m` | When `num_threads` is omitted or empty, sets worker count to `str2double(getenv('NUMBER_OF_PROCESSORS')) - 2` |
| `%%%FIELD-PATH%%%` marker | `Pepelka/core/pplk_homeDir.m` | Empty string `pplkPath = ''` initially; populated by `Pepelka/setup.m` to locate Pepelka subfolders |
| Clusterer parameter struct | `Pepelka/core/pplk_setParamsDefault.m` | Supplies default hyperparameters for all Pepelka clusterers and ensemble subsampling |
| Experiment configuration | `experiment/step1_config.m`, `experiment/preparePRArConfig.m`, `experiment/renameAlgorithms.m` | Defines datasets (`GENE`, `REAL`), CVI sets, unification, reduction, weighting combinations, protocols, and table labels |
| `libmbgl` Make variables | `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile` | `BOOST_DIR`, `YASMIC_DIR`, `LIBDIR`, `LIBNAME` (default `mbgl-linux-64-large`), `DEFINES` (default `-DMATLAB_BGL_LARGE_ARRAYS`) |

### Error Taxonomy and Edge Cases

| Condition | Location | Observed Behavior and Required Handling |
| :--- | :--- | :--- |
| Vector or empty `K` with `mode = 'LS'` | `Pepelka/methods/SPECLS/SPECLS.m`, `Pepelka/methods/SPECLS/SPECLS2.m` | Emits warning `'pplk:SPECLS'` and switches `mode` to `'RLS'` |
| `mode = 'RLS'` in `SPECLS2` | `Pepelka/methods/SPECLS/SPECLS2.m` | Throws `error('RLS not supported yet by SPECLS2.')` |
| Unsupported `mode` in spectral clustering | `Pepelka/methods/SPECLS/SPECLS.m`, `Pepelka/methods/SPECLS/SPECLS2.m` | Throws `error('Wrong mode!')` |
| Unrecognized string `subsmpl_size` | `Pepelka/core/pplk_genEns.m` (`get_sub_size`) | Throws `error('Wrong subsample size value!')` |
| Column count mismatch in `sqdistance2(A, B)` | `Pepelka/core/sqdistance2.m` | Fails `assert(size(A, 2) == size(B, 2))` |
| Out-of-range binomial `k > n` | `Pepelka/core/pplk_nchoosek2.m` | Sets corresponding output entries to `NaN` |
| Missing or ambiguous dataset lookup | `Pepelka/core/pplk_loadData.m` (`data_name2path`, `data_path2name`) | Returns `[]` whenever case-insensitive match count `sum(mask) ~= 1` |
| Zero minimum values in `wMin` | `Pepelka/core/pplk_weightPRM.m` (`wMin`) | Normalizing `PRM` onto `[0, X]` (`'range'` or `'range0'`) drives partition minimums to zero; guard against zero-sum division or avoid pairing `wMin` with zero-floored unification |
| Small sample count `N` in `SPECLS` | `Pepelka/methods/SPECLS/SPECLS.m` | Clamps `Knn = min(Knn, N - 1)` and caps auto cluster count at `min(50, ceil(sqrt(N)))` |
| Sparse graph zeros in `pplk_dist2sim` | `Pepelka/core/pplk_dist2sim.m` | Setting `isGraph = 1` preserves zero entries rather than transforming them into nonzero similarities |
| Non-finite entries in histogram normalization | `Pepelka/core/pplk_normalize.m` (`norm_histeqC_do`, `norm_histeqC_undo`) | Masks boundary checks with `isfinite(x)` so `NaN` and `Inf` are not overwritten by extrapolation |
| 32-bit vs 64-bit MATLAB array indices | `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl_types.h` | Compile-time flag `MATLAB_BGL_LARGE_ARRAYS` selects `size_t` vs `int` for `mbglIndex` |

### Packaging and Deployment

The project is distributed as a source archive (unzipped into a local MATLAB working folder) with no Docker image, PyPI wheel, or MATLAB toolbox package. Reimplementations targeting Linux or macOS must note two Windows-specific assumptions: `NUMBER_OF_PROCESSORS` in `pool_init` (absent on POSIX unless set manually) and CRLF line endings (`\r\n`) parsed in `data_getNameTable`, plus recompiling C and C++ MEX binaries (`Pepelka/methods/NC/a_times_b_cmplx.cpp`, `Pepelka/methods/SPECLS/dist2aff.cpp`, `Pepelka/validation/indexDNmod/MEX/gabriel.c`, and `libmbgl`) for the host ABI.

## 9. Build, Run, Test, and Reimplementation Guide

### Setup, Build, Run, and Test Commands

```bash
# 1. Install Python dependencies for violin plots and Bayesian comparison
pip install -r requirements.txt

# 2. Build and run native matlab_BGL C++ tests (set BOOST_DIR to local Boost headers)
make -f Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile BOOST_DIR=/usr/include all
make -f Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile clean

# 3. Optional SpectraLib LaTeX documentation build
make -f Pepelka/misc/SpectraLib/doc/makefile doc.ps
```

```matlab
% 4. Bootstrap MATLAB workspace, run PRAr demo, and reproduce full paper experiment
run('setup.m');                      % Configures paths and Pepelka/core/pplk_homeDir.m
run('example/demo_PRAr.m');          % Runs PRAr weighted ensemble demo
pplk_demo();                         % Runs Pepelka core clustering demo
run('experiment/runExperiment.m');   % Executes step1_config through step7_createTables
```

On Windows, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl.sln` builds `libmbgl` and `libmbgl_test` in Debug and Release for Win32 and x64 configurations.

### Ordered Clean-Room Reimplementation Steps

1. **Core Math and Utilities**: Implement `sqdistance2`, `pplk_dist2sim`, `nchoose2`, `pplk_nchoosek2`, `pplk_normalize` (all ten `_init`, `_do`, `_undo` families), `pplk_dimEstimation`, and tab-delimited dataset registry loading (`pplk_loadData`, `data_getNameTable`, `data_name2path`, `data_path2name`).
2. **Clusterers and Native Acceleration**: Implement `pplk_setParamsDefault`, `pplk_runClusterer`, `pplk_runClustererDel`, self-tuning spectral clustering (`SPECLS`, `SPECLS2`), and sparse CSC and CSR linear algebra plus Gabriel graph kernels (native C and C++ or equivalent vectorized backend).
3. **Ensemble Generation and Validation**: Implement `pplk_genEns` with `get_sub_size`, `pplk_diversityEns`, internal CVI engine `pplk_validInt` (`ind2cluster`, `valid_internal_deviation`, `valid_sumsqures`, `valid_sumpearson`, `similarity_pearsonC`), and external CVI engine `pplk_validExt` (`Contingency`, `getcm`, `nmi`, `ami`, `ADCO`, plus B-Cubed and VoI).
4. **PRAr Weighting Engine**: Implement `pplk_unifyPRM`, `pplk_featureReduce` (`'FSFS'`, `'LS'`, `'SPEC'`), `pplk_weightPRM` (all eleven weighters), and orchestrator `pplk_partitionRelevance`.
5. **Weighted Consensus and Plotting**: Implement `pplk_consEns` supporting weighted consensus methods, parallel execution (`pool_init`, `Pepelka/core/pool_close.m`), and plotting helpers (`pplk_scatterPlot`, `pplk_profilePlot`, `pplk_validPlot`, `pplk_validPlotMulti`).
6. **Experiment Harness and Python Reporting**: Recreate `experiment/step1_config.m` through `experiment/step7_createTables.m`, AMI score export for `GENE` and `REAL` benchmarks across `average`, `best`, and `crossValid` protocols, `experiment/data.py`, `experiment/plotViolins.py`, `experiment/BayesianAnalysis.py`, and LaTeX table serialization (`example/latexTable.m`).

### Grounded Source Provenance

- **Root, Example, and Experiment Files**: `.gitignore`, `LICENSE`, `README.md`, `requirements.txt`, `setup.m`, `example/demo_PRAr.m`, `example/latexTable.m`, `example/R_tab.tex`, `example/U_tab.tex`, `example/V_tab.tex`, `experiment/BayesianAnalysis.py`, `experiment/consensusFunction.m`, `experiment/consensusFunction_parfor.m`, `experiment/data.py`, `experiment/plotViolins.py`, `experiment/preparePRArConfig.m`, `experiment/renameAlgorithms.m`, `experiment/runExperiment.m`, `experiment/step1_config.m`, `experiment/step2_gatherWithProtocols.m`, `experiment/step3_exportScores.m`, `experiment/step4_runPyPlotViolins.m`, `experiment/step5_runPyBayesAnalysis.m`, `experiment/step6_PRAr_heatmaps.m`, `experiment/step7_createTables.m`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-average.txt`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-best.txt`, `experiment/4-presentation/baycomp-import/scores-GENE-AMI-crossValid.txt`, `experiment/4-presentation/baycomp-import/scores-REAL-AMI-average.txt`, `experiment/4-presentation/baycomp-import/scores-REAL-AMI-best.txt`, `experiment/4-presentation/baycomp-import/scores-REAL-AMI-crossValid.txt`.
- **Pepelka Core, Methods, Validation, and Third-Party Files**: `Pepelka/setup.m`, `Pepelka/credits/license_VChooseK.txt`, `Pepelka/datasets/datasets_names.txt`, `Pepelka/core/nchoose2.m`, `Pepelka/core/pool_close.m`, `Pepelka/core/pool_init.m`, `Pepelka/core/pplk_consEns.m`, `Pepelka/core/pplk_demo.m`, `Pepelka/core/pplk_dimEstimation.m`, `Pepelka/core/pplk_dist2sim.m`, `Pepelka/core/pplk_diversityEns.m`, `Pepelka/core/pplk_featureReduce.m`, `Pepelka/core/pplk_genEns.m`, `Pepelka/core/pplk_homeDir.m`, `Pepelka/core/pplk_loadData.m`, `Pepelka/core/pplk_nchoosek2.m`, `Pepelka/core/pplk_normalize.m`, `Pepelka/core/pplk_partitionRelevance.m`, `Pepelka/core/pplk_profilePlot.m`, `Pepelka/core/pplk_runClusterer.m`, `Pepelka/core/pplk_runClustererDel.m`, `Pepelka/core/pplk_scatterPlot.m`, `Pepelka/core/pplk_setParamsDefault.m`, `Pepelka/core/pplk_unifyPRM.m`, `Pepelka/core/pplk_validExt.m`, `Pepelka/core/pplk_validInt.m`, `Pepelka/core/pplk_validPlot.m`, `Pepelka/core/pplk_validPlotMulti.m`, `Pepelka/core/pplk_weightPRM.m`, `Pepelka/core/sqdistance2.m`, `Pepelka/methods/NC/a_times_b_cmplx.cpp`, `Pepelka/methods/NC/affinityic.cpp`, `Pepelka/methods/NC/cimgnbmap.cpp`, `Pepelka/methods/NC/mex_w_times_x_symmetric.cpp`, `Pepelka/methods/NC/sparsifyc.cpp`, `Pepelka/methods/NC/spmtimesd.cpp`, `Pepelka/methods/SPECLS/SPECLS.m`, `Pepelka/methods/SPECLS/SPECLS2.m`, `Pepelka/methods/SPECLS/SPECLS3.m`, `Pepelka/methods/SPECLS/SPECLS_eigv.m`, `Pepelka/methods/SPECLS/SPECLSorig.m`, `Pepelka/methods/SPECLS/dist2aff.cpp`, `Pepelka/misc/SpectraLib/demo/spectral_demo.m`, `Pepelka/misc/SpectraLib/doc/makefile`, `Pepelka/misc/matlab_BGL/libmbgl/components.cc`, `Pepelka/misc/matlab_BGL/libmbgl/crm_graph.hpp`, `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl.h`, `Pepelka/misc/matlab_BGL/libmbgl/include/matlab_bgl_types.h`, `Pepelka/misc/matlab_BGL/libmbgl/layouts.cc`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl.sln`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_test/Makefile`, `Pepelka/misc/matlab_BGL/libmbgl/libmbgl_util.hpp`, `Pepelka/misc/matlab_BGL/libmbgl/max_flow.cc`, `Pepelka/validation/BCUBED/bCubedCluster.m`, `Pepelka/validation/BCUBED/bCubedClusterRecall.m`, `Pepelka/validation/BCUBED/bCubedElement.m`, `Pepelka/validation/indexDNmod/MEX/gabriel.c`, `Pepelka/validation/voi2.m`, `Pepelka/validation/voi3.m`.
- **Verified Symbols**: `bfs_visitor_funcs_t`, `dfs_visitor_funcs_t`, `dijkstra_visitor_funcs_t`, `astar_visitor_funcs_t`, `bellman_ford_visitor_funcs_t`, `gursoy_atun_layout_topology_t`, `mbglIndex`, `mbglDegreeType`, `nchoose2`, `pool_init`, `pplk_consEns`, `pplk_demo`, `pplk_dimEstimation`, `pplk_dist2sim`, `pplk_diversityEns`, `pplk_featureReduce`, `pplk_genEns`, `get_sub_size`, `pplk_homeDir`, `pplk_loadData`, `data_name2path`, `data_path2name`, `data_getNameTable`, `pplk_nchoosek2`, `pplk_normalize`, `som_norm_variable`, `norm_variance_init`, `norm_scale01_init`, `norm_scale_do`, `norm_scale_undo`, `norm_log_init`, `norm_log_do`, `norm_log_undo`, `norm_logistic_init`, `norm_logistic_do`, `norm_logistic_undo`, `norm_histeqD_init`, `norm_histeqD_do`, `norm_histeqD_undo`, `norm_histeqC_init`, `norm_histeqC_do`, `norm_histeqC_undo`, `norm_eval_init`, `norm_eval_do`, `norm_eval_undo`, `norm_norm_init`, `norm_norm_do`, `norm_norm_undo`, `norm_zscore_init`, `norm_zscore_do`, `norm_zscore_undo`, `norm_propor_init`, `norm_propor_do`, `norm_propor_undo`, `norm_maxdist_init`, `norm_maxdist_do`, `norm_maxdist_undo`, `pplk_partitionRelevance`, `pplk_profilePlot`, `pplk_runClusterer`, `pplk_runClustererDel`, `pplk_scatterPlot`, `pplk_setParamsDefault`, `pplk_unifyPRM`, `pplk_validExt`, `getcm`, `ADCO`, `nmi`, `ami`, `Contingency`, `pplk_validInt`, `ind2cluster`, `valid_internal_deviation`, `valid_sumsqures`, `valid_sumpearson`, `similarity_pearsonC`, `pplk_validPlot`, `pplk_validPlotMulti`, `pplk_weightPRM`, `wMean`, `wMin`, `wMax`, `wDiff`, `wDiff2`, `wVegaPonsCLK`, `wVegaPonsCLK2`, `wVegaPonsCBK`, `wVegaPonsCBK2`, `wRankAggreg`, `wRankAggreg2`, `sqdistance2`, `SPECLS`, `SPECLS2`, `CSC_VecMult_CaABC_double`, `CSR_VecMult_CaABC_double`, `CSC_VecMult_CAB_double`, `CSC_CmplxVecMult_CAB_double`, `CSR_VecMult_CAB_double`, `CSR_CmplxVecMult_CAB_double`, `CSRsymm_VecMult_CAB_double`, `CSRsymm_CmplxVecMult_CAB_double`, `CSC_VecTriangSlvLD_CAB_double`, `CSC_VecTriangSlvUD_CAB_double`, `CSR_VecTriangSlvLD_CAB_double`, `CSR_VecTriangSlvUD_CAB_double`, `CSC_MatMult_CAB_double`.