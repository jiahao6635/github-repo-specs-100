# egovernments/URBAN — Reimplementation Specification

- **Rank**: 99
- **Repository**: `egovernments/URBAN`
- **URL**: https://github.com/egovernments/URBAN
- **Commit / Snapshot**: `ca98ee321bee6ba99bd8167e3c4e6bb1669d87e9` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`egovernments/URBAN` is the DIGIT Urban Stack monorepo maintained by eGovernments Foundation (MIT license, `LICENSE`), providing an open-source digital public good for urban local bodies (ULBs). It digitizes citizen and municipal employee workflows across multi-tenant city governance through paired Spring Boot microservices, Kafka event streams, PostgreSQL schemas, OpenAPI specifications, web UIs, and Kubernetes platform utilities.

- **Core Capabilities**:
  - **Civil Registry**: Birth and death registration import, search, encrypted data access, PDF certificate generation, and metered downloads (free first download, paid subsequent copies).
  - **Adhoc Billing & Fee Engines**: E-Challan lifecycle management, Fire NOC billing-slab evaluation, and paired domain plus calculator microservices for Property Tax, Trade License, Water, Sewerage, and Building Plan Approval.
  - **Citizen Engagement & Finance**: Public Grievance Redressal (including WhatsApp Turn.io adaptation), Municipal Finance (instruments, master data, collections voucher consumption, EIS designations), Decision Support System (DSS) micro-UI dashboards, and reporting utilities.
  - **Platform Integration**: Kubernetes Service-to-Zuul gateway route discovery (`utilities/zuul-kubernetes-discovery/main.go`), PDF generation, generic search, survey, custom Kafka consumer, and Android Bluetooth printing utilities.
- **Explicit Scope and Non-Goals**:
  - Implements urban municipal domain services and frontends that depend on external DIGIT Core platform services (`billing-service`, `egov-mdms-service`, `egov-localization`, `egov-idgen`, `egov-user`, `egov-enc-service`, `pdf-services`, and filestore).
  - Does not reimplement those core identity, billing ledger, master-data store, encryption key-management, or filestore backends; reimplementations must either integrate with compatible DIGIT Core endpoints or provide contract-compatible stubs.

## 2. Tech Stack, Runtime, and Dependencies

The repository spans 15,080 filtered source files across Java (5,312 files), JavaScript (4,767), SQL (1,142), CSS (515), SCSS (493), Bash (53), HTML (53), Dockerfiles (50), Python (34), Go (1), Less (1), and Make (1). Modernized backend microservices target Java 17 on Spring Boot 3.2.2 (Jakarta EE namespace) with PostgreSQL and Apache Kafka.

| Layer | Technology or Artifact | Version | Grounded Source |
| :--- | :--- | :--- | :--- |
| JVM & Build | Java, Apache Maven (`modelVersion 4.0.0`) | Java 17 (LTS), Maven 3+ | `birth-death-services/pom.xml`, `echallan/echallan-calculator/pom.xml` |
| Web & Data Framework | `org.springframework.boot:spring-boot-starter-parent`, `starter-web`, `starter-jdbc` | `3.2.2` | `birth-death-services/pom.xml`, `echallan/echallan-calculator/pom.xml` |
| Database & Migrations | PostgreSQL server, `org.postgresql:postgresql`, `org.flywaydb:flyway-core` | PG 9.6+, driver `42.7.1`, Flyway `9.22.3` | `birth-death-services/pom.xml`, `echallan/README.md` |
| DIGIT Core Clients | `org.egov.services:tracer`, `org.egov:mdms-client`, `org.egov:enc-client` | `2.9.0-SNAPSHOT`, `2.9.0-SNAPSHOT`, `2.9.0` | `birth-death-services/pom.xml`, `echallan/echallan-calculator/pom.xml` |
| Document & JSON Tooling | `org.apache.poi:poi`, `poi-ooxml`, `jackson-datatype-jsr310`, Jayway JsonPath, `io.swagger:swagger-core` | POI `4.1.2`, Swagger `1.5.18` | `birth-death-services/pom.xml`, `echallan/echallan-calculator/pom.xml` |
| Logging & Boilerplate | `log4j2.version`, `org.projectlombok:lombok` (optional) | Log4j2 `2.17.1`, Lombok `1.18.22` | `birth-death-services/pom.xml` |
| Go Discovery Utility | Go runtime, Kubernetes `client-go`, `api` core v1, `apimachinery` | Go modules (in-cluster client) | `utilities/zuul-kubernetes-discovery/main.go` |
| Container Base & Messaging | Amazon Corretto 17 Alpine 3.19 image, Apache Kafka | Corretto `17-alpine3.19` | `echallan/echallan-calculator/Dockerfile`, `echallan/README.md` |

Maven resolves DIGIT artifacts from eGov Nexus repositories at `https://nexus-repo.egovernments.org/nexus/content/repositories/releases/`, `https://nexus-repo.egovernments.org/nexus/content/repositories/snapshots/`, and `https://nexus-repo.egovernments.org/nexus/content/groups/public/`. In `birth-death-services/pom.xml`, `enc-client` explicitly excludes transitive `org.springframework.kafka:spring-kafka` and `org.apache.kafka:kafka-clients` to prevent Kafka client version conflicts with `tracer`.

## 3. Architecture, Directory Layout, and Module Structure

DIGIT Urban follows a **domain-paired microservice architecture**: each municipal revenue or regulatory domain separates stateful lifecycle orchestration (`*-services`) from stateless fee and tax computation (`*-calculator`), backed by shared PostgreSQL multi-tenant schemas, Kafka asynchronous persistence topics, and RESTful JSON contracts.

| Subsystem | Responsibilities | Grounded File Paths |
| :--- | :--- | :--- |
| Root & API Contracts | Repo governance, Jenkins CI, CodeRabbit review rules, shared OpenAPI and Swagger specs | `README.md`, `CONTRIBUTING.md`, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `Jenkinsfile`, `.coderabbit.yaml`, `.gitignore`, `docs/e-Challan-v1.0.0.yaml`, `docs/inbox.yml`, `docs/pgr-services.yml`, `docs/user-events.yml`, `docs/water-sewerage-services.yaml` |
| Birth & Death | Birth and death registry import, certificate applications, fee calculation, PDF generation, download counter | `birth-death-services/README.md`, `birth-death-services/CHANGELOG.md`, `birth-death-services/LOCALSETUP.md`, `birth-death-services/pom.xml`, `birth-death-services/src/main/java/org/bel/birthdeath/BirthDeathApplication.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/controller/BirthController.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/BirthRepository.java` |
| E-Challan | Adhoc municipal challan CRUD, address geolocation, fee calculation, demand and payment event handling | `echallan/README.md`, `echallan/echallan-services/README.md`, `echallan/echallan-calculator/README.md`, `echallan/echallan-calculator/pom.xml`, `echallan/echallan-calculator/Dockerfile` |
| Fire NOC | Fire No Objection Certificate lifecycle, slab-based fee calculation, penalty-adjusted bill generation | `firenoc/README.md`, `firenoc/firenoc-services/README.md`, `firenoc/firenoc-calculator/README.md`, `firenoc/firenoc-calculator/src/swagger.json` |
| Financial Module | Instruments, financial masters, collection voucher Kafka consumer, legacy ERP finance and EIS designations | `financial-module-system/README.md`, `financial-module-system/egf-instrument/README.md`, `financial-module-system/egf-master/README.md`, `financial-module-system/egf-master/src/main/java/org/egov/common/domain/model/Designation.java`, `financial-module-system/egf-master/src/main/java/org/egov/common/web/contract/DesignationContract.java`, `financial-module-system/finance-collections-voucher-consumer/README.md`, `financial-module-system/finance/README.md`, `financial-module-system/finance/egov/egov-commons/src/main/java/org/egov/pims/commons/Designation.java`, `financial-module-system/finance/egov/egov-commons/src/main/java/org/egov/pims/commons/DesignationAdaptor.java`, `financial-module-system/finance/egov/egov-eis/src/main/java/org/egov/eis/repository/DesignationCustomRepository.java`, `financial-module-system/finance/egov/egov-eisweb/src/main/webapp/resources/js/app/designation.js` |
| OBPAS | Online Building Plan Approval workflow, fee calculator, land registry, and NOC services | `online-building-plan-approval-system/README.md`, `online-building-plan-approval-system/bpa-calculator/README.md`, `online-building-plan-approval-system/bpa-services/README.md`, `online-building-plan-approval-system/land-services/README.md`, `online-building-plan-approval-system/noc-services/README.md` |
| Property Tax | Property assessment, registry, and v2 service modules | `property-tax/README.md`, `property-tax/property-services/README.md`, `property-tax/pt-services-v2/README.md` |
| Grievance Redressal | Citizen complaint intake, Rainmaker PGR, and Turn.io messaging adapter | `public-grievance-redressal/README.md`, `public-grievance-redressal/pgr-services/README.md`, `public-grievance-redressal/rainmaker-pgr/README.md`, `public-grievance-redressal/turn-io-adapter/README.md` |
| Water & Sewerage | Water and sewerage connection registries and paired billing calculators | `water-connection/README.md`, `water-connection/ws-services/README.MD`, `water-connection/ws-calculator/README.MD`, `sewerage-connection/README.md`, `sewerage-connection/sw-services/README.MD`, `sewerage-connection/sw-calculator/README.MD` |
| Trade License | Trade license registration lifecycle and fee calculation | `tradelicense/README.md`, `tradelicense/tl-services/README.md`, `tradelicense/tl-calculator/README.md` |
| Frontend & Utilities | Micro-UI (including DSS `Overview.js`), Mono-UI, Zuul Kubernetes discovery, PDF, searcher, survey, reporting, custom consumer, Bluetooth printer | `frontend/README.md`, `frontend/micro-ui/README.md`, `frontend/micro-ui/web/micro-ui-internals/packages/modules/dss/src/pages/Overview.js`, `frontend/mono-ui/README.md`, `utilities/README.md`, `utilities/Jenkinsfile`, `utilities/CODEOWNERS`, `utilities/LICENSE`, `utilities/.gitignore`, `utilities/zuul-kubernetes-discovery/main.go`, `utilities/egov-pdf/README.md`, `utilities/egov-searcher/README.md`, `utilities/egov-survey-services/README.md`, `utilities/egov-custom-consumer/README.md`, `utilities/report/README.md`, `utilities/android-studio-bluetooth-printer/README.md` |

## 4. Entry Points and Execution Flow

### 4.1 Spring Boot Microservice Entry Point (`BirthDeathApplication`)
Defined in `birth-death-services/src/main/java/org/bel/birthdeath/BirthDeathApplication.java`, annotated with `@SpringBootApplication(scanBasePackages = "org.bel.birthdeath")` and `@EnableAutoConfiguration` (importing `TracerConfiguration`, `MultiStateInstanceUtil`, and `EncryptionConfiguration`):
1. `BirthDeathApplication.main(String[] args)` bootstraps the Spring container via `SpringApplication.run(BirthDeathApplication.class, args)`.
2. `BirthDeathApplication.initialize()` (`@PostConstruct`) sets the JVM default timezone from the injected `timeZone` property via `TimeZone.setDefault(TimeZone.getTimeZone(timeZone))`.
3. `BirthDeathApplication.objectMapperBnd()` registers a shared Jackson `ObjectMapper` enabling `ACCEPT_CASE_INSENSITIVE_PROPERTIES`, disabling `FAIL_ON_UNKNOWN_PROPERTIES`, and enabling `ACCEPT_SINGLE_VALUE_AS_ARRAY`.
4. `BirthDeathApplication.jacksonConverter()` registers a `MappingJackson2HttpMessageConverter` with an `ObjectMapper` configured for case-insensitive properties, ignored unknown properties, and the configured `timeZone`.
5. `BirthController.loadTenants()` (`@PostConstruct` in `birth-death-services/src/main/java/org/bel/birthdeath/birth/controller/BirthController.java`) populates `liveCitizenTenantsList` before HTTP traffic is served.

**End-to-End HTTP Request Call Flow (Birth-Death)**:
- Client sends `POST` with JSON `RequestInfoWrapper` body plus query parameters bound to `@ModelAttribute SearchCriteria`.
- `BirthController` validates input (`@Valid`), enforces citizen tenant gating (on `_search`), and delegates to the service layer.
- Service layer calls `BirthRepository` (`birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/BirthRepository.java`), which invokes `BirthDtlAllQueryBuilder` (`birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/builder/BirthDtlAllQueryBuilder.java`) to assemble parameterized SQL with `{schema}` tenant substitution.
- JDBC executes prepared statements and feeds rows into dedicated `ResultSetExtractor` row mappers (`BirthDtlsRowMapper`, `BirthDtlsAllRowMapper`, `BirthCertRowMapper`, `BirthCertApplnRowMapper`) to construct deduplicated domain aggregates.
- Writes publish requests asynchronously to Kafka topics (`save-birth-topic`, `update-birth-topic`, `save-death-topic`, `update-death-topic`), and PDF generation invokes `BirthRepository.saveBirthCertPdf` and `BirthRepository.getShortenedUrl`.

### 4.2 Kubernetes Zuul Route Discovery Entry Point (`main.go`)
Defined in `utilities/zuul-kubernetes-discovery/main.go`, executed as a one-shot Kubernetes init container or sidecar job:
1. `main()` validates `OUTPUT_FILE_PATH` via `os.LookupEnv` (panics if absent) and reads optional `NAMESPACE` (empty string defaults to cluster-wide discovery).
2. `getKubeConnection()` creates an in-cluster Kubernetes `Clientset` from `rest.InClusterConfig()`.
3. `listAllServices(clientset, n)` queries `clientset.CoreV1().Services(namespace).List(metav1.ListOptions{})`.
4. `getZuulRoutes(s)` filters Services bearing the `sAnnotation` key and extracts `Route` records.
5. `writeTemplate(r)` renders `routesTemplate` via Go `text/template` directly into `OUTPUT_FILE_PATH` and closes the file.

## 5. Core Data Models, Schemas, and State

All DIGIT REST services share a standard contract envelope: incoming payloads carry `RequestInfo` (including authenticated `User` metadata and role `type`) and outgoing payloads carry `ResponseInfo` generated by `responseInfoFactory.createResponseInfoFromRequestInfo(...)`.

### 5.1 Birth-Death Models and Relational Tables
SQL queries in `BirthDtlAllQueryBuilder` target two multi-tenant tables scoped by dynamic `{schema}` prefix: `{schema}.eg_birth_dtls` (master birth registry keyed by `id` and `tenantid`) and `{schema}.eg_birth_cert_request` (certificate download requests keyed by `id`, `birthdtlid`, and `birthcertificateno`).

```java
// Core Birth-Death Java Contracts (birth-death-services)
public class EgBirthDtl { /* id, tenantid, registrationno, Timestamp fields,
   excelrowindex, rejectReason, linked EgBirthFatherInfo, EgBirthMotherInfo,
   EgBirthPermaddr, EgBirthPresentaddr */ }

public class BirthCertificate {
  // id, birthdtlid, birthcertificateno, filestoreid, tenantid, Timestamp,
  // AuditDetails, Calculation, List<Amount>, User, StatusEnum
  public enum StatusEnum { /* @JsonValue toString(); @JsonCreator fromValue(String) */ }
}

public class SearchCriteria {
  // tenantId, query filter fields, pagination fields, SourceEnum
  public enum SourceEnum { /* toString(); fromValue(String) -> returns null if unknown */ }
}
```

- **Certificate & Calculation Contracts**:
  - `BirthCertRequest` and `BirthCertResponse` (`birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertRequest.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertResponse.java`) carry `RequestInfo`, `ResponseInfo`, `filestoreId`, `tenantId`, and certificate payloads.
  - `BirthCertAppln` and `BirthCertApplnResponse` (`birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertAppln.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertApplnResponse.java`) model citizen certificate application summaries keyed by `birthCertificateNo`.
  - `Calculation`, `CalculationReq`, `CalculationRes`, and `CalulationCriteria` (note exact class spelling without the second `c`) in `birth-death-services/src/main/java/org/bel/birthdeath/birth/calculation/Calculation.java`, `CalculationReq.java`, `CalculationRes.java`, and `CalulationCriteria.java` compute certificate download charges via `TaxHeadEstimate` and `BirthCertificate`.
  - `ImportBirthWrapper` (`birth-death-services/src/main/java/org/bel/birthdeath/birth/model/ImportBirthWrapper.java`) tracks bulk Excel ingestion state across `statsMap`, `statsMapData`, and `errorRowMap`.

### 5.2 E-Challan Relational Schema (`echallan/README.md`)
E-Challan maintains a strict one-to-one cascading relationship between `eg_echallan` and `eg_challan_address`:

```sql
-- Logical schema derived from echallan/README.md (managed by Flyway)
CREATE TABLE eg_echallan (
  id VARCHAR PRIMARY KEY, tenantid VARCHAR NOT NULL, challanno VARCHAR UNIQUE,
  businessservice VARCHAR, referenceid VARCHAR, accountid VARCHAR,
  applicationstatus VARCHAR, taxperiodfrom BIGINT, taxperiodto BIGINT,
  receiptnumber VARCHAR, filestoreid VARCHAR, additionaldetail JSONB,
  createdby VARCHAR, lastmodifiedby VARCHAR, createdtime BIGINT, lastmodifiedtime BIGINT
);
CREATE TABLE eg_challan_address (
  id VARCHAR PRIMARY KEY, echallanid VARCHAR UNIQUE REFERENCES eg_echallan(id) ON DELETE CASCADE,
  doorno VARCHAR, plotno VARCHAR, street VARCHAR, city VARCHAR, locality VARCHAR,
  district VARCHAR, state VARCHAR, country VARCHAR, landmark VARCHAR, buildingname VARCHAR,
  latitude DOUBLE PRECISION, longitude DOUBLE PRECISION
);
```

### 5.3 Fire NOC Calculator Contract Schema (`firenoc/firenoc-calculator/src/swagger.json`)
- `CalulationCriteria`: requires `tenantId` (string, length 2–256); **invariant**: at least one of `fireNOC` (object) or `applicationNumber` (string, length 2–64) must be provided alongside `tenantId`.
- `Calculation`: `applicationNumber` (string), `totalAmount` (double), `penalty` (double), `exemption` (double), `rebate` (double), `tenantId` (string, length 2–256).
- `BillingSlab`: configured per `tenantId` with `isActive` (boolean), `fireNOCType` (enum: `NEW`, `PROVISIONAL`), `buildingUsageType` (string, length 4–128), and `calculationType` (enum: `SINGLESLAB`, `MULTISLAB`, `FLAT`), wrapped in `BillingSlabReq` and `BillingSlabRes`.

### 5.4 Zuul Discovery & Financial Master Models
- `Route` (`utilities/zuul-kubernetes-discovery/main.go`): `struct { Path string; ServiceURL string }`.
- `Designation` and `DesignationContract` (`financial-module-system/egf-master/src/main/java/org/egov/common/domain/model/Designation.java`, `financial-module-system/egf-master/src/main/java/org/egov/common/web/contract/DesignationContract.java`) alongside legacy EIS `Designation`, `DesignationAdaptor`, and `DesignationCustomRepository` model employee organizational designations.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 HTTP REST Endpoints
All endpoints accept and return `application/json` (using full example URLs to represent service base hosts and paths).

| Module & Source | Method & Endpoint URL | Input Contract | Success & Error Responses |
| :--- | :--- | :--- | :--- |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_search` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthResponse` (empty for gated `CITIZEN`) |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_plainsearch` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthCertResponse` |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_download` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthCertResponse` |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_getfilestoreid` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthCertResponse` (`filestoreId`, `tenantId`) |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_searchapplications` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthCertApplnResponse` |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_viewcertdata` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthPdfApplicationRequest` |
| Birth-Death (`BirthController.java`) | `POST http://localhost:8080/birth/_viewfullcertdata` | Body `RequestInfoWrapper`, query `SearchCriteria` | `200 OK` `BirthPdfApplicationRequest` |
| Birth-Death (`birth-death-services/README.md`) | `POST` operations `savebirthimport`, `savedeathimport`, `updatebirthimport`, `updatedeathimport` | Birth or death import payload + `RequestInfo` | `200 OK` import statistics (`ImportBirthWrapper`) |
| E-Challan (`echallan/README.md`) | `POST` operations `_create`, `_search`, `_update`, `_count` | Challan request + `RequestInfo`, query filters | `200 OK` challan list or count; `400` `ErrorRes` |
| E-Challan Calc (`echallan/README.md`) | `POST http://localhost:8080/echallan-calculator/v1/_calculate` | Calculation criteria + `RequestInfo` | `200 OK` demand and calculated fees |
| Fire NOC Calc (`firenoc/firenoc-calculator/src/swagger.json`) | `POST https://api.example.com/firenoc-calculator/v1/_calculate` | Body `CalculationReq` | `200 OK` `CalculationRes`; `400` `ErrorRes` |
| Fire NOC Calc (`firenoc/firenoc-calculator/src/swagger.json`) | `POST https://api.example.com/firenoc-calculator/v1/_getbill` | Body `RequestInfo`, query `tenantId`, `applicationNumber` | `200 OK` `Bill`; `400` `ErrorRes` |
| Fire NOC Calc (`firenoc/firenoc-calculator/src/swagger.json`) | `POST https://api.example.com/firenoc-calculator/billingslab/_search` | Body `RequestInfo`, query `tenantId`, `isActive`, `fireNOCType`, `buildingUsageType`, `calculationType` | `200 OK` `BillingSlabRes`; `400` `ErrorRes` |
| Fire NOC Calc (`firenoc/firenoc-calculator/src/swagger.json`) | `POST https://api.example.com/firenoc-calculator/billingslab/_create` | Body `BillingSlabReq` | `201 Created` `BillingSlabRes`; `400` `ErrorRes` |
| Fire NOC Calc (`firenoc/firenoc-calculator/src/swagger.json`) | `POST https://api.example.com/firenoc-calculator/billingslab/_update` | Body `BillingSlabReq` | `200 OK` `BillingSlabRes`; `400` `ErrorRes` |

Additional OpenAPI contracts are cataloged in `docs/e-Challan-v1.0.0.yaml`, `docs/inbox.yml`, `docs/pgr-services.yml`, `docs/user-events.yml`, and `docs/water-sewerage-services.yaml`.

### 6.2 Kafka Messaging Topics
| Service | Direction | Topic Names |
| :--- | :--- | :--- |
| `birth-death-services` (`birth-death-services/README.md`) | Producer & Consumer | `save-birth-topic`, `update-birth-topic`, `save-death-topic`, `update-death-topic` |
| `echallan-services` (`echallan/README.md`) | Consumer | `save-challan`, `update-challan`, `egov.collection.payment-cancel` |
| `echallan-services` (`echallan/README.md`) | Producer | `save-challan`, `update-challan`, `egov.collection.payment-create`, `egov.core.notification.sms`, `persist-user-events-async` |

### 6.3 CLI & File Output Protocol (`utilities/zuul-kubernetes-discovery/main.go`)
- **Invocation**: standalone Go binary reading environment variables `OUTPUT_FILE_PATH` (required) and `NAMESPACE` (optional). Exits `0` on write completion; panics (non-zero exit with stack trace) on missing `OUTPUT_FILE_PATH`, Kubernetes API failure, or file output failure.
- **Output Format**: Spring Cloud Zuul properties file written to `OUTPUT_FILE_PATH`, emitting three lines per discovered `Route` (`path`, `stripPrefix=false`, and `url`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Birth Certificate Gating, Free-vs-Paid Download, and PDF Generation
1. **Citizen Live-Tenant Search Guard (`BirthController.search`)**: Inspects `requestInfoWrapper.getRequestInfo().getUserInfo().getType()`. If equal to `"CITIZEN"` (case-insensitive) and `liveCitizenTenantsList.contains(criteria.getTenantId())`, short-circuits and returns an empty `BirthResponse` with `HttpStatus.OK` without querying PostgreSQL.
2. **Metered Certificate Download Lifecycle (`birth-death-services/README.md`, `BirthRepository`)**:
   - First certificate download for a birth or death registration is free; subsequent downloads require fee calculation (`CalculationReq`), demand creation in `billing-service`, and payment settlement before issuing the `filestoreId`.
   - `BirthRepository.updateCounter(String birthDtlId, String tenantId)` increments the download counter per registration record.
   - `BirthController.getfilestoreid` looks up the paid or issued certificate request via `birthService.getBirthCertReqByConsumerCode` -> `BirthRepository.getBirthCertReqByConsumerCode` -> `BirthDtlAllQueryBuilder.getBirthCertReq`, returning `filestoreId` and `tenantId`.
3. **PDF Generation & Verification Link Construction (`BirthRepository.saveBirthCertPdf`)**:
   - Instantiates `SimpleDateFormat("dd-MM-yyyy")` for certificate dates.
   - For each `BirthCertificate` in `BirthPdfApplicationRequest`: resolves `stateLevelTenantId = centralInstanceUtil.getStateLevelTenant(cert.getTenantid())`, looks up `uiHost = config.getUiAppHostMap().get(stateLevelTenantId)`, and replaces `$id`, `$tenantId`, and `$regNo` in `config.getBirthCertLink()`.
   - Calls `BirthRepository.getShortenedUrl(url)` to shorten verification URLs and invokes `egov-pdf` and `pdf-services` to persist the rendered PDF, returning `EgovPdfResp`.

### 7.2 Parameterized Multi-Tenant SQL Building & Row Deduplication
`BirthDtlAllQueryBuilder` builds schema-isolated prepared statements dynamically across `getBirthCertReq`, `getBirtDtls`, `getBirtDtlsAll`, `searchApplications`, `getBirthCertMasterDtl`, and `addPaginationWrapper`:
- `addClauseIfRequired(List<Object> values, StringBuilder queryString)` checks whether `values` is empty; appends `" WHERE "` on the first predicate and `" AND "` on subsequent predicates to prevent SQL syntax errors and SQL injection.
- Every table reference uses the `{schema}` token, replaced at execution time with the tenant schema resolved by `MultiStateInstanceUtil`.
- `getBirthCertReq` selects `req.*` plus a correlated subquery `(select tenantid from {schema}.eg_birth_dtls dtl where req.birthdtlid=dtl.id)` from `{schema}.eg_birth_cert_request req`, filtering by `birthcertificateno=?`.
- All four `ResultSetExtractor` implementations (`BirthCertApplnRowMapper`, `BirthCertRowMapper`, `BirthDtlsAllRowMapper`, `BirthDtlsRowMapper`) scan `ResultSet` rows into a `LinkedHashMap<String, T>` keyed by `birthCertificateNo`, `id`, or `birthdtlid` respectively, preserving SQL ordering while collapsing one-to-many join rows into unique parent entities.

### 7.3 Bulk Excel Import Accounting (`ImportBirthWrapper`)
`ImportBirthWrapper` aggregates per-category failure telemetry during Apache POI batch imports:

```java
// Deterministic state machine from ImportBirthWrapper.java
void updateMaps(String error, EgBirthDtl record) {
  statsMap.put(error, statsMap.get(error) + 1);
  statsMapData.get(error).add(record);
  String marker = error.equalsIgnoreCase(BirthDeathConstants.EXCEL_DATA_ERROR)
      ? (record.getRejectReason() != null ? record.getRejectReason() : "")
      : String.valueOf(record.getExcelrowindex());
  errorRowMap.get(error).add(marker);
}

void finaliseStats(int total, int success) {
  int failed = statsMap.values().stream().mapToInt(Integer::intValue).sum();
  for (String key : keyList) {
    if (statsMap.get(key) == 0) {
      statsMap.remove(key); statsMapData.remove(key); errorRowMap.remove(key);
    }
  }
  statsMap.put("Total Records", total);
  statsMap.put("Sucessful Records", success); // exact historical key spelling
  statsMap.put("Failed Records", failed);
}
```

### 7.4 E-Challan & Fire NOC Billing Orchestration
- **E-Challan**: `_create` generates a unique `challanNo` via `egov-idgen`, emits `save-challan` to Kafka for relational persistence into `eg_echallan` and `eg_challan_address`, calls `echallan-calculator` (`_calculate`) and `billing-service` for demand creation, and emits SMS and user-event notifications. Incoming payment events (`egov.collection.payment-create` and `egov.collection.payment-cancel`) transition `applicationStatus` and synchronize `receiptnumber` and `filestoreid`.
- **Fire NOC Calculator**: `_calculate` loads matching active `BillingSlab` definitions by `tenantId`, `fireNOCType` (`NEW` or `PROVISIONAL`), and `buildingUsageType`, applies the slab strategy (`SINGLESLAB`, `MULTISLAB`, or `FLAT`), computes `totalAmount`, `penalty`, `exemption`, and `rebate`, and creates demands. `_getbill` recalculates any time-based penalties onto the demand before generating the payable `Bill`.

### 7.5 Kubernetes-to-Zuul Route Generation Algorithm
`utilities/zuul-kubernetes-discovery/main.go` performs a deterministic cluster scan and template render:

```go
// Core discovery logic from utilities/zuul-kubernetes-discovery/main.go
annotationKey := "zuul" + "/" + "route-path"
routes := []Route{}
for _, svc := range serviceList.Items {
    if svc.Annotations != nil {
        if val, ok := svc.Annotations[annotationKey]; ok {
            url := fmt.Sprintf("http://%s.%s:%d/",
                svc.Name, svc.Namespace, svc.Spec.Ports[0].Port)
            routes = append(routes, Route{Path: val, ServiceURL: url})
        }
    }
}
// For each route, renders to OUTPUT_FILE_PATH:
//   zuul.routes.<Path>.path=/<Path>/**
//   zuul.routes.<Path>.stripPrefix=false
//   zuul.routes.<Path>.url=<ServiceURL>
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Keys and Environment Variables
| Component | Key or Environment Variable | Requirement & Semantics |
| :--- | :--- | :--- |
| `zuul-kubernetes-discovery` | `OUTPUT_FILE_PATH` | Required; destination path for generated Zuul properties file (`log.Panicln` if unset) |
| `zuul-kubernetes-discovery` | `NAMESPACE` | Optional; Kubernetes namespace filter; empty value queries cluster-wide |
| `birth-death-services` | `timeZone` (`@Value`) | Sets JVM default timezone and `MappingJackson2HttpMessageConverter` timezone |
| `birth-death-services` | `liveCitizenTenantsList` | List of tenant IDs where citizen calls to `_search` return empty `BirthResponse` |
| `birth-death-services` | `uiAppHostMap`, `birthCertLink` | State-level tenant to UI base URL map and verification link template (`$id`, `$tenantId`, `$regNo`) |
| `birth-death-services` | `persister.save.birth.topic`, `persister.update.birth.topic`, `persister.save.death.topic`, `persister.update.death.topic` | Default Kafka topics: `save-birth-topic`, `update-birth-topic`, `save-death-topic`, `update-death-topic` |
| `echallan` | Spring Boot application properties | PostgreSQL datasource, Flyway migrations, tenant settings, filestore, billing, calculator, MDMS, Kafka, IDGen, and notification endpoints |

### 8.2 Error Taxonomy and Edge Cases
- **HTTP & Validation Errors**: Domain APIs return HTTP `400` with DIGIT `ErrorRes` for malformed inputs, missing `tenantId`, invalid `fireNOCType` or `calculationType`, or missing both `fireNOC` and `applicationNumber` in Fire NOC `CalulationCriteria`.
- **Lenient JSON & Enum Deserialization**: `BirthDeathApplication` disables `FAIL_ON_UNKNOWN_PROPERTIES` and enables `ACCEPT_CASE_INSENSITIVE_PROPERTIES` (plus `ACCEPT_SINGLE_VALUE_AS_ARRAY` on `objectMapperBnd`). `BirthCertificate.StatusEnum.fromValue` and `SearchCriteria.SourceEnum.fromValue` return `null` on unrecognized enum text rather than throwing.
- **Spelling & Null-Safety Quirks to Preserve**:
  - Class name `CalulationCriteria` (both in `birth-death-services` and `firenoc-calculator` Swagger) omits the second `c`.
  - `ImportBirthWrapper.finaliseStats` emits `"Sucessful Records"` (single `c`) in `statsMap`; `updateMaps` coalesces `null` `rejectReason` to `""`.
- **Discovery Edge Case**: `getZuulRoutes` directly indexes `s.Spec.Ports[0].Port`; any annotated Kubernetes Service with an empty `Spec.Ports` slice triggers a runtime slice-bounds panic. Every error in `utilities/zuul-kubernetes-discovery/main.go` fails fast via `panic` or `log.Panicln`.

### 8.3 Packaging and Deployment
- Each Java microservice builds a repackaged Spring Boot executable JAR via `spring-boot-maven-plugin` (excluding `lombok` and `spring-boot-devtools`).
- `echallan/echallan-calculator/Dockerfile` uses Amazon Corretto 17 Alpine 3.19, copies the built JAR and startup shell script, marks the script executable, and runs it as `CMD`. Note the version mismatch between `echallan/echallan-calculator/pom.xml` (`1.1.0-SNAPSHOT`), `echallan/README.md` (`1.1.2-SNAPSHOT`), and the `0.0.1-SNAPSHOT` JAR name in `echallan/echallan-calculator/Dockerfile`; reimplementations should unify artifact naming via Maven build arguments and multi-stage Docker builds to avoid ~1.0 GB build-layer bloat noted in the Dockerfile comments.
- CI pipelines are orchestrated by `Jenkinsfile` and `utilities/Jenkinsfile`, with repository ownership in `CODEOWNERS` and `utilities/CODEOWNERS`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Test Commands
Execute Maven commands inside each service directory containing a `pom.xml` (`birth-death-services/pom.xml`, `echallan/echallan-calculator/pom.xml`), and Go commands inside the discovery utility directory (`utilities/zuul-kubernetes-discovery/main.go`):

```bash
# Build and test a Spring Boot 3.2.2 Java 17 microservice (run inside module directory)
mvn clean package
mvn test

# Build the Kubernetes Zuul route discovery binary (run inside discovery module directory)
go build -o zuul-kubernetes-discovery main.go
OUTPUT_FILE_PATH=/tmp/zuul-routes.properties NAMESPACE=egov ./zuul-kubernetes-discovery
```

### 9.2 Ordered Reimplementation Roadmap
1. **Core Platform & Contracts**: Stand up PostgreSQL 9.6+, Apache Kafka, and contract-compatible DIGIT Core dependencies (`billing-service`, `egov-mdms-service`, `egov-idgen`, `egov-user`, `egov-localization`, `egov-enc-service`, filestore, and `egov-pdf`), adopting `RequestInfo`, `ResponseInfo`, and `ErrorRes` envelopes plus multi-tenant `{schema}` isolation.
2. **Gateway Discovery Utility**: Reimplement `utilities/zuul-kubernetes-discovery/main.go` (`getKubeConnection`, `listAllServices`, `getZuulRoutes`, `writeTemplate`) with a guard for empty `Spec.Ports` slices and unit tests verifying template rendering.
3. **Birth & Death Service**: Implement `BirthDeathApplication` Jackson and timezone configuration, Flyway migrations for `eg_birth_dtls` and `eg_birth_cert_request`, `BirthDtlAllQueryBuilder` with `addClauseIfRequired` and pagination, the four `LinkedHashMap`-backed `ResultSetExtractor` row mappers, `BirthController` endpoints with citizen live-tenant gating, `ImportBirthWrapper` batch stats, Kafka producers and consumers, and `BirthRepository` PDF and URL-shortening integration.
4. **E-Challan & Fire NOC Calculators**: Implement `eg_echallan` and `eg_challan_address` Flyway migrations, E-Challan CRUD plus Kafka payment-create and payment-cancel consumers, and Fire NOC `BillingSlab` CRUD plus `SINGLESLAB`, `MULTISLAB`, and `FLAT` fee and penalty calculation endpoints matching `firenoc/firenoc-calculator/src/swagger.json`.
5. **Remaining Municipal Modules & Frontend**: Replicate the paired `*-services` and `*-calculator` pattern for Property Tax, Trade License, Water, Sewerage, OBPAS, PGR, and Financial Module System (`Designation` masters and voucher consumers), then connect Micro-UI modules (such as DSS `Overview.js`).

### Grounded Source Provenance
- **Files Inspected**: `.coderabbit.yaml`, `.gitignore`, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `Jenkinsfile`, `LICENSE`, `README.md`, `birth-death-services/CHANGELOG.md`, `birth-death-services/LOCALSETUP.md`, `birth-death-services/README.md`, `birth-death-services/pom.xml`, `birth-death-services/src/main/java/org/bel/birthdeath/BirthDeathApplication.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/calculation/Calculation.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/calculation/CalculationReq.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/calculation/CalculationRes.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/calculation/CalulationCriteria.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertAppln.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertApplnResponse.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertRequest.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertResponse.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/certmodel/BirthCertificate.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/controller/BirthController.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/EgBirthDtl.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/EgBirthFatherInfo.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/EgBirthMotherInfo.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/EgBirthPermaddr.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/EgBirthPresentaddr.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/ImportBirthWrapper.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/model/SearchCriteria.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/BirthRepository.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/builder/BirthDtlAllQueryBuilder.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/rowmapper/BirthCertApplnRowMapper.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/rowmapper/BirthCertRowMapper.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/rowmapper/BirthDtlsAllRowMapper.java`, `birth-death-services/src/main/java/org/bel/birthdeath/birth/repository/rowmapper/BirthDtlsRowMapper.java`, `docs/e-Challan-v1.0.0.yaml`, `docs/inbox.yml`, `docs/pgr-services.yml`, `docs/user-events.yml`, `docs/water-sewerage-services.yaml`, `echallan/README.md`, `echallan/echallan-calculator/Dockerfile`, `echallan/echallan-calculator/README.md`, `echallan/echallan-calculator/pom.xml`, `echallan/echallan-services/README.md`, `financial-module-system/README.md`, `financial-module-system/egf-instrument/README.md`, `financial-module-system/egf-master/README.md`, `financial-module-system/egf-master/src/main/java/org/egov/common/domain/model/Designation.java`, `financial-module-system/egf-master/src/main/java/org/egov/common/web/contract/DesignationContract.java`, `financial-module-system/finance-collections-voucher-consumer/README.md`, `financial-module-system/finance/README.md`, `financial-module-system/finance/egov/egov-commons/src/main/java/org/egov/pims/commons/Designation.java`, `financial-module-system/finance/egov/egov-commons/src/main/java/org/egov/pims/commons/DesignationAdaptor.java`, `financial-module-system/finance/egov/egov-eis/src/main/java/org/egov/eis/repository/DesignationCustomRepository.java`, `financial-module-system/finance/egov/egov-eisweb/src/main/webapp/resources/js/app/designation.js`, `firenoc/README.md`, `firenoc/firenoc-calculator/README.md`, `firenoc/firenoc-calculator/src/swagger.json`, `firenoc/firenoc-services/README.md`, `frontend/README.md`, `frontend/micro-ui/README.md`, `frontend/micro-ui/web/micro-ui-internals/packages/modules/dss/src/pages/Overview.js`, `frontend/mono-ui/README.md`, `online-building-plan-approval-system/README.md`, `online-building-plan-approval-system/bpa-calculator/README.md`, `online-building-plan-approval-system/bpa-services/README.md`, `online-building-plan-approval-system/land-services/README.md`, `online-building-plan-approval-system/noc-services/README.md`, `property-tax/README.md`, `property-tax/property-services/README.md`, `property-tax/pt-services-v2/README.md`, `public-grievance-redressal/README.md`, `public-grievance-redressal/pgr-services/README.md`, `public-grievance-redressal/rainmaker-pgr/README.md`, `public-grievance-redressal/turn-io-adapter/README.md`, `sewerage-connection/README.md`, `sewerage-connection/sw-calculator/README.MD`, `sewerage-connection/sw-services/README.MD`, `tradelicense/README.md`, `tradelicense/tl-calculator/README.md`, `tradelicense/tl-services/README.md`, `utilities/.gitignore`, `utilities/CODEOWNERS`, `utilities/Jenkinsfile`, `utilities/LICENSE`, `utilities/README.md`, `utilities/android-studio-bluetooth-printer/README.md`, `utilities/egov-custom-consumer/README.md`, `utilities/egov-pdf/README.md`, `utilities/egov-searcher/README.md`, `utilities/egov-survey-services/README.md`, `utilities/report/README.md`, `utilities/zuul-kubernetes-discovery/main.go`, `water-connection/README.md`, `water-connection/ws-calculator/README.MD`, `water-connection/ws-services/README.MD`.
- **Symbols Grounded**: `Route`, `getKubeConnection`, `listAllServices`, `getZuulRoutes`, `writeTemplate`, `main`, `BirthDeathApplication`, `BirthDeathApplication.main`, `BirthDeathApplication.objectMapperBnd`, `BirthDeathApplication.jacksonConverter`, `BirthDeathApplication.initialize`, `Calculation`, `CalculationReq`, `CalculationRes`, `CalulationCriteria`, `BirthCertAppln`, `BirthCertApplnResponse`, `BirthCertRequest`, `BirthCertResponse`, `BirthCertificate`, `BirthCertificate.StatusEnum`, `BirthCertificate.StatusEnum.toString`, `BirthCertificate.StatusEnum.fromValue`, `BirthController`, `BirthController.loadTenants`, `BirthController.search`, `BirthController.plainSearch`, `BirthController.download`, `BirthController.getfilestoreid`, `BirthController.searchApplications`, `BirthController.viewCertificateData`, `BirthController.viewfullCertMasterData`, `EgBirthDtl`, `EgBirthFatherInfo`, `EgBirthMotherInfo`, `EgBirthPermaddr`, `EgBirthPresentaddr`, `ImportBirthWrapper`, `ImportBirthWrapper.updateMaps`, `ImportBirthWrapper.finaliseStats`, `SearchCriteria`, `SearchCriteria.SourceEnum`, `SearchCriteria.SourceEnum.toString`, `SearchCriteria.SourceEnum.fromValue`, `BirthRepository`, `BirthRepository.getBirthDtls`, `BirthRepository.getBirthCertificateForPlainSearch`, `BirthRepository.getBirthDtlById`, `BirthRepository.save`, `BirthRepository.saveBirthCertPdf`, `BirthRepository.getBirthDtlsAll`, `BirthRepository.getBirthCertReqByConsumerCode`, `BirthRepository.updateCounter`, `BirthRepository.searchApplications`, `BirthRepository.update`, `BirthRepository.getShortenedUrl`, `BirthRepository.viewCertificateData`, `BirthRepository.viewfullCertMasterData`, `BirthDtlAllQueryBuilder`, `BirthDtlAllQueryBuilder.addClauseIfRequired`, `BirthDtlAllQueryBuilder.getBirthCertReq`, `BirthDtlAllQueryBuilder.getBirtDtlsAll`, `BirthDtlAllQueryBuilder.searchApplications`, `BirthDtlAllQueryBuilder.getBirtDtls`, `BirthDtlAllQueryBuilder.getBirthCertMasterDtl`, `BirthDtlAllQueryBuilder.addPaginationWrapper`, `BirthCertApplnRowMapper`, `BirthCertRowMapper`, `BirthDtlsAllRowMapper`, `BirthDtlsRowMapper`, and `extractData`.