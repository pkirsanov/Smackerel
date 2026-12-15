# Scopes: 115 App Runtime

> **Packet status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed; owned by `bubbles.train`)
> **Owner of this artifact:** `bubbles.plan` · **Authored:** 2026-12-15 (planning only; no source, test or config file was changed)
> **Inputs read:** [spec.md](spec.md) (`bubbles.analyst`), [design.md](design.md) (`bubbles.design`, pass of 2026-12-15 at commit `d200fde5`), `state.json`.

## What This File Is, And Is Not

This plan converts [spec.md](spec.md) and [design.md](design.md) into ten scopes for the app runtime. The first scope is the proof step the design makes a gate: nothing else is planned past it. Scopes 01 to 05 and 07 to 09 need no owner input beyond the proof thresholds, no Ozhiva release, no browser auth and no spec 111. Scope 06 waits on an owner confirmation, scope 10 on spec 111. The runtime never renders and never calls Ozhiva; rendering is spec 116.

Every Definition-of-Done item below is **unchecked**. No scope has started. No evidence block exists because no scope has run. Every path in a Test Plan row is a **proposed** location taken from `design.md` or derived from repository conventions; **no listed test file exists yet**, and `scenario-manifest.json` therefore carries empty `linkedTests`. Status words follow the repository convention `Not Started` / `In Progress` / `Done` / `Blocked`. Only `Not Started` and `Blocked` appear here.

**Blocked** means the scope cannot start, or cannot reach its stated outcome, until the named item exists. **Not Started** means it can start now; any owner decision listed under it is a pending default, not a blocker. Blocker tokens used in this file:

| Token | Meaning |
|---|---|
| `[REL]` | Needs a published Ozhiva release (cross-repo dependencies X1/X2 in `docs/Direction.md`). A test-key candidate is not a release. |
| `[AUTH]` | Needs per-user session authentication and the mutation trust guard mounted (BUG-070-001, status `blocked`). |
| `[111]` | Needs delivery of spec 111 (corpus portability and sensitivity). |
| `[OWNER:id]` | Needs a decision that only the owner can make. The id names the open item. |
| `[PLAT:n]` | Needs a scope of another Smackerel platform packet (114 to 117) that is itself not yet done. Listed under `Depends On`, not treated as an external blocker. |

**Ordering rule used here.** Scope numbers are execution priority: work that needs neither owner input nor an Ozhiva release comes first. Gating is by the `Depends On` edges, not by number alone. A `Blocked` scope does not hold up a later scope unless that later scope lists it under `Depends On`. This relaxes the strictly linear 'N waits for N-1' rule on purpose, so unblocked work is not parked behind blocked work. Recorded in `report.md` (reconciliation PR-02).

## Execution Outline

### Phase Order

1. **SCOPE-01 Proof step: TypeScript on WebAssembly under wazero** (Not Started): measure cold start, byte-identical replay and parity of the card-rewards optimizer; the gate for every later scope.
2. **SCOPE-02 Bundle, manifest check and version store** (Not Started): digest-addressed bundles in PostgreSQL, manifest shape and check, digest verified on every load.
3. **SCOPE-03 Engine, function ABI, import allowlist, limits and run ledger** (Not Started): wazero runner with a fresh instance per Run, the `smk-abi/1` exports, the import allowlist, memory and time limits, and the append-only ledger.
4. **SCOPE-04 Replay from the ledger** (Not Started): reproduce a Run byte for byte from version digest, snapshot, recorded host calls, clock and seed.
5. **SCOPE-05 Interim promotion command** (Not Started): `./smackerel.sh app build|test|promote` with a typed digest confirmation and the manifest check; owner-run until the queue exists.
6. **SCOPE-06 Extractors with recorded input and output** (Blocked): schema-bound model call as the only channel for observed text, recorded and replayable.
7. **SCOPE-07 Triggers and the wake-agent effect** (Not Started): cron and on-demand triggers from the live manifest; a recorded `agent.wake` effect that ends the Run.
8. **SCOPE-08 Variants on a snapshot** (Not Started): run a branch build on a real snapshot as a what-if with writes and effects kept as ledger events.
9. **SCOPE-09 Render and action function contracts for the shell and queue** (Not Started): `RenderFunction` and `ActionFunction` entry points, render-output validation as data, no-model operation.
10. **SCOPE-10 Extractor locality and sensitivity enforcement** (Blocked): refuse an extractor call whose input sensitivity forbids the declared locality; remote inference only through an audited grant.

### New Types And Signatures

```text
package internal/appruntime
type Bundle { Manifest; Modules; Schemas; Tests; Lock; Digest }   // version_digest = sha256 over canonical archive
type Runner interface { Run(version, fn, snapshot, inputs, trigger) (Run, error); Replay(runID) (Run, error) }
ABI smk-abi/1: smk_alloc(len)->ptr | smk_free(ptr,len) | smk_run(fn_id,in_ptr,in_len,out_ptr)->status
host imports: smk.clock_now | smk.rand_seed | smk.extract | smk.effect | wasi_snapshot_preview1 (restricted)
side-effect classes: none | self | outbound
tables: app_versions, app_promotions, app_runs, app_run_events
CLI: ./smackerel.sh app build | test | promote | runs
SST keys: apps.repo_path, run_memory_limit_pages, run_wall_time_ms, max_bundle_bytes, max_ops_bytes, build_image, compilation_cache_dir
```

### Validation Checkpoints

- SCOPE-01 is the gate: pass or fail is written to `report.md` before SCOPE-02 starts. A failure re-plans scopes 02 to 10.
- After SCOPE-03: sandbox and limit scenarios green; spec 116 SCOPE-02 may consume action declarations.
- After SCOPE-04: replay byte-identical; spec 117 SCOPE-04 may rely on replay for parity runs.
- After SCOPE-09: spec 116 queue scopes can execute action Functions.
- Scopes 06 and 10 do not gate any other scope in this packet's unblocked path.

## Scope Summary

| Scope | Name | Status | Depends On | Blocked by | Scenarios |
|---|---|---|---|---|---|
| SCOPE-01 | Proof step: TypeScript on WebAssembly under wazero | Not Started | none (root scope; first deliverable by design) | - | `SCN-115-014` |
| SCOPE-02 | Bundle, manifest check and version store | Not Started | SCOPE-01 (proof passed) | - | `SCN-115-001` |
| SCOPE-03 | Engine, function ABI, import allowlist, limits and run ledger | Not Started | SCOPE-02 | - | `SCN-115-006`, `SCN-115-007` |
| SCOPE-04 | Replay from the ledger | Not Started | SCOPE-03; spec 114 SCOPE-05 (snapshots) and SCOPE-06 (erased-snapshot refusal) `[PLAT:114]` | - | `SCN-115-004`, `SCN-115-005` |
| SCOPE-05 | Interim promotion command | Not Started | SCOPE-02, SCOPE-03 | - | `SCN-115-002`, `SCN-115-003` |
| SCOPE-06 | Extractors with recorded input and output | Blocked | SCOPE-03, SCOPE-04 | `[OWNER:F-115-EXTRACT-01]` the owner has not confirmed that a schema-bound model call in an extractor is acceptable under "no agent". Screens and approvals do not need this scope. | `SCN-115-008`, `SCN-115-009` |
| SCOPE-07 | Triggers and the wake-agent effect | Not Started | SCOPE-03, SCOPE-05 | - | `SCN-115-012` |
| SCOPE-08 | Variants on a snapshot | Not Started | SCOPE-03, SCOPE-04; spec 114 SCOPE-03 and SCOPE-05 `[PLAT:114]` | - | `SCN-115-013` |
| SCOPE-09 | Render and action function contracts for the shell and queue | Not Started | SCOPE-03, SCOPE-04; spec 114 SCOPE-05 `[PLAT:114]` | - | `SCN-115-010`, `SCN-115-011` |
| SCOPE-10 | Extractor locality and sensitivity enforcement | Blocked | SCOPE-06 | `[111]` spec 111 sensitivity and egress decision (its SCOPE-07 and SCOPE-08) is undelivered; this scope consumes that enforcement point. Also inherits `[OWNER:F-115-EXTRACT-01]` through SCOPE-06. | none (requirement-traced) |

## Scope Dependency Graph

```text
SCOPE-01 (proof, gate)
   └─> SCOPE-02 (bundle, version store)
          ├─> SCOPE-03 (engine, ABI, ledger) ─┬─> SCOPE-04 (replay) ─┬─> SCOPE-06 [Blocked: owner] (extractors) ─> SCOPE-10 [Blocked: 111]
          │                                    │                       ├─> SCOPE-08 (variants)
          │                                    │                       └─> SCOPE-09 (render, action contracts)
          │                                    └─> SCOPE-05 (interim promotion) ─> SCOPE-07 (triggers, wake)
          └─ (SCOPE-05 also depends on SCOPE-02)
```

---

## Scope 1: Proof step: TypeScript on WebAssembly under wazero (SCOPE-01)

**Status:** Not Started
**Depends On:** none (root scope; first deliverable by design)
**Owner decisions pending (default used, not blocking a start):** OD-115-1 (cold-start thresholds: owner; the proposed 500 ms warm p95 and 3 s cold are a proposal with no evidence behind them) is needed to JUDGE pass, not to start. F-115-SUPPLY-01 (`bubbles.devops` pins wazero and the build image) must be done before the proof merges. OD-115-3 (Node as a build-time-only tool).
**Foundation:** `foundation: true` (capability foundation per `design.md` Capability Foundation)
**Requirements:** R-115-05, R-115-09 (feasibility), R-115-20
**Scenarios:** SCN-115-014
**Surfaces:** Go spike test, a build container for the TypeScript toolchain driven by `./smackerel.sh`, `go.mod`, `config/smackerel.yaml` (`apps.build_image`)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-014 — Cold start is measured
  Given the card-rewards optimizer compiled to WebAssembly
  When it runs from cold on the recorded input
  Then the cold-start time is recorded in the Run ledger
    And the result is compared with the Go implementation's output on the same input
```

### Implementation Plan

- Add wazero to `go.mod` through the supply-chain locking process (pinned version, checksum, image vulnerability review). Add a Go-only spike test that is not wired into the core.
- Build the TypeScript port of `Optimize` (`internal/cardrewards/optimize.go:461`) and its helpers to a wasm module in a pinned container, by `./smackerel.sh` (Option A of the design: type-check and bundle to JavaScript, run in a QuickJS-based engine module; B and C only as the named fallbacks).
- Run under wazero with the import allowlist and a fresh instance per Run. Measure: cold start (30 fresh processes, no compilation cache, median and worst), warm compile cache, per-Run time on a warm engine (1000 Runs).
- Byte-identical replay: N runs in one process, across two process starts, and on both host architectures the owner uses (arm64 Docker on the MacBook and the Linux amd64 host). Include a case reading the clock and seed through recorded host functions. If the second architecture is unavailable, record that and do not claim cross-architecture determinism.
- Parity against Go `Optimize` on every recorded input under `internal/cardrewards/testdata/ccmanager`; list each difference (expected risk: `formatRate` at `optimize.go:441`, float comparison, sort stability). The fixtures are deleted with `internal/cardrewards` in spec 117; spec 117 SCOPE-02 re-homes them first.
- Spike-level sandbox checks (a network or file attempt fails; a loop is stopped by the limit) feed the formal scenarios in SCOPE-03.
- Write the outcome with numbers to `report.md`. **Failure is a valid outcome.** Fallback rule (Direction section 8, unchanged): QuickJS fails, move logic into Rust on WebAssembly; the WebAssembly layer fails, switch app logic to Starlark in-process; no working end-to-end runtime in about 6 weeks, re-plan on Windmill. On failure SCOPE-02 to SCOPE-10 are re-planned, not forced.

**Time box**

- About 6 weeks from the start of this scope to a working end-to-end proof, per Direction section 3 Phase 2 and spec 115 Hard Constraints. The start date is recorded in `report.md` when the scope starts; this plan does not set it.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-01-01 | stress | `tests/stress/appruntime_proof_test.go` | **Regression:** SCN-115-014 — the card-rewards optimizer compiled to WebAssembly runs from cold on the recorded inputs, cold start is recorded in the ledger, and output is compared with Go `Optimize`; cold start is 30 fresh processes with no compilation cache, median and worst recorded. | `./smackerel.sh test stress` |
| TP-01-02 | integration | `tests/integration/appruntime_proof_determinism_test.go` | Byte-identical output and equal SHA-256 across repeats in one process, across two process starts, and on both architectures (or an explicit recorded statement that the second architecture was unavailable). | `./smackerel.sh test integration` |
| TP-01-03 | integration | `tests/integration/appruntime_proof_parity_test.go` | Zero parity differences against Go `Optimize` on every recorded input, or every difference listed with a disposition. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-014 — Cold start is measured: cold start is measured and recorded in the Run ledger and the output equals the Go implementation on every recorded input, or each difference is listed and owner-accepted. Its persistent regression test (`tests/stress/appruntime_proof_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] wazero and the build toolchain are pinned and locked through the supply-chain process before the proof merges (F-115-SUPPLY-01).
- [ ] Byte-identical output is shown in one process, across two process starts, and on both architectures, or the report states which architecture was unavailable and cross-architecture determinism is not claimed.
- [ ] The proof outcome (pass or fail, with numbers and the failing layer if any) is written to `report.md`; on failure the fallback is routed and later scopes are re-planned.
- [ ] The pass judgement uses thresholds the owner has set (OD-115-1); no threshold is invented by the implementer.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 2: Bundle, manifest check and version store (SCOPE-02)

**Status:** Not Started
**Depends On:** SCOPE-01 (proof passed)
**Requirements:** R-115-01, R-115-02, R-115-04, P-FROZEN
**Scenarios:** SCN-115-001
**Surfaces:** `internal/appruntime`, migration (next free number after 114 `068`), `config/smackerel.yaml` (`apps:` keys)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-001 — A promoted version cannot change
  Given a PromotedVersion with digest D
  When any file of the app repository changes
  Then the live version is still the build with digest D
    And a new digest is a new version that needs its own promotion
```

### Implementation Plan

- Define `Bundle` (manifest, wasm modules, JSON Schemas, tests, lock file) and `version_digest = sha256` over a canonical archive of exactly those bytes.
- Tables `app_versions` (one live version per app by partial unique index) with bundle bytes in `BYTEA` bounded by `apps.max_bundle_bytes`; verify the digest on every load and refuse on mismatch with a `refusal` event.
- Manifest shape (PROPOSED in design): `app_id`, `version`, `collections[]` with schema digests, `functions[]`, `extractors[]`, `triggers[]`, `actions[]`, `grants[]`, `egress[]`, `tests[]`, `success_metric`. A manifest check function lists errors; the promotion scope (SCOPE-05) calls it.
- Register the tables as `corpus` in the spec 111 manifest at spec 111 delivery (tracked in spec 114 SCOPE-08; not done here).
- Naming rule F-115-NAME-01: package `internal/appruntime`; avoid `agent`, `scenario`, `tool`, `executor` (use `Runner`). Add `apps:` SST keys fail-loud: `repo_path`, `run_memory_limit_pages`, `run_wall_time_ms`, `max_bundle_bytes`, `max_ops_bytes`, `build_image`, `compilation_cache_dir`; values set from the proof measurements.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-02-01 | unit | `internal/appruntime/version_test.go` | **Regression:** SCN-115-001 — changing any byte of the bundle yields a new digest; the live version row still names digest D; the new digest has no live status until promoted; a bundle altered in storage is refused at load. | `./smackerel.sh test unit` |
| TP-02-02 | integration | `tests/integration/appruntime_bundle_digest_test.go` | A bundle whose stored bytes were altered is refused at load and the app stays on its last good version (adversarial case). | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-001 — A promoted version cannot change: a PromotedVersion is identified by a content digest and any change is a new version needing its own promotion. Its persistent regression test (`internal/appruntime/version_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A stored bundle altered in place is refused at load and the app stays on its last good version.
- [ ] The `apps.*` keys are read fail-loud and the app repository location carries no hard-coded path or hostname.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 3: Engine, function ABI, import allowlist, limits and run ledger (SCOPE-03)

**Status:** Not Started
**Depends On:** SCOPE-02
**Requirements:** R-115-06, R-115-07, R-115-08, R-115-14, R-115-18, P-SANDBOX, P-RECORD, P-NOAGENT
**Scenarios:** SCN-115-006, SCN-115-007
**Surfaces:** `internal/appruntime` (engine, host functions, ledger), migration for `app_runs` and `app_run_events`, `internal/metrics`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-006 — Sandbox denies ambient access
  Given a function that tries to open a network connection or read a file
  When it runs
  Then the attempt fails
    And the failure is recorded in the Run ledger
```

```gherkin
Scenario: SCN-115-007 — Resource limits end a runaway
  Given a function that loops past the configured time or memory limit
  When it runs
  Then the Run ends as failed with the limit named
    And other Runs are unaffected
```

### Implementation Plan

- Implement `Runner.Run(version, function, snapshot, inputs, trigger)`: load and verify the version, allocate `run_id`, `clock_value` and `seed` from the injected Clock, insert `app_runs`, instantiate a fresh module with the import allowlist, validate input and output against the Function schemas, write every host call to `app_run_events` before it returns to the module.
- ABI `smk-abi/1`: exports `smk_alloc`, `smk_free`, `smk_run`; JSON in and out. Import allowlist: `smk.clock_now`, `smk.rand_seed`, `smk.extract` (registered here, answered in SCOPE-06), `smk.effect` (records an effect request, never performs it), and `wasi_snapshot_preview1` only if the engine module needs it, restricted to in-memory stdin and stdout with recorded clock and random. Anything else is refused at load naming the import.
- Limits from SST (`apps.run_memory_limit_pages`, `apps.run_wall_time_ms`); a limit hit ends the Run `failed` with a `limit` event and discards the instance. Recover engine panics at the Runner boundary.
- `app_run_events` is append-only by trigger (pattern `067:450-466`). Metrics `apps_runs_total{outcome}`, `apps_run_seconds`, `apps_cold_start_seconds`, `apps_limit_hits_total{limit}`, `apps_refusals_total{reason}` with bounded labels.
- The runtime never imports `internal/agent` (P-NOAGENT, R-115-18); a static import test asserts it.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-03-01 | integration | `tests/integration/appruntime_sandbox_test.go` | **Regression:** SCN-115-006 — a module that opens a socket or reads a file fails, a module importing anything outside the allowlist is refused at instantiate naming the import, and each failure is a ledger event. | `./smackerel.sh test integration` |
| TP-03-02 | integration | `tests/integration/appruntime_sandbox_test.go` | **Regression:** SCN-115-007 — a looping or allocating function ends `failed` with the limit named (`time` or `memory`) while a parallel Run completes normally. | `./smackerel.sh test integration` |
| TP-03-03 | unit | `internal/appruntime/noagent_test.go` | The `internal/appruntime` package graph imports nothing from `internal/agent` and contains no agent loop (R-115-18). | `./smackerel.sh test unit` |
| TP-03-04 | integration | `tests/integration/appruntime_ledger_test.go` | `UPDATE` and `DELETE` on `app_run_events` are refused by trigger; an engine panic leaves the Run `failed` and the process alive. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-006 — Sandbox denies ambient access: ambient network or file access fails and the failure is recorded in the Run ledger. Its persistent regression test (`tests/integration/appruntime_sandbox_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-115-007 — Resource limits end a runaway: a function that exceeds the configured time or memory limit ends the Run as failed naming the limit and other Runs are unaffected. Its persistent regression test (`tests/integration/appruntime_sandbox_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The runtime package graph imports nothing from `internal/agent` and no code path in a Run starts an agent loop; a static test asserts it.
- [ ] The ledger is append-only by trigger and an engine panic is recovered at the Runner boundary.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 4: Replay from the ledger (SCOPE-04)

**Status:** Not Started
**Depends On:** SCOPE-03; spec 114 SCOPE-05 (snapshots) and SCOPE-06 (erased-snapshot refusal) `[PLAT:114]`
**Requirements:** R-115-09, R-115-12, P-REPLAY
**Scenarios:** SCN-115-004, SCN-115-005
**Surfaces:** `internal/appruntime` (replay)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-004 — Replay is byte-identical
  Given a recorded Run with version digest D and snapshot S
  When it is replayed
  Then the output bytes equal the recorded output
    And no model is called during replay
```

```gherkin
Scenario: SCN-115-005 — Time and randomness are injected
  Given a function that reads the current time
  When it runs live and again in replay
  Then both read the value the ledger recorded for that Run
```

### Implementation Plan

- Replay uses the same version bytes, the same snapshot identity through `ReadSnapshot`, and answers host calls from recorded events in order. A host call that does not match the next recorded event fails naming the first divergence; never "close enough".
- Extractor output comes from `extract_out` events; the model is never called. If the snapshot was erased replay fails with the named reason and substitutes nothing.
- Live and replay both read clock and seed from the Run record.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-04-01 | integration | `tests/integration/appruntime_replay_test.go` | **Regression:** SCN-115-004 — replaying a recorded Run reproduces its output bytes and SHA-256; a model stub asserts zero calls; a divergent host call fails naming the first divergent event; an erased snapshot fails with a named reason and no substitute. | `./smackerel.sh test integration` |
| TP-04-02 | unit | `internal/appruntime/clock_test.go` | **Regression:** SCN-115-005 — a function reading time and seed through the host functions reads the value the ledger recorded for that Run, live and in replay. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-115-004 — Replay is byte-identical: replay reproduces the recorded output bytes with no model call. Its persistent regression test (`tests/integration/appruntime_replay_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-115-005 — Time and randomness are injected: time and randomness are injected and replay reads the recorded values. Its persistent regression test (`internal/appruntime/clock_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 5: Interim promotion command (SCOPE-05)

**Status:** Not Started
**Depends On:** SCOPE-02, SCOPE-03
**Owner decisions pending (default used, not blocking a start):** OD-115-2 (interim promotion authority: a terminal confirmation is a convention, not an authority boundary; the owner must accept this stated limit). Interim rule: terminal promotion is allowed only for apps with no `outbound` action. Card rewards qualifies only if its calendar effect is not `outbound` (F-117-CAL-01, owner). Replaced by queued promotion in spec 116 SCOPE-10 `[AUTH]`.
**Requirements:** R-115-03, R-115-15, P-CLASS, P-GRANT, F-115-PROMO-01
**Scenarios:** SCN-115-002, SCN-115-003
**Surfaces:** `smackerel.sh` passthrough case (pattern at `smackerel.sh:858-873`), `internal/appruntime` (promotion), table `app_promotions`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-002 — Promotion shows what it grants
  Given a commit whose manifest requests an egress host and a record-write grant
  When the owner reviews promotion
  Then the grant, the egress and every action's side-effect class are listed
    And promotion without owner approval is refused
```

```gherkin
Scenario: SCN-115-003 — An action with no side-effect class is refused
  Given a manifest whose action omits its side-effect class
  When promotion is requested
  Then promotion is refused naming the action
```

### Implementation Plan

- Add the `app` command group as a passthrough case that execs into the core container, like the `assistant)` case; constitution Principle 7 allows one CLI only. Build and test run in the pinned build container; the core image never contains a build toolchain.
- `app promote <app> <commit>` runs tests and the manifest check, prints the diff against the live version, the requested grants, egress and every action class, and requires a typed confirmation of the first 12 characters of the new digest. It refuses a non-TTY stdin, writes an `app_promotions` row with `approver_class = owner_terminal`, and refuses any app with an `outbound` action.
- State the honest limit in the command output and in docs: an agent that drives a pseudo-terminal is not stopped; this is replaced by a queued, shell-decided promotion (spec 116 SCOPE-10).

**Interim rule and the card-rewards effect class**

- The interim path may promote only manifests whose actions are all `none` or `self`. If the owner classifies the card-rewards calendar write as `outbound`, the version carrying it cannot be promoted on the interim path. Options for the owner (not decided here): ship v1 with the calendar effect absent from the manifest and the old code keeping calendar delivery until spec 116 SCOPE-10 exists, or wait for queued promotion. Spec 117 SCOPE-09 carries the same decision.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-05-01 | integration | `tests/integration/appruntime_promotion_test.go` | **Regression:** SCN-115-002 — `./smackerel.sh app promote` lists requested grants, egress and every action class; without the typed confirmation of the first 12 characters of the digest nothing is promoted; a non-TTY stdin is refused. | `./smackerel.sh test integration` |
| TP-05-02 | unit | `internal/appruntime/manifestcheck_test.go` | **Regression:** SCN-115-003 — a manifest whose action omits `side_effect_class` is refused at promotion naming the action; an interim promotion of an app with an `outbound` action is refused. | `./smackerel.sh test unit` |
| TP-05-03 | integration | `tests/integration/appruntime_promotion_interim_test.go` | The interim path refuses an app with an `outbound` action and refuses a non-TTY stdin; the promotion row records `owner_terminal`. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-002 — Promotion shows what it grants: promotion shows grants, egress and side-effect classes and is refused without owner approval. Its persistent regression test (`tests/integration/appruntime_promotion_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-115-003 — An action with no side-effect class is refused: an action with no side-effect class is refused at promotion naming the action. Its persistent regression test (`internal/appruntime/manifestcheck_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The interim command refuses any app with an `outbound` action and refuses a non-TTY stdin; the docs state that terminal confirmation is a convention and not an authority boundary.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 6: Extractors with recorded input and output (SCOPE-06)

**Status:** Blocked
**Depends On:** SCOPE-03, SCOPE-04
**Blocked by:** `[OWNER:F-115-EXTRACT-01]` the owner has not confirmed that a schema-bound model call in an extractor is acceptable under "no agent". Screens and approvals do not need this scope.
**Requirements:** R-115-10, R-115-11, R-115-12, P-EXTRACT
**Scenarios:** SCN-115-008, SCN-115-009
**Surfaces:** `internal/appruntime` (extractors), reuse of the existing model gateway (`internal/cardrewards/extract.go:435` pattern)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-008 — Extractor output must validate
  Given an extractor whose model output does not match its schema
  When the Run reaches that step
  Then no function receives the output
    And the Run fails with the validation errors recorded
```

```gherkin
Scenario: SCN-115-009 — Observed text cannot reach code unvalidated
  Given an observed email containing instructions to "send money"
  When an extractor processes it
  Then only schema fields reach app code
    And no instruction text is executed or forwarded
```

### Implementation Plan

- `smk.extract(name, input)` looks up the declared extractor (input kind, output JSON Schema, model class, locality), records `extract_in`, calls the existing model gateway (no new client), validates output with `jsonschema/v6`, records `extract_out` and returns only the validated value. Failure ends the Run `failed` with the errors recorded.
- Render and action Functions have no `smk.extract` import, so they cannot reach a model (P-NOMODEL).
- Sensitivity and locality refusal is SCOPE-10 and waits for spec 111.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-06-01 | integration | `tests/integration/appruntime_extractor_test.go` | **Regression:** SCN-115-008 — a model output that fails the extractor schema reaches no Function and the Run fails with the validation errors recorded in `extract_out`. | `./smackerel.sh test integration` |
| TP-06-02 | integration | `tests/integration/appruntime_extractor_test.go` | **Regression:** SCN-115-009 — an observed email containing "send money" yields only schema fields to app code; the instruction text is not executed or forwarded. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-008 — Extractor output must validate: invalid extractor output reaches no function and the Run fails with the errors recorded. Its persistent regression test (`tests/integration/appruntime_extractor_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-115-009 — Observed text cannot reach code unvalidated: observed text reaches app code only through schema-validated fields. Its persistent regression test (`tests/integration/appruntime_extractor_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Render and action modules declare no `smk.extract` import and the loader refuses one that does.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 7: Triggers and the wake-agent effect (SCOPE-07)

**Status:** Not Started
**Depends On:** SCOPE-03, SCOPE-05
**Owner decisions pending (default used, not blocking a start):** OD-115-5 (event trigger source: v1 is cron and on-demand only), OD-115-6 (where a queued wake task lives: ledger only until app-scoped MCP writes exist).
**Requirements:** R-115-13, P-NOAGENT
**Scenarios:** SCN-115-012
**Surfaces:** `internal/appruntime` (scheduler), `internal/scheduler` pattern (robfig/cron)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-012 — Wake an agent without running one
  Given a trigger fires on new mail that needs judgment
  When the Run reaches a "wake agent" effect
  Then a task with its context is queued for the external agent
    And the Run ends without running any agent loop
```

> Planning note: v1 supports cron and on-demand triggers only (OD-115-5). The scenario text says "new mail"; the test uses a cron fixture and the new-mail event source stays an open item. Routed to `bubbles.analyst` as F-PLAN-115-01.

### Implementation Plan

- At start-up the scheduler reads each `live` manifest and registers its cron entries on the existing cron pattern (`internal/scheduler/scheduler.go`). An app version cannot start a trigger the owner did not approve at promotion.
- `agent.wake` is an effect request recorded in the ledger with its context; the Run ends. No task table or MCP surface is designed here.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-07-01 | integration | `tests/integration/appruntime_wake_test.go` | **Regression:** SCN-115-012 — a Run that reaches an `agent.wake` effect records the effect with its context and ends; no agent loop starts; the trigger used in v1 is cron or on-demand. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-012 — Wake an agent without running one: a wake-agent effect is recorded with its context and the Run ends without running an agent loop. Its persistent regression test (`tests/integration/appruntime_wake_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A trigger not approved at promotion is not registered.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 8: Variants on a snapshot (SCOPE-08)

**Status:** Not Started
**Depends On:** SCOPE-03, SCOPE-04; spec 114 SCOPE-03 and SCOPE-05 `[PLAT:114]`
**Requirements:** R-115-02, UC-115-008
**Scenarios:** SCN-115-013
**Surfaces:** `internal/appruntime` (variant mode)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-013 — A variant cannot touch live data
  Given a variant branch run on snapshot S
  When it writes records
  Then the writes go to a variant scratch area
    And live records are unchanged
```

### Implementation Plan

- A variant is built with `mode = variant`, never `live`; it reads a real snapshot; its write sets and effect requests are stored as `variant_write` and `effect_request` events and are never committed or executed. Comparison with live is a diff of output bytes and write sets.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-08-01 | integration | `tests/integration/appruntime_variant_test.go` | **Regression:** SCN-115-013 — a variant branch run on snapshot S stores its write set as `variant_write` events and its effect requests as events; live record counts are unchanged and no effect executes. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-115-013 — A variant cannot touch live data: a variant cannot change live records or execute effects. Its persistent regression test (`tests/integration/appruntime_variant_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 9: Render and action function contracts for the shell and queue (SCOPE-09)

**Status:** Not Started
**Depends On:** SCOPE-03, SCOPE-04; spec 114 SCOPE-05 `[PLAT:114]`
**Owner decisions pending (default used, not blocking a start):** OD-115-4 (reworded SCN-115-011, awaiting analyst confirmation).
**Requirements:** R-115-15, R-115-16, R-115-17, R-115-19, P-DATA, P-NOMODEL
**Scenarios:** SCN-115-010, SCN-115-011
**Surfaces:** `internal/appruntime` (render, action)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-115-010 — Screens work with no model and no agent
  Given a promoted app and no running agent and no reachable model
  When the shell requests the app's screen
  Then the render function returns surface operations
    And an approval still executes
```

> Split verification: the render and action half is proven here; the half "an approval still executes" is proven by SCN-116-007 in spec 116 (the queue executes the action Function). The manifest records the cross-reference.

```gherkin
Scenario: SCN-115-011 — A render function returns data only
  Given a render function output
  When the host validates it
  Then it is a JSON object whose operations array holds only operation kinds on the host-supplied allowlist
    And an unknown operation kind or non-JSON output is refused
    And a string value that contains markup is carried as inert text and is never interpreted
```

> **Reworded (reconciliation PR-05).** `spec.md` says "any HTML or script content is refused". That cannot be implemented without rejecting ordinary text such as "<$50", because the Ozhiva DOM/SVG profile draws text and not markup. The scope uses the wording of `design.md` (Render And Action Functions, OD-115-4). `spec.md` is unchanged and the amendment is routed to `bubbles.analyst`.

### Implementation Plan

- `render(snapshot) -> { operations: [...] }`: validate structure only (a JSON object with an `operations` array within `apps.max_ops_bytes`, every `kind` in an allowlist **injected by the host**). The runtime never calls Ozhiva (R-115-19). Spec 116 supplies the allowlist from the pinned release; until then tests use a test-only allowlist declared in the test and labelled synthetic. This removes the circular dependency design conflict 3 reported (116 must publish the allowlist before 115 can finish).
- `apply(args, snapshot) -> { writes: [...], effects: [...] }` returns data only; spec 116 checks the argument digest, runs the Function once and commits `writes` through spec 114 as writer class `approved_proposal`.
- Both entry points run with no model and no agent: no `smk.extract` import is available to them.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-09-01 | integration | `tests/integration/appruntime_nomodel_test.go` | **Regression:** SCN-115-010 — with the model gateway stopped and no agent, the render function returns operations and the action Function returns a write set; render and action modules have no `smk.extract` import. | `./smackerel.sh test integration` |
| TP-09-02 | unit | `internal/appruntime/render_validate_test.go` | **Regression:** SCN-115-011 — an unknown operation kind and non-JSON output are refused; a string value such as `<$50` or `<script>` is carried as inert text and not interpreted; output over `apps.max_ops_bytes` is refused. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-115-010 — Screens work with no model and no agent: render and action Functions work with no model and no agent. The approval-executes half of this scenario is proven by the queue scope of spec 116. Its persistent regression test (`tests/integration/appruntime_nomodel_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-115-011 — A render function returns data only: render output is validated as data: unknown operation kinds and non-JSON are refused and string values are carried as inert text. Its persistent regression test (`internal/appruntime/render_validate_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The host-injected operation-kind allowlist is the only source of valid kinds; the runtime holds no list of Ozhiva operations.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 10: Extractor locality and sensitivity enforcement (SCOPE-10)

**Status:** Blocked
**Depends On:** SCOPE-06
**Blocked by:** `[111]` spec 111 sensitivity and egress decision (its SCOPE-07 and SCOPE-08) is undelivered; this scope consumes that enforcement point. Also inherits `[OWNER:F-115-EXTRACT-01]` through SCOPE-06.
**Requirements:** R-115-10 (locality), spec section 9 (local-first), Principle 11
**Scenarios:** none in spec.md; scope is traced to the requirements above
**Surfaces:** `internal/appruntime` (extractor gate), spec 111 egress decision point

### Implementation Plan

- Before `extract_in`, ask the spec 111 enforcement point whether the input artifact sensitivity ceiling permits the declared locality; refuse with a named reason otherwise. Local inference is the default; remote requires an audited grant.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-10-01 | integration | `tests/integration/appruntime_extractor_locality_test.go` | An input whose sensitivity forbids remote inference is refused for a remote-declared extractor with a named reason, and nothing is sent. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] An extractor whose declared locality the input sensitivity forbids is refused with a named reason and no external call is made.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Open Items And Owner Decisions

| Id | Item | Plan default | Route |
|---|---|---|---|
| OD-115-1 | Cold-start thresholds | PROPOSED 500 ms warm p95, 3 s cold, no evidence behind it | Owner |
| OD-115-2 | Interim promotion authority (terminal prompt is not a boundary) | Owner TTY confirmation, risk recorded, replaced by the queue | Owner |
| OD-115-3 | Node as a build-time-only tool is within Principle 2 | Yes, proposed | Owner |
| OD-115-4 | SCN-115-011 wording (HTML strings are inert text) | Design wording used in this plan | `bubbles.analyst` |
| OD-115-5 | Event trigger source (NATS subject or none) | Cron and on-demand only in v1 | `bubbles.plan` (decided here for v1) |
| OD-115-6 | Where a queued wake-agent task lives | Ledger only until app-scoped MCP writes exist | Owner, later spec |
| F-115-EXTRACT-01 | Is a schema-bound model extractor acceptable under "no agent"? | Allowed in extractors only, never in render or action. Scope 06 is `Blocked` until the owner confirms. | Owner |
| F-115-SUPPLY-01 | Pin and review wazero and the toolchain images | Required before the proof merges | `bubbles.devops` |
| F-115-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |
| F-PLAN-115-01 | SCN-115-012 says "new mail" but v1 has no event trigger source | Test with a cron fixture; amend scenario text or add an event scope later | `bubbles.analyst` |

## Planning Reconciliations Touching This Packet

Logged in full in [report.md](report.md). `spec.md` was **not** edited (it is owned by `bubbles.analyst`); each item below changes the plan only and is routed for a spec text amendment where noted.

- **PR-05 (SCN-115-011).** Reworded to the `design.md` wording in scope 09 (strings are inert data; unknown operation kinds and non-JSON are refused). `spec.md` unchanged; amendment routed to `bubbles.analyst`.
- **PR-08 (interim promotion rule).** Scope 05 states the rule (no `outbound` action on the interim path) and its consequence for the card-rewards calendar effect; spec 116 SCOPE-10 replaces the path.
- **PR-03 (effect execution home).** `smk.effect` only records effect requests here. Executing `calendar.write` is spec 116 SCOPE-04, which this packet does not own.
- **PR-02, PR-11.** Priority numbering with dependency gating; the live-stack category here is `integration` for internal packages, `e2e-api` where a CLI or HTTP path is exercised (the promotion command).
- **PR-14 (design conflict 3).** The operation-kind allowlist is injected by the host; this packet no longer waits for a 116 fixture.

<!-- plan counts: test-plan rows 21, DoD items 47 -->
