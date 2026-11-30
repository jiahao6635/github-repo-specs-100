# CherryGarcia-code/vis_detect_analysis_Sep2025 — Reimplementation Specification

- **Rank**: 96
- **Repository**: `CherryGarcia-code/vis_detect_analysis_Sep2025`
- **URL**: https://github.com/CherryGarcia-code/vis_detect_analysis_Sep2025
- **Commit / Snapshot**: `caa377d63c954493e34f6a6d329ca9471c7d1aa1` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`vis_detect_analysis_Sep2025` is a scientific neuroscience data-processing and analysis platform investigating cortico-basal ganglia neural dynamics in the medial striatum of mice performing the Orsoloic et al. 2021 visual change-detection (DMDM) task. Subjects learn to reduce impulsive licking while increasing perceptual sensitivity to drifting-grating temporal frequency (TF) speed changes across chronic multi-day Neuropixels 2.0 4-shank recordings, paired with SNr and GPe optogenetic tagging (500 post-session 10 ms blue light pulses), NI-DAQ event streams, and face, pupil, and body video.

**Core Capabilities:**
- Ingestion of MATLAB session structures into Python `Session`, `Trial`, and `Cluster` pickle objects.
- Behavioral Signal Detection Theory (SDT) analysis, learning curves (`d'`), drift-diffusion modeling (`pyddm`), and HMM behavioral state inference (Balanced, Impulsive, Disengaged).
- Technical quality control across SpikeGLX metadata durations, photodiode-FSM alignment, video frame offsets, unit quality profiles, and grand unit-label table contracts.
- Single-unit TF noise-pulse responsiveness extraction, trace caching, waveform cell-type labeling, and population coding direction dynamics.
- Chronic cross-day unit tracking via UnitMatch, DeepUnitMatch (`SpatioTemporalCNN_V2`), and DANT, plus longitudinal grand table aggregation and ISI and waveform tracking validation.

**Explicit Scope and Non-Goals:**
- Batch offline scientific computation and figure generation only; no web service, HTTP API, or real-time hardware acquisition loop.
- Active in-place architectural refactor (`docs/ARCHITECTURE.md`, `docs/REFACTOR_PLAN.md`) is strictly behavior-preserving, governed by the numerical regression oracle in `refactor_baseline/README.md`.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly Python 3.10 (with supporting Jupyter notebooks, MATLAB preprocessing scripts, Bash and PowerShell utilities) packaged as an editable setuptools library (`visdetect`, version `0.0.0`, MIT license) via `setup.py` and `setup.cfg`. Two Conda environments isolate general ephys analysis (`environment.yml`, env `copilot_ephys`) from UnitMatch tracking (`environment_unitmatch.yml`, env `unitmatch_env`). Both pin `python=3.10` and `numpy<2`.

| Package | Version or Pin | Source | Role |
|---|---|---|---|
| `python` | `3.10` | `environment.yml`, `environment_unitmatch.yml` | Core runtime |
| `numpy` | `<2` | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | Array math, spike trains, waveform tensors |
| `scipy` | unpinned | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | Signal detrending, Gaussian smoothing, KS tests, SEM, Euclidean distance |
| `pandas` | unpinned | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | Manifests, longitudinal tables, CSV and TSV serialization |
| `matplotlib`, `seaborn` | unpinned | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | Diagnostic QC plots, learning curves, validation figures |
| `scikit-learn` | unpinned | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | ROC AUC (`roc_auc_score`), population decoding |
| `pyddm` | `==0.9.0` | `setup.cfg` | Drift-diffusion behavioral modeling (`slow` pytest marker) |
| `brainglobe-atlasapi` | unpinned | `setup.cfg` | Anatomical atlas registration support |
| `pyyaml` | unpinned | `setup.cfg` | Loading `config/qc_profiles.yml` and `config/unitmatch_sessions.yml` |
| `h5py` | unpinned | `environment.yml`, `environment_unitmatch.yml` | HDF5 and MATLAB v7.3 reading |
| `tqdm` | unpinned | `setup.cfg`, `environment.yml`, `environment_unitmatch.yml` | Progress bars (with fallback shims in batch scripts) |
| `UnitMatchPy`, `mtscomp`, `joblib`, `tk` | unpinned | `environment_unitmatch.yml` | Cross-day UnitMatch tracking, compressed binaries, parallelism, GUI |
| `torch` | unpinned | `scripts/analysis/run_deep_unitmatch.py` | PyTorch inference for `SpatioTemporalCNN_V2` |
| `pytest`, `jupyter`, `ipykernel` | unpinned | `environment.yml`, `environment_unitmatch.yml` | Automated unit test suite and notebook execution |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a layered architecture documented in `docs/ARCHITECTURE.md` enforcing one-directional dependency flow: operational scripts depend on analysis pipelines and the installable `visdetect` library (`package_dir = src` in `setup.cfg`), while `visdetect` never imports from scripts.

| File or Module Group | Grounded Paths | Responsibilities |
|---|---|---|
| Packaging and Envs | `setup.py`, `setup.cfg`, `environment.yml`, `environment_unitmatch.yml`, `conftest.py`, `.claude/settings.json` | Editable install configuration, pytest settings (`testpaths = tests`), dual Conda definitions, safety hooks |
| Core Library Facade | `src/visdetect/__init__.py`, `src/visdetect/README.md`, `src/visdetect/analysis/spectrum_stats.py` | Public exports (`Session`, `Trial`, `Cluster`, MATLAB IO helpers) and spectrum statistics; exposes internal submodules `visdetect.core.session`, `visdetect.core.io`, `visdetect.analysis.config`, `visdetect.analysis.constants`, `visdetect.analysis.tf_pulse`, `visdetect.analysis.behavior`, `visdetect.analysis.align`, `visdetect.suite.config`, `visdetect.suite.unit_table_schema` |
| Configuration Profiles | `config/qc_profiles.yml`, `config/unitmatch_sessions.yml`, `scripts/tracking_dant/settings_bg046.json` | Single-unit QC threshold presets, UnitMatch waveform and matching parameters, DANT tracker hyperparameters |
| Top-Level Ops Scripts | `scripts/__init__.py`, `scripts/extract_tf_pulse_times.py`, `scripts/rebuild_tf_cache.py`, `scripts/inspect_match_table.py`, `scripts/inspect_ni_events.py`, `scripts/check_scripts.py`, `scripts/check_unitmatch_shapes.py`, `scripts/update_analysis_imports.py` | Parallel TF pulse extraction and NPZ cache rebuilding, match-table and NI-event inspection, shape and script sanity checks, import migration utility |
| Session and Unit QC | `scripts/QC_CHECKS/audit_unit_table.py`, `scripts/QC_CHECKS/check_alignment_times.py`, `scripts/QC_CHECKS/check_change_nan_outcomes.py`, `scripts/QC_CHECKS/check_kilosort4_counts.py`, `scripts/QC_CHECKS/diagnostic_waveform_checks.py`, `scripts/QC_CHECKS/inspect_session.py`, `scripts/QC_CHECKS/validate_unitmatch_results.py` | Unit-table schema auditing, alignment and NaN-outcome checks, Kilosort4 counts, waveform diagnostics, session JSON summaries, ISI and waveform tracking validation |
| Hardware Sync QC | `scripts/QC_technical/analyze_video_frame_offset.py`, `scripts/QC_technical/validate_metadata_duration.py`, `scripts/QC_technical/validate_photodiode_sync.py` | Video metadata frame-offset trimming, SpikeGLX NI-DAQ vs. IMEC duration checks, photodiode-to-FSM synchronization metrics and plots |
| Longitudinal and Neural Analysis | `scripts/analysis/build_longitudinal_table.py`, `scripts/analysis/build_waveform_celltype_labels.py`, `scripts/analysis/check_fa_timing.py`, `scripts/analysis/coding_direction_stub.py`, `scripts/analysis/fix_unitmatch_cluster_group.py`, `scripts/analysis/inspect_counts.py`, `scripts/analysis/inspect_fa_types.py`, `scripts/analysis/plot_learning_curve.py`, `scripts/analysis/prep_unitmatch_full_trial_waveforms.py`, `scripts/analysis/run_deep_unitmatch.py`, `scripts/analysis/run_population_dynamics.py`, `scripts/analysis/run_unitmatch_pipeline.py`, `scripts/tf_responsiveness/state_conditioned/spectrum_vs_classes.py` | Full-trial waveform extraction, LF `cluster_group.tsv` curation, sliding-window UnitMatch, DeepUnitMatch CNN matching, grand longitudinal table assembly, waveform cell-type labeling, learning curve plots, FA inspection, population coding direction, state-conditioned TF spectrum classification |
| Tests, Notebooks, Docs, Oracle | `tests/test_align.py`, `tests/test_behavior.py`, `tests/test_coding_direction.py`, `tests/test_hmm_confidence.py`, `tests/test_hmm_cv_selection.py`, `tests/test_hmm_labels_explicit.py`, `tests/test_hmm_lapse.py`, `tests/test_hmm_smoke.py`, `tests/test_hmm_validation.py`, `notebooks/UnitMatch_QC_Analysis.ipynb`, `refactor_baseline/README.md`, `FIGURES/tf_glm_bg046/README_transient_sustained_TF_cells.md`, `docs/ARCHITECTURE.md`, `docs/DOCUMENTATION_INDEX.md` | Automated unit and HMM validation tests, interactive QC notebook, regression parity oracle, TF GLM CSV and stats artifacts, architectural and scientific manuals |

## 4. Entry Points and Execution Flow

There is no daemon or server entry point. Execution enters either through library imports from `src/visdetect/__init__.py` or standalone CLI Python scripts invoked via `python` (or `py` on Windows).

### Primary Library Entry Point (`src/visdetect/__init__.py`)
Re-exports six core symbols (`__all__`): `Session`, `Trial`, `Cluster` (from `visdetect.core.session`), and `load_mat_file_to_session`, `parse_good_cluster_ids`, `mat_struct_to_dict` (from `visdetect.core.io`). Downstream scripts also import `load_session` and `session_summary` (`visdetect.core.session`), manifest and path resolvers (`visdetect.analysis.config`), `TF_PULSE_TRACE_PRE` (`visdetect.analysis.constants`), TF pulse extractors (`visdetect.analysis.tf_pulse`), behavioral metrics (`visdetect.analysis.behavior`), event alignment (`visdetect.analysis.align`), and unit-table contract definitions (`visdetect.suite.config`, `visdetect.suite.unit_table_schema`).

### End-to-End Execution Pipeline
1. **Data Ingestion and Technical QC**: Raw MATLAB structures (`NPX_probes`, `NI_events`, `behav_data`, `SessionSettings`, `ComputerSettings`) are converted to pickled `Session` files (`{SUBJECT}_{DDMMYYYY}.pkl`). Operators run `scripts/QC_technical/validate_metadata_duration.py`, `scripts/QC_technical/validate_photodiode_sync.py`, `scripts/QC_technical/analyze_video_frame_offset.py`, and `scripts/QC_CHECKS/inspect_session.py` to verify temporal alignment, SpikeGLX duration parity, and cluster spike distributions.
2. **TF Pulse Extraction and Caching**: `scripts/extract_tf_pulse_times.py` reads the staging manifest (`STAGING_MANIFEST_PATH`), spawns a `ProcessPoolExecutor`, loads each `.pkl` via `_resolve_pkl_path` and `load_session`, extracts fast and slow TF pulses via `_collect_pulses`, and writes NaN-padded CSVs. `scripts/rebuild_tf_cache.py` builds per-session NPZ trace caches in `TF_TRACES_DIR` via `collect_tf_pulse_traces`.
3. **Behavioral and Population Dynamics**: `scripts/analysis/plot_learning_curve.py` plots chronological `d_prime` curves by learning stage. `scripts/analysis/run_population_dynamics.py` loads a session, computes rolling behavioral states via `compute_rolling_performance`, aligns spikes with `visdetect.analysis.align`, and computes Hit vs. Miss coding directions across Balanced, Impulsive, and Disengaged states. `scripts/analysis/coding_direction_stub.py` defines `compute_cd_vector` for pre-lick FA vs. Hit separation.
4. **Cross-Day Unit Tracking and Longitudinal Aggregation**: `scripts/analysis/prep_unitmatch_full_trial_waveforms.py` extracts `Unit{id}_RawSpikes.npy` and writes curated LF-terminated `cluster_group.tsv` (also repairable via `scripts/analysis/fix_unitmatch_cluster_group.py`). Tracking runs via `scripts/analysis/run_unitmatch_pipeline.py` (sliding-window UnitMatch), `scripts/analysis/run_deep_unitmatch.py` (consecutive-pair `SpatioTemporalCNN_V2`), or DANT (`scripts/tracking_dant/settings_bg046.json`). `scripts/QC_CHECKS/validate_unitmatch_results.py` evaluates cross-day ISI and waveform stability. Finally, `scripts/analysis/build_waveform_celltype_labels.py` labels unit waveforms, `scripts/analysis/build_longitudinal_table.py` builds the grand longitudinal table (`build_grand_table`), and `scripts/QC_CHECKS/audit_unit_table.py` audits input availability and contract columns.

## 5. Core Data Models, Schemas, and State

### Domain Entities (`visdetect.core.session`, `visdetect.core.io`)

```python
# Core in-memory session model (serialized per session as {SUBJECT}_{DDMMYYYY}.pkl)
class Session:
    subject: str                       # e.g. "BG_046"
    session_name: str                  # canonical 8-char zero-padded "DDMMYYYY"
    clusters: list[Cluster]            # sorted neural units
    good_cluster_ids: list[int] | None # parsed Kilosort/Phy good IDs (fallback: all clusters)
    trials: list[Trial]                # ordered behavioral trials
    ni_events: dict[str, np.ndarray | list]  # stimulus, lick, valve, photodiode, FSM times

class Cluster:
    cluster_id: int
    spike_times: np.ndarray            # 1D float seconds; sorted spike timestamps
    # quality attribute lookup order: "quality", "cluster_quality", "quality_label", "unit_quality"

class Trial:
    ITI: float | tuple[float, float]   # inter-trial interval prior to Baseline_ON
    change_size: float                 # 1.0 (catch) or {1.25, 1.35, 1.5, 2.0, 4.0} Hz (go)
    outcome: str                       # raw software label: "Hit", "Miss", "FA", "Ref", "Abort"
    reaction_time: float | None        # lick latency relative to change (reward window <= 2.15 s)
```

### Critical State Invariants
- **Canonical Session Identifiers**: Session dates use 8-character zero-padded `DDMMYYYY` strings (`str(session_name).zfill(8)` or `canonical_session_id`). Casting to `int` drops leading zeros for days 1–9, and lexicographical string sorting orders by day-of-month rather than chronologically. All multi-session loops must sort via `chronological_sort` or `pd.to_datetime(date_str, format="%d%m%Y")`.
- **SDT Trial Outcome Mapping**: Raw behavioral software labels any post-change lick `"Hit"` regardless of trial type. Analysis must remap outcomes using `change_size`: Go (`change_size > 1`) + lick = **True Hit**; Go + no lick = **True Miss**; Catch (`change_size == 1`) + lick = **True FA**; Catch + no lick = **True CR**. Raw software `"FA"` (early anticipatory lick) and `"Ref"` (reflex lick) are strictly excluded from SDT `d'` calculations.
- **Grand Unit-Label Table Contract** (`scripts/QC_CHECKS/audit_unit_table.py`): Validated against `CONTRACT_COLUMNS` and `KEY_COLUMNS` (`visdetect.suite.unit_table_schema`), integrating GLT (`GLT_PATH`), waveform labels (`WAVEFORM_LABELS_PATH`), lick responsiveness (`LICK_DIR`), and detrended TF responsiveness and tier classification CSVs (`tf_responsiveness_detrended.csv`, `tf_cell_classification_detrended.csv` in `CACHE_DIR`).

### Configuration Schemas

**Single-Unit QC Profiles (`config/qc_profiles.yml`):**

| Profile | `require_good_cluster` | `min_total_spikes` | `min_mean_rate_hz` | `max_isi_viol_frac` | `min_median_spikes_per_trial` | `max_median_spikes_per_trial` |
|---|---|---|---|---|---|---|
| `default` | `true` | `500` | `0.1` | `0.2` | `0.1` | `null` |
| `qc_only` | `true` | `500` | `0.1` | `0.2` | `0.0` | `null` |
| `striatal_strict` | `true` | `1200` | `0.1` | `0.03` | `0.1` | `null` |
| `striatal_lenient` | `true` | `800` | `0.05` | `0.08` | `0.05` | `null` |

**UnitMatch Session Configuration (`config/unitmatch_sessions.yml`):**
- `sessions[]`: list of `{path, name, session_pkl, raw_ap, note}`.
- `waveform_config`: `source` (`kilosort`, `bombcell`, or `both`), `use_iti` (`false`), `iti_method` (`trial_field`, `trial_boundaries`, or `fallback`), `fallback_window: [1.0, 3.0]`, `min_iti_duration: 0.5`, `iti_window_mode: uniform` (`max_iti_windows: 50`), `compare_sources: true`, `max_spikes_per_unit: 100`, `min_spikes_per_unit: 80`, `min_spikes_per_half: 25`, `show_progress: true`, `cache_waveforms: true`, `iti_cache_dir`.
- `spatial_constraints`: `max_cross_shank_distance_um: 350`.
- `matching_params`: `prob_threshold: 0.5`, `check_neighboring_recordings: true`, `allow_disappear_reappear: true`; top-level `report_dir` and `use_auto_shanks: true`.

**DANT Tracker Schema (`scripts/tracking_dant/settings_bg046.json`):**

```json
{
  "save_intermediate_results": false, "n_jobs": -1, "centering_waveforms": true,
  "spikeLocation": { "location_algorithm": "monopolar_triangulation", "n_nearest_channels": 20 },
  "waveformCorrection": { "n_nearest_channels": 38, "linear_correction": false, "n_templates": 2 },
  "autoCorr": { "window": 300, "binwidth": 1, "gaussian_sigma": 5 },
  "ISI": { "window": 100, "binwidth": 1, "gaussian_sigma": 1 },
  "motionEstimation": {
    "features": [["AutoCorr"], ["Waveform", "AutoCorr"]],
    "max_iter": 15, "repeat_last_feature_set": true, "stop_early": true
  },
  "clustering": {
    "max_distance": 100, "features": ["Waveform", "AutoCorr"],
    "n_iter": 10, "weight_tol": 1e-8
  },
  "autoCuration": { "auto_split": true }
}
```

### Tabular File Schemas
- **Staging Manifest CSV** (`STAGING_MANIFEST_PATH`): `session_name` (string `DDMMYYYY`), `date` (`DDMMYYYY`), `d_prime` (float), `stage` (learning stage label), QC exclusion column for `qc_only` filtering.
- **TF Pulse CSV** (`{session_name}_tf_pulses.csv`): columns `fast_times`, `slow_times` (NaN-padded to equal length, no index column).
- **Curated Cluster Group TSV** (`cluster_group.tsv`): tab-separated `cluster_id`, `KSLabel` (value `good`), strictly LF (`\n`) terminated.
- **Video Trim Summary DataFrame** (`generate_trim_recommendations`): `csv_file`, `total_frames`, `trim_frames`, `trial_start_frame`, `pre_trial_duration_s`, `has_timing`, `has_trial_marker`, `notes`.
- **Tracking Chains CSV** (`tracking_chains.csv`): includes `track_id` and `session_id` columns; longitudinal registry CSV indexes units across session columns formatted as `BG_*`, `YYYY-MM-DD`, or `DDMMYYYY`.
- **TF Spectrum Outputs**: `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_modality.csv`, `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_segmented.csv`, `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_stats.txt`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, gRPC, or WebSocket routes exist; all interfaces are Python library symbols, CLI scripts, and filesystem data exchange protocols.

### CLI Command Reference

| Script | CLI Arguments and Defaults | Inputs and Outputs | Exit and Status Behavior |
|---|---|---|---|
| `scripts/extract_tf_pulse_times.py` | `--workers` (`int`, default `6`), `--qc-only` (flag), `--no-constraints` (flag) | Reads manifest and session `.pkl` files; writes `{session_name}_tf_pulses.csv` | Returns per-session result dict (`status: "ok"`); `0` on completion |
| `scripts/rebuild_tf_cache.py` | `--workers` (`int`, default `6`), `--qc-only` (flag), `--dry-run` (flag) | Reads manifest and `.pkl` files; writes NPZ caches in `TF_TRACES_DIR` | Skips writes when `--dry-run` is set |
| `scripts/QC_CHECKS/inspect_session.py` | Positional `pkl_path output_dir` | Reads `.pkl`; writes `session_summary.json` and spike count histogram | Returns exit code `2` if fewer than 2 positional args |
| `scripts/QC_CHECKS/audit_unit_table.py` | `--out` (`str`, default `None`) | Audits GLT, waveform labels, lick dir, detrended TF CSVs, and `build_unit_table()` | Prints report to stdout; optionally writes to `--out` |
| `scripts/QC_CHECKS/validate_unitmatch_results.py` | `--tracking` (req), `--sessions` (`nargs='+'`, req), `--waveform-dir` (default relative output dir), `--waveform-source` (`kilosort` or `bombcell`, default `kilosort`) | Reads `tracking_chains.csv`, `.pkl` sessions, waveform files; outputs validation plots | Logs metrics; filters to multi-session tracks |
| `scripts/QC_technical/validate_metadata_duration.py` | `--session` (`Path`), `--batch` (glob `str`), `--threshold` (`float`, default `0.5`) | Reads `.pkl` and optional SpikeGLX `.nidq.meta` and `.imec0.ap.meta` (`fileTimeSecs`) | Compares NI-DAQ vs. IMEC duration against threshold |
| `scripts/QC_technical/validate_photodiode_sync.py` | `--session` (`Path`), `--batch` (glob `str`), `--max-lag` (`float`, default `0.1`) | Reads `.pkl` NI photodiode and FSM events; writes diagnostic 2-panel sync plots | Computes matched event lag metrics |
| `scripts/QC_technical/analyze_video_frame_offset.py` | `--video-csv` (`Path`), `--session-dir` (`Path`), `--batch-sessions` | Scans `*_metadata.csv`, `*_frames.csv`, `video_*.csv`, `*_timestamps.csv`, `*_frame_times.csv` | Produces trim recommendation DataFrame |
| `scripts/analysis/fix_unitmatch_cluster_group.py` | `--input` (`nargs='+'`, req) | Scans session `RawWaveforms` for `Unit*_RawSpikes.npy`; writes LF `cluster_group.tsv` | Prints curated session and unit totals |
| `scripts/analysis/run_unitmatch_pipeline.py` | `--sessions` (`nargs='+'`), `--batch_size` (`int`, default `12`) | Reads prepared UnitMatch session dirs; writes `MatchTable.csv` and tracking outputs | Runs sliding-window batches sized for 64 GB RAM |
| `scripts/analysis/run_deep_unitmatch.py` | `--dist-thresh` (`float`, default `150.0`), `--min-prob` (`float`, default `0.0`) | Reads `RawWaveforms`, PyTorch weights, temperature `tau`; writes pair registries | Consecutive-day CNN matching |
| `scripts/inspect_match_table.py`, `scripts/inspect_ni_events.py`, `scripts/analysis/build_waveform_celltype_labels.py`, `scripts/update_analysis_imports.py` | No mandatory CLI flags (or direct script invocation) | Inspects `MatchTable.csv` or `.pkl` `ni_events`, generates `WAVEFORM_LABELS_PATH`, or rewrites legacy imports | Prints diagnostics or updates files in place |

### Key Programmatic Function Signatures
- `src/visdetect/__init__.py`: `load_mat_file_to_session`, `parse_good_cluster_ids`, `mat_struct_to_dict`.
- `scripts/extract_tf_pulse_times.py`: `_resolve_pkl_path(session_name: str) -> Path`, `_process_session(session_name: str, stage: str, cfg: TFRespPulseConfig) -> dict`, `_save_pulse_csv(out_dir: str, session_name: str, fast_times: np.ndarray, slow_times: np.ndarray) -> str`.
- `scripts/analysis/coding_direction_stub.py`: `compute_cd_vector(session, window=[-1.0, -0.1])`, `run_cd_analysis(manifest_path, output_dir)`.
- `scripts/analysis/run_population_dynamics.py`: `run_population_analysis(session_path: str, output_dir: str)`.
- `scripts/analysis/build_longitudinal_table.py`: `compute_isi_violation_rate(spike_times, ref_period=0.0015, min_spikes=100)`, `compute_acg(spike_times, bin_size=0.0005, window=0.050)`, `load_mean_waveform(date_str, cluster_id, input_root)`, `process_single_unit_qc(args)`, `compute_waveform_correlations(df_grand, waveforms_dict)`, `compute_acg_correlations(df_grand, acg_dict)`, `get_behavior_metrics(session)`, `get_tf_metrics_batch(session, session_name, existing_metrics_path=None, n_workers=None)`, `build_grand_table(registry_path, output_path, n_workers=None)`.
- `scripts/analysis/run_deep_unitmatch.py`: `_extract_snippet(waveform: np.ndarray, channel_pos: np.ndarray, param: dict = DEFAULT_PARAM) -> tuple[np.ndarray, np.ndarray] | None`, `load_model(device: str = 'cpu') -> SpatioTemporalCNN_V2`, `encode_session(model, snippets: list[np.ndarray], cv_half: int, device: str = 'cpu', batch_size: int = 128) -> np.ndarray`, `load_temp_tau(device: str = 'cpu') -> float`, `match_consecutive_pair(...)`, `build_pair_registry(...) -> pd.DataFrame`.
- `scripts/QC_CHECKS/validate_unitmatch_results.py`: `compute_isi_histogram(spike_times: np.ndarray, bins: np.ndarray) -> np.ndarray`, `compute_isi_stability(sessions_list: list, tracking_df: pd.DataFrame, track_id: int, isi_bins: np.ndarray = None) -> dict`, `compute_waveform_similarity(waveform_dir: Path, tracking_df: pd.DataFrame, track_id: int, session_names: list, waveform_source: str = 'kilosort', use_iti: bool = False) -> dict`.
- `scripts/QC_technical/validate_metadata_duration.py`: `parse_spikeglx_meta(meta_path: Path) -> Dict[str, str]`, `find_meta_files(raw_data_root: Path, subject: str, session_name: str) -> Tuple[Optional[Path], Optional[Path]]`, `extract_ni_duration(session, raw_data_root=None) -> Optional[float]`, `extract_imec_duration(session, raw_data_root=None) -> Optional[float]`, `validate_session_duration(session, threshold=0.5, raw_data_root=None) -> Dict[str, any]`.
- `scripts/QC_technical/validate_photodiode_sync.py`: `extract_photodiode_times(session) -> Optional[np.ndarray]`, `extract_fsm_frame_times(session) -> Optional[np.ndarray]`, `compute_sync_metrics(photodiode_times: np.ndarray, fsm_times: np.ndarray, max_lag_sec: float = 0.1) -> Dict[str, any]`, `validate_session_sync(session, plot_dir=None, max_lag=0.1) -> Dict[str, any]`.

### File Exchange Protocols
- **SpikeGLX `.meta` Files**: Plaintext `key=value` pairs under raw session `EphysNidaq` subfolders (`{subject}_{session}_g0_t0.nidq.meta` and `{subject}_{session}_g0_t0.imec0.ap.meta`), reading `fileTimeSecs`.
- **Flexible Video CSV Parsing** (`parse_video_metadata`): Accepts column aliases for frame index (`frame_number`, `frame_idx`, `index`), timestamp (`timestamp`, `time`, `frame_time`), and trial indicator (`trial_start`, `is_trial`, `in_trial`).
- **Waveform Binaries**: Per-unit NumPy arrays `Unit{cluster_id}_RawSpikes.npy` stored inside per-session `RawWaveforms` directories.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Parallel TF Pulse Extraction and Cache Rebuild
`scripts/extract_tf_pulse_times.py` and `scripts/rebuild_tf_cache.py` orchestrate multi-session processing with strict memory cleanup:
1. Load staging manifest (`load_staging_manifest` or `pd.read_csv(STAGING_MANIFEST_PATH, dtype={"session_name": str})`), optionally filtering to QC-passing sessions (`--qc-only`).
2. Configure `TFRespPulseConfig` (optionally disabling temporal constraints such as `min_after_baseline` via `--no-constraints`, or aligning pre-pulse windows via `TF_PULSE_TRACE_PRE`).
3. Fan out across `ProcessPoolExecutor(max_workers=args.workers)` (`default=6`), resolving `{SUBJECT}_{sname}.pkl` via `_resolve_pkl_path` (trying raw and `zfill(8)` names).
4. Compute `fast_times, slow_times = _collect_pulses(sess, cfg)` or trace arrays via `collect_tf_pulse_traces`.
5. Immediately call `del sess` (and `gc.collect()` during cache rebuild) before returning compact arrays, then pad `fast_times` and `slow_times` with `np.nan` to `max(len(fast_times), len(slow_times))` in `_save_pulse_csv`.

### 2. Behavioral Learning Curves and State-Conditioned Population Dynamics
- **Learning Curve** (`scripts/analysis/plot_learning_curve.py`, `plot_learning_curve`): Zero-pads `df['date']` to 8 digits, parses `%d%m%Y` timestamps, sorts chronologically, renders a seaborn lineplot and stage-colored scatterplot of `d_prime`, and overlays a dashed horizontal expert threshold at `d_prime = 1.5`.
- **Coding Direction (FA vs. Hit)** (`scripts/analysis/coding_direction_stub.py`, `compute_cd_vector`): Selects `session.good_cluster_ids` (falling back to all `session.clusters`), aligns neural firing rates to outcome lick events over `window=[-1.0, -0.1]` seconds, and computes `Mean_FA - Mean_Hit` with ROC AUC (`roc_auc_score`) and `sem`.
- **State-Stratified Hit vs. Miss Dynamics** (`scripts/analysis/run_population_dynamics.py`, `run_population_analysis`): Computes rolling trial performance (`compute_rolling_performance`), exits early if empty, aligns neural activity via `visdetect.analysis.align`, smooths traces with `gaussian_filter1d`, and projects population coding direction separately across `Balanced`, `Impulsive`, and `Disengaged` states.
- **HMM Behavioral State Modeling** (`tests/test_hmm_*.py`): Fits latent behavioral state models with cross-validated state count selection, confidence scoring, lapse parameterization, explicit state label mapping, and validation checks.

### 3. Chronic Cross-Day Unit Tracking Pipelines

**A. UnitMatch Preparation and Sliding-Window Matching:**
- `scripts/analysis/prep_unitmatch_full_trial_waveforms.py` resolves Kilosort probe and output directories (`_resolve_ks_dirs`, `get_session_paths`), loads spikes for `good_ids` (`load_spikes`), extracts up to `100` raw spike waveforms per unit (requiring at least `80` spikes total and `25` per split half per `config/unitmatch_sessions.yml`), and writes curated `cluster_group.tsv` (`write_curated_cluster_group`, or independently via `curate_one` in `scripts/analysis/fix_unitmatch_cluster_group.py`).
- `scripts/analysis/run_unitmatch_pipeline.py` synchronizes TSVs with extracted waveforms (`sync_tsv_with_waveforms`) and runs `run_pipeline_batch` in sliding windows of `--batch_size` (default `12`) to remain within 64 GB RAM while matching across chronic recordings (`max_cross_shank_distance_um=350`, `prob_threshold=0.5`, `allow_disappear_reappear=true`).

**B. DeepUnitMatch Consecutive-Pair Matching (`scripts/analysis/run_deep_unitmatch.py`):**

```python
# Consecutive-session SpatioTemporalCNN_V2 matching pipeline
sessions = discover_sessions(input_root)             # sorted chronologically via _parse_date
model = load_model(device)                           # SpatioTemporalCNN_V2
tau = load_temp_tau(device)                          # calibrated softmax/logit temperature
for sess_a, sess_b in consecutive_pairs(sessions):
    snips_a, pos_a, ids_a = load_session_waveforms(sess_a, DEFAULT_PARAM)  # detrended snippets
    snips_b, pos_b, ids_b = load_session_waveforms(sess_b, DEFAULT_PARAM)
    emb_fh_a = encode_session(model, snips_a, cv_half=0, device=device, batch_size=128)
    emb_sh_a = encode_session(model, snips_a, cv_half=1, device=device, batch_size=128)
    emb_fh_b = encode_session(model, snips_b, cv_half=0, device=device, batch_size=128)
    emb_sh_b = encode_session(model, snips_b, cv_half=1, device=device, batch_size=128)
    matches = match_consecutive_pair(
        emb_fh_a, emb_sh_a, emb_fh_b, emb_sh_b, pos_a, pos_b, ids_a, ids_b,
        dist_thresh=args.dist_thresh, min_prob=args.min_prob, tau=tau,
    )
    registry_df = build_pair_registry(matches, ids_a, ids_b, date_a, date_b)
```

**C. DANT Tracking (`scripts/tracking_dant/settings_bg046.json`):**
Localizes spikes by monopolar triangulation (20 nearest channels), performs 2-template nonlinear waveform correction (38 nearest channels), computes Gaussian-smoothed AutoCorr (300 ms, 1 ms bins, sigma 5) and ISI (100 ms, 1 ms bins, sigma 1) fingerprints, runs two-stage iterative motion estimation (`["AutoCorr"]` followed by `["Waveform", "AutoCorr"]`, `max_iter=15`, early stopping), clusters within `max_distance=100` (`n_iter=10`, `weight_tol=1e-8`), and enables `auto_split` curation.

### 4. Longitudinal Table Assembly, Cell-Type Labeling, and Validation
- **Grand Table** (`scripts/analysis/build_longitudinal_table.py`, `build_grand_table`): Detects session columns (`BG_`, `YYYY-MM-DD`, or `DDMMYYYY`), runs parallel per-unit QC (`process_single_unit_qc`) computing ISI violation rate (`ref_period=0.0015 s`, `min_spikes=100`), ACG (`bin_size=0.0005 s`, `window=0.050 s`), mean peak raw waveforms (`load_mean_waveform`), cross-session waveform and ACG correlations (`compute_waveform_correlations`, `compute_acg_correlations`), behavioral performance (`calculate_dprime`, `compute_session_performance`), and batched TF metrics (`get_tf_metrics_batch`).
- **Waveform Cell-Type Labels** (`scripts/analysis/build_waveform_celltype_labels.py`): Iterates `load_staging_manifest(qc_only=True)` in `chronological_sort(canonical_session_id(...))` order, enumerates Kilosort IDs via `session_unit_ids`, loads raw mean waveforms (`load_raw_mean_waveform`), and outputs `WAVEFORM_LABELS_PATH`.
- **UnitMatch Tracking Validation** (`scripts/QC_CHECKS/validate_unitmatch_results.py`): Filters `tracking_chains.csv` to tracks with `nunique(session_id) > 1`, computes normalized log-spaced ISI histograms (`0.001` to `1.0 s`, `compute_isi_histogram`), measures pairwise ISI stability (`ks_2samp` and `euclidean` in `compute_isi_stability`) and waveform correlations (`compute_waveform_similarity`), and renders validation figures (`plot_validation_results`).
- **Hardware Sync Validation**: `validate_metadata_duration.py` compares `fileTimeSecs` from SpikeGLX `.nidq.meta` and `.imec0.ap.meta` (falling back to session event and spike timestamp extents when `raw_data_root` is omitted) against `threshold=0.5 s`. `validate_photodiode_sync.py` matches NI photodiode edges against FSM frame events within `max_lag_sec=0.1 s` and renders 2-panel event-overlay diagnostics.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment Variables and Configuration Table

| Variable or Config | Default | Effect |
|---|---|---|
| `VISDETECT_SUBJECT` | `BG_046` | Selects active subject across multi-subject loaders and manifests |
| `VISDETECT_DATA_ROOT` | Repo-relative `ROOT` | Overrides root path for `.pkl`, Kilosort, and raw data storage |
| `PYTHONPATH` | `src` (legacy fallback) | Permitted in `.claude/settings.json` during transition to `pip install -e .` |
| `CLAUDE_CODE_SUBAGENT_MODEL` | `claude-opus-4-8[1m]` | Developer tooling setting in `.claude/settings.json` |
| `config/qc_profiles.yml` | `default` profile | Selects single-unit QC thresholds (`default`, `qc_only`, `striatal_strict`, `striatal_lenient`) |
| `config/unitmatch_sessions.yml` | `source: both`, `prob_threshold: 0.5` | Controls UnitMatch waveform extraction, ITI filtering, spatial constraints, and reporting |
| `scripts/tracking_dant/settings_bg046.json` | `n_jobs: -1`, `max_distance: 100` | Configures DANT spike localization, waveform correction, motion estimation, and clustering |

### Error Handling Taxonomy and Boundary Conditions
- **Missing Files and Sessions**: `_resolve_pkl_path` and `load_session` check raw then 8-digit zero-padded filenames and raise `FileNotFoundError` when absent. `scripts/inspect_match_table.py` prints a clear missing-file message and returns early; `parse_video_metadata` catches read exceptions, logs an error, and returns `None`; `analyze_session_videos` logs a warning and returns `[]` when no CSV patterns match.
- **Metadata Fallback Paths**: `extract_ni_duration` and `extract_imec_duration` read SpikeGLX `.meta` `fileTimeSecs` when `raw_data_root` exists, and fall back to event and spike timestamp spans otherwise. `compute_cd_vector` falls back from `session.good_cluster_ids` to all `session.clusters`, returning `(None, None, None)` if no clusters exist.
- **Degenerate Spike Trains and Malformed Fields**: `compute_isi_histogram` returns `np.zeros(len(bins) - 1)` when `len(spike_times) < 2`; `compute_isi_violation_rate` gates on `min_spikes=100`; `tofloat(x, default=np.nan)` in `scripts/QC_CHECKS/diagnostic_waveform_checks.py` safely coerces blank or invalid strings to `NaN`; `quality_field(u)` checks four alias keys before returning `None`.
- **Optional Dependency and Cross-Platform Resilience**: `scripts/extract_tf_pulse_times.py` and `scripts/rebuild_tf_cache.py` provide a passthrough `tqdm` shim if `tqdm` is unavailable. `curate_one` writes `cluster_group.tsv` via `write_bytes` with explicit LF (`\n`) endings so files prepared on Windows remain valid for Linux and Ceph UnitMatch jobs. `.claude/settings.json` configures a 30-second PowerShell pre-tool hook guarding recursive delete operations against Windows NTFS junctions.
- **Known Transitional Defects to Clean Up on Reimplementation**: `scripts/analysis/run_unitmatch_pipeline.py` declares `main` twice (lines 115 and 408) and should be unified into a single entry point; `scripts/analysis/coding_direction_stub.py` leaves `run_cd_analysis` with a `pass` body; `scripts/QC_CHECKS/validate_unitmatch_results.py` imports legacy `session_io.load_session` rather than `visdetect.core.session.load_session`.

### Packaging and Deployment
Deploy locally or on HPC workstations via Conda (`environment.yml` for core analysis, `environment_unitmatch.yml` for UnitMatch, plus PyTorch for DeepUnitMatch) and editable install (`pip install -e .`). Target architecture rules in `docs/ARCHITECTURE.md` mandate zero `sys.path.insert` hacks and zero hardcoded drive paths.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Create environment and install visdetect in editable mode
conda env create -f environment.yml
conda activate copilot_ephys
pip install -e .

# 2. Configure subject and data root
export VISDETECT_SUBJECT=BG_046
export VISDETECT_DATA_ROOT=/abs/data/root

# 3. Run fast automated test suite (skipping slow pyddm model fits) or full suite
pytest -m "not slow"
pytest

# 4. Run representative QC, TF cache, and tracking CLIs
python scripts/QC_CHECKS/inspect_session.py BG_046_13082025.pkl inspect_out
python scripts/QC_technical/validate_metadata_duration.py --session BG_046_13082025.pkl --threshold 0.5
python scripts/QC_technical/validate_photodiode_sync.py --session BG_046_13082025.pkl --max-lag 0.1
python scripts/extract_tf_pulse_times.py --workers 6 --qc-only
python scripts/rebuild_tf_cache.py --workers 6 --qc-only --dry-run
python scripts/analysis/fix_unitmatch_cluster_group.py --input unitmatch_input_root
python scripts/analysis/run_unitmatch_pipeline.py --batch_size 12
python scripts/analysis/run_deep_unitmatch.py --dist-thresh 150.0 --min-prob 0.0
python scripts/QC_CHECKS/audit_unit_table.py
```

### Ordered Reimplementation Steps
1. **Packaging and Config**: Recreate `setup.py`, `setup.cfg`, `environment.yml`, `environment_unitmatch.yml`, `config/qc_profiles.yml`, `config/unitmatch_sessions.yml`, and `scripts/tracking_dant/settings_bg046.json`.
2. **Core Data Model and IO**: Implement `Session`, `Trial`, `Cluster`, `load_session`, `session_summary` (`visdetect.core.session`) and `load_mat_file_to_session`, `parse_good_cluster_ids`, `mat_struct_to_dict` (`visdetect.core.io`), re-exported by `src/visdetect/__init__.py`.
3. **Config, Constants, and Schema Contracts**: Implement `VISDETECT_SUBJECT` and `VISDETECT_DATA_ROOT` resolution, `canonical_session_id`, `canonicalize_session_column`, `chronological_sort`, `load_staging_manifest` (`visdetect.analysis.config`), `TF_PULSE_TRACE_PRE` (`visdetect.analysis.constants`), and unit-table schema definitions (`visdetect.suite.config`, `visdetect.suite.unit_table_schema`).
4. **Scientific Analysis Core**: Implement SDT-corrected `calculate_dprime`, `compute_session_performance`, `compute_rolling_performance` (`visdetect.analysis.behavior`), event alignment (`visdetect.analysis.align`), HMM behavioral state models, TF pulse extraction and trace caching (`_collect_pulses`, `collect_tf_pulse_traces`, `TFRespPulseConfig`), spectrum statistics (`src/visdetect/analysis/spectrum_stats.py`), and population coding direction (`compute_cd_vector`, `run_population_analysis`).
5. **Technical and Session QC Tools**: Implement `validate_metadata_duration.py`, `validate_photodiode_sync.py`, `analyze_video_frame_offset.py`, `inspect_session.py`, `diagnostic_waveform_checks.py`, and `audit_unit_table.py`.
6. **Chronic Tracking and Longitudinal Tables**: Implement `prep_unitmatch_full_trial_waveforms.py`, `fix_unitmatch_cluster_group.py`, `run_unitmatch_pipeline.py` (with single unified `main`), `run_deep_unitmatch.py`, `validate_unitmatch_results.py` (importing `visdetect.core.session.load_session`), `build_waveform_celltype_labels.py`, and `build_longitudinal_table.py`.
7. **Verification**: Pass all tests in `tests/test_align.py`, `tests/test_behavior.py`, `tests/test_coding_direction.py`, `tests/test_hmm_smoke.py`, `tests/test_hmm_confidence.py`, `tests/test_hmm_cv_selection.py`, `tests/test_hmm_labels_explicit.py`, `tests/test_hmm_lapse.py`, and `tests/test_hmm_validation.py` (baseline: 27 passing tests per `refactor_baseline/README.md`) and verify zero numerical drift on downstream stats CSVs.

### Grounded Source Provenance
- **Manifests and Configs**: `setup.py`, `setup.cfg`, `environment.yml`, `environment_unitmatch.yml`, `config/qc_profiles.yml`, `config/unitmatch_sessions.yml`, `scripts/tracking_dant/settings_bg046.json`, `.claude/settings.json`, `conftest.py`.
- **Documentation and Artifacts**: `README.md`, `docs/ARCHITECTURE.md`, `docs/REFACTOR_PLAN.md`, `docs/DOCUMENTATION_INDEX.md`, `docs/ANALYSIS_MANUAL.md`, `docs/ANALYSIS_MANUAL_INDEX.md`, `docs/GOTCHAS.md`, `docs/NEURO_BEST_PRACTICES.md`, `docs/NORMALIZATION.md`, `docs/SCRIPT_TEMPLATE.md`, `docs/STAGE_FILTERING_EXAMPLES.md`, `docs/driftplots_qc_spike.md`, `docs/unitmatch_multisubject_run.md`, `docs/QC/README_data_preparation.md`, `docs/QC/README_tprime_workflow.md`, `docs/science/state_labeler/design_mockups.html`, `refactor_baseline/README.md`, `src/visdetect/README.md`, `notebooks/UnitMatch_QC_Analysis.ipynb`, `FIGURES/tf_glm_bg046/README_transient_sustained_TF_cells.md`, `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_modality.csv`, `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_segmented.csv`, `FIGURES/tf_glm_bg046/spectrum_vs_classes/spectrum_vs_classes_stats.txt`.
- **Entry Points and Inspected Modules**: `src/visdetect/__init__.py`, `src/visdetect/analysis/spectrum_stats.py`, `scripts/__init__.py`, `scripts/check_scripts.py`, `scripts/check_unitmatch_shapes.py`, `scripts/extract_tf_pulse_times.py`, `scripts/inspect_match_table.py`, `scripts/inspect_ni_events.py`, `scripts/rebuild_tf_cache.py`, `scripts/update_analysis_imports.py`, `scripts/QC_CHECKS/audit_unit_table.py`, `scripts/QC_CHECKS/check_alignment_times.py`, `scripts/QC_CHECKS/check_change_nan_outcomes.py`, `scripts/QC_CHECKS/check_kilosort4_counts.py`, `scripts/QC_CHECKS/diagnostic_waveform_checks.py`, `scripts/QC_CHECKS/inspect_session.py`, `scripts/QC_CHECKS/validate_unitmatch_results.py`, `scripts/QC_technical/analyze_video_frame_offset.py`, `scripts/QC_technical/validate_metadata_duration.py`, `scripts/QC_technical/validate_photodiode_sync.py`, `scripts/analysis/build_longitudinal_table.py`, `scripts/analysis/build_waveform_celltype_labels.py`, `scripts/analysis/check_fa_timing.py`, `scripts/analysis/coding_direction_stub.py`, `scripts/analysis/fix_unitmatch_cluster_group.py`, `scripts/analysis/inspect_counts.py`, `scripts/analysis/inspect_fa_types.py`, `scripts/analysis/plot_learning_curve.py`, `scripts/analysis/prep_unitmatch_full_trial_waveforms.py`, `scripts/analysis/run_deep_unitmatch.py`, `scripts/analysis/run_population_dynamics.py`, `scripts/analysis/run_unitmatch_pipeline.py`, `scripts/tf_responsiveness/state_conditioned/spectrum_vs_classes.py`, `tests/test_align.py`, `tests/test_behavior.py`, `tests/test_coding_direction.py`, `tests/test_hmm_confidence.py`, `tests/test_hmm_cv_selection.py`, `tests/test_hmm_labels_explicit.py`, `tests/test_hmm_lapse.py`, `tests/test_hmm_smoke.py`, `tests/test_hmm_validation.py`.
- **Grounded Symbols**: `Session`, `Trial`, `Cluster`, `load_mat_file_to_session`, `parse_good_cluster_ids`, `mat_struct_to_dict`, `tqdm`, `_resolve_pkl_path`, `_process_session`, `_save_pulse_csv`, `main`, `inspect_pkl`, `load_session`, `update_imports_in_file`, `_exists`, `tofloat`, `quality_field`, `compute_isi_histogram`, `compute_isi_stability`, `compute_waveform_similarity`, `plot_validation_results`, `setup_logging`, `find_video_metadata_files`, `parse_video_metadata`, `analyze_session_videos`, `generate_trim_recommendations`, `parse_spikeglx_meta`, `find_meta_files`, `extract_ni_duration`, `extract_imec_duration`, `validate_session_duration`, `format_duration`, `extract_photodiode_times`, `extract_fsm_frame_times`, `compute_sync_metrics`, `plot_sync_analysis`, `validate_session_sync`, `compute_isi_violation_rate`, `compute_acg`, `load_mean_waveform`, `process_single_unit_qc`, `compute_waveform_correlations`, `compute_acg_correlations`, `get_behavior_metrics`, `get_tf_metrics_batch`, `build_grand_table`, `session_unit_ids`, `compute_cd_vector`, `run_cd_analysis`, `curate_one`, `plot_learning_curve`, `_resolve_ks_dirs`, `get_session_paths`, `load_spikes`, `write_curated_cluster_group`, `process_session`, `parse_date`, `_parse_date`, `_extract_snippet`, `load_session_waveforms`, `discover_sessions`, `load_model`, `encode_session`, `load_temp_tau`, `match_consecutive_pair`, `build_pair_registry`, `run_population_analysis`, `sync_tsv_with_waveforms`, `run_pipeline_batch`.