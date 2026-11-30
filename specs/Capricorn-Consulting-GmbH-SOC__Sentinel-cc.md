# Capricorn-Consulting-GmbH-SOC/Sentinel-cc — Reimplementation Specification

- **Rank**: 42
- **Repository**: `Capricorn-Consulting-GmbH-SOC/Sentinel-cc`
- **URL**: https://github.com/Capricorn-Consulting-GmbH-SOC/Sentinel-cc
- **Commit / Snapshot**: `4cc105bc2fdadd5d22c45a29cca1da5953e81c1a` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

This repository is an MIT-licensed fork of the unified Microsoft Sentinel and Microsoft 365 Defender security content monorepo (`package.json` package name `azure-sentinel`, version `1.0.0`, upstream https://github.com/Azure/Azure-Sentinel). It aggregates 25,951 total files (16,980 filtered source and content files) providing deployable SIEM, SOAR, and XDR artifacts alongside ingestion connectors, operational deployment scripts, and automated pull-request validation pipelines.

Core capabilities encompass four areas:
- **Security Content Catalog**: Declarative detections, hunting queries, ASIM parsers, summary rules, workbooks, Jupyter notebooks, BYOML packages, sample data, and Content Hub solutions.
- **Data Connectors**: Serverless Azure Functions (Python and C#), ingestion libraries, and connector models normalizing third-party telemetry (AWS, O365, Microsoft 365 Defender, MailRisk, Mimecast) into Azure Monitor and Log Analytics.
- **SOAR Playbooks and Operational Tooling**: OpenAPI 2.0 custom connectors for Azure Logic Apps, O365 audit subscription activation, DCE and DCR custom log ingestion, Content Hub deployment, alert rule enablement, and ARM template generation.
- **Continuous Validation**: Azure Pipelines YAML gates, TypeScript Mocha validation suites, .NET xUnit KQL and detection schema tests, and a containerized ARM Template Test Toolkit (ARM TTK) runner.

**Non-Goals**: The repository does not implement a standalone SIEM backend, persistent database engine, or monolithic HTTP server; every runtime artifact targets Azure-hosted services (Azure Monitor, Microsoft Sentinel, Azure Functions, Azure Logic Apps) or developer and CI workstations.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans twelve detected languages led by Python (804 files, 11.61 MB), PowerShell (177 files, 2.61 MB), C# (135 files), TypeScript (58 files), Bash (20), Ruby (20), JavaScript (15), Go (9), and Jupyter Notebook (4 files, 4.80 MB). Validation tooling uses Node.js with ES2020 TypeScript (`tsconfig.json`, `package.json`) and .NET Core 3.1 xUnit (`README.md`). Connectors target Python 3 Azure Functions, .NET Core 3.1 Azure Functions v3, and .NET 7.0 ingestion clients. Operational tooling requires PowerShell (`pwsh` or Windows PowerShell with `Az` modules and `System.Windows.Forms`).

| Manifest Path | Runtime or Target | Key Dependencies and Versions |
| --- | --- | --- |
| `package.json` | Node.js ESM (`type: module`), TypeScript `^4.1.6` | Scoped `azure` package `avocado` (`^0.6.2`), scoped `octokit` packages `auth-app` (`^7.1.3`) and `rest` (`^21.1.1`), `jsonschema` (`^1.2.6`), `lodash` (`^4.17.21`), `mocha` (`^10.8.2`), `prettier` (`^1.19.1`), `simple-git` (`3.15.0`), `ts-node` (`^10.9.2`), `xmlhttprequest` (`^1.8.0`); dev: `chai` (`^4.2.0`), `chai-as-promised` (`^7.1.1`); scoped `types` packages for `js-yaml` (`^3.12.2`), `mocha` (`^7.0.2`), `chai` (`^4.2.11`), `chai-as-promised` (`^7.1.2`), `lodash` (`^4.14.167`) |
| `DataConnectors/AWS-CloudTrail-AzureFunction/requirements.txt` | Python Azure Functions | `azure-functions`, `boto3==1.9.180`, `requests==2.31.0` |
| `DataConnectors/AWS-S3-AzureFunction/requirements.txt` | Python Azure Functions | `azure-functions`, `boto3==1.9.180`, `requests==2.31.0` |
| `DataConnectors/AWS-SecurityHubFindings/requirements.txt` | Python Azure Functions | `azure-functions`, `boto3`, `botocore`, `requests`, `aiohttp`, `adal`, `azure-common`, `azure-core`, `azure-identity`, `cryptography==3.4.8`, `asn1crypto`, `pyasn1`, `pyasn1-modules`, `cffi`, `pyOpenSSL`, `version-utils==0.2.2`, `wheel==0.38.1`, `zope.interface==4.1.1` |
| `DataConnectors/AzureStorage/HoneyBucketLogParser.csproj` | `netcoreapp3.1`, Azure Functions `v3` | `CsvHelper` `15.0.4`, `HTTPDataCollectorAPI` `1.0.5`, `IPAddressRange` `4.0.0`, `Microsoft.Azure.Storage.Blob` `11.1.3`, `Microsoft.NET.Sdk.Functions` `3.0.6` |
| `DataConnectors/M365Defender-VulnerabilityManagement/nuget.csproj` | `net7.0` (`ImplicitUsings`, `Nullable`) | `Azure.Identity` `1.12.0`, `Azure.Monitor.Ingestion` `1.1.2` |
| `.github/actions/Dockerfile` | PowerShell container (`powershell:latest`) | `git` via `apt-get`, clones https://github.com/Azure/arm-ttk.git |

## 3. Architecture, Directory Layout, and Module Structure

The architecture separates declarative security content from three executable layers: (1) pull-request CI validation harnesses, (2) data-plane ingestion connectors and playbook custom connectors, and (3) control-plane PowerShell deployment and ingestion utilities.

| Subsystem | Inspected Paths | Architectural Responsibility |
| --- | --- | --- |
| Root, Governance, and IDE | `README.md`, `docs/CONTRIBUTING.md`, `package.json`, `tsconfig.json`, `azure-pipelines.yml`, `deploy.json`, `Excessive login attempts.json`, `.script/ReadMe.md`, `.script/validate-tag.json`, `.vscode/extensions.json`, `.vscode/launch.json` | Monorepo build config, strict TypeScript validation settings, root pipeline trigger, ARM deployment manifest, sample alert artifact, contributor guide, and tag validation config |
| Azure Pipelines CI Suite | `.azure-pipelines/NonAsciiValidations.yaml`, `.azure-pipelines/callGithubWorkflow.yaml`, `.azure-pipelines/contentValidations.yaml`, `.azure-pipelines/dataConnectorValidations.yaml`, `.azure-pipelines/detectionTemplateSchemaValidation.yaml`, `.azure-pipelines/detectionsValidations.yaml`, `.azure-pipelines/documentsLinkValidator.yaml`, `.azure-pipelines/jsonFileValidator.yaml`, `.azure-pipelines/kqlValidations.yaml`, `.azure-pipelines/logoValidator.yaml`, `.azure-pipelines/playbooksValidations.yaml`, `.azure-pipelines/sampleDataValidator.yaml`, `.azure-pipelines/solutionValidator.yaml`, `.azure-pipelines/workbooksTemplateValidations.yaml`, `.azure-pipelines/workbooksValidations.yaml`, `.azure-pipelines/yamlFileValidator.yaml` | Sixteen modular PR check pipelines validating syntax, schemas, KQL queries, links, logos, non-ASCII characters, sample data, workbooks, playbooks, data connectors, and solutions |
| GitHub ARM TTK Action | `.github/actions/Dockerfile` | Containerized PowerShell runner executing Azure ARM Template Test Toolkit checks against modified Content Hub solutions |
| Security Content Catalogs | `ASIM/README.md`, `BYOML/README.md`, `BYOML/Libraries/README.md`, `BYOML/Notebooks/README.md`, `Detections/readme.md`, `Hunting Queries/readme.md`, `Notebooks/README.md`, `Parsers/Readme.md`, `Sample Data/README.md`, `Solutions/README.md`, `Summary rules/README.md`, `Workbooks/README.md` | Domain-partitioned security analytics, normalization parsers, hunting queries, machine learning notebooks, workbooks, and packaged Content Hub solutions |
| Standalone Data Connectors | `DataConnectors/ReadMe.md`, `DataConnectors/O365 Data/O365APItoAS-Template/TimerTrigger/modules/Write-OMSLogfile.ps1`, `DataConnectors/AzureStorage/HoneyBucketLogParser.csproj`, `DataConnectors/M365Defender-VulnerabilityManagement/nuget.csproj`, plus AWS, GCP, CEF, Syslog, Cribl, Logstash, Fluentd, GitHub, JumpCloud, MCAS, OneLogin, DocuSign, Cyble, and Zoom connector docs | Ingestion bridges spanning legacy OMS HTTP Data Collector API (`Write-OMSLogfile.ps1`, `HTTPDataCollectorAPI`) and modern Azure Monitor Ingestion (`Azure.Monitor.Ingestion`) |
| Playbooks and Custom Connectors | `Playbooks/ReadMe.md`, `Playbooks/AS-Microsoft-DCR-Log-Ingestion/Scripts/OfficeAuditSubscriptionEnable.ps1`, `Playbooks/Create-IBMResilientIncident/customConnector/swagger.json`, `Playbooks/Create-IBMResilientIncident/customConnector/swagger.yml`, `Playbooks/Get-GeoFromIpAndTagIncident/customConnector/swagger.json` | Logic Apps automation helpers and Swagger 2.0 definitions bridging Sentinel incidents to IBM Resilient and IP-API geolocation enrichment |
| MailRisk Connector Models | `Solutions/MailRisk/Data Connectors/models/__init__.py`, `Solutions/MailRisk/Data Connectors/models/model.py`, `Solutions/MailRisk/Data Connectors/models/email.py`, `Solutions/MailRisk/Data Connectors/models/assessment.py`, `Solutions/MailRisk/Data Connectors/models/attachment.py`, `Solutions/MailRisk/Data Connectors/models/event.py`, `Solutions/MailRisk/Data Connectors/models/event_types.py`, `Solutions/MailRisk/Data Connectors/models/header.py`, `Solutions/MailRisk/Data Connectors/models/link.py`, `Solutions/MailRisk/Data Connectors/models/risk_categories.py`, `Solutions/MailRisk/Data Connectors/models/risk_levels.py` | Object model, HTTP hydration client, recursive JSON serializer, and enum constants for email phishing telemetry |
| MimecastAudit and MimecastSEG Models | `Solutions/MimecastAudit/Data Connectors/Models/Enum/mimecast_endpoints.py`, `Solutions/MimecastAudit/Data Connectors/Models/Enum/mimecast_response_codes.py`, `Solutions/MimecastAudit/Data Connectors/Models/Error/errors.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/__init__.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/get_audit_events.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/refresh_access_key.py`, plus matching MimecastSEG modules including `siem_types.py`, `get_data_leak_protection_logs.py`, and `get_siem_logs.py` | Paginated request builders, endpoint and status enums, and typed error hierarchies shared across Mimecast Audit and Secure Email Gateway connectors |
| Operational Automation Tools | `Tools/ReadMe.md`, `Tools/CustomLogsIngestion-DCE-DCR/src/Send-AzMonitorCustomLogs.ps1`, `Tools/Playbook-ARM-Template-Generator/src/Playbook_ARM_Template_Generator.ps1`, `Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1`, `Tools/Sentinel-All-In-One/v2/Scripts/EnableRules.ps1` | Operator-invoked PowerShell CLIs for DCE and DCR custom log uploads, bulk Content Hub solution provisioning, scheduled alert rule activation, and GUI-confirmed ARM playbook generation |

## 4. Entry Points and Execution Flow

Because the repository contains decoupled security tooling rather than a single service process, execution enters through five independent operational surfaces:

1. **Pull-Request Validation Entry Points**: Triggered via `azure-pipelines.yml` and the sixteen validator definitions under Azure Pipelines (e.g., `.azure-pipelines/contentValidations.yaml`, `.azure-pipelines/kqlValidations.yaml`, `.azure-pipelines/detectionTemplateSchemaValidation.yaml`, `.azure-pipelines/solutionValidator.yaml`). TypeScript checks compile with `npm run tsc` (`tsconfig.json`) and execute unit suites via `npm test` (Mocha with `ts-node`). C# xUnit suites (`KqlValidationTests`, `DetectionTemplateStructureValidationTests`) validate KQL syntax, `entityMappings` compatibility, and detection schema rules under .NET Core 3.1. Solution template checks invoke `.github/actions/Dockerfile` via `.azure-pipelines/callGithubWorkflow.yaml` to run ARM TTK inside `pwsh`.
2. **Sentinel Provisioning Entry Points**: Operators invoke `Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1` or `Tools/Sentinel-All-In-One/v2/Scripts/EnableRules.ps1` to authenticate via `Get-AzContext` (falling back to `Connect-AzAccount`), query Sentinel ARM APIs, resolve Content Hub product packages or alert rule templates, and create active scheduled alert rules.
3. **Telemetry Ingestion Entry Points**:
   - Modern DCE and DCR ingestion: `Tools/CustomLogsIngestion-DCE-DCR/src/Send-AzMonitorCustomLogs.ps1` accepts log files or folders plus AAD app credentials, authenticates via Client Credential Grant Flow, and posts JSON batches to an Azure Monitor DCE stream.
   - Legacy OMS ingestion: `DataConnectors/O365 Data/O365APItoAS-Template/TimerTrigger/modules/Write-OMSLogfile.ps1` exposes `Write-OMSLogfile` (`Write`) and `Build-signature` (`Build`) for timer-triggered Log Analytics Data Collector API uploads.
   - O365 Audit onboarding: `Playbooks/AS-Microsoft-DCR-Log-Ingestion/Scripts/OfficeAuditSubscriptionEnable.ps1` interactively prompts for AAD credentials, acquires an OAuth token, inspects active feeds, and starts `Audit.AzureActiveDirectory`.
4. **Connector Library and Package Entry Points**: Azure Function hosts import MailRisk models (`Solutions/MailRisk/Data Connectors/models/__init__.py`) to hydrate `Email` records via `Email.get(id)` or instantiate Mimecast request payloads (`GetAuditEventsRequest`, `GetDataLeakProtectionLogsRequest`, `GetSIEMLogsRequest`, `RefreshAccessKeyRequest`) on timer intervals (e.g., `GET_AUDIT_EVENTS_TRIGGER_TIME = 5` minutes).
5. **Playbook Custom Connector and GUI Tooling**: Azure Logic Apps import Swagger 2.0 definitions (`Playbooks/Create-IBMResilientIncident/customConnector/swagger.json`, `Playbooks/Get-GeoFromIpAndTagIncident/customConnector/swagger.json`), while `Tools/Playbook-ARM-Template-Generator/src/Playbook_ARM_Template_Generator.ps1` presents operator dialogs via `Confirmation-Dlg` (`Confirmation`).

```text
PR Commit -> azure-pipelines.yml -> 16 .azure-pipelines/*.yaml + .github/actions/Dockerfile (ARM TTK)
                                 -> npm test (Mocha TS) + .NET Core 3.1 xUnit (KQL & Schema)

Operator  -> Create-NewSolutionAndRulesFromList.ps1 / EnableRules.ps1 -> Azure ARM (SecurityInsights)
          -> OfficeAuditSubscriptionEnable.ps1 -> Entra OAuth2 -> Office 365 Management Activity API
          -> Send-AzMonitorCustomLogs.ps1 / Write-OMSLogfile.ps1 -> Azure Monitor DCE/DCR or OMS API

Connector -> MailRisk Email.get() / Mimecast Request Models -> Vendor REST API -> Azure Monitor Ingestion
Playbook  -> Logic Apps Custom Connector (Swagger 2.0) -> IBM Resilient REST API / IP-API Geolocation
```

## 5. Core Data Models, Schemas, and State

### MailRisk Domain Object Graph

Defined under `Solutions/MailRisk/Data Connectors/models/model.py` and sibling modules, all domain objects subclass `Model`, which provides `to_json(self)` (recursive `json.dumps(self.__dict__, default=lambda o: o.__dict__)`) and classmethod `from_json(cls, json_item)`.

| Class (`File`) | Fields and Types | Key Methods and Invariants |
| --- | --- | --- |
| `Model` (`model.py`) | Dynamic `__dict__` | `Model.__init__`, `Model.to_json`, `Model.from_json` |
| `Email` (`email.py`) | Required: `message_id: str`, `size_bytes: int`, `subject: str`, `from_email: str`, `from_name: str`, `reply_to: str`, `spam_score: int`, `spf: str`, `originating_ip: str`, `reporter_domain: str`, `company_id: int`, `feedback_requested: bool`, `feedback_provided: bool`, `reported_risk: int`, `category: str`, `risk: str`, `risk_source: str`, `sent_at: str`, `reported_at: str`, `assessed_at: str`, `checked_at: str`, `content_status: str`; Optional: `id: int = None`, `links_count: int = None`, `attachments_count: int = None` | Composes `Header`, `Attachment`, `Link`, `Assessment`; `Email.links_count` and `Email.attachments_count` return `_links_count_hard` or `_attachments_count_hard` when non-null, else `len(self.links)` or `len(self.attachments)`; predicates `Email.is_content_ready`, `Email.is_content_missing`, `Email.is_waiting_for_content`, `Email.may_receive_content_in_future` (`content_status in ('pending', 'unknown')`); `Email.get(id)` and `Email.from_json(json_item, full=True)` |
| `Assessment` (`assessment.py`) | `risk: int`, `category: str`, `confidence: float`, `source: str`, `source_id: int`, `assessed_at: str` | `Assessment.__init__`, `Assessment.from_json`, `Assessment.__str__` |
| `Attachment` (`attachment.py`) | `filename: str`, `extension: str`, `content_type: str`, `content_id: str`, `is_inline: str`, `size_bytes: int`, `md5_hash: str`, `sha1_hash: str`, `sha256_hash: str`, `last_modified_at: str`, `download_screenshot: str`, `download_file: str` | Sub-resource under `Email`; `Attachment.__init__`, `Attachment.from_json`, `Attachment.__str__` |
| `Event` (`event.py`) | `id: int`, `event: str`, `email_id: int`, `created_at: str` | `Event.__init__`, `Event.from_json`, `Event.__str__` |
| `Header` (`header.py`) | `key: str`, `value: str` | `Header.__init__`, `Header.from_json` (extracts first `(k, v)` pair or falls back to `header` and `value` keys), `Header.__str__` |
| `Link` (`link.py`) | `url: str`, `text: str`, `hostname: str` | Sub-resource under `Email`; `Link.__init__`, `Link.from_json`, `Link.__str__` |

MailRisk enumerations are exported as module-level constants:
- `event_types.py`: `METADATA_RECEIVED = 'metadata_received'`, `CONTENTS_RECEIVED = 'contents_received'`, `EMAIL_REPORTED = 'email_reported'`, `EMAIL_REVOKED = 'email_revoked'`, `FEEDBACK_REQUESTED = 'feedback_requested'`, `FEEDBACK_GIVEN = 'feedback_given'`, `FEEDBACK_CANCELLED = 'feedback_cancelled'`, `RISK_CHANGED = 'risk_changed'`.
- `risk_categories.py`: `SAFE = 'safe'`, `SPAM = 'spam'`, `SUSPICIOUS = 'suspicious'`, `SCAM = 'scam'`, `PHISHING = 'phishing'`, `MALWARE = 'malware'`, `MALICIOUS = 'malicious'`, `TARGETED = 'targeted'`.
- `risk_levels.py`: `LOW = 1`, `MEDIUM = 2`, `HIGH = 3`.

### Mimecast Request Schemas and Enums

Both Mimecast solutions define `MimecastEndpoints` and `MimecastResponseCodes` enum containers (plus `SiemTypes` in `Solutions/MimecastSEG/Data Connectors/Models/Enum/siem_types.py`) and construct JSON request envelopes inside `self.payload`:

```json
// GetAuditEventsRequest(start_datetime, end_datetime, token)
{
  "data": [{ "startDateTime": "<iso8601>", "endDateTime": "<iso8601>" }],
  "meta": { "pagination": { "pageSize": 500, "pageToken": "<optional>" } }
}

// GetDataLeakProtectionLogsRequest(from_date, to_date, token)
{
  "meta": { "pagination": { "pageSize": 500, "pageToken": "<optional>" } },
  "data": [{ "oldestFirst": true, "from": "<iso8601>", "to": "<iso8601>" }]
}

// GetSIEMLogsRequest(file_format, token)
{ "data": [{ "type": "MTA", "compress": true, "fileFormat": "<format>", "token": "<optional>" }] }

// RefreshAccessKeyRequest(email, expired_access_key)
{ "data": [{ "userName": "<email>", "accessKey": "<optional>" }] }
```

### Playbook OpenAPI 2.0 and Sentinel Rule State

- **IBM Resilient Incident (`swagger.json`, `swagger.yml`)**: Requires `name` (`string`), `description` (`string`), `discovered_date` (`int32`), and `severity_code` (`{ name: string, default: "Default" }`).
- **IBM Resilient Artifact (`swagger.json`, `swagger.yml`)**: Requires `type` (`{ name: enum["IP Address", "User Account", "System Name", "URL"] }`), `value` (`string`), `description` (`{ format: string default "text", content: string }`), and optional `ip` (`{ destination: boolean default false, source: boolean default false }`, enum allows `""`, `true`, `false`).
- **IP-API Geolocation Response (`Playbooks/Get-GeoFromIpAndTagIncident/customConnector/swagger.json`)**: Flat JSON object with string fields `query`, `status`, `country`, `countryCode`, `region`, `regionName`, `city`, `zip`, `timezone`, `isp`, `org`, `as` and float fields `lat`, `lon`.
- **Sentinel Scheduled Alert Rule State (`EnableRules.ps1`)**: Materialized from `alertRuleTemplates` with `enabled = true`, `suppressionDuration = "PT5H"`, `suppressionEnabled = false`, `alertRuleTemplateName = template.name`, and a freshly generated UUID rule resource identifier.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### External HTTP and REST API Contracts

| Consumer File | Method and Example Endpoint URL | Auth and Media Type | Request and Response Contract |
| --- | --- | --- | --- |
| `OfficeAuditSubscriptionEnable.ps1` | `POST https://login.microsoftonline.com/{tenantId}/oauth2/token` | Client credentials form body (URL-encoded) | `grant_type=client_credentials`, `resource=https://manage.office.com`, `client_id`, `client_secret`; returns `{ access_token }` |
| `OfficeAuditSubscriptionEnable.ps1` | `GET https://manage.office.com/api/v1.0/{tenantId}/activity/feed/subscriptions/list` | `Authorization: Bearer {token}` | Returns list of active Office 365 Management Activity subscriptions |
| `OfficeAuditSubscriptionEnable.ps1` | `POST https://manage.office.com/api/v1.0/{tenantId}/activity/feed/subscriptions/start?contentType=Audit.AzureActiveDirectory` | `Authorization: Bearer {token}` | Enables Azure Active Directory audit log feed subscription |
| `Create-NewSolutionAndRulesFromList.ps1` | `GET https://management.azure.com/subscriptions/{subId}/resourceGroups/{rg}/providers/Microsoft.OperationalInsights/workspaces/{ws}/providers/Microsoft.SecurityInsights/contentProductPackages?api-version=2024-03-01` | ARM Bearer token (`RMProfileClient`); switches host to `https://management.usgovcloudapi.net` if `IsGov` is true | Lists Content Hub product packages in `.value`; follow-up `GET` appends `/{packageName}?api-version=2024-03-01` to read `.properties.packagedContent` |
| `EnableRules.ps1` | `GET https://management.azure.com/subscriptions/{subId}/resourceGroups/{rg}/providers/Microsoft.OperationalInsights/workspaces/{ws}/providers/Microsoft.SecurityInsights/alertRuleTemplates?api-version=2023-04-01-preview` | `Invoke-AzRestMethod` (AzContext token) | Lists alert rule templates in `.value`; creates scheduled rules against `alertRules` with `{guid}?api-version=2023-02-01` |
| `Send-AzMonitorCustomLogs.ps1` | `POST https://example.westus2-1.ingest.monitor.azure.com` (parameterized `DceURI`, `DcrImmutableId`, `StreamName`) | AAD Client Credential Grant Flow; JSON payload (optionally GZip-compressed) | Custom logs ingestion; enforces 1 MB per request, 1 GB per minute, and 6,000 requests per minute per DCR; honors `Retry-After` |
| `Write-OMSLogfile.ps1` | Legacy Azure Log Analytics HTTP Data Collector API | `SharedKey {CustomerID}:{Base64HMACSHA256}` + `x-ms-date` header | Posts JSON log hashtables to a single OMS workspace using `Build-signature` (`Build`) |
| `Solutions/MailRisk/Data Connectors/models/email.py` | `GET https://api.example.com/emails/{id}` (`cls.BASE_URL` + `cls.RESOURCE_URL` + separator + `id`) | HTTP Basic Auth (`config.API_KEY`, `config.API_SECRET`), TLS flag `config.VERIFY_CERTIFICATE` | Expects JSON wrapper `{ "data": { ... } }`; hydrates full `Email` object |
| `Playbooks/Create-IBMResilientIncident/customConnector/swagger.json` | `POST https://resilient.example.com/rest/orgs/{orgid}/incidents` (`create_incident`) and `POST https://resilient.example.com/rest/orgs/{orgid}/incidents/{inc_id}/artifacts` (`create_IncidentArtifact`) | HTTP Basic Auth (`basic_auth`), optional `Content-Type` header | Creates Resilient incidents and attaches typed artifacts (`IP Address`, `User Account`, `System Name`, `URL`) |
| `Playbooks/Get-GeoFromIpAndTagIncident/customConnector/swagger.json` | `GET https://ip-api.com/json/{ipaddress}` (`Query`) | Unauthenticated | Returns JSON geolocation and ASN metadata for an IP address |

### CLI Scripts and NPM Interface Contracts

| Entry Point | Required Arguments or Inputs | Optional Arguments and Defaults |
| --- | --- | --- |
| `Tools/CustomLogsIngestion-DCE-DCR/src/Send-AzMonitorCustomLogs.ps1` | `-LogPath` (validated via `Test-Path`), `-TenantId`, `-AADAppId`, `-AADAppSecret`, `-DcrImmutableId`, `-DceURI`, `-StreamName` | Internal helper `Write-Log` accepts `-Message`, `-LogFileName`, `-Severity` (`Information`, `Warning`, `Error`) |
| `Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1` | `-ResourceGroup`, `-Workspace`, `-Region`, `-Solutions` (`string[]`) | `-SeveritiesToInclude` (default `Informational`, `Low`, `Medium`, `High`), `-IsGov` (default `$false`) |
| `Tools/Sentinel-All-In-One/v2/Scripts/EnableRules.ps1` | `-ResourceGroup`, `-Workspace` | `-Connectors` (`string[]`), `-SeveritiesToInclude` (default `Informational`, `Low`, `Medium`, `High`) |
| `Playbooks/AS-Microsoft-DCR-Log-Ingestion/Scripts/OfficeAuditSubscriptionEnable.ps1` | Interactive `Read-Host`: Tenant ID, Client ID, Client Secret Value | None |
| `Tools/Playbook-ARM-Template-Generator/src/Playbook_ARM_Template_Generator.ps1` | `Confirmation-Dlg` (`Confirmation`) requires `-DlgMessage` | Fixed `450x360` centered WinForms confirmation dialog |
| `package.json` CLI scripts | `npm run tsc`, `npm test` | Runs TypeScript compiler and recursive Mocha suite via `ts-node` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Legacy OMS HMAC-SHA256 Signature Generation (`Write-OMSLogfile.ps1`)

`Build-signature` (symbol `Build`) computes Azure Log Analytics Data Collector API authentication signatures deterministically:

```text
function Build-signature(CustomerID, SharedKey, Date, ContentLength, method, ContentType, resource):
  xHeaders     = "x-ms-date:" + Date
  stringToHash = join("\n", [method, ContentLength, ContentType, xHeaders, resource])
  bytesToHash  = UTF8Encode(stringToHash)
  keyBytes     = Base64Decode(SharedKey)
  digest       = HMAC_SHA256(key=keyBytes, message=bytesToHash)
  return Base64Encode(digest)
```

`Write-OMSLogfile` (symbol `Write`) accepts a hashtable, timestamp, and custom log type, signs the HTTP POST using `Build-signature`, and transmits records to a single workspace (multi-workspace fan-out is explicitly unsupported).

### 2. Sentinel Solution Provisioning and Scheduled Rule Activation

`Create-NewSolutionAndRulesFromList.ps1` resolves Content Hub packages by display name and prepares workspace deployment:
1. Ensure Azure session via `Get-AzContext`; if null, invoke `Connect-AzAccount -Environment AzureUSGovernment`.
2. Extract ARM bearer token directly from `AzureRmProfileProvider::Instance.Profile` via `RMProfileClient.AcquireAccessToken($context.Subscription.TenantId)`.
3. Select ARM base host: `https://management.azure.com` by default, or `https://management.usgovcloudapi.net` when `$IsGov` evaluates to true.
4. Fetch all workspace `contentProductPackages` (`api-version=2024-03-01`). For each name in `$Solutions`, match where `properties.displayName -Contains $deploySolution`; if unmatched, emit `Write-Error` and continue; otherwise retrieve the full package by `singleSolution.name` and unpack `properties.packagedContent`.

`EnableRules.ps1` activates scheduled rules matching connector and severity filters:

```text
templates = GET alertRuleTemplates(api-version="2023-04-01-preview").value  # fatal on error
if Connectors is non-empty:
  for item in templates:
    if item.properties.severity in SeveritiesToInclude and item.kind == "Scheduled":
      for connector in item.properties.requiredDataConnectors:
        if connector.connectorId in Connectors:
          guid = New-Guid()
          target = alertUri + guid + "?api-version=2023-02-01"
          payload = { displayName, description, alertRuleTemplateName: item.name,
                      enabled: true, suppressionDuration: "PT5H", suppressionEnabled: false, ... }
```

### 3. MailRisk Hydration, Count Precedence, and Deserialization Quirks

- **Remote Hydration (`Email.get`)**: Concatenates `cls.BASE_URL`, `cls.RESOURCE_URL`, path separator, and `id`, executes `requests.get` with `HTTPBasicAuth(config.API_KEY, config.API_SECRET)` and `verify=config.VERIFY_CERTIFICATE`, then deserializes `response.json()['data']` with `Email.from_json(..., full=True)`.
- **Count Property Precedence**: `Email.links_count` and `Email.attachments_count` check explicit override attributes (`_links_count_hard`, `_attachments_count_hard`); when non-null (typically for summary responses where `full=False` omits nested arrays), they return the hard count, otherwise they compute `len(self.links)` or `len(self.attachments)`.
- **Content Readiness State**: `Email.may_receive_content_in_future()` returns `True` strictly when `content_status == 'pending' or content_status == 'unknown'`; sibling predicates `is_content_ready()`, `is_content_missing()`, and `is_waiting_for_content()` partition the remaining content states.
- **Header Polymorphic Parsing (`Header.from_json`)**: Iterates `json_item.items()` and immediately returns `Header(key=k, value=v)` for the first entry. The fallback `Header(key=json_item['header'], value=json_item['value'])` is only reached if `json_item` is empty (which would raise `KeyError`); reimplementers must preserve single-entry map handling while guarding explicit `{ "header", "value" }` dicts if backward compatibility with both formats is required.
- **Recursive Serialization (`Model.to_json`)**: Uses `json.dumps(self.__dict__, default=lambda o: o.__dict__)`, flattening nested `Model` sub-objects (`Header`, `Attachment`, `Link`, `Assessment`) automatically into plain JSON objects.

### 4. Mimecast Polling and Cursor Pagination Patterns

- **Audit Events (`GetAuditEventsRequest`)**: Polled on a 5-minute schedule (`GET_AUDIT_EVENTS_TRIGGER_TIME = 5` in `Solutions/MimecastAudit/Data Connectors/Models/Request/__init__.py`). Requests fixed `pageSize = 500` over `[startDateTime, endDateTime]` and conditionally injects `meta.pagination.pageToken` only when a non-empty cursor `token` is provided.
- **Data Leak Protection Logs (`GetDataLeakProtectionLogsRequest`)**: Uses identical `pageSize = 500` cursor pagination with chronological ordering enforced via `oldestFirst = True` over `[from, to]`.
- **SIEM MTA Logs (`GetSIEMLogsRequest`)**: Hardcodes `type = 'MTA'` and `compress = True`, accepts `fileFormat`, and conditionally attaches `data[0].token` to continue stream checkpoints.
- **Credential Renewal (`RefreshAccessKeyRequest`)**: Emits `{ data: [{ userName: email }] }` and appends `accessKey` only when an `expired_access_key` is supplied.

### 5. DCE and DCR Ingestion Flow and Throughput Governance

`Send-AzMonitorCustomLogs.ps1` validates `LogPath` before execution (`Test-Path`), logs progress via `Write-Log` to both console and optional log file, authenticates with Entra ID Client Credential Grant Flow, optionally GZip-compresses JSON payloads, and posts to the DCE ingestion endpoint routed by `DcrImmutableId` and `StreamName`. Callers and reimplementations must respect three Azure Monitor ingestion invariants documented in the script header: maximum 1 MB payload per API request (compressed or uncompressed), maximum 1 GB per minute per DCR, and maximum 6,000 requests per minute per DCR, backing off for the duration specified by the HTTP `Retry-After` response header upon throttling.

### 6. Pull-Request Validation Pipeline Logic

PR merges to `master` are gated by sixteen Azure Pipelines jobs (`.azure-pipelines/contentValidations.yaml`, `.azure-pipelines/kqlValidations.yaml`, `.azure-pipelines/detectionTemplateSchemaValidation.yaml`, `.azure-pipelines/detectionsValidations.yaml`, `.azure-pipelines/dataConnectorValidations.yaml`, `.azure-pipelines/playbooksValidations.yaml`, `.azure-pipelines/workbooksValidations.yaml`, `.azure-pipelines/workbooksTemplateValidations.yaml`, `.azure-pipelines/solutionValidator.yaml`, `.azure-pipelines/jsonFileValidator.yaml`, `.azure-pipelines/yamlFileValidator.yaml`, `.azure-pipelines/NonAsciiValidations.yaml`, `.azure-pipelines/documentsLinkValidator.yaml`, `.azure-pipelines/logoValidator.yaml`, `.azure-pipelines/sampleDataValidator.yaml`, `.azure-pipelines/callGithubWorkflow.yaml`). Changed files are identified via `simple-git`, validated against JSON Schemas (`jsonschema`), checked for ARM correctness (`avocado` and `.github/actions/Dockerfile` ARM TTK), and verified by .NET Core 3.1 xUnit suites for KQL syntax, detection trigger thresholds, connector ID allowlists, and mandatory `entityMappings` migration from legacy `AccountCustomEntity` mappings.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Controls

| Setting or Variable | Defining Artifact | Purpose and Behavior |
| --- | --- | --- |
| `config.API_KEY`, `config.API_SECRET`, `config.VERIFY_CERTIFICATE` | `Solutions/MailRisk/Data Connectors/models/email.py` | Basic Auth credentials and TLS verification boolean passed to `requests.get` |
| `GET_AUDIT_EVENTS_TRIGGER_TIME` | `Solutions/MimecastAudit/Data Connectors/Models/Request/__init__.py` | Audit polling interval constant in minutes (`5`) |
| `SolutionName`, `sname`, `sname1`, `mainTemplateChanged`, `createUiChanged` | `.github/actions/Dockerfile` | Docker build arguments and environment variables steering ARM TTK solution validation scope |
| `IsGov` (`$false` default) | `Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1` | Toggles ARM base host between Azure Commercial and Azure US Government |
| `strict`, `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`, `noFallthroughCasesInSwitch` | `tsconfig.json` | Enforces strict ES2020 TypeScript compilation with sourcemaps and declaration emission across validation scripts |
| Tag validation, VS Code tooling, ARM root deploy | `.script/validate-tag.json`, `.vscode/extensions.json`, `.vscode/launch.json`, `deploy.json` | Repository tag validation rules, recommended Azure Pipelines and YAML editor extensions, debugger config, and root ARM deployment template |

### Error Taxonomy and Handling

- **Mimecast Exception Hierarchy** (replicated in `Solutions/MimecastAudit/Data Connectors/Models/Error/errors.py` and `Solutions/MimecastSEG/Data Connectors/Models/Error/errors.py`):
  - `BaseError(Exception)`: stores `self.request_id` only when a truthy `request_id` is passed to `BaseError.__init__(message, request_id=None)`.
  - `MimecastRequestError(BaseError)` -> specialized into `ParsingError(MimecastRequestError)` and `InvalidDataError(MimecastRequestError)`.
  - `AzureMonitorCollectorRequestError(BaseError)`: isolates downstream Log Analytics ingestion failures from upstream Mimecast API failures.
- **PowerShell Failure Modes**: `Send-AzMonitorCustomLogs.ps1` fails fast at parameter binding (`throw "File or folder does not exist"`). `EnableRules.ps1` halts immediately (`Write-Error ... -ErrorAction Stop`) if `alertRuleTemplates` retrieval fails. Conversely, `Create-NewSolutionAndRulesFromList.ps1` logs a non-terminating `Write-Error` when a requested solution display name is missing and continues processing remaining solutions.
- **PR Validation Failures**: Missing modern `entityMappings` entries matching legacy `AccountCustomEntity` mappings raise `System.ComponentModel.DataAnnotations.ValidationException` in `DetectionTemplateStructureValidationTests`; KQL parser diagnostics fail `KqlValidationTests`.

### Edge Cases and Packaging Constraints

- **Python Azure Functions Worker**: Both `DataConnectors/AWS-CloudTrail-AzureFunction/requirements.txt` and `DataConnectors/AWS-S3-AzureFunction/requirements.txt` forbid adding `azure-functions-worker`, which is platform-managed.
- **Type and Signature Quirks**: `Email.get(cls, id: int)` passes `id` directly into `''.join([...])`, which raises `TypeError` in Python unless `id` is coerced to `str`; `Attachment.is_inline` is annotated `str` rather than `bool`; `Create-NewSolutionAndRulesFromList.ps1` calls `Connect-AzAccount -Environment AzureUSGovernment` when no AzContext exists regardless of `$IsGov`; `HoneyBucketLogParser.csproj` marks local settings `CopyToPublishDirectory = Never` to prevent credential leakage during Azure Functions publication.
- **Deployment Targets**: Python and C# connectors deploy as Azure Functions (v3 on `netcoreapp3.1` or modern `.NET 7.0` ingestion workers); playbooks deploy via Azure Logic Apps ARM templates plus Swagger 2.0 custom connectors; ARM TTK validation packages as a PowerShell Docker image (`.github/actions/Dockerfile`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Install Node.js validation dependencies, type-check, and run Mocha tests
npm install
npm run tsc
npm test

# Install Python Azure Function connector dependencies (example connector)
pip install -r DataConnectors/AWS-CloudTrail-AzureFunction/requirements.txt
pip install -r DataConnectors/AWS-SecurityHubFindings/requirements.txt

# Build C# Azure Function and .NET 7.0 ingestion projects
dotnet build DataConnectors/AzureStorage/HoneyBucketLogParser.csproj
dotnet build DataConnectors/M365Defender-VulnerabilityManagement/nuget.csproj

# Build containerized ARM TTK validator
docker build -f .github/actions/Dockerfile \
  --build-arg SolutionName=MailRisk \
  --build-arg mainTemplateChanged=true \
  --build-arg createUiChanged=false .
```

```powershell
# Run DCE and DCR custom log uploader
pwsh -File Tools/CustomLogsIngestion-DCE-DCR/src/Send-AzMonitorCustomLogs.ps1 `
  -LogPath "Excessive login attempts.json" -TenantId "<tenant-guid>" `
  -AADAppId "<app-guid>" -AADAppSecret "<secret>" -DcrImmutableId "dcr-0000" `
  -DceURI "https://example.westus2-1.ingest.monitor.azure.com" -StreamName "Custom-WindowsEvent"

# Provision Content Hub solutions and enable scheduled alert rules
pwsh -File Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1 `
  -ResourceGroup "rg-secops" -Workspace "law-sentinel" -Region "westus2" -Solutions @("MailRisk")
pwsh -File Tools/Sentinel-All-In-One/v2/Scripts/EnableRules.ps1 `
  -ResourceGroup "rg-secops" -Workspace "law-sentinel" -Connectors @("Office365")
```

### Ordered Reimplementation Steps

1. **Initialize Monorepo and Validation Toolchain**: Create `package.json` (`type: module`), strict ES2020 `tsconfig.json`, `azure-pipelines.yml`, and the sixteen `.azure-pipelines` YAML validators plus `.script/validate-tag.json` to establish CI gates early.
2. **Implement Connector Domain Models and Errors**: Reconstruct the MailRisk object model (`Model`, `Email`, `Assessment`, `Attachment`, `Event`, `Header`, `Link`, constants) and the Mimecast Audit and SEG request payload builders, enum containers, and `BaseError` exception tree.
3. **Define Playbook Custom Connector Contracts**: Author OpenAPI 2.0 specs (`swagger.json` and `swagger.yml`) for IBM Resilient incident and artifact creation and IP-API geolocation queries.
4. **Build Ingestion Primitives**: Implement legacy OMS HMAC-SHA256 signing (`Write-OMSLogfile.ps1`), modern DCE and DCR batch uploading with rate-limit compliance (`Send-AzMonitorCustomLogs.ps1`), and O365 audit feed activation (`OfficeAuditSubscriptionEnable.ps1`).
5. **Build Sentinel Control-Plane Tooling**: Implement `Create-NewSolutionAndRulesFromList.ps1`, `EnableRules.ps1`, and the WinForms `Confirmation-Dlg` workflow in `Playbook_ARM_Template_Generator.ps1`.
6. **Package Serverless Connectors**: Configure Python `requirements.txt` manifests (omitting `azure-functions-worker`) and C# `.csproj` targets (`netcoreapp3.1` with `HTTPDataCollectorAPI` and `net7.0` with `Azure.Monitor.Ingestion`).
7. **Containerize ARM TTK and Verification Suites**: Build `.github/actions/Dockerfile` cloning ARM TTK into `pwsh`, and wire Mocha TypeScript tests plus .NET Core 3.1 xUnit KQL and detection schema validations into pull-request CI.

### Grounded Source Provenance

- **Root, Pipeline, IDE, and Container Files**: `README.md`, `docs/CONTRIBUTING.md`, `package.json`, `tsconfig.json`, `azure-pipelines.yml`, `deploy.json`, `Excessive login attempts.json`, `.script/ReadMe.md`, `.script/validate-tag.json`, `.vscode/extensions.json`, `.vscode/launch.json`, `.github/actions/Dockerfile`, `.azure-pipelines/NonAsciiValidations.yaml`, `.azure-pipelines/callGithubWorkflow.yaml`, `.azure-pipelines/contentValidations.yaml`, `.azure-pipelines/dataConnectorValidations.yaml`, `.azure-pipelines/detectionTemplateSchemaValidation.yaml`, `.azure-pipelines/detectionsValidations.yaml`, `.azure-pipelines/documentsLinkValidator.yaml`, `.azure-pipelines/jsonFileValidator.yaml`, `.azure-pipelines/kqlValidations.yaml`, `.azure-pipelines/logoValidator.yaml`, `.azure-pipelines/playbooksValidations.yaml`, `.azure-pipelines/sampleDataValidator.yaml`, `.azure-pipelines/solutionValidator.yaml`, `.azure-pipelines/workbooksTemplateValidations.yaml`, `.azure-pipelines/workbooksValidations.yaml`, `.azure-pipelines/yamlFileValidator.yaml`.
- **Content Catalog and Connector Docs**: `ASIM/README.md`, `BYOML/README.md`, `BYOML/Libraries/README.md`, `BYOML/Notebooks/README.md`, `DataConnectors/ReadMe.md`, `Detections/readme.md`, `Hunting Queries/readme.md`, `Notebooks/README.md`, `Parsers/Readme.md`, `Playbooks/ReadMe.md`, `Sample Data/README.md`, `Solutions/README.md`, `Summary rules/README.md`, `Tools/ReadMe.md`, `Workbooks/README.md`, `DataConnectors/AWS-CloudTrail-AzureFunction/requirements.txt`, `DataConnectors/AWS-S3-AzureFunction/requirements.txt`, `DataConnectors/AWS-SecurityHubFindings/requirements.txt`, `DataConnectors/AzureStorage/HoneyBucketLogParser.csproj`, `DataConnectors/M365Defender-VulnerabilityManagement/nuget.csproj`.
- **Inspected Code and Schema Modules**: `DataConnectors/O365 Data/O365APItoAS-Template/TimerTrigger/modules/Write-OMSLogfile.ps1`, `Playbooks/AS-Microsoft-DCR-Log-Ingestion/Scripts/OfficeAuditSubscriptionEnable.ps1`, `Playbooks/Create-IBMResilientIncident/customConnector/swagger.json`, `Playbooks/Create-IBMResilientIncident/customConnector/swagger.yml`, `Playbooks/Get-GeoFromIpAndTagIncident/customConnector/swagger.json`, `Tools/CustomLogsIngestion-DCE-DCR/src/Send-AzMonitorCustomLogs.ps1`, `Tools/Playbook-ARM-Template-Generator/src/Playbook_ARM_Template_Generator.ps1`, `Tools/Sentinel-All-In-One/v2/Scripts/Create-NewSolutionAndRulesFromList.ps1`, `Tools/Sentinel-All-In-One/v2/Scripts/EnableRules.ps1`, `Solutions/MailRisk/Data Connectors/models/__init__.py`, `Solutions/MailRisk/Data Connectors/models/assessment.py`, `Solutions/MailRisk/Data Connectors/models/attachment.py`, `Solutions/MailRisk/Data Connectors/models/email.py`, `Solutions/MailRisk/Data Connectors/models/event.py`, `Solutions/MailRisk/Data Connectors/models/event_types.py`, `Solutions/MailRisk/Data Connectors/models/header.py`, `Solutions/MailRisk/Data Connectors/models/link.py`, `Solutions/MailRisk/Data Connectors/models/model.py`, `Solutions/MailRisk/Data Connectors/models/risk_categories.py`, `Solutions/MailRisk/Data Connectors/models/risk_levels.py`, `Solutions/MimecastAudit/Data Connectors/Models/Enum/mimecast_endpoints.py`, `Solutions/MimecastAudit/Data Connectors/Models/Enum/mimecast_response_codes.py`, `Solutions/MimecastAudit/Data Connectors/Models/Error/errors.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/__init__.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/get_audit_events.py`, `Solutions/MimecastAudit/Data Connectors/Models/Request/refresh_access_key.py`, `Solutions/MimecastSEG/Data Connectors/Models/Enum/mimecast_endpoints.py`, `Solutions/MimecastSEG/Data Connectors/Models/Enum/mimecast_response_codes.py`, `Solutions/MimecastSEG/Data Connectors/Models/Enum/siem_types.py`, `Solutions/MimecastSEG/Data Connectors/Models/Error/errors.py`, `Solutions/MimecastSEG/Data Connectors/Models/Request/get_data_leak_protection_logs.py`, `Solutions/MimecastSEG/Data Connectors/Models/Request/get_siem_logs.py`, `Solutions/MimecastSEG/Data Connectors/Models/Request/refresh_access_key.py`.
- **Inspected Symbols**: `Confirmation`, `Write`, `Build`, `Model`, `Model.__init__`, `Model.to_json`, `Model.from_json`, `Email`, `Email.__init__`, `Email.links_count`, `Email.attachments_count`, `Email.is_content_ready`, `Email.is_content_missing`, `Email.is_waiting_for_content`, `Email.may_receive_content_in_future`, `Email.get`, `Email.from_json`, `Email.__str__`, `Assessment`, `Assessment.__init__`, `Assessment.from_json`, `Assessment.__str__`, `Attachment`, `Attachment.__init__`, `Attachment.from_json`, `Attachment.__str__`, `Event`, `Event.__init__`, `Event.from_json`, `Event.__str__`, `Header`, `Header.__init__`, `Header.from_json`, `Header.__str__`, `Link`, `Link.__init__`, `Link.from_json`, `Link.__str__`, `MimecastEndpoints`, `MimecastResponseCodes`, `SiemTypes`, `BaseError`, `BaseError.__init__`, `MimecastRequestError`, `ParsingError`, `InvalidDataError`, `AzureMonitorCollectorRequestError`, `GetAuditEventsRequest`, `GetAuditEventsRequest.__init__`, `GetDataLeakProtectionLogsRequest`, `GetDataLeakProtectionLogsRequest.__init__`, `GetSIEMLogsRequest`, `GetSIEMLogsRequest.__init__`, `RefreshAccessKeyRequest`, `RefreshAccessKeyRequest.__init__`.