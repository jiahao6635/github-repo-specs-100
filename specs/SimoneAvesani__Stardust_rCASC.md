# SimoneAvesani/Stardust_rCASC — Reimplementation Specification

- **Rank**: 60
- **Repository**: `SimoneAvesani/Stardust_rCASC`
- **URL**: https://github.com/SimoneAvesani/Stardust_rCASC
- **Commit / Snapshot**: `e7b9481e6c3728f309539da323b668ad65f88262` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`SimoneAvesani/Stardust_rCASC` implements **Stardust**, a spatial transcriptomics clustering framework built in R atop `Seurat` (`3.2.2`) and integrated with the `rCASC` reproducibility ecosystem. Spatial transcriptomics assays (such as 10X Genomics Visium) measure transcriptome-wide gene expression across thousands of spatially barcoded tissue spots. Standard expression-only clustering ignores tissue morphology, while purely spatial partitioning ignores molecular state. Stardust fuses transcriptional distance and two-dimensional spatial proximity via a user-controlled scalar weight (`spaceWeight` in `[0, 1]`) to produce spot-level cluster identities.

### Core Capabilities
- **Standalone Spatial Clustering (`stardust` R package)**: Exposes `StardustOnSeurat` (`R/StardustOnSeurat.R`) to cluster spots from a gene-by-spot count matrix and spot coordinates, returning a `Seurat` S4 object compatible with `Seurat::SpatialDimPlot`.
- **Stability Benchmarking (`rCASC` integration)**: Orchestrates parallel subsampled clustering permutations (`StardustPermutation`) and cluster stability scoring (`permAnalysisSeurat`) via Docker containers, enabling coefficient-of-variation (CV) evaluation and baseline comparisons against BayesSpace (`bayeSpacePermutation`), Giotto, and SpaGCN.
- **Automated Parameter Tuning (`Stardust_tuning`)**: Packages a Docker-in-Docker R `3.6.0` runtime (`Stardust_tuning/Dockerfile`) with `GenSA` (`1.1.7`), `argparser` (`0.6`), and `rCASC` to optimize Stardust parameters via `Stardust_tuning/home/mainTuning.R`.
- **Reference Tissue Benchmarks**: Provides spot coordinate tables for five 10X Visium tissues under the `Datasets` directory.

### Explicit Scope Boundaries and Non-Goals
- No HTTP server, REST API, persistent database, or graphical frontend is implemented.
- Upstream sequencing alignment, read demultiplexing, and Space Ranger preprocessing are out of scope.
- Although the snapshot vendors complete upstream R `3.6.0` and `p7zip` `16.02` source trees inside `Stardust_tuning` for offline image builds, a clean-room reimplementation does not re-implement R or `p7zip`; it consumes them as standard build dependencies.

## 2. Tech Stack, Runtime, and Dependencies

The target execution platform is a UNIX-like operating system (Linux or macOS) running R `3.6.0` with Docker Engine available for containerized clustering, `rCASC` permutation waves, and parameter tuning. Repository code metrics (`42.69 MB` total across `5,758` files, dominated by C, R, and Fortran) reflect the vendored R `3.6.0` and `p7zip` `16.02` trees; the Stardust application layer itself is pure R plus Bash and Docker automation, distributed under the MIT license (`LICENSE`).

| Dependency | Pinned Version | Category | Installation Source | Role in System |
| :--- | :--- | :--- | :--- | :--- |
| R Runtime | `3.6.0` | Language Runtime | Vendored source (`Stardust_tuning/R-3.6.0/README`) | Executes `stardust`, `rCASC`, and tuning scripts |
| `Seurat` | `3.2.2` | R Package | `remotes::install_version` | Normalization, PCA, SNN graph, Louvain clustering, spatial plotting |
| `devtools`, `remotes` | CRAN latest compatible | R Packages | CRAN | Version-pinned `Seurat` and GitHub package installation |
| `rCASC` (`InfOmics` fork) | GitHub HEAD | R Package | https://github.com/InfOmics/rCASC | Containerized permutation execution and stability scoring |
| `ggplot2` | CRAN compatible | R Package | CRAN | Stability score distribution visualization |
| `GenSA` | `1.1.7` | R Package | Source tarball via `R CMD INSTALL --build` | Generalized Simulated Annealing hyperparameter optimizer |
| `argparser` | `0.6` | R Package | Source tarball via `R CMD INSTALL --build` | CLI flag parsing in `Stardust_tuning/home/mainTuning.R` |
| Ubuntu Base | `18.04` | Container OS | Official Ubuntu base image | Base OS layer in `Stardust_tuning/Dockerfile` |
| Docker Engine & CLI | Ubuntu `stable` | Container Runtime | `docker-ce`, `docker-ce-cli`, `containerd.io` | Runs standalone, `rCASC`, and nested tuning containers |
| `p7zip` (`7za`) | `16.02` | Native Utility | Vendored source (`Stardust_tuning/p7zip_16.02/makefile`) | Unpacks split offline archive `Stardust_tuning/install_files.7z.001` |
| Native Build Toolchains | Ubuntu `18.04` APT | System Libraries | `build-essential`, `gfortran`, `fort77`, `gcc-multilib`, `gobjc++`, `xorg-dev`, `libblas-dev`, `liblzma-dev`, `libbz2-dev`, `libpcre3-dev`, `libreadline-dev`, `libcurl4-openssl-dev`, `libcurl4-gnutls-dev`, `libxml2-dev`, `libssl-dev`, `wget` | Compiles R `3.6.0`, `p7zip`, and R native extensions inside `Stardust_tuning/Dockerfile` |

## 3. Architecture, Directory Layout, and Module Structure

The repository is organized into four functional subsystems: (1) a minimal CRAN-structured R package at the repository root, (2) five benchmark spatial coordinate datasets, (3) a containerized parameter-tuning harness, and (4) two vendored third-party source trees embedded strictly as Docker build inputs.

| Path (`referenced_paths`) | Subsystem | Responsibility |
| :--- | :--- | :--- |
| `DESCRIPTION`, `NAMESPACE`, `LICENSE`, `stardust.Rproj` | R Package Metadata | Standard R package manifest, symbol export table, MIT license, and RStudio project configuration |
| `R/StardustOnSeurat.R` | Core Algorithm | Implements `StardustOnSeurat`, fusing transcriptional and spatial distances for Seurat clustering |
| `man/StardustOnSeurat.Rd` | Package Documentation | R manual entry documenting arguments, defaults, and return structure of `StardustOnSeurat` |
| `README.md` | User Documentation | End-to-end setup for standalone R, standalone Docker, `rCASC` stability analysis, and baseline tools |
| `Datasets/HumanBreastCancerBAS1/spot_coordinates.txt` | Benchmark Data | 10X Visium spatial coordinates for Human Breast Cancer section BAS1 |
| `Datasets/HumanBreastCancerBAS2/spot_coordinates.txt` | Benchmark Data | 10X Visium spatial coordinates for Human Breast Cancer section BAS2 |
| `Datasets/HumanHeart/spot_coordinates.txt` | Benchmark Data | 10X Visium spatial coordinates for Human Heart tissue |
| `Datasets/LymphNode/spot_coordinates.txt` | Benchmark Data | 10X Visium spatial coordinates for Human Lymph Node tissue |
| `Datasets/MouseKidney/spot_coordinates.txt` | Benchmark Data | 10X Visium spatial coordinates for Mouse Kidney tissue (canonical tutorial dataset) |
| `Stardust_tuning/Dockerfile` | Tuning Infrastructure | Builds Ubuntu `18.04` image with Docker CLI, compiled R `3.6.0`, `p7zip` `16.02`, `rCASC`, `GenSA`, and `argparser` |
| `Stardust_tuning/install_files.7z.001` | Offline Package Cache | First volume of multi-part 7-Zip archive of prepackaged R sources extracted by `7za` at image build time |
| `Stardust_tuning/listForDockerfile.sh` | Build Script | Installs R dependencies unpacked from `Stardust_tuning/install_files.7z.001` during Docker image build |
| `Stardust_tuning/rCASC.R` | Build Bootstrap | R script invoked via `Rscript` during Docker build to install and initialize `rCASC` |
| `Stardust_tuning/run_container.sh` | Host Launcher | Shell entry script launching the built tuning container with required volume and Docker socket access |
| `Stardust_tuning/home/mainTuning.R` | Tuning Controller | In-container R entry script parsing CLI flags (`argparser`) and optimizing Stardust parameters (`GenSA`) |
| `Stardust_tuning/R-3.6.0/README`, `Stardust_tuning/R-3.6.0/src/gnuwin32/Makefile`, `Stardust_tuning/R-3.6.0/src/library/base/R/RNG.R`, `Stardust_tuning/R-3.6.0/src/library/base/R/LAPACK.R`, `Stardust_tuning/R-3.6.0/src/library/stats/R/spectrum.R` | Vendored Upstream R | Complete R `3.6.0` distribution (C, Fortran, base and stats R libraries, Windows installer utilities such as `Stardust_tuning/R-3.6.0/src/gnuwin32/fixed/rwver.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/installer/JRins.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/installer/WiXins.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/windlgs/R/windlgs.R`) compiled from source by `Stardust_tuning/Dockerfile` |
| `Stardust_tuning/p7zip_16.02/README`, `Stardust_tuning/p7zip_16.02/makefile`, `Stardust_tuning/p7zip_16.02/CPP/7zip/Bundles/Alone/makefile`, `Stardust_tuning/p7zip_16.02/CPP/7zip/CMAKE/CMakeLists.txt` | Vendored Upstream Archiver | Complete `p7zip` `16.02` C and C++ source tree compiled by `Stardust_tuning/Dockerfile` to provide `7za` |

Architectural separation keeps the core mathematical algorithm (`R/StardustOnSeurat.R`) completely independent of Docker and `rCASC`. Container orchestration exists strictly in the outer benchmarking (`rCASC`) and hyperparameter-search (`Stardust_tuning`) layers.

## 4. Entry Points and Execution Flow

The system supports four distinct operational entry points that compose into an end-to-end clustering, evaluation, and tuning lifecycle.

1. **Standalone R Library Entry Point (`R/StardustOnSeurat.R`)**:
   - The caller loads `Seurat` and `stardust` in an R session, reads a tab-delimited gene expression matrix (`read.table(..., row.names = 1, header = TRUE)`) and a spatial coordinate file (such as `Datasets/MouseKidney/spot_coordinates.txt`), and invokes `StardustOnSeurat(countMatrix, spotPositions, spaceWeight)`.
   - The caller reads the resulting spot cluster factor from the `active.ident` S4 slot of the returned `Seurat` object.
   - For histological overlay, the caller loads a full 10X Visium dataset directory via `Load10X_Spatial`, assigns the cluster factor to its `active.ident` slot, and renders tissue overlays with `Seurat::SpatialDimPlot`.
2. **Prebuilt Standalone Container Entry Point**:
   - Users run the prebuilt `stardust` Docker image (https://hub.docker.com/r/giovannics/stardust) interactively to bypass local `Seurat` `3.2.2` compilation, execute the identical R workflow, export spot identities via `write.table` and spatial plots via `png` or `jpeg`, and extract artifacts to the host using `docker cp`.
3. **Permutation Stability Entry Point (`rCASC` Workflow)**:
   - After installing the `InfOmics` fork of `rCASC` and `ggplot2`, the host R session creates a scratch directory and invokes `StardustPermutation`, which launches parallel `spatial2020seuratpermutation` Docker containers to cluster `nPerm` subsampled copies of the input dataset.
   - The caller inspects the generated `Results` directory hierarchy to extract the integer cluster count `nCluster`, passes it to `permAnalysisSeurat` (which launches the `seuratanalysis` Docker container), and computes the stability coefficient of variation (`sd(mat$V2) / mean(mat$V2)`).
4. **Automated Parameter Tuning Entry Point (`Stardust_tuning/run_container.sh`)**:
   - The host executes `Stardust_tuning/run_container.sh`, starting the container compiled from `Stardust_tuning/Dockerfile` with Docker group access (`newgrp docker`).
   - Inside the container, `Stardust_tuning/home/mainTuning.R` parses CLI parameters via `argparser` and runs `GenSA` simulated annealing, whose objective function invokes `rCASC` permutation and stability scoring containers for each candidate hyperparameter vector.

```text
[Count Matrix + Spot Coordinates]
       |
       +---> Mode 1 & 2: StardustOnSeurat() [R/StardustOnSeurat.R]
       |        -> Seurat Object (active.ident) -> Load10X_Spatial + SpatialDimPlot
       |
       +---> Mode 3: rCASC::StardustPermutation() -> Docker [spatial2020seuratpermutation]
       |        -> Discover nCluster -> rCASC::permAnalysisSeurat() -> Docker [seuratanalysis]
       |        -> Stability Score Table -> CV = sd(V2) / mean(V2) + ggplot2 Comparison
       |
       +---> Mode 4: Stardust_tuning/run_container.sh -> Stardust_tuning/home/mainTuning.R
                -> argparser CLI -> GenSA Optimization Loop -> Mode 3 Objective Evaluation
```

## 5. Core Data Models, Schemas, and State

All data exchange uses flat delimited text tables, in-memory R matrices and S4 `Seurat` objects, and filesystem-backed intermediate artifacts managed under a caller-supplied scratch directory.

### Tabular Input and Output Schemas

| Logical Entity | Representation | Dimensions & Key Columns | Constraints & Invariants |
| :--- | :--- | :--- | :--- |
| Expression Count Matrix (`countMatrix`) | Tab-delimited text loaded as R `data.frame` or numeric `matrix` | $G \times S$ (genes as row names in column 1; spot barcodes as header columns) | Non-negative UMI counts; unique gene IDs; unique spot barcodes |
| Spot Coordinates (`spotPositions`) | Delimited text (`Datasets/MouseKidney/spot_coordinates.txt` and siblings) loaded as `data.frame` | $S \times C$ (spot barcodes as row names in column 1; numeric spatial coordinate columns) | Row barcodes must map to `colnames(countMatrix)`; finite numeric coordinates |
| Distance Matrices ($D_{\text{expr}}$, $D_{\text{space}}$, $D_{\text{comb}}$) | Symmetric dense numeric `matrix` or R `dist` object | $S \times S$ pairwise Euclidean distances | Zero diagonal, symmetric ($D_{ij} = D_{ji} \ge 0$); normalized to `[0, 1]` before fusion |
| `Seurat` Clustering Output | `Seurat` (`3.2.2`) S4 object | Assays (`RNA` or `SCT`), `pca` reduction, `nn` and `snn` graphs, `active.ident` factor | `length(active.ident) == S`; names match aligned spot barcodes; factor levels encode clusters |
| Stability Score Table | Whitespace-delimited text produced by `permAnalysisSeurat` | Two-column `data.frame` (`V1`: spot or cluster ID; `V2`: numeric stability score sum) | `V2 >= 0`; `mean(V2) > 0` required for finite coefficient of variation |

### Core Logical Model Contract

```r
# Canonical in-memory entity contracts (R type signatures)
CountMatrix    <- matrix(numeric(), nrow = G, ncol = S, dimnames = list(genes, barcodes))
SpotPositions  <- data.frame(row.names = barcodes, coord_x = numeric(S), coord_y = numeric(S))

TuningConfig <- list(
  spaceWeight   = 0.75,   # numeric scalar in [0, 1]
  res           = 0.8,    # positive Louvain resolution
  pcaDimensions = 10L,    # integer >= 2 and < min(G, S)
  nPerm         = 80L,    # total subsampled permutations
  permAtTime    = 8L,     # max concurrent permutation workers (1 <= permAtTime <= nPerm)
  percent       = 10,     # percentage of spots removed per permutation (0 < percent < 100)
  sp            = 0.8     # minimum spot-overlap fraction for cluster matching in (0, 1]
)
```

### Filesystem State and Invariants
- **Barcode Alignment Invariant**: Before computing pairwise distances, `colnames(countMatrix)` and `rownames(spotPositions)` must be reconciled to an identical ordered barcode vector. Spots present in only one input are excluded (or rejected if intersection is empty).
- **Convex Weight Invariant**: `spaceWeight` ($\alpha$) must satisfy $0 \le \alpha \le 1$. At $\alpha = 0$, output depends solely on transcriptional distance; at $\alpha = 1$, output depends solely on spatial coordinate distance.
- **`rCASC` Result Directory Layout**: `StardustPermutation` writes outputs beneath a `Results` directory created inside `dirname(file)`, nested under a subdirectory named after the filename stem of `file` (text preceding the first `.`), which in turn contains a single integer-named subdirectory equal to the discovered cluster count `nCluster`.
- **Scratch Ephemerality**: `scratch.folder` holds transient per-permutation matrices and cluster assignment tables mounted into worker containers; no state persists across independent runs once temporary files are cleaned up.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, gRPC, or WebSocket endpoints exist in this repository. External contracts consist of R package functions, `rCASC` Docker wrapper functions, Docker Hub container image specifications, and the tuning container CLI.

### Standalone R Library API (`R/StardustOnSeurat.R`, `man/StardustOnSeurat.Rd`)

| Symbol | Signature | Parameters | Return Value |
| :--- | :--- | :--- | :--- |
| `StardustOnSeurat` | `StardustOnSeurat(countMatrix, spotPositions, spaceWeight, res = 0.8, pcaDimensions = 10)` | `countMatrix` (gene $\times$ spot matrix), `spotPositions` (spot coordinate table), `spaceWeight` (`numeric` in `[0, 1]`), optional `res` (Louvain resolution), `pcaDimensions` (number of PCs) | `Seurat` (`3.2.2`) S4 object whose `active.ident` slot contains the named cluster identity factor |

Downstream visualization integrates directly with `Seurat` (`3.2.2`) functions `Load10X_Spatial(data.dir)` (loading a 10X Visium tissue directory) and `Seurat::SpatialDimPlot(object)` (plotting cluster identities overlaid on histological imagery).

### `rCASC` Permutation and Stability API (Documented in `README.md`)

| Function | Required & Optional Arguments | Default or Example Values | Behavior |
| :--- | :--- | :--- | :--- |
| `StardustPermutation` | `group`, `scratch.folder`, `file`, `tissuePosition`, `spaceWeight`, `res`, `nPerm`, `permAtTime`, `percent`, `pcaDimensions`, `separator` | `group = "docker"`, `spaceWeight = 0.75`, `res = 0.8`, `nPerm = 80`, `permAtTime = 8`, `percent = 10`, `pcaDimensions = 10`, `separator = "\t"` | Launches containerized Stardust runs across `nPerm` subsampled datasets in parallel batches of `permAtTime` |
| `permAnalysisSeurat` | `group`, `scratch.folder`, `file`, `nCluster`, `separator`, `sp` | `group = "docker"`, `nCluster = cluster`, `separator = "\t"`, `sp = 0.8` | Evaluates permutation agreement across `nPerm` partitions using minimum shared-spot fraction `sp`; emits stability score table |
| `bayeSpacePermutation` | `group`, `scratch.folder`, `file`, `filtered_feature_bc_matrix`, `n_clusters`, `spatial`, `nPerm`, `permAtTime` | `group = "docker"`, `nPerm = 80`, `permAtTime = 8` | Runs comparative BayesSpace permutation clustering under the same `rCASC` framework |

### Container Image Contracts

| Registry Namespace | Image Name | Reference URL | Execution Protocol & Purpose |
| :--- | :--- | :--- | :--- |
| `giovannics` | `stardust` | https://hub.docker.com/r/giovannics/stardust | Interactive standalone container preloaded with R, `Seurat` `3.2.2`, and `stardust` |
| `giovannics` | `spatial2020seuratpermutation` | https://hub.docker.com/r/giovannics/spatial2020seuratpermutation | Worker container invoked by `StardustPermutation` for parallel subsampled clustering |
| `repbioinfo` | `seuratanalysis` | https://hub.docker.com/r/repbioinfo/seuratanalysis | Worker container invoked by `permAnalysisSeurat` to compute stability scores |
| `giovannics` | `bayespacepermutation` | https://hub.docker.com/r/giovannics/bayespacepermutation | Comparative benchmark worker container for BayesSpace |
| `giovannics` | `giottopermutation` | https://hub.docker.com/r/giovannics/giottopermutation | Comparative benchmark worker container for Giotto |
| `giovannics` | `spagcnpermutation` | https://hub.docker.com/r/giovannics/spagcnpermutation | Comparative benchmark worker container for SpaGCN |
| Local build | Custom tuning image | Built from `Stardust_tuning/Dockerfile` | Containerized `GenSA` hyperparameter optimizer launched via `Stardust_tuning/run_container.sh` |

### Tuning CLI Interface (`Stardust_tuning/run_container.sh`, `Stardust_tuning/home/mainTuning.R`)
- `Stardust_tuning/run_container.sh` acts as the host wrapper launching the tuning container and mounting the dataset directory, scratch directory, and Docker daemon socket.
- `Stardust_tuning/home/mainTuning.R` uses `argparser` (`0.6`) to accept typed CLI options for input count matrix path, coordinate path, scratch folder, permutation counts, resolution, and annealing bounds. Standard exit codes apply: `0` on successful completion and non-zero (`1` or R error status) on invalid arguments, missing files, or failed child container invocations.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Stardust Spatial-Transcriptomic Clustering (`R/StardustOnSeurat.R`)

To reimplement `StardustOnSeurat` faithfully on `Seurat` `3.2.2`, execute the following deterministic pipeline:

1. **Input Validation & Barcode Alignment**: Validate that `spaceWeight` is a finite scalar in `[0, 1]`. Intersect spot barcodes between `colnames(countMatrix)` and `rownames(spotPositions)`, reordering both structures identically so spot index $i \in \{1, \dots, S\}$ references the exact same tissue spot across transcriptional and spatial matrices.
2. **Expression Preprocessing & Dimensionality Reduction**: Construct a `Seurat` object via `CreateSeuratObject(counts = countMatrix)`. Apply variance-stabilizing normalization (`SCTransform`, or standard `NormalizeData`, `FindVariableFeatures`, and `ScaleData` workflow) and compute Principal Component Analysis via `RunPCA` retaining the top $P = \text{pcaDimensions}$ principal components (default `10`), yielding an $S \times P$ transcriptional embedding matrix $E$.
3. **Pairwise Transcriptional Distance Normalization**: Compute the $S \times S$ pairwise Euclidean distance matrix $D_{\text{expr}}(i, j) = \|E_i - E_j\|_2$ across spots. Apply min-max normalization onto `[0, 1]` using the matrix extrema (guarding against zero range):
   $$\hat{D}_{\text{expr}} = \frac{D_{\text{expr}} - \min(D_{\text{expr}})}{\max(D_{\text{expr}}) - \min(D_{\text{expr}})}$$
4. **Pairwise Spatial Distance Normalization**: Extract the two-dimensional spatial coordinates $X \in \mathbb{R}^{S \times 2}$ from `spotPositions` (using pixel or array coordinates for tissue spots). Compute pairwise Euclidean distances $D_{\text{space}}(i, j) = \|X_i - X_j\|_2$ and min-max normalize onto `[0, 1]` to obtain $\hat{D}_{\text{space}}$, making spatial and transcriptional scales commensurate.
5. **Weighted Distance Fusion**: Form the convex combination parameterized by `spaceWeight` ($\alpha$):
   $$D_{\text{comb}} = (1 - \alpha) \cdot \hat{D}_{\text{expr}} + \alpha \cdot \hat{D}_{\text{space}}$$
6. **SNN Graph Construction & Louvain Clustering**: Convert $D_{\text{comb}}$ to an R `dist` object and construct nearest-neighbor (`nn`) and shared-nearest-neighbor (`snn`) graphs via `Seurat::FindNeighbors(as.dist(D_comb))`. Attach the resulting SNN graph to the `Seurat` object's `graphs` slot and execute Louvain community detection via `Seurat::FindClusters(object, graph.name = snn_name, resolution = res)`.
7. **Result Binding**: Ensure the cluster assignments populate `slot(seurat_obj, "active.ident")` as a named factor indexed by spot barcode and return `seurat_obj`.

```r
StardustOnSeurat <- function(countMatrix, spotPositions, spaceWeight,
                             res = 0.8, pcaDimensions = 10) {
  stopifnot(is.numeric(spaceWeight), length(spaceWeight) == 1,
            spaceWeight >= 0, spaceWeight <= 1)
  common <- intersect(colnames(countMatrix), rownames(spotPositions))
  stopifnot(length(common) > pcaDimensions)
  counts <- countMatrix[, common, drop = FALSE]
  coords <- as.matrix(spotPositions[common, , drop = FALSE])

  obj <- Seurat::CreateSeuratObject(counts = counts)
  obj <- Seurat::SCTransform(obj, verbose = FALSE)
  obj <- Seurat::RunPCA(obj, npcs = pcaDimensions, verbose = FALSE)
  emb <- Seurat::Embeddings(obj, reduction = "pca")[, seq_len(pcaDimensions)]

  norm01 <- function(m) {
    rng <- max(m) - min(m)
    if (rng == 0) matrix(0, nrow(m), ncol(m)) else (m - min(m)) / rng
  }
  d_comb <- (1 - spaceWeight) * norm01(as.matrix(dist(emb))) +
            spaceWeight * norm01(as.matrix(dist(coords)))
  graphs <- Seurat::FindNeighbors(as.dist(d_comb), verbose = FALSE)
  obj@graphs$stardust_snn <- graphs$snn
  Seurat::FindClusters(obj, graph.name = "stardust_snn",
                       resolution = res, verbose = FALSE)
}
```

### 7.2 Permutation Subsampling and Stability Scoring (`rCASC`)

1. **Reference Clustering**: `StardustPermutation` runs Stardust on 100% of spots to establish the reference partition $C^{(0)}$ with `nCluster` clusters and creates the corresponding numeric output folder.
2. **Batched Parallel Permutations**: The controller executes `nPerm` subsampled replicates (e.g., `80`) in parallel waves capped at `permAtTime` (e.g., `8`) concurrent `spatial2020seuratpermutation` containers. In each replicate $p$, `percent`% (e.g., `10%`) of spots are sampled without replacement and removed from both the count matrix and coordinate table; Stardust clusters the remaining $(100 - \text{percent})$% spots using fixed `(spaceWeight, res, pcaDimensions)`.
3. **Cluster Matching & Stability Aggregation**: `permAnalysisSeurat` spawns the `seuratanalysis` container, comparing each subsampled partition $C^{(p)}$ against reference clusters in $C^{(0)}$. Two clusters match when their shared spot overlap exceeds fraction `sp` (e.g., `0.8`). For every spot (and cluster), the fraction or count of permutations preserving cluster membership is accumulated into the stability score table (column `V2`).
4. **Dispersion Evaluation**: Downstream R analysis computes $\text{CV} = \text{sd}(V_2) / \text{mean}(V_2)$, where lower CV and higher median stability indicate more robust spatial-transcriptomic partitions.

### 7.3 Automated Parameter Tuning (`Stardust_tuning/home/mainTuning.R`)

- Parses runtime bounds and dataset arguments via `argparser`.
- Invokes `GenSA::GenSA` over continuous parameter space (primarily `spaceWeight` $\in [0, 1]$, optionally clustering resolution `res`).
- At each annealing evaluation, executes `StardustPermutation` followed by `permAnalysisSeurat` via the nested Docker CLI, reads the resulting stability score vector, and returns a scalar objective (minimizing instability dispersion or negated stability score) to guide the simulated annealing schedule until convergence or iteration budget exhaustion.

### 7.4 Concurrency, Memory, and Determinism Rules
- **Memory Complexity**: Dense $S \times S$ double-precision distance matrices require $8 S^2$ bytes each (e.g., ~128 MB per matrix for $S = 4{,}000$ Visium spots; three concurrent matrices peak near 400 MB per worker). Total container host RAM must accommodate `permAtTime` simultaneous workers.
- **Worker Isolation**: Each permutation container mounts an isolated workspace within `scratch.folder` so parallel Docker workers never contend on temporary files.
- **RNG Sensitivity**: R `3.6.0` changed the default random sampling algorithm from `"Rounding"` to `"Rejection"` (documented directly in `Stardust_tuning/R-3.6.0/src/library/base/R/RNG.R`). Reproducible subsampling and Louvain initialization require setting an explicit seed (`set.seed`) and pinning R RNG version semantics (`RNGversion("3.6.0")`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters and Build Arguments

| Parameter | Scope | Default or Observed Value | Effect |
| :--- | :--- | :--- | :--- |
| `DEBIAN_FRONTEND` | `Stardust_tuning/Dockerfile` `ARG` | `noninteractive` | Disables interactive APT dialogs during Ubuntu `18.04` image build |
| `group` | `rCASC` functions | `"docker"` | Executes container invocations via the `docker` group without root `sudo` |
| `scratch.folder` | `rCASC` & tuning | Writable local path | Stores intermediate subsampled expression matrices and permutation logs |
| `separator` | `rCASC` functions | `"\t"` | Column delimiter used when parsing expression and coordinate tables |
| `spaceWeight` | `StardustOnSeurat`, `StardustPermutation` | `0.75` (example) | Relative weight of spatial distance versus transcriptional distance in `[0, 1]` |
| `res` | `StardustPermutation` | `0.8` | Louvain modularity resolution controlling cluster granularity |
| `pcaDimensions` | `StardustPermutation` | `10` | Number of principal components retained for transcriptional distances |
| `nPerm`, `permAtTime`, `percent`, `sp` | `rCASC` stability pipeline | `80`, `8`, `10`, `0.8` | Permutation count, parallel worker cap, dropout rate, and overlap threshold |

### Error Taxonomy and Edge-Case Handling

| Failure Mode | Trigger Condition | Required Handling |
| :--- | :--- | :--- |
| Invalid `spaceWeight` | Non-numeric, `NA`, `< 0`, or `> 1` | Fail fast with descriptive `stop(...)` error before matrix allocation |
| Barcode Mismatch | Partial or zero overlap between `colnames(countMatrix)` and `rownames(spotPositions)` | Intersect and align order; raise `stop(...)` if remaining spot count `<= pcaDimensions` |
| Degenerate Distance Range | Constant expression or identical coordinates yielding `max(D) == min(D)` | Return zero matrix from `norm01` instead of dividing by zero (`NaN`) |
| Boundary Weights | `spaceWeight == 0` or `spaceWeight == 1` | Preserve exact zero contribution of the excluded modality without numeric drift |
| Cluster Count Discovery Failure | Zero or multiple subdirectories returned by `list.dirs` under `Results` | Validate `length(cluster) == 1 && !is.na(cluster)` before calling `permAnalysisSeurat` |
| Zero Mean Stability | All stability scores equal `0` (`mean(mat$V2) == 0`) | Guard `CV` computation against division by zero (`NaN` or `Inf`) |
| Seurat API Drift | Installing `Seurat` v4 or v5 instead of `3.2.2` | Pin `Seurat` to `3.2.2` (or update S4 assay and graph accessors consistently) |
| Nested Docker Permission Error | Container user lacks `docker` group membership or host Docker socket mount | Ensure `newgrp docker` (from `Stardust_tuning/Dockerfile`) and valid socket mount in `Stardust_tuning/run_container.sh` |

### Packaging and Deployment Notes
- **Dockerfile Build Flow (`Stardust_tuning/Dockerfile`)**: Installs Docker APT repository keys (`https://download.docker.com/linux/ubuntu`) and `docker-ce`, compiles vendored R `3.6.0` and `p7zip` `16.02` from source, unpacks `Stardust_tuning/install_files.7z.001` via `7za -y x`, runs `Stardust_tuning/listForDockerfile.sh` and `Stardust_tuning/rCASC.R`, builds `GenSA` (`1.1.7`) and `argparser` (`0.6`) with `R CMD INSTALL --build`, copies `Stardust_tuning/home/mainTuning.R` into the container home directory, and invokes `newgrp docker`.
- **Clean-Room Optimization**: Replace the vendored R `3.6.0` and `p7zip` `16.02` source directories with an official R `3.6.0` base image and APT-installed `p7zip-full`, reducing build duration and repository size by over 99% while preserving runtime equivalence.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Commands

```bash
# 1. Install pinned Seurat 3.2.2 and build the local Stardust R package
Rscript -e 'install.packages(c("devtools", "remotes", "ggplot2"))'
Rscript -e 'remotes::install_version("Seurat", version = "3.2.2")'
R CMD INSTALL .

# 2. Install InfOmics rCASC fork for stability-score benchmarking
Rscript -e 'remotes::install_git("https://github.com/InfOmics/rCASC.git")'

# 3. Build and launch the automated tuning container
docker build -f Stardust_tuning/Dockerfile -t stardust-tuning Stardust_tuning
bash Stardust_tuning/run_container.sh
```

### Verification and Test Strategy
- **Algorithmic Unit Tests**: Verify `StardustOnSeurat` on synthetic expression and coordinate matrices covering: (a) `spaceWeight = 0` matching expression-only Seurat clustering, (b) `spaceWeight = 1` producing contiguous spatial partitions, (c) barcode reordering invariance, (d) degenerate zero-variance coordinate and expression handling, and (e) invalid `spaceWeight` rejection.
- **Benchmark Integration Tests**: Execute `StardustOnSeurat` using the reference coordinate layouts (`Datasets/MouseKidney/spot_coordinates.txt`, `Datasets/HumanHeart/spot_coordinates.txt`, `Datasets/LymphNode/spot_coordinates.txt`, `Datasets/HumanBreastCancerBAS1/spot_coordinates.txt`, `Datasets/HumanBreastCancerBAS2/spot_coordinates.txt`) paired with matching Visium count matrices; confirm valid S4 `active.ident` factors and clean rendering with `Seurat::SpatialDimPlot`.
- **Stability Pipeline Validation**: Run a low-iteration smoke test (`nPerm = 4`, `permAtTime = 2`, `percent = 10`, `sp = 0.8`) via `StardustPermutation` and `permAnalysisSeurat` under fixed `RNGversion("3.6.0")` seeding and verify finite CV output.

### Ordered Clean-Room Reimplementation Steps
1. **Initialize R Package Skeleton**: Create `DESCRIPTION`, `NAMESPACE`, `LICENSE`, `R/StardustOnSeurat.R`, and `man/StardustOnSeurat.Rd`, declaring `Seurat` (`3.2.2`) as a dependency and exporting `StardustOnSeurat`.
2. **Implement Distance-Fused Clustering**: Code input alignment, `Seurat` preprocessing and PCA, min-max normalized Euclidean distance fusion, SNN graph construction, and Louvain clustering in `R/StardustOnSeurat.R`.
3. **Validate Spatial Visualization Interoperability**: Confirm that cluster factors from `StardustOnSeurat` drop cleanly into `Load10X_Spatial` objects for `Seurat::SpatialDimPlot`.
4. **Integrate Permutation Benchmarking**: Wire `rCASC` (`StardustPermutation`, `permAnalysisSeurat`, and `bayeSpacePermutation`) against the Docker Hub worker images and implement CV summarization.
5. **Implement Hyperparameter Tuning Driver**: Author `Stardust_tuning/home/mainTuning.R` using `argparser` (`0.6`) and `GenSA` (`1.1.7`) to minimize clustering instability across candidate `(spaceWeight, res)` pairs.
6. **Containerize Cleanly**: Author `Stardust_tuning/Dockerfile` (preferring official R `3.6.0` and APT `p7zip-full` over vendored source trees), `Stardust_tuning/rCASC.R`, `Stardust_tuning/listForDockerfile.sh`, and `Stardust_tuning/run_container.sh`, then verify across all five benchmark coordinate datasets.

### Grounded Source Provenance
- **Root R Package & Documentation**: `DESCRIPTION`, `LICENSE`, `NAMESPACE`, `README.md`, `stardust.Rproj`, `R/StardustOnSeurat.R`, `man/StardustOnSeurat.Rd`.
- **Benchmark Spatial Coordinate Files**: `Datasets/HumanBreastCancerBAS1/spot_coordinates.txt`, `Datasets/HumanBreastCancerBAS2/spot_coordinates.txt`, `Datasets/HumanHeart/spot_coordinates.txt`, `Datasets/LymphNode/spot_coordinates.txt`, `Datasets/MouseKidney/spot_coordinates.txt`.
- **Tuning Container & Scripts**: `Stardust_tuning/Dockerfile`, `Stardust_tuning/rCASC.R`, `Stardust_tuning/listForDockerfile.sh`, `Stardust_tuning/run_container.sh`, `Stardust_tuning/home/mainTuning.R`, `Stardust_tuning/install_files.7z.001`.
- **Vendored Upstream Build Trees Inspected**: `Stardust_tuning/R-3.6.0/README`, `Stardust_tuning/R-3.6.0/src/gnuwin32/Makefile`, `Stardust_tuning/R-3.6.0/src/gnuwin32/fixed/rwver.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/installer/JRins.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/installer/WiXins.R`, `Stardust_tuning/R-3.6.0/src/gnuwin32/windlgs/R/windlgs.R`, `Stardust_tuning/R-3.6.0/src/library/base/R/LAPACK.R`, `Stardust_tuning/R-3.6.0/src/library/base/R/New-Internal.R`, `Stardust_tuning/R-3.6.0/src/library/base/R/RNG.R`, `Stardust_tuning/R-3.6.0/src/library/stats/R/spectrum.R`, `Stardust_tuning/p7zip_16.02/README`, `Stardust_tuning/p7zip_16.02/makefile`, `Stardust_tuning/p7zip_16.02/CPP/7zip/Bundles/Alone/makefile`, `Stardust_tuning/p7zip_16.02/CPP/7zip/CMAKE/CMakeLists.txt`.
- **Documented API Symbols**: `StardustOnSeurat` (`R/StardustOnSeurat.R`, `man/StardustOnSeurat.Rd`, `README.md`), plus external integration symbols `StardustPermutation`, `permAnalysisSeurat`, `bayeSpacePermutation`, `Load10X_Spatial`, and `Seurat::SpatialDimPlot` documented in `README.md` (the bundle's `referenced_symbols` list is empty, and `core_modules` contains anonymous function signatures extracted from vendored R `3.6.0` sources).