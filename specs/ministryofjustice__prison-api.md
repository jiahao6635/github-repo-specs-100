# ministryofjustice/prison-api — Reimplementation Specification

- **Rank**: 48
- **Repository**: `ministryofjustice/prison-api`
- **URL**: https://github.com/ministryofjustice/prison-api
- **Commit / Snapshot**: `386454e0d74768e799803828aa21b2e3c07b4dc5` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`prison-api` is a Ministry of Justice (HMPPS) Spring Boot REST service that exposes operational prison data stored in the legacy NOMIS Oracle database to Digital Prison Services (DPS) web applications and downstream microservices.

**Core Capabilities:**
- **Resource Authorization**: Enforces caseload, booking, offender, agency, and staff-level access checks via Spring AOP (`AuthorisationAspect`) backed by OAuth2 JWT roles issued by HMPPS Auth.
- **NOMIS Database Session Brokering**: Opens per-transaction Oracle proxy user sessions, activates database roles, switches the active Oracle schema, sets `nomis_context` audit attributes, and supports XTAG database trigger suppression (`OracleConnectionAspect`, `NomisConfigurer`), with an HSQLDB Oracle-syntax emulation layer (`HsqlConnectionAspect`) for local runs and integration tests.
- **Prison Domain APIs**: Serves structured JSON DTOs and persistence workflows for agencies, caseloads, prisoner pay profiles, bookings, movements, sentence and recall types, court cases and events, offences, adjudications (OIC hearings and sanctions), health problems, Core Person Record attributes (aliases, addresses, physical attributes, distinguishing marks, communication needs, languages), and facial image uploads.

**Explicit Non-Goals:**
- Does not authenticate users interactively or mint OAuth2 JWTs (delegated to `hmpps-auth`).
- Does not replace NOMIS as the system of record; schema definitions and PLSQL `nomis_context` procedures remain owned by NOMIS in production, with Flyway repeatable migrations used solely to seed local HSQLDB instances.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans 2,046 files (683 Java, 611 Kotlin, 546 SQL, 2 Bash, 1 Dockerfile, 1 HTML), led by Kotlin (3.87 MB), Java (2.18 MB), and PLSQL (957 KB). It targets **JVM 25** (`jvmToolchain(25)`, `JvmTarget.JVM_25`, `.java-version`) with Kotlin `2.4.21` (`plugin.spring`, `plugin.jpa`, `plugin.lombok`, compiler flag `-Xcollection-literals`) and Gradle plugin `uk.gov.justice.hmpps.gradle-spring-boot` `11.1.2` (`build.gradle.kts`, `settings.gradle.kts`). Transitive modules `log4j`, `c3p0`, and `tomcat-jdbc` are explicitly excluded in favor of SLF4J and HikariCP.

| Category | Dependency Coordinates | Version | Role and Pinning Constraints |
| :--- | :--- | :--- | :--- |
| HMPPS Platform | `uk.gov.justice.service.hmpps:hmpps-kotlin-spring-boot-starter` | `3.1.0` | OAuth2 resource server, `HmppsAuthenticationHolder`, HMPPS defaults |
| Spring Boot Core | `spring-boot-starter-aspectj`, `validation`, `jdbc`, `cache`, `data-jpa`, `flyway`, `jackson2`, `configuration-processor` | Managed by HMPPS plugin | REST MVC, AspectJ AOP, Bean Validation, JPA, JDBC, caching, Flyway |
| Production DB | `com.oracle.database.jdbc:ojdbc11`, `hibernate-community-dialects`, `com.zaxxer:HikariCP` | `ojdbc11:21.20.0.0` | Oracle JDBC driver (pinned; version 23 fails compiling stored procedures) and HikariCP pool |
| Local & Test DB | `org.hsqldb:hsqldb`, `org.flywaydb:flyway-database-hsqldb` | `hsqldb:2.7.4` | Runtime-only HSQLDB Oracle-compatibility engine and Flyway dialect |
| SQL & Cache | `com.github.jsqlparser:jsqlparser`, `org.ehcache:ehcache` | `5.2`, `3.12.0` | SQL parsing (pinned at `5.2`; `5.3` fails parsing `Between ... AND ...`); Ehcache provider |
| OpenAPI Docs | `org.springdoc:springdoc-openapi-starter-webmvc-ui`, `org.webjars:swagger-ui` | `3.2.0`, `5.34.1` | OpenAPI 3 UI; `swagger-ui` pinned to `5.34.1` for dompurify CVE-2026-11680(2-4) |
| Utilities | `lombok`, `guava`, `commons-lang3`, `commons-io`, `commons-codec`, `commons-text` | `1.18.48`, `33.8.0-jre`, `3.22.0`, `2.22.0`, `1.23.0`, `1.15.0` | Java DTO boilerplate, string, stream, codec, and collection helpers |
| Test Suite | `hmpps-kotlin-spring-boot-starter-test`, `rest-assured`, `wiremock`, `json-unit-assertj`, `swagger-parser`, `opentelemetry-sdk-testing` | `3.1.0`, `6.3.0`, `3.13.2`, `6.4.1`, `2.1.49`, `1.65.0` | MockMvc, WebTestClient, RestAssured, schema validation, WireMock, OpenAPI linting |

## 3. Architecture, Directory Layout, and Module Structure

The service follows a layered Spring Boot monolith design. Documented coding standards in `README.MD` mandate thin Spring REST controllers delegating business rules to services, Spring Data JPA for persistence (avoiding single-implementation interfaces), `ControllerAdvice` for exception mapping, and `WebTestClient` integration tests. The Kotlin `allOpen` plugin in `build.gradle.kts` opens JPA entity classes annotated with `uk.gov.justice.hmpps.prison.repository.jpa.helper.EntityOpen` so Hibernate can generate lazy proxies.

Cross-cutting security and database session context concerns are isolated in two AspectJ layers: method-level resource access verification (`AuthorisationAspect`) and JDBC connection-checkout decoration (`OracleConnectionAspect` and `HsqlConnectionAspect`).

| Architectural Layer | Grounded File Paths | Responsibility |
| :--- | :--- | :--- |
| Build & Tooling | `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `gradlew`, `gradlew.bat`, `.java-version`, `.snyk` | Gradle JVM 25 build, pinned dependencies, unit and integration test suites, vulnerability rules |
| Authorization AOP | `src/main/java/uk/gov/justice/hmpps/prison/aop/AuthorisationAspect.kt` | Intercepts `@VerifyOffenderAccess`, `@VerifyBookingAccess`, `@VerifyAgencyAccess`, and `@VerifyStaffAccess` |
| Connection Proxy AOP | `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/OracleConnectionAspect.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/HsqlConnectionAspect.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/NomisConfigurer.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/ProxySessionClosingConnection.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/ResettableContextConnection.kt` | Oracle proxy sessions, role activation, schema switching, `nomis_context` audit state, XTAG suppression, pool-safe connection closing, and HSQLDB user verification |
| API DTO Models | `src/main/java/uk/gov/justice/hmpps/prison/api/model/AgencyDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CaseLoadDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/BookingMovement.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/BookingSentenceAndRecallTypes.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CourtEventDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonRecordAlias.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/DistinguishingMark.kt` (plus 13 sibling DTOs in Section 5) | OpenAPI-annotated request and response JSON contracts, Bean Validation constraints, and DTO-to-domain mappers |
| Flyway Seed Data | `src/main/resources/db/migration/data/R__1_1__ACCOUNT_CODES.sql` through `src/main/resources/db/migration/data/R__1_33__LEGAL_UPDATE_REASONS.sql` | 25 repeatable SQL seed scripts populating reference tables and baseline NOMIS records for HSQLDB |
| Test SQL Fixtures | `src/test/resources/sql/addingHealthProblems_init.sql`, `src/test/resources/sql/adjudicationHistorySort_init.sql`, `src/test/resources/sql/create_active_and_inactive_court_case.sql`, `src/test/resources/sql/create_active_and_inactive_offence.sql` (plus 18 paired setup and cleanup scripts) | Scenario-specific SQL setup and teardown fixtures for repository and integration tests |
| Container & Deploy | `Dockerfile`, `run.sh`, `docker-compose.yml`, `applicationinsights.json`, `applicationinsights.dev.json`, `helm_deploy/values-dev.yaml`, `helm_deploy/values-preprod.yaml`, `helm_deploy/values-prod.yaml`, `helm_deploy/README.md`, `hmpps-catalog-info.yaml` | Multi-stage layered JAR packaging, container launch, local `hmpps-auth` compose stack, Helm v3 Kubernetes deployments, and Application Insights telemetry |

## 4. Entry Points and Execution Flow

### Application Entry Points
1. **JVM Application Entry Point**: Spring Boot main class `uk.gov.justice.hmpps.prison.PrisonApiServer` (`README.MD`), executed locally via Gradle `bootRun` with active Spring profiles (such as `nomis-hsqldb` or `nomis`) or via the packaged layered JAR.
2. **Container Runtime Entry Point**: `Dockerfile` extracts Spring Boot layers (`dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application`) using `java -Djarmode=tools -jar app.jar extract --layers --destination extracted`, bundles `run.sh`, `applicationinsights.json`, `applicationinsights.dev.json`, and the Application Insights Java agent, and executes `run.sh`.
3. **Local Composition Entry Point**: `docker-compose.yml` starts `hmpps-auth` on host port `9090` (container port `8080`, profile `dev`) alongside `prison-api` on port `8080` with `SPRING_PROFILES_ACTIVE=nomis-hsqldb`.

### End-to-End Request Execution Flow

```text
HTTP Client (Authorization: Bearer JWT)
  -> Spring Security OAuth2 Resource Server (JWKS validation -> HmppsAuthenticationHolder + SLF4J MDC)
  -> Spring MVC REST Controller (Bean Validation on request DTOs)
  -> AuthorisationAspect @Before Advice (overrideRoles check OR Booking, Agency, Offender, Staff check)
  -> Transactional Service Layer -> HikariCP DataSource.getConnection()
  -> AbstractConnectionAspect subclass:
       [profile: connection-proxy] OracleConnectionAspect.configureNomisConnection()
       [profile: nomis-hsqldb]     HsqlConnectionAspect.configureNomisConnection()
  -> JPA or JDBC Repository Query on NOMIS Oracle (primary or replica) or HSQLDB
  -> Connection.close() -> ProxySessionClosingConnection or ResettableContextConnection teardown
  -> Controller serializes NON_NULL JSON DTO response (or ControllerAdvice maps error status)
```

During request handling, SLF4J `MDC` carries request metadata consumed by the connection proxy aspects: `MdcUtility.PROXY_USER` (`PROXY_USER`), `USER_ID_HEADER`, `IP_ADDRESS`, `REQUEST_URI`, and XTAG suppression state.

## 5. Core Data Models, Schemas, and State

### API Data Transfer Objects

All inspected response DTOs reside under `src/main/java/uk/gov/justice/hmpps/prison/api/model` (listed individually in Section 9), annotate fields with OpenAPI `@Schema`, and suppress null serialization via `@JsonInclude(JsonInclude.Include.NON_NULL)`.

| Domain Group | Model Symbol | Key Fields, Constraints, and Helpers |
| :--- | :--- | :--- |
| Agencies & Caseloads | `AgencyDto`, `CaseLoadDto`, `AgencyPrisonerPayProfile`, `BlockAccessType` | `AgencyDto(agencyId, description, longDescription, agencyType, active = true, courtType, deactivationDate)` with `toAgency()`; `CaseLoadDto(caseLoadId, description, type, caseloadFunction, currentlyActive = false)` with `toCaseLoad()`; `AgencyPrisonerPayProfile` (`BigDecimal`, `LocalDate`); `enum class BlockAccessType { YES, NO, COND }` |
| Bookings & Movements | `BookingMovement`, `BookingSentenceAndRecallTypes` | `BookingMovement(sequence: Int?, ...)` with `LocalDateTime` timestamps and agency identifiers; `BookingSentenceAndRecallTypes(bookingId: Long, ...)` |
| Court Events | `CourtEventDetails`, `CourtEventDto`, `CourtEventOutcome` | `CourtEventDetails(eventId: Long, startTime: LocalDateTime, courtLocation: String, courtEventType: String, comments: String? = null, caseReference: String? = null)`; `CourtEventDto` (offender, agencies, `eventDate`, `startTime`, `endTime`, `eventClass`, `eventType`, `eventSubType`, `eventStatus`, `judgeName`) with `toCourtEvent()`; `CourtEventOutcome(bookingId: Long, ...)` |
| Core Person Record | `CorePersonCommunicationNeeds`, `CorePersonLanguagePreferences`, `CorePersonLanguagePreferencesRequest`, `CorePersonSecondaryLanguage`, `CorePersonSecondaryLanguageRequest` | `CorePersonCommunicationNeeds(prisonerNumber: String, ...)`; spoken and written language preference request and response models; `CorePersonSecondaryLanguage(language: ReferenceDataValue, ...)` |
| Core Person Physical & Identity | `CorePersonPhysicalAttributes`, `CorePersonPhysicalAttributesRequest`, `CorePersonRecordAlias`, `CreateAddress`, `CreateAlias`, `DistinguishingMark`, `DistinguishingMarkImageDetail` | `height: Int? = null` (cm); `CorePersonRecordAlias` with `referenceDataValue(domain, code, description)` returning `null` if `code` or `description` is `null`; `CreateAddress(flat: String? @Size(max = 30), ...)`; `CreateAlias(firstName @NotBlank @Size(max = 35), ...)`; `DistinguishingMark` paired with `DistinguishingMarkImageDetail(id: Long, latest: Boolean, ...)` |

### Grounded Relational Schema Subset (NOMIS Tables)

Columns and relationships directly verified from `src/test/resources/sql/addingHealthProblems_init.sql`, `src/test/resources/sql/adjudicationHistorySort_init.sql`, `src/test/resources/sql/create_active_and_inactive_court_case.sql`, `src/test/resources/sql/create_active_and_inactive_offence.sql`, `src/test/resources/sql/clean_offender_details_used_for_calc.sql`, `src/test/resources/sql/clean_offences.sql`, and `HsqlConnectionAspect.kt`:

```sql
CREATE TABLE STAFF_USER_ACCOUNTS (USERNAME VARCHAR(64) PRIMARY KEY);
CREATE TABLE OFFENDERS (OFFENDER_ID BIGINT PRIMARY KEY);
CREATE TABLE OFFENDER_BOOKINGS (OFFENDER_BOOK_ID BIGINT PRIMARY KEY);
CREATE TABLE OFFENDER_EXTERNAL_MOVEMENTS (OFFENDER_BOOK_ID BIGINT NOT NULL);
CREATE TABLE OFFENDER_SENTENCES (OFFENDER_BOOK_ID BIGINT NOT NULL);
CREATE TABLE OFFENDER_HEALTH_PROBLEMS (
  OFFENDER_HEALTH_PROBLEM_ID BIGINT PRIMARY KEY, OFFENDER_BOOK_ID BIGINT NOT NULL,
  PROBLEM_TYPE VARCHAR(12), PROBLEM_CODE VARCHAR(12), START_DATE DATE, END_DATE DATE,
  CASELOAD_TYPE VARCHAR(12), DESCRIPTION VARCHAR(240), PROBLEM_STATUS VARCHAR(12)
);
CREATE TABLE OFFENDER_CASES (
  CASE_ID BIGINT PRIMARY KEY, CASE_INFO_NUMBER VARCHAR(32), OFFENDER_BOOK_ID BIGINT NOT NULL,
  CASE_TYPE VARCHAR(12), CASE_STATUS VARCHAR(12), BEGIN_DATE DATE, AGY_LOC_ID VARCHAR(12),
  STATUS_UPDATE_REASON VARCHAR(12), LIDS_CASE_NUMBER INT, CASE_SEQ INT
);
CREATE TABLE STATUTES (
  STATUTE_CODE VARCHAR(12) PRIMARY KEY, DESCRIPTION VARCHAR(240),
  LEGISLATING_BODY_CODE VARCHAR(12), ACTIVE_FLAG CHAR(1), LIST_SEQ INT, UPDATE_ALLOWED_FLAG CHAR(1)
);
CREATE TABLE OFFENCES (
  OFFENCE_CODE VARCHAR(25) PRIMARY KEY, STATUTE_CODE VARCHAR(12) REFERENCES STATUTES,
  DESCRIPTION VARCHAR(1000), SEVERITY_RANKING VARCHAR(12), ACTIVE_FLAG CHAR(1),
  HO_CODE VARCHAR(12), EXPIRY_DATE DATE
);
CREATE TABLE HO_CODES (HO_CODE VARCHAR(12) PRIMARY KEY);
```

Adjudication tables verified in `src/test/resources/sql/adjudicationHistorySort_init.sql` and `src/test/resources/sql/adjudicationHistorySort_clean.sql`:
- `OIC_HEARINGS`: `OIC_HEARING_ID`, `OIC_HEARING_TYPE`, `OIC_INCIDENT_ID`, `SCHEDULE_DATE`, `SCHEDULE_TIME`, `HEARING_DATE`, `HEARING_TIME`, `HEARING_STAFF_ID`, `VISIT_JUSTICE_TEXT`, `COMMENT_TEXT`, `TAPE_NUMBER`, `CREATE_DATETIME`, `CREATE_USER_ID`, `INTERNAL_LOCATION_ID`, `REPRESENTATIVE_TEXT`.
- `OIC_HEARING_RESULTS`: `OIC_HEARING_ID`, `RESULT_SEQ`, `AGENCY_INCIDENT_ID`, `CHARGE_SEQ`, `PLEA_FINDING_CODE`, `FINDING_CODE`, `OIC_OFFENCE_ID`.
- `OFFENDER_OIC_SANCTIONS`: `OFFENDER_BOOK_ID`, `SANCTION_SEQ`, `OIC_SANCTION_CODE`, `COMPENSATION_AMOUNT`, `SANCTION_MONTHS`, `SANCTION_DAYS`, `COMMENT_TEXT`, `EFFECTIVE_DATE`, `OIC_HEARING_ID`, `STATUS`, `RESULT_SEQ`, `OIC_INCIDENT_ID`.

Repeatable Flyway migrations (`R__1_1__ACCOUNT_CODES.sql` through `R__1_33__LEGAL_UPDATE_REASONS.sql`) additionally seed `ACCOUNT_CODES`, `ADDRESSES`, `AREAS`, `INTERNAL_SCHEDULE_REASONS`, `INTERNET_ADDRESSES`, `MOVEMENT_REASONS`, `OFFENCE_RESULT_CODES`, `OFFENDERS`, `OIC_OFFENCES`, `OMS_DELETED_ROWS`, `OMS_ROLES`, `PERSONS`, `PHONES`, `PROFILE_CODES`, `PROFILE_TYPES`, `PROGRAM_SERVICES`, `REFERENCE_DOMAINS`, `SENTENCE_CALC_TYPES`, `SYSTEM_PROFILES`, `TAG_ERROR_LOGS`, `TAG_IMAGES`, `TRUST_AUDITS_TMP`, `WORKS`, `REHABILITATION_PROVIDERS`, and `LEGAL_UPDATE_REASONS`.

### State Invariants
- **Active Flags and Soft Expiry**: Reference and offence rows (`STATUTES`, `OFFENCES`) use `ACTIVE_FLAG` (`'Y'` or `'N'`) and nullable `EXPIRY_DATE`; court cases (`OFFENDER_CASES`) use `CASE_STATUS` (`'A'` active, `'I'` inactive); health problems use `PROBLEM_STATUS` (`'ON'`) with nullable `END_DATE`.
- **Single Active Facial Image**: Uploading a new offender image transitions any prior active image record for that offender to inactive (`README.MD`).
- **Test Fixture Isolation**: SQL test scripts insert negative surrogate identifiers (e.g., `-208`, `-3001`, `-259951`) paired with `_clean.sql` deletion scripts so integration tests leave seed data intact.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Authentication and OpenAPI Protocol
- All business endpoints require an HTTP `Authorization` header carrying a `Bearer` JWT signed by HMPPS Auth.
- JWT signatures are verified against `GET http://localhost:9090/auth/.well-known/jwks.json` in local `dev` mode or `GET https://sign-in-dev.hmpps.service.justice.gov.uk/auth/.well-known/jwks.json` in T3 dev (overridden per environment via `spring.security.oauth2.resourceserver.jwt.jwk-set-uri`).
- Interactive API discovery is served by SpringDoc OpenAPI 3 (`springdoc-openapi-starter-webmvc-ui:3.2.0`) with Bearer token entry in Swagger UI.

### Documented HTTP Endpoints

| Method and Full Example URL | Auth Requirement | Request and Response Contract | Status Codes |
| :--- | :--- | :--- | :--- |
| `GET http://localhost:8080/health/ping` | Public | Returns JSON `{"status":"UP"}`; required liveness probe for dependent services | `200` |
| `GET http://localhost:8080/health` | Monitoring | Returns aggregate Spring Actuator health including DB connectivity; used by Docker healthcheck and PagerDuty | `200`, `503` |
| `GET http://localhost:8080/info` | Public | Returns deployed application version and build metadata JSON | `200` |
| `GET http://localhost:8080/swagger-ui/index.html` | Public UI; JWT for calls | OpenAPI 3 Swagger UI (hosted in dev at `https://prison-api-dev.prison.service.justice.gov.uk/swagger-ui/index.html`) | `200` |
| `PUT https://prison-api-dev.prison.service.justice.gov.uk/api/images/offenders/{offenderNo}` | JWT with `ROLE_IMAGE_UPLOAD` | Multipart form upload (`file` JPEG, default max `1048576` bytes); `README.MD` also illustrates `POST` with `{prisonerNumber}`; returns image metadata JSON | `200`, `400`, `401`, `403`, `404` |

### Domain Interface Contracts and Guards
Controllers across the domain surface delegate to service methods guarded by `AuthorisationAspect` annotations and transfer JSON payloads typed by Section 5 models:
- **Agency and Caseload endpoints**: guarded by `@VerifyAgencyAccess` (matching `agencyId: String`, `prisonId: String`, or `request: AgencyRequest`, with `allowInactive` flag); exchange `AgencyDto`, `CaseLoadDto`, and `AgencyPrisonerPayProfile`.
- **Booking, Movement, Sentence, and Court endpoints**: guarded by `@VerifyBookingAccess` (matching `bookingId: Long`) and `@VerifyOffenderAccess` (matching `offenderNo: String`); exchange `BookingMovement`, `BookingSentenceAndRecallTypes`, `CourtEventDetails`, `CourtEventDto`, and `CourtEventOutcome`.
- **Core Person Record endpoints**: exchange `CorePersonCommunicationNeeds`, `CorePersonLanguagePreferences`, `CorePersonLanguagePreferencesRequest`, `CorePersonPhysicalAttributes`, `CorePersonPhysicalAttributesRequest`, `CorePersonRecordAlias`, `CorePersonSecondaryLanguage`, `CorePersonSecondaryLanguageRequest`, `CreateAddress`, `CreateAlias`, and `DistinguishingMark`.
- **Staff endpoints**: guarded by `@VerifyStaffAccess` (matching `staffId: Long`).

### Oracle Session PLSQL Protocol (`NomisConfigurer`, `ProxySessionClosingConnection`, `ResettableContextConnection`)
- Schema switch: `ALTER SESSION SET CURRENT_SCHEMA=$defaultSchema` (when `oracle.default.schema` is non-blank).
- Session context initialization: `nomis_context.set_nomis_context(...)` with user or audit module name, client IP, request URI, app identifier (`"APP"`), and module flag.
- XTAG event suppression: `BEGIN nomis_context.set_context('AUDIT_MODULE_NAME', 'MERGE'); END;`.
- Session teardown on pool return: `BEGIN nomis_context.close_session(); END;` followed by `OracleConnection.close(OracleConnection.PROXY_SESSION)` for proxy users, or `BEGIN nomis_context.set_nomis_context(); END;` for client-credentials connections.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Declarative AOP Authorization (`AuthorisationAspect`)
`AuthorisationAspect` defines six AspectJ pointcuts (`verifyOffenderAccessPointcut`, `verifyBookingAccessPointcut`, `verifyAgencyAccessPointcut`, `verifyPrisonIdAccessPointcut`, `verifyAgencyRequestAccessPointcut`, `verifyStaffAccessPointcut`) bound to `@Before` advice methods (`verifyOffenderAccess`, `verifyBookingAccess`, `verifyAgencyAccess`, `verifyPrisonIdAccess`, `verifyAgencyRequestAccess`, `verifyStaffAccess`). Each advice reflectively reads the target method annotation via `(jp.signature as MethodSignature).method` and evaluates `overrideRoles` before enforcing fine-grained ownership or caseload rules:

```kotlin
fun verifyBookingAccess(jp: JoinPoint, bookingId: Long) {
  val overrideRoles = annotation(jp, VerifyBookingAccess::class.java).overrideRoles
  if (HmppsAuthenticationHolder.hasRoles(*overrideRoles)) {
    bookingService.checkBookingExists(bookingId)
  } else {
    bookingService.verifyBookingAccess(bookingId, *overrideRoles)
  }
}

fun verifyAgencyAccess(jp: JoinPoint, agencyId: String) {
  val ann = annotation(jp, VerifyAgencyAccess::class.java)
  if (HmppsAuthenticationHolder.hasRoles(*ann.overrideRoles)) {
    agencyService.checkAgencyExists(agencyId, if (ann.allowInactive) ALL else ACTIVE_ONLY)
  } else {
    agencyService.verifyAgencyAccess(agencyId, ann.allowInactive)
  }
}

fun verifyStaffAccess(jp: JoinPoint, staffId: Long) {
  val overrideRoles = annotation(jp, VerifyStaffAccess::class.java).overrideRoles
  if (!HmppsAuthenticationHolder.hasRoles(*overrideRoles)) {
    val username = hmppsAuthenticationHolder.username
      ?: throw AccessDeniedException("No current username for staffId=$staffId")
    verifyStaffMatchesAccount(staffId, staffUserAccountRepository.findByUsername(username))
  }
}
```

Crucially, holding an override role bypasses caseload restrictions while still preserving `404` existence checks (`checkBookingExists`, `checkAgencyExists`).

### 2. Oracle Connection Proxy and Context Lifecycle (`OracleConnectionAspect`)
Active only when Spring profile `connection-proxy` is enabled, `OracleConnectionAspect` extends `AbstractConnectionAspect` and intercepts connection acquisition via `configureNomisConnection(pooledConnection: Connection)`:

```kotlin
fun configureNomisConnection(pooled: Connection): Connection = when {
  isProxyUser() && authSource() == AuthSource.NOMIS -> {
    assertNotSlow()
    val oracleConn = openProxySessionForCurrentUsername(pooled)
    roleConfigurer.setRoleForConnection(oracleConn)
    ProxySessionClosingConnection(pooled).also { wrapped ->
      nomisConfigurer.setDefaultSchema(wrapped)
      nomisConfigurer.setNomisContext(
        wrapped, mdc(USER_ID_HEADER), mdc(IP_ADDRESS),
        mdc(REQUEST_URI), "APP", isSuppressXTags()
      )
    }
  }
  isClientCredentialsContextRequired() -> openResettableContextConnection(pooled)
  isSuppressXTags() -> openXtagsSuppressingConnection(pooled)
  else -> pooled
}
```

- **Proxy Session Opening (`openProxySessionForCurrentUsername`)**: Unwraps the pooled JDBC connection to `oracle.jdbc.driver.OracleConnection`, populates `Properties` with `OracleConnection.PROXY_USER_NAME = hmppsAuthenticationHolder.principal`, and invokes `openProxySession(OracleConnection.PROXYTYPE_USER_NAME, info)`. If Oracle raises `SQLException` with `errorCode == 1017` (ORA-01017), the aspect throws `ProxyConnectionTransactionException("Could not open proxy session as $currentUsername - account doesn't support proxy connections", e)`.
- **Audit Context Normalization (`NomisConfigurer.setNomisContext`)**: Maps `suppressXtagEvents` (`true` -> `AppModuleName.MERGE`, `false` -> `AppModuleName.PRISON_API`, `null` -> `""`) to `auditModuleName`. Using `String?.isEmail()` (`this?.contains("@") == true`), if the incoming `user` string is an email address, `userOrModule` falls back to `auditModuleName` rather than sending an email address into the NOMIS user context column.
- **Pool Hygiene on Close**: Both `ProxySessionClosingConnection` and `ResettableContextConnection` delegate all `java.sql.Connection` methods via Kotlin class delegation (`Connection by connection`) and override `close()`. `ProxySessionClosingConnection.close()` executes `nomis_context.close_session()`, closes `OracleConnection.PROXY_SESSION`, and finally calls `connection.close()`. `ResettableContextConnection.close()` runs `nomis_context.set_nomis_context()` with no arguments to blank session state before returning the connection to HikariCP.

### 3. HSQLDB Local Proxy Emulation (`HsqlConnectionAspect`)
When running against HSQLDB (`nomis-hsqldb`), `HsqlConnectionAspect.configureNomisConnection` checks `isNomisProxyUser()` (`!MDC.get(PROXY_USER).isNullOrBlank() && authSource() == NOMIS`). If true, `openProxySessionForCurrentUsername` runs `SELECT username FROM staff_user_accounts WHERE username = ?` with `hmppsAuthenticationHolder.principal` and enforces `Assert.isTrue(it.next(), "User $currentUsername not found")`. On `SQLException`, it logs `"User {} does not support Proxy Connection"` and closes the connection immediately.

### 4. Offender Facial Image Scaling Pipeline
Per `README.MD`, handling an offender image upload executes deterministically:
1. Validate JWT contains `ROLE_IMAGE_UPLOAD`.
2. Enforce maximum file byte size (default `1048576` bytes, configurable).
3. Resolve an existing booking for `offenderNo`; if none exists, abort with HTTP `404`.
4. Scale the JPEG payload into two stored images — one thumbnail and one full-sized asset — assuming a `4:3` aspect ratio (`16:9` renders acceptably; square images slightly distort).
5. Mark the offender's previously active image as inactive and persist the newly uploaded image as active.

### 5. SQL Parsing, Caching, and Read-Replica Constraints
- Custom SQL query rewriting depends on `jsqlparser` `5.2` (pinned due to `BETWEEN` parsing regression in `5.3`).
- Service-layer read caching uses Spring Cache backed by Ehcache `3.12.0`.
- `OracleConnectionAspect.assertNotSlow()` prevents proxy or context-mutating connections from being opened on slow or read-only replica paths.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Variables

| Variable or Property | Example or Default | Purpose |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `nomis`, `nomis-hsqldb`, `dev`, `connection-proxy` | Selects Oracle vs HSQLDB datasource, JWKS mode, and `OracleConnectionAspect` |
| `SERVER_PORT` | `8080` | HTTP listener port (`docker-compose.yml`) |
| `SPRING_DATASOURCE_URL` (`spring.datasource.url`) | Oracle thin JDBC URL (`localhost`, port `1521`, service `NOMIS_TAF`) or HSQLDB `nomis-db` URL | Primary NOMIS database connection; HSQLDB requires `sql.syntax_ora=true`, `get_column_name=false`, `shutdown=false`, `sql.nulls_first=false`, `sql.nulls_order=false` |
| `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Secret credentials (or `sa` locally) | Primary database credentials |
| `spring.replica.datasource.url`, `username`, `password` | Same service or read replica | Secondary read-replica Oracle datasource (`README.MD`) |
| `oracle.default.schema` | Environment schema name | Injected into `NomisConfigurer` for `ALTER SESSION SET CURRENT_SCHEMA` |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | `http://localhost:9090/auth/.well-known/jwks.json` | Public JWKS endpoint for OAuth2 JWT signature validation |
| JVM Flags (`JAVA_OPTS`) | `-Doracle.jdbc.J2EE13Compliant=true -Xmx1024m -Xms1024m` | Required Oracle JDBC compliance flag and heap sizing for Oracle environments |
| `BUILD_NUMBER` | `1_0_0` | Docker build argument selecting the assembled Spring Boot JAR (`Dockerfile`) |

### Error Taxonomy and Edge Cases
- **Authentication Failure (`401 Unauthorized`)**: Missing, malformed, or expired Bearer JWT.
- **Authorization Failure (`403 Forbidden`)**: `AccessDeniedException` thrown by `AuthorisationAspect` (including missing `username` during `verifyStaffAccess`) or role mismatch (e.g., missing `ROLE_IMAGE_UPLOAD`).
- **Resource Not Found (`404 Not Found`)**: Unknown `bookingId`, unknown or inactive `agencyId` when `allowInactive` is `false`, or offender with no booking during image upload.
- **Proxy Session Failure (`500` Transaction Error)**: Oracle ORA-01017 wrapped in `ProxyConnectionTransactionException` (extends Spring `TransactionException`) so transactional rollback triggers cleanly.
- **Partial Reference Data**: `CorePersonRecordAlias` `referenceDataValue` returns `null` if either `code` or `description` is `null`, preventing malformed `ReferenceDataValue` payloads.
- **HSQLDB Lock Hygiene**: Persisting local HSQLDB to disk requires removing local DB files and closing external SQL IDE connections before re-running integration tests (`README.MD`).

### Packaging, Deployment, and Observability
- **Docker Packaging**: `Dockerfile` builds on `hmpps-eclipse-temurin:25-jre-jammy` (hosted on `https://ghcr.io`), extracts Spring Boot layers for Docker layer caching, sets ownership to `appuser:appgroup`, copies `run.sh`, `applicationinsights.json`, `applicationinsights.dev.json`, and the Application Insights agent JAR, and launches via `run.sh`.
- **Kubernetes and Helm v3**: Deployed across `dev`, `preprod`, and `prod` environments using `helm_deploy/values-dev.yaml`, `helm_deploy/values-preprod.yaml`, `helm_deploy/values-prod.yaml`, `helm_deploy/.helmignore`, and `helm_deploy/README.md` onto Azure AKS (`nomisapi-prod` in production) with TLS Ingress certificates provisioned in cloud-platform-environments.
- **Telemetry and Alerting**: Application Insights monitors traffic (`applicationinsights.json`, `applicationinsights.dev.json`); `prison-api - Inactivity alert` triggers if zero successful requests are processed over any 10-minute window (`README.MD`). Service metadata is registered in `hmpps-catalog-info.yaml`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Full clean build and verification
gradlew clean build

# Run unit tests only (excludes *IntTest*, heap 128m to 2048m)
gradlew test

# Run integration tests only (includes *IntTest*, heap 128m to 2048m)
gradlew testIntegration

# Run locally against in-memory HSQLDB (Oracle syntax mode)
gradlew bootRun --args='--spring.profiles.active=nomis-hsqldb'

# Assemble JAR, build Docker image, and run full local stack with hmpps-auth
gradlew clean assemble
docker build -t prison-api .
docker compose up -d

# Render Helm v3 deployment manifests for dev
helm template prison-api --values=helm_deploy/values-dev.yaml
```

### Ordered Reimplementation Steps
1. **Project Skeleton**: Initialize a Gradle Kotlin DSL JVM 25 Spring Boot project (`build.gradle.kts`, `settings.gradle.kts`) with Kotlin `2.4.21`, `hmpps-kotlin-spring-boot-starter:3.1.0`, `ojdbc11:21.20.0.0`, `jsqlparser:5.2`, `ehcache:3.12.0`, `hsqldb:2.7.4`, `springdoc-openapi-starter-webmvc-ui:3.2.0` (`swagger-ui:5.34.1`), Lombok, and `allOpen` for `EntityOpen`.
2. **Security and Telemetry Baseline**: Configure OAuth2 JWT resource server validation (`HmppsAuthenticationHolder`), MDC propagation filter (`PROXY_USER`, `USER_ID_HEADER`, `IP_ADDRESS`, `REQUEST_URI`), Actuator endpoints (`health`, `health/ping`, `info`), and `ControllerAdvice` exception handlers.
3. **Datasources and Flyway Seed Schema**: Configure primary and replica HikariCP datasources (`nomis` Oracle and `nomis-hsqldb` Oracle-syntax HSQLDB) and load Flyway schema plus repeatable seed scripts (`R__1_1__ACCOUNT_CODES.sql` through `R__1_33__LEGAL_UPDATE_REASONS.sql`).
4. **Connection Proxy AOP Layer**: Implement `AbstractConnectionAspect`, `NomisConfigurer` (schema switching, email normalization, `nomis_context`, XTAG `'MERGE'` suppression), `ProxySessionClosingConnection`, `ResettableContextConnection`, `OracleConnectionAspect` (`@Profile("connection-proxy")` with ORA-01017 handling), and `HsqlConnectionAspect`.
5. **Authorization AOP Layer**: Implement `@VerifyOffenderAccess`, `@VerifyBookingAccess`, `@VerifyAgencyAccess`, `@VerifyStaffAccess`, and `AuthorisationAspect` with all six pointcuts and override-role fallbacks.
6. **Domain Models, Repositories, and Controllers**: Implement JPA entities, repositories, services, and REST controllers for agencies, caseloads, pay profiles, bookings, movements, sentences, court cases and events, offences, OIC adjudications, health problems, Core Person Record models, and JPEG facial image resizing (`ROLE_IMAGE_UPLOAD`).
7. **Verification and Deployment Assets**: Split unit tests (`test`) and `*IntTest*` suites (`testIntegration`) backed by SQL setup and cleanup fixtures, verify OpenAPI specs, and package layered JARs (`Dockerfile`, `run.sh`, `docker-compose.yml`, Helm values).

### Grounded Source Provenance
- **Root, Build, Container, and Deployment Files**: `.dockerignore`, `.gitignore`, `.java-version`, `.snyk`, `Dockerfile`, `LICENSE`, `README.MD`, `applicationinsights.dev.json`, `applicationinsights.json`, `build.gradle.kts`, `docker-compose.yml`, `git`, `gradle.properties`, `gradlew`, `gradlew.bat`, `helm_deploy/.helmignore`, `helm_deploy/README.md`, `helm_deploy/values-dev.yaml`, `helm_deploy/values-preprod.yaml`, `helm_deploy/values-prod.yaml`, `hmpps-catalog-info.yaml`, `run.sh`, `settings.gradle.kts`.
- **AOP and Connection Proxy Modules**: `src/main/java/uk/gov/justice/hmpps/prison/aop/AuthorisationAspect.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/HsqlConnectionAspect.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/NomisConfigurer.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/OracleConnectionAspect.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/ProxySessionClosingConnection.kt`, `src/main/java/uk/gov/justice/hmpps/prison/aop/connectionproxy/ResettableContextConnection.kt`.
- **API Model Files**: `src/main/java/uk/gov/justice/hmpps/prison/api/model/AgencyDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/AgencyPrisonerPayProfile.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/BlockAccessType.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/BookingMovement.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/BookingSentenceAndRecallTypes.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CaseLoadDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonCommunicationNeeds.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonLanguagePreferences.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonLanguagePreferencesRequest.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonPhysicalAttributes.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonPhysicalAttributesRequest.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonRecordAlias.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonSecondaryLanguage.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CorePersonSecondaryLanguageRequest.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CourtEventDetails.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CourtEventDto.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CourtEventOutcome.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CreateAddress.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/CreateAlias.kt`, `src/main/java/uk/gov/justice/hmpps/prison/api/model/DistinguishingMark.kt`.
- **SQL Migrations and Test Fixtures**: `src/main/resources/db/migration/data/R__1_1__ACCOUNT_CODES.sql`, `R__1_2__ADDRESSES.sql`, `R__1_3__AREAS.sql`, `R__1_11__INTERNAL_SCHEDULE_REASONS.sql`, `R__1_12__INTERNET_ADDRESSES.sql`, `R__1_13__MOVEMENT_REASONS.sql`, `R__1_14__OFFENCE_RESULT_CODES.sql`, `R__1_15__OFFENDERS.sql`, `R__1_16__OIC_OFFENCES.sql`, `R__1_17__OMS_DELETED_ROWS.sql`, `R__1_18__OMS_ROLES.sql`, `R__1_19__PERSONS.sql`, `R__1_20__PHONES.sql`, `R__1_21__PROFILE_CODES.sql`, `R__1_22__PROFILE_TYPES.sql`, `R__1_23__PROGRAM_SERVICES.sql`, `R__1_24__REFERENCE_DOMAINS.sql`, `R__1_25__SENTENCE_CALC_TYPES.sql`, `R__1_27__SYSTEM_PROFILES.sql`, `R__1_28__TAG_ERROR_LOGS.sql`, `R__1_29__TAG_IMAGES.sql`, `R__1_30__TRUST_AUDITS_TMP.sql`, `R__1_31__WORKS.sql`, `R__1_32__REHABILITATION_PROVIDERS.sql`, `R__1_33__LEGAL_UPDATE_REASONS.sql`; `src/test/resources/sql/addingHealthProblems_clean.sql`, `src/test/resources/sql/addingHealthProblems_init.sql`, `src/test/resources/sql/adjudicationHistorySort_clean.sql`, `src/test/resources/sql/adjudicationHistorySort_init.sql`, `src/test/resources/sql/clean_offences.sql`, `src/test/resources/sql/clean_offender_details_used_for_calc.sql`, `src/test/resources/sql/create_active_and_inactive_court_case.sql`, `src/test/resources/sql/create_active_and_inactive_offence.sql`, `src/test/resources/sql/create_future_court_events.sql`, `src/test/resources/sql/create_offence_data.sql`, `src/test/resources/sql/create_offender_details_used_for_calc.sql`, `src/test/resources/sql/delete_future_court_events.sql`, `src/test/resources/sql/incident_no_suspect.sql`, `src/test/resources/sql/incident_no_suspect_cleanup.sql`, `src/test/resources/sql/scheduledPrisonerReturnFromCourt_clean.sql`, `src/test/resources/sql/scheduledPrisonerReturnFromCourt_init.sql`, `src/test/resources/sql/scheduledPrisonerReturnFromTemporaryAbsence_clean.sql`, `src/test/resources/sql/scheduledPrisonerReturnFromTemporaryAbsence_init.sql`, `src/test/resources/sql/unscheduledPrisonerReturnFromCourt_clean.sql`, `src/test/resources/sql/unscheduledPrisonerReturnFromCourt_init.sql`, `src/test/resources/sql/unscheduledPrisonerReturnFromTemporaryAbsence_clean.sql`, `src/test/resources/sql/unscheduledPrisonerReturnFromTemporaryAbsence_init.sql`.
- **Key Grounded Symbols**: `AuthorisationAspect` (`verifyOffenderAccessPointcut`, `verifyBookingAccessPointcut`, `verifyPrisonIdAccessPointcut`, `verifyAgencyAccessPointcut`, `verifyAgencyRequestAccessPointcut`, `verifyStaffAccessPointcut`, `verifyBookingAccess`, `verifyOffenderAccess`, `verifyAgencyAccess`, `verifyAgencyRequestAccess`, `verifyPrisonIdAccess`, `verifyStaffAccess`), `HsqlConnectionAspect` (`configureNomisConnection`, `openAndConfigureProxySessionForConnection`, `openProxySessionForCurrentUsername`, `isNomisProxyUser`, `isProxyUser`, `authSource`), `NomisConfigurer` (`setNomisContext`, `setSuppressXtagEvents`, `setDefaultSchema`, `isEmail`), `OracleConnectionAspect` (`configureNomisConnection`, `openProxySessionConnection`, `openProxySessionForCurrentUsername`, `openResettableContextConnection`, `openXtagsSuppressingConnection`, `assertNotSlow`, `isNomisProxyUser`, `isProxyUser`, `isSuppressXTags`, `authSource`, `mdc`, `run`), `ProxyConnectionTransactionException`, `ProxySessionClosingConnection` (`close`, `closeSession`), `ResettableContextConnection` (`close`, `resetContext`), `AgencyDto` (`toAgency`), `AgencyPrisonerPayProfile`, `BlockAccessType`, `BookingMovement`, `BookingSentenceAndRecallTypes`, `CaseLoadDto` (`toCaseLoad`), `CorePersonCommunicationNeeds`, `CorePersonLanguagePreferences`, `CorePersonLanguagePreferencesRequest`, `CorePersonPhysicalAttributes`, `CorePersonPhysicalAttributesRequest`, `CorePersonRecordAlias` (`referenceDataValue`), `CorePersonSecondaryLanguage`, `CorePersonSecondaryLanguageRequest`, `CourtEventDetails`, `CourtEventDto` (`toCourtEvent`), `CourtEventOutcome`, `CreateAddress`, `CreateAlias`, `DistinguishingMark`, and `DistinguishingMarkImageDetail`.