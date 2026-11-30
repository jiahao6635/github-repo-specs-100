# evgeniy-anufriev/graphite-clickhouse — Reimplementation Specification

- **Rank**: 101
- **Repository**: `evgeniy-anufriev/graphite-clickhouse`
- **URL**: https://github.com/evgeniy-anufriev/graphite-clickhouse
- **Commit / Snapshot**: `1f019fb0789f298e8680746008512f3e9f62bb0a` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`graphite-clickhouse` implements a stateless Graphite cluster read backend (`CLUSTER_SERVERS`) backed by ClickHouse rather than Whisper files. It sits behind Graphite frontends—specifically `graphite-web` (`0.9.15`, `1.0.0`, `1.1.0`), `carbonapi` (`0.14.1+`), and the deprecated `carbonzipper`—and queries ClickHouse tables populated by `carbon-clickhouse`.

Core capabilities include:
- Metric tree discovery (`find`), tag name and tag value autocompletion, series index enumeration, capability discovery, health checks, and time-series rendering across `carbonapi_v3_pb`, `protobuf`, `pickle`, and `json` encodings.
- ClickHouse-side downsampling and rollup consolidation (`internal-aggregation = true` by default) using ClickHouse `-Resample` combinators and `maxDataPoints` step alignment, plus legacy in-process aggregation.
- Multi-tier finder result caching (`mem`, `memcache`, `null`), query concurrency limiting, regex target blacklisting, Consul service discovery registration for Nginx upsync, Grafana header forwarding, diagnostic debug headers, a CLI query client, and a Docker-orchestrated end-to-end test suite.

Explicit non-goals:
- Metric ingestion and ClickHouse table writes (delegated to `carbon-clickhouse`).
- Whisper multi-archive duplication or `xFilesFactor` threshold enforcement (`GraphiteMergeTree` stores each point once and aggregates aged points during merges).
- Full Graphite function-graph evaluation beyond ClickHouse consolidation and `FilteringFunction` handling (performed by `graphite-web` or `carbonapi`).

## 2. Tech Stack, Runtime, and Dependencies

The project is written in Go (module declared in `go.mod` with `go 1.23.1`; `README.md` specifies Go `1.18+` for builds; `Makefile` enforces `GO111MODULE=on`) under the MIT license (`LICENSE`). Container builds (`Dockerfile`) compile a static Linux binary (`-extldflags "-static"`) in `golang:alpine` and run it on `alpine:latest` with `ca-certificates`. Production deployment requires a ClickHouse HTTP server (LTS recommended; ClickHouse `19.11+` for `-Resample`, `20.1.13.105+` or `20.5.2.7+` for `-OrNull`, and `20.8+` for `max-data-points` above `4096`). Linux packages are built with `nfpm` (`nfpm.yaml`), and end-to-end tests require Docker.

| Category | Dependency | Version | Purpose |
| :--- | :--- | :--- | :--- |
| Graphite Protocols | [go-graphite protocol](https://github.com/go-graphite/protocol), [go-graphite carbonapi](https://github.com/go-graphite/carbonapi) | `v1.0.0`, `v0.16.1` | `carbonapi_v3_pb` protobuf schemas, `FilteringFunction`, protocol codecs |
| Wire Codecs | [gogo protobuf](https://github.com/gogo/protobuf), [json-iterator](https://github.com/json-iterator/go), [graphite-pickle](https://github.com/lomik/graphite-pickle), [og-rek](https://github.com/lomik/og-rek), [klauspost compress](https://github.com/klauspost/compress) | `v1.3.2`, `v1.1.12`, pinned commits, `v1.17.9` | Protobuf, fast JSON, Python pickle serialization, HTTP compression |
| Config & Ingestion Types | [pelletier go-toml](https://github.com/pelletier/go-toml), [BurntSushi toml](https://github.com/BurntSushi/toml), [carbon-clickhouse](https://github.com/lomik/carbon-clickhouse) | `v1.9.5`, `v0.3.1`, `v0.11.8` | TOML parsing and default config generation, rollup config helpers |
| Caching | [go-expirecache](https://github.com/msaf1980/go-expirecache), [gomemcache](https://github.com/bradfitz/gomemcache) | `v0.0.2`, pinned commit | Bounded in-memory TTL cache (`mem`) and Memcached client (`memcache`) |
| Observability & UI | [uber zap](https://pkg.go.dev/go.uber.org/zap), [zapwriter](https://github.com/lomik/zapwriter), [go-statsd-client](https://github.com/cactus/go-statsd-client), [go-metrics](https://github.com/msaf1980/go-metrics), [prometheus client_golang](https://github.com/prometheus/client_golang), [prometheus-ui-static](https://github.com/lomik/prometheus-ui-static) | `v1.24.0`, pinned, `v5.1.0`, `v0.0.14`, `v1.20.3`, `v0.2.54-1.1` | Structured logging, Graphite and StatsD metrics, Prometheus export and UI |
| Utilities & Testing | [grafana regexp](https://github.com/grafana/regexp), [go-stringutils](https://github.com/msaf1980/go-stringutils), [go-syncutils](https://github.com/msaf1980/go-syncutils), [go-timeutils](https://github.com/msaf1980/go-timeutils), [golang sync](https://pkg.go.dev/golang.org/x/sync), [pkg errors](https://github.com/pkg/errors), [testify](https://github.com/stretchr/testify) | pinned, `v0.1.6`, `v0.0.3`, `v0.0.4`, `v0.10.0`, `v0.9.1`, `v1.9.0` | Fast regex matching, duration and string helpers, synchronization, unit tests |

## 3. Architecture, Directory Layout, and Module Structure

`graphite-clickhouse` follows a modular layered architecture: an HTTP handler tier dispatches to composable ClickHouse query builders (`finder`, `find`, `autocomplete`, `index`, render), guarded by pluggable caching (`cache`), concurrency limiters (`limiter`), and shared configuration (`config`).

| Subsystem | Grounded File Paths | Responsibilities |
| :--- | :--- | :--- |
| Server Bootstrap & Build | `graphite-clickhouse.go`, `Makefile`, `Dockerfile`, `nfpm.yaml`, `go.mod`, `LICENSE` | Daemon `main`, `Version` constant, HTTP mux wiring, static container and DEB plus RPM packaging |
| Configuration | `config/config.go`, `config/json.go`, `config/config_test.go`, `config/json_test.go`, `config/.gitignore` | TOML and JSON config structs (`Common`, `CacheConfig`, `FeatureFlags`, `IndexReverseRule`, `Costs`, `SDType`) and tests |
| Find HTTP Layer | `find/find.go`, `find/handler.go` | Metric find query orchestration, cache lookup, response marshaling |
| ClickHouse Finder Strategies | `finder/finder.go`, `finder/base.go`, `finder/index.go`, `finder/date.go`, `finder/reverse.go`, `finder/date_reverse.go`, `finder/prefix.go`, `finder/tag.go`, `finder/tagged.go`, `finder/plain_from_tagged.go`, `finder/blacklist.go`, `finder/unescape.go`, `finder/mock.go` | Composable ClickHouse discovery across direct, reversed, date-partitioned, prefix, index, and tagged tables; blacklisting, path unescaping, test mocks |
| Tags, Index, Health & Capabilities | `autocomplete/autocomplete.go`, `autocomplete/autocomplete_test.go`, `index/index.go`, `index/handler.go`, `healthcheck/healthcheck.go`, `capabilities/handler.go` | Tag name and value autocomplete, metric index export, liveness endpoint, capability negotiation |
| Caching & Limiting | `cache/cache.go`, `limiter/interface.go`, `limiter/limiter.go`, `limiter/alimiter.go` | `BytesCache` interface (`mem`, `memcache`, `null` backends); static and adaptive concurrency limiters |
| Core Shared Utilities | `pkg/alias/map.go`, `pkg/dry/math.go` | Thread-safe storage-to-display alias `Map`; integer step-alignment math (`FloorToMultiplier`, `Ceil`, `GCD`, `LCM`) |
| Standalone CLI Client | `cmd/graphite-clickhouse-client/main.go` | CLI invoking find, tag autocomplete, and render endpoints and printing decoded responses |
| End-to-End Test Runner | `cmd/e2e-test/main.go`, `cmd/e2e-test/e2etesting.go`, `cmd/e2e-test/checks.go`, `cmd/e2e-test/clickhouse.go`, `cmd/e2e-test/carbon-clickhouse.go`, `cmd/e2e-test/graphite-clickhouse.go`, `cmd/e2e-test/rproxy.go`, `cmd/e2e-test/container.go`, `cmd/e2e-test/utils.go`, `cmd/e2e-test/errors.go` | Dockerized ClickHouse and `carbon-clickhouse` lifecycle, fault-injecting HTTP reverse proxy, assertion runner |
| SQL Schemas & Test Specs | `tests/clickhouse/rollup/init.sql`, `tests/clickhouse/rollup_tls/init.sql`, `issues/daytime/test.toml`, plus 21 scenario specs (see Section 9) | ClickHouse DDL fixtures and declarative TOML end-to-end test scenarios |
| Documentation | `README.md`, `doc/aggregation.md`, `doc/config.md`, `doc/debugging.md`, `doc/index-table.md`, `doc/release.md`, `deploy/doc/.gitignore` | Stack overview, `-Resample` design notes, generated config reference, debugging and release docs |

## 4. Entry Points and Execution Flow

The repository compiles into three executables.

### 1. Server Daemon (`graphite-clickhouse.go`)
- Built via `Makefile` (`-ldflags '-X main.BuildVersion=$(VERSION)'`, where `VERSION` comes from `const Version` in `graphite-clickhouse.go` or `git describe` when `DEVEL != 0`).
- Startup sequence:
  1. Parse CLI flags (including `-config-print-default` to dump default TOML configuration and exit, and `-pprof` to override `Common.PprofListen`).
  2. Load TOML configuration into `Common`, `FeatureFlags`, ClickHouse, rollup, debug, and logging structures; compile `Common.TargetBlacklist` patterns into `Common.Blacklist`.
  3. Initialize `Common.FindCache` (`mem`, `memcache`, or `null`), concurrency limiters (`limiter/limiter.go`, `limiter/alimiter.go`), optional periodic memory release (`Common.MemoryReturnInterval`), and optional Consul service discovery (`Common.SDType == SDNginx`).
  4. Bind HTTP handlers (`find/handler.go`, `autocomplete/autocomplete.go`, `index/handler.go`, `capabilities/handler.go`, `healthcheck/healthcheck.go`, render, and optional pprof listener).
- Request execution path:
  1. Assign per-request `X-Gch-Request-Id` and extract Grafana headers (`X-Dashboard-Id`, `X-Grafana-Org-Id`, `X-Panel-Id`) plus `Common.HeadersToLog` and debug headers.
  2. Reject blacklisted targets (`finder/blacklist.go`) with an empty answer.
  3. Check `Common.FindCache`; on hit, emit `X-Cached-Find` and bypass ClickHouse discovery.
  4. Acquire a limiter slot and execute the selected `finder` chain (`finder/index.go`, `finder/tagged.go`, `finder/date.go`, `finder/reverse.go`, `finder/date_reverse.go`, `finder/prefix.go`, `finder/unescape.go`) against ClickHouse HTTP.
  5. Merge resolved storage series and display paths via `pkg/alias/map.go` (`Map.MergeTarget`), optionally storing newline-delimited cache bytes.
  6. For render requests, compute aligned step and time bounds (`pkg/dry/math.go`), query ClickHouse data tables (using `-Resample` when `internal-aggregation` is enabled), optionally pad missing metrics with `NaN` (`Common.AppendEmptySeries`), marshal into the requested wire format, and release the limiter.

### 2. CLI Client (`cmd/graphite-clickhouse-client/main.go`)
- `main` parses flags (including repeatable `-target` via `StringSlice`), resolves the local timezone (`datetime.Timezone("")`) and `from` plus `until` epoch seconds (`datetime.DateParamToEpoch`, defaulting empty `-until` to `"now"` when targets are present), parses `-maxDataPoints`, constructs an `http.Client` with `-timeout`, and sequentially runs enabled requests (`client.MetricsFind`, `client.TagsValues`, `client.TagsNames`, `client.Render`). Prints response headers and formatted results to stdout, exiting `1` on any argument error or failed request.

### 3. End-to-End Test Runner (`cmd/e2e-test/main.go`)
- `main` expands `-config` recursively (`expandFilename`, `expandDir`, `IsDir`) to discover `.toml` specs, parses each via `loadConfig`, pre-validates via `initTest`, creates `DockerNetwork`, iterates unique ClickHouse container keys (`Clickhouse.Key`), starts ClickHouse (`clickhouseStart`) and polls `Clickhouse.Alive`, executes `runTest` -> `testGraphiteClickhouse` (starting `CarbonClickhouse`, ingesting `InputMetric` rows via `sendPlain`, launching `HttpReverseProxy` and `GraphiteClickhouse`) -> `verifyGraphiteClickhouse` (`verifyMetricsFind`, `verifyTags`, `verifyRender`), stops containers (`clickhouseStop`), optionally removes images (`imageDelete`), and exits `0` or `1`.

## 5. Core Data Models, Schemas, and State

### ClickHouse Storage Schema
Defined identically across `tests/clickhouse/rollup/init.sql` (daily `PARTITION BY Date`) and `tests/clickhouse/rollup_tls/init.sql` (monthly `PARTITION BY toYYYYMM(Date)`):

```sql
CREATE TABLE IF NOT EXISTS default.graphite (
  Path String, Value Float64, Time UInt32, Date Date, Timestamp UInt32
) ENGINE = GraphiteMergeTree('graphite_rollup')
PARTITION BY Date ORDER BY (Path, Time);

CREATE TABLE IF NOT EXISTS default.graphite_reverse (
  Path String, Value Float64, Time UInt32, Date Date, Timestamp UInt32
) ENGINE = GraphiteMergeTree('graphite_rollup')
PARTITION BY Date ORDER BY (Path, Time);

CREATE TABLE IF NOT EXISTS default.graphite_index (
  Date Date, Level UInt32, Path String, Version UInt32
) ENGINE = ReplacingMergeTree(Version)
PARTITION BY Date ORDER BY (Level, Path, Date);

CREATE TABLE IF NOT EXISTS default.graphite_tags (
  Date Date, Tag1 String, Path String, Tags Array(String), Version UInt32
) ENGINE = ReplacingMergeTree(Version)
PARTITION BY Date ORDER BY (Tag1, Path, Date);
```

State invariants:
- `graphite` stores dot-separated forward metric paths; `graphite_reverse` stores segment-reversed paths for suffix-selective lookups.
- `GraphiteMergeTree('graphite_rollup')` stores every point once and consolidates points asynchronously when their age exceeds retention thresholds (for example `0:60,1d:5m,1w:1h,1y:1d`), retaining oldest data at the coarsest step rather than dropping expired points.
- `graphite_index` indexes metric path prefixes by tree depth `Level`, deduplicated by `Version`; `graphite_tags` indexes tagged series keyed on primary tag `Tag1` with full `Tags Array(String)`.

### Configuration Models (`config/config.go`)
```go
type SDType uint8
const ( SDNone SDType = iota; SDNginx ) // "", "0", "nginx"

type CacheConfig struct {
    Type                string        `toml:"type" json:"type"`
    Size                int           `toml:"size-mb" json:"size-mb"`
    MemcachedServers    []string      `toml:"memcached-servers" json:"memcached-servers"`
    DefaultTimeoutSec   int32         `toml:"default-timeout" json:"default-timeout"`
    ShortTimeoutSec     int32         `toml:"short-timeout" json:"short-timeout"`
    FindTimeoutSec      int32         `toml:"find-timeout" json:"find-timeout"`
    ShortDuration       time.Duration `toml:"short-duration" json:"short-duration"`
    ShortUntilOffsetSec int64         `toml:"short-offset" json:"short-offset"`
}

type FeatureFlags struct {
    UseCarbonBehavior    bool `toml:"use-carbon-behaviour" json:"use-carbon-behaviour"`
    DontMatchMissingTags bool `toml:"dont-match-missing-tags" json:"dont-match-missing-tags"`
}

type IndexReverseRule struct {
    Suffix, Prefix, RegexStr, Reverse string
    Regex *regexp.Regexp
}
type Costs struct { Cost *int; ValuesCost map[string]int }
```

`Common` (`config/config.go`) holds runtime server state: `Listen`, `PprofListen`, `MaxCPU`, `MaxMetricsInFindAnswer`, `MaxMetricsPerTarget`, `AppendEmptySeries`, `TargetBlacklist` plus compiled `Blacklist []*regexp.Regexp`, `MemoryReturnInterval`, `HeadersToLog`, Consul service discovery tuning (`BaseWeight`, `DegragedMultiply`, `DegragedLoad`, `SDType`, `SD`, `SDNamespace`, `SDDc`, `SDExpire`), `FindCacheConfig`, and runtime `FindCache cache.BytesCache`. `IndexReverse` maps `"direct"` (`IndexDirect`), `"auto"` (`IndexAuto`), and `"reversed"` (`IndexReversed`), and `IndexReverses` is `[]*IndexReverseRule`.

### Alias Map & E2E Test Models
- `pkg/alias/map.go`: `Value` and mutex-guarded `Map` (`New`, `Merge`, `MergeTarget`, `Len`, `Size`, `Series`, `DisplayNames`, `Get`) link ClickHouse storage metric keys to display paths (`r.Abs(...)`) and original targets while supporting reversed-path queries (`Series(isReverse bool)`).
- `cmd/e2e-test/main.go`, `cmd/e2e-test/e2etesting.go`, `cmd/e2e-test/rproxy.go`: `MainConfig` wraps `TestSchema` (`HasTLSSettings()`), defining `Clickhouse`, `CarbonClickhouse`, `GraphiteClickhouse`, `HttpReverseProxy` (carrying lock-free `AtomicDuration` delay and injectable `BreakWithStatusCode`), `InputMetric`, `Metric`, `Point`, `RenderCheck`, `MetricsFindCheck`, and `TagsCheck`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP Endpoints
The daemon listens on `Common.Listen` (client default `http://127.0.0.1:9090`) and serves ClickHouse queries over HTTP or HTTPS (`http://localhost:8123/?readonly=2&log_queries=1`; HTTP Basic Auth credentials for a read-only ClickHouse user may be embedded in the URL authority).

| Method & Example URL | Defining Files | Query Parameters & Formats | Response Contract |
| :--- | :--- | :--- | :--- |
| `GET http://127.0.0.1:9090/render` (also `POST` for `carbonapi_v3_pb`) | `graphite-clickhouse.go`, `cmd/graphite-clickhouse-client/main.go` | `target`, `from`, `until`, `maxDataPoints`, `format` (`carbonapi_v3_pb`, `protobuf`, `pickle`, `json`), `FilteringFunction` | Time-series metrics (`Name`, `PathExpression`, `ConsolidationFunc`, `XFilesFactor`, `AppliedFunctions`, `StartTime`, `StopTime`, `StepTime`, `RequestStartTime`, `RequestStopTime`, `Values`) |
| `GET http://127.0.0.1:9090/metrics/find/` | `find/handler.go`, `find/find.go` | `query`, `from`, `until`, `format` (`carbonapi_v3_pb`, `protobuf`, `pickle`, `json`) | Array of `{ Path, IsLeaf }` match records |
| `GET http://127.0.0.1:9090/tags/autoComplete/tags` | `autocomplete/autocomplete.go` | Tag query (`[tagPrefix];tag1=value1;tag2=~value*` or `<>`), `limit`, `from`, `until`, `format` (default `json`) | JSON array of matching tag names |
| `GET http://127.0.0.1:9090/tags/autoComplete/values` | `autocomplete/autocomplete.go` | Tag value query (`searchTag[=valuePrefix];tag1=value1;tag2=~value*` or `<>`), `limit`, `from`, `until`, `format` (default `json`) | JSON array of matching tag values |
| `GET http://127.0.0.1:9090/index` | `index/handler.go`, `index/index.go` | Index export parameters | Metric index stream |
| `GET http://127.0.0.1:9090/capabilities` | `capabilities/handler.go` | None | Backend protocol capability metadata |
| `GET http://127.0.0.1:9090/healthcheck` | `healthcheck/healthcheck.go` | None | HTTP `200 OK` liveness check (polled by `GraphiteClickhouse.Alive`) |
| `GET http://127.0.0.1:9090/debug/pprof` | `config/config.go` (`Common.PprofListen`) | Standard Go pprof profiles | Served on dedicated `pprof-listen` address when enabled |

### Special HTTP Headers (`README.md`, `cmd/e2e-test/checks.go`)
| Direction | Header | Behavior |
| :--- | :--- | :--- |
| Request | `X-Dashboard-Id`, `X-Grafana-Org-Id`, `X-Panel-Id` | Logged and forwarded to ClickHouse query context |
| Request | `X-Gch-Debug-External-Data` | When non-empty and `[debug]` `directory`, `directory-perm`, `external-data-perm` are valid, writes external data table dumps to disk |
| Request | `X-Gch-Debug-Output` | Enables debug output processing for `format=carbonapi_v3_pb` and `format=json` render responses |
| Request | `X-Gch-Debug-Protobuf` | Enables original marshallers for `protobuf` and `carbonapi_v3_pb` to verify binary integrity |
| Response | `X-Gch-Request-Id` | Correlation ID assigned to the request (`requestId`) |
| Response | `X-Cached-Find` | Signals finder cache hit and TTL (`isFindCached`) |

### CLI Commands & Exit Codes
| Binary & Entry File | Key Flags | Default & Exit Behavior |
| :--- | :--- | :--- |
| `graphite-clickhouse` (`graphite-clickhouse.go`) | `-config-print-default`, `-pprof` | Prints default TOML config to stdout or runs HTTP server; `-pprof` overrides `Common.PprofListen` |
| `graphite-clickhouse-client` (`cmd/graphite-clickhouse-client/main.go`) | `-address`, `-from`, `-until`, `-maxDataPoints`, `-find`, `-tags_values`, `-tags_names`, `-limit`, `-timeout`, `-target` (repeatable), `-format` | Defaults: `http://127.0.0.1:9090`, `from="0"`, `until="now"` (for targets), `maxDataPoints=1048576`, `timeout=1m`, `FormatPb_v3` for find and render, `FormatJSON` for tags. Exit `0` on success, `1` on parse or HTTP error |
| `e2e-test` (`cmd/e2e-test/main.go`) | `-config`, `-verbose`, `-break`, `-abort`, `-cleanup`, `-rmi` | Honors `DOCKER_E2E` env (default `docker`). `-break` enters interactive `debug` loop (`y` continues, `k` kills daemon). Exit `0` when `failed == 0`, `1` otherwise |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. ClickHouse-Side Time-Series Aggregation (`doc/aggregation.md`)
`graphite-clickhouse` supports two primary data-fetch paths controlled by `[clickhouse]` `internal-aggregation` (default `true` since v0.13.0):
- **ClickHouse-side `-Resample` aggregation (`internal-aggregation = true`)**: Replaces both legacy row-per-point fetching (`SELECT Path, Time, Value, Timestamp`) and `groupArray` aggregation in Go. Using the April 2021 query form (which avoids `-OrNull` for broader ClickHouse compatibility), ClickHouse shards aggregate points into aligned `$step` buckets before returning data to the query initiator:

```sql
WITH anyResample($from, $until, $step)(toUInt32(intDiv(Time, $step) * $step), Time) AS mask
SELECT Path,
  arrayFilter(m -> m != 0, mask) AS times,
  arrayFilter((v, m) -> m != 0, ${func}Resample($from, $until, $step)(Value, Time), mask) AS values
FROM data
WHERE Path IN (SELECT Path FROM external_table) AND Date >= $fromDate AND Time >= $from AND Time <= $until
GROUP BY Path
```

- **`maxDataPoints` downsampling**: When frontends (`carbonapi` `0.14+` over `carbonapi_v3_pb`) supply `maxDataPoints`, the effective query `$step` is raised so returned points stay within `min(maxDataPoints, config.max-data-points)` before applying frontend functions. For wide ranges (986 metrics over 7 days, `maxDataPoints=100`), `-Resample` cuts binary payload from 530 MiB (row-per-point) and 150 MiB (`groupArray`) down to 1 MiB.
- **In-process aggregation (`internal-aggregation = false`)**: Fetches raw points (or `groupArray` tuples) from ClickHouse and rolls them up in Go according to rollup precision.

### 2. Integer Step Alignment & Time-Grid Math (`pkg/dry/math.go`)
Time-bucket boundaries and cross-series least-common step calculations rely on deterministic `int64` primitives:
- `FloorToMultiplier(x, m)`: returns `0` when `x <= 0 || m <= 0`, otherwise `(x / m) * m`.
- `Ceil(x, d)` and `CeilToMultiplier(x, m)`: rounds positive intervals up to bucket counts and step multiples.
- `GCD(a, b)`: normalizes negative `b` (`if b < 0 { b = -b }`) and runs Euclidean modulo iteration until `b == 0`.
- `LCM(a, b)`: computes `-a / GCD(a, b) * b` when `a * b < 0`, else `a / GCD(a, b) * b` (dividing before multiplying to reduce overflow risk).
- `Max(x, y)` and `Min(x, y)`: clamps request and series bounds.

### 3. Composable Metric Discovery, Reverse Routing, and Aliasing
- **Finder chain** (`finder/finder.go` and sibling files): Selects among `finder/index.go` (`graphite_index`), `finder/tagged.go` and `finder/tag.go` (`graphite_tags`), `finder/plain_from_tagged.go`, `finder/date.go`, `finder/reverse.go`, `finder/date_reverse.go`, `finder/prefix.go`, `finder/base.go`, and `finder/unescape.go`, after short-circuiting regex matches in `finder/blacklist.go`.
- **Direct vs reversed routing (`config/config.go`)**: Evaluates `IndexReverses` (`IndexReverseRule` with `Prefix`, `Suffix`, compiled `Regex`) to pick `IndexAuto`, `IndexDirect`, or `IndexReversed`. Reversed queries target `graphite_reverse` when wildcards appear early in the path and suffixes are selective.
- **Tag selectivity & feature flags**: `Costs` (`Cost`, `ValuesCost`) weights tag predicates to pick the primary `Tag1` filter in `graphite_tags`. `FeatureFlags.UseCarbonBehavior` aligns tag query semantics with Carbon; `FeatureFlags.DontMatchMissingTags` prevents `!=` and `!=~` `seriesByTag` expressions from matching metrics that omit the tag.
- **Alias mapping (`pkg/alias/map.go`)**:

```go
func (m *Map) MergeTarget(r finder.Result, target string, saveCache bool) []byte {
    var buf bytes.Buffer
    series := r.Series()
    buf.Grow(len(series) * 24)
    for i := 0; i < len(series); i++ {
        if saveCache { buf.Write(series[i]); buf.WriteByte('\n') }
        key := string(series[i])
        if len(key) == 0 { continue }
        abs := string(r.Abs(series[i]))
        // Acquire m.lock and append Value{Target: target, DisplayName: abs} for key
    }
    return buf.Bytes()
}
```

`Map.Series(isReverse bool)` yields unique ClickHouse storage paths, reversing dot segments when `isReverse` is true.

### 4. Multi-Tier Finder Caching, Empty Series, Limiters, and Service Discovery
- **Cache TTL selection (`config/config.go`, `doc/config.md`)**:
  - Find and tag autocomplete queries use `FindTimeoutSec` (disabled when `0`).
  - Render discovery queries select `ShortTimeoutSec` when `queryDuration <= ShortDuration` and `now - until <= ShortUntilOffsetSec` (for example `61` seconds), falling back to `DefaultTimeoutSec` for longer or older windows.
  - Backends are `mem` (`go-expirecache`, capped by `Size` MiB), `memcache` (`gomemcache`), or `null`.
- **Empty series handling**: When `Common.AppendEmptySeries` is `true`, discovered metrics lacking ClickHouse rows still return a full step-aligned slice of `NaN` values; when `false`, empty series are dropped.
- **Concurrency limiting**: `limiter/interface.go`, `limiter/limiter.go`, and `limiter/alimiter.go` cap concurrent ClickHouse queries (static and weighted or adaptive policies covered by `tests/limitera/test.toml`, `tests/limitermax/test.toml`, `tests/limiterw/test.toml`, `tests/limiterwn/test.toml`).
- **Service discovery (`Common.SDType == SDNginx`)**: Registers the node in Consul (`Common.SD`, `Common.SDNamespace`, `Common.SDDc` with primary datacenter first and others as backup, cleanup expiry `Common.SDExpire` minimum `24h`), adjusting weight from `Common.BaseWeight` via `Common.DegragedMultiply` (default `4.0`) once normalized load average exceeds `Common.DegragedLoad` (default `1.0`).
- **Filtering functions & E2E fault proxy**: `parseFilteringFunctions` (`cmd/e2e-test/checks.go`) splits `"funcName(arg1, 'arg2')"` into `carbonapi_v3_pb.FilteringFunction{Name, Arguments}` (trimming spaces, `)`, and `'`). `HttpReverseProxy` (`cmd/e2e-test/rproxy.go`) forwards ClickHouse HTTP traffic while applying atomic latency (`AtomicDuration`) and synthetic HTTP status failures (`BreakWithStatusCode`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Reference (`config/config.go`, `doc/aggregation.md`, `doc/config.md`)
| Section | Key | Type & Default | Semantics |
| :--- | :--- | :--- | :--- |
| `[common]` | `listen`, `pprof-listen` | `string` | Primary HTTP listener and optional pprof listener |
| `[common]` | `max-cpu`, `memory-return-interval` | `int`, `duration` | `GOMAXPROCS` cap; periodic OS memory release when `> 0` |
| `[common]` | `max-metrics-in-find-answer`, `max-metrics-per-target` | `int` (`0` = unlimited) | Safety caps for find answers and render targets |
| `[common]` | `append-empty-series`, `target-blacklist`, `headers-to-log` | `bool`, `[]string`, `[]string` | Emit `NaN` for empty series; regex deny list; extra logged headers |
| `[common]` | `base_weight`, `degraged-multiply`, `degraged-load-avg`, `service-discovery-type`, `service-discovery`, `service-discovery-ns`, `service-discovery-ds`, `service-discovery-expire` | `int`, `float64` (`4.0`, `1.0`), `SDType`, `string` (`graphite`), `[]string`, `duration` (`>= 24h`) | Consul Nginx upsync registration (preserve exact TOML key spellings) |
| `[common.find-cache]` | `type`, `size-mb`, `memcached-servers`, `default-timeout`, `short-timeout`, `find-timeout`, `short-duration`, `short-offset` | `string`, `int`, `[]string`, `int32`, `duration`, `int64` | Cache backend (`mem`, `memcache`, `null`) and TTL tiers |
| `[feature-flags]` | `use-carbon-behaviour`, `dont-match-missing-tags` | `bool`, `bool` | Carbon-compatible tag handling and negated tag semantics |
| `[clickhouse]` | `url`, `internal-aggregation`, `max-data-points` | `string`, `bool` (`true`), `int` (`1048576`) | ClickHouse HTTP endpoint, `-Resample` toggle, point cap (`<= 4096` on CH `< 20.8`) |
| `[debug]` | `directory`, `directory-perm`, `external-data-perm` | `string`, file modes | Required together to enable `X-Gch-Debug-External-Data` dumps |
| Env Vars | `DOCKER_E2E`, `GO`, `DEVEL`, `ARCH`, `REPO` | `string` | Container binary override (`docker`), Go binary, dev versioning, target arch, Packagecloud repo |

### Error Taxonomy, Edge Cases, and Compatibility Quirks
- **Configuration errors**: `SDType.Set` rejects unsupported values with `invalid sd type %q`; TOML and JSON round-trip invariants are tested in `config/config_test.go` and `config/json_test.go`.
- **Query safeguards**: Blacklisted targets immediately return empty responses; wildcard distance and minimum tag query constraints (`tests/wildcard_min_distance/test.toml`, `tests/tags_min_in_query/test.toml`) prevent full table scans; upstream HTTP errors and TLS failures propagate cleanly (`tests/error_handling/test.toml`, `tests/tls/test.toml`).
- **Config key compatibility**: Reimplementations MUST keep exact upstream TOML and JSON tag spellings from `config/config.go`, including `degraged-multiply`, `degraged-load-avg`, `service-discovery-ds`, `base_weight`, and `use-carbon-behaviour`.
- **Legacy frontend quirk (`README.md`)**: `graphite-web` `0.9.x` refuses `CLUSTER_SERVERS` pointing at localhost unless wrapped with a custom `ForceLocal` string subclass returning a non-local `split` value.
- **Observed tool edge cases**: `cmd/graphite-clickhouse-client/main.go` checks `if i == len(r)` while printing render items (always false for `0 <= i < len(r)`, emitting trailing commas); `HttpReverseProxy.Start` in `cmd/e2e-test/rproxy.go` reuses the `"reverse proxy already started"` message on `url.Parse` errors; `cmd/e2e-test/container.go` panics if `DockerBinary` is empty.

### Deployment & Packaging
- **Container (`Dockerfile`)**: Multi-stage Alpine build producing a static binary launched via `CMD ["graphite-clickhouse"]`.
- **DEB & RPM (`Makefile`, `nfpm.yaml`)**: Cross-compiles Linux `amd64` and `arm64` binaries (`make gox-build`), generates default config via `-config-print-default`, builds `.deb` and `.rpm` packages (`make nfpm-deb`, `make nfpm-rpm`), creates MD5 and SHA256 checksums (`make sum-files`), and publishes via `package_cloud` to `go-graphite` (`stable` and `autobuilds`) for EL 7, 8, 9, Ubuntu (`xenial`, `bionic`, `focal`), and Debian (`stretch`, `buster`, `bullseye`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
```sh
make                  # Build graphite-clickhouse binary with BuildVersion ldflag
make debug            # Build unoptimized binary (-gcflags=all='-N -l')
make client           # Build graphite-clickhouse-client CLI
make e2e-test         # Build e2e-test runner
make test             # Run Go unit test suite with race detector (-race)
make config           # Regenerate doc/config.md using -config-print-default
make nfpm-deb         # Cross-compile amd64 and arm64 and package .deb via nfpm.yaml
make nfpm-rpm         # Cross-compile amd64 and arm64 and package .rpm via nfpm.yaml
docker build -t graphite-clickhouse .
./graphite-clickhouse -config-print-default
./e2e-test -cleanup -verbose -config tests/agg_internal/test.toml
```

### Ordered Reimplementation Steps
1. **Provision ClickHouse Schema**: Apply `tests/clickhouse/rollup/init.sql` (or monthly partitioning from `tests/clickhouse/rollup_tls/init.sql`) with `graphite_rollup` configuration for `GraphiteMergeTree`.
2. **Implement Configuration Layer**: Build `config/config.go` and `config/json.go` preserving every TOML and JSON tag, `SDType` codecs, regex blacklist compilation, `CacheConfig`, `FeatureFlags`, `IndexReverseRule`, and `Costs`, verified by `config/config_test.go` and `config/json_test.go`.
3. **Implement Core Primitives**: Build `pkg/dry/math.go`, mutex-safe `pkg/alias/map.go`, `cache/cache.go` (`mem`, `memcache`, `null`), and concurrency limiters (`limiter/interface.go`, `limiter/limiter.go`, `limiter/alimiter.go`).
4. **Implement Finder Subsystem**: Build composable ClickHouse query strategies (`finder/finder.go`, `finder/base.go`, `finder/index.go`, `finder/date.go`, `finder/reverse.go`, `finder/date_reverse.go`, `finder/prefix.go`, `finder/tag.go`, `finder/tagged.go`, `finder/plain_from_tagged.go`, `finder/blacklist.go`, `finder/unescape.go`, `finder/mock.go`) with reverse-index routing and cost-ordered tag filtering.
5. **Implement HTTP Handlers & Query Engine**: Build `healthcheck/healthcheck.go`, `capabilities/handler.go`, `index/index.go`, `index/handler.go`, `find/find.go`, `find/handler.go`, `autocomplete/autocomplete.go`, and the render pipeline with `-Resample` SQL generation, `maxDataPoints` scaling, `AppendEmptySeries`, special request and response headers, and `carbonapi_v3_pb`, `protobuf`, `pickle`, plus `json` codecs.
6. **Wire Daemon Entry Point**: Assemble `graphite-clickhouse.go` with `-config-print-default`, optional pprof server, `MemoryReturnInterval` ticker, and Consul `SDNginx` weight updater.
7. **Implement Client & E2E Harness**: Build `cmd/graphite-clickhouse-client/main.go` and the Docker test harness (`cmd/e2e-test/main.go` and companion files), then pass `make test` and all 22 TOML end-to-end scenarios.

### Grounded Source Provenance
- **Manifests & Docs**: `Dockerfile`, `LICENSE`, `Makefile`, `README.md`, `go.mod`, `nfpm.yaml`, `doc/aggregation.md`, `doc/config.md`, `doc/debugging.md`, `doc/index-table.md`, `doc/release.md`, `deploy/doc/.gitignore`.
- **Schemas & Configs**: `tests/clickhouse/rollup/init.sql`, `tests/clickhouse/rollup_tls/init.sql`, `config/.gitignore`, `config/config.go`, `config/config_test.go`, `config/json.go`, `config/json_test.go`.
- **Server, Handlers, Finders, Cache, Limiters & Core Packages**: `graphite-clickhouse.go`, `autocomplete/autocomplete.go`, `autocomplete/autocomplete_test.go`, `cache/cache.go`, `capabilities/handler.go`, `find/find.go`, `find/handler.go`, `finder/base.go`, `finder/blacklist.go`, `finder/date.go`, `finder/date_reverse.go`, `finder/finder.go`, `finder/index.go`, `finder/mock.go`, `finder/plain_from_tagged.go`, `finder/prefix.go`, `finder/reverse.go`, `finder/tag.go`, `finder/tagged.go`, `finder/unescape.go`, `healthcheck/healthcheck.go`, `index/handler.go`, `index/index.go`, `limiter/alimiter.go`, `limiter/interface.go`, `limiter/limiter.go`, `pkg/alias/map.go`, `pkg/dry/math.go`.
- **CLI & E2E Harness**: `cmd/graphite-clickhouse-client/main.go`, `cmd/e2e-test/main.go`, `cmd/e2e-test/carbon-clickhouse.go`, `cmd/e2e-test/checks.go`, `cmd/e2e-test/clickhouse.go`, `cmd/e2e-test/container.go`, `cmd/e2e-test/e2etesting.go`, `cmd/e2e-test/errors.go`, `cmd/e2e-test/graphite-clickhouse.go`, `cmd/e2e-test/rproxy.go`, `cmd/e2e-test/utils.go`.
- **E2E Scenario Fixtures**: `issues/daytime/test.toml`, `tests/agg_internal/test.toml`, `tests/agg_latest/test.toml`, `tests/agg_merge/test.toml`, `tests/agg_oneblock/test.toml`, `tests/consolidateBy/test.toml`, `tests/emptyseries_append/test.toml`, `tests/emptyseries_noappend/test.toml`, `tests/error_handling/test.toml`, `tests/feature_flags_both_true/test.toml`, `tests/feature_flags_dont_match_missing_tags/test.toml`, `tests/feature_flags_false/test.toml`, `tests/feature_flags_use_carbon_behaviour/test.toml`, `tests/find_cache/test.toml`, `tests/limitera/test.toml`, `tests/limitermax/test.toml`, `tests/limiterw/test.toml`, `tests/limiterwn/test.toml`, `tests/one_table/test.toml`, `tests/tags_min_in_query/test.toml`, `tests/tls/test.toml`, `tests/wildcard_min_distance/test.toml`.
- **Inspected Symbols**: `SDType`, `SDNone`, `SDNginx`, `CacheConfig`, `Common`, `FeatureFlags`, `IndexReverseRule`, `Costs`, `IndexReverses`, `IndexAuto`, `IndexDirect`, `IndexReversed`, `IndexReverse`, `MainConfig`, `IsDir`, `expandDir`, `expandFilename`, `main`, `StringSlice`, `StringSlice.Set`, `StringSlice.String`, `StringSlice.Type`, `CarbonClickhouse` (`Start`, `Stop`, `Delete`, `Cleanup`, `Address`, `Container`), `isFindCached`, `requestId`, `compareFindMatch`, `verifyMetricsFind`, `compareTags`, `verifyTags`, `compareRender`, `parseFilteringFunctions`, `verifyRender`, `debug`, `Clickhouse` (`CheckConfig`, `Key`, `Start`, `Stop`, `Delete`, `URL`, `TLSURL`, `Container`, `Exec`, `Query`, `Alive`, `CopyLog`, `CopyErrLog`), `imageDelete`, `containerExist`, `containerRemove`, `containerExec`, `Point`, `InputMetric`, `Metric`, `RenderCheck`, `MetricsFindCheck`, `TagsCheck`, `TestSchema`, `TestSchema.HasTLSSettings`, `getFreeTCPPort`, `sendPlain`, `verifyGraphiteClickhouse`, `testGraphiteClickhouse`, `runTest`, `clickhouseStart`, `clickhouseStop`, `initTest`, `loadConfig`, `GraphiteClickhouse` (`Start`, `Alive`, `Stop`, `Cleanup`, `URL`, `Cmd`, `Grep`), `AtomicDuration` (`Store`, `Load`, `MarshalText`, `UnmarshalText`), `HttpReverseProxy` (`Start`, `Stop`, `URL`, `SetDelay`, `GetDelay`, `SetBreakStatusCode`, `GetBreakStatusCode`, `ServeHTTP`), `cmdExec`, `Value`, `Map` (`New`, `Merge`, `MergeTarget`, `Len`, `Size`, `Series`, `DisplayNames`, `Get`), `Max`, `Min`, `Ceil`, `CeilToMultiplier`, `FloorToMultiplier`, `GCD`, `LCM`.