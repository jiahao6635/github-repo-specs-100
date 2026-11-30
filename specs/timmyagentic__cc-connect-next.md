# timmyagentic/cc-connect-next — Reimplementation Specification

- **Rank**: 41
- **Repository**: `timmyagentic/cc-connect-next`
- **URL**: https://github.com/timmyagentic/cc-connect-next
- **Commit / Snapshot**: `75ec8a38572b9808ca103ca85cb6eee41374186f` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`cc-connect-next` is a local-first Go bridge daemon, CLI, and companion web console that drives local AI coding agents directly from team messaging platforms. Derived from upstream CC Connect v1.4.1 and independently maintained, its primary workflow connects Feishu and Lark topics to local Codex sessions via persistent outbound connections, requiring no public IP address, domain, or TLS certificate.

**Core capabilities:**
- Multi-project TOML configuration binding one local coding agent and one or more messaging platforms per workspace (`work_dir`).
- Streaming Feishu Card 2.0 updates, mid-turn steering (Codex `app_server` over stdio) with automatic FIFO queue fallback (`exec` backend or non-steerable agents), and group-topic message backfill with optional allowlisted peer-bot attribution.
- Selective compile-time inclusion of 14 agent adapters, 14 platform adapters, and an optional embedded web dashboard via Go build tags (`Makefile`).
- Runtime capability introspection (`AgentCapabilityManifest`), provider switching, answer profiles (`fast`, `quality`), streaming footer filtering, and cryptographically bound two-phase agent feedback submission.
- Background OS daemon lifecycle, diagnostic checks, migration from official CC Connect, and npm binary distribution.

**Scope and explicit non-goals:**
- `package core` MUST NOT import concrete agent or platform adapters; all extensions register through capability interfaces.
- Execution remains strictly local to the configured `work_dir`; native answer cards conceal intermediate reasoning and tool call traces as a privacy boundary, while code quoted in final answers is delivered with the reply.

## 2. Tech Stack, Runtime, and Dependencies

The core binary is written in Go `1.25.13` (`go.mod`, release version `v0.3.7-beta.6` in `Makefile`), cross-compiled statically with `CGO_ENABLED=0` and default build tag `goolm` across six OS and architecture targets (Linux, Darwin, and Windows on `amd64` and `arm64`). Companion components use Node.js CommonJS (`npm/run.js`), React with TypeScript (`web/src/main.tsx`, `web/src/App.tsx`), and an ES-module edge worker (`feedback-relay/src/index.js`).

| Component | Package or Runtime | Version | Role |
|---|---|---|---|
| Config | [BurntSushi toml](https://pkg.go.dev/github.com/BurntSushi/toml) | `v1.6.0` | TOML parsing and serialization (`go.mod`) |
| Feishu & Lark | [larksuite oapi-sdk-go](https://pkg.go.dev/github.com/larksuite/oapi-sdk-go/v3) | `v3.10.0` | Persistent Feishu connection and Card 2.0 API |
| Messaging SDKs | [go-telegram bot](https://pkg.go.dev/github.com/go-telegram/bot), [discordgo](https://pkg.go.dev/github.com/bwmarrin/discordgo), [slack-go](https://pkg.go.dev/github.com/slack-go/slack) | `v1.20.0`, `v0.29.0`, `v0.23.1` | Telegram, Discord, and Slack platform adapters |
| Enterprise & Chat | [dingtalk-stream-sdk-go](https://pkg.go.dev/github.com/open-dingtalk/dingtalk-stream-sdk-go), [line-bot-sdk-go](https://pkg.go.dev/github.com/line/line-bot-sdk-go/v8), [mautrix](https://pkg.go.dev/maunium.net/go/mautrix) | `v0.9.1`, `v8.19.0`, `v0.27.0` | DingTalk Stream, LINE, and Matrix (`goolm`) |
| Transport & PTY | [gorilla websocket](https://pkg.go.dev/github.com/gorilla/websocket), [creack pty](https://pkg.go.dev/github.com/creack/pty) | `v1.5.3`, `v1.1.24` | WebSocket bridge transport and local PTY sessions |
| Storage & Cron | [modernc.org sqlite](https://pkg.go.dev/modernc.org/sqlite), [robfig cron](https://pkg.go.dev/github.com/robfig/cron/v3) | `v1.49.1`, `v3.0.1` | Pure-Go SQLite persistence and scheduled jobs |
| TUI & QR | [bubbletea](https://pkg.go.dev/github.com/charmbracelet/bubbletea), [bubbles](https://pkg.go.dev/github.com/charmbracelet/bubbles), [lipgloss](https://pkg.go.dev/github.com/charmbracelet/lipgloss), [qrterminal](https://pkg.go.dev/github.com/mdp/qrterminal/v3), [rsc.io qr](https://pkg.go.dev/rsc.io/qr) | `v1.3.10`, `v1.0.0`, `v1.1.0`, `v3.2.1`, `v0.2.0` | Interactive setup TUI and terminal QR rendering |
| App Features & Sys | [awesome-agent-app-features](https://pkg.go.dev/github.com/timmyagentic/awesome-agent-app-features), [x mod](https://pkg.go.dev/golang.org/x/mod), [x sys](https://pkg.go.dev/golang.org/x/sys), [testify](https://pkg.go.dev/github.com/stretchr/testify) | `v0.1.3`, `v0.37.0`, `v0.46.0`, `v1.11.1` | Feedback contracts, semver, OS syscalls, tests |
| Frontend & Edge | React, React Router, Node.js, Edge Worker | Build-managed | Web SPA (`web/src/main.tsx`), CLI shim (`npm/run.js`), relay (`feedback-relay/src/index.js`) |

## 3. Architecture, Directory Layout, and Module Structure

The system separates orchestration, configuration metadata, adapter-agnostic core logic, selectively compiled plugins, and external surfaces:

| File Path | Subsystem | Responsibilities and Key Symbols |
|---|---|---|
| `cmd/cc-connect/main.go` | CLI & Daemon | Subcommand dispatch (`main`), log rotation scanning, config bootstrap (`bootstrapConfig`), provider wiring (`wireAgentProviders`), role manager (`buildUserRoleManager`), live reload (`reloadConfig`) |
| `config/capabilities.go` | Config Catalog | Aggregates typed TOML options, env vars, and registered adapter options into `core.ConfigCatalog` via `CapabilityCatalog` and `filterUnavailableOwnedOptions` |
| `config/answer_profiles_test.go` | Config Contract | Specifies `AnswerProfilesConfig`, `AnswerProfileConfig` validation, deep cloning (`cloneAgentConfig`), and `SaveAgentModel` preservation |
| `config/busy_message_mode_test.go` | Config Contract | Specifies `NormalizeBusyMessageMode` and `ResolveBusyMessageMode` precedence (`steer` versus `queue`) |
| `core/agent_capability_manifest.go` | Core Engine | Builds `AgentCapabilityManifest` from runtime snapshot (`Engine.QueryAgentCapabilityManifest`, `Engine.agentCommandCapabilities`, `Engine.agentSkillCapabilities`) |
| `core/agent_capability_runtime.go` | Core Engine | Evaluates tool (`Engine.agentToolCapabilities`), agent, bound or unbound session, platform, and inactive compiled adapter capabilities (`Engine.runtimeAdapterCapabilities`) |
| `core/agent_capability_search.go` | Core Engine | Full-text search (`SearchAgentCapabilityManifest`), section filtering (`SelectAgentCapabilityManifestSections`), and English or Chinese Markdown rendering (`RenderAgentCapabilityManifestMarkdown`) |
| `core/agent_feedback.go` | Core Engine | Turn-authenticated two-phase agent feedback (`Engine.PreviewAgentFeedback`, `Engine.takeAgentPendingFeedback`, `Engine.SubmitAgentFeedback`) |
| `core/agent_turn_credential.go` | Core Security | Per-turn nonce storage (`newAgentTurnNoncePath`, `writeAgentTurnNonce`), HMAC-SHA256 tokens (`BuildAgentTurnCredential`, `agentTurnToken`), constant-time check (`sameAgentTurnToken`) |
| `core/agent_footer_filter.go` | Core Streaming | Incremental line-buffered streaming footer filter (`agentFooterStreamFilter`, `Push`, `Flush`, `Reset`) |
| `core/agent_local_context.go` | Core Context | Emits runtime data directory and quoted executable path instructions (`Engine.localStateBrief`) |
| `core/agent_option_schema.go` | Core Schema | Declares `AgentOptionSchema` interface and prompt brief builder (`BuildCapabilityBrief`) |
| `web/src/main.tsx`, `web/src/App.tsx` | Web Console | Store bootstrapping, unauthorized logout callback, React Router `ProtectedRoute` and view routes (`App`) |
| `feedback-relay/src/index.js` | Feedback Relay | Edge worker routing v2 diagnostic feedback versus legacy relay; exports `FeedbackReport` Durable Object |
| `npm/run.js` | Distribution | Node.js launcher verifying binary semver (`parseVersion`, `isNewerOrEqual`, `needsReinstall`) and delegating arguments |
| `Makefile` | Build System | Selective adapter build tags (`ALL_AGENTS`, `ALL_PLATFORMS`, `ALL_EXTRAS`), web bundling, test suites, multi-arch release packaging |

**Compile-time adapter matrix (`Makefile`):**
- **Agents (14):** `acp`, `antigravity`, `claudecode`, `codex`, `copilot`, `cursor`, `devin`, `gemini`, `iflow`, `kimi`, `opencode`, `pi`, `qoder`, `tmux`.
- **Platforms (14):** `feishu`, `telegram`, `discord`, `slack`, `dingtalk`, `wecom`, `weixin`, `qq`, `qqbot`, `line`, `weibo`, `max`, `matrix`, `webex`.
- **Extras (1):** `web` (omitted when compiled with `no_web`).

**Architecture and protocol references:** `README.md`, `README.en.md`, `README.zh-CN.md`, `CONTRIBUTING.md`, `design-qa.md`, `feedback-relay/README.md`, `npm/README.md`, `website/README.md`, `docs/agent-app-features.md`, `docs/agent-app-features.zh-CN.md`, `docs/agent-capability-manifest.md`, `docs/agent-capability-manifest.zh-CN.md`, `docs/bridge-protocol.md`, `docs/bridge-protocol.zh-CN.md`, `docs/card-hooks.md`, `docs/cloud-development.md`, `docs/coming-from-cc-connect.md`, `docs/coming-from-cc-connect.zh-CN.md`, `docs/community-tools.md`, `docs/completion-notifications.md`, `docs/configuration.md`, `docs/configuration.zh-CN.md`, `docs/dingtalk.md`, `docs/discord.md`, `docs/feishu-card-contract.md`, `docs/feishu.md`, `docs/getting-started.md`, `docs/getting-started.zh-CN.md`, `docs/macos-privacy.md`, `docs/macos-signing.md`, `docs/management-api.md`, `docs/management-api.zh-CN.md`, `docs/matrix.md`, `docs/matrix.zh-CN.md`, `docs/max-webhook.md`.

## 4. Entry Points and Execution Flow

### 4.1 NPM Binary Shim (`npm/run.js`)
1. Resolves the platform native binary (`cc-connect-next` or `.exe` on Windows) relative to the wrapper directory and reads `EXPECTED_VER` from the bundled npm package manifest.
2. Calls `needsReinstall()`: returns `true` if the binary is absent, if running `--version` fails or exceeds a 5,000 ms timeout, or if the reported semver is strictly older than `EXPECTED_VER` under `isNewerOrEqual`.
3. When reinstall is needed, runs the sibling Node.js installer script with inherited standard streams; exits with code `1` on failure.
4. Executes the native binary synchronously via `execFileSync` with `process.argv.slice(2)` and inherited standard streams, exiting with `err.status || 1` on non-zero exit.

### 4.2 Go CLI and Daemon Runtime (`cmd/cc-connect/main.go`)
1. **Argument Normalization and Update Check:** `main()` rewrites leading `--config` flags before `doctor` via `normalizeLeadingConfigDoctorArgs(os.Args[1:])`, then asynchronously checks for updates when `shouldCheckUpdateAsync(os.Args[1:])` returns `true`.
2. **Pre-Flag Subcommand Dispatch:** Inspects `os.Args[1]` before `flag.Parse`:
   - `config-example` prints embedded `ccconnect.ConfigExampleTOML` and exits.
   - `config` runs `runConfig(os.Args[2:])`.
   - `capabilities`, `capability`, or `manifest` outputs the capability manifest.
   - Additional subcommands (`feishu setup`, `doctor`, `daemon install`, `daemon status`, `migrate`) execute their respective workflows (`README.en.md`).
3. **Runtime Initialization:**
   - Rejects unexpected positional arguments (`runtimePositionalArgError`).
   - Pre-scans `--log-max-size` (`preScanLogMaxSizeFlag` -> `resolveLogMaxSize`) and `--log-max-backups` (`preScanLogMaxBackupsFlag` -> `resolveLogMaxBackups`), then configures structured logging via `setupLogger(level, w)`.
   - Resolves the TOML config path via `resolveConfigPath(explicit)`; if absent, creates an initial starter configuration via `bootstrapConfig(path)` and guides the operator.
   - Loads TOML config, computes deterministic per-project storage paths (`sessionStorePath(dataDir, name, workDir)` and `projectStatePath(dataDir, projectName)`), applies persisted workspace overrides (`applyProjectStateOverride`), and resolves `resolveClaudeProjectDir`, `resolveResetOnIdle`, `resolveMaxAttachmentSize`, `configLanguage`, `buildHeartbeatConfig`, and `buildUserRoleManager`.
   - Builds adapter options (`buildAgentOptions`), converts answer profiles (`configAnswerProfilesToCore`), wires configured providers (`wireAgentProviders`), triggers initial model discovery if ready (`startInitialRefreshIfReady`), injects `CapabilityCatalog(version)` via `Engine.SetConfigCatalog`, and runs the event loop until `syscall` termination signals (`os/signal`).
   - Runtime configuration changes invoke `reloadConfig(configPath, projName, engine)` returning `*core.ConfigReloadResult`.

### 4.3 Web Dashboard SPA (`web/src/main.tsx`, `web/src/App.tsx`)
1. `web/src/main.tsx` calls `useAuthStore.getState().init()` and `useThemeStore.getState().init()`.
2. Registers `api.setOnUnauthorized(() => useAuthStore.getState().logout())` so expired sessions drop back to login.
3. Mounts `<BrowserRouter><App /></BrowserRouter>` into `#root`. `App` wraps authenticated pages in `ProtectedRoute`, redirecting unauthenticated visits to login and authenticated login visits to dashboard index.

### 4.4 Feedback Relay Edge Worker (`feedback-relay/src/index.js`)
- Default export `worker.fetch(request, env)` inspects `new URL(request.url).pathname`: exact match on the v2 feedback endpoint delegates to `diagnosticFetchHandler(request, env)`; all other paths delegate to `fetchHandler(request, env)`. Exports `FeedbackReport` Durable Object class for report persistence.

## 5. Core Data Models, Schemas, and State

### 5.1 TOML Configuration Schema (`config/answer_profiles_test.go`, `config/busy_message_mode_test.go`)

```toml
[queue]
busy_message_mode = "steer" # "steer" (default) or "queue"

[[projects]]
name = "demo"
busy_message_mode = "queue" # optional per-project override

[projects.agent]
type = "codex"

[projects.agent.options]
work_dir = "/abs/project/path"
backend = "app_server"
app_server_url = "stdio"
model = "balanced-model"
reasoning_effort = "medium"
service_tier = "default"

[projects.agent.answer_profiles.fast]
model = "fast-model"
reasoning_effort = "low"
service_tier = "fast"

[[projects.platforms]]
type = "feishu"
```

**Configuration state invariants:**
- `AnswerProfilesConfig` exposes pointer fields `Fast *AnswerProfileConfig` and `Quality *AnswerProfileConfig`; `AnswerProfileConfig` contains `Model`, `ReasoningEffort`, and `ServiceTier` (`string`).
- A non-nil answer profile MUST override at least one of `Model`, `ReasoningEffort`, or `ServiceTier`; otherwise `Config.Validate()` fails with `projects[i].agent.answer_profiles.<profile> must override at least one setting`.
- Non-empty `ReasoningEffort` MUST be one of `low`, `medium`, `high`, `xhigh`, `max`.
- `cloneAgentConfig` deep-copies `AnswerProfiles` pointer structs to prevent shared-state mutation.
- `SaveAgentModel(projectName, model)` updates `projects.agent.options.model` while preserving sibling `answer_profiles` tables.
- `BusyMessageMode` constants are `BusyMessageModeQueue` (`"queue"`) and `BusyMessageModeSteer` (`"steer"`). `NormalizeBusyMessageMode` trims whitespace and lowercases; valid inputs are `""`, `"queue"`, and `"steer"`.

### 5.2 Capability Catalog and Runtime Manifest (`config/capabilities.go`, `core/agent_capability_manifest.go`, `core/agent_capability_runtime.go`)

```go
type CapabilityAvailabilityState string // available, CapabilityConditional, CapabilityUnavailable
type CapabilityPermissionLevel string   // CapabilityPermissionLocalAgent, CapabilityPermissionAdmin

type CapabilityAvailability struct {
    State    CapabilityAvailabilityState
    Reason   string
    ReasonZH string
}

type RuntimeFeatureCapability struct {
    ID            string
    Description   string
    DescriptionZH string
    Availability  CapabilityAvailability
    Fallback      CapabilityFallback // Mode (e.g., reject, degrade), Description, DescriptionZH
}

type RuntimeAdapterCapabilities struct {
    Kind         string // "agent", "session", "platform"
    Name         string
    State        CapabilityAvailabilityState
    Reason       string
    Capabilities []RuntimeFeatureCapability
}
```

| Entity | Defining File | Core Fields and Invariants |
|---|---|---|
| `core.ConfigCatalog` | `config/capabilities.go` | `Version`, sorted `Agents`, sorted `Platforms`, sorted `Capabilities` (`ConfigCapability`), sorted `Options` (`core.ConfigOption` keyed by `Path`, `Owner`, `Source`, `Scope`, `Type`, `Default`, `DefaultSource`, `Minimum`, `ApplyMode`, bilingual descriptions) |
| `AgentCapabilityManifest` | `core/agent_capability_manifest.go` | `Schema` (`AgentCapabilityManifestSchema`), `Version`, `Commit`, `BuildTime`, active tools (`AgentToolCapability`), commands (`AgentCommandCapability`), skills (`AgentSkillCapability`), runtime adapters (`RuntimeAdapterCapabilities`), runtime-filtered `ConfigCatalog` |
| `capabilitySnapshot` | `core/agent_capability_manifest.go` | Point-in-time session binding (`platform`, bound `AgentSession`, project policy disabled map, `adminFrom`) captured by `Engine.captureCapabilitySnapshot` |
| `AgentOptionSchema` | `core/agent_option_schema.go` | Interface exposing valid option keys for `BuildCapabilityBrief` |
| `RuntimeCapabilityAvailabilityProvider` | `core/agent_capability_manifest.go` | Extension interface enabling adapters to report dynamic runtime capability availability |

### 5.3 Agent Feedback and Turn Security Models (`core/agent_feedback.go`, `core/agent_turn_credential.go`, `core/agent_footer_filter.go`)

- **Feedback contracts (`core/agent_feedback.go`):**
  - `AgentFeedbackPreviewRequest` and `AgentFeedbackSubmitRequest` carry the turn credential plus description or approval token.
  - `AgentFeedbackDraftPreview` wraps `Description`, `CapabilityGaps []string`, `Environment` (`AgentFeedbackEnvironment`: `Product`, `Version`, `OS`, `Arch`, `Agent`), optional `RecentError *AgentFeedbackRecentError` (`Text`, `OccurredAt`), and optional diagnostic block.
  - `AgentFeedbackPreviewResponse` returns the preview and one-time approval token; `AgentFeedbackSubmitResponse` returns the submission receipt.
  - Pending drafts live in an in-memory map guarded by `e.feedbackMu`, bound to `(sessionKey, userID, approvalToken)` and deleted atomically upon consumption by `Engine.takeAgentPendingFeedback`.
- **Turn credentials (`core/agent_turn_credential.go`):**
  - Per-turn random nonce written to a file inside the `run` and `agent-turn-nonces` subdirectories beneath `dataDir` (`newAgentTurnNoncePath`, `writeAgentTurnNonce`).
  - Turn token computed as HMAC-SHA256 over `(sessionSecret, nonce)` (`agentTurnToken`, `BuildAgentTurnCredential`), verified via constant-time comparison (`crypto/subtle` in `sameAgentTurnToken`) and format check (`validAgentTurnToken`).
- **Footer stream filter (`core/agent_footer_filter.go`):**
  - `agentFooterStreamFilter` maintains `enabled bool`, `passthrough bool`, and a partial line buffer reset per turn via `Reset(enabled)`.
- **Provider and persistence helpers (`cmd/cc-connect/main.go`):**
  - `providerWiringResult` tracks `canStartInitialRefresh` and `explicitProviderRequested`.
  - `sessionStorePath(dataDir, name, workDir)` hashes workspace identity for collision-free session persistence; `projectStatePath(dataDir, projectName)` stores `core.ProjectStateStore` overrides.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 CLI Commands and Flags (`cmd/cc-connect/main.go`, `npm/run.js`, `README.en.md`)

| Command | Arguments and Flags | Behavior and Exit Semantics |
|---|---|---|
| `cc-connect-next` | `--config <path>`, `--log-max-size <size>`, `--log-max-backups <n>` | Starts foreground bridge daemon; bootstraps starter config if missing; exits non-zero on positional arg or fatal config error |
| `cc-connect-next --version` | None | Prints build version (parsed by `npm/run.js` `needsReinstall` within 5 s) |
| `cc-connect-next config-example` | None | Writes embedded `ConfigExampleTOML` to standard output and exits `0` |
| `cc-connect-next config` | Subcommand args (`runConfig`) | Reads or mutates TOML configuration |
| `cc-connect-next capabilities` | Aliases: `capability`, `manifest` | Queries or renders `AgentCapabilityManifest` |
| `cc-connect-next feishu setup` | `--config <path>`, `--project <name>`, `--recommended`, `--no-lark-cli` | Interactive QR-code bot provisioning writing Feishu credentials into config |
| `cc-connect-next doctor` | `--config <path>` (leading or trailing) | Runs configuration and environment readiness diagnostics |
| `cc-connect-next daemon install` | `--config <path>` | Registers OS background service; paired with `cc-connect-next daemon status` |
| `cc-connect-next migrate` | `--dry-run` or `--switch` | Plans migration from upstream CC Connect or stops official service and switches to Next |

### 6.2 In-Chat Commands and Internal Agent APIs (`README.en.md`, `core/agent_feedback.go`, `core/agent_capability_manifest.go`)

| Interface | Signature or Invocation | Contract |
|---|---|---|
| Chat verification commands | `/version`, `/whoami` | Reports running bridge version and platform user ID for access allowlists |
| User feedback trigger | `/feedback <description>` | Initiates user-visible feedback drafting when requested capabilities are absent |
| Capability manifest query | `Engine.QueryAgentCapabilityManifest(sessionKey, search string, includeAll bool) AgentCapabilityManifest` | Returns structured capability manifest filtered by session, optional search query, and `includeAll` compiled-adapter toggle |
| Agent feedback preview | `Engine.PreviewAgentFeedback(credential, description string) (AgentFeedbackPreviewResponse, error)` | Validates turn credential, builds redacted `AgentFeedbackDraftPreview`, registers one-time `approvalToken` |
| Agent feedback submit | `Engine.SubmitAgentFeedback(ctx, credential, approvalToken string) (AgentFeedbackSubmitResponse, error)` | Re-verifies turn credential, atomically consumes pending draft, dispatches to feedback relay |

### 6.3 Web Console SPA Routes and Feedback Relay HTTP Endpoints

| Surface | Example URL | Handler or Component | Behavior |
|---|---|---|---|
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/login` | `Login` | Unauthenticated entry; redirects authenticated users to root |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/` | `ProtectedRoute` -> `Layout` -> `Dashboard` | Primary overview after auth |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/projects` | `ProjectList` | Lists configured projects |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/projects/:name` | `ProjectDetail` | Per-project settings and status |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/providers` | `ProviderList` | Global and project model providers |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/skills` | `SkillList` | Installed agent skills |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/chat` | `ChatList` | Active chat sessions |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/chat/:name` | `ChatView` | Interactive project chat view |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/cron` | `CronList` | Scheduled tasks manager |
| Web SPA (`web/src/App.tsx`) | `GET http://localhost:3000/system` | `SystemConfig` | Global runtime configuration |
| Feedback Relay (`feedback-relay/src/index.js`) | `POST https://relay.example.com/v2/feedback` | `diagnosticFetchHandler(request, env)` | Diagnostic v2 feedback ingestion |
| Feedback Relay (`feedback-relay/src/index.js`) | `POST https://relay.example.com/feedback` | `fetchHandler(request, env)` | Default feedback relay using `GITHUB_TOKEN` and `FeedbackReport` Durable Object |

### 6.4 Platform and Agent Transport Protocols
- **Feishu and Lark (`docs/feishu.md`, `docs/feishu-card-contract.md`):** Outbound persistent connection via `oapi-sdk-go`; renders native Card 2.0 streaming cards. Intermediate thinking and tool details stay out of answer cards.
- **Codex Backends (`README.en.md`, `docs/configuration.md`):** Default `backend = "app_server"` with `app_server_url = "stdio"` supports interactive mid-turn steering; `exec` backend executes one-shot turns and queues busy messages.
- **External Integrations:** Custom platform adapters speak the bridge protocol (`docs/bridge-protocol.md`); external automation targets the management API (`docs/management-api.md`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Build-Tag-Aware Capability Catalog and Runtime Manifest Resolution
1. **Catalog Assembly (`config/capabilities.go`):** `CapabilityCatalog(version)` merges reflected struct options (`typedConfigOptions`), environment options (`environmentConfigOptions`), and plugin-registered options (`core.RegisteredConfigOptions`). `filterUnavailableOwnedOptions` discards any `ConfigScopeAgent` or `ConfigScopePlatform` option whose `Owner` was excluded at compile time via `no_<name>` tags. Lists are deterministically sorted (`Agents`, `Platforms`, `Capabilities` by `ID`, `Options` by `Path` then `Owner`).
2. **Runtime Manifest Assembly (`core/agent_capability_manifest.go`, `core/agent_capability_runtime.go`):**
   - `Engine.agentCapabilityManifest(sessionKey, includeAll)` captures `capabilitySnapshot` (`captureCapabilitySnapshot`) and evaluates four domains:
     - **Commands (`agentCommandCapabilities`):** Iterates `builtinCommands` plus `e.commands.ListAll()`. Evaluates `commandCapabilityAvailability(id, probe, snapshot)`: probe `"send"` requires a bound `snapshot.platform` and `e.attachmentSendEnabled` (returning `CapabilityConditional` when missing or disabled); probe `"usage"` type-asserts `e.agent.(UsageReporter)`. Commands present in `capabilityProjectPolicy` disabled map become `CapabilityUnavailable`.
     - **Skills (`agentSkillCapabilities`):** Lists `e.skills.ListAll()`, sorts case-insensitively, and checks collisions against normalized builtin and custom command names.
     - **Tools (`agentToolCapabilities`):** Defaults permission to `CapabilityPermissionLocalAgent`; admin-level tools check `adminFrom` policy.
     - **Runtime Adapters (`runtimeAdapterCapabilities`):** Inspects `agentRuntimeCapabilities`, bound `sessionRuntimeCapabilities` or `unboundSessionRuntimeCapabilities` (which marks session-only features `CapabilityConditional` or degraded fallback), active `platformRuntimeCapabilities`, and—when `includeAll` is `true`—appends compiled-but-inactive adapters via `inactiveCompiledAdapter`.
   - Filters `e.configCatalog` via `filterRuntimeConfigCatalog` to active adapters unless `includeAll` is requested.
3. **Search, Slicing, and Localization (`core/agent_capability_search.go`):** `SearchAgentCapabilityManifest` scores text matches case-insensitively (`catalogTextMatchScore`) across tools, commands, skills, and adapter features (`filterAgentTools`, `filterAgentCommands`, `filterAgentSkills`, `filterRuntimeAdapters`). `SelectAgentCapabilityManifestSections` trims requested sections, and `RenderAgentCapabilityManifestMarkdown` renders localized English or Chinese output (`renderActionContract`, `renderRuntimeCapabilities`, `renderManifestConfiguration`).

### 7.2 Mid-Turn Steering, Busy-Message Queueing, and Group Context
- **Mode resolution (`config/busy_message_mode_test.go`):** `Config.ResolveBusyMessageMode(proj)` resolves in strict precedence: non-empty `proj.BusyMessageMode` > non-nil `cfg.Queue.BusyMessageMode` > default `BusyMessageModeSteer` (`"steer"`).
- **Turn handoff (`README.en.md`):** While an agent turn is active, incoming user messages steer the running turn when resolved mode is `"steer"` and the active session supports native steering (such as Codex `app_server` over stdio). On Feishu, the earlier streaming card retains its visible content while subsequent progress and the final answer stream into a new card replying directly to the follow-up message. When mode is `"queue"` or native steering is unsupported, messages enqueue FIFO and run after the active turn finishes.
- **Topic context backfill (`README.en.md`, `docs/feishu.md`):** On first engagement in a topic (or main group chat), the bridge fetches recent discussion messages and optionally includes explicitly allowlisted peer-bot public replies with distinct author attribution. Subsequent turns in that conversation append only messages newer than the last delivered cursor.

### 7.3 Per-Turn HMAC Credentials and Two-Phase Agent Feedback

```go
// core/agent_turn_credential.go + core/agent_feedback.go
func ExecuteTurnFeedbackFlow(e *Engine, state *interactiveState, userID, sessionKey string) {
    // 1. On turn start: create nonce file under dataDir/run/agent-turn-nonces
    noncePath, _ := newAgentTurnNoncePath(e.dataDir)
    nonce, _ := newAgentTurnToken()
    _ = writeAgentTurnNonce(noncePath, nonce)
    cred, _ := BuildAgentTurnCredential(state.sessionSecret, nonce) // HMAC-SHA256

    // 2. Agent requests preview: verify cred via constant-time sameAgentTurnToken
    previewResp, err := e.PreviewAgentFeedback(cred, description)
    // Stores appfeatures.FeedbackDraft under e.feedbackMu keyed by (sessionKey, userID, token)

    // 3. After explicit approval: atomically pop single-use draft and submit
    if err == nil {
        _, _ = e.SubmitAgentFeedback(ctx, cred, previewResp.ApprovalToken)
    }

    // 4. On turn end: wipe in-memory state and remove nonce file
    clearAgentTurnCredential(state, true)
}
```

### 7.4 Incremental Streaming Footer Filter (`core/agent_footer_filter.go`)

```go
func (f *agentFooterStreamFilter) Push(chunk string) string {
    if !f.enabled || chunk == "" { return chunk }
    var out strings.Builder
    for chunk != "" {
        if f.passthrough {
            if nl := strings.IndexByte(chunk, '\n'); nl < 0 {
                out.WriteString(chunk); break
            } else {
                out.WriteString(chunk[:nl+1]); chunk = chunk[nl+1:]
                f.passthrough = false; continue
            }
        }
        // Buffer candidate prefix until newline or prefix mismatch:
        // if !couldBeAgentFooterLinePrefix(buf): flush buf, set passthrough = true
        // on '\n': emit line unless agentFooterMatchLine(line) matches footer pattern
    }
    return out.String()
}
// Stream end calls Flush() to emit or suppress any trailing buffered partial line.
```

### 7.5 Provider Wiring and NPM Version Comparison
- **Provider wiring (`cmd/cc-connect/main.go`):** `wireAgentProviders(agent, agentCfg)` checks `agent.(core.ProviderSwitcher)` and `len(agentCfg.Providers) > 0`, maps providers via `configProviderToCore` and `convertProviderModels`, calls `ps.SetProviders`, activates any explicit `agentCfg.Options["provider"]`, and sets `providerWiringResult.canStartInitialRefresh`. `startInitialRefreshIfReady` launches background model refresh through `initialModelRefreshStarter` only when wiring permits.
- **Semver comparison (`npm/run.js`):** `parseVersion` strips leading `v`, parses numeric `[major, minor, patch]`, and parses optional prerelease `(preTag, preNum, hasPre)`. `isNewerOrEqual(installed, expected)` compares numeric segments first; when equal, stable (`!hasPre`) outranks prerelease (`hasPre`); two prereleases compare `preTag` lexicographically and `preNum` numerically (`rc > beta`, `beta.10 > beta.9`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration and Environment Variables

| Name | Source | Default | Apply Mode and Validation Rules |
|---|---|---|---|
| `CC_LOG_FILE` | Environment (`config/capabilities.go`) | Platform daemon log path | Restart; overrides runtime log file path |
| `CC_LOG_MAX_SIZE` | Environment or `--log-max-size` | `10MB` | Restart; CLI flag overrides env (`resolveLogMaxSize`) |
| `CC_LOG_MAX_BACKUPS` | Environment or `--log-max-backups` | `3` | Restart; minimum `1`; CLI flag overrides env (`resolveLogMaxBackups`) |
| `GITHUB_TOKEN` | Worker Env (`feedback-relay/src/index.js`) | Required on relay | Authenticates feedback relay upstream submission |
| `queue.busy_message_mode` | TOML (`config/busy_message_mode_test.go`) | `"steer"` | Global default; must be `"queue"` or `"steer"` |
| `projects[].busy_message_mode` | TOML (`config/busy_message_mode_test.go`) | Inherits global | Per-project override; must be `"queue"` or `"steer"` |
| `projects[].agent.options.*` | TOML (`config/answer_profiles_test.go`) | Adapter-specific | Includes `work_dir`, `backend`, `app_server_url`, `model`, `reasoning_effort`, `service_tier`, `provider` |
| `projects[].agent.answer_profiles.*` | TOML (`config/answer_profiles_test.go`) | Optional (`fast`, `quality`) | Must override >= 1 field; `reasoning_effort` in `low`, `medium`, `high`, `xhigh`, `max` |

### 8.2 Error Taxonomy and Edge Cases
- **Invalid log flags or env vars (`cmd/cc-connect/main.go`):** Malformed `--log-max-size`, `--log-max-backups`, `CC_LOG_MAX_SIZE`, or `CC_LOG_MAX_BACKUPS` emit `warning: ignoring ...` to standard error and fall back to the next lower-precedence source rather than crashing startup.
- **Argument ordering (`cmd/cc-connect/main.go`):** `normalizeLeadingConfigDoctorArgs` accepts `--config <path>` placed before `doctor`. Unexpected runtime positional arguments fail fast via `runtimePositionalArgError`.
- **Config validation (`config/answer_profiles_test.go`, `config/busy_message_mode_test.go`):** Returns descriptive indexed errors naming the exact offending TOML key.
- **Turn security and empty paths (`core/agent_turn_credential.go`, `core/agent_local_context.go`, `core/agent_option_schema.go`):**
  - `newAgentTurnNoncePath` returns an error when `dataDir` is empty or the nonce directory cannot be created.
  - `localStateBrief` returns `""` when `dataDir` is blank; otherwise quotes `os.Executable()` so agents invoke the exact binary without filesystem search.
  - `BuildCapabilityBrief` returns `""` when option keys are empty; otherwise sorts keys and instructs agents to direct unsupported configuration requests to `/feedback <description>`.
  - `takeAgentPendingFeedback` rejects unknown, mismatched-user, or replayed approval tokens; SPA HTTP 401 errors force logout via `api.setOnUnauthorized`.

### 8.3 Packaging and Deployment
- **Static release builds (`Makefile`):** `make release-all` builds the web frontend (`make web`), cross-compiles six `CGO_ENABLED=0` binaries with `-ldflags "-s -w -X main.version=... -X main.commit=... -X main.buildTime=..."`, signs macOS binaries (`docs/macos-signing.md`), packages tar-gzip (Linux and Darwin) and zip (Windows) archives with SHA-256 checksums, and validates release assets.
- **Distribution channels (`README.en.md`, `npm/run.js`):** Global npm installation (`npm install -g cc-connect-next`), standalone GitHub release binaries, source builds, and OS daemon services (`daemon install`, `daemon status`). Upstream CC Connect users migrate cleanly via `migrate --dry-run` and `migrate --switch` without overwriting official data.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands (`Makefile`, `README.en.md`)

| Action | Command | Notes |
|---|---|---|
| Build web dashboard | `make web` | Runs `npm install` (if needed) and `npm run build` for the SPA |
| Full binary build | `make build` | Builds web bundle and Go binary with `goolm` tag and version ldflags |
| Headless Go build | `make build-noweb` | Compiles with `-tags 'no_web'`; skips Node.js web build |
| Selective adapter build | `make build AGENTS=claudecode PLATFORMS_INCLUDE=feishu,telegram` | Generates `no_<name>` exclusion tags; also supports `EXCLUDE=...` and `NO_WEB=1` |
| Build and vet check | `make pre-test` | Compiles all Go packages and runs `go vet` |
| Fast verification | `make test-fast` | Runs `pre-test`, race-enabled unit tests (`-parallel=4 -race`), and `smoke` tests |
| Full PR suite | `make test-full` | Adds `regression` end-to-end tests (`-parallel=2`) to `test-fast` |
| Local release gate | `make test-release-local` | Deterministic config, core, Feishu, and release checks requiring no live IM credentials |
| Benchmarks & Lint | `make test-performance`, `make lint`, `make test-feature-foundation` | Runs memory benchmarks, `golangci-lint`, and feature-foundation verifiers |
| Cross-release build | `make release-all` | Produces signed multi-platform archives and SHA-256 checksums |

### 9.2 Ordered Reimplementation Roadmap
1. **Core Engine Contracts:** Implement `package core` interfaces (`Agent`, `AgentSession`, `Platform`, `ProviderSwitcher`, `UsageReporter`, `AgentOptionSchema`, `RuntimeCapabilityAvailabilityProvider`) and `Engine` without importing any concrete adapter.
2. **Configuration and Capability Catalog:** Implement TOML loading, strict validation (`AnswerProfilesConfig`, `BusyMessageMode`), `cloneAgentConfig`, `SaveAgentModel`, and build-tag-filtered `CapabilityCatalog` (`config/capabilities.go`).
3. **Core Runtime Subsystems:** Implement `AgentCapabilityManifest` assembly, search, and bilingual Markdown rendering; `agentFooterStreamFilter`; per-turn HMAC-SHA256 credential management; two-phase `PreviewAgentFeedback` and `SubmitAgentFeedback`; `localStateBrief` and `BuildCapabilityBrief`.
4. **Adapter Layer with Build Tags:** Implement selective-compilation registration (`no_<adapter>` tags) starting with the primary pair—Codex (`app_server` stdio steering plus `exec` fallback) and Feishu (persistent connection, Card 2.0 streaming, topic backfill)—then add remaining agent and platform adapters.
5. **CLI and Daemon Orchestrator:** Build `cmd/cc-connect/main.go` subcommands, log rotation precedence, config bootstrap, provider wiring, model refresh, hot reload (`reloadConfig`), `doctor`, `feishu setup`, `daemon`, and `migrate`.
6. **Web Dashboard, Relay, and NPM Shim:** Implement the React SPA (`web/src/main.tsx`, `web/src/App.tsx`), edge feedback worker (`feedback-relay/src/index.js`), and semver-checking npm launcher (`npm/run.js`).
7. **Verification and Packaging:** Wire `Makefile` targets and pass `make pre-test`, `make test-fast`, `make test-release-local`, and `make test-full`.

### Grounded Source Provenance
- **Inspected source, manifest, and test files:** `Makefile`, `go.mod`, `cmd/cc-connect/main.go`, `config/capabilities.go`, `config/answer_profiles_test.go`, `config/busy_message_mode_test.go`, `core/agent_capability_manifest.go`, `core/agent_capability_runtime.go`, `core/agent_capability_search.go`, `core/agent_feedback.go`, `core/agent_footer_filter.go`, `core/agent_local_context.go`, `core/agent_option_schema.go`, `core/agent_turn_credential.go`, `feedback-relay/src/index.js`, `npm/run.js`, `web/src/App.tsx`, `web/src/main.tsx`.
- **Inspected documentation files:** `README.md`, `README.en.md`, `README.zh-CN.md`, `CONTRIBUTING.md`, `design-qa.md`, `feedback-relay/README.md`, `npm/README.md`, `website/README.md`, `docs/agent-app-features.md`, `docs/agent-app-features.zh-CN.md`, `docs/agent-capability-manifest.md`, `docs/agent-capability-manifest.zh-CN.md`, `docs/bridge-protocol.md`, `docs/bridge-protocol.zh-CN.md`, `docs/card-hooks.md`, `docs/cloud-development.md`, `docs/coming-from-cc-connect.md`, `docs/coming-from-cc-connect.zh-CN.md`, `docs/community-tools.md`, `docs/completion-notifications.md`, `docs/configuration.md`, `docs/configuration.zh-CN.md`, `docs/dingtalk.md`, `docs/discord.md`, `docs/feishu-card-contract.md`, `docs/feishu.md`, `docs/getting-started.md`, `docs/getting-started.zh-CN.md`, `docs/macos-privacy.md`, `docs/macos-signing.md`, `docs/management-api.md`, `docs/management-api.zh-CN.md`, `docs/matrix.md`, `docs/matrix.zh-CN.md`, `docs/max-webhook.md`.
- **Key grounded symbols:** `main`, `normalizeLeadingConfigDoctorArgs`, `shouldCheckUpdateAsync`, `resolveLogMaxSize`, `resolveLogMaxBackups`, `resolveConfigPath`, `bootstrapConfig`, `wireAgentProviders`, `startInitialRefreshIfReady`, `reloadConfig`, `buildUserRoleManager`, `CapabilityCatalog`, `filterUnavailableOwnedOptions`, `NormalizeBusyMessageMode`, `ResolveBusyMessageMode`, `SaveAgentModel`, `cloneAgentConfig`, `AgentCapabilityManifest`, `Engine.SetConfigCatalog`, `Engine.QueryAgentCapabilityManifest`, `Engine.agentCommandCapabilities`, `Engine.agentSkillCapabilities`, `Engine.agentToolCapabilities`, `Engine.runtimeAdapterCapabilities`, `SearchAgentCapabilityManifest`, `SelectAgentCapabilityManifestSections`, `RenderAgentCapabilityManifestMarkdown`, `Engine.PreviewAgentFeedback`, `Engine.takeAgentPendingFeedback`, `Engine.SubmitAgentFeedback`, `BuildAgentTurnCredential`, `sameAgentTurnToken`, `Engine.activateAgentTurnCredential`, `clearAgentTurnCredential`, `agentFooterStreamFilter`, `Engine.localStateBrief`, `AgentOptionSchema`, `BuildCapabilityBrief`, `ProtectedRoute`, `App`, `parseVersion`, `isNewerOrEqual`, `needsReinstall`.