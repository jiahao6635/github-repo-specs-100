# A13ssi0/cBCI — Reimplementation Specification

- **Rank**: 79
- **Repository**: `A13ssi0/cBCI`
- **URL**: https://github.com/A13ssi0/cBCI
- **Commit / Snapshot**: `d44c3d5d6a22a563f87ff7cf2170697ecd26f60d` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`A13ssi0/cBCI` is a ROS 1 Catkin workspace and offline MATLAB signal-processing suite built for multi-user collaborative Brain-Computer Interface (cBCI) experiments controlling a Universal Robots (UR) robotic arm. It solves real-time Sensorimotor Rhythm (SMR) EEG decoding, ocular (EOG) artifact detection, multi-subject decision fusion, and closed-loop visual neurofeedback across distributed participant workstations.

Core capabilities include:
- **Offline Calibration and Fusion Analytics**: Trains per-subject SMR decoders from BioSig GDF recordings and computes collaborative fusion weights, confusion matrices, and fuzzy templates.
- **Online EEG Processing**: Streams fixed-size EEG frames through ring-buffered Laplacian spatial filtering, Welch PSD feature extraction (`SmrBci`), optional probability logging (`SmrBci_saving`), and dynamically reconfigurable EOG artifact rejection (`EogBci`).
- **Interactive Neurofeedback**: Renders a 2D circular feedback wheel (`SingleWheel`) supporting trial-based guided calibration with autopilot trajectories (`TrainingWheel`) and continuous online control (`ControlWheel`), plus Python feedback modules.
- **Multi-Machine Orchestration**: Coordinates two participant PCs (ASUS and ROG) and a UR robotic arm controller with event-bus routing, asynchronous fusion service calls, and experiment metadata persistence.

Explicit non-goals: no web frontend, HTTP API, or relational database. EEG acquisition drivers, low-level UR robot drivers, and evidence integrators (`rosneuro_integrator`, `rosneuro_integrator_exponential`) are external ROSNeuro workspace dependencies or git submodules declared via `.gitmodules`.

## 2. Tech Stack, Runtime, and Dependencies

The workspace targets **Ubuntu Linux**, **ROS 1 Noetic**, **Catkin** (CMake `>= 3.0.2`, `package.xml` format 2), **GCC** (`gnu11`, `c++14`), **Python 3** (`rospy` with Catkin `setup.py`), **MATLAB** (with C++ MEX compilation), **Bash**, and **Perl**. The repository root carries an MIT `LICENSE`, whereas vendored BioSig and NaN toolbox sources documented in `matlab_scripts/biosig/README` are licensed under the GPL.

| Layer | Component | Purpose and Usage |
| :--- | :--- | :--- |
| Middleware | ROS 1 Noetic, `catkin`, `roscpp`, `rospy` | Node lifecycle, topic transport, `std_srvs::Empty` RPCs, parameter server, `dynamic_reconfigure`, `roslaunch` |
| ROSNeuro Core | `rosneuro_msgs`, `rosneuro_data` | `NeuroFrame`, `NeuroOutput`, and `NeuroEvent` message types; EEG data conversion utilities (`NeuroDataTools`) |
| External Integrators | `rosneuro_integrator`, `rosneuro_integrator_exponential` | Evidence accumulation nodes upstream of feedback wheel nodes (referenced in `.vscode/c_cpp_properties.json`) |
| Visual Rendering | `neurodraw` | 2D primitives (`Engine`, `Cross`, `Ring`, `Arc`, `Rectangle`), `Palette`, and `KeyboardEvent` callbacks |
| Linear Algebra | `Eigen3` | `Eigen::MatrixXf`, `Eigen::MatrixXd`, and `Eigen::VectorXd` buffers in `rosneuro_processing` |
| Offline MATLAB | BioSig, NaN Toolbox, `cnbi-smrtrain`, libSVM, liblinear, `matndf` | GDF ingestion, NaN-safe statistics MEX kernels (`mex.h`), SMR feature extraction, classifier training, fusion weighting |

## 3. Architecture, Directory Layout, and Module Structure

The system separates into two coupled tiers: an **offline MATLAB and shell pipeline** for model and fusion calibration, and an **online distributed ROS 1 Catkin workspace** of seven packages orchestrated across participant workstations and the UR master.

| Subsystem | Grounded Repository Paths | Responsibility |
| :--- | :--- | :--- |
| Root Workspace & Automation | `.catkin_workspace`, `.gitignore`, `.gitmodules`, `LICENSE`, `createDecoder.sh`, `calcFusionInformation.sh`, `pass_data_to_rog.sh`, `.vscode/c_cpp_properties.json`, `.vscode/settings.json`, `src/.vscode/c_cpp_properties.json`, `src/.vscode/settings.json` | Catkin workspace root marker, submodule declarations, IDE include and Python 3 paths, offline decoder creation, fusion parameter calculation, and artifact transfer to the ROG machine |
| Multi-PC & UR Setup | `setup_codes/ur_master.sh`, `setup_codes/ur_asus.sh`, `setup_codes/ur_rog.sh`, `setup_codes/two_pcs/asus_cBCI.sh`, `setup_codes/two_pcs/asus_cBCI_ur.sh`, `setup_codes/two_pcs/localmachine_rog_cBCI.sh` | Configures ROS master URIs, host IP bindings, and multi-PC collaborative BCI networking with or without UR robotic arm integration |
| Spatial Filters & Artifacts | `extra/laplacian16.dat`, `extra/lapmask_antneuro_32.dat`, `decoders/.placeholder`, `extra/gdf_recordings/.placeholder`, `extra/confusion_matrices/.placeholder`, `extra/fusion_weights/.placeholder`, `extra/fuzzy_templates/.placeholder`, `extra/pipeline_general_informations/.placeholder` | 16-channel and 32-channel ANT Neuro Laplacian spatial filter masks plus directory anchors for trained decoders, GDF biosignal logs, confusion matrices, fusion weights, fuzzy templates, and session info |
| `collaborative_bci` | `src/collaborative_bci/CMakeLists.txt`, `src/collaborative_bci/package.xml`, `src/collaborative_bci/src/.placeholder`, `src/collaborative_bci/launchers/collaborative/_collaborative_bci_calibration.launch`, `src/collaborative_bci/launchers/collaborative/collaborative_bci_control.launch` | Top-level orchestration package providing XML launch files for collaborative calibration and closed-loop control sessions |
| `rosneuro_processing` | `src/rosneuro_processing/CMakeLists.txt`, `src/rosneuro_processing/package.xml`, `src/rosneuro_processing/src/SmrBci.cpp`, `src/rosneuro_processing/src/SmrBci_saving.cpp`, `src/rosneuro_processing/src/EogBci.cpp`, `src/rosneuro_processing/src/fakeprocessing.cpp` | Real-time SMR motor-imagery classification, probability file logging variant, dynamic EOG ocular artifact detection, and synthetic processing simulator |
| `rosneuro_feedback_wheel` | `src/rosneuro_feedback_wheel/CMakeLists.txt`, `src/rosneuro_feedback_wheel/package.xml`, `src/rosneuro_feedback_wheel/README.md`, `src/rosneuro_feedback_wheel/src/SingleWheel.cpp`, `src/rosneuro_feedback_wheel/src/ControlWheel.cpp`, `src/rosneuro_feedback_wheel/src/TrainingWheel.cpp`, `src/rosneuro_feedback_wheel/src/Autopilot.cpp`, `src/rosneuro_feedback_wheel/src/TrialSequence.cpp`, `src/rosneuro_feedback_wheel/src/controlwheel.cpp`, `src/rosneuro_feedback_wheel/src/trainingwheel.cpp` | C++ visual neurofeedback wheel rendering, continuous control protocol, trial-based calibration protocol, linear and sinusoidal autopilots, and randomized trial scheduler |
| `rosneuro_feedback` | `src/rosneuro_feedback/CMakeLists.txt`, `src/rosneuro_feedback/package.xml`, `src/rosneuro_feedback/setup.py`, `src/rosneuro_feedback/src/rosneuro_feedback/feedback.py`, `src/rosneuro_feedback/src/rosneuro_feedback/smr_calibration.py` | Python `rospy` visual feedback and SMR calibration node implementations |
| `fusion_methods` | `src/fusion_methods/CMakeLists.txt`, `src/fusion_methods/package.xml`, `src/fusion_methods/setup.py`, `src/fusion_methods/src/fusion_methods/AsyncServiceProxy.py`, `src/fusion_methods/src/acquire_confusion_matrix_NOT_USING/acquisition_confusion_matrix.py` | Multi-user cBCI fusion package containing non-blocking ROS service proxy logic and a retired confusion-matrix acquisition script |
| `event_bus_splitter` | `src/event_bus_splitter/CMakeLists.txt`, `src/event_bus_splitter/package.xml`, `src/event_bus_splitter/setup.py`, `src/event_bus_splitter/.vscode/c_cpp_properties.json`, `src/event_bus_splitter/src/event_bus_splitter/event_bus_splitter.py` | Splits and routes ROSNeuro event-bus messages across collaborative experiment participants and loggers |
| `save_general_informations` | `src/save_general_informations/CMakeLists.txt`, `src/save_general_informations/package.xml`, `src/save_general_informations/setup.py`, `src/save_general_informations/src/save_general_informations/save_general_informations.py` | Captures and writes general pipeline run parameters into the artifact directory anchored by `extra/pipeline_general_informations/.placeholder` |
| Offline MATLAB & MEX | `matlab_scripts/extract_fusion_information.m`, `matlab_scripts/study_weights.m`, `matlab_scripts/biosig/README`, `matlab_scripts/biosig/NaN/Makefile`, `matlab_scripts/biosig/NaN/src/covm_mex.cpp`, `matlab_scripts/biosig/NaN/src/histo_mex.cpp`, `matlab_scripts/biosig/NaN/src/kth_element.cpp`, `matlab_scripts/biosig/NaN/src/linear.cpp`, `matlab_scripts/functions/cnbi-smrtrain/scripts/description2log.sh`, `matlab_scripts/functions/cnbi-smrtrain/scripts/donotprintlines.pl`, `matlab_scripts/functions/cnbi-smrtrain/scripts/doprintlines.pl`, `matlab_scripts/functions/cnbi-smrtrain/toolboxes/biosig/t400/libSVM/Makefile`, `matlab_scripts/functions/cnbi-smrtrain/toolboxes/matndf/example/Makefile` | Fusion weight extraction and analysis scripts, CNBI SMR training utilities, and compiled BioSig NaN-tolerant MEX kernels (covariance, histograms, quickselect order statistics, liblinear helpers) |

## 4. Entry Points and Execution Flow

### Executable Entry Points
- **C++ Control Feedback Node** (`src/rosneuro_feedback_wheel/src/controlwheel.cpp`, `main`): calls `ros::init(argc, argv, "controlwheel")`, constructs `ros::NodeHandle` and `rosneuro::feedback::ControlWheel`, invokes `ControlWheel::configure()` (calling `ros::shutdown()` and returning `0` on failure), then executes the blocking `ControlWheel::run()` loop.
- **C++ Training Feedback Node** (`src/rosneuro_feedback_wheel/src/trainingwheel.cpp`, `main`): calls `ros::init(argc, argv, "trainingwheel")`, constructs `rosneuro::feedback::TrainingWheel`, validates `TrainingWheel::configure()`, and executes `TrainingWheel::run()`.
- **C++ Synthetic Processing Node** (`src/rosneuro_processing/src/fakeprocessing.cpp`, `main`): calls `ros::init(argc, argv, "fakeprocessing")`, subscribes to `SUBTOPIC`, publishes `NeuroOutput` on `PUBTOPIC`, and spins at `ros::Rate r(256)` using Eigen buffers (`dmap`, `dbuf`, `dvec`).
- **ROS Launch Orchestrators**: `src/collaborative_bci/launchers/collaborative/_collaborative_bci_calibration.launch` (calibration) and `src/collaborative_bci/launchers/collaborative/collaborative_bci_control.launch` (online control).
- **Python ROS Nodes**: `event_bus_splitter.py`, `feedback.py`, `smr_calibration.py`, `save_general_informations.py`, and fusion consumers importing `AsyncServiceProxy.py`.
- **Offline Scripts**: `createDecoder.sh`, `calcFusionInformation.sh` (executing `matlab_scripts/extract_fusion_information.m`), `pass_data_to_rog.sh`, `matlab_scripts/study_weights.m`, and host setup scripts under `setup_codes`.

### End-to-End Execution Flow
```text
[1. Calibration Phase]
setup_codes scripts -> _collaborative_bci_calibration.launch
  -> EEG Acquisition publishes NeuroFrame
  -> TrainingWheel (TrialSequence + Autopilot) or smr_calibration.py emits NeuroEvent markers
  -> GDF recordings saved -> createDecoder.sh trains SMR decoders
  -> calcFusionInformation.sh (extract_fusion_information.m) outputs confusion matrices,
     fusion weights, fuzzy templates -> pass_data_to_rog.sh syncs artifacts to ROG host

[2. Online Collaborative Control Phase]
collaborative_bci_control.launch
  -> Per-subject NeuroFrame -> EogBci (artifact gate) & SmrBci or SmrBci_saving (PSD + decoder)
  -> External ROSNeuro Integrator -> fusion_methods (AsyncServiceProxy.py)
  -> ControlWheel or feedback.py renders wheel, detects threshold hits, emits NeuroEvent
  -> event_bus_splitter.py routes events; UR robot receives commands; save_general_informations.py logs run
```

## 5. Core Data Models, Schemas, and State

### ROS Message and Dynamic Reconfigure Contracts
- **`rosneuro_msgs::NeuroFrame`**: Carries raw EEG frames with metadata `eeg.info.nsamples` (default `32`), `eeg.info.nchannels` (default `16`), and contiguous sample payload `eeg.data`.
- **`rosneuro_msgs::NeuroOutput`**: Carries classifier or integrator posterior probabilities in `softpredict.data` (`std::vector<float>`). Both `ControlWheel` and `TrainingWheel` read scalar index `0` (`msg.softpredict.data.at(0)`) to position the wheel arc and evaluate threshold crossings.
- **`rosneuro_msgs::NeuroEvent`**: Carries `header.stamp` (`ros::Time`) and integer `event` code (for example `Events::CFeedback` and trial boom codes).
- **`rosneuro_processing::EogBciConfig`**: Dynamic reconfigure schema exposing `eog_filter_fcoff1` (`double`), `eog_filter_fcoff2` (`double`), and EOG artifact threshold.

### C++ Feedback and Signal-Processing State Models
```cpp
namespace rosneuro::feedback {
  enum class Direction { Left, Right, Forward, None, Timeout };
  struct Trial { int classid; int duration; };

  // SingleWheel base state (inherited by ControlWheel and TrainingWheel)
  // Visual handles: engine_, cross_, ring_, arc_, mline_, rline_, lline_, minline_, maxline_
  // Calibration state: angle_range_ (deg), input_min_, input_max_, thresholds_[2], user_quit_

  // Autopilot hierarchy
  // Autopilot:   float dt_ (milliseconds per tick)
  // LinearPilot: float step_
  // SinePilot:   float frequency_, scale_, amplitude_, offset_, value_, t_; int sign_; RNG rndgen_
}

namespace rosneuro {
  // SmrBci / EogBci shared acquisition geometry
  // int buffer_size_ (512), n_channels_ (16), sampling_freq_ (512), n_samples_ (32)
  // float framerate_ = 1000.0f * n_samples_ / sampling_freq_  (62.5 ms default)
  // SmrBci extra: lap_path_, psd_wlength_ (256), psd_novl_ (128), psd_dolog_ (1), output_probabilities
  // EogBci extra: eog_type_ (3), eog_order_ (2), eog_fcoff1_ (1.0), eog_fcoff2_, threshold
}
```

### MEX Statistical Data Structures (`matlab_scripts/biosig/NaN`)
- `matlab_scripts/biosig/NaN/src/histo_mex.cpp`: defines `typedef int mwSize;` and `struct sort_t` ordered by `compare(const void *a, const void *b)` for vectorized column histograms with optional weight vector `W`.
- `matlab_scripts/biosig/NaN/src/kth_element.cpp`: defines `typedef int mwSize;` and `typedef int mwIndex;` for in-place `double*` array selection.
- `matlab_scripts/biosig/NaN/src/linear.cpp`: defines `typedef signed char schar;` and template helpers `swap`, `min`, `max`, `clone`, and `print_string_stdout`.

### State Invariants
1. **Threshold Pair Cardinality and Bounds**: `thresholds_` must hold exactly two floats (`thresholds_.at(0)` for `Direction::Left` upper trigger, `thresholds_.at(1)` for `Direction::Right` lower trigger), each constrained within `[input_min_, input_max_]`.
2. **Wheel Angular Domain**: `angle_range_` must lie in `[0.0f, 360.0f]` (default `180.0f`).
3. **Unique Class Registration**: `TrialSequence::addclass` rejects duplicate `classid` entries already present in `sequence_`.
4. **Frame Shape Validation**: `fakeprocessing::on_received_data` accepts a `NeuroFrame` only when `msg->eeg.info.nsamples == n_samples` and `msg->eeg.info.nchannels == n_channels`.
5. **Callback Freshness Flag**: `ControlWheel` and `TrainingWheel` clear `has_new_input_` each loop tick and raise it inside `on_received_data` upon receiving a fresh `NeuroOutput`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP or REST routes exist; all runtime IPC uses ROS 1 topics, ROS services, dynamic reconfigure callbacks, keyboard events, CLI shell invocations, and MATLAB MEX calls.

### ROS 1 Topics, Services, and Dynamic Reconfigure
| Interface | Direction & Transport | Message or Service Type | Producers, Consumers, and Semantics |
| :--- | :--- | :--- | :--- |
| Root topic: namespace `events`, leaf `bus` (slash-joined with leading slash) | Pub-Sub, queue size `1` | `rosneuro_msgs::NeuroEvent` | Published by `ControlWheel::setevent` and `TrainingWheel::setevent`; split and routed by `src/event_bus_splitter/src/event_bus_splitter/event_bus_splitter.py` |
| Root topic: namespace `integrator`, leaf `neuroprediction` (slash-joined with leading slash) | Pub-Sub, queue size `1` | `rosneuro_msgs::NeuroOutput` | Consumed by `ControlWheel::on_received_data` and `TrainingWheel::on_received_data` |
| Processing stream (`SUBTOPIC`, `PUBTOPIC`) | Pub-Sub | `rosneuro_msgs::NeuroFrame` -> `rosneuro_msgs::NeuroOutput` | Used by `src/rosneuro_processing/src/fakeprocessing.cpp` and `SmrBci` (`SmrBci.cpp`, `SmrBci_saving.cpp`) |
| `SmrBci` classify RPC | ROS Service | `std_srvs::Empty` | Handled by `SmrBci::on_request_classify`; called non-blockingly via `src/fusion_methods/src/fusion_methods/AsyncServiceProxy.py` |
| `SmrBci` reset RPC | ROS Service | `std_srvs::Empty` | Handled by `SmrBci::on_request_reset`; triggers `SmrBci::Reset()` |
| `EogBci` dynamic reconfigure | Dynamic Reconfigure | `rosneuro_processing::EogBciConfig` | Handled by `EogBci::on_reconfigure_callback` for live `eog_filter_fcoff1`, `eog_filter_fcoff2`, and threshold updates |

### Interactive Keyboard Protocol (`SingleWheel::on_keyboard_event`)
Key-release events (`event.state == 0`) are ignored. On key-press (`event.state != 0`):
- `neurodraw::EventKey::ESCAPE`: invokes `engine_->quit()` and sets `user_quit_ = true`.
- `neurodraw::EventKey::a`: moves arc to `input2angle(thresholds_.at(0))` and invokes `show_boom(Direction::Left)`.
- `neurodraw::EventKey::d`: moves arc to `input2angle(thresholds_.at(1))` for right-side target preview.

### CLI Scripts, Node Invocations, and MEX Signatures
| Interface | Invocation | Contract and Exit Semantics |
| :--- | :--- | :--- |
| Offline pipeline scripts | `bash createDecoder.sh`, `bash calcFusionInformation.sh`, `bash pass_data_to_rog.sh` | Train decoders, run `matlab_scripts/extract_fusion_information.m`, and sync data to the ROG host |
| Multi-PC network scripts | `setup_codes/ur_master.sh`, `setup_codes/ur_asus.sh`, `setup_codes/ur_rog.sh`, `setup_codes/two_pcs/asus_cBCI.sh`, `setup_codes/two_pcs/asus_cBCI_ur.sh`, `setup_codes/two_pcs/localmachine_rog_cBCI.sh` | Sourced or executed to export ROS master and network variables for UR, ASUS, and ROG hosts |
| ROS wheel binaries | `rosrun rosneuro_feedback_wheel controlwheel` and `trainingwheel` | Return exit code `0` on both normal termination and `configure()` failure (after `ROS_ERROR` and `ros::shutdown()`) |
| Synthetic processor | `rosrun rosneuro_processing fakeprocessing` | Loops at `256` Hz until ROS shutdown |
| MATLAB MEX functions | `HIS = histo_mex(Y)` (1 to 3 inputs with optional `W`), `covm_mex(...)`, `kth_element(...)` | Standard MATLAB `mexFunction` interface; `histo_mex` prints usage via `mexPrintf` when `PInputCount <= 0` or `PInputCount > 3` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Visual Wheel Geometry and Input Projection (`SingleWheel.cpp`)
`SingleWheel::setup()` constructs seven `neurodraw` primitives centered on the canvas:
- Fixation cross: `Cross(0.3f, 0.05f)`.
- Static outer ring: `Ring(0.8f, 0.15f, Palette::grey)`.
- Moving 120-degree arc: `Arc(0.8f, 0.15f, 2.0 * M_PI / 3.0f, Palette::lightgrey)`.
- Centerline and threshold rectangles (`0.01f` by `0.15f`, filled): `mline_` (`darkgreen`), `rline_` (`firebrick`), `lline_` (`royalblue`), and range bounds `minline_` (`dimgray`) plus `maxline_`.

Incoming probabilities map linearly to angular coordinates via `SingleWheel::input2angle(float input)`:
- `angle = (angle_range_ - 0.0f) * ((input - input_min_) / (input_max_ - input_min_)) + 0.0f`.
- `SingleWheel::move(float angle)` rotates `arc_` by `angle - 60.0f` degrees to align the 120-degree arc center with `angle`.
- `SingleWheel::set_angle_range(float angle)` rotates `minline_` to `angle_range_ / 2.0f - 90.0f` and `maxline_` to `angle_range_ / 2.0f + 90.0f`.
- `SingleWheel::set_threshold(float input, Direction dir)` computes midpoint `input_c = (input_max_ + input_min_) / 2.0f` and offset `dist_c = std::fabs(input_c - input)` before placing left or right markers.
- `show_cue(dir)` maps `Left`, `Right`, `Forward`, `None` to `CuePalette` indices `0..3` (fallback `dimgray`); `show_boom(dir)` maps `Left`, `Right`, `Forward`, `Timeout` to `CuePalette` indices `0..3` (fallback `lightgrey`).

### 2. Autopilot Feedback Trajectories (`Autopilot.cpp`)
Used by `TrainingWheel::run()` (instantiating `LinearPilot(1000.0f / rate_)` and `SinePilot(1000.0f / rate_, 0.25f, 0.5f)` behind an `Autopilot*` pointer) to drive deterministic or oscillatory wheel motion during guided calibration:

```cpp
// LinearPilot::set(float start, float stop, int duration)
float distance = stop - std::fabs(start);
step_ = distance / (static_cast<float>(duration) / dt_);

// SinePilot::set(float start, float stop, int duration)
float limit = scale_ * (stop - std::fabs(start));
amplitude_ = std::uniform_real_distribution<float>(0.0f, limit)(rndgen_);
sign_ = std::uniform_int_distribution<int>(0, 1)(rndgen_) ? -1 : 1;
offset_ = start; value_ = start; t_ = 0.0f;

// SinePilot::step(void) — dt_ and t_ in ms, frequency_ in Hz
float value = amplitude_ * std::sin(2.0f * M_PI * frequency_ * t_ / 1000.0f) + offset_;
float delta = value - value_;
value_ = value;
t_ = t_ + dt_;
return sign_ * delta;
```

### 3. Protocol Loops and Target-Hit Precedence (`TrainingWheel.cpp`, `ControlWheel.cpp`)
Both wheels run single-threaded loops paced by `ros::Rate r(rate_)` with `ros::spinOnce()` polling and `std::this_thread::sleep_for(std::chrono::milliseconds(msecs))` for inter-phase delays. `ControlWheel::run()` logs `"Protocol started"`, sleeps `duration_.begin`, and loops indefinitely emitting `Events::CFeedback` and polling threshold crossings until `user_quit_` is raised. `TrainingWheel::run()` iterates over `TrialSequence`, translating integer class event cues to `Direction` via `class2direction(eventcue)` (matching index in `classes_`, else `Direction::None`).

```cpp
// TrainingWheel::is_target_hit(float input, Direction dir, int elapsed, int duration)
Direction is_target_hit(float input, Direction dir, int elapsed, int duration) {
  if (input >= thresholds_[0]) return Direction::Left;
  if (input <= thresholds_[1]) return Direction::Right;
  if (dir == Direction::Forward && elapsed >= duration) return Direction::Forward;
  if (elapsed >= duration) return Direction::Timeout;
  return Direction::None;
}
// ControlWheel::is_over_threshold(float input) applies only the first two branches.
```

### 4. Randomized Trial Scheduling (`TrialSequence.cpp`)
- `create_trial_sequence(classes, trials)`: sets `nclasses_ = classes.size()`, computes `ntrials_` via `std::accumulate`, expands each `classes[i]` by `trials[i]` copies into `trial_sequence_`, and shuffles using `std::shuffle(..., rndgen_)`.
- `create_duration_sequence(mindur, maxdur)` and `addclass(classid, ntrials, mindur, maxdur)`: sample per-trial durations from `std::uniform_int_distribution<int>(mindur, maxdur)`. `addclass(classid, ntrials, dur)` delegates with `mindur = maxdur = dur`. `dump()` prints each trial index, class ID, and duration to `std::cout`.

### 5. Online EEG Signal Processing and Artifact Detection (`SmrBci.cpp`, `EogBci.cpp`)
- **Frame Cadence**: Both processors compute `framerate_ = 1000.0f * n_samples_ / sampling_freq_` (`62.5` ms at `32` samples and `512` Hz, equivalent to `16` Hz update rate) and initialize a `buffer_size_ x n_channels_` (`512 x 16`) ring buffer.
- **`SmrBci` Classification**: Buffers incoming `NeuroFrame` packets (`on_received_data`), transfers the ring buffer into an Eigen matrix inside `Classify()`, applies the Laplacian spatial filter (`lap_path_`), computes Welch PSD features (`psd_wlength_ = 256`, `psd_novl_ = 128`, `psd_dolog_ = 1`), and outputs class probabilities. `SmrBci_saving.cpp` adds an open `std::ofstream output_probabilities` recording probabilities to `out_smr.txt`.
- **`EogBci` Artifact Gating**: Configures a temporal EOG filter (`eog_type_ = 3`, `eog_order_ = 2`, `eog_fcoff1_ = 1.0`, `eog_fcoff2_`), processes buffered samples in `Apply()`, evaluates ocular contamination via `HasArtifacts()` and `HasArtifacts(unsigned int count)`, and applies live parameter updates in `on_reconfigure_callback` guarded by `update_if_different(first, second, epsilon)` with `ROS_WARN` notifications.

### 6. Order-Statistic Selection MEX Kernel (`kth_element.cpp`)
`findFirstK(double *array, size_t left, size_t right, size_t k)` implements iterative in-place Quickselect pivoting on midpoint `(left + right) / 2` to place the `k`-th smallest element in linear expected time for BioSig NaN-toolbox quantile computations.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### ROS Private Parameters
| Parameter | Type | Default | Owning Nodes |
| :--- | :--- | :--- | :--- |
| `~angle_range` | `float` | `180.0f` | `ControlWheel`, `TrainingWheel` |
| `~thresholds` | `std::vector<float>` | Required (length `2`) | `ControlWheel`, `TrainingWheel` |
| `~buffer_size` | `int` | `512` | `SmrBci`, `SmrBci_saving`, `EogBci` |
| `~n_channels` | `int` | `16` | `SmrBci`, `SmrBci_saving`, `EogBci` |
| `~sampling_freq` | `int` | `512` | `SmrBci`, `SmrBci_saving`, `EogBci` |
| `~n_samples` | `int` | `32` | `SmrBci`, `SmrBci_saving`, `EogBci` |
| `~lap_path` | `std::string` | Legacy `.whitk` `lapmask_16ch_eog12_16.dat` | `SmrBci`, `SmrBci_saving` (workspace ships `extra/laplacian16.dat`, `extra/lapmask_antneuro_32.dat`) |
| `~psd_wlength`, `~psd_novl`, `~psd_dolog` | `int` | `256`, `128`, `1` | `SmrBci`, `SmrBci_saving` |
| `~eog_filter_type`, `~eog_filter_order`, `~eog_filter_fcoff1` | `int`, `int`, `double` | `3`, `2`, `1.0` | `EogBci` (plus dynamic `eog_filter_fcoff2` and threshold) |

### Error Handling and Edge Cases
- **Configuration Failures**: Missing or non-2-element `thresholds` causes `configure()` to log `ROS_ERROR` and return `false`. Both `controlwheel.cpp` and `trainingwheel.cpp` then invoke `ros::shutdown()` and exit with status `0` (a strict reimplementation may return non-zero while preserving shutdown).
- **Bitwise Bound Checks**: `SingleWheel::set_threshold` and `SingleWheel::set_angle_range` validate ranges using bitwise `|` instead of logical `||`; behavior is equivalent for booleans, though reimplementations should use `||`.
- **Empty Prediction Vector Risk**: `on_received_data` in `ControlWheel` and `TrainingWheel` indexes `msg.softpredict.data.at(0)` directly without checking emptiness, throwing `std::out_of_range` on empty messages.
- **Hardcoded Host Paths**: `src/rosneuro_processing/src/SmrBci.cpp` (default `lap_path_`), `src/rosneuro_processing/src/SmrBci_saving.cpp` (`output_probabilities` targeting `out_smr.txt` in `extra`), and `.vscode/c_cpp_properties.json` hardcode author home directories. Reimplementations must expose these strictly as ROS parameters or relative workspace paths.
- **Deprecated Code and NaN Handling**: `src/fusion_methods/src/acquire_confusion_matrix_NOT_USING/acquisition_confusion_matrix.py` is inactive and must not be wired into production launches. In `matlab_scripts/biosig/NaN/src/kth_element.cpp`, the NaN pivot check is commented out, requiring callers to filter NaN values beforehand.
- **Manifest Metadata**: `package.xml` files in `collaborative_bci`, `event_bus_splitter`, and `fusion_methods` leave catkin template maintainer and license fields unpopulated; root `LICENSE` governs original code.

### Distributed Deployment
Production runs deploy across two participant workstations (ASUS and ROG) plus a UR robotic arm controller configured via `setup_codes/ur_master.sh`, `setup_codes/ur_asus.sh`, `setup_codes/ur_rog.sh`, `setup_codes/two_pcs/asus_cBCI.sh`, `setup_codes/two_pcs/asus_cBCI_ur.sh`, and `setup_codes/two_pcs/localmachine_rog_cBCI.sh`. Offline decoders and fusion tables are synchronized to the ROG host using `pass_data_to_rog.sh`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
Source the system ROS 1 Noetic environment first, then build the workspace, compile vendored MEX tools, and launch offline or online workflows:

```bash
# 1. Build Catkin ROS 1 workspace from repository root (then source generated devel setup)
catkin_make

# 2. Build vendored MATLAB NaN, libSVM, and matndf MEX components
make -f matlab_scripts/biosig/NaN/Makefile
make -f matlab_scripts/functions/cnbi-smrtrain/toolboxes/biosig/t400/libSVM/Makefile
make -f matlab_scripts/functions/cnbi-smrtrain/toolboxes/matndf/example/Makefile

# 3. Offline SMR decoder training, fusion weight extraction, and ROG synchronization
bash createDecoder.sh
bash calcFusionInformation.sh
bash pass_data_to_rog.sh

# 4. Online ROS calibration, control, and synthetic node verification
roslaunch src/collaborative_bci/launchers/collaborative/_collaborative_bci_calibration.launch
roslaunch src/collaborative_bci/launchers/collaborative/collaborative_bci_control.launch
rosrun rosneuro_processing fakeprocessing
rosrun rosneuro_feedback_wheel trainingwheel
rosrun rosneuro_feedback_wheel controlwheel
```

Automated `gtest` and `nosetests` targets remain commented out in the Catkin `CMakeLists.txt` templates. Verify a reimplementation by streaming synthetic EEG frames through `fakeprocessing`, inspecting randomized schedules with `TrialSequence::dump()`, testing `SingleWheel::on_keyboard_event` (`a`, `d`, `ESCAPE`), checking `EogBci` dynamic reconfigure transitions, and validating end-to-end calibration-to-control topic flow.

### Ordered Reimplementation Steps
1. **Provision ROS 1 Catkin Foundation**: Create the `.catkin_workspace` layout with external `rosneuro_msgs`, `rosneuro_data`, `rosneuro_integrator`, `rosneuro_integrator_exponential`, `neurodraw`, and `Eigen3` packages.
2. **Implement Signal Processing (`rosneuro_processing`)**: Build `EogBci` (ring buffer, bandpass filter, dynamic reconfigure), `SmrBci` (Laplacian mask loading, Welch PSD, classification, `Empty` services), `SmrBci_saving` (parameterized file sink), and `fakeprocessing`.
3. **Implement Visual Feedback (`rosneuro_feedback_wheel`)**: Build `Autopilot` (`LinearPilot`, `SinePilot`), `TrialSequence`, `SingleWheel`, `TrainingWheel`, `ControlWheel`, and both C++ `main` executables.
4. **Implement Python Collaboration Packages**: Build `event_bus_splitter`, `fusion_methods` (including `AsyncServiceProxy.py`), `rosneuro_feedback`, and `save_general_informations`.
5. **Wire Launchers and Multi-PC Networking**: Author `_collaborative_bci_calibration.launch`, `collaborative_bci_control.launch`, and host networking scripts under `setup_codes`.
6. **Build Offline MATLAB Calibration Suite**: Compile BioSig NaN MEX kernels and implement `createDecoder.sh`, `calcFusionInformation.sh`, `extract_fusion_information.m`, `study_weights.m`, and `pass_data_to_rog.sh`.

### Grounded Source Provenance
- **Workspace, Config, and Scripts**: `.catkin_workspace`, `.gitignore`, `.gitmodules`, `.vscode/c_cpp_properties.json`, `.vscode/settings.json`, `LICENSE`, `calcFusionInformation.sh`, `createDecoder.sh`, `pass_data_to_rog.sh`, `src/.vscode/c_cpp_properties.json`, `src/.vscode/settings.json`, `setup_codes/ur_asus.sh`, `setup_codes/ur_master.sh`, `setup_codes/ur_rog.sh`, `setup_codes/two_pcs/asus_cBCI.sh`, `setup_codes/two_pcs/asus_cBCI_ur.sh`, `setup_codes/two_pcs/localmachine_rog_cBCI.sh`.
- **Static Data and Placeholders**: `decoders/.placeholder`, `extra/confusion_matrices/.placeholder`, `extra/fusion_weights/.placeholder`, `extra/fuzzy_templates/.placeholder`, `extra/gdf_recordings/.placeholder`, `extra/laplacian16.dat`, `extra/lapmask_antneuro_32.dat`, `extra/pipeline_general_informations/.placeholder`.
- **Catkin Packages and Python Sources**: `src/collaborative_bci/CMakeLists.txt`, `src/collaborative_bci/package.xml`, `src/collaborative_bci/src/.placeholder`, `src/collaborative_bci/launchers/collaborative/_collaborative_bci_calibration.launch`, `src/collaborative_bci/launchers/collaborative/collaborative_bci_control.launch`, `src/event_bus_splitter/.vscode/c_cpp_properties.json`, `src/event_bus_splitter/CMakeLists.txt`, `src/event_bus_splitter/package.xml`, `src/event_bus_splitter/setup.py`, `src/event_bus_splitter/src/event_bus_splitter/event_bus_splitter.py`, `src/fusion_methods/CMakeLists.txt`, `src/fusion_methods/package.xml`, `src/fusion_methods/setup.py`, `src/fusion_methods/src/acquire_confusion_matrix_NOT_USING/acquisition_confusion_matrix.py`, `src/fusion_methods/src/fusion_methods/AsyncServiceProxy.py`, `src/rosneuro_feedback/CMakeLists.txt`, `src/rosneuro_feedback/package.xml`, `src/rosneuro_feedback/setup.py`, `src/rosneuro_feedback/src/rosneuro_feedback/feedback.py`, `src/rosneuro_feedback/src/rosneuro_feedback/smr_calibration.py`, `src/save_general_informations/CMakeLists.txt`, `src/save_general_informations/package.xml`, `src/save_general_informations/setup.py`, `src/save_general_informations/src/save_general_informations/save_general_informations.py`.
- **C++ ROSNeuro Modules**: `src/rosneuro_feedback_wheel/CMakeLists.txt`, `src/rosneuro_feedback_wheel/README.md`, `src/rosneuro_feedback_wheel/package.xml`, `src/rosneuro_feedback_wheel/src/Autopilot.cpp`, `src/rosneuro_feedback_wheel/src/ControlWheel.cpp`, `src/rosneuro_feedback_wheel/src/SingleWheel.cpp`, `src/rosneuro_feedback_wheel/src/TrainingWheel.cpp`, `src/rosneuro_feedback_wheel/src/TrialSequence.cpp`, `src/rosneuro_feedback_wheel/src/controlwheel.cpp`, `src/rosneuro_feedback_wheel/src/trainingwheel.cpp`, `src/rosneuro_processing/CMakeLists.txt`, `src/rosneuro_processing/package.xml`, `src/rosneuro_processing/src/EogBci.cpp`, `src/rosneuro_processing/src/SmrBci.cpp`, `src/rosneuro_processing/src/SmrBci_saving.cpp`, `src/rosneuro_processing/src/fakeprocessing.cpp`.
- **MATLAB and BioSig MEX Sources**: `matlab_scripts/extract_fusion_information.m`, `matlab_scripts/study_weights.m`, `matlab_scripts/biosig/README`, `matlab_scripts/biosig/NaN/Makefile`, `matlab_scripts/biosig/NaN/src/covm_mex.cpp`, `matlab_scripts/biosig/NaN/src/histo_mex.cpp`, `matlab_scripts/biosig/NaN/src/kth_element.cpp`, `matlab_scripts/biosig/NaN/src/linear.cpp`, `matlab_scripts/functions/cnbi-smrtrain/scripts/description2log.sh`, `matlab_scripts/functions/cnbi-smrtrain/scripts/donotprintlines.pl`, `matlab_scripts/functions/cnbi-smrtrain/scripts/doprintlines.pl`, `matlab_scripts/functions/cnbi-smrtrain/toolboxes/biosig/t400/libSVM/Makefile`, `matlab_scripts/functions/cnbi-smrtrain/toolboxes/matndf/example/Makefile`.
- **Inspected Symbols**: `Autopilot`, `LinearPilot` (`set`, `step`), `SinePilot` (`set`, `step`), `SingleWheel` (`setup`, `move`, `reset`, `show_fixation`, `hide_fixation`, `show_cue`, `hide_cue`, `show_boom`, `hide_boom`, `show_thresholds`, `hide_thresholds`, `on_keyboard_event`, `set_threshold`, `set_angle_range`, `input2angle`), `ControlWheel` (`configure`, `run`, `on_received_data`, `setevent`, `sleep`, `is_over_threshold`), `TrainingWheel` (`configure`, `class2direction`, `on_received_data`, `run`, `setevent`, `sleep`, `is_target_hit`), `TrialSequence` (`create_trial_sequence`, `create_duration_sequence`, `nclasses`, `ntrials`, `addclass`, `dump`, `size`, `begin`, `end`, `cbegin`, `cend`), `EogBci` (`configure`, `SetThreshold`, `GetFrameRate`, `on_received_data`, `Apply`, `HasArtifacts`, `on_reconfigure_callback`, `update_if_different`), `SmrBci` (`configure`, `GetFrameRate`, `Reset`, `on_received_data`, `Classify`, `on_request_classify`, `on_request_reset`), `main`, `mwSize`, `mwIndex`, `sort_t`, `compare`, `mexFunction`, `findFirstK`, `schar`, `swap`, `min`, `max`, `clone`, and `print_string_stdout`.