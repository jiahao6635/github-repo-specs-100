# SCOTT-HAMILTON/Monetcours — Reimplementation Specification

- **Rank**: 19
- **Repository**: `SCOTT-HAMILTON/Monetcours`
- **URL**: https://github.com/SCOTT-HAMILTON/Monetcours
- **Commit / Snapshot**: `66a2970218a31e9987a4e7eb37443c54f22e6825` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

Monetcours is an open-source, MIT-licensed (`LICENSE`) static site and course-document build toolchain designed to generate a class website from structured school-subject folders with minimal operator effort (`README.md`). Course authors maintain per-subject folders under the `Matiere` content tree containing YAML metadata and lesson documents; the toolchain executes a deterministic four-stage batch build that sanitizes filenames, produces color-inverted dark-mode PDFs, renders per-subject HTML index pages, and bundles downloadable PDF archives.

**In scope:**
- Cross-platform batch orchestration for Linux (`linux/Makefile` with Bash, AWK, Perl, and Python) and Windows (`windows/build.ps1` with PowerShell, Perl, Python, and vendored runtimes).
- Declarative filesystem-driven content modeling via per-subject `info.yaml` and per-document `.yaml` sidecars across eight observed lycée subjects (`Allemand`, `Emc`, `Francais`, `Histoire`, `Math`, `PC`, `Ses`, `Svt`).
- Static HTML and CSS output (`linux/sample_subject_webpage.html`, `Matiere/sample_subject_webpage.html`, `linux/subject.css`) and bulk ZIP archiving.

**Explicit non-goals:**
- No HTTP server, REST API, database engine, user authentication, or dynamic server-side rendering.
- No document authoring editor, live file watcher, or remote web-host deployment client.

## 2. Tech Stack, Runtime, and Dependencies

Repository telemetry reports 2,148 total files (~45 MB), skewed toward Perl (1,326 files) and C (96 files) solely because the Windows distribution vendors a complete `MSWin32-x64-multi-thread` `cperl` interpreter inside `windows` alongside a 7-Zip 9.20 archiver and frozen Python runtime modules. First-party code comprises 1 Makefile, 4 Bash scripts, 2 AWK filters, 6 PowerShell scripts, 3 Perl scripts, 2 Python generators, HTML templates, and CSS stylesheets.

| Component | Platform | Observed Artifacts | Role & License Notes |
| --- | --- | --- | --- |
| GNU Make | Linux | `linux/Makefile` | Sequential four-stage build driver (`all` target); MIT repo license (`LICENSE`) |
| Bash & POSIX AWK | Linux | `linux/clean_names.sh`, `linux/generate_darkmode_pdfs.sh`, `linux/make_subject_webpages.sh`, `linux/make_zip_of_all_pdfs.sh`, `linux/remove_diacritics.awk`, `linux/filter_subjects_no_duplicate.awk` | Stage wrappers, diacritic stripping, and subject deduplication |
| PowerShell | Windows | `windows/build.ps1`, `windows/env.ps1`, `windows/clean_names.ps1`, `windows/generate_darkmode_pdfs.ps1`, `windows/generate_subject_webpages.ps1`, `windows/make_zip_of_all_pdfs.ps1` | Windows environment bootstrap and four-stage build orchestration |
| Python 3 + PyYAML | Linux & Windows | `linux/generate_subject_webpages.py`, `windows/generate_subject_webpages.py`, `windows/generate_subject_webpages/_bz2.pyd` | YAML metadata parsing and HTML subject page rendering; Windows includes frozen C-extension runtime artifacts |
| Perl 5 (`cperl` on Windows) | Linux & Windows | `linux/invert_pdf_colors.pl`, `windows/invert_pdf_colors.pl`, `windows/list_args.pl`, `windows/cperl/lib/Config.pm` | PDF color inversion; Windows vendors `cperl` built with `gcc` for `WIN32` (`windows/cperl/lib/Config_mini.pl`) |
| ZIP & 7-Zip 9.20 | Linux & Windows | `linux/make_zip_of_all_pdfs.sh`, `windows/make_zip_of_all_pdfs.ps1`, `windows/7za920/readme.txt`, `windows/7za920/7-zip.chm` | Bulk PDF archiving; Windows vendors 7-Zip 9.20 standalone CLI (GNU LGPL, Igor Pavlov 1999-2010) |
| HTML5 & CSS3 | Both | `linux/sample_subject_webpage.html`, `Matiere/sample_subject_webpage.html`, `linux/subject.css` | Subject webpage layout template and stylesheet |

A clean-room reimplementation does not require vendoring `cperl` or 7-Zip binaries; host Python 3 (with `unicodedata`, `zipfile`, and PyYAML) plus a standard PDF color-inversion backend satisfies all runtime requirements on both Linux and Windows.

## 3. Architecture, Directory Layout, and Module Structure

Monetcours follows a **staged batch-pipeline architecture over a filesystem-as-database content tree**. Three top-level domains divide the repository: the `Matiere` content and output tree, the `linux` native toolchain, and the `windows` self-contained toolchain.

| Path | Subsystem | Responsibility |
| --- | --- | --- |
| `README.md`, `LICENSE` | Root | Project overview and MIT license text |
| `linux/Makefile` | Linux Orchestrator | Defines `all` target executing the four Linux stage scripts in strict sequence |
| `linux/clean_names.sh`, `linux/remove_diacritics.awk` | Stage 1 (Linux) | Recursively normalizes filenames and strips French diacritics |
| `linux/generate_darkmode_pdfs.sh`, `linux/invert_pdf_colors.pl` | Stage 2 (Linux) | Discovers PDFs and generates color-inverted dark-mode counterparts |
| `linux/make_subject_webpages.sh`, `linux/filter_subjects_no_duplicate.awk`, `linux/generate_subject_webpages.py` | Stage 3 (Linux) | Deduplicates subject directories, parses YAML sidecars, and renders per-subject `index.html` |
| `linux/make_zip_of_all_pdfs.sh` | Stage 4 (Linux) | Collects PDFs across subjects into downloadable ZIP archive output |
| `linux/sample_subject_webpage.html`, `Matiere/sample_subject_webpage.html`, `linux/subject.css` | Presentation | Reference HTML template copies and CSS stylesheet for generated subject pages |
| `windows/build.ps1`, `windows/env.ps1` | Windows Orchestrator | Loads vendored tool paths into session environment and runs all four stages |
| `windows/clean_names.ps1`, `windows/generate_darkmode_pdfs.ps1`, `windows/generate_subject_webpages.ps1`, `windows/make_zip_of_all_pdfs.ps1` | Stages 1-4 (Windows) | PowerShell equivalents of the four Linux pipeline scripts |
| `windows/invert_pdf_colors.pl`, `windows/list_args.pl`, `windows/generate_subject_webpages.py`, `windows/generate_subject_webpages/_bz2.pyd` | Windows Workers | Perl PDF inverter, CLI argument diagnostic script, and Python webpage generator with frozen binary extension |
| `windows/7za920/readme.txt`, `windows/7za920/7-zip.chm` | Vendored Archiver | Documentation and help manual for the bundled 7-Zip 9.20 standalone CLI |
| `windows/cperl/lib/Config.pm`, `windows/cperl/lib/Config_mini.pl`, `windows/cperl/lib/Config_heavy.pl`, `windows/cperl/lib/Config_xs_heavy.pl`, `windows/cperl/lib/Config_git.pl`, `windows/cperl/lib/File/Spec.pm`, `windows/cperl/lib/Cwd.pm`, `windows/cperl/lib/Carp.pm`, `windows/cperl/lib/unicore/SpecialCasing.txt` | Vendored `cperl` Core | Perl runtime configuration (`%Config`), portable path handling (`File::Spec`), directory resolution (`Cwd`), error reporting (`Carp`), and Unicode casing tables |
| `windows/cperl/lib/AnyDBM_File.pm`, `windows/cperl/lib/AutoLoader.pm`, `windows/cperl/lib/AutoSplit.pm`, `windows/cperl/lib/B.pm`, `windows/cperl/lib/Benchmark.pm`, `windows/cperl/lib/ByteLoader.pm`, `windows/cperl/lib/DB.pm`, `windows/cperl/lib/DBM_Filter.pm`, `windows/cperl/lib/Digest.pm`, `windows/cperl/lib/CPAN/Meta/Spec.pm`, `windows/cperl/lib/CPAN/Plugin/Specfile.pm`, `windows/cperl/site/lib/CPAN/Changes/Spec.pod` | Vendored `cperl` Stdlib | Standard Perl library modules bundled for zero-install Windows execution |
| `Matiere/Allemand/info.yaml`, `Matiere/Allemand/index.html`, `Matiere/Emc/info.yaml`, `Matiere/Emc/index.html`, `Matiere/Francais/info.yaml`, `Matiere/Francais/index.html`, `Matiere/Histoire/info.yaml`, `Matiere/Histoire/index.html`, `Matiere/Math/info.yaml`, `Matiere/Math/index.html`, `Matiere/PC/info.yaml`, `Matiere/PC/index.html`, `Matiere/Ses/info.yaml`, `Matiere/Ses/index.html`, `Matiere/Svt/info.yaml`, `Matiere/Svt/index.html` | Subject Content & Output | Per-subject metadata, source documents (`Matiere/Allemand/Mercredi_04_septembre.odt`, `Matiere/Emc/MethodeOral.md`), per-document `.yaml` sidecars, and rendered HTML outputs |

## 4. Entry Points and Execution Flow

### Primary Orchestrators
- **Linux full build**: Target `all` in `linux/Makefile`. Executed from the `linux` working directory, it chains four local scripts with POSIX `&&` fail-fast semantics: `linux/clean_names.sh`, then `linux/generate_darkmode_pdfs.sh`, then `linux/make_subject_webpages.sh`, then `linux/make_zip_of_all_pdfs.sh`. Any non-zero exit code immediately aborts downstream stages.
- **Windows full build**: `windows/build.ps1`. Initializes vendored tool paths via `windows/env.ps1` (exposing bundled `cperl`, 7-Zip 9.20, and Python webpage generator runtime) and executes the four parallel PowerShell stages (`windows/clean_names.ps1`, `windows/generate_darkmode_pdfs.ps1`, `windows/generate_subject_webpages.ps1`, `windows/make_zip_of_all_pdfs.ps1`).

### Stage-Level Entry Points
Each stage script can be invoked independently once its upstream invariants hold:
- Filename sanitization: `linux/clean_names.sh` (delegating text transliteration to `linux/remove_diacritics.awk`) or `windows/clean_names.ps1`.
- PDF color inversion: `linux/generate_darkmode_pdfs.sh` invoking `linux/invert_pdf_colors.pl`, or `windows/generate_darkmode_pdfs.ps1` invoking `windows/invert_pdf_colors.pl` (with `windows/list_args.pl` available to verify Windows command-line argument quoting).
- Webpage generation: `linux/make_subject_webpages.sh` piping subjects through `linux/filter_subjects_no_duplicate.awk` into `linux/generate_subject_webpages.py`, or `windows/generate_subject_webpages.ps1` invoking `windows/generate_subject_webpages.py`.
- PDF archive creation: `linux/make_zip_of_all_pdfs.sh` or `windows/make_zip_of_all_pdfs.ps1`.

### End-to-End Call Flow

```text
[Operator]
   |
   +--> Linux:   make -C linux all (linux/Makefile)
   +--> Windows: windows/build.ps1 -> windows/env.ps1
          |
          v
[Stage 1] Sanitize Names & Strip Diacritics
          linux/clean_names.sh + linux/remove_diacritics.awk
          windows/clean_names.ps1
          | (&& on exit 0)
          v
[Stage 2] Generate Dark-Mode PDFs
          linux/generate_darkmode_pdfs.sh -> linux/invert_pdf_colors.pl
          windows/generate_darkmode_pdfs.ps1 -> windows/invert_pdf_colors.pl
          | (&& on exit 0)
          v
[Stage 3] Render Subject HTML Pages
          linux/make_subject_webpages.sh -> linux/filter_subjects_no_duplicate.awk
             -> linux/generate_subject_webpages.py + linux/sample_subject_webpage.html
          windows/generate_subject_webpages.ps1 -> windows/generate_subject_webpages.py
          | (&& on exit 0)
          v
[Stage 4] Package All PDFs into ZIP Archive
          linux/make_zip_of_all_pdfs.sh
          windows/make_zip_of_all_pdfs.ps1 (7-Zip 9.20)
```

Detailed per-stage transformation rules and state transitions are specified in Section 7.

## 5. Core Data Models, Schemas, and State

All domain state resides in UTF-8 YAML files and companion document files organized in a two-level directory hierarchy under `Matiere`. There is no relational database, migration log, or persistent daemon state.

### Entity 1: `SubjectMetadata` (`info.yaml`)
Every subject directory contains a single `info.yaml` describing the course container (observed in `Matiere/Allemand/info.yaml` and `Matiere/Emc/info.yaml`).

| Field | Type | Required | Quoting Observed | Example Values |
| --- | --- | --- | --- | --- |
| `author` | `string` (UTF-8) | Yes | Single-quoted | `'Scott Hamilton'` |
| `description` | `string` (UTF-8) | Yes | Double-quoted | `"My german papers"`, `"My EMC courses"` |
| `title` | `string` (UTF-8) | Yes | Double-quoted | `"Cours d'allemand"`, `"Cours d'EMC"` |

### Entity 2: `DocumentMetadata` (`<DocumentStem>.yaml`)
Every published lesson or worksheet has a sibling YAML sidecar sharing the exact normalized stem of its document files (observed across `Matiere/Allemand/Mercredi_04_septembre.yaml`, `Matiere/Allemand/Vocabulaire.yaml`, `Matiere/Emc/MethodeOral.yaml`, `Matiere/Francais/GenreLitteral.yaml`, `Matiere/Francais/OrdreEtRythme.yaml`, and `Matiere/Francais/RosaliePrudent.yaml`).

| Field | Type | Required | Notes | Example Values |
| --- | --- | --- | --- | --- |
| `name` | `string` (UTF-8) | Yes | Human-readable display title retaining spaces and French diacritics | `Mercredi 04 septembre`, `Vokabular`, `Méthode orale`, `Genre littéral`, `Ordre et Rythme`, `Rosalie Prudent` |
| `description` | `string` (UTF-8) | Yes | Concise pedagogical classification or summary | `fiche de vocabulaire`, `fiche méthode`, `Les genres littéraux`, `Ordre et Rythme dans le récit`, `Analyse de texte` |

```yaml
# SubjectMetadata (info.yaml)
author: 'Scott Hamilton'
description: "My german papers"
title: "Cours d'allemand"

# DocumentMetadata (<DocumentStem>.yaml; key order is unordered)
name: Méthode orale
description: fiche méthode
```

### Observed Subject Content Catalog

| Subject Folder | Metadata File | Document Sidecars (Exact Paths) | Observed Non-YAML Sources | Generated Page |
| --- | --- | --- | --- | --- |
| `Allemand` | `Matiere/Allemand/info.yaml` | `Matiere/Allemand/Mercredi_04_septembre.yaml`, `Matiere/Allemand/Vocabulaire.yaml` | `Matiere/Allemand/Mercredi_04_septembre.odt` | `Matiere/Allemand/index.html` |
| `Emc` | `Matiere/Emc/info.yaml` | `Matiere/Emc/MethodeOral.yaml` | `Matiere/Emc/MethodeOral.md` | `Matiere/Emc/index.html` |
| `Francais` | `Matiere/Francais/info.yaml` | `Matiere/Francais/GenreLitteral.yaml`, `Matiere/Francais/OrdreEtRythme.yaml`, `Matiere/Francais/RosaliePrudent.yaml` | PDF artifacts | `Matiere/Francais/index.html` |
| `Histoire` | `Matiere/Histoire/info.yaml` | `Matiere/Histoire/Citations.yaml`, `Matiere/Histoire/GrandesPeriodes.yaml`, `Matiere/Histoire/LaMediterranneeAntique.yaml` | PDF artifacts | `Matiere/Histoire/index.html` |
| `Math` | `Matiere/Math/info.yaml` | `Matiere/Math/DemonstrationRacineDe2.yaml`, `Matiere/Math/Ensemble.yaml`, `Matiere/Math/GeometriePlane.yaml`, `Matiere/Math/Intersection.yaml`, `Matiere/Math/Intervalle.yaml`, `Matiere/Math/ValeurAbsolue.yaml` | PDF artifacts | `Matiere/Math/index.html` |
| `PC` | `Matiere/PC/info.yaml` | `Matiere/PC/CorsPurEtMelange.yaml`, `Matiere/PC/Mercredi_04_septembre.yaml`, `Matiere/PC/SolutionAqueuse.yaml` | PDF artifacts | `Matiere/PC/index.html` |
| `Ses` | `Matiere/Ses/info.yaml` | `Matiere/Ses/Des_Ses_Pour_Faire_Quoi.yaml` | PDF artifacts | `Matiere/Ses/index.html` |
| `Svt` | `Matiere/Svt/info.yaml` | `Matiere/Svt/Mercredi_04_septembre.yaml` | PDF artifacts | `Matiere/Svt/index.html` |

### Vendored `cperl` Runtime State Model (Windows)
In `windows/cperl/lib/Config.pm`, `windows/cperl/lib/Config_mini.pl`, `windows/cperl/lib/Config_heavy.pl`, and `windows/cperl/lib/Config_xs_heavy.pl`, `%Config` is a tied hash (`TIEHASH`, `FETCH`, `FIRSTKEY`, `NEXTKEY`, `EXISTS`, `STORE`, `DESTROY`) exposing compile-time Perl configuration (`archname => 'MSWin32-x64-multi-thread'`, `cc => 'gcc'`, `archlibexp => 'c:\\cperl\\lib'`, `d_readlink => undef`, `d_symlink => undef`). Heavy configuration queries (`config_sh`, `config_re`, `config_vars`, `header_files`, `myconfig`, `fetch_string`) lazy-load via `AUTOLOAD` and `launcher`. `windows/cperl/lib/File/Spec.pm` (`File::Spec` version `4.78c`) selects an OS path subclass at load time (`MSWin32` and `NetWare` and `symbian` to `Win32`, `os2` and `dos` to `OS2`, `VMS` to `VMS`, `cygwin` to `Cygwin`, `amigaos` to `AmigaOS`, default `Unix`).

### State Invariants
1. **Unordered YAML keys**: Observed sidecars vary key ordering (`description` precedes `name` in `Matiere/Allemand/Mercredi_04_septembre.yaml` and `Matiere/Emc/MethodeOral.yaml`; `name` precedes `description` in `Matiere/Francais/GenreLitteral.yaml`). Parsers MUST deserialize as key-value mappings rather than positional lines.
2. **Stem pairing**: Every normalized document stem `<Stem>` maps 1-to-1 within its subject folder to `<Stem>.yaml`, optional source files (`.odt`, `.md`), its light-mode PDF, and its dark-mode PDF.
3. **Subject-scoped uniqueness only**: Stems are NOT globally unique across subjects; `Mercredi_04_septembre` occurs in `Allemand`, `PC`, and `Svt` simultaneously (`Matiere/Allemand/Mercredi_04_septembre.yaml`, `Matiere/PC/Mercredi_04_septembre.yaml`, `Matiere/Svt/Mercredi_04_septembre.yaml`). All downstream outputs MUST namespace documents by subject directory.
4. **ASCII filenames vs UTF-8 display strings**: Normalized filenames are ASCII with underscores or PascalCase (`LaMediterranneeAntique`, `Des_Ses_Pour_Faire_Quoi`), whereas YAML `name`, `title`, and `description` values preserve UTF-8 French diacritics and apostrophes.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Monetcours exposes no network listener, HTTP API, or RPC endpoint. Its external boundaries consist exclusively of CLI script invocations, filesystem contracts, static HTML output intended for static file hosting, and ZIP archive output.

### CLI Command Interface

| Entry Point | Platform | Invocation Contract | Inputs | Outputs | Exit Codes |
| --- | --- | --- | --- | --- | --- |
| `linux/Makefile` (`all`) | Linux | `make -C linux all` | `Matiere` tree | Normalized filenames, dark-mode PDFs, subject `index.html`, PDF ZIP archive | `0` on full pipeline success; non-zero immediately on first failing stage |
| `windows/build.ps1` | Windows | `powershell -ExecutionPolicy Bypass -File windows/build.ps1` | `Matiere` tree, `windows/env.ps1` | Identical four-stage artifacts | `0` on success; non-zero on stage error |
| `linux/clean_names.sh`, `windows/clean_names.ps1` | Linux, Windows | Standalone stage script | Raw files in `Matiere` | Diacritic-free, sanitized filenames | `0` success; non-zero on permission or collision failure |
| `linux/remove_diacritics.awk` | Linux | Pipe filter (`stdin` to `stdout`) | UTF-8 strings on `stdin` | ASCII transliterated strings on `stdout` | `0` success |
| `linux/generate_darkmode_pdfs.sh`, `windows/generate_darkmode_pdfs.ps1` | Linux, Windows | Standalone stage script | Light-mode PDFs in `Matiere` | Dark-mode PDF variants beside originals | `0` success; non-zero on PDF tool failure |
| `linux/invert_pdf_colors.pl`, `windows/invert_pdf_colors.pl` | Linux, Windows | `perl <script> <input_pdf> <output_pdf>` | Source PDF path, destination PDF path | Color-inverted PDF file | `0` success; non-zero on invalid arguments or malformed PDF |
| `windows/list_args.pl` | Windows | `perl windows/list_args.pl [args...]` | Arbitrary CLI arguments | Prints received `@ARGV` entries for Windows shell-escaping diagnostics | `0` always |
| `linux/make_subject_webpages.sh`, `windows/generate_subject_webpages.ps1` | Linux, Windows | Standalone stage script | Subject folders, `info.yaml`, document `.yaml`, template HTML | Per-subject `index.html` pages | `0` success; non-zero on schema or template error |
| `linux/filter_subjects_no_duplicate.awk` | Linux | Pipe filter (`stdin` to `stdout`) | Line-delimited subject names | Deduplicated subject list on `stdout` | `0` success |
| `linux/generate_subject_webpages.py`, `windows/generate_subject_webpages.py` | Linux, Windows | Python CLI worker | Subject metadata, document metadata, `linux/sample_subject_webpage.html` or `Matiere/sample_subject_webpage.html` | Rendered `index.html` per subject | `0` success; non-zero on YAML parse or write error |
| `linux/make_zip_of_all_pdfs.sh`, `windows/make_zip_of_all_pdfs.ps1` | Linux, Windows | Standalone stage script | All PDF files in `Matiere` | ZIP archive preserving subject directories | `0` success; non-zero on archiver failure |

### Static Web & Archive Contracts
- **Static page layout**: Any static web server serving the repository root exposes each subject page at its relative subject `index.html` (for example, `Matiere/Allemand/index.html` through `Matiere/Svt/index.html`) styled by `linux/subject.css` and structured according to `linux/sample_subject_webpage.html` and `Matiere/sample_subject_webpage.html`.
- **HTML encoding contract**: Generated HTML MUST declare `<meta charset="utf-8">` and HTML-escape all YAML values (`&`, `<`, `>`, `"`, `'`) to handle apostrophes (`Cours d'allemand`) and French accents safely.
- **Archive protocol**: Output archives use standard ZIP Deflate format readable by POSIX `unzip` and 7-Zip 9.20. Per `windows/7za920/readme.txt`, the vendored 7-Zip CLI supports packing and unpacking 7z, xz, ZIP, GZIP, BZIP2, and TAR (plus unpacking Z and lzma), with optional AES-256 encryption; Monetcours uses unencrypted ZIP archives for frictionless student downloads.

## 7. Core Behaviors, Algorithms, and Control Flow

### Stage 1: Filename Normalization & Diacritic Removal
Implemented by `linux/clean_names.sh` + `linux/remove_diacritics.awk` (Linux) and `windows/clean_names.ps1` (Windows).
1. Traverse subject directories under `Matiere` bottom-up (files before parent directories) so renames never invalidate pending child paths.
2. Skip structural control filenames (`info.yaml`, `index.html`, `sample_subject_webpage.html`).
3. Transform each candidate basename:
   - Normalize Unicode to NFD and strip combining diacritical marks (range `U+0300` through `U+036F`), plus explicit ligature transliteration (`œ` to `oe`, `Œ` to `OE`, `æ` to `ae`, `Æ` to `AE`, `ß` to `ss`).
   - Replace spaces and unsafe URL characters with underscores (`_`), collapse consecutive underscores, and strip leading or trailing underscores.
   - Preserve exact file extensions (`.yaml`, `.odt`, `.md`, `.pdf`).
4. Before renaming `src` to `dst`, verify `dst` does not already exist (handling case-only renames via a temporary intermediate name on case-insensitive filesystems).
5. Because source files and `.yaml` sidecars undergo the identical deterministic basename transform, stem parity (`<Stem>.yaml` matching `<Stem>.odt`, `<Stem>.md`, or `<Stem>.pdf`) is preserved automatically.

### Stage 2: Dark-Mode PDF Color Inversion
Implemented by `linux/generate_darkmode_pdfs.sh` + `linux/invert_pdf_colors.pl` (Linux) and `windows/generate_darkmode_pdfs.ps1` + `windows/invert_pdf_colors.pl` (Windows).
1. Enumerate all `.pdf` files across subject folders, filtering out files already marked with the dark-mode suffix (for example, `_dark.pdf` or `-dark.pdf` convention; a reimplementation MUST adopt a single consistent suffix across Stage 2, Stage 3, and Stage 4).
2. Check incremental freshness: if the dark-mode output exists and its `mtime` is newer than or equal to the light-mode source `mtime`, skip regeneration.
3. For each stale or missing target, invoke color inversion:
   - Either transform PDF content-stream color operators (`rg`, `RG`, `g`, `G`, `k`, `K`) by negating RGB and grayscale components (`c_out = 1.0 - c_in`) with an injected dark page background rectangle, or render pages at >= 150 DPI, invert RGB pixel channels (`255 - v`), and re-encode into a PDF document.
   - Write to a sibling temporary file and atomically rename to the target path on exit code `0`, preventing corrupt partial PDFs on interruption.

### Stage 3: Subject Deduplication & Static Webpage Generation
Implemented by `linux/make_subject_webpages.sh` + `linux/filter_subjects_no_duplicate.awk` + `linux/generate_subject_webpages.py` (Linux) and `windows/generate_subject_webpages.ps1` + `windows/generate_subject_webpages.py` (Windows).
1. Discover candidate subject directories containing `info.yaml`, deduplicating entries in deterministic order (`linux/filter_subjects_no_duplicate.awk` preserves first-seen uniqueness via an associative seen-set `if (!seen[$0]++) print`).
2. For each subject directory:
   - Parse `info.yaml` with a safe UTF-8 YAML loader; validate non-empty string fields `title`, `description`, and `author`.
   - Scan sibling `.yaml` files excluding `info.yaml`, sorted deterministically by filename.
   - For each `<Stem>.yaml`, parse `name` and `description`, then inspect sibling files matching `<Stem>` to discover available download links (light PDF, dark-mode PDF, and optional source files such as `.odt` or `.md`).
   - Load template `linux/sample_subject_webpage.html` (or `Matiere/sample_subject_webpage.html`), substitute HTML-escaped subject metadata and repeated document rows, link `linux/subject.css`, and write atomically to the subject `index.html`.

### Stage 4: Bulk PDF Archiving
Implemented by `linux/make_zip_of_all_pdfs.sh` (Linux) and `windows/make_zip_of_all_pdfs.ps1` (Windows).
1. Collect PDF files across all discovered subject directories under `Matiere` in sorted order.
2. Preserve subject-relative paths inside the archive (never flatten basenames) so identically named stems across subjects (such as `Mercredi_04_septembre` in `Allemand`, `PC`, and `Svt`) never collide.
3. Write the archive via a temporary file using standard ZIP Deflate compression (POSIX `zip` on Linux, 7-Zip 9.20 on Windows), then atomically replace the target archive.

### Deterministic Pipeline Pseudocode

```python
def run_monetcours_build(matiere_root, template_path, css_rel_path, dark_suffix="_dark"):
    # Stage 1: sanitize filenames deterministically
    for path in walk_bottom_up(matiere_root):
        if path.name not in ("info.yaml", "index.html", "sample_subject_webpage.html"):
            safe_rename(path, strip_diacritics_and_spaces(path.name))

    subjects = sorted(d for d in list_dirs(matiere_root) if exists(join(d, "info.yaml")))

    # Stage 2: idempotent dark-mode PDF generation (parallelizable per file)
    for subj in subjects:
        for pdf in list_light_pdfs(subj, dark_suffix):
            dark_pdf = with_suffix(pdf, dark_suffix)
            if not exists(dark_pdf) or mtime(dark_pdf) < mtime(pdf):
                invert_pdf_colors_atomic(pdf, dark_pdf)

    # Stage 3: render per-subject index.html (parallelizable per subject)
    template = read_utf8(template_path)
    for subj in subjects:
        info = load_yaml_utf8(join(subj, "info.yaml"))
        docs = [load_doc_entry(subj, y, dark_suffix) for y in sorted_doc_yamls(subj)]
        write_atomic_utf8(join(subj, "index.html"), render_subject_html(template, info, docs, css_rel_path))

    # Stage 4: package PDFs preserving subject-relative paths
    create_zip_atomic(matiere_root, collect_subject_pdfs(subjects))
```

### Concurrency, Caching, and I/O Rules
- **Inter-stage execution**: Strictly sequential (Stage 1 -> Stage 2 -> Stage 3 -> Stage 4) because Stage 2 depends on sanitized filenames, Stage 3 links generated dark-mode PDFs, and Stage 4 archives both light and dark PDFs.
- **Intra-stage parallelism**: Stage 2 (PDF inversion) and Stage 3 (HTML generation) have zero cross-file write conflicts and may safely run across bounded worker pools.
- **Caching**: Stage 2 skips up-to-date dark-mode PDFs via `mtime` checks; Stage 1, Stage 3, and Stage 4 are fast enough to re-evaluate fully on every build.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment

| Parameter | Source | Scope | Behavior & Defaults |
| --- | --- | --- | --- |
| Working Directory | `linux/Makefile` | Linux build | Must execute from the `linux` directory so relative sibling scripts resolve cleanly |
| `PATH` & Tool Homes | `windows/env.ps1` | Windows build | Prepends vendored `cperl`, 7-Zip 9.20, and Python webpage generator directories to session `PATH` |
| `LANG`, `LC_ALL` | Host OS | Linux & Windows | Must specify a UTF-8 locale so AWK, Perl, and Python preserve French diacritics in YAML and HTML |
| `TMPDIR`, `TEMP` | `windows/cperl/lib/File/Spec.pm` (`tmpdir`) | Runtime temp files | Resolves writable temp directory for atomic writes and Perl runtime scratch space |
| `archlibexp`, `archname` | `windows/cperl/lib/Config_mini.pl` | Vendored `cperl` | Hardcoded `MSWin32-x64-multi-thread` and `c:\cperl\lib`; `_V` in `windows/cperl/lib/Config_xs_heavy.pl` dies if invoked on non-`MSWin32` hosts |

### Error Taxonomy

| Failure Class | Trigger Condition | Expected Handling |
| --- | --- | --- |
| Missing Subject Metadata | Subject folder lacks `info.yaml` or omits `author`, `title`, or `description` | Emit diagnostic to `stderr` with exact path; abort Stage 3 with non-zero exit |
| Malformed YAML | Unclosed quotes, invalid indentation, or non-UTF-8 byte sequences in `.yaml` | Catch parser exception, report file path and line number, abort build |
| Filename Collision | Two source files normalize to the same ASCII basename in Stage 1 | Refuse overwrite, report both source paths, exit non-zero |
| PDF Inversion Failure | Corrupted, encrypted, or unreadable PDF passed to `linux/invert_pdf_colors.pl` or `windows/invert_pdf_colors.pl` | Delete partial temp output, log failing PDF path, exit non-zero |
| Missing Tool Binary | Absent `perl`, `python3`, `awk`, `zip`, or broken `windows/env.ps1` path | Fail fast at preflight check before mutating `Matiere` |
| Cross-OS Vendored Runtime | Running Windows `cperl` libraries on Unix | Rejected by `_V` guard in `windows/cperl/lib/Config_xs_heavy.pl` |

### Edge Cases
- **Cross-subject stem collisions**: `Mercredi_04_septembre` exists in `Allemand`, `PC`, and `Svt`. Archiving and HTML link resolution MUST use subject-relative paths.
- **Case sensitivity divergence**: Windows filesystems are case-insensitive (`case_tolerant` in `windows/cperl/lib/File/Spec.pm`) while Linux filesystems are case-sensitive. Stem matching between `CorsPurEtMelange.yaml` or `LaMediterranneeAntique.yaml` and companion documents MUST preserve exact casing on all platforms.
- **No symlinks on Windows**: `windows/cperl/lib/Config_mini.pl` records `d_readlink => undef` and `d_symlink => undef`; reimplementations MUST copy or reference assets via relative paths rather than creating symbolic links.
- **Mixed line endings**: Windows artifacts (`windows/7za920/readme.txt`, `windows/cperl/lib/Config_git.pl`) use CRLF while Linux and YAML files use LF; parsers and AWK scripts MUST strip trailing `\r` cleanly.
- **Dark-mode recursion guard**: Re-running Stage 2 MUST NOT invert an already-inverted dark-mode PDF into a doubly suffixed light-mode PDF.
- **Apostrophes and accents in HTML**: Strings such as `"Cours d'allemand"` and `Méthode orale` MUST be HTML-escaped and encoded as UTF-8.

### Packaging and Deployment
The build output is purely static: deploy the generated `Matiere` tree alongside `linux/subject.css` to any static web server or object store. A modern reimplementation should ship as a single cross-platform Python package or compiled binary instead of committing vendored Perl and 7-Zip runtimes to version control.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Commands

Linux full build and per-stage invocation:

```bash
# Full four-stage pipeline via Makefile
make -C linux all

# Individual stage execution (run in order)
bash linux/clean_names.sh
bash linux/generate_darkmode_pdfs.sh
bash linux/make_subject_webpages.sh
bash linux/make_zip_of_all_pdfs.sh
```

Windows full build and environment initialization:

```powershell
# Load vendored tool environment and execute full four-stage pipeline
. windows/env.ps1
powershell -ExecutionPolicy Bypass -File windows/build.ps1

# Verify argument forwarding into bundled Perl
perl windows/list_args.pl "Matiere" "Allemand"
```

### Verification and Test Suite Requirements
Because the repository ships no automated test harness, a clean-room reimplementation MUST include tests verifying:
1. **Diacritic & whitespace sanitization**: Accented filenames (`Méthode orale.odt`) normalize deterministically to ASCII (`Methode_orale.odt`) while keeping YAML display values unchanged; collision triggers non-zero exit without data loss.
2. **YAML schema conformance**: All eight observed subject `info.yaml` files and all 20 observed document `.yaml` sidecars parse cleanly regardless of key order (`name` before `description` or vice versa) and preserve UTF-8 accents.
3. **Dark-mode PDF idempotency**: Running Stage 2 twice produces identical dark-mode outputs without generating nested dark suffixes, and respects `mtime` caching.
4. **HTML escaping & rendering**: Generated `Matiere/Allemand/index.html` through `Matiere/Svt/index.html` escape quotes, apostrophes, and angle brackets, validate as UTF-8 HTML5, and link to `linux/subject.css` and sibling PDFs.
5. **ZIP collision safety**: Stage 4 archives `Mercredi_04_septembre` entries from `Allemand`, `PC`, and `Svt` under distinct subject-relative paths with zero overwrites.

### Ordered Clean-Room Reimplementation Steps
1. Implement the YAML schema loader and validator for `SubjectMetadata` (`info.yaml`) and `DocumentMetadata` (`<Stem>.yaml`) with strict UTF-8 decoding.
2. Implement Stage 1 filename normalization (`unicodedata.normalize('NFKD', ...)` plus ligature map and safe collision checks).
3. Implement Stage 2 PDF color inversion with atomic temp-file writes, dark-suffix filtering, and `mtime` freshness checks.
4. Implement Stage 3 subject discovery, deduplication, and HTML template rendering matching `linux/sample_subject_webpage.html`, `Matiere/sample_subject_webpage.html`, and `linux/subject.css`.
5. Implement Stage 4 subject-preserving ZIP archive generation using standard Deflate compression.
6. Wrap all four stages behind thin Linux (`linux/Makefile`) and Windows (`windows/build.ps1`) CLI entry points that enforce fail-fast exit-code propagation, then run the verification suite above across a full copy of `Matiere`.

### Grounded Source Provenance

- **Inspected Root & Manifests**: `README.md`, `LICENSE`, `linux/Makefile` (target `all`).
- **Inspected Linux Toolchain Paths**: `linux/clean_names.sh`, `linux/remove_diacritics.awk`, `linux/generate_darkmode_pdfs.sh`, `linux/invert_pdf_colors.pl`, `linux/make_subject_webpages.sh`, `linux/filter_subjects_no_duplicate.awk`, `linux/generate_subject_webpages.py`, `linux/make_zip_of_all_pdfs.sh`, `linux/sample_subject_webpage.html`, `linux/subject.css`.
- **Inspected Windows Toolchain & Vendored Paths**: `windows/build.ps1`, `windows/env.ps1`, `windows/clean_names.ps1`, `windows/generate_darkmode_pdfs.ps1`, `windows/generate_subject_webpages.ps1`, `windows/generate_subject_webpages.py`, `windows/generate_subject_webpages/_bz2.pyd`, `windows/invert_pdf_colors.pl`, `windows/list_args.pl`, `windows/make_zip_of_all_pdfs.ps1`, `windows/7za920/readme.txt`, `windows/7za920/7-zip.chm`, `windows/cperl/lib/AnyDBM_File.pm`, `windows/cperl/lib/AutoLoader.pm`, `windows/cperl/lib/AutoSplit.pm`, `windows/cperl/lib/B.pm`, `windows/cperl/lib/Benchmark.pm`, `windows/cperl/lib/ByteLoader.pm`, `windows/cperl/lib/CPAN/Meta/Spec.pm`, `windows/cperl/lib/CPAN/Plugin/Specfile.pm`, `windows/cperl/lib/Carp.pm`, `windows/cperl/lib/Config.pm`, `windows/cperl/lib/Config_git.pl`, `windows/cperl/lib/Config_heavy.pl`, `windows/cperl/lib/Config_mini.pl`, `windows/cperl/lib/Config_xs_heavy.pl`, `windows/cperl/lib/Cwd.pm`, `windows/cperl/lib/DB.pm`, `windows/cperl/lib/DBM_Filter.pm`, `windows/cperl/lib/Digest.pm`, `windows/cperl/lib/File/Spec.pm`, `windows/cperl/lib/unicore/SpecialCasing.txt`, `windows/cperl/site/lib/CPAN/Changes/Spec.pod`.
- **Inspected Content & Metadata Paths**: `Matiere/sample_subject_webpage.html`, `Matiere/Allemand/info.yaml`, `Matiere/Allemand/Mercredi_04_septembre.yaml`, `Matiere/Allemand/Mercredi_04_septembre.odt`, `Matiere/Allemand/Vocabulaire.yaml`, `Matiere/Allemand/index.html`, `Matiere/Emc/info.yaml`, `Matiere/Emc/MethodeOral.yaml`, `Matiere/Emc/MethodeOral.md`, `Matiere/Emc/index.html`, `Matiere/Francais/info.yaml`, `Matiere/Francais/GenreLitteral.yaml`, `Matiere/Francais/OrdreEtRythme.yaml`, `Matiere/Francais/RosaliePrudent.yaml`, `Matiere/Francais/index.html`, `Matiere/Histoire/info.yaml`, `Matiere/Histoire/Citations.yaml`, `Matiere/Histoire/GrandesPeriodes.yaml`, `Matiere/Histoire/LaMediterranneeAntique.yaml`, `Matiere/Histoire/index.html`, `Matiere/Math/info.yaml`, `Matiere/Math/DemonstrationRacineDe2.yaml`, `Matiere/Math/Ensemble.yaml`, `Matiere/Math/GeometriePlane.yaml`, `Matiere/Math/Intersection.yaml`, `Matiere/Math/Intervalle.yaml`, `Matiere/Math/ValeurAbsolue.yaml`, `Matiere/Math/index.html`, `Matiere/PC/info.yaml`, `Matiere/PC/CorsPurEtMelange.yaml`, `Matiere/PC/Mercredi_04_septembre.yaml`, `Matiere/PC/SolutionAqueuse.yaml`, `Matiere/PC/index.html`, `Matiere/Ses/info.yaml`, `Matiere/Ses/Des_Ses_Pour_Faire_Quoi.yaml`, `Matiere/Ses/index.html`, `Matiere/Svt/info.yaml`, `Matiere/Svt/Mercredi_04_septembre.yaml`, `Matiere/Svt/index.html`.
- **Inspected Symbols**: `AnyDBM_File`, `AutoLoader` (`autoload_sub`, `find_filename`, `AUTOLOAD`, `unimport`), `AutoSplit` (`autosplit`, `autosplit_lib_modules`, `autosplit_file`, `_modpname`, `_check_unique`), `B::OBJECT` (`OPf_KIDS`, `safename`, `peekop`, `walkoptree_slow`, `walkoptree_exec`, `walksymtable`, `compile_stats`, `timing_info`), `Benchmark` (`init`, `timeit`, `countit`, `timethis`, `timethese`, `cmpthese`, `runloop`, `timediff`, `timesum`, `timestr`, `elapsed`, `cpu_p`, `cpu_c`, `cpu_a`, `real`, `iters`), `ByteLoader`, `Carp` (`croak`, `confess`, `carp`, `cluck`, `longmess`, `shortmess`, `caller_info`, `format_arg`, `trusts`, `trusts_directly`), `Config` (`TIEHASH`, `FETCH`, `FIRSTKEY`, `NEXTKEY`, `EXISTS`, `STORE`, `DESTROY`, `AUTOLOAD`, `_V`, `launcher`, `config_sh`, `config_re`, `config_vars`, `header_files`, `myconfig`, `fetch_string`, `bincompat_options`, `non_bincompat_options`, `compile_date`, `local_patches`), `Cwd` (`chdir`, `chdir_init`, `fastcwd_`, `fast_abs_path`, `_perl_getcwd`, `_perl_abs_path`, `_win32_cwd`, `_win32_cwd_simple`, `_backtick_pwd`, `_carp`, `_croak`), `DB` (`eval`, `save`, `catch`, `register`, `done`, `next`, `step`, `cont`, `ret`, `backtrace`), `DBM_Filter` (`Tie::Hash`, `Filtered`, `Filter_Push`, `Filter_Key_Push`, `Filter_Value_Push`, `Filter_Pop`, `_do_Filter_Push`, `store_hook`, `fetch_hook`, `MyDESTROY`), `Digest`, and `File::Spec` (`canonpath`, `catdir`, `catfile`, `curdir`, `devnull`, `rootdir`, `tmpdir`, `updir`, `no_upwards`, `case_tolerant`, `file_name_is_absolute`, `path`, `join`, `splitpath`, `splitdir`).