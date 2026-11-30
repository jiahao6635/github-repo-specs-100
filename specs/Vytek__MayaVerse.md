# Vytek/MayaVerse — Reimplementation Specification

- **Rank**: 70
- **Repository**: `Vytek/MayaVerse`
- **URL**: https://github.com/Vytek/MayaVerse
- **Commit / Snapshot**: `f16b423dbc2c1b2e1e4f1a169eee400b37396fc9` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

MayaVerse is an experimental Unity 3D Virtual Reality (VR) multi-user metaverse client targeting Windows desktop VR headsets (tested on HTC Vive 1.2 and Oculus Rift CV1). It implements a shared 3D virtual environment in which users embody articulated VR avatars (head, left hand, right hand), manipulate networked physics objects with VR controllers, experience dynamic lighting and accelerated world time, and hear synthesized speech via IBM Watson Text-to-Speech.

**Implemented capabilities:**
- Real-time UDP multiplayer transform replication and client command signaling over Hazel UDP and Google FlatBuffers.
- Local VR tracking synchronization via VRTK (`AvatarCameraRigSync`) and composite multi-part remote avatar lifecycle management (`NetworkPlayerVRME`, `NetworkPlayer`, `NetworkPlayerParent`).
- Distributed kinematic physics handoff for VR-grabbable objects (`NetworkObject`) and non-VR scene objects (`NetworkCube`).
- Procedural directional sun lighting (`DayNightCycle`), 60x accelerated clock (`ClockScript`), IBM Watson Text-to-Speech playback (`TextToSpeechWatsonVR`), INI and JSON external configuration, and crash file logging (`CustomLogger`).

**Scope boundaries and non-goals:**
- This repository contains **only the Unity VR client**. The Linux UDP relay server and voice server referenced by `Assets/MayaVerseLowPoly.ini` reside outside this codebase.
- Manifesto ambitions listed in `README.md` (in-world scripting sandboxes, cryptocurrency trading, peer-to-peer IPFS storage, and cross-metaverse protocols) are aspirational design notes not implemented in this snapshot. Subsequent work moved to `https://github.com/Vytek/MayaVerse03`.

## 2. Tech Stack, Runtime, and Dependencies

- **Engine & Runtime**: Unity3D `2017.1.1f01` (tracked in `ProjectSettings/ProjectVersion.txt`), C# Mono scripting runtime, ShaderLab materials and post-processing.
- **Target Platform**: Windows desktop with SteamVR (HTC Vive 1.2) or Oculus PC runtime (Oculus Rift CV1).
- **Licensing Boundary**: Per `README.md` and `LICENSE.txt`, custom C# scripts authored for MayaVerse are MIT-licensed; third-party libraries retain their upstream licenses; binary assets are included on a fair-use basis.

| Dependency | Category | Role in Client | Grounded Usage |
| :--- | :--- | :--- | :--- |
| Unity Engine (`UnityEngine`, `UnityEngine.UI`, `UnityEngine.Events`) | Core Engine | Scene graph, physics (`Rigidbody`, `Physics.Raycast`), audio (`AudioSource`), coroutines, input | All `MonoBehaviour` components |
| VRTK (`VRTK`, commit `d227047f815dcd87d840eb993ce8b80c89ba10b8`) | VR Interaction | Headset and controller tracking (`VRTK_DeviceFinder`, `VRTK_TransformFollow`), grabbable objects (`VRTK_InteractableObject`) | `Assets/Scripts/AvatarCameraRigSync.cs`, `Assets/Scripts/Networking/NetworkObject.cs` |
| SteamVR Unity Plugin & Oculus Utilities | VR Hardware SDKs | OpenVR and Oculus HMD runtime backends | `README.md`, `Assets/Docs/README.md` |
| Hazel (`Hazel`, `Hazel.Udp`) | Networking | Client-server UDP transport and event callbacks (`DataReceivedEventArgs`, `DisconnectedEventArgs`) | `Assets/Scripts/Networking/NetworkManager.cs` |
| FlatBuffers (`FlatBuffers`) | Serialization | Zero-copy binary schema packing (`FlatBufferBuilder`, `ByteBuffer`, `Table`, `Struct`) | `Assets/Scripts/Networking/SaveSchemaHazel.cs`, `Assets/Scripts/Networking/SaveSchemaHazelMessage.cs` |
| IBM Watson Developer Cloud Unity SDK | Cloud AI | REST-backed Text-to-Speech (`TextToSpeech`, `VoiceType`) | `Assets/Scripts/TextToSpeechWatsonVR.cs`, `Assets/StreamingAssets/Config.json` |
| TextMeshPro (`TMPro`) | World-Space UI | Floating avatar nameplate rendering (`AvatarName` and `UID`) | `Assets/Scripts/Networking/NetworkManager.cs` |
| `INIParser` (Advance INI Parse) | Configuration | Runtime reading and writing of INI configuration files | `Assets/Scripts/Networking/NetworkManager.cs`, `Assets/MayaVerseLowPoly.ini` |
| Bundled Visual & Utility Packages | Rendering & Tools | DOTween, GLTF loader, PostProcessing LUTs, BetterToolsEditor, NVIDIA Ansel, TFP Water, MagicMirror, CrossPlatformInput, EffectExamples | `Assets/Resources/DOTweenSettings.asset.meta`, `Assets/Libs/GLTF/Scripts/AsyncAction.cs`, `Assets/Plugins/BetterToolsEditor/Settings.cs`, `Assets/Utils/Ansel/Scripts/Ansel.cs` |

## 3. Architecture, Directory Layout, and Module Structure

MayaVerse uses a Unity scene-centric, event-driven `MonoBehaviour` architecture anchored by two singletons: `NetworkManager` (transport and protocol broker) and `UnityMainThreadDispatcher` (thread-safe bridge from Hazel network worker threads to Unity's main loop). Replicated scene entities subscribe to static C# delegates exposed on `NetworkManager`, filtering incoming broadcasts by numeric `objectID` or string `UID` and enqueueing `IEnumerator` coroutines onto `UnityMainThreadDispatcher` before mutating scene `Transform`, `Rigidbody`, or `GameObject` lifecycles.

| Module File Path | Primary Symbols | Responsibility |
| :--- | :--- | :--- |
| `Assets/Scripts/Networking/NetworkManager.cs` | `NetworkManager`, `ReceiveMessageFromGameObject`, `DisconnectedClientToDestroyPlayerGameObject`, `SendType`, `PacketId`, `CommandType` | Singleton Hazel UDP client, INI loader, FlatBuffers encoder and decoder, static event hub, remote avatar spawning, local UID binding |
| `Assets/Scripts/Networking/SaveSchemaHazel.cs` | `HazelTest.Vec3`, `HazelTest.Vec4`, `HazelTest.Object` | FlatBuffers C# bindings for replicated object and avatar transform payloads |
| `Assets/Scripts/Networking/SaveSchemaHazelMessage.cs` | `HazelMessage.HMessage` | FlatBuffers C# bindings for client-server command and response messages |
| `Assets/Scripts/Networking/UnityMainThreadDispatcher.cs` | `UnityMainThreadDispatcher` | Lock-guarded `Queue<Action>` draining background callbacks on Unity's `Update` tick |
| `Assets/Scripts/Networking/NetworkObject.cs` | `NetworkObject` | VRTK-grabbable physics object synchronization and kinematic ownership handoff |
| `Assets/Scripts/Networking/NetworkCube.cs` | `NetworkCube` | Simple delta-thresholded transform replication for non-VRTK objects |
| `Assets/Scripts/Networking/NetworkPlayerVRME.cs` | `NetworkPlayerVRME` | Local VR player limb (`Head`, `LeftHand`, `RightHand`) outbound transform broadcaster |
| `Assets/Scripts/Networking/NetworkPlayer.cs` | `NetworkPlayer` | Remote player limb inbound transform receiver and disconnect cleanup handler |
| `Assets/Scripts/Networking/NetworkPlayerParent.cs` | `NetworkPlayerParent` | Remote player root avatar container destroyed upon client disconnect |
| `Assets/Scripts/AvatarCameraRigSync.cs` | `AvatarCameraRigSync` | Delayed VRTK transform-follow attachment binding local avatar parts to HMD and controllers |
| `Assets/Scripts/TextToSpeechWatsonVR.cs` | `TextToSpeechWatsonVR` | IBM Watson Text-to-Speech invocation and transient 2D `AudioSource` playback |
| `Assets/Scripts/DayNightCycle.cs` | `DayNightCycle` | Directional light rotation, elevation-based intensity and ambient color curves, hotkey speed scaling |
| `Assets/Scripts/ClockScript.cs` | `ClockScript`, `ClockScript.Clock` | 24-real-minute virtual day clock logging time every `FixedUpdate` |
| `Assets/Scripts/GameObjectTracker.cs` & `Assets/Scripts/PlayerGameObjectTracker.cs` | `GameObjectTracker`, `PlayerGameObjectTracker` | Static active `GameObject` and player registries maintained via `OnEnable` and `OnDisable` |
| `Assets/Scripts/StartGame.cs` | `StartGame` | Startup diagnostic script enumerating `GameObjectTracker.AllGameObjects` |
| `Assets/Scripts/CustomLogger.cs` & `Assets/Scripts/Helpers/Logger.cs` | `CustomLogger`, `Logger`, `Logger.LOG_TYPE` | Standalone file crash logger (`customLog.txt`) and color-coded Unity Console helper |
| `Assets/Plugins/BetterToolsEditor/Settings.cs` | `SettingsSerializer`, `ToolSettings` | XML serialization for editor transform handles (`MoveHandle`, `RotateHandle`, `ScaleHandle`) |
| `Assets/Editor/DayNightCycleEditor.cs` & `Assets/Editor/CreateNewPrefab.cs` | Editor utilities | Custom inspector bridge calling `DayNightCycle.EditorSetup` and `UpdateEditor`; prefab creation helper |
| `Assets/EffectExamples/Shared/Scripts/GunAim.cs`, `GunShoot.cs`, `DecalDestroyer.cs`, `ParticleExamples.cs`, `ParticleMenu.cs` | `GunAim`, `GunShoot`, `DecalDestroyer`, `ParticleExamples`, `ParticleMenu` | Bundled Unity raycast shooting, decal lifetime, and particle showcase UI scripts |
| `Assets/MayaVerseLowPoly.ini` & `Assets/StreamingAssets/Config.json` | Runtime configs | External server, voice, avatar, debug settings and IBM Watson API credentials |

Supporting bundled assets and utility scripts verified in the project tree include `Assets/Scenes/MainScene.unity.meta`, `Assets/Resources/PlayerAvatarVR.prefab.meta`, `Assets/Prefabs/UnityMainThreadDispatcher.prefab.meta`, `Assets/Prefabs/PotionVRTK.prefab.meta`, `Assets/Libs/GLTF/Scripts/AsyncAction.cs`, `Assets/Libs/GLTF/Scripts/Exceptions.cs`, `Assets/Libs/MagicMirror/Demo/Standard Assets/Environment/Water/Water/Scripts/SpecularLighting.cs`, `Assets/Meshes/TFP_Water/MirrorReflection.cs`, `Assets/Meshes/Campfire/Script/FireLightScript.cs`, `Assets/Materials/Prototype Materials/ShowcaseMovement.cs`, `Assets/Standard Assets/CrossPlatformInput/Scripts/AxisTouchButton.cs`, `Assets/Standard Assets/CrossPlatformInput/Scripts/ButtonHandler.cs`, `Assets/Utils/Ansel/Scripts/Ansel.cs`, `Assets/PostProcessing/Editor/Models/AmbientOcclusionModelEditor.cs`, `Assets/PostProcessing/Editor/Models/AntialiasingModelEditor.cs`, and four spectral LUT textures (`Assets/PostProcessing/Textures/Spectral LUTs/SpectralLut_BlueRed.tga`, `SpectralLut_GreenPurple.tga`, `SpectralLut_PurpleGreen.tga`, `SpectralLut_RedBlue.tga`).

## 4. Entry Points and Execution Flow

MayaVerse executes inside the Unity Player lifecycle starting from the primary scene `MainScene` (tracked by `Assets/Scenes/MainScene.unity.meta`).

### Startup Sequence
1. **`Awake` Phase**:
   - `UnityMainThreadDispatcher.Awake` registers the static singleton `_instance`.
   - `NetworkManager.Awake` registers the static singleton `NetworkManager.instance`.
   - `NetworkObject.Awake` caches sibling `VRTK_InteractableObject` and `Rigidbody` references.
2. **`OnEnable` Phase**:
   - `GameObjectTracker.OnEnable` and `PlayerGameObjectTracker.OnEnable` append active scene objects into static lists `AllGameObjects` and `AllPlayerGameObjects`.
   - `AvatarCameraRigSync.OnEnable` schedules `ShimBypassForTime` via `Invoke("ShimBypassForTime", 2)` to bind VR tracking after a 2-second delay.
3. **`Start` Phase**:
   - `NetworkManager.Start` triggers static initialization of `CustomLogger` (via `CustomLogger.LogIt("--- Starting Logging ---")`), opens `Assets/MayaVerseLowPoly.ini` via `INIParser`, reads `[NetworkConfig]` keys (writing `"127.0.0.1"` if `ServerIP` is absent), and invokes `StartClient(ipAddress)` to open the Hazel UDP session.
   - Replicated entities (`NetworkCube`, `NetworkObject`, `NetworkPlayer`, `NetworkPlayerParent`) attach handlers to `NetworkManager.OnReceiveMessageFromGameObjectUpdate` and `NetworkManager.OnDisconnectedClientUpdate`, capturing initial transforms.
   - `DayNightCycle.Start` acquires the directional `Light` and `RenderSettings.skybox` and starts `InvokeRepeating("UpdateCycle", updateRateInSeconds, updateRateInSeconds)`.
   - `ClockScript.Start` instantiates `new Clock(24)`.
   - `TextToSpeechWatsonVR.Start` requests Italian speech synthesis (`VoiceType.it_IT_Francesca`) from Watson TTS.
   - `StartGame.Start` logs tracked `GameObject` counts and names.

### Steady-State Execution Flow
```text
Local VR Hardware (HMD, Left & Right Controllers)
  -> VRTK_TransformFollow (bound by AvatarCameraRigSync)
  -> Local PlayerME children (Head, LeftHand, RightHand) with NetworkPlayerVRME
  -> Update() delta check (> 0.05 dist or > 0.3 deg)
  -> NetworkManager.SendMessage(...) -> [1-byte SendType | FlatBuffer HazelTest.Object]
  -> Hazel UDP Socket -> Remote Relay Server -> Peer Clients

Inbound Hazel UDP Datagram (Background Network Thread)
  -> NetworkManager.HandleDataFromServer -> NetworkManager.ReceiveMessage(byte[])
  -> Strip byte[0] (SendType) -> Decode HazelTest.Object or HazelMessage.HMessage
  -> Fire static event (OnReceiveMessageFromGameObjectUpdate or OnDisconnectedClientUpdate)
     OR enqueue SetUIDInMainThread / SpawnPlayerInMainThread
  -> Entity handler calls UnityMainThreadDispatcher.Instance().Enqueue(IEnumerator)
  -> UnityMainThreadDispatcher.Update() (Main Thread) drains _executionQueue
  -> Mutates Transform, Rigidbody.isKinematic, TextMeshPro, Instantiate, or DestroyImmediate
```

### Shutdown Flow
- `NetworkManager.OnApplicationQuit` and `NetworkManager.OnDestroy` close the Hazel UDP client connection.
- `UnityMainThreadDispatcher.OnDestroy` clears `_instance`.
- `GameObjectTracker.OnDisable` and `PlayerGameObjectTracker.OnDisable` unregister disabled objects.

## 5. Core Data Models, Schemas, and State

### FlatBuffers Wire Schemas

Defined in `Assets/Scripts/Networking/SaveSchemaHazel.cs` (namespace `HazelTest`) and `Assets/Scripts/Networking/SaveSchemaHazelMessage.cs` (namespace `HazelMessage`), the two binary schemas serialize all multiplayer traffic:

```fbs
namespace HazelTest;

struct Vec3 { x:float; y:float; z:float; }
struct Vec4 { x:float; y:float; z:float; w:float; }

table Object {
  Type:byte;      # slot 0 (sbyte -> NetworkManager.PacketId)
  ID:ushort;      # slot 1 (scene object identifier)
  Owner:string;   # slot 2 (avatar UID string or empty)
  isKine:bool;    # slot 3 (default false; kinematic physics flag)
  Pos:Vec3;       # slot 4 (inline 12-byte struct, 4-byte aligned)
  Rot:Vec4;       # slot 5 (inline 16-byte struct, 4-byte aligned)
}
root_type Object;

namespace HazelMessage;

table HMessage {
  Command:byte;   # slot 0 (sbyte -> NetworkManager.CommandType)
  Answer:string;  # slot 1 (UTF-8 payload string)
}
root_type HMessage;
```

- `HazelTest.Vec3.CreateVec3` aligns to 4 bytes (`Prep(4, 12)`) and pushes floats in reverse order (`Z`, `Y`, `X`), producing little-endian offsets `X@0, Y@4, Z@8`.
- `HazelTest.Vec4.CreateVec4` aligns to 4 bytes (`Prep(4, 16)`) and pushes `W`, `Z`, `Y`, `X`, producing `X@0, Y@4, Z@8, W@12`.
- `HazelMessage.HMessage.CreateHMessage` allocates a 2-field vtable (`StartObject(2)`) with `Command` at slot 0 and `Answer` at slot 1.

### Runtime Event Structs and Enums (`Assets/Scripts/Networking/NetworkManager.cs`)

| Type | Kind | Fields & Values | Purpose |
| :--- | :--- | :--- | :--- |
| `NetworkManager.SendType` | `enum : byte` | Includes `SENDTOALL`, `SENDTOOTHER` (plus server-command routing byte) | 1-byte routing header prepended to every UDP datagram |
| `NetworkManager.PacketId` | `enum : sbyte` | Includes `OBJECT_MOVE`, `PLAYER_JOIN` | Semantic message type stored in `HazelTest.Object.Type` |
| `NetworkManager.CommandType` | `enum : sbyte` | Server command opcodes serialized in `HMessage.Command` | Control requests sent via `NetworkManager.SendMessageToServer` |
| `ReceiveMessageFromGameObject` | `struct` | `MessageType`, `GameObjectID`, `GamePlayerObjectOwner`, `GameObjectPos`, `GameObjectRot`, `isKinematic` | Event payload broadcast via `OnReceiveMessageFromGameObjectUpdate` |
| `DisconnectedClientToDestroyPlayerGameObject` | `struct` | `PlayerGameObjectUID` | Event payload broadcast via `OnDisconnectedClientUpdate` |
| `Logger.LOG_TYPE` | `enum` | Includes `Error`, `Warning` (and info levels) | Rich-text severity switch in `Assets/Scripts/Helpers/Logger.cs` |

### Persistent Configuration & Editor Data Models

1. **Client INI Schema (`Assets/MayaVerseLowPoly.ini`)**:
   - `[NetworkConfig]`: `ServerIP` (`string`, IPv4), `ServerPort` (`int`, `4296`), `ServerVoiceIP` (`string`, IPv4), `ServerVoicePort` (`int`, `64738`), `RoomNameVoice` (`string`).
   - `[VoiceAccount]`: `Login` (`string`), `Password` (`string`).
   - `[Avatar]` and `[AvatarConfig]`: `AvatarName` (`string`, duplicated across both sections).
   - `[ObjectSpawned]`: `Spawned` (`int`, `0` or `1`).
   - `[DebugLog]`: `GUIDebug` (`int`, `0` or `1`).
2. **IBM Watson SDK JSON Schema (`Assets/StreamingAssets/Config.json`)**:
   - Root object: `m_ClassifierDirectory` (`string`), `m_TimeOut` (`float`, `30.0`), `m_MaxRestConnections` (`int`, `5`), `m_Credentials` (array of service objects containing `m_ServiceID`, `m_URL`, `m_User`, `m_Password`, `m_Apikey`, `m_Note`), `m_Variables` (`array`).
3. **Editor Tool XML Schema (`Assets/Plugins/BetterToolsEditor/Settings.cs`)**:
   - `[XmlRoot("Settings")] public class SettingsSerializer` wrapping `ToolSettings`, serialized via `XmlSerializer` to `settings.xml`.

### State Invariants
- **Composite Avatar Identity**: For a client assigned `UID`, the local avatar root `PlayerME` binds child `Head` to `UID + "_HEAD"`, `RightHand` to `UID + "_RHAND"`, and `LeftHand` to `UID + "_LHAND"`, while displaying `AvatarName + " ; " + UID` on the `Head` child's `TextMeshPro` label. Remote `NetworkPlayer` limbs filter updates by exact match against `GamePlayerObjectOwner == UID`, and `NetworkPlayerParent` holds the player's root `UID` for full avatar teardown.
- **Echo-Prevention Invariant**: Whenever a remote update mutates a replicated `Transform` on the main thread, `lastPosition` and `lastRotation` MUST be overwritten with `nextPosition` and `nextRotation` in the same coroutine so the next `Update()` frame does not detect a false local delta and re-broadcast the received pose.
- **Thread-Confinement Invariant**: All Unity API mutations triggered from Hazel's `HandleDataFromServer` thread MUST pass through `UnityMainThreadDispatcher.Instance().Enqueue(...)` guarded by `lock (_executionQueue)`.
- **Static Registry Invariant**: `GameObjectTracker.AllGameObjects` and `PlayerGameObjectTracker.AllPlayerGameObjects` lazily allocate on first `OnEnable()` and remove on `OnDisable()`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

MayaVerse is a Unity desktop VR application with no CLI argument parser and no embedded HTTP server. It communicates over three external network interfaces plus internal C# events and local VR or keyboard inputs.

### External Network Interfaces

| Interface | Transport & Endpoint | Direction | Payload & Auth Contract |
| :--- | :--- | :--- | :--- |
| Game State Relay | Hazel UDP to `ServerIP:ServerPort` (configured `46.101.163.17:4296`, fallback `127.0.0.1`) | Bidirectional | Byte 0 = `SendType`; Bytes `1..N-1` = FlatBuffers `HazelTest.Object` (`SENDTOALL`, `SENDTOOTHER`) or `HazelMessage.HMessage` (control commands) |
| Voice Chat Endpoint | Configured `ServerVoiceIP:ServerVoicePort` (`46.101.163.17:64738`, standard Murmur port) | External Client Config | Configured with `RoomNameVoice`, `[VoiceAccount]` `Login`, and `Password` in `Assets/MayaVerseLowPoly.ini` |
| IBM Watson Text-to-Speech v1 | HTTPS REST `POST https://stream-fra.watsonplatform.net/text-to-speech/api` | Outbound Request, `AudioClip` Callback | HTTP Basic Auth (`m_User`, `m_Password` in `Assets/StreamingAssets/Config.json`), `m_TimeOut = 30.0`, `m_MaxRestConnections = 5`, voice `VoiceType.it_IT_Francesca` |

### Wire Framing Contract (`NetworkManager`)

| `SendType` Header (Byte 0) | FlatBuffers Root Type | Trigger Method | Receiver Behavior |
| :--- | :--- | :--- | :--- |
| `SendType.SENDTOOTHER` | `HazelTest.Object` | `NetworkManager.SendMessage(...)` from `NetworkCube`, `NetworkObject`, `NetworkPlayerVRME` | Relay server forwards to all other peers; receivers decode `HazelTest.Object` and fire `OnReceiveMessageFromGameObjectUpdate` |
| `SendType.SENDTOALL` | `HazelTest.Object` | `NetworkManager.SendMessage(...)` | Relay server broadcasts to all connected peers including sender; receivers fire `OnReceiveMessageFromGameObjectUpdate` |
| Server Control Byte (other `SendType`) | `HazelMessage.HMessage` | `NetworkManager.SendMessageToServer(CommandType)` | Encodes `Command` (`sbyte`) and `Answer` (`string`); server replies trigger `SetUIDInMainThread`, `SpawnPlayerInMainThread`, or `OnDisconnectedClientUpdate` |

### Internal C# APIs & Event Contracts

| Symbol | Exact Signature | Behavior |
| :--- | :--- | :--- |
| `NetworkManager.StartClient` | `public void StartClient(string ipAddress)` | Connects Hazel UDP client and registers `HandleDataFromServer` and `HandleServerDisconnect` |
| `NetworkManager.SendMessage` | `public void SendMessage(SendType SType, PacketId Type, ushort IDObject, string OwnerPlayer, bool isKine, Vector3 Pos, Quaternion Rot)` | Packs `HazelTest.Object`, prepends `(byte)SType`, sends over Hazel UDP |
| `NetworkManager.SendMessageToServer` | `public void SendMessageToServer(CommandType Command)` | Packs `HazelMessage.HMessage` with `Command` and `String.Empty` answer, sends to server |
| `NetworkManager.Vector3ToString` & `Vector3FromString` & `StringToVector3` | `public static string Vector3ToString(Vector3 v)` and string-to-`Vector3` parsers | Converts `Vector3` coordinates to and from delimited text representation |
| `UnityMainThreadDispatcher.Enqueue` | `public void Enqueue(IEnumerator action)` and `public void Enqueue(Action action)` | Thread-safely schedules coroutines or delegates for the next main-thread `Update` |
| `CustomLogger.LogIt` & `SetVersion` | `public static void LogIt(string text)`, `LogIt(Exception ex)`, `SetVersion(string version)` | Appends session-tagged logs to `customLog.txt` in standalone builds |
| `Logger.Log` | `public static void Log(string logMsg)` and `Log(string logMsg, LOG_TYPE lt)` | Timestamped rich-text logging compiled when `UNITY_EDITOR` or `SHOW_DEBUG_MESSAGES` is defined |

### Local User Input Controls

| Input Trigger | Component | Action |
| :--- | :--- | :--- |
| VRTK Controller Grab & Ungrab | `NetworkObject` (`ObjectGrabbed`, `ObjectUngrabbed`) | Sets `isKinematic = true` on grab and `false` on release for remote physics coordination |
| Keyboard `KeyCode.O` & `KeyCode.P` | `DayNightCycle.UpdateCycle` | Halves (`*= 0.5f`) or doubles (`*= 2f`) day-night `timeMultiplier` |
| Mouse Position & `Fire1` Button | `GunAim.Update`, `GunShoot.Update` | Aims weapon within viewport margins (`borderLeft`, `borderRight`, `borderBottom`, `borderTop`), raycasts `weaponRange`, triggers animations, particles, and hit decals (`DecalDestroyer`) |
| UI Navigation Trigger | `ParticleMenu.Navigate(int i)` | Cycles active `ParticleExamples` showcase index |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. UDP Framing, Demultiplexing, and Main-Thread Marshaling
`NetworkManager.ReceiveMessage(byte[] BufferReceiver)` strips the leading routing byte before handing the remaining slice to FlatBuffers, ensuring wire compatibility between broadcast state messages and server control messages:

```csharp
byte sType = bufferReceiver[0];
byte[] payload = new byte[bufferReceiver.Length - 1];
Array.Copy(bufferReceiver, 1, payload, 0, payload.Length);
ByteBuffer bb = new ByteBuffer(payload);

if (sType == (byte)SendType.SENDTOALL || sType == (byte)SendType.SENDTOOTHER) {
    HazelTest.Object obj = HazelTest.Object.GetRootAsObject(bb);
    RaiseOnReceiveMessageFromGameObjectUpdate(obj);
} else {
    HazelMessage.HMessage msg = HazelMessage.HMessage.GetRootAsHMessage(bb);
    DispatchControlCommand(msg);
}
```

Any subscriber reacting to `OnReceiveMessageFromGameObjectUpdate` or `OnDisconnectedClientUpdate` stores incoming values into instance fields (`nextPosition`, `nextRotation`) and enqueues an `IEnumerator` coroutine on `UnityMainThreadDispatcher`. On every Unity frame, `UnityMainThreadDispatcher.Update()` acquires `lock (_executionQueue)` and invokes all queued delegates synchronously until empty.

### 2. Dead-Reckoning Delta Transmission and Echo Suppression
`NetworkCube`, `NetworkObject`, and `NetworkPlayerVRME` all apply identical motion thresholds in `Update()` to avoid flooding UDP bandwidth when stationary:
- **Position threshold**: `Vector3.Distance(currentPos, lastPosition) > 0.05` (meters).
- **Rotation threshold**: `Quaternion.Angle(currentRot, lastRotation) > 0.3` (degrees).

`NetworkPlayerVRME` and `NetworkPlayer` additionally inspect a boolean `LOCAL` flag: when `LOCAL == true`, reads and writes use `transform.localPosition` and `transform.localRotation`; otherwise they use world-space `transform.position` and `transform.rotation`. Upon receiving an update matching `objectID` or `UID`, `ThisWillBeExecutedOnTheMainThread` writes `lastPosition = nextPosition` and `lastRotation = nextRotation` alongside mutating `transform`, ensuring the immediately following `Update()` sees zero delta.

### 3. VR Grabbable Physics Ownership Handoff (`NetworkObject`)
Distributed rigidbody stability in `Assets/Scripts/Networking/NetworkObject.cs` relies on asymmetric kinematic state between the grabbing client and passive remote clients:

```text
On Local Client (Grabbing User):
  1. VRTK fires InteractableObjectGrabbed -> ObjectGrabbed sets this.isKinematic = true
     (Note: local Rigidbody rb.isKinematic remains false so local owner transmits).
  2. Update() checks: delta > (0.05 dist or 0.3 deg) AND (!rb.isKinematic).
  3. Sends PacketId.OBJECT_MOVE with isKine = this.isKinematic (true), transform.position, transform.rotation.
  4. On release, ObjectUngrabbed sets this.isKinematic = false; subsequent motion broadcasts isKine = false.

On Remote Client (Observer):
  1. NetworkManager_OnReceiveMessageFromGameObjectUpdate matches newMessage.GameObjectID == objectID.
  2. Enqueues ThisWillBeExecutedOnTheMainThread(newMessage.isKinematic).
  3. Sets rb.isKinematic = isKine and this.isKinematic = isKine, then applies nextPosition and nextRotation.
  4. While isKine == true, remote Rigidbody ignores gravity and local collisions AND Update() skips sending
     because !rb.isKinematic evaluates to false.
  5. When owner releases (isKine == false), remote rb.isKinematic resets to false, restoring physics.
```

### 4. Delayed VR Rig Sync and Avatar Provisioning
`AvatarCameraRigSync.OnEnable` invokes `ShimBypassForTime` after a fixed 2-second delay to work around VRTK SDK initialization latency. `ShimBypassForTime` calls `SetUpTransformFollow` for `Headset`, `LeftController`, and `RightController`, dynamically adding `VRTK_TransformFollow` to `AvatarHead`, `LeftHand`, and `RightHand` with `gameObjectToFollow = VRTK_DeviceFinder.DeviceTransform(device).gameObject` and `followsScale = false`.

When the server assigns a session `UID`, `NetworkManager.SetUIDInMainThread(UID)` locates `Head`, `RightHand`, and `LeftHand` under `PlayerME`, stamps `AvatarName + " ; " + UID` onto `Head`'s `TextMeshPro` component, and configures each part's `NetworkPlayerVRME.UID` (`_HEAD`, `_RHAND`, `_LHAND`). For remote peers, `SpawnPlayerInMainThread(pos, rot, UID)` instantiates `PlayerPrefab` (`Assets/Resources/PlayerAvatarVR.prefab.meta`) and binds its `UID` so `NetworkPlayer` and `NetworkPlayerParent` listen for motion and disconnect teardown (`DestroyImmediate(gameObject)`).

### 5. Procedural Day-Night Lighting and Accelerated World Clock
`DayNightCycle.UpdateCycle()` runs on a fixed timer (`InvokeRepeating` every `updateRateInSeconds`):

```csharp
sun.transform.localRotation = Quaternion.Euler((currentTimeOfDay * 360f) - 90f, 170f, 0f);
float sunDot = Vector3.Dot(sun.transform.forward, Vector3.down);

float dotLight = Mathf.Clamp01((sunDot - minPoint) / (1f - minPoint));
sun.intensity = ((maxIntensity - minIntensity) * dotLight) + minIntensity;
sun.bounceIntensity = ((maxBounceIntensity - minBounceIntensity) * dotLight) + minBounceIntensity;

float dotAmbient = Mathf.Clamp01((sunDot - minAmbientPoint) / (1f - minAmbientPoint));
RenderSettings.ambientIntensity = ((maxAmbient - minAmbient) * dotAmbient) + minAmbient;
sun.color = nightDayColor.Evaluate(dotAmbient);
RenderSettings.ambientLight = sun.color;

currentTimeOfDay += ((Time.deltaTime + updateRateInSeconds) / secondsInFullDay) * timeMultiplier;
if (currentTimeOfDay >= 1f) currentTimeOfDay = 0f;
```

Separately, `ClockScript.Clock(24)` computes accelerated virtual time from wall-clock `System.DateTime.Now.TimeOfDay`: `hours = timeNow.TotalMinutes % minutesPerDay`, `minutes = (hours % 1) * 60`, `seconds = (minutes % 1) * 60`, returning `new TimeSpan((int)hours, (int)minutes, (int)seconds)`. At `minutesPerDay = 24`, each real minute equals one virtual hour.

### 6. Watson Speech Synthesis and Standalone File Logging
`TextToSpeechWatsonVR.Start` dispatches an asynchronous Watson TTS call and invokes `PlayClip(AudioClip)` on callback. If `Application.isPlaying && clip != null`, `PlayClip` constructs a temporary `GameObject("AudioObject")` with an `AudioSource` (`spatialBlend = 0.0f`, `volume = 0.2f`, `loop = false`), calls `source.Play()`, and schedules `GameObject.Destroy(audioObject, clip.length)`.

`CustomLogger`'s static constructor generates a random integer `SessionMark` in `[1000000000, int.MaxValue)` and registers global handlers on `AppDomain.CurrentDomain.UnhandledException` and `Application.logMessageReceived`. `CustomLogger.LogIt(string)` suppresses writes when `Application.isEditor` or `Disabled` is true, trims strings longer than `MaxMessageLength` with `"...<trimmed>"`, and writes to `customLog.txt` inside `Application.dataPath`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Reference

| Source | Key or Symbol | Default or Observed Value | Behavior |
| :--- | :--- | :--- | :--- |
| `Assets/MayaVerseLowPoly.ini` | `[NetworkConfig] ServerIP`, `ServerPort` | `46.101.163.17` (fallback `127.0.0.1`), `4296` | Target Hazel UDP server; `NetworkManager.Start` auto-creates the INI file and writes `127.0.0.1` if `ServerIP` is missing |
| `Assets/MayaVerseLowPoly.ini` | `[NetworkConfig] ServerVoiceIP`, `ServerVoicePort`, `RoomNameVoice` | `46.101.163.17`, `64738`, empty | Voice server endpoint and room identifier |
| `Assets/MayaVerseLowPoly.ini` | `[VoiceAccount] Login`, `Password` | `Vytek`, empty | Credentials for voice server login |
| `Assets/MayaVerseLowPoly.ini` | `[Avatar]` & `[AvatarConfig] AvatarName` | `Vytek` | Display name rendered above local avatar head; duplicated across two sections |
| `Assets/MayaVerseLowPoly.ini` | `[ObjectSpawned] Spawned`, `[DebugLog] GUIDebug` | `1`, `1` | Feature flags for object spawn state and on-screen debug logging |
| `Assets/StreamingAssets/Config.json` | `m_TimeOut`, `m_MaxRestConnections`, `m_Credentials` | `30.0`, `5`, `TextToSpeechV1` Basic Auth | IBM Watson SDK HTTP timeout, connection cap, classifier directory path, and service URL |
| `Assets/Plugins/BetterToolsEditor/Settings.cs` | `settings.xml` (`[XmlRoot("Settings")]`) | Saved under BetterToolsEditor settings directory inside `Application.dataPath` | Persists `ToolSettings` via `XmlSerializer` |
| Scripting Define Symbols | `UNITY_EDITOR`, `SHOW_DEBUG_MESSAGES` | Editor-active or custom define | Controls compilation of `Logger.Log` calls in `Assets/Scripts/Helpers/Logger.cs` |

### Error Taxonomy and Critical Edge Cases
- **Missing Dispatcher Prefab**: Calling `UnityMainThreadDispatcher.Instance()` before the `UnityMainThreadDispatcher` prefab (`Assets/Prefabs/UnityMainThreadDispatcher.prefab.meta`) runs `Awake()` throws `System.Exception`. Reimplementations must guarantee scene presence or lazy auto-instantiation.
- **Unconditional `UnityEditor` Import**: `Assets/Scripts/Networking/NetworkPlayerVRME.cs` declares `using UnityEditor;` without `#if UNITY_EDITOR` guards, which causes compilation failure during standalone Unity Player builds. Remove the unused import in any clean reimplementation.
- **Static Event Subscription Leaks**: `NetworkCube`, `NetworkObject`, `NetworkPlayer`, and `NetworkPlayerParent` attach delegates to static `NetworkManager` events in `Start()` but never detach them in `OnDestroy()`. After `DestroyImmediate(gameObject)` runs on client disconnect, orphaned delegates remain subscribed and risk `MissingReferenceException` on subsequent packets; reimplementations MUST unsubscribe in `OnDestroy()`.
- **Runtime `DestroyImmediate` Usage**: `NetworkPlayer.DestroyGameObjectOnTheMainThread` and `NetworkPlayerParent.DestroyGameObjectOnTheMainThread` call `DestroyImmediate(gameObject)` instead of `Destroy(gameObject)`, bypassing Unity's deferred frame-end cleanup.
- **Hardcoded VR Initialization Delay**: `AvatarCameraRigSync` relies on a fixed 2-second `Invoke("ShimBypassForTime", 2)`. If VRTK SDK setup takes longer or no headset is attached, `VRTK_DeviceFinder.DeviceTransform(device)` returns `null` and throws `NullReferenceException`. Prefer subscribing to VRTK's SDK loaded event.
- **Unchecked List Indexing**: `StartGame.Start` indexes `GameObjectTracker.AllGameObjects[1]` directly, throwing `NullReferenceException` when zero trackers are enabled or `ArgumentOutOfRangeException` when fewer than two exist.
- **Concurrent File Logging & Secret Hygiene**: `CustomLogger.LogIt` performs unsynchronized `File.CreateText` and append operations that can contend if triggered concurrently from Hazel's background thread and Unity's main thread; guard file writes with a static lock object. Additionally, `Assets/StreamingAssets/Config.json` in the source snapshot contains plaintext Watson Basic Auth credentials (`m_User`, `m_Password`); reimplementations MUST load credentials from environment variables or a secure local vault outside version control.
- **Physics-Tick Console Spam**: `ClockScript.FixedUpdate` calls `Debug.Log` on every fixed physics step (50 Hz default), which triggers `CustomLogger` disk writes in standalone builds unless throttled.

### Deployment Model
Build as a standalone Windows x64 Unity executable with VR Support enabled (OpenVR and Oculus SDKs). Place `Assets/MayaVerseLowPoly.ini` in the built player's `Application.dataPath` directory (`<AppName>_Data`), bundle `Assets/StreamingAssets/Config.json` with rotated Watson credentials, and ensure outbound UDP access to `ServerIP:4296` and HTTPS access to the Watson endpoint.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Procedure
1. Install **Unity 2017.1.1f01** (matching `ProjectSettings/ProjectVersion.txt`) on Windows with SteamVR or Oculus PC software installed.
2. Remove the unused `using UnityEditor;` directive from `Assets/Scripts/Networking/NetworkPlayerVRME.cs` before building a standalone executable.
3. Configure `Assets/MayaVerseLowPoly.ini` with reachable Hazel UDP (`ServerIP`, `ServerPort`) and voice endpoints, and inject valid IBM Watson Text-to-Speech credentials into `Assets/StreamingAssets/Config.json`.
4. Open `MainScene` (`Assets/Scenes/MainScene.unity.meta`), verify `UnityMainThreadDispatcher` (`Assets/Prefabs/UnityMainThreadDispatcher.prefab.meta`) and `NetworkManager` exist in the hierarchy, and run in Play Mode or build via Unity File -> Build Settings -> PC, Mac & Linux Standalone (Windows x86_64) with Virtual Reality Supported enabled.

### Verification and Test Strategy
No automated test suite exists in the repository snapshot. A reimplementation should include Unity EditMode and PlayMode tests covering:
- **FlatBuffers Round-Trip Tests**: Serialize and deserialize `HazelTest.Object` (all 6 fields including `Vec3` and `Vec4` byte alignment) and `HazelMessage.HMessage` (`Command`, `Answer`) with 1-byte `SendType` prefix stripping.
- **Dispatcher Concurrency Test**: Enqueue 100 actions from background threads into `UnityMainThreadDispatcher`, invoke `Update()` on the main thread, and assert FIFO completion without race conditions.
- **Deterministic Math Tests**: Assert `ClockScript.Clock(24).GetTime()` wraparound across midnight, `DayNightCycle` dot-product clamping at horizon boundaries (`minPoint`, `minAmbientPoint`), and `NetworkManager` vector string round-trips.
- **Multiplayer Integration Test**: Connect two clients to a mock Hazel UDP relay; verify `SetUIDInMainThread` nameplate formatting, `> 0.05` m and `> 0.3` deg delta gating, `NetworkObject` kinematic lock handoff during simulated VRTK grab and ungrab, and clean remote avatar destruction without dangling event handlers on disconnect.

### Ordered From-Scratch Reimplementation Steps
1. **Binary Protocol Layer**: Define the `HazelTest` (`Vec3`, `Vec4`, `Object`) and `HazelMessage` (`HMessage`) FlatBuffers schemas and compile C# accessors matching the exact vtable slot indices (0–5 and 0–1).
2. **Thread Bridge & Diagnostics**: Implement `UnityMainThreadDispatcher` (locked FIFO queue drained in `Update`) and thread-safe `CustomLogger` plus conditionally compiled `Logger`.
3. **Configuration Loaders**: Implement INI parsing for `Assets/MayaVerseLowPoly.ini` (auto-creating missing files with `127.0.0.1` fallback) and JSON credential loading for `Assets/StreamingAssets/Config.json`.
4. **UDP Transport Broker**: Implement `NetworkManager` over Hazel UDP with 1-byte `SendType` framing, static event dispatch (`OnReceiveMessageFromGameObjectUpdate`, `OnDisconnectedClientUpdate`), `SetUIDInMainThread`, and `SpawnPlayerInMainThread`.
5. **VR Avatar Rig & Replication**: Implement `AvatarCameraRigSync` (subscribing to VR rig readiness rather than a blind 2-second delay), `NetworkPlayerVRME` (local `Head`, `LeftHand`, `RightHand` broadcaster), `NetworkPlayer`, and `NetworkPlayerParent` (with `OnDestroy` event unsubscription).
6. **Networked Props & Physics Ownership**: Implement `NetworkCube` and `NetworkObject` (`VRTK_InteractableObject` grab and ungrab kinematic ownership locking plus echo-free transform application).
7. **World Simulation & Audio**: Implement `DayNightCycle` with its custom editor bridge, `ClockScript`, `GameObjectTracker`, `PlayerGameObjectTracker`, `TextToSpeechWatsonVR`, and assemble `MainScene` with `PlayerAvatarVR` and grabbable prefabs (`Assets/Prefabs/PotionVRTK.prefab.meta`).

### Grounded Source Provenance
- **Inspected Repository Files**: `.gitignore`, `LICENSE.txt`, `README.md`, `ProjectSettings/ProjectVersion.txt`, `Assets/Docs/README.md`, `Assets/Docs/README.md.meta`, `Assets/Docs/CHANGELOG.txt`, `Assets/MayaVerseLowPoly.ini`, `Assets/StreamingAssets/Config.json`, `Assets/Scenes/MainScene.unity.meta`, `Assets/Resources/PlayerAvatarVR.prefab.meta`, `Assets/Resources/DOTweenSettings.asset.meta`, `Assets/Prefabs/UnityMainThreadDispatcher.prefab.meta`, `Assets/Prefabs/PotionVRTK.prefab.meta`, `Assets/Scripts/AvatarCameraRigSync.cs`, `Assets/Scripts/ClockScript.cs`, `Assets/Scripts/CustomLogger.cs`, `Assets/Scripts/DayNightCycle.cs`, `Assets/Scripts/GameObjectTracker.cs`, `Assets/Scripts/PlayerGameObjectTracker.cs`, `Assets/Scripts/StartGame.cs`, `Assets/Scripts/TextToSpeechWatsonVR.cs`, `Assets/Scripts/Helpers/Logger.cs`, `Assets/Scripts/Networking/NetworkCube.cs`, `Assets/Scripts/Networking/NetworkManager.cs`, `Assets/Scripts/Networking/NetworkObject.cs`, `Assets/Scripts/Networking/NetworkPlayer.cs`, `Assets/Scripts/Networking/NetworkPlayerParent.cs`, `Assets/Scripts/Networking/NetworkPlayerVRME.cs`, `Assets/Scripts/Networking/SaveSchemaHazel.cs`, `Assets/Scripts/Networking/SaveSchemaHazelMessage.cs`, `Assets/Scripts/Networking/UnityMainThreadDispatcher.cs`, `Assets/Plugins/BetterToolsEditor/MoveHandle.cs`, `Assets/Plugins/BetterToolsEditor/RotateHandle.cs`, `Assets/Plugins/BetterToolsEditor/ScaleHandle.cs`, `Assets/Plugins/BetterToolsEditor/Settings.cs`, `Assets/Editor/CreateNewPrefab.cs`, `Assets/Editor/DayNightCycleEditor.cs`, `Assets/EffectExamples/Shared/Scripts/DecalDestroyer.cs`, `Assets/EffectExamples/Shared/Scripts/GunAim.cs`, `Assets/EffectExamples/Shared/Scripts/GunShoot.cs`, `Assets/EffectExamples/Shared/Scripts/ParticleExamples.cs`, `Assets/EffectExamples/Shared/Scripts/ParticleMenu.cs`, `Assets/Libs/GLTF/Scripts/AsyncAction.cs`, `Assets/Libs/GLTF/Scripts/Exceptions.cs`, `Assets/Libs/MagicMirror/Demo/Standard Assets/Environment/Water/Water/Scripts/SpecularLighting.cs`, `Assets/Materials/Prototype Materials/ShowcaseMovement.cs`, `Assets/Meshes/Campfire/Script/FireLightScript.cs`, `Assets/Meshes/TFP_Water/MirrorReflection.cs`, `Assets/PostProcessing/Editor/Models/AmbientOcclusionModelEditor.cs`, `Assets/PostProcessing/Editor/Models/AntialiasingModelEditor.cs`, `Assets/PostProcessing/Textures/Spectral LUTs/SpectralLut_BlueRed.tga`, `Assets/PostProcessing/Textures/Spectral LUTs/SpectralLut_GreenPurple.tga`, `Assets/PostProcessing/Textures/Spectral LUTs/SpectralLut_PurpleGreen.tga`, `Assets/PostProcessing/Textures/Spectral LUTs/SpectralLut_RedBlue.tga`, `Assets/Standard Assets/CrossPlatformInput/Scripts/AxisTouchButton.cs`, `Assets/Standard Assets/CrossPlatformInput/Scripts/ButtonHandler.cs`, `Assets/Utils/Ansel/Scripts/Ansel.cs`.
- **Inspected Primary Symbols**: `AvatarCameraRigSync`, `ClockScript`, `ClockScript.Clock`, `CustomLogger`, `DayNightCycle`, `GameObjectTracker`, `PlayerGameObjectTracker`, `StartGame`, `TextToSpeechWatsonVR`, `MoveHandle`, `RotateHandle`, `ScaleHandle`, `SettingsSerializer`, `ToolSettings`, `Logger`, `Logger.LOG_TYPE`, `NetworkCube`, `NetworkManager`, `NetworkManager.ReceiveMessageFromGameObject`, `NetworkManager.DisconnectedClientToDestroyPlayerGameObject`, `NetworkManager.SendType`, `NetworkManager.PacketId`, `NetworkManager.CommandType`, `NetworkObject`, `NetworkPlayer`, `NetworkPlayerParent`, `NetworkPlayerVRME`, `HazelTest.Vec3`, `HazelTest.Vec4`, `HazelTest.Object`, `HazelMessage.HMessage`, `UnityMainThreadDispatcher`, `DecalDestroyer`, `GunAim`, `GunShoot`, `ParticleExamples`, `ParticleMenu`.