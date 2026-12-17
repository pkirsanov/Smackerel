# User Validation: 115 App Runtime

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-15). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, on the instruction that started this planning run, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-15).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. Nothing here has been implemented or tested, so there are no behaviour items yet; they are added when scopes execute and real evidence exists. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] Making the proof step (scope 01) a gate for every later scope, with failure treated as a valid outcome that re-plans, is right.
- [ ] (Superseded 2026-12-17: you resolved F-115-EXTRACT-01 on 2026-12-16, so scope 06 is no longer blocked.) Blocking scope 06 (extractors) on your confirmation that a schema-bound model call is acceptable under "no agent" (F-115-EXTRACT-01) is the right default.
- [ ] Blocking scope 10 (extractor locality) on spec 111 delivery is the right dependency.

### Decisions you may want to change

- [ ] The cold-start thresholds are yours to set (OD-115-1); the proposed 500 ms warm p95 and 3 s cold have no evidence behind them.
- [ ] Interim terminal promotion (OD-115-2) is acceptable as a stated convention, not an authority boundary, until queued promotion exists.
- [ ] Node as a build-time-only tool (OD-115-3) is acceptable under Principle 2.
- [ ] (Superseded 2026-12-17: OD-115-5 is closed by the spec 118 outbox, scope 14.) Cron and on-demand triggers only in v1 (OD-115-5) is acceptable, with the "new mail" event source deferred.

### Wording corrections

- [ ] Replacing "any HTML or script content is refused" (SCN-115-011) with "unknown operation kinds and non-JSON are refused; strings are inert data" is the intended behaviour.

### Your 2026-12-16 decisions as reflected (added 2026-12-17)

- [ ] Decision 2 ("design for best solution ... minimize agent use") is reflected as a ladder: a parser with no host access runs first (scope 11), a schema-bound model only on `no_match` or invalid output (scope 12), and never in a render or action function.
- [ ] The same input is never sent to a model twice: outputs are cached by extractor id, version digest and input digest, and an unchanged source costs no model call (scope 12).
- [ ] Model calls and agent wakes each have a daily budget per app; a spent budget defers and records the item, never drops it (scope 13). The budget day is UTC unless you choose your local day (OD-115-7).
- [ ] Apps hear about changes only through the spec 118 outbox, one Run per change (scope 14).
- [ ] An agent is woken only for `extractor_repair`, `source_repair` or `classification`, once per dedupe key, with references and no page or mail text, and its work goes live only through promotion (scope 15). Signing in, activating, browsing signed-in pages and scanning a mailbox are never wake reasons.
- [ ] Scopes 11 to 15 sit after the proof and do not count toward its pass criteria.
