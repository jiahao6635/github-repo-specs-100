# Fztbu-CS/edu-management — Reimplementation Specification

- **Rank**: 102
- **Repository**: `Fztbu-CS/edu-management`
- **URL**: https://github.com/Fztbu-CS/edu-management
- **Commit / Snapshot**: `d3fd80e24a6b779bdcb6960aa5abe585f79029a2` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`Fztbu-CS/edu-management` (`cn.iocoder.cloud:yudao`, MIT license) is a multi-module Spring Cloud Alibaba microservice enterprise platform derived from `yudao-cloud` and `ruoyi-vue-pro`. Across 8,444 repository files (6,824 Java sources, 49 SQL scripts, and 19 Dockerfiles totaling 31.19 MB of effective code), it delivers a unified backend, edge gateway, and multi-client administration suite supporting dynamic RBAC menus and button-level permissions, transparent SaaS multi-tenancy, data permissions, OAuth2 token and SSO authentication, Flowable workflow execution, distributed job scheduling, centralized API telemetry, payment processing, cloud object storage, code generation, reporting, and eleven vertical domain modules (mall, CRM, ERP, WMS, MES, HRM, FMS, PMS, IM, IoT, and WeChat MP), alongside a standalone LiveKit WebRTC signaling PoC (`script/livekit-poc/README.md`).

**Scope and Non-Goals**: The `master` branch targets Java 8 (`1.8`) and Spring Boot `2.7.18`. Spring AI LLM integration (`yudao-module-ai/pom.xml`) is explicitly disabled in `pom.xml` because it requires JDK 17 (supported on upstream `master-jdk17`, alongside `master-jdk25` for Spring Boot 4.x). The LiveKit setup in `script/livekit-poc/README.md` is strictly a zero-phase PoC with hardcoded development credentials and is non-production by design.

## 2. Tech Stack, Runtime, and Dependencies

The backend compiles against JDK 8 (`maven.compiler.source=1.8`, `maven.compiler.target=1.8`, `UTF-8` encoding) using a Maven reactor (`pom.xml`) backed by a centralized BOM (`yudao-dependencies/pom.xml`) at revision `2026.08-jdk8-SNAPSHOT`.

| Layer | Dependency or Tool | Exact Version | Source Manifest |
| :--- | :--- | :--- | :--- |
| Core Framework | Spring Boot | `2.7.18` | `pom.xml`, `yudao-dependencies/pom.xml` |
| Core Framework | Spring Framework | `5.3.39` | `yudao-dependencies/pom.xml` |
| Security | Spring Security | `5.8.16` | `yudao-dependencies/pom.xml` |
| Microservices | Spring Cloud | `2021.0.9` | `yudao-dependencies/pom.xml` |
| Cloud Alibaba | Spring Cloud Alibaba | `2021.0.6.2` | `yudao-dependencies/pom.xml` |
| Web & OpenAPI | Servlet API (`servlet.versoin`), SpringDoc, Knife4j | `2.5`, `1.8.0`, `4.5.0` | `yudao-dependencies/pom.xml` |
| Persistence | Druid, MyBatis, MyBatis Plus, MyBatis Plus Join | `1.2.28`, `3.5.19`, `3.5.17`, `1.5.9` | `yudao-dependencies/pom.xml` |
| Data Utilities | `dynamic-datasource`, `easy-trans` | `4.5.0`, `2.3.6` | `yudao-dependencies/pom.xml` |
| Build & Codegen | `maven-compiler-plugin`, `maven-surefire-plugin`, `flatten-maven-plugin` | `3.14.0`, `3.5.3`, `1.7.2` (`1.6.0` in BOM) | `pom.xml`, `yudao-dependencies/pom.xml` |
| Processors | `lombok`, `mapstruct-processor`, `lombok-mapstruct-binding` | `1.18.32`, `1.6.3`, `0.2.0` | `pom.xml` |

Platform middleware declared in `README.md`, `sql/dm/quartz.sql`, and `core_modules` comprises Nacos (registry and configuration), Spring Cloud Gateway, OpenFeign, Sentinel, Seata, Redis and Redisson, Flowable, Liquibase, Quartz, XXL-Job, Spring WebSocket, pluggable message brokers (Spring Event, Redis, RabbitMQ, Kafka, RocketMQ), and multi-RDBMS targets (MySQL, Oracle, PostgreSQL, SQL Server, MariaDB, Dameng DM8, TiDB, and DB2 per `sql/db2/README.md`). Frontend clients target Vue 3 (`yudao-ui/yudao-ui-admin-vben/README.md`) and cross-platform uni-app (`yudao-ui/yudao-ui-admin-uniapp/README.md`).

## 3. Architecture, Directory Layout, and Module Structure

The platform separates shared contracts, edge routing, runnable service hosts, vertical business domains, database compatibility patches, and UI clients into an acyclic Maven dependency graph rooted in `pom.xml`. Every business service consumes shared OpenFeign contracts and DTOs from `yudao-framework/pom.xml` without circular module dependencies.

| Architectural Tier | Exact Repository Paths | Responsibility |
| :--- | :--- | :--- |
| Root Build & BOM | `pom.xml`, `yudao-dependencies/pom.xml`, `lombok.config`, `.gitignore`, `LICENSE` | Multi-module reactor, CI-friendly `${revision}` flattening, pinned BOM versions, compiler processor ordering, repository mirrors. |
| Edge Gateway | `yudao-gateway/pom.xml`, `yudao-gateway/Dockerfile` | Spring Cloud Gateway ingress router, service discovery routing, and container image build. |
| Shared Framework | `yudao-framework/pom.xml`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/package-info.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/package-info.java` | Cross-cutting Spring Boot starters, `CommonResult` response wrapper, `RpcConstants`, `UserTypeEnum`, `@InEnum` validation, and common OpenFeign RPC APIs and DTOs. |
| Main Server Host | `yudao-server/pom.xml`, `yudao-server/Dockerfile` | Primary runnable backend assembly and container image definition. |
| Core Services | `yudao-module-system/pom.xml`, `yudao-module-infra/pom.xml`, `yudao-module-member/pom.xml`, `yudao-module-bpm/pom.xml`, `yudao-module-pay/pom.xml`, `yudao-module-report/pom.xml`, `yudao-module-mp/pom.xml` | RBAC, multi-tenancy, OAuth2 tokens, dictionaries, operation logs, API access and error logging, code generation, file storage, member center, Flowable BPM, payments, report designer, WeChat MP. |
| Vertical Domains | `yudao-module-mall/pom.xml`, `yudao-module-erp/pom.xml`, `yudao-module-crm/pom.xml`, `yudao-module-iot/pom.xml`, `yudao-module-mes/pom.xml`, `yudao-module-wms/pom.xml`, `yudao-module-im/pom.xml`, `yudao-module-hrm/pom.xml`, `yudao-module-fms/pom.xml`, `yudao-module-pms/pom.xml`, `yudao-module-ai/pom.xml` | Pluggable domain microservices (`yudao-module-ai/pom.xml` commented out in `pom.xml` on JDK 8). |
| DM8 Patches & SQL | `sql/dm/ruoyi-vue-pro-dm8.sql`, `sql/dm/quartz.sql`, `sql/dm/flowable-patch/src/main/java/liquibase/database/core/DmDatabase.java`, `sql/dm/flowable-patch/src/main/java/liquibase/datatype/core/BooleanType.java`, `sql/dm/flowable-patch/src/main/java/org/flowable/common/engine/impl/AbstractEngineConfiguration.java`, `sql/db2/README.md`, `sql/tools/README.md` | Dameng DM8 application and Quartz DDL, Liquibase DM8 dialect and boolean mapper overrides, Flowable engine bootstrap patch, and DB2 plus transfer tooling guides. |
| Frontends & PoC | `yudao-ui/yudao-ui-admin-vben/README.md`, `yudao-ui/yudao-ui-admin-uniapp/README.md`, `script/livekit-poc/README.md`, `README.md`, `.gitee/ISSUE_TEMPLATE.zh-CN.md` | Vue 3 Vben admin client, uni-app mobile client, LiveKit WebRTC PoC guide, and repository documentation. |

## 4. Entry Points and Execution Flow

The repository exposes five operational entry surfaces:

1. **Build Orchestration (`pom.xml`)**: Invokes `flatten-maven-plugin` during `process-resources`, compiles all 21 active modules via `maven-compiler-plugin` with ordered annotation processors, and runs JUnit 5 suites via `maven-surefire-plugin`.
2. **HTTP and WebSocket Edge (`yudao-gateway/pom.xml`, `yudao-gateway/Dockerfile`)**: Terminates requests from web (`yudao-ui/yudao-ui-admin-vben/README.md`) and mobile (`yudao-ui/yudao-ui-admin-uniapp/README.md`) clients and dispatches via Nacos service discovery to downstream Spring Cloud services.
3. **Service Hosts and Feign RPCs (`yudao-server/pom.xml`, `yudao-module-system/pom.xml`, `yudao-module-infra/pom.xml`)**: Expose domain REST controllers and internal OpenFeign endpoints declared in `OAuth2TokenCommonApi`, `DictDataCommonApi`, `OperateLogCommonApi`, `ApiAccessLogCommonApi`, and `ApiErrorLogCommonApi`.
4. **Workflow and Migration Bootstrap (`AbstractEngineConfiguration`, `DmDatabase`, `BooleanType`)**: On engine startup, Flowable initializes its JDBC `DataSource`, detects the RDBMS vendor, runs Liquibase schema migrations using the patched `DmDatabase` and `BooleanType` SPI classes, builds the command interceptor chain, and constructs its MyBatis `SqlSessionFactory`.
5. **WebRTC Signaling PoC (`script/livekit-poc/README.md`)**: Starts a self-hosted LiveKit Server container listening on ports `7880`, `7881`, and `7882` (UDP) for browser media verification.

```text
Client (Vben or uni-app)
  -> yudao-gateway (Nacos routing, rate limiting)
  -> Target Service Controller (yudao-server or yudao-module-*)
     |-- Token verification -> OAuth2TokenCommonApi.checkAccessToken (RpcConstants.SYSTEM_NAME)
     |-- Dict lookup        -> DictDataCommonApi.getDictDataList    (RpcConstants.SYSTEM_NAME)
     |-- Domain execution   -> MyBatis Plus + Dynamic Datasource + Flowable / Quartz
     |-- Audit emission     -> OperateLogCommonApi.createOperateLogAsync   (@Async)
     |-- Access telemetry   -> ApiAccessLogCommonApi.createApiAccessLogAsync (@Async -> infra_api_access_log)
     +-- Error telemetry    -> ApiErrorLogCommonApi.createApiErrorLogAsync   (@Async)
```

## 5. Core Data Models, Schemas, and State

### 5.1 Multi-Tenant Audit and Access Log Schema

All business tables follow a consistent base-column invariant exemplified by `infra_api_access_log` in `sql/dm/ruoyi-vue-pro-dm8.sql`: auto-increment primary key (`IDENTITY` on DM8), audit metadata (`creator`, `create_time`, `updater`, `update_time`), soft-delete bit (`deleted`, default `'0'`), and SaaS tenant discriminator (`tenant_id`, default `0`).

```sql
CREATE TABLE infra_api_access_log (
    id bigint NOT NULL PRIMARY KEY IDENTITY,
    trace_id varchar(64 char) DEFAULT '' NULL,
    user_id bigint DEFAULT 0 NOT NULL,
    user_type smallint DEFAULT 0 NOT NULL,
    application_name varchar(50 char) NOT NULL,
    request_method varchar(16 char) DEFAULT '' NULL,
    request_url varchar(255 char) DEFAULT '' NULL,
    request_params text NULL,
    response_body text NULL,
    user_ip varchar(50 char) NOT NULL,
    user_agent varchar(512 char) NOT NULL,
    operate_module varchar(50 char) DEFAULT NULL NULL,
    operate_name varchar(50 char) DEFAULT NULL NULL,
    operate_type smallint DEFAULT 0 NULL,
    begin_time datetime NOT NULL,
    end_time datetime NOT NULL,
    duration int NOT NULL,
    result_code int DEFAULT 0 NOT NULL,
    result_msg varchar(512 char) DEFAULT '' NULL,
    creator varchar(64 char) DEFAULT '' NULL, create_time datetime DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updater varchar(64 char) DEFAULT '' NULL, update_time datetime DEFAULT CURRENT_TIMESTAMP NOT NULL,
    deleted bit DEFAULT '0' NOT NULL, tenant_id bigint DEFAULT 0 NOT NULL
);
CREATE INDEX idx_infra_api_access_log_01 ON infra_api_access_log (create_time);
```

### 5.2 Quartz Clustered Scheduler Schema (`sql/dm/quartz.sql`)

Quartz persists jobs, triggers, calendars, locks, and cluster heartbeats across 11 tables partitioned by `SCHED_NAME VARCHAR2(120) NOT NULL` and indexed by 20 composite indexes.

| Table | Primary Key | Foreign Key & Core State Columns |
| :--- | :--- | :--- |
| `qrtz_job_details` | `(SCHED_NAME, JOB_NAME, JOB_GROUP)` | `JOB_CLASS_NAME`, `IS_DURABLE`, `IS_NONCONCURRENT`, `IS_UPDATE_DATA`, `REQUESTS_RECOVERY` (`VARCHAR2(1)`), `JOB_DATA BLOB`. |
| `qrtz_triggers` | `(SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP)` | FK `qrtz_job_details`; `NEXT_FIRE_TIME`, `PREV_FIRE_TIME`, `START_TIME`, `END_TIME` (`NUMBER(19)`), `PRIORITY`, `TRIGGER_STATE VARCHAR2(16)`, `TRIGGER_TYPE VARCHAR2(8)`, `MISFIRE_INSTR NUMBER(2)`, `CALENDAR_NAME`, `JOB_DATA BLOB`. |
| `qrtz_simple_triggers` | `(SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP)` | FK `qrtz_triggers`; `REPEAT_COUNT NUMBER(7)`, `REPEAT_INTERVAL NUMBER(12)`, `TIMES_TRIGGERED NUMBER(10)`. |
| `qrtz_cron_triggers` | `(SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP)` | FK `qrtz_triggers`; `CRON_EXPRESSION VARCHAR2(120)`, `TIME_ZONE_ID VARCHAR2(80)`. |
| `qrtz_simprop_triggers` | `(SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP)` | FK `qrtz_triggers`; `STR_PROP_1..3`, `INT_PROP_1..2`, `LONG_PROP_1..2`, `DEC_PROP_1..2 NUMERIC(13,4)`, `BOOL_PROP_1..2`, `TIME_ZONE_ID`. |
| `qrtz_blob_triggers` | `(SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP)` | FK `qrtz_triggers`; `BLOB_DATA BLOB`. |
| `qrtz_calendars` | `(SCHED_NAME, CALENDAR_NAME)` | `CALENDAR BLOB NOT NULL`. |
| `qrtz_paused_trigger_grps` | `(SCHED_NAME, TRIGGER_GROUP)` | Marks paused trigger groups without mutating individual trigger metadata. |
| `qrtz_fired_triggers` | `(SCHED_NAME, ENTRY_ID)` | Active execution rows: `INSTANCE_NAME`, `FIRED_TIME`, `SCHED_TIME`, `PRIORITY`, `STATE`, `JOB_NAME`, `JOB_GROUP`, `IS_NONCONCURRENT`, `REQUESTS_RECOVERY`. |
| `qrtz_scheduler_state` | `(SCHED_NAME, INSTANCE_NAME)` | Cluster liveness: `LAST_CHECKIN_TIME NUMBER(19)`, `CHECKIN_INTERVAL NUMBER(13)`. |
| `qrtz_locks` | `(SCHED_NAME, LOCK_NAME)` | Row-level pessimistic locks (`VARCHAR2(40)`) serializing trigger acquisition across cluster nodes. |

The 20 indexes optimize recovery (`idx_qrtz_j_req_recovery`, `idx_qrtz_ft_inst_job_req_rcvry`), fire-time polling (`idx_qrtz_t_next_fire_time`, `idx_qrtz_t_nft_st`), trigger state filters (`idx_qrtz_t_state`, `idx_qrtz_t_n_state`, `idx_qrtz_t_n_g_state`), and misfire sweeps (`idx_qrtz_t_nft_misfire`, `idx_qrtz_t_nft_st_misfire`, `idx_qrtz_t_nft_st_misfire_grp`).

### 5.3 Shared RPC Data Transfer Objects

All inter-service RPC responses wrap payloads in `CommonResult<T>`, which provides `.checkError()` to enforce success invariants.

| DTO Symbol | Defining Path | Annotations & Key Contracts |
| :--- | :--- | :--- |
| `ApiAccessLogCreateReqDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiAccessLogCreateReqDTO.java` | `@Data`; uses `@NotNull` and `LocalDateTime`; maps onto `infra_api_access_log` fields. |
| `ApiErrorLogCreateReqDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiErrorLogCreateReqDTO.java` | `@Schema`, `@Data`; uses `@NotNull` and `LocalDateTime`; captures exception telemetry. |
| `DictDataRespDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/dto/DictDataRespDTO.java` | `@Schema`, `@Data`; transfers dictionary entries per `dictType`. |
| `OperateLogCreateReqDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/dto/OperateLogCreateReqDTO.java` | `@Schema`, `@Data`; enforces non-empty constraints via `@NotEmpty`. |
| `OAuth2AccessTokenCreateReqDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCreateReqDTO.java` | `@Schema`, `@Data`, `Serializable`; validates user discriminator via `@InEnum` against `UserTypeEnum`. |
| `OAuth2AccessTokenRespDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenRespDTO.java` | `@Schema`, `@Data`, `Serializable`; carries issued access token and `LocalDateTime` expiry. |
| `OAuth2AccessTokenCheckRespDTO` | `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCheckRespDTO.java` | `@Schema`, `@Data`, `Serializable`; returns verified identity, tenant, and `LocalDateTime` validity metadata. |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 Internal OpenFeign RPC Contracts

Each Feign interface defines a `PREFIX` route constant combined with single-segment Spring MVC mapping suffixes and targets a logical Nacos service name from `RpcConstants`.

| Feign Interface & File Path | Service (`primary`) | HTTP Method & Suffix | Method Signature & Return Type |
| :--- | :--- | :--- | :--- |
| `ApiAccessLogCommonApi` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiAccessLogCommonApi.java`) | `RpcConstants.INFRA_NAME` (`true`) | `POST` `PREFIX` + `create` | `createApiAccessLog(@Valid @RequestBody ApiAccessLogCreateReqDTO)` -> `CommonResult<Boolean>`; async wrapper `createApiAccessLogAsync(ApiAccessLogCreateReqDTO)` |
| `ApiErrorLogCommonApi` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiErrorLogCommonApi.java`) | `RpcConstants.INFRA_NAME` (`true`) | `POST` `PREFIX` + `create` | `createApiErrorLog(@Valid @RequestBody ApiErrorLogCreateReqDTO)` -> `CommonResult<Boolean>`; async wrapper `createApiErrorLogAsync(ApiErrorLogCreateReqDTO)` |
| `DictDataCommonApi` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/DictDataCommonApi.java`) | `RpcConstants.SYSTEM_NAME` (`false`) | `GET` `PREFIX` + `list` | `getDictDataList` (query param `dictType`) -> `CommonResult` of `DictDataRespDTO` list |
| `OperateLogCommonApi` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/OperateLogCommonApi.java`) | `RpcConstants.SYSTEM_NAME` (`false`) | `POST` `PREFIX` + `create` | `createOperateLog(@Valid @RequestBody OperateLogCreateReqDTO)` -> `CommonResult<Boolean>`; async wrapper `createOperateLogAsync(OperateLogCreateReqDTO)` |
| `OAuth2TokenCommonApi` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/OAuth2TokenCommonApi.java`) | `RpcConstants.SYSTEM_NAME` (`true`) | `POST` `PREFIX` + `create` | `createAccessToken(@Valid @RequestBody OAuth2AccessTokenCreateReqDTO)` -> `CommonResult<OAuth2AccessTokenRespDTO>` |
| `OAuth2TokenCommonApi` (same file) | `RpcConstants.SYSTEM_NAME` (`true`) | `GET` `PREFIX` + `check` | `checkAccessToken` (param `accessToken`) -> `CommonResult<OAuth2AccessTokenCheckRespDTO>` |
| `OAuth2TokenCommonApi` (same file) | `RpcConstants.SYSTEM_NAME` (`true`) | `DELETE` `PREFIX` + `remove` | `removeAccessToken` (param `accessToken`) -> `CommonResult<OAuth2AccessTokenRespDTO>` |
| `OAuth2TokenCommonApi` (same file) | `RpcConstants.SYSTEM_NAME` (`true`) | `DELETE` `PREFIX` + `remove-by-user` | `removeAccessToken` (params `userId`, user type) -> revokes all user tokens |
| `OAuth2TokenCommonApi` (same file) | `RpcConstants.SYSTEM_NAME` (`true`) | `PUT` `PREFIX` + `refresh` | `refreshAccessToken` (params `refreshToken`, client ID) -> rotates access token |

```java
@FeignClient(name = RpcConstants.INFRA_NAME)
@Tag(name = "RPC Service - API Access Log")
public interface ApiAccessLogCommonApi {
    @PostMapping(PREFIX + "/create")
    CommonResult<Boolean> createApiAccessLog(@Valid @RequestBody ApiAccessLogCreateReqDTO createDTO);

    @Async
    default void createApiAccessLogAsync(ApiAccessLogCreateReqDTO createDTO) {
        createApiAccessLog(createDTO).checkError();
    }
}
```

### 6.2 LiveKit WebRTC PoC Network Protocol (`script/livekit-poc/README.md`)

| Port | Transport | Protocol Role |
| :--- | :--- | :--- |
| `7880` | TCP | HTTP and WebSocket signaling endpoint |
| `7881` | TCP | WebRTC TCP media fallback |
| `7882` | UDP | WebRTC real-time media transport |

Authentication uses API key `devkey` via `LIVEKIT_KEYS` (minimum 32-character secret), producing browser join URLs targeting `https://meet.livekit.io` for two-peer media verification.

### 6.3 Maven CLI Build Interface (`pom.xml`)

Standard Maven lifecycle invocations drive the reactor: `mvn clean` removes flattened POM artifacts (`flatten.clean`); `mvn process-resources` runs `flatten-maven-plugin` (`flattenMode=oss`, `updatePomFile=true`); `mvn test-compile` executes the four-stage annotation processor pipeline; `mvn test` executes JUnit 5 tests under `maven-surefire-plugin` `3.5.3`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Flowable Engine Bootstrap and Command Chain (`AbstractEngineConfiguration`)

`AbstractEngineConfiguration` (`sql/dm/flowable-patch/src/main/java/org/flowable/common/engine/impl/AbstractEngineConfiguration.java`) orchestrates deterministic engine startup across 40 methods so Flowable supports Dameng DM8 alongside standard SQL engines:

1. **DataSource Resolution (`initDataSource`)**: If `dataSource` is unset, resolves JNDI via `InitialContext().lookup(dataSourceJndiName)` or validates that `jdbcUrl`, `jdbcDriver`, and `jdbcUsername` are present, throwing `FlowableException` otherwise.
2. **Database Product Detection (`initDatabaseType`)**: Acquires a JDBC connection, reads `DatabaseMetaData.getDatabaseProductName()`, and matches against `getDefaultDatabaseTypeMappings()`. For `PRODUCT_NAME_POSTGRES`, executes `select version() as version;` to disambiguate CockroachDB from PostgreSQL because CockroachDB does not expose its full version through standard JDBC metadata.
3. **Command Interceptor Pipeline (`initCommandExecutors`, `initCommandInterceptors`, `initInterceptorChain`)**: Builds `initDefaultCommandConfig`, `initSchemaCommandConfig`, `initCommandContextFactory`, `initTransactionContextFactory`, `initCommandInvoker`, and concatenates `getDefaultCommandInterceptors()`, `createTransactionInterceptor()`, and `getAdditionalDefaultCommandInterceptors()` into a linked chain via `initInterceptorChain`.
4. **Relational Session and MyBatis Layer (`initSessionFactories`, `initDbSqlSessionFactory`, `initSqlSessionFactory`)**: When `usingRelationalDatabase` is true, invokes `initDbSqlSessionFactory()`, registers insert and delete entity ordering (`initDbSqlSessionFactoryEntitySettings`, `defaultInitDbSqlSessionFactoryEntitySettings`), configures `initTransactionFactory`, builds `initMybatisConfiguration` from `pathToEngineDbProperties()`, registers `initCustomMybatisMappers`, `initMybatisTypeHandlers`, and `initCustomMybatisInterceptors`, then initializes `initDataManagers`, `initEntityManagers`, `initBeans`, `initIdGenerator`, `initObjectMapper`, `initClock`, `initSchemaManager`, and `initService`.

```java
void bootstrapEngine() {
    initDataSource();                // JNDI lookup or JDBC config; else throw FlowableException
    initDatabaseType();              // DatabaseMetaData product name + Postgres version() probe
    initEngineConfigurations();
    initSchemaManager();
    initCommandContextFactory();
    initTransactionContextFactory();
    initCommandExecutors();          // initInterceptorChain(default + transaction + additional + invoker)
    initBeans(); initIdGenerator(); initObjectMapper(); initClock();
    initDataManagers(); initEntityManagers();
    if (usingRelationalDatabase) {
        initDbSqlSessionFactory();   // createDbSqlSessionFactory + insert and delete entity ordering
        initSqlSessionFactory();     // initMybatisConfiguration + custom mappers, handlers, interceptors
    }
}
```

### 7.2 Dameng DM8 Liquibase Dialect Adapter (`DmDatabase`)

`DmDatabase` (`sql/dm/flowable-patch/src/main/java/liquibase/database/core/DmDatabase.java`) extends `AbstractJdbcDatabase` to bridge Dameng DM8 with Liquibase migrations executed by Flowable:

- **Connection & Catalog Discovery**: `getDefaultDatabaseProductName`, `isCorrectDatabaseImplementation`, `getDefaultDriver`, `getShortName`, `getDefaultPort`, `getPriority`, and `tryProxySession` bind JDBC connections. `getConnectionCatalogName()` returns `getConnection().getCatalog()` for `OfflineConnection`, and for live connections queries `select sys_context( 'userenv', 'current_schema' ) from dual` via Liquibase `ExecutorService` (`"jdbc"` executor and `RawCallStatement`), catching exceptions, logging, and returning `null`.
- **Temporal SQL Literal Formatting (`getDateLiteral`)**: Delegates to `super.getDateLiteral(isoDate)`, then transforms by ISO format:
  - Date-only -> `TO_DATE(<literal>, 'YYYY-MM-DD')`
  - Time-only -> `TO_DATE(<literal>, 'HH24:MI:SS')`
  - Timestamp -> `TO_TIMESTAMP(<literal>, 'YYYY-MM-DD HH24:MI:SS.FF')`
  - DateTime -> locates `lastIndexOf('.')`, strips fractional seconds, closes the quote `'`, and wraps in DM8 date syntax.
- **DDL Capability & Validation**: `supportsAutoIncrement()` returns `true` when `getDatabaseMajorVersion() >= 12` (emitting `IDENTITY` clauses via `getAutoIncrementClause`), matching `sql/dm/ruoyi-vue-pro-dm8.sql`. `validate()` skips offline connections (`connection == null` or `OfflineConnection`); otherwise checks `canAccessDbaRecycleBin()` and attaches `getDbaRecycleBinWarning()` to `ValidationErrors` when privileges are absent. Additional hooks govern `generatePrimaryKeyName`, `isReservedWord`, `isSystemObject`, `getSystemTableWhereClause`, `getUserDefinedTypes`, `generateDatabaseFunctionValue`, `getDataTypeMaxParameters`, `isValidOracleIdentifier`, and `getIdentifierMaximumLength`.

### 7.3 Cross-RDBMS Boolean Type Resolution (`BooleanType`)

`BooleanType` (`sql/dm/flowable-patch/src/main/java/liquibase/datatype/core/BooleanType.java`, `@DataTypeInfo` aliases `java.sql.Types.BOOLEAN`, `java.lang.Boolean`, `bit`, `bool`) deterministically normalizes boolean DDL types and SQL values across heterogeneous databases:

```text
function isNumericBoolean(db):
    if db is Firebird3Database: return false
    if db is DerbyDatabase or DB2Database: return not db.supportsBooleanDataType()
    return db is Db2zDatabase or FirebirdDatabase or MSSQLDatabase or MySQLDatabase or OracleDatabase

function trueLiteral(db)  -> isNumericBoolean(db) ? "1" : (InformixDatabase ? "'t'" : "TRUE")
function falseLiteral(db) -> isNumericBoolean(db) ? "0" : (InformixDatabase ? "'f'" : "FALSE")

function objectToSql(value, db):
    if value is null or lowercase(str(value)) == "null": return null
    if value is String:
        cleaned = remove_all(value, "'")
        lower = lowercase_US(cleaned)
        if lower in {"true", "1", "b'1'", "t", lowercase_US(trueLiteral(db))}:
            return trueLiteral(db)
        else: return falseLiteral(db)
```

In `toDatabaseDataType`, `Firebird3Database` maps to `BOOLEAN`, `Db2zDatabase` and `FirebirdDatabase` map to `SMALLINT`, `MSSQLDatabase` maps to escaped `bit`, and `MySQLDatabase` preserves `bit` when `getRawDefinition()` starts with `bit` (`Locale.US`).

### 7.4 Async RPC Logging, Bean Disambiguation, and Quartz Cluster Locking

- **Non-blocking Telemetry**: `ApiAccessLogCommonApi.createApiAccessLogAsync`, `ApiErrorLogCommonApi.createApiErrorLogAsync`, and `OperateLogCommonApi.createOperateLogAsync` run under Spring `@Async`, invoke the synchronous Feign `POST` method, and call `.checkError()` on the returned `CommonResult<Boolean>` so remote business errors surface as exceptions in the async executor rather than failing silently.
- **Feign Local-Bean Disambiguation**: `DictDataCommonApi` and `OperateLogCommonApi` set `@FeignClient(..., primary = false)` so when `yudao-module-system` hosts both the local implementation bean and the Feign client proxy in the same Spring context, injection resolves cleanly to the local `@Primary` implementation.
- **Quartz Cluster Coordination**: Nodes acquire row locks in `qrtz_locks` before scanning `qrtz_triggers` by `(SCHED_NAME, TRIGGER_STATE, NEXT_FIRE_TIME)`, record in-flight fires in `qrtz_fired_triggers`, heartbeat `qrtz_scheduler_state` every `CHECKIN_INTERVAL` ms, and recover crashed nodes' `REQUESTS_RECOVERY` jobs on missed check-ins.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Parameters

| Key or Artifact | Default or Value | Scope & Source |
| :--- | :--- | :--- |
| `revision` | `2026.08-jdk8-SNAPSHOT` | Unified Maven artifact version (`pom.xml`, `yudao-dependencies/pom.xml`) |
| `java.version` | `1.8` | Compiler source and target (`pom.xml`) |
| `project.build.sourceEncoding` | `UTF-8` | Source file encoding (`pom.xml`) |
| `servlet.versoin` | `2.5` | Preserved property spelling in `yudao-dependencies/pom.xml` |
| Maven mirrors | `https://mirrors.huaweicloud.com/repository/maven/`, `https://maven.aliyun.com/repository/public` | Artifact resolution repositories (`pom.xml`) |
| `lombok.config` | Workspace root | Lombok compiler behavior settings (`lombok.config`) |
| Flowable DB config | `dataSourceJndiName`, `jdbcUrl`, `jdbcDriver`, `jdbcUsername` | Engine bootstrap inputs (`AbstractEngineConfiguration.initDataSource`) |
| `LIVEKIT_KEYS` | `devkey: secret-poc-key-min-32-chars-required-here` | LiveKit PoC signing credential (`script/livekit-poc/README.md`) |

### 8.2 Error Taxonomy and Edge Cases

- **Validation Errors**: Bean Validation annotations (`@Valid`, `@NotNull`, `@NotEmpty`, and custom `@InEnum` over `UserTypeEnum`) reject invalid RPC payloads at controller and Feign boundaries.
- **RPC Envelope Errors**: `CommonResult<T>.checkError()` converts non-zero `result_code` responses into runtime failures across synchronous and `@Async` Feign calls; `infra_api_access_log` persists `result_code`, `result_msg`, `duration`, and `trace_id` for post-mortem diagnostics.
- **Database and Migration Exceptions**: `AbstractEngineConfiguration.initDataSource` raises `FlowableException` on incomplete JDBC or failed JNDI resolution; `DmDatabase` propagates `DatabaseException` and records non-fatal `ValidationErrors` warnings (recycle bin access); `BooleanType` handles `UnexpectedLiquibaseException` paths.
- **Critical Build and Dialect Edge Cases**:
  - **Lombok and MapStruct Ordering**: `pom.xml` pins `lombok-mapstruct-binding` (`0.2.0`) between `lombok` (`1.18.32`) and `mapstruct-processor` (`1.6.3`) inside `maven-compiler-plugin` `annotationProcessorPaths`; omitting this binding breaks MapStruct property discovery.
  - **Offline Liquibase Connections**: Both `DmDatabase.validate()` and `DmDatabase.getConnectionCatalogName()` explicitly guard against `OfflineConnection` to avoid executing live `dual` or `DBA_RECYCLEBIN` SQL during offline changelog generation.
  - **DM8 Quartz Concurrency**: `sql/dm/quartz.sql` notes that Oracle-compatible deployments expect shared database mode and `job_queue_processes > 2` for concurrent scheduler execution.
  - **JDK Version Boundary**: Enabling `yudao-module-ai/pom.xml` requires switching off JDK 8 to JDK 17+.

### 8.3 Packaging and Deployment

Each deployable service packages as an executable Spring Boot artifact wrapped in its corresponding container build (`yudao-gateway/Dockerfile`, `yudao-server/Dockerfile`, plus 17 additional service Dockerfiles counted in repository stats). Production rollouts initialize Nacos, Redis, the target RDBMS (applying `sql/dm/ruoyi-vue-pro-dm8.sql` and `sql/dm/quartz.sql` on Dameng DM8, or equivalent dialect DDL), boot `yudao-module-system` and `yudao-module-infra`, start `yudao-gateway`, and then bring up optional domain services and Vue 3 Vben or uni-app clients.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Test, and Run Commands

```bash
# 1. Clean flattened POMs, compile all 21 active modules, and run JUnit 5 unit tests (JDK 8)
mvn clean test

# 2. Package all deployable artifacts with resolved revision 2026.08-jdk8-SNAPSHOT
mvn clean package -DskipTests

# 3. Build gateway and server container images from their Dockerfiles
docker build -f yudao-gateway/Dockerfile -t yudao-gateway:2026.08-jdk8-SNAPSHOT .
docker build -f yudao-server/Dockerfile -t yudao-server:2026.08-jdk8-SNAPSHOT .

# 4. Launch optional LiveKit WebRTC signaling PoC (documented in script/livekit-poc/README.md)
docker compose up -d
```

### 9.2 Clean-Room Reimplementation Sequence

1. **Maven Reactor & BOM**: Recreate `pom.xml` and `yudao-dependencies/pom.xml` with exact Spring Boot `2.7.18`, Spring Cloud `2021.0.9`, Spring Cloud Alibaba `2021.0.6.2`, MyBatis Plus `3.5.17`, `flatten-maven-plugin`, `maven-surefire-plugin` `3.5.3`, and the four-processor `maven-compiler-plugin` pipeline.
2. **Common RPC & Envelope Layer**: Implement `CommonResult` (with `checkError()`), `RpcConstants`, `UserTypeEnum`, `@InEnum`, the seven DTOs, and the five OpenFeign interfaces in `yudao-framework/pom.xml`, preserving `primary = false` on `DictDataCommonApi` and `OperateLogCommonApi` plus `@Async` defaults.
3. **Database Schemas & DM8 Patches**: Provision core multi-tenant tables following the `infra_api_access_log` schema (`sql/dm/ruoyi-vue-pro-dm8.sql`), the 11 Quartz tables and 20 indexes (`sql/dm/quartz.sql`), and the Liquibase plus Flowable DM8 patches (`DmDatabase`, `BooleanType`, `AbstractEngineConfiguration`).
4. **Core Services**: Implement `yudao-module-system/pom.xml` (OAuth2 token store, RBAC, multi-tenancy, dictionaries, operation logs) and `yudao-module-infra/pom.xml` (API access and error log persistence, code generator, storage, WebSocket).
5. **Gateway & Server Assembly**: Configure Spring Cloud Gateway routing (`yudao-gateway/pom.xml`) and main host aggregation (`yudao-server/pom.xml`) backed by Nacos and Redis.
6. **Domain Extensions & Clients**: Layer required vertical modules (`yudao-module-bpm/pom.xml`, `yudao-module-pay/pom.xml`, `yudao-module-member/pom.xml`, `yudao-module-mall/pom.xml`, `yudao-module-erp/pom.xml`, `yudao-module-crm/pom.xml`, `yudao-module-iot/pom.xml`, `yudao-module-mes/pom.xml`, `yudao-module-wms/pom.xml`, `yudao-module-im/pom.xml`, `yudao-module-hrm/pom.xml`, `yudao-module-fms/pom.xml`, `yudao-module-pms/pom.xml`, `yudao-module-report/pom.xml`, `yudao-module-mp/pom.xml`), then connect Vben and uni-app frontends.

### Grounded Source Provenance

- **Manifests & Dockerfiles**: `pom.xml`, `yudao-dependencies/pom.xml`, `yudao-framework/pom.xml`, `yudao-gateway/pom.xml`, `yudao-gateway/Dockerfile`, `yudao-server/pom.xml`, `yudao-server/Dockerfile`, `yudao-module-ai/pom.xml`, `yudao-module-bpm/pom.xml`, `yudao-module-crm/pom.xml`, `yudao-module-erp/pom.xml`, `yudao-module-fms/pom.xml`, `yudao-module-hrm/pom.xml`, `yudao-module-im/pom.xml`, `yudao-module-infra/pom.xml`, `yudao-module-iot/pom.xml`, `yudao-module-mall/pom.xml`, `yudao-module-member/pom.xml`, `yudao-module-mes/pom.xml`, `yudao-module-mp/pom.xml`, `yudao-module-pay/pom.xml`, `yudao-module-pms/pom.xml`, `yudao-module-report/pom.xml`, `yudao-module-system/pom.xml`, `yudao-module-wms/pom.xml`.
- **Schemas, Configs & Documentation**: `sql/dm/quartz.sql`, `sql/dm/ruoyi-vue-pro-dm8.sql`, `sql/db2/README.md`, `sql/tools/README.md`, `README.md`, `script/livekit-poc/README.md`, `yudao-ui/yudao-ui-admin-uniapp/README.md`, `yudao-ui/yudao-ui-admin-vben/README.md`, `lombok.config`, `.gitignore`, `LICENSE`, `.gitee/ISSUE_TEMPLATE.zh-CN.md`.
- **Inspected Java Modules & Symbols**:
  - `sql/dm/flowable-patch/src/main/java/liquibase/database/core/DmDatabase.java`: `DmDatabase`, `getDefaultDatabaseProductName`, `isCorrectDatabaseImplementation`, `getDefaultDriver`, `getShortName`, `getDefaultPort`, `supportsInitiallyDeferrableColumns`, `supportsTablespaces`, `getPriority`, `tryProxySession`, `getDatabaseMajorVersion`, `getDatabaseMinorVersion`, `getJdbcCatalogName`, `getJdbcSchemaName`, `getAutoIncrementClause`, `generatePrimaryKeyName`, `isReservedWord`, `supportsSequences`, `supportsSchemas`, `getConnectionCatalogName`, `getDefaultCatalogName`, `getDateLiteral`, `isSystemObject`, `supportsAutoIncrement`, `supportsRestrictForeignKeys`, `getDataTypeMaxParameters`, `getSystemTableWhereClause`, `jdbcCallsCatalogsSchemas`, `getUserDefinedTypes`, `generateDatabaseFunctionValue`, `validate`, `getDbaRecycleBinWarning`, `canAccessDbaRecycleBin`, `supportsNotNullConstraintNames`, `isValidOracleIdentifier`, `getIdentifierMaximumLength`.
  - `sql/dm/flowable-patch/src/main/java/liquibase/datatype/core/BooleanType.java`: `BooleanType`, `toDatabaseDataType`, `objectToSql`, `isNumericBoolean`, `getFalseBooleanValue`, `getTrueBooleanValue`, `getLoadTypeName`.
  - `sql/dm/flowable-patch/src/main/java/org/flowable/common/engine/impl/AbstractEngineConfiguration.java`: `AbstractEngineConfiguration`, `getDefaultDatabaseTypeMappings`, `initEngineConfigurations`, `initDataSource`, `initDatabaseType`, `initSchemaManager`, `addSessionFactory`, `initCommandContextFactory`, `initTransactionContextFactory`, `initCommandExecutors`, `initDefaultCommandConfig`, `initSchemaCommandConfig`, `initCommandInvoker`, `initCommandInterceptors`, `getDefaultCommandInterceptors`, `getEngineCfgKey`, `getEngineScopeType`, `getAdditionalDefaultCommandInterceptors`, `initCommandExecutor`, `initInterceptorChain`, `createTransactionInterceptor`, `initBeans`, `initIdGenerator`, `initObjectMapper`, `initClock`, `initDataManagers`, `initEntityManagers`, `initService`, `initSessionFactories`, `initDbSqlSessionFactory`, `createDbSqlSessionFactory`, `initDbSqlSessionFactoryEntitySettings`, `defaultInitDbSqlSessionFactoryEntitySettings`, `initTransactionFactory`, `initSqlSessionFactory`, `pathToEngineDbProperties`, `initMybatisConfiguration`, `initCustomMybatisMappers`, `initMybatisTypeHandlers`, `initCustomMybatisInterceptors`.
  - `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiAccessLogCommonApi.java` (`ApiAccessLogCommonApi`, `createApiAccessLog`, `createApiAccessLogAsync`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiAccessLogCreateReqDTO.java` (`ApiAccessLogCreateReqDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiErrorLogCommonApi.java` (`ApiErrorLogCommonApi`, `createApiErrorLog`, `createApiErrorLogAsync`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiErrorLogCreateReqDTO.java` (`ApiErrorLogCreateReqDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/package-info.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/package-info.java`.
  - `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/DictDataCommonApi.java` (`DictDataCommonApi`, `getDictDataList`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/dto/DictDataRespDTO.java` (`DictDataRespDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/OperateLogCommonApi.java` (`OperateLogCommonApi`, `createOperateLog`, `createOperateLogAsync`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/dto/OperateLogCreateReqDTO.java` (`OperateLogCreateReqDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/OAuth2TokenCommonApi.java` (`OAuth2TokenCommonApi`, `createAccessToken`, `checkAccessToken`, `removeAccessToken`, `refreshAccessToken`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCreateReqDTO.java` (`OAuth2AccessTokenCreateReqDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenRespDTO.java` (`OAuth2AccessTokenRespDTO`), `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCheckRespDTO.java` (`OAuth2AccessTokenCheckRespDTO`).