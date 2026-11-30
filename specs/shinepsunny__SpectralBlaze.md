# shinepsunny/SpectralBlaze — Reimplementation Specification

- **Rank**: 21
- **Repository**: `shinepsunny/SpectralBlaze`
- **URL**: https://github.com/shinepsunny/SpectralBlaze
- **Commit / Snapshot**: `44aa9a2f8f7972def667b33ebee9706123613c96` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

SpectralBlaze is a Xilinx Vitis High-Level Synthesis (HLS) hardware accelerator suite implementing FFT-based convolutional neural network (CNN) inference for Zynq MPSoC FPGA targets. Described across two peer-reviewed publications (ARC 2024, https://link.springer.com/chapter/10.1007/978-3-031-55673-9_16#citeas, and ISCAS 2024, https://ieeexplore.ieee.org/document/10558092), the architecture replaces spatial 2D convolution with tiled spectral-domain multiplication using intra-patch parallelization and a flex-stationary dataflow.

The repository delivers three independent HLS hardware modules under MIT license (`LICENSE`):

1. **FWD-FFT (`fwd_fft`)**: An overlapped row-column 2D forward FFT kernel that reads spatial input feature map (IFMAP) strips from external memory, generates overlapped patches on-chip, avoids redundant row FFTs on vertically shared borders, and writes complex spectral patches back to DRAM.
2. **HPG (`cmul`)**: A streaming Hadamard Product Generator that performs SIMD vectorized element-wise complex multiply-accumulate across spectral IFMAP, weight (WT), and partial-sum (PSUM) streams.
3. **INV-FFT (`IFFT_AP`)**: A fused 2D Vector-Radix inverse FFT, spatial pooling, and nonlinear activation kernel that transforms accumulated spectral patches back into real-valued spatial output feature maps.

**Explicit Scope and Non-Goals**: The repository provides synthesizable HLS C++ kernels, pre-synthesized Vitis HLS VHDL and Verilog RTL outputs, synthesis binding databases, and bare-metal C driver `Makefile` templates. It does not bundle host PYNQ Python overlay scripts, Vivado block-design integration scripts, weight pre-transform utilities, or automated software unit test suites in the inspected source tree.

## 2. Tech Stack, Runtime, and Dependencies

The design targets Xilinx Zynq MPSoC programmable logic (PL) driven by an embedded ARM processing system (PS) running the PYNQ framework (`README.md`). Although `README.md` specifies Vitis HLS 2022.2 or above, committed synthesis databases reveal that `fwd_fft` was synthesized with Vitis HLS v2021.1 (64-bit) while `IFFT_AP` was synthesized with Vitis HLS v2022.2 (64-bit). Across the repository, detected source artifacts comprise 1,722 VHDL files, 1,711 Verilog files, 69 C driver files, 43 C++ HLS files, and 4 Makefiles.

| Layer | Technology or Header | Version or Scope | Purpose |
| :--- | :--- | :--- | :--- |
| HLS Synthesis | Xilinx Vitis HLS | 2021.1 (`fwd_fft`), 2022.2 (`IFFT_AP`), 2022.2+ recommended | C++ to RTL synthesis, `DATAFLOW` scheduling, AXI wrapper generation |
| Host Runtime | PYNQ on Zynq MPSoC | Zynq UltraScale+ MPSoC | Bitstream loading, MMIO register configuration, DMA orchestration |
| HLS Numeric Types | `ap_int.h`, `ap_fixed.h`, `hls_x_complex.h`, `<complex>` | Vitis HLS C++ library | `half` (IEEE 754 FP16), `ap_fixed<16,14>`, arbitrary-width integers, complex arithmetic |
| HLS Streaming & SIMD | `hls_stream.h`, `hls_streamofblocks.h`, `hls_vector.h`, `ap_axi_sdata.h` | Vitis HLS C++ library | On-chip FIFOs, `hls::vector` memory bursts, `hls::axis` stream framing |
| HLS & Standard C++ | `hls_math.h`, `<array>`, `<cassert>`, `<initializer_list>`, `<iostream>`, `<stdint.h>`, `<stdio.h>`, `<string.h>` | C++11+ HLS subset | Math helpers, diagnostics, standard integer types |
| Synthesized RTL | IEEE VHDL (`std_logic_1164`, `std_logic_unsigned`, `std_logic_arith`, `numeric_std`) | Synthesized output | Shift-register and BRAM FIFOs, twiddle ROMs, DSP multipliers, AXI4-Lite slave |
| Driver Build | GNU Make, cross-compiler (`COMPILER`, `ARCHIVER`) | Vitis standalone BSP | Compiles generated C register drivers into `libxil.a` |

## 3. Architecture, Directory Layout, and Module Structure

SpectralBlaze partitions frequency-domain CNN convolution into three decoupled accelerator cores that communicate through external DDR memory (`gmem`) or AXI4-Stream DMA channels under host register control (`ctrl_bus`):

- **Spatial-to-Spectral Ingress (`fwd_fft`)**: Reads dual 128-bit spatial pixel streams (`in1`, `in2`), extracts overlapped patches, runs a separable row-then-column 2D FFT with vertical row-spectrum reuse, and bursts 128-bit complex patches to `out`.
- **Spectral Dot-Product Core (`cmul`)**: Ingests vectorized complex patches on three AXI4-Stream inputs (`ifmap_in_top`, `wt_in_top`, `psum_in_top`), accumulates complex Hadamard products via bit-aggregated `Tile` buffering, and emits framed `patch_axi_t` packets on `psum_out_top`.
- **Spectral-to-Spatial Egress (`IFFT_AP`)**: Reads 128-bit complex patches from `in`, runs a 2D Vector-Radix IFFT (`vr_ifft`) without an explicit intermediate transpose, fuses pooling (`pool`) and activation (`act`), and stitches cropped spatial strips into dual 128-bit real buffers (`out1`, `out2`).

| Repository File Path | Module | Language | Primary Symbols & Responsibility |
| :--- | :--- | :--- | :--- |
| `README.md` | Documentation | Markdown | Module overview, Vitis HLS and PYNQ requirements, ARC and ISCAS 2024 citations |
| `LICENSE` | Legal | Text | MIT license terms |
| `Presentation/Video/link.txt` | Media | Text | External demonstration video link |
| `hls_code/fwd_fft/v4/src/globals.hpp` | FWD-FFT | C++ | Common standard and Vitis HLS includes for `fwd_fft` |
| `hls_code/fwd_fft/v4/src/types.hpp` | FWD-FFT | C++ | `pix_t`, `fft_op_t`, `c_fft_op_t`, `pix_vec_t`, `c_fft_op_vec_t`, `c_pix_t`, `st_c_pix_t`, `st_c_fft_op_t`, `ctrl1_t`, `ctrl2_t`, `layer1_t`, `layer2_t` |
| `hls_code/fwd_fft/v4/src/main.cpp` | FWD-FFT | C++ | Top kernel `fwd_fft` and pipeline helpers `Mem_Patch_Gen`, `Col_Wise_Overlap_Gen`, `FFT_R`, `Row_Wise_Synch`, `Transpose`, `FFT_C`, `Mem_patch_Wr`, `fft_stage`, `bit_reversal`, `stream_2_buf`, `buf_2_stream`, `ifmap_gen_x`, `ifmap_cons_y`, `ifmap_gen_y`, `ifmap_vec_write` |
| `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/design.bindinfo.xml` | FWD-FFT Synthesis | XML | Vitis HLS 2021.1 operator binding map for `Mem_Patch_Gen` and downstream loops |
| `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_248/fwd_fft_fifo_w32_d2560_A.vhd` | FWD-FFT RTL | VHDL | `fwd_fft_fifo_w32_d2560_A` and `fwd_fft_fifo_w32_d2560_A_ram` (RAM-backed 32-bit x 2560 FIFO) |
| `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_491/fwd_fft_fifo_w32_d1001_A.vhd` | FWD-FFT RTL | VHDL | RAM-backed 32-bit x 1001 FIFO (paired with `fifo_fifo_495`) |
| `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/driver/src/Makefile` | FWD-FFT Driver | Make | Standalone driver archive rules (`CORENAME=fwd_fft`), mirrored in `hls_code/fwd_fft/v4/v4/solution1/impl/misc/drivers/fwd_fft_v1_0/src/Makefile` |
| `hls_code/HPG/src/globals.hpp` | HPG | C++ | Common HLS vector, stream, stream-of-blocks, and `ap_fixed` includes |
| `hls_code/HPG/src/types.hpp` | HPG | C++ | `fft_op_t` (`ap_fixed<16,14>`), `c_fft_op_t`, `c_fft_op_st_t`, `s_patch_t`, `patch_axi_t`, `config_struct` (`tc_t`), `ctrl_struct` (`ctrl_t`), AXI-Stream aliases |
| `hls_code/HPG/src/cmul.cpp` | HPG | C++ | Top kernel `cmul` implementing vectorized streaming Hadamard multiply-accumulate |
| `hls_code/inv_fft/v10/src/globals.hpp` | INV-FFT | C++ | Common HLS stream, vector, and math includes for `IFFT_AP` |
| `hls_code/inv_fft/v10/src/types.hpp` | INV-FFT | C++ | `fft_op_t`, `c_fft_op_t`, `c_fft_op_vec_t`, `c_fft_op_vec2_t`, `fft_op_vec8_t`, `c_fft_op_stream`, `c_fft_op_vec2_stream`, `ctrl1_t`, `ctrl2_t`, `layer1_t`, `layer2_t`, `actp_t`, `ACTIVATION` |
| `hls_code/inv_fft/v10/src/fft.cpp` | INV-FFT | C++ | Top kernel `IFFT_AP` and stages `vr_ifft`, `rd_data`, `collect_input`, `fft_stage`, `pool`, `act`, `push_out`, `buffer_write`, `buffer`, `write` |
| `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/design.bindinfo.xml` | INV-FFT Synthesis | XML | Vitis HLS 2022.2 operator binding map for `rd_data` and pipeline loops |
| `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_ctrl_bus_s_axi.vhd` | INV-FFT RTL | VHDL | AXI4-Lite slave control register controller (mirrored in `coregen`) |
| `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/driver/src/Makefile` | INV-FFT Driver | Make | Standalone driver archive rules (`CORENAME=IFFT_AP`), mirrored in `hls_code/inv_fft/v10/v10/solution1/impl/misc/drivers/IFFT_AP_v1_0/src/Makefile` |

## 4. Entry Points and Execution Flow

Each accelerator module defines one C++ top-level HLS entry point synthesized into an AXI-addressable hardware IP core, plus bare-metal driver Makefiles for compiling host register libraries.

| Entry Point | Defining File | Activation Trigger | Execution Model |
| :--- | :--- | :--- | :--- |
| `fwd_fft` | `hls_code/fwd_fft/v4/src/main.cpp` | AXI4-Lite `ap_start` on `ctrl_bus` | Top-level task-level `DATAFLOW` pipeline over 7 streaming stages |
| `cmul` | `hls_code/HPG/src/cmul.cpp` | AXI4-Lite `ap_start` with `ap_ctrl_chain` on `ctrl_bus` | Chained streaming kernel fed continuously by 3 AXI4-Stream inputs |
| `IFFT_AP` | `hls_code/inv_fft/v10/src/fft.cpp` | AXI4-Lite `ap_start` on `ctrl_bus` | 2-stage top-level `DATAFLOW` connecting `vr_ifft` to `buffer_write` |
| Driver `libs` target | `hls_code/fwd_fft/v4/v4/solution1/impl/misc/drivers/fwd_fft_v1_0/src/Makefile` and `hls_code/inv_fft/v10/v10/solution1/impl/misc/drivers/IFFT_AP_v1_0/src/Makefile` | `make libs` or `make includes` | Compiles driver `.c` sources into `.o` and archives `libxil.a` |

### End-to-End Call Flows

1. **`fwd_fft` Call Flow (`hls_code/fwd_fft/v4/src/main.cpp`)**:
   - Host writes base addresses (`in1`, `in2`, `out`) and register structs (`ctrl1_reg`, `ctrl2_reg`, `layer1_reg`, `layer2_reg`) over `ctrl_bus`, then asserts start.
   - `Mem_Patch_Gen` issues AXI4 burst reads from `in1` and `in2` (`pix_vec_t *`) and pushes complex spatial pixels (`st_c_pix_t`) to `Col_Wise_Overlap_Gen`.
   - `Col_Wise_Overlap_Gen` expands horizontal patch borders and feeds `FFT_R`.
   - `FFT_R` loops `ls * pn * pn * ic` times; each iteration runs `DATAFLOW` over `stream_2_buf` -> `bit_reversal` -> cascaded `fft_stage` calls -> `buf_2_stream`.
   - `Row_Wise_Synch` buffers row-FFT outputs in deep on-chip FIFOs and emits vertically overlapped patches of `ps` rows into `Transpose`.
   - `Transpose` calls `ifmap_gen_x` to fill `ifmap_CF[MAX_PS][MAX_PS]` row-major and `ifmap_cons_y` to drain column-major into `FFT_C`.
   - `FFT_C` loops `ps * pn * pn * ic` times through the identical `stream_2_buf` -> `bit_reversal` -> `fft_stage` -> `buf_2_stream` pipeline.
   - `Mem_patch_Wr` iterates `(ic, pny, pnx)`, fills `ifmap_CF` via `ifmap_gen_y`, and bursts 4-complex-element `c_fft_op_vec_t` words to `out` via `ifmap_vec_write`.

2. **`cmul` Call Flow (`hls_code/HPG/src/cmul.cpp`)**:
   - Host loads `tc_reg` and `ctrl_reg` over `ctrl_bus` and triggers chained execution (`ap_ctrl_chain`).
   - Kernel consumes synchronized `s_patch_t` vectors from `ifmap_in_top`, `wt_in_top`, and `psum_in_top`, stages data in the bit-aggregated `Tile` array, computes complex Hadamard multiply-accumulate operations across `VEC_SIZE` lanes, and streams `patch_axi_t` packets out on `psum_out_top`.

3. **`IFFT_AP` Call Flow (`hls_code/inv_fft/v10/src/fft.cpp`)**:
   - Host writes `in`, `out1`, `out2`, `ctrl1_regp`, `ctrl2_regp`, `layer1_regp`, `layer2_regp`, and `actp_regp` via `IFFT_AP_ctrl_bus_s_axi` and starts the core.
   - `vr_ifft` loops `pn * pn * oc` times (`VITIS_LOOP_208_1` with `DATAFLOW`): `rd_data` reads `c_fft_op_vec_t` bursts from `in` into a depth-2 128-bit stream -> `collect_input` populates `input_data[MAX_PS][MAX_PS]` -> cascaded 2D `fft_stage` instances compute the inverse transform across `out_data_1` through `out_data_6` -> `pool` downsamples into `out_data_7` -> `push_out` evaluates `act` and writes pairs of complex outputs (`c_fft_op_vec2_stream`) downstream.
   - Concurrently, `buffer_write` runs `VITIS_LOOP_332_1`: `buffer` gathers `pn_x` patches of `(ls / pool_size) x (ls / pool_size)` into `buffer1` and `buffer2`, and `write` packs 8-scalar `fft_op_vec8_t` bursts onto `out1` and `out2`.

## 5. Core Data Models, Schemas, and State

### Numeric, Vector, and Stream Type System

A critical architectural detail across the repository is that `fwd_fft` and `IFFT_AP` operate in IEEE 754 half-precision floating point (`half`), whereas `cmul` in HPG operates in 16-bit signed fixed point (`ap_fixed<16,14>`).

| Type Symbol | Module | Underlying Definition | Width (Bits) | Role |
| :--- | :--- | :--- | :--- | :--- |
| `pix_t` | FWD-FFT | `half` | 16 | Real spatial IFMAP pixel |
| `fft_op_t` | FWD-FFT, INV-FFT | `half` | 16 | Scalar real or imaginary FFT operand |
| `fft_op_t` | HPG | `ap_fixed<16,14>` | 16 | Fixed-point operand (14 integer bits, 2 fractional bits) |
| `c_pix_t` | FWD-FFT | `std::complex<pix_t>` | 32 | Complex spatial pixel (dual real channels packed) |
| `c_fft_op_t` | All 3 modules | `std::complex<fft_op_t>` | 32 | Complex frequency-domain scalar |
| `c_fft_op_st_t` | HPG | `struct c_fft_op_st_t` | 32 | Aggregate struct wrapper for complex operand inside `hls::vector` |
| `pix_vec_t` | FWD-FFT | `hls::vector<pix_t, 8>` | 128 | AXI4 spatial input burst word (`in1`, `in2`) |
| `fft_op_vec8_t` | INV-FFT | `hls::vector<fft_op_t, 8>` | 128 | AXI4 spatial output burst word (`out1`, `out2`) |
| `c_fft_op_vec_t` | FWD-FFT, INV-FFT | `hls::vector<c_fft_op_t, 4>` | 128 | AXI4 spectral burst word (`out` in FWD-FFT, `in` in INV-FFT) |
| `c_fft_op_vec2_t` | INV-FFT | `hls::vector<c_fft_op_t, 2>` | 64 | Internal stream pair from `push_out` to `buffer` |
| `s_patch_t` | HPG | `hls::vector<struct c_fft_op_st_t, VEC_SIZE>` | `32 * VEC_SIZE` | Intra-patch parallel SIMD vector slice |
| `patch_axi_t` | HPG | `hls::axis<s_patch_t, 0, 0, 0>` | `32 * VEC_SIZE` + sideband | AXI4-Stream output packet (0 TUSER, TID, TDEST bits) |
| `c_fft_op_axi_t`, `fft_op_axi_t`, `tc_axi_t` | HPG, INV-FFT | `hls::axis<T, 0, 0, 0>` | Payload + sideband | Scalar and config AXI4-Stream wrappers |
| `st_c_pix_t`, `st_c_fft_op_t` | FWD-FFT | `hls::stream<c_pix_t>`, `hls::stream<c_fft_op_t>` | 32 per beat | Inter-stage streaming channels |
| `c_fft_op_stream`, `c_fft_op_vec2_stream` | INV-FFT | `hls::stream<c_fft_op_t>`, `hls::stream<c_fft_op_vec2_t>` | 32 or 64 per beat | Internal `vr_ifft` to `buffer_write` FIFO channel |

### Register Schemas and Enumeration Contracts

The following C++ contract captures all register structs and field accesses directly grounded across `hls_code/fwd_fft/v4/src/main.cpp`, `hls_code/inv_fft/v10/src/fft.cpp`, and `hls_code/HPG/src/types.hpp`:

```cpp
/* FWD-FFT and INV-FFT control, layer, and post-processing registers */
typedef struct {
    ap_uint<8> ps;        /* FFT patch size (power of 2, <= MAX_PS) */
    ap_uint<8> ls;        /* Non-overlapped valid tile step (<= ps, max 14) */
    /* Additional stage-count and stride control fields as required by layer */
} ctrl1_t;

typedef struct {
    ap_uint<8> pn;        /* Patches per spatial axis (pn x pn grid, max 16) */
} ctrl2_t;

typedef struct {
    ap_uint<16> ic;       /* Input channel count (FWD-FFT, tripcount max 3) */
    ap_uint<16> oc;       /* Output channel count (INV-FFT, pn*pn*oc <= 16384) */
} layer1_t;

typedef struct { /* Layer spatial extent and memory stride metadata */ } layer2_t;

enum ACTIVATION { /* Activation function selector for act() */ };
typedef struct {
    ap_uint<8> pool_size; /* Spatial pooling divisor applied to ctrl1_t::ls */
    /* Activation mode and threshold parameters */
} actp_t;

/* HPG configuration and control registers (hls_code/HPG/src/types.hpp) */
struct config_struct { /* Tile dimensions, channel and patch loop bounds */ };
struct ctrl_struct   { /* Flex-stationary dataflow and accumulate flags */ };
typedef struct config_struct tc_t;
typedef struct ctrl_struct   ctrl_t;
```

### On-Chip Memory and State Invariants

- **Ping-Pong Stage Arrays (`__attribute__((no_ctor))`)**:
  - In `FFT_R` and `FFT_C`, 1D buffers (`input_data`, `input_data_rev`, `out_data_1` through `out_data_4` and final stage arrays of length `MAX_PS`) omit default constructors so HLS maps them directly to fast memories without reset-initialization latency.
  - In `vr_ifft`, 2D arrays (`input_data`, `out_data_1` through `out_data_7` of size `[MAX_PS][MAX_PS]`) synthesize into true dual-port BRAM ping-pong channels (`RAM_T2P_BRAM_1R1W`, evidenced by `IFFT_AP_dataflow_in_loop_VITIS_LOOP_208_1_input_data2_RAM_T2P_BRAM_1R1W.vhd`, `out_data_6_0_08`, and `out_data_712`).
- **Transpose and Output Line Buffers**:
  - `Mem_patch_Wr` uses `ifmap_CF[MAX_PS][MAX_PS]` reshaped cyclically along dimension 2 by factor 2 (`ARRAY_RESHAPE dim=2 factor=2 type=cyclic`) to match vectorized 128-bit write throughput.
  - `buffer_write` allocates `buffer1[MAX_PS][MAX_IFS]` and `buffer2[MAX_PS][MAX_IFS]` with cyclic dimension-2 partitioning by factor 2 (`ARRAY_PARTITION dim=2 factor=2 type=cyclic`), synthesized into `RAM_AUTO_1R1W` blocks (`IFFT_AP_dataflow_in_loop_VITIS_LOOP_332_1_buffer1_RAM_AUTO_1R1W.vhd`), holding an entire horizontal strip of `pn` stitched output patches.
- **Twiddle Factor ROMs**: `IFFT_AP` instantiates 10 single-port ROMs (`ROM_AUTO_1R`), two per `fft_stage` across stages 1 through 5 (`w` with `w_10`, `w_6` with `w_11`, `w_7` with `w_12`, `w_8` with `w_13`, and `w_9` with `w_14`), storing precomputed real and imaginary twiddle tables.
- **FIFO Channels**:
  - `fwd_fft` uses shallow shift-register FIFOs (`_S`, depth 2 in widths 8, 16, 32, and 64 bits, plus depth 7 at 64 bits in `fwd_fft_fifo_w64_d7_S.vhd`) for scalar parameter forwarding and stream handshakes, alongside deep RAM-backed FIFOs (`_A`): one 32-bit x 2560 FIFO (`fwd_fft_fifo_w32_d2560_A.vhd`) and two 32-bit x 1001 FIFOs (`fifo_fifo_491` and `fifo_fifo_495` `fwd_fft_fifo_w32_d1001_A.vhd`) absorbing overlap and row-synchronization skew.
  - `IFFT_AP` uses depth-2 128-bit FIFOs (`IFFT_AP_fifo_w128_d2_S.vhd`) for `c_fft_op_vec_t` ingestion and depth-2 or depth-3 16-bit FIFOs (`IFFT_AP_fifo_w16_d2_S.vhd`, `IFFT_AP_fifo_w16_d3_S.vhd`) for scalar control propagation.
- **HPG `Tile` State**: `cmul` applies `#pragma HLS AGGREGATE variable=Tile compact=bit`, packing fields of each `Tile` element into contiguous bit-vectors for single-cycle wide memory accesses.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

SpectralBlaze exposes no HTTP endpoints, RPC services, or end-user CLI binaries. All external interfaces are hardware AXI bus protocols synthesized on the FPGA IP boundaries plus GNU Make targets for building C driver libraries.

### Hardware Kernel Interface Matrix

| Kernel | Port Name | Direction | Protocol & Bundle | Data Type & Width | Pragmas & Framing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `fwd_fft` | `in1`, `in2` | Read | `m_axi` (`gmem`), `s_axilite` offset (`ctrl_bus`) | `pix_vec_t *` (128-bit, 8 x `half`) | `depth=1024 offset=slave` |
| `fwd_fft` | `out` | Write | `m_axi` (`gmem`), `s_axilite` offset (`ctrl_bus`) | `c_fft_op_vec_t *` (128-bit, 4 x `c_fft_op_t`) | `depth=1024 offset=slave` |
| `fwd_fft` | `ctrl1_reg`, `ctrl2_reg`, `layer1_reg`, `layer2_reg` | Read | `s_axilite` (`ctrl_bus`) | Struct pointers mapped to slave registers | Control and layer parameters |
| `cmul` | `ifmap_in_top`, `wt_in_top`, `psum_in_top` | Read | `axis` (AXI4-Stream) | `hls::stream<s_patch_t>` (`32 * VEC_SIZE` bits) | Continuous SIMD stream |
| `cmul` | `psum_out_top` | Write | `axis` (AXI4-Stream) | `hls::stream<patch_axi_t>` | `TVALID`, `TREADY`, `TLAST`, `TKEEP`, `TSTRB` |
| `cmul` | `tc_reg`, `ctrl_reg`, `return` | Read and Control | `s_axilite` (`ctrl_bus`) | `tc_t`, `ctrl_t`, `ap_ctrl_chain` | Supports pipelined back-to-back invocations |
| `IFFT_AP` | `in` | Read | `m_axi` (`gmem`), `s_axilite` offset (`ctrl_bus`) | `c_fft_op_vec_t *` (128-bit, 4 x `c_fft_op_t`) | `depth=1024 offset=slave` |
| `IFFT_AP` | `out1`, `out2` | Write | `m_axi` (`gmem`), `s_axilite` offset (`ctrl_bus`) | `fft_op_vec8_t *` (128-bit, 8 x `half`) | `depth=1024 offset=slave` |
| `IFFT_AP` | `ctrl1_regp`, `ctrl2_regp`, `layer1_regp`, `layer2_regp`, `actp_regp` | Read | `s_axilite` (`ctrl_bus` via `IFFT_AP_ctrl_bus_s_axi`) | Struct pointers mapped to slave registers | Control, layer, pooling, activation config |

### AXI Memory Layout and Stream Contracts

- **Dual-Channel Spatial Packing**: `fwd_fft` accepts two parallel spatial feature buffers (`in1`, `in2`) of 8-half-precision pixel vectors and outputs one complex spectral buffer (`out`) of 4-complex-element vectors. Symmetrically, `IFFT_AP` reads one complex spectral buffer (`in`) of 4-complex-element vectors and writes two real spatial feature buffers (`out1`, `out2`) of 8-half-precision vectors, matching real-plus-imaginary dual-channel packing (extracting `.real()` into `buffer1` and `.imag()` into `buffer2`).
- **AXI4 Master Contention**: All memory-mapped ports within `fwd_fft` (`in1`, `in2`, `out`) and within `IFFT_AP` (`in`, `out1`, `out2`) share a single `bundle=gmem` AXI4 master interface per IP, arbitrating read and write bursts over one 128-bit bus.
- **Control Handshake Status**: `fwd_fft` and `IFFT_AP` expose standard AXI4-Lite control registers (`AP_START`, `AP_DONE`, `AP_IDLE`, `AP_READY`, and interrupt enables in `IFFT_AP_ctrl_bus_s_axi.vhd`), while `cmul` enables `ap_ctrl_chain` (`AP_CONTINUE`) for overlapped kernel pipelining.

### Driver Build Interface (`Makefile` Targets)

All four driver Makefiles (`hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/driver/src/Makefile`, `hls_code/fwd_fft/v4/v4/solution1/impl/misc/drivers/fwd_fft_v1_0/src/Makefile`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/driver/src/Makefile`, and `hls_code/inv_fft/v10/v10/solution1/impl/misc/drivers/IFFT_AP_v1_0/src/Makefile`) share identical target semantics parameterized by `CORENAME` (`fwd_fft` or `IFFT_AP`):

| Target | Operation | Output Artifact & Exit Behavior |
| :--- | :--- | :--- |
| `include`, `includes` | Copies all driver `.h` headers to the sibling release include directory | Released driver headers; exits `0` on copy success |
| `objs` | Compiles each `.c` source with `$(COMPILER) $(COMPILER_FLAGS) $(EXTRA_COMPILER_FLAGS)` | Relocatable `.o` object files in the sibling release lib directory |
| `libs` | Archives all `.o` objects via `$(ARCHIVER) $(ARCHIVER_FLAGS) -r` and runs `banner` | Static library `libxil.a`; echoes `Building $(CORENAME)` |
| `clean` | Deletes `libxil.a`, compiled `.o` objects, and released `.h` headers | Clean build state; non-zero exit only on permission failure |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Overlapped Row-Column 2D Forward FFT (`fwd_fft`)

For a spatial feature map partitioned into `pn x pn` overlapped tiles of FFT size `ps x ps` with logical non-overlapped step `ls` (where overlap width is `ps - ls = kernel_size - 1`), naive 2D FFT recomputes 1D row FFTs on vertically overlapping border rows. `fwd_fft` eliminates that redundancy by computing row FFTs only once per unique spatial row (`ls * pn * pn * ic` vectors) before expanding vertical overlap in the row-transformed domain (`ps * pn * pn * ic` columns):

```cpp
void fwd_fft_algorithm(pix_vec_t *in1, pix_vec_t *in2, c_fft_op_vec_t *out,
                       ctrl1_t *c1, ctrl2_t *c2, layer1_t *l1, layer2_t *l2) {
    /* 1. Mem_Patch_Gen: burst-read in1 and in2 into complex pixel strips */
    Mem_Patch_Gen(in1, in2, patched_pix_out, c1, c2, l1, l2);
    /* 2. Col_Wise_Overlap_Gen: replicate horizontal overlap across pn_x */
    Col_Wise_Overlap_Gen(patched_pix_out, col_ov_out, c1, c2, l1, l2);
    /* 3. FFT_R: 1D row FFT on unique rows (n = c1->ls * c2->pn * c2->pn * l1->ic) */
    for (int i = 0; i < c1->ls * c2->pn * c2->pn * l1->ic; ++i) { /* DATAFLOW */
        stream_2_buf(col_ov_out, input_data, c1);
        bit_reversal(input_data, input_data_rev, c1);
        /* Cascaded radix-2 Cooley-Tukey fft_stage(IN, OUT, stage, y, c1) */
        buf_2_stream(out_data_last, row_fft_out, c1);
    }
    /* 4. Row_Wise_Synch: cache row spectra in deep FIFOs; emit ps rows per patch */
    Row_Wise_Synch(row_fft_out, row_sync_out, c1, c2, l1, l2);
    /* 5. Transpose: ifmap_gen_x -> ifmap_CF[MAX_PS][MAX_PS] -> ifmap_cons_y */
    Transpose(row_sync_out, trans_out, c1, c2, l1, l2);
    /* 6. FFT_C: 1D column FFT on full patches (n = c1->ps * c2->pn * c2->pn * l1->ic) */
    FFT_C(trans_out, col_fft_out, c1, c2, l1, l2);
    /* 7. Mem_patch_Wr: for ic, pny, pnx -> ifmap_gen_y -> ifmap_vec_write */
    Mem_patch_Wr(col_fft_out, out, c1, c2, l1, l2);
}
```

- **Row-Column Pipeline Bounds**: Loop tripcount annotations bound `ic` up to `3`, `pn` up to `16`, and `ls` up to `14` (`max = 14 * 16 * 16 * 3 = 10,752` row FFTs per invocation).
- **1D Butterfly Execution**: Both `FFT_R` and `FFT_C` apply `#pragma HLS DATAFLOW` inside the vector loop, chaining `stream_2_buf`, `bit_reversal`, sequential `fft_stage` radix-2 butterfly stages (using `curr_stage` and index `y` for dynamic `ps` support), and `buf_2_stream`.
- **Transpose and Writeback**: `Transpose` uses `ifmap_gen_x` and `ifmap_cons_y` across `ifmap_CF[MAX_PS][MAX_PS]`. `Mem_patch_Wr` stages each completed patch into a cyclically reshaped `ifmap_CF` via `ifmap_gen_y` and writes 4 complex samples per AXI4 beat via `ifmap_vec_write` with a monotonically advancing `wr_ptr`.

### 7.2 Vectorized Hadamard Product Generator (`cmul`)

In the frequency domain, 2D spatial convolution reduces to element-wise complex multiplication summed over input channels (`ic`) for each output channel (`oc`). `cmul` implements intra-patch parallelization by processing `VEC_SIZE` complex frequency bins simultaneously per clock cycle:

```cpp
void cmul_algorithm(hls::stream<s_patch_t> &ifmap_in_top,
                    hls::stream<s_patch_t> &wt_in_top,
                    hls::stream<s_patch_t> &psum_in_top,
                    hls::stream<patch_axi_t> &psum_out_top,
                    tc_t tc_reg, ctrl_t ctrl_reg) {
    /* Tile array bit-aggregated via #pragma HLS AGGREGATE compact=bit */
    for each scheduled tile in (tc_reg, ctrl_reg) { /* Flex-stationary order */
        s_patch_t ifmap_v = ifmap_in_top.read();
        s_patch_t wt_v    = wt_in_top.read();
        s_patch_t psum_v  = psum_in_top.read();
        s_patch_t acc_v;
        for (int v = 0; v < VEC_SIZE; ++v) { /* Unrolled SIMD lane */
            /* Complex MAC in ap_fixed<16,14>: psum + ifmap * wt */
            acc_v[v].re = psum_v[v].re + (ifmap_v[v].re * wt_v[v].re - ifmap_v[v].im * wt_v[v].im);
            acc_v[v].im = psum_v[v].im + (ifmap_v[v].re * wt_v[v].im + ifmap_v[v].im * wt_v[v].re);
        }
        patch_axi_t pkt;
        pkt.data = acc_v; pkt.last = is_final_beat;
        psum_out_top.write(pkt);
    }
}
```

- **Flex-Stationary Reuse**: Controlled by `tc_reg` and `ctrl_reg`, on-chip `Tile` storage retains stationary IFMAP, weight, or partial-sum tiles across inner loops to minimize external stream bandwidth, while `ap_ctrl_chain` permits back-to-back tile schedules without pipeline draining.

### 7.3 Fused Vector-Radix 2D IFFT, Pooling, and Activation (`IFFT_AP`)

`IFFT_AP` avoids the explicit transpose stage required by separable row-column transforms by executing a 2D Vector-Radix (2x2) IFFT directly on 2D BRAM arrays, immediately followed by fused spatial pooling, nonlinear activation, overlap cropping, and horizontal strip stitching:

```cpp
void IFFT_AP_algorithm(c_fft_op_vec_t *in, fft_op_vec8_t *out1, fft_op_vec8_t *out2,
                       ctrl1_t *c1, ctrl2_t *c2, layer1_t *l1, layer2_t *l2, actp_t *ap) {
    /* Stage A: vr_ifft (VITIS_LOOP_208_1, max 16384 patches, DATAFLOW) */
    for (int pn = 0; pn < c2->pn * c2->pn * l1->oc; ++pn) {
        rd_data(in, &in_st_d2, c1, pn);            /* 128-bit burst into depth-2 FIFO */
        collect_input(in_st_d2, input_data, c1);   /* Populate 2D BRAM patch */
        /* 5+ cascaded 2D Vector-Radix fft_stage units (SKIP_X, SKIP_Y loops) */
        /* reading paired per-stage twiddle ROMs across out_data_1..out_data_6 */
        pool(out_data_last, out_data_pool, c1, ap);/* Downsample by ap->pool_size */
        push_out(out_data_pool, out_st, c1, ap);   /* Apply act(), pack 2-complex beats */
    }
    /* Stage B: buffer_write (concurrent DATAFLOW consumer, VITIS_LOOP_332_1) */
    for each (oc, pn_y) strip {
        /* buffer(): scatter pn_x tiles into buffer1 (real) and buffer2 (imag) */
        for (int pn_x = 0; pn_x < c2->pn; ++pn_x)
            for (int y = 0; y < c1->ls / ap->pool_size; ++y)
                for (int x = 0; x < c1->ls / ap->pool_size; x += 2) {
                    c_fft_op_vec2_t d = out_st.read();
                    buffer1[y][pn_x * (c1->ls / ap->pool_size) + x] = d[0].real();
                    /* Write d[1].real() at x+1 and d[0..1].imag() into buffer2 */
                }
        write(buffer1, buffer2, out1, out2, *c1, *c2, *l1, *l2, *ap); /* 8-half bursts */
    }
}
```

- **Vector-Radix 2x2 Butterflies**: Each `fft_stage` executes nested `SKIP_X` and `SKIP_Y` pipelined loops over 2D `RAM_T2P_BRAM_1R1W` buffers, combining four spatially strided frequency elements per radix-2x2 butterfly using stage-specific real and imaginary twiddle ROMs (stages 1 through 5 observed in RTL) and DSP address multipliers (`16ns x 16ns -> 32` and `16ns x 8ns -> 24`, latency 4 cycles).
- **Fused Activation and Pooling**: `pool` reduces valid spatial outputs by `actp_reg.pool_size`; `push_out` evaluates `act(fft_op_t, actp_t *)` according to `ACTIVATION` and emits 2 complex values per beat (`c_fft_op_vec2_t`), matching the `x = x + 2` step and factor-2 cyclic partitioning of `buffer1` and `buffer2`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Compile-Time Macros and Runtime Parameters

| Parameter | Scope | Defining Context | Constraint or Default Behavior |
| :--- | :--- | :--- | :--- |
| `MAX_PS` | Compile-time macro | `fwd_fft`, `IFFT_AP` | Upper bound on 2D FFT patch dimension (power of 2; supports 5+ radix-2 stages) |
| `MAX_IFS` | Compile-time macro | `IFFT_AP` | Maximum stitched spatial row width (`pn * (ls / pool_size) <= MAX_IFS`) |
| `VEC_SIZE` | Compile-time macro | `HPG` (`hls_code/HPG/src/types.hpp`) | Number of parallel complex lanes per `s_patch_t` beat |
| `ctrl1_t::ps`, `ctrl1_t::ls` | Runtime AXI4-Lite | `fwd_fft`, `IFFT_AP` | `ps` power of 2 and `<= MAX_PS`; `ls <= ps` (tripcount max 14) |
| `ctrl2_t::pn` | Runtime AXI4-Lite | `fwd_fft`, `IFFT_AP` | Patch grid count per axis (tripcount max 16) |
| `layer1_t::ic`, `layer1_t::oc` | Runtime AXI4-Lite | `fwd_fft`, `IFFT_AP` | Channel counts (`ic` tripcount max 3; `pn * pn * oc` tripcount max 16,384) |
| `actp_t::pool_size` | Runtime AXI4-Lite | `IFFT_AP` | Non-zero divisor of `ls`; `ls / pool_size` must be even (`x += 2` loop) |
| `tc_t`, `ctrl_t` | Runtime AXI4-Lite | `HPG` (`cmul`) | Tile extents, loop counts, and flex-stationary accumulation mode |
| `COMPILER`, `ARCHIVER`, `COMPILER_FLAGS`, `EXTRA_COMPILER_FLAGS`, `ARCHIVER_FLAGS` | Build-time Make | All 4 driver Makefiles | Must be supplied by the caller or Vitis BSP; default values are empty |

### Error Taxonomy, Edge Cases, and Hardware Guardrails

Because HLS kernels synthesize without C++ exception handling or runtime bounds traps, the host driver must enforce all preconditions before asserting `AP_START`:

- **Numeric Format Interoperability Fault**: `fwd_fft` and `IFFT_AP` emit and consume IEEE 754 `half`, while `cmul` computes in `ap_fixed<16,14>`. Passing raw `fwd_fft` memory output directly to `cmul` without unifying `fft_op_t` or inserting an FP16-to-fixed-point converter corrupts spectral values silently.
- **Division and Stride Hazards (`IFFT_AP`)**: Setting `actp_reg.pool_size == 0` causes undefined hardware division in `buffer()`. If `ctrl1_reg.ls / actp_reg.pool_size` is odd, the `x += 2` loop in `buffer()` either over-reads `in_st` (triggering a `DATAFLOW` FIFO deadlock) or misaligns the `pn_x * (ls / pool_size) + x` index.
- **Buffer Overflow Bounds**: Violating `ps > MAX_PS` or `pn * (ls / pool_size) > MAX_IFS` causes out-of-bounds BRAM writes in `ifmap_CF`, `input_data`, `buffer1`, or `buffer2`.
- **Stream Deadlock in `DATAFLOW` Loops**: Every producer and consumer pair (`Mem_Patch_Gen` -> `Col_Wise_Overlap_Gen` -> `FFT_R` -> `Row_Wise_Synch` -> `Transpose` -> `FFT_C` -> `Mem_patch_Wr`, and `vr_ifft` -> `buffer_write`) must agree on exact token counts (`ls`, `ps`, `pn`, `ic`, `oc`, `pool_size`); mismatched register configurations stall FIFO handshakes permanently until IP reset.
- **Zero-Trip and Guarded Reads**: `rd_data` checks a guard condition before reading (`icmp_ln155` and `select_ln155` in `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/design.bindinfo.xml`), and top-level loops naturally skip zero iterations when `pn`, `ic`, or `oc` is zero; however, `cmul` with `ap_ctrl_chain` requires matching `TLAST` framing on `psum_out_top` to unblock downstream AXI DMAs.
- **Uninitialized `no_ctor` Arrays**: Arrays annotated `__attribute__((no_ctor))` contain arbitrary prior values; every butterfly stage and input loader must overwrite all `[0..ps)` indices before readback.
- **Co-Simulation Depth vs. Runtime Allocation**: `depth=1024` on `m_axi` pragmas applies only to HLS C-RTL co-simulation buffers; runtime Zynq DDR allocations must cover full `ic * H * W` or `oc * pn * pn * ps * ps` tensor footprints aligned to 128-bit boundaries.

### Packaging and Zynq MPSoC Deployment

1. Synthesize `fwd_fft`, `cmul`, and `IFFT_AP` in Vitis HLS 2022.2+ targeting the Zynq MPSoC part and export each core as a Vivado IP catalog archive.
2. In Vivado IP Integrator, connect `fwd_fft` and `IFFT_AP` `m_axi` (`gmem`) masters to Zynq PS HP or HPC DDR ports, connect `cmul` AXI4-Stream ports (`ifmap_in_top`, `wt_in_top`, `psum_in_top`, `psum_out_top`) through AXI DMA engines (adding an FP16-to-`ap_fixed<16,14>` bridge if precision is not unified), and attach all `ctrl_bus` AXI4-Lite slaves to the PS AXI GP interconnect.
3. Generate the bitstream and hardware handoff metadata for PYNQ, or link the compiled standalone `libxil.a` driver archives for bare-metal PS firmware.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Synthesis, and Verification Commands

1. **Synthesize Each HLS Core (Vitis HLS 2022.2+)**: Create three Vitis HLS projects with top functions `fwd_fft` (compiling `hls_code/fwd_fft/v4/src/main.cpp`), `cmul` (compiling `hls_code/HPG/src/cmul.cpp`), and `IFFT_AP` (compiling `hls_code/inv_fft/v10/src/fft.cpp`), then run C simulation, C synthesis, C-RTL co-simulation, and IP export via `vitis_hls`.
2. **Build Standalone C Drivers**: Invoke GNU Make against the exported driver Makefiles with toolchain variables set for the target ARM cross-compiler:

```sh
make -f hls_code/fwd_fft/v4/v4/solution1/impl/misc/drivers/fwd_fft_v1_0/src/Makefile \
  COMPILER=aarch64-none-elf-gcc ARCHIVER=aarch64-none-elf-ar \
  COMPILER_FLAGS="-O2 -c" ARCHIVER_FLAGS="" includes libs

make -f hls_code/inv_fft/v10/v10/solution1/impl/misc/drivers/IFFT_AP_v1_0/src/Makefile \
  COMPILER=aarch64-none-elf-gcc ARCHIVER=aarch64-none-elf-ar \
  COMPILER_FLAGS="-O2 -c" ARCHIVER_FLAGS="" includes libs
```

3. **Verification Testbench Strategy**: Write a C++ golden-reference testbench comparing (a) `fwd_fft` output against a double-precision 2D FFT of overlapped spatial patches, (b) `cmul` output against element-wise complex multiply-accumulate over `VEC_SIZE` lanes, and (c) `IFFT_AP` output against a reference 2D IFFT followed by `pool_size` spatial pooling, `ACTIVATION` nonlinearity, and cropping to `ls / pool_size`, measuring maximum absolute error within FP16 (`half`) or `ap_fixed<16,14>` quantization tolerance.

### Ordered Clean-Room Reimplementation Steps

1. **Define Unified Header Contracts**: Implement `globals.hpp` and `types.hpp` for each module, defining scalar (`half` or `ap_fixed<16,14>`), complex, 128-bit burst vector (`pix_vec_t`, `c_fft_op_vec_t`, `fft_op_vec8_t`), SIMD vector (`s_patch_t`), AXI-Stream (`patch_axi_t`), and control register structs (`ctrl1_t`, `ctrl2_t`, `layer1_t`, `layer2_t`, `actp_t`, `tc_t`, `ctrl_t`, `ACTIVATION`). Decide early whether to unify `HPG` to `half` or keep `ap_fixed<16,14>` with explicit conversion.
2. **Implement 1D FFT Primitives and `fwd_fft`**: Build `stream_2_buf`, `bit_reversal`, parameterized radix-2 `fft_stage`, and `buf_2_stream`. Assemble `Mem_Patch_Gen`, `Col_Wise_Overlap_Gen`, `FFT_R`, `Row_Wise_Synch`, `Transpose` (`ifmap_gen_x`, `ifmap_cons_y`), `FFT_C`, and `Mem_patch_Wr` (`ifmap_gen_y`, `ifmap_vec_write`) under top-level `DATAFLOW` with `m_axi` (`gmem`) and `s_axilite` (`ctrl_bus`) pragmas.
3. **Implement Streaming `cmul` (HPG)**: Implement `cmul` with `axis` ports (`ifmap_in_top`, `wt_in_top`, `psum_in_top`, `psum_out_top`), `ap_ctrl_chain`, `s_axilite` (`tc_reg`, `ctrl_reg`), bit-aggregated `Tile` storage, and fully unrolled `VEC_SIZE`-lane complex MAC loops emitting `TLAST` on tile boundaries.
4. **Implement Vector-Radix `IFFT_AP`**: Implement `rd_data`, `collect_input`, 2D Vector-Radix 2x2 `fft_stage` (`SKIP_X`, `SKIP_Y` loops with precomputed stage twiddle ROMs), `pool`, `act`, and `push_out` inside `vr_ifft`, plus `buffer` and `write` inside `buffer_write` using cyclically partitioned `buffer1` and `buffer2`.
5. **Validate via HLS C-Simulation and Co-Simulation**: Verify bit-accurate parity for edge shapes (`pn` from 1 to 16, `ls` up to 14, `pool_size` in `{1, 2}`, multi-channel `ic` and `oc`) and confirm zero FIFO stalls under `DATAFLOW` co-simulation.
6. **Synthesize, Integrate, and Deploy**: Export RTL IP cores, assemble the Vivado block design for Zynq MPSoC, compile `libxil.a` or PYNQ MMIO wrappers, and validate end-to-end FFT-CNN layer accuracy on hardware.

### Grounded Source Provenance

- **Documentation & Licensing**: `README.md`, `LICENSE`, `Presentation/Video/link.txt`.
- **FWD-FFT Sources & Synthesis Artifacts**: `hls_code/fwd_fft/v4/src/globals.hpp`, `hls_code/fwd_fft/v4/src/types.hpp`, `hls_code/fwd_fft/v4/src/main.cpp`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/design.bindinfo.xml`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/driver/src/Makefile`, `hls_code/fwd_fft/v4/v4/solution1/impl/misc/drivers/fwd_fft_v1_0/src/Makefile`, and synthesized FIFO VHDL units (`hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_204/fwd_fft_fifo_w32_d2_S.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_207/fwd_fft_fifo_w16_d2_S.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_210/fwd_fft_fifo_w8_d2_S.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_248/fwd_fft_fifo_w32_d2560_A.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_268/fwd_fft_fifo_w8_d2_S_x.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_415/fwd_fft_fifo_w32_d2_S_x.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_418/fwd_fft_fifo_w16_d2_S_x.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_421/fwd_fft_fifo_w8_d2_S_x0.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_462/fwd_fft_fifo_w64_d2_S.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_463/fwd_fft_fifo_w8_d2_S_x1.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_490/fwd_fft_fifo_w64_d7_S.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_491/fwd_fft_fifo_w32_d1001_A.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_492/fwd_fft_fifo_w32_d2_S_x0.vhd`, `hls_code/fwd_fft/v4/v4/solution1/.autopilot/db/coregen/fifo_fifo_495/fwd_fft_fifo_w32_d1001_A.vhd`).
- **HPG Sources**: `hls_code/HPG/src/globals.hpp`, `hls_code/HPG/src/types.hpp`, `hls_code/HPG/src/cmul.cpp`.
- **INV-FFT Sources & Synthesis Artifacts**: `hls_code/inv_fft/v10/src/globals.hpp`, `hls_code/inv_fft/v10/src/types.hpp`, `hls_code/inv_fft/v10/src/fft.cpp`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/design.bindinfo.xml`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/driver/src/Makefile`, `hls_code/inv_fft/v10/v10/solution1/impl/misc/drivers/IFFT_AP_v1_0/src/Makefile`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/coregen/IFFT_AP_ctrl_bus_s_axi.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/coregen/IFFT_AP_mul_mul_16ns_16ns_32_4_1.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/coregen/IFFT_AP_mul_mul_16ns_8ns_24_4_1.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/coregen/IFFT_AP_mux_21_16_1_1/IFFT_AP_mux_21_16_1_1.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_ctrl_bus_s_axi.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_dataflow_in_loop_VITIS_LOOP_208_1_input_data2_RAM_T2P_BRAM_1R1W.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_dataflow_in_loop_VITIS_LOOP_208_1_out_data_6_0_08_RAM_T2P_BRAM_1R1W.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_dataflow_in_loop_VITIS_LOOP_208_1_out_data_712_RAM_T2P_BRAM_1R1W.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_dataflow_in_loop_VITIS_LOOP_332_1_buffer1_RAM_AUTO_1R1W.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_1_Pipeline_SKIP_X_SKIP_Y_w_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_1_Pipeline_SKIP_X_SKIP_Y_w_10_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_2_Pipeline_SKIP_X_SKIP_Y_w_6_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_2_Pipeline_SKIP_X_SKIP_Y_w_11_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_3_Pipeline_SKIP_X_SKIP_Y_w_7_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_3_Pipeline_SKIP_X_SKIP_Y_w_12_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_4_Pipeline_SKIP_X_SKIP_Y_w_8_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_4_Pipeline_SKIP_X_SKIP_Y_w_13_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_5_Pipeline_SKIP_X_SKIP_Y_w_9_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fft_stage_5_Pipeline_SKIP_X_SKIP_Y_w_14_ROM_AUTO_1R.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fifo_w128_d2_S.vhd`, `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fifo_w16_d2_S.vhd`, and `hls_code/inv_fft/v10/v10/solution1/.autopilot/db/vhdl/IFFT_AP_fifo_w16_d3_S.vhd`.
- **Verified Symbols**: `fwd_fft`, `Mem_Patch_Gen`, `Col_Wise_Overlap_Gen`, `FFT_R`, `Row_Wise_Synch`, `Transpose`, `FFT_C`, `Mem_patch_Wr`, `fft_stage`, `bit_reversal`, `stream_2_buf`, `buf_2_stream`, `ifmap_gen_x`, `ifmap_cons_y`, `ifmap_gen_y`, `ifmap_vec_write`, `pix_t`, `fft_op_t`, `c_fft_op_t`, `pix_vec_t`, `c_fft_op_vec_t`, `c_pix_t`, `st_c_pix_t`, `st_c_fft_op_t`, `ctrl1_t`, `ctrl2_t`, `layer1_t`, `layer2_t`, `cmul`, `c_fft_op_axi_t`, `fft_op_axi_t`, `tc_t`, `tc_axi_t`, `c_fft_op_st_t`, `s_patch_t`, `patch_axi_t`, `config_struct`, `ctrl_struct`, `ctrl_t`, `IFFT_AP`, `vr_ifft`, `rd_data`, `collect_input`, `pool`, `act`, `push_out`, `buffer_write`, `buffer`, `write`, `c_fft_op_vec2_t`, `fft_op_vec8_t`, `c_fft_op_stream`, `c_fft_op_vec2_stream`, `actp_t`, `ACTIVATION`, `fwd_fft_fifo_w32_d2_S`, `fwd_fft_fifo_w16_d2_S`, `fwd_fft_fifo_w8_d2_S`, `fwd_fft_fifo_w32_d2560_A`, `fwd_fft_fifo_w32_d2560_A_ram`, `fwd_fft_fifo_w64_d2_S`.