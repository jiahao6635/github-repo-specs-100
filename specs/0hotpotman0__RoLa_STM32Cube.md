# 0hotpotman0/RoLa_STM32Cube — Reimplementation Specification

- **Rank**: 5
- **Repository**: `0hotpotman0/RoLa_STM32Cube`
- **URL**: https://github.com/0hotpotman0/RoLa_STM32Cube
- **Commit / Snapshot**: `fe09ff4db46d31582b8fc06cf63b560f8543f2cc` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`0hotpotman0/RoLa_STM32Cube` packages the **STM32CubeWL MCU Firmware Package** (`FW.WL.1.0.0`, declared in `package.xml`) for the **STM32WL** wireless dual-core Arm Cortex-M microcontroller family, specifically targeting the **STM32WL55JCIx** (UFBGA73 package) on the **NUCLEO-WL55JC** evaluation board (https://www.st.com/en/evaluation-tools/nucleo-wl55jc.html) alongside a **LoRa-E5** Basic application build (`Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRa-E5-develop-package/Projects/Applications/Basic/Debug/makefile`).

Core capabilities include:
- **1-Image Secure Boot and Secure Firmware Update (BFU)**: Finite-state-machine secure boot, double static and dynamic hardware protection checks with fault-injection flow control, YMODEM UART local firmware download, standalone loader handoff, PKCS#11 AES-128-GCM and ECDSA decryption and verification, anti-rollback version validation, and Key Management Services (KMS) blob installation.
- **Wireless and RTOS Applications**: STM32CubeMX project configurations for FreeRTOS (CMSIS-RTOS v2), LoRaWAN (single-core, dual-core, FreeRTOS, and LoRa-E5), Sigfox, Sub-GHz PHY, and KMS.
- **Peripheral and Security Examples**: Reference configurations covering ADC, COMP, CORTEX, CRC, CRYP, DAC, DMA, FLASH, GPIO, GTZC, HAL timebase, and HSEM.

**Scope and Non-Goals**: Strictly an embedded microcontroller firmware distribution in C and Assembly. Cloud services, host-side update daemons, network HTTP servers, and non-STM32 hardware targets are outside scope.

## 2. Tech Stack, Runtime, and Dependencies

The firmware targets the **STM32WL55JCIx** MCU running bare-metal C or FreeRTOS (CMSIS-RTOS v2) at a default 48 MHz MSI system clock (`RCC_MSIRANGE_11`), with Arm Cortex-M FPU enabled (`configENABLE_FPU=1`), `NVIC_PRIORITYGROUP_4`, and TIM17 dedicated as the HAL timebase (`VP_SYS_VS_tim17`) so SysTick serves the RTOS kernel at 1000 Hz. The codebase spans 17,191 total files (67,686,981 bytes C; 27,411,470 bytes HTML documentation; 14,030,700 bytes Assembly).

| Layer | Component or Version | Grounded Role and Constraints |
|---|---|---|
| MCU Target | `STM32WL55JCIx` (`UFBGA73`, `MonoOnDualCore`) | Single-core and dual-core sub-GHz wireless SoC on NUCLEO-WL55JC |
| Primary Toolchains | IAR `EWARM V8` (`__ICCARM__`, optimize `6`); GNU Arm GCC (`__GNUC__`, `!__ARMCC_VERSION`) | `.ioc` targets EWARM V8; STM32CubeIDE Debug Makefiles build with GCC |
| Code Generator | STM32CubeMX `6.1.0` (`MxDb.Version=DB.6.0.10`, `File.Version=6`) | Generates clock, NVIC, peripheral, and FreeRTOS initialization |
| Package Metadata | `package.xml` (`DBVersion="2.0"`, `FW.WL.1.0.0`) | Identifies release and links HTML release notes |
| Low-Level Platform | CMSIS Core and Device, STM32 HAL-LL, NUCLEO-WL55JC BSP (`README.md`) | Portable peripheral registers, UART, internal Flash, RTC, and security hooks |
| RTOS Middleware | FreeRTOS CMSIS-RTOS v2 (`HEAP_NUMBER=4`, 4096 B heap) | Preemptive threads, queues, semaphores, timers, tickless idle |
| Security and Crypto | Secure Engine (SE) bootloader interface, KMS PKCS#11 (`C_EncryptUpdate`) | BootInfo persistence, AES-128-GCM and ECDSA key handles, KMS blobs |
| Wireless Stacks | LoRaWAN, Sigfox, SubGHz PHY (`README.md`, `.ioc` catalog) | Single-core and dual-core sub-GHz radio applications |
| Licensing | MIT (`LICENSE`, `License.md`); ST Ultimate Liberty `SLA0044` | Repository root is MIT; ST BFU sources retain `SLA0044` headers |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a two-tier embedded layout: top-level package metadata and release documentation paired with board-scoped project trees containing the 1-Image BFU C application modules and STM32CubeMX project manifests.

| Subsystem | Inspected Repository Files | Architectural Responsibility |
|---|---|---|
| Package Metadata and Docs | `package.xml`, `README.md`, `Release_Notes.html`, `Projects/Release_Notes.html`, `Projects/STM32CubeProjectsList.html`, `_htmresc/ReleaseNotes.html`, `_htmresc/mini-st.css`, `_htmresc/mini-st_2020.css`, `LICENSE`, `License.md` | Package version declaration (`FW.WL.1.0.0`), project catalog index, release notes, styling, and license terms |
| BFU Core FSM and Config | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fsm_states.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_def.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/app_sfu.h` | Secure boot entry point, state-machine dispatcher, hardware protection enforcement, reset forensics, and application launch |
| BFU Exception Handling | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_error.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_error.h` | BootInfo `LastExecError` persistence, FSM exception mapping, watchdog reset and runtime anti-tamper ISR fault handling |
| Firmware Image Engine | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_common.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_services.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_internal.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_regions.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.h` | Header parsing, signature and scatter verification, slot boundary hygiene, anti-rollback version check, 1-image download area descriptors, and user image jump |
| Crypto Interface Bridge | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_interface_crypto_scheme.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_interface_crypto_scheme.h` | PKCS#11 session wrapper resolving AES and ECDSA key handles for streaming decryption, firmware authentication, and header verification |
| KMS Blob Installer | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_kms.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_kms.h` | Scans configured download slots for KMS blobs, exposes header and flash pointers, tracks pending status, and erases blobs post-install |
| Local Loader and Serial COM | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_loader.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_loader.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_trace.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_trace.h` | YMODEM UART receiver, CRC packet validation, local header validation, on-the-fly decryption callbacks, and serial trace output |
| FreeRTOS and KMS Projects | `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_LowPower/FreeRTOS_LowPower.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_Queues/FreeRTOS_Queues.ioc` (plus Semaphore, StopMode, ThreadCreation, ThreadFlags, Timers, and 4 KMS `.ioc` manifests) | CMSIS-RTOS v2 low-power, IPC, and KMS embedded key derivation reference projects |
| Wireless and Peripheral Projects | `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRa-E5-develop-package/Projects/Applications/Basic/Debug/makefile`, `Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_IOToggle/STM32CubeIDE/Debug/makefile` (plus LoRaWAN, Sigfox, SubGHz_Phy, ADC, COMP, CORTEX, CRC, CRYP, DAC, DMA, FLASH, GPIO, GTZC, HAL, HSEM `.ioc` manifests) | Sub-GHz RF stacks (single-core and dual-core) and hardware peripheral and TrustZone-like GTZC examples |

## 4. Entry Points and Execution Flow

### Secure Bootloader Entry Points (`sfu_boot.c`)
1. **Primary Synchronous Entry**: `SFU_BOOT_RunSecureBootService()` in `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.c` is invoked immediately after reset initialization. It runs `SFU_BOOT_Init()`, executes `SFU_BOOT_SM_Run()`, and returns an `SFU_BOOT_InitErrorTypeDef` code only if initialization fails or the FSM exits abnormally.
2. **Asynchronous Fault and Security Callbacks**:
   - `SFU_CALLBACK_ANTITAMPER(RTC_HandleTypeDef *hrtc)` — invoked by the HAL RTC tamper ISR; delegates to `SFU_BOOT_IrqExceptionHandler()` and `SFU_EXCPT_RuntimeExceptionHandler()`.
   - `SFU_CALLBACK_MEMORYFAULT(void)` — invoked on Cortex-M Memory Management fault; triggers `SFU_BOOT_IrqExceptionHandler()` and `SFU_EXCPT_Security_Error()`.
3. **Forced Reset Control**: `SFU_BOOT_ForceReboot(void)` performs a controlled system reset from error or recovery states.

### End-to-End Bootloader Call Flow

```text
Reset -> SFU_BOOT_RunSecureBootService()
  ├─ SFU_BOOT_Init()
  │   ├─ SFU_BOOT_SystemSecurity_Config() -> SFU_BOOT_CheckApplySecurityProtections()
  │   ├─ SFU_BOOT_SecuritySafetyCheck()
  │   ├─ SFU_BOOT_BspConfiguration() -> SFU_EXCPT_Init() -> SFU_COM_Init()
  │   └─ SFU_IMG_InitImageHandling() -> SFU_LOADER_Init()
  └─ SFU_BOOT_SM_Run() [loops over fnStateMachineTable[state]]
      ├─ SFU_BOOT_SM_CheckStatusOnReset()      [reads BootInfo, checks reset sources]
      ├─ SFU_BOOT_SM_CheckNewFwToDownload()    [optional local or standalone loader]
      ├─ SFU_BOOT_SM_DownloadNewUserFw()       [SFU_LOADER_DownloadNewUserFw or standalone]
      ├─ SFU_BOOT_SM_CheckKMSBlobToInstall()   [optional when KMS_ENABLED]
      ├─ SFU_BOOT_SM_InstallKMSBlob()          [optional when KMS_ENABLED]
      ├─ SFU_BOOT_SM_CheckUserFwStatus()       [detects FW, checks header and version]
      ├─ SFU_BOOT_SM_VerifyUserFwSignature()   [double FLOW_CONTROL + crypto verify]
      ├─ SFU_BOOT_SM_ExecuteUserFw()           [SFU_BOOT_DeInit -> SFU_IMG_LaunchActiveImg]
      └─ Error path -> SFU_BOOT_SM_HandleCriticalFailure() -> SFU_BOOT_SM_RebootStateMachine()
```

### FreeRTOS Application Startup Flow
In `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_LowPower/FreeRTOS_LowPower.ioc` and `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_Queues/FreeRTOS_Queues.ioc`, CubeMX generates `SystemClock_Config()` first (`functionlistsort=1-SystemClock_Config-RCC-false-HAL-false`), initializes TIM17 as HAL timebase, creates a 1-element `uint16_t` dynamic queue, spawns two dynamic CMSIS-RTOS v2 threads, and starts the scheduler:
- **FreeRTOS_LowPower**: `TxThread` (`QueueSendThread`, priority 16, 128-word stack) and `RxThread` (`QueueReceiveThread`, priority 24, 128-word stack) sharing `osqueue` with tickless idle enabled.
- **FreeRTOS_Queues**: `MessageQueuePro` (`MessageQueueProducer`, priority 24, 128-word stack) and `MessageQueueCon` (`MessageQueueConsumer`, priority 8, 128-word stack) sharing `osQueue`.

## 5. Core Data Models, Schemas, and State

### BFU State, Image, and Error Types

```c
typedef enum { SFU_ERROR = 0, SFU_SUCCESS = !SFU_ERROR } SFU_ErrorStatus;

typedef struct {
  uint32_t DownloadAddr;        /* SlotStartAdd[DwlSlot] */
  uint32_t MaxSizeInBytes;      /* (uint32_t)SLOT_SIZE(DwlSlot) */
  uint32_t ImageOffsetInBytes;  /* SFU_IMG_IMAGE_OFFSET */
} SFU_FwImageFlashTypeDef;

/* Companion Secure Engine structures consumed by BFU */
typedef struct {
  uint32_t LastExecStatus;      /* Persisted execution ID and FSM state */
  uint32_t LastExecError;       /* Specific SFU_EXCPT_IdTypeDef cause */
  uint32_t ConsecutiveErrors;   /* Reset-persistent fault counter */
} SE_BootInfoTypeDef;           /* Accessed via SE_INFO_ReadBootInfo / SE_INFO_WriteBootInfo */
```

| Type Symbol | Defining File | Purpose and Key Values |
|---|---|---|
| `SFU_BOOT_StateMachineContextTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.c` | Runtime FSM state container tracking active state, target slot, and transition status |
| `SFU_BOOT_StateMachineTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fsm_states.h` | Enum indexing `fnStateMachineTable[]`, validated via `IS_SFU_SM_STATE()` |
| `SFU_BOOT_InitErrorTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.h` | Startup return codes from `SFU_BOOT_RunSecureBootService()` |
| `SFU_ErrorStatus` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_def.h` | Binary status (`SFU_SUCCESS`, `SFU_ERROR`) across all BFU modules |
| `SFU_EXCPT_IdTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_error.h` | Fault taxonomy including `SFU_EXCPT_NONE`, `SFU_EXCPT_TAMPERING_FAULT`, `SFU_EXCPT_WATCHDOG_RESET` |
| `SE_Ex_PayloadDescTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_internal.h` | Scatter-gather payload region descriptor passed to `VerifyFwSignatureScatter()` |
| `SFU_IMG_StatusTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_internal.h` | Detailed image error codes including `SFU_IMG_FLASH_WRITE_FAILED` |
| `SFU_IMG_InitStatusTypeDef`, `SFU_IMG_ImgInstallStateTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_services.h` | Image subsystem initialization and pending installation states |
| `SFU_FwImageFlashTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.h` | Flash download slot address, max byte capacity, and image start offset |
| `SFU_KMS_InitStatusTypeDef`, `SFU_KMS_BlobInstallStateTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_kms.h` | KMS subsystem init and pending key-blob install states |
| `SFU_LOADER_StatusTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_loader.h` | Firmware download result status |
| `SFU_COM_YMODEM_StatusTypeDef` | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.h` | YMODEM session outcome codes |

### Firmware Image Header and Package Schemas
- **Raw Firmware Header (`SE_FwRawHeaderTypeDef`)**: Stored in flash at `SlotHeaderAdd[SlotNumber]`. Contains an authenticated metadata region (`SE_FW_AUTH_LEN`), a cryptographic header signature (`SE_FW_HEADER_SIGN_LEN`), an image state region (explicitly preserved untouched during `SFU_IMG_Validation()`), and a previous firmware image fingerprint. Parsed from byte buffers via `ParseFWInfo()`.
- **Package Manifest (`package.xml`)**: ISO-8859-1 XML 1.0 schema with root `<Package DBVersion="2.0">`, child `<PackDescription Release="FW.WL.1.0.0">`, and `<Note>` pointing to release notes (`_htmresc/ReleaseNotes.html`).
- **STM32CubeMX Configuration (`.ioc`)**: Flat `Namespace.Key=Value` schema (`File.Version=6`) partitioned into `Mcu.*`, `RCC.*`, `NVIC.*`, `FREERTOS.*`, `VP_*`, `PinOutPanel.*`, and `ProjectManager.*`.

### State Invariants
1. **Validated Metadata Precondition**: Global `fw_image_header_validated` must be populated by `SFU_IMG_VerifyActiveImgMetadata()` before calling `SFU_IMG_VerifyActiveImg()`.
2. **Decryption Header Lifetime**: In `SFU_COM_YMODEM_DataPktRxCpltCallback()`, the local loader must retain a local copy of the firmware metadata header across the entire YMODEM transfer because `SE_Decrypt_Init()` does not copy the metadata struct and requires it to remain valid until `SE_Decrypt_Finish()`.
3. **Word-Aligned Packet Buffer**: `m_aPacketData` in `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.c` must be 4-byte aligned (`__attribute__((aligned(4)))`) with capacity `SFU_COM_YMODEM_PACKET_1K_SIZE + SFU_COM_YMODEM_PACKET_DATA_INDEX + SFU_COM_YMODEM_PACKET_TRAILER_SIZE`.
4. **Flash Slot Cleanliness**: Bytes in an active slot past the verified firmware length must remain erased; enforced by `VerifySlot()` and remediated by `CleanUpSlot()`.
5. **Control-Flow Integrity Token**: `uFlowProtectValue` must match `FLOW_CTRL_RUNTIME_PROTECT` before re-verification and `FLOW_CTRL_STATIC_PROTECT` after re-checking static protections; mismatch traps execution in an infinite loop.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This firmware package exposes no HTTP endpoints or host CLI binaries. External interaction occurs over **UART serial protocols** (YMODEM loader and diagnostic trace), **STM32CubeMX `.ioc` project descriptors**, **wireless AT-slave interfaces** (LoRaWAN and Sigfox projects), and **C service boundaries**.

### Serial UART Protocols

| Interface | Implementation File | Wire Format, Framing, and Status Behavior |
|---|---|---|
| YMODEM Firmware Loader | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.c` | UART transport via `SFU_LL_UART_Init`, `SFU_LL_UART_DeInit`, `SFU_LL_UART_Transmit`. Supports 128-byte and 1024-byte (`SFU_COM_YMODEM_PACKET_1K_SIZE`) CRC-protected frames via `ReceivePacket()`. Header packet carries filename and ASCII file size (`SFU_COM_YMODEM_FILE_SIZE_LENGTH`) parsed by `Str2Int()` (decimal or `0x` and `0X` hexadecimal). Single-byte control responses sent via `SFU_COM_Serial_PutByte()` with timeout `SFU_COM_LOADER_SERIAL_TIME_OUT`. Optional `MINICOM_YMODEM` framing mode. |
| Bootloader Serial Trace | `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_trace.c` | Blocking null-terminated string transmit via `SFU_COM_Serial_PutString()` using `SFU_COM_TRACE_SERIAL_TIME_OUT`. Disables `stdout` buffering via `setvbuf(stdout, NULL, _IONBF, 0)` on GCC. Emits structured lines prefixed with `= [SBOOT] STATE:` and `= [EXCPT]`. |

### Internal Bootloader C Service Contracts

| Module | Function Signatures | Contract and Return Status |
|---|---|---|
| Boot Core | `SFU_BOOT_InitErrorTypeDef SFU_BOOT_RunSecureBootService()`; `void SFU_BOOT_ForceReboot(void)` | Launches secure boot FSM; forces MCU reset on critical failure |
| YMODEM COM | `SFU_ErrorStatus SFU_COM_Init(void)`; `SFU_ErrorStatus SFU_COM_DeInit(void)`; `SFU_ErrorStatus SFU_COM_YMODEM_Receive(SFU_COM_YMODEM_StatusTypeDef *peCOMStatus, uint32_t *puSize)`; `SFU_ErrorStatus SFU_COM_Serial_PutByte(uint8_t uParam)`; `SFU_ErrorStatus SFU_COM_Serial_PutString(uint8_t *pString)` | Initializes UART; drives YMODEM receive loop invoking weak callbacks `SFU_COM_YMODEM_HeaderPktRxCpltCallback(uint32_t uFileSize)` and `SFU_COM_YMODEM_DataPktRxCpltCallback(uint8_t *pData, uint32_t uSize)` |
| Local Loader | `SFU_ErrorStatus SFU_LOADER_Init(void)`; `SFU_ErrorStatus SFU_LOADER_DeInit(void)`; `SFU_ErrorStatus SFU_LOADER_DownloadNewUserFw(SFU_LOADER_StatusTypeDef *peSFU_LOADER_Status, uint32_t *pDwlSlot, uint32_t *pSize)` | Overrides weak YMODEM callbacks to validate header, decrypt stream, and program flash slot |
| Firmware Image | `SFU_IMG_InitStatusTypeDef SFU_IMG_InitImageHandling(void)`; `SFU_ErrorStatus SFU_IMG_DetectFW(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_VerifyActiveImgMetadata(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_VerifyActiveImg(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_VerifyActiveSlot(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_VerifyEmptyActiveSlot(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_ControlActiveImgTag(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_LaunchActiveImg(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_InvalidateCurrentFirmware(uint32_t SlotNumber)`; `uint16_t SFU_IMG_GetActiveFwVersion(uint32_t SlotNumber)`; `SFU_ErrorStatus SFU_IMG_CheckFwVersion(uint16_t CurrentVersion, uint16_t CandidateVersion)`; `uint32_t SFU_IMG_GetFwImageSlot(SE_FwRawHeaderTypeDef *pFwImageHeader)`; `SFU_ErrorStatus SFU_IMG_Validation(uint32_t SlotNumber, SE_FwRawHeaderTypeDef *pFWImageHeader)` | Full slot metadata verification, signature verification (`SE_FW_IMAGE_COMPLETE`), anti-rollback enforcement, header persistence, and execution handoff |
| New Image Descriptor | `void SFU_IMG_GetDownloadAreaInfo(uint32_t DwlSlot, SFU_FwImageFlashTypeDef *pArea)`; `SFU_ErrorStatus SFU_IMG_InstallAtNextReset(uint8_t *fw_header)` | Populates slot flash geometry; `SFU_IMG_InstallAtNextReset` immediately returns `SFU_SUCCESS` in 1-image mode |
| Crypto Interface | `SE_ErrorStatus SFU_Decrypt_Init(...)`, `SFU_Decrypt_Append(...)`, `SFU_Decrypt_Finish(...)`; `SE_ErrorStatus SFU_AuthenticateFW_Init(...)`, `SFU_AuthenticateFW_Append(...)`, `SFU_AuthenticateFW_Finish(...)`; `SE_ErrorStatus SFU_VerifyHeaderSignature(SE_StatusTypeDef *peSE_Status, SE_FwRawHeaderTypeDef *pxFwRawHeader)` | PKCS#11 streaming decryption, authentication (`C_EncryptUpdate` on `AuthenticateSession`), and header verification returning `SE_SUCCESS` or `SE_ERROR` |
| KMS Blobs | `SFU_ErrorStatus SFU_KMS_BlobToInstall(void)`; `SFU_ErrorStatus SFU_KMS_GetBlobInstallInfo(uint8_t **ppHdr, uint8_t **ppFlash)`; `SFU_ErrorStatus SFU_KMS_EraseBlob(void)`; `SFU_KMS_BlobInstallStateTypeDef SFU_KMS_CheckPendingBlobInstallation(void)` | Detects, locates, and cleans up KMS key blobs across `SLOT_DWL_1` through `SLOT_DWL_1 + SFU_NB_MAX_DWL_AREA - 1` |
| Error Services | `SFU_ErrorStatus SFU_BOOT_SetLastExecError(uint32_t uLastExecError)`; `void SFU_BOOT_IrqExceptionHandler(SFU_EXCPT_IdTypeDef eExceptionId)`; `void SFU_BOOT_StateExceptionHandler(SFU_BOOT_StateMachineTypeDef eStateMachineState)`; `SFU_ErrorStatus SFU_EXCPT_Check_Code(SFU_EXCPT_IdTypeDef eExceptionId)`; `void SFU_EXCPT_Security_Error(void)`; `void SFU_EXCPT_ResetExceptionHandler(SFU_EXCPT_IdTypeDef eExceptionId)` | Persists fault cause in `SE_BootInfoTypeDef`, handles ISR and post-reset security exceptions |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Secure Boot FSM and Double Security Verification
`SFU_BOOT_SM_Run()` in `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.c` dispatches states through a static function-pointer table `fnStateMachineTable[]`. Conditional compilation gates loader states (`SECBOOT_LOADER == SECBOOT_USE_LOCAL_LOADER` or `SECBOOT_USE_STANDALONE_LOADER`) and KMS states (`KMS_ENABLED`).

```c
/* Deterministic FSM dispatch and double security verification (sfu_boot.c) */
while (running) {
  fnStateMachineTable[ctx.CurrState]();
}

void SFU_BOOT_SM_VerifyUserFwSignature(void) {
  /* 1. Confirm runtime protections were reached without glitching */
  FLOW_CONTROL_CHECK(uFlowProtectValue, FLOW_CTRL_RUNTIME_PROTECT);
  /* 2. Reset flow token and re-apply static hardware protections */
  FLOW_CONTROL_INIT(uFlowProtectValue, FLOW_CTRL_INIT_VALUE);
  e_ret_status = SFU_LL_SECU_CheckApplyStaticProtections();
  FLOW_CONTROL_CHECK(uFlowProtectValue, FLOW_CTRL_STATIC_PROTECT);
  /* 3. Re-check dynamic protections (any mismatch traps in infinite loop) */
  /* 4. Authenticate active image payload against fw_image_header_validated */
  if (SFU_IMG_VerifyActiveImg(active_slot) == SFU_SUCCESS) {
    ctx.CurrState = STATE_EXECUTE_USER_FW;
  } else {
    ctx.CurrState = STATE_HANDLE_CRITICAL_FAILURE;
  }
}
```

State progression rules:
1. **`SFU_BOOT_SM_CheckStatusOnReset`**: Calls `SE_INFO_ReadBootInfo(&e_se_status, &x_boot_info)` to snapshot `x_boot_info.LastExecStatus` before writing the current execution state via `SFU_BOOT_SetLastExecStatus()`. Evaluates prior execution errors (`SFU_BOOT_ManageLastExecStatus()`) and hardware reset flags (`SFU_BOOT_ManageResetSources()`, routing anomalies to `SFU_EXCPT_ResetExceptionHandler()`).
2. **`SFU_BOOT_SM_CheckNewFwToDownload` and `SFU_BOOT_SM_DownloadNewUserFw`**: Determines whether a local YMODEM download (`SFU_LOADER_DownloadNewUserFw()`) or standalone loader jump (`SFU_BOOT_LaunchStandaloneLoader()`) is requested. Two compile-time implementations of `SFU_BOOT_SM_DownloadNewUserFw()` handle local versus standalone download flows.
3. **`SFU_BOOT_SM_CheckKMSBlobToInstall` and `SFU_BOOT_SM_InstallKMSBlob`**: When `KMS_ENABLED` is defined, `SFU_KMS_BlobToInstall()` iterates `i` in `0 .. SFU_NB_MAX_DWL_AREA - 1` checking non-zero `SlotStartAdd[SLOT_DWL_1 + i]` for a dedicated KMS blob header. If pending (`SFU_KMS_CheckPendingBlobInstallation()`), BFU fetches header and flash pointers via `SFU_KMS_GetBlobInstallInfo()`, installs the keys into KMS, and erases the download region via `SFU_KMS_EraseBlob()`.
4. **`SFU_BOOT_SM_CheckUserFwStatus`**: Calls `SFU_IMG_DetectFW()`, `SFU_IMG_VerifyActiveImgMetadata()` (which calls `CheckAndGetFWHeader()`, `ParseFWInfo()`, and `VerifyHeaderSignature()`), `SFU_IMG_VerifyActiveSlot()`, and `SFU_IMG_CheckFwVersion()` to enforce monotonic anti-rollback versioning.
5. **`SFU_BOOT_SM_VerifyUserFwSignature`**: Executes the double static and dynamic check above, then invokes `SFU_IMG_VerifyActiveImg()` -> `VerifyFwSignature()` -> `VerifyFwSignatureScatter()` using `SE_FW_IMAGE_COMPLETE` and `MemoryCompare()`.
6. **`SFU_BOOT_SM_ExecuteUserFw`**: Confirms active image tag (`SFU_IMG_ControlActiveImgTag()`), tears down bootloader peripherals (`SFU_BOOT_DeInit()`), and jumps via `SFU_IMG_LaunchActiveImg()`.

### 7.2 Single-Image Download, Decryption, and Validation
- **Slot Geometry**: `SFU_IMG_GetDownloadAreaInfo(DwlSlot, pArea)` in `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.c` maps the download target directly to `SlotStartAdd[DwlSlot]`, size `SLOT_SIZE(DwlSlot)`, and payload offset `SFU_IMG_IMAGE_OFFSET`. Because 1-image BFU uses no swap slot, `SFU_IMG_InstallAtNextReset()` simply returns `SFU_SUCCESS`.
- **YMODEM Streaming Loader**: `SFU_COM_YMODEM_Receive()` receives packet 0, converts the ASCII size field via `Str2Int()` (supporting `0x` and `0X` hex strings up to index `< 11U` via `ISVALIDHEX` and `CONVERTHEX`, or decimal digits), and invokes `SFU_COM_YMODEM_HeaderPktRxCpltCallback(uFileSize)`. Subsequent data frames trigger `SFU_COM_YMODEM_DataPktRxCpltCallback(pData, uSize)` (two compile-time variants in `sfu_loader.c`), which calls `SFU_LOADER_VerifyFwHeader()` (compiled at `-O0` via `__attribute__((optimize("O0")))`), copies metadata locally, streams ciphertext through `SFU_Decrypt_Init`, `SFU_Decrypt_Append`, `SFU_Decrypt_Finish`, and writes plaintext to flash.
- **Standalone Loader Validation**: Under `SECBOOT_LOADER == SECBOOT_USE_STANDALONE_LOADER`, `SFU_IMG_Validation()` in `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_common.c` writes the encrypted header and signature (`SE_FW_AUTH_LEN + SE_FW_HEADER_SIGN_LEN`) to `SlotHeaderAdd[SlotNumber]` via `SFU_LL_FLASH_Write()`, leaves the image state field unmodified, and writes the previous firmware fingerprint.

### 7.3 PKCS#11 Cryptographic Scheme Pipeline
In `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_interface_crypto_scheme.c`, key handles are resolved per image header via `SFU_GetAESKeyObject()` and `SFU_GetECDSAKeyObject()` into `CK_OBJECT_HANDLE`. Under `SECBOOT_CRYPTO_SCHEME == SECBOOT_AES128_GCM_AES128_GCM_AES128_GCM`, `SFU_AuthenticateFW_Append()` validates non-NULL input, output, and output-size pointers and calls `C_EncryptUpdate(AuthenticateSession, (CK_BYTE *)pInputBuffer, InputSize, pOutputBuffer, (CK_ULONG_PTR)pOutputSize)`, mapping `CK_RV == CKR_OK` to `SE_SUCCESS`.

### 7.4 FreeRTOS Tickless Low-Power and Queue Scheduling
Both inspected FreeRTOS `.ioc` applications configure preemptive priority scheduling (`configUSE_PREEMPTION=1`, 1000 Hz tick, SysTick and PendSV at priority 15, syscall-safe ISR ceiling `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY=5`, TIM17 HAL timebase at priority 0). Producers push `uint16_t` messages to a 1-slot dynamic queue consumed by the receiver task. In `FreeRTOS_LowPower.ioc`, `configUSE_TICKLESS_IDLE=1` suppresses periodic SysTick interrupts during idle windows so the MCU enters low-power sleep between queue transfers; `FreeRTOS_Queues.ioc` disables tickless idle (`0`) and runs producer at priority 24 above consumer at priority 8.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Parameter or Macro | Source | Default or Observed Values | Effect |
|---|---|---|---|
| `SECBOOT_LOADER` | BFU build config | `SECBOOT_USE_LOCAL_LOADER`, `SECBOOT_USE_STANDALONE_LOADER` | Selects embedded YMODEM loader vs standalone loader handoff and `SFU_IMG_Validation()` header commit |
| `SECBOOT_CRYPTO_SCHEME` | BFU crypto config | `SECBOOT_AES128_GCM_AES128_GCM_AES128_GCM` | Selects PKCS#11 AES-128-GCM decryption and authentication path |
| `KMS_ENABLED` | BFU build config | Defined or undefined | Includes KMS blob check and install states in `fnStateMachineTable[]` |
| `MINICOM_YMODEM` | `sfu_com_loader.c` | Defined or undefined | Enables alternative `myIdx` packet buffering offset for Minicom clients |
| `SFU_VERBOSE_DEBUG_MODE` | `sfu_fwimg_common.c` | Defined or undefined | Enables extended signature verification diagnostic traces |
| `RCC.MSIClockRange`, `RCC.*Freq_Value` | `.ioc` manifests | `RCC_MSIRANGE_11`; 48 MHz SYSCLK, AHB, APB1, APB2, APB3, HCLK3, RNG (`RCC_RNGCLKSOURCE_MSI`); 16 MHz I2S2; 32 kHz LSCO | Sets system and peripheral clock tree (`HSE=8 MHz`, `HSI=16 MHz`, `LSE=32768 Hz`, `LSI=32 kHz`, PLL VCO 384 MHz) |
| `FREERTOS.configTOTAL_HEAP_SIZE`, `HEAP_NUMBER` | `.ioc` manifests | `4096` bytes, `heap_4`; `configUSE_TICKLESS_IDLE` (`1` LowPower, `0` Queues) | Controls RTOS dynamic heap allocator and tickless sleep |
| `ProjectManager.HeapSize`, `StackSize`, `CompilerOptimize` | `.ioc` manifests | Heap `0x400`, Stack `0x800`, Optimize `6` | Linker RAM sizing and EWARM V8 optimization level |

### Error Taxonomy and Security Boundary Handling
- **Persistent Specific Error Recording**: Before invoking `SFU_BOOT_StateExceptionHandler(eStateMachineState)`, callers record granular faults via `SFU_BOOT_SetLastExecError(uLastExecError)`, which performs a read-modify-write on `SE_BootInfoTypeDef` (`SE_INFO_ReadBootInfo` then `SE_INFO_WriteBootInfo`). `SFU_BOOT_StateExceptionHandler()` asserts `IS_SFU_SM_STATE(eStateMachineState)` and prioritizes stored `LastExecError` over generic FSM state mapping while checking consecutive error thresholds.
- **Reset versus Runtime Exceptions**:
  - `SFU_EXCPT_ResetExceptionHandler()` detects reset-cause faults such as `SFU_EXCPT_WATCHDOG_RESET` (`= [EXCPT] WATCHDOG RESET FAULT!`).
  - `SFU_EXCPT_RuntimeExceptionHandler()` runs inside ISR context (via `SFU_BOOT_IrqExceptionHandler()`) for attacks such as `SFU_EXCPT_TAMPERING_FAULT`, using ISR-safe `TRACE_IRQ` logging (`= [EXCPT] TAMPERING FAULT!`). Both handlers expose explicit customization points for mass erase or device lockdown.
- **Hardening and Edge Cases**:
  - `SFU_LOADER_VerifyFwHeader()` disables compiler optimization (`__attribute__((optimize("O0")))` outside `__ICCARM__`) to prevent redundant security checks from being optimized away.
  - `ReceivePacket()` refreshes the hardware watchdog during potentially long serial waits to avoid spurious `SFU_EXCPT_WATCHDOG_RESET` faults.
  - `SFU_COM_Serial_PutString()` returns `SFU_ERROR` on NULL pointers; `SFU_AuthenticateFW_Append()` returns `SE_ERROR` if any buffer or size pointer is NULL.
  - `SFU_KMS_BlobToInstall()` skips unconfigured download slots (`SlotStartAdd[SLOT_DWL_1 + i] == 0U`).
  - `SFU_IMG_Validation()` maps flash write failures to `SFU_IMG_FLASH_WRITE_FAILED` via `STATUS_FWIMG`.

### Deployment Model
Provision the target **STM32WL55JCIx** (`NUCLEO-WL55JC` or `LoRa-E5` hardware) by flashing the compiled 1-Image BFU binary over SWD (ST-LINK), locking static hardware protections on first boot (`SFU_BOOT_SystemSecurity_Config()`), and delivering encrypted and authenticated user application firmware updates over UART YMODEM or a standalone loader.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Workflows
1. **STM32CubeMX + IAR EWARM V8**: Open any `.ioc` manifest (such as `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_LowPower/FreeRTOS_LowPower.ioc`) in STM32CubeMX 6.1.0 (`DB.6.0.10`), regenerate code with `KeepUserCode=true`, compile in EWARM V8 (`CompilerOptimize=6`), and flash onto `NUCLEO-WL55JC`.
2. **GNU Make and STM32CubeIDE**: Build Makefile targets directly from the directories containing `Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_IOToggle/STM32CubeIDE/Debug/makefile` or `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRa-E5-develop-package/Projects/Applications/Basic/Debug/makefile`:
   ```sh
   make -f Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_IOToggle/STM32CubeIDE/Debug/makefile all
   ```
3. **BFU Execution and YMODEM Update**: Flash the 1-Image BFU image, attach a UART terminal at the configured board baud rate to inspect `= [SBOOT]` traces, trigger firmware download, and transmit a header-signed and encrypted binary over YMODEM (define `MINICOM_YMODEM` if transferring from Minicom).

### Verification and Test Checklist
- **Boot FSM and Security**: Verify `FLOW_CONTROL_CHECK` traps on injected state corruption, confirm `SFU_BOOT_SM_VerifyUserFwSignature()` re-executes `SFU_LL_SECU_CheckApplyStaticProtections()`, and test `SFU_EXCPT_WATCHDOG_RESET` and `SFU_EXCPT_TAMPERING_FAULT` forensic logging.
- **Image Integrity and Loader**: Confirm `SFU_IMG_CheckFwVersion()` blocks version downgrades, `VerifySlot()` rejects trailing non-erased bytes, `Str2Int()` rejects malformed or oversized hex strings (`>= 11` chars), and `SFU_COM_YMODEM_DataPktRxCpltCallback()` preserves metadata until `SE_Decrypt_Finish()`.
- **RTOS and Peripherals**: Validate producer-consumer delivery over `osqueue` and `osQueue`, confirm tickless sleep transitions when `configUSE_TICKLESS_IDLE=1`, and verify TIM17 ticks independently of SysTick.

### Ordered Reimplementation Steps
1. **Board, Clock, and Flash Map**: Implement STM32WL55JCIx RCC 48 MHz MSI clock init (`SystemClock_Config`), `NVIC_PRIORITYGROUP_4`, TIM17 HAL timebase, and single-image flash slot tables (`SlotStartAdd`, `SlotHeaderAdd`, `SLOT_SIZE`, `SFU_IMG_IMAGE_OFFSET`).
2. **Low-Level Security and BootInfo Persistence**: Implement UART, internal Flash (`SFU_LL_FLASH_Write`), static and runtime protection checks (`SFU_LL_SECU_CheckApplyStaticProtections`), flow-control macros, and persistent `SE_BootInfoTypeDef` storage.
3. **PKCS#11 Crypto and KMS Layer**: Implement `SFU_GetAESKeyObject`, `SFU_GetECDSAKeyObject`, streaming `SFU_Decrypt_*` and `SFU_AuthenticateFW_*`, `SFU_VerifyHeaderSignature`, and `SFU_KMS_*` slot scanning and cleanup.
4. **Firmware Image Engine**: Implement `ParseFWInfo`, `CheckAndGetFWHeader`, `VerifyHeaderSignature`, `VerifyFwSignature`, `VerifyFwSignatureScatter`, `VerifySlot`, `CleanUpSlot`, `MemoryCompare`, `SFU_IMG_GetDownloadAreaInfo`, and `SFU_IMG_*` lifecycle functions.
5. **YMODEM COM, Trace, and Local Loader**: Implement `SFU_COM_Init`, `SFU_COM_Serial_PutString`, `SFU_COM_Serial_PutByte`, `ReceivePacket`, `Str2Int`, `SFU_COM_YMODEM_Receive`, and `SFU_LOADER_*` callbacks with `-O0` header validation and local metadata preservation.
6. **Boot FSM, Exception Handlers, and Reference Applications**: Assemble `SFU_BOOT_RunSecureBootService`, `SFU_BOOT_SM_Run` dispatch table, `SFU_BOOT_StateExceptionHandler`, `SFU_EXCPT_*` handlers, and the CubeMX FreeRTOS, KMS, LoRaWAN, Sigfox, SubGHz PHY, and peripheral projects.

### Grounded Source Provenance

**Inspected Package, Documentation, Build, and Project Manifests**:
`LICENSE`, `License.md`, `README.md`, `Release_Notes.html`, `package.xml`, `Projects/Release_Notes.html`, `Projects/STM32CubeProjectsList.html`, `_htmresc/ReleaseNotes.html`, `_htmresc/mini-st.css`, `_htmresc/mini-st_2020.css`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_LowPower/FreeRTOS_LowPower.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_Queues/FreeRTOS_Queues.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_Semaphore/FreeRTOS_Semaphore.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_StopMode/FreeRTOS_StopMode.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_ThreadCreation/FreeRTOS_ThreadCreation.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_ThreadFlags/FreeRTOS_ThreadFlags.ioc`, `Projects/NUCLEO-WL55JC/Applications/FreeRTOS/FreeRTOS_Timers/FreeRTOS_Timers.ioc`, `Projects/NUCLEO-WL55JC/Applications/KMS/KMS_Blob_Example/KMS_Blob_Example.ioc`, `Projects/NUCLEO-WL55JC/Applications/KMS/KMS_Derive_Key/KMS_Derive_Key.ioc`, `Projects/NUCLEO-WL55JC/Applications/KMS/KMS_Embedded_AES_Keys/KMS_Embedded_AES_Keys.ioc`, `Projects/NUCLEO-WL55JC/Applications/KMS/KMS_Embedded_RSA_Key/KMS_Embedded_RSA_Key.ioc`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRa-E5-develop-package/Projects/Applications/Basic/Debug/makefile`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRaWAN_AT_Slave/LoRaWAN_AT_Slave.ioc`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRaWAN_AT_Slave_DualCore/LoRaWAN_AT_Slave_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRaWAN_End_Node/LoRaWAN_End_Node.ioc`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRaWAN_End_Node_DualCore/LoRaWAN_End_Node_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Applications/LoRaWAN/LoRaWAN_End_Node_DualCoreFreeRTOS/LoRaWAN_End_Node_DualCoreFreeRTOS.ioc`, `Projects/NUCLEO-WL55JC/Applications/Sigfox/Sigfox_AT_Slave/Sigfox_AT_Slave.ioc`, `Projects/NUCLEO-WL55JC/Applications/Sigfox/Sigfox_AT_Slave_DualCore/Sigfox_AT_Slave_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Applications/Sigfox/Sigfox_PushButton/Sigfox_PushButton.ioc`, `Projects/NUCLEO-WL55JC/Applications/Sigfox/Sigfox_PushButton_DualCore/Sigfox_PushButton_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Applications/SubGHz_Phy/SubGHz_Phy_PingPong/SubGHz_Phy_PingPong.ioc`, `Projects/NUCLEO-WL55JC/Applications/SubGHz_Phy/SubGHz_Phy_PingPong_DualCore/SubGHz_Phy_PingPong_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Examples/ADC/ADC_AnalogWatchdog/ADC_AnalogWatchdog.ioc`, `Projects/NUCLEO-WL55JC/Examples/ADC/ADC_MultiChannelSingleConversion/ADC_MultiChannelSingleConversion.ioc`, `Projects/NUCLEO-WL55JC/Examples/ADC/ADC_Oversampling/ADC_Oversampling.ioc`, `Projects/NUCLEO-WL55JC/Examples/ADC/ADC_SingleConversion_TriggerSW_IT/ADC_SingleConversion_TriggerSW_IT.ioc`, `Projects/NUCLEO-WL55JC/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA/ADC_SingleConversion_TriggerTimer_DMA.ioc`, `Projects/NUCLEO-WL55JC/Examples/COMP/COMP_CompareGpioVsVrefInt_IT/COMP_CompareGpioVsVrefInt_IT.ioc`, `Projects/NUCLEO-WL55JC/Examples/COMP/COMP_CompareGpioVsVrefInt_Window_IT/COMP_CompareGpioVsVrefInt_Window_IT.ioc`, `Projects/NUCLEO-WL55JC/Examples/CORTEX/CORTEXM_MPU/CORTEXM_MPU.ioc`, `Projects/NUCLEO-WL55JC/Examples/CORTEX/CORTEXM_ModePrivilege/CORTEXM_ModePrivilege.ioc`, `Projects/NUCLEO-WL55JC/Examples/CORTEX/CORTEXM_ProcessStack/CORTEXM_ProcessStack.ioc`, `Projects/NUCLEO-WL55JC/Examples/CORTEX/CORTEXM_SysTick/CORTEXM_SysTick.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRC/CRC_Bytes_Stream_7bit_CRC/CRC_Bytes_Stream_7bit_CRC.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRC/CRC_Data_Reversing_16bit_CRC/CRC_Data_Reversing_16bit_CRC.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRC/CRC_Example/CRC_Example.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRC/CRC_UserDefinedPolynomial/CRC_UserDefinedPolynomial.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRYP/CRYP_AESModes/CRYP_AESModes.ioc`, `Projects/NUCLEO-WL55JC/Examples/CRYP/CRYP_DMA/CRYP_DMA.ioc`, `Projects/NUCLEO-WL55JC/Examples/DAC/DAC_SignalsGeneration/DAC_SignalsGeneration.ioc`, `Projects/NUCLEO-WL55JC/Examples/DAC/DAC_SimpleConversion/DAC_SimpleConversion.ioc`, `Projects/NUCLEO-WL55JC/Examples/DMA/DMA_FLASHToRAM/DMA_FLASHToRAM.ioc`, `Projects/NUCLEO-WL55JC/Examples/DMA/DMA_MUXSYNC/DMA_MUXSYNC.ioc`, `Projects/NUCLEO-WL55JC/Examples/DMA/DMA_MUX_RequestGen/DMA_MUX_RequestGen.ioc`, `Projects/NUCLEO-WL55JC/Examples/DMA/DMA_SecureTransfer_DualCore/DMA_SecureTransfer_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Examples/FLASH/FLASH_EraseProgram/FLASH_EraseProgram.ioc`, `Projects/NUCLEO-WL55JC/Examples/FLASH/FLASH_FastProgram/FLASH_FastProgram.ioc`, `Projects/NUCLEO-WL55JC/Examples/FLASH/FLASH_WriteProtection/FLASH_WriteProtection.ioc`, `Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_EXTI/GPIO_EXTI.ioc`, `Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_IOToggle/GPIO_IOToggle.ioc`, `Projects/NUCLEO-WL55JC/Examples/GPIO/GPIO_IOToggle/STM32CubeIDE/Debug/makefile`, `Projects/NUCLEO-WL55JC/Examples/GTZC/GTZC_MemoryWatermarkProtection_DualCore/GTZC_MemoryWatermarkProtection_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Examples/GTZC/GTZC_PeripheralProtection_DualCore/GTZC_PeripheralProtection_DualCore.ioc`, `Projects/NUCLEO-WL55JC/Examples/HAL/HAL_TimeBase/HAL_TimeBase.ioc`, `Projects/NUCLEO-WL55JC/Examples/HAL/HAL_TimeBase_RTC_ALARM/HAL_TimeBase_RTC_ALARM.ioc`, `Projects/NUCLEO-WL55JC/Examples/HAL/HAL_TimeBase_RTC_WKUP/HAL_TimeBase_RTC_WKUP.ioc`, `Projects/NUCLEO-WL55JC/Examples/HAL/HAL_TimeBase_TIM/HAL_TimeBase_TIM.ioc`, `Projects/NUCLEO-WL55JC/Examples/HSEM/HSEM_ProcessSync/HSEM_ProcessSync.ioc`, `Projects/NUCLEO-WL55JC/Examples/HSEM/HSEM_ReadLock/HSEM_ReadLock.ioc`.

**Inspected Core C Modules**:
`Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/app_sfu.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_boot.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_loader.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_trace.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_com_trace.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_def.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_error.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_error.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fsm_states.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_common.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_internal.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_regions.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_fwimg_services.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_interface_crypto_scheme.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_interface_crypto_scheme.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_kms.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_kms.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_loader.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_loader.h`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.c`, `Projects/NUCLEO-WL55JC/Applications/BFU_1_Image/1_Image_BFU/BFU/App/sfu_new_image.h`.

**Inspected Symbols**:
`SFU_BOOT_StateMachineContextTypeDef`, `SFU_BOOT_RunSecureBootService`, `SFU_BOOT_ForceReboot`, `SFU_BOOT_Init`, `SFU_BOOT_DeInit`, `SFU_BOOT_BspConfiguration`, `SFU_BOOT_SM_Run`, `SFU_BOOT_SM_CheckStatusOnReset`, `SFU_BOOT_SM_CheckNewFwToDownload`, `SFU_BOOT_SM_CheckKMSBlobToInstall`, `SFU_BOOT_SM_InstallKMSBlob`, `SFU_BOOT_SM_CheckUserFwStatus`, `SFU_BOOT_SM_DownloadNewUserFw`, `SFU_BOOT_SM_VerifyUserFwSignature`, `SFU_BOOT_SM_ExecuteUserFw`, `SFU_BOOT_SM_HandleCriticalFailure`, `SFU_BOOT_SM_RebootStateMachine`, `SFU_BOOT_LaunchStandaloneLoader`, `SFU_BOOT_CheckApplySecurityProtections`, `SFU_BOOT_SystemSecurity_Config`, `SFU_BOOT_SecuritySafetyCheck`, `SFU_BOOT_SetLastExecStatus`, `SFU_BOOT_ManageLastExecStatus`, `SFU_BOOT_ManageResetSources`, `SFU_CALLBACK_ANTITAMPER`, `SFU_CALLBACK_MEMORYFAULT`, `SFU_BOOT_InitErrorTypeDef`, `SFU_COM_Init`, `SFU_COM_DeInit`, `SFU_COM_YMODEM_Receive`, `SFU_COM_Serial_PutByte`, `Str2Int`, `ReceivePacket`, `SFU_COM_YMODEM_HeaderPktRxCpltCallback`, `SFU_COM_YMODEM_DataPktRxCpltCallback`, `SFU_COM_YMODEM_StatusTypeDef`, `SFU_COM_Serial_PutString`, `SFU_ErrorStatus`, `SFU_BOOT_SetLastExecError`, `SFU_BOOT_IrqExceptionHandler`, `SFU_BOOT_StateExceptionHandler`, `SFU_EXCPT_Check_Code`, `SFU_EXCPT_Security_Error`, `SFU_EXCPT_Init`, `SFU_EXCPT_DeInit`, `SFU_EXCPT_ResetExceptionHandler`, `SFU_EXCPT_RuntimeExceptionHandler`, `SFU_EXCPT_IdTypeDef`, `SFU_BOOT_StateMachineTypeDef`, `MemoryCompare`, `VerifyHeaderSignature`, `VerifyFwSignatureScatter`, `ParseFWInfo`, `CheckAndGetFWHeader`, `VerifyFwSignature`, `VerifySlot`, `CleanUpSlot`, `SFU_IMG_InitImageHandling`, `SFU_IMG_InvalidateCurrentFirmware`, `SFU_IMG_VerifyActiveImgMetadata`, `SFU_IMG_VerifyActiveImg`, `SFU_IMG_VerifyActiveSlot`, `SFU_IMG_VerifyEmptyActiveSlot`, `SFU_IMG_ControlActiveImgTag`, `SFU_IMG_LaunchActiveImg`, `SFU_IMG_GetActiveFwVersion`, `SFU_IMG_DetectFW`, `SFU_IMG_Validation`, `SFU_IMG_GetFwImageSlot`, `SFU_IMG_CheckFwVersion`, `SE_Ex_PayloadDescTypeDef`, `SFU_IMG_StatusTypeDef`, `SFU_IMG_InitStatusTypeDef`, `SFU_IMG_ImgInstallStateTypeDef`, `SFU_GetAESKeyObject`, `SFU_GetECDSAKeyObject`, `SFU_Decrypt_Init`, `SFU_Decrypt_Append`, `SFU_Decrypt_Finish`, `SFU_AuthenticateFW_Init`, `SFU_AuthenticateFW_Append`, `SFU_AuthenticateFW_Finish`, `SFU_VerifyHeaderSignature`, `SFU_KMS_BlobToInstall`, `SFU_KMS_GetBlobInstallInfo`, `SFU_KMS_EraseBlob`, `SFU_KMS_CheckPendingBlobInstallation`, `SFU_KMS_InitStatusTypeDef`, `SFU_KMS_BlobInstallStateTypeDef`, `SFU_LOADER_Init`, `SFU_LOADER_DeInit`, `SFU_LOADER_DownloadNewUserFw`, `SFU_LOADER_VerifyFwHeader`, `SFU_LOADER_StatusTypeDef`, `SFU_IMG_InstallAtNextReset`, `SFU_IMG_GetDownloadAreaInfo`, `SFU_FwImageFlashTypeDef`.