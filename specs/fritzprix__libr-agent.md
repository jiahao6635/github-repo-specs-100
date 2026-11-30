# fritzprix/libr-agent — Reimplementation Specification

- **Rank**: 38
- **Repository**: `fritzprix/libr-agent`
- **URL**: https://github.com/fritzprix/libr-agent
- **Commit / Snapshot**: `b6ea675642309a458dce5d0f17b2e63eae875eea` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

LibrAgent (`libragent` v0.9.32, MIT license) is a local-first desktop AI agent operating environment built to eliminate raw terminal scaffolding, manual MCP JSON editing, bespoke multi-agent orchestration code, and vendor lock-in. Users bind local workspace folders, select cloud or local language models, install tool extensions in one click, and run standardized multi-agent coordination workflows while keeping all artifacts and state on disk.

Core capabilities encompass multi-provider streaming LLM execution (OpenAI, Anthropic, Gemini, Fireworks, OpenRouter, Groq, Ollama, and custom OpenAI-compatible endpoints), full MCP client runtime support (stdio, HTTP, SSE, and OAuth 2.1) with config import from Cursor, VS Code, and Claude Code, local SQLite persistence, scheduled workflow recipes, and bundled coordination skills (`teamwork`, `divide-conquer`, `consensus-delegation`, `delegation-eval-loop`, `delegate`, `schedule`, `loop`, `call-me-back`).

Execution spans a Tauri desktop GUI, a standalone headless CLI (`liblet`), a browser sidecar process, and a developer-gated TUI (`libragent-tui`), alongside companion surfaces for a Chrome extension (`chrome-extension/manifest.json`), documentation site (`website/package.json`), and Harbor evaluation harness (`benchmarks/harbor/README.md`). Hosted multi-tenant cloud orchestration and proprietary model distribution are explicitly outside scope.

## 2. Tech Stack, Runtime, and Dependencies

The repository is a polyglot monorepo (`pnpm-workspace.yaml`) dominated by Rust (1,047 files) for the desktop host and core crates, TypeScript and TSX (979 files) for the web frontend, and Python (299 files) for skill validation and Harbor benchmark runners.

| Layer | Technology and Runtime | Primary Manifests and Configs |
| --- | --- | --- |
| Desktop Host & Runtime | Rust, Tauri v2 (`Wry`), Tokio async runtime, `tracing` and `log` | `src-tauri/Cargo.toml`, `.cargo/config.toml`, `src-tauri/tauri.conf.json` |
| Persistence & Migrations | SQLite via SeaORM and `sea_orm_migration` | `src-tauri/Cargo.toml`, `src-tauri/migration/src/lib.rs` |
| Standalone Rust Crates | `llm-client` (provider HTTP and SSE), `agent-response-guards` (state guard) | `src-tauri/llm-client/src/lib.rs`, `src-tauri/agent-response-guards/src/lib.rs` |
| Frontend UI & Routing | React 18.3, TypeScript 5.6, Vite, `react-router-dom`, `next-themes` | `package.json`, `tsconfig.json`, `tsconfig.node.json` |
| Design System & Styling | Tailwind CSS, shadcn UI (`new-york`, `neutral`, CSS variables), Radix UI, Lucide icons, Sonner | `components.json`, `.unimportedrc.json` |
| Frontend Tooling & QA | `pnpm`, Vitest, ESLint, Prettier, `unimported`, bundle size guard | `package.json`, `.prettierrc.json`, `.unimportedrc.json`, `scripts/bundle-size-budget.json` |
| Companion & Packaging | Chrome Extension, Docs package, Docker, Snap, AUR, AppImage ORT | `chrome-extension/manifest.json`, `website/package.json`, `docker/Dockerfile`, `snap/snapcraft.yaml`, `src-tauri/tauri.appimage-ort.conf.json` |

Key frontend runtime integrations visible in `src/app/main.tsx` and `.unimportedrc.json` include the Tauri logging plugin (`attachConsole`), Tauri MCP bridge plugin, MCP UI server and Remote DOM core packages, Markdown GFM rendering (`remark-gfm`), and Web Worker-hosted WebMCP tool modules.

## 3. Architecture, Directory Layout, and Module Structure

LibrAgent separates stateless protocol and guard logic into zero-Tauri Rust crates so the GUI, headless CLI (`liblet`), and TUI (`libragent-tui`) share one LLM engine, one response-admission state machine, and one SQLite schema. The Tauri backend (`tauri_mcp_agent_lib`) owns process lifecycle, secrets isolation, SQLite access, `MCPServerManager`, `SecureFileManager`, and `InteractiveBrowserServer`, exposing typed IPC commands to the React SPA.

| Path | Responsibility | Key Symbols |
| --- | --- | --- |
| `src-tauri/src/main.rs` | Primary desktop binary; secret capture, mode dispatch, profile bootstrap | `main` |
| `src-tauri/src/bin/liblet.rs` | Cross-platform console-subsystem headless CLI binary | `main` |
| `src-tauri/src/bin/libragent_tui.rs` | Cross-platform console-subsystem developer TUI binary | `main` |
| `src-tauri/src/lib.rs` | Library crate `tauri_mcp_agent_lib`; Tauri builder, plugins, IPC commands, visibility modes | `run_with_sqlite_sync`, `configure_tauri_builder`, `create_tauri_context`, `prevent_browser_reload_plugin`, `run`, `run_with_visibility` |
| `src-tauri/src/bootstrap.rs` | Profile resolution (`prod`, `dev`, `demo`), dotenv loading, multi-backend WebView dir isolation | `wants_demo_profile`, `try_load_dotenv`, `load_dotenv_files`, `prepare_profile_runtime`, `isolate_webview_user_data`, `webview_user_data_dir_for`, `sweep_dead_webview_dirs_with` |
| `src-tauri/src/config.rs` | Environment-driven limits, timeouts, polling thresholds, MCP cleanup intervals | `max_output_size`, `max_file_size`, `default_execution_timeout`, `graceful_shutdown_timeout`, `poll_threshold`, `mcp_server_startup_cap_seconds` |
| `src-tauri/src/build_provenance.rs` | Compile-time git working-tree dirty check | `build_dirty` |
| `src-tauri/src/db_schema_validator.rs` | Startup SQLite table and column integrity verifier with identifier sanitization | `validate_schema`, `validate_table_exists`, `validate_table_columns`, `table_exists`, `get_table_columns`, `SchemaValidationError` |
| `src-tauri/src/e2e_picker.rs` | One-shot mutex slot overriding native file dialogs during E2E runs | `PickerOverride`, `set_picker_override`, `take_picker_override`, `e2e_take_picker_override` |
| `src-tauri/src/e2e_ui_bridge.rs` | Request-scoped control-plane UI inspection bridge and dialog counter | `ui_bridge_enabled`, `BridgeStore`, `register_request`, `put_report`, `take_report`, `dialog_open`, `e2e_ui_enabled`, `e2e_ui_report`, `e2e_ui_report_dialog` |
| `src-tauri/llm-client/src/lib.rs` | Tauri-free multi-provider LLM client with streaming, tool calls, and retry policy | `ChatProvider`, `complete`, `complete_with_deltas`, `resolve_provider`, `OpenAi`, `Anthropic`, `Gemini` |
| `src-tauri/agent-response-guards/src/lib.rs` | Pure response admission and response-ID correlation guard for the agent loop | `GuardSessionStatus`, `ResponseAdmissionDecision`, `inspect_response_admission`, `validate_expected_response_id`, `should_skip_expected_response_id_for_idle_tool_entry`, `is_internal_ui_callback_tool_name` |
| `src-tauri/migration/src/lib.rs` | SeaORM schema migration registry | `Migrator`, `Migrator.migrations` |
| `src/app/main.tsx` | React root bootstrap, i18n init, Tauri console attach, cached UI scale pre-apply | Top-level module bootstrap |
| `src/app/App.tsx` | Application shell, lazy routes, startup milestone markers, backend readiness signal | `App`, `StartupRouteMountMarker` |
| `mcp-server.json` | Built-in one-click MCP server preset catalog and credential schemas | Root `mcpServers` registry |
| `teamwork.json` | Multi-agent teamwork orchestration configuration | Teamwork manifest |
| `docs/architecture/agent-workflow-architecture.md` | Architectural specification for agent execution workflows (with sibling specs in `docs/architecture/frontend-architecture.md`, `docs/architecture/external-mcp-integration.md`, `docs/architecture/builtin-tools-design-principles.md`, `docs/architecture/mcp-tool-response-design.md`, `docs/architecture/codebase-feature-map.md`) | Architecture references |

## 4. Entry Points and Execution Flow

LibrAgent exposes four execution modes across three compiled Rust binaries plus the React WebView client:

1. **Primary Binary (`src-tauri/src/main.rs`)**: Compiled with `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` so Windows release launches do not open a stray console. Before spawning threads or subprocesses, `main` executes `capture_env_key()` to strip the injected Session API key from the process environment so child processes cannot inherit it. It then dispatches sequentially across four branches:

```text
main() [src-tauri/src/main.rs]
  1. server::api_key::capture_env_key()          // single-threaded secret scrub
  2. if arg == browser_sidecar::BROWSER_SIDECAR_FLAG
       -> browser_sidecar::run_sidecar_mode()    // exit 0 or 1
  3. if headless::wants_headless()               // --headless or --session <id>
       -> headless::attach_parent_console()      // Windows console attach
       -> exit(headless::run_liblet_main())
  4. if tui::wants_tui()                         // --tui
       -> require tui::dev_tui_enabled()         // LIBRAGENT_ENABLE_TUI=1
       -> Windows: forward_to_console_launcher() // invokes libragent-tui
       -> Unix:    exit(tui::run_tui())
  5. GUI path:
       -> bootstrap::load_dotenv_files()
       -> db_url = bootstrap::prepare_profile_runtime()
       -> run_with_sqlite_sync(db_url)
```

2. **Console Sibling Binaries**: `src-tauri/src/bin/liblet.rs` (`liblet`) and `src-tauri/src/bin/libragent_tui.rs` (`libragent-tui`) omit `windows_subsystem = "windows"`. On Windows, shells block on console-subsystem executables and receive accurate exit codes, whereas a GUI-subsystem process detaches immediately. Both binaries call `capture_env_key()` first; `libragent-tui` enforces `dev_tui_enabled()` before invoking `run_tui()`.

3. **Tauri Host Initialization (`src-tauri/src/lib.rs`)**: `run_with_sqlite_sync` boots a Tokio runtime to asynchronously initialize SQLite and `MCPServerManager`, then calls `run` (`run_with_visibility(true)` for GUI; `run_with_visibility(false)` creates invisible WebView windows in TUI mode so the hidden WebView continues serving phase-1 LLM paths). `run_with_visibility` chains a panic hook (preserving terminal restoration in TUI mode), applies pre-WebView Linux WebKit workarounds (NVIDIA DMA-BUF renderer adjustment), builds the app via `configure_tauri_builder` (dialog, logging, opener, `prevent_browser_reload_plugin`, and all IPC handlers) using the single library-level `create_tauri_context()` call (avoiding duplicate `_EMBED_INFO_PLIST` symbols on macOS), and registers managed `SecureFileManager` and `InteractiveBrowserServer` state.

4. **Frontend Bootstrap (`src/app/main.tsx` and `src/app/App.tsx`)**: `src/app/main.tsx` marks `bootstrap-script-start`, imports i18n synchronously before any component calls `useTranslation`, attaches Tauri logging (`attachConsole`), initializes `logUtils` from `localStorage`, pre-applies `applyUiScale(readCachedUiScale())` to prevent an initial zoom flash, marks `root-render-start`, and mounts `React.StrictMode` -> `BrowserRouter` -> `ThemeProvider` (`class`, `defaultTheme="dark"`) -> `SettingsProvider` -> `ErrorBoundary` -> `App`. On mount, `App` records `app-mounted`, invokes `emitFrontendReadyOnce()` so the Rust backend can begin emitting events, renders `AppSidebar`, `AppHeader`, `ThemeToggle`, `Toaster`, and lazy routes wrapped in `Suspense` and `StartupRouteMountMarker` (`first-route-mounted`).

## 5. Core Data Models, Schemas, and State

### SQLite Schema and Migrations

Persistent state lives in a profile-scoped SQLite database (for example, `libragent_v2.demo.db` in demo mode) managed by SeaORM `Migrator` (`src-tauri/migration/src/lib.rs`) and verified on startup by `validate_schema` (`src-tauri/src/db_schema_validator.rs`).

| Migration Order | Migration Module | Schema Effect |
| --- | --- | --- |
| 1 | `m20260206_000001_create_all_tables` | Creates core tables (`sessions`, `messages`, `assistants`, `planning_todos`, and supporting entities) |
| 2 | `m20260208_000002_add_llm_fields_to_sessions` | Adds per-session LLM provider and model configuration columns |
| 3 | `m20260211_000003_create_message_index_meta` | Creates message indexing metadata table for search snippet retrieval |
| 4 | `m20260212_000004_add_indexes` | Adds relational query indexes |
| 5 | `m20260214_000005_add_lineage_fields_to_sessions` | Adds parent-child session lineage columns for sub-agent delegation |
| 6 | `m20260214_000006_add_max_fanout_to_sessions` | Adds fan-out concurrency limit column on `sessions` |
| 7 | `m20260214_000007_create_knowledge_fts` | Creates SQLite FTS virtual table for knowledge full-text search |
| 8 | `m20260215_000008_add_cascade_delete_to_sessions` | Enforces cascading deletes across session-owned rows |

Schema invariants checked by `validate_schema`: core tables `sessions`, `messages`, and `assistants` must exist, and planning tables such as `planning_todos` (`id`, `session_id`, `content`, `parent_id`, among required columns) must expose all expected lowercase columns.

### LLM Client and Response Guard Domain Models

The Tauri-free crates `src-tauri/llm-client/src/lib.rs` and `src-tauri/agent-response-guards/src/lib.rs` define the canonical agent communication and admission contracts:

```rust
// src-tauri/agent-response-guards/src/lib.rs
pub enum GuardSessionStatus { Idle, Paused, Busy }
pub struct ResponseAdmissionDecision {
    pub should_mark_busy: bool,
    pub skip_expected_response_id_check: bool,
}

// src-tauri/llm-client/src/lib.rs (exported surface)
pub trait ChatProvider { /* OpenAI-compatible defaults; overridden by Anthropic & Gemini */ }
pub struct ChatRequest { /* messages: Vec<ChatMessage>, tools: Vec<ToolSpec>,
    temperature, max_output_tokens, thinking_effort: ThinkingEffort, prompt_cache_key */ }
pub struct ChatMessage { /* role: Role, content: Vec<ContentPart>, tool_calls: Vec<ToolCall> */ }
pub struct ToolCall { /* id, function: ToolCallFunction */ }
pub struct CompletedChat { /* message, finish_reason, usage: Usage { UsageDetails } */ }
pub enum StreamDelta { /* text, reasoning, tool_call: ToolCallDelta(ToolCallFunctionDelta), finish */ }
pub enum StreamStep { /* parsed incremental step produced by StreamParser */ }
pub struct LlmError { /* kind: ErrorKind, retryable classification */ }
```

### MCP Preset Registry Schema (`mcp-server.json`)

One-click extensions are declared under `mcpServers` with either stdio process specs (`command`, `args`, optional `env`) or remote HTTP specs (`url`, optional `headers`), plus typed credential prompts (`variableDefinitions`):

```json
{
  "mcpServers": {
    "<server_id>": {
      "category": "search | data | devtools | ai",
      "description": "Human-readable capability summary",
      "logo": "https://example.com/favicon.ico",
      "command": "npx | uvx | docker",
      "args": ["-y", "package-spec"],
      "url": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" },
      "env": { "API_KEY": "" },
      "variableDefinitions": {
        "<VAR_NAME>": {
          "required": true, "label": "Display Label", "description": "Help text",
          "type": "password", "target": "header | bearer-token | url-param"
        }
      }
    }
  }
}
```

### In-Memory Control-Plane Test State

- `src-tauri/src/e2e_picker.rs`: `PickerOverride` (serde-serialized enum including `PickerOverride::Path { path: String }`) stored in a process-global `Mutex<Option<PickerOverride>>` with one-shot consumption semantics; newer writes overwrite unconsumed entries.
- `src-tauri/src/e2e_ui_bridge.rs`: `BridgeStore` (protected by `OnceLock` + `Mutex` via `store()`) maps registered `request_id` strings to expiration timestamps and single-write `serde_json::Value` payloads; `DIALOG_OPEN_COUNT` (`AtomicI64`) tracks open shared dialogs and clamps at `0`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### CLI Binaries and Flags

| Binary | Flags and Triggers | Behavior | Exit Codes |
| --- | --- | --- | --- |
| `libragent` (`src-tauri/src/main.rs`) | Default (no mode flag) | Launches desktop GUI with resolved profile and SQLite DB | `0` normal exit |
| `libragent` | `--demo` or `--profile demo` | Selects `demo` profile (prefers `.env.demo`, clean slate by default) | `0` normal exit |
| `libragent` | `--headless -p "<prompt>"` or `--session <id>` | Runs one headless command in-process (`run_liblet_main`) | Return code of `run_liblet_main` |
| `libragent` | `--tui` | Requires `LIBRAGENT_ENABLE_TUI=1`; forwards to `libragent-tui` on Windows, runs in-process on Unix | Refusal code if disabled; `run_tui` exit code otherwise |
| `libragent` | `BROWSER_SIDECAR_FLAG` | Runs interactive browser sidecar mode (`run_sidecar_mode`) | `0` on success, `1` on error |
| `liblet` (`src-tauri/src/bin/liblet.rs`) | Headless CLI flags | Console-subsystem CLI suitable for terminals, pipes, and scripts | Return code of `run_liblet_main` |
| `libragent-tui` (`src-tauri/src/bin/libragent_tui.rs`) | Requires `LIBRAGENT_ENABLE_TUI=1` | Console-subsystem TUI ensuring Windows shells wait for exit | Refusal code if disabled; `run_tui` exit code otherwise |

### Tauri IPC Commands and HTTP Surfaces

Frontend-to-backend communication uses Tauri IPC commands registered via `configure_tauri_builder` in `src-tauri/src/lib.rs`, complemented by the documented contracts in `docs/api/tauri-commands.md`, `docs/api/http_api.md`, `docs/api/types.md`, and `docs/api/integrate_skills.md`.

| Command or Hook | Source Module | Purpose |
| --- | --- | --- |
| `agent_add_attachment` | `src-tauri/src/lib.rs` | Attaches local files or artifacts to an agent session |
| `agent_append_tool_messages` | `src-tauri/src/lib.rs` | Appends executed tool result messages to session history |
| `agent_call_builtin_tool` | `src-tauri/src/lib.rs` | Invokes a built-in backend tool directly |
| `agent_cancel_pending_prompt` | `src-tauri/src/lib.rs` | Cancels a queued prompt before turn execution |
| `agent_cancel_user_prompt` | `src-tauri/src/lib.rs` | Cancels an active user turn and triggers cancellation tokens |
| `e2e_take_picker_override` | `src-tauri/src/e2e_picker.rs` | Consumes one armed native-dialog override (`None` in release) |
| `e2e_ui_enabled` | `src-tauri/src/e2e_ui_bridge.rs` | Reports whether the debug E2E UI bridge is active |
| `e2e_ui_report` | `src-tauri/src/e2e_ui_bridge.rs` | Submits frontend inspection payload for a registered `request_id` |
| `e2e_ui_report_dialog` | `src-tauri/src/e2e_ui_bridge.rs` | Reports shared-dialog open and close transitions (`reset = true` zeroes count) |
| `emitFrontendReadyOnce` | `src/app/App.tsx` | Signals backend once on initial mount that frontend event listeners are ready |

### LLM Provider and MCP External Protocols

- **LLM Providers (`src-tauri/llm-client/src/lib.rs`)**: `resolve_provider` and `provider_with_endpoint` dispatch across `OpenAi`, `Fireworks`, `OpenRouter`, `CustomOpenAi` (for example `http://192.168.0.75:4444/v1` or `http://192.168.0.100:8000/v1`, checked via `is_openai_compatible` and `is_supported`), `Anthropic` (custom auth header, message and tool formatting, `AnthropicStream`), and `Gemini` (custom auth, caching per `docs/architecture/gemini-caching-implementation.md`, `GeminiStream`). Local Ollama models connect through the local OpenAI-compatible runtime.
- **MCP Transports & Presets (`mcp-server.json`, `docs/architecture/external-mcp-integration.md`)**: Supports stdio, HTTP, SSE, and OAuth 2.1. Bundled presets cover `hn`, `yahoo-finance`, `ddg-search`, `serena`, `jules`, `brave-search` (via Docker stdio container), `fred`, `arxiv`, `gemini`, plus remote HTTP MCP endpoints `context7` (`https://mcp.context7.com/mcp`), `github` (`https://api.githubcopilot.com/mcp/`), and `exa` (`https://mcp.exa.ai/mcp`).
- **Prompt Skill Invocation**: Users invoke bundled skills inline via `@skill:<name>` syntax: `teamwork` (pipeline, hub-and-spoke, pair programming, persistent `org`), `divide-conquer`, `consensus-delegation`, `delegation-eval-loop`, `delegate`, `schedule`, `loop`, `call-me-back`, `setup-wizard`, `mcp-installer`, and `playbook-creator`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Agent Response Admission and Correlation Guard

Implemented in `src-tauri/agent-response-guards/src/lib.rs`, every assistant reply or tool callback entering a session passes through deterministic admission and correlation checks before mutating session state:

```rust
fn inspect_response_admission(
    status: GuardSessionStatus, token_cancelled: bool, cancel_pending: bool,
    allow_idle_tool_entry: bool, is_ui_tool: bool,
) -> Result<ResponseAdmissionDecision, &'static str> {
    if token_cancelled || cancel_pending {
        return Err(if is_ui_tool { "cancelled tool entry" } else { "workflow cancelled" });
    }
    match status {
        GuardSessionStatus::Idle | GuardSessionStatus::Paused => {
            if !allow_idle_tool_entry { return Err("idle response without tool calls"); }
            Ok(ResponseAdmissionDecision {
                should_mark_busy: true,
                skip_expected_response_id_check: true,
            })
        }
        GuardSessionStatus::Busy => Ok(ResponseAdmissionDecision {
            should_mark_busy: false,
            skip_expected_response_id_check: is_ui_tool,
        }),
    }
}
```

- `should_skip_expected_response_id_for_idle_tool_entry(status, has_tool_calls)` returns `true` only when `status` is `Idle` or `Paused` and `has_tool_calls` is `true`, allowing HTML UI template callbacks (`is_internal_ui_callback_tool_name`) or external MCP tool results to restart a paused or idle loop without a prior pending response ID.
- When `skip_expected_response_id_check` is `false`, `validate_expected_response_id(expected_response_id, received_message_id, is_ui_tool)` requires `expected_response_id == Some(received_message_id)`. Missing or mismatched IDs fail, and when `is_ui_tool` is `true` they are specifically classified as orphaned result errors.
- Cancelled tokens always reject even from `Idle`, preventing stale callbacks from reviving an aborted workflow.

### 2. Multi-Provider Streaming and Retry Orchestration

In `src-tauri/llm-client/src/lib.rs`, `complete` and `complete_with_deltas` serialize `ChatRequest` through the selected `ChatProvider`, open a streaming response, and feed chunks into the provider's `StreamParser` (`OpenAiStream`, `AnthropicStream`, or `GeminiStream`). Each parsed `StreamStep` incrementally updates the assembled `CompletedChat` (accumulating text, reasoning, `ToolCallDelta` fragments, and `Usage` metrics) while `complete_with_deltas` simultaneously forwards each `StreamDelta` to callers. Failures are classified into `LlmError` with `ErrorKind` and retried according to `RetryPolicy`. OpenAI requests automatically derive a prompt-cache key alongside temperature, max output tokens, and `ThinkingEffort`.

### 3. Profile Resolution and Multi-Instance WebView Isolation

In `src-tauri/src/bootstrap.rs`, startup follows a strict deterministic sequence:
1. `wants_demo_profile()` inspects CLI flags (`--demo`, `--profile demo`) and `LIBRAGENT_PROFILE`.
2. `load_dotenv_files()` calls `try_load_dotenv` in priority order: `.env.demo` for demo mode, `.env.dev` for debug builds, and `.env` as fallback.
3. `prepare_profile_runtime()` resolves `AppProfile` (`prod`, `dev`, `demo`), creates data directories, resets demo databases unless `LIBRAGENT_DEMO_PERSIST=1` (or forces wipe on `LIBRAGENT_DEMO_RESET=1`), initializes the backend descriptor namespace, emits the profile banner, and returns the SQLite URL.
4. `isolate_webview_user_data(data_dir)` first runs `sweep_dead_webview_dirs_with` on the `webview` directory under `data_dir`, deleting numeric PID subdirectories ONLY when a proof-of-death predicate confirms the owning PID is dead (preserving own PID, live PIDs, unprovable PIDs, and non-PID entries). Next, `webview_user_data_dir_for(data_dir, has_live_peer, pid)` returns `None` for the first backend (preserving the default WebView profile) and a private per-PID `webview` subdirectory only when a live peer already owns the profile. On Linux and macOS, overriding `XDG_CACHE_HOME` process-wide would redirect child tool caches (`npx`, `uv`, `pip`, browser sidecar), so concurrent WebViews on one profile log an explicit warning rather than mutating process-wide cache paths.

### 4. Schema Validation and Identifier Hardening

`validate_schema` (`src-tauri/src/db_schema_validator.rs`) executes after migrations via `validate_table_exists` and `validate_table_columns`. Both `table_exists` and `get_table_columns` reject malformed table identifiers containing quotes, semicolons, SQL comments, or whitespace before constructing SQLite metadata queries, and normalize returned column names to lowercase for deterministic comparison.

### 5. MCP Lifecycle Limits and E2E Bridge Semantics

- **MCP Startup Cap & Cleanup (`src-tauri/src/config.rs`)**: `mcp_server_startup_cap_seconds(session_wait_seconds)` returns `max(600, session_wait_seconds)` (default session wait `30` s yields a `600` s safety cap; a `900` s wait raises the cap to `900` s). Idle servers are reaped on a periodic loop governed by `mcp_idle_timeout_minutes()` and `mcp_cleanup_interval_minutes()` (both default `5` min). Excessive process polling is flagged after `poll_threshold()` consecutive polls (`5`).
- **E2E UI Bridge (`src-tauri/src/e2e_ui_bridge.rs`)**: Control-plane handlers call `register_request(request_id)` before emitting a UI inspection event; `put_report` sweeps expired entries (`sweep_expired`), rejects unregistered or already-answered IDs, and stores at most one payload for one-shot retrieval via `take_report`. `adjust_dialog_count(open)` increments or saturates at `0`, and `e2e_ui_report_dialog(..., reset=true)` resets stale counters across frontend reloads.

### 6. Frontend Settings Hydration Guard

In `src/app/App.tsx`, `useSettings()` initially reports `isLoading = false` before its first async fetch starts. `App` tracks a `hasStartedLoading` ref and only treats settings as authoritative once `hasStartedLoading.current && !isLoading`, preventing default UI scale values from overwriting persisted preferences during cold boot.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment Variables and Configuration Table

| Variable or Config Key | Source | Default | Behavior |
| --- | --- | --- | --- |
| `LIBRAGENT_PROFILE` | `.env.example`, `src-tauri/src/bootstrap.rs` | `prod` (or `dev` in debug) | Selects `prod`, `dev`, or `demo` profile |
| `LIBRAGENT_DATA_DIR`, `LIBRAGENT_DB_PATH` | `.env.example` | Profile-scoped path | Overrides app data root and SQLite database file path |
| `LIBRAGENT_DEMO_PERSIST`, `LIBRAGENT_DEMO_RESET` | `.env.example` | Clean slate in `demo` | Keeps demo DB across runs (`1`) or forces wipe (`1`) |
| `LIBRAGENT_MCP_ENABLE`, `LIBRAGENT_APP_CONTROL` | `.env.example`, `package.json` | Unset (`0`) | Enables App Control MCP bridge (`pnpm tauri:mcp`) |
| `LIBRAGENT_ENABLE_TUI` | `src-tauri/src/main.rs`, `src-tauri/src/bin/libragent_tui.rs` | Unset (disabled) | Required (`1`) to unlock hidden developer TUI mode |
| `LIBRAGENT_LLM_PROVIDER`, `LIBRAGENT_LLM_MODEL`, `LIBRAGENT_LLM_BASE_URL`, `LIBRAGENT_LLM_API_KEY`, `OPENAI_API_KEY` | `.env.example` | Unset | Seeds initial provider, model, base URL, and key into settings on boot |
| `LIBRAGENT_MAX_OUTPUT_SIZE` | `src-tauri/src/config.rs` | `104857600` (100 MB) | Caps captured child process stdout and stderr |
| `LIBRAGENT_MAX_FILE_SIZE` | `src-tauri/src/config.rs` | `104857600` (100 MB) | Caps file read and processing size |
| `LIBRAGENT_DEFAULT_EXECUTION_TIMEOUT` | `src-tauri/src/config.rs` | `30` (seconds) | Default shell and command execution timeout |
| `LIBRAGENT_GRACEFUL_SHUTDOWN_TIMEOUT` | `src-tauri/src/config.rs` | Configured seconds | Graceful termination window before forced kill |
| `MESSAGE_INDEX_SNIPPET_LENGTH` | `src-tauri/src/config.rs` | `200` (chars) | Max snippet length stored in message search index |
| `LIBRAGENT_POLL_THRESHOLD` | `src-tauri/src/config.rs` | `5` (polls) | Consecutive poll count triggering excessive-polling guard |
| `LIBRAGENT_MCP_IDLE_TIMEOUT_MINUTES`, `LIBRAGENT_MCP_CLEANUP_INTERVAL_MINUTES` | `src-tauri/src/config.rs` | `5`, `5` (minutes) | Idle MCP server eviction threshold and sweep cadence |
| `mcp_startup_timeout_seconds`, `mcp_tool_call_timeout_seconds` | `src-tauri/src/config.rs` | `30` s, `0` (disabled) | Session MCP startup wait and optional per-call timeout |
| `LIBRAGENT_BUILD_DIRTY` | `src-tauri/src/build_provenance.rs` | Compile-time flag | Emitted by build script; `"true"` marks dirty working tree |
| `base_url`, `api_key`, `model` | `bench_config.example.json` | Example endpoint | Benchmark runner LLM connection config |

### Error Taxonomy, Security, and Edge Cases

- **Structured Errors**: `LlmError` (`ErrorKind`) separates transient network, rate-limit, and terminal provider errors; `SchemaValidationError` reports missing tables, missing columns, or rejected identifiers; `agent-response-guards` emits explicit static rejection reasons distinguishing `workflow cancelled`, idle non-tool replies, and `orphaned result` UI callbacks. Browser error contracts are specified in `docs/architecture/browser-error-structured-types.md`.
- **Secret Isolation**: `capture_env_key()` removes the session API key from environment memory before any child process (`npx`, `uvx`, `docker`, shell tools, browser sidecar) is spawned.
- **Release Test-Hook Hardening**: `ui_bridge_enabled` requires a debug build, explicit opt-in environment variable, and explicit data directory; `e2e_take_picker_override` always returns `None` in release builds.
- **Platform Workarounds**: `prevent_browser_reload_plugin` disables `F5`, `Ctrl+R`, and `Ctrl+Shift+R`, including native Windows WebView2 accelerator keys before page JS runs; Linux startup applies NVIDIA DMA-BUF WebKit renderer workarounds before WebView instantiation; `run_with_visibility` chains panic hooks so TUI panics restore terminal mode cleanly.

### Deployment and Packaging

Desktop bundles are configured via `src-tauri/tauri.conf.json`, with a dedicated Linux AppImage ONNX Runtime build profile in `src-tauri/tauri.appimage-ort.conf.json`. Additional distribution targets include Docker (`docker/Dockerfile`, reviewed in `docs/docker-workspace-review.md` and `docs/docker-workspace-review-v2.md`), Snap (`snap/snapcraft.yaml`), Arch AUR (`aur/README.md`), Chrome Web Store zip packaging (`chrome-extension/manifest.json`), and static documentation builds (`website/package.json`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, Test, and Validation Commands

| Task | Command (`package.json`) | Notes |
| --- | --- | --- |
| Frontend dev server | `pnpm dev` | Runs builtin-service and execution-mode sync scripts, then Vite |
| Desktop dev with MCP bridge | `pnpm tauri:mcp` | Runs `LIBRAGENT_MCP_ENABLE=1 tauri dev` |
| Production frontend build | `pnpm build` | Syncs generated TS files, runs `tsc && vite build` (`build:nosync`) |
| Bundle size check | `pnpm perf:bundle` | Validates output against `scripts/bundle-size-budget.json` |
| AppImage ORT desktop build | `pnpm tauri:build:appimage-ort` | Uses `src-tauri/tauri.appimage-ort.conf.json` |
| Frontend unit tests | `pnpm test:run` / `pnpm test:run:validate` | Vitest suite |
| Frontend lint, format, dead code | `pnpm lint`, `pnpm format:check`, `pnpm dead-code` | ESLint, Prettier (`.prettierrc.json`), `unimported` (`.unimportedrc.json`) |
| Rust formatting & Clippy | `pnpm rust:fmt:check`, `pnpm rust:clippy:all`, `pnpm rust:check:all` | Enforces `-D warnings` across all Cargo features |
| Rust test suites | `pnpm rust:test`, `pnpm rust:test:edit-file` | Sequential `ci-test` profile; feature-isolated `workspace-edit-file` check |
| Governance & skill audits | `pnpm skills:audit`, `pnpm skills:mirror:check`, `pnpm tool-names:check`, `pnpm i18n:audit` | Validates bundled skills, mirror drift, tool naming, and 8-locale i18n |
| Full refactor validation | `pnpm refactor:validate` | Orchestrates lint, Vitest, Clippy, Rust tests, build, bundle budget, dead-code |
| Harbor agent benchmarks | `pnpm bench:hello`, `pnpm bench:terminal`, `pnpm bench:diverse`, `pnpm bench:session-e2e` | Uses `bench_config.example.json` schema and `benchmarks/harbor/README.md` |

### Ordered Reimplementation Steps

1. **Bootstrap Workspace & Pure Crates**: Initialize the Cargo workspace (`src-tauri/Cargo.toml`) and implement zero-Tauri crates first: `src-tauri/agent-response-guards/src/lib.rs` (all admission and ID correlation invariants) and `src-tauri/llm-client/src/lib.rs` (`ChatProvider`, OpenAI-compatible default engine, `Anthropic` and `Gemini` overrides, streaming parsers, and `RetryPolicy`).
2. **Persistence & Schema Integrity**: Implement `src-tauri/migration/src/lib.rs` with the 8 ordered SeaORM migrations (sessions, messages, assistants, `planning_todos`, `message_index_meta`, lineage, `max_fanout`, `knowledge_fts`, cascade deletes) and `src-tauri/src/db_schema_validator.rs` with identifier injection guards.
3. **Runtime Configuration & Profile Bootstrap**: Build `src-tauri/src/config.rs` (all env-backed defaults and the 600 s MCP startup safety cap), `src-tauri/src/build_provenance.rs`, `src-tauri/src/bootstrap.rs` (dotenv precedence, demo reset semantics, dead-PID WebView sweeping), and single-threaded secret capture (`capture_env_key`).
4. **Core Backend Services & MCP Runtime**: Implement `tauri_mcp_agent_lib` (`src-tauri/src/lib.rs`), wiring `SecureFileManager`, `InteractiveBrowserServer`, `MCPServerManager` (stdio, HTTP, SSE, OAuth 2.1, idle cleanup, `mcp-server.json` preset ingestion), agent workflow execution, and Tauri IPC command handlers.
5. **Multi-Mode Binaries**: Wire `src-tauri/src/main.rs` (GUI, browser sidecar flag, headless dispatch, gated TUI dispatch), `src-tauri/src/bin/liblet.rs`, and `src-tauri/src/bin/libragent_tui.rs`, plus `prevent_browser_reload_plugin` and `create_tauri_context`.
6. **React Frontend & WebMCP**: Build `src/app/main.tsx` and `src/app/App.tsx` with `SettingsProvider` hydration guard, pre-render cached UI scale, `emitFrontendReadyOnce`, startup milestone tracking, Tailwind and shadcn UI shell (`components.json`), i18n, and Web Worker WebMCP modules.
7. **Skills & E2E Test Bridges**: Add bundled coordination skill templates (`teamwork.json`, `src-tauri/bundled_skills/skill-creator/references/design-principles.md`, `src-tauri/bundled_skills/agent-init/references/templates/architecture-template.md`) and debug-gated `src-tauri/src/e2e_picker.rs` and `src-tauri/src/e2e_ui_bridge.rs`.
8. **Packaging & Verification**: Configure `src-tauri/tauri.conf.json`, `docker/Dockerfile`, `snap/snapcraft.yaml`, `chrome-extension/manifest.json`, and run `pnpm refactor:validate`, `pnpm rust:test`, `pnpm skills:audit`, and `pnpm perf:bundle`.

### Grounded Source Provenance

- **Entry Points**: `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/bin/liblet.rs`, `src-tauri/src/bin/libragent_tui.rs`, `src-tauri/agent-response-guards/src/lib.rs`, `src-tauri/llm-client/src/lib.rs`, `src-tauri/migration/src/lib.rs`, `src/app/main.tsx`, `src/app/App.tsx`
- **Core Rust Modules**: `src-tauri/src/bootstrap.rs`, `src-tauri/src/build_provenance.rs`, `src-tauri/src/config.rs`, `src-tauri/src/db_schema_validator.rs`, `src-tauri/src/e2e_picker.rs`, `src-tauri/src/e2e_ui_bridge.rs`
- **Manifests, Schemas, and Configs**: `package.json`, `pnpm-workspace.yaml`, `src-tauri/Cargo.toml`, `.cargo/config.toml`, `tsconfig.json`, `tsconfig.node.json`, `.env.example`, `.prettierrc.json`, `.unimportedrc.json`, `bench_config.example.json`, `components.json`, `mcp-server.json`, `teamwork.json`, `scripts/bundle-size-budget.json`, `src-tauri/tauri.conf.json`, `src-tauri/tauri.appimage-ort.conf.json`, `chrome-extension/manifest.json`, `website/package.json`, `docker/Dockerfile`, `snap/snapcraft.yaml`, `.github/dependabot.yml`
- **Documentation and Skills Referenced**: `README.md`, `README.de.md`, `README.es.md`, `aur/README.md`, `benchmarks/harbor/README.md`, `chrome-extension/README.md`, `website/README.md`, `docs/HANDBOOK.md`, `docs/user/README.md`, `docs/api/tauri-commands.md`, `docs/api/http_api.md`, `docs/api/types.md`, `docs/api/integrate_skills.md`, `docs/architecture/agent-workflow-architecture.md`, `docs/architecture/frontend-architecture.md`, `docs/architecture/external-mcp-integration.md`, `docs/architecture/builtin-tools-design-principles.md`, `docs/architecture/mcp-tool-response-design.md`, `docs/architecture/browser-error-structured-types.md`, `docs/architecture/gemini-caching-implementation.md`, `docs/architecture/codebase-feature-map.md`, `docs/docker-workspace-review.md`, `docs/docker-workspace-review-v2.md`, `src-tauri/bundled_skills/skill-creator/references/design-principles.md`, `src-tauri/bundled_skills/agent-init/references/templates/architecture-template.md`
- **Key Verified Symbols**: `main`, `App`, `StartupRouteMountMarker`, `run_with_sqlite_sync`, `prevent_browser_reload_plugin`, `create_tauri_context`, `configure_tauri_builder`, `run`, `run_with_visibility`, `GuardSessionStatus`, `ResponseAdmissionDecision`, `is_internal_ui_callback_tool_name`, `should_skip_expected_response_id_for_idle_tool_entry`, `inspect_response_admission`, `validate_expected_response_id`, `Migrator`, `Migrator.migrations`, `webview_user_data_dir_for`, `sweep_dead_webview_dirs_with`, `isolate_webview_user_data`, `wants_demo_profile`, `try_load_dotenv`, `load_dotenv_files`, `prepare_profile_runtime`, `build_dirty`, `max_output_size`, `graceful_shutdown_timeout`, `max_file_size`, `default_execution_timeout`, `message_index_snippet_length`, `poll_threshold`, `mcp_idle_timeout_minutes`, `mcp_cleanup_interval_minutes`, `mcp_startup_timeout_seconds`, `mcp_server_startup_cap_seconds`, `mcp_tool_call_timeout_seconds`, `SchemaValidationError`, `validate_schema`, `validate_table_exists`, `validate_table_columns`, `table_exists`, `get_table_columns`, `PickerOverride`, `set_picker_override`, `take_picker_override`, `e2e_take_picker_override`, `ui_bridge_enabled`, `BridgeStore`, `store`, `sweep_expired`, `register_request`, `put_report`, `take_report`, `adjust_dialog_count`, `dialog_open`, `e2e_ui_enabled`, `e2e_ui_report`, `e2e_ui_report_dialog`