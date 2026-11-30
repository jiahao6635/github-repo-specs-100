# Papitas30/UnityProjects — Reimplementation Specification

- **Rank**: 40
- **Repository**: `Papitas30/UnityProjects`
- **URL**: https://github.com/Papitas30/UnityProjects
- **Commit / Snapshot**: `11b8f3639dc0d7b0d977053912f6400fef37b086` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`Papitas30/UnityProjects` is an MIT-licensed multi-project Unity game development monorepo aggregating 13 standalone Unity project directories under one repository root (`README.md`, `LICENSE`). Across approximately 802 MB and 6,859 tracked files (752 C# source files totaling 5,442,242 bytes, plus 527,983 bytes of ShaderLab and 83,964 bytes of HLSL), the repository implements independent game titles and gameplay prototypes focused on NavMesh enemy AI, first-person shooter (FPS) weapon mechanics, third-person and slope-aware character locomotion, vehicle driving physics, lighting, and runtime performance optimization.

According to `README.md`, project maturity spans three tiers: finished titles (**Mouse Drift**, **Ghostopia**), actively developed games (**Ghostopia 2.0**, **FPS Game**), and unfinished prototypes (**Fire Daps**, **Mira Diary**, **Bettter Slope+**). Six additional standalone project directories exist in the repository tree: **2D Grace Rush**, **Combat Test**, **GearSystem-main**, **ML Agent Test**, **Vroom Vroom Simulator**, and **ExportedProject**.

**Scope and Non-Goals**: All projects are self-contained, client-side Unity applications. The repository does not implement shared cross-project C# libraries, backend services, network multiplayer protocols, external database schemas, or standalone command-line tools. Each project owns isolated Unity package manifests, scene templates, and editor configurations.

## 2. Tech Stack, Runtime, and Dependencies

The runtime platform is the **Unity Engine** executing managed C# (`MonoBehaviour` scripting, C# 9 target-typed `new()` syntax) alongside ShaderLab and HLSL shaders. Inspected manifests confirm two Unity Engine generations across the monorepo: a modern **Universal Render Pipeline (URP) 17.3.0** 2D stack (`2D Grace Rush/Packages/manifest.json`, `2D Grace Rush/Packages/packages-lock.json`) and an earlier **Built-in Render Pipeline** stack (`Bettter Slope+/Packages/manifest.json`, `Bettter Slope+/Packages/packages-lock.json`). Standalone Windows Burst AOT compilation profiles are configured in **Ghostopia 2.0** and **Vroom Vroom Simulator**.

| Package or Engine Namespace | Version Observed | Source Project Manifest or Module | Role |
| :--- | :--- | :--- | :--- |
| `com.unity.render-pipelines.universal` | `17.3.0` | `2D Grace Rush/Packages/manifest.json` | URP rendering (`core` `17.3.0`, `shadergraph` `17.3.0`) |
| `com.unity.inputsystem` | `1.17.0` | `2D Grace Rush/Packages/manifest.json` | Action-map input (`Inputs.IPlayerActions`) |
| `com.unity.2d.*` suite (9 packages) | `1.0.0` to `13.0.2` | `2D Grace Rush/Packages/manifest.json` | 2D animation, Aseprite, PSD, pixel-perfect, tilemap, spriteshape |
| `com.unity.ugui` | `2.0.0` and `1.0.0` | `2D Grace Rush/Packages/manifest.json`, `Bettter Slope+/Packages/manifest.json` | Runtime canvas UI |
| `com.unity.textmeshpro` (`TMPro`) | `3.0.6` | `Bettter Slope+/Packages/manifest.json`, `FPS Game/Assets/Scripts/FPS.cs` | HUD text (`TextMeshProUGUI`, velocity telemetry) |
| `com.unity.test-framework` | `1.6.0` and `1.1.33` | Both inspected manifests | NUnit test runner (`ext.nunit` `2.0.5` and `1.0.6`) |
| `com.unity.burst` & `com.unity.collections` | `1.8.26`, `2.6.2` | `2D Grace Rush/Packages/packages-lock.json` | Native jobs, Burst AOT, `com.unity.mathematics` `1.3.3` |
| `com.unity.timeline` & `com.unity.visualscripting` | `1.8.9` and `1.6.4`; `1.9.9` and `1.7.8` | Both inspected manifests | Sequencer timelines and visual node graphs |
| `com.unity.feature.development` | `1.0.1` | `Bettter Slope+/Packages/manifest.json` | Profile Analyzer `1.1.1`, Code Coverage `1.0.1`, Editor Coroutines |
| `com.unity.services.core` & `newtonsoft-json` | `1.4.2`, `3.0.2` | `Bettter Slope+/Packages/packages-lock.json` | Transitive collab-proxy (`1.17.2`) dependencies |
| `UnityEngine.AI` (`com.unity.modules.ai`) | `1.0.0` (builtin) | `FPS Game/Assets/Scripts/EnemyAI.cs` | `NavMeshAgent` pathfinding and navigation |
| `UnityEngine.Pool` | Engine core | `FPS Game/Assets/Scripts/GunSystem.cs`, `FPS Game/Assets/Scripts/DecalDestroyer.cs` | Generic `IObjectPool<T>` and `ObjectPool<T>` |

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured as a flat monorepo of 13 independent Unity project roots alongside root repository configuration files (`README.md`, `LICENSE`, `.gitattributes`, `.gitignore`). There is no shared code package between projects; reusable mechanics such as slope-aware `PlayerMovement` are duplicated and diverged per project.

### Project Directory Topology

| Project Root | Maturity (`README.md`) | Indexed Configuration and Script Paths |
| :--- | :--- | :--- |
| **FPS Game** | Active | `FPS Game/Packages/manifest.json`, `FPS Game/ProjectSettings/ProjectVersion.txt`, `FPS Game/.editorconfig`, `FPS Game/.vsconfig`, 11 core scripts |
| **Combat Test** | Unlisted prototype | `Combat Test/Packages/manifest.json`, `Combat Test/ProjectSettings/ProjectVersion.txt`, `Combat Test/.vsconfig`, `Combat Test/.idea/.idea.Combat Test/.idea/.gitignore`, 2 scripts |
| **Bettter Slope+** | Unfinished | `Bettter Slope+/Packages/manifest.json`, `Bettter Slope+/ProjectSettings/ProjectVersion.txt`, `Bettter Slope+/.vsconfig`, 3 scripts |
| **2D Grace Rush** | Unlisted prototype | `2D Grace Rush/Packages/manifest.json`, `2D Grace Rush/ProjectSettings/ProjectVersion.txt`, `2D Grace Rush/ProjectSettings/SceneTemplateSettings.json`, 2 scripts |
| **Ghostopia 2.0** | Active | `Ghostopia 2.0/Packages/manifest.json`, `Ghostopia 2.0/Assets/Readme.asset.meta`, `Ghostopia 2.0/ProjectSettings/BurstAotSettings_StandaloneWindows.json`, `Ghostopia 2.0/ProjectSettings/CommonBurstAotSettings.json` |
| **Ghostopia** | Finished | `Ghostopia/Packages/manifest.json`, `Ghostopia/.editorconfig`, `Ghostopia/.vscode/settings.json`, `Ghostopia/.vsconfig`, `Ghostopia/ProjectSettings/SceneTemplateSettings.json` |
| **Mouse Drift** | Finished | `Mouse Drift/Packages/manifest.json`, `Mouse Drift/.vsconfig`, `Mouse Drift/ProjectSettings/SceneTemplateSettings.json` |
| **Vroom Vroom Simulator** | Unlisted prototype | `Vroom Vroom Simulator/Packages/manifest.json`, `Vroom Vroom Simulator/ProjectSettings/BurstAotSettings_StandaloneWindows.json`, `Vroom Vroom Simulator/ProjectSettings/CommonBurstAotSettings.json` |
| **GearSystem-main** | Unlisted prototype | `GearSystem-main/Assets/PROMETEO - Car Controller/Scripts/CameraFollow.cs`, `GearSystem-main/Packages/manifest.json`, `GearSystem-main/.vsconfig` |
| **Fire Daps** | Unfinished | `Fire Daps/Assets/NewBehaviourScript.cs`, `Fire Daps/Packages/manifest.json`, `Fire Daps/ProjectSettings/ProjectVersion.txt`, `Fire Daps/.vsconfig` |
| **ML Agent Test** | Unlisted prototype | `ML Agent Test/Packages/manifest.json`, `ML Agent Test/Packages/packages-lock.json`, `ML Agent Test/.vsconfig` |
| **Mira Diary** | Unfinished | `Mira Diary/Packages/manifest.json`, `Mira Diary/Packages/packages-lock.json`, `Mira Diary/.vsconfig` |
| **ExportedProject** | Unlisted export | `ExportedProject/Assets/Scripts/Assembly-CSharp-firstpass/CableProceduralCurve.cs` |

### Inspected C# Module Architecture

| Exact File Path | Primary Type | Responsibility |
| :--- | :--- | :--- |
| `2D Grace Rush/Assets/Scripts/PlayerInput.cs` | `PlayerInput` | Binds generated `Inputs.IPlayerActions` callbacks to Unity Input System lifecycle |
| `2D Grace Rush/Assets/Scripts/PlayerManager.cs` | `PlayerManager` | Player coordinator stub implementing `Start` and `Update` |
| `Bettter Slope+/Assets/Scripts/MovingTarget.cs` | `MovingTarget` | Endpoint-oscillating target translating between `startPos` and `endPos` |
| `Bettter Slope+/Assets/Scripts/NewBehaviourScript.cs` | `NewBehaviourScript` | Default Unity `MonoBehaviour` lifecycle scaffold |
| `Bettter Slope+/Assets/Scripts/PlayerMovement.cs` | `PlayerMovement` | Auto-forward Rigidbody runner with horizontal steering and slope physics |
| `Combat Test/Assets/Scripts/PlayerMovement.cs` | `PlayerMovement` | Full 3D Rigidbody controller with walk, sprint, crouch, jump, slopes, and TMP velocity HUD |
| `Combat Test/Assets/Scripts/ThirdPersonCamDone.cs` | `ThirdPersonCamDone` | Cursor-locked dual-mode (`Basic`, `Combat`) third-person camera controller |
| `FPS Game/Assets/Scripts/EnemyAI.cs` | `EnemyAI` | NavMesh patrol, chase, and critical-range attack state controller |
| `FPS Game/Assets/Scripts/EnemyFOV.cs` | `EnemyFOV` | Raycasted visibility scanner and procedural vision-cone mesh builder |
| `FPS Game/Assets/Scripts/GunSystem.cs` | `GunSystem` | Hitscan firearm with recoil hook, reload cycle, and 30-item decal `ObjectPool` |
| `FPS Game/Assets/Scripts/DecalDestroyer.cs` | `DecalDestroyer` | Timed coroutine returning spawned bullet decals to `IObjectPool<DecalDestroyer>` |
| `FPS Game/Assets/Scripts/GunSway.cs` | `GunSway` | Clamped mouse-delta weapon viewmodel sway interpolator |
| `FPS Game/Assets/Scripts/Laser.cs` | `Laser` | Right-click raycasted laser dot aligned to surface normals with gun-sway offset |
| `FPS Game/Assets/Scripts/Leaning.cs` | `Leaning` | Smooth coroutine-driven camera or weapon lean toward `PeakLeft` on `Q` |
| `FPS Game/Assets/Scripts/Knife.cs` | `Knife` | Trigger-collider melee weapon supporting quick and hold attacks |
| `FPS Game/Assets/Scripts/GrenadeLauncher.cs` | `GrenadeLauncher` | Camera-raycasted 500 m parallax-corrected grenade thrower with ammo counter |
| `FPS Game/Assets/Scripts/Grenade.cs` | `Grenade` | Physics explosive with collision filtering, touch detonation, and `OverlapSphere` AoE |
| `FPS Game/Assets/Scripts/FPS.cs` | `FPS` | Window-averaged unscaled frame-rate counter writing to `TextMeshProUGUI` |

## 4. Entry Points and Execution Flow

No standalone `Main` method exists; Unity's native engine loop drives all execution via scene-instantiated `MonoBehaviour` event hooks in deterministic phase order:

1. **Activation (`OnEnable`)**:
   - `PlayerInput.OnEnable` lazily instantiates `Inputs`, registers `input.Player.SetCallbacks(this)`, and enables the `Player` action map.
   - `DecalDestroyer.OnEnable` immediately launches the `Pooling` coroutine whenever a decal is activated by `GunSystem.OnGetDecal`.
2. **Initialization (`Start`)**:
   - Physics controllers (`PlayerMovement.Start` in both **Bettter Slope+** and **Combat Test**) cache `Rigidbody`, set `rb.freezeRotation = true`, and (in **Combat Test**) record `startYScale` and `readyToJump = true`.
   - `ThirdPersonCamDone.Start` locks and hides the OS mouse cursor (`CursorLockMode.Locked`, `Cursor.visible = false`).
   - `GunSystem.Start` constructs `ObjectPool<DecalDestroyer>` (`maxSize: 30`); `GunSway.Start` stores `initialPosition`; `Laser.Start` caches `SpriteRenderer`; `Knife.Start` sets `canAttack = true`; `FPS.Start` binds `TextMeshProUGUI` and renders an initial frame-rate sample.
   - `EnemyFOV.Start` allocates `"View Mesh"`, assigns `viewMeshFilter.mesh`, and starts `FindPlayersWithDelay(0.15f)`. `EnemyAI.Start` captures `aiSpeed = agent.speed` and triggers `Patroling()`.
   - `MovingTarget.Start` initializes `movingToEnd = true` and `destination = endPos`.
3. **Fixed Physics Step (`FixedUpdate`)**:
   - `PlayerMovement.FixedUpdate` calls `MovePlayer()`, applying slope-projected or planar forces to `Rigidbody`.
4. **Per-Frame Game Loop (`Update`)**:
   - Locomotion: `PlayerMovement.Update` performs ground raycasting, reads input (`MyInput`), clamps velocity (`SpeedControl`), and updates `MovementState` (`StateHandler`).
   - Camera and targets: `ThirdPersonCamDone.Update` switches camera modes (`Alpha1`, `Alpha2`) and rotates `orientation` and player mesh; `MovingTarget.Update` checks `PositionReached()` and calls `MoveTarget()`.
   - Combat and AI: `GunSystem.Update` routes to `MyInput`, `Shoot`, `Reload`; `GunSway.Update` updates `swayVector`; `Knife.Update` arms melee input; `GrenadeLauncher.Update` polls `throwKey` to invoke `Throw`; `Grenade.Update` tracks detonation fuse; `EnemyAI.Update` runs sphere checks and dispatches `Patroling`, `ChasePlayer`, and `AttackPlayer`; `FPS.Update` accumulates frame counts.
5. **Post-Update Render Sync (`LateUpdate`)**:
   - `EnemyFOV.LateUpdate` rebuilds the vision mesh via `DrawFieldOfView()`.
   - `Laser.LateUpdate` updates the laser dot while `Input.GetMouseButton(1)` is held.
   - `Leaning.LateUpdate` interpolates transform position and rotation toward `PeakLeft` while `KeyCode.Q` is held.
6. **Physics Callbacks, Coroutines, and Teardown**:
   - `Grenade.OnCollisionEnter` filters tags and triggers `Explode`; `Knife.OnTriggerEnter` deals `EnemyAI.TakeDamage(damage)`.
   - `Invoke` timers drive `ResetJump`, `ResetShot`, `ReloadFinished`, `ResetThrow`, `ResetAttack`, and `Delay`.
   - `PlayerInput.OnDisable` deactivates input callbacks; `EnemyAI.OnDrawGizmosSelected` and `Grenade.OnDrawGizmosSelected` render editor wireframes.

## 5. Core Data Models, Schemas, and State

### Core Runtime Contracts, Structs, and Enums

```csharp
// FPS Game/Assets/Scripts/EnemyFOV.cs
public struct ViewCastInfo {
    public bool hit; public Vector3 point; public float dst; public float angle;
    public ViewCastInfo(bool _hit, Vector3 _point, float _dst, float _angle);
}
public struct EdgeInfo {
    public Vector3 pointA; public Vector3 pointB;
    public EdgeInfo(Vector3 _pointA, Vector3 _pointB);
}

// Combat Test/Assets/Scripts/PlayerMovement.cs & Bettter Slope+/Assets/Scripts/PlayerMovement.cs
public enum MovementState { walking, sprinting, crouching, air } // Bettter Slope+ uses walking, air

// Combat Test/Assets/Scripts/ThirdPersonCamDone.cs
public enum CameraStyle { Basic, Combat }

// 2D Grace Rush/Assets/Scripts/PlayerInput.cs
public interface IPlayerActions {
    void OnMove(InputAction.CallbackContext context);   void OnLook(InputAction.CallbackContext context);
    void OnAttack(InputAction.CallbackContext context); void OnInteract(InputAction.CallbackContext context);
    void OnCrouch(InputAction.CallbackContext context); void OnJump(InputAction.CallbackContext context);
    void OnPrevious(InputAction.CallbackContext context); void OnNext(InputAction.CallbackContext context);
    void OnSprint(InputAction.CallbackContext context); void OnClick(InputAction.CallbackContext context);
}
```

### Component State and Invariants

| Component | Key Serialized and Runtime Fields | State Invariants |
| :--- | :--- | :--- |
| `PlayerMovement` (**Bettter Slope+**) | `rb`, `forwardSpeed`, `moveSpeed`, `horizontalInput`, `moveDirection`, `grounded`, `exitingSlope`, `slopeHit`, `playerHeight`, `maxSlopeAngle`, `whatIsGround`, `state` | `rb.freezeRotation == true`; 3D speed clamped to `moveSpeed` on slopes, XZ speed clamped otherwise |
| `PlayerMovement` (**Combat Test**) | Adds `orientation`, `verticalInput`, `crouchSpeed`, `sprintSpeed`, `jumpForce`, `jumpCooldown`, `jumpKey`, `crouchKey`, `sprintKey`, `readyToJump`, `startYScale`, `TMP` | `readyToJump` gates jumps via `jumpCooldown`; `exitingSlope` stays `true` from `Jump` until `ResetJump` |
| `ThirdPersonCamDone` | `player`, `orientation`, `thirdPersonCam`, `combatCam`, `currentStyle` | Exactly one of `thirdPersonCam` or `combatCam` is active after `SwitchCameraStyle` |
| `MovingTarget` | `startPos`, `endPos`, `destination`, `distanceToStartPos`, `distanceToEndPos`, `distanceThreshold`, `moveSpeed`, `movingToEnd` | `destination` is always either `endPos` (`movingToEnd == true`) or `startPos` (`movingToEnd == false`) |
| `EnemyAI` | `agent`, `player`, `aiSpeed`, `walkPointRange`, `walkPoint`, `walkPointSet`, `attackRange`, `criticalRange`, `whatIsGround`, `whatIsPlayer`, `playerInAttackRange`, `playerInCriticalRange`, `hasChased` | Reads shared static `EnemyFOV.isVisible`; `agent.speed` decreases only while `playerInCriticalRange` and `agent.speed > aiSpeed divided by 1.5` |
| `EnemyFOV` | `static bool isVisible`, `viewMesh`, `viewMeshFilter`, `viewAngle`, `meshResolution`, `edgeResolveIterations`, `edgeDstThreshold` | Dynamic `"View Mesh"` bound to `viewMeshFilter.mesh`; visibility polls every `0.15f` seconds |
| `GunSystem` & `DecalDestroyer` | `decalPool`, `recoil`, `attackPoint`, `rayHit`; `lifeTime`, `dPool` | `ObjectPool<DecalDestroyer>` bounded by `maxSize: 30`; decals self-release after `lifeTime` |
| `GunSway` & `Laser` | `initialPosition`, `amount`, `maxAmount`, `smoothAmount`, `swayVector`; `laserSprite`, `laserStart`, `rayHit`, `gunSwayer` | `swayVector` stays bounded within `[-maxAmount, maxAmount]` offsets around `initialPosition` |
| `Leaning` | `leaning`, `lerpness`, `timeElapsed`, `PeakLeft` | Active coroutines reset on lean rising edge so `lerpness` and `timeElapsed` restart at `0` |
| `Knife` | `canAttack`, `quickKnife`, `holdKnife`, `damage` | `canAttack` starts `true`; damage applies only inside `OnTriggerEnter` for tag `"Enemy"` |
| `GrenadeLauncher` & `Grenade` | `throwKey`, `readyToThrow`, `totalThrows`, `cam`, `attackPoint`, `layerMask`; `explosion`, `explosionRange`, `explosionDamage`, `explosionForce`, `whatIsEnemies`, `collisions`, `explodeOnTouch` | Throw requires `readyToThrow && totalThrows > 0`; `collisions` excludes `"Grenade"` and `"Player"` tags |
| `FPS` | `fpsText`, `runningTotalFps`, `framesChecked`, `currentTime`, `secondsPerUpdate` | Accumulators reset to `0` once `currentTime >= secondsPerUpdate` |

### Project Asset and Template Schemas

- **Scene Template Settings (`2D Grace Rush/ProjectSettings/SceneTemplateSettings.json`)**: JSON object with `templatePinStates` (array), `dependencyTypeInfos` (22 objects containing `userAdded`, `type`, `defaultInstantiationMode`), `defaultDependencyTypeInfo` (`defaultInstantiationMode: 1`), and `newSceneOverride: 0`. Mode `1` (Reference) applies to `ComputeShader`, `MonoScript`, `SceneAsset`, `Shader`, and `ShaderVariantCollection`; mode `0` (Clone) applies to animation, audio mixer, cubemap, GameObject, lighting, material, physics material, post-processing, volume profile, texture, and timeline assets.
- **Unity Asset Metadata (`Ghostopia 2.0/Assets/Readme.asset.meta`)**: YAML format `fileFormatVersion: 2` binding a 32-hex `guid` (`8105016687592461f977c054a80ce2f2`) to `NativeFormatImporter` fields (`externalObjects`, `mainObjectFileID`, `userData`, `assetBundleName`, `assetBundleVariant`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Because all 13 projects are offline Unity applications, the repository defines zero HTTP servers, RPC endpoints, network sockets, or custom CLI flags. External system interaction occurs through Unity player input surfaces, scene-level Unity component contracts, inter-script C# method boundaries, and Unity Package Manager registry resolution (`https://packages.unity.com`).

### Player Input Surface

| Subsystem and File | Input Mechanism | Binding or Action | Runtime Effect |
| :--- | :--- | :--- | :--- |
| `2D Grace Rush/Assets/Scripts/PlayerInput.cs` | Unity Input System (`Inputs.IPlayerActions`) | `Sprint` (`OnSprint`) | Logs `"inside"` when `context.performed`; always logs `"outside"` |
| `2D Grace Rush/Assets/Scripts/PlayerInput.cs` | Unity Input System (`Inputs.IPlayerActions`) | `Move`, `Look`, `Attack`, `Interact`, `Crouch`, `Jump`, `Previous`, `Next`, `Click` | `Click` handled; other 8 callbacks throw `System.NotImplementedException` |
| `Bettter Slope+/Assets/Scripts/PlayerMovement.cs` | Legacy `Input.GetAxisRaw` | `"Horizontal"` | Lateral steering alongside automatic +Z forward thrust |
| `Combat Test/Assets/Scripts/PlayerMovement.cs` | Legacy `Input.GetAxisRaw` & `GetKey` | `"Horizontal"`, `"Vertical"`, `jumpKey`, `crouchKey`, `sprintKey` | Planar movement, impulse jump with cooldown, crouch and sprint states |
| `Combat Test/Assets/Scripts/ThirdPersonCamDone.cs` | Legacy `Input.GetKeyDown` & `GetAxis` | `KeyCode.Alpha1`, `KeyCode.Alpha2`, `"Horizontal"`, `"Vertical"` | Switches `CameraStyle.Basic` vs `CameraStyle.Combat`; rotates player in `Basic` |
| `FPS Game/Assets/Scripts/GunSway.cs` | Legacy `Input.GetAxis` | `"Mouse X"`, `"Mouse Y"` | Computes inverted, clamped weapon viewmodel sway |
| `FPS Game/Assets/Scripts/Laser.cs` | Legacy `Input.GetMouseButton` | Button `1` (Right Mouse) | Enables raycasted laser dot while held |
| `FPS Game/Assets/Scripts/Leaning.cs` | Legacy `Input.GetKey` | `KeyCode.Q` | Smoothly interpolates transform toward `PeakLeft` |
| `FPS Game/Assets/Scripts/Knife.cs` | Legacy `Input.GetMouseButton` | Button `0` (Left Mouse) | Sets `holdKnife = true` when `canAttack` is `true` |
| `FPS Game/Assets/Scripts/GrenadeLauncher.cs` | Legacy `Input.GetKeyDown` | Configurable `throwKey` | Launches grenade along parallax-corrected camera aim ray |

### Inter-Script APIs, Tags, LayerMasks, and Required Sibling Components

| Contract Category | Exact Identifier or Signature | Provider | Consumers |
| :--- | :--- | :--- | :--- |
| Damage API | `public void EnemyAI.TakeDamage(int damage)` | `EnemyAI` | `Knife.OnTriggerEnter`, `Grenade.Explode` |
| Pool Injection API | `public void DecalDestroyer.SetPool(IObjectPool<DecalDestroyer> pool)` | `DecalDestroyer` | `GunSystem.CreateDecal` |
| Vision State | `EnemyFOV.isVisible` (static `bool`) | `EnemyFOV.FindVisiblePlayers` | `EnemyAI.Update` |
| Geometry Helper | `public Vector3 EnemyFOV.DirFromAngle(float angleInDegrees, bool angleIsGlobal)` | `EnemyFOV` | `EnemyFOV.ViewCast` and external callers |
| Sway Telemetry | `GunSway.swayVector` (`Vector3`) | `GunSway.Update` | `Laser.LaserRay` |
| Unity Tags | `"Enemy"`, `"Grenade"`, `"Player"` | Scene GameObjects | `Knife.OnTriggerEnter`, `Grenade.OnCollisionEnter` |
| Unity LayerMasks | `whatIsGround`, `whatIsPlayer`, `whatIsEnemies`, `layerMask` | Inspector configuration | `PlayerMovement`, `EnemyAI`, `Grenade`, `GrenadeLauncher` |
| Sibling Components | `Rigidbody`, `NavMeshAgent`, `MeshFilter`, `SpriteRenderer`, `TextMeshProUGUI` | Attached GameObjects | `PlayerMovement`, `EnemyAI`, `EnemyFOV`, `Laser`, `FPS` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 FPS Enemy AI State Machine and Navigation (`FPS Game/Assets/Scripts/EnemyAI.cs`)

On every `Update()`, `EnemyAI` samples two overlap spheres (`attackRange` and `criticalRange` against `whatIsPlayer`) and reads `EnemyFOV.isVisible`. State handlers execute via three sequential, non-exclusive `if` statements rather than an `else if` chain:

- **Patrol (`!playerVis && !playerInCriticalRange`)**: If returning from a prior pursuit (`hasChased == true`), resets `agent.speed = aiSpeed`, sets `agent.acceleration = 7`, navigates once to the last known `player.position`, sets `walkPointSet = true`, and clears `hasChased`. Otherwise, when `!walkPointSet`, `SearchWalkPoint()` samples uniform random `randomX` and `randomZ` in `[-walkPointRange, walkPointRange]` around `transform.position` and validates ground presence via downward raycast (`2f` distance, `whatIsGround`) before assigning `agent.SetDestination(walkPoint)`.
- **Chase (`playerVis || playerInCriticalRange`)**: Calls `ChasePlayer()` to pursue the player target.
- **Attack (`playerInAttackRange && playerVis`)**: Executes *in addition* to `ChasePlayer()` on the same frame. Sets `hasChased = true`, sets destination to `player.position`, sets `walkPointSet = true`, and when `playerInCriticalRange` is true, decelerates smoothly while `agent.speed > aiSpeed divided by 1.5` using `agent.speed -= 4 * Time.deltaTime` and `agent.acceleration -= 1 * Time.deltaTime`.

### 7.2 Dynamic Vision Cone and Binary-Search Edge Refinement (`FPS Game/Assets/Scripts/EnemyFOV.cs`)

`EnemyFOV` decouples visibility detection from mesh construction: `FindPlayersWithDelay(0.15f)` runs on a coroutine loop (approximately 6.67 Hz) to call `FindVisiblePlayers()`, while `LateUpdate()` invokes `DrawFieldOfView()` every rendered frame to project an obstacle-clipped triangle fan onto `viewMesh`.

```csharp
// Pseudocode for EnemyFOV.DrawFieldOfView + EnemyFOV.FindEdge
int stepCount = Mathf.RoundToInt(viewAngle * meshResolution);
float stepAngleSize = viewAngle / stepCount;
List<Vector3> viewPoints = new();
ViewCastInfo oldViewCast = default;

for (int i = 0; i <= stepCount; i++) {
    float angle = transform.eulerAngles.y - (viewAngle / 2f) + (stepAngleSize * i);
    ViewCastInfo newViewCast = ViewCast(angle);
    if (i > 0) {
        bool dstExceeded = Mathf.Abs(oldViewCast.dst - newViewCast.dst) > edgeDstThreshold;
        if (oldViewCast.hit != newViewCast.hit || (oldViewCast.hit && newViewCast.hit && dstExceeded)) {
            // FindEdge: bisect [minAngle, maxAngle] for edgeResolveIterations
            float minA = oldViewCast.angle, maxA = newViewCast.angle;
            Vector3 minPt = Vector3.zero, maxPt = Vector3.zero;
            for (int k = 0; k < edgeResolveIterations; k++) {
                float mid = (minA + maxA) / 2f;
                ViewCastInfo midCast = ViewCast(mid);
                bool midExceeded = Mathf.Abs(oldViewCast.dst - midCast.dst) > edgeDstThreshold;
                if (midCast.hit == oldViewCast.hit && !midExceeded) { minA = mid; minPt = midCast.point; }
                else { maxA = mid; maxPt = midCast.point; }
            }
            if (minPt != Vector3.zero) viewPoints.Add(minPt);
            if (maxPt != Vector3.zero) viewPoints.Add(maxPt);
        }
    }
    viewPoints.Add(newViewCast.point);
    oldViewCast = newViewCast;
}
```

### 7.3 Slope-Aware Rigidbody Movement (`PlayerMovement.cs` Variants)

Both **Combat Test** and **Bettter Slope+** implement physics-based ground and slope locomotion with specific parameter differences:

```csharp
// Core loop across Combat Test & Bettter Slope+ PlayerMovement
// Ground check ray length: (playerHeight * 0.5f) + 0.05f [Combat Test] or + 0.1f [Bettter Slope+]
// Slope check ray length:  (playerHeight * 0.5f) + 0.2f  [Combat Test] or + 0.1f [Bettter Slope+]
bool OnSlope() {
    if (Physics.Raycast(transform.position, Vector3.down, out slopeHit, slopeRayLen)) {
        float angle = Vector3.Angle(Vector3.up, slopeHit.normal);
        return angle < maxSlopeAngle && angle != 0f;
    }
    return false;
}
void FixedUpdate_MovePlayer() {
    // Bettter Slope+ first adds auto-runner thrust: rb.AddForce(0, 0, forwardSpeed * Time.deltaTime)
    // Combat Test computes moveDirection = orientation.forward * v + orientation.right * h
    if (OnSlope() && !exitingSlope) {
        // ForceMode.Force in Combat Test; ForceMode.VelocityChange in Bettter Slope+
        rb.AddForce(GetSlopeMoveDirection() * moveSpeed * 20f, slopeForceMode);
        if (rb.velocity.y > 0f) rb.AddForce(Vector3.down * 80f, ForceMode.Force);
    }
}
void SpeedControl() {
    if (OnSlope() && !exitingSlope && rb.velocity.magnitude > moveSpeed)
        rb.velocity = rb.velocity.normalized * moveSpeed;
    else {
        Vector3 flatVel = new Vector3(rb.velocity.x, 0f, rb.velocity.z);
        if (flatVel.magnitude > moveSpeed)
            rb.velocity = new Vector3(flatVel.normalized.x * moveSpeed, rb.velocity.y, flatVel.normalized.z * moveSpeed);
    }
}
```

In `Combat Test/Assets/Scripts/PlayerMovement.cs`, `StateHandler()` applies priority ordering (`crouchKey` -> `MovementState.crouching` at `crouchSpeed`; else `grounded && sprintKey` -> `MovementState.sprinting` at `sprintSpeed`; followed by walk and air). `Jump()` sets `exitingSlope = true`, zeroes `rb.velocity.y`, applies `transform.up * jumpForce` with `ForceMode.Impulse`, and schedules `ResetJump` after `jumpCooldown` via `Invoke`.

### 7.4 FPS Weapons, Pooling, Sway, Laser, Leaning, and Auxiliary Loops

- **Hitscan Shooting & Decal Pool (`GunSystem`, `DecalDestroyer`)**: `GunSystem.Shoot()` flags `recoil.firing = true`, invokes `recoil.Fire()`, raycasts from `attackPoint.position` along `attackPoint.forward`, and acquires a decal via `decalPool?.Get()` (backed by `ObjectPool<DecalDestroyer>` with `maxSize: 30`). Each active `DecalDestroyer` runs `Pooling()`, waiting `WaitForSeconds(lifeTime)` before calling `dPool?.Release(this)`.
- **Weapon Sway & Laser Sight (`GunSway`, `Laser`)**: `GunSway.Update()` clamps `-Input.GetAxis("Mouse X") * amount` and `-Input.GetAxis("Mouse Y") * amount` to `[-maxAmount, maxAmount]` and interpolates `transform.localPosition` toward `finalPosition + initialPosition` at rate `Time.deltaTime * smoothAmount`, exposing the result in `swayVector`. While right mouse button (`1`) is held, `Laser.LaserRay()` raycasts from `laserStart` and places `laserSprite` at `rayHit.point + (rayHit.normal * 0.01f) + (gunSwayer.swayVector * 1.25f)` oriented via `Quaternion.LookRotation(rayHit.normal)`.
- **Leaning (`Leaning`)**: Holding `KeyCode.Q` triggers a one-shot edge reset (`StopAllCoroutines()`, zeroing `lerpness` and `timeElapsed`, launching `Lerp()`) and interpolates position and rotation toward `PeakLeft` in `LateUpdate()`.
- **Melee & Explosives (`Knife`, `GrenadeLauncher`, `Grenade`)**: `Knife.OnTriggerEnter` deals `damage` to `"Enemy"` colliders for `quickKnife` (resetting `canAttack = true`) or `holdKnife`. `GrenadeLauncher.Throw()` raycasts up to `500f` units from `cam.position` along `cam.forward` ignoring `layerMask` (`~layerMask`) to redirect `forceDirection` from `attackPoint.position` toward `hit.point`. `Grenade.OnCollisionEnter` ignores `"Grenade"` and `"Player"`, increments `collisions`, and immediately calls `Explode()` on `"Enemy"` impact when `explodeOnTouch` is true. `Explode()` spawns `explosion` VFX, queries `Physics.OverlapSphere(transform.position, explosionRange, whatIsEnemies)`, invokes `EnemyAI.TakeDamage(explosionDamage)`, and applies `Rigidbody.AddExplosionForce(explosionForce, transform.position, explosionRange)`.
- **Moving Target & FPS Telemetry (`MovingTarget`, `FPS`)**: `MovingTarget.PositionReached()` tests Euclidean distance in local space against `distanceThreshold` to flip `movingToEnd`; `MoveTarget()` translates by `direction.normalized * Time.deltaTime * moveSpeed * -1f`. `FPS.Update()` averages `(int)(1 divided by Time.unscaledDeltaTime)` over `secondsPerUpdate` and displays `averageFps + 1`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Artifacts

| Configuration File | Purpose |
| :--- | :--- |
| `2D Grace Rush/Packages/manifest.json`, `Bettter Slope+/Packages/manifest.json` (and per-project equivalents) | Unity Package Manager direct dependency declarations (`https://packages.unity.com`) |
| `2D Grace Rush/Packages/packages-lock.json`, `Bettter Slope+/Packages/packages-lock.json` | Deterministic transitive lockfiles with depth and registry vs builtin provenance |
| `2D Grace Rush/ProjectSettings/SceneTemplateSettings.json` (and per-project equivalents) | Scene template cloning vs referencing policy for 22 Unity asset types |
| `Ghostopia 2.0/ProjectSettings/BurstAotSettings_StandaloneWindows.json`, `Vroom Vroom Simulator/ProjectSettings/BurstAotSettings_StandaloneWindows.json` | Standalone Windows Burst ahead-of-time compilation settings (paired with `CommonBurstAotSettings.json`) |
| `FPS Game/.editorconfig`, `Ghostopia/.editorconfig`, `Ghostopia/.vscode/settings.json`, `*.vsconfig` | C# formatting rules, Visual Studio workload requirements, and VS Code workspace settings |
| `.gitattributes`, `.gitignore`, `Combat Test/.idea/.idea.Combat Test/.idea/.gitignore` | Git line-ending, LFS, and Unity or JetBrains Rider ignore rules |

### Error Taxonomy and Observed Edge Cases

Reimplementations targeting behavioral parity must account for nine concrete hazards observed in the source scripts (and decide whether to preserve or harden each):

1. **Unimplemented Input Callbacks (`PlayerInput`)**: Eight of ten `Inputs.IPlayerActions` methods (`OnMove`, `OnLook`, `OnAttack`, `OnInteract`, `OnCrouch`, `OnJump`, `OnPrevious`, `OnNext`) throw `System.NotImplementedException` immediately when invoked; `OnSprint` logs `"outside"` on every phase (`started`, `performed`, `canceled`).
2. **Global Static Perception Flag (`EnemyFOV.isVisible`)**: Because `EnemyAI` reads a static boolean `EnemyFOV.isVisible`, multiple simultaneous enemies in a scene share a single visibility state rather than per-agent line of sight.
3. **Non-Exclusive AI Dispatch (`EnemyAI.Update`)**: Sequential `if` blocks execute both `ChasePlayer()` and `AttackPlayer()` on the same frame whenever `playerInAttackRange && playerVis` is true.
4. **Unchecked `GetComponent<EnemyAI>()` Calls (`Grenade`, `Knife`)**: Both `Grenade.Explode` and `Knife.OnTriggerEnter` call `GetComponent<EnemyAI>().TakeDamage(...)` without null guards; any collider tagged `"Enemy"` or placed on `whatIsEnemies` without an `EnemyAI` component raises `NullReferenceException`.
5. **Inverted Translation Sign (`MovingTarget.MoveTarget`)**: Multiplying `direction.normalized * Time.deltaTime * moveSpeed` by `-1f` moves the target *away* from `destination` unless `moveSpeed` is configured negative in the Inspector (and `Transform.Translate` operates in local space by default).
6. **Mixed Coordinate Space in Laser Offset (`Laser.LaserRay`)**: Adding `gunSwayer.swayVector * 1.25f` (local weapon transform space including `initialPosition`) directly to world-space `rayHit.point` introduces a world-space offset bias.
7. **Tautological Branch & Unfiltered Slope Ray (`PlayerMovement`)**: `Combat Test/Assets/Scripts/PlayerMovement.cs` evaluates `else if (grounded || !grounded)` (always true when not on a slope); `Bettter Slope+/Assets/Scripts/PlayerMovement.cs` casts `OnSlope()` without `whatIsGround` layer filtering and applies `ForceMode.VelocityChange` scaled by `20f` every `FixedUpdate`.
8. **FPS Counter Division & Offset (`FPS`)**: Computing `(int)(1 divided by Time.unscaledDeltaTime)` risks division by zero if `Time.unscaledDeltaTime == 0`, and displaying `+ 1` inflates every reported integer reading by one frame.
9. **Deployment**: Target builds are standalone platform binaries generated via Unity Build Settings per project directory, with explicit Windows Standalone Burst AOT profiles stored in **Ghostopia 2.0** and **Vroom Vroom Simulator**.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Workflow

Each project root is opened independently in **Unity Hub** using the editor version recorded in its `ProjectVersion.txt` file (for example, `2D Grace Rush/ProjectSettings/ProjectVersion.txt`, `FPS Game/ProjectSettings/ProjectVersion.txt`, `Combat Test/ProjectSettings/ProjectVersion.txt`, `Bettter Slope+/ProjectSettings/ProjectVersion.txt`, or `Fire Daps/ProjectSettings/ProjectVersion.txt`). Opening a project resolves UPM dependencies automatically from `https://packages.unity.com` against its lockfile.

```zsh
# Open an individual project in Unity Editor and run Unity Test Framework suites headlessly
Unity -batchmode -quit -projectPath "2D Grace Rush" -runTests -testPlatform EditMode
Unity -batchmode -quit -projectPath "FPS Game" -runTests -testPlatform PlayMode
Unity -batchmode -quit -projectPath "Bettter Slope+" -runTests -testPlatform EditMode
```

### Ordered Clean-Room Reimplementation Steps

1. **Scaffold Project Roots & Packages**: Create isolated Unity project directories matching the two UPM profiles—URP `17.3.0` with Input System `1.17.0` and the 2D package suite for **2D Grace Rush**, and Built-in RP with TextMeshPro `3.0.6` and Unity AI for **Bettter Slope+**, **Combat Test**, and **FPS Game**.
2. **Implement Input & Camera Layers**: Author the `Inputs.IPlayerActions` action map and `PlayerInput` lifecycle wrapper; implement `ThirdPersonCamDone` with cursor locking and `Basic` vs `Combat` camera switching.
3. **Implement Rigidbody Slope Locomotion**: Build `PlayerMovement` with `freezeRotation = true`, downward ground and slope raycasts, `GetSlopeMoveDirection` plane projection, `80f` downward anti-bounce force, velocity clamping (`SpeedControl`), and jump cooldown state (`Jump`, `ResetJump`).
4. **Implement FPS Weapon & Pooling Pipeline**: Build `DecalDestroyer` and `GunSystem` backed by `ObjectPool<DecalDestroyer>` (`maxSize: 30`), then layer `GunSway`, `Laser` (right-click normal-aligned dot), `Leaning` (`KeyCode.Q` coroutine lerp), `Knife` (`OnTriggerEnter`), and `GrenadeLauncher` plus `Grenade` (500 m parallax raycast and `OverlapSphere` explosion force).
5. **Implement NavMesh Enemy AI & FOV Mesh**: Build `EnemyFOV` (`0.15f` visibility polling, `DrawFieldOfView` ray sweep, `FindEdge` binary search) and connect `EnemyAI` (`Patroling`, `SearchWalkPoint`, `ChasePlayer`, `AttackPlayer`, `TakeDamage`).
6. **Add Auxiliary Components & Diagnostics**: Implement `MovingTarget` endpoint oscillation, `FPS` averaged `TextMeshProUGUI` monitor, and scene-level vehicle camera and procedural cable scripts (`CameraFollow`, `CableProceduralCurve`).
7. **Wire Scene Prefabs, Tags, Layers & Verify**: Configure tags (`"Enemy"`, `"Grenade"`, `"Player"`), LayerMasks (`whatIsGround`, `whatIsPlayer`, `whatIsEnemies`), baked NavMesh surfaces, and run Play Mode verification against all input bindings and state transitions.

### Grounded Source Provenance

- **Inspected Documentation & Metadata (2 files)**: `README.md`, `Ghostopia 2.0/Assets/Readme.asset.meta`.
- **Inspected Manifests & Settings (5 files)**: `2D Grace Rush/Packages/manifest.json`, `2D Grace Rush/Packages/packages-lock.json`, `2D Grace Rush/ProjectSettings/SceneTemplateSettings.json`, `Bettter Slope+/Packages/manifest.json`, `Bettter Slope+/Packages/packages-lock.json`.
- **Inspected C# Modules (18 files)**: `2D Grace Rush/Assets/Scripts/PlayerInput.cs`, `2D Grace Rush/Assets/Scripts/PlayerManager.cs`, `Bettter Slope+/Assets/Scripts/MovingTarget.cs`, `Bettter Slope+/Assets/Scripts/NewBehaviourScript.cs`, `Bettter Slope+/Assets/Scripts/PlayerMovement.cs`, `Combat Test/Assets/Scripts/PlayerMovement.cs`, `Combat Test/Assets/Scripts/ThirdPersonCamDone.cs`, `FPS Game/Assets/Scripts/DecalDestroyer.cs`, `FPS Game/Assets/Scripts/EnemyAI.cs`, `FPS Game/Assets/Scripts/EnemyFOV.cs`, `FPS Game/Assets/Scripts/FPS.cs`, `FPS Game/Assets/Scripts/Grenade.cs`, `FPS Game/Assets/Scripts/GrenadeLauncher.cs`, `FPS Game/Assets/Scripts/GunSway.cs`, `FPS Game/Assets/Scripts/GunSystem.cs`, `FPS Game/Assets/Scripts/Knife.cs`, `FPS Game/Assets/Scripts/Laser.cs`, `FPS Game/Assets/Scripts/Leaning.cs`.
- **Additional Indexed Tree Paths**: `.gitattributes`, `.gitignore`, `LICENSE`, `ExportedProject/Assets/Scripts/Assembly-CSharp-firstpass/CableProceduralCurve.cs`, `Fire Daps/Assets/NewBehaviourScript.cs`, `GearSystem-main/Assets/PROMETEO - Car Controller/Scripts/CameraFollow.cs`, `Combat Test/.idea/.idea.Combat Test/.idea/.gitignore`, `FPS Game/.editorconfig`, `Ghostopia/.editorconfig`, `Ghostopia/.vscode/settings.json`, `Ghostopia 2.0/ProjectSettings/BurstAotSettings_StandaloneWindows.json`, `Ghostopia 2.0/ProjectSettings/CommonBurstAotSettings.json`, `Vroom Vroom Simulator/ProjectSettings/BurstAotSettings_StandaloneWindows.json`, `Vroom Vroom Simulator/ProjectSettings/CommonBurstAotSettings.json`, plus per-project `.vsconfig`, `manifest.json`, `packages-lock.json`, `ProjectVersion.txt`, and `SceneTemplateSettings.json` files across all 13 project roots.
- **Verified Symbols**: `PlayerInput` (`OnEnable`, `OnDisable`, `Start`, `OnMove`, `OnLook`, `OnAttack`, `OnInteract`, `OnCrouch`, `OnJump`, `OnPrevious`, `OnNext`, `OnSprint`, `OnClick`), `PlayerManager` (`Start`, `Update`), `MovingTarget` (`Start`, `Update`, `MoveTarget`, `PositionReached`), `NewBehaviourScript` (`Start`, `Update`), `PlayerMovement` (`MovementState`, `Start`, `Update`, `FixedUpdate`, `MyInput`, `StateHandler`, `MovePlayer`, `SpeedControl`, `Jump`, `ResetJump`, `OnSlope`, `GetSlopeMoveDirection`), `ThirdPersonCamDone` (`CameraStyle`, `Start`, `Update`, `SwitchCameraStyle`), `DecalDestroyer` (`OnEnable`, `Pooling`, `SetPool`), `EnemyAI` (`Start`, `Update`, `Patroling`, `SearchWalkPoint`, `ChasePlayer`, `AttackPlayer`, `ResetAttack`, `TakeDamage`, `OnDrawGizmosSelected`), `EnemyFOV` (`Start`, `FindPlayersWithDelay`, `LateUpdate`, `FindVisiblePlayers`, `DrawFieldOfView`, `FindEdge`, `ViewCast`, `DirFromAngle`, `ViewCastInfo`, `EdgeInfo`), `FPS` (`Start`, `Update`), `Grenade` (`Start`, `Update`, `Explode`, `Delay`, `OnCollisionEnter`, `OnDrawGizmosSelected`), `GrenadeLauncher` (`Update`, `Throw`, `ResetThrow`), `GunSway` (`Start`, `Update`), `GunSystem` (`Start`, `Update`, `MyInput`, `Shoot`, `ResetShot`, `Reload`, `ReloadFinished`, `CreateDecal`, `OnGetDecal`, `OnReleaseDecal`, `OnDestroyDecal`), `Knife` (`Start`, `Update`, `OnTriggerEnter`), `Laser` (`Start`, `LateUpdate`, `LaserRay`), and `Leaning` (`LateUpdate`, `Lerp`).