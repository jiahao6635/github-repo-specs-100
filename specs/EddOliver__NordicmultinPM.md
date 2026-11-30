# EddOliver/NordicmultinPM — Reimplementation Specification

- **Rank**: 67
- **Repository**: `EddOliver/NordicmultinPM`
- **URL**: https://github.com/EddOliver/NordicmultinPM
- **Commit / Snapshot**: `4da1fb4a3d1dab597f8c69da6ffb6ea362168c42` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`EddOliver/NordicmultinPM` evaluates the Nordic Semiconductor nPM1100 Evaluation Kit (nPM1100-EK) as a regulated 3 V power supply across three distinct battery-powered IoT workloads running on a single standardized carrier board: the Seeed Studio XIAO BLE (Nordic nRF52840, Arm Cortex-M4F). Reusing one base hardware platform enables direct current-consumption comparisons via a Nordic Power Profiler Kit II (PPK II) configured in Ampere Meter mode.

The repository covers three concrete firmware and power-profiling workloads documented in `README.md`:

- **EKG**: Continuous 100 Hz SPI electrocardiogram acquisition via custom dry electrodes (copper plate, silver conductive ink, external snap) streaming 8-bit unsigned samples over BLE GATT (`0x2a37`), profiled over 2 minutes (`EKG/ppk-data-logger.ppk`).
- **Illegal Logging and Fire Detector**: Embedded acoustic AI classification (human voice, chainsaw, ambient sound) from an analog microphone using an exported Edge Impulse `int8` convolutional model (`XIAO_inferencing`), paired with a TVOC gas sensor and Helium LoRaWAN uplink, profiled over 3 minutes (`Illegal Logging and Fire Detector/project.ino`, `Illegal Logging and Fire Detector/ppk-data-logger.ppk`).
- **AgroNordic**: Plant health telemetry reading Grove Soil Moisture and Grove SHT40 temperature and humidity sensors over BLE to a gateway, profiled over 3 minutes (`AgroNordic/project.ino`, `AgroNordic/ppk-data-logger.ppk`).

**Explicit non-goals**: Custom integrated PCB layout, cloud backend dashboards, mobile receiver applications, and online model training pipelines are outside repository scope.

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 1,052 total files (~18.57 MB of code: 14,572,489 bytes C across 818 files; 3,984,573 bytes C++ across 130 files; 12,625 bytes CMake across 3 manifests) under the MIT license (`LICENSE`), with vendored Edge Impulse SDK components under Apache-2.0.

| Layer | Component | Version or Standard | Grounded Role |
| --- | --- | --- | --- |
| Target MCU | Seeed XIAO BLE (Nordic nRF52840) | Arm Cortex-M4F (ARMv7E-M) | Shared compute and BLE radio carrier supplied at 3 V by nPM1100-EK |
| Primary Firmware Runtime | Arduino IDE with nRF52840 core | C and C++11 (`Arduino.h`, `stdint.h`, `stdbool.h`, `stdarg.h`) | Compiles `AgroNordic/project.ino` and `Illegal Logging and Fire Detector/project.ino` |
| Embedded ML SDK | Edge Impulse SDK (`XIAO_inferencing`) | EON Compiled TFLite Micro (`int8`) | Acoustic DSP, feature extraction, and neural inference via `Illegal Logging and Fire Detector/XIAO_inferencing/src/XIAO_inferencing.h` |
| Low-Level Core & DSP | Arm CMSIS-Core and CMSIS-DSP | Cortex-M0 through Cortex-M55, float32 and float16 | Register intrinsics, cache control, SIMD vector FFT, filtering, and math kernels |
| Alternate RTOS Port | Zephyr RTOS CMake | CMake `>= 3.13.1`, C++11 | Integrates Edge Impulse SDK sources into a Zephyr `app` executable target |
| Optional Accelerators | Espressif ESP-NN and Arm Ethos-U | ESP-IDF component; `ethosu_core_driver` `0.0.1` (`CMake >= 3.15.6`) | Portable SDK neural kernels (ANSI C, ESP32-S3 SIMD, and Ethos-U NPU driver) |
| Hardware & Measurement | Nordic PPK II, Fritzing, Draw.io | Ampere Meter mode; `.ppk`, `.fzz`, `.drawio` | Current logging, schematic capture (`Images/Design.fzz`), and diagrams (`Images/Drawio.drawio`) |

External hardware peripherals documented in `README.md`: SPI ECG front-end module, analog microphone, TVOC sensor, Helium-compatible LoRaWAN radio module, Grove Soil Moisture sensor, and Grove SHT40 temperature and humidity sensor.

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured as three independent hardware-benchmark workspaces sharing common root documentation and wiring schematics. The **Illegal Logging and Fire Detector** workspace embeds a full, self-contained Edge Impulse Arduino library (`XIAO_inferencing`) composed of four internal layers: Arduino facade, model parameters, compiled TFLite Micro wrapper with compile-time kernel pruning, and the portable Edge Impulse SDK (DSP, CMSIS-Core, CMSIS-DSP, and multi-platform CMake porting manifests).

| Grounded File Path | Subsystem | Responsibility |
| --- | --- | --- |
| `README.md` | Documentation | Hardware wiring, electrode geometry, BLE UUID contract, sensor specs, and PPK II test notes |
| `LICENSE`, `.gitattributes` | Repository Root | MIT license terms and Git file attributes |
| `Images/Design.fzz`, `Images/Drawio.drawio` | Hardware Design | Modular Fritzing breadboard circuit and Draw.io system block diagrams |
| `EKG/ppk-data-logger.ppk` | EKG Workload | 2-minute PPK II Ampere Meter current trace for 100 Hz SPI ECG BLE streaming |
| `AgroNordic/project.ino`, `AgroNordic/ppk-data-logger.ppk` | AgroNordic Workload | Arduino BLE plant-monitoring firmware and 3-minute PPK II current capture |
| `Illegal Logging and Fire Detector/project.ino`, `Illegal Logging and Fire Detector/ppk-data-logger.ppk` | Logging & Fire Workload | Arduino acoustic AI, TVOC, and Helium LoRaWAN firmware plus 3-minute PPK II capture |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/XIAO_inferencing.h` | Inference Facade | Top-level Arduino header aggregating classifier runner, numpy DSP, smoothing, and metadata |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/model_metadata.h` | Model Metadata | Declares 9 Edge Impulse DSP configuration structs (`ei_dsp_config_*_t`) and model constants |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/dsp_blocks.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/model_variables.h` | Model Bindings | Links active DSP processing blocks and model graph variables to the SDK classifier engine |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_compiled.h` | Compiled Model Wrapper | Exposes 10 inline tensor accessor functions (`trained_model_*`) over the EON compiled graph |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_ops_define.h` | Kernel Pruning | Compile-time `EI_TFLITE_DISABLE_*` flags stripping unused TFLite Micro operator precision paths |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/dsp/spectral/spectral.hpp` | Spectral DSP | Apache-2.0 umbrella header (`_EIDSP_SPECTRAL_SPECTRAL_H_`) for spectral feature extraction |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_compiler.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_gcc.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armcc.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armclang.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armclang_ltm.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cachel1_armv7.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/core_cm4.h` | CMSIS-Core | Toolchain abstraction, packed unaligned access types, Arm Cortex-M register intrinsics, startup `__cmsis_start`, and ARMv7-M L1 cache routines |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_math.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_vec_fft.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_vec_filtering.h` | CMSIS-DSP | Vectorized FFT, filtering, sorting, Bayes, complex math, and lookup tables (`f32` and `f16`) |
| `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/cmake/zephyr/CMakeLists.txt`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/espressif/ESP-NN/CMakeLists.txt`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver/CMakeLists.txt` | Porting Manifests | Secondary build descriptors for Zephyr RTOS, ESP-IDF ESP-NN, and Arm Ethos-U driver targets |

## 4. Entry Points and Execution Flow

### 4.1 Microcontroller Startup and Arduino Lifecycle

On Arm GCC targets, bare-metal initialization enters `__cmsis_start` (`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_gcc.h`), initializing static memory regions before invoking the Arduino core runtime, which calls `setup()` once and loops `loop()` indefinitely.

### 4.2 Per-Workload End-to-End Call Flow

1. **Illegal Logging and Fire Detector (`Illegal Logging and Fire Detector/project.ino`)**:
   - Includes `Illegal Logging and Fire Detector/XIAO_inferencing/src/XIAO_inferencing.h`, pulling in the Edge Impulse classifier runner, numpy DSP engine, smoothing filter, and `model_metadata.h`.
   - `setup()` initializes analog microphone capture, TVOC sensor interface, Helium LoRaWAN radio credentials, and classifier buffers.
   - `loop()` acquires an audio window, dispatches DSP extraction configured through `dsp_blocks.h` and `model_variables.h`, writes quantized features into the single input buffer returned by `trained_model_input_ptr(0)`, runs the compiled `int8` CNN, reads classification outputs from `trained_model_output_ptr(0)` (`human voice`, `chainsaw`, `ambient sound`), reads the TVOC sensor, and uplinks fire or logging alerts over Helium LoRaWAN.
2. **AgroNordic (`AgroNordic/project.ino`)**:
   - `setup()` configures the Grove Soil Moisture analog input, initializes the Grove SHT40 sensor, and starts BLE peripheral advertising.
   - `loop()` samples soil moisture, temperature, and relative humidity, updates BLE telemetry characteristics for any nearby BLE gateway, and returns to low-power wait states.
3. **EKG Streaming (`README.md`, profiled in `EKG/ppk-data-logger.ppk`)**:
   - Power enters at 3 V from the nPM1100-EK through the PPK II Ampere Meter to the XIAO nRF52840 carrier.
   - Every 10 ms (100 Hz), the firmware reads an ECG sample over SPI from the electrode front-end (producing ~20 mA current spikes), packs an 8-bit unsigned integer into BLE characteristic `0x2a37`, and notifies the nRF gateway and cloud pipeline for signal cleaning and real-time graphing.
4. **Alternate SDK Build Entry Points**:
   - Zephyr RTOS attaches SDK sources to a caller-defined `app` executable target via `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/cmake/zephyr/CMakeLists.txt`.
   - ESP-IDF registers an ESP-NN component via `idf_component_register` in `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/espressif/ESP-NN/CMakeLists.txt`.
   - Arm Ethos-U builds a static `ethosu_core_driver` library via `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver/CMakeLists.txt`.

## 5. Core Data Models, Schemas, and State

### 5.1 Edge Impulse DSP Configuration Structs

`Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/model_metadata.h` declares nine configuration structures governing every DSP block supported by the SDK:

| Type Symbol | Line | Feature Domain |
| --- | --- | --- |
| `ei_dsp_config_flatten_t` | 124 | Statistical flattening (axis summaries over time windows) |
| `ei_dsp_config_image_t` | 138 | RGB or grayscale pixel extraction |
| `ei_dsp_config_mfcc_t` | 145 | Mel-Frequency Cepstral Coefficients (voice and speech audio) |
| `ei_dsp_config_mfe_t` | 161 | Mel-Filterbank Energy spectrogram (non-voice acoustic events such as chainsaws) |
| `ei_dsp_config_raw_t` | 175 | Raw time-series pass-through with scaling |
| `ei_dsp_config_spectral_analysis_t` | 182 | FFT and digital filter spectral features (paired with `spectral.hpp`) |
| `ei_dsp_config_spectrogram_t` | 201 | Short-time Fourier transform spectrogram |
| `ei_dsp_config_audio_syntiant_t` | 212 | Syntiant audio log-mel feature extraction |
| `ei_dsp_config_imu_syntiant_t` | 226 | Syntiant inertial sensor feature extraction |

### 5.2 Compiled Model Tensor Accessor Contract

`Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_compiled.h` wraps the single-input, single-output EON compiled model tensors with strict dimension-packing invariants (`dims->data[0]` stores tensor rank; `&dims->data[1]` addresses the dimension extents array):

```c
#include <stddef.h>

inline size_t trained_model_inputs()                  { return 1; }
inline size_t trained_model_outputs()                 { return 1; }
inline void  *trained_model_input_ptr(int index)      { return trained_model_input(index)->data.data; }
inline size_t trained_model_input_size(int index)     { return trained_model_input(index)->bytes; }
inline int    trained_model_input_dims_len(int index) { return trained_model_input(index)->dims->data[0]; }
inline int   *trained_model_input_dims(int index)     { return &trained_model_input(index)->dims->data[1]; }
inline void  *trained_model_output_ptr(int index)     { return trained_model_output(index)->data.data; }
inline size_t trained_model_output_size(int index)    { return trained_model_output(index)->bytes; }
inline int    trained_model_output_dims_len(int index){ return trained_model_output(index)->dims->data[0]; }
inline int   *trained_model_output_dims(int index)    { return &trained_model_output(index)->dims->data[1]; }
```

### 5.3 Compiled Operator Precision Matrix

`Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_ops_define.h` sets 32 `EI_TFLITE_DISABLE_*` preprocessor macros to `1`, proving the trained acoustic classifier is strictly a quantized `int8` (`I8`) 2D CNN with zero depthwise convolution or average pooling layers:

| TFLite Micro Operator | `U8` In & Out | `I8` In & Out | `I16` In & Out | `F32` In & Out |
| --- | --- | --- | --- | --- |
| `CONV_2D` | Disabled (`1`) | **Enabled** | Disabled (`1`) | Disabled (`1`) |
| `MAX_POOL_2D` | Disabled (`1`) | **Enabled** | Disabled (`1`) | Disabled (`1`) |
| `FULLY_CONNECTED` | Disabled (`1`) | **Enabled** | Disabled (`1`) | Disabled (`1`) |
| `SOFTMAX` | Disabled (`1`) | **Enabled** | Disabled (`1`) | Disabled (`1`) |
| `DEPTHWISE_CONV_2D` | Disabled (`1`) | Disabled (`1`) | Disabled (`1`) | Disabled (`1`) |
| `AVERAGE_POOL_2D` | Disabled (`1`) | Disabled (`1`) | Disabled (`1`) | Disabled (`1`) |

### 5.4 Low-Level Packed Types and Telemetry State

- **Unaligned Access Structs** (`cmsis_compiler.h`, `cmsis_gcc.h`, `cmsis_armclang.h`, `cmsis_armclang_ltm.h`): `T_UINT32`, `T_UINT16_WRITE`, `T_UINT16_READ`, `T_UINT32_WRITE`, and `T_UINT32_READ` declare packed single-field wrappers (`uint16_t v` or `uint32_t v`) preventing unaligned fault traps across compiler backends.
- **EKG Telemetry State**: Single `uint8_t` sample buffer refreshed at 100 Hz (10 ms interval) and pushed over BLE GATT characteristic `0x2a37`.
- **Acoustic & Fire State**: Audio sample frame buffer, 3-class probability vector (`human voice`, `chainsaw`, `ambient sound`), and scalar TVOC concentration.
- **AgroNordic State**: Analog soil moisture reading, SHT40 temperature, and SHT40 relative humidity.
- **Power Profile Artifacts**: `EKG/ppk-data-logger.ppk` (2-minute trace), `Illegal Logging and Fire Detector/ppk-data-logger.ppk` (3-minute trace), and `AgroNordic/ppk-data-logger.ppk` (3-minute trace) persist PPK II Ampere Meter time-series current captures.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository contains embedded firmware, C and C++ inference headers, and CMake build manifests; it exposes no HTTP servers, REST endpoints, or desktop CLI tools. All external boundaries consist of wireless protocols, hardware buses, C library APIs, and CMake target contracts.

### 6.1 Wireless, Sensor Bus, and Power Interfaces

| Workload | Interface | Protocol or Specification | Direction & Payload |
| --- | --- | --- | --- |
| EKG | BLE GATT Service | Service Name `ECG`, Service UUID `0x2a37`, Characteristic UUID `0x2a37`, Properties `Read` and `Notify` | Peripheral to Gateway: `uint8_t` at 100 Hz (every 10 ms) |
| EKG | ECG Front-End | SPI bus (replaces analog ADC modules such as AD8232); 3 dry electrodes (2 right hand, 1 left hand with ground) | Sensor to XIAO nRF52840 digital ECG frames |
| Illegal Logging & Fire | Radio Uplink | LoRaWAN on Helium Network | Node to Helium Network: acoustic class events and TVOC readings |
| Illegal Logging & Fire | Sensors | Analog microphone (ADC) and TVOC gas sensor | Continuous audio frames and periodic volatile organic readings |
| AgroNordic | Radio Telemetry | BLE peripheral advertising and GATT transport to any BLE gateway | Node to Gateway: soil moisture, temperature, relative humidity |
| AgroNordic | Sensors | Grove Soil Moisture (analog) and Grove SHT40 (temperature and humidity) | Periodic local sensor polling |
| All Workloads | Power & Telemetry | Nordic nPM1100-EK regulated 3 V supply routed through Nordic PPK II in Ampere Meter mode | Hardware power delivery and current logging (`.ppk`) |

### 6.2 Compiled Model C API (`trained_model_compiled.h`)

| Function Signature | Input Constraint | Return Value |
| --- | --- | --- |
| `inline size_t trained_model_inputs()` | None | Constant `1` |
| `inline size_t trained_model_outputs()` | None | Constant `1` |
| `inline void *trained_model_input_ptr(int index)` | `index == 0` | Pointer to input tensor `data.data` |
| `inline size_t trained_model_input_size(int index)` | `index == 0` | Input tensor byte size (`bytes`) |
| `inline int trained_model_input_dims_len(int index)` | `index == 0` | Input tensor rank (`dims->data[0]`) |
| `inline int *trained_model_input_dims(int index)` | `index == 0` | Pointer to input extents (`&dims->data[1]`) |
| `inline void *trained_model_output_ptr(int index)` | `index == 0` | Pointer to output tensor `data.data` |
| `inline size_t trained_model_output_size(int index)` | `index == 0` | Output tensor byte size (`bytes`) |
| `inline int trained_model_output_dims_len(int index)` | `index == 0` | Output tensor rank (`dims->data[0]`) |
| `inline int *trained_model_output_dims(int index)` | `index == 0` | Pointer to output extents (`&dims->data[1]`) |

### 6.3 CMSIS-Core Hardware Intrinsic & Cache API Surface

- **ARMv7-M L1 Cache (`cachel1_armv7.h`)**: `SCB_EnableICache`, `SCB_DisableICache`, `SCB_InvalidateICache`, `SCB_InvalidateICache_by_Addr(void *addr, int32_t isize)`, `SCB_EnableDCache`, `SCB_DisableDCache`, `SCB_InvalidateDCache`, `SCB_CleanDCache`, `SCB_CleanInvalidateDCache`, `SCB_InvalidateDCache_by_Addr(void *addr, int32_t dsize)`, `SCB_CleanDCache_by_Addr(uint32_t *addr, int32_t dsize)`, `SCB_CleanInvalidateDCache_by_Addr(uint32_t *addr, int32_t dsize)`.
- **Core Registers & Exception Masks (`cmsis_armcc.h`, `cmsis_armclang.h`, `cmsis_gcc.h`)**: `__get_CONTROL`, `__set_CONTROL`, `__get_IPSR`, `__get_APSR`, `__get_xPSR`, `__get_PSP`, `__set_PSP`, `__get_MSP`, `__set_MSP`, `__get_PRIMASK`, `__set_PRIMASK`, `__get_BASEPRI`, `__set_BASEPRI`, `__set_BASEPRI_MAX`, `__get_FAULTMASK`, `__set_FAULTMASK`, `__get_FPSCR`, `__set_FPSCR`.
- **TrustZone Non-Secure & Stack Limits (`cmsis_armclang.h`, `cmsis_gcc.h`)**: `__TZ_set_STACKSEAL_S`, `__TZ_get_CONTROL_NS`, `__TZ_set_CONTROL_NS`, `__TZ_get_PSP_NS`, `__TZ_set_PSP_NS`, `__TZ_get_MSP_NS`, `__TZ_set_MSP_NS`, `__TZ_get_SP_NS`, `__TZ_set_SP_NS`, `__TZ_get_PRIMASK_NS`, `__TZ_set_PRIMASK_NS`, `__TZ_get_BASEPRI_NS`, `__TZ_set_BASEPRI_NS`, `__TZ_get_FAULTMASK_NS`, `__TZ_set_FAULTMASK_NS`, `__get_PSPLIM`, `__TZ_get_PSPLIM_NS`, `__set_PSPLIM`, `__TZ_set_PSPLIM_NS`.
- **Quantized Math & Bit Manipulation (`cmsis_armcc.h`, `cmsis_gcc.h`)**: `__REV16`, `__REVSH`, `__RBIT`, `__RRX`, `__SSAT`, `__USAT`.

### 6.4 CMake Build Interface Contracts

- **Zephyr (`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/cmake/zephyr/CMakeLists.txt`)**: Requires caller to define target `app` prior to inclusion; injects SDK include path, C++11 standard, recursive `.cpp`, `.cc`, `.s` files, CMSIS-DSP and CMSIS-NN C modules, and TensorFlow Lite C common runtime.
- **ESP-NN (`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/espressif/ESP-NN/CMakeLists.txt`)**: Queries `IDF_TARGET`, registers 12 portable ANSI C and optimized kernel files, and conditionally appends 21 ESP32-S3 SIMD files when `CONFIG_IDF_TARGET_ESP32S3` is active.
- **Ethos-U (`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver/CMakeLists.txt`)**: Builds static library `ethosu_core_driver` exposing public headers and configuring `ETHOSU_LOG_SEVERITY` from `LOG_LEVEL` or cache option.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Quantized Acoustic Detection Pipeline (`Illegal Logging and Fire Detector`)

The audio classifier runs deterministically without dynamic heap expansion for the compiled EON graph. Each cycle acquires analog microphone samples, computes DSP features via the Edge Impulse DSP pipeline (`dsp_blocks.h`, `model_metadata.h`, `spectral.hpp`, and CMSIS-DSP primitives in `arm_math.h` and `arm_vec_fft.h`), quantizes input features into the single `int8` tensor exposed by `trained_model_input_ptr(0)`, executes the pruned 4-operator CNN (`CONV_2D`, `MAX_POOL_2D`, `FULLY_CONNECTED`, `SOFTMAX`), and evaluates the 3-class softmax output alongside TVOC fire measurements:

```c
void acoustic_fire_cycle(void) {
    capture_analog_microphone_window(raw_audio_buf);
    extract_dsp_features(raw_audio_buf, dsp_features);
    void *in_buf = trained_model_input_ptr(0);
    size_t in_bytes = trained_model_input_size(0);
    quantize_i8_features(dsp_features, (int8_t *)in_buf, in_bytes);
    run_compiled_eon_graph();
    const int8_t *scores = (const int8_t *)trained_model_output_ptr(0);
    size_t out_bytes = trained_model_output_size(0);
    classify_voice_chainsaw_ambient(scores, out_bytes, &label, &confidence);
    uint16_t tvoc_ppb = read_tvoc_sensor();
    if (should_transmit_event(label, confidence, tvoc_ppb)) {
        send_helium_lorawan_uplink(label, confidence, tvoc_ppb);
    }
}
```

### 7.2 Fixed-Point Saturation and Bit-Reversal Primitives

Quantized `int8` neural kernels and CMSIS-DSP FFT routines rely on deterministic saturation and bit-reversal routines implemented in `cmsis_armcc.h` and `cmsis_gcc.h`:

```c
int32_t ssat_ref(int32_t val, uint32_t sat) {
    if (sat >= 1U && sat <= 32U) {
        const int32_t max_v = (int32_t)((1U << (sat - 1U)) - 1U);
        const int32_t min_v = -1 - max_v;
        if (val > max_v) return max_v;
        if (val < min_v) return min_v;
    }
    return val;
}

uint32_t usat_ref(int32_t val, uint32_t sat) {
    if (sat <= 31U) {
        const uint32_t max_v = (1U << sat) - 1U;
        if (val > (int32_t)max_v) return max_v;
        if (val < 0) return 0U;
    }
    return (uint32_t)val;
}
```

- **`__RBIT(uint32_t value)`**: On ARMv7-M, ARMv7E-M (the XIAO nRF52840 Cortex-M4F), and ARMv8-M Main, emits a single-cycle `rbit` instruction (`cmsis_gcc.h`). On targets lacking hardware `rbit` (`cmsis_armcc.h` and fallback branch), initializes `s = 31` and `result = value`, shifts `value` right until zero while shifting LSBs into `result` and decrementing `s`, and finishes with `result <<= s`.
- **`__CLZ(uint32_t value)`** (`cmsis_armclang.h`, `cmsis_armclang_ltm.h`): Explicitly returns `32U` when `value == 0U` before delegating to `__builtin_clz(value)`, eliminating C undefined behavior while letting Arm Compiler 6 emit a single `CLZ` instruction.

### 7.3 ARMv7-M Address-Range L1 Cache Maintenance

`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cachel1_armv7.h` standardizes cache maintenance for DMA-safe buffers across Cortex-M7 (`core_cm7.h`) and caches-disabled Cortex-M4F (`core_cm4.h`) targets:

1. **Compile-Time Guard**: Compiled only when `__DCACHE_PRESENT == 1U` (data cache) or `__ICACHE_PRESENT == 1U` (instruction cache).
2. **Idempotent Enable**: `SCB_EnableDCache` returns immediately if `SCB->CCR & SCB_CCR_DC_Msk` is non-zero; otherwise writes `SCB->CSSELR = 0U` to select L1 data cache before invalidating sets and ways.
3. **Unaligned Range Loop**: `SCB_CleanInvalidateDCache_by_Addr`, `SCB_CleanDCache_by_Addr`, `SCB_InvalidateDCache_by_Addr`, and `SCB_InvalidateICache_by_Addr` check `size > 0`, expand `op_size = size + (addr & (LINE_SIZE - 1U))` to cover partial leading cache lines, issue `__DSB()`, step `op_addr` by line size writing to the SCB register (`DCCIMVAC`, `DCCMVAC`, `DCIMVAC`, or `ICIMVAU`, using 32-byte aligned bits 31..5) until `op_size <= 0`, and conclude with `__DSB()`.

### 7.4 EKG Real-Time Acquisition and AgroNordic Sensing Loops

- **EKG (`README.md`, `EKG/ppk-data-logger.ppk`)**: Dry electrodes arranged in an Apple Watch-inspired three-contact topology (two contacts on the right hand, one on the left hand with ground) feed an SPI ECG front-end. Every 10 ms (100 Hz), the XIAO nRF52840 reads the ECG sample over SPI, encodes it as `uint8_t`, and triggers a BLE notification on `0x2a37`. Periodic 10 ms radio and SPI activity yields observed ~20 mA current spikes over the 2-minute PPK II test.
- **AgroNordic (`AgroNordic/project.ino`, `AgroNordic/ppk-data-logger.ppk`)**: Polls the Grove Soil Moisture sensor and Grove SHT40 temperature and humidity sensor on a periodic schedule, transmits updates over BLE to any BLE gateway, and maintains low average current across its 3-minute PPK II benchmark.

### 7.5 Ethos-U Log Severity Mapping

`Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver/CMakeLists.txt` defines an ordered severity array `[emerg, alert, crit, err, warning, notice, info, debug]`. When `LOG_LEVEL` is defined, `test_and_convert_error_level` maps `LOG_LEVEL_ERROR` to `err`, `LOG_LEVEL_DEBUG` and `LOG_LEVEL_TRACE` to `debug`, `LOG_LEVEL_INFO` to `info`, and `LOG_LEVEL_WARN` to `warning`. Otherwise `ETHOSU_LOG_SEVERITY` defaults to `info`. The resolved string is looked up via `list(FIND ...)` and passed as numeric compile definition `ETHOSU_LOG_SEVERITY=<index>`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Parameter or Flag | Scope | Default or Value | Effect |
| --- | --- | --- | --- |
| nPM1100-EK Regulated Voltage | Hardware Power | `3 V` (maximum EK output) | Supplies Seeed XIAO BLE nRF52840 across all 3 benchmarks |
| PPK II Measurement Mode | Test Harness | `Ampere Meter` (`2 min` EKG; `3 min` AI and Agro) | Series current profiling saved to `.ppk` traces |
| ECG BLE Service & Rate | EKG Firmware | Service `ECG`, UUID `0x2a37`, `100 Hz` (`10 ms`) | Streams `uint8_t` Read and Notify packets |
| `EI_TFLITE_DISABLE_*` (32 macros) | `trained_model_ops_define.h` | `1` | Prunes all `U8`, `I16`, `F32` kernels plus `DEPTHWISE_CONV_2D` and `AVERAGE_POOL_2D` |
| `CMAKE_CXX_STANDARD` | Zephyr CMake | `11` (`REQUIRED ON`) | Enforces C++11 for Edge Impulse SDK sources |
| `CONFIG_IDF_TARGET_ESP32S3` | ESP-NN CMake | Target-dependent boolean | Enables 21 ESP32-S3 SIMD kernels with `-mlongcalls -fno-unroll-loops -O2 -Wno-unused-function` |
| `DRIVER_PMU_AUTOINIT` | Ethos-U CMake | `OFF` | Controls Ethos-U PMU boot auto-initialization |
| `CMSIS_PATH` | Ethos-U CMake | Relative sibling CMSIS path | Points static driver build at CMSIS-Core headers |
| `ETHOSU_LOG_SEVERITY`, `LOG_LEVEL` | Ethos-U CMake | `info` | Compiles numeric severity (`0` through `7`) into `ethosu_core_driver` |

### 8.2 Error Handling and Boundary Conditions

- **CMake Hard Failures**: Zephyr integration aborts with `FATAL_ERROR` if target `app` does not exist before inclusion. Ethos-U aborts with `FATAL_ERROR` if `ETHOSU_LOG_SEVERITY` resolves to `-1` (unsupported level).
- **Hardware Feature Guards**: `__get_FPSCR` and `__set_FPSCR` (`cmsis_armcc.h`) compile to safe no-ops returning `0U` when `__FPU_PRESENT` or `__FPU_USED` is not `1U`. `__get_PSPLIM` (`cmsis_armclang.h`) returns `0U` (read-as-zero, write-ignored) when ARMv8-M Main extensions and CMSE v3 are absent.
- **Boundary Inputs**: Cache range functions ignore `isize <= 0` or `dsize <= 0`. `__SSAT` returns `val` unchanged outside `1 <= sat <= 32`; `__USAT` casts `val` directly when `sat > 31`. Callers of `trained_model_*` must pass `index == 0`, as `trained_model_inputs()` and `trained_model_outputs()` are hardcoded to `1`.
- **Physical & Electrical Edge Cases**: Dry copper and silver-ink ECG electrodes introduce higher baseline noise than disposable gel electrodes, requiring downstream gateway filtering (`README.md`). Recurring 20 mA spikes every 10 ms during EKG acquisition stress regulator transient response at the 3 V nPM1100-EK ceiling.

### 8.3 Deployment Topology

All three systems deploy as modular breadboard or 3D-printed proof-of-concept nodes sharing one Seeed XIAO BLE nRF52840 carrier and nPM1100-EK power board. EKG and AgroNordic pair locally with an nRF or generic BLE gateway; Illegal Logging and Fire Detector connects autonomously to the Helium LoRaWAN network.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Flash, and Power-Profiling Commands

1. **Arduino IDE Build (Primary Target — Seeed XIAO BLE nRF52840)**:
   - Install the Seeed nRF52 board package and add the `XIAO_inferencing` library containing `Illegal Logging and Fire Detector/XIAO_inferencing/src/XIAO_inferencing.h`.
   - Open `Illegal Logging and Fire Detector/project.ino` or `AgroNordic/project.ino`, select board `Seeed XIAO nRF52840`, compile, and flash over USB.
2. **Optional CMake SDK Builds (Ethos-U Driver Verification)**:

```bash
cmake -B build_ethosu -DDRIVER_PMU_AUTOINIT=OFF -DETHOSU_LOG_SEVERITY=info \
  "Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver"
cmake --build build_ethosu
```

3. **Hardware-in-the-Loop Power Verification**:
   - Wire the nPM1100-EK (3 V output) in series with the Nordic PPK II in Ampere Meter mode to the XIAO board according to `Images/Design.fzz` and `Images/Drawio.drawio`.
   - Record 2-minute (EKG) and 3-minute (Illegal Logging and Fire Detector, AgroNordic) traces in nRF Connect Power Profiler and verify baseline and peak current profiles (~20 mA at 10 ms intervals for EKG) against `EKG/ppk-data-logger.ppk`, `Illegal Logging and Fire Detector/ppk-data-logger.ppk`, and `AgroNordic/ppk-data-logger.ppk`.

### 9.2 Ordered Reimplementation Steps

1. **Hardware Power Testbed**: Configure the Seeed XIAO BLE nRF52840 powered at 3 V by the nPM1100-EK via PPK II Ampere Meter using `Images/Design.fzz` and `Images/Drawio.drawio`.
2. **EKG Firmware**: Implement 100 Hz (10 ms) SPI ECG sampling with dry electrodes, pack `uint8_t` samples into BLE Service `ECG` (`0x2a37`, Read and Notify), and confirm 20 mA read peaks over 2 minutes.
3. **Edge Impulse Runtime (`XIAO_inferencing`)**: Implement the 9 `ei_dsp_config_*_t` structs (`model_metadata.h`), wire spectral and audio DSP blocks (`dsp_blocks.h`, `model_variables.h`, `spectral.hpp`) backed by CMSIS-Core (`core_cm4.h`, `cmsis_gcc.h`) and CMSIS-DSP (`arm_math.h`, `arm_vec_fft.h`), export an `int8`-only (`CONV_2D`, `MAX_POOL_2D`, `FULLY_CONNECTED`, `SOFTMAX`) EON model matching `trained_model_ops_define.h`, and expose the 10 `trained_model_*` inline accessors.
4. **Illegal Logging and Fire Detector Firmware**: Implement `Illegal Logging and Fire Detector/project.ino` integrating analog microphone capture, `XIAO_inferencing` 3-class inference, TVOC sensing, and Helium LoRaWAN uplinks; profile for 3 minutes.
5. **AgroNordic Firmware**: Implement `AgroNordic/project.ino` polling Grove Soil Moisture and Grove SHT40 sensors and publishing BLE telemetry; profile for 3 minutes.
6. **Multi-Target CMake Portability**: Reproduce the Zephyr `app`, ESP-IDF `ESP-NN` (`CONFIG_IDF_TARGET_ESP32S3`), and `ethosu_core_driver` CMake targets preserving compiler flags and `FATAL_ERROR` validation guards.

### Grounded Source Provenance

- **Root & Hardware Artifacts**: `README.md`, `LICENSE`, `.gitattributes`, `Images/Design.fzz`, `Images/Drawio.drawio`.
- **Workload Sketches & PPK II Captures**: `EKG/ppk-data-logger.ppk`, `AgroNordic/project.ino`, `AgroNordic/ppk-data-logger.ppk`, `Illegal Logging and Fire Detector/project.ino`, `Illegal Logging and Fire Detector/ppk-data-logger.ppk`.
- **Inference Headers & Model Definitions**: `Illegal Logging and Fire Detector/XIAO_inferencing/src/XIAO_inferencing.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/dsp_blocks.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/model_metadata.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/model-parameters/model_variables.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_compiled.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/tflite-model/trained_model_ops_define.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/dsp/spectral/spectral.hpp`.
- **CMake Build Manifests**: `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/cmake/zephyr/CMakeLists.txt`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/espressif/ESP-NN/CMakeLists.txt`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/porting/ethos-core-driver/CMakeLists.txt`.
- **CMSIS-Core & CMSIS-DSP Headers**: `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cachel1_armv7.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armcc.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armclang.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_armclang_ltm.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_compiler.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_gcc.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_iccarm.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/cmsis_version.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/core_cm4.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/Core/Include/core_cm7.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_math.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_vec_fft.h`, `Illegal Logging and Fire Detector/XIAO_inferencing/src/edge-impulse-sdk/CMSIS/DSP/Include/arm_vec_filtering.h`.
- **Grounded Symbols**: `ei_dsp_config_flatten_t`, `ei_dsp_config_image_t`, `ei_dsp_config_mfcc_t`, `ei_dsp_config_mfe_t`, `ei_dsp_config_raw_t`, `ei_dsp_config_spectral_analysis_t`, `ei_dsp_config_spectrogram_t`, `ei_dsp_config_audio_syntiant_t`, `ei_dsp_config_imu_syntiant_t`, `trained_model_inputs`, `trained_model_outputs`, `trained_model_input_ptr`, `trained_model_input_size`, `trained_model_input_dims_len`, `trained_model_input_dims`, `trained_model_output_ptr`, `trained_model_output_size`, `trained_model_output_dims_len`, `trained_model_output_dims`, `SCB_EnableICache`, `SCB_DisableICache`, `SCB_InvalidateICache`, `SCB_InvalidateICache_by_Addr`, `SCB_EnableDCache`, `SCB_DisableDCache`, `SCB_InvalidateDCache`, `SCB_CleanDCache`, `SCB_CleanInvalidateDCache`, `SCB_InvalidateDCache_by_Addr`, `SCB_CleanDCache_by_Addr`, `SCB_CleanInvalidateDCache_by_Addr`, `T_UINT32`, `T_UINT16_WRITE`, `T_UINT16_READ`, `T_UINT32_WRITE`, `T_UINT32_READ`, `__cmsis_start`, `__get_CONTROL`, `__set_CONTROL`, `__get_IPSR`, `__get_APSR`, `__get_xPSR`, `__get_PSP`, `__set_PSP`, `__get_MSP`, `__set_MSP`, `__get_PRIMASK`, `__set_PRIMASK`, `__get_BASEPRI`, `__set_BASEPRI`, `__set_BASEPRI_MAX`, `__get_FAULTMASK`, `__set_FAULTMASK`, `__get_FPSCR`, `__set_FPSCR`, `__REV16`, `__REVSH`, `__RBIT`, `__RRX`, `__SSAT`, `__USAT`, `__TZ_set_STACKSEAL_S`, `__TZ_get_CONTROL_NS`, `__TZ_set_CONTROL_NS`, `__TZ_get_PSP_NS`, `__TZ_set_PSP_NS`, `__TZ_get_MSP_NS`, `__TZ_set_MSP_NS`, `__TZ_get_SP_NS`, `__TZ_set_SP_NS`, `__TZ_get_PRIMASK_NS`, `__TZ_set_PRIMASK_NS`, `__TZ_get_BASEPRI_NS`, `__TZ_set_BASEPRI_NS`, `__TZ_get_FAULTMASK_NS`, `__TZ_set_FAULTMASK_NS`, `__get_PSPLIM`, `__TZ_get_PSPLIM_NS`, `__set_PSPLIM`, `__TZ_set_PSPLIM_NS`.