# scalable-arch/SC_23-Unity-ECC — Reimplementation Specification

- **Rank**: 88
- **Repository**: `scalable-arch/SC_23-Unity-ECC`
- **URL**: https://github.com/scalable-arch/SC_23-Unity-ECC
- **Commit / Snapshot**: `082ed7ce0c1bb107f34e45b8b3861f9c9d77b85a` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`scalable-arch/SC_23-Unity-ECC` is the MIT-licensed (`LICENSE`) research artifact for the SC'23 paper *Unity ECC: Unified Memory Protection Against Bit and Chip Errors* (https://dl.acm.org/doi/abs/10.1145/3581784.3607081). It solves a core DDR5 reliability problem: combining per-chip `(136, 128)` Hamming Single Error Correction (SEC) on-die ECC (OD-ECC) with rank-level ECC (RL-ECC) without adding redundant memory devices. Unity ECC introduces a `(10, 8)` Single Symbol Correction and Double Error Correction (SSC-DEC) code that unifies single-chip failure protection and multi-chip double-bit error correction within standard 10-chip DDR5 ECC-DIMMs.

**In-scope subsystems:**
- **Algorithm 1 H-Matrix Construction**: Depth-first search (DFS) generator producing the binary `(10, 8)` SSC-DEC parity-check matrix (`H_Matrix_Unity.txt`).
- **Error Scenario Evaluation**: Two-level DDR5 OD-ECC and RL-ECC Monte Carlo fault simulator (`2_Error_Scenario/README.md`, paper Table 4).
- **Raw BER Reliability Sweep**: Empirical Detected Uncorrected Error (DUE) and Silent Data Corruption (SDC) simulator against raw bit error rates (`3_DUE_SDC_probability_Against_Raw_BER/README.md`, paper Figure 10).
- **Hardware Overhead Synthesis**: SystemVerilog RTL decoders for AMD Chipkill, syndrome checking, and Unity ECC (`4_hardware_overhead_synthesis/README.md`, paper Table 4).
- **Single-Core Performance and DRAM Energy**: Ramulator and DRAMPower modeling stack (`1_Performance_DRAMenergy/README.md`, paper Figure 7).

**Explicit non-goals and exclusions:**
- Multi-core Gem5 plus Ramulator sources (paper Figure 8) are intentionally omitted due to storage size; `1_Performance_DRAMenergy/README.md` documents only the 4-core workload mixes and IPC methodology, noting newer DDR5 support in Ramulator2 (https://github.com/CMU-SAFARI/ramulator2).
- Legacy field-failure simulators under `Not_used_Failure_probability_in_the_field/README.md` are retained for reference but excluded from the published paper results.

## 2. Tech Stack, Runtime, and Dependencies

The repository is an offline, multi-language architecture research monorepo with no network services, package managers, or external runtime daemons. Repository language composition comprises C++ (228 files), `.S` simulation output logs classified as Assembly (118 files), C (75 files), SystemVerilog and Verilog RTL (29 files), Python automation scripts (24 files), Bash scripts (21 files), GNU Make files (17 files), Fortran (10 files), and CMake (1 file).

| Layer | Language or Tool | Standard or Flags | Build Manifests and Anchors | Role |
| :--- | :--- | :--- | :--- | :--- |
| Error and BER simulators | C++ (`g++`) | `-O2`, C++ STL | `2_Error_Scenario/Conservative_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile` | Two-level DDR5 ECC Monte Carlo reliability evaluation |
| H-matrix generator | C++ (`g++`), Python | C++ STL, Python | `Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp`, `Algorithm1_H_Matrix_Construction/run.py` | DFS construction of `(10, 8)` SSC-DEC binary H-matrix |
| DRAM energy model | C++ (`g++`), Make, CMake | C++11 STL | `1_Performance_DRAMenergy/Single_core/DRAMPower/CMakeLists.txt`, `1_Performance_DRAMenergy/Single_core/DRAMPower/Makefile` | Command-level DRAM power and energy accounting |
| DRAM cycle simulator | C++ (`g++`), Make | C++11 STL | `1_Performance_DRAMenergy/Single_core/Ramulator/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp` | Cycle-accurate DRAM timing simulation and trace generation |
| Decoder hardware RTL | SystemVerilog (`.sv`) | IEEE 1800 | `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DECISION.sv`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/AMDCHIPKILL_DECODER.sv` | Synthesizable ECC decoder datapaths for area and timing overhead |
| Experiment runners | Python (`python`) | Python standard library | `2_Error_Scenario/Conservative_on/run.py`, `2_Error_Scenario/Conservative_on/get_result.py` | Batch job execution and `.S` log aggregation |
| Field-failure suite | C++ (`g++`) | `-O3 -g -std=c++11` | `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/Makefile` | Legacy system-level fault-rate simulation harness |

Core C++ components rely solely on standard library headers (`<algorithm>`, `<cassert>`, `<cmath>`, `<cstdint>`, `<fstream>`, `<functional>`, `<iostream>`, `<random>`, `<sstream>`, `<string>`, `<vector>`). Trace-generation sub-builds inside Ramulator use GNU Make via `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/Simpoint3.2/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/Simpoint3.2/analysiscode/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/src/makefile`, and `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/src/PinPoints/makefile`.

## 3. Architecture, Directory Layout, and Module Structure

The codebase is organized as six decoupled evaluation suites plus root documentation and the precomputed binary Unity ECC matrix. Each suite owns its own build scripts, inputs, and `.S` result artifacts without a root meta-build.

| Suite | Representative Files (`referenced_paths`) | Architectural Responsibility |
| :--- | :--- | :--- |
| Root Artifacts | `README.md`, `LICENSE`, `H_Matrix_Unity.txt` | Paper-to-directory index, MIT license, binary `(10, 8)` SSC-DEC parity-check matrix |
| Performance and Energy (DRAMPower) | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parameter.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parametrisable.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemorySpecification.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemArchitectureSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemTimingSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemPowerSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemBankWiseParams.cc` | Typed XML parameter ingestion, dual-voltage-domain power specs, bank-wise and PASR configs, extended DDR5 `CCD_L_WR` timing spec |
| Performance and Energy (DRAMPower Core) | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/TraceParser.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemCommand.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CommandAnalysis.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CAHelpers.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CmdHandlers.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc` | CSV trace parsing, windowed auto-precharge expansion, DRAM bank finite-state cycle accounting, energy and power computation |
| Performance and Energy (Ramulator) | `1_Performance_DRAMenergy/README.md`, `1_Performance_DRAMenergy/Single_core/README.md`, `1_Performance_DRAMenergy/Single_core/Ramulator/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp` | DRAM timing state machines (e.g., `ALDRAM`), trace generator Makefiles, 4-core workload specification |
| Error Scenarios | `2_Error_Scenario/README.md`, `2_Error_Scenario/Conservative_on/Fault_sim.cpp`, `2_Error_Scenario/Conservative_on/Makefile`, `2_Error_Scenario/Conservative_on/run.py`, `2_Error_Scenario/Conservative_on/get_result.py`, `2_Error_Scenario/Restrained_on/Makefile`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_CHIPKILL_NE.S`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_DE_NE.S` | DDR5 `(136, 128)` OD-ECC plus `[10, 8]` RL-ECC fault evaluation across Conservative and Restrained decoding modes |
| Raw BER Sweep | `3_DUE_SDC_probability_Against_Raw_BER/README.md`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-2.S`, `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/HSIAO_AMDCHIPKILL_BER_10^-3.S` | DUE and SDC rate measurement against raw bit error rates (`10^-2`, `10^-3`, and sweep points) |
| Hardware Synthesis RTL | `4_hardware_overhead_synthesis/README.md`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/AMDCHIPKILL_DECODER.sv`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/ERROR_INFORMATION.sv`, `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/ERROR_FLAG.sv`, `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/GFMULT.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DECISION.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DE_CORRECTOR.sv` | Synthesizable SystemVerilog decoders comparing AMD Chipkill, standalone syndrome check, and Unity ECC |
| H-Matrix Construction | `Algorithm1_H_Matrix_Construction/README.md`, `Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp`, `Algorithm1_H_Matrix_Construction/run.py`, `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt`, `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt` | Galois field primitive polynomial tables and DFS search constructing `H_Matrix_Unity.txt` |
| Field Failure (Unused) | `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/main.cc` | Six standalone fault-rate simulators testing `AMDCHIPKILL80b` and `SECDED40b` with periodic scrubbing |

## 4. Entry Points and Execution Flow

Each subsystem exposes a dedicated batch CLI entry point or library pipeline:

1. **H-Matrix Construction Flow**: `Algorithm1_H_Matrix_Construction/run.py` drives the compiled binary built from `Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp`. It loads irreducible primitive polynomials from `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt` and `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt`, executes backtracking search over column candidates, and outputs a binary `(10, 8)` SSC-DEC parity-check matrix equivalent to `H_Matrix_Unity.txt`.
2. **Error Scenario Simulation Flow**: `2_Error_Scenario/Conservative_on/Makefile` and `2_Error_Scenario/Restrained_on/Makefile` compile `Fault_sim_start` from `2_Error_Scenario/Conservative_on/Fault_sim.cpp` (and its Restrained counterpart). `2_Error_Scenario/Conservative_on/run.py` invokes `Fault_sim_start` across ECC and error-pattern combinations, writing `.S` telemetry files (`2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_CHIPKILL_NE.S`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_DE_NE.S`), which `2_Error_Scenario/Conservative_on/get_result.py` parses into summary tables.
3. **Raw BER Sweep Flow**: `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile` and `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/Makefile` build `Reliability_Against_Raw_BER_sim_start`, which injects random bit errors at parameterized raw BERs and records outcome counts into `.S` files (`3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-2.S`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-3.S`, and corresponding Restrained logs).
4. **DRAMPower Trace Analysis Flow**: `TraceParser::parseFile` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/TraceParser.cc`) streams lines into `TraceParser::parseLine`, buffers commands per window, and hands them to `CommandAnalysis::getCommands` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/CommandAnalysis.cc`). `getCommands` merges carried-over `next_window_cmd_list`, splits auto-precharge commands, sorts via `commandSorter`, and calls `CommandAnalysis::evaluateCommands`, which dispatches to handlers in `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CmdHandlers.cc`. Finally, `MemoryPowerModel::power_calc` and `MemoryPowerModel::power_print` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc`) compute and format energy totals.
5. **Ramulator DRAM Initialization Flow**: Instantiating `ALDRAM` (`1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp`) sets `org_entry`, `speed_entry` (default `Temp::COLD`), and `read_latency`, then binds timing and transition tables via `init_speed`, `init_prereq`, `init_rowhit`, `init_lambda`, and `init_timing`.
6. **Field-Failure Simulation Entry Points**: Each of the six `main.cc` entry points (`Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/main.cc`) validates `argc >= 5`, seeds `srand(atoi(argv[3]))`, switches on `ECCID = atoi(argv[1])` to construct `DomainGroupDDR` and an `ECC` subclass (`AMDCHIPKILL80b` or `SECDED40b`), instantiates `TesterSystem` and `PeriodicScrubber(8)`, invokes `tester->test(dg, ecc, scrubber, atol(argv[2]), filePrefix, argc - 5, faults)`, and deletes `tester` and `scrubber`.

## 5. Core Data Models, Schemas, and State

### 5.1 DDR5 ECC-DIMM Physical and Codeword Hierarchy

From `2_Error_Scenario/README.md`, every reliability simulation models a single-rank DDR5 ECC-DIMM sub-channel:
- **Physical geometry**: 1 rank, 10 x4 DRAM chips (8 data chips, 2 parity chips), 4 DQ pins per chip, 40-bit beat width, burst length `BL = 16`.
- **Internal OD-ECC codeword (per chip)**: 136 bits composed of 128 data bits plus 8 OD-ECC parity bits protected by a `(136, 128)` Hamming SEC code (JEDEC JESD79-5B). OD-ECC redundancy never leaves the chip boundary.
- **External RL-ECC transfer blocks**: Because DDR5 x4 internal prefetch produces 128 data bits per chip while a burst-16 cacheline fetch consumes 64 bits per chip, each chip's post-OD-ECC 128-bit output splits into **two** memory transfer blocks. Each transfer block carries 64 B cacheline data plus 16 B redundancy (80 B total), decoded by bundling two 40-bit beats into an `(80, 64)` RL-ECC codeword over `[10, 8]` symbols.
- **Codeword invariants**: Because Hamming SEC, Reed-Solomon Chipkill, and Unity ECC are linear codes, error syndromes are independent of the payload; all 10 chips initialize to the all-zero codeword (`0` across all 136 bits per chip), eliminating encoding overhead. Outcomes obey strict severity ordering: `NE < CE < DUE < SDC`.

```text
DDR5_Subchannel_Model:
  chips[0..9]: bit[136]          # 8 data + 2 parity x4 chips; 128b data + 8b OD-ECC
  post_odecc[0..9]: bit[128]     # 8b OD-ECC parity stripped inside each chip
  transfer_block[0..1]: bit[640] # two 64B+16B blocks = 80B each (10 chips * 64b)
  rlecc_codeword: (80, 64)       # bundled two 40b beats per [10, 8] codeword
  outcome_rank: {NE: 0, CE: 1, DUE: 2, SDC: 3}
  trial_result = max(outcome(transfer_block[0]), outcome(transfer_block[1]))

DRAMPower_CommandAnalysis_State:
  memSpec: {memArchSpec, memTimingSpec, memPowerSpec, memoryType, id}
  bank_state[0..nbrOfBanks-1]: {BANK_PRECHARGED, BANK_ACTIVE}
  activation_cycle[0..nbrOfBanks-1], first_act_cycle_banks[0..nbrOfBanks-1]: int64
  per_bank_counts: {acts, pres, reads, writes, actcycles, refb}[nbrOfBanks]
  global_state: {mem_state, actcycles, idlecycles_act, f_act_pdcycles, pup_act_cycles}
  next_window_cmd_list: vector<MemCommand> # deferred auto-precharge commands
```

### 5.2 Field-Failure `DomainGroupDDR` Configuration Matrix

All six `Not_used_Failure_probability_in_the_field` entry points fix `DIMMcnt = 4`, `domainsPerGroup = DIMMcnt / 2` (2), `ranksPerDomain = 2`, `pinsPerDevice = 4`, and `PeriodicScrubber(8)`, varying ECC ID, device count, and block height:

| Entry Point (`main.cc`) | Valid `ECCID` | `devicesPerRank` | `blkHeight` | ECC Instance | Output `filePrefix` Pattern |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/main.cc` | `1` | `10` | `34` | `AMDCHIPKILL80b` | `010.4x10.AMDCHIPKILL.<seed>` |
| `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/main.cc` | `1` | `8` | `34` | `AMDCHIPKILL80b` | `010.4x10.AMDCHIPKILL.<seed>` |
| `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/main.cc` | `1` | `10` | `32` | `AMDCHIPKILL80b` | `010.4x10.AMDCHIPKILL.<seed>` |
| `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/main.cc` | `0` | `10` | `16` | `SECDED40b` | `010.4x10.SECDED.<seed>` |
| `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/main.cc` | `1` | `10` | `32` | `AMDCHIPKILL80b` | `010.4x10.AMDCHIPKILL.<seed>` |
| `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/main.cc` | `1` | `10` | `32` | `AMDCHIPKILL80b` | `010.4x10.AMDCHIPKILL.<seed>` |

Block height `34` encodes 32 data beats plus 2 OD-ECC parity beats (`34 * 4 = 136` bits per x4 chip), `32` omits OD-ECC (`128` bits), and `16` represents half-width SECDED burst blocks (`64` bits).

### 5.3 DRAMPower Specification, Bank-Wise, and Ramulator `ALDRAM` Models

- **`Parameter` and `Parametrisable`**: `Parameter` stores `(id, type, value)` strings (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parameter.cc`). `Parametrisable` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parametrisable.cc`) stores an ordered `vector<Parameter>` allowing duplicate IDs addressed by zero-based occurrence `index`.
- **`MemorySpecification` hierarchy**: `MemorySpecification::processParameters` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemorySpecification.cc`) resolves `memoryId` and `memoryType` (default `"DDR3"`), populating `MemArchitectureSpec` (`nbrOfBanks`, `nbrOfRanks`, `nbrOfBankGroups`, `dataRate`, `burstLength`, `nbrOfColumns`, `nbrOfRows`, `width`, `dll`, `twoVoltageDomains`, `termination`), `MemTimingSpec` (`clkMhz`, `RC`, `RCD`, `CCD`, `CCD_S`, `CCD_L`, extended `CCD_L_WR`, `RRD`, `RRD_S`, `RRD_L`, `FAW`, `TAW`, `WTR`, `WTR_S`, `WTR_L`, `RL`, `WL`, `DQSCK`, `WR`, `RTP`, `AL`, `RAS`, `RP`, `XP`), and `MemPowerSpec` (dual-voltage-domain currents `idd0`, `idd02`, `idd2p0`, `idd2p02`, `idd2p1`, `idd2p12`, `idd2n`, `idd2n2`, `idd3p0`, `idd3p02`, `idd3p1`, `idd3p12`, `idd3n`, `idd5`, `idd6`, plus `capacitance`, `ioPower`, `wrOdtPower`, `termRdPower`, `termWrPower`).
- **`MemBankWiseParams`**: Holds `bwPowerFactRho` (default `100`), `bwPowerFactSigma` (default `100`), `bwMode` (default `false`), `flgPASR` (default `false`), and `activeBanks` populated by `pasrMode` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemBankWiseParams.cc`).
- **`MemCommand`**: Stores `(MemCommand::cmds type, unsigned bank, int64_t timestamp)` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemCommand.cc`).
- **`ALDRAM`**: Defines `ALDRAM::Org` and `ALDRAM::Speed` enums, `org_entry`, `speed_entry`, `read_latency = speed_entry.nCL + speed_entry.nBL`, and rank states `PowerUp`, `ActPowerDown`, `PrePowerDown`, and `SelfRefresh` (`1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository exposes no HTTP servers, REST routes, RPC services, or network protocols. All external boundaries consist of CLI executables, C++ library interfaces, structured text files, and SystemVerilog RTL module interfaces.

### 6.1 CLI Commands and Exit Codes

| Executable or Script | Invocation Contract | Arguments and Semantics | Exit Codes |
| :--- | :--- | :--- | :--- |
| `Fault_sim_start` (`2_Error_Scenario/Conservative_on/Makefile`) | Invoked directly or via `2_Error_Scenario/Conservative_on/run.py` | Reads OD-ECC H-matrix, runs configured error scenarios, writes `.S` logs | `0` on completion |
| `2_Error_Scenario/Conservative_on/get_result.py` | `python get_result.py` | Aggregates `.S` output files into Table 4 NE, CE, DUE, and SDC summaries | `0` on completion |
| `Reliability_Against_Raw_BER_sim_start` (`3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile`) | Compiled binary execution | Evaluates raw BER points (such as `10^-2` and `10^-3`) into `.S` files | `0` on completion |
| `Algorithm1_H_Matrix_Construction/run.py` | `python run.py` | Launches DFS solver from `Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp` | `0` on completion |
| `test.out` (`Not_used_Failure_probability_in_the_field/*/Makefile` variants) | `test.out <ECCID> <runCnt> <RandomSeed> <FaultType1> [...]` | `ECCID`: `1` (AMDCHIPKILL variants) or `0` (`DDR5_RAW_SECDED`); `runCnt`: `long`; `RandomSeed`: `int`; `FaultType*`: fault model strings | `0` on success; `1` if `argc < 5` or invalid `ECCID` |

### 6.2 Core C++ Library API Contracts (DRAMPower and Ramulator)

| Class or Namespace | Exact Signature | Source File | Contract |
| :--- | :--- | :--- | :--- |
| `TraceParser` | `DRAMPower::MemCommand parseLine(std::string line)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/TraceParser.cc` | Parses CSV `<timestamp>,<cmd_name>,<bank>` into `MemCommand` |
| `TraceParser` | `void parseFile(MemorySpecification memSpec, std::ifstream& trace, int window)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/TraceParser.cc` | Streams command trace in `window`-sized batches |
| `CommandAnalysis` | `void getCommands(std::vector<MemCommand>& list, bool lastupdate, int64_t timestamp)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CommandAnalysis.cc` | Expands auto-precharge commands, sorts, and evaluates a window |
| `CommandAnalysis` | `int64_t timeToCompletion(MemCommand::cmds type)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CAHelpers.cc` | Returns completion latency offset in clock cycles for `RD`, `WR`, `ACT` |
| `MemCommand` | `int64_t getPrechargeOffset(const MemorySpecification& memSpec, MemCommand::cmds type) const` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemCommand.cc` | Computes auto-precharge cycle offset for `RDA` and `WRA` |
| `MemoryPowerModel` | `void power_calc(const MemorySpecification& memSpec, const CommandAnalysis& c, int term, const MemBankWiseParams& bwPowerParams)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc` | Computes per-bank and total DRAM energy and average power |
| `MemoryPowerModel` | `void power_print(const MemorySpecification& memSpec, int term, const CommandAnalysis& c, bool bankwiseMode) const` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc` | Prints detailed energy and power breakdowns |
| `EnergyDomain` | `double calcTivEnergy(int64_t cycles, double current) const` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc` | Computes energy from cycle count, current, and domain voltage |
| `DRAMPower` | `ostream& operator<<(ostream& os, const Parameter& parameter)` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parameter.cc` | Serializes `<parameter id="..." type="..." value="..." />` XML |
| `Parametrisable` | `Parameter getParameter(const string& id, unsigned int index) const` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parametrisable.cc` | Retrieves `index`-th parameter matching `id` |
| `MemBankWiseParams` | `bool isBankActiveInPasr(const unsigned bankIdx) const` | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemBankWiseParams.cc` | Tests whether `bankIdx` remains active under PASR |
| `ALDRAM` | `void aldram_timing(Temp current_temperature)` | `1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp` | Updates active timing entries for target operating temperature |

### 6.3 File Formats and Hardware RTL Module Interfaces

- **DRAMPower Trace CSV**: Comma-delimited rows `<int64_timestamp>,<command_mnemonic>,<bank_id>` parsed by `TraceParser::parseLine`; command names map via `MemCommand::getTypeFromName`.
- **DRAMPower XML Parameters**: `<parameter id="..." type="..." value="..." />`; `Parameter::getUIntValue` and `Parameter::getSizeTValue` auto-detect `0x`-prefixed hexadecimal literals and otherwise parse decimal.
- **Matrix and Polynomial Inputs**: `H_Matrix_Unity.txt` stores the binary `(10, 8)` SSC-DEC parity-check matrix; `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt` and `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt` provide Galois field generator polynomials.
- **Simulation `.S` Logs**: Named by ECC, error pattern, BER, or seed (e.g., `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_DE_NE.S`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-2.S`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/Correct.S`).
- **SystemVerilog RTL Modules**: Baseline Chipkill (`4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/AMDCHIPKILL_DECODER.sv`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/ERROR_INFORMATION.sv`), shared syndrome primitives (`4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/GFMULT.sv`, `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/ERROR_FLAG.sv`), and Unity ECC decoder blocks (`4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DECISION.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DE_CORRECTOR.sv`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Two-Level DDR5 Error-Scenario Evaluation

Implemented in `2_Error_Scenario/Conservative_on/Fault_sim.cpp` and specified in `2_Error_Scenario/README.md`, each Monte Carlo run evaluates a configured combination of OD-ECC (`None` or `(136, 128)` Hamming SEC), RL-ECC (`None`, `[10, 8]` Reed-Solomon Chipkill, or `[10, 8]` Unity ECC), decoding mode (`Conservative_on` vs `Restrained_on`), and error scenario (`SE`, `SE+SE`, `DE`, `CHIPKILL`, and multi-chip combinations such as `CHIPKILL+DE` and `CHIPKILL+CHIPKILL`):

```text
load_odecc_h_matrix()
configure_output_S_file(ecc_cfg, scenario_cfg)
counts = {NE: 0, CE: 0, DUE: 0, SDC: 0}

for trial in 1..num_trials:
    chips[0..9] = zero_bits(136)                  # linear code: all-zero valid codeword
    inject_scenario_errors(chips, scenario_cfg)   # SE, DE, SE+SE, or <=136b CHIPKILL
    for c in 0..9:
        if odecc_enabled:
            odecc_hamming_sec_decode(chips[c])    # (136, 128) SEC; may miscorrect >=2b
        chip_data[c] = chips[c][0..127]           # strip 8b internal OD-ECC redundancy

    # DDR5 x4 prefetch splits 128b per chip across two 64b cacheline transfer blocks
    for blk in {0, 1}:
        block_cw = pack_two_beat_rlecc_blocks(chip_data, blk)   # (80, 64) RL-ECC
        res[blk] = rlecc_decode(block_cw, rl_mode, policy)      # NE, CE, DUE, or SDC
        if res[blk] != DUE and any_nonzero_data_bit(block_cw):
            res[blk] = SDC                                      # residual unflagged error
    counts[max_severity(res[0], res[1])] += 1     # NE < CE < DUE < SDC
write_results_S(counts)
```

Key algorithmic rules:
- **OD-ECC miscorrection amplification**: When a chip experiences a double-bit error (`DE`) or chip failure (`CHIPKILL`), `(136, 128)` Hamming SEC can miscorrect a third bit before stripping its 8 parity bits, creating multi-bit patterns handed to RL-ECC.
- **Conservative vs Restrained Unity ECC**: Both variants decode `[10, 8]` SSC-DEC syndromes against the Unity ECC H-matrix (`H_Matrix_Unity.txt`). Conservative mode applies stricter syndrome validation before attempting double-bit correction to suppress SDC in favor of DUE, whereas Restrained mode trades boundary DUE coverage against correction aggressiveness; both suites (`2_Error_Scenario` and `3_DUE_SDC_probability_Against_Raw_BER`) build separate binaries for each policy.
- **Raw BER Sweep (`3_DUE_SDC_probability_Against_Raw_BER`)**: Replaces discrete scenario injection with independent per-bit random flips at target raw BER (such as `10^-2` and `10^-3`) across all 10 chips, reusing the same two-level OD-ECC and RL-ECC pipeline to tally empirical DUE and SDC probabilities.

### 7.2 Algorithm 1: DFS-Based `(10, 8)` SSC-DEC H-Matrix Construction

`Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp` constructs the Unity ECC parity-check matrix (`H_Matrix_Unity.txt`) using Galois field primitive polynomials from `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt` and `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt`:
1. Represent the `[10, 8]` code over 10 chip symbols (8 data, 2 parity) with two parity-check symbol rows.
2. Recursively assign candidate field multipliers per column via depth-first search with backtracking.
3. At each DFS node, verify SSC-DEC syndrome disjointness: (a) every non-zero single-symbol error syndrome across any of the 10 chips is unique and non-zero, (b) every double-bit error syndrome spanning two distinct chips is non-zero and distinct from all single-symbol syndromes and from every other double-bit syndrome, enabling unified decoding.
4. Prune invalid branches immediately and emit the binary expansion of a valid parity-check matrix (`H_Matrix_Unity.txt`), allowing binary XOR syndrome calculation without full Reed-Solomon polynomial division.

### 7.3 Hardware Decoder Control Flow

In `4_hardware_overhead_synthesis`, decoder RTL separates syndrome generation from error resolution:
- `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/GFMULT.sv` multiplies received symbols by H-matrix coefficients over the Galois field, and `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/ERROR_FLAG.sv` OR-reduces syndrome bits to assert an error flag.
- Baseline AMD Chipkill (`4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/ERROR_INFORMATION.sv`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/AMDCHIPKILL_DECODER.sv`) resolves single-symbol location and error magnitude.
- Unity ECC (`4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DECISION.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DE_CORRECTOR.sv`) arbitrates whether a non-zero syndrome matches a single-symbol failure (correcting the chip symbol), a valid double-bit error pattern (invoking `DE_CORRECTOR.sv`), or an uncorrectable syndrome (raising DUE).

### 7.4 DRAMPower Command State Machine and Energy Calculation

DRAMPower processes windowed DRAM traces deterministically across `CommandAnalysis.cc`, `CAHelpers.cc`, `CmdHandlers.cc`, and `MemoryPowerModel.cc`:

```text
CommandAnalysis::getCommands(list, lastupdate, timestamp):
    prepend next_window_cmd_list to list; clear next_window_cmd_list
    for cmd in list:
        if cmd.type == ACT:
            activation_cycle[cmd.bank] = cmd.timestamp
        elif cmd.type in {RDA, WRA}:
            offset = cmd.getPrechargeOffset(memSpec, cmd.type)
            cmd.setType(cmd.typeWithoutAutoPrechargeFlag()) # RDA->RD, WRA->WR
            schedule_synthetic_PRE(cmd.bank, cmd.timestamp + offset) # defer if > window
    sort(list, commandSorter)
    evaluateCommands(list) # dispatch ACT, RD, WR, PRE, PREA, REF, REFB, PDN, PUP, SR
```

- **Completion and idle accounting (`CAHelpers.cc`, `CommandAnalysis.cc`)**:
  - `timeToCompletion(RD)` = `RL + DQSCK + 1 + (burstLength / dataRate)`.
  - `timeToCompletion(WR)` = `WL + (burstLength / dataRate) + WR`.
  - `idle_act_update` computes `end_read_op`, `end_write_op`, and `end_act_op` as `latest_op_cycle + timeToCompletion(op) - 1`, adding `max(0, timestamp - max(end_read_op, end_write_op, end_act_op))` to `idlecycles_act`.
- **Bank and power-down transitions (`CmdHandlers.cc`)**:
  - `handleAct`: increments `numberofactsBanks[bank]` only when `isPrecharged(bank)`; when `nActiveBanks() == 0`, closes the precharge interval.
  - `handlePre`: decrements active bank count only when `bank_state[bank] == BANK_ACTIVE`, closing active cycles when the last active bank precharges.
  - `handleRefB`: requires `isPrecharged(bank)`, increments `numberofrefbBanks[bank]`, and adds `RAS + RP` cycles to `actcyclesBanks[bank]`.
  - `handlePupAct`: on `MS_PDN_F_ACT`, adds `zero_guard(timestamp - pdn_cycle, ...)` to `f_act_pdcycles`, adds `t.XP` to `pup_act_cycles`, updates `latest_act_cycle`, and restores saved bank states; handles `MS_PDN_S_ACT` similarly for slow exit.
- **Energy computation (`MemoryPowerModel.cc`)**: `power_calc` allocates per-bank arrays (`act_energy_banks`, `pre_energy_banks`), evaluates self-refresh energy globally (`engy_sref`) or per-bank with PASR filtering (`engy_sref_banks` querying `MemBankWiseParams::isBankActiveInPasr`), calculates IO and termination energy (`io_term_power`, `calcIoTermEnergy`), and computes voltage-domain energy via `EnergyDomain::calcTivEnergy(cycles, current)`.
- **Ramulator `ALDRAM` prerequisites (`ALDRAM.cpp`)**: Rank-level `Command::RD` prerequisite returns `Command::MAX` in `PowerUp`, `Command::PDX` in `ActPowerDown` or `PrePowerDown`, and `Command::SRX` in `SelfRefresh`.
- **Multi-core IPC metric (`1_Performance_DRAMenergy/README.md`)**: Across 9 four-core SPEC CPU2006 mixes (`mix1` through `mix4` low-intensity, `mix5` and `mix6` medium, `mix7` through `mix9` high, combining low apps `bzip2`, `GCC`, `dealII`, `omnetpp`, `wrf`, `xalancbmk` with high apps `mcf`, `cactusADM`, `leslie3d`, `libquantum`), system IPC is the unweighted arithmetic mean of the 4 individual per-core IPCs rather than aggregate instructions divided by total cycles.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Matrix

| Mechanism | Location | Parameters and Defaults |
| :--- | :--- | :--- |
| Compiler build flags | `2_Error_Scenario/Conservative_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile` | `CC=g++`, `CFLAGS=-O2` |
| Field-failure build flags | `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/Makefile` (and sibling 5 Makefiles) | `g++ -O3 -g -std=c++11 *.cc -o test.out` |
| Compile-time macros | `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/main.cc` (and sibling 5 `main.cc`) | `#define AGECC` enabled, `#define BAMBOO` disabled, `DIMMcnt = 4` (with `100000` commented out) |
| DRAMPower XML specs | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemorySpecification.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemTimingSpec.cc` | `memoryType` defaults to `"DDR3"`; architecture fields default to `1`; timing fields including `CCD_L_WR` default to `0`; IDD currents default to `0.0` |
| Bank-wise power params | `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemBankWiseParams.cc` | `bwPowerFactRho = 100`, `bwPowerFactSigma = 100`, `bwMode = false`, `flgPASR = false` |
| Editor associations | `2_Error_Scenario/.vscode/settings.json`, `Not_used_Failure_probability_in_the_field/.vscode/settings.json` | Maps extensionless C++ STL headers (`vector`, `array`, `random`, `string_view`, `*.tcc`) to `cpp` |

### 8.2 Error Handling Taxonomy and Boundary Conditions

- **CLI validation failures**: Field-failure `main` prints usage when `argc < 5` and prints `"Invalid ECC ID"` on unrecognized `ECCID`, terminating immediately with `exit(1)`.
- **DRAMPower trace warnings (non-fatal)**: `printWarningIfPoweredDown` (triggers when `mem_state != 0`), `printWarningIfActive`, and `printWarningIfNotActive` emit command type, timestamp, and bank to `cerr`. Out-of-state commands (`ACT` on active bank, `PRE` on precharged bank, `REFB` on active bank) are skipped rather than aborting.
- **Cycle delta underflow**: `zero_guard` (`1_Performance_DRAMenergy/Single_core/DRAMPower/src/CmdHandlers.cc`) guards against negative `timestamp - pdn_cycle` intervals, logging a warning and clamping to `0`.
- **Missing specification keys**: `Parametrisable::getParameter` dumps all stored parameters to `cerr` when a requested `(id, index)` pair is absent.
- **Ramulator state invariants**: Unrecognized rank states inside `ALDRAM::init_prereq` fail fast via `assert(false)`.

### 8.3 Edge Cases and Deployment Characteristics

- **Monte Carlo variance**: As documented in `2_Error_Scenario/README.md`, randomized error injection produces minor statistical discrepancies between runs compared against checked-in `.S` reference files; exact reproducibility requires fixing the PRNG seed (as in `srand(atoi(argv[3]))` in the field-failure binaries).
- **DDR5 x4 two-block worst-case boundary**: Because one 136-bit per-chip OD-ECC codeword yields two 64-bit cacheline transfer blocks, a single trial can register `CE` on one block and `DUE` or `SDC` on the other; evaluators must always classify by the stricter outcome (`max_severity`).
- **Legacy `main.cc` quirks**: All six `Not_used_Failure_probability_in_the_field` `main.cc` files allocate `std::string faults[argc-5]` using GCC variable-length arrays (non-standard C++11), omit `delete dg` and `delete ecc` before exit, and `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/main.cc` constructs `devicesPerRank = 8` while retaining the filename prefix `010.4x10.AMDCHIPKILL.<seed>`.
- **Deployment model**: Pure local workstation or HPC batch execution; no containers, CI pipelines, or network listeners. RTL synthesis requires a standard commercial or open-source SystemVerilog synthesis suite.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands

```bash
# 1. Error Scenario suite (run in directory of 2_Error_Scenario/Conservative_on/Makefile)
make clean && make && python run.py && python get_result.py

# 2. Raw BER suite (run in directory of 3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile)
make clean && make

# 3. H-Matrix Construction (run in directory of Algorithm1_H_Matrix_Construction/run.py)
python run.py

# 4. DRAMPower library and unit test (directories of DRAMPower Makefile and libdrampowertest Makefile)
make # in directory of 1_Performance_DRAMenergy/Single_core/DRAMPower/Makefile
make # in directory of 1_Performance_DRAMenergy/Single_core/DRAMPower/test/libdrampowertest/Makefile

# 5. Ramulator simulator (run in directory of 1_Performance_DRAMenergy/Single_core/Ramulator/Makefile)
make

# 6. Field-failure harness (run in directory of Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/Makefile)
make # produces test.out; invoke test.out with args: <ECCID> <runCnt> <RandomSeed> <FaultType...>
```

Repeat steps 1 and 2 in the directories of `2_Error_Scenario/Restrained_on/Makefile` and `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/Makefile` to verify Restrained decoding policies.

### 9.2 Ordered Reimplementation Steps

1. **Galois Field and Algorithm 1 Solver**: Implement GF(2^8) and GF(2^16) arithmetic using `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt` and `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt`, then build the DFS backtracking search (`Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp`) verifying SSC-DEC syndrome disjointness to reproduce `H_Matrix_Unity.txt`.
2. **Two-Level DDR5 Reliability Simulator**: Reimplement `2_Error_Scenario/Conservative_on/Fault_sim.cpp` with all-zero 136-bit chip initialization, scenario error injection, `(136, 128)` Hamming SEC OD-ECC, 128-bit to dual 64-bit transfer-block splitting, `[10, 8]` Chipkill, and Unity ECC (Conservative and Restrained modes). Validate against `.S` baselines (`2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_CHIPKILL_NE.S`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_DE_NE.S`).
3. **Raw BER Sweep Simulator**: Reuse the two-level decoder with i.i.d. per-bit Bernoulli error injection across raw BER values (`10^-2`, `10^-3`, and lower) matching the Conservative and Restrained `.S` logs under `3_DUE_SDC_probability_Against_Raw_BER/README.md`.
4. **SystemVerilog RTL Decoders**: Implement `GFMULT.sv`, `ERROR_FLAG.sv`, `ERROR_INFORMATION.sv`, `AMDCHIPKILL_DECODER.sv`, `DECISION.sv`, and `DE_CORRECTOR.sv` enforcing identical syndrome equations to `H_Matrix_Unity.txt` and synthesize for area, latency, and power comparison.
5. **DRAMPower and Ramulator Integration**: Implement the `Parametrisable` specification tree (including `CCD_L_WR` in `MemTimingSpec`), `TraceParser`, windowed `CommandAnalysis` with auto-precharge expansion, `CmdHandlers`, and `MemoryPowerModel`, then validate using `1_Performance_DRAMenergy/Single_core/DRAMPower/test/libdrampowertest/Makefile` alongside Ramulator (`1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp`).
6. **Optional Field-Failure Harness**: If reproducing legacy experiments, implement `DomainGroupDDR`, `AMDCHIPKILL80b`, `SECDED40b`, `PeriodicScrubber`, and `TesterSystem` matching the six `main.cc` CLI contracts in `Not_used_Failure_probability_in_the_field/README.md`.

### Grounded Source Provenance

- **Inspected Root and Documentation Files**: `README.md`, `LICENSE`, `H_Matrix_Unity.txt`, `1_Performance_DRAMenergy/README.md`, `1_Performance_DRAMenergy/Single_core/README.md`, `2_Error_Scenario/README.md`, `3_DUE_SDC_probability_Against_Raw_BER/README.md`, `4_hardware_overhead_synthesis/README.md`, `Algorithm1_H_Matrix_Construction/README.md`, `Not_used_Failure_probability_in_the_field/README.md`.
- **Inspected Build and Config Files**: `1_Performance_DRAMenergy/Single_core/DRAMPower/CMakeLists.txt`, `1_Performance_DRAMenergy/Single_core/DRAMPower/Makefile`, `1_Performance_DRAMenergy/Single_core/DRAMPower/test/libdrampowertest/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/Simpoint3.2/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/Simpoint3.2/analysiscode/Makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/src/PinPoints/makefile`, `1_Performance_DRAMenergy/Single_core/Ramulator/trace_generator/src/makefile`, `2_Error_Scenario/.vscode/settings.json`, `2_Error_Scenario/Conservative_on/Makefile`, `2_Error_Scenario/Restrained_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/Makefile`, `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/Makefile`, `Not_used_Failure_probability_in_the_field/.vscode/settings.json`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/Makefile`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/Makefile`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/Makefile`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/Makefile`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/Makefile`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/Makefile`.
- **Inspected Source, RTL, and Artifact Files**: `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CAHelpers.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CmdHandlers.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/CommandAnalysis.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemArchitectureSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemBankWiseParams.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemCommand.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemPowerSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemTimingSpec.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemoryPowerModel.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/MemorySpecification.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parameter.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/Parametrisable.cc`, `1_Performance_DRAMenergy/Single_core/DRAMPower/src/TraceParser.cc`, `1_Performance_DRAMenergy/Single_core/Ramulator/src/ALDRAM.cpp`, `2_Error_Scenario/Conservative_on/Fault_sim.cpp`, `2_Error_Scenario/Conservative_on/run.py`, `2_Error_Scenario/Conservative_on/get_result.py`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_CHIPKILL_NE.S`, `2_Error_Scenario/Restrained_on/HSIAO_RAW_CHIPKILL_DE_NE.S`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-2.S`, `3_DUE_SDC_probability_Against_Raw_BER/Conservative_on/HSIAO_AMDCHIPKILL_BER_10^-3.S`, `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/HSIAO_AMDCHIPKILL_BER_10^-2.S`, `3_DUE_SDC_probability_Against_Raw_BER/Restrained_on/HSIAO_AMDCHIPKILL_BER_10^-3.S`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/AMDCHIPKILL_DECODER.sv`, `4_hardware_overhead_synthesis/AMDCHIPKILL/Decoder/rtl/ERROR_INFORMATION.sv`, `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/ERROR_FLAG.sv`, `4_hardware_overhead_synthesis/Syndrome_check/Decoder/rtl/GFMULT.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DECISION.sv`, `4_hardware_overhead_synthesis/Unity_ECC/Decoder/rtl/DE_CORRECTOR.sv`, `Algorithm1_H_Matrix_Construction/DFS_based_SSC_DEC.cpp`, `Algorithm1_H_Matrix_Construction/run.py`, `Algorithm1_H_Matrix_Construction/GF_2^8__primitive_polynomial.txt`, `Algorithm1_H_Matrix_Construction/GF_2^16__primitive_polynomial.txt`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_AMDCHIPKILL/Correct.S`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_OECC_RAW/Correct.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_AMDCHIPKILL/Correct.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/010.4x10.SECDED.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SECDED/Correct.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Conservative_on/Correct.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/main.cc`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/010.4x10.AMDCHIPKILL.0.S`, `Not_used_Failure_probability_in_the_field/DDR5_RAW_SSCDEC_Restrained_on/Correct.S`.
- **Grounded Symbols**: `main`, `zero_guard`, `commandSorter`, `CommandAnalysis` (`timeToCompletion`, `get_num_active_banks`, `nActiveBanks`, `isPrecharged`, `printWarningIfActive`, `printWarningIfNotActive`, `printWarningIfPoweredDown`, `printWarning`, `handleAct`, `handleRd`, `handleWr`, `handleRef`, `handleRefB`, `handlePre`, `handlePreA`, `handlePdnFAct`, `handlePdnSAct`, `handlePdnFPre`, `handlePdnSPre`, `handlePupAct`, `handlePupPre`, `handleSREn`, `handleSREx`, `handleNopEnd`, `clearStats`, `clear`, `getCommands`, `evaluateCommands`, `idle_act_update`, `idle_pre_update`), `MemArchitectureSpec` (`processParameters`), `MemBankWiseParams` (`isBankActiveInPasr`), `MemCommand` (`setType`, `getType`, `setBank`, `getBank`, `getPrechargeOffset`, `setTime`, `getTimeInt64`, `typeWithoutAutoPrechargeFlag`), `MemPowerSpec` (`processParameters`), `MemTimingSpec` (`processParameters`), `MemoryPowerModel` (`power_calc`, `power_print`, `engy_sref`, `engy_sref_banks`, `io_term_power`, `calcIoTermEnergy`), `EnergyDomain` (`calcTivEnergy`), `MemorySpecification` (`processParameters`), `Parameter` (`getId`, `getType`, `getIntValue`, `getUIntValue`, `getSizeTValue`, `getDoubleValue`, `getBoolValue`, `getValue`), `DRAMPower` (`HexParameter`, `StringParameter`, `operator<<`), `Parametrisable` (`pushParameter`, `setParameter`, `removeParameter`, `getParameter`, `getParameters`, `hasParameter`), `TraceParser` (`parseLine`, `parseFile`), `ALDRAM` (`ALDRAM::Org`, `ALDRAM::Speed`, `set_channel_number`, `set_rank_number`, `aldram_timing`, `init_speed`, `init_prereq`, `init_rowhit`, `init_lambda`, `init_timing`), and entry-point harness classes `DomainGroupDDR`, `AMDCHIPKILL80b`, `SECDED40b`, `TesterSystem`, `PeriodicScrubber`.