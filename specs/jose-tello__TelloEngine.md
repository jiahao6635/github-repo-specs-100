# jose-tello/TelloEngine — Reimplementation Specification

- **Rank**: 34
- **Repository**: `jose-tello/TelloEngine`
- **URL**: https://github.com/jose-tello/TelloEngine
- **Commit / Snapshot**: `c1fe0eb1e8b5f8972052950ddf215ffff5941336` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

TelloEngine (solution target `OATelloEngine` in `AATelloEngine/OATelloEngine.sln`) is a native 3D game engine and interactive scene editor written in C++ and OpenGL. Originating as a university engine project (`README.txt`) and extended with thesis research on non-Euclidean spaces (`TFG/TXT/Ampliations.txt`, `TFG/Images/D1Deform(try3)/Tunnels1`), it provides an integrated desktop environment for authoring hierarchical 3D scenes, importing external assets, editing GLSL shaders live, running interactive game simulation loops, and demonstrating non-Euclidean portals, spatial aberrations, and procedural meshes.

**Core Capabilities:**
- Hierarchical `GameObject` and `Component` scene graph with viewport ray-picking, drag-and-drop reparenting, recursive deletion, and JSON scene persistence.
- Real-time OpenGL rendering with dynamic point lighting, customizable GLSL shader compilation, editable custom uniforms, multi-camera viewports, and debug frustum culling visualization.
- Reference-counted asset pipeline supporting host drag-and-drop ingestion of FBX models, PNG and DDS textures, and GLSL shader text files.
- Dockable Dear ImGui editor workspace with 3D `ImGuizmo` transform widgets and embedded syntax-highlighted shader editing.
- Specialized non-Euclidean components (`C_Portal`, `C_Aberration`, `C_ProceduralMesh`) supporting demo scenes with portal spaces and metric deformations.

**Explicit Scope and Non-Goals:**
- Targets 32-bit Windows (`Win32`) OpenGL desktop execution exclusively (`AATelloEngine/OATelloEngine.sln`).
- Excludes networking, HTTP or RPC servers, audio synthesis, embedded scripting runtimes, physics solvers, and automatic background filesystem watchers (asset indexes refresh only on explicit user action).

## 2. Tech Stack, Runtime, and Dependencies

The codebase consists predominantly of C++ (`6,038,217` bytes) and C (`3,963,009` bytes) with CMake scripts in third-party subtrees (`18,475` bytes), licensed under MIT (`LICENSE.txt`). The native build targets Microsoft Visual Studio Express 2013 (`Format Version 12.00`, `VisualStudioVersion = 12.0.31101.0`, `MinimumVisualStudioVersion = 10.0.40219.1`) in `Debug|Win32` and `Release|Win32` configurations (`AATelloEngine/OATelloEngine.sln`). All third-party libraries are vendored directly inside the `AATelloEngine` source tree.

| Dependency | Language | Engine Role | Grounded Path |
|---|---|---|---|
| SDL2 | C | OS window lifecycle, OpenGL context creation, input polling, drag-and-drop file events | `AATelloEngine/SDL/include/SDL.h` |
| GLEW | C | OpenGL extension loading and modern shader pipeline entry points | `AATelloEngine/Glew/include/eglew.h` |
| GLUT | C | Auxiliary OpenGL utility declarations | `AATelloEngine/glut/glut.h` |
| Dear ImGui | C++ | Dockable editor panels (`DockSpace`) and multi-viewport window rendering | `AATelloEngine/imgui/imconfig.h` |
| ImGuizmo | C++ | Interactive 3D translation, rotation, and scale viewport gizmos | `AATelloEngine/ImGuizmo/ImGuizmo.cpp` |
| ImGuiColorTextEdit | C++ | Embedded shader source editor with GLSL token highlighting | `AATelloEngine/ImGuiColorTextEdit/TextEditor.cpp` |
| Assimp | C++ and C | 3D model import (FBX and 40+ formats), post-processing, and scene export APIs | `AATelloEngine/Assimp/include/Importer.hpp` |
| DevIL | C | Image decoding for PNG, DDS, and TGA textures | `AATelloEngine/Devil/include/config.h` |
| MathGeoLib | C++ | Vectors, quaternions, matrices, bounding boxes, rays, and camera frustums | `AATelloEngine/MathGeoLib/include/MathBuildConfig.h` |
| PhysFS | C | Virtual filesystem abstraction for mounted assets and serialized library storage | `AATelloEngine/PhysFS/include/physfs.h` |
| Parson | C | Lightweight JSON parsing and serialization for engine config and scene files | `AATelloEngine/parson/parson.h` |

## 3. Architecture, Directory Layout, and Module Structure

TelloEngine follows a modular monolithic engine architecture orchestrated by `Application`, which owns subsystem modules (`M_*`), editor panels (`E_*`), rendering utilities, and the scene graph (`GameObject` trees composed of polymorphic `Component` subclasses `C_*`).

| Subsystem Layer | Responsibility | Grounded Paths |
|---|---|---|
| Entry & Lifecycle | Process state machine, global `LOG` and `TITLE` definitions, `UPDATE_STATUS`, subsystem orchestration | `AATelloEngine/Main.cpp`, `AATelloEngine/Application.h`, `AATelloEngine/Application.cpp`, `AATelloEngine/Globals.h` |
| Config & Rendering Primitives | Parson-backed JSON configuration wrapper, RGBA color math, reference grid, base scene lighting | `AATelloEngine/Config.h`, `AATelloEngine/Config.cpp`, `AATelloEngine/Color.h`, `AATelloEngine/Color.cpp`, `AATelloEngine/Grid.h`, `AATelloEngine/Grid.cpp`, `AATelloEngine/Light.h`, `AATelloEngine/Light.cpp` |
| Scene Graph Core | Hierarchical `GameObject` tree ownership, lifecycle hooks, abstract `Component` base contract | `AATelloEngine/GameObject.h`, `AATelloEngine/GameObject.cpp`, `AATelloEngine/Component.h`, `AATelloEngine/Component.cpp` |
| Standard ECS Components | Spatial transforms, GPU mesh binding, material textures and shaders, render cameras, point lights | `AATelloEngine/C_Transform.h`, `AATelloEngine/C_Transform.cpp`, `AATelloEngine/C_Mesh.h`, `AATelloEngine/C_Mesh.cpp`, `AATelloEngine/C_Material.h`, `AATelloEngine/C_Material.cpp`, `AATelloEngine/C_Camera.h`, `AATelloEngine/C_Camera.cpp`, `AATelloEngine/C_PointLight.h`, `AATelloEngine/C_PointLight.cpp` |
| Non-Euclidean & Procedural | Recursive portal pairs, metric spatial aberrations, runtime procedural mesh generation | `AATelloEngine/C_Portal.h`, `AATelloEngine/C_Portal.cpp`, `AATelloEngine/C_Aberration.h`, `AATelloEngine/C_Aberration.cpp`, `AATelloEngine/C_ProceduralMesh.h`, `AATelloEngine/C_ProceduralMesh.cpp` |
| Engine Modules & Editor UI | 3D editor navigation camera, Dear ImGui editor panel manager, base editor window interface | `AATelloEngine/M_Camera3D.h`, `AATelloEngine/M_Camera3D.cpp`, `AATelloEngine/M_Editor.cpp`, `AATelloEngine/E_Window.h`, `AATelloEngine/E_Window.cpp` |
| Build, Layouts & Assets | Visual Studio solution, default and runtime ImGui dock layouts, sample texture asset | `AATelloEngine/OATelloEngine.sln`, `AATelloEngine/imgui.ini`, `AATelloEngine/Game/imgui.ini`, `AATelloEngine/Game/Assets/building 01_c.tga` |
| Documentation & Thesis | Usage manual, MIT license, GitHub Pages site template, thesis notes, non-Euclidean deformation media | `README.txt`, `LICENSE.txt`, `docs/index.md`, `docs/_layouts/default.html`, `TFG/TXT/Ampliations.txt`, `TFG/Images/D1Deform(try3)/Tunnels1`, `.gitignore`, `.gitattributes` |

**Dependency Boundaries:**
- `AATelloEngine/Main.cpp` depends strictly on `AATelloEngine/Application.h`, `AATelloEngine/Globals.h`, and `AATelloEngine/SDL/include/SDL.h`, linking SDL2 static import libraries via MSVC `#pragma comment` directives.
- `GameObject` aggregates `Component` instances without cyclic ownership; every concrete component (`C_*`) interacts with `Application` subsystems for GPU allocation, camera registration, and asset reference counting.
- Asset ingestion isolates third-party representations (`Assimp::Importer` and `aiScene`, DevIL image buffers, Parson JSON nodes) inside import and serialization boundaries so runtime rendering consumes internal OpenGL resource handles and MathGeoLib primitives.

## 4. Entry Points and Execution Flow

The sole executable entry point is `int main(int argc, char ** argv)` in `AATelloEngine/Main.cpp`. It drives a deterministic five-state machine defined by `enum main_states` (`MAIN_CREATION`, `MAIN_START`, `MAIN_UPDATE`, `MAIN_FINISH`, `MAIN_EXIT`), returning `EXIT_SUCCESS` only after an orderly `UPDATE_STATUS::UPDATE_STOP` followed by a successful `App->CleanUp()`.

```cpp
enum main_states { MAIN_CREATION, MAIN_START, MAIN_UPDATE, MAIN_FINISH, MAIN_EXIT };

int main(int argc, char ** argv) {
    int main_return = EXIT_FAILURE;
    main_states state = MAIN_CREATION;
    Application* App = NULL;
    while (state != MAIN_EXIT) {
        switch (state) {
        case MAIN_CREATION: App = new Application(); state = MAIN_START; break;
        case MAIN_START:    state = App->Init() ? MAIN_UPDATE : MAIN_EXIT; break;
        case MAIN_UPDATE: {
            int r = (int)App->Update();
            if (r == (int)UPDATE_STATUS::UPDATE_ERROR) state = MAIN_EXIT;
            if (r == (int)UPDATE_STATUS::UPDATE_STOP)  state = MAIN_FINISH;
        } break;
        case MAIN_FINISH:
            if (App->CleanUp()) main_return = EXIT_SUCCESS;
            state = MAIN_EXIT;
            break;
        }
    }
    delete App;
    return main_return;
}
```

**End-to-End Lifecycle and Per-Frame Call Flow:**
1. **Creation (`MAIN_CREATION`)**: `Application` constructs all engine modules (`M_Camera3D`, `M_Editor`, window, input, filesystem, resource, scene, and renderer subsystems) and registers them in execution order.
2. **Startup (`MAIN_START` -> `App->Init()`)**: Initializes SDL2 video and OpenGL context, GLEW extensions, PhysFS virtual search paths, DevIL image subsystem, Dear ImGui docking context loading `AATelloEngine/imgui.ini` or `AATelloEngine/Game/imgui.ini`, default lit GLSL shader, and initial scene state.
3. **Frame Tick (`MAIN_UPDATE` -> `App->Update()`)**:
   - **Pre-Update**: Polls SDL2 input, window resize, quit, and OS file drop events; starts a new Dear ImGui frame and computes real and simulation frame deltas.
   - **Update**: Updates `M_Camera3D` navigation controls, advances game simulation time when playing or stepping, updates `GameObject` components (`C_Transform` hierarchy propagation, `C_ProceduralMesh` deformation, `C_PointLight` positions, `C_Aberration` parameters), and dispatches `M_Editor` panels (`E_Window` subclasses).
   - **Post-Update**: Executes frustum culling, renders the main `Scene` framebuffer (including `Grid`, lit meshes, `C_Portal` passes, and debug frustum overlays), renders each active `C_Camera` into its dedicated offscreen framebuffer, composites Dear ImGui windows and `ImGuizmo` overlays, updates multi-viewport platform windows, and swaps SDL OpenGL buffers.
4. **Shutdown (`MAIN_FINISH` -> `App->CleanUp()`)**: Releases OpenGL buffers, shaders, textures, reference-counted resources, ImGui context, DevIL, PhysFS, and SDL2 window in reverse initialization order.

## 5. Core Data Models, Schemas, and State

### Scene Graph and Component State

Every scene is a rooted tree of `GameObject` entities (`AATelloEngine/GameObject.h`). Each `GameObject` owns a unique identifier, display name, active toggle, parent pointer, ordered child vector, a mandatory `C_Transform`, zero or more typed `Component` instances (`AATelloEngine/Component.h`), and a cached world-space axis-aligned bounding box (AABB).

| Entity or Component | Core Fields and Types | State Invariants |
|---|---|---|
| `GameObject` | `uint32_t uid`, `string name`, `bool active`, `GameObject* parent`, `vector<GameObject*> children`, `vector<Component*> components`, `AABB world_aabb` | Acyclic tree rooted at scene root; deleting a node recursively deletes all descendants and decrements referenced asset counts |
| `C_Transform` | `float3 position`, `Quat rotation`, `float3 euler_deg`, `float3 scale`, `float4x4 local_matrix`, `float4x4 global_matrix`, `bool dirty` | Exactly one per `GameObject`; `global_matrix = parent.global_matrix * local_matrix`; reparenting preserves world pose |
| `C_Mesh` | `uint32_t mesh_resource_uid`, `bool show_normals`, `AABB local_aabb` | Binds GPU VBO, IBO, normal, and UV buffers via reference-counted mesh resource; `world_aabb` transforms `local_aabb` by `global_matrix` |
| `C_Material` | `uint32_t texture_uid`, `uint32_t shader_uid`, `Color tint`, `map<string, UniformValue> custom_uniforms` | When `shader_uid == 0`, renders with built-in default lit shader and blocks `Shader editor` launch until a shader asset is explicitly assigned |
| `C_Camera` | `Frustum frustum` (FOV, aspect, near, far), `uint32_t fbo_id`, `uint32_t color_tex_id`, `uint32_t depth_rbo_id`, `bool culling_enabled` | Renders scene into `color_tex_id` displayed in a `Camera` ImGui window; lowest hierarchy camera drives debug frustum culling |
| `C_PointLight` | `Color color` (`AATelloEngine/Color.h`), `float intensity`, `float constant`, `float linear`, `float quadratic` | World position sourced from owner `C_Transform`; synchronizes with `Light` (`AATelloEngine/Light.h`) and active shader lighting uniforms |
| `C_Portal` | `uint32_t linked_portal_uid`, `float2 portal_size`, `int max_recursion`, `bool clip_oblique` | Linked pair defines an isometric or scaled transition matrix between entry and exit frames for non-Euclidean rendering |
| `C_Aberration` | `int mode`, `float distortion_strength`, `float radius`, `float3 axis_weights` | Modulates vertex positions or shader distortion uniforms to create non-Euclidean space warps (`TFG/Images/D1Deform(try3)/Tunnels1`) |
| `C_ProceduralMesh` | `int generator_type`, `int subdivisions`, `float amplitude`, `uint32_t dynamic_vbo_id`, `bool rebuild_dirty` | Generates and uploads dynamic vertex and index geometry in memory without static FBX backing |

### Assimp Intermediate Asset Schema

Model imports pass through Assimp's in-memory scene representation (`AATelloEngine/Assimp/include/Importer.hpp`, `AATelloEngine/Assimp/include/mesh.h`, `AATelloEngine/Assimp/include/material.h`, `AATelloEngine/Assimp/include/anim.h`, `AATelloEngine/Assimp/include/camera.h`, `AATelloEngine/Assimp/include/light.h`, `AATelloEngine/Assimp/include/metadata.h`):
- **Geometry**: `aiScene` contains arrays of `aiMesh` (vertices, normals, tangents, bitangents, up to `AI_MAX_NUMBER_OF_TEXTURECOORDS` UV sets, vertex color sets, `aiFace` index lists, and skeletal `aiBone` records holding `aiVertexWeight` pairs and offset `aiMatrix4x4`).
- **Materials and Transforms**: `aiMaterial` stores typed `aiMaterialProperty` entries (`aiPropertyTypeInfo`), `aiUVTransform` (`mScaling`, `mRotation`), `aiTextureType`, `aiTextureMapMode`, `aiShadingMode`, and `aiBlendMode`, queried via `aiGetMaterialFloat` and `aiGetMaterialInteger`. Math types use `aiColor4t` (`aiColor4D`), `aiMatrix3x3t` (`aiMatrix3x3`), and `aiMatrix4x4t` (`aiMatrix4x4`).
- **Cameras, Lights, Animations, Metadata**: `aiCamera` (`mUp`, `mLookAt`, `mHorizontalFOV`, `mClipPlaneNear`, `mClipPlaneFar`, `mAspect`, `GetCameraMatrix`), `aiLight` (`aiLightSourceType`, attenuation, inner and outer cones), `aiAnimation` (`aiNodeAnim` with `aiVectorKey` and `aiQuatKey`, `aiMeshAnim` with `aiMeshKey`, `aiAnimBehaviour`), and strongly typed `aiMetadata` (`aiMetadataType`, `aiMetadataEntry`, `GetAiType`, `Set`, `Get`).

### Serialized Scene JSON Schema and Resource State

Scene persistence (`AATelloEngine/Config.h`, `AATelloEngine/parson/parson.h`) serializes the `GameObject` forest and component fields into a deterministic JSON document:

```json
{
  "scene_name": "NonEuclideanDemo",
  "game_objects": [
    {
      "uid": 1001,
      "parent_uid": 0,
      "name": "PortalEntry",
      "active": true,
      "components": [
        { "type": "TRANSFORM", "pos": [0.0, 1.5, -4.0], "rot": [0.0, 0.0, 0.0, 1.0], "scale": [1.0, 1.0, 1.0] },
        { "type": "MESH", "resource_uid": 5021 },
        { "type": "MATERIAL", "texture_uid": 6010, "shader_uid": 7004, "uniforms": { "uWarp": 0.45 } },
        { "type": "PORTAL", "linked_portal_uid": 1002, "max_recursion": 4 }
      ]
    }
  ]
}
```

**Global Runtime State Invariants:**
- **Resource Reference Counting**: Every loaded mesh, texture, and shader resource stores `uint32_t uid`, `string asset_path`, `string library_path`, and `uint32_t ref_count`. Reference counts increment when bound to `C_Mesh` or `C_Material`, decrement on replacement or `GameObject` deletion, and release GPU objects when `ref_count` reaches `0`. Current counts are inspectable in `Application state`.
- **Simulation Clocks**: Engine real-time clock (`real_time`, `real_dt`) runs continuously; game clock (`game_time`, `game_dt`, `simulation_state` in `{STOPPED, PLAYING, PAUSED}`) advances only during `PLAYING` or single-frame `STEP`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

TelloEngine is a standalone desktop GUI application with no HTTP endpoints, RPC routes, or network listeners. Its external surface comprises process exit semantics, interactive viewport controls, Dear ImGui editor windows, host OS drag-and-drop file ingestion, and the vendored Assimp library interface.

### Process Entry and Exit Codes (`AATelloEngine/Main.cpp`)

| Invocation | Arguments | Exit Code | Condition |
|---|---|---|---|
| `OATelloEngine` Win32 binary | `int argc, char ** argv` (no CLI flags parsed in `Main.cpp`) | `0` (`EXIT_SUCCESS`) | `App->Update()` returns `UPDATE_STATUS::UPDATE_STOP` and `App->CleanUp()` returns `true` |
| `OATelloEngine` Win32 binary | `int argc, char ** argv` | `1` (`EXIT_FAILURE`) | `App->Init()` returns `false`, `App->Update()` returns `UPDATE_STATUS::UPDATE_ERROR`, or `App->CleanUp()` returns `false` |

### Interactive Viewport and Editor Controls (`README.txt`)

| Input Binding | Subsystem Target | Behavior |
|---|---|---|
| Right click + `WASD` + mouse move | `M_Camera3D` | Free-fly navigation and yaw-pitch rotation |
| `SHIFT` (while navigating) | `M_Camera3D` | Multiplies camera translation speed |
| Mouse wheel scroll | `M_Camera3D` | Zooms camera forward or backward along look vector |
| Middle mouse press + drag | `M_Camera3D` | Pans camera sideways in view plane |
| `F` key | `M_Camera3D` | Focuses and frames currently selected `GameObject` |
| Right click + `ALT` + mouse move | `M_Camera3D` | Orbits camera around focal point |
| Left click (viewport or `Hierarchy`) | `M_Editor`, Scene | Selects `GameObject` via ray-pick or tree row; displays components in `Inspector` |
| `Backspace` | `M_Editor`, Scene | Deletes selected `GameObject` and all descendant children |
| Drag-and-drop inside `Hierarchy` | `M_Editor`, Scene | Reparents dragged `GameObject` under drop target |
| Gizmo drag (`ImGuizmo`) | `C_Transform` | Modifies selected `GameObject` world or local transform interactively |

### Dear ImGui Editor Panels and Toolbar (`AATelloEngine/imgui.ini`, `AATelloEngine/Game/imgui.ini`, `README.txt`)

| Window or Control | Purpose |
|---|---|
| Main Toolbar | Menus for `File` (rename, save, load scene), creating primitives, cameras, lights, and empty objects, loading or deleting assets, simulation controls (start, pause, stop, step, continue), toggling windows, project links, and Exit |
| `Scene` | Central docked OpenGL viewport displaying `M_Camera3D` render target and `ImGuizmo` manipulators |
| `Hierarchy` | Scene tree of all `GameObject` nodes supporting selection, reparenting, and deletion |
| `Inspector` | Component editor for selected `GameObject`, `Add` child button, shader uniform controls, and `Edit shader` trigger |
| `Application state` | Live reference-counting breakdown, simulation time readouts, and debug frustum culling toggle |
| `console` (`Console`) | Diagnostic log stream for `LOG(...)`, mesh loads, and texture states |
| `Assets` and `Load file` | Project asset browser, library inspector, and manual `"update"` refresh trigger |
| `Shader editor` | Embedded `ImGuiColorTextEdit` GLSL editor; clicking Save immediately recompiles and applies shader changes |
| `Scene manager` and `Rename scene` | Scene selection, renaming, saving, and loading including non-Euclidean demo scenes |
| `Camera` (`Camera##<id>`) | Offscreen render previews for scene `C_Camera` components |

### Host Drag-and-Drop Asset Ingestion Protocol (`README.txt`)

| Dropped Extension | Importer Backend | Runtime Effect |
|---|---|---|
| `.fbx` (from any local drive path) | Assimp (`Assimp::Importer::ReadFile`) | Imports geometry and materials into engine resource cache and instantiates scene `GameObject` hierarchy |
| `.png`, `.dds` (plus `.tga` project textures such as `AATelloEngine/Game/Assets/building 01_c.tga`) | DevIL | Loads GPU texture resource and assigns or replaces texture on selected `GameObject`'s `C_Material` |
| `.txt` (GLSL shader source) | OpenGL shader compiler | Compiles shader resource and assigns or replaces shader on selected `GameObject`'s `C_Material` |

### Vendored Assimp Import, Export, and IO Contracts

- **Importer (`AATelloEngine/Assimp/include/Importer.hpp`, `AATelloEngine/Assimp/include/cimport.h`)**: `Assimp::Importer::ReadFile(const std::string& pFile, unsigned int pFlags)`, `GetExtensionList`, `IsExtensionSupported`, `MaxLenHint = 200`; C equivalents use `aiPropertyStore` and `aiLogStream`.
- **Exporter (`AATelloEngine/Assimp/include/Exporter.hpp`, `AATelloEngine/Assimp/include/cexport.h`)**: `Assimp::Exporter::Export` and `ExportToBlob` returning `aiExportDataBlob`, configured via `Assimp::ExportProperties` (`IntPropertyMap`, `FloatPropertyMap`, `StringPropertyMap`, `MatrixPropertyMap`).
- **Virtual File IO (`AATelloEngine/Assimp/include/IOSystem.hpp`, `AATelloEngine/Assimp/include/IOStream.hpp`, `AATelloEngine/Assimp/include/cfileio.h`)**: `Assimp::IOSystem` maintains `m_pathStack` (`PushDirectory`, `PopDirectory`, `CurrentDirectory`, `StackSize`) and delegates `Open`, `Exists`, and `ComparePaths` to `const char*` C-ABI methods; C bridges use `aiFileIO` and `aiFile` callback pointers (`aiFileOpenProc`, `aiFileCloseProc`, `aiFileReadProc`, `aiFileWriteProc`, `aiFileSeek`, `aiFileTellProc`, `aiFileFlushProc`).
- **Logging & Progress (`AATelloEngine/Assimp/include/Logger.hpp`, `AATelloEngine/Assimp/include/DefaultLogger.hpp`, `AATelloEngine/Assimp/include/NullLogger.hpp`, `AATelloEngine/Assimp/include/ProgressHandler.hpp`)**: `Assimp::Logger` (`LogSeverity`, `ErrorSeverity`, `debug`, `info`, `warn`, `error`), `Assimp::DefaultLogger`, `Assimp::NullLogger` (`OnInfo`, `OnWarn`, `OnError`, `attachStream`, `detatchStream`), and `Assimp::ProgressHandler` (`UpdateFileRead` maps to `[0.0, 0.5]`, `UpdatePostProcess` maps to `[0.5, 1.0]`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Transform Propagation, Reparenting, and Picking

`C_Transform` computes `local_matrix = float4x4::FromTRS(position, rotation, scale)`. Whenever a node's transform is modified in `Inspector`, via `ImGuizmo`, or during simulation, it marks itself and all descendants `dirty = true`. Before rendering and culling, a top-down traversal recomputes `global_matrix = parent->global_matrix * local_matrix` and transforms the `C_Mesh` local AABB into world space.

When a user drags a `GameObject` `G` onto a new parent `P` in `Hierarchy`:
1. Reject the operation if `P == G` or `P` is a descendant of `G` (cycle prevention).
2. Compute `G.local_matrix = P.global_matrix.Inverted() * G.global_matrix` and decompose back into `position`, `rotation`, and `scale` so world pose stays continuous.
3. Detach `G` from its old parent's `children`, append to `P.children`, update `G.parent = P`, and propagate dirty flags downward.

Viewport left-click picking unprojects the cursor inside the `Scene` panel bounds into normalized device coordinates `[-1, 1]`, casts a world-space `LineSegment` through `M_Camera3D`'s frustum, filters candidate `GameObject` nodes via AABB intersection, tests exact triangle intersections in object space (`M_global.Inverted() * ray`), and selects the hit with minimum ray distance `t`.

### 7.2 Frustum Culling and Multi-Camera Rendering

Each `C_Camera` owns an offscreen FBO and MathGeoLib `Frustum`. Before issuing mesh draw calls for a camera, the renderer tests every active `GameObject`'s world AABB against the camera's six frustum planes, skipping geometry strictly outside any plane.

Debug frustum culling mode (enabled in `Application state`) performs a deterministic depth-first scan of the scene hierarchy to locate the **lowest** `C_Camera` node in the tree:
- If found, the main `Scene` editor viewport culls scene draw calls against that camera's frustum (and draws its frustum wireframe) rather than `M_Camera3D`'s frustum.
- If no `C_Camera` exists in the hierarchy, debug frustum culling renders no culled scene geometry (`README.txt`).

### 7.3 Non-Euclidean Portal, Aberration, and Procedural Geometry Pipeline

`C_Portal` pairs implement recursive non-Euclidean views using oblique near-plane clipping so geometry behind the destination portal never occludes the portal opening:

```text
function RenderPortalPass(cam_view, cam_proj, portal_src, depth):
    if depth >= portal_src.max_recursion or portal_src.linked_portal == null:
        return
    portal_dst = portal_src.linked_portal
    // 180-degree Y-axis flip aligns inward entry view with outward exit frame
    M_flip = RotationY(PI)
    V_virtual = cam_view * portal_src.global_matrix * M_flip * Inverse(portal_dst.global_matrix)
    // Clip plane in virtual camera space matching destination portal surface
    clip_plane_view = TransformPlane(V_virtual, portal_dst.world_plane)
    P_oblique = ApplyObliqueNearPlane(cam_proj, clip_plane_view)
    IncrementStencilMask(portal_src.quad_mesh, cam_view, cam_proj)
    RenderPortalChildren(V_virtual, P_oblique, depth + 1)
    RenderSceneWithStencilTest(V_virtual, P_oblique, depth + 1)
    DecrementStencilMask(portal_src.quad_mesh, cam_view, cam_proj)
    WritePortalDepthOnly(portal_src.quad_mesh, cam_view, cam_proj)
```

`C_Aberration` applies non-Euclidean metric distortion (such as tunnel curvature seen in `TFG/Images/D1Deform(try3)/Tunnels1`) by uploading aberration uniforms (`uAberrationMode`, `uDistortionStrength`, `uOrigin`) to bound shaders prior to draw calls or transforming procedural vertex positions in `C_ProceduralMesh` whenever parameters change (`rebuild_dirty == true`).

### 7.4 Shader Uniform Reflection, Built-In Protection, and Live Recompilation

When a GLSL shader `.txt` file is attached to `C_Material` or saved via `Shader editor` (`AATelloEngine/ImGuiColorTextEdit/TextEditor.cpp`), the engine parses vertex and fragment stages, compiles and links the OpenGL program, and reflects active uniforms via `glGetActiveUniform`:

```text
function BindMaterialAndDraw(go, camera, lights):
    shader = go.material.shader_uid != 0 ? ResourceMgr.GetShader(go.material.shader_uid) : DefaultLitShader
    glUseProgram(shader.program_id)
    // 1. Apply user-edited custom uniforms first
    for (name, val) in go.material.custom_uniforms:
        if name not in BUILTIN_UNIFORMS:
            UploadUniform(shader, name, val)
    // 2. Always overwrite built-in uniforms so Inspector edits cannot corrupt transforms or lighting
    UploadMat4(shader, "model", go.transform.global_matrix)
    UploadMat4(shader, "view", camera.view_matrix)
    UploadMat4(shader, "projection", camera.projection_matrix)
    UploadLights(shader, lights)
    BindTextureOrWhiteFallback(go.material.texture_uid)
    DrawMeshVAO(go.mesh)
```

Saving in `Shader editor` writes the modified GLSL text, recompiles the program, retains the previous valid program ID if compilation fails while logging errors to `console`, and refreshes the reflected uniform list in `Inspector` on success.

### 7.5 Resource Lifecycle, Asset Import, and Simulation Loop Control

- **Manual Asset Refresh**: Disk scans across assets and internal binary caches occur strictly on pressing `"update"` in `Load file` (no background filesystem polling threads; all OpenGL and ImGui state runs single-threaded on the main thread).
- **Assimp Animation Interpolation Contract (`AATelloEngine/Assimp/include/anim.h`)**: `Assimp::Interpolator` defines generic linear interpolation for `aiVector3D` (`aiVectorKey`), `aiQuaternion::Interpolate` for rotations (`aiQuatKey`), and step selection `d > 0.5f ? b : a` for `unsigned int` mesh keys (`aiMeshKey`).
- **Simulation State Transitions**:
  - `Play` (from `STOPPED`): Serializes current scene graph to an in-memory JSON snapshot via `Config`, sets `simulation_state = PLAYING`, resets `game_time = 0`.
  - `Pause` (from `PLAYING`): Sets `simulation_state = PAUSED` (`game_dt = 0`).
  - `Step` (from `PAUSED`): Advances exactly one simulation tick (`game_dt = frame_dt`) then returns to `PAUSED`.
  - `Continue` (from `PAUSED`): Returns to `PLAYING`.
  - `Stop` (from `PLAYING` or `PAUSED`): Deserializes the pre-play JSON snapshot, restores all `GameObject` transforms and components, resets `game_time = 0`, and sets `simulation_state = STOPPED`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Artifacts

| File Path | Format | Role |
|---|---|---|
| `AATelloEngine/imgui.ini` | INI | Default 1024x768 editor dock tree (`DockSpace`, `Hierarchy`, `Scene`, `Inspector`, `Application state`, `console`) |
| `AATelloEngine/Game/imgui.ini` | INI | Runtime 1920x1009 dock and multi-viewport workspace adding `Assets`, `Load file`, `Shader editor`, `Scene manager`, `Rename scene`, and `Camera##<id>` windows |
| `AATelloEngine/Config.h`, `AATelloEngine/Config.cpp` | C++ (Parson JSON) | Scene save, load, rename, and persistent engine configuration serialization |
| `AATelloEngine/Globals.h` | C++ Header | Compile-time `TITLE`, `LOG(...)` macro, and `UPDATE_STATUS` enumeration |
| `AATelloEngine/MathGeoLib/include/MathBuildConfig.h` | C++ Header | Compile-time MathGeoLib feature flags (SIMD, STL, coordinate conventions) |
| `AATelloEngine/imgui/imconfig.h` | C++ Header | Dear ImGui compile-time options |
| `AATelloEngine/Devil/include/config.h` | C Header | DevIL codec build configuration |

### Error Taxonomy and Critical Edge Cases

| Failure or Edge Case | Observed Behavior and Reimplementation Requirement |
|---|---|
| `App->Init()` returns `false` or `App->Update()` returns `UPDATE_STATUS::UPDATE_ERROR` | `AATelloEngine/Main.cpp` jumps directly to `MAIN_EXIT`, **skipping `App->CleanUp()`** and calling only `delete App` before returning `EXIT_FAILURE`. Ensure `~Application()` safely guards against double-free and releases partially initialized subsystems. |
| Default shader editing guard | Scene objects using the fallback default lit shader have no shader asset assigned to `C_Material`; disable or ignore `Shader editor` launch until a `.txt` shader is bound via drag-and-drop or `Load file` (`README.txt`). |
| Built-in uniform edits in `Inspector` | User modifications to built-in uniform names must be overwritten each frame by renderer transform and light bindings (`README.txt`). |
| Multiple `C_Camera` ImGui windows | Identical window titles collapse into one scrollable Dear ImGui window due to ImGui ID hashing; append unique `##<uid>` suffixes (`AATelloEngine/Game/imgui.ini`) when rendering separate floating or docked camera windows. |
| Debug frustum culling with zero scene cameras | Must no-op cleanly and render nothing rather than dereferencing a null camera pointer (`README.txt`). |
| Stale asset directory listings | External file edits are invisible until `"update"` is clicked in `Load file`; handle missing or deleted files gracefully during explicit rescan. |
| Assimp `aiMetadata::Get` type mismatch | `AATelloEngine/Assimp/include/metadata.h` asserts `index < mNumProperties` and returns `false` if `GetAiType(value) != mValues[index].mType`. |
| GLSL compile or link errors in `Shader editor` | Log GLSL info log to `console` and keep the last valid shader program active without crashing the render loop. |

### Packaging and Deployment

Package the compiled `Release|Win32` executable alongside runtime DLLs for SDL2, GLEW, Assimp, DevIL, and PhysFS, setting the runtime working directory to the `Game` folder containing `AATelloEngine/Game/imgui.ini`, assets (such as `AATelloEngine/Game/Assets/building 01_c.tga`), default shaders, and demo scenes. Project documentation deploys statically via GitHub Pages using `docs/index.md` and `docs/_layouts/default.html`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Commands

Open `AATelloEngine/OATelloEngine.sln` in Visual Studio (Express 2013 or newer with v120 Windows Desktop C++ toolset) or build from a Developer Command Prompt targeting 32-bit `Win32`:

```powershell
msbuild AATelloEngine/OATelloEngine.sln -p:Configuration=Debug -p:Platform=Win32
msbuild AATelloEngine/OATelloEngine.sln -p:Configuration=Release -p:Platform=Win32
```

Launch the built `OATelloEngine` Win32 binary with the working directory set to the `Game` folder so relative asset mounts and `AATelloEngine/Game/imgui.ini` resolve immediately.

### Functional Verification Checklist

No automated unit test harness exists in the repository; validate a reimplementation with these deterministic checks:
1. **Lifecycle & Exit Codes**: Launch application, verify all default `AATelloEngine/imgui.ini` docked panels appear, exit via toolbar Exit button, and confirm return code `0`. Simulate an `Init()` failure and confirm non-zero return code `1` without memory corruption.
2. **Camera & Selection**: Exercise all `M_Camera3D` inputs (`Right click + WASD`, `SHIFT`, wheel zoom, middle-click pan, `F`, `Right click + ALT`), left-click viewport picking, `Hierarchy` drag-and-drop reparenting (verifying world pose preservation), and recursive `Backspace` deletion.
3. **Asset Pipeline & Ref-Counting**: Drag-and-drop an `.fbx` model, `.png` or `.dds` texture, and `.txt` shader onto a selected `GameObject`; confirm resource reference counts increment and decrement accurately in `Application state` and refresh on pressing `"update"` in `Load file`.
4. **Live Shader & Lighting**: Move a `C_PointLight` and verify real-time lighting response; edit custom vs built-in uniforms in `Inspector`; edit and save a shader in `Shader editor` and confirm immediate hot-reload.
5. **Scene Persistence & Simulation**: Rename, save, and reload a scene via `File`; run `Play`, `Pause`, `Step`, `Continue`, and `Stop` and confirm scene state fully reverts on `Stop`.
6. **Non-Euclidean Features**: Verify `C_Portal` recursive rendering with oblique clipping, `C_Aberration` deformation, `C_ProceduralMesh` updates, and debug frustum culling targeting the lowest scene `C_Camera`.

### Ordered Reimplementation Steps

1. **Core Bootstrap**: Implement `Globals.h`, `Main.cpp` (`main_states`), and `Application` lifecycle (`Init`, `Update`, `CleanUp`).
2. **Window, Input, & Virtual IO**: Integrate SDL2, GLEW, PhysFS, and Parson (`Config`) for JSON persistence and OS drop events.
3. **Math & Scene Graph**: Integrate MathGeoLib and implement `GameObject`, `Component`, `C_Transform`, `Color`, `Grid`, and `Light`.
4. **Asset Importers & Resource Cache**: Integrate Assimp and DevIL with UID-based reference counting and manual `"update"` library indexing.
5. **Renderer, Cameras, & Shaders**: Implement `M_Camera3D`, `C_Camera` (FBO targets and frustum culling), `C_Mesh`, `C_Material`, `C_PointLight`, default lit shader, and uniform reflection.
6. **Editor Workspace**: Integrate Dear ImGui (docking and multi-viewport), `ImGuizmo`, and `ImGuiColorTextEdit` across `M_Editor` and `E_Window` panels matching `AATelloEngine/imgui.ini` and `AATelloEngine/Game/imgui.ini`.
7. **Simulation & Scene Serialization**: Implement scene JSON save, load, rename, and `Play`, `Pause`, `Step`, `Continue`, `Stop` snapshot rollback.
8. **Non-Euclidean Subsystems**: Implement `C_Portal` recursive oblique-clipped rendering, `C_Aberration` distortion uniforms, and `C_ProceduralMesh` dynamic geometry generation.

### Grounded Source Provenance

- **Inspected Engine & Config Paths**: `README.txt`, `LICENSE.txt`, `.gitignore`, `.gitattributes`, `docs/index.md`, `docs/_layouts/default.html`, `TFG/TXT/Ampliations.txt`, `TFG/Images/D1Deform(try3)/Tunnels1`, `AATelloEngine/OATelloEngine.sln`, `AATelloEngine/imgui.ini`, `AATelloEngine/Game/imgui.ini`, `AATelloEngine/Game/Assets/building 01_c.tga`, `AATelloEngine/Main.cpp`, `AATelloEngine/Application.h`, `AATelloEngine/Application.cpp`, `AATelloEngine/Globals.h`, `AATelloEngine/Config.h`, `AATelloEngine/Config.cpp`, `AATelloEngine/Color.h`, `AATelloEngine/Color.cpp`, `AATelloEngine/Grid.h`, `AATelloEngine/Grid.cpp`, `AATelloEngine/Light.h`, `AATelloEngine/Light.cpp`, `AATelloEngine/GameObject.h`, `AATelloEngine/GameObject.cpp`, `AATelloEngine/Component.h`, `AATelloEngine/Component.cpp`, `AATelloEngine/C_Transform.h`, `AATelloEngine/C_Transform.cpp`, `AATelloEngine/C_Mesh.h`, `AATelloEngine/C_Mesh.cpp`, `AATelloEngine/C_Material.h`, `AATelloEngine/C_Material.cpp`, `AATelloEngine/C_Camera.h`, `AATelloEngine/C_Camera.cpp`, `AATelloEngine/C_PointLight.h`, `AATelloEngine/C_PointLight.cpp`, `AATelloEngine/C_Portal.h`, `AATelloEngine/C_Portal.cpp`, `AATelloEngine/C_Aberration.h`, `AATelloEngine/C_Aberration.cpp`, `AATelloEngine/C_ProceduralMesh.h`, `AATelloEngine/C_ProceduralMesh.cpp`, `AATelloEngine/M_Camera3D.h`, `AATelloEngine/M_Camera3D.cpp`, `AATelloEngine/M_Editor.cpp`, `AATelloEngine/E_Window.h`, `AATelloEngine/E_Window.cpp`.
- **Inspected Vendored Library Paths**: `AATelloEngine/Assimp/README`, `AATelloEngine/Assimp/Readme.md`, `AATelloEngine/Assimp/include/DefaultLogger.hpp`, `AATelloEngine/Assimp/include/Exporter.hpp`, `AATelloEngine/Assimp/include/IOStream.hpp`, `AATelloEngine/Assimp/include/IOSystem.hpp`, `AATelloEngine/Assimp/include/Importer.hpp`, `AATelloEngine/Assimp/include/LogStream.hpp`, `AATelloEngine/Assimp/include/Logger.hpp`, `AATelloEngine/Assimp/include/NullLogger.hpp`, `AATelloEngine/Assimp/include/ProgressHandler.hpp`, `AATelloEngine/Assimp/include/ai_assert.h`, `AATelloEngine/Assimp/include/anim.h`, `AATelloEngine/Assimp/include/camera.h`, `AATelloEngine/Assimp/include/cexport.h`, `AATelloEngine/Assimp/include/cfileio.h`, `AATelloEngine/Assimp/include/cimport.h`, `AATelloEngine/Assimp/include/color4.h`, `AATelloEngine/Assimp/include/config.h`, `AATelloEngine/Assimp/include/defs.h`, `AATelloEngine/Assimp/include/importerdesc.h`, `AATelloEngine/Assimp/include/light.h`, `AATelloEngine/Assimp/include/material.h`, `AATelloEngine/Assimp/include/matrix3x3.h`, `AATelloEngine/Assimp/include/matrix4x4.h`, `AATelloEngine/Assimp/include/mesh.h`, `AATelloEngine/Assimp/include/metadata.h`, `AATelloEngine/Devil/README`, `AATelloEngine/Devil/include/config.h`, `AATelloEngine/Glew/include/eglew.h`, `AATelloEngine/ImGuiColorTextEdit/README.md`, `AATelloEngine/ImGuiColorTextEdit/TextEditor.cpp`, `AATelloEngine/ImGuizmo/README.md`, `AATelloEngine/ImGuizmo/ImGuizmo.cpp`, `AATelloEngine/MathGeoLib/README`, `AATelloEngine/MathGeoLib/include/MathBuildConfig.h`, `AATelloEngine/PhysFS/README.txt`, `AATelloEngine/PhysFS/include/physfs.h`, `AATelloEngine/SDL/README-SDL.txt`, `AATelloEngine/SDL/README.txt`, `AATelloEngine/SDL/include/SDL.h`, `AATelloEngine/glut/glut.h`, `AATelloEngine/imgui/imconfig.h`, `AATelloEngine/parson/README.md`, `AATelloEngine/parson/parson.h`.
- **Grounded Symbols**: `main_states`, `main`, `Assimp::Importer`, `ReadFile`, `GetExtensionList`, `IsExtensionSupported`, `Assimp::Exporter`, `Export`, `ExportToBlob`, `Assimp::ExportProperties`, `Assimp::IOSystem`, `Assimp::IOStream`, `m_pathStack`, `Open`, `Exists`, `ComparePaths`, `PushDirectory`, `CurrentDirectory`, `StackSize`, `PopDirectory`, `Assimp::Logger`, `Assimp::DefaultLogger`, `Assimp::NullLogger`, `Assimp::LogStream`, `LogSeverity`, `ErrorSeverity`, `OnInfo`, `OnWarn`, `OnError`, `attachStream`, `detatchStream`, `Assimp::ProgressHandler`, `UpdateFileRead`, `UpdatePostProcess`, `Assimp::Interpolator`, `aiScene`, `aiFace`, `aiVertexWeight`, `aiBone`, `aiMaterial`, `aiMaterialProperty`, `aiUVTransform`, `aiTextureOp`, `aiTextureMapMode`, `aiTextureMapping`, `aiTextureType`, `aiShadingMode`, `aiTextureFlags`, `aiBlendMode`, `aiPropertyTypeInfo`, `aiGetMaterialFloat`, `aiGetMaterialInteger`, `aiCamera`, `GetCameraMatrix`, `aiLight`, `aiLightSourceType`, `aiAnimation`, `aiNodeAnim`, `aiMeshAnim`, `aiVectorKey`, `aiQuatKey`, `aiMeshKey`, `aiAnimBehaviour`, `aiColor4t`, `aiColor4D`, `aiMatrix3x3t`, `aiMatrix3x3`, `aiMatrix4x4t`, `aiMatrix4x4`, `aiExportFormatDesc`, `aiExportDataBlob`, `aiFileIO`, `aiFile`, `aiLogStream`, `aiPropertyStore`, `aiMetadataType`, `aiMetadataEntry`, `aiMetadata`, `GetAiType`, `Set`, `Get`, `aiComponent`, `aiImporterFlags`, `aiImporterDesc`.