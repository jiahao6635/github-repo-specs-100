# HyperVon/new-kraken-rebalancer — Reimplementation Specification

- **Rank**: 16
- **Repository**: `HyperVon/new-kraken-rebalancer`
- **URL**: https://github.com/HyperVon/new-kraken-rebalancer
- **Commit / Snapshot**: `1c033481e397c9059ae4f982923deee09a9ccf25` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`HyperVon/new-kraken-rebalancer` is a self-hosted, autonomous cryptocurrency portfolio rebalancing service for the Kraken exchange (https://www.kraken.com/). It continuously evaluates portfolio holdings against user-defined target weights—including a fixed percentage target for USD cash whose dollar target scales dynamically with total portfolio value—and automatically executes market orders whenever absolute weight drift breaches a configured threshold.

Core capabilities include:

- **Autonomous drift rebalancing and smart fiat correction**: detects single-asset or portfolio drift and handles fiat-only triggers (such as cash deposits or withdrawals) by deploying new USD or trimming overweight holdings while enforcing a minimum USD order size.
- **Safety modes and live order journal**: supports offline exchange simulation (requiring no Kraken credentials), dry-run calculation mode, exclusive data-directory ownership locking, and a SQLite JDBC execution journal for tracking live order intents.
- **Hot-reload web dashboard**: serves an HTMX and Server-Sent Events (SSE) interface rendered with `kotlinx.html` and `kotlin-css-jvm`, backed by a Kotlin JS browser controller for sortable tables, live data age, order-intent reconciliation drafts, an in-memory 2,880-cycle trend history, recent activity filtering, and live settings updates without restart.

**Explicit non-goals**: the system does not forecast prices, generate trading signals, recommend asset allocations, guarantee returns, eliminate trading risk, or compute tax liabilities. Optional AI-assistant configuration and MCP utilities in the repository are strictly development-time aids outside application runtime.

## 2. Tech Stack, Runtime, and Dependencies

The project is a Kotlin Multiplatform (JVM and JS) monorepo built with Gradle 9.8.2 (`gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.properties`, `gradle.properties`) and targeting a JDK 25 JVM toolchain (`backend/build.gradle.kts`). Authoritative versions come from `gradle/libs.versions.toml` and `package.json`.

| Layer | Technology and Version | Grounded Role |
| --- | --- | --- |
| Language and Codegen | Kotlin `2.4.21`, KSP `2.3.14`, SnakeYAML `2.7` | Multiplatform JVM and JS code, compile-time API mappers and YAML string catalogs |
| Backend HTTP and DI | Ktor `3.6.1` (Netty server, CIO client), Koin `4.2.2` | Embedded web server, SSE, HTML builder, async Kraken REST client, dependency injection |
| Serialization and Async | Jackson BOM `2.22.4` (Kotlin, JSR-310), `kotlinx-coroutines` `1.11.0` | JSON config and API payloads, structured concurrency and worker lifecycle |
| Persistence and Logging | `sqlite-jdbc` `3.54.1.0`, `logback-classic` `1.6.8` | SQLite execution journal, console and rolling file logging (`logback-debug.xml`) |
| Web UI and Styling | `kotlin-css-jvm` `2026.11.3`, `ktor-server-html-builder`, HTMX, Kotlin JS | Server-rendered HTML fragments, typed CSS, Webpack and Karma client bundle |
| Testing and Quality | Kotest `6.2.7`, MockK `1.14.12`, JaCoCo, Spotless `8.11.0`, ktlint `1.8.0` | JUnit 5 JVM specs, Karma JS browser specs, strict coverage and formatting gates |
| Dev Tooling (`package.json`) | Playwright `^1.65.1`, `markdownlint-cli` `^0.50.0`, MCP server packages | Browser QA, Markdown linting (`.markdownlint.json`), optional developer MCP servers |

Root `build.gradle.kts` also enforces Yarn security floor resolutions for the JS toolchain (`webpack`, `webpack-dev-server`, `webpack-dev-middleware`, `serialize-javascript`, `uuid`, `diff`, `fast-uri`, `body-parser`, `launch-editor`, `follow-redirects`, `glob`, `minimatch`, `qs`, `engine.io`, `brace-expansion`, `js-yaml`, `shell-quote`, `source-map-js`, `proxy-addr`, `compression`).

## 3. Architecture, Directory Layout, and Module Structure

`settings.gradle.kts` defines `rootProject.name = "kraken-bot"` with five Gradle subprojects (`group = "com.gemini"`, `version = "0.0.1-SNAPSHOT"`). Compile-time KSP processors in `:codegen` generate typed API mappers for `:engine` and YAML-backed UI string constants for `:common`. The `:backend` JVM service depends on `:common` and `:engine`, embeds the compiled `:frontend-js` bundle via `:backend:copyJsBundle`, and serves server-rendered HTMX views paired with revision-only SSE notifications.

| Subproject or Area | Grounded Repository Paths | Responsibilities |
| --- | --- | --- |
| Root Build and Launchers | `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml`, `gradlew`, `gradlew.bat`, `start.sh`, `start.bat`, `package.json` | Aggregate `build`, `check`, and `run` tasks; Spotless formatting; Yarn security overrides; OS startup scripts |
| Shared Contracts (`:common`) | `common/build.gradle.kts`, `common/src/commonMain/kotlin/com/gemini/krakenbot/codegen/GenerateStringConstants.kt` | Multiplatform constants (`Asset`, `Routes`, `HttpWire`, `HtmlIds`, `HtmlAttrs`, `HtmlEvents`, `CssClass`, `FormFields`, `RecentActivityText`, `ViewText`) and YAML string catalog trigger |
| Compile-Time Codegen (`:codegen`) | `codegen/build.gradle.kts`, `codegen/src/main/kotlin/com/gemini/krakenbot/codegen/processor/ApiMapperProcessor.kt` | JVM-only KSP processors generating API mappers and string constants using `codegenResourceRoot` |
| Calculation Library (`:engine`) | `engine/build.gradle.kts`, `engine/src/main/kotlin/com/gemini/krakenbot/codegen/GenerateApiMapper.kt` | Pure Kotlin JVM portfolio drift and rebalance calculation library with independent JaCoCo gates |
| Backend Server (`:backend`) | `backend/build.gradle.kts`, `backend/src/main/kotlin/com/gemini/krakenbot/KrakenRebalancerApplication.kt`, `backend/src/main/kotlin/com/gemini/krakenbot/config/AppModule.kt`, `backend/src/main/kotlin/com/gemini/krakenbot/config/DataDirectoryConfig.kt`, `backend/src/main/kotlin/com/gemini/krakenbot/view/component/OverviewGridComponent.kt`, `backend/src/test/kotlin/com/gemini/krakenbot/view/component/OverviewGridComponentTest.kt` | Ktor Netty server, Koin DI, exclusive data-dir lock, SQLite execution journal, rebalancing worker, Kraken CIO client, `kotlinx.html` components |
| Browser Client (`:frontend-js`) | `frontend-js/build.gradle.kts`, `frontend-js/src/jsMain/kotlin/main.kt`, `frontend-js/src/jsMain/kotlin/Dashboard.kt`, `frontend-js/src/jsMain/kotlin/Settings.kt`, `frontend-js/src/jsMain/kotlin/DomExtensions.kt`, `frontend-js/webpack.config.d/sourcemap-filter.js`, `frontend-js/karma.config.d/console-capture.js` | HTMX error-swap gating, intent draft preservation, table sorting, data-age ticker, recent activity state machine, settings form dirty and undo controller |
| JS Browser Tests | `frontend-js/src/jsTest/kotlin/DashboardTest.kt`, `frontend-js/src/jsTest/kotlin/MainTest.kt`, `frontend-js/src/jsTest/kotlin/SettingsTest.kt`, `frontend-js/src/jsTest/kotlin/TestDomBuilders.kt` | Kotest `StringSpec` browser suites running on Karma with DOM fixtures |
| Config, Docs, and CI | `rebalancer-config-template.json`, `logback-debug.xml`, `README.md`, `docs/ALGORITHM.md`, `docs/FLOWS.md`, `docs/USER_GUIDE.md`, `docs/EVALUATION.md`, `docs/AGENTIC_DEVELOPMENT.md`, `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`, `.github/workflows/dependency-submission.yml`, `.github/dependabot.yml` | Configuration template, debug Logback profile, architecture and user documentation, automated CI and security workflows |
| Optional Dev Harness | `.cline/mcp/quota-server/index.js`, `.cline/mcp/quota-server/package.json`, `.cursor/mcp.json`, `.kilo/kilo.json`, `.pi/settings.json`, `AGENTS.md`, `CLAUDE.md`, `opencode.jsonc`, `.agents/AGENTS.md`, `.agents/scripts/validate_skills.py` | Non-runtime developer agent guidance and local `quota_check` MCP server |

## 4. Entry Points and Execution Flow

### Backend JVM Entry Point and Lifecycle

`backend/build.gradle.kts` configures `com.gemini.krakenbot.KrakenRebalancerApplicationKt` as the application main class (`workingDir` pinned to the repository root so `rebalancer-config.json` resolves consistently). Execution flows as follows:

1. **Ownership Lock**: `main(args: Array<String>)` in `backend/src/main/kotlin/com/gemini/krakenbot/KrakenRebalancerApplication.kt` calls `DataDirectoryConfig.acquireOwnership().use { runApplication(args) }`, holding an exclusive filesystem lock on the data directory for the process lifetime.
2. **Data Directory and DI Bootstrap**: `runApplication` ensures the data directory via `DataDirectoryConfig.ensureDataDirectory()`, starts Koin using definitions in `backend/src/main/kotlin/com/gemini/krakenbot/config/AppModule.kt` (configuring Jackson `ObjectMapper`, `APPLICATION_SCOPE_QUALIFIER`, `PortfolioManager`, `OrderIntentService`, exchange clients, and views), and constructs `KrakenRebalancerApplicationLifecycle`.
3. **Journal, Server, and Worker Startup**:
   - `KrakenRebalancerApplicationLifecycle.initializeJournal(initialize)` initializes the SQLite execution journal at `DataDirectoryConfig.executionDatabasePath()`.
   - `createServer(objectMapper)` builds a Ktor Netty `EmbeddedServer` bound to the IPv6 dual-stack wildcard socket (accepting both IPv6 and IPv4-mapped clients on dual-stack kernels) with content negotiation, Jackson serialization, compression, caching and conditional headers, CORS, status pages, SSE, HTML builder, and Koin integration.
   - `attachServer(server)` registers the server with lifecycle management, and `startWorker()` launches the autonomous rebalancing loop coroutine inside `applicationScope`.
4. **Rebalance Cycle Execution**: On each iteration (paced by `settings.loopDelaySeconds`), the worker reads current balances and ticker prices (live Kraken REST API or offline simulator), computes target weights and drift via `:engine`, executes or simulates eligible market orders while recording order intents in SQLite, appends the cycle to the in-memory trend buffer, and emits a revision event on the dashboard SSE stream.
5. **Graceful Shutdown**: `KrakenRebalancerApplicationLifecycle.shutdown()` stops the HTTP server and calls `joinRebalancingWorker(workerJob, hasPendingSubmissions, hasUnresolvedOrderIntents)` to wait cleanly for active order submissions and unresolved intents before releasing the data directory ownership lock.

### Frontend Browser Entry Point

`main()` in `frontend-js/src/jsMain/kotlin/main.kt` executes on script load:

1. Exposes dashboard and settings handlers to HTML attributes via `registerDashboardGlobals()` (`Dashboard.kt`) and `registerSettingsGlobals()` (`Settings.kt`).
2. Registers document-level listeners for `HtmlEvents.HTMX_AFTER_SWAP` (running `updateAge()`, `reapplySort()`, conditional `initSettings()`, and `revealFormError()`), `HtmlEvents.HTMX_BEFORE_REQUEST` (clearing stale settings errors when `shouldClearSettingsError` matches), and HTMX error-swap gating (`shouldSwapRenderedError`).
3. Calls `initOnLoad()` on DOM readiness to initialize data-age display and table sorting.

### Auxiliary Developer Entry Point

`.cline/mcp/quota-server/index.js` runs as a standalone Node.js stdio MCP process exposing a single `quota_check` tool for inspecting developer provider quota (not invoked by the trading application).

## 5. Core Data Models, Schemas, and State

### Runtime Configuration Schema

Derived from `rebalancer-config-template.json` and loaded at runtime from `rebalancer-config.json` in the repository root:

```json
{
  "kraken": {
    "apiKey": "sample-kraken-api-key",
    "privateKey": "sample-base64-private-key"
  },
  "settings": {
    "loopDelaySeconds": 60,
    "deviationTriggerPercent": 5.0,
    "minimumOrderSizeUSD": 5.0,
    "dryRun": true,
    "simulation": false,
    "qualityScores": {}
  },
  "allocations": [
    { "symbol": "BTC", "targetPercent": 50, "color": "#fbbf24" },
    { "symbol": "ETH", "targetPercent": 45, "color": "#a78bfa" },
    { "symbol": "USD", "targetPercent": 5, "color": "#94a3b8" }
  ]
}
```

**Configuration Invariants**:

- `allocations` target percentages must sum to exactly `100.0` (enforced client-side in `updateAllocationTotal()` and server-side on `Routes.SETTINGS` submission).
- Asset symbols are uppercase, match `SYMBOL_REGEX`, and are deduplicated after alias canonicalization (`BTC` and `XBT` are equivalent; `DOGE` and `XDG` are equivalent).
- `USD` allocation weight stays fixed as a percentage; its dollar target is recalculated each cycle from total portfolio valuation.
- `simulation: true` permits operation without valid `kraken.apiKey` or `kraken.privateKey`; `dryRun: true` computes orders on the active backend without submitting trades.

### Backend Persistent and In-Memory State

- **Data Directory and Locking (`DataDirectoryConfig`)**: `resolveDataDirectory()` locates the persistent data folder; `executionDatabasePath()` resolves the SQLite execution journal file inside it. Initialization uses an exclusive file channel lock (`withInitializationLock`) plus a sentinel marker (`INITIALIZATION_MARKER_FILE`) so incomplete initialization is detected and finished by `initializeUnlocked`. Process-wide exclusivity is enforced via `acquireOwnership(): AutoCloseable`.
- **SQLite Execution Journal**: Stores live order intents and reconciliation state (`ORDER_INTENT_STATE`, transaction ID, evidence) managed by `OrderIntentService`. Shutdown probes `hasPendingSubmissions()` and `hasUnresolvedOrderIntents()` before terminating.
- **In-Memory Cycle History**: Retains up to 2,880 same-source completed cycles per application run (~24 hours at default cadence) for dashboard time-spaced trend charts, resetting cleanly when switching data sources (such as live versus simulation).

### Frontend State Models

Defined in `frontend-js/src/jsMain/kotlin/Dashboard.kt` and `frontend-js/src/jsMain/kotlin/Settings.kt`:

```kotlin
private data class IntentDraft(val state: String, val txid: String, val evidence: String)
private data class IntentFocus(val id: String, val name: String, val start: Int?, val end: Int?)
private data class IntentSwap(val target: Element, val drafts: Map<String, IntentDraft>, val focus: IntentFocus?)

internal data class RecentActivityItem(
    val cycleId: String, val occurredAt: Double, val mode: String,
    val outcome: String?, val actions: List<String>, val displayedActions: List<String> = emptyList(),
)
internal data class RecentActivityUiState(
    var sourceId: String? = null, var items: List<RecentActivityItem> = emptyList(),
    var filter: String = RecentActivityText.FILTER_VALUE_ALL, var query: String = "",
)

private data class RemovedAllocation(val row: Element, val container: Element, val index: Int, val symbol: String)
private data class FailedSettingsFormRestoration(val allocationRows: List<Element>, val removedAllocation: RemovedAllocation?)
private data class SubmittedSettingsSnapshot(
    val requestId: Long, val values: String, val form: HTMLFormElement,
    val formValues: String, val modeLabel: String, val removedAllocation: RemovedAllocation?,
)
private data class SubmittedPreview(
    val requestId: Long, val form: HTMLFormElement, val values: String, val formValues: String, val saveGeneration: Long,
)
```

Shared symbolic constants in `:common` (`Asset`, `PrecisionConstants`, `StreamStatus`, `ActivityClassification`, `AllocationEditor`, `ChartProps`, `CssClass`, `DataSort`, `FormFields`, `HealthStatusKeys`, `HtmlAttrs`, `HtmlEvents`, `HtmlIds`, `HtmlQueries`, `HtmlTags`, `HtmxAttrs`, `HttpWire`, `RecentActivityText`, `Routes`, `ViewText`) guarantee compile-time alignment between server-rendered `kotlinx.html` markup (`OverviewGridComponent.kt` and sibling components) and Kotlin JS selectors. `DomExtensions.kt` enforces typed CSS class manipulation via `DOMTokenList.remove`, `DOMTokenList.toggle`, and `DOMTokenList.contains` accepting `CssClass`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP, HTMX, and SSE Endpoints

The embedded Ktor Netty server listens on the dual-stack IPv6 wildcard address (illustrated below using local host `http://localhost:8080`). Concrete route constants are shared between server and client in `:common` via `Routes`.

| Method and Endpoint | Wire Contract and Response Behavior |
| --- | --- |
| `GET http://localhost:8080/api/dashboard/updates` | Ktor SSE stream emitting revision-only events that trigger HTMX dashboard fragment refreshes |
| `GET http://localhost:8080/fragments/dashboard` (`Routes.FRAGMENT_DASHBOARD`) | Returns server-rendered HTML fragment for portfolio overview, sortable table, trend data, recent activity, and order-intent forms; also polled by `refreshModePlateAfterSave` with `swap: 'none'` |
| `POST http://localhost:8080/settings` (`Routes.SETTINGS`) | Hot-reloads configuration. On `200`, returns JSON containing `publicationPending` (boolean), `activeMode` (string), and `savedAt` (string). On `403`, `409`, or `422`, returns an HTML error fragment tagged with `X-Rebalancer-Error-Fragment` equal to `HttpWire.SETTINGS_FORM_ERROR_FRAGMENT` |
| `POST` targeting `Routes.FRAGMENT_SETTINGS_ALLOCATIONS_PREVIEW` | Evaluates draft allocation changes and returns a rendered preview HTML fragment; clears prior settings error banners on dispatch (`shouldClearSettingsError`) |
| `POST` from `form[data-intent-id]` (`HtmlAttrs.DATA_INTENT_ID`) | Submits operator reconciliation for an ambiguous order intent (`FormFields.ORDER_INTENT_STATE`, transaction ID, evidence). On HTTP `400` to `499`, returns an HTML error fragment tagged with `X-Rebalancer-Error-Fragment` equal to `HttpWire.ORDER_INTENT_ERROR_FRAGMENT` |

### HTMX Error-Swap Protocol (`main.kt`, `MainTest.kt`)

Client-side `shouldSwapRenderedError(status, responseText, contentType, fragmentKind)` permits HTMX to swap non-2xx responses only when all three checks pass:

1. `status != null` and `responseText` is non-blank.
2. Response `Content-Type` (prefix before `;`, trimmed, case-insensitive) equals `HTML_CONTENT_TYPE`.
3. Response header `X-Rebalancer-Error-Fragment` matches either `HttpWire.SETTINGS_FORM_ERROR_FRAGMENT` with status `422`, `409`, or `403`, or `HttpWire.ORDER_INTENT_ERROR_FRAGMENT` with status in `400..499`.

Session-expiration and CSRF token response headers are also processed during `HTMX_BEFORE_SWAP` (verified by `MainTest.dispatchBeforeSwap`).

### Outbound Exchange API

- **Kraken REST API** (`https://api.kraken.com`): accessed asynchronously via `ktor-client-cio` with HMAC-SHA512 request signing authenticated by `kraken.apiKey` and `kraken.privateKey`. Fetches account balances and spot prices, and submits market orders when neither `dryRun` nor `simulation` suppresses live execution.

### CLI Scripts, Gradle Tasks, and npm Commands

- **Launchers**: `start.sh` (Unix) and `start.bat` (Windows; includes debug mode activating `-Dlogback.configurationFile=logback-debug.xml`) automatically build the fat JAR if absent and start the JVM server.
- **Gradle Tasks**: `run` (root delegate to `:backend:run`), `:backend:fatJar`, `build` (`:backend:build` and `:engine:build`), `check` (`:backend:check`, `:engine:check`, `:frontend-js:jsBrowserTest`), `spotlessCheck`.
- **npm Scripts (`package.json`)**: `lint:md`, `lint:kt`, `test:all`, `test:frontend`, `setup:playwright`.
- **Optional MCP Server**: `.cline/mcp/quota-server/index.js` exposes `quota_check` over stdio.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Autonomous Rebalancing and Smart Fiat Correction

Each worker cycle executes deterministically:

1. **Snapshot Acquisition**: Query current asset balances and USD spot prices from either the live Kraken REST API or the offline simulator (`simulation: true`), and load active hot-reloaded settings.
2. **Proportional Valuation**: Sum total portfolio value in USD across all tracked assets and USD cash. Compute each asset's current weight percentage and recalculate the USD target dollar value as `totalPortfolioUsd * usdTargetPercent / 100.0`.
3. **Drift Evaluation and Fiat Correction**:
   - Compute absolute percentage deviation `|currentPercent - targetPercent|` for every configured allocation.
   - If no allocation exceeds `settings.deviationTriggerPercent`, record a `NO_TRADE` cycle and skip order placement.
   - If only `USD` exceeds the deviation trigger (e.g., following a cash deposit or withdrawal), activate intelligent fiat correction: distribute surplus cash across underweight crypto assets or sell overweight crypto assets to restore target cash weight without unnecessary cross-asset churn.
   - Otherwise, compute standard sell-overweight and buy-underweight market orders toward configured targets.
4. **Order Filtering, Execution, and Publication**:
   - Drop candidate orders whose notional USD value is below `settings.minimumOrderSizeUSD`.
   - If `dryRun` is true, record intended orders without calling exchange order placement. Otherwise, persist order intents in the SQLite execution journal before submission, submit market orders, and record execution outcomes.
   - Append the completed cycle snapshot to the 2,880-entry same-source in-memory trend buffer and emit an SSE revision ping on `GET http://localhost:8080/api/dashboard/updates`.

### 2. Exclusive Data Directory Initialization and Safe Shutdown Drain

```kotlin
fun bootstrapAndShutdown(args: Array<String>) {
    DataDirectoryConfig.acquireOwnership().use {
        DataDirectoryConfig.ensureDataDirectory()
        lifecycle.initializeJournal { initSqliteSchema() }
        lifecycle.attachServer(createServer(objectMapper))
        lifecycle.startWorker()
        awaitShutdownSignal()
        lifecycle.shutdown()
    }
}

suspend fun drainWorker(workerJob: Job?) {
    joinRebalancingWorker(
        workerJob = workerJob,
        hasPendingSubmissions = { orderIntentService.hasPendingSubmissions() },
        hasUnresolvedOrderIntents = { orderIntentService.hasUnresolvedIntents() },
    )
}
```

Inside `DataDirectoryConfig.ensureDataDirectory`, `withInitializationLock` serializes first-run setup; if `INITIALIZATION_MARKER_FILE` exists from a previously interrupted initialization, `initializeUnlocked` resumes cleanup and schema setup before returning.

### 3. Dashboard HTMX Swap Preservation and Recent Activity State Machine (`Dashboard.kt`)

Because SSE triggers periodic HTMX replacements of the dashboard DOM, client state is explicitly captured before swap and restored afterward:

- **Order-Intent Drafts**: `captureIntentDrafts` queries every `form[data-intent-id]`, storing `IntentDraft` (`select` state, txid, evidence) and active element `IntentFocus` (id, name, caret `start` and `end`). After swap, `restoreIntentDrafts` rewrites matching fields and restores selection so background ticks never erase operator edits.
- **Sortable Table and Data Age**: `sortTable(header, colIdx, forceDir)` orders `<tr class="hoverable">` rows by `data-sort-value` (`DataSort`); `reapplySort()` and `updateAge()` run on `initOnLoad()` and every `HTMX_AFTER_SWAP`.
- **Recent Activity Feed**:
  1. `captureRecentActivityState()` reads currently expanded cycle IDs (`readOpenCycleIds`) and search selection.
  2. `restoreRecentActivityState()` reads `RecentActivityText.SOURCE_ID_ATTRIBUTE` and rendered items (`readRenderedRecentActivityItems`).
  3. If `sourceId` changed (e.g., switching between live and simulation), `resetRecentActivitySource` replaces history and auto-expands at most one active cycle (`renderedItems.filter(::hasActivity).take(1)`).
  4. If `sourceId` is unchanged, `mergeRecentActivityItems(existing, incoming)` merges history by `cycleId`, preserves previously opened `<details>` IDs, and auto-expands newly arrived cycles where `hasActivity(it)` is true.
  5. `filterRecentActivityItems(items, filter, query)` filters by category (`itemProblem`, `itemHasOrders`, or all) and search substring (`handleRecentActivitySearch`, `handleRecentActivityClick`), then `renderRecentActivity` rebuilds `<details>` nodes (`renderRecentActivityItem`, `renderRecentActivityAction`, `activityOrderSide`, `activityLocalTime`, `activityModeLabel`, `activityOutcomeLabel`) and updates filter buttons (`updateActivityFilterButtons`) and post-settle selection (`restoreRecentActivitySelectionAfterSettle`).

### 4. Settings Editor, Optimistic Concurrency, Undo, and Mode-Plate Sync (`Settings.kt`)

- **Asset Addition and Alias Canonicalization**: `addAssetRow()` trims and uppercases `#new-symbol-input`, validates against `SYMBOL_REGEX` (alerting `ViewText.INVALID_SYMBOL_ALERT` on mismatch), mirrors server-side alias canonicalization (`BTC` with `XBT`, `DOGE` with `XDG`) against `currentAllocationSymbols()`, selects an unused chart color via `pickColorForNewAsset()` from `currentAllocationColors()`, and appends the row.
- **Total Validation and Dirty Tracking**: `updateAllocationTotal()` sums all `targets` inputs (`Double.toFixed`), updates `#total-allocated-display` and `#allocation-feedback`, and gates `#save-button`. `updateSettingsState()` compares `settingsSnapshot(form)` (built via `StringBuilder.appendInputSnapshot`) against initial form state to toggle browser unload confirmation (`updateLeaveConfirmation`).
- **One-Step Removal Undo**: `removeAllocationRow(button)` caches `RemovedAllocation(row, container, index, symbol)` so `undoAllocationRemoval()` reinserts the exact DOM node at its previous index. `invalidateUndoOnSwap` and `clearAllocationUndo` clear stale undo state; if a settings save fails, `restoreUndoAfterFailedSave` restores rows and undo metadata using `FailedSettingsFormRestoration`.
- **In-Flight Save, Preview, and Mode-Plate Reconciliation**:
  - `captureSubmittedSettingsSnapshot` tags every form `POST` with a monotonic `requestId` and `saveGeneration`, creating `SubmittedSettingsSnapshot` or `SubmittedPreview`. Mode-plate refresh requests (`isModePlateRefreshRequest`) are tracked in `activeModePlateRefreshXhr` so superseded refreshes are aborted by `cancelActiveModePlateRefresh()`.
  - `restorePreviewDraft` discards or reconciles preview swaps against `saveGeneration` and `formReplacementSnapshot` so out-of-order preview responses never overwrite newer edits.
  - `handleSettingsSaveResponse` parses `publicationPending`, `activeMode`, and `savedAt`, updating `latestAcknowledgedSettingsRequestId` and calling `updateModePlate(activeMode)`. When `modePlateIsOutOfDate(submitted)` remains true (for example, while `publicationPending` is true), `refreshModePlateAfterSave` invokes `htmx.ajax("GET", Routes.FRAGMENT_DASHBOARD, { target: "body", swap: "none" })` and retries via `scheduleModePlateRefresh` until synchronized or superseded.

### 5. Compile-Time KSP Code Generation

`backend/build.gradle.kts` passes `codegenResourceRoot` (pointing to the `:common` resources directory) into `:codegen`. `ApiMapperProcessor` (`codegen/src/main/kotlin/com/gemini/krakenbot/codegen/processor/ApiMapperProcessor.kt`) processes `GenerateApiMapper` (`engine/src/main/kotlin/com/gemini/krakenbot/codegen/GenerateApiMapper.kt`) and `GenerateStringConstants` (`common/src/commonMain/kotlin/com/gemini/krakenbot/codegen/GenerateStringConstants.kt`), eliminating runtime YAML parsing and manual DTO mapping boilerplate.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Runtime Flags

| Mechanism | Source or Flag | Purpose and Behavior |
| --- | --- | --- |
| Portfolio Config | `rebalancer-config.json` (template: `rebalancer-config-template.json`) | Kraken credentials, cycle delay, deviation trigger, min order USD, `dryRun`, `simulation`, `qualityScores`, target allocations |
| JVM Launch Args | `-Xshare:off --enable-native-access=ALL-UNNAMED --sun-misc-unsafe-memory-access=allow` | Configured in `backend/build.gradle.kts` (`applicationDefaultJvmArgs`) and `README.md` for JDK 25 and native SQLite memory access |
| Debug Logging | `-Dlogback.configurationFile=logback-debug.xml` | Replaces packaged Logback config, keeps `CONSOLE` at `INFO`, enables `com.gemini.krakenbot.db.timing` at `DEBUG`, and writes rolling `rebalancer-debug.log` (50 MB max file, 5 backups, 250 MB cap) |
| KSP Resource Root | `codegenResourceRoot` KSP arg (`backend/build.gradle.kts`) | Locates YAML string catalog files in `:common` during compilation |
| Gradle Run Working Dir | `rootProject.projectDir` (`backend/build.gradle.kts`) | Ensures `:backend:run` resolves root `rebalancer-config.json` |

### Error Taxonomy and Edge Cases

- **Settings Validation and Conflict Errors (`403`, `409`, `422`)**: Swapped into the error banner only when `X-Rebalancer-Error-Fragment` equals `HttpWire.SETTINGS_FORM_ERROR_FRAGMENT` and response is HTML (`shouldSwapRenderedError`); scrolled into view by `revealFormError()`, while `restoreUndoAfterFailedSave` preserves operator rows and undo capability. Subsequent `POST` requests to `Routes.SETTINGS` or `Routes.FRAGMENT_SETTINGS_ALLOCATIONS_PREVIEW` clear prior error banners (`shouldClearSettingsError`).
- **Order Intent Reconciliation Errors (`400` to `499`)**: Swapped only when `X-Rebalancer-Error-Fragment` equals `HttpWire.ORDER_INTENT_ERROR_FRAGMENT` and HTML content type matches; scrolled into `#order-intent-feedback`.
- **Non-HTML or Unlabeled Errors**: Rejected by `shouldSwapRenderedError` to prevent injecting raw server stack traces or JSON payloads into HTMX DOM targets.
- **Concurrent Process Startup**: Blocked immediately by `DataDirectoryConfig.acquireOwnership()` so two instances cannot corrupt SQLite or place duplicate Kraken orders.
- **Interrupted Data Directory Setup**: Detected via `INITIALIZATION_MARKER_FILE` inside `ensureDataDirectory()` and healed atomically under `withInitializationLock`.
- **Asset Alias Collisions**: Canonicalizing `BTC` with `XBT` and `DOGE` with `XDG` on both client and server blocks duplicate entries for aliased Kraken tickers.
- **Build Parallelism Race**: Root `build.gradle.kts` orders `spotlessKotlin` via `mustRunAfter(":backend:copyJsBundle")` to satisfy Gradle 9 resource-copy validation.

### Packaging, CI, and Deployment

- Built as a self-contained Fat JAR via `:backend:fatJar` (archive base name `kraken-bot`, version `0.0.1-SNAPSHOT`), launched directly with Java 25 or through `start.sh` and `start.bat`.
- Continuous integration and supply-chain hardening are defined in `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`, `.github/workflows/dependency-submission.yml`, and `.github/dependabot.yml` (weekly Gradle and npm checks), complemented by root Yarn resolutions in `build.gradle.kts`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Lint, Test, and Run Commands

```bash
./gradlew spotlessCheck
./gradlew check
./gradlew :backend:fatJar
./gradlew run
npm run lint:md
```

- **Verification Gates**: `./gradlew check` executes `:backend:check` (Kotest, MockK, Ktor test host; JaCoCo 95% line and 85% branch), `:engine:check` (JaCoCo 95% line and 90% branch), and `:frontend-js:jsBrowserTest` (Karma browser specs with 90%, 80%, and 75% coverage thresholds, console capture via `frontend-js/karma.config.d/console-capture.js`, and sourcemap filtering via `frontend-js/webpack.config.d/sourcemap-filter.js`).
- **Quick Start**: Copy `rebalancer-config-template.json` to `rebalancer-config.json`, run `start.sh` or `start.bat` (or `./gradlew run`), and verify in `simulation: true` and `dryRun: true` modes before enabling live trading.

### Ordered Reimplementation Steps

1. **Scaffold Multi-Module Gradle Build**: Create `settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml`, and the five subprojects (`:common`, `:codegen`, `:engine`, `:backend`, `:frontend-js`) targeting JDK 25, Kotlin `2.4.21`, KSP `2.3.14`, and Spotless ktlint rules.
2. **Implement `:common` Contracts and `:codegen` KSP Processors**: Define shared UI, route, wire-header, and canonical asset constants (`Asset`, `Routes`, `HttpWire`, `HtmlIds`, `HtmlAttrs`, `CssClass`, `FormFields`, `RecentActivityText`) plus `GenerateStringConstants`, `GenerateApiMapper`, and `ApiMapperProcessor`.
3. **Implement Pure `:engine` Calculation Library**: Build deterministic portfolio valuation, proportional USD target recalculation, drift threshold detection, smart fiat-only correction, minimum USD order filtering, and unit tests meeting 95% line and 90% branch JaCoCo gates.
4. **Implement Persistence and Process Safety**: Build `DataDirectoryConfig` (`resolveDataDirectory`, `executionDatabasePath`, `ensureDataDirectory`, `acquireOwnership`, `withInitializationLock`) and the SQLite JDBC execution journal (`OrderIntentService`) with submission and unresolved-intent tracking.
5. **Implement `:backend` Server, Exchange Clients, and Lifecycle**: Wire Koin DI (`AppModule.kt`), Jackson `ObjectMapper`, Ktor CIO Kraken HMAC-SHA512 client, offline exchange simulator, `PortfolioManager`, `KrakenRebalancerApplicationLifecycle`, `createServer`, `joinRebalancingWorker`, SSE revision emitter, `kotlinx.html` plus `kotlin-css-jvm` views (`OverviewGridComponent.kt`), and hot-reload settings endpoints.
6. **Implement `:frontend-js` Browser Controllers**: Implement `DomExtensions.kt`, `main.kt` (`shouldSwapRenderedError`, `shouldClearSettingsError`, `revealFormError`), `Dashboard.kt` (intent draft preservation, sortable table, age updater, recent activity state machine), and `Settings.kt` (total validation, alias-aware asset addition, single-step undo, dirty tracking, out-of-order save and preview guards, mode-plate polling). Wire `:backend:copyJsBundle`.
7. **Add Verification Suites and Launchers**: Implement JVM Kotest specs (`OverviewGridComponentTest.kt` and service suites), JS Karma specs (`DashboardTest.kt`, `MainTest.kt`, `SettingsTest.kt`, `TestDomBuilders.kt`), `logback-debug.xml`, `start.sh`, `start.bat`, and CI workflows.

### Grounded Source Provenance

- **Build, Config, and Scripts**: `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml`, `gradle/wrapper/gradle-wrapper.properties`, `gradlew`, `gradlew.bat`, `backend/build.gradle.kts`, `codegen/build.gradle.kts`, `common/build.gradle.kts`, `engine/build.gradle.kts`, `frontend-js/build.gradle.kts`, `package.json`, `rebalancer-config-template.json`, `logback-debug.xml`, `.markdownlint.json`, `.editorconfig`, `.gitignore`, `start.sh`, `start.bat`.
- **Backend and Codegen Sources**: `backend/src/main/kotlin/com/gemini/krakenbot/KrakenRebalancerApplication.kt` (`main`, `runApplication`, `createServer`, `joinRebalancingWorker`, `KrakenRebalancerApplicationLifecycle`, `initializeJournal`, `attachServer`, `shutdown`, `startWorker`), `backend/src/main/kotlin/com/gemini/krakenbot/config/DataDirectoryConfig.kt` (`DataDirectoryConfig`, `resolveDataDirectory`, `executionDatabasePath`, `initializeDataDirectory`, `ensureDataDirectory`, `acquireOwnership`, `initializeUnlocked`, `withInitializationLock`), `backend/src/main/kotlin/com/gemini/krakenbot/config/AppModule.kt`, `backend/src/main/kotlin/com/gemini/krakenbot/view/component/OverviewGridComponent.kt`, `backend/src/test/kotlin/com/gemini/krakenbot/view/component/OverviewGridComponentTest.kt`, `codegen/src/main/kotlin/com/gemini/krakenbot/codegen/processor/ApiMapperProcessor.kt`, `common/src/commonMain/kotlin/com/gemini/krakenbot/codegen/GenerateStringConstants.kt`, `engine/src/main/kotlin/com/gemini/krakenbot/codegen/GenerateApiMapper.kt`.
- **Frontend Sources and Tests**: `frontend-js/src/jsMain/kotlin/main.kt` (`main`, `initOnLoad`, `shouldSwapRenderedError`, `shouldClearSettingsError`, `revealFormError`), `frontend-js/src/jsMain/kotlin/Dashboard.kt` (`registerDashboardGlobals`, `IntentDraft`, `IntentFocus`, `IntentSwap`, `captureIntentDrafts`, `restoreIntentDrafts`, `updateAge`, `reapplySort`, `sortTable`, `RecentActivityItem`, `RecentActivityUiState`, `mergeRecentActivityItems`, `filterRecentActivityItems`, `captureRecentActivityState`, `restoreRecentActivityState`, `restoreRecentActivitySelectionAfterSettle`, `restoreRecentActivitySelection`, `resetRecentActivityClientState`, `resetRecentActivitySource`, `handleRecentActivitySearch`, `handleRecentActivityClick`, `renderRecentActivity`, `renderRecentActivityItem`, `renderRecentActivityAction`, `updateActivityFilterButtons`, `readRenderedRecentActivityItems`, `readOpenCycleIds`, `recentActivityRoot`, `appendActivityText`, `outcomeCode`, `activityOutcomeLabel`, `activityModeLabel`, `itemHasOrders`, `hasActivity`, `itemProblem`, `activityOrderSide`, `activityLocalTime`), `frontend-js/src/jsMain/kotlin/Settings.kt` (`RemovedAllocation`, `FailedSettingsFormRestoration`, `initSettings`, `registerSettingsGlobals`, `captureSubmittedSettingsSnapshot`, `settingsModeLabel`, `updateAllocationTotal`, `addAssetRow`, `removeAllocationRow`, `undoAllocationRemoval`, `clearAllocationUndo`, `invalidateUndoOnSwap`, `pickColorForNewAsset`, `currentAllocationColors`, `currentAllocationSymbols`, `initializeSettingsForm`, `updateSettingsState`, `settingsSnapshot`, `previewSnapshot`, `formReplacementSnapshot`, `appendInputSnapshot`, `updateLeaveConfirmation`, `handleSettingsSaveResponse`, `restoreUndoAfterFailedSave`, `restorePreviewDraft`, `updateModePlate`, `refreshModePlateAfterSave`, `isModePlateRefreshRequest`, `cancelActiveModePlateRefresh`, `modePlateIsOutOfDate`, `scheduleModePlateRefresh`, `SubmittedSettingsSnapshot`, `SubmittedPreview`, `forEachInput`, `toFixed`), `frontend-js/src/jsMain/kotlin/DomExtensions.kt` (`remove`, `toggle`, `contains`), `frontend-js/src/jsTest/kotlin/DashboardTest.kt` (`DashboardTest`), `frontend-js/src/jsTest/kotlin/MainTest.kt` (`MainTest`), `frontend-js/src/jsTest/kotlin/SettingsTest.kt` (`SettingsTest`, `AllocationTotalFixture`), `frontend-js/src/jsTest/kotlin/TestDomBuilders.kt` (`TestDomBuilders`), `frontend-js/karma.config.d/console-capture.js`, `frontend-js/webpack.config.d/sourcemap-filter.js`.
- **Docs, CI, and Optional Dev Harness**: `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `SECURITY.md`, `docs/ALGORITHM.md`, `docs/EVALUATION.md`, `docs/FLOWS.md`, `docs/USER_GUIDE.md`, `docs/AGENTIC_DEVELOPMENT.md`, `docs/quality-overhaul-handoff.md`, `docs/review-resolution.md`, `.github/dependabot.yml`, `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`, `.github/workflows/dependency-submission.yml`, `.github/ISSUE_TEMPLATE/bug_report.yml`, `.github/ISSUE_TEMPLATE/feature_request.yml`, `.github/PULL_REQUEST_TEMPLATE.md`, `.cline/mcp/quota-server/index.js`, `.cline/mcp/quota-server/package.json`, `.cursor/mcp.json`, `.cursor/rules/complex-code-comments.mdc`, `.clinerules/complex-code-comments.md`, `.commandcode/taste/taste-guidelines/taste.md`, `.kilo/.gitignore`, `.kilo/agent/agent-guidance-auditor.md`, `.kilo/command/quality-gate.md`, `.kilo/kilo.json`, `.opencode/shell-strategy.md`, `.pi/settings.json`, `AGENTS.md`, `CLAUDE.md`, `opencode.jsonc`, `.agents/AGENTS.md`, `.agents/HARNESS_INTEGRATIONS.md`, `.agents/memory/.muse-memory.lock`, `.agents/scripts/validate_skills.py`, `.agents/skills/adversarial-pr-review/scripts/review_surface.sh`, `.agents/skills/autonomous-code-optimizer/architecture-patterns.md`.