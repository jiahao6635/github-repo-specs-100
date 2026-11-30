# BlueBlazin/pyrs — Reimplementation Specification

- **Rank**: 68
- **Repository**: `BlueBlazin/pyrs`
- **URL**: https://github.com/BlueBlazin/pyrs
- **Commit / Snapshot**: `248d1a693a8e121d8902f33db47817c856c664dd` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`pyrs` (crate version `0.4.3`) is a Python interpreter written in Rust targeting CPython `3.14` (`CPYTHON_COMPAT_VERSION`) language and runtime semantics while executing against the official CPython `3.14.3` (`CPYTHON_STDLIB_VERSION`) standard library (`src/lib.rs`, `README.md`).

**Core capabilities:**
- Executes Python source files (`.py`), inline strings (`-c`), library modules (`-m`), piped standard input, interactive multiline REPL sessions, and compiled CPython `.pyc` bytecode files.
- Compiles as a native CLI binary, an embeddable Rust library (`rlib` and `cdylib`), and a WebAssembly (`wasm32`) playground library paired with an Astro documentation site (`Cargo.toml`, `website/package.json`).
- Provides native cryptographic primitives for stdlib parity, UTF-8-safe internal lone-surrogate handling (`src/unicode.rs`), adaptive ANSI traceback rendering (`src/cli/error_style.rs`), and an in-progress C-API (`PyrsApiV1`) for scientific C-extensions (`docs/EXTENSION_CAPI_V1.md`, `docs/NUMPY_BRINGUP_GATE.md`).

**Explicit scope and non-goals:**
- Primary native targets are Linux (`x86_64`) and macOS (`x86_64` and `aarch64`), alongside browser `wasm32`.
- `pyrs` does not reimplement the pure-Python standard library in Rust; deployments reuse a host CPython 3.14 installation or stage the official CPython 3.14.3 standard library (`README.md`, `Dockerfile`).
- Documentation is restricted to implemented contracts, probe artifacts, and generated inventories rather than speculative roadmaps (`docs/README.md`).

## 2. Tech Stack, Runtime, and Dependencies

The interpreter is built with **Rust Edition 2024** (`Cargo.toml`) and exposes two Cargo features: `default = ["native-cli"]`, `native-cli` (required by the `pyrs` binary), and `wasm-vm-probe` (enables compiling `vm` and VM-backed REPL execution on `wasm32`). Release builds enforce fat LTO (`lto = "fat"`), `codegen-units = 1`, and `panic = "abort"`. The `release-wasm` profile inherits `release` while adding `opt-level = "z"` and `strip = "symbols"`. The companion documentation and playground application uses Node, `pnpm`, **Astro 5**, **Tailwind CSS 4**, MDX, and strict TypeScript (`website/package.json`, `website/tsconfig.json`).

| Layer | Dependency | Version | Purpose |
| --- | --- | --- | --- |
| Core Rust (all targets) | `blake2`, `hmac`, `md-5`, `pbkdf2`, `scrypt`, `sha1`, `sha2`, `sha3` | `0.10.6`, `0.12.1`, `0.10.6`, `0.12.2`, `0.11.0`, `0.10.6`, `0.10.9`, `0.10.8` | Native cryptographic hash and KDF backends for Python stdlib modules |
| Non-WASM CLI | `reedline`, `nu-ansi-term` | `0.45.0`, `0.50.3` | Interactive multiline REPL editing, history, syntax highlighting, and ANSI colorization |
| Unix targets | `libc` | `0.2` | POSIX OS bindings and native dynamic-extension interoperability |
| WASM (`wasm32`) | `wasm-bindgen`, `js-sys`, `web-sys`, `console_error_panic_hook` | `0.2.114`, `0.3.91`, `0.3.91`, `0.1.7` | JS interop bindings, browser Web APIs, and panic diagnostics |
| WASM entropy | `getrandom` (`wasm_js`), `getrandom_02` (`js`) | `0.4.1`, `0.2.17` | Dual entropy bindings; `getrandom_02` keeps `scrypt` via `rand_core` working on `wasm32` |
| WASM dev | `wasm-bindgen-test` | `0.3` | Browser and WASM unit testing |
| Build script | `cc` | `1.2.43` | Compiles C shims and native extension ABI bridges during Cargo builds |
| Website (`website/package.json`) | `astro`, `tailwindcss`, `clsx`, `tailwind-merge`, plus Astro MDX, Astro Tailwind, Tailwind PostCSS, and Tailwind Typography scoped packages | `^5.17.1`, `^4.2.1`, `^2.1.1`, `^3.5.0`, `^4.3.13`, `^6.0.2`, `^4.2.1`, `^0.5.19` | Static docs site, MDX authoring, Tailwind styling, and WASM playground shell |

## 3. Architecture, Directory Layout, and Module Structure

`src/lib.rs` organizes the interpreter into a layered pipeline: **Parser** (`parser`) -> **AST** (`ast`) -> **Compiler** (`compiler`) -> **Bytecode IR** (`bytecode`) -> **Virtual Machine** (`vm`) operating over **Runtime** (`runtime`), **Host** (`host`), **Unicode** (`unicode`), and **Extensions** (`extensions`). Platform adapters sit above this core: `cli` (non-`wasm32`), `wasm` (`wasm32`), and the shared `repl_core` state machine (`src/repl_core.rs`).

| File Path | Role and Responsibilities |
| --- | --- |
| `Cargo.toml` | Crate manifest (`pyrs` `0.4.3`), `cdylib` and `rlib` library targets, `pyrs` binary target, target-gated dependencies, and release profiles |
| `Dockerfile` | Multi-stage container build (`rust:bookworm` builder, `debian:bookworm-slim` runtime) bundling `pyrs` and verified CPython `3.14.3` stdlib |
| `src/main.rs` | Native CLI entry point calling `pyrs::cli::run()`; empty `main()` on `wasm32` |
| `src/lib.rs` | Crate root declaring `ast`, `bytecode`, `cli`, `compiler`, `extensions`, `host`, `parser`, `repl_core`, `runtime`, `unicode`, `vm`, `wasm`, and version constants |
| `src/ast/mod.rs` | Python 3.14 AST types (`Module`, `StmtKind`, `ExprKind`, `Pattern`, `TypeParam`, `TemplateInterpolation`, `Span`, `Spanned`, `FloatLiteral`, operators) |
| `src/bytecode/mod.rs` | Internal VM bytecode IR (`Opcode`, `Instruction`, `ExceptionHandler`, `Location`, `CodeObject` with custom `Drop`) |
| `src/bytecode/pyc.rs` | CPython 3.14 `.pyc` 16-byte header parser and writer (`PycHeader`, `PycError`, `parse_pyc_header`, `write_pyc_header`) |
| `src/bytecode/metadata.rs` | CSV loader for CPython opcode metadata (`OpcodeInfo`, `OpcodeMetadata`, `MetadataError`, `vendor_dir`) |
| `src/bytecode/cpython.rs` | CPython marshal codec (`load_pyc`, `dump_pyc`, `marshal_load_object`, `marshal_dump_object`) and `Translator` from `CpythonCode` to `CodeObject` |
| `src/repl_core.rs` | Shared multiline REPL input buffer, incomplete-input classifier, preparation pipeline, and VM execution bridge (`ReplInputSession`, `ReplCoreState`) |
| `src/unicode.rs` | Lossless bijection mapping lone UTF-16 surrogates (`0xD800..=0xDFFF`) into internal Rust `char` scalars |
| `src/cli/error_style.rs` | Terminal capability check, `COLORFGBG` palette selection, and ANSI traceback formatting (`TracebackPalette`, `format_error_for_stderr`) |
| `src/bin/print_noop_inventory.rs` | Diagnostic binary printing unimplemented no-op builtin symbols from `Vm::new().noop_builtin_inventory()` |
| `README.md`, `docs/README.md` | User documentation and authoritative contract index |
| `docs/VM_ARCHITECTURE_MAP.md`, `docs/DICT_BACKEND_CPYTHON_MAPPING.md`, `docs/UNICODE_NAME_DATA.md` | Source-backed VM placement guide, CPython dict backend mapping, and Unicode name data provenance |
| `docs/BUILTIN_PARITY.md`, `docs/CPYTHON_COMPAT_BENCHMARK.md`, `docs/CPYTHON_COMPAT_PRIORITIES.md`, `docs/PUBLIC_MICROBENCHMARKS.md`, `docs/DEVELOPER_TOOLING.md`, `docs/CLONE_AUDIT.md`, `docs/COVERAGE_GATE_POLICY.json` | Parity gates, CPython test compatibility runner specs, microbenchmarks, clone baselines, and coverage ratchet policy |
| `docs/LANGUAGE_FEATURE_INVENTORY.md`, `docs/LANGUAGE_FEATURE_INVENTORY.json`, `docs/LANGUAGE_FEATURE_MANIFEST.md`, `docs/LANGUAGE_FEATURE_MANIFEST.json`, `docs/LANGUAGE_FEATURE_PROBE_MAP.json` | Machine-readable CPython 3.14 grammar inventory, feature manifest, and probe coverage maps |
| `docs/EXTENSION_CAPI_V1.md`, `docs/EXTENSION_CAPABILITY_MATRIX.md`, `docs/EXTENSION_PACKAGING_CONTRACT.md`, `docs/NUMPY_BRINGUP_GATE.md`, `docs/CAPI_NOOP_INVENTORY.md` | Native C-API (`PyrsApiV1`), extension loader packaging, NumPy bring-up probe definitions, and C-API no-op inventory contracts |
| `docs/WASM_API_CONTRACT.md`, `docs/WASM_CAPABILITY_MATRIX.md`, `docs/WASM_CLIENT_INTEGRATION_FLOW.md`, `docs/WASM_MODULE_SUPPORT_POLICY.md`, `docs/WASM_WORKER_RUNTIME_CONTRACT.md` | Browser JS exports, capability blockers, preflight module support policy, and Web Worker timeout execution contracts |
| `website/package.json`, `website/tsconfig.json`, `website/README.md` | Astro docs and WASM playground workspace configuration and validation scripts |

## 4. Entry Points and Execution Flow

`pyrs` exposes four execution entry points depending on target architecture and build invocation:

1. **Native CLI (`src/main.rs`)**: Compiled when `not(target_arch = "wasm32")` and feature `native-cli` is enabled. `main()` delegates immediately to `std::process::exit(pyrs::cli::run())`.
2. **Rust Library (`src/lib.rs`)**: Exposes `VERSION`, `CPYTHON_COMPAT_VERSION`, `CPYTHON_STDLIB_VERSION`, and all runtime modules (`ast`, `bytecode`, `compiler`, `extensions`, `host`, `parser`, `runtime`, plus target-gated `cli`, `vm`, and `wasm`).
3. **No-op Builtin Inventory Utility (`src/bin/print_noop_inventory.rs`)**: Instantiates `Vm::new()` on non-WASM targets and writes each entry from `vm.noop_builtin_inventory()` to stdout for CI drift detection.
4. **WebAssembly Entry (`src/lib.rs` -> `wasm`)**: Built as a `cdylib` for `wasm32` (with optional `wasm-vm-probe` feature to include `vm`), exposing JS-callable execution and preflight functions governed by `docs/WASM_API_CONTRACT.md` and `docs/WASM_WORKER_RUNTIME_CONTRACT.md`.

**End-to-end execution paths inside `pyrs::cli::run()`:**
- **Source execution (`.py`, `-c`, `-m`, piped stdin)**: Resolves stdlib and module search roots (`PYRS_CPYTHON_LIB`, `PYTHONPATH`, `VIRTUAL_ENV`, respecting `-S`), parses source via `parser::parse_module` into `ast::Module` (`src/ast/mod.rs`), optionally prints AST (`--ast`), compiles via `compiler::compile_module_with_filename` into `bytecode::CodeObject` (`src/bytecode/mod.rs`), optionally prints bytecode (`--bytecode`), and executes on `vm::Vm`. Unhandled errors are styled through `format_error_for_stderr` (`src/cli/error_style.rs`) and returned as a non-zero exit code.
- **Bytecode execution (`.pyc`)**: Reads raw `.pyc` bytes -> `load_pyc` (`src/bytecode/cpython.rs`) calls `parse_pyc_header` (`src/bytecode/pyc.rs`) and `marshal_load_object(..., true)` to produce `CpythonCode` -> `translate_code` converts `CpythonCode` into a native `CodeObject` using `default_opcode_map` (`src/bytecode/metadata.rs`) and `runtime::Heap` -> executes on `vm::Vm`.
- **Interactive REPL**: `reedline` reads lines using `ReplCoreState::new(ReplProfile::NativeFull)` (`src/repl_core.rs`), dispatching colon commands (`:help`, `:clear`, `:paste`, `:timing`, `:reset`, `:quit`) or invoking `ReplCoreState::submit_line_and_execute(&mut vm, line, "<stdin>")`.

## 5. Core Data Models, Schemas, and State

### AST Representation (`src/ast/mod.rs`)

All AST nodes carry 1-based source spans via `Spanned<T>`. Python 3.14 syntax is first-class, including PEP 695 type parameters (`TypeParam`, `TypeParamKind`), PEP 750 template strings (`TemplateInterpolation`), and PEP 634 structural pattern matching (`MatchCase`, `Pattern`). `FloatLiteral` implements `Eq` using IEEE-754 bitwise equality (`self.0.to_bits() == other.0.to_bits()`) so AST comparisons distinguish `-0.0` from `+0.0` and treat identical `NaN` bit patterns as equal.

```rust
pub struct Span { pub line: usize, pub column: usize }
pub struct Spanned<T> { pub node: T, pub span: Span }
pub struct Module { pub body: Vec<Spanned<StmtKind>> }
pub struct FloatLiteral(f64);
impl PartialEq for FloatLiteral {
    fn eq(&self, other: &Self) -> bool {
        self.0.to_bits() == other.0.to_bits()
    }
}
pub enum TypeParamKind { ... }
pub struct TypeParam { ... }
pub struct ExceptHandler { ... }
pub struct MatchCase { ... }
pub struct ImportAlias { ... }
pub struct Parameter { ... }
pub struct TemplateInterpolation { ... }
pub enum StmtKind { ... }
pub enum ExprKind { ... }
pub enum Pattern { ... }
pub enum AssignTarget { ... }
```

Additional AST enums in `src/ast/mod.rs`: `DictEntry`, `ComprehensionClause`, `CallArg`, `BinaryOp`, `UnaryOp`, `BoolOp`, `AugOp`, and `Constant`.

### Internal Bytecode IR and CPython Marshal Models (`src/bytecode/mod.rs`, `src/bytecode/pyc.rs`, `src/bytecode/cpython.rs`, `src/bytecode/metadata.rs`)

```rust
pub struct Instruction { pub opcode: Opcode, pub arg: Option<u32> }
pub struct ExceptionHandler { ... }
pub struct Location { ... }
pub struct CodeObject {
    pub is_comprehension: bool,
    pub name: String,
    pub filename: String,
    pub first_line: usize,
    pub instructions: Vec<Instruction>,
    pub locations: Vec<Location>,
    pub constants: Vec<crate::runtime::Value>,
    pub names: Vec<String>,
    pub cellvars: Vec<String>,
    ...
}
pub struct PycHeader {
    pub magic: u32,
    pub bitfield: u32,
    pub hash: Option<[u8; 8]>,
    pub timestamp: Option<u32>,
    pub source_size: Option<u32>,
}
```

**State invariants:**
- `CodeObject::new(name, filename)` sets `first_line = 1`, seeds `constants` with `vec![Value::None]` (index `0` is always `None`), and sets `is_comprehension` to `true` strictly when `name` matches `"<listcomp>"`, `"<dictcomp>"`, or `"<genexpr>"`. `CodeObject` implements `Drop` for cleanup of owned code resources.
- `Location` supports start-only (`Location::new(line, column)`), PEP 657 range (`Location::with_end(line, column, end_line, end_column)`), and sentinel (`Location::unknown()`).
- `PycHeader` enforces a strict tagged union via `bitfield & 0x01`: when non-zero, `hash` must be `Some`; when zero, both `timestamp` and `source_size` must be `Some`.
- `CpythonCode` mirrors CPython 3.14 code objects, notably pairing `localsplusnames` with `localspluskinds` bitmasks (`0x40` = cellvar, `0x80` = freevar), plus `PyObject` constants (`None`, `StopIteration`, `Ellipsis`, `Bool`, `Int`, `BigInt`, compound containers, and nested code objects).
- `OpcodeMetadata` holds `Vec<OpcodeInfo>` loaded from CSV via `OpcodeMetadata::load_from_csv` and cached globally in a `OnceLock` (`default_opcode_map`).

### REPL Session State, Unicode Surrogates, and Governance Schemas

- **REPL state (`src/repl_core.rs`)**: `ReplInputSession` (`#[derive(Default)]`) owns the pending multiline buffer and exposes `is_empty()`, `has_pending_nonempty()`, `pending_source()`, and `prompt_kind() -> ReplPromptKind` (`Primary` when buffer is empty, `Continuation` otherwise). `ReplCoreState` wraps `ReplInputSession` with a `ReplProfile` (for example `ReplProfile::NativeFull`). Outcome enums are `ReplLineParseResult`, `ReplLinePrepareResult` (`NeedMoreInput`, `ParseError { source, error }`, `CompileError { source, error }`, and ready module payload), `ReplLineExecuteResult`, and `ReplSourcePrepareError`.
- **Surrogate encoding (`src/unicode.rs`)**: Because Rust `String` requires valid UTF-8 scalar values and rejects `0xD800..=0xDFFF`, `src/unicode.rs` maps those 2,048 lone UTF-16 surrogates into an internal scalar window `[INTERNAL_SURROGATE_BASE, INTERNAL_SURROGATE_LIMIT)`. Any non-surrogate scalar passes through verbatim.
- **Traceback styling (`src/cli/error_style.rs`)**: `TracebackPalette` (`Clone, Copy`) encapsulates dark-background or light-background ANSI color choices.
- **Coverage policy schema (`docs/COVERAGE_GATE_POLICY.json`)**: JSON object specifying `ratchet_floors` (`regions: 43.5`, `functions: 36.5`, `lines: 42.0`), `ratchet_source` (`ubuntu-latest (x86_64)`, baseline `2026-03-01` at `44.26`, `37.13`, `42.65` with `stability_margin: 0.5`), `long_term_targets` (`regions: 70.0`, `functions: 65.0`, `lines: 70.0`), `ignore_filename_regex`, and `targeted_test_bins` (`vm`, `differential_cpython`, `extension_smoke`, `parser`, `pyc_exec`, `pyc_translate`, `abi3_surface`).
- **Grammar inventory schema (`docs/LANGUAGE_FEATURE_INVENTORY.json`)**: JSON object with `cpython_root` and `features[]` records `{ id, kind, title, grammar_section, internal, source: { file, line } }` indexed against CPython 3.14 grammar rules.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

`pyrs` is a standalone interpreter, Rust crate, and browser WASM module; it exposes no HTTP server routes.

### CLI Commands and Flags (`README.md`, `src/main.rs`, `src/bin/print_noop_inventory.rs`)

| Invocation | Mode and Behavior | Exit Status |
| --- | --- | --- |
| `pyrs` | Launches interactive REPL when stdin is a TTY, or executes piped stdin | `0` on clean exit, non-zero on unhandled error |
| `pyrs script.py` | Parses, compiles, and executes a Python source file | `0` on success, non-zero on syntax or runtime error |
| `pyrs module.pyc` | Parses CPython 3.14 `.pyc`, translates bytecode, and executes on `Vm` | `0` on success, non-zero on header, marshal, or VM error |
| `pyrs -m package.module` | Locates and executes a library module as `__main__` | Mirrors module execution exit status |
| `pyrs -c "code"` | Executes inline Python source string | `0` on success, non-zero on error |
| `pyrs -S script.py` | Disables automatic `site` module initialization on startup | Mirrors script exit status |
| `pyrs --ast script.py` | Parses source and prints the `ast::Module` representation without executing | `0` on valid parse, non-zero on `ParseError` |
| `pyrs --bytecode script.py` | Compiles source and prints disassembled `CodeObject` instructions | `0` on valid compile, non-zero on parse or compile error |
| `pyrs --version`, `pyrs --help` | Prints `VERSION` compatibility metadata or CLI help text | `0` |
| `print_noop_inventory` | Prints one line per symbol in `Vm::new().noop_builtin_inventory()` | `0` |

### Interactive REPL Shortcuts (`README.md`)

| Command | Action |
| --- | --- |
| `:help` | Displays REPL command reference |
| `:clear` | Clears terminal or active state |
| `:paste` | Enters paste accumulation mode backed by `ReplInputSession::append_paste_line` |
| `:timing` | Toggles per-submission execution timing display |
| `:reset` | Resets pending input and session state (`ReplCoreState::reset`) |
| `:quit` | Exits the interactive REPL loop |

### Binary `.pyc` Protocol (`src/bytecode/pyc.rs`, `src/bytecode/cpython.rs`)

| Byte Offset | Width | Field | Rule |
| --- | --- | --- | --- |
| `0..4` | 4 bytes (LE `u32`) | `magic` | CPython 3.14 bytecode magic number |
| `4..8` | 4 bytes (LE `u32`) | `bitfield` | Bit `0` (`0x01`) selects hash-based (`1`) vs timestamp-based (`0`) header |
| `8..16` (if `bitfield & 0x01 != 0`) | 8 bytes | `hash` | 64-bit SipHash of source file |
| `8..12` (if `bitfield & 0x01 == 0`) | 4 bytes (LE `u32`) | `timestamp` | Source modification timestamp |
| `12..16` (if `bitfield & 0x01 == 0`) | 4 bytes (LE `u32`) | `source_size` | Source file byte length |
| `16..` | Variable | Marshaled payload | CPython marshal stream decoded by `marshal_load_object` into `PyObject` |

### Rust Library, C-API, WASM, and Website Script Interfaces

- **Rust API (`src/bytecode/cpython.rs`, `src/bytecode/pyc.rs`, `src/bytecode/metadata.rs`)**: `load_pyc(&[u8]) -> Result<CpythonCode, CpythonError>`, `dump_pyc(&CpythonCode, &PycHeader) -> Result<Vec<u8>, CpythonError>`, `marshal_load_object(&[u8], bool) -> Result<PyObject, CpythonError>`, `marshal_dump_object(&PyObject) -> Result<Vec<u8>, CpythonError>`, `translate_code(&CpythonCode, &mut Heap) -> Result<CodeObject, CpythonError>`, `parse_pyc_header(&[u8]) -> Result<(PycHeader, usize), PycError>`, `write_pyc_header(&PycHeader, &mut Vec<u8>) -> Result<(), PycError>`, `OpcodeMetadata::load_default()`, `OpcodeMetadata::load_from_csv(&Path)`.
- **Native C-API and WASM contracts**: Native extension ABI (`PyrsApiV1`) and packaging rules are specified in `docs/EXTENSION_CAPI_V1.md`, `docs/EXTENSION_PACKAGING_CONTRACT.md`, and `docs/EXTENSION_CAPABILITY_MATRIX.md`. Browser JS exports, capability blocker keys, preflight module classification, and Web Worker timeout execution are specified in `docs/WASM_API_CONTRACT.md`, `docs/WASM_CAPABILITY_MATRIX.md`, `docs/WASM_CLIENT_INTEGRATION_FLOW.md`, `docs/WASM_MODULE_SUPPORT_POLICY.md`, and `docs/WASM_WORKER_RUNTIME_CONTRACT.md`.
- **Website scripts (`website/package.json`)**: `dev`, `dev:playground` (builds WASM bundle then launches Astro dev server), `build`, `build:playground`, `wasm:build`, `check:links`, `check:release`, `report:size`, `build:check` (chains `build`, `check:links`, and `check:release`), and `preview`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Multiline REPL Input Completion and Execution (`src/repl_core.rs`)

Interactive REPL adapters (native `reedline` and browser WASM) delegate line buffering and completion detection to `ReplCoreState` and `ReplInputSession`:

1. `submit_line(line)` appends `line` plus a synthetic newline into the pending buffer, extracts `candidate = parse_candidate_source(pending)` (stripping the trailing synthetic newline), and invokes `parser::parse_module(candidate)`.
2. **Parse succeeded**: Even valid compound blocks can still be open in an interactive session if the parser synthesized an implicit dedent at EOF. `parse_success_requires_more_input(candidate, line)` calls `has_eof_implied_dedent(candidate)`; if true and the user has not submitted a blank terminating line, the session remains in `ReplPromptKind::Continuation` and returns `NeedMoreInput`.
3. **Parse failed**: `input_is_incomplete(candidate, &err)` determines whether to keep reading lines rather than emitting a syntax error. It checks for unclosed triple-quoted string literals at the error position (`starts_with_triple_quote_at`, `starts_with_triple_quote_token`), unclosed brackets, parentheses, or braces (`has_unclosed_delimiters`), and incomplete compound headers or line continuations. If incomplete, return `NeedMoreInput`; otherwise flush the pending buffer and return `ParseError`.
4. **Prepare and execute**: `submit_line_prepare_module(line, filename)` compiles a complete `Module` via `parse_and_compile_module_source` into `(Module, CodeObject)`, surfacing `CompileError` on failure. `submit_line_and_execute(vm, line, filename)` runs `run_ready_module` and `execute_module_or_expression` (supporting precompiled `CodeObject` execution): statement modules return `Ok(None)`, whereas standalone expressions return `Ok(Some(rendered_repr))`.
5. **Paste and cancellation**: `append_paste_line(line)` appends directly without evaluating, transitioning `prompt_kind()` to `Continuation`. `clear()`, `reset()`, and `interrupt()` empty the pending buffer and restore `ReplPromptKind::Primary`.

```rust
fn submit_line_and_execute(state: &mut ReplCoreState, vm: &mut Vm, line: &str, filename: &str) {
    match state.submit_line_prepare_module(line, filename) {
        NeedMoreInput => return NeedMoreInput,
        ParseError { source, error } => return ParseError { source, error },
        CompileError { source, error } => return ExecutionError { source, error },
        Ready { source, module, code } => {
            match execute_module_or_expression(vm, &module, filename, Some(&code)) {
                Ok(rendered) => return Executed { source, rendered },
                Err(error) => return ExecutionError { source, error },
            }
        }
    }
}
```

### 2. CPython `.pyc` Loading and Bytecode Translation (`src/bytecode/cpython.rs`, `src/bytecode/pyc.rs`, `src/bytecode/metadata.rs`)

`translate_code(code: &CpythonCode, heap: &mut Heap) -> Result<CodeObject, CpythonError>` lowers CPython 3.14 marshaled bytecode into `pyrs` VM instructions via `Translator`:

1. **Opcode metadata initialization**: `default_opcode_map()` lazily loads the CPython opcode CSV via `OpcodeMetadata::load_default()` -> `OpcodeMetadata::load_from_csv()` (rooted at `vendor_dir()`), ignoring blank lines, `#` comments, and any leading `"opcode"` header line, and caches `HashMap<u8, String>` inside a `OnceLock`.
2. **Closure slot mapping (`build_deref_maps`)**: Iterates `(idx, name)` over `code.localsplusnames` with corresponding `kind = code.localspluskinds.get(idx).copied().unwrap_or(0)`:
   - If `kind & 0x40 != 0`: pushes `name` to `cellvars` and records deref slot `cellvars.len() - 1`.
   - If `kind & 0x80 != 0`: pushes `name` to `freevars` and records deref slot `cellvars.len() + freevars.len() - 1`.
   - Stores `Option<u32>` per local in `deref_map` for `map_deref`.
3. **Constant conversion (`convert_constants`, `convert_object`)**: Maps `PyObject::None` to `Value::None`, `PyObject::StopIteration` to `Value::ExceptionType("StopIteration")`, `PyObject::Ellipsis` to `heap.ellipsis_singleton()`, `Bool` and `Int` directly, `BigInt` to `Value::Int(i64)` when `to_i64()` succeeds (otherwise heap-allocated `BigInt`), plus slices (`SliceValue`), tuples, and nested `CpythonCode` objects recursively.
4. **Parameter and instruction lowering (`populate_params`, `translate_instructions`)**:
   - Populates function parameter names and arities onto `CodeObject`.
   - Decodes CPython opcodes by name lookup, interning names (`intern_name`, `map_name`), remapping locals (`map_local`) and closure cells (`map_deref`), appending synthesized constants (`add_const`), detecting keyword-argument call followers (`kw_names_follower`), and lowering operator families (`map_compare_op`, `map_contains_op`, `map_is_op`, `map_binary_op`, `map_inplace_binary_op`).
   - Resolves relative jump targets via `relative_forward_target`, `relative_forward_target_plus_two`, `relative_backward_target`, `relative_backward_no_interrupt_target`, and `for_iter_target`.
5. **Compressed location and exception tables**: `decode_cpython_linetable_locations(linetable, firstlineno, instruction_count)` decodes CPython 3.11+ compressed location entries using `read_byte_from_linetable`, `read_varint_from_linetable`, and `read_signed_varint_from_linetable` into per-instruction `Location` spans, followed by parsing CPython's exception table into `Vec<ExceptionHandler>`.

```rust
fn translate(translator: &mut Translator) -> Result<CodeObject, CpythonError> {
    translator.build_deref_maps()?;
    let constants = translator.convert_constants(&translator.code.consts)?;
    let instructions = translator.translate_instructions()?;
    let locations = decode_cpython_linetable_locations(
        &translator.code.linetable,
        translator.code.firstlineno,
        instructions.len(),
    )?;
    let mut result = CodeObject::new(&translator.code.name, &translator.code.filename);
    translator.populate_params(&mut result)?;
    result.constants = constants;
    result.instructions = instructions;
    result.locations = locations;
    Ok(result)
}
```

### 3. Internal Lone-Surrogate Encoding (`src/unicode.rs`)

To preserve Python's UCS-4 string semantics (including `surrogateescape` paths and `\uD800`..`\uDFFF` literals) inside Rust UTF-8 `String` buffers, `src/unicode.rs` defines a pure bijection:

```rust
fn internal_char_from_codepoint(codepoint: u32) -> Option<char> {
    if (0xD800..=0xDFFF).contains(&codepoint) {
        char::from_u32(INTERNAL_SURROGATE_BASE + (codepoint - 0xD800))
    } else {
        char::from_u32(codepoint)
    }
}
fn surrogate_codepoint_from_internal_char(ch: char) -> Option<u32> {
    let code = ch as u32;
    if (INTERNAL_SURROGATE_BASE..INTERNAL_SURROGATE_LIMIT).contains(&code) {
        Some(0xD800 + (code - INTERNAL_SURROGATE_BASE))
    } else {
        None
    }
}
```

`surrogate_code_unit_from_internal_char` narrows the recovered surrogate to `Option<u16>`, `canonical_codepoint_for_internal_char` unwraps the surrogate or returns `ch as u32`, and `contains_internal_surrogate` scans `text.chars()` to flag strings requiring special UTF-8 encoding validation at IO boundaries.

### 4. Adaptive Terminal Traceback Colorization (`src/cli/error_style.rs`)

`format_error_for_stderr(message)` verifies `should_colorize_stderr()` using `std::io::IsTerminal` on stderr. When styling is active, `select_traceback_palette()` checks theme configuration and inspects `COLORFGBG` via `parse_colorfgbg_background_code` and `is_light_background_code` to choose a light-background or dark-background `TracebackPalette`, then delegates formatting to `colorize_error_message`. When stderr is redirected or piped, plain text is emitted unaltered.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables (`README.md`, `Dockerfile`, `src/cli/error_style.rs`)

| Variable | Allowed Values and Format | Effect |
| --- | --- | --- |
| `PYRS_CPYTHON_LIB` | Directory path to CPython 3.14 stdlib | Overrides automatic host or staged stdlib discovery; pre-set inside container runtime built from `Dockerfile` |
| `XDG_DATA_HOME` | Base user data directory | Root used by the GitHub installer when staging bundled CPython `3.14.3` stdlib |
| `PYRS_REPL_THEME` | `auto`, `dark`, `light` | Controls REPL syntax highlighting and terminal palette selection |
| `PYTHONPATH` | OS path-separator delimited directories | Prepends additional module import search roots |
| `VIRTUAL_ENV` | Active virtual environment root | Enables detection of virtualenv site-packages directories |
| `COLORFGBG` | Terminal `fg;bg` ANSI palette string | Parsed by `parse_colorfgbg_background_code` to pick light vs dark traceback colors |

### Error Taxonomy and Edge Cases

| Error Type | Defining Module | Cause and Handling |
| --- | --- | --- |
| `ParseError` | `parser` (consumed in `src/repl_core.rs`) | Lexer or grammar failure; intercepted by `input_is_incomplete` in REPL before surfacing syntax errors |
| `ReplSourcePrepareError` | `src/repl_core.rs` | Distinguishes parse failures from compiler failures during REPL preparation |
| `PycError` | `src/bytecode/pyc.rs` | Truncated `.pyc` header, invalid magic, or missing hash, timestamp, or source size during read or write |
| `MetadataError` | `src/bytecode/metadata.rs` | Missing or malformed opcode metadata CSV file |
| `CpythonError` | `src/bytecode/cpython.rs` | Marshal stream corruption, unknown opcode, out-of-bounds local or deref index, invalid jump target, or malformed linetable varint |

**Critical edge cases to preserve during reimplementation:**
- **Bitwise float equality**: `FloatLiteral::eq` compares `f64::to_bits()`, preventing constant-folding conflation of `-0.0` with `+0.0` and ensuring deterministic AST equality for `NaN`.
- **EOF-implied dedent in REPL**: A block like `if True:\n    x = 1` parses cleanly at EOF, yet interactive sessions must stay in continuation mode until a blank line terminates the block (`has_eof_implied_dedent`).
- **Dual `getrandom` crates on `wasm32`**: Because `scrypt 0.11.0` depends transitively on `getrandom 0.2.x`, `Cargo.toml` must enable JS features on both `getrandom` (`0.4.1`) and aliased `getrandom_02` (`0.2.17`).
- **UTF-8 lone surrogates**: Any string containing internal surrogate markers (`contains_internal_surrogate`) must roundtrip through `canonical_codepoint_for_internal_char` for `ord`, `repr`, and codec error handlers.
- **No-op drift prevention**: Builtin and C-API stubs are explicitly inventoried (`src/bin/print_noop_inventory.rs`, `docs/CAPI_NOOP_INVENTORY.md`) so newly added no-ops fail verification unless audited.

### Packaging and Deployment (`Dockerfile`, `Cargo.toml`, `README.md`)

- **Container image (`Dockerfile`)**: Stage 1 (`rust:bookworm`) executes `cargo build --release --locked --bin pyrs`. Stage 2 (`debian:bookworm-slim`) installs `ca-certificates`, `curl`, and `libgcc-s1`, copies the compiled `pyrs` binary, downloads the CPython `3.14.3` source tarball, verifies its SHA-256 digest (`d7fe130d0501ae047ca318fa92aa642603ab6f217901015a1df6ce650d5470cd`), extracts the stdlib and license, sets `PYRS_CPYTHON_LIB`, and configures `ENTRYPOINT` to `pyrs` with default `CMD ["--version"]`.
- **Native distribution (`README.md`)**: Distributed via GitHub Releases (nightly and stable archives plus optional CPython `3.14.3` stdlib tarball), Homebrew tap (prebuilt macOS binary with keg-isolated stdlib), `cargo install --locked`, and nightly container images.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
# Build optimized native binary (fat LTO, panic=abort)
cargo build --release --locked --bin pyrs

# Run test suite (nextest preferred; cargo test when standard harness is needed)
cargo nextest run
cargo test

# Audit unimplemented no-op builtin inventory
cargo run --bin print_noop_inventory

# Container build and execution
docker build -t pyrs:local .
docker run --rm pyrs:local --version

# Companion Astro documentation and WASM playground checks
pnpm --dir website install
pnpm --dir website build:check
pnpm --dir website build:playground
pnpm --dir website report:size
```

### Ordered Reimplementation Steps

1. **Foundation (`src/lib.rs`, `src/unicode.rs`, `src/ast/mod.rs`)**: Establish the Cargo crate with `cdylib` and `rlib` targets, feature gates (`native-cli`, `wasm-vm-probe`), version constants, internal surrogate bijection, and full Python 3.14 AST types (including `FloatLiteral` bitwise equality, `TypeParam`, `Pattern`, and `TemplateInterpolation`).
2. **Parser and Compiler (`parser`, `compiler`, `src/bytecode/mod.rs`)**: Implement CPython 3.14 grammar parsing against `docs/LANGUAGE_FEATURE_INVENTORY.json` and lower AST nodes into `CodeObject`, `Instruction`, `Location`, and `ExceptionHandler`.
3. **CPython `.pyc` Pipeline (`src/bytecode/pyc.rs`, `src/bytecode/metadata.rs`, `src/bytecode/cpython.rs`)**: Implement the 16-byte hash and timestamp `.pyc` header codec, CSV opcode loader, marshal reader and writer, `Translator` deref and operator lowering, and PEP 657 compressed linetable decoder.
4. **Runtime and VM (`runtime`, `host`, `vm`)**: Build the heap, CPython-aligned dict backend (`docs/DICT_BACKEND_CPYTHON_MAPPING.md`), VM dispatch loop (`docs/VM_ARCHITECTURE_MAP.md`), builtin parity surface (`docs/BUILTIN_PARITY.md`), crypto backends (`blake2`, `sha2`, `sha3`, `scrypt`, `pbkdf2`, `hmac`, `sha1`, `md-5`), and stdlib resolution (`PYRS_CPYTHON_LIB`, `PYTHONPATH`, `VIRTUAL_ENV`).
5. **Interactive REPL and Native CLI (`src/repl_core.rs`, `src/cli/error_style.rs`, `src/main.rs`)**: Implement `ReplInputSession` and `ReplCoreState` multiline completion semantics, wire `reedline` and CLI flags (`-c`, `-m`, `-S`, `--ast`, `--bytecode`), and add `COLORFGBG`-aware stderr colorization.
6. **C-API Extensions (`extensions`)**: Export `PyrsApiV1` and dynamic module loading per `docs/EXTENSION_CAPI_V1.md`, `docs/EXTENSION_PACKAGING_CONTRACT.md`, and `docs/NUMPY_BRINGUP_GATE.md`.
7. **WASM Runtime and Docs Site (`wasm`, `website/package.json`, `website/tsconfig.json`)**: Build `wasm32` bindings using `release-wasm` and dual `getrandom` features per `docs/WASM_API_CONTRACT.md` and `docs/WASM_WORKER_RUNTIME_CONTRACT.md`, integrated into the Astro site.
8. **Parity and Quality Gates**: Enforce differential CPython 3.14 tests, `print_noop_inventory` (`src/bin/print_noop_inventory.rs`), and the `docs/COVERAGE_GATE_POLICY.json` ratchet floors (`43.5%` regions, `36.5%` functions, `42.0%` lines across the seven targeted test binaries).

### Grounded Source Provenance

- **Manifests and build files**: `Cargo.toml`, `Dockerfile`, `website/package.json`, `website/tsconfig.json`.
- **Entry points and core Rust source files**: `src/main.rs`, `src/lib.rs`, `src/ast/mod.rs`, `src/bytecode/mod.rs`, `src/bytecode/pyc.rs`, `src/bytecode/metadata.rs`, `src/bytecode/cpython.rs`, `src/repl_core.rs`, `src/unicode.rs`, `src/cli/error_style.rs`, `src/bin/print_noop_inventory.rs`.
- **Documentation and policy artifacts**: `README.md`, `docs/README.md`, `website/README.md`, `docs/BUILTIN_PARITY.md`, `docs/CAPI_NOOP_INVENTORY.md`, `docs/CLONE_AUDIT.md`, `docs/COVERAGE_GATE_POLICY.json`, `docs/CPYTHON_COMPAT_BENCHMARK.md`, `docs/CPYTHON_COMPAT_PRIORITIES.md`, `docs/DEVELOPER_TOOLING.md`, `docs/DICT_BACKEND_CPYTHON_MAPPING.md`, `docs/EXTENSION_CAPABILITY_MATRIX.md`, `docs/EXTENSION_CAPI_V1.md`, `docs/EXTENSION_PACKAGING_CONTRACT.md`, `docs/LANGUAGE_FEATURE_INVENTORY.json`, `docs/LANGUAGE_FEATURE_INVENTORY.md`, `docs/LANGUAGE_FEATURE_MANIFEST.json`, `docs/LANGUAGE_FEATURE_MANIFEST.md`, `docs/LANGUAGE_FEATURE_PROBE_MAP.json`, `docs/NUMPY_BRINGUP_GATE.md`, `docs/PUBLIC_MICROBENCHMARKS.md`, `docs/UNICODE_NAME_DATA.md`, `docs/VM_ARCHITECTURE_MAP.md`, `docs/WASM_API_CONTRACT.md`, `docs/WASM_CAPABILITY_MATRIX.md`, `docs/WASM_CLIENT_INTEGRATION_FLOW.md`, `docs/WASM_MODULE_SUPPORT_POLICY.md`, `docs/WASM_WORKER_RUNTIME_CONTRACT.md`.
- **Verified key symbols**: `main`, `Span`, `Spanned`, `Module`, `StmtKind`, `ExprKind`, `Pattern`, `TypeParam`, `TypeParamKind`, `TemplateInterpolation`, `FloatLiteral`, `ExceptHandler`, `MatchCase`, `ImportAlias`, `Parameter`, `DictEntry`, `ComprehensionClause`, `AssignTarget`, `CallArg`, `BinaryOp`, `UnaryOp`, `BoolOp`, `AugOp`, `Constant`, `Opcode`, `Instruction`, `ExceptionHandler`, `Location`, `CodeObject`, `PycHeader`, `PycError`, `parse_pyc_header`, `write_pyc_header`, `read_u32_le`, `OpcodeInfo`, `OpcodeMetadata`, `MetadataError`, `vendor_dir`, `CpythonError`, `CpythonCode`, `PyObject`, `load_pyc`, `dump_pyc`, `marshal_load_object`, `marshal_dump_object`, `translate_code`, `default_opcode_map`, `Translator`, `build_deref_maps`, `convert_constants`, `convert_object`, `populate_params`, `translate_instructions`, `decode_cpython_linetable_locations`, `ReplInputSession`, `ReplCoreState`, `ReplProfile`, `ReplPromptKind`, `ReplLineParseResult`, `ReplLinePrepareResult`, `ReplSourcePrepareError`, `parse_candidate_source`, `parse_success_requires_more_input`, `has_eof_implied_dedent`, `input_is_incomplete`, `has_unclosed_delimiters`, `parse_and_compile_module_source`, `internal_char_from_codepoint`, `surrogate_codepoint_from_internal_char`, `surrogate_code_unit_from_internal_char`, `canonical_codepoint_for_internal_char`, `contains_internal_surrogate`, `TracebackPalette`, `format_error_for_stderr`, `should_colorize_stderr`, `parse_colorfgbg_background_code`, `is_light_background_code`, `select_traceback_palette`, `colorize_error_message`.