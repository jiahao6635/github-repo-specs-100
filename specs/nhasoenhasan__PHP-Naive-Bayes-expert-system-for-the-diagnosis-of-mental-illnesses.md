# nhasoenhasan/PHP-Naive-Bayes-expert-system-for-the-diagnosis-of-mental-illnesses — Reimplementation Specification

- **Rank**: 1
- **Repository**: `nhasoenhasan/PHP-Naive-Bayes-expert-system-for-the-diagnosis-of-mental-illnesses`
- **URL**: https://github.com/nhasoenhasan/PHP-Naive-Bayes-expert-system-for-the-diagnosis-of-mental-illnesses
- **Commit / Snapshot**: `a2b3c817795a617324087594c3e2c5ac8dbf30c7` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

**MHcheck** (`README.md`) is a web-based medical expert system written in PHP that screens for mental illnesses using a Naive Bayes probabilistic classifier. It serves two user personas: authenticated patients who self-report symptoms to receive a ranked mental illness diagnosis, and administrators who maintain the clinical knowledge base and audit diagnosis records.

Core capabilities observed across the codebase and `README.md`:
- **Knowledge Base CRUD**: Create, read, update, and delete mental illnesses (diseases), clinical symptoms (`Gejala`), and Naive Bayes conditional probability weights.
- **Patient Screening and Inference**: Patient registration with automatic age derivation (`Daftar`), login (`Login`), symptom checklist presentation (`Halaman`), six-stage Naive Bayes classification (`Diagnosa`), and diagnosis persistence.
- **Analytics and Reporting**: Administrator dashboard aggregating diagnosis counts per disease (`Admin.dashboard`), diagnosis history inspection and deletion (`Hasil_Diagnosa`), and date-filtered or single-record PDF report generation.

**Scope and Non-Goals**:
- Designed as a server-rendered MVC monolith with jQuery-style AJAX JSON endpoints for form validation and data tables.
- Acts solely as an informational decision-support screening tool, not a clinical electronic health record or certified diagnostic platform.
- Out of scope: public stateless REST APIs, OAuth or external identity providers, automated schema migrations (explicitly disabled in `application/config/migration.php`), real-time messaging, or external machine-learning runtimes.

## 2. Tech Stack, Runtime, and Dependencies

The application targets a traditional LAMP stack built on CodeIgniter 3 and Bootstrap 4. `readme.rst` specifies PHP 5.6 or newer as recommended (with legacy compatibility down to PHP 5.3.7); any modern reimplementation should target PHP 7.4 or 8.x while preserving identical HTTP, session, and relational contracts. The database driver is `mysqli` targeting MySQL or MariaDB with `utf8` character encoding (`application/config/database.php`).

| Layer | Component | Version or Constraint | Grounded Source |
| :--- | :--- | :--- | :--- |
| Web Framework | CodeIgniter 3 MVC | `3.1.11` (`README.md` badge) | `index.php`, `system/core/CodeIgniter.php` |
| Database Driver | MySQLi Query Builder | `mysqli`, `utf8_general_ci` | `application/config/database.php`, `system/database/DB.php` |
| PDF Generation (Bundled) | TCPDF wrapper & barcodes | Bundled library | `application/libraries/Pdf.php`, `application/libraries/tcpdf/tcpdf_autoconfig.php` |
| PDF Generation (Composer) | mPDF (`mpdf` vendor & package) | `^8.0.2.0` | `composer.json` |
| UI Styling | Bootstrap CSS & custom theme | `4.0` (`README.md` badge) | `assets/css/bootstrap.css`, `assets/css/personal.css` |
| Client Scripts | Bootstrap JS & Datepicker | Bundled scripts | `assets/js/bootstrap.js`, `assets/js/datepicker.js` |
| Web Server | Apache with rewrite & deny rules | `.htaccess` | `.htaccess`, `application/.htaccess`, `system/.htaccess` |
| Local Debugging | VS Code PHP XDebug | Port `9000` | `.vscode/launch.json` |

Core CodeIgniter libraries autoloaded on every request (`application/config/autoload.php`): `database`, `session`, and `email`, paired with the `url` and `form` helpers. No Composer autoloading is enabled by default in `application/config/config.php` (`$config['composer_autoload']` remains commented out), while `composer.json` records the mPDF dependency (`^8.0.2.0`) alongside bundled TCPDF files (`application/libraries/tcpdf/tcpdf_barcodes_1d.php`, `application/libraries/tcpdf/tcpdf_barcodes_2d.php`).

## 3. Architecture, Directory Layout, and Module Structure

The repository follows the standard CodeIgniter 3 two-tier directory layout: an immutable framework kernel under the system tree and domain MVC modules under the application tree, fronted by `index.php` and static assets.

| Module Group | Grounded File Paths | Responsibilities |
| :--- | :--- | :--- |
| Front Controller & Server Rules | `index.php`, `.htaccess`, `application/.htaccess`, `system/.htaccess`, `home.htm` | Bootstraps `ENVIRONMENT`, path constants, and `system/core/CodeIgniter.php`; restricts direct web access to internal folders. |
| Directory Guards | `application/index.html`, `system/index.html`, `application/cache/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/logs/index.html`, `system/fonts/index.html` | Prevents HTTP directory listing across internal directories. |
| Core Configuration | `application/config/autoload.php`, `application/config/config.php`, `application/config/database.php`, `application/config/constants.php`, `application/config/migration.php`, `application/config/memcached.php`, `application/config/hooks.php` | Defines base URL, URI protocol, database connection, exit codes, file modes, and autoloaded libraries and helpers. |
| Reference Config Tables | `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/mimes.php`, `application/config/profiler.php`, `application/config/smileys.php`, `application/config/user_agents.php` | Standard CodeIgniter lookup maps for HTML doctypes, transliteration, MIME types, emoticons, and user agents. |
| Public & Patient Controllers | `application/controllers/Halaman.php`, `application/controllers/Daftar.php`, `application/controllers/Login.php`, `application/controllers/Diagnosa.php` | Public information pages, patient signup and authentication, symptom checklist display, Naive Bayes inference, and diagnosis storage. |
| Admin Controllers | `application/controllers/Admin.php`, `application/controllers/Gejala.php`, `application/controllers/Hasil_Diagnosa.php` | Admin authentication, profile updates, disease-count analytics dashboard, symptom CRUD, diagnosis history management, and PDF exports. |
| Domain Models | `application/models/M_Admin.php`, `application/models/M_Daftar.php`, `application/models/M_Diagnosa.php`, `application/models/M_Gejala.php` | MySQL persistence via CodeIgniter Query Builder for admin profiles, patient registration, Naive Bayes lookup data, and symptoms. |
| Admin Views | `application/views/admin/v_dashboard.php`, `application/views/admin/v_gejala.php`, `application/views/admin/v_diagnosa.php`, `application/views/admin/v_detail_diagnosa.php` | Server-rendered Bootstrap 4 admin templates for analytics charts, symptom management, diagnosis history, and diagnosis detail inspection. |
| PDF Libraries | `application/libraries/Pdf.php`, `application/libraries/tcpdf/tcpdf_autoconfig.php`, `application/libraries/tcpdf/tcpdf_barcodes_1d.php`, `application/libraries/tcpdf/tcpdf_barcodes_2d.php` | PDF rendering bridge for printable diagnosis reports. |
| Frontend Assets | `assets/css/bootstrap.css`, `assets/css/bootstrap-grid.css`, `assets/css/bootstrap-reboot.css`, `assets/css/personal.css`, `assets/js/bootstrap.js`, `assets/js/datepicker.js` | Responsive UI layout, validation styling (`is-valid`, `is-invalid`), and date-range picker widgets. |
| Framework Kernel | `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/core/Benchmark.php`, `system/database/DB.php`, `system/database/DB_driver.php`, `system/database/DB_cache.php`, `system/database/DB_forge.php`, `system/libraries/Email.php`, `system/libraries/Driver.php`, `system/libraries/Calendar.php`, `system/libraries/Cart.php` | Request routing, controller lifecycle, query builder, caching, and utility libraries, supported by `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/helpers/date_helper.php`, and English language files (`system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php`, `system/language/english/email_lang.php`). |

Controllers also invoke three additional model classes through CodeIgniter's loader: `M_Login` (used by `Admin`, `Login`, and `Daftar` for credential verification), `M_Hasil_Diagnosa` (used by `Admin.dashboard` and `Hasil_Diagnosa.cetak`), and `M_Penyakit` (used by `Halaman.Tentang_Penyakit`). Reimplementations must provide these three model modules alongside disease and probability management controllers matching the feature inventory in `README.md`.

## 4. Entry Points and Execution Flow

### Bootstrap Sequence (`index.php`)
All HTTP requests enter through `index.php` (CLI invocations are normalized via `if (defined('STDIN')) { chdir(dirname(__FILE__)); }`):
1. Resolve `ENVIRONMENT` from `$_SERVER['CI_ENV']`, defaulting to `'development'`.
2. Configure `error_reporting` and `display_errors` according to `ENVIRONMENT`; terminate with HTTP 503 and `exit(1)` if unrecognized.
3. Resolve `$system_path = 'system'`, `$application_folder = 'application'`, and `$view_folder = ''`; verify directory existence or terminate with HTTP 503 and `exit(3)`.
4. Define `SELF`, `BASEPATH`, `FCPATH`, `SYSDIR`, `APPPATH`, and `VIEWPATH`, then require `system/core/CodeIgniter.php`.
5. `system/core/CodeIgniter.php` loads `application/config/config.php`, `application/config/constants.php`, and `application/config/autoload.php` (connecting to `mysqli` via `application/config/database.php`, starting PHP session handling, and loading `email`, `url`, and `form`).
6. The router parses `$_SERVER['REQUEST_URI']` (`$config['uri_protocol'] = 'REQUEST_URI'`) into controller class, action method, and positional path arguments, instantiating the target `CI_Controller` subclass.

### Primary End-to-End Request Flows
1. **Patient Onboarding and Diagnosis**:
   - Browser posts registration fields to `Daftar.daftar` -> `Daftar.validasi` checks required inputs -> age is derived via `DateTime::diff` -> persisted via `M_Daftar`.
   - Browser posts credentials to `Login.auth` -> `Login.validasi` -> `M_Login` (`cek_data`) -> populates patient session (`masuk`, `ses_nama`, `ses_IdUser`) -> returns JSON `{"status": true}`.
   - Authenticated patient opens `Halaman.Diagnosa` -> checks `ses_nama` -> loads checkboxes from `M_Gejala` (`checkbox`) -> renders `v_cekpsikologis` wrapped in header and footer views.
   - Patient submits selected symptom IDs (`item`) to `Diagnosa.tahapsatu` -> validates session and input -> loads disease set from `M_Diagnosa` -> executes `tahapsatu` -> `perhitungandua` -> `perhitungantiga` -> `perhitunganempat` -> `perhitunganlima` -> `finalstep` -> renders diagnosis result -> optional save posts `IdPenyakit`, `IdUser`, `Persentase`, and `gejala` to `Diagnosa.diagnosa_user`.
2. **Admin Analytics and Knowledge Base Management**:
   - Admin visits `Admin.Login`, submits credentials to `Admin.auth` -> `M_Login` (`cek_login`) -> sets `admin`, `ses_namaadmin`, `ses_IdAdmin` -> redirects to `Admin.dashboard`.
   - `Admin.dashboard` fetches all disease names via `M_Hasil_Diagnosa` (`nama_penyakit`), counts diagnoses per disease via `M_Hasil_Diagnosa` (`chart`), and renders `application/views/admin/v_dashboard.php`.
   - Admin opens `Gejala.index` (`application/views/admin/v_gejala.php`) and manages symptoms via AJAX calls to `Gejala.data_gejala`, `Gejala.get_edit_gejala`, `Gejala.tambah`, `Gejala.ubah`, and `Gejala.hapus`.
3. **Diagnosis Audit and PDF Reporting**:
   - Admin reviews history via `Hasil_Diagnosa.index` (`application/views/admin/v_diagnosa.php`) and `Hasil_Diagnosa.detail_diagnosa` (`application/views/admin/v_detail_diagnosa.php`).
   - Submitting `id_diagnosa`, `awal`, and `akhir` to `Hasil_Diagnosa.cetak` (or calling `Hasil_Diagnosa.cetak_diagnosa`) queries `M_Hasil_Diagnosa` (`data_pengguna`, `penyakit_list_byid`) and renders a PDF report through `application/libraries/Pdf.php`.

## 5. Core Data Models, Schemas, and State

### Database Configuration and Entity Mapping
`application/config/database.php` connects via `mysqli` to database `mhcj9124_dbcekpsikolog` (`utf8`, `utf8_general_ci`, `pconnect = FALSE`, `query_builder = TRUE`). Column names directly grounded in controller and model calls map to seven core relational entities:

| Entity | Grounded Identifiers & Columns | Source References |
| :--- | :--- | :--- |
| Administrator | `Id_admin`, `Nama`, `username`, `Email`, password field | `Admin.auth`, `Admin.ubahdata`, `application/models/M_Admin.php` |
| Patient User | `Id_User`, `Nama`, birth date (`Tanggal`), derived age (`usia`), gender (`JKelamin`), `Email`, password field | `Daftar.daftar`, `Login.auth`, `application/models/M_Daftar.php` |
| Mental Illness (Disease) | `Id_Penyakit`, `Nama_Penyakit`, clinical description, guidance, prior weight | `Admin.dashboard`, `Halaman.Tentang_Penyakit`, `Diagnosa.diagnosa_user` |
| Symptom (`Gejala`) | `Id_Gejala` (unique code `KodeGejala`), `nama_gejala` (`NamaGejala`) | `Gejala.tambah`, `Halaman.Diagnosa`, `application/models/M_Gejala.php` |
| Conditional Probability | Foreign keys `Id_Penyakit`, `Id_Gejala`, probability value $P(G \mid D) \in [0, 1]$ | `README.md` (Management Probability), `Diagnosa.tahapsatu`, `application/models/M_Diagnosa.php` |
| Diagnosis Record | `id_diagnosa`, `Id_User` (`IdUser`), `Id_Penyakit` (`IdPenyakit`), `Persentase`, diagnosis date (filtered by `awal`, `akhir`) | `Diagnosa.diagnosa_user`, `Hasil_Diagnosa.cetak`, `application/views/admin/v_diagnosa.php` |
| Diagnosis Symptom Detail | `id_diagnosa`, `Id_Gejala` (from `$_POST['gejala']`) | `Diagnosa.diagnosa_user`, `Hasil_Diagnosa.detail_diagnosa`, `Hasil_Diagnosa.hapus_detail` |

### Reimplementation Relational DDL
```sql
CREATE TABLE tb_admin (
  Id_admin INT AUTO_INCREMENT PRIMARY KEY,
  Nama VARCHAR(100) NOT NULL, username VARCHAR(60) NOT NULL UNIQUE,
  Email VARCHAR(120) NOT NULL UNIQUE, Password VARCHAR(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_user (
  Id_User INT AUTO_INCREMENT PRIMARY KEY,
  Nama VARCHAR(100) NOT NULL, Tanggal DATE NOT NULL, Usia TINYINT UNSIGNED NOT NULL,
  JKelamin VARCHAR(20) NOT NULL, Email VARCHAR(120) NOT NULL UNIQUE, Password VARCHAR(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_penyakit (
  Id_Penyakit VARCHAR(20) PRIMARY KEY, Nama_Penyakit VARCHAR(120) NOT NULL UNIQUE,
  Deskripsi TEXT, Solusi TEXT, Nilai_Prior DECIMAL(8,6) NOT NULL DEFAULT 0.000000
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_gejala (
  Id_Gejala VARCHAR(20) PRIMARY KEY, nama_gejala VARCHAR(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_probabilitas (
  Id_Probabilitas INT AUTO_INCREMENT PRIMARY KEY,
  Id_Penyakit VARCHAR(20) NOT NULL, Id_Gejala VARCHAR(20) NOT NULL,
  Nilai_Probabilitas DECIMAL(8,6) NOT NULL CHECK (Nilai_Probabilitas >= 0 AND Nilai_Probabilitas <= 1),
  UNIQUE KEY uq_penyakit_gejala (Id_Penyakit, Id_Gejala),
  FOREIGN KEY (Id_Penyakit) REFERENCES tb_penyakit(Id_Penyakit) ON DELETE CASCADE,
  FOREIGN KEY (Id_Gejala) REFERENCES tb_gejala(Id_Gejala) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_diagnosa (
  Id_Diagnosa INT AUTO_INCREMENT PRIMARY KEY, Id_User INT NOT NULL, Id_Penyakit VARCHAR(20) NOT NULL,
  Persentase DECIMAL(5,2) NOT NULL, Tanggal_Diagnosa DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (Id_User) REFERENCES tb_user(Id_User) ON DELETE CASCADE,
  FOREIGN KEY (Id_Penyakit) REFERENCES tb_penyakit(Id_Penyakit) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
CREATE TABLE tb_detail_diagnosa (
  Id_Detail INT AUTO_INCREMENT PRIMARY KEY, Id_Diagnosa INT NOT NULL, Id_Gejala VARCHAR(20) NOT NULL,
  FOREIGN KEY (Id_Diagnosa) REFERENCES tb_diagnosa(Id_Diagnosa) ON DELETE CASCADE,
  FOREIGN KEY (Id_Gejala) REFERENCES tb_gejala(Id_Gejala) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### Session State and Invariants
Session state is managed by the autoloaded CodeIgniter `session` library with strictly separate keys for patient and admin roles:

| Session Key | Scope | Type | Written By | Checked By |
| :--- | :--- | :--- | :--- | :--- |
| `masuk` | Patient | Marker flag | `Login.auth` | Patient auth checks |
| `ses_nama` | Patient | String (`Nama`) | `Login.auth` | `Halaman.Diagnosa`, `Diagnosa.tahapsatu` |
| `ses_IdUser` | Patient | Scalar (`Id_User`) | `Login.auth` | Diagnosis persistence (`Diagnosa.diagnosa_user`) |
| `admin` | Admin | Marker flag | `Admin.auth` | Admin auth checks |
| `ses_namaadmin` | Admin | String (`Nama`) | `Admin.auth` | `Admin.dashboard`, `Admin.profil` |
| `ses_IdAdmin` | Admin | Scalar (`Id_admin`) | `Admin.auth` | Admin profile edits (`Admin.ubahdata`) |
| `message` (flashdata) | Admin Login | String | `Admin.auth` (`'Akun Tidak Di Temukan!!'`) | Admin login view alert |

**State Invariants**:
- Symptom codes (`Id_Gejala`) must be unique; `Gejala.tambah` verifies `M_Gejala->cek_kode($kodeg) == false` before inserting.
- Patient age (`$usia`) is computed server-side from `Tanggal` at registration time (`$today->diff($biday)->y`) rather than trusted from client input.
- In `Admin.ubahdata`, submitting an empty `Acpasswordnew` preserves the stored password hash rather than overwriting it with an empty string.
- Diagnosis execution requires an active `ses_nama` session and a non-empty `$_POST['item']` symptom array.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

CodeIgniter resolves URLs using `$config['base_url'] = 'http://mhcheck.site/'` and `$config['index_page'] = 'index.php'` (`application/config/config.php`). All controller routes follow the standard segment mapping `http://mhcheck.site/index.php/<Controller>/<method>`.

### HTTP Endpoints by Controller

| Method & Example URL | Controller Symbol | Auth Guard | Request Parameters | Response Format |
| :--- | :--- | :--- | :--- | :--- |
| `GET http://mhcheck.site/index.php/Halaman/index` | `Halaman.index` | Public | None | HTML home page |
| `GET http://mhcheck.site/index.php/Halaman/Tentang_Penyakit` | `Halaman.Tentang_Penyakit` | Public | None | HTML disease descriptions |
| `GET http://mhcheck.site/index.php/Halaman/Daftar_Penyakit` | `Halaman.Daftar_Penyakit` | Public | None | HTML disease catalog |
| `GET http://mhcheck.site/index.php/Halaman/Tentang_Kami` | `Halaman.Tentang_Kami` | Public | None | HTML about page |
| `GET http://mhcheck.site/index.php/Halaman/Cek_Psikologis` | `Halaman.Cek_Psikologis` | Public | None | HTML screening intro |
| `GET http://mhcheck.site/index.php/Halaman/podcast` | `Halaman.podcast` | Public | None | HTML podcast page |
| `GET http://mhcheck.site/index.php/Halaman/Diagnosa` | `Halaman.Diagnosa` | `ses_nama` | None | HTML symptom form or 302 redirect |
| `POST http://mhcheck.site/index.php/Daftar/daftar` | `Daftar.daftar` | Public | `Nama`, `Tanggal`, `JKelamin`, `Password`, `Email` | JSON validation or status |
| `GET http://mhcheck.site/index.php/Login/index` | `Login.index` | Public | None | HTML patient login form |
| `POST http://mhcheck.site/index.php/Login/auth` | `Login.auth` | Public | `Email`, `Password` | JSON `{"status": true}` or error classes |
| `GET http://mhcheck.site/index.php/Login/logout` | `Login.logout` | `ses_nama` | None | 302 redirect after session clear |
| `POST http://mhcheck.site/index.php/Diagnosa/tahapsatu` | `Diagnosa.tahapsatu` | `ses_nama` | `item[]` (selected `Id_Gejala` array) | HTML diagnosis result or 302 redirect |
| `POST http://mhcheck.site/index.php/Diagnosa/diagnosa_user` | `Diagnosa.diagnosa_user` | Patient flow | `gejala[]`, `IdPenyakit`, `IdUser`, `Persentase` | Persistence confirmation |
| `GET http://mhcheck.site/index.php/Admin/index` | `Admin.index` | Public | None | HTML or redirect to admin login |
| `GET http://mhcheck.site/index.php/Admin/Login` | `Admin.Login` | Public | None | HTML admin login form |
| `POST http://mhcheck.site/index.php/Admin/auth` | `Admin.auth` | Public | `Email`, `Password` | 302 redirect to dashboard or login |
| `GET http://mhcheck.site/index.php/Admin/logout` | `Admin.logout` | `ses_namaadmin` | None | 302 redirect after session clear |
| `GET http://mhcheck.site/index.php/Admin/dashboard` | `Admin.dashboard` | `ses_namaadmin` | None | HTML (`application/views/admin/v_dashboard.php`) |
| `GET http://mhcheck.site/index.php/Admin/profil` | `Admin.profil` | `ses_namaadmin` | None | HTML admin profile page |
| `POST http://mhcheck.site/index.php/Admin/ubahdata` | `Admin.ubahdata` | `ses_namaadmin` | `Aid`, `Anama`, `Ausername`, `Aemail`, `Acpasswordnew` | Redirect or status response |
| `GET http://mhcheck.site/index.php/Gejala/index` | `Gejala.index` | Admin | None | HTML (`application/views/admin/v_gejala.php`) |
| `GET http://mhcheck.site/index.php/Gejala/data_gejala` | `Gejala.data_gejala` | Admin | None | JSON symptom array |
| `GET http://mhcheck.site/index.php/Gejala/get_edit_gejala/G01` | `Gejala.get_edit_gejala` | Admin | Path param `$id` | JSON single symptom record |
| `POST http://mhcheck.site/index.php/Gejala/tambah` | `Gejala.tambah` | Admin | `KodeGejala`, `NamaGejala` | JSON `{"status": true}` or validation |
| `POST http://mhcheck.site/index.php/Gejala/ubah` | `Gejala.ubah` | Admin | `KodeGejala`, `NamaGejala` | JSON update status |
| `POST http://mhcheck.site/index.php/Gejala/hapus` | `Gejala.hapus` | Admin | Symptom ID | JSON delete status |
| `GET http://mhcheck.site/index.php/Hasil_Diagnosa/index` | `Hasil_Diagnosa.index` | Admin | None | HTML (`application/views/admin/v_diagnosa.php`) |
| `GET http://mhcheck.site/index.php/Hasil_Diagnosa/detail_diagnosa/1` | `Hasil_Diagnosa.detail_diagnosa` | Admin | Path param `$id` | HTML (`application/views/admin/v_detail_diagnosa.php`) |
| `GET http://mhcheck.site/index.php/Hasil_Diagnosa/data_diagnosa` | `Hasil_Diagnosa.data_diagnosa` | Admin | None | JSON diagnosis history list |
| `POST http://mhcheck.site/index.php/Hasil_Diagnosa/hapus` | `Hasil_Diagnosa.hapus` | Admin | Diagnosis ID | JSON delete status |
| `POST http://mhcheck.site/index.php/Hasil_Diagnosa/hapus_detail` | `Hasil_Diagnosa.hapus_detail` | Admin | Detail ID | JSON delete status |
| `POST http://mhcheck.site/index.php/Hasil_Diagnosa/cetak` | `Hasil_Diagnosa.cetak` | Admin or user | `id_diagnosa`, optional `awal`, `akhir` | PDF binary or printable HTML |
| `POST http://mhcheck.site/index.php/Hasil_Diagnosa/cetak_diagnosa` | `Hasil_Diagnosa.cetak_diagnosa` | Admin or user | Diagnosis identifier | PDF binary diagnosis sheet |

To satisfy all `README.md` feature requirements, reimplementations should also expose matching CRUD endpoints for Diseases (`Penyakit`) and Probabilities (`Probabilitas`) following the exact `Gejala` JSON pattern.

### AJAX Validation JSON Contract
Controllers implementing `validasi()` (`Daftar.validasi`, `Login.validasi`, `Gejala.validasi`) return JSON payloads coupling boolean status with Bootstrap 4 validation classes (`form-control is-valid` or `form-control is-invalid`) and localized Indonesian error messages:

```json
{
  "status": false,
  "cssnama": "form-control is-invalid",
  "cssemail": "form-control ",
  "csspass": "form-control ",
  "Wnama": "Nama Harus Di Isi"
}
```

### HTTP Status and CLI Exit Codes
Defined across `index.php` and `application/config/constants.php`:
- **HTTP 200**: Successful HTML view render, JSON AJAX payload, or PDF stream.
- **HTTP 302**: Unauthenticated guard redirect (`http://mhcheck.site/index.php/Login/index`, `http://mhcheck.site/index.php/Admin/Login`, `http://mhcheck.site/index.php/Admin/login`) or post-login redirect (`http://mhcheck.site/index.php/Admin/dashboard`).
- **HTTP 503**: Invalid `ENVIRONMENT` value or unresolvable system, application, or view directory during bootstrap.
- **CLI Exit Codes** (`application/config/constants.php`): `EXIT_SUCCESS` (`0`), `EXIT_ERROR` (`1`), `EXIT_CONFIG` (`3`), `EXIT_UNKNOWN_FILE` (`4`), `EXIT_UNKNOWN_CLASS` (`5`), `EXIT_UNKNOWN_METHOD` (`6`), `EXIT_USER_INPUT` (`7`), `EXIT_DATABASE` (`8`), auto-range `EXIT__AUTO_MIN` (`9`) to `EXIT__AUTO_MAX` (`125`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Six-Stage Naive Bayes Diagnostic Pipeline (`Diagnosa`)
`application/controllers/Diagnosa.php` decomposes mental illness inference into six chained methods invoked sequentially from `Diagnosa.tahapsatu`:
1. **`tahapsatu()`**: Enforces `ses_nama` session presence, runs private `validasi()`, fetches total disease count (`$jpenyakit = $this->M_Diagnosa->get_Jpenyakit()`) and disease records (`$npenyakit = $this->M_Diagnosa->get_penyakit()`), reads `$_POST['item']` into `$input` (length `$jinput2`), and computes per-disease numerator evidence arrays (`$arrayatas`) and denominator accumulators (`$arraybawah`).
2. **`perhitungandua($atas, $bawah, $jinput2, $input)`**: Combines per-symptom conditional probabilities and disease priors to produce the total evidence denominator (`$hasilakhir`) alongside each disease's unnormalized numerator (`$atas`).
3. **`perhitungantiga($atas, $hasilakhir, $jinput2, $input)`**: Divides each disease numerator by the total evidence (`$hasilakhirpembagian`, literally "final division result") to compute normalized Bayes likelihood terms.
4. **`perhitunganempat($hasilakhirpembagian, $jinput2, $input)`**: Aggregates the per-symptom probability contributions for every candidate disease across the `$jinput2` selected symptoms (`$hasilempat`).
5. **`perhitunganlima($hasilempat, $input)`**: Normalizes disease scores across all candidate illnesses into final posterior percentages (`$hasilakhirlima`, summing to 100%).
6. **`finalstep($hasilakhirlima, $input)`**: Selects the highest-scoring disease (`argmax`), binds its `Id_Penyakit`, `Nama_Penyakit`, confidence `Persentase`, and selected symptom list `$input`, and renders the result view.

Deterministic Naive Bayes reference implementation preserving the exact six-stage decomposition and preventing zero-division or underflow:

```python
def diagnose_naive_bayes(selected_symptoms, diseases, prob_table, eps=1e-6):
    # Stage 1 (tahapsatu): collect P(d) and P(g | d) for each disease d and symptom g
    jinput2 = len(selected_symptoms)
    atas, bawah = {}, {}
    for d in diseases:
        prior = d.prior if d.prior > 0 else (1.0 / len(diseases))
        per_sym = [max(prob_table.get((d.id, g), 0.0), eps) for g in selected_symptoms]
        atas[d.id] = [prior * p for p in per_sym]
        bawah[d.id] = sum(per_sym)
    # Stage 2 (perhitungandua): compute joint evidence per disease and total evidence
    joint = {d.id: prod(atas[d.id]) for d in diseases}
    hasilakhir = sum(joint.values())
    # Stage 3 (perhitungantiga): Bayes division numerator / evidence sum
    hasilakhirpembagian = {
        d.id: (joint[d.id] / hasilakhir if hasilakhir > 0 else 0.0) for d in diseases
    }
    # Stage 4 (perhitunganempat): aggregate disease scores across submitted symptoms
    hasilempat = {d.id: hasilakhirpembagian[d.id] for d in diseases}
    # Stage 5 (perhitunganlima): convert normalized posteriors to percentage [0, 100]
    total = sum(hasilempat.values())
    hasilakhirlima = {
        d.id: round((score / total) * 100.0, 2) if total > 0 else 0.0
        for d.id, score in hasilempat.items()
    }
    # Stage 6 (finalstep): rank descending and select primary diagnosis
    ranked = sorted(hasilakhirlima.items(), key=lambda kv: kv[1], reverse=True)
    return {"top_disease_id": ranked[0][0], "percentage": ranked[0][1], "all": ranked}
```

Following `finalstep`, `Diagnosa.diagnosa_user` accepts `$_POST['gejala']`, `IdPenyakit`, `IdUser`, and `Persentase` (sanitized via `htmlspecialchars($this->input->post(..., TRUE), ENT_QUOTES)`), inserting one parent diagnosis record and one detail row per symptom ID in `gejala`.

### 7.2 Authentication, Registration, and Profile Updates
- **Input Sanitization**: All form fields in `Admin`, `Daftar`, `Login`, `Gejala`, `Diagnosa`, and `Hasil_Diagnosa` pass through CodeIgniter's XSS filter (`$this->input->post($key, TRUE)`) wrapped in `htmlspecialchars(..., ENT_QUOTES)`.
- **Patient Registration (`Daftar.daftar`)**: Invokes `Daftar.validasi()`, parses birth date `Tanggal` into `DateTime`, computes `$usia = (new DateTime())->diff(new DateTime($tanggal))->y`, and inserts the patient record via `M_Daftar`.
- **Login Flows**: `Login.auth` checks `M_Login->cek_data($email, $password)` and returns JSON (`{"status": true}` on success; form CSS classes on failure). `Admin.auth` checks `M_Login->cek_login($email, $password)` and uses HTTP 302 redirects with session flashdata `'message'` on failure.
- **Conditional Password Update (`Admin.ubahdata`)**: Reads `Aid`, `Anama`, `Ausername`, `Aemail`, and `Acpasswordnew`. When `Acpasswordnew` is empty (`''`), updates only `Nama`, `username`, and `Email`; otherwise updates credentials as well.

### 7.3 Symptom Uniqueness, Dashboard Analytics, and Reporting
- **Symptom Creation (`Gejala.tambah`)**: Runs `Gejala.validasi()`, checks `M_Gejala->cek_kode($kodeg)`, inserts `['Id_Gejala' => $kodeg, 'nama_gejala' => $namag]` via `M_Gejala->tambah_data` only when `cek_kode` returns `false`, and responds with JSON `{"status": true}`.
- **Admin Dashboard Aggregation (`Admin.dashboard`)**: Iterates all rows from `M_Hasil_Diagnosa->nama_penyakit()`, calls `M_Hasil_Diagnosa->chart($value['Nama_Penyakit'])`, counts matching rows via `count($datachart)`, and collects counts in `$jmlchart` for chart rendering in `application/views/admin/v_dashboard.php`.
- **Conditional Date-Range PDF Export (`Hasil_Diagnosa.cetak`)**: Reads `id_diagnosa`, `awal`, and `akhir`. When `$awal == NULL || $akhir == NULL`, retrieves complete history via `M_Hasil_Diagnosa->data_pengguna($id)` and `M_Hasil_Diagnosa->penyakit_list_byid($id)`; when both dates are present, restricts results to the closed date interval `[awal, akhir]` before rendering via `application/libraries/Pdf.php` (TCPDF) or mPDF (`composer.json`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Setting | Source File | Observed Value | Reimplementation Guidance |
| :--- | :--- | :--- | :--- |
| `ENVIRONMENT` | `index.php` | `$_SERVER['CI_ENV']` or `'development'` | Set `CI_ENV=production` in production environments. |
| `$config['base_url']` | `application/config/config.php` | `'http://mhcheck.site/'` | Externalize to environment variable for local or cloud hosts. |
| `$config['index_page']` | `application/config/config.php` | `'index.php'` | Empty string when Apache rewrite rules strip `index.php`. |
| `$config['charset']` | `application/config/config.php` | `'UTF-8'` | Keep UTF-8 end-to-end across HTTP headers and database. |
| `$config['enable_hooks']` | `application/config/config.php` | `FALSE` | Unused (`application/config/hooks.php` empty). |
| `$db['default']` | `application/config/database.php` | `localhost`, `mhcj9124_dbcekpsikolog`, `mysqli` | Move credentials out of source control into environment variables. |
| `$config['migration_enabled']` | `application/config/migration.php` | `FALSE` (`migration_version = 0`) | Enable versioned SQL migrations in clean reimplementations. |
| Memcached defaults | `application/config/memcached.php` | `127.0.0.1`, port `11211`, weight `1` | Optional cache backend; not autoloaded by default. |
| XDebug port | `.vscode/launch.json` | TCP `9000` | Development-only PHP debugger listener. |

### Error Handling, Edge Cases, and Security Hardening
- **Bootstrap Failures**: Unrecognized `CI_ENV` returns HTTP 503 and exits with `1`; missing system, application, or view paths return HTTP 503 and exit with `3`. Runtime PHP errors append to `error_log` when configured on shared hosting.
- **Case-Sensitivity Bug**: `Admin.php` defines method `Admin.Login` (capitalized `L`), while `Admin.auth` redirects to `Admin.Login` and `Admin.dashboard` redirects to lowercase `login` (`http://mhcheck.site/index.php/Admin/login`). Normalize route method names to consistent lowercase in reimplementations to avoid 404 failures on case-sensitive Linux servers.
- **Numeric and Input Edge Cases**:
  - Submitting zero checkboxes (`item` unset or empty) must be rejected by `Diagnosa.validasi()` before `$_POST['item']` is indexed.
  - Missing `(Id_Penyakit, Id_Gejala)` probability pairs or all-zero likelihood sums would cause division by zero in `perhitungantiga` and `perhitunganlima`; apply epsilon smoothing (`1e-6`) and guard `hasilakhir > 0`.
  - Invalid `Tanggal` strings passed to `new DateTime($tanggal)` in `Daftar.daftar` throw an uncaught `Exception`; validate ISO `YYYY-MM-DD` dates and reject future dates.
  - Deleting a disease or symptom referenced by historical diagnoses must respect referential integrity (`ON DELETE RESTRICT` or soft delete).
- **Mandatory Security Fixes for Reimplementation**:
  - Remove hardcoded shared-hosting credentials from `application/config/database.php` and avoid deploying `.ftpquota` (`mhcheck.site/nhasoen25/.ftpquota`), `error_log`, or placeholder `home.htm`.
  - Replace raw credential lookups in `M_Login` with `password_hash()` and `password_verify()` using bcrypt or Argon2id.
  - Enforce session authorization on every mutating endpoint (`Gejala.tambah`, `Gejala.ubah`, `Gejala.hapus`, `Hasil_Diagnosa.hapus`, `Hasil_Diagnosa.hapus_detail`, `Diagnosa.diagnosa_user`, `Admin.ubahdata`) and enable CodeIgniter CSRF protection plus `HttpOnly` and `SameSite` session cookies.

### Deployment Architecture
The original repository reflects direct FTP deployment to shared Apache hosting (`mhcheck.site/nhasoen25/.ftpquota`). Apache rules in `.htaccess` route clean URLs into `index.php`, while `application/.htaccess`, `system/.htaccess`, and nested `index.html` files block direct HTTP access to PHP internals, logs, and caches.

## 9. Build, Run, Test, and Reimplementation Guide

### Build and Run Commands
```bash
# 1. Install Composer dependency declared in composer.json (mPDF ^8.0.2.0)
composer install --no-dev

# 2. Provision MySQL database matching application/config/database.php
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS mhcj9124_dbcekpsikolog CHARACTER SET utf8 COLLATE utf8_general_ci;"
mysql -u root -p mhcj9124_dbcekpsikolog < schema.sql

# 3. Serve locally on port 8000 (update base_url in application/config/config.php)
CI_ENV=development php -S localhost:8000 index.php
```

For Apache deployments, point `DocumentRoot` to the repository root containing `index.php` and `.htaccess`, verify `mod_rewrite` is enabled, and configure `application/config/database.php` and `application/config/config.php` for the target host. Optional step debugging attaches via `.vscode/launch.json` on port `9000`.

### Verification and Test Plan
The original repository contains no automated test suite. A reimplementation should add unit and integration tests covering:
1. **Naive Bayes Accuracy & Stability**: Verify `Diagnosa` stages 1 through 6 against hand-calculated posterior probabilities, single-symptom inputs, multi-symptom inputs, ties, and missing probability rows (zero-division guard).
2. **Auth & Session Isolation**: Confirm `Halaman.Diagnosa` and `Diagnosa.tahapsatu` reject unauthenticated or admin-only sessions; confirm `Admin.dashboard`, `Admin.profil`, `Gejala`, and `Hasil_Diagnosa` reject unauthenticated or patient-only sessions.
3. **Validation & CRUD Invariants**: Assert `Gejala.tambah` blocks duplicate `KodeGejala`, `Daftar.daftar` computes exact integer age from `Tanggal`, `Admin.ubahdata` preserves password when `Acpasswordnew` is blank, and `Hasil_Diagnosa.cetak` handles both null and bounded `[awal, akhir]` date filters.

### Ordered Reimplementation Roadmap
1. **Database Layer**: Create the seven tables from Section 5 with foreign keys and seed baseline diseases, symptoms, conditional probabilities, and a hashed admin account.
2. **Bootstrap & Config**: Stand up the MVC router, environment-driven database config, CSRF-protected sessions, and dual-role (`ses_nama` vs. `ses_namaadmin`) middleware.
3. **Auth & Account Flows**: Implement `Daftar`, `Login`, and `Admin` (`auth`, `logout`, `profil`, `ubahdata`) with JSON validation responses and `password_hash()`.
4. **Knowledge Base CRUD**: Implement `Gejala` (`index`, `data_gejala`, `get_edit_gejala`, `tambah`, `ubah`, `hapus`) plus matching Disease and Probability CRUD modules.
5. **Naive Bayes Engine**: Implement `Diagnosa` (`tahapsatu` through `finalstep` and `diagnosa_user`) and patient views (`Halaman`).
6. **Analytics & PDF Reports**: Implement `Admin.dashboard` chart counts, `Hasil_Diagnosa` listing and deletion endpoints, and PDF export (`cetak`, `cetak_diagnosa`).

### Grounded Source Provenance
- **Inspected Files**: `.gitignore`, `.htaccess`, `.vscode/launch.json`, `README.md`, `readme.rst`, `contributing.md`, `composer.json`, `license.txt`, `error_log`, `home.htm`, `index.php`, `mhcheck.site/nhasoen25/.ftpquota`, `application/.htaccess`, `system/.htaccess`, `application/index.html`, `system/index.html`, `application/cache/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/logs/index.html`, `system/fonts/index.html`, `application/config/autoload.php`, `application/config/config.php`, `application/config/constants.php`, `application/config/database.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/hooks.php`, `application/config/memcached.php`, `application/config/migration.php`, `application/config/mimes.php`, `application/config/profiler.php`, `application/config/smileys.php`, `application/config/user_agents.php`, `application/controllers/Admin.php`, `application/controllers/Daftar.php`, `application/controllers/Diagnosa.php`, `application/controllers/Gejala.php`, `application/controllers/Halaman.php`, `application/controllers/Hasil_Diagnosa.php`, `application/controllers/Login.php`, `application/libraries/Pdf.php`, `application/libraries/tcpdf/tcpdf_autoconfig.php`, `application/libraries/tcpdf/tcpdf_barcodes_1d.php`, `application/libraries/tcpdf/tcpdf_barcodes_2d.php`, `application/models/M_Admin.php`, `application/models/M_Daftar.php`, `application/models/M_Diagnosa.php`, `application/models/M_Gejala.php`, `application/views/admin/v_dashboard.php`, `application/views/admin/v_detail_diagnosa.php`, `application/views/admin/v_diagnosa.php`, `application/views/admin/v_gejala.php`, `assets/css/bootstrap-grid.css`, `assets/css/bootstrap-reboot.css`, `assets/css/bootstrap.css`, `assets/css/personal.css`, `assets/js/bootstrap.js`, `assets/js/datepicker.js`, `system/core/Benchmark.php`, `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/database/DB.php`, `system/database/DB_cache.php`, `system/database/DB_driver.php`, `system/database/DB_forge.php`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/helpers/date_helper.php`, `system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php`, `system/language/english/email_lang.php`, `system/libraries/Calendar.php`, `system/libraries/Cart.php`, `system/libraries/Driver.php`, `system/libraries/Email.php`.
- **Inspected Symbols**: `Admin` (`__construct`, `auth`, `logout`, `index`, `Login`, `dashboard`, `profil`, `ubahdata`), `Daftar` (`__construct`, `daftar`, `validasi`), `Diagnosa` (`__construct`, `tahapsatu`, `perhitungandua`, `perhitungantiga`, `perhitunganempat`, `perhitunganlima`, `finalstep`, `diagnosa_user`, `validasi`), `Gejala` (`__construct`, `index`, `data_gejala`, `get_edit_gejala`, `tambah`, `ubah`, `hapus`, `validasi`), `Halaman` (`__construct`, `index`, `Tentang_Penyakit`, `Daftar_Penyakit`, `Tentang_Kami`, `Cek_Psikologis`, `Diagnosa`, `podcast`), `Hasil_Diagnosa` (`__construct`, `index`, `detail_diagnosa`, `data_diagnosa`, `hapus`, `hapus_detail`, `cetak`, `cetak_diagnosa`), `Login` (`__construct`, `index`, `auth`, `logout`, `validasi`).