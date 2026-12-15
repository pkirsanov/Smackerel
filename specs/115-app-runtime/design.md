# Design: 115 App Runtime

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-15 by `bubbles.design`, against the working tree at commit `d200fde5`
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §2 L3, §3 Phase 2, §7, §8, §9

**No source file was changed and no test was run by this pass.** Every code reference is a read of the working tree, cited `path:line`. Nothing here is execution evidence. Statements about wazero, QuickJS and other third-party tools come from general knowledge, not from this repository, and are labelled **UNVERIFIED** until the proof step confirms them against a pinned version. Decisions marked **PROPOSED** need an owner or peer to confirm. No earlier design.md exists, so nothing is superseded.

---

## Design Brief

### Current State

Card-rewards logic is hand-written Go in the core. The optimizer is a pure function `Optimize(query, cards, aliases, now)` (`internal/cardrewards/optimize.go:461`) with float64 rates (`internal/cardrewards/types.go:80`). Recommendations take `time.Now().UTC()` through an overridable field (`internal/cardrewards/recommend.go:26,37`). Scheduling is robfig/cron wired in `cmd/core/wiring_cardrewards_scheduler.go` and `internal/scheduler/cardrewards.go` (cron is `go.mod:18`). Extraction posts to a model sidecar over HTTP with a compiled JSON Schema check (`internal/cardrewards/extract.go:76-78,181,435`). There is no WebAssembly host: `go.mod` has no wazero, extism, goja or quickjs entry (checked 2026-12-15). The existing `internal/agent` package runs model-driven loops; it is a different thing and must not be reused or collided with (F-115-NAME-01).

### Target State

A Go package `internal/appruntime` that loads immutable, digest-identified app versions, runs their deterministic Functions inside a sandboxed WebAssembly engine, records every run in an append-only ledger, and can replay any run byte for byte. App code is TypeScript compiled at build time; the core never runs a build toolchain and never runs an agent. Render functions and action Functions are pure: snapshot and arguments in, data out.

### Patterns to Follow

- Cron scheduling through the existing `robfig/cron/v3` dependency (`go.mod:18`, `internal/scheduler/scheduler.go:11`).
- Schema validation with `jsonschema/v6` (`go.mod:19`) as `extract.go` does.
- Immutability by trigger (`067_synthesis_causal_event_truth.sql:450-466`) for the run ledger.
- A passthrough CLI case in `smackerel.sh` that execs into the core container (`smackerel.sh:858-873`, the `assistant)` case; `auth)` and `connector)` are siblings). The app CLI is `./smackerel.sh app ...` and nothing else (constitution Principle 7).
- Fail-loud SST config (`config.sh:1128`, `internal/config/cardrewards.go`).
- Injected clock so replay can control time (`recommend.go:37` shows the idea; the runtime makes it mandatory).

### Patterns to Avoid

- Calling `time.Now()` or generating randomness inside app logic (the optimizer takes `now` as an argument, which is the right shape).
- An agent loop in the runtime (spec 115 R-115-18). Nothing in `internal/agent` is imported.
- A build toolchain inside the core image. Build is a separate containerised step.
- Hard-coded paths or hostnames for the app repository. The location is an SST value.
- Treating a terminal confirmation as authority (see Promotion).

### Resolved Decisions

D-115-1 to D-115-10 below. Summary: wazero called directly; fresh module instance per Run; JSON in, JSON out through a three-function export ABI; import allowlist of named host functions only; promoted versions stored as digest-addressed bundles in PostgreSQL; build outside the core; run ledger is append-only and sufficient for replay; variant writes are data in the ledger, never records; action Functions return a write set that spec 116 commits.

### Open Questions

The TypeScript-to-wasm toolchain is unproven (the proof step decides it). Owner items: model extractor under "no agent" (F-115-EXTRACT-01), promotion authority before the queue exists, and the proof pass budget. See [Open Decisions](#open-decisions).

---

## Verified Starting Facts

| Claim | Evidence |
|---|---|
| No wasm engine in `go.mod` | `grep wazero go.mod` empty; `go.mod` requires list at lines 5-29 has none |
| Optimizer is pure and takes `now` | `internal/cardrewards/optimize.go:461`; tie-break is a stable sort ending on `UserCard.ID` (`:476-495`) |
| Optimizer uses float64 rates and string formatting | `types.go:80`; `optimize.go:441` (`formatRate`) |
| Extraction is an HTTP call with a schema check | `extract.go:402,435,181` |
| Cron dependency present | `go.mod:18` |
| CLI pattern to extend | `smackerel.sh:858-873` |
| HTTP server write timeout is long (4200 s) | `cmd/core/main.go:514` |
| No package named `appruntime`, `apps`, `approvals`, `shell` | `ls internal` |
| Node tooling already exists as a build-time tool | `web/pwa/package.json`, `web/pwa/playwright.config.ts` |
| Recorded card-rewards fixtures exist | `internal/cardrewards/testdata/ccmanager/*.json` (user-cards, user-offers, user-selections, rotating-categories, latest-report, monthly-recommendations) |

---

## Architecture

```text
 author side (outside the core)                    core (Go, internal/appruntime)
 ./smackerel.sh app build   ┐                      ┌───────────────────────────────────────────┐
   TS ──esbuild──► JS ──► engine module ──► bundle  │ VersionStore  (app_versions, digest-keyed)  │
 ./smackerel.sh app test    │  (container)          │ Engine        (wazero, fresh instance/Run) │
 ./smackerel.sh app promote ┘──► bundle + approval ─►│ HostFns       (clock, seed, extract, effect)│
                                                    │ Scheduler     (cron from live manifest)    │
 shell 116 ──► RenderFunction(snapshot) ───────────►│ Ledger        (app_runs, app_run_events)    │
 queue 116 ──► ActionFunction(args,snapshot) ──────►│ Replay        (recorded host calls)        │
                                                    └───────────────────────────────────────────┘
```

The runtime reads records only through a `SnapshotHandle` from spec 114. It writes nothing to the record store itself. Action Functions return a write set as data; spec 116's executor commits it (R-116-07).

## Capability Foundation

Triggers apply: a new reusable capability with six planned consumers (Direction §4).

**Contracts (foundation-owned):** `Bundle` (manifest, modules, schemas, tests, digest), `Function` ABI, `HostFunction` allowlist, `Run` record, `RunLedger` event kinds, `Trigger`, side-effect classes `none|self|outbound`.

**Foundation-owned policies:** P-FROZEN, P-NOAGENT, P-SANDBOX, P-REPLAY, P-EXTRACT, P-RECORD, P-CLASS, P-NOMODEL, P-GRANT, P-DATA (spec 115 §4.3).

**Extension points:** host functions (versioned set), extractor model classes, trigger kinds, effect kinds. A new app adds a bundle, not runtime code.

## Concrete Implementations

| Consumer | Layer on the foundation | Specified in |
|---|---|---|
| card-rewards optimizer, render, activation action | First bundle; the proof target | spec 117 design |
| Shell render calls and queue action calls | Callers of `RenderFunction` and `ActionFunction` | spec 116 design |

### Variation Axes

1. **Function kind:** pure calculation, render function, action function, extractor wrapper. Differs in input schema and allowed host functions.
2. **Trigger kind:** cron, event, on-demand (shell). Differs in who supplies the snapshot and clock.
3. **Side-effect class:** `none`, `self`, `outbound`. Differs in promotion approval and queue behaviour.
4. **Execution mode:** live, replay, variant. Differs in where host-call answers come from and where writes go.

---

## The Proof Step (gate before any other scope)

This is the first deliverable. It is the Direction §3 Phase 2 proof and the spec 115 R-115-20 measurement. Nothing else in this packet is planned past it.

**Question.** Can a TypeScript function, compiled to WebAssembly, run under wazero inside a Go process, with a measured cold start, and produce byte-identical output on replay?

**Subject.** The card-rewards optimizer: `Optimize` (`optimize.go:461`) and its helpers (`evaluateCard`, `offerActive`, `selectionActive`, `poolLimitCents`, canonicaliser) ported to TypeScript. Input: the recorded wallet and offers from `internal/cardrewards/testdata/ccmanager` plus fixed `now` values. Output: the `OptimizationResult` JSON.

**Steps (all PROPOSED; none has run).**

1. Add wazero to `go.mod` through the supply-chain locking process (F-115-SUPPLY-01): pinned version, checksum, image vulnerability review. Add a Go-only spike test, not wired into the core.
2. Build the TypeScript function to a wasm module with the candidate toolchain (below), in a container, by `./smackerel.sh`.
3. Run it under wazero with the import allowlist and per-Run instance. Measure:
   - **Cold start**: process start to first output, with no compilation cache, 30 fresh processes, record median and worst.
   - **Warm compile cache**: same with `wazero` compilation cache enabled (**UNVERIFIED**: cache API names).
   - **Per-Run time** on a warm engine: fresh instance each Run, 1000 Runs.
4. **Byte-identical replay**: run N times in one process, across two process starts, and on both host architectures the owner uses (the MacBook arm64 Docker and the Linux amd64 host). Compare output bytes and SHA-256. Include a case where the function reads the clock and the seed through recorded host functions.
5. **Parity**: compare the output to the Go `Optimize` on every recorded input. List each difference (expected risk: `formatRate` string formatting, `optimize.go:441`; float comparison and sort stability).
6. **Sandbox**: a function that tries a network or file operation must fail and be ledgered (SCN-115-006). A function that loops must be stopped by the time and memory limit (SCN-115-007).

**Pass criteria.** Byte-identical output in every case in step 4; zero parity differences, or each one explained and owner-accepted; sandbox and limit cases refused. **Cold-start threshold: owner decision.** PROPOSED starting point for the owner to accept or change: a card-wallet render plus optimize completes within 500 ms at the 95th percentile on the owner's host after the engine is warm, and within 3 s from a cold process. These numbers are a proposal, not a measurement and not derived from evidence.

**Fallback rule (Direction §8, copied, not changed).** If the failing part is the JavaScript engine (QuickJS), move more logic into Rust compiled to WebAssembly. If the failing part is the WebAssembly layer itself (host engine, replay, tooling), switch app logic to Starlark running in-process in Go. If the whole runtime is not working end to end in about 6 weeks, re-plan on Windmill rather than grow it (Direction §3 Phase 2 and §7). The proof records which part failed so the rule can be applied without argument.

**Failure is a valid outcome.** A failed proof is written to `report.md` with the numbers, and the fallback is routed. It is not hidden or re-scoped.

## Toolchain Candidates (D-115-2, UNVERIFIED)

| Option | How | Risk to check |
|---|---|---|
| A (primary, per Direction §8) | TypeScript type-checked and bundled to JavaScript (esbuild, **UNVERIFIED**), then run inside a QuickJS engine compiled to wasm (a Javy-style module, **UNVERIFIED**) with the bytecode or source embedded | Engine module needs WASI stdio imports; clock and random sources must be pinned; module size and cold start |
| B | AssemblyScript (a TypeScript-like language compiled ahead of time) | It is not TypeScript; reading shared types is lossy; needs owner acceptance as "TypeScript" |
| C | Rust to wasm | Direction reserves it for shared libraries and heavy apps; the author is Claude Code, so it is possible but off the stated default |

Option A is attempted first because Direction §8 names it. B and C appear only as the fallback path.

The build runs in a pinned container (Docker-first, Principle 6). Node is a build-time tool only and is never in the core runtime image. That Node tooling is acceptable build-time-only is a **PROPOSED** reading of Principle 2, which constrains the runtime and the ML sidecar (OD-115-3).

## Engine And ABI (D-115-1, D-115-3)

**Engine.** wazero called directly (pure Go, no cgo, so it fits the Go-first core image). Extism rejected for v1: it adds a plugin protocol and memory-copy layer that the replay and ledger needs would have to reach through, and I could not verify in this repository what it sits on. It can be revisited if the proof shows the direct route is costly.

**Instance model.** One fresh module instance per Run. No state survives between Runs (P-FROZEN, P-REPLAY). Compiled module is cached; instances are not.

**Limits.** Memory pages and wall-time per Run come from SST (`apps.run_memory_limit_pages`, `apps.run_wall_time_ms`; no code defaults). wazero exposes memory-limit and context-cancellation options (**UNVERIFIED**: exact option names for the pinned version); the proof confirms they stop a runaway without harming other Runs.

**Function ABI (PROPOSED, version `smk-abi/1`).** Each module exports:

```text
smk_alloc(len i32) -> ptr i32
smk_free(ptr i32, len i32)
smk_run(fn_id i32, in_ptr i32, in_len i32, out_ptr i32) -> status i32   // out_ptr receives (ptr,len) of the result
```

Input and output are canonical JSON bytes. The host copies bytes in and out, validates the input and the output against the Function's declared JSON Schemas, and frees. This mirrors the shape of the Ozhiva boundary (alloc, free, call) without depending on it.

**Import allowlist (P-SANDBOX, D-115-4).** Instantiation is refused if the module imports anything outside:

| Import | Behaviour |
|---|---|
| `smk.clock_now() -> i64` | Returns the Run's injected clock value; recorded |
| `smk.rand_seed() -> i64` | Returns the Run's seed; recorded |
| `smk.extract(name_ptr,name_len,in_ptr,in_len,out_ptr) -> i32` | Calls a declared extractor; recorded (see Extractors); absent from render and action Functions |
| `smk.effect(kind_ptr,kind_len,args_ptr,args_len) -> i32` | Records an effect request; never performs it |
| `wasi_snapshot_preview1` (only if the engine module needs it) | Restricted to in-memory stdin/stdout; clock and random return the recorded values; no file system, no sockets, no environment |

Anything else is a refusal at load, ledgered, naming the import. Whether the Option A engine module can run with only the restricted WASI set is part of the proof.

## Bundles, Versions And Storage (D-115-5, D-115-6)

**App source.** A directory in a git repository on the host (R-115-01). The repository location is an SST value `apps.repo_path` supplied by the deploy adapter; no path or hostname in this repository.

**Bundle.** `manifest.json`, wasm modules, JSON Schemas (collections, Function I/O, action arguments), tests, and a lock file. `version_digest = sha256` over a canonical archive of exactly those bytes. Changing any byte is a new digest (SCN-115-001).

**Manifest fields (PROPOSED shape).** `app_id`, `version`, `collections[]` with schema digests, `functions[]` (id, kind, input schema, output schema), `extractors[]`, `triggers[]`, `actions[]` (name, argument schema, `side_effect_class`, applying function), `grants[]`, `egress[]`, `tests[]`, `success_metric`. A manifest without `side_effect_class` on every action fails the check (SCN-115-003).

**Storage.** The core holds promoted bundles in PostgreSQL, not on a file path, so a restore from the spec 048 backup (`scripts/commands/backup.sh`) brings back every version needed for replay. PROPOSED tables (numbers assigned at delivery; spec 114 takes the next free number `068`):

```sql
CREATE TABLE app_versions (
  version_digest TEXT PRIMARY KEY CHECK (version_digest ~ '^sha256:[0-9a-f]{64}$'),
  app_id TEXT NOT NULL, commit_sha TEXT NOT NULL,
  manifest JSONB NOT NULL, bundle BYTEA NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('live','superseded','retired')),
  built_at TIMESTAMPTZ NOT NULL, promoted_at TIMESTAMPTZ, promotion_id TEXT
);
CREATE UNIQUE INDEX one_live_per_app ON app_versions (app_id) WHERE status = 'live';

CREATE TABLE app_promotions (          -- append-only; who approved what diff
  promotion_id TEXT PRIMARY KEY, app_id TEXT NOT NULL, version_digest TEXT NOT NULL,
  prior_digest TEXT, diff_digest TEXT NOT NULL, approved_grants JSONB NOT NULL,
  approved_egress JSONB NOT NULL, approver_class TEXT NOT NULL, approver_id TEXT NOT NULL,
  approved_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE app_runs (
  run_id TEXT PRIMARY KEY, app_id TEXT NOT NULL, version_digest TEXT NOT NULL,
  snapshot_id TEXT, trigger_kind TEXT NOT NULL, mode TEXT NOT NULL CHECK (mode IN ('live','replay','variant')),
  status TEXT NOT NULL CHECK (status IN ('queued','running','succeeded','failed','refused')),
  failure_code TEXT, started_at TIMESTAMPTZ, finished_at TIMESTAMPTZ,
  clock_value BIGINT NOT NULL, seed BIGINT NOT NULL,
  input_digest TEXT NOT NULL, output_digest TEXT, cold_start_ns BIGINT, run_ns BIGINT
);

CREATE TABLE app_run_events (          -- append-only, immutability trigger like 067:450-466
  run_id TEXT NOT NULL REFERENCES app_runs, seq INT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('host_call','extract_in','extract_out','effect_request','limit','refusal','variant_write','output')),
  payload JSONB NOT NULL, PRIMARY KEY (run_id, seq)
);
```

A bundle in `BYTEA` is bounded by SST `apps.max_bundle_bytes`. Large binary assets (app 6, Direction §4) are a later capability and are not designed here.

These tables are classed in the spec 111 manifest: `app_versions`, `app_promotions`, `app_runs` and `app_run_events` are `corpus` (the owner's history and replay need them); the manifest edit belongs to the delivery scope.

## Promotion (D-115-7, `F-115-PROMO-01`)

Promotion makes a build live. Steps: tests pass in the build container; manifest check passes (every action has a class; every import allowed; every grant and egress declared); the owner is shown the diff against the live version, requested grants, egress, and each action's class; on approval one `app_promotions` row is written and `app_versions.status` moves.

**Interim before spec 116's queue exists.** `./smackerel.sh app promote <app> <commit>` prints the diff and requires an interactive typed confirmation of the first 12 characters of the new digest. For apps with no `outbound` action only (spec 115 F-115-PROMO-01).

**Honest limit.** Claude Code and Hermes, the authors, can run `./smackerel.sh` too. A terminal prompt does not prove the owner answered it. Until promotion is a queued action decided in the shell (authenticated session plus mutation trust guard, spec 116), interim promotion is a convention, not an authority boundary. This is recorded as a risk. Mitigations proposed: the CLI refuses a non-TTY stdin; the promotion row records `approver_class = 'owner_terminal'`; spec 116 replaces this path with the queue. It is not claimed to stop an agent that drives a pseudo-terminal. Owner decision OD-115-2.

**Card-rewards promotion depends on the calendar effect class.** If the calendar write is `outbound` (F-117-CAL-01), interim promotion is not permitted by the spec's own rule, so card-rewards would wait for the queue or ship the effect disabled. Flagged in spec 117's design.

## Execution Flow

**Run (live).** `Runner.Run(version, function, snapshot, inputs, trigger)`:

1. Load the version; verify digest of the stored bundle. Refuse on mismatch.
2. Allocate `run_id`, `clock_value` (from the injected `Clock`), `seed`. Insert `app_runs` (status `running`).
3. Instantiate a fresh module with the import allowlist. Record `cold_start_ns` for the first instantiate of the process.
4. Validate input against the Function's input schema. Call `smk_run`. Each host call is answered and written to `app_run_events` before it returns to the module (P-RECORD).
5. Validate output against its schema. Write `output` event and `output_digest`. Status `succeeded`. Any violation is `failed` or `refused` with a named code; other Runs are unaffected.

**Replay.** Same version bytes, same snapshot identity (spec 114 `ReadSnapshot`), host calls answered from the recorded events in order. A host call that does not match the next recorded event fails the replay naming the first divergence. The model is never called; extractor output comes from `extract_out` events (R-115-12, SCN-115-004). If the snapshot was erased (spec 114) replay fails with the named reason and no substitution.

**Variant.** A branch is built into a bundle with `mode='variant'`, never `live`. It reads a real snapshot. Its write sets and effect requests are stored as `variant_write` and `effect_request` events and are never committed to records and never executed (SCN-115-013). Comparison with live is a diff of output bytes and write sets.

**Triggers.** At start-up the scheduler reads the manifest of every `live` version and registers its cron entries on the existing cron scheduler pattern (`internal/scheduler/scheduler.go`). Event triggers need an event source decision (NATS subjects exist, `go.mod:14`); the first proof needs cron and on-demand only, and the event source is OD-115-5. Triggers are configuration of the app, but an app version cannot start a trigger the owner did not approve at promotion.

**Wake agent.** An `agent.wake` effect request is recorded and a task row is queued for an external agent over MCP; the Run ends (SCN-115-012). The task table and its MCP surface are not designed here; spec 109 is read-only and app-scoped MCP writes are a later follow-up (Direction §3 Phase 1). Until that exists the effect is recorded and surfaced in the run ledger only. Flagged as OD-115-6.

## Extractors (D-115-8)

`smk.extract(name, input)` is the only host function that may reach a model. The runtime:

1. Looks up the declared extractor (input kind, output JSON Schema, model class, locality).
2. Refuses if the input artifact's sensitivity ceiling forbids the declared locality (spec 111 enforcement point; this spec consumes it).
3. Records `extract_in`. Calls the existing model path (today: HTTP to the ML sidecar, `extract.go:435`; the runtime reuses the gateway rather than adding a client). Local inference is the default; remote needs an audited grant (spec 115 §9).
4. Validates output with `jsonschema/v6`. A failure ends the Run `failed` with the errors in `extract_out`; no Function sees the output (SCN-115-008).
5. Records `extract_out` and returns only the validated value.

Observed text never reaches app code as a free string: the extractor's output schema is the only channel (P-EXTRACT, SCN-115-009). The schema-bound extractor call is a model call, not an agent loop. Whether the owner accepts that under "no agent" is open (F-115-EXTRACT-01). Render functions and action Functions have no `smk.extract` import, so they cannot reach a model at all (P-NOMODEL, R-115-17).

## Render And Action Functions (D-115-9, D-115-10)

**Render function.** `render(snapshot) -> { operations: [...] }`. Input is the records read at one snapshot plus the handle metadata. Output is bytes handed to the shell. The runtime validates structure only: it must be a JSON object with an `operations` array, within `apps.max_ops_bytes`, and each operation's `kind` must be in an allowlist supplied by spec 116 from the pinned Ozhiva release (a fixture before a release exists). Real validation of an operation's meaning is Ozhiva's core, which refuses malformed documents. This keeps R-115-19: the runtime never calls Ozhiva.

**Conflict with the spec text.** SCN-115-011 says "any HTML or script content is refused". An HTML string inside an Ozhiva text operation is inert text, because the DOM/SVG profile draws text, not markup (Ozhiva spec 030 FR-030-002 requires the kit not to evaluate surface-supplied script). Refusing every string containing `<` would break legitimate text such as "<$50". The design refuses unknown operation kinds and any non-JSON output, and treats string values as data. The analyst should confirm this reading (OD-115-4).

**Action function.** `apply(args, snapshot) -> { writes: [...], effects: [...] }`. It returns data only. Spec 116's executor checks the argument digest, runs this Function once, then commits `writes` through spec 114 as writer class `approved_proposal` inside one transaction with the receipt (P-ONCE). Effects requested by the Function go to the effect layer after approval; `outbound` effects wait in the queue.

## Naming (F-115-NAME-01)

Package `internal/appruntime`. Terms: `app`, `bundle`, `function`, `run`, `promotion`, `extractor`. Avoided because `internal/agent` owns them: `agent`, `scenario` (`internal/agent/bridge.go:24`), `tool`, `executor` (use `Runner`). CLI group `./smackerel.sh app`.

## Configuration (SST)

New `apps:` section in `config/smackerel.yaml`, projected by `scripts/commands/config.sh`, loaded fail-loud: `apps.repo_path`, `apps.run_memory_limit_pages`, `apps.run_wall_time_ms`, `apps.max_bundle_bytes`, `apps.max_ops_bytes`, `apps.build_image` (the pinned build container reference), `apps.compilation_cache_dir`. No value is set in this design; the proof and the first scope set them from measurement. No `${VAR:-x}` fallback (Gate G028, `config/smackerel.yaml:43-44`).

## Observability

Metrics with bounded labels: `apps_runs_total{outcome}` (`succeeded|failed|refused`), `apps_run_seconds`, `apps_cold_start_seconds`, `apps_limit_hits_total{limit}` (`memory|time`), `apps_refusals_total{reason}` (`import|schema|class|digest`). No app ids as label values beyond a closed registered set; no payloads. The ledger is the detailed record.

## Security

Default-deny sandbox; import allowlist; no network, file or environment from app code. Logs never carry run payloads or secrets (the ledger holds payloads under the same access as the database). Grants and egress are approved at promotion (P-GRANT). Bundle bytes are verified against their digest on every load. Supply chain: wazero and the build toolchain pinned and locked (F-115-SUPPLY-01).

No HTTP endpoints are added by this spec (shell and queue call the runtime in process), so there is no endpoint authorization matrix. CLI authority is the local operator, with the limit stated under Promotion.

## Failure Modes

| Failure | Behaviour |
|---|---|
| Bundle digest mismatch on load | Refuse; `refusal` event; app stays on its last good version |
| Module imports outside allowlist | Refuse at instantiate; name the import |
| Limit hit (time or memory) | Run `failed`, `limit` event naming which; engine instance discarded |
| Extractor output invalid | Run `failed` with errors recorded; no function sees it |
| Replay diverges | Fail naming the first divergent event; never "close enough" |
| Model gateway down | Runs without extractors are unaffected (P-NOMODEL); extractor Runs fail honestly |
| Engine panic | Recovered at the Runner boundary; Run `failed`; process continues |

## Testing And Validation Strategy

Categories from `state.json`: unit, integration, e2e-api, stress; all through `./smackerel.sh test ...`. Nothing below has run.

| Scenario | Test type | Location (proposed) | Assertion |
|---|---|---|---|
| SCN-115-014 (proof) | integration | `tests/integration/appruntime_proof_test.go` | Cold start recorded; output equals Go `Optimize` on every recorded input |
| SCN-115-004 | integration | `appruntime_replay_test.go` | Byte-identical output; model stub asserts zero calls |
| SCN-115-005 | unit + integration | `internal/appruntime/clock_test.go` | Live and replay read the same recorded clock |
| SCN-115-006 | integration | `appruntime_sandbox_test.go` | Network and file attempts fail; failure in ledger |
| SCN-115-007 | integration | same | Runaway ends `failed` naming the limit; a parallel Run is unaffected |
| SCN-115-001 | unit | `version_test.go` | Any file change yields a new digest; live version unchanged |
| SCN-115-002, A03 | unit | `promotion_test.go` | Grants, egress, classes listed; missing class refused; no approval refused |
| SCN-115-008, D02 | integration | `appruntime_extractor_test.go` | Invalid output reaches no Function; injected instruction text never leaves the schema fields |
| SCN-115-010 | integration | same as shell e2e (spec 116) | Render and action work with gateway stopped |
| SCN-115-011 | unit | `render_validate_test.go` | Unknown op kind refused; non-JSON refused; string values pass as data |
| SCN-115-012 | integration | `appruntime_wake_test.go` | Effect recorded, Run ends, no loop |
| SCN-115-013 | integration | `appruntime_variant_test.go` | Variant writes are ledger events; record counts unchanged |
| Cross-arch determinism | integration | proof, run on both architectures | Same output SHA-256 |
| Per-Run overhead | stress | `tests/stress/appruntime_test.go` | Measured and recorded |

Adversarial cases required: a module that imports an unlisted function; two concurrent Runs where one exhausts memory; a replay where the snapshot has been erased; a bundle whose stored bytes were altered.

## Complexity Tracking

| Deviation from simplest | Simpler alternative | Why rejected |
|---|---|---|
| WebAssembly engine plus a TypeScript toolchain | Starlark in Go; or keep apps as Go in the core | The owner chose TypeScript on wasm (Direction §8); Starlark is the named fallback if the proof fails. |
| Bundles stored in PostgreSQL | Files on a volume | Replay needs every historical version; the backup path already covers Postgres. |
| Fresh instance per Run | Reuse instances | Reuse would carry state and break replay. |
| Recorded host-call ledger | Re-run with fixed inputs only | Extractor and clock results are not reproducible otherwise (spec 115 P-REPLAY). |
| Run ledger as its own tables | Reuse `internal/agent` trace tables (`020_agent_traces.sql`) | Different lifecycle and the naming collision (F-115-NAME-01). |

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Windmill now | Direction §3 Phase 2 and §7 make it the re-plan target if the proof fails, not the starting point. |
| Extism | See Engine. |
| goja or another pure-Go JavaScript engine | Not WebAssembly; no sandbox boundary by construction; contradicts the owner's decision. Kept as an idea only if the whole WebAssembly layer fails, where Starlark is the stated fallback. |
| Run apps in the Python sidecar | Violates constitution Principle 2. |
| A model plans the run | Violates P-NOAGENT. |

## Open Decisions

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-115-1 | Cold-start thresholds | PROPOSED 500 ms warm p95, 3 s cold, no evidence | Owner |
| OD-115-2 | Interim promotion authority (terminal prompt is not a boundary) | Owner TTY confirmation, risk recorded, replaced by queue | Owner |
| OD-115-3 | Node as build-time-only tool is within Principle 2 | Yes, proposed | Owner |
| OD-115-4 | SCN-115-011 wording (HTML strings are inert text) | Refuse unknown op kinds, not strings | `bubbles.analyst` |
| OD-115-5 | Event trigger source (NATS subject vs none in v1) | Cron and on-demand only for v1 | `bubbles.plan` |
| OD-115-6 | Where a queued "wake agent" task lives and how an agent reads it | Ledger only until MCP writes exist | Owner, later spec |
| F-115-EXTRACT-01 | Model extractor acceptable under "no agent" | Allowed, never in render or action | Owner |
| F-115-SUPPLY-01 | Pin and review wazero, toolchain images | Required before the proof merges | `bubbles.devops` |
| F-115-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |

## Conflicts Found In spec.md

1. SCN-115-011 says HTML or script content is refused. As stated it cannot be implemented without rejecting ordinary text. See Render And Action Functions; reading proposed in OD-115-4.
2. F-115-PROMO-01 says interim promotion is allowed for apps with no `outbound` action. Card-rewards' calendar effect class is undecided (spec 117 F-117-CAL-01), so the v1 app may not qualify.
3. Spec 115 section 11 says the interim surface-operation stub is "owned by 116"; this design needs only an allowlist of operation kinds from 116 and no Ozhiva call from 115, which is consistent but means 116 must publish that allowlist fixture first.
4. UC-115-002 says "owner approves". The spec offers no way for the runtime to tell an owner from an agent at a terminal. Stated, not fixed.

## Scope Order (input to `bubbles.plan`)

1. **Proof step** (Go spike plus TS build) with report; gate for everything else. 2. Bundle, manifest check, `app_versions`, digest verification. 3. Engine, ABI, import allowlist, limits, ledger. 4. Replay. 5. Promotion CLI (interim). 6. Extractors with recorded I/O. 7. Triggers. 8. Variants. 9. Render and action contracts for spec 116. Scopes 1 to 9 need no Ozhiva release and no owner inputs beyond OD-115-1.
