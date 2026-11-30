# csea-lab/csea-lab — Reimplementation Specification

- **Rank**: 49
- **Repository**: `csea-lab/csea-lab`
- **URL**: https://github.com/csea-lab/csea-lab
- **Commit / Snapshot**: `e265770079cb8ea33d80429d07d9c912f88b387b` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`csea-lab/csea-lab` is the MIT-licensed research script collection maintained by the Center for the Study of Emotion and Attention (CSEA) for electroencephalography (EEG), magnetoencephalography (MEG), and functional magnetic resonance imaging (fMRI) analysis. It comprises two independent, loosely coupled subsystems in a single repository:

1. **`benlib` (Python 3)**: A suite of reusable neuroimaging utilities and study-specific command-line pipelines covering Brain Imaging Data Structure (BIDS) conversion for three lab datasets (Bopscanner, Contrascan, and Leipzig), BrainVision EEG header repair and onset extraction, HiPerGator SLURM job generation for containerized fMRIPrep runs, AFNI-based single-subject preprocessing and GLM deconvolution, group-level statistical modeling (`3dttest++`, `3dMEMA`), and MNI152 brain atlas voxel masking.
2. **`Libas` (MATLAB)**: Andreas Keil's MATLAB signal-processing library (roughly 5.65 MB across 1,685 `.m` files) providing SCADS spectral bin and Signal-to-Noise Ratio (SNR) extraction, average referencing, current source density (CSD), wavelet and phase analyses, multivariate models, FieldTrip and SPM workflows, and study batch scripts.

**Explicit Non-Goals**: The repository provides no HTTP services, persistent databases, package installer manifests, graphical interfaces, or continuous integration pipelines. Every workflow operates on local or cluster filesystems by orchestrating external scientific binaries and toolboxes.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans MATLAB (5,649,399 bytes; `.m` files are heuristically tallied as `objc` in language statistics), HTML (807,161 bytes), and Python (167,029 bytes across 23 files), with minor C (4 files), Bash (1), and R (1) artifacts. Python 3.8 or later is required due to `functools.cached_property` and `@dataclass`. No dependency manifest exists in the repository; all packages and external binaries must be provisioned in the host or HPC environment.

| Layer | Dependency | Purpose & Grounded Modules |
|---|---|---|
| Python Stdlib | `argparse`, `dataclasses`, `datetime`, `functools`, `json`, `os`, `pathlib`, `re`, `shutil`, `subprocess`, `sys`, `time`, `typing` | CLI parsing, path handling, subprocess control, regex extraction, JSON reports across all `benlib` modules |
| Python Imaging | `nibabel` | Reading NIfTI headers (`benlib/nifti.py`), AFNI `BRICK_LABS` (`benlib/afni.py`), and MNI atlas volumes (`benlib/atlas.py`) |
| Python Scientific | `numpy`, `pandas` | Vectorized 3D and 4D masking (`benlib/atlas.py`), `.dat` and `.tsv` tabular parsing (`benlib/dat.py`, `benlib/deconvolve_using_fmriprep_results.py`, BIDS metadata scripts) |
| Python Config & Atlases | `PyYAML` (`yaml`), `templateflow` (`templateflow.api`) | YAML execution logs (`benlib/afni.py`, `benlib/neurologging.py`); automated MNI152NLin2009cAsym downloads (`benlib/atlas.py`, `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py`) |
| External fMRI Suite | AFNI (`afni_proc.py`, `3dmerge`, `3dTstat`, `3dcalc`, `3dDeconvolve`, `3dREMLfit`, `3dttest++`, `3dMEMA`, `3dTcat`, `3dToutcount`, `3dROIstats`, `TT_N27+tlrc` templates) | Subprocess-driven preprocessing, first-level GLM, and second-level statistical inference |
| HPC & Containers | SLURM, Singularity, fMRIPrep | Cluster batch submission for BIDS preprocessing (`benlib/run_fmriprep_on_hipergator.py`) |
| MATLAB Runtime | MATLAB with SCADS (`ReadAvgFile`, `SaveAvgFile`), FieldTrip, SPM | EEG, MEG, and fMRI signal processing across `Libas` |

## 3. Architecture, Directory Layout, and Module Structure

The repository uses a flat, non-packaged layout. Root files (`README.md`, `LICENSE`, `.gitignore`, `.gitattributes`, `.DS_Store`, `.Rhistory`) accompany two top-level code collections: `benlib` and `Libas`. Python scripts inside `benlib` use sibling-relative bare imports (such as `from afni import AFNI`, `from reference import subject_id_of`, and `import dat, vmrk, settings, nifti`), which assumes execution with `benlib` on `sys.path`.

| File Path | Subsystem | Responsibility & Key Symbols |
|---|---|---|
| `benlib/afni.py` | Core Runtime | `AFNI` subprocess executor, YAML cache check (`has_ran_before`), `write_logs`, `_write_matrix`, `subbrick_labels_of`, `save_yaml`, `read_yaml` |
| `benlib/neuropath.py` | Core Data | `NeuroPath` `os.PathLike` wrapper parsing BIDS `key-value` entities (`dictionary`) and AFNI `prefix`, `view`, `is_afni` |
| `benlib/atlas.py` | Core Data | `Atlas` MNI152NLin2009cAsym lookup (`__getitem__`, `translation_array`) and 3D or 4D ROI masking (`mask_image`, `get_3d_mask`, `get_4d_mask`, `_replace_using_dict`) |
| `benlib/dat.py` | File Parser | `Dat` behavioral `.dat` reader extracting trial codes and float durations (`_as_dataframe`, `_durations`) |
| `benlib/nifti.py` | File Parser | `Nifti` wrapper over `nibabel.load` exposing slice range count and TR (`Nifti.__init__`) |
| `benlib/vmrk.py`, `benlib/settings.py` | File Parser & Config | BrainVision `.vmrk` class (`Vmrk`) and shared dataset constants imported by BIDS metadata scripts |
| `benlib/reference.py` | Shared Helpers | `subject_id_of`, `task_name_of`, `the_path_that_matches`, `append_to_json_file`, `value_of_key_in_json_file`, `stem_of` |
| `benlib/neurologging.py` | Observability | `@logged` function-call YAML decorator, `save_yaml`, `_test_logged` |
| `benlib/bidsify_the_paths_of_the_bopscanner_dataset.py`, `benlib/bidsify_the_paths_of_the_contrascan_dataset.py` | BIDS Paths | Recursive file classification (`filetype_of`, `subject_id_of`), target path mapping (`create_dictionary_of_old_and_new_paths`), non-destructive copy (`copy_files_to_their_new_homes`) |
| `benlib/bidsify_the_metadata_of_the_bopscanner_dataset.py`, `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py` | BIDS Metadata | Subject-by-filetype indexing (`filter_useful_paths_into_a_dataframe`, `organize_files`), event TSVs (`write_func_tsvs`), slice-timing JSONs (`write_func_jsons`, `calculate_slice_timings`), `write_dataset_description` |
| `benlib/bidsify_the_metadata_and_paths_of_the_leipzig_dataset.py` | BIDS End-to-End | Sourcedata copy (`copy_all_paths_to_sourcedata`), zero-padding JSON acquisition IDs (`fix_acquisition_numbers_of_json_files_in`), fieldmap toggle, `fix_jsons_in`, `add_dataset_description_to`, `write_tsvs` |
| `benlib/extract_onsets_from_vrmk_files.py`, `benlib/fix_eeg_headers.py` | EEG Utilities | BrainVision onset extraction at 5000 Hz (`get_timings`, `_clean_timings`, `output_txt`) and `.vhdr` or `.vmrk` header attribute repair (`fix_datafile`, `fix_markerfile`) |
| `benlib/run_fmriprep_on_hipergator.py` | HPC Launcher | SLURM batch script generation (`write_script`) and submission for Singularity fMRIPrep |
| `benlib/preprocess_and_deconvolve_using_basic_afni_pipeline.py`, `benlib/preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py` | fMRI Preproc | `Pipeline` implementations: 11-step manual AFNI pipeline (`warp` through `outcount`) and `afni_proc.py` wrapper (`afni_proc`, `_extract_onsets`, `write_report`) |
| `benlib/deconvolve_using_fmriprep_results.py` | First-Level GLM | `FirstLevel` per-task smoothing (`merge`), mean (`tstat`), percent scaling (`calc`), `deconvolve`, `remlfit`, `_split_columns_into_text_files`, `write_report` |
| `benlib/analyze_between_subjects_using_afni_proc_results.py`, `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py` | Second-Level GLM | `SecondLevel` group `ttest`, `mema`, `concatenate`, `write_report`, and template underlay helpers (`download_TT_N27_brain_into`, `download_MNI_brain_into`) |
| `Libas/spec2SNR.m`, `Libas/spec2bin.m` | MATLAB Spectral | SCADS `.atg` frequency-bin SNR calculation (`spec2SNR`) and single-bin extraction (`spec2bin`) |
| `Libas` Domain Modules | MATLAB Toolbox | Preprocessing (`Libas/Andreaprepro1.m`, `Libas/AndreaTrialreject.m`, `Libas/AVG_REF_UGA.m`, `Libas/4MinNorm/AVG_REF.m`, `Libas/BVA2mat3d.m`, `Libas/4tools/atg2app.m`, `Libas/readMEGblink.m`), wavelets and CSD (`Libas/AndreaWavelet.m`, `Libas/AndreaWaveletTertiles.m`, `Libas/App2Csd.m`, `Libas/Array2Csd.m`, `Libas/App2alpha.m`, `Libas/4mneandwav/Agauss.m`), phase and stats (`Libas/4PhasePACK/README.m`, `Libas/4PhasePACK/circcor.m`, `Libas/4testingstuff/testingPLIdiff.m`, `Libas/4PCA_tools/PCA2samat.m`, `Libas/4CA/CA_app.m`, `Libas/4Tsquare/ForTsquare.m`, `Libas/APTmodel.m`, `Libas/APTmodel2.m`, `Libas/4sbdy_else/AutoCrossCorr.m`, `Libas/4develop/Adjar.m`, `Libas/4develop/specpredict.m`, `Libas/4scriptsandpipelines/specpredict.m`, `Libas/4helpers/lorenz.m`), imaging and batches (`Libas/4NIfTI_20140122/affine.m`, `Libas/4fmri/dicom2nifti.m`, `Libas/4spm/Firstlevel.m`, `Libas/4fieldtrip/BEMscript_as.m`, `Libas/4realtimeAK/ft_realtime_feedbackAK.m`, `Libas/4data/129HCL.CartAscii`, `Libas/BatchABEEG.m`, `Libas/Batchbettina.m`, `Libas/Batchfrancesco.m`, `Libas/4MEG/BatchMEG_alt.m`, `Libas/4egi/BatchOperant.m`, `Libas/4scriptsandpipelines/AlonFullScript.m`, `Libas/4sbdy_else/Readme.rtf`) |

## 4. Entry Points and Execution Flow

Three distinct entry patterns govern repository execution:

1. **Python CLI Scripts**: Every pipeline and BIDSification script in `benlib` parses command-line arguments via `argparse` and either calls a top-level `main(...)` function or constructs a workflow class (`Pipeline`, `FirstLevel`, `SecondLevel`). Constructing these classes immediately executes their stages from `__init__` (same constructor-driven execution idiom as `AFNI.__post_init__`), printing progress to stdout and emitting `workflow_info.json` upon completion.
2. **Importable Python Modules**: `benlib/afni.py`, `benlib/atlas.py`, `benlib/neuropath.py`, `benlib/dat.py`, `benlib/nifti.py`, `benlib/vmrk.py`, `benlib/reference.py`, `benlib/neurologging.py`, and `benlib/settings.py` expose programmatic classes and utilities imported by the CLI scripts or interactive notebooks.
3. **MATLAB Functions and Batch Scripts**: Users add the `Libas` directory tree to the MATLAB path and invoke functions directly (such as `spec2SNR(filemat, bin, extension)` in `Libas/spec2SNR.m` and `spec2bin(filemat, bin, extension)` in `Libas/spec2bin.m`) or execute study batch drivers (`Libas/BatchABEEG.m`, `Libas/Batchbettina.m`, `Libas/Batchfrancesco.m`, `Libas/4MEG/BatchMEG_alt.m`, `Libas/4egi/BatchOperant.m`, `Libas/4scriptsandpipelines/AlonFullScript.m`).

```text
[Raw Study Files (.nii, .vmrk, .vhdr, .eeg, .dat, .json, .txt)]
  |-- BIDS Path & Metadata Scripts + fix_eeg_headers.py
  v
[BIDS Dataset Root (sub-<id> anat, func, fmap, eeg + dataset_description.json)]
  |-- Branch A (fMRIPrep): run_fmriprep_on_hipergator.py -> SLURM Singularity
  |     -> deconvolve_using_fmriprep_results.py (FirstLevel: 3dmerge->3dTstat->3dcalc->3dDeconvolve->3dREMLfit)
  |     -> analyze_between_subjects_using_deconvolved_fmriprep_results.py (SecondLevel: 3dttest++, 3dMEMA, 3dTcat, MNI)
  |
  |-- Branch B (AFNI Native): preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py (afni_proc)
  |     OR preprocess_and_deconvolve_using_basic_afni_pipeline.py (11 manual AFNI steps)
  |     -> analyze_between_subjects_using_afni_proc_results.py (SecondLevel: 3dttest++, 3dMEMA, 3dTcat, TT_N27)
  v
[Group Statistical Buckets + Concatenated Sub-Bricks] --> Optional Atlas ROI Masking (benlib/atlas.py)
```

## 5. Core Data Models, Schemas, and State

### 5.1 AFNI Execution Model and YAML Log Schema (`benlib/afni.py`)

`AFNI` is a dataclass whose `__post_init__` immediately resolves `working_directory`, checks `has_ran_before`, executes the binary if not already cached, optionally extracts numeric matrices, and persists an audit log to `{program}_log.yaml` inside `working_directory`.

```python
@dataclass
class AFNI:
    program: str                 # e.g., "3dcalc", "3dTcat", "3dREMLfit"
    args: List[str]              # Tokenized CLI arguments
    working_directory: PathLike  # Normalized to Path(...).absolute()
    # Runtime state populated during __post_init__:
    # start_time: datetime, end_time: datetime, log_path: Path,
    # process: subprocess.CompletedProcess, stdout_and_stderr: str,
    # outfile: Path (derived output dataset), matrix: Path (3dDeconvolve X-matrix)
```

Persisted YAML log schema written by `AFNI.write_logs`:

```yaml
Start time: 2026-01-01 12:00:00.000000
End time: 2026-01-01 12:00:04.250000
Total time to run program: "0:00:04.250000"
Return code: 0
__repr__: "AFNI(program='3dTcat', args=[...], working_directory=PosixPath(...))"
stdout and stderr:
  - "line 1"
  - "line 2"
```

### 5.2 NeuroPath Entity Model (`benlib/neuropath.py`)

`NeuroPath` wraps a filesystem path, implements `os.PathLike` via `__fspath__`, and exposes cached BIDS and AFNI structural metadata:
- `is_afni -> bool`: distinguishes AFNI `HEAD` or `BRIK` datasets from NIfTI or generic files.
- `prefix -> str` and `view -> str`: separates an AFNI dataset stem from its coordinate view suffix (`+orig`, `+acpc`, `+tlrc`); non-AFNI files return `path.stem` as `prefix`.
- `dictionary -> Dict[str, Union[str, bool]]`: splits `prefix` (if AFNI) or `path.stem` on `"_"`. Segments containing `"-"` map `key: value` (for example `sub-101` becomes `{"sub": "101"}`); hyphenless suffix segments (such as `bold` or `T1w`) map `segment: True`. `__getitem__(key)` delegates into this dictionary.

### 5.3 Atlas Model (`benlib/atlas.py`)

`Atlas` is a dataclass parameterized by `lower_resolution: bool` (selecting 2 mm vs 1 mm MNI152NLin2009cAsym carpet segmentation):
- `_MNI_dir -> Path`: directory containing TemplateFlow files for `"MNI152NLin2009cAsym"`.
- `_image -> nibabel.nifti1.Nifti1Image`: loads `tpl-MNI152NLin2009cAsym_res-01_desc-carpet_dseg.nii.gz` (or `res-02` when `lower_resolution == True`).
- `_translation_dictionary -> Dict[int, str]`: parsed from tab-delimited `tpl-MNI152NLin2009cAsym_desc-carpet_dseg.tsv` mapping `"index"` to `"name"`.
- `translation_array -> numpy.array`: 3D string array matching voxel coordinates to region names; indexed by `__getitem__((x, y, z)) -> str`.
- **Masking Invariant**: Following `numpy.ma.masked_array` semantics, `get_3d_mask` and `get_4d_mask` set voxels inside `region` to `False` (unmasked, kept) and all other voxels to `True` (masked out).

### 5.4 Neuroimaging Wrapper Models and BIDS Artifacts

| Model or Artifact | File Source | Structure & Field Invariants |
|---|---|---|
| `Dat` | `benlib/dat.py` | `path: Path`; `dataframe: pandas.DataFrame` (whitespace-collapsed integer columns); `trial_codes: list` (column index 2); `durations: list[float]` (column index 4, seconds); `average_duration: float` (arithmetic mean of `durations`) |
| `Nifti` | `benlib/nifti.py` | `path: Path`; `nibabel_object`; `header`; `number_of_volumes = header["slice_end"] - header["slice_start"] + 1`; `repetition_time = header["pixdim"][4]` |
| `Vmrk` | `benlib/vmrk.py` | BrainVision marker wrapper providing `.timings()` consumed by BIDS metadata scripts |
| BIDS `events.tsv` | BIDS metadata scripts | Tab-delimited text with header `onset\tduration` (in seconds; Leipzig hardcodes duration `"4"`; Contrascan uses `Dat` average duration) |
| BIDS Sidecar `.json` | BIDS metadata scripts | Functional sidecars store `TaskName`, `RepetitionTime`, and `SliceTiming`; Leipzig `phasediff.json` copies echo times from `magnitude1.json` and `magnitude2.json` |
| `workflow_info.json` | `FirstLevel`, `SecondLevel`, `Pipeline` | JSON audit record storing timestamps, elapsed duration string, subject ID(s), analysis titles (`firstlevel_name`, `analysis_name`), `regressor_names` or `how_many_trs_to_remove`, and `sys.argv` |
| SCADS `.atg` and `.at` | `Libas/spec2SNR.m`, `Libas/spec2bin.m` | 2D channel-by-frequency matrix `AvgMat` plus 12 companion metadata arrays (`File`, `Path`, `FilePath`, `NTrialAvgVec`, `StdChanTimeMat`, `SampRate`, `AvgRef`, `Version`, `MedMedRawVec`, `MedMedAvgVec`, `EegMegStatus`, `NChanExtra`) |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No network servers, REST routes, or RPC endpoints exist in this repository. All interfaces consist of CLI scripts, Python module APIs, external binary subprocess invocations, SLURM batch scripts, and MATLAB function calls.

### 6.1 Python CLI Scripts (`benlib`)

| Script Path | Entry Callable & Parameters | Primary Inputs & Outputs |
|---|---|---|
| `benlib/bidsify_the_paths_of_the_bopscanner_dataset.py` | `main(input_dir, bids_dir)` | Recursively classifies `.nii`, `.dat`, `.eeg`, `.vhdr`, `.vmrk` files; copies into BIDS `sub-<id>` `anat`, `func`, `eeg` folders |
| `benlib/bidsify_the_paths_of_the_contrascan_dataset.py` | `main(input_dir, bids_dir)` | Same BIDS path transformation tailored to Contrascan raw layout |
| `benlib/bidsify_the_metadata_of_the_bopscanner_dataset.py` | `main(bids_dir)` | Reads `.vmrk`, `.dat`, `.nii` under `bids_dir`; writes functional `.tsv`, `.json`, and root `dataset_description.json` |
| `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py` | `main(input_dir)` | Builds subject-by-filetype DataFrame; writes functional `.tsv`, `.json`, and `dataset_description.json` |
| `benlib/bidsify_the_metadata_and_paths_of_the_leipzig_dataset.py` | `main(input_dir, bids_dir, exclude_fieldmaps)` | Copies raw files to sourcedata, zero-pads JSON acquisition IDs, copies BIDS files, patches task and fieldmap JSONs, writes `events.tsv` and `dataset_description.json` |
| `benlib/extract_onsets_from_vrmk_files.py` | `main(input_dir, output_dir, offset)` | Globs `*.vmrk` recursively; writes `<stem>_onsets.txt` with one float onset per line |
| `benlib/fix_eeg_headers.py` | `main(bids_dir)` | Patches `DataFile=` in `*.vhdr` and `*.vmrk`, and `MarkerFile=` in `*.vhdr` under BIDS subject `eeg` directories |
| `benlib/run_fmriprep_on_hipergator.py` | `write_script(script_path, time_requested, email_address, number_of_processors, qos, subject_id, bids_dir, singularity_image_path)` | Generates SLURM script invoking Singularity fMRIPrep per subject and submits it via `subprocess` |
| `benlib/preprocess_and_deconvolve_using_basic_afni_pipeline.py` | `Pipeline(bids_dir, subject_id)` | Runs 11 AFNI preprocessing and QC stages for one subject |
| `benlib/preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py` | `Pipeline(bids_dir, subject_id, how_many_trs_to_remove)` | Extracts onset files from events TSV, executes `afni_proc.py`, writes `workflow_info.json` |
| `benlib/deconvolve_using_fmriprep_results.py` | `FirstLevel(bids_dir, subject_id, regressor_names, outputs_title)` | Smooths, scales, and runs `3dDeconvolve` + `3dREMLfit` per task on fMRIPrep derivatives; writes `workflow_info.json` |
| `benlib/analyze_between_subjects_using_afni_proc_results.py` | `SecondLevel(subject_ids, bids_dir)` | Runs group `3dttest++`, `3dMEMA`, `3dTcat`, copies `TT_N27+tlrc` underlay, writes `workflow_info.json` |
| `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py` | `SecondLevel(subject_ids, bids_dir, firstlevel_name, secondlevel_name, tasks_to_compare)` | Runs single-task and paired-task `3dttest++`, `3dMEMA`, `3dTcat`, fetches MNI underlay, writes `workflow_info.json` |

### 6.2 External Binary, File Format, and MATLAB Interfaces

- **AFNI Subprocess Protocol**: `AFNI` executes binaries via `subprocess` inside `working_directory`, captures combined stdout and stderr, records process exit code in `"Return code"`, and inspects sub-brick names via `nibabel.load(path).header.info['BRICK_LABS'].split("~")`.
- **TemplateFlow API**: `templateflow.api.get("MNI152NLin2009cAsym")` resolves cached or remotely fetched standard MNI anatomical and carpet-segmentation NIfTI and TSV assets.
- **BrainVision Header Protocol**: `.vhdr` and `.vmrk` files contain key-value header lines (`DataFile=<name>\n`, `MarkerFile=<name>\n`); marker positions are integer sample indices at 5000 Hz.
- **MATLAB SCADS Interface**:
  - `spec2SNR(filemat, bin, extension)` (`Libas/spec2SNR.m`): `filemat` is an `N x M` character matrix of `.atg` paths; `bin` is a 1-based integer frequency index; `extension` is a string tag inserted into `<FilePath>.<extension>.SNR.at`.
  - `spec2bin(filemat, bin, extension)` (`Libas/spec2bin.m`): identical inputs; writes `<FilePath>.<extension>.bin.at`.
  - Both delegate binary reading and writing to `ReadAvgFile` and `SaveAvgFile`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Idempotent AFNI Subprocess Runner and Matrix Extraction (`benlib/afni.py`)

`AFNI` enforces deterministic skip-on-rerun caching using exact `__repr__` equality against `{program}_log.yaml`. When capturing numeric stdout outputs (such as `3dToutcount` or `3dROIstats`), `_write_matrix` retains only lines composed exclusively of digits, spaces, tabs, and periods.

```python
def run_afni_command(self):
    self.start_time = datetime.now()
    self.working_directory = Path(self.working_directory).absolute()
    self.log_path = Path(self.working_directory, f"{self.program}_log.yaml")
    self.working_directory.mkdir(parents=True, exist_ok=True)
    if self.has_ran_before:  # True iff log_path exists and read_yaml(log_path)["__repr__"] == repr(self)
        return
    self.process = subprocess.run([self.program, *self.args], cwd=self.working_directory,
                                  stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
    self.stdout_and_stderr = self.process.stdout
    self.end_time = datetime.now()
    # Matrix filter: keep lines with no character outside [\t0-9. ]
    matrix_lines = [ln for ln in self.stdout_and_stderr.splitlines()
                    if not re.search(r"[^\t0-9. ]", ln)]
    self.write_logs(self.log_path)
```

### 7.2 BIDS Path Classification, Acquisition Padding, and Slice Timing

1. **Subject ID & File Type Classification**:
   - `subject_id_of` (in Bopscanner and Contrascan path scripts) extracts the first three consecutive digits via regex `[0-9][0-9][0-9]`.
   - `filetype_of` classifies `.vmrk`, `.eeg`, `.vhdr` as `"eeg"`; `.dat` as `"dat"`; `.nii` containing `"sT1W"` in `path.stem` as `"anat"`; remaining `.nii` files as `"func"`; everything else as `"unsorted"`.
   - `copy_files_to_their_new_homes` creates missing parent directories and copies only when `not new_path.exists()`.
2. **Leipzig Dataset Rules (`benlib/bidsify_the_metadata_and_paths_of_the_leipzig_dataset.py`)**:
   - Copies raw tree into sourcedata (`copy_all_paths_to_sourcedata`), then renames all `*.json` files so trailing single-digit acquisition indices are zero-padded to two digits (`fix_acquisition_numbers_of_json_files_in` via `acquisition_number_of`).
   - Maps paths into BIDS (omitting fieldmaps when `exclude_fieldmaps` is truthy), appends `"TaskName"` to every `*_task-*.json` under `func`, and reads echo times from matching `sub-*_magnitude1.json` and `sub-*_magnitude2.json` via `the_path_that_matches` and `value_of_key_in_json_file` to patch `*_phasediff.json` under `fmap`.
   - Reads each `*.txt` under `onset_textfiles`, strips whitespace per line, and emits `onset\tduration` TSVs with fixed duration `"4"`.
3. **Interleaved Ascending Slice Timings**:
   - `calculate_slice_timings(repetition_time, volume_count)` (and inner `calculate_slice_timings_given`) computes ascending interleaved (`+` direction) slice acquisition offsets across the TR (`repetition_time` distributed over `volume_count` slices, assigning odd-indexed or even-indexed slices sequentially across two interleaved passes from `0` to `TR * (n - 1) / n`).

### 7.3 BrainVision Onset Conversion and Header Repair

- **Onset Extraction (`benlib/extract_onsets_from_vrmk_files.py`)**: For each `*.vmrk` discovered by `rglob`, `get_start_time` locates the fMRI scan start sample index, `_get_raw_timings` parses stimulus marker sample indices via `get_timing`, `_clean_timings` converts sample indices to seconds at 5000 Hz, and `get_timings` adds `offset`:
  `onset_seconds = (raw_time - start_time) / 5000 + offset`
  `output_txt` writes one timestamp per line to `<vmrk_stem>_onsets.txt`.
- **Header Repair (`benlib/fix_eeg_headers.py`)**: For every `*.vhdr` in BIDS `sub-*` `eeg` folders, `fix_datafile` replaces regex `(?<=DataFile=).+?(?=\n)` with `path.with_suffix(".eeg").name`, and `fix_markerfile` replaces `(?<=MarkerFile=).+?(?=\n)` with `path.with_suffix(".vmrk").name`. For every `*.vmrk`, only `fix_datafile` runs.

### 7.4 fMRI Preprocessing, First-Level GLM, and Second-Level Statistics

1. **Basic Manual AFNI Pipeline (`benlib/preprocess_and_deconvolve_using_basic_afni_pipeline.py`)**: `Pipeline` executes 11 deterministic single-subject stages in order: `warp` -> `align_epi_anat` -> `auto_tlrc1` -> `calc1` -> `resample` -> `tshift` -> `volreg` -> `merge` -> `roistats` -> `plot1` -> `outcount`.
2. **`afni_proc.py` Pipeline (`benlib/preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py`)**: `_extract_onsets` converts BIDS `events.tsv` via `pandas` into stimulus timing files, `afni_proc` invokes AFNI's `afni_proc.py` slicing `how_many_trs_to_remove` initial TRs, and `write_report` writes `workflow_info.json`.
3. **fMRIPrep First-Level Deconvolution (`benlib/deconvolve_using_fmriprep_results.py`)**: For each subject task:
   - `merge(task_name)`: spatial smoothing with `3dmerge`.
   - `tstat(task_name)`: voxel-wise temporal mean with `3dTstat`.
   - `calc(task_name)`: percent signal change via `3dcalc -float -a <3dmerge_out> -b <3dTstat_out> -expr "((a - b) / b) * 100" -prefix sub-<id>_task-<task>_bold_scaled` (passed without internal whitespace around `-expr`).
   - `_split_columns_into_text_files`: extracts individual confound and event columns from TSV files into 1D regressor files.
   - `deconvolve(task_name)`: builds GLM design matrix and OLS bucket with `3dDeconvolve` using selected `regressor_names`.
   - `remlfit(task_name)`: executes `3dREMLfit -matrix <deconvolve_matrix> -input <3dcalc_out> -fout -tout`.
4. **Second-Level Group Analysis (`benlib/analyze_between_subjects_using_afni_proc_results.py` and `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py`)**:
   - Inspects sub-brick labels from the first subject's `deconvolve_outfile` (for `ttest`) or `reml_outfile` (for `mema`) using `subbrick_labels_of`.
   - Runs `3dttest++` and `3dMEMA` (single-task against zero, and in the fMRIPrep variant optionally two-task comparisons between `task_name` and `comparison_task`).
   - Calls `concatenate` to stack matching sub-bricks across subjects via `AFNI(program="3dTcat", args=["-tr", "2", f"{path}[{label}]", ...], working_directory=...)`.
   - Copies anatomical underlays: `download_TT_N27_brain_into` copies `TT_N27+tlrc.BRIK.gz` and `TT_N27+tlrc.HEAD` from `Path(Path.home(), "abin")`; `download_MNI_brain_into` retrieves MNI templates via `templateflow.api`.

### 7.5 Vectorized MNI Atlas Masking (`benlib/atlas.py`)

```python
def _replace_using_dict(self, array: numpy.array, dictionary: Dict) -> numpy.array:
    keys = numpy.array(list(dictionary.keys()))
    values = numpy.array(list(dictionary.values()))
    mapping_array = numpy.zeros(keys.max() + 1, dtype=values.dtype)
    mapping_array[keys] = values
    return mapping_array[array]

def mask_image(self, image, region: str) -> numpy.ma.masked_array:
    image_array = image.get_fdata()
    assert image_array.ndim in (3, 4), "Image must be 3-dimensional or 4-dimensional."
    mask = (self.get_3d_mask(region) if image_array.ndim == 3
            else self.get_4d_mask(region, image_array.shape[3]))
    return numpy.ma.masked_array(image_array, mask=mask)
```

`get_4d_mask` expands the 3D boolean array along axis `-1` with `numpy.repeat(mask_3d[..., numpy.newaxis], fourth_dimension_length, axis=-1)`.

### 7.6 MATLAB SCADS Spectral Extraction (`Libas/spec2SNR.m`, `Libas/spec2bin.m`)

```matlab
function [] = spec2SNR(filemat, bin, extension)
    for fileindex = 1 : size(filemat, 1)
        [AvgMat, File, Path, FilePath, NTrialAvgVec, StdChanTimeMat, ...
         SampRate, AvgRef, Version, MedMedRawVec, MedMedAvgVec, EegMegStatus, NChanExtra] = ...
            ReadAvgFile(deblank(filemat(fileindex, :)));
        b = AvgMat(:, bin);
        c = b ./ mean(AvgMat(:, [bin-5:bin-2 bin+2:bin+5]), 2);
        SaveAvgFile([FilePath '.' extension '.SNR.at'], c, NTrialAvgVec, StdChanTimeMat, ...
            SampRate, MedMedRawVec, MedMedAvgVec, EegMegStatus);
    end
```

`spec2SNR` computes each channel's ratio of target frequency `bin` amplitude against the mean of 8 flanking bins (offsets `-5..-2` and `+2..+5`, excluding immediate neighbors `bin - 1` and `bin + 1` to avoid spectral leakage). `spec2bin` omits the denominator division and writes `b` directly to `[FilePath '.' extension '.bin.at']`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration and Environment Assumptions

| Parameter or Resource | Location | Default or Expected Behavior |
|---|---|---|
| Dataset constants | `benlib/settings.py` | Imported by `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py` (such as `FILETYPES` classification constants) |
| Module search path | `PYTHONPATH` | Must include the `benlib` directory so sibling bare imports resolve |
| AFNI toolchain & templates | `PATH`, `HOME` `abin` | AFNI binaries must be executable on `PATH`; `TT_N27+tlrc.BRIK.gz` and `TT_N27+tlrc.HEAD` must reside inside user home `abin` |
| TemplateFlow cache | `TEMPLATEFLOW_HOME` | Auto-downloads `"MNI152NLin2009cAsym"` assets on first `templateflow.api.get` call (requires outbound network unless pre-cached) |
| SLURM job parameters | CLI args in `benlib/run_fmriprep_on_hipergator.py` | Explicit `time_requested`, `email_address`, `number_of_processors`, `qos`, `subject_id`, `bids_dir`, `singularity_image_path` |
| `analysis_name` fallback | `SecondLevel.__init__` (fMRIPrep variant) | Defaults to `firstlevel_name` unless `secondlevel_name` is non-empty |

### 8.2 Error Taxonomy and Observed Source-Code Edge Cases

A faithful yet hardened reimplementation must account for these concrete error modes and quirks observed in the source:

- **Strict Single-Match Globbing (`benlib/reference.py`)**: `the_path_that_matches` raises an error if zero or two-or-more paths match `pattern` in `in_directory`, enforcing deterministic file resolution.
- **YAML Deserialization Security (`benlib/afni.py`)**: `read_yaml` uses `yaml.UnsafeLoader` because `write_logs` serializes raw `datetime` instances. Reimplementations should serialize ISO-8601 strings and switch to `yaml.safe_load` unless exact legacy log compatibility is required.
- **Cache Invalidation Brittleness (`benlib/afni.py`)**: `has_ran_before` compares exact `__repr__` strings; changing argument order, whitespace, or absolute path formatting triggers full re-execution.
- **Hardcoded Anchor Subjects**: `write_dataset_description` indexes subject `"101"` in `benlib/bidsify_the_metadata_of_the_bopscanner_dataset.py` and `"107"` in `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py`, raising `KeyError` if those subjects are absent; reimplementations should derive the BIDS root directly from `bids_dir`.
- **Attribute and Method Mismatches in Original Source**:
  1. `Atlas.get_3d_mask` (`benlib/atlas.py`) references `self.atlas_array`, whereas the cached property is named `translation_array`. Bind both or standardize on `translation_array`.
  2. `Dat.__init__` (`benlib/dat.py`) assigns `self.average_duration` as a `float`, whereas `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py` invokes `file_dataframe[subject]["dat"].average_duration()` as a method.
  3. `Nifti.__init__` (`benlib/nifti.py`) stores `header["slice_end"] - header["slice_start"] + 1` (the slice count per volume, used for slice timing) under the attribute name `number_of_volumes`.
- **Boundary and Regex Edge Cases**:
  - `Libas/spec2SNR.m` fails with an out-of-bounds index if `bin <= 5` or `bin + 5 > size(AvgMat, 2)`. `Libas/spec2bin.m` omits `deblank` on `filemat` rows, which fails if padded paths contain trailing spaces.
  - `benlib/bidsify_the_paths_of_the_contrascan_dataset.py` iterates raw `rglob("*")` including directories, whereas the Bopscanner counterpart filters `not path.is_dir()`.
  - `fix_datafile` and `fix_markerfile` (`benlib/fix_eeg_headers.py`) raise `AttributeError` if `DataFile=` or `MarkerFile=` is missing, and use `str.replace` globally rather than replacing only the matched header field.
  - `benlib/extract_onsets_from_vrmk_files.py` spells `vrmk` in its filename while globbing `*.vmrk` and hardcoding a 5000 Hz BrainVision sampling rate.
- **Deployment**: Local workstation runs execute Python scripts and MATLAB directly; cluster runs submit Singularity-backed fMRIPrep jobs via SLURM using `benlib/run_fmriprep_on_hipergator.py`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Environment Setup, Run, and Verification Commands

No compilation step is required. Install Python 3.8+ dependencies, verify AFNI tools on `PATH`, and add `benlib` to `PYTHONPATH`:

```bash
python3 -m pip install nibabel numpy pandas PyYAML templateflow
export PYTHONPATH="$(pwd)/benlib:${PYTHONPATH}"
python3 benlib/extract_onsets_from_vrmk_files.py --help
python3 benlib/fix_eeg_headers.py --help
python3 benlib/deconvolve_using_fmriprep_results.py --help
```

In MATLAB, add `Libas` recursively (`addpath(genpath('Libas'))`) and invoke `spec2SNR(filemat, bin, extension)` or `spec2bin(filemat, bin, extension)` with an `N x M` character matrix of SCADS `.atg` paths.

Because no automated test suite exists beyond `_test_logged` in `benlib/neurologging.py`, verify a reimplementation with targeted unit and integration tests:
1. Unit-test `NeuroPath.dictionary`, `NeuroPath.is_afni`, `NeuroPath.prefix`, `Dat._as_dataframe`, `Dat._durations`, `Nifti.__init__`, `the_path_that_matches` (0, 1, and 2 matches), `_clean_timings`, `fix_datafile`, `fix_markerfile`, and `Atlas._replace_using_dict` + 3D and 4D masking on synthetic NumPy arrays.
2. Mock `subprocess.run` to verify `AFNI.has_ran_before` idempotent skipping, YAML log schema keys, and `_write_matrix` numeric line filtering.
3. Verify `Libas/spec2SNR.m` and `Libas/spec2bin.m` numerically against synthetic 2D channel-by-frequency matrices (checking flanking bins `bin-5:bin-2` and `bin+2:bin+5`).

### 9.2 Ordered Reimplementation Steps

1. **Core Utilities**: Implement `benlib/reference.py`, `benlib/neurologging.py`, `benlib/neuropath.py`, `benlib/dat.py`, `benlib/nifti.py`, `benlib/vmrk.py`, and `benlib/settings.py`, fixing the `Dat.average_duration` callable mismatch.
2. **Subprocess & Atlas Layer**: Implement `benlib/afni.py` (`AFNI`, `subbrick_labels_of`, YAML helpers) and `benlib/atlas.py` (`Atlas`, binding `translation_array` consistently in `get_3d_mask`).
3. **EEG & BIDS Converters**: Implement `benlib/extract_onsets_from_vrmk_files.py`, `benlib/fix_eeg_headers.py`, and the five `benlib/bidsify_*.py` scripts using a shared `calculate_slice_timings` routine and non-hardcoded BIDS root derivation.
4. **HPC & Single-Subject fMRI Pipelines**: Implement `benlib/run_fmriprep_on_hipergator.py`, `benlib/preprocess_and_deconvolve_using_basic_afni_pipeline.py`, `benlib/preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py`, and `benlib/deconvolve_using_fmriprep_results.py`.
5. **Group-Level Statistics**: Implement `benlib/analyze_between_subjects_using_afni_proc_results.py` and `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py` with `3dttest++`, `3dMEMA`, `3dTcat`, and underlay retrieval.
6. **MATLAB Signal Processing**: Implement SCADS spectral readers and writers (`ReadAvgFile`, `SaveAvgFile`), `Libas/spec2SNR.m`, `Libas/spec2bin.m`, and the needed domain-specific `Libas` transforms (average referencing, CSD, wavelets, phase correlation, and batch runners).

### Grounded Source Provenance

- **Inspected Root & MATLAB Files**: `README.md`, `Libas/spec2SNR.m` (`spec2SNR`, `ReadAvgFile`, `SaveAvgFile`), `Libas/spec2bin.m` (`spec2bin`, `ReadAvgFile`, `SaveAvgFile`).
- **Inspected Python Core Modules & Symbols**:
  - `benlib/afni.py`: `AFNI`, `AFNI.__post_init__`, `AFNI.has_ran_before`, `AFNI.write_logs`, `AFNI._write_matrix`, `subbrick_labels_of`, `save_yaml`, `read_yaml`
  - `benlib/analyze_between_subjects_using_afni_proc_results.py`: `SecondLevel`, `SecondLevel.__init__`, `SecondLevel.__repr__`, `SecondLevel.ttest`, `SecondLevel.mema`, `SecondLevel.write_report`, `SecondLevel.concatenate`, `SecondLevel.download_TT_N27_brain_into`
  - `benlib/analyze_between_subjects_using_deconvolved_fmriprep_results.py`: `SecondLevel`, `SecondLevel.__init__`, `SecondLevel.__repr__`, `SecondLevel.ttest`, `SecondLevel.mema`, `SecondLevel.write_report`, `SecondLevel.concatenate`, `SecondLevel.download_MNI_brain_into`
  - `benlib/atlas.py`: `Atlas`, `Atlas.__getitem__`, `Atlas._image`, `Atlas._translation_dictionary`, `Atlas._MNI_dir`, `Atlas.translation_array`, `Atlas.mask_image`, `Atlas.get_4d_mask`, `Atlas.get_3d_mask`, `Atlas._replace_using_dict`
  - `benlib/bidsify_the_metadata_and_paths_of_the_leipzig_dataset.py`: `main`, `copy_all_paths_to_sourcedata`, `fix_acquisition_numbers_of_json_files_in`, `create_dictionary_of_old_and_new_paths`, `copy_files_to_their_new_homes`, `fix_jsons_in`, `add_dataset_description_to`, `write_tsvs`, `filetype_of`, `subject_id_of`, `acquisition_number_of`
  - `benlib/bidsify_the_metadata_of_the_bopscanner_dataset.py`: `main`, `filter_useful_paths_into_a_dataframe`, `write_func_tsvs`, `write_func_jsons`, `write_dataset_description`, `filetype_of`
  - `benlib/bidsify_the_metadata_of_the_contrascan_dataset.py`: `main`, `organize_files`, `write_func_tsvs`, `write_func_jsons`, `write_dataset_description`, `get_subject_id`, `extract_file`, `get_file_type`, `calculate_slice_timings`
  - `benlib/bidsify_the_paths_of_the_bopscanner_dataset.py`, `benlib/bidsify_the_paths_of_the_contrascan_dataset.py`: `main`, `create_dictionary_of_old_and_new_paths`, `copy_files_to_their_new_homes`, `filetype_of`, `subject_id_of`
  - `benlib/dat.py`: `Dat`, `Dat.__init__`, `Dat._durations`, `Dat._as_dataframe`
  - `benlib/deconvolve_using_fmriprep_results.py`: `FirstLevel`, `FirstLevel.__init__`, `FirstLevel.__repr__`, `FirstLevel.merge`, `FirstLevel.tstat`, `FirstLevel.calc`, `FirstLevel.deconvolve`, `FirstLevel.remlfit`, `FirstLevel.write_report`, `FirstLevel._split_columns_into_text_files`
  - `benlib/extract_onsets_from_vrmk_files.py`: `main`, `get_timings`, `_clean_timings`, `_get_raw_timings`, `get_line_list`, `output_txt`, `get_start_time`, `get_timing`
  - `benlib/fix_eeg_headers.py`: `main`, `fix_markerfile`, `fix_datafile`
  - `benlib/neurologging.py`: `logged`, `save_yaml`, `_test_logged`
  - `benlib/neuropath.py`: `NeuroPath`, `NeuroPath.__post_init__`, `NeuroPath.__fspath__`, `NeuroPath.__getitem__`, `NeuroPath.__str__`, `NeuroPath.path`, `NeuroPath.prefix`, `NeuroPath.view`, `NeuroPath.dictionary`, `NeuroPath.is_afni`
  - `benlib/nifti.py`: `Nifti`, `Nifti.__init__`
  - `benlib/preprocess_and_deconvolve_the_contrascan_dataset_using_afniproc.py`: `Pipeline`, `Pipeline.__init__`, `Pipeline.__repr__`, `Pipeline.afni_proc`, `Pipeline.write_report`, `Pipeline._extract_onsets`
  - `benlib/preprocess_and_deconvolve_using_basic_afni_pipeline.py`: `Pipeline`, `Pipeline.__init__`, `Pipeline.__repr__`, `Pipeline.warp`, `Pipeline.align_epi_anat`, `Pipeline.auto_tlrc1`, `Pipeline.calc1`, `Pipeline.resample`, `Pipeline.tshift`, `Pipeline.volreg`, `Pipeline.merge`, `Pipeline.roistats`, `Pipeline.plot1`, `Pipeline.outcount`
  - `benlib/reference.py`: `subject_id_of`, `task_name_of`, `the_path_that_matches`, `append_to_json_file`, `value_of_key_in_json_file`, `stem_of`
  - `benlib/run_fmriprep_on_hipergator.py`: `write_script`, `subject_id_of`
- **Additional Tree-Verified Repository Paths**: `.DS_Store`, `.Rhistory`, `.gitattributes`, `.gitignore`, `LICENSE`, `benlib/README.md`, `benlib/settings.py`, `benlib/vmrk.py`, `Libas/APTmodel.m`, `Libas/APTmodel2.m`, `Libas/AVG_REF_UGA.m`, `Libas/AndreaTrialreject.m`, `Libas/AndreaWavelet.m`, `Libas/AndreaWaveletTertiles.m`, `Libas/Andreaprepro1.m`, `Libas/App2Csd.m`, `Libas/App2alpha.m`, `Libas/Array2Csd.m`, `Libas/BVA2mat3d.m`, `Libas/BatchABEEG.m`, `Libas/Batchbettina.m`, `Libas/Batchfrancesco.m`, `Libas/readMEGblink.m`, `Libas/4CA/CA_app.m`, `Libas/4MEG/BatchMEG_alt.m`, `Libas/4MinNorm/AVG_REF.m`, `Libas/4NIfTI_20140122/affine.m`, `Libas/4PCA_tools/PCA2samat.m`, `Libas/4PhasePACK/README.m`, `Libas/4PhasePACK/circcor.m`, `Libas/4Tsquare/ForTsquare.m`, `Libas/4data/129HCL.CartAscii`, `Libas/4develop/Adjar.m`, `Libas/4develop/specpredict.m`, `Libas/4egi/BatchOperant.m`, `Libas/4fieldtrip/BEMscript_as.m`, `Libas/4fmri/dicom2nifti.m`, `Libas/4helpers/lorenz.m`, `Libas/4mneandwav/Agauss.m`, `Libas/4realtimeAK/ft_realtime_feedbackAK.m`, `Libas/4sbdy_else/AutoCrossCorr.m`, `Libas/4sbdy_else/Readme.rtf`, `Libas/4scriptsandpipelines/AlonFullScript.m`, `Libas/4scriptsandpipelines/specpredict.m`, `Libas/4spm/Firstlevel.m`, `Libas/4testingstuff/testingPLIdiff.m`, `Libas/4tools/atg2app.m`.