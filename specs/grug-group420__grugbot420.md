# grug-group420/grugbot420 — Reimplementation Specification

- **Rank**: 24
- **Repository**: `grug-group420/grugbot420`
- **URL**: https://github.com/grug-group420/grugbot420
- **Commit / Snapshot**: `69f3e94bbd4f193b1b59772ce2325554642710e9` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`GrugBot420` is a neuromorphic cognitive engine in Julia that builds and deploys domain-expert AI specimens through explicit architectural configuration rather than neural network training. Cognition is modeled as competing populations of pattern-matching nodes ("rocks") partitioned across subject lobes. On each input, nodes compete via pattern similarity, semantic verbs, relational triples, and stochastic coinflips (`@coinflip`, `bias`) so high-confidence candidates usually dominate while weaker candidates occasionally surface.

**Core Capabilities:**
- Subject-partitioned lobes with chunked hash tables, multi-phase concurrent scanning, lobe-curve ranking, single-winner dispatch, and lateral propagation.
- Relational Fire attachment relays, dynamic sigil-bearing relational triples, chained cross-task arithmetic, registered action callbacks, and arousal-gated visual SDF perception.
- Autonomous runtime learning via evidence-driven node growth, auto-linking, inverse-sigil magnetism, idle vote-swap chatter, and Markov residual remixing.
- AST-signature immune screening on a dedicated worker pool and 21-category gzip-compressed JSON specimen persistence (format v2.4).

**Explicit Non-Goals and Removed Subsystems:**
- No gradient training, transformer layers, or static lookup tables.
- Antimatch nodes are removed and must not be implemented.
- Hopfield caching is removed (`hopfield_key` remains only as a dead compatibility field for legacy specimens).
- The AIML shaping rule board is removed in v9 (legacy serialization hooks remain for specimen compatibility).

## 2. Tech Stack, Runtime, and Dependencies

The primary runtime is **Julia 1.9+** with built-in multithreading (`Base.Threads`: `ReentrantLock`, `@spawn`). Long-term `.specimen.gz` snapshots delegate compression to system `gzip` and `gunzip` binaries over Julia pipelines rather than third-party compression libraries. Auxiliary Python scripts handle telemetry auditing, thesaurus auditing, and automated chat testing, while `specimen_hacker_log_90s.html` provides static HTML telemetry inspection.

| Dependency | Kind | Version or Compat | Source Manifest | Purpose |
|---|---|---|---|---|
| `Julia` | Runtime | `1.9+` | `Project.toml`, `bindboss.toml` | Core cognitive engine runtime and `Base.Threads` concurrency |
| `Base64` | Julia stdlib | stdlib | `Project.toml` | Decoding Base64 visual binary payloads in `/mission` and `/imgnodeAttach` |
| `Dates` | Julia stdlib | stdlib | `Project.toml` | Timestamps and formatting in `src/CaveJournal.jl` and temporal tracking |
| `Distributions` | External pkg | `0.25` | `Project.toml` | Stochastic sampling distributions for coinflips and weight jitter |
| `JSON` | External pkg | `0.21` | `Project.toml` | Node growth packets, specimen snapshots, telemetry, and `src/install.json` |
| `KernelAbstractions` | External pkg | `0.9` | `Project.toml` | Backend-portable kernel dispatch via `JITGPU` in `src/ImageSDF.jl` |
| `Random` | Julia stdlib | stdlib | `Project.toml` | PRNG for stochastic voting, Markov walks, and ledger eviction |
| `SHA` | External pkg | `0.7.0` | `Project.toml` | Cryptographic digests for signatures and hashing |
| `Statistics` | Julia stdlib | stdlib | `Project.toml` | Statistical calculations and jitter assertions (`[deps]` and `[extras]`) |
| `Test` | Julia stdlib | stdlib | `Project.toml` | Unit test runner target (`[extras]`, `[targets] test`) |
| `Documenter` | Docs pkg | `1` | `docs/Project.toml` | Static API and architecture documentation generation |
| `gzip`, `gunzip` | System CLI | Host OS | `README.md` | Stream compression and decompression of `.specimen.gz` archives |

## 3. Architecture, Directory Layout, and Module Structure

The codebase is organized as a single Julia package (`GrugBot420`, UUID `cca5d872-df54-4153-9d0d-2ea4c0eb00c4`) exposing 26 source modules across six functional layers, supported by root-level bootstrap and specimen-builder scripts, Python audit utilities, Markdown documentation, and GitHub Actions workflows.

| Layer | File Paths | Core Responsibility |
|---|---|---|
| Package Facade | `src/GrugBot420.jl` | Top-level exports: stochastic macros (`@coinflip`, `bias`), multi-resolution scans, solidification, non-jitter tags, verbs, lobes, and SDF entry points |
| Ingress and Filtering | `src/InputQueue.jl`, `src/InputDecomposer.jl`, `src/InputLedger.jl` | Priority input queue, Negative Thesaurus word inhibition and synonym-pair exceptions, compound query splitting, and background hash-deduplicated co-occurrence digest |
| Lobe Storage and Scanning | `src/Lobe.jl`, `src/LobeTable.jl`, `src/FullLobeScanner.jl` | Subject-partitioned node registries, chunked per-lobe hash tables (`NodeRef`), and multi-phase bounded-concurrency candidate scanning |
| Routing and Orchestration | `src/LobeOrchestrator.jl`, `src/BrainStem.jl`, `src/HippocampalModulator.jl` | Lobe curve scoring (`sqrt(base) * top^2`), fire-order batching, single-winner lobe dispatch with lateral propagation, and action-log objective modulation |
| Execution and Automata | `src/ActionEngine.jl`, `src/ArithmeticEngine.jl`, `src/ActionTonePredictor.jl`, `src/EphemeralAutomaton.jl` | Callback action execution, cross-task chained arithmetic, action and tone family prediction, rule-driven automata, and phase-pull snapshots |
| Geometry and Vision | `src/CoherenceField.jl`, `src/GeometryKit.jl`, `src/EyeSystem.jl`, `src/ImageSDF.jl` | Coherence field deltas, four-space distance metrics and attractors, arousal-gated visual attention cutouts, and SDF image-to-signal conversion (`JITGPU`) |
| Learning and Chatter | `src/AutoGrowth.jl`, `src/AutoLinker.jl`, `src/InverseSigil.jl`, `src/ChatterMode.jl`, `src/ChatterResiduals.jl` | Evidence-driven node growth, curiosity overflow, automatic linking, inverse-sigil magnetism routing, idle vote-swap chatter, and Markov action remixing |
| Safety and Logging | `src/ImmuneSystem.jl`, `src/ImmuneThreadPool.jl`, `src/CaveJournal.jl` | AST anomaly detection, quarantine and patching, cost-weighted immune worker pool, and toggleable activity journaling |
| Boot, Builders, and Audits | `boot.jl`, `build_specimen.jl`, `build_specimen_v3.jl`, `build_comprehensive_specimen_c.jl`, `specimen_v3_nodes.jl`, `chat_test.jl`, `chat_test_runner.py`, `audit_remaining.py`, `audit_thesaurus.py` | Runtime bootstrap, specimen construction pipelines, multi-turn chat test runners, and thesaurus or remaining-item audit scripts |
| Packaging, Telemetry, and Docs | `Project.toml`, `bindboss.toml`, `src/install.json`, `docs/Project.toml`, `threadC_v94_comprehensive_telemetry.json`, `specimen_hacker_log_90s.html`, `README.md`, `DESIGN.md`, `PHILOSOPHY.md`, `HOW_GRUG_ANSWERS_QUESTIONS.md`, `SPECIMEN_GUIDE.md`, `SPECIMEN_IO_GUIDE.md`, `SPECIMEN_README.md`, `Debian_Deploy.md`, `docs/AIML_COMMANDS.md`, `docs/node_schema_audit.md`, `docs/src/architecture.md`, `docs/src/api.md`, `docs/src/cli.md`, `docs/src/index.md`, `wiki-content/Architecture-Overview.md`, `wiki-content/Specimen-Persistence.md`, `.github/workflows/CI.yml`, `.github/workflows/Documentation.yml` | Dependency manifests, packaged binary installer config, captured multi-turn telemetry, architecture guides, and CI pipelines |

## 4. Entry Points and Execution Flow

**Primary Entry Points:**
1. **Library Entry (`src/GrugBot420.jl`)**: Imported via `using GrugBot420` by test suites, specimen builders (`build_specimen.jl`, `build_specimen_v3.jl`, `build_comprehensive_specimen_c.jl`), and `chat_test.jl`.
2. **Interactive REPL and Launcher (`boot.jl`, `bindboss.toml`, `src/install.json`)**: `bindboss.toml` verifies `julia --version`, executes first-run onboarding from `src/install.json` with persistent extraction, and launches the interactive `Brain >` command loop.
3. **Background Threads**:
   - `InputLedger.start_input_ledger_thread!` polls conversation entries via `_ledger_inner_loop` to update co-occurrence evidence.
   - `ChatterResiduals.start_chatter_residuals_thread!` polls fresh vote-swap records via `_residual_inner_loop` to remix donor actions.
   - `ImmuneThreadPool.create_immune_pool` spawns cost-balanced workers for immune scanning.
   - An idle slow timer (~120 seconds with 30-second jitter) invokes `ChatterMode.start_chatter_session!` when population meets `MIN_POPULATION_FOR_CHATTER`.

**End-to-End `/mission` Execution Flow:**
1. **Ingress and Safety**: Text or image binary enters `InputQueue.enqueue!`. `ImmuneSystem.immune_scan!` and `aiml_immune_gate` run on `ImmunePool` (`submit_and_wait!`) to detect AST anomalies, quarantine, or patch hostile inputs.
2. **Preprocessing**: `InputQueue.apply_inhibition_to_text` filters inhibited tokens. Synonym aliases rewrite to canonical verbs. If visual binary is detected (`detect_image_binary`), `ImageSDF.image_to_sdf_params` and `EyeSystem.process_visual_input` compute arousal-modulated attention and signal vectors. `InputDecomposer.decompose_input` splits compound utterances into `DecomposedSubSubject` units.
3. **Prediction and Scanning**: `ActionTonePredictor.predict_action_tone` modulates arousal and action weights. `FullLobeScanner.full_scan!` executes Pass 1 (primary gather and activate across lobes), Pass 2 (lobe cascade), and Pass 3 (Relational Fire attachment relay with independent `active_cap` and deduplication).
4. **Lobe Ranking and Dispatch**: `LobeOrchestrator.score_lobes` computes lobe curves and demotes `default` when any named lobe has `base_avg > 0.0`. `BrainStem.dispatch!` elects one winning lobe, increments `fire_count`, inhibits losers, propagates decayed activation (`0.6`) to connected lobes, and triggers periodic fire-count decay.
5. **Action, Arithmetic, and Modulation**: `HippocampalModulator.create_action_log!` queues `ENTRY_SURE`, `ENTRY_LOW_CONFIDENCE`, and `ENTRY_ADDITIVE` items. If `has_math_bindings` holds, `ArithmeticEngine.compute_arithmetic` evaluates chained expressions; otherwise `ActionEngine.compute_action` or `EphemeralAutomaton.run_for_action_family` executes and `assemble_output!` renders the response (or weak-signal teaching prompt when confidence is insufficient).
6. **Post-Turn Learning**: `AutoGrowth.accumulate_evidence!`, `AutoLinker.accumulate_link_evidence!`, `InverseSigil.add_concretes_from_bindings!`, `CoherenceField.compute_delta`, and `EphemeralAutomaton.record_phase!` update state asynchronously, and `CaveJournal` logs the cycle if active.

## 5. Core Data Models, Schemas, and State

### Core Type Definitions

```julia
# Core domain records across Lobe, LobeTable, BrainStem, InputQueue, InverseSigil, ChatterResiduals
mutable struct LobeRecord
    id::String; subject::String; name::String
    node_cap::Int; node_ids::Set{String}; connections::Set{String}
    fire_count::Int; inhibit_count::Int; subject_whitelist::Set{String}
end
mutable struct NodeRef        # stored in LobeTable CHUNK_NODES
    node_id::String; lobe_id::String
end
mutable struct LobeTableChunk
    name::String; entries::Dict{String, Any}
end
mutable struct LobeTableRecord
    lobe_id::String; chunks::Dict{String, LobeTableChunk} # nodes, json, drop, hopfield, meta
end
struct PropagationRecord
    source_lobe::String; target_lobe::String; confidence::Float64; timestamp::Float64
end
struct _ResidualActionItem
    action::String; negatives::Vector{String}; has_weight::Bool; weight::Float64
end
```

### Entity and State Summary

| Module | Types and Enums | Key Semantics and Invariants |
|---|---|---|
| Core Node Model (`README.md`, `src/GrugBot420.jl`, `threadC_v94_comprehensive_telemetry.json`) | Pattern Node (`voter` or `sigil`), Relational Attachment, `RelationalTriple` | Holds `pattern`, serialized `action_packet` (`action[neg1, neg2]^weight \| ...`), optional JSON payload, drop table, `strength` (strength `0` becomes a grave), `NONJITTER_TAG`, solidification at `STRENGTH_SOLIDIFY_THRESHOLD`, optional dead `hopfield_key`. Max 4 attachments per target node; both target and attached nodes must exist and not be graves. |
| `src/Lobe.jl`, `src/LobeTable.jl` | `LobeRecord`, `NodeRef`, `LobeTableChunk`, `LobeTableRecord` | Global `LOBE_REGISTRY` guarded by `LOBE_LOCK`. Hard limits: `20,000` nodes per lobe (`LOBE_NODE_CAP`), `64` lobes maximum. Five named chunks per lobe table: `CHUNK_NODES`, `json`, `drop`, `hopfield`, `meta`. |
| `src/BrainStem.jl` | `BrainStemState`, `DispatchResult`, `PropagationRecord` | Tracks `dispatch_count`, `last_winner_id`, `last_dispatch_t`, `is_dispatching`, and bounded `propagation_history` under `BRAINSTEM_LOCK`. |
| `src/InputQueue.jl` | `InputEntry`, `NegEntry`, `NegPairEntry` | Priority-ordered ingress queue, inhibited token set, and contextual synonym-pair blocklist (`_NEG_PAIRS` guarded by `_NEG_PAIRS_LOCK`). Pairs cannot be empty or identical; duplicates raise `InputQueueError`. |
| `src/FullLobeScanner.jl` | `LobeScanner`, `ActiveNodeSet`, `ScanResult`, `ScanPhase`, `PatternMatch`, `SemanticMatch`, `AbstractMatch` | Five-state lifecycle: `PHASE_INIT`, `PHASE_GATHER`, `PHASE_ACTIVATE`, `PHASE_CONTINUE`, `PHASE_DONE`. Bounded by `MAX_ACTIVE_NODES` and `MAX_THREADS`. |
| `src/HippocampalModulator.jl` | `ActionLog`, `ActionEntry`, `ActionLogStatus`, `ActionEntryType` | Entry statuses: `ENTRY_PENDING`, `ENTRY_EXECUTING`, `ENTRY_DONE`, `ENTRY_FAILED`. Entry classes: `ENTRY_SURE`, `ENTRY_LOW_CONFIDENCE`, `ENTRY_ADDITIVE`. |
| `src/InverseSigil.jl` | `ConcreteEntry`, `InverseEntry`, `GrowthRoute` | Maps abstract sigils to observed concrete tokens (`is_user_directive` flag, decayable observations) and routes growth by `magnet_strength` against `ROUTE_PETTY_THRESHOLD`. |
| `src/ChatterMode.jl`, `src/ChatterResiduals.jl` | `ChatterSession`, `ChatterNodeClone`, `ChatterLog`, `_ResidualActionItem` | Partnership groups persist with stable `group_id`; per-node neighbor cap rolled in `[8, 16]`, setting `UNLINKABLE` when full and clearing it upon member death. Residual ledger caps consumed `UInt64` hashes at `RESIDUAL_LEDGER_CAP`. |
| `src/GeometryKit.jl`, `src/EyeSystem.jl`, `src/ImageSDF.jl` | `SpaceName`, `GeometryConfig`, `EyeState`, `EdgeBlurParams`, `AttentionMap`, `SDFParams` | Four metric spaces: `SEMANTIC_SPACE`, `COHERENCE_SPACE`, `PHASE_SPACE`, `TONE_SPACE`. `SDFParams` converts visual input to signal vectors via `sdf_to_signal`. |
| `src/ImmuneSystem.jl`, `src/ImmuneThreadPool.jl` | `ImmuneLedger`, `HopfieldImmuneMemory`, `ImmunePool`, `ImmuneFuture`, `ImmuneWorkItem` | Tracks known AST signatures, quarantined inputs, and cost-weighted worker loads across the immune pool. |

### Specimen Persistence Schema (v2.4)

A specimen archive is a gzip-compressed JSON object capturing 21 state categories. Restoration **must** execute in strict dependency order to maintain referential integrity:

```text
1. id_counters -> 2. last_voters -> 3. verb_registry -> 4. thesaurus_seeds ->
5. lobes -> 6. lobe_tables -> 7. nodes -> 8. node_to_lobe_idx ->
9. hopfield_cache (compat) -> 10. rules -> 11. inhibitions ->
12. message_history (10,000 rolling window + permanent pinned memory) ->
13. arousal -> 14. eye_state -> 15. brainstem -> 16. attachments ->
17. trajectory -> 18. temporal_coherence -> 19. morph_cooldowns ->
20. immune_system -> 21. aiml_system
```

Each serialized attachment stores `target_id`, `node_id`, `pattern`, `signal`, and JIT-baked `base_confidence`. On load, missing `base_confidence` or `signal` fields are reconstructed from the pattern or SDF representation for backward compatibility.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

GrugBot420 does not expose an HTTP server or RPC daemon. Its external surface consists of an interactive REPL CLI (`Brain >` prompt), a Julia package API (`src/GrugBot420.jl` and submodules), and JSON plus gzip file protocols.

### Interactive CLI Command Reference

| Command | Arguments | Behavior |
|---|---|---|
| `/mission` | `text` or Base64 or hex image binary | Primary cognitive turn; returns reply plus optional debug telemetry block |
| `/wrong` | none | Decays strength via coinflip on only contributing nodes that fired last turn; `0` becomes grave |
| `/right` | none | 0.5-probability secondary strength reinforcement for contributing nodes (no double reward) |
| `/explicit` | `cmd [node_id] text` | Forces a specific command and optional node directly, bypassing stochastic voting |
| `/grow` | `json_packet` | Plants one or more nodes (`pattern`, `action_packet`, optional JSON data and drop table) |
| `/answer` | `[@lobe_id] [:mode] text` | Teaches unresolved queries; modes: `reason`, `explain`, `define`, `alert`, `comfort`, `math`, `multi`, `relate`, `proc`, `json` |
| `/define` | `word = definition` | Quick definition teaching shortcut surfaced on weak-signal fallback |
| `/addRule` | `rule_text [prob=0.0-1.0]` | Legacy orchestration rule registration with template tags and firing probability |
| `/pin` | `text` | Pins text to Deep Memory so it survives the 10,000-message rolling window |
| `/nodes`, `/status`, `/help` | none | Lists all nodes (ID, pattern, strength, neighbors, grave), full system health snapshot, or help text |
| `/arousal` | `0.0-1.0` | Sets `EyeSystem` arousal level; higher arousal tightens visual attention cutout |
| `/addVerb`, `/addRelationClass`, `/addSynonym`, `/listVerbs` | `verb class`, `name`, `canonical alias`, or none | Mutates or dumps the semantic verb registry and alias-to-canonical normalization map |
| `/newLobe`, `/connectLobes`, `/lobeGrow`, `/lobes` | `id subject`, `id_a id_b`, `lobe_id json`, or none | Creates subject lobes, wires bidirectional propagation links, grows into a lobe, or lists lobes |
| `/tableStatus`, `/tableMatch` | `lobe_id`, `lobe_id chunk pattern` | Inspects chunk sizes or activates entries (prefix match on `node_id`, token match otherwise) |
| `/thesaurus` | `w1 \| w2 [:: ctx1 :: ctx2]` | Computes overall, semantic, contextual, associative, and confidence percentages |
| `/nodeAttach`, `/imgnodeAttach`, `/nodeDetach`, `/attachments` | `target node pattern ...` or image URI with `w h` | Wires up to 4 text or image relay attachments with JIT confidence baking, detaches, or inspects |
| `/saveSpecimen`, `/loadSpecimen` | `file_path` | Writes or restores a full 21-category gzip-compressed JSON snapshot (`.specimen.gz` convention) |

### Key Julia Module API Signatures

| Module | Exported Entry Points and Signatures |
|---|---|
| `src/BrainStem.jl` | `dispatch!(input::String, ...)`, `propagate_signal!(winner_lobe_id::String, winner_confidence::Float64, registry::Dict, lock_obj::ReentrantLock)::Vector{PropagationRecord}`, `fire_lobe!`, `inhibit_lobe!`, `apply_fire_count_decay!`, `get_brainstem_status()::Dict`, `get_propagation_history(n::Int=10)::Vector` |
| `src/Lobe.jl`, `src/LobeTable.jl` | `create_lobe!(id::String, subject::String; node_cap::Int, subject_whitelist::Set, name::String)`, `add_node_to_lobe!`, `remove_node_from_lobe!`, `lobe_grow!`, `find_lobe_for_node`, `create_lobe_table!(lobe_id::String)`, `table_put!`, `table_get`, `table_get!`, `table_has`, `table_delete!` |
| `src/InputQueue.jl` | `enqueue!(text::String; priority::Int=0)`, `dequeue!()`, `add_inhibition!(word::String; reason::String="")`, `apply_inhibition_to_text(text::String)::Tuple`, `add_synonym_exception!(word::String, synonym::String; reason::String="", bidirectional::Bool=true)`, `is_synonym_blocked` |
| `src/FullLobeScanner.jl` | `set_query!`, `gather_candidates!`, `activate_candidates!`, `continue_scan!`, `full_scan!`, `can_aiml_respond`, `require_aiml_ready!` |
| `src/ArithmeticEngine.jl`, `src/ActionEngine.jl` | `compute_arithmetic`, `format_arithmetic_reply`, `has_math_bindings`, `compute_action`, `format_action_reply`, `register_action_callback!`, `has_action_callback` |
| `src/InverseSigil.jl` | `magnet_strength(entry::InverseEntry)::Float64`, `route_growth(entry::InverseEntry; sigil_class::Symbol=:macro, lobe_hint::String="")::GrowthRoute`, `add_concrete!`, `add_concretes_from_bindings!`, `feed_evidence!`, `dispatch_petty!`, `decay_concretes!` |
| `src/ChatterResiduals.jl`, `src/InputLedger.jl` | `start_chatter_residuals_thread!`, `stop_chatter_residuals_thread!`, `process_residual_batch!`, `serialize_chatter_residuals`, `deserialize_chatter_residuals!`, `start_input_ledger_thread!`, `stop_input_ledger_thread!`, `process_batch!`, `serialize_input_ledger`, `deserialize_input_ledger!` |
| `src/ImmuneSystem.jl`, `src/ImmuneThreadPool.jl` | `immune_scan!`, `immune_ast_signature`, `detect_funky`, `quarantine_input!`, `attempt_patch`, `aiml_immune_gate`, `create_immune_pool`, `submit_immune_work!`, `submit_and_wait!`, `restart_worker!`, `kill_immune_pool!` |

### Wire and Telemetry Formats
- **Node Packet JSON**: Requires `pattern` (string) and `action_packet` (pipe-delimited `action[neg1, neg2]^weight` grammar parsed by `_residual_parse_items` and formatted by `_residual_serialize_items` with weights rounded to 3 decimals).
- **Telemetry JSON (`threadC_v94_comprehensive_telemetry.json`)**: Records `initial_cfg`, `final_cfg_p1` (`lobe_rows`, `total_lobes`, `total_nodes`, `total_groups`, `sigil_node_count`, `total_sigils`), and per-turn entries (`you`, `raw_output`, `fired_node`, `node_lobe`, `node_pattern`, `node_strength`, `node_type`, `primary_action`, `confidence`, `n_voters`, `voter_ids`, `lobe_curve`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Three-Pass Scanning, Attachment Relay, and Sure-Basket Selection
`scan_and_expand` (implemented over `src/FullLobeScanner.jl` and `src/GrugBot420.jl`) evaluates candidate nodes in three sequential passes:
- **Pass 1 (Primary Scan)**: Multi-resolution scanners (`cheap_scan`, `medium_scan`, `high_res_scan`) gather and activate pattern and semantic matches across active lobes up to `MAX_ACTIVE_NODES`.
- **Pass 2 (Lobe Cascade)**: Expands activations across connected lobes and co-activation drop tables.
- **Pass 3 (Relational Fire Relay)**: Iterates every expanded node and triggers attached relay nodes via strength-biased coinflip using JIT-baked `base_confidence`. Text attachments bake confidence at `/nodeAttach` time using Jaccard token overlap plus strength bonus; image attachments use SDF signal similarity plus strength bonus. `CRYSTALIZE` attachments (manual or automatic at high relational truth and strength) bypass the coinflip deterministically and revert if strength drops. Relay outputs deduplicate against already-fired nodes under an independent `active_cap`.
- **Sure Basket Voting**: Votes within `0.05` of `max_confidence` enter the `SURE` basket (`ENTRY_SURE`); remaining candidates enter `UNSURE` (`ENTRY_LOW_CONFIDENCE`) as optional coinflip side-features.

### 2. Lobe Curve Scoring, Default Demotion, and BrainStem Dispatch
`src/LobeOrchestrator.jl` ranks candidate lobes via the nonlinear lobe curve `score = sqrt(base) * top^2`, tracking `hard_votes` per lobe. **Default-lobe demotion (BUG-2v2)**: whenever any named lobe yields `base_avg > 0.0`, the `default` lobe is demoted so domain-specific lobes win marginal matches rather than losing to generic nodes.

```julia
# Deterministic BrainStem dispatch and lateral signal propagation (src/BrainStem.jl)
function dispatch_turn(input, lobe_scores, registry, lock_obj)
    winner_id, winner_conf = select_winning_lobe(lobe_scores) # demotes "default" if named base_avg > 0
    fire_lobe!(winner_id, registry, lock_obj)
    for lid in keys(registry)
        lid != winner_id && inhibit_lobe!(lid, registry, lock_obj)
    end
    propagations = PropagationRecord[]
    if winner_conf > 0.0
        decayed = winner_conf * PROPAGATION_DECAY             # 0.6 per hop
        for neighbor_id in registry[winner_id].connections
            push!(propagations, PropagationRecord(winner_id, neighbor_id, decayed, time()))
        end
    end
    BRAINSTEM_STATE.dispatch_count += 1
    if mod(BRAINSTEM_STATE.dispatch_count, FIRE_COUNT_DECAY_INTERVAL) == 0
        apply_fire_count_decay!(registry, lock_obj)           # max(0, floor(Int, count * factor))
    end
    return DispatchResult(winner_id, winner_conf, propagations)
end
```

### 3. Decoherence Controls, Cross-Task Arithmetic, and Memory-Pull Policy
Five invariants prevent response decoherence (documented as v7.24 fixes in `README.md` and confirmed in telemetry):
- **Cross-Task Sigil Promotion (BUG-5)**: Arithmetic sigil promotion bindings pass across `@spawn` task boundaries via module-level `Ref` cells protected by `ReentrantLock` rather than task-local storage, enabling chained evaluations (`calculate ten plus five plus seven` produces `10+5=15, 15+7=22`).
- **Persona Isolation (BUG-6)**: The opening sentence of `system_prompt` serves strictly as an internal tonal frame and is never leaked into user-visible speech.
- **Verbatim Voice Prose (BUG-7)**: Authored `voice_body` claims bypass synonym word-swapping and clause reordering.
- **Circular Triple Suppression (BUG-8)**: Support text filters out circular pattern-token triples that echo the input pattern.
- **Memory-Pull Gating**: Fresh Memory entries (filtered by intensity threshold) are withheld (`pull_fresh=false`) unless the winning node explicitly requests conversational context; Deep Memory (pinned entries) persists independently across the 10,000-message rolling buffer.

### 4. Idle Vote-Swap Chatter and Crossover Markov Residuals
After ~120 seconds of inactivity (30-second jitter), `src/ChatterMode.jl` runs an idle cycle:
- **Cursor Walk**: Advances `CHATTER_CURSOR` from the front of the node ID list, sampling 100 to 400 nodes (`CHATTER_GROUP_SAMPLE_MIN` to `CHATTER_GROUP_SAMPLE_MAX`), performing at most one vote swap per node subject to a 1-hour vote-swap cooldown (distinct from the 24-hour pattern-morph cooldown in `MORPH_COOLDOWN_MAP`).
- **Semantic Swap Gates**: Receiver and donor must share an action family (`ASSERT`, `ESCALATE`, `NEGATE`, `QUERY`, `COMMAND`), the donor action must not already exist in the receiver's vote list or negatives, and the semantic-intensity coinflip bias is clamped at `0.85`. Donor weights are jittered on transfer (a missing weight receives a small weight on coinflip), and strong but low-confidence donors override `NONJITTER_TAG` so uncertain votes do not ossify.
- **Residual Markov Remixing (`src/ChatterResiduals.jl`)**: A background thread scans unconsumed swaps deduplicated by `_swap_hash(session_id, node_id, donor_id)`. Passing residuals remix the stolen donor action name with the receiver's full action vocabulary using a two-strand bigram Markov walk (`_walk_crossover_markov`), falling back to `_prefix_splice_fallback` if remixing stalls:

```julia
# Two-strand crossover Markov action remixing (src/ChatterResiduals.jl)
function remix_action(donor_action::String, receiver_actions::Vector{String}, max_len::Int=4)
    strand_a = _tokenize_action(donor_action)
    isempty(strand_a) && return donor_action
    recv_seqs = filter(!isempty, [_tokenize_action(a) for a in receiver_actions])
    bigram_a = _build_bigram_table([strand_a])
    bigram_b = _build_bigram_table(recv_seqs)
    in_a = true
    out = [strand_a[1]]
    while length(out) < max_len
        if rand() < MARKOV_CROSSOVER_RATE
            in_a = !in_a
        end
        table = in_a ? bigram_a : bigram_b
        nexts = get(table, out[end], String[])
        isempty(nexts) && break
        push!(out, rand(nexts))
    end
    return length(out) > 1 ? join(out, "_") : _prefix_splice_fallback(donor_action, receiver_actions)
end
```

### 5. Autonomous Growth, Auto-Linking, and Inverse-Sigil Routing
- **Evidence Accumulation (`src/AutoGrowth.jl`, `src/AutoLinker.jl`)**: Turn evidence and `InputLedger` co-occurrences accumulate with half-life decay (`EVIDENCE_DECAY_HALFLIFE`, `LINK_DECAY_HALFLIFE`) up to `EVIDENCE_CAP` and `LINK_EVIDENCE_CAP`. Once floors (`EVIDENCE_FLOOR`, `EVIDENCE_FREQUENCY_FLOOR`, `LINK_EVIDENCE_FLOOR`, `SAME_LOBE_EVIDENCE_FLOOR`) are met, stochastic coinflips capped at `GROWTH_COINFLIP_CAP` and `LINK_COINFLIP_CAP` grow new nodes or create links (applying `CROSS_LOBE_BONUS` and `SAME_LOBE_PENALTY`, limited by `MAX_LINK_PER_TURN`). `check_curiosity_overflow` triggers exploration when semantic gaps exceed `SEMANTIC_GAP_THRESHOLD`.
- **Inverse-Sigil Magnetism (`src/InverseSigil.jl`)**: `add_concretes_from_bindings!` and `user_add_concrete!` record concrete tokens bound to sigils. `route_growth` computes `magnet_strength(entry)`: values below `ROUTE_PETTY_THRESHOLD` return `GrowthRoute(:none, GOVERNANCE_DATA, ...)`, while qualifying entries classify petty growth (`_classify_petty`) and dispatch via `dispatch_petty!` or `feed_evidence!`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Tunable Configuration and Constants

| Parameter or Config | Module | Role and Observed Value |
|---|---|---|
| `PROPAGATION_DECAY` | `src/BrainStem.jl` | Lateral signal decay per connected-lobe hop (`0.6`) |
| `FIRE_COUNT_DECAY_INTERVAL`, `FIRE_COUNT_DECAY_FACTOR` | `src/BrainStem.jl` | Periodic decay cadence and multiplier preventing lobe starvation |
| `LOBE_NODE_CAP`, max lobes | `src/Lobe.jl`, `README.md` | `20,000` nodes per lobe; `64` lobes maximum |
| `MAX_ACTIVE_NODES`, `MAX_THREADS`, `CONFIDENT_THRESHOLD` | `src/FullLobeScanner.jl` | Concurrency, active capacity, and confidence gate for scanner |
| `STRENGTH_SOLIDIFY_THRESHOLD`, `NONJITTER_TAG` | `src/GrugBot420.jl` | Solidification threshold and jitter-exemption marker |
| `IDLE_THRESHOLD_SECONDS`, `MIN_POPULATION_FOR_CHATTER` | `src/ChatterMode.jl` | Idle cadence (~120s with 30s jitter) and minimum chatter population |
| `CHATTER_GROUP_SAMPLE_MIN`, `CHATTER_GROUP_SAMPLE_MAX` | `src/ChatterMode.jl` | Per-cycle cursor batch bounds (`100` to `400` nodes) |
| `RESIDUAL_LEDGER_CAP`, `MARKOV_CROSSOVER_RATE` | `src/ChatterResiduals.jl` | Residual swap hash cap and strand-switching probability |
| `LEDGER_CAP` | `src/InputLedger.jl` | Max consumed message hashes before random eviction |
| `EVIDENCE_FLOOR`, `EVIDENCE_SCALE`, `GROWTH_COINFLIP_CAP`, `EVIDENCE_DECAY_HALFLIFE` | `src/AutoGrowth.jl` | Thresholds and decay governing autonomous node creation |
| `LINK_EVIDENCE_FLOOR`, `CROSS_LOBE_BONUS`, `SAME_LOBE_PENALTY`, `MAX_LINK_PER_TURN` | `src/AutoLinker.jl` | Cross-lobe preference and per-turn auto-linking caps |
| `AIML_MATURITY_THRESHOLD` | `src/ImmuneSystem.jl` | Minimum specimen maturity for AIML immune gate |
| `CoherenceFieldConfig`, `GeometryConfig`, `DecomposerConfig` | `src/CoherenceField.jl`, `src/GeometryKit.jl`, `src/InputDecomposer.jl` | Runtime mutable configuration structs with snapshot and reset APIs |
| Default synonym exceptions | `src/InputQueue.jl` | Seeded by `_seed_default_synonym_exceptions!`: `deep` vs `abyss`, `keep` vs `store`, `time` vs `epoch`, `effect` vs `result` |

### Error Taxonomy and Edge Cases
- **Structured Exceptions**: Each subsystem defines typed `<: Exception` structs carrying message and context: `BrainStemError`, `LobeError`, `LobeTableError`, `InputQueueError`, `InputLedgerError`, `ChatterResidualError`, `FullLobeScanError`, `NoMatchFoundError`, `CoherenceFieldError`, `AutomatonError`, `AutomatonRuleError`, `ImmuneError`, plus seven pool failures in `src/ImmuneThreadPool.jl` (`ImmuneWorkerDiedError`, `ImmunePoolOverloadError`, `ImmunePoolDeadError`, `ImmuneWorkerBalancerError`, `ImmuneRateLimitExhaustedError`, `ImmuneTripwireTriggeredError`, `ImmunePriorityInversionError`).
- **Boundary Handling**:
  - Empty IDs, non-positive counts (`get_propagation_history(n <= 0)`, `node_cap <= 0`), identical word-synonym pairs, or duplicate registrations throw domain errors rather than failing silently.
  - `propagate_signal!` returns an empty `PropagationRecord[]` when `winner_confidence <= 0.0`.
  - `InputLedger.mark_consumed!` evicts a random consumed hash once `length(_LEDGER) >= LEDGER_CAP` to prevent unbounded growth (worst case: re-digesting one old message).
  - All shared registries (`LOBE_REGISTRY`, `BRAINSTEM_STATE`, `_NEG_PAIRS`, `_LEDGER`, `_RESIDUAL_LEDGER`, `MORPH_COOLDOWN_MAP`) serialize mutations via `ReentrantLock`.
  - Worker crashes in `ImmuneThreadPool` are recoverable via `restart_worker!`.
  - Weak-signal turns (`confidence == 0.0` or unresolved strain) avoid hallucinating and emit an explicit teaching prompt specifying `/answer` modes and `/define`.

### Packaging and Deployment
- `bindboss.toml` packages the executable launcher (`name = "grugbot420"`), verifies `julia --version` (directing missing installs to `https://julialang.org/downloads/`), persists extracted assets, and runs onboarding defined in `src/install.json`.
- Linux server deployment instructions reside in `Debian_Deploy.md`; automated CI testing and documentation publishing are defined in `.github/workflows/CI.yml` and `.github/workflows/Documentation.yml`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Instantiate Julia dependencies and run the package test suite
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'

# Boot the interactive engine or construct domain specimens
julia --project=. boot.jl
julia --project=. build_specimen.jl
julia --project=. build_specimen_v3.jl
julia --project=. build_comprehensive_specimen_c.jl

# Run conversational integration tests and Python audit helpers
julia --project=. chat_test.jl
python3 chat_test_runner.py
python3 audit_thesaurus.py
python3 audit_remaining.py
```

### Ordered Reimplementation Steps
1. **Foundation Primitives (`src/GrugBot420.jl`, `src/InputQueue.jl`, `src/InputDecomposer.jl`)**: Implement `@coinflip`, `bias`, node strength solidification, `NONJITTER_TAG`, priority queue, Negative Thesaurus inhibition, default synonym exceptions, and compound query chunking.
2. **Partitioned Storage (`src/Lobe.jl`, `src/LobeTable.jl`)**: Implement thread-safe `LobeRecord` registries (20,000-node and 64-lobe caps) and five-chunk per-lobe hash tables (`CHUNK_NODES`, `json`, `drop`, `hopfield`, `meta`).
3. **Scanning, Ranking, and Dispatch (`src/FullLobeScanner.jl`, `src/LobeOrchestrator.jl`, `src/BrainStem.jl`)**: Build the 5-phase bounded scanner, 3-pass expansion with JIT-baked attachment relays (max 4 per node), lobe curve `sqrt(base) * top^2` with default demotion, single-winner `dispatch!`, `0.6` lateral propagation, and periodic fire-count decay.
4. **Execution, Perception, and Modulation (`src/ArithmeticEngine.jl`, `src/ActionEngine.jl`, `src/ActionTonePredictor.jl`, `src/HippocampalModulator.jl`, `src/EphemeralAutomaton.jl`, `src/EyeSystem.jl`, `src/ImageSDF.jl`, `src/CoherenceField.jl`, `src/GeometryKit.jl`)**: Implement `Ref` plus `ReentrantLock` cross-task arithmetic bindings, action callbacks, Sure Basket modulation, four-space geometry, arousal-gated visual cutouts, and `KernelAbstractions` SDF signals.
5. **Immunity and Journaling (`src/ImmuneSystem.jl`, `src/ImmuneThreadPool.jl`, `src/CaveJournal.jl`)**: Add AST-signature scanning, quarantine and patching, cost-weighted restartable worker pool, and timestamped logging.
6. **Autonomous Learning and Chatter (`src/AutoGrowth.jl`, `src/AutoLinker.jl`, `src/InverseSigil.jl`, `src/InputLedger.jl`, `src/ChatterMode.jl`, `src/ChatterResiduals.jl`)**: Implement decaying evidence accumulators, inverse-sigil magnetism routing, bounded-memory input ledger thread, idle cursor-based vote swapping with 1-hour cooldowns, and crossover bigram Markov remixing.
7. **CLI REPL and v2.4 Specimen Persistence (`boot.jl`, `bindboss.toml`, `src/install.json`)**: Wire all REPL slash commands, debug telemetry formatting, and strict 21-category `.specimen.gz` serialization and restoration via `gzip` and `gunzip` pipes.

### Grounded Source Provenance
- **Manifests and Configs**: `Project.toml`, `docs/Project.toml`, `bindboss.toml`, `src/install.json`, `threadC_v94_comprehensive_telemetry.json`.
- **Core Julia Source Modules**: `src/GrugBot420.jl`, `src/ActionEngine.jl`, `src/ActionTonePredictor.jl`, `src/ArithmeticEngine.jl`, `src/AutoGrowth.jl`, `src/AutoLinker.jl`, `src/BrainStem.jl`, `src/CaveJournal.jl`, `src/ChatterMode.jl`, `src/ChatterResiduals.jl`, `src/CoherenceField.jl`, `src/EphemeralAutomaton.jl`, `src/EyeSystem.jl`, `src/FullLobeScanner.jl`, `src/GeometryKit.jl`, `src/HippocampalModulator.jl`, `src/ImageSDF.jl`, `src/ImmuneSystem.jl`, `src/ImmuneThreadPool.jl`, `src/InputDecomposer.jl`, `src/InputLedger.jl`, `src/InputQueue.jl`, `src/InverseSigil.jl`, `src/Lobe.jl`, `src/LobeOrchestrator.jl`, `src/LobeTable.jl`.
- **Scripts, Docs, and Workflows**: `boot.jl`, `build_specimen.jl`, `build_specimen_v3.jl`, `build_comprehensive_specimen_c.jl`, `specimen_v3_nodes.jl`, `chat_test.jl`, `chat_test_runner.py`, `audit_remaining.py`, `audit_thesaurus.py`, `specimen_hacker_log_90s.html`, `README.md`, `DESIGN.md`, `PHILOSOPHY.md`, `HOW_GRUG_ANSWERS_QUESTIONS.md`, `SPECIMEN_GUIDE.md`, `SPECIMEN_IO_GUIDE.md`, `SPECIMEN_README.md`, `Debian_Deploy.md`, `docs/AIML_COMMANDS.md`, `docs/node_schema_audit.md`, `docs/src/architecture.md`, `docs/src/api.md`, `docs/src/cli.md`, `docs/src/index.md`, `wiki-content/Architecture-Overview.md`, `wiki-content/Specimen-Persistence.md`, `.github/workflows/CI.yml`, `.github/workflows/Documentation.yml`.
- **Key Verified Symbols**: `BrainStem`, `BrainStemState`, `DispatchResult`, `PropagationRecord`, `dispatch!`, `propagate_signal!`, `fire_lobe!`, `inhibit_lobe!`, `apply_fire_count_decay!`, `Lobe`, `LobeRecord`, `create_lobe!`, `lobe_grow!`, `LobeTable`, `NodeRef`, `LobeTableChunk`, `LobeTableRecord`, `table_put!`, `table_get`, `InputQueue`, `InputEntry`, `NegEntry`, `NegPairEntry`, `enqueue!`, `add_inhibition!`, `add_synonym_exception!`, `_seed_default_synonym_exceptions!`, `InputLedger`, `_entry_hash`, `mark_consumed!`, `start_input_ledger_thread!`, `InverseSigil`, `ConcreteEntry`, `InverseEntry`, `GrowthRoute`, `magnet_strength`, `route_growth`, `dispatch_petty!`, `ChatterResiduals`, `_ResidualActionItem`, `_residual_parse_items`, `_residual_serialize_items`, `_walk_crossover_markov`, `_prefix_splice_fallback`, `start_chatter_residuals_thread!`.