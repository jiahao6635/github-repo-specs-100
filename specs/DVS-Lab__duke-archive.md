# DVS-Lab/duke-archive — Reimplementation Specification

- **Rank**: 59
- **Repository**: `DVS-Lab/duke-archive`
- **URL**: https://github.com/DVS-Lab/duke-archive
- **Commit / Snapshot**: `8d127f18d5930803410e716a4b62aac7d4aa4beb` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`DVS-Lab/duke-archive` is an MIT-licensed archive (`LICENSE`, `README.md`) of batch neuroimaging processing pipelines originally authored for Duke University's Brain Imaging and Analysis Center (BIAC) high-performance computing cluster. Across 3,820 total files (3,445 filtered source and script files totaling 16,470,407 code bytes), the repository coordinates multi-study functional MRI (fMRI) preprocessing, quality assurance (QA), registration, statistical modeling, connectivity analysis, and workspace cleanup on Sun Grid Engine (SGE).

**Core capabilities:**
- Throttled SGE batch job fan-out across subject, session, and run rosters for multiple neuroimaging studies (`HighRes.01`, `GT_Scripts`, `Imagene.01`, `Imagene.02`, `IG02_Scripts`, `SocReward.01`, `SocReward.02`, `SocReward.03`).
- End-to-end fMRI preprocessing: raw data conversion, orientation and datatype remediation, B0 fieldmap unwarping, whole-brain EPI correction, brain masking, pre-statistics, nuisance unconfounding, motion reporting, and preprocessing verification.
- Multi-paradigm statistical inference: first-level through third-level GLM (FEAT), Featquery ROI extraction, Psychophysiological Interaction (PPI), MELODIC ICA, five root-level Dual Regression variants, nonparametric `randomise` permutation testing, 2x2 ANOVA group modeling, event statistics, and Multi-Voxel Pattern Analysis (MVPA) including Sparse Multinomial Logistic Regression (SMLR).

**Explicit non-goals:** No web service, HTTP API, relational database, interactive UI, package manager manifest, container definition, raw neuroimaging binary storage, or automated test suite.

## 2. Tech Stack, Runtime, and Dependencies

The archive is an unbundled collection of interpreted cluster scripts with zero package manifests or lockfiles. Execution relies on a POSIX Linux HPC environment with Sun Grid Engine and pre-installed neuroimaging suites exposed via the Duke BIAC SGE environment script (`biac_sge.sh` in the host `etc` directory).

| Layer | Technology | Observed Scale & Role |
|---|---|---|
| Primary Scripting | GNU Bash and POSIX `sh` | 12,653,303 bytes (1,125 detected Bash scripts); SGE job drivers, worker pipelines, root dual-regression tools |
| Secondary Scripting | Python | 3,676,941 bytes (395 detected files); batch submitters (`GT_Scripts/submit_ALLprestats_fix.py`, `GT_Scripts/submit_check_preprocessing.py`) and MVPA helpers |
| Numerical Computing | MATLAB | 140,163 bytes (38 `.m` source files classified under extension detection as `objc`); study-specific modeling helpers |
| Cluster Scheduler | Sun Grid Engine (`qsub`) | Distributed job submission with `-v EXPERIMENT=<study>` environment injection and archived `.job` artifacts |
| Cluster Bootstrap | BIAC SGE init (`biac_sge.sh`) | Sourced via `source` in every observed worker script to bind cluster mounts, scratch storage, and neuroimaging binaries |
| Neuroimaging Suite | FSL (`feat`, `featquery`, `flirt`, `melodic`, `randomise`, `dual_regression`) | GLM modeling, ROI querying, linear registration, ICA decomposition, dual regression, and permutation inference |
| Conversion Toolchain | BXH Xcede (`bxh2analyze`) | Raw scan format conversion and orientation standardization (`Imagene.01/CR_scripts/bxh2analyze_orient2.sh`, `SocReward.03/bxh2analyze_orient2.sh`) |
| Shell Utilities | GNU Coreutils (`seq`, `sleep`, `date`) | Index loop generation, 5-second submission throttling, and optional delayed execution logging |

A critical runtime requirement emerges in `GT_Scripts/submit_GT_initialconvert.sh` and `HighRes.01/submit_GT_initialconvert.sh`: both scripts declare a Bourne `sh` shebang while executing Bash-only constructs (indexed arrays `SUBJECTS=(...)`, `${#SUBJECTS[@]}`, substring slicing `${SUBJ_FULL:0:4}`, and `let`). Reimplementations must execute under GNU Bash rather than strict POSIX `dash`.

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a **study-partitioned script monorepo** architecture rather than a shared reusable library. Each study folder encapsulates its own submission drivers, cluster worker scripts, specialized analysis subdirectories, and historical snapshots (`__old`, `feat_bkup`). Two major duplication pairs reflect iterative snapshot copying across studies:

1. **Exact Mirror (`GT_Scripts` and `HighRes.01`)**: All 29 referenced files in `GT_Scripts` match `HighRes.01` path-for-path, including identical `README.txt` model specifications and identical `submit_*.sh` scripts that both export `EXPERIMENT=HighRes.01`.
2. **Partial Mirror (`IG02_Scripts` and `Imagene.02`)**: Twelve analysis scripts across six nested areas are mirrored verbatim between both trees, while `IG02_Scripts` adds preprocessing QA utilities and `Imagene.02` adds dual-regression drivers and striatal parcellation pipelines.

| Top-Level Area | Representative Grounded Paths | Architectural Responsibility |
|---|---|---|
| Root Dual Regression | `dual_regression`, `dual_regression_new`, `dual_regression_new2`, `leech12_dual_regression`, `leech12_dual_regression_conf` | Iterative FSL dual-regression implementations, including Leech 2012 confound-adjusted variants |
| `HighRes.01` and `GT_Scripts` (Core) | `HighRes.01/README.txt`, `HighRes.01/GT_initialconvert.sh`, `HighRes.01/B0.sh`, `HighRes.01/GT_wholebrainEPI_fix.sh`, `HighRes.01/ALLprestats_fix.sh`, `HighRes.01/QA.sh`, `HighRes.01/make_mask.sh`, `HighRes.01/unconfound.sh`, `HighRes.01/cleanup.sh`, `GT_Scripts/README.txt`, `GT_Scripts/submit_B0.sh` | Complete high-resolution fMRI lifecycle: SGE submitters (`.sh` and `.py`), conversion, B0 unwarping, EPI fixing, diffeomorphic warping (`HighRes.01/make_EPI_diffeo.sh`), anatomical extraction (`HighRes.01/get_anats.sh`), motion graphics (`HighRes.01/get_motionPNG.sh`), QA, preprocessing audits (`HighRes.01/check_preprocessing.sh`), and legacy backups (`HighRes.01/__old/ALLprestats.sh`) |
| `HighRes.01` and `GT_Scripts` (Analyses) | `HighRes.01/GLM_stats/GT_L1_analysis.sh`, `HighRes.01/GLM_stats/L2_highres.sh`, `HighRes.01/PPI/L1_ppi.sh`, `HighRes.01/PPI/L2_m3_highres.sh`, `HighRes.01/MVPA/copydata.sh`, `HighRes.01/MVPA/mergedata.sh` (and exact `GT_Scripts` mirrors) | First-level and second-level high-resolution GLM, `m3` PPI connectivity models, and MVPA dataset staging and merging |
| `IG02_Scripts` and `Imagene.02` | `IG02_Scripts/acpc.sh`, `IG02_Scripts/QA.sh`, `Imagene.02/DR.sh`, `Imagene.02/DR2.sh`, `Imagene.02/StrParc/L1_smoothed_m07.sh`, `Imagene.02/StrParc/resting.sh`, `Imagene.02/ReplicationModel10/02_FQ.sh`, `Imagene.02/ReplicationModel10/02_FQ_1runsubs.sh`, `Imagene.02/framing_mvpa/MVPA_all_ROIs.sh`, `Imagene.02/framing_mvpa/MVPA_all_ROIs_perm.sh`, `Imagene.02/my_dual_regression/DR_randomise.sh`, `Imagene.02/my_dual_regression/DR_randomise_SNvsVTA.sh`, `Imagene.02/neglect_mvpa/get_SMLR_usage.sh`, `Imagene.02/neglect_mvpa/clusterfail.sh`, `Imagene.02/resting/flirt.sh`, `Imagene.02/resting/L1_resting.sh` | AC-PC alignment, datatype and scaling fixes (`Imagene.02/__old/FIX_datatype+scaling.sh`), resting-state FLIRT and L1, striatal parcellation (`m07`), dual regression (`SNvsVTA` randomise), Featquery with 1-run subject branching, framing MVPA with permutation testing, and neglect MVPA SMLR auditing |
| `Imagene.01` | `Imagene.01/CR_scripts/bxh2analyze_orient2.sh`, `Imagene.01/CR_scripts/bxh2analyze_orient_CR.sh`, `Imagene.01/ANOVA_2x2.sh`, `Imagene.01/ANOVA_2x2_n58.sh`, `Imagene.01/Cluster_Scripts/ANOVA_2x2_n58_m6.sh`, `Imagene.01/Cluster_Scripts/ANOVA_2x2_n58_m7.sh`, `Imagene.01/resting/FQ.sh`, `Imagene.01/resting/L1_resting.sh`, `Imagene.01/resting_VMPFC/L1_resting.sh`, `Imagene.01/resting_VMPFC/L1_resting_NL.sh` | BXH orientation conversion, group 2x2 ANOVA (`n=58`, models `m6` and `m7`), resting-state Featquery, and linear plus nonlinear (`NL`) VMPFC resting-state L1 |
| `SocReward.01` | `SocReward.01/anat2func_flirt.sh`, `SocReward.01/feat/level2_linear.sh`, `SocReward.01/feat/linear_increase.sh`, `SocReward.01/L2_paired.sh`, `SocReward.01/3rdlevel/submit_L3_1cope.sh`, `SocReward.01/3rdlevel/L3_1cope.sh`, `SocReward.01/featquery/featquery_short10.sh`, `SocReward.01/melodic/melodic_1run.sh`, `SocReward.01/PPI/delayed_submit.sh`, `SocReward.01/PPI/flirt_mask2func.sh`, `SocReward.01/eventstats/ES`, `SocReward.01/eventstats/ES_opts`, `SocReward.01/maskfix/mask_fix_submit.sh`, `SocReward.01/submitscript/smart_submit.sh` | Full social reward pipeline: FEAT L2 linear and paired models, L3 single-COPE group stats, MELODIC single-run ICA, Featquery, PPI with delayed submission, event-related statistics, mask repair, smart cluster queuing, and ad-hoc utilities (`SocReward.01/NEW_FOR_ALON/crap_remover.sh`) |
| `SocReward.02` and `SocReward.03` | `SocReward.02/DR_randomise.sh`, `SocReward.02/__old/2ndLvl_feat.sh`, `SocReward.02/scripts_from_munin/compute_spatialcorr.sh`, `SocReward.02/11441/fsl_13298_1.job`, `SocReward.03/bxh2analyze_orient2.sh`, `SocReward.03/new_Analyses/SR03_randomise.sh` | Dual-regression `randomise`, spatial correlation computation, archived per-subject FSL SGE `.job` records (7 subjects), BXH conversion, and `SR03` permutation inference |

## 4. Entry Points and Execution Flow

No single binary or unified CLI orchestrator exists; operators invoke study-specific **submission drivers** interactively on an SGE login node from within the study directory. Each driver enqueues one SGE job per subject or `(subject, functional_index, run)` tuple, and every worker script bootstraps its cluster environment by sourcing `biac_sge.sh` from the host `etc` directory before running neuroimaging commands.

```text
Operator Shell (cwd = target study folder, e.g. HighRes.01)
  |
  v
Submission Driver (submit_*.sh or submit_*.py, e.g. HighRes.01/submit_B0.sh)
  |-- iterates hardcoded cohort roster (SUBJ, SUBJECTS, or F x SUBJ x R)
  |-- invokes: qsub -v EXPERIMENT=HighRes.01 <worker.sh> <positional_args...>
  |-- throttles loop: sleep 5s
  v
SGE Compute Node -> Worker Script (e.g. HighRes.01/B0.sh)
  |-- sources BIAC cluster environment (biac_sge.sh in host etc directory)
  |-- resolves study directories from EXPERIMENT + positional args
  |-- executes FSL, BXH, Python, or MATLAB processing stages
  |-- writes outputs back to shared study filesystem
```

**Canonical High-Resolution End-to-End Stage Order (`HighRes.01` and `GT_Scripts`):**
1. **Conversion**: `HighRes.01/submit_GT_initialconvert.sh` -> `HighRes.01/GT_initialconvert.sh` (`$SUBJ_FULL`, `$SUBJ`).
2. **Distortion & EPI Repair**: `HighRes.01/submit_B0.sh` -> `HighRes.01/B0.sh`; `HighRes.01/submit_GT_wholebrainEPI_fix.sh` -> `HighRes.01/GT_wholebrainEPI_fix.sh`.
3. **Anatomical, Registration & Masking**: `HighRes.01/get_anats.sh`, `HighRes.01/make_EPI_diffeo.sh`, and `HighRes.01/submit_make_mask.sh` -> `HighRes.01/make_mask.sh` (`$SUBJ`, `$F`, `$R`).
4. **Pre-Statistics & Unconfounding**: `HighRes.01/submit_ALLprestats_fix.py` -> `HighRes.01/ALLprestats_fix.sh` (replacing `HighRes.01/__old/ALLprestats.sh` and `HighRes.01/__old/ALLprestats_fix_tmp.sh`), plus `HighRes.01/unconfound.sh`.
5. **QA & Verification Gate**: `HighRes.01/submit_QA.sh` -> `HighRes.01/QA.sh`, `HighRes.01/get_motionPNG.sh`, and `HighRes.01/submit_check_preprocessing.py` -> `HighRes.01/check_preprocessing.sh`.
6. **Downstream Modeling**: GLM (`HighRes.01/GLM_stats/GT_L1_analysis.sh` -> `HighRes.01/GLM_stats/L2_highres.sh`), PPI (`HighRes.01/PPI/L1_ppi.sh` -> `HighRes.01/PPI/L2_m3_highres.sh`), and MVPA (`HighRes.01/MVPA/copydata.sh` -> `HighRes.01/MVPA/mergedata.sh`).
7. **Cleanup**: `HighRes.01/submit_cleanup.sh` -> `HighRes.01/cleanup.sh`.

Parallel entry points in other studies follow the same submitter-to-worker topology: `IG02_Scripts/__old/submit_FIX_datatype+scaling.sh`, `SocReward.01/3rdlevel/submit_L3_1cope.sh`, `SocReward.01/maskfix/mask_fix_submit.sh`, `SocReward.01/feat_bkup/model_1_submit.sh`, `SocReward.01/feat_bkup/model_2_submit.sh`, `SocReward.01/PPI/delayed_submit.sh`, and `SocReward.01/submitscript/smart_submit.sh`.

## 5. Core Data Models, Schemas, and State

All persistent state resides on a shared POSIX cluster filesystem partitioned by `EXPERIMENT`, subject identifier, and run index. There is no relational schema or centralized metadata store; instead, domain models are encoded directly in identifier conventions, inline cohort rosters, experimental design specifications, and SGE `.job` artifacts.

### 5.1 Identifier and Job Schemas

```text
ExperimentID   := <StudyName>.<Version>        # e.g., HighRes.01, Imagene.02, SocReward.01
SubjectID      := [0-9]{4,5}                   # 4-digit in HighRes.01; 4-5 digit in SocReward.02
SessionDate    := YYYYMMDD                     # e.g., 20111121
SessionID      := <SubjectID>_<SessionDate>    # SUBJ_FULL, e.g., 1026_20111121
DerivedSubjID  := SessionID[0:4]               # Bash slice ${SUBJ_FULL:0:4} -> SUBJ
MaskJobTuple   := (SUBJ, F, R)                 # F in {1}, R in {1, 2, 3, 4, 5}
FslJobArtifact := fsl_<SgeJobId>_<TaskIdx>.job # e.g., SocReward.02/11441/fsl_13298_1.job
```

### 5.2 Grounded Cohort State Matrix (`HighRes.01` and `GT_Scripts`)

| Driver Script | Active Cohort Size | Subject Selection & Ordering | Historical Commented State |
|---|---|---|---|
| `GT_Scripts/submit_GT_initialconvert.sh`, `HighRes.01/submit_GT_initialconvert.sh` | 6 sessions | `1026_20111121`, `1029_20111130`, `1030_20111201`, `1032_20111202`, `1034_20111206`, `1036_20111208` | Wave 1 (`1000`–`1025`, 26 sessions, Feb–Jul 2011), Wave 2 (`1026`–`1039`, 14 sessions, Nov–Dec 2011), plus alternate-date notes `1008_20110315` and `1006_20110302` |
| `GT_Scripts/submit_B0.sh`, `HighRes.01/submit_B0.sh` | 14 subjects | Wave 2 (`1026`–`1039`) | Commented Wave 1 (`1002`, `1006`, `1005`, `1007`–`1025`; 22 subjects) |
| `GT_Scripts/submit_GT_wholebrainEPI_fix.sh`, `HighRes.01/submit_GT_wholebrainEPI_fix.sh` | 36 subjects | `1002`, `1005`–`1039` (ascending; excludes `1000`, `1001`, `1003`, `1004`) | Commented subsets `1026`–`1039` and `1026 1027` |
| `GT_Scripts/submit_QA.sh`, `HighRes.01/submit_QA.sh` | 36 subjects | `1002`, `1005`–`1039` (ascending) | None |
| `GT_Scripts/submit_cleanup.sh`, `HighRes.01/submit_cleanup.sh` | 36 subjects | `1002`, `1006`, `1005`, `1007`–`1039` (`1006` before `1005`) | Commented 10-minute startup delay (`sleep 10m` with `date` echo) |
| `GT_Scripts/submit_make_mask.sh`, `HighRes.01/submit_make_mask.sh` | 20 subjects (100 jobs) | `1002`, `1005`–`1023` crossed with `F=1` and `R in 1..5` (omits `1024`, `1025`, `1026`–`1039`) | None |

In `SocReward.02`, archived SGE job files record seven subjects grouped by batch job ID: `13282` (`SocReward.02/8546/fsl_13282_1.job`, `SocReward.02/9088/fsl_13282_1.job`, `SocReward.02/18721/fsl_13282_1.job`), `13298` (`SocReward.02/11441/fsl_13298_1.job`, `SocReward.02/11841/fsl_13298_1.job`), `13527` (`SocReward.02/20517/fsl_13527_1.job`), and `13392` (`SocReward.02/20840/fsl_13392_1.job`).

### 5.3 Experimental GLM and Study Model Specifications

Per `GT_Scripts/README.txt` and `HighRes.01/README.txt`, four task-fMRI models govern stimulus valuation modeling:
- **`m1`**: Categorical model splitting faces and landscapes into three levels defined by a priori attractiveness (`att`) ratings.
- **`m2`**: Parametric modulation formulation of `m1`.
- **`m3`**: Full parametric model incorporating all attractiveness (`att`) ratings (reused in `HighRes.01/PPI/L2_m3_highres.sh` and `GT_Scripts/PPI/L2_m3_highres.sh`).
- **`m4`**: Subject-calibrated categorical model structurally identical to `m1`, defining the three levels from each participant's own `att` ratings.

Additional model identifiers codified across study scripts include `Imagene.01` 2x2 ANOVA (`n=58`, `m6`, `m7`), `Imagene.02` `ReplicationModel10` and `StrParc` (`m07`), and `SocReward.01` linear models (`level2_linear`, `linear_increase`, `L2_paired`, `L3_1cope`, `model_1`, `model_2`).

### 5.4 State Invariants

- **Append-Only Archiving**: Deprecated script revisions are preserved under `__old`, `feat_bkup`, or suffixed variants (`_tmp`, `_temp`, `_new`, `_new2`) rather than deleted.
- **Pilot Subject Exclusion Invariant**: Pilot subjects `1000`, `1001`, `1003`, and `1004` exist only in raw conversion history (`submit_GT_initialconvert.sh`) and are excluded from all downstream 36-subject `HighRes.01` stages.
- **Single-Run Exception Invariant**: Subjects with only one valid run bypass multi-run Featquery scripts and route to dedicated scripts (`IG02_Scripts/ReplicationModel10/02_FQ_1runsubs.sh`, `Imagene.02/ReplicationModel10/02_FQ_1runsubs.sh`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP server, REST route, gRPC service, or network daemon exists in this repository. All external interfaces consist of CLI script invocations, Sun Grid Engine `qsub` contracts, exported environment variables, and filesystem option files.

### 6.1 Grounded CLI and SGE Submission Contracts

| Entry Script | Invoked Cluster Command Pattern | Arguments & Environment |
|---|---|---|
| `GT_Scripts/submit_GT_initialconvert.sh`, `HighRes.01/submit_GT_initialconvert.sh` | `qsub -v EXPERIMENT=HighRes.01 GT_initialconvert.sh $SUBJ_FULL $SUBJ` | `EXPERIMENT=HighRes.01`; `$1=SUBJ_FULL` (`<ID>_<YYYYMMDD>`); `$2=SUBJ` (`<ID>`) |
| `GT_Scripts/submit_B0.sh`, `HighRes.01/submit_B0.sh` | `qsub -v EXPERIMENT=HighRes.01 B0.sh $SUBJ` | `EXPERIMENT=HighRes.01`; `$1=SUBJ` |
| `GT_Scripts/submit_GT_wholebrainEPI_fix.sh`, `HighRes.01/submit_GT_wholebrainEPI_fix.sh` | `qsub -v EXPERIMENT=HighRes.01 GT_wholebrainEPI_fix.sh $SUBJ` | `EXPERIMENT=HighRes.01`; `$1=SUBJ` |
| `GT_Scripts/submit_QA.sh`, `HighRes.01/submit_QA.sh` | `qsub -v EXPERIMENT=HighRes.01 QA.sh $SUBJ` | `EXPERIMENT=HighRes.01`; `$1=SUBJ` |
| `GT_Scripts/submit_cleanup.sh`, `HighRes.01/submit_cleanup.sh` | `qsub -v EXPERIMENT=HighRes.01 cleanup.sh $SUBJ` | `EXPERIMENT=HighRes.01`; `$1=SUBJ` |
| `GT_Scripts/submit_make_mask.sh`, `HighRes.01/submit_make_mask.sh` | `qsub -v EXPERIMENT=HighRes.01 make_mask.sh $SUBJ $F $R` | `EXPERIMENT=HighRes.01`; `$1=SUBJ`; `$2=F` (`1`); `$3=R` (`1..5`) |
| `GT_Scripts/submit_ALLprestats_fix.py`, `HighRes.01/submit_ALLprestats_fix.py` | Python SGE wrapper dispatching `ALLprestats_fix.sh` | Study-scoped subject and run orchestration via Python subprocess |
| `GT_Scripts/submit_check_preprocessing.py`, `HighRes.01/submit_check_preprocessing.py` | Python SGE wrapper dispatching `check_preprocessing.sh` | Automated preprocessing verification sweep across cohort |
| `SocReward.01/eventstats/ES` | Local or cluster event-statistics executable paired with `SocReward.01/eventstats/ES_opts` | Reads option definitions from sibling file `SocReward.01/eventstats/ES_opts` |
| `dual_regression`, `dual_regression_new`, `dual_regression_new2`, `leech12_dual_regression`, `leech12_dual_regression_conf` | FSL-compatible CLI interface for group-ICA dual regression | Standard FSL dual-regression positional arguments (group ICA maps, variance normalization, design matrix, contrasts, permutations, output dir, subject 4D inputs, plus confound regressors in `leech12_dual_regression_conf`) |

### 6.2 Exit Codes and Asynchronous Status Protocol

- **Driver exit behavior**: Observed `submit_*.sh` scripts omit `set -e` and ignore per-job `qsub` exit codes; the script terminates with the exit status of the final `sleep 5s` call (`0` on normal completion).
- **Worker status reporting**: Job completion and failure states are asynchronous via SGE accounting, SGE job output logs, and explicit filesystem post-checks (`check_preprocessing.sh`, `QA.sh`, `IG02_Scripts/neglect_mvpa/clusterfail.sh`, `Imagene.02/neglect_mvpa/clusterfail.sh`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Throttled SGE Batch Fan-Out Algorithm

All six observed shell submission drivers in `GT_Scripts` and `HighRes.01` follow a deterministic pacing loop designed to prevent SGE scheduler saturation and simultaneous NFS mount storms on compute nodes. Three iteration topologies exist:

```python
# Generalized control flow of observed submit_*.sh drivers
def dispatch_batch(experiment: str, worker_script: str, mode: str,
                   subjects: list[str], f_list: list[int] = [1],
                   r_list: list[int] = [1, 2, 3, 4, 5],
                   initial_delay_sec: int = 0, pace_sec: int = 5) -> None:
    if initial_delay_sec > 0:
        sleep(initial_delay_sec)  # optional pre-run delay (e.g. cleanup 10m)

    if mode == "session_prefix":  # submit_GT_initialconvert.sh
        for idx in range(len(subjects)):
            subj_full = subjects[idx]
            subj = subj_full[:4]  # ${SUBJ_FULL:0:4}
            exec_cmd(["qsub", "-v", f"EXPERIMENT={experiment}",
                      worker_script, subj_full, subj])
            sleep(pace_sec)
    elif mode == "cartesian_run":  # submit_make_mask.sh
        for f_val in f_list:
            for subj in subjects:
                for run_id in r_list:
                    exec_cmd(["qsub", "-v", f"EXPERIMENT={experiment}",
                              worker_script, subj, str(f_val), str(run_id)])
                    sleep(pace_sec)
    else:  # submit_B0.sh, submit_GT_wholebrainEPI_fix.sh, submit_QA.sh, submit_cleanup.sh
        for subj in subjects:
            exec_cmd(["qsub", "-v", f"EXPERIMENT={experiment}",
                      worker_script, subj])
            sleep(pace_sec)
```

For `submit_make_mask.sh` (1 `F` value, 20 subjects, 5 runs), this submits exactly 100 jobs over approximately 500 seconds of paced submission time. `SocReward.01/PPI/delayed_submit.sh` and `SocReward.01/submitscript/smart_submit.sh` extend this pattern with delayed submission and queue-aware throttling.

### 7.2 Worker Environment Bootstrap and Pipeline DAG

Every inspected worker script (`ALLprestats_fix.sh`, `B0.sh`, `GT_initialconvert.sh`, `GT_wholebrainEPI_fix.sh`, `QA.sh`, `check_preprocessing.sh`, `cleanup.sh`, `get_anats.sh`, `get_motionPNG.sh`, `make_EPI_diffeo.sh`, `make_mask.sh`, `unconfound.sh`) executes the BIAC SGE environment loader (`source` on `biac_sge.sh` in the host `etc` directory) as its first action. That bootstrap resolves `EXPERIMENT` into the study root path, sets FSL and BXH environment variables, and manages compute-node scratch lifecycle.

Downstream processing forms a staged directed acyclic graph (DAG) with manual operator gating between stages:

```text
Stage 1: Ingestion & Remediation
  GT_initialconvert.sh | bxh2analyze_orient2.sh | FIX_datatype+scaling.sh
        |
        v
Stage 2: Geometry, Fieldmap & Registration
  B0.sh -> GT_wholebrainEPI_fix.sh -> get_anats.sh | acpc.sh | anat2func_flirt.sh | make_EPI_diffeo.sh
        |
        v
Stage 3: Masking, Pre-Statistics & Denoising
  make_mask.sh | mask_fix_1img.sh -> ALLprestats_fix.sh -> unconfound.sh
        |
        v
Stage 4: Quality Assurance & Verification Gate
  QA.sh -> get_motionPNG.sh -> check_preprocessing.sh
        |
        +---> GLM Branch: GT_L1_analysis.sh -> L2_highres.sh | L2_paired.sh -> L3_1cope.sh | ANOVA_2x2_n58_m6.sh
        +---> ROI Branch: 02_FQ.sh (multi-run) | 02_FQ_1runsubs.sh (single-run) | featquery_short10.sh
        +---> PPI Branch: flirt_mask2func.sh -> L1_ppi.sh -> L2_m3_highres.sh
        +---> ICA & Dual Regression Branch: melodic_1run.sh -> dual_regression* -> DR_randomise.sh | DR_randomise_SNvsVTA.sh
        +---> MVPA Branch: copydata.sh -> mergedata.sh -> MVPA_all_ROIs.sh -> MVPA_all_ROIs_perm.sh -> get_SMLR_usage.sh
        |
        v
Stage 5: Audit & Space Reclamation
  clusterfail.sh -> cleanup.sh | crap_remover.sh
```

### 7.3 Specialized Analysis Control Flows

- **Dual Regression with Confound Control**: The five root scripts (`dual_regression` through `leech12_dual_regression_conf`) implement two-stage multiple regression: Stage 1 regresses group ICA spatial maps onto each subject's 4D fMRI timeseries to yield subject-specific timecourses, and Stage 2 regresses those timecourses (augmented with confound timecourses in `leech12_dual_regression_conf`) back onto the 4D data to produce subject-level spatial maps for group permutation testing (`DR_randomise.sh`, `DR_randomise_SNvsVTA.sh`, `SocReward.02/DR_randomise.sh`, `SocReward.03/new_Analyses/SR03_randomise.sh`).
- **MVPA Permutation & Classifier Auditing**: In `IG02_Scripts` and `Imagene.02`, ROI classification (`MVPA_all_ROIs.sh`) is paired with empirical null permutation runs (`MVPA_all_ROIs_perm.sh`), SMLR feature-usage extraction (`get_SMLR_usage.sh`), and explicit cluster failure detection (`clusterfail.sh`).
- **Linear vs Nonlinear Resting-State Registration**: `Imagene.01` explicitly separates linear (`Imagene.01/resting_VMPFC/L1_resting.sh`) and nonlinear (`Imagene.01/resting_VMPFC/L1_resting_NL.sh`) VMPFC connectivity workflows.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Surface

| Parameter | Source | Observed Values & Scope |
|---|---|---|
| `EXPERIMENT` | `qsub -v EXPERIMENT=<val>` | `HighRes.01` across all inspected `GT_Scripts` and `HighRes.01` submitters; drives BIAC filesystem paths |
| `SUBJ`, `SUBJECTS` | Inline script variables | Hardcoded numeric IDs or `<ID>_<YYYYMMDD>` arrays edited per wave or partial rerun |
| `F`, `R` | Inline loop bounds (`submit_make_mask.sh`) | `F=1`, `R in {1, 2, 3, 4, 5}` |
| Submission Pacing | Inline `sleep` arguments | `5s` between `qsub` calls; optional commented `10m` pre-delay in `submit_cleanup.sh` |
| Eventstats Options | `SocReward.01/eventstats/ES_opts` | External option definitions consumed by `SocReward.01/eventstats/ES` |
| Cluster Toolchain | Host `biac_sge.sh` in `etc` directory | External host configuration exporting FSL, BXH, SGE, and scratch environment variables |

### 8.2 Error Taxonomy and Edge Cases

- **POSIX vs Bash Interpreter Mismatch**: `submit_GT_initialconvert.sh` uses Bash arrays, `let`, and string slicing under a Bourne `sh` shebang; running with `dash` fails immediately with syntax errors.
- **Silent Submission Failures**: Submitters do not enable `set -euo pipefail` or validate `qsub` exit codes; transient SGE outages or invalid worker paths continue iterating silently until loop completion.
- **Working-Directory Coupling**: `qsub` commands reference worker filenames relative to the current working directory (e.g., `B0.sh`, `GT_initialconvert.sh`). Launching a submitter from outside its parent directory fails to enqueue jobs.
- **Cross-Mirror Drift**: `GT_Scripts` and `HighRes.01` (and `IG02_Scripts` and `Imagene.02`) maintain duplicated copies; notably, `GT_Scripts/submit_*.sh` exports `EXPERIMENT=HighRes.01`. Unsynchronized edits produce silent behavioral drift.
- **Partial Wave & Scan-Date Anomalies**: Commented subject arrays and alternate date notes (`1006_20110302`, `1008_20110315`) show manual stateful re-runs after scanner or preprocessing anomalies.
- **Single-Run & Corrupted-Data Edge Cases**: Single-run participants require separate Featquery logic (`02_FQ_1runsubs.sh`), while corrupted scaling headers and faulty masks require pre-modeling remediation (`FIX_datatype+scaling.sh`, `mask_fix_1img.sh`, `GT_wholebrainEPI_fix.sh`).

### 8.3 Deployment Topology

Scripts are deployed directly onto a shared cluster filesystem accessible from SGE submit and execution hosts. No compilation, container build, or artifact registry is used; operational reproducibility depends on matching host installations of SGE, BIAC `biac_sge.sh`, FSL, BXH tools, Python, and MATLAB.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Operational Verification

- **Build**: None required (interpreted Shell, Python, and MATLAB scripts). Grant execute permissions (`chmod +x`) on drivers, workers, and root `dual_regression` scripts.
- **Run**:
  1. Provision SGE (`qsub`), FSL, `bxh2analyze`, Python, MATLAB, and the host `etc` bootstrap script `biac_sge.sh`.
  2. Change into the target study directory (e.g., `cd HighRes.01`).
  3. Update the cohort roster inside the desired submitter (`HighRes.01/submit_GT_initialconvert.sh`, `HighRes.01/submit_B0.sh`, etc.) and run with `bash` (e.g., `bash submit_B0.sh`).
- **Test & Verification**:
  1. Static shell validation: run `bash -n` across all `.sh` files and root dual-regression scripts to catch syntax defects.
  2. Dry-run scheduler verification: prepend a directory containing a mock `qsub` executable (printing `-v` flags and positional args) to `PATH` and verify exact job counts (e.g., 6 jobs for `submit_GT_initialconvert.sh`, 14 for `submit_B0.sh`, 36 for `submit_QA.sh`, 100 for `submit_make_mask.sh`).
  3. Post-execution cluster audits: invoke `HighRes.01/submit_check_preprocessing.py`, `HighRes.01/check_preprocessing.sh`, `HighRes.01/submit_QA.sh`, `HighRes.01/get_motionPNG.sh`, `IG02_Scripts/QA.sh`, and `IG02_Scripts/neglect_mvpa/clusterfail.sh` to confirm output completeness before proceeding to downstream modeling or `cleanup.sh`.

### 9.2 Ordered Reimplementation Plan

1. **Cluster Bootstrap Contract**: Implement a reusable SGE environment module replicating the BIAC `biac_sge.sh` contract: read `EXPERIMENT`, bind study input, output, and scratch paths, initialize FSL and BXH binaries, and provide safe scratch cleanup traps.
2. **Parameterized Batch Dispatcher**: Replace duplicated `submit_*.sh` and `submit_*.py` wrappers with a strict Bash (`set -euo pipefail`) or Python CLI supporting external cohort files (`SUBJ_FULL` with 4-char `SUBJ` extraction, flat `SUBJ` lists, and `F x SUBJ x R` Cartesian grids), configurable `EXPERIMENT`, `--dry-run`, `qsub` exit-code checking, 5-second pacing, and queue-aware throttling (`smart_submit.sh`, `delayed_submit.sh`).
3. **Preprocessing & QA Workers**: Reimplement the idempotent worker stages in DAG order—format and orientation conversion (`GT_initialconvert.sh`, `bxh2analyze_orient2.sh`), datatype scaling remediation (`FIX_datatype+scaling.sh`), B0 unwarping (`B0.sh`), EPI fixing (`GT_wholebrainEPI_fix.sh`), anatomical and registration stages (`get_anats.sh`, `acpc.sh`, `anat2func_flirt.sh`, `make_EPI_diffeo.sh`), masking (`make_mask.sh`, `mask_fix_1img.sh`), prestats and unconfounding (`ALLprestats_fix.sh`, `unconfound.sh`), QA and audits (`QA.sh`, `get_motionPNG.sh`, `check_preprocessing.sh`), and cleanup (`cleanup.sh`, `crap_remover.sh`).
4. **Statistical & Connectivity Modules**: Reimplement GLM L1–L3 (`m1`–`m4` categorical and parametric designs, `L2_paired`, `L3_1cope`), Featquery with single-run fallback (`02_FQ.sh`, `02_FQ_1runsubs.sh`), PPI (`flirt_mask2func.sh`, `L1_ppi.sh`, `L2_m3_highres.sh`), MELODIC and root `dual_regression` (including confound regression in `leech12_dual_regression_conf`) plus `randomise` wrappers, 2x2 ANOVA (`m6`, `m7`), MVPA staging, ROI permutation, SMLR usage, and `clusterfail` checks, spatial correlation (`compute_spatialcorr.sh`), and `eventstats` (`ES`, `ES_opts`).
5. **Deduplication**: Collapse exact and partial mirrors (`GT_Scripts` with `HighRes.01`; `IG02_Scripts` with `Imagene.02`) into shared parameterized scripts while preserving backward-compatible wrapper entry points per study.

### Grounded Source Provenance

- **Documentation & Licensing**: `README.md`, `LICENSE`, `GT_Scripts/README.txt`, `HighRes.01/README.txt`.
- **Root Dual-Regression Utilities**: `dual_regression`, `dual_regression_new`, `dual_regression_new2`, `leech12_dual_regression`, `leech12_dual_regression_conf`.
- **Inspected `GT_Scripts` & `HighRes.01` Mirrors (Worker & Submitter Cores)**: `GT_Scripts/ALLprestats_fix.sh`, `GT_Scripts/B0.sh`, `GT_Scripts/GT_initialconvert.sh`, `GT_Scripts/GT_wholebrainEPI_fix.sh`, `GT_Scripts/QA.sh`, `GT_Scripts/check_preprocessing.sh`, `GT_Scripts/cleanup.sh`, `GT_Scripts/get_anats.sh`, `GT_Scripts/get_motionPNG.sh`, `GT_Scripts/make_EPI_diffeo.sh`, `GT_Scripts/make_mask.sh`, `GT_Scripts/unconfound.sh`, `GT_Scripts/submit_B0.sh`, `GT_Scripts/submit_GT_initialconvert.sh`, `GT_Scripts/submit_GT_wholebrainEPI_fix.sh`, `GT_Scripts/submit_QA.sh`, `GT_Scripts/submit_cleanup.sh`, `GT_Scripts/submit_make_mask.sh`, `GT_Scripts/submit_ALLprestats_fix.py`, `GT_Scripts/submit_check_preprocessing.py`, `GT_Scripts/GLM_stats/GT_L1_analysis.sh`, `GT_Scripts/GLM_stats/L2_highres.sh`, `GT_Scripts/MVPA/copydata.sh`, `GT_Scripts/MVPA/mergedata.sh`, `GT_Scripts/PPI/L1_ppi.sh`, `GT_Scripts/PPI/L2_m3_highres.sh`, `GT_Scripts/__old/ALLprestats.sh`, `GT_Scripts/__old/ALLprestats_fix_tmp.sh`, and their exact counterparts `HighRes.01/ALLprestats_fix.sh`, `HighRes.01/B0.sh`, `HighRes.01/GT_initialconvert.sh`, `HighRes.01/GT_wholebrainEPI_fix.sh`, `HighRes.01/QA.sh`, `HighRes.01/check_preprocessing.sh`, `HighRes.01/cleanup.sh`, `HighRes.01/get_anats.sh`, `HighRes.01/get_motionPNG.sh`, `HighRes.01/make_EPI_diffeo.sh`, `HighRes.01/make_mask.sh`, `HighRes.01/unconfound.sh`, `HighRes.01/submit_B0.sh`, `HighRes.01/submit_GT_initialconvert.sh`, `HighRes.01/submit_GT_wholebrainEPI_fix.sh`, `HighRes.01/submit_QA.sh`, `HighRes.01/submit_cleanup.sh`, `HighRes.01/submit_make_mask.sh`, `HighRes.01/submit_ALLprestats_fix.py`, `HighRes.01/submit_check_preprocessing.py`, `HighRes.01/GLM_stats/GT_L1_analysis.sh`, `HighRes.01/GLM_stats/L2_highres.sh`, `HighRes.01/MVPA/copydata.sh`, `HighRes.01/MVPA/mergedata.sh`, `HighRes.01/PPI/L1_ppi.sh`, `HighRes.01/PPI/L2_m3_highres.sh`, `HighRes.01/__old/ALLprestats.sh`, `HighRes.01/__old/ALLprestats_fix_tmp.sh`.
- **Inspected `IG02_Scripts`, `Imagene.01`, & `Imagene.02` Paths**: `IG02_Scripts/QA.sh`, `IG02_Scripts/QA_temp.sh`, `IG02_Scripts/acpc.sh`, `IG02_Scripts/ReplicationModel10/02_FQ.sh`, `IG02_Scripts/ReplicationModel10/02_FQ_1runsubs.sh`, `IG02_Scripts/__old/FIX_datatype+scaling.sh`, `IG02_Scripts/__old/submit_FIX_datatype+scaling.sh`, `IG02_Scripts/framing_mvpa/MVPA_all_ROIs.sh`, `IG02_Scripts/framing_mvpa/MVPA_all_ROIs_perm.sh`, `IG02_Scripts/my_dual_regression/DR_randomise.sh`, `IG02_Scripts/my_dual_regression/DR_randomise_SNvsVTA.sh`, `IG02_Scripts/neglect_mvpa/clusterfail.sh`, `IG02_Scripts/neglect_mvpa/get_SMLR_usage.sh`, `IG02_Scripts/resting/L1_resting.sh`, `IG02_Scripts/resting/flirt.sh`, `Imagene.01/ANOVA_2x2.sh`, `Imagene.01/ANOVA_2x2_n58.sh`, `Imagene.01/CR_scripts/bxh2analyze_orient2.sh`, `Imagene.01/CR_scripts/bxh2analyze_orient_CR.sh`, `Imagene.01/Cluster_Scripts/ANOVA_2x2_n58_m6.sh`, `Imagene.01/Cluster_Scripts/ANOVA_2x2_n58_m7.sh`, `Imagene.01/resting/FQ.sh`, `Imagene.01/resting/L1_resting.sh`, `Imagene.01/resting_VMPFC/L1_resting.sh`, `Imagene.01/resting_VMPFC/L1_resting_NL.sh`, `Imagene.02/DR.sh`, `Imagene.02/DR2.sh`, `Imagene.02/ReplicationModel10/02_FQ.sh`, `Imagene.02/ReplicationModel10/02_FQ_1runsubs.sh`, `Imagene.02/StrParc/L1_smoothed_m07.sh`, `Imagene.02/StrParc/resting.sh`, `Imagene.02/__old/FIX_datatype+scaling.sh`, `Imagene.02/__old/submit_FIX_datatype+scaling.sh`, `Imagene.02/framing_mvpa/MVPA_all_ROIs.sh`, `Imagene.02/framing_mvpa/MVPA_all_ROIs_perm.sh`, `Imagene.02/my_dual_regression/DR_randomise.sh`, `Imagene.02/my_dual_regression/DR_randomise_SNvsVTA.sh`, `Imagene.02/neglect_mvpa/clusterfail.sh`, `Imagene.02/neglect_mvpa/get_SMLR_usage.sh`, `Imagene.02/resting/L1_resting.sh`, `Imagene.02/resting/flirt.sh`.
- **Inspected `SocReward.01`, `SocReward.02`, & `SocReward.03` Paths**: `SocReward.01/3rdlevel/L3_1cope.sh`, `SocReward.01/3rdlevel/submit_L3_1cope.sh`, `SocReward.01/L2_paired.sh`, `SocReward.01/NEW_FOR_ALON/crap_remover.sh`, `SocReward.01/NEW_FOR_ALON/example_for_kathy.sh`, `SocReward.01/PPI/delayed_submit.sh`, `SocReward.01/PPI/flirt_mask2func.sh`, `SocReward.01/anat2func_flirt.sh`, `SocReward.01/eventstats/ES`, `SocReward.01/eventstats/ES_opts`, `SocReward.01/feat/level2_linear.sh`, `SocReward.01/feat/linear_increase.sh`, `SocReward.01/feat_bkup/model_1_submit.sh`, `SocReward.01/feat_bkup/model_2_submit.sh`, `SocReward.01/featquery/featquery_short10.sh`, `SocReward.01/featquery/featquery_short11.sh`, `SocReward.01/maskfix/mask_fix_1img.sh`, `SocReward.01/maskfix/mask_fix_submit.sh`, `SocReward.01/melodic/melodic_1run.sh`, `SocReward.01/melodic/melodic_1run_new.sh`, `SocReward.01/submitscript/smart_submit.sh`, `SocReward.01/submitscript/testscript.sh`, `SocReward.02/11441/fsl_13298_1.job`, `SocReward.02/11841/fsl_13298_1.job`, `SocReward.02/18721/fsl_13282_1.job`, `SocReward.02/20517/fsl_13527_1.job`, `SocReward.02/20840/fsl_13392_1.job`, `SocReward.02/8546/fsl_13282_1.job`, `SocReward.02/9088/fsl_13282_1.job`, `SocReward.02/DR_randomise.sh`, `SocReward.02/__old/2ndLvl_feat.sh`, `SocReward.02/scripts_from_munin/compute_spatialcorr.sh`, `SocReward.03/bxh2analyze_orient2.sh`, `SocReward.03/new_Analyses/SR03_randomise.sh`.
- **Observed Identifiers & Variables**: No AST function symbols were extracted (`referenced_symbols` is empty); specification grounds directly on shell variables (`EXPERIMENT`, `SUBJ`, `SUBJECTS`, `SUBJ_FULL`, `LENGTH`, `N`, `x`, `F`, `R`), external commands (`qsub`, `sleep`, `seq`, `let`, `date`, `source`), BIAC bootstrap script (`biac_sge.sh`), and model IDs (`m1`, `m2`, `m3`, `m4`).