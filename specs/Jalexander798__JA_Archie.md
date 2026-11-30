# Jalexander798/JA_Archie — Reimplementation Specification

- **Rank**: 39
- **Repository**: `Jalexander798/JA_Archie`
- **URL**: https://github.com/Jalexander798/JA_Archie
- **Commit / Snapshot**: `6e9624471902eac2a8755a5cd7da4a80d835e268` (`git_blobless`, branch `archi-theme`)

## 1. Purpose and Scope

`JA_Archie` is a fork (branch `archi-theme`) of **Archi** (`com.archimatetool:archi`, version `5.4.0-SNAPSHOT`), an open-source, cross-platform desktop editor and headless automation runtime for creating, analyzing, and visualizing ArchiMate Enterprise Architecture models aligned with TOGAF and The Open Group ArchiMate 3.2 specification.

**Core Capabilities:**
- **ArchiMate Visual Modeling**: Eclipse RCP desktop workbench supporting ArchiMate elements, relationships (including Specialization relationships), folder hierarchies, multi-view diagrams, Zest graph visualization, embedded browser views, and UI theming.
- **Concept Specialization**: User-defined stereotypes (Specializations) with uniqueness constraints, instance counting, and optional custom imagery for non-Junction elements.
- **Freeform Canvas Toolkit**: Extensible non-ArchiMate canvas editor (`com.archimatetool.canvas`) supporting blocks, sticky notes, images, connections, drag-and-drop media, and reusable `.archicanvas` templates.
- **Validation, Help, and Reporting**: Model validator (`com.archimatetool.hammer`), dynamic contextual Hints and Eclipse Help documentation, SVG export, HTML reports, JasperReports, CSV import and export, model-to-model import, and Open Group ArchiMate XML Exchange.
- **Headless CLI Automation**: Scriptable OSGi application (`com.archimatetool.commandline.app`) executing pluggable CLI providers for model creation, loading, saving, and batch export or import.

**Explicit Non-Goals:**
- No hosted HTTP API server, network daemon, or multi-user relational database backend; all state is persisted as local EMF XML and `.archicanvas` files.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is written predominantly in **Java 17** (2,142 Java files, plus 215 HTML, 45 CSS, and 3 JavaScript assets for help, hints, themes, and reports) and assembled as an OSGi bundle ecosystem using **Apache Maven** with **Eclipse Tycho** (`tycho-build` core extension declared in `.mvn/extensions.xml`).

| Layer | Technology or Artifact | Version or Source | Role |
| :--- | :--- | :--- | :--- |
| Language & Bytecode | Java (`maven.compiler.source`, `maven.compiler.target`) | Java 17 (UTF-8) | Core compilation and runtime baseline |
| Build & Packaging | Maven + Eclipse Tycho (`tycho-maven-plugin`, `tycho-packaging-plugin`, `tycho-compiler-plugin`, `tycho-p2-director-plugin`, `tycho-p2-repository-plugin`) | `${tycho-version}` | OSGi manifest-first builds, p2 update site, and native RCP product archives |
| Platform Target | Eclipse Release Train p2 Repository | `https://download.eclipse.org/releases/2024-06` | Eclipse RCP, Equinox OSGi, SWT, JFace, EMF Ecore, Eclipse Help, Tabbed Properties |
| Graphical Stack | Bundled `org.eclipse.draw2d`, `org.eclipse.gef`, `org.eclipse.zest.core`, `org.eclipse.zest.layouts` | In-tree OSGi modules | 2D vector figure rendering, GEF MVC diagram editors, Zest graph layouts |
| XML & Reporting | `com.archimatetool.jdom`, `com.archimatetool.jasperreports`, `com.archimatetool.reports`, `com.archimatetool.export.svg`, `org.opengroup.archimate.xmlexchange` | In-tree OSGi modules | XML parsing, JasperReports, HTML reports, SVG export, Open Group XML Exchange |
| Testing | `tycho-surefire-plugin`, Eclipse Orbit p2 (`JUnit`, `Mockito`) | `https://download.eclipse.org/tools/orbit/simrel/orbit-aggregation/release/4.32.0` | Headless and UI OSGi bundle test execution (`useJDK=BREE`) |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a flat multi-module Eclipse Tycho reactor rooted at `pom.xml`, comprising **29 core OSGi plugins and features**, **2 product and p2 repository modules** (activated via the `product` profile), and **15 test modules** under `tests/pom.xml` (activated by default via the `tests` profile). Core extensibility relies on Eclipse Equinox extension points rather than compile-time coupling between plugins.

| Subsystem | Module Bundles | Grounded Manifests and Key Files | Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| Build & Packaging | Root reactor, `com.archimatetool.editor.product`, `com.archimatetool.editor.site`, `com.archimatetool.editor.feature`, `com.archimatetool.gef.feature` | `pom.xml`, `.mvn/extensions.xml`, `com.archimatetool.editor.product/pom.xml`, `com.archimatetool.editor.site/pom.xml`, `com.archimatetool.editor.site/category.xml`, `com.archimatetool.editor.feature/feature.xml`, `com.archimatetool.gef.feature/feature.xml` | Multi-platform target configuration, Eclipse feature aggregation, standalone `Archi` zip materialization, and p2 update site generation |
| Core Model & Workbench | `com.archimatetool.model`, `com.archimatetool.editor`, `com.archimatetool.editor.browser`, `com.archimatetool.editor.themes`, `com.archimatetool.widgets`, `com.archimatetool.templates`, `com.archimatetool.jdom` | `com.archimatetool.model/plugin.xml`, `com.archimatetool.editor/plugin.xml`, `com.archimatetool.editor/plugin_customization.ini`, `com.archimatetool.editor.browser/plugin.xml`, `com.archimatetool.editor.themes/plugin.xml`, `com.archimatetool.templates/plugin.xml` | EMF ArchiMate metamodel, RCP workbench shell, abstract GEF diagram editor framework, custom SWT widgets, browser host, CSS themes, and templates |
| Bundled Graphics | `org.eclipse.draw2d`, `org.eclipse.gef`, `org.eclipse.zest.core`, `org.eclipse.zest.layouts`, `com.archimatetool.zest` | `org.eclipse.draw2d/about.ini`, `org.eclipse.gef/about.ini`, `org.eclipse.gef/plugin.xml`, `com.archimatetool.zest/plugin.xml` | Embedded Draw2D, GEF, and Zest libraries plus Archi's interactive graph Visualizer view |
| Canvas Editor | `com.archimatetool.canvas` | `com.archimatetool.canvas/plugin.xml`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditor.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorPalette.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasModelFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/editparts/CanvasBlockEditPart.java` | Freeform canvas metamodel (`ICanvasPackage`), GEF editor, palette, drop target listeners, menu actions, property sections, and preferences |
| Validation & Help | `com.archimatetool.hammer`, `com.archimatetool.help` | `com.archimatetool.hammer/plugin.xml`, `com.archimatetool.help/plugin.xml`, `com.archimatetool.help/contexts.xml`, `com.archimatetool.help/toc.xml`, `com.archimatetool.help/toc_resources.xml`, `com.archimatetool.help/hints/specialization.html`, `com.archimatetool.help/help/Text/specializations_manager.html` | Model integrity validation, Eclipse Help TOCs, context IDs, and HTML Hints view content |
| Import, Export & Reports | `com.archimatetool.csv`, `com.archimatetool.export.svg`, `com.archimatetool.jasperreports`, `com.archimatetool.modelimporter`, `com.archimatetool.reports`, `org.opengroup.archimate.xmlexchange` | `com.archimatetool.csv/plugin.xml`, `com.archimatetool.export.svg/plugin.xml`, `com.archimatetool.jasperreports/plugin.xml`, `com.archimatetool.modelimporter/plugin.xml`, `com.archimatetool.reports/plugin.xml` | Bidirectional CSV, SVG vector export, JasperReports, HTML site generation, model merging, and Open Group XML Exchange |
| Headless CLI | `com.archimatetool.commandline` plus 5 `*.commandline` extension bundles (`csv`, `jasperreports`, `modelimporter`, `reports`, `xmlexchange`) | `com.archimatetool.commandline/plugin.xml`, `com.archimatetool.csv.commandline/plugin.xml`, `com.archimatetool.jasperreports.commandline/plugin.xml`, `com.archimatetool.modelimporter.commandline/plugin.xml`, `com.archimatetool.reports.commandline/plugin.xml` | Singleton headless Eclipse application (`CentralScrutinizer`) and pluggable CLI provider commands |
| Test Suite | `tests` aggregator (`com.archimatetool.testsupport` + 14 `*.tests` bundles) | `tests/pom.xml` | JUnit and Mockito test suites covering model, editor, canvas, CLI, CSV, SVG, validation, help, reports, JDOM, Zest, and XML Exchange |

## 4. Entry Points and Execution Flow

Archi executes in two mutually exclusive OSGi runtime modes, both bootstrapped through the Equinox launcher packaged by `com.archimatetool.editor.product/pom.xml`.

### 4.1 Interactive RCP Desktop Workbench
1. **Product Startup**: Equinox launches `com.archimatetool.editor.product` with default preferences loaded from `com.archimatetool.editor/plugin_customization.ini` and plugin `PreferenceInitializer` hooks (such as `com.archimatetool.canvas.preferences.PreferenceInitializer`).
2. **UI Contribution Discovery**: Eclipse Extension Registry resolves editors (`org.eclipse.ui.editors`), diagram editor factories (`com.archimatetool.editor.diagramEditorFactory`), object UI providers (`com.archimatetool.editor.objectUIProvider`), tabbed property sections (`org.eclipse.ui.views.properties.tabbed.propertySections`), dynamic menus (`org.eclipse.ui.menus`), and help hints (`com.archimatetool.help.hints`).
3. **Diagram Opening Flow**: When a user opens a view (`IDiagramModel`) from the model tree, the workbench queries registered `IDiagramEditorFactory` implementations. For a canvas view, `CanvasEditorFactory.isFactoryFor(model)` matches `model instanceof ICanvasModel`, creates `DiagramEditorInput(model)`, and activates `CanvasEditor` (`com.archimatetool.canvas.canvasEditor`) paired with `CanvasEditorActionBarContributor`.
4. **Editor Initialization**: `CanvasEditor.doCreatePartControl(parent)` registers context help (`HELP_ID`); `CanvasEditor.configureGraphicalViewer()` binds `CanvasModelEditPartFactory`, assigns `viewer.setContents(getModel())`, registers `CanvasEditorContextMenuProvider`, and attaches three SWT drop target listeners (`CanvasDiagramTransferDropTargetListener`, `FileTransferDropTargetListener`, `URLTransferDropTargetListener`).

### 4.2 Headless CLI Application
1. **Application Startup**: Launching the product binary targeting application ID `com.archimatetool.commandline.app` (`cardinality="singleton-global"`, `thread="main"`, `visible="true"` in `com.archimatetool.commandline/plugin.xml`) transfers control to `com.archimatetool.commandline.CentralScrutinizer`.
2. **Provider Resolution & Execution**: `CentralScrutinizer` discovers all extensions registered against `com.archimatetool.commandline.commandlineProvider`, parses command-line options contributed by each provider, maintains a shared "current model" context, and executes matched providers sequentially (for example: create or load model -> import CSV -> export CSV or reports -> save model).

```text
[RCP Mode]  Equinox -> com.archimatetool.editor.product -> Workbench & Model Tree
              -> IDiagramEditorFactory.isFactoryFor(IDiagramModel)
              -> CanvasEditorFactory.createEditorInput(model) -> CanvasEditor
                 -> configureGraphicalViewer() -> CanvasModelEditPartFactory + DnD Listeners

[CLI Mode]  Equinox (-application com.archimatetool.commandline.app)
              -> CentralScrutinizer
              -> Extension Registry: com.archimatetool.commandline.commandlineProvider
              -> Ordered execution on shared current model (Load | Create -> Import | Export -> Save)
```

## 5. Core Data Models, Schemas, and State

Archi separates semantic architecture data from visual diagram representations using **Eclipse Modeling Framework (EMF) Ecore** models. Every editable mutation is encapsulated in a GEF `Command` dispatched through a model-scoped `CommandStack` obtained via `IAdaptable.getAdapter(CommandStack.class)`.

### 5.1 ArchiMate Model and Specializations Domain
Defined in `com.archimatetool.model/plugin.xml` and documented in `com.archimatetool.help/hints/specialization.html` and `com.archimatetool.help/help/Text/specializations_manager.html`:
- **Model Tree Hierarchy**: Root ArchiMate model containing typed `IFolder` containers (including diagram Views folders validated by `NewCanvasExtensionContributionFactory.isDiagramFolder(IFolder)`), ArchiMate concepts (elements and relationships such as the **Specialization Relationship** in category *Other*), and `IDiagramModel` views.
- **Specialization (Stereotype) Entity**: Extends an existing ArchiMate element or relationship concept type with a custom `name` and optional graphical image.
  - **Uniqueness Invariant**: `(name, conceptType)` MUST be unique across a model; creating a duplicate name for the same concept type is forbidden.
  - **Image Restriction Invariant**: Element specializations may reference a custom rendered image, EXCEPT `Junction` specializations, which MUST NOT attach images.
  - **Referential Integrity Invariant**: Instance counts are derived from referencing concepts; deleting a specialization MUST clear references on all concepts pointing to it without deleting those concepts.

### 5.2 Canvas Ecore Metamodel (`ICanvasPackage`)
Registered in `com.archimatetool.canvas/plugin.xml` via `org.eclipse.emf.ecore.generated_package` and serialized to `.archicanvas` files by `com.archimatetool.canvas.model.util.CanvasResourceFactory`:
- **Primary Namespace URI**: `http://www.archimatetool.com/archimate/canvas`
- **Legacy Compatibility URI**: `http://www.bolton.ac.uk/archimate/canvas` (both URIs map to `com.archimatetool.canvas.model.ICanvasPackage` so historical models and templates deserialize seamlessly).

```java
// Core Canvas EMF and Editor Contracts (reconstructed from inspected imports & plugin.xml)
public interface ICanvasModel extends IDiagramModel { /* root canvas diagram */ }
public interface ICanvasModelBlock /* container node: children, text, notes, hint, lock */ {}
public interface ICanvasModelSticky /* colored note: RGB fill color, text, border */ {}
public interface ICanvasModelImage /* embedded raster image node */ {}
public interface ICanvasModelConnection /* typed line connector between canvas objects */ {}

public interface ICanvasEditor extends IDiagramModelEditor { /* HELP_ID, editor ID */ }

public interface ICreationFactory {
    boolean isUsedFor(IEditorPart editor);
    Object getNewObject();
    Object getObjectType();
}
```

### 5.3 Core State Invariants

| Domain Area | Invariant | Enforcing Component |
| :--- | :--- | :--- |
| Ecore Instantiation | New canvas objects MUST be constructed via `fTemplate.getEPackage().getEFactoryInstance().create(fTemplate)` to honor extension factories | `CanvasModelFactory.getNewObject` (`com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasModelFactory.java`) |
| Sticky Fill Elision | Custom sticky fill color string is stored ONLY when the palette `RGB` differs from `provider.getDefaultColor().getRGB()` | `CanvasModelFactory.getNewObject` |
| Self-Reference Prevention | A canvas diagram MUST NOT accept a drag-and-drop reference to itself (`element != getTargetDiagramModel()`) | `CanvasDiagramTransferDropTargetListener.isEnabled` |
| Undoable Model Mutations | Diagram creation and title edits MUST execute via GEF `Command` instances on the folder or editor `CommandStack` | `NewCanvasExtensionContributionFactory.NewCanvasAction.run`, `CanvasBlockEditPart.CanvasBlockDirectEditTitlePolicy` |
| Viewer Initialization Order | `viewer.setEditPartFactory(new CanvasModelEditPartFactory())` MUST execute strictly before `viewer.setContents(getModel())` | `CanvasEditor.configureGraphicalViewer` |
| Editor Type Isolation | `CanvasModelFactory` activates only when `editor instanceof ICanvasEditor`; `CanvasEditorFactory` activates only when `model instanceof ICanvasModel` | `CanvasModelFactory.isUsedFor`, `CanvasEditorFactory.isFactoryFor` |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Archi exposes no HTTP server endpoints. Its external surfaces are OSGi extension points, the headless CLI provider registry, file interchange formats, workbench UI contribution URIs, and OS drag-and-drop transfer protocols.

### 6.1 Eclipse Extension Points and Service Contracts

| Extension Point ID | Provider or Consumer | Registration Contract |
| :--- | :--- | :--- |
| `com.archimatetool.commandline.commandlineProvider` | Defined in `com.archimatetool.commandline/plugin.xml`; consumed by CLI bundles | Declares `id`, `name`, `description`, and implementing provider `class` executed by `CentralScrutinizer` |
| `org.eclipse.core.runtime.applications` | `com.archimatetool.commandline/plugin.xml` | Registers `com.archimatetool.commandline.app` (`singleton-global`, `main` thread) -> `CentralScrutinizer` |
| `com.archimatetool.editor.diagramEditorFactory` | `com.archimatetool.canvas/plugin.xml` | Registers `IDiagramEditorFactory` (`CanvasEditorFactory`) mapping `IDiagramModel` subtypes to editors and `EditPartFactory` instances |
| `com.archimatetool.editor.objectUIProvider` | `com.archimatetool.canvas/plugin.xml` | Registers 5 UI providers (`CanvasModelUIProvider`, `CanvasBlockUIProvider`, `CanvasStickyUIProvider`, `CanvasImageUIProvider`, `CanvasConnectionUIProvider`) queried via `ObjectUIFactory.INSTANCE.getProvider(object)` |
| `org.eclipse.ui.editors` | `com.archimatetool.canvas/plugin.xml` | Registers `com.archimatetool.canvas.canvasEditor` (`CanvasEditor`, `CanvasEditorActionBarContributor`, `default="false"`) |
| `org.eclipse.emf.ecore.generated_package` | `com.archimatetool.canvas/plugin.xml` | Binds `ICanvasPackage` to both `http://www.archimatetool.com/archimate/canvas` and `http://www.bolton.ac.uk/archimate/canvas` |
| `org.eclipse.emf.ecore.extension_parser` | `com.archimatetool.canvas/plugin.xml` | Binds file extension `archicanvas` to `CanvasResourceFactory` |
| `org.eclipse.ui.views.properties.tabbed.*` | `com.archimatetool.canvas/plugin.xml` | Contributes `hint.tab` (`afterTab="properties.tab"`, `HintContentSection`) and `notesSection` (`tab="main.tab"`, `afterSection="textContentSection"`, `NotesSection`) under `contributorId="com.archimatetool.editor"` |
| `com.archimatetool.help.hints` | `com.archimatetool.canvas/plugin.xml` | Associates HTML hint pages with class names `CanvasModel`, `CanvasModelBlock`, `CanvasModelImage`, `CanvasModelSticky`, and `CanvasModelConnection` |

### 6.2 Headless CLI Providers (`com.archimatetool.commandline.commandlineProvider`)

| Provider ID | Implementing Class | Source Manifest | Behavior on Current Model |
| :--- | :--- | :--- | :--- |
| `com.archimatetool.commandline.loadModelFromFileProvider` | `com.archimatetool.commandline.providers.LoadModelFromFileProvider` | `com.archimatetool.commandline/plugin.xml` | Loads an Archi model from disk and assigns it as the active current model |
| `com.archimatetool.commandline.createEmptyModelProvider` | `com.archimatetool.commandline.providers.CreateEmptyModelProvider` | `com.archimatetool.commandline/plugin.xml` | Instantiates a new empty model (optionally initialized from a template) as current model |
| `com.archimatetool.commandline.saveModelProvider` | `com.archimatetool.commandline.providers.SaveModelProvider` | `com.archimatetool.commandline/plugin.xml` | Persists the active current model to a target file path |
| `com.archimatetool.csv.commandline.exportProvider` | `com.archimatetool.csv.commandline.ExportCSVProvider` | `com.archimatetool.csv.commandline/plugin.xml` | Exports the active current model to CSV files |
| `com.archimatetool.csv.commandline.importProvider` | `com.archimatetool.csv.commandline.ImportCSVProvider` | `com.archimatetool.csv.commandline/plugin.xml` | Imports CSV data into the active current model |
| Additional CLI Extensions | JasperReports, Model Importer, HTML Reports, and Open Group XML Exchange providers | `com.archimatetool.jasperreports.commandline/plugin.xml`, `com.archimatetool.modelimporter.commandline/plugin.xml`, `com.archimatetool.reports.commandline/plugin.xml`, `pom.xml` (`org.opengroup.archimate.xmlexchange.commandline`) | Extend `commandlineProvider` with headless report generation, model merging, and Open Group XML Exchange operations |

### 6.3 Workbench Menu Injection URIs and Transfer Protocols
- **Eclipse Menu `locationURI` Hooks** (`com.archimatetool.canvas/plugin.xml`):
  - `popup:com.archimatetool.editor.treeModelView.new_menu?after=new_additions` (`NewCanvasExtensionContributionFactory`, `allPopups="true"`)
  - `popup:com.archimatetool.editor.treeModelView?after=open` (`SaveAsCanvasExtensionContributionFactory`, `allPopups="true"`)
  - `menu:new_menu?after=new_menu.ext` and `menu:com.archimatetool.menu.newDropdown?endof=com.archimatetool.menu.separatorNewDropdown` (`NewModelWithCanvasExtensionContributionFactory`, `allPopups="false"`)
- **Canvas Edit Menu Contributions** (`CanvasEditorActionBarContributor.contributeToEditMenu`): appends Text Positions submenu (`TextPositionAction.ACTION_IDS`), `BorderColorAction.ID`, and `LockObjectAction` to `GROUP_EDIT_MENU`.
- **Drag-and-Drop Protocols**:
  - Internal diagram transfer: `CanvasDiagramTransferDropTargetListener` accepts foreign `IDiagramModel` instances to insert diagram references.
  - Native OS file transfer: `FileTransferDropTargetListener` translates drop payloads and coordinates into `DiagramDropRequest` with `DND.DROP_COPY`.
  - Browser or OS URL transfer: `URLTransferDropTargetListener` subclasses `FileTransferDropTargetListener` with `URLTransfer.getInstance()`.
- **Interchange & Export Formats**: `.archicanvas` (Canvas EMF resource via `CanvasResourceFactory`), ArchiMate EMF model files, CSV (`com.archimatetool.csv`), SVG (`com.archimatetool.export.svg`), HTML reports (`com.archimatetool.reports`), JasperReports (`com.archimatetool.jasperreports`), and Open Group ArchiMate XML Exchange (`org.opengroup.archimate.xmlexchange`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 GEF MVC Diagram Lifecycle and Edit Policies
`CanvasEditor` (`com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditor.java`) extends `AbstractDiagramEditor` and orchestrates Draw2D figures, GEF `EditPart` controllers, and EMF models:
1. **Viewer Setup**: `configureGraphicalViewer()` installs `CanvasModelEditPartFactory` before `viewer.setContents(getModel())`, ensuring every node and connection in `ICanvasModel` maps to its corresponding controller (such as `CanvasBlockEditPart` for `ICanvasModelBlock`).
2. **Block EditPart Controller (`CanvasBlockEditPart`)**:
   - Extends `AbstractConnectedEditPart`, exposing nested children via `getModelChildren()` and inner container rendering via `getContentPane()`.
   - `createEditPolicies()` installs `EditPolicy.GRAPHICAL_NODE_ROLE` (`CanvasConnectionPolicy`) for link anchoring, `EditPolicy.COMPONENT_ROLE` (`PartComponentEditPolicy`) for deletion and orphaning, and DnD container policies.
   - `updateEditPolicies()` dynamically reconfigures edit policies in response to state changes (such as object locking).
   - `performRequest(Request req)` intercepts direct-edit requests to launch `createDirectEditManager()`, backed by `CanvasBlockDirectEditTitlePolicy` (`getDirectEditCommand` and `showCurrentEditValue`) so inline title changes flow through the GEF `CommandStack`.
3. **Context Menu & Help Binding**: `registerContextMenu(GraphicalViewer)` wraps the editor's `ActionRegistry` in `CanvasEditorContextMenuProvider` registered under `CanvasEditorContextMenuProvider.ID`. Context help resolves dynamically via `getContextChangeMask()`, `getContext(target)`, and `getSearchExpression(target)` against `org.eclipse.help.HelpSystem`.

### 7.2 Palette Construction and Leak-Free SWT Swatch Synthesis
`CanvasEditorPalette` (`com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorPalette.java`) constructs three ordered sections inside `AbstractPaletteRoot`:
1. Inherited selection and marquee tools (`createToolsGroup()`).
2. Elements group (`createElementsGroup()`): `CombinedTemplateCreationEntry` tools backed by `CanvasModelFactory` (blocks, images, and connections). Connection entries created via `createConnectionCreationToolEntry(eClass, type, name, description, icon)` instantiate `ExtConnectionCreationToolEntry` with `AbstractTool.PROPERTY_UNLOAD_WHEN_FINISHED = true` so the pointer automatically reverts after creating a single connection.
3. Palette separator followed by Stickies group (`createStickiesGroup()`): creates exactly 9 color-preset sticky tools using these RGB triplets: `(255,255,255)`, `(255,255,149)`, `(213,255,149)`, `(198,249,198)`, `(198,249,247)`, `(198,216,250)`, `(196,196,248)`, `(238,200,251)`, and `(247,196,196)`.

Each sticky icon is rendered dynamically at the display's DPI `zoom` in `createStickyEntry(r, g, b)` and explicitly frees native OS graphics handles:

```java
// Deterministic SWT swatch synthesis in CanvasEditorPalette.createStickyEntry
ImageDescriptor swatchDescriptor(int r, int g, int b) {
    return new ImageDescriptor() {
        @Override
        public ImageData getImageData(int zoom) {
            Image image = new Image(Display.getCurrent(), 16, 16);
            GC gc = new GC(image);
            gc.setBackground(new Color(r, g, b));
            gc.fillRectangle(0, 0, 15, 15);
            gc.drawRectangle(0, 0, 15, 15);
            gc.dispose();
            ImageData data = image.getImageData(zoom);
            image.dispose();
            return data;
        }
    };
}
```

### 7.3 Factory-Based Object Instantiation and Color Normalization
When a palette entry drops onto a canvas, `CanvasModelFactory.getNewObject()` executes:
1. Instantiates `EObject` via `fTemplate.getEPackage().getEFactoryInstance().create(fTemplate)`.
2. Looks up `IGraphicalObjectUIProvider provider = (IGraphicalObjectUIProvider) ObjectUIFactory.INSTANCE.getProvider(object)`.
3. For `ICanvasModelSticky`, checks if `fParam instanceof RGB rgb`; only if `!rgb.equals(provider.getDefaultColor().getRGB())`, converts the RGB via `ColorFactory.convertRGBToString(rgb)` and assigns the fill color (keeping default stickies theme-responsive and compact in XML).
4. Applies connection type parameters to `ICanvasModelConnection` and default geometry or properties to `ICanvasModelBlock` and `ICanvasModelImage`.

### 7.4 Drag-and-Drop Request Pipeline
```text
procedure handleDropOnCanvas(viewer, transferType, event):
  if transferType is InternalDiagramTransfer:
    element <- extractSelectedObject(event)
    if not (element instanceof IDiagramModel) or element == targetDiagramModel(viewer):
      reject drop
    create DiagramModelReference command at dropLocation
  else if transferType is FileTransfer or URLTransfer:
    event.detail <- DND.DROP_COPY
    req <- DiagramDropRequest(data = event.data, dropLocation = getDropLocation())
    command <- targetEditPart.getCommand(req)
    execute command on viewer CommandStack
```

### 7.5 Dynamic Menu Evaluation and Template Wizards
All three canvas menu factories (`NewCanvasExtensionContributionFactory`, `NewModelWithCanvasExtensionContributionFactory`, `SaveAsCanvasExtensionContributionFactory`) extend `ExtensionContributionFactory` and implement `Expression.evaluate(IEvaluationContext)` to inspect workbench selection dynamically:
- **New Canvas in Folder**: Enabled only when the selected `IFolder` passes `isDiagramFolder(folder)`. `NewCanvasAction.run()` constructs `ICanvasFactory.eINSTANCE.createCanvasModel()`, assigns the localized default title, and executes `NewDiagramCommand(fCurrentFolder, canvasModel, label)` on the folder's adapted `CommandStack`. `NewCanvasFromTemplateAction.run()` opens `NewCanvasFromTemplateWizard` inside `ExtendedWizardDialog` (`"NewCanvasFromTemplateWizard"`).
- **New Model with Canvas**: Guarded by the static `ENABLED` flag in `NewModelWithCanvasExtensionContributionFactory.createContributionItems`; upon `Window.OK` in `NewCanvasFromTemplateWizard`, loads `wizard.getTempModelFile()` as a new model.
- **Save Canvas as Template**: Enabled when an `ICanvasModel` is selected; `SaveCanvasAsTemplateAction.run()` opens `SaveCanvasAsTemplateWizard(fCurrentCanvasModel)` inside `ExtendedWizardDialog` (`"SaveCanvasAsTemplateWizard"`).

### 7.6 Specialization Management Rules
Documented in `com.archimatetool.help/help/Text/specializations_manager.html`:
- **Create**: Prompt for `(name, conceptType)`. Reject if a specialization with identical `(name, conceptType)` already exists in the model.
- **Image Binding**: Permit selecting or clearing an image for any element specialization except `Junction`; display the bound image whenever a specialized element is rendered in a View.
- **Delete**: Remove selected specialization entries and clear the specialization reference on all affected concepts while preserving those concepts intact.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration and Localization Matrix

| Configuration Artifact or Mechanism | Location | Purpose and Defaults |
| :--- | :--- | :--- |
| Maven Build Properties | `pom.xml` | `revision=5.4.0-SNAPSHOT`, `maven.compiler.source=17`, `maven.compiler.target=17`, `project.build.sourceEncoding=UTF-8`, `${tycho-version}` |
| Product Customization | `com.archimatetool.editor/plugin_customization.ini` | Eclipse RCP workbench default preferences loaded at product launch |
| Canvas Preferences | `com.archimatetool.canvas/plugin.xml` (`CanvasPreferencePage`, `PreferenceInitializer`) | Default canvas editor settings and Preferences UI page |
| UI Themes | `com.archimatetool.editor.themes/plugin.xml` | Eclipse E4 CSS theme definitions (repository branch `archi-theme`) |
| Feature Gate | `NewModelWithCanvasExtensionContributionFactory` (`ENABLED`) | Compile-time boolean guard controlling whether the New Model with Canvas menu item is contributed |
| Localization (i18n) | `com.archimatetool.canvas/src/com/archimatetool/canvas/Messages.java`, `CanvasEditorPlugin.getTemplatesFolder` | OSGi `NLS` externalized strings plus locale-aware template resolution using `FileLocator.find` with Eclipse `$nl$` lookup |

### 8.2 Error Handling and Edge Cases
- **Null Selection Guards**: Both `NewCanvasExtensionContributionFactory.NewCanvasAction.run()` and `SaveAsCanvasExtensionContributionFactory.SaveCanvasAsTemplateAction.run()` guard against null `fCurrentFolder` or `fCurrentCanvasModel`, logging diagnostic messages to `System.err` instead of throwing `NullPointerException`.
- **Bundle Resource Resolution Failures**: `CanvasEditorPlugin.getPluginFolder()` and `CanvasEditorPlugin.getTemplatesFolder()` catch `IOException` from `FileLocator.resolve(url)`, emit stack traces, and cache `fPluginFolder` after first resolution.
- **Legacy Namespace Deserialization**: Dual EPackage registration (`http://www.archimatetool.com/archimate/canvas` and `http://www.bolton.ac.uk/archimate/canvas`) prevents load failures on legacy `.archicanvas` files created under the University of Bolton namespace.
- **Self-Drop Cycles**: `CanvasDiagramTransferDropTargetListener.isEnabled` blocks dropping the active `IDiagramModel` onto itself, preventing infinite recursive diagram reference rendering.
- **Native SWT Handle Exhaustion**: `CanvasEditorPalette.createStickyEntry` disposes both `GC` and `Image` immediately after extracting `ImageData` to prevent OS GDI, Cocoa, or GTK handle leaks.
- **OS-Specific Test Execution**: `tests/pom.xml` defines an `osx` Maven profile activated automatically on macOS (`os.family=mac`) to handle Cocoa UI thread requirements during Tycho Surefire execution.

### 8.3 Packaging and Cross-Platform Deployment
Running the `product` profile builds `com.archimatetool.editor.product/pom.xml` (`packaging=eclipse-repository`, `product-id=com.archimatetool.editor.product`) and `com.archimatetool.editor.site/pom.xml` (`com.archimatetool.editor.site/category.xml`):
- **Materialized Targets**: Four environments declared in `pom.xml` `target-platform-configuration`: Windows (`win32`, `win32`, `x86_64`), Linux (`linux`, `gtk`, `x86_64`), macOS Intel (`macosx`, `cocoa`, `x86_64`), and macOS Apple Silicon (`macosx`, `cocoa`, `aarch64`).
- **Product Archives**: `tycho-p2-director-plugin` executes `materialize-products` and `archive-products` producing zip archives prefixed `Archi` with root directory `Archi`, resolving bundles from `source=targetPlatform` (`tycho-p2-repository-plugin` configures `skipArchive=true`, `includeAllDependencies=true` on product, `includeAllDependencies=false` on update site). Note from `com.archimatetool.editor.product/pom.xml`: switching `source` to `repository` is required when PGP-signed plugin metadata must propagate from repository artifacts.
- **JAR Naming Hygiene**: `tycho-packaging-plugin` emits bundles as `${project.artifactId}_${unqualifiedVersion}.${buildQualifier}` with `addMavenDescriptor=false`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Test, and Packaging Commands
All commands execute from the repository root containing `pom.xml` with JDK 17 and Apache Maven (passing `-Dtycho-version=<version>` when not set in user Maven settings):

```bash
# 1. Compile all 29 core OSGi bundles and execute all 14 test suites (default 'tests' profile)
mvn clean verify

# 2. Build cross-platform standalone Archi product zip archives and p2 site (skips tests profile)
mvn clean package -P product

# 3. Build both tests and product distributions together
mvn clean verify -P tests,product
```

- **Test Discovery**: `tests/pom.xml` invokes `tycho-surefire-plugin` (`useJDK=BREE`) to run all `AllTests` suites across 14 test bundles (`canvas`, `csv`, `commandline`, `editor`, `export.svg`, `hammer`, `help`, `jasperreports`, `jdom`, `model`, `modelimporter`, `reports`, `zest`, and `xmlexchange`), supported by shared fixtures in `com.archimatetool.testsupport`.
- **Running Built Artifacts**: Extract the platform-specific `Archi` zip archive generated by `com.archimatetool.editor.product/pom.xml`. Launch the `Archi` executable directly for the desktop RCP workbench, or pass `-application com.archimatetool.commandline.app` with provider flags to invoke `CentralScrutinizer` headlessly.

### 9.2 Ordered Reimplementation Roadmap
1. **Bootstrap Tycho & Target Platform**: Configure parent `pom.xml`, `.mvn/extensions.xml`, Java 17 compiler settings, Eclipse 2024-06 and Orbit 4.32.0 p2 repositories, and the four OSGi target environments.
2. **Implement Core EMF Metamodels**: Build `com.archimatetool.model` (ArchiMate 3.2 concepts, relationships, folders, views, and Specializations enforcing `(name, conceptType)` uniqueness, non-Junction imagery, and reference detachment on delete) plus `com.archimatetool.jdom`.
3. **Assemble Graphics & Workbench Shell**: Bundle Draw2D, GEF, and Zest modules; implement `com.archimatetool.editor` (`AbstractDiagramEditor`, `IDiagramEditorFactory`, `ObjectUIFactory`, `CommandStack` integration, tabbed properties, `plugin_customization.ini`), `com.archimatetool.widgets`, `com.archimatetool.editor.browser`, `com.archimatetool.editor.themes`, and `com.archimatetool.templates`.
4. **Implement Freeform Canvas Subsystem**: Build `com.archimatetool.canvas` with dual-URI `ICanvasPackage`, `CanvasResourceFactory` for `.archicanvas`, `CanvasEditor`, `CanvasEditorFactory`, `CanvasEditorPalette` (with the 9 RGB sticky presets and leak-free SWT swatch rendering), `CanvasModelFactory`, `CanvasBlockEditPart`, three DnD listeners, three `ExtensionContributionFactory` menu providers, property sections, and preferences.
5. **Add Validation, Visualization, and Help**: Implement `com.archimatetool.hammer`, `com.archimatetool.zest`, and `com.archimatetool.help` (TOCs, context IDs, and HTML Hints).
6. **Build Interchange, Reporting, and Headless CLI**: Implement CSV, SVG, HTML reports, JasperReports, model importer, and Open Group XML Exchange plugins; implement `com.archimatetool.commandline` (`CentralScrutinizer` + `commandlineProvider` extension point + load, create, and save providers) and wire each `*.commandline` extension bundle.
7. **Package Features, Product, and Tests**: Define `com.archimatetool.editor.feature`, `com.archimatetool.gef.feature`, `com.archimatetool.editor.product`, `com.archimatetool.editor.site`, and the 15 test modules under `tests/pom.xml`, verifying with `mvn clean verify -P tests,product`.

### Grounded Source Provenance

- **Build, Feature, Site, and Product Files**: `.mvn/extensions.xml`, `README.md`, `pom.xml`, `tests/pom.xml`, `com.archimatetool.editor.product/pom.xml`, `com.archimatetool.editor.site/pom.xml`, `com.archimatetool.editor.site/category.xml`, `com.archimatetool.editor.feature/feature.xml`, `com.archimatetool.gef.feature/feature.xml`.
- **Plugin Manifests, Customization, and Help Resources**: `com.archimatetool.canvas/plugin.xml`, `com.archimatetool.commandline/plugin.xml`, `com.archimatetool.csv/plugin.xml`, `com.archimatetool.csv.commandline/plugin.xml`, `com.archimatetool.editor/plugin.xml`, `com.archimatetool.editor/plugin_customization.ini`, `com.archimatetool.editor.browser/plugin.xml`, `com.archimatetool.editor.themes/plugin.xml`, `com.archimatetool.export.svg/plugin.xml`, `com.archimatetool.hammer/plugin.xml`, `com.archimatetool.help/contexts.xml`, `com.archimatetool.help/plugin.xml`, `com.archimatetool.help/toc.xml`, `com.archimatetool.help/toc_resources.xml`, `com.archimatetool.help/help/Text/specializations_manager.html`, `com.archimatetool.help/hints/specialization.html`, `com.archimatetool.jasperreports/plugin.xml`, `com.archimatetool.jasperreports.commandline/plugin.xml`, `com.archimatetool.model/plugin.xml`, `com.archimatetool.modelimporter/plugin.xml`, `com.archimatetool.modelimporter.commandline/plugin.xml`, `com.archimatetool.reports/plugin.xml`, `com.archimatetool.reports.commandline/plugin.xml`, `com.archimatetool.templates/plugin.xml`, `com.archimatetool.zest/plugin.xml`, `org.eclipse.draw2d/about.ini`, `org.eclipse.gef/about.ini`, `org.eclipse.gef/plugin.xml`.
- **Inspected Java Sources**: `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditor.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorActionBarContributor.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorContextMenuProvider.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorPalette.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasEditorPlugin.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/CanvasModelFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/ICanvasEditor.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/ICanvasImages.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/Messages.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/NewCanvasExtensionContributionFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/NewModelWithCanvasExtensionContributionFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/SaveAsCanvasExtensionContributionFactory.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/dnd/CanvasDiagramTransferDropTargetListener.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/dnd/FileTransferDropTargetListener.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/dnd/URLTransferDropTargetListener.java`, `com.archimatetool.canvas/src/com/archimatetool/canvas/editparts/CanvasBlockEditPart.java`.
- **Key Grounded Symbols**: `CanvasEditor` (`doCreatePartControl`, `getPaletteRoot`, `configureGraphicalViewer`, `registerContextMenu`, `getContextChangeMask`, `getContext`, `getSearchExpression`), `CanvasEditorActionBarContributor` (`contributeToEditMenu`), `CanvasEditorContextMenuProvider`, `CanvasEditorFactory` (`getEditorID`, `createEditorInput`, `isFactoryFor`, `createEditPartFactory`), `CanvasEditorPalette` (`createElementsGroup`, `createStickiesGroup`, `createConnectionCreationToolEntry`, `createStickyEntry`), `CanvasEditorPlugin` (`getTemplatesFolder`, `getPluginFolder`), `CanvasModelFactory` (`isUsedFor`, `getNewObject`, `getObjectType`), `ICanvasEditor`, `ICanvasImages`, `Messages`, `NewCanvasExtensionContributionFactory` (`createContributionItems`, `isDiagramFolder`, `NewCanvasAction`, `NewCanvasFromTemplateAction`, `evaluate`), `NewModelWithCanvasExtensionContributionFactory` (`NewModelWithCanvasAction`), `SaveAsCanvasExtensionContributionFactory` (`SaveCanvasAsTemplateAction`), `CanvasDiagramTransferDropTargetListener` (`isEnabled`), `FileTransferDropTargetListener` (`updateTargetRequest`, `createTargetRequest`, `getNativeDropRequest`, `getTargetDiagramModel`, `handleDragOver`), `URLTransferDropTargetListener`, `CanvasBlockEditPart` (`getModelChildren`, `createFigure`, `getModel`, `createEditPolicies`, `updateEditPolicies`, `getContentPane`, `refreshFigure`, `getAdapter`, `performRequest`, `createDirectEditManager`, `CanvasBlockDirectEditTitlePolicy`, `getDirectEditCommand`, `showCurrentEditValue`), `CentralScrutinizer`, `LoadModelFromFileProvider`, `CreateEmptyModelProvider`, `SaveModelProvider`, `ExportCSVProvider`, `ImportCSVProvider`, `ICanvasPackage`, and `CanvasResourceFactory`.