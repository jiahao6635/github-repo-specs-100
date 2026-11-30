# Mikkomario/Utopia-Scala — Reimplementation Specification

- **Rank**: 61
- **Repository**: `Mikkomario/Utopia-Scala`
- **URL**: https://github.com/Mikkomario/Utopia-Scala
- **Commit / Snapshot**: `e53914a369e52423846b00bbea37c55b7a6da414` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

Utopia-Scala is a modular Scala and Java framework monorepo providing composable abstractions across core functional utilities, typeless value modeling, JSON parsing, 2D vector geometry, MySQL and MariaDB persistence, HTTP client and server stacks, OAuth workflow state management, PDF manipulation, and non-Swing desktop GUIs (`README.md`).

Its design follows a three-layer abstraction philosophy:
- **Layer 1 (Principles)**: Pure traits defining generic contracts (such as `HasHeaders`, `Headered`, `HeaderLike`, `HeaderValue`, and `OpenEnumerationValue`).
- **Layer 2 (Procedures and Formulas)**: Configurable reusable types and factories (`Headers`, `ContentType`, `HeaderValues`, `StreamingServerSentEvent`, `Status`, `Vault`, `Nexus`, `Firmament`).
- **Layer 3 (Concrete Implementations)**: Application-ready adapters and domain schemas (`NexusForTomcat`, `Disciple`, `Annex`, `Ambassador`, `Citadel`, `Exodus`, `Reach`).

**Scope and Non-Goals**:
- Provides reusable JVM libraries and relational schemas with minimal external library coupling; third-party integrations (`Disciple` over Apache HttpClient, `NexusForTomcat` over Apache Tomcat) isolate vendor specifics behind Utopia interfaces.
- Excludes standalone code-generation CLIs (Vault Coder and Reach Coder reside in the separate `Utopia-Coder` repository referenced by `README.md`) and avoids Swing lock-in for modern UI development (`Reach`).

## 2. Tech Stack, Runtime, and Dependencies

Utopia-Scala targets **Scala SDK v2.13** (specifically compiled with **Scala v2.13.14**) on **Java JDK 8** (`README.md`). Across the 5,619-file monorepo (MIT license), source code comprises 3,637 Scala files (12,312,077 bytes), 1,055 Java files (7,854,298 bytes), 66 HTML files (68,575 bytes), 33 SQL scripts, and 1 Bash script. Module layout and compiler settings are managed as an IntelliJ IDEA multi-module workspace (`.idea/modules.xml`, `.idea/scala_compiler.xml`, `.idea/scala_settings.xml`, `.idea/misc.xml`, `.idea/uiDesigner.xml`, `.idea/vcs.xml`), while the vendored Apache PDFBox 3.0.3 subproject inside `Manuscript` uses Maven POMs.

| Component or Dependency | Version or Spec | Scope and Role | Grounded Source |
| :--- | :--- | :--- | :--- |
| Scala SDK | 2.13.14 (2.13 series) | Primary framework runtime and implicit typeclass ecosystem | `README.md`, `.idea/scala_compiler.xml` |
| Java JDK | JDK 8 | Bytecode target; caps Lucene at 7.7.2 (Lucene 8 requires JDK 11) | `README.md`, `Manuscript/lib/pdfbox/src/examples/pom.xml` |
| MySQL and MariaDB | InnoDB, `utf8_general_ci` | Relational storage for `Vault`, `Trove`, `Ambassador`, `Citadel`, `Exodus` | `Trove/sql/createDatabaseVersionTable.sql`, `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` |
| Apache Tomcat and Servlet API | `javax.servlet-api` 4.0.1 | Servlet deployment host for `NexusForTomcat` and `Exodus` | `NexusForTomcat/web-example.xml`, `Exodus-Test-Server/web.xml`, `Manuscript/lib/pdfbox/src/examples/pom.xml` |
| Apache HttpClient | 4.5 series | Underlying HTTP client transport wrapped by `Disciple` and `Annex` | `README.md` |
| Apache PDFBox and FontBox | 3.0.3 | Vendored Java PDF, font, XMP (`xmpbox`), `preflight`, and `pdfbox-tools` suite | `Manuscript/lib/pdfbox/src/pom.xml`, `Manuscript/lib/pdfbox/src/fontbox/pom.xml`, `Manuscript/lib/pdfbox/src/examples/pom.xml` |
| Bouncy Castle, Lucene, Ant | Lucene 7.7.2, Ant 1.10.14 | Crypto (`bcprov-jdk18on`, `bcpkix-jdk18on`), indexing, build utilities in PDFBox examples | `Manuscript/lib/pdfbox/src/examples/pom.xml` |
| Test Tooling (PDFBox) | JUnit Jupiter, VeraPDF 1.26.1 | `commons-net` 3.11.1, `log4j-core`, `log4j-jcl`, `geronimo-jaxrs_1.1_spec` 1.0 | `Manuscript/lib/pdfbox/src/examples/pom.xml` |

## 3. Architecture, Directory Layout, and Module Structure

The repository is structured as sibling top-level module directories sharing a single root foundation (`Flow`) and communicating through strongly typed immutable value objects, `ModelConvertible` serialization, and reactive `Changing` pointers. All modules reuse `Flow` idioms (`OpenEnumeration`, `EqualsBy`, `ApproxSelfEquals`, `MaybeEmpty`, `Lazy`, `UncertainBoolean`, `Value`, `Model`, `Constant`, `Pair`, `Single`, `Empty`, `Mutate`, `Regex`, `Now`).

| Architectural Layer | Module | Responsibility | Grounded Paths |
| :--- | :--- | :--- | :--- |
| Foundation | `Flow` | Core collections, typeless `Value` and `Model`, equality, open enums, reactive pointers, time, regex | `Flow/README.md` |
| Foundation | `BunnyMunch`, `Paradigm` | Lightweight JSON parser (`BunnyMunch`); vector math and 2D geometry (`Paradigm`) | `BunnyMunch/README.md`, `Paradigm/README.md` |
| HTTP Shared Core | `Access` | Shared client and server HTTP primitives: `Headers`, `ContentType`, `Cookie`, `Method`, `Status`, `StatusGroup`, `Header` AST, SSE models, `ContentTypeException` | `Access/README.md`, `Access/src/utopia/access/model/Headers.scala`, `Access/src/utopia/access/model/ContentType.scala`, `Access/src/utopia/access/model/Cookie.scala`, `Access/src/utopia/access/model/event/ServerSentEvent.scala`, `Access/src/utopia/access/model/header/Header.scala` |
| HTTP Server | `Nexus`, `NexusForTomcat`, `Nexus-Test-Server` | RESTful API routing framework, Tomcat servlet bridge, and test server harness | `Nexus/README.md`, `NexusForTomcat/README.md`, `NexusForTomcat/web-example.xml`, `Nexus-Test-Server/README.md` |
| HTTP Client | `Disciple`, `Annex` | Apache HttpClient wrapper and offline-resilient request queue extension | `Disciple/README.md`, `Annex/README.md` |
| Persistence | `Vault`, `Trove` | SQL-abstracting MySQL and MariaDB access (`Vault`) and embedded MariaDB host with version tracking (`Trove`) | `Vault/README.md`, `Vault/test-data/sql/test1.sql`, `Trove/README.md`, `Trove/sql/createDatabaseVersionTable.sql` |
| Identity and OAuth | `Citadel`, `Ambassador`, `Exodus` | User and authorization schema (`Citadel` + description importer), OAuth 2.0 flow persistence (`Ambassador`), servlet backend (`Exodus` + test server) | `Citadel/README.md`, `Citadel-Description-Importer/README.md`, `Citadel/data/sql/citadel-db-structure-v2.1.sql`, `Ambassador/README.md`, `Ambassador/data/sql/ambassador-db-structure-v2.0.sql`, `Exodus/README.md`, `Exodus/data/sql/exodus-db-structure-v4.0.sql`, `Exodus-Test-Server/web.xml` |
| GUI Stack | `Genesis`, `Firmament`, `Reach`, `Reflection`, `Reach-in-Reflection` | Event and drawing core (`SpecificKeyEvent`), shared layout traits, non-Swing UI library, companion layout toolkit, and bridge | `Genesis/README.md`, `Genesis/src/utopia/genesis/handling/event/keyboard/SpecificKeyEvent.scala`, `Firmament/README.md`, `Reach/README.md`, `Reflection/README.md`, `Reach-in-Reflection/README.md` |
| Document and Domain | `Manuscript`, `Scribe`, and auxiliary modules | PDF processing (vendored PDFBox 3.0.3), multi-tier `Scribe` (Core, Api, Client), plus `Conflict`, `Courier`, `Echo`, `Inception`, `Journey`, `Logos`, `Metropolis`, `Terra` | `Manuscript/README.md`, `Manuscript/lib/pdfbox/src/pom.xml`, `Scribe/Scribe-Core/README.md`, `Scribe/Scribe-Api/README.md`, `Scribe/Scribe-Client/README.md`, `Conflict/README.md`, `Courier/README.md`, `Echo/README.md`, `Inception/README.md`, `Journey/README.md`, `Logos/README.md`, `Metropolis/README.md`, `Terra/README.md` |
| Workspace and Fixtures | Root and IDE | IntelliJ module registry, Scala compiler config, ignore rules, XML and SQL test fixtures | `.idea/modules.xml`, `.idea/scala_compiler.xml`, `.gitignore`, `test/XmlTest.xml`, `Vault/test-data/sql/test5-length-rules.sql` |

## 4. Entry Points and Execution Flow

Utopia-Scala is a library ecosystem without a single monolithic CLI binary. Execution enters through four primary integration surfaces:

1. **HTTP Modeling and Codec Entry Points (`Access`)**:
   - Host servers (`Nexus`) and clients (`Disciple`, `Annex`) construct headers via `Headers.apply`, `Headers.parseFrom`, `Headers.currentDateHeaders`, or the `headersAsInstance` implicit conversion (`Access/src/utopia/access/model/Headers.scala`).
   - Media types enter via `ContentType.parse`, `ContentType.guessFrom`, or the DSL constructor `ContentCategory` method `/` (`Access/src/utopia/access/model/ContentType.scala`, `Access/src/utopia/access/model/enumeration/ContentCategory.scala`).
   - Structured header entries enter through `Header.apply`, `Header.parsed`, `Header.empty`, `HeaderValue.apply`, `HeaderValues.apply`, `GenericHeaderValue`, and `EmptyHeaderValue.apply`.
   - Cookie models deserialize through `Cookie.apply(HasProperties)` (`Access/src/utopia/access/model/Cookie.scala`).

2. **Servlet Container Lifecycle (`NexusForTomcat` and `Exodus`)**:
   - Apache Tomcat boots the web application descriptor (`NexusForTomcat/web-example.xml` or `Exodus-Test-Server/web.xml`), dispatches incoming HTTP requests into `Nexus`, maps raw servlet headers, cookies, method strings, and status codes through `Access` (`Method.apply`, `Headers.apply`, `Status.apply`), and writes negotiated responses back via `ContentType` and `Headers`.

3. **Reactive Server-Sent Event Consumption (`Access`)**:
   - Streaming HTTP readers bind live `Flow` `Changing` pointers and `Flag` signals into `StreamingServerSentEvent` (`Access/src/utopia/access/model/event/StreamingServerSentEvent.scala`).
   - Downstream consumers inspect reactive fields (`eventType`, `data`, `lastData`, `dataEntryCount`, `id`, `completed`, `incomplete`) or capture an immutable `ServerSentEvent` snapshot via `StreamingServerSentEvent.current` (`Access/src/utopia/access/model/event/ServerSentEvent.scala`).

4. **Database Bootstrap and OAuth Lifecycle (`Trove`, `Citadel`, `Ambassador`)**:
   - Embedded or external MariaDB initializes version tracking (`Trove/sql/createDatabaseVersionTable.sql`), installs `Citadel` user tables (`Citadel/data/sql/citadel-db-structure-v2.1.sql`), and installs `Ambassador` OAuth tables (`Ambassador/data/sql/ambassador-db-structure-v2.0.sql`).
   - Authenticated users either initiate a prepared OAuth handshake (`oauth_preparation` -> `oauth_redirect` -> callback completion) or arrive unsolicited from a third-party OAuth provider (`incomplete_oauth` -> `incomplete_oauth_login`).

## 5. Core Data Models, Schemas, and State

### 5.1 `Access` HTTP Domain Models

Core immutable types and trait hierarchies defined under `utopia.access.model`:

```scala
case class ContentType(category: ContentCategory, subType: String,
  parameters: Map[String, String] = Map()) extends ApproxSelfEquals[ContentType]

case class Cookie(name: String, value: Value, lifeLimitSeconds: Option[Int] = None,
  isSecure: Boolean = false) extends ModelConvertible

case class Headers private(fields: Map[String, String])
  extends ModelConvertible with MaybeEmpty[Headers]

class Status(val name: String, val code: Int,
  val isTemporary: UncertainBoolean = UncertainBoolean,
  val doNotRepeat: UncertainBoolean = UncertainBoolean) extends EqualsBy

case class ServerSentEvent(eventType: String = "", data: Value = Value.empty,
  dataEntryCount: Int = 0, id: String = "", completed: Boolean = true)
  extends MaybeEmpty[ServerSentEvent]

class StreamingServerSentEvent(val typePointer: Changing[String],
  val dataPointer: Changing[Value], val lastDataPointer: Changing[Value],
  val dataEntryCountPointer: Changing[Int], val nonEmptyFlag: Flag, ...)
  extends MaybeEmpty[StreamingServerSentEvent]
```

**Header Value AST and Mixins**:
- `HasHeaders` declares `def headers: Headers`; `Headered` extends immutable modification via `withHeaders(headers: Headers, overwrite: Boolean = false): Repr`, `mapHeaders(f: Mutate[Headers])`, and `withoutHeaders`.
- `HeaderLike` models a named typed header (`name: String`, `toConstant: Constant`, `equalsProperties = Pair(name, value)`); `Header[+A]` adds `map[B](f: HeaderValue[A] => HeaderValue[B]): Header[B]` backed by `private class _Header[+A]`.
- `HeaderValue[+A]` pairs raw wire `text: String`, strongly typed `parsed: A`, and `Flow` `toValue: Value`, with four concrete forms: eager `_HeaderValue[+A]`, deferred `LazyHeaderValue[+A](lazyParsed: Lazy[A], toText: A => String, convert: A => Value)`, empty `_EmptyHeaderValue[+A]` (`text = ""`, `toValue = Value.empty`), untyped `GenericHeaderValue(value: Value)` (extending `MappableHeaderValue` and `View[Value]`), and delimited collection `HeaderValues[A]` backed by `_HeaderValues[A]` (`separator: String`, `itemToText`, `itemToValue`).

**Domain Invariants**:
- `Headers` keeps constructor `private`, ensuring keys in `fields` are normalized via `toLowerCase` during construction and mutation.
- `ContentCategory.Custom.apply` strips any leading `"X-"` (`name.notStartingWith("X-")`), and `toString` prepends `"X-"` iff `isCustom` is true; equality compares `Pair(name, isCustom)`.
- `Method` equality compares `Single(identifier)` where `identifier == name`; unknown HTTP verbs instantiate `private class PlaceholderMethod(name)`.
- `Status` equality keys exclusively on `Single(code)`; `isSuccess` holds iff `code < 400` and `isFailure` iff `code >= 400`. `isTemporary` and `doNotRepeat` store three-state `UncertainBoolean` hints for retry policies.
- `ServerSentEvent.isEmpty` delegates to `data.isEmpty`; `StreamingServerSentEvent.isEmpty` delegates to `nonEmptyFlag.isNotSet`, and `completed` delegates to `completionFlag.isSet`.

### 5.2 Relational Database Schemas (`Trove` and `Ambassador`)

All tables use `Engine=InnoDB`, `utf8` charset, `utf8_general_ci` collation, `INT AUTO_INCREMENT` primary keys, and `ON DELETE CASCADE` foreign keys.

| Table | Source File | Primary Fields and Defaults | Foreign Keys and Indexes |
| :--- | :--- | :--- | :--- |
| `database_version` | `Trove/sql/createDatabaseVersionTable.sql` | `id`, `version VARCHAR(16)`, `created TIMESTAMP` | `dv_version_idx (version)`, `dv_creation_idx (created)` |
| `oauth_service` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `id`, `name VARCHAR(64)`, `created` | `oase_name_idx (name)` |
| `oauth_service_settings` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `service_id`, `client_id(128)`, `client_secret(128)`, `authentication_url(128)`, `token_url(128)`, `redirect_url(128)`, nullable `incomplete_auth_redirect_url(255)`, nullable `default_completion_redirect_url(255)`, TTL mins: `preparation=5`, `redirect=15`, `incomplete_auth=30`, `default_session=1320` | FK `service_id -> oauth_service(id)` CASCADE; `oss_created_idx (created)` |
| `incomplete_oauth` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `service_id`, `code VARCHAR(255)`, `token VARCHAR(64)`, `expires DATETIME`, `created` | FK `service_id -> oauth_service(id)` CASCADE; indexes on `token`, `expires`, `created` |
| `oauth_preparation` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `user_id`, `token VARCHAR(64)`, `expires DATETIME`, nullable `client_state VARCHAR(2048)`, `created` | FK `user_id -> user(id)` CASCADE; `op_created_idx`, `op_combo_1_idx (expires, token)` |
| `incomplete_oauth_login` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `auth_id`, `user_id`, `created`, `was_success BOOLEAN DEFAULT FALSE` | FKs `auth_id -> incomplete_oauth(id)`, `user_id -> user(id)` CASCADE; `iol_created_idx` |
| `oauth_completion_redirect_target` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `preparation_id`, `url VARCHAR(255)`, nullable `result_state_filter BOOLEAN`, `is_limited_to_denials BOOLEAN DEFAULT FALSE` | FK `preparation_id -> oauth_preparation(id)` CASCADE; `ocrt_combo_1_idx (result_state_filter, is_limited_to_denials)` |
| `oauth_preparation_scope` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `preparation_id`, `scope_id` | FKs `preparation_id -> oauth_preparation(id)`, `scope_id -> oauth_scope(id)` CASCADE |
| `oauth_redirect` | `Ambassador/data/sql/ambassador-db-structure-v2.0.sql` | `preparation_id`, `token VARCHAR(64)`, `expires DATETIME`, `created` | FK `preparation_id -> oauth_preparation(id)` CASCADE; indexes on `token`, `expires`, `created` |

```sql
CREATE TABLE `oauth_completion_redirect_target` (
  `id` INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `preparation_id` INT NOT NULL,
  `url` VARCHAR(255) NOT NULL,
  `result_state_filter` BOOLEAN,
  `is_limited_to_denials` BOOLEAN NOT NULL DEFAULT FALSE,
  INDEX ocrt_combo_1_idx (result_state_filter, is_limited_to_denials),
  CONSTRAINT ocrt_op_preparation_ref_fk
    FOREIGN KEY ocrt_op_preparation_ref_idx (preparation_id)
    REFERENCES `oauth_preparation`(`id`) ON DELETE CASCADE
) Engine=InnoDB DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 `Access` Public Scala API Surface

| Source Path | Symbol and Signature | Behavior and Contract |
| :--- | :--- | :--- |
| `Access/src/utopia/access/model/ContentType.scala` | `parse(typeString: String): Option[ContentType]` | Splits category, subtype, and `;key=value` parameters; returns `None` if subtype missing |
| `Access/src/utopia/access/model/ContentType.scala` | `guessFrom(fileName: String): Option[ContentType]` | Infers MIME type via `URLConnection.guessContentTypeFromName`, then delegates to `parse` |
| `Access/src/utopia/access/model/ContentType.scala` | `contains(other: ContentType)`, `overlapsWith(other: ContentType)` | Wildcard (`_any`) and case-insensitive (`~==`) subtype containment and overlap checks |
| `Access/src/utopia/access/model/ContentType.scala` | `withCharset`, `withDefaultCharset`, `withCharsetSpecified`, `charsetOrUtf8` | Manages `charset` parameter with lazy fallback and `StandardCharsets.UTF_8` default |
| `Access/src/utopia/access/model/Headers.scala` | `apply(fields)`, `parseFrom(model: HasProperties)`, `currentDateHeaders` | Constructs normalized `Headers` from maps, `Flow` models, or current timestamp |
| `Access/src/utopia/access/model/Headers.scala` | `get`, `apply`, `contains`, `isDefined`, `+`, `++` | Case-insensitive header lookup and separator-aware appending (default separator `","`) |
| `Access/src/utopia/access/model/Headers.scala` | `splitValues`, `splitValuesIterator`, `commaSeparatedValues` | Regex-delimited header value splitting and lazy iteration |
| `Access/src/utopia/access/model/Headers.scala` | `basicAuthorization`, `bearerAuthorization`, `containsBearerAuthorization`, `authorization`, `containsAuthorization` | Extracts raw `Authorization`, decodes `Basic` UTF-8 credentials pair, extracts `Bearer` token |
| `Access/src/utopia/access/model/Headers.scala` | `contentLength`, `isContentLengthProvided`, `isChunked`, `location`, `lastModified`, `ifModifiedSince`, `hasDate`, `withCurrentDate` | Typed HTTP metadata accessors for payload framing, caching, and redirection |
| `Access/src/utopia/access/model/Headers.scala` | `acceptedLanguages`, `preferredLanguage`, `preferredCharsetOrUTF8`, `charset`, `charsetOrUtf8`, `codec` | Negotiation accessors for language, character set, and Scala `Codec` |
| `Access/src/utopia/access/model/Cookie.scala` | `apply(model: HasProperties): Try[Cookie]`, `toModel` | Round-trips `Cookie` with `Model` properties `"name"`, `"value"`, `"life_limit_seconds"`, `"secure"` |
| `Access/src/utopia/access/model/enumeration/ContentCategory.scala` | `apply(category: String)`, `findFor(identifier: String)`, `def /(subType: String)` | Resolves known category or `Custom`, and constructs `ContentType(this, subType)` |
| `Access/src/utopia/access/model/enumeration/Method.scala` | `apply(method: String)` | Looks up standard HTTP method or wraps unrecognized verb in `PlaceholderMethod` |
| `Access/src/utopia/access/model/enumeration/Status.scala` | `apply(code: Int)`, `isSuccess`, `isFailure` | Resolves known `Status` or creates `new Status("Other", code)` |
| `Access/src/utopia/access/model/enumeration/StatusGroup.scala` | `forCode(statusCode: Int): StatusGroup` | Classifies numeric HTTP status codes into 6 groups |
| `Access/src/utopia/access/model/header/Header.scala` | `empty`, `apply`, `parsed`, `map` | Constructs and transforms typed `Header[A]` wrappers |
| `Access/src/utopia/access/model/header/HeaderValue.scala` | `empty`, `apply`, `mapText`, `mapParsed` | Eager and lazy (`LazyHeaderValue`) header value transformations |
| `Access/src/utopia/access/model/header/HeaderValues.scala` | `apply(values, separator)`, `mapEach` | Joins multi-item header sequences with configurable delimiter |
| `Access/src/utopia/access/model/error/ContentTypeException.scala` | `notAccepted(proposed, allowed)` | Constructs descriptive `ContentTypeException` for media-type rejection |

### 6.2 HTTP Status Classification and Wire Protocols

**Status Code Mapping** (`StatusGroup.forCode` and `Status`):

| Code Range | `StatusGroup` | `Status.isSuccess` | `Status.isFailure` |
| :--- | :--- | :--- | :--- |
| `< 100` | `Custom` | `true` | `false` |
| `100` to `199` | `Information` | `true` | `false` |
| `200` to `299` | `Success` | `true` | `false` |
| `300` to `399` | `Redirect` | `true` | `false` |
| `400` to `499` | `ClientError` | `false` | `true` |
| `500` to `599` | `ServerError` | `false` | `true` |
| `>= 600` | `Custom` | `false` | `true` |

**Wire Formats and Protocols**:
- **Basic Authorization**: Parses `Authorization` values formatted as `Basic <base64>` where `<base64>` decodes as UTF-8 `<username>:<password>` (`Headers.basicAuthorization`).
- **MIME Media Type**: Serialized by `ContentType.toString` as `<category>` followed by literal slash, `<subType>`, and zero or more `;<key>=<value>` parameters; custom categories render as `X-<name>`.
- **Cookie Model JSON Schema**: Serialized via `Cookie.toModel` as an object containing required string `name`, dynamic `value`, optional integer `life_limit_seconds`, and boolean `secure`.
- **Server-Sent Events (SSE)**: Tracks `eventType`, accumulated `data` (`Value`), most recent chunk `lastData`, integer `dataEntryCount`, string `id`, and boolean `completed` state.
- **OAuth 2.0 Redirect Endpoints (`Ambassador`)**: Configured dynamically per provider in `oauth_service_settings`, connecting external authorization endpoints (for example, `GET https://provider.example.com/oauth/authorize` in `authentication_url`), token exchange endpoints (for example, `POST https://provider.example.com/oauth/token` in `token_url`), local callback endpoints (for example, `GET https://api.example.com/oauth/callback` in `redirect_url`), and frontend completion URLs (`default_completion_redirect_url`, `incomplete_auth_redirect_url`).
- **Servlet Descriptor Interface**: `NexusForTomcat/web-example.xml` and `Exodus-Test-Server/web.xml` expose standard Java Servlet deployment bindings for Apache Tomcat. No standalone CLI commands or exit codes are defined in this repository.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 `ContentType` Parsing, Serialization, and Matching

Implemented in `Access/src/utopia/access/model/ContentType.scala` and `Access/src/utopia/access/model/enumeration/ContentCategory.scala`:

```scala
def parse(typeString: String): Option[ContentType] = {
  val (category, afterCategory) = typeString.splitAtFirst("/").toTuple
  if (afterCategory.isEmpty) None
  else {
    val parts = afterCategory.split(";")
    val params = if (parts.length < 2) Map.empty[String, String]
      else parts.view.tail.map(_.splitAtFirst("=").toTuple).toMap
    Some(ContentType(ContentCategory(category), parts.head, params))
  }
}

def contains(other: ContentType): Boolean =
  category == other.category && (subType == _any || (subType ~== other.subType))

def overlapsWith(other: ContentType): Boolean =
  category == other.category &&
    ((subType ~== other.subType) || subType == _any || other.subType == _any)
```

- `ContentCategory.findFor(identifier)` strips a leading `"X-"` before searching registered enum values; `ContentCategory.apply` falls back to `Custom(category)` (which also strips `"X-"` to avoid duplicate prefixes in `toString`).
- `approxEqualsFunction` delegates to `ContentType.haveSameType`, ignoring parameter maps for approximate equality while preserving full case-class equality on `parameters`.
- `withDefaultCharset(charset: => Charset)` evaluates its call-by-name argument only when `this.charset.isDefined` is false; `withCharsetSpecified(implicit codec: Codec)` delegates to `withDefaultCharset(codec.charSet)`.

### 7.2 `Headers` Normalization, Merging, Weight Negotiation, and Auth Decoding

Implemented in `Access/src/utopia/access/model/Headers.scala`:
1. **Model Ingestion (`parseFrom`)**: Iterates `model.nonEmptyPropertiesIterator`, retains properties convertible to `String`, lowercases each property name, and stores into `fields`.
2. **Separator-Aware Appending (`+` and `withHeaderAdded`)**: Queries `get(headerName)`. If `Some(existingValue)`, stores `headerName.toLowerCase -> (existingValue + separator + value)`; if `None`, inserts `headerName.toLowerCase -> value`. Default separator is `","`.
3. **Quality-Weight Parsing (`weightedValues` and `selectType`)**: Splits comma-separated header entries, splits each entry on `Regex.semicolon` taking at most two tokens, parses the second token as a `Double` defaulting to `1.0`, and maps value to weight. `selectType(primary, secondary, alternative*)` checks `Accept` against prioritized `ContentType` options and falls back to `primary` if none match.
4. **Basic Auth Decoding (`basicAuthorization`)**:

```scala
def basicAuthorization: Option[(String, String)] =
  NotEmpty(authorization).flatMap { auth =>
    val (authType, encodedValue) = auth.splitAtFirst(" ").toTuple
    if (authType ~== "Basic")
      Try(Base64.getDecoder.decode(encodedValue)).toOption.map { bytes =>
        new String(bytes, Codec.UTF8.charSet).splitAtFirst(":").toTuple
      }
    else None
  }
```

### 7.3 Typed Header Evaluation and Reactive SSE Snapshotting

- **Eager vs Lazy Header Values (`HeaderValue.scala`, `HeaderValues.scala`, `HeaderLike.scala`)**: `_HeaderValue` stores precomputed `text` and `parsed`, applying `convert` on `toValue`. `LazyHeaderValue` defers evaluation via `Flow`'s `Lazy[A]`, computing `parsed`, `toText(parsed)`, and `convert(parsed)` only when read. `HeaderValues.text` joins `parsed.iterator.map(itemToText)` with `separator` (default comma), and `mapEach` returns a new `_HeaderValues` without mutating the source sequence. `HeaderLike.toConstant` converts any header into `Constant(name, value.toValue)`.
- **Streaming SSE State Progression (`StreamingServerSentEvent.scala`)**: Rather than buffering an entire event before emission, `StreamingServerSentEvent` exposes live `Changing` pointers (`typePointer`, `dataPointer`, `lastDataPointer`, `dataEntryCountPointer`, `idPointer`) and `Flag` instances (`nonEmptyFlag`, `completionFlag`). Calling `current` atomically captures a point-in-time `ServerSentEvent(eventType, data, dataEntryCount, id, completed)` snapshot.

### 7.4 `Ambassador` OAuth 2.0 State Machine

Driven by `Ambassador/data/sql/ambassador-db-structure-v2.0.sql`:
1. **Prepared OAuth Flow**:
   - Application creates an `oauth_preparation` row for `user_id` with random `token`, optional `client_state`, and `expires = now + preparation_token_duration_minutes` (default 5 min), linking requested scopes in `oauth_preparation_scope` and client redirect rules in `oauth_completion_redirect_target`.
   - When redirecting the user to `oauth_service_settings.authentication_url`, the service inserts an `oauth_redirect` row (`expires = now + redirect_token_duration_minutes`, default 15 min), closing the linked `oauth_preparation`.
   - When the user returns to `redirect_url`, the service validates `oauth_redirect.token` and `expires`, records the completion outcome (`did_receive_code`), exchanges the code at `token_url`, and resolves the final frontend redirect URL: select an `oauth_completion_redirect_target` matching `(result_state_filter, is_limited_to_denials)` where `result_state_filter = NULL` accepts both success and failure, falling back to `oauth_service_settings.default_completion_redirect_url`, and echo `client_state`.
2. **Incomplete (Third-Party-Initiated) OAuth Flow**:
   - If a user arrives at `redirect_url` with an authorization `code` but no prior `oauth_preparation`, check `oauth_service_settings.incomplete_auth_redirect_url`. If non-null, insert `incomplete_oauth` with `expires = now + incomplete_auth_token_duration_minutes` (default 30 min) and redirect the user to the frontend login URL.
   - Once the user authenticates locally, exchange `code` at `token_url` (applying `default_session_duration_minutes`, default 1320 min) and record the outcome in `incomplete_oauth_login(auth_id, user_id, was_success)`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Surfaces

| Configuration Key or File | Default or Target | Purpose |
| :--- | :--- | :--- |
| `.idea/scala_compiler.xml`, `.idea/scala_settings.xml`, `.idea/modules.xml` | Scala 2.13.14, JDK 8 | Multi-module IntelliJ compilation and source graph |
| `oauth_service_settings.preparation_token_duration_minutes` | `5` | Validity window for OAuth preparation tokens |
| `oauth_service_settings.redirect_token_duration_minutes` | `15` | Validity window for in-flight OAuth provider redirects |
| `oauth_service_settings.incomplete_auth_token_duration_minutes` | `30` | Validity window for unsolicited third-party OAuth codes |
| `oauth_service_settings.default_session_duration_minutes` | `1320` (22 hours) | Default OAuth session TTL |
| `NexusForTomcat/web-example.xml`, `Exodus-Test-Server/web.xml` | Servlet 4.0.1 | Tomcat servlet mapping and deployment descriptors |
| `Manuscript/lib/pdfbox/src/examples/pom.xml` (`lucene.version`) | `7.7.2` | Pins JDK 8 compatible Lucene alongside PDFBox `3.0.3` |

### 8.2 Error Taxonomy and Boundary Edge Cases

- **Typed Failure (`Try[A]`)**: `Cookie.apply(HasProperties)` returns `Failure` if required property `"name"` cannot convert to `String`. `Headers.basicAuthorization` traps malformed Base64 via `Try(Base64.getDecoder.decode(...)).toOption`, returning `None` instead of throwing.
- **Explicit Absence (`Option[A]`)**: `ContentType.parse` returns `None` when `"/"` is absent or nothing follows `"/"`; `ContentType.guessFrom` returns `None` if `URLConnection.guessContentTypeFromName` returns `null`.
- **Domain Exceptions**: `ContentTypeException.notAccepted(proposed, allowed)` formats three distinct messages depending on `allowed.size`: `0` emits `"Content type <proposed> is not accepted"`; `1` appends `", please use <head>"`; `> 1` appends `", accepted types: [a, b, ...]"`.
- **Graceful Open Enumerations**: Unknown identifiers never throw during parsing; `ContentCategory.apply` returns `Custom`, `Method.apply` returns `PlaceholderMethod`, and `Status.apply` returns `new Status("Other", code)`.
- **Edge Cases and Deprecations**:
  - `ContentType.contains` and `overlapsWith` ignore `parameters` differences; two types differing only in `charset` both contain and overlap each other.
  - `StatusGroup.forCode` routes `< 100` and `>= 600` to `Custom`; `Status.isSuccess` classifies 1xx, 2xx, and 3xx (`< 400`) as success.
  - Setting `oauth_service_settings.incomplete_auth_redirect_url` to `NULL` disables third-party-initiated login; setting `oauth_completion_redirect_target.result_state_filter` to `NULL` matches both success and failure redirects.
  - Deprecated methods retained for migration: `Headers.charsetString` (v1.5.1, use `charset`), `ContentCategory.existingOptions` and `ContentCategory.parse` (v1.6), `Method.parse` (v1.6), and no-op `Status.setup()` (v1.6).
- **Packaging and Deployment**: Modules compile into JVM 8 JARs; `NexusForTomcat` and `Exodus` deploy into Apache Tomcat using `NexusForTomcat/web-example.xml` and `Exodus-Test-Server/web.xml`; database deployments apply ordered InnoDB SQL scripts and track schema revisions in `database_version`.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Database Initialization, and Test Commands

```bash
# 1. Open IntelliJ IDEA workspace (uses .idea/modules.xml and .idea/scala_compiler.xml)
#    Ensure Project SDK = Java JDK 8 and Scala SDK = 2.13.14

# 2. Initialize MySQL or MariaDB schema in foreign-key dependency order
mysql -u root -p utopia_db < Trove/sql/createDatabaseVersionTable.sql
mysql -u root -p utopia_db < Citadel/data/sql/citadel-db-structure-v2.1.sql
mysql -u root -p utopia_db < Citadel/data/sql/citadel-initial-inserts-v2.1.sql
mysql -u root -p utopia_db < Ambassador/data/sql/ambassador-db-structure-v2.0.sql
mysql -u root -p utopia_db < Ambassador/data/sql/ambassador-initial-inserts-v2.1.sql
mysql -u root -p utopia_db < Exodus/data/sql/exodus-db-structure-v4.0.sql
mysql -u root -p utopia_db < Exodus/data/sql/exodus-initial-inserts-v4.0.sql

# 3. Load Vault SQL test fixtures for database integration testing
mysql -u root -p utopia_test < Vault/test-data/sql/test1.sql
mysql -u root -p utopia_test < Vault/test-data/sql/test4-date-time.sql
mysql -u root -p utopia_test < Vault/test-data/sql/test5-length-rules.sql

# 4. Build vendored Apache PDFBox 3.0.3 modules under Manuscript (JDK 8 + Maven)
mvn -f Manuscript/lib/pdfbox/src/pom.xml test-compile
```

For upgrading existing `Citadel` installations, run `Citadel/data/sql/updates/db-changes-v1-to-v1.2.sql` and `Citadel/data/sql/updates/citadel-db-update-v2.0-to-v2.1.sql` sequentially. XML parsing tests use `test/XmlTest.xml`.

### 9.2 Ordered Reimplementation Steps

1. **Core Foundation (`Flow`, `BunnyMunch`, `Paradigm`)**: Implement typeless `Value`, `Constant`, `Model`, `ModelConvertible`, `FromModelFactory`, `SureFromModelFactory`, `OpenEnumeration`, `EqualsBy`, `ApproxSelfEquals`, `MaybeEmpty`, `UncertainBoolean`, `Lazy`, reactive `Changing` and `Flag` pointers, `Regex`, `Now`, JSON parser (`BunnyMunch`), and 2D vector geometry (`Paradigm`).
2. **HTTP Core (`Access`)**: Implement `ContentCategory`, `ContentType`, `Method`, `Status`, `StatusGroup`, `ContentTypeException`, typed `Header` and `HeaderValue` hierarchies (`_HeaderValue`, `LazyHeaderValue`, `EmptyHeaderValue`, `GenericHeaderValue`, `HeaderValues`), `Headers`, `HasHeaders`, `Headered`, `Cookie`, `ServerSentEvent`, and `StreamingServerSentEvent`.
3. **Persistence (`Vault`, `Trove`)**: Implement SQL-free MySQL and MariaDB access over InnoDB (`Vault`) validated against `Vault/test-data/sql/test1.sql` through `Vault/test-data/sql/test5-length-rules.sql`, plus embedded MariaDB hosting and `database_version` tracking (`Trove`).
4. **HTTP Transport (`Nexus`, `NexusForTomcat`, `Disciple`, `Annex`)**: Build REST routing (`Nexus`) and Tomcat servlet adapter (`NexusForTomcat/web-example.xml`) on `Access`; wrap Apache HttpClient 4.5 (`Disciple`) and add offline queueing (`Annex`) using `Status.isTemporary` and `Status.doNotRepeat`.
5. **Identity, OAuth, and Services (`Citadel`, `Ambassador`, `Exodus`)**: Implement user and permission models (`Citadel`), OAuth preparation, redirect, and incomplete login workflows (`Ambassador`), and servlet-hosted API endpoints (`Exodus`, `Exodus-Test-Server/web.xml`).
6. **GUI and Specialized Extensions**: Implement GUI event handling (`Genesis`, including `SpecificKeyEvent`), shared layout traits (`Firmament`), non-Swing UI (`Reach`, `Reflection`, `Reach-in-Reflection`), PDFBox integration (`Manuscript`), multi-module `Scribe`, and remaining domain modules.

### Grounded Source Provenance

- **Inspected Root, IDE, and Descriptor Paths**: `README.md`, `.gitignore`, `.idea/misc.xml`, `.idea/modules.xml`, `.idea/scala_compiler.xml`, `.idea/scala_settings.xml`, `.idea/uiDesigner.xml`, `.idea/vcs.xml`, `NexusForTomcat/web-example.xml`, `Exodus-Test-Server/web.xml`, `test/XmlTest.xml`.
- **Inspected Module README Paths**: `Access/README.md`, `Ambassador/README.md`, `Annex/README.md`, `BunnyMunch/README.md`, `Citadel-Description-Importer/README.md`, `Citadel/README.md`, `Conflict/README.md`, `Courier/README.md`, `Disciple/README.md`, `Echo/README.md`, `Exodus/README.md`, `Firmament/README.md`, `Flow/README.md`, `Genesis/README.md`, `Inception/README.md`, `Journey/README.md`, `Logos/README.md`, `Manuscript/README.md`, `Metropolis/README.md`, `Nexus-Test-Server/README.md`, `Nexus/README.md`, `NexusForTomcat/README.md`, `Paradigm/README.md`, `Reach-in-Reflection/README.md`, `Reach/README.md`, `Reflection/README.md`, `Scribe/Scribe-Api/README.md`, `Scribe/Scribe-Client/README.md`, `Scribe/Scribe-Core/README.md`, `Terra/README.md`, `Trove/README.md`, `Vault/README.md`.
- **Inspected Scala Source Paths**: `Access/src/utopia/access/model/ContentType.scala`, `Access/src/utopia/access/model/Cookie.scala`, `Access/src/utopia/access/model/HasHeaders.scala`, `Access/src/utopia/access/model/Headered.scala`, `Access/src/utopia/access/model/Headers.scala`, `Access/src/utopia/access/model/enumeration/ContentCategory.scala`, `Access/src/utopia/access/model/enumeration/Method.scala`, `Access/src/utopia/access/model/enumeration/Status.scala`, `Access/src/utopia/access/model/enumeration/StatusGroup.scala`, `Access/src/utopia/access/model/error/ContentTypeException.scala`, `Access/src/utopia/access/model/event/ServerSentEvent.scala`, `Access/src/utopia/access/model/event/StreamingServerSentEvent.scala`, `Access/src/utopia/access/model/header/EmptyHeaderValue.scala`, `Access/src/utopia/access/model/header/GenericHeaderValue.scala`, `Access/src/utopia/access/model/header/Header.scala`, `Access/src/utopia/access/model/header/HeaderLike.scala`, `Access/src/utopia/access/model/header/HeaderValue.scala`, `Access/src/utopia/access/model/header/HeaderValues.scala`, `Genesis/src/utopia/genesis/handling/event/keyboard/SpecificKeyEvent.scala`.
- **Inspected SQL Schema and Manifest Paths**: `Trove/sql/createDatabaseVersionTable.sql`, `Ambassador/data/sql/ambassador-db-structure-v2.0.sql`, `Ambassador/data/sql/ambassador-initial-inserts-v2.1.sql`, `Ambassador/data/sql/db-structure-v1.sql`, `Citadel/data/sql/citadel-db-structure-v2.1.sql`, `Citadel/data/sql/citadel-initial-inserts-v2.1.sql`, `Citadel/data/sql/old-versions/db-structure-v1.sql`, `Citadel/data/sql/old-versions/db-structure-v1.2.sql`, `Citadel/data/sql/old-versions/db-structure-v2.0.sql`, `Citadel/data/sql/old-versions/initial-inserts-v2.0.sql`, `Citadel/data/sql/updates/db-changes-v1-to-v1.2.sql`, `Citadel/data/sql/updates/citadel-db-update-v2.0-to-v2.1.sql`, `Exodus/data/sql/exodus-db-structure-v4.0.sql`, `Exodus/data/sql/exodus-initial-inserts-v4.0.sql`, `Exodus/data/sql/old-versions/db-structure-v1.sql`, `Exodus/data/sql/old-versions/db-structure-v2.0.sql`, `Vault/test-data/sql/test1.sql`, `Vault/test-data/sql/test2.sql`, `Vault/test-data/sql/test3.sql`, `Vault/test-data/sql/test4-date-time.sql`, `Vault/test-data/sql/test5-length-rules.sql`, `Manuscript/lib/pdfbox/src/pom.xml`, `Manuscript/lib/pdfbox/src/pdfbox/pom.xml`, `Manuscript/lib/pdfbox/src/fontbox/pom.xml`, `Manuscript/lib/pdfbox/src/tools/pom.xml`, `Manuscript/lib/pdfbox/src/examples/pom.xml`.
- **Inspected Symbols**: `ContentType` (`parse`, `guessFrom`, `charsetOrUtf8`, `withCharsetSpecified`, `approxEqualsFunction`, `contains`, `overlapsWith`, `withCharset`, `withDefaultCharset`, `self`, `toString`), `Cookie` (`apply`, `toModel`, `toString`), `HasHeaders` (`headers`), `Headered` (`withHeaders`, `mapHeaders`, `withoutHeaders`), `Headers` (`headersAsInstance`, `currentDateHeaders`, `parseFrom`, `apply`, `toModel`, `preferredCharsetOrUTF8`, `acceptedLanguages`, `preferredLanguage`, `charset`, `charsetOrUtf8`, `charsetString`, `codec`, `contentLength`, `isContentLengthProvided`, `hasDate`, `withCurrentDate`, `location`, `lastModified`, `ifModifiedSince`, `isChunked`, `containsAuthorization`, `authorization`, `basicAuthorization`, `bearerAuthorization`, `containsBearerAuthorization`, `isEmpty`, `contains`, `get`, `isDefined`, `splitValues`, `splitValuesIterator`), `ContentCategory` (`Custom`, `name`, `isCustom`, `identifier`, `equalsProperties`, `existingOptions`, `findFor`), `Method` (`PlaceholderMethod`), `Status` (`setup`, `isSuccess`, `isFailure`, `identifier`, `equalsProperties`), `StatusGroup` (`forCode`), `ContentTypeException` (`notAccepted`), `ServerSentEvent` (`incomplete`, `self`, `isEmpty`), `StreamingServerSentEvent` (`current`, `eventType`, `data`, `lastData`, `dataEntryCount`, `id`, `completed`, `incomplete`, `self`, `isEmpty`), `_EmptyHeaderValue` (`text`, `toValue`), `GenericHeaderValue` (`text`, `parsed`, `toValue`, `map`), `_Header` (`empty`, `parsed`), `HeaderLike` (`toConstant`), `LazyHeaderValue` and `_HeaderValue` (`mapText`, `mapParsed`), `_HeaderValues` (`separator`, `itemToText`, `itemToValue`, `mapEach`).