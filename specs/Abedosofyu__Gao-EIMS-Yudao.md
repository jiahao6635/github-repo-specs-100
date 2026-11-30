# Abedosofyu/Gao-EIMS-Yudao — Reimplementation Specification

- **Rank**: 69
- **Repository**: `Abedosofyu/Gao-EIMS-Yudao`
- **URL**: https://github.com/Abedosofyu/Gao-EIMS-Yudao
- **Commit / Snapshot**: `106b31b8989d3a83ff46c5070c5315838c4f1355` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`Gao-EIMS-Yudao` is Gao Group's Enterprise Information Management System (EIMS), migrated and tailored from the Yudao (`yudao-vue-pro` and `ruoyi-vue-pro`) enterprise application foundation (`README.md`, `LICENSE`). It consolidates internal business operations into a single multi-tenant, RBAC-governed platform spanning 15 domain modules: system administration, shared infrastructure, member center, payment hub, Flowable BPM workflow, BI reporting, WeChat Official Accounts, e-commerce mall, CRM, ERP, IoT, MES manufacturing execution, WMS warehousing, instant messaging with RTC, and multi-provider generative AI.

**In scope**:
- Modular Java 17 Spring Boot backend assembled into a deployable monolith (`yudao-server/pom.xml`) backed by MySQL and Redis.
- Single retained Vue 3 TypeScript administration console (`yudao-ui/yudao-ui-admin-vue3-master/README.md`).
- Relational DDL schemas (`sql/mysql/ai.sql`, `sql/mysql/bpm.sql`), container packaging (`yudao-server/Dockerfile`), LiveKit RTC proof of concept (`script/livekit-poc/README.md`), structured module documentation (`docs/README.md`), and AI maintenance guides (`CLAUDE.md`).

**Explicit non-goals**:
- Supporting legacy or alternative frontend stacks alongside the retained Vue 3 admin frontend (`README.md`).
- Distributing compiled build outputs, package caches, runtime logs, or IDE workspace metadata (`.gitignore`).

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 9,843 total files across 5,534 Java files, 1,356 Vue single-file components, 700 TypeScript files, 40 SQL files, and supporting stylesheets and scripts. All backend versions are centralized in `pom.xml` and the imported BOM `yudao-dependencies/pom.xml` under CI-friendly `${revision}` = `2026.06-SNAPSHOT` (`cn.iocoder.boot:yudao`).

| Layer | Component | Version or Standard | Source & Role |
|---|---|---|---|
| Runtime | JDK & Maven | Java 17, Maven 3.8+ | `pom.xml` (`UTF-8`, `-parameters` compiler flag) |
| Web & Core | Spring Boot | `3.5.15` | `pom.xml`, `yudao-dependencies/pom.xml` |
| API Docs | SpringDoc & Knife4j | `2.8.17`, `4.5.0` | `yudao-dependencies/pom.xml` (OpenAPI documentation) |
| Persistence | MySQL, Druid, MyBatis | MySQL 8.2.0, `1.2.28`, `3.5.19` | `yudao-dependencies/pom.xml`, `sql/mysql/ai.sql`, MyBatis Plus |
| Codegen & Mapping | Lombok, MapStruct, Binding | `1.18.42`, `1.6.3`, `0.2.0` | `pom.xml`, `lombok.config` (annotation processor chain) |
| Build Plugins | Compiler, Surefire, Flatten | `3.14.0`, `3.5.3`, `1.7.2` | `pom.xml` (JUnit 5 tests, OSS POM flattening) |
| Common Utilities | Hutool, Guava, Jackson, Jakarta | Managed by BOM | Imports in `yudao-common` (`Assert`, `ObjUtil`, `ArrayUtil`, `@Valid`, `@JsonIgnore`) |
| Domain Engines | Spring Security, Redis, Quartz, Flowable, Spring AI, WxJava, LiveKit | Spring AI `1.0.x`; others BOM-managed | `README.md`, `docs/README.md`, `docs/ai/README.md`, `script/livekit-poc/README.md` |
| Admin Frontend | Vue 3, Vite, TypeScript, Element Plus, Pinia, Vue Router | Managed by `pnpm` | `README.md`, `yudao-ui/yudao-ui-admin-vue3-master/README.md` |

## 3. Architecture, Directory Layout, and Module Structure

The backend uses a 3-tier Maven reactor (`pom.xml`): a dependency BOM, a reusable framework layer, an executable server aggregator, and 15 domain modules. Cross-cutting framework starters depend strictly on Java SPI contracts inside `yudao-common` rather than directly on `system` or `infra` modules, eliminating circular dependencies while preserving in-process calls in the monolithic runtime.

| Module Manifest | Primary Documentation | Responsibility & Table Count | Core Dependencies |
|---|---|---|---|
| `yudao-dependencies/pom.xml` | `pom.xml` | Centralized Maven BOM (`2026.06-SNAPSHOT`) | None |
| `yudao-framework/pom.xml` | `docs/README.md` | Starters and `yudao-common` SPIs, DTOs, enums, exceptions, `CommonResult` | BOM |
| `yudao-server/pom.xml` | `yudao-server/Dockerfile` | Executable Spring Boot server aggregating all enabled modules | Framework, all modules |
| `yudao-module-system/pom.xml` | `docs/system/README.md` | Users, roles, menus, departments, tenants, dicts, operate logs (18 tables) | Framework |
| `yudao-module-infra/pom.xml` | `docs/infra/README.md` | Files, dynamic config, Quartz jobs, access and error logs, codegen (11 tables) | Framework, system |
| `yudao-module-pay/pom.xml` | `docs/pay/README.md` | Payment orders, refunds, wallets, transfers, channels, callbacks (9 tables) | System, infra |
| `yudao-module-member/pom.xml` | `docs/member/README.md` | Member accounts, auth, levels, points, sign-in, addresses, tags (11 tables) | System, pay |
| `yudao-module-bpm/pom.xml` | `docs/bpm/README.md` | Flowable workflows, categories, forms, instances, tasks (16 tables) | System, Flowable |
| `yudao-module-report/pom.xml` | `docs/report/README.md` | GoView BI dashboards, data queries, JimuReport (1 table) | System, infra |
| `yudao-module-mp/pom.xml` | `docs/mp/README.md` | WeChat Official Accounts, auto-reply, drafts, materials, menus (8 tables) | System, WxJava |
| `yudao-module-mall/pom.xml` | `docs/mall/README.md` | Product SPU and SKU catalog, trade orders, promotions, stats (12 tables) | System, member, pay |
| `yudao-module-crm/pom.xml` | `docs/crm/README.md` | Customers, clues, contacts, businesses, contracts, receivables (20 tables) | System |
| `yudao-module-erp/pom.xml` | `docs/erp/README.md` | Purchase, sales, stock inventory, finance, ERP products (25 tables) | System |
| `yudao-module-iot/pom.xml` | `docs/iot/README.md` | IoT products, devices, thing models, rules, OTA, alerts (12 tables) | System (tenant) |
| `yudao-module-mes/pom.xml` | `docs/mes/README.md` | Master data, calendars, devices, tools, work orders, QC, warehouses (~100 tables) | System |
| `yudao-module-wms/pom.xml` | `docs/wms/README.md` | Warehouses, items, inventory, inbound, outbound, transfers (16 tables) | System |
| `yudao-module-im/pom.xml` | `docs/im/README.md` | Single and group chat, friends, channels, faces, RTC calls (16 tables) | System, infra, LiveKit |
| `yudao-module-ai/pom.xml` | `docs/ai/README.md` | LLM chat, image, music, RAG knowledge, write, mindmap, workflow (14 tables) | System, Spring AI |

Every business module enforces the Yudao layered package convention (`README.md`, `docs/ai/README.md`): `controller` (HTTP endpoints) -> `service` (business transactions) -> `dal` (`dataobject` entities and MyBatis Plus mappers), alongside `vo` (request and response DTOs), `convert` (MapStruct converters), `enums`, and `api` (exported cross-module interfaces). Auxiliary top-level assets include the Vue 3 admin UI (`yudao-ui/yudao-ui-admin-vue3-master/README.md`, containing views such as `yudao-ui/yudao-ui-admin-vue3-master/src/views/im/manager/statistics/components/OverviewCards.vue`), AI developer workflow guidance (`AI维护说明/Gao-EIMS-Yudao后续开发调试维护AI提示词.md`, `AI维护说明/Gao-EIMS-Yudao项目手册阅读摘要.md`, `AI维护说明/Skill导入说明.md`, `docs阅读文档.md`, `skills/index.yaml`), and 131 per-module design documents indexed in `docs/README.md`.

## 4. Entry Points and Execution Flow

The platform exposes four operational entry points:
1. **Backend Application Assembly**: `yudao-server/pom.xml` builds the Spring Boot server executable JAR that auto-discovers framework starters and all 15 domain modules; `yudao-server/Dockerfile` packages this JAR for container execution.
2. **Admin Frontend SPA**: Rooted at the Vite Vue 3 project documented in `yudao-ui/yudao-ui-admin-vue3-master/README.md`, serving role-gated views over REST and SSE endpoints.
3. **Database Initialization**: MySQL scripts (`sql/mysql/ai.sql`, `sql/mysql/bpm.sql`, and sibling module scripts targeting schema `ruoyi-vue-pro`) establish tables and seed data before application startup.
4. **LiveKit RTC Companion**: `script/livekit-poc/README.md` provides the standalone real-time communication proof-of-concept service paired with `yudao-module-im`.

**End-to-End Backend Request Call Flow**:
1. **Ordered Servlet Filter Pipeline**: Incoming requests pass through framework filters ordered by constants in `WebFilterOrderEnum` (`yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/WebFilterOrderEnum.java`). The tenant filter validates the active tenant context via `TenantCommonApi.validateTenant(Long id)`. The authentication filter extracts the bearer token and resolves identity, user type (`UserTypeEnum`), scopes, and expiry through `OAuth2TokenCommonApi.checkAccessToken(String accessToken)` returning `OAuth2AccessTokenCheckRespDTO`.
2. **Authorization & Data-Scope Enforcement**: Endpoint access checks invoke `PermissionCommonApi.hasAnyPermissions` and `PermissionCommonApi.hasAnyRoles`. Data-scoped queries call `PermissionCommonApi.getDeptDataPermission(Long userId)` to receive a `DeptDataPermissionRespDTO` constraining rows to allowed departments or self-owned records.
3. **Controller Dispatch & Validation**: Spring MVC resolves parameter names (enabled by `-parameters` in `pom.xml`), validates request bodies using Jakarta annotations (`@Valid`, `@NotNull`, `@NotEmpty`) plus custom `@InEnum` checks backed by `ArrayValuable.array()`, and delegates to the module `service` layer.
4. **Domain Execution & Persistence**: Services resolve dictionary lookups (`DictDataCommonApi.getDictDataList`), run MyBatis Plus queries with transparent `tenant_id` and `deleted = b'0'` predicates, and coordinate external clients (such as `AiModelFactoryImpl` in `docs/ai/README.md`).
5. **Response Envelope & Async Auditing**: Controllers return `CommonResult.success(data)` (or `Flux` SSE streams for AI chat). Exceptions (`ServiceException`, `ServerException`) are translated to `CommonResult.error(...)`. Post-request hooks invoke `@Async` methods `ApiAccessLogCommonApi.createApiAccessLogAsync`, `ApiErrorLogCommonApi.createApiErrorLogAsync`, and `OperateLogCommonApi.createOperateLogAsync` to write observability records off the request thread.

## 5. Core Data Models, Schemas, and State

### Relational Schema Invariants & Inspected DDL

Every business table uses `InnoDB`, `utf8mb4`, `utf8mb4_unicode_ci`, lowercase `snake_case` naming with SQL `COMMENT` clauses, a `bigint` auto-increment primary key (`USING BTREE`), and six standard audit and isolation columns: `creator`, `create_time`, `updater`, `update_time`, `deleted` (`bit(1)` logical soft delete, default `b'0'`), and `tenant_id` (`bigint` multi-tenant key). Inspected schemas from `sql/mysql/ai.sql` and `sql/mysql/bpm.sql`:

```sql
CREATE TABLE `ai_api_key` (
  `id` bigint NOT NULL AUTO_INCREMENT, `name` varchar(255) NOT NULL,
  `api_key` varchar(1024) NOT NULL, `platform` varchar(255) NOT NULL,
  `url` varchar(255) NULL DEFAULT NULL, `status` int NOT NULL,
  `creator` varchar(64) DEFAULT '', `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updater` varchar(64) DEFAULT '', `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `deleted` bit(1) NOT NULL DEFAULT b'0', `tenant_id` bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `ai_chat_conversation` (
  `id` bigint NOT NULL AUTO_INCREMENT, `user_id` bigint NOT NULL, `role_id` bigint NULL,
  `title` varchar(256) NOT NULL, `model_id` bigint NOT NULL, `model` varchar(64) NOT NULL,
  `pinned` bit(1) NOT NULL, `pinned_time` datetime NULL, `system_message` varchar(1024) NULL,
  `temperature` double NOT NULL, `max_tokens` int NOT NULL, `max_contexts` int NOT NULL,
  `creator` varchar(64), `create_time` datetime, `updater` varchar(64), `update_time` datetime ON UPDATE CURRENT_TIMESTAMP,
  `deleted` bit(1) NOT NULL DEFAULT b'0', `tenant_id` bigint NULL,
  PRIMARY KEY (`id`) USING BTREE, INDEX `idx_user_id`(`user_id` ASC) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `bpm_category` (
  `id` bigint NOT NULL AUTO_INCREMENT, `name` varchar(30) DEFAULT '', `code` varchar(30) DEFAULT '',
  `description` varchar(255) NOT NULL DEFAULT '', `status` tinyint NULL, `sort` int NULL,
  `creator` varchar(64) DEFAULT '', `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updater` varchar(64) DEFAULT '', `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `deleted` bit(1) NOT NULL DEFAULT b'0', `tenant_id` bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Core Framework Value Objects, DTOs, and Enums (`yudao-common`)

| Symbol | Type & Traits | State Invariants & Purpose |
|---|---|---|
| `CommonResult<T>` | `@Data`, `Serializable` | Envelope (`code`, `data`, `msg`); `isSuccess`, `isError`, `getCheckedData` carry `@JsonIgnore` |
| `ErrorCode` | `@Data` | `(Integer code, String msg)` error descriptor |
| `KeyValue<K, V>` | `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`, `Serializable` | Generic typed pair for lookups, statistics, and mappings |
| `DeptDataPermissionRespDTO` | `@Data` | Default constructor initializes `all = false`, `self = false`, `deptIds = new HashSet<>()` |
| `OAuth2AccessTokenCreateReqDTO` | `@Data`, `Serializable` | Token creation input; validates `userType` with `@InEnum` over `UserTypeEnum` and `@NotNull` |
| `OAuth2AccessTokenRespDTO` | `@Data`, `Serializable` | Issued access and refresh token pair with `LocalDateTime` expiration |
| `OAuth2AccessTokenCheckRespDTO` | `@Data`, `Serializable` | Validated token context carrying user identity, scopes `List`, extra `Map`, and `LocalDateTime` expiry |
| `DictDataRespDTO` | `@Data` | Dictionary entry payload referencing `CommonStatusEnum` |
| `ApiAccessLogCreateReqDTO` | `@Data` | HTTP access telemetry DTO with `@NotNull` fields and `LocalDateTime` timestamps |
| `ApiErrorLogCreateReqDTO` | `@Data` | Unhandled exception telemetry DTO with `@NotNull` constraints and `LocalDateTime` |
| `OperateLogCreateReqDTO` | `@Data` | Business audit log payload using `UserTypeEnum`, `@NotNull`, and `@NotEmpty` |
| `CommonStatusEnum` | `ArrayValuable<Integer>` | Binary enable (`0`) and disable status with null-safe `isEnable` and `isDisable` |
| `DateIntervalEnum` | `ArrayValuable<Integer>` | Time-series aggregation intervals with `valueOf(Integer)` lookup |
| `UserTypeEnum` | `ArrayValuable<Integer>` | Differentiates admin and member principals with `valueOf(Integer)` |
| `TerminalEnum` | `ArrayValuable<Integer>` | Client channel classification (`@RequiredArgsConstructor`) |
| `DocumentEnum`, `RpcConstants`, `WebFilterOrderEnum` | Constants and enum | Documentation URLs, RPC prefixes, deterministic servlet filter ordering |

### Documented Domain Schema Footprint

Across the 15 modules (`docs/README.md`), the schema spans ~275 tables anchored by key tables: `admin_user`, `system_role`, `system_menu`, `system_dept`, `system_tenant` (system); `infra_file`, `infra_config`, `infra_job`, `infra_api_access_log` (infra); `pay_order`, `pay_refund`, `pay_wallet`, `pay_channel` (pay); `member_user`, `member_level`, `member_point` (member); `product_spu`, `product_sku`, `trade_order`, `promotion_coupon` (mall); `crm_customer`, `crm_contract`, `crm_business`, `crm_clue` (crm); `erp_purchase_order`, `erp_sale_order`, `erp_stock`, `erp_finance` (erp); `bpm_model`, `bpm_process_definition`, `bpm_task`, `bpm_category` plus 8 Flowable tables (bpm); `iot_device`, `iot_product`, `iot_thing_model` (iot); `mp_account`, `mp_user`, `mp_message`, `mp_menu` (mp); `report_go_view_project` (report); `im_private_message`, `im_group`, `im_friend`, `im_channel`, `im_rtc_call` (im); `mes_pro_work_order`, `mes_pro_task`, `mes_md_item`, `mes_qc_iqc`, `mes_wm_material_stock` (mes); `wms_inventory`, `wms_receipt_order`, `wms_shipment_order`, `wms_item`, `wms_warehouse` (wms). In `yudao-module-ai` (`docs/ai/README.md`), 14 tables map one-to-one to DO entities: `ai_api_key` (`AiApiKeyDO`), `ai_model` (`AiModelDO`), `ai_chat_role` (`AiChatRoleDO`), `ai_tool` (`AiToolDO`), `ai_chat_conversation` (`AiChatConversationDO`), `ai_chat_message` (`AiChatMessageDO`), `ai_image` (`AiImageDO`), `ai_knowledge` (`AiKnowledgeDO`), `ai_knowledge_document` (`AiKnowledgeDocumentDO`), `ai_knowledge_segment` (`AiKnowledgeSegmentDO`), `ai_music` (`AiMusicDO`), `ai_write` (`AiWriteDO`), `ai_mind_map` (`AiMindMapDO`), and `ai_workflow` (`AiWorkflowDO`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Internal Java Common SPI Contracts (`yudao-common`)

Framework starters and domain modules communicate with `system` and `infra` exclusively through seven verified Java interfaces:

```java
public interface OAuth2TokenCommonApi {
    OAuth2AccessTokenRespDTO createAccessToken(@Valid OAuth2AccessTokenCreateReqDTO reqDTO);
    OAuth2AccessTokenCheckRespDTO checkAccessToken(String accessToken);
    OAuth2AccessTokenRespDTO removeAccessToken(String accessToken);
    OAuth2AccessTokenRespDTO refreshAccessToken(String refreshToken, String clientId);
}
public interface PermissionCommonApi {
    boolean hasAnyPermissions(Long userId, String... permissions);
    boolean hasAnyRoles(Long userId, String... roles);
    DeptDataPermissionRespDTO getDeptDataPermission(Long userId);
}
public interface TenantCommonApi {
    List<Long> getTenantIdList();
    void validateTenant(Long id);
}
public interface DictDataCommonApi { List<DictDataRespDTO> getDictDataList(String dictType); }
public interface OperateLogCommonApi {
    void createOperateLog(@Valid OperateLogCreateReqDTO createReqDTO);
    @Async default void createOperateLogAsync(OperateLogCreateReqDTO createReqDTO) { createOperateLog(createReqDTO); }
}
public interface ApiAccessLogCommonApi {
    void createApiAccessLog(@Valid ApiAccessLogCreateReqDTO createDTO);
    @Async default void createApiAccessLogAsync(ApiAccessLogCreateReqDTO createDTO) { createApiAccessLog(createDTO); }
}
public interface ApiErrorLogCommonApi {
    void createApiErrorLog(@Valid ApiErrorLogCreateReqDTO createDTO);
    @Async default void createApiErrorLogAsync(ApiErrorLogCreateReqDTO createDTO) { createApiErrorLog(createDTO); }
}
```

### HTTP REST & SSE Wire Protocol

All non-streaming HTTP endpoints return JSON serialized from `CommonResult<T>` (`{"code": 0, "data": ..., "msg": ""}` on success, non-zero `code` and formatted `msg` on error). OpenAPI specifications are exposed via SpringDoc `2.8.17` and Knife4j `4.5.0`. Representative AI module endpoints documented in `docs/ai/README.md` (illustrated with local base host `http://localhost:8080`):

| Method & Example URL | Controller & Spec Document | Behavior & Transport |
|---|---|---|
| `POST http://localhost:8080/ai/chat/message/send` | `AiChatMessageController` (`docs/ai/api-chat.md`) | Synchronous chat completion returning `CommonResult` |
| `POST http://localhost:8080/ai/chat/message/send-stream` | `AiChatMessageController` (`docs/ai/api-chat.md`) | Streaming chat completion over Server-Sent Events (SSE) |
| `GET, POST, PUT, DELETE http://localhost:8080/ai/chat/conversation` | `AiChatConversationController` (`docs/ai/api-chat.md`) | Conversation CRUD, pinning, model and role parameters |
| `POST http://localhost:8080/ai/image/generate` | `AiImageController` (`docs/ai/api-image.md`) | Image synthesis (DALL-E, Stable Diffusion, Midjourney, SiliconFlow) |
| `GET http://localhost:8080/ai/image/get`, `GET http://localhost:8080/ai/image/page` | `AiImageController` (`docs/ai/api-image.md`) | Fetch image detail and paginated gallery query |
| `GET, POST, PUT, DELETE http://localhost:8080/ai/api-key`, `http://localhost:8080/ai/model` | `AiModelController` (`docs/ai/api-model.md`) | Provider key and model configuration CRUD |
| `GET, POST, PUT, DELETE http://localhost:8080/ai/knowledge`, `http://localhost:8080/ai/knowledge/document`, `http://localhost:8080/ai/knowledge/segment` | `AiKnowledgeController` (`docs/ai/api-knowledge.md`) | Knowledge base, document ingestion, and RAG chunk CRUD |
| `POST http://localhost:8080/ai/music/generate` & resource CRUD `http://localhost:8080/ai/music` | `AiMusicController` (`docs/ai/api-music.md`) | Suno AI music generation and record lifecycle |
| `POST http://localhost:8080/ai/write/generate` & resource CRUD `http://localhost:8080/ai/write` | `AiWriteController` (`docs/ai/api-write.md`) | AI-assisted copywriting generation and CRUD |
| `POST http://localhost:8080/ai/mind-map/generate` & resource CRUD `http://localhost:8080/ai/mind-map` | `AiMindMapController` (`docs/ai/api-mindmap.md`) | Mind-map synthesis and CRUD |
| `GET, POST, PUT, DELETE http://localhost:8080/ai/workflow` | `AiWorkflowController` (`docs/ai/api-workflow.md`) | Visual AI workflow orchestration CRUD |

Remaining domain HTTP specifications are partitioned by business sub-domain across `docs/infra/api-codegen.md`, `docs/infra/api-config.md`, `docs/infra/api-file.md`, `docs/infra/api-job.md`, `docs/infra/api-log.md`, `docs/bpm/api-category.md` through `docs/bpm/api-usergroup.md`, `docs/crm/api-business.md` through `docs/crm/api-statistics.md`, `docs/erp/api-finance.md` through `docs/erp/api-stock.md`, `docs/im/api-channel.md` through `docs/im/api-rtc.md`, `docs/iot/api-alert.md` through `docs/iot/api-thingmodel.md`, `docs/mall/api-order.md` through `docs/mall/api-statistics.md`, `docs/member/api-address.md` through `docs/member/api-user.md`, `docs/mes/api-calendar.md` through `docs/mes/api-warehouse.md`, and `docs/mp/api-account.md` through `docs/mp/api-material.md`.

### External Protocols & CLI Commands

- **Upstream AI Provider Endpoints (`sql/mysql/ai.sql`)**: HTTPS REST and SSE calls to 19 observed platform identifiers (`OpenAI`, `Ollama`, `YiYan`, `XingHuo`, `TongYi`, `StableDiffusion`, `Suno`, `Midjourney`, `DeepSeek`, `ZhiPu`, `AzureOpenAI`, `DouBao`, `HunYuan`, `SiliconFlow`, `MiniMax`, `Moonshot`, `BaiChuan`, `Anthropic`, `Gemini`), supporting local self-hosted endpoints such as `http://127.0.0.1:11434` (Ollama), `http://127.0.0.1:3001` (Suno), and `http://127.0.0.1:3000` (Dify and Coze via OpenAI-compatible mode).
- **Real-Time Communication**: WebRTC signaling via LiveKit (`script/livekit-poc/README.md`, `docs/im/api-rtc.md`).
- **Developer CLI Commands (`README.md`)**: `mvn clean package -DskipTests` (backend build), `mvn test` (JUnit 5 suite), `pnpm install` and `pnpm dev` (Vue 3 admin dev server).

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Deterministic Error Formatting & Result Guarding (`ServiceExceptionUtil`, `CommonResult`)

`ServiceExceptionUtil.doFormat(int code, String messagePattern, Object... params)` formats parameterized error messages without SLF4J runtime dependencies or `String.format` locale overhead, while `CommonResult` enforces strict success-versus-error invariants and unwrapping semantics:

```java
public static String doFormat(int code, String messagePattern, Object... params) {
    StringBuilder sbuf = new StringBuilder(messagePattern.length() + 50);
    int i = 0;
    for (int l = 0; l < params.length; l++) {
        int j = messagePattern.indexOf("{}", i);
        if (j == -1) {
            log.error("[doFormat][参数过多：错误码({})|错误内容({})|参数({})", code, messagePattern, params);
            return (i == 0) ? messagePattern : sbuf.append(messagePattern.substring(i)).toString();
        }
        sbuf.append(messagePattern, i, j).append(params[l]);
        i = j + 2;
    }
    return sbuf.append(messagePattern.substring(i)).toString();
}

// CommonResult error construction & RPC unwrapping contract
public static <T> CommonResult<T> error(Integer code, String message) {
    Assert.notEquals(GlobalErrorCodeConstants.SUCCESS.getCode(), code, "code 必须是错误的！");
    CommonResult<T> r = new CommonResult<>(); r.code = code; r.msg = message; return r;
}
public void checkError() throws ServiceException {
    if (!Objects.equals(code, GlobalErrorCodeConstants.SUCCESS.getCode())) throw new ServiceException(code, msg);
}
```

- `ServiceExceptionUtil.exception(ErrorCode)` and `exception(ErrorCode, Object...)` delegate to `exception0(code, pattern, params)`, returning a `ServiceException`.
- `ServiceExceptionUtil.invalidParamException(pattern, params)` binds directly to `GlobalErrorCodeConstants.BAD_REQUEST.getCode()`.
- `CommonResult.success(T data)` sets `code = GlobalErrorCodeConstants.SUCCESS.getCode()`, `data = data`, and `msg = ""`.
- `CommonResult.getCheckedData()` invokes `checkError()` first and returns `data`, allowing cross-module callers to propagate remote or service failures cleanly as `ServiceException`.
- `CommonResult.error(ServiceException)` and `CommonResult.error(CommonResult<?>)` copy `code` and `msg` into a newly typed `CommonResult<T>`.

### 2. Null-Safe Enum Validation & Lookup

- All integer-backed domain enums implement `ArrayValuable<Integer>` (`array()` returning `Integer[]`), enabling declarative `@InEnum` Bean Validation on request DTOs such as `OAuth2AccessTokenCreateReqDTO`.
- `CommonStatusEnum.isEnable(status)` and `CommonStatusEnum.isDisable(status)` delegate to `ObjUtil.equal`, returning `false` for `null` inputs instead of throwing `NullPointerException`.
- `DateIntervalEnum.valueOf(interval)` and `UserTypeEnum.valueOf(value)` perform linear scans via `ArrayUtil.firstMatch` over `values()`, returning `null` when no code matches.

### 3. Multi-Tenant Isolation & Department Data Permission State Machine

- **Tenant Scoping**: Every inbound request validates its tenant identifier via `TenantCommonApi.validateTenant(Long id)`. Background batch jobs (Quartz tasks in `yudao-module-infra`) iterate all active tenants via `TenantCommonApi.getTenantIdList()`, executing tenant-scoped work in isolated context frames.
- **Department Data Permission Evaluation**: `DeptDataPermissionRespDTO` defaults to deny-all (`all = false`, `self = false`, `deptIds = empty HashSet`). After `PermissionCommonApi.getDeptDataPermission(userId)` populates the descriptor:
  1. If `all == true`, MyBatis Plus data-permission rewriting skips predicate injection.
  2. Otherwise, SQL `WHERE` rewriting enforces `(dept_id IN deptIds)` when `deptIds` is non-empty, OR-combined with `(creator = userId)` when `self == true`.
  3. If `all == false`, `self == false`, and `deptIds` is empty, queries yield zero rows.
- **Soft-Delete Lifecycle**: Logical deletion flips `deleted` from `b'0'` to `b'1'` while updating `updater` and `update_time`; active queries implicitly append `deleted = b'0'`.

### 4. Asynchronous Audit & Telemetry Pipeline

- `ApiAccessLogCommonApi`, `ApiErrorLogCommonApi`, and `OperateLogCommonApi` expose both synchronous `@Valid`-annotated persistence methods and `@Async` default wrappers (`createApiAccessLogAsync`, `createApiErrorLogAsync`, `createOperateLogAsync`).
- Request filters and AOP aspects invoke the async wrappers so database writes for `infra_api_access_log`, error logs, and operation logs execute on Spring's task executor without adding tail latency to user responses.

### 5. Multi-Provider AI Factory, Caching, and Chat Execution (`docs/ai/README.md`)

- **Strategy & Factory Dispatch**: `AiModelFactory` and `AiModelFactoryImpl` switch on `AiPlatformEnum` and `AiModelTypeEnum` using credentials from `ai_api_key` (`api_key`, optional override `url`) and model rows from `ai_model` to construct Spring AI `ChatModel`, `ImageModel`, or `EmbeddingModel` clients.
- **Client Instance Caching**: Constructed model clients are memoized through Hutool `Singleton.get()` so repeated chat or embedding requests reuse underlying HTTP client pools.
- **Conversation & RAG Flow**: Chat handlers load `ai_chat_conversation` (`system_message`, `temperature`, `max_tokens`, `max_contexts`, `model_id`), bound message history to `max_contexts`, optionally retrieve semantic chunks from `ai_knowledge_segment`, stream tokens over SSE via `send-stream` (preferred over blocking `send`), and persist the turn in `ai_chat_message`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Scope | Mechanism | Controlled Settings |
|---|---|---|
| Maven Build | `pom.xml`, `yudao-dependencies/pom.xml`, `lombok.config` | `revision` (`2026.06-SNAPSHOT`), Java 17 target, HuaweiCloud and Aliyun Maven mirrors, annotation processor ordering, Lombok behavior |
| Backend Runtime | Spring Boot profile YAML files (default, dev, local) (`README.md`) | MySQL Druid datasource, Redis, file storage, SMS, payment channels, AI keys, IoT brokers, message queues |
| Dynamic App Config | `infra_config` (`docs/infra/api-config.md`) & `ai_api_key` (`sql/mysql/ai.sql`) | Runtime feature toggles, AI provider keys, custom API base URLs, enable flags |
| Admin Frontend | Vite environment profiles (default, dev, local, test, stage, prod) (`README.md`) | Backend API base URL, build mode, tenant headers, feature switches |

### Error Taxonomy

- **Global Codes (`GlobalErrorCodeConstants`)**: Standardized system outcomes including `SUCCESS` and `BAD_REQUEST`.
- **Module Code Ranges (`ServiceErrorCodeRange`)**: Reserves disjoint numeric ranges per business module so the 15 modules never collide on `ErrorCode.code`.
- **Exception Split**: `ServiceException` (`final extends RuntimeException`) signals expected business rule or validation failures; `ServerException` (`final extends RuntimeException`) signals internal infrastructure faults. Both support fluent `setCode` and `setMessage` builders and serialize into `CommonResult.error(...)`.

### Critical Edge Cases & Operational Hazards

- **Lombok & MapStruct Compilation Ordering**: `pom.xml` must keep `lombok` (`1.18.42`), `lombok-mapstruct-binding` (`0.2.0`), and `mapstruct-processor` (`1.6.3`) together in `annotationProcessorPaths`; removing the binding breaks MapStruct property discovery.
- **Parameter Name Discovery**: `pom.xml` sets `<debug>false</debug>` and explicitly passes `<arg>-parameters</arg>` to `maven-compiler-plugin`, which is mandatory on Spring Boot 3.2+ for controller and AOP reflection.
- **CI-Friendly `${revision}` Resolution**: `flatten-maven-plugin` (`1.7.2`, `flattenMode=oss`) runs in `process-resources` and `clean` to materialize concrete versions in resolved POMs.
- **AI Key Encoding & Seed Credential Hygiene (`sql/mysql/ai.sql`)**: `YiYan` and `XingHuo` store pipe-delimited dual credentials inside `ai_api_key.api_key`, local `Ollama` entries permit blank or `"null"` keys paired with a local `url`, and `FastGPT`, `Dify`, and `Coze` operate under `platform = 'OpenAI'` with custom `url` overrides. All sample keys bundled in `sql/mysql/ai.sql` must be purged or rotated before deployment.
- **Guard Assertions & Null Handling**: Passing `GlobalErrorCodeConstants.SUCCESS` to `CommonResult.error(...)` raises an assertion error via Hutool `Assert.notEquals`. Passing excess arguments to `ServiceExceptionUtil.doFormat` logs an error and preserves unconsumed text safely. Module-specific operational gotchas are cataloged in `docs/ai/pitfalls.md`, `docs/bpm/pitfalls.md`, `docs/crm/pitfalls.md`, `docs/erp/pitfalls.md`, `docs/im/pitfalls.md`, `docs/infra/pitfalls.md`, `docs/iot/pitfalls.md`, `docs/mall/pitfalls.md`, `docs/member/pitfalls.md`, and `docs/mes/pitfalls.md`.

### Packaging & Deployment

- Backend compiles to an executable Spring Boot JAR via `yudao-server/pom.xml` and builds into a container image via `yudao-server/Dockerfile`.
- Frontend builds static assets with Vite via `pnpm`, typically served behind Nginx with TLS termination; Linux, Docker, and Jenkins deployment workflows are supported (`README.md`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

1. **Provision Prerequisites**: Install JDK 17, Maven 3.8+, MySQL 8.2 (`utf8mb4_unicode_ci`, schema `ruoyi-vue-pro`), Redis, and Node.js with `pnpm`.
2. **Initialize Database**: Import base and module MySQL schemas including `sql/mysql/ai.sql` and `sql/mysql/bpm.sql`, then update backend profile YAML datasource, Redis, and external service settings.
3. **Build & Test Backend**:
   - Package all 18 Maven modules: `mvn clean package -DskipTests`
   - Run JUnit 5 test suite (`maven-surefire-plugin` `3.5.3`): `mvn test`
   - Build Docker image: `docker build -f yudao-server/Dockerfile .`
4. **Run Admin Frontend**: From the Vue 3 admin UI directory containing `yudao-ui/yudao-ui-admin-vue3-master/README.md`, execute `pnpm install` followed by `pnpm dev`.

### Ordered Reimplementation Steps

1. **Scaffold Maven Reactor & Toolchain**: Author `pom.xml`, `yudao-dependencies/pom.xml`, and `lombok.config` with exact Java 17, Spring Boot `3.5.15`, `flatten-maven-plugin`, and the four-stage annotation processor pipeline.
2. **Implement `yudao-common` Kernel**: Recreate `CommonResult`, `ErrorCode`, `GlobalErrorCodeConstants`, `ServiceErrorCodeRange`, `ServiceException`, `ServerException`, `ServiceExceptionUtil`, `ArrayValuable`, `KeyValue`, all core enums (`CommonStatusEnum`, `DateIntervalEnum`, `DocumentEnum`, `RpcConstants`, `TerminalEnum`, `UserTypeEnum`, `WebFilterOrderEnum`), and all seven `*CommonApi` SPI interfaces and DTOs.
3. **Build Framework Starters (`yudao-framework/pom.xml`)**: Implement filter ordering (`WebFilterOrderEnum`), global exception translation to `CommonResult`, MyBatis Plus tenant and soft-delete interceptors, department data-permission SQL rewriting (`DeptDataPermissionRespDTO`), Redis caching, Spring Security RBAC, async executors, and SpringDoc + Knife4j.
4. **Implement Foundation Modules**: Build `yudao-module-system` (implementing OAuth2 token, permission, tenant, dict, and operate-log SPIs) and `yudao-module-infra` (implementing API access and error log SPIs, file storage, `infra_config`, Quartz scheduler, and codegen).
5. **Implement Core Shared & Vertical Domains**: Follow the dependency DAG (`docs/README.md`) — first `pay`, `member`, `bpm` (Flowable + `sql/mysql/bpm.sql`), `report`, and `mp`; next `mall`, `crm`, `erp`, `iot`, `mes`, `wms`, `im` (with `script/livekit-poc/README.md`), and `ai` (Spring AI `AiModelFactoryImpl`, `Singleton.get()` caching, SSE chat, RAG, and `sql/mysql/ai.sql`). Enforce `controller`, `service`, `dal`, `dataobject`, `vo`, `convert`, `enums`, `api` layering and synchronized SQL, menu, permission, and dictionary records for every new feature.
6. **Assemble Server & Frontend**: Wire all modules in `yudao-server/pom.xml` and `yudao-server/Dockerfile`, then connect the Vue 3 + Element Plus + Pinia + Vue Router admin SPA (`yudao-ui/yudao-ui-admin-vue3-master/README.md`).

### Grounded Source Provenance

- **Root Manifests, Configs, & Docs**: `pom.xml`, `yudao-dependencies/pom.xml`, `yudao-framework/pom.xml`, `yudao-server/pom.xml`, `yudao-server/Dockerfile`, `lombok.config`, `.gitignore`, `LICENSE`, `README.md`, `CLAUDE.md`, `docs阅读文档.md`, `skills/index.yaml`, `AI维护说明/Gao-EIMS-Yudao后续开发调试维护AI提示词.md`, `AI维护说明/Gao-EIMS-Yudao项目手册阅读摘要.md`, `AI维护说明/Skill导入说明.md`, `script/livekit-poc/README.md`.
- **Module POMs**: `yudao-module-system/pom.xml`, `yudao-module-infra/pom.xml`, `yudao-module-member/pom.xml`, `yudao-module-pay/pom.xml`, `yudao-module-bpm/pom.xml`, `yudao-module-report/pom.xml`, `yudao-module-mp/pom.xml`, `yudao-module-mall/pom.xml`, `yudao-module-crm/pom.xml`, `yudao-module-erp/pom.xml`, `yudao-module-iot/pom.xml`, `yudao-module-mes/pom.xml`, `yudao-module-wms/pom.xml`, `yudao-module-im/pom.xml`, `yudao-module-ai/pom.xml`.
- **SQL Schemas & UI**: `sql/mysql/ai.sql`, `sql/mysql/bpm.sql`, `yudao-ui/yudao-ui-admin-vue3-master/README.md`, `yudao-ui/yudao-ui-admin-vue3-master/src/views/im/manager/statistics/components/OverviewCards.vue`.
- **Module Documentation**: `docs/README.md`, `docs/ai/README.md`, `docs/ai/api-chat.md`, `docs/ai/api-image.md`, `docs/ai/api-knowledge.md`, `docs/ai/api-mindmap.md`, `docs/ai/api-model.md`, `docs/ai/api-music.md`, `docs/ai/api-workflow.md`, `docs/ai/api-write.md`, `docs/ai/data-model.md`, `docs/ai/pitfalls.md`, plus sibling module docs (`docs/bpm/README.md`, `docs/bpm/pitfalls.md`, `docs/crm/README.md`, `docs/crm/pitfalls.md`, `docs/erp/README.md`, `docs/erp/pitfalls.md`, `docs/im/README.md`, `docs/im/api-rtc.md`, `docs/im/pitfalls.md`, `docs/infra/README.md`, `docs/infra/api-codegen.md`, `docs/infra/api-config.md`, `docs/infra/api-file.md`, `docs/infra/api-job.md`, `docs/infra/api-log.md`, `docs/infra/pitfalls.md`, `docs/iot/README.md`, `docs/iot/pitfalls.md`, `docs/mall/README.md`, `docs/mall/pitfalls.md`, `docs/member/README.md`, `docs/member/pitfalls.md`, `docs/mes/README.md`, `docs/mes/pitfalls.md`, `docs/mp/README.md`, `docs/pay/README.md`, `docs/report/README.md`, `docs/system/README.md`, `docs/wms/README.md`).
- **Inspected Java Core Modules**: `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiAccessLogCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/ApiErrorLogCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiAccessLogCreateReqDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/infra/logger/dto/ApiErrorLogCreateReqDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/DictDataCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/dict/dto/DictDataRespDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/OperateLogCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/logger/dto/OperateLogCreateReqDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/OAuth2TokenCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCheckRespDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenCreateReqDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/oauth2/dto/OAuth2AccessTokenRespDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/permission/PermissionCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/permission/dto/DeptDataPermissionRespDTO.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/biz/system/tenant/TenantCommonApi.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/core/ArrayValuable.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/core/KeyValue.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/CommonStatusEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/DateIntervalEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/DocumentEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/RpcConstants.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/TerminalEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/UserTypeEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/enums/WebFilterOrderEnum.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/ErrorCode.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/ServerException.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/ServiceException.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/enums/GlobalErrorCodeConstants.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/enums/ServiceErrorCodeRange.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/exception/util/ServiceExceptionUtil.java`, `yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/pojo/CommonResult.java`.
- **Inspected Symbols**: `ApiAccessLogCommonApi` (`createApiAccessLog`, `createApiAccessLogAsync`), `ApiErrorLogCommonApi` (`createApiErrorLog`, `createApiErrorLogAsync`), `ApiAccessLogCreateReqDTO`, `ApiErrorLogCreateReqDTO`, `DictDataCommonApi` (`getDictDataList`), `DictDataRespDTO`, `OperateLogCommonApi` (`createOperateLog`, `createOperateLogAsync`), `OperateLogCreateReqDTO`, `OAuth2TokenCommonApi` (`createAccessToken`, `checkAccessToken`, `removeAccessToken`, `refreshAccessToken`), `OAuth2AccessTokenCheckRespDTO`, `OAuth2AccessTokenCreateReqDTO`, `OAuth2AccessTokenRespDTO`, `PermissionCommonApi` (`hasAnyPermissions`, `hasAnyRoles`, `getDeptDataPermission`), `DeptDataPermissionRespDTO`, `TenantCommonApi` (`getTenantIdList`, `validateTenant`), `ArrayValuable` (`array`), `KeyValue`, `CommonStatusEnum` (`isEnable`, `isDisable`), `DateIntervalEnum` (`valueOf`), `DocumentEnum`, `RpcConstants`, `TerminalEnum`, `UserTypeEnum` (`valueOf`), `WebFilterOrderEnum`, `ErrorCode`, `ServerException` (`getCode`, `setCode`, `getMessage`, `setMessage`), `ServiceException` (`getCode`, `setCode`, `getMessage`, `setMessage`), `GlobalErrorCodeConstants`, `ServiceErrorCodeRange`, `ServiceExceptionUtil` (`exception`, `exception0`, `invalidParamException`, `doFormat`), `CommonResult` (`error`, `success`, `isSuccess`, `isError`, `checkError`, `getCheckedData`).