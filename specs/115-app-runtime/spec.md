# Feature: 115 App Runtime

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L3), §3 Phase 2, §8 (app logic language), shared contracts
**Date:** 2026-12-15 · **Amended:** 2026-12-16 by `bubbles.analyst` (owner decision 2, extraction ladder; see Direction.md "Owner decisions 2026-12-16")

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
| Today's card-rewards extraction is a schema-bound model call with a strict JSON Schema and an echo check; failures flag `needs_verification` and never overwrite a reconciled record. It extracts rotating categories only, not offers. | `internal/cardrewards/extract.go:54-74`, `:190-197`, `:144-158`, `:286-379` |
| Today's daily refresh fans every fetched page out across every rotating catalog card on every run, so model calls happen daily even when nothing changed. No content digest or change detection exists in the path. | `internal/cardrewards/pipeline.go:132-208`, `:257-286` |
| The owner paused automated agent jobs on 2026-11-22 to save agent usage, so agent use has a real cost | owner vault: `manul/memory/2026-11-22.md:179` |

---

## 2. Outcome Contract

**Intent:** An agent can author an app in a git repository on the Smackerel host, promote one version, and from then on that version runs on triggers, produces screens and action proposals, and records every run, with no agent and, for its core behaviour, no model.

**Success Signal:** The card-rewards optimizer, ported as TypeScript compiled to WebAssembly, runs inside the Go core on a recorded input and produces byte-identical output on repeat runs, with a measured cold start. Stopping every agent and every model changes nothing about screens, calculations or approvals of the promoted version.

**Hard Constraints:**
- The runtime NEVER runs an agent loop.
- A model is called only by a model extractor, only as the last rung of the extraction ladder (§4.4), and never from a render function or an action Function (owner decision 2, 2026-12-16).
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
| 118 change-aware source acquisition | Fetches sources, digests them, stores changed content as observed artifacts and emits `observed.changed` | **Depends on it** for the `observed.changed` event. 118 owns acquisition (L1 to L2); this spec owns extraction, the cache, the trigger and `agent.wake` (L3). Added 2026-12-16. |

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
| `Extractor` | A schema-bound step that turns observed text into typed values. Two kinds: `parser` (a deterministic, sandboxed Function) and `model` (a schema-bound model call). Both have the same output schema and the same validation. Input and output are recorded. Output must validate against a schema before any code sees it. |
| `ExtractionLadder` | The ordered use of extractors for one input: parser first, model only when the parser returns `no_match` or fails validation, then `needs_attention`. |
| `ExtractionCacheEntry` | A recorded extractor output keyed by (extractor id, extractor version digest, input digest). |
| `ModelCallBudget` | A per-app, per-day limit on model extractor calls, from the SST or the manifest. |
| `Trigger` | A cron or event rule that starts a Run. Event kinds include `observed.changed` and `source.failing` (both from spec 118). |
| `AgentWake` | A recorded effect that queues one bounded task for an external agent: reason, dedupe key, references to observed artifacts, budget accounting. It never runs an agent. |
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
8. **P-NOMODEL** Render functions, calculations and action handlers MUST work with no model available. Only model extractors may call a model, and only as the last rung of the ladder. A render function or action Function never calls a model.
9. **P-GRANT** An app uses only the grants and egress its manifest declares and the owner approved at promotion.
10. **P-DATA** Surfaces are data. A render function returns Ozhiva surface operations; it never returns HTML or script.
11. **P-LADDER** A parser extractor runs before any model extractor for the same input. A model extractor runs only on `no_match` or a validation failure of the parser.
12. **P-CACHE** The same input is never sent to a model twice. A cache hit on (extractor id, extractor version digest, input digest) returns the recorded output.
13. **P-BUDGET** Model calls and agent wakes are each bounded per app per day. Exceeding a budget defers the item and records the deferral. It never silently drops it.
14. **P-WAKE** An agent wake carries references, never raw observed text. It is deduplicated and recorded. It is used only for judgment or authoring, never for signing in, activating, browsing signed-in pages or scanning a mailbox.

### 4.4 Extraction ladder (owner decision 2, 2026-12-16)

The owner asked for the best design that minimizes agent use (Direction.md "Owner decisions 2026-12-16", item 2). Spec 118 delivers changed content only. This spec turns it into values:

1. **Parser rung.** A `parser` extractor runs. It returns a value that must pass the extractor's output schema, or `no_match`. Binding rule 3 still holds: observed text reaches code only through schema-validated extractor output.
2. **Model rung.** Only on `no_match` or a parser validation failure, the `model` extractor runs (local inference by default, echo checks as today). Its output is cached by (extractor id, extractor version digest, input digest). Replay uses the recorded output (R-115-12).
3. **Attention rung.** When both fail, or when the validated output's declared confidence field stays below the declared threshold for N consecutive inputs from the same source, the Run records `needs_attention`. If the manifest allows it and the wake budget has room, the Run emits one `agent.wake`.

Expected steady state: zero model calls on days when no source changed. Today the card-rewards path makes model calls every day (`internal/cardrewards/pipeline.go:257-286`). Model use shrinks over time because an agent that is woken for a novel format authors a parser, and the owner promotes it.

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
An `observed.changed` event (spec 118) or a cron trigger starts a Run. The parser extractor runs first. Only on `no_match` or a validation failure does the model extractor run (local by default), and only on a cache miss. Output is validated against the schema, recorded, and only the validated value is passed on.

### UC-115-005 Produce a screen
The shell asks the app's render function for operations at a snapshot. The output is data.

### UC-115-006 Declare and apply an action
An interaction prepares a proposal for a declared action. After owner approval the action Function applies it once.

### UC-115-007 Replay a past Run
The owner or an agent replays a Run and gets identical bytes, or a named reason it cannot.

### UC-115-008 Try a variant
An agent runs a branch on a snapshot, compares output with live, and does not touch live data.

### UC-115-009 Wake an agent within a bound
Both extractor rungs fail on a changed source, or a source keeps failing. The Run records `needs_attention` and emits one `agent.wake` with an allowed reason, a dedupe key and references to the observed artifacts. A repeat of the same failure does not wake again. When the daily wake budget is spent, the item is deferred and recorded.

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

#### SCN-115-015 Unchanged input costs no model call
```gherkin
Given an extractor that already produced a recorded output for input digest I
When an input with the same digest I reaches the same extractor version
Then the recorded output is returned from the cache
  And no model is called
  And the Run ledger records a cache hit
```

#### SCN-115-016 Parser success never calls the model
```gherkin
Given an app with a parser extractor and a model extractor for the same input kind
When the parser returns a value that passes the output schema
Then the value is passed on
  And the model extractor is not called
```

#### SCN-115-017 Parser no_match falls through to the model
```gherkin
Given an app with a parser extractor and a model extractor for the same input kind
When the parser returns no_match for a changed input
Then the model extractor runs once on that input
  And its output is validated against the same schema
  And the output is cached by extractor id, version digest and input digest
```

#### SCN-115-018 Repeated failure wakes an agent once
```gherkin
Given a source whose changed input fails both the parser and the model
  And the manifest allows agent.wake for reason "extractor_repair"
  And the daily wake budget has room
When the same failure recurs on the same input digest
Then exactly one agent.wake is recorded for that dedupe key
  And the wake task carries references to observed artifacts, not raw text
  And no agent loop runs inside the Run
```

#### SCN-115-019 Budget exhausted defers and records
```gherkin
Given an app whose daily model-call budget is spent
When another input reaches the model rung
Then no model is called
  And the item is recorded as deferred with the reason "budget_exhausted"
  And it is retried after the budget resets
```

#### SCN-115-020 A failing source wakes a repair task once
```gherkin
Given an app whose promoted manifest declares a source.failing trigger for its source
  And the manifest allows agent.wake for reason "source_repair"
  And the daily wake budget has room
When spec 118 records a source.failing event for that source
Then exactly one Run starts for that event
  And at most one agent.wake with reason "source_repair" is recorded for that failure signature
  And a second source.failing event with the same failure signature does not wake again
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
- **R-115-10** An extractor SHALL declare an id, a kind (`parser` or `model`), an input kind and an output JSON Schema. A `model` extractor SHALL also declare a model class and a locality (local by default).
- **R-115-11** Extractor input and output SHALL be recorded. Output SHALL validate before use.
- **R-115-12** Replay SHALL use the recorded output, never a new model call.
- **R-115-21** A `parser` extractor SHALL be a deterministic, sandboxed Function. It SHALL return either a value or `no_match`. A value SHALL pass the same output-schema validation as a `model` extractor's output for the same input kind.
- **R-115-22** A `model` extractor SHALL run only when the parser for the same input returns `no_match` or fails validation, or when no parser is declared. A model SHALL NOT be called from a render function or an action Function. (Resolves F-115-EXTRACT-01.)
- **R-115-23** Extractor outputs SHALL be cached by (extractor id, extractor version digest, input digest). A cache hit SHALL return the recorded output with no model call.
- **R-115-24** Each app SHALL have a per-day model-call budget from the SST or its manifest, with no code default. A call past the budget SHALL be deferred and recorded, never dropped silently.
- **R-115-25** When the parser and the model both fail, or the validated output's declared confidence field stays below the declared threshold for N consecutive inputs from one source, the Run SHALL record `needs_attention` for that source. Confidence is a field of the schema-validated output that the extractor declares; a parser that returns only a value or `no_match` has no confidence and is judged by failure alone.

**Triggers and ledger**
- **R-115-13** Triggers SHALL be cron or event rules declared in the manifest.
- **R-115-14** The run ledger SHALL be append-only and SHALL join version digest, snapshot identity and recorded model output.
- **R-115-26** The event trigger kinds SHALL include `observed.changed`, emitted by spec 118 when a declared source's normalized content digest changes, and `source.failing`, emitted by spec 118 once when a declared source reaches its failure threshold. An app SHALL receive either event only for sources its manifest declares and only for trigger kinds its promoted manifest declares.
- **R-115-27** `agent.wake` SHALL be a recorded effect with: an allowed reason from a closed list (`extractor_repair` for a novel format both rungs fail on, `source_repair` for a source that keeps failing to fetch, `classification` for allowlisted mail that cannot be classified); a dedupe key (app id, source id, reason, input digest; for `source_repair`, where nothing was fetched, a failure signature takes the place of the input digest); a per-app daily wake budget from the SST or manifest; references to observed artifacts, never raw observed text inline. A duplicate key SHALL NOT wake again. A woken task's output (a parser or a source declaration change) SHALL reach live only through promotion (R-115-03).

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
- **Performance:** cold start and per-Run time are measured and recorded; thresholds are set in design, not claimed here. Model calls per day and cache hit rate are measured; the expected zero-call steady state on unchanged days is a design target to prove, not a claim.
- **Determinism:** same inputs give the same output bytes; decimal math in a shared trusted library (Rust on WebAssembly per Direction §8) is a design option.
- **Configuration:** all limits and paths from the SST; fail loud when absent.
- **Observability:** Run outcomes, durations, refusals and limit hits are metrics with bounded labels. Ladder rung outcomes (parser hit, `no_match`, model call, cache hit, `needs_attention`), budget deferrals and agent wakes are metrics with bounded labels (app id and rung, never source text).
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
| `observed.changed` events and digest-addressed observed artifacts | spec 118 (change-aware source acquisition). The ladder, cache and wake contract can be built and tested against recorded artifacts before 118 ships. |
| wazero or equivalent dependency added to `go.mod` | Supply-chain locking policy (`bubbles-supply-chain-source-locking`) |

---

## 12. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-115-DESIGN-01 | Engine (wazero direct vs Extism vs thin layer), TypeScript-to-WebAssembly toolchain (QuickJS-based or ahead-of-time), and the host function set are undecided. Viability is unproven. | `bubbles.design` |
| F-115-PROMO-01 | Promotion should go through the approval queue, but the queue (116) depends on this spec. Interim: owner-run promotion for apps with no `outbound` actions. | `bubbles.design`, `bubbles.plan` |
| F-115-NAME-01 | "agent", "scenario" and "tool" already name model-driven concepts in `internal/agent`. The app vocabulary must not collide. | `bubbles.design` |
| F-115-EXTRACT-01 | **Resolved 2026-12-16 (owner decision 2, design delegated).** A schema-bound model extractor is allowed under "no agent" as the last resort only, and never in a render function or an action Function. Specified in §4.4, P-LADDER, P-CACHE, P-BUDGET, P-WAKE, R-115-21 to R-115-27 and SCN-115-015 to SCN-115-019. | closed |
| F-115-SUPPLY-01 | New dependencies (wazero, a TypeScript toolchain) need source locking and image vulnerability review. | `bubbles.devops` |
| F-115-FLAG-01 | No flag declared; bundle edits belong to `bubbles.train`. | `bubbles.train` |

**Resolved routes 2026-12-16** (from design.md "Conflicts Found In spec.md"):

- Item 5 (confidence threshold): resolved. The analyst meant the declared confidence field of the validated output, as the design reads it. Now stated in §4.4 step 3 and R-115-25.
- Item 6 (dedupe key): resolved. R-115-27 now names app id, source id, reason and input digest, with a failure signature in place of the digest for `source_repair`.
- Item 7 (`source.failing` trigger): resolved. Added to §4.1 `Trigger`, R-115-26, the Exposure Contract row and new SCN-115-020.
- Items 1 to 4: not routed to the analyst in this pass; they stay open in design.md.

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
| `observed.changed` and `source.failing` trigger consumption | internal | runtime trigger dispatcher, called by spec 118's event emitter | planned | This spec; event source is spec 118 |
| `agent.wake` effect | internal | runtime effect recorder; the queued task is read by external agents over MCP (read path set in design) | planned | This spec |

No row is `delivered`. Nothing here has been built.
