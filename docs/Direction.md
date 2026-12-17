# Smackerel — Direction (plan of record)

**Decided:** 2026-12-14 by the owner. **Direction refined:** 2026-12-15 by the owner (see [§9](#9-owner-agreed-direction-2026-12-15)); where §9 and an earlier section disagree, §9 governs and the earlier text is corrected below. **Status:** Phase 0 done except the 108 OBSERVE window. Spec 109 read-only delivery started 2026-12-14 (Phase 1). Corrected 2026-12-14 after the same-day re-verification of 108, D25 and D28 (`6f4bad37`). Planning packets 114 to 117 authored 2026-12-15 (requirements only). **Owner decisions 2026-12-16** recorded in [§9](#owner-decisions-2026-12-16); spec 118 requirements authored and specs 115 to 117 amended the same day (requirements only).
**Supersedes:** the product direction in [`Strategy.md`](Strategy.md), [`Product_Direction_2026-07-31.md`](archive/Product_Direction_2026-07-31.md) and [`Product_Delivery_Plan.md`](archive/Product_Delivery_Plan.md). Those documents remain the history and evidence record.
**Background:** [`Corpus_Pivot_Options_2026-12-14.md`](archive/Corpus_Pivot_Options_2026-12-14.md) (in this repository, with its same-day corrections), plus the owner's knowledge vault: `claude/reports/2026-12-14-smackerel-layered-platform-review.md`, `dsh/reports/2026-12-14-smackerel-corpus-pivot-options.md` and `dsh/reports/2026-12-14-smackerel-vs-muse-review.md`.

> **Next action:** spec 109 delivery (step 1.0), then design and plan specs 114 to 118 (step 1.1). Start the 108 OBSERVE window at the next deploy (step 0.4). The v1 goal is the card-rewards wallet as a frozen app, shown in the shell from a browser, with an activation approved there ([§9](#9-owner-agreed-direction-2026-12-15)). The live checklist is in [§6](#6-next-actions-checklist). Open-work rows `R-DIR-*` track it.

---

## 1. What changed

Smackerel stops being a standalone product with its own screens. It becomes the **structured backend for the owner's agents** (Hermes, Nod, Muse, DSH, Claude):

- a **corpus** of observed, ingested data and authored, typed records
- an **app runtime**: deterministic logic, schema-bound extractors, triggers, and a run log
- an **authority plane**: grants, side-effect classes, an approval queue, egress rules and audit
- **effects and channels**: Telegram, calendar, Drive, vault export, and waking an agent
- **surfaces** rendered by [Ozhiva](https://github.com/pkirsanov/Ozhiva), as a host of its releases, inside one generic **app shell** that Smackerel serves

Agents are the **authors and operators** of apps. They are not the engine apps depend on to run. A promoted app's logic and UI are frozen and work with no AI agent at run time. The runtime never runs an agent loop. When a job needs judgment, it wakes an agent with a task and its context.

## 2. Target architecture

```text
Agents (many, concurrently) ──MCP──► L6 agent interface: corpus read · records · apps (branch/commit/run) · variants · approvals
                                     L5 surfaces: one generic app shell (Smackerel-served) renders Ozhiva surfaces from a pinned release · vault .md · MCP Apps later · Telegram alerts optional
                                     L4 effects & channels: notify · calendar.write · drive.upload · vault.export · agent.wake
                                     L3 app runtime: manifest · functions (sandboxed) · extractors (parser first, model last, I/O recorded) · triggers · run ledger
                                     L2 corpus: observed store (immutable, untrusted) │ record store (typed, authored, bitemporal) │ index
                                     L1 sources: connectors · Obsidian vault · Telegram in · capture
Cross-cutting: AUTHORITY (grants, side-effect classes, approval queue, egress, audit)
               HISTORY (git for app definitions; append-only event log for data; the run ledger joins them)
```

Binding rules:

1. **An app is a directory in a git repository on the Smackerel host.** It holds the manifest, schemas, extractors, functions, tests, surfaces and hooks. A branch is a variant or a what-if scenario. Promotion to `main` goes through the authority plane.
2. **Records are separate from app definitions.** Regenerating an app never overwrites data a person or agent wrote.
3. **Observed text never reaches code or effects directly.** It reaches them only through extractor output that has passed schema validation.
4. **Outbound effects** (anyone else, any website, any money) always wait in the approval queue. Effects classed `none` or `self` may be auto-approved by policy. The queue is decided in the shell, in a confirmation the host renders. Telegram is never required.
5. **Rollback means re-running an older code version on a data snapshot.** It never means restoring rows.
6. **Apps have no Bubbles spec packets.** An app's tests, manifest and success metric are its spec. The platform (L2–L4, authority, shell) follows full Bubbles process. Each app pays for the platform capability it first needs. Retiring an app's bespoke code gets a platform cutover packet (for card rewards: spec 117).
7. **No AI-authored script runs in a browser.** Only released Ozhiva code and first-party shell code run there. Agents author data, schemas, app logic (TypeScript on WebAssembly, §8) and surfaces as data produced by app logic.

## 3. Phases

Ordered around the v1 critical path ([§10](#10-critical-path-and-cross-repository-dependencies)). Phases 1 and 2 need no owner input. Phase 4 has two halves: the unblocked half runs with Phases 1 and 2, and the rendering half waits for an Ozhiva release.

| Phase | Outcome | Bubbles work |
| --- | --- | --- |
| **0: Direction and triage** | The repository says what it is now, and every old spec is classified | Tag the current state. `bubbles.analyst` updates `Strategy.md`, `Product-Principles.md`, the constitution and the README. `bubbles.spec-review` triages every spec (§5). The owner approves. |
| **1: Safe data plane** | Agents can read the corpus over MCP, and apps can keep typed records | **Spec 109 read-only is already in delivery**: finish and certify it as ratified. **Spec 108**: engineering is done; the owner starts the 14-day production OBSERVE window, rotates principals with unknowable grants, then runs the go/no-go query for ENFORCE. **D25** is fixed (`internal/agent/tools/retrieval/tool.go:192`). **D28** stays instrumented behind the default-off shared-token flag. **Spec 114 typed record store** (requirements authored 2026-12-15): generic collections, schema versions, bitemporal history, provenance, snapshots. **App-scoped MCP writes** stay a later follow-up to 109 and are **not on the v1 critical path**. |
| **2: App runtime** | A frozen, promoted app runs with no agent | **Spec 115 app runtime** (requirements authored 2026-12-15): git app repository, manifest, TypeScript compiled to WebAssembly on wazero, frozen promoted versions, render functions and action declarations, extractors with recorded I/O, triggers, run ledger. Proved first on the card-rewards optimizer with a measured cold start and byte-identical replay. Time box: about 6 weeks, otherwise re-plan on Windmill (review §5). |
| **3: App shell and approval queue** | The owner can see apps and decide proposals from a browser | **Spec 116** (requirements authored 2026-12-15). Unblocked scopes first: persisted approval queue with argument digest and host-owned confirmation, first-party shell chrome, session auth with the mutation trust guard, network exposure preconditions and a start-up exposure-readiness gate (normal network operations; the first deployment is on the tailnet on the owner's deploy host, owner decision 6 of 2026-12-16), share-to-capture kept, optional Telegram alert, Tier 1 contract rendering and the development candidate mode (development hosts only). Blocked scopes: release consumption of the pre-release, the Go host adapter, rendering app screens with the Ozhiva host kit. This replaces the earlier "Telegram approvals first, PWA queue later". |
| **4: Card-rewards cutover (v1 done)** | Card rewards runs as a frozen app, shown in the shell, with an activation approved there; the bespoke code is deleted | **Spec 117** platform cutover packet (requirements authored 2026-12-15, amended 2026-12-16): data migration, parity acceptance, deletion. Blocked on Phase 3 rendering, so on an Ozhiva release. **Spec 118** change-aware source acquisition (requirements authored 2026-12-16) is on the app-1 path (on-new-promo runs, deleting the bespoke connector), **not** on the v1 demo path. |
| **5: Apps 2–6** | The Muse scenarios run as apps, and each adds one platform capability (§4) | Per app: build the platform capability through Bubbles, then the app itself (no spec packet). |
| **6: Later** | App-scoped MCP writes; MCP Apps projection (secondary, after the first version; settled shape owner-stated 2026-12-16: the MCP App runs Ozhiva's released renderer in the chat host, fed by the same app render function, so it stays script-free; its buttons only prepare or queue an ActionProposal; confirmation happens only in the Smackerel shell); activation evidence confirmation (spec 117 Non-Goals); retire old PWA pages with no replacement app as replacements arrive | Separate specs when scheduled. No MCP Apps spec is created now. |

## 4. Apps, in order

Every app ports a working scenario. The Muse goal workspaces are the reference behaviour; their runs and ledgers show what the app must reproduce.

| # | App | Source | Platform capability it pays for | Done when |
| --- | --- | --- | --- | --- |
| 1 | **card-rewards** | Smackerel specs 083/092/097 (`internal/cardrewards`, `internal/web/cardrewards*`, migration 057) and Muse goal `ccmanager-monthly-best-card-update` | Record store, change-aware source acquisition (spec 118: page, feed, mail and owner-capture sources; unchanged sources cost nothing) plus the extraction ladder (spec 115: parser first, schema-bound model last, cached, bounded `agent.wake`), deterministic optimizer with tests (including the points-are-not-cash rule), `calendar.write` effect, approval queue (card activations), a wallet screen in the shell | The wallet shows in the shell from a browser, an activation is approved there, monthly and on-new-promo runs replace the Hermes job's manual work, and the bespoke Go, web and tables are deleted (spec 117) |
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

Superseded and retired specs move out of the working tree and stay in git history and the pre-pivot tag. Code is deleted only after its replacement works. The old static PWA pages (`web/pwa/`) retire when a shell replacement reaches parity; **share-to-capture is kept** (`web/pwa/manifest.json` `share_target`, `POST /pwa/share`). Many old pages (photos, drive rules, connectors, model connections, wiki) have no replacement app, so they stay until one exists (finding F-116-RETIRE-01).

## 6. Next-actions checklist

The owner ticks these; the matching open-work rows are deleted as they close.

- [x] **0.1** Tag the current state: `pre-platform-pivot-2026-12` on `645c1d36` (2026-12-14).
- [x] **0.2** `bubbles.analyst` and `bubbles.docs`: rewrite `Strategy.md`, `Product-Principles.md`, the constitution and the README to match this document, for owner approval.
- [x] **0.3** `bubbles.spec-review`: produce the triage list from §5, for owner approval; then archive the superseded and retired specs.
- [ ] **0.4** Owner starts the spec 108 production OBSERVE window (≥14 days), and rotates principals with unknowable grants. D25 is already fixed, and D28 is decided after the window.
- [ ] **1.0** Continue spec 109 (read-only MCP) scopes to certification. This work is already in delivery.
- [x] **1.1a** `bubbles.analyst`: requirements for specs 114 (record store), 115 (app runtime), 116 (app shell and approval queue) and 117 (card-rewards cutover), 2026-12-15. Requirements only; not hardened.
- [ ] **1.1a2** (authored, awaiting owner review; the owner ticks) `bubbles.analyst`, 2026-12-16: owner decisions of 2026-12-16 recorded (§9); spec 118 (change-aware source acquisition) requirements authored; specs 115, 116 and 117 requirements amended. Authored only: not designed, not planned, not hardened, not delivered.
- [ ] **1.1b** `bubbles.design` then `bubbles.plan` for 114, 115, 116, 117 and 118, in that order (118 after 115). Unblocked 116 scopes before rendering scopes. Design and plan updates for the 2026-12-16 decisions count as authored only until each packet reaches `specs_hardened`.
- [ ] **1.1c** App-scoped MCP writes spec: later follow-up to 109, not on the v1 critical path.
- [ ] **2.1** Deliver 114, then 115, then the unblocked scopes of 116 (Ozhiva-independent work).
- [ ] **2.2** After an Ozhiva release exists: 116 rendering scopes, then spec 117 cutover. Delete the bespoke card-rewards implementation only after the owner accepts parity.
- [ ] **2.3** Deliver spec 118 for app-1 completion (not on the v1 demo path). The bespoke card-rewards connector is deleted only after a 118 source replaces it.

## 7. Kill and re-plan triggers

- Phase 2 is not working end to end in about 6 weeks: move the runtime onto Windmill rather than growing it.
- No consumable Ozhiva release about 8 weeks after the owner supplies the release inputs (HC-1 to HC-9, [§11](#11-owner-items)): do not fall back to agent-authored HTML or script, because that violates the no-AI-authored-script rule. Instead review what in the release process blocks, and the owner decides whether to wait longer. Development candidate mode (§10) lets rendering be exercised meanwhile on development hosts only: `ozhiva.consumption_mode` (`release` | `dev-candidate`) has no default, `dev-candidate` is refused in production and by the knb production adapter, every page shows a persistent "development candidate, not a release" notice, nothing rendered under it counts as v1 evidence, and it ends at the first pre-release or 2027-03-31 (proposed; OD-031-7 in Ozhiva, OD-116-7 in Smackerel). Smackerel still delivers the queue, records and runtime, which do not depend on the release.
- 60 days after app 1, agents still write Markdown files instead of records: fix the agent interface before adding layers or apps.

## 8. Decisions (2026-12-14, delegated by the owner to "best for long term")

| Question | Decision |
| --- | --- |
| App logic language | **TypeScript compiled to WebAssembly**, hosted in the Go core by a pure-Go engine (wazero; Extism or a thin own layer, chosen in design). Types are generated from record schemas and checked before promotion. **Rust compiled to WebAssembly** for a shared library of trusted building blocks (decimal money math, dates, tax and finance formulas, statistics) and for apps that are stable and heavy. If the trial fails, the failure decides the fallback: if the JavaScript engine (QuickJS) is the problem, move more logic into Rust on WebAssembly; if the WebAssembly layer itself (host engine, replay, tooling) is the problem, switch app logic to Starlark, which runs in-process in Go. **CEL** for authority-plane policy conditions. Python stays in the ML sidecar only |
| Who authors app 1 | Claude Code in this repository; Hermes operates it |
| Approval channel | **Corrected 2026-12-15:** the approval queue is decided in the Smackerel shell, in host-rendered confirmation. Telegram is optional alerts only and never required. (Earlier text said Telegram first, PWA later.) |
| Market models | An app here (data and runtime). QuantitativeFinance keeps trading |
| Muse | Retires once Hermes reaches verified parity; no second author until variants exist |
| Spec 108 | Run OBSERVE (already the default, `corpus_grant_enforcement: false`). The ≥14-day window starts at the next production deploy; record the start date in spec 108 |
| Superseded specs | See [`specs/_archive/README.md`](../specs/_archive/README.md) |
| Surfaces (2026-12-15) | One generic app shell, served by Smackerel with a pinned released Ozhiva. The Ozhiva core runs in the Smackerel host server (Go), the browser runs the DOM/SVG profile. MCP Apps is secondary and after the first version. **Settled later shape (owner-stated 2026-12-16):** the MCP App runs Ozhiva's released renderer in the chat host, fed by the same app render function; its buttons only prepare or queue an ActionProposal; confirmation stays in the Smackerel shell |

---

## 9. Owner-agreed direction (2026-12-15)

This supersedes conflicting earlier wording in this document and its siblings.

1. Agents (Claude, Hermes, others) author and change apps. A promoted app's logic and UI are frozen and work with no AI agent at run time.
2. Smackerel serves **one generic app shell** with a pinned, released Ozhiva, rendering remotely the way the Ozhiva demo does (a host server behind the browser). It is reachable from a browser on another machine or phone.
3. The shell is fully self-contained: screens, interactions (as ActionProposals) and the approval queue work in it. Telegram is optional alerts only. MCP Apps is secondary and comes after the first version. Old PWA pages retire; share-to-capture stays. The shell may be installable as a PWA.
4. **First version (v1):** the card-rewards wallet as a frozen app, shown in the shell from a browser, including approving a card activation in the shell.
5. No AI-authored scripts in the browser. Only released Ozhiva code and first-party shell code run there. Agents author data, schemas, app logic (TypeScript on WebAssembly, §8) and surfaces as data produced by app logic.
6. Ozhiva delivers a private release Smackerel can use (its specs 025 and 027 narrowed to a single owner), and the Ozhiva demo showcases 100 percent of delivered features. (2026-12-16, owner decision 5: that private release is a pre-release channel consumed by Smackerel; the public release stays Ozhiva's eventual public release.)

**Network exposure (decided 2026-12-16, owner decision 6).** Smackerel is designed for normal network operations, starting on the tailnet on the owner's deploy host: the shell and APIs are safe on any network they are placed on, and network position is never trust. The deploy adapter chooses the exposure; the product enforces its preconditions (spec 116 R-116-22 to R-116-32). This replaces the earlier "tailnet-only DEFAULT" wording.

### Shared contracts (same wording in both repositories)

- **App surface template.** A frozen app's screen is its deterministic render function: record snapshot in, Ozhiva surface operations (data only) out. Ozhiva `templates.instantiate` re-binds resource references only, so it may carry layout with resource slots but does not by itself show record values.
- **Snapshot binding.** The host reads records at one snapshot, issues an immutable resource handle (digest, schema identity, snapshot identity, provenance, expiry), and every rendered revision and proposal records the app version and that snapshot identity.
- **ActionProposal.** An interaction prepares an Ozhiva `ActionProposal/v1` for a host-registered action. It never confirms or executes. The host keeps the argument values, checks them against the argument digest, shows its own confirmation outside the surface, executes at most once, and links a receipt.
- **Release consumption.** A host uses one immutable Ozhiva release from a channel it may read (pre-release or public), pinned by root digest and verified with `release consume` under a trust policy and signer policy. Verification does not depend on the network used. It never vendors, copies, path-references or patches Ozhiva source. A test-key or development candidate is not a release on any channel. A development host may exercise a development candidate kit only under the written, time-limited exception in Ozhiva spec 031.

### Premise corrections (checked 2026-12-15)

| Earlier wording or assumption | What the repositories show | Source |
| --- | --- | --- |
| "Wasm core and profile in the browser" (owner wording 2026-12-15) | In the Ozhiva demo the core runs in the **host server**. The browser loads only the DOM/SVG profile and talks to the host over HTTP and server-sent events. The plan follows the demo. The owner may override. | Ozhiva `demo/core.mjs:421`, `demo/viewer.html`, `demo/server.mjs` |
| A data-driven screen is "a template plus data" | Templates re-bind resource references only; text and marks are fixed, and the profile does not draw bound resource records. The app's render function must emit the operations from a snapshot. | Ozhiva `crates/ozhiva-surface-core/src/template.rs` |
| An interaction can confirm or run an action | `ActionProposal/v1` offers prepare, inspect, cancel and link-receipt only, and holds an argument digest, never values. Confirmation is host UI. | Ozhiva `crates/ozhiva-surface-core/src/action.rs` |
| The demo can be reused as the host | It is Node, binds `127.0.0.1` only and says it is not a product server. Smackerel keeps the Go core as the only orchestrator, so the host side is Go. Running the core under wazero is plausible (the module imports nothing) but **unproven**; wazero is not in `go.mod`. | Ozhiva `demo/server.mjs:14,59`, `packages/ozhiva-core-loader/src/index.ts:75`; `go.mod` |
| Owner inputs alone produce a release | `release publish --profile release` has no signer, the pinned trust anchors are empty, the registry client is loopback-only with no credential, and the release workflow runs on a hosted runner that cannot reach an owner-held token. Repository work is also needed (Ozhiva spec 031, proposed). Spec 025's audit verdict is REWORK_REQUIRED. | Ozhiva `crates/ozhiva-release-tool/src/publish_cli.rs`, `trust.rs`, `.github/workflows/release.yml`, `specs/025-*/report.md` |
| Telegram approves, PWA queue later | Reversed: the shell queue first, Telegram optional alert. | §9 item 3 |
| "No Ozhiva release by Phase 3: render agent HTML as MCP Apps" | Removed: it breaks the no-AI-authored-script rule. | §9 item 5, §7 |
| Browser sign-in already gives a per-user session for new routes | `webAuthMiddleware` admits only the shared token. The per-user request authenticator and the CSRF/Origin guard exist but have no non-test caller; BUG-070-001 is `blocked`. Shell mutations need them. | `internal/api/router.go:915-950`, `internal/auth/request_authenticator.go:115`, `internal/api/mutation_trust_guard.go`, `specs/070-*/bugs/BUG-070-001-*/state.json` |
| Approving a card activation acts at the card issuer | Activation is a flag in Smackerel's own tables. Nothing contacts an issuer. **Decided 2026-12-16 (owner decision 3):** in v1, approving `offer.record_activation` records that the owner activated the offer at the issuer, with a plain statement that Smackerel does not contact the issuer. Evidence confirmation and no-sign-in issuer activation are a later spec. | `internal/cardrewards/types.go` (`Offer.Activated`), `internal/web/cardrewards.go:486-494`; spec 117 §1, §4.1 |
| "Old PWA pages retire at parity" covers the whole PWA | About 60 files of pages exist (assistant, wiki, photos, drive, connectors, model connections). Only the card wallet gets a replacement in v1. | `web/pwa/` |
| Existing code already has an approval queue | Only conversation-scoped confirm cards and a photo action token exist. Neither persists arguments and a digest for a later decision. | `internal/assistant/confirm/machine.go`, `internal/api/photos_actions.go` |
| "Frozen, no agent" excludes the model | A schema-bound model extractor call is not an agent loop. **Decided 2026-12-16 (owner decision 2):** a model extractor is allowed as the last resort only, after a deterministic parser, cached by input digest, budgeted, and never in render or action. Change-aware acquisition means unchanged sources cost no model call. Screens and approvals work with no model. | `internal/cardrewards/extract.go`, `internal/cardrewards/pipeline.go:257-286`; spec 115 §4.4, spec 118 |

### Owner decisions 2026-12-16

Each answer below is **owner-stated 2026-12-16** and quoted once, verbatim. Where the owner delegated ("design for best ..."), the design is Smackerel's, made under that delegation. These supersede conflicting earlier wording in this document, including §9 above and §10 to §12.

| # | Question | Owner answer (verbatim) | Now specified in |
| --- | --- | --- | --- |
| 1 | MCP Apps after v1 | "AGREED" to this shape: the MCP App runs Ozhiva's released renderer inside the chat, fed by the same app render function, so it stays script-free; buttons in it only prepare or queue an ActionProposal; confirmation still happens in the Smackerel shell. Not v1; no spec is created now. | §3 Phase 6, §8 Surfaces row; spec 116 Non-Goals item 1 |
| 2 | Promo acquisition, and a model extractor under "no agent" (F-115-EXTRACT-01, F-117-EXTRACT-01, OD-117-5) | "promos some coming from email, some need to be read online (email not rich enough?), this may need agent, or just script scanning email and agent just scans email for changes time to time... this need to be designed as best solution, we want to minimize agent use if agent don't need to be involved... design for best solution" | New spec 118 (change-aware source acquisition, L1 to L2); spec 115 §4.4 and R-115-21 to R-115-27 (extraction ladder, cache, `observed.changed`, bounded `agent.wake`); spec 117 R-117-10, R-117-18 |
| 3 | Activation meaning (F-117-ACTIV-01) | "design for best long term and what makes sense in v1" | Spec 117 §1, §4.1, R-117-08, R-117-16, R-117-17; long-term path in spec 117 Non-Goals item 2 |
| 4 | Release inputs, and a dev-only exception to consume a test-key candidate | "same as 3" | §10 below; spec 116 §3.1 (three rendering tiers), R-116-33 to R-116-39 |
| 5 | Public versus private release | "private would be just pre-release available to smackerel" | §11 item 6; spec 116 R-116-34, F-116-RELEASE-01 |
| 6 | Network exposure | "we need normal network operations in general, starting from tailscale network as [the owner's deploy host] hosted there" (the host name is replaced by a placeholder: the repository may not name it) | §9 network paragraph, §11 item 7, §12; spec 116 R-116-10, R-116-22 to R-116-32, SCN-116-011, P-EXPOSURE-READY |

Placement of decision 2, in short: acquisition is a new platform packet (118) because Direction §2 puts sources in L1 and the observed store in L2, spec 115 has a time box (§7) it must not dilute, spec 117 may not add capabilities, and apps 4 and 5 reuse it (§4). Card rewards pays for it first. Neither 118 nor email promo acquisition is on the v1 demo path; both are on the app-1 "done when" path.

**Shared-text update (2026-12-17).** The "Release consumption" shared contract above was updated 2026-12-17 to the coordinator's reconciled wording (channel, network independence, development candidate exception). The identical edit in Ozhiva's `docs/Direction.md` is pending.

## 10. Critical path and cross-repository dependencies

### Dependency table (same content in both repositories)

| Id | Needs | From |
| --- | --- | --- |
| X1 | Smackerel 116 rendering scopes | Ozhiva 030 host kit in a published release |
| X2 | A published release | Ozhiva 025 (audit findings closed), 031, 027, owner inputs HC-1..HC-9 |
| X3 | Ozhiva 030 release role | Ozhiva 025 manifest amendment |
| X4 | Smackerel 116 approval queue execution | Smackerel 115 declared actions, 114 records |
| X5 | Smackerel 117 cutover | Smackerel 114, 115, 116 |
| X6 | Private registry (zot, pre-release channel) on the owner's host | knb (deploy adapter repo) |
| X7 | Smackerel development candidate mode (development hosts only, refused in production) | Ozhiva 031 development candidate kit (FR-031-016) |

### Critical path

- **A (no owner input needed, runs in parallel):** Smackerel 114 -> 115 -> 116 unblocked scopes. Ozhiva 025 audit fixes -> 030 -> 031 mechanism with test keys.
- **B (owner inputs):** HC facts -> 031 real-key scopes -> 027 publication -> X1 -> 116 rendering scopes -> 117 cutover (v1 done).

**Stated plainly.** Without HC-1 to HC-7 and HC-9, no release exists. A test-key candidate is not a release. So Smackerel's Ozhiva rendering scopes, and therefore the v1 browser demo, cannot complete until the owner supplies those inputs and the repository work in Ozhiva specs 025, 030, 031 and 027 is done. Everything in path A can proceed now.

**Development candidate mode (owner-delegated 2026-12-16, decision 4).** This replaces the earlier "PROPOSED, needs the owner's explicit approval" paragraph and the earlier "test tier" wording. Rendering has three tiers (spec 116 §3.1): Tier 1 contract rendering with no Ozhiva code; Tier 2, development candidate mode, which consumes an Ozhiva development candidate kit (Ozhiva spec 031, FR-031-016) with `release consume --profile test:<label>` on development and disposable test hosts only; Tier 3, the pinned pre-release. Its controls: an explicit consumption-mode setting with no default (`ozhiva.consumption_mode`, `release` | `dev-candidate`); start-up refuses `dev-candidate` in production, and the knb production adapter refuses it too; every page shows a persistent "development candidate, not a release" notice; every revision records the mode and candidate digest; nothing rendered under it counts as v1 evidence. It ends at its sunset: the first pre-release or 2027-03-31, whichever is first (proposed; owner item OD-031-7 in Ozhiva, OD-116-7 in Smackerel). Its integrity rests only on pinned digests, because test keys derive from public labels. It does not satisfy the host boundary and is not a release. The v1 demo still needs a real pre-release.

**v1 consumer path.** The host copies the pinned root and its referrers with an OCI client over the tailnet into a local layout, then runs `release consume --source layout:<dir>`. Ozhiva's proof PS-031-18 (a layout written by a standard OCI client consumes) is not yet run.

**Shared-text update (2026-12-17).** Rows X6 and X7 in the dependency table were updated 2026-12-17 to the coordinator's reconciled wording. The identical edit in Ozhiva's `docs/Direction.md` is pending.

## 11. Owner items

None of these is decided by this document. Items marked **Decided 2026-12-16** were decided by the owner ([§9](#owner-decisions-2026-12-16)); numbering is kept.

1. **Ed25519 hardware token:** model and custody (HC-1, HC-3).
2. **Trust anchors:** approval to populate them (HC-2).
3. **Registry:** coordinate, tag policy, credentials and custody, and the ingest choice DG-027-001 (HC-4 to HC-6). A registry on the owner's deploy host (knb target) was recorded 2026-12-14. Hosting is knb's work (X6).
4. **Publication run:** where it executes so it can use the token, and authorising it (HC-7).
5. **Advisory data:** source authority, snapshot and time source (HC-9). Review of the HC-8 generators.
6. **"Public" versus private release.** **Resolved 2026-12-16 (decided), 2026-12-17 (adopted in Ozhiva):** the private-registry release is a pre-release channel consumed by Smackerel; the public release stays Ozhiva's eventual public release. Ozhiva constitution 3.2.0 defines the pre-release channel under its Principle 9. Smackerel verifies a pre-release exactly like a release (spec 116 R-116-34).
7. **Network exposure.** **Resolved (decided 2026-12-16):** normal network operations; the first deployment is on the tailnet on the owner's deploy host; the product enforces exposure preconditions (spec 116 R-116-22 to R-116-32). Still open inside it: whether `/pwa/share` stays unauthenticated under `private_network` (F-116-SHARE-01).
8. **Ozhiva constitution authority for specs 030 and 031.** **Resolved 2026-12-17:** Ozhiva constitution 3.2.0 admits Ozhiva specs 030 and 031. ODR-013 (re-cut trains by phase) remains Ozhiva's open item in `OZH-R-002`; ODR-007 to ODR-012 were decided 2026-12-07 (Ozhiva `docs/Direction.md`).
9. **Browser-side core wording.** The plan has the core in the host server, as in the demo (§9 corrections). The owner may override.
10. **Model extractor under "no agent".** **Decided 2026-12-16:** allowed as the last rung of the extraction ladder only, never in render or action (spec 115 §4.4; F-115-EXTRACT-01 and F-117-EXTRACT-01 closed).
11. **Activation meaning.** **Decided 2026-12-16:** v1 approval records the owner's attestation that he activated at the issuer and does not contact the issuer (spec 117 §4.1; F-117-ACTIV-01 closed). A later issuer-side path needs an owner decision on storing sensitive inputs (F-117-ACTIV-LT-01).
12. **Old PWA pages.** Decide per page which retire, which stay (spec 116 F-116-RETIRE-01).
13. **Calendar effect class** for card-rewards (spec 117 F-117-CAL-01).

## 12. PROPOSED constitution changes (not applied)

The constitution's Platform Direction Amendment is dated 2026-12-14 and is not edited here. If the owner agrees, a new dated amendment would add:

- **PROPOSED:** a promoted app's logic and UI are frozen and run with no AI agent at run time.
- **PROPOSED:** no AI-authored script runs in a browser; only released Ozhiva code and first-party shell code do.
- **PROPOSED:** the host consumes one pinned Ozhiva release and never vendors, copies, path-references or patches it.
- **PROPOSED:** an approval is decided in host-rendered UI; Telegram is optional alerts only.
- **PROPOSED:** the product is safe on any network it is placed on; network position is never trust; the core refuses to start when the preconditions for its declared exposure are not met (owner decision 6, 2026-12-16; replaces the earlier "tailnet-only by default" proposal).
