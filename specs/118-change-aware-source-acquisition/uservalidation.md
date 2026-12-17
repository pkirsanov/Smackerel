# User Validation: 118 Change-Aware Source Acquisition

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-17). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, as specs 114 to 117 do, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-118-04).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] Building the observed store, ledger and outbox first, with no network (SCOPE-01), and the fetcher with its address and redirect rules second (SCOPE-02), is the right order.
- [ ] Splitting the design's third step into the page source (SCOPE-03) and the scheduler with `source.failing` (SCOPE-04) is acceptable.
- [ ] Waiting for per-user sign-in (spec 116 SCOPE-09) before the shell pages with "Skip this time" (SCOPE-09) is right.
- [ ] Card-rewards sources go live only in SCOPE-11, after you set the `robots.txt` choice and the deploy adapter supplies the capture list.

### Your 2026-12-16 decisions as reflected here

- [ ] Decision 2 ("design for best solution ... minimize agent use"): acquisition calls no model and no agent; an unchanged page, feed or mail costs nothing; a model is reached only through spec 115's ladder, and an agent only through a deduplicated, budgeted wake.
- [ ] Mail promos come from mail the corpus connector already ingests, by a deterministic sender-domain and subject selector, with no second mail client (SCOPE-06).
- [ ] Signed-in pages are read only when you press Capture in the Smackerel extension; no cookie, token or session value is sent or stored (SCOPE-07, SCOPE-08).

### Decisions that are yours

- [ ] Public issuer pages are tier `high` (OD-118-2).
- [ ] Observed artifacts are kept (OD-118-3).
- [ ] Whether to honour `robots.txt` (OD-118-4); SCOPE-11 waits for your value.
- [ ] Narrowing the bridge's `https://*/*` permission to optional host permissions (OD-118-5).
- [ ] Issuer terms for automated fetching (F-118-TERMS-01).
