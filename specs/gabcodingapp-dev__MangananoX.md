# gabcodingapp-dev/MangananoX — Reimplementation Specification

- **Rank**: 74
- **Repository**: `gabcodingapp-dev/MangananoX`
- **URL**: https://github.com/gabcodingapp-dev/MangananoX
- **Commit / Snapshot**: `ee040db3c45259f26a97874bc64f58015502e1be` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

MangananoX is a cross-platform Flutter multiservice tracking, reading, and video playback client for anime, manga, and light novels. It consolidates user libraries, watchlists, and progress synchronization across AniList, MyAnimeList (MAL), and Simkl through their official APIs while maintaining a local Isar database for offline history, custom shelves, reader layouts, and user settings.

Core capabilities include:
- **Unified Tracking**: OAuth authentication, library synchronization, watch-later queues, continue-watching history grouped by recency, and global search.
- **Media Playback and Reading**: Embedded mpv-backed video playback with adaptive quality, 200ms progress synchronization, per-title skip profiles, background media sessions, and a manga and novel reader supporting paged and webtoon layouts, customizable tap zones, JPEG XL decoding, text-to-speech, and Cloudflare challenge token recovery.
- **Discovery and Social**: AI and native service recommendations with tracked-item filtering, community comment threads with voting, and Discord Rich Presence.
- **Extensibility and Personalization**: Pluggable community media sources through `anymex_extension_runtime_bridge` (including optional libtorrent streaming), dynamic Material 3 and OLED theming, reorderable navigation tabs, and app lock.

**Explicit Non-Goals**: MangananoX is strictly a client application and does not host, index, or distribute copyrighted media. Third-party extensions are external user-installed modules. Firebase telemetry is intentionally unsupported on Linux (`DefaultFirebaseOptions.currentPlatform` throws `UnsupportedError`).

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 773 total files (439 Dart, 9 C++, 8 C, 6 CMake, 5 Swift, 4 Kotlin, 3 PowerShell, 2 Bash, 1 HTML, 1 Python; ~6.49 MB effective source). Primary target runtimes are Dart SDK `>=3.4.4 <4.0.0`, Flutter `>=3.0.0` (built against Flutter `3.41.6` with a Rust toolchain for native HTTP and bridge components; version managed via `.fvmrc`), Android AGP `8.10.0` with Kotlin `2.2.0` and `compileSdkVersion 36` on Java 11 (`android/build.gradle`, `android/settings.gradle`), iOS `16.0` CocoaPods with pod deployment target `15.0` (`ios/PodFile`), Linux CMake `>=3.10` C++14 GTK (`linux/CMakeLists.txt`), and Windows Win32 C++ (`windows/CMakeLists.txt`).

| Layer | Key Packages & Versions (`pubspec.yaml`) | Role |
|---|---|---|
| State & Reactive | `get ^4.7.3`, `provider ^6.1.2`, `rxdart` | GetX DI, reactive `Obx`, routing; `ChangeNotifier` for `ThemeProvider` |
| Local Storage | `isar_community 3.3.0-dev.3`, `hive ^2.2.3`, `hive_flutter ^1.1.0`, `flutter_cache_manager` | Primary Isar DB, auxiliary KV cache, image and file caching |
| Networking & Auth | `rhttp ^0.15.1`, `http ^1.2.2`, `http_interceptor ^2.0.0`, `dio ^5.8.0+1`, `flutter_web_auth_2 5.0.3`, `app_links ^6.4.0`, `flutter_inappwebview 6.2.0-beta.2` | Rust-backed HTTP, OAuth flows, deep links, Cloudflare WebView recovery |
| Video & Audio | `media_kit`, `media_kit_video`, `media_kit_libs_video` (Predidit fork ref `11d02cb804b8faf944137834a1b0ac80880a4079`), `subtitle`, `flutter_media_session`, `volume_controller`, `screen_brightness`, `wakelock_plus` | Hardware-accelerated playback, subtitles, media notifications, device controls |
| Reader & UI | `extended_image ^10.0.1`, `cached_network_image ^3.4.1`, `jxl_coder ^0.1.0`, `photo_view ^0.15.0`, `flutter_tts`, `flutter_html ^3.0.0`, `flutter_markdown ^0.7.6`, `dynamic_color ^1.7.0`, `thanos_snap_effect ^0.0.9` | Manga and webtoon rendering, JXL decoding, HTML and Markdown novels, theming |
| Extensions & Native | `anymex_extension_runtime_bridge` (git `main`), `libtorrent_flutter` (override), `code_assets ^1.2.1`, `hooks ^2.0.2`, `native_toolchain_c ^0.19.2`, `ffi`, `win32` | Runtime extension host, torrent streaming, Dart native build hooks |
| Platform & Ops | `firebase_core ^4.4.0`, `firebase_analytics ^12.1.1`, `flutter_discord_rpc_fork`, `background_downloader ^9.5.2`, `flutter_foreground_task ^6.3.0`, `window_manager ^0.4.3`, `permission_handler ^11.3.1` | Analytics, Discord RPC, background downloads, desktop window controls |
| Build & Dev | `build_runner ^2.4.11`, `isar_community_generator 3.3.0-dev.3`, `flutter_lints ^3.0.0`, `flutter_test`, `inno_bundle ^0.7.4`, `flutter_launcher_icons ^0.14.2`, `change_app_package_name ^1.4.0` | Codegen, linting, unit tests, Windows Inno Setup bundling |

All platform-specific `media_kit_libs_*` packages (Android, iOS, Linux, macOS, Windows, OpenHarmony) and `libtorrent_flutter` are pinned via `dependency_overrides` in `pubspec.yaml`.

## 3. Architecture, Directory Layout, and Module Structure

MangananoX follows a layered client architecture separating native platform runners, guarded Dart bootstrapping, dual-paradigm state management (GetX singletons for domain controllers and services; Provider `ChangeNotifier` for Material theming), a synchronous Isar persistence layer, external HTTP integrations, and distribution automation.

| Path | Layer | Responsibilities & Key Symbols |
|---|---|---|
| `lib/main.dart` | Bootstrap & Shell | Process entry (`main`), `safeCall`, `MyHttpoverrides`, `MyCustomScrollBehavior`, `initDeepLinkListener`, `_initializeGetxController`, `MainApp`, `_StartupExperience`, `FilterScreen` |
| `lib/database/database.dart` | Persistence | `Database` singleton lifecycle (`init`, `_openIsar`, `getDatabaseDirectory`, `requestPermission`, `initDB`) and crash lock recovery |
| `lib/database/kv_helper.dart` | Persistence | `KvHelper` (`get`, `set`, `remove`) plus enum extension accessors (`get`, `set`, `delete`) over Isar `KeyValue` collection |
| `lib/controllers/theme.dart` | Theme State | `ThemeProvider` managing light, dark, system, OLED, dynamic wallpaper, and custom seed themes plus system bar sync |
| `lib/constants/themes.dart` | UI Constants | Base Material `lightMode`, `darkMode`, and monochrome color scheme definitions |
| `lib/constants/contants.dart` | UI Constants | Theme palette constants and `capitalize` string utility |
| `lib/constants/dimensions.dart` | UI Constants | Responsive mobile width threshold (`maxMobileWidth = 600`) |
| `lib/models/logo_animation_type.dart` | Domain Model | `LogoAnimationType` splash animation enum with clamped `fromIndex` lookup |
| `lib/repositories/tap_zone_repository.dart` | Repository | `TapZoneRepository` persisting four reader tap-zone grid layouts and active mode flags |
| `lib/ai/animeo.dart` | Discovery Service | `RecommendationCache`, `AnimeSproutOptions`, `getAiRecommendations`, `loadNextPage`, AniList and MAL native fallbacks |
| `lib/services/commentum_service.dart` | Social Service | `CommentumService` GetX controller for comment CRUD, pagination, year parsing, and voting |
| `lib/screens/home_page.dart` | Presentation | `HomePage`, `_HomePageState`, `ImageButton`, `_RemovableHistoryCard` rendering recently opened and grouped continue-watching feeds |
| `lib/screens/other_features.dart` | Presentation | `OtherFeaturesPage`, adaptive `NestedHeader`, and `_FeatureCard` secondary feature hub |
| `lib/mixins/scroll_aware_app_bar_mixin.dart` | UI Mixin | `ScrollAwareAppBarMixin` hiding and revealing app bars based on scroll delta hysteresis |
| `lib/firebase_options.dart` | Telemetry Config | `DefaultFirebaseOptions.currentPlatform` mapping runtime platforms to Firebase configurations |
| `linux/main.cc`, `linux/runner/main.cc`, `linux/my_application.cc`, `linux/my_application.h` | Linux Runner | GTK `MyApplication` bootstrap; `linux/main.cc` forces `LC_ALL=C` for mpv locale safety |
| `windows/runner/main.cpp` | Windows Runner | `wWinMain` Win32 runner with single-instance deep-link forwarding (`SendAppLinkToInstance`) |
| `hook/build.dart`, `package_manager.dart`, `version_manager.dart` | Dart Tooling | Native C asset build hook, package identifier automation, and version management |
| `repo/update_source.py`, `repo/config.json`, `repo/source.json` | iOS Distribution | Sideloading repository feed generator and AltStore, Feather, and SideStore manifest |
| `scripts/rename_app.sh`, `scripts/setup_libtorrent_windows.ps1`, `scripts/sign-ipa.sh` | Build Scripts | App rebranding, Windows libtorrent dependency setup, and iOS IPA code signing |

## 4. Entry Points and Execution Flow

Execution starts in a platform-specific native runner before entering Dart `main(List<String> args)` in `lib/main.dart`:

- **Linux (`linux/main.cc`)**: Sets `LC_ALL=C` via `setenv("LC_ALL", "C", 1)` to prevent locale-dependent decimal parsing bugs in mpv and `media_kit`, instantiates `my_application_new()`, and runs `g_application_run`. An alternate standard runner exists in `linux/runner/main.cc`.
- **Windows (`windows/runner/main.cpp`)**: `wWinMain` invokes `SendAppLinkToInstance(L"MangananoX")`. If an existing `FLUTTER_RUNNER_WIN32_WINDOW` with title `MangananoX` is found, it dispatches the deep link via `SendAppLink(hwnd)`, restores window state (`SW_SHOWMAXIMIZED`, `SW_RESTORE`, or `SW_NORMAL`), focuses the window, and exits immediately with `EXIT_SUCCESS`. Otherwise, it initializes COM (`COINIT_APARTMENTTHREADED`), creates `flutter::DartProject(L"data")` with `UIThreadPolicy::RunOnSeparateThread`, forwards CLI arguments, opens a `1280x720` window at `(10, 10)`, and pumps the Win32 message loop.
- **Android, iOS, macOS, and Web**: Standard Flutter engine runners configured via `android/build.gradle`, `android/settings.gradle`, `ios/PodFile`, `macos/Podfile`, `web/index.html`, and `web/manifest.json`.

```dart
// Condensed startup and shell execution flow (lib/main.dart)
void main(List<String> args) => runZonedGuarded(() async {
  WidgetsFlutterBinding.ensureInitialized();
  final cache = PaintingBinding.instance.imageCache;
  final isMobile = Platform.isAndroid || Platform.isIOS;
  cache.maximumSize = isMobile ? 120 : 220;
  cache.maximumSizeBytes = isMobile ? (80 << 20) : (160 << 20);
  await safeCall(() async {
    HttpOverrides.global = MyHttpoverrides();
    await Rhttp.init();
    await Database().init();
    _initializeGetxController();
    initDeepLinkListener(args);
  });
  runApp(MainApp()); // -> _StartupExperience -> FilterScreen
}, onUnhandledError);
```

Inside the widget tree:
1. `_initializeGetxController()` registers singleton GetX controllers (`CacheController`, `CloudflareTokenService`, `DownloadController`, `WatchLaterController`, `OfflineStorageController`, `SkipProfileService`, `ServiceHandler`, `Settings`, `CommentumService`, and Discord RPC).
2. `MainApp` attaches `ThemeProvider`, `MyCustomScrollBehavior`, global keyboard focus interception (`_MainAppState._handleKeyEvent`), and optional app lock gating.
3. `_StartupExperience` renders the animated logo splash (replacing the disabled native splash) using `LogoAnimationType`, then mounts `FilterScreen`.
4. `FilterScreen` evaluates screen dimensions and platform to render either `_buildDesktopLayout` (a `120` logical-pixel left rail alongside active tab views) or `_buildAndroidLayout` (bottom navigation bar with `PopScope` interception).

## 5. Core Data Models, Schemas, and State

### Isar Local Database Schema (`lib/database/database.dart`)
A single named Isar instance (`'MangananoX'`, inspector enabled) hosts both application collections and dynamically imported extension runtime schemas:

```dart
// Registered Isar schemas in Database._openIsar(Directory dir)
schemas = [
  ...AnymeXExtensionBridge.isarSchema, // Extension sources, repos, runtime state
  KeyValueSchema,                      // Persistent typed app settings & tokens
  OfflineMediaSchema,                  // Local anime, manga, and novel history & cache
  CustomListSchema,                    // User-defined custom shelves and lists
];

// KeyValue JSON envelope stored by KvHelper.set<T>(key, value)
// Record: { id: Id, key: String (indexed), value: String }
// Encoded value payload: {"val": <bool | int | double | String | List | Map>}
```

### Key-Value Namespaces and Type Invariants (`lib/database/kv_helper.dart`)
Configuration keys are modeled as Dart enums bound to `KvHelper` via extension methods `get<T>([T? defaultValue])`, `set<T>(T value)`, and `delete()` using each enum member's `.name` as the lookup key:
- `ThemeKeys`: `isLightMode` (bool, default `false`), `isSystemMode` (bool, default `false`), `isOled` (bool), `selectedVariantIndex` (int), `themeMode` (`"default"`, `"custom"`, or dynamic), `customColorIndex` (int; `-1` indicates arbitrary hex), `customHexColor` (string `"#RRGGBB"`, default `"#FFFFFF"`).
- `AuthKeys`: `malAuthToken` (`String?`) and sibling service OAuth credentials.
- `UISettingsKeys`: `enableImmersiveMode` (bool, default `false`).
- `TapZoneKeys`: `tapZonesPagedVertical`, `tapZonesWebtoonHorizontal`, plus paged, webtoon, enabled, active-webtoon, and active-vertical keys managed exclusively through `TapZoneRepository`.

**Numeric Coercion Invariant**: Because JSON decoding does not distinguish whole-number `double` from `int`, `KvHelper.get<T>` explicitly checks `val is num` and casts via `val.toDouble()` when `T == double`.

### Domain Entities and In-Memory State
- **`Media` & `OfflineMedia`**: Core tracking and local-history entities carrying service `id`, title, cover artwork, episode or chapter progress, and last-watched millisecond timestamps consumed by `HomePage._historyDayLabel` and `RecommendationCache`.
- **`Profile` & `Comment`**: Authenticated user profile (`id`, `name`, avatar) exposed by `ServiceHandler.onlineService.profileData` and consumed by `CommentumService` for threaded `Comment` entities (`commentId`, `mediaId`, `tag`, `content`, `parentId`, vote counts).
- **`TapZoneLayout`**: Grid-action configuration serialized via `toJsonString()` and `TapZoneLayout.fromJsonString(String)` with built-in defaults (`defaultPagedVertical`, `defaultWebtoonHorizontal`, paged, and webtoon presets).
- **`AnimeSproutOptions`**: Immutable recommendation query configuration converted via `toQueryParams({String? source})`.
- **`RecommendationCache`**: Process-local static cache mapping `(String cacheKey, int page)` to `List<Media>` and tracking `getCurrentPage(key)` until `clear()` or forced `refresh: true`.
- **`LogoAnimationType`**: Enum of animated splash transitions with fallback invariant `LogoAnimationType.bottomToTop` for out-of-range indices.

### Repository & Sideloading JSON Schemas
`repo/source.json` adheres to the AltStore source specification (driven by `repo/config.json`):

```json
{
  "name": "MangananoX",
  "identifier": "com.xvanngab.mangananox",
  "headerURL": "https://...",
  "website": "https://github.com/xvanngab/MangananoX",
  "iconURL": "https://...",
  "tintColor": "71717A",
  "apps": [
    {
      "beta": false,
      "bundleIdentifier": "com.xvanngab.mangananox",
      "version": "3.1.2",
      "versionDate": "2026-08-02T16:13:19Z",
      "downloadURL": "https://.../MangananoX-iOS-v3.1.2.ipa",
      "size": 38264349,
      "screenshotURLs": ["https://..."],
      "versions": [
        { "version": "3.1.2", "date": "2026-08-02T16:13:19Z", "downloadURL": "https://...", "size": 38264349 }
      ]
    }
  ]
}
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### External HTTP & Tracking Interfaces

| Service & Module | Endpoint & Method | Request Parameters & Auth | Response & Handling |
|---|---|---|---|
| AnimeSprout AI (`lib/ai/animeo.dart`) | `GET https://anime.ameo.dev/user/{userName}/recommendations` | Query params from `AnimeSproutOptions.toQueryParams(source: isAL ? 'anilist' : null)` | JSON recommendation list; MAL IDs converted via `_getAnilistIdFromMal` when active tracker is AniList |
| AniList Native (`lib/ai/animeo.dart`) | AniList GraphQL endpoint (`_fetchAnilistRecommendations`) | `isManga`, `page`, `isAdult` | Paginated `List<Media>` filtered against tracked library IDs |
| MyAnimeList Native (`lib/ai/animeo.dart`) | MAL API endpoint (`_fetchMalRecommendations`) | `offset = (page - 1) * 25`, `type` (`anime` or `manga`), optional bearer token from `AuthKeys.malAuthToken` | Differentiates authenticated anime suggestions from guest or manga fallback endpoints |
| Commentum Read (`lib/services/commentum_service.dart`) | `GET https://{commentumBaseUrl}/media?media_id={mediaId}&client_type={clientType}&page={page}&limit={limit}&sort={sort}` | JSON content header; defaults `page=1`, `limit=50`, `sort='newest'` | HTTP `200` parsed into `List<Comment>`; errors return empty list |
| Commentum Mutations (`lib/services/commentum_service.dart`) | Create, edit, delete, and vote routes under `_baseUrl` | Authenticated via `_authToken`; `createComment` attaches media year (`parseYear`) and optional `parentId`; `voteComment` sends `'upvote'`, `'downvote'`, or `'remove'` | Returns `Comment?`, `bool`, or vote tally `Map<String, dynamic>?` |
| iOS Sideloading Feed (`repo/source.json`) | `GET https://raw.githubusercontent.com/gabcodingapp-dev/MangananoX/main/repo/source.json` | Public HTTPS GET; linked via `altstore://`, `feather://`, and `sidestore://` protocol handlers | AltStore JSON source feed containing signed IPA release URLs |
| Community Links (`github_assets/links.json`) | `https://discord.gg/hDwQ3heJ8V`, `https://t.me/MangananoX_Discussion` | External URL launch via `url_launcher` | Opens community Discord and Telegram channels |

### Native IPC, Deep Links, and Desktop Protocols
- **OAuth & Deep Linking**: `flutter_web_auth_2` manages browser OAuth exchanges for AniList, MAL, and Simkl; `app_links` paired with `initDeepLinkListener(args)` handles incoming custom-scheme URIs on mobile and desktop.
- **Windows Single-Instance Handoff**: `SendAppLinkToInstance(L"MangananoX")` in `windows/runner/main.cpp` locates the running Win32 window (`FLUTTER_RUNNER_WIN32_WINDOW`) and forwards the URI payload via `SendAppLink(hwnd)` before restoring focus.
- **Desktop Rich Presence & Media Session**: `flutter_discord_rpc_fork` broadcasts playback and reading status over local Discord IPC; `flutter_media_session` integrates OS lock-screen and hardware media keys.

### Maintenance Scripts & Developer CLI Interfaces

| File | Invocation Role | Inputs & Outputs |
|---|---|---|
| `hook/build.dart` | Dart native assets build hook (`hooks`, `code_assets`, `native_toolchain_c`) | Compiles or stages native C libraries during Flutter build |
| `package_manager.dart` | Dart package management utility | Manages package identifiers and build metadata |
| `version_manager.dart` | Dart version bump utility | Synchronizes semantic version and build number across project manifests |
| `repo/update_source.py` | Python release feed updater | Reads `repo/config.json`, fetches GitHub release metadata for `xvanngab/MangananoX`, updates `repo/source.json` |
| `scripts/rename_app.sh` | Shell app rebranding helper | Updates app name and package IDs (backed up in `app_config_backup.json`) |
| `scripts/setup_libtorrent_windows.ps1` | PowerShell Windows setup script | Provisions libtorrent native dependencies for Windows builds |
| `scripts/sign-ipa.sh` | Shell iOS signing script | Signs built iOS IPA bundles for sideloading distribution |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Isar Database Initialization and Crash-Lock Recovery (`lib/database/database.dart`)
`Database.init()` prevents startup corruption and database resets after unclean crashes:
1. Check `Isar.getInstance('MangananoX')`; if non-null and `isOpen`, reuse the existing handle.
2. Resolve the storage directory via `getDatabaseDirectory()`: return `getApplicationDocumentsDirectory()` directly on Android, iOS, and macOS; on Windows and Linux create nested `MangananoX` and `databases` subdirectories recursively.
3. Open synchronously via `_openIsar(dir)` registering extension bridge schemas alongside `KeyValueSchema`, `OfflineMediaSchema`, and `CustomListSchema`.
4. If primary open throws, log via `Logger.e`, locate `MangananoX.isar.lock` in the resolved directory, perform lock cleanup and recovery, and reopen without wiping user data.
5. `Database.requestPermission()` checks and requests `Permission.manageExternalStorage` on Android and immediately returns `true` on all other platforms.

### 2. AI & Native Recommendation Pipeline (`lib/ai/animeo.dart`)
Recommendations combine AnimeSprout external scoring with native tracker APIs, cached per page and deduplicated against tracked libraries:

```dart
Future<List<Media>> getAiRecommendations(
  bool isManga, int page, {
  bool isAdult = false, String? username,
  AnimeSproutOptions options = const AnimeSproutOptions(),
  bool refresh = false,
}) async {
  final service = Get.find<ServiceHandler>();
  final isAL = service.serviceType.value == ServicesType.anilist;
  final user = username?.trim() ?? service.onlineService.profileData.value.name ?? '';
  if (user.isEmpty) { snackBar('Please log in to get recommendations'); return []; }

  final cacheKey = buildCacheKey(user, isManga, isAL, isAdult, options);
  if (!refresh) {
    final cached = RecommendationCache.get(cacheKey, page);
    if (cached != null) return cached;
  }
  final trackedIds = _buildTrackedIdSet(service, isAL);
  final raw = (!isManga && page == 1)
      ? await _fetchAnimeSproutRecommendations(
          userName: user, isAL: isAL, options: options, trackedIds: trackedIds, isAdult: isAdult)
      : await _fetchNativeRecommendations(isManga: isManga, isAL: isAL, page: page, isAdult: isAdult);
  RecommendationCache.set(cacheKey, page, raw);
  return raw;
}
```

- `_buildTrackedIdSet(service, isAL)` collects non-null `id` strings from both `animeList` and `mangaList` of either `anilistService` or `malService` so already-tracked media are excluded.
- `loadNextPage` guards on `hasMorePages`, emits an immediate loading callback via `onUpdate(recommendations, currentPage, hasMorePages, true)`, requests `currentPage + 1`, appends deduplicated results, and invokes `onUpdate` with `isLoading: false`.

### 3. Dynamic Theme Resolution and System Chrome Sync (`lib/controllers/theme.dart`)
`ThemeProvider` initializes from `ThemeKeys` and recomputes `_lightTheme` and `_darkTheme` via `_updateTheme()`:
- **Default Mode (`currentThemeMode == "default"`)**: Uses monochrome `bwLightScheme` and `bwDarkScheme`; `isOled` forces `Colors.white` (light) and `Colors.black` (dark, replacing `#0A0A0A`).
- **Dynamic Mode (`loadDynamicTheme`)**: Queries OS wallpaper palette through `dynamic_color` to populate `_seedColor`.
- **Custom Seed Mode (`setCustomSeedColor(index, {customColor})`)**: Persists `"custom"` and `index`. When `index == -1`, formats `customColor` as uppercase `#RRGGBB` into `ThemeKeys.customHexColor` (or parses the stored hex string, defaulting to `#FFFFFF`); otherwise selects `colorList[index]`. Generates Material 3 `ColorScheme.fromSeed` with the active variant index (`updateSchemeVariant`).
- **System Bars (`syncStatusBar`)**: Reads `UISettingsKeys.enableImmersiveMode` to switch between `SystemUiMode.immersiveSticky` and `SystemUiMode.edgeToEdge`, setting transparent status and navigation bars with icon brightness inverted from `isLightMode`.

### 4. Responsive Navigation Shell, Keyboard Shortcuts, and Scroll-Aware Chrome
- **Escape Key Precedence (`_MainAppState._handleKeyEvent`)**: On `LogicalKeyboardKey.escape` down, if `_isFullScreen` is true, exits fullscreen via `AnymexTitleBar.setFullScreen(false)`; otherwise pops the top route on `Get.context!` if `Navigator.canPop()`. Returns `KeyEventResult.handled`.
- **Dynamic Tabs (`_FilterScreenState._getNavTabs`)**: Computes enabled and user-reordered tab keys reactively from `Settings` and `ServiceHandler` (adapting tab labels and icons when `ServicesType.simkl` is active). Mobile tab selection clamps `_mobileSelectedIndex` to `[0, mobileRoutes.length - 1]`; `PopScope(canPop: false)` intercepts Android system back presses and navigates to `navTabs.indexOf('Home')` when on any other tab.
- **Adaptive Header (`NestedHeader.build`)**: Switches to desktop layout when `MediaQuery.of(context).size.width > 600` (`maxMobileWidth`) and displays a back control only when `!disablePrefix && canPop && !isFirst`.
- **Continue Watching & Recency Grouping (`HomePage`)**: `_buildContinueWatchingSection` gates visibility on `settings.showContinueWatchingCard`, listens to `_animeLibraryStream` seeded synchronously by `offlineStorageController.getAnimeLibrarySync()`, groups items by `_historyDayLabel(milliseconds)` (Today, Yesterday, This Week, Earlier), and supports per-card dismissal (`_RemovableHistoryCard`) or bulk clearing (`_showClearAllHistoryDialog`).
- **Scroll Hysteresis (`ScrollAwareAppBarMixin._handleScroll`)**: Forces `isAppBarVisible.value = true` when `offset <= 0`, ignores bounce events when `offset >= maxScrollExtent`, and toggles visibility only after `|currentOffset - _previousScrollOffset| > _scrollThreshold`.

### 5. Reader Tap-Zone Persistence (`lib/repositories/tap_zone_repository.dart`)
Four independent reading-mode grids (`getPagedLayout`, `getPagedVerticalLayout`, `getWebtoonLayout`, `getWebtoonHorizontalLayout`) load JSON strings via `_loadLayout(TapZoneKeys)`. Any missing key or `TapZoneLayout.fromJsonString` parse exception returns `null`, falling back deterministically to mode-specific defaults (such as `TapZoneLayout.defaultPagedVertical` and `TapZoneLayout.defaultWebtoonHorizontal`). Boolean mode flags (`getTapZonesEnabled`, `getActiveIsWebtoon`, `getActiveIsVertical`) persist alongside the layouts.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Files & Build Parameters

| File | Scope & Key Settings |
|---|---|
| `pubspec.yaml` | Package `mangananox`, version `3.4.0+40`, bundled Poppins fonts, GLSL `thanos_snap_effect` shader, `.env` asset, `flutter_native_splash` disabled in favor of animated logo, `flutter_launcher_icons` enabled for Windows 256px, `inno_bundle` ID `8fbd47cb-d6e1-5343-a9f6-61661647c94c` |
| `firebase.json`, `lib/firebase_options.dart` | Firebase project `anymex-ryan7` with per-platform App IDs for Android, iOS, macOS, Web, and Windows |
| `analysis_options.yaml` | Inherits `package:flutter_lints/flutter.yaml`; silences `deprecated_member_use` and `avoid_print` |
| `android/build.gradle`, `android/settings.gradle` | `compileSdkVersion 36`, `buildToolsVersion "36.0.0"`, Java 11, Kotlin `2.2.0`, forced `io.flutter` `flutter_embedding` `1.0.0-ef0cd000916d64fa0c5d09cc809fa7ad244a5767`, JitPack and Flutter Maven repos |
| `ios/PodFile`, `macos/Podfile` | iOS `16.0` platform, `use_frameworks!`, `use_modular_headers!`, pod deployment target `15.0` |
| `linux/CMakeLists.txt`, `windows/CMakeLists.txt` | Linux binary `mangananox`, GTK ID `com.xvanngab.mangananox`, relative `lib` RPATH, `-Wall -Werror`, `-O3` release optimization |
| `app_config_backup.json`, `repo/config.json`, `devtools_options.yaml`, `.fvmrc`, `web/manifest.json`, `.github/release-drafter.yml`, `.github/FUNDING.yml` | App identity backup, sideloading feed config (`tint_colour: 71717A`), DevTools extension config, FVM pin, PWA manifest, release drafting |

### Error Taxonomy & Boundary Edge Cases
- **Top-Level Guarding**: `runZonedGuarded` in `lib/main.dart` catches uncaught async errors; `safeCall` isolates each startup subsystem so non-critical service failures (such as Discord RPC or analytics) never block app launch.
- **Storage & Deserialization Faults**: `Database.init()` catches Isar open failures and recovers stale `MangananoX.isar.lock` files; `KvHelper.get<T>` logs missing keys via `Logger.e` and returns `defaultVal` (or `null as T`); `TapZoneRepository._loadLayout` swallows corrupted JSON and restores default grids.
- **Platform & Bounds Guards**: `DefaultFirebaseOptions.currentPlatform` throws `UnsupportedError` on Linux (callers must skip Firebase init on Linux); `LogoAnimationType.fromIndex` clamps invalid indices to `bottomToTop`; `_FilterScreenState` clamps `_mobileSelectedIndex` when users disable tabs; `ScrollAwareAppBarMixin` ignores overscroll past `maxScrollExtent`; `capitalize` in `lib/constants/contants.dart` indexes `word[0]` without an emptiness guard and throws `RangeError` if given `""` (reimplementations should guard empty input).
- **Network & Auth Guards**: `getAiRecommendations` aborts with a snackbar prompt when username is empty; `CommentumService` traps non-200 HTTP responses and network exceptions without crashing UI threads; `linux/main.cc` pins `LC_ALL=C` to prevent native mpv crashes under non-English locales.

### Packaging & Deployment Matrix
- **Android**: Split-per-ABI release APKs (`ARM64`, `ARMEABI`, `x86_64`) plus `Universal` APK; GitHub Actions builds Android artifacts automatically on every push to `main`.
- **Windows**: Portable ZIP (`mangananox.exe`), Inno Setup installer (`inno_bundle`), Scoop bucket, and Chocolatey package.
- **Linux**: AppImage, Fedora RPM, and Arch AUR (`mangananox-bin`).
- **macOS**: Intel and Apple Silicon DMG bundles.
- **iOS**: Signed `.ipa` generated with `scripts/sign-ipa.sh` and published to AltStore, Feather, and SideStore via `repo/update_source.py` and `repo/source.json`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Codegen, and Verification Commands
Prerequisites: Flutter `3.41.6` (`.fvmrc`), Dart SDK `>=3.4.4`, Rust toolchain, platform SDKs (Android SDK 36 + JDK 11, Xcode + CocoaPods for Apple targets, GTK + CMake for Linux, Visual Studio C++ + libtorrent setup for Windows), and a populated `.env` file.

```bash
# Install dependencies and generate Isar schemas
flutter pub get
dart run build_runner build --delete-conflicting-outputs

# Windows libtorrent prerequisite (PowerShell)
pwsh -File scripts/setup_libtorrent_windows.ps1

# Static analysis and test execution
flutter analyze
flutter test

# Platform release builds
flutter build apk --release --split-per-abi
flutter build windows --release
flutter build linux --release
flutter build macos --release

# Update iOS sideloading source manifest
python3 repo/update_source.py
```

### Ordered Reimplementation Roadmap
1. **Scaffold & Persistence**: Create the Flutter project (`pubspec.yaml`), implement `Database` with Isar lock recovery (`lib/database/database.dart`), define `KeyValue`, `OfflineMedia`, and `CustomList` Isar schemas, and implement `KvHelper` (`lib/database/kv_helper.dart`) with JSON envelope encoding and `num`-to-`double` coercion.
2. **Native Runners & Bootstrap**: Configure Android Gradle (`android/build.gradle`, `android/settings.gradle`), iOS (`ios/PodFile`), Linux `LC_ALL=C` (`linux/main.cc`, `linux/CMakeLists.txt`), and Windows single-instance deep-link handoff (`windows/runner/main.cpp`), then build `lib/main.dart` with bounded `imageCache`, `safeCall`, `MyHttpoverrides`, and `DefaultFirebaseOptions`.
3. **Theming & Core UI Utilities**: Implement `ThemeProvider` (`lib/controllers/theme.dart`) with default monochrome, dynamic wallpaper, custom hex seed, OLED, and immersive bar syncing, alongside `ScrollAwareAppBarMixin`, `LogoAnimationType`, `NestedHeader`, and `maxMobileWidth`.
4. **Auth, Trackers & Extensions**: Build GetX controllers (`ServiceHandler`, `MalService`, AniList and Simkl OAuth via `flutter_web_auth_2`, `OfflineStorageController`, `CacheController`, `DownloadController`, `WatchLaterController`, `SkipProfileService`, `CloudflareTokenService`) and integrate `anymex_extension_runtime_bridge`.
5. **Navigation Shell & Home**: Implement `_StartupExperience`, `FilterScreen` (responsive 120px desktop rail, reorderable tabs, mobile `PopScope` Home redirect, Escape fullscreen handler), `HomePage` (continue-watching stream and recency bucketing), and `OtherFeaturesPage`.
6. **Playback, Reader & Discovery**: Integrate `media_kit` playback, manga and webtoon reader backed by `TapZoneRepository` (`lib/repositories/tap_zone_repository.dart`), `getAiRecommendations` with `RecommendationCache` (`lib/ai/animeo.dart`), and `CommentumService` (`lib/services/commentum_service.dart`).
7. **Packaging & Distribution**: Wire `hook/build.dart`, `inno_bundle`, `scripts/sign-ipa.sh`, `scripts/rename_app.sh`, and `repo/update_source.py` to publish multi-platform builds and `repo/source.json`.

### Grounded Source Provenance
- **Inspectable Repository Paths**: `.fvmrc`, `.gitattributes`, `.github/FUNDING.yml`, `.github/release-drafter.yml`, `.gitignore`, `.metadata`, `README.md`, `analysis_options.yaml`, `android/build.gradle`, `android/settings.gradle`, `app_config_backup.json`, `devtools_options.yaml`, `firebase.json`, `github_assets/links.json`, `hook/build.dart`, `ios/PodFile`, `lib/ai/animeo.dart`, `lib/constants/contants.dart`, `lib/constants/dimensions.dart`, `lib/constants/themes.dart`, `lib/controllers/theme.dart`, `lib/database/database.dart`, `lib/database/kv_helper.dart`, `lib/firebase_options.dart`, `lib/main.dart`, `lib/mixins/scroll_aware_app_bar_mixin.dart`, `lib/models/logo_animation_type.dart`, `lib/repositories/tap_zone_repository.dart`, `lib/screens/home_page.dart`, `lib/screens/other_features.dart`, `lib/services/commentum_service.dart`, `linux/CMakeLists.txt`, `linux/main.cc`, `linux/my_application.cc`, `linux/my_application.h`, `linux/runner/main.cc`, `macos/Podfile`, `package_manager.dart`, `pubspec.yaml`, `repo/config.json`, `repo/source.json`, `repo/update_source.py`, `scripts/rename_app.sh`, `scripts/setup_libtorrent_windows.ps1`, `scripts/sign-ipa.sh`, `version_manager.dart`, `web/index.html`, `web/manifest.json`, `windows/CMakeLists.txt`, `windows/runner/main.cpp`.
- **Grounded Symbols**: `MyHttpoverrides`, `MyCustomScrollBehavior`, `initDeepLinkListener`, `safeCall`, `main`, `_initializeGetxController`, `MainApp`, `_MainAppState._handleKeyEvent`, `_StartupExperience`, `FilterScreen`, `_FilterScreenState._getNavTabs`, `_FilterScreenState._buildDesktopLayout`, `_FilterScreenState._buildAndroidLayout`, `SendAppLinkToInstance`, `wWinMain`, `DefaultFirebaseOptions.currentPlatform`, `Database._openIsar`, `Database.init`, `Database.requestPermission`, `Database.getDatabaseDirectory`, `Database.initDB`, `KvHelper.get`, `KvHelper.set`, `KvHelper.remove`, `ThemeProvider`, `ThemeProvider.loadDynamicTheme`, `ThemeProvider.setCustomSeedColor`, `ThemeProvider.syncStatusBar`, `ThemeProvider._updateTheme`, `ThemeProvider.clearCache`, `capitalize`, `RecommendationCache`, `AnimeSproutOptions.toQueryParams`, `getAiRecommendations`, `loadNextPage`, `_buildTrackedIdSet`, `_fetchAnimeSproutRecommendations`, `_getAnilistIdFromMal`, `_fetchNativeRecommendations`, `_fetchAnilistRecommendations`, `_fetchMalRecommendations`, `CommentumService.fetchComments`, `CommentumService.createComment`, `CommentumService.parseYear`, `CommentumService.editComment`, `CommentumService.deleteComment`, `CommentumService.voteComment`, `TapZoneRepository`, `TapZoneRepository._loadLayout`, `HomePage`, `_HomePageState._buildContinueWatchingSection`, `_HomePageState._historyDayLabel`, `_RemovableHistoryCard`, `ImageButton`, `OtherFeaturesPage`, `NestedHeader`, `_FeatureCard`, `ScrollAwareAppBarMixin`, `LogoAnimationType.fromIndex`.