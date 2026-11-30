# szTheory/sigra — Reimplementation Specification

- **Rank**: 57
- **Repository**: `szTheory/sigra`
- **URL**: https://github.com/szTheory/sigra
- **Commit / Snapshot**: `8ab038970c64a11a0eec3cd688b791ac31695209` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Sigra (`szTheory/sigra`, package `:sigra`, version `1.7.2`, MIT licensed) is a batteries-included authentication library and Mix code generator suite for Phoenix 1.8+ and Ecto applications. It addresses the gap left by Pow lacking Phoenix 1.8+ support while avoiding fragile bespoke implementations of password cryptography, session management, multi-factor authentication (MFA), OAuth, WebAuthn passkeys, and audit logging.

Sigra follows a hybrid **library plus generator** architecture:
- **Hex library runtime**: Delivers hardened, updatable security primitives for credential authentication, email flows, sessions, account mutations, scoped API tokens, transactional audit logging, adaptive branding, and admin runtime configuration. Security fixes propagate via `mix deps.update`.
- **Host-owned scaffolding**: Mix generators (`mix sigra.install`, `mix sigra.gen.oauth`) emit standard Phoenix contexts, Ecto schemas, migrations, controllers, and LiveViews into the host repository for UX and policy ownership.

**In scope**: Argon2id passwords with optional bcrypt upgrade on login, database-backed sessions, remember-me and sudo step-up flows, registration and email confirmation (link and code), magic links, password reset, TOTP MFA with backup codes, WebAuthn passkeys, Assent OAuth, scoped API tokens and JWT refresh auditing, multi-tenant organizations, an admin LiveView dashboard, adaptive branding, and transactional audit trails.

**Explicit non-goals**: Sigra is not a hosted identity service (such as Auth0), does not hide generated authentication code outside the host repository, and does not constitute a compliance certificate (deployment and integration risk remain host-owned).

## 2. Tech Stack, Runtime, and Dependencies

Sigra targets **Elixir `~> 1.18`** (toolchain versions tracked in `.tool-versions`), **Phoenix `~> 1.8`**, **Phoenix LiveView `~> 1.1`**, and **Ecto `~> 3.12`** with PostgreSQL (`postgrex`) as the primary database adapter. OTP `extra_applications` are `:logger` and `:crypto`. The codebase is predominantly Elixir alongside JavaScript and TypeScript (passkey client scaffolding and Playwright browser tests), Shell scripts, HTML, and CSS.

| Dependency | Requirement | Scope | Role in Sigra |
|---|---|---|---|
| `phoenix` | `~> 1.8` | Required | Web framework, crypto signing (`Plug.Crypto`), host routing baseline |
| `phoenix_live_view` | `~> 1.1` | Required | Interactive auth and admin LiveView UI |
| `ecto`, `ecto_sql` | `~> 3.12` | Required | Schemas, changesets, `Ecto.Query`, `Ecto.Multi` transactional atomicity |
| `postgrex` | `~> 0.17` | Required | Postgres driver for host persistence, `threadline`, and `:postgres` query tests |
| `flop`, `flop_phoenix` | `~> 0.26.3`, `~> 0.26.0` | Required | Filtering, sorting, and pagination in admin LiveViews |
| `nimble_options` | `~> 1.1` | Required | Strict runtime schema validation in `Sigra.Config` |
| `argon2_elixir`, `comeonin` | `~> 4.1`, `~> 5.3` | Required | Default Argon2id password hashing and verification |
| `nimble_totp` | `~> 1.0` | Required | TOTP MFA secret generation and verification |
| `cloak_ecto` | `~> 1.3` | Required | Field-level encryption for passkeys, OAuth tokens, and secrets |
| `wax_` | `~> 0.7` | Required | WebAuthn passkey registration and assertion verification |
| `bcrypt_elixir` | `~> 3.3` | Optional | Legacy bcrypt password verification and Argon2id upgrade on login |
| `hammer` | `~> 7.3` | Optional | Rate limiting |
| `swoosh` | `~> 1.5` | Optional | Transactional email delivery (`Sigra.Mailer`) |
| `oban` | `~> 2.17` | Optional | Background workers (`AccountDeletion`, `AuditCleanup`, `AuditForward`, `EmailDelivery`, `TokenCleanup`) |
| `assent` | `~> 0.3` | Optional | OAuth strategies (`Apple`, `Facebook`, `Github`, `Google`, `OIDC`) |
| `joken` | `~> 2.6` | Optional | JWT signing, verification, and refresh token workflows |
| `threadline` | `~> 0.5` | Optional | Structured audit log forwarding integration |
| `chimeway` | `~> 1.0` | Optional | Notification bridge (`Sigra.Integrations.Chimeway`; supports local `CHIMEWAY_PATH`) |
| `eqrcode` | `~> 0.2.1` | Optional | QR code rendering for TOTP enrollment |
| `ex_doc`, `credo`, `dialyxir`, `mox`, `stream_data`, `hackney` | `0.40`, `1.7`, `1.4`, `1.1`, `1.1`, `4.7` | Dev and test | Docs (`:dev`), linting, static typing, mocks, property tests, and repo-only Hackney 4.7 security override (`override: true`) |

To ensure downstream consumers omitting optional dependencies compile cleanly under `mix compile --warnings-as-errors`, `mix.exs` declares an explicit `elixirc_options` `no_warn_undefined` list covering all optional dependency modules (`Bcrypt`, `Hammer`, `Swoosh.Email`, `Threadline`, `Oban`, `Assent.Strategy.*`, `Joken`, `EQRCode`, `Chimeway`) and conditionally compiled internal modules (`Sigra.Integrations.Chimeway` and the five `Sigra.Workers.*` modules).

## 3. Architecture, Directory Layout, and Module Structure

Sigra separates **library-owned core modules** (invoked via validated `%Sigra.Config{}` structs or keyword options) from **host-owned generated modules** (validated continuously by an embedded Phoenix reference application at `test/example/mix.exs`).

| Area | Grounded Repository Paths | Responsibility |
|---|---|---|
| Package Manifest & Tooling | `mix.exs`, `.formatter.exs`, `.credo.exs`, `.tool-versions`, `.envrc`, `.actrc` | Dependency matrix, Mix aliases, formatting, Credo linting, local toolchain pinning |
| OTP Boot & Library Root | `lib/sigra.ex`, `lib/sigra/application.ex` | Namespace root, startup posture warnings, telemetry forwarder attachment, encryption vault verification, `Sigra.Supervisor` |
| Configuration & Admin | `lib/sigra/config.ex`, `lib/sigra/admin.ex` | `NimbleOptions` config validation, feature predicates, admin runtime config lookup and review metrics |
| Core Auth & Account | `lib/sigra/auth.ex`, `lib/sigra/account.ex` | Email normalization, registration, login, magic links, confirmation, password reset, sessions, org binding, sudo, email change, password change, account deletion |
| API Tokens, Audit, Branding | `lib/sigra/api_token.ex`, `lib/sigra/audit.ex`, `lib/sigra/branding.ex` | Scoped personal API tokens, JWT refresh auditing, transactional audit logging and retention cleanup, adaptive UI and email branding |
| Environment Configs | `config/config.exs`, `config/dev.exs`, `config/test.exs` | Swoosh API client suppression, fast test Argon2 costs, `Sigra.Mailer` test adapter, `Chimeway.Repo` test sandbox config |
| Passkey Data & Templates | `priv/sigra/passkey_aaguids.json`, `priv/templates/sigra.install/passkeys/package.json` | WebAuthn authenticator AAGUID registry and host passkey frontend package template |
| Reference Host & E2E | `test/example/mix.exs`, `test/example/README.md`, `test/example/lib/example_web/live/admin/design_gallery_live.ex`, `test/example/priv/playwright/package.json`, `test/example/priv/playwright/spec-ownership.json` | Executable contract tracking `mix sigra.install` output, admin design gallery, and Playwright smoke test suite |
| Library & Contract Tests | `test/test_helper.exs`, `test/upgrade_test.exs`, `test/sigra/architecture_guides_contract_test.exs`, `test/sigra/install/design_gallery_isolation_test.exs` | ExUnit harness (excluding `:postgres` by default), upgrade validation, architecture guide parity, design gallery isolation |
| Local DB, Proxy & UAT | `scripts/db/docker-compose.yml`, `scripts/dev-proxy/docker-compose.yml`, `scripts/uat/docker-compose.yml`, `scripts/uat/docker-compose.watch.yml` | Ephemeral test PostgreSQL, local dev proxy, and seeded Vaultr UAT demo behind Traefik |
| Brand & UI Governance | `brand/brand.json`, `brand/tokens.json`, `brand/index.html`, `brand/sigra-brand-book.html`, `brand/sigra-one-page.html`, `brand/assets/README.md`, `brandbook/README.md`, `brandbook/index.html`, `brandbook/logo-options/README.md`, `brandbook/tokens.css`, `brandbook/tokens.json`, `scripts/brand/package.json`, `scripts/panel/copy-rules.json`, `.impeccable/config.json` | Brand book, design tokens, CSS conformance exceptions, and UI copy rules |
| Docs, Evidence & Releases | `README.md`, `CONTRIBUTING.md`, `guides/introduction/architecture.md`, `docs/audit-semantics.md`, `docs/ga-evidence.md`, `docs/nyquist-posture-matrix.md`, `docs/release-runbook-v1-0.md`, `docs/uat-ci-coverage.md`, `docs/NEXT-STEPS-MANUAL.md`, `docs/launch/v1.0/alternatives.md`, `docs/launch/v1.0/announcement.md`, `docs/launch/v1.0/evidence.md`, `guides/reference/admin-award-ledger.json`, `guides/reference/admin-panel-verdicts.json`, `guides/reference/admin-render-sha.json`, `guides/reference/fix-queue.json`, `guides/reference/floor-rebase-declarations.json`, `release-please-config.json`, `.release-please-manifest.json`, `.github/dependabot.yml`, `.github/rulesets/tag-namespace.json`, `.github/workflows/ci-observe.yml`, `.planning/config.json`, `.planning/state.json`, `.planning/estimation-calibration.json`, `.planning/research/ARCHITECTURE.md`, `.planning/research/v1.51-brand/ARCHITECTURE.md`, `.continue-here.md` | Guides, GA and UAT evidence, UI review ledgers, release-please config, SemVer tag ruleset, and maintainer planning metadata |

## 4. Entry Points and Execution Flow

Sigra exposes four operational entry points:

1. **OTP Application Startup (`lib/sigra/application.ex`)**: Registered in `mix.exs` as `mod: {Sigra.Application, []}`. On boot, `Sigra.Application.start(_type, _args)` executes five synchronous startup checks before starting `Sigra.Supervisor` (`:one_for_one`, empty child list):
   - `maybe_warn_audit_cleanup_fallback()` checks audit retention configuration.
   - `maybe_warn_missing_cookie_domain()` warns when running in `:prod` with `cookie_domain: nil`.
   - `maybe_warn_missing_forwarder_deps()` checks optional dependency availability for configured audit forwarders.
   - `attach_forwarders()` registers configured `:telemetry` audit forwarder handlers.
   - `verify_vault!()` validates that passkey-enabled hosts are not running the plaintext encryption stub.
2. **Runtime Configuration Construction (`lib/sigra/config.ex`, `lib/sigra/admin.ex`)**: Host applications build a validated `%Sigra.Config{}` via `Sigra.Config.new!(opts)`. Admin LiveViews resolve host configuration dynamically through `Sigra.Admin.runtime_config!(label)`, which reads `:sigra, :otp_app` and then `<otp_app>, :sigra_config`.
3. **Domain Module Invocation (`lib/sigra/auth.ex`, `lib/sigra/account.ex`, `lib/sigra/api_token.ex`, `lib/sigra/audit.ex`, `lib/sigra/branding.ex`)**: Host-generated contexts, controllers, plugs, and LiveViews invoke Sigra functions, passing either `%Sigra.Config{}` or `(repo, ..., opts)`.
4. **Mix Generator & Verification Tasks (`README.md`, `mix.exs`)**: Developers scaffold host modules via `mix sigra.install` and `mix sigra.gen.oauth`; CI and local workflows execute `mix ci`, `mix ci.audit_45`, `mix ci.install_golden`, `mix sigra.dep_off`, and `mix test.db`.

**End-to-End Request Execution Flow**:
1. An HTTP or LiveView event hits a host-owned Phoenix controller, plug, or LiveView.
2. The host context resolves `%Sigra.Config{}` (or keyword `opts` with `:repo`, schema modules, and `:audit_schema`) and invokes `Sigra.Auth`, `Sigra.Account`, or `Sigra.APIToken`.
3. For audited state mutations, Sigra builds an `Ecto.Multi` pairing the `:domain` mutation with `Sigra.Audit.log_multi_safe` or `Sigra.Audit.__log_internal__`, committing both in one database transaction.
4. Post-commit, `Sigra.Audit.emit_telemetry_from_changes` fires `:telemetry.execute`, triggering any forwarders attached during `Sigra.Application.start`.
5. For read-heavy verification (`Sigra.APIToken.verify`), Sigra wraps execution in `Telemetry.span`, queries by hashed token, commits failure-only audits on miss, and dispatches throttled async `last_used_at` updates via `Task.start`.

## 5. Core Data Models, Schemas, and State

Sigra does not hard-code database table names inside the library; instead, host-generated Ecto schemas are injected via `Sigra.Config` or keyword options (`:user_schema`, `:user_token_schema`, `:api_token_schema`, `:audit_schema`).

### Runtime Configuration & Branding Structs

```elixir
# Conceptual contracts derived from lib/sigra/config.ex and lib/sigra/branding.ex
%Sigra.Config{
  otp_app: atom(),                  # Host OTP application
  repo: module(),                   # Host Ecto.Repo
  user_schema: module(),            # Host User Ecto schema (UUID binary_id default)
  require_confirmation: boolean(),  # Default: false
  cookie_domain: String.t() | nil,  # Shared domain for remember-me and MFA trust cookies
  passkeys: [enabled: boolean()],   # Default enabled: true
  audit: [forwarders: list(), retention_days: pos_integer() | nil],
  api_token: [
    api_token_schema: module(),
    activity_update_threshold: non_neg_integer(), # Default: 300 seconds
    require_expiry: boolean()                     # Default: false
  ],
  mfa: keyword(),
  oauth: keyword()
}

%Sigra.Branding.Profile{
  logo_url: String.t() | nil,       # Light-surface and transactional email logo
  dark_logo_url: String.t() | nil   # Dark-surface override; falls back to logo_url
}
```

### Host-Owned Ecto Entity Contracts

| Logical Entity | Config Key | Core Fields & Types | State Invariants |
|---|---|---|---|
| **User** | `:user_schema` | `id` (`:binary_id` default; bigint with `--no-binary-id`), normalized `email`, password hash, `confirmed_at`, lockout and deletion-scheduled fields, forced password-change flag | Emails normalized before lookup and persistence; Argon2id default hash with optional bcrypt upgrade on login; confirmation gated when `require_confirmation: true` |
| **User Token** | `:user_token_schema` | `hashed_token`, verification codes, `user_id`, token context (confirmation, magic link, password reset), expiration timestamps | Raw secrets are never stored in plaintext; confirmation stores `Token.hash_token(raw_token)` of the URL-safe transported string |
| **Session** | Session store in `Sigra.Config` | `hashed_token`, `user_id`, `active_organization_id`, device and IP metadata, sudo confirmation timestamp | Created atomically with optional active organization resolution; revocable individually or per user |
| **API Token** | `api_token[:api_token_schema]` | `id`, `hashed_token`, `name`, `prefix`, `scopes` (or `token_scopes`), `expires_at`, `last_used_at`, `inserted_at`, `user_id` | Stored hashed via `Token.hash_token`; `expires_at` mandatory when `require_expiry: true`; cursor pagination keyed on `(inserted_at, id)` |
| **Audit Event** | `:audit_schema` | `@primary_key {:id, :binary_id, autogenerate: true}`, `:action` (required), `:outcome` (required), `:occurred_at` (required), `:actor_id`, `:target_id`, `:organization_id`, `:effective_user_id`, `:metadata` | Written atomically inside the same `Ecto.Multi` transaction as domain mutations; `:id` and `:occurred_at` guaranteed non-nil for cross-system forwarder idempotency |
| **Encrypted Binary Type** | Derived from `:user_schema` | `<HostNamespace>.Encrypted.Binary` Ecto type exposing `__sigra_encryption_mode__()` | Must not return `:stub` when passkeys are enabled; promoted to Cloak-backed vault encryption |

### Key State Invariants
- **Audit Scope Extraction**: `Sigra.Scope` values (or minimal `%{id: user_id}` maps) normalize cleanly into `[organization_id: ..., effective_user_id: ..., actor_id: ...]`, defaulting absent fields to `nil`.
- **Reserved Audit Namespace**: Host callers using `Sigra.Audit.log` or `Sigra.Audit.log_multi` cannot emit actions starting with `@default_reserved` prefixes; internal Sigra actions (such as `"account.email_change_confirm"`, `"account.email_change_cancel"`, `"account.password_change"`, `"account.deletion_cancel"`) pass through internal helpers.
- **Admin Review Metric Invariant**: `Sigra.Admin.needs_review(counts)` tolerates both canonical and shorthand keys: `Map.get(counts, :locked_out, Map.get(counts, :locked, 0)) + Map.get(counts, :deletion_scheduled, Map.get(counts, :deleted, 0))`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Mix CLI Commands & Installer Flags

| Command & Flags | Purpose | Default Behavior |
|---|---|---|
| `mix sigra.install Context Schema table` | Scaffolds host auth contexts, schemas, migrations, routes, LiveViews, admin UI, passkeys, and organizations | LiveView UI, admin suite, passkeys, organizations, and UUID `:binary_id` primary keys enabled |
| `--no-live` | Emits controller-only auth surface without LiveView UI | LiveView enabled |
| `--api`, `--jwt` | Emits API authentication surface (`--jwt` implies API pieces) | Omitted |
| `--no-admin` | Omits admin LiveView suite | Admin suite enabled |
| `--no-passkeys` | Omits WebAuthn passkey schemas, endpoints, and JS package | Passkeys enabled |
| `--no-organizations` | Omits multi-tenant organization schemas and session org binding | Organizations enabled |
| `--no-binary-id` | Uses bigint primary keys instead of UUIDs | `:binary_id` enabled |
| `mix sigra.gen.oauth ...` | Incrementally adds OAuth slice to an existing Sigra host install | Optional incremental task |
| `mix ci`, `mix ci.audit_45`, `mix ci.install_golden`, `mix sigra.dep_off`, `mix test.db` | Repository verification, audit atomicity suite, golden-diff checks, optional-dep-off checks, ephemeral Postgres boot | Defined in `mix.exs` |

### Core Elixir Library API Contracts

| Module (`File`) | Public Functions & Signatures |
|---|---|
| `Sigra.Config` (`lib/sigra/config.ex`) | `new!(opts)`, `validate_forwarders(list)`, `mfa_enabled?(config)`, `passkeys_enabled?(config)`, `enterprise_enabled?(config)`, `oauth_enabled?(config)`, `oauth_providers(config)` |
| `Sigra.Auth` (`lib/sigra/auth.ex`) | `normalize_email(email)`, `valid_email?(email)`, `register(repo, attrs, opts)`, `register_user_multi(attrs, opts)`, `authenticate(repo_or_config, params, opts)`, `request_magic_link(repo, email, opts)`, `verify_magic_link(repo, raw_token, opts)`, `generate_confirmation_token(repo, user, opts)`, `confirm_user(repo, encoded_token, opts)`, `verify_confirmation_code(repo, code, opts)`, `request_password_reset(repo, email, opts)`, `reset_password(repo, encoded_token, password_attrs, opts)`, `create_session(config, user, metadata, opts)`, `delete_session(config, hashed_token, opts)`, `delete_all_sessions(config, user_id, opts)`, `list_sessions(config, user_id, opts)`, `revoke_session(config, hashed_token, opts)`, `confirm_sudo(config, hashed_token, opts)`, `audit_opts_from_keyword(opts)`, `audit_opts_from_config(config)` |
| `Sigra.Account` (`lib/sigra/account.ex`) | `request_email_change(repo, user, new_email, opts)`, `confirm_email_change(repo, encoded_token, opts)`, `cancel_email_change(repo, user, opts)`, `change_password(repo, user, current_password, attrs, opts)`, `set_password(repo, user, attrs, opts)`, `clear_password_change_requirement(repo, user, opts)`, `schedule_deletion(repo, user, opts)`, `cancel_deletion(repo, user, opts)`, `execute_deletion(repo, user, opts)`, `audit_forced_password_change(opts, user_id)` |
| `Sigra.APIToken` (`lib/sigra/api_token.ex`) | `create(config, user, attrs)`, `verify(config, raw_token)`, `revoke(config, token_id)`, `revoke_all(config, user)`, `list_active(config, user_id, opts)`, `can?(token_or_scope, required_scopes, opts)`, `list_scopes(config)`, `encode_cursor(inserted_at, id)`, `decode_cursor(cursor)`, `append_api_token_jwt_audit_to_multi(multi, ...)`, `jwt_refresh_audit_multi_opts(config, user_id, kind)`, `audit_jwt_refresh(config, user_id)`, `audit_jwt_refresh_reuse(config, user_id)` |
| `Sigra.Audit` (`lib/sigra/audit.ex`) | `log(action, opts)`, `log_multi(multi, action, opts)`, `__log_internal__(multi, action, opts)`, `log_safe(action, opts)`, `log_safe(action, scope, opts)`, `log_multi_safe(multi, action, opts)`, `emit_telemetry_from_changes(changes, audit_steps)`, `query(filters)`, `list(filters, opts)`, `stream(filters, opts)`, `count(filters, opts)`, `cleanup(opts)` |
| `Sigra.Branding` (`lib/sigra/branding.ex`) | `resolve(config_or_opts, opts)`, `from_config(config_or_opts, defaults)`, `email_from(profile)`, `color_tokens(profile)`, `dark_accent_source(profile)`, `logo(profile, mode)` |
| `Sigra.Admin` (`lib/sigra/admin.ex`) | `needs_review(counts)`, `runtime_config!(label)` |

### Wire Formats, Telemetry, & Host HTTP Surface
- **Confirmation Link Wire Token**: `Sigra.Auth.generate_confirmation_token` produces `raw_token`, persists `Token.hash_token(raw_token)`, signs via `Plug.Crypto.sign(secret_key_base, "sigra-confirm-token", raw_token)`, and transports `Base.url_encode64(signed, padding: false)`. Verification reverses Base64url decoding and HMAC verification before hashed lookup.
- **API Token Cursor**: `encode_cursor(inserted_at, id)` and `decode_cursor(cursor)` serialize keyset pagination state for `list_active`.
- **Telemetry Events**:
  - `[:sigra, :api_token, :verify]` executed via `Telemetry.span` around `Sigra.APIToken.verify`.
  - Audit event emission (`@telemetry_event` in `lib/sigra/audit.ex`) executes `:telemetry.execute(@telemetry_event, %{count: 1}, metadata)` carrying `:action`, `:actor_id`, `:outcome`, `:id`, and `:occurred_at` (used as `:correlation_id` dedupe key by external forwarders like Threadline).
- **Host HTTP, OAuth, & WebAuthn Protocols**: Generated host Phoenix apps expose browser auth, admin LiveViews (exemplified by `test/example/lib/example_web/live/admin/design_gallery_live.ex`), and optional JSON API routes (e.g., `POST https://app.example.com/users/log_in`, `GET https://app.example.com/admin`), integrate Assent OAuth strategies (`Apple`, `Facebook`, `Github`, `Google`, `OIDC`), and map WebAuthn authenticator AAGUIDs via `priv/sigra/passkey_aaguids.json` alongside client tooling from `priv/templates/sigra.install/passkeys/package.json`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Startup Encryption Vault Guard (`lib/sigra/application.ex`)
During `Sigra.Application.start`, `verify_vault!(host_sigra)` enforces encryption readiness before serving traffic:
1. Check `passkeys_enabled?(host_sigra)` (`host_sigra[:passkeys][:enabled]`, defaulting to `true`). If `false`, return `:ok`.
2. Derive the host encrypted binary module in `encrypted_binary_module(host_sigra)`: split `host_sigra[:user_schema]` via `Module.split`, drop the last segment (the schema name), and append `["Encrypted", "Binary"]`.
3. Call `Code.ensure_loaded?(module)`. If `function_exported?(module, :__sigra_encryption_mode__, 0)` and `module.__sigra_encryption_mode__() == :stub`, raise a `RuntimeError` halting startup until the host promotes the Cloak vault.

### 2. Transactional Audit Atomicity (`lib/sigra/account.ex`, `lib/sigra/auth.ex`, `lib/sigra/audit.ex`)
Every state-mutating account and auth operation follows a deterministic atomic pattern when `audit_enabled?(opts)` (`Keyword.get(opts, :audit_schema) != nil`) is true:

```elixir
# Pattern implemented in Sigra.Account (e.g., confirm_email_change, change_password, cancel_deletion)
if audit_enabled?(opts) do
  scope_kw = scope_to_audit_kw(Sigra.Scope.from_opts(opts, user))
  Multi.new()
  |> Multi.run(:domain, fn repo_tx, _changes -> domain_operation(repo_tx, ...) end)
  |> Sigra.Audit.log_multi_safe(action_name, merged_audit_opts(repo, opts, scope_kw))
  |> finish_audit_multi(repo)
else
  domain_operation(repo, ...)
end
```

- If `:domain` returns `:error` (as in `EmailChange.confirm`), it is normalized to `{:error, :email_change_confirm_failed}` so `Ecto.Multi` rolls back cleanly; `%Ecto.Changeset{}` errors pass through intact.
- Unexpected failed step names invoke `unexpected_account_multi!(failed, reason)` and raise `RuntimeError`.
- `Sigra.Audit.log_multi` checks `reserved_prefix?(action, reserved)` and raises `ArgumentError` if a host caller attempts to forge internal Sigra action prefixes; library callers bypass this check only through internal multi helpers.
- `Sigra.Audit.log_safe` is a strict no-op (`:ok`) when `:audit_schema` is `nil`, and routes changeset validation failures to `emit_log_safe_error` instead of crashing the caller.
- Post-transaction, `emit_telemetry_from_changes(changes, audit_steps)` iterates inserted audit records and emits telemetry with guaranteed `:id` and `:occurred_at`.

### 3. Authentication, Confirmation, & Multi-Tenant Session Binding (`lib/sigra/auth.ex`)
- **Email Normalization**: `normalize_email(nil)` returns `nil`; binary inputs are canonicalized before validation (`valid_email?`) and lookup.
- **Credential Authentication**: `authenticate` dispatches `%Sigra.Config{}` to `authenticate_with_config`. Password verification uses Argon2id (`argon2_elixir`) and supports transparent legacy bcrypt-to-Argon2id rehashing inside `login_success_password_path` and `login_success_repo_and_audit_multi`. If `:require_confirmation` is true and `user.confirmed_at` is `nil`, login is rejected.
- **Dual Confirmation**: Supports both signed link tokens (`generate_confirmation_token` and `confirm_user`) and user-scoped short codes (`verify_confirmation_code` resolving via `confirmation_code_user_id`).
- **Session Creation & Organization Resolution**: `create_session(config, user, metadata, opts)` persists the session, assigns an active organization when organizations are enabled (`maybe_assign_active_organization` -> `assign_explicit_active_organization` or `resolve_and_assign_org` -> `load_explicit_active_organization`), enriches audit metadata via `session_create_audit_metadata` (omitting `nil` keys via `maybe_put_metadata`), and logs session creation. Step-up verification updates the session via `confirm_sudo`.

### 4. API Token Verification, Throttled Async Activity Tracking, & JWT Auditing (`lib/sigra/api_token.ex`)

```elixir
# Deterministic control flow for Sigra.APIToken.verify(config, raw_token)
Telemetry.span([:sigra, :api_token, :verify], %{}, fn ->
  hashed = Token.hash_token(raw_token)
  schema = Keyword.fetch!(config.api_token, :api_token_schema)
  case config.repo.get_by(schema, hashed_token: hashed) do
    nil ->
      commit_api_token_verify_failure_audit(config, reason: "invalid_token", actor_id: nil, target_id: nil)
      {:error, :invalid_token}
    token ->
      # Verify revocation and expiration; on failure commit failure audit
      maybe_update_last_used(config, token) # Async Task.start if stale > 300s and struct matches schema
      {:ok, token}
  end
end)
```

- **Failure-Only Auditing**: Token verification intentionally commits audit rows **only on verification failure** (never on success) to avoid write amplification on high-throughput API traffic.
- **Throttled Async Touch**: `maybe_update_last_used` updates `last_used_at` only if `is_nil(token.last_used_at)` or elapsed seconds exceed `activity_update_threshold` (default `300`), and only when `match?(%{__struct__: ^schema}, token)` (protecting against plain-map test doubles). Updates run asynchronously via `Task.start`.
- **Scope Checking**: `can?(token_or_scope, required_scopes, opts)` extracts granted scopes from `%{scopes: list}` or `%{token_scopes: list}` (default `[]`).
- **JWT Refresh & Reuse Detection**: `append_api_token_jwt_audit_to_multi`, `audit_jwt_refresh`, and `audit_jwt_refresh_reuse` record normal token rotation (`:refresh`) and stolen-token replay events (`:reuse`) using `jwt_refresh_audit_multi_opts`.

### 5. Batched Audit Retention Cleanup (`lib/sigra/audit.ex`)
`cleanup(opts)` reads retention days; `do_cleanup(_repo, _schema, nil)` returns `:ok` immediately. For positive integer `days`, `do_cleanup` computes a UTC cutoff timestamp and calls `delete_in_batches(repo, audit_schema, cutoff, batch_size)` to purge expired audit rows incrementally without long table locks.

### 6. Adaptive Branding & Email Surface Rules (`lib/sigra/branding.ex`)
`Sigra.Branding.resolve` and `from_config` build a `%Profile{}` driving UI and email styling:
- `color_tokens(profile)` computes light and dark theme CSS tokens using `dark_accent_source`, `dark_accent`, and `dark_accent_foreground` to preserve contrast across themes.
- `logo(profile, :light)` returns `profile.logo_url`; `logo(profile, :dark)` returns `profile.dark_logo_url || profile.logo_url`.
- Transactional emails always render the **light** logo slot (or `nil` for a wordmark placeholder) even when app theme is pinned to `:dark`, avoiding unreadable dark-mode logos on light mail-client surfaces.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration & Environment Variables

| Key or Environment Variable | Location | Default | Purpose |
|---|---|---|---|
| `:sigra, :otp_app` | Host application config | Required for boot checks & admin | Identifies host OTP app for `Application.get_env(otp_app, :sigra_config)` |
| `<otp_app>, :sigra_config` | Host application config | Required for admin & boot checks | Keyword list validated by `Sigra.Config.new!` |
| `:sigra, :audit` (`:retention_days`) | Application env | `nil` (disabled) | Controls audit retention warnings and `Sigra.Audit.cleanup` |
| `COOKIE_DOMAIN` (`:cookie_domain`) | Runtime config | `nil` (host-only) | Required in `:prod` for subdomain session, remember-me, and MFA trust cookies |
| `:swoosh, :api_client` | `config/config.exs` | `false` | Disables Swoosh HTTP client in library dev and test |
| `:argon2_elixir` (`t_cost`, `m_cost`) | `config/test.exs` | `t_cost: 1, m_cost: 8` | Accelerates password hashing in test runs |
| `:sigra, Sigra.Mailer` | `config/test.exs` | `Swoosh.Adapters.Test` | Captures emails in library mailer tests |
| `SIGRA_TEST_PG_HOSTNAME`, `SIGRA_TEST_PG_PORT`, `SIGRA_TEST_PG_USERNAME`, `SIGRA_TEST_PG_PASSWORD`, `SIGRA_TEST_PG_DATABASE` | `config/test.exs` | `localhost`, `5432`, `postgres`, `postgres`, `sigra_test` | Configures `Chimeway.Repo` sandbox pool (started unconditionally by `Chimeway.Application`) |
| `CHIMEWAY_PATH` | Local dev override (`mix.exs`) | Unset (Hex `~> 1.0`) | Optional local path dependency for Chimeway integration development |

### Error Taxonomy & Edge Cases
- **Fail-Fast Boot & Config Errors**: `Sigra.Application.verify_vault!` raises `RuntimeError` when passkeys are enabled alongside a `:stub` encryption module. `Sigra.Config.new!` raises on invalid `NimbleOptions` keys or malformed forwarders (`validate_forwarders`). `Sigra.Admin.runtime_config!` raises `ArgumentError` when `:otp_app` or `:sigra_config` is absent.
- **Namespace & Transaction Safety**: `Sigra.Audit.log_multi` raises `ArgumentError` on reserved Sigra prefixes. `Sigra.Account` raises `RuntimeError` via `unexpected_account_multi!` if an unexpected `Ecto.Multi` step fails.
- **Non-Fatal Audit & Telemetry Isolation**: `Sigra.Audit.log_safe`, `verify_failure_audit_rescue?`, `verify_failure_audit_emit_invalid_changeset`, and `jwt_audit_emit_invalid_changeset` prevent non-critical audit changeset issues from crashing auth paths while surfacing structured diagnostics.
- **Boundary Cases**: `normalize_email(nil)` safely returns `nil`; `maybe_update_last_used` skips updates for non-struct map test doubles; missing `:prod` `cookie_domain` logs an explicit operational warning; `test_load_filters` and `test_ignore_filters` in `mix.exs` prevent Mix 1.19 from compiling `test/example/mix.exs` or golden fixtures during root test runs.

### Packaging, Deployment, & Release Posture
- **Hex Packaging**: `mix.exs` packages `lib`, `priv`, `docs`, `.formatter.exs`, `mix.exs`, `README.md`, license, and changelog metadata under MIT.
- **Production Readiness**: Public HTTPS deployments must align Phoenix and LiveView origins, proxy-forwarded TLS headers, `COOKIE_DOMAIN`, Cloak vault keys (replacing the plaintext stub), and inline versus Oban mail delivery.
- **Release Automation**: `release-please-config.json` (`release-type: "elixir"`, `include-v-in-tag: true`) and `.release-please-manifest.json` (`1.7.2`) drive automated releases gated by CI green status and strict SemVer `vX.Y.Z` tag enforcement (`.github/rulesets/tag-namespace.json`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, & Test Commands

```bash
# Library development and verification (requires Elixir ~> 1.18 and Docker Postgres)
mix deps.get
mix test.db                                 # Boots test Postgres via scripts/db/docker-compose.yml
mix compile --warnings-as-errors
mix test                                    # Runs library suite (:postgres excluded by test/test_helper.exs)
MIX_ENV=test mix ci                         # Full local PR gate (format, lock, compile, CSS checks, tests, golden, dep_off)
mix ci.audit_45                             # Scoped transactional audit atomicity test bundle
mix ci.install_golden                       # Installer golden-diff, idempotency, passkeys, and test/upgrade_test.exs
MIX_ENV=test mix sigra.dep_off              # Verifies clean build and tests with optional deps disabled
mix credo && mix dialyzer                   # Static analysis and type checking

# Host Phoenix 1.8+ integration workflow
mix sigra.install Accounts User users       # Optional flags: --no-live --api --jwt --no-admin --no-passkeys --no-organizations --no-binary-id
mix ecto.migrate
mix phx.server
```

### Ordered Reimplementation Steps
1. **Bootstrap Mix Project & Dependency Matrix**: Create `mix.exs` targeting Elixir `~> 1.18`, declare required and optional dependencies with `no_warn_undefined` guards, configure `test_load_filters`, `test_ignore_filters`, and environment configs (`config/config.exs`, `config/dev.exs`, `config/test.exs`).
2. **Implement Validated Runtime Config & Admin Bridge**: Build `Sigra.Config` (`new!`, `validate_forwarders`, feature predicates) backed by `NimbleOptions`, and `Sigra.Admin` (`runtime_config!`, `needs_review`).
3. **Build OTP Application Startup Guardrails**: Implement `Sigra.Application` (`start`, `maybe_warn_audit_cleanup_fallback`, `maybe_warn_missing_cookie_domain`, `maybe_warn_missing_forwarder_deps`, `attach_forwarders`, `verify_vault!`, `Sigra.Supervisor`).
4. **Build Transactional Audit Engine**: Implement `Sigra.Audit` with reserved-prefix checks (`log`, `log_multi`, `__log_internal__`), safe wrappers (`log_safe`, `log_multi_safe`), post-commit `:telemetry` emission carrying `:id` and `:occurred_at`, query builders (`query`, `list`, `stream`, `count`), and batched retention `cleanup`.
5. **Implement Core Authentication & Sessions**: Build `Sigra.Auth` covering email normalization and validation, `register` and `register_user_multi`, Argon2id and legacy bcrypt-upgrade `authenticate`, confirmation tokens (HMAC + Base64url + hashed storage) and codes, magic links, password reset, session CRUD with multi-tenant active organization resolution, and `confirm_sudo`.
6. **Implement Atomic Account Mutations**: Build `Sigra.Account` wrapping email change, password change, forced-change clearing, and scheduled account deletion inside `Ecto.Multi` transactions paired with `Sigra.Audit.log_multi_safe`.
7. **Implement API Tokens, JWT Auditing, & Branding**: Build `Sigra.APIToken` (prefixed hashed token lifecycle, `Telemetry.span` verification with failure-only auditing, 300-second throttled async `last_used_at` updates, cursor pagination, scope evaluation, JWT refresh and reuse audits) and `Sigra.Branding` (theme color tokens, dark fallback logo, light-only email logo).
8. **Build Mix Generators, Passkey Assets, & Verification Harness**: Add `mix sigra.install` and `mix sigra.gen.oauth` templates, `priv/sigra/passkey_aaguids.json`, `priv/templates/sigra.install/passkeys/package.json`, the reference Phoenix host (`test/example/mix.exs`, Playwright specs), golden-diff tests, `test/upgrade_test.exs`, and the `mix ci` plus `mix sigra.dep_off` gates.

### Grounded Source Provenance
- **Manifests & Configs**: `mix.exs`, `config/config.exs`, `config/dev.exs`, `config/test.exs`, `release-please-config.json`, `.release-please-manifest.json`, `.impeccable/config.json`, `.planning/config.json`, `.planning/estimation-calibration.json`, `.tool-versions`, `.credo.exs`, `.formatter.exs`, `.github/rulesets/tag-namespace.json`, `.github/workflows/ci-observe.yml`, `.github/dependabot.yml`.
- **Core Library Modules & Symbols**:
  - `lib/sigra.ex`: `Sigra`
  - `lib/sigra/application.ex`: `Sigra.Application`, `start`, `maybe_warn_missing_cookie_domain`, `maybe_warn_audit_cleanup_fallback`, `maybe_warn_missing_forwarder_deps`, `attach_forwarders`, `verify_vault!`, `passkeys_enabled?`, `encrypted_binary_module`
  - `lib/sigra/config.ex`: `Sigra.Config`, `new!`, `validate_forwarders`, `mfa_enabled?`, `passkeys_enabled?`, `enterprise_enabled?`, `oauth_enabled?`, `oauth_providers`
  - `lib/sigra/auth.ex`: `Sigra.Auth`, `normalize_email`, `valid_email?`, `register`, `register_user_multi`, `authenticate`, `authenticate_with_config`, `login_success_password_path`, `login_success_repo_and_audit_multi`, `request_magic_link`, `verify_magic_link`, `generate_confirmation_token`, `confirm_user`, `verify_confirmation_code`, `confirmation_code_user_id`, `request_password_reset`, `reset_password`, `create_session`, `maybe_assign_active_organization`, `assign_explicit_active_organization`, `resolve_and_assign_org`, `load_explicit_active_organization`, `session_create_audit_metadata`, `maybe_put_metadata`, `delete_session`, `delete_all_sessions`, `list_sessions`, `revoke_session`, `confirm_sudo`, `audit_opts_from_keyword`, `audit_opts_from_config`, `audit_scope_column_opts`, `audit_scope_from_opts`
  - `lib/sigra/account.ex`: `Sigra.Account`, `request_email_change`, `confirm_email_change`, `cancel_email_change`, `change_password`, `set_password`, `clear_password_change_requirement`, `schedule_deletion`, `cancel_deletion`, `execute_deletion`, `audit_forced_password_change`, `account_audit_opts`, `audit_enabled?`, `audit_repo_opts`, `scope_to_audit_kw`, `email_request_scope_kw`, `password_change_scope_kw`, `finish_audit_multi`, `unexpected_account_multi!`
  - `lib/sigra/api_token.ex`: `Sigra.APIToken`, `create`, `do_create`, `verify`, `revoke`, `revoke_all`, `list_active`, `can?`, `list_scopes`, `encode_cursor`, `decode_cursor`, `resolve_prefix`, `validate_prefix`, `validate_name`, `validate_expiry`, `extract_scopes`, `maybe_update_last_used`, `append_api_token_jwt_audit_to_multi`, `jwt_refresh_audit_multi_opts`, `jwt_refresh_audit_merged_opts`, `commit_api_token_jwt_audit`, `jwt_audit_emit_invalid_changeset`, `audit_jwt_refresh`, `audit_jwt_refresh_reuse`, `api_token_scope_fields`, `api_token_audit_opts`, `verify_failure_audit_scope_fields`, `verify_failure_audit_opts`, `commit_api_token_verify_failure_audit`, `verify_failure_audit_rescue?`, `verify_failure_audit_emit_invalid_changeset`
  - `lib/sigra/audit.ex`: `Sigra.Audit`, `log`, `log_multi`, `__log_internal__`, `log_safe`, `scope_fields`, `do_log_safe`, `emit_log_safe_error`, `log_multi_safe`, `do_log_multi`, `emit_telemetry_from_changes`, `emit_telemetry`, `query`, `list`, `stream`, `count`, `cleanup`, `do_cleanup`, `delete_in_batches`, `changeset_opts`, `configured_audit_opts`, `reserved_prefix?`, `build_attrs`
  - `lib/sigra/branding.ex`: `Sigra.Branding`, `resolve`, `from_config`, `email_from`, `color_tokens`, `dark_accent_source`, `dark_accent`, `dark_accent_foreground`, `logo`
  - `lib/sigra/admin.ex`: `Sigra.Admin`, `needs_review`, `runtime_config!`
- **Templates, Reference Host, Infrastructure, & Docs**: `README.md`, `CONTRIBUTING.md`, `priv/sigra/passkey_aaguids.json`, `priv/templates/sigra.install/passkeys/package.json`, `test/example/mix.exs`, `test/example/README.md`, `test/example/lib/example_web/live/admin/design_gallery_live.ex`, `test/example/priv/playwright/package.json`, `test/example/priv/playwright/spec-ownership.json`, `test/test_helper.exs`, `test/upgrade_test.exs`, `test/sigra/architecture_guides_contract_test.exs`, `test/sigra/install/design_gallery_isolation_test.exs`, `scripts/db/docker-compose.yml`, `scripts/dev-proxy/docker-compose.yml`, `scripts/uat/docker-compose.yml`, `scripts/uat/docker-compose.watch.yml`, `scripts/brand/package.json`, `scripts/panel/copy-rules.json`, `brand/brand.json`, `brand/tokens.json`, `brand/index.html`, `brand/sigra-brand-book.html`, `brand/sigra-one-page.html`, `brand/assets/README.md`, `brandbook/README.md`, `brandbook/index.html`, `brandbook/logo-options/README.md`, `brandbook/tokens.css`, `brandbook/tokens.json`, `guides/introduction/architecture.md`, `guides/reference/admin-award-ledger.json`, `guides/reference/admin-panel-verdicts.json`, `guides/reference/admin-render-sha.json`, `guides/reference/fix-queue.json`, `guides/reference/floor-rebase-declarations.json`, `docs/NEXT-STEPS-MANUAL.md`, `docs/audit-semantics.md`, `docs/ga-evidence.md`, `docs/nyquist-posture-matrix.md`, `docs/release-runbook-v1-0.md`, `docs/uat-ci-coverage.md`, `docs/launch/v1.0/alternatives.md`, `docs/launch/v1.0/announcement.md`, `docs/launch/v1.0/evidence.md`, `.planning/research/ARCHITECTURE.md`, `.planning/research/v1.51-brand/ARCHITECTURE.md`, `.planning/state.json`, `.continue-here.md`.