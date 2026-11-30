# THOPHAN12/MyLogic-EDA-Tool — Reimplementation Specification

- **Rank**: 82
- **Repository**: `THOPHAN12/MyLogic-EDA-Tool`
- **URL**: https://github.com/THOPHAN12/MyLogic-EDA-Tool
- **Commit / Snapshot**: `bb7ca2b5bea5008f56adbf18343b3c318ed7dd6d` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

MyLogic EDA Tool (`mylogic-eda` v2.0.0) is a unified Python Electronic Design Automation (EDA) and VLSI CAD synthesis platform for combinational digital circuits described in a strict Verilog subset ("MyVerilog"). It provides both an interactive shell and a single-command batch synthesis pipeline spanning Verilog AST parsing, intermediate netlist extraction, And-Inverter Graph (AIG) construction, multi-pass Boolean logic optimization, area-optimal standard-cell technology mapping, structural Verilog generation, and interoperability converters for Yosys JSON and SVG schematic rendering.

**In Scope:**
- Parsing strict combinational Verilog: bitwise gates, arithmetic, shift, comparison, logical operators, ternary multiplexers (`?:`), bit concatenation and replication (`{}`), bit slices (`[]`), and combinational `always` constructs (exemplified by `demo/CAN_DO/01_combinational_gates.v`).
- Synthesis from parsed netlists to `AIG` representation and optimization via structural hashing, Dead Code Elimination (DCE), Common Subexpression Elimination (CSE), Constant Propagation, Logic Depth Balancing, and two-level Quine-McCluskey minimization.
- Area-optimal technology mapping against JSON standard-cell libraries (`techlibs/test_library.json`, `techlibs/test_library_cells.v`) and structural Verilog export.
- Ecosystem tooling: Yosys JSON conversion, SVG netlist visualization, cell-type inspection, and ModelSim or Verilog testbench verification.

**Explicit Non-Goals:**
- Sequential logic synthesis (flip-flops, clocked registers, finite-state machines; explicitly categorized as unsupported in `demo/CANNOT_DO/01_sequential_logic.v`).
- Dynamic memory array indexing (`ARRAY_INDEX`) in strict synthesis mode, timing-driven placement and routing, or network server APIs.

## 2. Tech Stack, Runtime, and Dependencies

The EDA runtime, synthesis passes, CLI, and tooling are implemented in Python, while the repository also bundles Verilog cell libraries, demo circuits, and simulation testbenches (`424` total repository files across Python, Verilog, C++, Bash, and Make). `pyproject.toml` declares `requires-python = ">=3.8"` (classifiers through `3.12`), though `core/export/verilog_writer.py` uses PEP 604 union annotations (`| None`), requiring either Python 3.10+ at runtime or `Optional` compatibility when targeting Python 3.8–3.9.

| Package | Version Constraint | Source | Role |
| :--- | :--- | :--- | :--- |
| `setuptools`, `wheel` | `setuptools>=61.0` | `pyproject.toml`, `setup.py` | PEP 517 build backend (`setuptools.build_meta`) |
| `numpy` | `>=1.21.0,<2.0.0` | `requirements.txt`, `pyproject.toml` | Numerical array utilities |
| `matplotlib` | `>=3.5.0,<4.0.0` | `requirements.txt`, `pyproject.toml` | Plotting and circuit visualization |
| `lark` | `>=1.1.9,<2.0.0` | `requirements.txt` | Grammar-driven AST parser for MyVerilog subset |
| `graphviz` | `>=0.20.0` | `pyproject.toml`, `setup.py` (`visualization` extra) | Optional graph rendering (`requires_graphviz` marker) |
| `pytest`, `pytest-cov`, `pytest-xdist` | `>=7.0.0`, `>=4.0.0`, `>=3.0.0` | `pyproject.toml`, `setup.py` (`dev` extra) | Automated unit and integration test execution |
| `black`, `flake8`, `isort`, `mypy`, `types-all` | `>=22.0`, `>=5.0`, `>=5.10`, `>=1.0`, `>=0.1` | `pyproject.toml`, `setup.py` (`dev` extra) | Formatting, linting, and static type checking |
| `sphinx`, `sphinx-rtd-theme`, `myst-parser` | `>=5.0.0`, `>=1.0.0`, `>=0.18.0` | `pyproject.toml`, `setup.py` (`docs` extra) | Documentation generation |
| `netlistsvg`, Yosys, ModelSim | External CLI binaries | `tools/visualizers/create_svg_from_json.py`, `integrations/yosys/__init__.py` | Optional external schematic rendering and HDL verification |

Pinned transitive versions are tracked in `requirements-lock.txt`, and standalone sub-package manifests exist in `tools/pyproject.toml`, `tools/requirements.txt`, and `tools/setup.py`.

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a layered compiler pipeline: **Frontend Parsing** -> **Canonical AIG Synthesis** -> **Logic Optimization** -> **Technology Mapping** -> **Structural Export and External Tooling**.

| Module or File | Primary Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `mylogic.py` | Root CLI entry point, UTF-8 logging, mode detection, shell launcher, automatic synthesis runner | `main`, `setup_logging`, `load_config`, `detect_file_type`, `_resolve_shell_mode`, `create_shell`, `run_synthesis_mode`, `check_dependencies`, `show_usage_info` |
| `cli/__init__.py`, `cli/commands/__init__.py`, `cli/mylogic_shell.py` | Interactive command shell managing active netlist session state and user commands | `MyLogicShell` |
| `parsers/__init__.py` | Top-level Verilog parser facade returning MyLogic netlist dictionaries | `parse_verilog` |
| `frontends/__init__.py`, `frontends/verilog/core/__init__.py`, `frontends/verilog/operations/special.py` | Verilog AST lowering helpers and special operation parsers (ternary MUX, concatenation, replication, bit slice, array index) | `is_ternary`, `parse_ternary_operation`, `is_concatenation`, `parse_concatenation`, `is_slice` |
| `core/__init__.py`, `core/complete_flow.py`, `core/utils/__init__.py` | Package re-exports, unified Synthesis-Optimization-Techmap orchestration, ASCII-safe logging, shared constants (`core.utils.constants`) | `run_complete_flow`, `run_synthesis_only`, `run_synthesis_optimization`, `netlist_to_verilog`, `_safe_log_msg` |
| `core/synthesis/aig.py` | And-Inverter Graph data structure (`AIG`, `AIGNode`) backing `core.synthesis.strash` and `core.synthesis.synthesis_flow` | `AIG`, `AIGNode` |
| `core/optimization/optimization_flow.py` | Unified AIG optimization pipeline invoking strash, DCE, CSE, constant propagation, and balancing | `AIGOptimizationFlow`, `optimize` |
| `core/optimization/dce.py` | Dead Code Elimination with reachability analysis, observability don't cares, and equivalent-node removal | `DCEOptimizer`, `dead_code_elimination`, `apply_dce`, `dce_analysis` |
| `core/optimization/cse.py` | Common Subexpression Elimination via canonical expression signatures and shared nodes | `CSEOptimizer`, `apply_cse`, `test_cse` |
| `core/optimization/constprop.py` | Constant Propagation for `CONST0`, `CONST1`, `GND`, `VCC` and gate algebraic simplification | `ConstPropOptimizer`, `apply_constprop`, `test_constprop` |
| `core/optimization/balance.py` | Logic Depth Balancing via levelization and balanced binary gate-tree restructuring | `BalanceOptimizer`, `apply_balance`, `test_balance` |
| `core/optimization/quine_mccluskey.py` | Exact two-level Boolean function minimization over minterms and don't-care sets | `Minterm`, `Implicant`, `QuineMcCluskey` |
| `core/technology_mapping/library_loader.py` | Standard-cell JSON library ingestion backing `core.technology_mapping.technology_mapping` | Library loader used with `techlibs/test_library.json` |
| `core/export/__init__.py`, `core/export/verilog_writer.py` | Structural Verilog serializer supporting inferred bus widths, AIG primitives, and functional expressions | `netlist_to_verilog`, `_nodes_list`, `_bus_base_and_bit`, `_split_function_args`, `_function_to_verilog_expr` |
| `techlibs/test_library.json`, `techlibs/test_library_cells.v`, `techlibs/fpga/anlogic/arith_map.v` | Area-optimal standard-cell definitions, behavioral Verilog cell models, and Anlogic FPGA arithmetic mapping | Cell definitions and Verilog modules |
| `integrations/__init__.py`, `integrations/yosys/__init__.py`, `integrations/modelsim/always_combinational_synthesis_verify_original.v` | Interoperability hooks for Yosys equivalence checks and ModelSim combinational verification | Integration wrappers and verification RTL |
| `tools/analyzers/explain_cell_types.py`, `tools/converters/convert_to_yosys_format.py`, `tools/visualizers/create_svg_from_json.py` | Standalone CLI utilities for cell taxonomy analysis, MyLogic-to-Yosys JSON export, and SVG rendering | `explain_cell_types`, `analyze_specific_file`, `convert_mylogic_to_yosys`, `create_svg_from_yosys_json`, `create_svg_manually` |
| `tools/batch_check_examples.py`, `tools/dump_ast.py`, `tools/inspect_arith_netlist.py`, `tools/run_can_do_synth_to_testbench.py`, `tools/create_tb_for_testbench_synth.py`, `tools/generate_batch_synth_testbenches.py`, `tools/test_all_components.py`, `tools/test_complete_flow.py` | Batch validation, AST dumping, arithmetic netlist inspection, automated testbench generation, and flow smoke runners | Verification and batch orchestration scripts |
| `tests/test_ast_frontend_basic.py`, `tests/test_edge_cases_combinational.py`, `tests/test_naming_collision_export.py`, `tests/test_strict_mode_parser.py`, `tests/test_syntax_error_catchall.py`, `tests/test_verilog_export.py` | Pytest regression suite covering AST parsing, combinational edge cases, strict mode, syntax errors, and export collisions | Pytest test functions |
| `docs/flowchart/COMPLETE_FLOW.md`, `docs/flowchart/TECHNOLOGY_MAPPING_FLOW.md`, `docs/openspec/README.md`, `docs/openspec/TEMPLATE.md`, `docs/openspec/SUPERPOWERS_INTEGRATION.md`, `docs/report/KET_QUA_KIEM_THU.md` | Flow diagrams, OpenSpec engineering governance, and verification reports | Documentation artifacts |

## 4. Entry Points and Execution Flow

### 1. Primary CLI (`mylogic.py`, console script `mylogic`)
`pyproject.toml` and `setup.py` register `mylogic = "mylogic:main"`. Execution progresses deterministically:
1. `main()` builds an `argparse.ArgumentParser` displaying `{DESCRIPTION} v{VERSION}` and parses shell mode, input file, debug, and synthesis arguments.
2. `setup_logging(debug, log_file)` reconfigures `sys.stdout` and `sys.stderr` to UTF-8 and attaches a `logging.StreamHandler` at `logging.DEBUG` (when `debug=True`) or `logging.INFO`.
3. `load_config()` reads optional runtime JSON settings.
4. Mode dispatch:
   - **Automatic Batch Synthesis (`run_synthesis_mode(file_path, debug)`)**: Prints a banner, executes stage 1 of 3 (`parse_verilog(file_path)`), normalizes `netlist['nodes']` (dict or list), invokes `run_complete_flow` for synthesis, optimization, and area-optimal technology mapping, and emits mapped structural Verilog before exiting.
   - **Interactive Shell (`create_shell(mode, config, file_path)`)**: `_resolve_shell_mode(args)` selects `MODE_SCALAR` if `--scalar`, `MODE_VECTOR` if `--vector`, otherwise queries `detect_file_type(args.file)` (defaulting to `MODE_VECTOR` when absent or unknown). `create_shell` instantiates `MyLogicShell(config)`, prints welcome banners, and when `file_path` is provided calls `parse_verilog(file_path)` to populate `shell.netlist`, `shell.current_netlist`, and `shell.filename`.

### 2. Programmatic Synthesis Pipeline (`core/complete_flow.py`)
External scripts and tests invoke `run_complete_flow` directly (or wrappers `run_synthesis_only` and `run_synthesis_optimization`):
```text
Verilog file --parse_verilog()--> Netlist Dict
  --> [Stage 1: Synthesis]        Netlist Dict --> AIG (core/synthesis/aig.py)
  --> [Stage 2: Optimization]     AIGOptimizationFlow.optimize(aig)
                                    (strash -> dce -> cse -> constprop -> balance)
  --> [Stage 3: Tech Mapping]     Area-optimal mapping via library_loader.py
  --> [Stage 4: Verilog Export]   netlist_to_verilog() --> outputs/mapped.v
```

### 3. Standalone Utility Entry Points
- `tools/analyzers/explain_cell_types.py`: `main()` prints the MyLogic cell taxonomy (`explain_cell_types`) and optionally summarizes node type counts in a parsed JSON file (`analyze_specific_file`).
- `tools/converters/convert_to_yosys_format.py`: `main()` reads a MyLogic JSON artifact and writes a Yosys-compatible JSON netlist (`convert_mylogic_to_yosys`).
- `tools/visualizers/create_svg_from_json.py`: `main()` converts a Yosys JSON netlist to an SVG diagram (`create_svg_from_yosys_json`), delegating to `netlistsvg` when installed and falling back to `create_svg_manually`.

## 5. Core Data Models, Schemas, and State

### 1. Parsed Netlist JSON Envelope
Observed in `outputs/01_combinational_gates_parsed.json` and `outputs/02_complex_expressions_parsed.json`, every parsed netlist serializes into a `metadata` and `netlist` envelope:

```json
{
  "metadata": {
    "tool": "MyLogic EDA Tool v2.0.0",
    "export_time": "2026-04-08T11:55:26.830389",
    "source_file": "demo/CAN_DO/01_combinational_gates.v",
    "version": "2.0.0",
    "auto_exported": true
  },
  "netlist": {
    "name": "combinational_gates",
    "inputs": ["a", "b", "c", "d"],
    "outputs": ["out_and", "out_or", "out_xor", "out_nand", "out_nor", "out_not"],
    "wires": [{"id": "wire_0", "source": "a", "destination": "and_0", "type": "connection"}],
    "nodes": [{"id": "and_0", "type": "AND", "fanins": [["a", false], ["b", false]]}],
    "attrs": {
      "source_file": "demo/CAN_DO/01_combinational_gates.v",
      "vector_widths": {"a": 1, "out_and": 1},
      "output_mapping": {"out_and": "and_0", "_temp_3": "and_3"},
      "strict_synthesis": true,
      "parameters": {}, "signed_signals": [], "functions": {}, "tasks": {},
      "parsing_stats": {"total_wires": 15, "wire_generation": "automatic", "total_nodes": 8},
      "operator_summary": {"type_counts": {"AND": 2}, "category_counts": {"logic": 8}, "total_nodes": 8}
    }
  }
}
```

### 2. Netlist Polymorphism and Field Invariants
A critical architectural invariant across the repository is dual representation of `netlist["nodes"]` and `netlist["wires"]`:

| Representation | Source Modules | Node Schema | Normalization Helper |
| :--- | :--- | :--- | :--- |
| **List of Node Dicts** | `parsers/__init__.py`, `outputs/01_combinational_gates_parsed.json`, `core/optimization/constprop.py`, `core/optimization/dce.py` | `{"id": str, "type": str, "fanins": [[sig, inv_bool], ...], "chain"?: bool}` | `_nodes_list` (`core/export/verilog_writer.py`), `_nodes_to_dict` (`balance.py`, `cse.py`) |
| **Dict Keyed by Node ID** | Unit-test fixtures (`test_balance`, `test_cse`, `test_constprop`), synthesized netlists | `{node_id: {"type": str, "inputs": [sig, ...], "output": sig, "function"?: str}}` | `_nodes_from_dict` restores original `dict` or `list` container shape |

**Key Structural Invariants:**
- Multi-input associative chains carry `"chain": true` (e.g., 4-input `or_1` in `outputs/01_combinational_gates_parsed.json`, 3-input `and_3` in `outputs/02_complex_expressions_parsed.json`).
- Compound operations (such as NAND and NOR) decompose into an intermediate gate driving `_temp_N` in `attrs.output_mapping`, followed by a `NOT` node driving the named output.
- Special frontend nodes (`frontends/verilog/operations/special.py`):
  - `MUX`: `operands = [cond_sig, true_sig, false_sig]`, `extra_attrs = {"ternary": True}`, buffered to `lhs`; materialized intermediates use deterministic suffixes `{lhs}__cond`, `{lhs}__t`, `{lhs}__f`.
  - `CONCAT`: `operands = materialized_parts` in MSB-to-LSB order with inner replications expanded; buffered to `lhs`.
  - `SLICE` vs `ARRAY_INDEX`: constant single-bit or range `[msb:lsb]` selections emit `SLICE`; non-constant indices emit `ARRAY_INDEX`.
- `attrs.parsing_stats` tracks `total_wires`, `wire_generation`, `total_nodes`, `logic_nodes`, `arith_nodes`, `shift_nodes`, `compare_nodes`, `logical_nodes`, `struct_nodes`; `attrs.operator_summary.category_counts` additionally tracks `sequential` (expected `0` under `strict_synthesis: true`).

### 3. AIG, Quine-McCluskey, Yosys, and Session Models
- **AIG (`core/synthesis/aig.py`)**: Graph container `AIG` holding `AIGNode` instances (primary inputs, primary outputs, constant nodes, and two-input AND nodes with optional edge inversion flags).
- **Quine-McCluskey (`core/optimization/quine_mccluskey.py`)**:
  - `Minterm(value: int, num_vars: int, covered: bool = False)` with fixed-width binary encoding (`_to_binary`) and value-based `__eq__` and `__hash__`.
  - `Implicant(minterms: Set[int], num_vars: int)` computing ternary cube strings (`0`, `1`, `-`) via `get_binary_representation()` and membership checks via `covers(minterm)`.
- **Yosys JSON (`tools/converters/convert_to_yosys_format.py`)**: `{ "creator": "MyLogic EDA Tool <version>", "modules": { netlist_name: { "attributes": ..., ... } } }`.
- **Stateful Objects**:
  - `MyLogicShell` holds `netlist`, `current_netlist`, and `filename`.
  - `BalanceOptimizer` tracks `node_levels: Dict[str, int]` and `level_distribution: defaultdict(int)`.
  - `ConstPropOptimizer` tracks `constant_values: Dict[str, bool]`.
  - `DCEOptimizer` tracks reachability sets and observability don't-care tuples (`Set[Tuple[bool, ...]]`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

MyLogic is a local desktop CLI, interactive shell, and Python library; it exposes no HTTP server, REST routes, or RPC daemon.

### 1. CLI Commands and Flags

| Command | Arguments and Flags | Behavior and Exit Codes |
| :--- | :--- | :--- |
| `mylogic` or `python mylogic.py` | `--version` or `-v`, `--scalar`, `--vector`, `--file path`, `--debug`, plus synthesis mode invocation | Launches interactive `MyLogicShell` (default `MODE_VECTOR`) or runs `run_synthesis_mode`. Exits `0` on clean completion, non-zero on unhandled error. |
| `python tools/analyzers/explain_cell_types.py` | Optional positional `json_file` | Prints gate taxonomy (`AND`, `OR`, `XOR`, `NAND`, `NOR`, `NOT`, `BUF`, etc.) and analyzes cell distribution in `json_file` when provided. |
| `python tools/converters/convert_to_yosys_format.py` | Required `mylogic_json_file`, optional `output_file` | Converts MyLogic JSON to Yosys JSON format. Exits `1` if arguments are missing or conversion raises an exception. |
| `python tools/visualizers/create_svg_from_json.py` | Required `yosys_json_file`, optional `output_svg` | Converts Yosys JSON to SVG (default name replaces `.json` with `.svg`). Exits `1` if arguments are missing or SVG generation returns `False`. |
| `make -f tools/Makefile target` | `help`, `install`, `install-dev`, `test`, `test-quick`, `lint`, `format`, `check-format`, `clean`, `build`, `upload`, `docs` | Standardized developer workflow wrappers defined in `tools/Makefile`. |

### 2. Core Python Library Signatures

```python
# Parsing & Orchestration (parsers/__init__.py, core/complete_flow.py)
parse_verilog(file_path: str) -> Dict[str, Any]
run_complete_flow(
    netlist: Dict[str, Any], techmap_library=None, enable_optimization: bool = True,
    enable_techmap: bool = True, output_dir: Optional[str] = None,
    write_verilog: bool = True, techmap_merge_standard_library: bool = True
) -> Dict[str, Any]
run_synthesis_only(netlist: Dict[str, Any]) -> Dict[str, Any]
run_synthesis_optimization(netlist: Dict[str, Any]) -> Dict[str, Any]

# Optimizers & Export (core/optimization/*, core/export/verilog_writer.py)
optimize(aig: AIG) -> AIG  # AIGOptimizationFlow().optimize(aig)
apply_dce(netlist: Dict[str, Any], level: str = "basic") -> Dict[str, Any]
dead_code_elimination(netlist: Dict[str, Any], level: str = "basic") -> Dict[str, Any]
dce_analysis(netlist: Dict[str, Any]) -> Dict[str, Any]
apply_cse(netlist: Dict[str, Any]) -> Dict[str, Any]
apply_constprop(netlist: Dict[str, Any]) -> Dict[str, Any]
apply_balance(netlist: Dict[str, Any]) -> Dict[str, Any]
QuineMcCluskey().minimize(minterms: List[int], num_vars: int,
    variable_names: Optional[List[str]] = None, dont_cares: Optional[List[int]] = None) -> Dict[str, Any]
netlist_to_verilog(netlist: Dict[str, Any], module_name: Optional[str] = None) -> str
```

### 3. File Input and Output Protocols
- **Inputs**: Combinational Verilog RTL (`demo/CAN_DO/01_combinational_gates.v`), JSON standard-cell library (`techlibs/test_library.json`), Verilog standard-cell simulation models (`techlibs/test_library_cells.v`, `techlibs/fpga/anlogic/arith_map.v`).
- **Outputs**: Parsed MyLogic JSON (`outputs/01_combinational_gates_parsed.json`, `outputs/02_complex_expressions_parsed.json`), mapped structural Verilog (`outputs/mapped.v`, `outputs/01_combinational_gates/01_combinational_gates_mapped.v`, `outputs/02_complex_expressions/02_complex_expressions_mapped.v`), Yosys JSON, and SVG schematics.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Unified Flow (`core/complete_flow.py`) and AIG Optimization (`core/optimization/optimization_flow.py`)
`run_complete_flow` orchestrates three deterministic stages plus optional Verilog serialization:
1. **Synthesis**: Lowers the parsed netlist dictionary into a canonical `AIG`.
2. **AIG Optimization (`AIGOptimizationFlow.optimize`)**: Runs five sequential passes directly on the `AIG` graph:
   - `_run_strash(aig)`: Structural hashing canonically merges structurally isomorphic two-input AND subgraphs.
   - `_run_dce(aig)` -> `_apply_dce_on_aig(aig)`: Backward-traverses from primary outputs and removes unreachable `AIGNode` elements.
   - `_run_cse(aig)`: Shares identical subexpressions across the graph.
   - `_run_constprop(aig)` -> `_apply_constprop_on_aig(aig)`: Folds constant-0 and constant-1 drivers through AND gates and complemented edges.
   - `_run_balance(aig)` -> `_apply_balance_on_aig(aig)`: Rebalances associative AND chains into minimum-height trees.
   - Emits node-count deltas via `_print_optimization_summary` and stores metrics retrievable by `get_statistics()`.
3. **Technology Mapping**: Always executes `area_optimal` mapping against `techmap_library` (merging the default standard cell library when `techmap_merge_standard_library=True`).
4. **Verilog Export**: Writes synthesized or mapped structural Verilog when `write_verilog=True`.

### 2. Netlist-Level Optimization Passes
- **Dead Code Elimination (`core/optimization/dce.py`)**: `DCEOptimizer.optimize(netlist, level="basic")` marks primary outputs, runs backward graph reachability (`_find_reachable_nodes`), removes unreferenced nodes (`_remove_dead_nodes`), and prunes dangling wires (`_update_wire_connections`). Extended analysis supports unused-output detection (`_is_output_unused`), observability don't-care extraction (`_extract_dont_cares`, `_find_observability_dont_cares`), don't-care reachability refinement (`_apply_dont_care_optimization`), and equivalent-node merging (`_remove_redundant_nodes`, `_are_nodes_equivalent`), with statistics exposed via `get_stats()` and `dce_analysis()`.
- **Common Subexpression Elimination (`core/optimization/cse.py`)**: `CSEOptimizer.optimize` converts `nodes` via `_nodes_to_dict`, filters computational gates (`_is_computational_node`), hashes each gate into a canonical key (`_create_expression_signature`), groups collisions (`_find_common_subexpressions`), instantiates shared nodes (`_create_shared_nodes`), rewires downstream consumers (`_update_connections`), and restores container layout via `_nodes_from_dict`.
- **Constant Propagation (`core/optimization/constprop.py`)**: `ConstPropOptimizer.optimize` copies `nodes`, initializes `constant_values` (`CONST0`, `GND`, `0` -> `False`; `CONST1`, `VCC`, `1` -> `True`) via `_initialize_constants`, propagates constant evaluations across gates (`_is_gate_node`, `_evaluate_gate`, `_propagate_constants`), and applies algebraic identities (`_simplify_logic`, e.g., `AND(a, 0) -> 0`, `OR(a, 1) -> 1`).
- **Logic Depth Balancing (`core/optimization/balance.py`)**: `BalanceOptimizer.optimize` normalizes nodes (`_nodes_to_dict`), assigns level `0` to all primary inputs, computes topological gate depth (`_calculate_logic_levels`), identifies high-fanin associative nodes (`_find_nodes_to_balance`, `_can_balance_node`), and replaces each (`_balance_node`) with a balanced binary tree (`_create_balanced_tree`) before restoring format via `_nodes_from_dict`.
- **Quine-McCluskey Minimization (`core/optimization/quine_mccluskey.py`)**: Encodes minterms and optional `dont_cares` into `Minterm` objects, iteratively combines Hamming-distance-1 pairs into `Implicant` cubes with `-` wildcards, extracts prime implicants, and selects a minimal cover over required minterms.

### 3. Special Verilog Frontend Lowering (`frontends/verilog/operations/special.py`)
```python
def parse_ternary_operation(node_builder, lhs, rhs):
    expr = strip_single_balanced_outer_parens(rhs.strip())
    parts = split_top_level_ternary(expr)  # depth-0 '?' and ':' scan
    if not parts:
        node_builder.create_simple_assignment(lhs, rhs)
        return
    cond_expr, true_expr, false_expr = parts
    cond_sig = materialize(cond_expr, f"{lhs}__cond")  # arith -> ternary -> complex
    true_sig = materialize_or_recurse_ternary(true_expr, f"{lhs}__t")
    false_sig = materialize_or_recurse_ternary(false_expr, f"{lhs}__f")
    mux_id = node_builder.create_operation_node(
        node_type="MUX", operands=[cond_sig, true_sig, false_sig], extra_attrs={"ternary": True}
    )
    node_builder.create_buffer_node(mux_id, lhs)
```
- **Concatenation and Replication (`parse_concatenation`)**: Strips outer `{` and `}`, scans top-level comma-delimited entries tracking brace depth, expands inner replications `{count{content}}` into `count` repeated items (evaluating `count` using `params`, retaining raw syntax on failure), materializes nested concatenations or slices into temporary signals, and emits `CONCAT` followed by a buffer node to `lhs`.
- **Bit Slice vs Array Indexing (`parse_slice`)**: Matches `signal[idx1]` or `signal[idx1][idx2]`; range slices (`:` in `idx1`) and constant integer indices emit `SLICE`, whereas non-constant indices emit `ARRAY_INDEX`.

### 4. Structural Verilog Export (`core/export/verilog_writer.py`)
`netlist_to_verilog` extracts ports and `attrs.vector_widths`, normalizes `nodes` via `_nodes_list`, scans signal references with `_bus_base_and_bit` (`^([A-Za-z_]\w*)\[(\d+)\]$`) to infer bus widths, parses functional strings via `_function_to_verilog_expr` and balanced-parenthesis argument splitting (`_split_function_args`), and emits structural `assign` or primitive instances for `AND`, `NOT`, `BUF`, `CONST0` (`1'b0`), `CONST1` (`1'b1`), and tolerant gates (`OR`, `XOR`, `NAND`, `NOR`, `XNOR`).

### 5. Shell Mode Heuristic and SVG Rendering Fallback
- `detect_file_type(file_path)` (`mylogic.py`) reads UTF-8 source text and returns `MODE_VECTOR` if any literal width token `[3:0]`, `[2:0]`, `[1:0]`, or `[4:0]` appears, `MODE_SCALAR` otherwise, or `"unknown"` on missing or unreadable files.
- `create_svg_from_yosys_json` (`tools/visualizers/create_svg_from_json.py`) checks input existence, invokes external `netlistsvg`, and transparently falls back to `create_svg_manually` parsing `data["modules"]` directly when `netlistsvg` is unavailable.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Quality Gates

| Setting or Source | Keys and Defaults | Purpose |
| :--- | :--- | :--- |
| `load_config` (`mylogic.py`) | Default JSON file `mylogic_config` inside the `config` directory | Runtime shell and tool configuration |
| `run_complete_flow` parameters | `enable_optimization=True`, `enable_techmap=True`, `write_verilog=True`, `techmap_merge_standard_library=True` | Per-run synthesis pipeline toggles |
| `pyproject.toml` (`tool.black`, `tool.isort`, `tool.flake8`) | `line-length = 100`, `profile = "black"`, `extend-ignore = ["E203", "E266", "E501", "W503"]` | Formatting and lint rules |
| `pyproject.toml` (`tool.mypy`) | `python_version = "3.8"`, `no_implicit_optional = true`, `strict_equality = true`, `warn_return_any = true` | Type checking (ignores missing stubs for `numpy`, `matplotlib`, `graphviz`) |
| `pyproject.toml` (`tool.pytest.ini_options`, `tool.coverage.run`) | `testpaths = ["tests"]`, `--strict-markers`, markers: `slow`, `integration`, `unit`, `performance`, `requires_yosys`, `requires_graphviz`; coverage over `core`, `cli`, `parsers`, `frontends`, `integrations` | Test discovery, selective runs, and coverage reporting |
| `docs/openspec/README.md`, `docs/openspec/TEMPLATE.md` | Mandatory 6 sections: Goal, Scope, Assumptions, Constraints, Plan, Verification | Change-specification discipline prior to multi-file edits |

### Error Handling, Boundary Conditions, and Edge Cases
- **Cross-Platform Console Encoding**: `setup_logging` guards `sys.stdout.reconfigure(encoding='utf-8')` and `sys.stderr.reconfigure(encoding='utf-8')` for Windows terminals; `_safe_log_msg` (`core/complete_flow.py`) replaces Unicode glyphs (`→`, `✅`, `📄`, `⚠️`, `⏭️`) with ASCII equivalents (`->`, `[OK]`, `[FILE]`, `[WARN]`, `[SKIP]`).
- **Strict Parsing and Syntax Errors**: Enforced and verified by `tests/test_strict_mode_parser.py` and `tests/test_syntax_error_catchall.py`; sequential RTL (`demo/CANNOT_DO/01_sequential_logic.v`) and dynamic array indexing are rejected in strict synthesis.
- **Export Naming Collisions**: Guarded against wire, port, and internal node identifier clashes (`tests/test_naming_collision_export.py`, `tests/test_verilog_export.py`).
- **Graceful Fallbacks**: `detect_file_type` catches `OSError` and `UnicodeDecodeError` returning `"unknown"`; `BalanceOptimizer.optimize` returns invalid netlists unchanged with a warning; `parse_ternary_operation` falls back to `create_simple_assignment` when ternary splitting fails; `parse_concatenation` preserves raw replication strings when count evaluation fails; outer-parenthesis stripping checks depth continuously so `(a) ? (b) : (c)` is never stripped at mismatched boundaries.
- **Packaging Note**: `pyproject.toml` declares both static `version = "2.0.0"` and `dynamic = ["version"]`, whereas `setup.py` imports `PROJECT_VERSION` from `core.utils.constants`. Reimplementations should maintain a single canonical version declaration to satisfy strict PEP 621 validators.
- **Deployment and CI**: Distributed as a Python wheel and sdist (`include_package_data=True`, `zip_safe=False`, bundling `.json`, `.md`, `.txt`, `.lib`, and `.v` assets) with continuous integration configured in `.github/workflows/ci.yml`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
```bash
# Install editable package with dev and visualization extras
pip install -e ".[dev,visualization]"

# Run interactive shell or load a combinational Verilog design
python mylogic.py
python mylogic.py --file demo/CAN_DO/01_combinational_gates.v --vector --debug

# Run auxiliary analysis, Yosys conversion, and SVG visualization
python tools/analyzers/explain_cell_types.py outputs/01_combinational_gates_parsed.json
python tools/converters/convert_to_yosys_format.py outputs/01_combinational_gates_parsed.json
python tools/visualizers/create_svg_from_json.py outputs/01_combinational_gates_parsed.json

# Run pytest suite, component smoke runners, and static checks
pytest --cov=core --cov=cli --cov=parsers --cov=frontends --cov=integrations
python tools/test_all_components.py
python tools/test_complete_flow.py
python tools/batch_check_examples.py
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics && mypy . && black --check .
```
Equivalence simulation of generated netlists (`outputs/01_combinational_gates/01_combinational_gates_mapped.v`, `outputs/02_complex_expressions/02_complex_expressions_mapped.v`) runs against `techlibs/test_library_cells.v` using testbenches `TESTBENCH/01_combinational_gates_tb/tb_01_combinational_gates_compare.v`, `TESTBENCH/02_complex_expressions/tb_02_complex_expressions.v`, and `TESTBENCH/03_always_combinational/tb_03_always_combinational.v`.

### Ordered Reimplementation Steps
1. **Foundation and Netlist Schema**: Implement `core.utils.constants` metadata, netlist dictionary builders, and dual-format node adapters (`_nodes_list`, `_nodes_to_dict`, `_nodes_from_dict`).
2. **Verilog Frontend**: Implement the Lark MyVerilog grammar and `parse_verilog` (`parsers/__init__.py`), `NodeBuilder`, expression lowering, and `frontends/verilog/operations/special.py` (`MUX`, `CONCAT`, `SLICE`, `ARRAY_INDEX`), enforcing strict combinational validation and producing the JSON schema in Section 5.
3. **AIG Synthesis**: Build `AIG` and `AIGNode` (`core/synthesis/aig.py`), structural hashing (`core.synthesis.strash`), and netlist-to-AIG lowering (`core.synthesis.synthesis_flow`).
4. **Logic Optimizers**: Implement standalone `DCEOptimizer`, `CSEOptimizer`, `ConstPropOptimizer`, `BalanceOptimizer`, and `QuineMcCluskey`, then wire the 5-pass AIG pipeline in `core/optimization/optimization_flow.py`.
5. **Technology Mapping and Export**: Implement JSON cell loading (`core/technology_mapping/library_loader.py`), area-optimal mapping against `techlibs/test_library.json`, unified structural Verilog serialization (`core/export/verilog_writer.py`), and `core/complete_flow.py`.
6. **CLI, Shell, and Tooling**: Implement `cli/mylogic_shell.py`, `mylogic.py`, and the `tools` converters, analyzers, and SVG visualizers.
7. **Verification**: Port all six `tests` modules and validate functional equivalence against `TESTBENCH` Verilog simulations.

### Grounded Source Provenance
- **Packaging and CI**: `pyproject.toml`, `setup.py`, `requirements.txt`, `requirements-lock.txt`, `LICENSE`, `.gitignore`, `.gitattributes`, `.github/workflows/ci.yml`, `tools/Makefile`, `tools/pyproject.toml`, `tools/requirements.txt`, `tools/setup.py`, `tools/.gitignore`.
- **Entry Points and CLI**: `mylogic.py` (`main`, `setup_logging`, `load_config`, `detect_file_type`, `run_synthesis_mode`, `check_dependencies`, `create_shell`, `show_usage_info`, `_resolve_shell_mode`), `cli/__init__.py`, `cli/commands/__init__.py`, `cli/mylogic_shell.py`.
- **Frontends and Parsers**: `parsers/__init__.py`, `frontends/__init__.py`, `frontends/verilog/core/__init__.py`, `frontends/verilog/operations/special.py` (`is_ternary`, `parse_ternary_operation`, `is_concatenation`, `parse_concatenation`, `is_slice`).
- **Core Synthesis, Optimization, Mapping, and Export**: `core/__init__.py`, `core/utils/__init__.py`, `core/complete_flow.py` (`run_complete_flow`, `run_synthesis_only`, `run_synthesis_optimization`, `netlist_to_verilog`, `_safe_log_msg`), `core/synthesis/aig.py`, `core/technology_mapping/library_loader.py`, `core/export/__init__.py`, `core/export/verilog_writer.py` (`netlist_to_verilog`, `_nodes_list`, `_bus_base_and_bit`, `_split_function_args`, `_function_to_verilog_expr`), `core/optimization/optimization_flow.py` (`AIGOptimizationFlow`, `optimize`, `_run_strash`, `_run_dce`, `_run_cse`, `_run_constprop`, `_run_balance`, `_apply_dce_on_aig`, `_apply_constprop_on_aig`, `_apply_balance_on_aig`, `_print_optimization_summary`, `get_statistics`), `core/optimization/balance.py` (`BalanceOptimizer`, `_nodes_to_dict`, `_nodes_from_dict`, `apply_balance`, `test_balance`), `core/optimization/constprop.py` (`ConstPropOptimizer`, `apply_constprop`, `test_constprop`), `core/optimization/cse.py` (`CSEOptimizer`, `apply_cse`, `test_cse`), `core/optimization/dce.py` (`DCEOptimizer`, `dead_code_elimination`, `apply_dce`, `dce_analysis`, `get_stats`), `core/optimization/quine_mccluskey.py` (`Minterm`, `Implicant`, `QuineMcCluskey`).
- **Techlibs, Integrations, Tools, Demos, Outputs, Tests, and Docs**: `techlibs/test_library.json`, `techlibs/test_library_cells.v`, `techlibs/fpga/anlogic/arith_map.v`, `integrations/__init__.py`, `integrations/yosys/__init__.py`, `integrations/modelsim/always_combinational_synthesis_verify_original.v`, `tools/__init__.py`, `tools/analyzers/__init__.py`, `tools/analyzers/explain_cell_types.py` (`explain_cell_types`, `analyze_specific_file`, `main`), `tools/converters/__init__.py`, `tools/converters/convert_to_yosys_format.py` (`convert_mylogic_to_yosys`, `main`), `tools/visualizers/__init__.py`, `tools/visualizers/create_svg_from_json.py` (`create_svg_from_yosys_json`, `create_svg_manually`, `main`), `tools/utilities/__init__.py`, `tools/batch_check_examples.py`, `tools/create_tb_for_testbench_synth.py`, `tools/dump_ast.py`, `tools/generate_batch_synth_testbenches.py`, `tools/inspect_arith_netlist.py`, `tools/run_can_do_synth_to_testbench.py`, `tools/test_all_components.py`, `tools/test_complete_flow.py`, `demo/CAN_DO/01_combinational_gates.v`, `demo/CANNOT_DO/01_sequential_logic.v`, `outputs/01_combinational_gates_parsed.json`, `outputs/02_complex_expressions_parsed.json`, `outputs/01_combinational_gates/01_combinational_gates_mapped.v`, `outputs/02_complex_expressions/02_complex_expressions_mapped.v`, `outputs/mapped.v`, `tests/__init__.py`, `tests/test_ast_frontend_basic.py`, `tests/test_edge_cases_combinational.py`, `tests/test_naming_collision_export.py`, `tests/test_strict_mode_parser.py`, `tests/test_syntax_error_catchall.py`, `tests/test_verilog_export.py`, `TESTBENCH/01_combinational_gates_tb/tb_01_combinational_gates_compare.v`, `TESTBENCH/02_complex_expressions/tb_02_complex_expressions.v`, `TESTBENCH/03_always_combinational/tb_03_always_combinational.v`, `docs/flowchart/COMPLETE_FLOW.md`, `docs/flowchart/TECHNOLOGY_MAPPING_FLOW.md`, `docs/openspec/README.md`, `docs/openspec/SUPERPOWERS_INTEGRATION.md`, `docs/openspec/TEMPLATE.md`, `docs/report/KET_QUA_KIEM_THU.md`.