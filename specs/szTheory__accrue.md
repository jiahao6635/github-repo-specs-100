# szTheory/accrue — Reimplementation Specification

- **Rank**: 87
- **Repository**: `szTheory/accrue`
- **URL**: https://github.com/szTheory/accrue
- **Commit / Snapshot**: `891ed451b16905ea4a71d6b3653310202bb10b5e` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`Accrue` is a multi-package Elixir, Ecto, and Phoenix subscription billing library monorepo (`1.7.0`) designed around strict host ownership. The host application retains ownership of its generated billing facade (`MyApp.Billing`), HTTP router, authentication boundary, Ecto `Repo`, `Oban` supervisor, `ChromicPDF`, `Finch`, and runtime configuration, while `Accrue` provides the billing engine, processor abstraction, local relational projections, webhook ingestion, entitlements enforcement, invoice PDF rendering, and optional mounted UIs.

Core capabilities span three version-linked Hex packages:

- **`accrue`** (`accrue/mix.exs`): Subscription lifecycle, multi-item plans, schedules, invoicing, checkout reconciliation, idempotency, actor auditing, entitlements gating, dunning hooks, and email plus PDF generation.
- **`accrue_admin`** (`accrue_admin/mix.exs`): Mounted Phoenix LiveView operational admin console for inspecting and replaying webhooks, customers, charges, invoices, and subscriptions.
- **`accrue_portal`** (`accrue_portal/mix.exs`): Mounted first-party checkout and customer self-service portal UI.

The engine enforces a **multi-rail, provider-honest** boundary: a deterministic credential-free `Fake` processor drives local development and merge-blocking CI verification (`VERIFY-01`), `Stripe` returns upstream hosted Checkout and Billing Portal URLs with signed webhook parity, and `Braintree` routes checkout and portal flows to locally mounted `accrue_portal` pages under the same facade. Explicit non-goals include supervising host infrastructure (`Repo`, `Oban`), running a LiveView socket runtime inside always-compiled core modules, silently emulating unsupported processor operations, and exposing internal schemas or reducers as public APIs.

## 2. Tech Stack, Runtime, and Dependencies

The monorepo targets **Elixir `~> 1.19`** (toolchain pinned in `.tool-versions`) and PostgreSQL via `ecto_sql` and `postgrex`. JavaScript, TypeScript (`examples/accrue_host/assets/tsconfig.json`), and Playwright (`accrue_admin/playwright.config.js`) power UI bundling and browser E2E proofs; Tailwind CSS operates exclusively as a compile-time CSS minifier over semantic `ax-*` styles. Local demo orchestration uses Docker Compose (`examples/accrue_host/docker-compose.yml`) and a shared Traefik reverse proxy (`examples/accrue_host/docker/traefik/compose.yml`).

| Category | Dependency | Version Spec | Mode and Role (`accrue/mix.exs`) |
| --- | --- | --- | --- |
| Persistence | `ecto`, `ecto_sql`, `postgrex` | `~> 3.13`, `~> 3.13`, `~> 0.22` | Required; local PostgreSQL projections and transactions |
| Money and Locale | `ex_money`, `decimal`, `ex_cldr`, `ex_cldr_numbers` | `~> 6.2`, `~> 3.0`, `~> 2.47`, `~> 2.38` | Required; `Decimal` 3.x money arithmetic and `Accrue.Cldr` validation |
| Processors | `lattice_stripe`, `braintree` | `~> 2.0`, `~> 0.16` | Required; Stripe and Braintree gateway adapters |
| Jobs and Mail | `oban`, `swoosh`, `mailglass` | `~> 2.21`, `~> 1.25`, `~> 1.0` | Required; async job execution and transactional email delivery |
| Rendering | `rendro`, `chromic_pdf`, `phoenix_live_view` | `~> 1.0`, `~> 1.17`, `~> 1.1` | Required; default PDF renderer, Chromium PDF option, `Phoenix.Component` plus `~H` |
| Web and Security | `plug`, `plug_crypto`, `jose`, `jason` | `~> 1.16`, `~> 2.1`, `~> 1.11`, `~> 1.4` | Required; webhook plugs, signing, JWT crypto, JSON encoding |
| Config and Setup | `nimble_options`, `telemetry`, `igniter` | `~> 1.1`, `~> 1.3`, `~> 0.7.9` | Required (`igniter` compile-time only); schema validation, spans, installer |
| Optional Bridges | `phoenix`, `opentelemetry`, `telemetry_metrics`, `chimeway` | `~> 1.8`, `~> 1.7`, `~> 1.1`, `~> 1.0` | Optional; router macro, OTEL traces, metrics, optional dunning (`CHIMEWAY_PATH`) |
| Quality and Test | `excoveralls`, `mox`, `stream_data`, `ex_doc`, `credo`, `dialyxir` | `~> 0.18` to `~> 1.7` | Dev and test static checks, property tests, docs, coverage |

**LiveView-Runtime-Free Core Invariant**: `phoenix_live_view` is a required core dependency solely because `Phoenix.Component` and the `~H` sigil ship only in that package and render email and invoice templates. `Accrue.Application` declares `extra_applications: [:logger]` only, always-compiled core code contains no `Phoenix.LiveView`, `on_mount`, or `Socket` references, and `Accrue.Live.Entitlements` plus optional `:sigra` (`Accrue.Integrations.Sigra`) and `:chimeway` (`Accrue.Integrations.Chimeway`) bridges are conditionally compiled via `Code.ensure_loaded?`.

## 3. Architecture, Directory Layout, and Module Structure

The monorepo links three Hex packages (`release-please-config.json`, `.release-please-manifest.json`) alongside a reference Phoenix host application, design token brandbook, offline client, cross-wake tracer, and CI E2E seed harness.

| Path (`referenced_paths`) | Subsystem | Responsibility |
| --- | --- | --- |
| `accrue/mix.exs`, `accrue/lib/accrue.ex` | Core Library | OTP app config, dependency graph, root `Accrue` namespace, ExDoc config |
| `accrue/lib/accrue/application.ex` | Boot Guard | `Accrue.Application` boot checks and empty `Accrue.Supervisor` startup |
| `accrue/lib/accrue/config.ex` | Configuration | `Accrue.Config` `NimbleOptions` schema, boot checks, secrets, entitlements read |
| `accrue/lib/accrue/actor.ex` | Context | `Accrue.Actor` process-dict audit actor and idempotency operation ID management |
| `accrue/lib/accrue/auth.ex` | Auth Boundary | `Accrue.Auth` adapter facade for user resolution, admin check, audit, step-up |
| `accrue/lib/accrue/billable.ex` | Schema Mixin | `Accrue.Billable` macro adding polymorphic `has_one :accrue_customer` |
| `accrue/lib/accrue/billing.ex` | Billing API | `Accrue.Billing` public facade for subscriptions, items, schedules, invoices, customers |
| `accrue/lib/accrue/billing_portal.ex` | Portal API | `Accrue.BillingPortal` provider-honest portal URL resolution |
| `accrue/lib/accrue/checkout.ex` | Reconciliation | `Accrue.Checkout` fetch, metadata check, and transactional mirroring |
| `accrue/lib/accrue/cldr.ex`, `accrue/lib/accrue/clock.ex` | Utilities | `Accrue.Cldr` locale backend; `Accrue.Clock` deterministic test clock |
| `accrue_admin/mix.exs`, `accrue_admin/lib/accrue_admin.ex` | Admin UI | `AccrueAdmin` mounted LiveView console (`accrue_admin/guides/spec-overview.md`) |
| `accrue_admin/package.json`, `accrue_admin/playwright.config.js` | Admin E2E | Browser smoke tests and visual rubric (`accrue_admin/e2e/ratchet/DESIGN-LENS-RUBRIC.md`) |
| `accrue_portal/mix.exs`, `accrue_portal/lib/accrue_portal.ex` | Portal UI | `AccruePortal` first-party Braintree checkout and billing portal |
| `examples/accrue_host/mix.exs`, `examples/accrue_host/Makefile` | Host Reference | Checked-in Phoenix host app running `VERIFY-01` proofs and Docker Compose |
| `scripts/ci/accrue_host_seed_e2e.exs` | E2E Seeding | `AccrueHostSeedE2E` idempotent multi-rail fixture generator |
| `brandbook/tokens/tokens.json`, `brandbook/index.html` | Design System | Design tokens and visual harness (`brandbook/README.md`) |
| `packages/accrue-offline-client/README.md`, `examples/crosswake_tracer/capability-report.json` | Ancillary | Offline client docs and cross-wake capability report |
| `.planning/research/ARCHITECTURE.md`, `accrue/guides/architecture.md` | Specs | Admin LiveView canonical page grammar and outside-in billing architecture |

**Admin UI Component Grammar** (`.planning/research/ARCHITECTURE.md`, `accrue_admin/guides/spec-list.md`, `accrue_admin/guides/spec-detail.md`): Every canonical admin list view (`Charges`, `Invoices`, `Customers`, `DashboardLive`, `SubscriptionsLive`) renders an identical component spine: `AppShell.app_shell` -> `section.ax-page` -> `PageHeader.page_header` (exactly two breadcrumbs, short noun title, `:description`, plain `StatStrip.stat_strip` in `:stat_strip`, and `DataTable.filter_toolbar` in `:filter_toolbar`) -> `FlashGroup.flash_group` -> `DataTable` LiveComponent (compact 1–2 line cell renderers plus `FilterChipBar.filter_chip_bar` inside `:list_status` for work-queue lenses). Compiled CSS is read via `File.read!` under `@external_resource` in `Assets` and served with MD5 content hashing.

## 4. Entry Points and Execution Flow

Accrue exposes four primary runtime entry surfaces; each preserves host ownership of process supervision and routing.

1. **OTP Application Boot (`Accrue.Application.start`)**: Triggered automatically when the host starts `:accrue`. Runs six synchronous startup checks (`Accrue.Config.validate_at_boot!`, `Accrue.Auth.Default.boot_check!`, `warn_on_secret_collision`, `warn_pdf_adapter_unavailable`, `warn_oban_queue_vs_pdf_pool`, `warn_company_address_locale_mismatch`) before returning `Supervisor.start_link([], strategy: :one_for_one, name: Accrue.Supervisor)`.
2. **Host Billing Facade and Billable Schemas (`Accrue.Billable`, `Accrue.Billing`, `Accrue.Checkout`, `Accrue.BillingPortal`)**:
   - At compile time, `use Accrue.Billable` registers `@__accrue_billable_type__` and via `__before_compile__` injects a polymorphic `has_one :accrue_customer` plus `customer(struct)` on host schemas such as `MyApp.User` or `Organization`.
   - At runtime, host code invokes generated `MyApp.Billing` or `Accrue.Billing` functions. Calls enter a telemetry span (`span_billing`), obtain an idempotency seed (`Accrue.Actor.current_operation_id!`), validate and normalize parameters, execute the remote processor API write outside any DB transaction, and project the processor response locally inside `Repo.transact`.
3. **Mounted Router, Webhooks, and Admin plus Portal UIs**:
   - Hosts mount `AccrueAdmin` via `AccrueAdmin.Router.accrue_admin(path, opts)` gated by `Accrue.Auth.require_admin_plug()`.
   - Signed webhooks enter a host-wired `use Accrue.Webhook.Handler` plug (compatible with plain `Plug.Router` when `Phoenix` is absent), verify signatures against `Accrue.Config.webhook_signing_secrets(processor)`, seed `Accrue.Actor.put_operation_id(id)`, persist the inbound webhook record, and reconcile local projections asynchronously via host `Oban`.
   - Customer checkout redirects return to host endpoints that invoke `Accrue.Checkout.reconcile(session_id, opts)` to mirror customer and subscription state immediately even before webhook arrival.
4. **CI Fixture and Verification Entry (`AccrueHostSeedE2E.run!`)**: Invoked via `scripts/ci/accrue_host_seed_e2e.exs` with `ACCRUE_HOST_E2E_FIXTURE` to wipe stale Fake records, insert deterministic multi-rail users, orgs, customers, payment methods, subscriptions, invoices, checkout sessions, Connect accounts, discounts, and webhooks, and write a JSON fixture manifest for Playwright.

## 5. Core Data Models, Schemas, and State

Accrue models local PostgreSQL tables as authoritative **projections** of external processor state linked polymorphically to host billable records (`owner_id`, `owner_type`). Every processor-backed entity is keyed by a composite unique index on `(processor, processor_id)`.

| Entity | Primary Relationships and Key Fields | State Invariants and Notes |
| --- | --- | --- |
| `Customer` (`Accrue.Billing.Customer`) | `owner_id`, `owner_type`, `processor`, `processor_id`, `email` | Polymorphic `has_one` from `Accrue.Billable`; default `owner_type` is last module segment (`"User"`) |
| `PaymentMethod` | `customer_id`, `processor`, `processor_id` | Referenced by token in `Subscription.data["payment_method_token"]` |
| `Subscription` | `customer_id`, `processor`, `processor_id`, `status`, `past_due_since`, `dunning_campaign_started_at`, `cancel_at_period_end`, `current_period_start`, `current_period_end`, `data` (JSONB) | Lifecycle statuses (`:active`, `:past_due`, canceled, paused); `changeset` enforces normal transitions while `force_status_changeset` supports recovery seeding |
| `SubscriptionItem` | `subscription_id`, `processor_id`, price and quantity metadata | Supports multi-item subscriptions (`add_item`, `remove_item`, `update_item_quantity`) |
| `Invoice` | `customer_id`, `subscription_id`, `processor`, `processor_id`, `number`, `hosted_url` | Browser Fake fixtures use `inv_host_browser_%` prefix; supports PDF attachment via Rendro or ChromicPDF |
| `CheckoutSession` | `customer_id`, optional `organization_id`, `processor`, `processor_id`, `status` | Covers Stripe hosted sessions and Braintree local host return sessions |
| `Coupon` and `PromotionCode` | Discount definitions plus portal discount mappings | Seeded for hosted and Braintree portal redemption (`insert_fixture_coupon_and_promotion_code!`, `seed_portal_discount_mappings!`) |
| `ConnectAccount` | `organization_id`, `processor_id`, optional capability snapshot | Models connected merchant accounts both with and without cached snapshot payloads |
| `Webhook` | `customer_id`, `subscription_id`, processor event payload and status | Durable inbound event log supporting `AccrueAdmin` inspection and replay |

```sql
-- Core relational projection skeleton (PostgreSQL; schema configurable via billing_schema)
CREATE TABLE accrue_customers (
  id BIGSERIAL PRIMARY KEY,
  owner_id BIGINT NOT NULL,
  owner_type TEXT NOT NULL,
  processor TEXT NOT NULL,           -- "fake" | "stripe" | "braintree"
  processor_id TEXT NOT NULL,
  email TEXT,
  UNIQUE (processor, processor_id),
  UNIQUE (owner_type, owner_id)
);

CREATE TABLE accrue_subscriptions (
  id BIGSERIAL PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES accrue_customers(id),
  processor TEXT NOT NULL,
  processor_id TEXT NOT NULL,
  status TEXT NOT NULL,              -- "active" | "past_due" | ...
  past_due_since TIMESTAMPTZ,
  dunning_campaign_started_at TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN NOT NULL DEFAULT FALSE,
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  data JSONB NOT NULL DEFAULT '{}'::jsonb,
  UNIQUE (processor, processor_id)
);
```

**Process-Local and Node-Local Runtime State**:
- **Process Dictionary (`Accrue.Actor`)**: Stores current audit actor map `%{type: atom()}` under key `Accrue.Actor` and deterministic outbound idempotency seed string under `:accrue_operation_id`.
- **Persistent Term (`Accrue.Application`)**: Stores `:accrue_oban_queue_vs_pdf_pool_warned?` boolean latch so pool-oversubscription warnings emit once per VM boot.
- **Test Clock (`Accrue.Clock`)**: Diverts `utc_now()` to `Accrue.Processor.Fake.now()` when `:accrue` `:env` is `:test`, keeping trial, period, and dunning windows deterministic.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Core Elixir Public API Surface

Every mutating function in `Accrue.Billing` ships in both tuple-returning (`{:ok, struct} | {:error, term()}`) and raising (`!`) variants.

| Module | Exact Signatures | Contract and Behavior |
| --- | --- | --- |
| `Accrue.Billing` | `subscribe(user, price_id_or_opts \\ [], opts \\ [])`, `get_subscription(id, opts \\ [])`, `swap_plan(sub, new_price_id, opts)`, `cancel(sub, opts \\ [])`, `cancel_at_period_end(sub, opts \\ [])`, `resume(sub, opts \\ [])`, `pause(sub, opts \\ [])`, `unpause(sub, opts \\ [])`, `update_quantity(sub, quantity, opts \\ [])`, `comp_subscription(billable, price_spec, opts \\ [])` | Core subscription lifecycle; raises on `!` variants; hard-fails on unsupported processor ops |
| `Accrue.Billing` | `add_item(sub, price_id, opts \\ [])`, `remove_item(item, opts \\ [])`, `update_item_quantity(item, quantity, opts \\ [])` | Multi-item subscription mutations (plus `!` variants) |
| `Accrue.Billing` | `subscribe_via_schedule(billable, phases, opts \\ [])`, `update_schedule(sched, params, opts \\ [])`, `release_schedule(sched, opts \\ [])`, `cancel_schedule(sched, opts \\ [])` | Multi-phase subscription schedule management (plus `!` variants) |
| `Accrue.Billing` | `preview_upcoming_invoice(sub_or_customer, opts \\ [])`, `finalize_invoice(invoice, opts \\ [])`, `management(source, opts \\ [])`, `update_customer(customer, attrs)` | Invoice preview and finalization, management actions, customer projection updates |
| `Accrue.Checkout` | `reconcile(session_id, opts \\ [])`, `reconcile!(id)` | Fetches session, validates `:expected_metadata`, mirrors paid customer and subscription |
| `Accrue.Billable` | `use Accrue.Billable`, `__accrue__(:billable_type)`, `customer(struct)` | Attaches polymorphic `has_one :accrue_customer` and lazy customer lookup |
| `Accrue.Auth` | `current_user(conn)`, `require_admin_plug()`, `user_schema()`, `log_audit(user, event)`, `actor_id(user)`, `admin?(user)`, `step_up_challenge(user, action)`, `verify_step_up(user, params, action)` | Delegates to `:auth_adapter` (default `Accrue.Auth.Default`) with optional step-up verification |
| `Accrue.Actor` | `put_current(actor_or_nil)`, `current()`, `with_actor(actor, fun)`, `current_operation_id()`, `put_operation_id(id_or_nil)`, `current_operation_id!()`, `types()` | Process-scoped actor and idempotency seed management |
| `Accrue.Config` | `validate!(opts)`, `get!(key)`, `schema()`, `compile_time_billing_schema()`, `billing_schema()`, `validate_at_boot!()`, `webhook_signing_secrets(processor)`, `ensure_oban_configured!(cfg)`, `ensure_oban_supervised!(resolver)`, `ensure_migrations_current!(migrations)` | `NimbleOptions` config validation, secret lookup, runtime prerequisite assertions |

### HTTP Mount Points, Webhooks, and Entitlement Guard Protocol

| Interface | Example Endpoint (Host-Owned Mount) | Protocol and Status Codes |
| --- | --- | --- |
| Mounted Admin UI | `GET http://accrue.localhost/admin` | LiveView mount via `AccrueAdmin.Router.accrue_admin(path, opts)`; protected by `Accrue.Auth.require_admin_plug()` |
| Mounted Portal UI | `GET http://accrue.localhost/portal` | First-party Braintree portal (`AccruePortal`); Stripe returns external upstream portal URLs via `Accrue.BillingPortal` |
| Mounted Checkout UI | `GET http://accrue.localhost/checkout` | First-party Braintree checkout and return flow; Stripe returns external hosted Checkout URLs |
| Signed Webhooks | `POST http://accrue.localhost/webhooks/stripe`, `POST http://accrue.localhost/webhooks/braintree` | Host `use Accrue.Webhook.Handler` plug; verifies signatures via `Accrue.Config.webhook_signing_secrets(processor)` |
| Entitlement Guards | Host routes and LiveView `on_mount` (`Accrue.Live.Entitlements`) | Boolean gate check; default deny returns HTTP `403 Forbidden` with content-negotiated opaque body (no feature, plan, or sub leakage); HTTP `402` is opt-in only; precedence is per-guard `on_deny` -> global config -> built-in `403` (no default redirect) |

### CLI Commands, Mix Aliases, and Automation Targets

| Command | Working Scope | Purpose |
| --- | --- | --- |
| `mix test.all` | Package `accrue/mix.exs` | Format check, `mix credo --strict`, `compile --warnings-as-errors`, `mix test` |
| `mix test.live`, `mix test.live_connect` | Package `accrue/mix.exs` | Runs `--only live_stripe` and `--only live_stripe_connect` (skips cleanly if `STRIPE_TEST_SECRET_KEY` unset) |
| `mix verify.full`, `mix verify` | Host app `examples/accrue_host/mix.exs` | CI-equivalent merge-blocking Fake UAT gate (`VERIFY-01`) and fast bounded Fake slice |
| `make proxy`, `make up` | Host app `examples/accrue_host/Makefile` | Starts shared Traefik proxy and host demo stack at `http://accrue.localhost/admin` |
| `npm run e2e:visuals` | Host app `examples/accrue_host/package.json` | Captures full-page Playwright PNG walkthroughs of host plus mounted admin |
| `mix run scripts/ci/accrue_host_seed_e2e.exs` | Repo root | Executes `AccrueHostSeedE2E.run!` to reset and seed E2E fixtures into JSON manifest |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Boot Validation and Operational Health Checks (`Accrue.Application`)

On OTP boot, `Accrue.Application.start` executes hard validations first and advisory operational checks second, never blocking supervisor startup on non-fatal warnings:

```elixir
# Accrue.Application.start(_type, _args) & Accrue.Actor.current_operation_id!()
def start(_type, _args) do
  :ok = Accrue.Config.validate_at_boot!()
  :ok = Accrue.Auth.Default.boot_check!()
  :ok = warn_on_secret_collision()
  :ok = warn_pdf_adapter_unavailable()
  :ok = warn_oban_queue_vs_pdf_pool()
  :ok = warn_company_address_locale_mismatch()
  Supervisor.start_link([], strategy: :one_for_one, name: Accrue.Supervisor)
end

def current_operation_id!() do
  case Process.get(:accrue_operation_id) do
    id when is_binary(id) -> id
    nil ->
      case Accrue.Config.get!(:idempotency_mode) do
        :strict -> raise Accrue.ConfigError, key: :idempotency_mode, message: "no operation_id..."
        _       -> id = Ecto.UUID.generate(); Logger.warning("..."); id
      end
  end
end
```

Key check algorithms in `accrue/lib/accrue/application.ex`:
- **Oban vs ChromicPDF Pool Check (`warn_oban_queue_vs_pdf_pool`)**: Checks `:persistent_term.get(:accrue_oban_queue_vs_pdf_pool_warned?, false)`. Only when unwarned, `:attach_invoice_pdf` is `true` (default), `:invoice_pdf_adapter` is `Accrue.InvoiceRenderer.ChromicPDF` (default is `Accrue.InvoiceRenderer.Rendro`), and `:accrue_mailers` concurrency from `Application.get_env(:accrue, Oban, [])[:queues]` (supporting both `{:accrue_mailers, int}` and `{:accrue_mailers, [limit: int]}`) strictly exceeds `:chromic_pdf_pool_size` (default `3`), latches `:persistent_term` to `true` and logs a warning.
- **EU and CA Invoice Compliance Check (`warn_company_address_locale_mismatch`)**: Verifies whether `:branding` `:company_address` is a non-empty binary (`branding_has_company_address?`); if absent, samples customer locales (`sample_customer_locales`) and matches `eu_ca_locale?` (prefixes `"fr"`, `"de"`, `"nl"` or exact values `"en-GB"`, `"en-CA"`, `"en_GB"`, `"en_CA"`), warning operators of missing statutory address fields.
- **PDF Adapter Drift Check (`warn_pdf_adapter_unavailable`)**: Distinguishes explicit `:invoice_pdf_adapter` configuration from legacy `:pdf_adapter` (default `Accrue.PDF.ChromicPDF`), invoking `maybe_warn_missing_chromic_invoice_renderer` and `maybe_warn_legacy_pdf_adapter_without_invoice_adapter` conditioned on `Accrue.Env.mix_env()`.

### 7.2 Actor Scoping and Idempotent Processor-First Mutations (`Accrue.Actor`, `Accrue.Billing`)

`Accrue.Actor.with_actor(actor, fun)` captures `prior = current()`, validates `actor.type in @actor_types` via `put_current`, executes `fun.()`, and restores `prior` in an `after` block so nested calls never leak actor context. Outbound writes (modeled on `Accrue.Billing.update_customer`) enforce strict **processor-first authority** so failed remote writes never mutate local state and slow network I/O never holds PostgreSQL locks:

```elixir
# Processor-first mutation (Accrue.Billing) & Checkout reconciliation (Accrue.Checkout)
def update_customer(%Customer{} = customer, attrs) do
  span_billing(:customer, :update, customer, [], fn ->
    op_id = Accrue.Actor.current_operation_id!()
    with {:ok, valid} <- validate_customer_update_attrs(attrs),
         norm = normalize_customer_update_attrs(customer, valid),
         {:ok, remote} <- Processor.update_customer(customer.processor_id, norm, []) do
      Repo.transact(fn -> persist_projection_and_audit(customer, remote, norm, op_id) end)
    end
  end)
end

def reconcile(session_id, opts \\ []) do
  with {:ok, session} <- Processor.__impl__().checkout_session_fetch(session_id, []),
       :ok <- validate_expected_metadata(session, Keyword.get(opts, :expected_metadata)) do
    if paid_checkout?(session) do
      Repo.transact(fn -> mirror_customer(session); mirror_subscription(session) end)
    end
  end
end
```

- **Safe Telemetry Metadata (`billing_metadata`)**: Emits only allowlisted non-PII dimensions (`:processor`, `:operation` formatted as `"#{resource}.#{action}"`, `:customer_id`).
- **Checkout Anti-Hijack and Serialization (`Accrue.Checkout.reconcile`)**: Fetches the session outside any transaction, checks optional `:expected_metadata` to ensure the returning user owns the session, gates on `paid_checkout?`, and opens `Repo.transact` to serialize local writes against concurrent webhook processing. `extract_customer_id` and `extract_subscription_id` normalize both raw binary IDs and expanded Stripe structs via `maybe_id`.

### 7.3 Entitlements Gating, Auth Fallback, and E2E Fixture Idempotency

- **Entitlements Resolution (`.planning/config.json`, `Accrue.Config.entitlements`)**: Reads the runtime host catalog without injecting rigid nested plan defaults, applying `Keyword.put_new` defaults solely for guard keys `:billable`, `:on_deny`, and `:deny_path`. Gate checks return a plain boolean; the distinction between "denied" and "could not evaluate" is reported via telemetry reason metadata.
- **Admin Authorization (`Accrue.Auth.admin?`)**: Returns `false` for `nil` and non-maps; for maps delegates to the configured `:auth_adapter` with an `admin_fallback?` check. Step-up challenges (`step_up_challenge`, `verify_step_up`) resolve through `step_up_adapter()`.
- **Idempotent E2E Seeding (`AccrueHostSeedE2E.run!`)**: `cleanup_fixture_footprint!` deletes prior Fake browser invoices (`processor == "fake"` matching `'inv_host_browser_%'`) and transient Fake subscriptions (`sub_fake_%`) before seeding so `(processor, processor_id)` unique indexes never collide across Playwright reruns. Dunning recovery fixtures compute `campaign_started_at = DateTime.add(Accrue.Clock.utc_now(), -5 * 86_400, :second)` and persist `:past_due` via `Subscription.force_status_changeset`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Matrix

| Key or Env Var | Source | Default | Behavior |
| --- | --- | --- | --- |
| `:auth_adapter` | `:accrue` app env | `Accrue.Auth.Default` | Host auth module implementing `Accrue.Auth` callbacks |
| `:idempotency_mode` | `:accrue` app env | `:warn` | `:strict` raises `Accrue.ConfigError` when operation ID missing; `:warn` generates UUID |
| `:env` | `:accrue` app env | `:prod` | When `:test`, `Accrue.Clock.utc_now()` returns `Accrue.Processor.Fake.now()` |
| `:invoice_pdf_adapter` | `:accrue` app env | `Accrue.InvoiceRenderer.Rendro` | PDF backend; `Accrue.InvoiceRenderer.ChromicPDF` activates pool check |
| `:attach_invoice_pdf`, `:chromic_pdf_pool_size` | `:accrue` app env | `true`, `3` | Controls PDF mail attachment and Oban concurrency warning threshold |
| `:branding` (`:company_address`) | `:accrue` app env | `[]` | Validated at boot against sampled EU and CA customer locales |
| `Oban` (`:queues`) | `:accrue` app env | Host-owned | Validated via `ensure_oban_configured!` and `ensure_oban_supervised!` |
| `CHIMEWAY_PATH` | OS env (`accrue/mix.exs`) | Unset (`~> 1.0` Hex) | Overrides optional `:chimeway` dunning dependency to a local path |
| `STRIPE_TEST_SECRET_KEY` | OS env | Unset | Enables live Stripe parity tests (`mix test.live`); skipped when unset |
| `ACCRUE_HOST_E2E_FIXTURE` | OS env | Required by `run!` | Output file path for JSON fixture written by `AccrueHostSeedE2E.write_fixture!` |
| `ACCRUE_HOST`, `COMPOSE_PROJECT_NAME`, `INSTANCE` | `examples/accrue_host/.env.example` | `accrue.localhost`, `accrue-host` | Isolates parallel Docker Compose instances and Traefik routing |
| `ACCRUE_HOST_DOCKER_PORT`, `ACCRUE_HOST_DOCKER_BIND`, `PGPORT` | `examples/accrue_host/.env.example` | Ephemeral, `127.0.0.1`, ephemeral | Optional fixed fallback port binding when running without Traefik proxy |

### Error Taxonomy and Edge Cases

- **`Accrue.ConfigError`**: Raised during `Accrue.Config.validate_at_boot!`, missing Oban supervision or migrations (`ensure_oban_configured!`, `ensure_oban_supervised!`, `ensure_migrations_current!`), and `:strict` idempotency violations without `Accrue.Plug.PutOperationId` or `opts[:operation_id]`.
- **`ArgumentError`**: Raised by `Accrue.Actor.put_current` when passed a non-map or an unrecognized `:type` outside `@actor_types`.
- **Unsupported Processor Operations**: Public facade calls fail explicitly with a processor-operation-unsupported error rather than falling back silently across Stripe, Braintree, and Fake.
- **Generated File Ownership**: Re-running the Igniter installer refreshes only pristine stamped generated files; any host-edited files are preserved untouched.
- **Admin CSS Staleness Trap**: Because `Assets` embeds compiled CSS at compile time under `@external_resource`, CSS source edits have no effect until the Tailwind minify build regenerates the embedded static bundle.
- **Database Migration Verification**: `Accrue.Config.ensure_migrations_current!` supports a pre-fetched migration list, zero-arity fetcher callback, or default Repo check so production deployments fail fast on pending billing migrations.

### Packaging and Release Deployment

`accrue/mix.exs` packages `lib`, `priv`, `guides`, `mix.exs`, `README*`, `LICENSE*`, and `CHANGELOG*` under the MIT license. `release-please-config.json` uses the `linked-versions` plugin (`groupName: "accrue-monorepo"`) to bump `accrue`, `accrue_admin`, and `accrue_portal` lockstep with per-component tags (`accrue-v1.7.0`, tracked in `.release-please-manifest.json`). Local host deployments run via `examples/accrue_host/docker-compose.yml`, joining the shared `proxy` Docker network managed by `examples/accrue_host/docker/traefik/compose.yml` or falling back automatically to a host-bound ephemeral port on `127.0.0.1`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Verification, and Local Demo Commands

```bash
# 1. Core library strict quality and unit gate (run in directory of accrue/mix.exs)
mix deps.get && mix test.all

# 2. Optional Stripe test-mode parity (requires STRIPE_TEST_SECRET_KEY)
mix test.live
mix test.live_connect

# 3. CI-equivalent Fake-backed VERIFY-01 proof gate (run in directory of examples/accrue_host/mix.exs)
mix verify.full      # full merge-blocking UAT + browser contract
mix verify           # faster bounded Fake slice
npm run e2e:visuals  # Playwright full-page screenshots of host + mounted admin

# 4. Local Docker + Traefik demo stack (run in directory of examples/accrue_host/Makefile)
make proxy && make up
```

### Ordered Reimplementation Steps

1. **Bootstrap Linked Monorepo**: Create three Mix projects (`accrue`, `accrue_admin`, `accrue_portal`) pinned to Elixir `~> 1.19` with shared Release Please config (`release-please-config.json`) and strict Credo plus Dialyzer rules (`accrue/.credo.exs`, `accrue/.dialyzer_ignore.exs`).
2. **Implement Core Foundations (`accrue`)**: Build `Accrue.Config` (`NimbleOptions` schema, boot checks, secret rotation, migration and Oban assertions), `Accrue.Clock` (test diversion to Fake clock), `Accrue.Actor` (process-dict actor plus `:strict` and `:warn` operation IDs), `Accrue.Auth` (adapter + step-up), and `Accrue.Application` (6-step boot sequence + empty `Accrue.Supervisor`).
3. **Model Projections and Polymorphic Billables**: Implement PostgreSQL migrations with composite `(processor, processor_id)` unique indexes across `Customer`, `PaymentMethod`, `Subscription`, `SubscriptionItem`, `Invoice`, `CheckoutSession`, `Coupon`, `PromotionCode`, `ConnectAccount`, and `Webhook`, plus `Accrue.Billable` macro (`__using__`, `__before_compile__`).
4. **Build Processor Abstraction and Fake Engine**: Define processor behaviour with explicit capability labeling (hard-failing unsupported ops), deterministic `Accrue.Processor.Fake` with controllable clock, Stripe adapter (`lattice_stripe`), and Braintree adapter (`braintree`).
5. **Implement Billing Facade, Checkout Reconciliation, and Webhooks**: Build `Accrue.Billing` (processor-first writes outside `Repo.transact`, paired bang functions, allowlisted telemetry spans), `Accrue.Checkout.reconcile` (metadata check + serialized mirroring), `Accrue.BillingPortal`, and `use Accrue.Webhook.Handler` plug plus Oban workers.
6. **Add Entitlements, Email, and PDF Pipeline**: Implement boolean entitlements resolution (`Accrue.Config.entitlements`), opaque `403` HTTP guards, conditionally compiled `Accrue.Live.Entitlements` (preserving LiveView-runtime-free core), `Accrue.Cldr`, Swoosh plus Mailglass templates via `~H`, and Rendro plus ChromicPDF renderers.
7. **Build Mounted UIs (`accrue_admin` and `accrue_portal`)**: Implement `AccrueAdmin.Router.accrue_admin(path, opts)` using the canonical `AppShell` -> `PageHeader` -> `FlashGroup` -> `DataTable` + `FilterChipBar` spine with compile-time MD5-hashed `ax-*` CSS bundles, and implement `AccruePortal` for Braintree local checkout and portal routes.
8. **Verify with Reference Host and E2E Proofs**: Wire a host Phoenix app (`examples/accrue_host/mix.exs`), port `AccrueHostSeedE2E` (`scripts/ci/accrue_host_seed_e2e.exs`) for idempotent multi-rail seeding, and validate with `mix test.all`, `mix verify.full`, and Playwright suites (`accrue_admin/playwright.config.js`).

### Grounded Source Provenance

- **Inspected Manifests, Configs, and Guides**: `README.md`, `accrue/mix.exs`, `accrue_admin/mix.exs`, `accrue_admin/package.json`, `accrue_admin/playwright.config.js`, `accrue_portal/mix.exs`, `.release-please-manifest.json`, `release-please-config.json`, `.tool-versions`, `.planning/config.json`, `.planning/research/ARCHITECTURE.md`, `.planning/hygiene/sensitive-token-census.json`, `accrue/guides/architecture.md`, `accrue_admin/guides/spec-overview.md`, `accrue_admin/guides/spec-list.md`, `accrue_admin/guides/spec-detail.md`, `accrue_admin/e2e/ratchet/DESIGN-LENS-RUBRIC.md`, `examples/accrue_host/.env.example`, `examples/accrue_host/mix.exs`, `examples/accrue_host/Makefile`, `examples/accrue_host/docker-compose.yml`, `examples/accrue_host/docker/traefik/compose.yml`, `examples/accrue_host/package.json`, `examples/accrue_host/assets/tsconfig.json`, `brandbook/tokens/tokens.json`, `brandbook/index.html`, `brandbook/README.md`, `packages/accrue-offline-client/README.md`, `examples/crosswake_tracer/capability-report.json`, `accrue/.credo.exs`, `accrue/.dialyzer_ignore.exs`.
- **Inspected Core Modules and Symbols**: `accrue/lib/accrue.ex` (`Accrue`), `accrue_admin/lib/accrue_admin.ex` (`AccrueAdmin`), `accrue_portal/lib/accrue_portal.ex` (`AccruePortal`), `accrue/lib/accrue/application.ex` (`Accrue.Application`: `start`, `warn_pdf_adapter_unavailable`, `warn_oban_queue_vs_pdf_pool`, `warn_company_address_locale_mismatch`, `branding_has_company_address?`, `mailer_queue_concurrency`, `sample_customer_locales`, `eu_ca_locale?`, `safe_mix_env`, `maybe_warn_missing_chromic_invoice_renderer`, `maybe_warn_legacy_pdf_adapter_without_invoice_adapter`, `warn_on_secret_collision`), `accrue/lib/accrue/config.ex` (`Accrue.Config`: `validate!`, `get!`, `schema`, `compile_time_billing_schema`, `billing_schema`, `validate_at_boot!`, `webhook_signing_secrets`, `ensure_oban_configured!`, `ensure_oban_supervised!`, `ensure_migrations_current!`), `accrue/lib/accrue/actor.ex` (`Accrue.Actor`: `put_current`, `current`, `with_actor`, `current_operation_id`, `put_operation_id`, `current_operation_id!`, `types`), `accrue/lib/accrue/auth.ex` (`Accrue.Auth`: `current_user`, `require_admin_plug`, `user_schema`, `log_audit`, `actor_id`, `admin?`, `step_up_challenge`, `verify_step_up`, `step_up_adapter`, `admin_fallback?`), `accrue/lib/accrue/billable.ex` (`Accrue.Billable`: `MyApp.User`, `__using__`, `__accrue__`, `__before_compile__`, `customer`), `accrue/lib/accrue/billing.ex` (`Accrue.Billing`: `subscribe`, `subscribe!`, `get_subscription`, `get_subscription!`, `swap_plan`, `swap_plan!`, `cancel`, `cancel!`, `cancel_at_period_end`, `cancel_at_period_end!`, `resume`, `resume!`, `pause`, `pause!`, `unpause`, `unpause!`, `update_quantity`, `update_quantity!`, `preview_upcoming_invoice`, `preview_upcoming_invoice!`, `comp_subscription`, `comp_subscription!`, `add_item`, `add_item!`, `remove_item`, `remove_item!`, `update_item_quantity`, `update_item_quantity!`, `management`, `subscribe_via_schedule`, `subscribe_via_schedule!`, `update_schedule`, `update_schedule!`, `release_schedule`, `release_schedule!`, `cancel_schedule`, `cancel_schedule!`, `finalize_invoice`, `finalize_invoice!`), `accrue/lib/accrue/billing_portal.ex` (`Accrue.BillingPortal`), `accrue/lib/accrue/checkout.ex` (`Accrue.Checkout`: `reconcile`, `reconcile!`, `paid_checkout?`, `validate_expected_metadata`, `mirror_customer`, `mirror_subscription`, `mirror_subscription_row`, `extract_customer_id`, `extract_subscription_id`, `maybe_id`), `accrue/lib/accrue/cldr.ex` (`Accrue.Cldr`), `accrue/lib/accrue/clock.ex` (`Accrue.Clock`: `utc_now`), and `scripts/ci/accrue_host_seed_e2e.exs` (`AccrueHostSeedE2E`: `run!`, `cleanup_fixture_footprint!`, `create_user!`, `insert_org_customer!`, `insert_org_payment_methods!`, `insert_payment_method!`, `insert_fixture_invoice!`, `insert_recovery_subscription!`, `insert_org_fixture_subscription!`, `insert_fixture_connect_account!`, `insert_fixture_connect_account_without_snapshot!`, `insert_fixture_coupon_and_promotion_code!`, `insert_fixture_customer!`, `set_fixture_membership_role!`, `insert_fixture_membership!`, `insert_portal_checkout_customer!`, `insert_org_checkout_customer!`, `insert_portal_payment_methods!`, `insert_portal_subscription!`, `insert_portal_partial_subscription!`, `insert_portal_invoice!`, `insert_portal_checkout_session!`, `insert_braintree_host_return_session!`, `seed_portal_discount_mappings!`, `insert_fixture_subscription!`, `insert_fixture_subscription_item!`, `insert_fixture_webhook!`, `insert_second_fixture_webhook!`, `build_first_run_webhook`, `write_fixture!`).