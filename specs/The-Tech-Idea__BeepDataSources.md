# The-Tech-Idea/BeepDataSources — Reimplementation Specification

- **Rank**: 8
- **Repository**: `The-Tech-Idea/BeepDataSources`
- **URL**: https://github.com/The-Tech-Idea/BeepDataSources
- **Commit / Snapshot**: `5d7034dc8d912aac54288027dd581318661835ee` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`The-Tech-Idea/BeepDataSources` is the official `IDataSource` plugin library for the BeepDM data management framework (https://github.com/The-Tech-Idea/BeepDM). It decouples BeepDM applications from backend-specific drivers, query dialects, wire protocols, and SaaS APIs by packaging over 130 independently versioned .NET connector plugins behind a uniform data-access contract.

**Core capabilities**:
- **Shared RDBMS base layer**: Provides `RDBSource` (a 14-file partial class) and `InMemoryRDBSource` so relational plugins reuse connection, CRUD, schema discovery, DML generation, transaction, bulk, pagination, type mapping, caching, resilience, and disposal pipelines.
- **Broad backend coverage**: Implements database, NoSQL, cloud analytics, file, machine learning, industrial (OPC UA), REST and SaaS connector, message broker, vector store, and in-memory analytical plugins.
- **Declarative plugin catalog and NuGet distribution**: Publishes multi-targeted (`net8.0`, `net9.0`, `net10.0`) packages indexed in `DataSourcesPluginsCore/datasource-registry.json` for reflection-based discovery via `[AddinAttribute]`.
- **Static HTML documentation and phased plans**: Ships 75 HTML reference pages across connector verticals alongside phased authoring plans in `.plans/README.md`.

**Explicit non-goals and boundaries**:
- Does not define core framework abstractions (`IDataSource`, `IRDBSource`, `ILocalDB`, `IInMemoryDB`, `IDataConnection`, `EntityStructure`, `AddinAttribute`, `WebAPIDataSource`, `WebAPIDataConnection`, `ConfigEditor`); those belong to the external `BeepDM` repository and its `TheTechIdea.Beep.*` NuGet packages.
- Does not operate as a standalone daemon, database server, or unified web service; it compiles into class libraries loaded dynamically by a BeepDM host.

## 2. Tech Stack, Runtime, and Dependencies

The repository targets modern .NET using C# as its primary language, supplemented by static HTML documentation, PowerShell workload installers, and Python documentation verification tooling. The SDK floor is pinned in `global.json` (`version: "8.0"`, `rollForward: "latestFeature"`), while plugin packages multi-target `net8.0`, `net9.0`, and `net10.0`. Visual Studio solutions use Format Version `12.00` (`VisualStudioVersion = 18.0.11222.15`, `MinimumVisualStudioVersion = 10.0.40219.1`).

| Dimension | Specification | Observed Scope |
|---|---|---|
| Primary Runtime | .NET 8.0 SDK+ (`net8.0`, `net9.0`, `net10.0`) | Pinned in `global.json`; multi-targeted in `DataSourcesPluginsCore/datasource-registry.json` |
| Languages | C# (499 files, 7,216,222 B), HTML (75 files, 453,127 B), PowerShell (3 files, 39,673 B), Python (3), CSS (1), JS (1) | 928 total files (914 source and text files), MIT license |
| Core Framework Dependency | `TheTechIdea.Beep.*` from sibling `BeepDM` repository or NuGet | Supplies `IDataSource`, `IRDBSource`, `ILocalDB`, `IInMemoryDB`, `IDataConnection`, `WebAPIDataSource`, `WebAPIDataConnection`, `EntityStructure`, `AddinAttribute`, `ConfigEditor` |
| Serialization | `System.Text.Json.Serialization` | Used across typed SaaS connector models (`TwistModels.cs`, `WhatsAppBusinessModels.cs`, `ZoomModels.cs`) |
| Backend Drivers | Isolated per-plugin NuGet packages (ADO.NET, NoSQL, cloud SDKs, messaging brokers, file parsers, vector clients) | Scoped to individual plugin `.csproj` assemblies to avoid transitive bloat |
| Tooling | PowerShell (`workload-install.ps1`), Python 3 | SDK workload installation and HTML navigation plus link verification |

## 3. Architecture, Directory Layout, and Module Structure

The codebase follows a strict **three-tier plugin hierarchy**:
1. **Contract Layer (external `BeepDM`)**: Declares `IDataSource`, specialized storage interfaces (`IRDBSource`, `ILocalDB`, `IInMemoryDB`), HTTP connector bases (`WebAPIDataSource`, `WebAPIDataConnection`), metadata models (`EntityStructure`), and `[AddinAttribute]`.
2. **Shared RDBMS Foundation Layer**: Implements `RDBSource` (split into 14 partial files by concern) and `InMemoryRDBSource` under the `DataSourcesPlugins` foundation project group, inherited by all relational plugins.
3. **Isolated Plugin Assemblies**: Each backend compiles to its own assembly and NuGet package organized by domain solution, paired with a JSON registry (`DataSourcesPluginsCore/datasource-registry.json`) and static HTML help guides.

| Grounded Repository Path | Architectural Role and Responsibility |
|---|---|
| `global.json` | Pins `.NET 8.0` SDK with `latestFeature` roll-forward across all solutions |
| `README.md` | Root architecture guide, plugin taxonomy, `[AddinAttribute]` registration contract, and build instructions |
| `workload-install.ps1` | Root PowerShell script installing required .NET workloads before restore and build |
| `DataSourcePluginSolution.sln` | Master Visual Studio solution aggregating 39 core database, cloud, NoSQL, file, ML, and industrial projects (grouped under `File` and `Net6` solution folders) |
| `DataSourcesPluginsCore/DataSourcesPluginsCore.sln` | Dedicated solution for the 40+ core database, NoSQL, cloud warehouse, and file plugins |
| `DataSourcesPluginsCore/datasource-registry.json` | Machine-readable plugin catalog mapping NuGet `packageId`, `version`, `assemblyName`, `fullTypeName`, `dataSourceType`, `category`, `targetFrameworks`, and `sourceFolder` |
| `DataSourcesPlugins/workload-install.ps1` | Workload provisioning script for the shared RDBMS foundation (`RDBSource` and `InMemoryRDBSource`) |
| `Connectors/Connectors.sln`, `Connectors/README.md`, `Connectors/workload-install.ps1` | Solution, overview, and workload setup for 75+ REST and SaaS API connectors across 16 verticals inheriting `WebAPIDataSource` |
| `Connectors/connectors-documentation.html` | Consolidated HTML reference catalog for SaaS connectors |
| `Connectors/Communication/DiscordDataSource/Models/DiscordModels.cs` | Plain POCO DTO model suite for Discord (guilds, users, roles, embeds, threads, audit logs, auto-moderation) |
| `Connectors/Communication/SlackDataSource/Models/SlackModels.cs` | Plain POCO DTO model suite for Slack (messages, channels, users, files, blocks, attachments, reactions, apps) |
| `Connectors/Communication/TelegramDataSource/Models/TelegramModels.cs` | Plain POCO DTO model suite for Telegram Bot API (updates, chats, messages, media, polls, payments, webhooks) |
| `Connectors/Communication/TwistDataSource/Models/TwistModels.cs` | `System.Text.Json`-enabled sealed models inheriting `TwistEntityBase` with fluent `Attach<T>(IDataSource)` binding |
| `Connectors/Communication/WhatsAppBusinessDataSource/Models/WhatsAppBusinessModels.cs` | `System.Text.Json`-annotated DTO models for WhatsApp Business messages, contacts, media, and locations |
| `Connectors/Communication/ZoomDataSource/Models/ZoomModels.cs` | `System.Text.Json`-enabled sealed models inheriting `ZoomEntityBase` with fluent `Attach<T>(IDataSource)` binding |
| `Messaging/Messaging.sln`, `Messaging/README.md` | Solution and documentation for 8 message queue broker plugins following a uniform 3-class convention (DataSource, DataConnection, ConnectionProperties) |
| `tempReflection/tempReflection.csproj`, `tempReflection/Program.cs` | Minimal .NET console scratch harness for local reflection testing |
| `.plans/README.md` | Phased roadmap index (Phases 01–09 for HTML documentation; Phase 11 for embedded `KVStore` engines: RocksDB, LevelDB, LMDB, NitriteDB) |
| `Help/README.md`, `Help/getting-started.html`, `Help/impl-cloud-analytics.html`, and 16 `Help/connectors-*.html` pages | Static HTML portal covering onboarding, cloud analytics implementation, and all 16 SaaS connector verticals (accounting, business intelligence, cloud storage, communication, content management, CRM, customer support, ecommerce, forms, IoT, mail services, marketing, meeting tools, SMS, social media, task management) |

Beyond the solutions listed above, `README.md` documents two additional plugin groups: 5 vector database plugins (Qdrant, Milvus, and ChromaDB active; Pinecone and SharpVector in development) and an in-memory analytical DuckDB plugin.

## 4. Entry Points and Execution Flow

Because `BeepDataSources` is a multi-assembly plugin suite rather than a monolithic executable, runtime execution enters through **BeepDM host reflection** against compiled plugin assemblies, supplemented by one local console harness and three provisioning scripts.

**Observed entry points**:
1. **Dynamic Plugin Discovery and Activation (Primary)**: The host `BeepDM` runtime discovers plugin classes decorated with `[AddinAttribute]` across installed assemblies, resolves metadata via `DataSourcesPluginsCore/datasource-registry.json` or assembly scanning, binds connection configuration from `ConfigEditor`, and instantiates the concrete `IDataSource` type through its standard 5-argument constructor.
2. **Console Scratch Harness (`tempReflection/Program.cs`)**: Top-level C# entry point in `tempReflection/tempReflection.csproj` executing `Console.WriteLine("Hello, World!");`, used as a minimal local reflection playground.
3. **Workload Provisioning Entry Points**: `workload-install.ps1`, `Connectors/workload-install.ps1`, and `DataSourcesPlugins/workload-install.ps1` prepare the local .NET SDK environment prior to MSBuild compilation.

**End-to-end runtime call flow**:
```text
BeepDM Host Startup
  -> ConfigEditor loads persisted connection definitions (DatasourceCategory, DataSourceType)
  -> Assembly loader inspects plugin DLLs and DataSourcesPluginsCore/datasource-registry.json
  -> Reflection filter locates [AddinAttribute(Category, DatasourceType)] match
  -> Activator invokes concrete plugin 5-argument constructor
  -> Host calls IDataConnection open lifecycle on plugin instance
  -> Consumer invokes IDataSource operations (entity discovery, EntityStructure, query, CRUD)
       |- RDBMS path: RDBSource partial pipeline (DML gen, type map, pagination, tx, cache)
       |- SaaS path:  WebAPIDataSource + WebAPIDataConnection HTTP JSON -> Model hydration
       |              (optional Attach<T>(IDataSource) on TwistEntityBase or ZoomEntityBase)
       |- Broker path: DataConnection + ConnectionProperties -> queue or topic publish and consume
  -> Host closes connection and invokes Dispose()
```

## 5. Core Data Models, Schemas, and State

### 5.1 Plugin Registry Schema (`DataSourcesPluginsCore/datasource-registry.json`)

The plugin registry defines the canonical metadata contract linking NuGet distribution, CLR reflection types, BeepDM enum values, and source directories:

```json
{
  "version": "1.0.0",
  "lastUpdated": "2024-12-19",
  "dataSources": [
    {
      "packageId": "TheTechIdea.Beep.SqlServerDataSourceCore",
      "title": "TheTechIdea.Beep.SqlServerDataSourceCore",
      "version": "1.0.1",
      "repositoryUrl": "https://www.nuget.org/packages/TheTechIdea.Beep.SqlServerDataSourceCore",
      "assemblyName": "SqlServerDataSourceCore",
      "namespace": "TheTechIdea.Beep.DataBase",
      "className": "SQLServerDataSource",
      "fullTypeName": "TheTechIdea.Beep.DataBase.SQLServerDataSource",
      "dataSourceType": "SqlServer",
      "category": "RDBMS",
      "targetFrameworks": ["net8.0", "net9.0", "net10.0"],
      "isImplemented": true,
      "sourceFolder": "SQlServerDataSourceCore"
    }
  ]
}
```

**Registry invariants**:
- `fullTypeName` MUST equal `"{namespace}.{className}"` so `Type.GetType` or `Assembly.GetType` resolves deterministically.
- `packageId` equals `title`, and `repositoryUrl` follows `https://www.nuget.org/packages/{packageId}`.
- `targetFrameworks` declares the exact set `["net8.0", "net9.0", "net10.0"]`.
- `category` maps to BeepDM `DatasourceCategory` (`RDBMS`, `NOSQL`, `CLOUD`, `FILE`); `dataSourceType` maps to BeepDM `DataSourceType`.

| `packageId` | `version` | `fullTypeName` | `dataSourceType` | `category` |
|---|---|---|---|---|
| `TheTechIdea.Beep.SqlServerDataSourceCore` | `1.0.1` | `TheTechIdea.Beep.DataBase.SQLServerDataSource` | `SqlServer` | `RDBMS` |
| `TheTechIdea.Beep.PostgreDataSourceCore` | `1.0.2` | `TheTechIdea.Beep.DataBase.PostgreDataSource` | `Postgre` | `RDBMS` |
| `TheTechIdea.Beep.MySqlDataSourceCore` | `1.0.2` | `TheTechIdea.Beep.DataBase.MySQLDataSource` | `Mysql` | `RDBMS` |
| `TheTechIdea.Beep.OracleDataSourceCore` | `1.0.19` | `TheTechIdea.Beep.DataBase.OracleDataSource` | `Oracle` | `RDBMS` |
| `TheTechIdea.Beep.MongoDBDataSourceCore` | `1.0.56` | `TheTechIdea.Beep.NOSQL.MongoDBDataSource` | `MongoDB` | `NOSQL` |
| `TheTechIdea.Beep.SnowFlakeDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.Cloud.Snowflake.SnowFlakeDataSource` | `SnowFlake` | `CLOUD` |
| `TheTechIdea.Beep.RocksetDatasourceCore` | `1.0.0` | `TheTechIdea.Beep.Cloud.Rockset.RocksetDataSource` | `Rockset` | `CLOUD` |
| `TheTechIdea.Beep.SpannerDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.Cloud.Spanner.SpannerDataSource` | `Spanner` | `CLOUD` |
| `TheTechIdea.Beep.KustoDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.Cloud.KustoDataSource` | `Kusto` | `CLOUD` |
| `TheTechIdea.Beep.PrestoDatasourceCore` | `1.0.0` | `TheTechIdea.Beep.Cloud.Presto.PrestoDataSource` | `Presto` | `CLOUD` |
| `TheTechIdea.Beep.HanaDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.DataBase.HanaDataSource` | `Hana` | `RDBMS` |
| `TheTechIdea.Beep.FireboltDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.DataBase.FireBoltDataSource` | `Firebolt` | `RDBMS` |
| `TheTechIdea.Beep.PetastormDataSourceCore` | `1.0.0` | `TheTechIdea.Beep.FileManager.PetastormDataSource` | `Petastorm` | `FILE` |
| `TheTechIdea.Beep.Hdf5DataSourceCore` | `1.0.0` | Observed entry header in registry | `Hdf5` | `FILE` |

### 5.2 Communication Connector Entity Models

Inspecting all six Communication connector model modules reveals **two coexisting entity patterns**:

1. **DataSource-Attached Sealed Entity Pattern** (`TwistModels.cs` and `ZoomModels.cs`): Entities inherit an abstract base class holding a reference to `TheTechIdea.Beep.DataBase.IDataSource` and expose a fluent generic `Attach<T>` method while remaining `sealed` for concrete types:

```csharp
using System.Text.Json.Serialization;
using TheTechIdea.Beep.DataBase;

public abstract class TwistEntityBase
{
    [JsonIgnore]
    public IDataSource? DataSource { get; private set; }

    public T Attach<T>(IDataSource dataSource) where T : TwistEntityBase
    {
        DataSource = dataSource;
        return (T)this;
    }
}

public sealed class TwistWorkspace : TwistEntityBase { }
```

`ZoomEntityBase` in `Connectors/Communication/ZoomDataSource/Models/ZoomModels.cs` implements the identical signature `public T Attach<T>(IDataSource ds) where T : ZoomEntityBase { DataSource = ds; return (T)this; }`.

2. **Unattached POCO DTO Pattern** (`DiscordModels.cs`, `SlackModels.cs`, `TelegramModels.cs`, and `System.Text.Json`-attributed `WhatsAppBusinessModels.cs`): Plain public classes representing vendor payloads directly without an `IDataSource` reference or base hierarchy.

| Model File (`referenced_paths`) | Pattern & Base | Key Inspected Model Symbols |
|---|---|---|
| `Connectors/Communication/DiscordDataSource/Models/DiscordModels.cs` | Plain POCO (`System.Collections.Generic`) | `DiscordUser`, `DiscordRole`, `DiscordEmoji`, `DiscordSticker`, `DiscordEmbed`, `DiscordAttachment`, `DiscordReaction`, `DiscordGuildMember`, `DiscordApplication`, `DiscordAuditLogEntry`, `DiscordAutoModerationAction`, `DiscordPermissionOverwrite`, `DiscordThreadMetadata`, `DiscordThreadMember`, `DiscordComponent` |
| `Connectors/Communication/SlackDataSource/Models/SlackModels.cs` | Plain POCO (`System.Collections.Generic`) | `SlackMessage`, `SlackChannel`, `SlackUser`, `SlackFile`, `SlackTeam`, `SlackStar`, `SlackPin`, `SlackReminder`, `SlackSearchResult`, `SlackAuth`, `SlackBot`, `SlackApp`, `SlackUserGroup`, `SlackAttachment`, `SlackBlock`, `SlackReaction`, `SlackUserProfile` |
| `Connectors/Communication/TelegramDataSource/Models/TelegramModels.cs` | Plain POCO (`System.Collections.Generic`) | `TelegramUpdate`, `TelegramUser`, `TelegramChat`, `TelegramMessage`, `TelegramFile`, `TelegramUserProfilePhotos`, `TelegramChatMember`, `TelegramWebhookInfo`, `TelegramBotCommand`, `TelegramCallbackQuery`, `TelegramInlineQuery`, `TelegramPoll`, `TelegramInvoice`, `TelegramSuccessfulPayment`, `TelegramPassportData` |
| `Connectors/Communication/TwistDataSource/Models/TwistModels.cs` | Attached Sealed (`TwistEntityBase`, `System.Text.Json.Serialization`) | `TwistEntityBase`, `TwistWorkspace`, `TwistChannel`, `TwistThread`, `TwistMessage`, `TwistComment`, `TwistUser`, `TwistGroup`, `TwistIntegration`, `TwistAttachment`, `TwistNotification`, `TwistUserProfile`, `TwistReaction` |
| `Connectors/Communication/WhatsAppBusinessDataSource/Models/WhatsAppBusinessModels.cs` | JSON-Attributed POCO (`System.Text.Json.Serialization`, `TheTechIdea.Beep.DataBase`) | `WhatsAppMessage`, `WhatsAppContact`, `WhatsAppMessageContent`, `WhatsAppText`, `WhatsAppMedia`, `WhatsAppLocation`, `WhatsAppMessageContext`, `WhatsAppMessageIdentity`, `WhatsAppContactStatus`, `WhatsAppContactWaId` |
| `Connectors/Communication/ZoomDataSource/Models/ZoomModels.cs` | Attached Sealed (`ZoomEntityBase`, `System.Text.Json.Serialization`) | `ZoomEntityBase`, `ZoomUser`, `ZoomMeeting`, `ZoomWebinar`, `ZoomChannel`, `ZoomChannelMessage`, `ZoomMeetingParticipant`, `ZoomMeetingRecording`, `ZoomWebinarParticipant`, `ZoomWebinarRecording`, `ZoomGroup`, `ZoomGroupMember`, `ZoomAccountSettings`, `ZoomUserSettings` |

### 5.3 Runtime State Invariants

- Each instantiated plugin owns a single `IDataConnection` lifecycle, an in-memory `EntityStructure` cache for discovered tables, collections, or endpoints, and (for `RDBSource`) active transaction state.
- Attached entities (`TwistEntityBase`, `ZoomEntityBase`) start with a null `DataSource` immediately after JSON deserialization and transition to an attached state exclusively through `Attach<T>(IDataSource)`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 Programmatic Plugin Contracts

All consumers interact with compiled plugins strictly through BeepDM interfaces and base classes rather than vendor-specific client SDKs:

| Contract or Base Class | Origin | Applicable Plugin Families | Responsibility |
|---|---|---|---|
| `IDataSource` | `BeepDM` | All 130+ plugins | Universal connection, entity enumeration, `EntityStructure` schema inspection, CRUD, query, and disposal API |
| `IRDBSource` and `RDBSource` | `BeepDM` + `DataSourcesPlugins` | SQL Server, PostgreSQL, MySQL, Oracle, Firebird, CockroachDB, Hana, Firebolt, Snowflake, BigQuery, Hadoop, Databricks, Vertica, Trino, Presto, Kusto, TimescaleDB, Teradata, Hologres, Rockset, Spanner | Shared 14-file partial class for SQL connections, DML generation, type mapping, transactions, bulk operations, pagination, resilience, and metadata caching |
| `InMemoryRDBSource`, `ILocalDB`, `IInMemoryDB` | `BeepDM` + `DataSourcesPlugins` | SQLite (`SQLiteDataSource`), LiteDB (`LiteDBDataSource`), Firebird embedded, Redis (`RedisDataSource`), DuckDB | File-backed local database creation and in-memory execution semantics |
| `WebAPIDataSource` and `WebAPIDataConnection` | `BeepDM` | 75+ connectors in `Connectors/Connectors.sln` | Managed HTTPS transport, header and OAuth or token injection, JSON payload serialization |
| `IDataConnection` + `ConnectionProperties` | `BeepDM` + `Messaging/Messaging.sln` | 8 messaging plugins | Broker connection lifecycle and typed broker settings triad |
| `[AddinAttribute]` | `BeepDM` | Every concrete plugin class | Declares `Category = DatasourceCategory.<Cat>` and `DatasourceType = DataSourceType.<Type>` for discovery |

### 6.2 Protocol, Category, and Vertical Matrix

| Plugin Group | `DatasourceCategory` | Transport Protocols | Representative Backends & Documentation Reference |
|---|---|---|---|
| Core RDBMS | `RDBMS` | Native ADO.NET, TCP wire | SQL Server, PostgreSQL, MySQL, Oracle, SQLite, Firebird, CockroachDB, Hana, Firebolt, Teradata, Vertica, TimescaleDB, Hologres, SQL Compact (`DataSourcePluginSolution.sln`) |
| Cloud Analytics | `CLOUD` | HTTPS REST, ODBC, warehouse wire | Snowflake, Google BigQuery, Databricks, Trino, Presto, Kusto, Rockset, Spanner, Hadoop, AWS Cloud, Azure Cloud (`Help/impl-cloud-analytics.html`) |
| NoSQL Stores | `NOSQL` | Wire binary, HTTP JSON | MongoDB, Redis, RavenDB, CouchDB, Couchbase Lite, LiteDB, Firebase, InfluxDB, Realm (`DataSourcePluginSolution.sln`) |
| File, ML, Industrial | `FILE` and specialized | Local filesystem, binary readers, OPC UA | CSV and Excel (`TxtXlsCSVFileSource`), Parquet (`ParquetDataSource`), Petastorm (`PetastormDataSource`), HDF5, ONNX, ML Model, OPC UA, Google Sheets |
| SaaS Connectors | `Connector` | HTTPS JSON REST APIs | 16 verticals documented across `Connectors/connectors-documentation.html` and `Help/connectors-accounting.html` through `Help/connectors-task-management.html` (CRM, Marketing, E-commerce, Social Media, Accounting, Communication, Cloud Storage, Forms, Mail Services, SMS, IoT, Content Management, Business Intelligence, Task Management, Customer Support, Meeting Tools) |
| Messaging Brokers | `QUEUE` (Kafka), `MessageQueue` (7 others) | Broker TCP, AMQP, HTTPS | Apache Kafka, RabbitMQ, NATS, MassTransit, Redis Streams, Google Cloud PubSub, Azure Service Bus, Amazon SQS (`Messaging/Messaging.sln`) |
| Vector Databases | Vector store | gRPC, HTTP JSON | Qdrant, Milvus, ChromaDB (active); Pinecone, SharpVector (in development) |

### 6.3 Package Distribution URLs and CLI Interfaces

- **NuGet package endpoints**: Each registered plugin in `DataSourcesPluginsCore/datasource-registry.json` publishes to `https://www.nuget.org/packages/TheTechIdea.Beep.<PluginName>` (for example, `https://www.nuget.org/packages/TheTechIdea.Beep.SqlServerDataSourceCore` and `https://www.nuget.org/packages/TheTechIdea.Beep.MongoDBDataSourceCore`).
- **Build and run CLI**: Standard `dotnet` CLI (`restore`, `build`, `run`) returning exit code `0` on success and non-zero on MSBuild, SDK, or runtime failure.
- **Provisioning CLI**: PowerShell scripts `workload-install.ps1`, `Connectors/workload-install.ps1`, and `DataSourcesPlugins/workload-install.ps1` installing .NET workloads; exit code `0` indicates completed provisioning.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Plugin Registration and Reflection Discovery

Every plugin must satisfy two strict compile-time invariants: (1) decorate the concrete class with `[AddinAttribute(Category = ..., DatasourceType = ...)]` and (2) expose the standard 5-argument constructor expected by BeepDM. Discovery and activation proceed deterministically:

```text
ALGORITHM ResolveAndActivatePlugin(registryPath, targetCategory, targetType, configEditor):
  1. Load DataSourcesPluginsCore/datasource-registry.json (optional catalog pre-filter).
  2. Filter entries where isImplemented == true
       AND category == targetCategory AND dataSourceType == targetType.
  3. Load assembly matching assemblyName (or scan configured plugin assemblies).
  4. Locate exported non-abstract type implementing IDataSource:
       a. Prefer exact match on fullTypeName when present in registry.
       b. Verify type carries [AddinAttribute] matching (targetCategory, targetType).
  5. Locate public constructor matching the standard 5-argument BeepDM signature.
  6. If missing attribute or constructor -> fail fast with plugin activation error.
  7. Instantiate plugin with ConfigEditor connection parameters and host services.
  8. Return initialized IDataSource instance ready for Openconnection.
```

### 7.2 RDBMS Shared Execution Pipeline (`RDBSource`)

Relational plugins avoid reimplementing SQL orchestration by inheriting `RDBSource` (or `InMemoryRDBSource` for `SQLiteDataSource`). `RDBSource` partitions responsibilities cleanly across 14 partial class files:
1. **Connection and Disposal**: Manages underlying `IDataConnection` opening, state checks, and deterministic `IDisposable` cleanup.
2. **Schema Discovery and Caching**: Queries engine catalog metadata into `EntityStructure` objects and caches discovered schemas to avoid redundant round-trips.
3. **Type Mapping**: Translates between native SQL column types and CLR runtime types during reads, writes, and DDL synthesis.
4. **DML Generation and Pagination**: Synthesizes dialect-aware `SELECT`, `INSERT`, `UPDATE`, `DELETE`, and paged queries overridden only where an engine diverges (for example, Oracle vs SQL Server vs PostgreSQL).
5. **CRUD, Queries, Bulk, and Transactions**: Coordinates single-row operations, parameterized queries, batched bulk writes, and explicit transaction scopes (`Begin`, `Commit`, `Rollback`).
6. **Resilience**: Applies retry and error-capture policies around transient database failures.

### 7.3 SaaS Connector Hydration and Fluent Attachment

REST connectors under `Connectors/Connectors.sln` inherit `WebAPIDataSource`, delegating HTTP transport and authentication headers to `WebAPIDataConnection`. Payload hydration branches on the connector's model pattern:

```text
ALGORITHM FetchAndHydrateConnectorEntities<TEntity>(webApiSource, endpointRequest):
  1. Ensure WebAPIDataConnection is open with configured base URL and credentials.
  2. Dispatch HTTP request via WebAPIDataConnection and verify success status code.
  3. Deserialize JSON response payload via System.Text.Json into IEnumerable<TEntity>.
  4. If TEntity derives from TwistEntityBase or ZoomEntityBase:
       For each item in entities:
         item.Attach<TEntity>(webApiSource)
  5. Else (Discord, Slack, Telegram, WhatsAppBusiness POCO DTOs):
       Return deserialized POCO instances directly.
  6. Return hydrated entity sequence to caller.
```

### 7.4 Messaging Broker Triad Lifecycle

All 8 plugins under `Messaging/Messaging.sln` enforce a uniform 3-file responsibility split per broker:
- **`ConnectionProperties`**: Encapsulates strongly typed broker connection settings (hosts, credentials, queues, topics, subscriptions, timeouts).
- **`DataConnection`**: Opens, monitors, and disposes the underlying broker client session using `ConnectionProperties`.
- **`DataSource`**: Implements `IDataSource`, projecting broker queues, topics, or streams as queryable and writable BeepDM entities (`DatasourceCategory.QUEUE` for Kafka; `DatasourceCategory.MessageQueue` for RabbitMQ, NATS, MassTransit, Redis Streams, Google Cloud PubSub, Azure Service Bus, and Amazon SQS).

### 7.5 Documentation Parity and Phased Roadmap Governance

Documentation and new backend categories evolve under `.plans/README.md`:
- **Phases 01–09**: Govern the static HTML framework (`Help/getting-started.html`), BeepDM platform docs, local and in-memory DBs, RDBMS cores, NoSQL stores, cloud analytics (`Help/impl-cloud-analytics.html`), messaging and vector stores, REST connector hubs (`Help/connectors-*.html`), and 13 flagship provider deep dives.
- **Phase 11 (Code Expansion)**: Defines four embedded key-value stores (RocksDB, LevelDB, LMDB, NitriteDB) backed by a new `KVStore` category in BeepDM.
- **Verification**: After any HTML addition, Python verification scripts validate sidebar navigation parity plus `href` and `src` link integrity across the `Help` site.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Matrix

| Source | Configuration Keys | Purpose and Default Behavior |
|---|---|---|
| `global.json` | `sdk.version`, `sdk.rollForward` | Pins `.NET 8.0` SDK and rolls forward to `latestFeature` |
| `DataSourcesPluginsCore/datasource-registry.json` | `version`, `lastUpdated`, `dataSources[].*` | Declares NuGet package IDs, SemVer versions, `targetFrameworks`, `fullTypeName`, `category`, `dataSourceType`, `isImplemented`, and `sourceFolder` |
| BeepDM `ConfigEditor` (external runtime) | Connection strings, endpoints, API tokens, `DatasourceCategory`, `DataSourceType` | Persists and supplies runtime credentials and routing to every `IDataSource` plugin |

### 8.2 Error Taxonomy and Observed Edge Cases

- **Missing Sibling Framework or SDK Workloads**: Building without cloning `BeepDM` alongside `BeepDataSources` (or resolving `TheTechIdea.Beep.*` NuGet packages) causes compile-time type resolution failures. Missing platform workloads fail restore until `workload-install.ps1`, `Connectors/workload-install.ps1`, or `DataSourcesPlugins/workload-install.ps1` runs.
- **Reflection Activation Failures**: Omitting `[AddinAttribute]`, mismatching `DatasourceCategory` or `DataSourceType`, lacking the 5-argument constructor, or drifting `fullTypeName` in `DataSourcesPluginsCore/datasource-registry.json` prevents BeepDM from instantiating the plugin.
- **Filesystem Case-Sensitivity and Naming Drift (Critical Edge Case)**:
  - Observed project and folder names mix casing (`SQlServerDataSourceCore` with lowercase `l`, `hdf5DataSource`, `DataSource` vs `Datasource` in `PrestoDatasourceCore`, `RocksetDatasourceCore`, `SqlCompactDatasourceCore`, `AmazonCloudDatasourceCore`, `GoogleBigQueryDatasourceCore`). Reimplementations targeting Linux or macOS must enforce exact case consistency between `.sln`, `.csproj`, and registry entries.
  - Several entries in `DataSourcesPluginsCore/datasource-registry.json` append `Core` to `sourceFolder` (for example, `SnowFlakeDataSourceCore`, `RocksetDatasourceCore`, `KustoDataSourceCore`, `PrestoDatasourceCore`, `HanaDataSourceCore`, `PetastormDataSourceCore`) while `DataSourcePluginSolution.sln` omits `Core` from those project folders. Reimplementations should validate `sourceFolder` against actual project paths in CI.
- **Category and Model Asymmetries**:
  - Apache Kafka registers under `QUEUE`, whereas the other seven brokers in `Messaging/Messaging.sln` register under `MessageQueue`.
  - Vector database support is split between active engines (Qdrant, Milvus, ChromaDB) and in-development plugins (Pinecone, SharpVector).
  - Communication connectors split between `Attach<T>(IDataSource)` sealed hierarchies (`TwistEntityBase`, `ZoomEntityBase`) and unattached POCOs (`DiscordModels.cs`, `SlackModels.cs`, `TelegramModels.cs`, `WhatsAppBusinessModels.cs`); callers must not assume every connector model exposes `Attach<T>`.

### 8.3 Packaging and Deployment

Each plugin builds as an isolated multi-targeted NuGet package (`net8.0`, `net9.0`, `net10.0`) under the `TheTechIdea.Beep.*` package ID prefix and deploys to `https://www.nuget.org`. Host applications install only the required connector packages, keeping runtime dependency footprints minimal.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Verification Commands

```bash
# 1. Clone BeepDataSources and its sibling BeepDM framework repository
git clone https://github.com/The-Tech-Idea/BeepDataSources
git clone https://github.com/The-Tech-Idea/BeepDM

# 2. Install required .NET workloads (PowerShell)
pwsh workload-install.ps1
pwsh DataSourcesPlugins/workload-install.ps1
pwsh Connectors/workload-install.ps1

# 3. Restore and build solutions (.NET 8.0 SDK+ per global.json)
dotnet restore DataSourcePluginSolution.sln
dotnet build DataSourcePluginSolution.sln
dotnet build DataSourcesPluginsCore/DataSourcesPluginsCore.sln
dotnet build Connectors/Connectors.sln
dotnet build Messaging/Messaging.sln

# 4. Execute the local reflection console harness
dotnet run --project tempReflection/tempReflection.csproj
```

After updating static pages under `Help/getting-started.html`, `Help/impl-cloud-analytics.html`, or any `Help/connectors-*.html` file, run the repository's Python help-verification scripts from the repository root to enforce navigation parity and broken-link checks.

### 9.2 Ordered Reimplementation Blueprint

1. **Bootstrap SDK and Solutions**: Create `global.json` (`8.0`, `latestFeature`), root `workload-install.ps1`, and the four solution files (`DataSourcePluginSolution.sln`, `DataSourcesPluginsCore/DataSourcesPluginsCore.sln`, `Connectors/Connectors.sln`, `Messaging/Messaging.sln`).
2. **Bind BeepDM Contracts**: Reference `TheTechIdea.Beep.*` packages (`IDataSource`, `IRDBSource`, `ILocalDB`, `IInMemoryDB`, `IDataConnection`, `WebAPIDataSource`, `WebAPIDataConnection`, `EntityStructure`, `AddinAttribute`, `ConfigEditor`).
3. **Implement RDBMS Base Layer**: Build `RDBSource` across its 14 modular partial files (connections, CRUD, queries, schema discovery, bulk, transactions, DML generation, type mapping, pagination, resilience, caching, disposal) plus `InMemoryRDBSource`.
4. **Build Core Storage Plugins and Registry**: Implement RDBMS, NoSQL, cloud analytics, file, ML, and OPC UA plugins with `[AddinAttribute]` and the 5-argument constructor; register every package in `DataSourcesPluginsCore/datasource-registry.json` with validated `fullTypeName` and `sourceFolder` parity.
5. **Build REST and SaaS Connectors**: Implement `WebAPIDataSource` subclasses across all 16 business verticals, pairing each connector with `System.Text.Json`-compatible POCO or sealed `Attach<T>(IDataSource)` models.
6. **Build Messaging, Vector, In-Memory, and Key-Value Plugins**: Implement the 8 messaging plugins using the 3-class triad (DataSource, DataConnection, ConnectionProperties), the 5 vector store plugins, DuckDB in-memory analytics, and Phase 11 embedded `KVStore` plugins (RocksDB, LevelDB, LMDB, NitriteDB).
7. **Automate Verification**: Add unit tests asserting `[AddinAttribute]` presence, 5-argument constructor invocation, `DataSourcesPluginsCore/datasource-registry.json` schema integrity, `Attach<T>` round-tripping, and HTML documentation link integrity.

### Grounded Source Provenance

- **Inspected Manifests, Configs, and Scripts**: `global.json`, `DataSourcePluginSolution.sln`, `DataSourcesPluginsCore/DataSourcesPluginsCore.sln`, `DataSourcesPluginsCore/datasource-registry.json`, `Connectors/Connectors.sln`, `Messaging/Messaging.sln`, `tempReflection/tempReflection.csproj`, `tempReflection/Program.cs`, `workload-install.ps1`, `Connectors/workload-install.ps1`, `DataSourcesPlugins/workload-install.ps1`.
- **Inspected Documentation and Plans**: `README.md`, `.plans/README.md`, `Connectors/README.md`, `Connectors/connectors-documentation.html`, `Messaging/README.md`, `Help/README.md`, `Help/getting-started.html`, `Help/impl-cloud-analytics.html`, `Help/connectors-accounting.html`, `Help/connectors-business-intelligence.html`, `Help/connectors-cloud-storage.html`, `Help/connectors-communication.html`, `Help/connectors-content-management.html`, `Help/connectors-crm.html`, `Help/connectors-customer-support.html`, `Help/connectors-ecommerce.html`, `Help/connectors-forms.html`, `Help/connectors-iot.html`, `Help/connectors-mail-services.html`, `Help/connectors-marketing.html`, `Help/connectors-meeting-tools.html`, `Help/connectors-sms.html`, `Help/connectors-social-media.html`, `Help/connectors-task-management.html`.
- **Inspected C# Model Modules and Key Symbols**:
  - `Connectors/Communication/DiscordDataSource/Models/DiscordModels.cs`: `DiscordUser`, `DiscordRole`, `DiscordEmoji`, `DiscordSticker`, `DiscordEmbed`, `DiscordAttachment`, `DiscordReaction`, `DiscordGuildMember`, `DiscordApplication`, `DiscordAuditLogEntry`, `DiscordAutoModerationAction`, `DiscordPermissionOverwrite`, `DiscordThreadMetadata`, `DiscordThreadMember`, `DiscordComponent`.
  - `Connectors/Communication/SlackDataSource/Models/SlackModels.cs`: `SlackMessage`, `SlackChannel`, `SlackUser`, `SlackFile`, `SlackTeam`, `SlackStar`, `SlackPin`, `SlackReminder`, `SlackSearchResult`, `SlackAuth`, `SlackBot`, `SlackApp`, `SlackAppScope`, `SlackUserGroup`, `SlackAttachment`, `SlackBlock`, `SlackReaction`, `SlackUserProfile`.
  - `Connectors/Communication/TelegramDataSource/Models/TelegramModels.cs`: `TelegramUpdate`, `TelegramUser`, `TelegramChat`, `TelegramMessage`, `TelegramFile`, `TelegramUserProfilePhotos`, `TelegramChatMember`, `TelegramWebhookInfo`, `TelegramBotCommand`, `TelegramCallbackQuery`, `TelegramInlineQuery`, `TelegramPoll`, `TelegramInvoice`, `TelegramSuccessfulPayment`, `TelegramPassportData`.
  - `Connectors/Communication/TwistDataSource/Models/TwistModels.cs`: `TwistEntityBase`, `TwistEntityBase.Attach`, `TwistWorkspace`, `TwistChannel`, `TwistThread`, `TwistMessage`, `TwistComment`, `TwistUser`, `TwistGroup`, `TwistIntegration`, `TwistAttachment`, `TwistNotification`, `TwistUserProfile`, `TwistReaction`.
  - `Connectors/Communication/WhatsAppBusinessDataSource/Models/WhatsAppBusinessModels.cs`: `WhatsAppMessage`, `WhatsAppContact`, `WhatsAppMessageContent`, `WhatsAppText`, `WhatsAppMedia`, `WhatsAppLocation`, `WhatsAppMessageContext`, `WhatsAppMessageIdentity`, `WhatsAppContactStatus`, `WhatsAppContactWaId`.
  - `Connectors/Communication/ZoomDataSource/Models/ZoomModels.cs`: `ZoomEntityBase`, `ZoomEntityBase.Attach`, `ZoomUser`, `ZoomMeeting`, `ZoomWebinar`, `ZoomChannel`, `ZoomChannelMessage`, `ZoomMeetingParticipant`, `ZoomMeetingRecording`, `ZoomWebinarParticipant`, `ZoomWebinarRecording`, `ZoomGroup`, `ZoomGroupMember`, `ZoomAccountSettings`, `ZoomUserSettings`.