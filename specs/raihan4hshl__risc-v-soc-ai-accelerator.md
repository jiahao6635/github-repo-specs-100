# raihan4hshl/risc-v-soc-ai-accelerator — Reimplementation Specification

- **Rank**: 83
- **Repository**: `raihan4hshl/risc-v-soc-ai-accelerator`
- **URL**: https://github.com/raihan4hshl/risc-v-soc-ai-accelerator
- **Commit / Snapshot**: `69c66c75e024ca10915f2312ae580955e6f74fb8` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

This repository implements a hardware-software co-design for accelerating signed 8-bit integer multiply-accumulate (MAC) dot products—the core inner loop of quantized dense and convolutional neural network layers—on a RISC-V FPGA System-on-Chip (SoC). A custom 3-stage pipelined VHDL MAC engine (`mac_unit`) is wrapped as a memory-mapped peripheral and integrated into a NEORV32 RISC-V processor (`RV32IMAC`) targeting the Digilent Nexys A7-100T FPGA board (`xc7a100tcsg324-1`) at 100 MHz.

**Core Capabilities:**
- Computes 32-bit signed accumulations of signed 8-bit weight and activation operands with synchronous reset, single-cycle clear-and-seed (`CLR_ACC`), and sticky completion status.
- Exposes a 5-register memory-mapped interface over AXI4-Lite (deployed via Xilinx AXI SmartConnect at `0xF0000000`) and includes a Wishbone B4 wrapper (`mac_wb_wrapper`) with byte-lane write masking (`apply_sel`), interrupt output (`irq_o`), and a self-checking VHDL testbench (`tb_mac_wb_wrapper`).
- Provides bare-metal C verification and cycle-accurate benchmarking firmware (`mac_benchmark/main.c`) achieving 2.95x to 4.22x speedup over pure-software dot products across vector lengths 8 to 512 with bit-exact results.

**Explicit Non-Goals (Out of Scope):**
- AXI4-Stream or DMA burst vector transfer engines.
- Parallel multi-MAC systolic or SIMD arrays.
- End-to-end neural network graph execution or quantization tooling.
- Interrupt-driven firmware scheduling (firmware polls `STATUS` instead of servicing `irq_o`).

## 2. Tech Stack, Runtime, and Dependencies

The system targets Xilinx Artix-7 silicon (`xc7a100tcsg324-1`) running at a 100 MHz system clock (closing static timing with Worst Negative Slack of +1.66 ns). Hardware is authored in platform-independent behavioral VHDL (IEEE `STD_LOGIC_1164` and `NUMERIC_STD`), accompanied by vendored NEORV32 VHDL and Verilog sources, Vivado Tcl packaging scripts, Xilinx Design Constraints (XDC), bare-metal C firmware built via GNU Make, and a LaTeX project report.

| Component | Version or Target | Role | Grounded Source |
|---|---|---|---|
| NEORV32 Processor SoC | `RV32IMAC` (`rv32i_zicsr_zifencei` in legacy demo) | Soft-core RISC-V CPU, UART0 bootloader, GPIO, CLINT, cycle CSRs | `WSL_shared/neorv32/README.md`, `neorv32_workspace/neorv32/README.md` |
| RISC-V GCC Toolchain | xPack `riscv-none-elf-gcc` `15.2.0-1.1` (or `gcc-riscv64-unknown-elf`) | Cross-compiles bare-metal C firmware to raw binary and IMEM VHDL | `package.json`, `README.md` |
| xPack Package Manager (`xpm`) | `minimumXpmRequired` `0.21.4` | Optional local link management for the RISC-V GCC devDependency | `package.json` |
| Xilinx Vivado | Artix-7 `xc7a100tcsg324-1` | IP packaging, Block Design (AXI SmartConnect, Clocking Wizard, `proc_sys_reset`), bitstream | `README.md`, `WSL_shared/Nexys_A7_100T_Master.xdc` |
| ModelSim | VHDL-93 or VHDL-2008 | Standalone RTL simulation of `mac_unit` and `mac_wb_wrapper` | `README.md`, `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl` |
| GNU Make | Standard POSIX Make | Invokes NEORV32 firmware and documentation build pipelines | `mac_benchmark/makefile`, `WSL_shared/neorv32/docs/Makefile` |
| LaTeX (`latexmk`) | TeX distribution | Builds the academic project report and bibliography | `docs/main.tex`, `docs/preamble.sty`, `docs/bibliography.bib` |
| Serial Terminal | 19200 baud, 8N1, raw binary send | Interactive NEORV32 UART bootloader upload and benchmark telemetry | `README.md`, `mac_benchmark/main.c` |

## 3. Architecture, Directory Layout, and Module Structure

The deployed FPGA architecture bridges the NEORV32 AXI4 master (`m_axi`) through Xilinx AXI SmartConnect to an AXI4-Lite slave wrapping the 3-stage MAC pipeline, while the host PC connects over UART0 for firmware loading and benchmark readout.

```text
+---------------------------------------------------------------+
|             Nexys A7-100T (Artix-7, 100 MHz)                  |
|  +---------------------------------------------------------+  |
|  | NEORV32 RISC-V CPU (RV32IMAC)                           |  |
|  | BootROM (UART0) · GPIO (8 LEDs) · CLINT MTIME · mcycle  |  |
|  +---------------------------+-----------------------------+  |
|                              | AXI4 (m_axi)                   |
|                              v                                |
|                      AXI SmartConnect                         |
|                              | AXI4-Lite (0xF0000000)         |
|                              v                                |
|   MAC Accelerator IP: Bus Wrapper + 3-Stage mac_unit Pipeline |
+------------------------------+--------------------------------+
                               | UART0 (19200 baud, 8N1)
                               v
                      Host PC Serial Console
```

The repository maintains two bus-wrapper lineages alongside two vendored NEORV32 checkouts (`WSL_shared` for FPGA hardware synthesis and `neorv32_workspace` for the default firmware `NEORV32_HOME` path) plus two firmware iterations (the signed 8-bit 5-register benchmark in `mac_benchmark/main.c` and an earlier unsigned packed-register prototype in `mac_benchmark/demo_blink_led/main.c`).

| File Path | Key Symbols | Responsibility |
|---|---|---|
| `WSL_shared/accelerator/ip_repo_MAC2/src/mac_logic.vhdl` | `mac_unit`, `Behavioral` | 3-stage pipelined signed 8x8 multiply and 32-bit accumulate datapath |
| `WSL_shared/accelerator/ip_repo_MAC2/src/mac_wb_wrapper.vhd` | `mac_wb_wrapper`, `Behavioral`, `apply_sel` | Wishbone B4 slave register file wrapping `mac_unit`, byte-lane masking, and `irq_o` |
| `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl` | `tb_mac_wb_wrapper`, `Sim`, `wb_write`, `wb_read`, `push_mac`, `wait_irq`, `check`, `check_bit` | Self-checking VHDL testbench validating bus transactions, accumulation, clear, and interrupts |
| `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/drivers/MAC_accelerator_v1_0/src/Makefile` | Vivado IP driver rules | Auto-generated Xilinx IP driver build file for the packaged AXI4-Lite MAC IP |
| `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/bfm_design/design.tcl` | Vivado BFM Tcl flow | Vivado bus functional model verification design script for `MAC_accelerator_1_0` |
| `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/debug_hw_design/design.tcl` | Vivado hardware debug Tcl | Vivado debug block-design script for `MAC_accelerator_1_0` |
| `WSL_shared/Nexys_A7_100T_Master.xdc` | Board XDC constraints | Pin assignments and 100 MHz clock constraint for Digilent Nexys A7-100T |
| `mac_benchmark/main.c` | `main`, `dot_sw`, `fill_vectors`, `print_u32`, `print_i32`, `print_speedup` | Primary bare-metal verification suite and SW-versus-HW cycle benchmark (`N = 8..512`) |
| `mac_benchmark/mac_driver.h` | `mac_reset`, `mac_write_weight`, `mac_write_activ`, `mac_trigger`, `mac_wait_valid`, `mac_read_result`, `mac_dot_product` | Memory-mapped register driver abstracting `0xF0000000` MMIO transactions |
| `mac_benchmark/makefile` | `APP_SRC`, `APP_INC`, `NEORV32_HOME` | Builds primary benchmark binary and IMEM image using NEORV32 common rules |
| `mac_benchmark/neorv32_imem_image.vhd` | Synthesizable IMEM package | Pre-built VHDL instruction memory image generated from compiled firmware |
| `mac_benchmark/demo_blink_led/main.c` | `main`, `run_software_benchmark`, `run_hardware_benchmark` | Legacy unsigned 16-element benchmark targeting packed-operand registers |
| `mac_benchmark/demo_blink_led/makefile` | `MARCH`, `EFFORT`, `USER_FLAGS` | Builds legacy prototype with 16 KB IMEM and 8 KB DMEM linker overrides |
| `WSL_shared/neorv32/rtl/core/neorv32_cpu.vhd` | `neorv32_cpu`, `neorv32_cpu_rtl` | Vendored NEORV32 CPU top-level integrating ALU, muldiv (`abs_f`), counters, LSU, frontend, control |
| `WSL_shared/neorv32/rtl/core/neorv32_bus.vhd` | `neorv32_bus_switch`, `neorv32_bus_gateway`, `neorv32_bus_io_switch`, `neorv32_bus_reg` | Internal SoC bus switching, external bus gateway, and atomic read-modify-write units |
| `WSL_shared/neorv32/rtl/core/neorv32_bootrom.vhd` | `neorv32_bootrom`, `neorv32_bootrom_rom` | Internal boot ROM hosting the NEORV32 UART serial bootloader |
| `WSL_shared/neorv32/rtl/core/neorv32_clint.vhd` | `neorv32_clint`, `neorv32_clint_mtimecmp` | Machine timer (`MTIME`) and software interrupt controller |
| `WSL_shared/neorv32/sw/example/bus_explorer/makefile` | NEORV32 `bus_explorer` build | Interactive memory read-and-write console used for live silicon bring-up (`6 * 7 = 42`) |
| `docs/main.tex` | Report root (`docs/preamble.sty`, `docs/01_titel.tex`, `docs/Abbreviations.tex`, `docs/Acknowledgment.tex`, `docs/bibliography.bib`) | LaTeX documentation covering architecture, synthesis, cycle traces, and bring-up defects |

## 4. Entry Points and Execution Flow

The repository exposes four operational entry points spanning hardware boot, bare-metal benchmarking, prototype regression, and RTL simulation:

1. **NEORV32 BootROM Entry (`WSL_shared/neorv32/rtl/core/neorv32_bootrom.vhd` and `WSL_shared/neorv32/sw/bootloader/makefile`)**:
   - On board reset (active-low push button via `proc_sys_reset`), NEORV32 fetches from internal boot ROM, prints `<< NEORV32 Bootloader >>`, and starts an 8-second auto-boot countdown over UART0 at 19200 baud.
   - Pressing any key drops to `CMD:>`. Command `u` accepts raw executable bytes into IMEM; command `e` branches to the uploaded firmware. Alternatively, synthesizing `mac_benchmark/neorv32_imem_image.vhd` boots the application directly without UART upload.

2. **Primary Benchmark Firmware (`main` in `mac_benchmark/main.c`)**:
   - **Step 1 (Peripheral Init)**: Calls `neorv32_uart0_setup(19200, 0)` and clears `CSR_MCOUNTINHIBIT` via `neorv32_cpu_csr_write(CSR_MCOUNTINHIBIT, 0)` so the hardware `mcycle` counter increments.
   - **Step 2 (Fatal Sanity Check)**: Calls `mac_reset()`, waits 10 ms via `neorv32_aux_delay_ms(neorv32_sysinfo_get_clk(), 10)`, writes `weight = 6`, `activ = 7`, invokes `mac_trigger(1)`, polls `mac_wait_valid()`, and reads `mac_read_result()`. If `sanity != 42`, prints a failure diagnostic and halts permanently in `while (1);`.
   - **Step 3 (Pipeline Diagnostic Self-Tests)**: Runs a `CLR_ACC` alignment test (`5 * 5` with `clr = 1`, followed by `3 * 3` with `clr = 1`, asserting result `9`) and an accumulate-mode test (`4 * 4` with `clr = 1`, followed by `5 * 5` with `clr = 0`, asserting result `41`). Failures log `[FAIL]` warnings without halting.
   - **Step 4 (Benchmark Sweep)**: Loops `t = 0..6` over `test_lengths = {8, 16, 32, 64, 128, 256, 512}`. Each iteration calls `fill_vectors(n)`, brackets `dot_sw(w_vec, x_vec, n)` and `mac_dot_product(w_vec, x_vec, n)` with 32-bit snapshots of `neorv32_cpu_get_cycle()`, prints cycles and fixed-point speedup via `print_u32` and `print_speedup`, and verifies `result_sw == result_hw`.
   - **Step 5 (LED Indication & Halt)**: Re-populates `MAX_N` (512) vectors, runs `mac_dot_product`, writes `(uint32_t)final_result & 0xFF` to board LEDs via `neorv32_gpio_port_set`, and enters an infinite idle loop.

3. **Legacy Prototype Firmware (`main` in `mac_benchmark/demo_blink_led/main.c`)**:
   - Initializes UART0 at 19200 baud, times `run_software_benchmark()` and `run_hardware_benchmark()` over a fixed 16-element unsigned dataset using 64-bit `neorv32_cpu_get_cycle()`, prints comparison metrics via `neorv32_uart0_printf`, and spins with `nop`.

4. **Wishbone RTL Testbench (`tb_mac_wb_wrapper` in `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl`)**:
   - Drives `do_reset`, sequences Wishbone writes and reads (`wb_write`, `wb_read`, `push_mac`), awaits `irq_o` via `wait_irq(timeout := 20)`, and validates outputs with `check` and `check_bit`, latching failures onto `test_pass`.

## 5. Core Data Models, Schemas, and State

### Primary Accelerator Register Map (Base Address `0xF0000000`)

All registers are 32-bit word-aligned. Unused upper bits read as zero and are ignored on writes.

| Offset | Register | Access | Bit Layout & Semantics | Reset Value & Invariant |
|---|---|---|---|---|
| `0x00` | `CTRL` | Read-Write | `[0]` `EN`: level-sensitive compute trigger; `[1]` `CLR_ACC`: clear accumulator before adding current product; `[2]` `RST`: synchronous MAC datapath reset; `[31:3]` reserved | `0x00000000`; software MUST de-assert `EN` immediately after triggering; `EN` and `CLR_ACC` MUST originate from the same live write cycle |
| `0x04` | `WEIGHT` | Read-Write | `[7:0]` signed 8-bit two's-complement weight operand (`int8_t`, range `-128` to `+127`) | `0x00000000`; retained across operations until overwritten |
| `0x08` | `ACTIV` | Read-Write | `[7:0]` signed 8-bit two's-complement activation operand (`int8_t`, range `-128` to `+127`) | `0x00000000`; retained across operations until overwritten |
| `0x0C` | `STATUS` | Read, Write-1-to-Clear | `[0]` `VALID`: sticky result-ready flag set when Stage 3 commits `RESULT`; writing `1` to bit `0` clears it | `0x00000000`; also drives `irq_o` in `mac_wb_wrapper` |
| `0x10` | `RESULT` | Read-Only | `[31:0]` signed 32-bit two's-complement accumulator (`int32_t`) | `0x00000000`; cleared on hardware reset, `CTRL[2]`, or seeded on `CLR_ACC = 1` |

### Legacy Prototype Register Map (`mac_benchmark/demo_blink_led/main.c`)

The superseded prototype used three packed registers without a polling status bit:
- `MAC_REG_CTRL`: write `0x02` to clear accumulator, `0x01` to pulse enable.
- `MAC_REG_DATA`: packed unsigned 8-bit operands `((uint32_t)weights[i] << 8) | (uint32_t)activations[i]`.
- `MAC_REG_OUT` (offset `0x08`): unsigned 32-bit accumulator read after a single-instruction `nop` delay.

### 3-Stage Pipelined MAC Datapath State (`mac_unit`)

```text
Stage 1 (Capture):   reg_w   <= signed(weight_i(7 downto 0))
                     reg_x   <= signed(activ_i(7 downto 0))
                     en_s1   <= en_i;   clr_s1 <= clr_acc_i
Stage 2 (Multiply):  prod_s2 <= reg_w * reg_x              -- signed(15 downto 0)
                     en_s2   <= en_s1;  clr_s2 <= clr_s1
Stage 3 (Accum):     if en_s2 = '1' then
                       if clr_s2 = '1' then acc <= resize(prod_s2, 32)
                       else                 acc <= acc + resize(prod_s2, 32)
                     valid_o <= en_s2                      -- latches STATUS[0]
```

**Datapath & Firmware State Invariants:**
- **Stage Latency**: 3 clock cycles from aligned `en_i` assertion to updated `acc` and `valid_o` pulse.
- **No-Overflow Guarantee**: `w_vec[MAX_N]` and `x_vec[MAX_N]` (`MAX_N = 512`) store deterministic `int8_t` values bounded to `[-125, +125]` and `[-126, +126]`. Maximum absolute dot product is `512 * 125 * 126 = 8,064,000`, far below `INT32_MAX` (`2,147,483,647`). Even extreme signed 8-bit inputs (`-128 * -128 = 16,384`) never overflow 32-bit signed accumulation up to `131,071` elements.
- **Legacy Vector State**: `weights[16]` (`{2,4,1,5,3,2,6,1,3,5,2,4,1,2,3,4}`) and `activations[16]` (`{5,2,8,1,4,9,2,7,5,2,6,3,8,4,1,2}`) yield exact dot product `156`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This project is an embedded FPGA SoC and bare-metal firmware system with no HTTP, REST, or RPC network servers. External boundaries consist of on-chip bus protocols, the C hardware abstraction driver, UART0 serial telemetry, GPIO output, and Make build commands.

### Hardware Bus Protocols

| Bus Interface | Signal Contract & Behavior | Grounded Source |
|---|---|---|
| AXI4-Lite Slave | 32-bit address and data channels (`AW`, `W`, `B`, `AR`, `R`), mapped at `0xF0000000` behind AXI SmartConnect from NEORV32 `m_axi`, 100 MHz clock, active-low reset | `README.md`, `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/bfm_design/design.tcl` |
| Wishbone B4 Slave (`mac_wb_wrapper`) | Synchronous single-beat handshake (`wb_clk_i`, active-high `wb_rst_i`, `wb_adr_i`, `wb_dat_i`, `wb_dat_o`, `wb_we_i`, `wb_sel_i`, `wb_stb_i`, `wb_cyc_i`, `wb_ack_o`) plus level interrupt `irq_o`; byte-lane masking via `apply_sel` | `WSL_shared/accelerator/ip_repo_MAC2/src/mac_wb_wrapper.vhd`, `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl` |

### C Driver API (`mac_benchmark/mac_driver.h`)

| Function Signature | MMIO Operations Performed |
|---|---|
| `void mac_reset(void)` | Pulses `CTRL[2]` (`RST = 1` then `0`) and clears sticky `STATUS[0]` |
| `void mac_write_weight(int8_t w)` | Writes signed 8-bit weight to `WEIGHT` (`0xF0000004`) |
| `void mac_write_activ(int8_t x)` | Writes signed 8-bit activation to `ACTIV` (`0xF0000008`) |
| `void mac_trigger(int clr_acc)` | Writes `CTRL` (`0xF0000000`) with `0x03` (`clr_acc != 0`) or `0x01` (`clr_acc == 0`), then immediately writes `0x00` to de-assert level-sensitive `EN` |
| `void mac_wait_valid(void)` | Polls `STATUS` (`0xF000000C`) until bit `0` reads `1`, then writes `0x01` (W1C) to clear sticky validity |
| `int32_t mac_read_result(void)` | Reads signed 32-bit accumulator from `RESULT` (`0xF0000010`) |
| `int32_t mac_dot_product(const int8_t *w, const int8_t *x, int n)` | Executes full `n`-element hardware dot product (`clr_acc = 1` on `i == 0`, `0` thereafter) and returns final `RESULT` |

### UART0 Serial Protocol & GPIO Interface

- **Serial Parameters**: 19200 baud, 8 data bits, no parity, 1 stop bit (`8N1`), flow control disabled (`neorv32_uart0_setup(19200, 0)`).
- **Bootloader Commands (`CMD:>`)**: `u` enters raw unframed binary upload mode; `e` executes the uploaded binary.
- **Telemetry Format**: Prints banner lines, three `[OK]` or `[FAIL]` self-test lines, a header followed by tab-delimited rows (`<N>\t<cycles_sw>\t\t<cycles_hw>\t\t<whole>.<dd>x\tOK` or `MISMATCH (sw=<s> hw=<h>)`), and completion footer.
- **GPIO Output**: `neorv32_gpio_port_set((uint32_t)final_result & 0xFF)` displays the low 8 bits of the 512-element dot product on Nexys A7 LEDs.

### Build CLI Targets

| Makefile | Targets & Key Variables | Output |
|---|---|---|
| `mac_benchmark/makefile` | `make RISCV_PREFIX=riscv-none-elf- clean_all exe` (optional `USER_FLAGS += -DMAC_DEBUG_TRACE`, `NEORV32_HOME`) | Executable binary (`neorv32_exe.bin`) and VHDL image (`mac_benchmark/neorv32_imem_image.vhd` via `image` target) |
| `mac_benchmark/demo_blink_led/makefile` | Same NEORV32 targets with `MARCH=rv32i_zicsr_zifencei`, `EFFORT=-Os`, `16k` IMEM, `8k` DMEM | Legacy prototype binary |
| `WSL_shared/neorv32/docs/Makefile` | `all`, `pdf`, `html`, `ug-pdf`, `ug-html`, `doxygen`, `revnumber`, `container`, `clean`, `help` | NEORV32 datasheet, user guide, and Doxygen API docs |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Deterministic Vector Generation & Software Baseline

`fill_vectors` in `mac_benchmark/main.c` generates reproducible signed test operands spanning negative and positive magnitudes using coprime prime moduli, and `dot_sw` computes the exact reference scalar inner product:

```c
void fill_vectors(int n) {
    for (int i = 0; i < n; i++) {
        w_vec[i] = (int8_t)(((i * 7)  % 251) - 125);
        x_vec[i] = (int8_t)(((i * 13) % 253) - 126);
    }
}

int32_t dot_sw(const int8_t *a, const int8_t *b, int n) {
    int32_t acc = 0;
    for (int i = 0; i < n; i++) {
        acc += (int32_t)a[i] * (int32_t)b[i];
    }
    return acc;
}
```

### 2. Hardware-Accelerated Dot Product & Synchronization Rules

Each element in `mac_dot_product` follows a strict 5-step synchronous MMIO handshake. Two hardware bring-up invariants govern correctness:
1. **Immediate `EN` De-Assertion**: Because `mac_unit`'s `en` input is level-sensitive, leaving `CTRL[0]` high during the `STATUS` polling loop re-triggers accumulation every clock cycle. `mac_trigger` MUST clear `CTRL` to `0x00` immediately after the triggering write, before `mac_wait_valid` begins polling.
2. **Same-Cycle `EN` and `CLR_ACC` Generation**: In the bus slave wrapper, `en_i` and `clr_acc_i` fed to `mac_unit` MUST both be derived identically from the live write-data bus transaction (either both combinational on the write strobe or both identically registered). Making `en_i` combinational while registering `clr_acc_i` shifts `clr_acc_i` one cycle late, causing `CLR_ACC` operations to silently accumulate onto prior state.

```c
int32_t mac_dot_product(const int8_t *w, const int8_t *x, int n) {
    if (n <= 0) return 0;
    for (int i = 0; i < n; i++) {
        mac_write_weight(w[i]);
        mac_write_activ(x[i]);
        mac_trigger(i == 0 ? 1 : 0);   /* write 0x03 or 0x01, then 0x00 */
        mac_wait_valid();              /* poll STATUS[0]==1, then W1C 0x01 */
    }
    return mac_read_result();
}
```

### 3. Wishbone Byte-Lane Masking & Simulation Handshake

In `WSL_shared/accelerator/ip_repo_MAC2/src/mac_wb_wrapper.vhd`, `apply_sel(current, wdata, sel)` merges partial bus writes byte-by-byte across lanes `0..3` whenever `sel(i) = '1'`, preserving masked bytes. Single-beat Wishbone transactions in `tb_mac_wb_wrapper` assert `wb_stb_i` and `wb_cyc_i` on `rising_edge(wb_clk_i)`, hold until `wb_ack_o = '1'`, and de-assert bus strobes on the next edge. `push_mac(w, x, clr)` mirrors firmware sequencing: writes `A_WEIGHT`, writes `A_ACTIV`, writes `CTRL` with `0x00000003` (`clr = '1'`) or `0x00000001` (`clr = '0'`), then clears `CTRL` to `0x00000000`. `wait_irq(timeout := 20)` polls `irq_o` per rising edge and flags `test_pass <= false` on timeout.

### 4. Cycle Profiling, Formatting, and Empirical Performance Model

- **Cycle Counter Access**: `CSR_MCOUNTINHIBIT` is explicitly cleared (`0`) before timing. Elapsed cycles compute unsigned 32-bit differences `(uint32_t)t_end - (uint32_t)t_start`, avoiding 64-bit arithmetic in `mac_benchmark/main.c`.
- **Zero-Printf Formatting**: `print_u32` converts unsigned integers into an 11-byte stack buffer (`char buf[11]`) via repeated modulo-10 division, `print_i32` prefixes `-` for negative values, and `print_speedup` computes 2-decimal fixed-point ratios: `whole = cycles_sw / cycles_hw`, `rem = ((cycles_sw % cycles_hw) * 100) / cycles_hw` (printing leading `'0'` when `rem < 10`, or `"inf"` when `cycles_hw == 0`).
- **Measured Hardware Results & Scaling Law**:

| Vector Length `N` | SW Cycles | HW Cycles | Measured Speedup | Exact Match |
|---:|---:|---:|---:|:---:|
| 8 | 5,835 | 1,380 | 4.22x | Pass |
| 16 | 8,257 | 2,604 | 3.17x | Pass |
| 32 | 16,586 | 5,052 | 3.28x | Pass |
| 64 | 30,560 | 9,948 | 3.07x | Pass |
| 128 | 60,449 | 19,740 | 3.06x | Pass |
| 256 | 116,056 | 39,324 | 2.95x | Pass |
| 512 | 232,079 | 78,492 | 2.95x | Pass |

Hardware execution time obeys the exact linear equation `HW_cycles(N) = 153 * N + 156` across every tested size: 153 cycles per element for the five AXI4-Lite MMIO transactions (`WEIGHT`, `ACTIV`, `CTRL` trigger, `CTRL` de-assert, `STATUS` poll and W1C clear) plus 156 cycles of loop setup and final `RESULT` readback. Because per-element bus latency scales linearly with `N`, speedup peaks at small `N` (where software loop and function overhead is proportionally larger) and converges toward ~2.95x at large `N`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Parameter | Default Value | Location | Purpose |
|---|---|---|---|
| `NEORV32_HOME` | Sibling `neorv32_workspace` checkout | `mac_benchmark/makefile`, `mac_benchmark/demo_blink_led/makefile` | Locates NEORV32 SDK headers and common build rules |
| `RISCV_PREFIX` | `riscv-none-elf-` | CLI override or `mac_benchmark/demo_blink_led/makefile` | Cross-compiler binary prefix |
| `USER_FLAGS` | Optional `-DMAC_DEBUG_TRACE` | `mac_benchmark/makefile` | Enables verbose driver trace hooks; legacy demo sets `-ggdb -gdwarf-3`, `__neorv32_rom_size=16k`, `__neorv32_ram_size=8k` |
| `UART_BAUD` | `19200` | `mac_benchmark/main.c` | UART0 baud rate matching NEORV32 bootloader default |
| `MAX_N` | `512` | `mac_benchmark/main.c` | Maximum benchmark vector length and static buffer allocation |
| `VECTOR_SIZE` | `16` | `mac_benchmark/demo_blink_led/main.c` | Fixed vector length for legacy packed prototype |
| Base Address | `0xF0000000` | `README.md`, Vivado Address Editor, `mac_benchmark/mac_driver.h` | Memory-mapped base address of MAC peripheral |
| Spellcheck Dictionaries | Domain vocabulary (`AXI4`, `NEORV32`, `RV32IMAC`, etc.) | `docs/.cspell.json`, `docs/.vscode/settings.json` | Suppresses false positives when editing report TeX and Markdown |

### Error Taxonomy & Boundary Conditions

| Failure or Edge Case | Detection Mechanism | System Behavior |
|---|---|---|
| Hardware unresponsive (`6 * 7 != 42`) | Startup sanity check in `mac_benchmark/main.c` | Logs `[FAIL] MAC hardware not responding correctly!` and halts in `while (1);` |
| `EN` and `CLR_ACC` 1-cycle skew | `CLR_ACC` check (`5*5` then cleared `3*3 != 9`) | Logs `[FAIL] expected 9, pipeline alignment bug!` and continues diagnostics |
| Accumulate path broken | Accumulate check (`4*4` then `+5*5 != 41`) | Logs `[FAIL] expected 41 - check accumulate path!` and continues diagnostics |
| Software versus hardware result divergence | Per-`N` equality check (`result_sw != result_hw`) | Logs `MISMATCH (sw=<s> hw=<h>)` for that row and continues sweep |
| Zero hardware cycle duration (`cycles_hw == 0`) | Explicit guard in `print_speedup` | Prints `"inf"`, preventing hardware divide-by-zero |
| Wishbone IRQ stall in simulation | `cnt >= timeout` (`20` cycles) in `wait_irq` | Emits VHDL `severity error` timeout and sets `test_pass <= false` |
| `INT32_MIN` negation in `print_i32` | `-v` signed overflow if `v == -2147483648` | Unreachable for benchmark inputs (`max |result| = 8,064,000`); reimplementations should cast to `uint32_t` before negating (`0u - (uint32_t)v`) |
| 32-bit `mcycle` rollover | Truncation in `mac_benchmark/main.c` | Wraps every 42.95 seconds at 100 MHz; safe since longest benchmark (`232,079` cycles) takes 2.32 ms |
| Active-low Nexys A7 reset polarity | Hardware bring-up constraint (`README.md`) | `proc_sys_reset` external reset MUST be explicitly configured active-low; Vivado's active-high default holds the SoC permanently in reset |

### Deployment Procedure

1. Package the MAC AXI4-Lite IP in Vivado (reference scripts under `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/bfm_design/design.tcl` and `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/debug_hw_design/design.tcl`).
2. Construct a Vivado Block Design instantiating NEORV32 (`RV32IMAC`, AXI4 master enabled), AXI SmartConnect, the MAC Accelerator IP mapped at `0xF0000000`, Clocking Wizard (100 MHz), and `proc_sys_reset` with external reset set to **active-low**.
3. Apply `WSL_shared/Nexys_A7_100T_Master.xdc`, synthesize, implement (confirm WNS >= 0 ns), generate bitstream, and program the Nexys A7-100T.
4. Validate live AXI register access interactively using NEORV32 `bus_explorer` (`WSL_shared/neorv32/sw/example/bus_explorer/makefile`) before loading the benchmark binary over UART0 or embedding it via `mac_benchmark/neorv32_imem_image.vhd`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Simulation, and Execution Commands

```bash
# 1. Build primary benchmark firmware (uses mac_benchmark/makefile)
cd mac_benchmark
make RISCV_PREFIX=riscv-none-elf- clean_all exe

# 2. Optional: generate embedded VHDL IMEM image instead of UART upload
make RISCV_PREFIX=riscv-none-elf- image

# 3. Build legacy 16-element prototype (uses mac_benchmark/demo_blink_led/makefile)
cd demo_blink_led
make RISCV_PREFIX=riscv-none-elf- clean_all exe
```

- **RTL Simulation (ModelSim)**: Compile `WSL_shared/accelerator/ip_repo_MAC2/src/mac_logic.vhdl`, `WSL_shared/accelerator/ip_repo_MAC2/src/mac_wb_wrapper.vhd`, and `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl`, then simulate `tb_mac_wb_wrapper` and verify zero `severity error` reports.
- **Hardware Execution**: Open a 19200 baud, 8N1 serial terminal, reset the board, press any key during the 8-second bootloader window, enter `u`, transmit the compiled `neorv32_exe.bin` as raw binary bytes, and enter `e` to run.

### Ordered Clean-Room Reimplementation Steps

1. **Implement `mac_unit` RTL**: Write a 3-stage synchronous VHDL pipeline (signed 8-bit capture, signed 16-bit product, signed 32-bit accumulate-or-clear) with synchronous reset and 1-cycle `valid_o`.
2. **Implement Bus Wrapper**: Build the 5-register memory-mapped slave (`0x00..0x10`) for AXI4-Lite (and optionally Wishbone B4 with `apply_sel` and `irq_o`). Guarantee that `en` and `clr_acc` are generated identically from the same live write-data bus transaction, and make `STATUS[0]` sticky with Write-1-to-Clear semantics.
3. **Verify in RTL Simulation**: Author a self-checking testbench mirroring `tb_mac_wb_wrapper` (`do_reset`, `push_mac`, `wait_irq`, `check`, `check_bit`) covering positive and negative signed 8-bit products, back-to-back `CLR_ACC = 1` reseeds, multi-element accumulation, byte enables, and sticky status clearing.
4. **Integrate FPGA SoC**: Package the AXI4-Lite IP in Vivado, wire NEORV32 (`RV32IMAC`) -> AXI SmartConnect -> MAC IP at `0xF0000000`, configure `proc_sys_reset` active-low, apply `WSL_shared/Nexys_A7_100T_Master.xdc`, close timing at 100 MHz, and confirm `6 * 7 = 42` via NEORV32 `bus_explorer`.
5. **Implement C Driver (`mac_benchmark/mac_driver.h`)**: Define volatile MMIO accessors for `0xF0000000`..`0xF0000010`, ensuring `mac_trigger` writes `CTRL = 0x00` immediately after asserting `EN` and `mac_wait_valid` clears sticky `STATUS[0]`.
6. **Implement Benchmark Firmware (`mac_benchmark/main.c`)**: Enable `CSR_MCOUNTINHIBIT = 0`, execute the three startup self-tests (`42`, `9`, `41`), sweep `test_lengths` (`8..512`) comparing `dot_sw` and `mac_dot_product`, print formatted telemetry over UART0, and drive low 8 bits of the 512-element result to GPIO LEDs.
7. **Validate on Silicon**: Confirm all three startup checks report `[OK]`, every vector size reports `OK`, and hardware cycle counts follow linear per-element scaling without spurious double-accumulation.

### Grounded Source Provenance

- **Inspected Root & Configuration Paths**: `README.md`, `LICENSE`, `package.json`, `.gitignore`, `.gitmodules`, `WSL_shared/Nexys_A7_100T_Master.xdc`, `docs/.cspell.json`, `docs/.vscode/settings.json`.
- **Inspected Accelerator RTL & Packaging Paths**: `WSL_shared/accelerator/ip_repo_MAC2/src/mac_logic.vhdl`, `WSL_shared/accelerator/ip_repo_MAC2/src/mac_wb_wrapper.vhd`, `WSL_shared/accelerator/ip_repo_MAC2/src/tb_macWbWrapper.vhdl`, `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/drivers/MAC_accelerator_v1_0/src/Makefile`, `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/bfm_design/design.tcl`, `WSL_shared/accelerator/ip_repo_MAC/MAC_accelerator_1_0/example_designs/debug_hw_design/design.tcl`.
- **Inspected Firmware Paths**: `mac_benchmark/main.c`, `mac_benchmark/mac_driver.h`, `mac_benchmark/makefile`, `mac_benchmark/neorv32_imem_image.vhd`, `mac_benchmark/demo_blink_led/main.c`, `mac_benchmark/demo_blink_led/makefile`.
- **Inspected NEORV32 & Documentation Paths**: `WSL_shared/neorv32/README.md`, `WSL_shared/neorv32/docs/Makefile`, `WSL_shared/neorv32/docs/datasheet/overview.adoc`, `WSL_shared/neorv32/rtl/verilog/Makefile`, `WSL_shared/neorv32/sw/bootloader/makefile`, `WSL_shared/neorv32/sw/example/bus_explorer/makefile`, `WSL_shared/neorv32/sw/example/makefile`, `WSL_shared/neorv32/rtl/core/neorv32_bootrom.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_bootrom_image.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_bootrom_rom.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_bus.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cache.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cache_ram.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cfs.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_clint.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_bitmanip.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_cfu.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_cond.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_crypto.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_fpu.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_muldiv.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_alu_shifter.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_control.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_counters.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_decompressor.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_frontend.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_hwtrig.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_lsu.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_pmp.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_regfile.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_cpu_trace.vhd`, `WSL_shared/neorv32/rtl/core/neorv32_debug_auth.vhd`, `neorv32_workspace/neorv32/README.md`, `neorv32_workspace/neorv32/docs/Makefile`, `neorv32_workspace/neorv32/docs/datasheet/overview.adoc`, `docs/main.tex`, `docs/preamble.sty`, `docs/01_titel.tex`, `docs/Abbreviations.tex`, `docs/Acknowledgment.tex`, `docs/bibliography.bib`.
- **Grounded Symbols**: `dot_sw`, `fill_vectors`, `print_u32`, `print_i32`, `print_speedup`, `main`, `run_software_benchmark`, `run_hardware_benchmark`, `mac_unit`, `Behavioral`, `mac_wb_wrapper`, `apply_sel`, `tb_mac_wb_wrapper`, `Sim`, `tick`, `to_slv32`, `check`, `check_bit`, `wb_write`, `wb_read`, `do_reset`, `push_mac`, `wait_irq`, `neorv32_bootrom`, `neorv32_bootrom_rom`, `neorv32_bus_switch`, `neorv32_bus_reg`, `neorv32_bus_gateway`, `neorv32_bus_io_switch`, `neorv32_bus_amo_rmw`, `neorv32_bus_amo_rvs`, `neorv32_cache`, `neorv32_cache_ram`, `neorv32_cfs`, `neorv32_clint`, `neorv32_clint_mtimecmp`, `neorv32_cpu`, `neorv32_cpu_alu`, `zibi_cmp_f`, `neorv32_cpu_alu_bitmanip`, `leading_zeros_f`, `popcount_f`, `xperm8_f`, `xperm4_f`, `neorv32_cpu_alu_cfu`, `neorv32_cpu_alu_cond`, `neorv32_cpu_alu_crypto`, `lsl_f`, `lsr_f`, `ror_f`, `rol_f`, `xt2_f`, `gfmul_f`, `neorv32_cpu_alu_fpu`, `neorv32_cpu_alu_fpu_normalizer`, `neorv32_cpu_alu_fpu_f2i`, `neorv32_cpu_alu_muldiv`, `abs_f`, `neorv32_cpu_alu_shifter`, `neorv32_cpu_control`, `neorv32_cpu_counters`, `neorv32_cpu_decompressor`, `neorv32_cpu_frontend`, `neorv32_cpu_frontend_ipb`, `neorv32_cpu_hwtrig`, `neorv32_cpu_lsu`, `neorv32_cpu_pmp`, `neorv32_cpu_regfile`, `neorv32_cpu_trace`, `neorv32_cpu_trace_simlog`, `match_f`, `decode_mnemonic_f`, `decode_csr_f`, `decode_operands_f`, `neorv32_debug_auth`.