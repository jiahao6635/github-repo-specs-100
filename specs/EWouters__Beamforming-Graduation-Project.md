# EWouters/Beamforming-Graduation-Project — Reimplementation Specification

- **Rank**: 30
- **Repository**: `EWouters/Beamforming-Graduation-Project`
- **URL**: https://github.com/EWouters/Beamforming-Graduation-Project
- **Commit / Snapshot**: `fdbec365ca81492a8e7f939051d4f3ea78c09d1d` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`EWouters/Beamforming-Graduation-Project` (titled `android-beamforming` in `README.md`, MIT licensed via `LICENSE`) is the TU Delft Electrical Engineering graduation project (Group C) implementing near-field acoustic beamforming for ad-hoc smartphone microphone arrays with arbitrary, known 3D sensor coordinates. The repository unifies four engineering deliverables:

1. **Acoustic Simulation and Beamforming DSP**: A MATLAB room-acoustics simulator using a modified Allen-Berkley and Peterson image-source method (`02 - Thesis/02 - Beamforming/tex_files/Design.tex`), fixed Delay-and-Sum Beamforming (`dsb`, `arweights`), recursive spatial covariance estimation for adaptive Minimum Variance Distortionless Response (MVDR) beamforming (`pwest`), real-input FFT transforms (`rfft`, `irfft`), and ITU-T P.56 active speech level metering (`activlev`, `activlevg`, `maxfilt`).
2. **Modular MATLAB GUI Framework**: Detachable multi-tab containers (`std_panel`), normalized grid positioning (`grid2pos`), channel-routing selectors (`std_selector_ui`), and extensible plot panels (`std_ui`, `std_window`).
3. **Android Audio Capture**: Dual-mode uncompressed PCM WAV and compressed audio recording (`ExtAudioRecorder`) alongside a Gradle-packaged Android measurement client (`bep_c.measurementapp`).
4. **Directivity, Acoustic Measurements, and Theses**: MATLAB scripts for smartphone microphone directivity, Maximum Length Sequence (MLS) impulse-response analysis, equalization filter generation, and LaTeX thesis builds.

**Scope and Non-Goals**: This system is an offline and host-side MATLAB research workbench paired with Android recording components. It deliberately excludes network servers, HTTP endpoints, authentication, cloud storage, relational databases, and automated continuous integration pipelines.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is predominantly MATLAB (6,500,612 bytes MATLAB, 1,513,462 bytes MATLAB-published HTML documentation, and 729,787 bytes LaTeX across 2,944 repository files), supplemented by Java Android modules, GNU Make, and LaTeX templates.

| Component | Technology or Artifact | Version or Constraint | Purpose and Grounded Source |
| :--- | :--- | :--- | :--- |
| Host DSP and GUI Runtime | MATLAB (`classdef < handle`, Handle Graphics, `sparse`, `blkdiag`, `mat2cell`, `fft`) | Desktop MATLAB with `uitabgroup` and `uipanel` | Executes beamforming DSP (`10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m`), GUI (`10 - Code/04 - Geintegreerd/GUI/lib/std_panel.m`), directivity, and measurement scripts |
| Vendored Speech Toolbox | VOICEBOX (Mike Brookes) | Vendored source (`rfft.m` rev 713) | Real DFT (`rfft`, `irfft`), active speech metering (`activlev`, `activlevg`), sliding max filter (`maxfilt`), spectral subtraction (`10 - Code/03 - Beamforming/BeamformGUI_v1.1/Voicebox/specsub.m`) |
| Vendored Array and Speech Examples | Array Toolbox (Kevin D. Donohue) and Colea | Vendored MATLAB scripts | Distance array weighting (`arweights`), spectrum analysis (`10 - Code/03 - Beamforming/Examples/Array Toolbox/spectrumlevel.m`, `10 - Code/03 - Beamforming/Examples/Colea/SPECTRG.M`) |
| Android Build System | Gradle with `com.android.tools.build:gradle:1.1.0` via `jcenter()` | Module `:app` | Builds `bep_c.measurementapp` (`10 - Code/02 - Implementatie/01 - Android/MeasurementApp/build.gradle`) |
| Android Platform and Libraries | Android SDK, `com.android.support:appcompat-v7:22.1.1`, local JAR tree | `compileSdkVersion 22`, `buildToolsVersion 21.1.2`, `minSdkVersion 15`, `targetSdkVersion 22` | App compilation and runtime (`10 - Code/02 - Implementatie/01 - Android/MeasurementApp/app/build.gradle`) |
| Android Media Capture | `android.media.AudioRecord`, `android.media.AudioFormat`, `android.media.MediaRecorder`, `java.io.RandomAccessFile` | Android API 15+ | Uncompressed PCM WAV and compressed audio capture (`10 - Code/02 - Implementatie/01 - Android/BasicPlayerRecorder/src/com/googleproject/basicplayerrecorder/ExtAudioRecorder.java`) |
| Document Typesetting | TeX Live or MiKTeX 2.9 (`xelatex`, `pdflatex`, `bibtex`), GNU `make` | TU Delft thesis template | Compiles literature review, requirements, and three subgroup theses (`02 - Thesis/03_Implementatie/Makefile`, `02 - Thesis/02 - Beamforming/README.txt`) |

## 3. Architecture, Directory Layout, and Module Structure

The repository uses a numbered top-level monorepo layout separating literature (`01`), subgroup theses (`02`), requirements (`03`), software (`10`), and experimental measurements (`11`). Within the software tree, the MATLAB GUI library (`std_panel`, `std_selector_ui`, `std_ui`) iterated through measurement and standalone beamformer GUIs before converging into the integrated MATLAB package.

| Subsystem | Key File Paths (Exact Repository Paths) | Responsibilities |
| :--- | :--- | :--- |
| Root Metadata | `README.md`, `LICENSE`, `.gitignore`, `4rvmmywr.cmy.txt`, `10 - Code/communicatie.txt` | Project identity, MIT license, VCS ignore rules, and team communication notes |
| Integrated Beamformer DSP | `10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/arweights.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/pwest.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/rfft.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/irfft.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/activlev.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/activlevg.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/maxfilt.m` | Near-field DSB, distance shading weights, block-diagonal STFT covariance recursion for MVDR, conjugate-symmetric real FFT, active speech level metering, exponential sliding max filter |
| Integrated MATLAB GUI | `10 - Code/04 - Geintegreerd/GUI/lib/grid2pos.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_class.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_panel.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_selector_ui.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_ui.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_window.m` | Normalized grid positioning, pop-out tab panel container, dual-listbox channel router, base plot panel, window container, and template class |
| Published GUI HTML Mirrors | `10 - Code/04 - Geintegreerd/GUI/lib/html/std_panel.html`, `10 - Code/04 - Geintegreerd/GUI/lib/html/std_selector_ui.html`, `10 - Code/04 - Geintegreerd/GUI/lib/html/std_ui.html` (mirrored identically across `10 - Code/02 - Implementatie/04 - metingen/GUI/lib/html/std_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.1/GUI/lib/html/std_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.2/GUI/lib/html/std_ui.html` and sibling `std_panel.html`, `std_selector_ui.html`) | MATLAB-published documentation embedding complete source implementations of `std_panel`, `std_selector_ui`, and `std_ui` |
| Android Recording and App | `10 - Code/02 - Implementatie/01 - Android/BasicPlayerRecorder/src/com/googleproject/basicplayerrecorder/ExtAudioRecorder.java`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/settings.gradle`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/build.gradle`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/app/build.gradle` | Uncompressed PCM WAV and compressed audio recorder class plus Android Gradle project configuration |
| Beamforming Examples | `10 - Code/03 - Beamforming/BeamformGUI_v1.1/Voicebox/specsub.m`, `10 - Code/03 - Beamforming/BeamformGUI_v1.1/Voicebox/specsubm.m`, `10 - Code/03 - Beamforming/Examples/Code van Jorge/Voicebox/specsub.m`, `10 - Code/03 - Beamforming/Examples/Code van Jorge/Voicebox/specsubm.m`, `10 - Code/03 - Beamforming/Examples/Array Toolbox/spectrumlevel.m`, `10 - Code/03 - Beamforming/Examples/Colea/DESIGN.M`, `10 - Code/03 - Beamforming/Examples/Colea/SPECSEL.M`, `10 - Code/03 - Beamforming/Examples/Colea/SPECTRG.M` | Reference spectral subtraction routines, array spectrum level computation, and Colea speech visualization examples |
| Directivity Analysis | `10 - Code/01 - Directivities/directivity.m`, `10 - Code/01 - Directivities/function_directivities.m`, `10 - Code/01 - Directivities/check_ir_terugvinden.m`, `10 - Code/01 - Directivities/check_computersnelheid.m`, `02 - Thesis/01_Directivity/afbeeldingen/puntenineenpoolvlak.m` | Smartphone directivity calculation, impulse-response recovery verification, runtime benchmarking, and polar-plane point generation |
| Measurement Processing | `11 - Metingen/01_Proefmeting 23-4/proefcode_v1_Tim.m`, `11 - Metingen/01_Proefmeting 23-4/signalen_proefmeting.m`, `11 - Metingen/01_Proefmeting 23-4/verwerking/AnalyseMLSSequence.m`, `11 - Metingen/02_Meting/filter_definitief/datapoints_to_beamformer.m`, `11 - Metingen/02_Meting/filter_definitief/log_equalizer.m`, `11 - Metingen/02_Meting/filter_maken/Toeplitz_thesis.m` | Trial measurement excitation signals, MLS impulse-response deconvolution, Toeplitz filter synthesis, logarithmic equalization, and data-to-beamformer conversion |
| Theses, Literature, Requirements | `01 - Literatuuronderzoek/literatuuronderzoek.tex`, `02 - Thesis/01_Directivity/report_directivity.tex`, `02 - Thesis/02 - Beamforming/tex_files/Design.tex`, `02 - Thesis/02 - Beamforming/README.txt`, `02 - Thesis/03_Implementatie/Makefile`, `03 - Programma van eisen/Beamforming/PvE_beamforming.tex`, `03 - Programma van eisen/Implementatie/main.tex` | Literature survey, system requirements, beamforming design chapter, directivity and implementation theses, and LaTeX build definitions |

## 4. Entry Points and Execution Flow

Because the repository is a multi-part academic engineering suite rather than a single daemon, execution flows through four distinct entry points:

1. **MATLAB Interactive GUI Workflow**:
   - A host window instantiated from `std_window` (`10 - Code/04 - Geintegreerd/GUI/lib/std_window.m`) owns a central controller (`mainObj`) exposing `mainObj.DataBuffer.ChanNames` and mounts one or more `std_panel` containers.
   - Inside those panels, `std_selector_ui(parent, mainObj, name)` and concrete `std_ui(parent, mainObj)` subclasses build controls via `graphicsCode` and `grid2pos`.
   - User interactions route through Handle Graphics callbacks: `pbUpdate_Callback` refreshes channel lists and button enable states; `pbAdd_Callback` and `pbRemove_Callback` mutate `obj.ChanNames`; `pbPlay_Callback` triggers playback; `pbPop_Callback`, `pbPopBack_Callback`, and `closeReq_Callback` detach and re-dock tabs between `TabGroup1` and `TabGroup2`.
2. **MATLAB Simulation and Beamforming Pipeline**:
   - Local source audio files are loaded and trimmed or zero-padded to the simulation window (`02 - Thesis/02 - Beamforming/tex_files/Design.tex`).
   - Room impulse responses between each source and microphone are generated via the modified image-source method, convolved with source tracks, summed per microphone, and corrupted with white Gaussian noise at the configured SNR (optionally adding random microphone position perturbations).
   - Multi-channel frames pass either to time-domain `dsb(x, xPrev, fs, s, m, c, iw)` (delegating distance shading to `arweights` when `iw` is nonzero) or through frequency-domain framing (`rfft` -> `pwest` covariance recursion -> adaptive MVDR weights -> `irfft`), with speech levels normalized or measured via `activlev` or `activlevg`.
3. **Android Recording Lifecycle**:
   - An Android Activity obtains a recorder via `ExtAudioRecorder.getInstance(recordingCompressed, recFS, audio_input, channel_config)` or directly constructs `ExtAudioRecorder(uncompressed, audioSource, sampleRate, channelConfig, audioFormat)`.
   - Control flows strictly as `setOutputFile(argPath)` -> `prepare()` -> `start()` -> periodic `onPeriodicNotification(AudioRecord)` buffer writes (with optional `getMaxAmplitude()` metering) -> `release()` (or `reset()` for reuse).
4. **Measurement Scripts and Thesis Builds**:
   - Directivity and measurement scripts run directly in the MATLAB workspace (`10 - Code/01 - Directivities/directivity.m`, `11 - Metingen/01_Proefmeting 23-4/verwerking/AnalyseMLSSequence.m`, `11 - Metingen/02_Meting/filter_definitief/datapoints_to_beamformer.m`).
   - Thesis PDFs compile via GNU Make on `02 - Thesis/03_Implementatie/Makefile` (`pdflatex` -> `bibtex` -> two `pdflatex` passes) or via `xelatex` and `bibtex` per `02 - Thesis/02 - Beamforming/README.txt`.

## 5. Core Data Models, Schemas, and State

All runtime state is held in MATLAB matrices, MATLAB `handle` objects, local audio files, and the Android `ExtAudioRecorder` state machine.

### DSP Matrices and Signal State

| Structure | Dimensions and Type | Semantics and Invariants |
| :--- | :--- | :--- |
| `x`, `xPrev` (`dsb`) | Real finite matrix `[N_frame x M]` | Current and immediately preceding multi-microphone audio frames; both must be non-empty, real, and finite |
| `s`, `m` (`dsb`) | `s`: real finite `3 x 1`; `m`: real finite `3 x M` | 3D source coordinate column vector and `M`-microphone positions in meters |
| `rst`, `ar`, `wghts` (`arweights`, `dsb`) | Real length-`M` vectors | Source-to-sensor Euclidean distances `rst` and corresponding shading weights giving maximum gain to `min(rst)` |
| `X_s` (`pwest`) | Complex matrix `[>= (L_b + 1) x Nmics]` | One-sided STFT frame across frequency bins `0..L_b` and `Nmics` channels (produced by `rfft`) |
| `EP_ss`, `EP_ssu` (`pwest`) | Sparse Hermitian block-diagonal matrix `[D x D]`, `D = Nmics * (L_b + 1)` | Exponentially smoothed spatial cross-spectral covariance matrix with `Nmics x Nmics` blocks along the main diagonal |
| `grid1`, `pos` (`grid2pos`) | Length `0..12` real vector -> `[left, bottom, width, height]` | Layout descriptor `[x, y, xNum, yNum, xSize, ySize, l, r, b, t, xSpace, ySpace]` defaulting to `[1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 1 / 1000, 1 / 1000]` |

### MATLAB GUI Handle Object State Contracts

```matlab
% std_panel < handle (10 - Code/04 - Geintegreerd/GUI/lib/std_panel.m)
% Properties: Parent, PopParent, Panel, TabGroup1, TabGroup2, PbPop, PbGetBack,
%             Name, numberOfTabs, sHor, sVer, butHeight, PopButPos
% Invariant: All popped tabs in TabGroup2 return to TabGroup1 on PopParent close.

% std_selector_ui < handle (10 - Code/04 - Geintegreerd/GUI/lib/std_selector_ui.m)
% Properties: Parent, MainObj (expects MainObj.DataBuffer.ChanNames), Name,
%             ChanNames (unique cellstr), UI.{TextAvailable, TextConnected,
%             ListAvailable, ListConnected, PbAdd, PbRemove}
% Invariants: No duplicates in ChanNames; ListConnected.Value >= 1 when non-empty.

% std_ui < handle (10 - Code/04 - Geintegreerd/GUI/lib/std_ui.m)
% Properties: Parent, MainObj, Name, UI.{PanPlots, Axes, Lines, cbGroupPlots}
```

### Android `ExtAudioRecorder` State Model

```java
// 10 - Code/02 - Implementatie/01 - Android/BasicPlayerRecorder/src/com/googleproject/basicplayerrecorder/ExtAudioRecorder.java
public enum State { /* Lifecycle enum including State.READY, State.RECORDING */ }
// Core fields:
//   boolean rUncompressed;          // true: AudioRecord + WAV; false: MediaRecorder
//   State state;                    // guards start() to require State.READY
//   AudioRecord audioRecorder;      // active when rUncompressed == true
//   MediaRecorder mediaRecorder;    // active when rUncompressed == false
//   byte[] buffer;                  // periodic PCM read buffer
//   int payloadSize;                // accumulated PCM payload bytes, zeroed in start()
//   RandomAccessFile randomAccessWriter; // writes RIFF header and PCM chunks
```

State invariants for `ExtAudioRecorder`:
- `start()` executes only when `state == State.READY` and transitions `state` to `State.RECORDING`.
- When `rUncompressed` is true, `payloadSize` resets to `0` on `start()` before invoking `audioRecorder.startRecording()` and priming `audioRecorder.read(buffer, 0, buffer.length)`.
- Recording sample rate is retained and queryable via `getRecFs()`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, WebSocket, or RPC service interfaces exist in this repository. All interfaces are MATLAB function and class APIs, Android Java APIs, and local build tool invocations.

### MATLAB DSP Library API (`10 - Code/04 - Geintegreerd/Beamformers/lib/`)

| Symbol and Source Path | Exact Signature | Parameters and Return Contract |
| :--- | :--- | :--- |
| `dsb` (`10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m`) | `[y, wghts] = dsb(x, xPrev, fs, s, m, c, iw)` | Current frame `x`, previous frame `xPrev`, sample rate `fs > 0`, `3 x 1` source `s`, mic positions `m`, sound speed `c`, optional weighting flag `iw` (default `0`). Returns beamformed frame `y` and weight vector `wghts`. |
| `arweights` (`10 - Code/04 - Geintegreerd/Beamformers/lib/arweights.m`) | `ar = arweights(rst)` | Vector of source-to-sensor distances `rst`. Returns shading weights `ar` giving highest weight to the closest sensor. |
| `pwest` (`10 - Code/04 - Geintegreerd/Beamformers/lib/pwest.m`) | `EP_ssu = pwest(L_b, Nmics, X_s, EP_ss, delta_s, first)` | Max bin index `L_b`, mic count `Nmics`, STFT frame `X_s`, prior sparse covariance `EP_ss`, forgetting factor `delta_s`, boolean `first`. Returns updated sparse block-diagonal covariance `EP_ssu`. |
| `rfft` (`10 - Code/04 - Geintegreerd/Beamformers/lib/rfft.m`) | `y = rfft(x, n, d)` | Real data `x`, optional FFT length `n`, optional dimension `d`. Returns `fix(1 + n / 2)` one-sided complex DFT bins. |
| `irfft` (`10 - Code/04 - Geintegreerd/Beamformers/lib/irfft.m`) | `x = irfft(y, n, d)` | Half-spectrum `y` of length `M`, optional output length `n` (default `2 * M - 2`), optional dimension `d`. Returns real inverse DFT `x`. |
| `activlev` (`10 - Code/04 - Geintegreerd/Beamformers/lib/activlev.m`) | `[lev, af, fso, vad] = activlev(sp, fs, mode)` | Speech `sp`, sample rate `fs`, mode string (`'d'`, `'n'`, `'0'`, `'4'`). Returns ITU-T P.56 active speech level `lev`, activity factor `af`, state or normalized audio `fso`, and VAD vector `vad`. |
| `activlevg` (`10 - Code/04 - Geintegreerd/Beamformers/lib/activlevg.m`) | `[lev, xx] = activlevg(sp, fs, mode)` | Speech `sp`, sample rate `fs`, mode flags (`'r'`, `'0'`, `'4'`, `'1'`, `'2'`, `'e'`, `'h'`). Returns robust active speech level `lev` and auxiliary output `xx`. |
| `maxfilt` (`10 - Code/04 - Geintegreerd/Beamformers/lib/maxfilt.m`) | `[y, k, y0] = maxfilt(x, f, n, d, x0)` | Input `x`, forgetting factor `f`, window length `n`, dimension `d`, initial state `x0`. Returns sliding max `y`, indices `k`, and continuation state `y0`. |

### MATLAB GUI Library API (`10 - Code/04 - Geintegreerd/GUI/lib/`)

| Class or Function | Constructors and Methods | Behavioral Contract |
| :--- | :--- | :--- |
| `grid2pos` (`10 - Code/04 - Geintegreerd/GUI/lib/grid2pos.m`) | `pos = grid2pos(grid1)` | Maps 0-to-12-element grid spec to normalized `[left, bottom, width, height]` vector; `grid2pos([])` spans the entire container |
| `std_panel` (`10 - Code/04 - Geintegreerd/GUI/lib/std_panel.m`) | `std_panel(varargin)`, `pbPop_Callback(obj, ~, ~)`,`pbPopBack_Callback(obj, ~, ~)`, `closeReq_Callback(obj, ~, ~)` | Wraps a panel or tab group; supports detaching into `PopParent` and returning tabs on button press or figure close |
| `std_selector_ui` (`10 - Code/04 - Geintegreerd/GUI/lib/std_selector_ui.m`) | `std_selector_ui(parent, mainObj, name)`, `graphicsCode(obj)`, `pbUpdate_Callback(obj, ~, ~)`, `pbAdd_Callback(obj, ~, ~)`, `pbRemove_Callback(obj, ~, ~)` | Renders `3 x 6` normalized grid with `Available Channels:` and `Connected Channels:` listboxes plus Add and Remove buttons |
| `std_ui` (`10 - Code/04 - Geintegreerd/GUI/lib/std_ui.m`) | `std_ui(parent, mainObj)`, `graphicsCode(obj)`, `pbUpdate_Callback(obj, ~, ~)`, `pbPlay_Callback(obj, ~, ~)` | Abstract UI panel base class providing figure fallback and update and playback callback hooks |
| `std_window`, `std_class` (`10 - Code/04 - Geintegreerd/GUI/lib/std_window.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_class.m`) | `std_window`, `std_class` | Top-level window container generator and constant-property class template (`Consts1 = consts`) |

### Android Java API (`ExtAudioRecorder`)

Defined in `10 - Code/02 - Implementatie/01 - Android/BasicPlayerRecorder/src/com/googleproject/basicplayerrecorder/ExtAudioRecorder.java`:

| Method Signature | Behavior |
| :--- | :--- |
| `public static ExtAudioRecorder getInstance(Boolean recordingCompressed, int recFS, String audio_input, String channel_config)` | Factory returning an initialized recorder configured for compressed or uncompressed recording, sample rate `recFS`, input source, and channel layout |
| `public ExtAudioRecorder(boolean uncompressed, int audioSource, int sampleRate, int channelConfig, int audioFormat)` | Direct constructor initializing `AudioRecord` (uncompressed) or `MediaRecorder` (compressed) |
| `public State getState()` / `public int getRecFs()` | Queries current `ExtAudioRecorder.State` enum value and configured sample rate (Hz) |
| `public void setOutputFile(String argPath)` | Sets destination recording path before `prepare()` |
| `public void prepare()` | Allocates buffers, opens output file (preparing RIFF header in uncompressed mode), transitions to `State.READY` |
| `public void start()` | Transitions `State.READY` to `State.RECORDING`, starting `AudioRecord` or `MediaRecorder` |
| `public void onPeriodicNotification(AudioRecord recorder)` | Periodic listener reading PCM frames into `buffer`, appending to `RandomAccessFile`, updating `payloadSize` and peak amplitude |
| `public void onMarkerReached(AudioRecord recorder)` | Position-marker listener callback for `AudioRecord` |
| `public int getMaxAmplitude()` | Returns peak recorded amplitude for level display |
| `public void reset()` / `public void release()` | Resets state for re-preparation or finalizes output headers and releases native audio resources |

### Build Tool CLI Contracts

- **Thesis Makefile (`02 - Thesis/03_Implementatie/Makefile`)**: `make all` runs `pdflatex -output-directory output thesis.tex`, `TEXMFOUTPUT=output bibtex`, and two resolving `pdflatex` passes (`.IGNORE` prevents initial BibTeX failure from halting compilation); `make clean` removes generated files in `BUILDDIR` (`output`).
- **TU Delft XeLaTeX Workflow (`02 - Thesis/02 - Beamforming/README.txt`)**: Four-step `xelatex`, `bibtex`, `xelatex`, `xelatex` pipeline for OpenType and TrueType house style, or `pdflatex` with the `nativefonts` class option.
- **Android Gradle (`10 - Code/02 - Implementatie/01 - Android/MeasurementApp/settings.gradle`)**: Includes single module `:app` built via standard Gradle Android tasks (`assembleDebug`, `assembleRelease`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Reverberant Room Acoustics Simulation

As specified in `02 - Thesis/02 - Beamforming/tex_files/Design.tex`, multi-microphone recordings are synthesized deterministically from local audio files:
1. Load each local source audio file and trim or zero-pad to the configured simulation length.
2. When microphone position error is enabled, add random coordinate perturbations to the nominal 3D microphone locations.
3. For every source-microphone pair, compute the room impulse response using the Allen-Berkley (1979) image-source method (mirroring source positions across room boundaries weighted by wall reflection coefficients) with Peterson (1986) fractional arrival-time modification so inter-microphone phase differences remain accurate. Simulated microphones are omnidirectional; disabling reverberation retains only the direct path.
4. Convolve each source signal with its room impulse responses, sum contributions across sources per microphone, and add white Gaussian noise scaled to the target SNR.

### 2. Delay-and-Sum Beamforming (`dsb`, `arweights`)

1. Validate all inputs (`x`, `xPrev`, `fs`, `s`, `m`, `c`); if `nargin == 6`, default `iw = 0`.
2. Compute Euclidean distance `rst(k) = norm(s - m(:, k))` for each microphone `k = 1..M`, converting relative distances into propagation delays in samples `d_k = rst(k) * fs / c`.
3. Compute sensor weights `wghts`: when `iw == 0`, apply uniform weights; otherwise invoke `arweights(rst)`, which finds `[mt, nmic] = min(rst)` and computes inverse-distance shading weights favoring the closest sensor.
4. Form a contiguous delay buffer from `[xPrev; x]`, apply per-microphone delay alignment across the frame, scale each aligned channel by `wghts(k)`, and sum across microphones to emit `y`.

### 3. Recursive Block-Diagonal Spatial Covariance (`pwest`)

Adaptive MVDR beamforming requires the `Nmics x Nmics` spatial cross-spectral covariance matrix at every frequency bin `0..L_b`. Rather than looping over bins, `10 - Code/04 - Geintegreerd/Beamformers/lib/pwest.m` stacks all bins into a single sparse block-diagonal outer product:

```matlab
function EP_ssu = pwest(L_b, Nmics, X_s, EP_ss, delta_s, first)
    X_s  = X_s(1 : L_b + 1, :).';               % Nmics x (L_b + 1)
    MX   = mat2cell(X_s, Nmics, ones(L_b + 1, 1));
    Xblk = sparse(blkdiag(MX{:}));              % (Nmics*(L_b+1)) x (L_b+1)
    Rinst = Xblk * Xblk';                       % block-diagonal Hermitian blocks
    if first
        EP_ssu = Rinst;
    else
        EP_ssu = EP_ss .* delta_s + Rinst .* (1 - delta_s);
    end
end
```

Each diagonal `Nmics x Nmics` block equals `x_k * x_k^H` for bin `k`, exponentially averaged with forgetting factor `delta_s` in `[0, 1]`. Upstream STFT frames use `rfft(frame, N, d)` yielding `fix(1 + N / 2)` bins (for even `N`, `(N + 2) / 2` bins with real DC and Nyquist; for odd `N`, `(N + 1) / 2` bins with real DC), and reconstructed beamformer outputs invert via `irfft(Y, N, d)` assuming conjugate symmetry.

### 4. Active Speech Level and Sliding Maximum (`activlev`, `activlevg`, `maxfilt`)

- `activlev` implements ITU-T P.56 active speech power measurement: applies a 200 Hz high-pass filter by default (`'4'` lowers cutoff to 40 Hz; `'0'` disables filtering to keep DC), tracks speech envelope and activity factor `af` plus binary `vad`, and optionally returns dB (`'d'`) or 0 dB active-level normalized speech (`'n'`).
- `activlevg` provides robust active speech level estimation using a default 200 Hz to 5.5 kHz Chebyshev Type 2 bandpass filter (`'2'`), configurable to Chebyshev Type 1 (`'1'`), elliptic (`'e'`), raw unfiltered (`'r'`), no high-pass (`'0'`), 40 Hz high-pass (`'4'`), or no low-pass (`'h'`).
- `maxfilt` computes the maximum over an exponentially decaying window with forgetting factor `f` (time constant `-1 / log(f)` samples) along dimension `d`, returning continuation state `y0` so chunked streaming `[yu, ku, x0] = maxfilt(u); yv = maxfilt(v, [], [], [], x0)` matches contiguous evaluation `maxfilt([u v])`.

### 5. Normalized Grid Layout and Pop-Out GUI State Machine (`grid2pos`, `std_panel`, `std_selector_ui`)

- `grid2pos(grid1)` left-merges `grid1` into default `[1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 1 / 1000, 1 / 1000]`, converts 1-based cell indices `(x, y)` to 0-based offsets `pos(1) - 1` and `pos(2) - 1`, subtracts outer margins (`xInit = 1 - pos(7) - pos(8)` horizontally and symmetrically vertically), and computes normalized `[left, bottom, width, height]` incorporating inter-cell gutters `xSpace` and `ySpace`.
- `std_panel` manages figure detachment and guaranteed tab recovery:

```matlab
% Single-tab mode (obj.numberOfTabs == 1) in pbPop_Callback:
if strcmp(obj.PbPop.String, '^')
    obj.PbPop.String = '~';
    obj.Parent = obj.Panel.Parent;
    obj.PopParent = figure('CloseRequestFcn', @obj.pbPop_Callback, ...
        'Name', obj.Name, 'NumberTitle', 'off', 'resize', 'on', 'Tag', 'pop figure');
    obj.Panel.Parent = obj.PopParent;
    obj.Panel.Position = grid2pos([]);
else
    obj.PbPop.String = '^'; % Re-attach obj.Panel to obj.Parent and close PopParent
end

% Multi-tab recovery in closeReq_Callback:
delete(obj.PbGetBack);
while ~isempty(obj.TabGroup2.Children)
    obj.TabGroup2.SelectedTab.Parent = obj.TabGroup1;
end
delete(obj.PopParent);
obj.TabGroup1.SelectedTab = obj.TabGroup1.Children(end);
obj.PopParent = [];
```

- `std_selector_ui` enforces deduplicated channel routing: `pbAdd_Callback` ignores selections already present in `UI.ListConnected.String`, appends unique entries to `obj.ChanNames`, and increments `UI.ListAvailable.Value` while below list length; `pbRemove_Callback` deletes the selected entry, decrements `UI.ListConnected.Value` when `> 1`, and invokes `pbUpdate_Callback` to synchronize `UI.PbAdd.Enable` and `UI.PbRemove.Enable` (`'on'` or `'off'`).

### 6. Dual-Mode Android Audio Capture (`ExtAudioRecorder`)

```java
// Start transition in ExtAudioRecorder.start()
if (state == State.READY) {
    if (rUncompressed) {
        payloadSize = 0;
        audioRecorder.startRecording();
        audioRecorder.read(buffer, 0, buffer.length);
    } else {
        mediaRecorder.start();
    }
    state = State.RECORDING;
}
```

In uncompressed mode, `AudioRecord` triggers `onPeriodicNotification` to drain PCM blocks into `buffer`, append bytes to the `RandomAccessFile`, increment `payloadSize`, and update peak sample amplitude for `getMaxAmplitude()`. Calling `release()` patches the RIFF WAV header size fields with final `payloadSize` and frees hardware resources.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Domain | Parameter or Constant | Default or Configured Value | Source |
| :--- | :--- | :--- | :--- |
| Room Simulator | Source and mic 3D positions, room size, wall reflection coefficients, SNR, mic position error, reverberation flag | Configured per experiment run | `02 - Thesis/02 - Beamforming/tex_files/Design.tex` |
| DSB Beamformer | Distance weighting flag `iw` | `0` (disabled when 6 args passed) | `10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m` |
| GUI Grid Layout | `pos` 12-vector `[x, y, xNum, yNum, xSize, ySize, l, r, b, t, xSpace, ySpace]` | `[1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 1 / 1000, 1 / 1000]` | `10 - Code/04 - Geintegreerd/GUI/lib/grid2pos.m` |
| Android App | `applicationId`, SDK versions, `minifyEnabled` | `bep_c.measurementapp`, min 15, target 22, compile 22, buildTools `21.1.2`, `minifyEnabled false` | `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/app/build.gradle` |
| Thesis Makefile | `BUILDDIR`, `TEXDIRS` | `output`; `conclusion images integration implementation references synchronization test` | `02 - Thesis/03_Implementatie/Makefile` |

### Error Handling and Boundary Conditions

- **Strict DSP Input Guards (`dsb`)**: Raises `error('x must be a real matrix')`, `error('xPrev must be a real matrix')`, and `error('fs must be positive real scalar')` when inputs are empty, complex, non-finite, or `fs <= 0`; also rejects `s` unless 2D real finite with shape `3 x 1`.
- **GUI Parent Handle Fallback (`std_panel`, `std_selector_ui`, `std_ui`)**: If constructed with zero arguments or a non-handle first argument, emits `warning('First argument needs to be a handle,new figure created.')` and instantiates a standalone resizable figure with `NumberTitle` set to `'off'`.
- **Selector Boundary Protection (`std_selector_ui`)**: Adding an already connected channel exits early (`return`) without mutating state; removing when no channels are connected emits `warning('Cannot remove channel, no channels connected.')`; index updates clamp `ListConnected.Value >= 1` and `ListAvailable.Value <= length(...)` to avoid MATLAB listbox selection crashes.
- **Pop-Out Window Teardown (`std_panel`)**: `closeReq_Callback` migrates every remaining child tab from `TabGroup2` back to `TabGroup1` before deleting `PopParent`, preventing orphaned graphics handles; `pbPopBack_Callback` automatically deletes `PopParent` once the last popped tab returns.
- **FFT Parity Edge Cases (`rfft`, `irfft`)**: Even-length `N` includes a real Nyquist bin (`M = N / 2 + 1`), while odd-length `N` omits Nyquist (`M = (N + 1) / 2`); omitting `n` in `irfft` defaults to even-length `2 * M - 2`.
- **Android Recorder Guards (`ExtAudioRecorder`)**: Calling `start()` outside `State.READY` is a guarded no-op rather than invoking native `startRecording()` in an illegal state.

### Packaging and Deployment

- MATLAB components deploy directly as source folders added to the MATLAB search path (no compiled binaries).
- Android `MeasurementApp` packages as a standard Gradle APK (`versionCode 1`, `versionName 1.0`) with release minification disabled (`minifyEnabled false`).
- LaTeX theses deploy as locally built PDF documents using TeX Live (`texlive`, `texlive-fonts-extra`, `texlive-math-extra`, `texlive-lang-dutch` or `texlive-lang-european`, `texlive-lang-english`, `texlive-latex-extra`, `texlive-xetex`) or MiKTeX 2.9 packages listed in `02 - Thesis/02 - Beamforming/README.txt`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Commands

- **MATLAB DSP and GUI**: Open MATLAB at the repository root, add the directories containing `10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m` and `10 - Code/04 - Geintegreerd/GUI/lib/std_window.m` to the search path (`addpath`), then instantiate `std_window` or call `dsb`, `pwest`, `rfft`, `irfft`, `activlev`, `activlevg`, `maxfilt`, and `arweights`.
- **Android Measurement App**: With Android SDK 22 and Build Tools `21.1.2` installed, run `gradle assembleDebug` in the folder containing `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/build.gradle`.
- **Implementation Thesis**: Run `make all` (or `make clean`) in the folder containing `02 - Thesis/03_Implementatie/Makefile`.
- **Beamforming Thesis**: Run `xelatex`, `bibtex`, `xelatex`, `xelatex` as instructed in `02 - Thesis/02 - Beamforming/README.txt`.

### Verification and Test Strategy

No automated test suite is bundled in the inspected sources; verify a clean reimplementation with targeted checks:
1. **Spectral and Metering Checks**: Assert `max(abs(irfft(rfft(x, N), N) - x)) < 1e-12` for both even and odd `N`; verify `maxfilt([u v], 0.95)` equals stateful chunked execution via `x0`; verify `activlev(s, fs, 'n')` normalizes active speech level to 0 dB.
2. **Beamformer Checks**: Verify `dsb` rejects non-finite, complex, `fs <= 0`, and non-`3 x 1` `s` inputs; validate `pwest` produces sparse Hermitian positive semi-definite blocks of size `(Nmics * (L_b + 1))` and matches exact exponential recursion; confirm `arweights` assigns maximum weight to `min(rst)`.
3. **GUI State Checks**: Confirm `grid2pos([])` returns full normalized bounds; exercise `std_panel` single-tab and multi-tab pop-out and close recovery; verify `std_selector_ui` rejects duplicates, updates `PbAdd` and `PbRemove` enable states, and handles empty-list removal gracefully.
4. **Android Capture Checks**: Instrument `ExtAudioRecorder` across `getInstance`, `setOutputFile`, `prepare`, `start`, `onPeriodicNotification`, `getMaxAmplitude`, `reset`, and `release` in both uncompressed WAV (verifying RIFF header byte counts) and compressed modes.

### Ordered Reimplementation Steps

1. **Spectral and Speech Primitives**: Implement `rfft`, `irfft`, `maxfilt`, `activlev`, and `activlevg` with full flag and chunk-state parity.
2. **Spatial Beamforming and Room Simulation**: Implement `arweights`, `dsb` (with full argument validation), sparse block-diagonal `pwest`, and the modified Allen-Berkley and Peterson room impulse response simulator.
3. **MATLAB GUI Framework**: Implement `grid2pos`, `std_class`, `std_panel`, `std_ui`, `std_selector_ui`, and `std_window` preserving handle fallback, pop-out tab migration, and deduplicated channel routing.
4. **Android Capture Module**: Reimplement `ExtAudioRecorder` with dual `AudioRecord` and `MediaRecorder` paths and package inside the Gradle `:app` configuration (`bep_c.measurementapp`).
5. **Directivity and Measurement Utilities**: Recreate directivity calculations (`10 - Code/01 - Directivities/directivity.m`, `10 - Code/01 - Directivities/function_directivities.m`) and MLS filter processing (`11 - Metingen/01_Proefmeting 23-4/verwerking/AnalyseMLSSequence.m`, `11 - Metingen/02_Meting/filter_definitief/datapoints_to_beamformer.m`, `11 - Metingen/02_Meting/filter_definitief/log_equalizer.m`, `11 - Metingen/02_Meting/filter_maken/Toeplitz_thesis.m`).
6. **Thesis Build Pipelines**: Recreate the `pdflatex` and `bibtex` Makefile workflow (`02 - Thesis/03_Implementatie/Makefile`) and TU Delft XeLaTeX document setup (`02 - Thesis/01_Directivity/tudelft-report.cls`).

### Grounded Source Provenance

- **Inspected Documentation and Design Files**: `README.md`, `02 - Thesis/02 - Beamforming/README.txt`, `02 - Thesis/02 - Beamforming/tex_files/Design.tex`.
- **Inspected Build Manifests**: `02 - Thesis/03_Implementatie/Makefile`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/app/build.gradle`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/build.gradle`, `10 - Code/02 - Implementatie/01 - Android/MeasurementApp/settings.gradle`.
- **Inspected MATLAB DSP Modules**: `10 - Code/04 - Geintegreerd/Beamformers/lib/activlev.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/activlevg.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/arweights.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/dsb.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/irfft.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/maxfilt.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/pwest.m`, `10 - Code/04 - Geintegreerd/Beamformers/lib/rfft.m`.
- **Inspected MATLAB GUI and Published HTML Modules**: `10 - Code/04 - Geintegreerd/GUI/lib/grid2pos.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_class.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_panel.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_selector_ui.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_ui.m`, `10 - Code/04 - Geintegreerd/GUI/lib/std_window.m`, `10 - Code/04 - Geintegreerd/GUI/lib/html/std_panel.html`, `10 - Code/04 - Geintegreerd/GUI/lib/html/std_selector_ui.html`, `10 - Code/04 - Geintegreerd/GUI/lib/html/std_ui.html`, `10 - Code/02 - Implementatie/04 - metingen/GUI/lib/html/std_panel.html`, `10 - Code/02 - Implementatie/04 - metingen/GUI/lib/html/std_selector_ui.html`, `10 - Code/02 - Implementatie/04 - metingen/GUI/lib/html/std_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.1/GUI/lib/html/std_panel.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.1/GUI/lib/html/std_selector_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.1/GUI/lib/html/std_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.2/GUI/lib/html/std_panel.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.2/GUI/lib/html/std_selector_ui.html`, `10 - Code/03 - Beamforming/BeamformGUI_v1.2/GUI/lib/html/std_ui.html`.
- **Inspected Java Android Module**: `10 - Code/02 - Implementatie/01 - Android/BasicPlayerRecorder/src/com/googleproject/basicplayerrecorder/ExtAudioRecorder.java`.
- **Grounded Symbols**: `activlev`, `activlevg`, `arweights`, `dsb`, `irfft`, `maxfilt`, `pwest`, `rfft`, `grid2pos`, `std_class`, `std_panel`, `std_selector_ui`, `std_ui`, `std_window`, `obj`, `UI`, `pbPop_Callback`, `pbPopBack_Callback`, `closeReq_Callback`, `pbUpdate_Callback`, `pbAdd_Callback`, `pbRemove_Callback`, `pbPlay_Callback`, `ExtAudioRecorder`, `ExtAudioRecorder.getInstance`, `ExtAudioRecorder.State`, `ExtAudioRecorder.getState`, `ExtAudioRecorder.getRecFs`, `ExtAudioRecorder.onPeriodicNotification`, `ExtAudioRecorder.onMarkerReached`, `ExtAudioRecorder.ExtAudioRecorder`, `ExtAudioRecorder.setOutputFile`, `ExtAudioRecorder.getMaxAmplitude`, `ExtAudioRecorder.prepare`, `ExtAudioRecorder.release`, `ExtAudioRecorder.reset`, `ExtAudioRecorder.start`.