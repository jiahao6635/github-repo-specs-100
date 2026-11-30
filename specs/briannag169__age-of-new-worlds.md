# briannag169/age-of-new-worlds — Reimplementation Specification

- **Rank**: 44
- **Repository**: `briannag169/age-of-new-worlds`
- **URL**: https://github.com/briannag169/age-of-new-worlds
- **Commit / Snapshot**: `b3eb02c4cde14b7bb1ab6e9d42b1675b562f6dac` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Age of New Worlds (`briannag169/age-of-new-worlds`) is a cross-platform, turn-based 4X hex strategy game combining a production Flutter and Flame client, a shared deterministic Dart gameplay rules and AI library, a Serverpod multiplayer backend backed by PostgreSQL, and an incremental Rust engine migration powering an experimental Godot 3D client (`README.md`).

Core capabilities include:
- **Multi-platform gameplay client**: Offline play, AI matches, online multiplayer, 6-language localization (English source plus Polish, German, Spanish, Dutch, and French), accessibility text scaling, desktop window-mode management, audio looping, and runtime FPS and zoom diagnostics (`lib/app/app.dart`, `lib/app/display_bootstrap.dart`).
- **In-app authoring tools**: Map editor picker (`lib/editor/editor_map_picker_screen.dart`) and an interactive sprite atlas frame crop, scale, offset, and animation timing editor (`lib/developer/assets_editor_screen.dart`).
- **Event-sourced multiplayer backend**: Account authentication, match lobby lifecycle, seat management, idempotent command event logging, and periodic JSON snapshots (`server/migrations/20260611224644318-clean-serverpod-auth/definition.sql`).
- **Strict architecture governance**: Automated complexity budgets, library-level aggregation, and Git ratchet enforcement across Dart and Rust (`docs/architecture-budgets.md`, `engine/quality/architecture_policy.json`).

**Explicit scope and non-goals**: The Dart rules package (`packages/aonw_core/README.md`) remains the authoritative production rules engine until Rust migration gates complete (`docs/adr/0008-rust-engine-ownership-and-strangler-migration.md`, `docs/adr/0009-dart-feature-freeze-and-parallel-successor-clients.md`). Cross-client verification validates normalized Flutter and Godot map semantics; pixel-identical visual golden parity between clients is explicitly out of scope (`README.md`).

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 5,136 files totaling 24,295,779 programming code bytes. Primary languages by volume are Dart (3,652 files; 20,911,077 bytes), Rust (320 files; 2,198,316 bytes), and GDScript (416,069 bytes), supplemented by Bash (29), SQL (18), Swift (11), C (9), C++ (8), Python (8), CMake (6), HTML (5), Kotlin (4), Dockerfile (1), JavaScript (1), and Make (1).

| Layer | Technology and Runtime | Grounded Manifests and Usage |
| --- | --- | --- |
| Shipping Client | Flutter SDK (FVM optional), Flame, Dart | `pubspec.yaml`, `lib/main.dart`, `lib/app/app.dart` |
| State, Routing, Metadata | `flutter_riverpod`, `go_router`, `package_info_plus` | `lib/main.dart`, `lib/app/router.dart`, `lib/app/app_release_info.dart` |
| Native Desktop and Mobile | GTK (`MyApplication`), Win32 COM (`FlutterWindow`), Gradle Kotlin DSL, CocoaPods, CMake | `linux/runner/main.cc`, `linux/CMakeLists.txt`, `windows/runner/main.cpp`, `android/build.gradle.kts`, `android/settings.gradle.kts`, `ios/Podfile`, `macos/Podfile` |
| Multiplayer Backend | Serverpod (Dart server, generated client, CLI), PostgreSQL (PL/pgSQL) | `server/bin/main.dart`, `server/Dockerfile`, `server/compose.yml`, `server/migrations/20260611224644318-clean-serverpod-auth/definition.sql` |
| Successor Engine and Client | Rust Cargo workspace, Godot 3D engine (GDScript) | `engine/Cargo.toml`, `engine/README.md`, `clients/aonw_godot/README.md`, `Makefile` |
| Infrastructure and Release | Docker Compose, Caddy 2 Alpine, Prometheus `promtool`, Steam Runtime 4, `steamcmd`, Fastlane | `compose.yml`, `compose.staging.yml`, `compose.prod.yml`, `Makefile` |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a strangler-fig multi-engine architecture (`docs/adr/0008-rust-engine-ownership-and-strangler-migration.md`, `docs/adr/0009-dart-feature-freeze-and-parallel-successor-clients.md`): presentation shells remain decoupled from deterministic rules cores (`docs/adr/0001-map-and-state-ownership.md`, `docs/adr/0002-deterministic-game-engine.md`) through explicit command boundaries (`docs/adr/0003-command-boundaries.md`) and a versioned multiplayer protocol (`docs/adr/0004-versioned-multiplayer-protocol.md`).

| Subsystem | Responsibilities | Grounded File Paths |
| --- | --- | --- |
| Client Shell and Routing | Bootstrap, window init, Riverpod scope, GoRouter dispatch, audio loop, accessibility scaling, FPS overlay, release info | `lib/main.dart`, `lib/app/display_bootstrap.dart`, `lib/app/app.dart`, `lib/app/router.dart`, `lib/app/app_release_info.dart`, `lib/app/not_found_screen.dart` |
| Developer Sprite Atlas Editor | Interactive frame preview, drag move, scale, crop handles, animation timing sliders, platform-aware JSON save | `lib/developer/assets_editor_screen.dart`, `lib/developer/assets_editor_models.dart`, `lib/developer/assets_editor_frame_canvas.dart`, `lib/developer/assets_editor_preview_widgets.dart`, `lib/developer/assets_editor_frame_edit_panel.dart`, `lib/developer/assets_editor_frame_strip.dart`, `lib/developer/assets_editor_toolbar.dart`, `lib/developer/asset_adjustment_file_store.dart`, `lib/developer/asset_adjustment_file_store_io.dart`, `lib/developer/asset_adjustment_file_store_stub.dart` |
| Map Editor UI | Custom map selection list, launch into map editor, map deletion confirmation | `lib/editor/editor_map_picker_screen.dart` |
| Shared Dart Core and FFI Bridge | Authoritative Dart 4X rules, protocol models, AI; planned Rust bridge package | `packages/aonw_core/README.md`, `packages/aonw_rust_client/README.md` |
| Serverpod Backend and Storage | Serverpod runner, container image, local compose, PostgreSQL schema and migrations | `server/bin/main.dart`, `server/Dockerfile`, `server/compose.yml`, `server/migrations/20260611224644318-clean-serverpod-auth/definition.sql` |
| Rust Deterministic Engine | Cargo workspace, technology specialization catalog, map workbench spec, Rust architecture policy | `engine/Cargo.toml`, `engine/README.md`, `engine/migration/README.md`, `engine/quality/architecture_policy.json`, `engine/crates/aonw_content/src/technology/catalog/specialization.rs`, `engine/crates/aonw_map_workbench/src/spec.rs` |
| Successor Clients and Content | Godot 3D client, reserved future Flutter client location, shared logical maps, cross-client fixtures | `clients/README.md`, `clients/aonw_flutter/README.md`, `clients/aonw_godot/README.md`, `content/README.md`, `aonw_tests/README.md` |
| Native Platform Hosts | Platform build graphs and desktop native entry runners | `android/build.gradle.kts`, `android/settings.gradle.kts`, `ios/Podfile`, `macos/Podfile`, `linux/CMakeLists.txt`, `linux/runner/main.cc`, `windows/runner/main.cpp` |
| Quality Gates, ADRs, Ops | Complexity policies, baselines, 9 architecture test suites, deployment compose files, runbooks | `Makefile`, `compose.yml`, `compose.staging.yml`, `compose.prod.yml`, `tool/architecture_policy.json`, `tool/architecture_baseline.json`, `tool/architecture_aggregate_policy.json`, `tool/architecture_aggregate_baseline.json`, `docs/architecture-budgets.md`, `docs/adr/README.md` |

## 4. Entry Points and Execution Flow

Five executable entry points coordinate client presentation, desktop native hosting, and backend multiplayer services:

1. **Flutter Client (`lib/main.dart`, `main`)**: Calls `WidgetsFlutterBinding.ensureInitialized()`, awaits `DisplayBootstrap.prepare()`, and mounts `HexApp` inside a Riverpod `ProviderScope`. The scope injects `gameWindowProvider`, `displaySettingsStoreProvider`, and `displaySettingsProvider` instantiated with `DisplaySettingsController(initialSettings: display.settings, loadStoredSettings: false)` so disk settings are read once prior to first frame.
2. **Display Bootstrap (`lib/app/display_bootstrap.dart`, `DisplayBootstrap.prepare`)**: Resolves `PlatformGameWindow` and `DisplaySettingsStore` (both injectable for tests). When `supportsWindowModes` is true, it awaits `settingsStore.load()` and applies `resolvedWindow.initialize(windowed: settings.windowed)`; otherwise it returns default `DisplaySettings` without invoking native window initialization.
3. **App Shell Lifecycle (`lib/app/app.dart`, `HexApp`, `_HexAppState`)**: In `initState`, reads `gameAudioControllerProvider` and triggers `startMusicLoop()`. In `build`, watches `goRouterProvider`, `accessibilitySettingsProvider`, `languageSettingsProvider`, `performanceSettingsProvider`, and lazily watches `mapZoomDebugProvider` only when `performance.showMapZoom` is true. Renders `MaterialApp.router` with `DevPerformance.isEnabled` performance overlay, `_GlobalTextScale`, and `_GlobalFpsOverlay`. In `dispose`, invokes `stopMusicLoop()`.
4. **Native Desktop Runners**:
   - **Linux (`linux/runner/main.cc`, `main`)**: Allocates `MyApplication` via `my_application_new()` and executes `g_application_run`.
   - **Windows (`windows/runner/main.cpp`, `wWinMain`)**: Attaches parent console or allocates a console under debugger, initializes apartment-threaded COM (`CoInitializeEx`), builds `flutter::DartProject` pointing at `data` with forwarded CLI arguments, opens a `1280x720` `FlutterWindow` titled `Age of New Worlds` at `(10, 10)` with `SetQuitOnClose(true)`, runs the Win32 message pump, and calls `CoUninitialize`.
5. **Serverpod Backend (`server/bin/main.dart`, `main`)**: Forwards CLI `args` directly into `run(args)` from `aonw_server`.

```text
Flutter boot:
  main() -> WidgetsFlutterBinding.ensureInitialized()
         -> DisplayBootstrap.prepare()
              [if supportsWindowModes: load DisplaySettings -> window.initialize(windowed)]
         -> runApp(ProviderScope(overrides: [window, store, settings], child: HexApp))
  _HexAppState.initState() -> gameAudioControllerProvider.startMusicLoop()
  _HexAppState.build()     -> watch(goRouter, accessibility, language, performance)
                           -> MaterialApp.router -> route screen | NotFoundScreen
```

## 5. Core Data Models, Schemas, and State

### PostgreSQL Event-Sourced Multiplayer Schema

Defined in `server/migrations/20260611224644318-clean-serverpod-auth/definition.sql`, persistent multiplayer state relies on five domain tables (`AonwAccount`, `GameMatch`, `GamePlayer`, `GameEvent`, `GameSnapshot`) alongside Serverpod system tables (`serverpod_cloud_storage`, `serverpod_cloud_storage_direct_upload`, `serverpod_future_call`, `serverpod_health_connection_info`, `serverpod_health_metric`, `serverpod_log`, `serverpod_message_log`, `serverpod_method`, `serverpod_migrations`, `serverpod_query_log`, `serverpod_readwrite_test`, `serverpod_runtime_settings`, `serverpod_session_log`).

```sql
CREATE TABLE "aonw_account" (
  "id" uuid PRIMARY KEY DEFAULT gen_random_uuid_v7(),
  "authUserId" uuid NOT NULL, "email" text NOT NULL,
  "displayName" text NOT NULL, "displayNameKey" text NOT NULL,
  "passwordHash" text NOT NULL, "createdAt" timestamp without time zone NOT NULL
);
CREATE TABLE "aonw_match" (
  "id" bigserial PRIMARY KEY, "publicId" text NOT NULL, "ownerUserIdentifier" text NOT NULL,
  "name" text NOT NULL, "mapName" text NOT NULL, "state" text NOT NULL, "turn" bigint NOT NULL,
  "maxPlayers" bigint NOT NULL, "minPlayers" bigint NOT NULL, "private" boolean NOT NULL,
  "quickplay" boolean NOT NULL, "createdAt" timestamp without time zone NOT NULL,
  "startedAt" timestamp without time zone, "autoStartAt" timestamp without time zone, "inviteCode" text
);
CREATE TABLE "aonw_player" (
  "id" bigserial PRIMARY KEY, "matchId" bigint NOT NULL, "publicPlayerId" text NOT NULL,
  "userIdentifier" text NOT NULL, "displayName" text NOT NULL, "colorValue" bigint NOT NULL,
  "countryId" text NOT NULL, "kind" text NOT NULL, "connectionState" text NOT NULL,
  "ready" boolean NOT NULL, "seatOrder" bigint NOT NULL
);
CREATE TABLE "aonw_event" (
  "id" bigserial PRIMARY KEY, "matchId" bigint NOT NULL, "offset" bigint NOT NULL,
  "actorPlayerId" text, "clientMessageId" text, "event" json NOT NULL,
  "createdAt" timestamp without time zone NOT NULL
);
CREATE TABLE "aonw_snapshot" (
  "id" bigserial PRIMARY KEY, "matchId" bigint NOT NULL, "offset" bigint NOT NULL,
  "snapshot" json NOT NULL, "createdAt" timestamp without time zone NOT NULL
);
```

| Table | Serverpod Model | Unique Indexes and Invariants |
| --- | --- | --- |
| `aonw_account` | `AonwAccount` | Unique `email`, `displayNameKey` (case-normalized uniqueness key), and `authUserId`; time-ordered UUIDv7 primary key |
| `aonw_match` | `GameMatch` | Unique `publicId` and nullable `inviteCode`; btree index on `state`; tracks lobby bounds (`minPlayers`, `maxPlayers`) and `autoStartAt` timer |
| `aonw_player` | `GamePlayer` | Unique `(matchId, userIdentifier)` and `(matchId, publicPlayerId)`; enforces one seat per account per match with deterministic `seatOrder` |
| `aonw_event` | `GameEvent` | Unique `(matchId, offset)` guarantees total ordering; unique `(matchId, actorPlayerId, clientMessageId)` enforces command idempotency |
| `aonw_snapshot` | `GameSnapshot` | Unique `(matchId, offset)` checkpoints serialized match state JSON to bound event replay |

### Client Application and Authoring State Models

- **Release metadata (`lib/app/app_release_info.dart`)**: `AppReleaseChannel` enum (exposing `.label`) and `@immutable AppReleaseInfo` exposing `displayVersion` (`v<version>` when `buildNumber` is empty, else `v<version>+<buildNumber>`), `buildNumberValue` (integer parse defaulting to `0`), and `displayLabel` (`<channel.label> <displayVersion>`).
- **Sprite Atlas Editor State (`lib/developer/assets_editor_models.dart`, `lib/developer/assets_editor_preview_widgets.dart`, `lib/developer/asset_adjustment_file_store_io.dart`)**:
  - `_AssetPreviewModel`: binds unit sprite definitions and actions with `supportsAnimationTiming` and `adjustmentBaseSizeFor(ui.Rect sourceRect)`.
  - `_AssetFilter` and `_LoadedAssetFrame`: filter categories and decoded `ui.Image` frame payloads loaded asynchronously via `_AssetFrameLoader.load`.
  - `_AtlasFrameGeometry`: immutable layout projection holding `source`, `baseDestination`, `destination`, `croppedDestination`, `offsetScaleX`, `offsetScaleY`, `cornerHandleCenters`, and `edgeHandleCenters`.
  - `_FrameDragAction` and `_FrameDragMode`: hit-tested interaction mode (`move`, `scale`, crop) carrying directional signs (`horizontalSign`, `verticalSign`).
  - `AssetAdjustmentSaveResult`: immutable persistence receipt (`saved: bool`, `message: String`).
- **Architecture Governance Baseline (`tool/architecture_aggregate_baseline.json`, `docs/architecture-budgets.md`)**: Tracks exact debt ceilings across four scopes (`client_lib`, `client_test`, `core_lib`, `core_test`) and five metric maps (`sourceLines`, `callableCount`, `callableLines`, `cyclomaticComplexity`, `cognitiveComplexity`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP Endpoints and Service Ports

Backend and web deployments expose readiness, demo, site, statistics, and download URLs configured in `Makefile` and `compose.yml`:

| Service | Local URL | Staging and Production URL | Notes |
| --- | --- | --- | --- |
| Backend Readiness | `GET http://localhost:8080/readyz` | `GET https://api.aonw.net/readyz` | Polled during deploy verification (`HEALTH_ATTEMPTS=30`, `HEALTH_SLEEP=2`) |
| Flutter Web Client | `GET http://localhost:7357/` | `GET https://demo.aonw.net/` | Served behind Caddy 2 in deployed environments |
| Public Homepage | Local build only | `GET https://aonw.net/` | Static site with `GET https://aonw.net/architecture`, `GET https://aonw.net/stats`, `GET https://aonw.net/api/stats`, `GET https://aonw.net/download` |
| Serverpod Insights and Web | `http://localhost:8081`, `http://localhost:8082` | Internal container ports | Configured via `LOCAL_INSIGHTS_PORT` and `LOCAL_SERVER_WEB_PORT` |

### Flutter Client Navigation Routes

`goRouter(Ref ref)` in `lib/app/router.dart` registers screen routes and handles unknown paths via `NotFoundScreen` (`lib/app/not_found_screen.dart`):

| Example URL | Route Target | Behavior and Parameters |
| --- | --- | --- |
| `http://localhost:7357/` | `MainMenuScreen` | Entry landing menu; fallback target for `NotFoundScreen` home button |
| `http://localhost:7357/options` | `OptionsScreen` | Audio, display, language, accessibility, and performance preferences |
| `http://localhost:7357/manual` | `ManualScreen` | In-game rules reference |
| Additional wired screens | `CreditsScreen`, `AssetsEditorScreen`, `EditorMapPickerScreen`, `MapEditorScreen` | Imported and wired in `lib/app/router.dart` alongside game abandoned-match and multiplayer compatibility boundaries; country query values normalize through `_playerCountryFromQuery` |
| Unmatched URI | `NotFoundScreen` | Displays `state.uri.toString()` with localized title and return-to-root button |

### Multiplayer Protocol and Persistence IO Interfaces

- **Multiplayer wire contract** (`docs/multiplayer-protocol.md`, `docs/adr/0004-versioned-multiplayer-protocol.md`, `docs/adr/0006-transport-infrastructure.md`): Serverpod RPC and streaming sessions exchange versioned command messages; each accepted client command carries `(actorPlayerId, clientMessageId)` and appends a JSON payload to `aonw_event` at the next sequential `offset`, enabling deterministic replay from the newest `aonw_snapshot`.
- **Developer Asset Adjustment File Store** (`lib/developer/asset_adjustment_file_store.dart`): Conditionally exports `saveAssetAdjustmentsJson(String json)` from `lib/developer/asset_adjustment_file_store_io.dart` when `dart.library.io` is present (writing newline-terminated JSON under `AppDataDirectory.documentsDirectory()` plus `AnimationFrameAdjustmentPaths.localFileName`) or from `lib/developer/asset_adjustment_file_store_stub.dart` on non-IO targets (returning `saved: false`).

### Make CLI Targets

| Command | Scope and Action |
| --- | --- |
| `make bootstrap` | Installs locked package graphs and matching Serverpod CLI without running codegen, Docker, or mutating lockfiles |
| `make ci`, `make analyze`, `make generated-code-check` | Full CI gate, static analysis (`docs/static-analysis.md`), and generated-code drift verification |
| `make coverage-check`, `make mutation`, `make critical-e2e-test`, `make performance` | Line coverage ratchet (`docs/test-coverage.md`), mutation testing (`docs/mutation-testing.md`), critical journey E2E (`docs/critical-e2e.md`), and benchmark checks (`docs/performance-benchmarks.md`) |
| `make architecture`, `make architecture-snapshot` | Enforces Dart complexity budgets and exports baseline snapshots for ratchet diffing (`docs/architecture-budgets.md`) |
| `make local-start`, `make local`, `make local-multiplayer-smoke`, `make local-down` | Starts local Serverpod stack, launches web client on port `7357`, runs automated multiplayer smoke test on map `myranth`, and stops stack while preserving data |
| `make rust-check`, `make godot-check`, `make map-stage-1-check`, `make godot-editor`, `make godot-run` | Verifies Rust workspace (`engine/Cargo.toml`), checks Godot client (`clients/aonw_godot/README.md`), compares normalized Flutter and Godot map semantics, and launches Godot |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Time-Ordered UUIDv7 Generation and Event-Sourced Match Replay

Account primary keys are generated directly in PostgreSQL by `gen_random_uuid_v7()` (`server/migrations/20260611224644318-clean-serverpod-auth/definition.sql`):
1. Generate 16 random bytes via `uuid_send(gen_random_uuid())` (preserving RFC variant bits).
2. Compute millisecond epoch `floor(extract(epoch from clock_timestamp()) * 1000)::bigint`, encode big-endian (`int8send`), take bytes 3 through 8 (48 bits), and overlay them into bytes 1 through 6.
3. Flip bits 52 and 53 to `1` via nested `set_bit`, hex-encode, and cast to `uuid`.

Multiplayer command execution obeys strict determinism (`docs/adr/0002-deterministic-game-engine.md`, `docs/adr/0003-command-boundaries.md`):
- Incoming commands include `clientMessageId`. Attempting to persist a duplicate `(matchId, actorPlayerId, clientMessageId)` hits the unique index `aonw_event_match_actor_client_message_idx`, making retries idempotent.
- Accepted events receive monotonically increasing `offset` values guarded by `aonw_event_match_offset_idx`.
- Match reconstruction loads the highest-offset row in `aonw_snapshot` for `matchId` and deterministically replays all `aonw_event` rows where `offset > snapshot.offset` in ascending offset order.

### 2. Interactive Sprite Atlas Editor Geometry, Dragging, and Timing Persistence

The developer atlas editor (`lib/developer/assets_editor_screen.dart`, `lib/developer/assets_editor_models.dart`, `lib/developer/assets_editor_preview_widgets.dart`, `lib/developer/assets_editor_frame_canvas.dart`, `lib/developer/assets_editor_frame_edit_panel.dart`) enumerates `UnitSpriteCatalog.definitions`, sorts each unit's `actions` by `UnitSpriteAction.index` in `_buildPreviews`, and deduplicates filter tabs sorted by `_filterOrder` (prioritizing `_improvementFilterId` before action filters).

```dart
// Condensed geometry resolution, drag projection, and timing export
geometry = _AtlasFrameGeometry.resolve(adjustment, model, sourceRect, size):
  source = adjustment.croppedSourceFor(sourceRect)
  paddedW = max(1.0, size.width - 24); paddedH = max(1.0, size.height - 24)
  scale = min(paddedW / max(1.0, sourceRect.width), paddedH / max(1.0, sourceRect.height))
  // Compute baseDestination, croppedDestination, destination, offsetScaleX, offsetScaleY

onDrag(delta, geometry):
  mode = _dragMode ?? _FrameDragMode.move()
  if mode.action == move:
    next = adjustment.nudge(dx: delta.dx / geometry.offsetScaleX, dy: delta.dy / geometry.offsetScaleY)
  else if mode.action == scale:
    next = adjustment.scaleBy(
      dx: mode.horizontalSign * delta.dx / max(24.0, geometry.croppedDestination.width),
      dy: mode.verticalSign * delta.dy / max(24.0, geometry.croppedDestination.height))

_savedAnimationFrameDurations():
  out = {k: v for (k, v) in _animationFrameDurations if v.isFinite && v > 0}
  for model in _previews where model.supportsAnimationTiming:
    d = _animationFrameDurationFor(model)
    if !_sameDuration(d, model.frameDuration): out[_animationTimingKey(model)] = d
    else: out.remove(_animationTimingKey(model))
  return Map.unmodifiable(out)
```

In `_AtlasFramePainter.paint`, edit mode draws `baseDestination` with a gold outline (`alpha: 110`), renders the cropped sprite via `canvas.drawImageRect`, overlays `_paintEditHandles` with a teal `1.4px` destination outline (`0xFF69B7B0`), `8x8` green (`0xFF28F05E`) edge crop handles, and gold corner scale handles, plus `_paintBoardCenter`. `_AnimationTimingControl` binds a slider over `frameDuration * frameCount` clamped to `[_animationTotalDurationMin, _animationTotalDurationMax]`.

### 3. Global Accessibility Scaling, Platform Resolution, and Audio Control

- **Text scale clamping (`lib/app/app.dart`, `_GlobalTextScale`)**: Reads `MediaQuery.maybeOf(context)`. If null, returns `child` unchanged; otherwise computes `combinedScale = (mediaQuery.textScaler.scale(1) * textScaleFactor).clamp(0.85, 1.65)` and applies `TextScaler.linear(combinedScale.toDouble())`.
- **Debug overlay gating (`lib/app/app.dart`, `_HexAppState`, `_GlobalFpsOverlay`)**: Subscribes to `mapZoomDebugProvider` only when `performance.showMapZoom` is true, avoiding rebuilds during normal gameplay. Renders `FpsCounterOverlay` inside `IgnorePointer` and `SafeArea(minimum: EdgeInsets.all(12))` anchored bottom-right when `showFps` or active map zoom debugging is enabled.
- **Release platform classification (`lib/app/app_release_info.dart`, `resolveAppReleasePlatform`)**: Returns `'web'` when `kIsWeb` is true; otherwise maps `TargetPlatform.android` to `'android'`, `iOS` to `'ios'`, `linux`, `macOS`, and `windows` to `'steam'`, and all others to `'unknown'`.

### 4. Architecture Complexity Budget and Monotonic Ratchet

`docs/architecture-budgets.md` and `tool/architecture_policy.json` enforce complexity ceilings on every handwritten Dart file (excluding generated files only when generator provenance validates):

| Dart File Role | Max Callable Lines | Max Nesting | Max Cyclomatic | Max Cognitive |
| --- | ---: | ---: | ---: | ---: |
| Production | 60 | 3 | 10 | 15 |
| Flame rendering | 80 | 4 | 12 | 18 |
| Tool | 100 | 4 | 15 | 20 |
| Test | 120 | 4 | 15 | 20 |

Common file limits are 500 lines and 350 lines per type declaration. Library-level aggregation (`tool/architecture_aggregate_policy.json`, `tool/architecture_aggregate_baseline.json`) sums metrics across full Dart libraries including handwritten `part` files. Recorded exceptions in `tool/architecture_baseline.json` and `tool/architecture_aggregate_baseline.json` follow a strict monotonic ratchet against the trusted upstream Git ref (`ARCHITECTURE_RATCHET_REF`): debt may stay flat or drop, never grow. Nine dedicated suites in `test/architecture/architecture_atlas_contract_test.dart` through `test/architecture/architecture_source_census_test.dart` lock these invariants.

### 5. Strangler-Fig Rust Migration and Cross-Client Parity

Under `docs/rust-engine-migration.md`, `docs/adr/0008-rust-engine-ownership-and-strangler-migration.md`, and `docs/adr/0009-dart-feature-freeze-and-parallel-successor-clients.md`, Dart gameplay feature work is frozen while rules move incrementally into Rust crates (`engine/Cargo.toml`, `engine/crates/aonw_content/src/technology/catalog/specialization.rs`, `engine/crates/aonw_map_workbench/src/spec.rs`). Parity between the shipping Flutter client and the Rust-backed Godot 3D client (`clients/aonw_godot/README.md`) is verified via `make map-stage-1-check`, which runs identical map probe scenarios (`aonw_tests/README.md`) and compares normalized semantic map outputs without touching client-owned visual goldens.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Variable (`Makefile`) | Default | Purpose |
| --- | --- | --- |
| `PROFILE`, `DEPLOY_ENV` | `staging` | Selects Compose overlay (`compose.staging.yml` or `compose.prod.yml`) and release environment |
| `LOCAL_API_HOST`, `LOCAL_API_PORT` | `localhost`, `8080` | Local Serverpod API endpoint and readiness base URL |
| `LOCAL_INSIGHTS_PORT`, `LOCAL_SERVER_WEB_PORT` | `8081`, `8082` | Local Serverpod observability and server web ports |
| `LOCAL_WEB_HOST`, `LOCAL_WEB_PORT`, `LOCAL_WEB_DEVICE` | `localhost`, `7357`, `chrome` | Local Flutter web dev server host, port, and browser target |
| `SERVERPOD_SMOKE_MAP`, `SERVERPOD_SEED_EMAIL_DOMAIN`, `SERVERPOD_SEED_PASSWORD` | `myranth`, `example.test`, dev secret | Local multiplayer smoke scenario and 4 seeded accounts (`test1` through `test4` under `example.test`) |
| `WEB_API_BASE_URL`, `IOS_API_BASE_URL`, `ANDROID_API_BASE_URL`, `STEAM_API_BASE_URL` | `https://api.aonw.net` | Target API base URL baked into platform release builds |
| `HEALTH_ATTEMPTS`, `HEALTH_SLEEP` | `30`, `2` | Post-deploy readiness polling retry count and sleep interval in seconds |
| `STEAM_APP_ID`, `STEAM_MACOS_DEPOT_ID`, `STEAM_WINDOWS_DEPOT_ID`, `STEAM_LINUX_DEPOT_ID` | `4833240`, `4833241`, `4833242`, `4833243` | Steamworks application and per-OS depot identifiers |
| `ANDROID_PACKAGE_NAME`, `ANDROID_PLAY_TRACK`, `ANDROID_PLAY_CLOSED_TRACK` | `aonw.net.game`, `internal`, `alpha` | Google Play package ID and Fastlane distribution tracks |
| `DEPLOY_ALL_STEAMWORKS`, `DEPLOY_ALL_GOOGLE_PLAY`, `DEPLOY_ALL_ITCH`, `DEPLOY_ALL_IOS_MODE` | `0`, `0`, `0`, `best-effort` | Aggregate multi-store release toggles |

### Error Handling and Boundary Conditions

- **Unknown routes and query parameters**: Unmatched URLs route to `NotFoundScreen` (`lib/app/not_found_screen.dart`), displaying the raw URI and a recovery button back to root. `_playerCountryFromQuery` (`lib/app/router.dart`) falls back to `randomInitialPlayerCountry()` when input is null or unrecognized.
- **Platform capability guards**: `DisplayBootstrap.prepare` bypasses disk reads and native window calls when `supportsWindowModes` is false (mobile and web). `saveAssetAdjustmentsJson` resolves to `lib/developer/asset_adjustment_file_store_stub.dart` on non-IO platforms, returning a descriptive non-fatal `AssetAdjustmentSaveResult(saved: false, ...)`.
- **Numeric and layout stability**: `_InteractiveAtlasFrameCanvasState` and `_AtlasFrameGeometry.resolve` clamp viewport widths, heights, and source dimensions with `math.max(1.0, ...)` and drag scale denominators with `math.max(24.0, ...)` to prevent division by zero or NaN layouts. `_savedAnimationFrameDurations` strips non-finite or non-positive durations. `_GlobalTextScale` clamps combined scaling to `[0.85, 1.65]`.
- **Legacy flag rejection and startup failure**: `Makefile` explicitly rejects non-empty `IOS_ARCHIVE_ON_DEPLOY` so legacy release invocations fail fast instead of silently changing behavior. On Windows (`windows/runner/main.cpp`), `FlutterWindow::Create` failure returns `EXIT_FAILURE` immediately.

### Packaging and Deployment

Backend deployment uses immutable container artifacts (`docs/adr/0005-immutable-deployment.md`, `server/Dockerfile`, `compose.yml`, `compose.staging.yml`, `compose.prod.yml`, `docs/build-and-deploy.md`, `docs/postgres-backup.md`, `docs/data-retention.md`, `docs/multiplayer-scale-out.md`, `docs/multiplayer-chaos-alerts.md`). Caddy 2 Alpine configuration and Prometheus alerting rules are validated in containers before rollout, followed by health polling across API, web demo, homepage, architecture, and stats endpoints. Client binaries ship to five distribution targets: web demo synced over SSH to the Caddy host, iOS via Xcode Release archives (`docs/multiplayer-testflight.md`), Android via Gradle bundles uploaded through Fastlane, desktop Steam depots (notarized macOS Developer ID, Windows x64, and Linux validated against Steam Runtime 4 platform SONAME contracts in `docs/linux-steam-runtime.md`), and itch.io channels.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```sh
# 1. Install locked Dart, Flutter, and Serverpod dependencies
make bootstrap

# 2. Run full CI, focused quality gates, and localization codegen
make ci
make analyze && make coverage-check && make architecture && make mutation
make critical-e2e-test && make performance && make generated-code-check
flutter gen-l10n

# 3. Run local multiplayer backend (port 8080) and Flutter web client (port 7357)
make local-start
make local
make local-multiplayer-smoke
make local-down

# 4. Verify Rust engine, Godot 3D client, and cross-client semantic map parity
make rust-check && make godot-check && make map-stage-1-check
```

### Ordered Reimplementation Steps

1. **Deterministic Core and Command Contract**: Implement turn-based 4X hex map state, deterministic turn resolution, AI, and versioned command types (`packages/aonw_core/README.md`, `docs/adr/0001-map-and-state-ownership.md`, `docs/adr/0002-deterministic-game-engine.md`, `docs/adr/0003-command-boundaries.md`, `docs/adr/0007-strategic-resource-stockpiles.md`), or build directly in the Rust workspace (`engine/Cargo.toml`, `engine/crates/aonw_content/src/technology/catalog/specialization.rs`, `engine/crates/aonw_map_workbench/src/spec.rs`).
2. **PostgreSQL and Serverpod Backend**: Provision PostgreSQL with `gen_random_uuid_v7()` and the five domain tables plus unique constraints from `server/migrations/20260611224644318-clean-serverpod-auth/definition.sql`. Wire `server/bin/main.dart`, authentication (`docs/serverpod-social-auth-setup.md`), idempotent command ingestion into `aonw_event`, and snapshot checkpointing into `aonw_snapshot`.
3. **Flutter Client Shell and Native Hosts**: Implement `lib/main.dart`, `lib/app/display_bootstrap.dart`, `lib/app/app.dart`, `lib/app/router.dart`, `lib/app/app_release_info.dart`, and `lib/app/not_found_screen.dart` with Riverpod state, GoRouter navigation, 6-locale `flutter gen-l10n`, `_GlobalTextScale`, `_GlobalFpsOverlay`, and desktop runners (`linux/runner/main.cc`, `windows/runner/main.cpp`).
4. **Authoring Tools**: Build the map picker (`lib/editor/editor_map_picker_screen.dart`) and interactive sprite atlas editor (`lib/developer/assets_editor_screen.dart`, `_AtlasFrameGeometry`, `_InteractiveAtlasFrameCanvas`, `_AtlasFramePainter`, and IO versus stub persistence in `lib/developer/asset_adjustment_file_store.dart`).
5. **Quality Ratchets and Release Pipelines**: Implement complexity budget enforcement (`tool/architecture_policy.json`, `tool/architecture_baseline.json`, `tool/architecture_aggregate_policy.json`, `tool/architecture_aggregate_baseline.json`, and the 9 suites in `test/architecture/architecture_gate_e2e_test.dart` et al.), cross-client Godot parity probes (`clients/aonw_godot/README.md`, `content/README.md`, `aonw_tests/README.md`), and Docker Compose plus multi-platform packaging (`Makefile`, `compose.yml`, `compose.staging.yml`, `compose.prod.yml`, `server/Dockerfile`).

### Grounded Source Provenance

- **Inspected manifests, configs, and schemas**: `Makefile`, `pubspec.yaml`, `compose.yml`, `compose.staging.yml`, `compose.prod.yml`, `server/Dockerfile`, `server/compose.yml`, `server/migrations/20260611224644318-clean-serverpod-auth/definition.sql`, `engine/Cargo.toml`, `engine/quality/architecture_policy.json`, `android/build.gradle.kts`, `android/settings.gradle.kts`, `ios/Podfile`, `macos/Podfile`, `linux/CMakeLists.txt`, `tool/architecture_policy.json`, `tool/architecture_baseline.json`, `tool/architecture_aggregate_policy.json`, `tool/architecture_aggregate_baseline.json`.
- **Inspected entry points and source modules**: `lib/main.dart`, `lib/app/app.dart`, `lib/app/app_release_info.dart`, `lib/app/display_bootstrap.dart`, `lib/app/not_found_screen.dart`, `lib/app/router.dart`, `lib/developer/asset_adjustment_file_store.dart`, `lib/developer/asset_adjustment_file_store_io.dart`, `lib/developer/asset_adjustment_file_store_stub.dart`, `lib/developer/assets_editor_frame_canvas.dart`, `lib/developer/assets_editor_frame_edit_panel.dart`, `lib/developer/assets_editor_frame_strip.dart`, `lib/developer/assets_editor_models.dart`, `lib/developer/assets_editor_preview_widgets.dart`, `lib/developer/assets_editor_screen.dart`, `lib/developer/assets_editor_toolbar.dart`, `lib/editor/editor_map_picker_screen.dart`, `linux/runner/main.cc`, `windows/runner/main.cpp`, `server/bin/main.dart`, `engine/crates/aonw_content/src/technology/catalog/specialization.rs`, `engine/crates/aonw_map_workbench/src/spec.rs`.
- **Inspected documentation, ADRs, and architecture test paths**: `README.md`, `CONTRIBUTING.md`, `docs/README.md`, `docs/architecture-budgets.md`, `docs/build-and-deploy.md`, `docs/critical-e2e.md`, `docs/data-retention.md`, `docs/linux-steam-runtime.md`, `docs/multiplayer-chaos-alerts.md`, `docs/multiplayer-protocol.md`, `docs/multiplayer-scale-out.md`, `docs/multiplayer-testflight.md`, `docs/mutation-testing.md`, `docs/performance-benchmarks.md`, `docs/postgres-backup.md`, `docs/rust-engine-migration.md`, `docs/serverpod-social-auth-setup.md`, `docs/static-analysis.md`, `docs/test-coverage.md`, `docs/game-design/README.md`, `docs/marketing/README.md`, `docs/adr/README.md`, `docs/adr/0001-map-and-state-ownership.md`, `docs/adr/0002-deterministic-game-engine.md`, `docs/adr/0003-command-boundaries.md`, `docs/adr/0004-versioned-multiplayer-protocol.md`, `docs/adr/0005-immutable-deployment.md`, `docs/adr/0006-transport-infrastructure.md`, `docs/adr/0007-strategic-resource-stockpiles.md`, `docs/adr/0008-rust-engine-ownership-and-strangler-migration.md`, `docs/adr/0009-dart-feature-freeze-and-parallel-successor-clients.md`, `aonw_tests/README.md`, `clients/README.md`, `clients/aonw_flutter/README.md`, `clients/aonw_godot/README.md`, `content/README.md`, `engine/README.md`, `engine/migration/README.md`, `packages/aonw_core/README.md`, `packages/aonw_rust_client/README.md`, `tool/assets/README.md`, `test/architecture/architecture_atlas_contract_test.dart`, `test/architecture/architecture_callable_metrics_test.dart`, `test/architecture/architecture_configuration_guard_test.dart`, `test/architecture/architecture_decision_records_test.dart`, `test/architecture/architecture_gate_e2e_test.dart`, `test/architecture/architecture_library_aggregate_metrics_test.dart`, `test/architecture/architecture_policy_extension_test.dart`, `test/architecture/architecture_policy_metrics_test.dart`, `test/architecture/architecture_source_census_test.dart`.
- **Grounded symbols**: `main`, `wWinMain`, `HexApp`, `_HexAppState`, `_GlobalFpsOverlay`, `_GlobalTextScale`, `AppReleaseChannel`, `AppReleaseInfo`, `AppReleaseInfo.displayVersion`, `AppReleaseInfo.buildNumberValue`, `AppReleaseInfo.displayLabel`, `resolveAppReleasePlatform`, `DisplayBootstrap`, `DisplayBootstrap.prepare`, `NotFoundScreen`, `goRouter`, `_playerCountryFromQuery`, `AssetAdjustmentSaveResult`, `saveAssetAdjustmentsJson`, `_localAdjustmentsFile`, `_AtlasFramePreview`, `_InteractiveAtlasFrameCanvas`, `_InteractiveAtlasFrameCanvasState`, `_InteractiveAtlasFrameCanvasState._applyDrag`, `_AtlasFramePainter`, `_AtlasFramePainter.paint`, `_AtlasFramePainter.shouldRepaint`, `_AtlasFramePainter._paintEditHandles`, `_AtlasFramePainter._paintBoardCenter`, `_FrameEditPanel`, `_AnimationTimingControl`, `_EditLabel`, `_TinyIconButton`, `_CropButton`, `_ActionPill`, `_MetaPill`, `_FrameStrip`, `_AssetPreviewModel`, `_AssetFilter`, `_availableFilters`, `_filteredPreviews`, `_animatedFrameFor`, `_frameAdjustmentKey`, `_animationFrameDurationFor`, `_setAnimationFrameDuration`, `_animationTimingKey`, `_savedAnimationFrameDurations`, `_LoadedAssetFrame`, `_AssetFrameLoader`, `_AssetFrameLoader.load`, `_unitActionFilterId`, `_filterOrder`, `_actionLabel`, `_actionColor`, `_sameDuration`, `_AssetPreviewTile`, `_AtlasFrameGeometry`, `_FrameDragAction`, `_FrameDragMode`, `_FrameDragMode.hitTest`, `AssetsEditorScreen`, `_AssetsEditorScreenState`, `_AssetsEditorScreenState._buildPreviews`, `_AssetsEditorScreenState._setPaused`, `_AssetsEditorScreenState._setEditMode`, `_AssetsEditorScreenState._loadSavedAdjustments`, `_AssetsEditorScreenState._saveAdjustments`, `_ModeButton`, `_ActionFilterButton`, `_IconToggle`, `_CountPill`, `_AssetsEditorToolbar`, `EditorMapPickerScreen`, `EditorMapPickerScreen._openEditor`, `EditorMapPickerScreen._confirmDelete`, `_DeletableMapTile`, and SQL function `gen_random_uuid_v7`.