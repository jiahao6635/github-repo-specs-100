# jeffgoldenson/jeffgoldenson.github.io — Reimplementation Specification

- **Rank**: 93
- **Repository**: `jeffgoldenson/jeffgoldenson.github.io`
- **URL**: https://github.com/jeffgoldenson/jeffgoldenson.github.io
- **Commit / Snapshot**: `19480aa8f4d140eb0fc35e6b9b7f53570981ed32` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`jeffgoldenson/jeffgoldenson.github.io` is a personal GitHub Pages static web repository (`MIT` license) consolidating three architectural subsystems:

1. **Tachyons Functional CSS System**: A root-level PostCSS build (`package.json`, `bower.json`, `css/tachyons.css`, and 30 modular CSS partials) delivering a mobile-first, single-purpose utility stylesheet with an 8px baseline grid, 490 accessible color combinations, ~14 kB gzipped footprint, and strict selector-immutability linting.
2. **Library License Interactive Web Application and Catalog**: A client-side reactive license drafting interface (`librarylicense/design.html`) pairing Bret Victor-style Tangle scrubbing parameters, live party-name synchronization, hover clause highlighting, and browser-side jsPDF export, alongside a static JSON showcase catalog (`librarylicense/js/ingredients.json`) of Harvard Library Innovation Lab and Library Test Kitchen projects and contributors.
3. **Bundled Legacy DOMPDF Engine**: An archived LGPL-licensed PHP HTML-to-PDF layout and vector rendering library (`librarylicense/_old/dompdf-master/composer.json` and 12 core CSS 2.1 layout, table-grid, and canvas classes).

**Scope and Non-Goals**: A clean reimplementation reproduces the Tachyons stylesheet pipeline, the `librarylicense/design.html` interactive UI, the `librarylicense/js/ingredients.json` dataset contract, and optionally the DOMPDF layout-to-canvas engine. No database, authentication layer, or live backend REST service exists. Crucially, the nine legacy PHP directory shims (`librarylicense/index.php` and eight sibling index files) contain compromised shared-hosting octal-encoded `@include` injections; reimplementations MUST omit all malicious PHP shims and serve static HTML cleanly.

## 2. Tech Stack, Runtime, and Dependencies

- **CSS Build Toolchain**: Node.js and npm driving PostCSS compilation via `tachyons-cli`, selector-mutation linting via `immutable-css-cli`, and filesystem watching via `watch`; legacy Bower metadata is declared in `bower.json`.
- **Browser Runtime**: Standards-compliant HTML5, CSS, and ES5-compatible browser JavaScript runtime executing `librarylicense/design.html`.
- **Legacy PDF Runtime**: PHP 5.x-compatible runtime with `DOMDocument`, `DOMXpath`, `mbstring` (`mb_strtolower`), Composer classmap autoloading (`librarylicense/_old/dompdf-master/composer.json`), and optional `PDFLib` extension or bundled pure-PHP `CPDF_Adapter` backend.

| Ecosystem | Package or Library | Version | Source Manifest or File | Role |
| :--- | :--- | :--- | :--- | :--- |
| npm (dev) | `tachyons-cli` | `^1.0.11` | `package.json` | Compiles and minifies PostCSS partials into `css/tachyons.css` |
| npm (dev) | `tachyons-modules` | `^1.1.10` | `package.json` | Functional CSS module dependency bundle |
| npm (dev) | `normalize.css` | `^7.0.0` | `package.json` | Cross-browser CSS reset prepended to `css/tachyons.css` |
| npm (dev) | `immutable-css-cli` | `^1.1.1` | `package.json` | Strict linter preventing duplicate CSS class mutations |
| npm (dev) | `watch` | `^1.0.2` | `package.json` | Watches CSS partials and triggers rebuilds |
| npm (dev) | `copy-files` | `^0.1.0` | `package.json` | Build-time static file copy helper |
| Composer | `php-font-lib` (vendor `phenx`) | `0.2.*` | `librarylicense/_old/dompdf-master/composer.json` | Font metric parsing and embedding for DOMPDF (LGPL) |
| Browser JS | jQuery and jQuery UI | `1.7.1`, `1.8.17` | `librarylicense/design.html` | DOM ready orchestration, delegated hover and `keyup` events |
| Browser JS | Tangle and TangleKit (MooTools, sprintf, BVTouchable) | Legacy vendored | `librarylicense/design.html` | Reactive numeric scrubbing controls inside `#active` |
| Browser JS | jsPDF (addimage, standard_fonts_metrics, split_text_to_size, from_html), FileSaver, BlobBuilder | Legacy vendored | `librarylicense/design.html` | Client-side HTML-to-PDF generation and download |
| Browser CSS | Bootstrap (base and responsive), Typeplate, TangleKit, Google Fonts `PT Serif` | Legacy vendored | `librarylicense/design.html` | Grid layout, typography, and reactive control styling |

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured into three loosely coupled trees: the root Tachyons stylesheet distribution, the `librarylicense` interactive frontend and portfolio catalog, and the archived `dompdf` PHP rendering core nested under the legacy `_old` tree.

| Repository Path(s) | Subsystem | Responsibility |
| :--- | :--- | :--- |
| `README.md`, `package.json`, `bower.json` | Root Tachyons | Documentation, npm build and lint scripts, package entry metadata (`MIT`) |
| `css/tachyons.css` | Root Tachyons | Compiled unminified stylesheet combining Normalize CSS v7.0.0 resets, utility classes, media and color variables, and debug rules |
| `src/_aspect-ratios.css`, `src/_box-sizing.css`, `src/_clears.css`, `src/_coordinates.css`, `src/_display.css`, `src/_flexbox.css`, `src/_floats.css`, `src/_heights.css` | Root Tachyons | Layout, box-model, flexbox, positioning, and height utility partials |
| `src/_background-position.css`, `src/_background-size.css`, `src/_images.css` | Root Tachyons | Background positioning, sizing, and responsive image partials |
| `src/_border-colors.css`, `src/_border-radius.css`, `src/_border-style.css`, `src/_border-widths.css`, `src/_borders.css`, `src/_box-shadow.css` | Root Tachyons | Border geometry, color, radius, style, width, and elevation partials |
| `src/_code.css`, `src/_colors.css`, `src/_font-family.css`, `src/_font-style.css`, `src/_font-weight.css`, `src/_letter-spacing.css`, `src/_line-height.css`, `src/_links.css` | Root Tachyons | Color palette, typography, code formatting, and link partials |
| `src/_forms.css`, `src/_hovers.css`, `src/_debug.css`, `src/_debug-children.css`, `src/_debug-grid.css` | Root Tachyons | Form styling, hover state utilities, and layout debugging overlays |
| `librarylicense/design.html` | Library License UI | Reactive license document editor (`setUpTangle`), clause highlighting, party input binding, and client PDF export scripts |
| `librarylicense/js/ingredients.json` | Portfolio Catalog | Structured JSON registry of 9 big projects, 5 small projects, and 16 contributor profiles |
| `librarylicense/index.php`, `librarylicense/Tangle-master/index.php`, `librarylicense/_old/index.php`, `librarylicense/bootstrap/index.php`, `librarylicense/css/index.php`, `librarylicense/datepicker/index.php`, `librarylicense/img/index.php`, `librarylicense/js/index.php`, `librarylicense/libs/index.php` | Compromised Legacy Shims | Historical shared-hosting PHP malware stubs executing octal-encoded `@include` directives (excluded from clean reimplementation) |
| `librarylicense/_old/dompdf-master/composer.json`, `librarylicense/_old/dompdf-master/include/autoload.inc.php` | DOMPDF Core | LGPL Composer metadata and case-normalized PHP class autoloader (`DOMPDF_autoload`, `__autoload`) |
| `librarylicense/_old/dompdf-master/include/attribute_translator.cls.php` | DOMPDF Styling | Translates legacy HTML presentational attributes into inline CSS via `Attribute_Translator` |
| `librarylicense/_old/dompdf-master/include/block_frame_decorator.cls.php`, `librarylicense/_old/dompdf-master/include/block_frame_reflower.cls.php`, `librarylicense/_old/dompdf-master/include/block_positioner.cls.php`, `librarylicense/_old/dompdf-master/include/absolute_positioner.cls.php`, `librarylicense/_old/dompdf-master/include/cellmap.cls.php` | DOMPDF Layout | Block line-box state, CSS 2.1 block reflow, float and clear handling, static and absolute positioning, and 2D table cell mapping |
| `librarylicense/_old/dompdf-master/include/canvas.cls.php`, `librarylicense/_old/dompdf-master/include/canvas_factory.cls.php`, `librarylicense/_old/dompdf-master/include/cached_pdf_decorator.cls.php`, `librarylicense/_old/dompdf-master/include/abstract_renderer.cls.php`, `librarylicense/_old/dompdf-master/include/block_renderer.cls.php` | DOMPDF Rendering | Backend `Canvas` contract, adapter factory (`Canvas_Factory`), CPDF page-object caching (`Cached_PDF_Decorator`), and border, outline, and background painting (`Abstract_Renderer`, `Block_Renderer`) |

## 4. Entry Points and Execution Flow

### 4.1 Stylesheet Build and Lint Flow (`package.json`)
1. `npm run build` chains `build:css` (compiling the Tachyons entry stylesheet into `css/tachyons.css`) followed by `build:minify` (invoking `tachyons` with `-m` to produce the minified output).
2. `npm start` delegates to `build:watch`, running `watch` over the source partials directory to re-execute `npm run build` on file change.
3. `npm run mutations` runs `immutable-css --strict` against the source entry stylesheet to enforce single-definition immutability for every utility class.

### 4.2 Interactive Browser Flow (`librarylicense/design.html`)
1. The browser loads stylesheets (TangleKit, Bootstrap, responsive Bootstrap, custom style, Typeplate, and Google Fonts `PT Serif`) and client scripts (jQuery, jQuery UI, jsPDF core with four plugins, FileSaver, BlobBuilder, custom license script, and Tangle with TangleKit).
2. On `$(document).ready`, the inline script calls `setUpTangle()`, binding a `Tangle` controller to `#active` with defaults `years = 5`, `months = 3`, `views = 5`, and `copies = 5`.
3. Delegated `mouseenter` and `mouseleave` listeners attached to `#active` toggle visual highlight classes across linked license terms, while `keyup` listeners synchronize text inputs (`.author-input`, `.publisher-input`, `.intermediary-input`) into matching document spans.
4. Client-side PDF generation serializes rendered license content through jsPDF, `BlobBuilder`, and `FileSaver`.

### 4.3 Legacy DOMPDF Execution Pipeline
1. `librarylicense/_old/dompdf-master/include/autoload.inc.php` registers `DOMPDF_autoload` (with legacy `__autoload` fallback) to resolve lowercase class files under `DOMPDF_INC_DIR`.
2. During DOM-to-frame preprocessing, `Attribute_Translator::translate_attributes` rewrites legacy HTML attributes into inline CSS declarations.
3. Layout traverses decorated frames: `Block_Positioner::position` and `Absolute_Positioner::position` compute coordinates; `Block_Frame_Reflower::reflow` computes widths, heights, floats, clears, and text alignments while mutating `Block_Frame_Decorator` line boxes; tables register rows and columns into `Cellmap`.
4. `Canvas_Factory::get_instance` instantiates a `Canvas` backend (optionally decorated by `Cached_PDF_Decorator::init`), `Block_Renderer::render` (extending `Abstract_Renderer`) paints boxes, backgrounds, borders, and outlines, and `Cached_PDF_Decorator::stream` or `output` persists cached page objects and emits the PDF.

### 4.4 Compromised PHP Stubs (Deprecated Legacy Artifacts)
`librarylicense/index.php`, `librarylicense/Tangle-master/index.php`, and `librarylicense/_old/index.php` execute an error-suppressed `@include` against an octal-obfuscated shared-hosting path targeting a hidden icon-extension file, then `echo @file_get_contents(...)` of a renamed backup HTML document. The remaining six stubs (`librarylicense/bootstrap/index.php`, `librarylicense/css/index.php`, `librarylicense/datepicker/index.php`, `librarylicense/img/index.php`, `librarylicense/js/index.php`, `librarylicense/libs/index.php`) execute only the same `@include` directive with no legitimate output. Clean reimplementations remove all nine files and serve static directory indexes directly.

## 5. Core Data Models, Schemas, and State

### 5.1 Reactive License UI State (`librarylicense/design.html`)

| State Key or Input Selector | Type | Default | Trigger Event | Synchronized Target Selector(s) | State Invariant |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Tangle.years` (`.years`) | integer | `5` | Tangle scrub; hover on `#active` | `.years-variable` | `highlight` and `un-highlight` classes are mutually exclusive |
| `Tangle.months` (`.months`) | integer | `3` | Tangle scrub; hover on `#active` | `.consecutive-months` | Mutually exclusive highlight toggle on enter and leave |
| `Tangle.views` (`.views`) | integer | `5` | Tangle scrub; hover on `#active` | `.online-views` | Mutually exclusive highlight toggle on enter and leave |
| `Tangle.copies` (`.copies`) | integer | `5` | Tangle scrub; hover on `#active` | `.sales-count` | Mutually exclusive highlight toggle on enter and leave |
| `.author-input` | string | empty | `keyup` | `.author` | Written via jQuery `.text(...)` (HTML-escaped) |
| `.publisher-input` | string | empty | `keyup` | `.publisher` | Written via jQuery `.text(...)` (HTML-escaped) |
| `.intermediary-input` | string | empty | `keyup` | `.intermediary` | Written via jQuery `.text(...)` (HTML-escaped) |

### 5.2 Portfolio Catalog Schema (`librarylicense/js/ingredients.json`)

```typescript
interface IngredientsCatalog {
  projects: {
    big: ProjectEntry[];   // 9 entries; non-empty description
    small: ProjectEntry[]; // 5 entries; empty description string
  };
  people: PersonEntry[];   // 16 entries (5 faculty or staff, 11 students)
}

interface ProjectEntry {
  name: string;
  image: string;           // Relative preview image URI
  "image-hover"?: string;  // Optional hover image URI (present on Library Hose)
  link: string;            // Absolute HTTP project URL
  description: string;
  contributors: string[];  // Non-empty contributor names
}

interface PersonEntry {
  name: string;
  image: string;           // Relative portrait image URI
  description: string;     // Bio or Course Blog link containing raw <a> HTML
  email?: string;          // Present on 5 staff entries; obfuscated with "(at)"
}
```

### 5.3 DOMPDF Layout and Rendering State Models

- **`Block_Frame_Decorator`** (`librarylicense/_old/dompdf-master/include/block_frame_decorator.cls.php`): Owns `$_line_boxes: Line_Box[]` and active line index `$_cl: int`. Invariant: upon `__construct` and `reset`, `$_line_boxes` contains exactly one initial `Line_Box($this)` and `$_cl === 0`. Each `Line_Box` tracks vertical origin `y`, accumulated width `w`, maximum height `h`, explicit line-break flag `br`, `tallest_frame`, and its ordered child `Frame[]`.
- **`Cellmap`** (`librarylicense/_old/dompdf-master/include/cellmap.cls.php`): Bound to a single `Table_Frame_Decorator`. Maintains mutable references to columns (`get_columns`, `get_column`, `set_columns`), rows (`get_rows`), active row pointer `$__row`, row and column totals (`get_num_rows`, `get_num_cols`), column-lock flag (`lock_columns`, `is_columns_locked`), and CSS `table-layout: fixed` boolean (`set_layout_fixed`, `is_layout_fixed`).
- **`Cached_PDF_Decorator`** (`librarylicense/_old/dompdf-master/include/cached_pdf_decorator.cls.php`): Holds `$_cache_id: string`, wrapped `$_pdf: CPDF_Adapter`, active CPDF object handle `$_current_page_id` (`null` after final flush), and font registry `$_fonts` persisted to `Page_Cache`.
- **`Attribute_Translator`** (`librarylicense/_old/dompdf-master/include/attribute_translator.cls.php`): Stateless class using static lookup tables `$__ATTRIBUTE_LOOKUP` (tag-to-attribute map), `$_font_size_lookup` (HTML font scale 1 through 7 to CSS sizes), mutable static cursor `$_last_basefont_size`, and internal attribute key `$_style_attr`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 CLI Build and Lint Commands (`package.json`)

| Command | Underlying Execution | Input and Output | Exit Status Semantics |
| :--- | :--- | :--- | :--- |
| `npm run build` | `npm run build:css && npm run build:minify` | Compiles Tachyons partials into `css/tachyons.css` and minified stylesheet | `0` if both succeed; non-zero on first failure |
| `npm run build:css` | `tachyons` on source entry stylesheet | Writes unminified output to `css/tachyons.css` | `0` on valid PostCSS compile; non-zero on syntax or I/O error |
| `npm run build:minify` | `tachyons -m` on source entry stylesheet | Writes minified stylesheet configured in `package.json` `style` field | `0` on success; non-zero on compile error |
| `npm run build:watch` | `watch "npm run build"` on source partials | Rebuilds outputs on any partial modification | Long-running until interrupted (`SIGINT` or `SIGTERM`) |
| `npm start` | Alias for `npm run build:watch` | Development watch loop | Long-running until interrupted |
| `npm run mutations` | `immutable-css --strict` on entry stylesheet | Audits all compiled selectors for redefinitions | `0` if zero mutations; non-zero if any selector is mutated |

### 6.2 Static HTTP Resources (GitHub Pages or Local Server)

| Method and Example URL | Backing File | Content Format | Status Codes |
| :--- | :--- | :--- | :--- |
| `GET https://jeffgoldenson.github.io/css/tachyons.css` | `css/tachyons.css` | Unminified CSS stylesheet (UTF-8) | `200` OK, `304` Not Modified, `404` Not Found |
| `GET https://jeffgoldenson.github.io/librarylicense/design.html` | `librarylicense/design.html` | Interactive HTML5 license editor (UTF-8) | `200` OK, `404` Not Found |
| `GET https://jeffgoldenson.github.io/librarylicense/js/ingredients.json` | `librarylicense/js/ingredients.json` | JSON portfolio catalog (UTF-8) | `200` OK, `404` Not Found |
| `GET http://fonts.googleapis.com/css?family=PT+Serif` | External Google Fonts CDN | CSS `@font-face` rules (upgrade to `https://` in reimplementation) | `200` OK |

For clean static routing at `GET https://jeffgoldenson.github.io/librarylicense/`, configure static index serving rather than executing `librarylicense/index.php`.

### 6.3 DOMPDF `Canvas` Interface and Factory Contracts

The vector backend contract in `librarylicense/_old/dompdf-master/include/canvas.cls.php` and factory in `librarylicense/_old/dompdf-master/include/canvas_factory.cls.php` define the rendering boundary:

```php
interface Canvas {
  function __construct($paper = "letter", $orientation = "portrait", DOMPDF $dompdf);
  function get_dompdf();
  function get_page_number();
  function get_page_count();
  function set_page_count($count);
  function line($x1, $y1, $x2, $y2, $color, $width, $style = null);
  function rectangle($x1, $y1, $w, $h, $color, $width, $style = null);
  function filled_rectangle($x1, $y1, $w, $h, $color);
  function clipping_rectangle($x1, $y1, $w, $h);
  function clipping_roundrectangle($x1, $y1, $w, $h, $tl, $tr, $br, $bl);
  function clipping_end();
  function save();
  function restore();
}

// Factory entry point (Canvas_Factory)
static function get_instance(DOMPDF $dompdf, $paper = null, $orientation = null, $class = null);
```

`Cached_PDF_Decorator` extends `CPDF_Adapter` and implements `Canvas`, exposing additional CPDF object, metric, and drawing methods: `init($cache_id, CPDF_Adapter $pdf)`, `get_cpdf()`, `open_object()`, `reopen_object($object)`, `close_object()`, `add_object($object, $where = 'all')`, `serialize_object($id)`, `reopen_serialized_object($obj)`, `get_width()`, `get_height()`, `set_page_number($num)`, `polygon($points, $color, $width = null, $style = array(), $fill = false)`, `circle($x, $y, $r1, $color, $width = null, $style = null, $fill = false)`, `image($img_url, $x, $y, $w, $h, $resolution = "normal")`, `text(...)`, `page_text(...)`, `page_script($script, $type)` (defaulting to PHP script MIME type), `new_page()`, `stream($filename, $options = null)`, and `output($options = null)`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Functional CSS Assembly and Immutability Verification
`css/tachyons.css` assembles rules in deterministic cascade order:
1. Prepend Normalize CSS v7.0.0 base resets (`html`, `body`, HTML5 sectioning elements, `h1`, `figure`, `hr`, `pre`, `a`, `abbr[title]`, `b`, `strong`, `code`, `dfn`, `mark`, `small`, `sub`, `sup`, `audio`, `video`, `img`, `svg`, and form controls).
2. Inline all modular partials (`src/_aspect-ratios.css` through `src/_links.css`) where each utility class governs a single CSS responsibility.
3. Append CSS custom properties (media queries and accessible colors) and opt-in debugging overlays (`src/_debug.css`, `src/_debug-children.css`, `src/_debug-grid.css`).
4. `npm run mutations` parses the assembled stylesheet under `immutable-css --strict` and rejects any selector appearing in more than one declaration block.

### 7.2 Reactive License Editing and Hover Highlighting (`librarylicense/design.html`)
1. `setUpTangle()` attaches a `Tangle` controller to DOM node `#active`; `initialize()` sets `years = 5`, `months = 3`, `views = 5`, and `copies = 5`, while `update()` is a no-op because bindings directly reflect scrubbed values without derived formulas.
2. Delegated hover listeners on `#active` bind four control-to-clause pairs: `.years` to `.years-variable`, `.copies` to `.sales-count`, `.months` to `.consecutive-months`, and `.views` to `.online-views`. `mouseenter` removes `un-highlight` and adds `highlight`; `mouseleave` performs the inverse swap.
3. Three `keyup` handlers copy `.val()` from `.author-input`, `.publisher-input`, and `.intermediary-input` via `.text(...)` into `.author`, `.publisher`, and `.intermediary` elements.
4. Client PDF download invokes jsPDF with HTML traversal (`from_html`), text wrapping (`split_text_to_size`), standard font metrics, image embedding (`addimage`), and binary file export via `BlobBuilder` and `FileSaver`.

### 7.3 Legacy HTML Attribute Translation (`Attribute_Translator`)
In `librarylicense/_old/dompdf-master/include/attribute_translator.cls.php`, `translate_attributes(Frame $frame)` checks whether `$node->nodeName` exists in `self::$__ATTRIBUTE_LOOKUP`. For each matched attribute, it resolves or delegates to a specialized setter and merges declarations via `append_style`:
- `_set_table_border`: queries descendant `td` and `th` nodes using `get_cell_list($node)` (`DOMXpath` across `tr`, `thead`, `tbody`, and `tfoot` paths), writes `border-width: 1pt` (if `$value > 0`, else `0pt`) and `border-style: inset` on every cell, and sets `border-width: <value>px` on the table.
- `_set_table_rules`: emits `border-collapse: collapse`, adds `border-style: none` for `none` and `border-style: solid none solid none; border-width: 1px` for `rows`, and returns `null` for unsupported `groups`.
- `_set_table_cellpadding`, `_set_table_cellspacing`, `_set_table_row_align`, `_set_table_row_valign`, `_set_table_row_bgcolor`: propagate table and row presentation into cell inline styles.
- `_set_hr_align`: defaults empty width to `100%`, computes `remainder = 100 - float(rtrim($width, "% "))`, and emits `margin-right` or `margin-left` percentages.
- `_set_font_size` and `_set_basefont_size`: when `$value[0]` is `+` or `-`, adjusts against `self::$_last_basefont_size`, then maps integer scale values through `self::$_font_size_lookup`.
- `_get_valid_color`, `_set_color`, `_set_background_color`, `_set_body_link`, `_set_hr_size`, and `_resolve_target` normalize color tokens and write targeted style declarations.

### 7.4 Block Formatting Context Reflow, Positioning, and Table Cell Mapping

```text
ALGORITHM BlockLayoutAndPosition(frame, block_parent):
  // 1. Positioning (Block_Positioner.position & Absolute_Positioner.position)
  IF frame is Block_Positioner:
    p = frame.find_block_parent()
    IF p != null:
      IF NOT dompdf.get_option("enable_css_float") OR style.float in (false, "none"):
        p.add_line(br = true)
      y = p.get_current_line_box().y
  ELSE IF frame is Absolute_Positioner:
    p = frame.find_positionned_parent(); (x, y, w, h) = frame.get_containing_block()
    (top, right, bottom, left) = length_in_pt(style.{top, right, bottom, left}, h or w)
    IF p != null AND NOT (left == "auto" AND right == "auto"): resolve vs parent padding box

  // 2. Width, Height, Floats, and Line Boxes (Block_Frame_Reflower & Block_Frame_Decorator)
  cb = (style.position == "fixed") ? root.get_containing_block() : frame.get_containing_block()
  width  = _calculate_restricted_width()   // resolves auto margins via _calculate_width
  height = _calculate_restricted_height()  // resolves content_height, top, bottom, margins
  FOR child in frame.get_children():
    process_clear(child)
    IF dompdf.get_option("enable_css_float") AND child.style.float != "none":
      root.add_floating_frame(child); trim leading whitespace on next Text_Frame_Decorator
    IF child.is_in_flow(): add_frame_to_line(child); increase_line_width(w); maximize_line_height(h, child)
  _text_align(); vertical_align()
```

- **Line-box invariants (`Block_Frame_Decorator`)**: `add_line($br = false)` stores `$br` on the current line, computes `next_y = current.y + current.h`, and inserts `new Line_Box($this, next_y)` at `++$_cl`. `remove_frames_from_line(Frame $frame)` scans backward from `$_cl` down to `0` using strict identity (`in_array($frame, $line->get_frames(), true)`) and aborts if absent. `clear_line($i)` unsets line `$i` when present.
- **Table cell mapping (`Cellmap::add_frame`)**: Reads `border_collapse == "collapse"` from parent `Table_Frame_Decorator`; when `$style->display` is `"table"`, `"inline-table"`, `"table-row"`, or in `Table_Frame_Decorator::$ROW_GROUPS`, records `$start_row = $__row` and recursively inserts every child frame into the grid.

### 7.5 Vector Rendering, Border Decomposition, and Page Caching

```text
ALGORITHM RenderBlockAndFlushCache(frame, canvas):
  // Backend Selection (Canvas_Factory.get_instance)
  backend = strtolower(DOMPDF_PDF_BACKEND)
  adapter = (class != null AND class_exists(class, false)) ? class + "_Adapter"
          : ((DOMPDF_PDF_BACKEND == "auto" OR backend == "pdflib") AND class_exists("PDFLib", false))
            ? "PDFLib_Adapter" : "CPDF_Adapter"

  // Block Rendering (Block_Renderer.render & Abstract_Renderer)
  (x, y, w, h) = frame.get_border_box(); _set_opacity(frame.get_opacity(style.opacity))
  IF node.nodeName == "body":
    h = cb.h - length_in_pt([margin_top, border_top_width, border_bottom_width, margin_bottom], style.width)
  IF all 4 borders match style in ("solid", "dashed", "dotted"), same color, zero radius:
    canvas.rectangle(x, y, w, h, ...)   // fast path in _render_border
  ELSE FOR side in (top, right, bottom, left):
    dispatch _border_{none, hidden, dotted, dashed, solid, double, groove, ridge, inset, outset}
    // _border_solid uses _border_line if corner_style != "bevel" OR r1 > 0 OR r2 > 0, else bevel polygon
    // _border_double draws 1-third outer stroke, _apply_ratio(2-thirds), 1-third inner stroke
    // _border_inset shades top & left (_shade), tints bottom & right (_tint); _border_outset inverts
    // _border_groove & _border_ridge split widths in half and layer inset + outset
  IF outline_style not in (false, "none") AND outline_width > 0: _render_outline(frame)

  // Cache Flush (Cached_PDF_Decorator.stream & output)
  IF _current_page_id != null:
    _pdf.close_object(); _pdf.add_object(_current_page_id, "add")
    Page_Cache::store_page(_cache_id, _pdf.get_page_number(), _pdf.serialize_object(_current_page_id))
    Page_Cache::store_fonts(_cache_id, _fonts); _current_page_id = null
```

`Abstract_Renderer` also provides `_background_image($url, $x, $y, $width, $height, $style)`, `_get_dash_pattern($style, $width)`, and `_debug_layout($box, $color = "red", $style = array())` for painting tiled backgrounds, stroke dash arrays, and layout debugging rectangles.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Key or Constant | Location | Default or Observed Value | Effect |
| :--- | :--- | :--- | :--- |
| `main`, `style` | `package.json`, `bower.json` | `css/tachyons.css` (and minified counterpart) | Package entry stylesheets for npm and Bower consumers |
| `DOMPDF_INC_DIR` | `librarylicense/_old/dompdf-master/include/autoload.inc.php` | Host-configured PHP constant | Base directory for `DOMPDF_autoload` class resolution |
| `DOMPDF_PDF_BACKEND` | `librarylicense/_old/dompdf-master/include/canvas_factory.cls.php` | `"auto"`, `"pdflib"`, or CPDF fallback | Selects `PDFLib_Adapter` vs pure-PHP CPDF adapter |
| `enable_css_float` | `Block_Frame_Reflower`, `Block_Positioner` | Boolean DOMPDF option | Enables floating frame registration and suppresses forced block line breaks for floated elements |

### 8.2 Error Taxonomy and Edge Cases
- **Manifest Version Skew**: `README.md` cites Tachyons `4.6.1`, `css/tachyons.css` header reports `4.7.3`, and `package.json` declares `4.7.4`. Reimplementations must generate compiled headers directly from `package.json` to eliminate drift.
- **Mixed-Content External Font**: `librarylicense/design.html` requests `http://fonts.googleapis.com/css?family=PT+Serif`. Modern browsers block insecure subresources on HTTPS GitHub Pages; upgrade to `https://fonts.googleapis.com/css?family=PT+Serif`.
- **Catalog Optionality and Embedded HTML**: In `librarylicense/js/ingredients.json`, `projects.small` items carry empty `description` strings, only `Library Hose` includes `image-hover`, only 5 of 16 `people` entries include `email` (obfuscated using `(at)`), and `people[].description` embeds raw `<a>` markup. Consumers must guard missing optional keys and sanitize or strictly allowlist anchor HTML before rendering.
- **DOMPDF Defensive Fallbacks**:
  - `DOMPDF_autoload` checks `is_file($filename)` before `include_once`, silently ignoring unknown classes.
  - `Attribute_Translator::_set_table_rules` returns `null` for unsupported `rules="groups"`.
  - `Abstract_Renderer::_border_solid` falls back to `_border_line` whenever either corner radius is positive (`$r1 > 0 || $r2 > 0`) or `$corner_style !== "bevel"`, avoiding mixed bevel-and-radius polygon artifacts.
  - `Canvas_Factory::get_instance` skips TCPDF selection (commented out as unfinished) and checks `class_exists(..., false)` without triggering autoloading.
  - `Cached_PDF_Decorator` guards `stream` and `output` with `!is_null($this->_current_page_id)` to prevent duplicate cache commits.
  - `Block_Frame_Decorator::clear_line` and `remove_frames_from_line` safely no-op on missing indices or absent frames.

### 8.3 Security Remediation and Deployment
GitHub Pages serves the `master` branch statically at `https://jeffgoldenson.github.io` without executing PHP. During reimplementation and deployment:
1. Delete all nine compromised PHP shims (`librarylicense/index.php` and sibling directory index stubs) so no obfuscated `@include` payloads remain in source control or static hosting.
2. Publish static HTML, compiled `css/tachyons.css` (and minified output), and `librarylicense/js/ingredients.json` directly over HTTPS.
3. Isolate any optional PHP DOMPDF deployment behind a dedicated non-public service with `composer` dependencies pinned and strict local file-access restrictions.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Validation Commands

```bash
# 1. Install Tachyons Node build dependencies (from package.json)
npm install

# 2. Compile css/tachyons.css and minified stylesheet, then check immutability
npm run build
npm run mutations

# 3. Continuous rebuild during local CSS development
npm start

# 4. Serve static frontend locally and verify librarylicense/design.html
python3 -m http.server 8000
# Open http://localhost:8000/librarylicense/design.html

# 5. Validate JSON catalog integrity
python3 -m json.tool librarylicense/js/ingredients.json > /dev/null
```

For optional DOMPDF PHP parity, install `php-font-lib` (`0.2.*`) using Composer against `librarylicense/_old/dompdf-master/composer.json` and ensure `DOMPDF_INC_DIR` and `DOMPDF_PDF_BACKEND` are defined before invoking `DOMPDF_autoload`.

### 9.2 Ordered Reimplementation Steps
1. **Bootstrap Tachyons CSS Pipeline**: Recreate `package.json`, `bower.json`, and the 30 modular partials (`src/_aspect-ratios.css` through `src/_links.css`). Run `npm install`, `npm run build`, and verify zero selector collisions with `npm run mutations`.
2. **Recreate Portfolio Catalog**: Implement `librarylicense/js/ingredients.json` matching the `IngredientsCatalog` schema (9 `big` projects, 5 `small` projects, 16 `people`) and validate with a JSON parser.
3. **Build Interactive Library License Frontend**: Implement `librarylicense/design.html` using HTTPS Google Fonts `PT Serif`, responsive CSS, `#active` reactive bindings initialized via `setUpTangle()` (`years = 5`, `months = 3`, `views = 5`, `copies = 5`), delegated hover highlight toggling, `keyup` party-name synchronization, and client-side jsPDF export.
4. **Eliminate Compromised Legacy Shims**: Omit `librarylicense/index.php` and all eight sibling PHP stubs; configure clean static directory routing for GitHub Pages.
5. **Implement Optional DOMPDF Core (if server-side PDF parity is needed)**: Build in dependency order: `DOMPDF_autoload` -> `Attribute_Translator` -> `Canvas` and `Canvas_Factory` -> `Block_Frame_Decorator`, `Block_Positioner`, `Absolute_Positioner`, `Block_Frame_Reflower`, `Cellmap` -> `Abstract_Renderer` and `Block_Renderer` -> `Cached_PDF_Decorator`.
6. **Verify End-to-End**: Confirm `npm run mutations` exits `0`, confirm interactive scrubbing, hover highlighting, party-name text replacement, and PDF download in `librarylicense/design.html`, and verify clean HTTPS static delivery without mixed-content errors.

### Grounded Source Provenance

- **Root Manifests, Documentation, and Compiled CSS**: `README.md`, `package.json`, `bower.json`, `css/tachyons.css`.
- **Tachyons Source Partials (30 files)**: `src/_aspect-ratios.css`, `src/_background-position.css`, `src/_background-size.css`, `src/_border-colors.css`, `src/_border-radius.css`, `src/_border-style.css`, `src/_border-widths.css`, `src/_borders.css`, `src/_box-shadow.css`, `src/_box-sizing.css`, `src/_clears.css`, `src/_code.css`, `src/_colors.css`, `src/_coordinates.css`, `src/_debug-children.css`, `src/_debug-grid.css`, `src/_debug.css`, `src/_display.css`, `src/_flexbox.css`, `src/_floats.css`, `src/_font-family.css`, `src/_font-style.css`, `src/_font-weight.css`, `src/_forms.css`, `src/_heights.css`, `src/_hovers.css`, `src/_images.css`, `src/_letter-spacing.css`, `src/_line-height.css`, `src/_links.css`.
- **Library License Frontend, Catalog, and Legacy Shims (11 files)**: `librarylicense/design.html` (`setUpTangle`), `librarylicense/js/ingredients.json`, `librarylicense/index.php`, `librarylicense/Tangle-master/index.php`, `librarylicense/_old/index.php`, `librarylicense/bootstrap/index.php`, `librarylicense/css/index.php`, `librarylicense/datepicker/index.php`, `librarylicense/img/index.php`, `librarylicense/js/index.php`, `librarylicense/libs/index.php`.
- **DOMPDF Manifest and Core Modules (13 files)**: `librarylicense/_old/dompdf-master/composer.json`, `librarylicense/_old/dompdf-master/include/autoload.inc.php` (`DOMPDF_autoload`, `__autoload`), `librarylicense/_old/dompdf-master/include/attribute_translator.cls.php` (`Attribute_Translator` and methods `translate_attributes`, `_resolve_target`, `append_style`, `get_cell_list`, `_get_valid_color`, `_set_color`, `_set_background_color`, `_set_table_cellpadding`, `_set_table_border`, `_set_table_cellspacing`, `_set_table_rules`, `_set_hr_size`, `_set_hr_align`, `_set_table_row_align`, `_set_table_row_valign`, `_set_table_row_bgcolor`, `_set_body_link`, `_set_basefont_size`, `_set_font_size`), `librarylicense/_old/dompdf-master/include/absolute_positioner.cls.php` (`Absolute_Positioner.__construct`, `Absolute_Positioner.position`), `librarylicense/_old/dompdf-master/include/block_positioner.cls.php` (`Block_Positioner.__construct`, `Block_Positioner.position`), `librarylicense/_old/dompdf-master/include/block_frame_decorator.cls.php` (`Block_Frame_Decorator.__construct`, `reset`, `get_current_line_box`, `get_current_line_number`, `get_line_boxes`, `clear_line`, `add_frame_to_line`, `remove_frames_from_line`, `increase_line_width`, `maximize_line_height`, `add_line`), `librarylicense/_old/dompdf-master/include/block_frame_reflower.cls.php` (`Block_Frame_Reflower.__construct`, `_calculate_width`, `_calculate_restricted_width`, `_calculate_content_height`, `_calculate_restricted_height`, `_text_align`, `vertical_align`, `process_clear`, `process_float`, `reflow`), `librarylicense/_old/dompdf-master/include/cellmap.cls.php` (`Cellmap.__construct`, `__destruct`, `reset`, `lock_columns`, `is_columns_locked`, `set_layout_fixed`, `is_layout_fixed`, `get_num_rows`, `get_num_cols`, `get_columns`, `set_columns`, `get_column`, `get_rows`), `librarylicense/_old/dompdf-master/include/canvas.cls.php` (`Canvas.__construct`, `get_dompdf`, `get_page_number`, `get_page_count`, `set_page_count`, `line`, `rectangle`, `filled_rectangle`, `clipping_rectangle`, `clipping_roundrectangle`, `clipping_end`, `save`, `restore`), `librarylicense/_old/dompdf-master/include/canvas_factory.cls.php` (`Canvas_Factory.__construct`, `Canvas_Factory.get_instance`), `librarylicense/_old/dompdf-master/include/cached_pdf_decorator.cls.php` (`Cached_PDF_Decorator.__construct`, `init`, `get_cpdf`, `open_object`, `reopen_object`, `close_object`, `add_object`, `serialize_object`, `reopen_serialized_object`, `get_width`, `get_height`, `get_page_number`, `get_page_count`, `set_page_number`, `set_page_count`, `line`, `rectangle`, `filled_rectangle`, `polygon`, `circle`, `image`, `text`, `page_text`, `page_script`, `new_page`), `librarylicense/_old/dompdf-master/include/abstract_renderer.cls.php` (`Abstract_Renderer.__construct`, `render`, `_background_image`, `_get_dash_pattern`, `_border_none`, `_border_hidden`, `_border_dotted`, `_border_dashed`, `_border_solid`, `_apply_ratio`, `_border_double`, `_border_groove`, `_border_ridge`, `_tint`, `_shade`, `_border_inset`, `_border_outset`, `_border_line`, `_set_opacity`, `_debug_layout`), and `librarylicense/_old/dompdf-master/include/block_renderer.cls.php` (`Block_Renderer.render`, `Block_Renderer._render_border`, `Block_Renderer._render_outline`).