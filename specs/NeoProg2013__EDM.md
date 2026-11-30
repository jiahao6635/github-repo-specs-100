# NeoProg2013/EDM — Reimplementation Specification

- **Rank**: 94
- **Repository**: `NeoProg2013/EDM`
- **URL**: https://github.com/NeoProg2013/EDM
- **Commit / Snapshot**: `eeefee41e8aa728601a627389fbff90605add969` (`git_blobless`, branch `develop`)

## 1. Purpose and Scope

`NeoProg2013/EDM` is an open-source desktop Wire Electrical Discharge Machining (Wire EDM) controller and complete electro-mechanical platform under the MIT license (`LICENSE`). It solves deterministic, real-time wire erosion control by splitting hard real-time process actuation from operator interaction across two bare-metal STM32 microcontrollers linked over serial UART, paired with PCB schematics, mechanical blueprints, and host G-code sender localization assets.

**Core Capabilities**:
- **Real-Time EDM Control (STM32F407VE)**: High-speed MOSFET spark-discharge PWM modulation, TIM8 microsecond spark-gap feedback capture, closed-loop wire tension regulation using an HX711 load-cell amplifier and differential feeder and brake stepper motors, queued 2-axis X and Y stepper motion control with pause locking, and a zero-allocation C++23 G-code parser.
- **Standalone Operator Interface (STM32F103C6)**: Local 176x220 SPI TFT display (`ILI9225` driver interface), 6-button debounced navigation panel, I2C port-expander support (`MCP23017`), and live bidirectional link diagnostics.
- **Hardware and Mechanical Fabrication**: Altium Designer PCB project (`hardware/ControlBoard.PrjPcb`) with Gerber rules, laser-cut console panels, and KOMPAS-3D assemblies and STL parts for the X and Y gantry, EDM head, wire rewinder, dielectric tank, and cyclone magnetic filtration loop.

**Explicit Scope and Non-Goals**:
- Strictly bare-metal superloop plus interrupt architecture; no RTOS, dynamic heap allocation, networking stack, persistent database, or onboard filesystem.
- Open-loop step counting on X and Y axes without rotary encoders; closed-loop sensing applies specifically to wire tension and spark-gap feedback.
- Bundled Printrun 2.2.0 localization files (`firmware/printrun-2.2.0_windows_x64_py3.10/locale/pronterface.pot`) are companion host assets rather than custom application code.

## 2. Tech Stack, Runtime, and Dependencies

The firmware layer uses two independent PlatformIO projects targeting STM32Cube HAL over ARM Cortex-M cores, compiled with ARM GCC and flashed via Segger J-Link SWD with post-flash verification.

| Subsystem | Target Runtime and Toolchain | Framework and Key Libraries | Primary Config or Entry |
| --- | --- | --- | --- |
| EDM Core Firmware | STM32F407VE (`black_f407ve`, Cortex-M4F, 168 MHz HSE PLL), ARM GCC 14.2.1 (`toolchain-gccarmnoneeabi` `~1.140201.0`), GNU C++23 (`-std=gnu++23`) | `ststm32`, `stm32cube` (`stm32f4xx_hal.h`), C++23 `<expected>`, `<optional>`, `<string_view>`, local `HX711` driver (`firmware/EDM/lib/HX711/HX711.h`) | `firmware/EDM/platformio.ini` |
| UI Panel Firmware | STM32F103C6 (`bluepill_f103c6`, Cortex-M3, 72 MHz HSE PLL), ARM GCC | `ststm32`, `stm32cube` (`stm32f1xx_hal.h`), `SPI1`, `I2C1`, external `ILI9225` TFT library interface, `MCP23017` driver (`firmware/UI/src/drivers/MCP23017.h`) | `firmware/UI/platformio.ini` |
| Host Companion Assets | Windows x64, Python 3.10 (Printrun 2.2.0) | Gettext localization catalogs (`ar`, `de`, `fr`, `hy`, `it`, `nl`) | `firmware/printrun-2.2.0_windows_x64_py3.10/locale/pronterface.pot` |
| Electronics EDA | Altium Designer, LightBurn | Custom schematic and PCB libraries (`hardware/lib/README.md`), Rezonit and PCBWay rules | `hardware/ControlBoard.PrjPcb`, `hardware/laser/top.lbrn2` |
| Mechanical CAD | KOMPAS-3D (`.a3d`, `.m3d`, `.cdw`, `.frw`), STL, DXF, LightBurn | Parametric 3D assemblies and 3D-printable parts | `blueprint/Сборка.a3d`, `blueprint/Пульт/Корпус EDM.lbrn2` |

Both PlatformIO configurations specify `upload_protocol = jlink`, `debug_tool = jlink`, and `upload_flags` referencing the PlatformIO J-Link package verification command script. `firmware/EDM/platformio.ini` sets `monitor_speed = 115200` and defines `HSE_VALUE=8000000U`.

## 3. Architecture, Directory Layout, and Module Structure

The control architecture decouples microsecond-sensitive power and motion control from slow SPI display updates using a dual-MCU topology connected over a full-duplex 9600-baud UART link. Each MCU executes a deterministic non-blocking cooperative superloop backed by DMA TX and interrupt-driven RX.

| Layer | Inspected File Paths | Core Responsibilities and Key Symbols |
| --- | --- | --- |
| EDM Core & Boot | `firmware/EDM/src/core.h`, `firmware/EDM/src/core.cpp`, `firmware/EDM/src/main.cpp`, `firmware/EDM/src/isr.cc` | Shared headers, SysTick microsecond clock (`HAL_GetTickUs`), 168 MHz PLL (`system_clock_init`), TIM8 feedback timer (`init_feedback`), `main`, and ISRs (`HardFault_Handler`, `SysTick_Handler`, `DMA1_Stream6_IRQHandler`, `USART2_IRQHandler`). |
| EDM Spark Generator | `firmware/EDM/src/spark.h`, `firmware/EDM/src/spark.cpp` | MOSFET gate ground pin and TIM channel 2 PWM pulse modulation (`spark_pwm_init`, `spark_pwm_start`, `spark_pwm_stop`, `spark_pwm_update`, `spark_set_t1_us`, `spark_set_t0_us`). |
| EDM Wire Tension | `firmware/EDM/src/tension.h`, `firmware/EDM/src/tension.cpp`, `firmware/EDM/lib/HX711/HX711.h`, `firmware/EDM/lib/HX711/HX711.cpp` | Differential feeder and brake PWM stepper drivers (`tension_init`, `tension_start`, `tension_stop`, `tension_process`, `update_head_speed`) and bit-banged 24-bit load-cell ADC (`hx711_t`). |
| EDM Motion Stack | `firmware/EDM/src/drivers/stepper_driver.h`, `firmware/EDM/src/drivers/stepper_driver.cc`, `firmware/EDM/src/motion/axis.h`, `firmware/EDM/src/motion/axis.cc`, `firmware/EDM/src/motion/motion_controller.h`, `firmware/EDM/src/motion/motion_controller.cc` | Layered motion control: non-blocking microsecond GPIO step generator (`stepper_driver_t`), signed step-position axis wrapper (`axis_t`), and queued 2-axis coordinator with feed lock (`motion_controller_t`). |
| EDM G-code Parser | `firmware/EDM/src/gcode-parser/gcode-parser.h`, `firmware/EDM/src/gcode-parser/gcode-parser.cc` | Allocation-free `std::string_view` parser (`gcode_parser_t`) decoding supported G and M words into `gcode_cmd_t` via `std::expected`. |
| EDM Telemetry | `firmware/EDM/src/telemetry.h`, `firmware/EDM/src/telemetry.cc` | Framed binary protocol over `USART2` with `DMA1_Stream6` TX and interrupt RX (`telemetry_init`, `telemetry_process`, `telemetry_get_rx_msg`, `telemetry_get_tx_msg`, `calc_checksum`). |
| UI Core & Boot | `firmware/UI/src/core.h`, `firmware/UI/src/main.cc`, `firmware/UI/src/isr.cc` | STM32F1 HAL includes, 72 MHz PLL (`system_clock_init`), `main`, and ISRs (`HardFault_Handler`, `SysTick_Handler`, `DMA1_Channel4_IRQHandler`, `USART1_IRQHandler`). |
| UI Display & Input | `firmware/UI/src/display.h`, `firmware/UI/src/display.cc`, `firmware/UI/src/controls.h`, `firmware/UI/src/controls.cc` | Time-sliced `ILI9225` page rendering (`display_init`, `display_process`, `draw_page_edm_status`, `draw_page_menu`, `draw_page_movement`, `draw_footer`, `switch_page`) and 50 ms debounced 6-button polling (`controls_init`, `controls_process`, `update_button_state`). |
| UI Telemetry & Bus Drivers | `firmware/UI/src/telemetry.h`, `firmware/UI/src/telemetry.cc`, `firmware/UI/src/periph/spi1.h`, `firmware/UI/src/periph/spi1.cc`, `firmware/UI/src/periph/i2c1.h`, `firmware/UI/src/periph/i2c1.cc`, `firmware/UI/src/drivers/MCP23017.h`, `firmware/UI/src/drivers/MCP23017.cc` | Peer UART telemetry over `USART1` and `DMA1_Channel4` with diagnostic counters (`telemetry_get_tx_counter`, `telemetry_get_rx_counter`, `telemetry_get_desync_counter`, `telemetry_get_sync_state`), blocking `SPI1` writes (`spi1_init`, `spi1_write`), `I2C1` register IO (`i2c1_init`, `i2c1_write8`, `i2c1_read8`), and `MCP23017` Port A input driver (`mcp23017_init`, `mcp23017_read_porta`). |
| Hardware & Blueprints | `hardware/Main.SchDoc`, `hardware/PCB.PcbDoc`, `hardware/lib/PCBWayGerbers.OutJob`, `hardware/lib/MyRezonitRules.RUL`, `blueprint/Сборка.a3d`, `blueprint/Головка/Головка в сборе.a3d`, `blueprint/Система перемотки проволоки/Система перемотки проволоки (сборка).a3d`, `blueprint/Система перекачки жидкости/Циклон.m3d`, `blueprint/Пульт/Корпус электроники.a3d` | Control board schematic and PCB layout, Gerber and DRC rule sets, mechanical gantry, wire tension head, rewinding spool, dielectric filtration loop, and operator console enclosure. |

## 4. Entry Points and Execution Flow

Both firmware images boot via STM32Cube startup vectors into C++ `main()` with no operating system scheduler.

**EDM Firmware Startup (`firmware/EDM/src/main.cpp`)**:
1. `HAL_Init()` initializes Flash prefetch, NVIC priority grouping, and 1 kHz `SysTick`.
2. `system_clock_init()` enables PWR clock, sets `PWR_REGULATOR_VOLTAGE_SCALE1`, starts 8 MHz HSE, and locks PLL (`PLLM=8`, `PLLN=336`, `PLLP=2`, `PLLQ=7`) to run SYSCLK at 168 MHz and USB and SDIO clocks at 48 MHz.
3. Peripheral initialization executes in strict dependency order: `telemetry_init()` -> `tension_init()` -> `tension_start()` -> `spark_pwm_init()` -> `init_feedback()` -> `motion_controller.init()`.
4. The infinite superloop services `telemetry_process()`, applies consumed `rx_msg_t` operator commands (`telemetry_get_rx_msg`), updates `tension_process()`, evaluates TIM8 gap feedback to lock or unlock feed, and advances `motion_controller.process()`.

**UI Firmware Startup (`firmware/UI/src/main.cc`)**:
1. `HAL_Init()` and `system_clock_init()` configure 8 MHz HSE with `RCC_PLL_MUL9` for 72 MHz SYSCLK.
2. Initializes `display_init()` (which brings up `SPI1` and `ILI9225`), `telemetry_init()` (`USART1` + `DMA1_Channel4` + 1-byte RX IT), and `controls_init()` (6 pull-up GPIO buttons).
3. The infinite superloop calls `display_process()`, `controls_process()`, and `telemetry_process()` sequentially.

```text
[STM32F407VE EDM MCU]                           [STM32F103C6 UI MCU]
main() -> HAL_Init -> system_clock_init(168MHz) main() -> HAL_Init -> system_clock_init(72MHz)
  -> telemetry_init()   [USART2 + DMA1_S6]        -> display_init()   [SPI1 + ILI9225]
  -> tension_init() -> tension_start() [HX711]    -> telemetry_init() [USART1 + DMA1_Ch4]
  -> spark_pwm_init() -> init_feedback() [TIM8]   -> controls_init()  [6 GPIO buttons]
  -> motion_controller.init() [X, Y steppers]
  |                                               |
  v Superloop + ISRs (SysTick, USART2, DMA1_S6)   v Superloop + ISRs (SysTick, USART1, DMA1_Ch4)
  +-- telemetry_process() <--- 9600 8N1 UART ---> +-- telemetry_process() (20 Hz TX, 500ms WD)
  +-- tension_process()   (20-sample HX711)       +-- controls_process()  (50ms debounce)
  +-- motion_controller.process() (X, Y steps)    +-- display_process()   (time-sliced TFT)
```

## 5. Core Data Models, Schemas, and State

All runtime state resides in statically allocated module globals or singleton C++ objects, enforcing bounded memory usage across both MCUs (critical on the 10 KB RAM STM32F103C6).

### 5.1 EDM Motion, Stepper, and G-code Models

```cpp
// firmware/EDM/src/motion/motion_controller.h & axis.h & stepper_driver.h
class motion_controller_t {
public:
    struct motion_t {
        enum type_t { ABSOLUTE, RELATIVE } type;
        int32_t x;
        int32_t y;
    };
    // Circular queue state: m_queue[QUEUE_SIZE], m_queue_head, m_queue_tail, m_queue_size
    // Execution state: m_is_busy, m_is_locked, m_current_motion, m_x_axis, m_y_axis
};

// firmware/EDM/src/gcode-parser/gcode-parser.h
enum class gcode_code_t { G0, G1, G28, G90, G91, G92, M0, M2, M3, M5, M7, M8, M9, M30 };
struct gcode_cmd_t {
    gcode_code_t code;
    // Optional parsed axis and parameter floats (e.g., X, Y, F) populated per command
};
class gcode_parser_t {
public:
    using result_t = std::expected<gcode_cmd_t, bool>;
    result_t parse_line(std::string_view input) const;
};
```

**Motion State Invariants**:
- `stepper_driver_t`: `m_is_step_active == false` implies `STEP` pin is low and `is_step_done() == true`. When active, `m_step_pin_state == true` indicates the `m_t1_time_us` high pulse phase; `false` indicates the `m_t0_time_us` low recovery phase.
- `axis_t`: `m_position` increments by `1` on forward `step()` and decrements by `1` on reverse `step()`. `is_target_reached()` holds iff `m_position == m_target`. `axis_t::init()` resets both to `0` and energizes the driver (`set_power_state(true)`).
- `motion_controller_t`: `0 <= m_queue_size <= QUEUE_SIZE`, with `m_queue_tail == (m_queue_head + m_queue_size) % QUEUE_SIZE`. When `m_is_locked == true`, queued motions remain active (`m_is_busy` preserved) while stepping pauses.

### 5.2 Spark, Tension, Telemetry, and UI State Models

```cpp
// firmware/UI/src/controls.h & controls.cc
struct button_t {
    GPIO_TypeDef* gpio_port;
    uint16_t      gpio_pin;
    uint8_t       state;      // Debounced raw GPIO level (0 = pressed, 1 = released)
    uint8_t       last_state; // Most recent raw sample
    uint32_t      timer;      // HAL_GetTick() ms at last transition
};
struct controls_state_t {
    bool btn_start_stop, btn_left, btn_down, btn_center, btn_right, btn_up;
};

// firmware/UI/src/display.cc
enum ui_page_t { PAGE_EDM_STATUS, PAGE_MENU, PAGE_MOVEMENT };
```

| Domain | Module Files | Key State Fields and Invariants |
| --- | --- | --- |
| Spark PWM | `firmware/EDM/src/spark.cpp` | `g_spark_t1_us >= 1` (on-time us), `g_spark_t0_us >= 100` (off-time us), `g_spark_freq = 1000000 / (t1 + t0)` Hz, `g_is_enabled` guards idempotent start and stop. |
| Wire Tension | `firmware/EDM/src/tension.cpp`, `firmware/EDM/lib/HX711/HX711.cpp` | `g_feeder_period_us >= 2`, `g_brake_period_us >= 2` (clamped to `0..UINT16_MAX` in telemetry getters), `g_tension_bins` (converted via `abs(g_tension_bins) / TENSION_SCALE`), `g_is_enabled`, 20-sample accumulator (`s_tension_acc`, `s_tension_acc_n`), `hx711_t` gain clock count (`128 -> 1`, `64 -> 3`, `32 -> 2`) and signed offset. |
| Bidirectional Telemetry | `firmware/EDM/src/telemetry.h`, `firmware/EDM/src/telemetry.cc`, `firmware/UI/src/telemetry.h`, `firmware/UI/src/telemetry.cc` | Symmetric packed structs: EDM `tx_msg_t` binary-matches UI `rx_msg_t` (reporting spark timing, tension grams, motor periods, axis status, and active state); UI `tx_msg_t` binary-matches EDM `rx_msg_t` (carrying `edm_status` boolean toggle, parameter setpoints, and one-shot `cmd` enum containing `CMD_NONE`). Runtime link state tracks `g_tx_ready`, `g_is_connected`, `g_is_sync_lost`, `g_rx_bytes_count`, `g_rx_counter`, `g_tx_counter`, and `g_desync_counter`. |
| UI Navigation | `firmware/UI/src/display.cc` | Active `g_page` (`ui_page_t`), menu cursor `g_menu_item_idx` (reset to `0` on `switch_page`), button edge-release latch `is_buttons_release`, and per-page `s_call_counter` render phase counters. |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This system exposes hardware peripheral pins, a binary inter-MCU UART protocol, an embedded G-code text grammar, a local physical operator interface, and a J-Link SWD debug interface. No HTTP server, network endpoints, or CLI runtime binaries exist on the MCUs.

### 6.1 Hardware Pinout and Peripheral Interface

| MCU | Subsystem | Pins and Alternate Functions | Peripheral, Mode, and Electrical Contract |
| --- | --- | --- | --- |
| STM32F407VE (EDM) | Telemetry UART | `PA2` (TX, `GPIO_AF7_USART2`, no pull), `PA3` (RX, `GPIO_AF7_USART2`, pull-up) | `USART2` 9600 baud, 8N1, oversampling 16; `DMA1_Stream6` Channel 4 TX; RX interrupt 1 byte. |
| STM32F407VE (EDM) | Spark PWM | `PA0` (`MOSFET_GATE_GND_PIN`, output low), `PA1` (`MOSFET_GATE_CTRL_PIN`, AF PP very high speed) | `g_spark_htim` `TIM_CHANNEL_2`, 1 us timer resolution, ARR = `t1 + t0`, CCR = `t1`. |
| STM32F407VE (EDM) | Gap Feedback | `FEEDBACK_PORT` + `FEEDBACK_PIN` (`GPIO_AF3_TIM8`, very high speed) | `TIM8` up-counter, `Prescaler = 167` (1 us per tick at 168 MHz APB2), `Period = 0xFFFF`. |
| STM32F407VE (EDM) | Wire Tension | `PD11` (`HEAD_FEEDER_EN_PIN`), `PD12` (`HEAD_FEEDER_STEP_PIN`), `HEAD_BRAKE_EN_PIN`, `HX711` `DOUT` (input pull-up) and `SCK` (output PP) | Active-low `EN` (`RESET` = enabled); feeder `g_head_feeder_htim` `TIM_CHANNEL_1` and brake `g_head_brake_htim` `TIM_CHANNEL_4` at 50% duty cycle; HX711 24-bit serial bit-bang. |
| STM32F407VE (EDM) | X and Y Steppers | Shared `EN`: `PA8`; X `DIR`: `PA12`, `STEP`: `PA11`; Y `DIR`: `PA10`, `STEP`: `PA9` | Active-low shared `EN`; software-timed `STEP` pulses via `HAL_GetTickUs()`. |
| STM32F103C6 (UI) | Telemetry UART | `PA9` (TX, AF PP), `PA10` (RX, AF input pull-up) | `USART1` 9600 baud, 8N1, oversampling 16; `DMA1_Channel4` TX; RX interrupt 1 byte. |
| STM32F103C6 (UI) | TFT Display | `PA5` (`SPI1_SCK`), `PA7` (`SPI1_MOSI`) plus control GPIOs | `SPI1` 8-bit full-duplex master, Mode 0 (`CPOL=0`, `CPHA=0`), 100 ms TX timeout, drives 176x220 `ILI9225`. |
| STM32F103C6 (UI) | I2C Expander | `I2C1` bus (`hi2c1`) | 8-bit register read and write (`10 ms` timeout) targeting `MCP23017` (`MCP23017_ADDRESS`, `MCP_IODIRA=0xFF`, `MCP_GPPUA=0xFF`, `MCP_GPIOA`). |
| STM32F103C6 (UI) | Operator Panel | 6 active-low pull-up GPIO inputs (`g_buttons`) | Mapped to `btn_start_stop`, `btn_left`, `btn_down`, `btn_center`, `btn_right`, `btn_up`; 50 ms software debounce. |

### 6.2 Inter-MCU Binary UART Telemetry Protocol

Both `firmware/EDM/src/telemetry.cc` and `firmware/UI/src/telemetry.cc` implement the same symmetric framed protocol over 9600 baud 8N1 UART:

| Field | Size | Specification |
| --- | --- | --- |
| Start Marker | 1 byte | Fixed `0xAA` framing preamble. |
| Payload | `sizeof(tx_msg_t)` (< 256 bytes) | Packed little-endian struct (`tx_msg_t` on sender equals `rx_msg_t` on receiver). |
| Checksum | 2 bytes (`uint16_t`) | Unsigned 16-bit arithmetic byte sum computed by `calc_checksum(p, size)`. |
| Stop Marker | 1 byte | Fixed `STOP_MARKER` trailer byte used for end-of-frame validation and resync boundary detection. |

- **TX Cadence**: Every `50 ms` (20 Hz) via DMA when `g_tx_ready == true`; `g_tx_ready` clears on launch and resets in `HAL_UART_TxCpltCallback`.
- **Link Watchdog**: Every `> 500 ms`, `g_is_connected = (s_prev_rx_counter != g_rx_counter)`.
- **Link Diagnostics (UI Footer)**: `draw_footer()` renders a divider at `y = 205` and status prefix at `y = 210` colored Red (disconnected), Yellow (connected with `telemetry_get_sync_state() == true`), or Green (connected and synced), followed by decimal `TX`, `RX`, and desync counters.

### 6.3 G-code Command Grammar (`firmware/EDM/src/gcode-parser/gcode-parser.cc`)

`gcode_parser_t::parse_line(std::string_view input)` accepts single ASCII lines, ignores leading spaces, matches case-insensitive `G` or `M` prefixes followed by an unsigned decimal integer, and returns `std::expected<gcode_cmd_t, bool>` (error value `std::unexpected(false)` on empty line, unknown command, or malformed number).

| Command | Category | Semantics in Wire EDM Domain | Parameters |
| --- | --- | --- | --- |
| `G0`, `G1` | Motion | Rapid positioning (`G0`) and controlled linear cutting feed (`G1`). | Whitespace-separated axis and feed float tokens parsed via `parse_float`. |
| `G28` | Homing | Return axes to machine origin. | Optional axis tokens. |
| `G90`, `G91`, `G92` | Coordinates | Absolute positioning (`G90`), relative positioning (`G91`), coordinate offset override (`G92`). | Optional coordinate float tokens for `G92`. |
| `M0`, `M2`, `M30` | Program Control | Program pause (`M0`), program end (`M2`), end and rewind (`M30`). | None (trailing whitespace skipped). |
| `M3`, `M5` | Discharge Control | Enable (`M3`) and disable (`M5`) EDM spark generator or wire head. | None. |
| `M7`, `M8`, `M9` | Dielectric Fluid | Enable mist (`M7`) or flood (`M8`) dielectric pump; disable fluid pump (`M9`). | None. |

### 6.4 Operator Panel Interaction (`firmware/UI/src/display.cc`)

- **`PAGE_EDM_STATUS`**: Header `"STATUS      RX    TX"`; displays received EDM telemetry against outgoing UI targets. `btn_start_stop` toggles `telemetry_get_tx_msg()->edm_status`; `btn_center` switches to `PAGE_MENU`; `btn_down` and `btn_up` navigate adjustable fields (`g_menu_item_idx`).
- **`PAGE_MENU`**: Header `"MAIN MENU"`; highlights active selection with `"-> "` prefix (including `MAIN_MENU_ITEM_EDM_STATUS` `"-> EDM STATUS"` and manual movement entry).
- **`PAGE_MOVEMENT`**: Header `"MOVEMENT"`; renders a four-way directional cross around `x = 88`, coloring active pressed axes (`u`, `d`, `l`, `r`) in `ILI9225_COLOR_YELLOW` and idle segments in `ILI9225_COLOR_WHITE`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Race-Free Microsecond Clock (`HAL_GetTickUs`)

`firmware/EDM/src/core.cpp` synthesizes a monotonic 64-bit microsecond clock from 1 ms `HAL_GetTick()` and the 24-bit down-counting Cortex-M SysTick counter. To prevent a 1000 us glitch when SysTick wraps between reading `HAL_GetTick()` and `SysTick->VAL`, the reads repeat until `HAL_GetTick()` is unchanged across the snapshot:

```cpp
uint64_t HAL_GetTickUs(void) {
    uint64_t ticks = 0, value = 0, load = 0;
    do {
        ticks = HAL_GetTick();
        value = SysTick->VAL;
        load  = SysTick->LOAD;
    } while (ticks != HAL_GetTick());
    return (ticks * 1000) + ((load - value) * 1000 / (load + 1));
}
```

### 7.2 Non-Blocking Stepper Pulse FSM and Queued 2-Axis Motion

`stepper_driver_t` generates non-blocking pulses without busy waits by polling `HAL_GetTickUs()` inside `process()`. `motion_controller_t` wraps two `axis_t` instances over a fixed ring buffer and advances synchronized X and Y steps unless paused via `lock()`.

```cpp
// stepper_driver_t::process() — two-phase pulse FSM
void stepper_driver_t::process() {
    if (!m_is_step_active) return;
    if (m_step_pin_state) {
        if (HAL_GetTickUs() - m_start_t1_us >= m_t1_time_us) {
            HAL_GPIO_WritePin(m_step_port, m_step_pin, GPIO_PIN_RESET);
            m_start_t0_us = HAL_GetTickUs();
            m_step_pin_state = false;
        }
    } else if (HAL_GetTickUs() - m_start_t0_us >= m_t0_time_us) {
        m_is_step_active = false; // is_step_done() now true
    }
}

// motion_controller_t::process() — queue dispatch and lock-aware stepping
void motion_controller_t::process() {
    m_x_axis.process();
    m_y_axis.process();
    if (!m_is_busy) {
        motion_t motion;
        if (!dequeue_motion(&motion)) return;
        start_new_motion(motion); // sets ABSOLUTE or RELATIVE targets, initializes linear DDA
    }
    if (m_x_axis.is_target_reached() && m_y_axis.is_target_reached()) {
        m_is_busy = false;
    } else if (!m_is_locked && m_x_axis.is_ready() && m_y_axis.is_ready()) {
        // Advance dominant and minor axes via Bresenham error accumulator calling axis_t::step()
    }
}
```

`start_new_motion` maps `ABSOLUTE` directly to `set_target(motion.x)` and `set_target(motion.y)`, and `RELATIVE` to `get_position() + delta`. Zero-length moves return immediately without setting `m_is_busy`.

### 7.3 Spark PWM Modulation and Gap Feedback

- `spark_set_t1_us(t)` enforces `t >= 1` us; `spark_set_t0_us(t)` enforces `t >= 100` us (minimum dielectric deionization pause, bounding maximum pulse frequency to `9,900 Hz`).
- `spark_pwm_update()` computes `g_spark_freq = 1'000'000UL / (t1 + t0)`, updates the timer autoreload register to `t1 + t0`, and updates `TIM_CHANNEL_2` compare register to `t1`.
- `spark_pwm_start()` is idempotent, forces an initial `spark_pwm_update()`, and starts `TIM_CHANNEL_2` PWM; `spark_pwm_stop()` halts PWM output cleanly.
- `init_feedback()` configures `TIM8` at 1 MHz (`Prescaler = 167`) to measure spark-gap feedback events from `FEEDBACK_PIN`, which the main loop uses to govern `motion_controller.lock()` and `unlock()` during short-circuit or high-discharge intervals.

### 7.4 Closed-Loop Wire Tension Regulation and HX711 Acquisition

`hx711_t::read()` disables all maskable interrupts (`__disable_irq()`) across the 24 data clock pulses plus `m_gain` (1, 2, or 3) channel-select pulses. Protecting this sequence prevents an ISR from stretching `PD_SCK` high beyond `60 us`, which would force the HX711 into power-down mode, trigger a fresh conversion, hold `DOUT` high, and corrupt remaining bits to `1`.

```cpp
// tension_process() and update_head_speed() — 20-sample averaged tension servo
void tension_process() {
    if (g_tension_sensor.is_ready()) {
        int32_t s24 = -g_tension_sensor.read(); // invert load-cell polarity
        if (s24 < 0) s24 = 0;                   // reject reverse load direction
        s_tension_acc += s24;
        s_tension_acc_n++;
    }
    if (s_tension_acc_n >= 20) {
        g_tension_bins = s_tension_acc / s_tension_acc_n;
        s_tension_acc = 0; s_tension_acc_n = 0;
        if (g_is_enabled) {
            // Adjust differential g_feeder_period_us and g_brake_period_us toward target tension
            update_head_speed(); // clamps periods >= 2 us; sets ARR = period, CCR = period / 2
        }
    }
}
```

`tension_start()` updates periods before enabling both active-low driver `EN` pins (`GPIO_PIN_RESET`) and starting feeder `TIM_CHANNEL_1` and brake `TIM_CHANNEL_4`; `tension_stop()` raises both `EN` pins (`GPIO_PIN_SET`) and stops both PWM timers.

### 7.5 Interrupt-Driven UART Framing, Resync, and Concurrency

Both MCUs share identical RX state machine and error-recovery semantics:
1. On startup, `telemetry_init()` arms `HAL_UART_Receive_IT` for 1 byte (`g_rx_byte`).
2. Inside `HAL_UART_RxCpltCallback`:
   - If `g_is_sync_lost` is `true`, incoming bytes are discarded until `g_rx_byte == STOP_MARKER`, which clears `g_rx_bytes_count = 0` and sets `g_is_sync_lost = false` so the next byte must be `0xAA`.
   - When synchronized, byte `0` must equal `0xAA` (else mark `g_is_sync_lost = true` and increment `g_desync_counter`). Subsequent bytes populate the RX buffer until payload, 2-byte checksum, and `STOP_MARKER` arrive.
   - Upon full frame receipt, verifies `STOP_MARKER` and `calc_checksum(payload, sizeof(rx_msg_t))`; on match, commits `g_rx_msg` and increments `g_rx_counter`. Always re-arms 1-byte `HAL_UART_Receive_IT`.
3. `telemetry_get_rx_msg(rx_msg_t* msg)` executes under `__disable_irq()` and `__enable_irq()` to guarantee atomic struct reads against the UART RX ISR. On EDM (`firmware/EDM/src/telemetry.cc`), it additionally resets `g_rx_msg.cmd = rx_msg_t::CMD_NONE` to enforce exact-once command execution.

### 7.6 Time-Sliced Display Rendering and Button Debouncing

- `controls_process()` iterates `g_buttons`; `update_button_state()` restarts a per-button `HAL_GetTick()` timer whenever raw GPIO input differs from `last_state` and updates `state` only after `> 50 ms` of stability. Logical states invert raw pull-up levels (`!state`).
- `display_process()` enforces edge-triggered actions via `is_buttons_release` (requiring all buttons released before honoring the next press).
- Each `draw_page_*` routine uses a `static uint32_t s_call_counter` to paint headers and horizontal borders on call `1` and incrementally paint widgets on subsequent superloop passes, capping per-tick blocking time of `spi1_write` so button polling and 20 Hz telemetry remain responsive.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Parameter | Value | Defining File | Notes |
| --- | --- | --- | --- |
| `HSE_VALUE` | `8000000U` (8 MHz) | `firmware/EDM/platformio.ini` | Feeds 168 MHz PLL on EDM and 72 MHz PLL on UI. |
| C++ Standard (EDM) | `-std=gnu++23` | `firmware/EDM/platformio.ini` | Required for `std::expected` in `firmware/EDM/src/gcode-parser/gcode-parser.h`. |
| Serial Telemetry | `9600` baud, `8N1`, `50 ms` TX, `500 ms` WD | `firmware/EDM/src/telemetry.cc`, `firmware/UI/src/telemetry.cc` | Must match on both MCUs; monitor speed in `firmware/EDM/platformio.ini` is `115200`. |
| `TIM8` Prescaler | `167` | `firmware/EDM/src/main.cpp` | `168 MHz / (167 + 1) = 1 MHz` (1 us per tick); ignore stale inline comment `83`. |
| Spark Floors | `t1 >= 1 us`, `t0 >= 100 us` | `firmware/EDM/src/spark.cpp` | Prevents MOSFET continuous-on thermal runaway. |
| Tension Window & Floor | 20 HX711 samples; PWM period `>= 2 us` | `firmware/EDM/src/tension.cpp` | `TENSION_SCALE` converts ADC bins to grams. |
| Button Debounce | `> 50 ms` | `firmware/UI/src/controls.cc` | Applied per GPIO button in `update_button_state`. |
| UI `libdeps_dir` | Hardcoded Windows VS Code path | `firmware/UI/platformio.ini` | Override to relative `lib` for cross-platform builds. |

### 8.2 Error Taxonomy and Edge Cases

- **Fatal Boot and CPU Faults**: `HardFault_Handler` on both MCUs, `HAL_RCC_OscConfig` failures in `system_clock_init`, and `HAL_UART_Init` failures trap in `while (true)` infinite loops for debugger inspection via J-Link.
- **UART Hardware Errors**: `HAL_UART_ErrorCallback` clears `ORE`, `FE`, `NE`, and `PE` flags via `__HAL_UART_CLEAR_FLAG` on STM32F4 (`firmware/EDM/src/telemetry.cc`) and `__HAL_UART_CLEAR_PEFLAG` on STM32F1 (`firmware/UI/src/telemetry.cc`), zeroes `g_rx_bytes_count`, re-arms `HAL_UART_Receive_IT`, sets `g_is_sync_lost = true`, and increments `g_desync_counter`.
- **Checksum Index Width Bug**: `calc_checksum` declares `uint16_t size` but iterates with `uint8_t i`, which would loop forever if `size >= 256`. Keep telemetry payloads strictly under `256` bytes or widen `i` to `uint16_t`.
- **Unstuffed Resync Marker**: Because payloads are not byte-stuffed, a payload byte matching `STOP_MARKER` during resync can trigger a false start-of-frame attempt; the `0xAA` and checksum checks reject it and re-enter resync.
- **Shared X and Y Enable Pin**: `motion_controller_t` passes `GPIOA, GPIO_PIN_8` to both `m_x_driver` and `m_y_driver`; calling `set_power_state(false)` on one axis de-energizes both motors.
- **UI Page Counter Reset Hazard**: `switch_page()` clears the LCD (`ili9225_clear()`) and resets `g_menu_item_idx`, whereas `draw_page_*` functions hold local `static uint32_t s_call_counter`. Reimplementations must reset the active page's draw phase on `switch_page()` so revisited pages redraw their static headers.
- **HX711 vs UART Interrupt Latency**: Disabling IRQs during `hx711_t::read()` is safe at 9600 baud (~1.04 ms per byte), but raising telemetry baud rate above 57600 risks UART overrun errors unless HX711 reads stay under one byte period.
- **Dormant MCP23017 Path**: `firmware/UI/src/drivers/MCP23017.cc` and `firmware/UI/src/periph/i2c1.cc` are compiled and included by `firmware/UI/src/controls.cc`, though active button reads currently sample direct STM32 GPIOs.
- **Deployment and Fabrication**: Flash both MCUs via J-Link with mandatory verify enabled. Manufacture the control board using `hardware/ControlBoard.PrjPcb`, `hardware/Main.SchDoc`, `hardware/PCB.PcbDoc`, `hardware/lib/MyRezonitRules.RUL`, and `hardware/lib/PCBWayGerbers.OutJob`; fabricate mechanical parts from `blueprint/Сборка.a3d`, STL exports such as `blueprint/Головка/Кронштейн тефлоновой трубки.stl` and `blueprint/Система перекачки жидкости/Магнитный фильтр (основа).stl`, and laser plans `hardware/laser/top.lbrn2` and `blueprint/Пульт/Корпус EDM.lbrn2`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Flash, and Verification Commands

```bash
# Build EDM core firmware (STM32F407VE, GCC 14.2.1, GNU C++23)
pio run --project-conf firmware/EDM/platformio.ini -e stm32_f407_jlink

# Flash EDM firmware via J-Link with verification
pio run --project-conf firmware/EDM/platformio.ini -e stm32_f407_jlink -t upload

# Build and flash UI panel firmware (STM32F103C6 Blue Pill)
pio run --project-conf firmware/UI/platformio.ini -e stm32_f103c6_jlink
pio run --project-conf firmware/UI/platformio.ini -e stm32_f103c6_jlink -t upload

# Optional serial monitor at EDM configured baud
pio device monitor --project-conf firmware/EDM/platformio.ini -e stm32_f407_jlink
```

No automated unit-test suite exists in the repository. Validate reimplementations with: (1) host-compiled C++23 unit tests exercising `gcode_parser_t::parse_line` across all 14 G and M codes, signed floats, whitespace, and malformed tokens; (2) oscilloscope verification of `PA1` spark PWM (`t1 >= 1 us`, `t0 >= 100 us`), feeder `PD12` and brake 50% duty PWM, and X and Y `STEP` pulse widths; (3) HX711 weight calibration against `TENSION_SCALE`; and (4) UART cable-disconnect stress testing confirming UI footer transitions from Green to Red after 500 ms and automatic resync upon reconnection.

### 9.2 Ordered Reimplementation Roadmap

1. **Clock and Timebase Foundations**: Implement 168 MHz (STM32F407VE) and 72 MHz (STM32F103C6) PLL startup, SysTick ISRs, and race-free `HAL_GetTickUs()`.
2. **Symmetric Telemetry Layer**: Define shared packed `tx_msg_t` and `rx_msg_t` wire layouts; implement `USART2`+`DMA1_Stream6` (EDM) and `USART1`+`DMA1_Channel4` (UI) with `0xAA` framing, 16-bit checksum, `STOP_MARKER` resync, 50 ms TX, 500 ms watchdog, and IRQ-safe message getters.
3. **Spark PWM and TIM8 Feedback**: Bring up `PA0` ground reference, `PA1` `TIM_CHANNEL_2` PWM with `t1 >= 1 us` and `t0 >= 100 us` clamps, and 1 MHz `TIM8` feedback capture.
4. **HX711 and Wire Tension Loop**: Implement IRQ-masked `hx711_t::read()` bit-banging, 20-sample polarity-clamped averaging, and differential feeder (`PD11`, `PD12`) and brake stepper PWM control.
5. **Motion Stack and G-code Parser**: Build `stepper_driver_t`, `axis_t`, and `motion_controller_t` (`PA8`..`PA12`) with ring buffer and `lock()` support; add allocation-free `gcode_parser_t`.
6. **UI Peripherals and Controls**: Implement `SPI1` Mode 0, `I2C1` + `MCP23017`, `ILI9225` primitives, and 50 ms debounced 6-button input state (`controls_state_t`).
7. **Time-Sliced UI State Machine**: Implement `PAGE_EDM_STATUS`, `PAGE_MENU`, `PAGE_MOVEMENT`, edge-latched button dispatch, resettable draw-phase counters, and the diagnostic footer.

### Grounded Source Provenance

- **Build & Repo Files**: `README.md`, `LICENSE`, `.gitignore`, `firmware/EDM/platformio.ini`, `firmware/UI/platformio.ini`.
- **EDM Firmware**: `firmware/EDM/src/core.h`, `firmware/EDM/src/core.cpp` (`HAL_GetTickUs`), `firmware/EDM/src/main.cpp` (`main`, `system_clock_init`, `init_feedback`), `firmware/EDM/src/isr.cc` (`HardFault_Handler`, `SysTick_Handler`, `DMA1_Stream6_IRQHandler`, `USART2_IRQHandler`), `firmware/EDM/src/spark.h`, `firmware/EDM/src/spark.cpp` (`spark_pwm_init`, `spark_pwm_start`, `spark_pwm_stop`, `spark_pwm_update`, `spark_set_t1_us`, `spark_set_t0_us`, `spark_get_t1_us`, `spark_get_t0_us`, `spark_get_freq`, `spark_is_enabled`), `firmware/EDM/src/tension.h`, `firmware/EDM/src/tension.cpp` (`tension_init`, `tension_start`, `tension_stop`, `tension_process`, `tension_get_feeder_period_us`, `tension_get_brake_period_us`, `tension_get_tension_g`, `update_head_speed`), `firmware/EDM/src/telemetry.h`, `firmware/EDM/src/telemetry.cc` (`tx_msg_t`, `rx_msg_t`, `telemetry_init`, `telemetry_process`, `telemetry_get_rx_msg`, `telemetry_get_tx_msg`, `telemetry_get_connection_state`, `usart2_init`, `usart2_gpio_init`, `calc_checksum`, `HAL_UART_TxCpltCallback`, `HAL_UART_RxCpltCallback`, `HAL_UART_ErrorCallback`), `firmware/EDM/lib/HX711/HX711.h`, `firmware/EDM/lib/HX711/HX711.cpp` (`hx711_t`), `firmware/EDM/src/drivers/stepper_driver.h`, `firmware/EDM/src/drivers/stepper_driver.cc` (`stepper_driver_t`), `firmware/EDM/src/motion/axis.h`, `firmware/EDM/src/motion/axis.cc` (`axis_t`), `firmware/EDM/src/motion/motion_controller.h`, `firmware/EDM/src/motion/motion_controller.cc` (`motion_controller_t`, `motion_t`, `type_t`), `firmware/EDM/src/gcode-parser/gcode-parser.h`, `firmware/EDM/src/gcode-parser/gcode-parser.cc` (`gcode_code_t`, `gcode_cmd_t`, `gcode_parser_t`).
- **UI Firmware**: `firmware/UI/src/core.h`, `firmware/UI/src/main.cc` (`main`, `system_clock_init`), `firmware/UI/src/isr.cc` (`HardFault_Handler`, `SysTick_Handler`, `DMA1_Channel4_IRQHandler`, `USART1_IRQHandler`), `firmware/UI/src/controls.h`, `firmware/UI/src/controls.cc` (`button_t`, `controls_state_t`, `controls_init`, `controls_process`, `controls_get_state`, `update_button_state`), `firmware/UI/src/display.h`, `firmware/UI/src/display.cc` (`ui_page_t`, `display_init`, `display_process`, `draw_footer`, `draw_page_edm_status`, `draw_page_menu`, `draw_page_movement`, `switch_page`), `firmware/UI/src/telemetry.h`, `firmware/UI/src/telemetry.cc` (`rx_msg_t`, `tx_msg_t`, `telemetry_init`, `telemetry_process`, `telemetry_get_rx_msg`, `telemetry_get_tx_msg`, `telemetry_get_rx_counter`, `telemetry_get_tx_counter`, `telemetry_get_desync_counter`, `telemetry_get_sync_state`, `telemetry_get_connection_state`, `usart1_init`, `usart1_gpio_init`), `firmware/UI/src/drivers/MCP23017.h`, `firmware/UI/src/drivers/MCP23017.cc` (`mcp23017_init`, `mcp23017_read_porta`), `firmware/UI/src/periph/i2c1.h`, `firmware/UI/src/periph/i2c1.cc` (`i2c1_init`, `i2c1_write8`, `i2c1_read8`), `firmware/UI/src/periph/spi1.h`, `firmware/UI/src/periph/spi1.cc` (`spi1_init`, `spi1_write`).
- **Hardware, Blueprints, and Host Assets**: `hardware/ControlBoard.PrjPcb`, `hardware/Main.SchDoc`, `hardware/PCB.PcbDoc`, `hardware/laser/top.lbrn2`, `hardware/lib/README.md`, `hardware/lib/MyRezonitRules.RUL`, `hardware/lib/PCBWayGerbers.OutJob`, `blueprint/Сборка.a3d`, `blueprint/Головка/Головка в сборе.a3d`, `blueprint/Головка/Кронштейн тефлоновой трубки.stl`, `blueprint/Система перемотки проволоки/Система перемотки проволоки (сборка).a3d`, `blueprint/Система перекачки жидкости/Циклон.m3d`, `blueprint/Система перекачки жидкости/Магнитный фильтр (основа).stl`, `blueprint/Пульт/Корпус электроники.a3d`, `blueprint/Пульт/Корпус EDM.lbrn2`, `firmware/printrun-2.2.0_windows_x64_py3.10/locale/pronterface.pot`.