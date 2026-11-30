# coghex/synarchy — Reimplementation Specification

- **Rank**: 31
- **Repository**: `coghex/synarchy`
- **URL**: https://github.com/coghex/synarchy
- **Commit / Snapshot**: `ccf9333132e827fe34027ab1b20ad2ed49ed38e1` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

Synarchy is a 2D sprite engine written in Haskell with Vulkan rendering bindings, bundled with **Ecce Homo**, a colony and survival simulation game driven by Haskell simulation cores and Lua gameplay scripts (`README.md`). The repository spans 37.7 MB of source across 1,677 Haskell files, 583 Python tooling files, 260 Lua scripts, and 19 C sources.

Core capabilities include:
- Multi-mode engine execution: interactive Vulkan desktop rendering, GPU-free headless simulation, offscreen Vulkan rendering, interactive asset and audio preview, batch procedural world JSON dumping, and procedural language reporting (`app/Main.hs`).
- Procedurally generated cylindrical (wraparound) worlds with tectonics, geology, hydrology, discrete fluids, climate, and flora designation (`src/World/Flora/Designation.hs`, `docs/hydrology_pipeline.md`, `docs/discrete_fluid_levels_design.md`).
- Colony simulation: unit pathing with local A* replanning, physiology, layered penetration combat and wound severing, procedural blood decals, directional buildings, crafting work bills, containers, and premade location stamps.
- Live runtime inspection via a line-oriented TCP Lua debug server (default port 8008) and Python behavior probes (`tools/expedition_loop/setup.py`).

**Scope and Non-Goals**: Synarchy targets single-machine execution (primary development on macOS, CI on Linux Ubuntu 26.04) with deterministic local persistence (`docs/persistence_contract.md`). Networked multiplayer replication, cloud backends, and HTTP REST servers are out of scope.

## 2. Tech Stack, Runtime, and Dependencies

The build, execution, and CI validation environments are pinned in `.github/ci/Dockerfile`, `Makefile`, `README.md`, and `tools/requirements-assets.txt`.

| Layer | Component | Version or Constraint | Grounded Purpose |
| :--- | :--- | :--- | :--- |
| Language & Compiler | GHC (`GHC2024` edition) | `9.12.2` | Core engine, game simulation, executable, and test suites |
| Build Tool | Cabal | `3.16.1.0` (`>= 3.16`) | Package resolution, library, binary, and HSpec targets |
| Static Analysis | HLint | `3.10` | Standalone Haskell lint gate (`docs/hlint.md`) |
| Graphics & Shaders | Vulkan SDK, `libvulkan-dev`, `glslang-tools`, GLFW, X11 | Ubuntu `26.04` system packages | Swapchain and offscreen Vulkan pipelines, GLFW windowing |
| Native C FFI | `build-essential`, `libffi-dev`, `libgmp-dev`, `zlib1g-dev`, `stb_truetype` | System toolchain | Font rasterization and Lua debug FFI (`README.md`) |
| Scripting Runtime | Embedded Lua runtime | Bundled via Haskell bridge | Gameplay loop, unit AI, UI layout, and TCP REPL (`scripts/init.lua`) |
| Python Asset & Probe Gate | `python3`, `PyYAML`, `Pillow`, `jsonschema` | `6.0.2`, `11.3.0`, `4.26.0` | Deterministic RGBA8 atlas compilation, frame decoding, probe schema checks |

**Core Haskell Package Dependencies** (verified from `src/UPrelude.hs`, `app/Main.hs`, `app/App/Dump.hs`, `test-headless/Spec.hs`, and `src/Building/Types.hs`):
- `base`, `base-unicode-symbols` (`Prelude.Unicode`), `text`, `bytestring`, `filepath`, `directory`, `random`, `hashable`.
- `unordered-containers` (`Data.HashMap.Strict`, `Data.HashSet`), `containers` (`Data.Map.Strict`, `Data.Sequence`), `vector` (`Data.Vector`, `Data.Vector.Unboxed`).
- `cereal` (`Data.Serialize`) for binary snapshot persistence; `aeson` (`Data.Aeson`) for dump and language JSON reports; `hspec` (`Test.Hspec`) for test suites.
- Custom project prelude `UPrelude` (`src/UPrelude.hs`) replaces standard `Prelude` across all modules, hiding standard `(>>=)` and `(=<<)` while re-exporting Unicode operators, `Text`, fixed-width words, `HashMap`, `Hashable`, `Serialize`, `Bits`, and `FilePath`.

## 3. Architecture, Directory Layout, and Module Structure

Synarchy separates immutable definitions, capability-scoped mutable engine state (`EngineEnv`), dedicated worker threads, and Lua gameplay scripts. Mutation authority is partitioned through narrow capability views (`docs/capability_mutation_authority_design.md`, `docs/engineenv_capability_inventory.md`) including `Engine.Core.Capability.Core`, `Engine.Core.Capability.Audio`, `Engine.Core.Capability.WorldSim`, `Engine.Core.Capability.UnitCombat`, `Engine.Core.Capability.RenderView`, `Engine.Core.Capability.ContentRegistries`, and `Engine.Core.ReadOnlyRef`.

| Subsystem | Grounded File Paths | Key Modules & Responsibilities |
| :--- | :--- | :--- |
| Executable & CLI | `app/Main.hs`, `app/App/Cli.hs`, `app/App/Usage.hs`, `app/App/ResourceRoot.hs`, `app/App/Boot.hs`, `app/App/Exception.hs` | CLI argument parsing (`BootModeSelection`, `CliError`), help output (`FlagSpec`), resource-root validation (`RootDecision`), fatal stream handling (`FatalStream`), shared boot helpers |
| Execution Modes | `app/App/Graphical.hs`, `app/App/Headless.hs`, `app/App/Offscreen.hs`, `app/App/Preview.hs`, `app/App/Dump.hs`, `app/App/LanguageReport.hs` | Six runtime modes: Vulkan desktop, headless worker loop, Vulkan offscreen, interactive asset preview, settled world JSON dump, procedural language JSON report |
| Core Prelude, Math & UI | `src/UPrelude.hs`, `src/Math.hs`, `src/UI.hs` | Project-wide unicode prelude, hex and `Vec4` math utilities, UI facade re-exporting `UI.ShellFocus`, focus, text buffer, manager, and renderer |
| Scripting & Designations | `scripts/init.lua`, `src/Engine/Scripting/Lua/API/Register/Designation.hs`, `src/Engine/Scripting/Lua/API/World/Designation.hs`, `src/World/Flora/Designation.hs` | Top-level Lua lifecycle (`game.init`, `game.update`, mouse and key routing), Haskell-to-Lua designation registration, world and flora designation state |
| Buildings & Containers | `src/Building/Types.hs`, `src/Building/Schema.hs`, `src/Building/Placement.hs`, `src/Building/Reservation.hs`, `src/Building/Knowledge.hs`, `src/Building/Visual.hs`, `src/Building/Render.hs`, `src/Building/HitTest.hs`, `src/Building/Destruction.hs` | Directional 4-facing building schema, cylindrical placement and footprint reservations, container inventory knowledge, seam-aware quad rendering, hit testing, destruction clips |
| Combat & Wounds | `src/Combat/Types.hs`, `src/Combat/Resolution.hs`, `src/Combat/Wounds.hs`, `src/Combat/Thread.hs` | Dedicated combat worker (`CombatLoop`), `Quick` and `Heavy` attack resolution, wound bleeding and severing propagation (`destroyThreshold`, `propagateSevering`) |
| Procedural Blood Decals | `src/Blood/Types.hs`, `src/Blood/Impact.hs`, `src/Blood/Trail.hs`, `src/Blood/Pool.hs`, `src/Blood/Texture.hs`, `src/Blood/Render.hs` | Impact splatter, movement trail, and dwell-vs-travel pool emitters; deterministic splat RGBA generator; bucketed texture pool and per-page decal store |
| Crafting Work Orders | `src/Craft/Bills.hs` | Per-building ordered crafting queues (`CraftBills`, `CraftBill`) supporting count, repeat, and stock-target policies plus priority reordering |
| Config & Game Data | `config/audio_default.yaml`, `config/audio_runtime.yaml`, `config/keybinds.yaml`, `config/keybinds_default.yaml`, `config/notifications.yaml`, `config/pathing.yaml`, `config/save_default.yaml`, `config/video.yaml`, `data/materials/special.yaml` | Versioned defaults, audio mixer tuning, pathing cost weights, video presets, keybinds, autosave policy, and special material definitions |
| Tests & Verification Tools | `test-headless/Spec.hs`, `test-headless/Test/Headless/World/DesignationSeam.hs`, `test-headless/Test/Headless/World/Render/DesignationFaceMap.hs`, `test/Spec.hs`, `tools/expedition_loop/setup.py`, `tools/probe_runner_tests/readme.py`, `tools/requirements-assets.txt`, `tools/README.md`, `tools/playtest/README.md`, `Makefile`, `.github/ci/Dockerfile` | Lane-based headless HSpec tests, graphical build-only HSpec target, deterministic expedition probe setup, pinned Python gates, CI image definition |

## 4. Entry Points and Execution Flow

The Haskell executable starts at `Main` (`app/Main.hs`), while gameplay logic enters the Lua runtime through `scripts/init.lua`.

```haskell
-- High-level boot pipeline in app/Main.hs -> app/App/*.hs
main = do
  args <- getArgs
  case parseCli args of
    ShowHelp            -> printUsage FlagSpec >> exitSuccess
    ParseError cliErr   -> reportCliError cliErr >> exitFailure
    Selected mode opts  -> do
      root <- resolveResourceRoot opts  -- flag > SYNARCHY_ROOT > cwd
      validateDirs root ["scripts", "assets", "data", "config"]
      withTopLevelExceptionHandler FatalStream $ case mode of
        Graphical      -> runGraphical root opts      -- GLFW + Vulkan + workers
        Headless       -> runHeadless root opts       -- No GPU + headlessLoop + TCP 8008
        Offscreen      -> runOffscreen root opts      -- Offscreen Vulkan + mainLoopOffscreen
        Preview kind   -> runPreview root kind opts   -- Discovery + preview audio + Vulkan
        Dump genParams -> runDump root genParams      -- WorldGen + SettleWatch -> JSON stdout
        LanguageReport -> runLanguageReport root opts -- Concept catalogue -> JSON stdout
```

1. **CLI & Help Short-Circuit**: `app/App/Cli.hs` parses flags into `BootModeSelection` or `CliError`. When `--help` or `-h` is given, `app/App/Usage.hs` renders `FlagSpec` tables (including `resourceRootFlag` and `defaultDebugPort` `8008`) and exits with code 0 without touching GPU, audio, or filesystem state.
2. **Resource Root Validation**: `app/App/ResourceRoot.hs` computes `RootDecision` (precedence: `--resource-root` flag, then `SYNARCHY_ROOT`, then `getCurrentDirectory`), canonicalizes via `makeAbsolute`, and confirms the root and its four required resource directories (`scripts`, `assets`, `data`, `config`) exist before launching any engine subsystem.
3. **Engine Initialization & Thread Topology**:
   - **Graphical (`app/App/Graphical.hs`)**: Executes `initializeEngine` inside `EngineM'` (`runEngineM`), creates the GLFW `Window` (`defaultWindowConfig`), initializes Vulkan (`initializeVulkan`), starts `EngineWorkers` (input, world, unit, combat, Lua, and native audio via `startAudioThread` over `toAudioCapability` and `toCoreCapability`), and runs the frame loop.
   - **Headless (`app/App/Headless.hs`)**: Executes `initializeEngineHeadless` with no window or Vulkan context, spawns `startLuaThread`, `startWorldThread`, `startUnitThread`, combat, and null audio sink, runs `headlessLoop`, checks `EngineLifecycle` via `checkStatus`, and accepts Lua commands on the TCP debug port.
   - **Offscreen (`app/App/Offscreen.hs`)**: Boots `initializeEngine` with `initializeVulkanOffscreen` governed by `VideoConfig`, starts `startInputThread` and simulation workers, and runs `mainLoopOffscreen`.
   - **Preview (`app/App/Preview.hs`)**: Discovers previewable assets (`discoverEntries`, `resolveFocusedEntry`, `buildPreviewUnit`, `buildPreviewBuilding`, `loadStructurePack`), launches Vulkan plus `startAudioPreviewThread` (`PreviewAudioConfig`), and exposes `PreviewBrowse` navigation.
   - **Dump (`app/App/Dump.hs`)** and **Language Report (`app/App/LanguageReport.hs`)**: Run deterministic batch generation and emit JSON (`Data.Aeson.encode`) to `stdout`.
4. **Lua Gameplay Entry (`scripts/init.lua`)**: Exposes the `game` table to the Lua thread. `game.init(scriptId)` calls `scripts.init_loader`'s `load()`. Every simulation tick, `game.update(dt)` returns early if `loader.isPreview()` is true; otherwise it lazily resolves pending post-load structure texture handles (`scripts.structures`'s `resolvePending()`) and executes a self-latching one-time registration of wire designation art (`scripts.wire`'s `registerPackArt()`). Mouse (`game.onMouseDown`, `game.onMouseUp`) and keyboard (`game.onKeyDown`, `game.onKeyUp`) events short-circuit in preview mode and otherwise dispatch to `scripts.init_mouse` and `scripts.init_keys`. `game.shutdown()` calls `loader.shutdown()`.

## 5. Core Data Models, Schemas, and State

All persistent gameplay models derive `Generic` and `Serialize` (`Data.Serialize`) for deterministic binary snapshots (`docs/persistence_state_inventory.md`, `docs/current_save_schema_guard.md`), while hot simulation structures use `HashMap`, `HashSet`, `Seq`, and unboxed `Vector` behind `IORef`s.

```haskell
-- Grounded core domain types across src/Building, src/Combat, src/Craft, src/Blood
newtype BuildingId = BuildingId Int
data BuildingActivity = Constructing | Appearing | Built
data AssetSource = AssetCanonical | AssetLegacy
data FacingSet a = FacingSet { ... }      -- 4 CameraFacing variants (src/Building/Schema.hs)
data FacingAssets a = FacingAssets { ... } -- Tagged with AssetSource

data AttackMode = Quick | Heavy           -- src/Combat/Types.hs
data CombatCommand = ...                  -- Queued into CombatLoop (src/Combat/Thread.hs)
data CombatEvent = CombatEvent { ... }    -- Appended to Seq CombatEvent log

newtype BillId = BillId Int               -- src/Craft/Bills.hs
data BillMode = FixedCount | RepeatForever | UntilStock
data ReorderDirection = MoveUp | MoveDown

data FootprintBucket  = FootprintSmall | FootprintMedium | FootprintLarge
data AnisotropyBucket = AnisotropyNone | AnisotropyLow | AnisotropyHigh
data EdgeBucket       = EdgeSmooth | EdgeModerate | EdgeRough
data OngoingMode      = ModeTravel | ModeDwell  -- src/Blood/Pool.hs
```

### Entity and State Inventory

- **CLI & Execution State (`app/App/Cli.hs`, `app/App/Boot.hs`, `app/App/Dump.hs`, `app/App/ResourceRoot.hs`, `app/App/Usage.hs`)**:
  - `BootModeSelection`, `CliError`, `PreviewCategoryKind`, `RootDecision`, `FatalStream = FatalToStdout | FatalToStderr`, `FlagSpec`.
  - `DumpGenParams`, `DumpLayers`, `ChunkRegion`, `SettleWatch`, `SettleWaitResult` govern batch world generation, region clipping, and `MVar`-backed settlement synchronization.
- **Building, Placement & Knowledge State (`src/Building/Types.hs`, `src/Building/Schema.hs`, `src/Building/Placement.hs`, `src/Building/Knowledge.hs`, `src/Building/Visual.hs`)**:
  - `BuildingDef` holds immutable building definitions (`BuildingRole`, `BuildingVisualClass`, directional `FacingAssets`, `BuildingAnimation`, `DestructionClip`, gameplay tags via `Gameplay.Tags.Index`).
  - `BuildingInstance` tracks placed world buildings keyed by `BuildingId` with `BuildingActivity`, active `BuildingGhost` previews, `DestructionEffect` animations, and `FootprintReservation` tile locks inside `BuildingManager`.
  - `PlacementResult` and `RemoteCheck` represent validation outcomes against `WorldTileData`, `LoadedChunk`, `FootprintReservation`, and `LocationInstances`.
  - `ContainerKnowledge` (newtype) maps container `BuildingId`s to `ContainerRecord` snapshots (`ContainerKnowledgeState`, `SeedTrigger`), caching item weight (`itemTotalWeight`) across `ItemInstance` and `ItemManager` state.
  - `BuildingVisual`, `BuildingQuadRect`, and `BuildingSeamView` represent camera-facing sprite rectangles projected across cylindrical world seams.
- **Blood Decal & Texture Pool State (`src/Blood/Types.hs`, `src/Blood/Impact.hs`, `src/Blood/Trail.hs`, `src/Blood/Pool.hs`, `src/Blood/Texture.hs`, `src/Blood/Render.hs`)**:
  - Visual attributes discretize into `BloodStyle`, `SeverityBucket`, `FootprintBucket`, `AnisotropyBucket`, and `EdgeBucket`, forming a hashable `BloodTextureDescriptor` mapped to `BloodTextureId` inside `BloodTexturePool` (with queued `BloodTextureRequest` generation producing `BloodTextureImage` from procedural `Splat` lists).
  - Placed decals use `BloodDecalId`, `BloodDecal`, and `BloodDecalSpec` stored in `BloodDecals` and `BloodStore`, indexed by `WorldPageId` and `UnitId`, and converted into `BloodRenderRecord` draw inputs.
  - Emitters hold threshold configs and output records: `ImpactBlood`, `TrailThresholds`, `TrailMarkOut`, `TrailBlood`, `PoolThresholds`, `OngoingMode`, `PoolLayerOut`, `PoolBlood`.
- **Crafting Bills State (`src/Craft/Bills.hs`)**:
  - `CraftBills` stores ordered `CraftBill` entries keyed by `BillId` and associated with workstation `BuildingId` and optional worker `UnitId`, constrained by `BillMode` (`FixedCount`, `RepeatForever`, `UntilStock`).

### Runtime Configuration Schemas

```yaml
# config/audio_runtime.yaml (schema_version: 1) & config/pathing.yaml key bounds
audio_runtime:
  mix:       { sample_rate_hz: 48000, render_chunk_frames: 256, target_fill_frames: 1024,
               ring_capacity_frames: 4096, max_voices: 128, command_batch_limit: 256,
               worker_idle_wait_us: 1000 }
  transport: { event_capacity: 2048, control_backlog_warn: 64 }
  device:    { period_frames: 256, periods: 2, retry_initial_ms: 1000, retry_max_ms: 30000 }
  smoothing: { bus_gain_ms: 20.0, instance_gain_ms: 10.0, pause_out_ms: 5.0, pause_in_ms: 10.0 }
  spatial:   { close_range_scale: 0.85, far_range_scale: 1.50, close_gain_db: 1.5, far_gain_db: -2.0 }
  limiter:   { knee: 0.95 }
  assets:    { max_encoded_mib: 16, max_asset_seconds: 15.0, max_total_seconds: 120.0, max_decoded_mib: 64 }
  player_curve: { exponent: 2.0 }
  telemetry: { publish_hz: 10, underruns_per_minute_warn: 3, service_budget_fraction_warn: 0.50, rate_limit_seconds: 10 }

# config/pathing.yaml defaults (all optional, finite non-negative)
climb_factor: 10.0          # +1 z vertical cliff cost
ramp_factor: 0.5            # +1 z walkable ramp cost
fall_factor: 5.0            # exponential base: fall_factor ** drop
fall_trigger_drop: 2        # min drop z (floored at 1) triggering fall cost
river_penalty: 8.0          # wading 1 river tile (ocean and lava impassable)
lake_penalty: 12.0          # wading 1 lake tile
replan_cost_threshold: 5.0  # greedy cost triggering local A*
material_replan_margin: 0.25 # soft-ground move_cost >= 1.0 + margin triggers local A*
uphill_speed_penalty: 0.5   # max 0.9; downhill_speed_bonus: 0.1 (max 0.5)
```

Additional tracked YAML schemas:
- `config/video.yaml`: `brightness: 100`, `frame_limit: 60`, `msaa: 1`, `pixel_snap: false`, `resolution: { width: 1920, height: 1080 }`, `texture_filter: nearest`, `ui_scale: 1.0`, `vsync: true`, `window_mode: windowed`.
- `config/audio_default.yaml`: `audio: { master_volume: 100, world_volume: 100, ui_volume: 100 }`.
- `config/save_default.yaml`: `save: { enabled: false, interval_minutes: 10, rotation_depth: 3 }`.
- `config/keybinds_default.yaml` and `config/keybinds.yaml`: `moveUp: [Up, W]`, `moveDown: [Down, S]`, `moveLeft: [Left, A]`, `moveRight: [Right, D]`, `rotateCCW: [Q]`, `rotateCW: [E]`, `resetZTracking: [Home]`, `toggleEventLog: [L]`, plus hardcoded non-editable `escape: [Escape]` and `openShell: [Grave]`.
- `config/notifications.yaml`: `categories: {}`.

**Key State Invariants**:
1. Cylindrical world wraparound: all horizontal tile coordinates must pass through `canonicalTile` or `canonicalTileFrame` before chunk indexing (`globalToChunk`, `columnIndex`), reservation checks, or hit testing.
2. Save consistency: no simulation worker may mutate state while a save snapshot holds the `Engine.Save.Barrier`.
3. Pathing agreement: greedy movement and local A* read the exact same validated `config/pathing.yaml` weights and finite step-cost clamps.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Synarchy exposes a multi-mode CLI, a raw TCP Lua debug protocol, a Lua-to-Haskell scripting bridge, batch JSON output streams, and a Python probe driver. There is no HTTP or RPC server.

### CLI Interface (`app/Main.hs`, `app/App/Cli.hs`, `app/App/Usage.hs`, `app/App/ResourceRoot.hs`)

| Flag or Env Var | Value Format | Applicable Modes | Behavior |
| :--- | :--- | :--- | :--- |
| `--help`, `-h` | None | All (exits immediately) | Prints `FlagSpec` catalog and modes; exits `0` without engine init |
| `--headless` | None | Headless | Boots simulation workers and TCP console with no window or GPU (`app/App/Headless.hs`) |
| `--dump` | None | Dump | Runs world generation to settle and emits JSON layers to `stdout` (`app/App/Dump.hs`) |
| `--port` | Integer TCP port | Graphical, Headless | Overrides debug console bind port (`defaultDebugPort = 8008`) |
| `--resource-root` | Directory path | All | Sets runtime resource root; takes precedence over `SYNARCHY_ROOT` |
| `SYNARCHY_ROOT` | Directory path (env) | All | Fallback resource root when `--resource-root` is omitted |
| `ENGINE_DEBUG` | Comma-separated categories (env) | All | Enables verbose subsystem logging (for example, `Vulkan,Graphics`) |

Additional boot selections implemented in `app/App/Offscreen.hs`, `app/App/Preview.hs`, and `app/App/LanguageReport.hs` dispatch offscreen Vulkan rendering, interactive `PreviewCategoryKind` asset browsing, and procedural language reporting.

### TCP Debug Console Protocol (`README.md`, `docs/headless_console.md`)

- **Transport & Framing**: Plain TCP server bound to `localhost` on port `8008` (or `--port`). Each request is a single newline-terminated (`\n`) Lua line; multi-statement commands join statements with `;`. The server executes the chunk in the engine's live Lua state and writes the return value back over the socket.
- **Exposed Lua Namespaces**:
  - `world`: `init(name, seed, size, ...)`, `show(name)`, `getTerrainAt`, `getFluidAt`, `getSurfaceAt`, `getChunkInfo`, `getAreaFluid`, `getRivers`, `getInitProgress`.
  - `camera`: `goToTile(x, y)`, `getPosition()`.
  - `engine`: `quit()`.
  - Designation & Tag APIs: Haskell registers designation bindings via `src/Engine/Scripting/Lua/API/Register/Designation.hs` and `src/Engine/Scripting/Lua/API/World/Designation.hs`, alongside gameplay tag queries (`docs/gameplay_tags_lua.md`, `docs/lua_api_contract.md`).

### Lua Host Callbacks (`scripts/init.lua`)

| Callback | Parameters | Runtime Contract |
| :--- | :--- | :--- |
| `game.init` | `scriptId` | Initializes game registries and script modules via `scripts.init_loader` |
| `game.update` | `dt` | Skipped in preview mode; resolves deferred post-load structure textures and registers wire pack art once |
| `game.onMouseDown` | `button, x, y` | Skipped in preview mode; forwards pointer press to `scripts.init_mouse` |
| `game.onMouseUp` | `button, x, y, downRoute` | Skipped in preview mode; completes click routing using press route token |
| `game.onKeyDown`, `game.onKeyUp` | `key` | Skipped in preview mode; forwards key state transitions to `scripts.init_keys` |
| `game.shutdown` | None | Executes clean Lua teardown via `scripts.init_loader` |

### Batch JSON & Probe Interfaces

- **World Dump (`app/App/Dump.hs`)** and **Language Report (`app/App/LanguageReport.hs`)**: Emit machine-readable JSON (`Data.Aeson`) to `stdout` and diagnostics to `stderr`. Exit code `0` on success, non-zero (`exitFailure` or `exitWith`) on error.
- **Python Headless Probes (`tools/expedition_loop/setup.py`)**: Connect to the headless TCP console via `probelib` (`send`, `send_json`, `poll_until`), driving deterministic world setup, polling engine state, and asserting invariants (`Checks`, `ExpeditionState`, `StageAbort`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Pathing Cost, Dual-Trigger Local A*, and Slope Speed (`config/pathing.yaml`)

Both the greedy step evaluator and the local A* planner compute identical per-step transition costs so route selection and execution never diverge.

```text
function step_cost(from_tile, to_tile, cfg):
  if to_tile.fluid in {OCEAN, LAVA}:
    return IMPASSABLE
  base = horizontal_distance(from_tile, to_tile)
  dz = to_tile.z - from_tile.z
  if dz > 0:
    elev = (dz * cfg.ramp_factor) if is_walkable_ramp(from_tile, to_tile)
           else (dz * cfg.climb_factor)
  else if (-dz) >= cfg.fall_trigger_drop:
    elev = clamp_finite(cfg.fall_factor ** (-dz))
  else:
    elev = 0.0
  fluid = cfg.river_penalty if to_tile.fluid == RIVER
          else (cfg.lake_penalty if to_tile.fluid == LAKE else 0.0)
  return clamp_finite(base + elev + fluid + to_tile.material_move_cost)

function greedy_move_needs_replan(step_c, to_tile, cfg):
  soft_ground = to_tile.material_move_cost >= (1.0 + cfg.material_replan_margin)
  return (step_c > cfg.replan_cost_threshold) or soft_ground
```

- When `greedy_move_needs_replan` fires, the mover runs a bounded local A* search. A* routes around soft materials (such as sand `1.5` or mud `1.8`) only if a firmer detour has strictly lower total cost; otherwise the unit advances and re-evaluates as closer horizons open.
- **Slope Speed Modulation**: Moving straight uphill along a ramp fall line multiplies speed by `1.0 - uphill_speed_penalty` (default `0.5`, hard-capped at `0.9` so speed never drops below 10%); diagonal traverses apply a proportionally reduced penalty. Straight downhill multiplies speed by `1.0 + downhill_speed_bonus` (default `0.1`, hard-capped at `0.5`).

### 2. Multi-Threaded Simulation & Save Barrier (`src/Combat/Thread.hs`, `docs/persistence_contract.md`)

Worker threads (world, unit, combat, Lua, input, audio) operate concurrently over capability-scoped `IORef`s and lock-free `Engine.Core.Queue` command queues. Consistency during binary persistence is enforced by `Engine.Save.Barrier`:

```text
function combat_worker_tick(loop, world_cap, unit_cap, save_barrier):
  if saveInProgress(save_barrier):
    acknowledgeCurrent(save_barrier, SaveOwnerCombat)
    return   -- thread yields until serializer releases barrier
  ownerGated(save_barrier, SaveOwnerCombat):
    for cmd in drain_queue(loop.command_queue):
      event = resolveAttack(cmd, world_cap, unit_cap, loop.rng)
      atomic_append(loop.event_log, event)
      emit_impact_blood(event, world_cap)    -- src/Blood/Impact.hs
    tickAllWounds(world_cap, unit_cap)       -- Combat.Wounds.Tick + Bleed + Sever
```

### 3. Combat Wounds and Procedural Blood Decal Pipeline (`src/Combat/Resolution.hs`, `src/Combat/Wounds.hs`, `src/Blood/Types.hs`, `src/Blood/Texture.hs`)

1. `resolveAttack` evaluates `Quick` vs `Heavy` `AttackMode` hits, computes layered penetration and tissue damage, degrades weapon and armor condition, and appends `CombatEvent` entries atomically.
2. `tickAllWounds` advances active wound bleeding (`Combat.Wounds.Bleed`) and limb damage; once a body part exceeds `destroyThreshold`, `propagateSevering` cascades structural destruction (`Combat.Wounds.Sever`).
3. Three independent blood emitters transform wound events into `BloodDecalSpec` placements:
   - `Blood.Impact` (`ImpactBlood`) computes directional splatter scaled against `destroyThreshold`.
   - `Blood.Trail` (`TrailBlood`) inspects unit `TrailState` against `TrailThresholds`, computing `trailSeverityBucket`, `trailOpacity`, and `trailModerateVolume` to output `TrailMarkOut`.
   - `Blood.Pool` (`PoolBlood`) switches between `ModeTravel` and `ModeDwell` (`OngoingMode`) using `PoolThresholds`, layering `PoolLayerOut` marks beneath stationary bleeding units.
4. `Blood.Texture` hashes each discretized `BloodTextureDescriptor` (`BloodStyle`, `SeverityBucket`, `FootprintBucket`, `AnisotropyBucket`, `EdgeBucket`) to seed `mkStdGen`, rasterizes procedural `Splat` ellipses into a `BloodTextureImage`, and caches the resulting `BloodTextureId` in `BloodTexturePool`. `BloodStore` indexes active `BloodDecal`s by `WorldPageId`, and `Blood.Render` emits `BloodRenderRecord`s.

### 4. Directional Buildings, Cylindrical Placement, and Crafting Bills (`src/Building/Placement.hs`, `src/Building/Visual.hs`, `src/Building/Render.hs`, `src/Craft/Bills.hs`)

- **Placement & Reservation**: Every candidate footprint wraps through `canonicalTileFrame` and `canonicalTile`, verifies chunk occupancy (`lookupChunk`, `columnIndex`, `tileAvailable`), checks overlapping `FootprintReservation` entries (`src/Building/Reservation.hs`), and checks separation from premade locations (`placedLocationBounds`, `nearestLocationDistance`), returning `PlacementResult` (or `RemoteCheck` for distant validation).
- **Directional Projection & Hit Testing**: `Building.Visual` selects the active `FacingAssets` slot for the current `CameraFacing` (respecting `AssetCanonical` vs `AssetLegacy` priority), calculates `BuildingQuadRect` and `BuildingSeamView` offsets using `spriteAnchorOffset`, and feeds `Building.Render` to emit `SortableQuad`s depth-sorted by `viewDepth` with `setQuadSolarPage`. `Building.HitTest` rejects clicks on degenerate viewports (`windowDegenerate`) and projects cursor coordinates against the exact same visual rectangles.
- **Crafting Bills (`src/Craft/Bills.hs`)**: Each workstation maintains an ordered list of `CraftBill`s. Workers claim the highest-priority eligible bill matching its `BillMode`: `FixedCount` decrements until zero, `RepeatForever` never expires, and `UntilStock` activates only when colony inventory falls below the target threshold. Players mutate queue priority deterministically via `ReorderDirection` (`MoveUp` or `MoveDown`).

### 5. Real-Time Audio Mixing (`config/audio_runtime.yaml`, `app/App/Boot.hs`, `docs/audio_runtime.md`)

The audio thread (`startAudioThread` or `startAudioPreviewThread`) mixes up to `128` simultaneous voices at `48000` Hz in `256`-frame chunks, maintaining a `1024`-frame target fill inside a `4096`-frame ring buffer (device output configured as `2` periods of `256` frames) while draining up to `256` commands per batch from a `2048`-slot transport queue. Volume controls follow a quadratic perceptual curve (`exponent: 2.0`), gain changes smooth over `20.0` ms (bus), `10.0` ms (instance), `5.0` ms (pause out), and `10.0` ms (pause in), spatial voices scale between `0.85` (`+1.5` dB) and `1.50` (`-2.0` dB), and output peaks pass through a soft limiter with knee `0.95`. Asset decoding enforces hard caps (`16` MiB encoded, `15.0` s per clip, `120.0` s total duration, `64` MiB decoded pool). On device loss, reconnect retries back off from `1000` ms to `30000` ms. Telemetry publishes at `10` Hz and emits rate-limited (`10` s) warnings above `64` queued control events, `3` underruns per minute, or `0.50` service budget utilization.

### 6. World Dump Settlement & Deterministic Expedition Setup (`app/App/Dump.hs`, `tools/expedition_loop/setup.py`)

- `App.Dump` starts world generation with `DumpGenParams`, polls a `SettleWatch` (`MVar` plus `threadDelay`) until `SettleWaitResult` signals terrain and fluid stabilization, and serializes requested `DumpLayers` and `oreMaterialIds` over `ChunkRegion` to JSON.
- `tools/expedition_loop/setup.py` selects ruin and colony sites via a total order over the world's deterministic placement list (function of seed alone), enables the portal standard roster switch prior to creating the portal so spawned party members receive definition base mean stats instead of random rolls, and delegates party spawning and loot population exclusively to the portal sequencer and `ruin_common` rolls.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Resolution and Migration

| Config Domain | Tracked Default or Template | Runtime Override & Fallback Contract |
| :--- | :--- | :--- |
| Keybinds | `config/keybinds_default.yaml` | Local UI-saved file overrides default; legacy `config/keybinds.yaml` acts only as a one-time upgrade source when local file is absent (`README.md`) |
| Video | `config/video.yaml` | Local UI-saved file overrides template; legacy `config/video.yaml` is never read or written after local file creation |
| Notifications | `config/notifications.yaml` | Materialized from notification category defaults on fresh checkout; legacy file serves one-time migration only |
| Audio | `config/audio_default.yaml`, `config/audio_runtime.yaml` | User mix defaults at 100%; engine mixer governed by schema version 1 runtime limits |
| Autosave | `config/save_default.yaml` | Disabled (`enabled: false`) in development to avoid save clutter; production flips one default without clobbering local opt-out |
| Pathing | `config/pathing.yaml` | Entirely optional; missing or malformed YAML falls back to built-in defaults |

### Error Taxonomy and Edge Cases

- **Resource Root Failure (`app/App/ResourceRoot.hs`)**: Nonexistent root or any missing subdirectory among `scripts`, `assets`, `data`, `config` terminates startup immediately with an error naming the resolved root and every missing directory.
- **CLI & Fatal Exceptions (`app/App/Cli.hs`, `app/App/Exception.hs`, `app/App/Boot.hs`)**: `CliError` exits non-zero with flag diagnostics; `EngineException` (`ExceptionType`) formats via `displayException` to `FatalToStdout` or `FatalToStderr`, flushes logging via `shutdownLogger`, and exits via `exitFailure`. `ExitCode` propagates unaltered.
- **Numeric Sanitization (`config/pathing.yaml`)**: Every pathing scalar must be finite and non-negative. Overflowing scalars (such as `1e999`) or NaN values replace only the offending key with its built-in default, leaving sibling keys intact. `fall_trigger_drop` clamps to `>= 1`; `uphill_speed_penalty` clamps to `<= 0.9`; `downhill_speed_bonus` clamps to `<= 0.5`; runtime `fall_factor ** drop` clamps finite.
- **Headless CI vs Graphical Tests (`test/Spec.hs`)**: `test/Spec.hs` invokes `GLFW.init` and opens a window prior to `hspec`, crashing when no display exists. Automated CI gates compile `test/Spec.hs` without running it; full headless verification runs `test-headless/Spec.hs` inside isolated resource roots (`withIsolatedResourceRoot`).
- **Mandatory Python Validators (`tools/requirements-assets.txt`, `.github/ci/Dockerfile`)**: Missing `PyYAML`, `Pillow`, or `jsonschema` must fail loudly with a non-zero exit rather than silently skipping checks. Compiled RGBA8 atlases require pinned `Pillow==11.3.0` for byte-identical outputs, whereas validation hashes canonical decoded RGBA8 pixel buffers.
- **macOS Stdout Noise (`README.md`)**: Native macOS frameworks emit unavoidable stdout messages that cannot be suppressed via shell redirection; automated parsers targeting macOS must isolate structured outputs or use `--headless` and TCP queries.

### Containerized CI & Packaging (`.github/ci/Dockerfile`)

The CI image builds on `ubuntu:26.04` (`en_US.UTF-8`), baking GHC `9.12.2`, Cabal `3.16.1.0`, a pre-updated Hackage index, HLint `3.10` (SHA-256 verified), Vulkan and X11 headers, and the exact Python pins from `tools/requirements-assets.txt` installed via a global site `.pth` file so subprocesses that clear `PYTHONPATH` still import them. Toolchain paths use `HOME`-independent prefixes (`GHCUP_INSTALL_BASE_PREFIX`, `CABAL_DIR`) to survive container runner `HOME` remapping. Image tags are content-addressed from the first 16 hex characters of the SHA-256 digest of `.github/ci/Dockerfile` paired with the CI image workflow, guaranteeing immutability without manual version bumps.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
# Build library and executable (excludes test suites)
cabal build synarchy
cabal build all

# Inspect CLI flags and boot modes without initializing GPU or engine
cabal run synarchy -- --help

# Run desktop game (optional subsystem debug output)
ENGINE_DEBUG=Vulkan,Graphics cabal run synarchy

# Run headless server on custom port and query live Lua console
cabal run synarchy -- --headless --port 9008 --resource-root checkout_dir
printf 'return 2 + 2\n' | nc -w 2 localhost 9008

# Run batch world dump, headless HSpec suite, local CI gate, and Python toolchain install
cabal run synarchy -- --dump
cabal test synarchy-test-headless
make ci
python3 -m pip install --user -r tools/requirements-assets.txt
```

### Ordered Reimplementation Sequence

1. **Core Foundation & Prelude**: Implement `src/UPrelude.hs`, `src/Math.hs`, the `EngineM'` monad, `EngineEnv`, lock-free `Engine.Core.Queue`, `Engine.Core.Log`, capability views (`Core`, `Audio`, `WorldSim`, `UnitCombat`, `RenderView`, `ContentRegistries`, `ReadOnlyRef`), and `Engine.Save.Barrier`.
2. **CLI & Multi-Mode Bootstrap**: Implement `app/App/Cli.hs`, `app/App/Usage.hs`, `app/App/ResourceRoot.hs`, `app/App/Exception.hs`, `app/App/Boot.hs`, and `app/Main.hs` with strict startup validation of the four resource directories.
3. **Config Loaders**: Implement resilient YAML parsing and fallback migration for `config/pathing.yaml`, `config/audio_runtime.yaml`, `config/audio_default.yaml`, `config/video.yaml`, `config/keybinds_default.yaml`, `config/save_default.yaml`, and `config/notifications.yaml`.
4. **Cylindrical World & Batch Generators**: Build chunked wraparound world coordinates (`canonicalTile`, `canonicalTileFrame`), geology, hydrology, discrete fluids, flora designation (`src/World/Flora/Designation.hs`), `app/App/Dump.hs`, and `app/App/LanguageReport.hs`.
5. **Gameplay Subsystems**: Implement directional buildings (`src/Building/Schema.hs`, `src/Building/Types.hs`, `src/Building/Placement.hs`, `src/Building/Reservation.hs`, `src/Building/Knowledge.hs`, `src/Building/Visual.hs`, `src/Building/Render.hs`, `src/Building/HitTest.hs`, `src/Building/Destruction.hs`), crafting queues (`src/Craft/Bills.hs`), threaded combat and wounds (`src/Combat/Types.hs`, `src/Combat/Resolution.hs`, `src/Combat/Wounds.hs`, `src/Combat/Thread.hs`), and procedural blood decals (`src/Blood/Types.hs`, `src/Blood/Texture.hs`, `src/Blood/Impact.hs`, `src/Blood/Trail.hs`, `src/Blood/Pool.hs`, `src/Blood/Render.hs`).
6. **Lua Scripting, UI & TCP Debug Server**: Implement the Lua thread, TCP port `8008` REPL, `scripts/init.lua` lifecycle hooks, designation Lua bindings (`src/Engine/Scripting/Lua/API/Register/Designation.hs`, `src/Engine/Scripting/Lua/API/World/Designation.hs`), and `src/UI.hs`.
7. **Vulkan Rendering & 48 kHz Audio**: Implement `app/App/Graphical.hs`, `app/App/Offscreen.hs`, `app/App/Preview.hs`, Vulkan swapchain and offscreen render passes, and the ring-buffered native audio mixer matching `config/audio_runtime.yaml`.
8. **Verification Harness**: Port the lane-based headless HSpec harness (`test-headless/Spec.hs`, `test-headless/Test/Headless/World/DesignationSeam.hs`, `test-headless/Test/Headless/World/Render/DesignationFaceMap.hs`), the graphical build gate (`test/Spec.hs`), and deterministic Python probes (`tools/expedition_loop/setup.py`, `tools/probe_runner_tests/readme.py`).

### Grounded Source Provenance

- **Entry Points & Application Modes**: `app/Main.hs`, `app/App/Boot.hs`, `app/App/Cli.hs`, `app/App/Dump.hs`, `app/App/Exception.hs`, `app/App/Graphical.hs`, `app/App/Headless.hs`, `app/App/LanguageReport.hs`, `app/App/Offscreen.hs`, `app/App/Preview.hs`, `app/App/ResourceRoot.hs`, `app/App/Usage.hs`, `scripts/init.lua` (`Main`, `App.Boot`, `FatalStream`, `App.Cli`, `BootModeSelection`, `CliError`, `DumpLayers`, `ChunkRegion`, `PreviewCategoryKind`, `App.Dump`, `DumpGenParams`, `SettleWatch`, `SettleWaitResult`, `App.ResourceRoot`, `RootDecision`, `App.Usage`, `FlagSpec`, `game.init`, `game.update`, `game.onMouseDown`, `game.onMouseUp`, `game.onKeyDown`, `game.onKeyUp`, `game.shutdown`).
- **Core Library & Simulation Modules**: `src/UPrelude.hs`, `src/Math.hs`, `src/UI.hs`, `src/World/Flora/Designation.hs`, `src/Engine/Scripting/Lua/API/Register/Designation.hs`, `src/Engine/Scripting/Lua/API/World/Designation.hs`, `src/Blood/Types.hs`, `src/Blood/Impact.hs`, `src/Blood/Trail.hs`, `src/Blood/Pool.hs`, `src/Blood/Texture.hs`, `src/Blood/Render.hs`, `src/Building/Types.hs`, `src/Building/Schema.hs`, `src/Building/Placement.hs`, `src/Building/Reservation.hs`, `src/Building/Knowledge.hs`, `src/Building/Visual.hs`, `src/Building/Render.hs`, `src/Building/HitTest.hs`, `src/Building/Destruction.hs`, `src/Combat/Types.hs`, `src/Combat/Resolution.hs`, `src/Combat/Wounds.hs`, `src/Combat/Thread.hs`, `src/Craft/Bills.hs` (`UPrelude`, `Math`, `UI`, `UI.ShellFocus`, `BloodStyle`, `SeverityBucket`, `FootprintBucket`, `AnisotropyBucket`, `EdgeBucket`, `BloodTextureId`, `BloodTextureDescriptor`, `BloodTextureRequest`, `BloodTexturePool`, `BloodDecalId`, `BloodDecal`, `BloodDecalSpec`, `BloodDecals`, `BloodStore`, `ImpactBlood`, `PoolThresholds`, `OngoingMode`, `PoolLayerOut`, `PoolBlood`, `BloodRenderRecord`, `BloodTextureImage`, `Splat`, `TrailThresholds`, `TrailMarkOut`, `TrailBlood`, `FacingSet`, `AssetSource`, `FacingAssets`, `BuildingRole`, `BuildingVisualClass`, `BuildingAnimation`, `BuildingId`, `BuildingActivity`, `BuildingDef`, `BuildingInstance`, `BuildingGhost`, `DestructionClip`, `DestructionEffect`, `FootprintReservation`, `BuildingManager`, `PlacementResult`, `RemoteCheck`, `ContainerRecord`, `ContainerKnowledge`, `ContainerKnowledgeState`, `SeedTrigger`, `BuildingVisual`, `BuildingQuadRect`, `BuildingSeamView`, `AttackMode`, `CombatCommand`, `CombatEvent`, `CombatLoop`, `BillId`, `BillMode`, `CraftBill`, `CraftBills`, `ReorderDirection`).
- **Configuration, Data, Tooling, Tests, and Design Docs**: `README.md`, `Makefile`, `.github/ci/Dockerfile`, `tools/requirements-assets.txt`, `tools/expedition_loop/setup.py`, `tools/probe_runner_tests/readme.py`, `tools/README.md`, `tools/playtest/README.md`, `config/audio_default.yaml`, `config/audio_runtime.yaml`, `config/keybinds.yaml`, `config/keybinds_default.yaml`, `config/notifications.yaml`, `config/pathing.yaml`, `config/save_default.yaml`, `config/video.yaml`, `data/materials/special.yaml`, `test-headless/Spec.hs`, `test-headless/Test/Headless/World/DesignationSeam.hs`, `test-headless/Test/Headless/World/Render/DesignationFaceMap.hs`, `test/Spec.hs`, `docs/audio_runtime.md`, `docs/capability_mutation_authority_design.md`, `docs/current_save_schema_guard.md`, `docs/discrete_fluid_levels_design.md`, `docs/engineenv_capability_inventory.md`, `docs/gameplay_tags_lua.md`, `docs/headless_console.md`, `docs/hlint.md`, `docs/hydrology_pipeline.md`, `docs/lua_api_contract.md`, `docs/persistence_contract.md`, `docs/persistence_state_inventory.md`.