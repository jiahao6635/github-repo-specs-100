# ShanePark/dutypark — Reimplementation Specification

- **Rank**: 23
- **Repository**: `ShanePark/dutypark`
- **URL**: https://github.com/ShanePark/dutypark
- **Commit / Snapshot**: `f9a5809c9557c2f9491ca3a0d8b901f7018eefda` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

Dutypark is a lightweight multi-platform social calendar designed to combine shift rosters (duties) with personal and team schedules, social sharing controls, personal task boards, D-Day counters, search, and push notifications. Users organize color-coded shifts and schedules in a monthly calendar, assign per-schedule visibility (`public`, `friends`, `family`, or `private`), tag collaborators, view shared team rosters, batch-import Excel duty schedules, and delegate account management through manager impersonation.

The system spans three runtime clients backed by one relational API server: a Kotlin and Spring Boot backend with MySQL and Flyway migrations, a Vue 3 TypeScript Progressive Web App (PWA) supporting Korean (`ko`) and English (`en`), and a native SwiftUI iPhone application with offline cached Calendar and task viewing.

**Explicit Scope Boundaries and Non-Goals**:
- The web PWA service worker handles push notification display, click routing, locale caching, and app badge counts; it does not implement app-shell or fetch-response offline caching (offline calendar and task persistence is native iOS functionality).
- The web SPA never persists access tokens in `localStorage`; it authenticates via HttpOnly access and refresh cookies, while retaining Bearer-token support on the backend for non-SPA clients.
- Managed (impersonated) iOS sessions are strictly excluded from offline session snapshots to prevent stale or cross-account data exposure.

## 2. Tech Stack, Runtime, and Dependencies

The monorepo combines a JVM 25 server, a Node 24 web build, an Xcode 26 iOS app, and macOS Swift asset scripts (`README.md`, `build.gradle.kts`, `frontend/README.md`, `Dockerfile`, `docker-compose.yml`).

| Layer | Runtime or Tooling | Core Dependencies and Exact Observed Versions |
| :--- | :--- | :--- |
| Backend Server | Java 25 (`eclipse-temurin:25-jre-alpine`), Kotlin `2.4.20`, Gradle (`gradlew`), Spring Boot `4.1.1` | `spring-boot-starter-webmvc`, `spring-boot-starter-security`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, `spring-boot-starter-webclient`, `spring-boot-starter-actuator`, `jackson-module-kotlin`, `kotlin-reflect` |
| Persistence | MySQL `8.0`, Flyway | `spring-boot-starter-flyway`, `flyway-mysql`, `com.mysql:mysql-connector-j:26.7.0`, `com.github.gavlyukovskiy:p6spy-spring-boot-starter:2.0.1` |
| Auth, Push, and AI | Spring AI BOM `2.0.1`, BouncyCastle | `io.jsonwebtoken:jjwt-api:0.13.0` (`jjwt-impl`, `jjwt-jackson`), `nl.martijndwars:web-push:5.1.2`, `org.bouncycastle:bcprov-jdk18on:1.85.2`, `org.apache.httpcomponents:httpcore:4.4.16`, `httpclient:4.5.13`, `spring-ai-starter-model-openai` |
| Media, Parsing, Alerts | JVM Utilities | `org.apache.poi:poi-ooxml:5.5.1`, `net.coobird:thumbnailator:0.4.21`, `com.twelvemonkeys.imageio:imageio-jpeg:3.15.0`, `imageio-webp:3.15.0`, `com.github.f4b6a3:ulid-creator:5.2.4`, `nl.basjes.parse.useragent:yauaa:8.2.0`, `net.gpedro.integrations.slack:slack-webhook:1.4.0` |
| Testing and Docs | JUnit Platform, Spring REST Docs `4.0.1`, Asciidoctor `4.0.5` (AsciidoctorJ `3.0.1`) | `spring-boot-starter-test`, `spring-boot-starter-data-jpa-test`, `spring-boot-starter-webmvc-test`, `org.mockito.kotlin:mockito-kotlin:6.3.0`, `com.h2database:h2:2.5.250`, `spring-restdocs-mockmvc`, `spring-restdocs-asciidoctor`, `micrometer-registry-prometheus` |
| Web Frontend | Node.js 24.x LTS, Vite, TypeScript | Vue 3 (`<script setup lang="ts">`), Vite Vue plugin, Pinia, Vue Router, Vue I18n (`ko`, `en`), Tailwind CSS 4 (`--dp-*` tokens), Axios, Vitest, Lucide Vue, SweetAlert2, Uppy, SortableJS, Pickr |
| iOS and Scripts | Xcode 26+, Swift, SwiftUI | SwiftUI, Combine, Foundation, Security (Keychain), AppKit, CoreGraphics, CoreText, ImageIO |
| Infrastructure | Docker Compose, Nginx `alpine`, Prometheus | External Caddy edge TLS proxy, Let's Encrypt certificates, `mysql:8.0`, Prometheus monitoring container |

## 3. Architecture, Directory Layout, and Module Structure

The repository separates backend build and schema definitions, frontend SPA configuration, native iOS client layers, container deployment manifests, and operational scripts across distinct modules.

| Architectural Area | Grounded Repository Files | Responsibility |
| :--- | :--- | :--- |
| Backend Build and Container | `build.gradle.kts`, `settings.gradle.kts`, `gradlew`, `gradlew.bat`, `Dockerfile` | Configures Kotlin `allOpen` for JPA (`Entity`, `MappedSuperclass`, `Embeddable`), Spring Boot executable archive (disabling plain `jar`), REST Docs Asciidoctor HTML generation, git properties (`4.0.1`), and non-root Alpine JRE 25 image (`dutypark` UID `1000`). |
| Database Schema Migrations | `src/main/resources/db/migration/v1/V1__init.sql`, `src/main/resources/db/migration/v2/V2.0.0__add_index.sql` through `src/main/resources/db/migration/v2/V2.0.30__team_schedule.sql` | Versioned Flyway SQL defining initial tables (`member`, `department`, `duty`, `duty_type`, `schedule`, `d_day_event`, `holiday`, `refresh_token`), indexes, friendships, family tiers, Kanban task storage, AI schedule time-parsing columns, manager impersonation, and team roles and schedules. |
| Web SPA Configuration and Bootstrap | `frontend/package.json`, `frontend/index.html`, `frontend/src/main.ts`, `frontend/vite.config.ts`, `frontend/vitest.config.ts`, `frontend/tsconfig.json`, `frontend/tsconfig.app.json`, `frontend/tsconfig.node.json`, `frontend/README.md`, `frontend/.dockerignore` | Mounts Vue 3, Pinia, Vue I18n, and Vue Router; initializes theme and locale stores; proxies API, admin API, logout, and REST Docs paths during development; builds the PWA and Web Push service worker bundle. |
| iOS App Entry and Navigation Shell | `ios/Dutypark/App/DutyparkApp.swift`, `ios/Dutypark/App/RootTabView.swift`, `ios/README.md` | App launch policy (`DutyparkLaunchPolicy`), tab-based navigation (`RootTabView`), offline feature gating, foreground lifecycle orchestration, connectivity recovery, notification dropdown gesture and read policies, and Universal Link routing. |
| iOS Authentication and Offline Storage | `ios/Dutypark/Core/Auth/AuthService.swift`, `ios/Dutypark/Core/Auth/SessionStore.swift`, `ios/Dutypark/Core/Auth/OfflineSessionStore.swift`, `ios/Dutypark/Core/Auth/AccountDeletionReceiptStore.swift` | Network authentication and impersonation client, observable session state machine with race-safe generation counters, file-backed offline member snapshot actor, and Keychain-protected account deletion receipt persistence. |
| App Store Asset Pipeline and Demo Seeding | `scripts/extract_app_store_captures.swift`, `scripts/extract-app-store-captures.sh`, `scripts/test-extract-app-store-captures.sh`, `scripts/compose_app_store_screenshots.swift`, `scripts/compose-app-store-screenshots.sh`, `scripts/test-compose-app-store-screenshots.sh`, `scripts/test_compose_app_store_screenshots.swift`, `scripts/seed-local-demo-accounts.sh`, `scripts/seed-local-demo-content.sh` | Extracts and validates localized `xcresulttool` simulator screenshots, composites framed App Store PNGs from JSON manifests using CoreGraphics and CoreText, tests both pipelines, and seeds deterministic local demo accounts and content. |
| Deployment, Config, and Docs | `docker-compose.yml`, `docker-compose.local.yml`, `dutypark_dev_db/docker-compose.yml`, `data/nginx.conf`, `data/nginx.local.conf`, `data/my.cnf`, `.env.sample`, `.gitignore`, `.dockerignore`, `data/.gitignore`, `dutypark_dev_db/.gitignore`, `AGENTS.md`, `README.md`, `README.ko.md`, `LICENSE`, `docs/logging.md`, `docs/design/content-filter.md`, `docs/performance/2026-09-12.md`, `docs/demo/README.md`, `docs/app-store/README.md`, `docs/app-store/APP_STORE_CONNECT_SUBMISSION_DRAFT.md` | Multi-container production and local Compose topologies, Nginx reverse proxy templates, MySQL tuning, environment variable reference, operational logging and performance analysis, content-filter design, and App Store submission documentation. |

## 4. Entry Points and Execution Flow

1. **Backend JVM Service**: Packaged as a Spring Boot fat JAR via `build.gradle.kts` and started in `Dockerfile` via `java -jar` on port `8080`. On startup, Spring Boot initializes JPA against MySQL (`DB_URL`), applies pending Flyway migrations from `V1__init.sql` through `V2.0.30__team_schedule.sql`, exposes Actuator health (`GET http://localhost:8080/actuator/health`) and Prometheus metrics, and serves cookie-authenticated and Bearer-authenticated REST APIs plus static REST Docs.
2. **Web SPA (`frontend/src/main.ts`)**:
   - Instantiates the Vue application (`createApp(App)`) and Pinia (`createPinia()`).
   - Registers plugins in order: `pinia`, `i18n`, and `router`.
   - Synchronously bootstraps `useThemeStore(pinia).initializeTheme()` and `useLocaleStore(pinia).initializeLocale()` before `app.mount('#app')` attaches to `frontend/index.html`.
   - Runtime API calls flow through a shared Axios client configured with `withCredentials: true` (proxied in dev from `http://localhost:5173` to `http://localhost:8080`, and in production routed via Nginx using `data/nginx.conf` or `data/nginx.local.conf`).
3. **iOS Application (`ios/Dutypark/App/DutyparkApp.swift` and `ios/Dutypark/App/RootTabView.swift`)**:
   - `@main struct DutyparkApp: App` evaluates `DutyparkLaunchPolicy.initialSessionState(arguments:)` and `DutyparkLaunchPolicy.initialImpersonationExpiration(arguments:now:)`. Under `#if DEBUG` with launch argument `-ui-testing-impersonating`, it seeds an authenticated impersonated `LoginMember` (`id: 2`, `email: "managed@duty.park"`, `name: "Managed"`, `isImpersonating: true`, `originalMemberId: 1`) expiring in `600` seconds.
   - Standard launches execute `SessionStore.restore()` which delegates to `AuthService.restore()`, falls back to `OfflineSessionStore.load(at:)` when unreachable, and drives `RootTabView`.
   - `RootTabView` sequences authenticated startup via `RootAuthenticatedStartupAction.perform`, foreground and background transitions via `RootSceneLifecycleAction.perform`, network restoration via `RootConnectivityRecoveryAction.perform`, and incoming push or Universal Link targets via `RootPendingPushAction.perform` and `RootPendingDestinationAction.perform`.
4. **Asset Tooling CLIs**:
   - `scripts/extract_app_store_captures.swift` (invoked by `scripts/extract-app-store-captures.sh`) executes `parseArguments()` -> `readManifest(at:)` -> `normalizedAttachmentName(_:locale:)` -> `findExportedFile(named:in:)` -> `validateImage(at:)` -> `replaceAtomically(source:destination:)`.
   - `scripts/compose_app_store_screenshots.swift` (invoked by `scripts/compose-app-store-screenshots.sh`) executes `loadManifest(_:)` -> `compose(manifest:manifestURL:)`, registering fonts, validating geometry, and rendering each `ScreenshotSpec` to disk.

## 5. Core Data Models, Schemas, and State

### Relational Database Schema (MySQL 8.0 via Flyway)

The schema starts with eight base tables in `src/main/resources/db/migration/v1/V1__init.sql`, gains secondary indexes in `src/main/resources/db/migration/v2/V2.0.0__add_index.sql`, and evolves across V2 migrations through `src/main/resources/db/migration/v2/V2.0.30__team_schedule.sql`:

```sql
-- Core schema consolidated from V1__init.sql + V2.0.10..V2.0.15 migrations
CREATE TABLE member (
  id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255) DEFAULT NULL,
  password VARCHAR(255) DEFAULT NULL, department_id BIGINT DEFAULT NULL,
  email VARCHAR(255) DEFAULT NULL,
  INDEX idx_member_department_id (department_id), INDEX idx_member_email (email),
  INDEX idx_member_name (name) -- unique constraint dropped in V2.0.11
);
CREATE TABLE department ( -- evolved into Team via V2.0.27 and V2.0.29
  id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255) UNIQUE,
  default_duty_color VARCHAR(255), default_duty_name VARCHAR(255) NOT NULL DEFAULT 'OFF',
  description VARCHAR(255), manager_id BIGINT, created_date DATETIME(6), last_modified_date DATETIME(6)
);
CREATE TABLE duty_type (
  id BIGINT AUTO_INCREMENT PRIMARY KEY, color VARCHAR(255), name VARCHAR(255),
  position INT NOT NULL, department_id BIGINT
);
CREATE TABLE schedule (
  id CHAR(36) PRIMARY KEY, content VARCHAR(50) NOT NULL, description TEXT,
  start_date_time DATETIME(6) NOT NULL, end_date_time DATETIME(6) NOT NULL,
  position INT NOT NULL, member_id BIGINT NOT NULL
);
CREATE TABLE todo ( -- V2.0.13 + V2.0.14
  id CHAR(36) PRIMARY KEY, member_id BIGINT NOT NULL, title VARCHAR(50) NOT NULL,
  content TEXT NOT NULL, position INT NOT NULL, created_date DATETIME NOT NULL, modified_date DATETIME NOT NULL
);
```

Additional persisted tables and V2 schema invariants:
- **`duty`**: Initially stored `duty_year`, `duty_month`, `duty_day`, `memo`, `duty_type_id`, and `member_id` (each indexed in `V2.0.0__add_index.sql`). Subsequent migrations convert date storage (`V2.0.16__duty_date_migration.sql`), add Excel batch templates (`V2.0.17__duty_batch_template.sql`), remove `memo` (`V2.0.18__remove_memo_column_from_duty.sql`), and enforce cascade deletion when a parent `duty_type` is deleted (`V2.0.28__duty_should_deleted_when_duty_type_deleted.sql`).
- **`d_day_event`**: `id BIGINT`, `date DATE`, `is_private BIT(1)`, `position BIGINT`, `title VARCHAR(255)`, `member_id BIGINT`, indexed on `date`, `is_private`, `position`, and `member_id`.
- **`holiday`**: `id CHAR(36)`, `date_name VARCHAR(50)`, `is_holiday BIT(1)`, `local_date DATE` (`idx_holiday_local_date`), populated via external holiday API data.
- **`refresh_token`**: Tracks per-session `refresh_token`, `valid_until`, `member_id`, `remote_addr`, `user_agent` (parsed via YAUAA), `last_used`, and audit timestamps (`V2.0.1__modified_date_name_change.sql`, `V2.0.22__base_time_entities.sql`).
- **Social, AI Parsing, and Team Extensions**: `V2.0.2__friends.sql`, `V2.0.19__family_feature.sql`, `V2.0.20__family_request_enum.sql`, and `V2.0.21__friend_pin_order.sql` model friends, family relationship tiers, request states, and pinned friend order. `V2.0.23__parsing_time_status.sql`, `V2.0.24__schedule_content_without_time.sql`, and `V2.0.25__skip_parse_old_schedules.sql` track AI-extracted time parsing state and time-stripped schedule text while bypassing historical rows. `V2.0.26__manager.sql`, `V2.0.27__department_is_team.sql`, `V2.0.29__team_admin_and_team_manager.sql`, and `V2.0.30__team_schedule.sql` add managed accounts, team semantics, team admin and manager roles, and shared team schedules.
- **Identifier Strategy**: `BIGINT` auto-increment keys for accounts, teams, duties, D-Days, and tokens; `CHAR(36)` identifiers (UUID or ULID via `ulid-creator`) for `schedule`, `holiday`, and task items (`V2.0.13__todo_list.sql`).

### Client Authentication, Offline, and Asset Models (Swift)

```swift
// Core iOS session and receipt state contracts (AuthService.swift, SessionStore.swift, OfflineSessionStore.swift)
nonisolated struct LoginRequest: Encodable, Sendable { /* email, password, rememberMe */ }
nonisolated struct LoginMember: Codable, Equatable, Sendable {
    let id: Int64; let email: String?; let name: String; let teamId: Int64?
    let team: TeamDTO?; let isAdmin: Bool; let isImpersonating: Bool; let originalMemberId: Int64?
}
nonisolated struct TokenResponse: Decodable, Sendable {}
enum SessionState: Equatable { /* unauthenticated, restoring, authenticated(LoginMember), failed */ }
nonisolated enum SessionAvailability: Equatable, Sendable { /* online, offline */ }
actor OfflineSessionStore: OfflineSessionStoring {
    nonisolated struct PersistedSnapshot: Codable, Sendable { /* member, savedAt */ }
}
// Asset compositor manifest schema (compose_app_store_screenshots.swift)
private struct Manifest: Decodable { /* version == 2, output: OutputSpec, fonts, screenshots: [ScreenshotSpec] */ }
private struct OutputSpec: Decodable { /* width, height, opaque: Bool */ }
private struct ScreenshotSpec: Decodable { /* frame, deviceFrame: DeviceFrameSpec, stickers: [StickerSpec], text */ }
```

**State Invariants**:
- `OfflineSessionStore.save(_:at:)` refuses to persist any `LoginMember` where `isImpersonating == true` or `originalMemberId != nil`, and actively calls `purge()` to delete any prior snapshot.
- `AccountDeletionReceiptStore` splits receipt state across `PersistedMetadata` and a Keychain secret managed by `KeychainAccountDeletionReceiptTokenStore` (validated by `AccountDeletionReceiptTokenPolicy.isValid(_:)` and stored with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`).
- `SessionStore` tracks `authenticationSessionGeneration: UInt64` and `AuthenticationTransitionContext` so async network callbacks from a superseded login session cannot overwrite active state.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Backend HTTP Protocols and External Integrations

- **Cookie and Bearer Auth**: Web SPA requests attach HttpOnly access and refresh cookies (`withCredentials: true`, TLS controlled by `COOKIE_SSL_ENABLED`). Non-SPA clients may send Bearer tokens.
- **Session Lifecycle Endpoints**: Driven by `AuthService` (`ios/Dutypark/Core/Auth/AuthService.swift`) and the Axios client (`frontend/README.md`):
  - Credential login (`AuthService.login(email:password:rememberMe:)`) and current member status (`AuthService.status()`).
  - Token refresh: `POST http://localhost:8080/api/auth/refresh` accepting an empty JSON body (`EmptyRequest`) and returning `TokenResponse` while issuing fresh cookies.
  - Manager impersonation (`AuthService.impersonate(memberId:)` returning `(LoginMember, expiresIn: Int)`) and restoration (`AuthService.restoreOriginalAccount()`).
  - Logout (`AuthService.logout()`, proxied via `http://localhost:8080/logout`).
- **OAuth and SSO Flows**: Kakao (`KAKAO_REST_API_KEY`, `KAKAO_APP_ID`, `VITE_KAKAO_APP_KEY`), Naver (`NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`, `VITE_NAVER_CLIENT_ID`), and Sign in with Apple (`APPLE_CLIENT_ID` `io.github.shanepark.dutypark`, `APPLE_WEB_CLIENT_ID` `io.github.shanepark.dutypark.web`, web callback `https://dutypark.o-r.kr/auth/apple/callback`). Authorization endpoints enforce per-client and global rate limits (`OAUTH_AUTHORIZE_MAX_ATTEMPTS`, `OAUTH_AUTHORIZE_GLOBAL_MAX_ATTEMPTS`, `OAUTH_AUTHORIZE_WINDOW_MINUTES`).
- **Reverse Proxy and Operational Endpoints**:
  - Dev Vite server (`http://localhost:5173`) proxies API (`http://localhost:8080/api`), admin API (`http://localhost:8080/admin/api`), logout (`http://localhost:8080/logout`), and Spring REST Docs HTML (`http://localhost:8080/docs`).
  - Health probe: `GET http://localhost:8080/actuator/health` (30s Docker interval, 3s timeout, 40s start period, 3 retries).
  - External integrations: Korean public holiday API (`DATA_GO_KR_SERVICE_KEY`), Gemini via Spring AI OpenAI-compatible client (`GEMINI_API_KEY`), Slack incoming webhooks (`SLACK_TOKEN`), Web Push via VAPID (`VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`), and Apple Push Notification service (`APNS_TEAM_ID`, `APNS_KEY_ID`, `APNS_PRIVATE_KEY`).

### Web SPA Route Table and iOS Universal Links

The Vue Router route table (`frontend/README.md`) and iOS Universal Link handling (`ios/Dutypark/App/RootTabView.swift`) expose the following canonical routes:

```text
Web SPA Route (Origin: https://dutypark.o-r.kr)    Auth Policy   Purpose
-------------------------------------------------------------------------------------------
https://dutypark.o-r.kr/                           Optional      Dashboard
https://dutypark.o-r.kr/auth/login                 Guest only    Email and OAuth login
https://dutypark.o-r.kr/auth/oauth-callback        Public        OAuth redirect handler
https://dutypark.o-r.kr/auth/sso-signup            Public        SSO onboarding signup
https://dutypark.o-r.kr/auth/sso-congrats          Required      Post-signup confirmation
https://dutypark.o-r.kr/duty/:id                   Optional      Member duty calendar
https://dutypark.o-r.kr/todo                       Required      Kanban task board
https://dutypark.o-r.kr/member                     Required      Profile and settings
https://dutypark.o-r.kr/friends                    Required      Friends and requests
https://dutypark.o-r.kr/team                       Required      Team roster calendar
https://dutypark.o-r.kr/team/manage/:teamId        Required      Team management console
https://dutypark.o-r.kr/notifications              Required      Notification center
https://dutypark.o-r.kr/admin                      Admin         Admin dashboard
https://dutypark.o-r.kr/admin/teams                Admin         Admin team directory
https://dutypark.o-r.kr/admin/dev                  Admin         Development playground
https://dutypark.o-r.kr/guide                      Public        Product guide and changelog
https://dutypark.o-r.kr/terms                      Public        Terms of service
https://dutypark.o-r.kr/privacy                    Public        Privacy policy
```

On iOS, `RootTabView` accepts Universal Links strictly matching scheme `https` and host `dutypark.o-r.kr`. URLs matching `https://dutypark.o-r.kr/duty/{memberId}` with `memberId > 0` open `memberCalendar`; other paths map through `RootMoreDeepLinkPolicy`; unmatched links invoke `showUnsupported` via `RootPendingDestinationAction.perform`.

### CLI Tools (App Store Screenshot Pipeline)

| Tool | Flags and Inputs | Behavior and Exit Contract |
| :--- | :--- | :--- |
| `scripts/extract_app_store_captures.swift` (via `scripts/extract-app-store-captures.sh`) | `--manifest <path>`, `--export-root <path>`, `--output-root <path>`, `--locale <locale>`, optional `--force` (`Arguments`, `parseArguments`) | Decodes `xcresulttool` attachment manifest, validates exact dimensions and opaque alpha, and atomically writes localized PNGs. Terminates non-zero via `fail(_: ExtractError)` on missing files, ambiguity, or invalid images. |
| `scripts/compose_app_store_screenshots.swift` (via `scripts/compose-app-store-screenshots.sh`) | Path to version-2 JSON `Manifest` (`loadManifest`) | Registers fonts, verifies canvas geometry and safe areas, composites opaque screenshots, and exits non-zero via `fail(_: ComposeError)` on schema or asset errors. |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Cookie Refresh Queuing, iOS Session Restoration, and Race-Safe Refresh

On the web SPA, concurrent HTTP 401 responses pause in a queue while a single refresh request executes against `POST http://localhost:8080/api/auth/refresh`, then replay on success or transition to unauthenticated on failure. On iOS, `AuthService.restore()`, `SessionStore.refreshCurrentMember(fallbackTeam:)`, and `OfflineSessionStore.save(_:at:)` enforce deterministic recovery and strict impersonation isolation:

```text
FUNCTION AuthService.restore():
  TRY member <- status(retryingAfterUnauthorized: false)
  IF member != nil THEN RETURN member
  CATCH APIError.isUnauthorized -> continue to refresh
  TRY POST http://localhost:8080/api/auth/refresh WITH EmptyRequest (no retry on 401)
  CATCH APIError.isUnauthorized -> RETURN nil
  RETURN TRY status(retryingAfterUnauthorized: false)

FUNCTION SessionStore.refreshCurrentMember(fallbackTeam):
  REQUIRE state == .authenticated(currentMember) AND availability == .online
  expectedID <- currentMember.id
  expectedGen <- authenticationSessionGeneration
  statusMember <- TRY authService.status()
  IF statusMember == nil THEN
    RETURN applyTeamFallback(fallbackTeam, expectedID, expectedGen)
  IF authenticationSessionGeneration != expectedGen OR currentMember.id != expectedID THEN
    RETURN false  -- drop stale response after account switch or logout

FUNCTION OfflineSessionStore.save(member, at date):
  IF member.isImpersonating OR member.originalMemberId != nil THEN
    AWAIT purge()  -- wipe prior regular snapshot so next launch cannot load stale user data
    RETURN
  Write PersistedSnapshot(member, date) atomically to defaultDirectory
```

### 2. iOS Lifecycle, Offline Request-Storm Prevention, and Connectivity Recovery

- **Scene Activation (`RootSceneLifecycleAction.perform`)**: Computes `foregroundOnline = isActive && isNetworkAvailable` and passes it to `setNotificationForeground(foregroundOnline)`. Keeping foreground notification polling disabled while offline prevents `NotificationStore.refreshIfStale()` from generating a request storm upon app resume. Only when both `isActive` and `isNetworkAvailable` hold does it invoke `refreshHome()`, `refreshConsent()`, `resumePush()`, and `consumePendingPush()`.
- **Offline Routing (`RootOfflineDefaultTabPolicy.selectedTab`, `RootTabView.moreDestinationView`)**: On first offline transition (`!hasApplied`), switches to an offline-capable default tab. Online-only destinations (`.notifications`, `.friends`) render `RootOnlineRequiredView` instead of firing failing network requests.
- **Connectivity Recovery (`RootConnectivityRecoveryAction.perform`)**: When `OfflineNetworkStatus` transitions back to reachable, checks `availability()`, calls `SessionStore.revalidate()`, runs `startOnlineWorkIfAllowed()`, and refreshes widget snapshots via `publishOfflineWidgetCacheIfAllowed()`.
- **Notification Dropdown Policies**: `RootNotificationDropdownReadPolicy` tracks `prepareForOpen()`, `finishLoading(didLoad:isPresented:hasUnread:)`, and `consumeClose() -> Bool` so unread items are marked read on close only after unread content actually loaded while presented. `RootNotificationDropdownSwipePolicy` computes drag offset (`followOffset`) and dismiss threshold (`shouldDismiss`), while `RootHomeRefreshPolicy.shouldRefreshAutomatically(at:)` throttles automatic refreshes.

### 3. Keychain Account Deletion Receipt Persistence

`AccountDeletionReceiptStore` guards deletion status tokens across device lock states:
1. `prepareReceiptToken(ownerMemberID:now:)` generates a cryptographic token via `generateReceiptToken()` validated by `AccountDeletionReceiptTokenPolicy.isValid(_:)`.
2. `KeychainAccountDeletionReceiptTokenStore.saveToken(_:)` calls `SecItemUpdate` with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`; if `errSecItemNotFound`, it inserts via `SecItemAdd`; any other status throws `AccountDeletionReceiptStoreError.secureStorageFailed`.
3. `AccountDeletionReceiptStore.load()` inspects `storedReceipt()`: on `.unavailable` (Keychain locked prior to first unlock), it returns `nil` while preserving `PersistedMetadata` for later recovery; on `.missing` (token absent while Keychain is accessible), it clears orphaned metadata because status queries cannot authenticate without the token.

### 4. Localization and Web Push Service Worker Coordination

The frontend locale store separates browser-detected language from explicit user preference (`ko` or `en`), renders native language names, and broadcasts active locale updates to the service worker so background Web Push payloads render in the user's selected language. Backend Web Push delivery (`web-push:5.1.2` with `httpclient:4.5.13`) explicitly forbids HTTP redirects per request to prevent SSRF or redirect credential leakage.

### 5. App Store Capture Extraction and Compositing Algorithms

```text
PIPELINE extract_app_store_captures (extract_app_store_captures.swift):
  1. readManifest(url): decode [AttachmentRecord]; fallback to JSONSerialization wrapper unwrap.
  2. normalizedAttachmentName(name, locale): require prefix "appstore-{locale}-"; match expectedScreens
     stems as bare name, "{stem}.png", or underscore-delimited Xcode UUID suffix.
  3. findExportedFile(name, root): standardize root; accept direct child only if path starts with
     rootPrefix (blocks traversal); else enumerate regularFileURLs matching lastPathComponent (require == 1).
  4. validateImage(url): verify single-frame CGImageSource, exact requiredWidth x requiredHeight,
     and opaque alphaInfo (.none, .noneSkipFirst, .noneSkipLast).
  5. replaceAtomically(source, destination).

PIPELINE compose_app_store_screenshots (compose_app_store_screenshots.swift):
  1. Assert manifest.version == 2, output == requiredWidth x requiredHeight, output.opaque == true,
     and !manifest.screenshots.isEmpty.
  2. Parse #RRGGBB and #RRGGBBAA hex colors via color(_:alpha:); register fonts via
     CTFontManagerRegisterFontsForURL(.process), tolerating already-registered false if NSFont resolves.
  3. Validate all RectSpec via rectIsFinite and safe-area rectContains (validateFrame).
  4. Flip top-left layout rects to CoreGraphics bottom-left via drawingRect(_:canvasHeight:).
  5. Render aspect-fill media (scale = max(rect.w / img.w, rect.h / img.h), centered, clipped),
     bezel and shadow via drawDeviceFrame, stickers via drawImage, and CoreText copy via drawText.
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

Root deployment secrets and defaults are templated in `.env.sample` and wired into `docker-compose.yml`; browser-exposed Vite variables are documented in `frontend/README.md`.

| Category | Environment Variables and Observed Defaults |
| :--- | :--- |
| Core Runtime and DB | `TZ` (Seoul time), `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`, `DB_URL` (`jdbc:mysql://mysql:3306/dutypark`), `DB_USERNAME` (`dutypark`), `DB_PASSWORD`, `DOMAIN_NAME`, `NGINX_CONF_NAME` (`nginx.conf`), `COOKIE_SSL_ENABLED`, `ADMIN_EMAIL` |
| JWT and OAuth | `JWT_SECRET`, `KAKAO_REST_API_KEY`, `KAKAO_APP_ID`, `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`, `OAUTH_AUTHORIZE_MAX_ATTEMPTS` (`30`), `OAUTH_AUTHORIZE_GLOBAL_MAX_ATTEMPTS` (`1000`), `OAUTH_AUTHORIZE_WINDOW_MINUTES` (`15`) |
| Sign in with Apple | `APPLE_CLIENT_ID` (`io.github.shanepark.dutypark`), `APPLE_WEB_CLIENT_ID` (`io.github.shanepark.dutypark.web`), `APPLE_WEB_REDIRECT_URI` (`https://dutypark.o-r.kr/auth/apple/callback`), `APPLE_TEAM_ID` (`2V47G42CDS`), `APPLE_KEY_ID` (`4D85ZS4KM2`), `APPLE_PRIVATE_KEY`, `APPLE_CREDENTIAL_ENCRYPTION_KEY` |
| External APIs and Push | `DATA_GO_KR_SERVICE_KEY`, `GEMINI_API_KEY`, `SLACK_TOKEN`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `APNS_TEAM_ID`, `APNS_KEY_ID`, `APNS_PRIVATE_KEY` |
| Frontend Build (Vite) | `VITE_API_BASE_URL` (defaults to `window.location.origin`), `VITE_KAKAO_APP_KEY`, `VITE_NAVER_CLIENT_ID` |

### Error Handling and Boundary Cases

- **Auth and Storage Failures**: `SessionStore` surfaces typed UI alerts (`AccountDeletionAcceptedPresentation`, `ServerSessionWarningPresentation`, `AuthenticationTransitionFailurePresentation`) and supports `continueAsGuestAfterRestoreFailure()`. `AccountDeletionReceiptStoreError.secureStorageFailed` aborts invalid token writes without mutating existing Keychain secrets.
- **Database and Domain Edge Cases**: `member.email` is nullable (`V2.0.10__member_email_allow_null.sql`) and `member.name` is non-unique (`V2.0.11__member_name_not_unique_anymore.sql`) to support SSO and managed accounts; deleting a `duty_type` cascades to `duty` rows (`V2.0.28__duty_should_deleted_when_duty_type_deleted.sql`); AI schedule time parsing skips legacy schedules (`V2.0.25__skip_parse_old_schedules.sql`); `schedule.description` is normalized from `NULL` to `''` (`V2.0.15__schedule_description.sql`).
- **Asset CLI Failures**: Both Swift scripts fail fast via `fail(_:) -> Never` with structured `LocalizedError` enums (`ComposeError`, `ExtractError`), rejecting path traversal, ambiguous export filenames, transparent screenshots, invalid hex colors, and out-of-bounds rectangles.

### Deployment Topology

`docker-compose.yml` defines four services: `mysql` (`dutypark-db`, `mysql:8.0`, configured with `data/my.cnf` and `MYSQL_INITDB_SKIP_TZINFO: 1` on network `db`), `app` (`dutypark-app`, built from `Dockerfile`, joined to `app-network`, `db`, and `monitoring` with mounted log and storage volumes), `nginx` (`dutypark-nginx`, `nginx:alpine`, substituting `$DOMAIN_NAME` via `envsubst` from `data/nginx.conf`, joined to `edge` and `app-network` behind an external Caddy edge proxy with Let's Encrypt volumes), and `prometheus` scraping `app` on `monitoring`. `docker-compose.local.yml` overrides `nginx` to bind port `80` with `data/nginx.local.conf`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Start local MySQL 8.0 dev container (from dutypark_dev_db)
docker compose -f dutypark_dev_db/docker-compose.yml up -d

# 2. Run backend in dev profile, execute JUnit + REST Docs tests (failFast, 1g heap), and build
sh gradlew bootRun --args='--spring.profiles.active=dev'
sh gradlew test
sh gradlew build

# 3. Frontend web development, type-check, production build, Vitest suite, and release-note check
npm --prefix frontend install
npm --prefix frontend run dev
npm --prefix frontend run type-check && npm --prefix frontend run build && npm --prefix frontend run test
npm --prefix frontend run release-notes:check

# 4. Demo seeding and App Store asset pipeline tests
bash scripts/seed-local-demo-accounts.sh && bash scripts/seed-local-demo-content.sh
bash scripts/test-extract-app-store-captures.sh && bash scripts/test-compose-app-store-screenshots.sh
```

### Ordered Reimplementation Steps

1. **Database and Migrations**: Provision MySQL `8.0` (`data/my.cnf`) and implement the Flyway migration chain from `V1__init.sql` through `V2.0.30__team_schedule.sql` with exact indexes, nullable email, non-unique member names, cascade deletes, task table, and team extensions.
2. **Backend Core and Auth**: Implement the Kotlin Spring Boot `4.1.1` server on Java 25 with JWT cookie and Bearer authentication, `refresh_token` tracking with YAUAA user-agent parsing, OAuth rate limiting (Kakao, Naver, Apple), and manager impersonation with expiration.
3. **Domain Services and Integrations**: Build duty calendars, `duty_type` ordering, schedule visibility (`public`, `friends`, `family`, `private`), friend pinning, family request workflow, D-Days, Kanban task items, POI-OOXML Excel roster batch import, `data.go.kr` holiday sync, Spring AI time extraction, Slack alerts, APNs, and redirect-forbidden Web Push.
4. **Web SPA and PWA**: Reimplement the Vue 3, Pinia, Vue Router, Vue I18n (`ko`, `en`), and Tailwind CSS 4 SPA (`frontend/src/main.ts`), including queued 401 cookie refresh, all 18 routes, and the localized Web Push service worker.
5. **Native iOS Client**: Build `DutyparkApp` and `RootTabView` with `AuthService`, generation-guarded `SessionStore`, impersonation-safe `OfflineSessionStore`, Keychain `AccountDeletionReceiptStore`, offline tab gating, and `https://dutypark.o-r.kr` Universal Links.
6. **Packaging, Observability, and Tooling**: Add `Dockerfile`, `docker-compose.yml`, `docker-compose.local.yml`, `data/nginx.conf`, `data/nginx.local.conf`, Actuator + Prometheus metrics, Spring REST Docs Asciidoctor build hooks, and the Swift App Store capture and screenshot scripts.

### Grounded Source Provenance

- **Inspected Repository Files**: `.dockerignore`, `.env.sample`, `.gitignore`, `AGENTS.md`, `Dockerfile`, `LICENSE`, `README.ko.md`, `README.md`, `build.gradle.kts`, `data/.gitignore`, `data/my.cnf`, `data/nginx.conf`, `data/nginx.local.conf`, `docker-compose.local.yml`, `docker-compose.yml`, `docs/app-store/APP_STORE_CONNECT_SUBMISSION_DRAFT.md`, `docs/app-store/README.md`, `docs/demo/README.md`, `docs/design/content-filter.md`, `docs/logging.md`, `docs/performance/2026-09-12.md`, `dutypark_dev_db/.gitignore`, `dutypark_dev_db/docker-compose.yml`, `frontend/.dockerignore`, `frontend/README.md`, `frontend/index.html`, `frontend/package.json`, `frontend/src/main.ts`, `frontend/tsconfig.app.json`, `frontend/tsconfig.json`, `frontend/tsconfig.node.json`, `frontend/vite.config.ts`, `frontend/vitest.config.ts`, `gradlew`, `gradlew.bat`, `ios/Dutypark/App/DutyparkApp.swift`, `ios/Dutypark/App/RootTabView.swift`, `ios/Dutypark/Core/Auth/AccountDeletionReceiptStore.swift`, `ios/Dutypark/Core/Auth/AuthService.swift`, `ios/Dutypark/Core/Auth/OfflineSessionStore.swift`, `ios/Dutypark/Core/Auth/SessionStore.swift`, `ios/README.md`, `scripts/compose-app-store-screenshots.sh`, `scripts/compose_app_store_screenshots.swift`, `scripts/extract-app-store-captures.sh`, `scripts/extract_app_store_captures.swift`, `scripts/seed-local-demo-accounts.sh`, `scripts/seed-local-demo-content.sh`, `scripts/test-compose-app-store-screenshots.sh`, `scripts/test-extract-app-store-captures.sh`, `scripts/test_compose_app_store_screenshots.swift`, `settings.gradle.kts`, `src/main/resources/db/migration/v1/V1__init.sql`, `src/main/resources/db/migration/v2/V2.0.0__add_index.sql`, `src/main/resources/db/migration/v2/V2.0.1__modified_date_name_change.sql`, `src/main/resources/db/migration/v2/V2.0.2__friends.sql`, `src/main/resources/db/migration/v2/V2.0.10__member_email_allow_null.sql`, `src/main/resources/db/migration/v2/V2.0.11__member_name_not_unique_anymore.sql`, `src/main/resources/db/migration/v2/V2.0.12__department_default_duty.sql`, `src/main/resources/db/migration/v2/V2.0.13__todo_list.sql`, `src/main/resources/db/migration/v2/V2.0.14__todo_content_alter_to_text.sql`, `src/main/resources/db/migration/v2/V2.0.15__schedule_description.sql`, `src/main/resources/db/migration/v2/V2.0.16__duty_date_migration.sql`, `src/main/resources/db/migration/v2/V2.0.17__duty_batch_template.sql`, `src/main/resources/db/migration/v2/V2.0.18__remove_memo_column_from_duty.sql`, `src/main/resources/db/migration/v2/V2.0.19__family_feature.sql`, `src/main/resources/db/migration/v2/V2.0.20__family_request_enum.sql`, `src/main/resources/db/migration/v2/V2.0.21__friend_pin_order.sql`, `src/main/resources/db/migration/v2/V2.0.22__base_time_entities.sql`, `src/main/resources/db/migration/v2/V2.0.23__parsing_time_status.sql`, `src/main/resources/db/migration/v2/V2.0.24__schedule_content_without_time.sql`, `src/main/resources/db/migration/v2/V2.0.25__skip_parse_old_schedules.sql`, `src/main/resources/db/migration/v2/V2.0.26__manager.sql`, `src/main/resources/db/migration/v2/V2.0.27__department_is_team.sql`, `src/main/resources/db/migration/v2/V2.0.28__duty_should_deleted_when_duty_type_deleted.sql`, `src/main/resources/db/migration/v2/V2.0.29__team_admin_and_team_manager.sql`, `src/main/resources/db/migration/v2/V2.0.30__team_schedule.sql`.
- **Inspected Symbols**: `DutyparkApp`, `DutyparkLaunchPolicy`, `DutyparkLaunchPolicy.initialSessionState`, `DutyparkLaunchPolicy.initialImpersonationExpiration`, `RootTabView`, `RootAuthenticatedStartupAction`, `RootSceneLifecycleAction`, `RootConnectivityRecoveryAction`, `RootOfflineDefaultTabPolicy`, `RootPendingPushAction`, `RootPendingDestinationAction`, `RootNotificationDropdownReadPolicy`, `RootNotificationDropdownSwipePolicy`, `RootHomeRefreshPolicy`, `AuthService`, `LoginRequest`, `LoginMember`, `TokenResponse`, `EmptyRequest`, `SessionStore`, `SessionState`, `SessionAvailability`, `SessionStore.AuthenticationTransitionContext`, `AccountDeletionAcceptedPresentation`, `ServerSessionWarningPresentation`, `AuthenticationTransitionFailurePresentation`, `OfflineSessionStore`, `OfflineSessionStoring`, `SessionLocalDataPurging`, `NoopSessionLocalDataPurger`, `AccountDeletionReceiptStore`, `AccountDeletionReceiptTokenStoring`, `AccountDeletionReceiptStoreError`, `AccountDeletionReceiptTokenPolicy`, `KeychainAccountDeletionReceiptTokenStore`, `Manifest`, `OutputSpec`, `FontSpec`, `RectSpec`, `StickerSpec`, `DeviceFrameSpec`, `ScreenshotSpec`, `ComposeError`, `loadManifest`, `compose`, `color`, `registerFont`, `validateFrame`, `drawingRect`, `drawAspectFill`, `drawDeviceFrame`, `drawImage`, `drawText`, `Attachment`, `AttachmentRecord`, `ExtractError`, `Arguments`, `parseArguments`, `readManifest`, `normalizedAttachmentName`, `findExportedFile`, `regularFileURLs`, `validateImage`, `replaceAtomically`, `fail`.