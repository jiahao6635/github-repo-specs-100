# serch991177/solicitudesgamc.cochabamba.bo — Reimplementation Specification

- **Rank**: 33
- **Repository**: `serch991177/solicitudesgamc.cochabamba.bo`
- **URL**: https://github.com/serch991177/solicitudesgamc.cochabamba.bo
- **Commit / Snapshot**: `29bb4fba0fbbad994a759fadf994a6cf1749a4b7` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`solicitudesgamc.cochabamba.bo` is a server-rendered PHP web portal for the Gobierno Autónomo Municipal de Cochabamba (GAMC) in Bolivia, designed to manage municipal procurement requests (`solicitudes`) and supplier records (`proveedores_gamc`). Built as a CodeIgniter 3 MVC monolith backed by PostgreSQL, the system serves municipal staff (`funcionario`) and administrative users in Spanish under Bolivia local time (UTC-04:00).

**Core capabilities**:
- Session-gated staff authentication, registration, and logout workflows routed through `application/config/routes.php` and enforced by `login()` in `application/helpers/main_helper.php`.
- Administrative management of menu functions (`funciones`) with create, read, and update routes.
- Centralized relational persistence, dynamic joins, pagination, nested subqueries, dropdown formatting, and SQL write-audit hooks via `Main_Model` in `application/models/Main_model.php`.
- Structured storage of supplier compliance uploads across four document categories: awards (`adjudicaciones`), Bolivian tax IDs (`nit`), powers of attorney (`poder`), and state supplier registry files (`rupe`).
- Server-side PDF and barcode generation via `Pdf` in `application/libraries/Pdf.php`, wrapping vendored TCPDF.

**Scope and explicit non-goals**:
- Scope covers a classic LAMP-style or Apache-plus-PostgreSQL server-rendered PHP application with responsive HTML tables (`public/css/datatableresponsive.css`), form validation, and SMTP or PHP mail delivery.
- Non-goals: stateless JSON or JWT APIs, frontend single-page application frameworks, automated schema migrations (explicitly disabled in `application/config/migration.php`), and Memcached query or session caching (configured as an unused default in `application/config/memcached.php`).

## 2. Tech Stack, Runtime, and Dependencies

- **Language & Runtime**: PHP `>= 5.3.7` required by `composer.json` (PHP 5.6 or newer recommended by `readme.rst`; `mbstring` extension required for `mb_internal_encoding("UTF-8")` in `Welcome.__construct`).
- **Web Server**: Apache HTTP Server with URL rewriting enabled via `.htaccess` (aligned with `$config['index_page'] = ''`) and directory access denial in `application/.htaccess` and `system/.htaccess`.
- **Database**: PostgreSQL server on TCP port `5432` accessed via CodeIgniter's native `postgre` driver (`pgsql` PHP extension) with Query Builder enabled (`application/config/database.php`).
- **Locale & Encoding**: Default language `spanish`, character set `UTF-8`, and Bolivian timezone (IANA region `America`, zone `La_Paz`, UTC-04:00) set in `application/config/config.php`.

| Vendor | Package | Version Constraint | Scope | License | Manifest & Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `codeigniter` | `framework` | 3.x (vendored in `system`) | Runtime core | MIT | `composer.json` — MVC routing, sessions, email, form validation, PostgreSQL Query Builder |
| `tecnick.com` | `tcpdf` | `6.2.11` | Runtime vendored | LGPLv3 | `application/libraries/tcpdf/composer.json` — PDF generation (ISO 32000-1:2008) and 1D or 2D barcodes (QR, DataMatrix, PDF417) |
| `paragonie` | `random_compat` | Suggested | Optional polyfill | MIT | `composer.json` — CSPRNG polyfill on PHP 5.x |
| `mikey179` | `vfsStream` | `1.1.*` | Dev test | BSD | `composer.json` — Virtual filesystem mocking for unit tests |
| `phpunit` | `phpunit` | `4.*` or `5.*` | Dev test | BSD | `composer.json` — Unit test runner |

## 3. Architecture, Directory Layout, and Module Structure

The application follows CodeIgniter's single front-controller MVC architecture. Every HTTP request enters `index.php`, bootstraps `system/core/CodeIgniter.php`, autoloads core libraries (`database`, `email`, `session`, `form_validation`, `pdf`), helpers (`url`, `html`, `form`, `language`, `main`, `string`), Spanish language packs (`common`, `normal`), and the singleton generic repository `Main_Model` aliased as `$this->main`. Direct browsing of internal and upload directories is blocked via `.htaccess` rules and stub `index.html` files.

| Path (`referenced_paths`) | Layer | Responsibility & Exported Symbols |
| :--- | :--- | :--- |
| `index.php` | Front controller | Resolves `ENVIRONMENT`, configures PHP error reporting, defines `SELF`, `BASEPATH`, `FCPATH`, `SYSDIR`, `APPPATH`, `VIEWPATH`, bootstraps `system/core/CodeIgniter.php` |
| `.htaccess`, `application/.htaccess`, `system/.htaccess` | Web server config | Rewrites clean URLs into `index.php` and blocks direct HTTP access to application and framework PHP files |
| `application/config/autoload.php` | Bootstrap config | Registers autoloaded libraries, helpers, Spanish language catalogs, and `Main_Model` (`main`) |
| `application/config/config.php` | App config | Sets Bolivia timezone, `base_url`, clean URLs (`index_page = ''`), `REQUEST_URI` protocol, `spanish` locale, `UTF-8` charset, `MY_` subclass prefix, disables hooks |
| `application/config/database.php` | Data config | Configures default PostgreSQL connection (`proveedores_gamc` at `192.168.104.134`, port `5432`) and enables Query Builder |
| `application/config/routes.php` | Routing table | Maps default controller (`welcome`), auth routes, and administrative `funcion` CRUD routes |
| `application/config/constants.php` | System constants | Defines `SHOW_DEBUG_BACKTRACE`, POSIX file and directory modes, binary-safe `fopen` flags, and standardized exit codes `0` through `125` |
| `application/config/mimes.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/user_agents.php`, `application/config/smileys.php` | Lookup tables | Upload MIME allowlists, HTML doctypes, Unicode-to-ASCII transliteration maps, platform detection, and emoticon definitions |
| `application/config/hooks.php`, `application/config/memcached.php`, `application/config/migration.php`, `application/config/profiler.php` | Optional config | Disabled or inactive framework subsystems (hooks, Memcached `127.0.0.1:11211`, timestamp migrations, profiler) |
| `application/controllers/Welcome.php` | Controller | `Welcome` (`__construct`, `index`) — entry landing controller enforcing `funcionario` session guard and redirecting to `mis-datos` |
| `application/controllers/admin/Bienvenido.php` | Admin controller | Administrative welcome controller paired with `application/views/administrador/bienvenido/index.php` |
| `application/helpers/main_helper.php` | Helper | `login()` — renders login screen via `get_instance()` and terminates execution |
| `application/models/Main_model.php` | Data access | `Main_Model` — generic PostgreSQL CRUD, joins, pagination, nested subqueries, dropdown builder, and SQL audit methods |
| `application/libraries/Pdf.php`, `application/libraries/tcpdf/pdf.php` | PDF service | `Pdf` extending `TCPDF` (`__construct`) backed by vendored TCPDF `6.2.11` |
| `application/language/spanish/common_lang.php`, `application/language/spanish/normal_lang.php` | Localization | Autoloaded Spanish UI label and message dictionaries |
| `application/views/welcome_message.php`, `application/views/administrador/bienvenido/index.php` | Views | Server-rendered HTML templates for landing and admin dashboard views |
| `public/css/datatableresponsive.css`, `public/images/index.html`, `public/images/social/index.html` | Static assets | Responsive table styling and protected image asset directories |
| `uploads/adjudicaciones/index.html`, `uploads/nit/index.html`, `uploads/poder/index.html`, `uploads/rupe/index.html` | Document storage | Directory-listing guards marking the four supplier document upload buckets |
| `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/core/Benchmark.php` | Framework core | Request lifecycle, `get_instance()`, global helpers (`load_class`, `show_error`, `show_404`, `_error_handler`), `CI_Config`, and `CI_Benchmark` |
| `system/database/DB.php`, `system/database/DB_cache.php` | DB core | Database connection factory, Query Builder loader, and optional file query cache |
| `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/libraries/Calendar.php`, `system/language/english/calendar_lang.php` | Framework utilities | Bundled array and CAPTCHA helpers and calendar library |
| `user_guide/index.html`, `user_guide/overview/appflow.html` | Reference docs | Bundled static CodeIgniter HTML documentation |

## 4. Entry Points and Execution Flow

The sole executable entry point for both HTTP and CLI invocations is `index.php`.

**End-to-end request lifecycle**:
1. **Environment & Error Initialization (`index.php`)**: Reads `$_SERVER['CI_ENV']` (defaulting to `development`) into `ENVIRONMENT`. Configures `error_reporting` and `display_errors`; exits with HTTP 503 and code `1` on unknown environments.
2. **Path Resolution (`index.php`)**: If `STDIN` is defined (CLI mode), runs `chdir(dirname(__FILE__))`. Resolves canonical paths for `system`, `application`, and `views` via `realpath`, emitting HTTP 503 and exiting with code `3` (`EXIT_CONFIG`) if any directory is missing. Defines `SELF`, `BASEPATH`, `FCPATH`, `SYSDIR`, `APPPATH`, and `VIEWPATH`.
3. **Framework Bootstrap (`system/core/CodeIgniter.php`)**: Loads `system/core/Common.php` globals, initializes `CI_Benchmark` (`mark`), registers `_error_handler`, instantiates `CI_Config` (`application/config/config.php` setting Bolivia timezone and UTF-8), parses URI via `REQUEST_URI`, and resolves routes through `application/config/routes.php`.
4. **Autoload & Controller Construction (`application/config/autoload.php`)**: Instantiates the matched controller (default `Welcome`). Parent `CI_Controller` autoloads `database` (connecting PostgreSQL via `system/database/DB.php`), `email`, `session`, `form_validation`, `pdf` (`Pdf`), helpers (including `main`), Spanish language files, and `Main_Model` bound to `$this->main`.
5. **Session Guard & Dispatch (`Welcome`, `application/helpers/main_helper.php`)**: Controller constructors (such as `Welcome.__construct`) enforce `mb_internal_encoding("UTF-8")` and verify `$this->session->funcionario`. Unauthenticated requests invoke `login()`, which outputs the login HTML and exits immediately. Authenticated requests continue to the target action (e.g., `Welcome.index` redirecting to `mis-datos` or `admin` controllers executing `Main_Model` queries and rendering views or TCPDF output).

```text
HTTP or CLI Request -> index.php
  -> define ENVIRONMENT, BASEPATH, APPPATH, VIEWPATH
  -> require system/core/CodeIgniter.php
    -> load Common.php, CI_Benchmark, CI_Config, Router (routes.php)
    -> instantiate matched CI_Controller subclass
      -> autoload: database(postgre), email, session, form_validation, pdf
      -> autoload: helpers(url, html, form, language, main, string)
      -> autoload: lang(common, normal), model(Main_Model -> main)
      -> constructor guard: if empty(session->funcionario) then login() -> exit()
      -> execute action -> Main_Model SQL (PostgreSQL) -> HTML view or Pdf stream
```

## 5. Core Data Models, Schemas, and State

Because the application centralizes persistence in the schema-agnostic `Main_Model` repository (`application/models/Main_model.php`) and disables CodeIgniter migrations (`application/config/migration.php`), domain tables reside in the external PostgreSQL database `proveedores_gamc` rather than in repository DDL files. Reimplementation must preserve the following runtime state models, relational contracts, audit schema, and file storage structures.

**1. PostgreSQL Connection & Query Contract**:
- Database: `proveedores_gamc` (PostgreSQL `5432`), table prefix empty (`''`), non-persistent connections (`pconnect = FALSE`), Query Builder active (`$query_builder = TRUE`).
- PostgreSQL sequence support: `Main_Model.insert($table, $data, $seq = null)` explicitly accepts a sequence identifier `$seq` so inserts can return the newly generated primary key under PostgreSQL semantics.

**2. Session State Model**:
- Managed by CodeIgniter's autoloaded `session` library.
- Primary authorization invariant: `$this->session->funcionario` MUST be truthy (non-null, non-empty object or array representing the authenticated municipal staff member) for any protected controller to proceed past its constructor.
- Clearing `$this->session->funcionario` (via `cerrar-sesion`) transitions the user back to the unauthenticated state, where `login()` intercepts subsequent requests.

**3. SQL Audit Log Entity**:
- `Main_Model` defines three private audit writers (`audit_sql_insert`, `audit_sql_update`, `audit_sql_delete`) guarded by `$this->config->item('ignore_tables')`.
- Each audit entry captures the executed SQL string (`query`), database server timestamp expression (`date_time_query = 'NOW()'`), target `$table`, and for inserts the `$primaryKey` (`int`, default `0`).
- Commented legacy hooks in `Main_Model.update` document an alternate audit payload shape capturing operation label (`$operacion`, defaulting conceptually to `ACTUALIZAR`), table name, serialized pre-update record state (JSON transformed into `key=>value` pairs), and executed SQL from `$this->db->last_query()`.

**4. Administrative & Supplier Document Storage Domains**:
- **Menu Functions (`funcion`)**: Managed through the five `admin` `funcion` routes in `application/config/routes.php` (list, create form, insert, edit form, update).
- **Supplier Compliance Uploads**: Stored on local disk under four isolated buckets evidenced by directory-protection stubs:
  - `adjudicaciones` (`uploads/adjudicaciones/index.html`) — municipal contract award documents.
  - `nit` (`uploads/nit/index.html`) — Bolivian taxpayer identification certificates.
  - `poder` (`uploads/poder/index.html`) — legal power-of-attorney filings.
  - `rupe` (`uploads/rupe/index.html`) — state supplier registry certificates.
- File validation relies on the extension-to-MIME matrix in `application/config/mimes.php` (covering PDF, CSV, Excel `xls`, PowerPoint `ppt` and `pptx`, archives `gz` and `tar`, and executable script type detection).

```sql
-- Reimplementation baseline schema for SQL audit & admin function state
CREATE TABLE IF NOT EXISTS sql_audit_log (
    id              BIGSERIAL PRIMARY KEY,
    table_name      VARCHAR(128) NOT NULL,
    operation       VARCHAR(16)  NOT NULL,
    primary_key     BIGINT       DEFAULT 0,
    query           TEXT         NOT NULL,
    date_time_query TIMESTAMP    NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS funciones (
    id              SERIAL PRIMARY KEY,
    nombre          VARCHAR(150) NOT NULL,
    ruta            VARCHAR(255) NOT NULL,
    estado          BOOLEAN      NOT NULL DEFAULT TRUE
);
```

```php
# Main_Model parameter contracts (PHP 5.3+ associative arrays)
# $where:   array('col' => $val) | raw SQL predicate string | null
# $joins:   array of join specs (table, condition, optional join type) | null
# $order:   "col ASC" | "col DESC" | array | null
# $groupby: "col" | array('col1', 'col2') | null
# $select:  "col1, col2" | "*" | null
# $seq:     PostgreSQL sequence name string for insert_id() | null
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP Routes (`application/config/routes.php` & `application/controllers/Welcome.php`)

All HTTP endpoints use clean URLs (`$config['index_page'] = ''`, `$config['url_suffix'] = ''`, `$route['translate_uri_dashes'] = FALSE`) anchored at `base_url` (`http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/`). Unmatched routes fall back to CodeIgniter's built-in 404 handler (`404_override = ''`).

| HTTP Method & Endpoint URL | Controller Group | Controller | Method | Contract & Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/` | Root | `Welcome` (`application/controllers/Welcome.php`) | `index` | Default route; redirects authenticated `funcionario` to `mis-datos`, else renders login HTML via `login()` |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/bienvenido` | Root | `Welcome` (`application/controllers/Welcome.php`) | `index` | Explicit alias to `Welcome.index` |
| `GET or POST http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/iniciar-sesion` | `general` | `login` | `iniciar_sesion` | Renders login form and authenticates credentials to populate `$this->session->funcionario` |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/cerrar-sesion` | `general` | `login` | `logout` | Destroys staff session and returns to login flow |
| `GET or POST http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/registro` | `general` | `login` | `registro` | New account registration form and submission handler |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/funciones` | `admin` | `funcion` | `index` | Lists administrative menu functions |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/registrar-funcion` | `admin` | `funcion` | `registrar` | Displays function creation form |
| `POST http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/guardar-funcion` | `admin` | `funcion` | `guardar` | Validates and inserts a new function record |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/editar-funcion` | `admin` | `funcion` | `editar` | Displays edit form for a selected function |
| `POST http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/actualizar-funcion` | `admin` | `funcion` | `actualizar` | Validates and updates an existing function record |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/mis-datos` | Profile | Redirect target | Profile action | Post-login destination invoked by `redirect("mis-datos")` in `Welcome.index` |
| `GET http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/admin/bienvenido` | `admin` | `Bienvenido` (`application/controllers/admin/Bienvenido.php`) | `index` | Admin dashboard entry backed by `application/views/administrador/bienvenido/index.php` |

### Internal PHP Service & Model APIs

| Module | Symbol Signature | Return & Side Effects |
| :--- | :--- | :--- |
| `application/helpers/main_helper.php` | `login()` | Fetches controller via `get_instance()`, renders login view, calls `exit()` with HTML body |
| `application/libraries/Pdf.php` | `Pdf::__construct()` | Initializes `TCPDF` engine for PDF and barcode generation |
| `application/models/Main_model.php` | `get($table, $where=null, $joins=null)` | Single matching row (object or null) |
| `application/models/Main_model.php` | `getOrder($table, $order=null, $where=null, $joins=null)` | First row after applying `$order` |
| `application/models/Main_model.php` | `getSelect($table, $select=null, $where=null, $joins=null)` | Single projected row |
| `application/models/Main_model.php` | `getField($table, $field, $where=null)` | Single scalar field value |
| `application/models/Main_model.php` | `total($table, $where=null, $joins=null)` | Integer total row count |
| `application/models/Main_model.php` | `totalSelect($table, $select=null, $where=null, $joins=null)` | Integer count for custom `$select` expression |
| `application/models/Main_model.php` | `getList($table, $where=null, $limit=null, $offset=null, $joins=null, $groupby=null)` | Paginated list of row objects |
| `application/models/Main_model.php` | `getListOrder($table, $order=null, $where=null, $limit=null, $offset=null, $joins=null, $groupby=null)` | Ordered, paginated row list |
| `application/models/Main_model.php` | `getListSelect($table, $select=null, $order=null, $where=null, $limit=null, $offset=null, $joins=null, $groupby=null)` | Projected, ordered, grouped, paginated row list |
| `application/models/Main_model.php` | `consultaAnidada($select, $result, $subquery, $joins=null, $where=null, $order=null)` | Executes outer query over derived `$subquery`; `$result` selects single row or list |
| `application/models/Main_model.php` | `dropdown($list, $title=FALSE, $type=FALSE)` | Associative key-value map for HTML select dropdowns |
| `application/models/Main_model.php` | `insert($table, $data, $seq=null)` | Inserts row into PostgreSQL, optionally resolves sequence `$seq`, invokes `audit_sql_insert` |
| `application/models/Main_model.php` | `update($table, $set=null, $where=null, $operacion=null)` | Updates rows via `$this->db->update($table, $set, $where)` |
| `application/models/Main_model.php` | `delete($table, $where=null)` | Deletes rows matching `$where`, invokes `audit_sql_delete` |
| `system/core/Config.php` | `CI_Config::load`, `item`, `slash_item`, `set_item`, `site_url`, `base_url`, `system_url` | Hierarchical configuration lookup, mutation, and URL synthesis |
| `system/core/Benchmark.php` | `CI_Benchmark::mark`, `elapsed_time`, `memory_usage` | Microsecond execution timing and output pseudo-variable markers |

### CLI Execution & Exit Codes

Running `php index.php <controller> <method> [args...]` triggers `defined('STDIN')` in `index.php` (normalizing `cwd` to `FCPATH`) and `is_cli()` in `system/core/Common.php`. Standardized process exit codes defined in `application/config/constants.php`: `EXIT_SUCCESS` (`0`), `EXIT_ERROR` (`1`), `EXIT_CONFIG` (`3`), `EXIT_UNKNOWN_FILE` (`4`), `EXIT_UNKNOWN_CLASS` (`5`), `EXIT_UNKNOWN_METHOD` (`6`), `EXIT_USER_INPUT` (`7`), `EXIT_DATABASE` (`8`), and auto-assigned range `EXIT__AUTO_MIN` (`9`) to `EXIT__AUTO_MAX` (`125`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Authentication Guard and Early Termination

Protected controllers enforce authentication inside `__construct()` rather than via framework hooks (`enable_hooks = FALSE`). In `Welcome.__construct()` (`application/controllers/Welcome.php`), after calling `parent::__construct()` and `mb_internal_encoding("UTF-8")`, the constructor evaluates `$this->session->funcionario`. If falsy, it invokes `login()` (`application/helpers/main_helper.php`), which loads the login view into a string and terminates the PHP process immediately via `exit(...)`. Consequently:
- Unauthenticated requests receive HTTP `200 OK` containing the login HTML without a 302 redirect and without executing the requested action method.
- In `Welcome.index()`, the `if ($this->session->funcionario)` branch executes `redirect("mis-datos")`; the `else` branch rendering the login view acts strictly as a defensive fallback if constructor guarding is omitted in subclasses.

```php
# Deterministic auth guard behavior (Welcome + main_helper.php)
function guard_and_dispatch(Session $session, Loader $load) {
    mb_internal_encoding("UTF-8");
    if (!$session->funcionario) {
        $html = $load->view('login_template_under_general_login', null, true);
        exit($html);
    }
    redirect("mis-datos");
}
```

### 7.2 Generic Query Builder and Nested Subquery Execution (`Main_Model`)

`Main_Model` encapsulates CodeIgniter's PostgreSQL Query Builder so controllers avoid raw SQL assembly:
- **Composable Query Pipeline**: Read methods (`get`, `getOrder`, `getSelect`, `getList`, `getListOrder`, `getListSelect`, `total`, `totalSelect`, `getField`) apply optional clauses in deterministic order: `select` (when supplied), `from($table)`, iterative `join` specifications from `$joins`, `where` predicates from `$where`, `group_by` from `$groupby`, `order_by` from `$order`, and `limit($limit, $offset)`.
- **Nested Derived-Table Queries (`consultaAnidada`)**: Wraps `$subquery` as a parenthesized derived table in the `FROM` clause, applies outer `$select`, optional `$joins`, `$where`, and `$order`, and dispatches either single-row or multi-row hydration based on `$result`.
- **Dropdown Normalization (`dropdown`)**: Iterates over `$list` rows, extracting identifier and label columns into an associative array for form `<select>` helpers. When `$title` is non-false, prepends a default placeholder option (e.g., empty key mapped to `$title`); `$type` controls key-value extraction mode.
- **PostgreSQL Sequence-Aware Inserts & Audit Filtering**: `insert($table, $data, $seq = null)` executes `$this->db->insert($table, $data)`, resolves the generated primary key (using `$seq` with PostgreSQL `insert_id`), and calls `audit_sql_insert($table, $primaryKey, $query)`. Each private audit method (`audit_sql_insert`, `audit_sql_update`, `audit_sql_delete`) checks `!in_array($table, $this->config->item('ignore_tables'))` before inserting a record with `query` and `date_time_query = 'NOW()'` to prevent recursive self-auditing of the audit table or transient session tables. In the current snapshot, `Main_Model.update` executes `$this->db->update($table, $set, $where)` directly while its older JSON before-and-after `auditoria(...)` call remains commented out.

```php
# Audit write pipeline (Main_Model::audit_sql_insert contract)
function audit_sql_insert($table = '', $primaryKey = 0, $query = '') {
    $ignored = $this->config->item('ignore_tables');
    if (!in_array($table, $ignored)) {
        $record = array(
            'query'           => $query,
            'date_time_query' => 'NOW()',
            'table_name'      => $table,
            'primary_key'     => $primaryKey
        );
        $this->db->insert('audit_table', $record);
    }
}
```

### 7.3 Hierarchical Configuration Loading and URL Synthesis (`CI_Config`)

`CI_Config.load($file, $use_sections, $fail_gracefully)` (`system/core/Config.php`) iterates over `_config_paths` and probes two candidate locations per file: the base config file first, followed by the `ENVIRONMENT`-scoped override. Loaded paths are deduplicated in `$this->is_loaded` using strict comparison (`TRUE`). URL synthesis via `site_url($uri, $protocol)` and `base_url($uri, $protocol)` concatenates `$config['base_url']`, `$config['index_page']` (empty string here for clean URLs), normalized `_uri_string($uri)`, and `$config['url_suffix']`.

### 7.4 Benchmarking and Fatal Error Interception

- **Timing (`CI_Benchmark`)**: `mark($name)` stores `microtime(TRUE)` in `$this->marker[$name]`. `elapsed_time($point1, $point2, $decimals)` returns the placeholder token `'{elapsed_time}'` when `$point1 === ''`, returns `''` if `$point1` was never marked, lazily records `microtime(TRUE)` for `$point2` if missing, and formats the difference to `$decimals` (default `4`). `memory_usage()` returns `'{memory_usage}'` for late output substitution.
- **Error Interception (`_error_handler` in `system/core/Common.php`)**: Evaluates bitmask `(E_ERROR | E_PARSE | E_COMPILE_ERROR | E_CORE_ERROR | E_USER_ERROR) & $severity === $severity`. On fatal severities, immediately sends HTTP status `500 Internal Server Error` via `set_status_header(500)` regardless of `display_errors`, ensuring reverse proxies and clients never receive a misleading `200 OK` on PHP crashes.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Key or Constant | Source File | Observed Default | Production Override & Notes |
| :--- | :--- | :--- | :--- |
| `CI_ENV` -> `ENVIRONMENT` | `index.php` | `development` | Must be set to `production` in web server env to suppress PHP errors and `db_debug` |
| `$config['base_url']` | `application/config/config.php` | `http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/` | Update to canonical public HTTPS host with trailing slash |
| `$config['index_page']` | `application/config/config.php` | `''` | Requires Apache rewrite rules in `.htaccess` |
| `$config['uri_protocol']` | `application/config/config.php` | `REQUEST_URI` | Alternatives: `QUERY_STRING`, `PATH_INFO` |
| `$config['language']`, `$config['charset']` | `application/config/config.php` | `spanish`, `UTF-8` | Drives `application/language/spanish/common_lang.php` and `normal_lang.php` |
| `$config['enable_hooks']`, `subclass_prefix` | `application/config/config.php` | `FALSE`, `MY_` | Hooks inactive; framework extensions use `MY_` prefix |
| `$db['default']` (`hostname`, `port`, `database`, `dbdriver`) | `application/config/database.php` | `192.168.104.134`, `5432`, `proveedores_gamc`, `postgre` | Rotate hardcoded `proveedores_gamc_user` credentials; inject via environment variables |
| `$db['default']['db_debug']`, `pconnect`, `cache_on` | `application/config/database.php` | `ENVIRONMENT !== 'production'`, `FALSE`, `FALSE` | Keep `db_debug` disabled in production |
| `$config['migration_enabled']`, `migration_type` | `application/config/migration.php` | `FALSE`, `timestamp` | Keep disabled outside controlled schema upgrades |
| `$config['default']` (Memcached) | `application/config/memcached.php` | `127.0.0.1`, port `11211`, weight `1` | Unused unless cache driver is explicitly loaded |
| `FILE_READ_MODE`, `FILE_WRITE_MODE`, `DIR_READ_MODE`, `DIR_WRITE_MODE` | `application/config/constants.php` | `0644`, `0666`, `0755`, `0755` | Tighten write mode to `0640` or `0644` under shared hosting |

### Error Taxonomy and Edge Cases

- **503 Service Unavailable (`index.php`)**: Returned when `ENVIRONMENT` is unrecognized (exit `1`) or when `system`, `application`, or `views` paths cannot be resolved as directories (exit `3`).
- **500 Internal Server Error (`system/core/Common.php`)**: Returned by `_error_handler` on fatal PHP severities and by `show_error($message, 500)`.
- **404 Not Found (`system/core/Common.php`)**: Returned by `show_404($page, $log_error)` when no route or controller matches (`404_override` is empty).
- **Security & Operational Edge Cases**:
  - **Committed Secrets & LAN Binding**: `application/config/database.php` commits plaintext PostgreSQL credentials and an internal IP (`192.168.104.134`), while `application/config/config.php` hardcodes a LAN URL (`http://192.168.220.237:8080/solicitudesgamc.cochabamba.bo/`). Any reimplementation MUST externalize credentials and `base_url` via environment configuration.
  - **Null `ignore_tables` Guard**: `Main_Model.audit_sql_insert` passes `$this->config->item('ignore_tables')` directly to `in_array(...)`. If `ignore_tables` is unset (returns `NULL`), PHP emits a warning; reimplementations should default `ignore_tables` to an empty array `array()` (or explicitly include the audit table).
  - **Filesystem Writability**: `is_really_writable($file)` in `system/core/Common.php` actively probes write access rather than trusting PHP's `is_writable()` on Windows and safe-mode Unix hosts; upload targets (`adjudicaciones`, `nit`, `poder`, `rupe`), logs, and cache directories must be writable by the web server user while retaining `index.html` directory guards and `.htaccess` script-execution blocks.

## 9. Build, Run, Test, and Reimplementation Guide

### Setup, Run, and Verification Commands

```bash
# 1. Install PHP development dependencies (PHPUnit and vfsStream)
composer install

# 2. Configure PostgreSQL database and grant access to application role
createdb -E UTF8 proveedores_gamc

# 3. Verify PHP runtime, pgsql and mbstring extensions, and CLI front controller
php -m | grep -E "pgsql|mbstring"
CI_ENV=production php index.php

# 4. Run PHP built-in development server (or serve via Apache with .htaccess)
CI_ENV=development php -S 127.0.0.1:8080 index.php

# 5. Smoke-check login and welcome routes (expected HTTP 200 login HTML)
curl -i http://127.0.0.1:8080/iniciar-sesion
curl -i http://127.0.0.1:8080/bienvenido

# 6. Execute unit test suite via Composer PHPUnit binary
phpunit
```

### Ordered Reimplementation Steps

1. **Front Controller & Core Runtime**: Implement `index.php` environment switching (`CI_ENV`), path constants (`BASEPATH`, `APPPATH`, `VIEWPATH`, `FCPATH`), and core bootstrap (`system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/core/Benchmark.php`).
2. **Configuration & Localization**: Configure clean URLs, Bolivia timezone (UTC-04:00), `UTF-8`, `spanish` language catalogs (`application/language/spanish/common_lang.php`, `application/language/spanish/normal_lang.php`), MIME allowlists (`application/config/mimes.php`), and externalized PostgreSQL connection parameters (`application/config/database.php`).
3. **PostgreSQL Data Layer & Auditing**: Reimplement `Main_Model` (`application/models/Main_model.php`) with Query Builder wrappers (`get`, `getOrder`, `getSelect`, `getField`, `total`, `totalSelect`, `getList`, `getListOrder`, `getListSelect`, `consultaAnidada`, `dropdown`), PostgreSQL sequence-aware `insert`, `update`, `delete`, and `ignore_tables`-filtered SQL audit logging (`audit_sql_insert`, `audit_sql_update`, `audit_sql_delete`).
4. **Authentication & Session Guard**: Implement `login()` (`application/helpers/main_helper.php`), session persistence for `$this->session->funcionario`, `Welcome` (`application/controllers/Welcome.php`), and the `general` `login` controller (`iniciar_sesion`, `logout`, `registro`) plus profile redirect target `mis-datos`.
5. **Routing & Admin Function CRUD**: Wire `application/config/routes.php` for `funciones`, `registrar-funcion`, `guardar-funcion`, `editar-funcion`, `actualizar-funcion`, and `application/controllers/admin/Bienvenido.php` with `application/views/administrador/bienvenido/index.php` and `public/css/datatableresponsive.css`.
6. **Supplier Document Upload Buckets**: Provision writable directories matching `uploads/adjudicaciones/index.html`, `uploads/nit/index.html`, `uploads/poder/index.html`, and `uploads/rupe/index.html`, enforcing `application/config/mimes.php` validation and disabling PHP execution in upload paths.
7. **PDF Generation & Production Hardening**: Wire `Pdf` (`application/libraries/Pdf.php`) over TCPDF `6.2.11`, enforce `CI_ENV=production`, rotate database credentials, and verify `.htaccess` rewrite and denial rules.

### Grounded Source Provenance

- **Inspected Root & Manifests**: `index.php`, `composer.json`, `README.md`, `readme.rst`, `contributing.md`, `license.txt`, `.htaccess`, `.editorconfig`, `.gitignore`, `application/libraries/tcpdf/composer.json`.
- **Inspected Application Modules**: `application/.htaccess`, `application/index.html`, `application/cache/index.html`, `application/config/autoload.php`, `application/config/config.php`, `application/config/constants.php`, `application/config/database.php`, `application/config/doctypes.php`, `application/config/foreign_chars.php`, `application/config/hooks.php`, `application/config/memcached.php`, `application/config/migration.php`, `application/config/mimes.php`, `application/config/profiler.php`, `application/config/routes.php`, `application/config/smileys.php`, `application/config/user_agents.php`, `application/controllers/Welcome.php`, `application/controllers/admin/Bienvenido.php`, `application/core/index.html`, `application/helpers/index.html`, `application/helpers/main_helper.php`, `application/hooks/index.html`, `application/language/spanish/common_lang.php`, `application/language/spanish/normal_lang.php`, `application/libraries/Pdf.php`, `application/libraries/tcpdf/pdf.php`, `application/logs/index.html`, `application/models/Main_model.php`, `application/models/index.html`, `application/views/administrador/bienvenido/index.php`, `application/views/welcome_message.php`.
- **Inspected System, Static, Upload, & Docs Paths**: `system/.htaccess`, `system/index.html`, `system/core/Benchmark.php`, `system/core/CodeIgniter.php`, `system/core/Common.php`, `system/core/Config.php`, `system/database/DB.php`, `system/database/DB_cache.php`, `system/fonts/index.html`, `system/helpers/array_helper.php`, `system/helpers/captcha_helper.php`, `system/language/english/calendar_lang.php`, `system/libraries/Calendar.php`, `public/index.html`, `public/css/datatableresponsive.css`, `public/css/index.html`, `public/images/index.html`, `public/images/social/index.html`, `uploads/index.html`, `uploads/adjudicaciones/index.html`, `uploads/nit/index.html`, `uploads/poder/index.html`, `uploads/rupe/index.html`, `user_guide/index.html`, `user_guide/overview/appflow.html`.
- **Verified Symbols**: `Welcome`, `Welcome.__construct`, `Welcome.index`, `login`, `Pdf`, `Pdf.__construct`, `Main_Model`, `Main_Model.__construct`, `Main_Model.get`, `Main_Model.getOrder`, `Main_Model.getSelect`, `Main_Model.total`, `Main_Model.getList`, `Main_Model.getListOrder`, `Main_Model.insert`, `Main_Model.delete`, `Main_Model.update`, `Main_Model.getListSelect`, `Main_Model.totalSelect`, `Main_Model.dropdown`, `Main_Model.getField`, `Main_Model.consultaAnidada`, `Main_Model.audit_sql_insert`, `Main_Model.audit_sql_update`, `Main_Model.audit_sql_delete`, `CI_Benchmark`, `CI_Benchmark.mark`, `CI_Benchmark.elapsed_time`, `CI_Benchmark.memory_usage`, `get_instance`, `is_php`, `is_really_writable`, `load_class`, `is_loaded`, `get_config`, `config_item`, `get_mimes`, `is_https`, `is_cli`, `show_error`, `show_404`, `log_message`, `set_status_header`, `_error_handler`, `CI_Config`, `CI_Config.__construct`, `CI_Config.load`, `CI_Config.item`, `CI_Config.slash_item`, `CI_Config.site_url`, `CI_Config.base_url`, `CI_Config._uri_string`, `CI_Config.system_url`, `CI_Config.set_item`.