# noshahi-devs/word-cart-admin-email — Reimplementation Specification

- **Rank**: 3
- **Repository**: `noshahi-devs/word-cart-admin-email`
- **URL**: https://github.com/noshahi-devs/word-cart-admin-email
- **Commit / Snapshot**: `ecfdaaba9705288598b5ca9ae079dc3075724ac9` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`noshahi-devs/word-cart-admin-email` (titled `world-cart-admin` in `README.md`) is a multi-tenant e-commerce ERP, multi-store commerce, dual-wallet finance, and administration platform combining a layered ASP.NET Core ASP.NET Boilerplate (ABP) backend (`Elicom`) with four standalone Angular web frontends and SQL Server operational scripts.

Core capabilities established across the repository:
- **Multi-tenant commerce and ERP API**: Tenant-scoped identity, roles, stores, product catalogs, shopping carts, customer and supplier orders, normal and SmartStore wallet ledgers, card and balance reporting, and support ticketing (`aspnet-core/Elicom.sln`, `Primeship/swagger.json`).
- **Four role- and brand-specific Angular portals**:
  - **Primeship (`noshahi-mart`)**: 3D glassmorphism Admin and Seller ERP dashboard for Tenant 2 (`Primeship/README.md`, `Primeship/package.json`).
  - **Classic Elicom Admin UI**: Zoneless ABP + AdminLTE + PrimeNG management console with SignalR (`angular/package.json`, `angular/src/main.ts`).
  - **Elicom Storefront (`elicom-frontend`)**: Customer-facing Angular SPA with splash-loader handoff (`elicom-frontend/src/main.ts`).
  - **Easy Finora (`easy-finora-frontend`)**: Financial and wallet portal Angular SPA (`easy-finora-frontend/src/main.ts`).
- **Client-side hardening and ABP UI utilities**: HTML markup sanitization (`sanitizeMarkup`), DevTools inspection deterrence (`inspect-guard.js`), busy overlays (`freeze-ui.js`), and SweetAlert2 notifications (`abp.sweet-alert.js`).
- **Embedded Playwright automation runtime**: Node.js driver, browser launcher, Android ADB server, accessibility snapshot normalizer, and CLI packaged inside backend publish outputs.

**Explicit Non-Goals for Reimplementation**: Do not reproduce committed ephemeral artifacts, credential or token JSON dumps, compiled publish folders, or vendored `.playwright` copies checked into the repository; implement those capabilities via standard package registries, environment variables, and clean CI pipelines.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans 4,296 files across JavaScript (767), C# (520), TypeScript (421), HTML (259), SCSS (162), PowerShell (48), CSS (28), Python (7), SQL (6), Dockerfiles (5), and Less (1), licensed under MIT.

| Subsystem | Runtime & Tooling | Primary Packages & Versions | Manifest Source |
| :--- | :--- | :--- | :--- |
| Backend API Host | .NET 8.0 SDK & ASP.NET Core 8.0 runtime; SQL Server (`ElicomDb`) | ABP layered .NET solution (`Elicom.Core`, `Elicom.Application`, `Elicom.EntityFrameworkCore`, `Elicom.Web.Core`, `Elicom.Web.Host`, `Elicom.Migrator`) | `_tmp_build_out/Dockerfile`, `aspnet-core/Elicom.sln` |
| Primeship ERP SPA | Node.js 18+, npm 10.9.0, Angular 21.1.0, TypeScript `~5.9.2` | Angular core, router, forms, animations, platform-browser (`^21.1.0`), `primeng` (`^21.0.4`), `primeicons` (`^7.0.0`), `chart.js` (`^4.5.1`), `three` (`^0.182.0`), `sweetalert2` (`^11.26.21`), FontAwesome Free (`^7.2.0`), `rxjs` (`~7.8.0`), `zone.js` (`^0.16.0`), `vitest` (`^4.0.8`), `jsdom` (`^27.1.0`) | `Primeship/package.json`, `Primeship/tsconfig.json` |
| Classic Elicom Admin UI | Node.js 20, Yarn, Angular 19.2.1, TypeScript `5.8.2`, .NET 9.0 wrapper, Nginx | Angular suite (`^19.2.1`), `abp-ng2-module` (`12.1.0`), `abp-web-resources` (`^6.1.0`), SignalR client (`^8.0.7`), `primeng` (`^19.0.9`) with Lara theme, `admin-lte-css-only` (`^3.2.0`), `ngx-bootstrap` (`^19.0.2`), `ngx-pagination` (`^6.0.3`), `moment` (`2.30.1`), `moment-timezone` (`0.5.47`), `lodash-es` (`^4.17.21`), `sweetalert2` (`^11.17.2`), `push.js` (`1.0.12`), `rtl-detect` (`^1.1.2`), `nswag` (`^14.2.0`), ESLint (`^9.21.0`), Karma (`~6.4.4`), Jasmine (`~5.1.0`), Protractor (`~7.0.0`) | `angular/package.json`, `angular/Dockerfile`, `angular/Elicom.AngularUI.csproj` |
| Elicom & Easy Finora SPAs | Node.js, Angular standalone bootstrap, TypeScript | Standalone `App` + `appConfig` shells with shared security assets | `elicom-frontend/package.json`, `easy-finora-frontend/package.json` |
| Automation Driver | Node.js CommonJS runtime | Bundled Playwright server, stdio driver, CLI, accessibility client, Android ADB client, `yazl`, `yauzl`, `extract` | `_tmp_build_out/.playwright/package/package.json`, `.deploy-check/elicom-api/.playwright/package/package.json` |

## 3. Architecture, Directory Layout, and Module Structure

The platform follows a hub-and-spoke multi-tenant architecture: a central 6-project ABP .NET backend exposes REST and SignalR services backed by SQL Server, while four independent Angular workspaces consume the API and embed identical client-side DOM and DevTools security scripts.

| Layer | Grounded Repository Paths | Responsibilities |
| :--- | :--- | :--- |
| Backend Solution & Projects | `aspnet-core/Elicom.sln`, `aspnet-core/src/Elicom.Core/Elicom.Core.csproj`, `aspnet-core/src/Elicom.EntityFrameworkCore/Elicom.EntityFrameworkCore.csproj`, `aspnet-core/src/Elicom.Application/Elicom.Application.csproj`, `aspnet-core/src/Elicom.Web.Core/Elicom.Web.Core.csproj`, `aspnet-core/src/Elicom.Web.Host/Elicom.Web.Host.csproj`, `aspnet-core/src/Elicom.Migrator/Elicom.Migrator.csproj` | Domain entities and RBAC (`Core`), EF Core persistence (`EntityFrameworkCore`), business services and DTOs (`Application`), JWT and ABP HTTP plumbing (`Web.Core`), HTTP API host (`Web.Host`), and CLI DB migrator (`Migrator`). |
| Backend Tests | `aspnet-core/test/Elicom.Tests/Elicom.Tests.csproj`, `aspnet-core/test/Elicom.Web.Tests/Elicom.Web.Tests.csproj` | Application-layer unit tests and ASP.NET Core web host integration tests. |
| Primeship ERP Portal | `Primeship/package.json`, `Primeship/angular.json`, `Primeship/tsconfig.json`, `Primeship/swagger.json`, `Primeship/README.md`, `Primeship/src/main.ts`, `Primeship/src/assets/security/dom-guard.js`, `Primeship/src/assets/security/inspect-guard.js` | Angular 21 standalone Admin and Seller ERP dashboard (Tenant 2, 3D glassmorphism, Chart.js, Three.js) with DOM sanitization and full-overlay DevTools guard. |
| Classic Elicom Admin UI | `angular/package.json`, `angular/tsconfig.json`, `angular/src/tsconfig.json`, `angular/e2e/tsconfig.json`, `angular/Elicom.AngularUI.csproj`, `angular/Elicom.AngularUI.sln`, `angular/README.md`, `angular/src/main.ts`, `angular/src/assets/abp-web-resources/abp.freeze-ui.js`, `angular/src/assets/abp-web-resources/abp.sweet-alert.js`, `angular/src/assets/freeze-ui/freeze-ui.js`, `angular/src/assets/security/dom-guard.js` | Angular 19 zoneless + hydrated ABP AdminLTE portal with SignalR, NSwag proxies, FreezeUI busy overlay, SweetAlert2 ABP bridge, and DOM sanitizer. |
| Elicom Storefront & Easy Finora | `elicom-frontend/package.json`, `elicom-frontend/tsconfig.json`, `elicom-frontend/README.md`, `elicom-frontend/src/main.ts`, `elicom-frontend/src/assets/security/dom-guard.js`, `elicom-frontend/src/assets/security/inspect-guard.js`, `easy-finora-frontend/package.json`, `easy-finora-frontend/tsconfig.json`, `easy-finora-frontend/src/main.ts`, `easy-finora-frontend/src/assets/security/dom-guard.js`, `easy-finora-frontend/src/assets/security/inspect-guard.js` | Standalone Angular storefront (dismisses `#app-loader` on boot) and finance portal, each shipping `dom-guard.js` and `inspect-guard.js`. |
| SQL Maintenance Scripts | `CREATE_PRIME_SHIP_ADMIN.sql`, `PRIME_SHIP_ADMIN_FIX.sql`, `aspnet-core/DeleteUser.sql`, `aspnet-core/Updated User Delete SQLQuery3.sql`, `aspnet-core/UpdatedUserDelete.sql`, `aspnet-core/db_fix.sql` | Tenant 2 admin user provisioning, admin role repair, transactional cascading user purge, and schema fixes. |
| Embedded Playwright Runtime | `_tmp_build_out/.playwright/package/lib/inProcessFactory.js`, `_tmp_build_out/.playwright/package/lib/inprocess.js`, `_tmp_build_out/.playwright/package/lib/outofprocess.js`, `_tmp_build_out/.playwright/package/lib/browserServerImpl.js`, `_tmp_build_out/.playwright/package/lib/androidServerImpl.js`, `_tmp_build_out/.playwright/package/lib/utilsBundle.js`, `_tmp_build_out/.playwright/package/lib/zipBundle.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/driver.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/program.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/programWithTestStub.js`, `.deploy-check/elicom-api/.playwright/package/lib/client/accessibility.js`, `.deploy-check/elicom-api/.playwright/package/lib/client/android.js` | Server-side Playwright stdio driver, in-process and forked clients, browser and Android ADB launchers, CLI capture tools (`screenshot`, `pdf`, `codegen`), accessibility snapshot client, and archive utilities. |
| Containers, Ops & Snapshots | `aspnet-core/src/Elicom.Web.Host/Dockerfile`, `_tmp_build_out/Dockerfile`, `.deploy-check/elicom-api/Dockerfile`, `artifacts/publish/api/Dockerfile`, `angular/Dockerfile`, `aspnet-core/docker/ng/docker-compose.yml`, `backend-publish-profile.xml`, `ops/windows-vps/README.md`, `config.json`, `cors_settings.json`, `conn_string.json`, `conn_string_utf8.json` | Docker build definitions, Compose stack, publish profile, Windows VPS ops guide, and runtime config JSON snapshots. |

## 4. Entry Points and Execution Flow

The system exposes six distinct runtime entry points across backend hosting, four browser SPAs, and Playwright automation:

1. **ASP.NET Core Web Host (`aspnet-core/src/Elicom.Web.Host/Elicom.Web.Host.csproj`, `_tmp_build_out/Dockerfile`)**:
   - Container starts via `dotnet` executing the published `Elicom.Web.Host` assembly with `ASPNETCORE_HTTP_PORTS=80`.
   - Bootstraps the ABP module chain (`Web.Host` -> `Web.Core` -> `Application` -> `EntityFrameworkCore` & `Core`), binds SQL Server (`ElicomDb`), enables CORS (`cors_settings.json`), serves Swagger (`Primeship/swagger.json`), and accepts JWT-authenticated REST and SignalR connections.
   - Schema updates and tenant seed data run out-of-band via `aspnet-core/src/Elicom.Migrator/Elicom.Migrator.csproj`.

2. **Classic Elicom Admin UI (`angular/src/main.ts`, symbol `bootstrap`)**:
   - Checks `environment.production` and calls `enableProdMode()` when true.
   - Invokes `bootstrap()`, executing `bootstrapApplication(RootComponent, providers)` with:
     - Module imports: `BrowserModule`, `SharedModule.forRoot()`, `ModalModule.forRoot()`, `BsDropdownModule.forRoot()`, `CollapseModule.forRoot()`, `TabsModule.forRoot()`, `ServiceProxyModule`, `RootRoutingModule`.
     - Runtime features: `provideExperimentalZonelessChangeDetection()`, `provideClientHydration()`, `provideAnimations()`, `provideHttpClient(withInterceptorsFromDi())`, and `providePrimeNG({ theme: { preset: Lara } })`.
     - DI tokens: `AbpHttpInterceptor` and `UnauthorizedInterceptor` on `HTTP_INTERCEPTORS` (`multi: true`); `AppInitializer.init()` on `APP_INITIALIZER` (`multi: true`); `API_BASE_URL` bound to `AppConsts.remoteServiceBaseUrl`; `LOCALE_ID` bound to `getCurrentLanguage`.

3. **Primeship ERP SPA (`Primeship/src/main.ts`)**:
   - Calls `bootstrapApplication(AppComponent, appConfig)` and logs unhandled bootstrap failures via `console.error`.
   - Renders role-gated Admin (Dashboard, Products, Categories, Orders, Customers, Sellers, Finance, Reports, Users and Roles, Settings) and Seller (Dashboard, My Products, Orders, Earnings, Profile) modules.

4. **Elicom Storefront SPA (`elicom-frontend/src/main.ts`)**:
   - Logs boot marker `'?? APP BOOTING'`, invokes `bootstrapApplication(App, appConfig)`, and in `.then()` locates DOM element `#app-loader` and calls `loader.remove()` before handing control to routed storefront views.

5. **Easy Finora SPA (`easy-finora-frontend/src/main.ts`)**:
   - Calls `bootstrapApplication(App, appConfig)` with `.catch((err) => console.error(err))`.

6. **Playwright Driver & Automation Clients**:
   - **Stdio Driver (`runDriver` in `.deploy-check/elicom-api/.playwright/package/lib/cli/driver.js`)**: Creates `DispatcherConnection`, binds `RootDispatcher` -> `PlaywrightDispatcher` per `sdkLanguage`, attaches `PipeTransport(process.stdout, process.stdin)`, and dispatches parsed JSON RPC frames.
   - **Out-of-Process Client (`start` & `PlaywrightClient` in `_tmp_build_out/.playwright/package/lib/outofprocess.js`)**: Forks driver CLI with `['run-driver']` (`detached: true`, `stdio: 'pipe'`), forwards child `stderr`, connects `Connection` via `PipeTransport`, and returns `{ playwright, stop }`.
   - **In-Process Factory (`createInProcessPlaywright` in `_tmp_build_out/.playwright/package/lib/inProcessFactory.js`)**: Wires local `Connection` (`useRawBuffers()`) synchronously to `DispatcherConnection(true)` and `RootDispatcher`, reading `PW_LANG_NAME` (default `'javascript'`).

## 5. Core Data Models, Schemas, and State

### Relational SQL Server Schema (`ElicomDb` and `ElicomDb_Testing`)

Fourteen persistent relational tables and their foreign-key topology are directly verified from `CREATE_PRIME_SHIP_ADMIN.sql`, `PRIME_SHIP_ADMIN_FIX.sql`, `aspnet-core/DeleteUser.sql`, `aspnet-core/Updated User Delete SQLQuery3.sql`, and `aspnet-core/UpdatedUserDelete.sql`:

| Domain | Table | Verified Columns & Key Relationships |
| :--- | :--- | :--- |
| ABP Identity | `AbpUsers` | `Id` (`BIGINT` PK), `TenantId` (`INT`), `UserName`, `Name`, `Surname`, `EmailAddress` (`NVARCHAR(256)`), `IsEmailConfirmed` (`BIT`), `Password` (ASP.NET Identity PBKDF2 hash), `IsActive` (`BIT`), `CreationTime`, `PhoneNumber`, `Country`. |
| ABP Identity | `AbpRoles` | `Id` (`INT` PK), `TenantId` (`INT`), `Name` (e.g., `'Admin'`). |
| ABP Identity | `AbpUserRoles` | `TenantId` (`INT`), `UserId` (`BIGINT` FK -> `AbpUsers.Id`), `RoleId` (`INT` FK -> `AbpRoles.Id`), `CreationTime`, `CreatorUserId` (nullable). |
| Storefront | `Stores` | `Id` (PK), `OwnerId` (FK -> `AbpUsers.Id`), `SupportEmail` (`NVARCHAR(256)`). |
| Storefront | `StoreProducts` | `Id` (PK), `StoreId` (FK -> `Stores.Id`). |
| Storefront | `CartItems` | `UserId` (FK -> `AbpUsers.Id`), `StoreProductId` (FK -> `StoreProducts.Id`). |
| Orders | `Orders` | `Id` (PK), `UserId` (FK -> `AbpUsers.Id`). |
| Orders | `OrderItems` | `OrderId` (FK -> `Orders.Id`), `StoreProductId` (FK -> `StoreProducts.Id`). |
| Orders | `SupplierOrders` | `OrderId` (FK -> `Orders.Id`, child fulfillment order). |
| Finance | `Wallets` | `Id` (PK), `UserId` (FK -> `AbpUsers.Id`). |
| Finance | `WalletTransactions` | `WalletId` (FK -> `Wallets.Id`). |
| Finance | `SmartStoreWallets` | `Id` (PK), `UserId` (FK -> `AbpUsers.Id`). |
| Finance | `SmartStoreWalletTransactions` | `WalletId` (FK -> `SmartStoreWallets.Id`). |
| Support | `SupportTickets` | `UserId` (FK -> `AbpUsers.Id`). |

```sql
-- Core relational invariants reconstructed from SQL scripts
CREATE TABLE dbo.AbpUsers (
  Id BIGINT IDENTITY PRIMARY KEY, TenantId INT NULL, UserName NVARCHAR(256) NOT NULL,
  Name NVARCHAR(64) NOT NULL, Surname NVARCHAR(64) NOT NULL, EmailAddress NVARCHAR(256) NOT NULL,
  IsEmailConfirmed BIT NOT NULL, Password NVARCHAR(128) NOT NULL, IsActive BIT NOT NULL,
  CreationTime DATETIME2 NOT NULL, PhoneNumber NVARCHAR(32) NULL, Country NVARCHAR(64) NULL
);
CREATE TABLE dbo.AbpRoles (Id INT IDENTITY PRIMARY KEY, TenantId INT NULL, Name NVARCHAR(32) NOT NULL);
CREATE TABLE dbo.AbpUserRoles (
  TenantId INT NULL, UserId BIGINT NOT NULL REFERENCES dbo.AbpUsers(Id),
  RoleId INT NOT NULL REFERENCES dbo.AbpRoles(Id), CreationTime DATETIME2 NOT NULL, CreatorUserId BIGINT NULL
);
CREATE TABLE dbo.Stores (Id BIGINT PRIMARY KEY, OwnerId BIGINT REFERENCES dbo.AbpUsers(Id), SupportEmail NVARCHAR(256));
CREATE TABLE dbo.StoreProducts (Id BIGINT PRIMARY KEY, StoreId BIGINT NOT NULL REFERENCES dbo.Stores(Id));
CREATE TABLE dbo.Orders (Id BIGINT PRIMARY KEY, UserId BIGINT NOT NULL REFERENCES dbo.AbpUsers(Id));
CREATE TABLE dbo.OrderItems (OrderId BIGINT REFERENCES dbo.Orders(Id), StoreProductId BIGINT REFERENCES dbo.StoreProducts(Id));
CREATE TABLE dbo.SupplierOrders (OrderId BIGINT NOT NULL REFERENCES dbo.Orders(Id));
CREATE TABLE dbo.Wallets (Id BIGINT PRIMARY KEY, UserId BIGINT NOT NULL REFERENCES dbo.AbpUsers(Id));
CREATE TABLE dbo.WalletTransactions (WalletId BIGINT NOT NULL REFERENCES dbo.Wallets(Id));
CREATE TABLE dbo.SmartStoreWallets (Id BIGINT PRIMARY KEY, UserId BIGINT NOT NULL REFERENCES dbo.AbpUsers(Id));
CREATE TABLE dbo.SmartStoreWalletTransactions (WalletId BIGINT NOT NULL REFERENCES dbo.SmartStoreWallets(Id));
```

### State Invariants & Runtime Models

- **Tenant Scoping**: Prime Ship operates under `TenantId = 2`; usernames follow tenant prefixes (e.g., `PS_admin@primeshipuk.com`) while lookup uses `(TenantId, EmailAddress)` or trimmed lowercase `EmailAddress`.
- **Store Ownership Matching**: Store cleanup matches rows by `Stores.OwnerId = @UserId OR Stores.SupportEmail = @Email`, ensuring orphaned support-email-linked stores are removed atomically with their owning user.
- **API Payload Domains**: Captured JSON fixtures define domain read and write contracts across authentication (`auth_payload.json`, `auth_response.json`, `auth_result.json`), store and product feeds (`across_stores.json`, `all_products_utf8.json`, `camera_products.json`), and Easy Finora wallet views (`balance_response.json`, `cards_response.json`, `history_response.json`).
- **UI Busy Registry (`angular/src/assets/freeze-ui/freeze-ui.js`)**: In-memory `freezedItems` array holding normalized element selectors to track active busy overlays across overlapping async requests.
- **Playwright Accessibility Tree (`.deploy-check/elicom-api/.playwright/package/lib/client/accessibility.js`)**: Normalized `AXNode` object replacing wire fields `valueNumber` and `valueString` with unified `value`, coercing `'checked'` and `'unchecked'` to booleans, coercing `'pressed'` and `'released'` to booleans, and recursively transforming `children`.
- **Primeship Design Tokens (`Primeship/README.md`)**: Responsive layout breakpoints at Desktop (`>= 1200px`), Tablet (`768px` to `1199px`), and Mobile (`< 768px`); glassmorphism gradients (`#667eea` to `#764ba2`, `#f093fb` to `#f5576c`, `#4facfe` to `#00f2fe`), `backdrop-filter: blur(20px)`, translucent surfaces `rgba(255, 255, 255, 0.1)`, borders `rgba(255, 255, 255, 0.2)`, and 3D hover transform `translateY(-5px) rotateX(5deg)`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP Services, Portals, and Real-Time Channels

| Interface | Example Endpoint & Protocol | Transport & Auth Contract | Defining Source |
| :--- | :--- | :--- | :--- |
| Elicom Web Host API | `http://localhost:80/` (HTTP REST + Swagger OpenAPI) | JSON wrapped in ABP response envelope; bearer JWT via `AbpHttpInterceptor` and `UnauthorizedInterceptor`; OpenAPI schema in `Primeship/swagger.json` and `_tmp_swagger.json`. | `_tmp_build_out/Dockerfile`, `angular/src/main.ts`, `Primeship/swagger.json` |
| SignalR Real-Time Hub | `ws://localhost:80/` (SignalR client `^8.0.7`) | Persistent real-time notifications and push updates bridged to `angular` admin client. | `angular/package.json` |
| Primeship ERP Dev & Auth | `http://localhost:4201/` and `http://localhost:4300/auth/login` | Dev proxy forwarding API calls to backend host; role-partitioned Admin and Seller routes. | `Primeship/package.json`, `CREATE_PRIME_SHIP_ADMIN.sql` |
| Classic Elicom Admin UI | `http://0.0.0.0:4200/` (dev) and `http://localhost:80/` (Nginx container) | Zoneless Angular SPA resolving `API_BASE_URL` dynamically from `AppConsts.remoteServiceBaseUrl` during `APP_INITIALIZER`. | `angular/package.json`, `angular/Dockerfile`, `angular/src/main.ts` |

### Browser Global & Client Helper APIs

| Symbol | Exact Signature | Behavior & Contract | Source Path |
| :--- | :--- | :--- | :--- |
| `sanitizeMarkup` | `function sanitizeMarkup(input)` | Parses HTML string via detached `<template>`, removes blocked tags and unsafe attributes, returns sanitized markup. | `Primeship/src/assets/security/dom-guard.js` (and 3 sibling frontends) |
| `isDevToolsOpen` | `function isDevToolsOpen()` | Returns `boolean` true when outer-to-inner viewport delta exceeds `250` px in width or height. | `Primeship/src/assets/security/inspect-guard.js`, `easy-finora-frontend/src/assets/security/inspect-guard.js` |
| `requestUnlock` | `function requestUnlock()` | Prompts for security unlock code, checks strict equality with `unlockCode`, alerts on mismatch, returns `boolean`. | `Primeship/src/assets/security/inspect-guard.js`, `elicom-frontend/src/assets/security/inspect-guard.js` |
| `abp.ui.setBusy` & `abp.ui.clearBusy` | `(elm, text, delay)` and `(elm, delay)` | Delegates ABP busy indicators to `FreezeUI` (defaulting empty text to `' '`) and `UnFreezeUI`. | `angular/src/assets/abp-web-resources/abp.freeze-ui.js` |
| `showMessage` & `showNotification` | `(type, message, title, isHtml, options)` and `(type, message, title, options)` | Renders localized SweetAlert2 modal dialogs and light-themed `Toast.fire` notifications. | `angular/src/assets/abp-web-resources/abp.sweet-alert.js` |

### Playwright Driver CLI, Launcher, and RPC Interfaces

| Interface & Symbol | Signature | Protocol, Inputs, and Outputs | Source Path |
| :--- | :--- | :--- | :--- |
| Stdio Driver | `runDriver()` | Reads JSON RPC requests on `process.stdin`, writes responses on `process.stdout` via `PipeTransport`; bridges .NET and JS bindings. | `.deploy-check/elicom-api/.playwright/package/lib/cli/driver.js` |
| CLI Capture & Inspection | `open(options, url, language)`, `codegen(options, url)`, `screenshot(options, captureOptions, url, path)`, `pdf(options, captureOptions, url, path)`, `printApiJson()` | Launches browser context (`launchContext`), waits (`waitForPage`), writes image or PDF artifact to `path`, validates CLI flags (`validateOptions`), exits via `logErrorAndExit(e)`. | `.deploy-check/elicom-api/.playwright/package/lib/cli/program.js` |
| Browser Server Launcher | `BrowserServerLauncherImpl.launchServer(options = {})` | Launches persistent remote browser server with `isServer: true` and optional verbose `toProtocolLogger(logger)` (`SEND ► ` and `◀ RECV `). | `_tmp_build_out/.playwright/package/lib/browserServerImpl.js` |
| Android Server & Client | `AndroidServerLauncherImpl.launchServer(options = {})`, `Android.devices(options)`, `Android.connect(wsEndpoint, options)` | Connects via ADB (`adbHost`, `adbPort`, `omitDriverInstall`, optional `deviceSerialNumber`) or remote WebSocket (`wsEndpoint`), tracks WebViews (`_onWebViewAdded`, `_onWebViewRemoved`). | `_tmp_build_out/.playwright/package/lib/androidServerImpl.js`, `.deploy-check/elicom-api/.playwright/package/lib/client/android.js` |
| Accessibility Snapshot | `Accessibility.snapshot(options = {})` | Sends `accessibilitySnapshot` RPC for optional root `_elementChannel`, returns `axNodeFromProtocol` normalized tree. | `.deploy-check/elicom-api/.playwright/package/lib/client/accessibility.js` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Client-Side DOM Sanitization (`sanitizeMarkup`)
Replicated verbatim in `Primeship/src/assets/security/dom-guard.js`, `angular/src/assets/security/dom-guard.js`, `easy-finora-frontend/src/assets/security/dom-guard.js`, and `elicom-frontend/src/assets/security/dom-guard.js`:
1. If `typeof input !== 'string'` or `!input`, return `input` unchanged.
2. Instantiate an inert `document.createElement('template')` and assign `template.innerHTML = input` so scripts do not execute during parsing.
3. For each blocked tag in `['script', 'iframe', 'object', 'embed', 'link', 'meta']`, query and remove all matching nodes inside `template.content`.
4. Iterate every remaining element via `template.content.querySelectorAll('*')`, inspect `Array.from(el.attributes)`, lowercase each attribute name, and strip dangerous inline handlers (`on*`) and unsafe URI schemes before returning sanitized HTML.

### 2. DevTools Inspection Guard (`inspect-guard.js`)
Full overlay implementation in `Primeship/src/assets/security/inspect-guard.js` and `easy-finora-frontend/src/assets/security/inspect-guard.js` (lightweight variant in `elicom-frontend/src/assets/security/inspect-guard.js` provides only `isUnlocked` and `requestUnlock`):
- **Detection heuristic (`isDevToolsOpen`)**: Computes `heightDiff = Math.abs((window.outerHeight || 0) - (window.innerHeight || 0))` and `widthDiff = Math.abs((window.outerWidth || 0) - (window.innerWidth || 0))`; returns `heightDiff > 250 || widthDiff > 250`.
- **Blocking overlay (`ensureOverlay`, `showOverlay`, `hideOverlay`)**: Lazily creates a modal `<div id=overlayId role="dialog" aria-modal="true">` pinned at `position:fixed; inset:0; z-index:2147483647; background:rgba(17,24,39,0.92); backdrop-filter:blur(10px); align-items:center`. Toggles visibility between `'flex'` (`showOverlay`) and `'none'` (`hideOverlay`).
- **Unlock challenge (`requestUnlock`)**: Calls `window.prompt("You can't open this for security reason. Ask for code.")`. Returns `true` only on strict equality `entered === unlockCode`; otherwise invokes `alert("Incorrect code. Access denied.")` and returns `false`.

### 3. Transactional Cascading User Purge (`DeleteUser.sql` and `Updated User Delete SQLQuery3.sql`)
Purging a user from SQL Server must respect both buyer-side and seller-side foreign-key chains inside a single ACID transaction:

```sql
-- Canonical unified purge algorithm combining Updated User Delete SQLQuery3.sql & DeleteUser.sql
SELECT TOP 1 @UserId = Id FROM dbo.AbpUsers
WHERE LTRIM(RTRIM(LOWER(EmailAddress))) = LOWER(LTRIM(RTRIM(@Email)));
IF @UserId IS NULL RETURN;
BEGIN TRY
  BEGIN TRANSACTION;
    DELETE FROM dbo.SupplierOrders WHERE OrderId IN (SELECT Id FROM dbo.Orders WHERE UserId = @UserId);
    DELETE FROM dbo.OrderItems WHERE OrderId IN (SELECT Id FROM dbo.Orders WHERE UserId = @UserId)
      OR StoreProductId IN (SELECT SP.Id FROM dbo.StoreProducts SP
        JOIN dbo.Stores S ON SP.StoreId = S.Id WHERE S.OwnerId = @UserId OR S.SupportEmail = @Email);
    DELETE FROM dbo.CartItems WHERE UserId = @UserId
      OR StoreProductId IN (SELECT SP.Id FROM dbo.StoreProducts SP
        JOIN dbo.Stores S ON SP.StoreId = S.Id WHERE S.OwnerId = @UserId OR S.SupportEmail = @Email);
    DELETE FROM dbo.Orders WHERE UserId = @UserId;
    DELETE FROM dbo.StoreProducts WHERE StoreId IN (SELECT Id FROM dbo.Stores WHERE OwnerId = @UserId OR SupportEmail = @Email);
    DELETE FROM dbo.Stores WHERE OwnerId = @UserId OR SupportEmail = @Email;
    DELETE FROM dbo.SmartStoreWalletTransactions WHERE WalletId IN (SELECT Id FROM dbo.SmartStoreWallets WHERE UserId = @UserId);
    DELETE FROM dbo.SmartStoreWallets WHERE UserId = @UserId;
    DELETE FROM dbo.WalletTransactions WHERE WalletId IN (SELECT Id FROM dbo.Wallets WHERE UserId = @UserId);
    DELETE FROM dbo.Wallets WHERE UserId = @UserId;
    DELETE FROM dbo.SupportTickets WHERE UserId = @UserId;
    DELETE FROM dbo.AbpUserRoles WHERE UserId = @UserId;
    DELETE FROM dbo.AbpUsers WHERE Id = @UserId;
  COMMIT TRANSACTION;
END TRY BEGIN CATCH ROLLBACK TRANSACTION; THROW; END CATCH;
```

### 4. Idempotent Tenant Admin Provisioning & Role Repair
- `CREATE_PRIME_SHIP_ADMIN.sql` resolves `@AdminRoleId` from `AbpRoles` for `TenantId = 2` and `Name = 'Admin'`. If `admin@primeshipuk.com` exists in `AbpUsers` for Tenant 2, it resets `Password`, `IsEmailConfirmed = 1`, and `IsActive = 1`; otherwise it inserts the user (`PS_admin@primeshipuk.com`) and captures `SCOPE_IDENTITY()`. Finally, it inserts `(TenantId, UserId, RoleId, CreationTime)` into `AbpUserRoles` if absent.
- `PRIME_SHIP_ADMIN_FIX.sql` targets an existing Tenant 2 user (`noshahi@primeshipuk.com`), deletes all existing `AbpUserRoles` records for `@UserId`, and inserts solely the Tenant 2 `Admin` role assignment, then runs a 3-table verification join (`AbpUsers`, `AbpUserRoles`, `AbpRoles`).

### 5. FreezeUI Selector State & SweetAlert2 Adapter
- `angular/src/assets/freeze-ui/freeze-ui.js`: `normalizeFreezeDelay(delay)` returns `delay ? delay : 250` ms. `addFreezedItem(selector)` pushes `getSelector(selector)` into `freezedItems`; `shouldFreezeItem(selector)` checks `indexOf >= 0`; `removeFreezedItem(selector)` splices matching entries. `abp.freeze-ui.js` registers `abp.ui.setBusy` and `abp.ui.clearBusy` only when both `FreezeUI` and `UnFreezeUI` exist globally.
- `angular/src/assets/abp-web-resources/abp.sweet-alert.js`: `showMessage` promotes `message` to `title` if `title` is falsy, sets `options.icon = type`, defaults `confirmButtonText` via `abp.localization.abpWeb('Ok')`, and maps body text to `options.html` (when `isHtml`) or `options.text`. `showNotification` prepends an optional light icon `<i>` and wraps title and message in `<span class="text-light">` before invoking `Toast.fire(options)`.

### 6. Playwright URL Resolution, Accessibility Normalization, and Driver Lifecycle
- **Page navigation (`openPage` in `.deploy-check/elicom-api/.playwright/package/lib/cli/program.js`)**: Creates a page; if `url` exists on local disk (`fs.existsSync`), rewrites to absolute `file:` URI; else if `url` lacks `http`, `file:`, `about:`, or `data:` prefix, prepends `http:`; navigates via `page.goto(url)`, ignoring target-closed errors when `PWTEST_CLI_AUTO_EXIT_WHEN` is set.
- **Accessibility normalization (`axNodeFromProtocol`)**:

```javascript
function axNodeFromProtocol(axNode) {
  const result = {
    ...axNode,
    value: axNode.valueNumber !== undefined ? axNode.valueNumber : axNode.valueString,
    checked: axNode.checked === 'checked' ? true : axNode.checked === 'unchecked' ? false : axNode.checked,
    pressed: axNode.pressed === 'pressed' ? true : axNode.pressed === 'released' ? false : axNode.pressed,
    children: axNode.children ? axNode.children.map(axNodeFromProtocol) : undefined
  };
  delete result.valueNumber;
  delete result.valueString;
  return result;
}
```

- **Duration formatting (`ms` in `_tmp_build_out/.playwright/package/lib/utilsBundle.js`)**: Returns `'-'` for non-finite values, `'0ms'` for zero, integer `ms` under 1,000, and 1-decimal `s`, `m`, `h`, or `d` at standard unit thresholds (60 s, 60 m, 24 h). `parseStackTraceLine(line)` strips Node internal frames (`internal`, `node:`) unless `PWDEBUGIMPL` is set.
- **Process lifecycle (`PlaywrightClient` in `_tmp_build_out/.playwright/package/lib/outofprocess.js`)**: Forks driver detached, calls `unref()`, binds `PipeTransport` to child `stdin` and `stdout`, and in `stop()` destroys `stdin`, `stdout`, and `stderr` before awaiting `_closePromise`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration & Environment Variables

| Key or Artifact | Default or Value | Scope & Purpose | Grounded Source |
| :--- | :--- | :--- | :--- |
| `ASPNETCORE_HTTP_PORTS` | `80` | HTTP listener port inside the published .NET 8 API container. | `_tmp_build_out/Dockerfile` |
| `PW_LANG_NAME` | `'javascript'` | SDK language identifier passed to `createPlaywright` in in-process mode. | `_tmp_build_out/.playwright/package/lib/inProcessFactory.js` |
| `PWDEBUGIMPL` | Unset (falsy) | When truthy, retains Node internal frames in `parseStackTraceLine`. | `_tmp_build_out/.playwright/package/lib/utilsBundle.js` |
| `PWTEST_CLI_AUTO_EXIT_WHEN` | Unset | Suppresses target-closed navigation errors during `openPage` auto-exit. | `.deploy-check/elicom-api/.playwright/package/lib/cli/program.js` |
| Backend Runtime JSONs | `config.json`, `cors_settings.json`, `conn_string.json`, `conn_string_utf8.json` | Application settings, allowed CORS origins, and SQL Server connection strings. | `config.json`, `cors_settings.json`, `conn_string.json` |
| TypeScript Strictness | `ES2022`, `moduleResolution: bundler`, `strict: true`, `strictTemplates: true`, `noImplicitOverride: true`, `noPropertyAccessFromIndexSignature: true`, `noImplicitReturns: true`, `noFallthroughCasesInSwitch: true` | Enforces strict Angular template and compiler checks in Primeship. | `Primeship/tsconfig.json` |

### Error Handling, Security Hygiene, and Edge Cases

- **Secret externalization (critical reimplementation rule)**: The source repository contains committed credential, connection-string, and auth-capture snapshots (`all_creds.json`, `all_creds_utf8.json`, `auth.json`, `auth_payload.json`, `auth_response.json`, `auth_result.json`, `.tmp/auth-one.json`, `.tmp/auth-17ab131aa8334a6a86f4a872214073b2.json`, `.tmp/auth-32cbac97e30f4e6aaad2c21673c530db.json`, `.tmp/auth-4344ca5e78df45dfa10decae05977528.json`, `.tmp/auth-8c779ba95bc5499f8266b5a954b6148c.json`, `conn_string.json`) plus a hardcoded PBKDF2 hash in `CREATE_PRIME_SHIP_ADMIN.sql`. A clean reimplementation must inject all secrets via environment variables or a secret manager and parameterize admin seeding.
- **SQL deletion skew**: `aspnet-core/DeleteUser.sql` and `aspnet-core/UpdatedUserDelete.sql` use exact email equality and omit buyer-side `Orders` and `SupplierOrders`, whereas `aspnet-core/Updated User Delete SQLQuery3.sql` trims and lowercases emails and deletes buyer `Orders` and `SupplierOrders` but omits seller-side `OrderItems` and `CartItems` joins. Reimplementations must merge both predicates as shown in Section 7 so dual buyer-and-seller accounts never fail foreign-key constraints.
- **Client-side guard limitations**: `inspect-guard.js` compares viewport deltas (`> 250` px) and checks an in-bundle `unlockCode`; treat it strictly as a UI deterrent, never as an authorization boundary. All RBAC must be enforced server-side in `Elicom.Application` and `Elicom.Web.Core` with `UnauthorizedInterceptor` handling 401 responses on the client.
- **Playwright launcher edge cases**: `AndroidServerLauncherImpl.launchServer` throws `'No devices found'` when ADB returns zero devices and throws when `deviceSerialNumber` matches no device. `BrowserServerLauncherImpl.launchServer` keeps `SocksProxy` disabled behind a constant `false` guard until IPv6 support is enabled. `printPlaywrightTestError` inspects installed Playwright packages and warns Yarn users to install the Playwright Test runner.
- **Missing UI globals**: `abp.freeze-ui.js` exits early without throwing if `FreezeUI` or `UnFreezeUI` is unavailable.

### Deployment Topologies

- **Backend API Container**: Multi-stage Docker build (`_tmp_build_out/Dockerfile`, mirrored in `aspnet-core/src/Elicom.Web.Host/Dockerfile`, `.deploy-check/elicom-api/Dockerfile`, and `artifacts/publish/api/Dockerfile`) restores and publishes `Elicom.Web.Host.csproj` in `Release` mode using .NET 8.0 SDK, then copies published artifacts into the .NET 8.0 ASP.NET runtime image exposing port `80`.
- **Angular Nginx Container (`angular/Dockerfile`)**: Stage 1 (`node:20`) swaps the container app configuration into the production configuration, runs `yarn install`, and runs `yarn run ng build --configuration production`. Stage 2 copies compiled output into an `nginx` image with a custom default server configuration.
- **Orchestration & Windows Hosting**: Multi-container deployment via `aspnet-core/docker/ng/docker-compose.yml`; IIS and Windows VPS deployments configured via `backend-publish-profile.xml` and `ops/windows-vps/README.md`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Backend restore, build, migrate, run, and test (from aspnet-core solution directory)
dotnet restore Elicom.sln && dotnet build Elicom.sln -c Release
dotnet run --project src/Elicom.Migrator
dotnet run --project src/Elicom.Web.Host
dotnet test Elicom.sln

# 2. Primeship ERP SPA (from Primeship workspace; serves http://localhost:4201/)
npm install && npm start
npm run build && npm test

# 3. Classic Elicom Admin UI (from angular workspace; serves http://0.0.0.0:4200/)
yarn install && yarn start
yarn build && yarn test && yarn lint
```

### Ordered Reimplementation Steps

1. **Provision SQL Server Schema**: Create `ElicomDb` (and `ElicomDb_Testing`) with ABP identity tables (`AbpUsers`, `AbpRoles`, `AbpUserRoles`) and commerce tables (`Stores`, `StoreProducts`, `CartItems`, `Orders`, `OrderItems`, `SupplierOrders`, `Wallets`, `WalletTransactions`, `SmartStoreWallets`, `SmartStoreWalletTransactions`, `SupportTickets`) enforcing foreign keys and multi-tenant indexes.
2. **Build Layered .NET 8 ABP Backend**: Scaffold `Elicom.Core`, `Elicom.EntityFrameworkCore`, `Elicom.Application`, `Elicom.Web.Core`, `Elicom.Web.Host`, and `Elicom.Migrator` (`aspnet-core/Elicom.sln`). Implement JWT auth, CORS (`cors_settings.json`), SignalR hubs, and OpenAPI routes matching `Primeship/swagger.json`.
3. **Replace Raw SQL Operations with Idempotent Admin Services**: Implement Tenant 2 admin seeding inside `Elicom.Migrator` and expose the unified transactional user-deletion algorithm (Section 7) as an authorized admin service instead of ad-hoc T-SQL scripts.
4. **Extract Shared Frontend Security Library**: Consolidate `sanitizeMarkup` (`dom-guard.js`) and configurable `inspect-guard.js` into a shared library consumed by all four Angular apps.
5. **Reimplement the Four Angular Portals**:
   - `Primeship` (Angular 21, PrimeNG 21, Chart.js, Three.js, 3D glassmorphism CSS, Vitest + jsdom, port 4201).
   - `angular` (Angular 19, zoneless change detection, hydration, `AbpHttpInterceptor`, `UnauthorizedInterceptor`, `AppInitializer`, PrimeNG Lara theme, `FreezeUI` and SweetAlert2 ABP bridges, SignalR, Karma + Jasmine, port 4200).
   - `elicom-frontend` (standalone Angular storefront removing `#app-loader` after bootstrap) and `easy-finora-frontend` (standalone Angular wallet and card UI).
6. **Integrate Playwright as a Standard Dependency**: Where headless browser rendering, PDF, screenshot, or ADB automation is needed, install Playwright through NuGet or npm instead of vendoring driver files inside build artifacts.
7. **Verify & Package**: Run `dotnet test`, `npm test` (Vitest), and `yarn test` (Karma); build multi-stage Docker images for the API host and Nginx SPAs and verify end-to-end orchestration with `aspnet-core/docker/ng/docker-compose.yml`.

### Grounded Source Provenance

- **Root, Docs & Configs**: `README.md`, `Primeship/README.md`, `angular/README.md`, `elicom-frontend/README.md`, `ops/windows-vps/README.md`, `config.json`, `cors_settings.json`, `conn_string.json`, `conn_string_utf8.json`, `backend-publish-profile.xml`, `Primeship/swagger.json`, `_tmp_swagger.json`.
- **Manifests, Solutions & Dockerfiles**: `aspnet-core/Elicom.sln`, `aspnet-core/src/Elicom.Core/Elicom.Core.csproj`, `aspnet-core/src/Elicom.EntityFrameworkCore/Elicom.EntityFrameworkCore.csproj`, `aspnet-core/src/Elicom.Application/Elicom.Application.csproj`, `aspnet-core/src/Elicom.Web.Core/Elicom.Web.Core.csproj`, `aspnet-core/src/Elicom.Web.Host/Elicom.Web.Host.csproj`, `aspnet-core/src/Elicom.Web.Host/Dockerfile`, `aspnet-core/src/Elicom.Migrator/Elicom.Migrator.csproj`, `aspnet-core/test/Elicom.Tests/Elicom.Tests.csproj`, `aspnet-core/test/Elicom.Web.Tests/Elicom.Web.Tests.csproj`, `aspnet-core/docker/ng/docker-compose.yml`, `_tmp_build_out/Dockerfile`, `.deploy-check/elicom-api/Dockerfile`, `artifacts/publish/api/Dockerfile`, `Primeship/package.json`, `Primeship/tsconfig.json`, `Primeship/angular.json`, `angular/package.json`, `angular/tsconfig.json`, `angular/src/tsconfig.json`, `angular/e2e/tsconfig.json`, `angular/Dockerfile`, `angular/Elicom.AngularUI.csproj`, `angular/Elicom.AngularUI.sln`, `elicom-frontend/package.json`, `elicom-frontend/tsconfig.json`, `easy-finora-frontend/package.json`, `easy-finora-frontend/tsconfig.json`, `_tmp_build_out/.playwright/package/package.json`, `.deploy-check/elicom-api/.playwright/package/package.json`, `artifacts/publish/api/.playwright/package/package.json`.
- **SQL & Captured Fixtures**: `CREATE_PRIME_SHIP_ADMIN.sql`, `PRIME_SHIP_ADMIN_FIX.sql`, `aspnet-core/DeleteUser.sql`, `aspnet-core/Updated User Delete SQLQuery3.sql`, `aspnet-core/UpdatedUserDelete.sql`, `aspnet-core/db_fix.sql`, `api_dump.json`, `auth.json`, `auth_payload.json`, `auth_response.json`, `auth_result.json`, `all_creds.json`, `all_creds_utf8.json`, `balance_response.json`, `cards_response.json`, `history_response.json`, `across_stores.json`, `all_products_utf8.json`, `camera_products.json`, `camera_products_utf8.json`, `_tmp_products.json`, `_tmp_resp.json`, `.tmp/auth-one.json`, `.tmp/auth-17ab131aa8334a6a86f4a872214073b2.json`, `.tmp/auth-32cbac97e30f4e6aaad2c21673c530db.json`, `.tmp/auth-4344ca5e78df45dfa10decae05977528.json`, `.tmp/auth-8c779ba95bc5499f8266b5a954b6148c.json`.
- **Entry Points & Core Modules**: `Primeship/src/main.ts`, `angular/src/main.ts`, `easy-finora-frontend/src/main.ts`, `elicom-frontend/src/main.ts`, `Primeship/src/assets/security/dom-guard.js`, `Primeship/src/assets/security/inspect-guard.js`, `angular/src/assets/security/dom-guard.js`, `angular/src/assets/abp-web-resources/abp.freeze-ui.js`, `angular/src/assets/abp-web-resources/abp.sweet-alert.js`, `angular/src/assets/freeze-ui/freeze-ui.js`, `easy-finora-frontend/src/assets/security/dom-guard.js`, `easy-finora-frontend/src/assets/security/inspect-guard.js`, `elicom-frontend/src/assets/security/dom-guard.js`, `elicom-frontend/src/assets/security/inspect-guard.js`, `_tmp_build_out/.playwright/package/lib/androidServerImpl.js`, `_tmp_build_out/.playwright/package/lib/browserServerImpl.js`, `_tmp_build_out/.playwright/package/lib/inProcessFactory.js`, `_tmp_build_out/.playwright/package/lib/inprocess.js`, `_tmp_build_out/.playwright/package/lib/outofprocess.js`, `_tmp_build_out/.playwright/package/lib/utilsBundle.js`, `_tmp_build_out/.playwright/package/lib/zipBundle.js`, `.deploy-check/elicom-api/.playwright/package/lib/androidServerImpl.js`, `.deploy-check/elicom-api/.playwright/package/lib/browserServerImpl.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/driver.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/program.js`, `.deploy-check/elicom-api/.playwright/package/lib/cli/programWithTestStub.js`, `.deploy-check/elicom-api/.playwright/package/lib/client/accessibility.js`, `.deploy-check/elicom-api/.playwright/package/lib/client/android.js`.
- **Inspected Symbols**: `bootstrap`, `sanitizeMarkup`, `isUnlocked`, `requestUnlock`, `ensureOverlay`, `showOverlay`, `hideOverlay`, `isDevToolsOpen`, `getSelector`, `normalizeFreezeDelay`, `shouldFreezeItem`, `addFreezedItem`, `removeFreezedItem`, `showMessage`, `showNotification`, `createInProcessPlaywright`, `start`, `PlaywrightClient`, `PlaywrightClient.constructor`, `PlaywrightClient.stop`, `BrowserServerLauncherImpl`, `BrowserServerLauncherImpl.constructor`, `BrowserServerLauncherImpl.launchServer`, `toProtocolLogger`, `AndroidServerLauncherImpl`, `AndroidServerLauncherImpl.launchServer`, `parseStackTraceLine`, `ms`, `printApiJson`, `runDriver`, `runServer`, `launchBrowserServer`, `suggestedBrowsersToInstall`, `checkBrowsersToInstall`, `launchContext`, `openPage`, `open`, `codegen`, `waitForPage`, `screenshot`, `pdf`, `lookupBrowserType`, `validateOptions`, `logErrorAndExit`, `codegenId`, `printPlaywrightTestError`, `addExternalPlaywrightTestCommands`, `axNodeFromProtocol`, `Accessibility`, `Accessibility.snapshot`, `Android`, `Android.from`, `Android.setDefaultTimeout`, `Android.devices`, `Android.launchServer`, `Android.connect`, `AndroidDevice`, `AndroidDevice.from`, `AndroidDevice._onWebViewAdded`, `AndroidDevice._onWebViewRemoved`, `AndroidDevice.setDefaultTimeout`.