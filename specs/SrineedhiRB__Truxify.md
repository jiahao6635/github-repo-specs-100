# SrineedhiRB/Truxify — Reimplementation Specification

- **Rank**: 10
- **Repository**: `SrineedhiRB/Truxify`
- **URL**: https://github.com/SrineedhiRB/Truxify
- **Commit / Snapshot**: `85959aec58411e72bb0656a06660bfdb3c9cd3c5` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

Truxify is an open-source, self-hostable, broker-free freight logistics platform designed to connect small manufacturers directly with independent truck drivers across India's highway network (`README.md`, `docs/architecture.md`). It replaces multi-tier freight brokerage chains that extract 30 to 40 percent commissions, take over six hours to source vehicles by phone, leave trucks running empty on return legs (deadhead), and delay driver settlement by 30 to 60 days.

Core capabilities encompass dual Customer and Driver Flutter mobile apps, a Fleet Manager web portal, a Node.js Express REST and WebSocket API, GraphQL federation, Kafka CQRS event streaming with a transactional outbox, a FastAPI 10-model machine learning inference engine, Indian-language Voice AI, a RAG-backed Driver Support LLM, Secure Multi-Party Computation (SMPC) analytics, Polygon blockchain escrow and reputation contracts, a Go Raft consensus service, a C++ Haversine route-matrix streaming engine, and n8n workflow automation.

Explicit scope boundaries and non-goals:
- Targets single-truck owners and small manufacturers rather than proprietary enterprise fleet brokerage.
- Eliminates paid mapping API fees by pairing OpenStreetMap with Leaflet over WebSockets for customer tracking and Google Maps deep links for multi-stop driver navigation.
- Keeps internal ML inference and n8n automation off public host interfaces in production (`docker-compose.prod.yml`).

## 2. Tech Stack, Runtime, and Dependencies

The snapshot spans 3,294 files (~13.54 MB of code), dominated by JavaScript (1,157 files), Dart (967 files), Python (269 files), and SQL (221 files), complemented by C++, Go, Rust, C, Kotlin, Solidity, Bash, CMake, CUDA, TypeScript, GraphQL, and Protobuf.

| Subsystem | Runtime & Language | Frameworks, Libraries & Backing Services |
|---|---|---|
| Mobile & Web Clients | Flutter 3.x (Dart), Browser ES Modules (JavaScript) | Flutter localization (`intl` ARB codegen), OSM + Leaflet, Google Maps deep links, DOM portal (`apps/fleet_manager/main.js`) |
| Main API & Federation | Node.js 20.x (JavaScript ESM) | Express REST + WebSockets, GraphQL Federation Gateway (`backend/graphql/index.js`), Firebase Auth, ClamAV (`3310`) |
| Event Streaming | Node.js 20.x (JavaScript ESM) | Apache Kafka producer and consumer, CQRS read models, `dotenv`, `crypto` (`backend/kafka/index.js`) |
| ML, Voice, LLM & SMPC | Python 3.x | FastAPI 0.110, Uvicorn, Pydantic v2, NumPy, `sentry_sdk` (`FastApiIntegration`), Whisper, ElevenLabs, WebRTC |
| Native Core Services | Go (stdlib), C++ (POSIX & WinSock) | Go `net/http`, `encoding/json`, `crypto/subtle`, `sync`; C++ STL, custom HTTP chunked streamer |
| Persistence & Routing | PostgreSQL 15 + PostGIS 3.3, MongoDB 6, Redis 7 | Supabase Row-Level Security (RLS), MongoDB `truxify_telemetry` GPS store, Redis AOF + LRU cache, OSRM |
| Trust, Automation & Ops | Solidity (Polygon), Docker, Kubernetes, Istio | Polygon Escrow and Reputation smart contracts, self-hosted n8n, Snyk, GitHub REST API automation |

## 3. Architecture, Directory Layout, and Module Structure

Truxify follows a six-layer service architecture (`README.md`, `docs/architecture.md`) separating mobile and web presentation, API orchestration, asynchronous event processing, polyglot intelligence and systems services, multi-store persistence, and blockchain plus workflow trust layers.

```mermaid
flowchart TD
    Clients["Customer & Driver Flutter Apps + Fleet Manager Portal"]
    API["Node.js Express API (5000) + GraphQL Federation"]
    Kafka["Kafka CQRS Consumer & Transactional Outbox"]
    PyAI["FastAPI Services: ML (8000), Voice (8002), SMPC (8004), LLM (8005)"]
    Native["Go Raft Consensus (8089) + C++ Route Matrix"]
    Data["PostgreSQL PostGIS + MongoDB (27017) + Redis (6379) + OSRM"]
    Trust["Polygon Escrow & Reputation + n8n (5678) + ClamAV (3310)"]

    Clients --> API
    API --> Data
    API --> Kafka
    API --> PyAI
    API --> Native
    API --> Trust
    Kafka --> Data
    PyAI --> Data
```

| Path | Layer & Role |
|---|---|
| `apps/fleet_manager/main.js` | Fleet Manager browser UI entry handling driver invitation modal and `escapeHtml` DOM sanitization |
| `backend/graphql/index.js` | Federated GraphQL gateway bootstrapping order, driver, and trip subgraphs via `startGraphQL` |
| `backend/kafka/index.js` | Kafka CQRS consumer (`order.created`, `order.updated`, `driver.assigned`, `payment.confirmed`), outbox relay, and `derivePartitionKey` |
| `backend/ml/main.py` | FastAPI ML engine exposing 10 freight models, training and rollback routes, predictive maintenance, and KYC verification |
| `backend/voice/main.py` | FastAPI Indian-language Voice AI service (transcription, language and dialect detection, synthesis) on port `8002` |
| `backend/smpc/main.py` | FastAPI Secure Multi-Party Computation analytics service on port `8004` |
| `backend/llm/main.py` | FastAPI Driver Support LLM and RAG query service on port `8005` |
| `services/consensus-raft-go/main.go` | Standalone Go Raft consensus node (`RaftNode`, `persister`) for replicated order commits on port `8089` |
| `services/route-matrix-cpp/main.cpp` | C++ TCP HTTP server computing Haversine distance matrices with chunked response streaming |
| `docs/migration_add_delivery_otp.sql` | Isolated `delivery_otps` table, RLS policies, and removal of legacy OTP columns from `orders` |
| `docs/migration_add_escrow.sql` | Polygon escrow identifiers, transaction hashes, timestamps, and refund reconciliation columns on `orders` |
| `docs/migration_add_milestone_statuses.sql` | Ten-state `orders_status_check` lifecycle constraint on `orders` |
| `docs/migration_add_processed_batches.sql` | Idempotent batch ingestion table `processed_batches` with RLS |
| `docs/migration_add_earnings_daily_unique.sql` | Duplicate aggregation and unique `(driver_id, day_date)` constraint on `earnings_daily` |
| `docs/migration_add_cancellation_reason.sql`, `docs/migration_add_estimated_price.sql`, `docs/migration_add_polygon_wallet.sql` | Additive columns for `orders.cancellation_reason`, nullable `orders.estimated_price`, and `driver_details.polygon_wallet_address` |
| `scripts/check-definer-search-path.py`, `scripts/gen_l10n.py`, `scripts/reconcileEscrowAmounts.js`, `scripts/retrain_eta_model.py`, `scripts/request_reviews_local.js` | Build, security audit, ARB Dart localization codegen, escrow reconciliation, ETA retraining, and PR review scripts |
| `.github/scripts/check-istio-canary-service.js`, `.github/scripts/check-istio-manifests.js`, `.github/scripts/check-istio-principals.js`, `.github/scripts/check-k8s-secret-refs.js` | CI static validators for Kubernetes secret references and Istio canary services, manifests, and principals |
| `.github/scripts/issue-unassigner.js`, `.github/scripts/pr-labeler.js`, `.github/scripts/retro-labeler.js`, `.github/scripts/remove-non-contributor-links.js` | Repository governance bots for stale issue unassignment, PR auto-labeling, retrospective labeling, and link moderation |
| `Makefile`, `docker-compose.prod.yml` | Flutter launch targets and hardened production container orchestration |
| `docs/architecture.md`, `blockchain/README.md`, `database/README.md`, `ebpf/README.md`, `k8s/README.md`, `snyk/README.md`, `wasi/README.md`, `wasm/README.md`, `CONTRIBUTING.md` | Architecture specifications, security middleware guides (`docs/ESCROW.md`, `docs/CIRCUIT_BREAKER.md`, `docs/AUTHORIZATION_ENGINE.md`, `docs/FRAUD_DETECTION.md`), and subsystem docs |

## 4. Entry Points and Execution Flow

| Entry Point | Invocation | Default Port | Startup & Shutdown Behavior |
|---|---|---|---|
| `backend/graphql/index.js` | `startGraphQL()` | Gateway config | Starts order, driver, and trip subgraphs via `Promise.all`, then `gateway.start()`; `SIGTERM` and `SIGINT` call `gateway.stop()` |
| `backend/kafka/index.js` | `main()` | Broker client | Connects Kafka, registers 4 order event handlers, launches consumers and outbox relay; `SIGTERM` and `SIGINT` call `stopOutboxRelay()` and `kafka.disconnect()` |
| `backend/ml/main.py` | Uvicorn ASGI | `8000` (internal) | Runs `startup_event`, initializes Sentry `FastApiIntegration`, checks persisted models in `health()`; runs `shutdown_event` |
| `backend/voice/main.py` | Uvicorn ASGI | `8002` | Mounts `voice_routes.router` with restricted localhost CORS |
| `backend/smpc/main.py` | Uvicorn ASGI | `8004` | Mounts `routes.router` with restricted localhost CORS |
| `backend/llm/main.py` | Uvicorn ASGI | `8005` | Mounts `routes.router` with CORS middleware |
| `services/consensus-raft-go/main.go` | `main()` | `8089` (`RAFT_PORT`) | Loads persisted term, vote, and log via `newPersister`, initializes `NewRaftNode`, spawns `RaftNode.run()` loop, registers 5 HTTP RPCs |
| `services/route-matrix-cpp/main.cpp` | `main()` | Socket listener | Executes startup self-test on sample cities, accepts TCP sockets with timeouts (`set_socket_timeouts`), dispatches `handle_client` |
| `apps/fleet_manager/main.js` | Browser `DOMContentLoaded` | Static web host | Wires invite modal toggle and `#inviteForm` submit handler into `#driverList` |
| `Makefile` | `make run-driver`, `make run-customer` | Mobile target | Injects `TRUXIFY_API_BASE_URL`, `SUPABASE_URL`, and `SUPABASE_ANON_KEY` via `--dart-define` into `flutter run` |

**End-to-End Freight Order Execution Flow**:
1. **Order Creation and AI Estimation**: Customer submits load parameters from the Flutter app to the Node.js API (`http://localhost:5000`). The API optionally queries `backend/ml/main.py` (`predict_price_endpoint`) to store a nullable `estimated_price`, inserts the `orders` row in `pending` state, and atomically records an outbox event.
2. **Bilateral Matching and Escrow Lock**: The API invokes `bilateral_match_endpoint`, `predict_driver_profit_endpoint`, and `packing_endpoint` to pair loads with drivers and sequence multi-stop bins. Upon acceptance, order state moves to `truck_assigned`, payment locks in the Polygon Escrow smart contract (`escrow_booking_id`, `deposit_tx_hash`, `escrow_deposited_at`), and critical commits replicate through `services/consensus-raft-go/main.go` (`HandleCommitOrder`).
3. **CQRS Projection and Telemetry**: `backend/kafka/index.js` relays committed outbox rows to Kafka partitioned by `derivePartitionKey(orderId)`. Consumers invoke `orderReadModel.buildReadModel(orderId)` on `order.created`, `order.updated`, `driver.assigned`, and `payment.confirmed`. Live GPS pings write to MongoDB (`truxify_telemetry`) and fan out over WebSockets, while `services/route-matrix-cpp/main.cpp` serves low-latency distance matrices.
4. **Milestone Progression, OTP Verification, and Settlement**: Trips advance through `en_route_pickup`, `arrived_pickup`, `picked_up`, `in_transit`, and `arriving`. On arrival, the backend verifies a hashed OTP stored in `delivery_otps` alongside GPS geofencing, transitions the order to `delivered`, executes `complete_trip_tx` (updating `earnings_daily`), releases Polygon escrow (`release_tx_hash`) into `payment_released`, and optionally calls on-chain Reputation when `driver_details.polygon_wallet_address` is set.
5. **Cancellation and Disputes**: Cancellations populate `orders.cancellation_reason` and track durable refund retries (`refund_pending`, `refund_failed`, `escrow_refund_attempts`). Unconfirmed deliveries trigger n8n to freeze escrow, package GPS and OTP logs, notify both parties, and escalate to arbitration after 24 hours.

## 5. Core Data Models, Schemas, and State

### PostgreSQL & Supabase Relational Schema

All SQL migrations under `docs/` target PostgreSQL 15 with PostGIS 3.3 and enforce strict Supabase Row-Level Security (RLS).

```sql
CREATE TABLE IF NOT EXISTS delivery_otps (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id    UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  otp_hash    TEXT NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  verified    BOOLEAN NOT NULL DEFAULT false,
  verified_at TIMESTAMPTZ,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE TABLE IF NOT EXISTS processed_batches (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key TEXT NOT NULL,
  user_id         UUID NOT NULL,
  event_count     INT NOT NULL DEFAULT 0,
  processed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT processed_batches_user_idempotency_unique UNIQUE (user_id, idempotency_key)
);
ALTER TABLE earnings_daily
  ADD CONSTRAINT earnings_daily_driver_day_unique UNIQUE (driver_id, day_date);
ALTER TABLE driver_details ADD COLUMN IF NOT EXISTS polygon_wallet_address TEXT;
```

**`orders` Extensions & Lifecycle State Invariants**:
- **Status Constraint (`orders_status_check` in `docs/migration_add_milestone_statuses.sql`)**: Exactly 10 states: `pending`, `truck_assigned`, `en_route_pickup`, `arrived_pickup`, `picked_up`, `in_transit`, `arriving`, `delivered`, `cancelled`, `payment_released`.
- **Escrow & Pricing Columns (`docs/migration_add_escrow.sql`, `docs/migration_add_estimated_price.sql`, `docs/migration_add_cancellation_reason.sql`)**: `estimated_price INTEGER` (nullable), `cancellation_reason TEXT`, `escrow_booking_id TEXT` (e.g., `escrow:#FF202605211234`), `escrow_status TEXT` (`funded`, `released`, `payment_released`, `refund_pending`, `refund_failed`), `deposit_tx_hash TEXT`, `release_tx_hash TEXT`, `refund_tx_hash TEXT`, `escrow_deposited_at TIMESTAMPTZ`, `escrow_released_at TIMESTAMPTZ`, `escrow_refunded_at TIMESTAMPTZ`, `escrow_refund_error TEXT`, `escrow_refund_attempts INTEGER NOT NULL DEFAULT 0`, `escrow_refund_last_attempt_at TIMESTAMPTZ`, `escrow_refund_submitted_at TIMESTAMPTZ`. Reconciliation also queries `order_display_id` and `pending_bid_acceptance` (`scripts/reconcileEscrowAmounts.js`).
- **RLS Isolation Invariants**: Legacy `delivery_otp`, `otp_verified`, and `otp_generated_at` columns are dropped from `orders` (`docs/migration_add_delivery_otp.sql`) so broad `orders` select policies cannot expose OTPs. `delivery_otps` enables RLS with `customer_select_delivery_otp` (`order_id IN (SELECT id FROM orders WHERE customer_id = auth.uid())`), `no_driver_select_delivery_otp` (`USING (false)`), `service_insert_delivery_otp`, and `service_update_delivery_otp` (`auth.role() = 'service_role'`). `processed_batches` grants full access to `service_role` and `SELECT` to authenticated users where `user_id = get_profile_id()`.
- **Daily Earnings Uniqueness (`docs/migration_add_earnings_daily_unique.sql`)**: Before adding `earnings_daily_driver_day_unique`, duplicates per `(driver_id, day_date)` are collapsed by `min(id)`, `sum(amount)`, `sum(trip_count)`, `sum(hours_driven)`, and `min(created_at)`.
- **SECURITY DEFINER Invariant**: Every `SECURITY DEFINER` SQL function must explicitly pin `SET search_path` (`scripts/check-definer-search-path.py`).

### Service Domain Models

| Service & Source | Core Types & Contracts |
|---|---|
| ML Engine (`backend/ml/main.py`) | `DemandForecastInput`, `DemandForecastOutput`, `PricePredictInput`, `PricePredictOutput`, `LoadItem`, `DriverItem`, `BilateralMatchInput`, `MatchAssignment`, `BilateralMatchOutput`, `DriverProfitInput`, `DriverProfitOutput`, `PackageItem`, `TruckDimensions`, `DeliveryAddress`, `PackingInput`, `PackingOutput`, `RecommendLoadsInput`, `RecommendTrucksInput`, `RecommendOutput`, `TrustScoreInput`, `TrustScoreOutput`, `LocationPoint`, `TruckSpecs`, `AvailableLoad`, `DeadheadInput`, `DeadheadOutput`, `AvailableCapacity`, `NearbyLoad`, `MidTripInput`, `MidTripOutput`, `PredictiveMaintenanceInput`, `PredictiveMaintenanceOutput`, `KYCVerificationOutput`, `TrainResponse` |
| Raft Consensus (`services/consensus-raft-go/main.go`) | `NodeRole` (`Follower`, `Candidate`, `Leader`), `LogEntry`, `RequestVoteRequest`, `RequestVoteResponse`, `AppendEntriesRequest`, `AppendEntriesResponse`, `RaftNode` (mutex-guarded term, role, log, commit index, quorum state), `persister` (durable term, `VotedFor`, log storage) |
| Route Matrix (`services/route-matrix-cpp/main.cpp`) | `Location` (identifier, latitude, longitude), `MatrixElement` (pairwise distance metrics), `socklen_t` platform socket typedef |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### FastAPI ML Engine (`backend/ml/main.py`, Internal `http://ml-engine:8000`)

All routes except `health` enforce `verify_api_key` via the shared `X-API-Key` header; interactive OpenAPI docs are disabled when `ENVIRONMENT=production` (`docker-compose.prod.yml`).

| Method & Endpoint | Handler | Request & Response Models |
|---|---|---|
| `GET http://ml-engine:8000/` | `root` | Authenticated service status metadata |
| `GET http://ml-engine:8000/health` | `health` | Unauthenticated Docker health probe reporting model presence and `all_ready` |
| `POST http://ml-engine:8000/predict/demand` | `predict_demand_endpoint` | `DemandForecastInput` -> `DemandForecastOutput` |
| `POST http://ml-engine:8000/predict/price` | `predict_price_endpoint` | `PricePredictInput` -> `PricePredictOutput` |
| `POST http://ml-engine:8000/match/bilateral` | `bilateral_match_endpoint` | `BilateralMatchInput` -> `BilateralMatchOutput` |
| `POST http://ml-engine:8000/predict/driver-profit` | `predict_driver_profit_endpoint` | `DriverProfitInput` -> `DriverProfitOutput` |
| `POST http://ml-engine:8000/optimise/packing` | `packing_endpoint` | `PackingInput` -> `PackingOutput` |
| `POST http://ml-engine:8000/recommend/loads` | `recommend_loads_endpoint` | `RecommendLoadsInput` -> `RecommendOutput` |
| `POST http://ml-engine:8000/recommend/trucks` | `recommend_trucks_endpoint` | `RecommendTrucksInput` -> `RecommendOutput` |

Additional verified handlers exposed on `backend/ml/main.py` using the same `X-API-Key` guard: `trust_score_endpoint` (`TrustScoreInput` -> `TrustScoreOutput`), `deadhead_endpoint` (`DeadheadInput` -> `DeadheadOutput`), `mid_trip_endpoint` (`MidTripInput` -> `MidTripOutput`), `train_demand_endpoint` and `train_price_endpoint` (`TrainResponse`), `rollback_demand_endpoint`, `list_models`, `predict_maintenance_endpoint` (`PredictiveMaintenanceInput` -> `PredictiveMaintenanceOutput`), and `verify_kyc_endpoint` (`UploadFile` -> `KYCVerificationOutput`).

### Auxiliary FastAPI Microservices

| Service & Source | Health & Root Endpoints | Advertised API Endpoints |
|---|---|---|
| Voice AI (`backend/voice/main.py`, port `8002`) | `GET http://localhost:8002/health`, `GET http://localhost:8002/` | `http://localhost:8002/voice/process`, `http://localhost:8002/voice/detect-language`, `http://localhost:8002/voice/transcribe`, `http://localhost:8002/voice/synthesize`, `http://localhost:8002/voice/languages`, `http://localhost:8002/voice/stats`, `http://localhost:8002/voice/dialects/{language_code}` |
| SMPC (`backend/smpc/main.py`, port `8004`) | `GET http://localhost:8004/health`, `GET http://localhost:8004/` | `http://localhost:8004/smpc/register`, `http://localhost:8004/smpc/session/initiate`, `http://localhost:8004/smpc/share`, `http://localhost:8004/smpc/aggregate`, `http://localhost:8004/smpc/stats` |
| Driver LLM (`backend/llm/main.py`, port `8005`) | `GET http://localhost:8005/health`, `GET http://localhost:8005/` | `http://localhost:8005/llm/query`, `http://localhost:8005/llm/rag/documents`, `http://localhost:8005/llm/history/{user_id}`, `http://localhost:8005/llm/fine-tune`, `http://localhost:8005/llm/stats`, `http://localhost:8005/llm/languages` |

### Raft Consensus HTTP RPCs (`services/consensus-raft-go/main.go`, Port `8089`)

Protected by constant-time `requireAuth` (`RAFT_API_KEY`) and bounded JSON decoding via `decodeJSONBody` (`413` when exceeding `maxRequestBodyBytes`, `400` on malformed JSON, `401` on unauthorized requests).

| Endpoint | Handler | Purpose |
|---|---|---|
| `POST http://localhost:8089/api/v1/raft/vote` | `HandleVote` | Processes `RequestVoteRequest` and returns `RequestVoteResponse` |
| `POST http://localhost:8089/api/v1/raft/append` | `HandleAppend` | Processes leader heartbeats and `AppendEntriesRequest` log replication |
| `POST http://localhost:8089/api/v1/raft/snapshot` | `HandleSnapshot` | Installs state snapshots from the current leader |
| `POST http://localhost:8089/api/v1/raft/commit` | `HandleCommitOrder` | Validates `isValidOrderID` and `RAFT_ALLOWED_COMMANDS`, replicates entry to quorum, calls `writeCommitSuccess` |
| `GET http://localhost:8089/api/v1/raft/status` | `HandleStatus` | Returns `clusterStatusLocked` diagnostic snapshot (role, term, commit index, quorum health) |

### Messaging, Streaming & CLI Interfaces

- **Kafka Topics & Consumers (`backend/kafka/index.js`)**: Consumes `order.created`, `order.updated`, `driver.assigned`, and `payment.confirmed` envelopes carrying `orderId` or `payload.orderId`; publishes outbox rows with partition key `derivePartitionKey(orderId)`.
- **C++ Matrix Protocol (`services/route-matrix-cpp/main.cpp`)**: Raw TCP HTTP server parsing JSON location arrays via `parse_locations` and returning chunked JSON distance matrices via `stream_matrix_response`.
- **CLI & Tooling**: `Makefile` (`make help`, `make run-driver`, `make run-customer`); `scripts/gen_l10n.py --check` (exit `0` if clean, `1` on drift); `scripts/check-definer-search-path.py` (exit non-zero on unpinned `SECURITY DEFINER` SQL functions); `scripts/reconcileEscrowAmounts.js` (exit `1` on DB error or mismatch); `scripts/retrain_eta_model.py` (exit `1` if rows `< MIN_TRAINING_ROWS` or retraining is unimplemented); `scripts/request_reviews_local.js` (queries `https://api.github.com/repos/{owner}/{repo}/pulls?state=open&per_page=100`).

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Raft Consensus State Machine (`services/consensus-raft-go/main.go`)

`RaftNode.run` drives a deterministic loop gated by `rn.mu`: leaders trigger `sendHeartbeats` every `heartbeatInterval`, candidates re-trigger `startElection` when `time.Since(rn.electionStarted) > rn.electionTimeout` (polling every 50 ms), and followers start elections upon heartbeat expiry using jittered `randomElectionTimeout`.

```go
func (rn *RaftNode) startElection() {
    rn.mu.Lock()
    rn.Role = Candidate
    rn.CurrentTerm++
    term := rn.CurrentTerm
    rn.VotedFor = rn.NodeID
    // Raft §5.1 invariant: persist term and self-vote before soliciting peers
    if err := rn.persister.SaveState(rn.CurrentTerm, rn.VotedFor); err != nil {
        rn.mu.Unlock(); return
    }
    req := RequestVoteRequest{Term: term, CandidateID: rn.NodeID,
        LastLogIndex: rn.lastLogIndex(), LastLogTerm: rn.lastLogTerm()}
    rn.mu.Unlock()
    responses := rn.requestVotes(req) // parallel callVote to peerURLs
    // Count votes >= rn.quorum(); step down via stepDownLocked if higher term seen
}
```

Key invariants:
- `HandleVote` grants a vote only when the candidate's term is current and `isLogUpToDate` holds (higher last log term, or equal term with log length at least as long).
- `HandleAppend` resets election timer, verifies previous log term and index via `logIndex`, truncates conflicting suffix entries inside `appendLogFromLeaderLocked`, persists via `persister.SaveLog`, and updates commit index.
- Leaders advance `commitIndex` solely inside `advanceCommitIndexLocked` once a majority (`quorum()`) replicates a current-term entry, and verify active liveness through `leaderHasLiveQuorumLocked`.

### 7.2 Kafka Outbox Relay, Partitioning & CQRS (`backend/kafka/index.js`)

Order mutations write domain changes and an outbox row in the same PostgreSQL transaction. The relay leases pending rows so multiple replicas publish each event without loss during Kafka outages, marking rows published only after `kafka.publishEvent(topic, envelope, key)` succeeds. Partition routing is deterministic per order:

```javascript
export function derivePartitionKey(orderId) {
  if (!orderId) return '0';
  const h = crypto.createHash('sha256').update(String(orderId)).digest();
  return h.readUInt32BE(0).toString();
}
```

On receipt of `order.created`, `order.updated`, `driver.assigned`, or `payment.confirmed`, `orderConsumer` extracts `message?.orderId || message?.payload?.orderId` and invokes `orderReadModel.buildReadModel(orderId)` to rebuild denormalized projections idempotently. Note: `backend/kafka/index.js` invokes both `startOutboxRelay()` and an inline `new OutboxRelay(...).run({ intervalMs: OUTBOX_RELAY_INTERVAL_MS })`; a clean reimplementation must unify these into a single leased relay instance with coordinated `stopOutboxRelay()` teardown.

### 7.3 Non-Blocking ML Inference, Readiness & Retraining (`backend/ml/main.py`, `scripts/retrain_eta_model.py`)

- **CPU Offloading**: `bilateral_match_endpoint` serializes `BilateralMatchInput` (`LoadItem`, `DriverItem`) and executes Hungarian cost-matrix assignment off the FastAPI event loop via `await run_inference(match_bilateral, loads, drivers)` so large matching matrices never starve async health checks or concurrent requests.
- **Health Readiness Policy**: `health()` checks artifact presence for `demand_forecast`, `price_forecast`, `driver_profit`, `trust_scorer`, and `collaborative_filter` (required) plus `eta_predictor.model is not None` (optional). `all_ready` is true iff all five required models exist; `demand_forecast` `training_meta` is returned for staleness inspection.
- **Atomic ETA Retraining (`scripts/retrain_eta_model.py`)**: `main()` loads completed trip records (`trip_id`, `start_ts`, `end_ts`, `distance_km`, `route_eta_seconds`, `avg_speed_kmh`, road features) via `fetch_trip_data()`, aborts with exit code `1` if `len(rows) < MIN_TRAINING_ROWS`, and requires `train()` to persist model artifacts atomically (write temporary file, `fsync`, `os.replace`). When unimplemented, it fails closed with exit `1` so n8n detects retraining failure.
- **Escrow Amount Reconciliation (`scripts/reconcileEscrowAmounts.js`)**: `reconcileEscrowAmounts()` queries Supabase `orders` with `escrow_status` in `funded`, `released`, or `payment_released`, maps each order via `getEscrowBookingId`, converts INR paisa amounts through `paisaToMaticWei`, and compares expected values against on-chain `getEscrowBooking` records.

### 7.4 Streaming Route Matrix Engine (`services/route-matrix-cpp/main.cpp`)

1. `main()` runs a startup self-test over a sample city array before listening.
2. Each accepted socket receives read and write timeouts via `set_socket_timeouts` and enters `handle_client`.
3. `parse_locations` scans JSON input using `extract_string_field` and `extract_number_field` into `std::vector<Location>`.
4. Pairwise distances are calculated with `haversine_km(lat1, lon1, lat2, lon2)` into `MatrixElement` results (`compute_matrix_json`) and transmitted via `build_response`, `stream_matrix_response`, `send_chunk`, and `send_all` to keep memory bounded on large origin-destination matrices.

### 7.5 Static Analysis, Codegen & Governance Algorithms

- **SQL Definer Audit (`scripts/check-definer-search-path.py`)**: `audit_sql` iterates sorted migration files, locates function headers via `FUNC_RE`, and bounds each header strictly through `_function_body_end` by finding `AS $tag$` and matching its closing `$tag$` dollar-quote. Functions declaring `SECURITY DEFINER` without `SET search_path` in the header or a subsequent `ALTER FUNCTION` (`ALTER_RE`) cause `main()` to exit non-zero.
- **Flutter ARB Localization (`scripts/gen_l10n.py`)**: `generate(app)` reads template and locale ARBs (`load_arb`, `message_keys`), infers placeholder signatures (`signature`, `placeholder_type`, falling back to regex scanning of message bodies when ARB metadata omits placeholders), generates typed locale classes (`build_locale_file`, `dart_string`, `dart_interpolated`), and patches abstract members between `abstract class AppLocalizations {` and `class _AppLocalizationsDelegate` via `rewrite_base_file`. `--check` fails with exit `1` on diff.
- **Kubernetes, Istio & GitHub Bots (`.github/scripts/*.js`)**: Multi-document YAML parsers (`splitDocs`, `walkYamlFiles`, `extract`, `extractMeta`) validate Istio canary `Service` names (`collectServiceNames`), workload principals, and `Secret` key references (`collectSecretKeys`). `pr-labeler.js` combines `findLinkedIssueNumbers`, `hasProgramSignal`, `labelsMatchingRules`, and `pickDominantTypeLabel` inside `selectLabels` (auto-creating missing labels via `ensureLabelExists`); `retro-labeler.js` reconciles historical PRs with `deduplicateTypeLabels` and `isRateLimitError`; `issue-unassigner.js` unassigns issues via `isEligibleForUnassign` after `daysThreshold` (default 7) without `hasLinkedPullRequest` or `hasRecentContributorActivity`; `remove-non-contributor-links.js` strips URLs (`containsLinks`, `removeLinks`) from untrusted `isNonContributor` authors.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment & Configuration Surface

| Variable(s) | Scope | Requirement & Default |
|---|---|---|
| `NODE_ENV`, `API_PORT` | `truxify-api` (`docker-compose.prod.yml`) | `production`; host port defaults to `5000` |
| `MONGODB_URI`, `REDIS_URL`, `REDIS_PASSWORD` | `truxify-api`, `truxify-redis` | Required in production; Redis uses AOF + RDB + `200mb` `allkeys-lru` |
| `ML_API_KEY`, `ML_ENGINE_URL`, `ENVIRONMENT`, `MODEL_STORAGE_DIR` | `truxify-api`, `truxify-ml-engine` | `ML_API_KEY` required; internal URL `http://ml-engine:8000`; `ENVIRONMENT=production`; models persisted on `ml_models_data` volume |
| `DB_PASSWORD`, `DB_PORT`, `MONGO_ROOT_USER`, `MONGO_ROOT_PASSWORD`, `MONGO_PORT`, `REDIS_PORT` | Postgres, Mongo, Redis | Passwords required; host bindings default to loopback `127.0.0.1` (`5432`, `27017`, `6379`) |
| `CLAMAV_HOST`, `CLAMAV_PORT` | Malware scanning | `clamav`, `3310` (optional dependency in Compose) |
| `N8N_HOST`, `N8N_ENCRYPTION_KEY`, `N8N_USER_MANAGEMENT_JWT_SECRET` | `truxify-n8n` | Required; internal port `5678`, `N8N_PROTOCOL=https`, dedicated least-privilege DB role |
| `RAFT_PORT`, `NODE_ID`, `RAFT_API_KEY`, `BYPASS_AUTH`, `RAFT_ALLOWED_COMMANDS` | `services/consensus-raft-go/main.go` | Defaults: `8089`, `raft-node-north-1`; `BYPASS_AUTH=true` ignored when `NODE_ENV=production` |
| `TRUXIFY_API_BASE_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Flutter apps (`Makefile`) | Injected at build time via `--dart-define` |
| `API_CPU_LIMIT`, `API_MEM_LIMIT`, `ML_CPU_LIMIT`, `ML_MEM_LIMIT`, `DB_CPU_LIMIT`, `DB_MEM_LIMIT`, `LOG_DRIVER`, `LOG_MAX_SIZE`, `LOG_MAX_FILE` | Resource & logging tuning | Defaults: API 1 CPU 512M, ML 2 CPU 1G, DB & Mongo 1 CPU 1G, Redis 0.5 CPU 256M; `json-file` 10m x 3 |

### Error Handling, Security Middleware & Edge Cases

- **Documented Middleware Stack**: Standardized response envelopes (`docs/API_RESPONSE.md`), centralized error handling (`docs/ERROR_HANDLER.md`, `docs/ERROR_HANDLING_GUIDE.md`), correlation IDs (`docs/CORRELATION_ID.md`), circuit breakers (`docs/CIRCUIT_BREAKER.md`), centralized authorization (`docs/AUTHORIZATION_ENGINE.md`, `docs/CENTRALIZED_AUTHORIZATION_ENGINE.md`), auth failure monitoring (`docs/AUTH_FAILURE_MONITOR.md`), audit logs (`docs/AUDIT_LOG.md`), fraud detection (`docs/FRAUD_DETECTION.md`, `docs/FRAUD_MIDDLEWARE.md`), SQL `LIKE` escaping (`docs/ESCAPE_LIKE.md`), and strict input validation (`docs/AUDIO_VALIDATION.md`, `docs/CONTENT_TYPE_VALIDATION.md`, `docs/DOCUMENT_VALIDATION.md`, `docs/COOKIE_SECURITY_VALIDATOR.md`, `docs/CACHE_CONTROL_VERIFIER.md`).
- **Graceful Degradation Rules**:
  - When the ML service is unreachable during booking, `orders.estimated_price` remains `NULL` while base pricing persists (`docs/migration_add_estimated_price.sql`).
  - When a driver lacks `driver_details.polygon_wallet_address`, off-chain rating succeeds and the Polygon Reputation call is skipped (`docs/migration_add_polygon_wallet.sql`).
  - When Polygon escrow refund fails after cancellation, `escrow_status` transitions to `refund_pending` or `refund_failed`, incrementing `escrow_refund_attempts` and persisting `escrow_refund_error` for durable retry (`docs/migration_add_escrow.sql`).
- **Hardening Gaps Observed in Source**:
  - `backend/llm/main.py` sets `allow_origins=["*"]` with `allow_credentials=True`; reimplementations must restrict CORS origins to explicit internal callers matching `backend/voice/main.py` and `backend/smpc/main.py`.
  - `apps/fleet_manager/main.js` uses `escapeHtml` against DOM XSS when rendering invited driver local-parts, but currently mocks submission client-side and must wire to authenticated backend fleet APIs.
- **Production Deployment Posture (`docker-compose.prod.yml`)**: All containers apply `no-new-privileges:true`, `restart: unless-stopped`, memory and CPU caps, and health checks (`pg_isready`, `mongosh` ping, `redis-cli` ping). `ml-engine` and `n8n` have zero host port mappings; database ports bind strictly to `127.0.0.1`. Kubernetes and Istio deployments are validated before merge using `.github/scripts/check-k8s-secret-refs.js`, `.github/scripts/check-istio-canary-service.js`, `.github/scripts/check-istio-manifests.js`, and `.github/scripts/check-istio-principals.js`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run & Verification Commands

```bash
# Production containerized stack (after populating required environment variables)
docker compose -f docker-compose.prod.yml up -d --build

# Launch Flutter mobile clients with Makefile dart-define configuration
make run-driver
make run-customer

# Start auxiliary Node.js, Python, Go, and C++ services locally
node backend/graphql/index.js
node backend/kafka/index.js
python backend/ml/main.py
python backend/voice/main.py
python backend/smpc/main.py
python backend/llm/main.py
go run services/consensus-raft-go/main.go
g++ -O2 -std=c++17 services/route-matrix-cpp/main.cpp -o route-matrix && ./route-matrix

# Verification, codegen, and operational audits
python scripts/check-definer-search-path.py
python scripts/gen_l10n.py --check
node scripts/reconcileEscrowAmounts.js
node .github/scripts/check-k8s-secret-refs.js
node .github/scripts/check-istio-canary-service.js
node .github/scripts/check-istio-principals.js
```

### Ordered Clean-Room Reimplementation Steps

1. **Provision Schema & RLS Foundation**: Stand up PostgreSQL 15 with PostGIS 3.3, MongoDB 6 (`truxify_telemetry`), and Redis 7. Apply base schema plus all eight SQL migrations in `docs/` (`orders` status enum, escrow columns, isolated `delivery_otps` with RLS, `processed_batches`, `earnings_daily` deduplication and uniqueness, `driver_details.polygon_wallet_address`), then pass `scripts/check-definer-search-path.py`.
2. **Build Main API, Middleware & GraphQL Federation**: Implement the Express API (port `5000`) with Firebase Auth, WebSocket live tracking, ClamAV upload scanning, and the security middleware documented under `docs/`, then add order, driver, and trip subgraphs behind `backend/graphql/index.js`.
3. **Implement Event Streaming & Raft Consensus**: Build transactional outbox publishing and CQRS read-model projection in `backend/kafka/index.js` using a single leased outbox relay and SHA-256 `derivePartitionKey`, alongside the Go Raft node in `services/consensus-raft-go/main.go` enforcing durable pre-vote persistence and constant-time `RAFT_API_KEY` verification.
4. **Implement FastAPI Intelligence & Native Matrix Services**: Implement `backend/ml/main.py` (10 models, `X-API-Key`, non-blocking `run_inference`, model readiness checks, predictive maintenance, KYC), `backend/voice/main.py`, `backend/smpc/main.py`, `backend/llm/main.py` (with tightened CORS), and the streaming Haversine server in `services/route-matrix-cpp/main.cpp`.
5. **Integrate Polygon Escrow, Reputation & n8n**: Deploy Polygon Escrow and Reputation contracts, wire the backend relayer for deposit, OTP-gated release, durable refund retry, and `scripts/reconcileEscrowAmounts.js`, and configure n8n dispute arbitration and ETA retraining (`scripts/retrain_eta_model.py`).
6. **Build Clients & Localization**: Implement Customer and Driver Flutter apps (consuming REST, WebSockets, OSM + Leaflet, Google Maps deep links, and generated localization verified by `scripts/gen_l10n.py --check`), plus wire `apps/fleet_manager/main.js` to real fleet invitation endpoints.
7. **Harden Deployment & CI Gates**: Package production images via `docker-compose.prod.yml` (internal-only `ml-engine` and `n8n`, loopback data ports, `no-new-privileges:true`) and enable the Kubernetes, Istio, and GitHub governance checks under `.github/scripts/`.

### Grounded Source Provenance

- **Core Documentation & Manifests**: `README.md`, `CONTRIBUTING.md`, `Makefile`, `docker-compose.prod.yml`, `docs/architecture.md`, `blockchain/README.md`, `database/README.md`, `ebpf/README.md`, `k8s/README.md`, `snyk/README.md`, `wasi/README.md`, `wasm/README.md`, `docs/API_KEY_AUTH.md`, `docs/API_RESPONSE.md`, `docs/AUDIO_VALIDATION.md`, `docs/AUDIT_LOG.md`, `docs/AUTHORIZATION_ENGINE.md`, `docs/AUTH_FAILURE_MONITOR.md`, `docs/BLOCKCHAIN_SHARDING.md`, `docs/CACHE_CONTROL_VERIFIER.md`, `docs/CACHE_SYSTEM.md`, `docs/CENTRALIZED_AUTHORIZATION_ENGINE.md`, `docs/CIRCUIT_BREAKER.md`, `docs/CONTENT_TYPE_VALIDATION.md`, `docs/COOKIE_SECURITY_VALIDATOR.md`, `docs/CORRELATION_ID.md`, `docs/CORS.md`, `docs/DOCUMENT_VALIDATION.md`, `docs/DRIVER_EARNINGS.md`, `docs/ENVIRONMENT_SETUP.md`, `docs/ERROR_HANDLER.md`, `docs/ERROR_HANDLING_GUIDE.md`, `docs/ESCAPE_LIKE.md`, `docs/ESCROW.md`, `docs/EVENT_BUS.md`, `docs/FRAUD_DETECTION.md`, `docs/FRAUD_MIDDLEWARE.md`.
- **SQL Migrations**: `docs/migration_add_cancellation_reason.sql`, `docs/migration_add_delivery_otp.sql`, `docs/migration_add_earnings_daily_unique.sql`, `docs/migration_add_escrow.sql`, `docs/migration_add_estimated_price.sql`, `docs/migration_add_milestone_statuses.sql`, `docs/migration_add_polygon_wallet.sql`, `docs/migration_add_processed_batches.sql`.
- **Service Entry Points & Key Symbols**: `apps/fleet_manager/main.js` (`escapeHtml`); `backend/graphql/index.js` (`startGraphQL`); `backend/kafka/index.js` (`main`, `derivePartitionKey`); `backend/ml/main.py` (`startup_event`, `shutdown_event`, `root`, `health`, `predict_demand_endpoint`, `predict_price_endpoint`, `bilateral_match_endpoint`, `predict_driver_profit_endpoint`, `packing_endpoint`, `recommend_loads_endpoint`, `recommend_trucks_endpoint`, `trust_score_endpoint`, `deadhead_endpoint`, `mid_trip_endpoint`, `train_demand_endpoint`, `rollback_demand_endpoint`, `train_price_endpoint`, `list_models`, `predict_maintenance_endpoint`, `verify_kyc_endpoint`); `backend/voice/main.py`, `backend/smpc/main.py`, `backend/llm/main.py` (`health`, `root`); `services/consensus-raft-go/main.go` (`RaftNode`, `persister`, `NewRaftNode`, `newPersister`, `requireAuth`, `decodeJSONBody`, `isValidOrderID`, `startElection`, `requestVotes`, `sendHeartbeats`, `advanceCommitIndexLocked`, `leaderHasLiveQuorumLocked`, `clusterStatusLocked`, `isLogUpToDate`, `appendLogFromLeaderLocked`, `HandleStatus`, `HandleVote`, `HandleAppend`, `writeCommitSuccess`); `services/route-matrix-cpp/main.cpp` (`Location`, `MatrixElement`, `set_socket_timeouts`, `haversine_km`, `compute_matrix_json`, `parse_locations`, `stream_matrix_response`, `handle_client`).
- **Operational & Governance Scripts**: `scripts/check-definer-search-path.py` (`_function_body_end`, `audit_sql`), `scripts/gen_l10n.py` (`load_arb`, `signature`, `build_locale_file`, `rewrite_base_file`, `generate`), `scripts/reconcileEscrowAmounts.js` (`reconcileEscrowAmounts`), `scripts/retrain_eta_model.py` (`fetch_trip_data`, `train`), `scripts/request_reviews_local.js` (`run`), `.github/scripts/check-istio-canary-service.js` (`splitDocs`, `extract`, `collectServiceNames`), `.github/scripts/check-istio-manifests.js`, `.github/scripts/check-istio-principals.js` (`walkYamlFiles`, `extractMeta`), `.github/scripts/check-k8s-secret-refs.js` (`collectSecretKeys`), `.github/scripts/issue-unassigner.js` (`isEligibleForUnassign`, `hasLinkedPullRequest`, `hasRecentContributorActivity`, `createFetchOctokit`), `.github/scripts/pr-labeler.js` (`selectLabels`, `pickDominantTypeLabel`, `ensureLabelExists`), `.github/scripts/retro-labeler.js` (`evaluateRulesForPR`, `deduplicateTypeLabels`, `isRateLimitError`), `.github/scripts/remove-non-contributor-links.js` (`isNonContributor`, `containsLinks`, `removeLinks`, `scanAll`).