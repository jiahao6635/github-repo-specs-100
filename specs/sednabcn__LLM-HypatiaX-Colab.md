# sednabcn/LLM-HypatiaX-Colab — Reimplementation Specification

- **Rank**: 66
- **Repository**: `sednabcn/LLM-HypatiaX-Colab`
- **URL**: https://github.com/sednabcn/LLM-HypatiaX-Colab
- **Commit / Snapshot**: `267da6c7d547488ae11d75954f67280d9b53d2e7` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`sednabcn/LLM-HypatiaX-Colab` is a Python-first AI formula discovery, natural-language-to-formula translation, and DeFi analytics platform packaged alongside multi-profile GitHub Actions workflow automation (`README.rst`, `backend/app.py`, `.github/scripts/workflow_runner.py`). Its primary goal is converting natural-language analytical queries into executable Tableau expressions and DeFi pool metrics using custom spaCy Named Entity Recognition (NER) pipelines, rule-based fallbacks, and LLM-driven formula generation.

**Core Capabilities**:
- **Unified Formula API (v2.1.0)**: HTTP service (`backend/app.py`) mapping single or batched natural-language descriptions into Tableau formulas (`vocab`, `neural`, and `hybrid` methods), evaluating built-in test queries, and hosting modular NER, DeFi, and agent route blueprints.
- **Multi-Domain Formula and DeFi Services**: Domain-aware mapping (`backend/services/hypatiax_service.py`) plus deterministic AMM liquidity-pool analytics (`backend/services/defi_calculator.py`).
- **Browser Workbench**: Lightweight JavaScript client (`frontend/js/main.js`) for status monitoring, interactive formula generation, and regression test inspection.
- **NER Asset Preparation and CI Automation**: Data combination, custom pattern generation, spaCy entity serialization (`hypatiax/scripts_/script_*.py`), and architecture-aware workflow orchestration with rules version archiving (`.github/scripts/workflow_*.py`).

**Scope and Non-Goals**:
- Targets single-node containerized, local, and Google Colab execution with automatic `demo_mode` fallback when trained spaCy models are absent.
- Excludes production authentication and distributed worker orchestration from active runtime code; those designs remain architectural documentation (`docs/REASONING_SYSTEM/production/authentication.md`, `docs/REASONING_SYSTEM/production-split/structure.md`).
- Note that root `README.md` currently holds a Python dependency vulnerability remediation guide rather than product documentation; canonical project metadata lives in `README.rst` and `backend/app.py`.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly Python (`pyproject.toml`, `setup.py`) targeting Python `3.12` as the stable baseline and `3.13` as the latest runtime, with compatibility manifests for `3.10` and `3.11` (`Dockerfile`, `requirements/requirements-py310.txt` through `requirements/requirements-py313.txt`). The browser client uses vanilla ES6 JavaScript (`frontend/package.json`, `frontend/js/main.js`). Container orchestration uses Docker Engine with Compose schema `3.8` (`Dockerfile`, `docker-compose.yml`).

| Layer | Core Packages and Versions | Source Manifests and Modules |
| :--- | :--- | :--- |
| Python Runtimes | Python 3.10, 3.11, 3.12 (default), 3.13 | `Dockerfile`, `.devcontainer/devcontainer.json`, `requirements-py312.txt`, `requirements-py313.txt` |
| Backend Web Stack | `flask`, `flask-cors`, `fastapi`, `uvicorn[standard]`, `pydantic` | `backend/app.py`, `backend/requirements.txt`, `Dockerfile` |
| NLP and ML Core | `spacy` (`en_core_web_sm`), `torch>=2.5.1`, `transformers>=4.55.4`, `nltk>=3.9.1`, `pandas` | `Dockerfile`, `.github/scripts/setup_spacy_model.py`, `hypatiax/scripts_/script_combined_data.py`, `requirements/requirements_models.txt` |
| Notebooks and Packaging | `notebook>=7.0.7`, `ipython`, `jupyter`, `setuptools`, `wheel`, `urllib3>=2.2.3` | `Dockerfile`, `setup.py`, `pyproject.toml`, `requirements.txt`, `requirements_hashed.txt` |
| Testing and QA | `pytest`, `pytest-cov`, `pytest-xdist`, `pytest-timeout`, `coverage[toml]`, `black` (`24.1.1`), `flake8`, `mypy`, `ruff` | `pytest.ini`, `.pre-commit-config.yaml`, `Dockerfile`, `.devcontainer/devcontainer.json`, `requirements/requirements-ci.txt` |
| Security Auditing | `pip-audit`, `safety`, `pre-commit-hooks` (`v4.5.0`) | `Dockerfile`, `.pip-audit-ignore.json`, `.pre-commit-config.yaml` |
| Frontend Runtime | Browser DOM APIs, Fetch client (`window.apiClient`), npm manifest | `frontend/package.json`, `frontend/js/main.js` |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a four-tier modular layout separating the web presentation client, the HTTP API and domain services, the `hypatiax` data and NER package, and CI workflow automation scripts. Architectural evolution and reasoning-system designs are captured in `architecture/architecture.md`, `architecture/architecture_flow_nov.md`, `architecture/architecture_last_flow.md`, `hypatiax/docs/architecture.md`, and the documentation under `docs/REASONING_SYSTEM/architecture/Hypatiax-Complete-Workflow-Diagram.md`.

| File Path | Layer | Primary Responsibility |
| :--- | :--- | :--- |
| `backend/app.py` | API Gateway | Flask server (Unified Formula API v2.1.0), service loading, `demo_mode` fallbacks, core HypatiaX routes, blueprint registration, error handlers |
| `backend/api/__init__.py` | API Package | Marks backend API namespace hosting modular `ner_bp`, `defi_bp`, and `agents_bp` blueprints |
| `backend/services/hypatiax_service.py` | Domain Service | Multi-domain (`auto`, DeFi, Tableau) description-to-formula mapper supporting spaCy models and rule fallbacks |
| `backend/services/hypatiax_service_bak.py` | Legacy Service | Earlier Tableau-only `HypatiaXService` retaining `batch_map`, `validate_formula`, `_calculate_rule_confidence`, and `_generate_mock_entities` |
| `backend/services/defi_calculator.py` | Domain Service | Pure static financial calculations for AMM impermanent loss, pool quality scores, and LP position analytics |
| `frontend/js/main.js` | Presentation | Browser UI controller binding API health indicator, formula submission form, batch test runner, navigation highlight, and toast alerts |
| `hypatiax/scripts_/script_combined_data.py` | Data Pipeline | Merges 2-column description and formula sheets into 3-column datasets with a `"Combined"` column |
| `hypatiax/scripts_/script_custom_patterns.py` | NER Pipeline | Generates custom pattern definitions (`"all"` or `"default"`) via `CustomPatterns` |
| `hypatiax/scripts_/script_custom_entities.py` | NER Pipeline | Extracts labeled entities from Excel datasets and exports spaCy training sets and JSON |
| `hypatiax/scripts_/script_custom_ner.py` | NER Pipeline | Builds custom spaCy EntityRuler components for `"desc"`, `"formulas"`, and `"both"` modes |
| `.github/scripts/workflow_runner.py` | CI Orchestrator | Hybrid architecture-detecting `WorkflowRunner` executing tests and scripts by profile with master JSON and text reporting |
| `.github/scripts/workflow_profiles_runner.py` | CI Orchestrator | Profile-selectable `WorkflowRunner` with `execution_profiles` and CLI module overrides |
| `.github/scripts/workflow_ner_runner.py` | CI Orchestrator | Original fixed-order NER module `WorkflowRunner` with GitHub Actions log grouping |
| `.github/scripts/workflow_version_integration.py` | CI Hooks | Lifecycle hooks (`WorkflowVersionIntegration`) integrating `RulesVersionManager` archiving into workflow runs |
| `.github/scripts/check_versions.py` | Env Utility | Audits installed `pkg_resources` distributions against requirement specifiers |
| `.github/scripts/env_manager.py` | Env Utility | Reports virtual environment state, interpreter paths, package locations, and `site-packages` disk footprints |
| `.github/scripts/setup_spacy_model.py` | Env Utility | Downloads and loads required spaCy language pipelines (`en_core_web_sm`) |
| `Dockerfile`, `docker-compose.yml` | Deployment | Seven-stage container image (`base`, `dependencies`, `development`, `testing`, `production`, `api`, `notebook`) and local compose service |
| `backend/.env.example`, `pytest.ini`, `.pre-commit-config.yaml`, `.pip-audit-ignore.json` | Config and QA | Service environment defaults, pytest coverage markers, formatting hooks, and vulnerability audit exceptions |
| `.devcontainer/devcontainer.json`, `.devcontainer/devcontainer-py311.json`, `.devcontainer/devcontainer-py312-colab.json`, `.devcontainer/devcontainer-py310-colab.json` | Dev Containers | VS Code devcontainer profiles forwarding ports `8888`, `5000`, and `8000` with Python, Pylance, Jupyter, and Ruff extensions |

## 4. Entry Points and Execution Flow

| Entry Point | Invocation Mode | Primary Symbol(s) | Downstream Dependencies |
| :--- | :--- | :--- | :--- |
| `backend/app.py` | HTTP WSGI server (Flask) | `index`, `health_check`, `hypatiax_map`, `hypatiax_test`, `hypatiax_batch` | `hypatiax.mappings.mapping`, `hypatiax.custom_ner.queries.tableau`, `services.ner_service`, `backend/services/defi_calculator.py`, `api.routes.*` |
| `Dockerfile` (`api` stage) | ASGI server (`uvicorn api.main:app`) | Container `CMD` on port `8000` | `fastapi`, `uvicorn[standard]`, `pydantic`, `hypatiax` package |
| `frontend/js/main.js` | Browser DOM startup | `checkAPIStatus`, `initializeFormulaForm`, `initializeTestButton`, `highlightCurrentPage` | Global `window.apiClient` targeting backend REST endpoints |
| `hypatiax/scripts_/script_combined_data.py` | Direct script (`__main__`) | `CombinedData.combined_process` | `hypatiax.utils.files.FilesManager`, `pandas`, `importlib.resources` |
| `hypatiax/scripts_/script_custom_patterns.py` | Direct script (`__main__`) | `patterns_gen` | `hypatiax.patterns.custom_patterns.CustomPatterns` |
| `hypatiax/scripts_/script_custom_entities.py` | Direct script (`__main__`) | `main`, `process_ner_data`, `get_ner_entity` | `hypatiax.custom_entities.ner_entity.Custom_ner_entities`, `hypatiax.utils.utils` |
| `hypatiax/scripts_/script_custom_ner.py` | Direct script (`__main__`) | `get_ner_component` | `hypatiax.custom_ner.custom_ruler.CustomNerComponent` |
| `.github/scripts/workflow_runner.py` | CLI runner (`argparse`) | `main`, `WorkflowRunner.run` | `subprocess`, target project module tests and scripts |
| `.github/scripts/workflow_profiles_runner.py` | CLI runner (`argparse`) | `main`, `WorkflowRunner.run` | `subprocess`, configured `execution_profiles` |
| `.github/scripts/check_versions.py` | CLI utility | `check_versions` | `pkg_resources`, `requirements.txt` |
| `.github/scripts/env_manager.py` | CLI utility | `main`, `get_venv_info`, `list_installed_packages` | `sys`, `site`, `os.scandir` |
| `.github/scripts/setup_spacy_model.py` | CLI utility | `main`, `install_spacy_model`, `verify_model` | `subprocess`, `spacy` |

**End-to-End Request and Pipeline Flows**:
1. **API Startup and Formula Mapping**: `backend/app.py` initializes Flask and `CORS`, attempts to import `hypatiax` Tableau NER components, `map_description_to_formula`, `NERService`, `DeFiCalculator`, and blueprints (`ner_bp`, `defi_bp`, `agents_bp`), setting availability flags (`HYPATIAX_LOADED`, `NER_SERVICE_LOADED`). On `POST` to `hypatiax_map`, the handler parses JSON (`description`, `method`), dispatches to the loaded HypatiaX pipeline (or `HypatiaXService.map_description_to_formula` in service-backed configurations), and falls back to `mock_ner_extraction` and `mock_formula_generation` when models are unavailable.
2. **Browser Interactive Flow**: On page load, `frontend/js/main.js` calls `checkAPIStatus()` via `window.apiClient.healthCheck()`, flags `demo` mode in `#demo-warning`, attaches submit handling in `initializeFormulaForm()` to render formulas via `displayFormulaResult(result, container)`, and binds `#test-hypatiax-btn` in `initializeTestButton()` to `window.apiClient.runTests()` and `displayTestResults(result, container)`.
3. **Offline NER Asset Build**: Developers run `script_combined_data.py` to generate paired description-formula sheets, `script_custom_patterns.py` to compile pattern rules, `script_custom_entities.py` to annotate training records and serialize spaCy datasets, and `script_custom_ner.py` to materialize EntityRuler pipelines.
4. **Automated CI Verification**: `.github/scripts/workflow_runner.py` detects repository architecture and profile, executes each module's discovered tests and scripts sequentially in isolated subprocesses, optionally invokes `WorkflowVersionIntegration` hooks to archive versioned rules on module success, and writes per-module text reports plus timestamped master JSON and text reports.

## 5. Core Data Models, Schemas, and State

### API Payloads and Service DTOs

```python
class EntitySpan(TypedDict):
    text: str
    label: str
    start: int
    end: int

class FormulaMapRequest(TypedDict, total=False):
    description: str           # Required non-empty natural-language query
    method: str                # Optional: "vocab" (default), "neural", "hybrid"
    domain: str                # Service-level optional: "auto", "defi", "tableau"

class FormulaMapResponse(TypedDict):
    success: bool
    entities: list[EntitySpan]
    formula: str
    confidence: float          # Normalized [0.0, 1.0]; defaults to 0.5 without entities
    method: str
    domain: str                # Populated by HypatiaXService

class BatchMapResponse(TypedDict):
    results: list[FormulaMapResponse]
    total: int
    successful: int            # Count where r.get("success", False) is True
```

### DeFi Position and Pool Quality Models

`DeFiCalculator` (`backend/services/defi_calculator.py`) operates on stateless numeric inputs and produces analytical dictionaries:
- **Quality Score Input**: `daily_volume_usd: float`, `fee_rate: float`, `position_value: float`, `pool_tvl: float`, `il_dollar: float`, `days_elapsed: int`.
- **Position Analytics Input**: `initial_token_a: float`, `initial_token_b: float`, `initial_price: float`, `current_price: float`, `days_elapsed: int`, `daily_volume: float`, `pool_tvl: float`, `fee_rate: float`.
- **Derived State**: `pool_share` (`position_value` divided by `pool_tvl`), `daily_fees` (`daily_volume_usd * fee_rate * pool_share`), `daily_il_rate` (`abs(il_dollar)` divided by `days_elapsed`), impermanent loss percentage, fee-to-IL ratio, and composite quality score.

### Tabular Dataset and Workflow State

```python
class ExecutionResult(TypedDict):
    file: str
    type: str                  # "test" or "script"
    status: str                # "passed", "failed", "timeout", "error"
    duration: float
    returncode: int
    stdout: str
    stderr: str

class ModuleReport(TypedDict):
    module: str
    path: str
    exists: bool
    summary: dict[str, int]    # Counts: total, passed, failed, skipped, errors
    tests: list[ExecutionResult]
    scripts: list[ExecutionResult]
```

**State Invariants and Persistence**:
- `CombinedData.combined_process` enforces a strict tabular invariant: when the loaded `pandas.DataFrame` has exactly 2 columns (`nrows, ncols`), it creates `"Combined"` as `col0 + " : " + col1` and asserts `data.shape == (nrows, ncols + 1)` before writing `<stem>_combined.<ext>` for `xls`, `xlsx`, or `csv`.
- `backend/app.py` holds process-level feature flags (`HYPATIAX_LOADED`, `NER_SERVICE_LOADED`) initialized once at import time; `HypatiaXService` stores `models_loaded: bool`, `nlp_desc`, `nlp_formula`, and lookup tables such as `PREPOSITIONS`.
- `WorkflowRunner` persists run artifacts into a `workflow_reports` directory created under `base_path`, writing `master_report_<YYYYMMDD_HHMMSS>.json` and `master_report_<YYYYMMDD_HHMMSS>.txt`.
- `WorkflowVersionIntegration` maintains `self.version_managers: Dict[Path, RulesVersionManager]` keyed by discovered rules directories.
- Persistent storage configuration defaults to a local SQLite database (`hypatiax.db` via `DATABASE_URL` in `backend/.env.example`) and in-memory caching (`CACHE_TYPE=simple`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP REST API (`backend/app.py` and `Dockerfile`)

| Method and Example Endpoint | Handler Symbol | Request Contract | Response Summary |
| :--- | :--- | :--- | :--- |
| `GET http://localhost:5000/` | `index` | None | Service metadata (`name: "Unified Formula API"`, `version: "2.1.0"`, `author: "HypatiaX Team"`, loaded service flags) |
| `GET http://localhost:5000/api/health` | `health_check` | None | `status: "online"`, `version: "2.1.0"`, epoch `timestamp`, per-service `loaded` and `status` (`"operational"` or `"demo_mode"`) |
| `POST http://localhost:5000/api/hypatiax/map` | `hypatiax_map` | JSON `{description, method?}` (`vocab`, `neural`, `hybrid`) | JSON `{success, entities, formula, confidence, method}` |
| `GET http://localhost:5000/api/hypatiax/test` | `hypatiax_test` | None | Predefined query suite `{test_results: [{description, formula, entities, status}], hypatiax_loaded, total_tests, successful}` |
| `POST http://localhost:5000/api/hypatiax/batch` | `hypatiax_batch` | JSON `{descriptions: [str, ...], method?}` | Batch mapping results with per-item `success` flags and aggregate counts |
| `GET http://localhost:8000/health` | Docker `api` health check | None | HTTP 200 liveness probe expected by `uvicorn api.main:app` in `Dockerfile` |

**Modular Flask Blueprints**: `backend/app.py` registers `ner_bp` (from `api.routes.ner_routes`), `defi_bp` (from `api.routes.defi_routes`), and `agents_bp` (from `api.routes.agents`) to expose dedicated NER extraction, DeFi calculator, and agent workflow endpoints alongside the root HypatiaX routes.

**HTTP Status and Error Codes**:
- `200 OK`: Successful metadata, health, single mapping, test run, or batch execution.
- `400 Bad Request` (`bad_request`): Malformed JSON body, missing `description` or `descriptions`, or invalid `method`.
- `404 Not Found` (`not_found`): Unregistered route path returning structured JSON error payload.
- `500 Internal Server Error` (`internal_error`): Unhandled runtime exception during NER loading, formula mapping, or blueprint execution.

### Browser Client Interface (`frontend/js/main.js`)

`frontend/js/main.js` communicates exclusively through `window.apiClient` (`healthCheck()`, `runTests()`, and formula mapping requests) and binds to fixed DOM IDs: `#api-status`, `#demo-warning`, `#formula-form`, `#description-input`, `#method-select`, `#quick-suggestion`, `#formula-result`, `#test-hypatiax-btn`, and `#test-results`. User-visible feedback uses `.toast` notifications positioned fixed top-right via `showToast(message, type = 'info')`.

### CLI Commands and Script Interfaces

| Script Path | Arguments and Options | Input and Output Protocol |
| :--- | :--- | :--- |
| `.github/scripts/workflow_runner.py` | `--base-path <dir>` (default `.`), `--profile <auto\|ner\|llm\|...>` , `--modules <m1 m2 ...>` | Executes tests and scripts in subprocesses; writes console logs, GitHub Actions `::group::` markers, and report files in `workflow_reports` |
| `.github/scripts/workflow_profiles_runner.py` | `--base-path <dir>` (default `.`), `--modules <m1 m2 ...>` | Runs selected profile or custom module sequence; outputs per-module text and master JSON reports |
| `.github/scripts/workflow_ner_runner.py` | None (uses `WorkflowRunner(base_path=".")`) | Runs fixed NER module sequence; outputs text and JSON master reports |
| `.github/scripts/check_versions.py` | Positional or default `requirements.txt` path | Prints 4-column table (`Package`, `Required`, `Installed`, `Status` with `✓ OK` or mismatch) |
| `.github/scripts/env_manager.py` | None | Prints venv detection, Python executable, `sys.prefix`, `site-packages` paths, and package sizes via `format_size` |
| `.github/scripts/setup_spacy_model.py` | None (iterates configured model list) | Invokes `python -m spacy download en_core_web_sm` and verifies via `spacy.load` |
| `hypatiax/scripts_/script_combined_data.py` | Instantiates `CombinedData("datasets", "queries", "tableau", "training")` | Reads Excel or CSV via `FilesManager`, writes `<stem>_combined.<ext>` |
| `hypatiax/scripts_/script_custom_patterns.py` | `patterns_gen(domain, sub_domain, query_type, option)` (`"all"` or `"default"`) | Generates pattern files via `CustomPatterns`; logs status to `INFO` or `ERROR` |
| `hypatiax/scripts_/script_custom_entities.py` | `main("queries", "tableau")` | Reads `formulas_nor_combined` Excel data; exports JSON and spaCy training files |
| `hypatiax/scripts_/script_custom_ner.py` | `get_ner_component(domain, sub_domain, type, python_version)` | Builds EntityRuler pipelines for `"desc"`, `"formulas"`, and `"both"` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Multi-Domain Description-to-Formula Mapping (`HypatiaXService`)

`HypatiaXService` in `backend/services/hypatiax_service.py` routes incoming queries between DeFi and Tableau pipelines, falling back cleanly from trained spaCy models to deterministic rule extraction. A reimplementation should unify `batch_map` and `validate_formula` from `backend/services/hypatiax_service_bak.py` onto the same class.

```python
def map_description_to_formula(self, description, method="vocab", domain="auto"):
    resolved_domain = self._detect_domain(description) if domain == "auto" else domain
    if resolved_domain == "defi":
        values = self._extract_values_from_description(description)
        return self._map_defi_formula(description, method)
    if self.models_loaded and self.nlp_desc is not None:
        return self._map_tableau_with_models(description, method)
    return self._map_tableau_with_rules(description, method)

def _extract_field_name(self, description):
    words = description.split()
    for i, word in enumerate(words):
        if word.lower() in self.PREPOSITIONS and i + 1 < len(words):
            field_words = [w for w in words[i + 1 :] if w.lower() not in STOP_WORDS]
            if field_words:
                return " ".join(field_words)
    return words[-1] if words else "Value"

def _calculate_confidence(self, entities, description):
    if not entities:
        return 0.5
    total_chars = len(description)
    entity_chars = sum(e["end"] - e["start"] for e in entities)
    return min(1.0, entity_chars / total_chars) if total_chars > 0 else 0.0
```

**Tableau Synthesis Rules**:
- In model mode (`_map_tableau_with_models`), `nlp_desc(description)` extracts entity spans; `_extract_operation_from_entities` selects the aggregation operator (e.g., `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`), `_extract_field_from_entities` resolves the target column (falling back to `_extract_field_name`), and `_generate_tableau_formula(operation, field_name)` emits bracketed Tableau syntax such as `SUM([Sales])`.
- In rule mode (`_map_tableau_with_rules`), keyword matching identifies the aggregation operator, `_extract_field_name` isolates tokens following prepositions (`self.PREPOSITIONS`), `_generate_mock_entities` synthesizes spans (from `backend/services/hypatiax_service_bak.py`), and `_calculate_rule_confidence` scores certainty.
- In `backend/app.py`, when `HYPATIAX_LOADED` is false, `mock_ner_extraction` and `mock_formula_generation` provide deterministic demo responses so frontend and health checks remain operational.

### 2. DeFi Liquidity-Pool Analytics (`DeFiCalculator`)

`DeFiCalculator` (`backend/services/defi_calculator.py`) computes constant-product AMM metrics deterministically with explicit zero-denominator guards:
- **Impermanent Loss (`calculate_il_percentage`)**: Given `initial_price > 0` and `current_price > 0`, let price ratio `r = current_price / initial_price`; constant-product IL percentage is `((2 * sqrt(r) / (1 + r)) - 1) * 100`.
- **Pool Quality Score (`calculate_quality_score`)**:
  - `pool_share = position_value / pool_tvl` if `pool_tvl > 0` else `0.0`
  - `daily_fees = daily_volume_usd * fee_rate * pool_share`
  - `daily_il_rate = abs(il_dollar) / days_elapsed` if `days_elapsed > 0` else `0.0`
  - Computes net daily return, fee-to-IL coverage ratio, and normalized quality classification dictionary.
- **Position Analytics (`calculate_position_analytics`)**: Combines `initial_token_a`, `initial_token_b`, `initial_price`, `current_price`, `days_elapsed`, `daily_volume`, `pool_tvl`, and `fee_rate` to compute HODL value, current AMM LP value, dollar IL, accrued fees, net PnL, and delegates to `calculate_il_percentage` and `calculate_quality_score`.

### 3. Profiled CI Workflow Orchestration (`WorkflowRunner` and `WorkflowVersionIntegration`)

`.github/scripts/workflow_runner.py` (evolving `.github/scripts/workflow_ner_runner.py` and `.github/scripts/workflow_profiles_runner.py`) automates sequential module execution and reporting across heterogeneous repository layouts:

```python
def run(self, modules=None):
    order = modules if modules else self.execution_profiles[self.profile]
    # Default "ner" profile order:
    # config -> datasets -> patterns -> custom_entities -> custom_ner -> ...
    if version_hooks:
        version_hooks.pre_workflow_hook()
    for module_name in order:
        module_path = self.base_path / module_name
        tests, scripts = self.find_executable_files(module_path)
        module_result = self.process_module(module_name)
        for filepath, ftype in [(t, "test") for t in tests] + [(s, "script") for s in scripts]:
            res = self.execute_file(filepath, ftype)  # subprocess with timing & capture
            self._update_summary(module_result["summary"], res)
        self.generate_text_report(module_result, self.report_dir / f"{module_name}.txt")
        if version_hooks:
            version_hooks.post_module_hook(module_name, module_result)
    self._generate_master_report()  # master_report_<ts>.json and .txt
    if version_hooks:
        version_hooks.post_workflow_hook(self.results)
```

- **Auto-Detection**: When `profile="auto"`, `_detect_architecture()` inspects directories under `base_path` and `_detect_profile()` selects the appropriate execution order (`ner`, `llm`, or hybrid).
- **Subprocess Isolation and CI Grouping**: Each discovered Python test or script runs in a child process (`subprocess`) with wall-clock timing, return code capture, and traceback handling. When running in GitHub Actions (`self.is_github_actions`), `process_module` emits `::group::Module: <name>` markers.
- **Rules Version Archiving**: `WorkflowVersionIntegration` locates rules directories via `_find_rules_directories()`, instantiates `RulesVersionManager` (from `hypatiax.custom_ner.queries.tableau.rules.version_manager`), and in `post_module_hook` archives updated rules snapshots strictly when the preceding module succeeded.

### 4. Frontend Rendering and Input Sanitization (`frontend/js/main.js`)

- `displayFormulaResult(result, container)` escapes `result.formula` via `escapeHtml` before injecting HTML, preventing XSS from echoed user descriptions, and formats confidence as `(result.confidence * 100).toFixed(0)%`.
- `displayTestResults(result, container)` partitions `result.test_results` by `t.status === 'pass'` and `t.status === 'fail'` and renders color-coded pass and fail totals alongside per-case output.
- All asynchronous actions (`initializeFormulaForm`, `initializeTestButton`) transition containers through loading (`showLoading`), success (`showToast(..., 'success')`), or error (`showError`, `showToast(..., 'error')`) states.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Key | Default Value | Source File | Purpose |
| :--- | :--- | :--- | :--- |
| `FLASK_ENV`, `DEBUG`, `LOG_LEVEL` | `development`, `True`, `INFO` | `backend/.env.example` | Flask runtime mode and logging verbosity |
| `SECRET_KEY` | Placeholder dev secret | `backend/.env.example` | Flask session and signing key (must override in production) |
| `CORS_ORIGINS` | `http://localhost:8000` | `backend/.env.example` | Allowed frontend origins for `flask_cors` |
| `HYPATIAX_ENABLED`, `NER_ENABLED`, `DEFI_ENABLED` | `True`, `True`, `True` | `backend/.env.example` | Feature flags toggling API subsystems |
| `RATELIMIT_ENABLED`, `CACHE_TYPE` | `False`, `simple` | `backend/.env.example` | Optional rate limiting and cache backend |
| `DATABASE_URL` | Local SQLite (`hypatiax.db`) | `backend/.env.example` | Persistence connection string |
| `HYPATIAX_ROOT`, `HYPATIAX_OUTPUT_DIR`, `HYPATIAX_ENV` | Workspace root, outputs dir, `docker` or `testing` or `production` | `Dockerfile`, `docker-compose.yml` | Runtime root, artifact output path, and stage selector |
| `PYTHON_VERSION` | `3.12` (supports `3.13`) | `Dockerfile`, `docker-compose.yml` | Docker build argument selecting base Python image |

### Error Handling Taxonomy and Known Defects

- **Graceful Model Fallback**: `backend/app.py` catches import or load failures for spaCy and `hypatiax` modules, flips `HYPATIAX_LOADED` to `False`, reports `demo_mode` in `health_check`, and serves synthetic entities and formulas via `mock_ner_extraction` and `mock_formula_generation`.
- **Input Validation and Safe Boundaries**: `patterns_gen` rejects any `option` outside `["all", "default"]` without raising; `get_ner_entity` catches Excel or NER exceptions, logs them, and returns `(None, None)`; `DeFiCalculator` prevents division-by-zero when `pool_tvl <= 0` or `days_elapsed <= 0`; `env_manager.py` silently ignores `PermissionError` and `FileNotFoundError` while traversing `site-packages`.
- **Observed Defects to Fix in Reimplementation**:
  1. `hypatiax/scripts_/script_custom_ner.py` passes an undefined identifier `doamin` instead of `domain` to `CustomNerComponent` (causes `NameError` at runtime).
  2. `backend/services/hypatiax_service.py` adds multi-domain DeFi and Tableau routing but omits `batch_map` and `validate_formula` present in `backend/services/hypatiax_service_bak.py`; consolidate both into one service class.
  3. `Dockerfile` configures its `api` stage for `uvicorn api.main:app` on port `8000`, whereas `backend/app.py` is a Flask application; standardize on one ASGI or WSGI entrypoint and port mapping.
  4. `.devcontainer/devcontainer-py310-colab.json` specifies Python `3.12` in its JSON body despite its filename; align version metadata with `3.10` if retaining Python 3.10 devcontainers.
  5. `.pre-commit-config.yaml` excludes eight legacy scripts (including `workflow_ner_runner.py`) from `black` formatting; clean syntax before enabling repo-wide formatting.
  6. `.pip-audit-ignore.json` suppresses advisory `PYSEC-2024-XXXXX` (documented as an `ecdsa 0.19.1` false positive); review during dependency upgrades.

### Deployment Architecture (`Dockerfile`, `docker-compose.yml`)

`Dockerfile` implements seven build stages: `base` (slim Python with `git`, `curl`, `wget`, `build-essential`, `libssl-dev`, `libffi-dev`), `dependencies` (installs `requirements-py312.txt` or `requirements.txt`), `development` (adds Jupyter, pytest, linters, `pip-audit`, `safety`), `testing` (adds `pytest-xdist`, `pytest-timeout`, runs coverage suite), `production` (editable install, non-root `hypatiax` user UID 1000, config import `HEALTHCHECK`, `python -m hypatiax`), `api` (adds FastAPI and Uvicorn, exposes `8000`, HTTP `HEALTHCHECK`), and `notebook` (Jupyter server on `8888`). `docker-compose.yml` defines `hypatiax-py312` mounting the workspace and a named pip cache volume while forwarding ports `8888` and `8000`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Setup, Run, and Verification Commands

```bash
# 1. Install dependencies (Python 3.12 default) and package
pip install --upgrade pip setuptools wheel
pip install -r requirements-py312.txt
pip install -e .
python .github/scripts/setup_spacy_model.py
python .github/scripts/check_versions.py

# 2. Run Flask Unified Formula API (copy backend/.env.example first)
python backend/app.py

# 3. Run automated test suite (configured by pytest.ini)
pytest -m "not slow"

# 4. Run multi-profile workflow automation and reporting
python .github/scripts/workflow_runner.py --profile auto

# 5. Build and run containerized targets
docker build --target production --build-arg PYTHON_VERSION=3.12 -t hypatiax:prod .
docker build --target testing --build-arg PYTHON_VERSION=3.12 -t hypatiax:test .
docker-compose up hypatiax-py312
```

`pytest.ini` configures `testpaths = tests`, discovers `test_*.py`, `Test*`, and `test_*`, enables HTML and terminal-missing coverage for `hypatiax`, registers markers (`slow`, `integration`, `benchmark`, `functional`, `unit`), and skips benchmark suites and build artifact folders.

### Ordered Reimplementation Steps

1. **Bootstrap Package and Environment Tooling**: Create `pyproject.toml`, `setup.py`, Python 3.12 requirements (`requirements-py312.txt`), `pytest.ini`, `.pre-commit-config.yaml`, and environment diagnostics (`.github/scripts/check_versions.py`, `.github/scripts/env_manager.py`, `.github/scripts/setup_spacy_model.py`).
2. **Implement Stateless Domain Services**: Build `DeFiCalculator` (`backend/services/defi_calculator.py`) with zero-division guards, then implement the unified `HypatiaXService` (`backend/services/hypatiax_service.py`) incorporating `batch_map` and `validate_formula` from `backend/services/hypatiax_service_bak.py`.
3. **Build Dataset and NER Preparation Scripts**: Implement `CombinedData` (`hypatiax/scripts_/script_combined_data.py`), `patterns_gen` (`hypatiax/scripts_/script_custom_patterns.py`), `get_ner_entity` and `process_ner_data` (`hypatiax/scripts_/script_custom_entities.py`), and `get_ner_component` (`hypatiax/scripts_/script_custom_ner.py`, correcting the `doamin` typo).
4. **Implement HTTP API and Blueprints**: Build `backend/app.py` with `CORS`, feature flags from `backend/.env.example`, `demo_mode` fallback functions (`mock_ner_extraction`, `mock_formula_generation`), the five core endpoints, JSON handlers for `400`, `404`, and `500`, and route blueprints (`ner_bp`, `defi_bp`, `agents_bp`).
5. **Implement Frontend Workbench**: Build `frontend/js/main.js` with `window.apiClient`, `escapeHtml`-safe formula rendering, demo warning banner, test runner table, and toast notifications.
6. **Add CI Workflow Runner and Containers**: Implement the unified `WorkflowRunner` (`.github/scripts/workflow_runner.py`), `WorkflowVersionIntegration` hooks (`.github/scripts/workflow_version_integration.py`), and the multi-stage `Dockerfile` and `docker-compose.yml`, aligning the `api` stage entrypoint with the chosen backend server.

### Grounded Source Provenance

- **Inspected Entry Points and Modules**: `backend/app.py`, `backend/api/__init__.py`, `backend/services/defi_calculator.py`, `backend/services/hypatiax_service.py`, `backend/services/hypatiax_service_bak.py`, `frontend/js/main.js`, `hypatiax/scripts_/script_combined_data.py`, `hypatiax/scripts_/script_custom_entities.py`, `hypatiax/scripts_/script_custom_ner.py`, `hypatiax/scripts_/script_custom_patterns.py`, `.github/scripts/check_versions.py`, `.github/scripts/env_manager.py`, `.github/scripts/setup_spacy_model.py`, `.github/scripts/workflow_ner_runner.py`, `.github/scripts/workflow_profiles_runner.py`, `.github/scripts/workflow_runner.py`, `.github/scripts/workflow_version_integration.py`.
- **Inspected Manifests, Configs, and Docs**: `Dockerfile`, `docker-compose.yml`, `pyproject.toml`, `setup.py`, `pytest.ini`, `backend/.env.example`, `backend/requirements.txt`, `backend/requirements_to_install.txt`, `frontend/package.json`, `requirements.txt`, `requirements-py312.txt`, `requirements-py313.txt`, `requirements_hashed.txt`, `requirements/requirements-ci.txt`, `requirements/requirements-py310.txt`, `requirements/requirements-py311.txt`, `requirements/requirements-py312.txt`, `requirements/requirements-py313.txt`, `requirements/requirements_models.txt`, `.pre-commit-config.yaml`, `.pip-audit-ignore.json`, `.devcontainer/devcontainer.json`, `.devcontainer/devcontainer-py311.json`, `.devcontainer/devcontainer-py312-colab.json`, `.devcontainer/devcontainer-py310-colab.json`, `README.md`, `README.rst`, `architecture/architecture.md`, `architecture/architecture_flow_nov.md`, `architecture/architecture_last_flow.md`, `hypatiax/docs/architecture.md`, `docs/REASONING_SYSTEM/architecture/Hypatiax-Complete-Workflow-Diagram.md`, `docs/REASONING_SYSTEM/production/authentication.md`, `docs/REASONING_SYSTEM/production-split/structure.md`.
- **Verified Symbols**: `index`, `health_check`, `hypatiax_map`, `hypatiax_test`, `hypatiax_batch`, `mock_ner_extraction`, `mock_formula_generation`, `not_found`, `internal_error`, `bad_request`, `HypatiaXService` (`__init__`, `map_description_to_formula`, `_detect_domain`, `_map_defi_formula`, `_map_tableau_formula`, `_map_tableau_with_models`, `_map_tableau_with_rules`, `_extract_values_from_description`, `_extract_operation_from_entities`, `_extract_field_from_entities`, `_extract_field_name`, `_generate_tableau_formula`, `_calculate_confidence`, `_map_with_models`, `_map_with_rules`, `_generate_formula`, `_calculate_rule_confidence`, `_generate_mock_entities`, `batch_map`, `validate_formula`), `DeFiCalculator` (`calculate_il_percentage`, `calculate_quality_score`, `calculate_position_analytics`), `checkAPIStatus`, `initializeFormulaForm`, `displayFormulaResult`, `initializeTestButton`, `displayTestResults`, `highlightCurrentPage`, `showToast`, `CombinedData` (`__init__`, `combined_process`), `get_ner_entity`, `process_ner_data`, `get_ner_component`, `patterns_gen`, `WorkflowRunner` (`__init__`, `_detect_architecture`, `_detect_profile`, `log`, `find_executable_files`, `execute_file`, `process_module`, `_update_summary`, `generate_text_report`, `_write_execution_detail`, `run`, `_generate_master_report`), `WorkflowVersionIntegration` (`__init__`, `_find_rules_directories`, `pre_workflow_hook`, `post_module_hook`, `post_workflow_hook`), `add_version_management_to_workflow_runner`, `check_versions`, `get_venv_info`, `get_package_location`, `format_size`, `get_directory_size`, `list_installed_packages`, `install_spacy_model`, `verify_model`, and `main`.