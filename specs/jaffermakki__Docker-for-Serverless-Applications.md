# jaffermakki/Docker-for-Serverless-Applications — Reimplementation Specification

- **Rank**: 29
- **Repository**: `jaffermakki/Docker-for-Serverless-Applications`
- **URL**: https://github.com/jaffermakki/Docker-for-Serverless-Applications
- **Commit / Snapshot**: `de49dc2d59893ed6df8f85322bf01fb7f5859a6b` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

This repository is the MIT-licensed companion codebase (`LICENSE`, `README.md`) for *Docker for Serverless Applications*. It demonstrates how to construct, package, operate, and integrate containerized Function-as-a-Service (FaaS) platforms using Docker across three ecosystems: Apache OpenWhisk, OpenFaaS, and Fn Project.

**In-Scope Capabilities:**
- **OpenWhisk Core Platform Foundations**: Scala runtime utilities for hierarchical environment and file configuration, atomic counters, bounded FIFO rings, structured logging, Kamon telemetry markers, transaction tracing, non-overlapping Akka actor scheduling, synchronous OS process execution, JSON wire messages, and Apache Kafka messaging connectors.
- **OpenFaaS Gateway and Watchdog Contracts**: Swagger 2.0 REST gateway specification for deploying, updating, listing, deleting, auto-scaling, and invoking functions synchronously or asynchronously, alongside minimal Watchdog-wrapped containers in C and shell.
- **Fn Project Java Functions**: Maven and Gradle Java 9 function builds targeting the Fn Java Function Development Kit (FDK).
- **Polyglot Actions and Production Patterns**: Go OpenWhisk Docker actions, headless Chrome automation wrapping a legacy web UI via `STDIN` JSON, Docker Swarm cluster images, authorization plugin build artifacts, and experimental `runf` and LinuxKit notes.

**Explicit Non-Goals:**
- Providing a single unified runtime binary across all chapters; each chapter hosts independent stacks and polyglot samples.
- Reimplementing third-party FaaS gateways, Prometheus, AlertManager, or Kafka brokers beyond the gateway API contracts, client configurations, and core Scala modules defined in the repository.

## 2. Tech Stack, Runtime, and Dependencies

The codebase spans 17 detected languages dominated by Scala (556 files), Java (172 files), Go (162 files), Bash (152 files), JavaScript (135 files), and Dockerfiles (124 files).

| Layer | Runtime or Tooling | Primary Dependencies and Versions | Grounded Source |
| :--- | :--- | :--- | :--- |
| OpenWhisk Core | Scala on JVM, Gradle | Akka (`ActorSystem`, `LoggingAdapter`), Spray JSON, Kamon, Apache Kafka client (`AdminClient`, `KafkaConsumer`, `KafkaProducer`), Apache Commons Collections (`CircularFifoBuffer`) | `ch_openwhisk/openwhisk.1/build.gradle`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Logging.scala` |
| Fn Project (Maven) | Java 9 (`maven-compiler-plugin` `3.3`), Maven 4.0.0 | `com.fnproject.fn:api` (`1.0.56` and `1.0.59`), `com.fnproject.fn:testing` (`1.0.56` and `1.0.59`), `junit:junit:4.12` | `fn_test/pom.xml`, `ch_fnproj/hello/pom.xml` |
| Fn Project (Gradle) | Java 9, Groovy, Gradle (`io.franzbecker.gradle-lombok` `1.11`) | `com.fnproject.fn:api:1.0.56`, `com.squareup.okhttp3:okhttp:3.9.1`, `jackson-databind:2.9.4`, `jackson-annotations:2.9.4`, `lombok-maven:1.16.20.0`, `groovy-all:2.4.12`, `spock-core:1.0-groovy-2.4`, `junit:junit:4.12` | `hello_fn/build.gradle`, `hello_fn/Dockerfile` |
| OpenFaaS Platform | Go (Gateway and Watchdog), Docker Swarm, Prometheus, AlertManager, C | Swagger 2.0 API (`0.6.1`, `0.6.5`), `stdio.h` C standard library, Docker Compose stacks | `ch_openfaas/faas/README.md`, `ch_openfaas/faas/api-docs/swagger.yml`, `ch_openfaas/c-program/main.c` |
| OpenWhisk Go Action | Go stdlib, Docker | `encoding/json`, `fmt`, `os` | `ch_openwhisk/docker_go/main.go`, `ch_openwhisk/docker_go/Dockerfile` |
| Legacy UI Wrapper | Node.js, Headless Chrome CDP | `chromeless`, `get-stdin` | `ch_putting/chromeless/app.js` |
| Cluster and Ops | Docker Engine, Docker Swarm, Make, Ubuntu | `nginx`, `curl`, `alpine` OpenFaaS base image, `fn-java-fdk` (`jdk9-1.0.56`) | `ch_docker_cluster/nginx-image/Dockerfile`, `ch_future/runf/Dockerfile`, `ch_openfaas/base/Dockerfile` |

Maven and Gradle Fn builds resolve FDK artifacts from the Bintray repository at `https://dl.bintray.com/fnproject/fnproject` (releases enabled, snapshots disabled), alongside Maven Central and JCenter in `hello_fn/build.gradle`.

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a chapter-oriented monorepo structure separating cluster infrastructure, three FaaS platforms, operational security, real-world integration recipes, and experimental runtimes.

| Domain | Key Files (`referenced_paths`) | Responsibility |
| :--- | :--- | :--- |
| Root and Templates | `README.md`, `LICENSE`, `faas-templates/README.md` | Book guide, MIT license, and FaaS template documentation |
| Docker Cluster | `ch_docker_cluster/ch2.dab`, `ch_docker_cluster/tweet-stack.cr`, `ch_docker_cluster/nginx-image/Dockerfile` | Distributed Application Bundle, stack configuration, and custom Nginx container image |
| OpenFaaS Stack | `ch_openfaas/faas/README.md`, `ch_openfaas/faas/Makefile`, `ch_openfaas/faas/docker-compose.yml`, `ch_openfaas/faas/docker-compose.extended.yml`, `ch_openfaas/faas/docker-compose.armhf.yml`, `ch_openfaas/faas/api-docs/swagger.yml` | OpenFaaS Gateway deployment topologies (standard, extended, ARMhf) and OpenAPI 2.0 specification (v0.6.1) |
| OpenFaaS Functions | `ch_openfaas/base/Dockerfile`, `ch_openfaas/c-program/Dockerfile`, `ch_openfaas/c-program/main.c`, `ch_openfaas/hello.cbl` | Watchdog-wrapped hostname reader, compiled C function, and COBOL sample |
| OpenWhisk Core Scala | `ch_openwhisk/openwhisk.1/build.gradle`, `ch_openwhisk/openwhisk.1/settings.gradle`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Config.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Counter.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/DateUtil.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Logging.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/RingBuffer.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Scheduler.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/SimpleExec.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TimingUtil.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TransactionId.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/connector/Message.scala` | Core configuration, atomic counters, date and timing utilities, Kamon structured logging, transaction correlation, FIFO ring buffer, Akka periodic scheduler, subprocess execution, and activation messaging models |
| OpenWhisk Kafka Layer | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaMessagingProvider.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaConsumerConnector.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaProducerConnector.scala` | Kafka topic provisioning via `AdminClient`, async message producer, and auto-committing consumer wrapper |
| OpenWhisk Actions and Tooling | `ch_openwhisk/wsk`, `ch_openwhisk/OpenWhisk_CLI-latest-linux-amd64.tgz`, `ch_openwhisk/build_openwhisk/Dockerfile`, `ch_openwhisk/openwhisk_stack/docker-compose.yml`, `ch_openwhisk/docker_go/main.go`, `ch_openwhisk/docker_go/Dockerfile`, `ch_openwhisk/docker_c/Dockerfile`, `ch_openwhisk/dockerSkeleton.1/Dockerfile`, `ch_openwhisk/dockerSkeleton.old/Dockerfile`, `ch_openwhisk/incubator-openwhisk-apigateway/Dockerfile`, `ch_openwhisk/incubator-openwhisk-apigateway/Makefile`, `ch_openwhisk/client/build.gradle`, `ch_openwhisk/client/pom.xml`, `ch_openwhisk/openwhisk/build.gradle`, `ch_openwhisk/surawhisk/build.gradle`, `ch_openwhisk/witt/Dockerfile` | OpenWhisk CLI binaries, Compose stack, Go and C Docker actions, skeleton images, API Gateway, and Java and Scala subprojects |
| Fn Project Samples | `fn_test/pom.xml`, `fn_test/func.yaml`, `fn_test/run.sh`, `hello_fn/Dockerfile`, `hello_fn/build.gradle`, `hello_fn/settings.gradle`, `hello_fn/buildAndPush.sh`, `hello_fn/gradlew`, `hello_fn/gradlew.bat`, `ch_fnproj/hello/pom.xml` | Java 9 Fn FDK function definitions, build wrappers, container packaging, and execution scripts |
| Production Operations | `ch_operating/authz/Dockerfile`, `ch_operating/authz/Makefile`, `ch_operating/authz/README.md`, `ch_operating/faas-swarm/README.md` | Docker authorization plugin container build and OpenFaaS Swarm operations documentation |
| Practical Integrations | `ch_putting/chromeless/app.js`, `ch_putting/hivectl/faas/api-docs/swagger.yml`, `ch_putting/Networking.md`, `ch_putting/REST-based Bank.md`, `ch_putting/Streaming Agent.md`, `ch_putting/Wrap Legacy with Function.md`, `ch_putting/webhook.md`, `ch_putting/draft content.md` | Headless Chrome legacy ERP wrapper, OpenFaaS v0.6.5 API spec, and architectural guides |
| Future and Scratch | `ch_future/Future of server less.md`, `ch_future/LinuxKit.md`, `ch_future/runf/Dockerfile`, `unused/.gitignore`, `unused/hello.yml`, `unused/test.groovy` | LinuxKit and `runf` prototype files plus unreferenced Groovy and YAML scratch files |

## 4. Entry Points and Execution Flow

### Primary Executable Entry Points

| Entry Point | Symbol or Command | Invocation Mechanism | Output Contract |
| :--- | :--- | :--- | :--- |
| `ch_openfaas/c-program/main.c` | `main` | Forked by OpenFaaS Function Watchdog | Prints `hello function\n` to `STDOUT`, exits `0` |
| `ch_openfaas/base/Dockerfile` | `fprocess` (`cat` on container hostname file) | Forked by OpenFaaS Function Watchdog on HTTP POST | Returns container hostname on `STDOUT` |
| `ch_openwhisk/docker_go/main.go` | `main` | OpenWhisk Docker action binary invoked with `os.Args[1]` JSON string | Writes compact JSON object (`message`, `keys`, `values`, or `error`) to `STDOUT`, exits `0` |
| `ch_putting/chromeless/app.js` | `run` | Node.js process consuming JSON via `getStdin()` | Drives Chrome CDP at `chrome:9222`, logs screenshot path or URL to `STDOUT` |
| `hello_fn/Dockerfile` | `com.example.fn.HelloFunction::handleRequest` | Fn Java FDK container `CMD` | Handled by `fn-java-fdk` (`jdk9-1.0.56`) runtime harness |
| `ch_docker_cluster/nginx-image/Dockerfile` | `nginx -g "daemon off;"` | Container `ENTRYPOINT` | Serves HTTP traffic on port `80` in foreground |
| `ch_openwhisk/wsk` | OpenWhisk CLI binary | Interactive or scripted shell execution | Issues OpenWhisk REST API requests |

### End-to-End Execution Flows

1. **OpenFaaS Function Dispatch and Auto-Scaling (`ch_openfaas/faas/README.md`, `ch_openfaas/faas/api-docs/swagger.yml`)**:
   - External clients or FaaS CLI issue HTTP POST requests to the API Gateway (synchronous or asynchronous endpoints).
   - For synchronous calls, the Gateway routes the HTTP body to the target container's Function Watchdog, which forks the binary declared in `fprocess`, streams the request payload to `STDIN`, collects `STDOUT`, and returns the HTTP response.
   - Prometheus scrapes Gateway invocation counters; when firing thresholds trip, AlertManager posts an alert payload to the Gateway alert sink, which scales Docker Swarm or Kubernetes service replicas.
2. **OpenWhisk Messaging and Activation Pipeline (`ch_openwhisk/openwhisk.1/...`)**:
   - Services bootstrap configuration through `WhiskConfig`, allocate a `TransactionId` via `transid()`, and provision Kafka topics through `KafkaMessagingProvider.ensureTopic`.
   - Controllers serialize `ActivationMessage` records and enqueue them asynchronously via `KafkaProducerConnector.send`.
   - Invokers poll batches via `KafkaConsumerConnector.peek`, instrument Docker and `runc` invocations with `LogMarkerToken` (`INVOKER_DOCKER_CMD`, `INVOKER_RUNC_CMD`) and `TransactionId.started`, execute action containers (such as `ch_openwhisk/docker_go/main.go`), and emit `CompletionMessage` records.
3. **Headless Browser Legacy Wrapper (`ch_putting/chromeless/app.js`)**:
   - `getStdin()` buffers `STDIN` until EOF, parses `{ accountId, amount }`, and invokes `run(accountId, amount)`.
   - `Chromeless` attaches to an already-running Chrome instance over CDP (`chrome:9222`), logs into the legacy `hivemind` web app, navigates to the financial account transaction page, submits an adjustment modal, captures a screenshot, prints its location, and closes the session with `chromeless.end()`.

## 5. Core Data Models, Schemas, and State

### OpenWhisk Scala Core Models

```scala
// Transaction tracing and telemetry markers
case class TransactionMetadata(val id: Long, val start: Instant)
case class TransactionId private (meta: TransactionMetadata) extends AnyVal
case class StartMarker(val start: Instant, startMarker: LogMarkerToken)
case class LogMarkerToken(component: String, action: String, state: String)
case class LogMarker(token: LogMarkerToken,
                     deltaToTransactionStart: Long,
                     deltaToMarkerStart: Option[Long] = None)

// Kafka connector message hierarchy (package whisk.core.connector)
trait Message { def serialize: String }
case class ActivationMessage(
  override val transid: TransactionId, action: FullyQualifiedEntityName,
  revision: DocRevision, user: Identity, activationId: ActivationId,
  activationNamespace: EntityPath, ...) extends Message
case class CompletionMessage(
  override val transid: TransactionId,
  response: Either[ActivationId, WhiskActivation],
  invoker: InstanceId) extends Message
case class PingMessage(instance: InstanceId) extends Message
```

| Model or Component | Source File | Key Fields and State | Invariants |
| :--- | :--- | :--- | :--- |
| `Config` and `WhiskConfig` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Config.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala` | `requiredProperties: Map[String, String]`, `optionalProperties: Set[String]`, `propertiesFile: File`, `env: Map[String, String]`, computed `settings` map | Every key in `requiredProperties` must resolve to non-null for `validateProperties` to return `true`; optional properties inherit defaults from `requiredProperties` before env overlay |
| `Counter` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Counter.scala` | Private `AtomicLong` (`cnt`) | Lock-free linearizable `cur`, `next`, `prev`, and `set` updates |
| `RingBuffer[T]` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/RingBuffer.scala` | `size: Int`, backing `CircularFifoBuffer` (`inner`) | Bounded FIFO capacity of `size`; `add(el)` evicts oldest item once full |
| `LogMarkerToken` and `LogMarker` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Logging.scala` | `component`, `action`, `state`; `deltaToTransactionStart: Long`, `deltaToMarkerStart: Option[Long]` | `component`, `action`, and `state` must never contain `_` so `LogMarkerToken.parse` can split strictly on `_` |
| `TransactionId` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TransactionId.scala` | `TransactionMetadata(id: Long, start: Instant)` | Value class (`AnyVal`) avoiding heap allocation on hot paths; UTC clock basis (`Clock.systemUTC`); JSON round-trip via `write` and `read` |
| `ActivationMessage` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/connector/Message.scala` | `transid`, `action`, `revision`, `user`, `activationId`, `activationNamespace`, optional `cause` | `meta` merges `cause` JSON fields with `activationId` fields when `cause` exists; `causedBySequence` signals sequence provenance |
| `CompletionMessage` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/connector/Message.scala` | `transid`, `response: Either[ActivationId, WhiskActivation]`, `invoker: InstanceId` | Carries either full activation payload or reference `ActivationId` for large results |

### OpenFaaS Gateway and Action Schemas

Defined in `ch_openfaas/faas/api-docs/swagger.yml` (v0.6.1) and `ch_putting/hivectl/faas/api-docs/swagger.yml` (v0.6.5):

```yaml
CreateFunctionRequest:
  service: string         # Deployed function name
  network: string         # Docker Swarm network (typically func_functions)
  image: string           # Registry Docker image reference
  envProcess: string      # Watchdog target command (fprocess)
  envVars: [string]       # Environment variable overrides
  registryAuth: string    # Base64-encoded private registry basic auth

DeleteFunctionRequest:
  functionName: string    # Name of deployed function to remove

DeployedFunctionSummary:  # Array element returned by GET functions
  name: string
  image: string           # Image reference with digest
  invocationCount: integer
  replicas: integer
```

- **AlertManager Webhook Payload**: JSON object containing `receiver`, `status` (such as `"firing"`), `alerts` array (each with `status`, `labels` map containing `alertname`, `code`, `function_name`, `instance`, `job`, `monitor`, `service`, `severity`, `value`, `annotations`, `startsAt`, `endsAt`, `generatorURL`), `groupLabels`, `commonLabels`, `commonAnnotations`, `externalURL`, `version` (`"3"`), and `groupKey`.
- **Go Docker Action Payload (`ch_openwhisk/docker_go/main.go`)**: Input is a flat JSON object (`map[string]string`); output is `{"message":"Hello from Go","keys":[...],"values":[...]}` or `{"error":"<message>"}`.
- **Chromeless Input Payload (`ch_putting/chromeless/app.js`)**: JSON object `{"accountId":"<id>","amount":"<value>"}` provided on `STDIN`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### OpenFaaS Gateway REST API

Specified in `ch_openfaas/faas/api-docs/swagger.yml` (v0.6.1) and `ch_putting/hivectl/faas/api-docs/swagger.yml` (v0.6.5) over HTTP (example gateway host `http://gateway:8080`). All management endpoints consume and produce JSON media types.

| Method and Example URL | Request Contract | Responses | Notes |
| :--- | :--- | :--- | :--- |
| `GET http://gateway:8080/system/functions` | Empty body | `200`: JSON array of `DeployedFunctionSummary` | Reports deployed functions, invocation counts, replicas, and image digests |
| `POST http://gateway:8080/system/functions` | `CreateFunctionRequest` JSON (required) | `200`: Deployed | Creates a new containerized function service |
| `PUT http://gateway:8080/system/functions` | `CreateFunctionRequest` JSON (required) | `200`: Updated | Updates image, network, `envProcess`, or `envVars` of an existing function |
| `DELETE http://gateway:8080/system/functions` | `DeleteFunctionRequest` JSON (required) | `200`: Removed; `404`: Function not found | Deletes deployed function from gateway and orchestrator |
| `POST http://gateway:8080/system/alert` | AlertManager v3 JSON payload | `200`: Alert handled; `500`: Swarm failure or invalid JSON | Internal auto-scaling webhook sink triggered by Prometheus AlertManager |
| `POST http://gateway:8080/function/{functionName}` | Required path param `functionName`; optional binary body (explicit in v0.6.5) | `200`: Function output; `404`: Not found; `500`: Connection error | Synchronous invocation forwarded to container Watchdog |
| `POST http://gateway:8080/async-function/{functionName}` | Required path param `functionName`; optional binary body (explicit in v0.6.5) | `202`: Accepted and queued; `404`: Not found; `500`: Server or queue error | Asynchronous queued invocation |

### Container, Messaging, and CLI Protocols

| Interface | Transport and Wire Format | Contract Details | Grounded Source |
| :--- | :--- | :--- | :--- |
| OpenFaaS Function Watchdog | Process `STDIN` and `STDOUT` | Watchdog listens on HTTP, spawns `fprocess`, pipes request body to `STDIN`, returns `STDOUT` as HTTP response | `ch_openfaas/faas/README.md`, `ch_openfaas/base/Dockerfile`, `ch_openfaas/c-program/main.c` |
| OpenWhisk Go Action | CLI `argv[1]` and `STDOUT` JSON | Accepts JSON map as `os.Args[1]`; emits compact JSON on `STDOUT`; always exits `0` even on JSON errors | `ch_openwhisk/docker_go/main.go` |
| OpenWhisk Kafka Topics | Kafka `ProducerRecord[String, String]` | Producer writes records with constant key `"messages"` and JSON value `msg.serialize`; consumer uses `ByteArrayDeserializer` for keys and values | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaProducerConnector.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaConsumerConnector.scala` |
| Chrome DevTools Protocol (CDP) | TCP HTTP and WebSocket (`chrome:9222`) | `Chromeless` connects with `launchChrome: false`, `secure: false`, `closeTab: true` to automate `http://hivemind` | `ch_putting/chromeless/app.js` |
| Fn Java FDK | Container `CMD` method reference | Invokes `com.example.fn.HelloFunction::handleRequest` inside `fn-java-fdk` (`jdk9-1.0.56`) runtime | `hello_fn/Dockerfile`, `fn_test/func.yaml` |
| Build and CLI Tools | Shell commands | `ch_openwhisk/wsk` (CLI), `hello_fn/gradlew` and `hello_fn/gradlew.bat` (Gradle wrapper), `fn_test/run.sh`, `hello_fn/buildAndPush.sh`, `ch_openfaas/faas/Makefile`, `ch_operating/authz/Makefile`, `ch_openwhisk/incubator-openwhisk-apigateway/Makefile` | Listed paths in `referenced_paths` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Hierarchical Configuration Loading (`Config` and `WhiskConfig`)

Implemented in `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Config.scala` and `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala`:

1. Initialize mutable `required` map from `requiredProperties`.
2. In `WhiskConfig.getProperties()`, if `propertiesFile` is non-null and exists, `readPropertiesFromFile` scans non-empty lines, splits each on `=`, and trims the property key.
3. `readPropertiesFromEnvironment` iterates keys `p`, transforms each to `p.replace('.', '_').toUpperCase` (matching `asEnvVar`), checks `env`, and replaces `p` with `envv.get.trim` while emitting an `info` log.
4. Build `optional` map by seeding every key `k` in `optionalProperties` with `required.getOrElse(k, null)` so default values defined in `requiredProperties` are preserved; then apply `readPropertiesFromEnvironment` to `optional`.
5. Merge `required ++ optional` into `settings`.
6. Lookup `Config.apply(key, overrideKey)` attempts `settings(overrideKey)`, falls back to `settings(key)`, and finally returns `""`. Typed accessors `getAsInt`, `getAsDouble`, and `getAsBoolean` wrap parsing in `Try` and fall back to the caller-supplied default.
7. `validateProperties` verifies every key in `requiredProperties` maps to a non-null value, logging an `error` for each unset key.

### 2. Non-Overlapping Async Actor Scheduler (`Scheduler` and `Worker`)

Implemented in `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Scheduler.scala`:

```scala
// Worker.receive scheduling semantics (alwaysWait = false -> WaitAtMost, true -> WaitAtLeast)
case WorkOnceNow => Try(closure())
case ScheduledWork =>
  val deadline = interval.fromNow
  Try(closure()) match {
    case Success(resultFuture) =>
      resultFuture.onComplete { _ =>
        val timeToWait = if (alwaysWait) interval
                         else deadline.timeLeft.max(Duration.Zero)
        lastSchedule = Option(context).map(
          _.system.scheduler.scheduleOnce(timeToWait, self, ScheduledWork))
      }
    case Failure(e) =>
      logging.error(name, s"halted because ${e.getMessage}")
  }
```

- Both `scheduleWaitAtMost` (`alwaysWait = false`) and `scheduleWaitAtLeast` (`alwaysWait = true`) assert `require(interval > Duration.Zero)` and spawn a `Worker` actor.
- `Worker.preStart` honors `initialDelay` when non-zero; `Worker.postStop` cancels any active `lastSchedule` `Cancellable`.
- Wrapping `context` in `Option(context)` prevents `NullPointerException` when a `PoisonPill` stops the actor while `resultFuture` is in flight.
- A failed `Future` still triggers rescheduling on completion, whereas a synchronous exception inside `closure()` logs an error and permanently halts scheduling.

### 3. Structured Logging, Log Markers, and Transaction Timing

Implemented in `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Logging.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TransactionId.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/DateUtil.scala`, and `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TimingUtil.scala`:

- **Class Name Normalization**: `getCleanSimpleClassName` strips any trailing `$` from Scala companion object simple names; `from` strings bypass reflection.
- **Emitters**: `AkkaLogging.emit` guards formatting with `loggingAdapter.isEnabled(loglevel)` and formats `[$id] [$name] $message`. `PrintStreamLogging.emit` formats UTC timestamps (`Clock.systemUTC`), maps Akka levels to `DEBUG`, `INFO`, `WARN`, or `ERROR`, and collapses embedded newlines by trimming and joining lines with single spaces.
- **Marker Lifecycle**:
  - `TransactionId.started` captures `StartMarker(now, token)` and logs the start marker.
  - `TransactionId.finished` constructs `LogMarkerToken(component, action, LoggingMarkers.finish)`, computes `deltaToStart` and `deltaToMarker(startMarker, endTime)`, and when `TransactionId.metricsLog` is enabled emits `[<keyword>:<token>:<deltaToStart>:<deltaToEnd>]`.
  - `TransactionId.failed` performs the same transition with `LoggingMarkers.error` and default `WarningLevel`.
  - `LogMarker.parse` extracts fields via unanchored regex `\[<keyword>:([^\s:]+):(\d+)(?::(\d+))?\]` and delegates token parsing to `LogMarkerToken.parse` (split on `_`).
  - `emitCounterMetric` and `emitHistogramMetric` publish `LogMarkerToken` telemetry to Kamon; factory tokens include `CONTROLLER_STARTUP`, `INVOKER_STARTUP`, `INVOKER_DOCKER_CMD`, and `INVOKER_RUNC_CMD`.
- **Thread-Safe Time Utilities**: `DateUtil.getTimeString` and `DateUtil.parseToMilli` synchronize on `timeFormat` (`SimpleDateFormat`) to prevent concurrent state corruption; `TimingUtil.time(blk)` returns `(elapsedMillis, result)`.

### 4. Kafka Topic Administration and Async Transport

Implemented across `KafkaMessagingProvider.scala`, `KafkaProducerConnector.scala`, and `KafkaConsumerConnector.scala` in `ch_openwhisk/openwhisk.1`:

- **Topic Provisioning (`ensureTopic`)**: Instantiates `AdminClient` targeting `config.kafkaHost`, extracts `numPartitions` (default `1`) and `replicationFactor` (default `1`), strips those two keys from `topicConfig`, and creates `NewTopic` with remaining broker topic overrides.
- **Async Send (`KafkaProducerConnector.send`)**: Serializes `Message` into `ProducerRecord[String, String](topic, "messages", msg.serialize)`, allocates a `Promise[RecordMetadata]`, registers a Kafka `Callback` completing the promise on broker ack or exception, tracks sends via `sentCount()`, and returns `produced.future`.
- **Polling Consumer (`KafkaConsumerConnector`)**: Configures `GROUP_ID_CONFIG`, `BOOTSTRAP_SERVERS_CONFIG`, `SESSION_TIMEOUT_MS_CONFIG`, `HEARTBEAT_INTERVAL_MS_CONFIG` (computed as one-third of `sessionTimeout.toMillis`), `ENABLE_AUTO_COMMIT_CONFIG = "true"`, `AUTO_COMMIT_INTERVAL_MS_CONFIG`, and `MAX_POLL_RECORDS_CONFIG = maxPeek`. Exposes `peek(duration = 500.milliseconds)`, `commit()`, and `close()`.

### 5. Subprocess Capture and Action Control Flows

- **`SimpleExec.syncRunCmd`**: Runs `cmd: Seq[String]` synchronously via Scala `stringSeqToProcess`, appends `STDOUT` and `STDERR` lines with trailing newlines through `ProcessLogger`, logs start and finish via implicit `Logging`, and returns `(stdout, stderr, exitCode)`.
- **Go Docker Action (`ch_openwhisk/docker_go/main.go`)**: Unmarshals `os.Args[1]` into `map[string]string`; extracts parallel `keys` and `values` slices; marshals `{"message":"Hello from Go","keys":keys,"values":values}` to `STDOUT`. Any JSON error emits `{"error":...}` and exits `0`.
- **Legacy ERP Browser Automation (`ch_putting/chromeless/app.js`)**:

```javascript
// Deterministic UI automation sequence against http://hivemind via chrome:9222
await chromeless
  .goto('http://hivemind/Login/logout')
  .click('#TestLoginLink_button').wait('.btn-danger')
  .goto('http://hivemind/vapps/hmadmin/Accounting/FinancialAccount/FinancialAccountTrans?finAccountId=' + accountId)
  .wait('#AdjustDialog-button').click('#AdjustDialog-button')
  .type(amount, '#AdjustFinancialAccount_amount')
  .mousedown('#select2-AdjustFinancialAccount_reasonEnumId-container')
  .mouseup('#select2-AdjustFinancialAccount_reasonEnumId-container')
  .press(40, 5).press(13) // ArrowDown x5, Enter
  .click('#AdjustFinancialAccount_submitButton').screenshot();
```

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Parameter or Env Variable | Default or Format | Scope and Consumer | Source |
| :--- | :--- | :--- | :--- |
| Dot-key mapped env vars (`KEY_SUBKEY`) | Trimmed string; dot replaced by `_`, uppercased | `Config` and `WhiskConfig` overrides (`readPropertiesFromEnvironment`, `asEnvVar`) | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Config.scala`, `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala` |
| `propertiesFile` | `null` (optional `whiskPropertiesFile`) | File-based `key=value` config layer in `WhiskConfig` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala` |
| `sessionTimeout`, `maxPeek`, `readeos` | `30.seconds`, `Int.MaxValue`, `true` | Kafka consumer liveness, heartbeat (`sessionTimeout` divided by 3), batch size | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaConsumerConnector.scala` |
| `numPartitions`, `replicationFactor` | `"1"`, `"1"` | Kafka topic creation defaults in `ensureTopic` | `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaMessagingProvider.scala` |
| `fprocess` | Command string (e.g., `cat` on container hostname file) | Target process executed by OpenFaaS Function Watchdog | `ch_openfaas/base/Dockerfile`, `ch_openfaas/faas/README.md` |
| `fn_test/func.yaml` | Fn Project function descriptor | Fn CLI build, runtime, and route configuration | `fn_test/func.yaml` |
| `cdp` (`host`, `port`, `secure`, `closeTab`) | `chrome`, `9222`, `false`, `true` | Hardcoded external Chrome container endpoint | `ch_putting/chromeless/app.js` |

### Error Taxonomy and Edge Cases

- **Configuration Validation Failures**: `Config.validateProperties` returns `false` and logs each missing required key rather than throwing directly; typed readers (`getAsInt`, `getAsDouble`, `getAsBoolean`) swallow `NumberFormatException` and `IllegalArgumentException` via `Try`, returning defaults.
- **Scheduler Preconditions and Halts**: Non-positive `interval` fails `require(interval > Duration.Zero)`. Synchronous exceptions thrown before returning a `Future` terminate the periodic loop permanently; asynchronous `Future` failures still schedule the next tick.
- **Message Deserialization Errors**: `ActivationMessage.parse`, `CompletionMessage.parse`, and `PingMessage.parse` return `Try[...]` wrapping Spray JSON parse and schema errors without throwing.
- **Action Failure Semantics**:
  - `ch_openwhisk/docker_go/main.go` catches JSON unmarshal and marshal failures, emits `{"error":...}` to `STDOUT`, and exits `0` so the OpenWhisk runner treats the JSON object as a structured action response; missing `os.Args[1]` panics with an index-out-of-range error.
  - `ch_putting/chromeless/app.js` logs `e.stack` and exits with status `1` when any Chromeless step rejects; invalid `STDIN` JSON logs `e.stack` in the outer promise handler without calling `process.exit(1)`.
- **OpenFaaS Gateway Status Codes**: Returns `404` when invoking or deleting unknown functions and `500` on Swarm API errors, queue errors, function connectivity failures, or malformed AlertManager JSON.

### Packaging and Deployment Topologies

- **OpenFaaS Stacks**: Deployed on Docker Swarm via `ch_openfaas/faas/docker-compose.yml` (standard), `ch_openfaas/faas/docker-compose.extended.yml` (extended sample services), and `ch_openfaas/faas/docker-compose.armhf.yml` (ARMhf targets), typically attaching functions to the `func_functions` overlay network.
- **OpenWhisk Stack**: Multi-container composition in `ch_openwhisk/openwhisk_stack/docker-compose.yml` plus custom builder and gateway images (`ch_openwhisk/build_openwhisk/Dockerfile`, `ch_openwhisk/incubator-openwhisk-apigateway/Dockerfile`).
- **Standalone Container Images**: Multi-platform Dockerfiles for Fn Java (`hello_fn/Dockerfile`), Nginx (`ch_docker_cluster/nginx-image/Dockerfile`), OpenFaaS C and base images (`ch_openfaas/c-program/Dockerfile`, `ch_openfaas/base/Dockerfile`), OpenWhisk Go, C, and skeleton actions (`ch_openwhisk/docker_go/Dockerfile`, `ch_openwhisk/docker_c/Dockerfile`, `ch_openwhisk/dockerSkeleton.1/Dockerfile`), authz plugin (`ch_operating/authz/Dockerfile`), and `runf` (`ch_future/runf/Dockerfile`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# Fn Project Java 9 functions (Maven and Gradle)
mvn -f fn_test/pom.xml test
mvn -f ch_fnproj/hello/pom.xml test
sh fn_test/run.sh
sh hello_fn/gradlew -b hello_fn/build.gradle test installDist
docker build -f hello_fn/Dockerfile .

# OpenWhisk Core Scala, Go action, and Compose stack
gradle -b ch_openwhisk/openwhisk.1/build.gradle build
go run ch_openwhisk/docker_go/main.go '{"hello":"world"}'
docker-compose -f ch_openwhisk/openwhisk_stack/docker-compose.yml up

# OpenFaaS Gateway stack, C function, and Chromeless legacy wrapper
make -f ch_openfaas/faas/Makefile
docker-compose -f ch_openfaas/faas/docker-compose.yml up
gcc ch_openfaas/c-program/main.c -o c_func && ./c_func
echo '{"accountId":"1001","amount":"25.00"}' | node ch_putting/chromeless/app.js
```

### Ordered Reimplementation Steps

1. **Bootstrap OpenWhisk Common Primitives**: Implement `Config`, `WhiskConfig`, `Counter`, `DateUtil`, `TimingUtil`, `RingBuffer`, and `SimpleExec` with exact env-var normalization, `SimpleDateFormat` synchronization, and FIFO ring eviction.
2. **Implement Tracing, Logging, and Scheduling**: Build `LogMarkerToken`, `LogMarker`, `AkkaLogging`, `PrintStreamLogging`, `TransactionId`, `StartMarker`, and `Scheduler` (`Worker`) preserving `alwaysWait` deadline semantics and Kamon metric hooks.
3. **Implement Kafka Messaging Layer**: Implement `ActivationMessage`, `CompletionMessage`, and `PingMessage` with Spray JSON serdes, then wire `KafkaMessagingProvider`, `KafkaProducerConnector`, and `KafkaConsumerConnector` (`AdminClient` topic defaults, `"messages"` key, `sessionTimeout` heartbeat ratio).
4. **Implement OpenFaaS Gateway Contract and Watchdog Functions**: Expose the seven Swagger 2.0 endpoints (sync and async invocation, function CRUD, AlertManager scaling sink) and package Watchdog-compatible binaries (`ch_openfaas/c-program/main.c`, `ch_openfaas/base/Dockerfile`).
5. **Package Polyglot Actions and Fn Java Functions**: Build the Go `os.Args[1]` JSON echo action (`ch_openwhisk/docker_go/main.go`), the `hello_fn` and `fn_test` Java 9 FDK functions, and the `Chromeless` `STDIN`-driven browser wrapper (`ch_putting/chromeless/app.js`).
6. **Assemble Cluster and Deployment Artifacts**: Containerize services via the chapter Dockerfiles, Docker Compose stacks, and Makefiles (`ch_operating/authz/Makefile`, `ch_openwhisk/incubator-openwhisk-apigateway/Makefile`), and verify end-to-end invocation and unit test suites (JUnit, Spock, and Gradle builds).

### Grounded Source Provenance

- **Inspected Root, Docs, and Schemas**: `README.md`, `LICENSE`, `faas-templates/README.md`, `ch_openfaas/faas/README.md`, `ch_openfaas/faas/api-docs/swagger.yml`, `ch_putting/hivectl/faas/api-docs/swagger.yml`, `ch_docker_cluster/ch2.dab`, `ch_docker_cluster/tweet-stack.cr`, `ch_openfaas/hello.cbl`, `ch_openwhisk/OpenWhisk_CLI-latest-linux-amd64.tgz`, `ch_openwhisk/wsk`, `ch_operating/authz/README.md`, `ch_operating/faas-swarm/README.md`, `ch_putting/Networking.md`, `ch_putting/REST-based Bank.md`, `ch_putting/Streaming Agent.md`, `ch_putting/Wrap Legacy with Function.md`, `ch_putting/draft content.md`, `ch_putting/webhook.md`, `ch_future/Future of server less.md`, `ch_future/LinuxKit.md`, `unused/.gitignore`, `unused/hello.yml`, `unused/test.groovy`.
- **Inspected Manifests, Dockerfiles, and Build Files**: `fn_test/pom.xml`, `fn_test/func.yaml`, `fn_test/run.sh`, `ch_fnproj/hello/pom.xml`, `hello_fn/Dockerfile`, `hello_fn/build.gradle`, `hello_fn/settings.gradle`, `hello_fn/buildAndPush.sh`, `hello_fn/gradlew`, `hello_fn/gradlew.bat`, `ch_docker_cluster/nginx-image/Dockerfile`, `ch_future/runf/Dockerfile`, `ch_openfaas/base/Dockerfile`, `ch_openfaas/c-program/Dockerfile`, `ch_openfaas/faas/Makefile`, `ch_openfaas/faas/docker-compose.yml`, `ch_openfaas/faas/docker-compose.extended.yml`, `ch_openfaas/faas/docker-compose.armhf.yml`, `ch_openwhisk/build_openwhisk/Dockerfile`, `ch_openwhisk/openwhisk_stack/docker-compose.yml`, `ch_openwhisk/dockerSkeleton.1/Dockerfile`, `ch_openwhisk/dockerSkeleton.1/README.md`, `ch_openwhisk/dockerSkeleton.old/Dockerfile`, `ch_openwhisk/dockerSkeleton.old/README.md`, `ch_openwhisk/docker_c/Dockerfile`, `ch_openwhisk/docker_c/README.md`, `ch_openwhisk/docker_go/Dockerfile`, `ch_openwhisk/docker_go/README.md`, `ch_openwhisk/incubator-openwhisk-apigateway/Dockerfile`, `ch_openwhisk/incubator-openwhisk-apigateway/Makefile`, `ch_openwhisk/incubator-openwhisk-apigateway/README.md`, `ch_openwhisk/incubator-openwhisk-devtools/README.md`, `ch_openwhisk/client/README.md`, `ch_openwhisk/client/build.gradle`, `ch_openwhisk/client/pom.xml`, `ch_openwhisk/client/settings.gradle`, `ch_openwhisk/openwhisk/README.md`, `ch_openwhisk/openwhisk/build.gradle`, `ch_openwhisk/openwhisk/settings.gradle`, `ch_openwhisk/openwhisk.1/README.md`, `ch_openwhisk/openwhisk.1/build.gradle`, `ch_openwhisk/openwhisk.1/settings.gradle`, `ch_openwhisk/surawhisk/README.md`, `ch_openwhisk/surawhisk/build.gradle`, `ch_openwhisk/surawhisk/settings.gradle`, `ch_openwhisk/witt/Dockerfile`, `ch_operating/authz/Dockerfile`, `ch_operating/authz/Makefile`.
- **Inspected Entry Points and Core Modules**: `ch_openfaas/c-program/main.c` (`main`), `ch_openwhisk/docker_go/main.go` (`main`), `ch_putting/chromeless/app.js` (`run`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Config.scala` (`Config`, `Config.apply`, `Config.getProperty`, `Config.getAsDouble`, `Config.getAsInt`, `Config.getAsBoolean`, `Config.mkString`, `Config.getProperties`, `readPropertiesFromEnvironment`, `validateProperties`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Counter.scala` (`Counter`, `Counter.cur`, `Counter.next`, `Counter.prev`, `Counter.set`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/DateUtil.scala` (`getTimeString`, `parseToMilli`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Logging.scala` (`debug`, `info`, `warn`, `error`, `emit`, `AkkaLogging`, `AkkaLogging.emit`, `PrintStreamLogging`, `PrintStreamLogging.emit`, `LogMarker`, `LogMarker.toString`, `parse`, `getCleanSimpleClassName`, `LogMarkerToken`, `LogMarkerToken.toString`, `LogMarkerToken.asFinish`, `LogMarkerToken.asError`, `emitCounterMetric`, `emitHistogramMetric`, `CONTROLLER_STARTUP`, `INVOKER_STARTUP`, `INVOKER_DOCKER_CMD`, `INVOKER_RUNC_CMD`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/RingBuffer.scala` (`apply`, `RingBuffer`, `RingBuffer.add`, `RingBuffer.toList`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/Scheduler.scala` (`Worker`, `Worker.preStart`, `Worker.postStop`, `Worker.receive`, `scheduleWaitAtMost`, `scheduleWaitAtLeast`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/SimpleExec.scala` (`syncRunCmd`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TimingUtil.scala` (`time`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/common/TransactionId.scala` (`TransactionId`, `TransactionId.id`, `TransactionId.toString`, `TransactionId.mark`, `TransactionId.started`, `TransactionId.finished`, `TransactionId.failed`, `TransactionId.deltaToStart`, `TransactionId.deltaToMarker`, `TransactionId.createMessageWithMarker`, `StartMarker`, `TransactionMetadata`, `write`, `read`, `transid`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaConsumerConnector.scala` (`KafkaConsumerConnector`, `KafkaConsumerConnector.peek`, `KafkaConsumerConnector.commit`, `KafkaConsumerConnector.close`, `KafkaConsumerConnector.getProps`, `KafkaConsumerConnector.getConsumer`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaMessagingProvider.scala` (`getConsumer`, `getProducer`, `ensureTopic`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/connector/kafka/KafkaProducerConnector.scala` (`KafkaProducerConnector`, `KafkaProducerConnector.sentCount`, `KafkaProducerConnector.send`, `KafkaProducerConnector.close`, `KafkaProducerConnector.getProps`, `KafkaProducerConnector.getProducer`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/WhiskConfig.scala` (`WhiskConfig`, `WhiskConfig.getProperties`, `readFromEnv`, `whiskPropertiesFile`, `readPropertiesFromFile`, `asEnvVar`), `ch_openwhisk/openwhisk.1/common/scala/src/main/scala/whisk/core/connector/Message.scala` (`serialize`, `toString`, `ActivationMessage`, `ActivationMessage.meta`, `ActivationMessage.serialize`, `ActivationMessage.toString`, `ActivationMessage.causedBySequence`, `CompletionMessage`, `CompletionMessage.serialize`, `CompletionMessage.toString`, `PingMessage`, `PingMessage.serialize`).