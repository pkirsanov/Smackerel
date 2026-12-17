# Report: 116-app-shell-and-approval-queue

Planning record only. Nothing here is execution evidence: no product code was written, no test was run, no scope is Done, no DoD item is checked, nothing is certified.

## Summary

- Packet: `specs/116-app-shell-and-approval-queue`. Status stays `not_started`; mode `product-to-planning`.
- Scopes planned: 15 (7 Blocked, 8 Not Started). Scenarios in the manifest: 21.
- Planning run: 2026-12-15T22:16:39Z. An earlier planning attempt was cut off by a rate limit before writing anything.
- Blocked scopes and what blocks them: SCOPE-09 ['AUTH']; SCOPE-10 ['AUTH']; SCOPE-11 ['REL']; SCOPE-12 ['REL']; SCOPE-13 ['REL']; SCOPE-14 ['REL']; SCOPE-15 ['OWNER:F-116-RETIRE-01', 'REL'].

- **Amended 2026-12-17** by `bubbles.plan` (planning only, status unchanged): scopes now 21 (10 Blocked, 11 Not Started); scenarios in the manifest now 28. Added: SCOPE-16 to SCOPE-21; SCOPE-06 rewritten. See PR-16 and the 2026-12-17 guard rows below.

## Authorship

| Artifact | Author | Note |
|---|---|---|
| `spec.md` | bubbles.analyst | Not edited by planning. |
| `design.md` | bubbles.design | Not edited by planning. |
| `scopes.md`, `scenario-manifest.json`, `report.md`, `uservalidation.md` | bubbles.plan | Written in this run. |
| `state.json` | analyst (original), bubbles.plan (planning fields) | `scopes`, `execution`, `executionHistory` entry added; `certification.*` untouched. |

No owner approval, ratification or acceptance is claimed anywhere. Every default taken for an open owner question is labelled PROPOSED in `scopes.md`.

## Reconciliation Log

Each item is a documented planning reconciliation. No owner question is decided.

### PR-01 117 deletion list is incomplete

The 117 design lists the files to delete. Checked against the tree, these are missing from it and are now in SCOPE-06 (deletion guard) and SCOPE-12 (deletion): `ml/app/card_categories.py` and `ml/tests/test_card_categories.py`; the three Go tests (`tests/integration/card_rewards_migration_test.go`, `tests/integration/cardrewards_extract_test.go`, `tests/e2e/cardrewards_api_test.go`); ten Playwright specs `web/pwa/tests/cardrewards_*.spec.ts` (the design lists five); card cases in `chaos_saga_20260702`, `coherent_appearance`, `coherent_foundation_canary`, `synthesis_truth`, `unified_journey`; `docs/Development.md`. Also found and not listed anywhere: `scripts/runtime/go-integration.sh:53` (names `./internal/cardrewards/...`), `scripts/commands/config.sh` (CARD_REWARDS_* keys), `config/acceptance/fault-profiles.v1.yaml:169-172`, `docs/smackerel.md`, `ml/tests/test_synthesis.py`, `ml/tests/fixtures/card_rewards_missing_concepts.json`. One listed spec, `qf_decisions_surface.spec.ts`, has no card reference by grep and is flagged for the executor to re-check. `cardrewards_invites.spec.ts` belongs to spec 093 and is excluded from deletion. No spec.md was edited; the owner of spec.md should fold the list in.

### PR-02 /admin/invites must move before deletion

`internal/web/cardrewards.go:210-218` registers `/admin/invites` (spec 093) inside `CardRewardsWebHandler`. Deleting the handler would remove spec 093 behaviour. 117 SCOPE-01 re-homes it first, with planning-added scenario SCN-117-015 (not in spec.md, see F-PLAN-ADD-01). Spec 093's `cardrewards_invites.spec.ts` asserts an "Account Invites" link on `/cards/admin` (SCN-093-13); that assertion cannot pass unchanged once `/cards/admin` is deleted (finding F-PLAN-117-02, route to the owner of spec 093; specs 109, 111, 112 and 093 are not edited here). Scope numbers are execution priority; the order that actually gates work is the `Depends On` edges.

### PR-03 Calendar effect executor and Google credential have no home

`internal/cardrewards/gcal_client.go` is deleted by 117, so the `calendar.write` executor and the Google credential would have no owner. 116 gets SCOPE-04 (effect executor and calendar adapter) with planning-added scenarios SCN-116-019 and SCN-116-020; 117 SCOPE-09 (calendar delivery as an app effect) depends on it. The 117 non-goal is read as no NEW platform capability beyond 114 to 116, which this respects. The effect class stays an owner decision (F-117-CAL-01); SCOPE-09 is Blocked on it.

### PR-04 Gmail-promo wording

The code scrapes issuer pages; it does not read Gmail promo mail. The scopes say issuer-page scraping. spec.md still carries the wrong wording (analyst-owned).

### PR-05 SCN-115-011 'HTML or script refused' is not implementable

The platform renders no HTML. The scenario is planned with the design wording (the render contract refuses payloads outside the declared view kinds). The manifest entry records the reword in its `origin` note. spec.md still has the old text.

### PR-06 114 versus spec 111 design status

Spec 111's design is decided; what blocks 114 SCOPE-08 is delivery and manifest finding F-111-MANIFEST-01. 114 SCOPE-08 is Blocked on `[111]`. Spec 111 is not edited.

### PR-07 Ozhiva spec 028 scopes 6-7, FR-030-009, conformance vectors

Read-only check of the Ozhiva repo: `specs/030-host-kit/spec.md` makes FR-030-009 depend on 028 Scopes 6 and 7; `specs/028-agent-drawing-loop/scopes.md` shows scopes 1 to 5 Done and 6, 7, 8 Not Started. No host-wire conformance vectors exist (the only vector files are profile vectors, e.g. `packages/ozhiva-dom-svg-profile/src/vector.ts`), so the `Conformance vectors` in the 116 design are a planned artifact, not an existing one. Spec 025's report verdict is REWORK_REQUIRED (2026-12-07). 116 SCOPE-14 names all of this. Nothing in Ozhiva was edited.

### PR-08 Interim promotion rule and card-rewards outbound class

Interim promotion (115 SCOPE-05) applies only to apps with no `outbound` action class; an app with an `outbound` action waits for queued promotion (116 SCOPE-10, Blocked on `[AUTH]`). Whether the card-rewards calendar effect is `outbound` is the owner's decision F-117-CAL-01; the plan states both outcomes and decides neither. The interim rule is PROPOSED, not approved.

### PR-09 expand, migrate, contract for 117

117 is a wide contract change. Scopes carry `refactorPhase`: SCOPE-01 to 03 expand, SCOPE-04 to 11 migrate, SCOPE-12 contract. `state.json` has `refactorPattern` and `scopeProgress`. The first guard run found SCOPE-08 and SCOPE-09 (migrate) did not depend on an expand scope; fixed by adding SCOPE-03, and the guard then passed.

### PR-11 Live-test category

Packages with no HTTP surface get a `integration` row against the live test stack instead of a forced `e2e` row; the scenarios that have an HTTP or browser surface keep `e2e-api` or `e2e-ui`. Stated per row in scopes.md.

### PR-12 Alert and Telegram reuse

116 SCOPE-05 reuses the existing alert path rather than adding a second one.

### PR-13 Migration numbering

114 SCOPE-01 proposes migration `068` from the highest existing number at planning time; the executor re-checks before writing it.

### PR-14 Circular 115/116 dependency

115 owns the engine and 116 owns the queue. The operation allowlist is injected by the host so 115 does not depend on 116 at build time.

### PR-15 uservalidation baseline

The framework baseline is checked items; these checklists are left UNCHECKED because nothing is built or accepted. Nothing was pre-checked.

### PR-16 2026-12-16 additions (planned 2026-12-17)

Spec and design were amended on 2026-12-16 (commit `5bfb457d`). SCOPE-06 rewritten from the tailnet bind to the exposure-readiness gate and route inventory (D-116-7, OD-116-2 resolved; SCN-116-011 mirrors the reworded scenario). Added SCOPE-16 (secure requests and cookies, SCN-116-025, OD-116-6 closed), SCOPE-17 (rate limits and client IP, SCN-116-026), SCOPE-18 (unauthenticated surface decisions), SCOPE-19 (development-candidate mode, SCN-116-022 to SCN-116-024), SCOPE-20 (rendering unavailable, SCN-116-028), SCOPE-21 (remove the development-candidate mode after the first pre-release). SCOPE-12 now covers the pre-release channel and release inputs (SCN-116-027, F-116-RELEASE-01 closed). SCOPE-11's dev-only-exception blocker text is superseded by D-116-15 and kept for history. SCN-116-017's conformance vectors still do not exist. SCN-116-001 and SCN-116-009 mirror amended text; SCOPE-07's note on the shared-token session is superseded (a shared-token session counts as none on shell routes).

## Planning Findings

- **F-PLAN-TRACE-01**: Scenario ids use a letter group (SCN-114-001). `traceability-guard.sh` and `scenario-obligation-lint.sh` both reject them against `^SCN-[A-Z0-9]+(?:-[A-Z0-9]+)*-[0-9]+$` (id must end in digits). Ids are analyst-owned and are used by 109 to 112 style packets elsewhere, so they were kept. The manifest uses schemaVersion 1, which the guard parses (spec 111's schemaVersion 3 is not parsed). Needs an analyst or tooling decision.
- **F-PLAN-ADD-01**: Planning-added scenarios not in spec.md: SCN-116-019, G02, G03; SCN-117-015, F02. Each is marked `plannedFromReconciliation` in the manifest. The analyst should adopt or drop them.
- **F-PLAN-115-01**: SCN-115-012 says new mail triggers a run; the v1 trigger set is cron only. Planned as cron; the mail trigger is not scheduled.
- **F-PLAN-117-01**: Where the card-rewards app source lives versus goldens that must survive deletion of `internal/cardrewards`: SCOPE-02 captures goldens into a fixtures path outside the deleted tree. The app repo location is not decided.
- **F-PLAN-117-02**: Spec 093 assertion SCN-093-13 cannot pass unchanged after deletion (see PR-02).
- **OD-114-4**: A manifest completeness check that fails by design is not landed; 114 SCOPE-08 is Blocked on 111.
- **F-PLAN-SCOPE7**: 114 SCOPE-07 (stress and limits) has no Gherkin scenario in spec.md, so `traceability-guard` reports it has none to trace. It is kept as a measurement scope tied to requirement text, not as a scenario.
- **F-PLAN-HIST-01**: The design passes for 114, 115 and 116 are not recorded in those `state.json` executionHistory. They were not back-filled; the history would otherwise be invented.

## Test Evidence

No test was executed. The Test Plan rows in `scopes.md` name proposed test files that do not exist yet; they are plans, not results. The only commands run were planning guards, recorded below.

### Guard Run Record

Run from the repository root, one guard at a time, with bash 3.2 (the only bash on this machine). The full output of each run is not reproduced here; the exit code and the failure lines are.

| Guard | Exit | Reading |
|---|---|---|
| `artifact-lint.sh specs/116-app-shell-and-approval-queue` | 1 | ENVIRONMENT: 1 failure, `PD12-AUTHORITY-UNAVAILABLE: acceptance authority schema is malformed` (PyYAML is not installed: `ModuleNotFoundError: No module named 'yaml'`). The same failure appears on spec 111 and 109 in this environment. The first run also reported `Missing required artifact: report.md`; that was a real gap and is fixed by this file. |
| `traceability-guard.sh specs/116-app-shell-and-approval-queue` | 1 | RESULT: FAILED (24 failures, 0 warnings). EXPECTED planning-only: 21 x `mapped row references no existing concrete test file` (the test files are proposed and not written; creating them is implementation). EXPECTED shape: 2 x `has no Gherkin scenarios to trace` (a scope with no scenario in spec.md; see F-PLAN-SCOPE7 and the scope notes). FINDING: 1 x `scenario[0] identity alias 'scenarioId' does not match ^SCN-[A-Z0-9]+(?:-[A-Z0-9]+)*-[0-9]+$` (F-PLAN-TRACE-01, analyst-owned ids). Other failures: 0. Two real defects found by the first run and fixed: scope headings did not use the `## Scope N:` form the guard splits on, and the Test Plan header columns were not `ID | Type | File/Location`. |
| `scenario-obligation-lint.sh specs/116-app-shell-and-approval-queue` | 2 | FINDING F-PLAN-TRACE-01: `scenario-reference-reader: scenario[0] identity alias 'scenarioId' does not match ^SCN-[A-Z0-9]+(?:-[A-Z0-9]+)*-[0-9]+$`. The lint stops at the first id, so the per-scenario traits and obligations were not machine-checked. They are derived per scenario in the manifest but remain unverified by this lint. |
| `state-transition-guard.sh specs/116-app-shell-and-approval-queue` | 2 | ENVIRONMENT: `E009-REGISTRY-MISSING: required registry parser is unavailable` (same missing YAML parser). No transition is requested; status stays `not_started`. |
| `planning-packet-linkage-guard.sh specs/116-app-shell-and-approval-queue` | 0 | PASS G087 (`planningOnly=true`). |
| `plan-dependency-depth-guard.sh specs/116-app-shell-and-approval-queue` | 0 | Passed or no-op for the single-file layout. |
| `inter-spec-dependency-guard.sh specs/116-app-shell-and-approval-queue` | 0 | PASS G089 with `dependencies=0`. `specDependsOn` is deliberately not declared: the upstream packets are `not_started`, and declaring them would need `requiresRevalidation:true`. Cross-packet edges are prose in `crossPacketDependsOn` and in each scope's Depends On. |
| `scope-context-fit-lint.sh specs/116-app-shell-and-approval-queue` | 0 | OK. The scope count it prints counts extra `##` sections, not only scopes. |

Repo-level guards, run once from the repository root (not per packet): `release-train-guard.sh` exit 1, ENVIRONMENT: `yq is required`. `planning-workflow-chain-guard.sh` exit 1, ENVIRONMENT: `line 184: ${value,,}: bad substitution` (needs bash 4; only bash 3.2 is installed), with G091 violations about the canonical chain text in the repo's own prompt files, unrelated to these packets.

Real defects found and fixed during planning: missing `report.md`; scope heading shape; Test Plan header shape; expand dependency of SCOPE-08 and SCOPE-09 in 117. No real defect is left open in the artifacts. The open items are the expected planning-only failures above, the id-pattern finding, and the environment failures.
### Guard Run Record, 2026-12-17 amendment

Run from the repository root after this pass's edits. PyYAML is now available in this environment, so the earlier `PD12-AUTHORITY-UNAVAILABLE` environment failure no longer appears.

| Guard | Exit | Reading |
|---|---|---|
| `artifact-lint.sh specs/116-app-shell-and-approval-queue` | 0 | `Artifact lint PASSED.` |
| `traceability-guard.sh specs/116-app-shell-and-approval-queue` | 1 | RESULT: FAILED (33 failures, 0 warnings): 28 x `mapped row references no existing concrete test file` (EXPECTED planning-only), 1 x `evidenceRefs for only 0 of 28` (EXPECTED planning-only), 4 x `has no Gherkin scenarios to trace` (SCOPE-01, SCOPE-08, SCOPE-18, SCOPE-21, requirement-traced). The first run of this pass also found 2 x `ambiguous explicit DoD bindings` (SCOPE-13, SCOPE-14) caused by this pass's new DoD wording; REAL defect, fixed, second run clean of it. |
| `scenario-obligation-lint.sh specs/116-app-shell-and-approval-queue` | 0 | `OK`: 28 scenarios with a coherent derived obligation matrix. The scenario ids now pass the id pattern, so F-PLAN-TRACE-01 no longer blocks this lint. |

## Completion Statement

Planning artifacts are written. The packet is not implemented, not validated and not certified. Next owner: bubbles.workflow decides whether to run implementation for the scopes that need no external input (those marked Not Started) and routes the Blocked ones to their owners.
