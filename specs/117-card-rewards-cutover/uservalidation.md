# User Validation: 117 Card Rewards Cutover

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-15). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, on the instruction that started this planning run, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-15).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. Nothing here has been implemented or tested, so there are no behaviour items yet; they are added when scopes execute and real evidence exists. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] Expand, migrate, contract, with deletion last and refused without a recorded owner acceptance, is the right shape.
- [ ] Re-homing the registration-invite admin first (scope 01) is right, and you will decide where its link lives once `/cards/admin` is gone (F-PLAN-117-02).
- [ ] Capturing goldens from the old code before anything changes (scope 02) is right, and you will confirm where the app repository lives (F-PLAN-117-01).

### Decisions that are yours

- [ ] The calendar effect class (F-117-CAL-01) and what that means for promotion.
- [ ] (Resolved by you 2026-12-16, kept for history.) Confirming a model extractor is acceptable (F-117-EXTRACT-01).
- [ ] (Superseded 2026-12-17: promo mail now comes through spec 118 `mail` sources.) Porting issuer-page scraping only and not a Gmail extractor for v1 (reconciliation PR-04).
- [ ] (Resolved by you 2026-12-16, kept for history.) Activation records state inside Smackerel only and does not act at the issuer (F-117-ACTIV-01).

### Honesty

- [ ] The plan says the v1 browser demo, acceptance and deletion cannot complete until an Ozhiva release exists.
- [ ] The reconciled deletion list, including items the spec and design missed, is complete enough to start from; the delivery-time reference search stays the authority.

### Your 2026-12-16 decisions as reflected (added 2026-12-17)

- [ ] Decision 3 ("design for best long term and what makes sense in v1"): approving `offer.record_activation` records that you activated the offer (`activation_recorded`) and sends nothing to the issuer; the confirmation says so in those words (scope 07, SCN-117-017).
- [ ] Offers already marked activated in the old tables migrate as `activation_recorded` with provenance `migrated`, and none is shown as confirmed by the issuer (scope 03, SCN-117-018).
- [ ] An issuer activation link is shown only when it is `https`, on a domain the app manifest declares for that issuer, and came from a declared source or from you (D-117-11).
- [ ] Decision 2: card-rewards inputs are spec 118 sources (issuer pages, the Doctor of Credit feed, allowlisted promo mail, your captures), read by a parser first and a local model only as the last rung (scope 08).
- [ ] The old card-rewards connector is deleted only after spec 118 sources have replaced every old source entry, or it stays and the deletion report names spec 118 (scope 12, SCN-117-019).
- [ ] Per card and quarter activation offers for rotating categories (OD-117-8) stay a proposal for after parity.
