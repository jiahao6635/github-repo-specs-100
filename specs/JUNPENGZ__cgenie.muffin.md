# JUNPENGZ/cgenie.muffin — Reimplementation Specification

- **Rank**: 77
- **Repository**: `JUNPENGZ/cgenie.muffin`
- **URL**: https://github.com/JUNPENGZ/cgenie.muffin
- **Commit / Snapshot**: `43bc8dc025428a5141866d762129b2cfaf1345ed` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`cgenie.muffin` is a modular, MIT-licensed Earth System Model of Intermediate Complexity (EMIC) built for multi-millennial coupled simulations of climate, 3D ocean circulation, sea ice, atmospheric trace-gas chemistry, marine biogeochemistry, plankton ecology, terrestrial carbon, continental rock weathering, and deep-sea sediments.

Core capabilities include:

- **Configurable component assembly**: XML `<job>` specifications declare active Earth-system components, compile-time grid dimensions and tracer counts, precision flags, and component namelist parameters.
- **Multi-rate asynchronous coupling**: a central Fortran coupler advances a 64-bit millisecond master clock and dispatches atmospheric, oceanic, sea-ice, terrestrial, and geochemical modules at configurable integer step ratios.
- **Biogeochemical and isotopic fidelity**: coupled atmospheric chemistry (`atchem`) and ocean biogeochemistry (`biogem`) solve air-sea gas exchange, biological export, redox remineralization cascades, authigenic Fe-S precipitation, six CH4 photochemical oxidation schemes, radiocarbon generation, and tracer mass audits.
- **Restart continuity and regression validation**: NetCDF and ASCII checkpointing plus automated NetCDF comparison scripts verify restart reproducibility across spin-up and continuation runs.

Explicit non-goals: interactive plotting and grid generation are externalized to https://github.com/derpycode/muffinplot and https://github.com/derpycode/muffingen (`genie-matlab/README.txt`), retaining only legacy publication scripts in place. The system runs as a batch scientific executable with no HTTP server, RPC daemon, or relational database.

## 2. Tech Stack, Runtime, and Dependencies

The primary runtime is a statically linked Fortran binary compiled via GNU Make (`make`), combining C-preprocessed Fortran 77 (`.F`), fixed-form Fortran 77 (`.f`), and free-form Fortran 90 (`.f90`), augmented by C helper routines (`genie-main/src/c/Makefile`), POSIX Bash launchers, and Python configuration and NetCDF diffing utilities. Across the repository, detected sources span 260 Fortran files, 49 Makefiles, 13 Bash scripts, 5 Python scripts, 1 C++ file, and 140 legacy `.m` scripts.

| Layer | Technology or Artifact | Role and Grounded Location |
|---|---|---|
| Core simulation language | Fortran 77 and Fortran 90 with C preprocessor | Coupled model driver and component physics (`genie-main/genie.F`, `genie-atchem/src/fortran/atchem.f90`, `genie-biogem/src/fortran/biogem.f90`) |
| Native C helpers | C compiler via Make | Low-level runtime support (`genie-main/src/c/Makefile`) |
| Build orchestration | GNU Make | Recursive two-stage component compilation and static library archiving (`genie-main/makefile`, component `Makefile` and `makefile` targets) |
| NetCDF IO layer | External NetCDF Fortran library + internal wrappers | Diagnostic fields and restart checkpoints (`genie-lib/libnc1/makefile`, `genie-main/local_netcdf.f90`, `genie-main/write_netcdf_genie.f90`, `atchem_data_netCDF`, `gem_netcdf`) |
| Shared utility archive | Internal Fortran utilities | Common math, unit validation, and IO error checking (`genie-lib/libutil1/makefile`, `genie-main/genie_util.f90`) |
| Config and build tooling | Python | XML job parsing, ASCII-to-XML conversion, Fortran include scanning, NetCDF regression diff (`genie-main/GENIEconf.py`, `genie-main/config2xml.py`, `genie-main/finc.py`, `genie-main/nccomp.py`) |
| Job execution | POSIX Bash | Install, single-run, transport-matrix, ensemble, and test comparison wrappers (`genie-main/installmuffin.sh`, `genie-main/runmuffin.sh`, `genie-main/runmuffin.TM.sh`, `genie-main/runmuffin.ensemble.sh`) |

## 3. Architecture, Directory Layout, and Module Structure

The codebase implements a hub-and-spoke monolithic coupler architecture. Each Earth-system subsystem compiles into a standalone archive (`$(LIBNAME).$(LIB_EXT)`) using a uniform two-phase Make convention: first compiling Fortran sources into object files, then archiving them in the component library target (`all`, `clean`, `tags`, plus optional `data` targets for input acquisition). Components never call one another directly; `genie-main` mediates all initialization, stepping, flux accumulation, grid regridding, and shutdown through shared arrays in `genie-main/genie_global.f90` and thin wrapper modules.

| Subsystem | Archive or Role | Grounded Files and Responsibilities |
|---|---|---|
| Central coupler and driver | Executable coordinator | `genie-main/genie.F`, `genie-main/initialise_genie.F`, `genie-main/end_genie.f`, `genie-main/genie_control.f90`, `genie-main/genie_global.f90`, `genie-main/genie_ini_wrappers.f90`, `genie-main/genie_loop_wrappers.f90`, `genie-main/genie_end_wrappers.f90`, `genie-main/genie_util.f90`, `genie-main/extrap.f`, `genie-main/local_netcdf.f90`, `genie-main/local_output.f90`, `genie-main/write_netcdf_genie.f90`, `genie-main/makefile`, `genie-main/src/c/Makefile` |
| Shared libraries | Core IO and utilities | `genie-lib/libnc1/makefile` (NetCDF wrapper), `genie-lib/libutil1/makefile` (utility routines) |
| Atmospheric chemistry (`atchem`) | `libatchem` | `genie-atchem/Makefile`, `genie-atchem/lib/Makefile`, `genie-atchem/lib/README`, `genie-atchem/src/fortran/Makefile`; `initialise_atchem.f90`, `atchem.f90`, `atchem_box.f90`, `atchem_data.f90`, `atchem_data_netCDF.f90`, `atchem_lib.f90`, `cpl_comp_atchem.f90`, `cpl_flux_atchem.f90`, `end_atchem.f90` |
| Ocean biogeochemistry (`biogem`) | `libbiogem` | `genie-biogem/makefile`, `genie-biogem/lib/Makefile`, `genie-biogem/src/fortran/makefile`; `biogem.f90`, `biogem_box.f90`, `biogem_box_geochem.f90`, `biogem_data.f90` |
| Ocean circulation (`goldstein`, `goldlite`, `ocnlite`) | `libgoldstein`, `libgoldlite`, ocean lite | `genie-goldstein/Makefile`, `genie-goldstein/lib/Makefile`, `genie-goldstein/src/fortran/makefile`, `genie-goldstein/data/download/makefile`, `genie-goldstein/data/input/makefile`; `genie-goldlite/Makefile`, `genie-goldlite/lib/Makefile`, `genie-goldlite/src/fortran/Makefile`; `genie-ocnlite/Makefile`, `genie-ocnlite/lib/Makefile` |
| Sea ice (`goldsteinseaice`) | `libgoldsteinseaice` | `genie-goldsteinseaice/Makefile`, `genie-goldsteinseaice/lib/Makefile`, `genie-goldsteinseaice/src/fortran/makefile` |
| Atmosphere physics (`embm`, `plasim`) | `libembm`, 3D spectral GCM | `genie-embm/Makefile`, `genie-embm/lib/Makefile`, `genie-embm/src/fortran/makefile`, `genie-embm/data/download/makefile`, `genie-embm/data/input/makefile`; `genie-plasim/Makefile`, `genie-plasim/lib/Makefile` |
| Land, ecology, weathering, sediments, accelerated coupler | `libents`, `libecogem`, `libgemlite`, weathering, sediments | `genie-ents/Makefile`, `genie-ents/lib/Makefile`, `genie-ents/src/fortran/Makefile`; `genie-ecogem/Makefile`, `genie-ecogem/lib/Makefile`, `genie-ecogem/src/fortran/Makefile`; `genie-gemlite/Makefile`, `genie-gemlite/lib/Makefile`, `genie-gemlite/src/fortran/Makefile`; `genie-rokgem/Makefile`, `genie-rokgem/lib/Makefile`; `genie-sedgem/makefile`, `genie-sedgem/lib/Makefile` |
| Configs, automation, legacy notice | Experiment lifecycle | `genie-main/GENIEconf.py`, `genie-main/config2xml.py`, `genie-main/finc.py`, `genie-main/nccomp.py`, `genie-main/installmuffin.sh`, `genie-main/runmuffin.sh`, `genie-main/runmuffin.TM.sh`, `genie-main/runmuffin.ensemble.sh`, `genie-main/compare-basic.sh`, `genie-main/comparelong.sh`, `genie-main/extract-basic.sh`, `genie-main/extractvars.sh`, `genie-main/configs/*.xml` (6 test job files), `genie-matlab/README.txt` |

## 4. Entry Points and Execution Flow

Execution progresses across three layers: shell experiment orchestration, Python XML-to-namelist generation with Make compilation, and the compiled Fortran time-stepping loop.

1. **Shell entry points**: `genie-main/installmuffin.sh` bootstraps local build configuration; `genie-main/runmuffin.sh` drives single experiments; `genie-main/runmuffin.TM.sh` drives transport-matrix recovery workflows (exercising `matrix_recover_exp`); `genie-main/runmuffin.ensemble.sh` fans out parameter ensembles.
2. **Configuration and build pre-pass**: Legacy ASCII configurations convert to XML via `genie-main/config2xml.py`. `genie-main/GENIEconf.py` parses a `<job>` XML descriptor (such as `genie-main/configs/eb_go_gs_ac_bg_test.xml`), creates the experiment output directory named by `EXPID`, generates component Fortran namelists (including `data_ATCHEM` for `ini_atchem_nml`), and passes `<build>` Make arguments and preprocessor macros (`GENIENX`, `GENIENY`, `GOLDSTEINNTRACS`, `GENIEDP`, `IGCMATMOSDP`) into `genie-main/makefile`, while `genie-main/finc.py` tracks Fortran include dependencies.
3. **Simulation binary lifecycle**: `genie-main/genie.F` runs master initialization (`genie-main/initialise_genie.F` -> `genie-main/genie_ini_wrappers.f90`), enters the outer atmospheric step loop `koverall = 1..koverall_total`, triggers component wrappers in `genie-main/genie_loop_wrappers.f90` whenever `koverall` hits each component's gearing modulus, writes scheduled NetCDF diagnostics and restarts (`genie-main/write_netcdf_genie.f90`, `atchem_save_rst`, `biogem_save_restart`), and cleanly shuts down via `genie-main/end_genie.f` -> `genie-main/genie_end_wrappers.f90`.

```text
runmuffin.sh -> GENIEconf.py(job.xml) -> emit namelists + Make flags -> make(genie-main/makefile)
genie.F:
  initialise_genie() -> genie_ini_wrappers:
    init embm or plasim, goldstein, goldsteinseaice, ents, ecogem, sedgem, rokgem
    initialise_atchem(dum_c, dum_cv, dum_s, dum_sv, dum_sfxsumatm, dum_sfcatm)
    biogem_data: sub_load_goin_biogem -> sub_init_phys_ocn, sub_init_bio, sub_init_redox, sub_init_force
  genie_clock_ms = 0_8
  for koverall = 1 to koverall_total:
    advance atmosphere(genie_timestep); genie_clock_ms += round(genie_timestep * 1000)
    if mod(koverall, ksic_loop) == 0: step sea ice
    if mod(koverall, klnd_loop) == 0: step land (ents) and cpl_flux_lndatm
    if mod(koverall, kocn_loop) == 0:
      kocn += 1; step ocean (goldstein)
      if mod(kocn, conv_kocn_katchem) == 0: cpl_flux_ocnatm -> atchem_climate -> atchem -> cpl_comp_*
      if mod(kocn, conv_kocn_kbiogem) == 0: biogem_climate -> biogem_forcing -> biogem -> biogem_tracercoupling
      if mod(kocn, conv_kocn_ksedgem) == 0: step sedgem
      if restart_due: atchem_save_rst(genie_clock_ms); biogem_save_restart(genie_clock_ms)
  end_genie() -> genie_end_wrappers -> end_atchem(), close outputs
```

## 5. Core Data Models, Schemas, and State

### XML Job Configuration Schema

Every simulation job conforms to the `<job>` schema observed across `genie-main/configs/eb_go_gs_ac_bg_test.xml`, `genie-main/configs/eb_go_gs_el_test.xml`, `genie-main/configs/eb_go_gs_restartmake_test.xml`, `genie-main/configs/eb_go_gs_restartread_test.xml`, `genie-main/configs/eb_go_gs_test.xml`, and `genie-main/configs/muffintest.xml`.

```xml
<job author="config2xml.py">
  <vars>
    <var name="EXPID">genie_eb_go_gs_ac_bg</var>
    <var name="RESTARTREAD">"TRUE"</var>
  </vars>
  <config>
    <model name="goldstein"/>
    <model name="goldsteinseaice"/>
    <model name="embm"/>
    <model name="atchem"/>
    <model name="biogem"/>
  </config>
  <parameters>
    <control>
      <param name="koverall_total">2500</param>
      <paramArray name="atm_select"><param index="3">.true.</param></paramArray>
    </control>
    <model name="atchem"><param name="ctrl_continuing">.false.</param></model>
  </parameters>
  <build>
    <make-arg name="GENIEDP">TRUE</make-arg>
    <macro handle="GENIENXOPTS" status="defined">
      <identifier>GENIENX</identifier><replacement>36</replacement>
    </macro>
  </build>
  <testing><var name="TESTFILE">fields_biogem_3d.nc</var></testing>
</job>
```

`<param>` bodies support `<varref>` substitution (`OUTROOT`, `ASSUMEDGOOD_NAME`) joined with path separators to reference prior restart directories (`rstdir_name`, `filenetin`).

### Grid Coordinates and Sparse Tracer Registries

Horizontal grids have compile-time dimensions `(n_i, n_j)` bound to `GENIENX` and `GENIENY` (default `36 x 36`; PLASIM T21 uses `igrid = 2` with `par_grid_lon_offset = -2.8125`). GOLDSTEIN passes latitude metrics `dum_c, dum_cv, dum_s, dum_sv` indexed `0:n_j` (cosine and sine of cell-center and cell-edge latitudes). `sub_init_phys_atm` populates `phys_atm` deterministically:

- `phys_atm(ipa_lat, i, j)  = (180.0 / const_pi) * ASIN(goldstein_s(j))`
- `phys_atm(ipa_lon, i, j)  = (360.0 / real(n_i)) * (real(i) - 0.5) + par_grid_lon_offset`
- `phys_atm(ipa_dlat, i, j) = (180.0 / const_pi) * (ASIN(goldstein_sv(j)) - ASIN(goldstein_sv(j - 1)))`
- `phys_atm(ipa_dlon, i, j) = 360.0 / real(n_i)`
- `phys_atm(ipa_latn, i, j) = (180.0 / const_pi) * ASIN(goldstein_sv(j))`

Tracer registries use global sparse selection masks `atm_select(1:n_atm)`, `ocn_select(1:n_ocn)`, and `sed_select(1:n_sed)` compressed onto active dense lengths `n_l_atm`, `n_l_ocn`, and `n_l_sed`:

| Registry | Active Indices in Coupled Configs | Observed Seed Values and Named Slots |
|---|---|---|
| Atmosphere (`atm_select`) | `3, 4, 5, 6, 18, 19` | `atm_init(3) = 278.0E-06` (pCO2), `atm_init(4) = -6.50` (d13C), `atm_init(6) = 0.2095` (pO2); slots `ia_T` (degrees C), `ia_q`, `ia_pCO2`, `ia_pCO2_14C` |
| Ocean (`ocn_select`) | `3, 4, 5, 8, 10, 12, 15, 16, 17, 20, 45, 46` | `ocn_init(3) = 2.244E-03`, `ocn_init(4) = 0.4`, `ocn_init(8) = 2.159E-06` (PO4), `ocn_init(10) = 1.696E-04`, `ocn_init(12) = 2.363E-03` |
| Sediment (`sed_select`) | `3, 4, 5, 8, 14, 15, 16, 22, 32, 33, 34, 36` | Particulate export and remineralization vectors mapped via `dum_conv_ls_lo(1:n_l_ocn, 1:n_l_sed)` |

### In-Memory Component State and Invariants

```fortran
! Shared ATCHEM state (atchem_lib)
real :: atm(n_atm, n_i, n_j)                 ! mixing ratios, isotopes, ia_T (degC), ia_q
real :: atm_slabbiosphere(n_atm, n_i, n_j)   ! terrestrial C reservoir (mol)
real :: phys_atm(n_phys_atm, n_i, n_j)       ! lat, lon, dlat, dlon, latn geometry
! Coupler exchange buffers (genie_global and wrapper arguments)
real :: dum_sfxsumatm(n_atm, n_i, n_j)       ! time-integrated surface flux on atm grid
real :: dum_sfcatm(n_atm, n_i, n_j)          ! surface atm composition on atm grid
real :: dum_sfcatm1(n_atm, n_i_ocn, n_j_ocn) ! atm composition regridded to ocean grid
real :: dum_sfcatm_lnd(n_atm, n_i_lnd, n_j_lnd)
real :: dum_genie_atm1(n_atm, n_i_ocn, n_j_ocn), dum_genie_datm1(n_atm, n_i_ocn, n_j_ocn)
! BIOGEM structured column state (biogem_box)
type(fieldocn) :: dum_vocn, dum_vphys_ocn, dum_vbio_part, dum_vbio_remin
real :: dum_conv_ls_lo(1:n_l_ocn, 1:n_l_sed) ! sediment-to-ocean stoichiometric matrix
integer(kind=8) :: dum_genie_clock           ! master clock (ms since simulation start)
```

Key state invariants:

- `GOLDSTEINNTRACS` must equal `2 + count(ocn_select)` (temperature, salinity, plus active biogeochemical tracers; e.g., `2 + 12 = 14` in `genie-main/configs/eb_go_gs_ac_bg_test.xml`).
- `atm(ia_T, :, :)` must be initialized in degrees C before converting between atmospheric moles and partial pressures (`sub_init_tracer_atm_comp`).
- `atm_slabbiosphere(ia_pCO2, i, j)` initializes uniformly to `par_atm_slabbiosphere_C / real(n_i * n_j)` in moles (`sub_init_slabbiosphere`).
- Global ocean tracer inventories are continuously reconciled via `fun_calc_ocn_tot`, `sub_audit_update`, and `fun_audit_combinetracer`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP, WebSocket, or RPC endpoints exist. External interfaces comprise CLI scripts, Make targets, file-based namelist and data formats, and Fortran component ABI contracts.

### CLI Commands and Utility Scripts

| Script or Tool | Primary Interface Role | Key Inputs and Outputs |
|---|---|---|
| `genie-main/installmuffin.sh` | Local environment and build setup | Configures compiler and NetCDF build paths for `genie-main/makefile` |
| `genie-main/runmuffin.sh` | Standard single-experiment runner | Base XML config, user config overrides, run duration, optional restart experiment -> compiled binary + `EXPID` outputs |
| `genie-main/runmuffin.TM.sh` | Transport-matrix experiment runner | Transport-matrix configuration -> invokes `matrix_recover_exp` workflow |
| `genie-main/runmuffin.ensemble.sh` | Batch ensemble launcher | Parameter ensemble table -> parallel or sequential experiment runs |
| `genie-main/config2xml.py` | Legacy config migrator | ASCII text config -> XML `<job>` descriptor |
| `genie-main/GENIEconf.py` | XML config processor | XML `<job>` file -> component namelists (`data_ATCHEM`, etc.) and Make macro overrides |
| `genie-main/finc.py` | Build dependency generator | Fortran sources -> Make include dependency rules |
| `genie-main/nccomp.py` | NetCDF regression verifier | Candidate and reference `.nc` files (`TESTFILE`) -> numerical diff status |
| `genie-main/compare-basic.sh`, `genie-main/comparelong.sh` | Test comparison suites | Runs basic or extended regression checks over test outputs |
| `genie-main/extract-basic.sh`, `genie-main/extractvars.sh` | Output post-processing | Extracts diagnostic variables from experiment output files |

### Fortran Component ABI Contracts

| Component | Entry Subroutine Signature | Contract |
|---|---|---|
| `atchem` init | `initialise_atchem(dum_c, dum_cv, dum_s, dum_sv, dum_sfxsumatm, dum_sfcatm)` | Loads `data_ATCHEM`, initializes grid geometry, tracer state or NetCDF restart, and zeros coupler buffers |
| `atchem` climate | `atchem_climate(dum_tstar_atm, dum_surf_qstar_atm)` | Copies 2D surface air temperature into `atm(ia_T,:,:)` and humidity into `atm(ia_q,:,:)` |
| `atchem` step | `atchem(dum_dts, dum_sfxsumatm, dum_sfcatm)` | Advances chemistry by `dum_dts` (s), consumes accumulated fluxes, publishes updated `dum_sfcatm` |
| `atchem` restart & end | `atchem_save_rst(dum_genie_clock)`, `end_atchem()` | Persists NetCDF restart at `dum_genie_clock` (ms); logs clean shutdown |
| `atchem` flux couplers | `cpl_flux_ocnatm(dum_dts, dum_n_atm, dum_n_i_atm, dum_n_j_atm, dum_n_i_ocn, dum_n_j_ocn, dum_sfxatm1, dum_sfxsumatm)` and `cpl_flux_lndatm(...)` | Regrids and time-integrates ocean (`dum_sfxatm1`) and land (`dum_sfxatm_lnd`) surface fluxes into `dum_sfxsumatm` |
| `atchem` comp couplers | `cpl_comp_atmocn`, `cpl_comp_atmlnd`, `cpl_comp_EMBMatm`, `cpl_comp_EMBM`, `cpl_comp_atmgem`, `cpl_comp_gematm` | Transfers surface tracer composition between atm, ocean, land, EMBM, and GEMlite grids |
| `biogem` lifecycle | `biogem`, `biogem_tracercoupling`, `biogem_forcing`, `biogem_climate`, `biogem_climate_sol`, `diag_biogem_ecogem`, `biogem_save_restart(dum_genie_clock)`, `diag_biogem_rec_orb(dum_genie_clock, dum_sfcatm1)`, `matrix_recover_exp` | Steps ocean biogeochemistry, syncs GOLDSTEIN tracers, evaluates forcings, exchanges ECOGEM particles (`dum_egbg_sfcpart`, `dum_egbg_sfcremin`), writes diagnostics and restarts |

### File IO Formats

- **Namelist inputs**: plain-text Fortran namelist files read at startup (e.g., `data_ATCHEM` containing namelist `ini_atchem_nml` in `sub_load_goin_atchem`).
- **Forcing and bathymetry tables**: ASCII forcing schedules (`par_infile_slice_name`, `par_infile_sig_name`, `par_windspeed_file`, `par_forcing_name`) and GOLDSTEIN world topology files keyed by `world` (e.g., `igcm16`: `.k1` land-sea mask and runoff routing, `.paths` island circulation paths, `.psiles` island definitions, plus `.silo` observational temperature `tdatafile` and salinity `sdatafile`).
- **NetCDF and ASCII outputs**: component-scoped output subdirectories (`biogem`, `ents`, `goldstein`, `goldsteinseaice`, `embm`, `atchem`) write NetCDF diagnostics (`fields_biogem_3d.nc`, `ents_yearav_0000000020.nc`, `gold_spn_av_0000000020_00.nc`), NetCDF restarts (`goldstein_restart_2009_12_30.nc`, `goldsic_restart_2009_12_30.nc`, `embm_restart_2009_12_30.nc`, `goldstein_restart_2019_12_30.nc`), and optional ASCII restarts (`ascout = y`, prefix `lout = rst`, input `lin = spn.1`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Multi-Rate Geared Timestepping

All component cadences derive from the base atmospheric step `genie_timestep` (seconds) and total step count `koverall_total`:

- **EMBM-GOLDSTEIN coupled regime** (`genie-main/configs/eb_go_gs_ac_bg_test.xml`): `genie_timestep = 63115.2` s, `koverall_total = 2500`, `kocn_loop = 5`, `ksic_loop = 5`, `par_misc_t_runtime = 5` yr (500 atm steps and 100 ocean steps per year). Adding ENTS (`genie-main/configs/eb_go_gs_el_test.xml`) sets `klnd_loop = 5`.
- **PLASIM-GOLDSTEIN coupled regime** (`genie-main/configs/muffintest.xml`): `genie_timestep = 2739.375` s (45 min, 32 steps per day over a 360-day year = 11520 atm steps per yr; `koverall_total = 11520000` for 1000 yr), `kocn_loop = 16`, `ksic_loop = 16` (12-hour ocean step, `nyear = 720`), with geochemical sub-gearing `conv_kocn_katchem = 10`, `conv_kocn_kbiogem = 10`, `conv_kocn_krokgem = 10`, and `conv_kocn_ksedgem = 180`.
- Internal diagnostics trigger on component-local counters: `iwstp` (restarts), `ianav` (field averages), `itstp` (integral diagnostics), and `npstp` (stdout logs), with `ents_*` equivalents in ENTS.

### 7.2 Atmospheric Chemistry and Photochemistry (`atchem_box`)

On each ATCHEM step (`dum_dtyr` in years), `atchem` integrates accumulated ocean and land fluxes (`dum_sfxsumatm`) and evaluates box reactions in `genie-atchem/src/fortran/atchem_box.f90`:

1. **Terrestrial CO2 isotopic exchange** (`sub_calc_terrCO2exchange`): transfers equal gross fluxes `loc_Fatm = loc_Fterr = dum_dtyr * par_atm_FterrCO2exchange / real(n_i * n_j)` between atmosphere and `atm_slabbiosphere`, conserving total carbon while equilibrating isotope ratios (`loc_Ratm`, `loc_Rterr`).
2. **Wetland CH4 flux** (`sub_calc_wetlands_CH4`): zeros `dum_fatm`, then adds prescribed wetland CH4 and 13C-fractionated CH4 emissions.
3. **Cosmogenic 14C generation** (`sub_calc_generate_14C`): adds `dum_dtyr * (1.0 / real(n_i * n_j)) * par_atm_F14C` uniformly to `dum_fatm(ia_pCO2_14C)`.
4. **Selectable CH4 oxidation**: dispatches one of six photochemical decay parameterizations:
   - `sub_calc_oxidize_CH4_default`: Osborn and Wigley (1994) concentration-dependent lifetime `loc_tau`, lower-bounded at `0.5 * CH4(0)`.
   - `sub_calc_oxidize_CH4_schmidt03`: Schmidt and Shindell (2003) lifetime calibration, lower-bounded at `1.0 * CH4(0)`.
   - `sub_calc_oxidize_CH4_claire06`, `sub_calc_oxidize_CH4_claire06_fixed`, `sub_calc_oxidize_CH4_claire06H`: coupled O2-CH4 photochemical kinetics converting partial pressures via `dum_conv_atm_mol(n_i, n_j)` and propagating 13C and 14C isotopologues (`loc_r13CH4`, `loc_r14CH4` -> `loc_r13CO2`, `loc_r14CO2`).
   - `sub_calc_oxidize_CH4_goldblatt06`: bistable O2-CH4 parameterization computing `loc_phi`, `loc_psi`, and oxidation rate `loc_oxrate` from coefficients `loc_a1..loc_a5` with 13C tracking.

### 7.3 Ocean Biogeochemistry, Export, and Redox Kinetics (`biogem_box`, `biogem_box_geochem`)

Each BIOGEM step runs in deterministic column and 3D passes:

1. **Tracer sync and climate update**: `biogem_climate`, `biogem_climate_sol`, and `biogem_tracercoupling` (backed by `sub_biogem_copy_tstoocn`, `sub_biogem_copy_ocntots`, `sub_biogem_copy_ocntotsTS`) synchronize ocean temperature, salinity, and biogeochemical tracers with GOLDSTEIN.
2. **Boundary forcings**: `biogem_forcing` advances time-series signals (`sub_update_sig`) and applies restoring and flux perturbations across ocean, atmosphere, and sediments (`sub_update_force_restore_ocn`, `sub_update_force_flux_ocn`, `sub_update_force_restore_atm`, `sub_update_force_flux_atm`, `sub_update_force_flux_sed`).
3. **Air-sea gas exchange**: evaluates thermodynamic solubilities (`sub_calc_solconst`), wind speed (`fun_calc_u` from `par_windspeed_file`), gas transfer piston velocity (`sub_calc_pv`), and net ocean-atmosphere exchange (`fun_calc_ocnatm_flux`).
4. **Biological new production and export** (`sub_calc_bio`):
   - `sub_calc_bio_uptake`: Michaelis-Menten nutrient consumption driven by `par_bio_k0_PO4 = 1.8622476E-06 mol kg^-1 yr^-1` and half-saturation `par_bio_c0_PO4 = 2.2195215E-07 mol kg^-1`, scaling POC and O2 by Redfield ratios (`par_bio_red_POP_POC = 117.0`, `par_bio_red_POP_PO2 = -170.0`), splitting `par_bio_red_DOMfrac = 0.66` into DOM, and exporting CaCO3 with base `par_bio_red_POC_CaCO3 = 0.043987` modulated by saturation exponent `par_bio_red_POC_CaCO3_pP = 0.7438526`.
   - Complementary paths compute preformed tracers (`sub_calc_bio_preformed`), abiotic precipitation (`sub_calc_bio_uptake_abio`), and ECOGEM particulate handoff (`diag_biogem_ecogem`).
5. **Remineralization cascade**:
   - `sub_box_remin_redfield` evaluates electron-acceptor preference (`O2 -> NO3 -> FeOOH -> SO4 -> methanogenesis`) via Michaelis-Menten rate (`loc_kO2..loc_kmeth`) and inhibition (`loc_kiO2..loc_kiSO4`) weights to populate `dum_conv_ls_lo`.
   - `sub_box_remin_DOM` decays DOM exponentially using `par_bio_remin_DOMlifetime = 0.5 yr`.
   - `sub_box_remin_part` attenuates sinking particulate fluxes down each ocean column using two-fraction Martin or double-exponential profiles: POC (`frac2 = 5.6834821E-02`, `eL1 = 590.0558`, `eL2 = 1.0E6`) and CaCO3 (`frac2 = 0.4725959`, `eL1 = 1255.455`, `eL2 = 1.0E6`).
6. **Iron, sulfur, nitrogen, and osmium geochemistry**:
   - Iron speciation and scavenging: 4D lookup tables (`fun_box_calc_lookup_Fe_4D_Fe3`, `fun_box_calc_lookup_Fe_4D_geo`), `sub_calc_geochem_Fe`, heterogeneous reactions (`sub_box_react_FeOOH_H2S`, `sub_box_react_POMFeOOH_H2S`), particle scavenging (`fun_box_scav_Fe`, `sub_calc_scav_Fe`, `sub_box_scav_Fe`, `sub_box_scav_Os`, `sub_box_scav_H2S`), misc geochemistry (`sub_box_misc_geochem`), and sea-ice brine rejection (`sub_calc_misc_brinerejection`).
   - Aqueous redox and authigenic precipitation (`biogem_box_geochem`): nitrification and denitrification (`sub_box_oxidize_NH4toNO3`, `sub_box_oxidize_NH4toNO2`, `sub_box_oxidize_NO2`, `sub_box_reduce_NO2`), Fe2 oxidation (`sub_box_oxidize_Fe2`), Fe3 reduction by H2S with 56Fe and 34S fractionation (`sub_box_reduce_Fe`), H2S oxidation (`sub_box_oxidize_H2S`), SO4 reduction (`sub_box_reduce_SO4`), and mineral formation for FeOOH (`sub_calc_precip_FeOOH`), FeS (`sub_calc_form_FeS`), pyrite (`sub_calc_precip_FeS2`), siderite (`sub_calc_precip_FeCO3`), and greenalite (`sub_calc_precip_Fe3Si2O4`).
7. **Diagnostics and audits**: `sub_audit_update` checks global inventory conservation; `diag_biogem`, `diag_biogem_pCO2`, `diag_biogem_timesync`, `diag_biogem_timeslice`, `diag_biogem_timeseries`, and `diag_biogem_rec_orb` accumulate and flush NetCDF and ASCII diagnostics.

```text
step_coupled_geochem(dum_dts, dtyr, genie_clock_ms):
  cpl_flux_ocnatm(dum_dts, sfxatm1 -> sfxsumatm)
  atchem_climate(tstar_atm, qstar_atm)
  atchem(dum_dts, sfxsumatm, sfcatm):
    apply sfxsumatm; sub_calc_terrCO2exchange; sub_calc_wetlands_CH4; sub_calc_generate_14C
    dispatch selected sub_calc_oxidize_CH4_* scheme; update sfcatm
  cpl_comp_atmocn(sfcatm -> sfcatm1)
  biogem_forcing(t) -> sub_update_sig, sub_update_force_{restore,flux}_{ocn,atm,sed}
  for each wet ocean column (i, j) with bottom level k1:
    sub_calc_solconst(i, j); sub_calc_pv(i, j); sfxatm1 = fun_calc_ocnatm_flux(i, j, sfcatm1, dt)
    sub_calc_bio(i, j, k1, dt) -> uptake, export, preformed, abiotic
    sub_box_remin_redfield -> sub_box_remin_DOM -> sub_box_remin_part
    sub_calc_geochem_Fe; sub_calc_scav_Fe; sub_box_scav_{Os,H2S}; sub_box_react_*_H2S
    run biogem_box_geochem redox (NH4, NO2, Fe2, Fe3, H2S, SO4) and mineral precip (FeOOH, FeS, FeS2, FeCO3, Fe3Si2O4)
    sub_calc_misc_brinerejection; sub_box_misc_geochem
  biogem_tracercoupling(ts, ts1); sub_audit_update()
  diag_biogem_timesync -> diag_biogem_timeseries, diag_biogem_timeslice, diag_biogem_rec_orb
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Scope | Key Parameters | Effect and Observed Defaults |
|---|---|---|
| Build (`<build>`) | `GENIENX`, `GENIENY`, `GOLDSTEINNTRACS`, `GENIEDP`, `IGCMATMOSDP` | Compile-time array bounds (`36`, `36`, `14`) and double-precision switches (`TRUE`) |
| Control (`<control>`) | `koverall_total`, `genie_timestep`, `kocn_loop`, `ksic_loop`, `klnd_loop`, `conv_kocn_k*`, `dt_write`, `write_flag_atm`, `write_flag_sic`, `lgraphics` | Master step duration, multi-rate gearing ratios, diagnostic write cadence, graphics toggle (`.false.`) |
| Restart control | `EXPID`, `RESTARTREAD`, `OUTROOT`, `ASSUMEDGOOD_NAME`, `ctrl_continuing`, `ans`, `netin`, `netout`, `ascout`, `lin`, `lout`, `rstdir_name`, `filenetin` | Selects fresh spin-up (`ans = n`, `ctrl_continuing = .false.`) vs continuation (`ans = c`, `netin = y`, `RESTARTREAD = "TRUE"`) |
| Climate physics | `igrid`, `world`, `yearlen`, `nyear`, `temp0`, `temp1`, `diff`, `diffamp`, `diffsic`, `scf`, `rel`, `adrag`, `atchem_radfor`, `orbit_radfor`, `orogswitch`, `ents_offlineswitch` | Grid type (`igrid = 2` for T21), bathymetry label (`igcm16`), calendar (`yearlen = 360`), radiative coupling (`y`), orography (`1`), ENTS coupling (`0`) |
| Biogeochemistry | `par_bio_*`, `par_misc_t_start`, `par_misc_t_runtime`, `par_forcing_name`, `par_infile_slice_name`, `par_infile_sig_name`, `par_windspeed_file` | Biological export, remineralization lengths, run clock bounds, forcing dataset selection |

### Error Handling and Edge Cases

- **Fail-fast IO validation**: Namelist and file operations validate unit allocation and return codes via `check_unit` and `check_iostat` (`genie-main/genie_util.f90`) or explicit `IOSTAT=ios` guards. If `data_ATCHEM` cannot be opened or `ini_atchem_nml` fails to parse (`sub_load_goin_atchem`), the model prints an explicit error line and aborts immediately with Fortran `stop`.
- **Restart schema verification**: `sub_data_load_rst` validates `loc_n_l_atm` (the active tracer count stored in the NetCDF restart file) against the compiled and selected `atm_select` mask before restoring state.
- **Observational vs uniform ocean seeding**: In `genie-main/configs/muffintest.xml`, setting `temp0 < -2.0` and `temp1 < -2.0` switches GOLDSTEIN initialization from uniform hemispherical temperatures to observational `.silo` fields (`tdatafile`, `sdatafile`).
- **Photochemical calibration clamping**: CH4 lifetime curves clamp methane downward at `0.5 * CH4(0)` (`sub_calc_oxidize_CH4_default`) and `1.0 * CH4(0)` (`sub_calc_oxidize_CH4_schmidt03`) to prevent out-of-range extrapolations in low-CH4 atmospheres.
- **Calendar alignment**: `genie-main/configs/muffintest.xml` derives `genie_timestep = 2739.375` s from a 365.25-day year over 11520 steps while GOLDSTEIN configures `yearlen = 360` and `nyear = 720`; reimplementations must keep wall-clock millisecond tracking (`dum_genie_clock`) decoupled from component internal `yearlen`.
- **Legacy NetCDF restart routines**: `genie-atchem/src/fortran/atchem_data_netCDF.f90` retains `sub_data_netCDF_ncrstinit_OLD`, `sub_data_netCDF_ncrstsave_OLD`, and `sub_data_netCDF_ncrstwrite_OLD` alongside the active `sub_data_netCDF_ncrstsave`; new implementations need only support the current NetCDF restart layout unless migrating archival checkpoints.

### Deployment Model

`cgenie.muffin` deploys as a source-built scientific application on Unix workstations or HPC clusters. Optional input data bundles are fetched and prepared via `make data` in `genie-embm/Makefile` and `genie-goldstein/Makefile` (delegating to `genie-embm/data/download/makefile`, `genie-embm/data/input/makefile`, `genie-goldstein/data/download/makefile`, and `genie-goldstein/data/input/makefile`). Production and ensemble runs are dispatched through `genie-main/runmuffin.sh`, `genie-main/runmuffin.TM.sh`, and `genie-main/runmuffin.ensemble.sh`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Bootstrap build environment and optionally stage climate input datasets
bash genie-main/installmuffin.sh
make -f genie-embm/Makefile data && make -f genie-goldstein/Makefile data

# 2. Build shared libraries, component archives, and central coupler
make -f genie-lib/libnc1/makefile all && make -f genie-lib/libutil1/makefile all
make -f genie-atchem/Makefile all && make -f genie-biogem/makefile all
make -f genie-main/makefile all

# 3. Convert legacy configs (if needed), run experiments, and run NetCDF regression checks
python genie-main/config2xml.py
bash genie-main/runmuffin.sh
bash genie-main/compare-basic.sh && python genie-main/nccomp.py
```

Regression verification exercises the six XML fixtures in sequence: baseline coupled physics (`genie-main/configs/eb_go_gs_test.xml`), coupled biogeochemistry (`genie-main/configs/eb_go_gs_ac_bg_test.xml`), land-carbon coupling (`genie-main/configs/eb_go_gs_el_test.xml`), restart creation (`genie-main/configs/eb_go_gs_restartmake_test.xml`) followed by restart continuation (`genie-main/configs/eb_go_gs_restartread_test.xml`), and PLASIM T21 coupling (`genie-main/configs/muffintest.xml`), validating each job's `TESTFILE` via `genie-main/nccomp.py`, `genie-main/comparelong.sh`, `genie-main/extract-basic.sh`, and `genie-main/extractvars.sh`.

### Ordered Reimplementation Steps

1. **Config compiler and build system**: Implement the `<job>` XML parser (`GENIEconf.py` equivalent) emitting Fortran namelists, `<varref>` path expansion, and compile-time macro flags (`GENIENX`, `GENIENY`, `GOLDSTEINNTRACS`, `GENIEDP`, `IGCMATMOSDP`).
2. **Core utilities and NetCDF layer**: Build unit and IO validation (`check_unit`, `check_iostat`), 64-bit millisecond clock management, and NetCDF read and write wrappers (`libnc1`, `local_netcdf.f90`, `write_netcdf_genie.f90`).
3. **Central coupler and wrapper bus**: Implement `genie_control.f90`, `genie_global.f90`, `genie_ini_wrappers.f90`, `genie_loop_wrappers.f90`, `genie_end_wrappers.f90`, `initialise_genie.F`, `genie.F`, and `end_genie.f` with exact integer gearing (`kocn_loop`, `ksic_loop`, `klnd_loop`, `conv_kocn_k*`).
4. **Physical climate components**: Implement or bind EMBM, GOLDSTEIN, GOLDSTEIN sea ice, and optional PLASIM and ENTS archives exposing the latitude arrays (`dum_c`, `dum_cv`, `dum_s`, `dum_sv`), ocean tracers (`ts`, `ts1`), and surface climate fields.
5. **Atmospheric chemistry (`atchem`)**: Implement `atchem_lib`, `atchem_data`, `atchem_box` (all six CH4 oxidation schemes, wetland CH4, terrestrial CO2 exchange, 14C production), `atchem_data_netCDF`, and flux and composition couplers (`cpl_flux_atchem.f90`, `cpl_comp_atchem.f90`).
6. **Ocean biogeochemistry (`biogem`) and verification**: Implement `biogem_data`, `biogem_box` (gas exchange, Michaelis-Menten export, electron-acceptor remineralization, Fe-Os-H2S scavenging, forcing interpolators, inventory audits), `biogem_box_geochem` (N-Fe-S redox and mineral precipitation), `biogem.f90` diagnostics and `matrix_recover_exp`, then validate all six XML test jobs against NetCDF reference tolerances.

### Grounded Source Provenance

- **Coupler, driver, scripts, and configs (`genie-main`, `genie-lib`, `genie-matlab`)**: `genie-main/genie.F`, `genie-main/initialise_genie.F`, `genie-main/end_genie.f`, `genie-main/genie_control.f90`, `genie-main/genie_global.f90`, `genie-main/genie_ini_wrappers.f90`, `genie-main/genie_loop_wrappers.f90`, `genie-main/genie_end_wrappers.f90`, `genie-main/genie_util.f90`, `genie-main/extrap.f`, `genie-main/local_netcdf.f90`, `genie-main/local_output.f90`, `genie-main/write_netcdf_genie.f90`, `genie-main/makefile`, `genie-main/src/c/Makefile`, `genie-main/GENIEconf.py`, `genie-main/config2xml.py`, `genie-main/finc.py`, `genie-main/nccomp.py`, `genie-main/installmuffin.sh`, `genie-main/runmuffin.sh`, `genie-main/runmuffin.TM.sh`, `genie-main/runmuffin.ensemble.sh`, `genie-main/compare-basic.sh`, `genie-main/comparelong.sh`, `genie-main/extract-basic.sh`, `genie-main/extractvars.sh`, `genie-main/configs/eb_go_gs_ac_bg_test.xml`, `genie-main/configs/eb_go_gs_el_test.xml`, `genie-main/configs/eb_go_gs_restartmake_test.xml`, `genie-main/configs/eb_go_gs_restartread_test.xml`, `genie-main/configs/eb_go_gs_test.xml`, `genie-main/configs/muffintest.xml`, `genie-lib/libnc1/makefile`, `genie-lib/libutil1/makefile`, `genie-matlab/README.txt`.
- **Component build manifests**: `genie-atchem/Makefile`, `genie-atchem/lib/Makefile`, `genie-atchem/lib/README`, `genie-atchem/src/fortran/Makefile`, `genie-biogem/makefile`, `genie-biogem/lib/Makefile`, `genie-biogem/src/fortran/makefile`, `genie-ecogem/Makefile`, `genie-ecogem/lib/Makefile`, `genie-ecogem/src/fortran/Makefile`, `genie-embm/Makefile`, `genie-embm/lib/Makefile`, `genie-embm/src/fortran/makefile`, `genie-embm/data/download/makefile`, `genie-embm/data/input/makefile`, `genie-ents/Makefile`, `genie-ents/lib/Makefile`, `genie-ents/src/fortran/Makefile`, `genie-gemlite/Makefile`, `genie-gemlite/lib/Makefile`, `genie-gemlite/src/fortran/Makefile`, `genie-goldlite/Makefile`, `genie-goldlite/lib/Makefile`, `genie-goldlite/src/fortran/Makefile`, `genie-goldstein/Makefile`, `genie-goldstein/lib/Makefile`, `genie-goldstein/src/fortran/makefile`, `genie-goldstein/data/download/makefile`, `genie-goldstein/data/input/makefile`, `genie-goldsteinseaice/Makefile`, `genie-goldsteinseaice/lib/Makefile`, `genie-goldsteinseaice/src/fortran/makefile`, `genie-ocnlite/Makefile`, `genie-ocnlite/lib/Makefile`, `genie-plasim/Makefile`, `genie-plasim/lib/Makefile`, `genie-rokgem/Makefile`, `genie-rokgem/lib/Makefile`, `genie-sedgem/makefile`, `genie-sedgem/lib/Makefile`.
- **Inspected ATCHEM sources and symbols**: `genie-atchem/src/fortran/atchem.f90` (`atchem`, `atchem_climate`, `atchem_save_rst`), `genie-atchem/src/fortran/atchem_box.f90` (`atchem_box`, `sub_calc_terrCO2exchange`, `sub_calc_oxidize_CH4_default`, `sub_calc_oxidize_CH4_schmidt03`, `sub_calc_oxidize_CH4_claire06`, `sub_calc_oxidize_CH4_claire06_fixed`, `sub_calc_oxidize_CH4_claire06H`, `sub_calc_oxidize_CH4_goldblatt06`, `sub_calc_wetlands_CH4`, `sub_calc_generate_14C`), `genie-atchem/src/fortran/atchem_data.f90` (`atchem_data`, `sub_load_goin_atchem`, `sub_data_load_rst`, `sub_init_phys_atm`, `sub_init_tracer_atm_comp`, `sub_init_slabbiosphere`), `genie-atchem/src/fortran/atchem_data_netCDF.f90` (`atchem_data_netCDF`, `sub_data_netCDF_ncrstsave`, `sub_data_netCDF_ncrstinit_OLD`, `sub_data_netCDF_ncrstsave_OLD`, `sub_data_netCDF_ncrstwrite_OLD`), `genie-atchem/src/fortran/atchem_lib.f90` (`atchem_lib`), `genie-atchem/src/fortran/cpl_comp_atchem.f90` (`cpl_comp_atmgem`, `cpl_comp_gematm`, `cpl_comp_atmocn`, `cpl_comp_EMBMatm`, `cpl_comp_EMBM`, `cpl_comp_atmlnd`), `genie-atchem/src/fortran/cpl_flux_atchem.f90` (`cpl_flux_ocnatm`, `cpl_flux_lndatm`), `genie-atchem/src/fortran/initialise_atchem.f90` (`initialise_atchem`), `genie-atchem/src/fortran/end_atchem.f90` (`end_atchem`).
- **Inspected BIOGEM sources and symbols**: `genie-biogem/src/fortran/biogem.f90` (`biogem`, `biogem_tracercoupling`, `biogem_forcing`, `biogem_climate`, `biogem_climate_sol`, `diag_biogem_pCO2`, `diag_biogem_ecogem`, `biogem_save_restart`, `diag_biogem_rec_orb`, `diag_biogem`, `diag_biogem_timesync`, `diag_biogem_timeslice`, `diag_biogem_timeseries`, `matrix_recover_exp`), `genie-biogem/src/fortran/biogem_box.f90` (`biogem_box`, `sub_calc_solconst`, `fun_calc_u`, `sub_calc_pv`, `fun_calc_ocnatm_flux`, `sub_calc_bio`, `sub_calc_bio_uptake`, `sub_calc_bio_preformed`, `sub_calc_bio_uptake_abio`, `fun_box_calc_lookup_Fe_4D_Fe3`, `fun_box_calc_lookup_Fe_4D_geo`, `sub_calc_geochem_Fe`, `sub_box_remin_redfield`, `sub_box_remin_DOM`, `sub_box_remin_part`, `sub_box_react_FeOOH_H2S`, `sub_box_react_POMFeOOH_H2S`, `fun_box_scav_Fe`, `sub_calc_scav_Fe`, `sub_box_scav_Fe`, `sub_box_scav_Os`, `sub_box_scav_H2S`, `sub_update_sig`, `sub_update_force_restore_ocn`, `sub_update_force_flux_ocn`, `sub_update_force_restore_atm`, `sub_update_force_flux_atm`, `sub_update_force_flux_sed`, `sub_box_misc_geochem`, `sub_calc_misc_brinerejection`, `fun_calc_ocn_tot`, `sub_audit_update`, `fun_audit_combinetracer`, `sub_biogem_copy_ocntots`, `sub_biogem_copy_tstoocn`, `sub_biogem_copy_ocntotsTS`), `genie-biogem/src/fortran/biogem_box_geochem.f90` (`biogem_box_geochem`, `sub_box_oxidize_NH4toNO3`, `sub_box_oxidize_NH4toNO2`, `sub_box_oxidize_NO2`, `sub_box_reduce_NO2`, `sub_box_oxidize_Fe2`, `sub_box_reduce_Fe`, `sub_calc_precip_FeOOH`, `sub_calc_form_FeS`, `sub_calc_precip_FeS2`, `sub_calc_precip_FeCO3`, `sub_calc_precip_Fe3Si2O4`, `sub_box_oxidize_H2S`, `sub_box_reduce_SO4`), `genie-biogem/src/fortran/biogem_data.f90` (`biogem_data`, `sub_load_goin_biogem`, `sub_data_load_rst`, `sub_init_bio`, `sub_init_force_Fgeothermal`, `sub_init_misc2D`, `sub_init_redox`, `sub_data_update_tracerrelationships`, `sub_init_int_timeslice`, `sub_init_int_timeseries`, `sub_init_force`, `sub_init_audit`, `sub_init_diag`, `sub_init_phys_ocn`).