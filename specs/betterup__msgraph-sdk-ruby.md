# betterup/msgraph-sdk-ruby — Reimplementation Specification

- **Rank**: 45
- **Repository**: `betterup/msgraph-sdk-ruby`
- **URL**: https://github.com/betterup/msgraph-sdk-ruby
- **Commit / Snapshot**: `9953af75092311da726424f1246caabc7f9d9517` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`betterup/msgraph-sdk-ruby` packages the `microsoft_graph` RubyGem: a Kiota-generated Ruby client SDK for the Microsoft Graph v1.0 REST and OData v4 API (`https://graph.microsoft.com/v1.0`), MIT-licensed by Microsoft Corporation (`LICENSE`, `microsoft_graph.gemspec`, `README.md`). It provides a fluent, strongly typed Ruby interface over the full Microsoft Graph v1.0 surface (`20,792` Ruby files, `94.98 MB` of source code) wrapped by a thin hand-authored client and adapter layer.

Core capabilities include:
- Fluent path-segment request builders (`MicrosoftKiotaAbstractions::BaseRequestBuilder` subclasses) mirroring Microsoft Graph REST resource hierarchies.
- Typed OData entity and collection response models implementing Kiota serialization, deserialization, and open-type additional-data retention (`AdditionalDataHolder`, `Parsable`).
- OData system query parameter translation (`$count`, `$expand`, `$filter`, `$orderby`, `$search`, `$select`, `$skip`, `$top`) and typed error mapping (`ODataErrorsODataError`).
- Delegation of OAuth authentication, HTTP middleware, and Fiber-based asynchronous transport to `microsoft_graph_core` and Kiota Ruby runtime libraries.

Explicit non-goals and scope boundaries:
- Targets Microsoft Graph v1.0 only (beta endpoints belong to the separate beta SDK referenced in `README.md`).
- Community Preview maturity; breaking API changes are expected prior to stable release (`README.md`).
- Automatic multi-page iteration (`@odata.nextLink` paging) is not implemented (`README.md`).
- Kiota dirty-tracking backing store is disabled (`usesBackingStore: false` in `lib/kiota-lock.json`).
- Ships no OAuth token acquisition implementation and no CLI binaries; callers supply an authentication provider externally.

## 2. Tech Stack, Runtime, and Dependencies

The repository is a pure Ruby library gem (`Ruby >= 3.0.0`, enforced in `microsoft_graph.gemspec`) with a single PowerShell release-versioning helper (`scripts/incrementMinorVersion.ps1`, `1,559` bytes) and Kiota `1.6.0` as the offline OpenAPI code generator (`lib/kiota-lock.json`). Bundler reads dependencies exclusively from the gemspec via `gemspec` in `Gemfile`.

| Dependency or Tool | Kind | Constraint or Version | Source of Truth | Role |
| :--- | :--- | :--- | :--- | :--- |
| Ruby | Runtime | `>= 3.0.0` | `microsoft_graph.gemspec` | Execution runtime and Fiber scheduler |
| `microsoft_graph_core` | Direct runtime gem | `~> 0.3.1` | `microsoft_graph.gemspec` | `GraphRequestAdapterBase`, `GraphClientOptions`, `OAuthAuthenticationProvider` |
| `microsoft_kiota_abstractions` | Transitive runtime gem | Provided via core | `lib/graph_base_service_client.rb` | `BaseRequestBuilder`, `RequestInformation`, `Parsable`, `AdditionalDataHolder`, registries |
| `microsoft_kiota_serialization_json` | Transitive runtime gem | Provided via core | `lib/graph_base_service_client.rb` | `JsonSerializationWriterFactory`, `JsonParseNodeFactory` |
| `microsoft_kiota_faraday` | Test and HTTP transport gem | Provided via core | `spec/spec_helper.rb` | Faraday-backed HTTP adapter transport |
| `microsoft_kiota_authentication_oauth` | Caller OAuth gem | External peer | `README.md` | `ClientCredentialContext` for OAuth2 flows |
| `rake` | Dev dependency | `~> 13.0` | `microsoft_graph.gemspec` | Build and task runner (`Rakefile`) |
| `rspec` | Dev dependency | `~> 3.0` | `microsoft_graph.gemspec` | Test framework (`.rspec`, `spec/spec_helper.rb`) |
| Microsoft Kiota | Offline codegen CLI | `1.6.0` (lock `1.0.0`) | `lib/kiota-lock.json` | Generates request builders, models, and `GraphBaseServiceClient` |
| PowerShell | Release tooling | Standard shell | `scripts/incrementMinorVersion.ps1` | Minor version increment automation |

`lib/kiota-lock.json` declares four Kiota serializer factories (JSON, Text, Form, Multipart) and three deserializer factories (JSON, Text, Form) across structured media types `application/json`, `text/plain`, `application/x-www-form-urlencoded`, and `multipart/form-data`. At runtime, however, `lib/graph_base_service_client.rb` registers only the JSON serializer and JSON deserializer factories.

## 3. Architecture, Directory Layout, and Module Structure

The SDK follows a four-layer architecture:
1. **Gem Entry Point and Hand-Authored Facade**: `lib/microsoft_graph.rb` loads `MicrosoftGraph::GraphServiceClient`, `MicrosoftGraph::GraphRequestAdapter`, and the generated models barrel. `GraphRequestAdapter` binds SDK telemetry options to `MicrosoftGraphCore::GraphRequestAdapterBase`, while `GraphServiceClient` subclasses the generated root client as an extension seam.
2. **Generated Root Service Client**: `lib/graph_base_service_client.rb` subclasses `MicrosoftKiotaAbstractions::BaseRequestBuilder`, registers default JSON codecs, initializes the default base URL, and exposes fluent accessors to every top-level Microsoft Graph v1.0 resource.
3. **Generated Fluent Request Builder Tree**: Each API path segment maps to a Ruby module and a `*RequestBuilder` class under `lib`. Collections expose item indexers (`by_<entity>_id`), OData actions and functions (`count`, `delta`, `get_by_ids`, `validate_properties`), and nested query-parameter classes; nested segments mirror REST path depth (for example `lib/drives/item/special/special.rb` and `lib/drives/item/special/special_request_builder.rb`).
4. **Generated Model Layer**: Entity, complex-type, collection-response, and error classes live in `MicrosoftGraph::Models` (exemplified by `lib/models/special_folder.rb`), implementing Kiota serialization and deserialization contracts.

| File Path | Layer | Primary Symbols or Role |
| :--- | :--- | :--- |
| `lib/microsoft_graph.rb` | Public entry | Eagerly requires service client, request adapter, and models namespace |
| `lib/version_information.rb` | Metadata | `MicrosoftGraph::VersionInformation` (`VERSION` constant) |
| `lib/graph_request_adapter.rb` | Hand-authored adapter | `MicrosoftGraph::GraphRequestAdapter` (configures `GraphClientOptions`) |
| `lib/graph_service_client.rb` | Hand-authored facade | `MicrosoftGraph::GraphServiceClient` (subclass of `GraphBaseServiceClient`) |
| `lib/graph_base_service_client.rb` | Generated root client | `MicrosoftGraph::GraphBaseServiceClient` (top-level fluent navigators and bootstrap) |
| `lib/admin/admin_request_builder.rb` | Generated singleton builder | `MicrosoftGraph::Admin::AdminRequestBuilder`, `AdminRequestBuilderGetQueryParameters` |
| `lib/app_catalogs/app_catalogs_request_builder.rb` | Generated singleton builder | `MicrosoftGraph::AppCatalogs::AppCatalogsRequestBuilder`, `AppCatalogsRequestBuilderGetQueryParameters` |
| `lib/agreement_acceptances/agreement_acceptances_request_builder.rb` | Generated collection builder | `MicrosoftGraph::AgreementAcceptances::AgreementAcceptancesRequestBuilder` (`GET`, `POST`, indexer) |
| `lib/agreements/agreements_request_builder.rb` | Generated collection builder | `MicrosoftGraph::Agreements::AgreementsRequestBuilder` (`GET`, `POST`, indexer) |
| `lib/application_templates/application_templates_request_builder.rb` | Generated read-only collection | `MicrosoftGraph::ApplicationTemplates::ApplicationTemplatesRequestBuilder` (`GET`, `count`, indexer) |
| `lib/applications/applications_request_builder.rb` | Generated collection + actions | `MicrosoftGraph::Applications::ApplicationsRequestBuilder` (`GET`, `POST`, `delta`, `get_by_ids`, `validate_properties`) |
| `lib/applications_with_app_id/applications_with_app_id_request_builder.rb` | Generated alternate-key builder | `MicrosoftGraph::ApplicationsWithAppId::ApplicationsWithAppIdRequestBuilder` (`GET`, `PATCH`, `DELETE`) |
| `lib/drives/item/special/special.rb` | Generated nested namespace | Nested module declaration for drive special folder endpoints |
| `lib/drives/item/special/special_request_builder.rb` | Generated nested builder | Nested request builder for special drive items |
| `lib/models/special_folder.rb` | Generated model | `MicrosoftGraph::Models::SpecialFolder` (`Parsable`, `AdditionalDataHolder`) |
| `lib/kiota-lock.json`, `lib/.kiota.log` | Codegen metadata | Kiota `1.6.0` lockfile, SHA-512 spec hash, and generation log |
| `Gemfile`, `microsoft_graph.gemspec`, `Rakefile` | Build and packaging | RubyGems manifest, Bundler hook, and Rake tasks |
| `spec/spec_helper.rb`, `.rspec` | Test harness | RSpec configuration, Faraday requirement, and dynamic `lib` loader |
| `scripts/incrementMinorVersion.ps1` | Release automation | PowerShell minor version bump script |
| `.github/workflows/ruby.yml`, `.github/workflows/release.yml`, `.github/workflows/code-ql.yml`, `.github/workflows/auto-merge-dependabot.yml`, `.github/workflows/conflicting-pr-label.yml`, `.github/workflows/projectsbot.yml` | CI and automation | Ruby tests, gem release, CodeQL scanning, Dependabot auto-merge, conflict labeling, project automation |
| `.github/dependabot.yml`, `.github/CODEOWNERS`, `.github/policies/msgraph-sdk-ruby-branch-protection.yml` | Governance | Dependency update schedule, code ownership, branch protection policy |
| `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `SECURITY.md`, `THIRD PARTY NOTICES`, `msgraph-sdk-ruby.yml`, `.vscode/settings.json`, `.gitignore` | Docs and metadata | User guide, Microsoft Docs catalog metadata, legal and editor settings |

## 4. Entry Points and Execution Flow

### Entry Points
- **Library Entry Point (`lib/microsoft_graph.rb`)**: Consuming applications execute `require "microsoft_graph"`, which synchronously loads `lib/graph_service_client.rb` (and transitively `lib/graph_base_service_client.rb` plus all top-level request builders), `lib/graph_request_adapter.rb` (and `lib/version_information.rb`), and the models namespace.
- **Adapter Entry Point (`lib/graph_request_adapter.rb`)**: Callers instantiate `MicrosoftGraph::GraphRequestAdapter.new(authentication_provider, client_options, parse_node_factory, serialization_writer_factory, client)`.
- **Client Entry Point (`lib/graph_service_client.rb`)**: Callers instantiate `MicrosoftGraph::GraphServiceClient.new(adapter)`, inheriting `GraphBaseServiceClient#initialize(request_adapter)`.
- **Test Bootstrap (`spec/spec_helper.rb`)**: Requires `microsoft_kiota_faraday`, dynamically `load`s top-level Ruby files inside `lib`, disables RSpec monkey patching, enforces `:expect` syntax, and persists example statuses to `.rspec_status`.

### End-to-End Request Call Flow
1. **Authentication Setup**: The application constructs an OAuth context (for example `MicrosoftKiotaAuthenticationOAuth::ClientCredentialContext`) and wraps it in `MicrosoftGraphCore::Authentication::OAuthAuthenticationProvider` scoped to `["https://graph.microsoft.com/.default"]`.
2. **Adapter Construction**: `GraphRequestAdapter#initialize` creates a `MicrosoftGraphCore::GraphClientOptions` instance, attaches library version telemetry, and delegates to `MicrosoftGraphCore::GraphRequestAdapterBase#initialize`.
3. **Client Construction**: `GraphServiceClient.new(adapter)` invokes `GraphBaseServiceClient#initialize(adapter)`, which calls `super(Hash.new, request_adapter, "{+baseurl}")`, registers default JSON serializer and deserializer factories on `MicrosoftKiotaAbstractions::ApiClientBuilder`, defaults empty adapter base URLs to `https://graph.microsoft.com/v1.0`, and writes `@path_parameters['baseurl']`.
4. **Fluent Navigation**: Calling chained builder methods (such as `client.applications.by_application_id("app-001")` or `client.admin.service_announcement`) instantiates child `*RequestBuilder` instances, forwarding `@path_parameters` and `@request_adapter` while appending segment or key parameters.
5. **Request Materialization**: Terminal methods (`get`, `post`, `patch`, `delete`) call `to_<verb>_request_information` to construct a `MicrosoftKiotaAbstractions::RequestInformation` with URL template, path parameters, HTTP verb symbol, `Accept` header, optional custom headers, OData-encoded query parameters, request options, and serialized body content.
6. **Async Execution and Deserialization**: The terminal method constructs an `error_mapping` hash for `"4XX"` and `"5XX"` pointing to `ODataErrorsODataError.create_from_discriminator_value` and returns `@request_adapter.send_async(...)`, yielding a Ruby `Fiber`. Calling `.resume` executes the HTTP call through `microsoft_kiota_faraday` and returns the deserialized model instance or raises the mapped OData error.

```ruby
require "microsoft_kiota_authentication_oauth"
require "microsoft_graph_core"
require "microsoft_graph"

context = MicrosoftKiotaAuthenticationOAuth::ClientCredentialContext.new(
  "tenant-id-example", "client-id-example", "client-secret-example"
)
auth_provider = MicrosoftGraphCore::Authentication::OAuthAuthenticationProvider.new(
  context, nil, ["https://graph.microsoft.com/.default"]
)
adapter = MicrosoftGraph::GraphRequestAdapter.new(auth_provider)
client = MicrosoftGraph::GraphServiceClient.new(adapter)

admin_singleton = client.admin.get.resume
app_collection = client.applications.get.resume
```

*Observed Documentation Drift*: `README.md` shows `client.users_by_id('user-id').get.resume` from an earlier Kiota generator convention, whereas Kiota `1.6.0` collection builders in this snapshot emit nested item indexers named `by_<entity>_id` (for example `by_agreement_acceptance_id`, `by_agreement_id`, `by_application_template_id`, `by_application_id`).

## 5. Core Data Models, Schemas, and State

The SDK maintains zero persistent local state and no database schema. All state is ephemeral and in-memory across three domains: Kiota model instances, request builder navigation state, and code-generation metadata.

### Model Contract (`MicrosoftGraph::Models::SpecialFolder`)
Every generated entity or complex type in `MicrosoftGraph::Models` follows the exact pattern inspected in `lib/models/special_folder.rb`:
- Mixes in `MicrosoftKiotaAbstractions::AdditionalDataHolder` and `MicrosoftKiotaAbstractions::Parsable`.
- Stores properties in private instance variables (`@additional_data`, `@name`, `@odata_type`) exposed via explicit getter and setter methods rather than `attr_accessor`.
- Initializes `@additional_data = Hash.new` in `initialize()`.
- Provides class method `create_from_discriminator_value(parse_node)` for polymorphic instantiation (non-nil guard followed by concrete class construction).
- Provides `get_field_deserializers()` returning a Hash mapping JSON wire keys (including `"@odata.type"`) to single-argument lambdas consuming typed Kiota `ParseNode` getters.
- Provides `serialize(writer)` invoking typed `SerializationWriter` methods followed by `writer.write_additional_data(@additional_data)`.

```ruby
module MicrosoftGraph
  module Models
    class SpecialFolder
      include MicrosoftKiotaAbstractions::AdditionalDataHolder, MicrosoftKiotaAbstractions::Parsable

      def initialize
        @additional_data = Hash.new
      end

      def self.create_from_discriminator_value(parse_node)
        raise StandardError, 'parse_node cannot be null' if parse_node.nil?
        SpecialFolder.new
      end

      def get_field_deserializers
        {
          "name" => lambda { |n| @name = n.get_string_value },
          "@odata.type" => lambda { |n| @odata_type = n.get_string_value }
        }
      end

      def serialize(writer)
        raise StandardError, 'writer cannot be null' if writer.nil?
        writer.write_string_value("name", @name)
        writer.write_string_value("@odata.type", @odata_type)
        writer.write_additional_data(@additional_data)
      end
    end
  end
end
```

### Core Data Structures and Invariants

| Entity or Schema | Source File | Fields and Types | Invariants |
| :--- | :--- | :--- | :--- |
| `SpecialFolder` | `lib/models/special_folder.rb` | `additional_data` (Hash), `name` (String or nil), `odata_type` (String or nil, wire `"@odata.type"`) | `@additional_data` initialized to empty `Hash`; `parse_node` and `writer` must be non-nil |
| `GraphBaseServiceClient` state | `lib/graph_base_service_client.rb` | `@path_parameters` (Hash), `@request_adapter` (Adapter), `@url_template` (`"{+baseurl}"`) | `@path_parameters['baseurl']` always populated; empty adapter base URL replaced with `https://graph.microsoft.com/v1.0` |
| `GraphClientOptions` telemetry | `lib/graph_request_adapter.rb` | `graph_service_library_version` (`"v" + VERSION`), `graph_service_version` (`"beta"`) | Always freshly allocated inside `GraphRequestAdapter#initialize` |
| `RequestInformation` | Request builders | `url_template` (String), `path_parameters` (Hash), `http_method` (Symbol `:GET`, `:POST`, `:PATCH`, `:DELETE`), `headers` (Headers), query parameters, request options, content | `Accept: application/json` added on JSON endpoints; `body` must be non-nil for `POST` and `PATCH` |
| `*GetQueryParameters` | Request builders | OData properties (`count`, `expand`, `filter`, `orderby`, `search`, `select`, `skip`, `top` subset per endpoint) | `get_query_parameter(original_name)` raises `StandardError` on nil; prefixes known OData keys with `"%24"` |
| `lib/kiota-lock.json` | `lib/kiota-lock.json` | `lockFileVersion` (`"1.0.0"`), `kiotaVersion` (`"1.6.0"`), `descriptionHash` (128-char SHA-512 hex), `clientClassName` (`"GraphBaseServiceClient"`), `clientNamespaceName` (`"MicrosoftGraph"`), `language` (`"Ruby"`), `usesBackingStore` (`false`), `includeAdditionalData` (`true`), `serializers` (Array), `deserializers` (Array), `structuredMimeTypes` (Array), `includePatterns`, `excludePatterns`, `disabledValidationRules` | `usesBackingStore` is false (no dirty-tracking wrapper); `includeAdditionalData` is true (every model mixes in `AdditionalDataHolder`) |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

The gem exports a Ruby library API and no CLI executables (`spec.bindir = "bin"` and `spec.executables` scan in `microsoft_graph.gemspec` match zero executable files). The sole standalone script is `scripts/incrementMinorVersion.ps1` for release automation.

### Microsoft Graph v1.0 HTTP and OData Protocol Surface
All HTTP requests target `https://graph.microsoft.com/v1.0` (unless overridden on the adapter before constructing `GraphServiceClient`), using OAuth2 bearer tokens scoped to `https://graph.microsoft.com/.default`, JSON wire payloads (`Accept: application/json`), and RFC 6570 URI template expansion via `@url_template` and `@path_parameters`.

| Request Builder Archetype | Inspected File | Example Full HTTP Endpoint | Supported Verbs | Navigation and Query Surface |
| :--- | :--- | :--- | :--- | :--- |
| Root Service Client | `lib/graph_base_service_client.rb` | `https://graph.microsoft.com/v1.0` | Delegates to children | 57+ top-level resource accessors (`admin`, `applications`, `devices`, `directory`, `drives`, `groups`, `me`, `policies`, `reports`, `security`, etc.) plus 4 alternate-key helpers |
| Singleton Resource | `lib/admin/admin_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/admin`, `PATCH https://graph.microsoft.com/v1.0/admin` | `:GET`, `:PATCH` | Children: `edge`, `service_announcement`, `sharepoint`; Query: `expand`, `select`; Model: `Admin` |
| Singleton Resource | `lib/app_catalogs/app_catalogs_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/appCatalogs`, `PATCH https://graph.microsoft.com/v1.0/appCatalogs` | `:GET`, `:PATCH` | Child: `teams_apps`; Query: `expand`, `select` |
| Mutable Collection | `lib/agreement_acceptances/agreement_acceptances_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/agreementAcceptances`, `POST https://graph.microsoft.com/v1.0/agreementAcceptances` | `:GET`, `:POST` | Indexer: `by_agreement_acceptance_id(id)`; Query: `search` and OData options; Model: `AgreementAcceptanceCollectionResponse` |
| Mutable Collection | `lib/agreements/agreements_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/agreements`, `POST https://graph.microsoft.com/v1.0/agreements` | `:GET`, `:POST` | Indexer: `by_agreement_id(id)`; Query: `search` and OData options; Model: `AgreementCollectionResponse` |
| Read-Only Collection | `lib/application_templates/application_templates_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/applicationTemplates` | `:GET` | Child: `count`; Indexer: `by_application_template_id(id)`; Query: `count`, `expand`, `filter`, `orderby`, `search`, `select` |
| Collection with Actions | `lib/applications/applications_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/applications`, `POST https://graph.microsoft.com/v1.0/applications` | `:GET`, `:POST` | Children: `count`, `delta`, `get_available_extension_properties`, `get_by_ids`, `validate_properties`; Indexer: `by_application_id(id)` |
| Alternate-Key Item | `lib/applications_with_app_id/applications_with_app_id_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/applications(appId='example-app-id')`, `PATCH`, `DELETE` | `:GET`, `:PATCH`, `:DELETE` | Accepts `app_id=nil` in constructor; Query: `expand`, `select` |
| Nested Drive Segment | `lib/drives/item/special/special_request_builder.rb` | `GET https://graph.microsoft.com/v1.0/drives/drive-1/special` | Builder-defined | Paired with module file `lib/drives/item/special/special.rb` |

### Wire Protocol Rules and Status Codes
- **OData Query Parameter Mapping**: `get_query_parameter(original_name)` maps `"count"` to `"%24count"`, `"expand"` to `"%24expand"`, `"filter"` to `"%24filter"`, `"orderby"` to `"%24orderby"`, `"search"` to `"%24search"`, `"select"` to `"%24select"`, and returns unrecognized names verbatim.
- **Content Negotiation**: Generated request builders set `Accept` to `application/json`. Lockfile media types declare `application/json`, `text/plain`, `application/x-www-form-urlencoded`, and `multipart/form-data`.
- **HTTP Status Handling**:
  - `2xx` responses deserialize into the endpoint's target `MicrosoftGraph::Models::*` class (single entity or `*CollectionResponse`) via `create_from_discriminator_value`, or return nil for no-content responses.
  - `4XX` and `5XX` HTTP status classes map uniformly to `MicrosoftGraph::Models::ODataErrorsODataError.create_from_discriminator_value(pn)` and raise via the request adapter.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Adapter and Client Bootstrap Algorithm
`GraphRequestAdapter#initialize` (`lib/graph_request_adapter.rb`) and `GraphBaseServiceClient#initialize` (`lib/graph_base_service_client.rb`) perform deterministic initialization before any request can execute:

```ruby
# Adapter bootstrap (lib/graph_request_adapter.rb)
def initialize(authentication_provider, client_options = default_options,
               parse_node_factory = ParseNodeFactoryRegistry.default_instance,
               serialization_writer_factory = SerializationWriterFactoryRegistry.default_instance,
               client = nil)
  options = MicrosoftGraphCore::GraphClientOptions.new # ignores caller client_options
  options.graph_service_library_version = "v" + MicrosoftGraph::VersionInformation::VERSION
  options.graph_service_version = "beta" # hardcoded despite v1.0 target
  super(authentication_provider, options, parse_node_factory, serialization_writer_factory, client)
end

# Root client bootstrap (lib/graph_base_service_client.rb)
def initialize(request_adapter)
  super(Hash.new, request_adapter, "{+baseurl}")
  ApiClientBuilder.register_default_serializer(JsonSerializationWriterFactory)
  ApiClientBuilder.register_default_deserializer(JsonParseNodeFactory)
  if @request_adapter.get_base_url.nil? || @request_adapter.get_base_url.empty?
    @request_adapter.set_base_url('https://graph.microsoft.com/v1.0')
  end
  @path_parameters['baseurl'] = @request_adapter.get_base_url
end
```

Notice that `ApiClientBuilder.register_default_serializer` and `register_default_deserializer` mutate global Kiota factory registries, registering JSON serialization and deserialization globally on client creation.

### 2. Fluent Request Builder Traversal and Parameter Propagation
Every request builder inherits `@path_parameters`, `@request_adapter`, and `@url_template` from `MicrosoftKiotaAbstractions::BaseRequestBuilder`.
- **Static Child Builders** (such as `admin`, `applications`, `edge`, `service_announcement`, `sharepoint`, `teams_apps`, `count`, `delta`, `get_available_extension_properties`, `get_by_ids`, `validate_properties`): instantiate the child builder with `(@path_parameters, @request_adapter)` without mutating the parent hash.
- **Collection Item Indexers** (such as `by_agreement_acceptance_id`, `by_agreement_id`, `by_application_template_id`, `by_application_id`): validate non-nil ID, clone `@path_parameters`, insert the path parameter key, and return the item builder.
- **Alternate-Key Builders** (such as `applications_with_app_id`, `devices_with_device_id`, `directory_roles_with_role_template_id`, `service_principals_with_app_id`): validate non-nil key (`raise StandardError, '<param> cannot be null' if <param>.nil?`) and instantiate the alternate-key builder passing the key as the third argument.

### 3. RequestInformation Construction and Asynchronous Dispatch
Every HTTP verb method pairs a pure factory (`to_<verb>_request_information`) with an execution method (`get`, `post`, `patch`, `delete`):

```ruby
def to_verb_request_information(body = nil, request_configuration = nil, verb: :GET)
  raise StandardError, 'body cannot be null' if [:POST, :PATCH].include?(verb) && body.nil?
  info = MicrosoftKiotaAbstractions::RequestInformation.new
  info.url_template = @url_template
  info.path_parameters = @path_parameters
  info.http_method = verb
  info.headers.add('Accept', 'application/json')
  unless request_configuration.nil?
    info.add_headers_from_raw_object(request_configuration.headers)
    info.set_query_string_parameters_from_raw_object(request_configuration.query_parameters) if verb == :GET
    info.add_request_options(request_configuration.options)
  end
  info.set_content_from_parsable(@request_adapter, 'application/json', body) if [:POST, :PATCH].include?(verb)
  info
end

def execute_request(info, response_factory)
  error_mapping = {
    "4XX" => lambda { |pn| MicrosoftGraph::Models::ODataErrorsODataError.create_from_discriminator_value(pn) },
    "5XX" => lambda { |pn| MicrosoftGraph::Models::ODataErrorsODataError.create_from_discriminator_value(pn) }
  }
  @request_adapter.send_async(info, response_factory, error_mapping)
end
```

### 4. Serialization, Deserialization, and Open-Type Preservation
- **Deserialization**: The Kiota parse node calls `ModelClass.create_from_discriminator_value(parse_node)`, iterates JSON keys against `model.get_field_deserializers()`, invokes matching lambdas to populate typed instance variables, and stores any unrecognized properties into `model.additional_data` because `AdditionalDataHolder` is included.
- **Serialization**: `model.serialize(writer)` writes each modeled attribute using typed `SerializationWriter` methods (such as `write_string_value`) and finishes with `writer.write_additional_data(@additional_data)` so dynamic OData annotations and custom open-type fields round-trip losslessly.

### 5. Concurrency, Caching, and Pagination Behavior
- **Concurrency**: `@request_adapter.send_async` returns a Ruby `Fiber` backed by `microsoft_kiota_faraday` and `microsoft_graph_core`. Callers explicitly trigger execution with `.resume` (`README.md`). Builders hold no mutable per-request state beyond `@path_parameters`, making distinct builder chains safe to reuse once constructed.
- **Caching and Backing Store**: No response caching and no Kiota backing store (`usesBackingStore: false`).
- **Pagination**: Collection `get` requests return a single `*CollectionResponse` page; callers must inspect `@odata.nextLink` and issue subsequent requests manually (`README.md`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Surfaces

| Mechanism | File | Keys or Settings | Effect |
| :--- | :--- | :--- | :--- |
| Gem runtime options | `lib/graph_request_adapter.rb` | `authentication_provider`, `client_options`, `parse_node_factory`, `serialization_writer_factory`, `client` | Configures auth, codecs, HTTP client, and telemetry (`graph_service_library_version`, `graph_service_version`) |
| Base URL override | `lib/graph_base_service_client.rb` | `@request_adapter.get_base_url` | Defaults to `https://graph.microsoft.com/v1.0` only when nil or empty |
| Per-request config | Request builders | `request_configuration.headers`, `.query_parameters`, `.options` | Injects custom HTTP headers, OData query params, and Kiota middleware options |
| Kiota lockfile | `lib/kiota-lock.json` | `kiotaVersion`, `descriptionHash`, `usesBackingStore`, `includeAdditionalData`, `serializers`, `deserializers`, `structuredMimeTypes` | Controls deterministic regeneration from Microsoft Graph v1.0 OpenAPI YAML |
| Test configuration | `spec/spec_helper.rb`, `.rspec` | `example_status_persistence_file_path` (`.rspec_status`), `disable_monkey_patching!`, `:expect` syntax | Governs RSpec execution and top-level `lib` loading |
| Dependency and CI policy | `.github/dependabot.yml`, `.github/policies/msgraph-sdk-ruby-branch-protection.yml` | Daily `bundler` and `github-actions` updates (limit 10); protected `main` and `master` requiring 1 review, `.github/CODEOWNERS` approval, `CodeQL` check | Enforces repository hygiene and release safety |

### Error Taxonomy
- **Synchronous Validation Errors (`StandardError`)**: Raised before network dispatch when required parameters are `nil`:
  - `'body cannot be null'` in `post`, `patch`, `to_post_request_information`, `to_patch_request_information`.
  - `'parse_node cannot be null'` in `create_from_discriminator_value`.
  - `'writer cannot be null'` in `serialize`.
  - `'original_name cannot be null'` in `get_query_parameter`.
  - `'app_id cannot be null'`, `'device_id cannot be null'`, `'role_template_id cannot be null'` in alternate-key root accessors.
- **Remote API Errors (`ODataErrorsODataError`)**: All `4XX` and `5XX` HTTP responses are mapped via `error_mapping` into `MicrosoftGraph::Models::ODataErrorsODataError`.

### Observed Defects and Edge Cases to Handle in Reimplementation
1. **Ignored `client_options` and Hardcoded `"beta"` Telemetry (`lib/graph_request_adapter.rb`)**: `GraphRequestAdapter#initialize` accepts `client_options` as an argument but discards it by allocating a new local `options = MicrosoftGraphCore::GraphClientOptions.new` and setting `options.graph_service_version = "beta"` even though the SDK targets v1.0. Reimplementations should preserve caller-supplied `client_options` and set `graph_service_version = "v1.0"` unless bug-for-bug telemetry parity is required.
2. **Kiota `1.6.0` Alternate-Key Codegen Bug (`lib/graph_base_service_client.rb`)**: Methods `applications_with_app_id(app_id)`, `devices_with_device_id(device_id)`, `directory_roles_with_role_template_id(role_template_id)`, and `service_principals_with_app_id(app_id)` pass undefined camelCase identifiers (`appId`, `deviceId`, `roleTemplateId`) and unqualified class constants (`ApplicationsWithAppIdRequestBuilder`), raising `NameError` at runtime in Ruby. A clean reimplementation must pass the snake_case parameter and fully qualified module constant (such as `MicrosoftGraph::ApplicationsWithAppId::ApplicationsWithAppIdRequestBuilder`).
3. **Lockfile vs Runtime Codec Mismatch**: `lib/kiota-lock.json` lists Text, Form, and Multipart factories alongside JSON, whereas `lib/graph_base_service_client.rb` registers only `JsonSerializationWriterFactory` and `JsonParseNodeFactory`.
4. **Unimplemented Facade Conveniences (`lib/graph_service_client.rb`)**: `GraphServiceClient` has an empty body; convenience constructors taking an authentication provider directly are absent.
5. **Eager Load Footprint and `spec_helper.rb` Reloading**: Requiring `lib/microsoft_graph.rb` traverses a huge `require_relative` graph across `20,792` files, impacting startup latency and RAM; `spec/spec_helper.rb` uses `load(f)` on top-level `lib` Ruby files, which emits constant redefinition warnings if evaluated twice.

### Packaging and Deployment
- `microsoft_graph.gemspec` packages every git-tracked file (`git ls-files -z`) while excluding top-level `test`, `spec`, and `features` directories, setting `require_paths = ["lib"]` and version `MicrosoftGraph::VersionInformation::VERSION`.
- CI and release automation span `.github/workflows/ruby.yml` (test workflow), `.github/workflows/code-ql.yml` (weekly and PR Ruby CodeQL security scanning), `.github/workflows/auto-merge-dependabot.yml` (auto-merges non-major `dependabot[bot]` PRs into `main`), `.github/workflows/conflicting-pr-label.yml` (labels dirty PRs as `conflicting`), `.github/workflows/projectsbot.yml`, `.github/workflows/release.yml`, and `scripts/incrementMinorVersion.ps1`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Install Ruby runtime and development dependencies from microsoft_graph.gemspec
bundle install

# Execute the RSpec test suite using .rspec and spec/spec_helper.rb
bundle exec rspec

# Run default Rake tasks defined in Rakefile
bundle exec rake

# Build the RubyGem package using git-tracked files
gem build microsoft_graph.gemspec

# Regenerate generated Ruby sources with Kiota 1.6.0 (matching lib/kiota-lock.json)
kiota generate --language Ruby --class-name GraphBaseServiceClient \
  --namespace-name MicrosoftGraph --output lib --openapi openapi.yaml \
  --additional-data true --backing-store false
```

### Ordered Reimplementation Steps
1. **Initialize Gem Skeleton and Version Metadata**: Create `Gemfile`, `microsoft_graph.gemspec` (`Ruby >= 3.0.0`, runtime dependency `microsoft_graph_core ~> 0.3.1`, dev dependencies `rake ~> 13.0` and `rspec ~> 3.0`), `Rakefile`, `.rspec`, and `lib/version_information.rb` defining `MicrosoftGraph::VersionInformation::VERSION`.
2. **Implement Hand-Authored Adapter and Client Facade**: Implement `lib/graph_request_adapter.rb` subclassing `MicrosoftGraphCore::GraphRequestAdapterBase` with `GraphClientOptions` telemetry wiring, `lib/graph_service_client.rb` subclassing `MicrosoftGraph::GraphBaseServiceClient`, and `lib/microsoft_graph.rb` wiring all top-level requires.
3. **Generate or Synthesize OData Models**: Using Kiota `1.6.0` (or an equivalent OpenAPI-to-Ruby generator matching `lib/kiota-lock.json`), emit `MicrosoftGraph::Models::*` classes mixing in `AdditionalDataHolder` and `Parsable`, with `initialize`, `create_from_discriminator_value`, `get_field_deserializers`, `serialize`, explicit property accessors, and `ODataErrorsODataError`.
4. **Generate or Synthesize Request Builders**: Emit `lib/graph_base_service_client.rb` and the nested `*RequestBuilder` tree inheriting `MicrosoftKiotaAbstractions::BaseRequestBuilder`, covering singleton (`GET`, `PATCH`), collection (`GET`, `POST`, `by_<entity>_id`, OData actions and functions), and alternate-key (`GET`, `PATCH`, `DELETE`) builders with nested `*GetQueryParameters` classes and `"%24"` OData query translation. Fix the camelCase alternate-key parameter bug noted in Section 8.
5. **Wire Test Suite and Transport Verification**: Implement `spec/spec_helper.rb` requiring `microsoft_kiota_faraday` and RSpec unit tests validating adapter options, base URL fallback, `RequestInformation` construction, OData query parameter mapping, `SpecialFolder` round-trip serialization with `@additional_data`, and `4XX` and `5XX` error mapping.
6. **Configure CI and Release Tooling**: Add `.github/workflows/ruby.yml`, `.github/workflows/code-ql.yml`, `.github/workflows/release.yml`, `.github/dependabot.yml`, `.github/policies/msgraph-sdk-ruby-branch-protection.yml`, and `scripts/incrementMinorVersion.ps1`.

### Grounded Source Provenance

**Inspected File Paths**: `.github/CODEOWNERS`, `.github/dependabot.yml`, `.github/policies/msgraph-sdk-ruby-branch-protection.yml`, `.github/workflows/auto-merge-dependabot.yml`, `.github/workflows/code-ql.yml`, `.github/workflows/conflicting-pr-label.yml`, `.github/workflows/projectsbot.yml`, `.github/workflows/release.yml`, `.github/workflows/ruby.yml`, `.gitignore`, `.rspec`, `.vscode/settings.json`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `Gemfile`, `LICENSE`, `README.md`, `Rakefile`, `SECURITY.md`, `THIRD PARTY NOTICES`, `lib/.kiota.log`, `lib/admin/admin_request_builder.rb`, `lib/agreement_acceptances/agreement_acceptances_request_builder.rb`, `lib/agreements/agreements_request_builder.rb`, `lib/app_catalogs/app_catalogs_request_builder.rb`, `lib/application_templates/application_templates_request_builder.rb`, `lib/applications/applications_request_builder.rb`, `lib/applications_with_app_id/applications_with_app_id_request_builder.rb`, `lib/drives/item/special/special.rb`, `lib/drives/item/special/special_request_builder.rb`, `lib/graph_base_service_client.rb`, `lib/graph_request_adapter.rb`, `lib/graph_service_client.rb`, `lib/kiota-lock.json`, `lib/microsoft_graph.rb`, `lib/models/special_folder.rb`, `lib/version_information.rb`, `microsoft_graph.gemspec`, `msgraph-sdk-ruby.yml`, `scripts/incrementMinorVersion.ps1`, `spec/spec_helper.rb`.

**Inspected Symbols**: `MicrosoftGraph`, `GraphBaseServiceClient` (`initialize`, `admin`, `agreement_acceptances`, `agreements`, `app_catalogs`, `applications`, `application_templates`, `applications_with_app_id`, `audit_logs`, `authentication_method_configurations`, `authentication_methods_policy`, `certificate_based_auth_configuration`, `chats`, `communications`, `compliance`, `connections`, `contacts`, `contracts`, `data_policy_operations`, `device_app_management`, `device_management`, `devices`, `devices_with_device_id`, `directory`, `directory_objects`, `directory_roles`, `directory_roles_with_role_template_id`, `directory_role_templates`, `domain_dns_records`, `domains`, `drives`, `education`, `employee_experience`, `external`, `filter_operators`, `functions`, `group_lifecycle_policies`, `groups`, `group_settings`, `group_setting_templates`, `identity`, `identity_governance`, `service_principals_with_app_id`), `GraphRequestAdapter` (`initialize`), `GraphServiceClient`, `VersionInformation`, `MicrosoftGraph::Models::SpecialFolder` (`additional_data`, `additional_data=`, `name`, `name=`, `odata_type`, `odata_type=`, `initialize`, `create_from_discriminator_value`, `get_field_deserializers`, `serialize`), `AdminRequestBuilder` (`edge`, `service_announcement`, `sharepoint`, `get`, `patch`, `to_get_request_information`, `to_patch_request_information`, `AdminRequestBuilderGetQueryParameters`, `get_query_parameter`), `AgreementAcceptancesRequestBuilder` (`by_agreement_acceptance_id`, `get`, `post`, `to_get_request_information`, `to_post_request_information`, `AgreementAcceptancesRequestBuilderGetQueryParameters`), `AgreementsRequestBuilder` (`by_agreement_id`, `get`, `post`, `AgreementsRequestBuilderGetQueryParameters`), `AppCatalogsRequestBuilder` (`teams_apps`, `get`, `patch`, `AppCatalogsRequestBuilderGetQueryParameters`), `ApplicationTemplatesRequestBuilder` (`count`, `by_application_template_id`, `get`, `ApplicationTemplatesRequestBuilderGetQueryParameters`), `ApplicationsRequestBuilder` (`count`, `delta`, `get_available_extension_properties`, `get_by_ids`, `validate_properties`, `by_application_id`, `get`, `post`, `ApplicationsRequestBuilderGetQueryParameters`), and `ApplicationsWithAppIdRequestBuilder` (`initialize`, `delete`, `get`, `patch`, `to_delete_request_information`, `to_get_request_information`, `to_patch_request_information`, `ApplicationsWithAppIdRequestBuilderGetQueryParameters`).