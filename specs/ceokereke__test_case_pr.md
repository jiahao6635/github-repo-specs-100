# ceokereke/test_case_pr — Reimplementation Specification

- **Rank**: 27
- **Repository**: `ceokereke/test_case_pr`
- **URL**: https://github.com/ceokereke/test_case_pr
- **Commit / Snapshot**: `f42b6d89907a705ff0665e777421b060b33f19f2` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`ceokereke/test_case_pr` is an offline software-testing research suite for **Test Case Prioritization (TCP)** and **fault-detection potential evaluation** across the seven classic Siemens C benchmark programs (`tcas`, `totinfo`, `printtokens`, `printtokens2`, `replace`, `schedule`, and `schedule2`). The repository combines coverage-based test suite selection scripts authored in Python, fault-comparison and result-consolidation tooling, exploratory metaheuristic TCP prototypes using Cuckoo Search Optimization (CSO) and Genetic Algorithms (GA), and C benchmark subjects paired with Bash test and execution-trace harnesses.

Core capabilities:
- Parse benchmark test suites and collect per-test statement and branch coverage using `gcov` under the `Branch Executed` metric.
- Generate nine prioritized test suites per C subject across three strategies (Random, Total coverage, Additional coverage) and three coverage criteria (statement, branch, combined statement and branch) bounded by per-program coverage ceilings (`maxlimit`).
- Persist prioritized test suites as Python `pickle` artifacts and evaluate their fault-detection effectiveness by diffing outputs across fault-seeded program variants.
- Execute bulk benchmark test suites and Aristotle trace-collection harnesses via generated Bash scripts.

Explicit scope and non-goals: local command-line batch research workflow only; no network server, persistent database, graphical interface, external package manifest, or `Branch taken` gcov mode.

## 2. Tech Stack, Runtime, and Dependencies

The repository contains no dependency manifests or container definitions. It relies exclusively on standard system toolchains and Python standard library modules across C (355 files), Python (112 files), and Bash (8 scripts) under an MIT license (`LICENSE`).

| Layer | Runtime or Tool | Standard Libraries & Flags | Role in System |
| :--- | :--- | :--- | :--- |
| TCP Orchestration | Python 2.7 (legacy source); Python 3.8+ recommended for clean reimplementation | `os`, `sys`, `subprocess`, `pickle` | Runs test parsing, `gcov` collection, prioritization, and binary serialization in `old_ideas/main.py` and benchmark `main.py` drivers |
| Fault Evaluation | Python 2.7 or Python 3.8+ | Standard library filesystem and subprocess facilities | Compares outputs of baseline versus faulty C versions (`Fault potential analysis of Testsuites/gather.py`, `Fault potential analysis of Testsuites/consolidate.py`) |
| Subject Programs | GCC (C89 K&R C compatibility mode) | `<stdio.h>`, `<ctype.h>`, `<string.h>`, `-fprofile-arcs -ftest-coverage` | Compiles Siemens benchmark sources (`benchmarks/printtokens/printtokens.c`, `benchmarks/replace/replace.c`, `benchmarks/schedule/schedule.c`, etc.) |
| Coverage Tooling | GNU `gcov` | Branch and line coverage reports (`Branch Executed` metric) | Measures per-test and cumulative statement and branch coverage |
| Batch & Trace Runners | POSIX Bash, Unix coreutils (`rm`, `mkdir`, `pwd`, `cp`, `echo`) | Optional `$ARISTOTLE_DB_DIR` environment variable | Executes full test pools (`runall.sh`) and collects instrumented traces (`gettraces.sh`) |

## 3. Architecture, Directory Layout, and Module Structure

The codebase is organized into four functional subsystems: (1) the core coverage-driven TCP pipeline, (2) the fault-potential analysis and consolidation subsystem, (3) an archive of exploratory CSO and GA TCP prototypes, and (4) the seven Siemens C benchmark subjects with Bash execution harnesses. Because `main.py` relies on working-directory resolution and local module imports, benchmark folders replicate the driver script alongside subject C code.

| Subsystem | Exact File Paths | Responsibility |
| :--- | :--- | :--- |
| TCP Driver | `old_ideas/main.py`, `benchmarks/schedule/main.py`, `benchmarks/schedule2/main.py`, `benchmarks/totinfo/main.py` | Identical entry-point orchestrator initializing `pname` and `maxlimit`, clearing `outputs`, calling the five pipeline modules, and pickling nine output suites |
| TCP Core Modules | `old_ideas/testset_parse.py`, `old_ideas/gcov_parse.py`, `old_ideas/rand_pri.py`, `old_ideas/tot_pri.py`, `old_ideas/add_pri.py` | Modular pipeline stages: test pool parsing, `gcov` statement and branch extraction, random prioritization, total-coverage prioritization, and additional-coverage prioritization |
| Fault Potential Analysis | `Fault potential analysis of Testsuites/README.md`, `Fault potential analysis of Testsuites/gather.py`, `Fault potential analysis of Testsuites/fault_analysis.py`, `Fault potential analysis of Testsuites/consolidate.py`, `Testsuit Fault potential analysis/gather.py`, `Testsuit Fault potential analysis/fault_analysis.py`, `Sample Results and Screen shots/Finalresults.txt` | Per-subject fault detection evaluation comparing outputs of variant C binaries on the nine pickled test suites, plus cross-benchmark consolidation into `FinalResults` |
| Metaheuristic Prototypes | `old_ideas/main_cso.py`, `old_ideas/main_initial.py`, `old_ideas/cso_initial.py`, `old_ideas/cso_tcp.py`, `old_ideas/cso_tcp copy.py`, `old_ideas/cso_claude.py`, `old_ideas/cso_claude copy 2.py`, `old_ideas/cso_ga_tcp.py`, `old_ideas/cso_ga_tcp_claude_okay_copy.py`, `old_ideas/cuckoo_search_tcp.py`, `old_ideas/cuckoo_search_tcp_copy.py`, `old_ideas/cuckoo_search_tcp_multi_tbs.py`, `old_ideas/cuckoo-search-tcp_copy.py`, `old_ideas/cuckoo-search-tcp_initial_claude.py`, `old_ideas/ga_test.py`, `old_ideas/ga_test_tcas.py`, `old_ideas/ga_test_tcp.py`, `old_ideas/ga_test_tcp_read_copy.py`, `old_ideas/gaTest223.py`, `old_ideas/fault_analysis.py`, `old_ideas/fault_analysis1.py`, `old_ideas/output_file.txt`, `old_ideas/output_file00.txt`, `old_ideas/output_file1.txt`, `old_ideas/output_file2.txt`, `old_ideas/output_filesuite.txt` | Iterative research prototypes exploring Cuckoo Search Optimization, Genetic Algorithms, hybrid CSO-GA TCP, and multi-benchmark execution alongside captured text logs |
| Siemens C Subjects | `benchmarks/printtokens/printtokens.c`, `benchmarks/printtokens/stream.h`, `benchmarks/printtokens/tokens.h`, `benchmarks/printtokens_2.0/printtokens/source.alt/source.orig/print_tokens.c`, `benchmarks/printtokens2/printtokens2.c`, `benchmarks/printtokens2/stream.h`, `benchmarks/printtokens2/tokens.h`, `benchmarks/printtokens2_2.0/printtokens2/source.alt/source.orig/print_tokens2.c`, `benchmarks/replace/replace.c`, `benchmarks/replace/v1/replace.c`, `benchmarks/schedule/schedule.c`, `benchmarks/schedule/input/gene1.c`, `benchmarks/schedule2/schedule2.c`, `benchmarks/schedule2/schedule2.h`, `benchmarks/tcas/tcas.c`, `benchmarks/tcas/safe/tcas.c`, `benchmarks/tcas/README.md`, `benchmarks/totinfo/chisq.h`, `benchmarks/totinfo/gamma.h` | Seven C subject programs (lexers, regex replacer, priority schedulers, collision avoidance, statistical contingency info), alternate fault versions, and input generator |
| Bash Test & Trace Harnesses | `benchmarks/printtokens_2.0/printtokens/scripts/runall.sh`, `benchmarks/printtokens_2.0/printtokens/scripts/gettraces.sh`, `benchmarks/printtokens2_2.0/printtokens2/scripts/runall.sh`, `benchmarks/printtokens2_2.0/printtokens2/scripts/gettraces.sh`, `benchmarks/schedule_2.0/schedule/scripts/runall.sh`, `benchmarks/schedule_2.0/schedule/scripts/gettraces.sh`, `benchmarks/schedule2_2.0/schedule2/scripts/runall.sh`, `benchmarks/schedule2_2.0/schedule2/scripts/gettraces.sh` | Generated sequential Bash test runners (`script type: R`) and Aristotle trace harvesters (`script type: T`) |

## 4. Entry Points and Execution Flow

The system exposes four distinct CLI entry-point families, all invoked synchronously from a local shell:

1. **Prioritization Pipeline Drivers** (`old_ideas/main.py`, `benchmarks/schedule/main.py`, `benchmarks/schedule2/main.py`, `benchmarks/totinfo/main.py`): Executed from inside a subject program directory whose directory name matches the C source base name (`pname`). The driver resolves `script_directory`, reads `pname` from `pwd`, clears and recreates the `outputs` folder, parses the test universe, gathers per-test `gcov` metrics, executes Random, Total, and Additional prioritizers, prints suite cardinalities and `No_of_tests`, recreates the `results` folder, pickles nine prioritized suite files, and prints `Task Complete.Thank you.`.
2. **Fault Potential Evaluation** (`Fault potential analysis of Testsuites/gather.py`, `Fault potential analysis of Testsuites/consolidate.py`): Executed in two phases per `Fault potential analysis of Testsuites/README.md`—first `gather.py` runs inside each subject folder (delegating to `Fault potential analysis of Testsuites/fault_analysis.py` against the pickled `results` suites and versioned C binaries), then `consolidate.py` runs in the parent folder enclosing all benchmark directories to emit aggregated effectiveness results (`Sample Results and Screen shots/Finalresults.txt`).
3. **Batch Execution & Trace Scripts** (`runall.sh` and `gettraces.sh` across the four `2.0` packages): Executed from each benchmark's `scripts` directory to invoke compiled binaries sequentially across numbered tests `1..N`.
4. **C Subject Binaries**: Compiled individually from subject sources (`printtokens.c`, `printtokens2.c`, `replace.c`, `schedule.c`, `schedule2.c`, `tcas.c`) and invoked directly per test case.

```text
[Subject Folder: <pname>]
   |
   +--> main.py
   |      1. Derive pname from pwd; recreate outputs directory
   |      2. testset_parse.parse(pname, location) --> (testset, tot_statements, No_of_tests)
   |      3. gcov_parse.parse(testset, tot_statements) --> (state_testset, branch_testset, sb_testset)
   |      4. rand_pri.pri(testset.values(), pname, location, maxlimit) --> (Ran_S, Ran_B, Ran_SB)
   |      5. tot_pri.pri(state_testset, branch_testset, sb_testset, pname, location, maxlimit) --> (Tot_S, Tot_B, Tot_SB)
   |      6. add_pri.pri(state_testset, branch_testset, sb_testset, pname, location, maxlimit) --> (Add_S, Add_B, Add_SB)
   |      7. Recreate results directory; pickle.dump 9 suites (sran..sbadd)
   |
   +--> gather.py --> fault_analysis.py (diff baseline vs faulty C versions across 9 suites)
   |
[Parent Folder]
   +--> consolidate.py --> consolidated FinalResults report
```

## 5. Core Data Models, Schemas, and State

### Python TCP Pipeline State

The orchestration drivers (`old_ideas/main.py`, `benchmarks/schedule/main.py`, `benchmarks/schedule2/main.py`, `benchmarks/totinfo/main.py`) enforce fixed in-memory contracts and benchmark coverage ceilings:

| Symbol or Structure | Type Signature | Invariants and Semantics |
| :--- | :--- | :--- |
| `maxlimit` | `dict[str, float]` | Hardcoded achievable coverage ceiling percentages: `tcas: 96.67`, `totinfo: 97.04`, `printtokens: 95.34`, `printtokens2: 99.50`, `replace: 95.02`, `schedule: 98.67`, `schedule2: 99.23` |
| `testset` | `dict[int, str]` | Integer keys spanning `1` through `No_of_tests`; values store per-test invocation parameters or input descriptors |
| `tot_statements` | `int` | Total executable statement count of subject program `pname` |
| `state_testset`, `branch_testset`, `sb_testset` | `list[tuple[int, str]]` (or extended with element-ID sets) | Per-test coverage records pairing covered statement count, covered branch count, or combined count with test case descriptor |
| `Ran_S`, `Ran_B`, `Ran_SB`, `Tot_S`, `Tot_B`, `Tot_SB`, `Add_S`, `Add_B`, `Add_SB` | `list[str]` | Ordered minimal test suites reaching `maxlimit[pname]` for each strategy and coverage criterion; serialized via `pickle.dump` |

### C Benchmark Core Data Models

```c
/* benchmarks/printtokens/stream.h & tokens.h & printtokens.c */
typedef int BOOLEAN;
typedef char *string;
typedef char CHARACTER;
typedef struct stream_type *character_stream;       /* fp, stream[], stream_ind = START */
typedef struct token_stream_type *token_stream;
typedef struct token_type *token;                   /* token_id, token_string */

/* benchmarks/printtokens2/stream.h & tokens.h */
typedef FILE *character_stream;
typedef FILE *token_stream;
typedef char *token;

/* benchmarks/replace/replace.c */
typedef char bool;
typedef char character;
typedef char string[MAXSTR];                        /* fixed-size pattern & line buffer */

/* benchmarks/schedule/schedule.c & benchmarks/schedule2/schedule2.c */
typedef struct _job Ele;                            /* doubly linked job record */
typedef struct list List;                           /* doubly linked queue with mem_count */
struct process { /* pid, priority, next link */ };  /* schedule2.c process block */
struct queue   { /* head, tail, length */ };        /* prio_queue[0..MAXPRIO] */
```

Key state invariants:
- **Directory-Program Coupling**: Both `main.py` and `Fault potential analysis of Testsuites/README.md` require the subject folder name and C source base name to be identical so `pname` maps directly into `maxlimit` and subject filenames.
- **Clean-Slate Directories**: `main.py` destructively removes and recreates `outputs` before parsing and `results` before serialization so stale runs cannot corrupt outputs.
- **Scheduler Bounds**: In `benchmarks/schedule2/schedule2.c`, priority queues span `0 <= prio <= MAXPRIO` and selection ratios span `0.0 <= ratio <= 1.0`, enforced before dereferencing `prio_queue[prio]`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, WebSocket, or RPC endpoints exist. All interfaces consist of internal Python module contracts, on-disk `pickle` files, C program command-line and standard-stream protocols, and Bash script conventions.

### Internal Python Module APIs

| Module Path | Function Signature | Input Parameters | Return Tuple |
| :--- | :--- | :--- | :--- |
| `old_ideas/testset_parse.py` | `parse(pname, location)` | Subject name `str`, directory prefix `str` | `(testset, tot_statements, No_of_tests)` |
| `old_ideas/gcov_parse.py` | `parse(testset, tot_statements)` | Test dictionary `testset`, statement count `int` | `(state_testset, branch_testset, sb_testset)` |
| `old_ideas/rand_pri.py` | `pri(tests, pname, location, maxlimit)` | Iterable `testset.values()`, `pname`, `location`, `maxlimit` dict | `(Ran_S, Ran_B, Ran_SB)` |
| `old_ideas/tot_pri.py` | `pri(state_testset, branch_testset, sb_testset, pname, location, maxlimit)` | Three coverage lists, `pname`, `location`, `maxlimit` dict | `(Tot_S, Tot_B, Tot_SB)` |
| `old_ideas/add_pri.py` | `pri(state_testset, branch_testset, sb_testset, pname, location, maxlimit)` | Three coverage lists, `pname`, `location`, `maxlimit` dict | `(Add_S, Add_B, Add_SB)` |

### Serialized Result Files (Inside `results` Directory)

| Filename | Strategy | Coverage Criterion | In-Memory Variable |
| :--- | :--- | :--- | :--- |
| `sran`, `bran`, `sbran` | Random (`rand_pri.pri`) | Statement, Branch, Statement + Branch | `Ran_S`, `Ran_B`, `Ran_SB` |
| `stot`, `btot`, `sbtot` | Total (`tot_pri.pri`) | Statement, Branch, Statement + Branch | `Tot_S`, `Tot_B`, `Tot_SB` |
| `sadd`, `badd`, `sbadd` | Additional (`add_pri.pri`) | Statement, Branch, Statement + Branch | `Add_S`, `Add_B`, `Add_SB` |

### C Subject CLI and Standard Stream Protocols

| Benchmark | CLI Arguments | Standard Input | Standard Output Format |
| :--- | :--- | :--- | :--- |
| `printtokens` (`benchmarks/printtokens/printtokens.c`) & `printtokens2` (`benchmarks/printtokens2/printtokens2.c`) | Optional single filename (`NULL` defaults to `stdin`) | Source token stream (e.g., `newtst148.tst`) | One token per line: `keyword,\t"lambda".\n`, `error,\t"<str>".\n`, `eof.\n`, plus identifiers, constants, and special symbols |
| `replace` (`benchmarks/replace/replace.c`) | Pattern string and replacement string | Text lines read via `getline` | Substituted text lines matching compiled pattern and `&` backreferences |
| `schedule` (`benchmarks/schedule/schedule.c`) & `schedule2` (`benchmarks/schedule2/schedule2.c`) | Three integer initial queue counts (e.g., `7 1 9`) | Command stream parsed by `get_command(command, prio, ratio)` (e.g., `inp.58`) | Sequence of completed process identifiers emitted by `finish_process`, `finish_all_processes`, `finish`, and `flush` |

### Bash Harness Protocol (`runall.sh` and `gettraces.sh`)

- `runall.sh` emits header `script type: R`, logs `>>>>>>>>running test K` for each 1-based test index `K`, executes the subject binary (`print_tokens.exe`, `print_tokens2.exe`, `schedule.exe`, `schedule2.exe`) with redirected input files, and writes standard output to numbered files `t1`, `t2`, ..., `tK` in the sibling `outputs` folder.
- `gettraces.sh` emits header `script type: T`, executes the Aristotle-instrumented executable (`*.c.inst.exe`), writes standard output to numbered files `tK` in the sibling `newoutputs` folder, and copies the generated trace file (`print_tokens.c.tr`, `print_tokens2.c.tr`, `schedule.c.tr`, `schedule2.c.tr`) from `$ARISTOTLE_DB_DIR` to 0-based trace files `0.tr`, `1.tr`, ..., `(K-1).tr` in the sibling `traces` folder.

## 7. Core Behaviors, Algorithms, and Control Flow

### Test Case Prioritization Strategies

Grounded in `benchmarks/tcas/README.md` and `old_ideas/main.py`, all three prioritization strategies produce separate suites for statement coverage, branch coverage (`Branch Executed`), and combined statement-and-branch coverage, terminating each suite once cumulative `gcov` coverage reaches `maxlimit[pname]` or all tests are consumed:

1. **Random Prioritization (`rand_pri.pri`)**: Randomly shuffles `testset.values()` and incrementally executes tests while accumulating `gcov` execution counters until the cumulative metric meets `maxlimit[pname]`.
2. **Total Coverage Prioritization (`tot_pri.pri`)**: Sorts test cases once in descending order of individual coverage count (`state_testset`, `branch_testset`, `sb_testset`) and selects the shortest prefix whose cumulative `gcov` coverage reaches `maxlimit[pname]`.
3. **Additional Coverage Prioritization (`add_pri.pri`)**: Iteratively selects the unselected test case that covers the greatest number of *not-yet-covered* statements, branches, or combined entities; subtracts the newly covered entities from every remaining test's coverage set; and repeats until all coverable entities are covered or `maxlimit[pname]` is met.

```python
def prioritize_additional(test_cov_map, target_pct, total_entities):
    # test_cov_map: dict[test_id, set[entity_id]] from gcov_parse
    selected, covered = [], set()
    remaining = {tid: set(ents) for tid, ents in test_cov_map.items()}
    while remaining:
        best_tid = max(remaining, key=lambda tid: len(remaining[tid]))
        gain = remaining.pop(best_tid)
        if not gain:
            break
        selected.append(best_tid)
        covered |= gain
        if total_entities > 0 and (100.0 * len(covered) / total_entities) >= target_pct:
            break
        for ents in remaining.values():
            ents.difference_update(gain)
    return selected
```

### Fault Potential Evaluation Flow

Per `Fault potential analysis of Testsuites/README.md`, `Fault potential analysis of Testsuites/gather.py` loads the nine pickled suites from `results`, invokes `Fault potential analysis of Testsuites/fault_analysis.py` to execute each suite against the base C program and each seeded-fault version (such as `benchmarks/replace/v1/replace.c` against `benchmarks/replace/replace.c`, or `benchmarks/tcas/safe/tcas.c` against `benchmarks/tcas/tcas.c`), and marks a fault as detected whenever any test case in the suite produces an output differing from the oracle version. `Fault potential analysis of Testsuites/consolidate.py` then scans sibling benchmark directories to compile cross-program summary metrics (`Sample Results and Screen shots/Finalresults.txt`).

### Core C Benchmark Algorithms

- **`printtokens` DFA Lexer (`benchmarks/printtokens/printtokens.c`)**: Opens character stream (`open_character_stream`) and token stream (`open_token_stream`), advances character-by-character (`get_char`, `is_end_of_character_stream`) through a finite-state transition function (`next_state`), dispatches numeric literals (`numeric_case`), validates token boundaries (`check_delimiter`), handles malformed tokens or EOF (`error_or_eof_case`), classifies accepting states (`keyword`, `special`, `constant`), and prints formatted tokens (`print_token`, `is_eof_token`). Keyword state IDs include `6` (`lambda`), `9` (`and`), `11` (`or`), and `13` (`if`).
- **`printtokens2` Procedural Lexer (`benchmarks/printtokens2/printtokens2.c`)**: Uses single-character lookahead (`get_char`, `unget_char`) and delimiter predicate `is_token_end(str_com_id, ch)` (`str_com_id == 1` stops at `"` or `\n`; `str_com_id == 2` stops at `\n`). `token_type(tok)` classifies tokens in strict precedence order: `is_keyword` → `is_spec_symbol` → `is_identifier` → `is_num_constant` → `is_str_constant` → `is_char_constant` → `is_comment` → `is_eof_token`, then formats output via `print_token` and `print_spec_symbol`.
- **`replace` Pattern Matcher (`benchmarks/replace/replace.c`)**: Compiles regex expressions via `getpat` → `makepat` (delegating escapes to `esc`, character classes `[...]` to `getccl` and `dodash`, Kleene closures to `stclose`, membership checks to `in_set_2` and `in_pat_set`, and safe appends to `addstr`). Compiles replacement templates via `getsub` → `makesub` (translating `&` to matched-span markers). `amatch(lin, offset, pat, j)` matches compiled pattern bytecode against input lines, performing greedy advance and backtracking on `CLOSURE` opcodes until `ENDSTR`.
- **`schedule` vs. `schedule2` Queue Selection**:
  - `benchmarks/schedule/schedule.c` manages doubly linked `List` queues (`new_list`, `free_ele`, `initialize`, `init_prio_queue`, `add_process`, `block_process`, `upgrade_process_prio`, `quantum_expire`, `finish_process`, `finish_all_processes`). `unblock_process(ratio)` selects the 1-based `n`th blocked element via `n = (int)(block_queue->mem_count * ratio + 1)`, retrieves it via `find_nth`, removes it with `del_ele`, and appends it to its target priority queue.
  - `benchmarks/schedule2/schedule2.c` manages `prio_queue` arrays (`enqueue`, `get_command`, `new_job`, `upgrade_prio`, `block`, `unblock`, `quantum_expire`, `finish`, `flush`). `get_process(prio, ratio, job)` computes 0-based `index = ratio * length`, clamping `index = length - 1` when `index >= length` (`ratio == 1.0`).

### Concurrency and IO Rules

All Python drivers, fault analyzers, and Bash harnesses run strictly sequentially in a single process. Coverage collection relies on resetting on-disk `gcov` runtime counters (`.gcda`) between individual test executions during `gcov_parse.parse` while preserving accumulated counters during incremental suite construction in `rand_pri.pri`, `tot_pri.pri`, and `add_pri.pri`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Parameter | Source | Default or Observed Values | Effect |
| :--- | :--- | :--- | :--- |
| `pname` | Derived from current working directory basename via `pwd` | Must match one of the 7 Siemens subjects | Selects C program target and indexes `maxlimit` |
| `location` | Hardcoded string in `main.py` | `""` (empty string; current working directory) | Optional path prefix forwarded to parser and prioritizer modules |
| `maxlimit` | Hardcoded dict in `main.py` | `tcas: 96.67`, `totinfo: 97.04`, `printtokens: 95.34`, `printtokens2: 99.50`, `replace: 95.02`, `schedule: 98.67`, `schedule2: 99.23` | Coverage percentage stop threshold for all three prioritization algorithms |
| `ARISTOTLE_DB_DIR` | Shell environment variable | Must be set externally before running `gettraces.sh` | Source folder for Aristotle `.tr` execution trace files |

### Error Taxonomy and Known Edge Cases

- **Python 2 to Python 3 Porting Defects in `main.py`**:
  1. `str(subprocess.check_output("pwd", shell=True)).split(b'/')` works in Python 2 (where `b'/'` is `str`) but raises `TypeError` in Python 3; reimplement using `os.path.basename(os.getcwd())`.
  2. `open(..., "w")` paired with `pickle.dump` succeeds in Python 2 but raises `TypeError` in Python 3; reimplement using binary mode `"wb"` (or UTF-8 JSON for language-agnostic persistence).
  3. `subprocess.check_output("cd", shell=True)` executes in a child shell with zero effect on the parent process and should be removed.
  4. `rm -r outputs` and `rm -r results` return non-zero status and write shell errors on first execution when directories do not exist; reimplement with `shutil.rmtree(..., ignore_errors=True)` and `os.makedirs(..., exist_ok=True)`.
- **Unmapped Benchmark Name**: Running `main.py` from a directory whose basename is absent from `maxlimit` triggers a `KeyError` during prioritization.
- **C Subject Boundary Behaviors**:
  - `benchmarks/printtokens/printtokens.c` (`open_character_stream`): prints `"The file %s doesn't exists\n"` to `stdout` and terminates with `exit(0)` rather than a non-zero exit code when a file cannot be opened.
  - `benchmarks/printtokens2/printtokens2.c` (`is_token_end`): evaluates `ch == '"' | ch == '\n'` using bitwise OR (`|`) instead of logical OR (`||`), which evaluates both sides unconditionally.
  - `benchmarks/schedule2/schedule2.c` (`get_process`): explicitly returns `BADPRIO` when `prio > MAXPRIO || prio < 0` and `BADRATIO` when `ratio < 0.0 || ratio > 1.0`, and clamps `ratio == 1.0` to `length - 1` to avoid out-of-bounds traversal.
  - `benchmarks/replace/replace.c`: enforces fixed buffer capacity `MAXSTR` inside `getline` and `addstr`.

### Packaging and Deployment

No build automation, installer, CI workflow, or container image is defined. Deployment consists of cloning the repository onto a POSIX host with GCC, `gcov`, Bash, and Python installed, placing the five core TCP modules alongside `main.py` in each benchmark folder, and running scripts directly from the filesystem.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
# 1. Compile a C benchmark with gcov coverage instrumentation (example: schedule2)
gcc -std=gnu89 -fprofile-arcs -ftest-coverage benchmarks/schedule2/schedule2.c -o schedule2

# 2. Run coverage-based TCP driver from inside the subject directory (legacy Python 2)
python2 main.py

# 3. Execute a generated Siemens batch runner from its scripts directory
bash runall.sh

# 4. Collect Aristotle execution traces (requires instrumented binary & env var)
ARISTOTLE_DB_DIR=/tmp/aristotle_db bash gettraces.sh

# 5. Evaluate fault-detection effectiveness (in subject dir) and consolidate (in parent dir)
python2 gather.py
python2 consolidate.py
```

### Ordered Reimplementation Steps

1. **Port or Build C Subjects**: Compile all seven Siemens C subjects (`benchmarks/printtokens/printtokens.c`, `benchmarks/printtokens2/printtokens2.c`, `benchmarks/replace/replace.c`, `benchmarks/schedule/schedule.c`, `benchmarks/schedule2/schedule2.c`, `benchmarks/tcas/tcas.c`, and `totinfo` using `benchmarks/totinfo/chisq.h` and `benchmarks/totinfo/gamma.h`) with `-fprofile-arcs -ftest-coverage`, preserving exact `stdout` formats and boundary semantics (`BADPRIO`, `BADRATIO`, `exit(0)` on missing file).
2. **Implement Test Universe Parser (`old_ideas/testset_parse.py`)**: Expose `parse(pname, location)` returning `(testset, tot_statements, No_of_tests)` with 1-based integer keys and executable statement count derived from `gcov`.
3. **Implement `gcov` Coverage Extractor (`old_ideas/gcov_parse.py`)**: Expose `parse(testset, tot_statements)` that removes `.gcda` counter files before each test, runs the subject binary, executes `gcov -b`, parses executed lines and `Branch Executed` metrics, and returns `(state_testset, branch_testset, sb_testset)`.
4. **Implement Prioritizers (`old_ideas/rand_pri.py`, `old_ideas/tot_pri.py`, `old_ideas/add_pri.py`)**: Implement Random, descending Total-coverage, and greedy Additional-coverage selection functions with cumulative `gcov` stopping checks against `maxlimit[pname]`.
5. **Implement Python 3 Driver (`old_ideas/main.py`)**: Replace shell `pwd`, `cd`, and `rm -r` calls with `os.path.basename(os.getcwd())`, `shutil.rmtree(..., ignore_errors=True)`, and `os.makedirs(..., exist_ok=True)`, and write all nine `pickle` files (`sran` through `sbadd`) in binary `"wb"` mode inside `results`.
6. **Implement Fault Analyzer & Consolidator**: Implement `Fault potential analysis of Testsuites/fault_analysis.py`, `Fault potential analysis of Testsuites/gather.py`, and `Fault potential analysis of Testsuites/consolidate.py` to replay each pickled suite across oracle and faulty C binaries, detect output mismatches, and write consolidated benchmark summaries matching `Sample Results and Screen shots/Finalresults.txt`.

### Grounded Source Provenance

- **Inspected Documentation & Entry Points (6 files)**: `Fault potential analysis of Testsuites/README.md`, `benchmarks/tcas/README.md`, `old_ideas/main.py`, `benchmarks/schedule/main.py`, `benchmarks/schedule2/main.py`, `benchmarks/totinfo/main.py`.
- **Inspected Core C & Bash Modules (17 files)**: `benchmarks/printtokens/printtokens.c`, `benchmarks/printtokens/stream.h`, `benchmarks/printtokens/tokens.h`, `benchmarks/printtokens2/printtokens2.c`, `benchmarks/printtokens2/stream.h`, `benchmarks/printtokens2/tokens.h`, `benchmarks/replace/replace.c`, `benchmarks/schedule/schedule.c`, `benchmarks/schedule2/schedule2.c`, `benchmarks/printtokens_2.0/printtokens/scripts/gettraces.sh`, `benchmarks/printtokens_2.0/printtokens/scripts/runall.sh`, `benchmarks/printtokens2_2.0/printtokens2/scripts/gettraces.sh`, `benchmarks/printtokens2_2.0/printtokens2/scripts/runall.sh`, `benchmarks/schedule_2.0/schedule/scripts/gettraces.sh`, `benchmarks/schedule_2.0/schedule/scripts/runall.sh`, `benchmarks/schedule2_2.0/schedule2/scripts/gettraces.sh`, `benchmarks/schedule2_2.0/schedule2/scripts/runall.sh`.
- **Catalogued Repository Files Cited**: `LICENSE`, `Fault potential analysis of Testsuites/consolidate.py`, `Fault potential analysis of Testsuites/fault_analysis.py`, `Fault potential analysis of Testsuites/gather.py`, `Testsuit Fault potential analysis/fault_analysis.py`, `Testsuit Fault potential analysis/gather.py`, `Sample Results and Screen shots/Finalresults.txt`, `benchmarks/printtokens_2.0/printtokens/source.alt/source.orig/print_tokens.c`, `benchmarks/printtokens2_2.0/printtokens2/source.alt/source.orig/print_tokens2.c`, `benchmarks/replace/v1/replace.c`, `benchmarks/schedule/input/gene1.c`, `benchmarks/schedule2/schedule2.h`, `benchmarks/tcas/tcas.c`, `benchmarks/tcas/safe/tcas.c`, `benchmarks/totinfo/chisq.h`, `benchmarks/totinfo/gamma.h`, `old_ideas/testset_parse.py`, `old_ideas/gcov_parse.py`, `old_ideas/rand_pri.py`, `old_ideas/tot_pri.py`, `old_ideas/add_pri.py`, `old_ideas/main_cso.py`, `old_ideas/main_initial.py`, `old_ideas/cso_initial.py`, `old_ideas/cso_tcp.py`, `old_ideas/cso_tcp copy.py`, `old_ideas/cso_claude.py`, `old_ideas/cso_claude copy 2.py`, `old_ideas/cso_ga_tcp.py`, `old_ideas/cso_ga_tcp_claude_okay_copy.py`, `old_ideas/cuckoo_search_tcp.py`, `old_ideas/cuckoo_search_tcp_copy.py`, `old_ideas/cuckoo_search_tcp_multi_tbs.py`, `old_ideas/cuckoo-search-tcp_copy.py`, `old_ideas/cuckoo-search-tcp_initial_claude.py`, `old_ideas/ga_test.py`, `old_ideas/ga_test_tcas.py`, `old_ideas/ga_test_tcp.py`, `old_ideas/ga_test_tcp_read_copy.py`, `old_ideas/gaTest223.py`, `old_ideas/fault_analysis.py`, `old_ideas/fault_analysis1.py`, `old_ideas/output_file.txt`, `old_ideas/output_file00.txt`, `old_ideas/output_file1.txt`, `old_ideas/output_file2.txt`, `old_ideas/output_filesuite.txt`.
- **Grounded Symbols Referenced**:
  - `benchmarks/printtokens/printtokens.c` & headers: `BOOLEAN`, `CHARACTER`, `open_character_stream`, `get_char`, `is_end_of_character_stream`, `open_token_stream`, `get_token`, `numeric_case`, `error_or_eof_case`, `check_delimiter`, `keyword`, `special`, `constant`, `next_state`, `is_eof_token`, `print_token`.
  - `benchmarks/printtokens2/printtokens2.c` & headers: `open_character_stream`, `get_char`, `unget_char`, `open_token_stream`, `get_token`, `is_token_end`, `token_type`, `print_token`, `is_eof_token`, `is_comment`, `is_keyword`, `is_char_constant`, `is_num_constant`, `is_str_constant`, `is_identifier`, `print_spec_symbol`, `is_spec_symbol`.
  - `benchmarks/replace/replace.c`: `character`, `getline`, `addstr`, `esc`, `dodash`, `getccl`, `stclose`, `in_set_2`, `in_pat_set`, `makepat`, `getpat`, `makesub`, `getsub`, `amatch`.
  - `benchmarks/schedule/schedule.c`: `Ele`, `List`, `new_list`, `free_ele`, `finish_process`, `finish_all_processes`, `upgrade_process_prio`, `unblock_process`, `quantum_expire`, `block_process`, `add_process`, `init_prio_queue`, `initialize`.
  - `benchmarks/schedule2/schedule2.c`: `process`, `enqueue`, `queue`, `queue.process`, `get_command`, `new_job`, `upgrade_prio`, `block`, `unblock`, `quantum_expire`, `finish`, `flush`, `get_process`.