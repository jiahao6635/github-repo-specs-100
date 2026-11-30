# CockpitClaw/claw-agent — Reimplementation Specification

- **Rank**: 71
- **Repository**: `CockpitClaw/claw-agent`
- **URL**: https://github.com/CockpitClaw/claw-agent
- **Commit / Snapshot**: `4f4945b03317f8d1e1a4fd9059bc26278f3a91b8` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Claw Agent (`CockpitClaw/claw-agent`) is a local, natural-language browser and edge-device agent that executes multi-step web and application workflows from a single user sentence. Rather than replaying static click macros, it runs an iterative perceive, plan, act, and verify loop over a live Google Chrome browser on macOS or an Android WebView and native accessibility layer on smart-cockpit head units.

Core capabilities include:
- **Decision layer**: a Go agent runtime (`picoclaw`) providing LLM tool calling, session persistence, context compaction, model fallback, steering, runtime hooks, event broadcasting, and declarative Markdown skills.
- **Desktop browser execution**: a Go Model Context Protocol (MCP) server (`browser-mcp`) driving Chrome over the Chrome DevTools Protocol (CDP) via 33 tools covering navigation, semantic DOM snapshots, cross-site extraction, media control, JD shopping, and Maoyan movie ticketing.
- **In-vehicle execution**: a symmetric Android companion application (`android`) exposing WebView CDP and native accessibility automation on port `19003`, guided by automotive skills (`car-skills/car-native/SKILL.md` and `car-skills/fallback-webview/SKILL.md`).
- **Memory evaluation**: an embedded LOCOMO benchmark CLI (`membench`) comparing legacy session history against the `seahorse` retrieval store.

Explicit boundaries and non-goals:
- Human-in-the-loop safety gates pause automation before login challenges, sensitive credentials, order confirmation, and final payment.
- The system is a demo-validated architecture (macOS Chrome, in-car WebView, and in-car native Android) rather than a hardened production automotive safety stack; top-level helper scripts target macOS hosts and `arm64-v8a` Android devices over `adb`.

## 2. Tech Stack, Runtime, and Dependencies

The repository combines two Go modules, a Kotlin Gradle Android application, Bash orchestration scripts, Docker manifests, and a Python tool verification script.

| Layer | Language & Runtime | Build System & Manifest | Primary Dependencies & Characteristics |
| --- | --- | --- | --- |
| Root MCP Server (`browser-mcp`) | Go `1.25` | `go.mod` (`module claw-agent`) | `https://github.com/gorilla/websocket` `v1.5.3` for CDP WebSocket transport; Go standard library HTTP server |
| Agent Runtime (`picoclaw`) | Go (`CGO_ENABLED=0` default) | `picoclaw/go.mod`, `picoclaw/Makefile` | Module `https://github.com/sipeed/picoclaw`; `https://github.com/spf13/cobra` CLI; build tags `goolm,stdjson`; sub-1s warm startup, ~0.5% CPU, ~38 MB RAM |
| Web Console Launcher | Go (`CGO_ENABLED=1` on Darwin) | `picoclaw/web/Makefile`, `picoclaw/Makefile` | Built via `build-launcher` target; authentication endpoints in `picoclaw/web/backend/api/auth.go` |
| Android Companion App | Kotlin, Jetpack Compose | `android/build.gradle`, `android/settings.gradle`, `android/app/build.gradle`, `android/gradle/libs.versions.toml` | Gradle project `ClawAgent` (`:app`), Foojay toolchain plugin `1.0.0`, Google Maven and Maven Central repositories (`FAIL_ON_PROJECT_REPOS`), targets `arm64-v8a` (verified on Android 16) |
| Orchestration & Testing | Bash, Python 3, Docker | `scripts/setup.sh`, `test_generic_tools.py`, `picoclaw/docker/Dockerfile` | Google Chrome with CDP enabled, `adb` for head units, OpenAI-compatible cloud LLMs or local Ollama |
| Quality & Packaging | Go tooling | `picoclaw/.golangci.yaml`, `picoclaw/.goreleaser.yaml` | Static linting, multi-architecture cross-compilation (`linux`, `darwin`, `windows` across `amd64`, `arm64`, `loong64`, `riscv64`, `mipsle`) |

## 3. Architecture, Directory Layout, and Module Structure

The architecture strictly separates **decision logic** (LLM reasoning, skills, hooks, session memory) from **execution adapters** (MCP servers controlling Chrome or Android). A Markdown platform registry (25 platform entries with capability tags, desktop URLs, selectors, loading hints, and fallback chains per `README.md`) decouples site-specific strategy from tool primitives.

| Subsystem | Key Files | Responsibilities |
| --- | --- | --- |
| Root Config & Docs | `README.md`, `README.zh.md`, `.env.example`, `config/picoclaw.config.json`, `go.mod`, `LICENSE` | Project documentation, environment template, PicoClaw v3 runtime configuration, root Go module manifest |
| Orchestration Scripts | `scripts/setup.sh`, `scripts/launch-chrome.sh`, `scripts/start.sh`, `scripts/setup-car.sh`, `scripts/deploy-car.sh` | macOS build, Chrome CDP launch, persistent `browser-mcp` startup, Android cross-compile, APK assembly, `adb` push and execution |
| Browser MCP Core | `browser-mcp/server.go`, `browser-mcp/cdp.go`, `browser-mcp/sessions.go`, `browser-mcp/pages.go`, `browser-mcp/snapshot.go`, `browser-mcp/util.go` | Streamable HTTP MCP server (`19002`), optional Bearer auth, CDP WebSocket client, session state, tab discovery and reuse, semantic DOM snapshot indexing with stable element references |
| Browser MCP Tools | `browser-mcp/generic_tools.go`, `browser-mcp/generic_helpers.go`, `browser-mcp/jd_tools.go`, `browser-mcp/jd_helpers.go`, `browser-mcp/maoyan_tools.go`, `browser-mcp/maoyan_helpers.go` | 33 tools across four groups: browser primitives, cross-site semantic helpers (search links, text extraction, JS, iframe, media), JD size helpers, Maoyan cinema and showtime helpers |
| Android Companion | `android/app/src/main/java/com/clawagent/WebViewRemoteControlActivity.kt`, `android/gradlew`, `android/gradle.properties`, `android/gradle/gradle-daemon-jvm.properties` | In-vehicle remote-controlled WebView and native accessibility execution host (`android-mcp` hard-coded to port `19003`) |
| In-Vehicle Skills | `car-skills/car-native/SKILL.md`, `car-skills/fallback-webview/SKILL.md` | Declarative playbooks routing tasks between native Android automotive apps and WebView fallback |
| Agent Runtime Core | `picoclaw/cmd/picoclaw/main.go`, `picoclaw/cmd/picoclaw/dns_noresolv.go`, `picoclaw/pkg/agent/agent.go`, `picoclaw/pkg/agent/agent_command.go`, `picoclaw/pkg/agent/agent_event.go`, `picoclaw/pkg/env.go`, `picoclaw/onboard_workspace_embed.go` | CLI bootstrap, Termux SSL init, Android fallback DNS resolver, `AgentLoop` lifecycle, slash commands, explicit skill queueing, MCP schema summarization, hooks, and runtime event bus |
| Memory Benchmark | `picoclaw/cmd/membench/main.go`, `picoclaw/cmd/membench/locomo.go`, `picoclaw/cmd/membench/ingest.go`, `picoclaw/cmd/membench/legacy_store.go`, `picoclaw/cmd/membench/eval.go`, `picoclaw/cmd/membench/eval_llm.go`, `picoclaw/cmd/membench/llm_client.go`, `picoclaw/cmd/membench/metrics.go` | LOCOMO dataset loader, legacy session vs `seahorse` ingestion, token F1 and recall hit-rate evaluation, concurrent LLM answer generation and judge scoring |
| Build, Web & Fixtures | `picoclaw/scripts/copydir.go`, `picoclaw/web/backend/api/auth.go`, `picoclaw/examples/pico-echo-server/main.go`, `picoclaw/integration/fixtures/mcp-streamable-server/main.go`, `picoclaw/workspace/skills/tmux/scripts/find-sessions.sh`, `test_generic_tools.py` | Repo-confined workspace copier for `go generate`, web console auth API, echo and streamable MCP test fixtures, tmux helper, Python generic tool tests |

## 4. Entry Points and Execution Flow

1. **macOS End-to-End Flow (`scripts/setup.sh` -> `scripts/launch-chrome.sh` -> `scripts/start.sh`)**:
   - `scripts/setup.sh` compiles the `picoclaw` binary and `browser-mcp` server.
   - `scripts/launch-chrome.sh` opens a visible Google Chrome instance with CDP remote debugging bound to `CDP_PORT` (`9222`).
   - `scripts/start.sh` loads environment settings modeled on `.env.example`, starts (or reuses when `MCP_KEEP_ALIVE=1`) `browser-mcp/server.go` on `MCP_PORT` (`19002`), and invokes `picoclaw` with the user's request.
2. **In-Vehicle Android Flow (`scripts/setup-car.sh` -> `scripts/deploy-car.sh`)**:
   - `scripts/setup-car.sh` cross-compiles `picoclaw` for Linux `arm64`, builds the Android APK via `android/gradlew`, and renders head-unit configuration pointing to port `19003`.
   - `scripts/deploy-car.sh` pushes binaries, configuration, skills, and APK to a target reachable via `adb`. Passing `-m` executes a single-turn request; omitting `-m` prints interactive TTY shell instructions because non-TTY `adb shell` invocations cannot start readline prompts.
   - At binary startup on Android, `init()` in `picoclaw/cmd/picoclaw/dns_noresolv.go` installs an explicit DNS resolver when standard system `resolv.conf` is absent.
3. **PicoClaw CLI & Agent Loop (`picoclaw/cmd/picoclaw/main.go`, `picoclaw/pkg/agent/agent.go`)**:
   - `main()` invokes `initTermuxSSL()`, initializes terminal styling via `cliui.Init(earlyColorDisabled())`, prints `plainBanner` or colored `banner`, checks `TZ` and `ZONEINFO`, and executes the Cobra command tree returned by `NewPicoclawCommand()` (with `syncCliUIColor`).
   - `AgentLoop.Run(ctx)` sets `running` atomically, initializes hooks (`ensureHooksInitialized`) and MCP clients (`ensureMCPInitialized`), then polls inbound work on a `100ms` `time.Ticker` until `ctx.Done()` or `AgentLoop.Stop()`.
   - Inbound messages pass through `AgentLoop.handleCommand` (and `AgentLoop.applyExplicitSkillCommand` for explicit skill activation) before entering `AgentLoop.runAgentLoop`, which iteratively calls the LLM, dispatches MCP tool calls, emits scoped runtime events via `AgentLoop.emitEvent`, and returns the final response or pauses at a human-in-the-loop boundary.
4. **Auxiliary Entry Points**:
   - `picoclaw/cmd/membench/main.go` (`main()`) suppresses `seahorse` INFO logs (`logger.SetLevel(logger.WARN)`) and dispatches `ingest`, `eval`, `report`, or `all`.
   - `picoclaw/scripts/copydir.go` (`main()`) copies embedded workspace directories safely during `picoclaw/Makefile` `generate`.
   - `picoclaw/examples/pico-echo-server/main.go` and `picoclaw/integration/fixtures/mcp-streamable-server/main.go` serve as standalone test harnesses.

## 5. Core Data Models, Schemas, and State

### Runtime Configuration Schema (`config/picoclaw.config.json`)

The agent configuration uses schema `"version": 3` with environment variable interpolation (`${VAR}`). Key fields and defaults:

```json
{
  "version": 3,
  "session": { "dimensions": ["chat"] },
  "agents": {
    "defaults": {
      "restrict_to_workspace": true, "allow_read_outside_workspace": false,
      "model_name": "${PICOCRAW_MODEL_NAME}", "max_tokens": 65536,
      "max_tool_iterations": 200, "summarize_message_threshold": 10,
      "summarize_token_percent": 75, "steering_mode": "one-at-a-time",
      "max_llm_retries": 2, "llm_retry_backoff_secs": 2,
      "tool_feedback": { "enabled": false, "max_args_length": 300, "separate_messages": false }
    }
  },
  "evolution": { "min_task_count": 2, "min_success_ratio": 0.7 },
  "gateway": { "host": "localhost", "port": 18790, "hot_reload": false, "log_level": "warn" },
  "events": { "logging": { "enabled": true, "include": ["agent.*"], "min_severity": "info" } },
  "hooks": {
    "enabled": true,
    "defaults": { "observer_timeout_ms": 500, "interceptor_timeout_ms": 5000, "approval_timeout_ms": 60000 }
  },
  "tools": { "allow_read_paths": null, "allow_write_paths": null, "filter_sensitive_data": true, "filter_min_length": 8 }
}
```

Additional top-level sections in `config/picoclaw.config.json`:
- `model_list`: array containing `"default"` (OpenAI-prefixed `${LLM_MODEL_ID}`, `api_keys: ["${LLM_API_KEY}"]`, `api_base: "${LLM_API_BASE}"`, `thinking_level: "${LLM_THINKING_LEVEL}"`) and `"ollama-local"` (`api_keys: ["ollama"]`, `api_base: "http://127.0.0.1:11434/v1"`).
- `agents.defaults.subturn`: `max_depth`, `max_concurrent`, `default_timeout_minutes`, `default_token_budget`, `concurrency_timeout_sec` (all `0` by default).
- `agents.defaults.turn_profile`: `enabled` (`false`) plus override maps `history`, `system_prompt`, `skills`, and `tools`.
- `channel_list`: 16 messaging adapters (all `enabled: false`): `deltachat`, `dingtalk`, `discord`, `feishu`, `irc`, `line`, `maixcam`, `matrix`, `onebot`, `pico`, `qq`, `slack`, `telegram`, `wecom`, `weixin`, `whatsapp`, each carrying `type`, `reasoning_channel_id`, `group_trigger`, `typing`, `placeholder`, and adapter-specific `settings`.

### Core Go Domain Structs

```go
// picoclaw/pkg/agent/agent.go & agent_event.go
type AgentLoop struct { /* atomic running flag, config, registry, cmdRegistry, hooks, MCP, event bus */ }
type processOptions struct { /* normalized per-turn execution overrides */ }
type continuationTarget struct { /* pending continuation metadata */ }
type turnEventScope struct { /* agentID, sessionKey, *TurnContext -> meta(iteration, source, tracePath) HookMeta */ }

// picoclaw/cmd/membench/locomo.go, ingest.go, legacy_store.go, eval.go, llm_client.go
type LocomoSample struct { SampleID string; Conversation map[string]json.RawMessage /* + QA slice */ }
type LocomoTurn struct { Speaker string; Text string /* + dia_id */ }
type LocomoQA struct { Question string; Answer json.RawMessage; AdversarialAnswer string }
type ConvMap map[string]int64
type SeahorseIngestResult struct { Engine *seahorse.Engine; ConvMap ConvMap }
type LegacyStore struct { sm *session.SessionManager }
type EvalResult struct { Mode string; SampleID string; Agg AggMetrics /* + []QAResult */ }
type QAResult struct { TokenF1 float64 /* sentinel -1.0 for LLM API or judge parse failure */ }
type AggMetrics struct { OverallF1, OverallHitRate float64; TotalQuestions, ValidF1Count int; ByCategory map[int]*CatMetrics }
type LLMClientOptions struct { BaseURL, Model, APIKey string; NoThinking bool; MaxRetries int; Timeout time.Duration }
```

### State Invariants

- **Pending skill queue** (`picoclaw/pkg/agent/agent_command.go`): `setPendingSkills`, `takePendingSkills`, and `clearPendingSkills` key pending skills by `sessionKey`; taking consumes them atomically for the next turn.
- **Event immutability** (`picoclaw/pkg/agent/agent_event.go`): `emitEvent` clones both `HookMeta` and `TurnContext` before constructing `runtimeevents.Event{Kind, Source: {Component: "agent", Name: AgentID}, Scope, Correlation}` so asynchronous listeners cannot race on live turn state.
- **Browser MCP state** (`browser-mcp/sessions.go`, `pages.go`, `snapshot.go`): active CDP WebSocket sessions map logical pages and tabs to Chrome targets, while semantic DOM snapshots assign deterministic element references per observation cycle.
- **LOCOMO session keys** (`picoclaw/cmd/membench/legacy_store.go`, `ingest.go`): `LegacyStore` namespaces every sample as `"locomo-" + sample.SampleID`, whereas `IngestSeahorse` binds each `sample.SampleID` to a persistent `int64` conversation ID in `ConvMap`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### CLI Commands

| Command | Source File | Flags & Arguments | Behavior & Exit Codes |
| --- | --- | --- | --- |
| `picoclaw` | `picoclaw/cmd/picoclaw/main.go` | `--no-color`; subcommands `version`, `onboard`, `status`, agent and gateway modes | Starts CLI, onboarding, status panel, or `AgentLoop`; silences default Cobra errors and prints formatted `cliui` panels to stderr |
| `membench ingest` | `picoclaw/cmd/membench/main.go` | `--data DIR` (required), `--out DIR` (default `bench-out`) | Loads LOCOMO JSON files and populates legacy and `seahorse` stores |
| `membench eval` | `picoclaw/cmd/membench/main.go` | `--data`, `--out`, mode selector, `--api-base`, `--model`, `--api-key`, `--timeout`, concurrency, no-thinking flag | Runs `EvalLegacy`, `EvalSeahorse`, `EvalLegacyLLM`, or `EvalSeahorseLLM` and saves per-sample and aggregated JSON outputs |
| `membench report` | `picoclaw/cmd/membench/main.go` | `--out DIR` | Scans per-sample `eval_` JSON files in output dir and prints comparative tables via `PrintComparison` |
| `membench all` | `picoclaw/cmd/membench/main.go` | Combines `ingest`, `eval`, and `report` flags | Runs end-to-end benchmark sequence (`runAll`) |
| `go run picoclaw/scripts/copydir.go SRC DST` | `picoclaw/scripts/copydir.go` | Exactly 2 positional path arguments (supports `${codespace}` token) | Copies directory tree within repo root; exits `2` on wrong arg count, `1` on validation or IO error, `0` on success |
| `scripts/start.sh "QUERY"` | `scripts/start.sh` | Single-sentence natural-language query or interactive REPL | Ensures `browser-mcp` is listening and executes `picoclaw` |
| `scripts/deploy-car.sh` | `scripts/deploy-car.sh` | Optional `-m "QUERY"` for one-shot device run | Pushes artifacts over `adb` and runs task or prints interactive TTY instructions |

### Network, MCP, CDP, and LLM Protocols

| Interface | Endpoint (Default) | Protocol & Auth | Contract |
| --- | --- | --- | --- |
| macOS Browser MCP | `http://127.0.0.1:19002` (`MCP_PORT`) | Streamable HTTP MCP; optional `Authorization: Bearer TOKEN` (`MCP_AUTH_TOKEN`) | Exposes **33 tools** across 4 groups (`browser-mcp/server.go`): (1) browser primitives (`pages.go`, `snapshot.go`, `sessions.go`, `cdp.go`), (2) cross-site semantic helpers (`generic_tools.go`, `generic_helpers.go`), (3) JD size helpers (`jd_tools.go`, `jd_helpers.go`), (4) Maoyan cinema and showtime helpers (`maoyan_tools.go`, `maoyan_helpers.go`) |
| Android In-Vehicle MCP | `http://127.0.0.1:19003` (hard-coded) | Streamable HTTP MCP (ignores `MCP_PORT`) | Implemented by Android companion (`android/app/src/main/java/com/clawagent/WebViewRemoteControlActivity.kt`); combines WebView CDP and native Android accessibility controls |
| Chrome DevTools Protocol | `http://127.0.0.1:9222` (`CDP_PORT`) | HTTP target discovery + JSON-RPC over WebSocket (`gorilla` `websocket` `v1.5.3`) | Controlled by `browser-mcp/cdp.go` for DOM inspection, navigation, JavaScript and iframe evaluation, input dispatch, screenshots, and media state |
| OpenAI-Compatible LLM API | `POST https://api.openai.com/v1` (`LLM_API_BASE`) or `POST http://127.0.0.1:11434/v1` (Ollama) | HTTPS or HTTP JSON (`Authorization: Bearer LLM_API_KEY`) | Standard chat completions (`chatRequest`, `chatMessage`, `chatResponse`); also used by `membench` (`MEMBENCH_API_BASE` default `http://127.0.0.1:8080/v1`) |
| PicoClaw Gateway & Web Auth | `http://localhost:18790` (`gateway.host`, `gateway.port`) | HTTP JSON | Gateway daemon (`config/picoclaw.config.json`) and web launcher authentication handlers (`picoclaw/web/backend/api/auth.go`) |
| Optional Messaging Channels | Disabled in `config/picoclaw.config.json` | Webhooks & WebSockets | Configurable adapters including `http://0.0.0.0:18791/webhook/line`, `ws://127.0.0.1:3001` (OneBot), `ws://localhost:3001` (WhatsApp bridge), `wss://openws.work.weixin.qq.com` (WeCom), `https://ilinkai.weixin.qq.com/` (Weixin), `https://matrix.org` (Matrix) |

### Key Public Go Interfaces (`picoclaw/pkg/agent/`)

- Lifecycle: `AgentLoop.Run(ctx context.Context) error`, `AgentLoop.Stop()`, `AgentLoop.Close()`, `AgentLoop.ReloadProviderAndConfig(ctx context.Context, provider providers.LLMProvider, cfg *config.Config) error`
- Hooks & Events: `AgentLoop.MountHook(reg HookRegistration) error`, `AgentLoop.UnmountHook(name string)`, `AgentLoop.RuntimeEvents() runtimeevents.EventChannel`, `AgentLoop.RuntimeEventStats() runtimeevents.Stats`, `AgentLoop.RuntimeEventBus() runtimeevents.Bus`
- Command & Schema Helpers: `AgentLoop.buildCommandsRuntime(ctx, agent, opts) *commands.Runtime`, `summarizeMCPToolParameters(schema any) []commands.MCPToolParameterInfo`, `normalizeMCPSchema(schema any) map[string]any`

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Iterative Agent Loop, Command Interception, and Hook Dispatch

On startup, `AgentLoop.Run` initializes hooks and MCP connections before entering a `100ms` ticker select loop. Incoming messages are intercepted for slash commands and explicit skill activations before entering `runAgentLoop`, which coordinates LLM reasoning, MCP tool execution, context summarization, retries, and event emission.

```text
func AgentLoop.processTurn(ctx, msg, agent, opts):
  if reply, handled := handleCommand(ctx, msg, agent, &opts); handled:
    return reply  // includes applyExplicitSkillCommand -> setPendingSkills(sessionKey, names)
  opts = resolveTurnProfileOptions(GetConfig(), normalizeProcessOptions(opts))
  pendingSkills := takePendingSkills(opts.sessionKey)
  scope := newTurnEventScope(agent.ID, opts.sessionKey, turnCtx)
  for iter := 1; iter <= cfg.agents.defaults.max_tool_iterations; iter++:
    if historyMessages >= summarize_message_threshold OR tokenPct >= summarize_token_percent:
      compactHistory()
    resp := callLLMWithRetry(max_llm_retries=2, backoff=2s, steering_mode="one-at-a-time")
    emitEvent(kind, scope.meta(iter, source, tracePath), payload) // clones HookMeta & TurnContext
    if resp.hasNoToolCalls:
      return resp.finalText
    for call in resp.toolCalls:
      // Run interceptor hooks (5s), approval hooks (60s), observer hooks (500ms)
      // Enforce restrict_to_workspace & filter_sensitive_data (min_length=8)
      result := invokeMCPTool(call) // browser-mcp (19002) or android-mcp (19003)
      appendToolObservation(result)
```

Human-in-the-loop boundaries are enforced declaratively through skills (`car-skills/car-native/SKILL.md`, `car-skills/fallback-webview/SKILL.md`, and desktop playbooks) and approval hooks (`approval_timeout_ms: 60000`): whenever a page requires login verification, credentials, order confirmation, or payment, the agent stops issuing clicks and yields control to the user.

### 7.2 Browser Perception and Semantic Execution (`browser-mcp`)

To avoid brittle CSS selectors and bloated HTML dumps:
1. `browser-mcp/pages.go` discovers existing tabs via CDP (`browser-mcp/cdp.go`), reuses matching domain tabs when available, or opens new pages under tracked sessions (`browser-mcp/sessions.go`).
2. `browser-mcp/snapshot.go` extracts a semantic DOM snapshot with stable element references so subsequent actions target elements reliably across turns.
3. Cross-site helpers (`browser-mcp/generic_tools.go`, `browser-mcp/generic_helpers.go`) extract search-result links, rendered text, evaluate JavaScript in main documents or iframes, dispatch input and scroll events, capture screenshots, and verify media playback state.
4. Domain adapters accelerate high-friction flows: `browser-mcp/jd_tools.go` and `browser-mcp/jd_helpers.go` parse available shoe or apparel sizes and verify post-click selection; `browser-mcp/maoyan_tools.go` and `browser-mcp/maoyan_helpers.go` extract cinemas, showtimes, and open show pages up to seat selection and payment cashier.

### 7.3 LOCOMO Memory Benchmark and Dual-Mode Scoring (`picoclaw/cmd/membench/`)

The benchmark evaluates legacy full-session storage (`LegacyStore`) against `seahorse` keyword-indexed retrieval (`SeahorseIngestResult`) across LOCOMO multi-session conversations:

```text
func buildSeahorseContext(ctx, ir, sample, qa, budgetTokens):
  convID := ir.ConvMap[sample.SampleID]
  bestRank := map[int64]float64{}
  for kw in ExtractKeywords(qa.Question):
    hits := store.SearchMessages(ctx, seahorse.SearchInput{Pattern: kw, ...})
    for h in hits: update bestRank[h.ID] with best score
  return assembleWithinBudget(ir.Engine.GetRetrieval(), convID, bestRank, budgetTokens)

func evalQAWorker(ctx, w, answerClient, judgeClient):
  ctxRunes := []rune(w.contextText)
  if len(ctxRunes) > 6000: w.contextText = string(ctxRunes[:6000]) + "\n... [truncated]"
  ans, err := answerClient.Complete(ctx, answerSystemPrompt, userPrompt)
  if err != nil OR ans == "": return QAResult{TokenF1: -1.0}
  score, err := judgeAnswer(ctx, judgeClient, w.qa.Question, w.qa.AnswerString(), ans)
  return QAResult{TokenF1: scoreOrMinusOne(score, err)}
```

Key deterministic rules in `picoclaw/cmd/membench/`:
- **Numeric session ordering** (`GetSessionNames`, `sessionNum`): filters `sample.Conversation` keys starting with `"session_"` and excluding `"_date_time"`, sorting numerically by integer suffix (`"session_10"` after `"session_9"`).
- **Answer decoding** (`LocomoQA.AnswerString`): attempts JSON string unmarshal, then `json.Number`, then trimmed raw bytes; falls back to `AdversarialAnswer` for category 5 items.
- **Evidence parsing and hit rate** (`SplitEvidenceIDs`, `NormalizeDiaID`, `RecallHitRate`): returns `1.0` if `len(evidenceIDs) == 0`; otherwise splits entries on `";"` and whitespace, validates against `diaIDRe`, normalizes IDs, looks up turns (`GetTurnByDiaID`), and computes recall fraction against retrieved text.
- **Sentinel-safe aggregation** (`aggregateMetrics`, `computeModeAgg`): skips `-1.0` scores when summing `ValidF1Count` and `OverallF1`. For backward compatibility with older token-mode JSON files lacking `ValidF1Count`, `computeModeAgg` substitutes `TotalQuestions` only when `vf1 == 0 && TotalQuestions > 0 && !strings.HasSuffix(r.Mode, "-llm")`.
- **Thinking suppression** (`LLMClient.Complete`): when `NoThinking` is true and `systemPrompt` is non-empty, prepends a leading-slash `no_think` directive line to `systemPrompt` to disable reasoning traces on Ollama and Qwen templates that ignore JSON `think` parameters.

### 7.4 Android DNS Fallback & Safe Repo Tree Copy

- **`picoclaw/cmd/picoclaw/dns_noresolv.go` (`init`)**: checks whether the standard Linux `resolv.conf` exists via `os.Stat`. If present, returns immediately; otherwise parses semicolon-separated `PICOCLAW_DNS_SERVER` (default `"8.8.8.8:53;1.1.1.1:53"`) and configures a custom resolver using atomic rotation across servers so static `CGO_ENABLED=0` Go binaries resolve DNS on Android.
- **`picoclaw/scripts/copydir.go`**: locates repo root from `runtime.Caller(0)` parent (falling back to `os.Getwd()`), verifies three anchors (`LICENSE`, module checksum file, and GitHub metadata directory) in `validateRepoRoot`, expands `${codespace}` in `normalizePathArg`, blocks path traversal outside repo root (`ensurePathWithinRepo`), and recursively preserves file modes via `copyTree` and `copyFile`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment Variables

| Variable | Default | Scope & Usage |
| --- | --- | --- |
| `LLM_API_KEY` | `sk-YOUR_KEY_HERE` | Cloud provider bearer key in `.env.example` (unused by `ollama-local`) |
| `LLM_API_BASE` | `https://api.openai.com/v1` | OpenAI-compatible API base URL (OpenAI, Aliyun Qwen, Anthropic, DeepSeek) |
| `LLM_MODEL_ID` | `gpt-5.4` | Provider model identifier (e.g., `qwen3.8-max`, `deepseek-chat`, `qwen3:32b`) |
| `PICOCRAW_MODEL_NAME` | `default` | Selects `model_list` entry in `config/picoclaw.config.json` (`default` or `ollama-local`; preserve exact `PICOCRAW` spelling) |
| `LLM_THINKING_LEVEL` | `off` | Extended thinking trace setting (`off`, `medium`, `high`) |
| `CDP_PORT` | `9222` | Chrome remote debugging port shared by `scripts/launch-chrome.sh` and `browser-mcp/cdp.go` |
| `MCP_PORT` | `19002` | macOS `browser-mcp` HTTP port (ignored by in-vehicle `android-mcp`, which is fixed at `19003`) |
| `MCP_AUTH_TOKEN` | empty (disabled) | Enables Bearer token auth on `browser-mcp` when non-empty |
| `MCP_KEEP_ALIVE` | `1` | Reuses running `browser-mcp` across `scripts/start.sh` runs (`0` restarts each run) |
| `PICOCLAW_DNS_SERVER` | `8.8.8.8:53;1.1.1.1:53` | Semicolon-delimited DNS servers used on Android by `picoclaw/cmd/picoclaw/dns_noresolv.go` |
| `TZ`, `ZONEINFO` | system default | Inspected during `picoclaw/cmd/picoclaw/main.go` startup for timezone setup |
| `MEMBENCH_API_BASE`, `MEMBENCH_MODEL`, `MEMBENCH_API_KEY` | `http://127.0.0.1:8080/v1`, required, empty | LLM judge and generation overrides in `picoclaw/cmd/membench/main.go` (`envOrFlag`, `buildLLMOptions`) |

### Error Handling Taxonomy & Edge Cases

- **LLM & tool call resilience**: `config/picoclaw.config.json` retries transient LLM failures up to `max_llm_retries: 2` with `llm_retry_backoff_secs: 2`. `LLMClient` defaults to `120s` HTTP timeout and `3` retries when `MaxRetries < 0`. Hook execution is bounded by `observer_timeout_ms` (`500`), `interceptor_timeout_ms` (`5000`), and `approval_timeout_ms` (`60000`).
- **Benchmark fault isolation**: `evalQAWorker` isolates per-question LLM or judge failures using `-1.0` sentinels rather than aborting batch runs; `GetTurns` warns and skips unmarshal errors per session; `EvalSeahorse` warns and skips samples absent from `ConvMap`; `EvalLegacyLLM` and `EvalSeahorseLLM` clamp `concurrency < 1` to `1`.
- **UTF-8 safety**: both `generateAnswer` (6,000-rune limit) and `truncateStr` slice `[]rune` rather than raw byte slices so CJK web text never splits mid-character.
- **Platform quirks**: non-TTY `adb shell` disables interactive readline REPL on Android (requiring an interactive shell with `HOME` exported); Termux requires `initTermuxSSL()` before TLS handshakes; `picoclaw/Makefile` patches `mipsle` ELF `e_flags` at offset `36` to `0x70001404` (`EF_MIPS_NAN2008`) for Ingenic X2600 kernels and patches `pty` for `loong64`.

### Deployment Topologies

- **macOS local workstation**: native Go binaries (`picoclaw` + `browser-mcp`) driving a visible Chrome window via `scripts/setup.sh`, `scripts/launch-chrome.sh`, and `scripts/start.sh`.
- **Android automotive head unit**: cross-compiled `linux` `arm64` `picoclaw` binary plus Gradle-assembled APK (`android/app/build.gradle`) deployed via `adb` (`scripts/setup-car.sh`, `scripts/deploy-car.sh`).
- **Containers & releases**: Docker runtime images (`picoclaw/docker/Dockerfile`, `picoclaw/docker/docker-compose.yml`, `picoclaw/docker/docker-compose.full.yml`, `picoclaw/docker/entrypoint.sh`), streamable MCP integration compose runner (`picoclaw/integration/docker-compose.runner.yml`, `picoclaw/integration/suites/mcp-streamable/docker-compose.yml`), and automated cross-platform packaging (`picoclaw/.goreleaser.yaml`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Configure environment (copy .env.example to local dotenv file and set LLM_API_KEY)
cp .env.example .env

# 2. macOS setup, browser startup, and one-shot agent execution
bash scripts/setup.sh
bash scripts/launch-chrome.sh
bash scripts/start.sh "Find flights from Beijing to Shanghai for tomorrow."

# 3. In-vehicle Android build (arm64 picoclaw + APK) and adb deployment
bash scripts/setup-car.sh
bash scripts/deploy-car.sh -m "Play the first episode on iQiyi."

# 4. PicoClaw binary, launcher, tests, Android APK, and generic browser tool checks
make -C picoclaw build && make -C picoclaw test
sh android/gradlew -p android assembleDebug
python3 test_generic_tools.py
```

### Ordered Reimplementation Steps

1. **Configuration & Bootstrap**: Implement the `config/picoclaw.config.json` v3 schema loader with `${VAR}` expansion (preserving `PICOCRAW_MODEL_NAME`), Cobra CLI root (`NewPicoclawCommand`), `initTermuxSSL`, and Android DNS fallback (`picoclaw/cmd/picoclaw/dns_noresolv.go`).
2. **Agent Runtime Core**: Build `AgentLoop` (`Run`, `Stop`, `Close`, `ReloadProviderAndConfig`, `runAgentLoop`) with `100ms` polling, context compaction thresholds, workspace sandboxing, sensitive-data filtering, hook timeout enforcement, and cloned `runtimeevents.Event` broadcasting (`picoclaw/pkg/agent/agent_event.go`).
3. **Command & Skill System**: Implement `handleCommand`, `applyExplicitSkillCommand`, per-session pending skill queues, MCP tool schema normalization (`normalizeMCPSchema`, `summarizeMCPToolParameters`), and Markdown skill loading (`car-skills/car-native/SKILL.md`, `car-skills/fallback-webview/SKILL.md`).
4. **Browser MCP & CDP Layer**: Implement WebSocket CDP transport (`browser-mcp/cdp.go`, `gorilla` `websocket`), session and tab reuse (`sessions.go`, `pages.go`), semantic DOM snapshot reference indexing (`snapshot.go`), and the Streamable HTTP MCP server (`server.go`) with optional Bearer auth and all 33 tools across generic, JD, and Maoyan adapters.
5. **Android Execution Host**: Build the Gradle Kotlin Compose `:app` module hosting `WebViewRemoteControlActivity.kt` with WebView CDP, native accessibility actions, and an HTTP MCP listener bound to port `19003`.
6. **Memory Benchmark & Packaging**: Implement `membench` (`locomo.go`, `ingest.go`, `legacy_store.go`, `eval.go`, `eval_llm.go`, `llm_client.go`, `metrics.go`), safe `copydir.go` workspace embedding, orchestration scripts (`scripts/setup.sh` through `scripts/deploy-car.sh`), and `test_generic_tools.py` verification.

### Grounded Source Provenance

- **Inspected file paths**: `.env.example`, `.gitattributes`, `.gitignore`, `LICENSE`, `README.md`, `README.zh.md`, `go.mod`, `config/picoclaw.config.json`, `test_generic_tools.py`, `scripts/setup.sh`, `scripts/launch-chrome.sh`, `scripts/start.sh`, `scripts/setup-car.sh`, `scripts/deploy-car.sh`, `browser-mcp/cdp.go`, `browser-mcp/generic_helpers.go`, `browser-mcp/generic_tools.go`, `browser-mcp/jd_helpers.go`, `browser-mcp/jd_tools.go`, `browser-mcp/maoyan_helpers.go`, `browser-mcp/maoyan_tools.go`, `browser-mcp/pages.go`, `browser-mcp/server.go`, `browser-mcp/sessions.go`, `browser-mcp/snapshot.go`, `browser-mcp/util.go`, `car-skills/car-native/SKILL.md`, `car-skills/fallback-webview/SKILL.md`, `android/build.gradle`, `android/settings.gradle`, `android/gradle.properties`, `android/gradlew`, `android/gradlew.bat`, `android/app/build.gradle`, `android/gradle/libs.versions.toml`, `android/gradle/gradle-daemon-jvm.properties`, `android/app/src/main/java/com/clawagent/WebViewRemoteControlActivity.kt`, `picoclaw/Makefile`, `picoclaw/go.mod`, `picoclaw/README.md`, `picoclaw/.env.example`, `picoclaw/.golangci.yaml`, `picoclaw/.goreleaser.yaml`, `picoclaw/.dockerignore`, `picoclaw/config/config.example.json`, `picoclaw/onboard_workspace_embed.go`, `picoclaw/pkg/env.go`, `picoclaw/scripts/copydir.go`, `picoclaw/cmd/picoclaw/main.go`, `picoclaw/cmd/picoclaw/dns_noresolv.go`, `picoclaw/pkg/agent/agent.go`, `picoclaw/pkg/agent/agent_command.go`, `picoclaw/pkg/agent/agent_event.go`, `picoclaw/cmd/membench/main.go`, `picoclaw/cmd/membench/locomo.go`, `picoclaw/cmd/membench/ingest.go`, `picoclaw/cmd/membench/legacy_store.go`, `picoclaw/cmd/membench/eval.go`, `picoclaw/cmd/membench/eval_llm.go`, `picoclaw/cmd/membench/llm_client.go`, `picoclaw/cmd/membench/metrics.go`, `picoclaw/docker/Dockerfile`, `picoclaw/docker/docker-compose.yml`, `picoclaw/docker/docker-compose.full.yml`, `picoclaw/docker/entrypoint.sh`, `picoclaw/web/Makefile`, `picoclaw/web/README.md`, `picoclaw/web/backend/api/auth.go`, `picoclaw/examples/pico-echo-server/main.go`, `picoclaw/integration/README.md`, `picoclaw/integration/docker-compose.runner.yml`, `picoclaw/integration/fixtures/mcp-streamable-server/Dockerfile`, `picoclaw/integration/fixtures/mcp-streamable-server/main.go`, `picoclaw/integration/suites/mcp-streamable/docker-compose.yml`, `picoclaw/docs/README.md`, `picoclaw/docs/architecture/README.md`, `picoclaw/workspace/skills/tmux/scripts/find-sessions.sh`.
- **Inspected symbols**: `AgentLoop`, `AgentLoop.Run`, `AgentLoop.Stop`, `AgentLoop.Close`, `AgentLoop.ReloadProviderAndConfig`, `AgentLoop.runAgentLoop`, `AgentLoop.handleCommand`, `AgentLoop.applyExplicitSkillCommand`, `AgentLoop.buildCommandsRuntime`, `AgentLoop.setPendingSkills`, `AgentLoop.takePendingSkills`, `AgentLoop.clearPendingSkills`, `AgentLoop.newTurnEventScope`, `AgentLoop.emitEvent`, `AgentLoop.currentEvolutionBridge`, `AgentLoop.isCurrentEvolutionBridge`, `AgentLoop.MountHook`, `AgentLoop.UnmountHook`, `AgentLoop.RuntimeEvents`, `AgentLoop.RuntimeEventStats`, `AgentLoop.RuntimeEventBus`, `processOptions`, `continuationTarget`, `turnEventScope`, `turnEventScope.meta`, `summarizeMCPToolParameters`, `normalizeMCPSchema`, `NewPicoclawCommand`, `initTermuxSSL`, `syncCliUIColor`, `earlyColorDisabled`, `init`, `main`, `findRepoRoot`, `validateRepoRoot`, `normalizePathArg`, `ensurePathWithinRepo`, `samePath`, `copyTree`, `copyFile`, `LocomoSample`, `LocomoTurn`, `LocomoQA`, `LocomoQA.AnswerString`, `LoadDataset`, `GetSessionNames`, `sessionNum`, `GetTurns`, `GetTurnByDiaID`, `GetSpeakers`, `ConvMap`, `SeahorseIngestResult`, `IngestSeahorse`, `LegacyStore`, `NewLegacyStore`, `LegacyStore.IngestSample`, `LegacyStore.GetHistory`, `LLMClient`, `LLMClientOptions`, `NewLLMClient`, `chatRequest`, `chatMessage`, `chatResponse`, `LLMClient.Complete`, `EvalResult`, `QAResult`, `AggMetrics`, `CatMetrics`, `EvalLegacy`, `EvalSeahorse`, `aggregateMetrics`, `SaveResults`, `SaveAggregated`, `computeModeAgg`, `printSection`, `PrintComparison`, `generateAnswer`, `judgeAnswer`, `qaWork`, `qaResultOut`, `evalQAWorker`, `EvalLegacyLLM`, `buildSeahorseContext`, `EvalSeahorseLLM`, `countTotalQA`, `truncateStr`, `SplitEvidenceIDs`, `NormalizeDiaID`, `ExtractKeywords`, `TokenOverlapF1`, `tokenize`, `RecallHitRate`, `BudgetTruncate`, `StringListToContent`, `modesFromFlag`, `runIngest`, `runEval`, `runReport`, `runAll`, `envOrFlag`, `buildLLMOptions`.