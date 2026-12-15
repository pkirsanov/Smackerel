# Design: 117 Card Rewards Cutover

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-15 by `bubbles.design`, against the working tree at commit `d200fde5`
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §4 app 1, §3 Phase 4, §9, §10
**Depends on:** [114 design](../114-typed-record-store/design.md), [115 design](../115-app-runtime/design.md), [116 design](../116-app-shell-and-approval-queue/design.md)

**No source file was changed and no test was run by this pass.** Every code reference is a read of the working tree, cited `path:line`. Nothing here is execution evidence. Parity, migration and deletion claims are plans; none has run. Decisions marked **PROPOSED** need an owner or peer decision. This is a platform cutover packet, not a packet for the app (constitution Platform Direction Amendment, `.specify/memory/constitution.md:101-110`). No earlier design.md exists.

---

## Design Brief

### Current State

Card rewards is 11,349 lines of Go in `internal/cardrewards` including tests (`wc -l`, 2026-12-15), ten tables in `internal/db/migrations/057_card_rewards.sql`, a REST handler (`internal/api/cardrewards.go:36-65`), a server-rendered UI with 40-plus routes (`internal/web/cardrewards.go:157-217`), a scheduler (`internal/scheduler/cardrewards.go`, `cmd/core/wiring_cardrewards_scheduler.go`), a connector (`internal/connector/cardrewards`), an import tool (`cmd/cardrewards-import`), config (`internal/config/cardrewards.go`, `config/smackerel.yaml:953`), a Google Calendar write client inside the domain package (`internal/cardrewards/gcal_client.go`), and a Python extraction endpoint (`ml/app/card_categories.py`). The optimizer is a pure function (`optimize.go:461`). "Activation" is a boolean in Smackerel's own table (`types.go:87-88`) flipped by `Service.UpdateOffer` (`service.go:250`) via `OfferToggle` (`internal/web/cardrewards.go:487`). Nothing contacts an issuer.

### Target State

Card rewards is a frozen app (spec 115 bundle) over records (spec 114), shown in the shell (spec 116), with the activation decided in the queue. Old and new run in parallel until the owner accepts a parity comparison that was produced by executed runs. Then the old code, tables, config, tests and specs are removed in one deletion step.

### Patterns to Follow

- Platform specs deliver mechanisms; this packet adds none (spec 117 Non-goal 1). Exceptions found are reported as gaps below, not absorbed silently.
- Backup before change: `./smackerel.sh backup` (`scripts/commands/backup.sh`) and `./smackerel.sh backup-restore-test` (`smackerel.sh:877`).
- Forward-only migrations (`internal/db/migrate.go:46-95`).
- The existing CCManager fixtures as parity inputs: `internal/cardrewards/testdata/ccmanager/*.json`.
- Archive convention: `specs/_archive/README.md` (row at line 11 already says "Retire when the card-rewards app reaches parity").

### Patterns to Avoid

- Deleting before the owner accepts parity (P-DELETE-LAST, SCN-117-012).
- Inspection as parity evidence (R-117-15). Only executed output counts.
- Carrying `float64` into the record store for amounts (`types.go:80,212`).
- Assuming the deletion list in `spec.md` is complete. It is not (see Deletion List).
- Letting an app hold the Google Calendar credential (`config/smackerel.yaml:959-960`, SST secret `CARD_REWARDS_GCAL_CREDENTIALS`).

### Resolved Decisions

D-117-1 to D-117-9 below.

### Open Questions

Calendar effect class and ownership of effect execution (OD-117-1), which actions auto-approve (OD-117-2), whether surfaces can collect text input (OD-117-4), the Gmail-promo wording (OD-117-5), model extractor under "no agent" (F-117-EXTRACT-01), activation meaning (F-117-ACTIV-01). See [Open Decisions](#open-decisions).

---

## Verified Starting Facts

| Claim | Evidence |
|---|---|
| Ten tables and their columns | `057_card_rewards.sql:16,37,58,73,97,115,133,154,176,188` |
| `Offer.Rate` and `CardRecommendation.Rate` are `float64`; cents are `int` | `internal/cardrewards/types.go:80,212`; `057_card_rewards.sql` `rate NUMERIC`, `limit_cents INT` |
| Optimizer is a pure function over inputs, aliases and `now`; tie-break is stable and ends on `UserCard.ID` | `internal/cardrewards/optimize.go:461-520` |
| Recommender clock is injectable | `internal/cardrewards/recommend.go:26,37` |
| Calendar identity functions are pure | `internal/cardrewards/calendar.go:119,125,131` (`RecommendationUID`, `ReEnrollmentUID`, `slugCategory`) |
| Reconciler merge is a pure function | `internal/cardrewards/reconcile.go:91` (`mergeObservations`) |
| Google Calendar client lives in the domain package and uses a managed secret | `internal/cardrewards/gcal_client.go:1-30`; `internal/config/secret_keys.go:42-43` |
| Extraction today is scraping issuer pages through a sidecar endpoint; no Gmail code in the package | `internal/cardrewards/extract.go:402,435`; `grep -il gmail internal/cardrewards/*.go` returns no file |
| Python endpoint exists | `ml/app/card_categories.py`, `ml/app/main.py`, `ml/tests/test_card_categories.py` |
| `/admin/invites` is registered by the card-rewards web handler | `internal/web/cardrewards.go:210-218`; `internal/web/invites.go:3-6,99`; `internal/api/health.go:205-210` |
| Nav link to `/cards` | `internal/web/appshell.go:31` |
| Consumer inventory entry | `internal/experience/consumer_inventory.go:173` |
| Flag in both bundles | `config/feature-flags.mvp.yaml:6,16`; `config/feature-flags.next.yaml:6` |
| Tests that reference card rewards | `tests/integration/card_rewards_migration_test.go`, `tests/integration/cardrewards_extract_test.go`, `tests/e2e/cardrewards_api_test.go`, five `web/pwa/tests/cardrewards_*.spec.ts`, plus references in `coherent_foundation_canary.spec.ts`, `coherent_appearance.spec.ts`, `unified_journey.spec.ts`, `synthesis_truth.spec.ts`, `qf_decisions_surface.spec.ts` |
| Spec 097 banner says `in_progress`; its `state.json` says `done` | `specs/097-card-rewards-gcal-delivery/spec.md:3`; `state.json` `"status": "done"` |
| Muse goal is a behavioural reference only | Direction §4 app 1 |

---

## Architecture Of The Cutover

```text
 phase 0  backup + restore test                      old serves, owner's system of record
 phase 1  migrate rows ──► records (writer: migration)    idempotent, per-table report
 phase 2  app bundle runs on records; old still serves   (parallel, P-PARALLEL)
 phase 3  parity: golden outputs from OLD code ── compare ── app outputs
 phase 4  owner reviews report + comparison, accepts or rejects        (P-ACCEPT)
 phase 5  deletion (one step, refused until acceptance recorded)       (P-DELETE-LAST)
```

During phases 1 to 4 the old tables remain the system of record. The app reads records but writes only after acceptance of the first rendered journey, or into the record namespace that parallel running reads. SCN-117-014 requires that a rollback leaves the old pages as the system of record and that no migrated-record write reaches the old tables. The design therefore makes the sync one way (old tables to records) until acceptance. Re-running the migration refreshes the records from the old tables. Writes made through the new app during parallel running are real records the owner may keep or discard; they are not mirrored back. Whether to freeze old writes at acceptance is part of the acceptance record.

## Capability Foundation

Not applicable. This packet creates no reusable capability (spec 117 section 4). The reusable parts are specified in 114, 115 and 116. One gap is reported below: effect execution has no owner.

## Card-Rewards Data Map

Namespace `app.card-rewards` (spec 114 D-114-1; app id equals namespace). Record id is the source row's primary key, verbatim, so a re-run addresses the same record. Every collection is registered with a JSON Schema whose money properties are exact (spec 114 D-114-5).

| Source table (`057_card_rewards.sql`) | Collection | Record id | Authorship (person-authored fields) | Notes |
|---|---|---|---|---|
| `card_catalog` (`:16`) | `catalog` | `id` (TEXT slug) | none: `source` is `seed`, `discovery` or `manual`; for `manual` rows every field is person-authored by the last-writer rule | `annual_fee_cents` minor units. `base_benefits`, `rotating_benefits`, `selectable_benefits`, `perks` are JSONB: kept as nested objects validated by sub-schemas. `aliases TEXT[]` is an array of strings |
| `card_runs` (`:37`) | `runs` | `id` | none (derived) | Becomes historical; new runs live in the spec 115 ledger. Migrated as history only, collection marked closed to new writes |
| `user_cards` (`:58`) | `wallet_cards` | `id` | `nickname`, `note`, `active` | `card_catalog_id` is a string reference to `catalog`. Unique `(card_catalog_id, nickname)` enforced by app logic and a migration-time check, not by the store |
| `card_offers` (`:73`) | `offers` | `id` | `activated`, `notes`, and any field a person last edited | `limit_cents` minor units; `rate` exact decimal string; `starts_on`, `ends_on` are business dates stored as ISO date strings in the body, distinct from record valid time |
| `card_selections` (`:97`) | `selections` | `id` | `enrolled`, `tier`, `category` | Unique `(user_card_id, period_label, tier, category)` as above |
| `signup_bonuses` (`:115`) | `bonuses` | `id` | `spend_progress_cents`, `met` | cents minor units |
| `rotating_category_observations` (`:133`) | `rotation_observations` | `id` | none (derived, extractor provenance) | `confidence` exact decimal; `extraction_run_id` becomes a ledger reference string; `source_url`, `source_evidence` keep provenance fields |
| `rotating_categories` (`:154`) | `rotation_current` | `id` | `manual_override` rows: every field a person set | Existing `manual_override` flag is the current analog of per-field protection |
| `category_aliases` (`:176`) | `category_aliases` | `id` | `starred`, `priority` unless `built_in` | `built_in` rows are derived from the app bundle |
| `card_recommendations` (`:188`) | `recommendations` | `id` | `starred_override` | `calendar_event_uid` kept; `starred` is derived unless overridden |

Money and exactness (R-117-04, SCN-117-003): every `*_cents` integer becomes `x-money: minor_units`. `rate` and `confidence` are `NUMERIC` in the table but `float64` in Go (`types.go:80,212,196`). In records they are exact decimal strings so no float is stored. The optimizer's float arithmetic is reproduced in the app with IEEE doubles. Parsing a decimal string to a double is correctly rounded in both Go (`strconv.ParseFloat`) and JavaScript (`Number`), so equal inputs should give equal doubles. That is an argument, not evidence; the parity run is the evidence.

Gap in the store design this map exposes. Spec 114 design D-114-5 defines `x-money` for money and `x-authorship` per property. Card rewards needs two more things: (a) an exact decimal for non-money rates (spec 114 P-EXACT already says "money, dates and ratios"), and (b) protection of a field that was extracted and then hand-edited. Today `rotating_categories.manual_override` and `card_recommendations.starred_override` do this by hand. The store records last-writer class per field per version (`record_versions.field_authorship`), but D-114-5 enforces only the schema-level marker. These are raised as OD-117-6 against spec 114's design (a rename of `x-money` to a general exactness keyword, and a last-writer protection rule), not worked around here.

Referential integrity moves from foreign keys to the migration report: every reference (`card_catalog_id`, `user_card_id`, `extraction_run_id`, `recommended_user_card_id`) is checked at migration and a dangling one is listed as a skipped row with a reason. The old `ON DELETE CASCADE` behaviour (offers, selections and bonuses of a deleted card) becomes app logic in the delete action; this is parity-tested.

Timestamps. `created_at` is kept as a body field. `updated_at` is dropped because versions carry it. Each migrated record gets one version with `valid_from = source updated_at`, `tx_time = migration time`, writer class `migration`, writer id `card-rewards-import` (PROPOSED). Real edit history before the migration does not exist in the source and is not invented.

## Migration (D-117-1)

Command: `./smackerel.sh cards migrate-to-records` (name final at delivery; single CLI, constitution Principle 7), run inside the core container like the `assistant)` case (`smackerel.sh:858-873`).

1. **Backup gate.** The command refuses to run unless a backup file younger than a threshold exists and `./smackerel.sh backup-restore-test` has passed for it (R-117-01, P-BACKUP). The threshold is an SST key (`cards_cutover.backup_max_age_s`), not coded.
2. **Read** each table in one repeatable-read transaction so the source view is consistent.
3. **Transform** per the map above using one function per table, schema-validated by `records.Put`. A row failing validation is not written; it appears in the report with the field.
4. **Write** with writer class `migration`. Idempotence (R-117-03, SCN-117-002): record id equals the source id; before writing, compare the canonical digest of the new body with the latest version's `content_digest`; equal means no new version, so a re-run adds nothing and produces identical records.
5. **Report** per table: rows read, records written, unchanged, skipped with reason. Stored as a record in a platform namespace (`platform.migrations`, collection `reports`) and printed. Counts must reconcile: `read = written + unchanged + skipped` (SCN-117-001).
6. **Seal** a snapshot of the namespace and record its id in the report. That snapshot is the input to every parity run.

The migration job is idempotent and safe to repeat during parallel running. It is not run after deletion.

## Parity (D-117-2 to D-117-5)

### ParitySet

A fixed set of recorded inputs with expected outputs, committed as the app's tests (so they survive deletion of the old code, which is what makes parity checkable after the cutover).

| Behaviour | Old entry point | Input | Golden output |
|---|---|---|---|
| Optimizer | `cardrewards.Optimize` (`optimize.go:461`) | `testdata/ccmanager` wallet, offers, selections, aliases, plus a fixed `now` per case | `OptimizationResult` JSON per query category |
| Points are not cash | `Optimize` and `evaluateCard` (`optimize.go:284`) | A points card against a cash-back card | Ranking and `Rate`/`RateType` per SCN-117-005 |
| Rotation reconcile | `mergeObservations` (`reconcile.go:91`) | Disagreeing observations and a threshold | `MergeOutcome` JSON |
| Recommendations | `Recommender.GenerateRecommendations` (`recommend.go:135`) with a fixed clock | One monthly period | `RecommendationReport` JSON |
| Calendar identity | `RecommendationUID`, `ReEnrollmentUID` (`calendar.go:119,125`) | Period and category pairs | Stable UID strings |
| Optimization report | `BuildOptimizationReport` (`recommend.go:215`) | Same snapshot | Report JSON |
| Extraction | `SidecarExtractor` (`extract.go:127`) | Recorded model outputs only | Validated or refused per schema (SCN-117-011); parity cannot call a model |

Goldens are produced by a Go harness that runs the **old** code on the ParitySet inputs once, before any deletion, writing JSON files. The harness is a temporary test under `internal/cardrewards` (deleted with the package). The goldens, not the harness, are kept. Producing them requires running code; it is a delivery task and has not been done.

### Comparison

For each row of the ParitySet, run the app bundle on the sealed snapshot via spec 115's runner and compare canonical output bytes with the golden. Differences are listed, each with a proposed disposition: a bug in the port (fix) or an accepted difference (owner decision, written to the acceptance record). Expected sources of difference, from reading the code: float formatting in `formatRate` (`optimize.go:441`), time-zone handling in `offerActive` and `selectionActive` (`:213,228`, `dateOf` at `:206`), and ordering of equal-rate picks (the old tie-break ends at `UserCard.ID`, `:495`; the port must keep it). These are risks to test, not findings.

### Acceptance record

The owner's acceptance is a recorded Decision in a platform collection (`platform.cutover`, `acceptance`), created through the approval queue as an action of class `self` decided in the shell, containing: report digest, comparison digest, list of accepted differences, and a statement of whether old writes are frozen. The deletion command reads this record and refuses without it (SCN-117-012). The owner's journey acceptance (the rendered wallet from a second machine and an approved activation) is part of what they accept; it cannot be accepted before spec 116's rendering scopes exist.

## The App (what spec 115 and 116 consume)

Not specified as a packet (constitution amendment); recorded here only where the platform needs it.

- **Functions:** `optimize`, `recommend`, `reconcile`, `calendar_events` (pure), `render_wallet` (render function), `apply_activate_offer` (action Function).
- **Action `activate-offer`:** arguments `{offer_id, expected_version}` (strings and an integer only, so the canonical digest has no float formatting, spec 116 D-116-5). Class `self` (R-117-08). The Function returns one write: `offers/<id>.activated = true` as a person-authored field via the `approved_proposal` writer. It sends nothing to an issuer (F-117-ACTIV-01: v1 records state only).
- **Denial** writes nothing (SCN-117-009); the proposal is `denied` and the offer is unchanged.
- **Wallet screen:** a render function from the snapshot. Ozhiva `templates.instantiate` re-binds resource references only and cannot show record values (Direction §9 shared contract), so the function emits the full operation set from the snapshot. What operations exist for text, lists and interaction declarations is defined by the Ozhiva release and is **UNVERIFIED** here; the design cannot size the render function until the release's operation inventory is read.
- **Every journey of R-117-07** needs a replacement or an owner decision. The old journeys (`internal/web/cardrewards.go:157-217`): wallet add, add custom, edit, toggle, delete; offers CRUD and toggle; selections CRUD; bonuses create and progress; category upsert; recommendations list, upsert, star, regenerate; rotating verify; report; dashboard; admin scrape-now and sync-calendar-now; and `/admin/invites`. Every mutating journey becomes a declared action. Whether a surface can collect free text (nickname, note, notes, spend progress) is not known: Ozhiva's interaction declarations are shown with `requiredArgumentKeys` supplied by the host (`demo/core.mjs:389-407`), and I found no text-input operation. If none exists in the release, data-entry journeys are served by first-party shell forms that call the prepare API (spec 116 `POST /shell/api/proposals`), not by surfaces. That is allowed (no AI-authored script) but changes the shape of "the app shows its screens". OD-117-4.

## Triggers And Extraction

- **Triggers:** the old cron entries `card_rewards.scrape_cron` and `monthly_recommend_cron` (`config/smackerel.yaml:955-956`) become cron triggers in the app manifest. Cron expressions are manifest data, not SST keys (the owner approves them at promotion).
- **Extractor:** the scraping extraction (`extract.go`, sidecar `/extract-card-categories`) is ported as a declared extractor `rotating-categories` with the existing JSON Schema (`compiledExtractionSchema`, `extract.go:76-78`). Local inference is the default (spec 115). The Python endpoint `ml/app/card_categories.py` stays during parallel running and is removed with the old code only if the runtime's extractor host function reuses a different gateway; otherwise it is kept. This is a deletion-list question, see below.
- **Wording gap (spec 117 R-117-10, Direction §4 app 1):** both say "Gmail-promo" extraction. The code has none; extraction is issuer-page scraping (`extract.go`, `ml/app/card_categories.py`). A Gmail-promo extractor is a new capability (a connector reading mail into extractor input), which Non-goal 1 of this spec forbids. OD-117-5 asks the analyst to choose: port scraping only for v1, or open a new spec.
- Observed text reaches code only through the schema (SCN-117-011); parity for extraction uses recorded outputs.

## Calendar Delivery And The Missing Effect Layer (OD-117-1)

Today the Google Calendar write client is `internal/cardrewards/gcal_client.go` (343 lines), mounted through `CardCalendarBridge` (`calendar.go:107`) and a managed SST secret (`config/smackerel.yaml:959-960`, `secret_keys.go:42-43`). The spec says the calendar delivery becomes an "app effect" and adds no platform capability (R-117-09, Non-goal 1). Neither 114, 115 nor 116 designs effect execution:

- Spec 115 designs how an app **requests** an effect (`smk.effect`, recorded, never performed) and how an action Function returns `effects`.
- Spec 116 designs the queue that decides but executes only record writes in v1.
- Nothing designs the component that **performs** `calendar.write`, holds the Google credential, retries, and links a receipt.

Deleting `internal/cardrewards` would delete the only Google Calendar write client. This is a gap against the spec's own non-goal. Options for the owner and `bubbles.plan`: (1) a small platform effect executor in the core (new capability, new spec or a scope in 115); (2) keep `gcal_client.go` by moving it to a neutral package (`internal/effects/calendar`) before deletion and call it from the effect executor, still needs the executor; (3) ship v1 without calendar delivery and keep it on the old code until an effect layer exists, which keeps part of `internal/cardrewards` alive and weakens "bespoke code is deleted". This design recommends (2) plus a minimal executor scope owned by spec 115 or a new 118, PROPOSED. The effect class (F-117-CAL-01) is the owner's: `self` (the owner's own calendar) with an auto-approve policy, or queued every month. Because interim promotion in spec 115 permits only apps with no `outbound` action, an `outbound` classification would also delay promotion until the queue exists.

## Parallel Running And Rollback (D-117-6)

- Old routes (`/cards/*`, `/api/cards*`) keep serving unchanged until deletion. Flag `card_rewards` keeps controlling them (`config/feature-flags.mvp.yaml:6`).
- The shell shows the new wallet at `/shell/apps/card-rewards`. A differences view lists record-versus-table differences per collection (derived from the migration report plus a live diff). It is read-only.
- Rollback (SCN-117-014): disable the app (spec 115 retires the live version), keep the old pages, discard or keep records. No code path writes the old tables from the app.

## Deletion (D-117-7, R-117-12)

Run as a separate command, refused without an acceptance record (SCN-117-012). One commit per group so a failure can be reverted.

### List confirmed by a reference search (2026-12-15, case-insensitive grep over `internal cmd scripts tests config docs ml web`)

| Group | Items |
|---|---|
| Domain | `internal/cardrewards/` (all files and `testdata/`) |
| API | `internal/api/cardrewards.go`; `CardRewardsHandler` and `CardRewardsWebHandler` fields in `internal/api/health.go:205-210,288-297`; mounts in `internal/api/router.go` (`:357-360` API, `:568-579` web) |
| Web | `internal/web/cardrewards.go`, `cardrewards_templates.go`, `cardrewards_dashboard_templates.go`, `cardrewards_render_test.go`; the "Cards" link in `internal/web/appshell.go:31` and its test |
| Scheduler and wiring | `internal/scheduler/cardrewards.go` and its test, references in `internal/scheduler/scheduler.go`, `cmd/core/wiring_cardrewards_scheduler.go`, and card references in `cmd/core/{connectors,services,wiring,main}.go` |
| Connector | `internal/connector/cardrewards/` |
| Import tool | `cmd/cardrewards-import/` and `internal/cardrewards/import.go` (inside the domain package) |
| Config | `internal/config/cardrewards.go` and test; card references in `internal/config/config.go`, `internal/config/secret_keys.go:42-43`; the `card_rewards:` block `config/smackerel.yaml:953-970` and comment lines `:654-655,951,2381`; flag `card_rewards` in `config/feature-flags.mvp.yaml:6,16` and `config/feature-flags.next.yaml:6` (flag edits are `bubbles.train`'s, F-117-FLAG-01) |
| Experience inventory | `internal/experience/consumer_inventory.go:173` entry |
| Tables | One forward migration dropping the ten tables in dependency order (`card_recommendations`, `signup_bonuses`, `card_selections`, `card_offers`, `rotating_category_observations`, `rotating_categories`, `category_aliases`, `user_cards`, `card_runs`, `card_catalog`). `057_card_rewards.sql` stays in the tree; the runner applies by filename (`migrate.go:46-95`), so a fresh database creates then drops. The spec 111 manifest classification of the ten tables is removed in the same change |
| Python sidecar | `ml/app/card_categories.py`, the card endpoint in `ml/app/main.py`, card types in `ml/app/domain.py`, `ml/tests/test_card_categories.py`, card references in `ml/tests/conftest.py` and `test_ollama_*.py`; kept if the app extractor still calls that endpoint (decide at delivery) |
| Tests | `tests/integration/card_rewards_migration_test.go`, `tests/integration/cardrewards_extract_test.go`, `tests/e2e/cardrewards_api_test.go`; `web/pwa/tests/cardrewards_chrome.spec.ts`, `cardrewards_dashboard.spec.ts`, `cardrewards_admin.spec.ts`, `cardrewards_recommendations.spec.ts`, `cardrewards_offers_selections.spec.ts`; card cases inside `coherent_foundation_canary.spec.ts`, `coherent_appearance.spec.ts`, `unified_journey.spec.ts`, `synthesis_truth.spec.ts`, `qf_decisions_surface.spec.ts` |
| Docs and specs | card references in `docs/Development.md`; specs 083, 092, 097 move to `specs/_archive/` and `specs/_archive/README.md` is updated (R-117-13) |

### Items missing from `spec.md` R-117-12

1. `ml/` Python files and tests (above).
2. The tests above (R-117-12 lists none).
3. `docs/Development.md` references.
4. **Registration-invite admin (spec 093).** `/admin/invites` is registered by `CardRewardsWebHandler.RegisterRoutes` (`internal/web/cardrewards.go:210-218`) and its methods and templates hang off that type (`internal/web/invites.go:3-6,99`, `invites_templates.go`). The invite repo is wired through `CardRewardsWebHandler.SetInvites` (`internal/api/health.go:205-210`, `cmd/core/wiring.go`). Deleting `internal/web/cardrewards*.go` and the handler removes the invite admin and with it the way to mint registration invites. The invite admin is a product concern, not card rewards (the comment at `cardrewards.go:210-213` already says so). It must be re-homed to a first-party handler before deletion. This is a prerequisite scope in this packet, and spec 093's tests must pass unchanged afterward. F-117-INVENTORY-01 named `invites.go` and `health.go` but did not state the consequence.
5. `internal/cardrewards/gcal_client.go` is the only Google Calendar write client (see Calendar section).

A second reference search runs immediately before deletion; the build, unit tests and a route inventory then show no reference to removed code (SCN-117-013). The route inventory test already exists in some form in `internal/experience/consumer_inventory.go`; its card entry goes with the deletion.

## Configuration (SST)

Keys for this packet only: `cards_cutover.backup_max_age_s`, and the shell and app keys defined in 115 and 116. The `card_rewards:` section is removed at deletion. No hostnames. No default values chosen here.

## Observability

During cutover: counters `cards_migration_rows_total{table,outcome}` (`read|written|unchanged|skipped`), `cards_parity_cases_total{outcome}` (`equal|different|accepted`). Bounded labels only. The report and acceptance record are the evidence trail.

## Security

- No card number, credential or issuer login is stored or used. The migration copies only the columns listed in the map; none holds such data.
- The Google credential stays an SST secret in the core effect layer; it is never copied into records or the app bundle, and never logged (spec 097 FR-097-07).
- Activation approval is decided in the shell with session authentication and the mutation guard (spec 116 S4). Under the interim posture OD-116-1 the actor recorded is `owner` with `auth_source = shared_token`.
- Backups contain the card data and are handled by spec 048's existing rules.

## Failure Modes

| Failure | Behaviour |
|---|---|
| No fresh backup | Migration refuses |
| Row fails validation | Skipped with reason; counts still reconcile |
| Dangling reference | Skipped with reason; listed |
| Parity difference | Listed; owner accepts or the port is fixed; no deletion |
| Acceptance not recorded | Deletion refuses |
| Effect layer absent | Calendar journey stays on old code; deletion refuses until resolved (OD-117-1) |
| Release absent | Rendered wallet journey cannot be accepted; data migration and optimizer parity can still be done |

## Testing And Validation Strategy

Test categories from `state.json`: unit, integration, e2e-api, e2e-ui, stress. Every row below is a plan; none has run.

| Scenario | Type | Location (proposed) | Assertion |
|---|---|---|---|
| SCN-117-001 | integration | `tests/integration/cards_migration_test.go` | Per-table counts reconcile; skipped rows have reasons |
| SCN-117-002 | integration | same | Second run: no new versions, identical digests |
| SCN-117-003 | integration | same | Every `*_cents` equals source; no float in any stored body |
| SCN-117-004 | integration | app tests under `apps/card-rewards/tests` run by `./smackerel.sh app test` | Optimizer output bytes equal the golden |
| SCN-117-005 | unit (app test) | same | Points not valued as cash without a declared rate |
| SCN-117-006 | integration | same | Recommendations and UIDs equal old output |
| SCN-117-007 | e2e-ui | `web/pwa/tests/shell_cards_wallet.spec.ts` (second machine on the tailnet) | Wallet shown from migrated records; **blocked on a release** |
| SCN-117-008 | e2e-ui | `shell_cards_activation.spec.ts` | Tap, confirm in host UI, offer activated, receipt shown, nothing sent to any issuer; first-party control variant runs before the release |
| SCN-117-009 | e2e-api | `tests/e2e/cards_activation_test.go` | Deny leaves the offer unchanged |
| SCN-117-010 | e2e-api | same | Gateway stopped: view and approve both work |
| SCN-117-011 | integration | `cards_extractor_test.go` | Schema failure writes no offer; ledger holds the failure |
| SCN-117-012 | integration | `cards_deletion_guard_test.go` | Deletion refuses without acceptance; old routes still serve |
| SCN-117-013 | unit + build | CI `./smackerel.sh check` and route inventory | No reference to removed code |
| SCN-117-014 | integration | `cards_rollback_test.go` | Old pages remain the system of record; no write reaches old tables from the app |
| Invite admin move | e2e-api | existing spec 093 tests | Pass unchanged after re-homing |

Adversarial cases: a migrated record altered by hand then re-migrated (must not overwrite a person-authored field); a duplicate `(card_catalog_id, nickname)`; a dangling `user_card_id`; an offer with `limit_cents` at the integer boundary; an erased snapshot used as parity input.

Evidence rule (R-117-15): parity claims in `report.md` cite executed output with the command and exit code, never inspection.

## Complexity Tracking

| Deviation | Simpler alternative | Why rejected |
|---|---|---|
| Parallel running plus an acceptance record | Big-bang cutover | No deletion before the owner accepts (Hard Constraint). |
| Goldens from the old code kept as app tests | Compare live old vs new at acceptance | Old code disappears at deletion; goldens keep the parity check reproducible afterward. |
| Migration as writer class `migration` | Treat as `person` | Provenance must say where the values came from (P-PROVENANCE). |
| Re-home invite admin before deletion | Delete with the card handler | Would remove the way to issue registration invites. |

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Keep card-rewards tables and add a thin app over them | Defeats the store; the app would own bespoke tables. |
| Migrate edit history by reconstructing from `updated_at` | The source holds no history; reconstruction would invent it. |
| Delete as soon as the data migrates | Violates P-ACCEPT and P-DELETE-LAST. |
| Gmail-promo extractor now | A new capability; this packet adds none. See OD-117-5. |

## Open Decisions

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-117-1 | Who builds effect execution (`calendar.write`) and what is its class | Minimal executor scope, neutral package for the Google client; class chosen by owner | Owner, `bubbles.plan` |
| OD-117-2 | Which card actions auto-approve by owner policy (everything except activation) or all queue | Activation queued; other `self` edits by policy | Owner |
| OD-117-3 | Freeze old writes at acceptance | Yes, recorded in the acceptance record | Owner |
| OD-117-4 | Can surfaces collect text input; if not, first-party forms for data entry | First-party forms if the release has no input operation | Owner after reading the release inventory |
| OD-117-5 | "Gmail-promo" wording against scraping extraction | Port scraping only for v1 | `bubbles.analyst` |
| OD-117-6 | Spec 114 design: exactness keyword for ratios and last-writer field protection | Raise against 114 | `bubbles.design` (114) |
| OD-117-7 | Keep the Python extraction endpoint after cutover | Decide at delivery from the extractor wiring | `bubbles.plan` |
| F-117-EXTRACT-01 | Model extractor under "no agent" | Allowed in extractors only | Owner |
| F-117-CAL-01 | Calendar effect class | See OD-117-1 | Owner |
| F-117-ACTIV-01 | Activation records state only | Yes | Owner |
| F-117-SPEC097-01 | Spec 097 banner reads `in_progress`, state says `done` | Reconcile at archive | `bubbles.plan` |
| F-117-FLAG-01 | Remove `card_rewards` flag | `bubbles.train` | `bubbles.train` |

## Conflicts Found In spec.md

1. R-117-12's deletion list omits the Python sidecar files, the tests, the docs, and the invite admin that depends on the card web handler. Reported above.
2. R-117-09 and Non-goal 1 say no new platform capability, yet the calendar effect needs an executor that no packet designs and the Google client sits in the package to be deleted.
3. R-117-10 and the Direction say "Gmail-promo extraction"; the code scrapes issuer pages and has no mail extraction.
4. R-117-07 says the app provides screens for every journey; whether Ozhiva surfaces can collect text is unknown, so data-entry journeys may be first-party forms rather than surfaces.
5. SCN-117-007 and the Success Signal need rendering, which is blocked on an Ozhiva release (X1, X2). The spec states this; the acceptance and deletion sequence therefore cannot complete before then.
6. Section 3 says specs 083/092/097 "retire at parity", and `specs/_archive/README.md:11` says the same, but spec 097's banner contradicts its state (F-117-SPEC097-01).

## Scope Order (input to `bubbles.plan`)

Unblocked by an Ozhiva release: (1) backup gate and migration with report; (2) golden capture from the old code; (3) app port of optimize, recommend, reconcile, calendar identity with parity runs; (4) re-home the invite admin; (5) activation as a queued action through a first-party control; (6) effect-layer decision and move of the calendar client; (7) parallel-running diff view. Blocked on a release: (8) rendered wallet in a browser from a second machine and the owner's acceptance; (9) acceptance record; (10) deletion. Scopes 1 to 7 need no Ozhiva release; they do need specs 114, 115 and the unblocked part of 116.
