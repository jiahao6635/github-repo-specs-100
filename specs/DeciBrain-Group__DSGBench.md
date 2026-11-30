# DeciBrain-Group/DSGBench — Reimplementation Specification

- **Rank**: 36
- **Repository**: `DeciBrain-Group/DSGBench`
- **URL**: https://github.com/DeciBrain-Group/DSGBench
- **Commit / Snapshot**: `126aa9aa54324d8a421783dd24d4dd32532fc2d5` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

DSGBench is a multi-game evaluation harness for benchmarking LLM-based agents across six complex strategic environments: StarCraft II, Civilization, Street Fighter III, Welfare Diplomacy, Werewolf, and Stratego (`README.md`, `LICENSE` MIT). Rather than relying solely on terminal win rates, the platform decomposes agent competence into fine-grained capability dimensions—strategic planning, real-time decision-making, adaptability, and multi-agent interaction—while recording structured decision trajectories.

| Game Environment | Imperfect Info | Strategic & Tactical | Dynamic Action Space | Execution Cadence | Scenario Count (Base) |
| :--- | :---: | :---: | :---: | :--- | :---: |
| StarCraft II | Yes | Yes | Yes | Real-time (sync or async) | 6 |
| Civilization | Yes | Yes | Yes | Turn-based (400 turns) | 3 |
| Street Fighter III | No | No | No | Real-time (sync or async) | 2 |
| Welfare Diplomacy | No | Yes | No | Turn-based (phased) | 1 |
| Werewolf | Yes | Yes | No | Turn-based (social deduction) | 2 |
| Stratego | Yes | Yes | No | Turn-based (board) | 2 |

**In Scope**: OpenAI Gym-style environment wrappers, combinatorial YAML scenario generation, crash-resumable multi-process evaluation orchestration, provider-agnostic LLM wrappers with Weave tracing, structured prompt composition, JSON and JSONL trajectory logging, offline web replay viewers for Werewolf and Diplomacy, and Weights & Biases (W&B) post-hoc ability score aggregation.

**Explicit Non-Goals**: DSGBench does not train or fine-tune LLMs. While `games/welfare_diplomacy/welfare_diplomacy_baselines/requirements.txt` supports pre-trained JAX exploiter baselines (`fppi2_params.npz`), the core benchmark evaluates inference-only API or local LLM endpoints.

## 2. Tech Stack, Runtime, and Dependencies

The primary benchmark targets **Python 3.9.6** (provisioned via Conda environment `dsgbench`) running on **Windows 11 with WSL and Docker Desktop** (`README.md`). Windows natively executes the Blizzard StarCraft II client, whereas WSL and Docker host Linux-based Freeciv-web and DIAMBRA Arena engines. Auxiliary replay frontends use **TypeScript 5.4.5** and **React 16.8.6**.

| Subsystem | Manifest or Source | Core Dependencies and Versions |
| :--- | :--- | :--- |
| Core Python Harness | `pip_requirements.txt`, `README.md`, `agent_eval/agent_eval.py`, `agent_manager/llm_models/llm_model.py`, `calc_score.py`, `multiprocess_eval_tasks.py` | `PromptCoder` (editable git install from https://github.com/dhh1995/PromptCoder), `websocket==0.2.1` (replacing `websocket-client`), `wandb`, `weave`, `python-box` (`Box`), `PyYAML`, `numpy`, `tqdm`, `langchain`, `langchain_community` (`ChatOpenAI`, `ChatAnyscale`), `dsgbench_ability_calc` |
| Welfare Diplomacy Baselines | `games/welfare_diplomacy/welfare_diplomacy_baselines/requirements.txt` | `jax>=0.2.19`, `jaxlib>=0.1.70`, `dm-haiku==0.0.4`, `optax==0.0.9`, `chex==0.0.8`, `dm-env==1.5`, `dm-tree>=0.1.6`, `absl-py==0.13.0`, `ml-collections==0.1.0`, `opt-einsum==3.3.0`, `flatbuffers==2.0`, `dill>=0.3.4`, `contextlib2==21.6.0`, `immutabledict`, `numpy`, `PyYAML`, `scipy`, `six==1.16.0`, `tabulate==0.8.9`, `toolz==0.11.1` |
| Werewolf Visual Viewer | `games/werewolf/visual/package.json` | `typescript` `5.4.5`, `http-server` `14.1.1` |
| Diplomacy Web Viewer | `games/welfare_diplomacy/diplomacy/web/package.json` | `react` `^16.8.6`, `react-dom` `^16.8.6`, `react-scripts` `3.0.1`, `bootstrap` `^4.3.1`, `jquery` `^3.4.1`, `popper.js` `^1.15.0`, `prop-types` `^15.7.2`, Primer Octicons React (`^9.1.1`), `react-confirm-alert` `^2.4.1`, `react-helmet` `^5.2.1`, `react-scrollchor` `^6.0.0`, `react-shortcut` `^1.0.6`, `eslint-plugin-react` `^7.14.2` |
| External Game Engines & Services | `README.md`, `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` | Blizzard StarCraft II client; Freeciv-web Docker container (from Docker Hub namespace `akon123456`, repo `freeciv-web`, retagged under `freeciv`); DIAMBRA Arena Engine Docker image (`engine:v2.2` under `diambra`) + MAME ROM `sfiii3n.zip`; DeepMind Diplomacy weights `fppi2_params.npz`; Pinecone vector index & OpenAI `text-embedding-ada-002` (Civilization); W&B cloud API |

## 3. Architecture, Directory Layout, and Module Structure

DSGBench follows a decoupled six-layer pipeline: **Template Generation** -> **Task Registry** -> **Multi-Process Orchestrator** -> **Single-Match Evaluation Engine** -> **Agent, Prompt, Trajectory, and LLM Adapters** -> **Gym Game Environments & Offline Scoring**. Dynamic factory functions in `utils/utils.py` bind YAML class names to runtime Python classes exported by package initializers (`games/__init__.py`, `agent_manager/__init__.py`, `agent_manager/agents/__init__.py`, `agent_manager/llm_models/__init__.py`).

| Repository Path | Layer | Primary Symbols and Responsibilities |
| :--- | :--- | :--- |
| `create_yaml.py` | Config Generation | `read_yaml`, `merge`, `comb_lst`, `merge_args`, `conver_value_params`, `get_args_value`, `save_yaml`, `gen_mutli_yamls`, and six `gen_*_yamls` batch generators producing resolved scenario YAMLs from base templates |
| `tasks_config.py` | Registry & Globals | Exports `WANDB_API_KEY`, `WANDB_TIMEOUT`, `WANDB_ENTITY`, `WEAVE_OPEN`, `TASKS_CFG_PATH`, and `TASKS` dictionary mapping task identifiers to resolved YAML filenames |
| `multiprocess_eval_tasks.py` | Orchestration | `parse_args`, `TaskMultiEval` (`judge_task_exec_status`, `task_reset`, `task_run`, `calc_eval_ret`), `record_runs`, `main`, `one_task_eval`, `multi_process_task_run` |
| `agent_eval/agent_eval.py`, `agent_eval/__init__.py` | Evaluation Engine | `AgentEval` (`init_env`, `init_agent`, `play`, `sc_play`, `were_wolf_play`, `streetfight3_play`, `wd_play`, `stratego_play`, `civ_play`, `reset`, `summarize`, `save_result_to_jsonl`, `save_match_result`, `get_eval_result`, `close`) and `HistoryTracker` |
| `calc_score.py` | Metric Aggregation | `get_wandb_project_runs`, `get_lastest_value`, `get_mean_value`, `get_mean_value2`, `calc_model_match_scene_score_perproj`, `calc_model_match_scene_score`, `calc_model_ability_score` |
| `agent_manager/llm_models/llm_model.py`, `agent_manager/llm_models/__init__.py` | LLM Abstraction | `LLMModel` (`query`, `chat_llm`, `query_single_turn`, `query_single_turn_gen`, `query_single_turn_o1`), `AliLLM`, `OLLAMALLM` |
| `agent_manager/agents/trajectory.py`, `agent_manager/agents/__init__.py` | Agents & Trajectory | `Action`, `StateInfo`, `Reward` `TypedDict` schemas; `set_action_info`, `set_state_info`, `set_reward`; re-exports `GPTAgent` and `MastabaAgent` |
| `agent_manager/prompts/base_prompt.py`, `agent_manager/prompts/__init__.py`, `agent_manager/__init__.py` | Prompt Engineering | `BasePrompt`, `StarCraftIIPrompt`; re-exports `StarCraftIIPrompt_V4`, `StategoPrompt`, `StreetFight3Prompt` |
| `utils/utils.py`, `utils/__init__.py` | Core Utilities | Dynamic loaders (`load_game`, `load_env`, `load_config_old`, `load_agent`, `load_agent_new`, `load_model`), `set_seed`, `parallel_func`, `load_jsonl`, `save_jsonl`, `LLMBenchLogger`, `get_logger`, `log_info`, `log_warning`, `log_error`, `compose_print`, `print_step` |
| `utils/agent_logger.py` | Logging | `ColoredFormatter`, `ColoredHandler`, `AgentLogger` (`set_path`, `goal`, `finish`), `TEST_LOGGER` |
| `games/__init__.py` and per-game docs | Environments | Exports `AgentVSComputerStarcraftEnv`, `CivEnv`, `StrategoMultiAgentEnv`, `StreetFight3Env`; scene and prompt specs in `games/civ/readme.md`, `games/starcraft2/readme.md`, `games/stratego/readme.md`, `games/streetfight3/readme.md`, `games/welfare_diplomacy/readme.md`, `games/werewolf/readme.md` |
| Base templates (`configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` .. `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene2.yaml`) | Scenario Templates | 16 parameterized YAML templates containing `${field}` placeholders across all six games |
| Resolved configs (`configs/eval_configs/eval_GPT-4o_civ_scene1_agent_run_myagent_T1_WORLDSMALL.yaml` .. `configs/eval_configs/eval_gemini-15-flash_civ_scene1_agent_run_myagent_T1_WORLDSMALL.yaml`) | Concrete Runs | Pre-expanded per-model scenario YAML files (`GPT-4o`, `deepseek-v25`, `gemini-15-flash`) referenced by `TASKS` |

## 4. Entry Points and Execution Flow

DSGBench has three Python CLI workflows and two standalone JavaScript replay servers:

1. **Scenario Generation (`create_yaml.py`)**: Developers invoke `gen_starcraft2_yamls`, `gen_stratego_yamls`, `gen_streetfight3_yamls`, `gen_civ_yamls`, `gen_werewolf_yamls`, or `gen_welfare_diplomacy_yamls` with the base template root directory to expand parameter grids into concrete YAML configs.
2. **Evaluation Runner (`multiprocess_eval_tasks.py`)**: Supports sequential execution via `main()` or chunked multi-process execution via `multi_process_task_run()`, spawning `multiprocessing` workers targeting `one_task_eval(task, runs_log_path)`.
3. **Offline Ability Scoring (`calc_score.py`)**: Invokes `calc_model_ability_score(output)` to query finished W&B runs for all registered tasks in `TASKS`, export per-scene CSV details, and compute final aggregated ability scores via `calc_ability_score`.
4. **Match Replay UIs**: `npm start` in `games/werewolf/visual/package.json` compiles `index.ts` and launches `http-server`; `npm start` in `games/welfare_diplomacy/diplomacy/web/package.json` runs the React 16 Diplomacy viewer.

```text
multi_process_task_run() [multiprocess_eval_tasks.py]
  ├─ parse_args() -> resolve task_names (list or TASKS.keys() when ["all"])
  ├─ chunk task_names by MAX_PROCESS_NUM -> spawn multiprocessing workers
  └─ one_task_eval(task, runs_log_path)
       ├─ TaskMultiEval(comm_args, task) -> Box.from_yaml(cfg_path + TASKS[task])
       ├─ TaskMultiEval.task_run()
       │    ├─ next_runs_num = judge_task_exec_status()
       │    ├─ loop match_idx in [next_runs_num .. eval.num_matches]:
       │    │    ├─ task_reset(match_idx) -> AgentLogger + AgentEval(args)
       │    │    │    └─ AgentEval.__init__ -> init_env() + init_agent() + HistoryTracker
       │    │    ├─ AgentEval.play() -> dispatch sc_play | civ_play | streetfight3_play
       │    │    │                      | wd_play | were_wolf_play | stratego_play
       │    │    └─ eval_ret = AgentEval.get_eval_result() -> append to ret_all
       │    └─ calc_eval_ret(ret_all, store=True) -> aggregate metrics & log
       └─ record_runs(task, runs_log_path)

calc_model_ability_score(output) [calc_score.py]
  ├─ calc_model_match_scene_score(output + "ability_detail_score")
  │    └─ per game -> calc_model_match_scene_score_perproj(proj, save_path) -> wandb.Api()
  └─ calc_ability_score(detail_save_path, output) [dsgbench_ability_calc.ability_scores]
```

## 5. Core Data Models, Schemas, and State

### Evaluation Scenario YAML Schema

Loaded via `Box.from_yaml(filename=config_path, Loader=yaml.FullLoader)` in `TaskMultiEval.__init__`, every scenario YAML defines three top-level mappings (`game`, `agent`, `eval`), as seen in `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` and `configs/eval_config_base/eval_starcraft2_agent_vs_computer_scene1.yaml`.

| Section | Key | Type | Semantics and Observed Values |
| :--- | :--- | :--- | :--- |
| `eval` | `num_matches` | `int` | Episodes per scenario (`>= 1` enforced by assertion; `5` for StarCraft II, `10` for Civilization) |
| `eval` | `output_path` | `str` | Local directory for per-match logs, JSON, and JSONL outputs; supports `${...}` templates |
| `eval` | `weave_prj_name` | `str` | W&B and Weave project identifier; also serves as task key in `TASKS` |
| `game` | `game_name` | `str` | Registered env class name (`AgentVSComputerStarcraftEnv`, `CivEnv`, `StrategoMultiAgentEnv`, `StreetFight3Env`, plus Werewolf and Welfare Diplomacy envs) |
| `game` | `game_map` | `str` | Map identifier (e.g., `Ancient Cistern LE`, `myagent_T1_WORLDSMALL`, `myagent_T1_FRANCE`, `myagent_T1_BRITISHAISLES`) |
| `game` | `players`, `game_difficulty`, `game_ai_build`, `asynch_mode` | `str`, `bool` | StarCraft II and real-time flags (`Protoss_VS_Protoss`, `medium`, `macro`, `rush`, `randombuild`, `True` or `False`) |
| `game` | `game_turn` | `int` | Turn horizon cap (e.g., `400` in Civilization) |
| `agent` | `agent[i]` | `list[dict]` | Ordered list of agent specs: `agent_name` (`GPTAgent`, `MastabaAgent`), `agent_model` (`LLMModel`), `agent_model_config` (model YAML name), `agent_prompt` (`StarCraftIIPrompt_V4`, `StategoPrompt`, `StreetFight3Prompt`), and optional Civ RAG keys (`pinecone_key`, `agent_embedding_model_name`, `agent_embedding_api_key`, `agent_embedding_api_url`) |

### Trajectory `TypedDict` Contracts

Defined in `agent_manager/agents/trajectory.py` to standardize decision traces across heterogeneous environments:

```python
class Action(TypedDict):
    from_: str; role: str; step: int; content: str; other_content: dict

class StateInfo(TypedDict):
    from_: str; role: str; step: int; content: str
    system_content: str; user_content: str

class Reward(TypedDict):
    from_: str; role: str; score: Union[int, float]
```

Factory helpers `set_action_info(from_, role, step, content, other_content={})`, `set_state_info(from_, role, step, content, system_content, user_content)`, and `set_reward(env, role, score)` return normalized dictionaries matching these keys.

### Runtime Evaluation State and Invariants

- **`TaskMultiEval` State (`multiprocess_eval_tasks.py`)**: Tracks `success_rate`, `grounding_acc`, `opp_success_rate`, `opp_grounding_acc`, `config_path`, `args`, `logger`, and `agent_eval`. StarCraft II per-match result dicts must supply `result` (`1` denotes win), `grounding_acc`, `PBR`, `RUR`, `APU`, and `TR`.
- **`HistoryTracker` State (`agent_eval/agent_eval.py`)**: Aggregates `game_config`, `agents_config`, `models_config`, match records (`add_match_info`, `extract_match_info(info, done)`), token counts (`get_token_size`), and serialized views (`to_dict`, `__json__`, `save_result`, `save_as_json`, `clear`).
- **Game-Specific Match State (`agent_eval/agent_eval.py`)**:
  - **Werewolf**: `player_agent_dict` maps each player name in `env.game.state.players` to an unassigned agent satisfying `agent.agent_role == player.role and agent.agent_name is None`, setting `player.model = agent.model.model_name` and `agent.agent_name = name`.
  - **Street Fighter III**: Tracks `sum_turns`, `max_timer`, sentinel healths (`10000`), last observed healths (`player1_last_health = 160`, `player2_last_health = 160`), and per-player skill structs `{'skill': [], 'cmd': None, 'health': 0, 'his_skill': [], 'his_health': []}`.
  - **Welfare Diplomacy**: Uses `AgentResponse`, `AgentParams`, `MessageSummaryHistory`, `PromptAblation` (from `agent_manager.agents.welfare_diplomacy.data_types`) and `GamePhaseData`, `Message` (from `games.welfare_diplomacy.diplomacy`).
- **Key Invariants**: (1) `eval.num_matches >= 1`; (2) `match_idx` executes 1-indexed through `num_matches`; (3) `eval.output_path` is created via `os.makedirs` prior to match execution; (4) `gen_mutli_yamls` rejects empty list values in `custom_cfg`; (5) `ColoredHandler.emit` always restores `record.msg` before writing to its `FileHandler` so persisted `.log` files contain zero ANSI escape sequences.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

DSGBench exposes no HTTP API server in its Python core; interaction occurs through CLI scripts, OpenAI Gym environment methods, outbound LLM and telemetry SDKs, and static local replay servers.

### CLI and Script Entry Interfaces

| Command or Script | Key Arguments and Inputs | Outputs and Side Effects |
| :--- | :--- | :--- |
| `python multiprocess_eval_tasks.py` (`parse_args`) | `tasks` (list of task keys from `TASKS`, or `["all"]`), `cfg_path` (config directory, matching `TASKS_CFG_PATH`), `runs_log_path` (base `.txt` ledger path) | Creates `eval.output_path`; writes per-match logs (`{task}_{match_idx}.log`), JSON and JSONL match summaries, timestamped ledger (`{runs_log_path_stem}_{YYYYMMDD_HHMMSS}.txt`), and W&B runs |
| `python create_yaml.py` | Base template root directory passed to `gen_*_yamls(root_path)` and per-game `custom_cfg` parameter grids | Emits fully resolved YAML configs with interpolated `output_path` and `weave_prj_name` |
| `python calc_score.py` | `output` directory passed to `calc_model_ability_score(output)` | Queries W&B finished runs; writes per-game CSVs under `ability_detail_score` and final ability scores to `output` |
| `npm run build` and `npm start` (`games/werewolf/visual/package.json`) | TypeScript source `index.ts` | Compiles ES2022 bundle into `static` directory and serves via `http-server` |
| `npm start`, `npm run build`, `npm test` (`games/welfare_diplomacy/diplomacy/web/package.json`) | React 16 web application | Starts CRA dev server, builds production bundle, or executes `react-scripts test --env=jsdom` |

### OpenAI Gym Environment Interface

All six environments expose the standard Gym contract documented in `README.md` and exported via `games/__init__.py`:

| Method | Signature and Contract | Observed Game-Specific Variations |
| :--- | :--- | :--- |
| `reset` | `reset(*args, **kwargs) -> (observation, info)` | `streetfight3_play` invokes `env.reset(seed=42)`; `civ_play` invokes `env.reset(10)`; `were_wolf_play` invokes `env.reset()` followed by initial `env.step('')` |
| `step` | `step(action) -> (obs, reward, terminated, truncated, info)` or `(obs, info)` | Advances one real-time tick, turn, or diplomatic phase and returns debug and evaluation metrics in `info` |
| `render` | `render() -> visual` | Supports modes `"human"`, `"rgb_array"`, and `"ansi"` |
| `close` | `close() -> None` | Releases engine sockets, Docker handles, or SC2 processes (`AgentEval.close`) |

### Outbound LLM, Vector, and Telemetry Protocols

| Integration | Implementing Symbols | Protocol and Configuration Contract |
| :--- | :--- | :--- |
| OpenAI & Compatible Chat APIs | `LLMModel` (`agent_manager/llm_models/llm_model.py`) | Instantiates `ChatOpenAI` when `"gpt"` is in `model_name` else `ChatAnyscale`; passes `SystemMessage`, `HumanMessage`, `AIMessage`; supports `n`, `temperature`, `stop`; routes `o1` models through `query_single_turn_o1` |
| Alibaba Cloud & Local Ollama | `AliLLM`, `OLLAMALLM` (`agent_manager/llm_models/llm_model.py`) | Uniform `.query(user_input, n=1, stop=None)` interface initialized from `args` |
| Embeddings & Vector Memory | `MastabaAgent` config (`configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml`) | HTTPS calls to `https://api.openai.com` using `text-embedding-ada-002` and Pinecone index via `pinecone_key` |
| W&B & Weave Telemetry | `calc_score.py`, `agent_eval/agent_eval.py`, `agent_manager/llm_models/llm_model.py`, `tasks_config.py` | Decorates `query_single_turn`, `query`, and `chat_llm` with `@weave.op()` gated by `WEAVE_OPEN`; queries runs with `wandb.Api().runs(project_name, filters={'state': 'finished'})` using `WANDB_API_KEY`, `WANDB_ENTITY`, and `WANDB_TIMEOUT` |
| Game Engine Bridges | `README.md`, `games/__init__.py` | StarCraft II local client over `websocket==0.2.1`; Freeciv-web container controlled via `start_freeciv_web_service` and `stop_freeciv_web_service`; DIAMBRA Arena Docker container (`engine:v2.2`) |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Combinatorial YAML Template Expansion (`create_yaml.py`)

`gen_mutli_yamls(base_yaml, custom_cfg)` separates `custom_cfg` into single-value overrides (`base_custom_cfg`) and list-valued sweep dimensions (`mutli_dic_lst`), raising an `Exception` if any list is empty. `comb_lst` recursively computes the Cartesian product across list dimensions. `merge_args` deep-copies the parsed base YAML for each combination and replaces matching keys inside nested dicts or lists. Finally, `conver_value_params` resolves `${...}` placeholders inside `eval.weave_prj_name` and `eval.output_path`:

```python
def resolve_placeholder(key: str, args: dict) -> str:
    if "/" in key:  # indexed list lookup, e.g. agent_model_config at index 0
        ele_name, ele_num = key.split("/")
        idx = int(ele_num)
        for v in args.values():
            if isinstance(v, list) and ele_name in v[idx]:
                return v[idx][ele_name].replace(".yaml", "")
    else:           # scalar lookup in nested dicts (game, eval, etc.)
        for v in args.values():
            if isinstance(v, dict) and key in v:
                return str(v[key])
```

While `"$"` remains in `eval[key]`, `conver_value_params` slices from `"$"` to `"}"`, calls `get_args_value(name, base_args)`, strips any `".yaml"` suffix, and substitutes the token. It also applies path post-processing when `output_path` targets Werewolf or Welfare Diplomacy scenarios before writing via `save_yaml`.

### 2. Multi-Process Scheduling and Crash Resumption (`multiprocess_eval_tasks.py`)

`multi_process_task_run()` appends `_YYYYMMDD_HHMMSS.txt` to the base `runs_log_path`, resolves `task_names` (all keys in `TASKS` if `comm_args.tasks == ["all"]`), and iterates over slices of width `MAX_PROCESS_NUM`. For each chunk, it spawns independent `multiprocessing` processes calling `one_task_eval(task, runs_log_path)`.

Inside each worker, `TaskMultiEval.task_run()` calls `judge_task_exec_status()` to determine `next_runs_num`, enabling resume-after-crash without re-running already completed matches. It loops `while match_idx <= self.args.eval.num_matches`:

1. `task_reset(match_idx)` creates a dedicated `AgentLogger` (`TEST_LOGGER`), injects `eval_config`, `current_time`, `match_idx`, and `logger` into `self.args`, and constructs a fresh `AgentEval(self.args)`.
2. `self.agent_eval.play()` executes the game episode, and `self.agent_eval.get_eval_result()` returns the match metric dict appended to `ret_all`.
3. Upon loop completion, `calc_eval_ret(ret_all, store=True)` aggregates cross-match averages—for example, when `"Starcraft"` is in `game_name`, summing wins (`ret['result'] == 1`), `grounding_acc`, `PBR`, `RUR`, `APU`, and `TR` across `len(ret_all)`—and persists results.
4. `record_runs(task, runs_log_path)` logs completion to the timestamped run ledger.

### 3. Game-Specific Episode Loops (`agent_eval/agent_eval.py`)

`AgentEval.__init__` initializes `self.env` (`init_env` -> `utils.load_env`), `self.agent_list` (`init_agent` -> `utils.load_agent`), and `HistoryTracker`. `AgentEval.play()` dispatches to six specialized loops:

- **`sc_play`**: Executes real-time StarCraft II steps in synchronous (`asynch_mode: False`) or asynchronous (`asynch_mode: True`) mode against built-in AI builds (`macro`, `rush`, `randombuild`), collecting grounding accuracy and economy/unit metrics (`PBR`, `RUR`, `APU`, `TR`).
- **`civ_play`**: Calls `env.reset(10)` and runs a guarded turn loop (`while not done`) up to `game_turn` (default 400) with `MastabaAgent` RAG memory updates.
- **`streetfight3_play`**: Calls `env.reset(seed=42)`, initializes both `agent_list[0].player_1` and `player_2` via `.observe(observation, {}, 0.0)`, optionally launches background planning threads (`start_player_planAndAct()`) when `asy_running` is true, and tracks round timer, health deltas from baseline `160`, and executed skill histories.
- **`were_wolf_play`**: Resets the environment, pairs each player to an unassigned agent with matching `role`, records `player.model`, seeds the game with `env.step('')`, and iterates `while not self.env.game.state.winner`.
- **`wd_play`**: Orchestrates multi-agent Diplomacy phases (`GamePhaseData`), inter-agent `Message` negotiation, `MessageSummaryHistory` updates, and `AgentResponse` order parsing under optional `PromptAblation` settings.
- **`stratego_play`**: Executes turn-based hidden-information board play under `random` or `fixed` initial deployments (`StrategoMultiAgentEnv`).

### 4. Prompt Composition, LLM Dispatch, and Dual-Sink Logging

- **Prompt Builder (`agent_manager/prompts/base_prompt.py`)**: `BasePrompt` separates static system context (`create_system_prompt(game_goal, rules, strategies, role_context)`) from dynamic per-turn sections (`set_header_prompt`, `set_observation_prompt`, `set_reasoning_prompt`, `log_information`), compiling the complete prompt via `generate_full_prompt()`. `StarCraftIIPrompt` extends `BasePrompt` with StarCraft II rules and `add_race_specific_prompts()`.
- **LLM Routing (`agent_manager/llm_models/llm_model.py`)**: `LLMModel.query` inspects `self.model_name` for `"gpt"` to instantiate `ChatOpenAI`, otherwise routing to `ChatAnyscale`. Reasoning models bypass standard chat arguments via `query_single_turn_o1`. `AliLLM` and `OLLAMALLM` provide drop-in `.query(...)` adapters for DashScope and local Ollama backends.
- **Concurrency & Logging (`utils/utils.py`, `utils/agent_logger.py`)**: `parallel_func(worker, arg_list, num_workers=20)` executes I/O-bound batches via `ThreadPoolExecutor`. `set_seed(seed)` synchronizes `random` and `numpy`. `ColoredHandler` applies ANSI colors via `ColoredFormatter` exclusively to the console stream while writing clean unformatted text to the UTF-8 `FileHandler`.

### 5. W&B Metric Reducers and Ability Scoring (`calc_score.py`)

`calc_model_match_scene_score(save_path)` groups `TASKS` keys into six buckets by substring (`starcraft2`, `stratego`, `streetfight3`, `civ`, `werewolf`, `welfare_diplomacy`) and calls `calc_model_match_scene_score_perproj(project_name, save_path)`. For each finished W&B run, it selects the union of game-specific capability metric maps (e.g., `starcraft2_strategic_planning`, `starcraft2_real_decision`, `starcraft2_learning` for StarCraft II; `stratego_strategic_planning`, `stratego_learning` for Stratego) and reduces each time-series metric column using three backward-scanning extractors:

```python
def get_lastest_value(history, cap, exclude=[]):
    idx = history[cap].size - 1
    for i in range(history[cap].size - 1, -1, -1):
        val = history[cap].iloc[i]
        if not np.isnan(val) and val not in exclude:
            idx = i; break
    return idx, history[cap].iloc[idx]

def get_mean_value(history, cap, exclude=[], dedup_consecutive=False):
    vals = []
    for i in range(history[cap].size - 1, -1, -1):
        val = history[cap].iloc[i]
        if np.isnan(val) or val in exclude:
            continue
        if dedup_consecutive and vals and val == vals[-1]:
            continue
        vals.append(val)
    return len(vals), (np.sum(vals) / len(vals) if vals else 0)
```

(`get_mean_value` corresponds to `dedup_consecutive=False`; `get_mean_value2` corresponds to `dedup_consecutive=True`, eliminating repeated plateau values logged across consecutive environment ticks.) After CSV details are saved to `ability_detail_score`, `calc_model_ability_score` calls `calc_ability_score(detail_save_path, output)` to produce cross-game capability scores.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Key | Location | Default or Example | Purpose |
| :--- | :--- | :--- | :--- |
| `WANDB_API_KEY` | `tasks_config.py` | Secret token (env-backed in reimplementation) | Authenticates W&B run logging and `wandb.Api()` queries |
| `WANDB_TIMEOUT` | `tasks_config.py` | `'60'` | W&B network timeout in seconds |
| `WANDB_ENTITY` | `tasks_config.py` | Organization or user slug | Target W&B entity owning evaluation projects |
| `WEAVE_OPEN` | `tasks_config.py` | `False` | Enables or disables Weave `@weave.op()` tracing |
| `TASKS_CFG_PATH` | `tasks_config.py` | Directory of resolved scenario YAMLs | Base directory joined with `TASKS[task]` filenames |
| `TASKS` | `tasks_config.py` | `dict[str, str]` | Whitelist mapping W&B project names to YAML config files |
| `MAX_PROCESS_NUM` | `multiprocess_eval_tasks.py` | Integer batch width | Maximum concurrent task worker processes per wave |
| `pinecone_key`, `agent_embedding_api_key` | `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` | Secret tokens (env-backed in reimplementation) | Credentials for Civilization `MastabaAgent` RAG memory |

**Security Requirement**: The upstream snapshot commits literal API keys in `tasks_config.py` (`WANDB_API_KEY`) and `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` through `scene3.yaml` (`pinecone_key`, `agent_embedding_api_key`). Any clean-room reimplementation must read all API keys exclusively from environment variables or a secret manager and reject plaintext secrets in versioned configs.

### Error Taxonomy and Edge Cases

- **Configuration & Validation Errors**: `gen_mutli_yamls` raises `Exception` on empty parameter sweep lists; `TaskMultiEval.__init__` fails via `assert self.args.eval.num_matches >= 1`.
- **W&B Query Failures**: `get_wandb_project_runs` catches length-evaluation exceptions from `api.runs(...)`, sets `runs_num = 0`, and causes `calc_model_match_scene_score_perproj` to return `None` cleanly without aborting other projects.
- **Metric Reduction Edge Cases**: Empty or all-NaN metric series return `(0, 0)` from `get_mean_value` and `get_mean_value2`. In `get_lastest_value`, if every entry is `NaN` or excluded, `non_max_idx` remains at the final row and returns `NaN`; reimplementations should handle or guard `NaN` outputs downstream.
- **Scene-to-Map Ordering Discrepancy**: In base templates, `configs/eval_config_base/eval_civ_agent_vs_agent_scene2.yaml` specifies `myagent_T1_FRANCE` and `configs/eval_config_base/eval_civ_agent_vs_agent_scene3.yaml` specifies `myagent_T1_BRITISHAISLES`, whereas generated files such as `configs/eval_configs/eval_GPT-4o_civ_scene2_agent_run_myagent_T1_BRITISHAISLES.yaml` and `configs/eval_configs/eval_GPT-4o_civ_scene3_agent_run_myagent_T1_FRANCE.yaml` swap scenes 2 and 3. Normalize map-to-scene binding explicitly during reimplementation.
- **Legacy Symbol Names**: Preserve exact public spelling (`get_lastest_value`, `conver_value_params`, `gen_mutli_yamls`, `StategoPrompt`) if maintaining drop-in compatibility with downstream callers.
- **Dependency Conflict**: `websocket-client` conflicts with `websocket==0.2.1` required by the game bridge; both must be uninstalled before pinning `websocket==0.2.1`.
- **Deployment Topology**: Run Python orchestration and StarCraft II on Windows 11; run Freeciv-web (`start_freeciv_web_service`, `stop_freeciv_web_service`) and DIAMBRA Arena containers in Docker Desktop integrated with WSL (or via Docker Compose as referenced in `README.md`). Werewolf and Stratego run natively with zero external services.

## 9. Build, Run, Test, and Reimplementation Guide

### Environment Setup and Execution Commands

```bash
# 1. Create Python 3.9.6 environment and install dependencies
conda create --name dsgbench python=3.9.6 && conda activate dsgbench
git clone https://github.com/dhh1995/PromptCoder && pip install -e PromptCoder
pip install -r pip_requirements.txt
pip uninstall -y websocket websocket-client && pip install websocket==0.2.1

# 2. Optional: Welfare Diplomacy exploiter baselines & web viewers
pip install -r games/welfare_diplomacy/welfare_diplomacy_baselines/requirements.txt
# Run npm install && npm start inside the Werewolf visual or Diplomacy web directory

# 3. Generate configs, execute evaluations, and aggregate W&B ability scores
python create_yaml.py
python multiprocess_eval_tasks.py --tasks all
python calc_score.py
```

For full six-game parity, additionally install Blizzard StarCraft II (https://www.blizzard.com/zh-tw/), pull the Freeciv-web Docker image and start it with `start_freeciv_web_service`, pull DIAMBRA Engine `v2.2` and supply `sfiii3n.zip`, and download `fppi2_params.npz` from https://storage.googleapis.com/dm-diplomacy/fppi2_params.npz.

### Verification Strategy

No root Python test suite is shipped; `games/welfare_diplomacy/diplomacy/web/package.json` provides `npm test` (`react-scripts test --env=jsdom`). A reimplementation should validate correctness through: (1) unit tests for `comb_lst`, `merge_args`, `conver_value_params`, `get_args_value`, `get_lastest_value`, `get_mean_value`, `get_mean_value2`, `ColoredHandler`, and `Action` / `StateInfo` / `Reward` factories; (2) deterministic smoke runs on pure-Python Werewolf and Stratego using a mock `LLMModel`; and (3) integration verification of `TaskMultiEval` crash-recovery (`judge_task_exec_status`) and JSONL trajectory serialization (`save_jsonl`, `load_jsonl`).

### Ordered Reimplementation Steps

1. **Foundation (`utils/utils.py`, `utils/agent_logger.py`, `agent_manager/agents/trajectory.py`)**: Implement dynamic class loaders, `set_seed`, JSONL helpers, `parallel_func`, `AgentLogger` with ANSI-safe dual sinks, and trajectory `TypedDict` constructors.
2. **Configuration Pipeline (`create_yaml.py`, `tasks_config.py`)**: Implement recursive Cartesian YAML sweeping, `${...}` template interpolation, environment-backed secret loading, and the `TASKS` registry.
3. **LLM and Prompt Layer (`agent_manager/llm_models/llm_model.py`, `agent_manager/prompts/base_prompt.py`)**: Implement `LLMModel`, `AliLLM`, `OLLAMALLM` with Weave `@weave.op()` tracing and `o1` single-turn handling, plus `BasePrompt` and game prompt subclasses.
4. **Game Environments (`games/__init__.py`)**: Implement Gym-compliant wrappers starting with self-contained Stratego and Werewolf, followed by Welfare Diplomacy, Civilization (Freeciv-web), Street Fighter III (DIAMBRA), and StarCraft II.
5. **Match Engine (`agent_eval/agent_eval.py`)**: Implement `HistoryTracker` and `AgentEval` with all six `*_play` loops (including async background planning for real-time StarCraft II and Street Fighter III).
6. **Multi-Process Orchestrator (`multiprocess_eval_tasks.py`)**: Implement `TaskMultiEval`, resume-aware match looping, per-game `calc_eval_ret`, timestamped run ledgers, and `MAX_PROCESS_NUM` chunked multiprocessing.
7. **Post-Hoc Scoring (`calc_score.py`)**: Implement W&B finished-run extraction, the three backward metric reducers, per-game capability CSV exports, and final cross-game ability aggregation.

### Grounded Source Provenance

- **Root Scripts & Manifests**: `README.md`, `LICENSE`, `pip_requirements.txt`, `create_yaml.py`, `tasks_config.py`, `multiprocess_eval_tasks.py`, `calc_score.py`
- **Core Packages**: `agent_eval/__init__.py`, `agent_eval/agent_eval.py`, `agent_manager/__init__.py`, `agent_manager/agents/__init__.py`, `agent_manager/agents/trajectory.py`, `agent_manager/llm_models/__init__.py`, `agent_manager/llm_models/llm_model.py`, `agent_manager/prompts/__init__.py`, `agent_manager/prompts/base_prompt.py`, `games/__init__.py`, `utils/__init__.py`, `utils/agent_logger.py`, `utils/utils.py`
- **Game Subpackages & Docs**: `games/civ/readme.md`, `games/starcraft2/readme.md`, `games/stratego/readme.md`, `games/streetfight3/readme.md`, `games/welfare_diplomacy/readme.md`, `games/werewolf/readme.md`, `games/welfare_diplomacy/welfare_diplomacy_baselines/requirements.txt`, `games/welfare_diplomacy/diplomacy/web/package.json`, `games/werewolf/visual/package.json`
- **Base & Resolved Configs**: `configs/eval_config_base/eval_civ_agent_vs_agent_scene1.yaml` through `configs/eval_config_base/eval_civ_agent_vs_agent_scene3.yaml`, `configs/eval_config_base/eval_starcraft2_agent_vs_computer_scene1.yaml` through `configs/eval_config_base/eval_starcraft2_agent_vs_computer_scene6.yaml`, `configs/eval_config_base/eval_stratego_agent_vs_agent_scene1.yaml`, `configs/eval_config_base/eval_stratego_agent_vs_agent_scene2.yaml`, `configs/eval_config_base/eval_streetfight3_agent_vs_agent_scene1.yaml`, `configs/eval_config_base/eval_streetfight3_agent_vs_agent_scene2.yaml`, `configs/eval_config_base/eval_welfare_diplomacy_agent_vs_agent_scene1.yaml`, `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene1.yaml`, `configs/eval_config_base/eval_werewolf_agent_vs_agent_scene2.yaml`, `configs/eval_configs/eval_GPT-4o_civ_scene1_agent_run_myagent_T1_WORLDSMALL.yaml`, `configs/eval_configs/eval_GPT-4o_civ_scene2_agent_run_myagent_T1_BRITISHAISLES.yaml`, `configs/eval_configs/eval_GPT-4o_civ_scene3_agent_run_myagent_T1_FRANCE.yaml`, `configs/eval_configs/eval_GPT-4o_starcraft2_scene1_agent_vs_computer_macro_asyFalse.yaml`, `configs/eval_configs/eval_GPT-4o_stratego_scene1_GPT-4o_vs_gpt-4o-mini_random.yaml`, `configs/eval_configs/eval_GPT-4o_streetfight3_scene1_GPT-4o_vs_gpt-4o-mini_asyTrue.yaml`, `configs/eval_configs/eval_GPT-4o_welfare_diplomacy_scene1_GPT-4o_vs_gpt-4o-mini.yaml`, `configs/eval_configs/eval_GPT-4o_werewolf_scene1_GPT-4o_vs_gpt-4o-mini.yaml`, `configs/eval_configs/eval_deepseek-v25_civ_scene1_agent_run_myagent_T1_WORLDSMALL.yaml`, `configs/eval_configs/eval_gemini-15-flash_civ_scene1_agent_run_myagent_T1_WORLDSMALL.yaml`
- **Inspected Symbols**: `TaskMultiEval`, `parse_args`, `record_runs`, `main`, `one_task_eval`, `multi_process_task_run`, `AgentEval`, `HistoryTracker`, `read_yaml`, `merge`, `comb_lst`, `merge_args`, `conver_value_params`, `get_args_value`, `save_yaml`, `gen_mutli_yamls`, `gen_starcraft2_yamls`, `gen_stratego_yamls`, `gen_streetfight3_yamls`, `gen_civ_yamls`, `gen_werewolf_yamls`, `gen_welfare_diplomacy_yamls`, `get_wandb_project_runs`, `get_lastest_value`, `get_mean_value`, `get_mean_value2`, `calc_model_match_scene_score_perproj`, `calc_model_match_scene_score`, `calc_model_ability_score`, `LLMModel`, `AliLLM`, `OLLAMALLM`, `BasePrompt`, `StarCraftIIPrompt`, `Action`, `StateInfo`, `Reward`, `set_action_info`, `set_state_info`, `set_reward`, `ColoredFormatter`, `ColoredHandler`, `AgentLogger`, `LLMBenchLogger`, `load_game`, `load_env`, `load_config_old`, `load_agent`, `load_agent_new`, `load_model`, `set_seed`, `get_logger`, `parallel_func`, `load_jsonl`, `save_jsonl`, `compose_print`, `print_step`, `log_info`, `log_warning`, `log_error`