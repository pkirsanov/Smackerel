# User Validation: 115 App Runtime

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-15). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, on the instruction that started this planning run, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-15).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. Nothing here has been implemented or tested, so there are no behaviour items yet; they are added when scopes execute and real evidence exists. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] Making the proof step (scope 01) a gate for every later scope, with failure treated as a valid outcome that re-plans, is right.
- [ ] Blocking scope 06 (extractors) on your confirmation that a schema-bound model call is acceptable under "no agent" (F-115-EXTRACT-01) is the right default.
- [ ] Blocking scope 10 (extractor locality) on spec 111 delivery is the right dependency.

### Decisions you may want to change

- [ ] The cold-start thresholds are yours to set (OD-115-1); the proposed 500 ms warm p95 and 3 s cold have no evidence behind them.
- [ ] Interim terminal promotion (OD-115-2) is acceptable as a stated convention, not an authority boundary, until queued promotion exists.
- [ ] Node as a build-time-only tool (OD-115-3) is acceptable under Principle 2.
- [ ] Cron and on-demand triggers only in v1 (OD-115-5) is acceptable, with the "new mail" event source deferred.

### Wording corrections

- [ ] Replacing "any HTML or script content is refused" (SCN-115-011) with "unknown operation kinds and non-JSON are refused; strings are inert data" is the intended behaviour.

