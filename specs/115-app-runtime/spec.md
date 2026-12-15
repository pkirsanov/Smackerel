# Feature: 115 App Runtime

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L3), §3 Phase 2, §8 (app logic language), shared contracts
**Date:** 2026-12-15

---

## 1. Problem Statement

Agents (Claude, Hermes) author apps. Today there is nowhere to put an authored app so that it runs without an agent. Card rewards shows the gap: its logic is hand-written Go in the core (`internal/cardrewards/optimize.go`, `recommend.go`, `reconcile.go`), its scheduling is hard-wired (`cmd/core/wiring_cardrewards_scheduler.go`, `internal/scheduler/cardrewards.go`), its extraction calls a model sidecar (`internal/cardrewards/extract.go`), and its screens are Go templates (`internal/web/cardrewards*.go`). Each new scenario would need new core code.

The owner-agreed direction (2026-12-15, in the brief and Direction.md) is: **agents author apps; a promoted app's logic and UI are frozen and run with no agent at run time.** This spec defines the runtime that makes that true.

Evidence:

| Claim | Source |
|---|---|
| No WebAssembly host exists in Smackerel | `grep wazero go.mod` returns no match (checked 2026-12-15) |
| App logic language is TypeScript compiled to WebAssembly, run by a pure-Go engine, with fallbacks if a trial fails | `docs/Direction.md` §8 |
| The runtime never runs an agent loop; when judgment is needed it wakes an agent | `docs/Direction.md` §1 |
| The Ozhiva core module imports nothing, so a Go host can in principle run it, but that is unproven | `packages/ozhiva-core-loader/src/index.ts` (`NO_IMPORTS`, in the Ozhiva repository); proof step belongs to spec 116 |
| Apps carry no Bubbles spec packets; the manifest, tests and success metric are the spec | `.specify/memory/constitution.md` Platform Direction Amendment |
| Existing agent tooling is a different thing: `internal/agent` scenarios run model loops and are not frozen apps | `internal/agent/`, spec 037 |

---

## 2. Outcome Contract

**Intent:** An agent can author an app in a git repository on the Smackerel host, promote one version, and from then on that version runs on triggers, produces screens and action proposals, and records every run, with no agent and, for its core behaviour, no model.

**Success Signal:** The card-rewards optimizer, ported as TypeScript compiled to WebAssembly, runs inside the Go core on a recorded input and produces byte-identical output on repeat runs, with a measured cold start. Stopping every agent and every model changes nothing about screens, calculations or approvals of the promoted version.

**Hard Constraints:**
- The runtime NEVER runs an agent loop.
- A promoted version is immutable: logic, schemas, manifest and render function are identified by a content digest. Changing any byte is a new version.
- App code has no ambient access: no network, filesystem, clock or randomness except through granted host functions that the runtime records.
- Observed text reaches code only through schema-validated extractor output.
- The Go core stays the only orchestrator (constitution Principle 2). Python stays in the ML sidecar.
- No AI-authored script runs in a browser. Apps produce data (including surface operations); they never produce scripts for the browser.
- Time box: about 6 weeks to a working end-to-end proof, otherwise re-plan on Windmill (Direction §3 Phase 2).

**Failure Condition:** The feature fails if replaying a run gives different bytes, if a promoted app needs an agent or a model to show a screen or process an approval, if app code can reach the network except through a recorded host function, or if the runtime grows an agent loop.

---

## 3. Existing Specs Checked For Overlap

| Spec | Relation | Decision |
|---|---|---|
| 037 llm-agent-tools, 064 open-ended knowledge agent, 065 generic micro-tools, 061/067/068 assistant | Model-driven agent loops that run inside Smackerel | **Different thing.** Apps are frozen and loop-free. Not reused and not modified. Naming must not collide (open finding F-115-NAME-01). |
| 111 corpus portability and sensitivity | Sensitivity classes; local-inference default for remote clients | **Consume.** Extractors default to local inference and respect sensitivity. |
| 109 MCP knowledge server | Read-only agent access | **Unchanged.** App-scoped MCP writes are a later follow-up and not on the v1 critical path. |
| 108 corpus grant enforcement | Grants vocabulary | **Consume** for corpus reads an app declares. |
| 083/092/097 card rewards | Source of the first port | **Source only.** The port and deletion are spec 117. |
| 099 preflight resource guard, 103 image reclamation | Host resource hygiene | No overlap. |
| `_archive/112` capability registry | Superseded by manifest + authority plane | Not used. |
| 114 typed record store | Data plane for apps | **Depends on it.** |
| 116 shell and approval queue | Executes actions, renders screens | **Consumer** of this spec's declarations. |

---

## 4. Domain Capability Model

### 4.1 Primitives

| Primitive | Meaning |
|---|---|
| `App` | A directory in a git repository on the host. Holds manifest, schemas, extractor definitions, TypeScript functions, render functions, action declarations, tests, hooks. |
| `Manifest` | Declares app id, version, record collections and schema versions, functions, extractors, triggers, actions, requested grants, declared egress, side-effect classes, tests and the success metric. |
| `Variant` | A git branch of an app. It may run on a snapshot as a what-if without touching live data. |
| `PromotedVersion` | An immutable, content-digest-identified build of one commit. The only thing that runs live. |
| `Function` | Deterministic code compiled to WebAssembly. Pure in effect: inputs in, outputs out, host functions only through grants. |
| `RenderFunction` | A Function: record snapshot in, Ozhiva surface operations (data only) out. This is the app's screen (shared contract "App surface template"). |
| `ActionDeclaration` | A named action with an argument schema, a side-effect class, and the Function that applies it once approved. |
| `Extractor` | A schema-bound model call. Input and output are recorded. Output must validate against a schema before any code sees it. |
| `Trigger` | A cron or event rule that starts a Run. |
| `Run` | One execution of a PromotedVersion or Variant on a snapshot, with its inputs, recorded host-function calls, outputs and digest. |
| `RunLedger` | Append-only record of Runs that joins app version, data snapshot and recorded model output. |
| `SideEffectClass` | `none`, `self`, `outbound` (anyone else, any website, any money). `none` and `self` may be auto-approved by policy; `outbound` always waits (Direction §2 rule 4). |

### 4.2 Lifecycle

`App commit: authored -> built -> tested -> promotion requested -> promoted | rejected`. `PromotedVersion: live -> superseded -> retired`. A superseded version stays runnable for replay. `Run: queued -> running -> succeeded | failed | refused`.

### 4.3 Policies every implementation must obey

1. **P-FROZEN** A PromotedVersion never changes. Replay of a Run uses the same version bytes.
2. **P-NOAGENT** No code path inside a Run starts an agent loop. "Wake an agent" is a recorded effect that queues a task for an external agent and ends the Run.
3. **P-SANDBOX** Functions run with no imports except named host functions. Memory and time are bounded by configuration.
4. **P-REPLAY** A Run is a function of (version digest, snapshot identity, recorded extractor outputs, injected clock and seed). Replay reproduces its output bytes.
5. **P-EXTRACT** An extractor output reaches a Function only after schema validation. A validation failure fails the Run honestly.
6. **P-RECORD** Every host-function call and every extractor input/output is written to the Run ledger.
7. **P-CLASS** Every action declares a side-effect class. An undeclared class is refused at promotion.
8. **P-NOMODEL** Render functions, calculations and action handlers MUST work with no model available. Only extractors may call a model.
9. **P-GRANT** An app uses only the grants and egress its manifest declares and the owner approved at promotion.
10. **P-DATA** Surfaces are data. A render function returns Ozhiva surface operations; it never returns HTML or script.

### Single-Capability Justification

Not applicable. Triggers apply (a new capability, and six planned apps share the contract per Direction §4). The model above is app-neutral; card-rewards is the first consumer only.

---

## 5. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Authoring agent (Claude Code, Hermes) | Writes app code and tests on a branch | Build, test and propose promotion | Commit to app branches; run variants on snapshots; request promotion. Cannot promote. |
| Owner | Approves promotion and grants | Trust what runs live | Approve promotion; approve grants and egress; read ledgers |
| Runtime scheduler | Core component | Fire triggers; run versions | Execute promoted versions in the sandbox |
| Approval queue (116) | Applies approved actions | Execute at most once | Invoke a declared action Function |
| Shell (116) | Renders screens | Call render functions at a snapshot | Read-only invocation |
| Awakened agent | An external agent woken by a Run | Judge and author | Via MCP only; no runtime access |

---

## 6. Use Cases

### UC-115-001 Author and test an app on a branch
Agent commits manifest, schemas, functions, render function and tests. The build compiles to WebAssembly and runs the tests. A failing test blocks promotion.

### UC-115-002 Promote a version
Agent requests promotion. The owner sees manifest diff, requested grants, egress and side-effect classes. On approval the build digest becomes a PromotedVersion. Before spec 116's queue exists, promotion is an owner-run command; afterwards it is a queued, approved action (open finding F-115-PROMO-01).

### UC-115-003 Run on a trigger
A cron or event trigger starts a Run on a snapshot. The Run ledger records everything.

### UC-115-004 Extract from observed text
An extractor takes an observed artifact, calls a model (local by default), gets output, validates it against a schema, records both, and passes only the validated value on.

### UC-115-005 Produce a screen
The shell asks the app's render function for operations at a snapshot. The output is data.

### UC-115-006 Declare and apply an action
An interaction prepares a proposal for a declared action. After owner approval the action Function applies it once.

### UC-115-007 Replay a past Run
The owner or an agent replays a Run and gets identical bytes, or a named reason it cannot.

### UC-115-008 Try a variant
An agent runs a branch on a snapshot, compares output with live, and does not touch live data.

---

## 7. Business Scenarios

#### SCN-115-001 A promoted version cannot change
```gherkin
Given a PromotedVersion with digest D
When any file of the app repository changes
Then the live version is still the build with digest D
  And a new digest is a new version that needs its own promotion
```

#### SCN-115-002 Promotion shows what it grants
```gherkin
Given a commit whose manifest requests an egress host and a record-write grant
When the owner reviews promotion
Then the grant, the egress and every action's side-effect class are listed
  And promotion without owner approval is refused
```

#### SCN-115-003 An action with no side-effect class is refused
```gherkin
Given a manifest whose action omits its side-effect class
When promotion is requested
Then promotion is refused naming the action
```

#### SCN-115-004 Replay is byte-identical
```gherkin
Given a recorded Run with version digest D and snapshot S
When it is replayed
Then the output bytes equal the recorded output
  And no model is called during replay
```

#### SCN-115-005 Time and randomness are injected
```gherkin
Given a function that reads the current time
When it runs live and again in replay
Then both read the value the ledger recorded for that Run
```

#### SCN-115-006 Sandbox denies ambient access
```gherkin
Given a function that tries to open a network connection or read a file
When it runs
Then the attempt fails
  And the failure is recorded in the Run ledger
```

#### SCN-115-007 Resource limits end a runaway
```gherkin
Given a function that loops past the configured time or memory limit
When it runs
Then the Run ends as failed with the limit named
  And other Runs are unaffected
```

#### SCN-115-008 Extractor output must validate
```gherkin
Given an extractor whose model output does not match its schema
When the Run reaches that step
Then no function receives the output
  And the Run fails with the validation errors recorded
```

#### SCN-115-009 Observed text cannot reach code unvalidated
```gherkin
Given an observed email containing instructions to "send money"
When an extractor processes it
Then only schema fields reach app code
  And no instruction text is executed or forwarded
```

#### SCN-115-010 Screens work with no model and no agent
```gherkin
Given a promoted app and no running agent and no reachable model
When the shell requests the app's screen
Then the render function returns surface operations
  And an approval still executes
```

#### SCN-115-011 A render function returns data only
```gherkin
Given a render function output
When the host validates it
Then it contains Ozhiva surface operations only
  And any HTML or script content is refused
```

#### SCN-115-012 Wake an agent without running one
```gherkin
Given a trigger fires on new mail that needs judgment
When the Run reaches a "wake agent" effect
Then a task with its context is queued for the external agent
  And the Run ends without running any agent loop
```

#### SCN-115-013 A variant cannot touch live data
```gherkin
Given a variant branch run on snapshot S
When it writes records
Then the writes go to a variant scratch area
  And live records are unchanged
```

#### SCN-115-014 Cold start is measured
```gherkin
Given the card-rewards optimizer compiled to WebAssembly
When it runs from cold on the recorded input
Then the cold-start time is recorded in the Run ledger
  And the result is compared with the Go implementation's output on the same input
```

---

## 8. Requirements

**Apps and promotion**
- **R-115-01** An app SHALL be a directory in a git repository on the Smackerel host with a manifest, schemas, functions, render functions, action declarations and tests.
- **R-115-02** A variant SHALL be a branch. A promoted version SHALL be an immutable build identified by a content digest.
- **R-115-03** Promotion SHALL require passing tests, a manifest check, and owner approval of grants, egress and side-effect classes.
- **R-115-04** The manifest SHALL declare a success metric and tests. No Bubbles spec packet SHALL be required for an app.

**Execution**
- **R-115-05** Functions SHALL be TypeScript compiled to WebAssembly and run in a pure-Go engine inside the Go core (Direction §8). The engine choice (wazero direct, Extism, or a thin layer) is a design decision; the compiler toolchain is a design decision and its viability is unproven.
- **R-115-06** A Function SHALL have no imports other than granted host functions.
- **R-115-07** Time, randomness and every external read SHALL be injected and recorded.
- **R-115-08** Memory and wall-time limits SHALL come from `config/smackerel.yaml`. No code default.
- **R-115-09** A Run SHALL be reproducible from (version digest, snapshot identity, recorded extractor outputs, recorded host calls, injected clock and seed).

**Extractors**
- **R-115-10** An extractor SHALL declare an input kind, an output JSON Schema, a model class and a locality (local by default).
- **R-115-11** Extractor input and output SHALL be recorded. Output SHALL validate before use.
- **R-115-12** Replay SHALL use the recorded output, never a new model call.

**Triggers and ledger**
- **R-115-13** Triggers SHALL be cron or event rules declared in the manifest.
- **R-115-14** The run ledger SHALL be append-only and SHALL join version digest, snapshot identity and recorded model output.

**Actions and surfaces**
- **R-115-15** An action declaration SHALL name an argument schema, a side-effect class and its applying Function.
- **R-115-16** A render function SHALL take a record snapshot and return Ozhiva surface operations as data (shared contract "App surface template"). It SHALL NOT return HTML or script.
- **R-115-17** Render functions and action Functions SHALL run with no model and no agent (P-NOMODEL).

**Boundaries**
- **R-115-18** The runtime SHALL NOT run an agent loop.
- **R-115-19** The runtime SHALL NOT call Ozhiva. Rendering the operations is the host adapter's job (spec 116). The runtime treats operations as opaque validated data against a schema the host provides.
- **R-115-20** Everything shipped for a first proof SHALL be measured: cold start and byte-identical replay on the card-rewards optimizer. If the trial fails the fallback rules in Direction §8 apply.

---

## 9. Non-Functional Requirements

- **Security:** default-deny sandbox; grants and egress declared and owner-approved; logs never contain secrets.
- **Performance:** cold start and per-Run time are measured and recorded; thresholds are set in design, not claimed here.
- **Determinism:** same inputs give the same output bytes; decimal math in a shared trusted library (Rust on WebAssembly per Direction §8) is a design option.
- **Configuration:** all limits and paths from the SST; fail loud when absent.
- **Observability:** Run outcomes, durations, refusals and limit hits are metrics with bounded labels.
- **Local-first:** extractors default to local inference. Remote inference is an explicit, audited grant (Principle 11, spec 111).

---

## 10. Non-Goals

1. Rendering surfaces or hosting Ozhiva (spec 116).
2. The approval queue and confirmation UI (spec 116).
3. The typed record store (spec 114).
4. App-scoped MCP writes (later follow-up spec).
5. Porting card-rewards beyond the first proof (spec 117).
6. Apps 2 to 6 and their platform capabilities.
7. An agent loop, a model-driven planner, or any runtime self-modification.
8. A visual app builder.

---

## 11. Dependencies

| Needs | From |
|---|---|
| Record snapshots and writes | spec 114 |
| Sensitivity and local-inference rules | spec 111 |
| Confirmed action execution and promotion queue | spec 116 (until then: owner-run promotion, no outbound actions) |
| Surface operation schema to validate render output | Ozhiva release (spec 116 supplies it); until then a local interface stub owned by 116 |
| wazero or equivalent dependency added to `go.mod` | Supply-chain locking policy (`bubbles-supply-chain-source-locking`) |

---

## 12. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-115-DESIGN-01 | Engine (wazero direct vs Extism vs thin layer), TypeScript-to-WebAssembly toolchain (QuickJS-based or ahead-of-time), and the host function set are undecided. Viability is unproven. | `bubbles.design` |
| F-115-PROMO-01 | Promotion should go through the approval queue, but the queue (116) depends on this spec. Interim: owner-run promotion for apps with no `outbound` actions. | `bubbles.design`, `bubbles.plan` |
| F-115-NAME-01 | "agent", "scenario" and "tool" already name model-driven concepts in `internal/agent`. The app vocabulary must not collide. | `bubbles.design` |
| F-115-EXTRACT-01 | A schema-bound model call is not an agent loop, but the owner said "no agent". Needs owner confirmation (brief item P10). Screens and approvals must work with no model regardless. | owner |
| F-115-SUPPLY-01 | New dependencies (wazero, a TypeScript toolchain) need source locking and image vulnerability review. | `bubbles.devops` |
| F-115-FLAG-01 | No flag declared; bundle edits belong to `bubbles.train`. | `bubbles.train` |

---

## Product Principle Alignment

- Principle 5 (explicit on action) is enforced by side-effect classes and the queue.
- Principle 11 (local-first): local extractor default, recorded egress.
- Principle 8 (transparency): run ledger and replay.
- Constitution Principle 2: Go core stays orchestrator; WebAssembly runs inside it.

---

## Release Train

Targets `next`. Assignment proposed; owned by `bubbles.train`. `flagsIntroduced: []` by design (F-115-FLAG-01).

---

## Exposure Contract

| Capability | Surface class | Surface id | Status | Plan |
|---|---|---|---|---|
| Run a promoted app version | internal | runtime service package, called by scheduler and shell | planned | This spec |
| Promote / list versions | cliCommand | `smackerel app ...` command family (name set in design) | planned | This spec |
| Run ledger read | cliCommand | `smackerel app runs ...` (name set in design) | planned | This spec |
| Render function invocation | internal | called by spec 116 host adapter | planned | Spec 116 |

No row is `delivered`. Nothing here has been built.
