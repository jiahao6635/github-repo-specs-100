# sml1145/xiaofan — Reimplementation Specification

- **Rank**: 7
- **Repository**: `sml1145/xiaofan`
- **URL**: https://github.com/sml1145/xiaofan
- **Commit / Snapshot**: `9d8937369626ceb8a1584dd0a25c5862aaaaa931` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

**XiaoFan (小翻)** (`com.xiaofan.bangfan`) is a multi-utility Android application combining hands-free reading automation, offline voice control, a local AI assistant hub, exact-time lock-screen alarms, periodic weather refreshes, Bluetooth remote control, network diagnostics, and offline board and card games. This repository is a `jadx` v1.4.7 decompilation snapshot of the compiled Android APK (version `3.3`, `versionCode` `15` in `resources/AndroidManifest.xml` and `README.md`; repository metadata references `v2.1`), containing 4,648 files (3,483 decompiled Java files totaling ~29.2 MB) where first-party `com.xiaofan.bangfan` code is flattened alongside decompiled third-party runtime libraries and extracted XML resources.

**Core Capabilities**:
- Automated hands-free page turning via an Android Accessibility Service paired with an overlay floating ball (`FloatBallService`), camera presence detection, ad detection (`sources/com/xiaofan/bangfan/AdDetector.java`), offline voice commands (`VoiceControlService`), and Bluetooth remote control (`BluetoothRemoteService`).
- Built-in document reader (`ReaderActivity`), AI assistant and offline voice brain (`AssistantActivity`, `VoiceBrainActivity`, plus package visibility for `com.aliyun.tongyi`), speed testing (`SpeedTestActivity`), and usage statistics (`DataActivity`).
- Exact lock-screen alarm engine (`sources/com/xiaofan/bangfan/AlarmAlertActivity.java`, `sources/com/xiaofan/bangfan/AlarmRingService.java`, `XiaoFanAlarm.AlarmReceiver`) with boot and clock-change rescheduling (`BootReceiver`), plus four offline games (`GomokuActivity`, `XiangqiActivity`, `GoActivity`, `DdzActivity`).

**Scope and Non-Goals**: This specification targets a clean-room Android reimplementation of the `com.xiaofan.bangfan` application architecture, manifest contracts, services, receivers, permissions, and verified runtime primitives. External cloud backends (such as `com.aliyun.tongyi` services), closed-source native binaries, and compiling raw `jadx` output directly are out of scope.

## 2. Tech Stack, Runtime, and Dependencies

The target runtime is **Android 7.0 through Android 14** (`minSdkVersion = 24`, `targetSdkVersion = 34`, `compileSdkVersion = 34`, codename `14`), originally authored in **Kotlin 1.9.0** (evidenced by `@Metadata(..., mv = {1, 9, 0})` in `sources/kotlin/ExceptionsKt.java` and `sources/kotlin/LazyKt.java`) and compiled to JVM and Dalvik bytecode using `androidx.core.app.CoreComponentFactory` with `largeHeap = true` and `extractNativeLibs = false`. Because no Gradle manifests exist in this decompiled archive, a clean reimplementation supplies all bundled third-party packages via standard Maven artifacts rather than re-compiling decompiled library classes.

| Dependency Family | Role in Application | Grounded Evidence in Snapshot |
|---|---|---|
| Kotlin Stdlib 1.9.0 | Core types, lazy delegates, deep recursion, exception helpers, builtins | `sources/kotlin/KotlinVersion.java`, `sources/kotlin/DeepRecursiveScopeImpl.java`, `resources/kotlin/kotlin.kotlin_builtins` |
| Kotlinx Coroutines | Structured concurrency, coroutine debugging stack markers | `sources/kotlinx/coroutines/AbstractCoroutine.java`, `sources/kotlinx/coroutines/AbstractTimeSource.java`, `sources/_COROUTINE/ArtificialStackFrames.java` |
| AndroidX Core, Activity, AppCompat, Fragment | Predictive back (`Api34Impl`), fragment transitions, `FileProvider`, compat APIs | `resources/META-INF/androidx.activity_activity.version`, `resources/META-INF/androidx.appcompat_appcompat-resources.version`, `sources/androidx/activity/Api34Impl.java`, `sources/androidx/fragment/app/SpecialEffectsController.java` |
| AndroidX ConstraintLayout, Emoji2, Lifecycle, Startup, ProfileInstaller | Motion tooling, process lifecycle, startup initialization, baseline AOT profiles | `sources/androidx/constraintlayout/motion/widget/DesignTool.java`, `resources/AndroidManifest.xml`, `resources/META-INF/androidx.annotation_annotation-experimental.version` |
| Android Support v4 Compat | Legacy notification side channel and `Parcelizer` compatibility stubs | `sources/android/support/v4/app/INotificationSideChannel.java`, `sources/android/support/v4/app/RemoteActionCompatParcelizer.java`, `sources/android/support/v4/graphics/drawable/IconCompatParcelizer.java` |
| Material Components | Bottom sheets, snackbars, navigation drawers, FAB animators, password toggles | `resources/res/anim/design_bottom_sheet_slide_in.xml`, `resources/res/layout/design_bottom_sheet_dialog.xml`, `resources/res/drawable/design_password_eye.xml` |
| OkHttp 3 and Okio | HTTP client addressing, authentication, async timeouts, Base64, public suffix data | `sources/okhttp3/Address.java`, `sources/okhttp3/Authenticator.java`, `resources/okhttp3/internal/publicsuffix/NOTICE`, `sources/okio/AsyncTimeout.java`, `sources/okio/Base64.java` |
| WebRTC | Hardware video decoding and real-time audio source capture | `sources/org/webrtc/AndroidVideoDecoder.java`, `sources/org/webrtc/AudioSource.java` |

## 3. Architecture, Directory Layout, and Module Structure

XiaoFan follows a **component-driven Android architecture** defined centrally in `resources/AndroidManifest.xml`, decomposed into five runtime layers:
1. **Presentation Layer**: 17 portrait-locked Activities (`SplashActivity` launcher, `MainActivity` and `FunctionPanelActivity` single-task hubs, utility and AI screens, lock-screen `AlarmAlertActivity`, and a four-game hub) styled with Material Components resources.
2. **Background and Automation Services**: Three typed Foreground Services (`FloatBallService`, `VoiceControlService`, `BluetoothRemoteService`), one alarm playback service (`AlarmRingService`), and one system-bound Accessibility Service (`PageTurnAccessibilityService`) supported by `AdDetector`.
3. **Broadcast Event and Scheduling Layer**: Three application receivers (`XiaoFanAlarm.AlarmReceiver`, `WeatherRefreshReceiver`, `BootReceiver`) plus `ProfileInstallReceiver`.
4. **Providers and Initialization**: `androidx.core.content.FileProvider` for URI-scoped file sharing and `androidx.startup.InitializationProvider` for pre-launch library bootstrapping.
5. **Embedded Runtime Layer**: Flattened decompiled trees for Kotlin 1.9.0, Coroutines, AndroidX, OkHttp, Okio, and WebRTC.

| Logical Module | Responsibility | Grounded Paths |
|---|---|---|
| Repository Metadata | Project documentation, MIT license, VCS ignore rules | `README.md`, `LICENSE`, `.gitignore` |
| Application Manifest | Declares package `com.xiaofan.bangfan`, SDK targets, 39 permissions, 17 activities, 5 services, 4 receivers, 2 providers | `resources/AndroidManifest.xml` |
| First-Party Core (`com.xiaofan.bangfan`) | Ad surface detection, full-screen lock-screen alarm UI, alarm audio and vibration service | `sources/com/xiaofan/bangfan/AdDetector.java`, `sources/com/xiaofan/bangfan/AlarmAlertActivity.java`, `sources/com/xiaofan/bangfan/AlarmRingService.java` |
| Material Animations and Layouts | Bottom sheet and snackbar transitions, FAB motion specs, navigation menus, text-input icons, error tints | `resources/res/anim/design_bottom_sheet_slide_in.xml`, `resources/res/anim/design_bottom_sheet_slide_out.xml`, `resources/res/anim/design_snackbar_in.xml`, `resources/res/anim/design_snackbar_out.xml`, `resources/res/animator/design_appbar_state_list_animator.xml`, `resources/res/layout/design_bottom_sheet_dialog.xml`, `resources/res/layout/design_navigation_menu.xml`, `resources/res/color/design_box_stroke_color.xml` |
| AndroidX UI and Lifecycle | API 34 back gestures, cancellable callbacks, fragment special-effects orchestration, motion design tooling | `sources/androidx/activity/Api34Impl.java`, `sources/androidx/activity/BackEventCompat.java`, `sources/androidx/activity/Cancellable.java`, `sources/androidx/fragment/app/SpecialEffectsController.java`, `sources/androidx/fragment/app/SpecialEffectsControllerFactory.java`, `sources/androidx/constraintlayout/motion/widget/DesignTool.java` |
| Kotlin 1.9.0 Stdlib Primitives | Deep recursion trampoline, version comparison, lazy wrappers, exception formatting, char and hash helpers, annotations | `sources/kotlin/DeepRecursiveFunction.java`, `sources/kotlin/DeepRecursiveKt.java`, `sources/kotlin/DeepRecursiveScope.java`, `sources/kotlin/DeepRecursiveScopeImpl.java`, `sources/kotlin/KotlinVersion.java`, `sources/kotlin/ExceptionsKt__ExceptionsKt.java`, `sources/kotlin/InitializedLazyImpl.java`, `sources/kotlin/CharCodeKt.java`, `resources/kotlin/collections/collections.kotlin_builtins`, `resources/kotlin/annotation/annotation.kotlin_builtins` |
| Coroutine Diagnostics | Coroutine base abstractions, time source hooks, artificial creation and boundary stack frames | `sources/kotlinx/coroutines/AbstractCoroutine.java`, `sources/kotlinx/coroutines/AbstractTimeSource.java`, `sources/_COROUTINE/ArtificialStackFrames.java`, `sources/_COROUTINE/CoroutineDebuggingKt.java`, `sources/_COROUTINE/_BOUNDARY.java`, `sources/_COROUTINE/_CREATION.java` |
| Networking and Media | HTTP connection addressing, proxy auth, socket timeouts, Base64 encoding, WebRTC video decode and audio capture | `sources/okhttp3/Address.java`, `sources/okhttp3/Authenticator.java`, `sources/okio/AsyncTimeout.java`, `sources/okio/Base64.java`, `sources/org/webrtc/AndroidVideoDecoder.java`, `sources/org/webrtc/AudioSource.java` |

## 4. Entry Points and Execution Flow

XiaoFan has **one exported UI launcher**, **one exported Accessibility Service**, **two exported BroadcastReceivers**, and **one auto-run Startup Provider**, all declared in `resources/AndroidManifest.xml`:

1. **Process Bootstrapping**: Android loads `androidx.core.app.CoreComponentFactory` and invokes `androidx.startup.InitializationProvider` (authority `com.xiaofan.bangfan.androidx-startup`), which runs `EmojiCompatInitializer`, `ProcessLifecycleInitializer`, and `ProfileInstallerInitializer` synchronously before the first Activity starts.
2. **Interactive Launch Flow**: The launcher starts `com.xiaofan.bangfan.SplashActivity` (`exported = true`, `SplashTheme`, `ACTION_MAIN`, `CATEGORY_LAUNCHER`). On first run or missing critical permissions (overlay, accessibility, microphone, camera), execution transitions through `PrepActivity` before entering `MainActivity` (`launchMode = singleTask`).
3. **Hub Dispatch**: From `MainActivity` or `FunctionPanelActivity` (`launchMode = singleTask`), the user navigates to vertical non-exported Activities:
   - AI and Voice: `AssistantActivity`, `VoiceBrainActivity`, or external app handoff to `com.aliyun.tongyi`.
   - Reading and Diagnostics: `ReaderActivity`, `SpeedTestActivity`, `DataActivity`.
   - Bluetooth Remote: `BtRemoteActivity` and `BtRemoteConsoleActivity`.
   - Games: `GamesHubActivity` routing to `GomokuActivity`, `XiangqiActivity`, `GoActivity`, and `DdzActivity`.
4. **System-Initiated Background Flows**:
   - **Boot and Time Change**: `BootReceiver` (`exported = true`) intercepts `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, and `TIMEZONE_CHANGED` to restore scheduled alarms and weather refresh triggers.
   - **Alarm Trigger and Dismissal**: `XiaoFanAlarm.AlarmReceiver` handles `com.xiaofan.bangfan.action.ALARM_FIRE` by starting `AlarmRingService` (`sources/com/xiaofan/bangfan/AlarmRingService.java`) and raising `AlarmAlertActivity` (`sources/com/xiaofan/bangfan/AlarmAlertActivity.java`) over the lock screen; `com.xiaofan.bangfan.action.ALARM_DISMISS` stops ringing and closes the alert.
   - **Accessibility and Automation**: Android binds `PageTurnAccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`), which cooperates with `AdDetector`, `FloatBallService`, `VoiceControlService`, and `BluetoothRemoteService` to execute automated page turns.
   - **Weather and Profile Maintenance**: `WeatherRefreshReceiver` handles `com.xiaofan.bangfan.action.WEATHER_REFRESH`; `ProfileInstallReceiver` executes AOT profile actions under `android.permission.DUMP`.

```text
Android System
  ├── InitializationProvider -> EmojiCompat, ProcessLifecycle, ProfileInstaller
  ├── Launcher Intent -> SplashActivity -> [PrepActivity] -> MainActivity (singleTask)
  │     ├── FunctionPanelActivity (singleTask) -> FloatBallService | VoiceControlService | BluetoothRemoteService
  │     ├── AssistantActivity | VoiceBrainActivity | ReaderActivity | SpeedTestActivity | DataActivity
  │     ├── BtRemoteActivity -> BtRemoteConsoleActivity
  │     └── GamesHubActivity -> GomokuActivity | XiangqiActivity | GoActivity | DdzActivity
  ├── BootReceiver (BOOT_COMPLETED, MY_PACKAGE_REPLACED, TIME_SET, TIMEZONE_CHANGED) -> Reschedule Alarms & Weather
  ├── AlarmReceiver (ALARM_FIRE | ALARM_DISMISS) -> AlarmRingService + AlarmAlertActivity (singleInstance, LockScreen)
  ├── WeatherRefreshReceiver (WEATHER_REFRESH) -> Background Weather Update
  └── PageTurnAccessibilityService (BIND_ACCESSIBILITY_SERVICE) <-> AdDetector + Page-Turn Triggers
```

## 5. Core Data Models, Schemas, and State

### 5.1 Android Component State Contracts

Every Activity in `resources/AndroidManifest.xml` enforces `screenOrientation = portrait` and handles `configChanges` for `screenSize`, `orientation`, and `keyboardHidden` without Activity recreation. Task and foreground-service state invariants are:

| Component Group | Key State Invariants |
|---|---|
| Hub Activities (`MainActivity`, `FunctionPanelActivity`) | `exported = false`, `launchMode = singleTask`; single retained instance per task to prevent duplicate control hubs |
| Lock-Screen Alarm UI (`AlarmAlertActivity`) | `exported = false`, `launchMode = singleInstance`, `taskAffinity = ""`, `excludeFromRecents = true`, `showOnLockScreen = true`, `turnScreenOn = true` |
| Standard Feature Activities (13 remaining screens) | `exported = false`, standard launch mode, portrait locked |
| `FloatBallService` | Foreground service types `microphone` and `camera`, plus special-use subtype `floating_ball_page_turn_and_presence_detection` |
| `VoiceControlService` | Foreground service type `microphone`, non-exported |
| `BluetoothRemoteService` | Foreground service types `connectedDevice` and `mediaPlayback`, non-exported |
| `AlarmRingService` | Non-exported service managing alarm ringtone and vibration lifecycle |
| `PageTurnAccessibilityService` | Exported service bound via `BIND_ACCESSIBILITY_SERVICE` using XML resource `accessibility_config` |

### 5.2 UI Animation Resource Schema

The inspected bottom-sheet motion definitions (`resources/res/anim/design_bottom_sheet_slide_in.xml` and `resources/res/anim/design_bottom_sheet_slide_out.xml`) define symmetric paired animations governed by integer resource `bottom_sheet_slide_duration`:
- **Slide In**: interpolator `fast_out_linear_in`, vertical translate from `20%p` to `0`, alpha from `0` to `1`.
- **Slide Out**: interpolator `fast_out_slow_in`, vertical translate from `0` to `20%p`, alpha from `1` to `0`.

### 5.3 Inspected Kotlin 1.9.0 Runtime Models

The inspected `core_modules` files define immutable and trampoline state models used across Kotlin bytecode:

```kotlin
interface Lazy<out T> {
    val value: T
    fun isInitialized(): Boolean
}

class InitializedLazyImpl<out T>(override val value: T) : Lazy<T>, Serializable {
    override fun isInitialized(): Boolean = true
    override fun toString(): String = value.toString()
}

class KotlinVersion(val major: Int, val minor: Int, val patch: Int) : Comparable<KotlinVersion> {
    private val version: Int = versionOf(major, minor, patch) // requires 0..255 each
    fun isAtLeast(major: Int, minor: Int): Boolean
    fun isAtLeast(major: Int, minor: Int, patch: Int): Boolean
}

class DeepRecursiveFunction<T, R>(
    internal val block: suspend DeepRecursiveScope<T, R>.(T) -> R
)

abstract class DeepRecursiveScope<T, R> {
    abstract suspend fun callRecursive(value: T): R
    abstract suspend fun <U, S> callRecursive(fn: DeepRecursiveFunction<U, S>, value: U): S
}
```

**State Invariants**:
- `KotlinVersion` (`sources/kotlin/KotlinVersion.java`): `major`, `minor`, and `patch` must each lie in `IntRange(0, 255)`; `version` is packed as `(major << 16) + (minor << 8) + patch`. Two instances are equal if and only if their packed `version` integers match. `KotlinVersionCurrentValue.get()` (`sources/kotlin/KotlinVersionCurrentValue.java`) returns the runtime version singleton.
- `DeepRecursiveScopeImpl` (`sources/kotlin/DeepRecursiveScopeImpl.java`): Maintains mutable trampoline registers (`function`, `value`, `cont`, `result`). Before completion, `result` holds the sentinel `DeepRecursiveKt.UNDEFINED_RESULT`; upon completion, `resumeWith(result)` sets `this.cont = null` and stores `this.result = result`, terminating `runCallLoop()`.
- `DeprecationLevel` (`sources/kotlin/DeprecationLevel.java`): Enum providing `getEntries(): EnumEntries<DeprecationLevel>`.
- Marker classes `_BOUNDARY` (`sources/_COROUTINE/_BOUNDARY.java`) and `_CREATION` (`sources/_COROUTINE/_CREATION.java`): Stateless markers supplying simple class names for synthetic coroutine stack frames.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

XiaoFan is a standalone Android APK without a CLI interface or embedded HTTP server router; its external boundary consists of Android IPC contracts, device and network protocols, and the inspected Kotlin runtime API surface.

### 6.1 Android IPC, Broadcasts, Providers, and Package Queries

| Interface | Target Component (`resources/AndroidManifest.xml`) | Action, Authority, or Query | Access and Metadata |
|---|---|---|---|
| App Launcher | `com.xiaofan.bangfan.SplashActivity` | `android.intent.action.MAIN`, `android.intent.category.LAUNCHER` | `exported = true`, theme `SplashTheme` |
| Alarm Fire | `com.xiaofan.bangfan.XiaoFanAlarm.AlarmReceiver` | `com.xiaofan.bangfan.action.ALARM_FIRE` | `exported = false` |
| Alarm Dismiss | `com.xiaofan.bangfan.XiaoFanAlarm.AlarmReceiver` | `com.xiaofan.bangfan.action.ALARM_DISMISS` | `exported = false` |
| Weather Refresh | `com.xiaofan.bangfan.WeatherRefreshReceiver` | `com.xiaofan.bangfan.action.WEATHER_REFRESH` | `exported = false` |
| System Lifecycle | `com.xiaofan.bangfan.BootReceiver` | `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED` | `exported = true` |
| Accessibility Binding | `com.xiaofan.bangfan.PageTurnAccessibilityService` | `android.accessibilityservice.AccessibilityService` | `exported = true`, `BIND_ACCESSIBILITY_SERVICE`, XML `accessibility_config` |
| File Sharing Provider | `androidx.core.content.FileProvider` | Authority `com.xiaofan.bangfan.fileprovider` | `exported = false`, `grantUriPermissions = true`, XML `file_paths` |
| Startup Provider | `androidx.startup.InitializationProvider` | Authority `com.xiaofan.bangfan.androidx-startup` | `exported = false`, Emoji2, ProcessLifecycle, ProfileInstaller |
| Profile Installer | `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | `exported = true`, `android.permission.DUMP`, `directBootAware = false` |
| Package Visibility | Application `<queries>` block | Package `com.aliyun.tongyi`; launcher `MAIN` intents; `https` `ACTION_VIEW` intents | Grants Android 11+ visibility for AI handoff, app listing, and web viewing |

### 6.2 Device, Network, and Media Protocols

- **Bluetooth Remote Control**: Uses Classic Bluetooth (`BLUETOOTH`, `BLUETOOTH_ADMIN` up to API 30) and Android 12+ granular Bluetooth permissions (`BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`) backed by `BluetoothRemoteService` (`connectedDevice` and `mediaPlayback` foreground service types) and paired UI screens `BtRemoteActivity` and `BtRemoteConsoleActivity`.
- **Network, Wi-Fi, and Local Discovery**: Uses `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`, and `NEARBY_WIFI_DEVICES` (`usesPermissionFlags = 0x10000`, indicating `neverForLocation`), with cleartext HTTP permitted (`usesCleartextTraffic = true`) and OkHttp (`sources/okhttp3/Address.java`, `sources/okhttp3/Authenticator.java`) plus Okio (`sources/okio/AsyncTimeout.java`, `sources/okio/Base64.java`) providing transport primitives.
- **Real-Time Camera and Audio**: Captures front camera and microphone streams (`CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`) with WebRTC media primitives (`sources/org/webrtc/AndroidVideoDecoder.java`, `sources/org/webrtc/AudioSource.java`) for presence detection, voice commands, and media decoding.
- **System Integration**: Requests overlay drawing (`SYSTEM_ALERT_WINDOW`), system settings mutation (`WRITE_SETTINGS`), app usage telemetry (`PACKAGE_USAGE_STATS`), battery exemption (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`), and APK installation handoff (`REQUEST_INSTALL_PACKAGES`).

### 6.3 Inspected Kotlin Runtime Library APIs

| Symbol (`core_modules`) | Signature | Contract |
|---|---|---|
| `DeepRecursiveKt.invoke` | `<T, R> R invoke(DeepRecursiveFunction<T, R>, T)` | Executes recursive coroutine block on heap via `DeepRecursiveScopeImpl.runCallLoop()` |
| `DeepRecursiveScope.callRecursive` | `Object callRecursive(T, Continuation<? super R>)` | Suspends current step and enqueues recursive call on trampoline |
| `ArtificialStackFrames.coroutineCreation` | `StackTraceElement coroutineCreation()` | Synthesizes `_CREATION` coroutine debug stack frame |
| `ArtificialStackFrames.coroutineBoundary` | `StackTraceElement coroutineBoundary()` | Synthesizes `_BOUNDARY` coroutine debug stack frame |
| `CoroutineDebuggingKt.artificialFrame` | `StackTraceElement artificialFrame(Throwable, String)` | Builds synthetic `StackTraceElement` using `getARTIFICIAL_FRAME_PACKAGE_NAME()` |
| `ExceptionsKt__ExceptionsKt.stackTraceToString` | `String stackTraceToString(Throwable)` | Formats stack trace via `StringWriter` and `PrintWriter` |
| `ExceptionsKt__ExceptionsKt.addSuppressed` | `void addSuppressed(Throwable, Throwable)` | Appends suppressed cause when receiver and exception are distinct references |
| `CharCodeKt.Char` | `char Char(int code)` | Converts `code` in `0..65535` to `char`; throws `IllegalArgumentException` outside range |
| `CharCodeJVMKt.m270Charxj2QHRw` | `char m270Charxj2QHRw(short code)` | Unsigned 16-bit mask `(char) (65535 & code)` |
| `CompareToKt.compareTo` | `<T> int compareTo(Comparable<? super T>, T)` | Null-checked delegation to `comparable.compareTo(t)` |
| `HashCodeKt.hashCode` | `int hashCode(Object)` | Null-safe hash returning `0` when receiver is `null` |
| `ArrayIntrinsicsKt.emptyArray` | `<T> T[] emptyArray()` | Reified intrinsic returning zero-length array |
| `LateinitKt.isInitialized` | `boolean isInitialized(KProperty0<?>)` | Compile-time intrinsic checking `lateinit` property backing state |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Hands-Free Page Turning, Presence Detection, and Ad Filtering

The primary automation loop coordinates four subsystems declared in `resources/AndroidManifest.xml`:
1. **Floating Control and Presence Detection (`FloatBallService`)**: Runs as a foreground service with `microphone` and `camera` service types and special-use subtype `floating_ball_page_turn_and_presence_detection`. It renders a persistent overlay window (`SYSTEM_ALERT_WINDOW`) for one-tap controls and monitors front-camera presence or microphone cues to trigger page turns automatically.
2. **Offline Voice Control (`VoiceControlService`)**: Runs under foreground service type `microphone`, capturing audio streams independently of UI focus and emitting command intents (next page, previous page, stop, assistant invocation) configured via `VoiceBrainActivity`.
3. **Bluetooth Remote Relay (`BluetoothRemoteService`)**: Runs under `connectedDevice` and `mediaPlayback` foreground service types, translating remote controller inputs or media key events from paired devices into page-turn or playback commands managed in `BtRemoteActivity` and `BtRemoteConsoleActivity`.
4. **Accessibility Gesture Execution and Ad Detection (`PageTurnAccessibilityService`, `AdDetector`)**: When enabled by the user, `PageTurnAccessibilityService` inspects active window hierarchies, consults `AdDetector` (`sources/com/xiaofan/bangfan/AdDetector.java`) to detect overlay or splash advertisements, and dispatches synthetic accessibility gestures to advance pages in `ReaderActivity` or third-party apps.

### 7.2 Exact Alarm and Weather Scheduling State Machine

```text
[Scheduled] --(BOOT_COMPLETED | MY_PACKAGE_REPLACED | TIME_SET | TIMEZONE_CHANGED)--> BootReceiver
    -> Recompute next trigger timestamps -> Register AlarmManager exact alarms & WEATHER_REFRESH

[Scheduled] --(Exact Alarm Fires: com.xiaofan.bangfan.action.ALARM_FIRE)--> AlarmReceiver
    -> Start AlarmRingService (audio playback + VIBRATE + WAKE_LOCK)
    -> Launch AlarmAlertActivity (singleInstance, USE_FULL_SCREEN_INTENT, showOnLockScreen, turnScreenOn)
    -> State: [Ringing]

[Ringing] --(User Dismisses: com.xiaofan.bangfan.action.ALARM_DISMISS)--> AlarmReceiver
    -> Stop AlarmRingService -> Finish AlarmAlertActivity -> Reschedule repeating alarm if configured
    -> State: [Idle or Scheduled]
```

- Exact timing relies on `SCHEDULE_EXACT_ALARM` and `USE_EXACT_ALARM`, paired with `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` to prevent Doze-mode deferral.
- `AlarmAlertActivity` (`sources/com/xiaofan/bangfan/AlarmAlertActivity.java`) uses `taskAffinity = ""`, `excludeFromRecents = true`, and `launchMode = singleInstance` so waking the device over the lock screen never disturbs the user's `MainActivity` back stack or leaves stale alarm cards in Android Recents.

### 7.3 Heap-Allocated Deep Recursion Trampoline (`DeepRecursiveScopeImpl`)

`sources/kotlin/DeepRecursiveKt.java` and `sources/kotlin/DeepRecursiveScopeImpl.java` implement stack-safe recursion by converting nested `suspend` calls into an iterative heap loop:

```text
function invoke(deepRecursiveFunction, initialValue):
    scope = new DeepRecursiveScopeImpl(deepRecursiveFunction.getBlock$kotlin_stdlib(), initialValue)
    return scope.runCallLoop()

function callRecursive(nextValue, continuation):
    this.cont = continuation
    this.value = nextValue
    DebugProbesKt.probeCoroutineSuspended(continuation)
    return COROUTINE_SUSPENDED

function callRecursive(otherFunction, nextValue, continuation):
    if otherFunction.block != this.function:
        this.cont = crossFunctionCompletion(this.function, continuation)
        this.function = otherFunction.block
    else:
        this.cont = continuation
    this.value = nextValue
    return COROUTINE_SUSPENDED

function runCallLoop():
    while true:
        r = this.result; c = this.cont
        if c == null: return Result.getOrThrow(r)
        if r != UNDEFINED_RESULT:
            this.result = UNDEFINED_RESULT
            c.resumeWith(r)
        else:
            invoke this.function(this, this.value, c) and resume c on sync return or exception
```

- Calling `DeepRecursiveScope.invoke` directly is prohibited (`@Deprecated(level = DeprecationLevel.ERROR)`) and unconditionally throws `UnsupportedOperationException`, forcing callers through `callRecursive`.
- When switching between two distinct `DeepRecursiveFunction` blocks, `crossFunctionCompletion` wraps the outer `Continuation` in an anonymous `Continuation` bound to `EmptyCoroutineContext.INSTANCE` that restores the previous `function` pointer when the nested call returns.

### 7.4 Bit-Packed Version Comparison and Synthetic Stack Frames

- **`KotlinVersion` (`sources/kotlin/KotlinVersion.java`)**: `versionOf(major, minor, patch)` validates `major`, `minor`, and `patch` against `IntRange(0, 255)` and packs them as `(major << 16) + (minor << 8) + patch`. `compareTo(other)` returns `this.version - other.version`, enabling constant-time ordering and `isAtLeast(major, minor, patch)` checks without chained branch cascades.
- **Coroutine Debug Stack Frames (`sources/_COROUTINE/ArtificialStackFrames.java`, `sources/_COROUTINE/CoroutineDebuggingKt.java`)**: `coroutineCreation()` and `coroutineBoundary()` capture a fresh `Exception()`, extract frame `0` (`fileName`, `lineNumber`), and emit `new StackTraceElement(ARTIFICIAL_FRAME_PACKAGE_NAME + '.' + name, "_", fileName, lineNumber)` so async stack traces visibly separate coroutine creation and suspension boundaries.
- **Exception Helpers (`sources/kotlin/ExceptionsKt__ExceptionsKt.java`)**: `addSuppressed` checks `$this$addSuppressed != exception` before delegating to `PlatformImplementationsKt.IMPLEMENTATIONS.addSuppressed`, preventing circular suppression exceptions; `stackTraceToString` writes into a `StringWriter` via `PrintWriter`, flushes, and returns the resulting string.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Manifest Flags and API-Gated Permission Configuration

| Setting or Permission Group (`resources/AndroidManifest.xml`) | Value or API Constraint | Behavioral Effect and Reimplementation Rule |
|---|---|---|
| SDK Versions | `minSdk = 24`, `targetSdk = 34`, `compileSdk = 34` | Enforces Android 14 foreground-service types and runtime notification permissions |
| Application Memory and I18n | `largeHeap = true`, `supportsRtl = true`, `allowBackup = true` | Allocates expanded Dalvik heap for offline AI, reader, and media buffers; enables RTL layouts |
| Packaging and Security Flags | `extractNativeLibs = false`, `usesCleartextTraffic = true`, `debuggable = true` | Keeps shared libraries uncompressed in APK; **hardening rule**: set `debuggable = false` and restrict cleartext traffic in release builds |
| Storage and Media Permissions | `READ_EXTERNAL_STORAGE` (`maxSdk = 32`); `READ_MEDIA_IMAGES`, `READ_MEDIA_AUDIO`, `READ_MEDIA_VIDEO` (API 33+) | Branch runtime permission requests at API 33 for `ReaderActivity` and local media import |
| Bluetooth Permissions | `BLUETOOTH`, `BLUETOOTH_ADMIN` (`maxSdk = 30`); `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE` (API 31+) | Branch runtime requests at API 31 before starting `BluetoothRemoteService` |
| Nearby Wi-Fi Privacy | `NEARBY_WIFI_DEVICES` with `usesPermissionFlags = 0x10000` | Declares `neverForLocation` on Android 13+; fall back to fine and coarse location on API 24 to 32 |
| Signature Isolation | `com.xiaofan.bangfan.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (`protectionLevel = signature`) | Restricts dynamically registered non-exported receivers to the same signing certificate |
| Optional Hardware | `camera.front`, `microphone`, `bluetooth` (`required = false`) | App remains installable on devices lacking front camera, mic, or Bluetooth |

### 8.2 Error Taxonomy and Edge Cases

- **Observed Runtime Exceptions (`core_modules`)**:
  - `IllegalArgumentException`: Raised by `KotlinVersion.versionOf` for components outside `0..255` and by `CharCodeKt.Char` for codes outside `0..65535`.
  - `UnsupportedOperationException`: Raised by `DeepRecursiveScope.invoke` if invoked instead of `callRecursive`.
  - `KotlinNullPointerException` (`sources/kotlin/KotlinNullPointerException.java`) and `NullPointerException` (via `Intrinsics.checkNotNullParameter`): Raised on non-null contract violations.
  - `KotlinNothingValueException` (`sources/kotlin/KotlinNothingValueException.java`): Raised when an expression typed as Kotlin `Nothing` returns unexpectedly at runtime.
- **Android Operational Edge Cases**:
  - **Android 14 Foreground Service SecurityException**: Starting `FloatBallService` (`microphone` and `camera`), `VoiceControlService` (`microphone`), or `BluetoothRemoteService` (`connectedDevice` and `mediaPlayback`) without first holding the matching runtime permissions throws `SecurityException` on API 34; `PrepActivity` and service entry points must verify permissions before calling `startForeground`.
  - **Optional Hardware Degradation**: Because `camera.front`, `microphone`, and `bluetooth` are `required = false`, feature modules must query `PackageManager.hasSystemFeature` and disable unavailable modes cleanly rather than crashing.
  - **Exact Alarm Revocation**: On API 31+, if the user revokes `SCHEDULE_EXACT_ALARM`, alarm scheduling must catch `SecurityException`, prompt the user toward exact-alarm settings, or fall back to inexact alarms.
  - **Clock and Timezone Shifts**: `BootReceiver` must recalculate absolute alarm trigger epochs on `TIME_SET` and `TIMEZONE_CHANGED` to prevent missed or prematurely firing alarms.
  - **Accessibility Disconnects**: Android may revoke `PageTurnAccessibilityService` after app updates or low-memory kills; `FloatBallService` and `MainActivity` must re-check active accessibility binding before dispatching page turns.

### 8.3 Packaging and Deployment

Package as an Android APK or App Bundle (`applicationId = com.xiaofan.bangfan`, `versionCode = 15`, `versionName = 3.3`) with `extractNativeLibs = false` so native libraries remain page-aligned inside the APK. Include Baseline Profile assets consumed by `ProfileInstallerInitializer` and `ProfileInstallReceiver` for faster cold starts. Configure `FileProvider` (`com.xiaofan.bangfan.fileprovider`) and `REQUEST_INSTALL_PACKAGES` carefully if supporting in-app APK updates, ensuring downloaded packages are verified before installation intent dispatch.

## 9. Build, Run, Test, and Reimplementation Guide

Because this repository is a `jadx` v1.4.7 decompilation snapshot without Gradle build files (`README.md`), reimplementation begins by scaffolding a clean Android Gradle project targeting SDK 34 with Kotlin 1.9.0 and restoring standard Maven dependencies instead of compiling decompiled third-party Java sources.

### 9.1 Build, Run, and Test Commands

```bash
# Assemble debug APK for com.xiaofan.bangfan
gradle assembleDebug

# Run JVM unit tests (version packing, deep recursion, alarm math, ad rules, game logic)
gradle testDebugUnitTest

# Run instrumented tests on Android API 24 through API 34 devices or emulators
gradle connectedDebugAndroidTest

# Launch exported SplashActivity after installing the built APK with adb install -r
adb shell monkey -p com.xiaofan.bangfan 1

# Verify custom alarm broadcast handling in debug builds
adb shell am broadcast -a com.xiaofan.bangfan.action.ALARM_FIRE -p com.xiaofan.bangfan
```

### 9.2 Ordered Reimplementation Steps

1. **Project and Dependency Setup**: Create an Android Gradle application module (`package = com.xiaofan.bangfan`, `minSdk = 24`, `targetSdk = 34`, `compileSdk = 34`, `versionCode = 15`, `versionName = 3.3`, Kotlin `1.9.0`) declaring standard Maven artifacts for Kotlin Coroutines, AndroidX (`activity`, `appcompat`, `fragment`, `constraintlayout`, `core`, `emoji2`, `lifecycle`, `startup`, `profileinstaller`), Material Components, OkHttp 3, Okio, and WebRTC.
2. **Manifest and Resource Reconstruction**: Reproduce `resources/AndroidManifest.xml` declarations for all 17 portrait Activities, 5 Services (preserving exact foreground service types and `PROPERTY_SPECIAL_USE_FGS_SUBTYPE`), 3 app BroadcastReceivers, `FileProvider`, `InitializationProvider`, `<queries>` (including `com.aliyun.tongyi`), 39 permissions, and XML resources (`accessibility_config`, `file_paths`, `AppTheme`, `SplashTheme`, and bottom-sheet animations matching `resources/res/anim/design_bottom_sheet_slide_in.xml` and `resources/res/anim/design_bottom_sheet_slide_out.xml`).
3. **App Shell and Onboarding**: Implement `SplashActivity`, permission readiness flow in `PrepActivity`, and `singleTask` hubs (`MainActivity`, `FunctionPanelActivity`) with API-branched permission prompts for storage (API 33+), Bluetooth (API 31+), notifications (API 33+), overlay, and accessibility.
4. **Automation, Voice, Bluetooth, and Alarm Services**: Implement `PageTurnAccessibilityService` paired with `AdDetector`, `FloatBallService`, `VoiceControlService`, `BluetoothRemoteService`, `BootReceiver`, `XiaoFanAlarm.AlarmReceiver`, `AlarmRingService`, `AlarmAlertActivity`, and `WeatherRefreshReceiver`.
5. **Vertical Feature Modules**: Implement `ReaderActivity`, `AssistantActivity`, `VoiceBrainActivity`, `SpeedTestActivity`, `DataActivity`, `BtRemoteActivity`, `BtRemoteConsoleActivity`, and `GamesHubActivity` with `GomokuActivity`, `XiangqiActivity`, `GoActivity`, and `DdzActivity`.
6. **Hardening and Verification**: Flip `debuggable` to `false` for release builds, tighten network security where cleartext is unnecessary, and verify cold start, lock-screen alarm wake-up, boot rescheduling, and API 34 foreground-service transitions under instrumented testing.

### Grounded Source Provenance

- **Repository Root and Manifest**: `README.md`, `LICENSE`, `.gitignore`, `resources/AndroidManifest.xml`.
- **First-Party Application Sources**: `sources/com/xiaofan/bangfan/AdDetector.java`, `sources/com/xiaofan/bangfan/AlarmAlertActivity.java`, `sources/com/xiaofan/bangfan/AlarmRingService.java`.
- **Inspected Kotlin and Coroutine Runtime Modules**: `sources/_COROUTINE/ArtificialStackFrames.java`, `sources/_COROUTINE/CoroutineDebuggingKt.java`, `sources/_COROUTINE/_BOUNDARY.java`, `sources/_COROUTINE/_CREATION.java`, `sources/kotlin/ArrayIntrinsicsKt.java`, `sources/kotlin/BuilderInference.java`, `sources/kotlin/CharCodeJVMKt.java`, `sources/kotlin/CharCodeKt.java`, `sources/kotlin/CompareToKt.java`, `sources/kotlin/ContextFunctionTypeParams.java`, `sources/kotlin/DeepRecursiveFunction.java`, `sources/kotlin/DeepRecursiveKt.java`, `sources/kotlin/DeepRecursiveScope.java`, `sources/kotlin/DeepRecursiveScopeImpl.java`, `sources/kotlin/Deprecated.java`, `sources/kotlin/DeprecatedSinceKotlin.java`, `sources/kotlin/DeprecationLevel.java`, `sources/kotlin/DslMarker.java`, `sources/kotlin/ExceptionsKt.java`, `sources/kotlin/ExceptionsKt__ExceptionsKt.java`, `sources/kotlin/ExperimentalMultiplatform.java`, `sources/kotlin/ExperimentalStdlibApi.java`, `sources/kotlin/ExperimentalSubclassOptIn.java`, `sources/kotlin/ExperimentalUnsignedTypes.java`, `sources/kotlin/ExtensionFunctionType.java`, `sources/kotlin/Function.java`, `sources/kotlin/HashCodeKt.java`, `sources/kotlin/InitializedLazyImpl.java`, `sources/kotlin/KotlinNothingValueException.java`, `sources/kotlin/KotlinNullPointerException.java`, `sources/kotlin/KotlinVersion.java`, `sources/kotlin/KotlinVersionCurrentValue.java`, `sources/kotlin/LateinitKt.java`, `sources/kotlin/Lazy.java`, `sources/kotlin/LazyKt.java`.
- **Bundled Framework, Library, and Resource Files**: `resources/META-INF/androidx.activity_activity.version`, `resources/META-INF/androidx.annotation_annotation-experimental.version`, `resources/META-INF/androidx.appcompat_appcompat-resources.version`, `resources/kotlin/annotation/annotation.kotlin_builtins`, `resources/kotlin/collections/collections.kotlin_builtins`, `resources/kotlin/kotlin.kotlin_builtins`, `resources/okhttp3/internal/publicsuffix/NOTICE`, `resources/res/anim/abc_fade_in.xml`, `resources/res/anim/design_bottom_sheet_slide_in.xml`, `resources/res/anim/design_bottom_sheet_slide_out.xml`, `resources/res/anim/design_snackbar_in.xml`, `resources/res/anim/design_snackbar_out.xml`, `resources/res/animator/design_appbar_state_list_animator.xml`, `resources/res/animator/design_fab_hide_motion_spec.xml`, `resources/res/animator/design_fab_show_motion_spec.xml`, `resources/res/color/design_box_stroke_color.xml`, `resources/res/color/design_error.xml`, `resources/res/color/design_icon_tint.xml`, `resources/res/drawable/abc_vector_test.xml`, `resources/res/drawable/design_fab_background.xml`, `resources/res/drawable/design_ic_visibility.xml`, `resources/res/drawable/design_ic_visibility_off.xml`, `resources/res/drawable/design_password_eye.xml`, `resources/res/drawable/design_snackbar_background.xml`, `resources/res/drawable/test_level_drawable.xml`, `resources/res/layout-sw600dp/design_layout_snackbar.xml`, `resources/res/layout/design_bottom_navigation_item.xml`, `resources/res/layout/design_bottom_sheet_dialog.xml`, `resources/res/layout/design_layout_snackbar.xml`, `resources/res/layout/design_layout_snackbar_include.xml`, `resources/res/layout/design_layout_tab_icon.xml`, `resources/res/layout/design_layout_tab_text.xml`, `resources/res/layout/design_menu_item_action_area.xml`, `resources/res/layout/design_navigation_item.xml`, `resources/res/layout/design_navigation_item_header.xml`, `resources/res/layout/design_navigation_item_separator.xml`, `resources/res/layout/design_navigation_item_subheader.xml`, `resources/res/layout/design_navigation_menu.xml`, `resources/res/layout/design_navigation_menu_item.xml`, `resources/res/layout/design_text_input_end_icon.xml`, `resources/res/layout/design_text_input_start_icon.xml`, `sources/android/support/v4/app/INotificationSideChannel.java`, `sources/android/support/v4/app/RemoteActionCompatParcelizer.java`, `sources/android/support/v4/graphics/drawable/IconCompatParcelizer.java`, `sources/androidx/activity/Api34Impl.java`, `sources/androidx/activity/BackEventCompat.java`, `sources/androidx/activity/Cancellable.java`, `sources/androidx/constraintlayout/motion/widget/DesignTool.java`, `sources/androidx/fragment/app/SpecialEffectsController.java`, `sources/androidx/fragment/app/SpecialEffectsControllerFactory.java`, `sources/kotlinx/coroutines/AbstractCoroutine.java`, `sources/kotlinx/coroutines/AbstractTimeSource.java`, `sources/okhttp3/Address.java`, `sources/okhttp3/Authenticator.java`, `sources/okio/AsyncTimeout.java`, `sources/okio/Base64.java`, `sources/org/webrtc/AndroidVideoDecoder.java`, `sources/org/webrtc/AudioSource.java`.
- **Inspected Symbols**: `ArtificialStackFrames` (`coroutineCreation`, `coroutineBoundary`), `CoroutineDebuggingKt` (`getARTIFICIAL_FRAME_PACKAGE_NAME`, `artificialFrame`), `_BOUNDARY`, `_CREATION`, `ArrayIntrinsicsKt` (`emptyArray`), `CharCodeJVMKt` (`m270Charxj2QHRw`), `CharCodeKt` (`Char`, `getCode`), `CompareToKt` (`compareTo`), `DeepRecursiveFunction`, `DeepRecursiveKt` (`invoke`), `DeepRecursiveScope` (`callRecursive`, `invoke`), `DeepRecursiveScopeImpl` (`getContext`, `resumeWith`, `callRecursive`, `crossFunctionCompletion`, `runCallLoop`), `DeprecationLevel` (`getEntries`), `ExceptionsKt`, `ExceptionsKt__ExceptionsKt` (`printStackTrace`, `getStackTrace`, `stackTraceToString`, `addSuppressed`, `getSuppressedExceptions`), `HashCodeKt` (`hashCode`), `InitializedLazyImpl` (`getValue`, `isInitialized`, `toString`), `KotlinNothingValueException`, `KotlinNullPointerException`, `KotlinVersion` (`getMajor`, `getMinor`, `getPatch`, `versionOf`, `toString`, `equals`, `hashCode`, `compareTo`, `isAtLeast`, `Companion`), `KotlinVersionCurrentValue` (`get`), `LateinitKt` (`isInitialized`), `Lazy` (`getValue`, `isInitialized`), and `LazyKt`.