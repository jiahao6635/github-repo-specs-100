# jayeshpatel182000/pythonVSCode — Reimplementation Specification

- **Rank**: 43
- **Repository**: `jayeshpatel182000/pythonVSCode`
- **URL**: https://github.com/jayeshpatel182000/pythonVSCode
- **Commit / Snapshot**: `c8266b6c444fa21421e5d308433ed429f585d205` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`jayeshpatel182000/pythonVSCode` is a Visual Studio Code extension (`python`, version `2020.9.0-dev`, MIT license) that delivers integrated development tooling for Python 2.7 and Python 3.6 or newer (excluding the system Python bundled with macOS). Its core responsibilities span IntelliSense (completion, hover, definition, references, rename, code lenses, and document symbols via Jedi or a Language Server), linting (Pylint, Flake8, and others), formatting (black, autopep, yapf), multi-threaded and remote debugging (debugpy), unit test discovery and execution (unittest, pytest, nose), Jupyter Notebook editing with interactive execution, variable exploration, data viewing, and widget rendering, Python environment detection and terminal activation (virtualenv, venv, pipenv, conda, pyenv), refactoring, snippets, and 15-locale UI localization.

**Scope boundaries and non-goals**: The extension runs strictly inside the VS Code Node.js extension host process and delegates language analysis, debugging, testing, and notebook execution to local or remote child processes and kernels; it does not expose a standalone HTTP API server or manage Python interpreter binary installations. Auxiliary repository subsystems included in scope are Conda JSON Schema definitions, a pytest runner for embedded Python helpers, and a changelog assembly utility.

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 2,377 files predominantly in TypeScript (1,456 files plus 70 TSX webview components), Python (316 helper and test files), and Jupyter notebooks (21 files), compiled with TypeScript (`tsconfig.json`, `tsconfig.extension.json`, `tsconfig.datascience-ui.json`), bundled via Webpack and Gulp (`^4.0.0`), and targeting Node.js (`types` declaration package `node` `^10.14.18`) inside VS Code (`types` declaration packages `vscode` `^1.47.0`, `vscode-notebook-renderer` `^1.48.0`). Python 3 executes auxiliary CLI harnesses (`news/__main__.py`, `pythonFiles/tests/__main__.py`), with Python package metadata in `requirements.txt`, `news/requirements.txt`, and `pythonFiles/pyproject.toml`.

| Category | Key Packages (`package.json`) | Role |
| --- | --- | --- |
| DI and Core Utilities | `inversify` (`^4.11.1`), `reflect-metadata` (`^0.1.12`), `rxjs` (`^6.5.4`), `rxjs-compat` (`^6.5.4`), `lodash` (`^4.17.19`), `fast-deep-equal` (`^2.0.1`), `semver` (`^5.5.0`) | IoC container, reactive streams, equality, version comparison |
| VS Code Protocols and Telemetry | `vscode-languageclient` (`7.0.0-next.9`), `vscode-languageserver` (`7.0.0-next.7`), `vscode-languageserver-protocol` (`3.16.0-next.7`), `vscode-jsonrpc` (`6.0.0-next.5`), `vscode-debugadapter` (`^1.28.0`), `vscode-debugprotocol` (`^1.28.0`), `vscode-extension-telemetry` (`0.1.4`), `vscode-tas-client` (`^0.1.4`), `vsls` (`^0.3.1291`) | LSP, DAP, telemetry, treatment assignment experiments, Live Share |
| Jupyter and Data Science | Scoped `jupyterlab` (`coreutils` `^3.1.0`, `services` `^4.2.0`), scoped `jupyter-widgets` (`schema` `^0.4.0`, `base`, `controls`, `jupyterlab-manager`, `output`), scoped `nteract` (`messaging` `^7.0.0`, `transforms` `^4.4.7`, `transform-plotly`, `transform-vega`, `transform-geojson`), `zeromq` (`^6.0.0-beta.6`), `ws` (`^6.0.0`), `pdfkit` (`^0.11.0`), `svg-to-pdfkit` (`^0.1.8`), `onigasm` (`^2.2.2`) | Notebook sessions, ZMQ and WebSocket kernel IO, widget and MIME rendering, PDF export |
| OS, Process, and Parsing | `fs-extra` (`^4.0.3`), `glob` (`^7.1.2`), `minimatch` (`^3.0.4`), `jsonc-parser` (`^2.0.3`), `xml2js` (`^0.4.19`), `diff-match-patch` (`^1.0.0`), `node-fetch` (`^2.6.0`), `azure-storage` (`^2.10.3`), `get-port` (`^3.2.0`), `portfinder` (`^1.0.25`), `tcp-port-used` (`^1.0.1`), `tree-kill` (`^1.2.2`), `pidusage` (`^1.2.0`), `winreg` (`^1.2.4`), `sudo-prompt` (`^8.2.0`), `log4js` (`^6.1.2`), `winston` (`^3.2.1`) | Filesystem, JSONC and XML parsing, port allocation, process trees, Windows registry, logging |
| Webview UI and Bundling | `monaco-editor` (`0.18.1`), `monaco-textmate` (`^3.0.1`), `react-draggable` (`^4.4.2`), scoped `loadable` (`component` `^5.12.0`), `bootstrap` (`^4.3.1`), `immutable` (`^4.0.0-rc.12`), `ansi-to-html` (`^0.6.7`), `less` (`^3.9.0`), `babel-loader` (`^8.0.3`), scoped `babel` (`core`, `preset-env`, `preset-react`) | Notebook and Data Viewer React webviews, Monaco editors, Less and Babel bundling |
| Linting and Testing | `mocha` (`^8.1.1`), `chai` (`^4.1.2`), `enzyme` (`^3.7.0`), scoped `testing-library` (`react` `^9.4.0`), `jsdom` (`^15.0.0`), `nock` (`^10.0.6`), `lolex` (`^5.1.2`), `eslint` (`^7.2.0`), scoped `typescript-eslint` (`parser`, `eslint-plugin`), `pytest` | Extension host Mocha suites, React DOM tests, linting, Python helper tests |

## 3. Architecture, Directory Layout, and Module Structure

The extension uses a dependency-injected service architecture built on InversifyJS (`ServiceManager` for registration and `ServiceContainer` for resolution). Core startup separates container bootstrap (`src/client/extensionInit.ts`), subsystem registration and activation (`src/client/extensionActivation.ts`), and lifecycle coordination (`src/client/activation/activationManager.ts`). Language intelligence is polymorphic behind `ILanguageServerActivator` and `ILanguageServerCache`, allowing runtime switching between the in-process Jedi adapter (`JediExtensionActivator`) and external LSP servers.

| Path | Responsibility |
| --- | --- |
| `src/client/extension.ts` | VS Code extension lifecycle entry (`activate`, `deactivate`), progress UI (`displayProgress`), guarded activation (`activateUnsafe`), error handling (`handleError`, `notifyUser`) |
| `src/client/extensionInit.ts` | Creates InversifyJS `Container`, binds core singletons (`initializeGlobals`), and registers new Python environment IoC components (`initializeComponents`) |
| `src/client/extensionActivation.ts` | Creates output channels (`python`, `pythonTest`, `jupyter`) and wires subsystem DI registries (`activateComponents`, `activateLegacy`) |
| `src/client/api.ts` | Defines and constructs the public cross-extension contract (`IExtensionApi`, `buildApi`) |
| `src/client/constants.ts` | Exports root extension directory constants including `EXTENSION_ROOT_DIR` |
| `src/client/sourceMapSupport.ts` | Conditionally toggles runtime source map files and installs `source-map-support` (`SourceMapSupport`, `initialize`) |
| `src/client/startupTelemetry.ts` | Collects startup timing, interpreter provenance, shell identification, and activation failure telemetry (`sendStartupTelemetry`, `sendErrorTelemetry`, `getActivationTelemetryProps`) |
| `src/client/activation/activationManager.ts` | Coordinates one-shot and per-workspace activation, document-open triggers, multi-root cleanup, and interpreter safety checks (`ExtensionActivationManager`) |
| `src/client/activation/activationService.ts` | Manages reference-counted language server instances, configuration and interpreter change reactions, and cache clearing (`LanguageServerExtensionActivationService`, `IActivatedServer`) |
| `src/client/activation/jedi.ts` | Implements `ILanguageServerActivator` using `JediFactory` and exposes VS Code language provider methods (`JediExtensionActivator`) |
| `src/client/activation/commands.ts` | Declares analysis command identifiers (`Commands.ClearAnalyisCache`, `Commands.RestartLS`) |
| `src/client/activation/aaTesting.ts` | Single-activation service validating experiment telemetry (`AATesting`) |
| `src/client/activation/extensionSurvey.ts` | Gated user satisfaction survey prompt and browser launcher (`ExtensionSurveyPrompt`, `extensionSurveyStateKeys`) |
| `src/test/index.ts` | Mocha extension test harness configuring CI filters, JSDOM shims, and timed extension initialization (`configure`, `activatePythonExtensionScript`, `run`) |
| `pythonFiles/tests/__main__.py` | Pytest CLI wrapper configuring helper `sys.path` roots and functional markers (`parse_args`, `main`) |
| `schemas/conda-environment.json`, `schemas/conda-meta.json`, `schemas/condarc.json` | Draft-04 JSON Schemas for Conda environment exports, build recipes, and Conda client configuration |
| `package.json`, `package.datascience-ui.dependencies.json`, `customEditor.json`, `experiments.json` | Extension manifest, scripts, webview dependency manifest, custom notebook editor metadata, and local experiment group definitions |
| `package.nls.json` and 14 locale files (`de`, `es`, `fr`, `it`, `ja`, `ko-kr`, `nl`, `pl`, `pt-br`, `ru`, `tr`, `zh-cn`, `zh-tw`) | Localized manifest string tables (`package.nls.de.json` through `package.nls.zh-tw.json`) |
| `news/__main__.py`, `news/README.md`, `news/1 Enhancements/README.md`, `news/requirements.txt` | Automated changelog generator delegating to the Python `announce` module |
| `tsconfig.json`, `tsconfig.extension.json`, `tsconfig.datascience-ui.json`, `tsfmt.json`, `tslint.json`, `pythonFiles/pyproject.toml`, `requirements.txt` | TypeScript compilation projects, formatting, linting, and Python project dependency configurations |
| `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `vscode-python-signing.csproj`, `README.md`, `CONTRIBUTING.md` | Development container definition, signing build file, and user and contributor documentation |

## 4. Entry Points and Execution Flow

The repository defines four runtime entry points across the extension host, integration tests, and Python developer utilities.

1. **VS Code Extension Host (`src/client/extension.ts`)**:
   - Module evaluation imports `src/client/sourceMapSupport.ts` to align runtime source map state with `python.diagnostics.sourceMapsEnabled`.
   - VS Code invokes `activate(context: IExtensionContext): Promise<IExtensionApi>`.
   - `activate` initializes a `StopWatch` and `durations: Record<string, number>`, then delegates to `activateUnsafe(context, stopWatch, durations)`.
   - `activateUnsafe` creates an activation deferred promise, attaches a window progress notification via `displayProgress`, records `startupDurations.startActivateTime`, invokes `initializeGlobals(context)` and `initializeComponents(context, serviceManager, serviceContainer)` (`src/client/extensionInit.ts`), runs `activateComponents` -> `activateLegacy` (`src/client/extensionActivation.ts`), and builds the public API via `buildApi` (`src/client/api.ts`).
   - On success, `activate` fires `sendStartupTelemetry(ready, durations, stopWatch, serviceContainer)` (`src/client/startupTelemetry.ts`) and resolves `api`. On exception, `activate` awaits `handleError(ex, durations)` before re-throwing.
   - Shutdown calls `deactivate()`, which resolves `IAsyncDisposableRegistry` from `activatedServiceContainer` and awaits `registry.dispose()`.

```typescript
async function activate(context: IExtensionContext): Promise<IExtensionApi> {
  const stopWatch = new StopWatch();
  const durations: Record<string, number> = {};
  let api: IExtensionApi, ready: Promise<void>, serviceContainer: IServiceContainer;
  try {
    [api, ready, serviceContainer] = await activateUnsafe(context, stopWatch, durations);
  } catch (ex) {
    await handleError(ex, durations);
    throw ex;
  }
  sendStartupTelemetry(ready, durations, stopWatch, serviceContainer).ignoreErrors();
  return api;
}
```

2. **Mocha Extension Test Harness (`src/test/index.ts`)**:
   - `run()` invokes `configure()` to populate `SetupOptions` and CI environment flags, installs `source-map-support`, initializes JSDOM via `reactHelpers.setUpDomEnvironment()` unless `IS_SMOKE_TEST` is set, discovers compiled test modules via `glob`, races extension initialization against `MAX_EXTENSION_ACTIVATION_TIME` via `activatePythonExtensionScript()`, and runs Mocha.

3. **Python Helper Test Runner (`pythonFiles/tests/__main__.py`)**:
   - Invoked as a Python module; `parse_args()` separates `--functional` and `--no-functional` marker switches from passthrough pytest arguments, and `main(pytestargs, markers)` injects helper library directories into `sys.path` before invoking `pytest.main` and exiting with its status code.

4. **Changelog Generator (`news/__main__.py`)**:
   - Executes `runpy.run_module('announce', run_name='__main__', alter_sys=True)` to validate news entries or assemble Markdown release notes from categorized news subdirectories (`news/README.md`).

## 5. Core Data Models, Schemas, and State

### Extension State and Type Contracts

- **Container and Lifetime Registry (`src/client/extensionInit.ts`, `src/client/extension.ts`)**: `initializeGlobals` instantiates a single InversifyJS `Container` wrapped by `ServiceManager` and `ServiceContainer`, registering `IServiceContainer`, `IServiceManager`, `IDisposableRegistry` (bound to `context.subscriptions`), `IMemento` tagged with `GLOBAL_MEMENTO` (`context.globalState`) and `WORKSPACE_MEMENTO`, and `IOutputChannel` instances (`STANDARD_OUTPUT_CHANNEL`, plus unit test and Jupyter channels registered in `activateLegacy`). Module-level `activatedServiceContainer` bridges `activate`, `notifyUser`, `handleError`, and `deactivate`.
- **Workspace Activation Map (`src/client/activation/activationManager.ts`)**: `ExtensionActivationManager` holds `activatedWorkspaces` (a `Map` keyed by normalized workspace key from `getWorkspaceKey(resource)`) plus multi-injected `activationServices: IExtensionActivationService[]` and `singleActivationServices: IExtensionSingleActivationService[]`. Invariant: keys corresponding to removed workspace folders are evicted upon `onWorkspaceFoldersChanged`.
- **Reference-Counted Language Server Cache (`src/client/activation/activationService.ts`)**: `LanguageServerExtensionActivationService` maintains `cache: Map<string, Promise<RefCountedLanguageServer>>` indexed by `getKey(resource, interpreter)`. Invariant: every cache hit calls `increment()` on the resolved `RefCountedLanguageServer` so disposal only tears down the underlying server when all consumers release it.
- **Jedi Single-Start State (`src/client/activation/jedi.ts`)**: `JediExtensionActivator` owns an optional `jediFactory: JediFactory`. Invariant: `start()` may be called at most once per instance; subsequent calls throw `Error('Jedi already started')`.
- **Survey and Telemetry State (`src/client/activation/extensionSurvey.ts`, `src/client/startupTelemetry.ts`)**: `extensionSurveyStateKeys` defines persistent state keys stored through `IPersistentStateFactory`. `EditorLoadTelemetry` aggregates startup durations (`startActivateTime`), identified terminal shell (`ITerminalHelper.identifyTerminalShell()`), and interpreter configuration flags (`hasUserDefinedPythonPath`, `isUsingGlobalInterpreterInWorkspace`, `getPreferredWorkspaceInterpreter`).

```typescript
interface IStopWatch { readonly elapsedTime: number; }
interface IAppShell { showErrorMessage(message: string): Thenable<string | undefined>; }
type VSCode = typeof import('vscode');
type SetupOptions = Mocha.MochaOptions & {
  testFilesSuffix: string;
  reporterOptions?: { mochaFile?: string; properties?: string };
  exit: boolean;
};
interface IExtensionApi {
  ready: Promise<void>;
  debug: { getRemoteLauncherCommand(host: string, port: number, waitUntilDebuggerAttaches?: boolean): Promise<string[]> };
}
```

### Conda JSON Schemas

All three schemas in the repository conform to JSON Schema Draft-04 (`http://json-schema.org/draft-04/schema#`):

| Schema File | Root Properties and Constraints |
| --- | --- |
| `schemas/conda-environment.json` | Defines `channel`, `package`, and `path` string primitives. Top-level properties: `name` (`string`), `channels` (`channel[]`), `dependencies` (`Array<package \| { pip: package[] }>` where object items require `pip`), `prefix` (`path`). |
| `schemas/conda-meta.json` | Defines flexible `boolean` (`boolean \| string`), `integer` (`integer \| string`), `feature`, `package`, `path`, `uri`, `requirement` (`{ build?, host?, run? }` string arrays), `source` (`url`, `md5` matching `^[0-9A-Fa-f]{32}$`, `sha1` matching `^[0-9A-Fa-f]{40}$`, `sha256` matching `^[0-9A-Fa-f]{64}$`, `git_url`, `git_rev`, `hg_url`, `hg_tag`, `svn_url`, `svn_rev`, `svn_ignore_externals`, `path`, `patches`, `folder`, `fn`), and `test` (`files`, `source_files`, `requires`, `commands`, `imports`, `script`). Top-level properties: `package` (`{ name, version }`), `source` (`oneOf` single `source` or `source[]`), `build` (`number`, `string`, `entry_points`, `osx_is_app`, `features`, `track_features`, `preserve_egg_dir`, `skip_compile_pyc`, `no_link`, `script`, `rpaths`, `always_include_files`, `binary_relocation`, `detect_binary_files_with_prefix`, `binary_has_prefix_files`, `has_prefix_files`, `ignore_prefix_files` (`oneOf` `boolean` or `path[]`), `skip`, `noarch`). |
| `schemas/condarc.json` | Defines Conda client configuration schema for workspace YAML validation. |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Because the extension operates inside the VS Code host rather than serving HTTP endpoints, external interfaces consist of VS Code commands, the programmatic cross-extension API, VS Code language provider callbacks, subprocess wire protocols, and two Python CLIs.

### VS Code Commands (`README.md`, `src/client/activation/commands.ts`)

| Command Title or Identifier | Source | Behavior |
| --- | --- | --- |
| `Python: Select Interpreter` | `README.md` | Switch active Python interpreter, version, or virtual environment |
| `Python: Start REPL` | `README.md` | Open an interactive Python REPL in the integrated terminal using the selected interpreter |
| `Python: Run Python File in Terminal` | `README.md` | Execute the active Python file in the VS Code terminal (Command Palette and context menu) |
| `Python: Select Linter` | `README.md` | Switch between Pylint, Flake8, and other supported linters |
| `Format Document` | `README.md` | Format the active Python document using configured black, autopep, or yapf |
| `Python: Configure Tests` | `README.md` | Configure unittest, pytest, or nose and enable Test Explorer |
| `python.analysis.clearCache` (`Commands.ClearAnalyisCache`) | `src/client/activation/commands.ts` | Clear active language server analysis caches via `onClearAnalysisCaches` |
| `python.analysis.restartLanguageServer` (`Commands.RestartLS`) | `src/client/activation/commands.ts` | Restart the active language server instance |

### Programmatic API and Language Provider Contracts

- **Cross-Extension API (`src/client/api.ts`)**: Returned by `activate` via `buildApi(ready, serviceManager, serviceContainer)`. Wraps `ready` so rejection logs `'Failure during activation.'` before propagating. Exposes `debug` remote launcher argument generation (`getDebugpyLauncherArgs`, `getDebugpyPackagePath`) and integration access to `IConfigurationService`, `IInterpreterService`, data viewer factories (`IDataViewerFactory`, `IDataViewerDataProvider`), and Jupyter URI providers (`IJupyterUriProvider`, `IJupyterUriProviderRegistration`).
- **Jedi Language Provider (`src/client/activation/jedi.ts`)**: `JediExtensionActivator` implements `ILanguageServerActivator` and routes VS Code provider calls: `provideRenameEdits`, `provideDefinition`, `provideHover`, `provideReferences`, `provideCompletionItems`, `resolveCompletionItem`, `onDidChangeCodeLenses`, `provideCodeLenses`, and `provideDocumentSymbols`.
- **Wire Protocols (`package.json`)**:
  - **LSP**: JSON-RPC over stdio or IPC via `vscode-languageclient` and `vscode-languageserver-protocol`.
  - **DAP**: Debug Adapter Protocol via `vscode-debugadapter`, `vscode-debugprotocol`, and debugpy.
  - **Jupyter Messaging**: ZeroMQ (`zeromq`), WebSockets (`ws`), scoped `jupyterlab` `services`, scoped `nteract` `messaging`, and scoped `jupyter-widgets` `schema`.
  - **Collaboration and Telemetry**: Live Share (`vsls`), Application Insights (`vscode-extension-telemetry`), and Treatment Assignment Service (`vscode-tas-client`).

### Python CLI Tools

| Entry Point | Invocation and Flags | Output and Exit Codes |
| --- | --- | --- |
| `pythonFiles/tests/__main__.py` | `python3 -m pythonFiles.tests [--functional] [--no-functional] [<pytest-args>...]` | Forwards markers (`-m functional`, `-m "not functional"`) and remaining args to `pytest.main`; exits with pytest integer exit code `ec` (`0` pass, non-zero failure or collection error). |
| `news/__main__.py` | `python3 news` (delegates to `announce` module) | Supports 3 modes described in `news/README.md`: (1) validate news fragments for CI, (2) emit Markdown changelog entries to stdout, (3) emit entries and `git-rm` consumed news files. |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Guarded Activation, Telemetry, and Disposal (`src/client/extension.ts`, `src/client/startupTelemetry.ts`)

1. `activate` wraps `activateUnsafe` in a `try` block and records elapsed durations via `StopWatch`.
2. `activateUnsafe` creates `activationDeferred = createDeferred<void>()`, opens a window progress spinner (`ProgressLocation.Window`, title `Common.loadingExtension()`), records `startActivateTime`, initializes the IoC container (`initializeGlobals`), binds Python environment services (`initializeComponents`), activates channels and subsystems (`activateComponents` -> `activateLegacy`), and builds `IExtensionApi`.
3. If `activateUnsafe` rejects, `handleError` invokes `notifyUser` (preferring `IApplicationShell` from `activatedServiceContainer`, falling back to `vscode.window`, and suppressing notification errors via `.ignoreErrors()`), logs `traceError('extension activation failed', ex)`, awaits `sendErrorTelemetry`, and re-throws `ex`.
4. `sendErrorTelemetry` guards `getActivationTelemetryProps` in a nested `try` block so partial failures do not suppress error reporting. `hasUserDefinedPythonPath(resource, serviceContainer)` branches on `abExperiments.inExperiment(DeprecatePythonPath.experiment)`: when active it queries `interpreterPathService.inspect(resource)`, otherwise it inspects `python.pythonPath` via `workspaceService.getConfiguration('python', resource)`.
5. `deactivate()` retrieves `IAsyncDisposableRegistry` from `activatedServiceContainer` (if defined) and returns `registry.dispose()`.

### 2. Multi-Root Workspace Activation and Safety Gate (`src/client/activation/activationManager.ts`)

- `ExtensionActivationManager.activate()` executes `singleActivationServices` once and activates open workspace folders through `activateWorkspace(resource)`, registering document-open handlers (`addHandlers`, `addRemoveDocOpenedHandlers`) so newly opened Python documents trigger lazy workspace activation via `onDocOpened(doc)`.
- `onWorkspaceFoldersChanged()` computes active keys for all current `workspaceService.workspaceFolders`, compares them against `Array.from(this.activatedWorkspaces.keys())`, and deletes stale keys for removed folders.
- `evaluateAutoSelectedInterpreterSafety(resource)` runs when `DeprecatePythonPath.experiment` is active: it fetches `interpreterPathService.get(resource)` and, if empty or equal to `DEFAULT_INTERPRETER_SETTING`, evaluates workspace interpreter safety before auto-selection.

### 3. Reference-Counted Language Server Cache (`src/client/activation/activationService.ts`)

`LanguageServerExtensionActivationService` deduplicates concurrent server startups and prevents premature shutdown via reference counting:

```typescript
async function get(resource: Resource, interpreter?: PythonEnvironment): Promise<RefCountedLanguageServer> {
  const key = await this.getKey(resource, interpreter);
  let result = this.cache.get(key);
  if (!result) {
    result = this.createRefCountedServer(resource, interpreter, key);
    this.cache.set(key, result);
  } else {
    result = result.then((server) => {
      server.increment();
      return server;
    });
  }
  return result;
}
```

Lifecycle hooks (`onWorkspaceFoldersChanged`, `onDidChangeInterpreter`, `onDidChangeConfiguration`, `onClearAnalysisCaches`) manage cache invalidation, server restarts, startup logging (`logStartup`), Jedi default checks (`isJediUsingDefaultConfiguration`), and server-choice telemetry (`sendTelemetryForChosenLanguageServer`).

### 4. Runtime Source Map Toggling (`src/client/sourceMapSupport.ts`)

- `initialize(vscode)` inspects `python.diagnostics.sourceMapsEnabled` (default `false`).
- When `false`, it asynchronously calls `SourceMapSupport.disable()`, renaming the active `.map` files for both the compiled extension bundle and debug adapter entry (resolved via `path.join` under `EXTENSION_ROOT_DIR`) to a `.map.disabled` suffix.
- When `true`, `SourceMapSupport.initialize()` renames `.map.disabled` back to `.map` concurrently with `Promise.all`, calls `require('source-map-support').install()`, and displays a localized warning message (`Diagnostics.warnSourceMaps()`) with a `Diagnostics.disableSourceMaps()` action button; selecting it writes `sourceMapsEnabled = false` to `ConfigurationTarget.Global` and disables the map files.
- `rename(sourceFile, targetFile)` checks `FileSystem.fileExists(targetFile)` first and returns early if the target already exists, guaranteeing idempotent toggles.

### 5. Experiment Validation and Survey Prompting (`src/client/activation/aaTesting.ts`, `src/client/activation/extensionSurvey.ts`)

- `AATesting.activate()` calls `experiments.sendTelemetryIfInExperiment` for both `ValidateABTesting.experiment` and `ValidateABTesting.control` on startup to verify AB assignment telemetry integrity.
- `ExtensionSurveyPrompt` checks eligibility in `shouldShowBanner()` against persistent state (`extensionSurveyStateKeys`), prompts with three localized choices mapped to telemetry values (`'Yes'`, `'Maybe later'`, `'Do not show again'`), and opens the survey URL via `IBrowserService` (`launchSurvey`) with encoded query parameters (`querystring`).

### 6. Test Activation Guard and Pytest Path Precedence (`src/test/index.ts`, `pythonFiles/tests/__main__.py`)

- `activatePythonExtensionScript()` races `initialize()` against a `MAX_EXTENSION_ACTIVATION_TIME` (3-minute) rejection timer, clearing the timer inside `.finally()` to prevent Node.js event-loop leaks.
- `pythonFiles/tests/__main__.py` configures import precedence and marker order deterministically:

```python
def main(pytestargs, markers=None):
    sys.path.insert(1, IPYTHON_ROOT)
    sys.path.insert(1, TESTING_TOOLS_ROOT)
    sys.path.insert(1, DEBUG_ADAPTER_ROOT)
    pytestargs = ["--rootdir", SRC_ROOT, TEST_ROOT] + pytestargs
    for marker in reversed(markers or ()):
        pytestargs.insert(0, marker)
        pytestargs.insert(0, "-m")
    return pytest.main(pytestargs)
```

Inserting each root at index `1` places `DEBUG_ADAPTER_ROOT` highest (after script directory index `0`), followed by `TESTING_TOOLS_ROOT` and `IPYTHON_ROOT`, while reversed marker insertion preserves original CLI flag order.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Settings and Environment Variables

| Key | Scope | Default or Value | Effect |
| --- | --- | --- | --- |
| `python.pythonPath` | VS Code setting | Workspace or global string | Legacy interpreter path; superseded by `IInterpreterPathService` under `DeprecatePythonPath.experiment` |
| `python.diagnostics.sourceMapsEnabled` | VS Code setting | `false` | Enables `.map` restoration and `source-map-support` stack traces with user warning |
| `telemetry.enableTelemetry` | VS Code setting | VS Code default | Gates Microsoft telemetry reporting |
| `NODE_OPTIONS` | Build env var | `--max_old_space_size=9096` | Increases Node.js heap for Webpack data science UI and ipywidgets builds |
| `VSC_PYTHON_CI_TEST` | Test env var | `'1'` | Set by `src/test/index.ts` `configure()` to mark CI test execution |
| `IS_MULTI_ROOT_TEST` | Test env var | Stringified boolean | Propagates multi-root test mode into the extension host |
| `VSC_PYTHON_CI_TEST_GREP`, `VSC_PYTHON_CI_TEST_INVERT_GREP` | Test env var | Optional string | Filters (or inverts filtering of) Mocha test titles |
| `CODE_TESTS_WORKSPACE`, `VSC_PYTHON_CI_TEST_VSC_CHANNEL`, `TEST_FILES_SUFFIX`, `VSC_PYTHON_FORCE_LOGGING`, `VSC_PYTHON_LOAD_EXPERIMENTS_FROM_FILE` | Data science test env vars | Workspace path, `insiders`, suffix, `1`, `true` | Configures insiders channel, verbose logging, data science test filtering, and loading experiments from `experiments.json` |

### Error Taxonomy and Edge Cases

- **Activation Failure**: Caught at top level in `src/client/extension.ts`, displays an actionable Developer Tools error toast via `notifyUser`, traces exception details, emits `sendErrorTelemetry`, and re-throws to mark extension activation failed in VS Code.
- **API Readiness Rejection**: `IExtensionApi.ready` logs failures before rejecting downstream extension consumers (`src/client/api.ts`).
- **Telemetry Partial Query Risk**: `getActivationTelemetryProps` collects startup telemetry properties without per-field isolation, so an exception in one probe aborts property collection (caught safely by `sendErrorTelemetry`).
- **Duplicate Jedi Startup**: `JediExtensionActivator.start` throws `'Jedi already started'` if called twice without recreation.
- **Exact Command Spelling**: `src/client/activation/commands.ts` exports `Commands.ClearAnalyisCache` (missing the second `s` in `Analysis`) mapped to `'python.analysis.clearCache'`; reimplementations preserving internal TypeScript consumers must keep this symbol spelling.
- **Platform and Test Edge Cases**: System macOS Python is unsupported (`README.md`). Non-smoke integration tests must install browser DOM shims (`setUpDomEnvironment`) before loading notebook transform modules (`src/test/index.ts`). Multi-root folder removals must evict entries from `ExtensionActivationManager.activatedWorkspaces`.

### Packaging, Localization, and Deployment

- **Localization**: Manifest strings are externalized across `package.nls.json` and 14 translated locale files (`package.nls.de.json`, `package.nls.es.json`, `package.nls.fr.json`, `package.nls.it.json`, `package.nls.ja.json`, `package.nls.ko-kr.json`, `package.nls.nl.json`, `package.nls.pl.json`, `package.nls.pt-br.json`, `package.nls.ru.json`, `package.nls.tr.json`, `package.nls.zh-cn.json`, `package.nls.zh-tw.json`); `README.md` also notes `fa` locale support.
- **Packaging and Signing**: `npm run package` cleans build artifacts, runs the Gulp pre-publish bundle pipeline, and packages a VSIX archive with `vsce`. `npm run verifyBundle` validates bundled output, `npm run updateBuildNumber` stamps build versions, and `vscode-python-signing.csproj` handles artifact signing. `.devcontainer/Dockerfile` and `.devcontainer/devcontainer.json` define a reproducible containerized development environment.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Lint, and Test Commands

```bash
npm install
pip install -r requirements.txt
pip install -r news/requirements.txt

npm run compile
npm run build-ipywidgets
npm run compile-webviews-watch
npm run webpack

npm run lint
npm run prettier-fix
npm run checkDependencies

npm run test:unittests
npm run test:unittests:cover
npm run test:cover:report
npm run test:functional
npm run testSingleWorkspace
npm run testMultiWorkspace
npm run testDebugger
npm run testDataScience
npm run testSmoke
npm run testPerformance

python3 -m pythonFiles.tests --no-functional
python3 news
npm run package
npm run verifyBundle
```

### Ordered Reimplementation Steps

1. **Bootstrap IoC and Manifest**: Author `package.json`, `tsconfig.json`, `tsconfig.extension.json`, `tsconfig.datascience-ui.json`, and `package.nls.json` locale bundles. Implement `initializeGlobals` and `initializeComponents` (`src/client/extensionInit.ts`) on InversifyJS (`ServiceManager`, `ServiceContainer`) binding disposables and global or workspace mementos.
2. **Implement Lifecycle Entry and Diagnostics**: Build `src/client/extension.ts` (`activate`, `activateUnsafe`, `displayProgress`, `handleError`, `notifyUser`, `deactivate`), `src/client/sourceMapSupport.ts` (`SourceMapSupport`, `initialize`), and `src/client/startupTelemetry.ts` (`sendStartupTelemetry`, `sendErrorTelemetry`, `getActivationTelemetryProps`, `hasUserDefinedPythonPath`).
3. **Wire Activation Orchestration**: Implement `src/client/extensionActivation.ts` (`activateComponents`, `activateLegacy`) creating the three output channels, followed by `ExtensionActivationManager` (`src/client/activation/activationManager.ts`) for multi-root workspace activation, document-open hooks, and interpreter safety checks.
4. **Implement Language Intelligence Layer**: Build `src/client/activation/commands.ts`, `LanguageServerExtensionActivationService` (`src/client/activation/activationService.ts`) with promise-level reference-counted caching, and `JediExtensionActivator` (`src/client/activation/jedi.ts`) routing VS Code language provider callbacks.
5. **Expose Public API and Engagement Services**: Implement `buildApi` and `IExtensionApi` (`src/client/api.ts`), `AATesting` (`src/client/activation/aaTesting.ts`), and `ExtensionSurveyPrompt` (`src/client/activation/extensionSurvey.ts`), loading local test experiments from `experiments.json`.
6. **Integrate Subsystems and Schemas**: Add interpreter discovery, terminal activation, linters, formatters, debugpy DAP adapters, test explorers, React and Monaco Jupyter Notebook webviews (`customEditor.json`, `package.datascience-ui.dependencies.json`), and Conda Draft-04 schemas (`schemas/conda-environment.json`, `schemas/conda-meta.json`, `schemas/condarc.json`).
7. **Build Harnesses and Packaging**: Implement the Mocha runner (`src/test/index.ts`), Python pytest wrapper (`pythonFiles/tests/__main__.py`), changelog CLI (`news/__main__.py`), dev container (`.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`), and signing project (`vscode-python-signing.csproj`).

### Grounded Source Provenance

- **Inspected Source Modules and Entry Points**: `src/client/extension.ts`, `src/client/extensionInit.ts`, `src/client/extensionActivation.ts`, `src/client/api.ts`, `src/client/constants.ts`, `src/client/sourceMapSupport.ts`, `src/client/startupTelemetry.ts`, `src/client/activation/aaTesting.ts`, `src/client/activation/activationManager.ts`, `src/client/activation/activationService.ts`, `src/client/activation/commands.ts`, `src/client/activation/extensionSurvey.ts`, `src/client/activation/jedi.ts`, `src/test/index.ts`, `pythonFiles/tests/__main__.py`, `news/__main__.py`.
- **Inspected Manifests, Schemas, Configs, and Docs**: `package.json`, `package.datascience-ui.dependencies.json`, `customEditor.json`, `experiments.json`, `schemas/conda-environment.json`, `schemas/conda-meta.json`, `schemas/condarc.json`, `requirements.txt`, `news/requirements.txt`, `pythonFiles/pyproject.toml`, `tsconfig.json`, `tsconfig.extension.json`, `tsconfig.datascience-ui.json`, `tsfmt.json`, `tslint.json`, `vscode-python-signing.csproj`, `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `README.md`, `CONTRIBUTING.md`, `news/README.md`, `news/1 Enhancements/README.md`, `package.nls.json`, `package.nls.de.json`, `package.nls.es.json`, `package.nls.fr.json`, `package.nls.it.json`, `package.nls.ja.json`, `package.nls.ko-kr.json`, `package.nls.nl.json`, `package.nls.pl.json`, `package.nls.pt-br.json`, `package.nls.ru.json`, `package.nls.tr.json`, `package.nls.zh-cn.json`, `package.nls.zh-tw.json`.
- **Grounded Symbols Cited**: `activate`, `deactivate`, `activateUnsafe`, `displayProgress`, `handleError`, `IAppShell`, `notifyUser`, `initializeGlobals`, `initializeComponents`, `activateComponents`, `activateLegacy`, `IExtensionApi`, `buildApi`, `VSCode`, `SourceMapSupport`, `initialize`, `enabled`, `disable`, `enableSourceMaps`, `enableSourceMap`, `rename`, `IStopWatch`, `sendStartupTelemetry`, `sendErrorTelemetry`, `isUsingGlobalInterpreterInWorkspace`, `hasUserDefinedPythonPath`, `getPreferredWorkspaceInterpreter`, `getActivationTelemetryProps`, `AATesting`, `ExtensionActivationManager`, `activateWorkspace`, `onDocOpened`, `evaluateAutoSelectedInterpreterSafety`, `addHandlers`, `addRemoveDocOpenedHandlers`, `onWorkspaceFoldersChanged`, `hasMultipleWorkspaces`, `getWorkspaceKey`, `IActivatedServer`, `LanguageServerExtensionActivationService`, `get`, `sendTelemetryForChosenLanguageServer`, `isJediUsingDefaultConfiguration`, `onDidChangeInterpreter`, `getCurrentLanguageServerType`, `createRefCountedServer`, `logStartup`, `onDidChangeConfiguration`, `getKey`, `onClearAnalysisCaches`, `extensionSurveyStateKeys`, `ExtensionSurveyPrompt`, `shouldShowBanner`, `showSurvey`, `launchSurvey`, `JediExtensionActivator`, `start`, `provideRenameEdits`, `provideDefinition`, `provideHover`, `provideReferences`, `provideCompletionItems`, `resolveCompletionItem`, `onDidChangeCodeLenses`, `provideCodeLenses`, `provideDocumentSymbols`, `SetupOptions`, `configure`, `activatePythonExtensionScript`, `run`, `parse_args`, and `main`.