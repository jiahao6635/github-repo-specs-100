# SKbarbon/fast_tasks — Reimplementation Specification

- **Rank**: 26
- **Repository**: `SKbarbon/fast_tasks`
- **URL**: https://github.com/SKbarbon/fast_tasks
- **Commit / Snapshot**: `8a588f3790243955513af2ccd73e9fd90846f850` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`fast_tasks` is a daily task-management application written in Python with the Flet UI framework (`main.py`, `requirements.txt`), bundled in the same repository with a vendored copy of the `serious_python` Flutter plugin (`flutter_serious_python/pubspec.yaml`, version `0.2.3`) so the Python application can be packaged and executed natively on iOS and Android devices.

Core capabilities observed across both subsystems:

- **Daily task UI and local persistence**: Responsive Flet desktop and mobile interface with a layered subpage stack, animated completion overlay (`AnimationsBg`), task home screen (`HomePage`), task editing view (`EditTaskPage`), reusable task and subtask widget prefabs, and file-backed task storage tools.
- **Embedded mobile Python runtime**: Cross-platform Flutter plugin (`SeriousPython`) that unpacks zipped Python application assets, injects environment variables, configures extra module search paths, and executes Python 3.10.10 programs asynchronously or synchronously on iOS (Swift MethodChannel over a static CPython XCFramework) and Android (Java MethodChannel plus Dart Isolate and `dart:ffi` CPython bindings).
- **Packaging CLI and host templates**: Dart CLI tool (`PackageCommand`) that bundles Python sources and dependencies into Flutter asset ZIP archives, alongside runnable Flask and Flet Flutter host examples.

**Explicit scope and non-goals**: No remote server synchronization, user authentication, or relational database backend exists in `fast_tasks`. `SeriousPythonPlatform.instance` supports only iOS and Android; desktop targets throw `UnimplementedError`. Mobile Python packages requiring native compiled extensions are unsupported out of the box unless compiled into a custom Kivy-based Python distribution.

## 2. Tech Stack, Runtime, and Dependencies

| Layer | Runtime or Toolchain | Manifest or Config |
| :--- | :--- | :--- |
| Task App (Python) | Python 3.10.10 (CPython embedded target), `asyncio` | `requirements.txt`, `flutter_serious_python/.appveyor.yml` |
| Flutter Plugin (Dart) | Dart SDK `>=3.0.1 <4.0.0`, Flutter `>=3.3.0` | `flutter_serious_python/pubspec.yaml` |
| Android Native & Build | Java `1.8`, AGP `7.3.0`, `minSdkVersion 16`, `compileSdkVersion 31`, NDK `23.1.7779620` (CI uses NDK `25.2.9519653`, `android-33`), CMake `>=3.10` | `flutter_serious_python/android/build.gradle`, `flutter_serious_python/src/CMakeLists.txt`, `flutter_serious_python/.appveyor.yml` |
| iOS Native & Build | iOS `12.0`, Swift `5.0`, CocoaPods, Kivy iOS toolchain | `flutter_serious_python/ios/serious_python.podspec`, `flutter_serious_python/.appveyor.yml` |
| FFI Code Generation | LLVM, `ffigen` against Python 3.10.10 headers | `flutter_serious_python/python_ffigen.yaml` |

### Dependency Matrix

| Ecosystem | Package | Constraint | Role | Source |
| :--- | :--- | :--- | :--- | :--- |
| Python | `flet` | `==0.8.2` | Declarative async Flutter UI rendered from Python | `requirements.txt` |
| Python | `flet_translator` | unpinned | Localization helper for Flet UI | `requirements.txt` |
| Python | `flask` | unpinned | HTTP server in Flask REPL example | `flutter_serious_python/example/flask_example/app/src/main.py` |
| Dart (runtime) | `plugin_platform_interface` | `^2.0.2` | Platform singleton token verification | `flutter_serious_python/pubspec.yaml` |
| Dart (runtime) | `path_provider`, `archive`, `path` | `^2.0.15`, `^3.3.7`, `^1.8.3` | App documents lookup, ZIP decoding, path joining | `flutter_serious_python/pubspec.yaml` |
| Dart (runtime) | `args`, `toml`, `ffi`, `http` | `^2.4.1`, `^0.14.0`, `^2.0.2`, `^0.13.3` | CLI runner, TOML parsing, CPython FFI, HTTP client | `flutter_serious_python/pubspec.yaml` |
| Dart (examples) | `flet`, `cupertino_icons` | local or `^1.0.2` | Flet Flutter host widget and iOS icons | `flutter_serious_python/example/flet_example/lib/main.dart`, `flutter_serious_python/example/flask_example/pubspec.yaml` |
| Dart (dev) | `flutter_test`, `flutter_lints`, `ffigen` | SDK, `^2.0.0`, `^9.0.0` | Tests, lint rules, CPython FFI binding generator | `flutter_serious_python/pubspec.yaml` |
| Android Gradle | `gradle-download-task` | `4.1.2` | Downloads prebuilt Android Python distribution ZIP | `flutter_serious_python/android/build.gradle` |
| iOS CocoaPods | `Flutter`, `z`, `bz2`, `c++`, `sqlite3` | Podspec system libs | Links Flutter engine and static CPython dependencies | `flutter_serious_python/ios/serious_python.podspec` |

## 3. Architecture, Directory Layout, and Module Structure

The repository integrates two cohesive layers: the root `fast_tasks` Flet application (which is also mirrored inside the Flet mobile example at `flutter_serious_python/example/flet_example/app/src/main.py`) and the vendored `serious_python` Flutter plugin.

In the Python application, `Main` orchestrates page chrome, a `flet.Stack` subpage layer for overlaid views (`AnimationsBg` below `HomePage`), and modal `flet.View` navigation for editing tasks (`EditTaskPage`). Presentation widgets reside in the UI prefabs modules while task file creation, editing, and querying are separated into dedicated tools and utils modules.

In `serious_python`, the public `SeriousPython` facade unpacks Flutter assets and delegates runtime execution to `SeriousPythonPlatform.instance`. On Android, Java handles OS-level environment mutation and native library directory discovery while a Dart `Isolate` executes CPython directly via `dart:ffi`. On iOS, Dart delegates execution over a MethodChannel to Swift (`SeriousPythonPlugin`), which invokes static CPython libraries linked through CocoaPods.

| File Path | Subsystem | Primary Responsibility |
| :--- | :--- | :--- |
| `main.py` | Task App | Root `Main` controller: app bootstrap, subpage stack, resize sync, edit view routing, check animation |
| `pages/home_page.py`, `pages/edit_task_page.py` | Task App | Primary task list subpage (`HomePage`) and task editor view (`EditTaskPage`) |
| `ui_prefabs/subpage.py`, `ui_prefabs/bg_animations.py` | Task App | Base `SubPage` container interface and animated emoji overlay (`AnimationsBg`) |
| `ui_prefabs/task_widget.py`, `ui_prefabs/subtask_widget.py` | Task App | Reusable Flet widget prefabs for tasks and nested subtasks |
| `tools/create_task_file.py`, `tools/edit_task.py`, `tools/get_subtasks.py`, `utils/get_user_tasks.py` | Task App | File-backed task creation, mutation, subtask retrieval, and task enumeration |
| `t.py`, `requirements.txt` | Task App | Scratch Python script and pinned dependency manifest |
| `flutter_serious_python/lib/serious_python.dart` | Plugin Core | Public `SeriousPython` facade (`getPlatformVersion`, `run`, `runProgram`); re-exports archive utilities |
| `flutter_serious_python/lib/src/serious_python_platform_interface.dart` | Plugin Core | Abstract `SeriousPythonPlatform` contract and target-platform singleton dispatch |
| `flutter_serious_python/lib/src/utils.dart` | Plugin Core | Asset and file ZIP extraction helpers (`extractAssetOrFile`, `extractAssetZip`, `extractFileZip`, `extractAsset`) |
| `flutter_serious_python/lib/src/android/serious_python_android.dart` | Android Plugin | `SeriousPythonAndroid`, `runPythonProgram` Isolate entry point, and `getDirFiles` |
| `flutter_serious_python/lib/src/android/cpython.dart`, `flutter_serious_python/lib/src/android/gen.dart` | Android Plugin | Re-export barrel and `ffigen`-generated `CPython` C-API bindings |
| `flutter_serious_python/android/src/main/java/com/flet/serious_python/AndroidPlugin.java` | Android Native | Java `MethodCallHandler` exposing Android version, native library path, and `Os.setenv` |
| `flutter_serious_python/lib/src/ios/serious_python_ios.dart`, `flutter_serious_python/ios/Classes/SeriousPythonPlugin.swift` | iOS Plugin | Dart `SeriousPythonIOS` MethodChannel client and Swift native Python runner |
| `flutter_serious_python/ios/serious_python.podspec`, `flutter_serious_python/ios/pod_templates/Python.xcframework/Info.plist` | iOS Build | CocoaPods build script fetching CPython iOS dist, compiling bytecode archives, and assembling XCFramework |
| `flutter_serious_python/src/CMakeLists.txt`, `flutter_serious_python/src/serious_python.c`, `flutter_serious_python/src/serious_python.h` | Native C FFI | Shared C FFI library scaffold exporting `sum` and `sum_long_running` |
| `flutter_serious_python/bin/main.dart`, `flutter_serious_python/bin/package_command.dart` | Packaging CLI | `CommandRunner` entry point and `PackageCommand` ZIP bundler |
| `flutter_serious_python/example/flet_example/lib/main.dart`, `flutter_serious_python/example/flet_example/app/src/main.py` | Flet Example | Mobile Flutter host launching embedded `fast_tasks` `Main` via `SeriousPython.runProgram` |
| `flutter_serious_python/example/flask_example/lib/main.dart`, `flutter_serious_python/example/flask_example/app/src/main.py` | Flask Example | Mobile Flutter REPL client (`MyApp`) communicating with embedded Flask `PythonRunner` |
| `flutter_serious_python/test/serious_python_test.dart`, `flutter_serious_python/test/serious_python_method_channel_test.dart` | Tests | Plugin interface and MethodChannel unit tests |

## 4. Entry Points and Execution Flow

The repository exposes four executable entry points across standalone Python execution, mobile Flutter hosts, and CLI packaging:

1. **Standalone Flet Application (`main.py`)**: Top-level execution instantiates `Main()`, whose `__init__` invokes `flet.app(target=self.app, assets_dir="assets")`. Flet calls `Main.app(page)`, which configures window metadata (`page.title = "Fast task"`, `ThemeMode.LIGHT`, `ScrollMode.ALWAYS`, zero padding, `"Home"` `AppBar`, black `"+"` `FloatingActionButton`), mounts `flet.SafeArea(content=self.main_stack)`, pushes `AnimationsBg(emoji="✅")` followed by `HomePage` via `open_subpage`, and flushes state via `await page.update_async()`.
2. **Mobile Flet Host (`flutter_serious_python/example/flet_example/lib/main.dart`)**: `main()` detects `fletPlatform` (`"iOS"` or `"Android"` via `defaultTargetPlatform`), unpacks the bundled application archive with `extractAssetZip`, sets `Directory.current = appDir`, calls `SeriousPython.runProgram` on the extracted `main.pyc` (compiled from `flutter_serious_python/example/flet_example/app/src/main.py`), and boots the Flet Flutter renderer.
3. **Mobile Flask REPL Host (`flutter_serious_python/example/flask_example/lib/main.dart` and `flutter_serious_python/example/flask_example/app/src/main.py`)**: `main()` invokes `startPython()` (`SeriousPython.run` with `environmentVariables: {"a": "1", "b": "2"}`) and `runApp(const MyApp())`. `_MyAppState.initState` creates a `TextEditingController` and invokes `getServiceResult()`, polling `GET http://localhost:8000/` every `200` ms until Flask responds; user snippets POST to `http://localhost:8000/python`.
4. **Packaging CLI (`flutter_serious_python/bin/main.dart`)**: `main(List<String> arguments)` constructs `CommandRunner("dart run serious_python:main", ...)` with `PackageCommand()` (`flutter_serious_python/bin/package_command.dart`) and runs `await runner.run(arguments)`.

```text
Flutter Host (main)
  -> SeriousPython.run(assetPath, appFileName, modulePaths, environmentVariables, sync)
       -> extractAssetZip / extractAsset (flutter_serious_python/lib/src/utils.dart)
       -> SeriousPython.runProgram(appPath, ...)
            -> SeriousPythonPlatform.instance.run(...)
                 |-- [iOS]     SeriousPythonIOS -> MethodChannel("runPython")
                 |               -> SeriousPythonPlugin.swift -> static Python 3.10.10
                 |-- [Android] SeriousPythonAndroid
                                 -> MethodChannel("setEnvironmentVariable" | "getNativeLibraryDir")
                                 -> AndroidPlugin.java (Os.setenv, ApplicationInfo.nativeLibraryDir)
                                 -> extractFileZip(libpythonbundle.so)
                                 -> Isolate.spawn(runPythonProgram) -> CPython FFI (gen.dart)
                                      -> executes Python entry script (Main.app or Flask app)
```

## 5. Core Data Models, Schemas, and State

### Flet Application Controller State (`main.py`)

`Main` maintains mutable per-session UI state tied to a single `flet.Page`:

| Field | Type | Purpose and Invariant |
| :--- | :--- | :--- |
| `page` | `flet.Page` | Active Flet page; `views` holds the root view plus any pushed `EditTaskPage` view |
| `controls_to_fill_bound` | `list[SubPage]` | Registered full-viewport subpages resized on every `on_page_resize` event |
| `appBar` | `flet.AppBar` | Persistent `"Home"` top bar restored when returning from `EditTaskPage` |
| `floating_btn` | `flet.FloatingActionButton` | Black circular `"+"` button restored alongside `appBar` |
| `main_stack` | `flet.Stack` | Z-ordered container layering `bg_anim` underneath `home_page` inside `flet.SafeArea` |
| `home_page` | `HomePage` | Primary task list subpage bound to `check_animation` and `main_class=self` |
| `bg_anim` | `AnimationsBg` | Full-viewport background animation layer initialized with `emoji="✅"` |

### Task Domain Model and UI Component Contracts

Based on `main.py` (`open_edit_task_page_by_name(name: str)`) and the modular split across `pages/home_page.py`, `pages/edit_task_page.py`, `ui_prefabs/subpage.py`, `ui_prefabs/bg_animations.py`, `ui_prefabs/task_widget.py`, `ui_prefabs/subtask_widget.py`, `tools/create_task_file.py`, `tools/edit_task.py`, `tools/get_subtasks.py`, and `utils/get_user_tasks.py`, tasks are uniquely identified by `task_name` and persisted as local task files with nested subtasks. Reimplementations should enforce the following component interfaces and file schema:

```python
class SubPage(flet.UserControl):  # ui_prefabs/subpage.py contract
    width: float | None
    height: float | None
    def prepare(self, main_stack: flet.Stack, back_function: Callable[[], None]) -> None: ...
    async def update_async(self) -> None: ...

class AnimationsBg(SubPage):  # ui_prefabs/bg_animations.py contract
    def __init__(self, emoji: str) -> None: ...
    async def reSetup(self, emoji: str) -> None: ...
    async def start_animation(self) -> None: ...

class HomePage(SubPage):  # pages/home_page.py contract
    def __init__(self, check_animation_function: Callable, main_class: "Main") -> None: ...

class EditTaskPage(flet.UserControl):  # pages/edit_task_page.py contract
    get_back_appbar_and_floatingbtn: Callable[[Any], Awaitable[None]]
    def __init__(self, page: flet.Page, task_name: str) -> None: ...
    async def fill_field_animation(self) -> None: ...
```

Recommended deterministic JSON task-file schema (one UTF-8 JSON file per task keyed by sanitized `task_name`, consumed by `tools/create_task_file.py`, `tools/edit_task.py`, `tools/get_subtasks.py`, and `utils/get_user_tasks.py`):

```json
{
  "name": "string (unique task_name, non-empty)",
  "description": "string",
  "completed": false,
  "created_at": "ISO-8601 UTC timestamp",
  "subtasks": [
    { "id": "string", "title": "string", "completed": false }
  ]
}
```

### Serious Python Runtime and FFI Data Structures

- **Platform Singleton (`SeriousPythonPlatform`)**: Holds static `_instance` verified against private `_token` via `PlatformInterface.verifyToken(instance, _token)` (`flutter_serious_python/lib/src/serious_python_platform_interface.dart`).
- **iOS MethodChannel Payload (`SeriousPythonIOS.run`)**: `Map<String, dynamic>` containing keys `appPath` (`String`), `modulePaths` (`List<String>?`), `environmentVariables` (`Map<String, String>?`), and `sync` (`bool?`).
- **Android Isolate Arguments (`runPythonProgram`)**: Ordered 4-element `List<Object>`: `[0] SendPort`, `[1] String pythonLibPath`, `[2] String pythonProgramPath`, `[3] List<String> modulePaths`.
- **CPython FFI Bindings (`CPython` in `flutter_serious_python/lib/src/android/gen.dart`)**: Generated by `ffigen` using Dart 3 `final class` declarations extending `ffi.Struct`, `ffi.Opaque`, and `ffi.Union`, exposing CPython types (`PyObject`, `PyTypeObject`, `_typeobject`, `PyType_Spec`, `PyMemAllocatorEx`, `_PyUnicodeWriter`, `Py_UCS4`, `Py_ssize_t`) and C-API symbols (`PyMem_*`, `PyType_*`, `PyObject_*`, `Py_Is`).
- **Flask REPL Execution State (`PythonRunner` in `flutter_serious_python/example/flask_example/app/src/main.py`)**: Holds private `__globals` and `__locals` dictionaries preserved across sequential `run(code)` calls so variables defined in one request persist into subsequent requests.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Dart Public API (`flutter_serious_python/lib/serious_python.dart` and `flutter_serious_python/lib/src/utils.dart`)

| Symbol | Signature | Behavior and Return Value |
| :--- | :--- | :--- |
| `SeriousPython.getPlatformVersion` | `static Future<String?> getPlatformVersion()` | Queries host OS version string via active platform implementation |
| `SeriousPython.run` | `static Future<String?> run(String assetPath, {String? appFileName, List<String>? modulePaths, Map<String, String>? environmentVariables, bool? sync})` | Unpacks `.zip` asset (or copies single asset file), resolves entry file (`appFileName`, `main.pyc`, or `main.py`), and calls `runProgram` |
| `SeriousPython.runProgram` | `static Future<String?> runProgram(String appPath, {List<String>? modulePaths, Map<String, String>? environmentVariables, bool? sync})` | Executes an already-unpacked Python script or bytecode file on the target platform |
| `extractAssetOrFile` | `Future<String> extractAssetOrFile(String path, {bool isAsset = true, String? targetPath})` | Extracts a ZIP from Flutter `rootBundle` or filesystem into app documents directory; returns destination directory path |
| `extractAssetZip` | `Future<String> extractAssetZip(String assetPath, {String? targetPath})` | Wrapper calling `extractAssetOrFile(assetPath, targetPath: targetPath)` |
| `extractFileZip` | `Future<String> extractFileZip(String filePath, {String? targetPath})` | Wrapper calling `extractAssetOrFile(filePath, isAsset: false, targetPath: targetPath)` |
| `extractAsset` | `Future<String> extractAsset(String assetPath)` | Copies a single non-ZIP asset from `rootBundle` into app documents directory; returns destination file path |

### Platform MethodChannel Protocol

| Method Name | Platform | Arguments | Return Value and Side Effect |
| :--- | :--- | :--- | :--- |
| `getPlatformVersion` | Android, iOS | None | Returns OS string (Android returns `"Android " + android.os.Build.VERSION.RELEASE`) |
| `getNativeLibraryDir` | Android | None | Returns `contextWrapper.getApplicationInfo().nativeLibraryDir` (`AndroidPlugin.java`) |
| `setEnvironmentVariable` | Android | `{'name': String, 'value': String}` | Sets native process env var via `android.system.Os.setenv` |
| `runPython` | iOS | `{'appPath': String, 'modulePaths': List<String>?, 'environmentVariables': Map<String, String>?, 'sync': bool?}` | Dispatches embedded CPython execution to `SeriousPythonPlugin.swift` |

### Native C FFI Library (`flutter_serious_python/src/serious_python.c`, `flutter_serious_python/src/serious_python.h`)

| Exported C Symbol | Signature | Behavior |
| :--- | :--- | :--- |
| `sum` | `FFI_PLUGIN_EXPORT intptr_t sum(intptr_t a, intptr_t b)` | Immediately returns `a + b` |
| `sum_long_running` | `FFI_PLUGIN_EXPORT intptr_t sum_long_running(intptr_t a, intptr_t b)` | Blocks 5 seconds (`Sleep(5000)` on `_WIN32`, `usleep(5000 * 1000)` otherwise) then returns `a + b` |

### Packaging CLI (`flutter_serious_python/bin/main.dart`, `flutter_serious_python/bin/package_command.dart`)

| Command Form | Arguments and Options | Output and Exit Codes |
| :--- | :--- | :--- |
| `dart run serious_python:main package [--asset ASSET_ZIP] SOURCE_DIR` | Positional `SOURCE_DIR` (relative or absolute); optional `--asset` output archive path (defaults to `app.zip` inside the Flutter app assets directory) | Produces ZIP archive containing Python app and installed `__pypackages__`. Exits `0` on success; prints `"Error: Source directory is not provided."` plus `usage` and exits `1` when `SOURCE_DIR` is missing |

### Example HTTP API (`flutter_serious_python/example/flask_example/app/src/main.py`)

| Method and Endpoint | Handler | Request Format | Response Format |
| :--- | :--- | :--- | :--- |
| `GET http://localhost:8000/` | `hello_world` | None | `200 OK` plain text: `'Enter Python code and tap "Run".'` |
| `POST http://localhost:8000/python` | `run_python` | JSON `{"command": "<python source>"}` | `200 OK` plain text containing captured stdout from `PythonRunner.run`, or `str(e)` if execution raises an `Exception` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Flet SubPage Layering, Resize Synchronization, and View Transitions (`main.py`)

- **SubPage Mounting (`Main.open_subpage`)**: Constructs closure `go_back_function()` which removes `the_element` from `self.main_stack.controls` and schedules `asyncio.create_task(self.main_stack.update_async())`. Calls `subpage.prepare(main_stack=self.main_stack, back_function=go_back_function)`, wraps `subpage` in `the_element = flet.Row([subpage], alignment=flet.MainAxisAlignment.CENTER)`, appends `the_element` to `self.main_stack.controls`, awaits `self.main_stack.update_async()`, and registers `subpage` in `self.controls_to_fill_bound`.
- **Responsive Viewport Sizing (`Main.on_page_resize`)**: Iterates every control in `self.controls_to_fill_bound`, assigns `cont.width = self.page.width` and `cont.height = self.page.height - 90` (accounting for the `AppBar` and vertical chrome), and awaits `cont.update_async()`.
- **Task Editing Navigation (`Main.open_edit_task_page_by_name`)**: Defines async callback `get_back_appbar_and_floatingbtn(e)` that restores `self.page.appbar = self.appBar` and `self.page.floating_action_button = self.floating_btn` and awaits `self.page.update_async()`. Instantiates `EditTaskPage(page=self.page, task_name=name)`, binds the restore callback, appends a centered zero-padding `flet.View(controls=[editing_page])` to `self.page.views`, awaits `self.page.update_async()`, and then triggers `await editing_page.fill_field_animation()`.
- **Completion Animation (`Main.check_animation`)**: Resets the emoji animation layer via `await self.bg_anim.reSetup("✅")` and runs `await self.bg_anim.start_animation()`. Because `bg_anim` is added to `main_stack` before `home_page`, it renders behind the task list without obstructing touch targets.

### 2. Asset Extraction and Entry-Point Resolution (`flutter_serious_python/lib/serious_python.dart`, `flutter_serious_python/lib/src/utils.dart`)

```dart
Future<String?> run(String assetPath, {String? appFileName, List<String>? modulePaths,
    Map<String, String>? environmentVariables, bool? sync}) async {
  String appPath;
  if (path.extension(assetPath) == ".zip") {
    final appDir = await extractAssetZip(assetPath);
    if (appFileName != null) {
      appPath = path.join(appDir, appFileName);
    } else if (await File(path.join(appDir, "main.pyc")).exists()) {
      appPath = path.join(appDir, "main.pyc");
    } else if (await File(path.join(appDir, "main.py")).exists()) {
      appPath = path.join(appDir, "main.py");
    } else {
      throw StateError("Entry point main.pyc or main.py not found in $appDir");
    }
  } else {
    appPath = await extractAsset(assetPath);
  }
  return runProgram(appPath, modulePaths: modulePaths,
      environmentVariables: environmentVariables, sync: sync);
}
```

Inside `extractAssetOrFile`:
1. Call `WidgetsFlutterBinding.ensureInitialized()` and locate `documentsDir = await getApplicationDocumentsDirectory()`.
2. Compute `destDir` under `documentsDir` using `targetPath` or the parent folder of `path`.
3. If `destDir` already exists: when `kDebugMode` is true, recursively delete `destDir` so code edits are always refreshed; otherwise log `"Application archive already unpacked."` and return `destDir.path` without re-extracting.
4. Load raw bytes from `rootBundle.load(path)` (`isAsset == true`) or `File(path).readAsBytes()` (`isAsset == false`), decode via `package:archive`, write all extracted files to `destDir`, and return `destDir.path`.

### 3. Android Embedded CPython Execution (`flutter_serious_python/lib/src/android/serious_python_android.dart`)

1. **Environment Propagation**: For each `(key, value)` in `environmentVariables`, invoke `methodChannel.invokeMethod<String>('setEnvironmentVariable', {'name': key, 'value': value})` so `AndroidPlugin.onMethodCall` updates native POSIX environment variables via `Os.setenv`.
2. **Stdlib Bundle Unpacking**: Query `nativeLibraryDir` via `getNativeLibraryDir`, locate the ABI-specific `libpythonbundle.so` (which CI packages as a ZIP containing the Python 3.10 standard library), and unpack it with `extractFileZip`.
3. **Isolate Concurrency**: To keep the Flutter UI thread non-blocking, spawn a Dart `Isolate` executing `runPythonProgram([sendPort, pythonLibPath, pythonProgramPath, modulePaths])` when `sync` is false or null; run directly on the caller when `sync == true`.
4. **FFI Execution (`runPythonProgram`)**: Derive `programDirPath = p.dirname(pythonProgramPath)` and `programModuleName = p.basenameWithoutExtension(pythonProgramPath)`, inspect files via `getDirFiles(programDirPath)`, dynamically load `libpython3.10.so` through `CPython` (`flutter_serious_python/lib/src/android/cpython.dart`), configure `sys.path` to include `programDirPath`, the local `__pypackages__` folder, unpacked stdlib, and any caller `modulePaths`, initialize CPython, execute the `.py` or `.pyc` program, finalize CPython, and notify `sendPort`.

### 4. iOS Embedded CPython Execution and Pod Preparation (`flutter_serious_python/lib/src/ios/serious_python_ios.dart`, `flutter_serious_python/ios/serious_python.podspec`)

- **Runtime Dispatch**: `SeriousPythonIOS.run` forwards `{appPath, modulePaths, environmentVariables, sync}` over `methodChannel.invokeMethod<String>('runPython', arguments)` to `SeriousPythonPlugin` (`flutter_serious_python/ios/Classes/SeriousPythonPlugin.swift`), which configures process environment variables, Python home and module search paths (`__pypackages__` plus `modulePaths`), and runs the script on a background thread unless `sync == true`.
- **Build-Time Pod Preparation**: `flutter_serious_python/ios/serious_python.podspec` runs `prepare_command` during `pod install`: resolves a prebuilt iOS Python distribution (via `SERIOUS_PYTHON_DIST` symlink or downloading `python-ios-dist-v0.2.3.tar.gz` from GitHub Releases), populates `Python.xcframework` from `flutter_serious_python/ios/pod_templates/Python.xcframework/Info.plist`, `libpython3.a`, and Python 3.10 headers, compiles the standard library (`python310.zip`) and bundled packages using `hostpython3 -m compileall -b`, strips `.py`, `.so`, and `.typed` files, and registers the compiled archives as CocoaPods resources.

### 5. Python App Packaging Pipeline (`flutter_serious_python/bin/package_command.dart`)

1. Validate that `argResults.rest` contains at least one source directory path; fail fast with exit code `1` otherwise.
2. Create a temporary staging directory and recursively copy source files with `copyDirectory`.
3. Inspect the source root for `requirements.txt` or a Python TOML project manifest; for TOML files, recursively extract dependency lists via `findTomlDependencies`.
4. Invoke the host Python interpreter (`runPython` delegating to `runExec`) to install pure-Python dependencies into `__pypackages__` inside the staging root.
5. Remove redundant metadata and unneeded files inside `__pypackages__` via `cleanupPyPackages`.
6. Archive the staged directory into the target Flutter asset ZIP using `package:archive` and clean up `tempDir` in a `finally` block.

### 6. Flask REPL Execution and Client Polling (`flutter_serious_python/example/flask_example/app/src/main.py`, `flutter_serious_python/example/flask_example/lib/main.dart`)

- `PythonRunner.run(code)` captures stdout by wrapping `exec(code, self.__globals, self.__locals)` inside `with redirect_stdout(StringIO()):` and returning `f.getvalue()`.
- `_MyAppState.getServiceResult` executes an infinite retry loop calling `http.get(Uri.parse("http://localhost:8000"))`; on connection failure while Python is still booting, it catches the error and sleeps `Duration(milliseconds: 200)` before retrying. Once a response arrives, it updates `_result` via `setState` and replaces the `CircularProgressIndicator` with text output.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Name | Scope | Default or Source | Purpose |
| :--- | :--- | :--- | :--- |
| `SERIOUS_PYTHON_DIST` | iOS CocoaPods (`flutter_serious_python/ios/serious_python.podspec`) | Unset (downloads GitHub release tarball) | Symlinks a locally built iOS Python distribution instead of downloading from GitHub |
| `environmentVariables` | Runtime parameter (`SeriousPython.run`, `SeriousPython.runProgram`) | `null` | Key and value map injected into the embedded Python process environment |
| `modulePaths` | Runtime parameter (`SeriousPython.run`, `SeriousPython.runProgram`) | `null` | Additional absolute directories appended to Python module lookup alongside `__pypackages__` |
| `sync` | Runtime parameter (`SeriousPython.run`, `SeriousPython.runProgram`) | `false` (background execution) | Runs Python synchronously when `true`; caller must keep work brief or run in a Dart Isolate |
| `PYTHON_STACK`, `FLUTTER_MACOS_URL` | CI (`flutter_serious_python/.appveyor.yml`) | `python 3.10`, Flutter `3.10.5` | CI toolchain versions for building distributions and publishing |
| `GITHUB_TOKEN`, `PUB_DEV_TOKEN` | CI secrets (`flutter_serious_python/.appveyor.yml`) | Encrypted CI env vars | Publishes release binaries to GitHub Releases and package builds to `pub.dev` |
| `ANDROID_SDK_ROOT`, `NDK_VERSION`, `SDK_VERSION` | CI (`flutter_serious_python/.appveyor.yml`) | `25.2.9519653`, `android-33` | Android SDK and NDK paths for `python-for-android` compilation |

### Error Taxonomy and Edge Cases

- **Unsupported Platform Dispatch**: `SeriousPythonPlatform.instance` throws `UnimplementedError` when `defaultTargetPlatform` is neither `TargetPlatform.iOS` nor `TargetPlatform.android`.
- **Missing CLI Argument**: `PackageCommand.run` checks `argResults!.rest.isEmpty`, writes an error and usage banner to stdout, and terminates with exit code `1`.
- **Release Archive Caching vs Debug Refresh**: `extractAssetOrFile` only deletes and re-extracts an existing destination directory when `kDebugMode` is true. In release mode, updated archives must either target a versioned `targetPath` or clear the cached directory during app upgrades to avoid running stale Python code.
- **Uncompiled Entry Point Fallback**: `SeriousPython.run` prefers `main.pyc` over `main.py` when `appFileName` is omitted; packaging pipelines that compile bytecode must ensure stale `.py` and `.pyc` files do not conflict.
- **Viewport Height Underflow (`main.py`)**: `Main.on_page_resize` sets `cont.height = self.page.height - 90`. Reimplementations should clamp height with `max(0, page.height - 90)` to prevent negative control dimensions on compact windows.
- **REPL Exception Containment**: `run_python` (`flutter_serious_python/example/flask_example/app/src/main.py`) catches every `Exception` and returns `str(e)` as response text so user syntax or runtime errors never crash the embedded Flask process.
- **Mobile ABI and Linker Constraints**: `flutter_serious_python/android/build.gradle` restricts Android NDK builds to `arm64-v8a`, `armeabi-v7a`, and `x86_64`. `flutter_serious_python/ios/serious_python.podspec` excludes `arm64` for `iphonesimulator*` and enforces `-ObjC -all_load -lc++` so static CPython symbols remain linked.
- **Long-Running Background Programs**: Because embedded Python threads exit when the script returns, background services must block via a server loop (such as Flask) or a synchronization primitive (`threading.Event`).

### Packaging and Continuous Deployment

`flutter_serious_python/.appveyor.yml` defines a 3-job release pipeline:
1. **Build Python for iOS** (`macos-monterey`): Installs `kivy-ios` plus Homebrew `autoconf`, `automake`, `libtool`, and `pkg-config`, runs `toolchain build python3`, archives `python-ios-dist-v<version>.tar.gz`, and uploads to GitHub Releases on tags.
2. **Build Python for Android** (`Ubuntu2004`): Installs Android NDK `25.2.9519653`, `android-33`, `python-for-android`, and `cython`, builds `python3` across `arm64-v8a`, `armeabi-v7a`, and `x86_64`, zips each ABI bundle as `libpythonbundle.so`, archives `python-android-dist-v<version>.zip`, and deploys to GitHub Releases on tags.
3. **Publish to `pub.dev`** (`Ubuntu2004`, dependent on both build jobs): Runs `dart pub publish --force` on tags using base64-decoded `PUB_DEV_TOKEN`, or `dart pub publish --dry-run` on non-pull-request branch builds.

Note that `flutter_serious_python/README.md` omits manual custom iOS build instructions; the authoritative build steps are captured in `flutter_serious_python/.appveyor.yml` and `flutter_serious_python/ios/serious_python.podspec`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Install fast_tasks Python dependencies and run standalone Flet desktop app
pip install -r requirements.txt
python3 main.py

# 2. Package a Python app into a Flutter ZIP asset (run from a Flutter app root)
dart run serious_python:main package SOURCE_DIR --asset ASSET_ZIP

# 3. Run Flutter plugin unit and MethodChannel tests (from serious_python root)
flutter pub get
flutter test

# 4. Regenerate Android CPython dart:ffi bindings from python_ffigen.yaml
dart run ffigen --config python_ffigen.yaml
```

Ensure `flutter_serious_python/analysis_options.yaml` excludes `flutter_serious_python/lib/src/android/gen.dart` from lint analysis, and configure `platform :ios, '12.0'` in `flutter_serious_python/example/flet_example/ios/Podfile` or `flutter_serious_python/example/flask_example/ios/Podfile` when building iOS hosts.

### Ordered Reimplementation Steps

1. **Task Storage Layer**: Implement local JSON task-file CRUD utilities in `tools/create_task_file.py`, `tools/edit_task.py`, `tools/get_subtasks.py`, and `utils/get_user_tasks.py`, keyed by unique `task_name` with subtask arrays and completion flags.
2. **Flet UI Prefabs**: Implement `SubPage` (`ui_prefabs/subpage.py`) with `prepare(main_stack, back_function)`, `AnimationsBg` (`ui_prefabs/bg_animations.py`) with async `reSetup` and `start_animation`, and task card widgets (`ui_prefabs/task_widget.py`, `ui_prefabs/subtask_widget.py`).
3. **Flet Pages and Root Controller**: Implement `HomePage` (`pages/home_page.py`), `EditTaskPage` (`pages/edit_task_page.py`) with `fill_field_animation` and `get_back_appbar_and_floatingbtn`, and `Main` (`main.py`) wiring stack layering, resize synchronization, and view routing.
4. **Flutter Plugin Core**: Implement `SeriousPythonPlatform` (`flutter_serious_python/lib/src/serious_python_platform_interface.dart`), ZIP extraction helpers (`flutter_serious_python/lib/src/utils.dart`), and the `SeriousPython` facade (`flutter_serious_python/lib/serious_python.dart`).
5. **Android Native and FFI Runtime**: Implement `AndroidPlugin` (`flutter_serious_python/android/src/main/java/com/flet/serious_python/AndroidPlugin.java`), Gradle distribution download hooks (`flutter_serious_python/android/build.gradle`), CMake shared library scaffold (`flutter_serious_python/src/CMakeLists.txt`, `flutter_serious_python/src/serious_python.c`, `flutter_serious_python/src/serious_python.h`), `CPython` FFI bindings (`flutter_serious_python/lib/src/android/cpython.dart`, `flutter_serious_python/lib/src/android/gen.dart`), and `SeriousPythonAndroid` (`flutter_serious_python/lib/src/android/serious_python_android.dart`).
6. **iOS Native Runtime**: Implement `SeriousPythonIOS` (`flutter_serious_python/lib/src/ios/serious_python_ios.dart`), `SeriousPythonPlugin` (`flutter_serious_python/ios/Classes/SeriousPythonPlugin.swift`), and CocoaPods XCFramework assembly (`flutter_serious_python/ios/serious_python.podspec`, `flutter_serious_python/ios/pod_templates/Python.xcframework/Info.plist`).
7. **Packaging CLI and Verification**: Implement `PackageCommand` (`flutter_serious_python/bin/package_command.dart`) and `flutter_serious_python/bin/main.dart`; validate with `flutter_serious_python/test/serious_python_test.dart`, `flutter_serious_python/test/serious_python_method_channel_test.dart`, and both mobile example hosts (`flutter_serious_python/example/flet_example/lib/main.dart`, `flutter_serious_python/example/flask_example/lib/main.dart`).

### Grounded Source Provenance

- **Root `fast_tasks` files**: `README.md`, `LICENSE`, `requirements.txt`, `main.py`, `t.py`, `pages/home_page.py`, `pages/edit_task_page.py`, `tools/create_task_file.py`, `tools/edit_task.py`, `tools/get_subtasks.py`, `ui_prefabs/bg_animations.py`, `ui_prefabs/subpage.py`, `ui_prefabs/subtask_widget.py`, `ui_prefabs/task_widget.py`, `utils/get_user_tasks.py`, `.idea/modules.xml`, `.idea/vcs.xml`, `.idea/inspectionProfiles/Project_Default.xml`.
- **Vendored `serious_python` files**: `flutter_serious_python/README.md`, `flutter_serious_python/LICENSE`, `flutter_serious_python/pubspec.yaml`, `flutter_serious_python/.appveyor.yml`, `flutter_serious_python/analysis_options.yaml`, `flutter_serious_python/python_ffigen.yaml`, `flutter_serious_python/bin/main.dart`, `flutter_serious_python/bin/package_command.dart`, `flutter_serious_python/lib/serious_python.dart`, `flutter_serious_python/lib/src/serious_python_platform_interface.dart`, `flutter_serious_python/lib/src/utils.dart`, `flutter_serious_python/lib/src/android/cpython.dart`, `flutter_serious_python/lib/src/android/gen.dart`, `flutter_serious_python/lib/src/android/serious_python_android.dart`, `flutter_serious_python/lib/src/ios/serious_python_ios.dart`, `flutter_serious_python/android/build.gradle`, `flutter_serious_python/android/settings.gradle`, `flutter_serious_python/android/src/main/AndroidManifest.xml`, `flutter_serious_python/android/src/main/java/com/flet/serious_python/AndroidPlugin.java`, `flutter_serious_python/ios/serious_python.podspec`, `flutter_serious_python/ios/Classes/SeriousPythonPlugin.swift`, `flutter_serious_python/ios/pod_templates/Python.xcframework/Info.plist`, `flutter_serious_python/src/CMakeLists.txt`, `flutter_serious_python/src/serious_python.c`, `flutter_serious_python/src/serious_python.h`, `flutter_serious_python/test/serious_python_test.dart`, `flutter_serious_python/test/serious_python_method_channel_test.dart`.
- **Example host files**: `flutter_serious_python/example/README.md`, `flutter_serious_python/example/flask_example/pubspec.yaml`, `flutter_serious_python/example/flask_example/lib/main.dart`, `flutter_serious_python/example/flask_example/app/src/main.py`, `flutter_serious_python/example/flask_example/app/src/requirements.txt`, `flutter_serious_python/example/flask_example/ios/Podfile`, `flutter_serious_python/example/flask_example/android/app/src/main/kotlin/com/example/flask_example/MainActivity.kt`, `flutter_serious_python/example/flet_example/pubspec.yaml`, `flutter_serious_python/example/flet_example/lib/main.dart`, `flutter_serious_python/example/flet_example/app/src/main.py`, `flutter_serious_python/example/flet_example/app/src/requirements.txt`, `flutter_serious_python/example/flet_example/ios/Podfile`, `flutter_serious_python/example/flet_example/android/app/src/main/kotlin/com/example/flet_example/MainActivity.kt`.
- **Inspected symbols**: `Main`, `Main.__init__`, `Main.app`, `Main.open_subpage`, `Main.on_page_resize`, `Main.open_edit_task_page_by_name`, `Main.check_animation`, `main`, `SeriousPython`, `SeriousPython.getPlatformVersion`, `SeriousPython.run`, `SeriousPython.runProgram`, `SeriousPythonPlatform`, `SeriousPythonPlatform.instance`, `SeriousPythonPlatform.getPlatformVersion`, `SeriousPythonPlatform.run`, `extractAssetOrFile`, `extractAssetZip`, `extractFileZip`, `extractAsset`, `SeriousPythonAndroid`, `SeriousPythonAndroid.getPlatformVersion`, `SeriousPythonAndroid.run`, `runPythonProgram`, `getDirFiles`, `SeriousPythonIOS`, `SeriousPythonIOS.getPlatformVersion`, `SeriousPythonIOS.run`, `CPython`, `AndroidPlugin`, `AndroidPlugin.onAttachedToEngine`, `AndroidPlugin.onMethodCall`, `AndroidPlugin.onDetachedFromEngine`, `PackageCommand`, `PackageCommand.run`, `PackageCommand.findTomlDependencies`, `PackageCommand.copyDirectory`, `PackageCommand.cleanupPyPackages`, `PackageCommand.runExec`, `PackageCommand.runPython`, `sum`, `sum_long_running`, `startPython`, `MyApp`, `_MyAppState`, `_MyAppState.initState`, `_MyAppState.dispose`, `_MyAppState.getServiceResult`, `_MyAppState.build`, `PythonRunner`, `PythonRunner.run`, `hello_world`, `run_python`, `MainActivity`.