# uifj/appunits — Reimplementation Specification

- **Rank**: 12
- **Repository**: `uifj/appunits`
- **URL**: https://github.com/uifj/appunits
- **Commit / Snapshot**: `02d43762e327ddde0fb64287b3c3123083309d8e` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`uifj/appunits` is the modular business-unit library layer ("The Stow's module", MIT-licensed via `LICENSE`) mounted inside the larger Stow Dart and Flutter monorepo. Rather than shipping a standalone executable, it decomposes enterprise client capabilities into 11 cohesive packages consumed by host Stow applications:

- **AI agent runtime (`agent_cooperation`)**: Full Kelivo agent engine migration (Batch 3 to 5) covering multi-vendor chat APIs, MCP tooling, assistant memory, instruction injection, provider billing balance checks, legacy Hive-to-SQLite migration retirement, desktop integration, and background execution.
- **Collaborative editing (`collab_kit`, `blocknote_editor`)**: A shared pure-Dart Yjs CRDT and Hocuspocus wire engine paired with a Riverpod DDD block editor.
- **Enterprise workflows and UI (`file_transfer`, `board_panel`, `common_widget`, `user_center`, `push_notify`, `local_auth`, `privacy_kit`, `rust_bridge`)**: Clean-architecture file transfer with push-driven scan and download handling, kanban and calendar views, FOTA upgrade and feedback widgets, authentication, local and push notifications, biometric platform plumbing, privacy consent tooling, and Rust FFI bridging.

**Explicit Non-Goals and Boundaries**: No root application entrypoint or standalone `pubspec.yaml` exists in this repository; workspace resolution (`resolution: workspace`) and sibling gem packages live in the enclosing Stow monorepo. Native ASR and TTS plugins in `agent_cooperation` are deferred pending Dart 3.12 (ADR-0005), and `privacy_kit` is marked experimental with zero production consumers.

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 1,367 source files (~16.3 MB total code, predominantly Dart with native C, C++, Swift, Kotlin, CMake, HTML, JavaScript, and Bash support). Every inspected manifest targets **Dart SDK `^3.11.5`** and (except pure-Dart `collab_kit`) **Flutter `>=3.41.0`**. Packages use `publish_to: none`; six inspected packages declare `resolution: workspace`, whereas `collab_kit/pubspec.yaml` and `privacy_kit/pubspec.yaml` resolve independently.

| Layer | Key Packages and Versions | Primary Consumers |
| --- | --- | --- |
| Workspace Sibling Gems | `shadcn_ui`, `stone`, `chat_domain`, `chat_persistence`, `upgrade`, `tray_manager`, `downsize`, `gpt_markdown`, `mcp_client` | `agent_cooperation`, `blocknote_editor`, `board_panel`, `common_widget`, `file_transfer`, `privacy_kit` |
| Intra-Repo Dependency | `collab_kit` (path dependency from `blocknote_editor/pubspec.yaml`) | `blocknote_editor` |
| State, DI, and FP | `flutter_riverpod: ^3.2.1`, `riverpod_annotation: ^4.0.2`, `provider: ^6.0.5`, `equatable: ^2.0.7` to `^2.0.8`, `fpdart: ^1.1.1` | `agent_cooperation`, `blocknote_editor`, `board_panel`, `file_transfer` |
| Networking and CRDT | `dio: 5.9.2`, `http: ^1.5.0`, `cupertino_http: ^3.0.2`, `socks5_proxy: ^2.1.1`, `web_socket_channel: ^3.0.1`, `yjs_dart: ^1.1.13` | `agent_cooperation`, `blocknote_editor` |
| Persistence and Crypto | `sqlite3: ^3.3.3`, `hive_flutter: ^1.1.0`, `shared_preferences: ^2.2.3` to `^2.5.0`, `crypto: ^3.0.3` to `^3.0.7`, `jose: ^0.3.4`, `archive: ^4.0.9`, `uuid: ^4.5.0` to `^4.5.1` | `agent_cooperation`, `blocknote_editor`, `file_transfer`, `privacy_kit` |
| Platform and Desktop | `plugin_platform_interface: ^2.0.2`, `ffi: ^2.1.3`, `window_manager: ^0.5.1`, `bitsdojo_window: ^0.1.6`, `desktop_drop: ^0.7.1`, `hotkey_manager: ^0.2.3`, `flutter_background: ^1.3.0+1`, `flutter_local_notifications: ^17.2.3`, `haptic_feedback: ^0.6.4+3`, `permission_handler: ^11.4.0` to `^12.0.3`, `device_info_plus: ^11.4.0`, `file_picker: ^10.3.10` to `^11.0.2` | `agent_cooperation`, `file_transfer`, `local_auth`, `privacy_kit` |
| UI, Media, and Parsing | `webview_flutter: ^4.13.1`, `webview_windows: ^0.4.0`, `flutter_markdown_plus: ^1.0.7`, `markdown_widget: ^2.3.2+8`, `html: ^0.15.5` to `^0.15.6`, `html2md: ^1.2.10`, `flutter_math_fork: ^0.7.4`, `syncfusion_flutter_pdf: ^31.2.5`, `image: ^4.8.0`, `flutter_svg: ^2.2.1`, `intl: ^0.20.2` | `agent_cooperation`, `blocknote_editor`, `board_panel`, `file_transfer` |
| Dev and Test Tooling | `flutter_test`, `integration_test`, `test: ^1.25.0`, `mocktail: ^1.0.4`, `very_good_analysis: ^10.0.0`, `lints: ^6.0.0`, `build_runner: ^2.4.0` to `^2.15.0`, `riverpod_generator: ^4.0.3`, `drift: ^2.34.0`, `drift_dev: ^2.34.0`, `hive: ^2.2.3` | All packages |

Voice dependencies commented out in `agent_cooperation/pubspec.yaml` pending Dart 3.12: `speech_to_text: ^7.4.0`, `record: ^7.1.1`, `audioplayers: ^6.5.1`, `sherpa_onnx: 1.12.20`, and local `flutter_tts`.

## 3. Architecture, Directory Layout, and Module Structure

The repository organizes 11 sibling packages at root alongside `.gitignore` and `LICENSE`. Newer modules (`blocknote_editor`, `file_transfer`, `push_notify`, `user_center`) follow Clean Architecture, DDD, and Riverpod Unidirectional Data Flow (UDF), while `agent_cooperation` preserves `ChangeNotifier` state management (D2) with explicit storage and platform-service abstractions, and `local_auth` uses Flutter's federated plugin pattern.

| Package | Manifest and Config | Public Entry Barrels | Responsibility and Layering |
| --- | --- | --- | --- |
| `agent_cooperation` | `agent_cooperation/pubspec.yaml`, `agent_cooperation/analysis_options.yaml`, `agent_cooperation/dart_test.yaml`, `agent_cooperation/l10n.yaml`, `agent_cooperation/normalize_tests.sh` | `agent_cooperation/lib/agent_cooperation.dart`, `agent_cooperation/lib/colorist.dart` | Multi-vendor AI chat engine, `ChangeNotifier` providers (`settings_provider`, `assistant_provider`, `mcp_provider`, `memory_provider`, `memory_provider_v2`, `tts_provider`, `asr_provider`, `user_provider`, `world_book_provider`, `quick_phrase_provider`, `instruction_injection_provider`), `colorist` UI, JSON blob stores, Hive retirement, background services, balance fetching |
| `blocknote_editor` | `blocknote_editor/pubspec.yaml`, `blocknote_editor/analysis_options.yaml`, `blocknote_editor/README.md`, `blocknote_editor/CHANGELOG.md`, `blocknote_editor/.gitignore`, `blocknote_editor/.metadata` | `blocknote_editor/lib/blocknote_editor.dart` | CRDT collaborative block editor split into domain (`block_id`, `block_type`, `inline_content`, `block`, `document`, `crdt_repository`, `collaboration_repository`), infrastructure (`y_doc_engine`, `hocuspocus_collab_adapter`), and application (`editor_use_case`, `find_replace_use_case`, `providers`, `keymap`) |
| `board_panel` | `board_panel/pubspec.yaml`, `board_panel/analysis_options.yaml`, `board_panel/README.md` | `board_panel/lib/board_panel.dart` | Board, kanban, and calendar views (`calendar_constants`, `calendar_controller_provider`, `calendar_event_data`, `components`, `safe_area_wrapper`, `day_view`, `enumerations`, `event_arrangers`, `event_controller`, `extensions`, `modals`) |
| `collab_kit` | `collab_kit/pubspec.yaml`, `collab_kit/analysis_options.yaml` | `collab_kit/lib/collab_kit.dart` | Shared pure-Dart Yjs port (`yjs_dart`) and Hocuspocus wire codec (`hocuspocus_wire`), extracted from `blocknote_editor` to avoid duplicate CRDT engines across Stow apps |
| `common_widget` | `common_widget/pubspec.yaml`, `common_widget/analysis_options.yaml` | `common_widget/lib/common_widget.dart` | Shared UI primitives (`loading_overlay`, `empty_state`, `common_dialog`, `skeleton_screen`), feedback dialogs (`feedback_form_panel`, `feedback_success_dialog`, `feedback_ui_labels`), and FOTA upgrade views (`upgrade_version_panel`, `upgrade_release_images`, `upgrade_ui_labels`) |
| `file_transfer` | `file_transfer/pubspec.yaml`, `file_transfer/analysis_options.yaml`, `file_transfer/README.md` | `file_transfer/lib/file_transfer.dart`, `file_transfer/lib/file_transfer_facade.dart` | Clean-architecture Riverpod UDF file transfer module replacing legacy GetX monolith; exposes transfer entities, value objects, l10n, port providers, and imperative `FileTransferFacade` |
| `local_auth` | `local_auth/pubspec.yaml`, `local_auth/analysis_options.yaml`, `local_auth/README.md` | `local_auth/lib/local_auth.dart`, `local_auth/lib/local_auth_platform_interface.dart`, `local_auth/lib/local_auth_method_channel.dart` | Federated Android and iOS biometric and device-lock plugin interface (`LocalAuth`, `LocalAuthPlatform`, `MethodChannelLocalAuth`) |
| `privacy_kit` | `privacy_kit/pubspec.yaml`, `privacy_kit/analysis_options.yaml` | `privacy_kit/lib/privacy_kit.dart` | Experimental privacy compliance kit (`privacy_consent_dialog`, `privacy_consent_service`, `permission_handler`, `data_collection_controller`, `platform_detector`, `privacy_utils`) |
| `push_notify` | `push_notify/pubspec.yaml`, `push_notify/analysis_options.yaml` | `push_notify/lib/push_notify.dart` | Layered local and push notification engine (`push_notify_service`, `local_notifier`, `notification_channel`, `notification_message`, `flutter_local_notifier`, `push_notify_channel`, `push_notify_event`, `push_notify_platform`) |
| `rust_bridge` | `rust_bridge/pubspec.yaml`, `rust_bridge/analysis_options.yaml` | `rust_bridge/lib/rust_bridge.dart` | Thin Dart facade exporting `rust_service` for Rust FFI interop |
| `user_center` | `user_center/pubspec.yaml`, `user_center/analysis_options.yaml`, `user_center/README.md` | `user_center/lib/user_center.dart` | Clean-architecture auth and storage (`local_storage_service`, `secure_storage_service`, `storage_providers`, `user_entity`, `auth_repository`, `login_use_case`, `register_use_case`, `logout_use_case`, `user_model`, `auth_remote_data_source`) |

## 4. Entry Points and Execution Flow

Host applications integrate `appunits` strictly as Dart library imports and Flutter plugin bindings rather than launching a standalone binary:

1. **Agent Runtime Boot (`agent_cooperation`)**: Importing `agent_cooperation/lib/agent_cooperation.dart` re-exports `chat_domain` and `chat_persistence` alongside localization (`app_localizations`), navigation tracking (`app_route_observer` from `agent_cooperation/lib/src/app_route_observer.dart`), and all `ChangeNotifier` state providers. Importing `agent_cooperation/lib/colorist.dart` exposes the chat UI screens and widgets. During startup, hosts probe `HiveMigrationMarker.isMigrationComplete`, retire obsolete Hive artifacts via `LegacyDataRetirementService.retireHiveArtifacts`, register shutdown flush hooks via `AppExitFlush.register`, and initialize platform bridges (`AndroidProcessText.ensureInitialized`, `NotificationService.ensureInitialized`).
2. **File Transfer Facade (`file_transfer/lib/file_transfer_facade.dart`)**: Hosts instantiate `FileTransferFacade` with a Riverpod ref and optional `onExitFullscreen` callback, then invoke `init()` before mounting modal dialogs (`showFileTransferPage`, `showMigrationPage`, `showPreferencePage`, `showFolderFailedPage`) or forwarding push payloads into `handlePushMessage`.
3. **Collaborative Editor and UI Modules**: Hosts bind `blocknote_editor/lib/blocknote_editor.dart` providers to `y_doc_engine` and `hocuspocus_collab_adapter` (backed by `collab_kit/lib/collab_kit.dart`), mount `board_panel/lib/board_panel.dart` controllers and `common_widget/lib/common_widget.dart` panels, and invoke `user_center/lib/user_center.dart`, `push_notify/lib/push_notify.dart`, `privacy_kit/lib/privacy_kit.dart`, `rust_bridge/lib/rust_bridge.dart`, or `LocalAuth` (`local_auth/lib/local_auth.dart`).

```text
Host App Startup
  -> HiveMigrationMarker.isMigrationComplete(dbFile)
  -> LegacyDataRetirementService.retireHiveArtifacts()
  -> AppExitFlush.register(flushCallback)
  -> FileTransferFacade.init()
       -> transferConfigProvider.notifier.initCapability()
       -> fileTransferProvider.notifier.refresh()
Runtime Events
  -> Inbound Push -> FileTransferFacade.handlePushMessage(type, payload)
  -> Android Text Intent -> AndroidProcessText.stream / getInitialText()
  -> LLM Generation -> AndroidBackgroundManager.setEnabled(true)
                    -> IosBackgroundGenerationService.start() -> scheduleUpdate() -> finish()
                    -> NotificationService.showChatCompleted()
  -> Balance Query -> ProviderBalanceService.fetchBalance(config)
Host Shutdown
  -> AppExitFlush.flushAll() (snapshot iteration, error-isolated)
```

## 5. Core Data Models, Schemas, and State

### Persistence and Migration Models (`agent_cooperation`)

- **`JsonBlobStore<T>` (`agent_cooperation/lib/src/json_blob_store.dart`)**: Generic key-value JSON-array store backed by `BusinessPreferences`. Subclasses supply `storageKey`, `decodeItem`, and `encodeItem`; all compound mutations run inside `runExclusive`.
- **`InstructionInjectionStore` (`agent_cooperation/lib/src/instruction_injection_store.dart`)**: Persists `List<InstructionInjection>` under `_itemsKey` and a per-assistant active-ID map `Map<String, List<String>>` under `_activeIdsByAssistantKey`. Blank or null `assistantId` normalizes via `assistantKey` to `_defaultAssistantKey`.
- **`MemoryStore` (`agent_cooperation/lib/src/memory_store.dart`)**: Persists `List<AssistantMemory>` (each with monotonic integer `id`, `assistantId`, `content`) allocated by `_nextId`.
- **`HiveMigrationMarker` (`agent_cooperation/lib/src/hive_migration_marker.dart`)**: Reads SQLite table `chat_storage_meta_rows` using key `ChatStorageMetaKeys.hiveMigrationComplete`.
- **`LegacyHiveArtifact`, `LegacyRetirementState`, `LegacyRetirementReceipt` (`agent_cooperation/lib/src/legacy_data_retirement_service.dart`)**: Durable JSON receipt persisted at `_markerFile` tracking retirement `state` (including `LegacyRetirementState.deleting`), UTC timestamps (`requestedAtUtc`, `completedAtUtc`), and discovered `artifacts` (`toJson`).
- **`IosBackgroundGenerationStatus` and `_IosBackgroundGenerationUpdate` (`agent_cooperation/lib/src/ios_background_generation.dart`)**: Capability status parsed from platform maps via `readBool`, plus coalesced progress snapshots (`detail`, `tokenLabel`, `tokenCount`, optional `onError`).

```dart
abstract class JsonBlobStore<T> {
  BusinessPreferences get preferences;
  String get storageKey;
  T decodeItem(Map<String, dynamic> json);
  Map<String, dynamic> encodeItem(T item);
  Future<List<T>> readAll();
  List<T> decodeAll(String raw);
  Future<void> writeAll(List<T> items);
  Future<R> runExclusive<R>(Future<R> Function() operation);
}

final class LegacyRetirementReceipt {
  final LegacyRetirementState state;
  final DateTime requestedAtUtc;
  final DateTime? completedAtUtc;
  final List<LegacyHiveArtifact> artifacts;
}
```

```sql
SELECT value FROM chat_storage_meta_rows WHERE key = ?;
```

### Domain Entities across Feature Packages

- **`file_transfer`**: `FileTransferPushType` (`scan`, `notify`, defined in `file_transfer/lib/file_transfer_facade.dart`), plus domain entities `transfer_config`, `transfer_file` (exposing `taskId`, `fileName`, and optional JSON `extend` carrying `failedFiles: List<String>`), `transfer_progress`, and value objects `qos_level`, `transfer_direction`, `transfer_speed`, `transfer_status` (exported from `file_transfer/lib/file_transfer.dart`).
- **`blocknote_editor`**: Immutable DDD value objects (`block_id`, `block_type`, `inline_content`), aggregate entities (`block`, `document`), and repository contracts (`crdt_repository`, `collaboration_repository`).
- **`board_panel`, `push_notify`, `user_center`**: `calendar_event_data` (`board_panel/lib/board_panel.dart`); `notification_channel`, `notification_message`, `push_notify_event` (`push_notify/lib/push_notify.dart`); `user_entity` and `user_model` (`user_center/lib/user_center.dart`).

### Key State Invariants

1. **Serialized Read-Modify-Write**: Every mutation in `InstructionInjectionStore` and `MemoryStore` executes inside `JsonBlobStore.runExclusive` to prevent lost updates across concurrent async callers.
2. **Referential Integrity on Delete**: `InstructionInjectionStore.delete(id)` removes `id` from the item list and prunes `id` from every assistant's list in `_activeIdsByAssistantKey` inside one exclusive section.
3. **Crash-Recoverable Retirement**: `LegacyDataRetirementService` writes a `LegacyRetirementState.deleting` receipt to `_markerFile` before deleting any Hive artifact, guaranteeing idempotent recovery on restart.
4. **Federated Plugin Token Guard**: `LocalAuthPlatform.instance=` enforces `PlatformInterface.verifyToken(instance, _token)` so custom implementations must extend `LocalAuthPlatform` rather than implement it.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Dart Facade and Service APIs

| Symbol | Source File | Contract Summary |
| --- | --- | --- |
| `FileTransferFacade` | `file_transfer/lib/file_transfer_facade.dart` | `init()`, `showFileTransferPage(context)`, `showMigrationPage(context)`, `showPreferencePage(context)`, `showFolderFailedPage(context, folderTaskId)`, `handlePushMessage(type, payload, {context})`, `confirmExitFullscreen(context)` |
| `LocalAuth`, `LocalAuthPlatform` | `local_auth/lib/local_auth.dart`, `local_auth/lib/local_auth_platform_interface.dart` | `getPlatformVersion()`, static `LocalAuthPlatform.instance` getter and token-verified setter |
| `InstructionInjectionStore` | `agent_cooperation/lib/src/instruction_injection_store.dart` | `getAll()`, `save(items)`, `add(item)`, `addMany(items)`, `update(item)`, `delete(id)`, `clear()`, `reorder(oldIndex, newIndex)`, `getActiveId`, `setActiveId`, `getActiveIds`, `getActiveIdsByAssistant`, `setActiveIds`, `setActiveIdsMap`, `getActive`, `getActives` |
| `MemoryStore` | `agent_cooperation/lib/src/memory_store.dart` | `getAll()`, `getForAssistant(assistantId)`, `add(assistantId, content)`, `update(id, content)`, `delete(id)`, `deleteForAssistant(assistantId)` |
| `ProviderBalanceService`, `ProviderBalanceValueParser` | `agent_cooperation/lib/src/provider_balance_service.dart` | `fetchBalance(ProviderConfig config)`, `ProviderBalanceValueParser.format(json, expression)` |
| `LegacyDataRetirementService`, `HiveMigrationMarker` | `agent_cooperation/lib/src/legacy_data_retirement_service.dart`, `agent_cooperation/lib/src/hive_migration_marker.dart` | `inspectHiveArtifacts()`, `retireHiveArtifacts()`, `readReceipt()`, `isMigrationComplete(databaseFile)` |
| `AppExitFlush`, `Haptics`, `NotificationService` | `agent_cooperation/lib/src/app_exit_flush.dart`, `agent_cooperation/lib/src/haptics.dart`, `agent_cooperation/lib/src/notification_service.dart` | `register`, `flushAll`, `debugReset`; `enabled`, `setEnabled`, `light`, `medium`, `soft`, `drawerPulse`, `cancel`; `ensureInitialized`, `ensureAndroidNotificationsPermission`, `showChatCompleted` |

### Native Platform Channels

| Component | Source File | Direction and Methods | Payload and Return Contract |
| --- | --- | --- | --- |
| `MethodChannelLocalAuth` | `local_auth/lib/local_auth_method_channel.dart` | Dart to Native: `getPlatformVersion` | Returns `Future<String?>` platform version string |
| `AndroidProcessText` | `agent_cooperation/lib/src/android_process_text.dart` | Native to Dart: `onProcessText`; Dart to Native: `getInitialText` | Trimmed non-empty `String` emitted onto `stream` or returned as `Future<String?>` |
| `NativeFileSave` | `agent_cooperation/lib/src/native_file_save.dart` | Dart to Native: `saveFileFromPath` | Map `{sourcePath: String, fileName?: String}`; returns `Future<bool>` (Android and iOS only) |
| `IosBackgroundGenerationService` | `agent_cooperation/lib/src/ios_background_generation.dart` | Dart to Native: status, notification authorization, settings launch, `start`, throttled updates, `finish`, `cancel` | `IosBackgroundGenerationStatus` map, `bool` flags, live-activity title, detail, `tokenLabel`, `tokenCount` |
| `AndroidBackgroundManager` | `agent_cooperation/lib/src/android_background.dart` | Dart to Android via `flutter_background` | Foreground notification config (`ic_launcher`, normal importance) and execution toggle |

### Network and Wire Protocols

- **LLM Provider Balance HTTP (`agent_cooperation/lib/src/provider_balance_service.dart`)**: `ProviderBalanceService.fetchBalance(config)` resolves `baseUrl` and `apiPath` via `_balanceUri` (for example, `GET https://api.example.com/v1/dashboard/billing/credit_grants`), selects a direct or proxy-backed `http.Client` via `_clientFor` using `proxyEnabled`, `proxyHost`, and `proxyPort`, decodes the JSON response, and evaluates the configured expression via `ProviderBalanceValueParser.format`.
- **CRDT Real-Time Sync (`collab_kit/lib/collab_kit.dart`, `blocknote_editor/lib/blocknote_editor.dart`)**: Wire-compatible Yjs binary updates (`yjs_dart`) framed with Hocuspocus protocol messages (`hocuspocus_wire`, `hocuspocus_collab_adapter`) over `web_socket_channel` (for example, `wss://collab.example.com`).

### Tooling Scripts and Commands

- `agent_cooperation/normalize_tests.sh`: Shell utility for normalizing migrated test files.
- `agent_cooperation/dart_test.yaml`: Defines tag skip rules (`voice-degraded`, `environment-sensitive`) used with `flutter test --exclude-tags voice-degraded,environment-sensitive`.
- `agent_cooperation/l10n.yaml`: Configures `flutter gen-l10n` from template `app_en.arb` to `app_localizations.dart`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. In-Process Exclusive Write Queue (`JsonBlobStore.runExclusive`)

To serialize asynchronous read-modify-write sequences against `BusinessPreferences` without blocking the isolate or deadlocking on errors, `JsonBlobStore` chains operations onto a single tail future `_writeTail`:

```dart
Future<R> runExclusive<R>(Future<R> Function() operation) {
  final result = _writeTail.then((_) => operation());
  _writeTail = result.then<void>(
    (_) {},
    onError: (Object _, StackTrace __) {},
  );
  return result;
}
```

Waiters receive the exact result or error of their own `operation()`, while `_writeTail` always settles cleanly so subsequent mutations proceed. `decodeAll(raw)` parses a JSON list and throws `StateError('json_blob_store_corrupt:$storageKey')` on any structural or decoding mismatch.

### 2. Instruction Injection Seeding and Cascading Delete (`InstructionInjectionStore`)

1. `_getAllDirect()` loads preferences and reads `_itemsKey`. If uninitialized, `_seedDefaultFromLearningMode()` migrates legacy `_learningModePromptKey` (falling back to `LearningModeStore.defaultPrompt` if null or blank) into a single UUID v4 `InstructionInjection` with empty `title`. If `_learningModeEnabledKey` is true, it writes `{_defaultAssistantKey: [item.id]}` via `_persistActiveIdsMap`.
2. `delete(id)` executes inside `runExclusive`: it removes matching items, loads `_activeIdsByAssistantKey`, filters `id` from every assistant's ID list, and writes the updated map back only when at least one list length changes.
3. `_loadActiveIdsMap()` normalizes each list via `_cleanIds` and degrades malformed JSON silently to `{}`.

### 3. SQLite Marker Check and Two-Phase Hive Retirement

`HiveMigrationMarker.isMigrationComplete(databaseFile)` validates migration state in three deterministic steps:

1. `_hasSqliteHeader` reads the first 16 bytes synchronously and matches exact magic `'SQLite format 3\x00'`, closing the handle in `finally`.
2. Opens the database with `sqlite3.open(path, mode: OpenMode.readOnly)`.
3. Queries `chat_storage_meta_rows` for `ChatStorageMetaKeys.hiveMigrationComplete`. Any `FileSystemException` or `SqliteException` returns `false`.

`LegacyDataRetirementService.retireHiveArtifacts()` executes a crash-safe state machine:

```text
existing = readReceipt()
if existing != null and existing.state == LegacyRetirementState.deleting:
  deleting = existing
else:
  artifacts = inspectHiveArtifacts()
  if artifacts.isEmpty and existing != null:
    return existing
  deleting = _publishReceipt(
    state: deleting,
    requestedAtUtc: nowUtc(),
    completedAtUtc: null,
    artifacts: artifacts,
  )
  await afterDeletingReceiptPublished?.call()
deleteArtifacts(deleting.artifacts)
return _publishReceipt(state: completed, completedAtUtc: nowUtc(), ...)
```

The optional `afterDeletingReceiptPublished` callback enables deterministic crash-injection testing between receipt publication and file removal.

### 4. Latest-Wins Rate-Limited iOS Live Activity Dispatcher (`IosBackgroundGenerationService`)

Streaming token generation produces rapid progress events that would overwhelm iOS Live Activity budgets. `IosBackgroundGenerationService` applies latest-wins coalescing and minimum-interval pacing:

```text
on start(enabled, ...):
  await _resetUpdateQueue()
  if not _isIos or not enabled:
    _nativeGenerationActive = false
    return
  invoke native start and mark _nativeGenerationActive = true

on scheduleUpdate(detail, tokenLabel, tokenCount, onError):
  if not _isIos or not _nativeGenerationActive or _terminalizing: return
  _pendingUpdate = Update(detail, tokenLabel, tokenCount, onError)
  trigger _drainUpdates() if idle

in _drainUpdates():
  while _pendingUpdate != null and _nativeGenerationActive:
    remaining = updateMinimumIntervalForTest - (now() - _lastUpdateStartedAt)
    if remaining > 0: await delay(remaining)
    update = _pendingUpdate; _pendingUpdate = null
    if update == null or not _nativeGenerationActive: return
    _lastUpdateStartedAt = now()
    dispatch update to native channel (forwarding errors to update.onError)
```

`finish` and `cancel` set `_terminalizing`, drain or clear pending updates via `_resetUpdateQueue` and `_clearUpdateQueue`, and end the native activity cleanly.

### 5. Balance Expression Parsing (`ProviderBalanceValueParser`) and File Transfer Push Handling (`FileTransferFacade`)

- **Balance Evaluation (`agent_cooperation/lib/src/provider_balance_service.dart`)**: `ProviderBalanceValueParser.format(json, expression)` parses dotted or indexed field paths (`_readPath`, `_readPart`), coerces numeric fields (`_readNumber`), and normalizes display formatting (`_formatValue`).
- **Push Routing (`file_transfer/lib/file_transfer_facade.dart`)**: `handlePushMessage` switches on `FileTransferPushType`: `scan` refreshes `fileTransferProvider` (relying on domain `ScanCoordinator` for terminal-state guards); `notify` extracts `fileName` and `traceId` (falling back to `taskId`) and dispatches cloud download plus refresh when `fileName` is non-empty.
- **Fullscreen Exit Guard and Failed Children (`file_transfer/lib/file_transfer_facade.dart`)**: `confirmExitFullscreen` immediately invokes `onExitFullscreen` and returns `true` when `preferenceProvider.autoExitFullscreen` is enabled; otherwise it opens `FullscreenExitDialog` to capture confirmation and persistence of `doNotAskAgain`. `showFolderFailedPage` resolves the folder by `taskId` (throwing `ArgumentError` if missing) and extracts failed child names from JSON `extend['failedFiles']` via `_parseFailedChildren`, degrading invalid JSON to `const []`.
- **Android Background, Haptics, and Exit Flush**: `AndroidBackgroundManager.setEnabled` short-circuits unchanged states and defers `ensureInitialized()` until first enablement to avoid premature permission prompts. `Haptics._safe` skips web, fires platform haptics without awaiting (`light`, `medium`, `soft`, `drawerPulse`), and swallows `MissingPluginException`. `AppExitFlush.flushAll` copies `_handlers` before awaiting each callback inside isolated `try` blocks.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| File | Scope | Key Settings |
| --- | --- | --- |
| `agent_cooperation/analysis_options.yaml` | Static analysis | Inherits workspace rules; sets `strict-casts: false`, `strict-inference: false`, `depend_on_referenced_packages: error`, `duplicate_import: ignore`; excludes generated `.g.dart`, `migration_app_test.dart`, and quarantined `app_database_schema_test.dart` |
| `agent_cooperation/dart_test.yaml` | Test filtering | Declares skip metadata for `voice-degraded` (Dart 3.12 voice deps) and `environment-sensitive` (sandbox resolver, brand assets, SharedPreferences allowlist) |
| `agent_cooperation/l10n.yaml` | Localization | Template `app_en.arb`, generated output `app_localizations.dart` |
| `agent_cooperation/pubspec.yaml` | Package assets | Bundles `icons` directory, `app_icon.png`, `app_icon.ico`, `icon_mac.png`, `mermaid.min.js`, and `mark.html` under the `agent_cooperation` package asset namespace |
| `file_transfer/analysis_options.yaml` | Strict linting | Extends `very_good_analysis`; excludes legacy GetX `lib_old`, `.g.dart`, `.freezed.dart`; enforces `prefer_const_constructors`, `prefer_const_declarations`, `avoid_print`, `prefer_final_locals`, `unawaited_futures`; disables `public_member_api_docs` |
| `common_widget/analysis_options.yaml` | Strict linting | Extends `very_good_analysis`; disables `public_member_api_docs` |
| `blocknote_editor/analysis_options.yaml`, `board_panel/analysis_options.yaml`, `collab_kit/analysis_options.yaml` | Workspace lint | Inherit shared workspace `analysis_options.yaml` |
| `local_auth/pubspec.yaml` | Plugin registry | Registers Android `com.example.local_auth` (`LocalAuthPlugin`) and iOS `LocalAuthPlugin` |

### Error Taxonomy and Edge Cases

- **Corrupt Storage vs Tolerant Auxiliary JSON**: `JsonBlobStore.decodeAll` fails fast with `StateError('json_blob_store_corrupt:$storageKey')` to protect primary stores from silent overwrite, whereas `InstructionInjectionStore._loadActiveIdsMap` and `FileTransferFacade._parseFailedChildren` catch decode errors and fall back to empty collections.
- **Invalid Lookup**: `FileTransferFacade.showFolderFailedPage` throws `ArgumentError('folder task not found: $folderTaskId')` if the task is absent from current state.
- **Platform Guardrails**: `NativeFileSave.saveFileFromPath` throws `UnsupportedError` outside Android and iOS; conversely, `AndroidBackgroundManager`, `IosBackgroundGenerationService`, `Haptics`, and `NotificationService.ensureAndroidNotificationsPermission` degrade cleanly to safe no-ops on unsupported platforms or web.
- **Network and Billing Errors**: `ProviderBalanceService` surfaces HTTP failures via `HttpException` and domain parsing or billing errors via `ProviderBalanceException`.
- **Host Packaging**: All packages ship as private workspace libraries (`publish_to: none`) embedded into Stow mobile (Android, iOS) and desktop (macOS, Windows) host binaries; `agent_cooperation` asset lookups must prefix the package asset namespace.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Codegen, Analysis, and Test Commands

Because six packages specify `resolution: workspace` and depend on sibling Stow gems, resolve dependencies from the enclosing Stow workspace root (or run `dart pub get` directly inside standalone `collab_kit`):

```bash
# Resolve workspace packages (run from parent Stow workspace root)
flutter pub get

# Generate l10n bindings (inside agent_cooperation)
flutter gen-l10n

# Generate Riverpod and Drift outputs (inside file_transfer or agent_cooperation)
dart run build_runner build --delete-conflicting-outputs

# Static analysis per package
flutter analyze

# Pure-Dart CRDT test suite (inside collab_kit)
dart test

# Agent cooperation CI baseline (inside agent_cooperation, 289 migrated tests)
flutter test --exclude-tags voice-degraded,environment-sensitive

# Standard package tests (inside remaining Flutter packages)
flutter test
```

Use `agent_cooperation/normalize_tests.sh` when normalizing newly migrated Kelivo test suites, and omit `--exclude-tags` locally in `agent_cooperation` to inspect degraded voice or platform-dependent tests.

### Ordered Reimplementation Steps

1. **Workspace and Pure-Dart CRDT Core**: Provision Dart `^3.11.5`, Flutter `>=3.41.0`, and workspace sibling interfaces (`chat_domain`, `chat_persistence`, `stone`, `shadcn_ui`, `upgrade`, `mcp_client`). Implement `collab_kit` (`yjs_dart`, `hocuspocus_wire`) first with unit tests verifying wire compatibility.
2. **Low-Level Platform and UI Foundations**: Implement `local_auth` federated `PlatformInterface` and `MethodChannel` bindings, `rust_bridge` FFI service, `common_widget` primitives and FOTA upgrade panels, and experimental `privacy_kit` consent and permission controllers.
3. **Auth, Notifications, and Calendar UI**: Implement `user_center` Clean Architecture auth use cases and storage providers, `push_notify` local and push notification layers, and `board_panel` calendar and kanban controllers and views.
4. **Collaborative Editor (`blocknote_editor`)**: Layer DDD block entities, `y_doc_engine`, `hocuspocus_collab_adapter` (backed by `collab_kit`), and Riverpod editor, find-replace, and shortcut use cases.
5. **Enterprise File Transfer (`file_transfer`)**: Build immutable domain entities and value objects, Riverpod notifiers (`transferConfigProvider`, `fileTransferProvider`, `preferenceProvider`), `ScanCoordinator`, screens, and `FileTransferFacade` modal, push, and fullscreen APIs.
6. **Agent Engine Infrastructure (`agent_cooperation`)**: Implement `JsonBlobStore<T>` exclusive write queue, `InstructionInjectionStore`, `LearningModeStore`, `MemoryStore`, `HiveMigrationMarker`, two-phase `LegacyDataRetirementService`, `ProviderBalanceService` with `ProviderBalanceValueParser`, `AppExitFlush`, `Haptics`, `NotificationService`, `AndroidBackgroundManager`, `AndroidProcessText`, `IosBackgroundGenerationService`, `NativeFileSave`, and `ChangeNotifier` state providers plus `colorist` UI.
7. **Verification**: Run `flutter gen-l10n`, `build_runner`, `flutter analyze`, `dart test` in `collab_kit`, and `flutter test --exclude-tags voice-degraded,environment-sensitive` in `agent_cooperation`.

### Grounded Source Provenance

- **Root Files**: `.gitignore`, `LICENSE`.
- **`agent_cooperation`**: `agent_cooperation/pubspec.yaml`, `agent_cooperation/analysis_options.yaml`, `agent_cooperation/dart_test.yaml`, `agent_cooperation/l10n.yaml`, `agent_cooperation/normalize_tests.sh`, `agent_cooperation/lib/agent_cooperation.dart`, `agent_cooperation/lib/colorist.dart`, `agent_cooperation/lib/src/android_background.dart`, `agent_cooperation/lib/src/android_process_text.dart`, `agent_cooperation/lib/src/app_exit_flush.dart`, `agent_cooperation/lib/src/app_route_observer.dart`, `agent_cooperation/lib/src/haptics.dart`, `agent_cooperation/lib/src/hive_migration_marker.dart`, `agent_cooperation/lib/src/instruction_injection_store.dart`, `agent_cooperation/lib/src/ios_background_generation.dart`, `agent_cooperation/lib/src/json_blob_store.dart`, `agent_cooperation/lib/src/learning_mode_store.dart`, `agent_cooperation/lib/src/legacy_data_retirement_service.dart`, `agent_cooperation/lib/src/memory_store.dart`, `agent_cooperation/lib/src/native_file_save.dart`, `agent_cooperation/lib/src/notification_service.dart`, `agent_cooperation/lib/src/provider_balance_service.dart`.
- **`blocknote_editor`**: `blocknote_editor/pubspec.yaml`, `blocknote_editor/analysis_options.yaml`, `blocknote_editor/README.md`, `blocknote_editor/CHANGELOG.md`, `blocknote_editor/.gitignore`, `blocknote_editor/.metadata`, `blocknote_editor/lib/blocknote_editor.dart`.
- **`board_panel`**: `board_panel/pubspec.yaml`, `board_panel/analysis_options.yaml`, `board_panel/README.md`, `board_panel/lib/board_panel.dart`.
- **`collab_kit`**: `collab_kit/pubspec.yaml`, `collab_kit/analysis_options.yaml`, `collab_kit/lib/collab_kit.dart`.
- **`common_widget`**: `common_widget/pubspec.yaml`, `common_widget/analysis_options.yaml`, `common_widget/lib/common_widget.dart`.
- **`file_transfer`**: `file_transfer/pubspec.yaml`, `file_transfer/analysis_options.yaml`, `file_transfer/README.md`, `file_transfer/lib/file_transfer.dart`, `file_transfer/lib/file_transfer_facade.dart`.
- **`local_auth`**: `local_auth/pubspec.yaml`, `local_auth/analysis_options.yaml`, `local_auth/README.md`, `local_auth/lib/local_auth.dart`, `local_auth/lib/local_auth_method_channel.dart`, `local_auth/lib/local_auth_platform_interface.dart`.
- **`privacy_kit`**: `privacy_kit/pubspec.yaml`, `privacy_kit/analysis_options.yaml`, `privacy_kit/lib/privacy_kit.dart`.
- **`push_notify`**: `push_notify/pubspec.yaml`, `push_notify/analysis_options.yaml`, `push_notify/lib/push_notify.dart`.
- **`rust_bridge`**: `rust_bridge/pubspec.yaml`, `rust_bridge/analysis_options.yaml`, `rust_bridge/lib/rust_bridge.dart`.
- **`user_center`**: `user_center/pubspec.yaml`, `user_center/analysis_options.yaml`, `user_center/README.md`, `user_center/lib/user_center.dart`.
- **Inspected Primary Symbols**: `FileTransferPushType`, `FileTransferFacade`, `_FileTransferHost`, `_PageHost`, `LocalAuth`, `LocalAuthPlatform`, `MethodChannelLocalAuth`, `AndroidBackgroundManager`, `AndroidProcessText`, `AppExitFlush`, `Haptics`, `HiveMigrationMarker`, `InstructionInjectionStore`, `_IosBackgroundGenerationUpdate`, `IosBackgroundGenerationStatus`, `IosBackgroundGenerationService`, `JsonBlobStore`, `LearningModeStore`, `LegacyHiveArtifact`, `LegacyRetirementState`, `LegacyRetirementReceipt`, `LegacyDataRetirementService`, `MemoryStore`, `NativeFileSave`, `NotificationService`, `ProviderBalanceException`, `ProviderBalanceValueParser`, `ProviderBalanceService`.