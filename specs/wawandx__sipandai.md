# wawandx/sipandai — Reimplementation Specification

- **Rank**: 95
- **Repository**: `wawandx/sipandai`
- **URL**: https://github.com/wawandx/sipandai
- **Commit / Snapshot**: `446a08aec09832356a8e6eef9a13bbe270b7e759` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

SIPANDAI is a server-rendered PHP web application for managing early childhood education teacher assessments (*Guru PAUD*, Indonesian *Pendidikan Anak Usia Dini*), teacher profile records, assessor directories, learning modules, and multi-stage assessment approvals.

Core capabilities include:
- Session-based authentication supporting four organizational roles seeded in `sipandai.sql`: `Admin`, `Guru Paud`, `Asesor Guru Paud`, and `Dinas Dikbud`.
- Self-assessment submission by teachers across cataloged assessment indicators, tracked through sequential review states starting with principal review (`menunggu kepsek`) and advancing to assessor review (`menunggu assesor`).
- Master data administration for assessment components and indicators, teacher records, assessor user listings, and downloadable or linked learning modules.
- Teacher personal biodata maintenance and a summary dashboard backed by reporting models and spreadsheet library support.

Explicit non-goals of the observed design:
- No JSON REST API, GraphQL endpoint, or OAuth identity provider; all controllers return server-rendered HTML or HTTP redirects.
- No asynchronous background job queue, WebSocket layer, or automated database migration runner (`migration_enabled` is `FALSE` in `application/config/migration.php`).
- No binary file-upload storage pipeline inside the inspected controllers; supporting documents are persisted as external URL references (`link_berkas`).

## 2. Tech Stack, Runtime, and Dependencies

SIPANDAI is built on **CodeIgniter 3** (MIT-licensed PHP MVC framework, `license.txt`, `readme.rst`) paired with a **MySQL or MariaDB** relational database and a pre-bundled Metronic-style HTML, CSS, and JavaScript frontend.

- **PHP Runtime**: `composer.json` declares `php >= 5.3.7`; `readme.rst` recommends PHP 5.6 or newer; `sipandai.sql` was generated against PHP `8.0.0` and MariaDB `10.4.17`.
- **Database Engine**: MySQL or MariaDB accessed through PHP `mysqli` with CodeIgniter Query Builder enabled (`application/config/database.php`).
- **Web Server**: Apache with URL rewriting via `.htaccess` so `index.php` is omitted from public URLs (`$config['index_page'] = ''` in `application/config/config.php`).
- **Frontend Stack**: Bundled CSS and JavaScript theme assets (`assets/css/style.bundle.css`, `assets/plugins/global/plugins.bundle.css`, `assets/js/custom/widgets.js`), DataTables styling (`assets/plugins/custom/datatables/datatables.bundle.css`), Cropper styling (`assets/plugins/custom/cropper/cropper.bundle.css`), and CookieAlert styling (`assets/plugins/custom/cookiealert/cookiealert.bundle.css`), initialized client-side via `KTUtil.onDOMContentLoaded`.

| Vendor | Package | Version Constraint | Scope | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `php` | PHP runtime | `>= 5.3.7` (8.0 target) | Runtime | Server execution engine (`composer.json`) |
| `phpoffice` | `phpspreadsheet` | `1.19.0` | Runtime | Spreadsheet generation and parsing for reports |
| `paragonie` | `random_compat` | Suggested | Runtime (PHP 5.x) | Cryptographic randomness polyfill on legacy PHP |
| `mikey179` | `vfsstream` | `1.6.*` | Dev | Virtual filesystem mocking for unit tests |
| `phpunit` | `phpunit` | `4.* \|\| 5.* \|\| 9.*` | Dev | Automated test runner and coverage reporting |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows the classic CodeIgniter 3 Model-View-Controller (MVC) monolith architecture: a single front controller (`index.php`) loads the framework core, dispatches URI segments directly to controller classes and methods, queries MySQL through thin model wrappers, and composes HTML using a two-stage layout shell.

| Layer | Repository Files | Responsibility |
| :--- | :--- | :--- |
| Front Controller & Root | `index.php`, `.htaccess`, `composer.json`, `sipandai.sql`, `readme.rst`, `license.txt`, `.editorconfig`, `.gitignore` | Environment bootstrap, URL rewrite rules, dependency manifest, base DDL and role seed dump. |
| Configuration | `application/config/autoload.php`, `application/config/config.php`, `application/config/database.php`, `application/config/routes.php`, `application/config/constants.php`, `application/config/migration.php`, `application/config/memcached.php`, `application/config/hooks.php`, `application/config/mimes.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/profiler.php`, `application/config/smileys.php`, `application/config/user_agents.php` | Autoloaded libraries (`session`, `database`, `form_validation`) and helper (`url`), `base_url`, `mysqli` settings, default controller (`dashboard`), exit codes, and framework lookup tables. |
| Controllers | `application/controllers/Auth.php`, `application/controllers/Dashboard.php`, `application/controllers/Asesment.php`, `application/controllers/Biodata.php`, `application/controllers/Data_assesment.php`, `application/controllers/Data_assesor.php`, `application/controllers/Data_guru.php`, `application/controllers/Data_modul.php` | Request parsing, `form_validation` checks, session reads and flashdata writes, transaction boundaries, redirects, and view composition. |
| Models | `application/models/Asesmen_model.php`, `application/models/Dashboard_model.php`, `application/models/M_model.php`, `application/models/Modul_model.php`, `application/models/Report_model.php` | SQL Query Builder persistence for teacher assessments, dashboard metrics, shared generic CRUD (`M_model`), learning modules, and reports; `Auth` additionally loads `users_model`. |
| Views & Guards | `application/views/main/css.php`, `application/views/welcome_message.php`, `application/.htaccess`, `system/.htaccess`, `application/index.html`, `application/cache/index.html`, `application/config/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/libraries/index.html`, `application/logs/index.html`, `application/views/index.html`, `application/views/errors/index.html` | Stylesheet partial, default welcome template, Apache deny rules, and static `403 Forbidden` directory-listing guards. |
| Frontend Assets | `assets/css/style.bundle.css`, `assets/plugins/global/plugins.bundle.css`, `assets/plugins/custom/datatables/datatables.bundle.css`, `assets/plugins/custom/cropper/cropper.bundle.css`, `assets/plugins/custom/cookiealert/cookiealert.bundle.css`, `assets/js/custom/landing.js`, `assets/js/custom/widgets.js`, `assets/js/custom/account/settings/overview.js`, `assets/js/custom/account/api-keys/api-keys.js`, `assets/js/custom/account/billing/general.js` | Theme CSS bundles, plugin styles, and client-side initialization scripts (`KTLandingPage`, `KTAccountSettingsOverview`). |
| Framework Core | `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/core/Benchmark.php`, `system/database/DB.php`, `system/database/DB_driver.php`, `system/database/DB_cache.php`, `system/database/DB_forge.php`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/helpers/date_helper.php`, `system/libraries/Calendar.php`, `system/libraries/Cart.php`, `system/libraries/Driver.php`, `system/libraries/Email.php`, `system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php`, `system/index.html`, `system/fonts/index.html`, `system/language/index.html` | Upstream CodeIgniter 3 runtime, database driver layer, helpers, libraries, and English system messages. |

## 4. Entry Points and Execution Flow

### Server Entry Point (`index.php`)
All HTTP and CLI requests enter `index.php`, which executes the following deterministic bootstrap sequence:
1. Reads `$_SERVER['CI_ENV']` to define `ENVIRONMENT`, defaulting to `'development'`.
2. Configures PHP error visibility: `'development'` sets `error_reporting(-1)` and `display_errors = 1`; `'testing'` and `'production'` set `display_errors = 0` and suppress notices, deprecations, and strict warnings; any unrecognized value returns HTTP `503 Service Unavailable` and exits with code `1`.
3. For CLI invocations (`defined('STDIN')`), changes working directory to the directory containing `index.php`.
4. Resolves `$system_path` (`'system'`), `$application_folder` (`'application'`), and `$view_folder` (defaulting to the `views` subdirectory inside `APPPATH`) via `realpath()` and validates each with `is_dir()`. Missing directories terminate with HTTP `503` and exit code `3` (`EXIT_CONFIG`).
5. Defines `SELF`, `BASEPATH`, `FCPATH`, `SYSDIR`, `APPPATH`, and `VIEWPATH`, then loads `system/core/CodeIgniter.php`.

### Request Dispatch and MVC Lifecycle
1. `system/core/CodeIgniter.php` initializes `system/core/Common.php`, `system/core/Benchmark.php`, and `system/core/Config.php`, reading `application/config/constants.php`, `application/config/config.php`, and `application/config/routes.php`.
2. The router inspects `$_SERVER['REQUEST_URI']` (`uri_protocol = 'REQUEST_URI'`, `translate_uri_dashes = FALSE`) and maps segments directly to `<controller>` -> `<method>` -> `<param...>`. An empty URI resolves to `$route['default_controller'] = 'dashboard'` (`Dashboard.index` in `application/controllers/Dashboard.php`).
3. Instantiating a `CI_Controller` subclass automatically loads `session`, `database` (binding `mysqli` via `system/database/DB.php` using `application/config/database.php`), `form_validation`, and helper `url` (`application/config/autoload.php`).
4. Each controller constructor loads domain models: `Asesment` loads `asesmen_model`; `Auth` loads `users_model`; `biodata`, `data_assesment`, `data_assesor`, and `data_guru` load `M_model`; `Dashboard` loads `dashboard_model` and `report_model`; `Data_modul` loads `Modul_model`.
5. Read actions fetch query results and execute a **two-stage view render**: the inner module template is captured as an HTML string (`$this->load->view(..., $data_modul, TRUE)`) into `$data['modul']`, which is then injected into the master layout template (`main` -> `index`). Only `Auth` renders a standalone template (`main` -> `login`).
6. Write actions run `form_validation`, execute model inserts, updates, or deletes (wrapped in a DB transaction for batch assessment submissions), store status flags in session flashdata, and redirect via Post-Redirect-Get.

### Client Entry Points
Rendered pages include `application/views/main/css.php` and static bundles from `assets/css/style.bundle.css` and `assets/plugins/global/plugins.bundle.css`. Theme scripts (`assets/js/custom/landing.js`, `assets/js/custom/account/settings/overview.js`) register lifecycle hooks with `KTUtil.onDOMContentLoaded` (`KTLandingPage.init()`, `KTAccountSettingsOverview.init()`).

## 5. Core Data Models, Schemas, and State

### Exported Relational Schema (`sipandai.sql`)
`sipandai.sql` defines the `sipandai` database with two InnoDB tables using `latin1` default charset (`utf8` client connection configured in `application/config/database.php`):

```sql
CREATE TABLE `level` (
  `id` int(5) NOT NULL AUTO_INCREMENT,
  `level` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=latin1;

INSERT INTO `level` (`id`, `level`) VALUES
  (1, 'Admin'), (2, 'Guru Paud'), (3, 'Asesor Guru Paud'), (4, 'Dinas Dikbud');

CREATE TABLE `users` (
  `username` varchar(50) NOT NULL,
  `password` text NOT NULL,
  `fullname` varchar(150) NOT NULL,
  `email` varchar(150) NOT NULL,
  `no_telp` varchar(16) NOT NULL,
  `alamat` text NOT NULL,
  `id_level` int(11) NOT NULL,
  `status` enum('active','non active') NOT NULL,
  PRIMARY KEY (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```

### Controller-Referenced Domain Tables
The controllers in `application/controllers/Asesment.php`, `application/controllers/Biodata.php`, `application/controllers/Data_assesment.php`, `application/controllers/Data_guru.php`, and `application/controllers/Data_modul.php` require four additional domain tables beyond the base dump in `sipandai.sql`:

```sql
-- Assessment master catalog (referenced as table 'assesmen' in Data_assesment.php)
CREATE TABLE `assesmen` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `komponen` varchar(255) NOT NULL,
  `indikator` text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Per-teacher assessment submissions (written by Asesment.php via Asesmen_model.php)
CREATE TABLE `assesmen_guru` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `username` varchar(50) NOT NULL,
  `id_assesmen` int(11) NOT NULL,
  `analisis` text NULL,
  `link_berkas` text NULL,
  `status` varchar(50) NOT NULL DEFAULT 'menunggu kepsek'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Two further entities are mandated by controller validation and model signatures:
- **Teacher & Biodata Records** (`application/controllers/Biodata.php`, `application/controllers/Data_guru.php`, `application/models/M_model.php`, `application/models/Dashboard_model.php`): keyed by `username` (profile lookup via `M_model->get_where_biodata($username)`) and surrogate `id` (teacher CRUD via `data_guru.get_edit($id)` and `data_guru.data_update($id)`). Required profile fields: `tmpat_lahir`, `tgal_lahir`, `pangkat`, `golongan`, `jenjang_akhir`, `nm_institusi_pendidikan_akhir`, `jurusan`. Required teacher master fields: `nip`, `nama`, `email`, `phone`, `tmpat_lahir`, `tgal_lahir`, `alamat`.
- **Learning Modules** (`application/controllers/Data_modul.php`, `application/models/Modul_model.php`): fields `id` (PK), `judul_modul` (required title), `deskripsi` (optional description), and `link_berkas` (required document URL).

### Session, Flashdata, and Invariants
- **Session State**: `session` is autoloaded globally. Authenticated identity relies on `$this->session->username` (consumed by `Asesment.index`, `Asesment.post_pengajuan_asesmen`, and `biodata.index`). `Auth.logout` clears all keys via `$this->session->sess_destroy()`.
- **Flashdata Keys**: One-request feedback flags set before redirects include `success_update` (`TRUE`), `error_update` (`TRUE`) in `Asesment.update_assesmen`, and `success_save` (`TRUE`) in `data_assesment.data_update`.
- **Domain Invariants**:
  - `users.username` is globally unique and acts as the natural foreign key linking users to teacher biodata and assessment submissions.
  - `users.id_level` logically references `level.id` (`1`–`4`); `users.status` is restricted to `'active'` or `'non active'`.
  - Every teacher submission batch inserts one row per master record returned by `Asesmen_model->get_asesmen()` atomically inside an InnoDB transaction, initializing `status` to `'menunggu kepsek'`.
  - Editing a teacher submission via `Asesment.update_assesmen` always resets `status` back to `'menunggu kepsek'`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

All HTTP endpoints are served under `$config['base_url']` (`http://localhost/sipandai/` in `application/config/config.php`) using CodeIgniter's default segment-based routing (`application/config/routes.php`), URL-encoded HTML form POST payloads, session cookies, HTML `200` views, and `302` redirects.

### HTTP Routes

| Method & Full Example URL | Controller & Method | Request Parameters & Response Behavior |
| :--- | :--- | :--- |
| `GET http://localhost/sipandai/` | `Dashboard.index` (`application/controllers/Dashboard.php`) | Default route (`dashboard`). Loads `guru` summary from `Dashboard_model` into shell view (`modul` -> `dashboard` -> `index`). |
| `GET http://localhost/sipandai/auth` | `Auth.index` (`application/controllers/Auth.php`) | Renders standalone login view (`main` -> `login`). |
| `POST http://localhost/sipandai/auth/proc_login` | `Auth.proc_login` | POST `username`, `password`. Re-renders login with `$error` on invalid input, or initializes session and redirects. |
| `GET http://localhost/sipandai/auth/logout` | `Auth.logout` | Destroys session and redirects to `http://localhost/sipandai/auth`. |
| `GET http://localhost/sipandai/asesment` | `Asesment.index` (`application/controllers/Asesment.php`) | Reads `$this->session->username`; renders teacher assessments and status partitions (`modul` -> `assesment_guru` -> `index`). |
| `GET http://localhost/sipandai/asesment/pengajuan_asesmen` | `Asesment.pengajuan_asesmen` | Loads all indicators from `Asesmen_model->get_asesmen()` to render the batch submission form. |
| `POST http://localhost/sipandai/asesment/post_pengajuan_asesmen` | `Asesment.post_pengajuan_asesmen` | POST dynamic `analisis_<id>` and `link_berkas_<id>` per indicator; transactional batch insert, then redirect. |
| `POST http://localhost/sipandai/asesment/update_assesmen` | `Asesment.update_assesmen` | POST `id`, `analisis`, `link_berkas`. Updates row, resets `status`, sets flashdata, redirects to `http://localhost/sipandai/asesment/index`. |
| `GET http://localhost/sipandai/biodata` | `biodata.index` (`application/controllers/Biodata.php`) | Loads current user profile via `M_model->get_where_biodata($this->session->username)` into `modul` -> `biodata` -> `index`. |
| `POST http://localhost/sipandai/biodata/data_update/{username}` | `biodata.data_update` | URI `{username}`; POST `tmpat_lahir`, `tgal_lahir`, `pangkat`, `golongan`, `jenjang_akhir`, `nm_institusi_pendidikan_akhir`, `jurusan`. |
| `GET http://localhost/sipandai/data_assesment` | `data_assesment.index` (`application/controllers/Data_assesment.php`) | Lists assessment catalog rows from `assesmen`. |
| `GET http://localhost/sipandai/data_assesment/data_add` | `data_assesment.data_add` | Renders assessment indicator creation form. |
| `POST http://localhost/sipandai/data_assesment/data_save` | `data_assesment.data_save` | POST `komponen`, `indikator` (required). Inserts into `assesmen` and redirects. |
| `GET http://localhost/sipandai/data_assesment/get_edit/{id}` | `data_assesment.get_edit` | URI `{id}`. Loads single `assesmen` row for editing. |
| `POST http://localhost/sipandai/data_assesment/data_update/{id}` | `data_assesment.data_update` | URI `{id}`; POST `komponen`, `indikator`. Updates `assesmen`, sets `success_save`, redirects. |
| `POST http://localhost/sipandai/data_assesment/delete` | `data_assesment.delete` | Deletes an assessment catalog record by submitted identifier. |
| `GET http://localhost/sipandai/data_assesor` | `data_assesor.index` (`application/controllers/Data_assesor.php`) | Queries `M_model->get_data_whare('users')`; renders `modul` -> `assesor` -> `index`. |
| `GET http://localhost/sipandai/data_assesor/data_add` | `data_assesor.data_add` | Renders `modul` -> `assesor` -> `add` with `title_modal = 'Add Data Assesor'`. |
| `GET http://localhost/sipandai/data_assesor/data_edit` | `data_assesor.data_edit` | Renders `modul` -> `assesor` -> `add` with `title_modal = 'Edit Data Assesor'`. |
| `GET http://localhost/sipandai/data_guru` | `data_guru.index` (`application/controllers/Data_guru.php`) | Lists teacher master records. |
| `GET http://localhost/sipandai/data_guru/data_add` | `data_guru.data_add` | Renders teacher creation form. |
| `POST http://localhost/sipandai/data_guru/data_save` | `data_guru.data_save` | POST `nip`, `nama`, `email`, `phone`, `tmpat_lahir`, `tgal_lahir`, `alamat` (all required). |
| `GET http://localhost/sipandai/data_guru/get_edit/{id}` | `data_guru.get_edit` | URI `{id}`. Renders teacher edit form. |
| `POST http://localhost/sipandai/data_guru/data_update/{id}` | `data_guru.data_update` | URI `{id}`. Validates and updates teacher record. |
| `POST http://localhost/sipandai/data_guru/delete` | `data_guru.delete` | Deletes teacher record. |
| `GET http://localhost/sipandai/data_modul` | `Data_modul.index` (`application/controllers/Data_modul.php`) | Lists learning modules from `Modul_model`. |
| `GET http://localhost/sipandai/data_modul/add` | `Data_modul.add` | Renders learning module creation form. |
| `POST http://localhost/sipandai/data_modul/post` | `Data_modul.post` | Creates a new learning module record. |
| `GET http://localhost/sipandai/data_modul/edit/{id}` | `Data_modul.edit` | URI `{id}`. Renders edit form for module `{id}`. |
| `POST http://localhost/sipandai/data_modul/update/{id}` | `Data_modul.update` | URI `{id}`; POST `judul_modul` (required), `deskripsi`, `link_berkas` (required). |
| `POST http://localhost/sipandai/data_modul/delete_modul` | `Data_modul.delete_modul` | Deletes a learning module record. |

### CLI Invocation and Exit Codes
CodeIgniter supports invoking any controller route via CLI (`php index.php <controller> <method> [args]`), normalizing working directory in `index.php`. Standardized process exit codes defined in `application/config/constants.php` are: `EXIT_SUCCESS` (`0`), `EXIT_ERROR` (`1`), `EXIT_CONFIG` (`3`), `EXIT_UNKNOWN_FILE` (`4`), `EXIT_UNKNOWN_CLASS` (`5`), `EXIT_UNKNOWN_METHOD` (`6`), `EXIT_USER_INPUT` (`7`), `EXIT_DATABASE` (`8`), and auto-assigned codes `9`–`125`.

## 7. Core Behaviors, Algorithms, and Control Flow

### Authentication Flow (`Auth.proc_login`, `Auth.logout`)
1. Read `username` and `password` from POST and pass both through `html_escape(...)`.
2. Perform sequential emptiness checks before querying the database: empty `username` re-renders `main` -> `login` with `$data['error'] = 'Username belum terisi'`; empty `password` re-renders with `'Password belum terisi'`.
3. Query `$this->users_model->get_user($username)` and inspect `$q_cek_login->num_rows() > 0`.
4. When a matching active user row exists and the credential check passes, populate session attributes (`username`, `fullname`, `id_level`) and redirect to `http://localhost/sipandai/dashboard`. Otherwise return the login view with an authentication failure message.
5. `Auth.logout()` invokes `$this->session->sess_destroy()` and redirects to `http://localhost/sipandai/auth`.

```text
function proc_login(req):
  user = html_escape(req.post("username"))
  pass = html_escape(req.post("password"))
  if empty(user): return render_login(error="Username belum terisi")
  if empty(pass): return render_login(error="Password belum terisi")
  row = users_model.get_user(user).row()
  if row == null or row.status != "active" or !verify_password(pass, row.password):
    return render_login(error="Invalid credentials or inactive account")
  session.set({ username: row.username, fullname: row.fullname, id_level: row.id_level })
  return redirect("http://localhost/sipandai/dashboard")
```

### Teacher Self-Assessment State Machine and Atomic Batch Submission (`Asesment`)
The teacher assessment view (`Asesment.index`) executes four queries against `application/models/Asesmen_model.php` parameterized by `$this->session->username`:
- `get_asesmen_guru($username)`: full list of teacher submissions (`data`).
- `get_asesmen_guru_ada($username)`: existence check determining whether initial submission has occurred (`data_ada`).
- `get_asesmen_guru_menunggu_kepsek($username)`: submissions pending principal approval (`data_menunggu_kepsek`).
- `get_asesmen_guru_menunggu_assesor($username)`: submissions forwarded to an assessor (`data_menunggu_assesor`).

State transitions follow:
`unsubmitted` -> (`Asesment.post_pengajuan_asesmen`) -> `'menunggu kepsek'` -> (principal verification) -> `'menunggu assesor'` -> (assessor evaluation) -> completed. Any teacher edit through `Asesment.update_assesmen` unconditionally transitions the row back to `'menunggu kepsek'`.

```text
function post_pengajuan_asesmen(req, session):
  indicators = asesmen_model.get_asesmen().result()
  db.trans_start()
  for item in indicators:
    asesmen_model.post_assesmen_guru({
      username: session.username,
      id_assesmen: item.id,
      analisis: req.post("analisis_" + item.id),
      link_berkas: req.post("link_berkas_" + item.id),
      status: "menunggu kepsek"
    })
  db.trans_complete()
  set_flashdata_from(db.trans_status())
  return redirect("http://localhost/sipandai/asesment/index")

function update_assesmen(req):
  id = req.post("id")
  ok = asesmen_model.update_assesmen_guru({
    analisis: req.post("analisis"), link_berkas: req.post("link_berkas"),
    status: "menunggu kepsek"
  }, id)
  session.set_flashdata(ok ? "success_update" : "error_update", true)
  return redirect("http://localhost/sipandai/asesment/index")
```

### Validated CRUD Pattern and Two-Stage Layout Composition
Controllers `Data_assesment`, `Data_guru`, `Data_modul`, and `Biodata` share a uniform synchronous validation loop:
1. Register `required` rules on `$this->form_validation` with Indonesian error template `'{field} harus terisi.'`.
2. If `$this->form_validation->run() == FALSE`, invoke the form-rendering method directly within the same PHP execution (for example, `Data_modul.update($id)` delegates to `$this->edit($id)`) so `set_value()` and validation errors remain available in the re-rendered HTML without losing POST state.
3. On validation success, construct the explicit column map from `$this->input->post(...)`, delegate persistence to `M_model` or `Modul_model`, set session flashdata (`success_save`), and issue a redirect.
4. For every authenticated screen, controllers render the inner module view with `$return = TRUE` into `$data['modul']`, then pass `$data` into the outer layout shell (`main` -> `index`).

### Notable Observed Quirks in Original Source
Engineers reimplementing for strict bug-for-bug parity versus clean behavior should account for five verified quirks:
- `data_assesment.data_update($id)` validates both `komponen` and `indikator`, yet its update array only writes `indikator` (omitting `komponen`) and calls `$this->data_add()` instead of `$this->get_edit($id)` on validation failure.
- `data_guru.data_save()` assigns off-by-one field display labels in `set_rules` (`email` labeled `'Nama Lengkap'`, `phone` labeled `'Email'`, `tmpat_lahir` labeled `'Nomor Telpon'`, `tgal_lahir` labeled `'Level'`).
- `data_assesor.index()` calls `$this->M_model->get_data_whare('users')` (misspelled method name `get_data_whare`), and `data_assesor.data_add()` plus `data_assesor.data_edit()` render the same `add` template differentiated only by `$data['title_modal']`.
- `Dashboard.__construct()` loads both `dashboard_model` and `report_model`, though `Dashboard.index()` only passes `$this->dashboard_model->get_guru()` into the dashboard template.
- Controller filenames use capitalized initial letters (`Biodata.php`, `Data_assesment.php`, `Data_assesor.php`, `Data_guru.php`) while their class declarations are lowercase (`biodata`, `data_assesment`, `data_assesor`, `data_guru`), and assessment terminology varies across `Asesment`, `data_assesment`, `Asesmen_model`, `assesmen`, and `update_assesmen`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Setting | Defining File | Default Value | Production Override Requirement |
| :--- | :--- | :--- | :--- |
| `$_SERVER['CI_ENV']` | `index.php` | `'development'` | Set to `'production'` to disable error display and `db_debug`. |
| `$config['base_url']` | `application/config/config.php` | `'http://localhost/sipandai/'` | Set to public HTTPS origin with trailing slash. |
| `$config['index_page']` | `application/config/config.php` | `''` | Keep empty when Apache `.htaccess` rewrite is active. |
| `$config['uri_protocol']` | `application/config/config.php` | `'REQUEST_URI'` | Adjust to `'PATH_INFO'` or `'QUERY_STRING'` only if server lacks `REQUEST_URI`. |
| `$config['charset']`, `$config['language']` | `application/config/config.php` | `'UTF-8'`, `'english'` | Preserve `'UTF-8'` across HTML and database layers. |
| `$config['enable_hooks']`, `$config['subclass_prefix']` | `application/config/config.php` | `FALSE`, `'MY_'` | Enable hooks or extend `MY_Controller` if adding centralized auth guards. |
| `$db['default']` (`hostname`, `username`, `password`, `database`, `dbdriver`) | `application/config/database.php` | `'localhost'`, `'root'`, `''`, `'sipandai'`, `'mysqli'` | Externalize credentials via environment variables; never deploy blank root password. |
| `$db['default']['db_debug']` | `application/config/database.php` | `ENVIRONMENT !== 'production'` | Automatically `FALSE` when `CI_ENV=production`. |
| `$config['migration_enabled']` | `application/config/migration.php` | `FALSE` | Enable only during controlled schema migrations (`timestamp` mode, `migrations` table). |
| Memcached `default` | `application/config/memcached.php` | `127.0.0.1:11211`, weight `1` | Unused unless the `cache` driver is loaded. |

### Error Handling, Security Boundaries, and Edge Cases
- **Bootstrap Failures**: Invalid `CI_ENV` returns HTTP `503` with exit `1`; invalid system, application, or views paths return HTTP `503` with exit `3` (`index.php`).
- **Direct Script Protection**: Every PHP file under `application` checks `defined('BASEPATH') OR exit('No direct script access allowed');`, reinforced by `application/.htaccess`, `system/.htaccess`, and static `403 Forbidden` `index.html` files.
- **Database Charset Alignment**: `sipandai.sql` specifies `DEFAULT CHARSET=latin1` while `application/config/database.php` negotiates `utf8` (`utf8_general_ci`). Reimplementations should standardize on `utf8mb4` for full Unicode support.
- **Transaction Rollback**: `Asesment.post_pengajuan_asesmen` depends on InnoDB transactional storage (`trans_start` and `trans_complete`) so partial indicator submissions roll back on failure; avoid MyISAM tables.
- **Security Hardening for Reimplementation**:
  - The inspected controller constructors do not enforce session authentication or `id_level` role checks directly; implement a shared authenticated base controller validating active sessions and role permissions (`Admin`, `Guru Paud`, `Asesor Guru Paud`, `Dinas Dikbud`).
  - Prevent Insecure Direct Object Reference (IDOR) in `biodata.data_update($username)` and `Asesment.update_assesmen` by asserting `$username === $this->session->username` (unless `id_level === 1`) and verifying ownership of the target assessment row `id`.
  - Hash `users.password` with `password_hash()` and verify with `password_verify()` on raw POST input rather than escaping password characters with `html_escape()` prior to verification.
  - Enable CodeIgniter CSRF protection and validate `link_berkas` inputs as `http` or `https` URLs to prevent XSS via `javascript:` links.

## 9. Build, Run, Test, and Reimplementation Guide

### Setup, Run, and Test Commands

```bash
# 1. Install PHP dependencies (installs phpspreadsheet 1.19.0, phpunit, vfsstream)
composer install

# 2. Provision MySQL or MariaDB database and load base roles and users schema
mysql -u root -e "CREATE DATABASE IF NOT EXISTS sipandai CHARACTER SET utf8mb4;"
mysql -u root sipandai < sipandai.sql

# 3. Serve locally (Apache with mod_rewrite at http://localhost/sipandai/ or PHP dev server)
CI_ENV=development php -S localhost:8000 index.php

# 4. Run Composer-configured PHPUnit coverage script (requires Xdebug)
composer run-script test:coverage
```

Note that `composer.json` registers `post-install-cmd` and `post-update-cmd` `sed` commands to patch legacy curly-brace string indexing in `vfsstream` for PHP 7.4 and PHP 8.0 compatibility.

### Ordered Reimplementation Steps
1. **Scaffold Front Controller and Routing**: Recreate `index.php` environment resolution, path constants (`BASEPATH`, `APPPATH`, `VIEWPATH`), `.htaccess` URL rewriting, and default route mapping to `dashboard` (`application/config/routes.php`).
2. **Provision Database Schema**: Import `level` and `users` from `sipandai.sql`, add the `assesmen`, `assesmen_guru`, teacher and biodata, and learning module tables (Section 5), and seed an active Admin user (`id_level = 1`).
3. **Implement Data Access Models**: Build `users_model`, `application/models/M_model.php`, `application/models/Asesmen_model.php`, `application/models/Dashboard_model.php`, `application/models/Modul_model.php`, and `application/models/Report_model.php` using parameterized Query Builder calls.
4. **Implement Authentication and RBAC**: Build `application/controllers/Auth.php` (`Auth.index`, `Auth.proc_login`, `Auth.logout`) with secure password hashing, session storage of `username` and `id_level`, and a shared authorization guard for protected controllers.
5. **Assemble UI Shell and Assets**: Build the standalone login template, the master layout shell including `application/views/main/css.php`, and integrate Metronic stylesheets and DataTables (`assets/css/style.bundle.css`, `assets/plugins/global/plugins.bundle.css`, `assets/plugins/custom/datatables/datatables.bundle.css`).
6. **Build Master Data and Profile Controllers**: Implement `application/controllers/Data_assesment.php` (fixing the `komponen` update omission and edit failure fallback), `application/controllers/Data_guru.php` (fixing validation labels), `application/controllers/Data_assesor.php`, `application/controllers/Data_modul.php`, and `application/controllers/Biodata.php` with ownership checks.
7. **Build Assessment Workflow and Reporting**: Implement `application/controllers/Asesment.php` (status-partitioned index, transactional batch submission, and single-row revision resetting status to `'menunggu kepsek'`), `application/controllers/Dashboard.php`, and spreadsheet exports using `phpspreadsheet`.
8. **Verify End-to-End**: Exercise login and logout, role-restricted access, full CRUD validation failure and success paths, atomic rollback of `Asesment.post_pengajuan_asesmen`, and production mode (`CI_ENV=production`).

### Grounded Source Provenance
- **Root, Manifest, and Schema Files**: `index.php`, `composer.json`, `sipandai.sql`, `readme.rst`, `license.txt`, `.htaccess`, `.editorconfig`, `.gitignore`.
- **Configuration Files**: `application/config/autoload.php`, `application/config/config.php`, `application/config/constants.php`, `application/config/database.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/hooks.php`, `application/config/index.html`, `application/config/memcached.php`, `application/config/migration.php`, `application/config/mimes.php`, `application/config/profiler.php`, `application/config/routes.php`, `application/config/smileys.php`, `application/config/user_agents.php`.
- **Controllers and Models**: `application/controllers/Asesment.php`, `application/controllers/Auth.php`, `application/controllers/Biodata.php`, `application/controllers/Dashboard.php`, `application/controllers/Data_assesment.php`, `application/controllers/Data_assesor.php`, `application/controllers/Data_guru.php`, `application/controllers/Data_modul.php`, `application/models/Asesmen_model.php`, `application/models/Dashboard_model.php`, `application/models/M_model.php`, `application/models/Modul_model.php`, `application/models/Report_model.php`.
- **Views, Guards, Assets, and Core Framework**: `application/views/main/css.php`, `application/views/welcome_message.php`, `application/.htaccess`, `application/index.html`, `application/cache/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/libraries/index.html`, `application/logs/index.html`, `application/views/index.html`, `application/views/errors/index.html`, `assets/css/style.bundle.css`, `assets/plugins/global/plugins.bundle.css`, `assets/plugins/custom/cookiealert/cookiealert.bundle.css`, `assets/plugins/custom/cropper/cropper.bundle.css`, `assets/plugins/custom/datatables/datatables.bundle.css`, `assets/js/custom/landing.js`, `assets/js/custom/widgets.js`, `assets/js/custom/account/api-keys/api-keys.js`, `assets/js/custom/account/billing/general.js`, `assets/js/custom/account/settings/overview.js`, `system/.htaccess`, `system/index.html`, `system/core/Benchmark.php`, `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/database/DB.php`, `system/database/DB_cache.php`, `system/database/DB_driver.php`, `system/database/DB_forge.php`, `system/fonts/index.html`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/helpers/date_helper.php`, `system/language/index.html`, `system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php`, `system/libraries/Calendar.php`, `system/libraries/Cart.php`, `system/libraries/Driver.php`, `system/libraries/Email.php`.
- **Inspected Symbols**: `Asesment`, `Asesment.__construct`, `Asesment.index`, `Asesment.pengajuan_asesmen`, `Asesment.post_pengajuan_asesmen`, `Asesment.update_assesmen`, `Auth`, `Auth.__construct`, `Auth.index`, `Auth.proc_login`, `Auth.logout`, `biodata`, `biodata.__construct`, `biodata.index`, `biodata.data_update`, `Dashboard`, `Dashboard.__construct`, `Dashboard.index`, `data_assesment`, `data_assesment.__construct`, `data_assesment.index`, `data_assesment.data_add`, `data_assesment.data_save`, `data_assesment.get_edit`, `data_assesment.data_update`, `data_assesment.delete`, `data_assesor`, `data_assesor.__construct`, `data_assesor.index`, `data_assesor.data_add`, `data_assesor.data_edit`, `data_guru`, `data_guru.__construct`, `data_guru.index`, `data_guru.data_add`, `data_guru.data_save`, `data_guru.get_edit`, `data_guru.data_update`, `data_guru.delete`, `Data_modul`, `Data_modul.__construct`, `Data_modul.index`, `Data_modul.add`, `Data_modul.post`, `Data_modul.edit`, `Data_modul.update`, `Data_modul.delete_modul`.