# mtungij/amaliriel-morogoro — Reimplementation Specification

- **Rank**: 63
- **Repository**: `mtungij/amaliriel-morogoro`
- **URL**: https://github.com/mtungij/amaliriel-morogoro
- **Commit / Snapshot**: `51cfc06669bf1f69c058cca7c94af506c00a96d8` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`mtungij/amaliriel-morogoro` is a multi-tenant, multi-branch microfinance and loan operations web application branded for **Amaliriel Morogoro** (`https://amaliriel.com/`, database `amaliriel_db`). It digitizes daily operations for lending institutions organized as companies, geographic regions, operational branches (named `blanch` in legacy identifiers), and field loan officers (named `Oficer`).

Core capabilities include:
- **Multi-tenant platform governance**: super-administrator account creation, lending company onboarding, cross-tenant branch and customer inspection, and cascading company removal.
- **Company administration**: company profile and logo management, sub-admin administration, region and branch setup, shareholder registration, working capital tracking, payment-method-partitioned company balances, and loan penalty accrual controls (`penart`).
- **Branch officer operations**: session-scoped branch dashboards, borrower group management, float allocation and inter-branch transfers, and branch expense recording.
- **Reporting and visualization**: server-rendered tabular reports (DataTables), printable PDF documents via mPDF, and branch customer breakdown bar charts via Chart.js.

**Explicit scope and non-goals**: The system is a traditional server-rendered PHP MVC monolith backed by relational SQL storage and server-side sessions. It does not implement token-based public REST APIs, mobile-money payment gateways, asynchronous message queues, or automated schema migrations (migrations are disabled in `application/config/migration.php`).

## 2. Tech Stack, Runtime, and Dependencies

The codebase is built on **CodeIgniter 3** (vendored directly inside the `system` tree under `system/core/CodeIgniter.php`) with PHP comprising 5.73 MB (549 files), JavaScript 3.33 MB (21 files), CSS 1.43 MB (21 files), and HTML templates (74 files).

- **Server runtime**: PHP `>= 5.3.7` minimum declared in `composer.json` (PHP `>= 5.6` recommended in `readme.rst`; modern reimplementations should target PHP 8.1 or newer with CodeIgniter 3 compatibility patches or an equivalent MVC framework).
- **Database engine**: MySQL (or MariaDB) accessed through CodeIgniter's Query Builder (`$query_builder = TRUE` in `application/config/database.php`).
- **Web server**: Apache HTTP Server with URL rewriting (`.htaccess`) and directory-access denial (`system/.htaccess`).
- **Frontend libraries**: Bootstrap (`assets/bootstrap/js/bootstrap.js`), DataTables (`assets/new/assets/datatables/datatables.bundle.css`, `assets/new/assets/datatables/basic.js`), Chart.js (`new Chart(...)` invoked by `assets/js/App.js`), plus datepicker, timepicker, and WYSIWYG form plugins.

### Composer Dependencies (`composer.json`)

| Vendor | Package | Constraint | Scope | Responsibility |
|---|---|---|---|---|
| `codeigniter` | `framework` | project root | metadata | CodeIgniter 3 MVC project declaration (MIT license) |
| `mpdf` | `mpdf` | `^8.2` | `require` | HTML-to-PDF rendering for branch and account statements |
| `paragonie` | `random_compat` | suggested | `suggest` | Cryptographic randomness polyfill on PHP 5 |
| `mikey179` | `vfsStream` | `1.1.*` | `require-dev` | Virtual filesystem mock for unit tests |
| `phpunit` | `phpunit` | `4.* \|\| 5.*` | `require-dev` | Unit test runner |

### Autoloaded CodeIgniter Components (`application/config/autoload.php`)

- **Libraries**: `database`, `session`, `form_validation`, `upload`, `cart`
- **Helpers**: `url`, `form`, `file`, `html`, `date`
- **Packages, Drivers, Config, Language, Models**: Empty arrays by default; controllers explicitly load `application/models/Queries.php` via `$this->load->model('queries')`.

## 3. Architecture, Directory Layout, and Module Structure

The application follows a **three-tier MVC monolith** with role-segregated controllers and a single consolidated data-access model (`Queries`). All HTTP requests enter `index.php`, delegate framework bootstrapping to `system/core/CodeIgniter.php`, dispatch to one of four controllers, query MySQL through `application/models/Queries.php`, and return HTML views, redirects, PDF streams, or JSON payloads.

| Module Path | Layer | Responsibility |
|---|---|---|
| `index.php` | Front Controller | Defines `ENVIRONMENT`, error reporting, and path constants (`SELF`, `BASEPATH`, `FCPATH`, `SYSDIR`, `APPPATH`, `VIEWPATH`); boots framework |
| `.htaccess`, `system/.htaccess` | HTTP Ingress | Clean-URL rewrite to `index.php`; denies direct HTTP access to internal framework files |
| `application/config/config.php` | Config | Base URL (`https://amaliriel.com/`), empty `index_page`, `REQUEST_URI` protocol, `UTF-8`, `MY_` subclass prefix |
| `application/config/database.php` | Config | Active connection group `default`, Query Builder toggle, MySQL connection parameters (`amaliriel_db`) |
| `application/config/routes.php` | Routing | Sets `default_controller` to `Welcome` method `employee_login`; disables URI dash translation |
| `application/config/autoload.php` | Config | Global library and helper autoload lists |
| `application/config/constants.php` | Config | File permissions, `fopen` mode constants, and standard CLI and boot exit codes (`EXIT_SUCCESS` through `EXIT_DATABASE`) |
| `application/config/migration.php`, `application/config/memcached.php`, `application/config/hooks.php`, `application/config/mimes.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/profiler.php`, `application/config/smileys.php`, `application/config/user_agents.php` | Config | Framework ancillary configurations (disabled migrations, local Memcached defaults, upload MIME map, transliteration, user-agent tables) |
| `application/controllers/Welcome.php` | Controller | Public entry and authentication handler (`employee_login`) |
| `application/controllers/Super_admin.php` | Controller | Platform-wide super-user and tenant company lifecycle (`Super_admin`) |
| `application/controllers/Admin.php` | Controller | Tenant company configuration, branches, regions, shareholders, capital, balances, and loan penalties |
| `application/controllers/Oficer.php` | Controller | Branch-scoped officer portal for customers, borrower groups, float transfers, and expenses |
| `application/models/Queries.php` | Data Model | Centralized SQL Query Builder repository serving all controllers |
| `application/views/admin/account_statement.php`, `application/views/admin/account_type.php`, `application/views/admin/all_blanch_income.php`, `application/views/admin/all_customer.php` | Views | Admin server-side PHP view templates for statements, account types, branch income, and customer listings |
| `assets/js/App.js` | Client Analytics | Fetches customer aggregates by branch and renders the 6-series Chart.js bar graph via `drawGraph` |
| `assets/js/app/app.js`, `assets/js/app/app_dashboard.js`, `assets/js/app/app_form.js`, `assets/js/app/app_wizard.js` | Client UI | Interactive dashboard, form, and multi-step wizard behaviors |
| `assets/new/assets/datatables/basic.js`, `assets/new/assets/datatables/headers.js`, `assets/new/assets/datatables/paginations.js`, `assets/new/assets/datatables/datatables.bundle.css` | Client Tables | DataTables initialization, pagination, and styling for financial tables |
| `assets/css/app-skin.css`, `assets/css/bootstrap-timepicker.css`, `assets/css/bootstrap-wysihtml5.css`, `assets/css/datepicker.css`, `assets/bootstrap/js/bootstrap.js` | Client Styling | Theme skin, Bootstrap JS widgets, datepicker, timepicker, and rich text styling |
| `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/core/Benchmark.php` | Framework Core | CodeIgniter 3 lifecycle engine, global helper functions, config loader, and timing benchmarks |
| `system/database/DB.php`, `system/database/DB_driver.php`, `system/database/DB_cache.php`, `system/database/DB_forge.php` | Database Engine | Database factory, driver abstraction, query caching, and schema forge utilities |
| `system/libraries/Calendar.php`, `system/libraries/Cart.php`, `system/libraries/Driver.php`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php` | Framework Libraries | Standard CodeIgniter libraries, helpers, and English localization strings |
| `system/sessions/ci_session0001emn44q92tqsg6risd7m3ggt95cvv`, `system/sessions/ci_session000fsh9ul64chskvhvcn4mkemkcbbr8p`, `system/sessions/ci_session000mnrc5hfq64jpmjj2c2sohru56g1s4` | Runtime Artifacts | File-backed CodeIgniter session records erroneously committed to Git (accounting for most of the 196,254 repository files) |
| `application/cache/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/libraries/index.html`, `system/index.html`, `system/fonts/index.html`, `assets/images/back_disabled.html`, `assets/images/back_enabled.html`, `assets/images/back_enabled_hover.html`, `assets/images/forward_disabled.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-2.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-3.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-4.html` | Guards & Stubs | Static HTML directory-listing guards and placeholder asset responses |

## 4. Entry Points and Execution Flow

### Entry Points
1. **HTTP Front Controller (`index.php`)**: Serves every web request rewritten by `.htaccess`. Also acts as the CLI entry point by detecting `defined('STDIN')` and normalizing the working directory via `chdir(dirname(__FILE__))`.
2. **Default Landing Route (`application/config/routes.php`)**: Maps root requests to controller `Welcome` (`application/controllers/Welcome.php`), method `employee_login`.
3. **Role Portal Entry Controllers**:
   - `Super_admin.index` in `application/controllers/Super_admin.php`
   - `index` in `application/controllers/Admin.php`
   - `index` in `application/controllers/Oficer.php`
4. **Client Analytics Script (`assets/js/App.js`)**: Executes immediately on dashboard page load, issuing an asynchronous `fetch` call and invoking `drawGraph`.

### End-to-End Request Lifecycle

```text
HTTP Request -> .htaccess (rewrite) -> index.php
  1. Resolve ENVIRONMENT from $_SERVER['CI_ENV'] (default: 'development')
  2. Apply error_reporting and display_errors policy; abort HTTP 503 if invalid
  3. Validate $system_path, $application_folder, $view_folder -> define BASEPATH, APPPATH, VIEWPATH
  4. require_once system/core/CodeIgniter.php
  5. Load application/config/config.php, routes.php, database.php, autoload.php
  6. Autoload libraries (database, session, form_validation, upload, cart) and helpers
  7. Route REQUEST_URI -> Controller::method(positional_args)
  8. Controller loads application/models/Queries.php, reads session (empl_id, blanch_id, comp_id)
  9. Queries executes MySQL Query Builder statements against amaliriel_db
 10. Controller renders PHP view, streams mPDF document, emits JSON, or sends HTTP 302 redirect
```

For browser analytics, the rendered dashboard loads `assets/js/App.js`, which fetches JSON branch-level customer metrics and constructs a Chart.js bar graph inside the `#myChart` canvas element.

## 5. Core Data Models, Schemas, and State

All domain persistence resides in the MySQL database `amaliriel_db` queried via `application/models/Queries.php`. Because SQL migrations are disabled (`$config['migration_enabled'] = FALSE` in `application/config/migration.php`), the relational schema below is reconstructed directly from controller parameter signatures, `Queries` method invocations, view templates, and `assets/js/App.js` payload fields.

### Core Entities

| Entity | Primary Key | Tenant Scope | Key Fields & Relationships |
|---|---|---|---|
| Super User | `super_id` | Global | `email`, `password` (legacy SHA-1 hash in `create_superUser`; upgrade to bcrypt or Argon2id) |
| Company | `comp_id` | Self | Company profile metadata, `comp_logo` filename (managed by `Admin` `update_company_profile` and `Super_admin` `register_company`, `delete_company`) |
| Region | `region_id` | `comp_id` | Geographic region name; parent grouping for branches (`Admin` `region`, `create_region`) |
| Branch (`blanch`) | `blanch_id` | `comp_id` | `blanch_name`, `region_id`, `comp_id`; retrieved by `Queries` `get_blanchData($blanch_id)` |
| Employee (`Oficer` or Manager) | `empl_id` | `comp_id`, `blanch_id` | Credentials, role (admin, sub-admin, officer), retrieved by `Queries` `get_manager_data($empl_id)` |
| Customer | `customer_id` | `comp_id`, `blanch_id` | Gender (`male` or `female`), lifecycle `status` (`active`, `pending`, `closed`), optional `group_id` |
| Borrower Group | `group_id` | `comp_id`, `blanch_id` | Group lending unit created, modified, and deleted in `application/controllers/Oficer.php` |
| Loan | `loan_id` | `comp_id`, `blanch_id` | Borrower `customer_id`, principal, interest, `penat_status` (penalty accrual flag controlled by `start_penart`, `stop_penart`, `update_penart_status`) |
| Shareholder | `share_id` | `comp_id` | Equity holder records managed via `Admin` `shareHolder` and `create_shareHolder` |
| Capital & Company Balance | `cap_id`, `(comp_id, pay_method)` | `comp_id` | Capital injections (`create_capital`) and running liquidity balance partitioned by `pay_method` (`amount`, `total_remain` via `insert_company_balance` and `update_company_balance`) |
| Float Transfers | `trans_id` | `comp_id`, `blanch_id` | Operational float allocations across four explicit tables purged by `Super_admin`: `tbl_trans_out`, `tbl_transfor_blanch_company`, `tbl_transfor_blanch_blanch`, `tbl_transfor` |
| Branch Expense | `ex_id` | `comp_id`, `blanch_id` | Operating expenditure records managed via `Oficer` `expenses`, `create_expenses`, `modify_expences` |
| Account Types & Statements | `account_id` | `comp_id`, `blanch_id` | Payment channel accounts, statements (`application/views/admin/account_statement.php`), account categories (`application/views/admin/account_type.php`), and branch income (`application/views/admin/all_blanch_income.php`) |

### Reference Relational DDL (Core Multi-Tenant Tables)

```sql
CREATE TABLE tbl_company (
  comp_id INT AUTO_INCREMENT PRIMARY KEY,
  comp_name VARCHAR(150) NOT NULL,
  comp_logo VARCHAR(255) DEFAULT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE TABLE tbl_blanch (
  blanch_id INT AUTO_INCREMENT PRIMARY KEY,
  comp_id INT NOT NULL,
  region_id INT DEFAULT NULL,
  blanch_name VARCHAR(120) NOT NULL,
  INDEX idx_blanch_comp (comp_id)
);
CREATE TABLE tbl_company_balance (
  balance_id INT AUTO_INCREMENT PRIMARY KEY,
  comp_id INT NOT NULL,
  pay_method VARCHAR(64) NOT NULL,
  total_remain DECIMAL(15,2) NOT NULL DEFAULT 0.00,
  UNIQUE KEY uq_comp_method (comp_id, pay_method)
);
CREATE TABLE tbl_loan (
  loan_id INT AUTO_INCREMENT PRIMARY KEY,
  comp_id INT NOT NULL,
  blanch_id INT NOT NULL,
  customer_id INT NOT NULL,
  penat_status VARCHAR(20) NOT NULL DEFAULT 'stopped'
);
```

### State Invariants
- **Strict tenant isolation**: Every operational row (`blanch`, employee, customer, group, loan, shareholder, capital, balance, transfer, expense) carries `comp_id`. Officer-scoped records additionally bind `blanch_id`.
- **Session state**: Authenticated officer sessions store `empl_id` and `blanch_id`; `Oficer` `index()` authoritatively resolves `comp_id` and `blanch_id` from `get_manager_data($empl_id)` rather than trusting client-supplied parameters.
- **Customer status partition**: For any branch, `total_customers` equals the sum of gender partitions (`total_male + total_female`) and lifecycle partitions (`total_active + total_pending + total_closed`).
- **Balance ledger uniqueness**: Company liquidity is keyed by `(comp_id, pay_method)`; first injection inserts via `insert_company_balance`, subsequent mutations update `total_remain` via `update_company_balance`.
- **Penalty state**: A loan's `penat_status` transitions cleanly between active penalty accrual (`start_penart`) and halted accrual (`stop_penart`) via `update_penart_status($loan_id, $penat_status)`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

CodeIgniter maps URI segments directly to controller classes and public methods with `$config['index_page'] = ''`, `$config['uri_protocol'] = 'REQUEST_URI'`, and `$route['translate_uri_dashes'] = FALSE`. Legacy spellings (`Oficer`, `comapany`, `vie_all_customer`, `blanch`, `penart`, `transfar_amount`, `modify_expences`) MUST be preserved on routes if backward compatibility with existing views and bookmarks is required.

### Authentication & Super Admin Endpoints

| Method & Example URL | Controller Symbol | Inputs & Behavior |
|---|---|---|
| `GET https://amaliriel.com/` | `Welcome` `employee_login` | Default route (`application/config/routes.php`); renders employee login screen and establishes session |
| `GET https://amaliriel.com/super_admin/index` | `Super_admin.index` | Super-admin dashboard view |
| `GET https://amaliriel.com/super_admin/super_user` | `Super_admin.super_user` | Lists super-user accounts and creation form |
| `POST https://amaliriel.com/super_admin/create_superUser` | `Super_admin.create_superUser` | Validates `email`, `password`; hashes password; calls `Queries` `insert_superUser($data)` |
| `GET https://amaliriel.com/super_admin/all_company` | `Super_admin.all_company` | Lists all registered microfinance companies |
| `GET https://amaliriel.com/super_admin/comapany` | `Super_admin.comapany` | Renders company registration form |
| `POST https://amaliriel.com/super_admin/register_company` | `Super_admin.register_company` | Creates a new tenant company record |
| `GET https://amaliriel.com/super_admin/view_blanch/{comp_id}` | `Super_admin.view_blanch` | Displays branches belonging to `comp_id` |
| `GET https://amaliriel.com/super_admin/vie_all_customer/{comp_id}` | `Super_admin.vie_all_customer` | Displays all customers belonging to `comp_id` |
| `POST https://amaliriel.com/super_admin/delete_company/{comp_id}` | `Super_admin.delete_company` | Cascading purge of company and transfer tables (`delete_tbl_trans_out`, `delete_tbl_transfor_blanch_company`, `delete_tbl_transfor_blanch_blanch`, `delete_tbl_transfor`) |

### Company Admin Endpoints (`application/controllers/Admin.php`)

| Method & Example URL | Symbol | Inputs & Behavior |
|---|---|---|
| `GET https://amaliriel.com/admin/index` | `index` | Company admin dashboard with analytics chart and KPI summaries |
| `GET https://amaliriel.com/admin/sub_admin` | `sub_admin` | Sub-administrator listing and management view |
| `POST https://amaliriel.com/admin/start_penart/{loan_id}` | `start_penart` | Enables penalty accrual on `loan_id` via `update_penart_status` |
| `POST https://amaliriel.com/admin/stop_penart/{loan_id}` | `stop_penart` | Halts penalty accrual on `loan_id` via `update_penart_status` |
| `GET https://amaliriel.com/admin/print_branch` | `print_branch` | Generates printable branch report (mPDF output) |
| `GET https://amaliriel.com/admin/company_profile` | `company_profile` | Displays current company profile |
| `POST https://amaliriel.com/admin/update_company_profile/{comp_id}` | `update_company_profile` | Multipart form upload for `comp_logo` (`jpg\|jpeg\|png\|gif\|pdf`) and profile update |
| `POST https://amaliriel.com/admin/change_password` | `change_password` | Updates admin password after verifying `oldpass` via callback `password_check($oldpass)` |
| `GET https://amaliriel.com/admin/region`, `POST https://amaliriel.com/admin/create_region` | `region`, `create_region` | Lists and creates geographic regions |
| `GET https://amaliriel.com/admin/blanch`, `POST https://amaliriel.com/admin/create_blanch` | `blanch`, `create_blanch` | Lists and creates company branches |
| `GET https://amaliriel.com/admin/shareHolder`, `POST https://amaliriel.com/admin/create_shareHolder` | `shareHolder`, `create_shareHolder` | Lists and registers shareholders |
| `GET https://amaliriel.com/admin/capital`, `POST https://amaliriel.com/admin/create_capital` | `capital`, `create_capital` | Lists capital entries; inserts capital and updates company balance (`insert_company_balance`, `update_company_balance`) |
| `GET https://amaliriel.com/admin/table` | `table` | Renders tabular DataTables report view |

### Branch Officer Endpoints (`application/controllers/Oficer.php`)

| Method & Example URL | Symbol | Inputs & Behavior |
|---|---|---|
| `GET https://amaliriel.com/oficer/index` | `index` | Officer home resolving `empl_id`, `comp_id`, `blanch_id` via `Queries` |
| `GET https://amaliriel.com/oficer/mycustomer` | `mycustomer` | Lists customers assigned to the officer's branch |
| `GET https://amaliriel.com/oficer/view_blanchPanel/{blanch_id}` | `view_blanchPanel` | Renders branch-specific operational dashboard |
| `GET https://amaliriel.com/oficer/group`, `POST https://amaliriel.com/oficer/create_group`, `POST https://amaliriel.com/oficer/modify_group/{group_id}`, `POST https://amaliriel.com/oficer/delete_group/{group_id}` | `group`, `create_group`, `modify_group`, `delete_group` | Full lifecycle management of borrower groups |
| `GET https://amaliriel.com/oficer/transfar_amount`, `POST https://amaliriel.com/oficer/create_float`, `POST https://amaliriel.com/oficer/modify_float/{trans_id}`, `POST https://amaliriel.com/oficer/delete_float/{trans_id}` | `transfar_amount`, `create_float`, `modify_float`, `delete_float` | Branch float transfer viewing, creation, editing, and deletion |
| `GET https://amaliriel.com/oficer/expenses`, `POST https://amaliriel.com/oficer/create_expenses`, `POST https://amaliriel.com/oficer/modify_expences/{ex_id}` | `expenses`, `create_expenses`, `modify_expences` | Branch expense listing, recording, and modification |

### JSON Analytics Contract (`assets/js/App.js`)

`assets/js/App.js` sends `GET https://mikoposoft.com/admin/get_all_customer_record` (reimplementation MUST target `GET https://amaliriel.com/admin/get_all_customer_record` or a relative path derived from `base_url`) and expects a JSON array of branch summaries:

```json
[
  {
    "blanch_name": "Morogoro Main",
    "total_customers": 140,
    "total_male": 62,
    "total_female": 78,
    "total_active": 95,
    "total_pending": 15,
    "total_closed": 30
  }
]
```

### CLI Protocol & Exit Status Codes

CodeIgniter supports CLI invocation via `php index.php <controller> <method> [args]`. Standard exit codes are defined in `application/config/constants.php`:

- `0` (`EXIT_SUCCESS`): normal termination
- `1` (`EXIT_ERROR`): generic error or invalid `ENVIRONMENT` in `index.php`
- `3` (`EXIT_CONFIG`): missing system, application, or view directory during boot
- `4`–`8`: `EXIT_UNKNOWN_FILE` (4), `EXIT_UNKNOWN_CLASS` (5), `EXIT_UNKNOWN_METHOD` (6), `EXIT_USER_INPUT` (7), `EXIT_DATABASE` (8); auto-assigned range `9`–`125` (`EXIT__AUTO_MIN`–`EXIT__AUTO_MAX`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Officer Session Context Resolution (`application/controllers/Oficer.php`)

On `Oficer` `index()`, the controller does not rely solely on cached session branch IDs. It re-hydrates canonical tenant and branch ownership from the database using the authenticated employee ID:

```php
function oficer_index():
    load_model('queries')
    empl_id = session.userdata('empl_id')
    if empty(empl_id):
        redirect_to_login()
    manager_data = queries.get_manager_data(empl_id)
    comp_id = manager_data.comp_id
    blanch_id = manager_data.blanch_id
    company_data = queries.get_companyData(comp_id)
    blanch_data = queries.get_blanchData(blanch_id)
    render_dashboard(manager_data, company_data, blanch_data)
```

In reimplementation, apply this exact session guard and tenant-ownership verification to every `Admin` and `Oficer` action (`view_blanchPanel`, `modify_group`, `delete_group`, `modify_float`, `delete_float`, `modify_expences`) so URL path parameters cannot cross tenant or branch boundaries.

### 7.2 Super-User Onboarding & Validation (`application/controllers/Super_admin.php`)

`Super_admin.create_superUser()` executes CodeIgniter's `form_validation` pipeline with `<div class="text-danger">` error delimiters, requiring non-empty `email` and `password`. When valid, the legacy code reads `$this->input->post()`, replaces `password` with `sha1(...)`, and invokes `queries->insert_superUser($data)`.

Reimplementation MUST improve two aspects while preserving behavior:
1. Explicitly whitelist accepted fields (`email`, `password`, and defined profile columns) instead of passing raw POST arrays to SQL insertion.
2. Hash new passwords using `password_hash($password, PASSWORD_DEFAULT)` and, if migrating existing databases, support legacy SHA-1 verification with automatic rehash on login.

### 7.3 Cascading Multi-Tenant Deletion (`Super_admin.delete_company`)

Because legacy MySQL tables lack `ON DELETE CASCADE` foreign keys, `Super_admin.delete_company($comp_id)` coordinates explicit per-table deletion helpers (`delete_tbl_trans_out`, `delete_tbl_transfor_blanch_company`, `delete_tbl_transfor_blanch_blanch`, `delete_tbl_transfor`) alongside customer, branch, and company removal. Reimplementation MUST execute the entire purge inside a single ACID transaction:

```sql
START TRANSACTION;
DELETE FROM tbl_trans_out WHERE comp_id = ?;
DELETE FROM tbl_transfor_blanch_company WHERE comp_id = ?;
DELETE FROM tbl_transfor_blanch_blanch WHERE comp_id = ?;
DELETE FROM tbl_transfor WHERE comp_id = ?;
-- Delete dependent loans, expenses, groups, customers, capital, balances, branches, employees
DELETE FROM tbl_company WHERE comp_id = ?;
COMMIT;
```

If any step fails, roll back immediately and report a structured database failure without leaving orphaned tenant rows.

### 7.4 Capital Injection & Payment-Method Balance Ledger (`application/controllers/Admin.php`)

Company cash liquidity is partitioned per `(comp_id, pay_method)`. When `create_capital()` records a capital deposit of `$amount` into `$pay_method`:

```text
function apply_capital(comp_id, amount, pay_method):
    BEGIN TRANSACTION
    insert_capital_record(comp_id, amount, pay_method)
    existing = select_company_balance_for_update(comp_id, pay_method)
    if existing is null:
        insert_company_balance(comp_id, amount, pay_method)
    else:
        total_remain = existing.total_remain + amount
        update_company_balance(comp_id, total_remain, pay_method)
    COMMIT
```

Using row-level locking (`SELECT ... FOR UPDATE`) prevents lost updates when concurrent deposits or float disbursements modify the same payment method.

### 7.5 Loan Penalty Accrual Control (`application/controllers/Admin.php`)

Penalty toggles follow a clean two-command state machine delegating to `update_penart_status($loan_id, $penat_status)`:
- `start_penart($loan_id)` transitions the loan's `penat_status` to active accrual after verifying `$loan_id` belongs to the authenticated admin's `comp_id`.
- `stop_penart($loan_id)` transitions `penat_status` to stopped, preventing further daily late-fee accumulation while preserving previously accrued penalty balances.

### 7.6 Company Logo Upload Pipeline (`update_company_profile`)

`Admin` `update_company_profile($comp_id)` checks `$_FILES['comp_logo']['name']`. When present, it initializes CodeIgniter's `upload` library with `allowed_types = 'jpg|jpeg|png|gif|pdf'` and invokes `do_upload('comp_logo')`, persisting `$uploadData['file_name']` as `$comp_logo`. For a secure reimplementation: restrict logos to raster image MIME types (`jpg`, `jpeg`, `png`, `gif`), enforce maximum file size, enable `encrypt_name = TRUE` to prevent path collisions and directory traversal, and store uploads with non-executable permissions.

### 7.7 Branch Customer Analytics Chart (`assets/js/App.js`)

On load, `assets/js/App.js` fetches the branch aggregation JSON array, transposes row objects into seven parallel arrays (`blanch`, `total_customer`, `male_customer`, `female_customer`, `active_customer`, `pending_customer`, `close_customer`), and calls `drawGraph(...)`. `drawGraph` grabs the 2D context of `#myChart` and constructs a grouped Chart.js `bar` chart with six labeled datasets (`# Total customer`, `# Total Male `, `# Total Female `, `# Active Customer `, `# Pending Customer `, `# Closed Customer `), cycling a fixed 6-color RGBA palette with `borderWidth: 1` and `options.scales.y.beginAtZero = true`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| File | Key Setting | Observed Value | Reimplementation Guidance |
|---|---|---|---|
| `index.php` | `$_SERVER['CI_ENV']` -> `ENVIRONMENT` | `'development'` (default) | Set `'production'` in live web-server env |
| `application/config/config.php` | `$config['base_url']` | `'https://amaliriel.com/'` (commented `'http://localhost:8025/'`) | Externalize via environment variable |
| `application/config/config.php` | `$config['index_page']`, `uri_protocol`, `charset`, `enable_hooks` | `''`, `'REQUEST_URI'`, `'UTF-8'`, `FALSE` | Keep clean URLs; enable CSRF and secure cookies |
| `application/config/database.php` | `$db['default']` | `localhost`, user `james`, pass `phamasoft`, DB `amaliriel_db` | Remove hardcoded credentials; inject via env vars |
| `application/config/routes.php` | `$route['default_controller']` | `Welcome` method `employee_login` | Add explicit `404_override` handler |
| `application/config/migration.php` | `$config['migration_enabled']` | `FALSE`, type `'timestamp'`, table `'migrations'` | Enable versioned SQL migrations for schema reproducibility |
| `application/config/memcached.php` | `default` server | `127.0.0.1` port `11211`, weight `1` | Optional session and cache store in production |

### Error Handling Taxonomy
- **Bootstrap configuration errors (`index.php`)**: Unknown `ENVIRONMENT` sends HTTP 503 and exits with code `1` (`EXIT_ERROR`). Missing `system`, `application`, or `views` directory sends HTTP 503 and exits with code `3` (`EXIT_CONFIG`).
- **Environment error verbosity**: `'development'` sets `error_reporting(-1)` and `display_errors = 1`; `'testing'` and `'production'` set `display_errors = 0` and mask `E_NOTICE`, `E_DEPRECATED`, `E_STRICT`, `E_USER_NOTICE`, and `E_USER_DEPRECATED`.
- **Input validation errors**: Handled via CodeIgniter `form_validation` with Bootstrap `<div class="text-danger">...</div>` error delimiters and flash-session feedback on redirect.
- **Database errors**: Controlled by `db_debug` in `application/config/database.php`; MUST be `FALSE` in production to avoid leaking SQL syntax or credentials.

### Critical Edge Cases & Deployment Hardening
1. **Committed session files**: Over 190,000 file-based sessions (such as `system/sessions/ci_session0001emn44q92tqsg6risd7m3ggt95cvv`) are checked into Git inside the webroot. Relocate `sess_save_path` outside the public document root (or back sessions with MySQL or Memcached), configure periodic garbage collection, and ignore runtime session artifacts in version control.
2. **Hardcoded external analytics host**: `assets/js/App.js` hardcodes `https://mikoposoft.com/admin/get_all_customer_record`, causing CORS failures or cross-deployment data leaks when hosted at `https://amaliriel.com/`. Replace with a same-origin URL derived from `base_url` and enforce admin session authentication on the endpoint.
3. **Password and credential hygiene**: Replace unsalted `sha1()` in `Super_admin.create_superUser` and `Admin.change_password` with `password_hash()`, and rotate the committed database credentials from `application/config/database.php`.
4. **Access control and IDOR**: Verify active session role and `comp_id` or `blanch_id` ownership before processing parameterized URLs (`$comp_id`, `$blanch_id`, `$loan_id`, `$group_id`, `$trans_id`, `$ex_id`).
5. **Apache deployment**: Enable `mod_rewrite` for `.htaccess`, preserve `system/.htaccess` deny directives, disable directory indexing, serve exclusively over HTTPS with `HttpOnly` and `Secure` session cookies, and run PHP-FPM or Apache `mod_php` with `CI_ENV=production`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Install PHP dependencies (mPDF, PHPUnit, vfsStream)
composer install

# 2. Provision MySQL database matching application/config/database.php
mysql -u root -p -e "CREATE DATABASE amaliriel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 3. Run locally on port 8025 (matches commented base_url in application/config/config.php)
CI_ENV=development php -S localhost:8025 index.php

# 4. Run unit test suite (requires PHPUnit per composer.json)
phpunit
```

For Apache deployment, point the virtual host document root to the directory containing `index.php` and `.htaccess`, set `SetEnv CI_ENV production`, configure `base_url` in `application/config/config.php`, and verify write permissions on the externalized session and logo-upload directories (`0755` directories, `0644` files per `application/config/constants.php`).

### Ordered Reimplementation Steps
1. **Bootstrap & Config**: Stand up the front controller (`index.php`), `.htaccess` URL rewriter, environment-driven config (`application/config/config.php`, `application/config/database.php`), autoloading (`application/config/autoload.php`), and routing (`application/config/routes.php`).
2. **Schema & Migrations**: Enable migrations (`application/config/migration.php`) and define versioned DDL for companies, regions, branches, employees, super users, customers, borrower groups, loans, shareholders, capital, company balances, expenses, and the four transfer tables (`tbl_trans_out`, `tbl_transfor_blanch_company`, `tbl_transfor_blanch_blanch`, `tbl_transfor`) with `comp_id` indexes.
3. **Authentication & Session Layer**: Implement `application/controllers/Welcome.php` (`employee_login`), secure password hashing, role-based middleware (Super Admin, Admin, Officer), and out-of-webroot session storage.
4. **Data Repository (`application/models/Queries.php`)**: Implement parameterized Query Builder methods (`get_manager_data`, `get_companyData`, `get_blanchData`, `insert_superUser`, plus CRUD, balance ledger upserts, customer aggregations, and transactional company deletion).
5. **Role Controllers**: Implement `application/controllers/Super_admin.php`, `application/controllers/Admin.php` (including sanitized logo upload, password check, penalty toggling, capital ledger, and mPDF `print_branch`), and `application/controllers/Oficer.php` (groups, floats, expenses, branch panel).
6. **Views, Tables & Charts**: Build server-side admin and officer views (`application/views/admin/account_statement.php`, `application/views/admin/account_type.php`, `application/views/admin/all_blanch_income.php`, `application/views/admin/all_customer.php`), wire DataTables (`assets/new/assets/datatables/basic.js`), and implement same-origin branch analytics feeding `assets/js/App.js` (`drawGraph`).
7. **Verification**: Add PHPUnit tests covering tenant isolation, password hashing and `password_check`, balance ledger concurrency, penalty transitions, cascading `delete_company` atomicity, and analytics JSON output matching `drawGraph`.

### Grounded Source Provenance

- **Inspected Root & Manifest Files**: `index.php`, `composer.json`, `.htaccess`, `readme.rst`, `contributing.md`, `license.txt`
- **Inspected Configuration Files**: `application/config/autoload.php`, `application/config/config.php`, `application/config/constants.php`, `application/config/database.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/hooks.php`, `application/config/memcached.php`, `application/config/migration.php`, `application/config/mimes.php`, `application/config/profiler.php`, `application/config/routes.php`, `application/config/smileys.php`, `application/config/user_agents.php`
- **Inspected Controllers, Model & Views**: `application/controllers/Admin.php`, `application/controllers/Oficer.php`, `application/controllers/Super_admin.php`, `application/controllers/Welcome.php`, `application/models/Queries.php`, `application/views/admin/account_statement.php`, `application/views/admin/account_type.php`, `application/views/admin/all_blanch_income.php`, `application/views/admin/all_customer.php`
- **Inspected Frontend & Framework Files**: `assets/js/App.js`, `assets/js/app/app.js`, `assets/js/app/app_dashboard.js`, `assets/js/app/app_form.js`, `assets/js/app/app_wizard.js`, `assets/bootstrap/js/bootstrap.js`, `assets/css/app-skin.css`, `assets/css/bootstrap-timepicker.css`, `assets/css/bootstrap-wysihtml5.css`, `assets/css/datepicker.css`, `assets/new/assets/datatables/basic.js`, `assets/new/assets/datatables/datatables.bundle.css`, `assets/new/assets/datatables/headers.js`, `assets/new/assets/datatables/paginations.js`, `system/.htaccess`, `system/core/Benchmark.php`, `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/database/DB.php`, `system/database/DB_cache.php`, `system/database/DB_driver.php`, `system/database/DB_forge.php`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/helpers/cookie_helper.php`, `system/language/english/calendar_lang.php`, `system/language/english/date_lang.php`, `system/language/english/db_lang.php`, `system/libraries/Calendar.php`, `system/libraries/Cart.php`, `system/libraries/Driver.php`, `system/sessions/ci_session0001emn44q92tqsg6risd7m3ggt95cvv`, `system/sessions/ci_session000fsh9ul64chskvhvcn4mkemkcbbr8p`, `system/sessions/ci_session000mnrc5hfq64jpmjj2c2sohru56g1s4`
- **Inspected Guard & Placeholder Assets**: `application/cache/index.html`, `application/core/index.html`, `application/helpers/index.html`, `application/hooks/index.html`, `application/language/index.html`, `application/language/english/index.html`, `application/libraries/index.html`, `system/index.html`, `system/fonts/index.html`, `assets/images/back_disabled.html`, `assets/images/back_enabled.html`, `assets/images/back_enabled_hover.html`, `assets/images/forward_disabled.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-2.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-3.html`, `assets/bootstrap/fonts/glyphicons-halflings-regular-4.html`
- **Verified Symbols**: `drawGraph`, `index`, `sub_admin`, `start_penart`, `stop_penart`, `update_penart_status`, `print_branch`, `company_profile`, `update_company_profile`, `change_password`, `password_check`, `region`, `create_region`, `table`, `blanch`, `create_blanch`, `shareHolder`, `create_shareHolder`, `capital`, `create_capital`, `insert_company_balance`, `update_company_balance`, `mycustomer`, `view_blanchPanel`, `group`, `create_group`, `modify_group`, `delete_group`, `transfar_amount`, `create_float`, `modify_float`, `delete_float`, `expenses`, `create_expenses`, `modify_expences`, `Super_admin`, `Super_admin.index`, `Super_admin.super_user`, `super_user`, `Super_admin.create_superUser`, `create_superUser`, `Super_admin.all_company`, `all_company`, `Super_admin.view_blanch`, `view_blanch`, `Super_admin.vie_all_customer`, `vie_all_customer`, `Super_admin.comapany`, `comapany`, `Super_admin.register_company`, `register_company`, `Super_admin.delete_company`, `delete_company`, `Super_admin.delete_tbl_trans_out`, `delete_tbl_trans_out`, `Super_admin.delete_tbl_transfor_blanch_company`, `delete_tbl_transfor_blanch_company`, `Super_admin.delete_tbl_transfor_blanch_blanch`, `delete_tbl_transfor_blanch_blanch`, `Super_admin.delete_tbl_transfor`, `delete_tbl_transfor`.