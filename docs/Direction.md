# Smackerel — Direction (plan of record)

**Decided:** 2026-12-14 by the owner. **Status:** Phase 0 done except the 108 OBSERVE window. Spec 109 read-only delivery started 2026-12-14 (Phase 1). Corrected 2026-12-14 after the same-day re-verification of 108, D25 and D28 (`6f4bad37`).
**Supersedes:** the product direction in [`Strategy.md`](Strategy.md), [`Product_Direction_2026-07-31.md`](archive/Product_Direction_2026-07-31.md) and [`Product_Delivery_Plan.md`](archive/Product_Delivery_Plan.md). Those documents remain the history and evidence record.
**Background:** [`Corpus_Pivot_Options_2026-12-14.md`](archive/Corpus_Pivot_Options_2026-12-14.md) (in this repository, with its same-day corrections), plus the owner's knowledge vault: `claude/reports/2026-12-14-smackerel-layered-platform-review.md`, `dsh/reports/2026-12-14-smackerel-corpus-pivot-options.md` and `dsh/reports/2026-12-14-smackerel-vs-muse-review.md`.

> **Next action:** spec 109 delivery (step 1.0), and plan the typed record store (step 1.1). Start the 108 OBSERVE window at the next deploy (step 0.4). The live checklist is in [§6](#6-next-actions-checklist). Open-work rows `R-DIR-*` track it.

---

## 1. What changed

Smackerel stops being a standalone product with its own screens. It becomes the **structured backend for the owner's agents** (Hermes, Nod, Muse, DSH, Claude):

- a **corpus** of observed, ingested data and authored, typed records
- an **app runtime**: deterministic logic, schema-bound extractors, triggers, and a run log
- an **authority plane**: grants, side-effect classes, an approval queue, egress rules and audit
- **effects and channels**: Telegram, calendar, Drive, vault export, and waking an agent
- **surfaces** rendered by [Ozhiva](https://github.com/pkirsanov/Ozhiva), as a host of its releases

Agents are the **authors and operators** of apps. They are not the engine apps depend on to run. The runtime never runs an agent loop. When a job needs judgment, it wakes an agent with a task and its context.

## 2. Target architecture

```text
Agents (many, concurrently) ──MCP──► L6 agent interface: corpus read · records · apps (branch/commit/run) · variants · approvals
                                     L5 surfaces: Ozhiva SurfaceDoc templates → PWA · MCP Apps · Telegram cards · vault .md
                                     L4 effects & channels: notify · calendar.write · drive.upload · vault.export · agent.wake
                                     L3 app runtime: manifest · functions (sandboxed) · extractors (LLM, I/O recorded) · triggers · run ledger
                                     L2 corpus: observed store (immutable, untrusted) │ record store (typed, authored, bitemporal) │ index
                                     L1 sources: connectors · Obsidian vault · Telegram in · capture
Cross-cutting: AUTHORITY (grants, side-effect classes, approval queue, egress, audit)
               HISTORY (git for app definitions; append-only event log for data; the run ledger joins them)
```

Binding rules:

1. **An app is a directory in a git repository on the Smackerel host.** It holds the manifest, schemas, extractors, functions, tests, surfaces and hooks. A branch is a variant or a what-if scenario. Promotion to `main` goes through the authority plane.
2. **Records are separate from app definitions.** Regenerating an app never overwrites data a person or agent wrote.
3. **Observed text never reaches code or effects directly.** It reaches them only through extractor output that has passed schema validation.
4. **Outbound effects** (anyone else, any website, any money) always wait in the approval queue. Effects classed `none` or `self` may be auto-approved by policy.
5. **Rollback means re-running an older code version on a data snapshot.** It never means restoring rows.
6. **Apps have no Bubbles spec packets.** An app's tests, manifest and success metric are its spec. The platform (L2–L4 and authority) follows full Bubbles process. Each app pays for the platform capability it first needs.

## 3. Phases

| Phase | Outcome | Bubbles work |
| --- | --- | --- |
| **0: Direction and triage** | The repository says what it is now, and every old spec is classified | Tag the current state. `bubbles.analyst` updates `Strategy.md`, `Product-Principles.md`, the constitution and the README. `bubbles.spec-review` triages every spec (§5). The owner approves. |
| **1: Safe data plane** | Agents can read the corpus over MCP, then write app-scoped records | **Spec 109 read-only is already in delivery** (full-delivery since 2026-12-14, starting at scope 1): finish and certify it as ratified. **Spec 108**: engineering is done; the owner starts the 14-day production OBSERVE window, rotates principals with unknowable grants, then runs the go/no-go query for ENFORCE. **D25** is fixed (session-derived identity, `internal/agent/tools/retrieval/tool.go:192`). **D28** stays instrumented behind the default-off shared-token flag, and removing it is decided after the OBSERVE window. New spec: **typed record store** (generic collections, schema versions, bitemporal history, provenance). New spec: **app-scoped MCP writes** (records only, never the observed corpus; through the authority plane) as a follow-up to 109, so the ratified 109 scope is not reopened mid-delivery. |
| **2: Minimal runtime plus app 1** | Card rewards runs as an app, and the bespoke code is deleted | New spec: **app runtime** (git app repository, manifest, TypeScript functions compiled to WebAssembly and run in the Go core (wazero), proved first on the card-rewards optimizer with a measured cold start and byte-identical replay, extractors with recorded I/O, cron and event triggers, run ledger). New spec: **authority plane** (side-effect classes, approval queue with Telegram approve/deny, egress, audit; supersedes 112). Port card rewards. Time box: about 6 weeks, otherwise re-plan the runtime on Windmill (review §5). |
| **3: Apps 2–6** | The Muse scenarios run as apps, and each adds one platform capability (§4) | Per app: build the platform capability through Bubbles, then the app itself (no spec packet). |
| **4: Ozhiva surfaces** | App screens render from a pinned Ozhiva release in the PWA and as MCP Apps | New spec: **Ozhiva host adapter**. This starts when Ozhiva cuts its first private release, and Phases 2–3 do not wait for it. Until then, apps deliver Telegram cards and Markdown in the vault. |

## 4. Apps, in order

Every app ports a working scenario. The Muse goal workspaces are the reference behaviour; their runs and ledgers show what the app must reproduce.

| # | App | Source | Platform capability it pays for | Done when |
| --- | --- | --- | --- | --- |
| 1 | **card-rewards** | Smackerel specs 083/092/097 (`internal/cardrewards`, `internal/web/cardrewards*`, migration 057) and Muse goal `ccmanager-monthly-best-card-update` | Record store, Gmail-promo extractor, deterministic optimizer with tests (including the points-are-not-cash rule), `calendar.write` effect, approval queue (card activations) | Monthly and on-new-promo runs replace the Hermes job's manual work, and the bespoke Go, web and tables are deleted |
| 2 | **retirement-tax-plan** | Muse goal `retirement-income-tax-plan-action-plan` (builder, verify and diff scripts, `expected_values.json`, template/instance rule, xlsx in Drive) | Protected authored inputs, **scenario branches** (COBRA year versus low-MAGI Marketplace year, Roth conversion), `drive.upload` of xlsx, run-at-snapshot replay | The template/instance rule is structural, your Drive edits can no longer be overwritten, and the scenarios are variants |
| 3 | **diet-health** | Muse goal `improve-health-with-diet-and-fitness` (FOOD_LOG, labs, InBody, diet framework). **Absorbs Smackerel meal plans and recipes.** | Inbound Telegram photo → nutrition extractor, daily and weekly aggregates against lab-derived targets, health-data sensitivity class (local inference only, spec 111) | Food posts become records, aggregates and targets are computed (not prose), and `internal/mealplan` and `internal/recipe` are retired |
| 4 | **returns** | Muse goal `return-cases-and-refunds` (RETURNS_LEDGER, daily check). **Absorbs Smackerel lists.** | Case state machine (accepted → shipped → received → refunded → bank-confirmed → closed), "silent unless there is an action" trigger, human confirmation as a step | The daily check is a no-agent run that wakes an agent only on new mail, and `internal/list` is retired |
| 5 | **market-models** | Muse goal `weekly-market-model-report` (P5–P8 modules, manual inputs, FRED fetches) and `market-brief-and-regime-tracking` | Declared egress for public data, freshness rules (missing input means a missing leg, never a guess), **shadow variants and promotion after validation** | Weekly rescore runs deterministically, and provisional models promote through variant comparison. *Open: the boundary with the QuantitativeFinance repository.* |
| 6 | **fuflo-comics** | Muse session `comic-about-rat-fuflo` (character bible, 4 episodes, 8-page PDFs, Drive folder) | Binary asset store (digest-addressed), generation workers, episode versions, a reader surface, publication behind approval | A new episode is produced as an app run with versioned assets |

Other Smackerel domain features fold into Muse scenarios instead of being ported as their own apps:

| Smackerel feature | Folds into | Code retired after |
| --- | --- | --- |
| Meal plans, recipes | diet-health (3) | App 3 reaches parity |
| Lists | returns (4) and errand reminders | App 4 reaches parity |
| Expenses | retirement-tax-plan (2) for the tax side; the Palm Springs rental-expense scenario later | App 2 reaches parity, and a rental-expense app exists |
| Recommendations | A later "watches and picks" app (Muse price watches, deal watches, weekend picks) | That app exists |

## 5. Spec triage (Phase 0 decides; this is the proposal)

| Fate | Specs |
| --- | --- |
| **Keep as platform** | 104 (ask-self-knowledge), 108 (grant enforcement), 110 (retrieval quality, evidence step only), 111 (portability and sensitivity), connector and pipeline specs |
| **Deliver as ratified** | 109 (read-only, in delivery); app-scoped writes become a new follow-up spec |
| **Superseded** | 112 (by the app manifest and authority plane), 105, 106, 107 and 100 (by agents plus Ozhiva surfaces) |
| **Retire when the replacing app reaches parity** | 083, 092, 097 (card rewards); 034 (expenses), 035 (recipes), 036 (meal planning), 028 (lists), 039 (recommendations) |
| **Decide later** | The built-in assistant front door (`internal/assistant`, about 25 K lines): agents now fill that role, and the Telegram transport stays |

Superseded and retired specs move out of the working tree and stay in git history and the pre-pivot tag. Code is deleted only after its replacement works.

## 6. Next-actions checklist

The owner ticks these; the matching open-work rows are deleted as they close.

- [x] **0.1** Tag the current state: `pre-platform-pivot-2026-12` on `645c1d36` (2026-12-14).
- [x] **0.2** `bubbles.analyst` and `bubbles.docs`: rewrite `Strategy.md`, `Product-Principles.md`, the constitution and the README to match this document, for owner approval.
- [x] **0.3** `bubbles.spec-review`: produce the triage list from §5, for owner approval; then archive the superseded and retired specs.
- [ ] **0.4** Owner starts the spec 108 production OBSERVE window (≥14 days), and rotates principals with unknowable grants. D25 is already fixed, and D28 is decided after the window.
- [ ] **1.0** Continue spec 109 (read-only MCP) scopes to certification. This work is already in delivery.
- [ ] **1.1** `bubbles.analyst`, `bubbles.design` and `bubbles.plan`: the typed record store spec, then the app-scoped MCP writes spec (follow-up to 109).
- [ ] **2.1** `bubbles.analyst`, `bubbles.design` and `bubbles.plan`: the app runtime spec and the authority plane spec.
- [ ] **2.2** Port card-rewards (app 1). Delete the bespoke implementation at parity.

## 7. Kill and re-plan triggers

- Phase 2 is not working end to end in about 6 weeks: move the runtime onto Windmill rather than growing it.
- No consumable Ozhiva release by the end of Phase 3: render agent HTML as MCP Apps directly, and treat Ozhiva as an upgrade path.
- 60 days after app 1, agents still write Markdown files instead of records: fix the agent interface before adding layers or apps.

## 8. Decisions (2026-12-14, delegated by the owner to "best for long term")

| Question | Decision |
| --- | --- |
| App logic language | **TypeScript compiled to WebAssembly**, hosted in the Go core by a pure-Go engine (wazero; Extism or a thin own layer, chosen in design). Types are generated from record schemas and checked before promotion. **Rust compiled to WebAssembly** for a shared library of trusted building blocks (decimal money math, dates, tax and finance formulas, statistics) and for apps that are stable and heavy. If the trial fails, the failure decides the fallback: if the JavaScript engine (QuickJS) is the problem, move more logic into Rust on WebAssembly; if the WebAssembly layer itself (host engine, replay, tooling) is the problem, switch app logic to Starlark, which runs in-process in Go. **CEL** for authority-plane policy conditions. Python stays in the ML sidecar only |
| Who authors app 1 | Claude Code in this repository; Hermes operates it |
| Approval channel | A Telegram approvals topic first; a PWA queue later |
| Market models | An app here (data and runtime). QuantitativeFinance keeps trading |
| Muse | Retires once Hermes reaches verified parity; no second author until variants exist |
| Spec 108 | Run OBSERVE (already the default, `corpus_grant_enforcement: false`). The ≥14-day window starts at the next production deploy; record the start date in spec 108 |
| Superseded specs | See [`specs/_archive/README.md`](../specs/_archive/README.md) |
