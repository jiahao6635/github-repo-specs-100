# ksetigui/paper_gmd-2020-50 — Reimplementation Specification

- **Rank**: 47
- **Repository**: `ksetigui/paper_gmd-2020-50`
- **URL**: https://github.com/ksetigui/paper_gmd-2020-50
- **Commit / Snapshot**: `1c4bf2b0946bc31cfb443686c8aa1e33755d5fd2` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

This repository packages a modified **WRF-Chem version 3.5.1** coupled atmospheric meteorology and chemistry model prepared for submission to *Geoscientific Model Development* (`paper_gmd-2020-50`, documented in `README.md` under the MIT license in `LICENCE`). It couples online trace-gas photochemistry, modal and sectional aerosol microphysics, aqueous cloud chemistry, multi-sector emissions, size-resolved dry deposition, radiative aerosol optical diagnostics, and planetary boundary layer (PBL) physics within the Weather Research and Forecasting (WRF) Eulerian grid architecture.

Relative to baseline WRF-Chem 3.5.1, the inspected sources implement three distinctive scientific capabilities:
- **Black-carbon-excluded radiative-effect diagnostics**: `chem_init` schedules radiative-effect intervals (`radeffectdt`, `stepradeffect`) and initializes parallel 4-band aerosol optical arrays both with (`tauaer1`..`tauaer4`, `gaer1`..`gaer4`, `waer1`..`waer4`) and without black carbon (`tauaer1_no_bc`..`tauaer4_no_bc`, `gaer1_no_bc`..`gaer4_no_bc`, `waer1_no_bc`..`waer4_no_bc`).
- **Inverse-density biomass-burning injection**: `add_emis_burn` incorporates inverse air density `alt` alongside layer thickness `dz8w` and air density `rho_phy`.
- **Extended 8-bin SAPRC MOSAIC VBS and CAM-MAM coupling**: `sum_pm_driver` aggregates 8-bin organic aerosol species (`hoa_a01`..`hsoa_a08`), while `aerosols_driver` and `cloudchem_driver` integrate CAM-MAM cloud-borne tendency coupling (`is_CAMMGMP_used`).

**Scope and Non-Goals**: Reimplementation covers the Fortran chemistry, aerosol, KPP solver generation, emissions preprocessing, and PBL physics subsystems represented in the snapshot. External meteorological data ingestion networks, REST APIs, databases, and interactive GUIs are outside scope.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans 2,444 filtered source files (83.07 MB of program source): primarily **Fortran** (1,571 files, 81.40 MB), **C** (99 files, 1.35 MB for KPP 2.1 and WRF-Chem KPP coupler utilities), **GNU Make** (38 Makefiles), plus auxiliary PLSQL (101.6 KB) and Objective-C (10 files) assets. Fortran modules exist in dual form: preprocessor-enabled `.F` source files and preprocessed free-form `.f90` files.

| Component | Language or Tool | Role in System | Grounded Build Manifest |
| :--- | :--- | :--- | :--- |
| Chemistry static archive (`chemics`) | Fortran 90+ (`$(FC)`) | Compiles 29 KPP mechanisms, aerosol, emissions, cloud, optical, and deposition modules into `$(LIBWRFLIB)` | `WRF-CHEM/chem/Makefile` |
| Emissions converter (`convert_emiss.exe`) | Fortran 90+ (`$(FC)`) | Standalone preprocessing binary linked against `$(LIBWRFLIB)` and `$(LIB)` | `WRF-CHEM/chem/Makefile`, `WRF-CHEM/chem/convert_emiss.F` |
| KPP 2.1 compiler | C, Make | Generates sparse Fortran ODE integrators, Jacobians, and rate updaters from mechanism files | `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src/Makefile` |
| WRF-Chem KPP Coupler (`wkc`) | C (`gen_kpp.c`) | Generates mechanism interface modules, `kpp_mechanism_driver`, and patches `WRF-CHEM/chem/Makefile` | `WRF-CHEM/chem/KPP/util/wkc/Makefile`, `WRF-CHEM/chem/KPP/util/Makefile` |
| Decomposition writer | C, Make | Auxiliary KPP sparse decomposition utility | `WRF-CHEM/chem/KPP/util/write_decomp/Makefile` |
| PBL physics subsystem | Fortran 90+ (`$(FC)`) | Compiles 7 planetary boundary layer parameterizations | `WRF-CHEM/phys/Makefile` |
| Top-level build orchestrator | Shell, Make (`make -i -r`) | Invokes target builds using shared `configure.wrf`, `$(AR)`, `$(ARFLAGS)`, `$(RANLIB)` | `WRF-CHEM/compile` |
| WRF Core Framework | Fortran modules | Provides `module_configure` (`grid_config_rec_type`), `module_state_description` (`param_first_scalar`), `module_data_cam_mam_asect`, and core grid arrays | Referenced by all chemistry drivers |

## 3. Architecture, Directory Layout, and Module Structure

The system uses a **driver-dispatcher and pluggable physics** architecture built around WRF's shared 3D/4D grid state and compile-time registry macros. All `.F` source files expand preprocessor headers (`version_decl`, `dummy_new_args.inc`, `dummy_new_decl.inc`, `fixed_args_kpp_interf.inc`, `fixed_decl_kpp_interf.inc`, and NMM loop macro headers `nmm_loop_basemacros.h` and `nmm_loop_macros.h`) into paired `.f90` files prior to Fortran compilation.

| Subsystem | Source Files (`.F` and `.f90` pairs unless noted) | Primary Responsibility |
| :--- | :--- | :--- |
| Root & Build Scripts | `README.md`, `LICENCE`, `.gitignore`, `WRF-CHEM/compile` | Project documentation, MIT license, VCS ignore rules, top-level build wrapper |
| Chemistry Build Manifest | `WRF-CHEM/chem/Makefile` | Auto-generated Make manifest compiling `MODULES` (203 KPP objects + 101 chemistry modules) and 10 `OBJS` drivers into `chemics` and `convert_emiss.exe` |
| Top-Level Chem Drivers | `WRF-CHEM/chem/chem_driver.F`, `WRF-CHEM/chem/chem_driver.f90`, `WRF-CHEM/chem/chemics_init.F`, `WRF-CHEM/chem/chemics_init.f90` | Per-timestep chemistry orchestration (`chem_driver`) and grid, VPRM, termite, and optical initialization (`chem_init`) |
| Emissions & Preprocessor | `WRF-CHEM/chem/emissions_driver.F`, `WRF-CHEM/chem/emissions_driver.f90`, `WRF-CHEM/chem/module_add_emis_cptec.F`, `WRF-CHEM/chem/module_add_emis_cptec.f90`, `WRF-CHEM/chem/module_add_emiss_burn.F`, `WRF-CHEM/chem/module_add_emiss_burn.f90`, `WRF-CHEM/chem/convert_emiss.F` | Multi-sector emission dispatch (anthropogenic, biogenic, volcanic, dust, sea salt, DMS, fire plume rise), CPTEC and `!lm`-modified burn injection, offline emissions converter |
| Gas-Phase & KPP Drivers | `WRF-CHEM/chem/mechanism_driver.F`, `WRF-CHEM/chem/mechanism_driver.f90`, `WRF-CHEM/chem/kpp_mechanism_driver.F`, `WRF-CHEM/chem/kpp_mechanism_driver.f90` | Native gas-phase mechanism dispatch (`mechanism_driver`) and KPP-generated ODE integrator dispatch (`kpp_mechanism_driver`) |
| Cloud Chemistry | `WRF-CHEM/chem/cloudchem_driver.F`, `WRF-CHEM/chem/cloudchem_driver.f90` | Aqueous-phase cloud chemistry dispatch for SORGAM, MOSAIC, CMU bulk, and CAM-MAM (`is_CAMMGMP_used`) |
| Aerosol Microphysics | `WRF-CHEM/chem/aerosol_driver.F`, `WRF-CHEM/chem/aerosol_driver.f90`, `WRF-CHEM/chem/module_aerosols_sorgam.F`, `WRF-CHEM/chem/module_aerosols_sorgam.f90`, `WRF-CHEM/chem/module_aerosols_soa_vbs.F`, `WRF-CHEM/chem/module_aerosols_soa_vbs.f90` | Top-level aerosol dispatch (`aerosols_driver`), PM diagnostics (`sum_pm_driver`), and modal SORGAM plus SOA-VBS microphysics, thermodynamics, water uptake, and deposition |
| Dry Deposition & Optics | `WRF-CHEM/chem/dry_dep_driver.F`, `WRF-CHEM/chem/dry_dep_driver.f90`, `WRF-CHEM/chem/module_aer_drydep.F`, `WRF-CHEM/chem/module_aer_drydep.f90`, `WRF-CHEM/chem/module_aer_opt_out.F`, `WRF-CHEM/chem/module_aer_opt_out.f90` | Gas and aerosol dry deposition (`dry_dep_driver`), MOSAIC, SORGAM, CAM-MAM, and Zhang (2001) resistance kernels (`aer_drydep_driver`), and 4-band aerosol optical output (`aer_opt_out`) |
| KPP 2.1 & Coupler Utilities | `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src.org/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/test/Makefile`, `WRF-CHEM/chem/KPP/util/Makefile`, `WRF-CHEM/chem/KPP/util/wkc/Makefile`, `WRF-CHEM/chem/KPP/util/write_decomp/Makefile` | KPP 2.1 source, original source backup, test harness, and WRF-Chem KPP code-generation utilities |
| 29 KPP Mechanisms | 29 mechanism Makefiles under the KPP mechanisms tree (full exact paths in Section 9) | Chemical kinetic families: CBM (`cbm4`, `cbmz_bb`, `cbmz_mosaic`, `cbmz_mosaic_4bin_vbs9`, `cbmz_mosaic_8bin_vbs9`, `cbmz_sorgam`), CRI (`crimech`, `cri_mosaic_4bin_aq`, `cri_mosaic_8bin_aq`), GOCART-RACM (`gocartracm`), MOZART (`mozart`, `mozart_mosaic_4bin_vbs0`, `mozcart`), NMHC (`nmhc9`), RACM (`racm`, `racm_esrlsorg`, `racm_esrlsorg_aqchem`, `racm_mim`, `racm_soa_vbs`, `racmpm`, `racmsorg`, `racmsorg_aqchem`), RADM2 (`radm2`, `radm2sorg`), and SAPRC99 (`saprc99`, `saprc99_mosaic_4bin_vbs2`, `saprc99_mosaic_4bin_vbs9`, `saprc99_mosaic_8bin_vbs2`, `saprc99_mosaic_8bin_vbs2_aq`) |
| PBL Physics | `WRF-CHEM/phys/Makefile`, plus 7 `.F` and `.f90` pairs: `module_bl_acm`, `module_bl_boulac`, `module_bl_camuwpbl_driver`, `module_bl_fogdes`, `module_bl_gbmpbl`, `module_bl_gfs`, `module_bl_gfs2011` | Boundary-layer turbulent mixing, vertical eddy diffusivity (`exch_h`), PBL height (`pbl`, `pbl_h`), and fog gravitational deposition coupled to chemistry vertical mixing and dry deposition |

In addition to the inspected driver sources, `WRF-CHEM/chem/Makefile` compiles 101 non-KPP chemistry object modules covering photolysis (`module_phot_mad`, `module_phot_fastj`, `module_ftuv_driver`, `module_ftuv_subs`, `module_fastj_data`, `module_fastj_mie`), biogenic emissions (`module_bioemi_beis314`, `module_bioemi_megan2`, `module_bioemi_simple`), convective transport and lightning NOx (`module_ctrans_grell`, `module_ctrans_aqchem`, `module_chem_cup`, `module_lightning_nox_driver`, `module_lightning_nox_ott`, `module_lightning_nox_decaria_cup`), GOCART dust and sea salt (`module_gocart_aerosols`, `module_gocart_dust`, `module_gocart_dust_afwa`, `module_gocart_seasalt`, `module_gocart_dmsemis`, `module_gocart_drydep`, `module_gocart_settling`, `module_gocart_so2so4`), MOSAIC (`module_mosaic_driver`, `module_mosaic_therm`, `module_mosaic_coag`, `module_mosaic_newnuc`, `module_mosaic_movesect`, `module_mosaic_wetscav`, `module_mosaic_cloudchem`, `module_mosaic_drydep`, `module_mosaic_settling`, `module_mosaic_addemiss`), CAM-MAM (20 `module_cam_mam_*` objects), wet scavenging (`module_wetscav_driver`, `module_wetdep_ls`, `module_mozcart_wetscav`), upper boundary conditions (`module_upper_bc_driver`, `module_tropopause`), and plume rise (`module_plumerise1`, `module_chem_plumerise_scalar`, `module_zero_plumegen_coms`).

## 4. Entry Points and Execution Flow

There are four operational entry points:
1. **Build Entry Point**: `WRF-CHEM/compile` orchestrates KPP code generation (via `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile` and `WRF-CHEM/chem/KPP/util/wkc/Makefile`), PBL compilation (`WRF-CHEM/phys/Makefile`), and chemistry compilation (`WRF-CHEM/chem/Makefile` target `chemics`).
2. **Offline Emissions Converter**: `WRF-CHEM/chem/convert_emiss.F`, compiled via `convert_emiss` in `WRF-CHEM/chem/Makefile` into `convert_emiss.exe`, converts raw anthropogenic and biomass emission inputs into WRF-Chem binary NetCDF input format.
3. **Simulation Initialization Entry Point**: `chem_init` (`WRF-CHEM/chem/chemics_init.F` and `WRF-CHEM/chem/chemics_init.f90`), called once per WRF domain before timestepping begins. It computes step frequencies (`stepbioe`, `stepphot`, `stepchem`, `stepradeffect`, `stepfirepl`), initializes VPRM parameters via `VPRM_par_initialize`, initializes termite CH4 parameters via `termite_initialize`, and initializes standard plus `_no_bc` 4-band aerosol optical arrays.
4. **Per-Timestep Chemistry Entry Point**: `chem_driver` (`WRF-CHEM/chem/chem_driver.F` and `WRF-CHEM/chem/chem_driver.f90`), called each meteorological timestep on domain `grid` with namelist record `config_flags`.

```text
[WRF Core Init] -> chem_init
                     ├── VPRM_par_initialize(rad_vprm, lambda_vprm, alpha_vprm, resp_vprm)
                     ├── termite_initialize(biom, emch4)
                     └── init optical arrays (tauaer*, gaer*, waer*, *_no_bc) & step counters

[WRF Timestep]  -> chem_driver(grid, config_flags, moist, scalar, emis_*, ...)
                     ├── 1. emissions_driver -> add_emis_cptec | add_emis_burn | soa_vbs_addemiss | bio & fire
                     ├── 2. photolysis_driver -> ph_o31d .. ph_o2 (Madronich, Fast-J, FTUV)
                     ├── 3. mechanism_driver (native) OR kpp_mechanism_driver (29 KPP mechanisms)
                     ├── 4. cloudchem_driver -> SORGAM | MOSAIC | CMU | CAM-MAM aqueous chem
                     ├── 5. aerosols_driver -> sorgam_driver | soa_vbs_driver | MOSAIC | CAM-MAM
                     ├── 6. dry_dep_driver -> aer_drydep_driver | sorgam_depdriver | soa_vbs_depdriver
                     ├── 7. optical_driver -> aer_opt_out (plus *_no_bc radiative-effect diagnostics)
                     └── 8. sum_pm_driver -> sum_pm_sorgam | sum_pm_soa_vbs | 8-bin OA aggregation
```

## 5. Core Data Models, Schemas, and State

### Grid Decomposition and Index Invariant

Every driver and physics subroutine accepts three pairs of 3D index bounds from WRF's distributed-memory domain decomposition:
- **Domain bounds** (`ids:ide, jds:jde, kds:kde`): global horizontal and vertical grid extent.
- **Memory bounds** (`ims:ime, jms:jme, kms:kme`): per-rank allocated array extents including halo cells.
- **Tile bounds** (`its:ite, jts:jte, kts:kte`): active compute sub-domain for OpenMP and loop execution.
- **Invariant**: `ims <= its <= ite <= ime`, `jms <= jts <= jte <= jme`, `kms <= kts <= kte <= kme`. Active tracer species occupy index range `param_first_scalar` through `num_chem` (or `num_moist`), where `param_first_scalar` is imported from `module_state_description`.

### Core State Arrays and Configuration Record

| State Entity | Type and Dimensions | Description and Mutability |
| :--- | :--- | :--- |
| `config_flags` | `TYPE(grid_config_rec_type)` (`module_configure`) | Immutable runtime namelist flags (`chem_opt`, `tracer_opt`, `biomass_burn_opt`, `term_opt`, `sf_urban_physics`, `emissopt`, `dust_opt`, `vbs_nbin`, `adapt_step_flag`) |
| `chem` | `REAL(ims:ime, kms:kme, jms:jme, num_chem)` | Primary 4D prognostic mixing-ratio state for trace gases and aerosols; read and updated in-place across all 8 pipeline stages |
| `moist`, `scalar`, `tracer` | 4D `REAL` arrays on `(ims:ime, kms:kme, jms:jme, *)` | Hydrometeor mixing ratios (`num_moist`), cloud-borne microphysical scalars (CAM-MAM), and passive tracers |
| Meteorology (`t_phy`, `p_phy`, `rho_phy`, `alt`, `dz8w`, `p8w`, `t8w`, `rh`, `z`, `z_at_w`, `u_phy`, `v_phy`, `vvel`, `cldfra`, `cldfra_mp_all`) | 3D `REAL(ims:ime, kms:kme, jms:jme)` | Thermodynamic and kinematic state: temperature (K), pressure (Pa), air density (kg m^-3), inverse density `alt` (m^3 kg^-1), layer thickness `dz8w` (m), interface pressure and temperature, cloud fractions |
| Surface & PBL (`tsk`, `gsw`, `vegfra`, `pbl`, `pbl_h`, `rmol`, `ust`, `znt`, `hfx`, `exch_h`, `ivgtyp`, `isltyp`, `xland`, `u10`, `v10`, `smois`) | 2D `REAL` or `INTEGER` on `(ims:ime, jms:jme)` (plus 3D `exch_h`, `smois`) | Surface skin temperature, shortwave radiation, vegetation fraction, PBL depth, inverse Obukhov length, friction velocity, roughness length, land-use and soil categories |
| Emissions (`emis_ant`, `e_bio`, `eghg_bio`, `emis_dust`, `emis_seas`, `emis_vol`, `ebu`, `ebu_in`, `emis_aircraft`, `erod`, `dms_0`) | 2D, 3D, and 4D `REAL` arrays | Multi-sector emission fluxes and plume-rise fire properties (`mean_fct_agtf`, `mean_fct_agef`, `mean_fct_agsv`, `mean_fct_aggr`, `firesize_agtf`, `firesize_agef`, `firesize_agsv`, `firesize_aggr`, `erup_beg`, `erup_end`) |
| Aerosol Microphysics & SOA State | 3D and 4D `REAL` arrays | Modal aerosol water (`h2oai`, `h2oaj`), 3rd moments (`nu3`, `ac3`, `cor3`), condensable vapors (`asulf`, `ahno3`, `anh3`, `cvaro1`, `cvaro2`, `cvalk1`, `cvole1`, `cvapi1`, `cvapi2`, `cvlim1`, `cvlim2`), SOA tendencies (`vdrog3(ldrog)`, `vdrog3_vbs(ldrog_vbs)`, `brch_ratio`), CAM-MAM diagnostics (`dgnum`, `dgnumwet`, `wetdens_ap`, `del_h2so4_gasprod`, `dvmrdt_sv13d`, `dvmrcwdt_sv13d`) |
| PM Diagnostics | 3D `REAL` arrays | Bulk `pm2_5_dry`, `pm2_5_water`, `pm2_5_dry_ec`, `pm10`, plus 8-bin sectional organic aerosol arrays `hoa_a01`..`hoa_a08`, `bboa_a01`..`bboa_a08`, `soa_a01`..`soa_a08`, `bbsoa_a01`..`bbsoa_a08`, `hsoa_a01`..`hsoa_a08` |
| Optical Properties | 3D and 4D `REAL` arrays | 4-band (300, 400, 600, 999 nm) optical depth (`tauaer1`..`4`), asymmetry (`gaer1`..`4`), single-scattering albedo (`waer1`..`4`), black-carbon-excluded `*_no_bc` counterparts, and output `ext_coeff`, `bscat_coeff`, `asym_par` |
| Deposition & Cloud Partitioning | 3D and 4D `REAL` arrays | Deposition velocities (`ddvel`, `dvel`, `dep_vel_o3`, `vgsa`, `aer_res`), aqueous gas fractions (`gas_aqfrac`, `numgas_aqfrac`), CCN spectra (`ccn1`..`ccn6`, `nsource`), volcanic `ash_fall` |

### Embedded Parameter Schemas and Physical Constants

Static lookup tables compiled directly into Fortran `DATA` blocks define deterministic scientific constants that must be preserved verbatim during reimplementation:

1. **VPRM Biogenic CO2 Parameters (`WRF-CHEM/chem/chemics_init.f90`)**: 8 vegetation classes x 4 parameters (`rad_vprm`, `lambda_vprm`, `alpha_vprm`, `resp_vprm`) stored in `vprm_table_us`, `vprm_table_europe`, and `vprm_table_tropics`:

| Parameter | Class 1 | Class 2 | Class 3 | Class 4 | Class 5 | Class 6 | Class 7 | Class 8 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `vprm_table_us(:,1)` (`rad_vprm`) | `261.0` | `324.0` | `206.0` | `363.0` | `682.0` | `757.0` | `157.0` | `0.0` |
| `vprm_table_us(:,2)` (`lambda_vprm`) | `-0.2492` | `-0.1729` | `-0.2555` | `-0.08736` | `-0.1141` | `-0.15330` | `-0.13335` | `0.00000` |
| `vprm_table_us(:,3)` (`alpha_vprm`) | `0.3301` | `0.3258` | `0.3422` | `0.0239` | `0.0049` | `0.2680` | `0.0269` | `0.0000` |
| `vprm_table_us(:,4)` (`resp_vprm`) | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `vprm_table_europe(:,1)` (`rad_vprm`) | `270.2` | `271.4` | `236.6` | `363.0` | `682.0` | `690.3` | `229.1` | `0.0` |

2. **Termite CH4 Biomass Table (`term_em(14,3)` in `WRF-CHEM/chem/chemics_init.f90`)**:
   - Column 1 (`CH4_termite_NW`): `[11.0, 8.0, 11.26, 3.0, 0.96, 10.6, 5.2, 0.98, 8.43, 5.38, 2.25, 5.3, 2.7, 5.3]`
   - Column 2: `[5.64, 5.64, 5.64, 1.77, 2.9, 3.2, 1.77, 2.9, 3.2, 3.0, 3.0, 4.13, 4.13, 4.13]`
   - Column 3: `[6.16, 6.16, 6.16, 1.77, 7.60, 7.00, 1.77, 7.60, 7.0, 3.9, 3.9, 4.13, 4.13, 4.13]`

3. **Electrolyte Activity Coefficients (`actcof` in `WRF-CHEM/chem/module_aerosols_soa_vbs.F` and `WRF-CHEM/chem/module_aerosols_sorgam.F`)**:
   - Universal gas constant `rgas = 8.314510` J mol^-1 K^-1; cubic constants `sqrt3 = 1.732050808`, `one3rd = 0.333333333`.
   - Ion valences: cations `zp = [1.0, 1.0]` (`H+`, `NH4+`), anions `zm = [2.0, 1.0, 1.0]` (`SO4^2-`, `NO3-`, `HSO4-`).

| Ion Pair `(cat, an)` | Species | `beta0` | `beta1` | `cgama` | `v1` | `v2` |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `(1, 1)` | `2H+SO4` | `2.98E-2` | `0.0` | `4.38E-2` | `2.0` | `1.0` |
| `(1, 2)` | `HNO3` | `1.2556E-1` | `2.8778E-1` | `-5.59E-3` | `1.0` | `1.0` |
| `(1, 3)` | `H+HSO4` | `2.0651E-1` | `5.556E-1` | `0.0` | `1.0` | `1.0` |
| `(2, 1)` | `(NH4)2SO4` | `4.6465E-2` | `-0.54196` | `-1.2683E-3` | `2.0` | `1.0` |
| `(2, 2)` | `NH4NO3` | `-7.26224E-3` | `-1.168858` | `3.51217E-5` | `1.0` | `1.0` |
| `(2, 3)` | `NH4HSO4` | `4.494E-2` | `2.3594E-1` | `-2.962E-3` | `1.0` | `1.0` |

4. **Aerosol Liquid Water Polynomials (`awater` in `WRF-CHEM/chem/module_aerosols_soa_vbs.F`)**:
   - `c0 = [0.798079, -1.574367, 2.536686, -1.735297]`
   - `c1 = [0.9995178, -0.7952896, 0.99683673, -1.143874]`
   - `c15 = [1.697092, -4.045936, 5.833688, -3.463783]`
   - `c2 = [2.085067, -6.024139, 8.967967, -5.002934]`
   - `kno3 = [0.2906, 6.83665, -26.9093, 46.6983, -38.803, 11.8837]`
   - `kso4 = [2.27515, -11.147, 36.3369, -64.2134, 56.8341, -20.0953]`

5. **Zhang (2001) Surface Impaction Tables (`WRF-CHEM/chem/module_aer_drydep.F`)**: `gammax` (leading values `0.56, 0.58, 0.56, 0.56, 0.56`), `alpha` (leading values `1.0, 0.6, 1.1, 0.8, 0.8`), `rad_collector`, and `isurftype_zhang_from_usgs`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository is a compiled Fortran scientific modeling suite with no HTTP routes, network daemons, or IPC services. External contracts consist of Make build targets, the standalone emissions converter binary, Fortran subroutine ABIs, and the 7-module KPP codegen interface.

### Build and CLI Interfaces

| Command or Target | Defining File | Behavior and Artifact |
| :--- | :--- | :--- |
| Top-level compile wrapper | `WRF-CHEM/compile` | Orchestrates WRF-Chem compilation across dynamics, PBL physics, KPP utilities, and chemistry |
| `chemics` (`MODULE` + `DRIVERS`) | `WRF-CHEM/chem/Makefile` | Compiles `$(MODULES)` and `$(OBJS)` and archives them via `$(AR) $(ARFLAGS)` into `$(LIBWRFLIB)` |
| `convert_emiss` | `WRF-CHEM/chem/Makefile`, `WRF-CHEM/chem/convert_emiss.F` | Runs `$(RANLIB)` on `$(LIBWRFLIB)` and links `convert_emiss.o` via `$(FC) -o convert_emiss.exe $(LDFLAGS)` |
| `clean` | `WRF-CHEM/chem/Makefile` | Prints `'use the clean script'` and delegates cleanup to the top-level WRF clean script |
| KPP compiler & `wkc` builds | `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile`, `WRF-CHEM/chem/KPP/util/wkc/Makefile` | Builds the KPP 2.1 executable and `gen_kpp.c` coupler that synthesizes Fortran mechanism modules and updates `WRF-CHEM/chem/Makefile` |

### Core Fortran Subroutine ABI Contracts

| Subroutine | Defining Source File | Primary Inputs | Primary Outputs and Side Effects |
| :--- | :--- | :--- | :--- |
| `chem_init` | `WRF-CHEM/chem/chemics_init.f90` | `id`, `dt`, `bioemdt`, `photdt`, `chemdt`, `radeffectdt`, `plumerisefire_frq`, `config_flags`, `grid`, `alt`, `t`, `p`, `julday`, `gmt` | Initializes `chem`, `stepbioe`, `stepphot`, `stepchem`, `stepradeffect`, `stepfirepl`, `CONVFAC`, `tauaer1`..`4`, `gaer1`..`4`, `waer1`..`4`, and `*_no_bc` arrays |
| `VPRM_par_initialize` | `WRF-CHEM/chem/chemics_init.f90` | `config_flags` | `rad_vprm(8)`, `lambda_vprm(8)`, `alpha_vprm(8)`, `resp_vprm(8)` |
| `termite_initialize` | `WRF-CHEM/chem/chemics_init.f90` | `config_flags` (`term_opt`) | `biom(14)`, `emch4(14)` |
| `chem_driver` | `WRF-CHEM/chem/chem_driver.f90` | `grid`, `config_flags`, `moist`, `scalar`, `emis_*`, `ebu`, `ebu_in`, `fdda3d`, `fdda2d` | Advances `chem` one timestep; updates `ext_coef`, `bscat_coef`, `asym_par`, `conv_ct`, and PM diagnostics |
| `emissions_driver` | `WRF-CHEM/chem/emissions_driver.f90` | `id`, `ktau`, `dtstep`, `DX`, `adapt_step_flag`, `curr_secs`, `config_flags`, surface meteorology, `emis_*`, `ebu_in` | Updates `chem`, `e_bio`, `ebu`, `emis_dust`, `emis_seas` |
| `add_emis_cptec` | `WRF-CHEM/chem/module_add_emis_cptec.f90` | `id`, `dtstep`, `ktau`, `dz8w`, `rho_phy`, `emis_ant` | Increments `chem` with CPTEC anthropogenic emissions |
| `add_emis_burn` | `WRF-CHEM/chem/module_add_emiss_burn.f90` | `id`, `dtstep`, `dz8w`, `rho_phy`, `alt`, `ebu`, `chem_opt`, `tracer_opt`, `biomass_burn_opt`, `num_c` | Increments `chem` with 3D biomass-burning emissions scaled by `alt` |
| `mechanism_driver` | `WRF-CHEM/chem/mechanism_driver.f90` | `dtstepc`, `config_flags`, `t_phy`, `p_phy`, `rho_phy`, `moist`, `ph_*` (23+ rates), `backg_*` | Integrates native gas-phase kinetics in `chem`; updates `vdrog3` and radicals |
| `kpp_mechanism_driver` | `WRF-CHEM/chem/kpp_mechanism_driver.f90` | `id`, `dtstepc`, `config_flags`, `p_phy`, `t_phy`, `rho_phy`, `moist`, 28 radicals (`addt`..`tbu_o`), `ph_*` | Routes to compiled `module_kpp_<mech>_interface`; updates `chem`, `vdrog3(ldrog)`, `vdrog3_vbs(ldrog_vbs)` |
| `cloudchem_driver` | `WRF-CHEM/chem/cloudchem_driver.f90` | `dtstepc`, `config_flags`, `t_phy`, `p_phy`, `rho_phy`, `alt`, `dz8w`, `prain3d`, `f_ice_phy`, `f_rain_phy`, `cldfra`, `cldfra_mp_all`, `is_CAMMGMP_used` | Updates `chem`, `scalar`, `gas_aqfrac(numgas_aqfrac)`, `dvmrdt_sv13d`, `dvmrcwdt_sv13d` |
| `aerosols_driver` | `WRF-CHEM/chem/aerosol_driver.f90` | `dtstep`, `dtstepc`, `config_flags`, `vbs_nbin`, `rh`, `cldfra`, `vdrog3`, `vdrog3_vbs`, `brch_ratio`, `is_CAMMGMP_used` | Updates `chem`, `h2oai`, `h2oaj`, `nu3`, `ac3`, `cor3`, `dgnum`, `dgnumwet`, `wetdens_ap` |
| `sum_pm_driver` | `WRF-CHEM/chem/aerosol_driver.f90` | `config_flags`, `alt`, `chem`, `h2oaj`, `h2oai` | Outputs `pm2_5_dry`, `pm2_5_water`, `pm2_5_dry_ec`, `pm10`, and 8-bin `hoa_a01`..`hsoa_a08` |
| `dry_dep_driver` | `WRF-CHEM/chem/dry_dep_driver.f90` | `dtstep`, `config_flags`, `exch_h`, `hfx`, `ivgtyp`, `ust`, `znt`, `rmol`, `pbl`, `sf_urban_physics`, `numgas` | Updates `chem`, `dep_vel_o3`, `dvel`, `ccn1`..`ccn6`, `nsource`, `ash_fall` |
| `aer_drydep_driver` | `WRF-CHEM/chem/module_aer_drydep.f90` | `aer_mech_id`, `ust`, `aer_res`, `ivgtyp`, `vegfra`, `pbl`, `rmol`, `znt`, `chem`, `h2oai`, `h2oaj` | Populates aerosol dry deposition velocities in `ddvel` |
| `aer_opt_out` | `WRF-CHEM/chem/module_aer_opt_out.f90` | `dz8w`, `tauaer300`..`999`, `gaer300`..`999`, `waer300`..`999` | Populates `ext_coeff`, `bscat_coeff`, `asym_par` at registry wavelength indices |

### KPP 7-Module Dependency Contract

For every mechanism `<mech>` among the 29 KPP mechanisms listed in `WRF-CHEM/chem/Makefile`, `wkc` generates 7 modules adhering to an exact compilation DAG:

```text
module_kpp_<mech>_Precision.o
  └── module_kpp_<mech>_Parameters.o
        ├── module_kpp_<mech>_Update_Rconst.o
        ├── module_kpp_<mech>_Jacobian.o   (also depends on _JacobianSP.o)
        ├── module_kpp_<mech>_Integr.o     (depends on _Parameters, _Jacobian, _JacobianSP, _Update_Rconst, module_wkppc_constants)
        └── module_kpp_<mech>_interface.o  (depends on _Parameters, _Precision, _Integr, _Update_Rconst, module_wkppc_constants)
```

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Initialization and Radiative-Effect Scheduling (`chem_init`)

1. Convert configured intervals (`bioemdt`, `photdt`, `chemdt`, `radeffectdt`, `plumerisefire_frq`) into integer timestep stride counters (`stepbioe`, `stepphot`, `stepchem`, `stepradeffect`, `stepfirepl`) relative to meteorological timestep `dt`.
2. Initialize solar zenith parameters (`ttday`, `tcosz`) and density conversion factor `CONVFAC` from `t`, `p`, `alt`, `julday`, and `gmt`.
3. Call `VPRM_par_initialize` to copy the 4 parameter columns for 8 vegetation types from `vprm_table_us`, `vprm_table_europe`, or `vprm_table_tropics` into `rad_vprm`, `lambda_vprm`, `alpha_vprm`, and `resp_vprm`.
4. Call `termite_initialize`: dispatch on `config_flags%term_opt` (for `'CH4_termite_NW'`, assign `biom = term_em(1:14, 1)`) to populate 14 land-cover termite biomass and CH4 emission factors.
5. Zero and prepare both full-aerosol (`tauaer1`..`4`, `gaer1`..`4`, `waer1`..`4`) and black-carbon-excluded (`tauaer1_no_bc`..`4`, `gaer1_no_bc`..`4`, `waer1_no_bc`..`4`) 4-band optical arrays so downstream radiative-effect diagnostics isolate black-carbon forcing at cadence `stepradeffect`.

### 7.2 Multi-Sector Emissions Injection (`emissions_driver`, `add_emis_cptec`, `add_emis_burn`)

1. Determine whether current step `ktau` triggers biogenic (`stepbioe`) or fire plume-rise (`stepfirepl`) updates, respecting `adapt_step_flag` and elapsed seconds `curr_secs`.
2. For surface anthropogenic inventories (`add_emis_cptec`), convert emission flux `emis_ant` into gas or aerosol mixing ratio increments over layer `k` using `dtstep`, layer depth `dz8w`, and `rho_phy`.
3. For 3D biomass burning (`add_emis_burn`), dispatch on `chem_opt`, `tracer_opt`, and `biomass_burn_opt`, applying the `!lm`-modified scaling with inverse air density `alt` alongside `dz8w` and `dtstep` to inject `ebu` into `chem`.
4. For SOA-VBS aerosols (`soa_vbs_addemiss`), combine anthropogenic (`emis_ant`), fire (`ebu`), dust (`dust_emiss_active`, `dust_opt`, `erod`, `smois`), and sea salt (`seasalt_emiss_active`, `u10`, `v10`, `xland`) fluxes across soil and surface land-use categories (`ivgtyp`, `isltyp`).

### 7.3 Gas-Phase Kinetics and KPP Integration (`mechanism_driver`, `kpp_mechanism_driver`)

On chemistry timesteps (`dtstepc`), `chem_driver` updates photolysis rates (`ph_o31d`, `ph_o33p`, `ph_no2`, `ph_no3o2`, `ph_no3o`, `ph_hno2`, `ph_hno3`, `ph_hno4`, `ph_h2o2`, `ph_ch2or`, `ph_ch2om`, `ph_ch3cho`, `ph_ch3coch3`, `ph_ch3coc2h5`, `ph_hcocho`, `ph_ch3cocho`, `ph_hcochest`, `ph_ch3o2h`, `ph_ch3coo2h`, `ph_ch3ono2`, `ph_hcochob`, `ph_n2o5`, `ph_o2`) and dispatches to either:
- Native Fortran chemical solvers via `mechanism_driver` (also tracking `vcsulf_old`, `vcso2_old`, `vch2o2_old` and background oxidants `backg_oh`, `backg_h2o2`, `backg_no3`), or
- KPP sparse stiff ODE integrators via `kpp_mechanism_driver`, which forwards 28 intermediate peroxy and organic radicals (`addt`, `addx`, `addc`, `etep`, `oltp`, `olip`, `cslp`, `limp`, `hc5p`, `hc8p`, `tolp`, `xylp`, `apip`, `isop`, `hc3p`, `ethp`, `o3p`, `tco3`, `mo2`, `o1d`, `olnn`, `olnd`, `rpho`, `xo2`, `ketp`, `xno2`, `ol2p`, `oln`, `macp`, `hocoo`, `bzno2_o`, `bz_o`, `tbu_o`) into the active `module_kpp_<mech>_interface` module and accumulates condensable SOA precursor production in `vdrog3` and `vdrog3_vbs`.

### 7.4 Modal Aerosol Microphysics and Thermodynamics (`module_aerosols_sorgam`, `module_aerosols_soa_vbs`)

Both SORGAM and SOA-VBS advance 3 log-normal modes (Aitken `i`, accumulation `j`, coarse `c`) inside `aeroproc` using vectorized cell blocks `cblk(blksize, nspcsda)`:

```text
procedure modal_aerosol_step(chem, t_phy, p_phy, rh, dtstep, vdrog):
  for each tile cell (i, j, k) in (its..ite, jts..jte, kts..kte):
    pack chem(i, k, j, :) into cblk(1, 1..nspcsda)
    aeroproc(blksize, nspcsda, numcells, k, cblk, dtstep, blkta, blkprs, blkdens, blkrh, ...):
      1. modpar -> compute modal diameters (dgnuc, dgacc, dgcor), masses (pmassn, pmassa, pmassc),
                   densities (pdensn, pdensa, pdensc), mean free path xlm, viscosity amu, Knudsen numbers
      2. klpnuc(temp, rh, h2so4) -> binary H2SO4-H2O nucleation rates (ndot1, mdot1)
      3. coagrate -> intramodal & intermodal Brownian coagulation coefficients (urn00, ura00, brna01, c30)
      4. aerostep -> integrate nucleation, condensation (fconcn, fconca), and coagulation -> (dmdt, dndt)
      5. eql3 & eql4 -> inorganic NH4-SO4-NO3-H2O equilibrium:
           a. actcof(cat, an, gama, molnu, phimult) using Pitzer beta0, beta1, cgama, v1, v2
           b. awater(irhx, mso4, mnh4, mno3, wh2o) using polynomials c0, c1, c15, c2, kno3, kso4
           c. cubic(a2, a1, a0, nr, crutes) for analytical electrolyte partitioning roots
      6. organic SOA partitioning -> damped Newton solver via funcv (residual), fdjac (Jacobian), fmin (norm)
    unpack updated cblk back into chem(i, k, j, :), h2oai, h2oaj, nu3, ac3, cor3
  sum_pm_driver -> sum_pm_sorgam | sum_pm_soa_vbs | 8-bin OA (hoa_a01..hsoa_a08) -> pm2_5_dry, pm10
```

### 7.5 Unified Size-Resolved Aerosol Dry Deposition (`module_aer_drydep`, `dry_dep_driver`)

`aer_drydep_driver` decouples aerosol size representation from surface resistance physics using a 3-stage pipeline executed per horizontal column `(i, j)` in `(its..ite, jts..jte)`:

```text
procedure aer_drydep_column(i, j, aer_mech_id, chem, ust, aer_res, ivgtyp, ...):
  1. PREP (framework dispatch on aer_mech_id):
     - MOSAIC  -> mosaic_aer_drydep_prep  -> (nbin_add, alnsg_add, wetdgnum_add, wetdens_add, yextra_add)
     - SORGAM  -> sorgam_aer_drydep_prep  -> (nbin_add, alnsg_add, wetdgnum_add, wetdens_add, yextra_add)
     - CAM-MAM -> cam_mam_aer_drydep_prep -> (nbin_add, alnsg_add, wetdgnum_add, wetdens_add, yextra_add)
  2. KERNEL (per size bin or mode):
     - MOSAIC  -> mosaic_aer_drydepvel_1
     - SORGAM  -> sorgam_aer_drydepvel_1 or sorgam_aer_drydepvel_2
     - Zhang   -> zhang2001_aer_drydepvel_1(dg_num_in, lnsig_in, dens_part_in, airtemp_in, airdens_in,
                    ustar_in, resist_a_in, zhang_optaa, iseason_in, isurftype_in, modesurftype, iwetsurf,
                    airkinvisc, freepath, ido_mom0, ido_mom3)
                  maps USGS land use via isurftype_zhang_from_usgs; applies gammax, alpha, rad_collector
                  returns (depvel_0, depvel_3, resist_s0, resist_s3, vsettl_0, vsettl_3)
  3. LOAD (map 0th-moment number & 3rd-moment mass velocities to chem slots >= param_first_scalar):
     - mosaic_aer_drydep_load_ddvel | sorgam_aer_drydep_load_ddvel | cam_mam_aer_drydep_load_ddvel -> ddvel
```

### 7.6 Cloud Chemistry, Optical Output, and Concurrency Rules

- **Cloud Chemistry (`cloudchem_driver`)**: Operates on grid columns where liquid or ice cloud fractions (`cldfra`, `cldfra_mp_all`, `f_ice_phy`, `f_rain_phy`, `cldfrai`, `cldfral`) and precipitation (`prain3d`) are active. Updates dissolved gas partitioning (`gas_aqfrac`), aqueous sulfate production, and—when `is_CAMMGMP_used` is true—cloud-borne aerosol tendency fields (`dvmrdt_sv13d`, `dvmrcwdt_sv13d`).
- **Aerosol Optical Diagnostics (`aer_opt_out`)**: Converts layer optical depth (`tauaer300`, `tauaer400`, `tauaer600`, `tauaer999`), asymmetry (`gaer300`..`gaer999`), and single-scattering albedo (`waer300`..`waer999`) divided by layer thickness `dz8w` into 3D diagnostic slots in `ext_coeff`, `bscat_coeff`, and `asym_par` indexed by registry pointers `p_extcof3`, `p_extcof55`, `p_extcof106`, `p_extcof3_5`, `p_extcof8_12`, `p_bscof3`, `p_bscof55`, `p_bscof106`, `p_asympar3`, `p_asympar55`, and `p_asympar106`.
- **Concurrency and Thread Safety**: All solvers iterate strictly over tile slices `(its:ite, jts:jte, kts:kte)` with column-local temporaries (`cblk`, `yextra_add`, `depvel0_add`, `depvel3_add`). No global mutable caches are written during tile loops, permitting safe MPI domain decomposition and OpenMP parallelization across tiles.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters and Build Variables

| Parameter or Variable | Origin | Role and Controlling Options |
| :--- | :--- | :--- |
| `chem_opt`, `tracer_opt`, `biomass_burn_opt` | `config_flags` (`grid_config_rec_type`) | Selects active gas-aerosol chemistry mechanism, passive tracer mode, and biomass burning injection scheme (`add_emis_burn`) |
| `term_opt` | `config_flags` | Selects termite CH4 emission biome column in `termite_initialize` (e.g., `'CH4_termite_NW'`) |
| `emissopt`, `dust_opt`, `sf_urban_physics`, `vbs_nbin` | `config_flags` | Controls anthropogenic emission mapping, dust scheme, urban dry deposition physics, and VBS volatility bin count |
| `dt`, `bioemdt`, `photdt`, `chemdt`, `radeffectdt`, `plumerisefire_frq`, `adapt_step_flag` | `chem_init`, `emissions_driver` | Controls fixed or adaptive timestep intervals for chemistry, biogenic emissions, photolysis, fire plume rise, and radiative-effect calls |
| `is_CAMMGMP_used` | `aerosols_driver`, `cloudchem_driver` | Logical flag activating CAM-MAM Morrison-Gettelman microphysics cloud-borne tendency coupling |
| `FC`, `LDFLAGS`, `AR`, `ARFLAGS`, `RANLIB`, `LIBWRFLIB`, `LIB` | `configure.wrf` included by `WRF-CHEM/chem/Makefile` | Compiler, linker, archiver, and library paths for building `chemics` and `convert_emiss.exe` |
| `LN`, `MAKE`, `RM` | `WRF-CHEM/chem/Makefile` | Hardcoded Makefile utilities: `ln -sf`, `make -i -r`, and `rm -f` |

### Error Handling, Fragility Invariants, and Edge Cases

1. **Auto-Generated Makefile Fragility (`WRF-CHEM/chem/Makefile`)**: The Makefile header warns that manual edits are overwritten by `gen_kpp.c` (`Makefile_org` is the authoritative template). Furthermore, the `wkc` Makefile patcher matches the exact spacing of the `module_data_sorgam.o` line in `MODULES` and the `# DEPENDENCIES` marker line; modifying whitespace on either line breaks KPP builds.
2. **Preprocessed `.F` and `.f90` Synchronization**: Because both `.F` and preprocessed `.f90` files are tracked in-tree, editing `.F` macros (`dummy_new_args.inc`, `dummy_new_decl.inc`, `fixed_args_kpp_interf.inc`, `fixed_decl_kpp_interf.inc`, `version_decl`) without regenerating `.f90` causes signature drift.
3. **Thermodynamic and Numerical Edge Cases**:
   - `actcof` propagates error string `xmsg` tagged with `pname = 'ACTCOF'` when electrolyte ionic strength or activity bounds fail.
   - `cubic` returns the real root count `nr` and root array `crutes` to guard against complex-conjugate branches in sulfate-nitrate equilibrium.
   - `fdjac`, `fmin`, and `funcv` isolate finite-difference Jacobian conditioning during nonlinear organic partitioning.
   - `aer_drydep_driver` and `cam_mam_aer_drydep_load_ddvel` guard all tracer slot accesses against `param_first_scalar` so unallocated chemical slots are never overwritten.
   - `zhang2001_aer_drydepvel_1` handles dry vs wet canopy state (`iwetsurf`), seasonal leaf-area shifts (`iseason_in`), surface type mode (`modesurftype`), and independent toggling of 0th-moment (`ido_mom0`) and 3rd-moment (`ido_mom3`) velocity computations.
   - VPRM class 8 rows in `vprm_table_us` and `vprm_table_europe` are explicitly zeroed (`0.0`) as an inactive bare-surface sentinel.
4. **Build Resilience and Deployment**: `MAKE = make -i -r` disables implicit Make suffix rules and continues across non-fatal warnings; invoking `clean` on `WRF-CHEM/chem/Makefile` intentionally refuses direct cleanup and directs operators to the top-level WRF clean script. Deployment produces the statically linked WRF-Chem executable incorporating `$(LIBWRFLIB)` alongside `convert_emiss.exe`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

1. **Build KPP 2.1 and WRF-Chem Coupler**: Compile the KPP 2.1 parser and integrator generator via `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile` and `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src/Makefile`, followed by `WRF-CHEM/chem/KPP/util/Makefile`, `WRF-CHEM/chem/KPP/util/wkc/Makefile`, and `WRF-CHEM/chem/KPP/util/write_decomp/Makefile`.
2. **Generate Mechanism Modules**: Execute `wkc` across the 29 mechanism definitions (each governed by its respective `Makefile` under the KPP mechanisms directory) to generate the 7 Fortran modules per mechanism and regenerate `WRF-CHEM/chem/Makefile`.
3. **Compile Chemistry, PBL, and Emissions Converter**: Invoke `WRF-CHEM/compile` (after configuring `configure.wrf`), which builds `WRF-CHEM/phys/Makefile` and `WRF-CHEM/chem/Makefile` targets `chemics` (`MODULE` and `DRIVERS`) and `convert_emiss` (`convert_emiss.exe`).
4. **Test and Numerical Validation**:
   - Run the KPP 2.1 verification suite defined in `WRF-CHEM/chem/KPP/kpp/kpp-2.1/test/Makefile`.
   - Unit-test deterministic lookup and kernel functions: verify `VPRM_par_initialize` and `termite_initialize` exact table assignments (`vprm_table_us`, `vprm_table_europe`, `term_em`), `cubic` analytical root accuracy, `actcof` activity coefficients and `awater` water uptake monotonicity over RH, `zhang2001_aer_drydepvel_1` deposition velocity scaling across particle diameters `dg_num_in` and USGS land types, `aer_opt_out` optical extinction scaling by `dz8w`, and 8-bin OA summation in `sum_pm_driver`.
   - Run column mass-conservation checks across `add_emis_burn` (verifying `alt` scaling), `aeroproc` (sulfur and organic mass balance), and dual full-aerosol vs `*_no_bc` optical runs at `stepradeffect`.

### Ordered Reimplementation Roadmap

1. **Grid, Registry, and Build Foundation**: Implement WRF domain-memory-tile indexing (`ids`..`kte`), `grid_config_rec_type`, `param_first_scalar`, preprocessor macro headers, and top-level build orchestration matching `WRF-CHEM/compile`, `WRF-CHEM/chem/Makefile`, and `WRF-CHEM/phys/Makefile`.
2. **KPP 2.1 Codegen and Coupler Pipeline**: Reimplement KPP 2.1 ODE code generation and `wkc` (`gen_kpp.c`) producing the 7-module mechanism DAG (`Precision`, `Parameters`, `Update_Rconst`, `JacobianSP`, `Jacobian`, `Integr`, `interface`), `module_wkppc_constants`, and `kpp_mechanism_driver` across all 29 mechanisms.
3. **Chemistry Initialization and Parameter Tables**: Implement `chem_init`, `VPRM_par_initialize`, `termite_initialize`, step counters including `radeffectdt` and `stepradeffect`, and dual standard plus `*_no_bc` optical array initialization.
4. **Emissions Pipeline and Offline Converter**: Implement `emissions_driver`, `add_emis_cptec`, `add_emis_burn` (preserving inverse-density `alt` injection), `soa_vbs_addemiss`, and standalone `convert_emiss.exe`.
5. **Gas-Phase and Cloud Chemistry Drivers**: Implement `mechanism_driver`, `kpp_mechanism_driver`, and `cloudchem_driver` (including `is_CAMMGMP_used`, `gas_aqfrac`, and CAM-MAM cloud-borne tendencies `dvmrdt_sv13d`, `dvmrcwdt_sv13d`).
6. **Modal and Sectional Aerosol Solvers**: Implement `aerosols_driver`, `module_aerosols_sorgam`, and `module_aerosols_soa_vbs` (`aeroproc`, `aerostep`, `modpar`, `klpnuc`, `coagrate`, `eql3`, `eql4`, `actcof`, `awater`, `cubic`, `funcv`, `fdjac`, `fmin`), alongside MOSAIC, GOCART, and CAM-MAM aerosol modules plus `sum_pm_driver` (with 8-bin OA species `hoa_a01`..`hsoa_a08`).
7. **Dry Deposition and Aerosol Optics**: Implement `dry_dep_driver`, `module_aer_drydep` (all three `prep` and `load_ddvel` adapters plus `zhang2001_aer_drydepvel_1`), and `module_aer_opt_out` (`aer_opt_out`).
8. **PBL Physics Coupling and End-to-End Validation**: Implement the 7 PBL schemes (`module_bl_acm` through `module_bl_gfs2011`), wire `chem_driver`, and execute the KPP test suite plus black-carbon radiative-effect differential tests.

### Grounded Source Provenance

- **Root & Build Files**: `.gitignore`, `LICENCE`, `README.md`, `WRF-CHEM/compile`, `WRF-CHEM/chem/Makefile`, `WRF-CHEM/phys/Makefile`.
- **KPP Toolchain & Utility Makefiles**: `WRF-CHEM/chem/KPP/kpp/kpp-2.1/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/src.org/Makefile`, `WRF-CHEM/chem/KPP/kpp/kpp-2.1/test/Makefile`, `WRF-CHEM/chem/KPP/util/Makefile`, `WRF-CHEM/chem/KPP/util/wkc/Makefile`, `WRF-CHEM/chem/KPP/util/write_decomp/Makefile`.
- **29 KPP Mechanism Makefiles**: `WRF-CHEM/chem/KPP/mechanisms/cbm4/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cbmz_bb/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cbmz_mosaic/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cbmz_mosaic_4bin_vbs9/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cbmz_mosaic_8bin_vbs9/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cbmz_sorgam/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cri_mosaic_4bin_aq/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/cri_mosaic_8bin_aq/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/crimech/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/gocartracm/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/mozart/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/mozart_mosaic_4bin_vbs0/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/mozcart/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/nmhc9/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racm/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racm_esrlsorg/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racm_esrlsorg_aqchem/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racm_mim/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racm_soa_vbs/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racmpm/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racmsorg/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/racmsorg_aqchem/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/radm2/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/radm2sorg/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/saprc99/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/saprc99_mosaic_4bin_vbs2/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/saprc99_mosaic_4bin_vbs9/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/saprc99_mosaic_8bin_vbs2/Makefile`, `WRF-CHEM/chem/KPP/mechanisms/saprc99_mosaic_8bin_vbs2_aq/Makefile`.
- **Inspected Chemistry Fortran Files**: `WRF-CHEM/chem/aerosol_driver.F`, `WRF-CHEM/chem/aerosol_driver.f90`, `WRF-CHEM/chem/chem_driver.F`, `WRF-CHEM/chem/chem_driver.f90`, `WRF-CHEM/chem/chemics_init.F`, `WRF-CHEM/chem/chemics_init.f90`, `WRF-CHEM/chem/cloudchem_driver.F`, `WRF-CHEM/chem/cloudchem_driver.f90`, `WRF-CHEM/chem/convert_emiss.F`, `WRF-CHEM/chem/dry_dep_driver.F`, `WRF-CHEM/chem/dry_dep_driver.f90`, `WRF-CHEM/chem/emissions_driver.F`, `WRF-CHEM/chem/emissions_driver.f90`, `WRF-CHEM/chem/kpp_mechanism_driver.F`, `WRF-CHEM/chem/kpp_mechanism_driver.f90`, `WRF-CHEM/chem/mechanism_driver.F`, `WRF-CHEM/chem/mechanism_driver.f90`, `WRF-CHEM/chem/module_add_emis_cptec.F`, `WRF-CHEM/chem/module_add_emis_cptec.f90`, `WRF-CHEM/chem/module_add_emiss_burn.F`, `WRF-CHEM/chem/module_add_emiss_burn.f90`, `WRF-CHEM/chem/module_aer_drydep.F`, `WRF-CHEM/chem/module_aer_drydep.f90`, `WRF-CHEM/chem/module_aer_opt_out.F`, `WRF-CHEM/chem/module_aer_opt_out.f90`, `WRF-CHEM/chem/module_aerosols_soa_vbs.F`, `WRF-CHEM/chem/module_aerosols_soa_vbs.f90`, `WRF-CHEM/chem/module_aerosols_sorgam.F`, `WRF-CHEM/chem/module_aerosols_sorgam.f90`.
- **Inspected PBL Physics Fortran Files**: `WRF-CHEM/phys/module_bl_acm.F`, `WRF-CHEM/phys/module_bl_acm.f90`, `WRF-CHEM/phys/module_bl_boulac.F`, `WRF-CHEM/phys/module_bl_boulac.f90`, `WRF-CHEM/phys/module_bl_camuwpbl_driver.F`, `WRF-CHEM/phys/module_bl_camuwpbl_driver.f90`, `WRF-CHEM/phys/module_bl_fogdes.F`, `WRF-CHEM/phys/module_bl_fogdes.f90`, `WRF-CHEM/phys/module_bl_gbmpbl.F`, `WRF-CHEM/phys/module_bl_gbmpbl.f90`, `WRF-CHEM/phys/module_bl_gfs.F`, `WRF-CHEM/phys/module_bl_gfs.f90`, `WRF-CHEM/phys/module_bl_gfs2011.F`, `WRF-CHEM/phys/module_bl_gfs2011.f90`.
- **Verified Core Symbols**: `aerosols_driver`, `sum_pm_driver`, `chem_driver`, `chem_init`, `VPRM_par_initialize`, `vprm_table_us`, `vprm_table_europe`, `vprm_table_tropics`, `termite_initialize`, `term_em`, `cloudchem_driver`, `module_dry_dep_driver`, `dry_dep_driver`, `module_emissions_driver`, `emissions_driver`, `kpp_mechanism_driver`, `mechanism_driver`, `module_add_emis_cptec`, `add_emis_cptec`, `module_add_emiss_burn`, `add_emis_burn`, `module_aer_drydep`, `aer_drydep_driver`, `mosaic_aer_drydep_prep`, `mosaic_aer_drydep_load_ddvel`, `mosaic_aer_drydepvel_1`, `sorgam_aer_drydep_prep`, `sorgam_aer_drydep_load_ddvel`, `sorgam_aer_drydepvel_1`, `sorgam_aer_drydepvel_2`, `zhang2001_aer_drydepvel_1`, `gammax`, `alpha`, `rad_collector`, `isurftype_zhang_from_usgs`, `cam_mam_aer_drydep_prep`, `cam_mam_aer_drydep_load_ddvel`, `module_aer_opt_out`, `aer_opt_out`, `module_aerosols_soa_vbs`, `soa_vbs_driver`, `sum_pm_soa_vbs`, `soa_vbs_depdriver`, `soa_vbs_addemiss`, `actcof`, `zp`, `zm`, `xmsg`, `pname`, `beta0`, `v1`, `aeroproc`, `aerostep`, `awater`, `c1`, `c15`, `c2`, `c0`, `kno3`, `kso4`, `coagrate`, `cubic`, `sqrt3`, `eql3`, `eql4`, `fdjac`, `fmin`, `funcv`, `klpnuc`, `modpar`, `module_aerosols_sorgam`, `sorgam_driver`, `rgas`, `sum_pm_sorgam`, and `sorgam_depdriver`.