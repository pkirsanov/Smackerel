# User Validation: 116 App Shell And Approval Queue

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed)
**Authored by:** `bubbles.plan` (2026-12-15). Planning baseline only. Nothing is implemented, run or evidenced.

## How To Use This File

**Every item below is deliberately UNCHECKED.** The repository convention (`.github/bubbles/registry/acceptance-authority.yaml`, `shippedState: checked`) ships this checklist checked and treats an unchecked item as a user-reported regression. This file departs from that convention on purpose, on the instruction that started this planning run, because the plan has not been reviewed by the owner and a pre-checked box would read as an approval that nobody gave. The deviation is logged in `report.md` (PR-15).

Each item is a statement about the **plan**, not about a running system. Check an item to say you agree. Leave it unchecked, or add a note under it, to say you do not. Nothing here has been implemented or tested, so there are no behaviour items yet; they are added when scopes execute and real evidence exists. At a terminal transition an unchecked item is refused and named (Gate G136); that is expected for a planning-only packet and is not a defect.

## Checklist

### Scope shape

- [ ] Scopes 01 to 08 (everything first-party) coming first, scopes 09 and 10 waiting for BUG-070-001, and scopes 11 to 15 waiting for a published Ozhiva release, matches how you want the work ordered.
- [ ] The plan says plainly that rendering cannot complete without a published release, that the host wire conformance vectors do not exist, and that rendering also waits on Ozhiva spec 028 Scopes 6 and 7.
- [ ] (Superseded 2026-12-17: your decision 4 is now designed as the development-candidate mode, SCOPE-19.) A dev-only exception to consume an unreleased test-key candidate stays a proposal and is not planned work.

### Decisions you may want to change

- [ ] (Superseded 2026-12-17: your decision 6 replaced it; see below.) Tailnet-only is the right exposure default (OD-116-2), and you can change it.
- [ ] Two installable manifests (OD-116-4), one for the shell and one for the share target, is acceptable.
- [ ] Waiting for BUG-070-001 instead of shipping the shell on the shared-token session (OD-116-1) is the choice you want.
- [ ] The page-retirement proposal (cards retire at parity, everything else stays) is right (F-116-RETIRE-01).

### Gaps closed by planning

- [ ] Giving the calendar effect executor and the Google credential a home in scope 04 of this packet is the right place.
- [ ] Adding queued promotion (scope 10) so the interim terminal path is replaced is wanted.
- [ ] The three planning-added scenarios (SCN-116-019, G02, G03) should be added to the spec by the analyst.

### Your 2026-12-16 decisions as reflected (added 2026-12-17)

- [ ] Decision 6 ("normal network operations in general, starting from tailscale network"): the core declares its exposure in `network.exposure`, refuses to start when the preconditions for that exposure are not met, and names every unmet item (SCOPE-06). The first deployment is `private_network` on your deploy host.
- [ ] Network position is never trust: cookies are `__Host-` and Secure over HTTPS in any environment (SCOPE-16), per-IP limits key on the real client behind the edge (SCOPE-17), and every unauthenticated route has a decision per exposure (SCOPE-18).
- [ ] `public` stays undeclared until per-user sign-in (BUG-070-001) closes and the phone share-sheet cookie check passes (SCOPE-18).
- [ ] Decision 5 ("private would be just pre-release available to smackerel"): Smackerel verifies a pre-release from your private registry exactly like a release; the channel is shown and audited and never changes the verdict (SCOPE-12, SCN-116-027).
- [ ] Decision 4 ("same as 3"): a development candidate may run only on developer and disposable hosts, never in production or under `public`, always shows "Development candidate, not a release", and its evidence never closes a release item (SCOPE-19). It is removed after the first pre-release (SCOPE-21).
- [ ] The development-candidate sunset date is yours to set (OD-116-7; 2027-03-31 is only a proposal).
- [ ] If the pinned release fails verification, apps show "Rendering unavailable" with one reason line and the queue keeps working (SCOPE-20, SCN-116-028).
- [ ] The wazero proof (SCOPE-11) still cannot use host wire conformance vectors because they do not exist yet; it compares with the Node loader until Ozhiva publishes them.
- [ ] Under `private_network`, whether the share route needs a session is yours (F-116-SHARE-01); today's behaviour is kept until you decide.
