# SuperLuFi/SRAC-Installer — Reimplementation Specification

- **Rank**: 15
- **Repository**: `SuperLuFi/SRAC-Installer`
- **URL**: https://github.com/SuperLuFi/SRAC-Installer
- **Commit / Snapshot**: `d065d163aa9f8e05eb56fa26b352fcf81906c985` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`SuperLuFi/SRAC-Installer` is a nuclear reactor physics deployment suite developed at UIN Sunan Gunung Djati Bandung to install and operate JAEA's Standard Reactor Analysis Code (`SRAC`, versions `S2002` and `S2007`) on modern Debian and Ubuntu Linux hosts. Legacy SRAC Fortran 77 source code requires an obsolete `g77` and legacy GCC toolchain no longer distributed by modern Linux package repositories, while downgrading system GCC risks destabilizing host software.

The repository resolves this by bundling dual-architecture (32-bit and 64-bit) SRAC trees precompiled on Ubuntu 8.10 alongside legacy prerequisite packages, `g77` runtime packages, JENDL-3.2 and JENDL-3.3 nuclear data library installers, and shell-driven setup scripts supporting both online installation (`downloader`) and offline self-extracting `.run` packaging via `makeself`.

**Scope and Non-Goals**:
- **In scope**: Automated Linux dependency provisioning, version-selective `S2002` and `S2007` SRAC installation, JENDL public library preparation, Fortran 77 burnup and CITATION diffusion modules, Partitioned Data Set (PDS) administrative utilities, and `makeself` packaging helpers.
- **Explicit non-goals**: No HTTP server, network API, graphical UI, or relational database; non-Debian Linux distributions and Windows hosts are outside target support. The wrapper scripts carry an MIT license (`LICENSE`), while `README.md` notes JAEA copyright over the underlying SRAC code and libraries.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans 15,233 files (`17,616,977` code bytes, ~190.7 MB total): Fortran 77 (`16,156,322` bytes across 3,546 files), Bash and POSIX shell (`1,249,943` bytes across 342 files), GNU Make (`123,166` bytes across 36 Makefiles), and C (24 files).

| Layer | Component or Tool | Version or Constraint | Role |
| :--- | :--- | :--- | :--- |
| Baseline Build OS | Ubuntu 8.10 (32-bit and 64-bit) | Legacy GCC era | Reference build environment for precompiled SRAC artifacts |
| Target Host OS | Modern Debian and Ubuntu Linux | 32-bit x86 and 64-bit x86_64 | Deployment target without downgrading host GCC |
| Fortran Compiler | `g77` and `f77` with `-lm` | Legacy Fortran 77 ABI | Compiles SRAC solver modules, `kintab`, `admin`, and `pdsmdl` |
| Build System | GNU `make` | Standard Make rules | Builds 9 Fortran utility load modules per SRAC tree (36 total) |
| Shell Runtime | `bash` and POSIX `sh` | Root via `sudo -E` | Executes bootstrap, dependency setup, SRAC install, library scripts |
| Packaging Tool | `makeself` | Self-extracting `.run` | Bundles architecture scripts and payload trees into offline installers |
| Network Client | `curl` (`-fsSL`) | HTTPS outbound only | Fetches `downloader` from GitHub raw content |
| Offline Bundles | Preinstall and `g77` packs | Architecture-specific | `.SRACx32/Preinstall_pack_32bit/install.sh`, `.SRACx32/g77_pack_32bit/install.sh`, `.SRACx64/Preinstall_pack_64bit/install.sh`, `.SRACx64/g77_pack_64bit/install.sh` |

## 3. Architecture, Directory Layout, and Module Structure

The system uses a four-layer architecture mirrored symmetrically across a 32-bit bundle tree (`.SRACx32`) and a 64-bit bundle tree (`.SRACx64`). Each architecture tree packages both `S2002` and `S2007` SRAC distributions plus both `SRACLIB-JDL32` (JENDL-3.2) and `SRACLIB-JDL33` (JENDL-3.3) cross-section library kits.

| Subsystem | Representative Grounded Paths | Responsibility |
| :--- | :--- | :--- |
| Root Bootstrap & Packaging | `downloader`, `install32.sh`, `install64.sh`, `dotRun.sh`, `commit-and-push.sh`, `README.md`, `LICENSE` | Remote entry point, `makeself` `.run` installer creation, maintainer git push automation, licensing |
| Per-Arch Installer Core | `.SRACx32/Persiapan.sh`, `.SRACx32/InstallerSRAC.sh`, `.SRACx32/SourceCodetxt`, `.SRACx32/.lock`, `.SRACx64/Persiapan.sh`, `.SRACx64/InstallerSRAC.sh`, `.SRACx64/SourceCodetxt`, `.SRACx64/.lock` | Dependency preparation, interactive versioned SRAC setup, consolidated installer source with packaging notes, execution lock sentinel |
| Offline Runtime Packs | `.SRACx32/Preinstall_pack_32bit/install.sh`, `.SRACx32/g77_pack_32bit/install.sh`, `.SRACx64/Preinstall_pack_64bit/install.sh`, `.SRACx64/g77_pack_64bit/install.sh` | Installs architecture-matched system prerequisites and legacy `g77` runtime packages offline |
| JENDL Library Tooling | `.SRACx32/SRACLIB-JDL32/tool/Concat.sh`, `.SRACx32/SRACLIB-JDL32/tool/LibInst.sh`, `.SRACx32/SRACLIB-JDL32/tool/LibRset.sh`, `.SRACx32/SRACLIB-JDL32/tool/Permit.sh`, `.SRACx32/SRACLIB-JDL32/tool/SracDir.sh`, `.SRACx32/SRACLIB-JDL32/tool/Help.sh` (mirrored in JDL33 and `.SRACx64`) | Concatenates split archives, rewrites SRAC paths, builds binary public cross-section PDS libraries, sets permissions, resets library state, invoked via the `PunchMe` driver |
| Prebuilt Library Logs | `.SRACx32/SRACLIB-JDL32/tmp/LibInst.outlist`, `.SRACx32/SRACLIB-JDL33/tmp/plibmk.pfastj33.2020.12.06.18.53.25`, `.SRACx32/SRACLIB-JDL33/tmp/plibmk.pmcrsj33.2020.12.06.18.53.25`, `.SRACx32/SRACLIB-JDL33/tmp/plibmk.pthmlj33.2020.12.06.18.53.25` (mirrored in `.SRACx64`) | Audit logs of precompiled public fast (`pfast`), MCROSS resonance (`pmcrs`), and thermal (`pthml`) library builds |
| SRAC Burnup Engine | `.SRACx32/S2002/SRAC/src/burn/burnup.f` through `.SRACx32/S2002/SRAC/src/burn/memove.f`; S2007 adds `.SRACx32/S2007/SRAC/src/burn/burnp2.f` and `.SRACx64/S2007/SRAC/src/burn/burnp2.f` | Multi-group cross-section condensation, flux normalization, linear decay-chain construction, Bateman depletion integration, restart persistence, and burnup reporting |
| SRAC CITATION Diffusion | `.SRACx32/S2002/SRAC/src/cit/cit1.f`, `.SRACx32/S2002/SRAC/src/cit/cit2.f`, `.SRACx32/S2002/SRAC/src/cit/cittos.f`, `.SRACx32/S2002/SRAC/src/cit/abpr.f` through `.SRACx32/S2002/SRAC/src/cit/chan.f` | Finite-difference diffusion coupling, macroscopic cross-section assembly, buckling adjustment, reaction rates, and neutron balance |
| SRAC Tools & PDS Utilities | `.SRACx32/S2002/SRAC/tool/kintab/Makefile`, `.SRACx32/S2002/SRAC/util/admin/liblist/src/Makefile`, `.SRACx32/S2002/SRAC/util/admin/pubxsec/src/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/AnisnXS/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/BnupEdit/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/FluxEdit/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/FluxPlot/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/MacroEdit/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/MicroEdit/Makefile` (replicated across S2007 and `.SRACx64`) | Compiles Bickley function table generator, PDS library inspector, public cross-section plotter, and 6 `pdsmdl` PDS post-processors |

## 4. Entry Points and Execution Flow

The repository supports three distinct execution lifecycles: online end-user installation, offline self-extracting installer packaging, and Fortran utility compilation plus reactor physics solver execution.

1. **Online End-User Installation**: Invoked via `curl -fsSL https://raw.githubusercontent.com/SuperLuFi/SRAC-Installer/main/downloader | sudo -E bash -`. The `downloader` script detects host architecture (32-bit versus 64-bit), acquires the matching installer payload, delegates prerequisite and legacy `g77` setup to `.SRACx32/Persiapan.sh` or `.SRACx64/Persiapan.sh` (which drive `Preinstall_pack` and `g77_pack` `install.sh` scripts), and executes `.SRACx32/InstallerSRAC.sh` or `.SRACx64/InstallerSRAC.sh` to install `S2002`, `S2007`, and JENDL libraries (`LibInst.sh`, `SracDir.sh`, `Permit.sh`).
2. **Offline `.run` Packaging Flow**: Maintainers place `install32.sh` or `install64.sh` alongside the corresponding `.SRACx32` or `.SRACx64` payload in an empty staging directory and execute `dotRun.sh` (or the `makeself` command documented in `.SRACx32/SourceCodetxt` and `.SRACx64/SourceCodetxt`) to emit a self-extracting `.run` bundle.
3. **Fortran Build and Computational Runtime Flow**: Each of the 9 Makefiles per SRAC tree compiles standalone load modules (invoked directly via `make` or orchestrated by the `PunchMe` driver with `SRAC_CODE`). Inside the SRAC runtime, burnup executes through `BURNUP` and CITATION diffusion executes through `CIT1`, `CIT2`, and `CITTOS`.

```text
[Installer Pipeline]
downloader -> (arch detect) -> Persiapan.sh (Preinstall_pack + g77_pack)
  -> InstallerSRAC.sh (select S2002 or S2007)
  -> SRACLIB-JDL32 or JDL33: Concat.sh -> SracDir.sh -> LibInst.sh -> Permit.sh

[Burnup Runtime Flow]
BURNUP -> BURNIN -> BURNIP -> (step loop):
  BURNEG -> BURNXS -> BURNRM -> BURNTM -> BURNCT
    -> LNCHAI -> [BURNCF (const flux) | BURNCL (const power)]
    -> FNCALC -> FNBATE -> BURNED -> [BURNPR, BURNS0, BURNSM]
    -> BURNXT (persist via BURNRW, restart via BURNRS and BURNVD)

[CITATION Diffusion Runtime Flow]
CIT1 (SRAC ingest) -> CIT2 (driver):
  BEGN -> BNSB -> BIGS -> BKLE -> BEER -> CALR -> ABPR -> CITTOS (SRAC map)
```

## 5. Core Data Models, Schemas, and State

Because the repository contains no database server, state is managed across four file-backed and Fortran memory domains: installer sentinels, shared Fortran `COMMON` blocks, nuclide depletion tensors, and Partitioned Data Set (PDS) binary archives.

### 5.1 Installer and Library Build State
- **Lock Sentinels**: `.SRACx32/.lock` and `.SRACx64/.lock` guard installer execution state per architecture.
- **Consolidated Installer Source**: `.SRACx32/SourceCodetxt` and `.SRACx64/SourceCodetxt` store unified installer logic and `makeself` build metadata.
- **Library Compilation Traces**: Timestamped `plibmk` logs and `LibInst.outlist` files record generation of three public binary PDS cross-section families: fast (`pfastj32`, `pfastj33`), ultra-fine MCROSS resonance (`pmcrsj32`, `pmcrsj33`), and thermal (`pthmlj33`).

### 5.2 Shared Fortran `COMMON` Blocks and Compile-Time Includes

| Common Block or Include | Defining Modules | Key State Fields and Invariants |
| :--- | :--- | :--- |
| `MAINC` | `BURNIN`, `BURNIP`, `BURNRS`, `BURNVD`, `BURNUP`, `CITTOS` | Control options `IOPT(20)` or `IOPT(36)`; PDS handles `JNFSTL`, `FNFSTL`, `JNTHEL`, `FNTHEL`, `JNEFST`, `FNEFST`, `JNETHE`, `FNETHE`, `JNMACR`, `FNMACR`, `JNMCRS`, `FNMCRS`, `JNEMIC`, `FNEMIC`, `JNFLUX`, `FNFLUX`; group counts `NEFL`, `NETL`, `NEF`, `NET`, `NERF`, `NERT`, `NMAT`, `BSQ`; units `NIN1`, `NIN2`, `NOUT1`, `NOUT2`; step flags `ISTP`, `ITYPE`, `IMCEF`. `CITTOS` aliases `III(1000)` with `EQUIVALENCE (III(65), NOUT2)`. |
| `BURNDB` and `KKSTORE` | `BURNRW` (`BURNDINC`) | Directory arrays `MEMDIR(MAXDIR)` (`CHARACTER*8`), offsets `IST(MAXDIR)`, lengths `LENG(MAXDIR)`, cursor `LAST`, work unit `IOWRK`, counter `IOCNT`, restart flag `MREST`, backed by flat `STORE(MAXDIM)` pool. |
| `ALSUB` | `BEER`, `BEGN`, `BIGS`, `BKLE`, `BNSB`, `CALR`, `CIT2` | Mesh extents `IMAX`, `JMAX`, `KBMAX`, `KMAX`, `LMAX`, `MMAX`, `NMAX`; IO units `IOIN`, `IOUT`, `IOSIG`, `IOFLX`, `IO1`, `IO2`, `IO3`, `IO4`, `IO7`; error table `NER(100)`; control tables `NGC(24)`, `ITMX(24)`, `NDPL(24)`, `NSRH(24)`, `XTR1(WZX)`, `XTR2(WZX)`. |
| `CIT1C`, `SRACIT`, `CRBNC` | `CIT1` | Material and X-region counts `NM`, `NXR`, `IRN`, `IC(3000)`, delayed-neutron and spatial map `ID2`, `IXKI`, `IDELAY`, `IXYZ(ZNEX)`, core-burnup convergence `ICONV`, `ICRBN`, `NCBSTP`, `AVZAB(ZNEX)`. |
| `CITPMINC` | All `cit` routines | Dimension limits (legacy defaults: `RGX=100`, `MSX=211`, `ZDX=200`, `ZNEX=1000`, `WZX=100`). |
| `BURNPINC`, `BMICRINC`, `BURNDINC` | `BURNUP`, `BURNIN`, `BURNRW` | Compile-time array dimensions for burnup zones, microscopic nuclide tables, and `MAXDIR` plus `MAXDIM` store sizes. |
| `PARAMINC`, `INCPDS`, `INCMAX` | `pdsmdl` and `pubxsec` Makefiles | Shared parameter and PDS buffer limits copied into working directories at build time. |

### 5.3 Core Burnup and Constant Schemas

```text
Struct BurnupStepState:
  group_map:    NREG(IMAX) -> coarse group in 1..LAPSE via NECF(LAPSE)
  volumes:      VOLM(NMAT), VOLX(NXR), VOLZ(NZONE) : REAL*4
  fluxes:       FLUXMF(IMAX,NMAT), FLUXMB(LAPSE,NMAT), FLUXM1(NMAT), PHIP(NTDEPZ)
  xs_1g:        SSC1G, SSF1G, SSA1G, S2N1G, SSP1G (and 1B burnup variants)
  densities:    DNOLD(MXNUC,NTDEPZ), DNNEW(MXNUC,NTDEPZ), DNREST(...)
  chain_graph:  NUCL(NMAX), RAMDA(NMAX), NUCLP(NPAR,NMAX), NBIC(NPAR,NMAX),
                PBIC(NPAR,NMAX), KSTP(NCHA,NMAX), LONG(NCHA,NMAX),
                LL(NCHA,NMAX), IP(LCHA,NCHA,NMAX), KP(LCHA,NCHA,NMAX)
  bateman_work: DEX(NMAX), DEXX(NMAX), DCOEF(LCHA), T : REAL*8
  step_history: PERIOD(MXSTEP), DAYS(MXSTEP), U235F(MXSTEP),
                EXPST(MXSTEP), CUMMWD(MXSTEP) : REAL*4

Static Constants:
  IDMTYP = ['NOBURNUP', 'FUEL ', 'ABSORBER']   # BURNPR material labels
  EPS0   = 1.0000D-10                          # FNBATE REAL*8 pole tolerance
  ERR    = 1.0E-20; EPS = 1.0E-10              # FNCALC thresholds
  EOF    = ' '; EOF9 = '999 '                  # CIT1 input sentinels
  BLANK  = ' '; FLATR(1..2) = ['MANGDATA', 'SCRATCH1']  # CIT2 file attributes
  SUBN   = 'CHAN'                              # CHAN omitted routine identifier
```

### 5.4 Partitioned Data Set (PDS) Storage Invariants
PDS archives store named 8-character binary records (for example burnup members `????BNUP` and `????DN?T` consumed by `BnupEdit`) managed through `pdsin`, `pdsnm`, `pdsrd`, `pdssr`, `pdswt`, `pdsln`, `pdser`, `pdsot`, `pdsrm`, `pdssc`, and the `PONPON` record manager (`pubxsec`). Every utility links system-dependent environment and IO hooks (`uioset`, `uioint`, `ugtenv`) to bind logical PDS names to host filesystem directories.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

The repository exposes shell CLI scripts, GNU Make build interfaces, and Fortran 77 subroutine and binary PDS interfaces. No HTTP server or RPC endpoint exists; the sole network protocol is an outbound HTTPS `GET` to `https://raw.githubusercontent.com/SuperLuFi/SRAC-Installer/main/downloader`.

### 6.1 Shell CLI and Packaging Interfaces

| Script Path | Invocation Context | Behavior and Contract |
| :--- | :--- | :--- |
| `downloader` | `curl -fsSL https://raw.githubusercontent.com/SuperLuFi/SRAC-Installer/main/downloader \| sudo -E bash -` | Remote bootstrap; preserves caller environment (`-E`), detects architecture, fetches and invokes installer |
| `install32.sh`, `install64.sh` | Root shell or `makeself` startup script | Architecture-specific bootstrap entry points embedded in `.run` packages |
| `dotRun.sh` | Maintainer shell | Packages `install32.sh` or `install64.sh` and payload tree into `.run` archive using `makeself` |
| `commit-and-push.sh` | Maintainer shell | Automates repository git commit and push workflow |
| `.SRACx32/Persiapan.sh`, `.SRACx64/Persiapan.sh` | Invoked by installer with root privileges | Installs system dependencies via `Preinstall_pack` and `g77_pack` `install.sh` scripts |
| `.SRACx32/InstallerSRAC.sh`, `.SRACx64/InstallerSRAC.sh` | Invoked after `Persiapan.sh` | Interactive core installer deploying user-selected `S2002` or `S2007` SRAC tree and libraries |
| `.SRACx32/Preinstall_pack_32bit/install.sh`, `.SRACx64/Preinstall_pack_64bit/install.sh` | Invoked by `Persiapan.sh` | Installs architecture-matched base runtime prerequisites |
| `.SRACx32/g77_pack_32bit/install.sh`, `.SRACx64/g77_pack_64bit/install.sh` | Invoked by `Persiapan.sh` | Installs legacy `g77` Fortran 77 compiler and runtime support packages |
| `.SRACx32/SRACLIB-JDL32/tool/Concat.sh`, `Help.sh`, `LibInst.sh`, `LibRset.sh`, `Permit.sh`, `SracDir.sh` (mirrored in JDL33 and `.SRACx64`) | Invoked by `InstallerSRAC.sh` or `PunchMe` | Concatenates split library files, prints help, builds public PDS libraries, resets state, sets permissions, and rewrites SRAC root paths |

### 6.2 Makefile Build Targets and Load Module Contracts

| Makefile Path (32-bit S2002; mirrored across S2007 and `.SRACx64`) | Compiler & Flags | Output Load Module | Functional Interface |
| :--- | :--- | :--- | :--- |
| `.SRACx32/S2002/SRAC/tool/kintab/Makefile` | `g77`, `-lm` | `kintab.out` | Generates Bickley function tables; links `kintab`, `uioset`, `uioint`, `ugtenv` |
| `.SRACx32/S2002/SRAC/util/admin/liblist/src/Makefile` | `f77`, none | `liblist.exe` | Lists PDS library member metadata; links 15 modules (`main000`, `tlib`, `dpread`, `getdir`, `clea`, `uiount`, PDS, external IO) |
| `.SRACx32/S2002/SRAC/util/admin/pubxsec/src/Makefile` | `f77`, none | `pubxsec.exe` | Extracts public cross-section plot data (`rfast`, `rthml`, `rthml2`); links 35 modules including `PONPON`, requires `INCPDS` and `INCMAX` |
| `.SRACx32/S2002/SRAC/util/pdsmdl/main/AnisnXS/Makefile` | `g77`, `-lm` | `AnisnXS.out` | Converts macroscopic PDS cross-sections (`engedt`, `macedt`) to ANISN binary format; requires `PARAMINC` |
| `.SRACx32/S2002/SRAC/util/pdsmdl/main/BnupEdit/Makefile` | `g77`, `-lm` | `BnupEdit.out` | Prints burnup results from PDS members `????BNUP` and `????DN?T` (`engedt`, `bnpedt`, `dntedt`); requires `PARAMINC` |
| `.SRACx32/S2002/SRAC/util/pdsmdl/main/FluxEdit/Makefile` | `g77`, `-lm` | `FluxEdit.out` | Prints region `Flux*Vol` or `Vol` (`engedt`, `flxedt`); requires `PARAMINC` |
| `.SRACx32/S2002/SRAC/util/pdsmdl/main/FluxPlot/Makefile`, `MacroEdit/Makefile`, `MicroEdit/Makefile` | `g77`, `-lm` | `FluxPlot.out`, `MacroEdit.out`, `MicroEdit.out` | Companion `pdsmdl` post-processors for flux plotting and macroscopic or microscopic cross-section editing |

### 6.3 Key Fortran Subroutine Signatures and Process Exit Codes

| Symbol | Exact Signature | IO Units and Exit Behavior |
| :--- | :--- | :--- |
| `BURNUP` | `SUBROUTINE BURNUP(NMP,MATD,VOLZ)` | Top-level burnup entry; uses `MAINC` units `NIN1`, `NIN2`, `NOUT1`, `NOUT2` |
| `BURNIN` | `SUBROUTINE BURNIN(NMP,MATD,VOLZ,MAR,IXR,NRR)` | Reads burnup control input from `NIN1` and `NIN2` |
| `BURNEG` | `SUBROUTINE BURNEG(ICOLP, IMAX, LAPSE, NECF, NREG)` | Pure array mapping; returns normally |
| `BURNCF`, `BURNCL` | `SUBROUTINE BURNCF(PHIP, IBZ, VOL, DELT, NZONE, IOPT, ...)` (47 args) | D-chain step integration; writes debug output to `NSYSO` |
| `LNCHAI` | `SUBROUTINE LNCHAI(NUCL, RAMDA, NCH, NUCLP, NBIC, PBIC, NOL, KSTP, LONG, LL, IP, KP, NPN, NMAX, NPAR, NCHA, LCHA, ITYP)` | Builds linearized nuclide decay and capture chains |
| `FNCALC` | `SUBROUTINE FNCALC(RAMDA, NCH, ..., NMAX, NPAR, NCHA, LCHA, MAPLEN)` | Integrates densities across linear chains |
| `FNBATE` | `FUNCTION FNBATE(LL, LONG, RAMDA, GAMMA, ANO, R, G, P, GAMX, JX, KSTP, T, XM, NMAX, DEX, DEXX, DCOEF)` | Returns scalar Bateman density contribution |
| `BURNRW` | `SUBROUTINE BURNRW(MEMBER, ARRAY, IMAX, JMAX, KMAX, ILAST, JLAST, KLAST, MODE)` | Reads or writes `CHARACTER*8 MEMBER` in `BURNDB` and `KKSTORE` |
| `HOLPOS` | `SUBROUTINE HOLPOS(IPOS, IDENT, MAXNUB, IHOL)` | Writes error to unit 6 and exits with `STOP 806` on lookup miss |
| `MEMOVE` | `SUBROUTINE MEMOVE(A, B, N)` | Copies `N` elements from `A` into `B` |
| `CIT1`, `CIT2` | `SUBROUTINE CIT1(AA,MEMORY,IAA)`, `SUBROUTINE CIT2(A,MEMORY,ISTEP)` | Uses `ALSUB` units `IOIN`, `IOUT`, `IOSIG`, `IOFLX`, `IO1` through `IO7` |
| `CITTOS` | `SUBROUTINE CITTOS(NM,IRN,IRN1,MAT,NXREG,MATR,VOL,RVOL,KCOMP,VOLM)` | Maps CITATION outputs to SRAC via `NOUT2` |
| `CHAN` | `SUBROUTINE CHAN(HOL,MJJR, HOX,NFO,NNFO,NIC,NVX,NSETVX)` | Writes format `6000` omitted-routine error to unit 6 and terminates with `STOP` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Installer and JENDL Library Provisioning Logic
A faithful reimplementation of the installer pipeline must preserve five deterministic stages:
1. **Architecture Dispatch and Locking**: `downloader` inspects host machine architecture and selects the `.SRACx32` or `.SRACx64` tree. Execution guards concurrent runs against `.SRACx32/.lock` or `.SRACx64/.lock`.
2. **Isolated Legacy Dependency Setup**: `Persiapan.sh` executes the matching `Preinstall_pack` `install.sh` and `g77_pack` `install.sh` bundles so precompiled Ubuntu 8.10 binaries and `g77` utilities resolve shared libraries without replacing the host distribution's default GCC.
3. **Version-Selective Deployment**: `InstallerSRAC.sh` prompts for target SRAC version (`S2002` or `S2007`), stages the chosen SRAC tree, and preserves environment paths (`SRAC_CODE`, `HOME`). Note that `S2007` extends the burnup module with `burnp2.f` (`.SRACx32/S2007/SRAC/src/burn/burnp2.f` and `.SRACx64/S2007/SRAC/src/burn/burnp2.f`).
4. **JENDL Library Materialization**: For `SRACLIB-JDL32` and `SRACLIB-JDL33`, `Concat.sh` reassembles split data archives, `SracDir.sh` updates embedded SRAC installation paths, `LibInst.sh` runs `plibmk` to generate binary `pfast`, `pmcrs`, and `pthml` PDS libraries while logging to `LibInst.outlist`, and `Permit.sh` normalizes read and execute permissions. `LibRset.sh` clears generated library artifacts to allow clean rebuilds, and `Help.sh` outputs script usage.
5. **Offline Archive Packaging**: `dotRun.sh` invokes `makeself` over an isolated directory containing `install32.sh` or `install64.sh` plus the corresponding architecture tree, emitting a standalone `.run` installer matching the recipe documented in `SourceCodetxt`.

### 7.2 Energy Group Condensation and Flux Normalization
- **Group Mapping (`BURNEG`)**: Given condensation flag `ICOLP`, fine group count `IMAX`, and coarse group count `LAPSE`, if `ICOLP == 0` it fills `NREG(NG) = NG` for `NG = 1..IMAX`; otherwise it maps each fine group into coarse indices specified by `NECF(LAPSE)`.
- **Cross-Section Collapse (`BURNXS`)**: Collapses fine-group material and X-region fluxes (`FLUXMF`, `FLUXXF`) into coarse (`FLUXMB`, `FLUXXB`) and 1-group (`FLUXM1`, `FLUXX1`) spectra weighted by `VOLM` and `VOLX`, producing 1-group microscopic capture (`SSC1G`), fission (`SSF1G`), absorption (`SSA1G`), `(n,2n)` (`S2N1G`), and production (`SSP1G`) cross-sections for `NTDEPZ` depletion zones.
- **Power Normalization (`BURNRM`) and Time Stepping (`BURNTM`)**: `BURNRM` copies 1-group cross-sections into burnup buffers (`SSC1B`, `SSF1B`, `SSA1B`, `S2N1B`, `SSP1B`), computes heavy metal weight `WTHVYM` using Avogadro's constant (`ABOGA`) and atomic mass (`AMASS`), and normalizes absolute zone flux `PHIP` and material power `POWMAT` against `POWERL`, `EVTOJ`, and `REACEV`. `BURNTM` advances `DAYS`, `U235F`, `EXPST`, and `CUMMWD` from `PERIOD` and `TWTHVY` under control mode `IBC2`.

### 7.3 D-Chain Linearization and Bateman Depletion Algorithm
`BURNCT` coordinates zone-level depletion, explicitly tracking key fission-product poisons (`SSCXE5`, `SSCI35`, `SSCSM9`, `SSCPM9` for Xe-135, I-135, Sm-149, Pm-149). `LNCHAI` expands the nuclide transmutation network (`NUCLP`, `NBIC`, `PBIC`, `RAMDA`) into independent linear chains (`LONG`, `LL`, `IP`, `KP`, `KSTP`, `NPN`). Depending on operating mode, `BURNCF` (constant flux level) or `BURNCL` (constant power level) calls `FNCALC` and `FNBATE` over time interval `DELT`:

```text
function execute_burnup_step(state, mode, DELT):
  BURNEG(ICOLP, IMAX, LAPSE, NECF, NREG)
  BURNXS(NREG, FLUXMF, VOLM, CC -> FLUXMB, FLUXM1, SSC1G..SSP1G)
  BURNRM(FLUXM1, POWERL, DNOLD -> PHIP, POWMAT, WTHVYM, SSC1B..SSP1B)
  BURNTM(IBC2, POWERL, TWTHVY, PHIP -> DELDAY, EXPST, CUMMWD)
  LNCHAI(NUCL, RAMDA, NUCLP, NBIC, PBIC -> LONG, LL, IP, KP, KSTP)
  for each depletion zone z in 1..NZONE:
    flux_z = PHIP(z)
    if mode == CONSTANT_FLUX:  run BURNCF(flux_z, DELT, ...)
    if mode == CONSTANT_POWER: run BURNCL(flux_z, DELT, ...)
      # Inside FNCALC (ERR=1.0E-20, EPS=1.0E-10):
      for each nuclide i and linear chain c in 1..NCH(i):
        compute effective removal RAM(k) = RAMDA(k) + SIGA(k) * flux_z
        skip branch if initial density or yield < ERR
        accum += FNBATE(LL, LONG, RAM, GAMMA, ANO, T, DEX, DEXX, DCOEF)
        # FNBATE uses REAL*8 exponentials and guards |RAM(j)-RAM(k)| < EPS0 (1.0D-10)
  BURNED(DNOLD, DNNEW, AKEFF, AKINF, IDXE35, IDI135, IDSM49, IDPM49)
  BURNPR(); BURNS0(); BURNSM()    # emit tabular reports using IDMTYP
  BURNXT(DNNEW -> DNARAY)         # write next-step material densities
```

### 7.4 Burnup Storage, Lookup, and Copy Invariants
- **In-Memory Burnup Database (`BURNRW`)**: Manages named 8-character blocks in `KKSTORE` (`STORE(MAXDIM)`) using directory tables `MEMDIR`, `IST`, `LENG`, and `LAST`. `BURNRS` and `BURNVD` load and validate restart vectors (`RARRAY`, `CARRAY`, `DNREST`) across steps `NSTEP0`.
- **Linear Lookup (`HOLPOS`)**: Iterates `I = 1..MAXNUB` comparing `IDENT .EQ. IHOL(I)`; sets `IPOS` on hit and aborts with `STOP 806` on miss.
- **Array Copy Semantics (`MEMOVE`)**: Although the source comment in `.SRACx32/S2002/SRAC/src/burn/memove.f` states `ARRAY MOVE FROM B TO A`, the executable loop executes `B(I) = A(I)` for `I = 1..N`. Reimplementations MUST copy `A` into `B` to preserve behavioral parity.

### 7.5 CITATION Diffusion Coupling and Memory Aliasing
`CIT1` ingests SRAC macroscopic cross-sections and geometry into `CIT1C`, `SRACIT`, and `CRBNC` (exclusively for SRAC-CITATION, bypassed in `COREBN`), terminating input streams on `EOF` (`' '`) or `EOF9` (`'999 '`). `CIT2` initializes scratch attributes (`FLATR`: `'MANGDATA'`, `'SCRATCH1'`) and runs finite-difference diffusion steps via `BEGN` (eigenvalue `XLAMDA` setup), `BNSB` (group bands), `BIGS` (macroscopic cross-section assembly where array `F1` explicitly aliases core storage reserved for `SCAC`), `BKLE` (buckling additions), `BEER` (mesh parameters), `CALR` (reaction rates with `REAL*8 FLOTR`), and `ABPR` (double-precision absorption, production, and leakage balance across `B2LK` through `B5LK`). `AHO` acts as a `REAL*8` identity function (`AHO = A`), `CHAN` is intentionally stubbed to abort if invoked, and `CITTOS` transfers zone fluxes and volumes back into SRAC `MAINC`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration and Environment Variables

| Variable or Parameter | Source | Default or Value | Semantics |
| :--- | :--- | :--- | :--- |
| `SRAC_CODE` | Environment or `PunchMe` | Set by `PunchMe` driver | Expands `SRAC_DIR` in `kintab` and all 6 `pdsmdl` Makefiles |
| `SRAC_DIR` | Makefiles | `SRAC2K2` under `HOME` (`liblist`, `pubxsec`); `$(SRAC_CODE)` elsewhere | Root directory of SRAC code tree for locating external IO modules |
| `F77`, `OPT`, `FFLAGS` | Makefiles | `g77` with `-lm` (`kintab`, `pdsmdl`); `f77` empty flags (`liblist`, `pubxsec`) | Fortran 77 compiler driver and linker flags |
| `MAIN` | `pdsmdl` Makefiles | `AnisnXS`, `BnupEdit`, `FluxEdit` (must match directory name) | Selects main Fortran source unit and output load module name |
| `sudo -E` | `README.md` CLI | Caller environment preserved | Preserves `HOME` and proxy variables during root execution of `downloader` |
| `CITPMINC` limits | `cit` Fortran modules | `RGX=100, MSX=211, ZDX=200, ZNEX=1000, WZX=100` | Static region, mesh, zone, and extra-zone bounds |

### 8.2 Error Handling and Edge Cases
- **Undefined Identifier Abort (`HOLPOS`)**: Lookup failure prints `ERROR STOP AT HOLPOS ]]] <IDENT> IS UNDEFINED.` to Fortran unit 6 and terminates with status `STOP 806`.
- **Omitted Routine Trap (`CHAN`)**: Calling `CHAN` prints `**** ERROR THIS SUBROUTINE IS OMITTED ** CHAN` via format `6000` to unit 6 and executes `STOP`.
- **Numerical Degeneracy (`FNBATE`, `FNCALC`)**: `FNBATE` guards nearly equal removal constants in Bateman denominators using `EPS0 = 1.0000D-10` in `REAL*8` arithmetic; `FNCALC` filters negligible paths with `ERR = 1.0E-20` and `EPS = 1.0E-10`.
- **Parallel Build Race on Copied Headers**: `pdsmdl` Makefiles copy `PARAMINC` from each tool's source directory into a shared `pdsmdl` module directory, and `pubxsec` copies `INCPDS` and `INCMAX` into its object directory. Invoking `make` in parallel across multiple `pdsmdl` targets races on `PARAMINC`; builds must serialize `pdsmdl` targets.
- **Host GCC Isolation**: Modern Debian and Ubuntu systems cannot compile legacy SRAC cleanly with newer `gfortran` or GCC without altering system toolchains; installers must never downgrade host GCC and must rely on the bundled Ubuntu 8.10 binaries plus architecture-matched `g77_pack` libraries.
- **Architecture and Lock Validation**: Running 32-bit binaries on a 64-bit host without 32-bit multiarch runtime libraries fails; `.SRACx32/.lock` and `.SRACx64/.lock` prevent overlapping installer mutations.

### 8.3 Packaging and Deployment
- **Online Deployment**: Serve `downloader` from the repository's `main` branch raw URL for single-command piped `sudo -E bash -` execution.
- **Offline `.run` Deployment**: Stage `install32.sh` or `install64.sh` with the matching `.SRACx32` or `.SRACx64` tree and run `dotRun.sh` (`makeself`) to produce a self-extracting Linux installer executable.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Verification Commands

```bash
# 1. End-user online installation (Debian or Ubuntu, root via sudo -E)
curl -fsSL https://raw.githubusercontent.com/SuperLuFi/SRAC-Installer/main/downloader | sudo -E bash -

# 2. Local architecture setup and SRAC installation (example: 64-bit)
sudo -E bash .SRACx64/Persiapan.sh
sudo -E bash .SRACx64/InstallerSRAC.sh

# 3. Rebuild individual Fortran utilities (requires g77 or f77 and SRAC_CODE)
SRAC_CODE="$PWD" make -f .SRACx64/S2002/SRAC/tool/kintab/Makefile
SRAC_CODE="$PWD" make -f .SRACx64/S2002/SRAC/util/pdsmdl/main/BnupEdit/Makefile
```

### 9.2 Verification Strategy
- **Installer smoke check**: Validate `Persiapan.sh` installs prerequisites and `g77` without altering host `gcc --version`, verify `.lock` handling, and confirm `LibInst.outlist` logs successful `pfast`, `pmcrs`, and `pthml` library creation.
- **Burnup unit checks**: Verify `BURNEG` identity (`ICOLP = 0`) and condensed mappings, `MEMOVE(A, B, N)` copies `A` into `B`, `HOLPOS` exits with `STOP 806` on unknown keys, and `FNBATE` produces finite `REAL*8` results when two nuclide removal rates differ by less than `1.0D-10`.
- **CITATION checks**: Verify `AHO(x) == x` in `REAL*8`, `CHAN` aborts with format `6000` message, and `ABPR` balances total absorption, production, and leakage.

### 9.3 Ordered Reimplementation Roadmap
1. **Scaffold Dual-Architecture Installer Layout**: Create `downloader`, `install32.sh`, `install64.sh`, `dotRun.sh`, `commit-and-push.sh`, and symmetric 32-bit and 64-bit trees with `.lock`, `Persiapan.sh`, `InstallerSRAC.sh`, `SourceCodetxt`, and offline `Preinstall_pack` plus `g77_pack` installers.
2. **Implement External IO and PDS Layer**: Build system bindings (`uioset`, `uioint`, `ugtenv`), PDS access primitives (`pdsin`, `pdsnm`, `pdsrd`, `pdssr`, `pdswt`, `pdsln`, `pdser`), and the `PONPON` archive subsystem.
3. **Implement Burnup Subsystem**: Implement `MAINC`, `BURNDB`, and `KKSTORE` state plus `BURNUP`, `BURNIN`, `BURNIP`, `BURNEG`, `BURNXS`, `BURNRM`, `BURNTM`, `BURNCT`, `LNCHAI`, `BURNCF`, `BURNCL`, `FNCALC`, `FNBATE`, `BURNED`, `BURNPR`, `BURNS0`, `BURNSM`, `BURNXT`, `BURNRW`, `BURNRS`, `BURNVD`, `HOLPOS`, and `MEMOVE` (adding `burnp2.f` for `S2007`).
4. **Implement CITATION Diffusion Coupling**: Implement `ALSUB`, `CIT1C`, `SRACIT`, and `CRBNC` blocks with `CIT1`, `CIT2`, `CITTOS`, `BEGN`, `BNSB`, `BIGS`, `BKLE`, `BEER`, `CALR`, `ABPR`, `AHO`, and `CHAN`.
5. **Build Standalone Utilities and Makefiles**: Implement `kintab`, `liblist`, `pubxsec`, `AnisnXS`, `BnupEdit`, `FluxEdit`, `FluxPlot`, `MacroEdit`, and `MicroEdit` with serialized `PARAMINC`, `INCPDS`, and `INCMAX` header rules.
6. **Integrate JENDL Library Scripts and Packaging**: Implement `Concat.sh`, `Help.sh`, `LibInst.sh`, `LibRset.sh`, `Permit.sh`, and `SracDir.sh` for JENDL-3.2 and JENDL-3.3, then validate `makeself` `.run` generation via `dotRun.sh`.

### Grounded Source Provenance
- **Root and Packaging Files**: `README.md`, `LICENSE`, `downloader`, `install32.sh`, `install64.sh`, `dotRun.sh`, `commit-and-push.sh`.
- **Architecture Installer and Library Scripts**: `.SRACx32/.lock`, `.SRACx32/InstallerSRAC.sh`, `.SRACx32/Persiapan.sh`, `.SRACx32/SourceCodetxt`, `.SRACx32/Preinstall_pack_32bit/install.sh`, `.SRACx32/g77_pack_32bit/install.sh`, `.SRACx64/.lock`, `.SRACx64/InstallerSRAC.sh`, `.SRACx64/Persiapan.sh`, `.SRACx64/SourceCodetxt`, `.SRACx64/Preinstall_pack_64bit/install.sh`, `.SRACx64/g77_pack_64bit/install.sh`, plus `Concat.sh`, `Help.sh`, `LibInst.sh`, `LibRset.sh`, `Permit.sh`, `SracDir.sh`, and `tmp` `LibInst.outlist` and `plibmk` logs across `.SRACx32` and `.SRACx64` for `SRACLIB-JDL32` and `SRACLIB-JDL33`.
- **Inspected Makefiles**: `.SRACx32/S2002/SRAC/tool/kintab/Makefile`, `.SRACx32/S2002/SRAC/util/admin/liblist/src/Makefile`, `.SRACx32/S2002/SRAC/util/admin/pubxsec/src/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/AnisnXS/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/BnupEdit/Makefile`, `.SRACx32/S2002/SRAC/util/pdsmdl/main/FluxEdit/Makefile` (plus mirrored `FluxPlot`, `MacroEdit`, and `MicroEdit` Makefiles across `S2002`, `S2007`, `.SRACx32`, and `.SRACx64`).
- **Inspected Fortran Modules**: `.SRACx32/S2002/SRAC/src/burn/burncf.f`, `burncl.f`, `burnct.f`, `burned.f`, `burneg.f`, `burnin.f`, `burnip.f`, `burnpr.f`, `burnrm.f`, `burnrs.f`, `burnrw.f`, `burns0.f`, `burnsm.f`, `burntm.f`, `burnup.f`, `burnvd.f`, `burnxs.f`, `burnxt.f`, `fnbate.f`, `fncalc.f`, `holpos.f`, `lnchai.f`, `memove.f`; `.SRACx32/S2002/SRAC/src/cit/abpr.f`, `aho.f`, `beer.f`, `begn.f`, `bigs.f`, `bkle.f`, `bnsb.f`, `calr.f`, `chan.f`, `cit1.f`, `cit2.f`, `cittos.f`; and `S2007` additions `.SRACx32/S2007/SRAC/src/burn/burnp2.f` and `.SRACx64/S2007/SRAC/src/burn/burnp2.f`.
- **Grounded Symbols (42)**: `BURNCF`, `BURNCL`, `BURNCT`, `BURNED`, `BURNEG`, `BURNIN`, `BURNIP`, `BURNPR`, `IDMTYP`, `BURNRM`, `BURNRS`, `BURNRW`, `BURNS0`, `BURNSM`, `BURNTM`, `BURNUP`, `BURNVD`, `BURNXS`, `BURNXT`, `FNBATE`, `EPS0`, `FNCALC`, `ERR`, `HOLPOS`, `LNCHAI`, `MEMOVE`, `ABPR`, `AHO`, `BEER`, `BEGN`, `BIGS`, `BKLE`, `BNSB`, `CALR`, `CHAN`, `SUBN`, `CIT1`, `EOF`, `CIT2`, `BLANK`, `FLATR`, `CITTOS`.