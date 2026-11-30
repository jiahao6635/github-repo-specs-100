# iBR4/nextliferp_test — Reimplementation Specification

- **Rank**: 80
- **Repository**: `iBR4/nextliferp_test`
- **URL**: https://github.com/iBR4/nextliferp_test
- **Commit / Snapshot**: `77c44025f8a72e58c20636dfab9f422ce9504d09` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`nextliferp_test` is a Spanish-language roleplay (RP) server gamemode distribution ("Next Life RP - Public Test Version") built for Multi Theft Auto: San Andreas (MTA:SA). It packages server configuration, hierarchical staff role-based access control (RBAC), MySQL-backed persistence and synchronization, two DirectX graphical user interface frameworks, RP gameplay systems, audit telemetry loggers, administrative utilities, and custom 3D map extensions.

Core capabilities include:

- **Roleplay Gameplay**: Player housing, law-enforcement and faction workflows (including LSPD divisions), trucker and carpenter jobs, weapon management, reloading, body-armor accessories, rope mechanics, cash transfers, and premium coin interfaces.
- **DirectX UI Infrastructure**: Embedded DGS (DirectX Graphical User Interface System) supporting 2D widgets, embedded CEF browsers, interactive command consoles, and 3D world-space elements, paired with `dxLibrary` for responsive DirectX windows and gridlists.
- **Governance and Telemetry**: Fine-grained ACL permissions across 26 groups and per-domain event logging for sessions, bans, name changes, vehicles, announcements, and weapons.

Explicit scope boundaries and non-goals: the repository targets the MTA:SA dedicated server and client runtime; it excludes the MTA:SA engine binaries, base GTA:SA client archives, and standalone SQL migration tooling.

## 2. Tech Stack, Runtime, and Dependencies

The codebase executes inside the MTA:SA server and client runtime, which embeds Lua 5.1 virtual machines, DirectX 9 rendering primitives with HLSL shaders, an embedded Chromium (CEF) browser surface, and XML configuration loaders.

| Layer | Technology | Observed Footprint | Role in System |
| :--- | :--- | :--- | :--- |
| Primary Scripting | Lua (MTA:SA Lua 5.1) | 5,537,176 bytes across 626 Lua files | Server gameplay logic, client rendering, DGS, `dxLibrary`, MySQL wrappers, loggers |
| GPU Shaders | HLSL | 197,423 bytes | DirectX 3D interface projection, blur effects, and widget rendering shaders |
| Embedded Web UI | HTML, JavaScript, CSS | 19,772 HTML bytes; 12 HTML, 4 JS, 3 CSS files | CEF browser views (`dgsCreateBrowser`) and `webadmin` web assets |
| Configuration | XML and MTA Conf | `acl.xml`, `mtaserver.conf`, resource manifests | Server startup, RBAC policy, help text (`overview.xml`), admin reports |
| Persistence | MySQL | 5 Lua files in the `MySQL` resource | Relational player, economy, housing, and job state storage and sync |
| Binary Assets | Textures, audio, fonts, databases | 1,449 excluded binary and minified assets | HUD graphics, map models, custom fonts, and local SQLite files |
| License | MIT | `LICENSE` | Permissive distribution license |

External runtime dependencies required for reimplementation:

1. **MTA:SA Server and Client Runtime**: Provides the element tree, `isElement`, `destroyElement`, `dxCreateRenderTarget`, `fetchRemote`, account management, and resource lifecycle APIs.
2. **MySQL Server**: External relational database accessed by the `MySQL` resource exports.
3. **Outbound HTTP Target**: Used via `function.fetchRemote` (explicitly enabled in `Default` ACL) for external audit webhooks or remote resource checks.

## 3. Architecture, Directory Layout, and Module Structure

MTA:SA partitions server code into isolated **resources**, each declaring client and server scripts in a `meta.xml` manifest and communicating through cross-resource `exports`, custom client-server events, and synced element data. Bracketed parent folders group resources by functional tier without affecting resource names.

| Architectural Layer | Representative Inspected Paths | Responsibility |
| :--- | :--- | :--- |
| Server Bootstrap & RBAC | `mtaserver.conf`, `acl.xml`, `README.md`, `LICENSE` | Server runtime configuration, port and auto-start declarations, and 26-group RBAC policy |
| DGS Core UI Framework | `resources/[Extra]/dgs/Core/3dimage.lua`, `resources/[Extra]/dgs/Core/3dinterface.lua`, `resources/[Extra]/dgs/Core/3dline.lua`, `resources/[Extra]/dgs/Core/3dtext.lua`, `resources/[Extra]/dgs/Core/arrowlist.lua`, `resources/[Extra]/dgs/Core/browser.lua`, `resources/[Extra]/dgs/Core/button.lua`, `resources/[Extra]/dgs/Core/checkbox.lua`, `resources/[Extra]/dgs/Core/cmd.lua`, `resources/[Extra]/dgs/Core/combobox.lua` | Retained-mode DirectX 2D and 3D GUI framework backed by `dgsElementData` |
| `dxLibrary` UI Toolkit | `resources/dxLibrary/README.md`, `resources/dxLibrary/meta.xml`, `resources/dxLibrary/examples.lua`, `resources/dxLibrary/draw/button.lua`, `resources/dxLibrary/draw/checkbox.lua`, `resources/dxLibrary/draw/edit.lua`, `resources/dxLibrary/draw/gridlist.lua` | Lightweight modern DirectX UI widgets loaded dynamically via `exports.dxlib:dxGetLibrary()` |
| Persistence & Monetization | `resources/[NextLife-R]/MySQL/Exp_code.lua`, `resources/[NextLife-R]/MySQL/exports.lua`, `resources/[NextLife-R]/MySQL/datas.lua`, `resources/[NextLife-R]/MySQL/datac.lua`, `resources/[NextLife-R]/MySQL/cliente.lua`, `resources/[NextLife-R]/nlcoins/MCoins_C.lua`, `resources/givecash/meta.xml`, `resources/givecash/giveCash.lua` | Central MySQL export layer, client-server data synchronization, peer cash transfer, and premium coin UI |
| Core RP Systems | `resources/[Hard]/Casas/server.lua`, `resources/[Hard]/Casas/client.lua`, `resources/[Hard]/Facciones/c.lua`, `resources/[Hard]/Facciones/binds_c.lua`, `resources/[Hard]/Facciones/blur.lua`, `resources/[Hard]/Facciones/division_lspd.lua`, `resources/[Hard]/[LS]ComoEmpezar/overview.xml` | Real estate housing, faction and LSPD gameplay, screen blur shaders, keybinds, and onboarding docs |
| Combat & Gear | `resources/[Basic]/Armas/server.lua`, `resources/[Basic]/Armas/cliente.lua`, `resources/[Basic]/Chaleco-accesorio/Server.lua`, `resources/[Basic]/Chaleco-accesorio/client.lua`, `resources/[Basic]/Chaleco-accesorio/cliente.lua`, `resources/[Basic]/Cuerda/main_client.lua`, `resources/armarecargar/meta.xml`, `resources/armarecargar/client.lua` | Weapon synchronization, manual reloading, visual body-armor attachments, and rope interaction |
| Employment Jobs | `resources/[Jobs]/Camionero/server.lua`, `resources/[Jobs]/Camionero/cliente.lua`, `resources/[Jobs]/Camionero/misionpos.lua`, `resources/[Jobs]/Camionero/save.lua`, `resources/[Jobs]/Carpintero/carp_server.lua`, `resources/[Jobs]/Carpintero/carp_cliente.lua` | Delivery route checkpoints, trucker job persistence, and carpenter job workflows |
| Audit Logging | `resources/[Logs]/Logs-Joinquit/logs.lua`, `resources/[Logs]/Logs-NOMBRES/logs.lua`, `resources/[Logs]/Logs-Vehs/logs.lua`, `resources/[Logs]/Logs-baneos/logs.lua`, `resources/[Logs]/logs-anuncios/anuncios.lua`, `resources/[Logs]/logs-armas/logs.lua` | Domain-segregated telemetry capture for joins, quits, renames, vehicles, bans, announcements, and weapons |
| Admin & Player Utilities | `resources/[admin]/admin/conf/reports.xml`, `resources/[new-resources]/Personal/Personal.lua`, `resources/[new-resources]/cambiarasiento/server.lua`, `resources/[new-resources]/helpmanager/helpmanager_client.lua`, `resources/[new-resources]/helpmanager/helpmanager_server.lua`, `resources/[new-resources]/kchaticon/kchaticon.lua` | Admin ticket configuration, personal menu, vehicle seat switching, help-tab aggregator, and chat status icon |
| World Mapping & 3D Mods | `resources/[mapeos-3d]/Borrar-Rejas/mapEditorScriptingExtension_c.lua`, `resources/[mapeos-3d]/Borrar-Rejas/mapEditorScriptingExtension_s.lua`, `resources/[mapeos-3d]/Calles-Mod/script.lua`, `resources/[mapeos-3d]/ConceGrotti/script.lua`, `resources/[mapeos-3d]/Franklin/Marker.lua`, `resources/[mapeos-3d]/Franklin/Marker2.lua`, `resources/[mapeos]/CochesGrotti/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/CochesGrotti/mapEditorScriptingExtension_s.lua`, `resources/[mapeos]/Estacionamiento/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/Estacionamiento/mapEditorScriptingExtension_s.lua`, `resources/[mapeos]/Estado-Renta/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/Estado-Renta/mapEditorScriptingExtension_s.lua` | Map Editor LOD and world-object removal extensions, custom streets, Grotti dealership, and Franklin interior markers |

## 4. Entry Points and Execution Flow

Execution is event-driven across two cooperating runtimes: the authoritative MTA:SA server process and each connected MTA:SA game client.

### Server Startup Flow

1. **Configuration Ingestion**: The MTA:SA server loads `mtaserver.conf` (network ports, HTTP download configuration, and startup resource list) and parses `acl.xml` into an in-memory RBAC graph.
2. **Privilege Binding**: Resources listed in `acl.xml`—including `resource.startup`, `resource.Gamemode`, `resource.Login`, `resource.nlogin`, `resource.Banco`, `resource.Casas`, `resource.houseSystem`, `resource.Facciones`, `resource.ArmasGuardar`, `resource.Stats`, `resource.dgs`, `resource.admin`, `resource.webadmin`, `resource.acpanel`, `resource.[LS]Administracion`, `resource.[LS]Donadores`, `resource.Logs-OC`, and `resource.job-minero`—are bound to the `Admin` group. Dedicated auto-groups additionally bind `resource.dgs`, `resource.[LS]Donadores`, and `resource.mapmanager`.
3. **Resource Loading**: Each resource parses its manifest (`resources/armarecargar/meta.xml`, `resources/dxLibrary/meta.xml`, `resources/givecash/meta.xml`, and sibling manifests), initializes server scripts (such as `resources/[NextLife-R]/MySQL/exports.lua`, `resources/[NextLife-R]/MySQL/datas.lua`, `resources/[Hard]/Casas/server.lua`, `resources/[Jobs]/Camionero/server.lua`, and `resources/[Logs]/Logs-Joinquit/logs.lua`), and registers command handlers, world markers, and map extensions.

### Client Join and Frame Execution Flow

```text
Client Connects -> MTA HTTP Asset Sync -> Client Script VM Init
  ├─ UI Init: DGS Core modules register element constructors & dgsElementData
  │           dxLibrary exposed via loadstring(exports.dxlib:dxGetLibrary())()
  ├─ Data Sync: MySQL cliente.lua & datac.lua hydrate local player cache
  ├─ Help Init: helpmanager_client.lua pulls [LS]ComoEmpezar overview.xml
  └─ Gameplay Loop (per frame & input events):
       ├─ World 3D UI: DGS updates render targets, shaders, & 3D mouse picking
       ├─ RP Input: Facciones binds_c.lua, armarecargar client.lua, kchaticon.lua
       └─ Server RPC: triggerServerEvent -> authoritative validation -> MySQL + Logs
```

When a player executes an in-game command or interacts with a marker (e.g., `resources/[mapeos-3d]/Franklin/Marker.lua`, `resources/[Hard]/Casas/client.lua`, `resources/[Jobs]/Camionero/cliente.lua`), the client validates local presentation state and dispatches server events. Server handlers verify ACL rights or account ownership, mutate authoritative state (`resources/[NextLife-R]/MySQL/datas.lua`, `resources/[Jobs]/Camionero/save.lua`), synchronize state back to clients, and emit audit records to the `[Logs]` scripts.

## 5. Core Data Models, Schemas, and State

### 5.1 RBAC Access Control Model (`acl.xml`)

The security model forms a two-level directed graph: `<group>` aggregates `<acl>` definitions and `<object>` principals (`user.<account>` or `resource.<name>`), while `<acl>` maps named rights (`command.*`, `function.*`, `general.*`) to boolean `access` values.

| Group Category | Groups Defined in `acl.xml` | Bound ACLs or Principals |
| :--- | :--- | :--- |
| Core MTA System | `Everyone`, `Moderator`, `SuperModerator`, `Admin`, `Console`, `RPC`, `MapEditor`, `raceACLGroup`, `DevGroup` | `Everyone` binds `Default` + `user.*` + `resource.*`; `Admin` aggregates 6 ACLs + 19 privileged resources + 3 users |
| RP Staff Hierarchy | `Asesor`, `Moderador`, `Moderador A Pruebas`, `SuperModerador`, `Sup.Grupos`, `Sup.Asesor`, `Sup.Staff`, `Sup.Facc`, `Administrador.General`, `GameOperator`, `Desarrollador` | Maps to role ACLs (`Moderador`, `SuperModerador`, `EncFamilias`, `EncStaff`, `EncFacciones`, `Administrador.General`, `Desarrollador`) |
| Donor Tiers | `Donador`, `VIP`, `VIP+` | Group-membership checks used by donor systems (`resource.[LS]Donadores`) |
| Resource Auto-Groups | `autoGroup_dgs`, `autoGroup_[LS]Donadores`, `autoGroup_mapmanager` | Per-resource capability grants (`autoACL_dgs`, `autoACL_[LS]Donadores`, `autoACL_mapmanager`) |

### 5.2 DGS Retained-Mode Element State (`dgsElementData`)

All DGS widgets are MTA custom elements whose mutable properties live in a central global lookup table `dgsElementData[element]`, updated through `dgsSetData(element, key, value)` and verified with `dgsGetType` or `dgsIsType`.

| Element Type | Core Module | Primary Fields in `dgsElementData[ele]` |
| :--- | :--- | :--- |
| `dgs-dx3dimage` | `resources/[Extra]/dgs/Core/3dimage.lua` | `position` (`{x,y,z}`), `imageSize` (`{w,h}`), `dimension`, `interior`, `attachTo` (`{ele,offX,offY,offZ}`), texture, color, `maxDistance` |
| `dgs-dx3dinterface` | `resources/[Extra]/dgs/Core/3dinterface.lua` | `position`, `size`, `faceTo` (`{fx,fy,fz,rel}` or `nil`), `rotation`, `blendMode`, `dimension`, `interior`, `renderTarget_parent`, `attachTo` (`{ele,offX,offY,offZ,offFaceX,offFaceY,offFaceZ}`) |
| `dgs-dx3dline` | `resources/[Extra]/dgs/Core/3dline.lua` | `position`, `rotation`, `dimension`, `interior`, `lineData` (array of `{sx,sy,sz,ex,ey,ez,width,color,isRelative}`), `attachTo` (`{ele,offX,offY,offZ,offRX,offRY,offRZ}`) |
| `dgs-dx3dtext` | `resources/[Extra]/dgs/Core/3dtext.lua` | `position`, `dimension`, `interior`, `attachTo` (`{ele,offX,offY,offZ}`), text, font, color, scale |
| `dgs-dxarrowlist` | `resources/[Extra]/dgs/Core/arrowlist.lua` | `itemData` (array of stepper records: `text`, `rangeStart`, `rangeEnd`, `step`, `value`, `translationTable`), scrollbar state |
| `dgs-dxbrowser` | `resources/[Extra]/dgs/Core/browser.lua` | `x, y, w, h, relative, isLocal, isTransparent, resX, resY, color` |
| `dgs-dxbutton` | `resources/[Extra]/dgs/Core/button.lua` | `text`, `textColor`, `scaleX`, `scaleY`, 3-state images and colors (normal, hovering, clicked) |
| `dgs-dxcheckbox` | `resources/[Extra]/dgs/Core/checkbox.lua` | `state` (`true`, `false`, or `nil`), horizontal and vertical alignment, 9 visual slots (3 interaction states x 3 selection states) |
| `dgs-dxcmd` | `resources/[Extra]/dgs/Core/cmd.lua` | `mode`, message buffer, event whitelist rules, embedded edit widget handle, registered command handler map |
| `dgs-dxcombobox` | `resources/[Extra]/dgs/Core/combobox.lua` | `caption`, `editEnabled`, `boxHeight`, dropdown box child element, item list with text and arbitrary keyed item data |

```lua
-- Core state records maintained inside dgsElementData
DGS3DInterfaceState = {
  position = { 0.0, 0.0, 0.0 },        -- world coordinates
  size = { 1.0, 1.0 },                 -- world width, height
  faceTo = nil,                        -- {fx, fy, fz, relativeTo} or nil (camera)
  rotation = 0.0,                      -- roll angle in degrees
  blendMode = "blend",                 -- DirectX blend mode
  dimension = -1,                      -- int in [-1, 65535]; -1 = all dimensions
  interior = -1,                       -- int >= -1; -1 = all interiors
  renderTarget_parent = nil,           -- MTA dxRenderTarget element
  attachTo = nil,                      -- {el, ox, oy, oz, ofx, ofy, ofz}
}

DGSArrowListItem = {
  text = "Setting",
  rangeStart = 0, rangeEnd = 10,
  step = 1,                            -- invariant: step > 0
  value = 0,                           -- clamped within [rangeStart, rangeEnd]
  translationTable = { [0] = "Off" },  -- optional numeric-to-label lookup
}
```

### 5.3 State Invariants and Domain Persistence

- **Spatial Scoping**: For all 3D DGS elements, `dimension` is floor-truncated via `dimension - dimension % 1` and constrained to `[-1, 65535]`; `interior` is floor-truncated via `interior - interior % 1` and constrained to `[-1, +infinity)`.
- **Segment Indexing**: `dgs-dx3dline` mutations require `1 <= index <= #lineData`; segment `width` is stored at tuple slot `7` (`lData[index][7]`) and accepts `nil` (inherit default) or a number.
- **Render Target Ownership**: Each `dgs-dx3dinterface` owns at most one `renderTarget_parent`; updating resolution destroys any valid existing render target before allocating the replacement.
- **Roleplay Domain State**: Server-authoritative player accounts, money balances (`resources/givecash/giveCash.lua`, `resource.Banco`), premium coins (`resources/[NextLife-R]/nlcoins/MCoins_C.lua`), houses (`resources/[Hard]/Casas/server.lua`), faction memberships and LSPD divisions (`resources/[Hard]/Facciones/division_lspd.lua`), weapon loadouts (`resources/[Basic]/Armas/server.lua`), and trucker route progress (`resources/[Jobs]/Camionero/save.lua`, `resources/[Jobs]/Camionero/misionpos.lua`) persist through `resources/[NextLife-R]/MySQL/datas.lua` and `resources/[NextLife-R]/MySQL/exports.lua`, mirrored to clients via `resources/[NextLife-R]/MySQL/datac.lua` and `resources/[NextLife-R]/MySQL/cliente.lua`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 DGS Exported Client API (`resources/[Extra]/dgs/Core/`)

Every inspected DGS module exposes global Lua functions (re-exported by the `dgs` resource). Variadic constructors (`...`) accept either positional parameters or a single named-field table.

| Module File | Public Symbols & Signatures | Behavior Summary |
| :--- | :--- | :--- |
| `resources/[Extra]/dgs/Core/3dimage.lua` | `dgsCreate3DImage(...)`, `dgs3DImageGetImage(image)`, `dgs3DImageSetImage(image,imgTex)`, `dgs3DImageSetSize(image,w,h)`, `dgs3DImageGetSize(image)`, `dgs3DImageSetPosition(image,x,y,z)`, `dgs3DImageGetPosition(image)`, `dgs3DImageSetDimension(image,dimension)`, `dgs3DImageGetDimension(image)`, `dgs3DImageSetInterior(image,interior)`, `dgs3DImageGetInterior(image)`, `dgs3DImageAttachToElement(image,element,offX,offY,offZ)`, `dgs3DImageIsAttached(image)`, `dgs3DImageDetachFromElement(image)`, `dgs3DImageSetAttachedOffsets(image,offX,offY,offZ)`, `dgs3DImageGetAttachedOffsets(image,offX,offY,offZ)` | Creates and mutates billboarded 3D world textures with element attachment and dimension scoping |
| `resources/[Extra]/dgs/Core/3dinterface.lua` | `dgsCreate3DInterface(...)`, `dgsSetFilterShaderData(shader,x,y,z,fx,fy,fz,rotation,w,h,tex,r,g,b,a)`, `dgsDrawMaterialLine3D(x,y,z,vx,vy,vz,material,w,h,color,rot)`, `dgsCalculate3DInterfaceMouse(x,y,z,vx,vy,vz,w,h,lnVec,lnPnt,rot)`, `dgsGetIntersection(lnVec,lnPnt,pnVec,pnPnt)`, `dgs3DInterfaceSetResolution(interface,resw,resh)`, `dgs3DInterfaceGetResolution(interface)`, `dgs3DInterfaceSetFaceTo(interface,fx,fy,fz,relativeTo)`, `dgs3DInterfaceGetFaceTo(interface)`, `dgs3DInterfaceSetRotation`, `dgs3DInterfaceGetRotation`, `dgs3DInterfaceSetBlendMode`, `dgs3DInterfaceGetBlendMode`, `dgs3DInterfaceSetPosition`, `dgs3DInterfaceGetPosition`, `dgs3DInterfaceSetSize`, `dgs3DInterfaceGetSize`, `dgs3DInterfaceSetDimension`, `dgs3DInterfaceGetDimension`, `dgs3DInterfaceSetInterior`, `dgs3DInterfaceGetInterior`, `dgs3DInterfaceAttachToElement`, `dgs3DInterfaceIsAttached`, `dgs3DInterfaceDetachFromElement`, `dgs3DInterfaceSetAttachedOffsets`, `dgs3DInterfaceGetAttachedOffsets` | Interactive 3D world-space UI canvases with off-screen render targets, HLSL projection, and raycast mouse picking |
| `resources/[Extra]/dgs/Core/3dline.lua` | `dgsCreate3DLine(...)`, `dgs3DLineAddLine(line,sx,sy,sz,ex,ey,ez,width,color,isRelative)`, `dgs3DLineRemoveLine(line,index)`, `dgs3DLineSetItemPosition`, `dgs3DLineGetItemPosition`, `dgs3DLineSetItemWidth`, `dgs3DLineGetItemWidth`, `dgs3DLineSetItemColor`, `dgs3DLineGetItemColor`, plus Position, Rotation, Dimension, Interior, and Attachment getters and setters | Multi-segment 3D polyline primitive with per-segment geometry, width, and color controls |
| `resources/[Extra]/dgs/Core/3dtext.lua` | `dgsCreate3DText(...)`, plus Position, Dimension, Interior, and Attachment getters and setters (`dgs3DTextSetPosition`, `dgs3DTextAttachToElement`, etc.) | World-space 3D text labels with optional element tracking |
| `resources/[Extra]/dgs/Core/arrowlist.lua` | `dgsCreateArrowList(...)`, `dgsArrowListAddItem(arrowlist,text,rangeStart,rangeEnd,step,translationTable,pos)`, `dgsArrowListRemoveItem`, `dgsArrowListSetItemText`, `dgsArrowListGetItemText`, `dgsArrowListSetItemValue`, `dgsArrowListGetItemValue`, `dgsArrowListSetItemRange`, `dgsArrowListGetItemRange`, `dgsArrowListSetItemStep`, `dgsArrowListGetItemStep`, `dgsArrowListSetItemTranslationTable`, `dgsArrowListGetItemTranslationTable`, `dgsArrowListGetItemTranslatedValue`, `dgsArrowListClear`, `checkALScrollBar`, `configArrowList` | Scrollable list of bounded numeric steppers with optional value-to-label translation |
| `resources/[Extra]/dgs/Core/browser.lua`, `button.lua`, `checkbox.lua` | `dgsCreateBrowser(...)`, `dgsCreateButton(...)`, `dgsCreateCheckBox(...)`, `dgsCheckBoxGetSelected`, `dgsCheckBoxSetSelected`, `dgsCheckBoxSetHorizontalAlign`, `dgsCheckBoxGetHorizontalAlign`, `dgsCheckBoxSetVerticalAlign`, `dgsCheckBoxGetVerticalAlign` | Embedded CEF browser panel, 3-state push button, and tri-state checkbox |
| `resources/[Extra]/dgs/Core/cmd.lua` | `dgsCreateCmd(...)`, `dgsCmdSetMode`, `dgsCmdClearText`, `dgsCmdAddEventToWhiteList`, `dgsCmdRemoveEventFromWhiteList`, `dgsCmdRemoveAllEvents`, `dgsCmdIsInWhiteList`, `outputCmdMessage`, `receiveCmdEditInput`, `dgsGetChars`, `dgsCmdGetEdit`, `configCMD`, `dgsCmdAddCommandHandler`, `dgsCmdRemoveCommandHandler` | In-game command console, scrollable output log, and whitelisted event monitor |
| `resources/[Extra]/dgs/Core/combobox.lua` | `dgsCreateComboBox(...)`, `dgsComboBoxSetCaptionText`, `dgsComboBoxGetText`, `dgsComboBoxGetCaptionText`, `dgsComboBoxSetEditEnabled`, `dgsComboBoxGetEditEnabled`, `dgsComboBoxSetBoxHeight`, `dgsComboBoxGetBoxHeight`, `dgsComboBoxAddItem`, `dgsComboBoxSetItemText`, `dgsComboBoxGetItemText`, `dgsComboBoxSetItemData`, `dgsComboBoxGetItemData`, `dgsComboBoxGetItemCount` | Editable or static dropdown selector with per-item keyed payload storage |

### 6.2 `dxLibrary` Dynamic Export Interface

Consumer resources load `dxLibrary` (`resources/dxLibrary/meta.xml`, `resources/dxLibrary/README.md`) into their local Lua environment via `loadstring(exports.dxlib:dxGetLibrary())()`. Exposed primitives include `dxGetScreen(baseW, baseH)` for 1366x768-relative scaling, `dxFont` and `dxSetFont`, `dxWindow`, `dxButton`, `dxProgressBar`, `dxScroll`, `dxEdit`, `dxCheckBox`, `dxList` (`dxListAddItem`), and `dxGridList` (`dxGridListAddColumn`, `dxGridListAddItem`).

### 6.3 Server Commands, ACL Rights, and Network Protocols

| Interface Channel | Identifiers & Contracts | Access Policy & Notes |
| :--- | :--- | :--- |
| MTA Admin Commands | `command.start`, `command.stop`, `command.restart`, `command.refresh`, `command.mute`, `command.unmute`, `command.kick`, `command.ban`, `command.spectate`, `command.slap`, `command.warp`, `command.setdimension`, `command.setinterior`, `command.setweather`, `command.settime`, `command.repair`, `command.destroyvehicle`, `command.clearchat` | Denied in `Default`; selectively granted in `Moderador` and `Moderador A Pruebas` in `acl.xml` |
| Custom RP Staff Commands | `command.daradmin`, `command.quitaradmin`, `command.darmod`, `command.quitarmod`, `command.darsmod`, `command.quitarsmod`, `command.dardev`, `command.quitardev`, `command.daradming`, `command.quitaradming`, `command.dargame`, `command.quitargame`, `command.darencfacc`, `command.darencayudas`, `command.darencfam`, `command.darayudante`, `command.darsfacc`, `command.darsasesor`, `command.darsgrupos`, `command.darasesor`, `command.inv`, `command.unjail`, `command.givemoney` | Staff rank management and RP moderation; `command.unjail` enabled for `Moderador`, promotion commands denied for `Default` and `Moderador` |
| Protected Lua Server Functions | `function.fetchRemote`, `function.kickPlayer`, `function.banPlayer`, `function.addBan`, `function.setPlayerMuted`, `function.startResource`, `function.stopResource`, `function.restartResource`, `function.refreshResources`, `function.redirectPlayer` | `function.fetchRemote` is `true` in `Default`; moderation functions granted to `Moderador` and `Moderador A Pruebas` |
| Network & External Endpoints | MTA:SA UDP game sync, MTA built-in HTTP asset server and `webadmin` (e.g., `http://localhost:22005/`), MySQL TCP connection, outbound HTTPS via `fetchRemote`, community forum `https://nextliferp.foroactivo.com/` (`resources/[Hard]/[LS]ComoEmpezar/overview.xml`), and `https://wiki.multitheftauto.com/wiki/Modern-Library` (`resources/dxLibrary/README.md`) | Ports and HTTP concurrency configured in `mtaserver.conf` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Dual-Convention Constructor Unpacking

All variadic DGS constructors (`dgsCreate3DImage`, `dgsCreate3DInterface`, `dgsCreate3DLine`, `dgsCreate3DText`, `dgsCreateBrowser`, `dgsCreateButton`, `dgsCreateCheckBox`, `dgsCreateComboBox`) inspect `select("#", ...)`. When exactly one argument is passed and `type(select(1, ...)) == "table"`, the constructor resolves named keys with short aliases and numeric fallbacks (for example, `argTable.width or argTable.w or argTable[3]` and `argTable.image or argTable.img or argTable[4]`). Otherwise, arguments bind positionally. Reimplementations must preserve both conventions so existing caller scripts remain compatible.

### 7.2 3D Interface Rendering, Orientation, and Ray-Plane Mouse Picking

`resources/[Extra]/dgs/Core/3dinterface.lua` bridges 2D DGS widget trees into 3D world space through four deterministic steps:

1. **Render Target Lifecycle (`dgs3DInterfaceSetResolution`)**: Validates element type `dgs-dx3dinterface` and numeric `resw, resh`, destroys any live `renderTarget_parent`, and allocates a transparent target via `dxCreateRenderTarget(resw, resh, true, interface)`. Only if creation succeeds (`renderTarget ~= false`) does it commit the new target and dimensions into `dgsElementData`.
2. **Surface Orientation (`dgsDrawMaterialLine3D` and `dgsSetFilterShaderData`)**: Converts surface normal vector `(vx, vy, vz)` into pitch `offFaceX = atan2(vz, sqrt(vx^2 + vy^2))` and yaw `offFaceZ = atan2(vx, vy)`, then passes world coordinates, face vector, roll `rotation`, quad size `(w, h)`, render-target texture, and RGBA color to the HLSL projection shader.
3. **Ray-Plane Intersection (`dgsGetIntersection`)**: Computes the intersection point of the world cursor ray `(lnPnt, lnVec)` against the interface plane `(pnPnt, pnVec)` using dot-product projection, returning `false` when the ray is parallel (`dot(lnVec, pnVec) == 0`) or intersects behind the camera.
4. **Local 2D Cursor Mapping (`dgsCalculate3DInterfaceMouse`)**: Transforms the 3D intersection hit into the rotated quad's local right and up basis vectors, normalizes by `(w, h)` into `[0, 1]` UV coordinates, and maps in-bounds hits to the child 2D widget hit-tester.

```lua
function dgsGetIntersection(lnVec, lnPnt, pnVec, pnPnt)
  local denom = lnVec[1]*pnVec[1] + lnVec[2]*pnVec[2] + lnVec[3]*pnVec[3]
  if denom == 0 then return false end
  local dx, dy, dz = pnPnt[1]-lnPnt[1], pnPnt[2]-lnPnt[2], pnPnt[3]-lnPnt[3]
  local t = (dx*pnVec[1] + dy*pnVec[2] + dz*pnVec[3]) / denom
  if t < 0 then return false end
  return lnPnt[1] + lnVec[1]*t, lnPnt[2] + lnVec[2]*t, lnPnt[3] + lnVec[3]*t
end

function dgsDrawMaterialLine3D(x, y, z, vx, vy, vz, material, w, h, color, rot)
  local offFaceX = math.atan2(vz, (vx^2 + vy^2)^0.5)
  local offFaceZ = math.atan2(vx, vy)
  -- Orient 3D quad around (x, y, z) using offFaceX, offFaceZ, and roll rot
end
```

### 7.3 3D Element Attachment and Partial Offset Merging

`3dimage.lua`, `3dtext.lua`, `3dline.lua`, and `3dinterface.lua` share a uniform attachment protocol:

- **Attach**: Validates target `isElement(element)`. Position offsets `(offX, offY, offZ)` default to `(0, 0, 0)`. Rotation offsets in `3dline.lua` default to `(0, 0, 0)`, whereas face-vector offsets in `3dinterface.lua` (`dgs3DInterfaceAttachToElement`) default to `(0, 1, 0)` (forward Y-axis).
- **Partial Offset Update**: `*SetAttachedOffsets` reads `dgsElementData[ele].attachTo`; if `nil` or `false`, it returns `false` without mutating state. Otherwise, each omitted parameter falls back to the stored tuple slot (`offX or attachTable[2]`), and the updated tuple is persisted via `dgsSetData`.
- **Detach**: Clears `attachTo` to `false` or `nil`, reverting rendering to static world `position`.

### 7.4 Interactive Widget Control Flows

- **3D Polyline Segments (`resources/[Extra]/dgs/Core/3dline.lua`)**: `dgs3DLineAddLine` treats start coordinates `(sx, sy, sz)` as optional (if any one is truthy, all three must be numbers; when all three are omitted, the segment chains from the prior segment endpoint or origin), while end coordinates `(ex, ey, ez)` are mandatory numbers. `dgs3DLineSetItemWidth` updates `lineData[index][7]` in place.
- **Arrow List Steppers (`resources/[Extra]/dgs/Core/arrowlist.lua`)**: `dgsArrowListAddItem` enforces numeric `rangeStart` and `rangeEnd` plus positive `step` (default `1`). User arrow clicks step `value` within `[rangeStart, rangeEnd]`; `dgsArrowListGetItemTranslatedValue` returns `translationTable[value]` when mapped or the raw numeric value otherwise. `checkALScrollBar` and `configArrowList` synchronize viewport scroll offset with total item height.
- **In-Game Console (`resources/[Extra]/dgs/Core/cmd.lua`)**: `receiveCmdEditInput` parses command tokens from the embedded edit widget (`dgsCmdGetEdit`), dispatches registered callbacks from `dgsCmdAddCommandHandler`, and appends wrapped text via `outputCmdMessage` using `dgsGetChars(str, max)`. In event-monitor mode (`dgsCmdSetMode`), incoming MTA events are filtered against rules managed by `dgsCmdAddEventToWhiteList` and `dgsCmdIsInWhiteList`.
- **Roleplay Gameplay and Audit Loops**: Gameplay resources (`Casas`, `Facciones`, `Camionero`, `Carpintero`, `Armas`, `givecash`, `nlcoins`) execute authoritative state transitions on the server (validating proximity, faction or job state, inventory, and balance), commit deltas via `MySQL` exports, refresh client HUDs (DGS or `dxLibrary`), and trigger non-blocking telemetry writes in the `[Logs]` resources.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Matrix

| File | Scope | Key Parameters & Purpose |
| :--- | :--- | :--- |
| `mtaserver.conf` | Server runtime | Server name, UDP game port, HTTP download port, max players, FPS limit, module imports, auto-start resources |
| `acl.xml` | Global RBAC | 26 `<group>` entries, `<acl>` right tables (`Default`, `Moderador`, `Moderador A Pruebas`, etc.), resource and user bindings |
| `resources/armarecargar/meta.xml`, `resources/dxLibrary/meta.xml`, `resources/givecash/meta.xml` | Resource manifests | Script side declarations (client or server), exported function declarations, minimum MTA version, file downloads |
| `resources/[admin]/admin/conf/reports.xml` | Admin panel | In-game player report categories and ticket templates |
| `resources/[Hard]/[LS]ComoEmpezar/overview.xml` | Help system | Onboarding instructions and forum URL loaded by `helpmanager` |

### 8.2 Error Handling Taxonomy

- **Strict Argument Assertions**: Newer DGS functions raise Lua runtime errors via `error(dgsGenAsrt(val, funcName, argIdx, expectedType, rangeStr, reason))`. Legacy paths (`dgs3DInterfaceSetFaceTo`, `arrowlist.lua`, `cmd.lua`) invoke raw `assert(cond, "Bad argument ...")`.
- **Soft Failure Returns**: Query and mutation functions return `false` without throwing when an element is detached (`dgs3DImageSetAttachedOffsets`, `dgs3DImageGetAttachedOffsets`, `dgs3DTextSetAttachedOffsets`, `dgs3DInterfaceSetAttachedOffsets`) or when DirectX VRAM allocation fails (`dxCreateRenderTarget` returning `false`).
- **ACL Denial**: Unauthorized console commands or protected Lua calls fail silently or emit MTA ACL access-denied warnings according to `acl.xml`.

### 8.3 Known Implementation Edge Cases and Pitfalls

Reimplementations should deliberately correct six defects observed in the source artifacts:

1. **Range check before type check and inverted error string in DGS**: In `3dimage.lua`, `3dline.lua`, and `3dtext.lua`, numeric comparisons (`dimension >= -1 and dimension <= 65535`, `interior >= -1`, `index >= 1 and index <= #lData`) execute before verifying `type(arg) == "number"`, causing an unhandled Lua metamethod comparison error on non-numeric inputs. Furthermore, `inRange and "Out Of Range"` passes `false` instead of `"Out Of Range"` when out of bounds; invert the guard to `type(val) == "number"` first and `not inRange and "Out Of Range"`.
2. **Diagnostic typo in `dgsArrowListAddItem`**: The `assert(step > 0, ...)` message concatenates `type(rangeEnd)` instead of `step`.
3. **Unused parameters on offset getters**: `dgs3DImageGetAttachedOffsets`, `dgs3DTextGetAttachedOffsets`, and `dgs3DLineGetAttachedOffsets` declare trailing `offX, offY, offZ` (and rotation) parameters in their signatures that are ignored internally.
4. **ACL privilege inversion and command-name drift in `acl.xml`**: Probationary `Moderador A Pruebas` grants `command.setskin` and `command.givevehicle` (`true`), whereas full `Moderador` denies both (`false`). Additionally, `Default` defines supervisor rights `command.darencfacc`, `command.darencayudas`, `command.darencfam`, and `command.darayudante`, while `Moderador` declares `command.darsfacc`, `command.darsasesor`, `command.darsgrupos`, and `command.darasesor`. Normalize both command sets against the implementing admin script.
5. **Dual client script files in `Chaleco-accesorio`**: Both `resources/[Basic]/Chaleco-accesorio/client.lua` and `resources/[Basic]/Chaleco-accesorio/cliente.lua` exist; load only one in the resource manifest to prevent duplicated event listeners and double-attached armor meshes.
6. **Hardcoded staff accounts in `acl.xml`**: Strip embedded player account bindings (`user.Reynaldo_Lopez`, `user.Leon_Kennedy`, `user.Russell_Brown`, `user.Ronald_Cammont`, `user.Agustin_Gonzales`, `user.Juan_Perez`, `user.Alexander_Volkanovski`, `user.Nicolas_Es`, `user.Breee_Breee`) before production deployment.

### 8.4 Deployment Topology

Deploy onto a Linux or Windows MTA:SA dedicated server instance alongside a reachable MySQL database. Place `mtaserver.conf`, `acl.xml`, and the `resources` tree inside the MTA:SA server deathmatch directory, configure firewall rules for the MTA UDP game port and TCP HTTP resource download port, and lock down `webadmin` credentials and MySQL network access to private interfaces.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Verification Commands

Lua scripts are interpreted directly by MTA:SA with no compilation step. Use `luac` for offline syntax checks and the MTA:SA server console with client `debugscript 3` for runtime validation:

```bash
# 1. Offline Lua 5.1 syntax verification across inspected modules
luac -p resources/[Extra]/dgs/Core/3dimage.lua resources/[Extra]/dgs/Core/3dinterface.lua
luac -p resources/[Extra]/dgs/Core/3dline.lua resources/[Extra]/dgs/Core/3dtext.lua
luac -p resources/[Extra]/dgs/Core/arrowlist.lua resources/[Extra]/dgs/Core/cmd.lua
luac -p resources/[Extra]/dgs/Core/combobox.lua resources/givecash/giveCash.lua

# 2. Server startup (run from the MTA:SA server installation directory)
./mta-server64

# 3. Runtime verification in the MTA:SA server console
# refreshall
# start dgs
# start dxLibrary
# start MySQL
```

Testing checklist:

- **DGS Unit Harness**: Exercise table-based and positional constructors, out-of-range `dimension` (`-2`, `65536`), `interior` (`-2`), non-numeric arguments, `dgs3DInterfaceSetResolution` reallocation, `dgsGetIntersection` parallel and behind-camera rays, `dgsArrowListAddItem` with `step <= 0`, and `dgsCmdAddEventToWhiteList` rule matching.
- **RBAC Matrix Audit**: Verify every staff group in `acl.xml` cannot invoke higher-tier commands, confirm `Default` permits only `function.fetchRemote`, and resolve the `Moderador` vs `Moderador A Pruebas` delta.
- **End-to-End RP Smoke Test**: Connect two test clients with `debugscript 3`, verify MySQL login hydration, cash transfer (`givecash`), house entry (`Casas`), trucker route completion (`Camionero`), weapon reload (`armarecargar`), and `[Logs]` emission with zero client or server script warnings.

### 9.2 Ordered Reimplementation Roadmap

1. **Server Core & RBAC**: Author `mtaserver.conf` and a clean `acl.xml` preserving the staff hierarchy without hardcoded personal accounts.
2. **Persistence Layer**: Implement MySQL connection pooling, schema bootstrap, and synced client-server player state in the `MySQL` resource (`exports.lua`, `datas.lua`, `datac.lua`, `cliente.lua`, `Exp_code.lua`).
3. **DirectX UI Layer**: Rebuild DGS core modules (`dgsElementData`, `dgsSetData`, `dgsGenAsrt`, 2D widgets, and 3D primitives with fixed range checks) and `dxLibrary` dynamic export loader (`exports.dxlib:dxGetLibrary()`).
4. **Core RP Systems**: Implement authentication, economy (`givecash`, `nlcoins`), housing (`Casas`), factions and LSPD (`Facciones`), weapons and gear (`Armas`, `armarecargar`, `Chaleco-accesorio`, `Cuerda`), and jobs (`Camionero`, `Carpintero`).
5. **Governance, Utilities & World Maps**: Add the six `[Logs]` trackers, `helpmanager` with `overview.xml`, `Personal`, `cambiarasiento`, `kchaticon`, admin `reports.xml`, and `[mapeos-3d]` and `[mapeos]` world scripts.

### Grounded Source Provenance

- **Root & Configuration Files (4)**: `README.md`, `LICENSE`, `acl.xml`, `mtaserver.conf`.
- **DGS Core Inspected Modules (10)**: `resources/[Extra]/dgs/Core/3dimage.lua`, `resources/[Extra]/dgs/Core/3dinterface.lua`, `resources/[Extra]/dgs/Core/3dline.lua`, `resources/[Extra]/dgs/Core/3dtext.lua`, `resources/[Extra]/dgs/Core/arrowlist.lua`, `resources/[Extra]/dgs/Core/browser.lua`, `resources/[Extra]/dgs/Core/button.lua`, `resources/[Extra]/dgs/Core/checkbox.lua`, `resources/[Extra]/dgs/Core/cmd.lua`, `resources/[Extra]/dgs/Core/combobox.lua`.
- **`dxLibrary` Files (7)**: `resources/dxLibrary/README.md`, `resources/dxLibrary/meta.xml`, `resources/dxLibrary/examples.lua`, `resources/dxLibrary/draw/button.lua`, `resources/dxLibrary/draw/checkbox.lua`, `resources/dxLibrary/draw/edit.lua`, `resources/dxLibrary/draw/gridlist.lua`.
- **Persistence, Economy & RP Gameplay Files (23)**: `resources/[NextLife-R]/MySQL/Exp_code.lua`, `resources/[NextLife-R]/MySQL/cliente.lua`, `resources/[NextLife-R]/MySQL/datac.lua`, `resources/[NextLife-R]/MySQL/datas.lua`, `resources/[NextLife-R]/MySQL/exports.lua`, `resources/[NextLife-R]/nlcoins/MCoins_C.lua`, `resources/givecash/meta.xml`, `resources/givecash/giveCash.lua`, `resources/[Hard]/Casas/client.lua`, `resources/[Hard]/Casas/server.lua`, `resources/[Hard]/Facciones/binds_c.lua`, `resources/[Hard]/Facciones/blur.lua`, `resources/[Hard]/Facciones/c.lua`, `resources/[Hard]/Facciones/division_lspd.lua`, `resources/[Hard]/[LS]ComoEmpezar/overview.xml`, `resources/[Basic]/Armas/cliente.lua`, `resources/[Basic]/Armas/server.lua`, `resources/[Basic]/Chaleco-accesorio/Server.lua`, `resources/[Basic]/Chaleco-accesorio/client.lua`, `resources/[Basic]/Chaleco-accesorio/cliente.lua`, `resources/[Basic]/Cuerda/main_client.lua`, `resources/armarecargar/client.lua`, `resources/armarecargar/meta.xml`.
- **Jobs, Logs, Admin, Utilities & Map Files (30)**: `resources/[Jobs]/Camionero/cliente.lua`, `resources/[Jobs]/Camionero/misionpos.lua`, `resources/[Jobs]/Camionero/save.lua`, `resources/[Jobs]/Camionero/server.lua`, `resources/[Jobs]/Carpintero/carp_cliente.lua`, `resources/[Jobs]/Carpintero/carp_server.lua`, `resources/[Logs]/Logs-Joinquit/logs.lua`, `resources/[Logs]/Logs-NOMBRES/logs.lua`, `resources/[Logs]/Logs-Vehs/logs.lua`, `resources/[Logs]/Logs-baneos/logs.lua`, `resources/[Logs]/logs-anuncios/anuncios.lua`, `resources/[Logs]/logs-armas/logs.lua`, `resources/[admin]/admin/conf/reports.xml`, `resources/[new-resources]/Personal/Personal.lua`, `resources/[new-resources]/cambiarasiento/server.lua`, `resources/[new-resources]/helpmanager/helpmanager_client.lua`, `resources/[new-resources]/helpmanager/helpmanager_server.lua`, `resources/[new-resources]/kchaticon/kchaticon.lua`, `resources/[mapeos-3d]/Borrar-Rejas/mapEditorScriptingExtension_c.lua`, `resources/[mapeos-3d]/Borrar-Rejas/mapEditorScriptingExtension_s.lua`, `resources/[mapeos-3d]/Calles-Mod/script.lua`, `resources/[mapeos-3d]/ConceGrotti/script.lua`, `resources/[mapeos-3d]/Franklin/Marker.lua`, `resources/[mapeos-3d]/Franklin/Marker2.lua`, `resources/[mapeos]/CochesGrotti/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/CochesGrotti/mapEditorScriptingExtension_s.lua`, `resources/[mapeos]/Estacionamiento/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/Estacionamiento/mapEditorScriptingExtension_s.lua`, `resources/[mapeos]/Estado-Renta/mapEditorScriptingExtension_c.lua`, `resources/[mapeos]/Estado-Renta/mapEditorScriptingExtension_s.lua`.
- **Inspected DGS Symbols (132)**: `dgsCreate3DImage`, `dgs3DImageGetImage`, `dgs3DImageSetImage`, `dgs3DImageSetSize`, `dgs3DImageGetSize`, `dgs3DImageGetDimension`, `dgs3DImageSetDimension`, `dgs3DImageGetInterior`, `dgs3DImageSetInterior`, `dgs3DImageAttachToElement`, `dgs3DImageIsAttached`, `dgs3DImageDetachFromElement`, `dgs3DImageSetAttachedOffsets`, `dgs3DImageGetAttachedOffsets`, `dgs3DImageSetPosition`, `dgs3DImageGetPosition`, `dgsSetFilterShaderData`, `dgsCreate3DInterface`, `dgsDrawMaterialLine3D`, `dgsCalculate3DInterfaceMouse`, `dgsGetIntersection`, `dgs3DInterfaceSetRotation`, `dgs3DInterfaceGetRotation`, `dgs3DInterfaceSetFaceTo`, `dgs3DInterfaceGetFaceTo`, `dgs3DInterfaceSetBlendMode`, `dgs3DInterfaceGetBlendMode`, `dgs3DInterfaceSetPosition`, `dgs3DInterfaceGetPosition`, `dgs3DInterfaceSetSize`, `dgs3DInterfaceGetSize`, `dgs3DInterfaceGetDimension`, `dgs3DInterfaceSetDimension`, `dgs3DInterfaceGetInterior`, `dgs3DInterfaceSetInterior`, `dgs3DInterfaceSetResolution`, `dgs3DInterfaceGetResolution`, `dgs3DInterfaceAttachToElement`, `dgs3DInterfaceIsAttached`, `dgs3DInterfaceDetachFromElement`, `dgs3DInterfaceSetAttachedOffsets`, `dgs3DInterfaceGetAttachedOffsets`, `dgsCreate3DLine`, `dgs3DLineAddLine`, `dgs3DLineRemoveLine`, `dgs3DLineSetItemPosition`, `dgs3DLineGetItemPosition`, `dgs3DLineSetItemWidth`, `dgs3DLineGetItemWidth`, `dgs3DLineSetItemColor`, `dgs3DLineGetItemColor`, `dgs3DLineGetDimension`, `dgs3DLineSetDimension`, `dgs3DLineGetInterior`, `dgs3DLineSetInterior`, `dgs3DLineAttachToElement`, `dgs3DLineIsAttached`, `dgs3DLineDetachFromElement`, `dgs3DLineSetAttachedOffsets`, `dgs3DLineGetAttachedOffsets`, `dgs3DLineSetPosition`, `dgs3DLineGetPosition`, `dgs3DLineSetRotation`, `dgs3DLineGetRotation`, `dgsCreate3DText`, `dgs3DTextGetDimension`, `dgs3DTextSetDimension`, `dgs3DTextGetInterior`, `dgs3DTextSetInterior`, `dgs3DTextAttachToElement`, `dgs3DTextIsAttached`, `dgs3DTextDetachFromElement`, `dgs3DTextSetAttachedOffsets`, `dgs3DTextGetAttachedOffsets`, `dgs3DTextSetPosition`, `dgs3DTextGetPosition`, `dgsCreateArrowList`, `dgsArrowListAddItem`, `dgsArrowListRemoveItem`, `dgsArrowListSetItemText`, `dgsArrowListGetItemText`, `dgsArrowListGetItemValue`, `dgsArrowListSetItemValue`, `dgsArrowListGetItemRange`, `dgsArrowListSetItemRange`, `dgsArrowListGetItemTranslationTable`, `dgsArrowListSetItemTranslationTable`, `dgsArrowListSetItemStep`, `dgsArrowListGetItemStep`, `dgsArrowListGetItemTranslatedValue`, `dgsArrowListClear`, `checkALScrollBar`, `configArrowList`, `dgsCreateBrowser`, `dgsCreateButton`, `dgsCreateCheckBox`, `dgsCheckBoxGetSelected`, `dgsCheckBoxSetSelected`, `dgsCheckBoxSetHorizontalAlign`, `dgsCheckBoxSetVerticalAlign`, `dgsCheckBoxGetHorizontalAlign`, `dgsCheckBoxGetVerticalAlign`, `dgsCreateCmd`, `dgsCmdSetMode`, `dgsCmdClearText`, `dgsCmdAddEventToWhiteList`, `dgsCmdRemoveEventFromWhiteList`, `dgsCmdRemoveAllEvents`, `dgsCmdIsInWhiteList`, `outputCmdMessage`, `receiveCmdEditInput`, `dgsGetChars`, `dgsCmdGetEdit`, `configCMD`, `dgsCmdAddCommandHandler`, `dgsCmdRemoveCommandHandler`, `dgsCreateComboBox`, `dgsComboBoxSetCaptionText`, `dgsComboBoxGetText`, `dgsComboBoxGetCaptionText`, `dgsComboBoxSetEditEnabled`, `dgsComboBoxGetEditEnabled`, `dgsComboBoxSetBoxHeight`, `dgsComboBoxGetBoxHeight`, `dgsComboBoxAddItem`, `dgsComboBoxSetItemText`, `dgsComboBoxGetItemText`, `dgsComboBoxSetItemData`, `dgsComboBoxGetItemData`, `dgsComboBoxGetItemCount`.