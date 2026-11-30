# ALX-Legacy/alx-system — Reimplementation Specification

- **Rank**: 84
- **Repository**: `ALX-Legacy/alx-system`
- **URL**: https://github.com/ALX-Legacy/alx-system
- **Commit / Snapshot**: `30232211425ae1f932abd8e161a059ce7667f7bc` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`ALX-Legacy/alx-system` is a legacy Borland Delphi desktop application suite and build-automation monorepo authored by Alex Almeida under the MIT License (`LICENSE`, `README.md`). Its primary system is **ALXCompiler**, a database-backed Win32 compilation and release manager built to orchestrate multi-module Delphi builds for the SIAGRI Agribusiness ERP suite via WANT XML scripts (`Arquivos auxiliares/want.xml`).

Core capabilities encompass:
- Database-driven tracking of compilable ERP modules (`MODULO`), target Firebird and Oracle databases, compiler conditional directives, library paths, remote compilation jobs, and active developer sessions.
- Automated Delphi compilation, pre-build form sanitization, binary timestamp normalization, and 7-Zip LZMA self-extracting release packaging.
- Standalone Win32 desktop utilities for license generation (`Fontes/AdminAccessUser/src/UPrincipal.pas`), license activation and revocation (`Fontes/AccessUser/src/UPrincipal.pas`), line-oriented string obfuscation (`Fontes/Cript/src/UCriptografia.pas`), Microsoft Agent character speech control (`Fontes/Microsoft Agent/src/UPrincipal.pas`), text file line filtering (`Fontes/TextFilter/src/UPrincipal.pas`), and local Windows user and IP diagnostics (`Fontes/Usuário Logado/src/UPrincipal.pas`).
- Windows batch helpers for Git and Subversion workflows plus POSIX shell scripts for submodule and Git hook setup.

Explicit non-goals: the repository exposes no HTTP REST API, web server, container runtime, or cross-platform graphical toolkit. All executables target 32-bit Windows (VCL, COM, and dbExpress).

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans 3,229 total files (~10.0 MB primary Pascal source, ~2.56 MB HTML assets, ~10 KB shell scripts), targeting Win32 Borland Delphi toolchains with relational persistence over dbExpress.

| Category | Component or Standard | Observed Usage and Source Evidence |
| :--- | :--- | :--- |
| Primary Language | Object Pascal (Delphi VCL) | 671 Pascal files; `TForm`, `TDataModule`, `TClientDataSet`, `TStringList` |
| Compilers | Borland Developer Studio 4 (Delphi 2006), Delphi 7 | `Arquivos auxiliares/want.xml` (`dcc` tasks; Delphi 7 used for `sagrsisfpg`, Delphi 2007 driver notes in `Documentação/driver D2007.txt`) |
| Build Engine | WANT (Windows Ant for Delphi) | `Arquivos auxiliares/want.xml`, `Arquivos auxiliares/library_want.txt` |
| Database Engines | Firebird (`'FB'`), Oracle (`'OC'`) | `Fontes/Compiler/ALXCompiler/src/DBases.pas`, `cfg/dbxconnections.ini`, `Arquivos auxiliares/sql/modulos.sql` (`COMMIT WORK`) |
| Data Access Layer | dbExpress (`DBX`) + `TClientDataSet` | `cfg/dbxconnections.ini`, `Fontes/Compiler/ALXCompiler/src/ALXCompilerFuncoesDB.pas` |
| Third-Party Delphi Libraries | JVCL, JCL, ReportBuilder, TurboPower OnGuard, SynEdit, ZeosLib, Apollo, Open Query Builder, RDPrint, FxCube, ExtraDev, Boleto | Declared in `patternset` `sources` inside `Arquivos auxiliares/want.xml` (`jvcls`, `jvclc`, `jcl`, `repbuilders`, `repbuilderl`, `tponguard`, `synedit`, `zeos`, `apollo`, `oqb`, `rdprint`, `fxcube`, `extradev`, `boleto`, `except`, `delphi_imports`) |
| Internal Shared Units | `ALXFuncoes`, `firstFuncoes`, `TFMaster`, `componenrw` | Referenced via `uses` clauses across `Fontes/AdminAccessUser/src/UPrincipal.pas`, `Fontes/Cript/src/UCriptografia.pas`, `Fontes/Usuário Logado/src/UPrincipal.pas`, and `Arquivos auxiliares/want.xml` |
| Windows COM & CLI Tools | Microsoft Agent (`IAgentCtlCharacter`), 7-Zip (`7z`, `7z.sfx`), `fde` | `Fontes/Microsoft Agent/src/UPrincipal.pas`, `Arquivos auxiliares/want.xml` |
| Automation Scripts | POSIX Bash, Windows Batch (`cmd.exe`) | `getting-started.sh`, `copy-git-hooks.sh`, `git-submodules-init.sh`, `git-submodules-update.sh`, `Executáveis/commitGIT.bat`, `Executáveis/commitSVN.bat` |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a layered desktop monorepo pattern separating shared build metadata, database configuration, ALXCompiler data modules, standalone desktop utilities, VCS batch scripts, and developer documentation.

| Subsystem | Inspected File Paths | Primary Responsibilities |
| :--- | :--- | :--- |
| Bootstrap & Git Config | `README.md`, `LICENSE`, `.gitattributes`, `.gitignore`, `.gitmodules`, `getting-started.sh`, `copy-git-hooks.sh`, `git-submodules-init.sh`, `git-submodules-update.sh` | Local workspace provisioning, Git submodule initialization and updates, hook installation, and repository metadata |
| Database & Compiler Config | `cfg/dbxconnections.ini`, `cfg/teste.cfg` | dbExpress RDBMS connection registry and compiler test flags |
| WANT Build & SQL Seed | `Arquivos auxiliares/want.xml`, `Arquivos auxiliares/library_want.txt`, `Arquivos auxiliares/sql/modulos.sql` | 44-package ERP build graph, compiler define profiles, `MODULO` table seed data (35 modules), and search paths |
| ALXCompiler Data & Shared Layer | `Fontes/Compiler/ALXCompiler/src/ALXCompilerFuncoesDB.pas`, `Fontes/Compiler/ALXCompiler/src/ALXCompilerVariaveis.pas`, `Fontes/Compiler/ALXCompiler/src/DBases.pas`, `Fontes/Compiler/ALXCompiler/src/DCompilacaoRemota.pas`, `Fontes/Compiler/ALXCompiler/src/DDiretivas.pas`, `Fontes/Compiler/ALXCompiler/src/DExecutar.pas`, `Fontes/Compiler/ALXCompiler/src/DInfoDB.pas`, `Fontes/Compiler/ALXCompiler/src/DManutDados.pas`, `Fontes/Compiler/ALXCompiler/src/DModulos.pas` | Static SQL and dataset helper library (`TALXCompilerFuncoesDB`), global session variables (`CODI_USU`), and 7 specialized `TDataModule` components encapsulating CRUD datasets and lifecycle hooks |
| Licensing Utilities | `Fontes/AdminAccessUser/src/UPrincipal.pas`, `Fontes/AccessUser/src/UPrincipal.pas` | Administrative encrypted license key generation (`AdminAccessUser`) and client-side key extraction, binding, and inactivation (`AccessUser`) |
| Standalone Win32 Tools | `Fontes/Cript/src/UCriptografia.pas`, `Fontes/Microsoft Agent/src/UPrincipal.pas`, `Fontes/TextFilter/src/UPrincipal.pas`, `Fontes/Usuário Logado/src/UPrincipal.pas` | Line-wise string codec (`TfrmCriptografia`), COM character animation controller (`TForm1`), file line filter (`TfrmPrincipal`), and OS username plus IP inspector (`TfrmPrincipal`) |
| VCS Wrappers & License Artifacts | `Executáveis/Comandos.txt`, `Executáveis/patchfile.txt`, `Executáveis/PromptGIT.bat`, `Executáveis/PromptPatchFileGIT.bat`, `Executáveis/checkoutGIT.bat`, `Executáveis/commitGIT.bat`, `Executáveis/commitSVN.bat`, `Executáveis/diffGIT.bat`, `Executáveis/mergeGIT.bat`, `Executáveis/pullGIT.bat`, `Executáveis/pushGIT.bat`, `Executáveis/ALXCompiler_SIAGRI_26122010_90.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_1.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_90.txt`, `Executáveis/ALXCompiler_SIAGRI_24012011_60.txt`, `Executáveis/ALXCompiler_SIAGRI_18012012_365.txt` | Interactive Windows batch commands wrapping Git and Subversion operations, patch templates, and issued SIAGRI license files |
| Developer Documentation | `Documentação/Padrão documentação.txt`, `Documentação/Padrão nomenclatura.txt`, `Documentação/analise.txt`, `Documentação/driver D2007.txt`, `Documentação/DicasDelphi.chm`, `Documentação/dtdelphi28.chm` | Coding conventions, naming standards, architecture notes, Delphi 2007 DBX driver instructions, and compiled CHM references |

Architectural coupling follows a strict dependency direction: VCL `TForm` controllers call `TDataModule` datasets and static utility classes (`TALXCompilerFuncoesDB`, `TALXFuncoes`, `TFirstFuncoes`, `TFuncao`), which read session state from `ALXCompilerVariaveis` and persist changes via dbExpress (`cfg/dbxconnections.ini`).

## 4. Entry Points and Execution Flow

Because this monorepo hosts multiple standalone Win32 desktop binaries and build scripts rather than a single executable, execution flows partition into four distinct entry pathways:

1. **Workspace Bootstrap (`getting-started.sh`)**:
   - Invoked after cloning the repository. Coordinates `git-submodules-init.sh`, `git-submodules-update.sh`, and `copy-git-hooks.sh` to hydrate external submodules listed in `.gitmodules` and install local Git hooks.
2. **ALXCompiler Session & Compilation Pipeline**:
   - Application startup initializes dbExpress connections configured in `cfg/dbxconnections.ini`, authenticates the operator into global `CODI_USU` (`Fontes/Compiler/ALXCompiler/src/ALXCompilerVariaveis.pas`), and marks the user online via `TALXCompilerFuncoesDB.AtualizarSituacaoUsuario(CODI_USU, True)`.
   - Data modules (`TdmBases`, `TdmDiretivas`, `TdmModulos`, `TdmExecutar`, `TdmCompilacaoRemota`, `TdmInfoDB`, `TdmManutDados`) open their `TClientDataSet` instances; `TdmModulos.cdsModulosAfterOpen` and `TdmModulos.GetDadosUltimaCompilacao` snapshot prior build timestamps into temporary display fields.
   - Executing a build invokes WANT against `Arquivos auxiliares/want.xml` using properties loaded from `wantconf.ini` and environment variables, producing compiled executables and compressed LZMA self-extracting archives.
3. **Standalone VCL Utilities**:
   - Each utility initializes a VCL `TApplication` loop hosting its main form (`TfrmPrincipal`, `TfrmCriptografia`, or `TForm1`), fires `FormCreate` to establish defaults (such as current date and default combo-box selection), dispatches user button and focus events (`btnConfirmarClick`, `btnGravarClick`, `btnCriptografarClick`, `btnDescriptografarClick`, `cbxAgenteSelect`, `BitBtn1Click`, `btnIPClick`), and exits on `btnSairClick`, `btnCancelarClick`, or `VK_ESCAPE` (`FormKeyDown`).
4. **WANT CLI Build Runner (`Arquivos auxiliares/want.xml`)**:
   - Entry target defaults to `build_all`. Each module target executes an ordered dependency chain: `prepare` -> optional `prepare_dlls` -> `closedb` -> optional `retirafinal` -> module resource compilation (`res*`) -> `dcc` compilation -> `fde` timestamp stamping.

## 5. Core Data Models, Schemas, and State

### Relational Database Schema

The persistent model centers on Firebird and Oracle tables accessed through `TALXCompilerFuncoesDB` and `TClientDataSet` data modules. `Arquivos auxiliares/sql/modulos.sql` establishes the canonical `MODULO` table columns, while `DBases.pas`, `DDiretivas.pas`, and `DModulos.pas` establish per-user scoping via `CODI_USU`.

```sql
-- Reconstructed canonical DDL grounded in Arquivos auxiliares/sql/modulos.sql,
-- DBases.pas, DDiretivas.pas, DModulos.pas, and ALXCompilerFuncoesDB.pas
CREATE TABLE MODULO (
    CODI_MOD INTEGER NOT NULL PRIMARY KEY,
    DESC_MOD VARCHAR(60) NOT NULL,
    WANT_MOD VARCHAR(30) NOT NULL,
    CODI_USU INTEGER NOT NULL,
    DATE_MOD TIMESTAMP,
    DULT_MOD TIMESTAMP
);
-- Seeded with 35 ERP modules (CODI_USU = 21); committed via COMMIT WORK;
```

Observed `MODULO` catalog domains from `Arquivos auxiliares/sql/modulos.sql`:
- **Authentication & Platform**: `4` (`login`), `13` (`login_modular`), `11` (`ges`), `21` (`repo`), `31` (`log`), `197` (`adap`).
- **Commercial, Finance & Fiscal**: `1` (`vfat`), `2` (`tran`), `6` (`cest`), `8` (`efis`), `9` (`fina`), `15` (`vecf`), `18` (`cont`), `23` (`patr`, `Patrimnio`), `39` (`troca`), `208` (`vecfpaf`).
- **Agribusiness, Logistics & Production**: `7` (`ubs`), `12` (`plan`), `14` (`armz`, `rmazens Gerais`), `16` (`trsp`), `17` (`pcp`), `22` (`ofic`), `24` (`apont`), `25` (`frot`).
- **HR, CRM & Partner Integrations**: `5` (`oms`), `10` (`crm`), `19` (`rpar`), `26` (`cpto`), `27` (`pto`), `28` (`expo`, `Exportao`), `29` (`ctr`), `30` (`syn`), `32` (`palm`), `172` (`basf`), `279` (`sisfpg`).

### ClientDataSet Entities & Field Invariants

| DataModule (`Unit`) | Dataset & Persisted Fields | Transient Fields & State Invariants |
| :--- | :--- | :--- |
| `TdmBases` (`DBases.pas`) | `cdsBases`: `CODI_USU` (Integer), `TIPO_BAS` (String: `'FB'` or `'OC'`) | `cdsBasesBeforePost` enforces `CODI_USU := global CODI_USU`. Display formatter maps `'FB'` -> `'Firebird'` and `'OC'` -> `'Oracle'`. |
| `TdmDiretivas` (`DDiretivas.pas`) | `cdsDiretivas`: `CODI_USU` (Integer), `GLOB_DTV` (Char: `'S'` or `'N'`) | `cdsDiretivasNewRecord` initializes `GLOB_DTV := 'N'`. `cdsDiretivasBeforePost` binds active `CODI_USU`. |
| `TdmModulos` (`DModulos.pas`) | `cdsModulos`: `CODI_MOD`, `DESC_MOD`, `WANT_MOD`, `CODI_USU`, `DATE_MOD` (DateTime), `DULT_MOD` (DateTime) | `DATE_TMP` and `DULT_TMP` store in-memory copies of `DATE_MOD` and `DULT_MOD` populated via `GetDadosUltimaCompilacao`. |
| `TdmCompilacaoRemota`, `TdmExecutar`, `TdmInfoDB`, `TdmManutDados` | Specialized `TDataModule` wrappers | Encapsulate remote job queues, execution runs, database schema inspection, and maintenance queries. |

### License Key Payload & Runtime State

`Fontes/AdminAccessUser/src/UPrincipal.pas` and `Fontes/AccessUser/src/UPrincipal.pas` share a deterministic semicolon-delimited license token format encrypted symmetrically via `TALXFuncoes.Criptografa` and decrypted via `TALXFuncoes.Descriptografa`:

```text
Plaintext Payload : <Programa>;<Cliente>;<Data>;<Dias>
Encrypted Storage : TALXFuncoes.Criptografa(Plaintext Payload)
Artifact Filename : ALXCompiler_<Cliente>_<DDMMYYYY>_<Dias>.txt
```

Examples in the repository confirm this schema: `Executáveis/ALXCompiler_SIAGRI_26122010_90.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_1.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_90.txt`, `Executáveis/ALXCompiler_SIAGRI_24012011_60.txt`, and `Executáveis/ALXCompiler_SIAGRI_18012012_365.txt`.

In `Fontes/Microsoft Agent/src/UPrincipal.pas`, `TForm1` maintains two private state fields: `FNomeAgente: String` (currently loaded character key) and `FAgente: IAgentCtlCharacter` (active COM character interface handle).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

No HTTP endpoints or network RPC listeners exist in this codebase. All external boundaries consist of static Delphi service APIs, VCL desktop form contracts, WANT CLI build targets, and shell or batch automation scripts.

### Internal Database Utility API (`Fontes/Compiler/ALXCompiler/src/ALXCompilerFuncoesDB.pas`)

```pascal
TALXCompilerFuncoesDB = class
  class procedure AtualizaIndicesLibraryPath(AClientDataSet: TClientDataSet; ADelete: Boolean = false);
  class procedure AtualizarSituacaoUsuario(ACODI_USU: Integer; AOnLine: Boolean = True);
  class procedure ExecutaSQL(ASQL: String; ACommitar: Boolean = False);
  class procedure MarcarDesmarcarBooleans(AClientDataSet: TClientDataSet; ...);
  class function RetornaGenerator(ANomeGenerator: string): integer;
  class function RetornaDataServidor: TDateTime;
  class function RetornaVersao(ATabela, ACampo: string): Integer;
  class function RetornaPK(ATabela, APK: string): Integer;
  class function RetornaInformacoesUsuario(AChave, ACampo, AValor: string): string; overload;
  class function RetornaInformacoesUsuario(AChave, ACampo: string; AValor: Integer): string; overload;
  class function RetornaInformacesConfig(AChave, Acampo, AValor: string): string; overload;
  class function RetornaInformacesConfig(AChave, Acampo: string; AValor: Integer): string; overload;
  class function RetornaChaveUltimoRegistro(ATabela, AChave: string; ...);
  class function DiretorioServidor(ACODI_USU: Integer): String;
  class function ExisteRegistroNaTabela(ATabela, ACampo: String): Boolean;
  class function TabelaExiste(ATabela: String): Boolean;
  class function RetornaLibraryPath(AcdsLibraryPath: TClientDataSet; ...);
end;
```

### WANT Build Targets (`Arquivos auxiliares/want.xml`)

| Target | Dependencies | Output & Side Effects |
| :--- | :--- | :--- |
| `prepare` | None | Creates `${bin}` and `${zipdir}`; imports `final`, `noproteq`, `nousers` env vars |
| `prepare_dlls` | None | Extracts `Dlls.7z` via `7z -y e Dlls.7z` in the `Login` folder |
| `clean`, `clean_files`, `clean_all` | None | Purges `*.dcu`, compiled `*sagr*.exe`, `*login*.exe`, `*.map`, and `${zipdir}` archives |
| `closedb` | None | Strips `Connected = True` from `Dprincipal.dfm` in `SAgrTran`, `SAgrTroca`, `SAgrAdap` |
| `retirafinal` | None | Strips `{$DEFINE FINAL}` from `defines.inc` in the shared `geral` directory |
| `login`, `login_modular` | `prepare`, `prepare_dlls`, `closedb`, `reslogin` | Compiles `login.dpr` (BDS 4) with `NAOUSAOPCOES`, `CONFREVENDA` (plus `LOGINMOD` for modular); stamps via `fde` |
| `sagrsisfpg` | `prepare`, `closedb`, `ressisfpg` | Compiles `sisfpg.dpr` using Delphi 7 with `NAOUSAOPCOES`, `EXPORTA`; stamps via `fde` |
| `sagrvecf`, `sagrpaf`, `sagrpaf_new` | `prepare`, `closedb`, `retirafinal`, `res*` | Compiles POS and PAF-ECF `sagrvecf.dpr` with `TEF` (and `PAF` on `sagrpaf_new`); stamps via `fde` |
| `sagrsyn`, `sagrsyn_new`, `sagrexpo`, `sagrback`, `sagrpto`, `sagrplan`, `sagrarmz`, `sagrtrsp`, `sagrctr`, `sagrrpar`, `sagrinfp`, `confrevenda`, `conversor` | `prepare`, `closedb`, optional `retirafinal`, `res*` | Compiles module `.dpr` projects (BDS 4) into `${bin}` and applies `fde` timestamp normalization |

### Desktop Utility & Script Interfaces

| Executable or Script | Input Controls or Arguments | Output & Side Effects |
| :--- | :--- | :--- |
| `Fontes/AdminAccessUser/src/UPrincipal.pas` | `cbxPrograma`, `cbxCliente`, `edtData`, `edtDias`; buttons `btnGravarClick`, `btnSairClick` | Populates `mmoLicenca` with encrypted token; supports saving token file |
| `Fontes/AccessUser/src/UPrincipal.pas` | `edtLicenca`, `cbxPrograma`, `lkpUsuario`, `lkpLicenca`; buttons `btnConfirmarClick`, `btnLicencaClick`, `btnSairClick` | Extracts license fields (`ExtrairDadosLicenca`), activates or revokes (`InativarLicenca`), resets form (`LimparCampos`) |
| `Fontes/Cript/src/UCriptografia.pas` | `mmoConverter` (plaintext lines), `mmoConvertido` (ciphertext lines); `btnCriptografarClick`, `btnDescriptografarClick` | Bi-directional line-by-line encryption and decryption via `TALXFuncoes` |
| `Fontes/Microsoft Agent/src/UPrincipal.pas` | `cbxAgente` (index `0`..`6`), `BitBtn2Click` | Unloads prior COM agent, loads selected `.acs` character, speaks text |
| `Fontes/TextFilter/src/UPrincipal.pas` | `OpenDialog1` (`btnTSVN_CFGClick`), `edtArquivoOrig`, `btnGravarClick`, `btnCancelarClick` | Reads source file into `TStringList`, filters lines into `ArquivoFiltrado`, persists result |
| `Fontes/Usuário Logado/src/UPrincipal.pas` | `BitBtn1Click`, `btnIPClick`, `btnSairClick` | Displays modal `ShowMessage` dialogs with OS username and local IP address |
| POSIX Shell Scripts | `getting-started.sh`, `copy-git-hooks.sh`, `git-submodules-init.sh`, `git-submodules-update.sh` | Non-interactive repository setup; zero exit code on success |
| Windows Batch VCS Wrappers | `Executáveis/PromptGIT.bat`, `Executáveis/PromptPatchFileGIT.bat`, `Executáveis/checkoutGIT.bat`, `Executáveis/commitGIT.bat`, `Executáveis/commitSVN.bat`, `Executáveis/diffGIT.bat`, `Executáveis/mergeGIT.bat`, `Executáveis/pullGIT.bat`, `Executáveis/pushGIT.bat` | Interactive Windows console wrappers around Git and Subversion client commands |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. License Generation and Activation Flow

In `Fontes/AdminAccessUser/src/UPrincipal.pas`, `TfrmPrincipal.btnGravarClick` enforces strict sequential validation before encoding:

```pascal
if not Valida(1) or not Valida(2) or not Valida(3) or not Valida(4) then
  Exit;
mmoLicenca.Clear;
lChaveValor := TALXFuncoes.Criptografa(
  cbxPrograma.Text + ';' + cbxCliente.Text + ';' +
  edtData.Text + ';' + edtDias.Text
);
mmoLicenca.Lines.Add(lChaveValor);
```

- `FormCreate` initializes `edtData.Date := Date` and `cbxPrograma.ItemIndex := 0`.
- `Valida(AIndice)` validates index `1` (`Trim(cbxPrograma.Text) <> ''`), emitting `TALXFuncoes.Aviso('O campo "Programa" deve ser informado!')` and focusing `cbxPrograma` on failure; indices `2`, `3`, and `4` enforce non-empty client, issue date, and validity duration days.
- In `Fontes/AccessUser/src/UPrincipal.pas`, `edtLicencaExit` and `btnLicencaClick` invoke `ExtrairDadosLicenca`, which reverses `TALXFuncoes.Descriptografa` and splits the semicolon-delimited tuple back into program, client, date, and duration fields. `btnConfirmarClick` validates state via `Valida` before committing activation; `InativarLicenca` marks an active license inactive; `LimparCampos` resets all form inputs.

### 2. Multi-Line Codec Transformation (`UCriptografia`)

`TfrmCriptografia` inherits from `TFMaster` and implements symmetric line-by-line batch conversion:
- `btnCriptografarClick`: calls `inherited`, clears `mmoConvertido`, iterates `lIndex := 0` to `mmoConverter.Lines.Count - 1`, and appends `TALXFuncoes.Criptografa(mmoConverter.Lines[lIndex])`.
- `btnDescriptografarClick`: calls `inherited`, clears `mmoConverter`, iterates `lIndex := 0` to `mmoConvertido.Lines.Count - 1`, and appends `TALXFuncoes.Descriptografa(mmoConvertido.Lines[lIndex])`.

### 3. WANT Pre-Build Sanitization, Compilation, and Packaging Pipeline

Every ERP module build defined in `Arquivos auxiliares/want.xml` executes deterministically in six stages:
1. **Version & Timestamp Resolution**: Captures `when` (`yyyy,mm,dd,HH,nn,ss`) and `date.tag` (`ddmmyyyy`). Reads `versao` from `wantconf.ini`, strips ASCII letters `[a-zA-Z]` into `comma.versaoaux`, and replaces `.` with `,` into `comma.versao` for Win32 `VERSIONINFO` resources.
2. **Directory & Flag Setup (`prepare`)**: Creates output directories `${bin}` and `${zipdir}` (preferring `%{OUTPUT}` when set) and imports conditional switches `final`, `noproteq`, `nousers`, and `fortest`.
3. **Design-Time Connection & Flag Stripping (`closedb`, `retirafinal`)**: Edits `Dprincipal.dfm` files (`SAgrTran`, `SAgrTroca`, `SAgrAdap`) to delete `Connected = True`, preventing accidental design-time database connections during startup. Removes hardcoded `{$DEFINE FINAL}` from `defines.inc` so build mode is controlled exclusively by WANT properties.
4. **Compilation (`dcc`)**: Compiles the `.dpr` project with `build="true"`, `optimize="true"`, `hints="false"`, `warnings="false"`, `uselibrarypath="true"` (except `conversor`, which binds explicit `unitpath` and `includepath` from `patternset` `sources`), injecting conditional defines (`FINAL`, `NOPROTEQ`, `NOUSERS`, `FORTEST`, plus `td32="true"` when `fortest` is enabled, and module flags such as `TEF`, `PAF`, `SYNGENTA`, `LOGINMOD`, `EXPORTA`, `BACKUP`, `NAOUSAOPCOES`, `CONFREVENDA`).
5. **Timestamp Normalization (`fde`)**: Invokes `fde ${paramfde_date} <exe_path> ${paramfde_date_aux}` so release binaries carry deterministic modification timestamps matching `wantconf.ini`.
6. **Self-Extracting Packaging**: Compresses compiled executables into 44 date-stamped `.exe` self-extracting archives under `${zipdir}` using 7-Zip flags `a -t7z -sfx7z.sfx -m0=lzma`.

### 4. ALXCompiler Dataset Hooks & Database Utilities

- **Compilation Date Snapshotting (`TdmModulos.GetDadosUltimaCompilacao`)**: Calls `dmModulos.cdsModulos.DisableControls`, iterates from `First` until `Eof`, enters `Edit` mode on each record, and copies `DATE_MOD` -> `DATE_TMP` and `DULT_MOD` -> `DULT_TMP`, preserving pre-build timestamps for delta comparison without triggering visual grid flicker.
- **User Ownership & Defaults**: `TdmBases.cdsBasesBeforePost`, `TdmDiretivas.cdsDiretivasBeforePost`, and `TdmModulos.cdsModulosBeforePost` stamp `CODI_USU` from `ALXCompilerVariaveis` before persisting. `TdmDiretivas.cdsDiretivasNewRecord` defaults `GLOB_DTV := 'N'`.
- **Database Helpers (`TALXCompilerFuncoesDB`)**: Provides centralized Firebird sequence retrieval (`RetornaGenerator`), server clock lookup (`RetornaDataServidor`), schema introspection (`TabelaExiste`, `ExisteRegistroNaTabela`), dynamic SQL execution with optional transaction commit (`ExecutaSQL`), bulk boolean toggling across `TClientDataSet` rows (`MarcarDesmarcarBooleans`), user and config key-value lookups (`RetornaInformacoesUsuario`, `RetornaInformacesConfig` overloaded for string and integer values), library path serialization (`RetornaLibraryPath`), and dense re-indexing after edits or deletions (`AtualizaIndicesLibraryPath`).

### 5. Microsoft Agent Character Lifecycle & Text File Filtering

- **Microsoft Agent (`Fontes/Microsoft Agent/src/UPrincipal.pas`)**: `GetNomeAgente` maps `cbxAgente.ItemIndex` integers `0` through `6` to `'merlin'`, `'peedy'`, `'audie'`, `'genie'`, `'oscar'`, `'robby'`, and `'santa'`. When selection changes (`cbxAgenteSelect`), if `FAgente <> nil`, the controller unloads `lNomeAgenteAnterior` via `Agent1.Characters.Unload` before calling `Agent1.Characters.Load(FNomeAgente, FNomeAgente + ExtensaoAgente)`. Before speaking (`Valida(tvFalar)`), empty `FNomeAgente` triggers `TFuncao.Aviso('Nenhum agente selecionado!')` and shifts focus to `cbxAgente`.
- **Text Filter (`Fontes/TextFilter/src/UPrincipal.pas`)**: `ProcessaArquivoTexto` allocates `Arquivo` and `ArquivoFiltrado` (`TStringList`), verifies `FileExists(edtArquivoOrig.Text)` within a protected `try` block, loads and filters source lines into `ArquivoFiltrado`, writes the filtered file, and frees both lists.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Source | Section or Variable | Purpose and Default Behavior |
| :--- | :--- | :--- |
| `wantconf.ini` (read by `Arquivos auxiliares/want.xml`) | `[dir]`: `bin`, `zip`, `teste`, `HEAD` | Binary output folder, archive folder, test folder, and shared `Componentes` head path |
| `wantconf.ini` | `[date]`: `datahora`, `datahoraaux`, `datazip` | Deterministic binary timestamp arguments passed to `fde` and zip dates |
| `wantconf.ini` | `[info]`: `versao`, `branch` | Semantic version string (converted to comma form for Win32 resources) and VCS branch |
| `wantconf.ini` | `[site]`, `[ftp]`: `host`, `user`, `pass`, `pasta` | Deployment credentials and remote FTP destination folder for release uploads |
| Environment Variables | `OUTPUT`, `final`, `noproteq`, `nousers` | Overrides `${bin}` output path; activates `FINAL`, `NOPROTEQ`, and `NOUSERS` compiler defines |
| `cfg/dbxconnections.ini` | dbExpress named profiles | Connection parameters for Firebird (`'FB'`) and Oracle (`'OC'`) databases |
| `cfg/teste.cfg` | Compiler switches | Local Delphi test compilation options |
| `Arquivos auxiliares/library_want.txt` | Unit search paths | Delphi library paths loaded into IDE or `ALXCompiler` (`RetornaLibraryPath`) |

### Error Handling, Edge Cases, and Encoding Constraints

- **Validation & Modal Warnings**: All VCL forms enforce pre-action validation via `Valida(...)` helpers, displaying localized Portuguese warnings through `TALXFuncoes.Aviso` or `TFuncao.Aviso` and returning input focus to the offending widget instead of raising uncaught exceptions.
- **Character Encoding**: Legacy Delphi 7 and BDS 4 sources and `Arquivos auxiliares/sql/modulos.sql` use single-byte Windows-1252 or ISO-8859-1 encoding (evidenced by stripped accented characters such as `rmazens Gerais`, `Exportao`, and `Patrimnio` in `Arquivos auxiliares/sql/modulos.sql`). Reimplementations must preserve exact string comparison semantics or normalize encodings explicitly during migration.
- **Resource & Control Safety**: Long dataset iterations (`TdmModulos.GetDadosUltimaCompilacao`) wrap UI updates in `try ... finally` with `DisableControls` and `EnableControls`; file processors (`ProcessaArquivoTexto`) guard `TStringList` allocations and check `FileExists` before reading; COM character switches guard `Agent1.Characters.Unload` with `FAgente <> nil`.
- **Duplicate Defines & Mixed Compilers**: `Arquivos auxiliares/want.xml` deliberately compiles `sagrsisfpg` with Delphi 7 while all other ERP targets use BDS 4, and guards against stale `Connected = True` properties in `.dfm` files via `closedb`.

### Deployment & Distribution

Deployment produces standalone Win32 `.exe` binaries stamped with uniform timestamps (`fde`), compressed via 7-Zip LZMA into self-extracting `.exe` packages (`nzip*`), and published to the configured FTP server (`ftphost`, `ftppasta`) and site host (`sitehost`).

## 9. Build, Run, Test, and Reimplementation Guide

### Local Setup and Build Commands

```sh
# 1. Clone and bootstrap submodules plus Git hooks (POSIX shell)
git clone https://github.com/ALX-Legacy/alx-system.git
cd alx-system
sh getting-started.sh

# 2. Seed ERP module catalog in Firebird or Oracle
# Execute Arquivos auxiliares/sql/modulos.sql against target DB

# 3. Compile ERP targets on Windows with WANT, Delphi BDS 4, Delphi 7, 7z, and fde in PATH
want -buildfile "Arquivos auxiliares/want.xml" prepare
want -buildfile "Arquivos auxiliares/want.xml" login
want -buildfile "Arquivos auxiliares/want.xml" build_all
```

### Verification Checklist

No automated unit-test framework is bundled; verification relies on:
1. Database seed validation confirming 35 rows in `MODULO` (`CODI_USU = 21`) and valid Firebird or Oracle connectivity through `cfg/dbxconnections.ini`.
2. Round-trip license validation: generate a key in `AdminAccessUser` (`Programa;Cliente;Data;Dias`), decrypt and verify field extraction in `AccessUser` (`ExtrairDadosLicenca`) and `Cript` (`btnDescriptografarClick`).
3. Clean WANT build pass (`clean_all` followed by target compilation) confirming `Dprincipal.dfm` sanitization (`closedb`), binary timestamp stamping (`fde`), and LZMA self-extracting archive output.

### Ordered Reimplementation Steps

1. **Shared Foundation & Persistence**: Reimplement `ALXFuncoes` (`Criptografa`, `Descriptografa`, `Aviso`), `firstFuncoes` (`RetornaUsuarioLogado`, `RetornaIP`), `TFMaster`, `ALXCompilerVariaveis` (`CODI_USU`), and `TALXCompilerFuncoesDB` backed by Firebird and Oracle drivers configured from `cfg/dbxconnections.ini`.
2. **Data Modules**: Provision the `MODULO`, database, directive, user, and library-path tables (seeded from `Arquivos auxiliares/sql/modulos.sql`) and implement `TdmBases`, `TdmDiretivas`, `TdmModulos`, `TdmCompilacaoRemota`, `TdmExecutar`, `TdmInfoDB`, and `TdmManutDados` with all `BeforePost`, `AfterOpen`, `NewRecord`, and `GetText` invariants.
3. **Build Orchestrator**: Implement the WANT-compatible build pipeline from `Arquivos auxiliares/want.xml`, including `wantconf.ini` parsing, version regex normalization, `.dfm` `Connected = True` stripping, conditional defines, `fde` timestamp stamping, 7-Zip SFX packaging, and FTP upload.
4. **Standalone Utilities**: Implement `AdminAccessUser`, `AccessUser`, `Cript`, `TextFilter`, `Usuário Logado`, and `Microsoft Agent` (substituting modern TTS if Microsoft Agent COM is absent on newer Windows releases) plus the Git and Subversion helper scripts.

### Grounded Source Provenance

- **Inspected Repository Files**: `.gitattributes`, `.gitignore`, `.gitmodules`, `Arquivos auxiliares/library_want.txt`, `Arquivos auxiliares/sql/modulos.sql`, `Arquivos auxiliares/want.xml`, `Documentação/DicasDelphi.chm`, `Documentação/Padrão documentação.txt`, `Documentação/Padrão nomenclatura.txt`, `Documentação/analise.txt`, `Documentação/driver D2007.txt`, `Documentação/dtdelphi28.chm`, `Executáveis/ALXCompiler_SIAGRI_18012012_365.txt`, `Executáveis/ALXCompiler_SIAGRI_24012011_60.txt`, `Executáveis/ALXCompiler_SIAGRI_26122010_90.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_1.txt`, `Executáveis/ALXCompiler_SIAGRI_27122010_90.txt`, `Executáveis/Comandos.txt`, `Executáveis/PromptGIT.bat`, `Executáveis/PromptPatchFileGIT.bat`, `Executáveis/checkoutGIT.bat`, `Executáveis/commitGIT.bat`, `Executáveis/commitSVN.bat`, `Executáveis/diffGIT.bat`, `Executáveis/mergeGIT.bat`, `Executáveis/patchfile.txt`, `Executáveis/pullGIT.bat`, `Executáveis/pushGIT.bat`, `Fontes/AccessUser/src/UPrincipal.pas`, `Fontes/AdminAccessUser/src/UPrincipal.pas`, `Fontes/Compiler/ALXCompiler/src/ALXCompilerFuncoesDB.pas`, `Fontes/Compiler/ALXCompiler/src/ALXCompilerVariaveis.pas`, `Fontes/Compiler/ALXCompiler/src/DBases.pas`, `Fontes/Compiler/ALXCompiler/src/DCompilacaoRemota.pas`, `Fontes/Compiler/ALXCompiler/src/DDiretivas.pas`, `Fontes/Compiler/ALXCompiler/src/DExecutar.pas`, `Fontes/Compiler/ALXCompiler/src/DInfoDB.pas`, `Fontes/Compiler/ALXCompiler/src/DManutDados.pas`, `Fontes/Compiler/ALXCompiler/src/DModulos.pas`, `Fontes/Cript/src/UCriptografia.pas`, `Fontes/Microsoft Agent/src/UPrincipal.pas`, `Fontes/TextFilter/src/UPrincipal.pas`, `Fontes/Usuário Logado/src/UPrincipal.pas`, `LICENSE`, `README.md`, `cfg/dbxconnections.ini`, `cfg/teste.cfg`, `copy-git-hooks.sh`, `getting-started.sh`, `git-submodules-init.sh`, `git-submodules-update.sh`.
- **Inspected Symbols**: `ALXCompilerFuncoesDB`, `TALXCompilerFuncoesDB`, `ALXCompilerVariaveis`, `DBases`, `TdmBases`, `cdsBasesBeforePost`, `cdsBasesTIPO_BASGetText`, `TdmBases.cdsBasesBeforePost`, `TdmBases.cdsBasesTIPO_BASGetText`, `DCompilacaoRemota`, `TdmCompilacaoRemota`, `DDiretivas`, `TdmDiretivas`, `cdsDiretivasAfterOpen`, `cdsDiretivasBeforePost`, `cdsDiretivasNewRecord`, `TdmDiretivas.cdsDiretivasAfterOpen`, `TdmDiretivas.cdsDiretivasBeforePost`, `TdmDiretivas.cdsDiretivasNewRecord`, `DExecutar`, `TdmExecutar`, `DInfoDB`, `TdmInfoDB`, `DManutDados`, `TdmManutDados`, `DModulos`, `TdmModulos`, `cdsModulosAfterOpen`, `cdsModulosBeforePost`, `GetDadosUltimaCompilacao`, `TdmModulos.cdsModulosAfterOpen`, `TdmModulos.cdsModulosBeforePost`, `TdmModulos.GetDadosUltimaCompilacao`, `UCriptografia`, `TfrmCriptografia`, `btnCriptografarClick`, `btnDescriptografarClick`, `TfrmCriptografia.btnCriptografarClick`, `TfrmCriptografia.btnDescriptografarClick`, `TfrmCriptografia.btnSairClick`, `UPrincipal`, `TfrmPrincipal`, `TForm1`, `FormCreate`, `FormDestroy`, `FormKeyDown`, `btnSairClick`, `btnConfirmarClick`, `btnLicencaClick`, `btnGravarClick`, `btnCancelarClick`, `btnTSVN_CFGClick`, `BitBtn1Click`, `BitBtn2Click`, `btnIPClick`, `edtLicencaExit`, `cbxProgramaExit`, `cbxAgenteSelect`, `lkpUsuarioClick`, `lkpLicencaClick`, `ExtrairDadosLicenca`, `InativarLicenca`, `LimparCampos`, `Valida`, `SetValoresPadroes`, `GetNomeAgente`, `ProcessaArquivoTexto`, `TfrmPrincipal.btnConfirmarClick`, `TfrmPrincipal.btnLicencaClick`, `TfrmPrincipal.btnSairClick`, `TfrmPrincipal.cbxProgramaExit`, `TfrmPrincipal.edtLicencaExit`, `TfrmPrincipal.ExtrairDadosLicenca`, `TfrmPrincipal.FormCreate`, `TfrmPrincipal.FormKeyDown`, `TfrmPrincipal.InativarLicenca`, `TfrmPrincipal.LimparCampos`, `TfrmPrincipal.lkpLicencaClick`, `TfrmPrincipal.lkpUsuarioClick`, `TfrmPrincipal.Valida`, `TfrmPrincipal.btnGravarClick`, `TfrmPrincipal.btnCancelarClick`, `TfrmPrincipal.btnTSVN_CFGClick`, `TfrmPrincipal.ProcessaArquivoTexto`, `TfrmPrincipal.BitBtn1Click`, `TfrmPrincipal.btnIPClick`, `TForm1.BitBtn2Click`, `TForm1.cbxAgenteSelect`, `TForm1.FormCreate`, `TForm1.FormDestroy`, `TForm1.GetNomeAgente`, `TForm1.SetValoresPadroes`, `TForm1.Valida`.