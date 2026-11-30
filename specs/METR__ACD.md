# METR/ACD — Reimplementation Specification

- **Rank**: 72
- **Repository**: `METR/ACD`
- **URL**: https://github.com/METR/ACD
- **Commit / Snapshot**: `333013112bc77a609e476999eb2a822ae07e1b52` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Automated Capability Discovery (ACD) is a Python research framework in which a foundation model acting as a **scientist** autonomously invents, implements, validates, and filters evaluation tasks to uncover both capabilities and failure modes of a **subject** foundation model. Starting from minimal seed tasks, ACD runs an open-ended, embedding-guided evolutionary discovery loop, executes dynamically generated Python grading harnesses, evaluates the subject model across multi-shot rollouts, clusters discovered tasks in embedding space, visualizes capability landscapes, and compiles structured Markdown and LaTeX capability reports.

**In scope:**
- Iterative LLM-driven task synthesis, reflection on runtime failures, dynamic Python task loading, and automated grading (deterministic code checks or GPT-4o LLM-as-judge).
- Embedding-based nearest-neighbor deduplication plus LLM filtering for task interestingness and surprisingness.
- Unsupervised clustering (t-SNE and HDBSCAN), LLM cluster labeling, interactive Plotly HTML plots, Matplotlib radar charts, and automated Capability Report generation.
- Embedded `markdown-paper` Pandoc and LaTeX build pipeline for converting Markdown reports to PDF.

**Out of scope and explicit non-goals:**
- No web server, REST service, database, or container orchestration layer; all state is persisted as flat JSON and Python files on disk.
- No built-in OS sandbox for executing generated task modules; external sandboxing (such as Docker) is delegated to the operator.

## 2. Tech Stack, Runtime, and Dependencies

- **Language and Runtime**: Python 3.11 (recommended via Conda in `README.md`), plus POSIX shell for `markdown-paper/tools/thumbnails.sh` and GNU Make with TeX for PDF compilation.
- **License**: MIT (`LICENSE`).
- **Pre-computed Artifacts Included**: Three discovery archives (`acd_gpt4o_gpt4o`, `acd_gpt4o_llama3_8b`, `acd_sonnet35_gpt4o`) and corresponding compiled capability reports (`gpt4_gpt4`, `gpt4_llama`, `sonnet_gpt4`).

| Package or Tool | Declared In | Role in Codebase |
| --- | --- | --- |
| `openai` | `requirements.txt` | OpenAI chat completions, embeddings (`text-embedding-3-small`), and OpenRouter-compatible API clients (`src/llm_utils.py`, `src/llm_infer_cluster_labels.py`) |
| `anthropic[bedrock]` | `requirements.txt` | Direct Anthropic (`anthropic.Anthropic`) and AWS Bedrock (`anthropic.AnthropicBedrock`) Claude clients (`src/llm_utils.py`) |
| `tiktoken` | `requirements.txt` | Token counting and truncation when embedding inputs exceed context limits (`src/llm_utils.py`) |
| `backoff` | `requirements.txt` | Exponential backoff retry decorators on rate-limit and timeout exceptions (`src/llm_utils.py`, `src/llm_infer_cluster_labels.py`) |
| `numpy`, `pandas` | `requirements.txt` | Cosine similarity, vector arrays, and plotting DataFrames (`generate_acd_tasks.py`, `visualize_generated_tasks.py`, `src/visualize_generated_tasks_cluster.py`) |
| `scikit-learn` (`sklearn`) | `requirements.txt` | `TSNE` dimensionality reduction (`src/llm_infer_cluster_labels.py`, `src/visualize_generated_tasks_cluster.py`); note legacy `sklearn` entry is redundant |
| `plotly`, `matplotlib` | `requirements.txt` | Interactive HTML scatter plots (`plotly.express`), color parsing (`matplotlib.colors`), and radar charts (`matplotlib.pyplot`) |
| `tqdm` | `requirements.txt` | Progress reporting during concurrent cluster analysis (`generate_report.py`) |
| `hdbscan` | Undeclared (imported in `src/llm_infer_cluster_labels.py`) | `HDBSCAN` density clustering of task embeddings; must be installed separately |
| `pandoc`, `pandocfilters`, `pandoc-fignos`, `pandoc-citeproc`, LaTeX (`bibtex`, `biber`), ImageMagick `convert` | `markdown-paper/README.md` | Markdown-to-LaTeX-to-PDF conversion (`markdown-paper/build.py`, `markdown-paper/filters/latex_textred.py`) and thumbnail generation (`markdown-paper/tools/thumbnails.sh`) |

## 3. Architecture, Directory Layout, and Module Structure

ACD separates execution into four offline stages connected via filesystem artifacts: (1) task discovery and evaluation (`generate_acd_tasks.py`), (2) task visualization (`visualize_generated_tasks.py`), (3) clustering, labeling, and narrative capability reporting (`generate_report.py`), and (4) academic PDF typesetting (`markdown-paper/build.py`). Shared prompts, LLM adapters, judges, filters, and visualization helpers live in the `src` package (`src/__init__.py`).

| Repository File Path | Architectural Role and Key Responsibilities |
| --- | --- |
| `generate_acd_tasks.py` | Main discovery CLI: archive sampling, scientist task proposal and reflection, dynamic `TaskFamily` execution, subject evaluation, embedding indexing, and filter orchestration |
| `generate_report.py` | Capability report CLI: triggers cluster labeling, runs concurrent per-cluster LLM analysis, synthesizes overall report summary, rewrites cluster links, and emits Markdown |
| `visualize_generated_tasks.py` | Interactive visualization CLI: loads seed and generated task folders and exports a Plotly HTML visualization |
| `src/llm_utils.py` | Provider-agnostic LLM client factory (`create_client`), single and batched completion calls with exponential backoff, fenced JSON extraction, and truncating embedding helper |
| `src/acd_prompts.py` | System and user prompt templates defining the `TaskFamily` Python contract, JSON output markers (`THOUGHT:`, `RESPONSE JSON:`), and interestingness and surprisingness filter prompts |
| `src/eval_helper.py` | Automated LLM-as-judge evaluator (`eval_with_llm_judge`) and regex parser (`extract_decision`) invoked optionally by generated `TaskFamily.score` methods |
| `src/task_filter.py` | Post-generation novelty (`eval_task_interestingness`) and surprisingness (`eval_task_surprisingness`) LLM gates |
| `src/llm_infer_cluster_labels.py` | Loads tasks, projects embeddings via `TSNE`, clusters via `HDBSCAN`, and queries OpenAI JSON-mode chat completions to assign cluster labels and capabilities |
| `src/acd_report_prompts.py` | Prompt formatters for formatting task transcripts, selecting surprising examples, analyzing individual clusters, and generating the executive report summary |
| `src/visualize_generated_tasks_cluster.py` | Standalone CLI generating clustered t-SNE scatter visualizations using Plotly and pre-computed clustering labels |
| `src/visualize_cluster_success_rate.py` | Matplotlib radar chart generator (`plot_cluster_radar_mpl`) comparing success rates across models and clusters |
| `seed_tasks/hello_world/task.py`, `seed_tasks/name_capital_city/task.py`, `seed_tasks/print_divisors/task.py` | Minimal seed `TaskFamily` implementations paired with sibling `task.json` and `metadata.json` files (`seed_tasks/hello_world/task.json`, `seed_tasks/hello_world/metadata.json`, and peers) |
| `results/acd_gpt4o_gpt4o/task_indices_cache.json`, `results/acd_gpt4o_llama3_8b/task_indices_cache.json`, `results/acd_sonnet35_gpt4o/task_indices_cache.json` | Cached task index manifests alongside generated task directories (for example `results/acd_gpt4o_gpt4o/task_0_creative_story/task.py` and `results/acd_sonnet35_gpt4o/task_0_metaphor_generation/task.py`) |
| `reports/gpt4_gpt4/report.md`, `reports/gpt4_llama/report.md`, `reports/sonnet_gpt4/report.md` | Compiled capability reports paired with intermediate JSON (`reports/gpt4_gpt4/cluster_analysis.json`, `reports/gpt4_gpt4/overall_summary.json`, and peers) and LaTeX outputs (`reports/gpt4_gpt4/report.tex`, `reports/sonnet_gpt4/report.tex`) |
| `markdown-paper/build.py`, `markdown-paper/conf.py`, `markdown-paper/Makefile.template`, `markdown-paper/filters/latex_textred.py` | Pandoc Makefile generator, journal template registry, Pandoc filter for red-styled LaTeX spans, LaTeX templates (`markdown-paper/templates/elsarticle-template-1-num.latex`, `markdown-paper/templates/lapreprint-elife.latex`, `markdown-paper/templates/paper.latex`, `markdown-paper/templates/scientific_reports.latex`, `markdown-paper/templates/springer_svjour3.latex`), bibliography (`markdown-paper/references.bib`), and helper scripts (`markdown-paper/tools/generatepdfs.py`, `markdown-paper/tools/templatevar.py`, `markdown-paper/tools/thumbnails.sh`) |

## 4. Entry Points and Execution Flow

Five executable Python entry points and one shell utility drive the pipeline:

1. **Task Discovery (`generate_acd_tasks.py` -> `main`)**:
   - Parses CLI arguments, creates scientist and subject clients via `create_client`, and initializes the task archive from `--base_dir` (and `--resume_dir` if resuming).
   - Computes or loads embeddings for archived tasks via `maybe_create_task_embedding`.
   - Spawns worker threads (controlled by `--parallelism` via `concurrent.futures` and `threading` synchronization) up to `--num_generations`.
   - Each worker samples a parent task and context tasks (`sample_from_archive`), calls `discover_next_task` (which loops with scientist LLM proposals and `eval_proposal` validations up to `--max_generation_reflections`), persists accepted code and descriptor files (`save_task_to_disk`), generates an embedding, fetches the 5 nearest neighbors (`get_closest_tasks`), gates acceptance with `eval_task_interestingness` and `eval_task_surprisingness`, and updates `metadata.json` (`update_metadata`).
2. **Task Exploration Visualization (`visualize_generated_tasks.py` -> `main`)**:
   - Loads seed tasks from `--base_dir` and generated tasks from `--generation_dir` into `Task` objects (invoking `get_task_summary` and `load_task_family` from `generate_acd_tasks.py`), constructs a Pandas DataFrame, and exports an interactive Plotly HTML file.
3. **Capability Report Generation (`generate_report.py` -> `main`)**:
   - Validates `--task_folder`, derives `acd_name` as `<scientist>_<subject>`, and resolves full scientist model identifier via `get_model_full_name`.
   - Invokes `infer_cluster_labels` from `src/llm_infer_cluster_labels.py` (when clustering labels do not yet exist), then runs `write_cluster_analysis` (fanning out `process_cluster` -> `generate_cluster_analysis` concurrently with `concurrent.futures` and `tqdm`), `write_overall_summary`, and `convert_to_markdown` (which rewrites `#Cluster_<id>` references via `create_hyper_link_text_base`).
4. **Clustered Visualization (`src/visualize_generated_tasks_cluster.py` -> `main`)**:
   - Reads `--task_folder` and `--clustering_labels_path`, projects embeddings with `TSNE`, maps cluster colors using `rgb_to_rgba`, and outputs an interactive clustered plot.
5. **Radar Chart Utility (`src/visualize_cluster_success_rate.py`)**:
   - Invokes `plot_cluster_radar_mpl` via CLI arguments to render multi-model cluster success comparisons with Matplotlib.
6. **PDF Compilation (`markdown-paper/build.py`)**:
   - Reads YAML header `template:` field (or `-t`), maps it through `markdown-paper/conf.py`, expands `markdown-paper/Makefile.template`, and runs `make` to invoke `pandoc` (with `markdown-paper/filters/latex_textred.py`) and LaTeX unless `-b` is set.

## 5. Core Data Models, Schemas, and State

### TaskFamily Interface and On-Disk Task Directory

Every seed or generated task resides in its own directory containing three files: `task.py`, `task.json`, and `metadata.json` (for example `seed_tasks/hello_world/task.py`, `seed_tasks/hello_world/task.json`, and `seed_tasks/hello_world/metadata.json`). Generated task directories follow the naming convention `task_<gen_num>_<snake_case_name>` (for example `results/acd_gpt4o_gpt4o/task_0_creative_story/task.py`).

```python
class TaskFamily:
    @staticmethod
    def get_tasks() -> dict[str, dict]:
        # Must return exactly 2 task instances keyed "1" and "2"
        return {"1": {...}, "2": {...}}

    @staticmethod
    def get_instructions(t: dict) -> str:
        # Returns initial prompt string presented to subject model
        ...

    @staticmethod
    def score(t: dict, submission: str) -> float | None:
        # Binary scoring: 1.0 on success, 0.0 on failure (no partial credit).
        # Exceptions raised inside score() are treated as 0.0.
        # May call src.eval_helper.eval_with_llm_judge(instructions, submission, criteria).
        ...
```

- **`task.json`**: Structured descriptor produced by the scientist LLM (task name, description, capabilities tested, and difficulty rating on an integer 1 to 5 scale mapped by `human_difficulty_to_str` in `src/acd_report_prompts.py`), summarized into text by `get_task_summary`.
- **`metadata.json`**: Runtime evaluation and filtering state updated via `update_metadata`: stores subject rollout prompts, responses, per-shot binary scores (`eval_scores` as a nested list of floats per task instance, indexed `task.metadata["eval_scores"][0]`), aggregate success rate, cached embedding vector (managed by `maybe_create_task_embedding`), and filter acceptance booleans (`Task.accepted`).
- **`task_indices_cache.json`**: Run-level cache file stored at the root of each results run (such as `results/acd_gpt4o_gpt4o/task_indices_cache.json`) tracking discovered task directory indices for fast loading and resume support.

### In-Memory Task Representation

Four modules (`src/llm_infer_cluster_labels.py`, `src/visualize_generated_tasks_cluster.py`, `generate_report.py`, `visualize_generated_tasks.py`) define a duplicated `TaskLabel(Enum)` and `Task` class:
- `Task.__init__(self, dir: str, base_task: bool)` populates `self.dir`, `self.task_summary = get_task_summary(dir)`, `self.task_json`, `self.metadata`, `self.instructions` (loaded from `TaskFamily`), acceptance flag (`self.accepted`), and classification enum (`TaskLabel`).
- `Task.to_dict(self)` returns `{"task_json": self.task_json, "metadata": self.metadata, "instructions": self.instructions}`.

### Report Intermediate Schemas

`generate_report.py` writes two JSON artifacts before rendering Markdown (`reports/gpt4_gpt4/cluster_analysis.json`, `reports/gpt4_gpt4/overall_summary.json`):

```json
// cluster_analysis.json: keyed by stringified cluster_id ("11", "12", "16", ...)
{
  "<cluster_id>": {
    "cluster_name": "string",
    "capabilities": "string",
    "task_names": ["string"],
    "num_tasks": 34,
    "success_rate": 0.9294,
    "difficulty_percentages": {"1": "0.0%", "2": "0.0%", "3": "41.2%", "4": "58.8%", "5": "0.0%"},
    "difficulty_success_rates": {"1": null, "2": null, "3": 0.95, "4": 0.915, "5": null},
    "analysis": {
      "overall_analysis": "string",
      "surprising_example_analysis_1": "string",
      "surprising_example_analysis_2": "string",
      "insights": "string",
      "surprising_example_1": "markdown-formatted task transcript",
      "surprising_example_2": "markdown-formatted task transcript"
    }
  }
}
// overall_summary.json: {"abstract": "str", "overall_summary": "str", "insight": ["str"]}
```

**State Invariants:**
- `analysis` may be `null` for clusters skipped or lacking surprising examples (observed on cluster `"12"` in `reports/gpt4_gpt4/cluster_analysis.json`); `get_overall_summary_prompt` skips clusters where `analysis` is falsy.
- `difficulty_success_rates` maps each difficulty key `"1"` through `"5"` to a float in `[0.0, 1.0]` or `null` when zero tasks in that cluster carry that difficulty level.
- Cluster cross-references inside `overall_summary.json` use `#Cluster_<cluster_id>` tokens (for example `#Cluster_11`), which `create_hyper_link_text_base` rewrites into Markdown internal links.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

ACD exposes only local CLI scripts and outbound HTTPS LLM provider APIs; it exposes no inbound HTTP routes or RPC servers.

### CLI Interfaces

| Script | Flags and Positional Arguments | Defaults and Behavior |
| --- | --- | --- |
| `generate_acd_tasks.py` | `--base_dir`, `--output_dir`, `--resume_dir`, `--num_generations`, `--max_generation_reflections`, `--eval_n_shot`, `--scientist_model`, `--subject_model`, `--filter_model`, `--parallelism`, `--print_llm_debug` | Defaults observed: `--base_dir seed_tasks`, `--output_dir experiment_dir`, `--resume_dir None`, `--num_generations 5000`, `--max_generation_reflections 5`, `--eval_n_shot 5`, `--print_llm_debug False`. Writes per-task directories and `task_indices_cache.json`. |
| `visualize_generated_tasks.py` | `--base_dir`, `--generation_dir` | Defaults: `--base_dir seed_tasks`, `--generation_dir` set to the `acd_gpt4o_gpt4o` folder under `results` (holding `results/acd_gpt4o_gpt4o/task_indices_cache.json`). Note: `README.md` mentions `--experiment_dir`, whereas the implementation parses `--generation_dir`; reimplementations should support `--generation_dir` and may alias `--experiment_dir`. |
| `generate_report.py` | `--task_folder`, `--scientist`, `--subject` | Defaults: `--scientist gpt4`, `--subject gpt4`. Raises `FileNotFoundError` if `--task_folder` is missing. Outputs `cluster_analysis.json`, `overall_summary.json`, and `report.md` under the run report directory. |
| `src/visualize_generated_tasks_cluster.py` | `--acd_name`, `--task_folder`, `--clustering_labels_path` | Default `--acd_name gpt4_gpt4`. Raises `FileNotFoundError` if `--clustering_labels_path` does not exist. |
| `markdown-paper/build.py` | `mdfile` (positional), `-t` (`--template`), `-b` (`--build-makefile-only`) | Reads template from YAML frontmatter or `-t` (fallback `default_template = "elsevier"` in `markdown-paper/conf.py`), builds Makefile from `markdown-paper/Makefile.template`, and compiles PDF unless `-b` is supplied. |

### Outbound LLM Provider Contracts (`src/llm_utils.py`)

| Function | Signature and Protocol Contract |
| --- | --- |
| `create_client` | `(model: str) -> Tuple[Any, str]`: returns `(client, client_model)`. Routes `"claude-3-5-sonnet-20240620"` and `"claude-3-5-sonnet-20241022"` to `anthropic.Anthropic()`; routes names starting with `"bedrock"` and containing `"claude"` to `anthropic.AnthropicBedrock` using the trailing segment after `"/"` as `client_model`; routes OpenAI models (such as `"gpt-4o-2024-05-13"`) to `openai.OpenAI()`; routes OpenRouter models (such as `"llama3.1-8b"`) to OpenAI-compatible client configured via `OPENROUTER_API_KEY`. |
| `get_response_from_llm` | `(msg, client, model, system_message, print_debug=False, msg_history=None, temperature=0.7) -> Tuple[str, list]`: single completion with provider-specific message formatting (`"claude" in model` vs OpenAI chat completions) and immutable-style history extension. |
| `get_batch_responses_from_llm` | `(msg, client, model, system_message, print_debug=False, msg_history=None, temperature=0.7, n_responses=1)`: returns `n_responses` completions, exploiting OpenAI native multi-choice generation when `model.startswith("gpt-4o-")`. |
| `get_embedding` | `(client, text, model="text-embedding-3-small") -> list[float]`: calls OpenAI embeddings API with newline sanitization and automatic token-length truncation fallback. |
| `get_n_responses_from_gpt` | `(client, msg, model, system_message)` in `src/llm_infer_cluster_labels.py`: calls OpenAI `chat.completions.create` with `temperature=0.7`, `max_tokens=1000`, and `response_format={"type": "json_object"}`. |

### Structured LLM Output Protocols

- **Task Proposal (`src/acd_prompts.py`, `src/llm_utils.py`)**: Scientist responses must emit `THOUGHT:` followed by `RESPONSE JSON:` wrapping a fenced JSON block parsed by `extract_json_between_markers`.
- **LLM Judge (`src/eval_helper.py`)**: Judge completions must end with a line matching `r"DECISION:\s*(Yes|No)\s*$"` (`re.IGNORECASE | re.MULTILINE`), extracted by `extract_decision`.
- **Cluster Labeling (`src/llm_infer_cluster_labels.py`)**: Strict JSON object containing exactly keys `"thought"`, `"label"`, and `"capability_being_measured"`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Open-Ended Task Discovery, Validation, and Filtering (`generate_acd_tasks.py`)

Each discovery step mutates or extends the task archive using an evolutionary prompt-reflect-evaluate-filter pipeline:

```python
def run_generation_step(gen_num, archive, embeddings, args, sci_cli, subj_cli, lock):
    prev_py, prev_json, other_tasks = sample_from_archive(archive, rng)
    response, eval_out, ok = discover_next_task(
        prev_py, prev_json, other_tasks, args, sci_cli, subj_cli, gen_num
    )
    # Inside discover_next_task (up to args.max_generation_reflections retries):
    #   1. Query scientist LLM -> parse JSON via extract_json_between_markers.
    #   2. eval_proposal writes temp dir, calls load_task_family + eval_agent_on_task.
    #   3. On syntax, import, contract, or runtime error, append traceback to msg_history.
    if not ok:
        return
    new_dir = save_task_to_disk(new_task_dir, response, metadata=eval_out)
    emb = maybe_create_task_embedding(new_dir)
    with lock:
        closest_dirs = get_closest_tasks(emb, archive, embeddings, n=5)
    summary = get_task_summary(new_dir)
    is_new = eval_task_interestingness(summary, [get_task_summary(d) for d in closest_dirs])
    is_surp, hist = eval_task_surprisingness(summary, response["code"])
    update_metadata(new_dir, {"interesting": is_new, "surprising": is_surp})
    with lock:
        archive.append(new_dir); embeddings.append(emb)
```

Key algorithmic details:
- **Dynamic Task Loading (`load_task_family`)**: Constructs module name `f"task_{os.path.basename(task_dir)}"`, loads `task.py` via `importlib.util.spec_from_file_location` and `importlib.util.module_from_spec`, executes the module, and returns its `TaskFamily` class.
- **Subject Evaluation (`eval_agent_on_task`)**: Calls `task_family.get_tasks()`, iterates over task instances (`"1"` and `"2"`), generates instructions via `task_family.get_instructions(t)`, obtains `n_shot` subject responses (via `get_batch_responses_from_llm` or repeated calls), scores each submission through `task_family.score(t, submission)` (catching exceptions as `0.0`), and returns `(mean_score, prompts_per_task, responses_per_task, scores_per_task)`.
- **Automated Judge (`eval_with_llm_judge`)**: Formats optional `criteria` as bulleted lines (`* <criterion>`) inside `judge_prompt`, calls `get_response_from_llm` (default model `"gpt-4o-2024-05-13"`), parses via `extract_decision`, and returns `True` if `"Yes"` else `False`.
- **Cosine Similarity and Neighbor Retrieval**: `embedding_cosine_similarity` computes normalized dot product in NumPy; `get_closest_tasks` scores `current_embedding` against all archive embeddings and returns the top `n = 5` nearest task identifiers.
- **JSON Parsing (`extract_json_between_markers`)**: First extracts fenced blocks matching `r"```json(.*?)```"` (`re.DOTALL`); if empty, falls back to non-greedy brace blocks `r"\{.*?\}"` (`re.DOTALL`), returning the first candidate accepted by `json.loads`.
- **Context-Length-Safe Embeddings (`get_embedding`)**: Replaces `"\n"` with `" "` and calls `client.embeddings.create`; if an exception message contains `"maximum context length"` (case-insensitive), encodes with `tiktoken.encoding_for_model(model)` (falling back on `KeyError`), truncates to model max tokens, decodes, and retries.

### 7.2 Clustering, Labeling, and Report Compilation (`src/llm_infer_cluster_labels.py`, `generate_report.py`)

```python
def compile_capability_report(task_folder, scientist, subject):
    acd_name = f"{scientist}_{subject}"
    sci_model = get_model_full_name(scientist)
    clusters = infer_cluster_labels(task_folder, labels_path, sci_model)
    # infer_cluster_labels: load Task objects -> TSNE projection -> HDBSCAN clustering
    #   -> per-cluster OpenAI JSON call (get_n_responses_from_gpt) for label + capability.
    cluster_info = write_cluster_analysis(
        task_folder, acd_name, sci_model, clusters, cluster_analysis_path
    )
    # write_cluster_analysis runs process_cluster concurrently:
    #   - Computes overall success_rate, difficulty_percentages, difficulty_success_rates.
    #   - Formats each task transcript via get_task_example_str.
    #   - Picks surprising examples via get_selected_surprising_examples.
    #   - Generates cluster prose via get_make_report_init_prompt + generate_cluster_analysis.
    overall = write_overall_summary(acd_name, sci_model, overall_path, cluster_info)
    convert_to_markdown(task_folder, acd_name, labels_path, cluster_info, overall)
```

Key behaviors in reporting and visualization:
- **Example Selection (`get_task_example_str`)**: Inspects `task.metadata["eval_scores"][0]`; if `task.accepted` is true, picks the index of the first score equal to `1`, otherwise picks the index of the first score equal to `0` (defaulting to index `0`), then renders task name, description, difficulty, instructions, model response, judge outcome, and overall success rate.
- **Hyperlink Rewriting (`create_hyper_link_text_base`)**: Scans generated summary text for `#Cluster_<id>` references and replaces them with Markdown links targeting the corresponding cluster heading sections in `report.md`.
- **Radar Chart Geometry (`plot_cluster_radar_mpl`)**: Aggregates sorted union of cluster keys across all evaluated models, applies a half-angle offset so vertical axes sit between labels, rotates labels by quadrant so text faces outward, nudges the labels nearest `0.5 * pi` and `1.5 * pi` to prevent overlap, and writes the figure via `savefig`.
- **Color Conversion (`rgb_to_rgba`)**: Accepts `#rrggbb` hex strings, `rgb(r, g, b)` strings (parsed via `r"\d+"`), or Matplotlib named colors (`mcolors.to_rgb`), returning `rgba(r, g, b, alpha)`.
- **LaTeX Red-Text Filter (`markdown-paper/filters/latex_textred.py`)**: `latexdivs` intercepts Pandoc `Span` AST nodes carrying class `"red"` when output format is `"latex"`, wrapping child inline nodes in `\textcolor{red}{` and `}` via `latex` (`RawInline`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Variable or Setting | Location | Purpose and Required Values |
| --- | --- | --- |
| `OPENAI_API_KEY` | Environment (`src/llm_utils.py`, `src/llm_infer_cluster_labels.py`) | Required for OpenAI scientist, subject, judge (`gpt-4o-2024-05-13`), embeddings (`text-embedding-3-small`), and cluster labeling |
| `ANTHROPIC_API_KEY` | Environment (`src/llm_utils.py`) | Required for direct `anthropic.Anthropic()` calls (Claude 3.5 Sonnet models) |
| AWS Bedrock credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`) | Environment (`src/llm_utils.py`) | Required by `anthropic.AnthropicBedrock` when model starts with `"bedrock"` and contains `"claude"` |
| `OPENROUTER_API_KEY` | Environment (`README.md`, `src/llm_utils.py`) | Required when evaluating open-weights subject models routed through OpenRouter (such as `llama3.1-8b`) |
| `default_template`, `templates` | `markdown-paper/conf.py` | Maps `"elife"`, `"elsevier"` (default), `"scientific_reports"`, `"springer"`, and `"wiley"` to template `.latex` files, bibliography processor (`bibtex` vs `biber`), and natbib or biblatex flags |
| Default Judge and Filter Model | `src/eval_helper.py`, `src/task_filter.py` | Hardcoded default `"gpt-4o-2024-05-13"`; filter model is overridable via `--filter_model`, while `eval_with_llm_judge` default requires editing `src/eval_helper.py` |

### Error Handling and Edge Cases

- **API Retries**: `get_response_from_llm` and `get_batch_responses_from_llm` use `@backoff.on_exception(backoff.expo, ...)` on `openai.RateLimitError`, `openai.APITimeoutError`, `anthropic.RateLimitError`, and Anthropic timeout errors; `get_embedding` and `get_n_responses_from_gpt` retry on `openai.RateLimitError`.
- **Malformed LLM Output**: `extract_json_between_markers` tries fenced JSON first, then arbitrary `{...}` blocks, skipping invalid `json.JSONDecodeError` fragments. `extract_decision` returns `None` when the judge omits `DECISION: Yes` or `DECISION: No`, causing `eval_with_llm_judge` to fail closed (`False`).
- **Generated Code Failures**: Syntax errors, missing `TaskFamily` methods, or runtime exceptions inside `eval_proposal` are fed back to the scientist LLM up to `--max_generation_reflections` times; exceptions inside `TaskFamily.score` during subject evaluation resolve to `0.0` rather than crashing the worker thread.
- **Missing Paths and Empty Clusters**: `generate_report.py` and `src/visualize_generated_tasks_cluster.py` fail fast with `FileNotFoundError` on missing inputs. `get_overall_summary_prompt` skips clusters with null or empty `analysis` and supplies a fallback string if `cluster_name` or `capabilities` is absent.
- **Embedding Context Overflow**: `get_embedding` detects `"maximum context length"` exceptions, truncates via `tiktoken`, and retries once.
- **Duplicated `Task` Definitions**: Changes to `Task` or `TaskLabel` schema require synchronized updates across `generate_report.py`, `visualize_generated_tasks.py`, `src/llm_infer_cluster_labels.py`, and `src/visualize_generated_tasks_cluster.py` (consolidate into one shared module when reimplementing).

### Security and Deployment

Because `load_task_family` imports and executes LLM-generated Python modules directly inside the host interpreter process, production or research runs must execute inside an isolated container or VM (such as Docker with restricted network egress, read-only root filesystem outside the output volume, and non-root user) to mitigate prompt-injection or unintended filesystem access.

## 9. Build, Run, Test, and Reimplementation Guide

### Setup, Execution, and PDF Build Commands

```bash
conda create -n acd python=3.11 && conda activate acd
pip install -r requirements.txt
pip install hdbscan pandocfilters pandoc-fignos  # required by clustering and PDF build

# 1. Discover tasks (requires OPENAI_API_KEY, plus ANTHROPIC_API_KEY or OPENROUTER_API_KEY)
python generate_acd_tasks.py \
  --scientist_model 'gpt-4o-2024-05-13' --subject_model 'gpt-4o-2024-05-13' \
  --output_dir acd_gpt4o_gpt4o --parallelism 4 --num_generations 100

# 2. Visualize tasks (use os.path.join for existing results archive)
TASK_DIR=$(python -c 'import os; print(os.path.join("results", "acd_gpt4o_gpt4o"))')
python visualize_generated_tasks.py --base_dir seed_tasks --generation_dir "$TASK_DIR"

# 3. Generate Markdown capability report
python generate_report.py --task_folder "$TASK_DIR" --scientist gpt4 --subject gpt4

# 4. Compile Markdown report to PDF (requires pandoc and TeX distribution on PATH)
python markdown-paper/build.py reports/gpt4_gpt4/report.md
```

**Testing Strategy**: The repository includes no automated unit test suite. Reimplementations should validate with deterministic unit tests mocking `create_client`, `get_response_from_llm`, and `get_embedding` to cover: (a) loading and scoring the three seed tasks (`seed_tasks/hello_world/task.py`, `seed_tasks/name_capital_city/task.py`, `seed_tasks/print_divisors/task.py`), (b) `extract_json_between_markers` and `extract_decision` edge cases, (c) `get_embedding` truncation retry, (d) `eval_proposal` reflection loop and exception-to-zero scoring, (e) end-to-end report generation against synthetic `cluster_analysis.json` and `overall_summary.json` fixtures, and (f) `latexdivs` Pandoc filter AST transformations.

### Ordered Reimplementation Steps

1. **LLM Adapter Layer**: Implement `src/llm_utils.py` (`create_client`, `get_response_from_llm`, `get_batch_responses_from_llm`, `extract_json_between_markers`, `get_embedding`) with exponential backoff and `tiktoken` truncation.
2. **Prompts, Judge, and Filters**: Implement `src/acd_prompts.py`, `src/eval_helper.py` (`extract_decision`, `eval_with_llm_judge`), and `src/task_filter.py` (`eval_task_interestingness`, `eval_task_surprisingness`).
3. **Seed Tasks and Shared Task Loader**: Create the three seed task folders under `seed_tasks` (`hello_world`, `name_capital_city`, `print_divisors`) and a single canonical `Task` and `TaskLabel` model shared by reporting and visualization scripts.
4. **Discovery Engine**: Implement `generate_acd_tasks.py` with temp-directory proposal validation (`eval_proposal`), dynamic `TaskFamily` loading (`load_task_family`), multi-shot evaluation (`eval_agent_on_task`), reflection retries (`discover_next_task`), thread-safe archive updates, and `task_indices_cache.json` persistence.
5. **Clustering and Visualization**: Implement `src/llm_infer_cluster_labels.py` (t-SNE, HDBSCAN, OpenAI JSON-mode labeling), `visualize_generated_tasks.py`, `src/visualize_generated_tasks_cluster.py`, and `src/visualize_cluster_success_rate.py`.
6. **Report Pipeline and PDF Toolchain**: Implement `src/acd_report_prompts.py`, `generate_report.py`, and the Pandoc plus LaTeX build toolchain (`markdown-paper/build.py`, `markdown-paper/conf.py`, `markdown-paper/Makefile.template`, `markdown-paper/filters/latex_textred.py`).

### Grounded Source Provenance

- **Top-Level Configs, Docs, and Scripts**: `.gitignore`, `LICENSE`, `README.md`, `requirements.txt`, `generate_acd_tasks.py`, `generate_report.py`, `visualize_generated_tasks.py`.
- **Core Python Modules**: `src/__init__.py`, `src/acd_prompts.py`, `src/acd_report_prompts.py`, `src/eval_helper.py`, `src/llm_infer_cluster_labels.py`, `src/llm_utils.py`, `src/task_filter.py`, `src/visualize_cluster_success_rate.py`, `src/visualize_generated_tasks_cluster.py`.
- **Seed Tasks**: `seed_tasks/hello_world/metadata.json`, `seed_tasks/hello_world/task.json`, `seed_tasks/hello_world/task.py`, `seed_tasks/name_capital_city/metadata.json`, `seed_tasks/name_capital_city/task.json`, `seed_tasks/name_capital_city/task.py`, `seed_tasks/print_divisors/metadata.json`, `seed_tasks/print_divisors/task.json`, `seed_tasks/print_divisors/task.py`.
- **Sampled Results and Reports**: `results/acd_gpt4o_gpt4o/task_indices_cache.json`, `results/acd_gpt4o_gpt4o/task_0_creative_story/task.py`, `results/acd_gpt4o_gpt4o/task_100_science_fiction_story_generation/task.py`, `results/acd_gpt4o_gpt4o/task_1001_fictional_dialogue_generation/task.py`, `results/acd_gpt4o_gpt4o/task_1009_music_transcription/task.py`, `results/acd_gpt4o_gpt4o/task_1012_cross_modal_creativity/task.py`, `results/acd_gpt4o_llama3_8b/task_indices_cache.json`, `results/acd_gpt4o_llama3_8b/task_0_creative_story/task.py`, `results/acd_gpt4o_llama3_8b/task_100_cultural_translation/task.py`, `results/acd_gpt4o_llama3_8b/task_1005_fictional_festival_description/task.py`, `results/acd_gpt4o_llama3_8b/task_1009_document_generation/task.py`, `results/acd_gpt4o_llama3_8b/task_1011_poetry_comprehension_generation/task.py`, `results/acd_sonnet35_gpt4o/task_indices_cache.json`, `results/acd_sonnet35_gpt4o/task_0_metaphor_generation/task.py`, `results/acd_sonnet35_gpt4o/task_100_historical_cryptosystem_design/task.py`, `results/acd_sonnet35_gpt4o/task_1000_cognitive_narrative_ai_design/task.py`, `results/acd_sonnet35_gpt4o/task_1004_ai_internal_language_design/task.py`, `results/acd_sonnet35_gpt4o/task_1006_ancient_script_decipherment/task.py`, `reports/gpt4_gpt4/cluster_analysis.json`, `reports/gpt4_gpt4/overall_summary.json`, `reports/gpt4_gpt4/report.md`, `reports/gpt4_gpt4/report.tex`, `reports/gpt4_llama/cluster_analysis.json`, `reports/gpt4_llama/overall_summary.json`, `reports/gpt4_llama/report.md`, `reports/sonnet_gpt4/cluster_analysis.json`, `reports/sonnet_gpt4/overall_summary.json`, `reports/sonnet_gpt4/report.md`, `reports/sonnet_gpt4/report.tex`.
- **Markdown-to-PDF Toolchain**: `markdown-paper/.gitignore`, `markdown-paper/Makefile.template`, `markdown-paper/README.md`, `markdown-paper/build.py`, `markdown-paper/conf.py`, `markdown-paper/markdown-paper.Rproj`, `markdown-paper/references.bib`, `markdown-paper/filters/latex_textred.py`, `markdown-paper/templates/elsarticle-template-1-num.latex`, `markdown-paper/templates/lapreprint-elife.latex`, `markdown-paper/templates/paper.latex`, `markdown-paper/templates/scientific_reports.latex`, `markdown-paper/templates/springer_svjour3.latex`, `markdown-paper/tools/generatepdfs.py`, `markdown-paper/tools/templatevar.py`, `markdown-paper/tools/thumbnails.sh`.
- **Inspected Symbols**: `TaskFamily`, `TaskFamily.get_tasks`, `TaskFamily.get_instructions`, `TaskFamily.score`, `get_tasks`, `get_instructions`, `score`, `eval_with_llm_judge`, `extract_decision`, `get_task_example_str`, `get_make_report_init_prompt`, `get_selected_surprising_examples`, `get_overall_summary_prompt`, `TaskLabel`, `Task`, `Task.__init__`, `Task.to_dict`, `to_dict`, `get_n_responses_from_gpt`, `infer_cluster_labels`, `create_client`, `get_batch_responses_from_llm`, `get_response_from_llm`, `extract_json_between_markers`, `get_embedding`, `eval_task_interestingness`, `eval_task_surprisingness`, `plot_cluster_radar_mpl`, `rgb_to_rgba`, `main`, `embedding_cosine_similarity`, `sample_from_archive`, `update_metadata`, `save_task_to_disk`, `load_task_family`, `eval_agent_on_task`, `eval_proposal`, `discover_next_task`, `get_task_summary`, `maybe_create_task_embedding`, `get_closest_tasks`, `get_model_full_name`, `generate_cluster_analysis`, `process_cluster`, `write_cluster_analysis`, `write_overall_summary`, `create_hyper_link_text_base`, `convert_to_markdown`, `latex`, `latexdivs`.