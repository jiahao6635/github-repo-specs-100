# lorisgoglia/AUI_GlassyB_NReal — Reimplementation Specification

- **Rank**: 100
- **Repository**: `lorisgoglia/AUI_GlassyB_NReal`
- **URL**: https://github.com/lorisgoglia/AUI_GlassyB_NReal
- **Commit / Snapshot**: `7b0f7ca10d7e8542f37149710abddc3eabd6586e` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`AUI_GlassyB_NReal` (noted in `README.md` as `AUI Project 2022"3`) is a Unity mixed-reality (MR) and augmented-reality (AR) interactive application targeting Nreal smart glasses via the bundled Nreal MR SDK (`NRSDK` version `1.9.5`), assembled inside a Microsoft Mixed Reality Toolkit (MRTK) project scaffold.

- **Core Problem**: Deliver a head-worn mixed-reality Mars rover exploration minigame where a user pilots a rover across virtual terrain, discovers and captures wave-spawned alien targets ("germ slimes") within a timed session, avoids rock and barrier hazards, and receives a tiered planet score upon completion.
- **Observed Capabilities**:
  - Dual rover locomotion: right-hand gesture tracking through Nreal `NRInput.Hands` (`MovementRover`) and hold-to-move pointer UI controls (`GoStraight`, `GoBack`, `LeftMove`, `RightMove`).
  - Timed gameplay loop featuring pre-start countdown, 2-minute session clock, pause and resume controls, session restart, and victory evaluation (`Timer`, `Spawneralien`, `ToCheck`, `WinCase`, `PlanetsWonNew`).
  - Collision knockback and stop gating against scene obstacles (`Collider1`, `ColliderRockAlien`), visual capture effects, and audio cues (`SoundActivation`).
  - Core Nreal SDK runtime services: HMD 6DoF and fallback tracking (`NRHMDPoseTracker`), native frame and camera calibration bridge (`NRFrame`), spatial trackable anchors (`NRAnchor`), AR background frustum rendering (`NRBackGroundRender`), initialization error dialog (`NRGlassesInitErrorTip`), and structured logging (`NRDebugger`).
- **Explicit Non-Goals**: No remote backend, persistent database, multiplayer networking, or standalone HTTP service exists; all runtime state lives in Unity scene GameObjects, `MonoBehaviour` components, and native Nreal device subsystems.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly C# (`12,856,529` bytes across `1,990` C# files), supplemented by ShaderLab (`232,112` bytes), PowerShell (`121,361` bytes), and auxiliary CI scripts (Java, Python, HTML, CSS, JavaScript). Target platforms are Android (Nreal glasses companion host) and Windows (editor and simulator), per `Assets/NRSDK/README.txt`.

| Layer | Package or Component | Version | Source Manifest | Role |
| :--- | :--- | :--- | :--- | :--- |
| XR Core | `com.unity.xr.arfoundation` | `4.1.7` | `Packages/manifest.json` | Cross-platform AR session abstraction |
| XR Core | `com.unity.xr.arcore` | `4.1.13` | `Packages/manifest.json` | Android ARCore subsystem and JNI bindings |
| XR Core | `com.unity.xr.openxr` | `1.6.0` | `Packages/manifest.json` | OpenXR runtime loader (pulls `com.unity.inputsystem` `1.4.4`) |
| XR Core | `com.unity.xr.legacyinputhelpers` | `2.1.8` | `Packages/manifest.json` | Legacy XR pose and tracked-device helpers |
| XR Core | `com.unity.xr.management` | `4.0.1` | `Packages/packages-lock.json` | Transitive XR loader lifecycle (`com.unity.xr.arsubsystems` `4.1.13`) |
| MR SDK | Nreal MR SDK (`NRKernal`) | `1.9.5` | `Assets/NRSDK/README.txt` | Native head, hand, anchor, and display integration |
| UI & Media | `com.unity.textmeshpro`, `com.unity.ugui`, `com.unity.timeline` | `3.0.6`, `1.0.0`, `1.4.8` | `Packages/manifest.json` | Canvas UI, text rendering, and timeline sequencing |
| Testing & IDE | `com.unity.test-framework`, `com.unity.ext.nunit` | `1.1.29`, `1.0.6` | `Packages/packages-lock.json` | EditMode and PlayMode NUnit test runner; Visual Studio `2.0.12`, Rider `2.0.7`, VS Code `1.2.4` |
| Engine Modules | Built-in Unity modules (`physics`, `terrain`, `audio`, `particlesystem`, `androidjni`, `xr`, `vr`, `ui`, `unitywebrequest`) | `1.0.0` | `Packages/manifest.json` | Core Unity runtime subsystems (33 built-in modules enabled) |
| MRTK Governance | VisualProfiler-Unity, Unity3dAsyncAwaitUtil, steamvr_unity_plugin, MRTK-Quest, Oculus Controller Art `1.1`, TextMesh Pro `1.0` | Pinned commits | `cgmanifest.json` | Inherited MRTK third-party component registrations |
| CI Tooling | `pygithub`, `gitpython` | `1.55`, `3.1.18` | `scripts/ci/requirements.txt` | Automated branch merge and PR tooling (`pipelines/mergetool.yml`) |

Note on engine compatibility: `Packages/manifest.json` resolves modern Unity 2020.3+ UPM packages (OpenXR `1.6.0`, ARCore `4.1.13`, TextMeshPro `3.0.6`), whereas inherited MRTK Azure Pipelines configurations (`pipelines/ci-daily.yml`, `pipelines/pr-2020.yaml`, `pipelines/README.md`) still parameterize Unity 2018, Unity 2019, and Unity 2020 build pools.

## 3. Architecture, Directory Layout, and Module Structure

The project follows a layered Unity architecture separating application gameplay scripts, top-level tutorial and scene helpers, vendored Nreal SDK runtime scripts (`NRKernal`), UPM package definitions, and inherited MRTK CI pipelines.

| Subsystem | Inspected File Paths | Primary Symbols | Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| Rover Locomotion & Hand Input | `Assets/Mars rover/Scripts/MovementRover.cs`, `Assets/Mars rover/Scripts/GoStraight.cs`, `Assets/Mars rover/Scripts/GoBack.cs`, `Assets/Mars rover/Scripts/LeftMove.cs`, `Assets/Mars rover/Scripts/RightMove.cs`, `Assets/Mars rover/Scripts/ResetRotation.cs`, `Assets/Mars rover/Scripts/KeepPosition.cs` | `MovementRover`, `GoStraight`, `GoBack`, `LeftMove`, `RightMove`, `ResetRotation`, `KeepPosition` | Translates Nreal right-hand gestures and UI pointer hold events into rover translation, yaw rotation, pose resets, and camera-relative HUD anchoring |
| Gameplay Session, Spawning & Scoring | `Assets/Mars rover/Scripts/Timer.cs`, `Assets/Mars rover/Scripts/Spawneralien.cs`, `Assets/Mars rover/Scripts/ToCheck.cs`, `Assets/Mars rover/Scripts/PlanetsWonNew.cs`, `Assets/Mars rover/Scripts/WinCase.cs` | `Timer`, `Spawneralien`, `ToCheck`, `PlanetsWonNew`, `WinCase` | Orchestrates countdown, 121-second timer, pause and restart states, 3-wave alien spawning, trigger capture (max 12), planet-tier calculation, and win transition |
| Collision, Audio & Scene Utility | `Assets/Mars rover/Scripts/Collider1.cs`, `Assets/Mars rover/Scripts/ColliderRockAlien.cs`, `Assets/Mars rover/Scripts/SoundActivation.cs`, `Assets/Mars rover/Scripts/AreaCheck.cs`, `Assets/Mars rover/Scripts/ChangeScene.cs`, `Assets/Mars rover/Scripts/CheckTags.cs` | `Collider1`, `ColliderRockAlien`, `SoundActivation`, `AreaCheck`, `ChangeScene`, `CheckTags` | Handles `"Rock"`, `"Barrier"`, and `"Alien"` trigger reactions, static `Resources` audio playback, area checks, and scene visibility gating |
| Root Scene & Tutorial Scripts | `Assets/Active.cs`, `Assets/BeginTutorial.cs`, `Assets/DisactiveMovement.cs`, `Assets/EndGame.cs`, `Assets/KeepRotation.cs` | Unity `MonoBehaviour` components | Top-level scene activation, tutorial entry, movement locking, end-game transitions, and rotation retention (accompanied by `Assets/Active.cs.meta` and `Assets/BeginTutorial.cs.meta`) |
| Nreal SDK Tracking & Optics | `Assets/NRSDK/Scripts/NRHMDPoseTracker.cs`, `Assets/NRSDK/Scripts/NRFrame.cs`, `Assets/NRSDK/Scripts/NRAnchor.cs` | `NRHMDPoseTracker`, `IExternSlamProvider`, `NRFrame`, `NRAnchor` | Bridges native Nreal SLAM poses, eye projection and distortion calibration, 6DoF capability adaptation, and trackable-backed scene anchors |
| Nreal SDK Rendering, Errors & Logging | `Assets/NRSDK/Scripts/NRBackGroundRender.cs`, `Assets/NRSDK/Scripts/NRGlassesInitErrorTip.cs`, `Assets/NRSDK/Scripts/NRDebugger.cs` | `NRBackGroundRender`, `NRGlassesInitErrorTip`, `NRDebugger`, `ILogHelper`, `DefaultLogHelper` | Projects AR camera background quad on the far frustum plane, displays auto-confirming hardware init failure UI, and provides level-filtered SDK logging |
| Packages, Docs & CI | `Packages/manifest.json`, `Packages/packages-lock.json`, `cgmanifest.json`, `ignore.conf`, `toc.yml`, `scripts/ci/requirements.txt`, `pipelines/README.md`, `pipelines/ci-daily.yml`, `pipelines/ci-packaging-dontpublish.yml`, `pipelines/ci-packaging-internal.yml`, `pipelines/ci-weekly-internal.yml`, `pipelines/docs-binaries.yml`, `pipelines/mergetool.yml`, `pipelines/packageupmpublic.yaml`, `pipelines/pr.yaml`, `pipelines/pr-2020.yaml`, `pipelines/pr-internal.yaml` | UPM and Azure Pipelines definitions | Package lock resolution, PlasticSCM ignore policy, DocFX navigation (`toc.yml`), governance tracking, and multi-stage CI validation |

## 4. Entry Points and Execution Flow

Because this is a Unity application, execution is driven by the Unity player lifecycle (`Awake`, `OnEnable`, `Start`, `Update`, `OnTriggerEnter`, `OnApplicationPause`, `OnDestroy`) and Unity EventSystem callbacks (`OnPointerDown`, `OnPointerUp`) rather than a C# `Main` method.

1. **XR Session and HMD Bootstrap**:
   - `NRHMDPoseTracker.Awake` and `NRHMDPoseTracker.OnEnable` initialize head-pose tracking and adapt requested tracking precision via `NRHMDPoseTracker.AutoAdaptTrackingType` and `NRHMDPoseTracker.AdaptTrackingType`.
   - Each frame, `NRFrame.OnPreUpdate` pulls the predicted display pose (`Pose.identity` fallback) and `LostTrackingReason` from `NRSessionManager.Instance.NativeAPI`, making calibrated poses and trackables queryable through `NRFrame.GetFramePresentHeadPose` and `NRFrame.GetTrackables`.
   - `NRBackGroundRender.OnEnable` attaches to a Unity `Camera`, recalculates far-frustum quad corners (`NRBackGroundRender.UpdateBackGroundMesh`), and activates the child `"background"` `MeshRenderer`.
   - If hardware glasses initialization fails, `NRGlassesInitErrorTip.Start` destroys any active `NRInputModule` to block conflicting XR input and `NRGlassesInitErrorTip.Init` binds the confirmation button plus a 5-second `AutoConfirm` timer.
2. **Mars Rover Scene Initialization**:
   - `Timer.Start` hides overlay panels (`menu`, `pauseGame`, `win`, `timeOver`).
   - `MovementRover.Start` snapshots initial rover spawn position (`pos`) and caches its `Rigidbody` (`rigid`).
   - `SoundActivation.Start` preloads `"SFX_EnemyHit03"` and `"camera-shutter-click-01"` audio clips from Unity `Resources` and caches `AudioSource`.
   - `Spawneralien.Start` records `center = transform.position` and launches the `TimeSpawnDefiner` coroutine to emit 3 waves of `germSlime` clones under `ground.transform`.
   - `CheckTags.Start` logs `aliensPrefab.name`, increments `alienCounter`, and deactivates the template `aliensPrefab`.
3. **Per-Frame Gameplay Loop**:
   - `Timer.Update` runs `Timer.Countdown` (locking `roverIsMoving.enabled = false` until `timeStart` reaches `1`), shows transient `goText` via `Timer.TimeGoText`, and then executes `Timer.FlowingTime`, updating `timerText` through `Timer.DisplayTime`.
   - `KeepPosition.Update` maintains HUD positioning at `camera.transform.position + (0, 0, 0.5)`; `ChangeScene.Update` keeps `hidedScene` inactive; `Spawneralien.Update` refreshes `center`.
   - User input arrives either continuously in `MovementRover.Update` (via `NRInput.Hands.GetHandState(HandEnum.RightHand)`) or from EventSystem pointer holds (`GoStraight`, `GoBack`, `LeftMove`, `RightMove`).
   - Physics trigger overlaps fire `ToCheck.OnTriggerEnter` (capture `"Alien"`, play `"photoEffect"`, spawn `DestroyedEffect`, increment counter up to `12`), `Collider1.OnTriggerEnter` (latch `stop = true` on `"Rock"` or `"Barrier"`), and `ColliderRockAlien.OnTriggerEnter` (apply `-Z` knockback).
   - `PlanetsWonNew.Update` (`PlanetsWonn`) and `WinCase.Update` parse `aliensFound.text` each frame; hitting `found == total` deactivates gameplay entities and clones, while timer expiry triggers `Timer.OpenMenu`.

## 5. Core Data Models, Schemas, and State

All domain entities are serialized Unity `MonoBehaviour` component states wired via scene Inspector references, paired with static singleton and registry caches in `NRKernal` and `SoundActivation`.

```csharp
// Core Gameplay & NRSDK State Contracts (reconstructed from inspected modules)
public struct RoverSessionState {
    public float timeStart;         // Pre-game countdown; reset to 4f on Restart(true)
    public float timeValue;         // Active clock seconds; reset to 121f on Restart(true)
    public float tempTime;          // Snapshot of timeValue preserved across pause
    public int numberAliensFound;   // Capped at 12 in ToCheck.OnTriggerEnter
    public int total;               // Target alien count compared by WinCase and PlanetsWonNew
    public int numberOfPlanets;     // Reward tier (four, three, lower tiers)
    public bool stop;               // Obstacle halt latch in Collider1
    public bool isPressed;          // Pointer hold state in GoStraight, GoBack, LeftMove, RightMove
}

namespace NRKernal {
    public enum LogLevel { Debug, Info, Warning, Error, Fatal } // Ordered severity filter
    public interface ILogHelper { void Log(LogLevel level, object message); }
    public interface IExternSlamProvider { Pose GetHeadPoseAtTime(UInt64 timeStamp); }
    public struct TrackingModeChangedResult { /* mode transition status payload */ }
    public enum TrackingType { Tracking6Dof /* plus lower-DoF fallback modes */ }
}
```

### Entity and State Invariants

| Component / Class | Key State Fields | Storage Scope | Invariants and Lifetimes |
| :--- | :--- | :--- | :--- |
| `Timer` | `timeStart`, `timeValue`, `tempTime`, `menu`, `pauseGame`, `win`, `timeOver`, `rover`, `ground`, `game`, `alien`, `alien2`, `spawn`, `spawn2`, `roverIsMoving`, `countdown`, `goText`, `timerText`, `alienFound`, `alienFoundLabel`, `alienTotal` | Scene `MonoBehaviour` | `timeStart` never drops below `1` during `Countdown`; `timeValue` clamps to `0` at expiry; `menu` overlays (`pauseGame`, `timeOver`, `win`) are mutually exclusive via explicit `SetActive` toggles |
| `Spawneralien` | `center`, `size`, `timeSpawn`, `aliensNumber`, `germSlime`, `ground`, `showSpawnArea` | Scene `MonoBehaviour` (2 instances referenced by `Timer`: `spawn`, `spawn2`) | Spawns `3` waves per coroutine invocation; each wave spawns `aliensNumber - 1` instances parented to `ground.transform`; `center` mirrors `transform.position` every frame |
| `MovementRover` | `pos` (`Vector3`), `rigid` (`Rigidbody`), `rightHandPose` (`Pose`), `rightHandPointerPose` (`Pose`) | Rover `MonoBehaviour` | `pos` is immutable after `Start`; `ResetPosition` restores `transform.position = pos`; hand updates abort cleanly when `rightHandState == null` |
| `ToCheck`, `WinCase`, `PlanetsWonNew` | `numberAliensFound`, `aliensFound` (`Text`), `DestroyedEffect`, `total`, `numPlanetsWon` (`Text`), `numberOfPlanets`, `four`, `three` | Scene `MonoBehaviour` | **Shared UI-Text State Coupling**: `ToCheck` writes integer string into `aliensFound.text` (capped `< 12`), and both `WinCase` and `PlanetsWonNew` read state back via `Int32.Parse(aliensFound.text)` every frame |
| `SoundActivation` | `germSound`, `photoEffect` (`AudioClip`), `audioSrc` (`AudioSource`) | Static fields initialized by scene `Start` | Singleton-by-convention; `PlaySound` assumes one active `SoundActivation` instance ran `Start` before any audio trigger |
| `NRAnchor` | `m_AnchorDict` (`Dictionary<int, NRAnchor>`), `Trackable` (`NRTrackable`), `m_IsSessionDestroyed` (`bool`) | Static registry + per-anchor `MonoBehaviour` | At most one `NRAnchor` per `trackable.GetDataBaseIndex()`; entry inserted in `Factory` and evicted in `OnDestroy`; updates halt permanently once `IsSessionDestroyed()` latches `true` |
| `NRBackGroundRender` | `m_Camera`, `m_Corners` (`Vector3[4]`), `m_PlaneMesh`, `m_Renderer`, `m_Material` | Camera `MonoBehaviour` | Requires `Camera` (`[RequireComponent(typeof(Camera))]`); child GameObject `"background"` created lazily on first `DrawBackGroundMesh` |
| `NRDebugger` | `m_LogHelper` (`ILogHelper`), `m_LogLevel` (`LogLevel`) | Static facade | All log calls no-op if `m_LogHelper == null` or `m_LogLevel > targetLevel`; `Debug` overloads compile out unless `DEBUG` symbol is defined |

### Configuration Schemas

- **`Packages/manifest.json` & `Packages/packages-lock.json`**: Standard UPM JSON schema mapping package IDs to SemVer strings (`manifest.json`) and lock entries `{ version, depth, source ("builtin" | "registry"), dependencies, url }` (`packages-lock.json`).
- **`cgmanifest.json`**: Component Governance v1 JSON schema (`{ "Version": 1, "Registrations": [ { "component" | "Component": { "type": "git" | "other" | "pip", ... }, "DevelopmentDependency"?: bool } ] }`).
- **`toc.yml`**: DocFX YAML array of `{ name, href, homepage? }` entries for MRTK documentation and API reference.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP REST routes, gRPC endpoints, or user-facing CLI binaries are implemented in the Unity application. All external interaction occurs across four programmatic and hardware boundaries: Unity UI EventSystem bindings, Unity physics tag protocols, the `NRKernal` native SDK API surface, and Azure Pipelines automation.

### Unity UI and Gameplay Scripting Surface

| Script / Class | Exposed Signature | Trigger Source | Behavior Contract |
| :--- | :--- | :--- | :--- |
| `GoStraight` | `OnPointerDown(PointerEventData)`, `OnPointerUp(PointerEventData)`, `public void Go()` | Canvas UI button press or direct UnityEvent | Sets `isPressed` flag or executes single-step terrain-sampled forward translation |
| `GoBack` | `OnPointerDown(PointerEventData)`, `OnPointerUp(PointerEventData)` | Canvas UI button | Holds `isPressed` to apply `Player.transform.Translate(0, 0, Force * Time.deltaTime)` |
| `LeftMove`, `RightMove` | `OnPointerDown(PointerEventData)`, `OnPointerUp(PointerEventData)` | Canvas UI buttons | Holds `isPressed` to apply `Player.transform.Rotate(0, Force * turnSpeed, 0)` |
| `MovementRover` | `public void ResetPosition()` | UI Reset button or UnityEvent | Teleports rover to initial `pos` captured in `Start` |
| `ResetRotation` | `public void ResetRotationNew()` | UI Reset button or UnityEvent | Assigns `transform.rotation = new Quaternion(0f, 0f, 0f, 0f)` |
| `Timer` | `public void isPause()`, `public void isNotPause()`, `public void Restart(bool restart)` | Pause, Resume, and Replay UI buttons | Transitions between playing, paused, and freshly reset (`timeStart = 4`, `timeValue = 121`) states |
| `Spawneralien` | `public void spawnAliensAgain()`, `public void _SpawnAliens()`, `public void SpawnAliens()`, `public void DisactiveAliensInRestart()` | `Timer` lifecycle calls and coroutines | Starts 3-wave spawning, spawns batches or individual clones, or deactivates active `"Alien"` objects |
| `SoundActivation` | `public static void PlaySound(string clip)` | `ToCheck` and gameplay triggers | Accepts `"germSound"` (`"SFX_EnemyHit03"`) or `"photoEffect"` (`"camera-shutter-click-01"`); unknown strings are silently ignored |
| `PlanetsWonNew` | `public void PlanetsWonn()` | `Update` and score-panel refresh | Recomputes planet count from `aliensFound.text` and updates `numPlanetsWon.text` |

### Physics Tag and Resource Contracts

| Contract Type | Exact Identifier | Producers & Consumers | Effect |
| :--- | :--- | :--- | :--- |
| Unity Tag | `"Alien"` | Spawned `germSlime` prefabs; read by `ToCheck`, `ColliderRockAlien`, `Spawneralien`, `Timer`, `WinCase`, `CheckTags` | Capture scoring, knockback `-100`, mass deactivation on pause, restart, timeout, or win |
| Unity Tag | `"Rock"` | Scene obstacles; read by `Collider1`, `ColliderRockAlien` | Latches `stop = true` in `Collider1`; translates `-5` on local Z in `ColliderRockAlien` |
| Unity Tag | `"Barrier"` | Scene boundary walls; read by `Collider1` | Latches `stop = true` in `Collider1` |
| Resources Audio | `"SFX_EnemyHit03"`, `"camera-shutter-click-01"` | Loaded via `Resources.Load<AudioClip>` in `SoundActivation.Start` | Bound to `"germSound"` and `"photoEffect"` cues |

### `NRKernal` Public Runtime API

| Class / Interface | Key Public Signatures | Purpose |
| :--- | :--- | :--- |
| `NRFrame` | `GetFramePresentHeadPose(ref Pose, ref LostTrackingReason, ref UInt64)`, `GetHeadPoseByTime(ref Pose, UInt64)`, `GetHeadPoseRecommend(ref Pose)` (obsolete), `GetDevicePoseFromHead(NativeDevice)`, `GetEyeProjectMatrix(out bool, float, float)`, `GetDeviceIntrinsicMatrix(NativeDevice)`, `GetDeviceDistortion(NativeDevice)`, `GetRGBCameraIntrinsicMatrix()`, `GetRGBCameraDistortion()`, `GetDeviceResolution(NativeDevice)`, `GetEyeFov(NativeDevice, ref NativeFov4f)`, `GetTrackables<T>(List<T>, NRTrackableQueryFilter)`, `GetWorldMatrixFromUnityToNative()` | Queries native head pose, optical intrinsics, distortion parameters, stereoscopic FOV, coordinate transforms, and AR trackables |
| `NRHMDPoseTracker` | `AutoAdaptTrackingType()`, `AdaptTrackingType(TrackingType)`, `IExternSlamProvider.GetHeadPoseAtTime(UInt64)` | Adapts 6DoF tracking against hardware capability flags and accepts external SLAM pose providers |
| `NRAnchor` | `public static NRAnchor Factory(NRTrackable trackable)` | Instantiates or returns cached world-locked anchor GameObject for a native trackable |
| `NRBackGroundRender` | `EnableARBackgroundRendering(bool updatemesh = true)`, `DisableARBackgroundRendering()`, `SetMaterial(Material mat)` | Controls camera-attached AR background mesh visibility and material |
| `NRGlassesInitErrorTip` | `public virtual void Init(string msg, Action confirm)` | Displays initialization failure message and invokes `confirm` on click or after 5 seconds |
| `NRDebugger` | `SetLogHelper(ILogHelper)`, `Debug(...)`, `Info(...)`, `Warning(...)`, `Error(...)`, `Fatal(...)` (6 overloads each) | Routes formatted SDK diagnostics to `DefaultLogHelper` or custom `ILogHelper` |

### External Registry and Reference Endpoints

- Unity Package Registry (`Packages/packages-lock.json`): `https://packages.unity.com`
- Nreal Developer Portal (`Assets/NRSDK/README.txt`, `Assets/NRSDK/Scripts/NRHMDPoseTracker.cs`): `https://developer.nreal.ai/develop` and `https://developer.nreal.ai/download`
- MRTK API Docs Target (`pipelines/README.md`): `https://docs.microsoft.com/dotnet/api/microsoft.mixedreality.toolkit`

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Gameplay Session State Machine, Scoring, and Win Logic

`Timer`, `ToCheck`, `WinCase`, and `PlanetsWonNew` coordinate as a distributed state machine coupled through active GameObject hierarchies and the `aliensFound.text` UI string.

```text
STATE_MACHINE RoverGameSession:
  INIT (Timer.Start):
    hide {menu, pauseGame, win, timeOver}

  PRE_START (Timer.Countdown):
    if timeStart > 1:
      roverIsMoving.enabled = false; goText.enabled = false
      timeStart = max(1, timeStart - Time.deltaTime)
      countdown.text = floor(timeStart); DisplayTime(timeValue)
    else: enable rover, run TimeGoText() coroutine, enter ACTIVE

  ACTIVE (Timer.FlowingTime + ToCheck + WinCase + PlanetsWonNew):
    if timeValue > 0:
      timeValue -= Time.deltaTime; tempTime = timeValue; DisplayTime(timeValue)
    else:
      timeValue = 0; OpenMenu()   // show menu & timeOver; hide gameplay & HUD counters
      deactivate all GameObjects with tag "Alien"
    on ToCheck.OnTriggerEnter(other) where other.tag == "Alien":
      SoundActivation.PlaySound("photoEffect")
      Instantiate(DestroyedEffect, other.position, identity); other.SetActive(false)
      if numberAliensFound < 12: numberAliensFound += 1; aliensFound.text = str(numberAliensFound)
    every Update:
      found = Int32.Parse(aliensFound.text)
      PlanetsWonn: assign four if found == total; three if total * 0.75 <= found < total; lower tiers below
      WinCase: if found == total -> deactivate ground, alien, alien2, and all "Alien" clones
```

**Pause, Resume, and Restart Transitions (`Timer`)**:
- `isPause()`: restores `timeValue = tempTime`, activates `menu` and `pauseGame`, deactivates `rover`, `timeOver`, `win`, `ground`, `alien`, `alien2`, and deactivates all active `"Alien"` clones.
- `isNotPause()`: hides `timeOver` and `win`, re-enables `rover`, `ground`, `game`, `alien`, `alien2`, restarts wave spawning on both spawners via `spawn.spawnAliensAgain()` and `spawn2.spawnAliensAgain()`, and iterates active `"Alien"` clones.
- `Restart(bool restart)`: when `restart == true`, resets `timeStart = 4`, `timeValue = 121`, enables `countdown`, calls `Countdown()`, invokes `spawn.DisactiveAliensInRestart()`, and reactivates `alienFound`, `alienFoundLabel`, and `alienTotal`. Note that `Timer.Restart` does not reset `ToCheck.numberAliensFound` directly; a full reimplementation must also ensure `numberAliensFound` and `aliensFound.text` reset to `"0"` on replay (either via scene reload or explicit UI event wiring).
- **Time Formatting (`Timer.DisplayTime`)**: Clamps negative input to `0`, computes `minutes = Mathf.FloorToInt(timeToDisplay / 60)` and `seconds = Mathf.FloorToInt(timeToDisplay % 60)`, and formats `"{0:00}:{1:00}"` into `timerText.text`.

### 7.2 Alien Wave Spawning and Rover Control Mechanics

```text
COROUTINE Spawneralien.TimeSpawnDefiner():
  for wave in 0..2:                  // exactly 3 waves per trigger
    yield WaitForSeconds(timeSpawn)  // default design interval: 7s
    for i in 0..(aliensNumber - 2):  // spawns (aliensNumber - 1) clones
      rx = Random.Range((-size.x * 0.5) - 0.1, (size.x * 0.5) - 0.1)
      ry = Random.Range((-size.y * 0.5) - 0.1, (size.y * 0.5) - 0.1)
      rz = Random.Range((-size.z * 0.5) - 0.1, (size.z * 0.5) - 0.1)
      Instantiate(germSlime, center + Vector3(rx, ry, rz), identity, ground.transform)

PROCEDURE MovementRover.Update():
  rightHandState = NRInput.Hands.GetHandState(HandEnum.RightHand)
  if rightHandState == null: return
  rightHandPose = rightHandState.GetJointPose(HandJointID.Palm)
  rightHandPointerPose = rightHandState.pointerPose
  switch rightHandState.currentGesture:
    case HandGesture.Point -> directional pointer steering behavior
    case HandGesture.Grab  -> grab movement behavior
```

- **Pointer Hold Locomotion**:
  - `GoStraight`: translates `Player` by `(0, Terrain.activeTerrain.SampleHeight(transform.position), Force * Time.deltaTime)` both inside `Update` while `isPressed` and in `Go()`.
  - `GoBack`: translates `Player` by `(0, 0, Force * Time.deltaTime)` while `isPressed`.
  - `LeftMove` and `RightMove`: rotate `Player` around local Y by `(0, Force * turnSpeed, 0)` per frame while `isPressed` (note absence of `Time.deltaTime` scaling).
- **Obstacle Reactions**: `Collider1` sets `stop = true` on `"Rock"` or `"Barrier"` trigger entry; `ColliderRockAlien` applies instantaneous local translation `(0, 0, -5)` on `"Rock"` and `(0, 0, -100)` on `"Alien"`.
- **HUD Following**: `KeepPosition.Update` locks the HUD transform to `camera.transform.position + new Vector3(0.0f, 0.0f, 0.5f)` in world coordinates.

### 7.3 Nreal SDK Tracking, Anchors, and AR Background Projection

- **Capability Adaptation (`NRHMDPoseTracker.AdaptTrackingType`)**: When `TrackingType.Tracking6Dof` is requested, checks `NRDevice.Subsystem.IsFeatureSupported(NRSupportedFeature.NR_FEATURE_TRACKING_6DOF)`; returns `TrackingType.Tracking6Dof` only if supported, otherwise falls back to lower-DoF tracking modes handled by `ChangeMode`.
- **Trackable Anchor Registry (`NRAnchor`)**: `Factory(trackable)` looks up `trackable.GetDataBaseIndex()` in `m_AnchorDict` to guarantee singleton anchors per native trackable. On each `Update`, `IsSessionDestroyed()` verifies `NRSessionManager.Instance.TrackableFactory.TrackableSubsystem == Trackable.TrackableSubsystem`; if valid, copies `Trackable.GetCenterPose()` to the GameObject transform. `OnDestroy` removes the index from `m_AnchorDict`.
- **AR Far-Frustum Quad (`NRBackGroundRender`)**: `UpdateBackGroundMesh` computes 4 mono frustum corners at depth `m_Camera.farClipPlane - 100` via `m_Camera.CalculateFrustumCorners`, transforms them to world space via `m_Camera.transform.TransformPoint`, computes `center = (m_Corners[0] + m_Corners[2]) * 0.5f`, and constructs or updates `m_PlaneMesh` on child GameObject `"background"` using `m_Material`.
- **Conditional Diagnostics (`NRDebugger`)**: Formatting occurs only after verifying `m_LogHelper != null` and `m_LogLevel <= level`, avoiding allocation overhead when suppressed; `NRDebugger.Debug` carries `[Conditional("DEBUG")]` so Release builds strip debug invocations completely.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Build Settings

| File | Scope | Key Configured Rules |
| :--- | :--- | :--- |
| `Packages/manifest.json` | UPM Dependencies | Pins XR (`arfoundation`, `arcore`, `openxr`, `legacyinputhelpers`), UI (`textmeshpro`, `ugui`), `timeline`, `test-framework`, and 33 built-in engine modules |
| `.editorconfig`, `.gitattributes`, `.gitignore`, `.vsconfig` | Dev Environment | Code formatting conventions, Git line-ending and LFS attributes, ignored build artifacts, and Visual Studio workload config |
| `ignore.conf` | PlasticSCM Ignore Policy | Excludes Unity cache and build directories (`Library`, `Temp`, `Obj`, `Build`, `Builds`, `UserSettings`, `MemoryCaptures`, `Logs`), IDE metadata (`.vs`, `.gradle`, `.consulo`, `*.csproj`, `*.sln`), symbols (`*.pdb`, `*.mdb`), packages (`*.apk`, `*.unitypackage`), private files (`*.private`), OS junk (`.DS_Store*`, `Thumbs.db`, `Desktop.ini`), and asset-store, PlasticSCM, and Addressables cache binaries |
| `pipelines/ci-daily.yml`, `pipelines/ci-packaging-dontpublish.yml`, `pipelines/ci-packaging-internal.yml` | Azure Pipelines CI | Runs `CodeValidation` on `windows-2019`, then `UnityValidation` (90 to 120 minute timeouts) on `On-Prem Unity` or `Analog-Unity` pools requiring `SDK_18362`, `VS2019`, and `COG-UnityCache-WUS2-01` |

### Error Taxonomy and Defensive Boundaries

| Failure Mode | Triggering Component | Observed Behavior | Reimplementation Safeguard |
| :--- | :--- | :--- | :--- |
| Glasses Initialization Failure | `NRGlassesInitErrorTip` | Destroys active `NRInputModule`, displays error text, binds confirm button, auto-confirms after `5f` seconds | Preserve 5-second fallback so headless XR users are never deadlocked on modal dialogs |
| Missing Hand Tracking Frame | `MovementRover.Update` | Early return when `NRInput.Hands.GetHandState(HandEnum.RightHand) == null` | Keep null check before reading `HandJointID.Palm` or `pointerPose` |
| Invalid or Orphaned Anchor | `NRAnchor.Update` | Logs `NRDebugger.Error` if `Trackable == null`; latches `m_IsSessionDestroyed = true` with `Debug.LogErrorFormat` on subsystem mismatch | Always create anchors exclusively through `NRAnchor.Factory` |
| Unparseable Score UI Text | `PlanetsWonNew.PlanetsWonn`, `WinCase.Update` | Calls `Int32.Parse(aliensFound.text)` unconditionally every frame | Initialize `aliensFound.text` to `"0"` in scene or replace with `Int32.TryParse` to prevent `FormatException` |
| Missing Active Terrain | `GoStraight.Update`, `GoStraight.Go` | Dereferences `Terrain.activeTerrain.SampleHeight(transform.position)` as Y translation delta | Guard `Terrain.activeTerrain != null`; note that passing absolute terrain height into relative `Translate` accumulates Y offset unless height is `0` or replaced with absolute Y assignment |
| Zero Quaternion Reset | `ResetRotation.ResetRotationNew` | Assigns `new Quaternion(0f, 0f, 0f, 0f)` | Exact parity writes `(0, 0, 0, 0)`, though `Quaternion.identity` `(0, 0, 0, 1)` avoids degenerate quaternion warnings |
| Frame-Rate Dependent Turning | `LeftMove.Update`, `RightMove.Update` | Multiplies `Force * turnSpeed` without `Time.deltaTime` | Replicate raw formula for exact behavior or normalize by `Time.deltaTime` if framerate independence is desired |
| Duplicate Spawn Coroutines on Pause Cycles | `Timer.isNotPause` | Calls `spawn.spawnAliensAgain()` and `spawn2.spawnAliensAgain()` on every resume without stopping prior coroutines | Track and `StopCoroutine` active spawn loops on pause to prevent overlapping wave bursts |
| Static Audio Initialization Order | `SoundActivation` | Static `audioSrc` is null until `Start` runs on an active scene object | Ensure `SoundActivation` executes before gameplay triggers and null-check `audioSrc` |

### Packaging and Deployment

- **Device Deployment**: Built from Unity Editor targeting Android APK (`*.apk` ignored by `ignore.conf`) for Nreal smart glasses hosts with `com.unity.xr.arcore` and `NRSDK` `1.9.5` native libraries, or Windows standalone for simulator testing.
- **Inherited MRTK Release Pipelines**: `pipelines/ci-packaging-dontpublish.yml` builds validation UPM packages on merge, `pipelines/ci-packaging-internal.yml` publishes to internal feeds (`publishPackagesToFeed: true`), `pipelines/packageupmpublic.yaml` manually repackages stabilization builds for public release, `pipelines/docs-binaries.yml` compiles documentation binaries, `pipelines/ci-weekly-internal.yml` runs Monday 08:00 UTC compliance checks, and `pipelines/mergetool.yml` automates stabilization merges using `scripts/ci/requirements.txt`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Install CI merge-tool Python dependencies (optional, for pipelines/mergetool.yml)
pip install -r scripts/ci/requirements.txt

# 2. Run Unity EditMode tests headless via Unity Test Framework (com.unity.test-framework 1.1.29)
Unity -batchmode -nographics -projectPath . -runTests -testPlatform EditMode -testResults editmode-results.xml -quit

# 3. Run Unity PlayMode tests headless
Unity -batchmode -nographics -projectPath . -runTests -testPlatform PlayMode -testResults playmode-results.xml -quit

# 4. Build Android target for Nreal glasses (requires Android Build Support and NRSDK 1.9.5 configured in Unity)
Unity -batchmode -quit -projectPath . -buildTarget Android -executeMethod BuildScript.PerformAndroidBuild
```

### Ordered From-Scratch Reimplementation Steps

1. **Initialize Unity Project & Packages**: Create a Unity 2020.3+ project and populate `Packages/manifest.json` with the exact XR (`arfoundation` `4.1.7`, `arcore` `4.1.13`, `openxr` `1.6.0`, `legacyinputhelpers` `2.1.8`), UI (`textmeshpro` `3.0.6`, `ugui` `1.0.0`), `timeline` `1.4.8`, `test-framework` `1.1.29`, and built-in engine modules.
2. **Integrate or Stub `NRKernal` Runtime**: Import Nreal MR SDK `1.9.5` (or reimplement the `NRKernal` layer): `NRDebugger` (`LogLevel`, `ILogHelper`, `DefaultLogHelper`), `NRFrame` pose and optics bridge, `NRHMDPoseTracker` (`IExternSlamProvider`, `TrackingType`, `AdaptTrackingType`), `NRAnchor` singleton factory, `NRBackGroundRender` far-frustum quad, and `NRGlassesInitErrorTip` 5-second auto-confirm dialog.
3. **Configure Unity Tags & Resources**: Register Unity tags `"Alien"`, `"Rock"`, and `"Barrier"`. Place audio clips named `"SFX_EnemyHit03"` and `"camera-shutter-click-01"` into a Unity Resources folder and verify `SoundActivation` attaches alongside an `AudioSource`.
4. **Implement Rover Movement & Collision**: Build `MovementRover` (right-hand `HandJointID.Palm`, `pointerPose`, `HandGesture.Point` and `HandGesture.Grab`, `ResetPosition`), pointer UI controllers (`GoStraight`, `GoBack`, `LeftMove`, `RightMove`), `ResetRotation`, `KeepPosition`, `Collider1`, and `ColliderRockAlien`.
5. **Implement Spawning, Capture & Scoring**: Implement `Spawneralien` (3-wave coroutine spawning `aliensNumber - 1` `germSlime` clones parented to `ground.transform` inside `center` +/- `(size * 0.5) - 0.1` bounds), `ToCheck` (capture sound, `DestroyedEffect`, cap `< 12`, UI text update), `PlanetsWonNew` (4-tier planet calculation at `100%` and `>= 75%` thresholds), and `WinCase` (victory deactivation when `found == total`).
6. **Wire Session State Machine & Tutorial Lifecycle**: Implement `Timer` (`Countdown`, `TimeGoText`, `FlowingTime`, `DisplayTime`, `OpenMenu`, `isPause`, `isNotPause`, `Restart`) plus scene helpers (`AreaCheck`, `ChangeScene`, `CheckTags`, `Assets/Active.cs`, `Assets/BeginTutorial.cs`, `Assets/DisactiveMovement.cs`, `Assets/EndGame.cs`, `Assets/KeepRotation.cs`), then wire Inspector references in the Unity scene.
7. **Verify End-to-End**: Validate countdown lock (`timeStart` from `4` to `1`), 121-second timer formatting (`MM:SS`), wave spawning, alien capture incrementing `aliensFound.text`, obstacle stop and knockback, pause and resume toggling, restart cleanup, and Nreal 6DoF fallback behavior.

### Grounded Source Provenance

- **Root & Governance Files**: `.DS_Store`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.vsconfig`, `Authors.md`, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `LICENSE.md`, `NOTICE.md`, `README.md`, `cgmanifest.json`, `ignore.conf`, `toc.yml`
- **Package & Pipeline Manifests**: `Packages/manifest.json`, `Packages/packages-lock.json`, `scripts/ci/requirements.txt`, `pipelines/README.md`, `pipelines/ci-daily.yml`, `pipelines/ci-packaging-dontpublish.yml`, `pipelines/ci-packaging-internal.yml`, `pipelines/ci-weekly-internal.yml`, `pipelines/docs-binaries.yml`, `pipelines/mergetool.yml`, `pipelines/packageupmpublic.yaml`, `pipelines/pr.yaml`, `pipelines/pr-2020.yaml`, `pipelines/pr-internal.yaml`
- **Root Assets Scripts**: `Assets/.DS_Store`, `Assets/Active.cs`, `Assets/Active.cs.meta`, `Assets/BeginTutorial.cs`, `Assets/BeginTutorial.cs.meta`, `Assets/DisactiveMovement.cs`, `Assets/EndGame.cs`, `Assets/KeepRotation.cs`
- **Mars Rover Gameplay Scripts & Inspected Symbols**:
  - `Assets/Mars rover/Scripts/AreaCheck.cs` (`AreaCheck`, `Start`, `Update`)
  - `Assets/Mars rover/Scripts/ChangeScene.cs` (`ChangeScene`, `Update`)
  - `Assets/Mars rover/Scripts/CheckTags.cs` (`CheckTags`, `Start`)
  - `Assets/Mars rover/Scripts/Collider1.cs` (`Collider1`, `OnTriggerEnter`)
  - `Assets/Mars rover/Scripts/ColliderRockAlien.cs` (`ColliderRockAlien`, `OnTriggerEnter`)
  - `Assets/Mars rover/Scripts/GoBack.cs` (`GoBack`, `Update`, `OnPointerDown`, `OnPointerUp`)
  - `Assets/Mars rover/Scripts/GoStraight.cs` (`GoStraight`, `Update`, `OnPointerDown`, `OnPointerUp`, `Go`)
  - `Assets/Mars rover/Scripts/KeepPosition.cs` (`KeepPosition`, `Update`)
  - `Assets/Mars rover/Scripts/LeftMove.cs` (`LeftMove`, `Update`, `OnPointerDown`, `OnPointerUp`)
  - `Assets/Mars rover/Scripts/MovementRover.cs` (`MovementRover`, `Start`, `Update`, `ResetPosition`)
  - `Assets/Mars rover/Scripts/PlanetsWonNew.cs` (`PlanetsWonNew`, `Update`, `PlanetsWonn`)
  - `Assets/Mars rover/Scripts/ResetRotation.cs` (`ResetRotation`, `ResetRotationNew`)
  - `Assets/Mars rover/Scripts/RightMove.cs` (`RightMove`, `Update`, `OnPointerDown`, `OnPointerUp`)
  - `Assets/Mars rover/Scripts/SoundActivation.cs` (`SoundActivation`, `Start`, `PlaySound`)
  - `Assets/Mars rover/Scripts/Spawneralien.cs` (`Spawneralien`, `Start`, `Update`, `spawnAliensAgain`, `TimeSpawnDefiner`, `_SpawnAliens`, `DisactiveAliensInRestart`, `SpawnAliens`, `OnDrawGizmosSelected`)
  - `Assets/Mars rover/Scripts/Timer.cs` (`Timer`, `TimeGoText`, `Start`, `Update`, `DisplayTime`, `OpenMenu`, `isPause`, `isNotPause`, `Restart`, `Countdown`, `FlowingTime`)
  - `Assets/Mars rover/Scripts/ToCheck.cs` (`ToCheck`, `OnTriggerEnter`)
  - `Assets/Mars rover/Scripts/WinCase.cs` (`WinCase`, `Update`)
- **NRSDK Docs, Scripts & Inspected Symbols**:
  - `Assets/NRSDK/README.txt`
  - `Assets/NRSDK/Scripts/NRAnchor.cs` (`NRKernal.NRAnchor`, `Factory`, `Update`, `OnDestroy`, `IsSessionDestroyed`)
  - `Assets/NRSDK/Scripts/NRBackGroundRender.cs` (`NRKernal.NRBackGroundRender`, `OnEnable`, `OnDisable`, `UpdateBackGroundMesh`, `EnableARBackgroundRendering`, `DisableARBackgroundRendering`, `SetMaterial`, `DrawBackGroundMesh`)
  - `Assets/NRSDK/Scripts/NRDebugger.cs` (`NRKernal.LogLevel`, `NRKernal.ILogHelper`, `NRKernal.DefaultLogHelper`, `NRKernal.NRDebugger`, `SetLogHelper`, `Debug`, `Info`, `Warning`, `Error`, `Fatal`)
  - `Assets/NRSDK/Scripts/NRFrame.cs` (`NRKernal.NRFrame`, `GetHeadPoseRecommend`, `GetHeadPoseByTime`, `GetFramePresentHeadPose`, `GetDevicePoseFromHead`, `GetEyeProjectMatrix`, `GetDeviceIntrinsicMatrix`, `GetDeviceDistortion`, `GetRGBCameraIntrinsicMatrix`, `GetRGBCameraDistortion`, `GetDeviceResolution`, `GetEyeFov`, `ResetHeadPose`, `OnPreUpdate`, `GetTrackables`, `GetWorldMatrixFromUnityToNative`)
  - `Assets/NRSDK/Scripts/NRGlassesInitErrorTip.cs` (`NRKernal.NRGlassesInitErrorTip`, `Init`, `Start`, `AutoConfirm`)
  - `Assets/NRSDK/Scripts/NRHMDPoseTracker.cs` (`NRKernal.IExternSlamProvider`, `GetHeadPoseAtTime`, `NRKernal.NRHMDPoseTracker`, `TrackingModeChangedResult`, `TrackingType`, `GetNodePoseData`, `Awake`, `OnEnable`, `OnDisable`, `OnUpdate`, `AutoAdaptTrackingType`, `AdaptTrackingType`, `ChangeMode`, `OnApplicationPause`)