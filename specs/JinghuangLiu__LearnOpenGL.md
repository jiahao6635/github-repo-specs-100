# JinghuangLiu/LearnOpenGL — Reimplementation Specification

- **Rank**: 85
- **Repository**: `JinghuangLiu/LearnOpenGL`
- **URL**: https://github.com/JinghuangLiu/LearnOpenGL
- **Commit / Snapshot**: `dbbbfda060990ba06af23b8f468908db0d7a84f8` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`JinghuangLiu/LearnOpenGL` (`OpenGL代码` in `README.md`) is an iOS mobile graphics learning monorepo combining incremental OpenGL ES 2.0 and 3.0 rendering demos, an ARKit plus SceneKit solar system viewer, and curated Apple 2D game and augmented reality tutorial apps. Despite sharing the `LearnOpenGL` repository name, it is an Apple Xcode iOS collection written in Swift, C, Objective-C, Objective-C++, and C++ rather than a desktop GLFW port.

Core capabilities observed across the repository:
- **2D and 3D OpenGL ES Rendering**: Textured quads, custom GLSL vertex and fragment shaders, 6-face cubemap cubes, and animated Sun-Earth-Moon planetary orbits built on both `GLKView` and raw `CAEAGLLayer` framebuffer pipelines.
- **Interactive Camera and Permission Gating**: Touch pan gestures, discrete camera movement controls via `KXCamera`, and runtime camera, microphone, and photo library authorization switches via `RootViewController`.
- **ARKit, SceneKit, RealityKit, and SpriteKit Samples**: An interactive AR solar system (`ARSolarPlay`) plus tutorial chapters covering 2D sprites, physics playgrounds, location beacons, and AR quick look.

Explicit non-goals and scope boundaries:
- Standalone client-side iOS apps only; there is no HTTP server, remote API, persistent database, or command-line executable.
- Large binary media assets and Unity project library caches are out of scope for source reimplementation; the specification defines the exact runtime asset names and pixel formats expected by code.

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 11,434 total files (5,707 source and text files: 1,394 Swift, 133 C, 80 Objective-C and Objective-C++, 41 C++, 6 HTML; 7,115,661 program code bytes across Swift, C, and Objective-C) under the MIT license (`LICENSE`, `AR-solar-system-main/LICENSE.txt`). No third-party package manifests (CocoaPods, Swift Package Manager, or Carthage) exist; all projects link directly against Apple iOS SDK frameworks and local source modules.

| Dependency or Runtime | Scope and Version | Role in Repository |
| --- | --- | --- |
| Xcode and iOS SDK | Xcode 9.0+, iOS 11.0+ (`AR-solar-system-main/README.md`) | Build toolchain, Storyboards, asset catalogs, `XCTest` runner |
| Target Hardware | iPhone 6s+ for ARKit; iOS Simulator or device for OpenGL ES | Runtime execution environment |
| `UIKit` and `Foundation` | Apple iOS SDK | `UIApplicationDelegate`, `UIWindow`, `UINavigationController`, `UIViewController`, `UISwitch`, `NSTimer` |
| `OpenGLES` (ES 2.0 and ES 3.0) | Apple iOS SDK | Programmable GLSL shaders, VBOs, FBOs, renderbuffers, 2D and cubemap textures |
| `GLKit` and `QuartzCore` | Apple iOS SDK | `GLKView` color and depth drawables, `CAEAGLLayer` backing surface |
| `CoreGraphics` | Apple iOS SDK | `CGImageRef` and `CGBitmapContextCreate` RGBA texture decoding |
| `AVFoundation` and `Photos` | Apple iOS SDK | Video, audio, and photo library runtime permission checks in `RootViewController` |
| `UserNotifications` | Apple iOS SDK | Alert, sound, and badge authorization in `RazeAd` Chapter 13 `AppDelegate` |
| `ARKit`, `SceneKit`, `SpriteKit`, `RealityKit` | Apple iOS SDK | AR solar system (`ARSolarPlay`), `ZombieConga`, `SpriteKitPhysicsTest`, `RazeAd`, `TinyToyTank`, `ARQuickLook`, `ARFunnyFace` |
| C++ Standard Library | C++ STL (`string`, `map`, `list`, `vector`) | Containers used by `NativeRender` C++ bridge |
| Internal Native Helpers | Local headers imported by `GELS30Demo` | `GLESMath`, `GLESUtils`, `XSMatrix`, `ShaderTools`, `ShaderUtils`, `KXCamera`, `NXTimer`, `ball`, `sphere`, `NewScene`, `NewSceneViewController` |

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured as independent Xcode projects organized chronologically by graphics lesson and tutorial series rather than a unified workspace. Within the core Objective-C and Objective-C++ OpenGL ES progression (`03` through `05`), the architecture evolves across three stages:
1. **Monolithic `GLKView` Controller (`03`)**: `GLESDemoController` owns `EAGLContext` (ES 2.0), `GLKView`, shaders, interleaved cube VBOs, cubemap textures, gestures, and animation timer.
2. **Encapsulated `CAEAGLLayer` Base Class (`04` and `05`)**: `BaseOpenGLVC` extracts OpenGL ES 3.0 context, raw `CAEAGLLayer`, color and depth renderbuffers, framebuffer lifecycle, and shader compilation so `EarthMoonVC` focuses strictly on sphere VBOs, planetary textures, and orbital animation.
3. **C++ Engine Bridge (`04`)**: `AppDelegate` shifts root instantiation to `NewSceneViewController`, backed by `NativeRender` bridging native C++ engine headers and `GLKit`.

| Track and Module | Representative Files (`referenced_paths`) | Responsibility |
| --- | --- | --- |
| Root Documentation and Study Goals | `README.md`, `LICENSE`, `.gitignore`, `.gitattributes`, `学习目标/学习目标_lession1.txt`, `学习目标/学习目标_lession2.txt`, `学习目标/学习目标_lesson3.txt` | Repository overview, MIT license, Git rules, and lesson 1 to 3 objectives |
| Lesson 00 Triangle and Shader Demo | `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader.xcodeproj/project.pbxproj`, `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader/main.m`, `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader/AppDelegate.m`, `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader/ViewController.m` | Minimal Objective-C UIKit app rendering initial shader geometry |
| Lesson 01 Image Display (GLKit and Shader) | `01、DisplayImage/OpenGLDisplayImage.xcodeproj/project.pbxproj`, `01、DisplayImage/OpenGLDisplayImage/ViewController.m`, `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader/ViewController.m`, `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader/shaderv.vsh`, `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader/shaderf.fsh` | Image display via GLKit storyboard setup and explicit GLSL vertex and fragment shaders |
| Lesson 03 Cube Map Demo (`GELS30Demo`) | `03、渲染正方体/GELS30Demo/demo/src/AppDelegate.m`, `03、渲染正方体/GELS30Demo/demo/src/RootViewController.m`, `03、渲染正方体/GELS30Demo/demo/src/BaseViewController.m`, `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm`, `03、渲染正方体/GELS30Demo/demo/src/NativeRender.h` | Permission gate, transparent nav bar base class, ES 2.0 `GLKView` cubemap cube renderer, C++ `NativeRender` stub |
| Lesson 03 Swift Cube and 3D Transform Tutorials | `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/DDView.swift`, `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/shaderv.glsl`, `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/shaderf.glsl`, `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLES/LYGLViewController.m`, `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLES/LearnView.m`, `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLES/Utils/GLESMath.c`, `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLESTests/LearnOpenGLESTests.m` | Swift custom OpenGL ES cube view, Objective-C 3D transformation view, C matrix math library, and XCTest suite |
| Lesson 04 and 05 Sun-Earth-Moon and Animation | `04、渲染地日系统/GELS30Demo/demo/src/AppDelegate.m`, `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm`, `04、渲染地日系统/GELS30Demo/demo/src/NativeRender.h`, `04、渲染地日系统/GELS30Demo/demo/src/NativeRender.mm`, `04、渲染地日系统/GELS30Demo/demo/src/IOSUtils.m`, `04、渲染地日系统_未封装/GELS30Demo/demo/src/GLESDemoController.mm`, `05、动画/GELS30Demo/demo/src/EarthMoonVC.m` | Encapsulated ES 3.0 `CAEAGLLayer` base controller, orbital sphere renderer, interactive `KXCamera` ES 3.0 `GLKView` renderer, unencapsulated pre-refactor snapshot, and Lesson 05 animation copy |
| AR Solar System (`ARSolarPlay`) | `AR-solar-system-main/ARSolarPlay.xcodeproj/project.pbxproj`, `AR-solar-system-main/ARSolarPlay/main.m`, `AR-solar-system-main/ARSolarPlay/AppDelegate.m`, `AR-solar-system-main/ARSolarPlay/ViewController.m`, `AR-solar-system-main/ARSolarPlay/SCNViewController.m` | ARKit plus SceneKit 3D solar system orbital trajectory explorer |
| Apple 2D Game and ARKit Tutorials | `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/01-sprites/challenge1/ZombieConga/ZombieConga/GameScene.swift`, `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/final/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/13-locations-beacons/final/RazeAd/app/AppDelegate.swift`, `ARKit/Apple_Augmented_Reality_by_Tutorials_v0.3.0/01-ar-quick-start/final/TinyToyTank/TinyToyTank/ViewController.swift`, `ARKit/Apple_Augmented_Reality_by_Tutorials_v0.3.0/02-ar-quick-look/final/ARQuickLook/ARQuickLook/ViewController.swift`, `ARKit/Apple_Augmented_Reality_by_Tutorials_v0.3.0/09-realitykit/final/ARFunnyFace/ARFunnyFace/AppDelegate.swift` | SpriteKit games, playground timing and random utilities, `RazeAd` beacon and notification app, `TinyToyTank`, `ARQuickLook`, and `ARFunnyFace` |

## 4. Entry Points and Execution Flow

Every standalone app enters through either an Objective-C `main.m` invoking `UIApplicationMain` or a Swift `@UIApplicationMain` attribute on `AppDelegate`. Playground targets execute directly against `SupportCode.swift`.

### Primary Execution Flows

1. **Lesson 03 OpenGL ES 2.0 Cubemap Pipeline** (`03、渲染正方体/GELS30Demo/demo/src/main.m` and `03、渲染正方体/GELS30Demo/demo/src/AppDelegate.m`):
   - `application:didFinishLaunchingWithOptions:` reads `[[UIScreen mainScreen] bounds]`, initializes `self.window`, instantiates `GLESDemoController` as root of a `UINavigationController` (`setNavigationBarHidden:true`), assigns `self.rootvc` and `self.window.rootViewController`, and calls `makeKeyAndVisible`.
   - When launched through `03、渲染正方体/GELS30Demo/demo/src/RootViewController.m` instead, `viewDidAppear:` calls `refreshRequiredPermissions`; tapping start invokes `onStartupAction:`, which verifies all three permission switches before pushing `GLESDemoController` with title `"GLES30"`.
   - Inside `GLESDemoController`: `BaseViewController` `viewDidLoad` sets a white background and installs custom navigation buttons (`createBackButton`, `createRightButton`). `GLESDemoController` `viewDidLoad` initializes ES 2.0 `EAGLContext` and `GLKView` (`setupContextAndRenderView`), builds the shader program (`compileAndLinkShader` -> `loadShaders:frag:` -> `compileShader:type:file:`), uploads cube geometry (`setupVectex`), uploads six cubemap textures (`setupCubeTexture`), and enters timer (`tick:`), pan (`gesture:`), and button (`click:`) driven `renderLayer` updates until `stopTime` or `dealloc`.

2. **Lesson 04 Encapsulated Sun-Earth-Moon Pipeline** (`04、渲染地日系统/GELS30Demo/demo/src/AppDelegate.m`, `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`):
   - `AppDelegate` instantiates `NewSceneViewController` inside a hidden-bar `UINavigationController` (commented code preserves direct `GLESDemoController` startup).
   - When `EarthMoonVC` loads: `BaseOpenGLVC` `viewDidLoad` invokes `setupContextAndRenderView` (ES 3.0 + raw `CAEAGLLayer`), `setupRenderBuffer`, and `setupFrameBuffer`. `EarthMoonVC` `viewDidLoad` then calls `compileAndLinkShader:fragFile:`, `setupVBO`, `setupTexture:textTure:` for `"sun.jpg"` and `"Earth512x256.jpg"`, executes an initial `renderLayer`, and schedules `myTimer` targeting `tick:`.

3. **Lesson 04 Interactive Camera Pipeline** (`04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm`):
   - Configures an ES 3.0 `GLKView` with RGBA8888 color and 24-bit depth (`setupContextAndRenderView`), loads sphere VBOs (`setupVectex`), decodes Sun, Earth, and Moon textures (`setupTexture:textTure:`), and updates `camera` (`KXCamera`) via `panAction:` and `changeCamer:` alongside `tick:` animation frames.

4. **ARKit and Tutorial App Flows**:
   - `AR-solar-system-main/ARSolarPlay/main.m` boots `AppDelegate` into `ViewController` and `SCNViewController` for SceneKit plus ARKit planetary rendering.
   - `ARKit/ARKit.by.Tutorials.3rd.code/13-locations-beacons/final/RazeAd/app/AppDelegate.swift` (`AppDelegate.application`) sets global `UINavigationBar.appearance().barTintColor` to `UIColor(white: 0.1294, alpha: 1.0)` and requests `[.sound, .alert, .badge]` notification authorization via `UNUserNotificationCenter.current()`.

## 5. Core Data Models, Schemas, and State

All applications are stateless on disk with respect to relational schemas; runtime state consists of OpenGL ES GPU resource handles, vertex buffer memory layouts, orbital kinematic angles, camera transforms, and UIKit authorization switches.

| Owner Class and Module | State Fields | Types | Invariants and Lifecycle |
| --- | --- | --- | --- |
| `AppDelegate` (`03` and `04` `GELS30Demo`) | `window`, `rootvc` | `UIWindow *`, `UINavigationController *` | Strong references retained for application lifetime; `window` uses portrait screen bounds |
| `RootViewController` (`03、渲染正方体/GELS30Demo/demo/src/RootViewController.m`) | `_switchCam`, `_switchMic`, `_switchAlbum` | `UISwitch *` (3 instances) | Reflect live `AVCaptureDevice` video, audio, and `PHPhotoLibrary` status; all 3 must be `YES` for `onStartupAction:` |
| `BaseOpenGLVC` (`04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.h`, `BaseOpenGLVC.m`) | `mContext`, `myProgram`, `depthRenderbuffer`, `renderBuffer`, `myColorFrameBuffer`, `myEagLayer` | `EAGLContext *`, `GLuint` (4 handles), `CAEAGLLayer *` | `mContext` and `myProgram` are `readonly` publicly; buffers must be freed in `destoryRenderAndFrameBuffer` |
| `EarthMoonVC` (`04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`) | `sunRotationAngleDegrees`, `earthRotationAngleDegrees`, `moonRotationAngleDegrees`, `attrVertBuffer`, `ballNormalBuffer`, `attrTextureBuffer`, `sunTexture`, `earthTexture`, `myTimer` | `GLfloat` (3), `GLuint` (5), `NSTimer *` | Three non-interleaved `GL_ARRAY_BUFFER` VBOs uploaded with `GL_DYNAMIC_DRAW`; two 512x256 RGBA textures |
| `GLESDemoController` (`03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm`) | `renderView`, `myTimer`, `mContext`, `myEagLayer`, `myProgram` | `GLKView *`, `NSTimer *`, `EAGLContext *`, `CAEAGLLayer *`, `GLuint` | ES 2.0 context bound to `GLKView` (`GLKViewDrawableColorFormatRGBA8888`) |
| `GLESDemoController` (`04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm`) | Above fields plus `sunRotationAngleDegrees`, `earthRotationAngleDegrees`, `moonRotationAngleDegrees`, `camerDegrees`, `camerYDegrees`, `attrTextureBuffer`, `attrBuffer`, `vertexNormalBuffer`, `sunTexture`, `earthTexture`, `moonTexture`, `camera` | `GLfloat` (5), `GLuint` (6), `KXCamera *` | ES 3.0 context with 24-bit depth (`GLKViewDrawableDepthFormat24`); C++ `KXCamera` pointer owned for controller lifetime |
| `NativeRender` (`03` and `04` `NativeRender.h`) | C++ render engine bridge class | `class NativeRender` | Links STL containers (`string`, `map`, `list`, `vector`) and in Lesson 04 native `Engine`, `OpenGLES`, `NewScene`, and `GLKit` |

### GPU Buffer and Texture Memory Schemas

```c
// Lesson 03 Interleaved Cube VBO (GLESDemoController.mm setupVectex)
// 8 vertices (front z=+1 indices 0..3, back z=-1 indices 4..7)
// Stride = 9 * sizeof(GLfloat) = 36 bytes
struct CubeVertex {
    GLfloat position[3];       // offset  0 bytes: (x, y, z) in {-1.0, +1.0}^3
    GLfloat positionColor[3];  // offset 12 bytes: (r, g, b) RGB float color
    GLfloat textCoordinate[3]; // offset 24 bytes: (s, t, p) 3D cubemap lookup vector
};

// Lesson 04 Split Sphere VBOs (EarthMoonVC.m setupVBO)
// Separate GL_ARRAY_BUFFER objects created with GL_DYNAMIC_DRAW:
//   attrVertBuffer    <- ballVerts     (3 floats per vertex position)
//   ballNormalBuffer  <- ballNormals   (3 floats per vertex normal)
//   attrTextureBuffer <- ballTexCoords (2 floats per UV texture coordinate)

// Lesson 04 Fixed 2D Texture Decode Buffer (EarthMoonVC.m & GLESDemoController.mm)
// width = 512, height = 256, bytes_per_pixel = 4 (RGBA8888 premultiplied last)
// bytes_per_row = 2048, total_allocation = 524,288 bytes (calloc zero-initialized)
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository exposes no HTTP routes, RPC services, WebSocket endpoints, or CLI flags. All external contracts are native Objective-C, C++, and Swift APIs, UIKit gesture and button actions, GLSL shader interfaces, and iOS system authorization protocols.

### Programmatic Class and Function Interfaces

| Module Path | Symbol Signature | Behavioral Contract |
| --- | --- | --- |
| `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.h` | `- (void)compileAndLinkShader:(NSString *)vertFile fragFile:(NSString *)fragFile` | Compiles vertex and fragment shaders from file paths, attaches and links `myProgram`, logs link failures |
| `04、渲染地日系统/GELS30Demo/demo/src/BaseViewController.h` | `- (void)rightAction:(id)sender` | Public subclass hook triggered by custom right navigation bar button (`"nav_downBtn"`) |
| `03、渲染正方体/GELS30Demo/demo/src/BaseViewController.m` | `- (void)backAction:(id)sender`, `-(UIStatusBarStyle)statusBarStyle`, `-(BOOL)enablePopGesture` | Pops current controller from `navigationController` and exposes status bar and interactive pop configuration |
| `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm` | `- (GLuint)loadShaders:(NSString *)vert frag:(NSString *)frag`, `- (void)compileShader:(GLuint *)shader type:(GLenum)type file:(NSString *)file` | Creates OpenGL ES program, compiles individual shader stages from UTF-8 files, deletes temporary shader handles |
| `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m` | `- (void)setupVBO`, `- (void)setupTexture:(NSString *)fileName textTure:(GLuint *)textTure`, `- (void)renderLayer` | Uploads `ball` mesh VBOs, decodes 512x256 RGBA image into OpenGL texture handle, draws frame |
| `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm` | `- (void)panAction:(UIPanGestureRecognizer *)gesture`, `- (void)changeCamer:(UIButton *)sender`, `- (void)metaData` | Maps touch pan gestures and directional buttons to `KXCamera` transforms and initializes scene metadata |
| `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/final/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift` | `public func delay(seconds: TimeInterval, completion: @escaping () -> Void)` | Dispatches `completion` onto `DispatchQueue.main` after `seconds` |
| `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/final/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift` | `public func random(min: CGFloat, max: CGFloat) -> CGFloat` | Returns uniform random `CGFloat` in `[min, max]` using `arc4random()` normalized by `Float(0xFFFFFFFF)` |

### UI Touch Controls and Action Dispatch

| Controller | Control Element | Selector and Dispatch Rule |
| --- | --- | --- |
| `BaseViewController` | Left 30x30 `UIButton` (`"nav_backBtn"`) | `UIControlEventTouchUpInside` -> `backAction:` -> `popViewControllerAnimated:YES` |
| `BaseViewController` | Right 30x30 `UIButton` (`"nav_downBtn"`) | `UIControlEventTouchUpInside` -> `rightAction:` (overridden by subclasses) |
| `RootViewController` | `_switchCam`, `_switchMic`, `_switchAlbum` | `onSwitchCamAction:`, `onSwitchMicAction:`, `onSwitchAlbumAction:` request iOS permissions and refresh switches on main thread |
| `RootViewController` | Startup button | `onStartupAction:` checks all 3 switches; alerts `"程序需要所有权限"` if incomplete, else pushes `GLESDemoController` |
| `GLESDemoController` (`03`) | `UIPanGestureRecognizer` and `UIButton` | `gesture:` adjusts cube orientation; `click:` handles toggle action; `stopTime` halts `myTimer` |
| `GLESDemoController` (`04`) | `UIPanGestureRecognizer` and tagged `UIButton` | `panAction:` rotates view; `changeCamer:` dispatches `sender.tag == 0` (`_camerYDegrees += 0.1`, `camera->move(KX_UPWARD, 0.1)`) and `sender.tag == 1` (`_camerYDegrees += 1`, `camera->move(KX_LEFT, 0.1)`) |

### GLSL Shader and Bundle Resource Contracts

| Resource or Binding | Exact Name | Consumer Modules |
| --- | --- | --- |
| Vertex and fragment bundle shaders | `"shaderv"` (type `"vsh"`), `"shaderf"` (type `"fsh"`) | `GLESDemoController.mm` (`03`), `EarthMoonVC.m` (`04`), `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader/shaderv.vsh`, `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader/shaderf.fsh` |
| Swift project shaders | `shaderv.glsl`, `shaderf.glsl` | `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/shaderv.glsl`, `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/shaderf.glsl` |
| Cubemap face textures | `"texture00.png"` through `"texture05.png"` (`@"texture0%@.png"`) | `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm` (`setupCubeTexture`) |
| Planetary equirectangular textures | `"sun.jpg"`, `"Earth512x256.jpg"` (plus Moon texture in `04` `GLESDemoController`) | `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm` |
| Vertex shader attribute bindings | `"position"`, `"positionColor"`, `"textCoordinate"` | `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm` (`renderLayer`) |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 OpenGL ES Context and Render Surface Initialization

The repository implements two distinct surface management strategies:
- **`GLKView` Managed Surface (`GLESDemoController.mm` in `03` and `04`)**: Allocates `EAGLContext` (`kEAGLRenderingAPIOpenGLES2` in Lesson 03; `kEAGLRenderingAPIOpenGLES3` in Lesson 04), calls `[EAGLContext setCurrentContext:self.mContext]`, instantiates `GLKView` sized to `self.view.bounds`, configures `GLKViewDrawableColorFormatRGBA8888` (and `GLKViewDrawableDepthFormat24` in Lesson 04), sets `renderView.delegate = self`, attaches it as a subview, and stores `(CAEAGLLayer *)renderView.layer` into `myEagLayer`.
- **Raw `CAEAGLLayer` Plus Custom FBO (`04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.m`)**: Allocates an ES 3.0 `EAGLContext`, instantiates a standalone `CAEAGLLayer` sized to `self.view.bounds` with `kEAGLDrawablePropertyRetainedBacking: @NO` and `kEAGLDrawablePropertyColorFormat: kEAGLColorFormatRGBA8`, adds it to `self.view.layer`, generates the color renderbuffer (`setupRenderBuffer`), binds the framebuffer (`setupFrameBuffer`), attaches `GL_COLOR_ATTACHMENT0`, queries `GL_RENDERBUFFER_WIDTH` and `GL_RENDERBUFFER_HEIGHT`, and allocates `_depthRenderbuffer` for depth testing.

### 7.2 Shader Compilation and Program Linking

Both `GLESDemoController` (`03`) and `BaseOpenGLVC` (`04`) follow the same compilation sequence, with a corrected status inspection required in clean reimplementations (see Section 8 for the original `BaseOpenGLVC` defect):

```c
GLuint buildProgram(const char *vertPath, const char *fragPath) {
    GLuint program = glCreateProgram();
    GLuint vertShader = compileStage(GL_VERTEX_SHADER, vertPath);
    GLuint fragShader = compileStage(GL_FRAGMENT_SHADER, fragPath);
    glAttachShader(program, vertShader);
    glAttachShader(program, fragShader);
    glDeleteShader(vertShader);
    glDeleteShader(fragShader);
    glLinkProgram(program);
    GLint linked = GL_FALSE;
    glGetProgramiv(program, GL_LINK_STATUS, &linked);
    if (linked == GL_FALSE) {
        GLchar log[256];
        glGetProgramInfoLog(program, sizeof(log), NULL, log);
        logError(log);
    }
    return program;
}
// compileStage loads UTF-8 file text -> glCreateShader -> glShaderSource
// -> glCompileShader -> glGetShaderiv(shader, GL_COMPILE_STATUS, &ok)
```

### 7.3 Texture Decoding and GPU Upload Pipelines

1. **6-Face Cubemap Loader (`setupCubeTexture` in `03` `GLESDemoController.mm`)**:
   - Binds `GL_TEXTURE_CUBE_MAP` (reimplementations should generate a non-zero ID with `glGenTextures`).
   - Loops `i` from `0` to `5`, formatting `"texture0%@.png"`, extracting `[UIImage imageNamed:fileName].CGImage`, decoding into RGBA byte buffers, and uploading each face to `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i` with linear filtering and clamp-to-edge wrapping.
2. **Planetary 2D Texture Loader (`setupTexture:textTure:` in `04` `EarthMoonVC.m` and `GLESDemoController.mm`)**:
   - Loads `CGImageRef` via `[UIImage imageNamed:fileName].CGImage`.
   - Allocates zeroed heap memory (`calloc(512 * 256 * 4, sizeof(GLubyte))`), creates a `CGBitmapContext` with dimensions `512` by `256`, 8 bits per component, `512 * 4` row bytes, `CGImageGetColorSpace(imageRef)`, and `kCGImageAlphaPremultipliedLast`.
   - Draws `imageRef` into the context, uploads pixels via `glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA, 512, 256, 0, GL_RGBA, GL_UNSIGNED_BYTE, spriteData)`, configures texture minification, magnification, and wrap parameters, releases `CGContextRef`, and frees `spriteData`.

### 7.4 Orbital Render Loop and Interactive Camera Control

```text
function renderFrame(controller):
    glClearColor(1.0, 1.0, 0.0, 1.0)
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glViewport(origin.x * scale, origin.y * scale, width * scale, height * scale)
    glUseProgram(myProgram)
    // Bind position, normal, and texture VBO attributes:
    //   Lesson 03: interleaved stride 9 * sizeof(GLfloat), offsets 0, 12, 24
    //   Lesson 04: attrVertBuffer, ballNormalBuffer, attrTextureBuffer
    // Compute projection and view matrices (GLESMath or XSMatrix + KXCamera)
    // For each celestial body (Sun, Earth, Moon):
    //   Compose hierarchical model transform from sunRotationAngleDegrees,
    //   earthRotationAngleDegrees, and moonRotationAngleDegrees
    //   Bind body texture (sunTexture, earthTexture, moonTexture) and draw
    presentRenderbuffer()

function onTimerTick():
    advance sunRotationAngleDegrees, earthRotationAngleDegrees, moonRotationAngleDegrees
    renderFrame(self)
```

Camera navigation in `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm` combines continuous touch rotation (`panAction:`) with discrete button stepping (`changeCamer:`), incrementing `_camerYDegrees` and invoking `camera->move(KX_UPWARD, 0.1)` for `tag == 0` and `camera->move(KX_LEFT, 0.1)` for `tag == 1` (with symmetric tags covering remaining axes).

### 7.5 Asynchronous Permission Synchronization and Playground Helpers

- **Permission State Machine (`03、渲染正方体/GELS30Demo/demo/src/RootViewController.m`)**: `viewDidAppear:` invokes `refreshRequiredPermissions`, synchronizing `_switchCam`, `_switchMic`, and `_switchAlbum` to `AVAuthorizationStatusAuthorized` and `PHAuthorizationStatusAuthorized`. Toggling any switch requests authorization asynchronously with a `__weak` to `__strong` self-capture guard and dispatches `refreshRequiredPermissions` back onto the main thread (`performSelectorOnMainThread:@selector(refreshRequiredPermissions) withObject:nil waitUntilDone:false`) to prevent retain cycles and off-main-thread UIKit mutations.
- **SpriteKit Timing and RNG (`SupportCode.swift`)**: `delay(seconds:completion:)` schedules work on `DispatchQueue.main.asyncAfter(deadline: .now() + seconds, execute: completion)`. `random(min:max:)` linearly interpolates `min` to `max` using `CGFloat(Float(arc4random()) / Float(0xFFFFFFFF)) * (max - min) + min`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Configuration Item | Source Location | Observed Value and Behavior |
| --- | --- | --- |
| App Target Metadata and Privacy Keys | `Info.plist` per Xcode target (e.g., `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader/Info.plist`, `01、DisplayImage/OpenGLDisplayImage/Info.plist`, `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04/Info.plist`, `AR-solar-system-main/ARSolarPlay/Info.plist`) | Bundle identifier, storyboard entry, and iOS usage descriptions for camera, microphone, and photo library |
| `CAEAGLLayer` Drawable Properties | `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.m` | `kEAGLDrawablePropertyRetainedBacking: @NO`, `kEAGLDrawablePropertyColorFormat: kEAGLColorFormatRGBA8` |
| `GLKView` Drawable Formats | `GLESDemoController.mm` (`03` and `04`) | Color `GLKViewDrawableColorFormatRGBA8888`; Lesson 04 adds `GLKViewDrawableDepthFormat24` |
| Texture Decode Resolution and Viewport Scale | `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm` | Hardcoded `width = 512`, `height = 256`; `scale = 1` in `EarthMoonVC` `renderLayer` |
| Navigation Bar Appearance | `BaseViewController.m` (`03`, `04`) and `RazeAd` Chapter 13 `AppDelegate.swift` | Transparent translucent bar (`clearColor`) in `GELS30Demo`; dark gray `UIColor(white: 0.1294, alpha: 1.0)` in `RazeAd` |
| Git Repository Attributes | `.gitignore`, `.gitattributes`, `ARKit/.gitattributes` | VCS ignore patterns and line-ending or LFS attribute rules |

### Error Taxonomy and Observed Defects to Correct on Reimplementation

| Failure Mode or Defect | Observed Source Behavior | Reimplementation Requirement |
| --- | --- | --- |
| Missing texture asset (`CGImageRef == nil`) | `setupCubeTexture` (`03`) and `setupTexture:textTure:` (`04`) log via `NSLog` and call `exit(1)` | Return a boolean or error code and substitute a fallback texture instead of terminating the app |
| `EAGLContext` initialization failure | Logs `"Failed to create ES context"` and continues executing GL calls | Guard and abort OpenGL setup cleanly when `mContext == nil` |
| FBO color attachment bug in `BaseOpenGLVC.m` | `setupFrameBuffer` passes framebuffer handle `buffer` instead of `renderBuffer` to `glFramebufferRenderbuffer` | Attach `self.renderBuffer` to `GL_COLOR_ATTACHMENT0` and verify `glCheckFramebufferStatus(GL_FRAMEBUFFER) == GL_FRAMEBUFFER_COMPLETE` |
| Shader compile log bug in `BaseOpenGLVC.m` | `compileShader:type:file:` calls `glGetProgramiv(*shader, GL_COMPILE_STATUS, ...)` and `glGetProgramInfoLog(self.myProgram, ...)` | Call `glGetShaderiv(*shader, GL_COMPILE_STATUS, &success)` and `glGetShaderInfoLog(*shader, sizeof(messages), NULL, messages)` |
| Default cubemap texture ID in `03` `GLESDemoController.mm` | `setupCubeTexture` calls `glBindTexture(GL_TEXTURE_CUBE_MAP, 0)` | Generate a dedicated handle via `glGenTextures(1, &cubeTex)` before binding |
| Integer timer division in `04` `EarthMoonVC.m` | `scheduledTimerWithTimeInterval:1/30` performs C integer division yielding `0` (clamped by `NSTimer` to 0.1 ms) | Use floating-point `1.0 / 30.0` or `CADisplayLink` synced to display refresh |
| Deprecated permission alert in `03` `RootViewController.m` | `onStartupAction:` uses deprecated `UIAlertView` | Replace with `UIAlertController` (`UIAlertControllerStyleAlert`) |

### Deployment Notes

Each subproject builds into a standalone `.app` bundle via Xcode. Pure OpenGL ES lessons compile for iOS Simulator and physical iOS devices (define `GLES_SILENCE_DEPRECATION` on iOS 12+ SDKs where OpenGL ES APIs are marked deprecated). ARKit targets (`ARSolarPlay`, `RazeAd`, `ARPokerDice`, `TinyToyTank`, `ARQuickLook`, `ARFunnyFace`) require provisioning and deployment to a physical iPhone 6s or newer running iOS 11.0+.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

Open any individual project file in Xcode (for example, `00、渲染三角形/DisplayImageUsingShader/DisplayImageUsingShader.xcodeproj/project.pbxproj`, `01、DisplayImage/OpenGLDisplayImage.xcodeproj/project.pbxproj`, `01、DisplayImageUsingShader/DisplayImageUsingShader/DisplayImageUsingShader.xcodeproj/project.pbxproj`, `03、渲染正方体/OpenGL ES-04（正方体）/OpenGL ES-04.xcodeproj/project.pbxproj`, or `AR-solar-system-main/ARSolarPlay.xcodeproj/project.pbxproj`), or build from each project's containing directory on macOS:

```sh
# Inspect available targets and schemes inside a project directory
xcodebuild -project OpenGLDisplayImage.xcodeproj -list

# Build an OpenGL ES sample for iOS Simulator (silencing OpenGL ES deprecation warnings)
xcodebuild -project OpenGLDisplayImage.xcodeproj -scheme OpenGLDisplayImage \
  -sdk iphonesimulator GCC_PREPROCESSOR_DEFINITIONS='GLES_SILENCE_DEPRECATION=1' build

# Build the ARKit solar system project for an iOS device (requires signing team)
xcodebuild -project ARSolarPlay.xcodeproj -scheme ARSolarPlay -sdk iphoneos build

# Run the Objective-C XCTest suite for Lesson 03 3D transformations
xcodebuild -project LearnOpenGLES.xcodeproj -scheme LearnOpenGLES \
  -sdk iphonesimulator test
```

The sole unit test file in the inspected repository tree is `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLESTests/LearnOpenGLESTests.m`.

### Ordered From-Scratch Reimplementation Steps

1. **Create Xcode iOS Targets and Assets**: Configure independent iOS targets with `UIKit`, `OpenGLES`, `GLKit`, `QuartzCore`, `CoreGraphics`, `AVFoundation`, `Photos`, `ARKit`, and `SceneKit`, adding required `Info.plist` camera, microphone, and photo library usage strings and image assets (`"nav_backBtn"`, `"nav_downBtn"`, `"texture00.png"` to `"texture05.png"`, `"sun.jpg"`, `"Earth512x256.jpg"`).
2. **Implement Math and Camera Primitives**: Implement 4x4 matrix helpers matching `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLES/Utils/GLESMath.c`, plus C++ `KXCamera` supporting `move(KX_UPWARD, delta)` and `move(KX_LEFT, delta)` along with `XSMatrix` and sphere mesh generators (`ball` and `sphere` vertex, normal, and UV arrays).
3. **Build Navigation Chrome and Permission Gate**: Implement `BaseViewController` (translucent transparent navigation bar, 30x30 left and right custom buttons) and `RootViewController` (async `AVCaptureDevice` and `PHPhotoLibrary` switches with main-thread refresh and startup gate).
4. **Implement Reusable OpenGL ES 3.0 Base Controller (`BaseOpenGLVC`)**: Set up ES 3.0 `EAGLContext`, non-retained RGBA8 `CAEAGLLayer`, color renderbuffer, depth renderbuffer, FBO attachment (using `renderBuffer`), `destoryRenderAndFrameBuffer`, and corrected `compileAndLinkShader:fragFile:` using `glGetShaderiv`.
5. **Implement Progressive OpenGL ES Renderers**: Build Lesson 00 and 01 2D shader quads (`shaderv.vsh`, `shaderf.fsh`), Lesson 03 8-vertex interleaved cubemap cube (`GLESDemoController` and Swift `DDView` with `shaderv.glsl`, `shaderf.glsl`), and Lesson 04 and 05 Sun-Earth-Moon orbital simulation (`EarthMoonVC` with `1.0 / 30.0` timer interval and interactive `GLESDemoController` with 24-bit depth and `KXCamera`).
6. **Add C++ Engine Bridge and ARKit Projects**: Implement `NativeRender` bridging `NewSceneViewController`, build `ARSolarPlay` (`ViewController` and `SCNViewController`) for SceneKit plus ARKit planetary orbits, and recreate `SupportCode.swift` (`delay`, `random`) and notification-enabled `RazeAd` `AppDelegate`.
7. **Verify**: Compile all targets for `iphonesimulator` and `iphoneos`, execute `XCTest` cases modeled on `03、渲染正方体/Tutorial03-三维变换/LearnOpenGLESTests/LearnOpenGLESTests.m`, and validate shader linking, FBO completeness, texture loading, and gesture-driven camera movement on device.

### Grounded Source Provenance

- **Inspected READMEs**: `README.md`, `AR-solar-system-main/README.md`, `AR-solar-system-main/ARSolarPlay/README.md`.
- **Inspected Core Source Modules**: `03、渲染正方体/GELS30Demo/demo/src/AppDelegate.h`, `03、渲染正方体/GELS30Demo/demo/src/AppDelegate.m`, `03、渲染正方体/GELS30Demo/demo/src/BaseViewController.h`, `03、渲染正方体/GELS30Demo/demo/src/BaseViewController.m`, `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.h`, `03、渲染正方体/GELS30Demo/demo/src/GLESDemoController.mm`, `03、渲染正方体/GELS30Demo/demo/src/NativeRender.h`, `03、渲染正方体/GELS30Demo/demo/src/RootViewController.h`, `03、渲染正方体/GELS30Demo/demo/src/RootViewController.m`, `03、渲染正方体/GELS30Demo/demo/src/main.m`, `04、渲染地日系统/GELS30Demo/demo/src/AppDelegate.h`, `04、渲染地日系统/GELS30Demo/demo/src/AppDelegate.m`, `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.h`, `04、渲染地日系统/GELS30Demo/demo/src/BaseOpenGLVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/BaseViewController.h`, `04、渲染地日系统/GELS30Demo/demo/src/BaseViewController.m`, `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.h`, `04、渲染地日系统/GELS30Demo/demo/src/EarthMoonVC.m`, `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.h`, `04、渲染地日系统/GELS30Demo/demo/src/GLESDemoController.mm`, `04、渲染地日系统/GELS30Demo/demo/src/IOSUtils.h`, `04、渲染地日系统/GELS30Demo/demo/src/IOSUtils.m`, `04、渲染地日系统/GELS30Demo/demo/src/NativeRender.h`, `04、渲染地日系统/GELS30Demo/demo/src/NativeRender.mm`, `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/challenge1/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift`, `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/challenge2/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift`, `ARKit/2D.Apple.Games.by.Tutorials.2016.12.Code/08-beginning-physics/final/SpriteKitPhysicsTest.playground/Sources/SupportCode.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/10-detecting-placeholders/final/RazeAd/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/10-detecting-placeholders/starter/RazeAd/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/11-user-interaction/final/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/11-user-interaction/starter/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/12-more-user-interaction/final/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/12-more-user-interaction/starter/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/13-locations-beacons/final/RazeAd/app/AppDelegate.swift`, `ARKit/ARKit.by.Tutorials.3rd.code/13-locations-beacons/starter/RazeAd/app/AppDelegate.swift`.
- **Grounded Symbols Referenced**: `delay`, `random`, `AppDelegate`, `AppDelegate.application`, `application`, `applicationWillResignActive`, `applicationDidEnterBackground`, `applicationWillEnterForeground`, `applicationDidBecomeActive`, `applicationWillTerminate`, `viewDidLoad`, `viewWillAppear`, `createBackButton`, `createRightButton`, `backAction`, `rightAction`, `statusBarStyle`, `enablePopGesture`, `dealloc`, `GLKView`, `NSTimer`, `EAGLContext`, `CAEAGLLayer`, `GLuint`, `GLfloat`, `tick`, `gesture`, `click`, `stopTime`, `setupContextAndRenderView`, `setupCubeTexture`, `setupVectex`, `renderLayer`, `loadShaders`, `compileShader`, `compileAndLinkShader`, `NativeRender`, `UISwitch`, `viewDidAppear`, `refreshRequiredPermissions`, `onSwitchCamAction`, `onSwitchMicAction`, `onSwitchAlbumAction`, `onStartupAction`, `setupRenderBuffer`, `setupFrameBuffer`, `destoryRenderAndFrameBuffer`, `setupVBO`, `setupTexture`, `KXCamera`, `panAction`, `changeCamer`, `metaData`.