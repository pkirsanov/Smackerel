# Report: 118-change-aware-source-acquisition

Planning record only. Nothing here is execution evidence: no product code was written, no test was run, no scope is Done, no DoD item is checked, nothing is certified.

## Summary

- Packet: `specs/118-change-aware-source-acquisition`. Status stays `not_started`; mode `product-to-planning`.
- Scopes planned: 11 (2 Blocked, 9 Not Started). Scenarios in the manifest: 16, all from spec.md section 7.
- Planning run: 2026-12-17, invoked by `bubbles.workflow` (planning only, status ceiling `specs_hardened`).
- Blocked scopes and what blocks them: SCOPE-09 ['AUTH']; SCOPE-11 ['OWNER:OD-118-4', 'DEPLOY'].

## Authorship

| Artifact | Author | Note |
|---|---|---|
| `spec.md` | bubbles.analyst | Not edited by planning. |
| `design.md` | bubbles.design | Not edited by planning. |
| `scopes.md`, `scenario-manifest.json`, `report.md`, `uservalidation.md` | bubbles.plan | Written in this run. |
| `state.json` | analyst (original), bubbles.plan (planning fields) | `execution.totalScopes`, `execution.activeAgent`, `execution.currentPhase` and `scopes` set; `status` and `certification.*` untouched. |

No owner approval, ratification or acceptance is claimed anywhere. Every default taken for an open owner question is named in `scopes.md` under "Owner decisions pending".

## Reconciliation Log

### PR-118-01 Design scope item 3 split

Design "Scope Order" item 3 combined the normalizer, the page source, the scheduler, the failure state and `source.failing`. Planned as SCOPE-03 (normalizer, redaction, page end to end) and SCOPE-04 (scheduler, failure state, `source.failing`) so each scope has one outcome and at most three scenarios. Design items 4 to 10 are plan scopes 05 to 11.

### PR-118-02 SCN-118-011 on the CLI scope

The design maps SCN-118-011 to an integration test in the page test file. The scenario is about the owner reading the ledger, so it maps to SCOPE-10 (CLI) with both an integration row and a CLI e2e row.

### PR-118-03 Protected files

`config/smackerel.yaml`, `scripts/commands/config.sh`, `internal/config/*`, `internal/auth/*`, `internal/db/migrations/*` and `docs/Development.md` carry another session's uncommitted edits. The SST section, the `acquisition:capture` scope name and the migrations are delivery work after those edits land. Planning touched none of them.

### PR-118-04 uservalidation baseline

As in specs 114 to 117 (their PR-15), the checklist is left UNCHECKED because nothing is built or accepted.

## Planning Findings

- **F-PLAN-118-01**: Scope split, see PR-118-01.
- **F-PLAN-118-02**: SCN-118-011 mapping, see PR-118-02.
- **F-PLAN-118-03**: SCOPE-01 and SCOPE-11 have no Gherkin scenario in spec.md; `traceability-guard.sh` reports each as having none to trace. Both are kept as requirement-traced scopes (foundation store; production parallel running).

## Test Evidence

No test was executed. The Test Plan rows in `scopes.md` name proposed test files that do not exist yet; they are plans, not results. The only commands run were planning guards, summarised below.

### Guard Run Record

| Guard | Exit | Reading |
|---|---|---|
| `artifact-lint.sh specs/118-change-aware-source-acquisition` | 0 | `Artifact lint PASSED.` Before this run it failed with 3 issues (missing `scopes.md`, `report.md`, `uservalidation.md`). |
| `traceability-guard.sh specs/118-change-aware-source-acquisition` | 1 | RESULT: FAILED (19 failures, 0 warnings): 16 x `mapped row references no existing concrete test file` (EXPECTED planning-only), 1 x `evidenceRefs for only 0 of 16` (EXPECTED planning-only), 2 x `has no Gherkin scenarios to trace` (SCOPE-01 and SCOPE-11, requirement-traced). The first run also found 3 x `ambiguous explicit Test Plan bindings` (SCN-118-012, SCN-118-013, SCN-118-011 each named in two rows); REAL defect, fixed by naming the scenario in one row only. |
| `scenario-obligation-lint.sh specs/118-change-aware-source-acquisition` | 0 | `OK`: 16 scenarios with a coherent derived obligation matrix. |

## Completion Statement

Planning artifacts are written. The packet is not implemented, not validated and not certified. Next owner: `bubbles.workflow` decides whether to run implementation for the scopes marked Not Started (01 to 08 and 10 need no owner input and no Ozhiva release) and routes the Blocked ones to their owners.
