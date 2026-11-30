# pbbp0904/HELEN — Reimplementation Specification

- **Rank**: 52
- **Repository**: `pbbp0904/HELEN`
- **URL**: https://github.com/pbbp0904/HELEN
- **Commit / Snapshot**: `815f251a5b5e7caa85eba616e3f4517463380c7c` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

HELEN is the hardware, gateware, embedded firmware, and scientific analysis monorepo for the University of Alabama in Huntsville Space Hardware Club (UAH SHC) HELEN thunderstorm science payload. It integrates three co-engineered subsystems under MIT licensing (`LICENSE`, `electrical/RDP-Environmental/LICENSE`):

- **Radiation Detection Payload (RDP) FPGA and SoC Acquisition System**: Targets the Terasic DE10-Standard board (Intel Altera Cyclone V SoC with dual-core ARM Cortex-A9 HPS and Nios II Gen2 soft processor). FPGA RTL filters digitized detector waveforms through a 3 MHz low-pass FIR stage, extracts pulse peak, tail, and timestamp features, and exposes them across QSys conduits and a 16-bit clock-domain bridge to an HPS C++ polling logger.
- **Electric Field Meter (EFM) Simulation and Telemetry Suite**: MATLAB scripts modeling a thunderstorm payload whose two spinning metal spheres induce alternating current across a two-input Molex connector, plus field-data parsers and electric-field vector reconstruction routines validated against raw flight logs.
- **Electrical Hardware PCB Designs**: KiCad circuit board layouts for the EFM analog front end (`electrical/EFM/EFM.kicad_pcb`), the multi-rail RDP battery power supply (`electrical/PowerRDP/PowerRDP.kicad_pcb`), and the RDP environmental sensor board (`electrical/RDP-Environmental/RDP-Environmental.kicad_pcb`).

**Explicit Non-Goals**: HELEN contains no web APIs, cloud services, container definitions, or database servers. All runtime workloads execute on Cyclone V embedded Linux, Cyclone V FPGA fabric, Nios II standalone HAL, or offline MATLAB workstations.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans 1,972 total files (~6.72 MB effective code, led by Verilog at 2.52 MB, C at 1.51 MB, and Quartus HTML reports at 1.46 MB) across FPGA synthesis, embedded C and C++, MATLAB analytics, and KiCad EDA assets.

| Layer | Technology & Version | Primary Artifacts | Role |
| :--- | :--- | :--- | :--- |
| FPGA Synthesis & IP | Intel Quartus Prime 18.1 (Build 625), QSys | `software/makefile`, `software/DE10_Standard_FB.v`, `software/v/FPGATOHPS_inst.v` | Verilog and VHDL RTL synthesis, PLL, FIR, FIFO, QSys interconnect, SOF and RBF generation |
| SoC Firmware & Boot | Intel Altera SoC EDS (`bsp-create-settings`, `sopc2dts`, `alt-boot-disk-util`), U-Boot `mkimage`, `dtc` | `software/makefile`, `software/hps_common_board_info.xml`, `software/soc_system_board_info.xml` | SPL preloader, SDRAM calibration, U-Boot image, Linux DTB compilation, SD boot packaging |
| HPS Linux Application | C++ with Qt Core (`QCoreApplication`) | `software/HPS_scripts/main.cpp`, `software/HPS_scripts/writer.h`, `software/HPS_scripts/fpga.h`, `software/HPS_scripts/hps.h` | Host-side polling of FPGA Digital Data Converter (DCC) registers and telemetry output |
| Soft-Core Firmware | Nios II Gen2 GCC & Altera HAL BSP | `software/software/NIOS_APP/Makefile`, `software/software/NIOS_APP_bsp/Makefile` | Bare-metal Nios II interrupt, timer, MMIO, and POSIX syscall layer |
| Scientific Modeling | MATLAB (`.m` scripts) | `EFMSim/SIM.m`, `EFMData/DataToEField.m`, `EFMData/Parsing/EFMParse.m` | 3D electrostatic forward simulation, noise injection, log parsing, and field inversion |
| Hardware PCB EDA | KiCad (`.kicad_pcb`, `.net`, `.dcm`) | `electrical/EFM/EFM.kicad_pcb`, `electrical/PowerRDP/PowerRDP.kicad_pcb`, `electrical/RDP-Environmental/RDP-Environmental.kicad_pcb` | Analog EFM front end, RDP DC-DC regulation, and environmental instrumentation boards |

## 3. Architecture, Directory Layout, and Module Structure

HELEN separates physical payload electronics, real-time FPGA signal processing, HPS and Nios II processor runtimes, and offline scientific reconstruction into four decoupled subsystems:

```text
[Spinning Spheres] -> EFM Analog PCB (-2.8V shift -> 0..1.2V ADC) -> Raw Logs (.TXT)
                                                                          |
                                                                          v
                                                          EFMParse.m -> DataToEField.m
                                                          EFMSim/SIM.m (synthetic ref)

[RDP Power PCB: 18650 banks -> +15V, -15V, +12V, +3.3V]
         |
         v
[DE10-Standard Cyclone V FPGA Fabric]
  lpm_pll -> FIR_3MHz_low (altera_mult_add_37p2) -> add, TwoAdd, Shift, SIGMUX, Compare
          -> FIFO & FPGATOHPS (16-bit CDC) -> soc_system PIO conduits (peak, tail, time)
                                                      |
                                                      v
[ARM Cortex-A9 Dual-Core HPS Linux]  <-->  HPS_scripts (hps, fpga, writer, main.cpp)
[Nios II Gen2 + Altera HAL BSP]      <-->  NIOS_APP & TERASIC_ALSA (APB I2S audio IP)
```

| Subsystem | Representative Grounded Paths | Responsibility |
| :--- | :--- | :--- |
| Build & Device Tree | `software/makefile`, `software/hps_common_board_info.xml`, `software/soc_system_board_info.xml` | End-to-end Quartus, QSys, SPL preloader, U-Boot, DTB, JTAG, QSPI, and SD FAT orchestration |
| FPGA Top-Level & DSP RTL | `software/DE10_Standard_FB.v`, `software/v/DE10_Standard_DCC_TOP.v`, `software/v/FIR_3MHz_low.v`, `software/v/lpm_pll.v`, `software/v/FPGATOHPS_inst.v`, `software/v/add.v`, `software/v/add_bb.v`, `software/db/altera_mult_add_37p2.v` | Top-level board integration, DCC front end, 3 MHz low-pass FIR filter, PLL clocking, and 16-bit FPGA-to-HPS CDC transfer |
| Quartus Megafunctions | `software/Compare.v`, `software/Compare_bb.v`, `software/Const_Zero.v`, `software/Const_Zero_bb.v`, `software/FIFO.v`, `software/FIFO_bb.v`, `software/SIGMUX.v`, `software/SIGMUX_bb.v`, `software/Shift.v`, `software/Shift_bb.v`, `software/TwoAdd.v`, `software/TwoAdd_bb.v` | Parameterized comparator, zero constant, FIFO queue, signal multiplexer, shifter, and two-input adder primitives |
| QSys Interconnect | `software/soc_system/synthesis/soc_system.v`, `software/soc_system/soc_system_bb.v`, `software/soc_system/soc_system_inst.v`, `software/soc_system/soc_system_inst.vhd`, `software/soc_system/soc_system.xml`, `software/.qsys_edit/soc_system.xml` | HPS-to-FPGA and FPGA-to-HPS bridges, DCC peak, tail, and time PIO exports, DMA channels, resets, and HPS pin multiplexing |
| Audio IP Core | `software/ip/TERASIC_ALSA/TERASIC_ALSA.v`, `software/ip/TERASIC_ALSA/capture_fifo.v`, `software/ip/TERASIC_ALSA/i2s_clkctrl_apb.v`, `software/ip/TERASIC_ALSA/i2s_output_apb.v`, `software/ip/TERASIC_ALSA/i2s_shift_in.v`, `software/ip/TERASIC_ALSA/i2s_shift_out.v` | APB-controlled I2S clock generator, capture FIFO, and serial receive and transmit shift engines |
| HPS Linux Logger | `software/HPS_scripts/main.cpp`, `software/HPS_scripts/writer.h`, `software/HPS_scripts/writer.cpp`, `software/HPS_scripts/fpga.h`, `software/HPS_scripts/fpga.cpp`, `software/HPS_scripts/hps.h`, `software/HPS_scripts/hps.cpp` | Synchronous C++ polling loop reading FPGA DCC outputs via HPS memory-mapped abstractions |
| Preloader Handoff | `software/hps_isw_handoff/soc_system_hps_0/sequencer.c`, `software/hps_isw_handoff/soc_system_hps_0/sequencer.h`, `software/hps_isw_handoff/soc_system_hps_0/sequencer_auto.h`, `software/hps_isw_handoff/soc_system_hps_0/sequencer_auto_ac_init.c`, `software/hps_isw_handoff/soc_system_hps_0/sdram_io.h`, `software/hps_isw_handoff/soc_system_hps_0/alt_types.h` | Cyclone V HPS DDR SDRAM calibration sequencer and pin-mux handoff for SPL generation |
| Nios II App & HAL BSP | `software/software/NIOS_APP/Makefile`, `software/software/NIOS_APP_bsp/Makefile`, `software/software/NIOS_APP_bsp/HAL/inc/alt_types.h`, `software/software/NIOS_APP_bsp/HAL/inc/nios2.h`, `software/software/NIOS_APP_bsp/HAL/inc/altera_nios2_gen2_irq.h`, `software/software/NIOS_APP_bsp/HAL/inc/io.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_syscall.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_alarm.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_busy_sleep.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_dev_llist.h` | Standalone Nios II Gen2 processor runtime, internal 32-IRQ setup, MMIO, alarms, device list, and POSIX syscall bindings |
| EFM Simulator | `EFMSim/SIM.m`, `EFMSim/OldSIM.m`, `EFMSim/VIS.m`, `EFMSim/setConstants.m`, `EFMSim/makeTime.m`, `EFMSim/makeEField.m`, `EFMSim/makeBField.m`, `EFMSim/setRotation.m`, `EFMSim/getVoltage.m`, `EFMSim/getMagField.m`, `EFMSim/getAcceleration.m`, `EFMSim/addNoise.m`, `EFMSim/calculateEField.m`, `EFMSim/compareCalcToSim.m`, `EFMSim/plotMeasurements.m`, `EFMSim/visualizeData.m` | End-to-end synthetic EFM physics generation, sensor modeling, noise injection, E-field inversion, and validation plots |
| EFM Data Pipeline | `EFMData/DataToEField.m`, `EFMData/calculateEField.m`, `EFMData/compareToSIM.m`, `EFMData/plotMeasurements.m`, `EFMData/setConstants.m`, `EFMData/Parsing/EFMParse.m`, `EFMData/EFMTestData.TXT`, `EFMData/LOG00058.TXT`, `EFMData/Parsing/LOG00050.TXT`, `EFMData/Parsing/LOG00058.TXT`, `EFMData/Parsing/LOG00075.TXT` | Raw flight log parsing, physical calibration, electric-field inversion, and comparison against simulated truth |
| KiCad Hardware PCBs | `electrical/EFM/README.md`, `electrical/EFM/EFM.kicad_pcb`, `electrical/PowerRDP/README.md`, `electrical/PowerRDP/PowerRDP.kicad_pcb`, `electrical/RDP-Environmental/README.md`, `electrical/RDP-Environmental/RDP-Environmental.kicad_pcb`, `electrical/RDP-Environmental/RDP-Environmental.net` | Analog signal conditioning, multi-rail power supply, and environmental instrumentation board layouts |

## 4. Entry Points and Execution Flow

HELEN exposes five operational entry points spanning embedded Linux, FPGA gateware, boot automation, Nios II bare-metal firmware, and MATLAB workflows.

1. **HPS Data Acquisition Process (`main` in `software/HPS_scripts/main.cpp`)**:
   - Compiled as a native ARM Linux binary linked with `software/HPS_scripts/writer.cpp`, `software/HPS_scripts/fpga.cpp`, and `software/HPS_scripts/hps.cpp`.
   - Although `<QCoreApplication>` is included, Qt event-loop initialization is commented out. Execution instantiates `Writer` on the heap, invokes blocking `w->DCCPolling()`, frees `w`, and exits with code `1`:

```cpp
int main(int argc, char *argv[])
{
    Writer *w = new Writer();
    w->DCCPolling();
    delete w;
    return 1;
}
```

2. **Cyclone V Boot Chain (`software/makefile`)**:
   - Cold reset boots the SPL preloader built from `software/hps_isw_handoff/soc_system_hps_0/sequencer.c` and `software/hps_isw_handoff/soc_system_hps_0/sequencer_auto_ac_init.c` (with DDR ECC scrubbing and watchdog disable flags).
   - SPL loads U-Boot (`NEXTSTAGE_BIN`), which executes the compiled `bootscript` image generated by `software/makefile`.
   - The boot script reads the compressed FPGA RBF bitstream from MMC partition `0:1`, configures the FPGA fabric via `fpga load 0`, assigns the compiled DTB (`DEVICE_TREE_BLOB`), invokes `bridge_enable_handoff` to release HPS-to-FPGA and FPGA-to-HPS bridges, and boots Linux (`mmcload`, `mmcboot`).

3. **FPGA Top-Level Hardware (`DE10_Standard_FB` and `DE10_Standard_DCC_TOP`)**:
   - `software/DE10_Standard_FB.v` binds board pins, `soc_system` (`software/soc_system/synthesis/soc_system.v`), and DSP blocks (`software/v/DE10_Standard_DCC_TOP.v`, `software/v/FIR_3MHz_low.v`, `software/v/lpm_pll.v`, `software/Compare.v`, `software/FIFO.v`).
   - Once configured and clocked, the hardware pipeline runs continuously without host intervention, driving peak, tail, and time values onto `soc_system` external connections for polling by `Writer::DCCPolling()`.

4. **Nios II Soft-Core Startup (`software/software/NIOS_APP/Makefile`)**:
   - Links application objects against the HAL BSP (`software/software/NIOS_APP_bsp/Makefile`). Auto-generated initialization invokes `ALTERA_NIOS2_GEN2_IRQ_INIT` -> `altera_nios2_gen2_irq_init()` (`software/software/NIOS_APP_bsp/HAL/inc/altera_nios2_gen2_irq.h`) before transferring control to application code.

5. **MATLAB EFM Workflows (`EFMSim/SIM.m`, `EFMData/DataToEField.m`, `EFMData/Parsing/EFMParse.m`)**:
   - Analysts run `EFMSim/SIM.m` (or legacy `EFMSim/OldSIM.m` and visualization entry `EFMSim/VIS.m`) for synthetic end-to-end simulation, and `EFMData/Parsing/EFMParse.m` followed by `EFMData/DataToEField.m` to transform raw `.TXT` flight logs into reconstructed electric-field vectors.

## 5. Core Data Models, Schemas, and State

### 5.1 FPGA Pulse Telemetry & Clock-Domain Transfer Schema

Pulse event transfer between the high-speed DCC acquisition clock domain and the HPS processor domain uses two verified hardware interfaces:

- **16-Bit CDC Transport (`FPGATOHPS` in `software/v/FPGATOHPS_inst.v`)**:

```verilog
FPGATOHPS FPGATOHPS_inst (
    .DCCCLOCK (dcc_clk),     // input        : DCC acquisition clock
    .DATAIN   (dcc_word_in), // input  [15:0]: 16-bit sampled pulse word
    .HPSREAD  (hps_rd_req),  // input        : HPS read strobe
    .DATAOUT  (hps_word_out) // output [15:0]: 16-bit word read by HPS
);
```

- **QSys Feature Conduits (`soc_system` in `software/soc_system/soc_system_inst.v`)**:
  - `ddc_peak_out_external_connection_export`: Peak pulse amplitude output conduit.
  - `ddc_tail_out_external_connection_export`: Pulse tail measurement conduit (supporting pulse-shape discrimination between radiation particle types).
  - `ddc_time_out_external_connection_export`: Event arrival timestamp conduit.
  - `hps_0_f2h_dma_req0_*` and `hps_0_f2h_dma_req1_*`: Dual FPGA-to-HPS DMA request (`dma_req`, `dma_single`) and acknowledge (`dma_ack`) channels.

### 5.2 Nios II HAL Primitive Types and Kernel State Structures

Defined in `software/software/NIOS_APP_bsp/HAL/inc/alt_types.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_alarm.h`, and `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_dev_llist.h`:

| Symbol | Exact Definition | Invariant & Usage |
| :--- | :--- | :--- |
| `alt_8`, `alt_u8` | `signed char`, `unsigned char` | 8-bit signed and unsigned scalar MMIO and byte buffers |
| `alt_16`, `alt_u16` | `signed short`, `unsigned short` | 16-bit words matching `FPGATOHPS` data width |
| `alt_32`, `alt_u32` | `signed long`, `unsigned long` | 32-bit Nios II registers, IRQs (`NIOS2_NIRQ = 32`), addresses |
| `alt_64`, `alt_u64` | `long long`, `unsigned long long` | 64-bit timestamps and wide accumulators |
| `alt_alarm_s` | `struct alt_alarm_s` | Intrusive timer-alarm list node managed by HAL system clock |
| `alt_dev_llist` | `typedef struct ... alt_dev_llist` | Linked-list head for registered HAL character and block devices |

### 5.3 Cyclone V HPS Linux Device Tree Hardware Schema

Specified declaratively in `software/hps_common_board_info.xml` and merged with `software/soc_system_board_info.xml` by `sopc2dts`:

| Node or Label | Compatible & Address | Key Parameters & Hardware Invariants |
| :--- | :--- | :--- |
| `cpus` (`hps_0_arm_a9_0`, `hps_0_arm_a9_1`) | `altr,socfpga-smp` | Dual Cortex-A9 SMP; both link `next-level-cache` to `hps_0_L2` |
| `hps_0_L2` | Unified L2 cache | `cache-unified = true`; `arm,tag-latency = <1 1 1>`; `arm,data-latency = <2 1 1>` |
| `hps_0_wd_timer1`, `hps_0_rstmgr` | Watchdog & reset controller | `hps_0_wd_timer1` `status = "disabled"`; `hps_0_rstmgr` `#reset-cells = 1` |
| `hps_0_gmac0`, `hps_0_gmac1` | STMMAC Ethernet (`ethernet0` alias at `0xff702000`) | `gmac0` reset `32`; `gmac1` `rgmii`, `phy-addr = 0xffffffff`, `txc-skew-ps = 3000`, `rxc-skew-ps = 3000`, `max-frame-size = 3800`, sysmgr `0x60` bit `2`, reset `33` |
| `hps_0_i2c0` -> `axl345` | `adi,axl345` at I2C `0x53` | Nominal `100000` Hz, `speed-mode = 0`, SDA and SCL falling times set to `5000 ns` to throttle bus to `50 kHz` for LCD compatibility |
| `hps_0_spim0` -> `lcd` | `lcd,NT7534`, reg `0` | `128 x 64` monochrome LCD; `hps_0_gpio1_porta` pins `12` (`LCM_D_C`), `15` (`LCM_RESETn`), `8` (`LCM_BACKLIHGT`), all flag `1` |
| `hps_0_spim1` -> `spidev1` | `rohm,dh2228fv`, reg `0` | Userspace SPI device node |
| `hps_0_sdmmc` -> `slot_0` | `altr,socfpga-dw-mshc`, reg `0` | 4-bit high-speed SD and MMC; `sdmmc_clk_divided` (`altr,socfpga-gate-clk`, gate `0xa0` bit `8`, `fixed-divider = 4`, phase `0` and `135`), `ciu-div = 3`, `sdr-timing = <0 3>`, `broken-cd = true`, CD GPIO `hps_0_gpio1_porta` pin `18`, supplied by `regulator_3_3v` (`3300000 uV`) |
| `hps_0_qspi` -> `flash0` | Cadence QSPI NOR, reg `0` | `master-ref-clk = 400 MHz`, `ext-decoder = 0`, `spi-max-frequency = 100 MHz`, `m25p,fast-read = true`, `page-size = 256`, `block-size = 16`, timings `tshsl = 50 ns`, `tsd2d = 50 ns`, `tchsh = 4 ns`, `tslch = 4 ns` |

### 5.4 Analog Hardware & EFM Telemetry State Invariants

- **EFM Analog Front End (`electrical/EFM/README.md`)**: Alternating induced current from two rotating spheres enters a two-input Molex connector, converts to a bipolar voltage, and passes through a weighted summer biased by the `-2.8V` op-amp supply rail to yield an unipolar output spanning approximately `0V` to `1.2V`, maximizing usable dynamic range for an MCU ADC powered at `2.8V`.
- **RDP Power Rails (`electrical/PowerRDP/README.md`)**: Accepts 2 to 3 battery banks of 18650 cells (2 cells wired per bank on connector `J1:6`) and regulates four output rails: `+15V`, `-15V`, `+12V`, and `+3.3V`.
- **EFM Telemetry Dataset**: Plaintext `.TXT` log captures (`EFMData/EFMTestData.TXT`, `EFMData/LOG00058.TXT`, `EFMData/Parsing/LOG00050.TXT`, `EFMData/Parsing/LOG00058.TXT`, `EFMData/Parsing/LOG00075.TXT`) feed MATLAB vectors for sample time, voltage, 3-axis magnetometer, 3-axis accelerometer, rotation state, and reconstructed 3-axis electric field.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

HELEN defines no HTTP routes or network RPC services; external interfaces consist of Make build CLI targets, FPGA and SoC hardware buses, C++ and HAL software APIs, and MATLAB script contracts.

### 6.1 Build & Deployment CLI Targets (`software/makefile`)

| Command Target | Inputs & Dependencies | Outputs & Side Effects |
| :--- | :--- | :--- |
| `make all` | QSys, Quartus, handoff, board XML | Builds `preloader`, `uboot`, `dts`, `dtb`, `sd-fat`, plus `sof` and `rbf` if `HAVE_QUARTUS=1` |
| `make qsys_compile` | Discovered `QSYS_FILE` | Invokes `qsys-generate --synthesis=VERILOG` producing `QSYS_SOPCINFO` and QIP |
| `make sof` or `quartus_compile` | `QUARTUS_QPF`, HDL, QSys | Runs `quartus_map`, `quartus_cdb --merge`, recursive `quartus_sta` pin TCL scripts, `quartus_stp`, `quartus_sh --flow compile` |
| `make rbf` or `create_rbf` | `QUARTUS_SOF` | Converts SOF to compressed unencrypted RBF via `quartus_cpf -c -o bitstream_compression=on` |
| `make pgm` or `program_fpga` | `QUARTUS_SOF` | Scans JTAG (`jtagconfig`) and programs SRAM via `quartus_pgm --mode=jtag` |
| `make preloader` | HPS handoff directory | Runs `bsp-create-settings --type spl` and compiles `PRELOADER_BIN` |
| `make uboot` | `preloader` stamp | Compiles U-Boot (`NEXTSTAGE_BIN`) and host `UBOOT_MKIMAGE` |
| `make program_qspi` | `PRELOADER_BIN` | Flashes and verifies SPL into QSPI via `quartus_hps --operation=PV` |
| `make sd-update-preloader-uboot` | `PRELOADER_BIN`, `NEXTSTAGE_BIN`, `SDCARD` | Writes SPL (`-p`) and U-Boot (`-b`) to SD A2 partition using `alt-boot-disk-util -a write` |
| `make dts` and `make dtb` | `QSYS_SOPCINFO`, XML board info | Runs `sopc2dts --bridge-removal all --clocks` then `dtc -I dts -O dtb` |
| `make sd-fat` | `QUARTUS_RBF`, `DEVICE_TREE_BLOB`, `UBOOT_MKIMAGE` | Emits U-Boot boot script, wraps with `mkimage`, packages `SD_FAT_TGZ` (`sd_fat.tar.gz`) |
| `make hps_cold_reset` (also `warm`, `debug`) | Active JTAG connection | Asserts HPS reset via `quartus_stp` reset script |
| `make clean`, `scrub_clean`, `tgz`, `tgz_scrub_clean` | Workspace files | Cleans stamps, scrubs generated outputs, or packs barebones source archive `AR_FILE` |

### 6.2 Hardware Interconnect, C++ Host, HAL, and MATLAB Interfaces

| Interface Domain | Defining Paths | Symbols & Protocol Contract |
| :--- | :--- | :--- |
| QSys System Conduit | `software/soc_system/soc_system_inst.v`, `software/soc_system/soc_system_bb.v` | `soc_system`: `clk_clk`, `ddc_peak_out_external_connection_export`, `ddc_tail_out_external_connection_export`, `ddc_time_out_external_connection_export`, dual F2H DMA handshakes, cold, warm, and debug reset requests, `hps_0_h2f_reset_reset_n`, STM hardware events, RGMII EMAC1 pins |
| Audio APB & I2S IP | `software/ip/TERASIC_ALSA/TERASIC_ALSA.v`, `software/ip/TERASIC_ALSA/i2s_clkctrl_apb.v`, `software/ip/TERASIC_ALSA/i2s_output_apb.v`, `software/ip/TERASIC_ALSA/capture_fifo.v`, `software/ip/TERASIC_ALSA/i2s_shift_in.v`, `software/ip/TERASIC_ALSA/i2s_shift_out.v` | APB slave register control for I2S bit-clock and word-select synthesis, serial capture FIFO read path, and serial playback shift-out path |
| HPS C++ Polling API | `software/HPS_scripts/main.cpp`, `software/HPS_scripts/writer.h`, `software/HPS_scripts/fpga.h`, `software/HPS_scripts/hps.h` | `main(int argc, char *argv[])` -> returns `1`; `Writer::DCCPolling()` orchestrates polling across `fpga` and `hps` memory-mapped wrappers |
| Nios II HAL & Syscalls | `software/software/NIOS_APP_bsp/HAL/inc/nios2.h`, `software/software/NIOS_APP_bsp/HAL/inc/altera_nios2_gen2_irq.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_busy_sleep.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_syscall.h` | `NIOS2_READ_STATUS`, `NIOS2_WRITE_STATUS`, `NIOS2_READ_ET`, `NIOS2_WRITE_ET`, `NIOS2_READ_SP`, `NIOS2_BREAK`, `NIOS2_REPORT_STACK_OVERFLOW`, `altera_nios2_gen2_irq_init(void)`, `alt_busy_sleep(unsigned int us)`, POSIX macros `ALT_OPEN`, `ALT_READ`, `ALT_CLOSE`, `ALT_IOCTL`, `ALT_LSEEK`, `ALT_FSTAT`, `ALT_GETTIMEOFDAY`, `ALT_EXIT` |
| MATLAB EFM Functions | `EFMSim/SIM.m`, `EFMData/DataToEField.m`, `EFMData/Parsing/EFMParse.m` | Modular pipeline functions: `setConstants`, `makeTime`, `makeEField`, `makeBField`, `setRotation`, `getVoltage`, `getMagField`, `getAcceleration`, `addNoise`, `calculateEField`, `compareCalcToSim`, `compareToSIM`, `plotMeasurements`, `visualizeData` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 FPGA Radiation Pulse Acquisition & HPS Polling Loop

The Cyclone V FPGA fabric executes continuous real-time pulse conditioning and feature extraction while the ARM Cortex-A9 HPS synchronously harvests completed events:

1. **Clock Generation & Filtering**: `lpm_pll` (`software/v/lpm_pll.v`) synthesizes synchronous sampling and DSP clocks for `DE10_Standard_DCC_TOP` (`software/v/DE10_Standard_DCC_TOP.v`). Incoming ADC streams pass through `FIR_3MHz_low` (`software/v/FIR_3MHz_low.v`), whose multiply-accumulate stages compile onto Cyclone V DSP blocks (`altera_mult_add_37p2` in `software/db/altera_mult_add_37p2.v`) to reject high-frequency noise above 3 MHz.
2. **Baseline Conditioning & Triggering**: Datapath primitives (`Const_Zero`, `add`, `TwoAdd`, `Shift`, `SIGMUX`) align, scale, and multiplex filtered samples. `Compare` (`software/Compare.v`) evaluates pulse amplitude against threshold criteria to detect radiation interactions.
3. **Feature Extraction & CDC Buffering**: Triggered waveforms are queued through `FIFO` (`software/FIFO.v`) and 16-bit CDC buffer `FPGATOHPS` (`software/v/FPGATOHPS_inst.v`). Extracted pulse peak, tail integral or tail level, and event timestamp drive `soc_system` PIO conduits (`ddc_peak_out_external_connection_export`, `ddc_tail_out_external_connection_export`, `ddc_time_out_external_connection_export`).
4. **Synchronous HPS Harvest**: `Writer::DCCPolling()` (`software/HPS_scripts/writer.cpp`, invoked from `main` in `software/HPS_scripts/main.cpp`) polls the memory-mapped FPGA PIO bridge via `software/HPS_scripts/hps.cpp` and `software/HPS_scripts/fpga.cpp` and records each event tuple:

```text
function DCC_HARDWARE_AND_HPS_LOOP():
  on rising_edge(DCCCLOCK):
    filtered := FIR_3MHz_low(raw_adc_sample)
    aligned  := SIGMUX(Shift(filtered), TwoAdd(filtered, Const_Zero))
    if Compare(aligned, trigger_threshold):
      FIFO.push(aligned)
      export_peak_tail_time(peak(aligned), tail(aligned), timestamp_counter)
      FPGATOHPS.latch(DATAIN = aligned[15:0])
  on HPS polling loop (Writer::DCCPolling):
    while acquisition_active:
      assert HPSREAD -> sample DATAOUT and PIO(ddc_peak_out, ddc_tail_out, ddc_time_out)
      if new_event_detected(timestamp):
        persist_record(timestamp, peak, tail)
```

### 7.2 Cyclone V SoC Boot and Bridge Enablement Sequence

`software/makefile` synthesizes a deterministic six-command U-Boot `bootscript` wrapped with `mkimage -A arm -O linux -T script -C none -a 0 -e 0 -n "bootscript"`:

```text
1. fatload mmc 0:1 $fpgadata <QUARTUS_RBF>   # Load compressed RBF from FAT partition 1
2. fpga load 0 $fpgadata $filesize           # Program Cyclone V FPGA fabric (MSEL=8)
3. setenv fdtimage <DEVICE_TREE_BLOB>        # Select compiled soc_system DTB
4. run bridge_enable_handoff                 # Release H2F, F2H, and LWH2F AXI bridges
5. run mmcload                               # Load Linux zImage and DTB into SDRAM
6. run mmcboot                               # Boot dual-core ARM Cortex-A9 SMP Linux
```

Prior to U-Boot, SPL executes the SDRAM calibration sequencer (`software/hps_isw_handoff/soc_system_hps_0/sequencer.c`, `sequencer_auto_ac_init.c`) and optionally scrubs 1 GB of DDR ECC memory.

### 7.3 EFM Forward Simulation and Field Inversion Pipelines

Both MATLAB suites follow a modular deterministic dataflow sharing identical physical concepts (`EFMSim/setConstants.m` and `EFMData/setConstants.m`; `EFMSim/calculateEField.m` and `EFMData/calculateEField.m`):

```text
# Forward Simulation & Validation (EFMSim/SIM.m)
constants  := setConstants()
time_vec   := makeTime(constants)
E_true     := makeEField(time_vec, constants)
B_true     := makeBField(time_vec, constants)
rot_state  := setRotation(time_vec, constants)
v_meas     := addNoise(getVoltage(E_true, rot_state, constants))
b_meas     := addNoise(getMagField(B_true, rot_state, constants))
a_meas     := addNoise(getAcceleration(rot_state, constants))
E_calc     := calculateEField(time_vec, v_meas, b_meas, a_meas, constants)
metrics    := compareCalcToSim(E_calc, E_true)
plotMeasurements(time_vec, v_meas, b_meas, a_meas); visualizeData(E_calc, E_true)

# Flight Log Reconstruction (EFMData/Parsing/EFMParse.m -> EFMData/DataToEField.m)
raw_struct := EFMParse(log_file_path)        # Parses EFMData/LOG00058.TXT et al.
constants  := setConstants()
E_flight   := calculateEField(raw_struct, constants)
compareToSIM(E_flight, sim_reference); plotMeasurements(raw_struct, E_flight)
```

### 7.4 Peripheral Audio and Standalone Nios II Control

- **I2S Audio (`software/ip/TERASIC_ALSA/TERASIC_ALSA.v`)**: APB writes configure `i2s_clkctrl_apb.v` clock dividers and `i2s_output_apb.v` transmit buffers; incoming serial audio shifts through `i2s_shift_in.v` into `capture_fifo.v`, while playback serializes through `i2s_shift_out.v`.
- **Nios II HAL Runtime**: Operates without an OS scheduler (`alt_flag.h`, `alt_sem.h`, `alt_hooks.h` resolve to standalone stubs). Delays without a hardware timer fall back to busy-waiting in `alt_busy_sleep(us)`, exceptions dispatch via `alt_exception_handler_registry.h`, and stack overflow traps execute `break 3` (`NIOS2_REPORT_STACK_OVERFLOW`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Build & Runtime Configuration Matrix

| Variable or Setting | Source File | Default | Effect & Override Semantics |
| :--- | :--- | :--- | :--- |
| `SOCEDS_DEST_ROOT` | `software/makefile` | Environment | Locates SoC EDS version metadata to namespace build stamp paths |
| `QSYS_HPS_INST_NAME` | `software/makefile` | `hps_0` | Selects HPS handoff prefix (`soc_system_hps_0`) for SPL generation |
| `QUARTUS_CPF_ENABLE_COMPRESSION` | `software/makefile` | `1` | Passes `-o bitstream_compression=on` to `quartus_cpf` |
| `PRELOADER_DISABLE_WATCHDOG` | `software/makefile` | `1` | Sets `spl.boot.WATCHDOG_ENABLE false` for bring-up stability |
| `PRELOADER_ENABLE_ECC_SCRUBBING` | `software/makefile` | `1` | Sets `spl.boot.SDRAM_SCRUBBING true` across 1 GB DDR |
| `BOARD_CABLE` | `software/makefile` | Unset | Explicit USB-Blaster cable selector for `quartus_pgm` and `quartus_hps` |
| `BOARD_DEVICE_INDEX` | `software/makefile` | `2` | JTAG chain index for FPGA (`1` on SoCKIT boards) |
| `BOARD_HPS_DEVICE_INDEX` | `software/makefile` | `1` | JTAG chain index for HPS QSPI programming |
| `SDCARD`, `SD_DRIVE_LETTER` | `software/makefile` | Required | Target SD block device (Unix) or auto-detected drive letter `d`..`z` containing `zImage` (Windows) |
| `DTS.BOARDINFO`, `DTS.COMMON` | `software/makefile` | `software/soc_system_board_info.xml`, `software/hps_common_board_info.xml` | XML overlays fed to `sopc2dts` |
| `SD_FAT_TGZ` | `software/makefile` | `sd_fat.tar.gz` | Output archive bundling boot script, RBF, and DTB |

### 8.2 Error Taxonomy, Edge Cases, and Hardware Quirks

- **Fail-Fast Build Errors**: `software/makefile` aborts immediately via Make `error` if no QSys project file or Quartus `.qpf` project file is discovered, if `get_stamp_target` lacks its first argument, or if `SDCARD` (or `SD_DRIVE_LETTER` on Windows) is unresolved during SD flashing. Missing `DTS.BOARDINFO` emits a Make warning rather than aborting.
- **Headless Software-Only Mode**: When `quartus` is absent from `PATH`, `HAVE_QUARTUS` and `HAVE_QSYS` remain unset; `make all` skips `sof` and `rbf` while still building `preloader`, `uboot`, `dts`, `dtb`, and `sd-fat` from pre-existing handoff and SOPC metadata.
- **MSEL Switch & Bitstream Compression Coupling**: Compressed unencrypted RBF generation requires Cyclone V `MSEL = 8` (`FPGAMGRREGS_STAT` reads `0x50`; DIP switch `SW1` positioned `up, down, up, down, up, up`). Mismatched MSEL settings cause `fpga load 0` failure at U-Boot.
- **I2C Bus Speed Downgrade (`software/hps_common_board_info.xml`)**: Although `hps_0_i2c0` declares `clock-frequency = 100000`, `i2c-sda-falling-time-ns` and `i2c-scl-falling-time-ns` are explicitly set to `5000` ns to drop effective clock rate to `50 kHz` because the LCD hardware fails at `100 kHz`.
- **Device Tree Property Spelling**: `software/hps_common_board_info.xml` spells the LCD backlight GPIO property `LCM_BACKLIHGT` (pin `8` on `hps_0_gpio1_porta`). Reimplemented kernel drivers must preserve this exact key name unless both XML and driver are updated together.
- **Recursive Pin-Assignment Pass**: Generated `*_pin_assignments.tcl` scripts appear only after `qsys-generate`; `software/makefile` invokes itself recursively with `QUARTUS_ENABLE_PIN_ASSIGNMENTS_APPLY=1` after `quartus_map` and `quartus_cdb --merge` to apply them via `quartus_sta -t`.
- **Host & Toolchain Quirks**: Under Cygwin (`cygwin1.dll` detected), `TMP` must be converted with `cygpath -m` before `qsys-generate`. The manual `qsys_generate_qsys` target hangs unless the Stratix V device family is installed in Quartus.
- **HPS Process Exit Behavior**: `main` in `software/HPS_scripts/main.cpp` always returns `1` after `DCCPolling()` exits, and `QCoreApplication` is bypassed; process supervisors must not treat exit status `1` as a crash signal without refactoring `main`.

### 8.3 Deployment Topology

Deploy compiled Cyclone V artifacts to a dual-partition microSD card: write `PRELOADER_BIN` and `NEXTSTAGE_BIN` to the raw A2 partition (`make sd-update-preloader-uboot`), extract `SD_FAT_TGZ` onto FAT partition `0:1` alongside Linux `zImage`, and install the compiled ARM HPS logger binary on the Linux root filesystem. Optionally flash `PRELOADER_BIN` into QSPI (`make program_qspi`) or load volatile SRAM bitstreams over JTAG (`make program_fpga`).

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Programming, and Execution Commands

```bash
# 1. Build full FPGA bitstream, SPL preloader, U-Boot, DTB, and SD FAT package
make -f software/makefile all

# 2. Program FPGA over JTAG or update SD card A2 partition (set TARGET_SD_DEV first)
make -f software/makefile program_fpga BOARD_DEVICE_INDEX=2
make -f software/makefile sd-update-preloader-uboot SDCARD=$TARGET_SD_DEV

# 3. Compile Nios II HAL BSP and bare-metal application
make -f software/software/NIOS_APP_bsp/Makefile
make -f software/software/NIOS_APP/Makefile

# 4. Cross-compile HPS C++ DCC polling logger for ARM Linux (Qt Core headers on include path)
arm-linux-gnueabihf-g++ -O2 \
  software/HPS_scripts/main.cpp software/HPS_scripts/writer.cpp \
  software/HPS_scripts/fpga.cpp software/HPS_scripts/hps.cpp -o helen_dcc_logger

# 5. Run EFM synthetic validation and field telemetry inversion in MATLAB
matlab -batch "run('EFMSim/SIM.m')"
matlab -batch "run('EFMData/Parsing/EFMParse.m'); run('EFMData/DataToEField.m')"
```

### 9.2 Verification & Testing Strategy

- **FPGA Synthesis & Timing Verification**: Run `make -f software/makefile sof` and verify `quartus_sta` pin assignment and static timing closure plus SignalTap debug fabric generation (`software/db/ip/sldb46d4dbb/alt_sld_fab.v`, `software/db/DE10_Standard_FB.lpc.html`).
- **SoC Boot & Hardware-in-the-Loop Validation**: Confirm `FPGAMGRREGS_STAT == 0x50` (MSEL=8), verify `jtagconfig` chain indices, inspect Linux boot logs for `axl345` at `0x53`, `lcd,NT7534` (`128x64`), 4-bit SDMMC, and `hps_0_gmac1` RGMII link, then execute `Writer::DCCPolling()` against injected test pulses.
- **EFM Numerical Validation**: Execute `EFMSim/compareCalcToSim.m` to confirm reconstructed E-field vectors match `makeEField` ground truth under `addNoise` perturbations, and run `EFMData/compareToSIM.m` against archived flight logs (`EFMData/EFMTestData.TXT`, `EFMData/LOG00058.TXT`, `EFMData/Parsing/LOG00050.TXT`, `EFMData/Parsing/LOG00058.TXT`, `EFMData/Parsing/LOG00075.TXT`).

### 9.3 Ordered Reimplementation Steps

1. **Provision Hardware & Power Constraints**: Replicate the KiCad electrical specs—EFM current-to-voltage weighted summer biased from `-2.8V` into `0V`..`1.2V` ADC swing, RDP `18650` battery banks into `+15V`, `-15V`, `+12V`, and `+3.3V` rails, and environmental sensor routing.
2. **Recreate QSys System (`soc_system`)**: Define the Cyclone V HPS (`hps_0`), dual F2H DMA channels, cold, warm, and debug reset ports, EMAC1 RGMII pin mux, and three DCC PIO conduits (`ddc_peak_out`, `ddc_tail_out`, `ddc_time_out`).
3. **Implement FPGA DSP Gateware**: Build `lpm_pll`, `FIR_3MHz_low` (with `altera_mult_add_37p2` DSP multiply-add primitives), arithmetic and trigger primitives (`Compare`, `Const_Zero`, `add`, `TwoAdd`, `Shift`, `SIGMUX`, `FIFO`), 16-bit CDC bridge `FPGATOHPS`, and top-level wrappers `DE10_Standard_DCC_TOP` and `DE10_Standard_FB` (plus `TERASIC_ALSA` if audio I2S is retained).
4. **Configure SoC Boot & Device Tree**: Author `hps_common_board_info.xml` and `soc_system_board_info.xml` preserving the `50 kHz` I2C0 falling times, `NT7534` GPIO pins, SDMMC `fixed-divider = 4`, QSPI 100 MHz timings, and `software/makefile` SPL, U-Boot, and `bootscript` automation.
5. **Build HPS C++ & Nios II Firmware**: Implement `hps`, `fpga`, and `Writer::DCCPolling()` (`software/HPS_scripts/main.cpp`) to map lightweight HPS-to-FPGA PIO registers and stream timestamped peak and tail records; link Nios II firmware against the HAL BSP if soft-core control is used.
6. **Implement MATLAB EFM Simulator & Parser**: Build the forward sensor model (`setConstants`, `makeTime`, `makeEField`, `makeBField`, `setRotation`, `getVoltage`, `getMagField`, `getAcceleration`, `addNoise`), the inverse solver (`calculateEField`), the log parser (`EFMParse`), and validation scripts (`compareCalcToSim`, `compareToSIM`, `plotMeasurements`, `visualizeData`).

### Grounded Source Provenance

- **Inspected File Paths**: `README.md`, `LICENSE`, `electrical/EFM/README.md`, `electrical/EFM/EFM.kicad_pcb`, `electrical/EFM/EFM.kicad_pcb-bak`, `electrical/EFM/EFM.bak`, `electrical/EFM/EFM-rescue.dcm`, `electrical/EFM/Converter_DCDC.bck`, `electrical/EFM/Converter_DCDC.dcm`, `electrical/PowerRDP/README.md`, `electrical/PowerRDP/PowerRDP.kicad_pcb`, `electrical/PowerRDP/PowerRDP.kicad_pcb-bak`, `electrical/PowerRDP/PowerRDP.bak`, `electrical/PowerRDP/PowerRDP-cache.bck`, `electrical/PowerRDP/PowerRDP-cache.dcm`, `electrical/PowerRDP/PowerRDP-rescue.dcm`, `electrical/RDP-Environmental/README.md`, `electrical/RDP-Environmental/LICENSE`, `electrical/RDP-Environmental/RDP-Environmental.kicad_pcb`, `electrical/RDP-Environmental/RDP-Environmental.kicad_pcb-bak`, `electrical/RDP-Environmental/RDP-Environmental.bak`, `electrical/RDP-Environmental/RDP-Environmental.net`, `electrical/RDP-Environmental/RDP-Environmental-rescue.dcm`, `software/makefile`, `software/hps_common_board_info.xml`, `software/soc_system_board_info.xml`, `software/DE10_Standard_FB.v`, `software/DE10_Standard_FB.bsf`, `software/DE10_Standard_FB.ipregen.rpt`, `software/Compare.v`, `software/Compare_bb.v`, `software/Compare.bsf`, `software/Compare.qip`, `software/Const_Zero.v`, `software/Const_Zero_bb.v`, `software/Const_Zero.bsf`, `software/Const_Zero.qip`, `software/FIFO.v`, `software/FIFO_bb.v`, `software/SIGMUX.v`, `software/SIGMUX_bb.v`, `software/Shift.v`, `software/Shift_bb.v`, `software/TwoAdd.v`, `software/TwoAdd_bb.v`, `software/v/DE10_Standard_DCC_TOP.v`, `software/v/FIR_3MHz_low.v`, `software/v/FPGATOHPS_inst.v`, `software/v/add.v`, `software/v/add_bb.v`, `software/v/lpm_pll.v`, `software/db/altera_mult_add_37p2.v`, `software/db/DE10_Standard_FB.cbx.xml`, `software/db/DE10_Standard_FB.lpc.html`, `software/db/DE10_Standard_FB_partition_pins.json`, `software/db/ip/sldb46d4dbb/alt_sld_fab.v`, `software/db/ip/sldb46d4dbb/alt_sld_fab__report.html`, `software/soc_system/synthesis/soc_system.v`, `software/soc_system/soc_system_bb.v`, `software/soc_system/soc_system_inst.v`, `software/soc_system/soc_system_inst.vhd`, `software/soc_system/soc_system.xml`, `software/soc_system/soc_system.html`, `software/.qsys_edit/soc_system.xml`, `software/.qsys_edit/soc_system_schematic.nlv`, `software/.qsys_edit/filters.xml`, `software/.qsys_edit/preferences.xml`, `software/ip/TERASIC_ALSA/TERASIC_ALSA.v`, `software/ip/TERASIC_ALSA/capture_fifo.v`, `software/ip/TERASIC_ALSA/i2s_clkctrl_apb.v`, `software/ip/TERASIC_ALSA/i2s_output_apb.v`, `software/ip/TERASIC_ALSA/i2s_shift_in.v`, `software/ip/TERASIC_ALSA/i2s_shift_out.v`, `software/HPS_scripts/main.cpp`, `software/HPS_scripts/writer.h`, `software/HPS_scripts/writer.cpp`, `software/HPS_scripts/fpga.h`, `software/HPS_scripts/fpga.cpp`, `software/HPS_scripts/hps.h`, `software/HPS_scripts/hps.cpp`, `software/hps_isw_handoff/soc_system_hps_0/alt_types.h`, `software/hps_isw_handoff/soc_system_hps_0/sdram_io.h`, `software/hps_isw_handoff/soc_system_hps_0/sequencer.c`, `software/hps_isw_handoff/soc_system_hps_0/sequencer.h`, `software/hps_isw_handoff/soc_system_hps_0/sequencer_auto.h`, `software/hps_isw_handoff/soc_system_hps_0/sequencer_auto_ac_init.c`, `software/software/NIOS_APP/Makefile`, `software/software/NIOS_APP_bsp/Makefile`, `software/software/NIOS_APP_bsp/HAL/inc/alt_types.h`, `software/software/NIOS_APP_bsp/HAL/inc/altera_nios2_gen2_irq.h`, `software/software/NIOS_APP_bsp/HAL/inc/io.h`, `software/software/NIOS_APP_bsp/HAL/inc/nios2.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_flag.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_hooks.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_sem.h`, `software/software/NIOS_APP_bsp/HAL/inc/os/alt_syscall.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_alarm.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_busy_sleep.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_dev_llist.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_exception_handler_registry.h`, `software/software/NIOS_APP_bsp/HAL/inc/priv/alt_file.h`, `EFMSim/SIM.m`, `EFMSim/OldSIM.m`, `EFMSim/VIS.m`, `EFMSim/setConstants.m`, `EFMSim/makeTime.m`, `EFMSim/makeEField.m`, `EFMSim/makeBField.m`, `EFMSim/setRotation.m`, `EFMSim/getVoltage.m`, `EFMSim/getMagField.m`, `EFMSim/getAcceleration.m`, `EFMSim/addNoise.m`, `EFMSim/calculateEField.m`, `EFMSim/compareCalcToSim.m`, `EFMSim/plotMeasurements.m`, `EFMSim/visualizeData.m`, `EFMData/DataToEField.m`, `EFMData/calculateEField.m`, `EFMData/compareToSIM.m`, `EFMData/plotMeasurements.m`, `EFMData/setConstants.m`, `EFMData/Parsing/EFMParse.m`, `EFMData/EFMTestData.TXT`, `EFMData/LOG00058.TXT`, `EFMData/Parsing/LOG00050.TXT`, `EFMData/Parsing/LOG00058.TXT`, `EFMData/Parsing/LOG00075.TXT`.
- **Grounded Symbols**: `main`, `Compare`, `Const_Zero`, `DE10_Standard_FB`, `FIFO`, `SIGMUX`, `Shift`, `TwoAdd`, `altera_mult_add_37p2`, `soc_system`, `DE10_Standard_DCC_TOP`, `FIR_3MHz_low`, `add`, `lpm_pll`, `alt_8`, `alt_u8`, `alt_16`, `alt_u16`, `alt_32`, `alt_u32`, `alt_64`, `alt_u64`, `alt_alarm_s`, `alt_dev_llist`.