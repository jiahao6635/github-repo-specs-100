# lwang114/GraphUnsupASR — Reimplementation Specification

- **Rank**: 89
- **Repository**: `lwang114/GraphUnsupASR`
- **URL**: https://github.com/lwang114/GraphUnsupASR
- **Commit / Snapshot**: `e3f52fbb840e9569ac3a02be4c4f044228d6e702` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`lwang114/GraphUnsupASR` implements Unsupervised Automatic Speech Recognition (ASR-U) using N-skipgram, trigram, and positional unigram distribution matching alongside unsupervised phoneme segmentation and iterative Kaldi HMM self-training. Given unpaired speech audio and unpaired text corpora (without parallel audio-text transcripts), the system maps self-supervised acoustic representations to phoneme sequences and decodes them into phonemes or words.

**Core Capabilities**:
- Extracts layer-14 wav2vec 2.0 frame features, projects them with PCA, quantizes frames or pooled segments via FAISS K-means, and encodes discrete one-hot float matrices or integer cluster IDs.
- Normalizes, language-ID filters, phonemizes, silence-augments, and binarizes unpaired text corpora, compiling 4-gram word and phoneme KenLM language models.
- Trains three Fairseq unsupervised ASR model variants: adversarial wav2vec-U (`wav2vec_u`), graph-matching L1 and JSD-GAN models (`wav2vecu_graph`), and ESPUM positional unigram plus skipgram models (`espum`).
- Performs Viterbi and greedy decoding, DTW segment alignment, boundary F1 and R-value scoring, NMI clustering evaluation, multi-iteration centroid refinement, and Kaldi HMM plus WFST self-training.

**Scope and Non-Goals**: This repository is an offline batch research pipeline centered on TIMIT matched and unmatched benchmarks (plus data preparation scripts for CSS10, LibriSpeech, LJSpeech, and fingerspelling variants). It does not provide an HTTP service, streaming inference engine, database server, or installable Python wheel.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is licensed under MIT (`LICENSE`) and spans 884 files across Shell (3.22 MB, 420 Bash and Zsh scripts), Python (2.50 MB, 233 modules), Perl (0.58 MB, 78 Kaldi utility scripts), and 6 notebooks. Execution requires a POSIX Linux or macOS host with Python 3, Zsh (`zsh`), Bash (`bash`), CUDA-capable PyTorch, and compiled C++ toolkits (FAISS, KenLM, Kaldi).

| Component | Version or Source | Role in System |
| :--- | :--- | :--- |
| `fairseq` | `>= 1.0.0` (https://github.com/pytorch/fairseq) | Hydra training runner, `unpaired_audio_text` framework, wav2vec feature extraction, PCA, and mmap binarization |
| `torch` | Fairseq-compatible PyTorch | Neural generator, discriminator, binary segmentation head, `torch.unique_consecutive` run-length decoding |
| `faiss` | CPU or GPU build | K-means codebook training (`scripts/image_cluster_faiss.py`) and centroid assignment (`scripts/image_apply_cluster_faiss.py`) |
| `numpy` | Standard Python scientific stack | Memory-mapped dense feature arrays (`*.npy`), centroid persistence (`centroids.npy`), one-hot construction |
| `scikit-learn`, `dtw` | Python packages | `normalized_mutual_info_score`, `homogeneity_score`, `completeness_score`, and DTW segment alignment |
| `praatio`, `Pillow`, `tqdm`, `matplotlib` | Python packages | Praat TextGrid and audio parsing (`scripts/prepare_css10.py`), progress reporting, diagnostics |
| `kenlm` | Compiled `lmplz`, `build_binary`, Python bindings | 3-gram and 4-gram ARPA and binary LM estimation and unsupervised perplexity scoring |
| `phonemizer`, `espeak`, `espeak-ng`, FastText | System binaries plus `lid.187.bin` | Language-ID filtering and grapheme-to-phoneme conversion in `scripts/prepare_text.sh` |
| `UnsupSeg` | Fork (https://github.com/lwang114/UnsupSeg) | External unsupervised phoneme boundary discovery used by `run_segment.sh` |
| `self-supervised-phone-segmentation` | Fork (https://github.com/lwang114/self-supervised-phone-segmentation) | External self-supervised phoneme segmentation used by `run_segment.sh` |
| `kaldi` | External toolkit (https://github.com/kaldi-asr/kaldi) | HMM self-training (`mono`, `tri1`, `tri2b`, `tri3b`) and WFST phone and word decoding |

## 3. Architecture, Directory Layout, and Module Structure

The architecture separates offline data preparation (Zsh and Python scripts), declarative Hydra experiment configuration (YAML files), Fairseq `--user-dir` model plugins (`espum` and `wav2vecu_graph`), standalone inference decoders, and downstream Kaldi HMM self-training.

| Subsystem | Exact Repository Paths | Responsibility |
| :--- | :--- | :--- |
| Top-level orchestration | `run_segment.sh`, `run.sh`, `run_wav2vecu.sh`, `parse_options.sh` | Stage-1 unsupervised segmentation, Stage-2 ASR-U experiments, baseline wav2vec-U runner, Kaldi-style shell flag parsing |
| Inference decoders | `espum_greedy_generate_universal.py`, `w2vu_generate.py`, `w2vu_segmented_generate.py` | Greedy universal ESPUM decoding, frame-level Viterbi decoding, pre-segmented Viterbi decoding |
| ESPUM Fairseq plugin | `espum/data/__init__.py`, `espum/data/extracted_features_dataset.py`, `espum/data/eval_extracted_dataset.py`, `espum/models/__init__.py`, `espum/models/espum.py`, `espum/tasks/__init__.py`, `espum/tasks/unpaired_audio_text.py` | Fairseq dataset loaders (training and evaluation), ESPUM model implementing N-skipgram and positional unigram matching, and `unpaired_audio_text` task registration |
| Graph wav2vec-U plugin | `wav2vecu_graph/data/__init__.py`, `wav2vecu_graph/data/extracted_features_dataset.py`, `wav2vecu_graph/models/__init__.py`, `wav2vecu_graph/models/utils.py`, `wav2vecu_graph/tasks/__init__.py`, `wav2vecu_graph/tasks/unpaired_audio_text.py` | Fairseq dataset loader, graph-matching model utilities (`wav2vecu_graph`), and `unpaired_audio_text` task registration |
| Training Hydra configs | `config/gan/w2vu.yaml`, `config/gan/w2vu_onehot_clus128_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/l1/l1_w2vu_onehot_clus128_skip6_tri2_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/l1/l1_w2vu_segmented_onehot_clus512_skip6.yaml` | Hyperparameters for baseline wav2vec-U GAN, JSD-GAN one-hot model, frame-level L1 skipgram+trigram model, and pre-segmented L1 model |
| Generation Hydra configs | `config/generate/viterbi.yaml`, `config/generate/viterbi_segmented.yaml` | Viterbi decoding configuration with `post_process: silence` and `targets: phn` |
| TIMIT split UIDs | `config/timit_matched/train.uid`, `config/timit_matched/train_text.uid`, `config/timit_matched/valid.uid`, `config/timit_matched/test.uid`, `config/timit_unmatched/train.uid`, `config/timit_unmatched/train_text.uid`, `config/timit_unmatched/valid.uid`, `config/timit_unmatched/test.uid` | Deterministic utterance split definitions for matched and unmatched TIMIT benchmarks |
| Data prep pipelines | `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh`, `scripts/prepare_text.sh`, `scripts/prepare_timit.sh`, `scripts/prepare_css10.py`, `scripts/extract_timit_uid.py`, `scripts/extract_force_alignment.py`, `scripts/prepare_timit_unsup_seg.py`, `scripts/prepare_timit_unsup_seg_readout.py` | Audio feature extraction, segment pooling, text phonemization, KenLM building, TIMIT and CSS10 manifest preparation |
| Clustering and encoding | `scripts/image_cluster_faiss.py`, `scripts/image_apply_cluster_faiss.py`, `scripts/extract_onehot_features.py`, `scripts/merge_clusters.py`, `scripts/merge_repeated_phns.py`, `scripts/verify_clusters.py` | FAISS K-means fitting and application, float one-hot and integer ID export, segment feature pooling, consecutive phone collapsing |
| Alignment and metrics | `scripts/align_segments.py`, `scripts/score_boundary.py`, `scripts/nmi.py`, `scripts/check_overlap.py` | DTW boundary alignment, boundary precision, recall, F1, R-value, frame NMI and homogeneity, split overlap checks |
| Kaldi self-training | `kaldi_self_train/README.md`, `kaldi_self_train/st/steps/chain2/internal/get_best_model.sh`, `kaldi_self_train/st/steps/nnet3/chain2/internal/get_best_model.sh` | HMM self-training recipes (`mono` through `tri3b`), unsupervised perplexity-WER model selection, WFST phone and word decoding |
| Tracked manifests and multiruns | `manifest/timit_norep/matched/feat/CLUS128/test_results.txt`, `manifest/timit_norep/segmentations/phn_unsup_seg/test.src`, `multirun/timit_matched_iter1/centroids.npy`, `multirun/timit_matched_iter1/dict.phn.txt`, `multirun/timit_matched_iter2/centroids.npy`, `multirun/timit_matched_iter2/dict.phn.txt`, `multirun/timit_matched_iter3/centroids.npy`, `multirun/timit_matched_iter3/dict.phn.txt` | Reference unsupervised segmentation output, `CLUS128` evaluation results, and 3-iteration self-training centroids and phone dictionaries |

Non-production tracked artifacts in the repository include notebook checkpoint variants (`scripts/.ipynb_checkpoints/prepare_audio-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_asl_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_text_asl_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_text_fs_ljspeech-checkpoint.sh`, and related dataset prep checkpoints) plus an editor swap file (`scripts/.align_segments.py.swp`); omit these in a clean reimplementation.

## 4. Entry Points and Execution Flow

`README.md` defines two top-level execution entry points, supplemented by a baseline wav2vec-U runner and standalone preparation and Kaldi recipes:

1. **Unsupervised Phoneme Segmentation (`bash run_segment.sh`)**: Invokes external segmentation toolkits (`UnsupSeg` and `self-supervised-phone-segmentation`) over corpus audio, converts raw segment boundaries into manifest-ordered frame sequences via `scripts/prepare_timit_unsup_seg.py` and `scripts/prepare_timit_unsup_seg_readout.py`, and scores boundaries against ground truth via `scripts/score_boundary.py`.
2. **ASR-U Training and Evaluation (`bash run.sh`)**: Orchestrates audio feature extraction (`scripts/prepare_audio.sh` or `scripts/prepare_segmented_audio.sh`), unpaired text and LM preparation (`scripts/prepare_text.sh`), Fairseq Hydra training using `--user-dir` plugins (`wav2vecu_graph` or `espum`), decoding (`w2vu_generate.py`, `w2vu_segmented_generate.py`, or `espum_greedy_generate_universal.py`), and iterative centroid refinement across iterations 1, 2, and 3.
3. **Adversarial Baseline (`bash run_wav2vecu.sh`)**: Launches baseline wav2vec-U training (`config/gan/w2vu.yaml`) and Viterbi decoding (`config/generate/viterbi.yaml`).
4. **Kaldi HMM Self-Training (`kaldi_self_train/README.md`)**: Consumes extracted features, pseudo phone transcripts from decoding, and KenLM language models to train HMM acoustic models, select the optimal HMM and LM weights via an unsupervised composite score, and decode phones or words with WFSTs.

```text
Raw Audio + UIDs (config/timit_matched/*.uid)     Unpaired Text Corpus
        |                                                  |
        v                                                  v
[run_segment.sh] -> .src segmentations            [scripts/prepare_text.sh]
        |                                         (LID, phonemize, <SIL>, KenLM)
        v                                                  |
[scripts/prepare_audio.sh] or [prepare_segmented_audio.sh] |
(wav2vec L14 -> PCA 512 -> FAISS CLUS128/512 -> one-hot)   |
        |                                                  |
        +------------------------+-------------------------+
                                 v
   Fairseq Hydra Training (unpaired_audio_text + wav2vecu_graph or espum)
                                 |
                                 v
   Decoding (w2vu_generate.py, w2vu_segmented_generate.py, espum_greedy_generate_universal.py)
                                 |
                                 v
   Iterative Re-clustering (iter1..iter3) & Kaldi HMM+WFST Self-Training
```

## 5. Core Data Models, Schemas, and State

All persistent state is file-backed in Fairseq mmap and NumPy binary layouts. No relational schema exists.

### File-Backed Dataset Artifacts

| Artifact Pattern | Format and Types | Semantics and Invariants |
| :--- | :--- | :--- |
| `train.tsv`, `valid.tsv`, `test.tsv` | UTF-8 TSV | Line 1 is root audio directory; remaining lines are `<rel_audio_path>\t<num_samples>`. Utterance UID equals the audio filename stem. |
| `train.npy`, `valid.npy`, `test.npy`, `*_clus.npy` | Binary NumPy `float32` or integer array | Concatenated frame or segment features across utterances, shape `[N_total, D]` (or `[N_total]` when `--save_int` is enabled). Opened via `np.load(..., mmap_mode="r")`. |
| `train.lengths`, `valid.lengths`, `test.lengths` | Plain text, 1 integer per line | Frame or segment count `T_i` per utterance. **Invariant**: `sum(T_i) == npy.shape[0]` and line count equals the utterance count in the matching `.tsv`. |
| `*.src`, `*_gt.src` | Space-delimited non-negative integers per line | Frame-level cluster IDs or segment IDs. Consecutive identical IDs form one segment. Raw readout files prepend a file path token stripped by `scripts/prepare_timit_unsup_seg_readout.py`. |
| `*.phn`, `*.wrd`, `*.ltr` | Space-delimited strings per line | Ground-truth or pseudo phoneme, word, and character transcripts aligned line-for-line with `.tsv`. |
| `dict.phn.txt`, `dict.txt` | Fairseq dictionary (`<symbol> <count>`) | Vocabulary table; `dict.phn.txt` appends literal `<SIL> 0` as the silence symbol. |
| `*.uid` | Plain text (`<SPEAKER>_<SENTENCE>`) | TIMIT split membership (e.g., `FDHC0_SI1559`, `FAEM0_SI1392`). `config/timit_matched/test.uid` holds 192 utterances (24 speakers, 8 utterances each). |
| `centroids.npy` | Binary NumPy `float32` `[K, D]` | Learned FAISS K-means codebooks stored per cluster spec or multirun iteration (`multirun/timit_matched_iter1/centroids.npy` through `iter3`). |

### Unified Hydra Configuration Schema

The training and decoding configs share a strict Hydra schema (`config/gan/w2vu.yaml`, `config/gan/w2vu_onehot_clus128_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/l1/l1_w2vu_onehot_clus128_skip6_tri2_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/l1/l1_w2vu_segmented_onehot_clus512_skip6.yaml`, `config/generate/viterbi.yaml`, `config/generate/viterbi_segmented.yaml`):

```yaml
task:
  _name: unpaired_audio_text
  data: str            # Required (???); audio feature dir
  text_data: str       # Required (???); binarized phone text dir ('' in decode)
  segment_data: str    # Optional external segmentation dir (default "")
  labels: phn          # Target label extension
  kenlm_path: str      # Required (???) for training validation
  shuffle: bool        # false in graph configs
  random_choice: bool  # true in graph configs
model:
  _name: wav2vec_u | wav2vecu_graph
  gan_type: JSD        # Present in JSD-GAN graph config
  skipgram_size: int   # 0 (GAN) or 6 (L1 graph matching)
  position_skipgram: bool
  trigram_size: int    # 0 (GAN) or 2 (L1 graph matching)
  input_dim: int       # 512 (PCA or CLUS512), 127 (CLUS128 float one-hot)
  generator_input_type: float | int
  generator_kernel: int  # 4 (frame-level) or 1 (pre-segmented)
  discriminator_depth: int  # 2 (GAN) or 0 (L1 statistic matching)
  discriminator_dim: int    # 384 (GAN) or 43 (phone vocab size in L1)
  temp: [2, 0.1, 0.99995]   # [start_temp, min_temp, decay_factor]
  segmentation: {type: JOIN | BINARY | NONE, in_dim: 512 | 1024,
                 soft_pool_join: bool, mean_pool_join: bool, pos_weight: 1.1}
```

### Configuration and Mode Invariants

- **Frame-Level GAN Baseline (`config/gan/w2vu.yaml`)**: Uses `model._name: wav2vec_u`, `input_dim: 512`, `segmentation.type: JOIN`, `in_dim: 512`, `soft_pool_join: true`, `batch_size: 160`, `max_update: 150000`, `clip_norm: 5.0`, `best_checkpoint_metric: weighted_lm_ppl`, and `optimizer._name: composite` (`generator` lr `0.0004`, `discriminator` lr `0.0005`, `weight_decay: 0.0001`).
- **Frame-Level Graph JSD-GAN (`config/gan/w2vu_onehot_clus128_bsz640_kernel4_posweight1_1_softpool.yaml`)**: Uses `model._name: wav2vecu_graph`, `gan_type: JSD`, `input_dim: 127`, `generator_input_type: float`, `generator_kernel: 4`, `segmentation.type: BINARY` (`in_dim: 1024`, `pos_weight: 1.1`), `discriminator_depth: 2`, `discriminator_dim: 384`, `discriminator_kernel: 6`, `discriminator_causal: true`, `skipgram_size: 0`, `trigram_size: 0`, single `adam` (`lr: 0.004`, `clip_norm: 20.0`, `batch_size: 640`, `max_update: 40000`), and `best_checkpoint_metric: uer`.
- **Frame-Level L1 Graph Matching (`config/l1/l1_w2vu_onehot_clus128_skip6_tri2_bsz640_kernel4_posweight1_1_softpool.yaml`)**: Identical acoustic input and `BINARY` segmentation head to JSD-GAN, but disables neural discriminator (`discriminator_depth: 0`, `discriminator_causal: false`, `discriminator_dim: 43`, `discriminator_kernel: 43`) and activates `skipgram_size: 6` and `trigram_size: 2`.
- **Pre-Segmented L1 Graph Matching (`config/l1/l1_w2vu_segmented_onehot_clus512_skip6.yaml`)**: Uses `input_dim: 512`, `generator_input_type: int`, `generator_kernel: 1`, `segmentation.type: NONE`, `skipgram_size: 6`, `trigram_size: 2`, `batch_size: 1280`, `lr: 0.04`, `max_update: 4000`, `valid_subset: valid`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, gRPC, or WebSocket server endpoints exist. Every external interface is a local POSIX CLI command or file-system protocol.

### Shell Script CLI Interfaces

| Script Path | Positional Arguments and Defaults | Exit Behavior and Output Protocol |
| :--- | :--- | :--- |
| `run_segment.sh` | None (configured via script variables) | Orchestrates unsupervised boundary extraction; nonzero exit on failure |
| `run.sh` | None (configured via script variables) | Orchestrates ASR-U training, decoding, and multi-iteration evaluation |
| `run_wav2vecu.sh` | None (configured via script variables) | Runs baseline `wav2vec_u` training and decoding |
| `scripts/prepare_audio.sh` | `1:source_dir`, `2:tgt_dir`, `3:model`, `4:dim` (default `512`), `5:layer` (default `14`), `6:orig_n_clus` (default `128`) | `set -e`; writes `.npy`, `.lengths`, `CLUS<K>`, `pca`, `precompute_pca<dim>`, float one-hot `*_clus.npy`, and copied `.src` and `.phn` files |
| `scripts/prepare_segmented_audio.sh` | `1:source_dir`, `2:tgt_dir`, `3:seg_dir`, `4:dim` (default `512`), `5:layer` (default `14`) | `set -e`; mean-pools PCA features by segment, clusters into `CLUS512`, exports integer cluster IDs (`--save_int`) |
| `scripts/prepare_text.sh` | `1:lg`, `2:text_path`, `3:target_dir`, `4:min_phones`, `5:phonemizer` (`espeak`, `espeak-ng`, or `G2P`), `6:lid_path` (default `lid.187.bin`) | `set -e`; exits `1` on invalid phonemizer; emits `words.txt`, `phones.txt`, `lexicon_filtered.lst`, `dict.phn.txt`, binarized phone mmap dataset, 4-gram word and phone KenLM files |
| `scripts/prepare_timit.sh`, `parse_options.sh` | Kaldi `--option value` parsing via sourcing `parse_options.sh` | Exits `1` via `error()` printing `fatal error: <msg>` and timestamp |

### Python Script CLI Interfaces

| Script Path | Required and Optional CLI Arguments | Input and Output Contract |
| :--- | :--- | :--- |
| `scripts/image_cluster_faiss.py` | Positional `data` (`.npy`); `--save-dir` (required); `-f` spec string (e.g., `CLUS512`) | Fits FAISS K-means per spec parsed by `parse_faiss_specs`; saves codebook centroids |
| `scripts/image_apply_cluster_faiss.py` | Positional `data` (dir); `--split` (required); `--path` (required, codebook dir); `--fmt` | Applies codebook parsed from `Path(path).stem` to split `.npy`; writes discrete `.src` |
| `scripts/extract_onehot_features.py` | `--in_dir`, `--out_dir`, `--suffix` (default `src`), `--fmt` (`sklearn` or `faiss`, default `faiss`), `--save_int` (flag) | Reads `train`, `valid`, `test` cluster `.src` files; writes `.lengths` and float one-hot or integer `.npy` |
| `scripts/merge_clusters.py` | Positional `source` (feature dir); `--cluster-dir`, `--split`, `--save-dir`, `--pooling` (e.g., `mean`) | Memory-maps `<split>.npy` and `<split>.lengths`, pools consecutive segment frames from `.src` |
| `scripts/align_segments.py` | `--ref_file`, `--hyp_file`, `--out_file` | DTW-aligns hypothesis segment boundaries to reference `.src` segments; writes aligned `.src` |
| `scripts/score_boundary.py` | `--hyp_file`, `--ref_file`, `--out_file` | Computes boundary precision, recall, F1 (`f1`), and R-value (`rval`) at `tolerance=1` frame |
| `scripts/nmi.py` | Positional `pred`, `gold` (`.tsv` or label file) | Computes `normalized_mutual_info_score` and `homogeneity_score` over flattened frame labels |
| `scripts/merge_repeated_phns.py` | Positional `in_path`, `out_path` | Collapses consecutive duplicate space-separated phoneme tokens per line |
| `scripts/extract_timit_uid.py` | `--timit_path`, `--out_path` | Walks `timit_path` for `.PHN` files; writes `<speaker>_<stem>` UIDs |
| `scripts/extract_force_alignment.py` | `--manifest_path`, `--align_path`, `--out_path`, `--split` | Aligns forced-alignment records to `<split>.lengths` frame counts |
| `scripts/prepare_timit_unsup_seg.py` | `--in-dir`, `--tsv-path`, `--out-path`, `--downsample-rate` (int, default `1`) | Orders unsupervised segmentation outputs by `.tsv` manifest UID order |
| `scripts/prepare_timit_unsup_seg_readout.py` | `--in-dir`, `--tsv-path`, `--out-path`, `--downsample-rate` | Reads `<tsv_stem>.src`, strips leading file path token, optionally downsamples, writes `.src` |
| `scripts/prepare_css10.py` | `--data_path`, `--label_path`, `--split`, `--out_path` | Parses Praat TextGrid and audio via `praatio` to build CSS10 split manifests |

### Fairseq Training, Decoding, and Kaldi Interfaces

- **Fairseq Hydra Training**: Driven by `fairseq-hydra-train` with `--config-dir`, `--config-name` matching one of the four training YAMLs, `common.user_dir` pointing to `wav2vecu_graph` or `espum`, and required overrides `task.data=...`, `task.text_data=...`, `task.kenlm_path=...`. Logs JSON metrics every 100 updates (`accuracy_dense`, `accuracy_token`, `temp`, `code_ppl`).
- **Decoding (`w2vu_generate.py`, `w2vu_segmented_generate.py`, `espum_greedy_generate_universal.py`)**: Configured by `config/generate/viterbi.yaml` (`margin: 0.1`, `w2l_decoder: VITERBI`, `post_process: silence`, `targets: phn`, `batch_size: 1`) or `config/generate/viterbi_segmented.yaml` (omits `margin`), requiring `fairseq.task.data` and `fairseq.common_eval.path`.
- **Kaldi Self-Training (`kaldi_self_train/README.md`)**: Configured via shell variables `w2v_dir`, `lab_dir`, `arpa_lm`, `arpa_lm_bin`, `out_dir`, `dec_exp` (`mono`, `tri1`, `tri2b`, or `tri3b`), `dec_lmparam`, `dec_script` (standard decode for `mono`, `tri1`, `tri2b`; fMLLR decode for `tri3b`), plus `wrd_arpa_lm` and `wrd_arpa_lm_bin` for two-step word WFST decoding. Validation scoring emits lines formatted as: `score <float> wer <pct>% lm_ppl <float> gt_wer <pct>%`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Audio Feature Extraction, Clustering, and Pooling

Two parallel acoustic preprocessing pipelines produce model-ready inputs:

1. **Frame-Level Discretization (`scripts/prepare_audio.sh`)**:
   - Detects available splits (`train`, plus optional `valid` and `test` if `.tsv` files exist) and copies manifest metadata (Stage 2).
   - Extracts layer-14 wav2vec 2.0 frame features per split via Fairseq `wav2vec_extract_features.py` (Stage 3).
   - Trains a 128-centroid FAISS K-means codebook (`CLUS128`) on 50% subsampled training features via Fairseq `wav2vec_cluster_faiss.py` (Stage 4), then assigns discrete frame IDs across splits using `scripts/image_apply_cluster_faiss.py` (Stage 5).
   - Fits 512-dimensional PCA on `train.npy` and transforms all splits in batches of `1048000` frames (Stage 7).
   - Converts `CLUS128` `.src` sequences into dense float one-hot arrays via `scripts/extract_onehot_features.py` and copies them to `<split>_clus.npy` (Stage 8).
   - Stages unsupervised readout boundaries (`<split>.src`), ground-truth boundaries (`<split>_gt.src`), and `.phn` files into the feature directory (Stage 9).
2. **Pre-Segmented Unit Discretization (`scripts/prepare_segmented_audio.sh`)**:
   - Pools frame-level 512-dim PCA features within each contiguous segment from `seg_dir` by averaging frames inside each run of identical segment IDs via `scripts/merge_clusters.py --pooling mean` (Stage 7).
   - Fits a 512-centroid FAISS codebook (`CLUS512`) on segment-mean training vectors using `scripts/image_cluster_faiss.py` (Stage 10) and quantizes all splits with `scripts/image_apply_cluster_faiss.py` (Stage 11).
   - Exports integer segment cluster indices via `scripts/extract_onehot_features.py --save_int` alongside `.tsv` and `.phn` manifests (Stage 12).

### 7.2 Unpaired Text Normalization and KenLM Pipeline

`scripts/prepare_text.sh` executes seven deterministic stages:
- **Language Mapping**: Lowercases language code `lg` and rewrites `fr` to `fr-fr`, `en` to `en-us`, `pt` to `pt-br`.
- **Stage 0 (Filter and Word Dict)**: Runs Fairseq `normalize_and_filter_text.py` with FastText LID (`lid_path`), strips `---` lines, builds an mmap word dictionary (`--thresholdsrc 2 --padding-factor 1 --dict-only`), and filters out pure punctuation and tokens containing 5 or more consecutive digits into `words.txt`.
- **Stage 1 (Phonemization)**: If `phonemizer == G2P`, calls Fairseq `g2p_wrd_to_phn.py --compact`. For `espeak` or `espeak-ng`, computes `one` by phonemizing `"1"`, appends `" 1"` to every line of `words.txt`, runs `phonemize -p ' ' -w '' -l $ph_lg -j 70 --language-switch remove-flags`, and strips trailing `${one}` via `sed` to guarantee strict 1-to-1 line alignment even when individual words fail phonemization.
- **Stages 2–3 (Lexicon, Silence, Binarization)**: Joins `words.txt` and `phones.txt` into `lexicon.lst`, builds a phone dictionary with `--thresholdsrc $min_phones`, filters `lexicon.lst`, phonemizes normalized text with 25% inter-word silence and utterance-boundary silence (`phonemize_with_sil.py -s 0.25 --surround`), appends `<SIL> 0` to `dict.phn.txt`, and binarizes the phone corpus with 70 workers.
- **Stages 4 and 6 (KenLM)**: Compiles a pruned 4-gram word LM (`lmplz -o 4 --discount_fallback --prune 0 0 0 3` plus `build_binary`) and an unpruned 4-gram phone ARPA LM (`lmplz -o 4 --discount_fallback`).

### 7.3 Unsupervised ASR Model Mechanics

- **Generator**: Maps frame features or discrete unit encodings to phoneme log-probabilities over the target phone inventory (e.g., 43 symbols including `<SIL>`). Frame-level configs use a bias-free 1D convolution (`generator_kernel: 4`, `generator_stride: 1`, `generator_dropout: 0.1`) over 127-dim float one-hot (`wav2vecu_graph`) or 512-dim PCA (`wav2vec_u`); pre-segmented configs use a `1`-frame projection (`generator_kernel: 1`) over `int` cluster IDs (`input_dim: 512`).
- **Segmentation and Soft Pooling**:
  - `BINARY` mode (`wav2vecu_graph`): A binary boundary predictor consumes 1024-dim acoustic features trained with positive class weight `pos_weight: 1.1` and loss multiplier `segment_weight: 1.0`. Soft boundary weights drive differentiable pooling (`soft_pool_join: true`) that aggregates frame emissions into segment-level phoneme distributions.
  - `JOIN` mode (`wav2vec_u`): Pools contiguous frames sharing cluster labels with `soft_pool_join: true` over 512-dim inputs.
  - `NONE` mode: Directly consumes pre-segmented pooled units.
- **Optimization Objectives**:
  - **Adversarial GAN (`wav2vec_u` and JSD `wav2vecu_graph`)**: Trains a 2-layer causal convolutional discriminator (`dim: 384`, `kernel: 6`) jointly with temporal smoothness regularization (`smoothness_weight: 0.5`), gradient penalty (`gradient_penalty: 1.5`), codebook diversity penalty (`code_penalty: 4.0`), and exponential Gumbel-softmax temperature annealing `temp(t) = max(0.1, 2.0 * 0.99995^t)`.
  - **L1 N-Skipgram and Trigram Graph Matching (`wav2vecu_graph`)**: Eliminates the deep neural discriminator (`discriminator_depth: 0`) and minimizes L1 discrepancy between empirical batch-averaged predicted phoneme co-occurrence tensors and unpaired text corpus statistics up to skip distance `skipgram_size: 6` (with optional positional weighting `position_skipgram`) and `trigram_size: 2` over dimension `43`, combined with `smoothness_weight`, `code_penalty`, and `segment_weight`.
  - **ESPUM (`espum/models/espum.py`)**: Pairs N-skipgram co-occurrence matching with positional unigram distribution matching and monotonic alignment, supporting greedy universal decoding (`espum_greedy_generate_universal.py`).

### 7.4 Segment Alignment, Boundary Scoring, and Kaldi Model Selection

`scripts/align_segments.py` aligns predicted cluster segments against reference boundaries via DTW, and `scripts/score_boundary.py` computes tolerance-based boundary metrics (`tolerance=1` frame):

```python
def read_segments(in_path):
    # Run-length encode frame IDs into cumulative boundary offsets
    all_segments, all_units = [], []
    for line in open(in_path).read().strip().split("\n"):
        units = torch.LongTensor(list(map(int, line.split())))
        uniq, counts = torch.unique_consecutive(units, return_counts=True)
        offsets, acc = [], 0
        for c in counts:
            acc += c.item()
            offsets.append(acc)
        all_segments.append(offsets); all_units.append(uniq)
    return all_segments, all_units

def align(hyp, ref):
    # Project DTW warping path onto last hyp index per ref boundary
    path = dtw(hyp, ref, keep_internals=True)
    index1s, index2s, prev1, prev2 = [], [], -1, -1
    for i1, i2 in zip(path.index1s, path.index2s):
        if prev2 == i2:
            prev1 = i1; continue
        if prev2 >= 0:
            index1s.append(prev1); index2s.append(prev2)
        prev1, prev2 = i1, i2
    return index1s, index2s
```

In `scripts/score_boundary.py`, `process_predictions(hypos, refs)` aggregates true positives, predicted counts, and reference counts across utterances using `get_assignments(y, yhat, tolerance=1)` and `get_counts(y, yhat)`, then computes precision `p`, recall `r`, `f1(p, r) = 2 * p * r / (p + r)`, and standard segmentation R-value `rval(p, r)` (penalizing over-segmentation relative to ideal `(p=1, r=1)`). Downstream in `kaldi_self_train/README.md`, HMM acoustic models (`mono` -> `tri1` -> `tri2b` -> `tri3b`) are decoded across LM scale parameters and ranked by lowest unsupervised `score` combining pseudo-label `wer` and KenLM `lm_ppl` (e.g., selecting `tri2b` at `8.0.0` for phones and `17.0.0` for words).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment Variables and Runtime Controls

| Variable or Setting | Location | Semantics and Reimplementation Requirement |
| :--- | :--- | :--- |
| `FAIRSEQ_ROOT` | `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh`, `scripts/prepare_text.sh` | Path to Fairseq repository; hardcoded to author machine paths in `scripts/prepare_segmented_audio.sh` and `scripts/prepare_text.sh` and must be externalized to environment variables |
| `KENLM_ROOT` | `scripts/prepare_text.sh` | Directory containing compiled `lmplz` and `build_binary` executables |
| `KALDI_ROOT` | `scripts/prepare_text.sh`, `kaldi_self_train/README.md` | Root of Kaldi installation for WFST initialization and HMM self-training |
| `RVAD_ROOT` | `scripts/prepare_segmented_audio.sh` | Path to `rVADfast` voice activity detection utility |
| `PHONEMIZER_ESPEAK_PATH` | `scripts/prepare_text.sh` | Resolved dynamically from `which espeak` or `which espeak-ng` |
| `stage`, `stop_stage` | `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh` | Control active preparation stages; default `1..9` in `scripts/prepare_audio.sh`, hardcoded `11..12` in `scripts/prepare_segmented_audio.sh` (expose via `parse_options.sh`) |
| `common.fp16`, `distributed_world_size` | All training YAMLs | Training runs in full FP32 (`fp16: false`) on single GPU (`distributed_world_size: 1`) with `skip_invalid_size_inputs_valid_test: true` |

### Error Handling and Observed Implementation Edge Cases

- **Fail-Fast Shell Policy**: Preparation scripts enable `set -e` and define `error()` (in `scripts/prepare_timit.sh`), printing `fatal error` with a timestamp and exiting `1`. Non-critical metadata copies in Stage 2 of `scripts/prepare_audio.sh` guard missing extensions with `|| true`.
- **Invalid Arguments**: `scripts/prepare_text.sh` rejects phonemizers outside `{espeak, espeak-ng, G2P}` with exit code `1`. `scripts/image_apply_cluster_faiss.py` logs malformed FAISS spec stems before re-raising exceptions from `parse_faiss_specs`.
- **Known Bugs to Guard in Reimplementation**:
  1. `scripts/prepare_timit_unsup_seg_readout.py` joins tokens with `" ".join(line.split()[1:])` before applying `phns[::args.downsample_rate]`, slicing characters instead of tokens when `downsample_rate > 1`; slice the token list prior to joining.
  2. `scripts/merge_repeated_phns.py` references `next_phn` after looping over `zip(phns[:-1], phns[1:])`, which raises `UnboundLocalError` on empty or 1-token lines; handle `len(phns) <= 1` explicitly.
  3. Zsh-only constructs (`setopt shwordsplit`, `${lg:l}`, `>!` clobber redirects) appear in `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh`, and `scripts/prepare_text.sh`; either mandate `zsh` or port to POSIX `bash`.
  4. Graph training configs set `tensorboard_logdir` to a sibling parent `tb` directory assuming a Hydra multirun layout; ensure parent directories exist or override on the CLI.

**Deployment Model**: Deployed directly from a git checkout inside a GPU-enabled Python environment alongside local builds of Fairseq, FAISS, KenLM, and Kaldi. No Docker image or service daemon is defined.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Data Preparation, and Execution Commands

```bash
export FAIRSEQ_ROOT=$HOME_FAIRSEQ
export KENLM_ROOT=$HOME_KENLM_BIN
export KALDI_ROOT=$HOME_KALDI

# 1. Extract unsupervised phoneme boundaries and prepare TIMIT manifests
bash run_segment.sh
zsh scripts/prepare_text.sh en $RAW_TEXT $TEXT_DIR 100 G2P $LID_BIN
zsh scripts/prepare_audio.sh $AUDIO_SRC $FEAT_DIR $W2V_CKPT 512 14 128
zsh scripts/prepare_segmented_audio.sh $AUDIO_SRC $FEAT_DIR $SEG_DIR 512 14

# 2. Run ASR-U experiments (graph L1, JSD-GAN, ESPUM) or wav2vec-U baseline
bash run.sh
bash run_wav2vecu.sh

# 3. Standalone boundary, alignment, and cluster quality verification
python scripts/score_boundary.py --hyp_file $HYP_SRC --ref_file $REF_SRC --out_file $SCORE_OUT
python scripts/nmi.py $HYP_SRC $GOLD_LABELS
python scripts/align_segments.py --ref_file $REF_SRC --hyp_file $HYP_SRC --out_file $ALIGNED_SRC
```

### Verification and Validation Protocol

Because the repository contains no automated unit test suite, verify a clean reimplementation against four deterministic checks:
1. **Manifest Integrity**: Verify `sum(lengths) == npy.shape[0]` for every split, confirm zero utterance leakage between `config/timit_unmatched/train.uid` and `config/timit_unmatched/train_text.uid` using `scripts/check_overlap.py`, and confirm `<SIL> 0` is present in `dict.phn.txt`.
2. **Segmentation and Quantization Metrics**: Validate boundary precision, recall, F1, and R-value (`scripts/score_boundary.py`), cluster purity via NMI and homogeneity (`scripts/nmi.py`), and codebook integrity (`scripts/verify_clusters.py`).
3. **Training Convergence**: Confirm `weighted_lm_ppl` decreases for `config/gan/w2vu.yaml` and `uer` decreases for `wav2vecu_graph` configs (`config/l1/l1_w2vu_onehot_clus128_skip6_tri2_bsz640_kernel4_posweight1_1_softpool.yaml` and `config/l1/l1_w2vu_segmented_onehot_clus512_skip6.yaml`).
4. **Kaldi Self-Training Benchmark**: Confirm iterative HMM progression (`mono` -> `tri1` -> `tri2b`) lowers both unsupervised `score` and diagnostic `gt_wer` on the validation split as documented in `kaldi_self_train/README.md`.

### Ordered Reimplementation Steps

1. **Provision Toolchains**: Install PyTorch, Fairseq (`>= 1.0.0`), FAISS, KenLM, `phonemizer`, `dtw`, `scikit-learn`, `praatio`, Kaldi, and the segmentation forks (`UnsupSeg`, `self-supervised-phone-segmentation`).
2. **Implement Data Prep and Discretization**: Recreate `scripts/prepare_text.sh`, `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh`, `scripts/image_cluster_faiss.py`, `scripts/image_apply_cluster_faiss.py`, `scripts/merge_clusters.py`, and `scripts/extract_onehot_features.py` with parameterized environment paths and fixed `downsample_rate` and `merge_repeated_phns.py` edge cases.
3. **Build Fairseq Task and Dataset Plugins**: Implement `unpaired_audio_text` and extracted-feature datasets under `wav2vecu_graph` and `espum` to load mmap `.npy`, `.lengths`, optional `segment_data`, and binarized unpaired phoneme text with `random_choice` sampling.
4. **Implement Acoustic Models and Losses**: Build `wav2vecu_graph` (1D conv and linear generator, `BINARY` soft-pooling segmentation with `pos_weight: 1.1`, JSD-GAN causal discriminator, and L1 N-skipgram plus trigram statistic matching), `espum/models/espum.py` (N-skipgram plus positional unigram matching), and baseline `wav2vec_u`.
5. **Implement Decoders and Evaluation Utilities**: Recreate `w2vu_generate.py`, `w2vu_segmented_generate.py`, `espum_greedy_generate_universal.py`, `scripts/align_segments.py`, `scripts/score_boundary.py`, `scripts/nmi.py`, and `scripts/merge_repeated_phns.py`.
6. **Wire Orchestration and Kaldi Self-Training**: Connect `run_segment.sh`, `run.sh`, `run_wav2vecu.sh`, 3-iteration multirun centroid updates, and the Kaldi HMM plus WFST recipes described in `kaldi_self_train/README.md`.

### Grounded Source Provenance

- **Inspected Root and Documentation Paths**: `.gitignore`, `LICENSE`, `README.md`, `kaldi_self_train/README.md`, `parse_options.sh`, `run.sh`, `run_segment.sh`, `run_wav2vecu.sh`, `espum_greedy_generate_universal.py`, `w2vu_generate.py`, `w2vu_segmented_generate.py`.
- **Inspected Configuration and UID Paths**: `config/gan/w2vu.yaml`, `config/gan/w2vu_onehot_clus128_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/generate/viterbi.yaml`, `config/generate/viterbi_segmented.yaml`, `config/l1/l1_w2vu_onehot_clus128_skip6_tri2_bsz640_kernel4_posweight1_1_softpool.yaml`, `config/l1/l1_w2vu_segmented_onehot_clus512_skip6.yaml`, `config/timit_matched/test.uid`, `config/timit_matched/train.uid`, `config/timit_matched/train_text.uid`, `config/timit_matched/valid.uid`, `config/timit_unmatched/test.uid`, `config/timit_unmatched/train.uid`, `config/timit_unmatched/train_text.uid`, `config/timit_unmatched/valid.uid`.
- **Inspected Model Package Paths**: `espum/data/__init__.py`, `espum/data/eval_extracted_dataset.py`, `espum/data/extracted_features_dataset.py`, `espum/models/__init__.py`, `espum/models/espum.py`, `espum/tasks/__init__.py`, `espum/tasks/unpaired_audio_text.py`, `wav2vecu_graph/data/__init__.py`, `wav2vecu_graph/data/extracted_features_dataset.py`, `wav2vecu_graph/models/__init__.py`, `wav2vecu_graph/models/utils.py`, `wav2vecu_graph/tasks/__init__.py`, `wav2vecu_graph/tasks/unpaired_audio_text.py`.
- **Inspected Script, Kaldi, Manifest, and Multirun Paths**: `scripts/prepare_audio.sh`, `scripts/prepare_segmented_audio.sh`, `scripts/prepare_text.sh`, `scripts/prepare_timit.sh`, `scripts/align_segments.py`, `scripts/check_overlap.py`, `scripts/extract_force_alignment.py`, `scripts/extract_onehot_features.py`, `scripts/extract_timit_uid.py`, `scripts/image_apply_cluster_faiss.py`, `scripts/image_cluster_faiss.py`, `scripts/merge_clusters.py`, `scripts/merge_repeated_phns.py`, `scripts/nmi.py`, `scripts/prepare_css10.py`, `scripts/prepare_timit_unsup_seg.py`, `scripts/prepare_timit_unsup_seg_readout.py`, `scripts/score_boundary.py`, `scripts/verify_clusters.py`, `scripts/.align_segments.py.swp`, `scripts/.ipynb_checkpoints/prepare_asl_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_audio-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_fingerspell_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_fingerspell_ljspeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_fingerspell_timit-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_ljspeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_segmented_audio-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_segmented_timit-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_text_asl_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_text_fs_ljspeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_text_librispeech-checkpoint.sh`, `scripts/.ipynb_checkpoints/prepare_timit-checkpoint.sh`, `kaldi_self_train/st/steps/chain2/internal/get_best_model.sh`, `kaldi_self_train/st/steps/nnet3/chain2/internal/get_best_model.sh`, `manifest/timit_norep/matched/feat/CLUS128/test_results.txt`, `manifest/timit_norep/segmentations/phn_unsup_seg/test.src`, `multirun/timit_matched_iter1/centroids.npy`, `multirun/timit_matched_iter1/dict.phn.txt`, `multirun/timit_matched_iter2/centroids.npy`, `multirun/timit_matched_iter2/dict.phn.txt`, `multirun/timit_matched_iter3/centroids.npy`, `multirun/timit_matched_iter3/dict.phn.txt`.
- **Inspected Symbols**: `error`, `get_parser`, `read_segments`, `align`, `write_segments`, `main`, `parse_faiss_specs`, `get_assignments`, `get_counts`, `process_predictions`, `f1`, `rval`.