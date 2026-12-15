# User Validation: 114 Typed Record Store

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-15). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, on the instruction that started this planning run, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-15).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. Nothing here has been implemented or tested, so there are no behaviour items yet; they are added when scopes execute and real evidence exists. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] The order (schema registry, validated writes, namespaces and authorship, bitemporal reads, snapshots, erasure, stress, then portability) is right and puts everything that needs no owner input and no Ozhiva release first.
- [ ] Scope 08 (manifest registration and round trip) being `Blocked` on spec 111 delivery, rather than landing a check that fails by design, is the right handling of OD-114-4.
- [ ] Planning `integration` tests on the disposable stack as the live category, because this packet has no HTTP surface, is acceptable.

### Decisions you may want to change

- [ ] The four-step bitemporal read rule (OD-114-1) is acceptable as written in the design.
- [ ] Erasure invalidating every snapshot that holds the record, and dropping the erased value digest (OD-114-3), is the behaviour you want.
- [ ] Head-lock serialisation of all record writes (OD-114-5) is acceptable until the stress scope measures it.

### Boundaries

- [ ] Adding no HTTP and no MCP write route in this packet, and leaving browser writes to spec 116 behind BUG-070-001, is the right boundary.
- [ ] Leaving annotations (spec 027) out of the record store for now (F-114-ANNOT-01) is right.

