# Wiladams/unicore — Reimplementation Specification

- **Rank**: 2
- **Repository**: `Wiladams/unicore`
- **URL**: https://github.com/Wiladams/unicore
- **Commit / Snapshot**: `884f8f08c0cb6ea6af5ec9bb8c3b7a450a2f4f18` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`Wiladams/unicore` is a self-contained C++20 library, data generator suite, and experimental OpenType text-shaping engine under namespace `waavs` for Unicode property queries, font binary inspection, glyph substitution (`GSUB`), glyph positioning (`GPOS`), and horizontal bidirectional layout.

**Core Capabilities:**
- Zero-copy binary parsing primitives, endianness conversion, bit-range manipulation, UTF-8 decoding, lexical scanners, open-addressing hash maps, and interned name tables.
- Unicode 17.0.0 character database (UCD) classification for blocks, scripts (with ISO 15924 codes), binary properties, coverage sets, and conditional special casing.
- Memory-mapped font resource loading and zero-copy OpenType table views (`GDEF`, Coverage, ClassDef, `glyf`, `GPOS` anchors, feature plans).
- Complete OpenType `GSUB` lookup types 1 through 8 and `GPOS` lookup types 1 through 9 orchestration, including contextual recursion, ligature component tracking, cursive and mark attachments, and horizontal bidirectional placement.
- Standalone CLI tools for UCD code generation, font inspection, shaping analysis, and unit testing.

**Explicit Non-Goals:**
- Glyph rasterization, GPU rendering, and windowing subsystems.
- Network servers, RPC endpoints, and external database engines.
- Wrapping third-party shaping or Unicode runtimes (no HarfBuzz, ICU, or FreeType dependencies).

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly C++20 (`6,060,715` bytes of C++, `1,083,568` bytes of HTML analysis and reference documents, and `48,922` bytes of Shell utilities across `660` total files), licensed under the MIT License (`LICENSE`). No package-manager manifest is present; all runtime functionality relies strictly on the C++20 standard library and OS memory-mapping primitives abstracted behind `ReadOnlyMappedFile`.

| Layer | Technology or Artifact | Role and Evidence |
| --- | --- | --- |
| Language Standard | C++20 (`[[nodiscard]]`, `constexpr`, `noexcept`, `<bit>`) | Header-only implementation across `unicore/bit_hacks.h` and `experimental/opentype_gsub_lookup_apply.h` |
| Standard Library | `<cstddef>`, `<cstdint>`, `<bit>`, `<memory>`, `<filesystem>`, `<string_view>`, `<limits>`, `<utility>`, `<vector>`, `<algorithm>` | Direct includes across all inspected headers in `experimental` and `unicore` |
| Build & IDE Project | Visual Studio Solution (`projects/projects.slnx`) | Multi-project solution with IDE v18 options (`projects/.vs/projects.slnx/v18/.suo`) |
| Unicode Reference Data | Unicode 17.0.0 UCD (`projects/resources/ucd/SpecialCasing.txt`, `projects/resources/ucd/NamesList.html`) | Authoritative casing rules and character name reference |
| Architecture Specs | OpenType Design Sheets (`docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md` through `08-vmtx-design-sheet.md`) | Table-by-table shaping contracts and `docs/blend2d_vs_ucdb_unicode_coverage.md` |
| Visualization | Standalone HTML (`docs/analysis/gsub_analysis_visualization-2.html`) | Visual diagnostics for GSUB lookup analysis |

## 3. Architecture, Directory Layout, and Module Structure

The architecture follows four unidirectional dependency tiers: low-level platform and OpenType view headers (`unicore`), stateful shaping orchestrators and Unicode tables (`experimental`), executable CLI drivers and test harnesses (`projects`), and normative design documents (`docs`). Every C++ header defines symbols inside `namespace waavs` with zero-copy `ByteSpan` views separating immutable font bytes from mutable shaping buffers.

| Subsystem | Grounded Repository Paths | Responsibilities |
| --- | --- | --- |
| Bit & Endian Primitives | `unicore/definitions.h`, `unicore/bit_hacks.h`, `unicore/bit_bops.h`, `unicore/bit_reader.h`, `unicore/bit_util.h` | Compiler macros (`INLINE`), `isLE`, `isBE`, byte swaps, bit-range masks, 8-bit shifts and rotates, bit-stream reading |
| Core Memory, Parsing & Containers | `unicore/lang_memory.h`, `unicore/lang_span.h`, `unicore/lang_charset.h`, `unicore/lang_grammar.h`, `unicore/lang_scanner.h`, `unicore/core_bytestream.h`, `unicore/core_stream_text.h`, `unicore/core_hash.h`, `unicore/core_nametable.h`, `unicore/core_openhashmap.h`, `unicore/core_table.h`, `unicore/core_utf8.h` | Non-owning `ByteSpan`, UTF-8 codecs, lexical scanners, binary and text streams, hashing, open-addressing hash map, string interning (`InternedKey`, `FontName`) |
| OpenType Views, Features & Placement | `unicore/opentype_coverage_view.h`, `unicore/opentype_classdef_view.h`, `unicore/opentype_gdef_view.h`, `unicore/opentype_glyf.h`, `unicore/opentype_features.h`, `unicore/opentype_feature_lookup.h`, `unicore/opentype_feature_selection.h`, `unicore/opentype_feature_plan.h`, `unicore/opentype_gpos_anchor_view.h`, `unicore/opentype_gpos_apply_state.h`, `unicore/glyph_placement.h`, `unicore/glyph_positioning.h`, `unicore/horizontal_bidi_positioning.h` | Zero-copy OpenType table views, feature-to-lookup plan builders, `GPOS` apply state and anchors, outline decoding, horizontal bidirectional glyph positioning |
| Font Loading & Unicode Tables | `experimental/font_resource.h`, `experimental/font_resource_file.h`, `experimental/unicode_blocks.h`, `experimental/unicode_properties.h`, `experimental/unicode_script.h`, `experimental/unicode_typography.h` | Ref-counted memory-mapped `FontResource`, sorted Unicode block, script, property, and typography query tables |
| Shaping Execution Engines | `experimental/opentype_gsub_lookup_apply.h`, `experimental/opentype_gsub_orchestrator.h`, `experimental/opentype_gpos_lookup_apply.h`, `experimental/opentype_gpos_orchestrator.h` | Full `GSUB` types 1 to 8 and `GPOS` types 1 to 9 resolvers, applicators, ligature and attachment trackers, and plan orchestrators |
| CLI Apps, Generators & Tests | `projects/fontify/fontify.cpp`, `projects/opentyper/opentyper.cpp`, `projects/opentyper/readme.md`, `projects/scriptcomp/opentype_shaping_analysis.h`, `projects/scriptcomp/readme.md`, `projects/scriptcomp/README_chain_context_experiment.md`, `projects/ucdbgen/ucdbgen.cpp`, `projects/ucdbdemo/unicode_database_demo.cpp`, `projects/ucdbtest/ucdbtest.cpp`, `projects/unicomp/unicomp.cpp`, `projects/unipiper/unipiper.cpp`, `projects/unitils/test_core.h` | Shaping runner, font utility, UCD generator, demo, compliance checker, text pipeline, chaining-context analysis, and shared test core |
| Specs & UCD Data | `README.md`, `LICENSE`, `.gitattributes`, `.gitignore`, `projects/resources/ucd/SpecialCasing.txt`, `projects/resources/ucd/NamesList.html`, `docs/blend2d_vs_ucdb_unicode_coverage.md`, `docs/analysis/gsub_analysis_visualization-2.html`, `docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md` through `08-vmtx-design-sheet.md` | Project metadata, Unicode 17.0.0 data files, coverage benchmarks, and per-table OpenType design sheets |

## 4. Entry Points and Execution Flow

The repository exposes both embeddable C++ library entry points and standalone executable drivers coordinated by `projects/projects.slnx`.

**Executable Entry Points:**
- `projects/opentyper/opentyper.cpp` — primary OpenType horizontal text-shaping driver structured around the layered pipeline documented in `projects/opentyper/readme.md` (horizontal shaper, shaping policy, layout selection, shaping IR and IR plan, shaping buffer, nominal glyphs and metrics, and `ShapedGlyphBuffer`).
- `projects/fontify/fontify.cpp` — font resource ingestion and OpenType table inspection utility.
- `projects/ucdbgen/ucdbgen.cpp` — offline UCD compiler ingesting Unicode data files such as `projects/resources/ucd/SpecialCasing.txt` to emit compact C++ lookup tables.
- `projects/ucdbdemo/unicode_database_demo.cpp` — interactive demonstration of block, script, and property lookups.
- `projects/ucdbtest/ucdbtest.cpp` — automated verification executable leveraging assertions in `projects/unitils/test_core.h`.
- `projects/unicomp/unicomp.cpp` — Unicode classification comparison and coverage validation executable (aligned with `docs/blend2d_vs_ucdb_unicode_coverage.md`).
- `projects/unipiper/unipiper.cpp` — streaming Unicode text pipeline tool built over `unicore/core_utf8.h` and `unicore/core_stream_text.h`.
- `projects/scriptcomp/opentype_shaping_analysis.h` — reusable analysis module supporting script shaping diagnostics and chaining-context experiments (`projects/scriptcomp/readme.md`, `projects/scriptcomp/README_chain_context_experiment.md`).

**End-to-End Shaping Execution Flow:**
1. **Ingest Font**: Caller invokes `waavs::readFontResource(path, out)` (`experimental/font_resource_file.h`) to map the font read-only into a `FontResource` (`experimental/font_resource.h`) holding `ByteSpan` bytes and an interned `FontName`.
2. **Decode & Classify Text**: UTF-8 bytes are decoded via `unicore/core_utf8.h` and classified via `scriptOf`, `blockOf`, and `hasProperty` (`experimental/unicode_script.h`, `experimental/unicode_blocks.h`, `experimental/unicode_properties.h`).
3. **Nominal Mapping & Plan Compilation**: Scalar values map to nominal glyph IDs and advances (`cmap`, `hmtx`, `vmtx` per `docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md`, `07-hmtx-design-sheet.md`, `08-vmtx-design-sheet.md`), while feature selectors (`unicore/opentype_feature_selection.h`, `unicore/opentype_feature_plan.h`) compile strictly sorted `OpenTypeLayoutLookupPlan` objects for `GSUB` and `GPOS`.
4. **Substitute (`GSUB`)**: `applyOpenTypeGsubLookupPlan` (`experimental/opentype_gsub_orchestrator.h`) validates the plan and executes each lookup sequentially against `OpenTypeShapingBuffer` using `OpenTypeGdefView` (`unicore/opentype_gdef_view.h`).
5. **Position (`GPOS`)**: Nominal metrics populate `ShapedGlyphBuffer`; `applyOpenTypeGposLookupPlan` (`experimental/opentype_gpos_orchestrator.h`) validates the plan, updates positional offsets and `OpenTypeGposAttachmentState`, and preserves glyph identity.
6. **Final Placement**: Attachment chains and directional runs resolve into absolute coordinates through `unicore/glyph_positioning.h`, `unicore/glyph_placement.h`, and `unicore/horizontal_bidi_positioning.h`.

## 5. Core Data Models, Schemas, and State

All domain models prioritize trivial copyability, zero-copy views over mapped memory, and compact integer handles.

| Entity | Defining File | Core Representation & Semantics |
| --- | --- | --- |
| `FontResource` | `experimental/font_resource.h` | Owns type-erased `std::shared_ptr` backing store, non-owning `ByteSpan fData`, and interned `FontName fSourceLocation` |
| `UnicodeBlock` & `UnicodeBlockInfo` | `experimental/unicode_blocks.h` | `uint16_t` enum plus inclusive `[first, last]` range descriptor with `contains(cp)` and `size()` |
| `UnicodeProperty`, `UnicodePropertySource`, `UnicodePropertyInfo`, `UnicodePropertyRange` | `experimental/unicode_properties.h` | `uint16_t` property ID, `uint8_t` UCD provenance enum, indexed metadata table `kUnicodeProperties`, sorted range table `kUnicodePropertyRanges` |
| `UnicodeScript`, `UnicodeScriptInfo`, `UnicodeScriptRange` | `experimental/unicode_script.h` | `uint16_t` script ID, interned full name and ISO 15924 code, sorted range table `kUnicodeScriptRanges` |
| `OpenTypeGsubResolveResult` & `OpenTypeGsubLigatureMatch` | `experimental/opentype_gsub_lookup_apply.h` | `uint8_t` status enum; ligature match bundle (`clear`, `empty`, `size`) capturing component indices and replacement glyph |
| `OpenTypeGposResolveResult` & Match Structs | `experimental/opentype_gpos_lookup_apply.h` | `uint8_t` status enum plus typed match records: `OpenTypeGposPairMatch`, `OpenTypeGposCursiveMatch`, `OpenTypeGposMarkBaseMatch`, `OpenTypeGposMarkLigatureMatch`, `OpenTypeGposMarkMarkMatch` |
| Shaping & Attachment State | `unicore/opentype_gpos_apply_state.h`, `experimental/opentype_gpos_lookup_apply.h`, `experimental/opentype_gsub_lookup_apply.h` | `OpenTypeShapingBuffer` (glyphs with `glyphId`, `scalarOffset`, `scalarCount`, ligature ID and component), `ShapedGlyphBuffer`, `OpenTypeGposAttachmentState`, `OpenTypeGposApplyState`, `OpenTypeGposApplyRange`, `OpenTypeGsubEditLog` |

```cpp
namespace waavs {
class FontResource {
    ByteSpan fData{};
    std::shared_ptr<void> fOwner{};
    FontName fSourceLocation{nullptr};
public:
    FontResource() = default;
    template <typename T>
    FontResource(ByteSpan data, std::shared_ptr<T> owner,
                 FontName sourceLocation = nullptr) noexcept;
    [[nodiscard]] bool isValid() const noexcept { return bool(fData); }
    [[nodiscard]] ByteSpan data() const noexcept { return fData; }
    [[nodiscard]] size_t size() const noexcept { return fData.size(); }
    [[nodiscard]] FontName sourceLocation() const noexcept { return fSourceLocation; }
};
struct UnicodeRangeDescriptor { // Pattern shared by Block, Script, Property ranges
    uint32_t first; uint32_t last; // Inclusive scalar bounds (< 0x110000)
    [[nodiscard]] constexpr bool contains(uint32_t cp) const noexcept {
        return cp >= first && cp <= last;
    }
    [[nodiscard]] constexpr uint32_t size() const noexcept { return last - first + 1; }
};
}
```

**SpecialCasing UCD Schema (`projects/resources/ucd/SpecialCasing.txt`, Unicode 17.0.0):**
```text
# <code>; <lower>; <title>; <upper>; (<condition_list>;)? # <comment>
00DF; 00DF; 0053 0073; 0053 0053; # Unconditional 1-to-N expansion
03A3; 03C2; 03A3; 03A3; Final_Sigma; # Context-sensitive, language-insensitive
0307; 0307; ; ; lt After_Soft_Dotted; # Language + context, empty upper/title deletion
0130; 0069; 0130; 0130; tr; # Language-sensitive BCP 47 tag ('-' == '_', case-folded)
```

**Critical State Invariants:**
1. **Plan Monotonicity**: In `OpenTypeLayoutLookupPlan`, `lookupListData` must be non-empty and `lookupIndices` must be strictly ascending (`lookupIndices[i] > lookupIndices[i - 1]`) and `< lookups.size()`.
2. **GPOS Identity Invariance**: `validateOpenTypeGposIdentity(before, after)` guarantees GPOS preserves exact buffer length and, for every index `i`, identical `shaping.glyphId`, `shaping.scalarOffset`, and `shaping.scalarCount`.
3. **Attachment & Range Synchronization**: Every GPOS lookup requires `attachments.matches(buffer.size())` and `range.validFor(buffer.size())` before reading or mutating state.
4. **Unicode & Glyph Bounds**: Valid Unicode scalar queries satisfy `cp < UnicodeCoverage::kUnicodeLimit` (`0x110000`); OpenType GSUB lookups reject glyph IDs `> 0xFFFFu`.
5. **Property Table Self-Consistency**: `propertyInfo(property)` enforces `index < kUnicodePropertyCount` and `kUnicodeProperties[index].property == property`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository does not expose HTTP routes, network sockets, or RPC services. Its external interfaces consist of the `waavs` C++20 header API, filesystem font and UCD table formats, and standalone CLI binaries.

### Core C++20 Public API (`namespace waavs`)

| Subsystem | Symbol Signature | Contract |
| --- | --- | --- |
| Font Loading | `bool readFontResource(const fs::path& path, FontResource& out)` | Memory-maps font read-only, interns normalized path, resets `out` on failure |
| Endian & Bits | `constexpr uint16_t bop_swap16(uint16_t)`, `bop_swap32`, `bop_swap64`; `isLE()`, `isBE()`; `repl_u8_u16`, `repl_u8_u32`, `repl_u8_u64`; `conv_u64_to_u8`, `conv_u64_to_u16`, `conv_u64_to_u32`, `conv_u64_to_f64`, `conv_u8_to_u64`, `conv_u16_to_u64`, `conv_u32_to_u64`; `bop_not_u8`, `bop_and_u8`, `bop_or_u8`, `bop_xor_u8`, `bop_lshift_u8`, `bop_rshift_u8`, `bop_arshift_8`, `bop_rol_u8`, `bop_ror_u8` | Compile-time `noexcept` bit and endian primitives (`unicore/bit_hacks.h`, `unicore/bit_bops.h`) |
| Unicode Queries | `blockOf(uint32_t)`, `blockInfo(UnicodeBlock)`, `blockName`, `blockFirst`, `blockLast`, `scriptOf(uint32_t)`, `scriptInfo(UnicodeScript)`, `scriptName`, `scriptISO15924`, `hasProperty(uint32_t, UnicodeProperty)`, `propertyInfo`, `propertyName`, `propertySource`, `coverage(UnicodeBlock | UnicodeProperty | UnicodeScript)` | `noexcept` metadata lookups and `UnicodeCoverage` builder overloads |
| GSUB Orchestration | `bool validateOpenTypeGsubLookupPlan(const OpenTypeLayoutLookupPlan&, const OpenTypeLayoutLookupListView&) noexcept`; `bool applyOpenTypeGsubLookupPlan(const OpenTypeLayoutLookupPlan&, const OpenTypeGdefView&, OpenTypeShapingBuffer&)` | Validates sorted plan and mutates `OpenTypeShapingBuffer` in-place (overload omits `GDEF`) |
| GSUB Lookups | `openTypeGsubEffectiveLookupType`, `openTypeGsubHasEffectiveLookupType`, `openTypeGsubEffectiveSubtable`, `resolveOpenTypeGsubSingleLookup`, `resolveOpenTypeGsubMultipleLookup`, `resolveOpenTypeGsubAlternateLookup`, `resolveOpenTypeGsubLigatureLookup`, `applyOpenTypeGsubSingleLookup`, `applyOpenTypeGsubMultipleLookup`, `applyOpenTypeGsubAlternateLookup`, `applyOpenTypeGsubLigatureLookup`, `applyOpenTypeGsubContextLookup`, `applyOpenTypeGsubChainContextLookup`, `applyOpenTypeGsubExtensionLookup`, `applyOpenTypeGsubReverseChainSingleLookup`, `applyOpenTypeGsubLookupAt` | Fine-grained lookup resolution and application for OpenType GSUB types 1 through 8 |
| GPOS Orchestration | `bool validateOpenTypeGposLookupPlan(...) noexcept`; `bool validateOpenTypeGposIdentity(const ShapedGlyphBuffer&, const ShapedGlyphBuffer&) noexcept`; `bool applyOpenTypeGposSingleWholeLookup(...)`; `bool applyOpenTypeGposPlannedLookup(...)`; `bool applyOpenTypeGposLookupPlan(const OpenTypeLayoutLookupPlan&, const OpenTypeGdefView&, ShapedGlyphBuffer&, bool runRightToLeft)` | Validates plan, executes GPOS lookups while respecting `runRightToLeft`, verifies glyph identity |
| GPOS Lookups | `openTypeGposEffectiveLookupType`, `openTypeGposHasEffectiveLookupType`, `openTypeGposEffectiveSubtable`, `resolveOpenTypeGposSingleLookup`, `resolveOpenTypeGposPairLookup`, `resolveOpenTypeGposCursiveLookup`, `resolveOpenTypeGposMarkBaseLookup`, `resolveOpenTypeGposMarkLigatureLookup`, `applyOpenTypeGposSingleLookupAt`, `applyOpenTypeGposPairLookup`, `applyOpenTypeGposCursiveLookup`, `applyOpenTypeGposMarkBaseLookup`, `applyOpenTypeGposMarkLigatureLookup`, `applyOpenTypeGposContextAt`, `applyOpenTypeGposChainContextAt`, `applyOpenTypeGposLookupAt` | Positioning resolution and application for OpenType GPOS types 1 through 9 |

### CLI Executables and Data Protocols

| Tool or Protocol | Source Path | Inputs & Outputs |
| --- | --- | --- |
| Horizontal Shaper CLI | `projects/opentyper/opentyper.cpp` | Reads font files and text strings; emits shaped glyph IDs, clusters, advances, and offsets |
| Font Inspector CLI | `projects/fontify/fontify.cpp` | Reads OpenType binary tables; inspects font headers, coverage, and layout structures |
| UCD Table Generator | `projects/ucdbgen/ucdbgen.cpp` | Parses Unicode 17.0.0 UCD text files (`projects/resources/ucd/SpecialCasing.txt`); generates static C++ lookup tables |
| UCD Demo & Test CLIs | `projects/ucdbdemo/unicode_database_demo.cpp`, `projects/ucdbtest/ucdbtest.cpp`, `projects/unicomp/unicomp.cpp`, `projects/unipiper/unipiper.cpp` | Executes Unicode database queries, automated assertions (`projects/unitils/test_core.h`), coverage comparisons, and UTF-8 pipeline transforms |
| OpenType Binary Tables | `docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md` through `08-vmtx-design-sheet.md` | Big-endian OpenType sfnt tables (`cmap`, `GSUB`, `GPOS`, `GDEF`, `BASE`, `JSTF`, `hmtx`, `vmtx`, `glyf`) decoded via `bop_swap16`, `bop_swap32`, `unicore/core_bytestream.h` |

**Return & Status Semantics:** Orchestrators and file loaders return `bool` (`true` on success or valid no-op, `false` on malformed binary tables, invalid plans, or failed I/O). Fine-grained resolvers return `OpenTypeGsubResolveResult` or `OpenTypeGposResolveResult` distinguishing matched, unmatched, and invalid subtable states; positional applicators return `OpenTypeGsubApplyAtResult` or `OpenTypeGposApplyAtResult`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Bit-Range Masking and Byte Swapping (`unicore/bit_hacks.h`, `unicore/bit_bops.h`)
OpenType tables are big-endian. `isLE()` and `isBE()` detect host endianness at compile time using `<bit>`, driving `bop_swap16`, `bop_swap32`, and `bop_swap64`. Bitfield extraction uses `bit_range_mask_u64(low, high)`: if `low > high || high >= 64`, return `0`; compute `width = high - low + 1`; if `width == 64`, return `UINT64_MAX`; otherwise return `((1ULL << width) - 1ULL) << low`. `bit_range_set_value_u32` masks and replaces a contiguous bit slice in-place.

### 7.2 Sorted Unicode Range Classification (`experimental/unicode_blocks.h`, `experimental/unicode_script.h`, `experimental/unicode_properties.h`)
Code point queries operate over sorted static tables with early exit once `cp < entry.first`:
```text
function lookupRange(cp, sortedRanges, defaultResult):
    if cp >= UnicodeCoverage::kUnicodeLimit: return defaultResult
    for range in sortedRanges:
        if cp < range.first: break
        if cp <= range.last: return range.value
    return defaultResult
```
For `hasProperty(cp, property)`, matching additionally requires `range.property == property`. `coverage(...)` iterates matching ranges and appends each inclusive `[first, last]` interval into `UnicodeCoverageBuilder::addRange(first, last)` to materialize a `UnicodeCoverage` set.

### 7.3 Special Casing Evaluation (`projects/resources/ucd/SpecialCasing.txt`)
Full case mapping supplements 1-to-1 simple mappings by scanning unconditional and conditional rules:
- Unconditional rules expand multi-scalar sequences (e.g., `00DF` uppercases to `0053 0053`; ligatures `FB00`..`FB06`, `0587`, `FB13`..`FB17` decompose; Greek iota-subscript `0345` requires NFC ordering so iota moves past trailing combining marks before uppercasing).
- Conditional rules evaluate all space-separated tokens in `<condition_list>` against the **original** input string (case-insensitive, `-` equivalent to `_`, `Not_` negates). Supported contexts include `Final_Sigma` (`03A3` -> `03C2`), Lithuanian `lt` with `After_Soft_Dotted` (deletes `0307` on upper and title case) and `More_Above` (`0049` -> `0069 0307`, `004A` -> `006A 0307`), and Turkic `tr` and `az` (`0130` -> `0069`).

### 7.4 OpenType GSUB Execution Engine (`experimental/opentype_gsub_lookup_apply.h`, `experimental/opentype_gsub_orchestrator.h`)
Plan execution validates `plan.lookupListData`, verifies strictly increasing `lookupIndices`, constructs `OpenTypeLayoutLookupListView`, and executes each lookup sequentially across `OpenTypeShapingBuffer`:
```text
function applyOpenTypeGsubLookupPlan(plan, gdef, buffer):
    lookups = OpenTypeLayoutLookupListView(plan.lookupListData)
    if !lookups or !validateOpenTypeGsubLookupPlan(plan, lookups): return false
    for lookupIndex in plan.lookupIndices:
        lookup = lookups.lookup(lookupIndex)
        if !openTypeGsubEffectiveLookupType(lookup, effectiveType): return false
        dispatch effectiveType:
          1: applyOpenTypeGsubSingleLookup       // 1-to-1 replacement, gid <= 0xFFFF
          2: applyOpenTypeGsubMultipleLookup     // 1-to-N expansion preserving cluster
          3: applyOpenTypeGsubAlternateLookup    // 1-to-1 alternate selection
          4: applyOpenTypeGsubLigatureLookup     // N-to-1 contraction + ligature IDs
          5: applyOpenTypeGsubContextLookup      // nested applyOpenTypeGsubLookupAt
          6: applyOpenTypeGsubChainContextLookup // backtrack + input + lookahead match
          8: applyOpenTypeGsubReverseChainSingleLookup // right-to-left scan
    return true
```
- **Extension Unwrapping (Type 7)**: `openTypeGsubEffectiveLookupType` and `openTypeGsubEffectiveSubtable` transparently resolve Extension subtables (32-bit offsets) into underlying types 1 through 6 or 8 while enforcing uniform effective type across all subtables in a lookup.
- **Ligature Metadata Preservation**: `resolveOpenTypeGsubLigatureLookup` matches subsequent components through `OpenTypeLookupGlyphFilter` (honoring `GDEF` mark-skipping and mark-filtering flags). `applyOpenTypeGsubLigatureMatch` allocates a unique ligature ID via `openTypeGsubNextLigatureId`, inspects intervening marks via `openTypeGsubGlyphIsMark`, computes component counts via `openTypeGsubLigatureComponentCount`, and stamps each retained mark with its ligature ID and component index for downstream GPOS mark-to-ligature attachment.
- **Contextual Boundary Adjustment**: Types 5 and 6 execute nested sequence lookup records via `applyOpenTypeGsubLookupAt` while recording structural splices in `OpenTypeGsubEditLog`. After each nested edit, `openTypeGsubAdjustBoundaryForEdit(boundary, edit)` shifts the active match end boundary so contractions and expansions never desynchronize remaining contextual actions.
- **Reverse Chaining Single (Type 8)**: Iterates buffer positions in reverse so lookahead glyphs are tested before earlier substitutions mutate them.

### 7.5 OpenType GPOS Execution Engine (`experimental/opentype_gpos_lookup_apply.h`, `experimental/opentype_gpos_orchestrator.h`)
GPOS shares strictly ascending plan validation and Extension unwrapping (Type 9 resolved via `openTypeGposEffectiveLookupType` and `openTypeGposEffectiveSubtable`), plus an empty-plan fast path that returns `true` without mutating `buffer`.
```text
function applyOpenTypeGposLookupPlan(plan, gdef, buffer, runRightToLeft):
    lookups = OpenTypeLayoutLookupListView(plan.lookupListData)
    if !lookups or !validateOpenTypeGposLookupPlan(plan, lookups): return false
    if plan.lookupIndices.empty(): return true
    before = buffer; attachments.reset(buffer.size()); state.reset()
    for lookupIndex in plan.lookupIndices:
        if !applyOpenTypeGposPlannedLookup(lookups, lookupIndex, gdef,
                buffer, attachments, state, runRightToLeft):
            return false
    return validateOpenTypeGposIdentity(before, buffer)
```
- **Lookup Types 1 through 8**:
  - **Type 1 (Single)**: `applyOpenTypeGposSingleWholeLookup` clones `ShapedGlyphBuffer working = buffer`, resolves each glyph via `applyOpenTypeGposSingleLookupAt`, aborts with `false` on `OpenTypeGposResolveResult::Invalid`, and commits only if all positions succeed.
  - **Type 2 (Pair)**: Uses `OpenTypeLookupGlyphFilter` to skip ignored glyphs between the first and second glyph, resolving `value1` and `value2` (`OpenTypeGposValueRecord`) via `resolveOpenTypeGposPairSubtable`.
  - **Type 3 (Cursive)**: Matches adjacent filtered glyphs having exit and entry anchors, recording directional cursive links in `OpenTypeGposAttachmentState` conditioned on `runRightToLeft` and the lookup's right-to-left flag.
  - **Type 4 (Mark-to-Base)**: `findOpenTypeGposMarkBaseParent` scans backward using `OpenTypeGdefView` to locate the nearest preceding base glyph and binds mark anchor to base anchor in `attachments`.
  - **Type 5 (Mark-to-Ligature)**: `findOpenTypeGposPreviousNonMark` locates the owning ligature; `openTypeGposMarkLigatureComponent` selects the exact component slot from the mark and ligature metadata stamped during GSUB.
  - **Type 6 (Mark-to-Mark)**: Matches a combining mark against a preceding mark via `OpenTypeGposMarkMarkMatch`.
  - **Types 7 & 8 (Context & Chaining Context)**: `applyOpenTypeGposContextAt` and `applyOpenTypeGposChainContextAt` validate `attachments.matches(buffer.size())` and delegate nested records through `applyOpenTypeGposLookupAt`, constrained by `OpenTypeGposApplyRange` (`range.validFor(buffer.size())` and `range.contains(glyphIndex)`) and `OpenTypeGposApplyState`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Surface
The library requires no runtime environment variables, daemon configuration files, or registry keys. All behavior is controlled via compile-time headers, build definitions, and explicit per-call arguments:

| Configuration Mechanism | Grounded Path or Parameter | Effect |
| --- | --- | --- |
| Build & Platform Macros | `unicore/definitions.h`, `projects/projects.slnx` | Defines `INLINE`, compiler intrinsics, endian helpers, and Visual Studio target settings |
| Shaping Policy & Features | `unicore/opentype_features.h`, `unicore/opentype_feature_selection.h`, `unicore/opentype_feature_plan.h` | Selects OpenType script, language, and feature tags compiled into `OpenTypeLayoutLookupPlan` |
| Run Directionality | `bool runRightToLeft` (`experimental/opentype_gpos_orchestrator.h`) | Controls cursive attachment chaining direction and bidirectional placement |
| UCD Generation Input | `projects/resources/ucd/SpecialCasing.txt`, `projects/resources/ucd/NamesList.html` | Authoritative Unicode 17.0.0 input data for `projects/ucdbgen/ucdbgen.cpp` |
| Repository Hygiene | `.gitattributes`, `.gitignore` | Line-ending normalization and build-artifact exclusion |

### Error Taxonomy and Edge-Case Handling
- **No-Throw Core**: Low-level views, bit operators, Unicode lookups, and plan validators are `noexcept`, returning sentinel values (`nullptr`, `false`, `Unknown`, `0`, or `Invalid`) rather than throwing C++ exceptions.
- **Malformed Binary Table Guards**: Every subtable view checks byte offsets against `ByteSpan` bounds; GSUB rejects `glyphId > 0xFFFFu`; inconsistent Extension subtable types return `false` or `Invalid`; `applyOpenTypeGposSingleWholeLookup` uses a transactional working copy so invalid subtables never leave half-applied deltas in the caller's `ShapedGlyphBuffer`.
- **Empty & Missing Inputs**: `readFontResource` clears `out` and returns `false` on unreadable or zero-byte files; empty `OpenTypeLayoutLookupPlan::lookupIndices` succeeds as a no-op; missing `GDEF` tables use an empty `OpenTypeGdefView{}` (all lookup-flag glyph filtering gracefully degrades); out-of-range Unicode scalars (`>= 0x110000`) return `Unknown` or `false`; `bit_range_mask_u64` guards `low > high || high >= 64` and `width == 64` to prevent undefined shift behavior.
- **Packaging & Deployment**: Consume directly as header-only C++20 modules by adding the repository include directories (`unicore` and `experimental`) to a host build, or compile standalone CLI tools via `projects/projects.slnx`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands
On Windows with Visual Studio (matching `projects/projects.slnx`):
```sh
msbuild projects/projects.slnx -p:Configuration=Release -p:Platform=x64
```
For standalone compilation with a POSIX C++20 toolchain (Clang or GCC) targeting individual project executables (each requiring repository root, `unicore`, `experimental`, and `projects` include paths):
```sh
c++ -std=c++20 -O2 -I. -Iunicore -Iexperimental projects/ucdbtest/ucdbtest.cpp -o ucdbtest && ./ucdbtest
c++ -std=c++20 -O2 -I. -Iunicore -Iexperimental projects/opentyper/opentyper.cpp -o opentyper
c++ -std=c++20 -O2 -I. -Iunicore -Iexperimental projects/ucdbgen/ucdbgen.cpp -o ucdbgen
```

### Ordered Reimplementation Roadmap
1. **Layer 1 — Primitives**: Implement `unicore/definitions.h`, `unicore/bit_hacks.h`, `unicore/bit_bops.h`, `unicore/bit_reader.h`, `unicore/lang_memory.h`, `unicore/lang_span.h`, `unicore/core_bytestream.h`, `unicore/core_hash.h`, `unicore/core_openhashmap.h`, `unicore/core_nametable.h`, and `unicore/core_utf8.h`.
2. **Layer 2 — Resource & Unicode DB**: Implement `experimental/font_resource.h` and `experimental/font_resource_file.h` over read-only memory mapping; implement `projects/ucdbgen/ucdbgen.cpp` and sorted range lookup tables in `experimental/unicode_blocks.h`, `experimental/unicode_script.h`, `experimental/unicode_properties.h`, and `experimental/unicode_typography.h`, validating against `projects/resources/ucd/SpecialCasing.txt` and `projects/ucdbtest/ucdbtest.cpp`.
3. **Layer 3 — OpenType Table Views & Planning**: Implement zero-copy views (`unicore/opentype_coverage_view.h`, `unicore/opentype_classdef_view.h`, `unicore/opentype_gdef_view.h`, `unicore/opentype_gpos_anchor_view.h`, `unicore/opentype_glyf.h`) and strictly ascending lookup planning (`unicore/opentype_features.h`, `unicore/opentype_feature_selection.h`, `unicore/opentype_feature_lookup.h`, `unicore/opentype_feature_plan.h`) per `docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md` through `08-vmtx-design-sheet.md`.
4. **Layer 4 — GSUB Engine**: Implement `experimental/opentype_gsub_lookup_apply.h` (types 1 through 8, Extension unwrapping, ligature ID and component assignment, edit-log boundary adjustment) and `experimental/opentype_gsub_orchestrator.h`.
5. **Layer 5 — GPOS Engine & Placement**: Implement `unicore/opentype_gpos_apply_state.h`, `experimental/opentype_gpos_lookup_apply.h` (types 1 through 9, `OpenTypeGposAttachmentState`, `OpenTypeGposApplyRange`), `experimental/opentype_gpos_orchestrator.h` (including `validateOpenTypeGposIdentity`), and final layout in `unicore/glyph_positioning.h`, `unicore/glyph_placement.h`, and `unicore/horizontal_bidi_positioning.h`.
6. **Layer 6 — Drivers & Verification**: Build `projects/opentyper/opentyper.cpp`, `projects/fontify/fontify.cpp`, `projects/unicomp/unicomp.cpp`, `projects/unipiper/unipiper.cpp`, `projects/ucdbdemo/unicode_database_demo.cpp`, and `projects/scriptcomp/opentype_shaping_analysis.h`, verifying all invariants with `projects/unitils/test_core.h`.

### Grounded Source Provenance
- **Inspected C++ Core Modules**: `experimental/font_resource.h`, `experimental/font_resource_file.h`, `experimental/opentype_gpos_lookup_apply.h`, `experimental/opentype_gpos_orchestrator.h`, `experimental/opentype_gsub_lookup_apply.h`, `experimental/opentype_gsub_orchestrator.h`, `experimental/unicode_blocks.h`, `experimental/unicode_properties.h`, `experimental/unicode_script.h`, `unicore/bit_bops.h`, `unicore/bit_hacks.h`.
- **Referenced Library & Experimental Headers**: `unicore/bit_reader.h`, `unicore/bit_util.h`, `unicore/core_bytestream.h`, `unicore/core_hash.h`, `unicore/core_nametable.h`, `unicore/core_openhashmap.h`, `unicore/core_stream_text.h`, `unicore/core_table.h`, `unicore/core_utf8.h`, `unicore/definitions.h`, `unicore/glyph_placement.h`, `unicore/glyph_positioning.h`, `unicore/horizontal_bidi_positioning.h`, `unicore/lang_charset.h`, `unicore/lang_grammar.h`, `unicore/lang_memory.h`, `unicore/lang_scanner.h`, `unicore/lang_span.h`, `unicore/opentype_classdef_view.h`, `unicore/opentype_coverage_view.h`, `unicore/opentype_feature_lookup.h`, `unicore/opentype_feature_plan.h`, `unicore/opentype_feature_selection.h`, `unicore/opentype_features.h`, `unicore/opentype_gdef_view.h`, `unicore/opentype_glyf.h`, `unicore/opentype_gpos_anchor_view.h`, `unicore/opentype_gpos_apply_state.h`, `experimental/unicode_typography.h`.
- **Referenced Projects, Data & Documentation**: `README.md`, `LICENSE`, `.gitattributes`, `.gitignore`, `projects/projects.slnx`, `projects/.vs/projects.slnx/v18/.suo`, `projects/fontify/fontify.cpp`, `projects/opentyper/opentyper.cpp`, `projects/opentyper/readme.md`, `projects/scriptcomp/opentype_shaping_analysis.h`, `projects/scriptcomp/readme.md`, `projects/scriptcomp/README_chain_context_experiment.md`, `projects/ucdbdemo/unicode_database_demo.cpp`, `projects/ucdbgen/ucdbgen.cpp`, `projects/ucdbtest/ucdbtest.cpp`, `projects/unicomp/unicomp.cpp`, `projects/unipiper/unipiper.cpp`, `projects/unitils/test_core.h`, `projects/resources/ucd/NamesList.html`, `projects/resources/ucd/SpecialCasing.txt`, `docs/blend2d_vs_ucdb_unicode_coverage.md`, `docs/analysis/gsub_analysis_visualization-2.html`, `docs/opentype_shaping_design_sheets/01-cmap-design-sheet.md`, `docs/opentype_shaping_design_sheets/02-gsub-design-sheet.md`, `docs/opentype_shaping_design_sheets/03-gpos-design-sheet.md`, `docs/opentype_shaping_design_sheets/04-gdef-design-sheet.md`, `docs/opentype_shaping_design_sheets/05-base-design-sheet.md`, `docs/opentype_shaping_design_sheets/06-jstf-design-sheet.md`, `docs/opentype_shaping_design_sheets/07-hmtx-design-sheet.md`, `docs/opentype_shaping_design_sheets/08-vmtx-design-sheet.md`.
- **Key Grounded Symbols (`waavs`)**: `FontResource`, `readFontResource`, `OpenTypeGsubResolveResult`, `OpenTypeGsubLigatureMatch`, `openTypeGsubEffectiveLookupType`, `openTypeGsubEffectiveSubtable`, `applyOpenTypeGsubLookupPlan`, `validateOpenTypeGsubLookupPlan`, `openTypeGsubAdjustBoundaryForEdit`, `openTypeGsubNextLigatureId`, `openTypeGsubLigatureComponentCount`, `OpenTypeGposResolveResult`, `OpenTypeGposPairMatch`, `OpenTypeGposCursiveMatch`, `OpenTypeGposMarkBaseMatch`, `OpenTypeGposMarkLigatureMatch`, `OpenTypeGposMarkMarkMatch`, `openTypeGposEffectiveLookupType`, `openTypeGposEffectiveSubtable`, `validateOpenTypeGposLookupPlan`, `validateOpenTypeGposIdentity`, `applyOpenTypeGposSingleWholeLookup`, `applyOpenTypeGposPlannedLookup`, `applyOpenTypeGposLookupPlan`, `findOpenTypeGposMarkBaseParent`, `findOpenTypeGposPreviousNonMark`, `openTypeGposMarkLigatureComponent`, `UnicodeBlock`, `UnicodeBlockInfo`, `blockOf`, `blockInfo`, `UnicodeProperty`, `UnicodePropertySource`, `UnicodePropertyInfo`, `UnicodePropertyRange`, `hasProperty`, `propertyInfo`, `UnicodeScript`, `UnicodeScriptInfo`, `UnicodeScriptRange`, `scriptOf`, `scriptISO15924`, `coverage`, `isLE`, `isBE`, `bop_swap16`, `bop_swap32`, `bop_swap64`, `bit_range_mask_u64`, `bit_range_set_value_u32`.