# ananyasindam-deepgrid/dgrid_prev — Reimplementation Specification

- **Rank**: 53
- **Repository**: `ananyasindam-deepgrid/dgrid_prev`
- **URL**: https://github.com/ananyasindam-deepgrid/dgrid_prev
- **Commit / Snapshot**: `956f1a7365719605a4237628dc9fced08a028852` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`ananyasindam-deepgrid/dgrid_prev` implements **Ztachip**, a multicore, data-aware embedded RISC-V Domain-Specific Architecture (DSA) AI accelerator extended with lightweight LLM inference, an autonomous CAN-bus bridge, and an SD-card bootloader. It targets low-end FPGAs (reference board: Digilent ArtyA7-100T Artix-7) and custom ASICs, delivering 20–50x acceleration over non-accelerated RISC-V (10 fps MobileNet-SSD at 20 GOPS compute).

Core capabilities span five integrated layers:
1. Synthesizable VHDL tensor accelerator RTL paired with an AXI-attached VexRiscv RV32IM soft CPU.
2. A host C++ compiler translating custom `.p` (Pcore tensor kernel) and `.m` (Mcore scheduling) DSL files into Pcore instruction images and generated C control code.
3. Bare-metal RV32IM firmware and tensor-graph libraries for computer vision (Canny, Harris, optical flow, Gaussian, equalization, color conversion), quantized neural networks (MobileNet, SSD-MobileNet), LLM chat (`smollm2-135M`), and UART1-attached WS-TTL-CAN bridging with DDR frame logging.
4. A 16 KB TCM-resident SD-card bootloader for standalone DDR firmware boot.
5. A bare-metal MicroPython RV32IM port exposing accelerated vision and AI pipelines over a serial REPL.

**Explicit Non-Goals**: No OS kernel, MMU, dynamic linker, or POSIX filesystem exists on-target; firmware executes freestanding on a single RV32IM core. Legacy Cortex-M and STM32 blocks guarded in `micropython/ztachip_port/main.c` are inactive scaffolding.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans VHDL (170 files, 5.61 MB) for accelerator RTL, C and C++ (158 files, 2.50 MB) for firmware and compiler, Verilog (14 files, 403 KB) for reference top-levels and VexRiscv JTAG integration, SpinalHDL Scala (2 files) for CPU generation, RISC-V assembly (5 files), Python (10 files) for asset packing and MicroPython demos, Make (5 files), and OpenOCD Tcl scripts.

| Component | Toolchain or Dependency | Target or Purpose | Defining Manifest or Config |
| --- | --- | --- | --- |
| Accelerator RTL | VHDL (IEEE `numeric_std`, `std.standard`) | Dataplane, Pcore, ALU, IALU, FPU, SoC | `HW/src/config.vhd`, `HW/src/ztachip_pkg.vhd` |
| Soft CPU | SpinalHDL Scala, VexRiscv (`rv32im`, 4 KB iCache) | Host control processor on AXI | `HW/riscv/xilinx_jtag/riscv.scala`, `tools/openocd/cpu0.yaml` |
| DSL Compiler | Host `g++` (`-O3`), Flex, Bison, `libm`, `libstdc++` | Compiles `.p` and `.m` DSL inputs | `SW/compiler/Makefile` |
| Embedded Firmware | `riscv32-unknown-elf-gcc` (`-march=rv32im -mabi=ilp32`) | Bare-metal ELF, HEX, ASM, Verilog, `libzta.a` | `SW/makefile`, `SW/linker.ld`, `SW/linker_standalone.ld` |
| Bootloader | `riscv32-unknown-elf-gcc` (`-Os -nostdlib`) | 16 KB TCM BRAM SD-card loader | `SW/bootloader/Makefile`, `SW/bootloader/linker_boot.ld` |
| MicroPython Port | External MicroPython core + `libzta.a`, Python 3 | Embedded REPL firmware (`firmware.hex`) | `micropython/ztachip_port/Makefile`, `micropython/ztachip_port/linker.ld` |
| Asset & SD Tooling | Python 3, NumPy | Model-to-C embedding, SD image preparation | `SW/fs/bin2c.py`, `SW/bootloader/prepare_sdcard.py` |
| Synthesis & Sim | Xilinx Vivado, Altera IP wrappers, GHDL IEEE libs | Bitstream generation, RTL verification | `Documentation/Vivado.md`, `HW/simulation/main.vhd`, `SW/makefile.sim` |
| Debug & Flash | OpenOCD (FTDI or `jtag_tcp`), RISC-V GDB | JTAG firmware upload, QSPI flash programming | `tools/openocd/usb_connect.cfg`, `tools/openocd/soc_init.cfg` |

## 3. Architecture, Directory Layout, and Module Structure

Hardware implements five AXI-coupled functional units attached to VexRiscv, DDR3, and peripherals: **Mcore** (scheduler), **Dataplane** (strided tensor DMA and instruction streamer), **Scratchpad and 16 KB TCM BRAM**, **Stream Processor** (data IO formatting), and a **28-Pcore Tensor Engine** configurable as an in-memory systolic array where each Pcore runs up to 16 threads across private register banks with Scalar, Integer, Vector, and Floating-Point ALUs. Software mirrors this split via a host DSL compiler producing Pcore microcode and Mcore C stubs, linked with a C++ tensor-graph runtime and exposed either natively or through MicroPython.

| Subsystem | Key Files (`referenced_paths`) | Responsibility |
| --- | --- | --- |
| RTL Config & Types | `HW/src/config.vhd`, `HW/src/ztachip_pkg.vhd` | Width constants (`register_width_c`, `accumulator_width_c`, `tid_max_c`), packed records |
| Dataplane (`dp`) | `HW/src/dp/dp.vhd`, `HW/src/dp/dp_core.vhd`, `HW/src/dp/dp_fetch.vhd`, `HW/src/dp/dp_fifo.vhd`, `HW/src/dp/dp_gen.vhd`, `HW/src/dp/dp_gen_core.vhd`, `HW/src/dp/dp_source.vhd`, `HW/src/dp/dp_sink.vhd` | Host command decode, template and instruction FIFO packing, strided address generation, source and sink streaming |
| Tensor Engine (`pcore`) | `HW/src/pcore/pcore.vhd`, `HW/src/pcore/core.vhd`, `HW/src/pcore/instr.vhd`, `HW/src/pcore/instr_fetch.vhd`, `HW/src/pcore/instr_decoder2.vhd`, `HW/src/pcore/instr_dispatch2.vhd`, `HW/src/pcore/register_bank.vhd`, `HW/src/pcore/register_file.vhd`, `HW/src/pcore/xregister_file.vhd`, `HW/src/pcore/rom.vhd`, `HW/src/pcore/stream.vhd` | 16-thread round-robin fetch, MU and IMU operand decode, dispatch, register storage, format converters, stream interface |
| Compute Units | `HW/src/alu/alu.vhd`, `HW/src/ialu/ialu.vhd`, `HW/src/ialu/iregister_file.vhd`, `HW/src/ialu/iregister_ram.vhd`, `HW/src/fpu/fpu.vhd`, `HW/src/fpu/falu.vhd`, `HW/src/fpu/falu2.vhd`, `HW/src/fpu/falu_core.vhd`, `HW/src/fpu/fp12.vhd`, `HW/src/fpu/fp2int.vhd`, `HW/src/fpu/fp_floor.vhd`, `HW/src/fpu/fpmax.vhd` | Saturating vector ALU, thread index integer ALU and RAM, FP12 and floating-point arithmetic pipeline |
| SoC, Platform & Ref | `HW/src/soc/soc_base.vhd`, `HW/src/soc/tcm.vhd`, `HW/riscv/xilinx_jtag/riscv.v`, `HW/riscv/sim/riscv.vhd`, `HW/platform/Altera/DPRAM.vhd`, `HW/platform/Altera/SPRAM.vhd`, `HW/platform/simulation/DPRAM.vhd`, `HW/platform/simulation/FP32_ADDSUB.vhd`, `HW/examples/GHRD/main.v`, `HW/examples/GHRD/uart_loopback/uart_loopback.srcs/sources_1/new/uart.v` | AXI SoC integration, 16 KB TCM BRAM, target-specific memory wrappers, GHRD board top-level, UART loopback |
| Simulation Harness | `HW/simulation/main.vhd`, `HW/simulation/mem32.vhd`, `HW/simulation/mem64.vhd`, `HW/simulation/mem128.vhd`, `SW/sim/test.c`, `SW/sim/linker.ld`, `SW/makefile.sim` | Behavioral RTL testbench with 32-, 64-, and 128-bit memory models and kernel C tests |
| DSL Compiler | `SW/compiler/main.cpp`, `SW/compiler/ast.cpp`, `SW/compiler/class.cpp`, `SW/compiler/config.cpp`, `SW/compiler/const.cpp`, `SW/compiler/gen.cpp`, `SW/compiler/graph.cpp`, `SW/compiler/ident.cpp`, `SW/compiler/instruction.cpp` | Front-end AST pruning, class and identifier analysis, IR generation, optimization, register-graph allocation, Mcore export |
| Runtime & Apps | `SW/base/crt.S`, `SW/base/task.S`, `SW/base/newlib.c`, `SW/base/config.h`, `SW/base/tensor.h`, `SW/base/tensor.cpp`, `SW/base/graph.h`, `SW/base/graph.cpp`, `SW/src/main.cpp`, `SW/src/vision_ai.cpp`, `SW/src/chat.cpp`, `SW/src/test.cpp`, `SW/src/soc.cpp`, `SW/src/can_bridge.h`, `SW/src/can_bridge.cpp`, `SW/src/mpy.h`, `SW/src/mpy.cpp` | Bare-metal startup, cooperative tasking, tensor and graph runtime, mode dispatchers, SoC and CAN drivers, MicroPython bridge |
| Kernel Libraries | `SW/apps/canny/canny.cpp`, `SW/apps/color/color.cpp`, `SW/apps/equalize/equalize.cpp`, `SW/apps/gaussian/gaussian.cpp`, `SW/apps/harris/harris.cpp`, `SW/apps/gdi/gdi.cpp`, `SW/apps/nn/nn.cpp`, `SW/apps/llm/llm.cpp`, `SW/apps/llm/tokenizer.cpp`, `SW/apps/llm/gguf/Makefile` | Accelerated vision kernels, graphics overlay, quantized NN layers, SmolLM2 tokenizer and GGUF weight tooling |
| Bootloader & FS | `SW/bootloader/boot_crt.S`, `SW/bootloader/boot_main.c`, `SW/bootloader/prepare_sdcard.py`, `SW/fs/bin2c.py`, `SW/fs/labelmap.txt`, `SW/fs/labels_mobilenet_quant_v1_224.txt` | TCM SD-card firmware loader, SD image packager, C-array inference asset generator |
| MicroPython | `micropython/ztachip_port/main.c`, `micropython/ztachip_port/zta.c`, `micropython/ztachip_port/uart_core.c`, `micropython/ztachip_port/crt.S`, `micropython/ztachip_port/setjmp.S`, `micropython/ztachip_port/mpconfigport.h`, `micropython/ztachip_port/mphalport.h`, `micropython/ztachip_port/qstrdefsport.h` | RISC-V MicroPython VM port, serial REPL, native `zta` bindings, 8 Python demos under `micropython/examples/edge_detection.py` and siblings |

## 4. Entry Points and Execution Flow

The repository defines five primary execution entry points across host compilation, bare-metal RISC-V firmware, bootloader, MicroPython, and RTL hardware simulation.

1. **Host DSL Compiler (`SW/compiler/main.cpp::main`)**: Initializes constant and identifier tables, parses CLI flags (`-v`, one `.m` file, one `.p` file), loads compiler config via `cConfig::Load(0, 0)`, invokes Bison `yyparse()` on the `.p` file, executes AST pruning, codegen, register allocation, and binary image emission, then processes the `.m` file into C source and module exports.
2. **Standalone Bare-Metal Firmware (`SW/base/crt.S` -> `SW/src/main.cpp::main`)**: `crt.S` initializes stack, `.bss`, and C++ constructors, then calls `main()`. `main()` unconditionally calls `ztaInit()` and `GdiInit()`, then enters a compile-time selected infinite loop:
   - `ZTACHIP_UNIT_TEST`: repeats `test()` (`SW/src/test.cpp`).
   - `ZTACHIP_LLM_TEST`: repeats `chat()` (`SW/src/chat.cpp`, `SW/apps/llm/llm.cpp`).
   - `ZTACHIP_VISION_TEST` (default): calls `DisplayInit(DISPLAY_WIDTH, DISPLAY_HEIGHT)` and `CameraInit(WEBCAM_WIDTH, WEBCAM_HEIGHT)`, then loops `vision_ai()` (`SW/src/vision_ai.cpp`, switching demos on button0).
   - `ZTACHIP_CAN_TEST`: calls `CanBridgeInit()`, sets LED pattern `0x05`, prints `CanLogGetPtr()`, polls `CanReceive(&rx)` to log frames via `CanLogFrame(&rx)` while toggling `LED[0]`, and transmits a heartbeat frame every 100 ms (`TimeGet() - last_tick >= 100000`).
3. **SD-Card Bootloader (`SW/bootloader/boot_crt.S` -> `SW/bootloader/boot_main.c`)**: Resides in 16 KB `TCM` BRAM (`SW/bootloader/linker_boot.ld`), initializes SPI SD card IO, streams the standalone DDR firmware image (`SW/linker_standalone.ld`) into DDR memory, and jumps to its entry vector.
4. **MicroPython Port (`micropython/ztachip_port/crt.S` -> `micropython/ztachip_port/main.c::main`)**: Captures `stack_top`, calls `MPY_Init()` (`SW/src/mpy.cpp`), initializes the heap with `gc_init(mpy_heap, mpy_heap + sizeof(mpy_heap))` and VM with `mp_init()`, runs `pyexec_friendly_repl()` (or event-driven `pyexec_event_repl_process_char` when `MICROPY_REPL_EVENT_DRIVEN` is set, or `pyexec_frozen_module("frozentest.py", false)` when compiler is disabled), and calls `mp_deinit()`.
5. **Hardware & Simulation Top-Levels**: FPGA reference design enters at `HW/examples/GHRD/main.v` instantiating `soc_base` (`HW/src/soc/soc_base.vhd`) and VexRiscv (`HW/riscv/xilinx_jtag/riscv.v`); RTL simulation enters at `HW/simulation/main.vhd` using `HW/riscv/sim/riscv.vhd` and behavioral memory models (`HW/simulation/mem32.vhd`, `HW/simulation/mem64.vhd`, `HW/simulation/mem128.vhd`).

```text
Host Build:  [.p, .m] -> SW/compiler/main.cpp -> [.m.c, .hex, .p.img]
             [models, labels] -> SW/fs/bin2c.py -> C arrays
             [SW sources + .m.c] -> riscv32-unknown-elf-gcc -> ztachip.elf + libzta.a
Target Boot: [Reset] -> (TCM boot_main.c -> DDR load) OR (OpenOCD JTAG -> GDB load)
             -> crt.S -> main() -> ztaInit() -> AXI writes -> dp_fetch -> dp_core -> 28x pcore
```

## 5. Core Data Models, Schemas, and State

### Hardware Packed Records and Width Parameters
All VHDL bit-widths and structured bus records are centralized in `HW/src/config.vhd` (`package config`) and `HW/src/ztachip_pkg.vhd` (`package ztachip_pkg`). Bit-packing across dataplane and FPU FIFOs strictly follows MSB-first contiguous slicing (`len_v` increments from `0` downward from `q_v'length - 1`).

| Record or Type | Defining Module | Key Fields and Invariants |
| --- | --- | --- |
| `dp_instruction_t` | `HW/src/dp/dp_fetch.vhd`, `HW/src/ztachip_pkg.vhd` | `opcode`, `condition`, 1-bit `vm`, `source.stride0` and multi-dimensional source and destination strided transfer descriptors; packed into `dp_fifo_record_t` |
| `dp_instruction_generic_t` | `HW/src/dp/dp_fetch.vhd` | `opcode`, `condition`, 1-bit `vm`, `param`; shares `dp_fifo_record_t` wire representation with transfer instructions |
| `dp_template_t` | `HW/src/dp/dp_fetch.vhd` | Reusable source and destination address-stride templates packed into `dp_template_record_t` for `opcode_exec_decode` |
| `fpu_instruction_t` | `HW/src/fpu/fpu.vhd` | `opcode` (`fpu_opcode_t`), `A_addr`, `B_addr`, `C`, plus control flags `last_in`, `fast_in`, `floor_in`, `abs_in`; packed into `fpu_instruction_rec_t` |
| `tid_t` & `tid_mask_t` | `HW/src/pcore/instr_fetch.vhd` | 4-bit thread count selector (`tid_mask_t`) mapping to `tid_max_c` = 16 hardware thread slots per Pcore |
| `register_attr_t` & `dp_data_model_t` | `HW/src/pcore/instr_decoder2.vhd` | Register bank addressing attributes, scalar or vector lane flag (`vector_in`), and memory layout model for `encode_mu_parm` |
| `fp12` & `bfloat` | `HW/src/pcore/core.vhd`, `HW/src/fpu/fp12.vhd` | Custom 12-bit float (`int_in(10 downto 7)` 4-bit exponent, `fp12_mantissa_width_c` mantissa) widened to `2*data_width_c` bfloat16 |

### Software Entities and Runtime State

```c
/* CAN bus frame state in SW/src/can_bridge.h and SW/src/main.cpp */
typedef struct {
    uint32_t can_id;    /* 11-bit or 29-bit CAN arbitration ID; heartbeat uses 0x00000601 */
    uint8_t  dlc;       /* Payload length in bytes (0..8); heartbeat sets 8 */
    uint8_t  data[8];   /* Frame payload; heartbeat sends {0x01, 0, 0, 0, 0, 0, 0, 0} */
} CanFrame_t;
```

- **Compiler IR (`SW/compiler/main.cpp`, `SW/compiler/ast.cpp`, `SW/compiler/instruction.cpp`)**: Global AST root `cAstNode *root`, global instruction list `cInstructions PROGRAM`, mode flags `M_ISFLOAT` (forced `false` during `.m` and `.p` compilation) and `M_VERBOSE`. Static registries reside in `cConstant`, `cIdentifier`, `cClass`, `cConfig`, `cGraph`, and `cMcore`.
- **Tensor & Graph State (`SW/base/tensor.h`, `SW/base/tensor.cpp`, `SW/base/graph.h`, `SW/base/graph.cpp`)**: Represents multi-dimensional typed memory buffers and directed execution graphs scheduling vision, NN, and LLM layers across Mcore and Pcore queues with double-buffered scratchpad and DDR staging.
- **CAN Bridge DDR Log (`SW/src/can_bridge.h`, `SW/src/can_bridge.cpp`, `SW/src/main.cpp`)**: Maintains a DDR-backed frame log exposed via `CanLogGetPtr()`, appended monotonically on each `CanReceive(&rx)` via `CanLogFrame(&rx)`, with `frame_count` tracking total received frames and driving `LED[0]`.
- **MicroPython VM State (`micropython/ztachip_port/main.c`)**: Static `mpy_heap[MICROPY_HEAP_SIZE]` managed by MicroPython's mark-sweep collector, `stack_top` captured in `main()` for conservative stack root scanning, and `void *__dso_handle = 0` neutralizing bare-metal C++ destructor registration.
- **VexRiscv Hardware State (`tools/openocd/cpu0.yaml`, `tools/openocd/soc_init.cfg`)**: Single little-endian core (`coreid 0`) at debug base `0xFFB80000`, 0 hardware breakpoints, cached `iBus` (4,096 bytes total, 32 bytes per line) flushed via instruction sequence `[4111, 19, 19, 19]` (`fence.i` followed by three `nop`s).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This system exposes no HTTP or REST web routes; all external boundaries are CLI tools, hardware JTAG debug interfaces, UART serial consoles, CAN bus framing over UART1, and embedded MicroPython module APIs.

### Host DSL Compiler CLI (`SW/compiler/main.cpp`)

| Flag or Argument | Format & Constraints | Behavior & Exit Status |
| --- | --- | --- |
| `-v` or `-V` | Optional first flag (case-insensitive) | Sets `M_VERBOSE = true`; requires at least 4 total `argv` entries |
| `<name>.m` | Exactly one M-core file (`len >= 3`) | Input to `cMcore::Process`; derives `<name>.m.c`, `<name>.hex`, `<name>.p.img`, `<name>.p.h`, `<name>.b` |
| `<name>.p` | Exactly one P-core file (`len >= 3`) | Input opened as `yyin` for Flex and Bison `yyparse()` |
| `-L`, `-M` | Legacy link and hex-map flags | Deprecated; prints usage if `argc < 5`, then triggers `assert(0)` |
| Exit Codes | `0` on success; `-1` on error | Returns `-1` on invalid arg count, file open failure, or `error()` (`exit(-1)`) |

### OpenOCD JTAG, Flash, and Debug Protocols

| Config File | Interface & Protocol | Parameters & Exposed Procedures |
| --- | --- | --- |
| `tools/openocd/usb_connect.cfg` | FTDI JTAG or `jtag_tcp` (`SPINAL_SIM=yes`) | Hardware: Digilent FTDI VID `0x0403` PID `0x6010`, ch 0, layout `0x00e8 0x60eb`, falling TDO, 30,000 kHz. Sim: TAP `fpga_spinal.bridge` ID `0x10001fff`, IR len 4 |
| `tools/openocd/xilinx-xc7.cfg` | Xilinx 7-Series JTAG TAP (`xc7.tap`) | IR length 6, `-ignore-version`, 34 supported Artix, Kintex, Virtex IDs; `xc7_program` issues `XC7_JSHUTDOWN` (`0x0d`), `XC7_JPROGRAM` (`0x0b`), `runtest 60000`, `XC7_BYPASS` (`0x3f`) |
| `tools/openocd/jtagspi.cfg` | QSPI Flash via JTAG proxy (`USER1 = 0x02`) | `jtagspi_init <chain_id> <proxy_bit>` loads proxy bitstream and probes SPI flash; `jtagspi_program <bin> <addr>` erases, writes, and verifies |
| `tools/openocd/soc_init.cfg` | VexRiscv GDB target (`saxon.cpu0`) | Little-endian core 0, `-dbgbase 0xFFB80000`, `readWaitCycles 40`, `jtagMapping 3 3 0 1 2 2` (hardware only), `poll_period 50`, issues `soft_reset_halt` |

### Embedded Runtime, Serial, CAN, and MicroPython Interfaces

| Interface | Defining Files | Protocol & Function Contracts |
| --- | --- | --- |
| Vision & Runtime C API | `SW/src/main.cpp`, `SW/src/soc.cpp`, `SW/src/vision_ai.cpp`, `SW/apps/gdi/gdi.cpp` | `ztaInit()`, `GdiInit()`, `DisplayInit(w, h)`, `CameraInit(w, h)`, `TimeGet()` (microseconds), `LedSetState(mask)`, button0 mode switching |
| CAN Bridge API | `SW/src/can_bridge.h`, `SW/src/can_bridge.cpp`, `SW/src/main.cpp` | UART1 transport to WS-TTL-CAN module: `CanBridgeInit()`, `CanReceive(CanFrame_t*)`, `CanSend(const CanFrame_t*)`, `CanLogFrame(const CanFrame_t*)`, `CanLogGetPtr()` |
| MicroPython Serial REPL | `micropython/ztachip_port/main.c`, `micropython/ztachip_port/uart_core.c`, `micropython/ztachip_port/mphalport.h` | USB-UART console with hardware flow control disabled; supports standard REPL, Ctrl+E paste mode, Ctrl+D execution, and `do_str(src, input_kind)` |
| MicroPython `zta` Module | `micropython/ztachip_port/zta.c`, `SW/src/mpy.h`, `SW/src/mpy.cpp` | Native C module initialized by `MPY_Init()` exposing Ztachip vision and AI pipelines used by `micropython/examples/object_detect.py`, `micropython/examples/image_classification.py`, `micropython/examples/motion_detect.py`, `micropython/examples/edge_detection.py`, `micropython/examples/point_of_interest.py`, `micropython/examples/blurring.py`, `micropython/examples/monochrome.py`, and `micropython/examples/advanced_example.py` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Ten-Stage DSL Compilation Pipeline (`SW/compiler/main.cpp`)
Compilation transforms paired Pcore (`.p`) and Mcore (`.m`) DSL files into hardware microcode and host C dispatchers in deterministic order:

```python
# Deterministic compilation sequence in SW/compiler/main.cpp::main
cConstant.Init(); cIdentifier.Init()
parse_cli_args(argv)          # exactly one .m and one .p; optional -v; reject -L and -M
yyin = fopen(pfileInput, "r")
assert cConfig.Load(0, 0) == 0
outfp  = fopen(pfileOutput, "wb")    # <base>.hex
outfp2 = fopen(pfileOutput2, "wb")   # <base>.p.img
fprintf(outfp, ".MODULE BEGIN\n")
if yyparse() == 0:
    prune(root, True)                # drop structural noise, fold constant arithmetic
    cClass.scan(root)                # index DSL class declarations
    cIdentifier.Process(root)        # bind variables and storage classes
    prune(root, False)               # post-binding AST simplification
    cGEN.gen(root)                   # emit target IR into global PROGRAM
    cInstruction.Optimize(root)      # peephole and instruction scheduling passes
    cConstant.Allocate(root)         # assign constant pool slots
    cGraph.Build(PROGRAM.getFirst()) # interference graph register allocation
    cInstruction.Generate(outfp, outfp2)
cMcore.Process(mfileInput, mfileOutput) # emit <base>.m.c
cMcore.GenExport(outfp)                 # append Mcore symbol exports to <base>.hex
fprintf(outfp, ".MODULE END\n")
```

### 7.2 Dataplane Command Decoding and FIFO Bit-Packing (`HW/src/dp/dp_fetch.vhd`)
Host AXI writes to the dataplane configure reusable source and destination address templates (`pack_dp_template`, `unpack_dp_template`), then trigger execution via `opcode_exec_decode` (strided transfers with `src_template_in`, `dest_template_in`, `datatype_in`, `source_bus_id_in`, `dest_bus_id_in`, `mcast_in`, `count_in`, and `data_in`) or `opcode_generic_decode` (barrier and control instructions). Decoded structures are serialized into `dp_fifo` (`HW/src/dp/dp_fifo.vhd`) via `pack_fifo` or `pack_generic_fifo` using identical MSB-first header positions (`opcode`, `condition`, `vm`) so `dp_core` (`HW/src/dp/dp_core.vhd`) can inspect instruction class before dispatching to `dp_gen`, `dp_gen_core`, `dp_source`, and `dp_sink`.

### 7.3 Pcore 16-Thread Scheduling and Operand Resolution
Within each Pcore (`HW/src/pcore/pcore.vhd`), `instr_fetch` (`HW/src/pcore/instr_fetch.vhd`) manages up to 16 concurrent threads (`tid_max_c`) to hide pipeline latency:
- `gen_task_mask(tid_mask_in)` expands a 4-bit unsigned active-thread count `n` (`"0000"` through `"1111"`) into a 16-bit thermometer mask with bits `n downto 0` asserted (`"0000"` -> `0x0001`, `"0001"` -> `0x0003`, ..., `"0111"` -> `0x00FF`, `"1111"` -> `0xFFFF`).
- `mask2num(gnt)` converts the arbitrated one-hot thread grant vector into numeric `tid_t`.
- `instr_decoder2` (`HW/src/pcore/instr_decoder2.vhd`) resolves operand addresses in parallel:
  - `encode_mu_parm(attr_in, parm_in, tid_in, i0_in, i1_in, vector_in, data_model_in)` computes effective main-unit register bank addresses combining thread ID, integer index registers `i0_in` and `i1_in`, vector mode, and memory model.
  - `encode_imu_parm(parm_in, c_in, tid_in, ireg_in, lane_in, result_in)` selects integer-unit operands from constant zero (`imu_instruction_parm_zero_c`), immediate `c_in`, thread ID, integer register file (`iregister_file`), vector lane index, or forwarded ALU result.
- `instr_dispatch2` (`HW/src/pcore/instr_dispatch2.vhd`) routes decoded micro-ops to `alu`, `ialu`, `fpu`, `register_bank`, `register_file`, `xregister_file`, and `stream`.

### 7.4 Hardware Numeric Saturation and Type Conversions
Numeric datapaths enforce deterministic fixed-point saturation and low-precision floating-point conversion:

```vhdl
-- Saturation rule in HW/src/alu/alu.vhd::saturation
if input_in(accumulator_width_c-1) = '0' then
   if input_in(accumulator_width_c-1 downto register_width_c-1) = all_zeros_c then
      output_v := input_in(register_width_c-1 downto 0);
   else
      output_v := max_positive_register_value;  -- positive clamp
   end if;
else
   if input_in(accumulator_width_c-1 downto register_width_c-1) = all_ones_c then
      output_v := input_in(register_width_c-1 downto 0);
   else
      output_v := min_negative_register_value;  -- negative clamp
   end if;
end if;
```

In `HW/src/pcore/core.vhd`:
- `short2int` sign-extends `data_width_c` bits to `register_width_c` replicating bit `data_width_c-1`.
- `ushort2int` zero-extends `data_width_c` bits to `register_width_c`.
- `int2short` truncates register width to `data_width_c`.
- `int2bfloat` unpacks FP12 fields (`exp_v(3 downto 0) := int_in(10 downto 7)`, zero-padded to 8 bits; `mantissa_v := int_in(fp12_mantissa_width_c-1 downto 0)`), emitting all-zero `2*data_width_c` output when both exponent and mantissa are zero and scaling non-zero values into bfloat16 format for `fpu` (`HW/src/fpu/fpu.vhd`, `HW/src/fpu/falu.vhd`, `HW/src/fpu/falu2.vhd`, `HW/src/fpu/falu_core.vhd`, `HW/src/fpu/fp2int.vhd`, `HW/src/fpu/fp_floor.vhd`, `HW/src/fpu/fpmax.vhd`).
- `fpu.vhd::pack_instruction` and `unpack_instruction` serialize `opcode`, `A_addr`, `B_addr`, `C`, and control modifiers (`last_in`, `fast_in`, `floor_in`, `abs_in`) through the FPU pipeline queue.

### 7.5 CAN Bridge Polling Loop and MicroPython GC
- **CAN Control Loop (`SW/src/main.cpp`)**: Runs a non-blocking superloop with zero interrupt dependency (`irqCallback` is empty). Each iteration checks `CanReceive(&rx)`; if a frame is present, calls `CanLogFrame(&rx)`, increments `frame_count`, and writes `frame_count & 1` via `LedSetState`. Independently, when unsigned subtraction `(TimeGet() - last_tick) >= 100000` holds (wrap-safe 32-bit microsecond timer), updates `last_tick = TimeGet()` and transmits an 8-byte command frame (`can_id = 0x00000601`, `dlc = 8`, `data[0] = 0x01`) via `CanSend(&tx)`.
- **MicroPython Conservative GC (`micropython/ztachip_port/main.c::gc_collect`)**: Calls `gc_collect_start()`, scans machine words on the C stack from `&dummy` up to `stack_top` via `gc_collect_root(&dummy, ((mp_uint_t)stack_top - (mp_uint_t)&dummy) / sizeof(mp_uint_t))`, ends collection with `gc_collect_end()`, and prints stats with `gc_dump_info(&mp_plat_print)`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Variable or Macro | Default | Scope & File | Effect |
| --- | --- | --- | --- |
| `VISION_TEST`, `UNIT_TEST`, `LLM_TEST`, `CAN_TEST` | `VISION_TEST=yes`, others `no` | `SW/makefile` | Defines `ZTACHIP_VISION_TEST`, `ZTACHIP_UNIT_TEST`, `ZTACHIP_LLM_TEST`, or `ZTACHIP_CAN_TEST` |
| `STANDALONE` | `no` | `SW/makefile` | Selects `SW/linker_standalone.ld` (DDR-only image for SD boot) instead of `SW/linker.ld` |
| `DEBUG`, `BENCH`, `MULDIV` | `no`, `no`, `yes` | `SW/makefile` | Toggles `-O0` vs `-O3`, `-fno-inline`, and `rv32im` vs `rv32i` toolchain path |
| `SIFIVE_GCC_PACK`, `RISCV_PATH`, `RISCV_NAME` | `yes`, opt-riscv prefix, `riscv32-unknown-elf` | `SW/makefile`, `SW/bootloader/Makefile` | Configures RISC-V GCC binary prefix and C library lookup |
| `CROSS`, `MICROPY_ROM_TEXT_COMPRESSION`, `ZTACHIP` | `1`, `1`, required env var | `micropython/ztachip_port/Makefile` | Enables RV32IM cross-build, ROM string compression, and locates `libzta.a` and headers |
| `SPINAL_SIM`, `MURAX_CPU0_YAML`, `CHIPNAME`, `JTAGSPI_IR` | `no`, required, `xc7`, `0x02` | `tools/openocd/usb_connect.cfg`, `tools/openocd/soc_init.cfg`, `tools/openocd/xilinx-xc7.cfg`, `tools/openocd/jtagspi.cfg` | Switches between hardware FTDI JTAG and TCP RTL simulation, CPU YAML, FPGA TAP, and QSPI IR |

### Error Taxonomy and Edge Cases
- **Compiler Fatal Errors (`SW/compiler/main.cpp`)**: Syntax, missing-config, duplicate-extension, or short-filename (`len < 3`) conditions invoke `error(lineNo, msg)` and terminate immediately with `exit(-1)`. Illegal AST downcasts call `cast_error()` and abort via `assert(0)`. Non-fatal diagnostics print via `warning(lineNo, msg)`.
- **MicroPython Filesystem & Trap Edge Cases (`micropython/ztachip_port/main.c`)**: Target has no mounted filesystem; `mp_lexer_new_from_file` raises `MP_ENOENT`, `mp_import_stat` returns `MP_IMPORT_STAT_NO_EXIST`, and `mp_builtin_open` returns `mp_const_none`. Unhandled `nlr_jump_fail` and `__fatal_error` halt in infinite spin loops; failed assertions print expression, file, and line via `__assert_func` before halting. `gc_collect` explicitly does not spill or scan CPU registers, so live Python heap pointers held solely in registers across allocations are at risk unless kept on stack.
- **Bare-Metal Constraints**: `SW/src/main.cpp` and `micropython/ztachip_port/main.c` define `void *__dso_handle = 0` because bare-metal binaries never exit. Bootloader binary (`SW/bootloader/Makefile`) must stay strictly under 16 KB to fit inside `TCM` BRAM (`HW/src/soc/tcm.vhd`). USB-UART connections to MicroPython require serial flow control disabled.

### Deployment and CI Packaging
- **JTAG Development Upload**: Launch OpenOCD with `tools/openocd/usb_connect.cfg` and `tools/openocd/soc_init.cfg` (pointing `MURAX_CPU0_YAML` to `tools/openocd/cpu0.yaml`), attach RISC-V GDB, transfer `ztachip.elf` or `firmware.elf`, and continue execution.
- **Persistent Flash & Standalone SD Boot**: Program FPGA bitstreams to QSPI flash via `jtagspi_init` and `jtagspi_program` (`tools/openocd/jtagspi.cfg`). For autonomous field deployment (such as `CAN_TEST=yes STANDALONE=yes`), embed `bootloader.hex` into 16 KB TCM BRAM and package `ztachip.bin` onto an SD card using `SW/bootloader/prepare_sdcard.py`.
- **CI Automation**: `.github/workflows/push.yml` executes `.github/scripts/build.sh` on `ubuntu-latest` for pushes to `master` and pull requests touching software files; `.github/workflows/release.yml` publishes GitHub Releases on `v*` tags.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
Ensure `riscv32-unknown-elf-gcc` (built with `--with-arch=rv32im --with-abi=ilp32`), host `g++`, `flex`, `bison`, Python 3, and NumPy are installed and on `PATH`.

```bash
# 1. Automated CI software build from repository root
chmod +x .github/scripts/build.sh
.github/scripts/build.sh

# 2. Manual build sequence (run each command inside the directory of its listed file)
#    a) Host DSL compiler (directory of SW/compiler/Makefile)
make clean all
#    b) Inference assets (directory of SW/fs/bin2c.py)
python3 bin2c.py
#    c) Kernels and standalone firmware + libzta.a (directory of SW/makefile)
make clean all -f makefile.kernels
make clean all
#    d) Optional CAN standalone DDR image (directory of SW/makefile)
make clean all CAN_TEST=yes VISION_TEST=no STANDALONE=yes
#    e) Optional 16 KB TCM SD bootloader (directory of SW/bootloader/Makefile)
make clean all
#    f) Optional MicroPython firmware (directory of micropython/ztachip_port/Makefile)
make clean && make
```

- **Kernel Simulation**: Build kernel tests with `SW/makefile.sim` and `SW/sim/test.c` (`SW/sim/linker.ld`), then run RTL simulation via `HW/simulation/main.vhd` using behavioral memory wrappers (`HW/platform/simulation/DPRAM.vhd`, `HW/platform/simulation/FP32_ADDSUB.vhd`) and GHDL IEEE libraries.
- **Unit, Vision, LLM, and CAN Testing**: Toggle `UNIT_TEST=yes`, `VISION_TEST=yes`, `LLM_TEST=yes`, or `CAN_TEST=yes` in `SW/makefile`, load via OpenOCD and GDB, and observe VGA display, UART console, LEDs, or DDR CAN log.

### Ordered Reimplementation Steps
1. **Hardware Foundation**: Recreate `HW/src/config.vhd` and `HW/src/ztachip_pkg.vhd` constants and packed bitfield types, plus target memory primitives (`HW/platform/simulation/DPRAM.vhd`, `HW/platform/Altera/DPRAM.vhd`).
2. **Compute & Dataplane RTL**: Implement saturating `alu`, `ialu` with `iregister_file`, `fpu` with FP12 and bfloat16 conversion (`core.vhd`, `fp12.vhd`), 16-thread `pcore` fetch, decode, and dispatch (`instr_fetch.vhd`, `instr_decoder2.vhd`, `instr_dispatch2.vhd`), and strided `dp` DMA (`dp_fetch.vhd`, `dp_core.vhd`, `dp_gen.vhd`, `dp_source.vhd`, `dp_sink.vhd`).
3. **SoC Integration**: Wire 28 Pcores, Mcore, scratchpad, `TCM` (`HW/src/soc/tcm.vhd`), AXI bus, VexRiscv (`HW/riscv/xilinx_jtag/riscv.scala`), and board IO in `HW/src/soc/soc_base.vhd` and `HW/examples/GHRD/main.v`.
4. **DSL Compiler**: Implement Flex and Bison grammar, AST pruner, class and identifier passes, IR code generator, constant allocator, register interference graph, `.hex` and `.p.img` emitter, and `.m.c` generator per `SW/compiler/main.cpp`.
5. **Bare-Metal Runtime & Libraries**: Implement `SW/base/crt.S`, `SW/base/task.S`, `SW/base/newlib.c`, `SW/base/tensor.cpp`, `SW/base/graph.cpp`, `SW/src/soc.cpp`, `SW/src/can_bridge.cpp`, and vision, NN, and LLM kernels under `SW/apps/nn/nn.cpp`, `SW/apps/llm/llm.cpp`, and vision modules.
6. **Bootloader & MicroPython**: Implement the 16 KB TCM SD loader (`SW/bootloader/boot_main.c`, `SW/bootloader/prepare_sdcard.py`) and the MicroPython VM port (`micropython/ztachip_port/main.c`, `micropython/ztachip_port/zta.c`, `micropython/ztachip_port/uart_core.c`) linked against `libzta.a`.
7. **Verification**: Validate RTL with `HW/simulation/main.vhd` and `SW/sim/test.c`, compile all firmware targets via `.github/scripts/build.sh`, and confirm JTAG upload using `tools/openocd/usb_connect.cfg` and `tools/openocd/soc_init.cfg`.

### Grounded Source Provenance

- **Inspected Entry Points & Manifests**: `README.md`, `Documentation/Overview.md`, `SW/makefile`, `SW/makefile.kernels`, `SW/makefile.quant`, `SW/makefile.sim`, `SW/linker.ld`, `SW/linker_standalone.ld`, `SW/bootloader/Makefile`, `SW/bootloader/linker_boot.ld`, `SW/compiler/Makefile`, `SW/compiler/main.cpp`, `SW/src/main.cpp`, `micropython/ztachip_port/Makefile`, `micropython/ztachip_port/main.c`, `micropython/ztachip_port/linker.ld`, `.github/workflows/push.yml`, `.github/workflows/release.yml`, `.github/scripts/build.sh`, `.github/FUNDING.yml`.
- **Inspected Hardware & Tool Configs**: `HW/src/config.vhd`, `HW/src/ztachip_pkg.vhd`, `HW/src/alu/alu.vhd`, `HW/src/dp/dp.vhd`, `HW/src/dp/dp_core.vhd`, `HW/src/dp/dp_fetch.vhd`, `HW/src/dp/dp_fifo.vhd`, `HW/src/dp/dp_gen.vhd`, `HW/src/dp/dp_gen_core.vhd`, `HW/src/dp/dp_sink.vhd`, `HW/src/dp/dp_source.vhd`, `HW/src/fpu/fpu.vhd`, `HW/src/fpu/falu.vhd`, `HW/src/fpu/falu2.vhd`, `HW/src/fpu/falu_core.vhd`, `HW/src/fpu/fp12.vhd`, `HW/src/fpu/fp2int.vhd`, `HW/src/fpu/fp_floor.vhd`, `HW/src/fpu/fpmax.vhd`, `HW/src/ialu/ialu.vhd`, `HW/src/ialu/iregister_file.vhd`, `HW/src/ialu/iregister_ram.vhd`, `HW/src/pcore/pcore.vhd`, `HW/src/pcore/core.vhd`, `HW/src/pcore/instr.vhd`, `HW/src/pcore/instr_fetch.vhd`, `HW/src/pcore/instr_decoder2.vhd`, `HW/src/pcore/instr_dispatch2.vhd`, `HW/src/pcore/register_bank.vhd`, `HW/src/pcore/register_file.vhd`, `HW/src/pcore/xregister_file.vhd`, `HW/src/pcore/rom.vhd`, `HW/src/pcore/stream.vhd`, `HW/src/soc/soc_base.vhd`, `HW/src/soc/tcm.vhd`, `tools/openocd/cpu0.yaml`, `tools/openocd/jtagspi.cfg`, `tools/openocd/soc_init.cfg`, `tools/openocd/usb_connect.cfg`, `tools/openocd/xilinx-xc7.cfg`.
- **Inspected Symbols**: `main`, `error`, `warning`, `cast_error`, `irqCallback`, `do_str`, `gc_collect`, `mp_lexer_new_from_file`, `mp_import_stat`, `nlr_jump_fail`, `__fatal_error`, `__assert_func`, `mp_builtin_open`, `alu`, `saturation`, `dp`, `dp_core`, `dp_fetch`, `dp_fifo`, `dp_gen`, `dp_gen_core`, `dp_sink`, `dp_source`, `pack_dp_template`, `unpack_dp_template`, `pack_fifo`, `unpack_fifo`, `pack_generic_fifo`, `unpack_generic_fifo`, `opcode_exec_decode`, `opcode_generic_decode`, `fpu`, `falu`, `falu2`, `falu_core`, `fp12`, `fp2int`, `fp_floor`, `fpmax`, `pack_instruction`, `unpack_instruction`, `ialu`, `iregister_file`, `iregister_ram`, `pcore`, `core`, `short2int`, `ushort2int`, `int2short`, `int2bfloat`, `instr`, `instr_fetch`, `gen_task_mask`, `mask2num`, `instr_decoder2`, `encode_mu_parm`, `encode_imu_parm`, `instr_dispatch2`, `register_bank`, `register_file`, `xregister_file`, `rom`, `stream`, `soc_base`, `TCM`.