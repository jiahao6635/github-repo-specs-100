# zpfate/Lesson-Objc — Reimplementation Specification

- **Rank**: 14
- **Repository**: `zpfate/Lesson-Objc`
- **URL**: https://github.com/zpfate/Lesson-Objc
- **Commit / Snapshot**: `e8075cf9c1012ae98bfe1e59a82a5e6f3eb0f69f` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`zpfate/Lesson-Objc` (titled `BlogDemo-iOS` in `README.md` and `.idea/BlogDemo-iOS.iml`) is a multi-project Apple-platform educational and architectural reference monorepo (~9.75 MB across 1,964 total files under the MIT license in `LICENSE`). It aggregates standalone iOS and macOS demonstration projects covering Objective-C runtime internals, reactive event-bus architecture, main-thread performance profiling, URL routing, Flutter embedding, modularization, and algorithms.

**Core Capabilities:**
- **Reactive Event Bus (`QTEventBus`)**: Thread-safe, type- and subtype-indexed publish-subscribe messaging with `NSNotificationCenter` bridging, JSON payload events, GCD queue routing, and automatic associated-object disposal (`QTDisposeBag`).
- **iOS APM and Lag Profiling (`DecoupleDemo`)**: Sub-thread main-thread stall monitoring (`SMLagMonitor`), Mach thread CPU inspection (`SMCPUMonitor`), safe Mach call-stack unwinding (`SMCallStack`), Objective-C method call tracing (`SMCallTrace`), and paginated SQLite-backed trace inspection (`SMClsCallViewController`).
- **Runtime, Routing, Caching, and Algorithms**: macOS URL router and `isa` memory-layout dispatch (`AppDemo`), ARC block-capture and Clang C++ ABI lowering (`BlockDemo`), multi-tier cache scaffolding (`CacheDemo`), and Swift merge sort (`Sort`).
- **Ecosystem Integration Harnesses**: Standalone CocoaPods projects exercising `ReactiveObjC`, `CTMediator`, `MGJRouter`, Flutter Add-to-App, sockets, WebView, YYKit, KVO, atomic properties, draggable collections, and Appium.

**Scope and Non-Goals:**
- The repository is a portfolio of independent Xcode targets rather than a unified shipping application or single installable library.
- No remote backend service, cloud infrastructure, or network API server is implemented; persistence is limited to local SQLite (`FMDB`) inside `DecoupleDemo`.

## 2. Tech Stack, Runtime, and Dependencies

The snapshot spans **505 Objective-C**, **480 C**, **11 Swift**, **1 C++** (~4.33 MB Clang-rewritten ABI unit), **1 Bash**, and **1 HTML** source file across iOS (CocoaPods minimums from iOS 7.0 to iOS 9.0, plus iOS 13+ `UIScene` delegates) and macOS (Cocoa GUI and Foundation CLI targets).

**System Frameworks and Low-Level Primitives:**
- Apple frameworks: Foundation, UIKit, Cocoa, CoreFoundation, Objective-C Runtime (`objc_getAssociatedObject`, `objc_setAssociatedObject`), and Grand Central Dispatch (`dispatch_queue_t`).
- Darwin and POSIX primitives: `pthread_mutex_t`, `os_unfair_lock`, Mach kernel APIs (`mach_task_self`, `task_threads`, `thread_info`, `THREAD_BASIC_INFO`), and dynamic linker symbolication (`Dl_info`).

**Dependency Manifests (`Podfile` and `Podspec`):**

| Manifest Path | Platform & Mode | Declared Pods & Integrations |
| :--- | :--- | :--- |
| `DecoupleDemo-master/Podfile` | iOS `7.0`, `use_frameworks!` | `Masonry`, `MJRefresh`, `FMDB`, `ReactiveCocoa` (`~>2.3`), `Reveal-iOS-SDK` (`Debug` only) |
| `Lesson_ReactiveObjc/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `ReactiveObjC` |
| `RACDemo/Podfile` | iOS `9.0`, `use_frameworks!` | `ReactiveObjC` |
| `MVCDemo/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `TFKit`, `ReactiveObjC` (`Masonary` commented out) |
| `MediatorDemo/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `CTMediator` |
| `FlutterDemo/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `install_all_flutter_pods` from relative sibling Flutter module (`flutter_application_path`) |
| `NativeFlutterDemo/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `install_all_flutter_pods` from relative sibling Flutter module (`flutter_application_path`) |
| `FlutterBLEDemo/Podfile` | iOS `9.0` (commented), `use_frameworks!` | `install_all_flutter_pods` from local external Flutter module (`flutter_application_path`) |
| `Modularization/CTMediator-master/CTMediator.podspec` | CocoaPods spec | Library packaging metadata alongside `Modularization/CTMediator-master/Podfile` |
| `breadtrip-ReactiveCocoa-MVVM--master/Podfile`, `Socket/ClientDemo/Podfile`, `Socket/ServerDemo/Podfile`, `Socket/SocketDemo/Podfile`, `WebViewDemo/Podfile`, `YYKitDemo/Podfile` | CocoaPods targets | Subproject dependency manifests for HeartTrip, Socket, WebView, and YYKit demos |

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured as a flat monorepo of independent Xcode projects (`project.pbxproj`) and CocoaPods workspaces (`contents.xcworkspacedata`) indexed by root JetBrains IDE descriptors (`.idea/modules.xml`, `.idea/BlogDemo-iOS.iml`, `.idea/vcs.xml`, `.idea/runConfigurations.xml`, `.idea/workspace.xml`) and root metadata (`README.md`, `LICENSE`, `.gitignore`).

| Subsystem | Inspected Paths | Architectural Responsibility |
| :--- | :--- | :--- |
| **QTEventBus Core** | `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTEventBus.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTEventBusCollection.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTDisposeBag.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTJsonEvent.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSObject+QTEventBus.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSObject+QTEventBus_Private.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSNotification+QTEvent.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSString+QTEevnt.m` | Thread-safe reactive event bus, O(1) indexed doubly linked list store, `NSNotification` and `NSString` adapters, JSON event container, and `NSObject` lifecycle auto-disposal. |
| **DecoupleDemo APM** | `DecoupleDemo-master/DecoupleDemo/AppDelegate.m`, `DecoupleDemo-master/DecoupleDemo/SMCPUMonitor.m`, `DecoupleDemo-master/DecoupleDemo/SMCallStack.m`, `DecoupleDemo-master/DecoupleDemo/SMCallTrace.m`, `DecoupleDemo-master/DecoupleDemo/SMCallTraceTimeCostModel.m`, `DecoupleDemo-master/DecoupleDemo/SMClsCallCell.m`, `DecoupleDemo-master/DecoupleDemo/SMClsCallViewController.m`, `DecoupleDemo-master/DecoupleDemoTests/DecoupleDemoTests.m`, `DecoupleDemo-master/DecoupleDemoUITests/DecoupleDemoUITests.m`, `DecoupleDemo-master/DecoupleDemo.xcodeproj/project.pbxproj`, `DecoupleDemo-master/README.md`, `DecoupleDemo-master/LICENSE`, `DecoupleDemo-master/.gitignore` | Decoupled `UITableView` demo paired with main-thread lag monitoring, Mach CPU and stack sampling, Objective-C method call tracing, and `SMLagDB`-backed trace inspection UI. |
| **AppDemo (macOS)** | `AppDemo/AppDemo/main.m`, `AppDemo/AppDemo/AppDelegate.m`, `AppDemo/AppDemo/EBRouter.m`, `AppDemo/AppDemo/Person.m`, `AppDemo/AppDemo/ViewController.m`, `AppDemo/AppDemo.xcodeproj/project.pbxproj` | Cocoa macOS demo combining URL string routing (`EBRouter`) with a stack-allocated fake `isa` pointer message-dispatch experiment. |
| **BlockDemo** | `BlockDemo/BlockDemo/main.m`, `BlockDemo/BlockDemo/Person.m`, `BlockDemo/BlockDemo/main.cpp`, `BlockDemo/BlockDemo.xcodeproj/project.pbxproj` | Objective-C block capture and weak-reference lifecycle experiments plus Clang-rewritten C++ Objective-C ABI and CoreFoundation inline reference. |
| **CacheDemo** | `CacheDemo/CacheDemo/main.m`, `CacheDemo/CacheDemo/AppDelegate.m`, `CacheDemo/CacheDemo/SceneDelegate.m`, `CacheDemo/CacheDemo/ViewController.m`, `CacheDemo/CacheDemo.xcodeproj/project.pbxproj` | UIKit `UIScene` application template documenting a three-tier (memory, disk, network) LRU caching architecture. |
| **Sort CLI** | `Sort/Sort/main.swift` | Minimal Swift macOS command-line driver executing in-place `mergeSort`. |
| **Flutter Embedding** | `FlutterDemo/FlutterDemo/AppDelegate.m`, `FlutterDemo/FlutterDemo.xcodeproj/project.pbxproj`, `FlutterDemo/FlutterDemo.xcworkspace/contents.xcworkspacedata`, `FlutterDemo/FlutterDemoTests/FlutterDemoTests.m`, `FlutterDemo/FlutterDemoUITests/FlutterDemoUITests.m`, `FlutterBLEDemo/FlutterBLEDemo/AppDelegate.m`, `FlutterBLEDemo/FlutterBLEDemo.xcodeproj/project.pbxproj`, `FlutterBLEDemo/FlutterBLEDemo.xcworkspace/contents.xcworkspacedata`, `FlutterBLEDemo/FlutterBLEDemoTests/FlutterBLEDemoTests.m`, `FlutterBLEDemo/FlutterBLEDemoUITests/FlutterBLEDemoUITests.m`, `NativeFlutterDemo/Podfile` | Host iOS applications embedding external Flutter modules via CocoaPods `podhelper.rb` integration. |
| **Reactive, Routing & Runtime Micro-Demos** | `Lesson_ReactiveObjc/Lesson_ReactiveObjc/AppDelegate.m`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc.xcodeproj/project.pbxproj`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc.xcworkspace/contents.xcworkspacedata`, `MVCDemo/MVCDemo/AppDelegate.m`, `RouterDemo/README.md`, `RouterDemo/.gitattributes`, `Modularization/CTMediator-master/readme.md`, `AutomicDemo/AutomicDemo/main.m`, `AutomicDemo/AutomicDemo.xcodeproj/project.pbxproj`, `Demo-automic/Demo-automic/AppDelegate.m`, `Demo-automic/Demo-automic.xcodeproj/project.pbxproj`, `Demo-super/Demo-super/Student.m`, `Demo-super/Demo-super.xcodeproj/project.pbxproj`, `KVODemo/KVODemo/AppDelegate.m`, `KVODemo/KVODemo.xcodeproj/project.pbxproj`, `DragCollectionView/DragCollectionView/AppDelegate.m`, `DragCollectionView/DragCollectionView.xcodeproj/project.pbxproj`, `Appium/Appium/AppDelegate.swift`, `Appium/Appium.xcodeproj/project.pbxproj`, `breadtrip-ReactiveCocoa-MVVM--master/README.md`, `breadtrip-ReactiveCocoa-MVVM--master/.gitignore` | Targeted Xcode harnesses for `ReactiveObjC`, MVC, `MGJRouter`, `CTMediator`, atomic properties, `super` dispatch, KVO, draggable `UICollectionView`, and Swift Appium testing. |

## 4. Entry Points and Execution Flow

Because the monorepo hosts independent binaries, execution follows four distinct entry-point flows:

1. **iOS APM Host App (`DecoupleDemo`)**:
   - **Pre-`main` runtime hook**: `DecoupleDemo-master/DecoupleDemo/SMCallStack.m` executes `+load` during dynamic library loading to capture baseline Mach thread identity.
   - **Launch sequence**: `DecoupleDemo-master/DecoupleDemo/AppDelegate.m` receives `application:didFinishLaunchingWithOptions:` and starts background stall detection via `[[SMLagMonitor shareInstance] beginMonitor]`.
   - **Trace viewer flow**: Presenting `SMClsCallViewController` (`DecoupleDemo-master/DecoupleDemo/SMClsCallViewController.m`) triggers `viewDidLoad`, which resets `self.page = 0`, invokes `[self selectItems]` to query `SMLagDB`, registers `UITableViewCell` under `smClsCallCellIdentifier`, attaches `tbView` constrained with `Masonry`, and binds rows to `SMClsCallCell` (`updateWithModel:`).

2. **iOS Scene-Lifecycle and Pod Host Apps**:
   - `CacheDemo/CacheDemo/main.m` boots `UIApplicationMain` into `CacheDemo/CacheDemo/AppDelegate.m`. `application:didFinishLaunchingWithOptions:` initializes app state and `application:configurationForConnectingSceneSession:options:` returns a `UISceneConfiguration` named `"Default Configuration"`. `CacheDemo/CacheDemo/SceneDelegate.m` manages `scene:willConnectToSession:options:` and foreground, background, active, resign, and disconnect transitions into `CacheDemo/CacheDemo/ViewController.m` (`viewDidLoad`).
   - Parallel UIKit app delegates exist in `FlutterBLEDemo/FlutterBLEDemo/AppDelegate.m`, `FlutterDemo/FlutterDemo/AppDelegate.m`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc/AppDelegate.m`, `MVCDemo/MVCDemo/AppDelegate.m`, `Demo-automic/Demo-automic/AppDelegate.m`, `DragCollectionView/DragCollectionView/AppDelegate.m`, `KVODemo/KVODemo/AppDelegate.m`, and Swift `Appium/Appium/AppDelegate.swift`.

3. **macOS Cocoa App (`AppDemo`)**:
   - `AppDemo/AppDemo/main.m` enters `NSApplicationMain`.
   - `AppDemo/AppDemo/AppDelegate.m` invokes `[EBRouter openURL:]` inside `applicationDidFinishLaunching:` with the internal `stock` and `detail` route, and advertises `applicationSupportsSecureRestorableState:`.
   - `AppDemo/AppDemo/ViewController.m` executes `viewDidLoad`, synthesizing a stack pointer (`id cls = [Person class]; void *obj = &cls;`) to invoke `Person` `-print`.

4. **CLI Executables and Embedded Event Bus Library**:
   - `Sort/Sort/main.swift` runs top-level code: declares `struct Person`, initializes `var arr = [9, 5, 2, 7, 12, 4, 3, 1, 11]`, invokes `mergeSort(arr: &arr)`, and writes the sorted array to stdout.
   - `BlockDemo/BlockDemo/main.m` (with Clang-lowered reference `BlockDemo/BlockDemo/main.cpp`) and `AutomicDemo/AutomicDemo/main.m` execute Foundation CLI main routines; `Demo-super/Demo-super/Student.m` tests `super` messaging.
   - `QTEventBus` (`breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTEventBus.m`) is an in-process library entered through `[QTEventBus shared]` or `NSObject+QTEventBus.m` subscription methods.

## 5. Core Data Models, Schemas, and State

### 5.1 QTEventBus Entities and Storage Structures

- **`QTEventBus`** (`QTEventBus.m`): Singleton (`+shared`) or standalone instance maintaining `pthread_mutex_t _accessLock`, `NSString *prefix` (Unix timestamp string initialized in `-init`), `QTEventBusCollection *collection`, serial `dispatch_queue_t publishQueue` (`"com.eventbus.publish.queue"`), and `NSMutableDictionary *notificationTracker`.
- **`QTEventSubscriberMaker`** (`QTEventBus.m`): Mutable fluent builder holding `QTEventBus *eventBus`, `Class eventClass`, `NSObject *lifeTimeTracker`, `dispatch_queue_t queue`, lazily allocated `NSMutableArray *eventSubTypes`, and handler block (`hander`).
- **`_QTEventSubscriber`** (`QTEventBus.m`): Conforms to `QTEventBusContainerValue` (`-valueUniqueId`), storing `NSString *uniqueId`, optional `dispatch_queue_t queue`, and `handler` block.
- **Disposable Tokens & Bag**:
  - `_QTEventToken` (`QTEventBus.m`): Holds `NSString *uniqueId` (`initWithKey:`) and executes unsubscription via `-dispose`.
  - `_QTComposeToken` (`QTEventBus.m`): Wraps `NSArray<_QTEventToken *> *tokens` (`initWithTokens:`) and delegates `-dispose` to every child token.
  - `QTDisposeBag` (`QTDisposeBag.m`): Owns `os_unfair_lock _taskLock` and lazy `NSMutableArray<id<QTEventToken>> *tokens`. Attached lazily to any `NSObject` via `NSObject+QTEventBus_Private.m` (`-eb_disposeBag`) using `objc_setAssociatedObject(self, &event_bus_disposeContext, bag, OBJC_ASSOCIATION_RETAIN)`.
- **`QTEventBusCollection`** (`QTEventBusCollection.m`): Protected by `pthread_mutex_t _accessLock`, owns `NSMutableDictionary *linkListTable` mapping `groupId` to `_QTEventBusLinkList`. Each `_QTEventBusLinkList` stores `head`, `tail`, and `NSMutableDictionary *registeredNodeTable` mapping `uniqueId` to `_QTEventBusLinkNode` (`previous`, `next`, `uniqueId`, `value`).
- **`QTJsonEvent`** (`QTJsonEvent.m`): Immutable event payload holding `NSString *uniqueId` (exposed by `-eventSubType`) and `id data` (validated as `NSDictionary` or `NSArray`).

```text
QTEventBus State Hierarchy & Invariants:
  prefix          := String(floor_or_float(UnixEpochSeconds))
  eventKey        := __generateUnqiueKey(Class<QTEvent>, eventSubType?)
  groupId         := prefix + eventKey
  uniqueId        := groupId + String(UnixEpochSeconds)

  QTEventBusCollection.linkListTable[groupId] -> _QTEventBusLinkList
    ├── head / tail: doubly-linked chain of _QTEventBusLinkNode
    └── registeredNodeTable[uniqueId] -> _QTEventBusLinkNode (O(1) lookup)

  Invariant 1: Empty _QTEventBusLinkList entries are removed from linkListTable.
  Invariant 2: Host NSObject dealloc triggers eb_disposeBag -> [token dispose].
  Invariant 3: Notification observers exist iff active NSNotification subscribers exist.
```

### 5.2 DecoupleDemo Profiling Models and UI State

- **Mach Thread & Stack Structs** (`SMCallStack.m`): `typedef struct SMStackFrame` (frame pointer and return address chain) and `typedef struct SMThreadInfoStruct` (`cpuUsage` scaled as `threadBasicInfo->cpu_usage` divided by `10`, `userTime` from `system_time.microseconds`).
- **`SMCallTraceTimeCostModel`** (`SMCallTraceTimeCostModel.m`, populated in `SMCallTrace.m` `+loadRecords` from `smCallRecord` entries): Fields `_className` (`NSString`), `_methodName` (`NSString`), `_isClassMethod` (`BOOL`), `_timeCost` (`double`, seconds), and `_callDepth` (`NSUInteger`).
- **Inspection Controller and Cell State** (`SMClsCallViewController.m`, `SMClsCallCell.m`): `SMClsCallViewController` maintains `NSMutableArray *listData`, `UITableView *tbView`, `NSUInteger page`, `SMLagButton *closeView`, and `SMLagButton *clearAndCloseView`. `SMClsCallCell` owns three lazily created `UILabel` subviews: `nameLb`, `desLb`, and `pathLb`.

### 5.3 Runtime ABI & Micro-Demo Models

- **Objective-C Lowered ABI Structs** (`BlockDemo/BlockDemo/main.cpp`): `objc_selector`, `objc_class`, `objc_object`, `__rw_objc_super`, `__objcFastEnumerationState`, `__NSConstantStringImpl`, `__block_impl`, `__NSContainer_literal`, and `__AtAutoreleasePool`.
- **Demo Entities**: `AppDemo/AppDemo/Person.m` (`name` property), `BlockDemo/BlockDemo/Person.m` (`name`, `age`, `block` properties), and empty `struct Person` in `Sort/Sort/main.swift`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP server, gRPC service, or external network protocol is exposed. All interfaces are in-process Objective-C APIs, Cocoa URL route handlers, Mach diagnostics, and Swift CLI standard output.

### 6.1 QTEventBus In-Process API

| Class or Category | Exact Signature | Behavior |
| :--- | :--- | :--- |
| `QTEventBus` | `+ (instancetype)shared` | Returns process-wide singleton event bus. |
| `QTEventBus` | `- (QTEventSubscriberMaker<id> *(^)(Class eventClass))on` | Block-syntax factory starting a subscription for `eventClass`. |
| `QTEventBus` | `- (QTEventSubscriberMaker<id> *)on:(Class)eventClass` | Method-syntax equivalent of `on`. |
| `QTEventBus` | `- (void)dispatch:(id<QTEvent>)event` | Publishes synchronously on caller thread (unless subscriber sets `queue`). |
| `QTEventBus` | `- (void)dispatchOnBusQueue:(id<QTEvent>)event` | Enqueues publication onto serial `publishQueue`. |
| `QTEventBus` | `- (void)dispatchOnMain:(id<QTEvent>)event` | Dispatches publication onto the main GCD queue. |
| `QTEventSubscriberMaker` | `- (QTEventSubscriberMaker *)ofSubType:(NSString *)eventType` | Appends a secondary subtype filter to `eventSubTypes`. |
| `QTEventSubscriberMaker` | `- (QTEventSubscriberMaker *)atQueue:(dispatch_queue_t)queue` | Directs subscriber callback execution asynchronously to `queue`. |
| `QTEventSubscriberMaker` | `- (QTEventSubscriberMaker *)freeWith:(id)object` | Binds returned `QTEventToken` to `object.eb_disposeBag`. |
| `QTEventSubscriberMaker` | `- (id<QTEventToken>)next:(QTEventNextBlock)hander` | Finalizes subscription and returns `_QTEventToken` or `_QTComposeToken`. |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker *)subscribeSharedBus:(Class)eventClass` | Subscribes to `eventClass` on `[QTEventBus shared]` freed with `self`. |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker *)subscribeSharedBusOfName:(NSString *)eventName` | Subscribes to `NSString` event with subtype `eventName` (`NSParameterAssert`). |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker *)subscribeName:(NSString *)eventName on:(QTEventBus *)bus` | Same as above on a custom `QTEventBus` instance. |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker *)subscribe:(Class)eventClass on:(QTEventBus *)bus` | Subscribes to `eventClass` on custom `bus`, freed with `self`. |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker *)subscribeSharedBusOfJSON:(NSString *)name` | Subscribes to `QTJsonEvent` subtype `name` on shared bus. |
| `NSObject` (`NSObject+QTEventBus.m`) | `- (QTEventSubscriberMaker<NSNotification *> *)subscribeNotification:(NSString *)name` | Subscribes to `NSNotification` name bridged via `NSNotificationCenter`. |
| `NSObject` (`NSObject+QTEventBus.m`) | `-subscribeAppDidBecomeActive`, `-subscribeAppDidEnterBackground`, `-subscribeAppDidReceiveMemoryWarning`, `-subscribeUserDidTakeScreenshot`, `-subscribeAppWillEnterForground`, `-subscribeAppWillResignActive`, `-subscribeAppWillTerminate` | Convenience wrappers subscribing to the 7 corresponding `UIApplication` lifecycle notification constants. |
| `QTJsonEvent` | `+ (instancetype)eventWithId:(NSString *)uniqueId jsonObject:(NSDictionary *)data` | Constructs dictionary-backed JSON event (asserts `NSDictionary`). |
| `QTJsonEvent` | `+ (instancetype)eventWithId:(NSString *)uniqueId jsonArray:(NSArray *)data` | Constructs array-backed JSON event (asserts `NSArray`). |
| `QTDisposeBag` | `- (void)addToken:(id<QTEventToken>)token` | Thread-safely retains token for disposal on `dealloc`. |

### 6.2 DecoupleDemo Profiling API

| Module | Exact Signature | Behavior |
| :--- | :--- | :--- |
| `SMCallTrace` (`SMCallTrace.m`) | `+ (void)start`, `+ (void)startWithMaxDepth:(int)depth`, `+ (void)startWithMinCost:(double)ms`, `+ (void)startWithMaxDepth:(int)depth minCost:(double)ms` | Starts Objective-C method call tracing via `smCallTraceStart()` with optional depth and millisecond thresholds. |
| `SMCallTrace` (`SMCallTrace.m`) | `+ (void)stop`, `+ (void)save`, `+ (void)stopSaveAndClean`, `+ (NSArray<SMCallTraceTimeCostModel *>*)loadRecords`, `+ (void)appendRecord:(SMCallTraceTimeCostModel *)cost to:(NSMutableString *)mStr` | Stops tracing, reads `smGetCallRecords(&num)` into models, formats trees, persists to `SMLagDB`, and clears buffers. |
| `SMCallStack` (`SMCallStack.m`) | `+ (NSString *)callStackWithType:(SMCallStackType)type`, `smStackOfThread(thread_t)`, `smOutputLog(...)`, `smMemCopySafely(...)`, `smThreadStateByCPU()`, `smThreadStateCountByCPU()` | Captures and formats symbolicated Mach thread backtraces across all threads (`SMCallStackTypeAll`) or specific targets. |
| `SMCPUMonitor` (`SMCPUMonitor.m`) | `+ (void)updateCPU` | Polls Mach `task_threads` and `THREAD_BASIC_INFO` to capture high-CPU stacks into `SMLagDB`. |
| `SMCallTraceTimeCostModel` | `- (NSString *)des` | Formats trace row as `"%2d| %6.2f|<indent>%s[%@ %@]"` (depth, ms, `+/-`, class, selector). |

### 6.3 URL Routing and CLI Interfaces

- **`EBRouter` (`AppDemo/AppDemo/EBRouter.m`)**:
  - `+ (BOOL)openURL:(NSString *)url` and `+ (void)jumpToPage:(NSString *)url arguments:(NSDictionary *)arguments`.
  - Web links with `http` prefix (for example `https://example.com/stock/detail` or `http://localhost:8080/page`) return `YES` immediately for WebView handling.
  - Non-HTTP route strings (such as the two-segment `stock` and `detail` route invoked by `AppDemo/AppDemo/AppDelegate.m`, optionally followed by `?key=value` parameters) are split on `"?"` into target `scheme` (`firstObject`) and parsed `arguments` dictionary, then dispatched to `+jumpToPage:arguments:`.
- **`Sort` CLI (`Sort/Sort/main.swift`)**: Accepts no CLI flags or stdin; writes `[1, 2, 3, 4, 5, 7, 9, 11, 12]` to stdout and exits `0`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 QTEventBus Subscription, Dispatch, and O(1) Indexed Collection

Subscription creation (`_createNewSubscriber:` in `QTEventBus.m`) checks `maker.hander != nil`. If `maker.eventSubTypes.count == 0`, it registers a single primary-level subscriber (`eventType = nil`) and returns `_QTEventToken`; otherwise it iterates `maker.eventSubTypes`, registering one `_QTEventToken` per subtype and returning `_QTComposeToken`.

For each registration (`_addSubscriberWithMaker:eventType:`):
1. Compute `eventKey = __generateUnqiueKey(maker.eventClass, eventType)`, `groupId = [self.prefix stringByAppendingString:eventKey]`, and `uniqueId = [groupId stringByAppendingString:timestamp]`.
2. When `maker.eventClass == [NSNotification class]` and `eventType != nil`, call `_addNotificationObserverIfNeeded:eventType` under `_accessLock` so `NSNotificationCenter` forwards matching notifications to `receiveNotification:` (which delegates to `dispatch:`).
3. Insert `_QTEventSubscriber` into `self.collection` under `groupId`, wire token `dispose` to remove `uniqueId` from `groupId` (and call `_removeNotificationObserver:` if the group becomes empty for `NSNotification`), and attach the token to `maker.lifeTimeTracker.eb_disposeBag` when `lifeTimeTracker != nil`.

```text
function QTEventBus._publishKey(eventKey, event):
    groupId <- self.prefix + eventKey
    subscribers <- self.collection.objectsForKey(groupId)   # lock + snapshot toArray
    if subscribers is empty:
        return
    for subscriber in subscribers:
        if subscriber.queue != nil:
            dispatch_async(subscriber.queue, -> subscriber.handler?(event))
        else:
            subscriber.handler?(event)

function _QTEventBusLinkList.appendNode(node):
    if head == nil:
        head <- node; tail <- node; return
    if oldNode <- registeredNodeTable[node.uniqueId]:
        replaceNode(oldNode, node); return
    tail.next <- node; node.previous <- tail; tail <- node
    registeredNodeTable[node.uniqueId] <- node
```

**Concurrency Rules:**
- `QTEventBusCollection` guards `addObject:forKey:`, `removeUniqueId:ofKey:`, and `objectsForKey:` with `pthread_mutex_t _accessLock`. `objectsForKey:` copies linked nodes into an immutable `NSArray` (`toArray`) before releasing `_accessLock`, ensuring subscriber handlers run lock-free and may safely subscribe or dispose re-entrantly without deadlock.
- `QTDisposeBag` synchronizes `addToken:` and `dealloc` using `os_unfair_lock _taskLock` for minimal-overhead non-recursive locking.
- `dispatchOnBusQueue:` serializes delivery through `"com.eventbus.publish.queue"`; `dispatchOnMain:` forces delivery on the main queue.

### 7.2 DecoupleDemo Mach CPU Sampling, Safe Stack Unwinding, and Method Tracing

1. **CPU Monitoring (`SMCPUMonitor.m` `+updateCPU`)**: Calls `task_threads(mach_task_self(), &threads, &threadCount)`. For each thread, queries `thread_info(threads[i], THREAD_BASIC_INFO, ...)`, evaluates non-idle CPU load, captures the offending thread call stack via `SMCallStack`, and writes diagnostics to `SMLagDB`.
2. **Mach Call-Stack Unwinding (`SMCallStack.m` `smStackOfThread`)**:
   - Reads `THREAD_BASIC_INFO`; when `!(threadBasicInfo->flags & TH_FLAGS_IDLE)`, records `cpuUsage = threadBasicInfo->cpu_usage` divided by `10` and `userTime = threadBasicInfo->system_time.microseconds`.
   - Fetches CPU-architecture register context via `smThreadStateByCPU()` and `smThreadStateCountByCPU()`.
   - Walks up to `100` frame addresses into `uintptr_t buffer[100]` using `smMemCopySafely(src, dst, byteSize)` (Mach VM read protection against invalid stack pointers), resolves symbol names into `Dl_info`, and formats each frame via `smOutputLog(entryNum, address, dlInfo)`.
3. **Method Call Trace Formatting and Pagination (`SMCallTrace.m`, `SMCallTraceTimeCostModel.m`, `SMClsCallViewController.m`)**:
   - `+loadRecords` iterates `smCallRecord *records = smGetCallRecords(&num)`, mapping `NSStringFromClass(rd->cls)` and `NSStringFromSelector(rd->sel)` into `SMCallTraceTimeCostModel`.
   - `-des` renders depth (`%2d|`), milliseconds (`_timeCost * 1000.0` as `%6.2f|`), two spaces per `_callDepth`, `+` or `-` method prefix, class name, and selector.
   - `SMClsCallViewController` pages saved records from `SMLagDB` using `page` (starting at `0`) and `MJRefresh`, updating `SMClsCallCell` labels (`nameLb`, `desLb`, `pathLb`) laid out via `Masonry`.

### 7.3 Objective-C Runtime Internals, CoreFoundation Helpers, Caching, and Merge Sort

- **Fake `isa` Dispatch (`AppDemo/AppDemo/ViewController.m`)**: Allocating local `id cls = [Person class]; void *obj = &cls;` creates a pointer whose first word is `Person`'s class pointer. Sending `[(__bridge id)obj print]` succeeds because `objc_msgSend` dereferences `*obj` as `isa`, while reading `self.name` (ivar offset after `isa`) reads the adjacent stack slot belonging to `ViewController`'s hidden `self` argument.
- **ARC Weak Block Lifetime (`BlockDemo/BlockDemo/Person.m`)**: `-blockDemo` creates a heap-copied `strongBlock` capturing local `NSObject *a`, stores a weak reference in `weakBlock`, exits the inner lexical scope (deallocating `strongBlock` and zeroing `weakBlock`), and then calls `weakBlock()`. `-call` captures `__weak typeof(self) weakSelf = self` to avoid retain cycles on `self.block`.
- **CoreFoundation Inline Primitives (`BlockDemo/BlockDemo/main.cpp`)**:
  - `CFSwapInt32` and `CFSwapInt64` (plus `BigToHost` and `HostToBig` variants) fold byte swaps at compile time via `__builtin_constant_p(arg)` bitmasks and fall back to `_OSSwapInt32` and `_OSSwapInt64` at runtime; `CFByteOrderGetCurrent()` maps `OSHostByteOrder()` to `CFByteOrderLittleEndian`, `CFByteOrderBigEndian`, or `CFByteOrderUnknown`.
  - `CFStringGetSurrogatePairForLongCharacter(character, surrogates)` encodes Unicode scalar values in `(0xFFFF, 0x110000)` by subtracting `0x10000` and emitting high surrogate `(cp >> 10) + 0xD800` and low surrogate `(cp & 0x3FF) + 0xDC00`.
  - `CFStringInitInlineBuffer` and `CFStringGetCharacterFromInlineBuffer` read directly from `directUniCharBuffer` or `directCStringBuffer` when available, otherwise windowing a 64-character buffer starting at `max(0, idx - 4)`.
- **Multi-Tier Cache Policy (`CacheDemo/CacheDemo/AppDelegate.m`)**: Specifies lookup precedence (memory cache, then disk cache, optionally network cache) with LRU hit-rate optimization, concurrency safety, and purge policies.
- **Merge Sort (`Sort/Sort/main.swift`)**: Calls in-place `mergeSort(arr: &arr)` (O(n log n) divide-and-conquer sort) over `[9, 5, 2, 7, 12, 4, 3, 1, 11]`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Surfaces

| Configuration File | Purpose & Key Settings |
| :--- | :--- |
| `DecoupleDemo-master/Podfile` | Sets iOS `7.0`, `use_frameworks!`, production pods, and `Debug`-only `Reveal-iOS-SDK`. |
| `FlutterDemo/Podfile`, `NativeFlutterDemo/Podfile`, `FlutterBLEDemo/Podfile` | Define `flutter_application_path`, load `podhelper.rb`, and call `install_all_flutter_pods(flutter_application_path)`. |
| `Lesson_ReactiveObjc/Podfile`, `MVCDemo/Podfile`, `MediatorDemo/Podfile`, `RACDemo/Podfile` | Configure `use_frameworks!` and target-specific CocoaPods dependencies. |
| `Modularization/CTMediator-master/CTMediator.podspec` | CocoaPods distribution specification for `CTMediator`. |
| `.idea/modules.xml`, `.idea/BlogDemo-iOS.iml`, `.idea/vcs.xml`, `.idea/runConfigurations.xml`, `.idea/workspace.xml` | JetBrains IDE project structure, Git VCS root mapping, `autoReloadType="NONE"`, and disabled Compose preview producer. |
| `.gitignore`, `DecoupleDemo-master/.gitignore`, `breadtrip-ReactiveCocoa-MVVM--master/.gitignore`, `RouterDemo/.gitattributes` | Git ignore rules and repository line-ending or file attributes. |

### 8.2 Error Handling and Observed Edge Cases

- **Assertions (Fail-Fast in Debug)**:
  - `NSObject+QTEventBus.m`: `subscribeSharedBusOfName:` and `subscribeName:on:` enforce `NSParameterAssert(eventName != nil)`.
  - `QTJsonEvent.m`: `eventWithId:jsonObject:` asserts `[data isKindOfClass:[NSDictionary class]]`; `eventWithId:jsonArray:` asserts `[data isKindOfClass:[NSArray class]]`.
- **Defensive Early Returns**:
  - `QTEventBus.m`: `_createNewSubscriber:` returns `nil` if `!maker.hander`; `dispatch:` ignores `nil` events; `_publishKey:event:` exits early when `subscribers.count == 0`.
  - `QTDisposeBag.m`: `addToken:` validates non-nil and `conformsToProtocol:@protocol(QTEventToken)`; `dealloc` verifies `respondsToSelector:@selector(dispose)`.
  - `QTEventBusCollection.m`: `removeNodeForId:` returns early if `uniqueId` is absent from `_registeredNodeTable`.
  - `SMCPUMonitor.m`: `+updateCPU` aborts cleanly when `task_threads` returns non-`KERN_SUCCESS`.
- **Implementation Quirks to Preserve or Harden**:
  1. **Timestamp Key Collisions (`QTEventBus.m`)**: `uniqueId` appends `@([NSDate date].timeIntervalSince1970).stringValue` to `groupId`; two subscriptions created within floating-point formatting granularity collide and trigger `replaceNode:withNode:` in `_QTEventBusLinkList`, overwriting the earlier subscriber. Reimplementations should preserve uniqueness with an atomic counter or UUID if hardening is allowed.
  2. **`_QTEventBusLinkList` Empty-Head Insert (`QTEventBusCollection.m`)**: `appendNode:` returns early when `_head == nil` without updating `_registeredNodeTable`; this remains safe only because `removeUniqueId:ofKey:` deletes empty lists from `linkListTable`.
  3. **Lazy `os_unfair_lock` Init (`QTDisposeBag.m`)**: `_taskLock = OS_UNFAIR_LOCK_INIT` executes inside lazy `-tokens`, whereas `-addToken:` and `-dealloc` lock `&_taskLock` prior to calling `self.tokens`, relying on Objective-C zero-initialized ivars matching `OS_UNFAIR_LOCK_INIT`.
  4. **Intentional Dangling Weak Block (`BlockDemo/BlockDemo/Person.m`)**: `-blockDemo` invokes `weakBlock()` after `strongBlock` is deallocated, intentionally reproducing a nil-block invocation crash under ARC.
  5. **Machine-Local Flutter Path (`FlutterBLEDemo/Podfile`)**: `flutter_application_path` points to a hardcoded external volume path and must be updated to a valid local Flutter module directory before running `pod install`.
  6. **Exact Legacy Spellings**: Preserve exact identifiers `NSString+QTEevnt.m`, `subscribeAppWillEnterForground`, `__generateUnqiueKey`, `maker.hander`, and `unqiueId` (`QTJsonEvent.m`) for drop-in source compatibility.

### 8.3 Deployment

Targets build as local macOS or iOS Xcode bundles (for Simulator or signed Apple devices) and as a local CocoaPods spec (`Modularization/CTMediator-master/CTMediator.podspec`). No containerization, CI workflow, or server deployment configuration exists.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands

Prerequisites: macOS with Xcode Command Line Tools (`xcodebuild`, `clang`, `swift`), CocoaPods (`pod`), and the Flutter SDK (only for `FlutterDemo`, `FlutterBLEDemo`, and `NativeFlutterDemo`).

```bash
# 1. Install CocoaPods dependencies inside any Podfile directory (e.g., DecoupleDemo-master)
pod install

# 2. Build and test an iOS Pod workspace target (e.g., DecoupleDemo)
xcodebuild -scheme DecoupleDemo -sdk iphonesimulator build
xcodebuild -scheme DecoupleDemo -sdk iphonesimulator test

# 3. Build a standalone macOS or iOS project from its project directory (e.g., AppDemo, CacheDemo)
xcodebuild -scheme AppDemo build

# 4. Run the Swift sorting target from Xcode or compile with its mergeSort implementation
swift Sort/Sort/main.swift

# 5. Reproduce the Clang Objective-C to C++ ABI lowering in BlockDemo
clang -rewrite-objc BlockDemo/BlockDemo/main.m
```

Test suites present in the snapshot:
- `DecoupleDemo-master/DecoupleDemoTests/DecoupleDemoTests.m` and `DecoupleDemo-master/DecoupleDemoUITests/DecoupleDemoUITests.m`
- `FlutterDemo/FlutterDemoTests/FlutterDemoTests.m` and `FlutterDemo/FlutterDemoUITests/FlutterDemoUITests.m`
- `FlutterBLEDemo/FlutterBLEDemoTests/FlutterBLEDemoTests.m` and `FlutterBLEDemo/FlutterBLEDemoUITests/FlutterBLEDemoUITests.m`

### 9.2 Ordered Reimplementation Steps

1. **Event Bus Storage and Lifecycle**: Implement `QTEventBusCollection` (`_QTEventBusLinkNode`, `_QTEventBusLinkList`, mutex-guarded dictionary table), `QTDisposeBag` (`os_unfair_lock`), and `NSObject+QTEventBus_Private` associated-object storage (`eb_disposeBag`).
2. **Event Bus Core and Adapters**: Implement `QTEventBus`, `QTEventSubscriberMaker`, `_QTEventToken`, `_QTComposeToken`, `NSNotification+QTEvent`, `NSString+QTEevnt`, `QTJsonEvent`, and `NSObject+QTEventBus` subscription categories.
3. **DecoupleDemo APM Profiler**: Implement Mach thread state helpers and safe stack unwinding (`SMCallStack`), CPU polling (`SMCPUMonitor`), method call tracing (`SMCallTrace`, `SMCallTraceTimeCostModel`), `SMLagMonitor` startup in `AppDelegate`, and the `Masonry` plus `MJRefresh` trace UI (`SMClsCallCell`, `SMClsCallViewController`).
4. **Runtime, Router, Cache, and Sort Demos**: Implement `AppDemo` (`EBRouter`, `Person`, `ViewController`, `AppDelegate`), `BlockDemo` (`Person`, `main.m`), `CacheDemo` (`AppDelegate`, `SceneDelegate`, `ViewController`), and `Sort/Sort/main.swift` with `mergeSort`.
5. **CocoaPods & Satellite Harnesses**: Recreate all `Podfile` manifests, `Modularization/CTMediator-master/CTMediator.podspec`, Flutter host targets (`FlutterDemo`, `FlutterBLEDemo`, `NativeFlutterDemo`), and micro-demo Xcode targets (`Lesson_ReactiveObjc`, `RACDemo`, `MVCDemo`, `MediatorDemo`, `RouterDemo`, `Socket`, `WebViewDemo`, `YYKitDemo`, `AutomicDemo`, `Demo-automic`, `Demo-super`, `KVODemo`, `DragCollectionView`, `Appium`).
6. **Verify**: Run `pod install` in each Pod-enabled project, compile via `xcodebuild`, and execute the `DecoupleDemo`, `FlutterDemo`, and `FlutterBLEDemo` unit and UI test suites.

### Grounded Source Provenance

- **Root & IDE Configs**: `README.md`, `LICENSE`, `.gitignore`, `.idea/BlogDemo-iOS.iml`, `.idea/modules.xml`, `.idea/runConfigurations.xml`, `.idea/vcs.xml`, `.idea/workspace.xml`.
- **QTEventBus Core**: `breadtrip-ReactiveCocoa-MVVM--master/README.md`, `breadtrip-ReactiveCocoa-MVVM--master/Podfile`, `breadtrip-ReactiveCocoa-MVVM--master/.gitignore`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSNotification+QTEvent.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSObject+QTEventBus.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSObject+QTEventBus_Private.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/NSString+QTEevnt.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTDisposeBag.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTEventBus.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTEventBusCollection.m`, `breadtrip-ReactiveCocoa-MVVM--master/HeartTrip/Util/RouteMediator/AppModule/Core/QTJsonEvent.m`.
- **DecoupleDemo**: `DecoupleDemo-master/README.md`, `DecoupleDemo-master/Podfile`, `DecoupleDemo-master/.gitignore`, `DecoupleDemo-master/LICENSE`, `DecoupleDemo-master/DecoupleDemo.xcodeproj/project.pbxproj`, `DecoupleDemo-master/DecoupleDemo/AppDelegate.m`, `DecoupleDemo-master/DecoupleDemo/SMCPUMonitor.m`, `DecoupleDemo-master/DecoupleDemo/SMCallStack.m`, `DecoupleDemo-master/DecoupleDemo/SMCallTrace.m`, `DecoupleDemo-master/DecoupleDemo/SMCallTraceTimeCostModel.m`, `DecoupleDemo-master/DecoupleDemo/SMClsCallCell.m`, `DecoupleDemo-master/DecoupleDemo/SMClsCallViewController.m`, `DecoupleDemo-master/DecoupleDemoTests/DecoupleDemoTests.m`, `DecoupleDemo-master/DecoupleDemoUITests/DecoupleDemoUITests.m`.
- **AppDemo, BlockDemo, CacheDemo, Sort**: `AppDemo/AppDemo.xcodeproj/project.pbxproj`, `AppDemo/AppDemo/AppDelegate.m`, `AppDemo/AppDemo/EBRouter.m`, `AppDemo/AppDemo/Person.m`, `AppDemo/AppDemo/ViewController.m`, `AppDemo/AppDemo/main.m`, `BlockDemo/BlockDemo.xcodeproj/project.pbxproj`, `BlockDemo/BlockDemo/Person.m`, `BlockDemo/BlockDemo/main.cpp`, `BlockDemo/BlockDemo/main.m`, `CacheDemo/CacheDemo.xcodeproj/project.pbxproj`, `CacheDemo/CacheDemo/AppDelegate.m`, `CacheDemo/CacheDemo/SceneDelegate.m`, `CacheDemo/CacheDemo/ViewController.m`, `CacheDemo/CacheDemo/main.m`, `Sort/Sort/main.swift`.
- **Flutter, Modularization & Satellite Projects**: `FlutterBLEDemo/Podfile`, `FlutterBLEDemo/FlutterBLEDemo.xcodeproj/project.pbxproj`, `FlutterBLEDemo/FlutterBLEDemo.xcworkspace/contents.xcworkspacedata`, `FlutterBLEDemo/FlutterBLEDemo/AppDelegate.m`, `FlutterBLEDemo/FlutterBLEDemoTests/FlutterBLEDemoTests.m`, `FlutterBLEDemo/FlutterBLEDemoUITests/FlutterBLEDemoUITests.m`, `FlutterDemo/Podfile`, `FlutterDemo/FlutterDemo.xcodeproj/project.pbxproj`, `FlutterDemo/FlutterDemo.xcworkspace/contents.xcworkspacedata`, `FlutterDemo/FlutterDemo/AppDelegate.m`, `FlutterDemo/FlutterDemoTests/FlutterDemoTests.m`, `FlutterDemo/FlutterDemoUITests/FlutterDemoUITests.m`, `NativeFlutterDemo/Podfile`, `Lesson_ReactiveObjc/Podfile`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc.xcodeproj/project.pbxproj`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc.xcworkspace/contents.xcworkspacedata`, `Lesson_ReactiveObjc/Lesson_ReactiveObjc/AppDelegate.m`, `MVCDemo/Podfile`, `MVCDemo/MVCDemo/AppDelegate.m`, `MediatorDemo/Podfile`, `Modularization/CTMediator-master/CTMediator.podspec`, `Modularization/CTMediator-master/Podfile`, `Modularization/CTMediator-master/readme.md`, `RACDemo/Podfile`, `RouterDemo/README.md`, `RouterDemo/.gitattributes`, `Socket/ClientDemo/Podfile`, `Socket/ServerDemo/Podfile`, `Socket/SocketDemo/Podfile`, `WebViewDemo/Podfile`, `YYKitDemo/Podfile`, `AutomicDemo/AutomicDemo.xcodeproj/project.pbxproj`, `AutomicDemo/AutomicDemo/main.m`, `Demo-automic/Demo-automic.xcodeproj/project.pbxproj`, `Demo-automic/Demo-automic/AppDelegate.m`, `Demo-super/Demo-super.xcodeproj/project.pbxproj`, `Demo-super/Demo-super/Student.m`, `DragCollectionView/DragCollectionView.xcodeproj/project.pbxproj`, `DragCollectionView/DragCollectionView/AppDelegate.m`, `KVODemo/KVODemo.xcodeproj/project.pbxproj`, `KVODemo/KVODemo/AppDelegate.m`, `Appium/Appium.xcodeproj/project.pbxproj`, `Appium/Appium/AppDelegate.swift`.
- **Primary Grounded Symbols**: `QTEventBus`, `QTEventBusCollection`, `_QTEventBusLinkNode`, `QTDisposeBag`, `QTJsonEvent`, `eventClass`, `eventSubType`, `subscribeSharedBus`, `subscribeSharedBusOfName`, `subscribeName`, `subscribe`, `subscribeSharedBusOfJSON`, `subscribeNotification`, `subscribeAppDidBecomeActive`, `subscribeAppDidEnterBackground`, `subscribeAppDidReceiveMemoryWarning`, `subscribeUserDidTakeScreenshot`, `subscribeAppWillEnterForground`, `subscribeAppWillResignActive`, `subscribeAppWillTerminate`, `eb_disposeBag`, `addToken`, `lockAndDo`, `lockAndFetch`, `_createNewSubscriber`, `_addNotificationObserverIfNeeded`, `_removeNotificationObserver`, `_addSubscriberWithMaker`, `receiveNotification`, `dispatch`, `dispatchOnBusQueue`, `dispatchOnMain`, `_publishKey`, `appendNode`, `replaceNode`, `removeNodeForId`, `toArray`, `addObject`, `removeUniqueId`, `objectsForKey`, `eventWithId`, `initWithId`, `openURL`, `jumpToPage`, `updateCPU`, `SMStackFrame`, `SMThreadInfoStruct`, `callStackWithType`, `start`, `startWithMaxDepth`, `startWithMinCost`, `stop`, `save`, `stopSaveAndClean`, `appendRecord`, `loadRecords`, `des`, `buildUI`, `updateWithModel`, `selectItems`, `blockDemo`, `Person`, `objc_selector`, `objc_class`, `objc_object`, `__rw_objc_super`, `__block_impl`, `__NSConstantStringImpl`, `__AtAutoreleasePool`.