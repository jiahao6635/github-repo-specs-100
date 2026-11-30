# DonJayamanne/vscode-jupyter — Reimplementation Specification

- **Rank**: 73
- **Repository**: `DonJayamanne/vscode-jupyter`
- **URL**: https://github.com/DonJayamanne/vscode-jupyter
- **Commit / Snapshot**: `1d8721876644fad74478b3f23db60b002845ecce` (`git_blobless`, branch `fixAssignment`)

## 1. Purpose and Scope

`vscode-jupyter` (`package.json` name `jupyter`, version `2023.10.100`, MIT license) is a Visual Studio Code extension delivering native Jupyter Notebook (`.ipynb`) execution, Interactive Window workflows, variable and dataframe inspection, plot viewing, IPyWidget rendering, cell debugging (including Run by Line), and notebook export across desktop and browser hosts.

Core capabilities:
- **Multi-language notebook execution**: Runs Python environments and non-Python Jupyter kernelspecs (such as Julia, R, and C#) atop VS Code's built-in Notebook UI while preserving editor features (hot exit, outline view, breadcrumbs, folding, and fast document load while execution services initialize asynchronously).
- **Dual-host operation**: Executes in desktop VS Code (Node host via `src/extension.node.ts`) and browser environments such as `vscode.dev`, `github.dev`, and GitHub Codespaces (Web host via `src/extension.web.ts`).
- **Extensible server and kernel APIs**: Publishes stable, proposed, internal, and unstable extension APIs allowing third-party extensions to register Jupyter server collections, hook kernel startup, and inspect kernel sockets.
- **Localization and companion ecosystem**: Localizes UI copy in 15 locales (`de`, `en`, `es`, `fa`, `fr`, `it`, `ja`, `ko-kr`, `nl`, `pl`, `pt-br`, `ru`, `tr`, `zh-cn`, `zh-tw`) via `package.nls.json`, and bundles companion extensions (`ms-toolsai.jupyter-keymap`, `ms-toolsai.jupyter-renderers`, `ms-toolsai.vscode-jupyter-cell-tags`, `ms-toolsai.vscode-jupyter-slideshow`).

Explicit non-goals:
- Not a Jupyter kernel itself; local Python execution requires an external Python environment with the `jupyter` package or an installed language kernelspec (`README.md`).
- Does not implement Python language servers (Pylance, Microsoft Python Language Server) or `debugpy` internals; those live in separate extensions and repositories (`CONTRIBUTING.md`).
- Disables notebook and Interactive Window cell execution in untrusted workspaces (`package.nls.json`).

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans `1,542` total files (`1,374` filtered, `10.39 MB` total), dominated by TypeScript (`923` `.ts` and `31` `.tsx` files, `7.12 MB`), Python (`73` files, `2.32 MB`), and Jupyter Notebooks (`56` files, `0.67 MB`), plus CSS, JavaScript, Dockerfiles, Bash, HTML, PowerShell, and Less.

Runtime prerequisites (`CONTRIBUTING.md`): Node.js `16.14.2`, npm `8.15.1`, Python `3.6+`, targeting Windows, macOS, and Linux plus browser webworkers.

| Layer | Packages and Versions (`package.json`) | Responsibility |
| --- | --- | --- |
| IoC and Reactive Core | `inversify` (`^6.0.1`), `reflect-metadata` (`^0.1.12`), `rxjs` (`^6.5.4`), `rxjs-compat` (`^6.5.4`), `lodash` (`^4.17.21`), `semver` (`^5.7.2`), `uuid` (`^3.3.2`) | Dependency injection container, observable streams, utility helpers |
| Jupyter Wire and Kernels | JupyterLab `services` (`6.1.17`), `nbformat` (`3.1.17`), `coreutils` (`5.1.17`); nteract `messaging` (`^7.0.0`); `zeromq` (`^6.0.0-beta.16`), `zeromqold` (`6.0.0-beta.6`); `ws` (`^6.2.2`), `isomorphic-ws` (`^4.0.1`), `node-fetch` (`^2.6.7`), `cross-fetch` (`^3.1.5`) | Local raw ZMQ kernels, remote Jupyter HTTP and WebSocket sessions, notebook format handling |
| Webviews and IPyWidgets | Jupyter Widgets `base` (`4.0.0`), `controls` (`3.0.0`), `schema` (`0.4.0`); Lumino `widgets` (`^1.28.0`); `react` (`^16.5.2`), `react-dom` (`^16.5.2`), `redux` (`^4.0.4`), `react-redux` (`^7.1.1`); Fluent UI `react` (`^7.160.1`); `react-data-grid` (`^6.0.2-0`), `react-virtualized` (`^9.21.1`), `slickgrid` (`^2.4.17`), `styled-components` (`^5.2.1`), `marked` (`^4.0.10`), `ansi-to-html` (`^0.6.7`) | Data Viewer, Variable Viewer, Plot Viewer, IPyWidget rendering, ANSI and Markdown output |
| LSP, Debug, Export, Telemetry | `vscode-languageclient` (`8.0.2-next.5`), `vscode-languageserver` (`8.0.2-next.5`), `vscode-languageserver-protocol` (`3.17.2-next.6`), `vscode-jsonrpc` (`8.0.2-next.1`), VS Code `jupyter-lsp-middleware` (`^0.2.50`), VS Code `python-extension` (`^1.0.4`), `vscode-debugprotocol` (`^1.41.0`), VS Code `extension-telemetry` (`^0.7.7`), `vscode-tas-client` (`^0.1.63`), `pdfkit` (`^0.13.0`), `svg-to-pdfkit` (`^0.1.8`) | Cell IntelliSense middleware, Python extension integration, DAP debugging, experimentation, telemetry, PDF and SVG export |
| Process, FS, and Build | `fs-extra` (`^4.0.3`), `glob` (`^7.1.2`), `portfinder` (`^1.0.25`), `tcp-port-used` (`^1.0.1`), `pidtree` (`^0.6.0`), `jsonc-parser` (`^2.0.3`), `sudo-prompt` (`^9.2.1`), `node-gyp-build` (`^4.6.0`), `enonic` `fnv-plus` (`^1.3.0`); toolchain: `tsc`, `webpack`, `esbuild` via `tsx`, `gulp`, `vsce`, `mocha`, `nyc`, `eslint`, `prettier`, `vscode-test-web`, `pytest` | OS process management, port probing, file IO, hashing, dual-target bundling, VSIX packaging, automated tests |

## 3. Architecture, Directory Layout, and Module Structure

The extension follows a dependency-injected layered architecture split by host capability (Node versus Web), with compile-time contracts isolating extension APIs, commands, webview messaging, and GDPR telemetry schemas.

| Path (`referenced_paths`) | Subsystem | Responsibility |
| --- | --- | --- |
| `src/extension.node.ts` | Node Host Entry | Desktop VS Code `activate` and `deactivate`, IoC setup, home and username log redaction, local service bootstrap |
| `src/extension.web.ts` | Web Host Entry | Browser VS Code `activate` and `deactivate`, web-safe logging and telemetry globals, `IsWebExtension` binding |
| `src/api.d.ts` | Public API | Stable extension API: `Jupyter`, `JupyterServerCollection`, `JupyterServerProvider`, `JupyterServer`, `JupyterServerConnectionInformation`, `JupyterServerCommandProvider`, `JupyterServerCommand` |
| `src/api.internal.d.ts`, `src/api.pythonIntegration.d.ts` | Internal and Python API | Internal augmentations (`JupyterServerCollection`, `IJupyterUriProvider`) and Python extension integration (`PythonApi`) |
| `src/api.unstable.d.ts` | Unstable API | Kernel metadata union (`KernelConnectionMetadata`), `PythonEnvironment`, `IKernelSocket`, `IKernelConnectionInfo`, `IExportedKernelService`, legacy `IJupyterUriProvider` |
| `src/api.proposed.jupyterSettings.d.ts`, `src/api.proposed.kernelStarupHook.d.ts`, `src/api.proposed.mappedRemoteDirectory.d.ts`, `src/api.proposed.removeJupyterServer.d.ts`, `src/api.proposed.websocketProtocols.d.ts` | Proposed APIs | Additive module augmentations for Jupyter server settings, kernel startup hooks, mapped remote directories, server removal, and WebSocket subprotocols |
| `api/package.json`, `api/README.md` | API Type Package | Standalone npm type definitions package for external extensions consuming the Jupyter extension API |
| `src/commands.ts` | Command Typing | Strict command-ID to argument-tuple map (`ICommandNameArgumentTypeMapping`, `CommandIds`) and context key types (`ContextKeyValue`) |
| `src/interactive-window/InteractiveControllerHelper.ts` | Interactive Window | Inversify-managed controller resolution (`getInitialController`, `getSelectedController`, `getRegisteredController`) and `createKernel` lifecycle |
| `src/messageTypes.ts` | Webview RPC | Bidirectional extension-to-webview message enums (`InteractiveWindowMessages`, `IPyWidgetMessages`, `SharedMessages`, `ErrorRendererMessageType`) and payload mapping (`IInteractiveWindowMapping`) |
| `src/telemetry.ts`, `src/telemetryGenerator.node.ts`, `src/gdpr.ts` | Telemetry and GDPR | Typed telemetry registry (`IEventNamePropertyMapping`), TypeScript compiler API extractor (`TypeScriptLanguageServiceHost`), and generated GDPR fragment (`src/gdpr.ts`) |
| `resources/MagicPython.tmLanguage.json`, `resources/defaultTheme.json`, `snippets/python.json`, `package.nls.json` | Assets and L10n | Python syntax grammar, default webview theme, code snippets, localized command titles and walkthroughs |
| `tsconfig.base.json`, `tsconfig.json`, `src/tsconfig.extension.node.json`, `src/tsconfig.extension.web.json`, `tsconfig.datascience-ui.json` | TS Build Graph | Shared compiler options plus separate compilation graphs for Node host, Web host, and React datascience webviews |
| `pythonFiles/pyproject.toml`, `pythonFiles/tests/__main__.py`, `requirements.txt` | Python Runtime and Tests | Python helper packaging configuration, dependencies, and pytest CLI test harness |
| `package.json`, `CodeQL.yml`, `.github/codecov.yml`, `.github/dependabot.yml`, `.vscode/extensions.json`, `.vscode/launch.json`, `.vscode/settings.json`, `.vscode/tasks.json`, `README.md`, `CONTRIBUTING.md` | Manifests and DevOps | Extension manifest, npm scripts, static analysis classifiers, coverage, dependency bots, IDE launch and task configs |

## 4. Entry Points and Execution Flow

Four primary execution entry points drive the system:

1. **Desktop Node Extension Host (`src/extension.node.ts`)**: Exported `activate(context: IExtensionContext): Promise<IExtensionApi>` and `deactivate(): Thenable<void>` serve the VS Code Node extension host (bundle entry configured via `package.json`).
2. **Browser Web Extension Host (`src/extension.web.ts`)**: Parallel `activate` and `deactivate` entry points compiled by webpack (`compile-web`) for `vscode.dev` and `github.dev`.
3. **GDPR Telemetry Generator (`src/telemetryGenerator.node.ts`)**: Default async export invoked via `npm run generateTelemetry` (`gulp generateTelemetry`) to statically analyze `src/telemetry.ts` and regenerate `src/gdpr.ts`.
4. **Python Test Harness (`pythonFiles/tests/__main__.py`)**: CLI entry point calling `parse_args()` and `main(pytestargs, markers)` to invoke `pytest.main(...)` with Python helper roots prepended to `sys.path`.

End-to-end extension startup flow (`src/extension.node.ts` and `src/extension.web.ts`):

```text
activate(context):
  register disposable on context.subscriptions -> Exiting.isExiting = true
  try:
    [api, ready, serviceContainer] = await activateUnsafe(context, stopWatch, durations)
      1. activationDeferred = createDeferred(); displayProgress(activationDeferred.promise)
      2. durations.startActivateTime = stopWatch.elapsedTime
      3. [serviceManager, serviceContainer] = initializeGlobals(context)
      4. addConsoleLogger(); addOutputChannel(context, serviceManager)
         - creates OutputChannel('jupyter', 'log'), binds STANDARD_OUTPUT_CHANNEL,
           JUPYTER_OUTPUT_CHANNEL, and IsCodeSpace = (env.uiKind == UIKind.Web)
         - Node only: attaches OutputChannelLogger scrubbing tryGetHomePath() & tryGetUsername()
      5. await activateLegacy(context, serviceManager, serviceContainer)
         - binds IsDevMode and IsWebExtension (false in Node, true in Web)
         - sets VS Code context 'jupyter.development' when IsDevMode is true
      6. await activateComponents(context, serviceManager, serviceContainer)
      7. returns [buildApi(ready, serviceContainer), ready, serviceContainer]
    sendStartupTelemetry(ready, durations, stopWatch, serviceContainer).catch(noop)
    await ready; return api
  catch ex:
    await handleError(ex, durations)  # logs, notifies user via notifyUser, emits failure telemetry
```

Key divergence between hosts:
- `src/extension.node.ts` imports OS user and path probes (`tryGetHomePath`, `tryGetUsername`, `escapeRegExp`) to redact local PII from the `jupyter` output channel and sets `IsWebExtension` to `false`, enabling local Python interpreter discovery and raw ZMQ kernels.
- `src/extension.web.ts` initializes telemetry globals with an empty async map (`initializeTelemetryGlobals(() => Promise.resolve(new Map()))`), omits local filesystem redaction helpers, and sets `IsWebExtension` to `true`, restricting execution to remote Jupyter servers.

## 5. Core Data Models, Schemas, and State

### Kernel Connection and Python Environment Models (`src/api.unstable.d.ts`)

All kernel discovery, picker presentation, controller registration, and execution dispatch operate over the 4-variant discriminated union `KernelConnectionMetadata`:

```typescript
type PythonVersion = { raw: string; major: number; minor: number; patch: number };
type PythonEnvironment = {
  id: string; displayName?: string; uri: Uri; version?: PythonVersion;
  sysPrefix: string; envType?: EnvironmentType; envName?: string; envPath?: Uri;
};
type LocalKernelSpecConnectionMetadata = Readonly<{
  kernelModel?: undefined; kernelSpec: IJupyterKernelSpec; interpreter?: PythonEnvironment;
}>;
type RemoteKernelSpecConnectionMetadata = Readonly<{
  kind: 'startUsingRemoteKernelSpec'; kernelModel?: undefined; interpreter?: undefined;
  kernelSpec: IJupyterKernelSpec; baseUrl: string; id: string;
}>;
type PythonKernelConnectionMetadata = Readonly<{
  kind: 'startUsingPythonInterpreter'; kernelSpec: IJupyterKernelSpec;
  interpreter: PythonEnvironment; id: string;
}>;
type LiveKernelModel = IJupyterKernel & Partial<IJupyterKernelSpec> & {
  model: Session.IModel | undefined; notebook?: { path?: string };
};
type LiveRemoteKernelConnectionMetadata = Readonly<{
  kernelModel: LiveKernelModel; interpreter?: PythonEnvironment; baseUrl: string;
}>;
type KernelConnectionMetadata = LocalKernelSpecConnectionMetadata
  | RemoteKernelSpecConnectionMetadata | PythonKernelConnectionMetadata
  | LiveRemoteKernelConnectionMetadata;
```

- `ActiveKernel` aliases `LiveRemoteKernelConnectionMetadata`.
- `IKernelConnectionInfo` wraps `{ connection: Kernel.IKernelConnection; ... }` alongside `IKernelSocket` operating on `WebSocketData` (`string | Buffer | ArrayBuffer | Buffer[]`), exposed through `IExportedKernelService`.

### Jupyter Server Provider Models (`src/api.d.ts` and Proposed Augmentations)

| Symbol | Defined or Augmented In | Core Contract |
| --- | --- | --- |
| `Jupyter` | `src/api.d.ts`, `src/api.pythonIntegration.d.ts`, `src/api.unstable.d.ts` | Root exported API surface for server collections, Python integration (`PythonApi`), and unstable kernel services |
| `JupyterServerCollection` | `src/api.d.ts`, `src/api.internal.d.ts` | Registered named collection binding a `JupyterServerProvider` and optional command provider |
| `JupyterServerProvider` | `src/api.d.ts`, `src/api.proposed.kernelStarupHook.d.ts`, `src/api.proposed.removeJupyterServer.d.ts` | Resolves server lists and connection info; proposed hooks intercept kernel startup (`Session`, `Uri`, `CancellationToken`) and handle server removal |
| `JupyterServer` | `src/api.d.ts`, `src/api.proposed.mappedRemoteDirectory.d.ts` | Identifies a server entry with proposed mapped remote directory `Uri` |
| `JupyterServerConnectionInformation` | `src/api.d.ts`, `src/api.proposed.jupyterSettings.d.ts`, `src/api.proposed.websocketProtocols.d.ts` | Base URL, auth headers, fetch, and WebSocket configuration, extended with JupyterLab server settings and WebSocket subprotocols |
| `JupyterServerCommand`, `JupyterServerCommandProvider` | `src/api.d.ts` | Quick-pick actions displayed inside the kernel and server selector |
| `IJupyterUriProvider`, `IJupyterServerUri` | `src/api.internal.d.ts`, `src/api.unstable.d.ts` | Legacy server URI resolution contract retained for backward compatibility |

### Commands, Webview Messages, and Telemetry Schemas

- **Command and Context Key Types (`src/commands.ts`)**: `ContextKeyPrimitiveValue` (`null | undefined | boolean | number | string | Uri`), `ContextKeyValue` (primitive, array, or record of primitives), `ICommandNameArgumentTypeMapping`, and `CommandIds = keyof ICommandNameArgumentTypeMapping`.
- **Webview Messaging (`src/messageTypes.ts`)**: Enumerations `InteractiveWindowMessages`, `IPyWidgetMessages`, `SharedMessages`, `SysInfoReason`, and const enum `ErrorRendererMessageType`; payload types `IFinishCell`, `IShowDataViewer`, `IShowDataViewerFromVariablePanel`, `LoadIPyWidgetClassLoadAction` (`{ className: string; moduleName: string; moduleVersion: string }`), `ILoadIPyWidgetClassFailureAction`, `NotifyIPyWidgetWidgetVersionNotSupportedAction` (`{ moduleName: 'qgrid'; moduleVersion: string }`), `LocalizedMessages`, `Localizations` (`{ errorOutputExceedsLinkToOpenFormatString: string }`), unified in `IInteractiveWindowMapping`.
- **Telemetry Type-Level Schema (`src/telemetry.ts`, `src/gdpr.ts`)**:

```typescript
type DurationMeasurement = { duration: number };
type ResourceTypeTelemetryProperty = { resourceType?: 'notebook' | 'interactive' };
type Feature = 'Notebook' | 'InteractiveWindow' | 'PlotViewer' | 'DataFrameViewer'
  | 'Debugger' | 'KernelPicker' | 'Import-Export' | 'VariableViewer';
type EventTag = 'Cell Execution' | 'Remote' | 'Widgets' | 'KernelStartup' | 'IntelliSense';
type IPropertyDataMeasurement = IBasePropertyData & { isMeasurement: true };
type IPropertyDataNonMeasurement = IBasePropertyData & { isMeasurement?: false };
type AllEventPropertiesData<T> = {
  [P in keyof Required<T>]: Required<T>[P] extends number
    ? IPropertyDataMeasurement : IPropertyDataNonMeasurement;
};
type IEventData = IGdprEventData & ICustomEventData;
type TelemetryEventInfo<P> = GdprEventDefinition<P>;
```

`EventSource` and `ICustomEventData` classify event provenance (user action versus system event) and feature ownership (`Owner`: `'donjayamanne' | 'amunger' | 'IanMatthewHuff' | 'rebornix' | 'roblourens' | 'unknown'`). Shared classification factories (`globallySharedProperties`, `commonClassificationForDurationProperties`, `commonClassificationForResourceType`, `commonClassificationForErrorProperties`, `commonClassificationForResourceSpecificTelemetryProperties`) feed `IEventNamePropertyMapping`, compiled into `src/gdpr.ts` fragment `F1` (`duration`, `failed`, `failureCategory`, `failureSubCategory`, `pythonErrorFile`, `pythonErrorFolder`, `pythonErrorPackage`, `stackTrace`, `isInsiderExtension`).

### Runtime State Invariants

- Exactly one Inversify `IServiceContainer` (`activatedServiceContainer`) owns singleton service lifetimes per activation.
- `IsWebExtension`, `IsDevMode`, and `IsCodeSpace` are bound once during startup and never mutated afterward.
- `Exiting.isExiting` transitions monotonically from `false` to `true` upon extension disposal.
- Every active `NotebookDocument` maps to at most one selected `IVSCodeNotebookController` tracked by `IControllerRegistration` and `InteractiveControllerHelper`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Extension Exported API (`api/README.md`, `src/api.d.ts`, `src/api.unstable.d.ts`)

Third-party VS Code extensions obtain the exported `Jupyter` API asynchronously via `extensions.getExtension('ms-toolsai.jupyter')?.exports` (typed via the standalone package in `api/package.json`). External extensions can:
- Register a `JupyterServerCollection` backed by a `JupyterServerProvider` and `JupyterServerCommandProvider`.
- Attach proposed extensions for Jupyter server settings (`src/api.proposed.jupyterSettings.d.ts`), kernel startup hooks (`src/api.proposed.kernelStarupHook.d.ts`), mapped remote directories (`src/api.proposed.mappedRemoteDirectory.d.ts`), server removal (`src/api.proposed.removeJupyterServer.d.ts`), and custom WebSocket subprotocols (`src/api.proposed.websocketProtocols.d.ts`).
- Query active kernels and wrap low-level kernel sockets via `IExportedKernelService`, `IKernelConnectionInfo`, and `IKernelSocket` (`src/api.unstable.d.ts`).
- Supply tabular data to the Data Viewer via `IDataViewerDataProvider` (`src/api.unstable.d.ts`).

### VS Code Commands and Context Keys (`package.nls.json`, `src/commands.ts`)

| Category | Representative Command IDs | Behavior |
| --- | --- | --- |
| Notebook Creation and Layout | `ipynb.newUntitledIpynb`, `jupyter.notebookeditor.expandallcells`, `jupyter.notebookeditor.collapseallcells` | Create untitled `.ipynb` documents; expand or collapse all cells |
| Cell Execution | `jupyter.runcell`, `jupyter.runcurrentcell`, `jupyter.runcurrentcelladvance`, `jupyter.runallcells`, `jupyter.runallcellsabove`, `jupyter.runcellandallbelow` | Queue and run targeted cell ranges on the active `NotebookController` |
| Cell Editing and Selection | `jupyter.insertCellAbove`, `jupyter.insertCellBelow`, `jupyter.insertCellBelowPosition`, `jupyter.deleteCells`, `jupyter.selectCell`, `jupyter.selectCellContents`, `jupyter.extendSelectionByCellAbove`, `jupyter.extendSelectionByCellBelow`, `jupyter.moveCellsUp`, `jupyter.moveCellsDown` | Structural notebook mutations and selection range updates |
| Interactive Window | `jupyter.runFileInteractive`, `jupyter.debugFileInteractive`, `jupyter.execSelectionInteractive`, `jupyter.runtoline`, `jupyter.runfromline` | Execute or debug script files, selections, or line ranges in the Interactive Window |
| Debugging and Run by Line | `jupyter.runByLine`, `jupyter.runByLineNext`, `jupyter.runByLineStop`, `jupyter.debugCell`, `jupyter.debugcell`, `jupyter.debugstepover`, `jupyter.debugcontinue`, `jupyter.debugstop` | Step-by-step cell debugging over DAP (`vscode-debugprotocol`) |
| Export, Kernels, Cache, Diagnostics | `jupyter.exportAsPythonScript`, `jupyter.exportToHTML`, `jupyter.exportToPDF`, `jupyter.filterKernels`, `dataScience.clearCache`, `dataScience.clearUserProviderJupyterServerCache`, `jupyter.replayPylanceLog`, `jupyter.replayPylanceLogStep` | Export notebooks, filter kernel picker entries, purge cached state, replay Pylance diagnostics |

Context keys use `ContextKeyValue` via `commands.executeCommand('setContext', ...)`; `jupyter.development` is set to `true` in dev mode (`src/extension.node.ts`, `src/extension.web.ts`).

### Wire, IPC, and CLI Interfaces

| Interface | Transport and Library | Contract Details |
| --- | --- | --- |
| Local Raw Kernel Protocol (Node only) | ZeroMQ (`zeromq`, `zeromqold`) + nteract `messaging` | Direct local ZMQ shell, iopub, stdin, control, and heartbeat channels using free TCP ports allocated via `portfinder` and `tcp-port-used` |
| Remote Jupyter Server HTTP and WebSocket | JupyterLab `services` (`6.1.17`), `node-fetch`, `cross-fetch`, `ws`, `isomorphic-ws` | Connects to server `baseUrl` (for example `GET https://jupyter.example.com/api/kernelspecs`, `POST https://jupyter.example.com/api/sessions`, `GET https://jupyter.example.com/api/kernels`) and upgrades kernel channel WebSockets with auth headers and optional subprotocols from `JupyterServerConnectionInformation` |
| Webview PostMessage RPC | VS Code Webview messaging (`src/messageTypes.ts`) | Strongly typed bidirectional messages defined in `IInteractiveWindowMapping` covering `InteractiveWindowMessages`, `IPyWidgetMessages`, `SharedMessages`, and `ErrorRendererMessageType` |
| Language Server and Debugger | `vscode-languageclient`, `vscode-jsonrpc`, `jupyter-lsp-middleware`, `vscode-debugprotocol` | Maps notebook cells to virtual documents for IntelliSense and proxies DAP sessions for cell debugging |
| Python Test CLI (`pythonFiles/tests/__main__.py`) | Python `argparse` + `pytest.main` | Flags: `--functional` (selects marker `functional`), `--no-functional` (selects marker `not functional`), plus passthrough pytest flags; exits with `pytest.main` status code (`0` pass, non-zero failure) |

## 7. Core Behaviors, Algorithms, and Control Flow

### Interactive Window Controller Selection and Kernel Binding (`src/interactive-window/InteractiveControllerHelper.ts`)

`InteractiveControllerHelper` injects `IControllerRegistration` and an optional `IInterpreterService` (allowing full operation when `ms-python.python` is not installed). Controller lookup and kernel creation follow a deterministic precedence chain:

```python
async def getInitialController(resource, preferredConnection=None):
    # 1. Explicit caller preference wins if registered for InteractiveWindowView
    if preferredConnection is not None:
        controller = controllerRegistration.get(preferredConnection, InteractiveWindowView)
        if controller is not None:
            return controller

    # 2. Reuse the previously selected Interactive Window controller if still registered
    previous = lookupPreviouslySelectedInteractiveController(resource)
    if previous is not None and controllerRegistration.isRegistered(previous):
        return previous

    # 3. Fall back to the active Python interpreter when interpreterService is available
    if interpreterService is not None:
        return await createActiveInterpreterController(
            InteractiveWindowView, resource, interpreterService, controllerRegistration
        )
    return None

async def createKernel(metadata, controller, resource, notebookDocument, disposables):
    # Dispatch based on KernelConnectionMetadata discriminant:
    # - 'startUsingPythonInterpreter': launch kernel via metadata.interpreter.uri + kernelSpec
    # - LocalKernelSpecConnectionMetadata: launch local kernelSpec (Node ZMQ or local server)
    # - 'startUsingRemoteKernelSpec': start new remote session at metadata.baseUrl
    # - LiveRemoteKernelConnectionMetadata: attach to existing metadata.kernelModel.model
    kernel = await kernelProvider.getOrCreate(notebookDocument, metadata, controller, resource)
    disposables.append(kernel.onDisposedCleanupHandle())
    return kernel
```

Helper predicates `getSelectedController(notebookDocument)` and `getRegisteredController(metadata)` query active controller state without triggering discovery, while `isActiveInterpreter(metadata, resource, interpreters)` verifies whether a candidate `KernelConnectionMetadata` corresponds to the workspace's active Python interpreter.

### Kernel Connection State Machine and Execution Lifecycle

- **Fast Document Render**: Opening a `.ipynb` file immediately renders cells via VS Code's native Notebook API while kernel discovery, interpreter resolution, and LSP middleware run asynchronously (`README.md`).
- **Connection Dispatch**:
  - In Node (`IsWebExtension === false`), `PythonKernelConnectionMetadata` and `LocalKernelSpecConnectionMetadata` prefer raw ZeroMQ socket connections (`rawKernelSupported` tracked in `globallySharedProperties` in `src/telemetry.ts`) and fall back to local Jupyter server management when required; subprocess trees are reaped cleanly with `pidtree`.
  - In both Node and Web, `RemoteKernelSpecConnectionMetadata` and `LiveRemoteKernelConnectionMetadata` connect through JupyterLab `services` using `JupyterServerConnectionInformation`, invoking any registered kernel startup hook (`src/api.proposed.kernelStarupHook.d.ts`) with the `Session`, notebook `Uri`, and `CancellationToken`.
- **Cell Execution and Debugging**: Execution commands enqueue cells onto the bound `NotebookController`, streaming Jupyter `iopub` outputs (plain text, ANSI converted via `ansi-to-html`, Markdown via `marked`, rich MIME outputs delegated to `ms-toolsai.jupyter-renderers`, and IPyWidget state updates) and emitting `IFinishCell` completion notices. Run by Line (`jupyter.runByLine`, `jupyter.runByLineNext`, `jupyter.runByLineStop`) attaches a DAP session (`vscode-debugprotocol`) to step line-by-line inside a single cell.

### Webview Data Viewer and IPyWidget Loading (`src/messageTypes.ts`)

- Clicking a variable in the Variables panel invokes `IShowDataViewerFromVariablePanel` through `ICommandNameArgumentTypeMapping` (`src/commands.ts`), opening a Data Viewer webview (`IShowDataViewer`) backed by `IDataViewerDataProvider` (`src/api.unstable.d.ts`) and rendered with virtualized grids (`react-data-grid`, `react-virtualized`, `slickgrid`). Slicing validates axis bounds and surfaces localized errors (`sliceIndexError`, `sliceMismatchedAxes` in `LocalizedMessages`).
- IPyWidgets request widget module loads via `IPyWidgetMessages` (`LoadIPyWidgetClassLoadAction`). Load failures report `ILoadIPyWidgetClassFailureAction`, and incompatible `qgrid` module versions dispatch `NotifyIPyWidgetWidgetVersionNotSupportedAction`. Oversized error outputs emit `ErrorRendererMessageType` messages formatted with `Localizations.errorOutputExceedsLinkToOpenFormatString`.

### Compile-Time GDPR Telemetry Extraction (`src/telemetryGenerator.node.ts`)

To keep telemetry annotations synchronized with code without manual drift, `src/telemetryGenerator.node.ts` runs the TypeScript Compiler API as a build-time code generator:

```python
async def generate_gdpr_telemetry():
    host = TypeScriptLanguageServiceHost(source_files, compiler_options)
    program = create_typescript_program(host)
    type_checker = program.getTypeChecker()
    telemetry_sf = program.getSourceFile("src/telemetry.ts")

    mapping_node = findNode(telemetry_sf, mapping_class_position)
    fragments = []
    for member in mapping_node.members:
        # Unwrap Partial<T> via comptePropertyGroupsFromReferenceNode
        props, measures = extract_properties_and_measures(member.type, type_checker)
        # Numeric fields -> isMeasurement: true; non-numeric -> isMeasurement: false
        gdpr_meta = merge_jsdoc_and_event_data(member, globallySharedProperties())
        fragments.append(format_gdpr_fragment(member.name, props, measures, gdpr_meta))

    write_file("src/gdpr.ts", header_comment + join(fragments))
```

`TypeScriptLanguageServiceHost` implements `ts.LanguageServiceHost` (`readFile`, `fileExists`, `getCompilationSettings`, `getScriptFileNames`, `getScriptVersion`, `getProjectVersion`, `getScriptSnapshot`, `getScriptKind`, `getCurrentDirectory`, `getDefaultLibFileName`, `isDefaultLibFileName`) backed by `fs-extra` and `glob`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Controls

| Setting or Environment Variable | Scope | Default or Values | Effect |
| --- | --- | --- | --- |
| `jupyter.development` | VS Code workspace config (`src/extension.node.ts`, `src/extension.web.ts`) | `false` | Enables `IsDevMode` and sets context key `jupyter.development` when not under test execution |
| `telemetry.telemetryLevel` | VS Code user config (`README.md`) | VS Code managed | Disables or scopes telemetry collection globally |
| `IS_PRE_RELEASE_VERSION_OF_JUPYTER_EXTENSION` | Build env (`package.json`) | `true` or `false` | Switches `prePublishBundleStable` versus `prePublishBundlePreRelease` builds |
| `VSC_TEST_BUNDLE` | Build env (`package.json`) | `true` | Builds webpack web bundle with test entry points (`compile-web-test`) |
| `CODE_TESTS_WORKSPACE`, `VSC_JUPYTER_CI_TEST_VSC_CHANNEL`, `TEST_FILES_SUFFIX`, `VSC_JUPYTER_FORCE_LOGGING`, `VSC_JUPYTER_CI_TEST_GREP`, `VSC_JUPYTER_CI_TEST_DO_NOT_INSTALL_PYTHON_EXT` | Test runner env (`package.json`) | Channel `insiders`, grep filters | Configures VS Code desktop integration, webview, Jedi LSP, and non-Python test matrices |

### Error Taxonomy and PII Redaction

- **Startup failures**: Unhandled exceptions inside `activateUnsafe` bypass success telemetry and enter `handleError(ex, startupDurations)`, logging diagnostics, surfacing `notifyUser(msg)`, and emitting failure telemetry.
- **Categorized runtime failures (`src/gdpr.ts`)**: Events carry `failed`, `failureCategory` (such as `kerneldied`, `noipykernel`), `failureSubCategory` (such as broken ZMQ installation), hashed Python frame metadata (`pythonErrorFile`, `pythonErrorFolder`, `pythonErrorPackage`), and PII-stripped Node `stackTrace`.
- **Log sanitization (`src/extension.node.ts`)**: `OutputChannelLogger` strips the local home directory (`tryGetHomePath()`) and OS username (`tryGetUsername()`) escaped via `escapeRegExp` before writing to the `jupyter` output channel.

### Edge Cases and Boundary Conditions

- **Untrusted workspaces**: Cell execution in Notebooks and Interactive Window is blocked per `package.nls.json` (`capabilities.untrustedWorkspace.description`).
- **Missing Python extension**: `InteractiveControllerHelper` injects `IInterpreterService` with `@optional()`, allowing non-Python kernelspecs to execute cleanly (`testNativeNotebooksWithoutPythonInVSCode`).
- **Shutdown races**: Setting `Exiting.isExiting = true` on subscription disposal prevents spurious error prompts while tearing down kernels and channels.
- **Native ZMQ compatibility**: Shipping both `zeromq` (`6.0.0-beta.16`) and `zeromqold` (`6.0.0-beta.6`) alongside `node-gyp-build` handles ABI differences across platforms and Electron versions.
- **Codespaces and Web host detection**: `IsCodeSpace` evaluates `env.uiKind == UIKind.Web`; `IsWebExtension` disables Node-only paths in browser bundles.

### Packaging and Deployment

Releases follow a monthly stable cadence plus pre-release insiders builds (`CONTRIBUTING.md`, `package.json`). Packaging executes `gulp clean`, `gulp prePublishBundle`, and `vsce package` (producing `ms-toolsai-jupyter-insiders.vsix`), gated by `validateTelemetry`, `validateTranslationFiles`, `checkDependencies`, and `verifyUnhandledErrors`. Static analysis (`CodeQL.yml`) classifies test files and generated `dist` and `out` artifacts; `.github/codecov.yml` and `.github/dependabot.yml` govern coverage reporting and automated dependency updates.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Validation, and Test Commands

All scripts are defined in `package.json` and `pythonFiles/tests/__main__.py`:

```bash
npm install
npm run setup-precommit-hook
npm run installPythonLibs
npm run compile-no-watch
npm run compile-web
npm run compile-viewers
npm run generateTelemetry
npm run validateTelemetry
npm run validateTranslationFiles
npm run lint
npm run test:unittests
npm run test:cover:report
python pythonFiles/tests/__main__.py --no-functional
npm run package
```

Additional integration and browser targets in `package.json`:
- Desktop VS Code suites: `npm run testNativeNotebooksInVSCode`, `npm run testNativeNotebooksWithoutPythonInVSCode`, `npm run testNativeNotebooksAndWebviews`, `npm run testJediLSP`, `npm run testSmoke`.
- Browser Web extension suites: `npm run startJupyterServer`, `npm run testWebExtension`, `npm run launchWebExtension`, `npm run openInBrowser`, `npm run stopJupyterServer`.
- Pre-release bundle and bundle analysis: `npm run packagePreRelease`, `npm run webpack-analyze:node`, `npm run webpack-analyze:web`.
- Python environment setup (`CONTRIBUTING.md`): create and activate a Python 3.6+ virtual environment and install packages listed in `requirements.txt`.

### Ordered Reimplementation Steps

1. **Workspace, Manifests, and Assets**: Establish `package.json`, `api/package.json`, `package.nls.json`, TypeScript project configs (`tsconfig.base.json`, `tsconfig.json`, `src/tsconfig.extension.node.json`, `src/tsconfig.extension.web.json`, `tsconfig.datascience-ui.json`), syntax grammar (`resources/MagicPython.tmLanguage.json`), default theme (`resources/defaultTheme.json`), Python snippets (`snippets/python.json`), and Python tooling (`pythonFiles/pyproject.toml`, `requirements.txt`).
2. **Public, Proposed, Internal, and Unstable APIs**: Implement all contract declarations in `src/api.d.ts`, `src/api.internal.d.ts`, `src/api.pythonIntegration.d.ts`, `src/api.unstable.d.ts`, `src/api.proposed.jupyterSettings.d.ts`, `src/api.proposed.kernelStarupHook.d.ts`, `src/api.proposed.mappedRemoteDirectory.d.ts`, `src/api.proposed.removeJupyterServer.d.ts`, and `src/api.proposed.websocketProtocols.d.ts`.
3. **Commands, Webview Contracts, and GDPR Telemetry Pipeline**: Define `src/commands.ts` (`ICommandNameArgumentTypeMapping`, `ContextKeyValue`), `src/messageTypes.ts` (`IInteractiveWindowMapping` and widget enums), `src/telemetry.ts`, and `src/telemetryGenerator.node.ts` to autogenerate `src/gdpr.ts`.
4. **Dual-Host Activation and IoC Bootstrap**: Implement `src/extension.node.ts` and `src/extension.web.ts` with Inversify registration, `IsWebExtension`, `IsDevMode`, `IsCodeSpace`, `Exiting.isExiting`, progress UI, redacted logging, and startup telemetry.
5. **Kernel Transports and Interactive Window**: Implement local ZMQ raw transport (Node), remote JupyterLab `services` HTTP and WebSocket transport (Node and Web), kernel connection dispatch over `KernelConnectionMetadata`, and `InteractiveControllerHelper` in `src/interactive-window/InteractiveControllerHelper.ts`.
6. **Execution, Debugging, LSP, Export, and Webviews**: Wire VS Code `NotebookController` execution, DAP Run by Line and cell debugging, LSP middleware, Python, HTML, and PDF exporters, and React plus Redux viewers (Data Viewer, Variable Viewer, Plot Viewer, IPyWidgets).
7. **Verification Harness and Packaging**: Implement `pythonFiles/tests/__main__.py`, Mocha unit tests, VS Code desktop and web integration tests, CodeQL classifiers (`CodeQL.yml`), CI configs (`.github/codecov.yml`, `.github/dependabot.yml`), and VSIX packaging.

### Grounded Source Provenance

- **Inspected Manifests, Configs, Docs, and Assets**: `package.json`, `package.nls.json`, `api/package.json`, `api/README.md`, `README.md`, `CONTRIBUTING.md`, `CodeQL.yml`, `requirements.txt`, `pythonFiles/pyproject.toml`, `tsconfig.base.json`, `tsconfig.json`, `src/tsconfig.extension.node.json`, `src/tsconfig.extension.web.json`, `tsconfig.datascience-ui.json`, `resources/MagicPython.tmLanguage.json`, `resources/defaultTheme.json`, `snippets/python.json`, `.github/codecov.yml`, `.github/dependabot.yml`, `.vscode/extensions.json`, `.vscode/launch.json`, `.vscode/settings.json`, `.vscode/tasks.json`.
- **Inspected Source and Entry Modules**: `src/extension.node.ts` (`activate`, `deactivate`, `activateUnsafe`, `displayProgress`, `handleError`, `notifyUser`, `activateComponents`, `addConsoleLogger`, `escapeRegExp`, `tryGetUsername`, `tryGetHomePath`, `addOutputChannel`, `activateLegacy`, `initializeGlobals`), `src/extension.web.ts` (`activate`, `deactivate`, `activateUnsafe`, `displayProgress`, `handleError`, `notifyUser`, `activateComponents`, `addConsoleLogger`, `addOutputChannel`, `activateLegacy`, `initializeGlobals`), `src/api.d.ts` (`Jupyter`, `JupyterServerConnectionInformation`, `JupyterServer`, `JupyterServerProvider`, `JupyterServerCommand`, `JupyterServerCommandProvider`, `JupyterServerCollection`), `src/api.internal.d.ts` (`JupyterServerCollection`, `IJupyterUriProvider`), `src/api.pythonIntegration.d.ts` (`Jupyter`), `src/api.proposed.jupyterSettings.d.ts`, `src/api.proposed.kernelStarupHook.d.ts`, `src/api.proposed.mappedRemoteDirectory.d.ts`, `src/api.proposed.removeJupyterServer.d.ts`, `src/api.proposed.websocketProtocols.d.ts`, `src/api.unstable.d.ts` (`IJupyterServerUri`, `IJupyterUriProvider`, `EnvironmentType`, `PythonVersion`, `PythonEnvironment`, `IJupyterKernelSpec`, `LocalKernelSpecConnectionMetadata`, `RemoteKernelSpecConnectionMetadata`, `PythonKernelConnectionMetadata`, `IJupyterKernel`, `LiveKernelModel`, `LiveRemoteKernelConnectionMetadata`, `KernelConnectionMetadata`, `ActiveKernel`, `WebSocketData`, `IKernelSocket`, `IKernelConnectionInfo`, `IExportedKernelService`), `src/commands.ts` (`CommandIds`, `ContextKeyPrimitiveValue`, `ContextKeyValue`, `ICommandNameArgumentTypeMapping`), `src/interactive-window/InteractiveControllerHelper.ts` (`InteractiveControllerHelper`, `getInitialController`, `getSelectedController`, `getRegisteredController`, `createKernel`, `createActiveInterpreterController`, `isActiveInterpreter`), `src/messageTypes.ts` (`NotifyIPyWidgetWidgetVersionNotSupportedAction`, `ILoadIPyWidgetClassFailureAction`, `LoadIPyWidgetClassLoadAction`, `InteractiveWindowMessages`, `IPyWidgetMessages`, `SysInfoReason`, `IFinishCell`, `IShowDataViewer`, `IShowDataViewerFromVariablePanel`, `SharedMessages`, `LocalizedMessages`, `IInteractiveWindowMapping`, `ErrorRendererMessageType`, `Localizations`), `src/telemetry.ts` (`DurationMeasurement`, `ResourceTypeTelemetryProperty`, `Owner`, `Feature`, `EventTag`, `EventSource`, `IGdprEventData`, `ICustomEventData`, `IEventData`, `IBasePropertyData`, `IPropertyDataNonMeasurement`, `IPropertyDataMeasurement`, `AllEventPropertiesData`, `EventPropertiesData`, `GdprEventDefinition`, `PropertyMeasureDefinition`, `globallySharedProperties`, `commonClassificationForDurationProperties`, `commonClassificationForResourceType`, `commonClassificationForErrorProperties`, `commonClassificationForResourceSpecificTelemetryProperties`, `TelemetryEventInfo`, `ResourceSpecificTelemetryProperties`, `IEventNamePropertyMapping`), `src/telemetryGenerator.node.ts` (`TypeScriptLanguageServiceHost`, `findNode`), `src/gdpr.ts`, and `pythonFiles/tests/__main__.py` (`parse_args`, `main`).