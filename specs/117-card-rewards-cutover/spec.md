# Feature: 117 Card Rewards Cutover

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §4 app 1, §6 step 2.2, owner-agreed v1
**Date:** 2026-12-15 · **Amended:** 2026-12-16 by `bubbles.analyst` (owner decisions 2 and 3: promo acquisition and activation meaning; network wording per decision 6; see Direction.md "Owner decisions 2026-12-16")

> **This is a platform cutover packet, not a packet for the app.** Apps carry no spec packets: the card-rewards app's manifest, tests and success metric are its spec (`.specify/memory/constitution.md` Platform Direction Amendment). This packet covers what the platform must do to retire the bespoke implementation: data migration, parity acceptance and deletion.

---

## 1. Problem Statement

Card rewards (specs 083, 092, 097, all done) is bespoke Go code, templates and tables. The v1 goal is that card rewards runs as a frozen app, shows in the shell from a browser, and an owner approves a card activation there. Then the bespoke code goes.

Evidence of what exists today:

| Item | Source |
|---|---|
| Domain package: calendar, extract, gcal client, import, optimize, pipeline, recommend, reconcile, resolve, service, store, types | `internal/cardrewards/*.go` |
| Ten tables: `card_catalog`, `card_runs`, `user_cards`, `card_offers`, `card_selections`, `signup_bonuses`, `rotating_category_observations`, `rotating_categories`, `category_aliases`, `card_recommendations` | `internal/db/migrations/057_card_rewards.sql` |
| REST API: cards, offers, selections, bonuses, category aliases, recommendations, optimization report, rotating categories and observations, reconcile | `internal/api/cardrewards.go` (route registrations lines 36-65) |
| Web UI: wallet, offers (with a toggle that flips `Activated`), selections, bonuses, categories, dashboard | `internal/web/cardrewards.go`, `cardrewards_templates.go`, `cardrewards_dashboard_templates.go`; toggle at `internal/web/cardrewards.go:486-494` |
| Scheduler wiring and calendar bridge | `cmd/core/wiring_cardrewards_scheduler.go`, `internal/scheduler/cardrewards.go`, `internal/connector/cardrewards/connector.go` |
| One-time CCManager import tool | `cmd/cardrewards-import/main.go`, `internal/cardrewards/import.go` |
| Config and flag | `internal/config/cardrewards.go`, `config/feature-flags.mvp.yaml`, `config/feature-flags.next.yaml`, `config/smackerel.yaml` |
| Extraction uses a model sidecar with a schema check. It extracts rotating categories only, not offers. Failures flag `needs_verification` and never overwrite a reconciled record. | `internal/cardrewards/extract.go` (`SidecarExtractor`, `compiledExtractionSchema`), `:54-74`, `:144-158`, `:286-379` |
| The daily refresh fans every fetched page out across every rotating catalog card on every run. No content digest or change detection exists, so model calls happen daily even when nothing changed. | `internal/cardrewards/pipeline.go:132-208`, `:257-286` |
| The source connector fetches verbatim page text with an SSRF guard and refuses every redirect. A source configured with an old URL that now redirects fails. | `internal/connector/cardrewards/connector.go:88-101`, `:140-215`, `:251-320` |
| Offers are written only by import and the manual UI. No code reads promo email today. A "Gmail-promo extractor" does not exist. | `internal/cardrewards/types.go:73-92`; `grep -i 'gmail\|imap\|email'` over non-test files in `internal/cardrewards` and `internal/connector/cardrewards` returns no match (checked 2026-12-16) |
| Smackerel already ingests Gmail into the corpus through the Gmail REST API with a cursor, every 15 minutes. | `internal/connector/imap/imap.go:202-245`, `config/smackerel.yaml:640-641` |

**What "activation" means (owner decision 3, 2026-12-16, design delegated).** Today `Offer.ActivationRequired` and `Offer.Activated` are flags in Smackerel's own table (`internal/cardrewards/types.go:73-92`). `UpdateOffer` and `OfferToggle` flip a record. Nothing contacts an issuer.

In v1, approving an activation is the declared action `offer.record_activation`, class `self`. Approving it **records that the owner activated the offer at the issuer**. It does not contact any issuer. The owner activates at the issuer himself, using the issuer's link when the offer's source carries one. The offer's activation state is a small state machine (§4.1). The owner's standing rules forbid any agent or Smackerel component from signing in to an issuer (owner vault: `manul/goals/ccmanager-monthly-best-card-update/crons/monthly/ccmanager-monthly-update__monthly@1,20-08:41:00.md`, rules dated 2026-11-06 and 2026-12-01).

---

## 2. Outcome Contract

**Intent:** Card rewards is a frozen app on the platform. The owner sees the wallet in the shell from a browser, approves an offer activation in the shell, gets the same recommendations and calendar events as before, and the bespoke implementation is deleted.

**Success Signal:** The v1 demo on the owner's instance: from a second machine the owner opens the shell, sees the card-rewards wallet from migrated records, approves recording an offer's activation, and sees the offer marked "Activation recorded" with a receipt. Then an owner-accepted parity comparison shows the optimizer, recommendations and calendar output match the old implementation on recorded inputs, and `internal/cardrewards` and the old routes and tables are gone.

**Hard Constraints:**
- No deletion until the owner accepts parity. Until then the old implementation keeps serving.
- No data loss: every row migrates or is reported with a reason; a verified backup exists first.
- The points-are-not-cash rule and exact money (integer cents) are preserved (Direction §4).
- The app runs frozen with no agent. Screens, calculations and approvals work with no model. Extraction uses spec 115's ladder: a deterministic parser first, a schema-bound model call only as the last resort (owner decision 2; F-117-EXTRACT-01 resolved).
- No agent and no Smackerel component ever signs in to an issuer, activates at an issuer, or browses a signed-in issuer page (owner standing rules).
- Only the platform specs 114, 115, 116 and 118 deliver the mechanisms. This packet adds no new platform capability.
- No card number, credential or issuer login is stored or used.

**Failure Condition:** The feature fails if any wallet, offer, selection, bonus, category or recommendation is lost or changed in migration without a report, if the recommendations differ from the old implementation on the recorded inputs without an owner-accepted reason, if the rendered wallet is not reachable from another machine, or if old code is deleted before the owner accepts parity.

---

## 3. Existing Specs Checked For Overlap

| Spec | Relation | Decision |
|---|---|---|
| 083 card rewards companion (done) | Behaviour to reproduce | **Retire at parity** (Direction §5). Its acceptance scenarios feed the parity set. |
| 092 card rewards UI elevation (done) | UI behaviour | **Retire at parity.** UI parity means the shell's screens, not CSS parity. |
| 097 card rewards Google Calendar delivery (done, `in_progress` banner) | `calendar.write` delivery | **Retire at parity.** The calendar effect moves to the app as a `self`-class effect, design decides. |
| 100, 105, 106 | Superseded UI | None. |
| 114, 115, 116 | Platform | **Depends on all three.** |
| 118 change-aware source acquisition | Page, feed, mail and owner-capture sources with change detection | **Depends on it for app-1 completion, not for the v1 demo.** The bespoke connector is deleted only after a 118 source replaces it. Added 2026-12-16. |
| 111 portability | Export manifest | Migrated collections register there (spec 114). |
| 033 mobile capture | Share target | Untouched. |
| 034, 035, 036, 028, 039 | Other retire-at-parity features | Not in this packet. |
| Muse goal `ccmanager-monthly-best-card-update` | Behavioural reference | Used as parity reference only (Direction §4). |

---

## 4. Domain Capability Model

### Single-Capability Justification

Not applicable to the capability foundation; this packet creates no new capability. It is one-time cutover work for one app. The reusable capabilities are in 114, 115 and 116. The cutover vocabulary below is specific to this migration.

| Term | Meaning |
|---|---|
| `Cutover` | The planned sequence: backup, migrate, run in parallel, compare, accept, delete. |
| `ParitySet` | A fixed set of recorded inputs and expected outputs from the old implementation, plus the journeys the owner accepts. |
| `Migration report` | Per table: rows read, records written, rows skipped with reason. |
| `Deletion list` | The files, routes, tables, flags and specs removed after acceptance. |

### 4.1 Offer activation state (owner decision 3, 2026-12-16)

| State | Meaning | Entered by |
|---|---|---|
| `not_required` | The offer needs no activation. | Migration or offer creation |
| `required_not_activated` | The offer needs activation and none is recorded. | Migration or offer creation |
| `activation_recorded` | The owner attested that he activated the offer at the issuer. Carries proposal id, decision, receipt and time, or provenance `migrated` for a row migrated with `Activated = true`. | An approved `offer.record_activation` proposal, or migration |
| `activation_confirmed` | Issuer evidence was seen. **Later, not v1.** | A later spec (see Non-Goals) |

Transitions in v1: `required_not_activated -> activation_recorded` only. Denial changes nothing. No v1 transition contacts an issuer.

**Confirmation statement.** The shell's confirmation page for `offer.record_activation` states plainly: "This records that you activated the offer at <issuer>. Smackerel does not contact the issuer." It shows the issuer's activation link when the offer's source carries one, as a first-party link the owner opens himself.

Policies:
1. **P-BACKUP** A verified backup exists before the first migration run.
2. **P-IDEMPOTENT** Migration can be re-run and produces the same records.
3. **P-PARALLEL** Old and new serve side by side until acceptance.
4. **P-ACCEPT** Only an owner decision ends parallel running.
5. **P-DELETE-LAST** Deletion follows acceptance and is a separate step.
6. **P-NO-ISSUER-CONTACT** No v1 action contacts an issuer. `offer.record_activation` records an owner attestation only.

---

## 5. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Owner | Sole user | Same or better card decisions; no loss | Accepts parity; approves activations |
| Authoring agent | Builds the app on a branch | Meet parity set | No promotion or deletion authority |
| Platform (114/115/116) | Runs the app | Provide records, runtime, shell | n/a |
| Muse/Hermes job | Existing manual process | Becomes shorter | None in runtime |

---

## 6. Use Cases

- **UC-117-001 Migrate data.** Back up, read the ten tables, write records, produce a migration report.
- **UC-117-002 Run in parallel.** Old pages and new shell both show the wallet; differences are listed.
- **UC-117-003 Compare outputs.** Run the optimizer, recommendations and calendar generation on the ParitySet and compare.
- **UC-117-004 Approve an activation in the shell.** Owner opens the offer, sees a proposal, approves, sees the receipt.
- **UC-117-005 Accept parity.** Owner reviews the report and comparison and accepts or rejects.
- **UC-117-006 Delete.** After acceptance, remove old code, routes, tables, flags; archive specs 083, 092, 097.

---

## 7. Business Scenarios

#### SCN-117-001 Every row is migrated or reported
```gherkin
Given a backup of the card-rewards tables
When the migration runs
Then every row becomes a record or appears in the report with a reason
  And row counts per table reconcile with record counts
```

#### SCN-117-002 Migration is repeatable
```gherkin
Given a completed migration
When it runs again on the same source
Then the resulting records are identical
  And no duplicate record exists
```

#### SCN-117-003 Money stays exact
```gherkin
Given offers and bonuses stored in integer cents
When they migrate
Then every amount equals the source amount
```

#### SCN-117-004 Optimizer parity
```gherkin
Given the ParitySet of recorded wallets, offers and periods
When the app's optimizer runs on each
Then its ranking and amounts equal the old optimizer's output
  And any difference is listed for owner decision
```

#### SCN-117-005 Points are not cash
```gherkin
Given a card earning points and a card earning cash back
When the optimizer compares them
Then points are not valued as cash unless the manifest declares a conversion rate
```

#### SCN-117-006 Recommendations and calendar events match
```gherkin
Given a monthly period in the ParitySet
When recommendations and calendar events are generated by the app
Then the recommendations and stable event identifiers equal the old output
```

#### SCN-117-007 The wallet is visible from another machine
```gherkin
Given the shell with a pinned Ozhiva release
When the owner opens it from a second machine over the first deployment's network (the tailnet on the owner's deploy host)
Then the card-rewards wallet is shown from migrated records
```

#### SCN-117-008 Activation approval in the shell
```gherkin
Given an offer that requires activation and is not activated
When the owner taps "record activation" and approves in the shell's confirmation
Then the offer's activation state becomes activation_recorded by an approved offer.record_activation proposal
  And the state carries the proposal id, decision, receipt and time
  And a receipt is shown
  And nothing is sent to any card issuer
```

#### SCN-117-009 Denial changes nothing
```gherkin
Given a pending activation proposal
When the owner denies it
Then the offer stays not activated
```

#### SCN-117-010 No model needed for screens and approvals
```gherkin
Given the model gateway is stopped
When the owner views the wallet and approves an activation
Then both work
```

#### SCN-117-011 Extraction is schema-bound
```gherkin
Given an observed artifact from a spec 118 source (a changed issuer page, or allowlisted promo mail) processed by spec 115's extraction ladder
When the parser returns no_match and the model output fails the schema
Then no offer record is written and the run records the failure
```

#### SCN-117-012 Deletion waits for acceptance
```gherkin
Given parity is not accepted
When the deletion step is attempted
Then it is refused
  And the old implementation still serves
```

#### SCN-117-013 Deletion is complete and nothing dangles
```gherkin
Given parity is accepted
When the deletion step completes
Then the deletion list items are gone
  And a build, a unit run and a route inventory show no reference to the removed code
```

#### SCN-117-014 Rollback before deletion
```gherkin
Given parallel running and a problem found in the new app
When the owner chooses to roll back
Then the old pages continue as the system of record
  And no migrated record write reaches the old tables
```

SCN-117-015 and SCN-117-016 are defined by `bubbles.plan` in `scenario-manifest.json`. The scenarios below were added 2026-12-16.

#### SCN-117-017 The confirmation says what activation means
```gherkin
Given an offer in state required_not_activated
When the owner opens the confirmation for offer.record_activation
Then the page says "This records that you activated the offer at <issuer>. Smackerel does not contact the issuer."
  And the issuer's activation link is shown when the offer's source carries one
```

#### SCN-117-018 Migrated activations are recorded, not confirmed
```gherkin
Given an old offer row with ActivationRequired true and Activated true
When the migration runs
Then the offer's state is activation_recorded with provenance "migrated"
  And no offer is in state activation_confirmed
```

#### SCN-117-019 Deletion of the bespoke connector waits for spec 118
```gherkin
Given parity is accepted
  And no spec 118 source has replaced the card-rewards connector
When the deletion step runs
Then internal/connector/cardrewards is not deleted
  And the deletion report names spec 118 as the blocker
```

---

## UI Wireframes

Added 2026-12-16 by `bubbles.ux` for owner decision 3 (activation meaning). Narrow pass: the wallet offer row and the `offer.record_activation` confirmation. Phone width (about 36 columns). Shared parts (`StatusLabel`, `ExternalLink`, `ReceiptPanel`) are defined in spec 116 "UI Primitives". Design language: none selected.

### Activation state labels

The words are the contract. The app's render function emits them (Ozhiva surface or Tier 1 record view); the shell confirmation uses the same words. Colour never carries the state alone.

| State (§4.1) | Label | Glyph | Extra line |
|---|---|---|---|
| `not_required` | No activation needed | `∅` | none |
| `required_not_activated` | Needs activation | `○` | "Activate by <date>" when the offer carries a deadline |
| `required_not_activated` with a pending proposal | Needs activation · waiting for your decision | `○` | link "Open decision" to the existing proposal |
| `activation_recorded` | Activation recorded | `◐` | "You recorded it on <date> · Receipt" |
| `activation_recorded`, provenance `migrated` | Activation recorded | `◐` | "Carried over from your old records" (no receipt link) |
| `activation_confirmed` (later, not v1) | Activation confirmed by <issuer> | `●` | Reserved. No v1 path shows it (R-117-16). |

"Recorded" always means the owner's own statement. The words "activated" or "confirmed" are not used for `activation_recorded`.

### Screen: Wallet offer row

**Actor:** Owner | **Route:** `/shell/apps/card-rewards` (offers part) | **Status:** Modify (replaces the old `/cards/offers` toggle at `internal/web/cardrewards.go:486-494`)

```text
┌──────────────────────────────────┐
│ Offers                           │
├──────────────────────────────────┤
│ <Issuer> · <offer title>         │
│ <reward> · ends <date>           │
│ ○ Needs activation               │
│   Activate by <date>             │
│ [Record activation]              │
├──────────────────────────────────┤
│ <Issuer> · <offer title>         │
│ ○ Needs activation · waiting for │
│   your decision                  │
│ [Open decision]                  │
├──────────────────────────────────┤
│ <Issuer> · <offer title>         │
│ ◐ Activation recorded            │
│   You recorded it on <date>      │
│   [Receipt]                      │
├──────────────────────────────────┤
│ <Issuer> · <offer title>         │
│ ∅ No activation needed           │
└──────────────────────────────────┘
```

**Interactions:**
- `[Record activation]` prepares one `offer.record_activation` proposal and opens its confirmation page (`/shell/queue/{id}`). It records nothing by itself (spec 116 P-HOSTCONFIRM).
- If a pending proposal already exists for the offer, the row shows `[Open decision]` instead, so a second tap never makes a duplicate.
- `[Receipt]` opens the receipt of the proposal that recorded the state.
- A recorded activation has no "undo" in v1 (§4.1 has no reverse transition).

**States:** empty list "No offers yet"; loading shows the list frame with no row text; an error shows "Offers could not be loaded" and keeps the rest of the wallet.

**Responsive:** rows stack at all widths; buttons are full width on phones, at least 44 by 44 CSS pixels.

**Accessibility:** each row is a list item whose accessible name starts with issuer and offer title; the state label is text in the row; the button name includes the offer ("Record activation for <offer title>").

### Screen: Confirmation for `offer.record_activation`

**Actor:** Owner | **Route:** `/shell/queue/{id}` (spec 116 design) | **Status:** New

```text
┌──────────────────────────────────┐
│ ‹ Queue            Confirmation  │
├──────────────────────────────────┤
│ Record an offer activation       │
│ ○ Waiting for your decision      │
│ Expires <date time>              │
│                                  │
│ This records that you activated  │
│ the offer at <Issuer>. Smackerel │
│ does not contact the issuer.     │
│                                  │
│ Offer    <offer title>           │
│ Card     <card display name>     │
│ Issuer   <Issuer>                │
│ Change   Needs activation        │
│          → Activation recorded   │
│ Effect   self: changes only your │
│          Smackerel records       │
│ App      card-rewards <ver 12>   │
│ Snapshot <snapshot id>           │
│                                  │
│ Not activated yet? Do it at the  │
│ issuer first:                    │
│ [Open <issuer domain> activation │
│  page (opens in a new tab) ↗]    │
│                                  │
│ [ Approve: I activated it ]      │
│ [ Deny ]                         │
└──────────────────────────────────┘
```

Without an issuer link (the offer's source carries none):

```text
│ Not activated yet? Activate at   │
│ <Issuer> on their site or app.   │
│ Smackerel has no link for this   │
│ offer.                           │
```

Receipt after approve (`ReceiptPanel`):

```text
┌──────────────────────────────────┐
│ ◐ Approved: activation recorded  │
│ Receipt <receipt id> · <time>    │
│ <offer title> now shows          │
│ "Activation recorded".           │
│ Nothing was sent to <Issuer>.    │
│ [Back to wallet]   [Queue]       │
└──────────────────────────────────┘
```

**Interactions:**
- The issuer link is an `ExternalLink`: the owner opens it himself in a new tab; the confirmation page stays open so he can come back and approve. Smackerel does not open, follow or submit it.
- `Approve: I activated it` posts the decision (session plus mutation guard). The visible label states the attestation; the recorded decision is "approve".
- `Deny` posts a deny decision. Result: "Denied. Nothing changed. <offer title> still shows Needs activation." (SCN-117-009).

**States:**
- Waiting: as drawn.
- Expired: status "Expired"; Approve is not shown; text "Prepare it again from the wallet" (spec 116 SCN-116-005).
- Already decided: the page shows the decision and its receipt; no buttons (spec 116 P-ONCE).
- Refused at execution (digest mismatch): "✕ Refused: the request changed after it was prepared. Nothing ran. Nothing was sent to <Issuer>." (spec 116 SCN-116-003).
- Card number, last digits and any issuer login data never appear on this page (Hard Constraints).

**Responsive:** one column at all widths; the label and value pairs wrap under each other below 320 CSS pixels; no horizontal scroll.

**Accessibility:**
- On load, focus goes to the heading "Record an offer activation".
- The statement paragraph is linked to the Approve button with `aria-describedby`, so a screen reader reads the statement with the button.
- Tab order: back to queue, issuer link, Approve, Deny.
- After a decision, focus moves to the receipt heading; the receipt is a `role="status"` region.
- Status is text plus glyph; the glyph is hidden from screen readers; no colour-only state.
- All values are escaped text (spec 116 TP-07-02).

## User Flows

### User Flow: Record an offer activation

```mermaid
stateDiagram-v2
    [*] --> Wallet
    Wallet --> Confirmation: Record activation (prepares proposal)
    Wallet --> Confirmation: Open decision (proposal already pending)
    Confirmation --> IssuerSite: owner opens issuer link in a new tab
    IssuerSite --> Confirmation: owner returns to the open tab
    Confirmation --> Receipt: Approve, I activated it
    Confirmation --> Denied: Deny
    Confirmation --> Expired: expiry passed
    Receipt --> Wallet: row shows Activation recorded
    Denied --> Wallet: row still shows Needs activation
    Expired --> Wallet: prepare again
```

### Routed from UX (not changed here)

| Item | Conflict | Route |
|---|---|---|
| UX-117-R1 | The Success Signal says the owner "sees the offer marked activated with a receipt". Under §4.1 the v1 state is "Activation recorded". | `bubbles.analyst`; **resolved 2026-12-16**, see §12 |
| UX-117-R2 | R-117-07 lists "offers (edit, activation toggle)". In v1 the toggle is replaced by an `offer.record_activation` proposal; a toggle would bypass the queue. | `bubbles.analyst`; **resolved 2026-12-16**, see §12 |
| UX-117-R3 | Whether the issuer activation link must match a domain declared for the offer's source before the shell shows it. | `bubbles.design` |
| UX-117-R4 | The "Activate by <date>" line needs the offer's activation deadline as a field; the migration map (R-117-16) does not name it. | `bubbles.design` |

---

## 8. Requirements

- **R-117-01** A verified backup SHALL precede the first migration.
- **R-117-02** The migration SHALL map each of the ten tables to record collections in a card-rewards namespace (spec 114) and SHALL emit a per-table report.
- **R-117-03** The migration SHALL be idempotent.
- **R-117-04** Integer-cent amounts SHALL migrate exactly.
- **R-117-05** A ParitySet SHALL be assembled from recorded inputs and outputs of the old implementation, covering optimizer, recommendations, rotating categories, reconcile and calendar event identity.
- **R-117-06** Parity SHALL be demonstrated by running both on the ParitySet and listing differences. Each difference SHALL be accepted or fixed by the owner.
- **R-117-07** The app SHALL provide screens for every current journey: wallet (add, add custom, edit), offers (edit, and an `offer.record_activation` proposal that goes through the approval queue; no direct activation toggle), selections, bonuses, categories, recommendations, optimization report, run history. A journey with no equivalent SHALL be listed with an owner decision.
- **R-117-08** (Rewritten 2026-12-16, owner decision 3.) Activation SHALL be the declared action `offer.record_activation`, class `self`. An approved proposal SHALL move the offer from `required_not_activated` to `activation_recorded` with proposal id, decision, receipt and time. It records that the owner activated the offer at the issuer. It SHALL NOT contact an issuer.
- **R-117-09** The calendar delivery SHALL be an app effect of a class the owner approves at promotion. Whether auto-approved by policy or queued is an owner decision (F-117-CAL-01).
- **R-117-10** (Rewritten 2026-12-16, owner decision 2.) Extraction SHALL use spec 115's ladder (parser first, schema-bound model only on `no_match` or validation failure, cached by input digest, recorded, local inference by default) over observed artifacts from spec 118 sources. Email promos SHALL be acquired through spec 118 `mail` sources (a deterministic selector over mail the corpus email connector already ingests). This packet does not claim that a "Gmail-promo extractor" exists; it does not (§1).
- **R-117-11** The cutover SHALL run old and new in parallel until the owner accepts parity.
- **R-117-12** After acceptance, the deletion list SHALL be removed: `internal/cardrewards`, `internal/api/cardrewards.go`, `internal/web/cardrewards*.go`, `internal/connector/cardrewards`, `internal/scheduler/cardrewards.go`, `cmd/core/wiring_cardrewards_scheduler.go`, `cmd/cardrewards-import`, `internal/config/cardrewards.go` and its config keys, the `card_rewards` flag in both bundles, the ten tables through a forward migration, and the card entries in `internal/experience/consumer_inventory.go` and `internal/web/appshell.go`. The design pass SHALL confirm the list with a reference search before deletion. `internal/connector/cardrewards` SHALL be deleted only after a spec 118 page source replaces it; until then it stays and keeps feeding the old pipeline only; it does not feed the observed store (design.md D-117-14).
- **R-117-13** Specs 083, 092 and 097 SHALL move to the archive after deletion, with `specs/_archive/README.md` updated.
- **R-117-14** The packet SHALL NOT add a spec packet for the app.
- **R-117-15** Every claim of parity SHALL cite executed output, not inspection.
- **R-117-16** Each offer SHALL carry an activation state from §4.1. Migration SHALL map `ActivationRequired = false` to `not_required`, `ActivationRequired = true, Activated = false` to `required_not_activated`, and `ActivationRequired = true, Activated = true` to `activation_recorded` with provenance `migrated`. No v1 path SHALL set `activation_confirmed`.
- **R-117-17** The confirmation page for `offer.record_activation` SHALL show the statement in §4.1 and the issuer's activation link as a first-party link only when the link passes the source and domain rule of design.md D-117-11 (an `https://` link on a domain the app manifest declares for that issuer, from a declared spec 118 source or typed by a person); otherwise it SHALL say that Smackerel has no link for this offer.
- **R-117-18** Card-rewards sources (issuer pages, feeds, allowlisted promo mail, owner captures) SHALL be declared in the app manifest as spec 118 sources. No card-rewards code SHALL open its own Gmail client or fetch path once 118 exists.

---

## 9. Non-Functional Requirements

- **Data safety:** backup, migration report, no silent loss.
- **Security:** no card numbers or issuer credentials; Calendar OAuth credentials stay where spec 097 keeps them and are not copied into app records.
- **Performance:** wallet screen and optimizer run within thresholds design sets from today's measured values; none claimed here.
- **Accessibility:** the shell confirmation meets the 116 requirements; wallet screens use the Ozhiva profile's accessibility.
- **Compliance:** none beyond Principle 11 (export and erase of the migrated records).

---

## 10. Non-Goals

1. Any new platform capability (114/115/116 own them).
2. Contacting a card issuer or activating anything outside Smackerel. **Long-term path (settled 2026-12-16, NOT v1; a later spec):** (1) evidence confirmation with no login: spec 118 sees issuer confirmation (confirmation emails, owner-captured offer pages showing enrolled or added) and a deterministic parser moves `activation_recorded` to `activation_confirmed` or flags a mismatch; (2) issuer-side activation as an `outbound` effect `issuer.activate`, never auto-approved (R-116-06), run by a deterministic effect adapter with declared egress, and only for no-sign-in one-click paths the owner's standing rule already allows; it needs owner-held inputs whose storage conflicts with this packet's "no card number, credential or issuer login" constraint, so it needs an owner decision on a secret-class record when that spec is written; whether issuers' terms allow automated submission is UNVERIFIED; (3) issuers that need sign-in are never automated, by owner rule: owner-present handoff only. `agent.wake` is never used for activation.
3. Importing from new external sources in this packet. New sources come from spec 118.
4. Porting other apps.
5. A spec packet for the app definition.
6. MCP Apps.
7. Deleting data before acceptance.

---

## 11. Dependencies

| Needs | From | Id |
|---|---|---|
| Records, runtime, shell and queue | specs 114, 115, 116 | X5 |
| A published Ozhiva release for the wallet screen | Ozhiva 025, 030, 031, 027, owner HC items | X1, X2 |
| Backup and restore automation | spec 048 | consume |
| Change-aware source acquisition (page, feed, mail, owner capture) | spec 118 | **App-1 completion only.** Not on the v1 demo path (v1 = wallet in the shell plus activation approval). Deleting `internal/connector/cardrewards` waits for it, and so does the Direction §4 "monthly and on-new-promo runs replace the Hermes job's manual work" line. |

**Order and honesty.** Data migration, optimizer parity and the queue-based activation can be built and verified before a release exists, using first-party screens. The v1 demo itself (wallet rendered by Ozhiva in a browser) cannot complete until the release exists. Deletion waits for acceptance of the rendered journey. Deleting the bespoke connector also waits for spec 118.

---

## 12. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-117-EXTRACT-01 | **Resolved 2026-12-16 (owner decision 2, design delegated).** A schema-bound model extractor is acceptable as the last rung of spec 115's ladder only. Specified in R-117-10, R-117-18 and spec 115 R-115-21 to R-115-27. Also resolves design.md OD-117-5 (the "Gmail-promo" wording): email promos come through spec 118 `mail` sources. design.md and SCOPE-08's `OWNER:F-117-EXTRACT-01` blocker need updating. | closed (`bubbles.design`, `bubbles.plan` to reconcile) |
| F-117-CAL-01 | Calendar events are written to the owner's own calendar. Class `self` or `outbound`, auto-approved or queued, is an owner decision. | owner, `bubbles.design` |
| F-117-ACTIV-01 | **Resolved 2026-12-16 (owner decision 3, design delegated).** v1 approval records an owner attestation (`activation_recorded`) and does not act at the issuer. Specified in §1, §4.1, R-117-08, R-117-16, R-117-17, SCN-117-008, SCN-117-017, SCN-117-018. Long-term path in Non-Goals item 2. | closed |
| F-117-ACTIV-LT-01 | The long-term `issuer.activate` effect needs owner-held sensitive inputs. Storing them conflicts with this packet's constraint. Needs an owner decision on a secret-class record when that later spec is written. Issuer terms for automated submission are UNVERIFIED. | owner (later spec) |
| F-117-INVENTORY-01 | The full list of non-obvious references (`internal/web/invites.go`, `internal/api/health.go`, `internal/experience/consumer_inventory.go`) needs a reference search before deletion. | `bubbles.design` |
| F-117-SPEC097-01 | Spec 097's banner reads `in_progress` while its state says done; archive step must reconcile. | `bubbles.plan` |
| F-117-FLAG-01 | Flag `card_rewards` exists in both bundles; removal belongs to `bubbles.train`. | `bubbles.train` |

**Resolved routes 2026-12-16** (design.md "Conflicts Found In spec.md"; amended by `bubbles.analyst`):

- Item 7 (UX-117-R1): resolved. The Success Signal says "Activation recorded".
- Item 8 (UX-117-R2): resolved. R-117-07 names the `offer.record_activation` proposal instead of a toggle.
- Item 9: resolved. R-117-12's last sentence follows D-117-14: the old connector keeps feeding the old pipeline only.
- Item 10: resolved. R-117-17 references D-117-11.
- Items 1, 2, 4, 5 and 6 were not routed to the analyst in this pass and stay open in design.md. Item 3 was already resolved.

---

## Product Principle Alignment

- Constitution Principle 5: the activation is a queued, approved action, and it says plainly that it does not act at the issuer.
- Principle 11: migrated records are exportable and erasable.
- Direction §4 app 1 "done when" line is the Success Signal.

---

## Release Train

Targets `next`. Assignment proposed; owned by `bubbles.train`. `flagsIntroduced: []` by design (F-117-FLAG-01).

---

## Exposure Contract

| Capability | Surface class | Surface id | Status | Plan |
|---|---|---|---|---|
| Card-rewards wallet screen | uiRoute | shell app route for the card-rewards app (id set in design) | planned | This spec, after 116 |
| Offer activation approval | uiRoute | shell queue confirmation route | planned | This spec, after 116 |
| Existing wallet web UI | uiRoute | `/cards/wallet` (and `/cards/offers`, `/cards/selections`, `/cards/bonuses`, `/cards/categories`) | delivered | Retired by this spec at parity |
| Existing card REST API | httpRoute | `/api/cards` family in `internal/api/cardrewards.go` | delivered | Retired by this spec at parity (owner confirms no other consumer) |
| Calendar delivery | internal | app effect | planned | This spec |

Existing rows are shown so the retirement is a recorded commitment, not a surprise.
