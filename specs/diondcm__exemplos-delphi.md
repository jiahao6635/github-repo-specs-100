# diondcm/exemplos-delphi — Reimplementation Specification

- **Rank**: 54
- **Repository**: `diondcm/exemplos-delphi`
- **URL**: https://github.com/diondcm/exemplos-delphi
- **Commit / Snapshot**: `16b4d195981e5f3161d0a2c62f778bec5ba9f3d4` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

The `exemplos-delphi` repository is a multi-project educational and reference collection of Object Pascal (Delphi) applications, reusable VCL components, relational database schemas, reporting templates, and a companion Angular charting frontend ("Exemplos de Delphi - randômicos ou de treinamentos", MIT licensed via `LICENSE`). It demonstrates progressive Delphi engineering topics across Windows VCL desktop apps, FireMonkey (FMX) Android, iOS, and macOS projects, multithreading concurrency patterns, custom IDE design-time component authoring, DataSnap client-server integration, Firebird SQL modeling, and REST JSON ingestion.

**Core Capabilities**:
- **Multithreading VCL Suite**: Interactive desktop launcher demonstrating serialized background worker queues, asynchronous ERP data loading (REST JSON plus SQL datasets), synchronized UI progress updates, atomic counters, and cross-thread exception handling.
- **Custom VCL Component Package (`Alunos2020`)**: Reusable data-aware date picker (`TDBDateTimePiker`), mandatory-field validation panel (`TPanelObrigatorio`), custom Object Inspector property and component editors, and a frameless modal About dialog.
- **Training Modules and Data Assets**: Chapter-organized VCL and FMX samples, Firebird DDL scripts, XML and JSON fixtures, FastReport `.fr3` templates, and an Angular 6 plus Chart.js results dashboard (`ngchart`).

**Explicit Scope and Non-Goals**:
- Reimplementation targets clean behavioral parity across the inspectable core subsystems (multithreading VCL suite, custom VCL component package, Firebird schemas, data fixtures, and Angular charting package scaffold).
- Production authentication, multi-tenant persistence, automated deployment pipelines, and proprietary third-party VCL licensing are outside repository scope.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans a primary Object Pascal (Delphi) ecosystem (~37.67 MB across 732 Pascal files), Firebird SQL scripts, XML and JSON data fixtures, FastReport report definitions, and an Angular 6 TypeScript web workspace. Source idioms indicate Delphi 10.1 Berlin (`DebugRemoto.Berlin.dres`) through Delphi 10.3 Rio or newer (inline variable declaration `var lfrm : TFrmSobre := TfrmSobre.Create(nil);` in `Capitulo9/4.3.Componentes/Source/Classe.Editor.Propriedade.pas`).

| Layer | Technology or Package | Version or Constraint | Manifest or Source |
| :--- | :--- | :--- | :--- |
| Primary Language | Object Pascal (Delphi VCL and FMX) | Delphi 10.3 Rio+ (inline `var`) | `MT/ExemploThreadsVCL.dproj`, `DebugRemoto.Berlin.dres` |
| Delphi Standard RTL | `System.Classes`, `System.Generics.Collections`, `System.SyncObjs`, `REST.Json` | Bundled with RAD Studio | `MT/Classe.ExecutorTh.pas`, `MT/Data.Tela.ERP.pas` |
| Delphi IDE Design API | `DesignIntf`, `DesignEditors` (`TStringProperty`, `TComponentEditor`) | Design-time BPL package | `Capitulo9/4.3.Componentes/Source/Registra.Classe.DBTimePicker.pas` |
| Database Engine | Firebird SQL (`page_size 8192`, sequences) | Firebird 2.5 or 3.0+ | `SQLite/banco_fb.sql`, `Capitulo3/4.Framework/DB/Scripts.sql`, `Capitulo7/2.5.Framework/SQL/scripts.sql` |
| Reporting | FastReport templates (`.fr3`) | FastReport VCL | `Reports/0.fr3`, `Reports/100.fr3` |
| Web Frontend Runtime | Angular 6 core suite (`animations`, `common`, `compiler`, `core`, `forms`, `http`, `platform-browser`, `platform-browser-dynamic`, `router`) | `^6.1.0` | `ML/Resultados/resultados-app/package.json` |
| Web UI and Charts | `bootstrap`, `chart.js`, `ng2-charts`, `rxjs`, `zone.js`, `core-js` | `^4.1.3`, `^2.7.2`, `^1.6.0`, `~6.2.0`, `~0.8.26`, `^2.5.4` | `ML/Resultados/resultados-app/package.json` |
| Web Toolchain | Angular CLI (`~6.2.3`), `build-angular` (`~0.8.0`), TypeScript (`~2.9.2`), `tslint` (`~5.11.0`), `codelyzer` (`~4.3.0`) | Node 8+ (`node` types `~8.9.4`) | `ML/Resultados/resultados-app/package.json`, `ML/Resultados/resultados-app/tsconfig.json` |
| Web Test Stack | `karma` (`~3.0.0`), `jasmine-core` (`~2.99.1`), `protractor` (`~5.4.0`), `ts-node` (`~7.0.0`) | Dev dependencies | `ML/Resultados/resultados-app/package.json` |

## 3. Architecture, Directory Layout, and Module Structure

The repository is organized as independent pedagogical sub-projects rather than a monolithic executable. Each subsystem compiles standalone in RAD Studio (for Delphi projects) or Angular CLI (for the charting web project).

| Subsystem | Inspected Paths | Primary Symbols and Responsibility |
| :--- | :--- | :--- |
| Multithreading VCL App | `MT/ExemploThreadsVCL.dpr`, `MT/ExemploThreadsVCL.dproj`, `MT/ExemploThreadsVCL.res`, `MT/Form.Menu.Threads.pas`, `MT/Form.Menu.Threads.dfm` | VCL entry executable and hub form `TfrmMenu` launching four multithreading demonstrations |
| Async Worker Queue | `MT/Classe.ExecutorTh.pas` | Singleton FIFO background executor (`TExecutor`, `TThreadExecutor`, `TListaMetodos`, `TMetodo`) decoupling work from the UI thread |
| ERP Data and REST | `MT/Data.Tela.ERP.pas`, `MT/Data.Tela.ERP.dfm`, `MT/Form.Tela.ERP.pas`, `MT/Form.Tela.ERP.dfm`, `MT/Classe.Cotacao.pas` | `TdmdTelaERP` loading SQL datasets and REST JSON quotes into `TCotacao` and `TValor` models for `TfrmTelaERP` |
| Thread UI and Sync Demos | `MT/Form.Mensagens.pas`, `MT/Form.Mensagens.dfm`, `MT/Form.Sync.pas`, `MT/Form.Sync.dfm`, `MT/Form.Externos.pas`, `MT/Form.Externos.dfm` | `TfrmMensagens` dynamic label concurrency; `TfrmSyncWays` interlocked, critical-section, and error-handling demos; `TfrmExternos` external worker form |
| Custom VCL Components | `Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas`, `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | Data-aware `TDBDateTimePiker` and dataset-validating container `TCustomPanelObrigatorio`, `TPanelObrigatorio`, `TEditConfig`, `TListaControles` |
| IDE Design Editors | `Capitulo9/4.3.Componentes/Source/Classe.Editor.Propriedade.pas`, `Capitulo9/4.3.Componentes/Source/Form.Sobre.pas`, `Capitulo9/4.3.Componentes/Source/Registra.Classe.DBTimePicker.pas`, `Capitulo9/4.3.Componentes/Source/Registra.Panel.Obrigatorio.pas` | Object Inspector `TShowAbout`, designer popup `TEditorMenu`, modal `TfrmSobre`, and `Alunos2020` palette registration |
| SQL Schemas and Fixtures | `SQLite/banco_fb.sql`, `Capitulo3/4.Framework/DB/Scripts.sql`, `Capitulo7/2.5.Framework/SQL/scripts.sql`, `Capitulo7/market-price.json`, `SQLite/biolife.xml`, `SQLite/country.xml`, `SQLite/countryList.xml`, `SQLite/crosstest.xml`, `SQLite/customer.xml`, `SQLite/items.xml`, `SQLite/orders.xml`, `SQLite/parts.xml`, `SQLite/vendors.xml`, `Capitulo4/Essentials.7/TableCountry.xml` | Firebird relational schemas, UTF-8 XML sample datasets, and daily BTC USD price time-series JSON |
| Chapter 1–8 Samples | `Capitulo1/1.Parametros/Form.Principal.pas`, `Capitulo1/2.CDS/Classe.Livro.pas`, `Capitulo2/1.HelloWorld/Form.Frames.pas`, `Capitulo2/2.MultiView/Form.Layout1.pas`, `Capitulo2/3.Forms&Mobile/Form.Acelerometro.pas`, `Capitulo2/4.ClientServer/Client/Classe.Custom.Adapter.pas`, `Capitulo3/1.DS.Exemplo2/Client/ClientClassesUnit1.pas`, `Capitulo3/1.OOP/Classe.Veiculo.pas` | Foundations covering parameters, `TClientDataSet`, frames, MultiView, accelerometer sensors, custom client-server adapters, DataSnap proxy classes, and OOP inheritance |
| Mobile Manifests and Apple Templates | `Capitulo2/1.HelloWorld/AndroidManifest.template.xml`, `Capitulo2/3.Forms&Mobile/AndroidManifest.template.xml`, `Capitulo3/Android.1.HelloWorld/AndroidManifest.template.xml`, `Capitulo3/Android.2.Tabs/AndroidManifest.template.xml`, `Capitulo3/Android.3.Forms/AndroidManifest.template.xml`, `Capitulo3/Android.4.MultiView/AndroidManifest.template.xml`, `Capitulo3/Android.5.ListViewWS/AndroidManifest.template.xml`, `Capitulo3/Android.6.LocalDB/AndroidManifest.template.xml`, `Capitulo4/6.1.Forms/AndroidManifest.template.xml`, `Capitulo4/6.2.RestAndImages/AndroidManifest.template.xml`, `Capitulo7/6.2.Gerais/AndroidManifest.template.xml`, `Capitulo7/6.3.Notification/AndroidManifest.template.xml`, `Capitulo8/6.1.Arquitetura/AndroidManifest.template.xml`, `Capitulo5/ipv6/Entitlement.TemplateOSX32.xml`, `Capitulo5/ipv6/Entitlement.TemplateiOS.xml`, `Capitulo5/ipv6/info.plist.TemplateOSX.xml`, `Capitulo5/ipv6/info.plist.TemplateiOS.xml` | FMX Android deployment manifests and macOS and iOS IPv6 entitlement and `Info.plist` templates |
| Web Dashboard and Assets | `ML/Resultados/resultados-app/package.json`, `ML/Resultados/resultados-app/tsconfig.json`, `Reports/0.fr3`, `Reports/01.fr3`, `Reports/1.fr3`, `Reports/10.FR3`, `Reports/100.fr3`, `Arqs/LinksUteis.txt`, `Feliz/Exemplos.txt`, `Panambi/Exemplos.txt`, `README.md`, `.gitignore` | Angular 6 Chart.js app (`ngchart`), FastReport templates, and training references |

## 4. Entry Points and Execution Flow

### 4.1 VCL Multithreading Application (`MT/ExemploThreadsVCL.dpr`)
1. **Startup**: `MT/ExemploThreadsVCL.dpr` initializes the VCL `Application`, creates the primary menu form `frmMenu: TfrmMenu` (`MT/Form.Menu.Threads.pas`), and enters the Windows message loop (`Application.Run`).
2. **Navigation Dispatch**: User clicks on `TfrmMenu` instantiate child forms owned by `Self` and invoke `.Show`:
   - `TfrmMenu.ButtonMessagesClick` opens `TfrmMensagens` (`MT/Form.Mensagens.pas`).
   - `TfrmMenu.ButtonSerealizeClick` executes `TfrmSyncWays.Create(Self).Show` (`MT/Form.Sync.pas`).
   - `TfrmMenu.ButtonTelaERPClick` executes `TfrmTelaERP.Create(Self).Show` (`MT/Form.Tela.ERP.pas`), backed by `TdmdTelaERP` (`MT/Data.Tela.ERP.pas`).
   - `TfrmMenu.ButtonExternasClick` opens `TfrmExternos` (`MT/Form.Externos.pas`).
3. **Background Execution Flow**: When ERP or worker tasks enqueue a `TMetodo` via `TExecutor.AddMetodo` (`MT/Classe.ExecutorTh.pas`), `TExecutor` lazily spawns `TThreadExecutor` (`FTh`), which polls `TExecutor.GetListaMetodos`, dequeues the head item, invokes `Executar`, and dispatches `RetornoOk` or `RetornoErro`. At process exit, `TExecutor.Destroy` (class destructor) shuts down `FTh` and releases `FListaMetodos`.

### 4.2 Design-Time Component Package Registration
When installed as a Delphi design-time BPL package:
- `Registra.Classe.DBTimePicker.register` (`Capitulo9/4.3.Componentes/Source/Registra.Classe.DBTimePicker.pas`) registers `TDBDateTimePiker` on palette page `'Alunos2020'`, binds `TEditorMenu` as its `TComponentEditor`, and binds `TShowAbout` to its published string property `'Sobre'`.
- `Registra.Panel.Obrigatorio.Register` (`Capitulo9/4.3.Componentes/Source/Registra.Panel.Obrigatorio.pas`) registers `TPanelObrigatorio` on palette page `'Alunos2020'`.
- At runtime inside any host VCL form, `TDBDateTimePiker` binds via `DataSource` and `DataField`, while `TPanelObrigatorio.SetDataSource` intercepts `TDataSet.BeforePost` with `TCustomPanelObrigatorio.OnBeforePostDts`.

### 4.3 Angular Results Frontend
`ML/Resultados/resultados-app/package.json` exposes Angular CLI lifecycle scripts (`start`, `build`, `test`, `lint`, `e2e`) serving the `ngchart` single-page visualization application compiled via `ML/Resultados/resultados-app/tsconfig.json`.

## 5. Core Data Models, Schemas, and State

### 5.1 Relational Database Schemas (Firebird SQL)

Three Firebird DDL scripts define domain tables across training chapters:

```sql
-- SQLite/banco_fb.sql (Orders and Line Items)
CREATE TABLE ORDERS (
  ORDERNO INTEGER NOT NULL PRIMARY KEY, CUSTNO INTEGER,
  SALEDATE TIMESTAMP, SHIPDATE TIMESTAMP, EMPNO INTEGER,
  SHIPTOCONTACT VARCHAR(40), SHIPTOADDR1 VARCHAR(40), SHIPTOADDR2 VARCHAR(40),
  SHIPTOCITY VARCHAR(40), SHIPTOSTATE VARCHAR(40), SHIPTOZIP VARCHAR(40),
  SHIPTOCOUNTRY VARCHAR(40), SHIPTOPHONE VARCHAR(40), SHIPVIA VARCHAR(40),
  PO VARCHAR(40), TERMS VARCHAR(40), PAYMENTMETHOD VARCHAR(40),
  ITEMSTOTAL NUMERIC(12,2), TAXRATE NUMERIC(12,2),
  FREIGHT NUMERIC(12,2), AMOUNTPAID NUMERIC(12,2)
);
CREATE TABLE ITEMS (
  ORDERNO INTEGER NOT NULL, ITEMNO INTEGER NOT NULL, PARTNO INTEGER,
  QTY INTEGER, DISCOUNT NUMERIC(12,2),
  CONSTRAINT PK_ITEMS PRIMARY KEY (ITEMNO, ORDERNO)
);
```

```sql
-- Capitulo3/4.Framework/DB/Scripts.sql
CREATE TABLE CATEGORIA (ID INT PRIMARY KEY, DESCRICAO VARCHAR(100));
CREATE TABLE PRODUTO (
  ID INT PRIMARY KEY, DESCRICAO VARCHAR(100) NOT NULL, ID_CATEGORIA INT,
  CONSTRAINT FK_PRODUTO_CATEGORIA FOREIGN KEY (ID_CATEGORIA) REFERENCES CATEGORIA(ID)
);

-- Capitulo7/2.5.Framework/SQL/scripts.sql (Sequences initialized at 0)
CREATE TABLE CLIENTE (
  ID_CLIENTE INTEGER NOT NULL, CODIGO INTEGER, NOME VARCHAR(200),
  DATA_CADASTRO TIMESTAMP, SALDO_DISPONIVEL NUMERIC(15,2)
);
CREATE SEQUENCE GEN_CLIENTE;
CREATE TABLE PEDIDOS (
  ID_PEDIDO INTEGER NOT NULL, ID_CLIENTE INTEGER, DATA_CADASTRO TIMESTAMP,
  VALOR_TOTAL NUMERIC(15,2), QTD_ITENS INTEGER
);
CREATE SEQUENCE GEN_PEDIDOS;
```

**Schema Invariants**:
- `SQLite/banco_fb.sql` declares `PRIMARY KEY (ORDERNO)` on `ORDERS` and composite `PK_ITEMS (ITEMNO, ORDERNO)` on `ITEMS`, without a foreign-key constraint enforcing `ITEMS.ORDERNO -> ORDERS.ORDERNO`.
- `Capitulo3/4.Framework/DB/Scripts.sql` enforces referential integrity via `FK_PRODUTO_CATEGORIA` and `DESCRICAO NOT NULL` on `PRODUTO`.
- `Capitulo7/2.5.Framework/SQL/scripts.sql` omits explicit `PRIMARY KEY` and `FOREIGN KEY` constraints in DDL, relying on application code to populate `ID_CLIENTE` and `ID_PEDIDO` via `GEN_CLIENTE` and `GEN_PEDIDOS`.

### 5.2 Object Pascal Domain and Component State Models

| Type | Source Unit | Fields, Properties, and Invariants |
| :--- | :--- | :--- |
| `TMetodo` | `MT/Classe.ExecutorTh.pas` | Wraps three anonymous procedures: `Executar: TProc`, `RetornoOk: TProc`, `RetornoErro: TProc`; constructed atomically via `TMetodo.Create` |
| `TExecutor` | `MT/Classe.ExecutorTh.pas` | Class-level singleton state: `FListaMetodos: TListaMetodos` (`TList<TMetodo>`) and `FTh: TThreadExecutor`; lazily instantiated on first access and destroyed by `TExecutor.Destroy` |
| `TCotacao`, `TValor` | `MT/Classe.Cotacao.pas` | JSON DTO classes hydrated via `TJson.JsonToObject<TCotacao>(RESTResponse1.Content)` and iterated into `TdmdTelaERP.memCotacao` |
| `TDBDateTimePiker` | `Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas` | Subclass of `TDateTimePicker`; owns internal `TFieldDataLink`; publishes `DataSource: TDataSource`, `DataField: string`, `Sobre: string` |
| `TEditConfig` | `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | Subclass of `TComponent` storing `TDBEdit` visual styling (`BevelInner`, `BevelOuter`, `BevelKind`, `BevelWidth`, `Color`) for required-field highlighting and restoration |
| `TCustomPanelObrigatorio`, `TPanelObrigatorio` | `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | Subclass of `TCustomPanel`; holds `Ativo: Boolean`, `DataSource: TDataSource`, `Mensagem: string`, `DesenhaObrigatorios: Boolean`, `ConfigEditObrigatorio: TEditConfig`, `ConfiguraTabOrder: Boolean`, `OnNotifica: TNotificaPanel` |

### 5.3 JSON and XML Data Fixtures
- **`Capitulo7/market-price.json`**: Schema `{ status: string, name: string, unit: string, period: string, description: string, values: Array<{ x: int64, y: float64 }> }`, holding 365 daily Bitcoin USD averages from Unix epoch `1499385600` (`2491.201214285714`) to `1530835200` (`6569.496153846154`), stepping strictly by 86,400 seconds.
- **XML Fixtures**: `SQLite/biolife.xml`, `SQLite/country.xml`, `SQLite/countryList.xml`, `SQLite/crosstest.xml`, `SQLite/customer.xml`, `SQLite/items.xml`, `SQLite/orders.xml`, `SQLite/parts.xml`, `SQLite/vendors.xml`, and `Capitulo4/Essentials.7/TableCountry.xml` store UTF-8 XML sample tables (`<?xml version="1.0" encoding="utf-8"?>`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 Component and Library Public API Contracts

| Symbol | File | Exact Signature | Contract |
| :--- | :--- | :--- | :--- |
| `TExecutor.AddMetodo` | `MT/Classe.ExecutorTh.pas` | `class procedure AddMetodo(pMetodo: TMetodo)` | Lazily starts `FTh` and appends `pMetodo` to the FIFO queue |
| `TExecutor.GetListaMetodos` | `MT/Classe.ExecutorTh.pas` | `class function GetListaMetodos: TListaMetodos` | Returns singleton queue instance, allocating if unassigned |
| `TMetodo.Create` | `MT/Classe.ExecutorTh.pas` | `constructor Create(const pExecutar, pRetornoOk, pRetornoErro: TProc)` | Binds execution body, success callback, and error callback |
| `TdmdTelaERP.CarregaCotacoes` | `MT/Data.Tela.ERP.pas` | `procedure CarregaCotacoes` | Calls `RESTRequest.Execute`, parses `TCotacao`, populates `memCotacao` |
| `TdmdTelaERP.CarregaClientes` | `MT/Data.Tela.ERP.pas` | `procedure CarregaClientes` | Closes and reopens `qryCliente` |
| `TdmdTelaERP.CarregaProjetos` | `MT/Data.Tela.ERP.pas` | `procedure CarregaProjetos` | Reloads project records dataset |
| `TdmdTelaERP.CarregaCompras` | `MT/Data.Tela.ERP.pas` | `procedure CarregaCompras` | Closes `qryCompras` (source bug: calls `Close` twice instead of `Open`) |
| `TDBDateTimePiker` | `Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas` | `IsVaslidDataLink: Boolean; CheckValidDate(Date: TDate)` | Validates active field binding and date range |
| `TCustomPanelObrigatorio.ValidaObrigatorios` | `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | `function ValidaObrigatorios: string` | Scans mandatory controls, applies highlight styles, returns aggregated error text |
| `TCustomPanelObrigatorio.DoConfiguraTabOrder` | `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | `procedure DoConfiguraTabOrder(pListaNaoPreenchidos: TListaControles = nil)` | Reassigns child `TabOrder`, optionally prioritizing missing fields |
| `TEditConfig.PreencheProps` | `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` | `procedure PreencheProps(pBevelInner, pBevelOuter: TBevelCut; pBevelKind: TBevelKind; pBevelWidth: TBevelWidth; pColor: TColor)` | Updates highlight bevel and color attributes |

### 6.2 IDE Design-Time Hooks and UI Interactions
- **Object Inspector (`TShowAbout`)**: `GetAttributes` returns `[paDialog]`; clicking the `Sobre` ellipsis invokes `Edit`, displaying `TfrmSobre` modally.
- **Form Designer Context Menu (`TEditorMenu`)**: `GetVerbCount` returns `1`; `GetVerb(0)` returns `'Sobre o DBDateTimePicker'`; `ExecuteVerb(0)` shows `TfrmSobre` modally.
- **Modal Dialog (`TfrmSobre`)**: Dismisses on `VK_RETURN`, `VK_ESCAPE` (`FormKeyDown`), or logo double-click (`ImageLogoDblClick`); supports borderless window drag on left mouse press (`ImageLogoMouseDown`) via `ReleaseCapture` and `Perform(WM_SYSCOMMAND, $F012, 0)`.

### 6.3 REST Client and Angular CLI Interfaces
- **External REST Quotation Client (`MT/Data.Tela.ERP.pas`)**: Uses Delphi `TRESTRequest` (`RESTRequest`) and `TRESTResponse` (`RESTResponse1`) executing an HTTP GET request (for example `GET https://api.example.com/cotacao`) returning JSON deserializable by `TJson.JsonToObject<TCotacao>`.
- **Angular CLI Commands (`ML/Resultados/resultados-app/package.json`)**:

| Command | Script Mapping | Purpose |
| :--- | :--- | :--- |
| `npm start` | `ng serve` | Starts local Angular dev server (default `http://localhost:4200`) |
| `npm run build` | `ng build` | Compiles TypeScript (`es5` target, source maps) into the output directory |
| `npm test` | `ng test` | Executes Jasmine unit tests in Chrome via Karma |
| `npm run lint` | `ng lint` | Runs TSLint and Codelyzer static analysis |
| `npm run e2e` | `ng e2e` | Runs Protractor end-to-end tests |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Serialized Background Worker Queue (`MT/Classe.ExecutorTh.pas`)
`TExecutor` implements a single-worker asynchronous FIFO dispatcher so callers offload blocking database or REST I-O without creating unbounded OS threads:

```pascal
procedure TThreadExecutor.Execute;
var
  lMetodo: TMetodo;
begin
  while not Terminated do
  begin
    lMetodo := nil;
    if TExecutor.GetListaMetodos.Count > 0 then
    begin
      lMetodo := TExecutor.GetListaMetodos.First;
      TExecutor.GetListaMetodos.Remove(lMetodo);
    end;
    if Assigned(lMetodo) then
    try
      try
        if Assigned(lMetodo.Executar) then lMetodo.Executar;
        if Assigned(lMetodo.RetornoOk) then TThread.Synchronize(nil, lMetodo.RetornoOk);
      except
        if Assigned(lMetodo.RetornoErro) then TThread.Synchronize(nil, lMetodo.RetornoErro);
      end;
    finally
      lMetodo.Free;
    end;
  end;
end;
```

**Behavioral Rules**:
- Callers construct `TMetodo.Create(ExecProc, OkProc, ErrProc)` and pass ownership to `TExecutor.AddMetodo`.
- `AddMetodo` checks `not Assigned(FTh)`, creates and starts `TThreadExecutor`, and appends the task.
- Because the original `Execute` loop polls `TList<TMetodo>` without synchronization or sleep, a reimplementation should guard queue mutations with `TCriticalSection` or `TMonitor` and wait on a `TEvent` (signaled in `AddMetodo` and `Destroy`) to eliminate both data races and busy-wait CPU burn.

### 7.2 ERP Asynchronous Quotation Loading (`MT/Data.Tela.ERP.pas`)
`TdmdTelaERP.CarregaCotacoes` executes four deterministic steps:
1. Suspend data-bound visual refreshes with `memCotacao.DisableControls` (protecting re-enable in `try..finally` in a clean reimplementation).
2. Ensure the in-memory table is active via `memCotacao.Open`.
3. Execute `RESTRequest.Execute` synchronously (intended to run on a worker thread via `TExecutor`) and deserialize `lCotacao := TJson.JsonToObject<TCotacao>(RESTResponse1.Content)`.
4. If `Assigned(lCotacao)`, iterate its `TValor` items, append rows into `memCotacao`, free `lCotacao`, and call `memCotacao.EnableControls`.

### 7.3 Two-Way Data Binding in `TDBDateTimePiker`
`Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas` bridges VCL `TDateTimePicker` with `TFieldDataLink`:
- **`Create` and `Destroy`**: Allocates `FDataLink := TFieldDataLink.Create`, assigns `FDataLink.Control := Self`, binds `FDataLink.OnDataChange := DoDataChange`, `FDataLink.OnUpdateData := DoUpdateData`, and binds `Self.OnChange := DoChangeValue`; frees `FDataLink` on destruction.
- **`IsVaslidDataLink`**: Returns `True` only when `Assigned(FDataLink)`, `Assigned(FDataLink.DataSource)`, `Assigned(FDataLink.DataSet)`, `FDataLink.DataSet.Active`, and `Assigned(FDataLink.Field)`.
- **`DoDataChange`**: When `IsVaslidDataLink` is true, copies `FDataLink.Field.AsDateTime` into the picker `DateTime` (guarding null values via `CheckValidDate`).
- **`DoChangeValue`**: When the user changes the picker date, invokes `FDataLink.Edit` and `FDataLink.Modified` so the dataset enters edit state and flags pending changes.
- **`DoUpdateData`**: Triggered by dataset post; writes `Self.DateTime` back to `FDataLink.Field.AsDateTime`.

### 7.4 Mandatory-Field Validation Panel (`TPanelObrigatorio`)
`Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas` enforces required fields transparently at dataset post time:

```pascal
procedure TCustomPanelObrigatorio.OnBeforePostDts(DataSet: TDataSet);
var
  lMsg: string;
begin
  if FAtivo then
  begin
    lMsg := ValidaObrigatorios;
    if lMsg <> '' then
    begin
      if Assigned(FNotifica) then FNotifica(Self, lMsg)
      else raise Exception.Create(GetMensagem + sLineBreak + lMsg);
      Abort;
    end;
  end;
  { Chain previous TDataSet.BeforePost handler if preserved }
end;
```

- **`SetDataSource`**: Detaches any prior hook, stores `FDataSource := Value`, and attaches `OnBeforePostDts` to `DataSource.DataSet.BeforePost`.
- **`ValidaObrigatorios`**: Enumerates child `TDBEdit` controls owned or parented by the panel. For each control bound to a `TField` with `Required = True`:
  - If empty or null, records the field label, adds the control to a `TListaControles` list of missing inputs, and applies `ConfigEditObrigatorio` bevel and color properties when `DesenhaObrigatorios` is true (capturing original styling via `TEditConfig.Create(Control)` beforehand).
  - If populated, restores original styling.
  - When `ConfiguraTabOrder` is true, calls `DoConfiguraTabOrder(lListaNaoPreenchidos)` to sort child controls top-to-bottom and left-to-right, focusing or prioritizing missing inputs first.

### 7.5 Concurrency, Messages, and Synchronization Demos
- **`TfrmMensagens` (`MT/Form.Mensagens.pas`)**: `CriaLabel` instantiates bold 10pt `TLabel` controls (`Caption := '0'`, `AlignWithMargins := True`, `Parent := FlowPanelLabels`, owner `Self`). `ButtonExecutarClick` runs loops synchronously (demonstrating UI freeze); `ButtonExecutarThClick` spawns worker threads per `EditQtdTh` updating each `TLabel` via thread-safe VCL messaging; `ButtonLimparClick` destroys generated labels.
- **`TfrmSyncWays` (`MT/Form.Sync.pas`)**: `ButtonInterlockClick` showcases `TInterlocked` atomic increments; `ButtonErrosClick` sets `ButtonErrosTentaTrat.Visible := True` and spawns 5 `TThread.CreateAnonymousThread` tasks throwing unhandled exceptions; `ButtonErrosTentaTratClick` wraps anonymous thread bodies in `try..except` and marshals errors to the main thread; `ButtonCriticalSecClick` notes that `TCriticalSection` locking is demonstrated in `ServerMethodsCotacao`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Parameter or Artifact | Location | Default or Observed Value | Notes |
| :--- | :--- | :--- | :--- |
| Firebird DB Credentials | `SQLite/banco_fb.sql`, `Capitulo3/4.Framework/DB/Scripts.sql` | User `'SYSDBA'`, password `'masterkey'`, `page_size 8192` | Hardcoded Windows `.fdb` paths must be externalized to INI or env config on reimplementation |
| Firebird Sequences | `Capitulo7/2.5.Framework/SQL/scripts.sql` | `GEN_CLIENTE = 0`, `GEN_PEDIDOS = 0` | Reset via `ALTER SEQUENCE ... RESTART WITH 0` |
| Delphi Palette Category | `Capitulo9/4.3.Componentes/Source/Registra.Classe.DBTimePicker.pas`, `Capitulo9/4.3.Componentes/Source/Registra.Panel.Obrigatorio.pas` | `'Alunos2020'` | Component palette tab for both custom controls |
| TypeScript Compiler | `ML/Resultados/resultados-app/tsconfig.json` | `target: "es5"`, `module: "es2015"`, `lib: ["es2017", "dom"]`, `sourceMap: true`, `experimentalDecorators: true` | `compileOnSave: false`, `declaration: false` |
| Mobile Entitlements and Manifests | `Capitulo5/ipv6/Entitlement.TemplateiOS.xml`, `Capitulo5/ipv6/info.plist.TemplateiOS.xml`, `Capitulo2/1.HelloWorld/AndroidManifest.template.xml` | Standard RAD Studio FMX template placeholders | Processed by MSBuild during Android, iOS, and macOS packaging |

### 8.2 Error Taxonomy and Known Source Defects

| Category | Observed Location | Behavior and Reimplementation Remediation |
| :--- | :--- | :--- |
| Dataset Open Bug | `MT/Data.Tela.ERP.pas` (`TdmdTelaERP.CarregaCompras`) | Calls `qryCompras.Close` twice and never calls `qryCompras.Open`; fix second call to `qryCompras.Open` unless exact bug parity is required |
| Unsynchronized Queue | `MT/Classe.ExecutorTh.pas` (`TThreadExecutor.Execute`) | Mutates `TList<TMetodo>` across main and worker threads without locks and busy-spins while empty; guard with `TCriticalSection` plus `TEvent` |
| Unhandled Worker Exceptions | `MT/Form.Sync.pas` (`TfrmSyncWays.ButtonErrosClick`) | Intentional demo: exceptions escaping `TThread.CreateAnonymousThread` terminate the worker silently or surface via `FatalException`; always catch inside `Execute` and forward via `TThread.Queue` |
| Null Date Validation | `Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas` (`CheckValidDate`) | Overridden to avoid VCL `ECommonCalendarError` when a bound database field is null or zero |
| `DisableControls` Leak | `MT/Data.Tela.ERP.pas` (`TdmdTelaERP.CarregaCotacoes`) | Wrap `RESTRequest.Execute` and JSON iteration in `try..finally memCotacao.EnableControls` so network failures do not leave grids frozen |
| Spelling Fidelity | `Classe.DBDateTimePicker.pas`, `Form.Menu.Threads.pas` | Preserve exact identifiers `TDBDateTimePiker`, `IsVaslidDataLink`, `ButtonSerealizeClick`, and lowercase `register` in `Registra.Classe.DBTimePicker.pas` for binary and DFM compatibility |

### 8.3 Deployment Targets
- **Windows Desktop**: Compile `MT/ExemploThreadsVCL.dproj` to Win32 or Win64 `.exe` alongside Firebird client DLLs and FastReport `.fr3` templates (`Reports/0.fr3` through `Reports/100.fr3`).
- **RAD Studio IDE Extension**: Compile the custom units in `Capitulo9` into a design-time and runtime `.bpl` package and install into the IDE.
- **Mobile and Apple**: Deploy FMX projects using the chapter `AndroidManifest.template.xml` and `Capitulo5/ipv6` entitlement and plist templates; remote debug via `DebugRemoto.Berlin.dres`.
- **Web Dashboard**: Build static bundle from `ML/Resultados/resultados-app/package.json` via `npm run build`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands

```text
# 1. Initialize Firebird schemas (isql-fb)
isql -i SQLite/banco_fb.sql
isql -i Capitulo3/4.Framework/DB/Scripts.sql
isql -i Capitulo7/2.5.Framework/SQL/scripts.sql

# 2. Build VCL Multithreading Demo (RAD Studio MSBuild prompt)
msbuild MT/ExemploThreadsVCL.dproj /t:Build /p:Config=Debug /p:Platform=Win32

# 3. Install, run, lint, and test Angular dashboard (inside resultados-app)
npm install
npm start
npm run lint
npm test
npm run e2e
```

### 9.2 Ordered Reimplementation Steps
1. **Provision Database and Fixtures**: Execute the Firebird DDL scripts (updating hardcoded Windows `.fdb` paths to environment-appropriate paths), load XML datasets (`SQLite/orders.xml`, `SQLite/items.xml`, `SQLite/customer.xml`, `SQLite/country.xml`), and host `Capitulo7/market-price.json` for chart testing.
2. **Build the Async Worker Infrastructure**: Implement `MT/Classe.ExecutorTh.pas` (`TMetodo`, `TListaMetodos`, `TThreadExecutor`, `TExecutor`) with thread-safe FIFO queuing, event-driven wakeups, and graceful `class destructor Destroy` shutdown.
3. **Implement ERP Data Layer and Quotation DTOs**: Implement `TCotacao` and `TValor` (`MT/Classe.Cotacao.pas`) and `TdmdTelaERP` (`MT/Data.Tela.ERP.pas`), wiring `RESTRequest` JSON parsing into `memCotacao` and fixing `CarregaCompras` to reopen `qryCompras`.
4. **Build Multithreading VCL Forms**: Implement `TfrmMenu`, `TfrmMensagens`, `TfrmSyncWays`, `TfrmTelaERP`, and `TfrmExternos` along with their `.dfm` layouts and `MT/ExemploThreadsVCL.dpr` project entry point.
5. **Build and Register Custom VCL Components**: Implement `TDBDateTimePiker`, `TEditConfig`, `TCustomPanelObrigatorio`, `TPanelObrigatorio`, `TShowAbout`, `TEditorMenu`, `TfrmSobre`, and both registration units under palette `'Alunos2020'`. Verify `BeforePost` blocking, control highlighting, tab-order sorting, and modal About interaction inside a test VCL host form.
6. **Build Companion Web Frontend and Training Samples**: Scaffold the Angular 6 `ngchart` application from `ML/Resultados/resultados-app/package.json` and `ML/Resultados/resultados-app/tsconfig.json`, wire `chart.js` and `ng2-charts`, and verify via `npm run lint` and `npm test`.

### Grounded Source Provenance
- **Manifests and Configs**: `README.md`, `LICENSE`, `.gitignore`, `DebugRemoto.Berlin.dres`, `ML/Resultados/resultados-app/package.json`, `ML/Resultados/resultados-app/tsconfig.json`.
- **Schemas and Data Fixtures**: `SQLite/banco_fb.sql`, `Capitulo3/4.Framework/DB/Scripts.sql`, `Capitulo7/2.5.Framework/SQL/scripts.sql`, `Capitulo7/market-price.json`, `SQLite/biolife.xml`, `SQLite/country.xml`, `SQLite/countryList.xml`, `SQLite/crosstest.xml`, `SQLite/customer.xml`, `SQLite/items.xml`, `SQLite/orders.xml`, `SQLite/parts.xml`, `SQLite/vendors.xml`, `Capitulo4/Essentials.7/TableCountry.xml`.
- **Core Pascal Units and Symbols**:
  - `Capitulo9/4.3.Componentes/Source/Classe.DBDateTimePicker.pas`: `Classe.DBDateTimePicker`, `TDBDateTimePiker`, `GetDataSource`, `GetDataField`, `SetDataSource`, `SetDataField`, `DoDataChange`, `DoUpdateData`, `DoChangeValue`, `IsVaslidDataLink`, `CheckValidDate`, `Create`, `Destroy`.
  - `Capitulo9/4.3.Componentes/Source/Classe.Editor.Propriedade.pas`: `Classe.Editor.Propriedade`, `TShowAbout`, `GetAttributes`, `Edit`, `TEditorMenu`, `ExecuteVerb`, `GetVerb`, `GetVerbCount`.
  - `Capitulo9/4.3.Componentes/Source/Classes.Panel.Obrigatorio.pas`: `Classes.Panel.Obrigatorio`, `TListaControles`, `TEditConfig`, `PreencheProps`, `TCustomPanelObrigatorio`, `TPanelObrigatorio`, `SetDataSource`, `DoConfiguraTabOrder`, `CreateParams`, `GetMensagem`, `ValidaObrigatorios`, `OnBeforePostDts`.
  - `Capitulo9/4.3.Componentes/Source/Form.Sobre.pas`: `Form.Sobre`, `TfrmSobre`, `FormKeyDown`, `ImageLogoDblClick`, `ImageLogoMouseDown`.
  - `Capitulo9/4.3.Componentes/Source/Registra.Classe.DBTimePicker.pas`: `Registra.Classe.DBTimePicker`, `register`.
  - `Capitulo9/4.3.Componentes/Source/Registra.Panel.Obrigatorio.pas`: `Registra.Panel.Obrigatorio`, `Register`.
  - `MT/Classe.Cotacao.pas`: `Classe.Cotacao`, `TValor`, `TCotacao`.
  - `MT/Classe.ExecutorTh.pas`: `Classe.ExecutorTh`, `TMetodo`, `TListaMetodos`, `TThreadExecutor`, `Execute`, `TExecutor`, `GetListaMetodos`, `AddMetodo`, `Destroy`.
  - `MT/Data.Tela.ERP.pas` (`MT/Data.Tela.ERP.dfm`): `Data.Tela.ERP`, `TdmdTelaERP`, `CarregaCotacoes`, `CarregaClientes`, `CarregaProjetos`, `CarregaCompras`.
  - `MT/Form.Menu.Threads.pas` (`MT/Form.Menu.Threads.dfm`, `MT/ExemploThreadsVCL.dpr`, `MT/ExemploThreadsVCL.dproj`, `MT/ExemploThreadsVCL.res`): `Form.Menu.Threads`, `TfrmMenu`, `ButtonMessagesClick`, `ButtonSerealizeClick`, `ButtonTelaERPClick`, `ButtonExternasClick`.
  - `MT/Form.Mensagens.pas` (`MT/Form.Mensagens.dfm`): `Form.Mensagens`, `TfrmMensagens`, `EditQtdThKeyDown`, `ButtonExecutarClick`, `ButtonLimparClick`, `ButtonExecutarThClick`, `CriaLabel`.
  - `MT/Form.Sync.pas` (`MT/Form.Sync.dfm`): `Form.Sync`, `TfrmSyncWays`, `ButtonInterlockClick`, `LabelResultadoClick`, `ButtonCriticalSecClick`, `ButtonErrosClick`, `ButtonErrosTentaTratClick`.
  - `MT/Form.Externos.pas` (`MT/Form.Externos.dfm`), `MT/Form.Tela.ERP.pas` (`MT/Form.Tela.ERP.dfm`): `Form.Externos`, `TfrmExternos`.
- **Chapter Samples, Templates, and Assets**: `Capitulo1/1.Parametros/Form.Principal.pas`, `Capitulo1/2.CDS/Classe.Livro.pas`, `Capitulo2/1.HelloWorld/Form.Frames.pas`, `Capitulo2/2.MultiView/Form.Layout1.pas`, `Capitulo2/3.Forms&Mobile/Form.Acelerometro.pas`, `Capitulo2/4.ClientServer/Client/Classe.Custom.Adapter.pas`, `Capitulo3/1.DS.Exemplo2/Client/ClientClassesUnit1.pas`, `Capitulo3/1.OOP/Classe.Veiculo.pas`, `Capitulo2/1.HelloWorld/AndroidManifest.template.xml`, `Capitulo2/3.Forms&Mobile/AndroidManifest.template.xml`, `Capitulo3/Android.1.HelloWorld/AndroidManifest.template.xml`, `Capitulo3/Android.2.Tabs/AndroidManifest.template.xml`, `Capitulo3/Android.3.Forms/AndroidManifest.template.xml`, `Capitulo3/Android.4.MultiView/AndroidManifest.template.xml`, `Capitulo3/Android.5.ListViewWS/AndroidManifest.template.xml`, `Capitulo3/Android.6.LocalDB/AndroidManifest.template.xml`, `Capitulo4/6.1.Forms/AndroidManifest.template.xml`, `Capitulo4/6.2.RestAndImages/AndroidManifest.template.xml`, `Capitulo7/6.2.Gerais/AndroidManifest.template.xml`, `Capitulo7/6.3.Notification/AndroidManifest.template.xml`, `Capitulo8/6.1.Arquitetura/AndroidManifest.template.xml`, `Capitulo5/ipv6/Entitlement.TemplateOSX32.xml`, `Capitulo5/ipv6/Entitlement.TemplateiOS.xml`, `Capitulo5/ipv6/info.plist.TemplateOSX.xml`, `Capitulo5/ipv6/info.plist.TemplateiOS.xml`, `Reports/0.fr3`, `Reports/01.fr3`, `Reports/1.fr3`, `Reports/10.FR3`, `Reports/100.fr3`, `Arqs/LinksUteis.txt`, `Feliz/Exemplos.txt`, `Panambi/Exemplos.txt`.