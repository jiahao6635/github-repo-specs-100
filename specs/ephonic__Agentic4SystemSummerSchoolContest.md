# ephonic/Agentic4SystemSummerSchoolContest — Reimplementation Specification

- **Rank**: 20
- **Repository**: `ephonic/Agentic4SystemSummerSchoolContest`
- **URL**: https://github.com/ephonic/Agentic4SystemSummerSchoolContest
- **Commit / Snapshot**: `5aa24ea2c0f792b7d897b32a7cc9a329ea0db0a7` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

This repository defines the benchmark suite, reference specifications, hardware libraries, evaluation harnesses, and starter kits for the **Agentic4Systems Summer School GPGPU Agent-Accelerated Design Contest 2026**. The competition covers a full-stack GPGPU system built around the custom **AEC** (Array Execution Core) 128-bit fixed-width ISA, partitioned into three independently scored preliminary tracks and one integrated FPGA final track:

- **Track A (EDA Software, 100 normalized points)**: Three equally weighted sub-problems—**A1** event-driven Verilog-2001 RTL simulator with incremental compilation and parallel execution, **A2** automated verification environment generator with constrained-random testing and coverage feedback, and **A3** offline RTL logic synthesis targeting the Nangate45 standard-cell library.
- **Track B (GPGPU RTL Design, 100 points)**: Single problem requiring synthesizable SystemVerilog RTL for the AEC 128-bit ISA, an architecturally aligned functional CModel, automation scripts, and ASAP7 PPA reports.
- **Track C (Compiler, Runtime, and Operator Scheduler, 100 normalized points)**: Three equally weighted sub-problems—**C1** PTX-style IR to AEC ISA compiler, **C2** host runtime library (`libaec.so`), 10-dtype GEMM library, and virtual device driver, and **C3** deep learning operator scheduling for MLP, ResNet-18, and Transformer inference.
- **Final Contest (`Final/contest.md`)**: Single-board Alveo U280 FPGA integration combining the fixed AEC-G ISA hardware interface, fixed CUDA-like host runtime (`Final/aec_runtime.h`), PyTorch operator library and end-to-end scheduling, PTX-to-AEC toolchain, XDMA driver, and U280 RTL.

**Explicit Scope and Non-Goals**:
- Grading runs offline with network access disabled; submissions must produce all outputs dynamically from original source code without testcase hardcoding, precomputed netlists, or unverified third-party blobs.
- Track B explicitly excludes PTX translation, AEC assembly, CUDA runtimes, FPGA bitstreams, and on-board bring-up because testcases supply pre-assembled `.aec` binaries.

## 2. Tech Stack, Runtime, and Dependencies

The snapshot contains 1,459 files (22,717,015 effective program bytes; MIT license in `LICENSE`), dominated by Verilog (22,001,677 bytes), Tcl (428,783 bytes), and Python (217,509 bytes), alongside C, GNU Make, Bash, Fortran, and C++ sources.

| Layer | Technology or Tool | Version, Flags, or Pin | Role in Repository |
| :--- | :--- | :--- | :--- |
| Host C and C++ | `g++`, `cc`, POSIX `pthread` | C++17 (`-O2 -g -fPIC -Wall -Wextra -Wpedantic -ffp-contract=off`), C11 | Builds Track C2 `libaec.so` and 6 C example binaries |
| RTL Simulation | Verilator, Cocotb, VCS | Verilator 5.036 (`--binary --timing`, `-std=c++20 -fcoroutines`), Cocotb (`1ns`, `1ps`) | Track A1 reference simulator adapter, Track A2 testbenches, Track B functional flow |
| Logic Synthesis | Yosys, Berkeley ABC | Standard Yosys + ABC script flows (`yosys_p1`..`yosys_p5`), optional Docker image | Track A3 reference synthesis (`Track-A/A3-synthesis/testcases/scripts/run_yosys.py`) and Track B synthesis |
| Timing Analysis | OpenSTA (`sta`) | Single mapped netlist STA; Track B at 0.7 V, 25 C, TT | Track A3 delay reporting (`Track-A/A3-synthesis/testcases/scripts/run_opensta.py`) and Track B PPA |
| Cell and SRAM PDKs | Nangate45, ASAP7 RVT v28, ASAP7 SRAM | ASAP7 7.5-track RVT TT NLDM v28; `asap7_sram_0p0` commit `522eeccbccefcd66e61893fa1059df24d95e9f86` | Track A3 synthesis library (`NangateOpenCellLibrary.v`); Track B locked SRAM macros (`Track-B/sram/ASAP7_SRAM_LOCK.sha256`) |
| Python and ML | Python 3 stdlib, NumPy, PyTorch | `argparse`, `csv`, `re`, `shlex`, `subprocess`, `pathlib`, `.npy`, `.npz` | Harness scripts, Track C2 agents and grader, Track C3 golden data, Final public CNN and Tiny LM models |
| Prebuilt Reference | `aec-precise`, `libaec_device` | Linux `x86_64` and macOS `arm64` binaries; linked via `-Llib -laec_device` | Track C1 golden CModel binaries; Track C2 virtual device backend |
| Optional HDL Gen | SystemVerilog, Chisel, SpinalHDL, Amaranth | Must ship generator source, lock files, and generated SystemVerilog | Permitted Track B RTL authoring flows |

## 3. Architecture, Directory Layout, and Module Structure

The contest forms a vertical dependency pipeline: Track A supplies EDA verification and synthesis tooling for Track B hardware, Track B supplies the AEC 128-bit GPGPU RTL and golden CModel for Track C software, and Final integrates the complete stack onto an Alveo U280 FPGA.

| Domain | Representative Paths (Exact Repository Paths) | Responsibility |
| :--- | :--- | :--- |
| Root Documentation | `README.md`, `LICENSE`, `.gitignore`, `.gitattributes` | Full-stack architecture, originality rules, track score normalization, Git hygiene |
| Track A Overview | `Track-A/README.md` | EDA track structure and equal-weight scoring across A1, A2, A3 |
| Track A1 Simulator | `Track-A/A1-simulator/spec.md`, `Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile`, `Track-A/A1-simulator/testcases/sim_public/benchmark/GEMM/rtl/GEMM.v`, `Track-A/A1-simulator/testcases/sim_public/benchmark/alu/rtl/alu.v`, `Track-A/A1-simulator/testcases/sim_public/benchmark/axis_fifo/rtl/axis_fifo.v` | Simulator spec, reference Verilator Makefile contract, and public RTL benchmarks (`basic01`..`basic03`, `alu`, `axis_fifo`, systolic `GEMM` + `GEMM_bug.v`, each paired with `tb2`) |
| Track A2 Verification | `Track-A/A2-verification/spec.md`, `Track-A/A2-verification/testcases/A2_public_dataset/case1/Makefile`, `Track-A/A2-verification/testcases/A2_public_dataset/case1/design.json`, `Track-A/A2-verification/testcases/A2_public_dataset/case2/tb/case2_tb.v`, `Track-A/A2-verification/testcases/A2_public_dataset/case3/rtl/case3.v` | Verification spec and 5 public RTL cases (`case1`..`case5`) with `design.json`, RTL modules (`case1.v`..`case4.v`, `axi_vfifo_raw_rd.v`, `axi_vfifo_raw_wr.v`), Cocotb wrappers (`case1_cocotb_top.v`, `case3_cocotb_top.v`), and Makefiles |
| Track A3 Synthesis | `Track-A/A3-synthesis/spec.md`, `Track-A/A3-synthesis/testcases/submission_template/Makefile`, `Track-A/A3-synthesis/testcases/scripts/run_yosys.py`, `Track-A/A3-synthesis/testcases/scripts/run_opensta.py`, `Track-A/A3-synthesis/testcases/lib/nangate45/NangateOpenCellLibrary.v` | Synthesis spec, competitor Makefile template, Yosys and OpenSTA runners, Nangate45 cell library, 10 public benchmarks (`LSV01_epfl_priority`..`LSV10_medium_vexriscv_small`), and reference training netlists (`LSV01__dc_area`, `LSV01__dc_timing`, `LSV01__yosys_p1`..`p5`, `LSV02__dc_area`) |
| Track B GPGPU RTL | `Track-B/README.md`, `Track-B/spec.md`, `Track-B/scoring.md`, `Track-B/sram/asap7_sram_wrappers.sv`, `Track-B/sram/ASAP7_SRAM_LOCK.sha256`, `Track-B/ppa-flow/run_ppa.py`, `Track-B/ppa-flow/smoke/aec_eval_top.sv`, `Track-B/testcases/PUBLIC_CASES.txt` | AEC 128-bit ISA hardware spec, locked ASAP7 behavioral SRAM banks and wrappers, Yosys + OpenSTA PPA scripts (`run_ppa.sh`, `run_smoke.sh`, `run_sram_smoke.sh`), and 36 public AEC testcases (`c0_smoke`, `c1_normal_simt`, `c2_boundary_simt`) |
| Track C1 Compiler | `Track-C/README.md`, `Track-C/hint.md`, `Track-C/C1-compiler/spec.md`, `Track-C/C1-compiler/scoring.md`, `Track-C/C1-compiler/aec-cmodel/USAGE.md`, `Track-C/C1-compiler/aec-cmodel/bin/aec-precise-linux-x86_64`, `Track-C/C1-compiler/testcases/T1_basic_lowering/kernel.ptx` | PTX-to-AEC compiler spec, hints, scoring, prebuilt golden CModel binaries (`linux-x86_64` and `macos-arm64`), and public PTX testcases (`T1_basic_lowering`, `T2_scalar_optimization`) |
| Track C2 Runtime | `Track-C/C2-runtime/spec.md`, `Track-C/C2-runtime/starter-kit/Makefile`, `Track-C/C2-runtime/starter-kit/src/aec_runtime.cpp`, `Track-C/C2-runtime/starter-kit/include/aec_runtime.h`, `Track-C/C2-runtime/starter-kit/agents/dma_agent.py`, `Track-C/C2-runtime/starter-kit/grader/public_grade.py` | Host runtime starter kit: C++17 `libaec.so`, device ABI and ISA headers (`aec_device_abi.h`, `aec_isa.h`), DMA and kernel agents (`dma_agent.py`, `kernel_agent.py`), C example (`01_device_query.c`), case runners (`run_all.py`, `run_case.py`), and public grader |
| Track C3 Scheduler | `Track-C/C3-scheduler/spec.md`, `Track-C/C3-scheduler/scoring.md`, `Track-C/C3-scheduler/C35_WORKER_PROTOCOL.md`, `Track-C/C3-scheduler/testcases/release_to_competitors/decompress_testdata.sh`, `Track-C/C3-scheduler/testcases/release_to_competitors/testdata/c35/mlp_v1/input/input.npy` | Operator scheduling spec, C3.5 worker IPC protocol, competitor guide (`COMPETITOR_GUIDE.md`), dataset decompression script, and `mlp_v1` NumPy inputs, golden `logits.npy`, and manifests |
| Final U280 System | `Final/contest.md`, `Final/aec_runtime.h`, `Final/public_model/README.md`, `Final/public_model/public_cnn.py`, `Final/public_model/public_tiny_lm.py`, `Final/public_model/data/manifest.json` | Integrated FPGA contest specification, fixed CUDA-like host runtime header, public CNN and Tiny LM Python reference models, and 8 `.npz` weight and test-case bundles |

Competitor submissions for Track B must adopt six top-level directories inside a `.tar.gz` archive retaining `.git` history: `rtl` (RTL, top adapter, SystemVerilog testbench), `cmodel` (CModel source and build files), `scripts` (build, run, regression, PPA), `reports` (`DESIGN.md`, `VERIFICATION.md`, `PPA.md`, `LIMITATIONS.md`), `evidence` (logs, waveforms, JSON results, STA reports), and `README.md`.

## 4. Entry Points and Execution Flow

Every track exposes a self-contained CLI, Makefile, or script entry point that orchestrates compilation, simulation, synthesis, or grading in an isolated working directory:

1. **Track A1 Simulator (`Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile`)**:
   - The grading harness invokes `make -f` with an absolute Makefile path while setting `CURDIR` to a per-case working directory.
   - Flow: `build` validates `SRC_DIR` and `VERILATOR_PATH` and generates an executable `simulator` wrapper -> `compile_sim` compiles separate single-thread (`SIM_EXE`) and multi-thread (`PARALLEL_SIM_EXE`) Verilator binaries -> `run` and `parallel_run` delete any prior `output.mem` in `tb`, execute the respective binary, and verify that fresh `output.mem` output was produced.
2. **Track A2 Verification (`Track-A/A2-verification/testcases/A2_public_dataset/case1/Makefile`, `case3/Makefile`, `case4/Makefile`, `case5/Makefile`)**:
   - Each Makefile loads `Makefile.sim` via `cocotb-config --makefiles`, lists `VERILOG_SOURCES`, configures `TOPLEVEL` (`case1_cocotb_top`, `case3_cocotb_top`, `axi_ram`, `case5_cocotb_top`) and `MODULE` (`test_case1_json_sequences`..`test_case5_json_sequences`), and runs RTL simulation under `SIM` (default `vcs`). Case 2 instead provides standalone Verilog testbench `Track-A/A2-verification/testcases/A2_public_dataset/case2/tb/case2_tb.v`.
3. **Track A3 Synthesis and Timing**:
   - Competitor flow (`Track-A/A3-synthesis/testcases/submission_template/Makefile`): `build` delegates to `make -C src -j1` and verifies `TOOL`; `synth` checks all 8 parameters, runs `TOOL` to emit a non-empty `netlist.v` under `OUT_DIR`.
   - Reference Yosys flow (`Track-A/A3-synthesis/testcases/scripts/run_yosys.py`): `main()` -> `load_cases()` -> `run_case()` -> `write_yosys_script()` -> Yosys subprocess (host or Docker) -> `parse_log()`.
   - Reference STA flow (`Track-A/A3-synthesis/testcases/scripts/run_opensta.py`): `main()` -> `load_cases()` -> `run_case()` -> `sanitize_for_opensta()` -> `write_eval_sdc()` -> writes `run_sta.tcl` -> executes `sta`.
4. **Track B RTL and PPA Evaluation**:
   - Functional grading feeds identical `program.aec`, launch parameters, and memory images into both the competitor CModel and `aec_eval_top` (`Track-B/ppa-flow/smoke/aec_eval_top.sv`), comparing results against independent golden references.
   - PPA grading runs `Track-B/ppa-flow/run_ppa.sh`, `Track-B/ppa-flow/run_smoke.sh`, and `Track-B/ppa-flow/run_sram_smoke.sh` (wrapping `Track-B/ppa-flow/run_ppa.py`), synthesizing `aec_eval_top` or `sram_smoke_top` (`Track-B/ppa-flow/smoke/sram_smoke_top.sv`) once in Yosys and timing the identical netlist in OpenSTA.
5. **Track C End-to-End Software Stack**:
   - **C1**: `aec-cc` compiles `kernel.ptx` into an `.aecbin` binary validated by `Track-C/C1-compiler/aec-cmodel/bin/aec-precise-linux-x86_64` or `Track-C/C1-compiler/aec-cmodel/bin/aec-precise-macos-arm64`.
   - **C2**: `Track-C/C2-runtime/starter-kit/Makefile` builds `libaec.so` from `Track-C/C2-runtime/starter-kit/src/aec_runtime.cpp`, compiles 6 C11 examples, and drives `Track-C/C2-runtime/starter-kit/grader/public_grade.py` (`public-test`) and `Track-C/C2-runtime/starter-kit/cases/run_all.py` -> `Track-C/C2-runtime/starter-kit/cases/run_case.py` (`public-cases`), paired with `dma_agent.py` and `kernel_agent.py`.
   - **C3**: `Track-C/C3-scheduler/testcases/release_to_competitors/decompress_testdata.sh` unpacks model inputs; the scheduler communicates over the worker protocol in `Track-C/C3-scheduler/C35_WORKER_PROTOCOL.md` and checks outputs against `logits.npy`.
6. **Final Public Models**: `Final/public_model/public_cnn.py` and `Final/public_model/public_tiny_lm.py` load `Final/public_model/data/manifest.json` and `.npz` archives to validate model behavior against `Final/aec_runtime.h`.

## 5. Core Data Models, Schemas, and State

### AEC 128-bit Architectural State (`README.md`, `Track-B/spec.md`)

| State Component | Specification | Architectural Invariant |
| :--- | :--- | :--- |
| Instruction Word | 128-bit fixed length | All listed AEC ISA instructions are required; unimplemented instructions forfeit only their corresponding functional points |
| SIMT Execution Unit | Warp = 32 lanes; CTA <= 256 threads (8 warps) | Microarchitecture (warp scheduler, scoreboard, banking, caches, coalescing) may vary freely without altering ISA-visible state |
| Register File | 256 x 32-bit registers per thread | Per-lane architectural storage isolated across threads |
| Predicate File | 8 independent predicates (`P0`..`P7`) | Per-thread predication state |
| Address Spaces | `.gmem`, `.smem`, `.cmem`, `.lmem`, `.pmem` | `.gmem` and `.lmem` are backed by the deterministic external memory model |
| External Memory Line | 128-byte line transactions | Official harness serves runtime external memory requests deterministically via `aec_eval_top` |

### Locked ASAP7 SRAM Macro Mapping (`Track-B/sram/asap7_sram_wrappers.sv`)

| Wrapper Module (`asap7_sram_wrappers.sv`) | Underlying Behavioral Bank | Logical Geometry | Integrity Lock |
| :--- | :--- | :--- | :--- |
| `aec_sram_256x32` | `srambank_64x4x32_6t122` | 256 words x 32 bits (64 x 4 col-mux) | `Track-B/sram/ASAP7_SRAM_LOCK.sha256` |
| `aec_sram_512x32` | `srambank_128x4x32_6t122` | 512 words x 32 bits (128 x 4 col-mux) | `Track-B/sram/ASAP7_SRAM_LOCK.sha256` |
| `aec_sram_1024x32` | `srambank_256x4x32_6t122` | 1024 words x 32 bits (256 x 4 col-mux) | `Track-B/sram/ASAP7_SRAM_LOCK.sha256` |
| `aec_sram_256x64` | `srambank_64x4x64_6t122` | 256 words x 64 bits (64 x 4 col-mux) | `Track-B/sram/ASAP7_SRAM_LOCK.sha256` |

### Track A3 Benchmark Manifest, Synthesis Metrics, and Standard Cells

- **`MANIFEST.csv` schema** (consumed by `load_cases` in `run_yosys.py` and `run_opensta.py`):

```text
Columns: id, split, path, rtl, top
  id    : Benchmark identifier (e.g., LSV01..LSV10)
  split : "public", "hidden", or "reserve" ("reserve" is always excluded)
  path  : Relative path to case directory containing RTL and constraints.sdc
  rtl   : Relative Verilog RTL file path inside path
  top   : Top-level Verilog module name passed to hierarchy and synth
```

- **OpenSTA status record (`run_case` in `run_opensta.py`)**: `{"id": str, "status": str, "report": str}` (returns `"missing_netlist"` when Yosys output is absent).
- **Yosys parsed summary (`parse_log` in `run_yosys.py`)**: `(cells: str, area: str)` extracted from the final `Number of cells:` and `Chip area for module '\...':` log matches.
- **Nangate45 Cell Primitives (`Track-A/A3-synthesis/testcases/lib/nangate45/NangateOpenCellLibrary.v`)**: Combinational gates (`AND2_X1`..`AND4_X4`, `AOI21_X1`..`AOI222_X4`), buffers (`BUF_X1`..`BUF_X32`, `CLKBUF_X1`..`CLKBUF_X3`), clock gating (`CLKGATE_X1`, `CLKGATE_X2`, `CLKGATETST_X1`..`CLKGATETST_X8`), and `ANTENNA_X1`.

### Testcase Bundles and Scoring Models

| Track | Artifact Schema | Scoring Formula and Gating Invariants |
| :--- | :--- | :--- |
| A1 | `filelist.txt` + RTL (`top`, `gen_cell`, `ALU`, `axis_fifo`, `GEMM` hierarchy) + `tb2` -> `output.mem` | 100 pts: parsing (F1) + correctness (F2) + compile perf (P1) + sim perf (P2) + multicore speedup (P3) |
| A2 | `design.json` + RTL + optional Cocotb wrapper (`case1_cocotb_top.v`, `case3_cocotb_top.v`) | 10 hidden circuits x 10 pts: 3-pt skeleton gate + 7 pts x `C`, where `C = 0.4 * line + 0.3 * branch + 0.3 * func` |
| A3 | `design.v` + `constraints.sdc` + Nangate45 Liberty + `config.json` -> `netlist.v` | 100 pts: PPA Hypervolume (90) + Runtime (5) + Originality (5); 20 circuits (10 public, 10 hidden), <= 7 points each |
| B | `case.yaml`, `build.json`, `generate.py`, `program.aec` (36 public cases in `PUBLIC_CASES.txt`) | 100 pts: Correctness 50 (RTL 40, CModel 5, alignment 5) + PPA 40 (Perf 15, Freq 10, Perf per Watt 8, Perf per Area 7) + Report 10; ABI, control-flow, and memory smoke gate PPA |
| C1 | `kernel.ptx` + `manifest.json` (5 public PTX cases, T1..T5) -> `.aecbin` | 100 pts: Correctness (50) + Performance (35) + Robustness (5) + Agent optimization (10) |
| C2 | `aec_runtime.h`, `aec_isa.h`, `aec_device_abi.h`, `aec_runtime.cpp`, `dma_agent.py`, `kernel_agent.py` | 100 pts: Runtime (30) + 10-dtype GEMM compute library (30) + Driver (20) + Agent (20) |
| C3 and Final | C3: `input.npy`, `logits.npy`, input + golden `manifest.json`; Final: `data/manifest.json` + `.npz` weights and cases | Track A and Track C total scores equal the normalized unweighted mean of their three sub-problems |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository exposes no HTTP or network server endpoints; all interfaces are offline Makefile targets, CLI executables, C and C++ shared-library headers, RTL module ports, and local worker protocols.

### Makefile Interfaces

| File | Targets | Key Input Variables | Output and Exit Codes |
| :--- | :--- | :--- | :--- |
| `Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile` | `build`, `compile_sim`, `run`, `parallel_run`, `clean` | `VERILATOR`, `FILELIST` (`filelist.txt`), `TOP` (`tb`), `THREADS` (`4`), `SIM_EXE` (`sim.out`), `SUBMISSION_DIR`, `BUILD_JOBS` (`0`), `RUN_ARGS`, `PARALLEL_RUN_ARGS` | Produces `simulator`, `SIM_EXE`, `PARALLEL_SIM_EXE`, `output.mem`; exits `0` ok, `2` bad input or missing binary, `3` missing `output.mem`, `127` missing Verilator |
| `Track-A/A2-verification/testcases/A2_public_dataset/case1/Makefile` (and `case3`, `case4`, `case5`) | Cocotb `Makefile.sim` targets | `SIM` (`vcs`), `WAVES` (`0`), `TOPLEVEL`, `MODULE`, `VERILOG_SOURCES`, `COCOTB_HDL_TIMEUNIT` (`1ns`), `COCOTB_HDL_TIMEPRECISION` (`1ps`) | Runs Python JSON sequence verification against Verilog DUT |
| `Track-A/A3-synthesis/testcases/submission_template/Makefile` | `build`, `synth`, `clean` | `TOOL`, `RTL`, `TOP`, `SDC`, `LIBERTY`, `CONFIG` (`config.json`), `CIRCUIT`, `POINT` (`1`, `>= 1`), `OUT_DIR` (`output`) | Invokes `TOOL` with 8 flags; asserts non-empty `netlist.v` under `OUT_DIR` (`test -s`) |
| `Track-C/C2-runtime/starter-kit/Makefile` | `all`, `examples`, `public-test`, `public-cases`, `clean` | `CXX` (`g++`), `CC` (`cc`), `CXXFLAGS`, `CPPFLAGS` (`-Iinclude`) | Produces `libaec.so` and 6 example binaries (`01_device_query`..`06_registered_copy`); runs public grader and cases |

### CLI Tools and Python Runners

| Tool or Script | Invocation Contract | Behavior |
| :--- | :--- | :--- |
| `Track-A/A3-synthesis/testcases/scripts/run_yosys.py` | `--root PATH --split {public,all} --id ID --liberty LIB --flow FLOW --abc-script SCRIPT --timeout 300 --image IMG --docker` | Generates `run.ys`, runs Yosys + ABC natively or in Docker, writes `netlist.v` and `yosys.log`, parses cell count and chip area |
| `Track-A/A3-synthesis/testcases/scripts/run_opensta.py` | `--root PATH --split {public,all} --id ID --liberty LIB --sta-bin sta --timeout 120` | Sanitizes Yosys netlist, normalizes SDC delays to `0.000`, emits `run_sta.tcl`, runs OpenSTA |
| A3 competitor `synth_tool` | `--rtl --top --sdc --liberty --config --circuit --point --output` | Offline synthesis emitting a legal Nangate45 gate-level Verilog netlist for Pareto point `POINT` |
| Track B PPA runners | `Track-B/ppa-flow/run_ppa.sh`, `Track-B/ppa-flow/run_smoke.sh`, `Track-B/ppa-flow/run_sram_smoke.sh`, `Track-B/ppa-flow/run_ppa.py` | Runs Yosys synthesis and OpenSTA timing on `aec_eval_top` or `sram_smoke_top` with locked ASAP7 libraries |
| Track C1 compiler and CModel | `aec-cc input.ptx -O2 -o output.aecbin`; `aec-precise-linux-x86_64` or `aec-precise-macos-arm64` | Compiles PTX IR to AEC machine code; executes exact AEC functional reference model per `Track-C/C1-compiler/aec-cmodel/USAGE.md` and `PUBLIC_AEC_PRECISE_COMMANDS.md` |
| Track C2 grader and runners | `Track-C/C2-runtime/starter-kit/grader/public_grade.py --submission . --profile public`; `cases/run_all.py --submission .` | Grades `libaec.so`, compute library, virtual driver, and agents across public test cases (`cases/run_case.py`) |
| Track C3 dataset and protocol | `Track-C/C3-scheduler/testcases/release_to_competitors/decompress_testdata.sh`; `Track-C/C3-scheduler/C35_WORKER_PROTOCOL.md` | Decompresses model tensors; defines the C3.5 scheduler-to-worker protocol for model execution |

### Hardware and Shared-Library Contracts

- **RTL Evaluation Top (`aec_eval_top` in `Track-B/ppa-flow/smoke/aec_eval_top.sv`)**: Exposes six logical port groups—reset, program and memory loading, kernel launch parameters, completion status, GMEM readback, and runtime 128-byte external memory service.
- **Host Runtime ABI (`libaec.so`)**: Implemented in `Track-C/C2-runtime/starter-kit/src/aec_runtime.cpp` against `aec_runtime.h`, `aec_isa.h`, and `aec_device_abi.h`, dynamically linked to `libaec_device` with `$ORIGIN` rpath resolution; Final locks the CUDA-like runtime interface in `Final/aec_runtime.h`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 OpenSTA LHS Concatenation Sanitizer (`Track-A/A3-synthesis/testcases/scripts/run_opensta.py`)

Yosys emits `assign {lhs_0, lhs_1, ...} = rhs;` statements that OpenSTA rejects. `sanitize_for_opensta(src, dst)` rewrites every LHS concatenation into scalar or slice assignments using five helpers (`split_concat_items`, `expr_width`, `const_slice`, `expr_slice`, `format_verilog_expr`):

```python
def sanitize_line(line):
    m = re.match(r"^(\s*)assign\s+\{(.*)\}\s*=\s*(.*);\s*$", line)
    if not m:
        return [line]
    indent, lhs_text, rhs_text = m.groups()
    lhs_items = split_concat_items(lhs_text)        # split ',' only at brace depth 0
    rhs = rhs_text.strip()
    rhs_items = split_concat_items(rhs[1:-1]) if rhs.startswith("{") and rhs.endswith("}") else [rhs]
    # Flatten rhs_items into (expr, width) chunks via expr_width(), then slice each lhs_item width
    # using expr_slice(expr, offset, width):
    #   1. Full match (offset == 0 and width == total) -> return expr unchanged.
    #   2. Verilog sized literal -> const_slice(expr, offset, width):
    #      - parse (\d+)'([bBdDhHoO])([0-9a-fA-F_xXzZ]+), strip '_'
    #      - if 'x' or 'z' present: binary pads left with '0' and slices; other bases emit {width}'b{'x'*width}
    #      - numeric: parse base {b:2,o:8,d:10,h:16}, zero-pad to total bits, emit {width}'b{bits[offset:offset+width]}
    #   3. Indexed vector base[msb:lsb]:
    #      - descending (msb >= lsb): hi = msb - offset; lo = hi - width + 1
    #      - ascending  (msb <  lsb): hi = msb + offset; lo = hi + width - 1
    return formatted_scalar_assignments
```

### 7.2 Zero-Delay Evaluation SDC Normalization (`write_eval_sdc` in `run_opensta.py`)

To measure true combinational and register-to-register critical-path delay uniformly without constraint-period distortion, `write_eval_sdc(src, dst)` rewrites `constraints.sdc` into `constraints.eval.sdc` by substituting five regex patterns to `0.000`: `set CLK_PERIOD`, `set_input_delay`, `set_output_delay`, `set_max_delay $CLK_PERIOD`, and numeric `set_max_delay`. OpenSTA then loads the liberty file, sanitized netlist, and `constraints.eval.sdc` via generated `run_sta.tcl`.

### 7.3 Deterministic Yosys and ABC Synthesis Pipeline (`Track-A/A3-synthesis/testcases/scripts/run_yosys.py`)

`load_cases(root, split, case_id)` filters `MANIFEST.csv`, enforcing that `reserve` rows are omitted even when `split == "all"`. For each matched case, `run_case()` selects `flow_name = "custom"` if `--abc-script` is supplied (else `args.flow`), writes `run.ys` via `write_yosys_script()`, executes Yosys natively or inside `--image` when `--docker` is active, and extracts the last `Number of cells` and `Chip area` values via `parse_log()`.

```text
read_verilog -sv <rtl>
hierarchy -check -top <top>
synth -top <top> -flatten -noabc
dfflibmap -liberty <liberty>
abc -liberty <liberty> -script "<abc_script>"
clean
stat -liberty <liberty>
setundef -zero
splitnets -driver
clean
write_verilog -noattr -noexpr <netlist>
```

### 7.4 Track A1 Dual-Partition Compilation and Stale-Output Protection

Because Verilator partitions work graphs across threads at compile time, `Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile` builds two separate C++20 coroutine executables during `compile_sim`: one compiled with `--threads 1` into the `single` build directory and one compiled with `--threads $(THREADS)` into `parallel_$(THREADS)`. Both `run` and `parallel_run` unconditionally remove any prior `output.mem` before launching the simulator so a silent crash cannot pass using a leftover file.

### 7.5 Track B Dual-Execution Alignment and Single-Netlist PPA Flow

Official Track B grading runs the identical `program.aec` binary, launch configuration, and memory image through both the competitor's synthesizable SystemVerilog (`aec_eval_top`) and CModel, verifying architectural equivalence and comparing final GMEM dumps against independent golden outputs. All PPA metrics (frequency, Perf per Watt, Perf per Area) are computed from a single Yosys synthesis pass mapped to ASAP7 7.5-track RVT TT NLDM v28 plus locked SRAM wrappers (`aec_sram_256x32`, `aec_sram_512x32`, `aec_sram_1024x32`, `aec_sram_256x64`) and timed once in OpenSTA at 0.7 V, 25 C, TT.

### 7.6 Track C Compiler, Runtime, and Scheduler Control Flow

- **C1**: Lowers PTX-style kernels (`T1_basic_lowering`, `T2_scalar_optimization`, and T3..T5 workloads) via register allocation, instruction scheduling, and multi-precision GEMM optimization into 128-bit AEC binaries checked on `aec-precise`.
- **C2**: `libaec.so` manages device queries, memory allocations, host-registered copies, asynchronous streams and events, kernel launches, and 10 GEMM dtypes over `libaec_device`, interacting with Python `dma_agent.py` and `kernel_agent.py` components.
- **C3**: Dispatches deep learning operators (MLP, ResNet-18, Transformer) through the C3.5 worker protocol and validates inference logits against NumPy golden arrays.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Subsystem | Configuration Parameters | Defaults and Constraints |
| :--- | :--- | :--- |
| Track A1 Makefile | `VERILATOR`, `FILELIST`, `TOP`, `THREADS`, `SIM_EXE`, `BUILD_JOBS`, `VERILATOR_CFLAGS`, `VERILATOR_FLAGS` | `THREADS=4` (`>= 1`), `BUILD_JOBS=0`, `-std=c++20 -fcoroutines`, `--timing` with non-fatal warning suppressions |
| Track A2 Cocotb | `SIM`, `WAVES`, `COCOTB_HDL_TIMEUNIT`, `COCOTB_HDL_TIMEPRECISION` | `SIM=vcs`, `WAVES=0`, `1ns`, `1ps` |
| Track A3 Tools | `run_yosys.py`: `--split`, `--flow`, `--timeout`, `--docker`, `--image`; `run_opensta.py`: `--sta-bin`, `--timeout`; Makefile: `POINT`, `CONFIG`, `OUT_DIR` | `split=public`, `flow=yosys_p1`, Yosys timeout `300s`, OpenSTA timeout `120s`, `POINT >= 1`, `CONFIG=config.json` |
| Track C2 Runtime | `CXX`, `CC`, `CXXFLAGS`, `CPPFLAGS` | `-O2 -g -std=c++17 -fPIC -Wall -Wextra -Wpedantic -ffp-contract=off`, `-pthread`, `$ORIGIN` rpath |

### Error Taxonomy and Edge Cases

- **Missing Prerequisites and Invalid Arguments**: Track A1 exits `2` on missing `SRC_DIR`, unreadable `FILELIST`, empty `TOP`, `THREADS < 1`, or missing simulation executable, and `127` when `VERILATOR` is not found; `.DELETE_ON_ERROR:` removes partial targets on recipe failure. Track A3 `synth` aborts via shell `test` assertions if any required variable is empty, `CONFIG` is unreadable, `POINT < 1`, or emitted `netlist.v` is zero bytes (`test -s`).
- **Missing Pipeline Outputs and Timeouts**: Track A1 exits `3` if `output.mem` is absent after execution. `run_opensta.py` returns `status="missing_netlist"` rather than crashing when a case has no Yosys output. Both `run_yosys.py` and `run_opensta.py` enforce explicit `subprocess` timeouts (300s and 120s).
- **Verilog Bit-Slicing Edge Cases (`run_opensta.py`)**: `const_slice` preserves exact `x` and `z` bit positions in binary literals while conservatively emitting all-`x` vectors for non-binary literals containing unknown digits; `expr_slice` handles both descending (`msb >= lsb`) and ascending (`msb < lsb`) Verilog ranges; `split_concat_items` tracks nested brace depth so inner concatenations are never split prematurely.
- **Floating-Point and Library Determinism**: Track C2 compiles with `-ffp-contract=off` to prevent compiler-dependent FMA contraction drift; Track B locks SRAM behavioral and timing sources with SHA-256 digests in `Track-B/sram/ASAP7_SRAM_LOCK.sha256`.
- **Submission Gating and Packaging Rules**: Track A2 gates coverage scoring on the 3-point verification skeleton; Track B invalidates all PPA points if basic ABI, control-flow, or memory smoke tests fail. Track B archives are capped at 2 GiB (`.tar.gz` with `.git` history), must materialize all Git LFS objects (pointer files count as missing), expand all submodules, and exclude build caches, waveform dumps, and third-party installers.
- **Offline Deployment**: Evaluation runs inside fixed Docker containers or dedicated servers with **network access disabled**; all non-standard dependencies must be vendored inside the submission.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Track A1: Reference Verilator adapter (run inside a per-case working dir with filelist.txt)
make -f Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile build
make -f Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile compile_sim THREADS=4
make -f Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile run
make -f Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile parallel_run THREADS=4

# Track A2: Public Cocotb case (example: case1)
make -f Track-A/A2-verification/testcases/A2_public_dataset/case1/Makefile SIM=vcs

# Track A3: Reference Yosys synthesis + OpenSTA timing across public benchmarks
python3 Track-A/A3-synthesis/testcases/scripts/run_yosys.py --split public --flow yosys_p1
python3 Track-A/A3-synthesis/testcases/scripts/run_opensta.py --split public

# Track B: Smoke and PPA evaluation flows
bash Track-B/ppa-flow/run_smoke.sh
bash Track-B/ppa-flow/run_sram_smoke.sh
bash Track-B/ppa-flow/run_ppa.sh

# Track C2: Build libaec.so, C11 examples, and run public grader (from directory of starter-kit Makefile)
make -j2 && make examples && make public-test && make public-cases

# Track C3: Decompress competitor model testdata
bash Track-C/C3-scheduler/testcases/release_to_competitors/decompress_testdata.sh
```

### Ordered Reimplementation Steps

1. **Bootstrap Contest Root**: Create `README.md`, `LICENSE`, `.gitignore`, `.gitattributes`, and track overview docs defining normalized scoring and offline academic-integrity policies.
2. **Build Track A EDA Harness and Benchmarks**: Implement the A1 Makefile adapter (`build`, `compile_sim`, `run`, `parallel_run`) and Verilog benchmark suite (`basic01`..`basic03`, `alu`, `axis_fifo`, `GEMM`), A2 `design.json` + Cocotb cases (`case1`..`case5`), and A3 submission Makefile, Nangate45 cell library, `LSV01`..`LSV10` designs, and `run_yosys.py` + `run_opensta.py` (including `sanitize_for_opensta` and `write_eval_sdc`).
3. **Build Track B AEC RTL Infrastructure**: Specify the 128-bit AEC ISA (`Track-B/spec.md`), pin `asap7_sram_0p0` behavioral banks with `ASAP7_SRAM_LOCK.sha256` and `asap7_sram_wrappers.sv`, implement `aec_eval_top` and `sram_smoke_top` smoke wrappers plus `run_ppa.py` and shell entry scripts, and generate the 36 public AEC testcase bundles (`case.yaml`, `build.json`, `generate.py`, `program.aec`).
4. **Build Track C Software Stack**: Package Track C1 PTX benchmarks (`kernel.ptx`, `manifest.json`) and prebuilt `aec-precise` CModel binaries; implement Track C2 `libaec.so` (`aec_runtime.h`, `aec_isa.h`, `aec_device_abi.h`, `aec_runtime.cpp`), host agents (`dma_agent.py`, `kernel_agent.py`), 6 C11 examples, and Python grading harness (`public_grade.py`, `run_all.py`, `run_case.py`); author Track C3 `C35_WORKER_PROTOCOL.md`, `decompress_testdata.sh`, and `mlp_v1` golden `.npy` tensors.
5. **Build Final U280 Integration Assets**: Author `Final/contest.md`, lock `Final/aec_runtime.h`, and ship `Final/public_model/public_cnn.py`, `Final/public_model/public_tiny_lm.py`, `Final/public_model/data/manifest.json`, and all 8 `.npz` weight and test-case files.

### Grounded Source Provenance

- **Root & Final**: `.gitattributes`, `.gitignore`, `LICENSE`, `README.md`, `Final/aec_runtime.h`, `Final/contest.md`, `Final/public_model/README.md`, `Final/public_model/public_cnn.py`, `Final/public_model/public_tiny_lm.py`, `Final/public_model/data/manifest.json`, `Final/public_model/data/public_cnn_case0.npz`, `Final/public_model/data/public_cnn_case1.npz`, `Final/public_model/data/public_cnn_case2.npz`, `Final/public_model/data/public_cnn_weights.npz`, `Final/public_model/data/public_tiny_lm_case0.npz`, `Final/public_model/data/public_tiny_lm_case1.npz`, `Final/public_model/data/public_tiny_lm_case2.npz`, `Final/public_model/data/public_tiny_lm_weights.npz`.
- **Track A**: `Track-A/README.md`, `Track-A/A1-simulator/spec.md`, `Track-A/A1-simulator/testcases/sim_public/test_interface/Makefile`, `Track-A/A1-simulator/testcases/sim_public/benchmark/GEMM/rtl/GEMM.v` (and companion GEMM RTL modules `ComputeCell_Latency.v`, `GEMM_bug.v`, `MemController.v`, `MemController_16.v`, `MultiDimMem.v`, `MultiDimMem_16.v`, `MultiDimTime.v`, `MultiDimTime_4.v`, `PE.v`, `PENetwork.v`, `PENetwork_16.v`, `Queue.v`, `StationaryOutput.v`, `SystolicInput.v`, plus `alu.v`, `axis_fifo.v`, `basic01`..`basic03` `dut.v` and `tb.v`), `Track-A/A2-verification/spec.md`, `Track-A/A2-verification/testcases/A2_public_dataset/case1/Makefile` (and `case3`, `case4`, `case5` Makefiles, `case1`..`case5` `design.json`, RTL, `case1_cocotb_top.v`, `case3_cocotb_top.v`, `case2_tb.v`), `Track-A/A3-synthesis/spec.md`, `Track-A/A3-synthesis/testcases/submission_template/Makefile`, `Track-A/A3-synthesis/testcases/scripts/run_yosys.py`, `Track-A/A3-synthesis/testcases/scripts/run_opensta.py`, `Track-A/A3-synthesis/testcases/lib/nangate45/NangateOpenCellLibrary.v`, `LSV01_epfl_priority`..`LSV10_medium_vexriscv_small` RTL and `points_train` reference netlists.
- **Track B**: `Track-B/README.md`, `Track-B/spec.md`, `Track-B/scoring.md`, `Track-B/sram/README.md`, `Track-B/sram/ASAP7_SRAM_LOCK.sha256`, `Track-B/sram/asap7_sram_wrappers.sv`, `Track-B/ppa-flow/README.md`, `Track-B/ppa-flow/run_ppa.py`, `Track-B/ppa-flow/run_ppa.sh`, `Track-B/ppa-flow/run_smoke.sh`, `Track-B/ppa-flow/run_sram_smoke.sh`, `Track-B/ppa-flow/smoke/aec_eval_top.sv`, `Track-B/ppa-flow/smoke/sram_smoke_top.sv`, `Track-B/ppa-flow/lib/asap7_sram_0p0/generated/verilog/srambank_64x4x32_6t122.v` (and `128x4x32`, `256x4x32`, `64x4x64`), `Track-B/testcases/README.md`, `Track-B/testcases/PUBLIC_CASES.txt`, `c0_smoke`, `c1_normal_simt`, and `c2_boundary_simt` bundles.
- **Track C**: `Track-C/README.md`, `Track-C/hint.md`, `Track-C/C1-compiler/spec.md`, `Track-C/C1-compiler/scoring.md`, `Track-C/C1-compiler/hint.md`, `Track-C/C1-compiler/aec-cmodel/USAGE.md`, `Track-C/C1-compiler/aec-cmodel/PUBLIC_AEC_PRECISE_COMMANDS.md`, `Track-C/C1-compiler/aec-cmodel/bin/aec-precise-linux-x86_64`, `Track-C/C1-compiler/aec-cmodel/bin/aec-precise-macos-arm64`, `Track-C/C1-compiler/testcases/README.md`, `Track-C/C1-compiler/testcases/T1_basic_lowering/kernel.ptx`, `Track-C/C1-compiler/testcases/T1_basic_lowering/manifest.json`, `Track-C/C1-compiler/testcases/T2_scalar_optimization/kernel.ptx`, `Track-C/C2-runtime/spec.md`, `Track-C/C2-runtime/starter-kit/Makefile`, `Track-C/C2-runtime/starter-kit/include/aec_device_abi.h`, `Track-C/C2-runtime/starter-kit/include/aec_isa.h`, `Track-C/C2-runtime/starter-kit/include/aec_runtime.h`, `Track-C/C2-runtime/starter-kit/src/aec_runtime.cpp`, `Track-C/C2-runtime/starter-kit/agents/dma_agent.py`, `Track-C/C2-runtime/starter-kit/agents/kernel_agent.py`, `Track-C/C2-runtime/starter-kit/cases/run_all.py`, `Track-C/C2-runtime/starter-kit/cases/run_case.py`, `Track-C/C2-runtime/starter-kit/examples/01_device_query.c`, `Track-C/C2-runtime/starter-kit/grader/public_grade.py`, `Track-C/C3-scheduler/spec.md`, `Track-C/C3-scheduler/scoring.md`, `Track-C/C3-scheduler/C35_WORKER_PROTOCOL.md`, `Track-C/C3-scheduler/testcases/README.md`, `Track-C/C3-scheduler/testcases/release_to_competitors/README.md`, `Track-C/C3-scheduler/testcases/release_to_competitors/decompress_testdata.sh`, `Track-C/C3-scheduler/testcases/release_to_competitors/docs/COMPETITOR_GUIDE.md`, `Track-C/C3-scheduler/testcases/release_to_competitors/testdata/c35/mlp_v1/input/input.npy`, `Track-C/C3-scheduler/testcases/release_to_competitors/testdata/c35/mlp_v1/input/manifest.json`, `Track-C/C3-scheduler/testcases/release_to_competitors/testdata/c35/mlp_v1/golden/logits.npy`, `Track-C/C3-scheduler/testcases/release_to_competitors/testdata/c35/mlp_v1/golden/manifest.json`.
- **Inspected Symbols**: Python functions `split_concat_items`, `expr_width`, `const_slice`, `expr_slice`, `format_verilog_expr`, `sanitize_for_opensta`, `load_cases`, `write_eval_sdc`, `run_case`, `main`, `parse_log`, `write_yosys_script`; Track B Verilog modules `aec_eval_top`, `sram_smoke_top`, `aec_sram_256x32`, `aec_sram_512x32`, `aec_sram_1024x32`, `aec_sram_256x64`, `srambank_64x4x32_6t122`, `srambank_128x4x32_6t122`, `srambank_256x4x32_6t122`, `srambank_64x4x64_6t122`; Track A1 benchmark modules `ComputeCell_Latency`, `GEMM`, `MemController`, `MemController_16`, `MultiDimMem`, `MultiDimMem_16`, `MultiDimTime`, `MultiDimTime_4`, `PE`, `PENetwork`, `PENetwork_16`, `Queue`, `StationaryOutput`, `SystolicInput`, `ALU`, `axis_fifo`, `top`, `gen_cell`, `tb2`; Nangate45 standard cells `AND2_X1`..`AND4_X4`, `ANTENNA_X1`, `AOI21_X1`..`AOI222_X4`, `BUF_X1`..`BUF_X32`, `CLKBUF_X1`..`CLKBUF_X3`, `CLKGATE_X1`, `CLKGATE_X2`, `CLKGATETST_X1`..`CLKGATETST_X8`.