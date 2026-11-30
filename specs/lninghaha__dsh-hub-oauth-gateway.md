# lninghaha/dsh-hub-oauth-gateway — Reimplementation Specification

- **Rank**: 65
- **Repository**: `lninghaha/dsh-hub-oauth-gateway`
- **URL**: https://github.com/lninghaha/dsh-hub-oauth-gateway
- **Commit / Snapshot**: `ae861431aff1106cbc0e7266b3b8b607155f0f97` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`dsh-hub-oauth-gateway` (v1.13.6, formerly published as `dsh-usage-stats`) is a local-first DeepSeek Harness (DSH) Web plugin combining four cohesive subsystems under the unchanged Cordis plugin identifier `usage-stats`:

- **Usage Center and Cost Analytics**: Projects local DSH token usage into SQLite without double counting, computes coverage-aware cost estimates from user-defined per-million pricing rules, maintains a subscription and top-up fee ledger with payback multiples, generates 370-day activity heatmaps and bounded linear forecasts, renders a Quick Peek HUD and full bilingual dashboard, and exports CSV and JSON payloads with spreadsheet formula-injection defense.
- **Account and Quota Monitoring**: Aggregates balances, quota windows, reset times, staleness indicators, and advisory soft alerts across configured providers.
- **Coding-Subscription OAuth and OpenCode Go**: Signs in via device code or browser PKCE for Grok Build, Codex, Kimi Code, Claude Code, and optional GitHub Copilot, manages up to 8 pooled accounts per provider with proactive token refresh and `AUTH`-aware retry, supports one-way CLI credential import, and provides isolated OpenCode Go connectivity.
- **Optional Loopback Gateway and Local Monitor**: Exposes a disabled-by-default isolated `node:http` OpenAI-compatible and Anthropic-compatible loopback server backed by signed-in OAuth sessions, plus opt-in read-only local CLI auth and cross-tool token usage scanning.

**Explicit Non-Goals**: Never exposes raw secrets to browsers, never acts as a public unauthenticated remote relay, never enforces hard spend blocks or outbound alert webhooks, never reads or stores conversation content during local CLI usage scans, and does not own the separate subscription-plugin CLIs (`dsh-coding-oauth` or `dsh-grok-build`).

## 2. Tech Stack, Runtime, and Dependencies

- **Runtime**: Node.js `^22.19.0 || >=24.0.0` (verified container and cloud baseline `22.23.4` in `Dockerfile`, `.nvmrc`, and `.cursor/environment.json`; asserted at build time by `scripts/assert-node.mjs`).
- **Package Manager**: `pnpm` `11.21.0` configured via `pnpm-workspace.yaml` (`allowBuilds` enables `esbuild` and disables `msw`, `protobufjs`, and Google GenAI; `minimumReleaseAgeExclude` allows `dsh-coding-oauth-core` `0.1.2`; `overrides` pins `pi-ai` under the `earendil-works` scope to `0.84.2`).
- **Language and Toolchain**: TypeScript `^6.0.3` (`ES2022`, `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `isolatedModules` in `tsconfig/base.json`; `NodeNext` server declarations in `tsconfig/build.json`), `esbuild` `^0.28.2`, `lightningcss` `^1.33.0`, and `biome` `^2.5.8` (`biome.json`: tabs, 120-column width, double quotes, semicolons always, recommended lint preset).
- **DSH Host Compatibility**: Verified against DSH `0.1.1-rc.2` with peer ranges covering `>=0.1.1-rc.2 <0.3.0` (`compatibility/dsh-bom.json` tracks unverified candidates `dsh-0.1.5-rc.1` and `dsh-0.2.1-rc.2` alongside `dsh-coding-oauth-core` ABI v1).

| Category | Package (Scope if Scoped) | Version or Range | Role |
|---|---|---|---|
| Runtime | `dsh-coding-oauth-core` | `0.1.2` | Shared OAuth runtime, contracts, participant coordination |
| Runtime | `undici` | `7.29.0` | Pinned HTTP client transport |
| Runtime | `zod` | `^4.4.3` | Runtime schema validation and inferred types |
| Peer | `cordis` (`deepseek-ai` scope) | `^4.0.1` | Host and client plugin lifecycle container |
| Peer | `schemastery` (`deepseek-ai` scope) | `^3.18.1` | Cordis configuration schema integration |
| Peer | `dsh-atomic-write`, `dsh-attachment`, `dsh-credentials`, `dsh-home-paths`, `dsh-host-webserver`, `dsh-invariants`, `dsh-llm`, `dsh-llm-pi-ai`, `dsh-session`, `dsh-tools` (`deepseek-ai` scope) | `>=0.1.1-rc.2 <0.3.0` | DSH host storage, credentials, HTTP server, invariants, LLM registry, session persistence, and tools seams |
| Peer | `pi-ai` (`earendil-works` scope) | `>=0.84.2 <2.0.0` | Upstream LLM provider and model abstraction |
| Dev UI | `react`, `react-dom`, `uplot`, `react-query` (`tanstack` scope), DSH client UI packages (`deepseek-ai` scope, `0.1.1-rc.2`) | `18.3.1`, `^1.6.32`, `^5.101.4` | Web dashboard, charts, query state, locale, layout, sidebar, settings, and slots |
| Dev Test | `vitest`, `coverage-v8` (`vitest` scope), `jsdom`, `msw`, `react` and `user-event` (`testing-library` scope) | `^4.1.10`, `^30.0.1`, `^2.15.0`, `^16.3.2`, `^14.6.4` | Unit, DOM, and HTTP mock testing |

## 3. Architecture, Directory Layout, and Module Structure

The repository compiles TypeScript sources into four published ESM bundles (`lib/index.js`, `lib/client.js`, `lib/invariant.js`, `lib/bin.js`) plus emitted `.d.ts` files validated for reproducible builds in `Dockerfile`. Source and generated declarations are organized into five decoupled layers: server plugin core, React web client, shared Zod contracts, standalone CLI, and operational installer and verification scripts.

| Layer | Inspected File Paths | Primary Responsibilities |
|---|---|---|
| Package Manifest and Entry | `package.json`, `src/index.ts`, `lib/index.js`, `lib/index.d.ts`, `cordis.patch.yml` | Declares package exports, CLI binaries, scripts, Cordis plugin mount (`id: usage-stats`), and re-exports server lifecycle, host adapter, security helpers, OAuth runtime, and shared contracts |
| Server Core and Host Seam | `src/server/index.ts`, `lib/server/index.d.ts`, `src/server/config.ts`, `lib/server/config.d.ts`, `lib/server/context.d.ts`, `src/server/accounts/specs.ts`, `lib/server/accounts/specs.d.ts`, `lib/server/migration.d.ts`, `lib/server/scheduler.d.ts` | Parses `RuntimeConfig`, adapts `UsageStatsHostContext` via `DshHostAdapter`, mounts HTTP routes on `webServer`, bridges OAuth tokens to account quota adapters, runs legacy migration, and manages scheduled background refreshes |
| Web Client UI | `src/client/index.tsx`, `lib/client.js`, `src/client/account-entry-owner.ts` | Registers `usage-stats` `zh` and `en` dictionaries, injects uPlot and custom CSS, bridges `usage-stats:open-dashboard` window events, and mounts Quick Peek, Full Dashboard, Settings tabs, and account entry owner |
| Host Invariants | `lib/invariant.js`, `lib/invariant.d.ts`, `tsconfig/dts-invariant.json` | Registers the package invariant checker (`install`) with `ctx.invariants.register` |
| Shared Contracts | `lib/shared/domain.d.ts`, `lib/shared/contracts.d.ts`, `lib/shared/coding-oauth.d.ts`, `lib/shared/preferences.d.ts`, `lib/shared/preference-draft.d.ts`, `lib/shared/fees.d.ts`, `lib/shared/local-monitor.d.ts`, `lib/shared/opencode-go-ids.d.ts`, `lib/shared/opencode-go-catalog.d.ts`, `lib/shared/opencode-go-protocol.d.ts`, `lib/shared/provider-auth-catalog.d.ts`, `lib/shared/compatibility.d.ts` | Defines Zod-backed domain entities, API response envelopes, OAuth and gateway DTOs, UI preference patches, fee ledger records, local monitor payloads, OpenCode Go isolation helpers, and host compatibility contracts |
| CLI | `src/cli/coding-oauth.ts`, `lib/bin.js`, `lib/cli/coding-oauth.d.ts`, `tsconfig/dts-bin.json` | Standalone CLI (`dsh-hub-oauth` and alias `dsh-hub-grok-build`) for OAuth login, logout, status inspection, and credential import |
| Tooling, Catalog, and Ops | `scripts/assert-node.mjs`, `scripts/check-dsh-bom.mjs`, `scripts/install.mjs`, `scripts/test-install.mjs`, `scripts/test-bundle.mjs`, `scripts/release.mjs`, `scripts/release-publish.mjs`, `scripts/smoke-dsh-alpha.mjs`, `compatibility/dsh-bom.json`, `catalog/catalog-source.json`, `catalog/v1/plugins.json`, `Dockerfile`, `.github/workflows/ci.yml` | Enforces Node and BOM constraints, executes transactional DSH profile installation with rollback testing, verifies bundle integrity, runs isolated alpha smoke tests, publishes Desktop Market catalog metadata, and gates CI and npm releases |

## 4. Entry Points and Execution Flow

1. **Cordis Server Plugin Entry (`src/index.ts`, `src/server/index.ts`, `lib/index.js`)**:
   - Exported via the root package entry in `package.json` and mounted by DSH via `cordis.patch.yml` (`id: usage-stats`, `name: dsh-hub-oauth-gateway`).
   - Exports `name`, `inject`, `Config`, and `apply(ctx: UsageStatsHostContext, rawConfig?: RuntimeConfig, dependencies?: ApplyDependencies): Promise<void>`.
   - Startup flow: validates `rawConfig` through `RuntimeConfigSchema.parse`, resolves clock (`dependencies.now ?? Date.now`), wraps `ctx` in `DshHostAdapter`, asserts `host.webServer()` is defined (throwing `"usage-stats requires the webServer service"` if absent), builds `OwnerRequestPolicy` via `createOwnerRequestPolicy(config.codingOAuth.ownerRequest)`, acquires the shared OAuth runtime via `acquireCodingOAuthRuntime` (`CODING_OAUTH_CORE_ABI`), initializes SQLite usage storage and legacy migration, constructs `AccountAdapterRegistry`, `AccountSnapshotRepository`, `AccountService`, and the OAuth quota credential bridge (`createOAuthQuotaCredentialBridge`), starts `RefreshScheduler`, and binds plugin API handlers and optional loopback gateway lifecycle hooks.
2. **Cordis Web Client Entry (`src/client/index.tsx`, `lib/client.js`)**:
   - Exported via the `client` subpath in `package.json`; declares `inject = ["locale"]`.
   - `apply(ctx)` registers three Cordis `ctx.effect` scopes: style injection (`installStyle` combining uPlot and plugin CSS), bilingual dictionary registration (`ctx.locale.register(LOCALE_NAMESPACE, { zh, en })`), and `window` listener wiring for `usage-stats:open-dashboard` -> `usageUiController.openDashboard()`. It then instantiates `DshClientAdapter` and invokes `adapter.install(ctx)` and `adapter.installAccountEntry(ctx)`.
3. **Cordis Invariants Entry (`lib/invariant.js`)**:
   - Exported via the `invariant` subpath in `package.json`.
   - `apply(ctx)` delegates to `Promise.resolve(ctx.invariants.register(PACKAGE_NAME, install))` so DSH validates package-level invariants on boot.
4. **OAuth CLI Entry (`src/cli/coding-oauth.ts`, `lib/bin.js`)**:
   - Invoked through `dsh-hub-oauth` or alias `dsh-hub-grok-build`; parses `CliAction` (`login`, `logout`, `status`, `import`) and `CliProvider` (`all`, `grok`, `codex`, `kimi`, `claude`, `copilot`) against the same shared DSH credential and `dsh-coding-oauth-core` runtime layer.
5. **Profile Installer Entry (`scripts/install.mjs`)**:
   - Invoked via `dsh-hub-oauth-gateway-install`; detects plugin-manager ownership, stages and links package files and peers into `DSH_HOME`, rewrites the web profile `cordis.patch.yml` atomically, verifies the installed package and patch state, and rolls back cleanly on any fault.

## 5. Core Data Models, Schemas, and State

All domain models, API payloads, preferences, and runtime settings are defined with `zod` schemas and exported as inferred TypeScript types across `lib/shared/*.d.ts` and `lib/server/config.d.ts`.

### Core Entities and Envelope Contracts

```ts
// Grounded signatures from lib/shared/contracts.d.ts, domain.d.ts, cli/coding-oauth.d.ts
export type CliAction = "login" | "logout" | "status" | "import";
export type CliProvider = "all" | "grok" | "codex" | "kimi" | "claude" | "copilot";
export type LegacyUsageMigrationStatus = "imported" | "ignored" | "absent" | "failed";
export type ProviderReasoningEfforts = Partial<
  Record<"off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max", string | null>
>;

export interface ApiSuccess<T> { ok: true; data: T; meta: ApiMeta; }
export interface ApiFailure { ok: false; error: { code: string; message: string }; meta: ApiMeta; }
export type ApiResponse<T> = ApiSuccess<T> | ApiFailure;

export interface ProviderDirectoryModel { id: string; /* provider catalog descriptor */ }
export interface ProviderKnownModel extends ProviderDirectoryModel {}
export interface CredentialReinjectPlan { /* reinjection targets for provider auth */ }
```

| Schema File | Primary Types | Purpose and Key State Semantics |
|---|---|---|
| `lib/shared/domain.d.ts` | `UsageBuckets`, `AccountStatus`, `QuotaWindow`, `BalanceSnapshot`, `AccountSnapshot`, `PriceRule`, `UsageMetric`, `UsageGroupBy`, `TimeGranularity`, `UsageQuery` | Token bucket accounting, account quota windows and reset tracking, per-million price rules, and query filters across metrics, groupings, and time granularities |
| `lib/shared/contracts.d.ts` | `ExportLayout`, `UsageFreshnessState`, `ApiMeta`, `ApiSuccess`, `ApiFailure`, `ApiResponse`, `PreferencesPatchRequest`, `CostEstimate`, `OverviewData`, `SeriesData`, `BreakdownData`, `AccountsData`, `UsageAlert`, `AlertsData`, `PricingData`, `ActivityData`, `ActivityDay`, `DailyExportRow` | Typed HTTP responses for KPIs, time-series trends and forecasts, dimensional breakdowns, account cards, soft alerts, pricing catalogs, 370-day activity heatmaps, and export rows |
| `lib/shared/coding-oauth.d.ts` | `CodingOAuthProviderSlug`, `LoginAccountMode`, `AccountSummary`, `GrokBuildLoginMethod`, `SubscriptionLoginMethod`, `CatalogSource`, `GrokBuildWebAuthStatus`, `SubscriptionWebAuthStatus`, `CodingOAuthWebStatus`, `OpenCodeGoModel`, `OpenCodeGoConnectionStatus`, `LoginChallenge`, `OAuthSourceKind`, `OAuthSourceDiscovery`, `OAuthImportSourcesResponse`, `OAuthImportConflict`, `OAuthImportPreview`, `OAuthImportCommitResult`, `GatewayPublicStatus`, `GatewayKeyReveal`, `CapabilitySettings`, `CapabilitySettingsPatch`, `CapabilitySettingsSnapshot`, `ImagineCredentialStatus` | OAuth session and multi-account status (max 8 accounts), interactive login challenges, two-phase CLI import discovery, preview, conflict, and commit payloads, OpenCode Go status, loopback gateway metadata, and seven live capability toggles |
| `lib/shared/preferences.d.ts`, `lib/shared/preference-draft.d.ts` | `DashboardPreset`, `SidebarMetric`, `EntryMode`, `HudPosition`, `DashboardModuleId`, `UserPreferences`, `UserPreferencesPatch`, `PreferencePathOperation` | UI presets (`Minimal`, `Quota`, `Cost`, `Analyst`), entry mode (floating HUD or sidebar button), HUD position, module order, density, motion, provider aliases, colors, and path-based draft edits |
| `lib/shared/fees.d.ts` | `FeeKind`, `FeeInterval`, `FeeTopup`, `AccountFeeRecord`, `FeesData` | Local subscription and top-up fee ledger entries supporting same-currency payback multiple calculations |
| `lib/shared/local-monitor.d.ts` | `LocalAuthToolKind`, `LocalAuthCliState`, `LocalAuthCliStatus`, `LocalAuthSessionStatus`, `LocalAuthData`, `LocalAuthResponse`, `LocalUsageTool`, `LocalUsageRow`, `LocalUsageData`, `LocalUsageResponse`, `LocalUsageScanResult` | Read-only local CLI auth snapshot states and cross-tool token scan rows (token counts only, never conversation text) |
| `lib/shared/opencode-go-ids.d.ts`, `lib/shared/opencode-go-protocol.d.ts` | `OPENCODE_GO_PROVIDER_ID`, `OPENCODE_GO_LEGACY_PROVIDER_ID`, `OPENCODE_GO_GATEWAY_PREFIX`, `OPENCODE_GO_LEGACY_GATEWAY_PREFIX`, `GoApi` | Plugin-owned provider id (`coding-opencode-go`) isolated from `pi-ai` builtin (`opencode-go`), prefix helpers, and supported protocol union |
| `lib/shared/compatibility.d.ts` | `HostCapability`, `DshCompatibility`, `CODING_OAUTH_CORE_ABI` | Runtime host capability introspection and shared OAuth core ABI marker |

### Persistent State and Invariants

- **SQLite Projection Store**: Persisted in `usage-stats-v1.sqlite` inside the `storages` directory under `DSH_HOME` (defaulting to the user home `.dsh` directory). Usage records are uniquely keyed by `(session, turn, step)`; subsequent samples for the same tuple overwrite earlier values to guarantee idempotency and prevent double counting.
- **Credential Seam Invariant**: All API keys, OAuth tokens, and gateway keys reside in the DSH `dsh-credentials` store (`WritableCredentials`). API responses expose only metadata (`configured`, `source`, `writable`), except explicit owner-authenticated `GatewayKeyReveal` flows.
- **Cost Coverage Invariant**: `CostEstimate` tracks a pricing coverage ratio; unpriced models remain unpriced rather than coerced to `0`.
- **Legacy Preservation Invariant**: Renaming from `dsh-usage-stats` to `dsh-hub-oauth-gateway` keeps plugin id `usage-stats` and `usage-stats-v1.sqlite` unchanged; legacy migration reports `LegacyUsageMigrationStatus` via `LegacyUsageMigrationOutcome`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Optional Loopback API Gateway (`node:http`)

Disabled by default; runs on an isolated `node:http` listener separate from the DSH Web server port and routes requests through signed-in OAuth sessions. Non-loopback bindings are configurable only in YAML and require a Bearer key.

| Method and Example Endpoint | Protocol and Purpose | Auth and Routing Constraints |
|---|---|---|
| `GET http://127.0.0.1/healthz` | Liveness and gateway health check | Loopback listener; reports gateway readiness |
| `GET http://127.0.0.1/v1/models` | OpenAI-compatible model listing | Enumerates signed-in OAuth and configured OpenCode Go models |
| `POST http://127.0.0.1/v1/chat/completions` | OpenAI Chat Completions proxy | Routes via OAuth session pool or prefixed OpenCode Go model |
| `POST http://127.0.0.1/v1/responses` | OpenAI Responses API proxy | Routes Codex and OAuth-backed response streams |
| `POST http://127.0.0.1/v1/messages` | Anthropic Messages API proxy | Routes Claude Code and Anthropic-compatible OAuth or OpenCode Go calls |

**OpenCode Go Protocol Contract** (`lib/shared/opencode-go-ids.d.ts`, `lib/shared/opencode-go-protocol.d.ts`):
- External tools address explicit model identifiers starting with `OPENCODE_GO_GATEWAY_PREFIX` (`OPENCODE_GO_PROVIDER_ID` plus slash separator) or `OPENCODE_GO_LEGACY_GATEWAY_PREFIX` (`OPENCODE_GO_LEGACY_PROVIDER_ID` plus slash separator), matched via `isOpenCodeGoGatewayModel`, `stripOpenCodeGoGatewayPrefix`, and `openCodeGoGatewayModelId`.
- Callers must use the matching protocol (`GoApi`) and supply a stable conversation identifier in header `x-opencode-session`. Missing session headers are rejected with error code `MissingSessionID`. Local gateway Bearer keys and upstream provider credentials remain strictly isolated.

### DSH Web Plugin Internal HTTP API (`webServer` Seam)

Mounted inside DSH Web through `ExactWebServer` (`lib/server/context.d.ts`) and guarded by `OwnerRequestPolicy` (`src/index.ts`, `src/server/index.ts`):
- **Response Envelope**: Every endpoint returns `ApiResponse<T>` (`ApiSuccess<T>` or `ApiFailure`) carrying `ApiMeta` and `UsageFreshnessState`.
- **Read vs Write Semantics**: Standard `GET` queries serve local SQLite projections, cached `AccountSnapshot` rows, `Preferences`, `PricingData`, `FeesData`, `ActivityData`, `AlertsData`, `CodingOAuthWebStatus`, `GatewayPublicStatus`, `CapabilitySettingsSnapshot`, and opt-in `LocalAuthResponse` or `LocalUsageResponse`. Upstream credentialed refreshes, preference patches (`PreferencesPatchRequest`), capability patches (`CapabilitySettingsPatch`), OAuth login challenges (`LoginChallenge`), two-step imports (`OAuthImportPreview` -> `OAuthImportCommitResult`), and exports (`ExportLayout`: filtered, daily, or bundle in CSV or JSON) require explicit state-changing requests.
- **Security Headers and Origin Policy**: `OWNER_CSRF_HEADER`, `OWNER_PROOF_HEADER`, and reverse-proxy header `x-dsh-hub-oauth-gateway: 1` are checked by `createOwnerRequestPolicy` and `isTrustedLoopbackWebRequest`. Writes require JSON bodies, loopback peer and loopback `Host`, or trusted reverse-proxy forwarded host validation.

### CLI Interfaces (`package.json` `bin`)

| Binary | Target File | Arguments and Behavior |
|---|---|---|
| `dsh-hub-oauth` | `lib/bin.js` (`src/cli/coding-oauth.ts`) | Executes `CliAction` (`login`, `logout`, `status`, `import`) across `CliProvider` (`all`, `grok`, `codex`, `kimi`, `claude`, `copilot`), using device code or browser PKCE flows and shared `dsh-coding-oauth-core` storage |
| `dsh-hub-grok-build` | `lib/bin.js` | Backward-compatible CLI alias pointing to the same `lib/bin.js` entrypoint |
| `dsh-hub-oauth-gateway-install` | `scripts/install.mjs` | Transactional installer writing package files, peer symlinks, and `cordis.patch.yml` into `DSH_HOME`; exits `0` on verified install and non-zero after full rollback on failure |

### Desktop Market Catalog Source (`catalog/catalog-source.json`, `catalog/v1/plugins.json`)

- `manifestVersion`: `1.0.0`, `providerId`: `io.github.lninghaha.dsh-hub-oauth-gateway`.
- Transport: HTTPS JSON `GET https://lninghaha.github.io/dsh-hub-oauth-gateway/v1/plugins` supporting query parameters `q`, `category`, `cursor`, and `limit` (`defaultLimit: 50`, `maxLimit: 50`, `sorts: []`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Server Bootstrap and Owner-Request Guard (`src/server/index.ts`)

```ts
async function apply(ctx: UsageStatsHostContext, rawConfig = DEFAULT_RUNTIME_CONFIG, deps = {}) {
  const config = RuntimeConfigSchema.parse(rawConfig);
  const now = deps.now ?? Date.now;
  const host = new DshHostAdapter(ctx);
  const webServer = host.webServer();
  if (!webServer) throw new Error("usage-stats requires the webServer service");
  const ownerPolicy = createOwnerRequestPolicy(config.codingOAuth.ownerRequest ?? {});
  const oauthRuntime = acquireCodingOAuthRuntime(host, CODING_OAUTH_CORE_ABI);
  const quotaBridge = createOAuthQuotaCredentialBridge(oauthRuntime, OAUTH_QUOTA_ACCOUNT_IDS);
  // Init SQLite UsageDatabase, run legacy migration, mount AccountService + RefreshScheduler + routes
}
```

- **Local-First Read Path**: Dashboard requests read only local SQLite and cached `AccountSnapshot` rows, tagging staleness via `UsageFreshnessState` (`last-success` timestamps preserved when upstream refreshes fail).
- **Scheduled and Explicit Refreshes**: `RefreshScheduler` (`lib/server/scheduler.d.ts`) schedules periodic polling of `RefreshTarget` adapters using `RefreshSchedulerOptions` and logs diagnostics through `SchedulerLogger`; manual per-provider refresh runs via explicit `POST`.

### 2. Usage Projection, Cost Estimation, Forecasts, and Safe Export

1. **Idempotent Projection**: Listen to DSH session usage events and upsert into `usage-stats-v1.sqlite` keyed by `(session, turn, step)`. Replace existing token bucket columns (`UsageBuckets`) on subsequent updates for the same step so streaming partial updates never inflate totals.
2. **Timezone Heatmap and Trends**: Bucket usage into `ActivityDay` cells spanning 370 days in the user-configured timezone to calculate continuous activity streaks (`ActivityData`). Aggregate `SeriesData` over `TimeGranularity` (`hour`, `day`, `week`, `month`), compare against the prior period when requested, and compute a bounded linear extrapolation emitted as a separate forecast series.
3. **Coverage-Aware Pricing and Payback**: Match each usage row against `PriceRule` definitions (per-million token pricing). Compute total estimated cost alongside the ratio of covered tokens to total tokens (`CostEstimate`); never default missing rules to `0`. Join subscription and top-up `AccountFeeRecord` sums against estimated cost in the same currency to compute payback multiples (`FeesData`).
4. **Export Sanitization**: Support filtered, daily (`DailyExportRow`), and bundle `ExportLayout` outputs in CSV and JSON. Optionally redact session identifiers and neutralize spreadsheet formula injection by escaping or prefixing CSV cells starting with formula trigger characters (`=`, `+`, `-`, `@`).

### 3. Coding OAuth Multi-Account Pooling, Proactive Refresh, and CLI Import

```ts
function executeCodingOAuthRequest(provider: CodingOAuthProviderSlug, poolMode, accounts) {
  const candidates = selectPoolOrder(accounts, poolMode, switchMargin); // off | priority | quota_aware
  for (const acct of candidates) {
    let token = oauthTokenSourceFromRuntime(acct);
    if (isNearExpiry(token)) token = refreshAccessToken(acct);
    const res = sendUpstream(token);
    if (res.status !== 401 && res.errorCode !== "AUTH") return res;
    const retried = sendUpstream(forceRefreshAccessToken(acct));
    if (retried.ok) return retried;
  }
  throw new Error("AUTH");
}
```

- **Auth Methods**: Remote and headless hosts prefer device code flows; browser PKCE flows accept either a bare authorization code or a full redirect URL containing query parameters (`LoginChallenge`).
- **Multi-Account Pool (Max 8)**: `codingOAuth.pool` supports `off` (single active account), `priority` (ordered failover), and `quota_aware` (uses `resolveQuotaWindowsForPoolAccount` plus hysteresis such as `switchMargin` to route away from exhausted windows).
- **Mid-Turn `AUTH` Resilience**: Proactive expiry refresh plus one forced-refresh retry prevents DSH Web from collapsing transient expired OAuth tokens into an invalid API-key failure banner.
- **One-Way CLI Import**: Discovers local sources (`OAuthSourceDiscovery` across Claude, Codex, Gemini, Grok, Amp — including macOS Keychain with file fallback for Claude Code), returns `OAuthImportPreview` with detected `OAuthImportConflict` items, and commits (`OAuthImportCommitResult`) only after confirmation when overwriting existing credentials. Absolute paths are never logged.
- **Live Capabilities**: Toggling `codexSearch`, `codexImages`, `codexImageEdits`, `codexUsage`, `codexFast`, `grokImagineImage`, or `grokImagineVideo` takes effect immediately in memory and persisted settings; Codex Fast private endpoints and Grok Imagine stay fail-closed when disabled.

### 4. Transactional Profile Installer (`scripts/install.mjs`)

```js
// Atomic install with fault injection and full rollback in scripts/install.mjs
if (await managedByPluginManager()) rejectManagedInstall();
backupExistingPackageAndPatch();
try {
  stagePackageFiles(); await linkPeerModules(stagedRoot); // skips dsh-tools
  await validatePackageRoot(stagedRoot);
  injectFault("after-stage");
  promoteStagedPackage();
  const nextPatch = enablePluginInPatch(withoutEmptySequenceRoot(currentPatch));
  await writeTextAtomic(patchPath, nextPatch);
  await verify(true);
} catch (err) {
  await restorePatch(previousPatch, patchPath);
  await restorePackage(backupDir, installedDir);
  throw err;
}
```

- `parseWebProfileManifest` strictly validates JSON and object structure for `dsh.profile`, aborting before mutation on malformed manifests.
- `withoutEmptySequenceRoot` and `assertNoEmptyRootConflict` remove empty YAML `[]` sequence roots while preserving inline comments before `enablePluginInPatch` appends the `usage-stats` entry.
- `scripts/test-install.mjs` exercises failure injection via `DSH_USAGE_STATS_INSTALL_FAULT` (`runFault`) and asserts zero `.backup-` or `.install-` artifacts remain (`leftoverBackups`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Runtime Configuration and Environment Variables

Runtime configuration (`RuntimeConfig` in `src/server/config.ts`, `lib/server/config.d.ts`) is merged under the existing `id: usage-stats` entry in `cordis.patch.yml` (never duplicated as a second plugin entry):

| Config Key or Env Variable | Default | Constraints and Behavior |
|---|---|---|
| `DSH_HOME` (env) | User home `.dsh` directory | Root directory for profile manifests, `cordis.patch.yml`, and SQLite storage `usage-stats-v1.sqlite` |
| `DSH_USAGE_STATS_INSTALL_FAULT` (env) | Unset | Fault-injection stage selector used by `scripts/install.mjs` and `scripts/test-install.mjs` |
| `codingOAuth.ownerRequest` | Loopback only | Configures `OwnerRequestPolicyConfig` (`loopbackAccessMode`, `TrustedReverseProxyPolicyConfig`) |
| `codingOAuth.pool` | `off` | Multi-account pool mode (`off`, `priority`, `quota_aware`) and optional `switchMargin` |
| `oauthDevice.copilotClientId` | Unset | Enables optional GitHub Copilot OAuth LLM route when set |
| Gateway enable and bind | Disabled, loopback | Bind host is YAML-only; non-loopback bind requires a configured Bearer key |
| Capabilities (7 flags) | All `false` | `codexSearch`, `codexImages`, `codexImageEdits`, `codexUsage`, `codexFast`, `grokImagineImage`, `grokImagineVideo`; live-applied, fail-closed |
| `localMonitor.enabled`, `localUsage` | `false` | Opt-in read-only local CLI auth and cross-tool token scanning |

### Error Taxonomy and Edge Cases

- **Host Service Missing**: `apply` throws immediately if `webServer` is absent on `UsageStatsHostContext`.
- **Origin and CSRF Rejection**: Non-loopback peers, mismatched `Host` headers, missing `x-dsh-hub-oauth-gateway: 1` or CSRF proof headers on mutating requests, or non-JSON write bodies are rejected by `OwnerRequestPolicy`.
- **OpenCode Go Missing Session**: Gateway calls to OpenCode Go models without `x-opencode-session` fail fast with `MissingSessionID`; migrating from legacy global mode requires explicit confirmation.
- **Expired OAuth Access Tokens**: Handled by proactive refresh and single `AUTH` retry; unrecoverable failures surface structured `ApiFailure` codes without leaking token strings.
- **Stale Upstream Accounts**: Network or provider errors preserve last-known `AccountSnapshot` values with stale `UsageFreshnessState` rather than clearing balances.
- **Windows Toolchain Resolution**: `scripts/release.mjs` and `scripts/release-publish.mjs` explicitly resolve `pnpm` and `npm` JS entrypoints from `npm_execpath` or `APPDATA` on `win32` with `shell: false`.
- **Publish Guards**: `assertPublishTarget` in `scripts/release-publish.mjs` blocks publishing if package name differs from `dsh-hub-oauth-gateway`, SemVer is malformed, or the version already exists on the target registry.

### Packaging and Deployment

- **Installation**: Standard install runs `dsh plugin --profile web add dsh-hub-oauth-gateway` followed by a single operator-controlled restart of the resident DSH Web process. Upgrade keeps existing profile, configuration, and credential files intact.
- **Isolated Container Build (`Dockerfile`)**: Multi-stage Node `22.23.4-bookworm-slim` image restricts network access to the `dependencies` stage; all verification, artifact export, packaging, isolated tarball install (`isolated-install`), and reproducibility (`verify`) stages execute with `--network=none` and a container-only `DSH_HOME`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Verification, and Release Commands

```bash
pnpm install --frozen-lockfile        # Install dependencies under Node 22.23.4 and pnpm 11.21.0
pnpm run check:next                   # Fast gate: assert:node + biome check + build:next + vitest run
pnpm run test:coverage                # Run Vitest suite with v8 coverage
pnpm run release:build                # Full build + promote to lib + bundle & installer verification
pnpm run check                        # Full release gate: assert:node + lint + release:build + vitest
pnpm run release:inspect              # Dry-run npm release validation via scripts/release.mjs
pnpm run release:pack                 # Build publishable tarball
pnpm run smoke:dsh-alpha              # Run isolated DSH Web alpha smoke test via scripts/smoke-dsh-alpha.mjs
```

- **Docker Verification Targets (`Dockerfile`)**: Build targets `check-next`, `check`, `artifacts`, `package`, `isolated-install`, and `verify` (which runs `pnpm run check`, asserts byte-identical reproducibility against committed `lib` outputs, and runs `pnpm run release:inspect`).

### Ordered Reimplementation Steps

1. **Bootstrap Toolchain and BOM Gate**: Configure `package.json`, `pnpm-workspace.yaml`, `biome.json`, `tsconfig/base.json`, `tsconfig/build.json`, `tsconfig/client.json`, `tsconfig/host.json`, `tsconfig/dts-bin.json`, `tsconfig/dts-invariant.json`, `compatibility/dsh-bom.json`, `scripts/assert-node.mjs`, and `scripts/check-dsh-bom.mjs`.
2. **Implement Shared Zod Contracts**: Build schemas and types matching `lib/shared/domain.d.ts`, `lib/shared/contracts.d.ts`, `lib/shared/coding-oauth.d.ts`, `lib/shared/preferences.d.ts`, `lib/shared/preference-draft.d.ts`, `lib/shared/fees.d.ts`, `lib/shared/local-monitor.d.ts`, `lib/shared/opencode-go-ids.d.ts`, `lib/shared/opencode-go-catalog.d.ts`, `lib/shared/opencode-go-protocol.d.ts`, `lib/shared/provider-auth-catalog.d.ts`, and `lib/shared/compatibility.d.ts`.
3. **Implement Server Host Seam, Security, and Storage**: Create `src/server/config.ts`, `DshHostAdapter`, `OwnerRequestPolicy`, SQLite `(session, turn, step)` projection repository, legacy migration (`lib/server/migration.d.ts`), fee ledger, price-rule cost calculator, 370-day heatmap and forecast engines, and safe CSV and JSON exporters.
4. **Implement Accounts, Coding OAuth, OpenCode Go, and Gateway**: Wire `src/server/accounts/specs.ts`, `AccountAdapterRegistry`, `AccountSnapshotRepository`, `AccountService`, `RefreshScheduler`, `dsh-coding-oauth-core` multi-account pool (max 8) with proactive refresh and `AUTH` retry, two-phase CLI import, isolated `coding-opencode-go` handling with `x-opencode-session` enforcement, live capability toggles, opt-in local monitor, and disabled-by-default `node:http` loopback gateway.
5. **Implement Client UI, Invariant, CLI, and Transactional Installer**: Build `src/client/index.tsx` and `src/client/account-entry-owner.ts` (Quick Peek HUD, 5-tab Full Dashboard, 6-tab Settings UI, `zh` and `en` locales, uPlot charts), `lib/invariant.js` registration, `src/cli/coding-oauth.ts`, `scripts/install.mjs`, `scripts/test-install.mjs`, and `scripts/test-bundle.mjs`.
6. **Verify End-to-End**: Pass `pnpm run check`, `pnpm run smoke:dsh-alpha`, and the Docker `isolated-install` and `verify` stages.

### Grounded Source Provenance

- **Manifests and Configs**: `package.json`, `Dockerfile`, `biome.json`, `cordis.patch.yml`, `pnpm-workspace.yaml`, `.cursor/environment.json`, `catalog/catalog-source.json`, `catalog/v1/plugins.json`, `compatibility/dsh-bom.json`, `tsconfig.json`, `tsconfig/base.json`, `tsconfig/build.json`, `tsconfig/client.json`, `tsconfig/dts-bin.json`, `tsconfig/dts-invariant.json`, `tsconfig/host.json`, `.nvmrc`, `.github/workflows/ci.yml`.
- **Documentation**: `README.de.md`, `README.md`, `CHANGELOG.md`, `PRODUCT.md`, `AGENTS.md`, `LICENSE`, `LICENSES/Apache-2.0.txt`, `NOTICE`, `docs/01-install.md`, `docs/02-architecture.md`, `docs/03-configuration.md`, `docs/04-migration-v1.md`, `docs/05-dsh-alpha-smoke.md`, `docs/repair-candidate.md`, `docs/research/usage-analytics-landscape.md`.
- **Entry Points and Source Modules**: `src/index.ts`, `src/server/index.ts`, `src/server/config.ts`, `src/server/accounts/specs.ts`, `src/client/index.tsx`, `src/client/account-entry-owner.ts`, `src/cli/coding-oauth.ts`, `lib/index.js`, `lib/index.d.ts`, `lib/client.js`, `lib/bin.js`, `lib/invariant.js`, `lib/invariant.d.ts`.
- **Type Declaration Modules**: `lib/cli/coding-oauth.d.ts`, `lib/server/config.d.ts`, `lib/server/context.d.ts`, `lib/server/index.d.ts`, `lib/server/migration.d.ts`, `lib/server/scheduler.d.ts`, `lib/server/accounts/specs.d.ts`, `lib/shared/coding-oauth.d.ts`, `lib/shared/compatibility.d.ts`, `lib/shared/contracts.d.ts`, `lib/shared/domain.d.ts`, `lib/shared/fees.d.ts`, `lib/shared/local-monitor.d.ts`, `lib/shared/opencode-go-catalog.d.ts`, `lib/shared/opencode-go-ids.d.ts`, `lib/shared/opencode-go-protocol.d.ts`, `lib/shared/preference-draft.d.ts`, `lib/shared/preferences.d.ts`, `lib/shared/provider-auth-catalog.d.ts`.
- **Operational Scripts**: `scripts/assert-node.mjs`, `scripts/check-dsh-bom.mjs`, `scripts/install.mjs`, `scripts/release.mjs`, `scripts/release-publish.mjs`, `scripts/smoke-dsh-alpha.mjs`, `scripts/test-bundle.mjs`, `scripts/test-install.mjs`.
- **Key Inspected Symbols**: `apply`, `ApplyDependencies`, `RuntimeConfig`, `UsageStatsHostContext`, `UsageStatsLogger`, `UsageStatsLlmRegistry`, `LocaleNamespaceMap`, `install`, `CliAction`, `CliProvider`, `RefreshScheduler`, `RefreshSchedulerOptions`, `RefreshTarget`, `SchedulerLogger`, `LegacyUsageMigrationStatus`, `LegacyUsageMigrationOutcome`, `MigrationLogger`, `ApiMeta`, `ApiSuccess`, `ApiFailure`, `ApiResponse`, `UsageBuckets`, `AccountSnapshot`, `QuotaWindow`, `BalanceSnapshot`, `PriceRule`, `UsageQuery`, `CostEstimate`, `OverviewData`, `SeriesData`, `BreakdownData`, `AccountsData`, `UsageAlert`, `AlertsData`, `PricingData`, `ActivityData`, `ActivityDay`, `DailyExportRow`, `CodingOAuthProviderSlug`, `AccountSummary`, `CodingOAuthWebStatus`, `OpenCodeGoConnectionStatus`, `LoginChallenge`, `OAuthImportPreview`, `OAuthImportCommitResult`, `GatewayPublicStatus`, `GatewayKeyReveal`, `CapabilitySettings`, `CapabilitySettingsSnapshot`, `UserPreferences`, `PreferencePathOperation`, `AccountFeeRecord`, `FeesData`, `LocalAuthResponse`, `LocalUsageResponse`, `GoApi`, `ProviderKnownModel`, `CredentialReinjectPlan`, `DshCompatibility`, `installedVersion`, `peerSatisfiesVerified`, `parseWebProfileManifest`, `withoutEmptySequenceRoot`, `enablePluginInPatch`, `linkPeerModules`, `validatePackageRoot`, `writeTextAtomic`, `restorePackage`, `restorePatch`, `verify`, `assertPublishTarget`, `waitHttp`, `runFault`, and `leftoverBackups`.