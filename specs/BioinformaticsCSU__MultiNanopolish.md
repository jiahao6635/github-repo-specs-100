# BioinformaticsCSU/MultiNanopolish — Reimplementation Specification

- **Rank**: 37
- **Repository**: `BioinformaticsCSU/MultiNanopolish`
- **URL**: https://github.com/BioinformaticsCSU/MultiNanopolish
- **Commit / Snapshot**: `838dc626dce29d9c4cf78e2c09e23594a74c7bfe` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`MultiNanopolish` is an MIT-licensed, performance-accelerated C and C++ reimplementation of the `nanopolish` toolkit (`https://github.com/jts/nanopolish`) for signal-level analysis of Oxford Nanopore Technologies (ONT) sequencing data. Basecalled ONT long reads exhibit systematic homopolymer and substitution errors that sequence-only consensus algorithms fail to resolve; `MultiNanopolish` re-evaluates candidate genomic hypotheses directly against raw ionic current events stored in HDF5-backed FAST5 archives.

**Core Capabilities**:
- **Signal Indexing (`index`)**: Links basecalled FASTA or FASTQ reads to raw FAST5 signal files, accelerated by Albacore sequencing summary tables.
- **Draft Consensus Polishing (`variants --consensus` and `vcf2fasta`)**: Computes improved consensus sequences across megabase draft assemblies (commonly partitioned into 50 kbp windows) and merges VCF patches into polished FASTA contigs.
- **Variant Calling (`variants`)**: Detects SNPs and indels relative to a reference genome using signal-level likelihood models.
- **Base Modification Calling (`call-methylation`)**: Predicts methylated genomic bases (5-mC CpG) from raw electrical signal shifts.
- **Event Alignment (`eventalign`)**: Aligns raw signal-level events to reference k-mers.
- **Acceleration Architecture**: Replaces redundant iterative likelihood recalculation with a delta-aware iterative calculation strategy and introduces an independent computing unit (`GroupTask`) dispatched across a multi-threaded worker pool.

**Scope and Non-Goals**: Local batch CLI genomic analysis tool and self-contained native dependency build (`README.md`, `Makefile`, `CMakeLists.txt`). Explicitly out of scope are network HTTP or RPC daemons, interactive GUIs, relational databases, upstream ONT basecalling (such as Albacore), and primary read mapping (performed upstream by BWA or minimap2).

## 2. Tech Stack, Runtime, and Dependencies

`MultiNanopolish` compiles into a single native `nanopolish` executable plus vendored C, C++, and Python support libraries (total repository composition: 1,331 C files, 790 C++ files, 179 Fortran files, 127 CMake files, 50 Bash scripts, 45 Makefiles, 15 Python files, 4 Perl scripts, and `Dockerfile`).

- **Compiler Standards**: C++11 minimum required by `README.md` (developed with `gcc-4.8` for GNU Make builds); `CMakeLists.txt` requires CMake >= 3.5 and configures `CMAKE_CXX_STANDARD 14`.
- **Thread-Safety Requirement**: `libhdf5` MUST be built with `--enable-threadsafe` so concurrent `GroupTask` workers can safely access FAST5 datasets.
- **Dependency Overrides**: By default, `Makefile` builds vendored dependencies automatically; system-wide libraries can be substituted via `HDF5=noinstall`, `EIGEN=noinstall`, `HTS=noinstall`, and `MINIMAP2=noinstall`.

| Dependency | Version or Revision | Role in System | Override Flag | Grounded Manifests and Docs |
| :--- | :--- | :--- | :--- | :--- |
| `libhdf5` | `1.8.14` (`--enable-threadsafe`) | Thread-safe HDF5 binary container layer backing FAST5 signal reads | `HDF5=noinstall` | `hdf5-1.8.14/CMakeLists.txt`, `hdf5-1.8.14/Makefile`, `hdf5-1.8.14/README.txt` |
| `eigen` | `3.2.5` | Header-only C++ template library for dense and sparse linear algebra | `EIGEN=noinstall` | `eigen/CMakeLists.txt`, `eigen/Eigen/CMakeLists.txt`, `eigen/doc/Overview.dox` |
| `htslib` | `1.4` | C library for SAM, BAM, CRAM, BGZF, FASTA index, Tabix, VCF, BCF, and thread pools | `HTS=noinstall` | `htslib/Makefile`, `htslib/README`, `htslib/README.md` |
| `minimap2` | `d2de282` | Long-read sequence alignment engine linked into native builds | `MINIMAP2=noinstall` | `README.md` |
| `fast5` | Bundled C++ and Python | HDF5-to-ONT FAST5 reader, event extractor, bit-packer, and Huffman codecs | Vendored | `fast5/README.org`, `fast5/src/Makefile`, `fast5/python/Makefile`, `fast5/python/setup.py` |
| Python 3 + Sphinx | Runtime auxiliary | Helper scripts for range generation, methylation frequency, model conversion, and docs | Optional | `docs/Makefile`, `fast5/python/setup.py`, `README.md` |

## 3. Architecture, Directory Layout, and Module Structure

The system follows a four-layer native architecture:
1. **CLI Dispatch and Workflow Layer**: Top-level `nanopolish` executable (`Makefile`, `CMakeLists.txt`) exposing Nanopolish-compatible subcommands, packaged with containerization (`Dockerfile`), Sphinx manuals (`docs/Makefile`), and Python and Perl workflow helpers referenced in `CMakeLists.txt` (region windowing, consensus merging, methylation frequency aggregation, ONT pore-model import and header generation, and poly(A) emission re-estimation).
2. **Signal Analysis and Parallel Compute Engine**: Declared as part of `project(nanopolish)` in `CMakeLists.txt`, combining alignment database, anchoring, and event-alignment modules; pore-model management and compiled-in R9 (250 bps) and R9.4 (450 bps DNA, 70 bps direct RNA U-to-T) 5-mer and 6-mer emission tables (template, complement pop1, complement pop2, nucleotide, CpG, Dam, and Dcm); profile HMM scoring; CUDA kernel support; common algorithm and filesystem utilities; scrappie signal processing; and the `GroupTask` thread-pool scheduler (`README.md`).
3. **Bioinformatics and Binary Storage Layer**: Vendored `htslib` for indexed genomic sequence and alignment reading (including CRAM rANS codecs, BGZF, and remote `hfile` drivers for S3, GCS, and libcurl cataloged in `CMakeLists.txt`), `fast5` for ONT HDF5 schema traversal and compression tools, and thread-safe `hdf5-1.8.14` exposed through installed public C headers (`include/H5ACpublic.h` through `include/H5Zpublic.h`).
4. **Numerical Linear Algebra Layer**: Vendored `eigen` templates (`eigen/Eigen/CMakeLists.txt`, `eigen/blas/CMakeLists.txt`, `eigen/lapack/CMakeLists.txt`, `eigen/unsupported/CMakeLists.txt`) supporting pore-model calibration and numerical hygiene (`eigen/test/special_numbers.cpp`).

| Subsystem | Grounded Paths | Primary Responsibilities |
| :--- | :--- | :--- |
| Top-Level Build & Container | `Makefile`, `CMakeLists.txt`, `Dockerfile`, `README.md` | Primary build rules, C++14 target definition for `nanopolish`, dependency toggles, and Docker packaging |
| User Documentation | `docs/Makefile`, `docs/source/index.rst`, `docs/source/installation.rst`, `docs/source/manual.rst`, `docs/source/debug.rst`, `docs/source/quickstart_consensus.rst`, `docs/source/quickstart_call_methylation.rst`, `docs/source/quickstart_eventalign.rst` | Sphinx manual, installation reference, debugging guide, and end-to-end consensus, methylation, and eventalign quickstarts |
| FAST5 ONT Signal Layer | `fast5/README.org`, `fast5/src/Makefile`, `fast5/python/Makefile`, `fast5/python/setup.py`, `fast5/.travis.yml` | C++ headers and CLI inspection tools (`f5ls`, `f5pack`, `f5dump`, `hdf5-mod`) plus Cython Python wrapper over HDF5 |
| HTSlib Genomic Formats | `htslib/Makefile`, `htslib/README`, `htslib/README.md`, `htslib/.travis.yml` | SAM, BAM, CRAM, BGZF, FASTA index, Tabix, VCF, BCF, and POSIX thread-pool C implementation |
| HDF5 Storage Engine | `hdf5-1.8.14/CMakeLists.txt`, `hdf5-1.8.14/Makefile`, `hdf5-1.8.14/README.txt`, `hdf5-1.8.14/c++/CMakeLists.txt`, `hdf5-1.8.14/c++/Makefile`, `hdf5-1.8.14/examples/CMakeLists.txt`, `hdf5-1.8.14/examples/README`, `share/hdf5_examples/README` | Thread-safe hierarchical binary storage engine, C++ bindings, and usage examples |
| HDF5 Public File, Object & Type Headers | `include/H5ACpublic.h`, `include/H5Apublic.h`, `include/H5Cpublic.h`, `include/H5Dpublic.h`, `include/H5Fpublic.h`, `include/H5Gpublic.h`, `include/H5Ipublic.h`, `include/H5Lpublic.h`, `include/H5Opublic.h`, `include/H5Rpublic.h`, `include/H5Spublic.h`, `include/H5Tpublic.h` | Core HDF5 C APIs for identifiers, files, metadata cache, groups, links, objects, attributes, datasets, dataspaces, datatypes, and references |
| HDF5 Public VFD, Filter, Error & High-Level Headers | `include/H5DOpublic.h`, `include/H5DSpublic.h`, `include/H5Epubgen.h`, `include/H5Epublic.h`, `include/H5FDcore.h`, `include/H5FDdirect.h`, `include/H5FDfamily.h`, `include/H5FDlog.h`, `include/H5FDmpi.h`, `include/H5FDmpio.h`, `include/H5FDmulti.h`, `include/H5FDpublic.h`, `include/H5FDsec2.h`, `include/H5FDstdio.h`, `include/H5IMpublic.h`, `include/H5LTpublic.h`, `include/H5MMpublic.h`, `include/H5PLextern.h`, `include/H5PTpublic.h`, `include/H5Ppublic.h`, `include/H5TBpublic.h`, `include/H5Zpublic.h` | Virtual file drivers (sec2, stdio, core, direct, family, log, multi, MPI-IO), filters, plugins, property lists, error stack, memory allocators, direct chunk writes, and high-level table, packet table, image, and dimension-scale APIs |
| Eigen Numerical Suite | `eigen/CMakeLists.txt`, `eigen/Eigen/CMakeLists.txt`, `eigen/blas/CMakeLists.txt`, `eigen/blas/README.txt`, `eigen/lapack/CMakeLists.txt`, `eigen/bench/README.txt`, `eigen/demos/CMakeLists.txt`, `eigen/doc/CMakeLists.txt`, `eigen/doc/Overview.dox`, `eigen/failtest/CMakeLists.txt`, `eigen/scripts/CMakeLists.txt`, `eigen/test/CMakeLists.txt`, `eigen/test/special_numbers.cpp`, `eigen/unsupported/CMakeLists.txt`, `eigen/unsupported/README.txt`, `eigen/unsupported/doc/Overview.dox` | Matrix and array templates, BLAS and LAPACK wrappers, unsupported extensions, documentation, and special floating-point test suites |

## 4. Entry Points and Execution Flow

**Primary Entry Point**: The compiled `nanopolish` CLI binary (`Makefile`, `CMakeLists.txt`, containerized in `Dockerfile`), which dispatches subcommand handlers by `argv[1]`.

**Secondary Utility and Test Entry Points**:
- `fast5` native inspection binaries (`fast5/src/Makefile`) and Python module entry point (`fast5/python/setup.py`, `fast5/python/Makefile`, tested in `fast5/.travis.yml`).
- `htslib` test and utility targets (`htslib/Makefile`, `htslib/.travis.yml`).
- `eigen` special floating-point test driver `test_special_numbers` in `eigen/test/special_numbers.cpp`, exercising `special_numbers<float>` and `special_numbers<double>`.

**End-to-End Pipeline Execution Flow** (`README.md`, `docs/source/quickstart_consensus.rst`, `docs/source/quickstart_call_methylation.rst`, `docs/source/quickstart_eventalign.rst`):
1. **Signal Indexing (`nanopolish index`)**: Reads basecalled FASTA or FASTQ records and maps each read identifier to its raw FAST5 file path. When `-s` (single Albacore summary) or `-f` (list of summary files) is supplied, paths are resolved in O(1) dictionary lookups without opening every FAST5 container; otherwise, recursive directory scanning opens each HDF5 file individually via `fast5`.
2. **External Read Alignment**: Upstream aligners (such as `bwa mem -x ont2d` followed by `samtools sort` and `samtools index`) generate a coordinate-sorted, indexed BAM file aligning basecalled reads to the draft or reference genome.
3. **Windowed Data Ingestion**: For a target genomic window `-w` (typically 50 kbp blocks generated externally and scheduled via GNU `parallel`), `nanopolish` loads the reference substring via `htslib` `faidx`, fetches overlapping BAM alignments, resolves each read's FAST5 path from the index, reads raw current events through thread-safe HDF5 handles (`hid_t`), and calibrates per-read pore-model scaling.
4. **`GroupTask` Parallel Evaluation**: Candidate loci (SNPs, indels, or CpG methylation sites) are partitioned into independent `GroupTask` work units and pushed to a fixed-size worker thread pool (`-t`). Each worker executes the redundancy-reduced iterative profile HMM likelihood engine over its isolated read and candidate subset.
5. **Deterministic Aggregation & Consensus Merge**: Completed `GroupTask` results are reordered by genomic coordinate and written as VCF (`variants`), methylation TSV (`call-methylation`), or event-alignment TSV (`eventalign`). In consensus workflows, `nanopolish vcf2fasta` applies all per-window VCF files back onto the draft FASTA to output the polished genome.

## 5. Core Data Models, Schemas, and State

### 5.1 MultiNanopolish Signal-Analysis Domain Entities

| Entity | Core Fields | Invariants and Lifecycle |
| :--- | :--- | :--- |
| `ReadIndexEntry` | `read_id: string`, `fast5_path: string`, `read_seq_offset: uint64`, `summary_channel: optional<int>` | Unique key per `read_id`; immutable once constructed by `nanopolish index`; queried read-only by worker threads |
| `PoreModel` | `chemistry: enum{R9_250, R94_450, R94_70_RNA}`, `k: uint8 (5 or 6)`, `strand: enum{TEMPLATE, COMP_POP1, COMP_POP2}`, `alphabet: enum{NUCLEOTIDE, CPG, DAM, DCM}`, `emissions: array[4^k or 5^k]` of `(level_mean, level_stdv, sd_mean, sd_stdv)` | Loaded from built-in compiled tables (`CMakeLists.txt`); strictly read-only after initialization; per-read affine parameters `(shift, scale, drift, var)` stored outside shared model |
| `AlignedReadSignal` | `read_id: string`, `ref_start: int32`, `ref_end: int32`, `is_reverse: bool`, `cigar_ops: vector`, `events: vector<(mean, stdv, length)>`, `anchors: vector<(ref_pos, event_idx)>` | Bounded to the active genomic window `-w`; raw events loaded via `fast5` and validated for finite floating-point metrics |
| `VariantCandidate` | `contig: string`, `ref_pos: int32`, `ref_allele: string`, `alt_allele: string`, `allele_freq: double`, `support_depth: uint32` | Admitted only when `allele_freq >= min_candidate_frequency`; clustered into non-overlapping local windows separated by invariant flank bases |
| `GroupTask` | `task_id: uint64`, `contig: string`, `window_start: int32`, `window_end: int32`, `candidates: vector<VariantCandidate>`, `read_slices: vector<ReadSliceRef>`, `base_scores: vector<double>`, `result: TaskOutput` | Completely independent computing unit (`README.md`); owns isolated scratch DP matrices; shares zero mutable state with sibling tasks; output order fixed by `task_id` |

### 5.2 Grounded HDF5 Public Storage Type System (`include/H5*.h`)

The FAST5 layer relies on the thread-safe HDF5 1.8.14 C runtime types declared across `include/H5Ipublic.h`, `include/H5Fpublic.h`, `include/H5ACpublic.h`, `include/H5Cpublic.h`, `include/H5Gpublic.h`, `include/H5Lpublic.h`, `include/H5Opublic.h`, `include/H5Dpublic.h`, `include/H5Spublic.h`, `include/H5Tpublic.h`, `include/H5Apublic.h`, `include/H5Rpublic.h`, `include/H5Ppublic.h`, `include/H5Zpublic.h`, `include/H5FDpublic.h`, `include/H5FDmpi.h`, `include/H5PLextern.h`, `include/H5LTpublic.h`, and `include/H5Epublic.h`:

```c
typedef int hid_t;
typedef haddr_t hobj_ref_t;
typedef int H5Z_filter_t;
typedef uint32_t H5O_msg_crt_idx_t;
typedef hid_t H5E_major_t;
typedef hid_t H5E_minor_t;

typedef struct H5AC_cache_config_t H5AC_cache_config_t;
typedef struct H5F_info_t H5F_info_t;
typedef struct H5G_info_t H5G_info_t;
typedef struct H5G_stat_t H5G_stat_t;
typedef struct H5O_hdr_info_t H5O_hdr_info_t;
typedef struct H5O_info_t H5O_info_t;
typedef struct H5O_stat_t H5O_stat_t;
typedef struct H5A_info_t H5A_info_t;
typedef struct H5L_info_t H5L_info_t;
typedef struct H5L_class_t H5L_class_t;
typedef struct H5T_cdata_t H5T_cdata_t;
typedef struct hvl_t hvl_t;
typedef struct H5Z_cb_t H5Z_cb_t;
typedef struct H5Z_class2_t H5Z_class2_t;
typedef struct H5E_error2_t H5E_error2_t;
```

**Storage Enums & State Invariants**:
- **Identifiers & Files**: `H5I_type_t` classifies active `hid_t` handles; `H5F_scope_t`, `H5F_close_degree_t`, `H5F_mem_t`, and `H5F_libver_t` enforce file lifecycle and format compatibility; `H5C_cache_incr_mode`, `H5C_cache_flash_incr_mode`, and `H5C_cache_decr_mode` configure metadata cache resizing inside `H5AC_cache_config_t`.
- **Hierarchy & Datasets**: `H5G_storage_type_t`, `H5G_obj_t`, `H5L_type_t`, `H5O_type_t`, and `H5O_mcdt_search_ret_t` govern FAST5 group and link traversal; `H5D_layout_t`, `H5D_chunk_index_t`, `H5D_alloc_time_t`, `H5D_space_status_t`, `H5D_fill_time_t`, `H5D_fill_value_t`, `H5S_class_t`, `H5S_seloper_t`, and `H5S_sel_type` describe chunked raw-signal dataset layouts and hyperslab selections.
- **Datatypes, Filters & Drivers**: `H5T_class_t`, `H5T_order_t`, `H5T_sign_t`, `H5T_norm_t`, `H5T_cset_t`, `H5T_str_t`, `H5T_pad_t`, `H5T_cmd_t`, `H5T_bkg_t`, `H5T_pers_t`, `H5T_direction_t`, `H5T_conv_except_t`, and `H5T_conv_ret_t` define numeric and string conversion pipelines; `H5Z_SO_scale_type_t`, `H5Z_EDC_t`, `H5Z_cb_return_t`, `H5Z_class1_t`, and `H5PL_type_t` register compression filters and dynamic plugins; `H5FD_mem_t`, `H5FD_t`, `H5FD_class_t`, `H5FD_free_t`, `H5FD_file_image_op_t`, `H5FD_file_image_callbacks_t`, `H5FD_mpio_xfer_t`, `H5FD_mpio_chunk_opt_t`, `H5FD_mpio_collective_opt_t`, `H5D_mpio_actual_chunk_opt_mode_t`, `H5D_mpio_actual_io_mode_t`, and `H5D_mpio_no_collective_cause_t` model virtual file drivers and optional parallel MPI-IO; `H5R_type_t` and `hdset_reg_ref_t` represent object and region references; `H5LT_lang_t` classifies lite datatype text descriptors.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

`MultiNanopolish` exposes no HTTP, REST, gRPC, or WebSocket endpoints. All external interactions occur through the `nanopolish` CLI, genomic file formats, and linked native C and Python library interfaces.

### 6.1 `nanopolish` CLI Subcommands (`README.md`)

| Subcommand | Required and Key Flags | Input Artifacts | Output Artifacts |
| :--- | :--- | :--- | :--- |
| `nanopolish index` | `-d FAST5_DIR` (repeatable), `-s SUMMARY_FILE` (optional), `-f SUMMARY_LIST` (optional), positional `READS_FASTQ` | Raw FAST5 directory tree, optional Albacore sequencing summary file(s), basecalled FASTA or FASTQ | Sidecar read-to-FAST5 index files alongside `READS_FASTQ` |
| `nanopolish variants` | `-r READS`, `-b SORTED_BAM`, `-g REF_FASTA`, `-w WINDOW`, `-o OUT_VCF`, `-t THREADS` (`--threads`), `--consensus` (optional), `--min-candidate-frequency FLOAT` | Indexed reads, coordinate-sorted indexed BAM, reference or draft FASTA | Variant or consensus-polish VCF file |
| `nanopolish vcf2fasta` | `-g DRAFT_FASTA`, positional `POLISHED_VCF_FILES...` | Draft assembly FASTA, one or more per-window consensus VCF files | Polished genome FASTA written to stdout |
| `nanopolish call-methylation` | `-r READS`, `-b SORTED_BAM`, `-g REF_FASTA`, `-t THREADS` | Indexed reads, sorted indexed BAM, reference FASTA | Per-read CpG 5-mC log-likelihood call table (TSV to stdout) |
| `nanopolish eventalign` | `-r READS`, `-b SORTED_BAM`, `-g REF_FASTA` | Indexed reads, sorted indexed BAM, reference FASTA | Signal-level events aligned to reference k-mers (TSV to stdout) |

### 6.2 Native C Storage & High-Level HDF5 APIs (`include/H5*.h`)

Reimplementations interfacing directly with HDF5-backed FAST5 archives preserve these grounded C API contracts:
- **Direct Chunk & Table Writes**: `H5DOwrite_chunk` (`include/H5DOpublic.h`), `H5TBmake_table` and `H5TBappend_records` (`include/H5TBpublic.h`), and packet-table lifecycle `H5PTcreate_fl`, `H5PTopen`, `H5PTclose`, `H5PTappend` (`include/H5PTpublic.h`).
- **Property List & Traversal Callbacks**: `H5P_prp_create_func_t`, `H5P_prp_set_func_t`, `H5P_prp_get_func_t`, `H5P_prp_delete_func_t`, `H5P_prp_copy_func_t`, `H5P_prp_close_func_t` (`include/H5Ppublic.h`); group, link, object, attribute, dataset, and dimension-scale visitors in `include/H5Gpublic.h`, `include/H5Lpublic.h`, `include/H5Opublic.h`, `include/H5Apublic.h`, `include/H5Dpublic.h`, `include/H5DSpublic.h`; memory hooks in `include/H5MMpublic.h`.
- **Optional Parallel MPI-IO & Image Helpers**: `H5FD_mpio_init`, `H5FD_mpio_term`, `H5Pset_fapl_mpio`, `H5Pget_fapl_mpio`, `H5Pset_dxpl_mpio`, `H5Pget_dxpl_mpio`, `H5Pset_dxpl_mpio_collective_opt`, `H5Pset_dxpl_mpio_chunk_opt`, `H5Pset_dxpl_mpio_chunk_opt_num`, `H5Pset_dxpl_mpio_chunk_opt_ratio` (`include/H5FDmpio.h`); image dataset helpers `H5IMmake_image_8bit`, `H5IMmake_image_24bit`, `H5IMget_image_info`, `H5IMread_image`, `H5IMmake_palette`, `H5IMlink_palette`, `H5IMunlink_palette`, `H5IMget_npalettes`, `H5IMget_palette_info`, `H5IMget_palette`, `H5IMis_image`, `H5IMis_palette` (`include/H5IMpublic.h`).
- **FAST5 Python API (`fast5/.travis.yml`, `fast5/python/setup.py`)**: `fast5.File(path)` exposing `.file_version()` and `.have_eventdetection_events()`.

### 6.3 Exit Codes and Stream Conventions

- **Exit Code `0`**: Successful subcommand completion with flushed VCF, FASTA, or TSV outputs.
- **Non-Zero Exit Codes**: Returned on unrecognized subcommands, missing required flags (`-r`, `-b`, `-g`), missing FAST5 or BAM indices, invalid window syntax, or unrecoverable HDF5 negative `herr_t` status values.
- **Stream Separation**: Primary structured records (`vcf2fasta`, `eventalign`, `call-methylation`) write to stdout unless `-o` directs VCF output to a file; progress logs and diagnostics write to stderr.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Redundancy-Reduced Iterative Consensus and Variant Scoring

Upstream Nanopolish polishes draft sequences by repeatedly evaluating candidate substitutions and indels across overlapping haplotype windows, recomputing full profile HMM forward log-likelihoods over unchanged genomic spans and previously scored read-haplotype combinations across successive iterations. `MultiNanopolish` eliminates this redundant work (`README.md`):

1. **Candidate Extraction & Clustering**: For the target window `-w`, pile up BAM alignments from `htslib` to collect candidate substitutions and indels with frequency >= `--min-candidate-frequency` (default workflow value `0.1` in consensus mode). Merge nearby candidates whose k-mer footprints overlap (within a k-mer flank margin of `k` bases plus anchor padding) into discrete, non-overlapping candidate groups.
2. **Baseline Likelihood Caching**: Compute each read's baseline profile HMM forward log-likelihood on the unmutated draft haplotype once per candidate group and store the per-read baseline vector inside the `GroupTask`.
3. **Delta-Localized Iterative Refinement**: During each consensus iteration over a candidate group:
   - Propose localized single-variant or combined-variant haplotypes strictly within the bounded group span.
   - Skip haplotype strings already scored in earlier iterations via a per-group memoized haplotype score map.
   - Evaluate profile HMM forward probabilities only over the minimal event slice bracketed by flanking invariant anchors around the modified k-mers, rather than rescoring the entire read or full 50 kbp window.
   - Accept the highest-scoring candidate mutation if its summed log-likelihood gain across supporting reads exceeds the acceptance threshold; update the active group haplotype and baseline score cache, and repeat until no improving edit exists or the iteration cap is reached.

### 7.2 `GroupTask` Multi-Threaded Execution Model

`MultiNanopolish` achieves fine-grained intra-window concurrency (`README.md`) by abstracting each independent candidate group (for `variants` and `variants --consensus`), CpG motif group (for `call-methylation`), or read-alignment batch (for `eventalign`) as a `GroupTask`:

```python
def run_window_parallel(contig, win_start, win_end, reads, model, num_threads):
    candidates = extract_candidates(reads, contig, win_start, win_end)
    groups = cluster_non_overlapping_groups(candidates, k=model.k)
    tasks = [
        GroupTask(task_id=i, group=g, read_slices=slice_reads(reads, g))
        for i, g in enumerate(groups)
    ]
    results = [None] * len(tasks)
    pool = ThreadPool(num_threads)

    def execute_group_task(task):
        score_cache = {}
        cur_hap = task.group.draft_subseq
        cur_ll = score_haplotype_cached(cur_hap, task.read_slices, model, score_cache)
        for _ in range(MAX_ITERS):
            best_hap, best_ll = cur_hap, cur_ll
            for cand_hap in generate_local_mutations(cur_hap, task.group.candidates):
                ll = score_haplotype_cached(cand_hap, task.read_slices, model, score_cache)
                if ll > best_ll:
                    best_hap, best_ll = cand_hap, ll
            if best_hap == cur_hap:
                break
            cur_hap, cur_ll = best_hap, best_ll
        results[task.task_id] = emit_calls(task.group, cur_hap, cur_ll)

    pool.map_unordered(execute_group_task, tasks)
    return flatten_in_order(results)
```

### 7.3 Profile HMM Scoring, Event Alignment, and Methylation Calling

- **Signal Calibration & Anchoring**: Each read's raw event means are linearly shifted and scaled onto the selected R9 or R9.4 `PoreModel` (using Eigen dense linear algebra operations). Basecalled read coordinates are anchored to reference coordinates via BAM CIGAR strings, constraining the HMM dynamic programming band.
- **Event Alignment (`eventalign`)**: Runs banded Viterbi alignment over the anchored `(event_idx, kmer_idx)` lattice to emit the optimal event-to-k-mer mapping and standardized event levels.
- **Methylation Calling (`call-methylation`)**: Selects the R9 or R9.4 CpG 6-mer builtin pore model (alphabet extended with methylated cytosine). For each CpG group within a `GroupTask`, evaluates the profile HMM forward log-likelihood for the unmethylated reference sequence (`LL_unmeth`) and the methylated CpG sequence (`LL_meth`) over the same event window, reporting `LL_meth - LL_unmeth`.
- **Concurrency & Determinism Invariants**:
  - Workers hold strictly read-only views of the reference sequence, `PoreModel`, and read index; each worker allocates private HMM DP tables and writes exclusively to `results[task.task_id]`.
  - All HDF5 reads inside FAST5 loading rely on `--enable-threadsafe` global API locking in `libhdf5`.
  - Output serialization iterates `task_id = 0 .. len(tasks) - 1`, guaranteeing deterministic VCF and TSV ordering invariant to `-t`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Parameter | Layer | Default or Expected Value | Effect |
| :--- | :--- | :--- | :--- |
| `HDF5=noinstall` | `Makefile` build | Auto-build `hdf5-1.8.14` | Use pre-installed system thread-safe HDF5 library |
| `EIGEN=noinstall` | `Makefile` build | Auto-build `eigen` 3.2.5 | Use system Eigen headers |
| `HTS=noinstall` | `Makefile` build | Auto-build `htslib` 1.4 | Use system HTSlib library |
| `MINIMAP2=noinstall` | `Makefile` build | Auto-build `minimap2` `d2de282` | Use system minimap2 library |
| `--enable-threadsafe` | HDF5 configure | Mandatory (`README.md`) | Enables internal HDF5 thread locking for concurrent FAST5 reads |
| `CMAKE_CXX_STANDARD` | `CMakeLists.txt` | `14` | Sets C++ standard for CMake targets |
| `-t` / `--threads` | CLI runtime | User-specified (e.g., `4`) | Worker thread count for `GroupTask` pool |
| `--min-candidate-frequency` | CLI runtime | `0.1` in consensus workflow | Minimum read support fraction to consider candidate variants |
| `-w` | CLI runtime | 50 kbp contig slice | Restricts analysis to a genomic region for parallel batching |
| `H5AC_cache_config_t` | HDF5 runtime | Metadata cache struct | Controls HDF5 metadata cache growth and eviction policies (`include/H5ACpublic.h`, `include/H5Cpublic.h`) |

### 8.2 Error Taxonomy and Edge Cases

- **HDF5 Storage Errors (`include/H5Epublic.h`, `include/H5Epubgen.h`)**: All HDF5 calls return negative `herr_t` or `hid_t` values on failure, pushing structured records (`H5E_error2_t`, legacy `H5E_error1_t`) traversed via `H5E_type_t` and `H5E_direction_t`. Major error domains include `H5E_FILE`, `H5E_DATASET`, `H5E_DATASPACE`, `H5E_DATATYPE`, `H5E_ATTR`, `H5E_LINK`, `H5E_OHDR`, `H5E_STORAGE`, `H5E_IO`, `H5E_CACHE`, `H5E_PLIST`, `H5E_PLINE`, `H5E_PLUGIN`, `H5E_VFL`, `H5E_RESOURCE`, `H5E_ARGS`, `H5E_BTREE`, `H5E_HEAP`, `H5E_SYM`, `H5E_REFERENCE`, `H5E_FSPACE`, `H5E_SOHM`, `H5E_EFL`, `H5E_SLIST`, `H5E_RS`, `H5E_ATOM`, `H5E_FUNC`, `H5E_TST`, `H5E_ERROR`, `H5E_NONE_MAJOR`, and `H5E_INTERNAL`.
- **Numerical Hygiene (`eigen/test/special_numbers.cpp`)**: Log-likelihood sums and Eigen calibration matrices must guard against quiet NaN and infinity propagation using finite checks equivalent to `hasNaN()` and `allFinite()`, discarding or clamping corrupted read-event scores rather than poisoning an entire `GroupTask`.
- **Indexing Performance Degradation (`README.md`)**: Running `nanopolish index` without `-s` or `-f` forces opening every FAST5 file individually and is orders of magnitude slower on large sequencing runs; multi-run datasets require repeating `-d` per FAST5 directory and listing all summary files via `-f`.
- **Thread-Safety Hazard**: Linking a system `libhdf5` built without `--enable-threadsafe` causes race conditions or segfaults under `-t > 1`; if thread-safe HDF5 is unavailable, FAST5 reads must be serialized behind a mutex before dispatching `GroupTask` items.
- **Dense Variant Clusters & Contig Boundaries**: High-error regions with densely packed indels can cause exponential haplotype combinations; cap per-group haplotype enumeration or split dense windows while keeping 50 kbp block boundaries reconcilable by `vcf2fasta`.

### 8.3 Deployment and Packaging

- **Containerization (`Dockerfile`, `README.md`)**: Built with `docker build .` and executed by mounting host sequencing directories into the container via `docker run -v HOST_DATA_DIR:CONTAINER_DATA_DIR -it IMAGE_ID nanopolish ...`.
- **Virtual File Drivers (`include/H5FD*.h`)**: HDF5 supports pluggable storage backends (`include/H5FDsec2.h`, `include/H5FDstdio.h`, `include/H5FDcore.h`, `include/H5FDdirect.h`, `include/H5FDfamily.h`, `include/H5FDlog.h`, `include/H5FDmulti.h`, `include/H5FDmpi.h`, `include/H5FDmpio.h`) for local POSIX, buffered, in-memory, or cluster MPI-IO filesystems.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands

```sh
# 1. Clone and build with vendored dependencies (GNU Make)
git clone --recursive https://github.com/BioinformaticsCSU/MultiNanopolish.git
cd MultiNanopolish
make clean
make

# Optional: build using system libraries instead of vendored copies
make HDF5=noinstall EIGEN=noinstall HTS=noinstall MINIMAP2=noinstall

# Optional: container build and execution (Dockerfile)
docker build .
docker run -v HOST_DATA_DIR:CONTAINER_DATA_DIR -it IMAGE_ID nanopolish eventalign -r READS_FASTA -b SORTED_BAM -g REF_FASTA
```

```sh
# 2. Core genomics analysis workflows (README.md)
nanopolish index -d RAW_FAST5_DIR -s SEQ_SUMMARY READS_FASTQ
nanopolish variants --consensus -o POLISHED_WIN_VCF -w CONTIG_WINDOW -r READS_FASTA -b SORTED_BAM -g DRAFT_FASTA -t 4 --min-candidate-frequency 0.1
nanopolish vcf2fasta -g DRAFT_FASTA POLISHED_WIN_VCF > POLISHED_GENOME_FASTA
nanopolish call-methylation -r READS_FASTA -b SORTED_BAM -g REF_FASTA -t 4 > METHYLATION_TSV
nanopolish eventalign -r READS_FASTA -b SORTED_BAM -g REF_FASTA > EVENTALIGN_TSV
```

**Component Verification**:
- **HTSlib test suite** (`htslib/Makefile`, `htslib/.travis.yml`): Run `make -e && make test` inside the HTSlib build tree under GCC and Clang.
- **FAST5 tools and Python bindings** (`fast5/src/Makefile`, `fast5/python/Makefile`, `fast5/.travis.yml`): Build C++ utilities via `make -e`, install Cython bindings via `fast5/python/setup.py`, and validate `f5ls`, `f5ls-full`, and Python `fast5.File` version and event-detection inspection.
- **Eigen numerical suite** (`eigen/test/CMakeLists.txt`, `eigen/test/special_numbers.cpp`): Compile and run `test_special_numbers` to verify NaN and infinity handling for `float` and `double` matrices.
- **Documentation build** (`docs/Makefile`): Build Sphinx user manual from `docs/source/index.rst`.
- **Concurrency Determinism Test**: Execute `nanopolish variants --consensus` and `nanopolish call-methylation` on an identical window with `-t 1` and `-t 4`, asserting byte-identical output.

### 9.2 Ordered Reimplementation Roadmap

1. **Dependency & Storage Foundation**: Integrate thread-safe HDF5 1.8.14 (`--enable-threadsafe`), HTSlib 1.4, Eigen 3.2.5, minimap2 (`d2de282`), and a FAST5 C++ reader abstraction over HDF5 `hid_t` handles.
2. **Read Indexer (`index`)**: Implement FASTA and FASTQ indexing paired with Albacore sequencing summary parsing (`-s`, `-f`) and recursive multi-directory FAST5 fallback (`-d`).
3. **Pore Models & Signal Calibration**: Embed R9 (250 bps) and R9.4 (450 bps DNA and 70 bps RNA) 5-mer and 6-mer emission tables (nucleotide, CpG, Dam, Dcm, template and complement), implement BAM-anchored event extraction, and calibrate affine read scaling using Eigen with finite-number checks.
4. **Profile HMM & Delta-Cached Scoring**: Implement banded Viterbi (`eventalign`) and forward log-likelihood (`variants`, `call-methylation`) scoring with per-group baseline caching and memoized haplotype delta evaluation to remove redundant iterative calculations.
5. **`GroupTask` Thread Pool & Deterministic Serializer**: Build the `GroupTask` work unit, non-overlapping locus clusterer, fixed-size thread pool (`-t`), and `task_id`-ordered VCF and TSV writers.
6. **CLI, Consensus Merge & Packaging**: Wire all subcommands (`index`, `variants`, `vcf2fasta`, `call-methylation`, `eventalign`), provide `Makefile` (`*=noinstall` toggles), `CMakeLists.txt`, and `Dockerfile` build targets, and validate cross-thread determinism.

### Grounded Source Provenance

- **Inspected Repository Files**: `CMakeLists.txt`, `Dockerfile`, `Makefile`, `README.md`, `docs/Makefile`, `docs/source/debug.rst`, `docs/source/index.rst`, `docs/source/installation.rst`, `docs/source/manual.rst`, `docs/source/quickstart_call_methylation.rst`, `docs/source/quickstart_consensus.rst`, `docs/source/quickstart_eventalign.rst`, `eigen/CMakeLists.txt`, `eigen/Eigen/CMakeLists.txt`, `eigen/bench/README.txt`, `eigen/blas/CMakeLists.txt`, `eigen/blas/README.txt`, `eigen/demos/CMakeLists.txt`, `eigen/doc/CMakeLists.txt`, `eigen/doc/Overview.dox`, `eigen/failtest/CMakeLists.txt`, `eigen/lapack/CMakeLists.txt`, `eigen/scripts/CMakeLists.txt`, `eigen/test/CMakeLists.txt`, `eigen/test/special_numbers.cpp`, `eigen/unsupported/CMakeLists.txt`, `eigen/unsupported/README.txt`, `eigen/unsupported/doc/Overview.dox`, `fast5/.travis.yml`, `fast5/README.org`, `fast5/python/Makefile`, `fast5/python/setup.py`, `fast5/src/Makefile`, `hdf5-1.8.14/CMakeLists.txt`, `hdf5-1.8.14/Makefile`, `hdf5-1.8.14/README.txt`, `hdf5-1.8.14/c++/CMakeLists.txt`, `hdf5-1.8.14/c++/Makefile`, `hdf5-1.8.14/examples/CMakeLists.txt`, `hdf5-1.8.14/examples/README`, `htslib/.travis.yml`, `htslib/Makefile`, `htslib/README`, `htslib/README.md`, `include/H5ACpublic.h`, `include/H5Apublic.h`, `include/H5Cpublic.h`, `include/H5DOpublic.h`, `include/H5DSpublic.h`, `include/H5Dpublic.h`, `include/H5Epubgen.h`, `include/H5Epublic.h`, `include/H5FDcore.h`, `include/H5FDdirect.h`, `include/H5FDfamily.h`, `include/H5FDlog.h`, `include/H5FDmpi.h`, `include/H5FDmpio.h`, `include/H5FDmulti.h`, `include/H5FDpublic.h`, `include/H5FDsec2.h`, `include/H5FDstdio.h`, `include/H5Fpublic.h`, `include/H5Gpublic.h`, `include/H5IMpublic.h`, `include/H5Ipublic.h`, `include/H5LTpublic.h`, `include/H5Lpublic.h`, `include/H5MMpublic.h`, `include/H5Opublic.h`, `include/H5PLextern.h`, `include/H5PTpublic.h`, `include/H5Ppublic.h`, `include/H5Rpublic.h`, `include/H5Spublic.h`, `include/H5TBpublic.h`, `include/H5Tpublic.h`, `include/H5Zpublic.h`, `share/hdf5_examples/README`.
- **Inspected Symbols**: `GroupTask`, `special_numbers`, `test_special_numbers`, `hid_t`, `hobj_ref_t`, `hdset_reg_ref_t`, `hvl_t`, `H5AC_cache_config_t`, `H5A_info_t`, `H5C_cache_incr_mode`, `H5C_cache_flash_incr_mode`, `H5C_cache_decr_mode`, `H5DOwrite_chunk`, `H5D_layout_t`, `H5D_chunk_index_t`, `H5D_alloc_time_t`, `H5D_space_status_t`, `H5D_fill_time_t`, `H5D_fill_value_t`, `H5D_mpio_actual_chunk_opt_mode_t`, `H5D_mpio_actual_io_mode_t`, `H5D_mpio_no_collective_cause_t`, `H5E_type_t`, `H5E_error2_t`, `H5E_direction_t`, `H5E_major_t`, `H5E_minor_t`, `H5E_error1_t`, `H5FD_mpio_xfer_t`, `H5FD_mpio_chunk_opt_t`, `H5FD_mpio_collective_opt_t`, `H5FD_mpio_init`, `H5FD_mpio_term`, `H5FD_mem_t`, `H5FD_t`, `H5FD_class_t`, `H5FD_free_t`, `H5FD_file_image_op_t`, `H5FD_file_image_callbacks_t`, `H5F_scope_t`, `H5F_close_degree_t`, `H5F_info_t`, `H5F_mem_t`, `H5F_libver_t`, `H5G_storage_type_t`, `H5G_info_t`, `H5G_obj_t`, `H5G_stat_t`, `H5IMmake_image_8bit`, `H5IMmake_image_24bit`, `H5IMget_image_info`, `H5IMread_image`, `H5I_type_t`, `H5LT_lang_t`, `H5L_type_t`, `H5L_info_t`, `H5L_class_t`, `H5O_type_t`, `H5O_hdr_info_t`, `H5O_info_t`, `H5O_msg_crt_idx_t`, `H5O_mcdt_search_ret_t`, `H5O_stat_t`, `H5PL_type_t`, `H5PTcreate_fl`, `H5PTopen`, `H5PTclose`, `H5PTappend`, `H5P_prp_create_func_t`, `H5P_prp_set_func_t`, `H5P_prp_get_func_t`, `H5P_prp_delete_func_t`, `H5P_prp_copy_func_t`, `H5P_prp_close_func_t`, `H5Pset_fapl_mpio`, `H5Pset_dxpl_mpio`, `H5R_type_t`, `H5S_class_t`, `H5S_seloper_t`, `H5S_sel_type`, `H5TBmake_table`, `H5TBappend_records`, `H5T_class_t`, `H5T_order_t`, `H5T_sign_t`, `H5T_norm_t`, `H5T_cset_t`, `H5T_str_t`, `H5T_pad_t`, `H5T_cmd_t`, `H5T_bkg_t`, `H5T_cdata_t`, `H5T_pers_t`, `H5T_direction_t`, `H5T_conv_except_t`, `H5T_conv_ret_t`, `H5Z_filter_t`, `H5Z_SO_scale_type_t`, `H5Z_EDC_t`, `H5Z_cb_return_t`, `H5Z_cb_t`, `H5Z_class2_t`, `H5Z_class1_t`.