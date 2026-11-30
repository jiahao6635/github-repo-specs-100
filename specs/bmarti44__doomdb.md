# bmarti44/doomdb — Reimplementation Specification

- **Rank**: 35
- **Repository**: `bmarti44/doomdb`
- **URL**: https://github.com/bmarti44/doomdb
- **Commit / Snapshot**: `80e88a44d90ecd848ce5d406e3208b5ec6f87e1d` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

DoomDB executes Doom authoritatively inside Oracle AI Database 26ai, targeting Oracle Autonomous Database 26ai Always Free (1 ECPU, 20 GB storage, autoscaling disabled) at a sustained browser-observed rate of at least 30 unique moving frames per second. A pinned GPLv3 Mocha Doom codebase compiled via TeaVM into JavaScript runs inside a retained Oracle Multilingual Engine (MLE) session, advancing simulation tics and rasterizing complete `320x200` (64,000-byte) 8-bit indexed framebuffers containing E1M1 portal geometry, textures, flats, dynamic entities, sprites, weapon animations, and the Doom status bar.

Core capabilities include:
- **Authoritative database pixel pipeline**: MLE publishes indexed framebuffers through a bounded database pixel ring; Oracle REST Data Services (ORDS) serves compressed pixel batches; the browser applies `PLAYPAL` and blits to canvas.
- **Forensic determinism and differential grading**: every tic appends to a SHA-256-chained `DMD1` state record (verified identity prefix `5ec18cbe`) graded against a pure SQL and PLSQL Doom engine (using `MATCH_RECOGNIZE` for RLE spans and `MODEL` for a 150-frame, 604,369-row PSX title fire) plus a development-only Oracle JVM (OJVM) oracle across 13,272 no-cheat E1M1 tics, 330-tic canonical runs, and 762-tic co-op runs.
- **Solo, co-op, and deathmatch sessions**: salted capability authentication, in-authority solo checkpoints, disconnect grace periods, and phase-staggered two-POV rendering clearing a 20 FPS average floor.

Explicit non-goals:
- Zero browser authority: no client-side prediction, simulation, tic invention, or reordering.
- Zero external middle tier in cloud production: no object storage, CDN, reverse proxy, CORS bridge, serverless gateway, or auxiliary application server; managed ORDS serves both AutoREST and database-resident static assets from one origin.
- No evaluator harness, fixtures, held-back seeds, or OJVM runtime shipped into cloud production; no automated golden-snapshot overwrite command.

## 2. Tech Stack, Runtime, and Dependencies

| Layer | Technology & Pinned Version | Role & Grounding Source |
| :--- | :--- | :--- |
| Cloud Database | Oracle AI Database 26ai (OCI Autonomous ATP Always Free, `us-ashburn-1`) | Production MLE JavaScript authority, PLSQL transport, `DOOM` schema (`deploy/cloud/README.md`) |
| Local Database | Oracle Database Free `23.26.2-full` (SHA-256 digest `df18ebc6...`) | Local container database (`FREEPDB1`), OJVM differential oracle (`compose.yaml`, `deploy/local/t10.3/compose.yaml`) |
| HTTP & REST Tier | Oracle REST Data Services (ORDS) `26.2.0` (SHA-256 digest `ae9ae8cb...`) | AutoREST `doom_api`, `doom.hosted.app` BLOB module, Jetty gzip (`compose.yaml`, `deploy/cloud/README.md`) |
| Simulation Core | Mocha Doom (GPLv3, pinned) compiled with TeaVM | Authoritative MLE JavaScript simulation and `320x200` indexed rasterizer (`README.md`) |
| Tooling Runtime | Node.js `24.18.0`, npm `11.16.0` (ES modules) | Build, cloud gate, telemetry, replay, and evidence scripts (`package.json`) |
| Type Checking | TypeScript `7.0.2` (devDependency) | Strict ES2022 + DOM static checks for browser client (`package.json`, `client/tsconfig.json`) |
| Browser Testing | Playwright Test `1.61.0` (devDependency), Playwright `v1.61.0-noble` image | Headless Chromium verification, video capture, isolated evaluator (`package.json`, `evaluator/Dockerfile`, `deploy/local/t10.3/Dockerfile`) |
| Browser Platform | Canvas 2D, Pointer Lock, Fullscreen, Keyboard Lock, Web Audio, Fetch, `MediaRecorder` | Zero-runtime-dependency presentation client and VP9 clip recorder (`client/src/main.ts`, `scripts/capture-readme-video.mjs`) |

`package.json` declares zero production npm dependencies; all Node automation relies solely on Node built-in modules (`assert` strict mode, `crypto`, `fs`, `path`, `process`, `child_process`, and `fetch`) plus Playwright Test for browser drives. `client/tsconfig.json` enforces `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, and `noEmit`.

## 3. Architecture, Directory Layout, and Module Structure

DoomDB spans four decoupled tiers across 5,051 repository files (1,029 SQL, 450 JavaScript, 212 Bash, 43 Java, 28 TypeScript, 4 HTML, 2 Dockerfiles): a zero-authority static browser client, a single-origin ORDS transport boundary, an Oracle `DOOM` schema pairing PLSQL ring transport with retained MLE JavaScript workers, and a read-only external evaluator container.

| Subsystem | Representative Grounded Paths | Responsibility |
| :--- | :--- | :--- |
| Browser Client | `client/src/main.ts`, `client/staging/main.js`, `client/tsconfig.json` | DOM shell, CSS layout, touch controls, pointer and keyboard lock, WAD title and menu rendering, ORDS API consumption, and canvas blitting |
| Local & Cloud Deployment | `compose.yaml`, `deploy/local/README.md`, `deploy/cloud/README.md`, `deploy/local/t10.3/compose.yaml`, `deploy/local/t10.3/Dockerfile`, `package.json` | Pinned Oracle Free, ORDS, and T10.3 container topologies, memory and CPU controls, secrets wiring, and OCI Autonomous single-origin architecture |
| SQL Observability & Exports | `scripts/multiplayer-status.sql`, `scripts/t9.1-export-fire.sql` | Live match lifecycle, worker recovery, p95 tic latency, per-player frame metrics, and deterministic `MODEL`-clause fire RLE export |
| MLE & Transport SQL Tests | `tests/verify-mle-authority-delta.sql`, `tests/verify-mle-live-frame-dpv2.sql`, `tests/verify-mle-match-worker-cutover.sql`, `tests/verify-mle-transition-transport.sql`, `tests/verify-mle-warm-lifecycle.sql` | `DMD1` envelope and SHA-256 chain verification, `DPV2` and `DPB2` ring compression, `EPT1` temporal materialization, worker cutover, and warm slot lifecycle |
| Multiplayer & Physics SQL Tests | `tests/verify-p13.0-multiplayer-probe.sql`, `tests/verify-p13.1-multiplayer-api.sql`, `tests/verify-p13.1-multiplayer-rate-limit.sql`, `tests/verify-p13.1-multiplayer-schema.sql`, `tests/verify-p13.2-active-leave.sql`, `tests/verify-p13.2-multiplayer-adapter.sql`, `tests/verify-p13.2-paced-input.sql`, `tests/verify-p13.2-retained-match-worker.sql`, `tests/verify-p13.4-deathmatch-lifecycle.sql`, `tests/verify-p13.4-deathmatch-probe.sql`, `tests/verify-p13.5-active-retention.sql`, `tests/verify-session-cleanup-live.sql`, `tests/verify-t5.1-dynamic.sql`, `tests/verify-t6.2-thin-door.sql`, `tests/verify-t6.3-lift-carry.sql`, `tests/verify-t7.1-history.sql`, `tests/verify-t7.2-branch-command-isolation.sql`, `tests/verify-t7.2-branch-event-isolation.sql`, `tests/verify-t7.2-history.sql`, `tests/verify-t7.2-mobj-integrity.sql`, `tests/verify-t7.2-runtime.sql`, `tests/verify-t7.2-survivability.sql`, `tests/verify-t7.3-history.sql`, `tests/verify-t8.3-live.sql` | Multiplayer schema, rate limiting, paced input, active leave, retained worker, deathmatch lifecycle, retention, cleanup, doors, lifts, branch isolation, mobj integrity, and history parity |
| Cloud & Hosted Client Gates | `scripts/t11.1-deployment-manifest.mjs`, `scripts/t11.1-cloud-api.mjs`, `scripts/t11.1-build-evidence.mjs`, `scripts/t11.2-build-client.mjs`, `scripts/t11.2-build-hosted-evidence.mjs`, `scripts/t11.2-verify-database-inventory.mjs`, `scripts/t11.2-verify-live-headers.mjs`, `scripts/t11.2-verify-not-modified.mjs`, `scripts/t11.2-verify-runtime-postflight.mjs`, `scripts/build-t11.2-completion-ledger.mjs`, `scripts/redact-cloud-output.mjs`, `scripts/require-db-record.mjs` | Fail-closed cloud manifest checks, HTTP API probing, content-addressed client packaging, ETag `304` and header verification, postflight checks, and secret redaction |
| Lifecycle, Replay & Performance Tools | `scripts/build-decps-lifecycle-manifest.mjs`, `scripts/set-decps-deployment-state.mjs`, `scripts/build-mle-dashboard-status.mjs`, `scripts/run-performance-optimization.mjs`, `scripts/t10.3-inspect.mjs`, `scripts/t10.3-extract-record.mjs`, `scripts/t8.1-build-live-probe.mjs`, `scripts/t8.1-build-presentation-view.mjs`, `scripts/t8.1-build-replay-route.mjs`, `scripts/t8.1-capture-exit.mjs`, `scripts/build-review-frame.mjs`, `scripts/build-review-r2-frame.mjs`, `scripts/build-review-rays.mjs`, `scripts/capture-t5.3-review.mjs`, `scripts/capture-t5.4-review.mjs`, `scripts/capture-readme-video.mjs`, `artifacts/p13.3-coop-e1m1-route.json` | Deployment capacity state manifests, live T12.2 optimization publication, container hardening inspection, deterministic E1M1 replay route construction, visual frame review, and Playwright VP9 capture |
| Independent Evaluator | `evaluator/README.md`, `evaluator/Dockerfile`, `evaluator/compose.evaluator.yaml`, `evaluator/audit-policy.json`, `evaluator/t2.2/README.md` through `evaluator/t12.2/README.md` | Hardened read-only test harness, mutation-kill governance, and task acceptance criteria across 28 task specifications |

## 4. Entry Points and Execution Flow

### Browser Client Entry Point (`client/src/main.ts`, `client/staging/main.js`)
1. `boot()` constructs `AudioPresenter`, mounts the canvas shell (`stylesheet`, `createDoomCanvas`), and concurrently fetches `PLAYPAL` and `TITLEPIC` through `getAsset`.
2. `boot()` decodes `PLAYPAL` with `createPalette(decodeBytes(...))`, validates `TITLEPIC` (indexed Doom media type and exact `64,000`-byte length), and paints the title screen via `applyPalette` and `blit`.
3. `awaitStart(audio)` waits on `Enter` (`keydown`, capture phase) or canvas `pointerdown`; that trusted user gesture triggers `audio.enable()` asynchronously without ever blocking rendering if audio permission is declined.
4. `loadMenuPatches()` fetches all `MenuPatchName` WAD patches in parallel, verifies patch media type, and decodes them with `decodePatch`.
5. `chooseSkill(...)` invokes `chooseMenu(...)` and `paintNativeMenu(...)` to present the native Doom main menu (`NEW GAME` enabled; `OPTIONS`, `LOAD GAME`, `SAVE GAME`, `READ THIS`, `QUIT GAME` bound to `null`) followed by difficulty selection (`1` to `5`).
6. Active gameplay starts a match via `newGame`, binds keyboard, mouse, and 10 iconized touch controls (`controls`, `bindInput`), requests `capturePointer()` and `enterFullscreen()`, and drives command submission (`step`, `submitStep`) plus compressed batch polling (`pollFrame`, `decodePayload`, `PresentationState`, `blit`). Fatal disconnect or errors call `armRestart(message)`.

### Container and Service Entry Points
- **Local stack (`compose.yaml`)**: `db` boots Oracle Free `23.26.2-full` for `APP_USER=DOOM` using Docker secrets (`oracle_password`, `doom_password`) and mounts initialization SQL for runtime grants, storage, and job queue; once the `FREEPDB1` healthcheck passes, `ords` starts on port `8080`, connects to `db:1521`, enables ORDS metadata, mounts static assets with Jetty gzip, and passes `GET http://127.0.0.1:8080/health.txt`.
- **Evaluator stack (`evaluator/compose.evaluator.yaml`, `evaluator/Dockerfile`, `deploy/local/t10.3/compose.yaml`, `deploy/local/t10.3/Dockerfile`)**: runs as non-root `1000:1000` (`pwuser`) on an isolated internal network (`doom_evaluator_api` or `test`) against `DOOM_API_BASE_URL`, mounting code, fixtures, and optional held-back seeds read-only.

### End-to-End Keypress-to-Canvas Call Flow
1. Browser input handler captures a gameplay action and submits a compact JSON `Command` over ORDS AutoREST.
2. Oracle validates the capability token and persists the command row in the `DOOM` schema.
3. The retained Oracle MLE JavaScript Mocha Doom worker advances authoritative tic state (movement, hitscan traces, damage, monster AI) and records the chained `DMD1` authority delta.
4. MLE rasterizes each active player's `320x200` indexed framebuffer into the `DPV2` pixel ring; PLSQL packs and compresses frontier batches (`DPB2`).
5. ORDS streams the `DPB2` batch to the browser; `client/src/main.ts` unpacks indices, maps RGB via `PLAYPAL`, and executes `blit` onto `canvas[data-doom-canvas]`.

## 5. Core Data Models, Schemas, and State

### Oracle `DOOM` Schema Entities

| Table | Observed Columns & Types | Purpose & Invariants |
| :--- | :--- | :--- |
| `doom_match` | `match_id VARCHAR2(32)`, `match_state`, `game_mode`, `skill`, `episode`, `map`, `max_players`, `membership_epoch`, `generation`, `current_tic`, `host_capability_salt RAW`, `host_capability_hash VARCHAR2(64)`, `join_capability_salt RAW`, `join_capability_hash VARCHAR2(64)`, `created_at`, `started_at`, `last_activity_at`, `expires_at` (`TIMESTAMP WITH TIME ZONE`) | Authoritative match header; telemetry exposes anonymized `match_ref = substr(lower(standard_hash(match_id,'SHA256')),1,12)` (`scripts/multiplayer-status.sql`, `tests/verify-mle-live-frame-dpv2.sql`) |
| `doom_match_member` | `match_id`, `player_slot` (`0`-based), `member_state` (`ACTIVE`, `LEFT`), `membership_epoch`, `generation`, `capability_epoch`, `capability_salt RAW`, `capability_hash VARCHAR2(64)`, `display_name`, `joined_at`, `last_seen_at`, `ready_at` | Per-slot player membership and salted SHA-256 capability credentials (`tests/verify-mle-live-frame-dpv2.sql`) |
| `doom_match_worker_control` | `match_id`, `worker_mode`, `worker_status`, `generation` | Retained MLE worker supervision; `greatest(0, generation - 1)` tracks worker recoveries (`scripts/multiplayer-status.sql`) |
| `doom_match_input_event` | `match_id`, `player_slot` | Submitted client input revisions per player (`scripts/multiplayer-status.sql`) |
| `doom_match_command` | `match_id`, `player_slot`, `tic`, `command_source` | Applied per-tic commands; missing slots receive `NEUTRAL_%` fallback; `max(tic) - current_tic` yields `command_lead` (`scripts/multiplayer-status.sql`) |
| `doom_match_tic` | `match_id`, `tic`, `deadline_at`, `committed_at` | Per-tic commit telemetry; `percentile_cont(.95)` over `(committed_at - deadline_at)` in ms yields `tic_p95_ms` (`scripts/multiplayer-status.sql`) |
| `doom_match_frame` | `match_id`, `player_slot`, `response_bytes` | Served frame row counts and payload byte telemetry (`scripts/multiplayer-status.sql`) |
| `doom_match_checkpoint` | `match_id` | Authoritative state checkpoints written in-context for solo recovery (`README.md`, `scripts/multiplayer-status.sql`) |
| `DOOM_HOSTED_ASSET` | BLOB asset storage | Database-resident static client assets served by `doom.hosted.app` (`deploy/cloud/README.md`) |
| `doom_fire_frame_run` | `frame_no`, `run_no`, `start_offset`, `run_length`, `intensity` | 150-frame, 604,369-row bit-identical RLE PSX title fire computed by Oracle `MODEL` (`README.md`, `scripts/t9.1-export-fire.sql`) |

### Binary Wire Formats and Client Contracts

```ts
// DMD1 Authority Delta Envelope (RAW, verified 176 bytes with 32-byte command_vector + 25-byte audio_json)
// Bytes  1..4  : ASCII 'DMD1'
// Bytes  5..52 : tic, generation, membership_epoch, membership_bitmap, active_players, previous_chain_sha
// Bytes 53..84 : chain_sha = SHA256(payload[1..52] || payload[85..end]) (32 raw bytes)
// Bytes 85..N  : canonical_state_sha, command_vector, audio_json

// DPV2 Ring Source BLOB -> DPB2 Compressed Wire Batch (utl_compress / lz_uncompress)
// DPV2 Header (16 B): 'DPV2' (0x44505632) | uint32 start_epoch | uint32 frame_count | uint8 slot_mask | 3 zero B
// DPV2 Record  (8 B): uint32 tic | uint8 slot0_idx | uint8 slot1_idx | uint8 flags (0x01) | 0x00
// DPB2 Uncompressed : 8 + count * 64008 B
//   Header  (8 B)   : 'DPB2' (0x44504232) | uint32 count
//   Entry (64008 B) : 8-byte frame metadata + 64000 indexed pixels (frame k pixel 0 at 1-based offset 17 + k*64008)

type KeyboardLock = { lock(keyCodes?: string[]): Promise<void>; unlock(): void };
type MenuChoice<T> = { label: string; value: T | null };
type MenuPatchName = 'M_NGAME' | 'M_OPTION' | 'M_LOADG' | 'M_SAVEG' | 'M_RDTHIS' | 'M_QUITG' | string;
type Placement = readonly [MenuPatchName, number, number];
```

### State Invariants
- **Pixel ring capacity**: expanded from 64 to 128 confirmed framebuffer entries so managed-ORDS tail latencies cannot overwrite recent movement frames while earlier lighting frames remain displayed (`README.md`).
- **Cryptographic authority chain**: every `DMD1` record hashes over bytes `1..52` concatenated with bytes `85..end`, linking to `p_previous_chain_sha` (genesis 64 zero hex digits) and `p_canonical_state_sha` (`tests/verify-mle-authority-delta.sql`).
- **Capability scoping**: host, join, and player slots store salted SHA-256 digests (`capability_salt`, `capability_hash`) bound to `membership_epoch`, `generation`, and `capability_epoch`.
- **Session lifecycle**: refreshes may resume the confirmed `DMD1` chain; host disconnect or abandonment passes through a short disconnect grace period before releasing the retained MLE slot (`README.md`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### HTTP and ORDS AutoREST Surface

| Endpoint Example URL | Method | Consumer & Semantics |
| :--- | :--- | :--- |
| `https://adb.example.oraclecloudapps.com/ords/doom/doom_api` | `GET`, `POST` | Cloud AutoREST game API generated from `DOOM` schema (`deploy/cloud/README.md`) |
| `https://adb.example.oraclecloudapps.com/ords/doom/app/` | `GET` | Cloud static client served from `DOOM_HOSTED_ASSET` via `doom.hosted.app` (`deploy/cloud/README.md`) |
| `https://G53C2244DAB9063-DOOMDB.adb.us-ashburn-1.oraclecloudapps.com/ords/doom/app/` | `GET` | Public Oracle Autonomous Database Always Free live demo (`README.md`) |
| `http://ords:8080/ords/doom` | `GET`, `POST` | Local ORDS AutoREST base (`DOOM_API_BASE_URL` in `evaluator/compose.evaluator.yaml`) |
| `http://127.0.0.1:8080/health.txt` | `GET` | Container liveness probe verified by `compose.yaml` and `deploy/local/t10.3/compose.yaml` |

Client API module functions imported by `client/src/main.ts` implement: `getAsset(name)` (fetches `PLAYPAL`, `TITLEPIC`, and `MenuPatchName` assets), `newGame(...)` (provisions match and slot capabilities), `step(...)` and `submitStep(...)` (posts JSON `Command` revisions, including fused camera-change input-plus-exact-pixel exchange), and `pollFrame(...)` (retrieves compressed `DPB2` batches).

Cloud HTTP probes (`scripts/t11.1-cloud-api.mjs`, `scripts/t11.2-verify-live-headers.mjs`, `scripts/t11.2-verify-not-modified.mjs`, `scripts/t11.2-build-client.mjs`) enforce:
- Strict same-origin resolution (`url.origin === origin`) and `redirect: 'manual'` with `Location === null` (`request`).
- Exact status validation modes `'ok'` (`2xx`), `'4xx'` (`400`–`499`), or explicit code including `304 Not Modified`.
- Normalized Content-Type comparison (`normalizeContentType`: lowercase, semicolon-split, trimmed).
- Content-addressed hosted asset filenames matching `[.-]([0-9a-f]{8,64}).(js|bin|css|png|ico|svg|webmanifest)` (`addressed`), with tab and newline rejection in loader manifests (`clean`).

```text
# Wire Media Types & Audio Payload Contract (client/src/main.ts, scripts/t11.1-cloud-api.mjs, scripts/capture-readme-video.mjs)
TITLEPIC mediaType : application/x-doom-indexed  (exact 64000 bytes after decodeBytes)
Menu patch type    : application/x-doom-patch    (decoded via decodePatch)
API JSON accept    : application/json
VP9 capture mime   : video/webm;codecs=vp9       (12000000 bps)
DMD1 audio JSON    : [[1,0,"DSPISTOL",127,128]]  ([tic, slot, lump, volume, sep])
```

### PLSQL Transport and Authority Interfaces

| Package Routine | Signature | Behavior |
| :--- | :--- | :--- |
| `doom_mle_authority_delta.encode` | `(p_tic, p_generation, p_membership_epoch, p_membership_bitmap, p_active_players, p_previous_chain_sha, p_canonical_state_sha, p_command_vector, p_audio_json) return raw` | Encodes 176-byte+ `DMD1` envelope with embedded SHA-256 chain digest (`tests/verify-mle-authority-delta.sql`) |
| `doom_mle_live_frame_transport.initialize_ring` | `(p_match_id, p_max_players, p_epoch, p_generation)` | Initializes per-match 128-slot pixel ring state (`tests/verify-mle-live-frame-dpv2.sql`) |
| `doom_mle_live_frame_transport.poll_batch` | `(p_match_id, p_slot, p_epoch, p_generation, p_after_tic, p_max_frames, out_count, out_first, out_last, out_blob)` | Extracts frontier frames strictly after `p_after_tic` up to `p_max_frames`, packs `DPB2`, and compresses via `utl_compress` (`tests/verify-mle-live-frame-dpv2.sql`) |

### CLI and Automation Commands

| Command | Input & Output Contract | Exit & Enforcement |
| :--- | :--- | :--- |
| `npm run verify:env` | Validates local Node, Docker, and tooling environment (`package.json`) | Non-zero on missing prerequisites |
| `node scripts/run-performance-optimization.mjs` | Reads T12.2 capture plan + baseline evidence (`assertCapturePlan`, `publish`); writes atomic redacted SHA-256 artifacts (`writeArtifact`, `sampleArtifact`) | Requires `T122_LIVE_CONFIRMED=YES`; fails on synthetic flag, clock mismatch, or redaction hit |
| `node scripts/t10.3-inspect.mjs` | Validates `docker inspect` JSON of `db` and `evaluator` (`inspect`, `synthetic`) | Fails if `db` deviates from 2 CPUs and 2 GiB or evaluator drops hardening |
| `node scripts/t10.3-extract-record.mjs` | Parses stdout for exactly one `T103_RUN_RECORD {...}` JSON line (`extract`) | Fails on failure, timeout, bail-out, skip, not-run, or unfinished tokens |
| `node scripts/build-decps-lifecycle-manifest.mjs`, `scripts/set-decps-deployment-state.mjs`, `scripts/build-mle-dashboard-status.mjs` | Validates ordered evidence markers (`assertOrdered`, `exactLineOccurrences`, `hasPassToken`) and `PMLE_DECPS_DEPLOY_CAPACITY` (`finalCapacityEvidence`) | Fails on path escape (`repositoryRelative`), missing markers, or state drift |
| SQL*Plus on `scripts/multiplayer-status.sql` | Prints `MULTIPLAYER_LIFECYCLE`, `MULTIPLAYER_ACTIVE`, and `MULTIPLAYER_ACTIVE_PLAYERS` reports | `whenever sqlerror exit failure rollback` |
| SQL*Plus on `scripts/t9.1-export-fire.sql` | Streams pipe-delimited `frame_no\|start_offset\|run_length\|intensity` rows from `doom_fire_frame_run` | Deterministic ordered export across all 150 frames |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Authoritative Tic Cadence, Camera-Aware Scheduling, and Lane Arbitration
1. **Warm slot readiness**: retained MLE session slots prewarm 96 representative moving and firing frames before entering `READY`, compiling JIT paths for portals, weapons, and sprites before live player input arrives (`README.md`).
2. **Temporal rasterization (`EPT1`)**: normal steady-state progression produces 3-tic frame groups—two temporal phases (`phase 1` interleaving previous, current, previous pixels at offsets 0, 1, 2; `phase 2` interleaving current, current, previous) followed by an exact MLE raster (`current, current, current`) (`tests/verify-mle-live-frame-dpv2.sql`).
3. **Solo camera-aware endpoint preemption**: when a solo control revision changes camera or movement, the coordinator shifts the next already-budgeted exact MLE raster endpoint directly to that revision's authoritative effective tic and delivers it in one fused input-plus-exact-pixel exchange. The browser seeks directly to that exact effective frame instead of displaying superseded confirmed history (lowering clean direction-change p50 and p95 latency from 201.4 and 230.8 ms to 177.9 and 219.1 ms). Fire-only revisions retain the normal 3-tic temporal path.
4. **Multiplayer phase staggering**: two-independent-POV matches leave solo preemption untouched and stagger exact-raster phases across player slots to sustain above 20 FPS average on 1 ECPU.
5. **Read-only lane yield**: when new user input is ready to transmit, the client gives an in-flight read-only `pollFrame` request at most `75 ms` to finish before acquiring the next Free-tier API lane, avoiding both lane contention and ORDS request-abort cancellation backlogs.
6. **In-authority solo checkpointing**: solo checkpoints execute directly inside the retained authority context, eliminating the earlier 13.2-second standby replay and capping clean-run maximum canvas gaps at 393 ms and 275 ms.

### 7.2 `DMD1` Chain Encoding and `DPV2` to `DPB2` Frame Extraction

```sql
-- Authoritative DMD1 encoding and DPB2 frontier extraction (pseudocode matching tests)
function encode_dmd1(tic, gen, epoch, bitmap, active, prev_sha, state_sha, cmd_vec, audio_json):
  prefix := ascii('DMD1') || pack_meta(tic, gen, epoch, bitmap, active, prev_sha) -- 52 bytes
  suffix := pack_state(state_sha, cmd_vec, audio_json)
  chain_sha := sha256(prefix || suffix)                                           -- 32 bytes
  return prefix || chain_sha || suffix                                            -- bytes 53..84 = chain_sha

function poll_batch(match_id, slot, epoch, gen, after_tic, max_frames):
  validate_ring_epoch(match_id, epoch, gen)
  frames := ring_select(match_id, slot, tic > after_tic, limit => max_frames)
  -- For EPT1 temporal windows (tics 2, 3, 4), materialize phase1=(prev,cur,prev),
  -- phase2=(cur,cur,prev), exact=(cur,cur,cur) into 64000-byte indexed buffers
  raw_blob := ascii('DPB2') || be_uint32(frames.count)
  for each f in frames:
    raw_blob.append(f.header_8b || f.pixels_64000b)
  return (frames.count, frames.first_tic, frames.last_tic, lz_compress(raw_blob))
```

### 7.3 Browser Bootstrap, Native WAD Menus, and Input Lock (`client/src/main.ts`)
- **Responsive layout**: `stylesheet()` locks the viewport to black with `touch-action: none` and scales `canvas[data-doom-canvas]` to `width: min(100vw, 160vh)` with `image-rendering: pixelated` and `crisp-edges`.
- **Native menu rendering**: `paintNativeMenu(base, palette, patches, placements)` copies the `64,000`-byte base indexed frame, overlays every `[MenuPatchName, x, y]` with `drawPatch(frame, menuPatch(patches, name), x, y)`, converts to RGBA with `applyPalette`, and calls `blit`. `chooseMenu` manages keyboard and pointer hover selection plus animated skull cursor frames.
- **Portable pointer and keyboard capture**: `capturePointer()` calls standard relative `canvas.requestPointerLock()` directly (never attempting optional raw input first, because declining raw mode consumes the single trusted activation gesture). `enterFullscreen()` invokes `shell.requestFullscreen({navigationUI: 'hide'})` and calls `keyboard.lock` for movement, action, and utility keys (`KeyW`, `KeyA`, `KeyS`, `KeyD`, `KeyF`, arrow keys, `ControlLeft`, `ControlRight`, `Space`, `Tab`, `KeyM`, `KeyP`, `KeyV`, `Enter`), deliberately leaving `Escape` browser-owned so one press releases lock or fullscreen while `Tab` opens Doom's in-game menu.
- **Touch controls**: `controls()` renders 10 accessible buttons (`▲`, `▼`, `↶`, `↷`, `●`, `◆`, `⌖`, `☰`, `Ⅱ`, `♪`) mapped to `ControlName`.

### 7.4 Differential Verification, Replay Routes, and Governance
- **Deterministic replay generation (`scripts/t8.1-build-replay-route.mjs`, `artifacts/p13.3-coop-e1m1-route.json`)**: `go(p_count, p_patch)` appends `p_count` sequential tic command records merged over a zero-command baseline; `run(command, args, input, maxBuffer)` executes synchronous subprocesses and aborts immediately on non-zero exit status.
- **Evidence integrity (`scripts/build-decps-lifecycle-manifest.mjs`, `scripts/set-decps-deployment-state.mjs`, `scripts/build-mle-dashboard-status.mjs`, `scripts/run-performance-optimization.mjs`)**:
  - `repositoryRelative(value, label)` rejects empty strings, null bytes, CR, LF, absolute paths, `..` traversal segments, and normalized paths escaping the repository root.
  - `assertOrdered(text, markers, label)` guarantees strictly increasing marker offsets without omission or reordering; `exactLineOccurrences` and `hasPassToken` verify exact line presence and `PASS` tokens.
  - `finalCapacityEvidence` parses the final `PMLE_DECPS_DEPLOY_CAPACITY|(HELD_CLOSED|UNPROVEN)|reason=([a-z0-9_]+)` line and asserts equality with dashboard `interventionReason`.
  - T12.2 `assertCapturePlan(plan)` enforces `schema === 1`, `synthetic === false`, 300 replay frames (`warmFrames: 30`, `measuredFrames: 270`), `owner === 'independent evaluator'`, `clock === 'external monotonic'`, positive duration, and at least 2 attempts; `writeArtifact` scans for leaked secrets (`scanRedacted`) and writes atomically (`atomicWrite`).
- **Mutation-kill protocol (`evaluator/README.md`)**: runs in isolated temporary copies; a mutation is killed only when baseline and health checks pass, the mutation patch applies, the build and deploy probe succeeds, and the named semantic assertion fails with the expected reason. Two foundation canaries verify both killed and surviving branches alongside 20 task-gated production mutations.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Environment Variables and Secrets

| Variable | Default & Source | Role |
| :--- | :--- | :--- |
| `DOOMDB_ORACLE_IMAGE` | Oracle Free `23.26.2-full` digest (`compose.yaml`, `deploy/local/t10.3/compose.yaml`) | Pinned local Oracle Database container image |
| `DOOMDB_ORDS_IMAGE` | ORDS `26.2.0` digest (`compose.yaml`, `deploy/local/t10.3/compose.yaml`) | Pinned ORDS container image |
| `DOOMDB_PLAYWRIGHT_IMAGE` | Playwright `v1.61.0-noble` digest (`deploy/local/t10.3/compose.yaml`) | Pinned evaluator browser container image |
| `DOOMDB_DB_PORT`, `DOOMDB_HTTP_PORT` | `1521`, `8080` (`compose.yaml`) | Host port mappings for Oracle TNS and ORDS HTTP |
| `DOOMDB_ORACLE_PASSWORD_FILE`, `DOOMDB_APP_PASSWORD_FILE` | Docker secret files (`compose.yaml`) | Supplies `oracle_password` and `doom_password` secrets |
| `APP_USER`, `DBHOST`, `DBPORT`, `DBSERVICENAME`, `DB_WAIT_RETRY` | `DOOM`, `db`, `1521`, `FREEPDB1`, `60` (`compose.yaml`) | Database user and ORDS connection bootstrap parameters |
| `DOOM_API_BASE_URL`, `DOOM_HELD_BACK_DIR`, `DOOMDB_EVALUATOR_CONTAINER` | `http://ords:8080/ords/doom`, read-only seed mount, `1` (`evaluator/compose.evaluator.yaml`, `deploy/local/t10.3/compose.yaml`) | Evaluator API target, held-back regular-JSON seed root, and container flag |
| `T122_LIVE_CONFIRMED` | Required `YES` (`scripts/run-performance-optimization.mjs`) | Explicit opt-in gate required to publish live T12.2 performance evidence |

### Error Taxonomy and Failure Modes
- **PLSQL verification errors**: `-20797` (`DMD1` envelope length, magic, or chain SHA mismatch in `tests/verify-mle-authority-delta.sql`); `-20998` (`DPV2` frontier extraction mismatch), `-20997` (`DPV2` authenticated pixel mismatch), and `-20995` (native `EPT1` temporal materialization mismatch in `tests/verify-mle-live-frame-dpv2.sql`).
- **Client runtime errors (`client/src/main.ts`)**: `TypeError` on invalid `TITLEPIC` or menu patch media types or dimensions; non-fatal `audio.enable()` errors logged to console; pointer lock failures recorded on `shell.dataset.pointerError`; fatal runtime disconnects enter `armRestart(message)` (interactive click or `R` reload).
- **Gate and pipeline failures**: fail-closed assertions on HTTP redirects (`Location !== null`), unexpected status classes (`scripts/t11.1-cloud-api.mjs`), unredacted cloud strings (`scripts/redact-cloud-output.mjs`, `scanRedacted`), invalid integer or decimal telemetry (`integer`, `decimal` in `scripts/t11.2-verify-runtime-postflight.mjs`), and malformed `T111_SEED` rows (`parseSeeds` in `scripts/t11.1-build-evidence.mjs`).

### Edge Cases and Operational Constraints
- **Oracle JVM JIT shared memory (`compose.yaml`)**: Docker's default 64 MiB non-executable shared memory breaks `java_jit_enabled=TRUE`; `compose.yaml` mounts a `256m` executable (`rw`, `exec`, `suid`, mode `1777`) shared-memory tmpfs, adds `SYS_NICE` (preventing `ORA-00800` on VKTM and LGWR), pins `cpuset: "0,1"`, and allocates `mem_limit: 4g` so the 1 GiB SGA plus retained OJVM asset packs and JIT cache do not OOM-kill shadow processes during the 300-frame parity gate.
- **Always Free stalls and idle pauses (`README.md`)**: Autonomous Database Always Free may stop after idle periods (requiring retry after resume) and can exhibit rare multi-second `MLE_FRAME` venue stalls (4.594 s observed) that fail clean gates rather than being masked by client extrapolation.
- **Static-canvas video recording (`scripts/capture-readme-video.mjs`)**: `canvas.captureStream()` emits no frames while pixels remain static, so `startRecorder` periodically nudges repaints during held title shots and `stopRecorder` collects VP9 chunks as base64 along with frame presentation spans.
- **Evaluator hardening (`evaluator/compose.evaluator.yaml`, `deploy/local/t10.3/compose.yaml`, `scripts/t10.3-inspect.mjs`)**: read-only root filesystem, `user: "1000:1000"`, `cap_drop: ["ALL"]`, `no-new-privileges:true`, `init: true`, `pids_limit: 512`, `256m` `noexec` scratch tmpfs, no Docker socket or host PID namespace, and held-back loader limited strictly to regular JSON files.

### Deployment Topologies
- **Local development (`compose.yaml`, `deploy/local/README.md`)**: two-service Docker Compose stack with persistent `oracle-data` and `ords-config` volumes.
- **Cloud production (`deploy/cloud/README.md`)**: OCI Autonomous AI Transaction Processing Always Free (`us-ashburn-1`) provisioned via OCI CLI, exposing managed ORDS alias `doom` for both `doom_api` AutoREST and `doom.hosted.app` serving `DOOM_HOSTED_ASSET` BLOBs.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
1. **Install dependencies and verify host environment**:
   ```sh
   npm ci --ignore-scripts --no-audit --no-fund
   npm run verify:env
   npx tsc -p client/tsconfig.json
   ```
2. **Provision local stack (`compose.yaml`)**: create local secret files referenced by `DOOMDB_ORACLE_PASSWORD_FILE` and `DOOMDB_APP_PASSWORD_FILE`, then launch:
   ```sh
   docker compose -f compose.yaml up -d
   ```
   Wait until `GET http://127.0.0.1:8080/health.txt` succeeds.
3. **Run SQL verification and observability suites** against the `DOOM` schema via SQL*Plus: execute `tests/verify-mle-authority-delta.sql`, `tests/verify-mle-live-frame-dpv2.sql`, `tests/verify-mle-warm-lifecycle.sql`, `tests/verify-mle-match-worker-cutover.sql`, `tests/verify-mle-transition-transport.sql`, the `tests/verify-p13.*` multiplayer suite, the `tests/verify-t5.*` through `tests/verify-t8.3-live.sql` physics and history suite, and `scripts/multiplayer-status.sql`.
4. **Run isolated evaluator and cloud verification scripts**:
   ```sh
   docker compose -f deploy/local/t10.3/compose.yaml up --build
   node scripts/t10.3-inspect.mjs
   node scripts/t11.2-build-client.mjs
   ```
   Cloud gates invoke `scripts/t11.1-cloud-api.mjs`, `scripts/t11.1-build-evidence.mjs`, `scripts/t11.2-verify-live-headers.mjs`, `scripts/t11.2-verify-not-modified.mjs`, `scripts/t11.2-verify-database-inventory.mjs`, `scripts/t11.2-verify-runtime-postflight.mjs`, `scripts/t11.2-build-hosted-evidence.mjs`, `scripts/build-t11.2-completion-ledger.mjs`, and (with `T122_LIVE_CONFIRMED=YES`) `scripts/run-performance-optimization.mjs`.

### Ordered Reimplementation Steps
1. **Provision database schema and capability auth**: create `doom_match`, `doom_match_member`, `doom_match_worker_control`, `doom_match_input_event`, `doom_match_command`, `doom_match_tic`, `doom_match_frame`, `doom_match_checkpoint`, `DOOM_HOSTED_ASSET`, and `doom_fire_frame_run` with salted SHA-256 capability verification.
2. **Build TeaVM Mocha Doom MLE authority**: compile pinned Mocha Doom to JavaScript for Oracle MLE, expose deterministic tic advancement producing canonical state hashes, audio JSON arrays, and `320x200` 8-bit indexed framebuffers, and prewarm 96 moving and firing frames before `READY`.
3. **Implement `DMD1` chain and `DPV2` / `DPB2` / `EPT1` transport**: build `doom_mle_authority_delta.encode` and `doom_mle_live_frame_transport` (`initialize_ring`, 128-entry ring, `EPT1` 3-tic temporal materialization, solo camera-change exact-endpoint preemption, two-POV staggered phases, and `utl_compress`-packed `poll_batch`).
4. **Expose single-origin ORDS surface**: map `DOOM` schema APIs under `doom_api` AutoREST and serve content-addressed client assets from `DOOM_HOSTED_ASSET` via `doom.hosted.app` with `ETag` `304` and strict no-redirect headers.
5. **Implement zero-authority browser client**: recreate `client/src/main.ts` (`boot`, `awaitStart`, `loadMenuPatches`, `chooseMenu`, `chooseSkill`, `paintNativeMenu`, `controls`, `capturePointer`, `enterFullscreen`, `armRestart`), plus supporting codec, palette, patch, audio, canvas, input, presentation-state, and ORDS API modules enforcing the 75 ms read-only lane yield and direct solo effective-frame seek.
6. **Add multiplayer lifecycle and retention**: implement neutral command fallback (`NEUTRAL_%`), active leave and rejoin epochs, deathmatch lifecycle, in-authority solo checkpoints, disconnect grace period, and session cleanup.
7. **Wire differential oracle and fire generator**: implement the pure SQL and PLSQL referee (`MATCH_RECOGNIZE` RLE spans, `MODEL` 150-frame fire into `doom_fire_frame_run`) and local OJVM differential oracle verifying every tic of the 13,272-tic E1M1 ledger.
8. **Enforce isolated evaluator and release gates**: deploy the hardened read-only evaluator container (`evaluator/compose.evaluator.yaml`, `deploy/local/t10.3/compose.yaml`), mutation-kill tests, redaction checks, and T11 and T12 evidence publishers.

### Grounded Source Provenance

- **Manifests & Docs**: `README.md`, `package.json`, `client/tsconfig.json`, `compose.yaml`, `deploy/cloud/README.md`, `deploy/local/README.md`, `deploy/local/t10.3/Dockerfile`, `deploy/local/t10.3/compose.yaml`, `evaluator/README.md`, `evaluator/Dockerfile`, `evaluator/compose.evaluator.yaml`, `evaluator/audit-policy.json`, `artifacts/p13.3-coop-e1m1-route.json`, and task READMEs `evaluator/t2.2/README.md` through `evaluator/t12.2/README.md`.
- **Client Entry Points & Symbols**: `client/src/main.ts`, `client/staging/main.js` — `stylesheet`, `controls`, `capturePointer`, `KeyboardLock`, `enterFullscreen`, `armRestart`, `trace`, `awaitStart`, `MenuChoice`, `chooseMenu`, `MenuPatchName`, `loadMenuPatches`, `menuPatch`, `Placement`, `paintNativeMenu`, `chooseSkill`, `boot` (importing `newGame`, `pollFrame`, `step`, `submitStep`, `getAsset`, `AudioPresenter`, `createDoomCanvas`, `blit`, `decodeBytes`, `decodePayload`, `bindInput`, `ControlName`, `applyPalette`, `createPalette`, `decodePatch`, `drawPatch`, `DoomPatch`, `PresentationState`).
- **Automation Scripts & Symbols**: `scripts/build-decps-lifecycle-manifest.mjs` (`exactLineOccurrences`, `hasPassToken`, `assertOrdered`, `repositoryRelative`), `scripts/build-mle-dashboard-status.mjs` (`finalCapacityEvidence`, `read`, `contains`), `scripts/capture-readme-video.mjs` (`startRecorder`, `stopRecorder`), `scripts/capture-t5.3-review.mjs` and `scripts/capture-t5.4-review.mjs` (`sql`), `scripts/run-performance-optimization.mjs` (`hex`, `resolvedFrom`, `readJson`, `readBytes`, `writeArtifact`, `sampleArtifact`, `assertCapturePlan`, `publish`), `scripts/set-decps-deployment-state.mjs` (`readEvidence`, `committed`), `scripts/t10.3-extract-record.mjs` (`extract`), `scripts/t10.3-inspect.mjs` (`inspect`, `synthetic`), `scripts/t11.1-build-evidence.mjs` (`sha`, `parseSeeds`, `obs`), `scripts/t11.1-cloud-api.mjs` (`remember`, `request`, `value`, `jsonBody`), `scripts/t11.2-build-client.mjs` (`addressed`, `clean`), `scripts/t11.2-build-hosted-evidence.mjs` (`json`, `walk`), `scripts/t11.2-verify-live-headers.mjs` (`normalizeContentType`), `scripts/t11.2-verify-runtime-postflight.mjs` (`integer`, `decimal`), `scripts/t8.1-build-replay-route.mjs` (`run`, `go`), `scripts/t8.1-capture-exit.mjs` (`run`), plus `scripts/build-review-frame.mjs`, `scripts/build-review-r2-frame.mjs`, `scripts/build-review-rays.mjs`, `scripts/build-t11.2-completion-ledger.mjs`, `scripts/redact-cloud-output.mjs`, `scripts/require-db-record.mjs`, `scripts/t11.1-deployment-manifest.mjs`, `scripts/t11.2-verify-database-inventory.mjs`, `scripts/t11.2-verify-not-modified.mjs`, `scripts/t8.1-build-live-probe.mjs`, `scripts/t8.1-build-presentation-view.mjs`.
- **SQL Schemas & Verification Suites**: `scripts/multiplayer-status.sql`, `scripts/t9.1-export-fire.sql`, `tests/verify-mle-authority-delta.sql`, `tests/verify-mle-live-frame-dpv2.sql`, `tests/verify-mle-match-worker-cutover.sql`, `tests/verify-mle-transition-transport.sql`, `tests/verify-mle-warm-lifecycle.sql`, `tests/verify-p13.0-multiplayer-probe.sql`, `tests/verify-p13.1-multiplayer-api.sql`, `tests/verify-p13.1-multiplayer-rate-limit.sql`, `tests/verify-p13.1-multiplayer-schema.sql`, `tests/verify-p13.2-active-leave.sql`, `tests/verify-p13.2-multiplayer-adapter.sql`, `tests/verify-p13.2-paced-input.sql`, `tests/verify-p13.2-retained-match-worker.sql`, `tests/verify-p13.4-deathmatch-lifecycle.sql`, `tests/verify-p13.4-deathmatch-probe.sql`, `tests/verify-p13.5-active-retention.sql`, `tests/verify-session-cleanup-live.sql`, `tests/verify-t5.1-dynamic.sql`, `tests/verify-t6.2-thin-door.sql`, `tests/verify-t6.3-lift-carry.sql`, `tests/verify-t7.1-history.sql`, `tests/verify-t7.2-branch-command-isolation.sql`, `tests/verify-t7.2-branch-event-isolation.sql`, `tests/verify-t7.2-history.sql`, `tests/verify-t7.2-mobj-integrity.sql`, `tests/verify-t7.2-runtime.sql`, `tests/verify-t7.2-survivability.sql`, `tests/verify-t7.3-history.sql`, and `tests/verify-t8.3-live.sql`.