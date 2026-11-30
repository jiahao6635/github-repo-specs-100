# vanlinhnguyen/PhDworks — Reimplementation Specification

- **Rank**: 92
- **Repository**: `vanlinhnguyen/PhDworks`
- **URL**: https://github.com/vanlinhnguyen/PhDworks
- **Commit / Snapshot**: `9336e5257f5ddc3c899a6fb68b1028c905d13ff9` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`vanlinhnguyen/PhDworks` is an MIT-licensed (`LICENSE.md`) scientific computing repository accompanying the doctoral thesis *"Reconstruction of finely resolved velocity fields in turbulent flows from low resolution measurements"* (`codes/isotropic/README.md`). Its core objective is reconstructing high-resolution 2D and 3D turbulent velocity fields from spatially or temporally downsampled observations across two canonical flow benchmarks: homogeneous isotropic turbulence and turbulent channel flow.

The codebase implements and compares four reconstruction families alongside spectral validation tools:

- **Regression**: Linear and nonlinear regression models and validation learning curves in Python (`scikit-learn`).
- **Dictionary Learning**: Coupled dictionary learning and sparse decomposition with three post-processing strategies backed by bundled SPAMS C++ routines.
- **Non-Local Means (NLM) Propagation**: MATLAB data preparation coupled with OpenMP-accelerated C routines.
- **Bayesian Fusion**: Weight estimation and diagonal-covariance space-time data fusion for both isotropic and channel flows, evaluated via normalized root-mean-square error (NRMSE) and energy spectra.
- **Spectral Diagnostics and Bundled IO**: Welch power spectral density (`Wavelab850`), 2D and 3D DNS energy spectrum computation, Fourier downsampling, synthesized turbulence Jupyter notebooks, and a native C NetCDF MATLAB MEX gateway (`mexnc` and `snctools`).

**Explicit Non-Goals**: This repository is an offline batch research suite plus LaTeX thesis manuscript and presentation asset scripts. It contains no HTTP server, RPC service, web frontend, relational database, or container deployment infrastructure.

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 4,166 total files (2,987 filtered source and documentation files; ~7.89 MB of program code, predominantly 5.63 MB MATLAB, 1.36 MB HTML, and 1.05 MB TeX).

| Layer | Runtime or Toolchain | Key Flags, Libraries, or Version Targets | Grounded Evidence |
| :--- | :--- | :--- | :--- |
| Primary Computation | MATLAB | Compatible with R13 through R2013Nplus (`mex` build scripts for R13, R14sp3, R2006a, R2006b, R2007a, R2007b, R2008a, R2008b, R2009a, R2009b, plus R2010a target) | `codes/isotropic/plots/data_stats/spectrum2d_DNS.m`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/makefile` |
| Native NetCDF MEX Bridge | ANSI C (`gcc`, `cc`) + MATLAB MEX API + `libnetcdf` | `netcdf.h`, `mex.h`, `-fPIC`, `-pthread`, `-D_FILE_OFFSET_BITS=64` (R2007a onward), `-lmx -lmex -lmat` | `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexgateway.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2007a.sh` |
| Sparse Modeling & NLM Acceleration | C++ (`g++`) and C with OpenMP | `-fopenmp -g -DNDEBUG -DUSE_BLAS_LIB`, linked with `-lstdc++ -lblas -llapack` | `codes/missingfuncs/SPAMS/cpp_library/Makefile`, `codes/isotropic/README.md` |
| Regression & Notebooks | Python + `scikit-learn` + Jupyter | Linear and nonlinear regressors, learning curve validation, synthesized turbulence notebooks | `codes/isotropic/README.md`, `codes/isotropic/regression/main_allcases.py`, `codes/synthesizedspect/turbulence_spec.ipynb` |
| NetCDF Credentials Helper | Java (`javac`) | Requires `CLASSPATH` environment variable for `SncCreds` compilation | `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile` |
| Build, Automation, & Docs | GNU Make, POSIX `bash`, LaTeX, BibTeX, HeVeA, Hacha | `pdflatex`, `bibtex`, `hevea -fix -O article.hva macrocss.hva`, `bibhva`, `hacha -tocbis`, EPS-to-PNG and PDF compression shell scripts | `codes/missingfuncs/SPAMS/doc/Makefile`, `codes/isotropic/NLM_propagation/run_all.sh`, `thesis/manuscripts/final_ver1/compress_thesepdf.sh` |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a research-monorepo architecture partitioned into five loosely coupled subsystems: isotropic turbulence experiments, channel flow experiments, synthesized spectral notebooks, bundled native and MATLAB library dependencies, and thesis publication assets.

| Subsystem | Key Inspected File Paths | Primary Responsibility |
| :--- | :--- | :--- |
| Isotropic Regression | `codes/isotropic/regression/main_allcases.py`, `codes/isotropic/regression/main_validation_learning_curves.py`, `codes/isotropic/regression/regressionUtils.py` | Trains and evaluates `scikit-learn` linear and nonlinear regressors and computes validation learning curves across downsampling cases. |
| Isotropic Bayesian Fusion | `codes/isotropic/Bayesianfusion/main_fusion_allcases.m`, `codes/isotropic/Bayesianfusion/main_errors_allcases.m` | Estimates fusion weights, runs Bayesian reconstruction across all isotropic test configurations, and aggregates reconstruction errors. |
| Isotropic NLM Propagation | `codes/isotropic/NLM_propagation/prepare_data.m`, `codes/isotropic/NLM_propagation/run_all.sh` | Prepares patch inputs in MATLAB and orchestrates batch execution of OpenMP-accelerated NLM propagation runs. |
| Isotropic Data Stats & Spectra | `codes/isotropic/datstats/downsample4_Fourier.m`, `codes/isotropic/datstats/fft_downsample4.m`, `codes/isotropic/datstats/energyloss_variousratios.m`, `codes/isotropic/plots/data_stats/spectrum2d_DNS.m` | Performs 4x Fourier downsampling, quantifies spectral energy loss across decimation ratios, and plots 2D slice-averaged DNS spectra with Kolmogorov scaling guides. |
| Channel Bayesian Fusion | `codes/channel/Bayesianfusion/interp_space.m`, `codes/channel/Bayesianfusion/interp_time.m`, `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_05_timespacing_04.m`, `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_10_timespacing_10.m` | Provides spatial and temporal interpolators and executes diagonal-covariance Bayesian fusion for spacing pairs (05, 04) and (10, 10). |
| Channel Comparison & Spectra Plots | `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_boxin4HWs_outer.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_middlepoint_outer.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_outer_signal.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_outer_snaps.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_spectrum_time.m`, `codes/channel/plot/data_stats/plot_spectrum.m` | Visualizes outer-layer snapshots, temporal signals, middle-point reconstructions, 4-hot-wire box metrics, and temporal spectra under improper diagonal noise covariance (`diagCn`). |
| Synthesized Spectral Analysis | `codes/synthesizedspect/turbulence_spec.ipynb`, `codes/synthesizedspect/turbulence_spec2.ipynb`, `codes/synthesizedspect/turbulence_spec3.ipynb`, `codes/synthesizedspect/wavedomain_space_time1.ipynb`, `codes/synthesizedspect/wavedomain_space_time2.ipynb`, `codes/synthesizedspect/figures/convert_epstopng.sh` | Exploratory Jupyter notebooks analyzing synthetic turbulence spectra and space-time wave-domain representations, plus figure conversion. |
| Bundled NetCDF MEX (`mexnc` & `snctools`) | `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexgateway.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/common.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexnc.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf2.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf2.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf3.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf3.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/makefile`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile` | Bridges MATLAB scripts to `libnetcdf` (NetCDF-2, NetCDF-3, and NetCDF-4 APIs) via `vanilla_mexnc`, paired with `SncCreds` Java credentials support. |
| Bundled Spectral & Sparse Libs | `codes/missingfuncs/Wavelab850/spectrum.m`, `codes/missingfuncs/Wavelab850/Browsers/One-D/spectrum.m`, `codes/missingfuncs/Wavelab850/TimeFrequency/Spectrogram.m`, `codes/missingfuncs/SPAMS/cpp_library/Makefile`, `codes/missingfuncs/SPAMS/doc/Makefile` | Supplies Welch PSD and cross-spectral estimation, time-frequency spectrograms, and SPAMS sparse coding and dictionary learning C++ library and docs. |
| Thesis Manuscript & Slides | `thesis/manuscripts/final_ver1/README`, `thesis/manuscripts/final_ver1/these-blx.bib`, `thesis/manuscripts/final_ver1/these.acn`, `thesis/manuscripts/final_ver1/compress_thesepdf.sh`, `thesis/slides/ver1/compress_thesepdf.sh`, `thesis/slides/ver2/compress_thesepdf.sh`, plus `convert_epstopng.sh` scripts | Bibliography, acronym index, PDF compression, and batch EPS-to-PNG figure conversion for the thesis manuscript and defense slide decks (versions 1 and 2). |

## 4. Entry Points and Execution Flow

Each research pipeline is launched directly as a standalone batch script, shell driver, MATLAB script, MEX binary call, or Jupyter notebook:

- **Python Regression CLI**: Run `codes/isotropic/regression/main_allcases.py` for full isotropic benchmark sweeps or `codes/isotropic/regression/main_validation_learning_curves.py` for sample-size validation curves; both import shared routines from `codes/isotropic/regression/regressionUtils.py`.
- **NLM Propagation Workflow**: Execute `codes/isotropic/NLM_propagation/prepare_data.m` inside MATLAB to stage velocity field data, then invoke `codes/isotropic/NLM_propagation/run_all.sh` to drive OpenMP-parallelized C execution across cases.
- **Isotropic MATLAB Drivers**: Run `codes/isotropic/datstats/downsample4_Fourier.m`, `codes/isotropic/datstats/fft_downsample4.m`, and `codes/isotropic/datstats/energyloss_variousratios.m` for dataset preparation and loss statistics; run `codes/isotropic/Bayesianfusion/main_fusion_allcases.m` followed by `codes/isotropic/Bayesianfusion/main_errors_allcases.m` for reconstruction and error evaluation; run `codes/isotropic/plots/data_stats/spectrum2d_DNS.m` for 2D radial DNS spectral plots.
- **Channel MATLAB Drivers**: Run `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_05_timespacing_04.m` or `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_10_timespacing_10.m`, which invoke `codes/channel/Bayesianfusion/interp_space.m` and `codes/channel/Bayesianfusion/interp_time.m`. Downstream visual comparisons execute the five `improper_diagCn_sspacing_10_tspacing_10_*.m` scripts and `codes/channel/plot/data_stats/plot_spectrum.m`.
- **MEX Library Entry Point**: MATLAB NetCDF wrappers invoke `mexFunction` in `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexgateway.c` (compiled into `vanilla_mexnc`).
- **Spectral Estimator Entry Point**: MATLAB callers invoke `spectrum` in `codes/missingfuncs/Wavelab850/spectrum.m`.

```text
MATLAB Experiment Script (e.g., spectrum2d_DNS.m or main_fusion_allcases.m)
  ├── netcdf(path, 'r') ──► mexFunction() [mexgateway.c]
  │     ├── opname2opcode(opname, nlhs, nrhs) ──► static ops[] lookup
  │     ├── check_other_args_for_empty_set(nc_op, prhs, nrhs)
  │     └── dispatch ──► handle_netcdf2_api() [netcdf2.c]
  │                  └─► handle_nc_*() [netcdf3.c] & NetCDF-4 handlers
  ├── Numerical Core: fftn / estimate_spect_2D / spectrum() / interp_space & interp_time / SPAMS
  └── Output Stage: NRMSE tables, publication figures ──► convert_epstopng.sh ──► compress_thesepdf.sh
```

## 5. Core Data Models, Schemas, and State

### 5.1 Turbulence Field and Spectral Data Structures

- **Isotropic DNS 3D Velocity Field** (`codes/isotropic/plots/data_stats/spectrum2d_DNS.m`):
  - `velocity_x`: 3D floating-point tensor of dimensions `N_HR x N_HR x N_HR` where `N_HR = 384`, read from external NetCDF field archive `FIELD-020`.
  - Wavenumber geometry: Nyquist wavenumber `k_max = N_HR / 2 = 192`; 2-thirds de-aliased physical cutoff `k_max_real = 2 * k_max / 3 = 128`; signed 1D wavenumber vector `k_1D_HR = [0 : 192, -191 : 1 : -1]` (length 384).
  - Reference spectra: 2D array `energy_spectra` read from external NetCDF statistics archive `STAT`, and computed slice-averaged 2D radial spectrum column vector `E_ref` (`384 x 1`).
- **Channel Flow Fusion State**:
  - Experiment parameterizations encode spatial spacing (`sspacing`: `05` or `10`) and temporal spacing (`tspacing`: `04` or `10`), diagonal covariance (`diagCov`), and improper diagonal noise covariance (`diagCn`), evaluated over outer-layer 2D snapshots (`outer_snaps`), point time series (`outer_signal`, `middlepoint_outer`), 4-hot-wire measurement boxes (`boxin4HWs_outer`), and temporal spectra (`spectrum_time`).

### 5.2 Native `mexnc` C Metadata and Compatibility Models

Defined across `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexnc.h`, `mexgateway.c`, and `netcdf2.h`:

```c
typedef enum s_opcode {
    ABORT, CLOSE, COPY_ATT, _CREATE, CREATE,
    DEF_DIM, DEF_VAR, DEF_VAR_CHUNKING, DEF_VAR_DEFLATE,
    DEL_ATT, _ENDDEF, END_DEF /* ... remaining NetCDF-2, 3, 4 opcodes */
} OPCODE;

typedef struct s_op {
    OPCODE  opcode;   /* Enumerated NetCDF operation identifier */
    char   *opname;   /* Lowercase MATLAB string command name   */
    int     nrhs;     /* Required MATLAB right-hand input count */
    int     nlhs;     /* Required MATLAB left-hand output count */
} op;

typedef struct s_parm {
    /* Named NetCDF mode or type mnemonic mapped to integer constant */
} parm;

/* Legacy MATLAB v4 vs v5 compatibility macros in netcdf2.h */
#define calloc(A, B) mxCalloc(A, B)
#define free(A)      mxFree(A)
#define Matrix       mxArray   /* when MEXCDF_4 is not defined (MEXCDF_5 == 1) */
#define MAX_BUFFER   32
```

### 5.3 Welch Spectral Output Schemas (`codes/missingfuncs/Wavelab850/spectrum.m`)

Let `L_out` equal `NFFT / 2 + 1` (real input, even `NFFT`), `(NFFT + 1) / 2` (real input, odd `NFFT`), or `NFFT` (complex input):

- **Single-sequence mode** (`Y` omitted): `Spec` is `L_out x 2` matrix `[Pxx, Pxxc]` (power spectral density and confidence half-width), plus optional frequency vector `f` of length `L_out`.
- **Dual-sequence mode** (`X` and `Y` provided): `Spec` is `L_out x 8` matrix `[Pxx, Pyy, Pxy, Txy, Cxy, Pxxc, Pyyc, Pxyc]`, where `Txy = Pxy ./ Pxx` (complex transfer function) and `Cxy = (abs(Pxy).^2) ./ (Pxx .* Pyy)` (coherence).

### 5.4 Key State Invariants

1. **Parseval Conservation**: In `spectrum.m`, `sum(Pxx) / length(Pxx) == sum(X.^2) / length(X) == cov(X)` when using `KMU = k * norm(window)^2`.
2. **Non-Fatal C Library State**: `mexFunction` clears `NC_FATAL` from `ncopts` so NetCDF errors return numeric status codes to MATLAB instead of aborting the MATLAB host process.
3. **MATLAB Heap Ownership**: All temporary C allocations in `netcdf2.c` and `unpackString` use `mxCalloc` and `mxFree` so MATLAB automatically reclaims memory on MEX error long-jumps.
4. **Coordinate Dimensionality**: For mapped hyperslab operations (`varm`), `varm_coord_sanity_check` enforces that `start`, `count`, `stride`, and `imap` vector lengths align with variable rank `ndims`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, REST, or RPC network endpoints exist in this repository. External interfaces consist of the `vanilla_mexnc` MATLAB MEX binary protocol, MATLAB library function contracts, CLI scripts, and GNU Make targets.

### 6.1 `mexnc` MEX Command Protocol (`mexgateway.c`, `netcdf2.c`, `netcdf3.c`)

Callers invoke `vanilla_mexnc(opname, arg1, ...)` from MATLAB. `opname2opcode` matches `opname` and checks `nrhs` and `nlhs` against its static table:

| Command (`opname`) | `OPCODE` | `nrhs` | `nlhs` | Dispatched C Handler |
| :--- | :--- | :---: | :---: | :--- |
| `"abort"` | `ABORT` | 2 | 1 | `handle_nc_abort` |
| `"close"` | `CLOSE` | 2 | 1 | `handle_nc_close` |
| `"copy_att"` | `COPY_ATT` | 6 | 1 | `handle_nc_copy_att` |
| `"_create"` | `_CREATE` | 4 | 3 | `handle_nc__create` |
| `"create"` | `CREATE` | 2 | 2 | `handle_nc_create` |
| `"def_dim"` | `DEF_DIM` | 4 | 2 | `handle_nc_def_dim` |
| `"def_var"` | `DEF_VAR` | 6 | 2 | `handle_nc_def_var` |
| `"def_var_chunking"` | `DEF_VAR_CHUNKING` | 5 | 1 | NetCDF-4 chunking handler |
| `"def_var_deflate"` | `DEF_VAR_DEFLATE` | 6 | 1 | NetCDF-4 deflate handler |
| `"del_att"` | `DEL_ATT` | 4 | 1 | `handle_nc_del_att` |
| `"_enddef"` | `_ENDDEF` | 5 | 1 | `handle_nc__enddef` |
| `"end_def"` | `END_DEF` | 1 | 1 | `handle_nc_enddef` |
| Attribute & array reads | NetCDF-3 read ops | variable | variable | `handle_nc_get_att`, `handle_nc_get_var_x`, `handle_nc_get_varm_x` |
| Mapped array writes | NetCDF-3 write ops | variable | variable | `handle_nc_put_varm_x` |
| Legacy NetCDF-2 calls | NetCDF-2 ops | variable | variable | `handle_netcdf2_api` |

All `handle_nc_*` handlers follow the exact signature `(int nlhs, mxArray *plhs[], int nrhs, const mxArray *prhs[], op *nc_op)`.

### 6.2 `Wavelab850` Welch Spectral API (`codes/missingfuncs/Wavelab850/spectrum.m`)

`[Spec, f] = spectrum(X [, Y], NFFT, NOVERLAP, WINDOW, Fs, Pr, DFLAG)` accepts 1 to 8 arguments (empty `[]` selects defaults):

| Parameter | Default Value | Semantics |
| :--- | :--- | :--- |
| `X` (and optional `Y`) | Required `X`; `Y` empty | 1D real or complex input signal vectors (coerced to column vectors). |
| `NFFT` | `min(256, length(X))` | FFT length per Welch segment. |
| `NOVERLAP` | `0` | Sample overlap between consecutive segments. |
| `WINDOW` | `hanning(NFFT)` | Window vector (or scalar length selecting a Hanning window). |
| `Fs` | `2` | Sampling frequency used to compute returned frequency vector `f`. |
| `Pr` | `0.95` | Confidence level in `(0, 1)` controlling equal-tailed interval width. |
| `DFLAG` | `'mean'` (last arg) | Segment detrend mode: `'linear'`, `'mean'`, or `'none'`. |

When called with zero output arguments (`nargout == 0`), `spectrum` renders plots directly (for two sequences, plotting `Pxx`, `Pyy`, `abs(Txy)`, `angle(Txy)`, and `Cxy` sequentially with pauses).

### 6.3 CLI Scripts and Make Build Interfaces

| Interface File | Invocation Targets or Role |
| :--- | :--- |
| `codes/isotropic/regression/main_allcases.py` | Batch Python CLI executing all isotropic regression cases via `regressionUtils.py`. |
| `codes/isotropic/regression/main_validation_learning_curves.py` | Batch Python CLI generating validation learning curves via `regressionUtils.py`. |
| `codes/isotropic/NLM_propagation/run_all.sh` | Shell batch driver launching NLM propagation binaries across parameter sets. |
| `codes/missingfuncs/SPAMS/cpp_library/Makefile` | Make targets: `all`, `depend`, `clean` (builds OpenMP BLAS-linked `test_decomp`). |
| `codes/missingfuncs/SPAMS/doc/Makefile` | Make targets: `all` (PDF via `pdflatex` and `bibtex`), `hevea` (chunked HTML), `clean`. |
| `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/makefile` | Make targets: `R2010a`, `R2009b`, `R2009a`, `R2008b`, `R2008a`, `R2007b`, `R2007a`, `R2006b`, `R2006a`, `R14sp3`, `R13`, `clean`. |
| `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile` | Make targets: `all`, `clean` (compiles `SncCreds` via `javac`). |
| `thesis/manuscripts/final_ver1/compress_thesepdf.sh`, `thesis/slides/ver1/compress_thesepdf.sh`, `thesis/slides/ver2/compress_thesepdf.sh` | Batch PDF compression scripts for thesis manuscript and slide builds. |
| `convert_epstopng.sh` scripts (in `codes/synthesizedspect/figures/convert_epstopng.sh` and thesis image folders) | Batch EPS-to-PNG figure converters. |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 `mexnc` Dispatch, Unpacking, and Legacy NetCDF-2 Conversion

Every MATLAB NetCDF call flows deterministically through `mexgateway.c`, `common.c`, and the version-specific handler:

1. **Ingress and Dispatch**: `mexFunction` clears `NC_FATAL`, unpacks `prhs[0]` as an operation name, calls `opname2opcode(opname, nlhs, nrhs)` to validate operation existence and argument counts, and runs `check_other_args_for_empty_set(nc_op, prhs, nrhs)` to forbid illegal empty matrices.
2. **Type Verification and Unpacking (`common.c`)**: Individual handlers validate argument positions via `check_char_argument_type`, `check_numeric_argument_type`, `check_char_or_numeric_argument_type`, and `check_mode_argument_type`. Values are marshaled using:
   - `unpackString`: allocates `mxGetM(mx) * mxGetN(mx) + 1` bytes with `mxCalloc` and extracts characters via `mxGetString`.
   - `unpack_char_file_mode`: strips optional `"NC_"` prefix from string modes and resolves the integer `cmode` for `nc_open` or `nc_create`.
   - `interpret_char_parameter` and `unpackDataType`: translate character mnemonics or numeric scalars into NetCDF integer parameters and `nc_type` values.
   - `Mat2Size_t`, `unpackSize_t`, `Mat2Ptrdiff_t`, `unpackPtrdiff_t`: convert MATLAB numeric vectors into `size_t` (start and count) and `ptrdiff_t` (stride and `imap`) C arrays.
3. **Mapped Hyperslab Sizing (`netcdf3.c`, `common.c`)**: For `handle_nc_get_varm_x` and `handle_nc_put_varm_x`, `varm_coord_sanity_check(prhs, ndims)` validates coordinate array dimensions, `determine_varm_output_size` computes the flat element count from `nc_count_coord`, `nc_stride_coord`, and `nc_imap_coord`, and `set_output_matrix_rank` determines the resulting MATLAB array rank `mx_rank`.
4. **NetCDF-2 Automatic Scaling (`netcdf2.c`)**: `handle_netcdf2_api` reads `Scale_Factor(cdfid, varid)` and `Add_Offset(cdfid, varid)` attributes and delegates buffer conversion to `Convert(opcode, datatype, len, value, scalefactor, addoffset, pr)`, rounding floating-point values to integer types via `m53_round`. Conversions between numeric and character matrices call `SetNum` (invoking MATLAB `abs`) and `SetStr` (invoking MATLAB `setstr`) with `mexSetTrapFlag(1)`. Helper marshalers `Mat2Long`, `Long2Mat`, `Mat2Int`, `Int2Mat`, `Mat2Str`, `Str2Mat`, `Int2Scalar`, `Scalar2Int`, `Long2Scalar`, `Scalar2Long`, `Count`, `Parameter`, and `Free` handle all legacy type bridges.

### 7.2 Welch Averaged Periodogram Algorithm (`codes/missingfuncs/Wavelab850/spectrum.m`)

```matlab
% Inputs validated by specchk(varargin); defaults: p = 0.95, Fs = 2
n = length(x);  nwind = length(window);
if n < nwind
    x(nwind) = 0;  n = nwind;
    if ~isempty(y), y(nwind) = 0; end
end
x = x(:);  y = y(:);
k = fix((n - noverlap) / (nwind - noverlap));
KMU = k * norm(window)^2;
Pxx = zeros(nfft, 1);  Pxx2 = zeros(nfft, 1);  index = 1:nwind;
for i = 1:k
    if strcmp(dflag, 'linear'),     xw = window .* detrend(x(index));
    elseif strcmp(dflag, 'none'),   xw = window .* x(index);
    else                            xw = window .* detrend(x(index), 0);
    end
    index = index + (nwind - noverlap);
    Xx = abs(fft(xw, nfft)).^2;
    Pxx = Pxx + Xx;  Pxx2 = Pxx2 + abs(Xx).^2;
end
% One-sided selection for real x: 1:(nfft+1)/2 (odd) or 1:nfft/2+1 (even)
cPxx = zeros(size(Pxx));
if k > 1, cPxx = sqrt(max((k .* Pxx2 - abs(Pxx).^2) ./ (k - 1), 0)); end
ff = sqrt(2) * erfinv(p);
P = [Pxx / KMU, ff .* cPxx / KMU];
```

### 7.3 Isotropic 2D DNS Energy Spectrum & Downsampling (`codes/isotropic/plots/data_stats/spectrum2d_DNS.m`)

1. Open NetCDF field archive `FIELD-020` in read mode and extract `velocity_x` (`384 x 384 x 384`).
2. Compute 3D spectral representation `F = fftn(velocity_x_resolved)` and define `k_1D_HR = [0 : 192, -191 : 1 : -1]`.
3. Accumulate the slice-averaged 2D radial energy spectrum across all 384 planes:
   `E_ref = sum_{m=1..384} (1 / 384) * estimate_spect_2D(velocity_x_resolved(:, :, m))`.
4. Read reference `energy_spectra` from NetCDF archive `STAT`.
5. Plot `E_ref(2 : 128)` on log-log axes (`xlim([2, 128])`, `ylim([2e-8, 1e0])`) with vertical cutoff lines at `k_max_real / 4` (`32`), `k_max_real / 12`, `k_max_real / 16`, and `k_max_real / 24`, plus reference power-law slope lines: inertial subrange `-5 / 3` on `[5, 10]`, transition `-11 / 3` on `[15, 30]`, and dissipation `-8` on `[60, 100]`.
6. Companion downsampling utilities (`downsample4_Fourier.m`, `fft_downsample4.m`, `energyloss_variousratios.m`) truncate Fourier modes at corresponding cutoff wavenumbers and quantify fractional kinetic energy lost across ratios.

### 7.4 Multi-Method Reconstruction Pipeline Control Flow

Across both turbulence datasets, experiments follow a uniform four-stage batch flow:

1. **Measurement Synthesis**: Downsample DNS fields via Fourier truncation (isotropic) or spatiotemporal subsampling at spacing pairs `(05, 04)` and `(10, 10)` (channel flow).
2. **Model Training or Interpolation**: Fit `scikit-learn` linear and nonlinear models (`main_allcases.py`), learn coupled sparse dictionaries via OpenMP-parallel SPAMS, stage NLM patch tables (`prepare_data.m`), or compute baseline spatial and temporal interpolations (`interp_space.m`, `interp_time.m`).
3. **Reconstruction & Fusion**: Execute OpenMP NLM propagation (`run_all.sh`), apply three dictionary post-processing passes, or solve diagonal-covariance Bayesian fusion with estimated fusion weights (`main_fusion_allcases.m` and channel `main_Bayesianfusion_diagCov_*.m`).
4. **Evaluation & Visualization**: Compute NRMSE (`main_errors_allcases.m`) and generate publication plots (`CMU Serif`, 30 pt font, LaTeX labels) comparing outer-region snapshots, signals, middle-point errors, 4-hot-wire boxes, and temporal spectra.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Variables and Build Macros

| Variable or Macro | Scope | Effect and Default |
| :--- | :--- | :--- |
| `MATLAB`, `TMW_ROOT`, `Arch` | `mexopts.*.sh` (`R13` through `R2009b`) | Locates MATLAB libraries (`-lmx -lmex -lmat`, plus `-lmwservices -lut` when `ENTRYPOINT == "mexLibrary"`) and sets architecture (`glnx86`, `glnxa64`, `alpha`, `hpux`, `sol2`) and MEX suffix (`.mexglx`, `.mexa64`, `.mexhpux`). |
| `CLASSPATH` | `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile` | Required Java classpath for compiling `SncCreds`. |
| `CXXFLAGS`, `LIBS` | `codes/missingfuncs/SPAMS/cpp_library/Makefile` | Default `-fopenmp -g -DNDEBUG -DUSE_BLAS_LIB` with `-lstdc++ -lblas -llapack`. |
| `MEXNC_R11`, `MEXCDF_4`, `MEXCDF_5` | `common.c`, `netcdf2.h` | Toggles legacy MATLAB R11 scalar allocation (`mexncCreateDoubleScalar` vs `mxCreateDoubleScalar`) and v4 vs v5 `Matrix` aliases. |
| `HAS_VOID`, `VERBOSE`, `MAX_BUFFER` | `netcdf2.h` | Selects ANSI `void *` pointers, debug verbosity (`0`), and 32-byte internal buffer sizing. |
| `_FILE_OFFSET_BITS=64` | `mexopts.R2007a.sh` through `mexopts.R2009b.sh` | Enables 64-bit large-file NetCDF offsets on 32-bit `glnx86` Linux builds. |

### 8.2 Error Handling Taxonomy

- **MEX Type and Contract Errors (`common.c`, `mexgateway.c`)**:
  - Passing a character array where a numeric scalar or vector is expected raises a structured MATLAB exception via `mexErrMsgIdAndTxt("MEXNC:checkNumericArgumentType:wasChar", ...)`.
  - Character, char-or-numeric, and mode type mismatches abort via `mexErrMsgTxt` reporting the 1-based argument index (`idx + 1`) and operation name.
  - `mexFunction` formats diagnostics in a 1000-byte buffer; `check_other_args_for_empty_set` uses a 500-byte buffer to reject empty arrays where NetCDF forbids them.
  - `SetNum` and `SetStr` enable `mexSetTrapFlag(1)` around `mexCallMATLAB`, returning `NULL` on failure rather than leaking C buffers.
- **MATLAB Input Validation (`Wavelab850/spectrum.m`)**: Enforces `error(nargchk(1, 8, nargin))` and immediately propagates any validation message returned by `specchk`.

### 8.3 Boundary Cases and Operational Constraints

- **Short Signals & Single Segment (`spectrum.m`)**: If `length(x) < length(window)`, signals are zero-padded to window length; when `k == 1`, confidence widths stay zero to prevent division by `k - 1 = 0`; negative variance from floating-point cancellation is clamped via `max(c, 0)`.
- **Odd vs Even `NFFT` and Complex Signals**: Real signals return `NFFT / 2 + 1` (even) or `(NFFT + 1) / 2` (odd) bins including DC and Nyquist; complex signals retain all `NFFT` bins.
- **External Data Root Coupling**: `codes/isotropic/plots/data_stats/spectrum2d_DNS.m` hardcodes an absolute dataset path prefix for `FIELD-020` and `STAT` NetCDF archives. A clean reimplementation should externalize this root into a configuration parameter or environment variable.
- **Workspace Hygiene Artifacts**: The repository snapshot contains backup tilde files (`thesis/manuscripts/final_ver1/README~`, `thesis/manuscripts/final_ver1/compress_thesepdf.sh~`), sync metadata (`thesis/manuscripts/.dropbox`), Jupyter checkpoint duplicates (`.ipynb_checkpoints`), and directory names containing spaces (`thesis/slides/ver1/figures/turbulence/channel/Untitled Folder/convert_epstopng.sh`). Shell automation must quote paths defensively and ignore backup artifacts.

### 8.4 Packaging and Deployment

Artifacts deploy onto local scientific workstations or Linux HPC nodes. Compiled `vanilla_mexnc` shared binaries are moved into the parent `private` directory of `mexnc`, `SncCreds` bytecode is placed into the sibling `classes` directory of `snctools`, and `test_decomp` is emitted into the SPAMS binary output folder.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build Commands

Run each build from the directory containing its corresponding Makefile:

```bash
# 1. Build SPAMS C++ OpenMP + BLAS decomposition library test binary
# (Working directory: folder containing codes/missingfuncs/SPAMS/cpp_library/Makefile)
make all

# 2. Build SPAMS PDF and HTML documentation
# (Working directory: folder containing codes/missingfuncs/SPAMS/doc/Makefile)
make all && make hevea

# 3. Build vanilla_mexnc MEX binary for target MATLAB release (R13 .. R2010a)
# (Working directory: folder containing codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/makefile)
make R2009b

# 4. Build snctools Java credentials helper
# (Working directory: folder containing codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile)
CLASSPATH=/path/to/netcdfAll.jar make all
```

### 9.2 Run Commands

```bash
# Isotropic regression benchmarks (requires Python + scikit-learn)
python codes/isotropic/regression/main_allcases.py
python codes/isotropic/regression/main_validation_learning_curves.py

# Isotropic NLM propagation batch suite (after running prepare_data.m in MATLAB)
bash codes/isotropic/NLM_propagation/run_all.sh

# MATLAB batch execution examples (ensure Wavelab850, mexnc, snctools, SPAMS on MATLAB path)
matlab -batch "run('codes/isotropic/Bayesianfusion/main_fusion_allcases.m'); run('codes/isotropic/Bayesianfusion/main_errors_allcases.m')"
matlab -batch "run('codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_10_timespacing_10.m')"
matlab -batch "run('codes/isotropic/plots/data_stats/spectrum2d_DNS.m')"
```

### 9.3 Verification and Testing Strategy

1. **NetCDF MEX Contract Tests**: Exercise `vanilla_mexnc` round-trips (`create`, `def_dim`, `def_var`, `end_def`, hyperslab `varm` write and read, `close`), verify `MEXNC:checkNumericArgumentType:wasChar` triggers on invalid char arguments, confirm `NC_FATAL` does not crash MATLAB on missing files, and validate `Scale_Factor` and `Add_Offset` conversion accuracy in NetCDF-2 mode.
2. **Spectral Estimator Tests**: Verify `spectrum.m` against synthetic sinusoids (`a * sin(w * t)` yields covariance `a^2 / 2`, RMS `a / sqrt(2)`, and Parseval equality `sum(Pxx) / length(Pxx) == cov(x)`), test short-signal zero-padding (`n < nwind`), single-segment `k == 1` zero-variance behavior, odd vs even `NFFT`, complex signals, and dual-sequence coherence `Cxy` bounds in `[0, 1]`.
3. **DNS Spectral & Reconstruction Regression Tests**: Confirm 4x Fourier downsampling preserves modes below `k_max_real / 4 = 32`, verify `spectrum2d_DNS.m` reproduces inertial (`-5 / 3`) and dissipation (`-8`) scaling slopes on isotropic DNS fields, and validate NRMSE monotonicity across downsampling ratios and Bayesian fusion spacing pairs.

### 9.4 Ordered Reimplementation Steps

1. **Implement NetCDF IO Layer**: Reimplement or link native NetCDF-3 and NetCDF-4 bindings (or the `mexnc` dispatch table `opname2opcode`, coordinate validators, and `varm` handlers from `mexgateway.c`, `common.c`, `netcdf2.c`, and `netcdf3.c`) with configurable dataset root paths.
2. **Implement Core Spectral Utilities**: Implement Welch PSD and cross-spectral estimation (`spectrum.m`), 2D radial spectrum averaging (`estimate_spect_2D`), and 4x Fourier downsampling (`downsample4_Fourier.m`, `fft_downsample4.m`, `energyloss_variousratios.m`).
3. **Build Reconstruction Backends**: Implement Python regression pipelines (`regressionUtils.py`, `main_allcases.py`, `main_validation_learning_curves.py`), coupled dictionary learning backed by OpenMP + BLAS sparse coding (`SPAMS`), and OpenMP NLM propagation (`prepare_data.m`, `run_all.sh`).
4. **Implement Bayesian Fusion Suites**: Implement spatial and temporal interpolators (`interp_space.m`, `interp_time.m`), fusion weight estimation, and diagonal-covariance solvers for isotropic (`main_fusion_allcases.m`) and channel flow (`spacespacing_05_timespacing_04`, `spacespacing_10_timespacing_10`) configurations.
5. **Add Evaluation & Plotting Pipelines**: Implement NRMSE aggregation (`main_errors_allcases.m`), isotropic 2D DNS spectral plots (`spectrum2d_DNS.m`), and channel outer-layer comparison plots (`improper_diagCn_sspacing_10_tspacing_10_*.m`, `plot_spectrum.m`).
6. **Wire Notebooks & Publication Automation**: Port synthesized turbulence notebooks (`turbulence_spec*.ipynb`, `wavedomain_space_time*.ipynb`) and EPS-to-PNG and PDF compression utilities.

### Grounded Source Provenance

- **Top-Level & Documentation**: `LICENSE.md`, `codes/isotropic/README.md`, `thesis/manuscripts/.dropbox`, `thesis/manuscripts/final_ver1/README`, `thesis/manuscripts/final_ver1/README~`, `thesis/manuscripts/final_ver1/these-blx.bib`, `thesis/manuscripts/final_ver1/these.acn`.
- **Isotropic Experiments**: `codes/isotropic/Bayesianfusion/main_errors_allcases.m`, `codes/isotropic/Bayesianfusion/main_fusion_allcases.m`, `codes/isotropic/NLM_propagation/prepare_data.m`, `codes/isotropic/NLM_propagation/run_all.sh`, `codes/isotropic/datstats/downsample4_Fourier.m`, `codes/isotropic/datstats/energyloss_variousratios.m`, `codes/isotropic/datstats/fft_downsample4.m`, `codes/isotropic/plots/data_stats/spectrum2d_DNS.m`, `codes/isotropic/regression/main_allcases.py`, `codes/isotropic/regression/main_validation_learning_curves.py`, `codes/isotropic/regression/regressionUtils.py`.
- **Channel Experiments**: `codes/channel/Bayesianfusion/interp_space.m`, `codes/channel/Bayesianfusion/interp_time.m`, `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_05_timespacing_04.m`, `codes/channel/Bayesianfusion/main_Bayesianfusion_diagCov_spacespacing_10_timespacing_10.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_boxin4HWs_outer.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_middlepoint_outer.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_outer_signal.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_outer_snaps.m`, `codes/channel/plot/comparisons/improper_diagCn_sspacing_10_tspacing_10_spectrum_time.m`, `codes/channel/plot/data_stats/plot_spectrum.m`.
- **Synthesized Spectra & Thesis Scripts**: `codes/synthesizedspect/turbulence_spec.ipynb`, `codes/synthesizedspect/turbulence_spec2.ipynb`, `codes/synthesizedspect/turbulence_spec3.ipynb`, `codes/synthesizedspect/wavedomain_space_time1.ipynb`, `codes/synthesizedspect/wavedomain_space_time2.ipynb`, `codes/synthesizedspect/.ipynb_checkpoints/turbulence_spec-checkpoint.ipynb`, `codes/synthesizedspect/.ipynb_checkpoints/turbulence_spec2-checkpoint.ipynb`, `codes/synthesizedspect/.ipynb_checkpoints/turbulence_spec3-checkpoint.ipynb`, `codes/synthesizedspect/.ipynb_checkpoints/wavedomain_space_time2-checkpoint.ipynb`, `codes/synthesizedspect/figures/convert_epstopng.sh`, `thesis/manuscripts/final_ver1/compress_thesepdf.sh`, `thesis/manuscripts/final_ver1/compress_thesepdf.sh~`, `thesis/manuscripts/final_ver1/images/convert_epstopng.sh`, `thesis/manuscripts/final_ver1/images/NLM/interpdiff/convert_epstopng.sh`, `thesis/manuscripts/final_ver1/images/comparisons/isotropic/convert_epstopng.sh`, `thesis/slides/ver1/compress_thesepdf.sh`, `thesis/slides/ver1/figures/convert_epstopng.sh`, `thesis/slides/ver1/figures/DL/convert_epstopng.sh`, `thesis/slides/ver1/figures/NLM/interpdiff/convert_epstopng.sh`, `thesis/slides/ver1/figures/comparisons/channel/convert_epstopng.sh`, `thesis/slides/ver1/figures/turbulence/channel/convert_epstopng.sh`, `thesis/slides/ver1/figures/turbulence/channel/Untitled Folder/convert_epstopng.sh`, `thesis/slides/ver1/figures/turbulence/isotropic/Untitled Folder/convert_epstopng.sh`, `thesis/slides/ver2/compress_thesepdf.sh`, `thesis/slides/ver2/figures/convert_epstopng.sh`.
- **Bundled Libraries & Build Manifests**: `codes/missingfuncs/SPAMS/cpp_library/Makefile`, `codes/missingfuncs/SPAMS/doc/Makefile`, `codes/missingfuncs/Wavelab850/spectrum.m`, `codes/missingfuncs/Wavelab850/Browsers/One-D/spectrum.m`, `codes/missingfuncs/Wavelab850/TimeFrequency/Spectrogram.m`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/snctools/src/makefile`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/makefile`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/common.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexgateway.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexnc.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf2.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf2.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf3.c`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/netcdf3.h`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R13.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R14sp3.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2006a.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2006b.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2007a.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2007b.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2008a.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2008b.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2009a.sh`, `codes/missingfuncs/netcdf/netcdf_mexnc_r2013Nplus/mexnc/src/mexopts.R2009b.sh`.
- **Grounded Symbols**: `mexFunction`, `opname2opcode`, `check_other_args_for_empty_set`, `OPCODE`, `op`, `parm`, `mexncCreateDoubleScalar`, `mxCreateDoubleScalar`, `Usage`, `Mat2Size_t`, `Mat2Ptrdiff_t`, `check_char_argument_type`, `check_char_or_numeric_argument_type`, `check_mode_argument_type`, `check_numeric_argument_type`, `interpret_char_parameter`, `set_output_matrix_rank`, `unpackDataType`, `unpackPtrdiff_t`, `unpackSize_t`, `unpackString`, `unpack_char_file_mode`, `varm_coord_sanity_check`, `handle_netcdf2_api`, `Convert`, `Scale_Factor`, `Add_Offset`, `SetNum`, `SetStr`, `Mat2Long`, `Long2Mat`, `Int2Scalar`, `Scalar2Int`, `Long2Scalar`, `Scalar2Long`, `Count`, `Free`, `Str2Mat`, `m53_round`, `Parameter`, `Mat2Int`, `Mat2Str`, `Int2Mat`, `determine_varm_output_size`, `handle_nc_abort`, `handle_nc_close`, `handle_nc_copy_att`, `handle_nc__create`, `handle_nc_create`, `handle_nc_def_dim`, `handle_nc_def_var`, `handle_nc_del_att`, `handle_nc__enddef`, `handle_nc_enddef`, `handle_nc_get_att`, `handle_nc_get_var_x`, `handle_nc_get_varm_x`, `handle_nc_put_varm_x`, `spectrum`, `specchk`, `estimate_spect_2D`.