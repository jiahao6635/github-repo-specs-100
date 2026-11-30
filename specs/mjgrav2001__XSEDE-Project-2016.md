# mjgrav2001/XSEDE-Project-2016 — Reimplementation Specification

- **Rank**: 32
- **Repository**: `mjgrav2001/XSEDE-Project-2016`
- **URL**: https://github.com/mjgrav2001/XSEDE-Project-2016
- **Commit / Snapshot**: `1e7edbebeeb7e4710c7ddfc187cd4608d62ffa3a` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

This repository implements the **QRing (`cntor`)** high-performance quantum transport simulation suite developed for XSEDE and TeraGrid clusters (2010–2016) under the MIT license (`LICENSE`, `README.md`). Its core scientific problem is computing electronic transmission spectra `T(E)`, site occupancies, and current-voltage (`I-V`) characteristics for closed carbon nanotube toroids (quantum rings) of both **armchair** `(n, n)` and **zigzag** `(n, 0)` chiralities, including static lattice equilibrium and phonon-displaced electron-phonon coupling regimes up to at least 12,000 atoms.

Key capabilities include toroidal atomic geometry generation and coordinate ingestion, distributed complex matrix assembly and inversion via PETSc with MUMPS sparse direct LU or Intel MKL dense and Hermitian solvers, two-level MPI process-group energy-sweep parallelism with per-rank multithreading, transmission output to `DETEfEoutput.txt`, adaptive 8-panel Newton-Cotes quadrature (`quanc8`) for `I-V` integration, and MOAB and LSF batch submission scripts across 1 to 128 cores.

Scope is strictly a headless MPI and batch scientific computing codebase. Interactive GUIs, network APIs, persistent databases, and dynamic container orchestration are explicitly out of scope.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans Fortran (`4,241,346` bytes across 136 files) for legacy coordinate generation and BLAS transport references, C++ (`3,246,106` bytes across 126 files) and C (239 files) for the MPI solver and geometry tools, GNU Make (30 makefiles), and Bash (319 scripts) for cluster job scheduling.

| Component | Version or Variant | Role and Integration | Grounded Source |
| :--- | :--- | :--- | :--- |
| C++ and C Compiler | PETSc-configured `${CLINKER}` | Compiles `cntor`, `test`, `ex1`; debug snapshots add `-O0 -g` or `-g` | `PETScCntor.armchair.020513/makefile` |
| Fortran Compiler | Fortran 77 and 90 (`FFLAGS`) | Compiles toroidal geometry generators and BLAS phonon baseline | `PETScCntor.zigzag-3.3-p2/fortran/cntor-current-b0-0d32-blas-5-5-2000-phonons.f` |
| PETSc | `3.3-p2` and `3.5` | Distributed complex `Mat` storage, LU solver driver, `PETSC_MAT_LIB` | `PETScCntor.armchair-3.3-p2/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/README.txt` |
| MUMPS | PETSc external solver package | Parallel sparse direct LU via `-pc_factor_mat_solver_package mumps` | `scripts/cntor_fsu_icntl.sh` |
| MPI Runtime | MPICH2 or cluster MPI | Process launch via `${MPIEXEC}`, `mpirun`, or `mpirun.lsf` | `scripts/cntor_pegasus.sh` |
| Intel MKL | Dense LAPACK and BLAS | Dense (`-d`) and Hermitian (`-z`) matrix solvers in PETSc 3.5 build | `electron-phonon-coupling-project/cntor-petsc3.5/README.txt` |
| CLI Option Parser | Long and short flag parser | Parses `-h [ --help ]` style options into `Parameters` via `applyCmdLine()` | `electron-phonon-coupling-project/cntor-petsc3.5/README.txt` |
| Batch Schedulers | MOAB (PBS) and Platform LSF | Job submission on FSU HPC (`#MOAB`) and Pegasus (`#BSUB`) | `scripts/cntor_fsu.sh`, `scripts/cntor_pegasus.sh` |

## 3. Architecture, Directory Layout, and Module Structure

The original repository maintains four parallel PETSc 3.3-era snapshot trees partitioned by nanotube chirality (`armchair` and `zigzag`) and release timestamp (`3.3-p2` and `020513`), alongside a PETSc 3.5 electron-phonon coupling tree, shared geometry tools, numerical utilities, and cluster submission scripts. A clean-room reimplementation should unify chirality and solver backends behind a single parameterized `cntor` binary while preserving full file-format and CLI compatibility.

| Subsystem | Representative Grounded Paths | Responsibility |
| :--- | :--- | :--- |
| Root Metadata | `README.md`, `LICENSE` | Project overview and MIT license |
| Armchair PETSc 3.3-p2 Solver | `PETScCntor.armchair-3.3-p2/cntor.cpp`, `PETScCntor.armchair-3.3-p2/classes.h`, `PETScCntor.armchair-3.3-p2/general.h`, `PETScCntor.armchair-3.3-p2/grid_jobs.h`, `PETScCntor.armchair-3.3-p2/integration.h`, `PETScCntor.armchair-3.3-p2/invert.h`, `PETScCntor.armchair-3.3-p2/other/invert2.h`, `PETScCntor.armchair-3.3-p2/makefile` | Primary armchair toroid MPI driver, data classes, parameter helpers, energy-grid job distribution, quadrature integration, and matrix inversion routines |
| Armchair 020513 Snapshot | `PETScCntor.armchair.020513/cntor.cpp`, `PETScCntor.armchair.020513/cntor-old.cpp`, `PETScCntor.armchair.020513/makefile` | Dated debug snapshot (`-O0 -g`, `-malloc_log`) mirroring armchair headers (`classes.h` through `invert.h`) |
| Zigzag PETSc 3.3-p2 & 020513 | `PETScCntor.zigzag-3.3-p2/cntor.cpp`, `PETScCntor.zigzag-3.3-p2/classes.h`, `PETScCntor.zigzag-3.3-p2/general.h`, `PETScCntor.zigzag-3.3-p2/grid_jobs.h`, `PETScCntor.zigzag-3.3-p2/makefile`, `PETScCntor.zigzag.020513/cntor.cpp`, `PETScCntor.zigzag.020513/makefile` | Zigzag toroid solver variants (`-g` in `020513`) with matching parallel runtime and benchmark directories |
| Legacy Solver Variants | `PETScCntor.armchair-3.3-p2/singlecore/cntor.cpp`, `PETScCntor.armchair-3.3-p2/old.multicore/cntor.cpp`, `PETScCntor.armchair-3.3-p2/old.armchair/cntor_dyna.cpp`, `PETScCntor.armchair-3.3-p2/armchair-pack/cntor.cpp`, `PETScCntor.armchair-3.3-p2/results/armchair_1010_12000/cntor.cpp`, `PETScCntor.zigzag-3.3-p2/old.zigzag/cntor_dyna.cpp`, `PETScCntor.zigzag-3.3-p2/zigzag-pack/cntor.cpp` | Single-core reference, fixed-memory and dynamic-memory historical builds, packed variants, and 12,000-atom `(10, 10)` production run source |
| PETSc 3.5 Electron-Phonon | `electron-phonon-coupling-project/cntor-petsc3.5/README.txt`, `electron-phonon-coupling-project/cntor-petsc3.5/armchair/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/armchair/reference/singlecore/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/zigzag/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/zigzag/zigzag-results/makefile` | Modernized CLI parameterization (`applyCmdLine()`, `ReadIVvalues()`), MPI groups (`-g`), threads (`-t`), MKL dense (`-d`), and Hermitian (`-z`) solvers |
| Coordinate Tools & Datasets | `data/readin-thetaphi-torus.cpp`, `data/readin-xyz-torus.cpp`, `data/readin-xyz-torus-alt.cpp`, `PETScCntor.armchair-3.3-p2/ARRAY_posr.dat`, `PETScCntor.armchair-3.3-p2/armchair coordinates/ARRAY_disr_all.dat`, `PETScCntor.zigzag-3.3-p2/zigzag coordinates/ARRAY_posr.dat`, `PETScCntor.zigzag-3.3-p2/10_0_zigzag_bending_57.1561GHz/ARRAY_disr_all.dat`, `PETScCntor.zigzag-3.3-p2/10_10_armchair_34.7281GHz/ARRAY_disr_all.dat` | Equilibrium toroid geometry (`ARRAY_posr.dat`), vibrational mode displacement tables (`ARRAY_disr_all.dat`), and toroidal-to-Cartesian readers |
| Fortran Generators & Baseline | `PETScCntor.armchair-3.3-p2/fortran/cntor-coordinates-armchair.f`, `PETScCntor.zigzag.020513/fortran/cntor-coordinates-armchair.f`, `PETScCntor.zigzag-3.3-p2/fortran/cntor-current-b0-0d32-blas-5-5-2000-phonons.f` | Armchair coordinate generator and standalone 2,000-atom `(5, 5)` BLAS phonon-current reference with magnetic field `b0` |
| Numerical Tools & Tests | `examples and tools/quanc8.cpp`, `examples and tools/test.cpp`, `examples and tools/MUMPSExample/makefile`, `examples and tools/PETSC Test FIles/makefile`, `examples and tools/cntor-chopped-071111/Debug/makefile` | Adaptive Newton-Cotes quadrature (`quanc8`), matrix solver tests, MUMPS and PETSc examples, and legacy Eclipse CDT build files |
| Batch Scripts & Benchmarks | `scripts/cntor_fsu.sh` to `scripts/cntor_pegasus_icntl_petsc.sh`, `test output/cntor_pegasus.sh`, `PETScCntor.armchair-3.3-p2/16/DETEfEoutput.txt` to `128`, `PETScCntor.zigzag-3.3-p2/4/DETEfEoutput.txt` to `128` | MOAB and LSF job templates and strong-scaling reference transmission logs across 4, 8, 16, 32, 64, and 128 cores |

## 4. Entry Points and Execution Flow

The repository exposes five operational entry points:

1. **Primary MPI Solver (`cntor`)**: Built from `cntor.cpp` (for example, `PETScCntor.armchair-3.3-p2/cntor.cpp` or `PETScCntor.zigzag-3.3-p2/cntor.cpp`) and linked against `${PETSC_MAT_LIB}`. Launched via `mpirun`, `mpirun.lsf`, `${MPIEXEC}`, or direct serial execution (`PETScCntor.armchair-3.3-p2/scripts/cntorS.sh`).
2. **Solver Verification Targets (`test`, `ex1`)**: Declared alongside `cntor.cpp` in `EXAMPLESC` across all `makefile` manifests (backed by `examples and tools/test.cpp`) and executed via `make runtest` and `make runex1`.
3. **Geometry Preprocessors**: Offline Fortran coordinate generator (`PETScCntor.armchair-3.3-p2/fortran/cntor-coordinates-armchair.f`) and C++ coordinate converters (`data/readin-thetaphi-torus.cpp`, `data/readin-xyz-torus.cpp`, `data/readin-xyz-torus-alt.cpp`) that produce or validate `ARRAY_posr.dat` and `ARRAY_disr_all.dat`.
4. **Fortran Reference Baseline**: Standalone serial BLAS transport simulation (`PETScCntor.zigzag-3.3-p2/fortran/cntor-current-b0-0d32-blas-5-5-2000-phonons.f`) serving as a physics cross-check for a 2,000-atom `(5, 5)` toroid under magnetic field `b0` and phonon displacements.
5. **HPC Batch Wrappers**: MOAB scripts (`scripts/cntor_fsu_icntl.sh`, `PETScCntor.armchair-3.3-p2/scripts/cntor_fsu_icntl_mumps.sh`) and LSF scripts (`scripts/cntor_pegasus_icntl.sh`, `PETScCntor.armchair-3.3-p2/scripts/cntor_pegasus_icntl_mumps.sh`) that bind node counts, walltimes, MPI launchers, and MUMPS workspace flags.

**End-to-End Execution Call Flow**:

1. **Runtime Initialization**: `main(argc, argv)` initializes MPI and PETSc (`PetscInitialize`), retrieves global `world_rank` and `world_size`, and passes PETSc and MUMPS flags to the PETSc options database.
2. **Configuration Resolution**: `applyCmdLine()` in `general.h` parses application flags (`-b`, `-s`, `-e`, `-n`, `-g`, `-t`, `-d`, `-z`, `-h`) over default `Parameters` and returns an immutable run configuration. If `-h` is present, rank `0` prints usage text and all ranks exit cleanly.
3. **Geometry & Displacement Loading**: Loads `n_atoms` equilibrium atomic positions from `ARRAY_posr.dat` and optional vibrational mode displacements from `ARRAY_disr_all.dat`, builds the nearest-neighbor bond graph, and establishes lead contact indices.
4. **Communicator Partitioning (`grid_jobs.h`)**: Splits `MPI_COMM_WORLD` into `num_groups` disjoint MPI sub-communicators of size `group_size`, assigning each subgroup a balanced slice of energy points `E_k` in `[begin_energy, end_energy]`.
5. **Parallel Matrix Assembly & Inversion (`invert.h`, `other/invert2.h`)**: For each assigned `E_k`, each subgroup assembles the `N x N` complex Green's function denominator matrix `A(E_k)`, solves for contact columns via PETSc distributed sparse LU (MUMPS) or MKL dense and Hermitian solvers (`n_threads` threads per rank), and evaluates transmission `T(E_k)` and occupancy weights.
6. **Aggregation & Output**: Subgroup leaders gather ordered `(E_k, DE, T(E_k), f(E_k))` records to rank `0` and write `DETEfEoutput.txt`.
7. **Post-Processing Integration (`general.h`, `integration.h`)**: `ReadIVvalues()` parses `DETEfEoutput.txt` into an array of `|T(E_k)|` moduli; adaptive `quanc8` quadrature (`examples and tools/quanc8.cpp`) integrates transmission weighted by lead Fermi-Dirac distributions to emit `I-V` curves and occupancies.
8. **Teardown**: Releases PETSc `Mat` and `KSP` objects and invokes `PetscFinalize`.

## 5. Core Data Models, Schemas, and State

The solver operates exclusively on in-memory scientific state and flat ASCII datasets. The observed `Parameters` entity (`electron-phonon-coupling-project/cntor-petsc3.5/README.txt`) and reimplementation domain models follow this contract:

```cpp
enum class Chirality { Armchair, Zigzag };

struct Parameters {
    double begin_energy;
    double energy_step;
    double end_energy;
    int n_atoms;
    int group_size;
    int n_threads;
    bool use_dense;
    bool use_hermitian;
    Chirality chirality;
    double magnetic_field_b0;
    double broadening_eta;
};

struct AtomSite {
    int id;
    double x, y, z;
    double dx, dy, dz;
};

struct TransmissionRow {
    double delta_e;
    double energy;
    double t_real;
    double t_imag;
    double t_modulus;
    double fermi_weight;
};
```

### Entities, Storage Contracts, and Invariants

| Entity or File | Backing Store | Schema and Semantics | Mandatory Invariants |
| :--- | :--- | :--- | :--- |
| `Parameters` | In-memory struct (`general.h`) | Returned by `applyCmdLine(defaults, argc, argv)` holding energy grid bounds, atom count, MPI group size, thread count, and solver switches | `energy_step > 0`; `end_energy >= begin_energy`; `n_atoms > 0`; `group_size >= 1`; `n_threads >= 1`; `group_size <= world_size` |
| `ARRAY_posr.dat` | ASCII coordinate table | One record per carbon atom containing site index and 3D Cartesian `(x, y, z)` coordinates (or toroidal angles `(theta, phi)` converted by `data/readin-thetaphi-torus.cpp`) | Exact row count `n_atoms`; finite IEEE-754 doubles; periodic closed toroid topology without duplicate coincident sites |
| `ARRAY_disr_all.dat` | ASCII phonon displacement table | Normal-mode atomic displacement vectors `(dx, dy, dz)` per atom for a specific vibrational mode (such as `10_0_zigzag_bending_57.1561GHz` or `10_10_armchair_34.7281GHz`) | Atom ordering matches `ARRAY_posr.dat`; optional when running static equilibrium transport |
| Lattice & Hamiltonian (`classes.h`) | CSR adjacency list & PETSc `Mat` | Sparse complex matrix `A(E) = (E + i*eta)*I - H - Sigma_L(E) - Sigma_R(E)` of dimension `n_atoms x n_atoms`; dense column-major buffer when `-d` is active | Each interior sp2 carbon site has coordination number `3`; hopping `t_ij` preserves Hermiticity `H_ji = conj(H_ij)` including Peierls phase for `b0` |
| MPI Group Topology (`grid_jobs.h`) | MPI communicators | Sub-communicator `group_comm`, `group_id = floor_div(world_rank, group_size)`, `local_rank = world_rank % group_size`, assigned index range `[k_start, k_end)` | Disjoint complete partition of energy points `0 .. M - 1`; deterministic ordering independent of `world_size` |
| `DETEfEoutput.txt` | Whitespace-delimited ASCII | Energy-ordered rows encoding energy step `DE`, energy `E`, transmission `T(E)` (complex components or scalar), and occupancy factor `f(E)`; read back by `ReadIVvalues()` | Monotonically ascending `E`; finite numeric fields; every energy point written exactly once |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, REST, or RPC service endpoints exist in this repository. External interfaces consist solely of POSIX command-line flags, PETSc and MUMPS solver options, flat-file input and output schemas, GNU Make targets, and HPC batch directives.

### Application CLI Flags (`cntor` PETSc 3.5 Generation)

Grounded in `electron-phonon-coupling-project/cntor-petsc3.5/README.txt` and parsed via `applyCmdLine()` in `general.h`:

| Short Flag | Long Flag | Value Type | Default Behavior | Semantics |
| :--- | :--- | :--- | :--- | :--- |
| `-h` | `--help` | Flag | Disabled | Print usage summary to stdout on rank `0` and exit with status `0` |
| `-b` | `--begin-energy` | `double` | Model default | Lower bound of energy sweep (eV) for occupancy and transmission |
| `-s` | `--energy-step` | `double` | Model default | Uniform step increment between consecutive energy points (eV) |
| `-e` | `--end-energy` | `double` | Model default | Upper bound of energy sweep (eV) |
| `-n` | `--n-atoms` | `int` | Geometry count | Total carbon atoms `N` in the toroid (for example, `2000` or `12000`) |
| `-g` | `--group-size` | `int` | `world_size` | Number of MPI ranks per sub-communicator inverting one `N x N` matrix |
| `-t` | `--n-threads` | `int` | `1` | Worker thread count per MPI rank (propagated to MKL and OpenMP) |
| `-d` | `--dense` | Flag | Disabled | Use Intel MKL dense LAPACK solver instead of PETSc sparse LU |
| `-z` | `--hermitian` | Flag | Disabled | Dispatch Hermitian-specialized factorization and inversion routines |

### PETSc, MUMPS, and Legacy Invocation Options

Grounded in `PETScCntor.armchair-3.3-p2/makefile`, `PETScCntor.armchair.020513/makefile`, `scripts/cntor_fsu_icntl.sh`, and `PETScCntor.armchair-3.3-p2/scripts/cntor_pegasus_icntl_mumps.sh`:

| Flag or Positional Token | Values Observed | Semantics |
| :--- | :--- | :--- |
| `-pc_type` | `lu` | Selects direct LU factorization preconditioner in PETSc |
| `-pc_factor_mat_solver_package` | `mumps` | Delegates sparse LU factorization to distributed MUMPS |
| `-mat_mumps_icntl_14` | `100`, `300`, `1000` | Percentage increase in estimated MUMPS working space (`ICNTL(14)`) for fill-in |
| `-start_in_debugger` | Flag | Attaches debugger to MPI ranks (`rundebug` make target) |
| `-malloc_log` | Flag | Logs PETSc dynamic allocations (`PETScCntor.armchair.020513/makefile`) |
| `-log_summary` | Flag | Prints PETSc timing, flop, and memory summary at finalization |
| `lu` | Legacy positional arg | Selects LU solver mode in early FSU and Pegasus scripts (`scripts/cntor_fsu.sh`) |

### File Schemas and Exit Status Codes

- **Inputs**: `ARRAY_posr.dat` (required equilibrium positions in working directory), `ARRAY_disr_all.dat` (optional phonon displacement vectors).
- **Outputs**: `DETEfEoutput.txt` (energy-resolved transmission and occupancy table), plus scheduler-routed `stdout.txt`, `stderr.txt`, and `output.txt`.
- **Exit Codes**: `0` on normal completion or `--help`; non-zero (`1` for invalid CLI arguments or missing geometry files; PETSc `PetscErrorCode` or `MPI_Abort` non-zero code on factorization singularity, MUMPS workspace failure, or allocation error).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Parameter Resolution and Validation (`applyCmdLine`)

`applyCmdLine()` accepts a baseline `Parameters` struct with compile-time defaults, overrides fields specified on the command line, strips application flags or ignores PETSc-prefixed options so `PetscInitialize` processes solver flags cleanly, and validates all numeric invariants before allocating matrices. Integer grid count is computed deterministically as `M = floor((end_energy - begin_energy) * inv_step + 0.5) + 1` to eliminate floating-point drift across MPI ranks.

### 7.2 Toroid Geometry, Phonon Perturbation, and Tight-Binding Assembly

1. **Coordinate Ingestion**: Reads `ARRAY_posr.dat`. When coordinates are supplied in toroidal angles `(theta, phi)` (`data/readin-thetaphi-torus.cpp`), maps each site to Cartesian coordinates using torus major radius `R` and tube radius `r`: `x = (R + r * cos(theta)) * cos(phi)`, `y = (R + r * cos(theta)) * sin(phi)`, `z = r * sin(theta)`.
2. **Phonon Displacement**: If `ARRAY_disr_all.dat` is active, updates each atom's instantaneous position `r_i' = r_i + alpha * d_i` for mode amplitude `alpha`.
3. **Tight-Binding Hamiltonian (`H`)**: Identifies nearest-neighbor carbon pairs within bond cutoff `r_c` (around `1.65` Angstroms for equilibrium C-C bond `a_cc = 1.42` Angstroms). Evaluates distance-modulated hopping `t_ij = t_0 * exp(-beta * (dist_ij - a_cc) * inv_acc)` and applies the Peierls magnetic phase `exp(i * phi_ij(b0))` when magnetic field `b0` is non-zero.
4. **Lead Self-Energies (`Sigma_L`, `Sigma_R`)**: Couples designated left and right ring contact atoms to semi-infinite metallic leads via retarded self-energy blocks `Sigma_L(E)` and `Sigma_R(E)` with broadening matrices `Gamma_L = i * (Sigma_L - Sigma_L^dagger)` and `Gamma_R = i * (Sigma_R - Sigma_R^dagger)`.

### 7.3 Two-Level MPI Group Scheduling and Matrix Inversion

`MPI_COMM_WORLD` (`P` ranks) is partitioned into `G = floor_div(P, group_size)` subgroups via `MPI_Comm_split`. Any remainder ranks (`world_rank >= G * group_size`) idle until finalization. Energy indices `0 .. M - 1` are distributed across groups in contiguous or round-robin blocks. Within each subgroup:

- **PETSc Sparse MUMPS Path (default)**: Constructs a distributed `MATAIJ` (or `MATMPIAIJ`) complex matrix `A(E_k)` on `group_comm`, preallocating exact row non-zero counts (`<= 4` per interior site plus contact couplings). Factorizes `A(E_k)` via PETSc LU (`KSPPREONLY` with `PCLU` and MUMPS package) and solves `A(E_k) * X = B_R` for right-contact unit vectors `B_R` to extract the retarded Green's function subblock `G_LR(E_k)` without materializing the full `N x N` dense inverse.
- **Intel MKL Dense Path (`-d`)**: Sets `mkl_set_num_threads(n_threads)` and materializes `A(E_k)` in dense complex memory, calling LAPACK `zgetrf` and `zgetrs` (or Hermitian `zhetrf` and `zhetrs` when `-z` is enabled and `A(E_k)` satisfies Hermitian symmetry).
- **Transmission Calculation**: Evaluates Landauer-Büttiker transmission `T(E_k) = Tr[Gamma_L(E_k) * G_LR(E_k) * Gamma_R(E_k) * G_LR(E_k)^dagger]`.

### 7.4 `ReadIVvalues()` and Adaptive `quanc8` Quadrature

After `DETEfEoutput.txt` is written, `ReadIVvalues()` in `general.h` streams each record and stores `|T(E_k)|` into a dense vector. To compute bias-dependent current `I(V)` and occupancies, `integration.h` invokes the adaptive 8-panel Newton-Cotes quadrature algorithm (`examples and tools/quanc8.cpp`). On each subinterval `[a, b]`, `quanc8` compares the 4-panel and 8-panel Newton-Cotes estimates using Richardson extrapolation; if the error exceeds `max(abserr, relerr * abs(area))`, the interval is bisected recursively up to a bounded stack depth (`levmax = 30`), integrating `|T(E)| * (f_L(E, V) - f_R(E, V))` with interpolated `|T(E)|`.

```text
function run_cntor(argc, argv):
    PetscInitialize(argc, argv)
    params = applyCmdLine(default_parameters(), argc, argv)
    atoms  = load_geometry("ARRAY_posr.dat", optional "ARRAY_disr_all.dat")
    graph  = build_toroid_bonds(atoms, params.chirality, params.magnetic_field_b0)
    (group_comm, group_id, local_rank, num_groups) = split_mpi_groups(params.group_size)
    if group_id < num_groups:
        energies = slice_energy_grid(params, group_id, num_groups)
        for E in energies:
            if params.use_dense:
                G_LR = invert_mkl_dense(graph, E, params.use_hermitian, params.n_threads)
            else:
                G_LR = invert_petsc_mumps(group_comm, graph, E)
            if local_rank == 0:
                T_val = fisher_lee_transmission(graph, G_LR, E)
                local_results.append(TransmissionRow(params.energy_step, E, T_val))
    all_rows = gather_and_sort_by_energy(local_results, root = 0)
    if world_rank == 0:
        write_detefe_file("DETEfEoutput.txt", all_rows)
        t_moduli = ReadIVvalues("DETEfEoutput.txt")
        iv_curve = integrate_quanc8(t_moduli, params)
    PetscFinalize()
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Variable | Scope | Usage and Required Values |
| :--- | :--- | :--- |
| `PETSC_DIR` | Build time | Root PETSc installation providing `variables`, `rules`, and `test` under its `conf` directory |
| `PETSC_ARCH` | Build time | PETSc build configuration compiled with complex scalar support and MUMPS |
| `CLINKER`, `PETSC_MAT_LIB`, `MPIEXEC`, `RM` | Build & test | Populated by PETSc makefile rules for compilation, linking, and `make run*` targets |
| `PBS_O_WORKDIR`, `PBS_JOBID` | MOAB runtime | Working directory and unique job identifier used by FSU scripts (`scripts/cntor_fsu_icntl.sh`) |
| `OMP_NUM_THREADS`, `MKL_NUM_THREADS` | Hybrid runtime | Must align with `-t` (`--n-threads`) to prevent thread oversubscription on multi-rank nodes |

### Error Taxonomy, Edge Cases, and Known Script Defects

- **MUMPS Workspace Exhaustion**: Large toroids incur substantial LU fill-in, causing MUMPS `INFOG(1) = -8` or `-9` failures. The codebase escalates `-mat_mumps_icntl_14` from `100` (2 to 8 ranks in `PETScCntor.armchair-3.3-p2/makefile`) to `300` (32-node benchmarks in `scripts/cntor_fsu_icntl.sh`) to `1000` (64-core 12,000-atom armchair runs in `PETScCntor.armchair-3.3-p2/scripts/cntor_pegasus_icntl_mumps.sh`). Reimplementations should surface MUMPS `INFOG(1)` diagnostics explicitly and advise increasing `ICNTL(14)`.
- **Non-Divisible MPI Group Sizes**: If `world_size % group_size != 0`, log a warning on rank `0` and exclude trailing ranks from `group_comm` rather than deadlocking collective `MatAssemblyEnd` calls.
- **Hermitian Flag Guard (`-z`)**: Full open-system Green's function matrices with dissipative lead self-energies `Sigma_L` and `Sigma_R` are non-Hermitian; enabling `-z` must validate matrix Hermiticity (`max|A - A^dagger| < tol`) or restrict `-z` to closed-ring or decoupled Hermitian substeps.
- **Near-Singular Energy Poles**: Enforce positive imaginary broadening `eta > 0` whenever lead self-energy vanishes so LU pivots remain bounded.
- **Defects in Original Batch Scripts to Correct**:
  1. `PETScCntor.armchair-3.3-p2/scripts/cntor.sh`, `PETScCntor.armchair-3.3-p2/scripts/cntor_fsu_mumps.sh`, and `PETScCntor.armchair-3.3-p2/scripts/cntor_fsuhpc.sh` execute `-log_summary 2>&1 | output.txt`, piping output to a non-executable filename instead of redirecting with `> output.txt 2>&1`.
  2. `PETScCntor.armchair-3.3-p2/scripts/cntor_fsu_ptile.sh` places LSF syntax (`#MOAB -R "span[ptile=8]"`) inside a MOAB header; replace with native MOAB `ppn=8` node specifications.
  3. Pegasus scripts (`scripts/cntor_pegasus_icntl.sh`, `scripts/cntor_pegasus_icntl_mumps.sh`, `scripts/cntor_pegasus_icntl_petsc.sh`) hardcode user-specific output paths (`mjack`); parameterize log destinations via environment variables.

### Deployment Profiles

- **MOAB (FSU HPC)**: Submits 1, 2, 32, or 64 nodes (`walltime` from `120:00` minutes to `16:00:00` hours), changes into `$PBS_O_WORKDIR`, and launches `mpirun`.
- **Platform LSF (Pegasus)**: Uses `#BSUB -a mpich2`, `-q small` (1 to 64 cores, up to `24:00`) or `-q medium` (64 cores, `16:00`), optional `-R "span[ptile=8]"`, and `mpirun.lsf`.
- **Single-Core Serial**: Executes `cntor > output.txt 2>&1` without an MPI launcher (`PETScCntor.armchair-3.3-p2/scripts/cntorS.sh`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

Configure `PETSC_DIR` and `PETSC_ARCH` for a complex-scalar PETSc installation built with MUMPS, then invoke the makefile targets from the chosen variant directory (such as `PETScCntor.armchair-3.3-p2/makefile` or `PETScCntor.zigzag-3.3-p2/makefile`):

```bash
export PETSC_DIR=$HOME/petsc-3.3-p2
export PETSC_ARCH=arch-linux2-c-complex-mumps

make cntor
make test
make ex1

make runtest
make runex1
make runcntor
make runarmchair
make runzigzag
make rundebug

mpirun -n 8 cntor -b -2.0 -s 0.01 -e 2.0 -n 2000 -g 2 -t 4 -pc_type lu -pc_factor_mat_solver_package mumps -mat_mumps_icntl_14 300
mpirun -n 4 cntor -b -2.0 -s 0.01 -e 2.0 -n 2000 -g 1 -t 8 -d -z
```

Note: When invoking `cntor` directly via `mpirun` instead of `make runcntor`, ensure the build directory is on `PATH` or pass the binary path from the current working directory.

### Ordered Reimplementation Roadmap

1. **CLI and `Parameters` Layer**: Implement `Parameters` and `applyCmdLine()` in `general.h` supporting all nine PETSc 3.5 flags while forwarding unrecognized PETSc and MUMPS flags intact.
2. **Geometry Pipeline**: Implement toroidal coordinate generation (`cntor-coordinates-armchair.f` parity for armchair and zigzag chiralities) plus `ARRAY_posr.dat` and `ARRAY_disr_all.dat` readers matching `data/readin-thetaphi-torus.cpp` and `data/readin-xyz-torus.cpp`.
3. **Hamiltonian and Lead Coupling**: Implement `classes.h` bond detection, distance-modulated tight-binding hopping, magnetic Peierls phase `b0`, and left and right lead self-energies.
4. **Two-Level MPI Group Scheduler**: Implement `grid_jobs.h` sub-communicator splitting (`-g`) and balanced energy-point partitioning.
5. **Dual Matrix Inversion Backends**: Implement `invert.h` with both PETSc distributed sparse LU (MUMPS + `ICNTL(14)`) and Intel MKL dense (`-d`) and Hermitian (`-z`) paths respecting `-t`.
6. **Transmission I-O and Quadrature**: Implement `DETEfEoutput.txt` serialization, `ReadIVvalues()` parsing, and adaptive `quanc8` integration (`integration.h`, `examples and tools/quanc8.cpp`).
7. **Verification and Cluster Packaging**: Validate numerical invariance of `DETEfEoutput.txt` across `1`, `4`, `8`, `16`, `32`, `64`, and `128` ranks against single-core runs and the 2,000-atom `(5, 5)` Fortran baseline, and supply corrected MOAB and LSF batch templates.

### Grounded Source Provenance

- **Documentation Inspected**: `README.md`, `electron-phonon-coupling-project/cntor-petsc3.5/README.txt`.
- **Manifests Inspected**: `PETScCntor.armchair-3.3-p2/makefile`, `PETScCntor.armchair.020513/makefile`, `PETScCntor.zigzag-3.3-p2/makefile`, `PETScCntor.zigzag.020513/makefile`, `PETScCntor.armchair-3.3-p2/old.multicore/makefile`, `PETScCntor.armchair-3.3-p2/singlecore/makefile`, `PETScCntor.armchair.020513/old.multicore/makefile`, `PETScCntor.armchair.020513/singlecore/makefile`.
- **Batch Scripts Inspected**: `scripts/cntor_fsu.sh`, `scripts/cntor_fsu_icntl.sh`, `scripts/cntor_fsu_icntl_mumps.sh`, `scripts/cntor_fsu_icntl_petsc.sh`, `scripts/cntor_pegasus.sh`, `scripts/cntor_pegasus_icntl.sh`, `scripts/cntor_pegasus_icntl_mumps.sh`, `scripts/cntor_pegasus_icntl_petsc.sh`, `PETScCntor.armchair-3.3-p2/scripts/cntor.sh` through `PETScCntor.armchair-3.3-p2/scripts/cntor_pegasus_single.sh`, and `PETScCntor.armchair.020513/scripts/cntor.sh` through `PETScCntor.armchair.020513/scripts/cntor_fsuhpc.sh`.
- **Structural Repository Paths Referenced**: `LICENSE`, `PETScCntor.armchair-3.3-p2/cntor.cpp`, `PETScCntor.armchair-3.3-p2/classes.h`, `PETScCntor.armchair-3.3-p2/general.h`, `PETScCntor.armchair-3.3-p2/grid_jobs.h`, `PETScCntor.armchair-3.3-p2/integration.h`, `PETScCntor.armchair-3.3-p2/invert.h`, `PETScCntor.armchair-3.3-p2/other/invert2.h`, `PETScCntor.armchair-3.3-p2/ARRAY_posr.dat`, `PETScCntor.armchair-3.3-p2/armchair coordinates/ARRAY_disr_all.dat`, `PETScCntor.armchair-3.3-p2/fortran/cntor-coordinates-armchair.f`, `PETScCntor.armchair-3.3-p2/results/armchair_1010_12000/cntor.cpp`, `PETScCntor.armchair-3.3-p2/singlecore/cntor.cpp`, `PETScCntor.armchair-3.3-p2/old.multicore/cntor.cpp`, `PETScCntor.armchair-3.3-p2/old.armchair/cntor_dyna.cpp`, `PETScCntor.armchair-3.3-p2/armchair-pack/cntor.cpp`, `PETScCntor.armchair-3.3-p2/16/DETEfEoutput.txt`, `PETScCntor.armchair-3.3-p2/128/DETEfEoutput.txt`, `PETScCntor.armchair.020513/cntor.cpp`, `PETScCntor.armchair.020513/cntor-old.cpp`, `PETScCntor.zigzag-3.3-p2/cntor.cpp`, `PETScCntor.zigzag-3.3-p2/classes.h`, `PETScCntor.zigzag-3.3-p2/general.h`, `PETScCntor.zigzag-3.3-p2/grid_jobs.h`, `PETScCntor.zigzag-3.3-p2/zigzag coordinates/ARRAY_posr.dat`, `PETScCntor.zigzag-3.3-p2/10_0_zigzag_bending_57.1561GHz/ARRAY_disr_all.dat`, `PETScCntor.zigzag-3.3-p2/10_10_armchair_34.7281GHz/ARRAY_disr_all.dat`, `PETScCntor.zigzag-3.3-p2/fortran/cntor-current-b0-0d32-blas-5-5-2000-phonons.f`, `PETScCntor.zigzag-3.3-p2/old.zigzag/cntor_dyna.cpp`, `PETScCntor.zigzag-3.3-p2/zigzag-pack/cntor.cpp`, `PETScCntor.zigzag-3.3-p2/4/DETEfEoutput.txt`, `PETScCntor.zigzag-3.3-p2/128/DETEfEoutput.txt`, `PETScCntor.zigzag.020513/cntor.cpp`, `PETScCntor.zigzag.020513/fortran/cntor-coordinates-armchair.f`, `electron-phonon-coupling-project/cntor-petsc3.5/armchair/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/armchair/reference/singlecore/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/zigzag/makefile`, `electron-phonon-coupling-project/cntor-petsc3.5/zigzag/zigzag-results/makefile`, `data/readin-thetaphi-torus.cpp`, `data/readin-xyz-torus.cpp`, `data/readin-xyz-torus-alt.cpp`, `examples and tools/quanc8.cpp`, `examples and tools/test.cpp`, `examples and tools/MUMPSExample/makefile`, `examples and tools/PETSC Test FIles/makefile`, `examples and tools/cntor-chopped-071111/Debug/makefile`, and `test output/cntor_pegasus.sh`.
- **Observed Symbols and Identifiers**: `Parameters`, `applyCmdLine()`, `ReadIVvalues()`, Make variables (`CFLAGS`, `FFLAGS`, `CPPFLAGS`, `FPPFLAGS`, `LOCDIR`, `EXAMPLESC`, `EXAMPLESF`, `MANSEC`, `PETSC_DIR`, `CLINKER`, `PETSC_MAT_LIB`, `RM`, `MPIEXEC`), Make targets (`cntor`, `test`, `ex1`, `chkopts`, `runcntor`, `rundebug`, `runarmchair`, `runzigzag`, `runtest`, `runex1`), and documented CLI and PETSc options listed in Section 6.