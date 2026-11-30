# kaivyy/kabot — Reimplementation Specification

- **Rank**: 4
- **Repository**: `kaivyy/kabot`
- **URL**: https://github.com/kaivyy/kabot
- **Commit / Snapshot**: `7b2c500439361a3d8412f24f2ca8d97e78bd4e03` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

Kabot (`0.6.7`, MIT license) is a local-first, single-user autonomous AI assistant framework built in Python with a companion Node.js WhatsApp Web bridge. It replaces stateless chat wrappers with a persistent multi-channel control plane that preserves context across process restarts and executes multi-step engineering workflows (Brainstorm, Plan, then Execute).

Core capabilities in scope:
- **Stateful Hybrid Memory**: Two-tier persistence combining relational SQLite (exact conversation chains, facts, lessons, metadata) with ChromaDB embeddings, BM25 lexical scoring, reciprocal-rank fusion, temporal decay, and reranking (`README.md`, `MEMORY_SYSTEM.md`, `requirements-memory.txt`).
- **Multi-Channel Gateway and Dashboard**: Central runtime routing Telegram, Discord, Slack, WhatsApp, DingTalk, Lark, QQ, and email instances (`type:id`) alongside a web dashboard on port `18790`.
- **Python-Native MCP and Skills Runtime**: Per-session Model Context Protocol (`mcp`) server attachment plus workspace skill discovery and catalog installation.
- **Multi-Agent Orchestration**: Context-isolated workspace agents, role-based collaborative orchestration (`single` or `multi` mode), and asynchronous background sub-agents (`docs/multi-agent.md`, `docs/collaborative-orchestration.md`).
- **Operational Resilience**: LLM failover classification, fallback chains, OpenRouter model normalization, token cost analytics, self-repair diagnostics, zip configuration backups, and cross-platform OS service installation.

Explicit non-goals: multi-tenant SaaS hosting, cloud-managed user accounts, and automatic execution of third-party OS package managers (`npm` or Homebrew) during setup wizard skill synchronization (`README.md`).

## 2. Tech Stack, Runtime, and Dependencies

The core runtime targets **Python 3.11+** (tested on Python 3.12 across Ubuntu and macOS CI and packaged with `hatchling` in `pyproject.toml`). The WhatsApp bridge targets **Node.js 20+** and compiles strict ES2022 TypeScript ESM (`bridge/package.json`, `bridge/tsconfig.json`). Supported hosts span Linux, macOS, Windows, WSL2, Docker, and Android Termux (`docs/TERMUX_INSTALL.md`).

| Subsystem | Manifest | Key Dependencies and Versions | Purpose |
| :--- | :--- | :--- | :--- |
| CLI and TUI | `pyproject.toml` | `typer>=0.9.0`, `rich>=13.0.0`, `questionary>=2.0.0` | Command tree, Markdown panels, interactive setup wizard |
| Agent, LLM, MCP | `pyproject.toml` | `litellm>=1.0.0`, `mcp>=1.26.0`, `letta-client>=0.1.0`, `tenacity>=8.2.0` | Unified LLM routing, Python-native MCP runtime, retries |
| Config and Validation | `pyproject.toml` | `pydantic>=2.0.0`, `pydantic-settings>=2.0.0` | Typed configuration models and environment loading |
| Network and Parsing | `pyproject.toml` | `httpx[socks]>=0.25.0`, `socksio>=1.0.0`, `websockets>=12.0`, `websocket-client>=1.6.0`, `beautifulsoup4>=4.12.0`, `readability-lxml>=0.8.0`, `pypdf>=5.1.0` | Async HTTP, SOCKS proxies, WebSockets, web and PDF extraction |
| Messaging Channels | `pyproject.toml` | `python-telegram-bot[socks]>=21.0`, `slack-sdk>=3.26.0`, `dingtalk-stream>=0.4.0`, `lark-oapi>=1.0.0`, `qq-botpy>=1.0.0` | Native platform bot adapters |
| Search, Cron, System | `pyproject.toml` | `rank_bm25>=0.2.2`, `croniter>=2.0.0`, `loguru>=0.7.0`, `psutil>=5.9.0` | Lexical search, cron schedules, structured logs, host telemetry |
| Vector Memory Extra | `requirements-memory.txt` | `chromadb>=0.4.18`, `sentence-transformers>=2.2.0`, `numpy>=1.24.0`, `torch>=2.0.0`, `httpx>=0.25.0` | Local semantic embeddings and vector retrieval (Ollama optional) |
| WhatsApp Bridge | `bridge/package.json` | Baileys client `7.0.0-rc.9`, `ws` `^8.17.1`, `qrcode-terminal` `^0.12.0`, `pino` `^9.0.0`, `typescript` `^5.4.0` | WhatsApp Web protocol adapter over local WebSocket |
| Skill Extras | `kabot/skills/download-manager/requirements.txt`, `kabot/skills/local-places/pyproject.toml` | `requests>=2.31.0`; `fastapi>=0.110.0`, `httpx>=0.27.0`, `uvicorn[standard]>=0.29.0` | Skill-specific download utility and local places HTTP API |
| Dev and Docs Extras | `pyproject.toml` | `pytest>=7.0.0`, `pytest-asyncio>=0.21.0`, `ruff>=0.1.0`, `google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`, `mkdocs>=1.6.0,<2.0`, `mkdocs-material>=9.5.0`, `pymdown-extensions>=10.0.0` | Async test suite, lint, native Google Suite OAuth, documentation site |

## 3. Architecture, Directory Layout, and Module Structure

Kabot separates its architecture into six layers: CLI entrypoint and interactive REPL (`kabot.cli`), core runtime primitives (`kabot.core`), gateway web templates (`kabot.gateway`), bundled skills (`kabot.skills`), an out-of-process TypeScript WhatsApp bridge (`kabot-whatsapp-bridge`), and operational scripts for cross-platform deployment.

| File Path | Layer | Primary Responsibility and Exported Symbols |
| :--- | :--- | :--- |
| `kabot/__init__.py` | Package Root | Exports package metadata (`__version__`, `__logo__`) |
| `kabot/__main__.py` | Entry Point | Module runner invoking `kabot.cli.commands.app()` |
| `kabot/cli/commands.py` | CLI and REPL | Typer `app`, `main`, `version_callback`, `backup_create`, UTF-8 stdio setup, `readline` REPL helpers, Rich panel output |
| `kabot/cli/skill_catalog_builtin.json` | Skill Catalog | Built-in public skill manifest (`clawra-selfie` git source descriptor) |
| `kabot/core/command_router.py` | Core Routing | `CommandContext`, `CommandRegistration`, `CommandRouter` slash command registry and async dispatcher |
| `kabot/core/command_surfaces.py` | Core Routing | `CommandSurfaceSpec`, `normalize_slash_command_name`, `build_command_surface_specs`, `format_command_surface_help_text` |
| `kabot/core/commands_setup.py` | Core Wiring | `register_builtin_commands` binding help, status, benchmark, doctor, update, and system control services |
| `kabot/core/directives.py` | Turn Parsing | `DirectiveSet`, `DirectiveParser` inline turn directive parsing and badge formatting |
| `kabot/core/context_engine.py` | Context Layer | `ContextEngine`, `LegacyContextEngine` bounded conversation history compilation |
| `kabot/core/failover_error.py` | Resilience | `FailoverError`, `_classify_402_message`, `resolve_failover_reason`, `should_retry`, `should_fallback` |
| `kabot/core/heartbeat.py` | Event Stream | `HeartbeatInjector` async publisher and buffer for cron results, startup, and alert events |
| `kabot/core/cost_tracker.py` | Telemetry | `CostTracker` JSONL session transcript scanner and rolling usage window aggregator |
| `kabot/core/costs.py` | Telemetry | `resolve_model_pricing`, `estimate_cost_usd` per-million-token pricing calculator |
| `kabot/core/doctor.py` | Diagnostics | `DiagnosticResult`, `DoctorService` seven-stage environment health checker and auto-fixer |
| `kabot/core/backup.py` | Persistence | `create_backup`, `_should_include_file`, `_sha256_file` zip archiver with config-only exclusions |
| `kabot/core/daemon.py` | Operations | `generate_systemd_unit`, `generate_launchagent_plist`, platform service installers, `get_service_status` |
| `kabot/gateway/templates/sections/overview.html` | Gateway UI | HTML overview template for the web dashboard |
| `bridge/src/index.ts` | WhatsApp Bridge | Node.js CLI bootstrap, WebCrypto polyfill, signal handling, `BridgeServer` startup |
| `bridge/src/server.ts` | WhatsApp Bridge | `BridgeServer`, `SendCommand`, `SendMediaCommand`, `BridgeMessage` WebSocket relay to Baileys |
| `scraper.py` | Utility | Standalone top-level scraping script |
| `install.sh`, `install.ps1`, `start_kabot.sh`, `uninstall.sh`, `uninstall.ps1` | Lifecycle | Cross-platform one-command bootstrap, launch, and uninstall scripts |
| `deployment/install-linux-service.sh`, `deployment/install-kabot-service.ps1` | Deployment | Platform wrapper scripts for Linux systemd and Windows service installation |
| `Dockerfile`, `Dockerfile.sandbox` | Containers | Python 3.12 + Node.js 20 runtime container and sandbox image |

## 4. Entry Points and Execution Flow

Kabot exposes three primary runtime entry points:

1. **Python CLI (`kabot` console script via `pyproject.toml`, or `python -m kabot` via `kabot/__main__.py`)**:
   - Invokes `kabot.cli.commands:app`. On startup, `_ensure_utf8_stdio()` reconfigures `sys.stdout` and `sys.stderr` to UTF-8 (`errors="replace"`).
   - `main()` evaluates eager `-v` or `--version` (`version_callback`) before dispatching subcommands (`agents` and `mode` modules, `backup_create`, plus `config`, `gateway`, `agent`, `doctor`, `mcp`, and `status`).
   - In interactive REPL chat (`kabot/cli/commands.py`), `_enable_line_editing()` captures POSIX terminal attributes (`termios.tcgetattr`), initializes persistent history in the home `.kabot` `history` `cli_history` file, detects macOS `libedit` versus GNU `readline`, and registers `_save_history` and `_restore_terminal` hooks. Each turn awaits `_read_interactive_input_async()` (wrapping `input(_prompt_text())` in `asyncio.to_thread` and translating `EOFError` to `KeyboardInterrupt`), checks `_is_exit_command()`, flushes unread TTY bytes with `_flush_pending_tty_input()`, executes the turn, and prints `_print_agent_response()` inside a `rich.panel.Panel` after `_terminal_safe()` sanitization.

2. **Gateway Control Plane (`kabot gateway`)**:
   - Launches the persistent event loop, binds the web dashboard on port `18790` (`Dockerfile`, `kabot/gateway/templates/sections/overview.html`), initializes configured channel adapters, attaches Python-native MCP servers, registers built-in slash commands via `register_builtin_commands()` (`kabot/core/commands_setup.py`), and attaches a publisher to `HeartbeatInjector` (`kabot/core/heartbeat.py`).
   - **End-to-End Turn Pipeline**:
     ```text
     Inbound Message (CLI, Channel Adapter, or HeartbeatInjector)
       -> CommandRouter.is_command() & CommandRouter.route() [short-circuit if registered slash cmd]
       -> DirectiveParser.parse() [strip inline directives -> (clean_body, DirectiveSet)]
       -> ContextEngine.compile(session) + Hybrid Memory Retrieval + Session MCP Tools
       -> LiteLLM Provider Call [OpenRouter normalization + FailoverError retry and fallback loop]
       -> Session JSONL Persist (role, content, usage, timestamp) -> CostTracker analytics
       -> Channel Reply or Rich Terminal Panel Output
     ```

3. **WhatsApp WebSocket Bridge (`bridge/src/index.ts` and `bridge/src/server.ts`)**:
   - Polyfills `globalThis.crypto` with `node:crypto` `webcrypto` for ESM compatibility, reads `BRIDGE_PORT` (`3001`) and `AUTH_DIR` (home `.kabot` `whatsapp-auth`), instantiates `BridgeServer`, traps `SIGINT` and `SIGTERM` to invoke `BridgeServer.stop()`, and runs `BridgeServer.start()`.
   - `BridgeServer.start()` opens a `WebSocketServer`, starts `WhatsAppClient` with `onMessage`, `onQR`, and `onStatus` callbacks fanning out via `BridgeServer.broadcast()`, accepts Python WebSocket clients into `this.clients`, and executes incoming JSON commands in `BridgeServer.handleCommand()`.

## 5. Core Data Models, Schemas, and State

### Runtime Python Models

```python
@dataclass
class CommandContext: ...  # carries agent_loop, workspace, args, sender, channel metadata

@dataclass
class CommandRegistration:
    name: str                                                # normalized leading "/", lowercase
    handler: Callable[[CommandContext], Awaitable[str]]
    description: str = ""
    admin_only: bool = False

@dataclass(frozen=True)
class CommandSurfaceSpec: ...  # immutable spec: name, description, admin_only, source ("skill" or router)

@dataclass
class DirectiveSet: ...        # flags: think, verbose, json_output; raw_directives: dict[str, Any]

@dataclass
class DiagnosticResult:
    check_id: str; name: str; status: str; message: str      # produced by DoctorService checks
```

- **Context Compilation Schema (`kabot/core/context_engine.py`)**: `ContextEngine.compile(session)` accepts either a `dict` (`session["history"]` or `session["messages"]`) or an object exposing `.messages`, returning `list[dict[str, Any]]` with normalized `{"role": str, "content": Any}` records bounded by `max_messages >= 1` (default `50`).
- **Failover Error Contract (`kabot/core/failover_error.py`)**: `FailoverError(message: str, reason: FailoverReason)` encapsulates a typed `Literal` failure reason resolved from HTTP `status`, `message`, and provider `error_code`.
- **Usage Record and Cost Summary State (`kabot/core/cost_tracker.py`, `kabot/core/costs.py`)**: Session JSONL entries with `_type == "metadata"` are ignored. Valid assistant records require `role == "assistant"` (top-level or nested under `message`) and a non-empty `usage` dict. `CostTracker.get_summary()` produces aggregated totals, daily buckets keyed by parsed `date`, and rolling window summaries (`_build_usage_windows`, `_build_window_summary`) with deterministically sorted integer and float breakdowns (`_sort_int_map`, `_sort_float_map`).
- **Heartbeat State (`kabot/core/heartbeat.py`)**: `HeartbeatInjector` holds an optional async `publish_fn`, an internal `asyncio.Queue` (`_pending_events`, size via `pending_count`), and a bounded recent-events log exposed by `get_recent_events(limit=10)`.

### WhatsApp Bridge Wire Contracts (`bridge/src/server.ts`)

```typescript
interface SendCommand { type: 'send'; to: string; text: string; }
interface SendMediaCommand {
  type: 'send_media'; to: string;
  mediaType: 'image' | 'video' | 'audio' | 'document';
  path: string; caption?: string; mimetype?: string; fileName?: string;
}
interface BridgeMessage {
  type: 'message' | 'status' | 'qr' | 'error';
  [key: string]: unknown;
}
```

### Configuration, Catalog, and Persistence State

- **MCP Runtime Config (`README.md`)**: JSON object under top-level `"mcp"` containing `"enabled": bool` and `"servers": { "<server_id>": { "transport": "stdio", "command": str, "args": list[str] } }`.
- **Skill Catalog Schema (`kabot/cli/skill_catalog_builtin.json`)**: `{ "catalog_name": str, "skills": [{ "slug", "name", "description", "homepage", "tags": list[str], "install": { "git": str, "subdir": str } }] }`.
- **On-Disk State Invariants**: Under the user home `.kabot` root reside configuration JSON, CLI history (`history` then `cli_history`), WhatsApp credentials (`whatsapp-auth`), session JSONL transcripts, SQLite relational memory tables, ChromaDB vector collections, and backup zip archives. Backups exclude runtime-heavy subdirectories in config-only mode (`_CONFIG_EXCLUDED_DIRS` in `kabot/core/backup.py`) and record streaming SHA-256 checksums (`_sha256_file`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### CLI Interface (`kabot/cli/commands.py`, `README.md`)

| Command | Options and Arguments | Behavior |
| :--- | :--- | :--- |
| `kabot --version` | `-v`, `--version` (eager callback) | Prints installed package version via `version_callback` and exits |
| `kabot config` | Interactive `questionary` wizard | Configures AI provider keys, fallback ordering, native Google Suite auth, skills, channels |
| `kabot gateway` | Reads configured channels and port | Starts multi-channel bot gateway, MCP sessions, heartbeat, and web dashboard (`18790`) |
| `kabot agent` | `-m "<text>"` or interactive TTY | Executes one-shot prompt or launches persistent `readline` REPL |
| `kabot status` | Default container `CMD` | Reports runtime and service readiness |
| `kabot doctor` | `--fix`, or `routing` subcommand | Runs `DoctorService.run_all(auto_fix=...)` or routing guard sanity checks |
| `kabot mcp` | `status`, `example-config`, `inspect <id>` | Lists configured MCP servers, emits sample config, or inspects live server capabilities |
| `kabot agents` | `list`, `add <id> --model <m> --workspace <dir>`, `delete <id>` | Manages context-isolated multi-agent definitions (`kabot.cli.agents`) |
| `kabot mode` | `set single`, `set multi [--user-id <id>]`, `status` | Switches between single-agent and collaborative orchestration (`kabot.cli.mode`) |
| `kabot backup create` | `--source-dir`, `--dest-dir`, `--only-config` (default `True`), `--include-runtime` | Invokes `backup_create` -> `create_backup` to emit a zip archive |

### In-Chat Slash Commands, Directives, and Channel Routing

- **Slash Commands**: Built-ins registered by `register_builtin_commands` (`kabot/core/commands_setup.py`) include `/help` (aggregates static, router, and workspace skill surfaces via `build_command_surface_specs`), plus status, benchmark, doctor, update, system control, and `/model` directives. Telegram slash handlers strip bot mention suffixes via `normalize_slash_command_name`.
- **Inline Directives**: `DirectiveParser.parse` (`kabot/core/directives.py`) detects turn modifiers (think mode, verbose output, JSON output) and strips directive tokens from the clean prompt body.
- **Channel Addressing**: Multi-instance bots route via `type:id` (for example `telegram:work_bot`), while per-user orchestration scopes follow `user:<channel>:<chat_id>`.

### Network Protocols and HTTP Endpoints

| Surface | Endpoint or Transport | Protocol and Payload Contract |
| :--- | :--- | :--- |
| Gateway Web Dashboard | `http://localhost:18790` (`Dockerfile`, `kabot/gateway/templates/sections/overview.html`) | Serves HTML dashboard sections hydrated by payload builders referenced in `kabot/cli/commands.py` (`_build_dashboard_channel_rows`, `_build_dashboard_command_surface`, `_build_dashboard_config_summary`, `_build_dashboard_cost_payload`) |
| WhatsApp Bridge | `ws://localhost:3001` (`bridge/src/server.ts`, `BRIDGE_PORT`) | Inbound commands: `SendCommand` or `SendMediaCommand`; per-command responses: `{"type":"sent","to":...}` or `{"type":"error","error":...}`; server broadcasts: `BridgeMessage` (`message`, `qr`, `status`, `error`) |
| MCP Runtime | `stdio` child processes (`mcp>=1.26.0`, `README.md`) | JSON-RPC MCP tool, resource, and prompt discovery and invocation per session |
| Companion Skill API | FastAPI + Uvicorn (`kabot/skills/local-places/pyproject.toml`) | Local HTTP service for places lookup skill |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Slash Command Normalization and Command Surface Assembly

`kabot/core/command_surfaces.py` and `kabot/core/command_router.py` guarantee deterministic command precedence (`static_commands` -> registered router commands -> available workspace skills):

```python
def normalize_slash_command_name(value: str) -> str:
    raw = str(value or "").strip()
    if raw.startswith("/"):
        raw = raw[1:]
    raw = raw.split("@", 1)[0]           # drop Telegram bot mention suffix
    return raw.strip().lower().replace("-", "_").replace(" ", "_")

# build_command_surface_specs pipeline:
# 1. Normalize and validate static_commands -> append unique names to reserved set
# 2. Iterate router._commands via list_router_command_specs; log warning on invalid names
# 3. Load available workspace skills via SkillsLoader(workspace).list_skills(filter_unavailable=True)
#    excluding names already in reserved; truncate to max_commands if specified
# 4. format_command_surface_help_text separates non-skill vs skill commands and adds "[admin]" badges
```

`CommandRouter.route(message, context)` returns `None` immediately for non-slash messages or unregistered commands so normal text falls through to the agent loop; otherwise it splits whitespace into lowercase `cmd` and `args`, enforces `admin_only`, and awaits `reg.handler(context)`.

### 2. Bounded Context Compilation and Directive Parsing

- `DirectiveParser.parse(message)` (`kabot/core/directives.py`) returns `("", DirectiveSet())` for empty input; otherwise extracts directive tokens into `DirectiveSet` flags (`think`, `verbose`, `json_output`) and `raw_directives`, returning `(clean_body, directives)`. `format_active_directives` renders active badges only when `raw_directives` is non-empty.
- `LegacyContextEngine` (`kabot/core/context_engine.py`) clamps `max_messages = max(1, int(max_messages))`, extracts `history` or `messages`, slices the tail `raw_messages[-self.max_messages:]`, discards non-dict entries, and emits `{"role": ..., "content": ...}` pairs.

### 3. Provider Failover Classification and Model Routing

`kabot/core/failover_error.py` normalizes heterogeneous provider errors before retry or fallback decisions:
- `resolve_failover_reason(status=..., message=..., error_code=...)` inspects HTTP status codes, provider-specific error codes, and lowercased error strings. HTTP `402` responses route through `_classify_402_message(msg_lower)` to separate billing depletion from other payment or quota conditions.
- `should_retry(reason)` decides whether transient same-model retries (`tenacity`) are safe; `should_fallback(reason)` decides whether execution advances down the user-ordered fallback chain configured in the setup wizard. OpenRouter model IDs and provider routes are normalized prior to dispatch (`README.md`).

### 4. Session Cost Extraction and Rolling Windows

`CostTracker` (`kabot/core/cost_tracker.py`) and `kabot/core/costs.py` compute token spend without mutating transcripts:

```python
def resolve_model_pricing(model_id: str) -> dict[str, float]:
    mid = str(model_id or "").lower()
    if mid in MODEL_PRICING:
        return MODEL_PRICING[mid]
    for prefix, prices in MODEL_PRICING.items():
        if prefix != "default" and mid.startswith(prefix):
            return prices
    return MODEL_PRICING["default"]

def estimate_cost_usd(model_id: str, input_tokens: int, output_tokens: int) -> float:
    p = resolve_model_pricing(model_id)
    return (input_tokens / 1_000_000) * p["input"] + (output_tokens / 1_000_000) * p["output"]
```

- `_parse_timestamp_date` normalizes numeric epochs above `1_000_000_000_000` (milliseconds) by dividing by `1000.0`, accepts Unix seconds, and parses ISO-8601 strings by replacing trailing `Z` with `+00:00`.
- `_extract_assistant_usage_entry` skips `_type == "metadata"` and non-assistant rows, extracts `usage` from top-level or nested `message`, coerces counts via `_coerce_int`, composes model identifiers via `_compose_model_id`, estimates USD via `_extract_cost`, and aggregates into date-indexed rolling windows (`_build_usage_windows`, `_build_window_summary`).

### 5. Heartbeat Event Injection, Diagnostics, and Backup Archiving

- **Heartbeat (`kabot/core/heartbeat.py`)**: `HeartbeatInjector.inject_event(event_type, body, data=None, immediate=True)` records the event in recent history and either publishes immediately when `publish_fn` is set and `immediate=True`, or enqueues into `_pending_events`. Convenience methods `inject_cron_result`, `inject_startup`, and `inject_alert` standardize payloads; `flush_pending()` drains queued events and returns the count published.
- **Diagnostics (`kabot/core/doctor.py`)**: `DoctorService.run_all(auto_fix=False)` executes seven async checks (`_check_python_version`, `_check_dependencies`, `_check_config_file`, `_check_env_vars`, `_check_auth_keys`, `_check_database`, `_check_workspace`), optionally runs `_attempt_fix` on failed items, and renders `_format_report()`.
- **Backup (`kabot/core/backup.py`)**: `create_backup` validates `source_dir`, excludes subdirectories matching `_CONFIG_EXCLUDED_DIRS` (case-insensitive parent directory match in `_should_include_file`) when `only_config=True`, computes 1 MiB chunked SHA-256 digests (`_sha256_file`), and writes a timestamped zip archive.
- **Hybrid Memory and Auto-Planning (`README.md`, `MEMORY_SYSTEM.md`, `tests/test_autoplanner.py`)**: Every memory query runs dense embedding retrieval (ChromaDB) plus BM25 lexical retrieval (`rank_bm25`), merges via reciprocal-rank fusion, applies temporal decay, and reranks. Complex tasks flow through auto-planner generation, user confirmation (`tests/test_autoplanner_confirmation.py`), and step execution (`tests/test_autoplanner_execution.py`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Key or Variable | Scope and Default | Source and Purpose |
| :--- | :--- | :--- |
| `BRIDGE_PORT` | Env var, default `3001` | `bridge/src/index.ts` — WebSocket port for WhatsApp bridge |
| `AUTH_DIR` | Env var, default home `.kabot` `whatsapp-auth` | `bridge/src/index.ts` — Baileys authentication state directory |
| `KABOT_SKIP_BROWSER_BOOTSTRAP` | Env var, unset (`1` to skip) | `README.md`, `install.sh` — skips Playwright and Chromium setup on minimal hosts |
| `PYTHONUTF8`, `PIP_DISABLE_PIP_VERSION_CHECK` | CI env vars (`"1"`) | `.github/workflows/ci-matrix.yml` — deterministic UTF-8 and clean pip output |
| Token Mode (`boros` or `hemat`) | Config JSON, default `boros` | `README.md` — selects rich context (`boros`) versus reduced-token context (`hemat`) |
| `mcp.enabled`, `mcp.servers` | Config JSON | `README.md` — enables Python-native MCP runtime and per-server transport definitions |
| `agents.bindings` | Config JSON | `README.md` — binds isolated agent workspaces to channel instances |

### Error Handling and Boundary Cases

- **Cross-Platform Terminal Resilience (`kabot/cli/commands.py`)**: `_ensure_utf8_stdio()` and `_terminal_safe()` replace unencodable characters to avoid Windows `cp1252` crashes; `_prompt_text()` omits GNU readline `\001` and `\002` ANSI markers when `_USING_LIBEDIT` is active on macOS; `_restore_terminal()` restores saved `termios` attributes on exit; `_flush_pending_tty_input()` clears unread TTY keypresses via `TCIFLUSH`.
- **Defensive Parsing**: `CostTracker` returns `_empty_summary()` when `sessions_dir` is absent or unreadable and skips malformed rows; `ContextEngine` ignores non-dict session entries; `create_backup` raises `FileNotFoundError` or `NotADirectoryError` for invalid source paths; `DoctorService._check_python_version` distinguishes Python `>= 3.11` (`ok`) from `3.10` warnings and older failures.
- **Bridge Fault Isolation (`bridge/src/server.ts`)**: `BridgeServer` catches malformed JSON and Baileys send exceptions per WebSocket frame, returns `{"type":"error","error":...}` to the caller without crashing the server, prunes disconnected or errored sockets from `this.clients`, and guards `broadcast()` on `client.readyState === WebSocket.OPEN`.

### Deployment and Service Management

- **Docker (`Dockerfile`, `Dockerfile.sandbox`, `.dockerignore`)**: Built on the Astral `uv` Python 3.12 Debian Bookworm slim base image, installs Node.js 20, installs `kabot` via `uv pip install --system --no-cache .`, compiles the TypeScript WhatsApp bridge (`npm install && npm run build`), creates the container `.kabot` directory, exposes `18790`, and configures `ENTRYPOINT ["kabot"]` with `CMD ["status"]`.
- **Native OS Services (`kabot/core/daemon.py`)**: Generates and installs Linux systemd units (`generate_systemd_unit`, `install_systemd_service`, `deployment/install-linux-service.sh`), macOS launchd plists (`generate_launchagent_plist`, `install_launchd_service`, default label `com.kabot.agent`), Windows Task Scheduler jobs (`install_windows_task_service`, `deployment/install-kabot-service.ps1`), and Android Termux services (`install_termux_service`, `docs/TERMUX_INSTALL.md`), with unified inspection via `get_service_status()`.
- **CI and Release Pipelines**: `.github/workflows/ci-matrix.yml` runs cross-platform Python 3.12 regression suites on Ubuntu and macOS; `.github/workflows/docs.yml` builds `mkdocs.yml` with `--strict` and publishes to GitHub Pages; `.github/workflows/workflow.yml` builds wheels and sdists on `v*` tags for PyPI publication.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Install core package + dev tools (Python >= 3.11)
python -m pip install -e ".[dev]"

# 2. Optional: install hybrid vector memory stack and docs toolchain
python -m pip install -r requirements-memory.txt
python -m pip install -e ".[docs]" && mkdocs build --strict

# 3. Build and run the TypeScript WhatsApp bridge (Node.js >= 20, from bridge directory)
npm install && npm run build && npm start

# 4. Lint, test, and build release distributions (excludes quarantined tests)
ruff check .
python -m pytest -q
python -m build

# 5. First-time operator flow
kabot config && kabot doctor --fix && kabot mcp status && kabot gateway
```

`pyproject.toml` configures Ruff (`line-length = 100`, `target-version = "py311"`, rules `E`, `F`, `I`, `N`, `W`, ignoring `E501`) and Pytest (`asyncio_mode = "auto"`, `testpaths = ["tests"]`, ignoring quarantined cases documented in `tests/quarantine/README.md`). Container builds can be validated via `tests/test_docker.sh`.

### Ordered Reimplementation Steps

1. **Package Scaffold and Settings**: Initialize `pyproject.toml` with `hatchling`, package metadata (`kabot/__init__.py`), and typed Pydantic config schemas supporting providers, fallback chains, `boros` or `hemat` token modes, channel instances (`type:id`), agent bindings, and MCP server entries.
2. **Core Stateless Primitives**: Implement `kabot/core/costs.py`, `kabot/core/failover_error.py`, `kabot/core/directives.py`, and `kabot/core/context_engine.py` with full unit coverage for HTTP 402 classification, prefix pricing, directive stripping, and context bounds.
3. **Command Routing, Surfaces, and Heartbeat**: Build `kabot/core/command_router.py`, `kabot/core/command_surfaces.py`, `kabot/core/commands_setup.py`, and `kabot/core/heartbeat.py` to support normalized slash commands, dynamic workspace skill surfaces, and queued asynchronous system events.
4. **Operational Services**: Implement `kabot/core/cost_tracker.py`, `kabot/core/doctor.py`, `kabot/core/backup.py`, and `kabot/core/daemon.py` for transcript usage analytics, seven-stage health checks with auto-repair, SHA-256 zip backups, and OS service generation.
5. **Memory, MCP, and Agent Loop**: Implement SQLite + ChromaDB + `rank_bm25` hybrid retrieval (reciprocal-rank fusion, temporal decay, reranking), Python-native `mcp` stdio session management, auto-planner confirmation and execution workflows (`tests/test_autoplanner.py`, `tests/test_autoplanner_confirmation.py`, `tests/test_autoplanner_execution.py`, `tests/test_autoplanner_integration.py`), and multi-agent routing (`docs/multi-agent.md`, `docs/collaborative-orchestration.md`).
6. **Channels, Dashboard, and WhatsApp Bridge**: Wire Telegram, Discord, Slack, DingTalk, Lark, QQ, and email (`tests/test_email_channel.py`) adapters, port `18790` dashboard views (`kabot/gateway/templates/sections/overview.html`), and the Node.js TypeScript bridge (`bridge/src/index.ts`, `bridge/src/server.ts`).
7. **CLI Entry Point and Packaging**: Assemble `kabot/cli/commands.py`, `kabot/__main__.py`, cross-platform installers (`install.sh`, `install.ps1`), and `Dockerfile`, then verify with `tests/test_package_metadata.py`, `tests/test_tool_validation.py`, `tests/test_mkdocs_theme_css.py`, and `tests/reproduce_agent_context.py`.

### Grounded Source Provenance

- **Manifests and Configs**: `pyproject.toml`, `requirements-memory.txt`, `Dockerfile`, `Dockerfile.sandbox`, `.dockerignore`, `.gitignore`, `bridge/package.json`, `bridge/tsconfig.json`, `mkdocs.yml`, `kabot/cli/skill_catalog_builtin.json`, `kabot/skills/download-manager/requirements.txt`, `kabot/skills/local-places/pyproject.toml`, `.github/workflows/ci-matrix.yml`, `.github/workflows/docs.yml`, `.github/workflows/workflow.yml`.
- **Entry Points and Core Modules**: `kabot/__init__.py`, `kabot/__main__.py`, `kabot/cli/commands.py` (`_ensure_utf8_stdio`, `_enable_line_editing`, `_flush_pending_tty_input`, `_save_history`, `_restore_terminal`, `_prompt_text`, `_terminal_safe`, `_print_agent_response`, `_is_exit_command`, `_read_interactive_input_async`, `version_callback`, `main`, `backup_create`), `kabot/core/backup.py` (`_sha256_file`, `_should_include_file`, `create_backup`), `kabot/core/command_router.py` (`CommandContext`, `CommandRegistration`, `CommandRouter`), `kabot/core/command_surfaces.py` (`CommandSurfaceSpec`, `normalize_slash_command_name`, `is_basic_slash_command_name`, `list_router_command_specs`, `list_workspace_skill_command_specs`, `build_command_surface_specs`, `format_command_surface_help_text`), `kabot/core/commands_setup.py` (`register_builtin_commands`), `kabot/core/context_engine.py` (`ContextEngine`, `LegacyContextEngine`), `kabot/core/cost_tracker.py` (`CostTracker`), `kabot/core/costs.py` (`resolve_model_pricing`, `estimate_cost_usd`), `kabot/core/daemon.py` (`generate_systemd_unit`, `generate_launchagent_plist`, `install_systemd_service`, `install_launchd_service`, `install_windows_task_service`, `install_termux_service`, `get_service_status`), `kabot/core/directives.py` (`DirectiveSet`, `DirectiveParser`), `kabot/core/doctor.py` (`DiagnosticResult`, `DoctorService`), `kabot/core/failover_error.py` (`FailoverError`, `_classify_402_message`, `resolve_failover_reason`, `should_retry`, `should_fallback`), `kabot/core/heartbeat.py` (`HeartbeatInjector`), `bridge/src/index.ts`, `bridge/src/server.ts` (`BridgeServer`, `SendCommand`, `SendMediaCommand`, `BridgeMessage`), `kabot/gateway/templates/sections/overview.html`, `scraper.py`.
- **Documentation, Deployment, and Tests**: `README.md`, `HOW_TO_USE.MD`, `IDENTITY.md`, `MEMORY_SYSTEM.md`, `CHANGELOG.md`, `LICENSE`, `kabot/skills/README.md`, `docs/AI-AS-DEVELOPER-GAP-ANALYSIS.md`, `docs/TERMUX_INSTALL.md`, `docs/collaborative-orchestration.md`, `docs/multi-agent.md`, `install.sh`, `install.ps1`, `start_kabot.sh`, `uninstall.sh`, `uninstall.ps1`, `deployment/install-linux-service.sh`, `deployment/install-kabot-service.ps1`, `tests/conftest.py`, `tests/reproduce_agent_context.py`, `tests/test_autoplanner.py`, `tests/test_autoplanner_confirmation.py`, `tests/test_autoplanner_execution.py`, `tests/test_autoplanner_integration.py`, `tests/test_docker.sh`, `tests/test_email_channel.py`, `tests/test_mkdocs_theme_css.py`, `tests/test_package_metadata.py`, `tests/test_tool_validation.py`, `tests/quarantine/README.md`.