# j-roskopf/Phoebe — Reimplementation Specification

- **Rank**: 78
- **Repository**: `j-roskopf/Phoebe`
- **URL**: https://github.com/j-roskopf/Phoebe
- **Commit / Snapshot**: `3fcf44e82d087822ba82c845d2980329ea4e01e9` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Phoebe is a Compose Multiplatform music player targeting Android, iOS, desktop JVM (macOS, Windows, and Linux), and web browsers (Kotlin WasmJs), paired with a companion Kotlin backend service. It solves multi-backend personal music streaming by unifying one signed-in remote music server—Plex (primary), Jellyfin, Emby, Subsonic-compatible servers such as Navidrome, or Music Assistant—with optional local audio folders inside a single offline-capable library, search index, and playback shell.

Core capabilities include provider-prefixed catalog synchronization, lazy track loading, playlist creation and editing, favorites and star ratings, server-synced or tag-based metadata editing, offline track downloads, crossfade playback (0–12 seconds), waveform seek bars, audio-reactive projectM visualizers, Chromecast casting, LAN remote host and controller pairing, ListenBrainz and Last.fm scrobbling, lyrics, MusicBrainz enrichment, artist events, internet radio streams with an optional radio map, and deep-linked browser routing.

Explicit scope boundaries and non-goals:
- Only one remote music provider session is active at a time (local folders merge alongside it or run standalone).
- Music Assistant is modeled as library browse plus remote queue control rather than guaranteed in-app direct streaming for upstream commercial services.
- Subsonic and Music Assistant do not perform server-side metadata editing; Jellyfin, Emby, Subsonic, and local folders expose genre collections without Plex mood and style facets.

## 2. Tech Stack, Runtime, and Dependencies

Phoebe is built with Kotlin Multiplatform, Gradle (version catalog in `gradle/libs.versions.toml`, composite convention plugins via `build-logic/settings.gradle.kts` and `build-logic/convention/build.gradle.kts`, and Foojay JDK toolchain resolution `1.0.0` in `settings.gradle.kts`), and Node ESM tooling (`package.json`) for Playwright web verification. Android targets `compileSdk = 37`, `minSdk = 26`, and `targetSdk = 36` (`androidApp/build.gradle.kts`).

| Layer | Technology or Library | Role & Version Notes |
| --- | --- | --- |
| UI Framework | Compose Multiplatform (`1.12.0` noted in `build.gradle.kts`), Material 3 | Shared adaptive UI across Android, iOS, Desktop JVM, and WasmJs |
| Image & Rendering | Coil 3 (`io.coil-kt.coil3`, `3.5.0` noted), Skiko (`0.150.1` via catalog) | Artwork loading; `build.gradle.kts` rewrites Coil's `org.jetbrains.skiko:skiko` dependency to match Compose's Skiko version |
| Dependency Injection | Metro (`dev.zacsweers.metro`) | Compile-time `@DependencyGraph(AppScope::class)` wiring in `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt` |
| Persistence | SQLDelight (`PhoebeDatabase`), `DatabaseWriteGate` | Offline catalog, session, media sources, preferences, downloads, play history, and lyrics storage |
| Networking & Serialization | Ktor Client (`HttpClient`), OkHttp engine (Android), Kotlinx Serialization | Provider REST clients, media downloads, backend proxy calls |
| Concurrency | Kotlin Coroutines (`Flow`, `Dispatchers`, `withTimeoutOrNull`) | Structured async work, network timeouts, serialized DB writes |
| Observability | Sentry Kotlin Multiplatform & `sentryJvm` plugin | Crash capture, screen navigation breadcrumbs, telemetry (`core/platform/src/androidMain/kotlin/com/phoebe/app/telemetry/Telemetry.android.kt`) |
| Native Media & Cast | projectM native C libraries, Google Cast SDK, macOS media-key bridge | Audio-reactive visualizers (`scripts/build-projectm.sh`), Android and iOS casting (`scripts/install-ios-google-cast-sdk.sh`) |
| Visual & E2E Testing | Roborazzi (`roborazzi` plugin), Playwright Test (`^1.60.0`), TypeScript (`5.9.3`) | Android host screenshot tests and Chromium web screenshot and E2E suites (`package.json`) |

## 3. Architecture, Directory Layout, and Module Structure

Phoebe uses a strict modular Clean-Architecture-inspired Kotlin Multiplatform topology declared in `settings.gradle.kts`. A shared `:domain` module sits beneath specialized `:data:*` repositories and provider adapters, `:playback`, `:navigation`, `:core:platform`, and `:core:di`. Twelve `:feature:*` modules and three `:ui:*` libraries compose into `:composeApp` and `:androidApp`, while `includeBackendModules()` in `settings.gradle.kts` dynamically registers every `:backend:*` subproject containing a `build.gradle.kts` file.

| Module Group | Gradle Modules & Manifest Paths | Primary Responsibilities |
| --- | --- | --- |
| Build & Tooling | `build.gradle.kts`, `settings.gradle.kts`, `build-logic/convention/build.gradle.kts`, `gradle/libs.versions.toml` | Convention plugins, Skiko metadata alignment for Coil 3, dynamic backend inclusion |
| App Shells | `:androidApp` (`androidApp/build.gradle.kts`), `:composeApp` (`composeApp/build.gradle.kts`) | Android APK packaging, signing, JNI sync; shared KMP app entry for Android, iOS, Desktop, WasmJs |
| Core & DI | `:core:di` (`core/di/build.gradle.kts`), `:core:platform` (`core/platform/build.gradle.kts`) | Metro `AppGraph`, `RouteViewModelFactory`, `expect` and `actual` HTTP, storage, crypto, lifecycle, telemetry, logging |
| Domain & Navigation | `:domain` (`domain/build.gradle.kts`), `:navigation` (`navigation/build.gradle.kts`) | Canonical domain entities, provider ID conventions, shared routes and browser deep links |
| Playback | `:playback` (`playback/build.gradle.kts`) | `AudioPlayer`, `CastController`, crossfade engine, queue state, waveform, visualizer bridge |
| Data Infrastructure | `:data:database` (`data/database/build.gradle.kts`), `:data:network` (`data/network/build.gradle.kts`) | SQLDelight `PhoebeDatabase`, `DatabaseWriteGate`, shared HTTP client configuration |
| Music Providers | `:data:providers:plex`, `:data:providers:jellyfin`, `:data:providers:subsonic`, `:data:providers:musicassistant` | Provider API clients and `MusicProviderRegistry` adapters (Jellyfin and Emby share `:data:providers:jellyfin`) |
| Data Services | `:data:catalog` (`data/catalog/build.gradle.kts`), `:data:session`, `:data:settings`, `:data:play-history` (`data/play-history/build.gradle.kts`), `:data:playlists` (`data/playlists/build.gradle.kts`), `:data:artwork` (`data/artwork/build.gradle.kts`), `:data:local-media` (`data/local-media/build.gradle.kts`), `:data:lyrics` (`data/lyrics/build.gradle.kts`), `:data:musicbrainz` (`data/musicbrainz/build.gradle.kts`), `:data:events` (`data/events/build.gradle.kts`), `:data:listenbrainz` (`data/listenbrainz/build.gradle.kts`), `:data:updates`, `:data:remote-control` (`data/remote-control/build.gradle.kts`) | Catalog sync and mutations, downloads, local folder indexing, scrobbling, lyrics, MusicBrainz, events, GitHub release updates, LAN remote host and client |
| Shared UI & Features | `:ui:core`, `:ui:media`, `:ui:preview`; `:feature:auth`, `:feature:home`, `:feature:library`, `:feature:search`, `:feature:collections`, `:feature:details`, `:feature:playback`, `:feature:radio`, `:feature:lyrics`, `:feature:history`, `:feature:favorites`, `:feature:settings` | Reusable Material 3 media widgets, preview fixtures, and vertical feature screens following `docs/compose-architecture.md` |
| Backend Services | `:backend:app` (`backend/app/build.gradle.kts`), `:backend:core` (`backend/core/build.gradle.kts`), `:backend:events` (`backend/events/build.gradle.kts`), `:backend:lyrics` (`backend/lyrics/build.gradle.kts`), `:backend:musicbrainz` (`backend/musicbrainz/build.gradle.kts`) | Companion Vercel-deployable backend (`vercel.json`) proxying artist events, lyrics, and MusicBrainz lookups |
| Docs & Scripts | `docs/design/DESIGN.md`, `docs/plans/origin-resolution.md`, `scripts/build-projectm.sh`, `scripts/run-ios-simulator.sh`, `scripts/deploy-phoebe-backend-vercel.sh` | Nocturne and Porcelain design DNA, origin-resolution specs, native projectM, iOS, release, and deployment automation |

## 4. Entry Points and Execution Flow

Phoebe exposes five runtime entry targets plus a unified dependency graph bootstrapper:

1. **Android Application (`:androidApp`)**: Packaged via `androidApp/build.gradle.kts` (`applicationId = "com.phoebe.app"`, debug suffix `.debug`) delegating UI and runtime code to `:composeApp`. On startup, Android initializes `AndroidContextHolder` (with reflection fallbacks in `findRuntimeApplicationOrNull()` for instrumentation and Robolectric tests), hooks OS `onTrimMemory` callbacks via `memoryPressureLevelForTrimLevel()` into `PhoebeAppLifecycle`, and wires `AndroidCastRoutePickerHost` on the host Activity.
2. **Desktop JVM (`:composeApp:run`)**: Launches the Compose Desktop window with system volume integration, global media-key handling (Space bar toggle and macOS native hardware bridge), desktop settings shell, local folder indexing, and playlist export.
3. **iOS App**: Built via `scripts/prebuild-ios-framework.sh`, Google Cast SDK setup (`scripts/install-ios-google-cast-sdk.sh`), and launched on simulator with `scripts/run-ios-simulator.sh`.
4. **Web Browser (`:composeApp:wasmJsBrowserDevelopmentRun`)**: Runs Kotlin WasmJs Compose UI with URL deep-link routing (`https://music.joetr.com`) and session-scoped browser file-picker local audio playback.
5. **Backend Server (`:backend:app:run`)**: Serves companion backend endpoints locally or as the containerized Vercel `backend` service (`vercel.json`).

**End-to-End Dependency Graph & Startup Flow**:
```kotlin
// core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt
fun createPhoebeAppGraph(
    database: PhoebeDatabase,
    databaseWriteGate: DatabaseWriteGate,
): AppGraph
```
1. Platform entrypoint initializes SQLDelight `PhoebeDatabase`, `DatabaseWriteGate`, and telemetry (`platformInitializeTelemetry`).
2. `createPhoebeAppGraph(database, databaseWriteGate)` invokes `AppGraph.Factory.create(...)`, assembling `@SingleIn(AppScope::class)` singletons across `AppGraphProviders`: `HttpClient`, `PlatformStorage`, `SecureCredentialStore`, `MusicProviderRegistry`, `AudioPlayer`, `CastController`, `SystemVolumeController`, `DownloadNotifier`, `GitHubReleaseUpdateRepository`, playback reporters (`Plex`, `ListenBrainz`, `LastFm`), and LAN remote-control servers and clients (`PairedDeviceStore`, `PlaybackRemoteHostBridge`, `RemoteDiscoveryServer`, `RemoteDiscoveryClient`, `RemoteHostServer`, `RemoteControlClient`).
3. `provideAppGraphServices(...)` bundles core repositories (`SessionRepository`, `MediaSourcesRepository`, `CatalogRepository`, `CatalogItemMutationService`, `CatalogSyncService`, `DownloadService`, `LibraryUiRepository`, `LibraryPreferencesService`, `LyricsRepository`, `MusicBrainzRepository`, `ArtistEventsRepository`, `ImportExportService`, `AppSettingsRepository`) into `AppGraphServices`.
4. Navigation hosts instantiate screen ViewModels via `RouteViewModelFactory` (`core/di/src/commonMain/kotlin/com/phoebe/app/di/RouteViewModelFactory.kt`, exposing `search(): SearchViewModel` and `playHistory(): PlayHistoryViewModel`) and report screen transitions through `platformTrackScreen(name, previous)`.
5. If a saved remote session exists in `SessionRepository`, `CatalogSyncService` hydrates the library (optionally running a startup scan) while `MediaSourcesRepository` merges indexed local folders.

## 5. Core Data Models, Schemas, and State

### Canonical Entities and Catalog Identity
Every catalog entity (artist, album, playlist, track) uses a provider-prefixed canonical ID to guarantee collision-free merging across remote servers and local folders (`README.md`):

| Prefix | Provider Backend | Notes |
| --- | --- | --- |
| `plex:` | Plex Media Server | Primary provider; maps hearts to Liked Songs playlist and favorites to Plex collections |
| `jellyfin:` | Jellyfin | Shared `:data:providers:jellyfin` stack; supports Quick Connect and Instant Mix |
| `emby:` | Emby | Shared `:data:providers:jellyfin` stack with Emby URL prefix normalization |
| `navidrome:` | Subsonic and Navidrome | Subsonic REST JSON API (`v=1.16.1`, `c=phoebe`, `f=json`) |
| `music-assistant:` | Music Assistant | Library browse plus remote default-player queue control |
| Local folders | `:data:local-media` | Merged with whichever remote session is active, or operated standalone |

### Core Infrastructure Models & Contracts
Grounded directly in `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt` and `:core:platform` sources:

```kotlin
// core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt
data class AppGraphInfo(
    val appName: String,
    val appId: String,
    val modularized: Boolean,
)

// core/platform/src/commonMain/kotlin/com/phoebe/app/platform/MemoryPressureLevel.kt
enum class MemoryPressureLevel { UiHidden, Moderate, Critical }
```

| Model or Interface | Defining File | State & Invariants |
| --- | --- | --- |
| `AppGraphServices` | `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt` | Immutable singleton container exposing `PhoebeDatabase`, `DatabaseWriteGate`, and all domain repositories; constructed once per `AppScope` |
| `PhoebeAppLifecycle` | `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeAppLifecycle.kt` | `@Volatile` `isUiVisible` flag plus single memory-pressure and UI-visibility callbacks; transitioning to hidden always triggers `MemoryPressureLevel.UiHidden` |
| `PlatformStorage` | `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt` | Dual-mode persistence: app-private key files (`readText`, `writeText`, `delete`, `readBytes`, `writeBytes`, `writeByteStream`) and Android SAF document trees (`readDownloadDirectory`, `writeDownloadDirectory`, `readBytesFromTree`, `writeBytesToTree`, `writeByteStreamToTree`, `readUriBytes`, `deleteUri`) |
| `SecureCredentialStore` | `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidSecureCredentialStore.kt` | Encrypted key-value store indexed by `SecureCredentialKey`; stores ListenBrainz tokens (`ListenBrainzCredentialStorageStatus`), paired LAN device secrets (`PairedDeviceStore`), and provider credentials |
| `NetworkIdentity` & `NetworkMeteringStatus` | `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt` | Emitted as reactive `Flow<NetworkIdentity>` via `observeNetworkIdentity()`; carries transport, metering state, non-VPN local IPv4 prefixes, and deterministic 8-hex FNV-1a fingerprint from `networkFingerprint()` |
| `PhoebeDatabase` & `DatabaseWriteGate` | `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt` | SQLDelight database persisting catalog tables, session state, media sources, library preferences, download records, play history, and cached lyrics; all mutations coordinate through `DatabaseWriteGate` |

### Encrypted Credential Wire Format (`AndroidSecureCredentialStore`)
Each credential file stores a UTF-8 Base64 encoding of a binary envelope encrypted with an AES key managed inside `AndroidKeyStore`:
```text
[ byte 0: ivSize (unsigned 8-bit, > 0) ]
[ bytes 1 .. ivSize: cipher IV ]
[ bytes (1 + ivSize) .. end: AES ciphertext + authentication tag ]
```
Invariant: any missing file, blank text, invalid Base64 payload, `ivSize <= 0`, `blob.size <= 1 + ivSize`, or cipher exception yields `null` from `read(key)` rather than crashing app startup.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Remote Music Provider Protocols
All remote adapters register inside `MusicProviderRegistry` (`provideProviderRegistry` in `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt`):

| Provider | Auth Mechanism | Example Endpoint Pattern | Playback Sync & Radio |
| --- | --- | --- | --- |
| Plex | PIN sign-in plus relay and shared server discovery | `GET https://plex.example.com:32400/library/sections` | Timeline API; Plex home library radio stations and artist radio stations |
| Jellyfin | Server URL with password or Quick Connect | `POST https://jellyfin.example.com/Sessions/Playing/Progress` | Session progress API; Artist Instant Mix |
| Emby | Server URL with password (normalized with `emby` path prefix) | `POST https://emby.example.com/emby/Sessions/Playing/Progress` | Session progress API; Instant Mix API |
| Subsonic (Navidrome) | Salted token query parameters `u`, `t`, `s`, `v=1.16.1`, `c=phoebe`, `f=json` | `GET https://navidrome.example.com/rest/getSimilarSongs2.view` | Scrobble on track stop; `getSimilarSongs2` and `getSimilarSongs` with genre fallback |
| Music Assistant | Bearer token JSON API | `POST https://ma.example.com/api` | Queue control on MA default player; direct stream URLs when exposed |

### Provider Capability Matrix
| Capability | Plex | Jellyfin | Emby | Subsonic | Music Assistant | Local Folders |
| --- | --- | --- | --- | --- | --- | --- |
| Lazy or paged sync | Lazy | Quick or full | Quick or full | Quick or full | Yes | Index on add |
| Track likes | Liked Songs playlist | Server favorite | Server favorite | Star | Favorite | Local only |
| Star ratings | Yes | Yes | Yes | Yes | No | Local tags |
| Metadata edits | Server synced | Server synced | Server synced | No | No | Tags or sidecar |
| Offline downloads | Original files | Item URL | Item URL | Download API | When URL exposed | Already on disk |
| Collections | Genre, mood, style | Genre | Genre | Genre | Genre | Genre from tags |
| Play-history import | Yes | Yes | Yes | When exposed | No | Local only |

### Companion Backend, Scrobblers, and LAN Remote Protocol
- **Companion Backend (`vercel.json`, `backend/app/build.gradle.kts`)**: Configured via `phoebe.backend.url` and deployed to Vercel with a catch-all rewrite routing all incoming requests to the `backend` service container, serving lyrics (`:backend:lyrics`), MusicBrainz metadata (`:backend:musicbrainz`), and artist events (`:backend:events`).
- **Scrobbling & Updates**: `ListenBrainzPlaybackReporter` (`ListenBrainzClient`), `LastFmPlaybackReporter` (`LastFmClient`), and `GitHubReleaseUpdateRepository` (checks GitHub Releases for app updates and hands binaries to `PlatformUpdateInstaller`).
- **LAN Remote Control (`:data:remote-control`)**: `RemoteDiscoveryServer` and `RemoteDiscoveryClient` handle LAN peer discovery; `RemoteHostServer` exposes playback state and commands bridged to `AudioPlayer` via `PlaybackRemoteHostBridge`, authenticating paired controllers through `PairedDeviceStore` and identifying the host using `remoteControlHostName` (falling back to `currentDeviceName()`) and `currentDeviceId()`.

### Web Deep-Link Routes (`composeApp` WasmJs)
The web distribution (hosted at `https://music.joetr.com`) supports browser history routing for:
- `GET https://music.joetr.com/search` — Search view (`SearchViewModel`)
- `GET https://music.joetr.com/library` — Library browser
- `GET https://music.joetr.com/artist/{id}` — Artist detail view
- `GET https://music.joetr.com/album/{id}` — Album detail view
- `GET https://music.joetr.com/player` — Full-screen Now Playing view

### Developer CLI Scripts (`package.json` & `scripts/`)
| Command or Script | Purpose |
| --- | --- |
| `npm run run:desktop` | Starts Compose Desktop JVM target (`:composeApp:run`) |
| `npm run run:android` | Installs debug APK (`:androidApp:installDebug`) and launches `com.phoebe.app.debug` via `adb monkey` |
| `npm run run:web` | Runs WasmJs browser dev server (`:composeApp:wasmJsBrowserDevelopmentRun`) |
| `npm run run:screenshots` | Records Android Roborazzi snapshots and updates Playwright web snapshots |
| `npm run web:screenshots` & `npm run web:e2e` | Executes Chromium Playwright visual and E2E suites (after `npm run web:install-browsers`) |
| `scripts/run-ios-simulator.sh` | Builds and boots the iOS app in Simulator (see also `scripts/prebuild-ios-framework.sh`) |
| `scripts/deploy-phoebe-backend-vercel.sh` | Deploys `:backend:app` to Vercel (`--prod --yes` in `.vscode/launch.json`); events variant in `scripts/deploy-events-backend-vercel.sh` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Non-VPN Network Fingerprinting & Origin Resolution
To determine whether a remote media server is reachable over the same LAN versus a remote relay (documented in `docs/plans/origin-resolution.md`), Android inspects active networks while stripping VPN tunnels (`core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt` and `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/NetworkIdentityFingerprint.kt`):
1. `androidNonVpnNetworks(connectivity)` filters out VPN transports so underlying physical interfaces determine local LAN identity.
2. `androidNetworkMaterial(linkProperties)` extracts sorted distinct route gateway IP addresses plus IPv4 Class-C subnet strings (ignoring IPv6 addresses containing `:`; taking the first three octets of 4-part IPv4 addresses combined with `.0` and `prefixLength`), joining them into a deterministic string.
3. `networkFingerprint(transport, material)` lowercases and trims `material`. If blank, it returns `transport.name.lowercase()`. Otherwise it computes an unsigned 32-bit FNV-1a hash (`stableHashHex`) and returns `"<transport>-<8-hex-chars>"`:

```kotlin
// core/platform/src/commonMain/kotlin/com/phoebe/app/platform/NetworkIdentityFingerprint.kt
fun networkFingerprint(transport: NetworkTransport, material: String): String {
    val normalized = material.trim().lowercase()
    if (normalized.isBlank()) return transport.name.lowercase()
    var hash = 0x811c9dc5.toInt()
    for (ch in normalized) {
        hash = (hash xor ch.code) * 0x01000193
    }
    val hex = hash.toUInt().toString(16).padStart(8, '0')
    return "${transport.name.lowercase()}-$hex"
}
```
4. Network calls wrap suspend blocks in `withNetworkTimeoutOrNull(timeoutMs, block)` (`core/platform/src/commonMain/kotlin/com/phoebe/app/platform/NetworkTimeout.kt`), executing inside `withContext(Dispatchers.Default)` so blocking engines cannot stall the main thread or delay timeout cancellation.

### 2. Dual-Mode Streaming Downloads & Safe Directory Pruning
Offline downloads execute through `platformStreamHttpDownloadToStorage(url, targetPath, storage, bufferSize, onProgress)` backed by `PlatformStorage.writeByteStream(...)` on `Dispatchers.IO` (`core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt`):
1. Checks `readDownloadDirectory()` for a user-selected Android Storage Access Framework tree URI (captured via `rememberPickDownloadDirectory`, which persists read and write URI grants via `takePersistableUriPermission`).
2. When a SAF tree URI is configured, `writeByteStreamToTree` traverses or creates nested document folders, infers MIME type via `downloadMimeType(fileName)`, streams chunks via `PlatformByteSink`, and reports byte progress to `onProgress`.
3. When no SAF tree is set, `writeByteStream` writes into `defaultDownloadDirectory()`.
4. On track deletion (`delete` or `deleteUri`), `pruneEmptyDownloadParents` (verifying containment via `canonicalOrNull` and `isDescendantOf` to prevent escaping the download root) or `pruneEmptyDocumentParents` (checking `documentChildCount == 0`) recursively cleans up empty artist and album folders.
5. Upon completion on Android, `DownloadNotifier` posts a notification on the configured `NotificationChannel`.

### 3. Memory Pressure & Lifecycle State Machine
`PhoebeAppLifecycle` (`core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeAppLifecycle.kt`) and `memoryPressureLevelForTrimLevel` (`core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidMemoryPressure.kt`) map OS lifecycle and trim signals into three uniform tiers:
```text
Android Trim Level -> MemoryPressureLevel:
  >= TrimMemoryComplete  OR == TrimMemoryRunningCritical -> Critical
  >= TrimMemoryModerate  OR >= TrimMemoryBackground OR == TrimMemoryRunningLow -> Moderate
  >= TrimMemoryUiHidden  OR == TrimMemoryRunningModerate -> UiHidden
  otherwise -> null (ignored)
```
When `PhoebeAppLifecycle.setUiVisible(visible)` observes a state transition, it invokes `uiVisibilityListener(visible)`; whenever `visible` is `false`, it additionally fires `notifyMemoryPressure(MemoryPressureLevel.UiHidden)` to release UI caches and visualizer textures promptly.

### 4. Catalog Sync, Playback Reporting, and Artist Radio Fallback
- **Lazy & Refresh-Safe Catalog**: Albums, artists, and playlists fetch tracks on demand while preserving open detail screen state across refreshes. Jellyfin, Emby, and Subsonic support quick (paged) and full catalog sync modes; optional startup library scan runs on launch.
- **Multi-Target Playback Reporting**: Active `AudioPlayer` state drives three decoupled reporters wired in `AppGraphProviders`: provider playback sync (`providePlexPlaybackReporter`, routing to Plex Timeline, Jellyfin or Emby session progress, or Subsonic scrobble-on-stop via `MusicProviderRegistry`), ListenBrainz (`ListenBrainzPlaybackReporter`), and Last.fm (`LastFmPlaybackReporter`), gated by `appSettingsRepository.settings`.
- **Subsonic Artist Radio Fallback**: Queries `getSimilarSongs2` or `getSimilarSongs`; if the server returns too few tracks (for example without Last.fm metadata enrichment enabled on Navidrome), Phoebe mixes the artist's own tracks with random songs matching the artist's genre.
- **Crossfade & Audio-Reactive Visualizers**: Local playback paths support configurable 0–12 second crossfade; Now Playing renders codec and bitrate quality badges (FLAC, ALAC, MP3, hi-res), a waveform seek bar, and projectM visualizers (`Alchemy`, `Battery`, `Bars & Waves`, `Blazing Colors`, `Plenoptic`) plus user-imported preset files (`rememberPickVisualizerPresetFiles` in `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/VisualizerPresetPicker.android.kt`).

### 5. Structured Diagnostic Logging & Telemetry
- `appDisplayName()` (`core/platform/src/commonMain/kotlin/com/phoebe/app/platform/AppIdentity.kt`) returns `"Phoebe Debug"` when `isDebugBuild()` is true and `"Phoebe"` in release builds.
- `PhoebeLog.v` and `PhoebeLog.d` (`core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeLog.kt`) are no-ops in release builds; `Throwable.logDetail(maxDepth = 3)` formats up to three cause frames separated by `" | "`, truncating each message to 240 characters after `redactUrlQueryParams` strips query parameter values to avoid leaking auth tokens.
- `platformTrackScreen(name, previous)` (`core/platform/src/androidMain/kotlin/com/phoebe/app/telemetry/Telemetry.android.kt`) updates Sentry `"app.platform"` and `"screen"` tags and contexts and records an `INFO` navigation breadcrumb from `previous ?: "app_start"` to `name`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Properties and Environment Variables
| Gradle Property | Environment Variable | Default | Purpose & Source |
| --- | --- | --- | --- |
| `phoebe.versionName` | `PHOEBE_VERSION_NAME` | `"1.0.0"` | Android version name (`androidApp/build.gradle.kts`) |
| `phoebe.versionCode` | `PHOEBE_VERSION_CODE` | `1` | Android integer version code (`androidApp/build.gradle.kts`) |
| `phoebe.googleMaps.apiKey` | `PHOEBE_GOOGLE_MAPS_API_KEY` | empty | Optional Google Maps key for radio map (`README.md`, `androidApp/build.gradle.kts`) |
| `phoebe.googleMaps.androidApiKey` | `PHOEBE_GOOGLE_MAPS_ANDROID_API_KEY` | fallback to `phoebe.googleMaps.apiKey` | Android manifest placeholder `phoebeGoogleMapsAndroidApiKey` |
| `phoebe.backend.url` | Backend config property | unset | Companion Vercel backend base URL (`README.md`) |
| `phoebe.android.signing.storeFile`, `storePassword`, `keyAlias`, `keyPassword` | `PHOEBE_ANDROID_SIGNING_STORE_FILE`, `STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Debug signing fallback | Optional Android release keystore signing (`androidApp/build.gradle.kts`, `docs/release-signing-setup.md`) |

### Error Handling & Edge Cases
- **Credential Corruption**: `AndroidSecureCredentialStore.read` validates Base64 decoding and IV bounds inside `runCatching`, returning `null` rather than throwing on corrupted or invalidated Keystore blobs (`core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidSecureCredentialStore.kt`).
- **SAF Permission Revocation**: `rememberPickDownloadDirectory` catches `SecurityException` during `takePersistableUriPermission`; tree operations safely return `null` on inaccessible URIs (`core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt`).
- **Path Traversal Guard**: `pruneEmptyDownloadParents` restricts recursive directory deletion strictly to descendants verified via `canonicalOrNull()` and `isDescendantOf()`.
- **Query Secret Redaction**: `Throwable.logDetail` runs `redactUrlQueryParams` on every exception message before emitting logs or telemetry (`core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeLog.kt`).
- **Activity & Test Harness Safety**: `rememberPickDownloadDirectory` and `rememberPickVisualizerPresetFiles` assert `LocalActivity.current != null`; `AndroidContextHolder.findRuntimeApplicationOrNull` falls back across `ApplicationProvider` and Robolectric `RuntimeEnvironment` so JVM unit tests run without a real Android process.
- **Platform Constraints**: Web local folders persist only for the current browser page session; Linux Flatpak system volume delegates to host `pactl`; Music Assistant tracks without exposed stream URLs delegate playback to the MA server queue.

### Packaging and Deployment
- **Android**: Release APK built from `:androidApp` with optional `syncProjectMJniLibs` copying `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86` projectM libraries (`scripts/build-projectm.sh`), NDK symbol upload (`scripts/upload-projectm-ndk-symbols.sh`), and release APK smoke test (`scripts/smoke-test-android-release-apk.sh`).
- **iOS**: Framework prebuild (`scripts/prebuild-ios-framework.sh`), Google Cast SDK install (`scripts/install-ios-google-cast-sdk.sh`), and simulator launch (`scripts/run-ios-simulator.sh`).
- **Desktop & Web**: Native desktop installers and mobile binaries published via GitHub Releases (`docs/github-actions.md`); WasmJs web build served at `https://music.joetr.com`.
- **Backend**: Deployed to Vercel via `vercel.json`, `scripts/deploy-phoebe-backend-vercel.sh`, and `scripts/deploy-events-backend-vercel.sh`, with container image pruning via `scripts/prune-phoebe-backend-vcr-images.sh`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands
Use the repository Gradle wrapper (as configured in `package.json` and `.vscode/launch.json`) and npm scripts:
```bash
# Desktop unit tests (primary verification gate in README.md)
sh gradlew :composeApp:desktopTest

# Launch Desktop JVM, Android debug APK, Web WasmJs dev server
npm run run:desktop
npm run run:android
npm run run:web

# Launch companion backend locally
sh gradlew :backend:app:run

# Visual screenshot & browser E2E verification
npm run web:install-browsers
npm run run:screenshots
npm run web:screenshots
npm run web:e2e
```
Additional platform helpers: `scripts/setup-linux-audio-ci.sh` (Linux audio CI environment), `scripts/fetch-test-audio.sh` (fixture audio), `scripts/record-web-screenshots-linux.sh` (headless Linux web screenshots), and Swift asset scripts (`scripts/extract_foreground.swift`, `scripts/make_android_icons.swift`, `scripts/make_debug_assets.swift`, `scripts/round_icon.swift`).

### Ordered Reimplementation Steps
1. **Bootstrap Gradle Multi-Project & Convention Plugins**: Create `settings.gradle.kts`, `build-logic/settings.gradle.kts`, `build-logic/convention/build.gradle.kts`, `gradle/libs.versions.toml`, and `build.gradle.kts` (including the Coil 3 Skiko version alignment rule and `includeBackendModules()`).
2. **Implement `:domain` and `:core:platform`**: Define canonical prefixed catalog models, `PhoebeAppLifecycle`, `MemoryPressureLevel`, `networkFingerprint` (FNV-1a), `withNetworkTimeoutOrNull`, `PhoebeLog` with `redactUrlQueryParams`, `PhoebeDispatchers`, `PlatformStorage`, `SecureCredentialStore`, `DownloadNotifier`, and Sentry telemetry hooks across Android, iOS, Desktop, and WasmJs.
3. **Implement Persistence & Networking (`:data:database`, `:data:network`)**: Build SQLDelight `PhoebeDatabase` with serialized `DatabaseWriteGate` and platform Ktor `HttpClient` factories.
4. **Implement Provider Adapters & Data Repositories**: Build `:data:providers:plex`, `:data:providers:jellyfin` (with Emby path normalization), `:data:providers:subsonic`, `:data:providers:musicassistant`, and `:data:local-media`, registered inside `MusicProviderRegistry`; add catalog sync, mutations, downloads, play history, playlists, artwork, lyrics, MusicBrainz, events, ListenBrainz, Last.fm, updates, and LAN remote control (`:data:remote-control`).
5. **Wire Compile-Time DI (`:core:di`)**: Assemble `AppGraph`, `AppGraphProviders`, `AppGraphServices`, `createPhoebeAppGraph`, and `RouteViewModelFactory` with Metro.
6. **Build Playback & Casting (`:playback`)**: Implement multiplatform `AudioPlayer` (crossfade, queue, waveform, projectM visualizers), `CastController`, `SystemVolumeController`, and `PlaybackRemoteHostBridge`.
7. **Implement Navigation, Shared UI, and Features**: Follow `docs/compose-architecture.md` and design system specs (`docs/design/DESIGN.md`, `docs/design/NOCTURNE_DESIGN_DNA.md`, `docs/design/PORCELAIN_DESIGN_DNA.md`) to implement `:navigation`, `:ui:*`, all 12 `:feature:*` modules, `:composeApp`, and `:androidApp`.
8. **Implement Companion Backend & Verification**: Build `:backend:core`, `:backend:lyrics`, `:backend:musicbrainz`, `:backend:events`, and `:backend:app`, configure `vercel.json`, and validate with `:composeApp:desktopTest`, Roborazzi, and Playwright suites.

### Grounded Source Provenance
- **Build, Config & Deployment Manifests**: `README.md`, `build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`, `build-logic/settings.gradle.kts`, `build-logic/convention/build.gradle.kts`, `androidApp/build.gradle.kts`, `composeApp/build.gradle.kts`, `domain/build.gradle.kts`, `navigation/build.gradle.kts`, `playback/build.gradle.kts`, `core/di/build.gradle.kts`, `core/platform/build.gradle.kts`, `data/artwork/build.gradle.kts`, `data/catalog/build.gradle.kts`, `data/database/build.gradle.kts`, `data/events/build.gradle.kts`, `data/listenbrainz/build.gradle.kts`, `data/local-media/build.gradle.kts`, `data/lyrics/build.gradle.kts`, `data/musicbrainz/build.gradle.kts`, `data/network/build.gradle.kts`, `data/play-history/build.gradle.kts`, `data/playlists/build.gradle.kts`, `data/remote-control/build.gradle.kts`, `backend/app/build.gradle.kts`, `backend/core/build.gradle.kts`, `backend/events/build.gradle.kts`, `backend/lyrics/build.gradle.kts`, `backend/musicbrainz/build.gradle.kts`, `package.json`, `vercel.json`, `skills-lock.json`, `.vscode/launch.json`, `.agents/hooks.json`, `.claude/settings.json`, `.codex/hooks.json`, `.cursor/hooks.json`.
- **Inspected Kotlin Source Files & Key Symbols**:
  - `core/di/src/commonMain/kotlin/com/phoebe/app/di/AppGraph.kt` (`AppEnvironment`, `DefaultAppEnvironment`, `AppGraphInfo`, `AppGraphServices`, `AppGraphContributions`, `AppGraphProviders`, `AppGraph`, `AppGraph.Factory`, `createPhoebeAppGraph`, `provideAppGraphServices`, `provideProviderRegistry`, `provideListenBrainzPlaybackReporter`, `provideRemoteHostServer`)
  - `core/di/src/commonMain/kotlin/com/phoebe/app/di/RouteViewModelFactory.kt` (`RouteViewModelFactory`, `search`, `playHistory`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/AndroidContextHolder.kt` (`AndroidContextHolder`, `findRuntimeApplicationOrNull`, `AndroidCastRoutePickerHost`, `showCastRoutePicker`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidMemoryPressure.kt` (`memoryPressureLevelForTrimLevel`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidPlatform.kt` (`createPlatformHttpClient`, `createPlatformMediaHttpClient`, `applyPhoebeOkHttpEngine`, `platformStreamHttpDownloadToStorage`, `observeNetworkIdentity`, `androidNonVpnNetworks`, `androidNetworkMaterial`, `PlatformStorage`, `writeByteStream`, `writeByteStreamToTree`, `pruneEmptyDownloadParents`, `pruneEmptyDocumentParents`, `canonicalOrNull`, `isDescendantOf`, `DownloadNotifier`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/AndroidSecureCredentialStore.kt` (`createSecureCredentialStore`, `AndroidSecureCredentialStore`, `credentialFile`, `secretKey`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/PhoebeDispatchers.android.kt` (`PhoebeDispatchers`, `secureRandomBytes`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/platform/VisualizerPresetPicker.android.kt` (`rememberPickVisualizerPresetFiles`, `queryDisplayName`)
  - `core/platform/src/androidMain/kotlin/com/phoebe/app/telemetry/Telemetry.android.kt` (`platformInitializeTelemetry`, `platformTrackScreen`, `platformLogTelemetry`, `platformCaptureException`, `platformCloseTelemetry`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/AppIdentity.kt` (`appDisplayName`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/MemoryPressureLevel.kt` (`MemoryPressureLevel`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/NetworkIdentityFingerprint.kt` (`networkFingerprint`, `stableHashHex`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/NetworkTimeout.kt` (`withNetworkTimeoutOrNull`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeAppLifecycle.kt` (`PhoebeAppLifecycle`, `setMemoryPressureListener`, `setUiVisibilityListener`, `setUiVisible`, `notifyMemoryPressure`)
  - `core/platform/src/commonMain/kotlin/com/phoebe/app/platform/PhoebeLog.kt` (`isDebugBuild`, `PhoebeLog`, `logDetail`, `redactUrlQueryParams`, `platformLog`)
- **Documentation & Scripts Referenced**: `docs/compose-architecture.md`, `docs/dark_mode_design.md`, `docs/light_mode_design.md`, `docs/github-actions.md`, `docs/release-signing-setup.md`, `docs/agent-local-media-testing.md`, `docs/plans/origin-resolution.md`, `docs/design/DESIGN.md`, `docs/design/DESIGN_DNA.md`, `docs/design/NOCTURNE_DESIGN_DNA.md`, `docs/design/PORCELAIN_DESIGN_DNA.md`, `docs/design/brutalist-coverage-mockups/README.md`, `docs/design/minimalistic-desktop-web-mockups/README.md`, `docs/design/minimalistic-desktop-web-mockups/IMPLEMENTATION_SCENARIOS.md`, `docs/design/minimalistic-desktop-web-mockups/SCREENSHOT_SCENARIO_MATRIX.md`, `packs/local/README.md`, `scripts/build-projectm.sh`, `scripts/deploy-events-backend-vercel.sh`, `scripts/deploy-phoebe-backend-vercel.sh`, `scripts/extract_foreground.swift`, `scripts/fetch-test-audio.sh`, `scripts/install-ios-google-cast-sdk.sh`, `scripts/make_android_icons.swift`, `scripts/make_debug_assets.swift`, `scripts/prebuild-ios-framework.sh`, `scripts/prune-phoebe-backend-vcr-images.sh`, `scripts/record-web-screenshots-linux.sh`, `scripts/round_icon.swift`, `scripts/run-ios-simulator.sh`, `scripts/setup-linux-audio-ci.sh`, `scripts/smoke-test-android-release-apk.sh`, `scripts/upload-projectm-ndk-symbols.sh`.