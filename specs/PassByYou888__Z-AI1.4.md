# PassByYou888/Z-AI1.4 — Reimplementation Specification

- **Rank**: 22
- **Repository**: `PassByYou888/Z-AI1.4`
- **URL**: https://github.com/PassByYou888/Z-AI1.4
- **Commit / Snapshot**: `29bce544c530d4c685141cb90c03f0d3d22f2554` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Z-AI V1.4 (`README.md`) is an Object Pascal artificial intelligence modeling, computer vision, graphics rasterization, storage, and distributed networking SDK representing a near-complete architectural refactor over the 1.3 series. It solves the end-to-end engineering problem of building native Pascal AI recognition pipelines—primarily object detection, object classification, and scene classification—supported by high-throughput data, rendering, and server subsystems.

Core capabilities documented across `README.md`, `source/CrossSocket/README.md`, `source/Synapse.FPC/README.txt`, and the core `PasAI` units include:

- **AI Algorithm Support and Sample Database**: Multithreaded, TB-scale program-level sample storage structures (sample chains and sample-chain matrices) designed for tens of thousands to millions of 720p and 1080p images, backed by roughly 20 to 30 modeling tools and nearly 150 demonstrations without artificial modeling caps.
- **ZDB2 Custom Storage Engine**: Block space-table management and threaded storage engines designed for custom database workloads at datacenter scale.
- **ZNet and C4 Server Architecture**: Multi-service backend mesh (`C4`, `ZDB2`, `BigList`, and `Core`) over `p2pVM` virtualized sockets, plus CrossSocket and Synapse transport layers.
- **DrawEngine (DE) and AGG 2D Vector Rasterizer**: Renderer-agnostic graphics middleware with anti-aliased vector geometry, alpha masking, curves, filters, particle effects, motion scheduling, and dual-thread command queues.
- **Native Cryptography**: Pure Pascal AES-128, AES-192, and AES-256 block and stream ciphers (`source/PasAI.AES.pas`).

**Explicit Non-Goals**: As stated in `README.md`, the open-source release intentionally excludes commercial application-landing frameworks, proprietary platformization layers, base infrastructure scaffolding, and end-to-end production deployment documentation.

## 2. Tech Stack, Runtime, and Dependencies

The repository contains 2,895 total files (2,701 filtered source and configuration files) totaling roughly 56.59 MB of source code under the MIT license: Object Pascal dominates (55,899,618 bytes across 996 units), supplemented by C (441,890 bytes across 22 files), C++ (195,691 bytes), and Assembly (7 files).

| Layer | Technology or Target | Constraints and Role | Grounded Source |
| :--- | :--- | :--- | :--- |
| Primary Compiler | Embarcadero Delphi XE10.4.2 and XE11.3 | Verified across all six demo and tool workspaces and six compute targets | `README.md` |
| Secondary Compiler | Free Pascal Compiler (FPC) | Compiles all platform-neutral top-level `PasAI` units; platform subdirectories excluded | `README.md` |
| UI and Renderer Host | FireMonkey (FMX) | Cross-platform desktop, Android (`FMXNativeActivity`), and macOS rendering output interface for DrawEngine | `README.md`, `AI-demo/_125_C4_For_Android_HelloWorld/AndroidManifest.template.xml` |
| CPU Compute Targets | `x86`, `x64`, `MKL64` | Native 32-bit, 64-bit, and Intel MKL 64-bit accelerated builds | `README.md` |
| GPU Compute Targets | `CUDA10`, `CUDA11`, `CUDA12` | External NVIDIA CUDA compute engine binaries overlaid at deployment | `README.md` |
| Async Sockets | CrossSocket (Delphi 10.2 Tokyo+) | Requires generics and anonymous methods; IOCP (Windows), KQUEUE (macOS, iOS), EPOLL (Linux, Android) | `source/CrossSocket/README.md` |
| Sync Sockets | Synapse (`BLCKSOCK`) | Synchronous Winsock and FPC-compatible blocking socket library | `source/Synapse.FPC/README.txt` |
| Mobile Graphics | Android NDK + OpenGL ES 2.0 | Mandatory `glEsVersion="0x00020000"` feature declaration in FMX manifests | `Net-C4-Demo/14.C4_For_Android_HelloWorld/AndroidManifest.template.xml` |
| Media Demo Bindings | FFmpeg and BASS | Referenced by the integrated video and audio playback demo form | `AI-demo/_112_ffmpeg_and_bass_VideoPlayer/ffmpeg_and_bass_VideoPlayerFrm.pas` |

## 3. Architecture, Directory Layout, and Module Structure

Z-AI V1.4 follows a five-tier modular architecture separating platform-neutral Pascal computation units from platform-bound socket drivers, distributed service configurations, and interactive FMX demonstrations:

1. **Foundation and Cryptography Tier**: Pointer-safe primitive types, POD memory containers, and AES block and stream encryption.
2. **2D Vector Rasterization and DrawEngine Tier**: Anti-Grain Geometry (AGG) vertex-source pipeline, geometric converters, alpha masks, gamma LUTs, color space converters, blur, and image filters, wrapped by DrawEngine's multi-threaded command queue and scene renderer.
3. **Storage and AI Sample Database Tier**: ZDB2 space-table and threaded block storage engine, JSON database wrapper, ordered structures, and program-level AI sample-chain data structures.
4. **Networking and C4 Distributed Service Tier**: CrossSocket asynchronous multiplexers, Synapse synchronous sockets, `p2pVM` communication layer, and C4 dependency-routed service nodes.
5. **Tools and Demonstration Tier**: Delphi project groups, console thread benchmarks, FMX demonstration forms, mobile manifest templates, and service configurations.

| Subsystem | Representative Grounded Files | Architectural Responsibility |
| :--- | :--- | :--- |
| Cryptography | `source/PasAI.AES.pas` | AES-128, AES-192, AES-256 key schedules, block cipher, ECB and CBC stream encryption and decryption |
| AGG Foundations and POD Storage | `source/PasAI.Agg.Basics.pas`, `source/PasAI.Agg.Array_LIB.pas`, `source/PasAI.Agg.BitsetIterator.pas`, `source/PasAI.Agg.BoundingRect.pas`, `source/PasAI.Agg.Control.pas` | 64-bit safe pointer records, integer byte views, geometric value records, gamma base interface, contiguous and chunked POD containers, bitset iteration, bounding-box calculation |
| AGG Vertex Sources | `source/PasAI.Agg.Arc.pas`, `source/PasAI.Agg.BezierArc.pas`, `source/PasAI.Agg.ArrowHead.pas`, `source/PasAI.Agg.BSpline.pas`, `source/PasAI.Agg.Curves.pas`, `source/PasAI.Agg.DdaLine.pas`, `source/PasAI.Agg.Ellipse.pas`, `source/PasAI.Agg.EllipseBresenham.pas` | Parametric vertex generators for arcs, cubic Bezier and SVG arcs, arrow markers, B-splines, curves, DDA lines, and ellipses |
| AGG Vertex Converters | `source/PasAI.Agg.ConvAdaptorVcgen.pas`, `source/PasAI.Agg.ConvAdaptorVpgen.pas`, `source/PasAI.Agg.ConvBSpline.pas`, `source/PasAI.Agg.ConvClipPolygon.pas`, `source/PasAI.Agg.ConvClipPolyline.pas`, `source/PasAI.Agg.ConvConcat.pas`, `source/PasAI.Agg.ConvContour.pas`, `source/PasAI.Agg.ConvCurve.pas`, `source/PasAI.Agg.ConvDash.pas`, `source/PasAI.Agg.ConvMarker.pas`, `source/PasAI.Agg.ConvMarkerAdaptor.pas`, `source/PasAI.Agg.ConvSegmentator.pas`, `source/PasAI.Agg.ConvShortenPath.pas`, `source/PasAI.Agg.ConvSmoothPoly.pas`, `source/PasAI.Agg.ConvStroke.pas`, `source/PasAI.Agg.ConvTransform.pas`, `source/PasAI.Agg.ClipLiangBarsky.pas` | Composable vertex pipeline stages: VCGen and VPGen adaptors, polygon and polyline clipping, Liang-Barsky clipping, stroking, dashing, contouring, affine transforms, smoothing, shortening, segmentation, concatenation, and marker placement |
| AGG Pixel, Mask, and Filter Pipeline | `source/PasAI.Agg.AlphaMaskUnpacked8.pas`, `source/PasAI.Agg.Blur.pas`, `source/PasAI.Agg.Color32.pas`, `source/PasAI.Agg.ColorConversion.pas`, `source/PasAI.Agg.GammaFunctions.pas`, `source/PasAI.Agg.GammaLUT.pas`, `source/PasAI.Agg.GradientLut.pas`, `source/PasAI.Agg.ImageFilters.pas` | Unpacked 8-bit clipped and unclipped alpha masks, 32-bit color math and format conversions, gamma and gradient lookup tables, image resampling filters, and blur passes |
| Socket Transports | `source/CrossSocket/README.md`, `source/Synapse.FPC/README.txt` | Cross-platform zero-copy async sockets (IOCP, KQUEUE, EPOLL) and synchronous FPC-compatible sockets (`BLCKSOCK`) |
| C4 Cluster Configs and Tools | `Net-AdvanceDemo/DocUserDBDemo/_1_Base_For_MyCustomService.conf`, `Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf`, `Net-AdvanceDemo/DocUserDBDemo/_3_User_Login.conf`, `tools/zTranslateBaiduService/zTranslate.conf` | INI node definitions for C4 base DP coordinator, custom dependent service, client login, and Baidu translation tool service |
| Packaging Manifests | `AI-demo/_125_C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `AI-demo/_126_Android_Test_For_Learn/AndroidManifest.template.xml`, `AI-demo/_90_BuildInPictureDriver/AndroidManifest.template.xml`, `Net-C4-Demo/14.C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `Net-Examples/28.ChatHome/Entitlement.TemplateOSX32.xml`, `Net-Examples/28.ChatHome/info.plist.TemplateOSX.xml` | Android FMX NativeActivity templates and macOS OSX32 sandbox entitlement and property list templates |
| Demo Workspace and Forms | `AI-demo/ZAI-Demo.groupproj`, `AI-demo/_114_OrderStructForThread/_114_OrderStructForThread.dpr`, plus 16 form units listed in Section 9 | Interactive tests covering rendering, particles, animation, face alignment, video playback, real-time encoding, ZDB2, metrics, memory hooks, IO threads, and event bridging |

## 4. Entry Points and Execution Flow

Z-AI V1.4 exposes four operational entry patterns rather than a single monolithic executable:

1. **Delphi Demo Workspace and Program Entry Points**:
   - `AI-demo/ZAI-Demo.groupproj` aggregates the demonstration projects for IDE or MSBuild compilation.
   - `AI-demo/_114_OrderStructForThread/_114_OrderStructForThread.dpr` serves as a standalone Delphi program entry point exercising thread-safe ordered data structures.
   - Sixteen FMX GUI forms execute focused subsystems: parallel rendering (`AI-demo/_100_ParallelGranularityRendering/ParallelGranularityRenderingFrm.pas`), IO thread monitoring (`AI-demo/_101_IOThread/IOThreadViewerFrm.pas`), ZDB2 core and throughput testing (`AI-demo/_102_ZDB2CoreTest/ZDB2CoreTestFrm.pas`, `AI-demo/_103_ZDBPerfTest/ZDBPerfTestFrm.pas`, `AI-demo/_117_ZDB2_Json_DB/_117_ZDB2_Json_DB_Frm.pas`), metrics (`AI-demo/_104_ZMetric/ZMetricFrm.pas`), memory allocator hooking (`AI-demo/_105_MemoryManagerAPIHook/MHMainFrm.pas`), event bridge internet client (`AI-demo/_106_AdvanceEventBridgeService/3.InternetCli/CardFrm.pas`), face alignment (`AI-demo/_10_Face-Alignment/Face_AlignmentFrm.pas`), text, particle, layout, and sequence animation rendering (`AI-demo/_109_BulletText/BulletTextFrm.pas`, `AI-demo/_110_ParticleRender/ParticleRenderFrm.pas`, `AI-demo/_111_LayoutRender/LayourRenderFrm.pas`, `AI-demo/_115_SequenceAnimation/SqeurnceAniFrm.pas`), video playback (`AI-demo/_112_ffmpeg_and_bass_VideoPlayer/ffmpeg_and_bass_VideoPlayerFrm.pas`), ordered structures (`AI-demo/_113_OrderStruct/OrderStructFrm.pas`), and real-time data frame encoding (`AI-demo/_116_RealtimeDataFrameEncoder/RealtimeDataFrameEncoderFrm.pas`).

2. **Mobile Native Activity Bootstrap**:
   - Android targets (`AI-demo/_125_C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `AI-demo/_126_Android_Test_For_Learn/AndroidManifest.template.xml`, `AI-demo/_90_BuildInPictureDriver/AndroidManifest.template.xml`, `Net-C4-Demo/14.C4_For_Android_HelloWorld/AndroidManifest.template.xml`) launch `com.embarcadero.firemonkey.FMXNativeActivity` in `singleTask` mode, resolving the compiled Pascal native library via `android.app.lib_name` (`%libNameValue%`) with OpenGL ES 2.0 required.

3. **C4 Multi-Node Service Mesh Boot Sequence**:
   - **Stage 1 (Coordinator Node)**: Load `Net-AdvanceDemo/DocUserDBDemo/_1_Base_For_MyCustomService.conf`, bind listening socket on `0.0.0.0:9199`, advertise `127.0.0.1:9199`, and expose dependency token `DP`.
   - **Stage 2 (Custom Worker Service)**: Load `Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf`, join coordinator at `127.0.0.1:9199`, declare upstream requirements `DP|UserDB|Log`, listen on `0.0.0.0:9193`, and publish service tokens `MyC4|MyC4_Test`.
   - **Stage 3 (Client Session)**: Load `Net-AdvanceDemo/DocUserDBDemo/_3_User_Login.conf` and connect to `127.0.0.1:9199` for service discovery and authentication routing.

4. **Embedded Library Call Flow**:
   - **Graphics Pipeline**: Construct a vertex source (`TAggArc`, `TAggBezierArc`, `TAggArrowHead`), chain zero or more `PasAI.Agg.Conv*` converters, call `Rewind(PathID)`, pull vertices via `Vertex(x, y)` until `CAggPathCmdStop`, optionally modulate coverage through `TAggCustomAlphaMask`, and submit rendering commands into DrawEngine's asynchronous queue.
   - **Crypto Pipeline**: Expand a raw key with `ExpandAESKeyForEncryption` or `ExpandAESKeyForDecryption`, then stream bytes from `Source: TCore_Stream` to `Dest: TCore_Stream` via ECB or CBC routines.

## 5. Core Data Models, Schemas, and State

### 5.1 Cryptographic Types (`source/PasAI.AES.pas`)

| Type Identifier | Logical Width and Semantics | Usage Invariant |
| :--- | :--- | :--- |
| `TAESKey128`, `TAESKey192`, `TAESKey256` | Fixed byte arrays of 16, 24, and 32 bytes | Raw user cipher keys passed by `const` reference |
| `TAESExpandedKey128`, `TAESExpandedKey192`, `TAESExpandedKey256` | Precomputed round key schedules for 10, 12, and 14 rounds | Encryption schedules require transformation via `ExpandAESKeyForDecryption` before calling `DecryptAES` |
| `TAESBuffer` | Fixed 16-byte (128-bit) AES state block | Used for `InBuf`, `OutBuf`, and CBC `InitVector` |
| `TCore_Stream` | Core stream abstraction | Sequential byte source and destination for ECB and CBC stream ciphers with `Count: Cardinal` |

### 5.2 AGG Primitive Records and Container Hierarchy (`source/PasAI.Agg.Basics.pas`, `source/PasAI.Agg.Array_LIB.pas`)

- **Bit-Level Access Records**: `TInt16uAccess`, `TInt32Access`, `TInt32Int8uAccess`, `TInt32uAccess`, and `TInt64uAccess` provide variant byte and word views over fixed-width integers.
- **Architecture-Safe Pointer Record**: `TNativePointer` encapsulates pointer arithmetic safely across 32-bit and 64-bit address spaces, eliminating 32-bit `longint` pointer-cast truncation.
- **Geometry Records**: `TPointDouble` (with `class operator Equal` and `class operator NotEqual`), `TPointInteger`, `TRectDouble`, and `TRectInteger`, each paired with overloaded constructor functions (`PointDouble`, `PointInteger`, `RectDouble`, `RectInteger`).
- **Gamma Interface**: `TAggGamma` defines virtual abstract forward (`GetDir(Value: Cardinal): Cardinal`) and inverse (`GetInv(Value: Cardinal): Cardinal`) transfer mappings.
- **POD Container Hierarchy** (`TAggCustomArray` base):
  - `TAggRangeAdaptor`: Zero-copy subrange view (`Start`, `ASize`) over an existing `TAggCustomArray`.
  - `TAggPodArrayAdaptor`: Non-owning wrapper over an external raw `Pointer` buffer with stride `Entry`.
  - `TAggPodAutoArray`: Fixed-capacity owned contiguous POD buffer allocated at construction and freed in `Destroy`.
  - `TAggPodArray` (alias `TAggPodVector`): Dynamically resizable contiguous POD vector supporting `Allocate(ASize, ExtraTail)`, `Resize`, `Capacity(Cap, ExtraTail)`, `Zero`, `Add`, and raw `Data` pointer access.
  - `TAggPodDeque` (alias `TAggPodBVector`): Non-contiguous chunked POD array allocating fixed power-of-two blocks (`1 shl S`). Existing element addresses remain stable during growth because blocks are never reallocated; iteration must use indexed `ArrayOperator` or block cursors rather than linear pointer increments.

### 5.3 Alpha Mask, Vertex Source, and Spline State Models

```pascal
{ Core AGG interface contracts grounded in source/PasAI.Agg.*.pas }
TAggCustomAlphaMask = class
  procedure Attach(RenderingBuffer: TAggRenderingBuffer); virtual; abstract;
  function MaskFunction: TAggFuncMaskCalculate; virtual; abstract;
  function Pixel(x, y: Integer): Int8u; virtual; abstract;
  function CombinePixel(x, y: Integer; val: Int8u): Int8u; virtual; abstract;
  procedure FillHSpan(x, y: Integer; Dst: PInt8u; NumPixel: Integer); virtual; abstract;
  procedure CombineHSpan(x, y: Integer; Dst: PInt8u; NumPixel: Integer); virtual; abstract;
  procedure FillVSpan(x, y: Integer; Dst: PInt8u; NumPixel: Integer); virtual; abstract;
  procedure CombineVSpan(x, y: Integer; Dst: PInt8u; NumPixel: Integer); virtual; abstract;
end;

TAggArc = class(TAggCustomVertexSource)
  { State: fx, fy, FRadius: TPointDouble, FScale, FAngle, FEnd, FDeltaAngle, FCounterClockWise, FPathCmd }
  procedure Init(x, y, RX, RY, a1, a2: Double; Ccw: Boolean = True);
  procedure Rewind(PathID: Cardinal); override;
  function Vertex(x, y: PDouble): Cardinal; override;
  property ApproximationScale: Double read FScale write SetApproximationScale;
end;

TAggBezierArc = class(TAggCustomVertexSource)
  function GetVertices: PDoubleMatrix2x6;
  function GetNumVertices: Cardinal;
  procedure Init(x, y, RX, RY, startAngle, SweepAngle: Double);
  property NumVertices: Cardinal read GetNumVertices;
end;
```

- **Channel-Specialized Alpha Masks** (`source/PasAI.Agg.AlphaMaskUnpacked8.pas`): `TAggAlphaMaskUnpacked8` stores `AStep` (pixel byte stride, default `1`), `AOffset` (channel byte offset, default `0`), `TAggRenderingBuffer`, and `TAggFuncMaskCalculate`. Ten concrete subclasses bind standard pixel layouts: `TAggAlphaMaskGray8` (step 1, offset 0), `TAggAlphaMaskRgb24Red`, `TAggAlphaMaskRgb24Green`, `TAggAlphaMaskRgb24Blue` (step 3, offsets 0, 1, 2), `TAggAlphaMaskBgr24Red`, `TAggAlphaMaskBgr24Green`, `TAggAlphaMaskBgr24Blue` (step 3, offsets 2, 1, 0), and `TAggAlphaMaskRgba32Red`, `TAggAlphaMaskRgba32Green`, `TAggAlphaMaskRgba32Blue` (step 4, offsets 0, 1, 2). `TAggAlphaMaskNoClipUnpack8` and `TAggAlphaMaskNoClipGray8` provide matching unchecked fast paths.
- **Arrow Marker State** (`source/PasAI.Agg.ArrowHead.pas`): `TAggArrowHead` inherits `TAggVertexSource`, holding boolean flags `HasHead` (`FHeadFlag`) and `HasTail` (`FTailFlag`) plus four scalar profile parameters `(d1, d2, d3, d4)` each for head and tail geometry.
- **Spline State** (`source/PasAI.Agg.BSpline.pas`): `TAggBSpline` holds capacity `Max`, active point count `Num`, monotonically ordered `(x, y)` abscissa and ordinate arrays, solved second-derivative coefficients computed by `Prepare`, and a last-matched interval index for `GetStateful`.
- **Storage and AI Sample Models** (`README.md`): ZDB2 organizes persistent storage via a block space table tracking allocation, mutation, and reclamation of variable data blocks under a threaded storage engine. The AI database overlays sample-chain lists and sample-chain matrices across DFE, ZDB1, and ZDB2 backends so model-agnostic sample metadata and raw media frames scale to terabytes.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Z-AI V1.4 exposes native Pascal unit APIs, INI-configured C4 cluster socket bindings, and transport-level network protocols rather than a standalone REST web service or CLI argument parser.

### 6.1 Cryptographic API Surface (`source/PasAI.AES.pas`)

| Procedure Family | Key Variants | Parameters and Behavior |
| :--- | :--- | :--- |
| `ExpandAESKeyForEncryption` | 128, 192, 256 | `(const Key; var ExpandedKey)` — expands raw key into round keys |
| `ExpandAESKeyForDecryption` | 128, 192, 256 | `(var ExpandedKey)` in-place transform or `(const Key; var ExpandedKey)` direct expansion |
| `EncryptAES` | 128, 192, 256 | `(const InBuf: TAESBuffer; const Key: TAESExpandedKey*; var OutBuf: TAESBuffer)` — single 16-byte block |
| `DecryptAES` | 128, 192, 256 | `(const InBuf: TAESBuffer; const Key: TAESExpandedKey*; var OutBuf: TAESBuffer)` — single 16-byte block |
| `EncryptAESStreamECB` | 128, 192, 256 (raw or expanded) | `(Source: TCore_Stream; Count: Cardinal; const Key; Dest: TCore_Stream)` — 6 overloads |
| `DecryptAESStreamECB` | 128, 192, 256 (raw or expanded) | `(Source: TCore_Stream; Count: Cardinal; const Key; Dest: TCore_Stream)` — 6 overloads |
| `EncryptAESStreamCBC` | 128, 192, 256 (raw or expanded) | `(Source: TCore_Stream; Count: Cardinal; const Key; const InitVector: TAESBuffer; Dest: TCore_Stream)` — 6 overloads |
| `DecryptAESStreamCBC` | 128, 192, 256 (raw or expanded) | `(Source: TCore_Stream; Count: Cardinal; const Key; const InitVector: TAESBuffer; Dest: TCore_Stream)` — 6 overloads |

### 6.2 AGG Geometry, Container, and Spline API Surface

| Unit | Class or Symbol | Exact Public Method Signatures |
| :--- | :--- | :--- |
| `source/PasAI.Agg.Array_LIB.pas` | `TAggCustomArray` | `GetSize: Cardinal`, `GetEntry: Cardinal`, `ArrayOperator(index: Cardinal): Pointer`, `at(index: Cardinal): Pointer` |
| `source/PasAI.Agg.Array_LIB.pas` | `TAggPodArray` | `Create(EntrySize: Cardinal)`, `Create(EntrySize, ASize: Cardinal)`, `Allocate(ASize: Cardinal; ExtraTail: Cardinal = 0)`, `Resize(NewSize: Cardinal)`, `Capacity(Cap, ExtraTail: Cardinal)`, `Zero`, `Add(Value: Pointer)`, `Data: Pointer` |
| `source/PasAI.Agg.Array_LIB.pas` | `TAggPodDeque` | `GetDataPointer: Pointer`, `FreeBlocks`, `AllocateBlock(nb: Cardinal)`, `GetSize: Cardinal` |
| `source/PasAI.Agg.ArrowHead.pas` | `TAggArrowHead` | `Head`, `NoHead`, `Tail`, `NoTail`, `SetHead(d1, d2, d3, d4: Double)`, `SetTail(d1, d2, d3, d4: Double)`, `Rewind(PathID: Cardinal)`, `Vertex(x, y: PDouble): Cardinal` |
| `source/PasAI.Agg.BezierArc.pas` | `TAggBezierArcSvg` | `Create(x1, y1, RX, RY, angle: Double; LargeArcFlag, SweepFlag: Boolean; x2, y2: Double)`, `Init(x0, y0, RX, RY, angle: Double; LargeArcFlag, SweepFlag: Boolean; x2, y2: Double)` |
| `source/PasAI.Agg.BSpline.pas` | `TAggBSpline` | `Init(Max: Integer)`, `Init(Num: Integer; x, y: PDouble)`, `Init(Num: Integer; Points: PPointDouble)`, `AddPoint(x, y: Double)`, `Prepare`, `Get(x: Double): Double`, `GetStateful(x: Double): Double` |

### 6.3 Network Endpoints, Service Mesh Contracts, and Transport Protocols

| Protocol or Node | Endpoint or Binding | Wire and Configuration Contract | Grounded Source |
| :--- | :--- | :--- | :--- |
| C4 Base DP Coordinator | Listen `0.0.0.0:9199`, advertise `127.0.0.1:9199` | Exposes `ServiceDependEdit=DP`, joins `127.0.0.1:9199`, `DependEdit=DP` | `Net-AdvanceDemo/DocUserDBDemo/_1_Base_For_MyCustomService.conf` |
| C4 Custom Service Node | Listen `0.0.0.0:9193`, advertise `127.0.0.1:9193` | Joins `127.0.0.1:9199`, requires `DependEdit=DP\|UserDB\|Log`, exposes `ServiceDependEdit=MyC4\|MyC4_Test` | `Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf` |
| C4 Client Login Node | Connects to `127.0.0.1:9199` | Minimal `[Main]` join tuple (`JoinHostEdit`, `JoinPortEdit`) | `Net-AdvanceDemo/DocUserDBDemo/_3_User_Login.conf` |
| CrossSocket Async IO | IPv4 and IPv6 TCP, HTTP, HTTPS | Zero-copy socket buffers over IOCP, KQUEUE, and EPOLL event loops | `source/CrossSocket/README.md` |
| Synapse Sync IO | Winsock and POSIX sockets | Synchronous blocking socket classes imported via `uses BLCKSOCK` | `source/Synapse.FPC/README.txt` |

```ini
; Canonical C4 service configuration schema (Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf)
[Sys]
Quiet=False
SafeCheckTime=60000
PhysicsReconnectionDelayTime=5
UpdateServiceInfoDelayTime=1000
PhysicsServiceTimeout=300000
PhysicsTunnelTimeout=300000
KillIDCFaultTimeout=3600000

[Main]
JoinHostEdit=127.0.0.1
JoinPortEdit=9199
DependEdit=DP|UserDB|Log
ServListeningIPEdit=0.0.0.0
ServIPEdit=127.0.0.1
ServPortEdit=9193
ServiceDependEdit=MyC4|MyC4_Test
```

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 AES Block and Stream Cipher Pipeline (`source/PasAI.AES.pas`)

1. **Key Expansion**: `ExpandAESKeyForEncryption` derives the round-key schedule for 128-bit (10 rounds), 192-bit (12 rounds), or 256-bit (14 rounds) Rijndael keys. `ExpandAESKeyForDecryption` either transforms an already-expanded encryption schedule in place (applying inverse MixColumns to interior round keys) or expands directly from a raw key before transforming.
2. **Block Cipher**: `EncryptAES` executes AddRoundKey, `Nr - 1` standard rounds (SubBytes, ShiftRows, MixColumns, AddRoundKey), and the final round omitting MixColumns. `DecryptAES` executes the equivalent inverse cipher using the decryption key schedule.
3. **ECB Stream Mode**: `EncryptAESStreamECB` and `DecryptAESStreamECB` read `Count` bytes in 16-byte `TAESBuffer` chunks from `Source: TCore_Stream`, transform each block independently using the expanded key (expanding raw keys once before the loop), and write each resulting block to `Dest: TCore_Stream`.
4. **CBC Stream Mode**: `EncryptAESStreamCBC` initializes the chaining register `Prev := InitVector`, XORs each plaintext block with `Prev`, encrypts with `EncryptAES`, writes ciphertext to `Dest`, and sets `Prev := CipherBlock`. `DecryptAESStreamCBC` preserves each incoming ciphertext block, decrypts it with `DecryptAES`, XORs with `Prev`, writes plaintext to `Dest`, and advances `Prev` to the saved ciphertext block.

### 7.2 Elliptical Arc and SVG Bezier Arc Tessellation (`source/PasAI.Agg.Arc.pas`, `source/PasAI.Agg.BezierArc.pas`)

`TAggArc` approximates an ellipse `(fx, fy, FRadius.x, FRadius.y)` between angles `a1` and `a2` with bounded chord error controlled by `FScale`:

```pascal
{ Grounded control flow for TAggArc.Normalize and TAggArc.Vertex }
procedure NormalizeArc(a1, a2: Double; Ccw: Boolean);
var RA: Double;
begin
  RA := (Abs(FRadius.x) + Abs(FRadius.y)) * 0.5;
  FDeltaAngle := ArcCos(RA / (RA + 0.125 / FScale)) * 2.0;
  if not Ccw then begin
    while a2 > a1 do a2 := a2 - 2.0 * Pi;
    FDeltaAngle := -FDeltaAngle;
  end else
    while a2 < a1 do a2 := a2 + 2.0 * Pi;
  FStart := a1; FEnd := a2; FCounterClockWise := Ccw;
end;

function EmitArcVertex(x, y: PDouble): Cardinal;
var Pnt: TPointDouble;
begin
  if IsStop(FPathCmd) then Exit(CAggPathCmdStop);
  if (FAngle < FEnd - FDeltaAngle * 0.25) <> FCounterClockWise then begin
    SinCos(FEnd, Pnt.y, Pnt.x);
    x^ := fx + Pnt.x * FRadius.x; y^ := fy + Pnt.y * FRadius.y;
    FPathCmd := CAggPathCmdStop; Exit(CAggPathCmdLineTo);
  end;
  SinCos(FAngle, Pnt.y, Pnt.x);
  x^ := fx + Pnt.x * FRadius.x; y^ := fy + Pnt.y * FRadius.y;
  FAngle := FAngle + FDeltaAngle;
  Result := FPathCmd; FPathCmd := CAggPathCmdLineTo;
end;
```

- **Cubic Bezier Arcs**: `TAggBezierArc.Init` splits `SweepAngle` into 1 to 4 cubic Bezier segments (each at most 90 degrees), storing control points in a fixed vertex buffer exposed through `GetVertices: PDoubleMatrix2x6` and `GetNumVertices`. `Rewind` resets the vertex cursor and `Vertex` emits `MoveTo` followed by `Curve4` vertices until `CAggPathCmdStop`.
- **SVG Arcs**: `TAggBezierArcSvg.Init` implements the SVG 1.1 endpoint-to-center parameterization: rotate the midpoint difference by `-angle`, scale radii upward if `(x'^2 / rx^2) + (y'^2 / ry^2) > 1`, select center sign from `LargeArcFlag <> SweepFlag`, compute `startAngle` and `SweepAngle`, generate Bezier vertices via `TAggBezierArc.Init`, and rotate control points back by `+angle`.

### 7.3 Arrow Marker Generation and Cubic B-Spline Interpolation (`source/PasAI.Agg.ArrowHead.pas`, `source/PasAI.Agg.BSpline.pas`)

- **`TAggArrowHead`**: `Rewind(PathID)` selects tail geometry for `PathID = 0` (active only when `HasTail` is true) and head geometry for `PathID = 1` (active only when `HasHead` is true). `SetHead(d1, d2, d3, d4)` and `SetTail(d1, d2, d3, d4)` define the polygon vertex offsets emitted sequentially by `Vertex(x, y)` as `MoveTo`, `LineTo` vertices, `EndPoly` close flags, and `CAggPathCmdStop`.
- **`TAggBSpline`**:
  1. Populate sorted knots via `Init(Num, x, y)`, `Init(Num, Points)`, or incremental `AddPoint(x, y)` up to capacity `Max`.
  2. Call `Prepare` to solve the natural cubic spline tridiagonal system for second-derivative weights at interior knots.
  3. Query `Get(x)`: if `x <= x[0]`, return `ExtrapolationLeft(x)` (linear tangent extension); if `x >= x[Num - 1]`, return `ExtrapolationRight(x)`; otherwise locate interval `i` via `BSearch(n, x, x0, i)` and evaluate `Interpolation(x, i)`.
  4. Query `GetStateful(x)`: reuse the cached interval index `FLastIdx` by stepping forward or backward before falling back to `BSearch`, giving O(1) amortized lookup for monotonic scanline queries.

### 7.4 Alpha Mask Span Compositing and Chunked POD Storage

- **`TAggAlphaMaskUnpacked8`**: Maps pixel coordinate `(x, y)` to rendering-buffer row `y` at byte offset `x * AStep + AOffset`, passes the byte pointer to `MaskFunction` (`TAggFuncMaskCalculate`), and either writes coverage (`FillHSpan`, `FillVSpan`) or multiplies existing destination coverage (`CombinePixel`, `CombineHSpan`, `CombineVSpan`, normalizing by 255). Out-of-bounds coordinates clip safely to zero coverage in `TAggAlphaMaskUnpacked8`, while `TAggAlphaMaskNoClipUnpack8` omits bounds checks for pre-clipped spans.
- **`TAggPodDeque`**: Computes chunk index `nb := index shr BlockShift` and intra-block offset `index and BlockMask` over power-of-two blocks allocated on demand via `AllocateBlock(nb)`, releasing all blocks in `FreeBlocks`.

### 7.5 DrawEngine Rendering, ZDB2 Storage, and ZNet Concurrency Rules

- **DrawEngine Command Queue (`README.md`)**: Separates high-level scene and primitive draw recording (`DrawInScene`, styled text, wireframe primitives, particles, motion engine) from physical output presentation across at least two threads. When a hardware renderer (such as FMX) is attached, image and primitive commands dispatch to the GPU renderer; without an output interface, DrawEngine executes purely through its software AGG rasterizer.
- **ZNet Threading Policy (`README.md`)**: Server handlers operate in a threaded execution model where any request exceeding 100 ms of processing latency is offloaded onto worker threads to avoid stalling network IO multiplexers.
- **CrossSocket Zero-Copy Event Loops (`source/CrossSocket/README.md`)**: Dispatches socket completion events through IOCP on Windows, KQUEUE on macOS and iOS, and EPOLL on Linux and Android without intermediate buffer copies.
- **ZDB2 Threaded Engine (`README.md`)**: Couples the block space-table allocator with thread-safe concurrent storage workers, sustaining cluster-scale continuous ingestion without restarts.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Keys and Manifest Macros

| Section or File | Key or Macro | Default or Observed Value | Operational Effect |
| :--- | :--- | :--- | :--- |
| `[Sys]` (`_1_Base_For_MyCustomService.conf`, `_2_MyCustomService.conf`) | `Quiet` | `False` | Suppresses verbose console or UI status output when `True` |
| `[Sys]` | `SafeCheckTime` | `60000` | Periodic cluster health verification interval (ms) |
| `[Sys]` | `PhysicsReconnectionDelayTime` | `5` | Delay before reconnecting a dropped physical C4 link |
| `[Sys]` | `UpdateServiceInfoDelayTime` | `1000` | Service topology heartbeat and metadata broadcast interval (ms) |
| `[Sys]` | `PhysicsServiceTimeout` | `300000` | Service-level RPC and liveness timeout (5 minutes) |
| `[Sys]` | `PhysicsTunnelTimeout` | `300000` | Underlying physical tunnel idle or stall timeout (5 minutes) |
| `[Sys]` | `KillIDCFaultTimeout` | `3600000` | Hard fault eviction threshold for unresponsive datacenter nodes (1 hour) |
| `[Main]` (`_1_*`, `_2_*`, `_3_*`) | `JoinHostEdit`, `JoinPortEdit` | `127.0.0.1`, `9199` | Coordinator address and port to join |
| `[Main]` | `DependEdit`, `ServiceDependEdit` | `DP`, `DP\|UserDB\|Log`, `MyC4\|MyC4_Test` | Pipe-delimited required upstream services and exported local services |
| `[Main]` | `JoinAuto_CheckBox`, `JoinMinWorkload_CheckBox` | `False`, `False` | Automatic cluster join and minimum-workload node selection flags |
| `[Main]` | `ServListeningIPEdit`, `ServIPEdit`, `ServPortEdit` | `0.0.0.0`, `127.0.0.1`, `9199` or `9193` | Bind interface, advertised host IP, and listening port |
| `tools/zTranslateBaiduService/zTranslate.conf` | Translation service config | External Baidu service config | Configures the bundled translation utility service |
| Android Manifest Templates | `%package%`, `%minSdkVersion%`, `%targetSdkVersion%`, `%libNameValue%` | IDE-substituted at build | Controls APK identity, SDK bounds, and FMX native library loading |
| `Net-Examples/28.ChatHome/Entitlement.TemplateOSX32.xml` | `<%appSandboxKeys%>` | IDE-substituted plist dict | Injects macOS application sandbox entitlements |

### 8.2 Error Handling, Edge Cases, and Deployment Constraints

- **64-Bit Pointer Safety**: All AGG address calculations must use `TNativePointer` (`source/PasAI.Agg.Basics.pas`) rather than 32-bit integer casts to prevent access violations on `x64`, `MKL64`, and CUDA 64-bit targets.
- **Geometry Boundary Conditions**: `TAggArc.Vertex` snaps the final vertex exactly to `FEnd` whenever remaining angular distance falls within `FDeltaAngle * 0.25`, preventing overshoot or missing endpoints caused by floating-point drift. `TAggBSpline` delegates out-of-domain queries cleanly to `ExtrapolationLeft` and `ExtrapolationRight`.
- **Android Storage Flag Divergence**: `AI-demo/_125_C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `AI-demo/_126_Android_Test_For_Learn/AndroidManifest.template.xml`, and `Net-C4-Demo/14.C4_For_Android_HelloWorld/AndroidManifest.template.xml` set `android:requestLegacyExternalStorage="true"`, whereas `AI-demo/_90_BuildInPictureDriver/AndroidManifest.template.xml` omits it; preserve this flag when accessing legacy shared storage on Android 10+.
- **CrossSocket Platform Limits (`source/CrossSocket/README.md`)**: Windows exceeds 100,000 concurrent connections only after increasing OS ephemeral port registry limits; macOS caps near 32,000 connections even after raising file descriptor limits; iOS exhibits connection instability beyond 80 simultaneous sockets; Android hits file descriptor ceilings near 450 connections; Ubuntu desktop builds exhibit a reported `AnsiString` memory leak requiring profiling on Linux servers.
- **Runtime Data and Compute Engine Overlay Order (`README.md`)**: When deploying AI demonstration binaries, unpack the runtime data package first and overlay the target compute engine binaries (`x86`, `x64`, `MKL64`, `CUDA10`, `CUDA11`, or `CUDA12`) second; reversing this order yields undefined runtime failures.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Verification Workflows

- **Delphi Full Build (Windows, macOS, Android, iOS)**: Open `AI-demo/ZAI-Demo.groupproj` in Delphi XE10.4.2 or XE11.3, add the top-level Pascal unit path (`source/PasAI.AES.pas` location) and CrossSocket unit path to the project search path, select one of the six verified architectures (`x86`, `x64`, `MKL64`, `CUDA10`, `CUDA11`, `CUDA12`), and compile all projects.
- **FPC Core Library Verification**: Compile top-level platform-independent units (`source/PasAI.AES.pas` and `source/PasAI.Agg.*.pas`) directly with Free Pascal; use Synapse (`BLCKSOCK` documented in `source/Synapse.FPC/README.txt`) instead of CrossSocket when targeting FPC.
- **Cluster Integration Run**: Start the base DP coordinator using `Net-AdvanceDemo/DocUserDBDemo/_1_Base_For_MyCustomService.conf` (port `9199`), launch the dependent service using `Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf` (port `9193`), then connect clients with `Net-AdvanceDemo/DocUserDBDemo/_3_User_Login.conf`.
- **Verification Harnesses**: Exercise storage correctness and throughput via `AI-demo/_102_ZDB2CoreTest/ZDB2CoreTestFrm.pas`, `AI-demo/_103_ZDBPerfTest/ZDBPerfTestFrm.pas`, and `AI-demo/_117_ZDB2_Json_DB/_117_ZDB2_Json_DB_Frm.pas`; validate concurrency and metrics via `AI-demo/_114_OrderStructForThread/_114_OrderStructForThread.dpr`, `AI-demo/_101_IOThread/IOThreadViewerFrm.pas`, `AI-demo/_104_ZMetric/ZMetricFrm.pas`, and `AI-demo/_105_MemoryManagerAPIHook/MHMainFrm.pas`; validate rendering and CV via `AI-demo/_100_ParallelGranularityRendering/ParallelGranularityRenderingFrm.pas`, `AI-demo/_110_ParticleRender/ParticleRenderFrm.pas`, and `AI-demo/_10_Face-Alignment/Face_AlignmentFrm.pas`.

### 9.2 Ordered Clean-Room Reimplementation Steps

1. **Primitive Types and POD Containers**: Reimplement `source/PasAI.Agg.Basics.pas` (`TNativePointer`, integer access records, `TPointDouble`, `TAggGamma`) and `source/PasAI.Agg.Array_LIB.pas` (`TAggCustomArray`, `TAggPodArray`, `TAggPodDeque`).
2. **AES Stream and Block Cipher**: Reimplement `source/PasAI.AES.pas` with NIST FIPS-197 test vectors covering 128, 192, and 256-bit keys across ECB and CBC `TCore_Stream` routines.
3. **AGG Vector Pipeline and Alpha Masks**: Reimplement `TAggArc`, `TAggBezierArc`, `TAggBezierArcSvg`, `TAggArrowHead`, `TAggBSpline`, the `PasAI.Agg.Conv*` converter chain, and `TAggAlphaMaskUnpacked8` channel subclasses with golden pixel-diff tests.
4. **DrawEngine Middleware**: Implement the dual-thread command queue, scene transform manager (`DrawInScene`), particle and motion subsystems, software AGG fallback, and pluggable hardware renderer adapter.
5. **ZDB2 Storage and AI Sample Database**: Build the block space-table allocator, concurrent threaded storage workers, JSON document store wrapper, and program-level sample-chain matrix structures.
6. **Transport and C4 Mesh**: Implement platform socket multiplexers (IOCP, KQUEUE, EPOLL), blocking FPC fallback, `p2pVM` framing, and the INI-configured C4 service registry with dependency resolution (`DependEdit`, `ServiceDependEdit`) and >100 ms thread offload.
7. **AI Demos and Deployment Packaging**: Wire the compute backend adapters (`x86`, `x64`, `MKL64`, `CUDA10`, `CUDA11`, `CUDA12`), FMX demo forms, and Android and macOS manifest templates.

### Grounded Source Provenance

- **Documentation**: `README.md`, `source/CrossSocket/README.md`, `source/Synapse.FPC/README.txt`.
- **Deeply Inspected Core Pascal Modules and Key Symbols**:
  - `source/PasAI.AES.pas`: `PasAI.AES`, `ExpandAESKeyForEncryption`, `ExpandAESKeyForDecryption`, `EncryptAES`, `DecryptAES`, `EncryptAESStreamECB`, `DecryptAESStreamECB`, `EncryptAESStreamCBC`, `DecryptAESStreamCBC`.
  - `source/PasAI.Agg.Basics.pas`: `PasAI.Agg.Basics`, `TInt16uAccess`, `TInt32Access`, `TInt32Int8uAccess`, `TInt32uAccess`, `TInt64uAccess`, `TNativePointer`, `TAggGamma`, `GetDir`, `GetInv`, `TPointDouble`.
  - `source/PasAI.Agg.Array_LIB.pas`: `PasAI.Agg.Array_LIB`, `TAggCustomArray`, `GetSize`, `GetEntry`, `ArrayOperator`, `at`, `TAggRangeAdaptor`, `TAggPodArrayAdaptor`, `TAggPodAutoArray`, `TAggPodArray`, `Allocate`, `Resize`, `Capacity`, `Zero`, `Add`, `Data`, `TAggPodDeque`, `GetDataPointer`, `FreeBlocks`.
  - `source/PasAI.Agg.AlphaMaskUnpacked8.pas`: `PasAI.Agg.AlphaMaskUnpacked8`, `TAggCustomAlphaMask`, `Attach`, `MaskFunction`, `Pixel`, `CombinePixel`, `FillHSpan`, `CombineHSpan`, `FillVSpan`, `CombineVSpan`, `TAggAlphaMaskUnpacked8`, `TAggAlphaMaskGray8`, `TAggAlphaMaskRgb24Red`, `TAggAlphaMaskRgb24Green`, `TAggAlphaMaskRgb24Blue`, `TAggAlphaMaskBgr24Red`, `TAggAlphaMaskBgr24Green`, `TAggAlphaMaskBgr24Blue`, `TAggAlphaMaskRgba32Red`, `TAggAlphaMaskRgba32Green`, `TAggAlphaMaskRgba32Blue`.
  - `source/PasAI.Agg.Arc.pas`: `PasAI.Agg.Arc`, `TAggArc`, `SetApproximationScale`, `Normalize`, `Init`, `Rewind`, `Vertex`.
  - `source/PasAI.Agg.BezierArc.pas`: `PasAI.Agg.BezierArc`, `TAggBezierArc`, `GetVertices`, `GetNumVertices`, `TAggBezierArcSvg`.
  - `source/PasAI.Agg.ArrowHead.pas`: `PasAI.Agg.ArrowHead`, `TAggArrowHead`, `Head`, `NoHead`, `Tail`, `NoTail`, `SetHead`, `SetTail`.
  - `source/PasAI.Agg.BSpline.pas`: `PasAI.Agg.BSpline`, `TAggBSpline`, `BSearch`, `ExtrapolationLeft`, `ExtrapolationRight`, `Interpolation`, `AddPoint`, `Prepare`.
- **Referenced AGG Pipeline Units**: `source/PasAI.Agg.BitsetIterator.pas`, `source/PasAI.Agg.Blur.pas`, `source/PasAI.Agg.BoundingRect.pas`, `source/PasAI.Agg.ClipLiangBarsky.pas`, `source/PasAI.Agg.Color32.pas`, `source/PasAI.Agg.ColorConversion.pas`, `source/PasAI.Agg.Control.pas`, `source/PasAI.Agg.ConvAdaptorVcgen.pas`, `source/PasAI.Agg.ConvAdaptorVpgen.pas`, `source/PasAI.Agg.ConvBSpline.pas`, `source/PasAI.Agg.ConvClipPolygon.pas`, `source/PasAI.Agg.ConvClipPolyline.pas`, `source/PasAI.Agg.ConvConcat.pas`, `source/PasAI.Agg.ConvContour.pas`, `source/PasAI.Agg.ConvCurve.pas`, `source/PasAI.Agg.ConvDash.pas`, `source/PasAI.Agg.ConvMarker.pas`, `source/PasAI.Agg.ConvMarkerAdaptor.pas`, `source/PasAI.Agg.ConvSegmentator.pas`, `source/PasAI.Agg.ConvShortenPath.pas`, `source/PasAI.Agg.ConvSmoothPoly.pas`, `source/PasAI.Agg.ConvStroke.pas`, `source/PasAI.Agg.ConvTransform.pas`, `source/PasAI.Agg.Curves.pas`, `source/PasAI.Agg.DdaLine.pas`, `source/PasAI.Agg.Ellipse.pas`, `source/PasAI.Agg.EllipseBresenham.pas`, `source/PasAI.Agg.GammaFunctions.pas`, `source/PasAI.Agg.GammaLUT.pas`, `source/PasAI.Agg.GradientLut.pas`, `source/PasAI.Agg.ImageFilters.pas`.
- **Inspected Configurations, Manifests, and Demo Entry Points**: `Net-AdvanceDemo/DocUserDBDemo/_1_Base_For_MyCustomService.conf`, `Net-AdvanceDemo/DocUserDBDemo/_2_MyCustomService.conf`, `Net-AdvanceDemo/DocUserDBDemo/_3_User_Login.conf`, `tools/zTranslateBaiduService/zTranslate.conf`, `AI-demo/_125_C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `AI-demo/_126_Android_Test_For_Learn/AndroidManifest.template.xml`, `AI-demo/_90_BuildInPictureDriver/AndroidManifest.template.xml`, `Net-C4-Demo/14.C4_For_Android_HelloWorld/AndroidManifest.template.xml`, `Net-Examples/28.ChatHome/Entitlement.TemplateOSX32.xml`, `Net-Examples/28.ChatHome/info.plist.TemplateOSX.xml`, `AI-demo/ZAI-Demo.groupproj`, `AI-demo/_114_OrderStructForThread/_114_OrderStructForThread.dpr`, `AI-demo/_100_ParallelGranularityRendering/ParallelGranularityRenderingFrm.pas`, `AI-demo/_101_IOThread/IOThreadViewerFrm.pas`, `AI-demo/_102_ZDB2CoreTest/ZDB2CoreTestFrm.pas`, `AI-demo/_103_ZDBPerfTest/ZDBPerfTestFrm.pas`, `AI-demo/_104_ZMetric/ZMetricFrm.pas`, `AI-demo/_105_MemoryManagerAPIHook/MHMainFrm.pas`, `AI-demo/_106_AdvanceEventBridgeService/3.InternetCli/CardFrm.pas`, `AI-demo/_109_BulletText/BulletTextFrm.pas`, `AI-demo/_10_Face-Alignment/Face_AlignmentFrm.pas`, `AI-demo/_110_ParticleRender/ParticleRenderFrm.pas`, `AI-demo/_111_LayoutRender/LayourRenderFrm.pas`, `AI-demo/_112_ffmpeg_and_bass_VideoPlayer/ffmpeg_and_bass_VideoPlayerFrm.pas`, `AI-demo/_113_OrderStruct/OrderStructFrm.pas`, `AI-demo/_115_SequenceAnimation/SqeurnceAniFrm.pas`, `AI-demo/_116_RealtimeDataFrameEncoder/RealtimeDataFrameEncoderFrm.pas`, `AI-demo/_117_ZDB2_Json_DB/_117_ZDB2_Json_DB_Frm.pas`.