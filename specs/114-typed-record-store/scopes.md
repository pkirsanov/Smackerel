# Scopes: 114 Typed Record Store

> **Packet status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed; owned by `bubbles.train`)
> **Owner of this artifact:** `bubbles.plan` · **Authored:** 2026-12-15 (planning only; no source, test or config file was changed)
> **Inputs read:** [spec.md](spec.md) (`bubbles.analyst`), [design.md](design.md) (`bubbles.design`, pass of 2026-12-15 at commit `d200fde5`), `state.json`.

## What This File Is, And Is Not

This plan converts [spec.md](spec.md) and [design.md](design.md) into eight scopes for the generic typed record store. The foundation (scope 01) is planned before any consumer. Scopes 01 to 07 need no owner input, no Ozhiva release, no browser authentication work and no spec 111 delivery. Scope 08 is the only blocked scope and is last. The first consumer, card rewards, is planned in spec 117, which depends on scopes 01 to 06 here.

Every Definition-of-Done item below is **unchecked**. No scope has started. No evidence block exists because no scope has run. Every path in a Test Plan row is a **proposed** location taken from `design.md` or derived from repository conventions; **no listed test file exists yet**, and `scenario-manifest.json` therefore carries empty `linkedTests`. Status words follow the repository convention `Not Started` / `In Progress` / `Done` / `Blocked`. Only `Not Started` and `Blocked` appear here.

**Blocked** means the scope cannot start, or cannot reach its stated outcome, until the named item exists. **Not Started** means it can start now; any owner decision listed under it is a pending default, not a blocker. Blocker tokens used in this file:

| Token | Meaning |
|---|---|
| `[REL]` | Needs a published Ozhiva release (cross-repo dependencies X1/X2 in `docs/Direction.md`). A test-key candidate is not a release. |
| `[AUTH]` | Needs per-user session authentication and the mutation trust guard mounted (BUG-070-001, status `blocked`). |
| `[111]` | Needs delivery of spec 111 (corpus portability and sensitivity). |
| `[OWNER:id]` | Needs a decision that only the owner can make. The id names the open item. |
| `[PLAT:n]` | Needs a scope of another Smackerel platform packet (114 to 117) that is itself not yet done. Listed under `Depends On`, not treated as an external blocker. |

**Ordering rule used here.** Scope numbers are execution priority: work that needs neither owner input nor an Ozhiva release comes first. Gating is by the `Depends On` edges, not by number alone. A `Blocked` scope does not hold up a later scope unless that later scope lists it under `Depends On`. This relaxes the strictly linear 'N waits for N-1' rule on purpose, so unblocked work is not parked behind blocked work. Recorded in `report.md` (reconciliation PR-02).

## Execution Outline

### Phase Order

1. **SCOPE-01 Schema registry, store migration and configuration keys** (Not Started): migration `068` tables, immutability trigger, content-addressed schemas, compatibility check, `records.*` SST keys.
2. **SCOPE-02 Validated writes with provenance and exact money** (Not Started): `RecordService.Put` validates against the current schema, enforces exact money, stores provenance and digest; no HTTP or MCP write route exists.
3. **SCOPE-03 Namespaces, authorship protection and optimistic concurrency** (Not Started): writer-class matrix, namespace ownership, person-authored field protection, head-lock write order and conflict refusal.
4. **SCOPE-04 Bitemporal reads** (Not Started): `Get`, `List`, `AsOf(txCursor, validAt)` with the four-step rule and `corrects_version_no`.
5. **SCOPE-05 Sealed snapshots** (Not Started): `SealSnapshot` and `ReadSnapshot` with a recomputed digest and a `SnapshotHandle` a host can bind.
6. **SCOPE-06 Erasure and honest snapshot refusal** (Not Started): audited `Erase` removes values from versions and snapshots and leaves a value-free tombstone; erased snapshots refuse by name.
7. **SCOPE-07 Stress measurement and configuration limits** (Not Started): measure write-head throughput and snapshot read time; replace provisional `records.*` values with measured ones; confirm or revise the head-lock decision.
8. **SCOPE-08 Manifest registration and export, import, erase round trip** (Blocked): register every record table in the spec 111 manifest, prove the export-import round trip and align the snapshot canonical form.

### New Types And Signatures

```text
package internal/records
type RecordService interface { RegisterSchema; Put; Tombstone; Get; List; AsOf; SealSnapshot; ReadSnapshot; Erase }
type Writer { Class: person|agent|app_run|approved_proposal|migration; ID string; AppVersionDigest, RunID, ProposalID, GrantRef string }
type SnapshotHandle { ID, Digest string; SchemaIdentities map[string][]string; Provenance Provenance; SealedAt time.Time }
refusals: invalid_field | money_not_exact | field_protected | conflict | namespace_denied | snapshot_unknown | snapshot_erased | snapshot_corrupt
schema keywords: x-money (minor_units|decimal) | x-authorship (person-authored|derived) | x-sensitivity (low|medium|high)
tables (migration 068): record_namespaces, record_schema_versions, record_collections, record_collection_schemas, record_tx_head, record_versions, record_snapshots, record_erasures
SST keys: records.max_body_bytes, records.max_collections_per_namespace, records.snapshot_read_timeout_ms, records.erase_enabled
```

### Validation Checkpoints

- After SCOPE-01: `./smackerel.sh test unit` and `./smackerel.sh test integration` green with the migration applied twice.
- After SCOPE-03: writer matrix complete; no later scope may widen a writer class without a matrix change.
- After SCOPE-05: snapshot determinism proven under a racing writer; specs 115 and 116 may start consuming `SnapshotHandle`.
- After SCOPE-06: spec 117 SCOPE-03 (migration job) may start.
- After SCOPE-07: `records.*` values are measured, not provisional.
- SCOPE-08 runs only after spec 111 delivers its manifest and round-trip code.

## Scope Summary

| Scope | Name | Status | Depends On | Blocked by | Scenarios |
|---|---|---|---|---|---|
| SCOPE-01 | Schema registry, store migration and configuration keys | Not Started | none (root scope) | - | `SCN-114-009` |
| SCOPE-02 | Validated writes with provenance and exact money | Not Started | SCOPE-01 | - | `SCN-114-001`, `SCN-114-002`, `SCN-114-003` |
| SCOPE-03 | Namespaces, authorship protection and optimistic concurrency | Not Started | SCOPE-02 | - | `SCN-114-006`, `SCN-114-007`, `SCN-114-013` |
| SCOPE-04 | Bitemporal reads | Not Started | SCOPE-02 | - | `SCN-114-008` |
| SCOPE-05 | Sealed snapshots | Not Started | SCOPE-03, SCOPE-04 | - | `SCN-114-004` |
| SCOPE-06 | Erasure and honest snapshot refusal | Not Started | SCOPE-05 | - | `SCN-114-012`, `SCN-114-005` |
| SCOPE-07 | Stress measurement and configuration limits | Not Started | SCOPE-06 | - | none (requirement-traced) |
| SCOPE-08 | Manifest registration and export, import, erase round trip | Blocked | SCOPE-06; spec 111 SCOPE-01 (manifest and exhaustive check) and SCOPE-03, SCOPE-04, SCOPE-05 (export, import, round trip), SCOPE-06 (delete) | `[111]` spec 111 is `in_progress` and undelivered. Its `design.md` decides D1 to D8, but its `scopes.md` still lists `F-111-MANIFEST-01` as blocking, and no manifest, export, import or delete code exists. No `[OWNER]` item. | `SCN-114-010`, `SCN-114-011` |

## Scope Dependency Graph

```text
SCOPE-01 (foundation: schema, migration, config)
   └─> SCOPE-02 (validated writes, exact money)
          ├─> SCOPE-03 (namespaces, authorship, concurrency) ─┐
          └─> SCOPE-04 (bitemporal reads) ─────────────────────┴─> SCOPE-05 (snapshots)
                                                                         └─> SCOPE-06 (erasure, honest refusal)
                                                                                ├─> SCOPE-07 (stress, limits)
                                                                                └─> SCOPE-08 [Blocked: spec 111] (manifest, round trip)
```

---

## Scope 1: Schema registry, store migration and configuration keys (SCOPE-01)

**Status:** Not Started
**Depends On:** none (root scope)
**Owner decisions pending (default used, not blocking a start):** OD-114-6 (exactness keyword for non-money decimals; person-authored protection by last writer class). Plan default: accept both, as `design.md` proposes. If design rejects, spec 117 SCOPE-03 mapping must be re-planned.
**Foundation:** `foundation: true` (capability foundation per `design.md` Capability Foundation)
**Requirements:** R-114-02, R-114-03, R-114-09, R-114-16 (storage half)
**Scenarios:** SCN-114-009
**Surfaces:** `internal/db/migrations/068_typed_record_store.sql` (next free number; confirm at delivery because 115 and 116 also add migrations and are ordered after this packet), new package `internal/records`, `internal/config`, `config/smackerel.yaml`, `scripts/commands/config.sh`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-009 — Schema evolution keeps old records readable
  Given records stored under V1
  When V2 is registered with a compatible change
  Then V1 records are still readable
    And new writes validate against V2
```

### Implementation Plan

- Write migration `068_typed_record_store.sql` from the design target: `record_namespaces`, `record_schema_versions`, `record_collections`, `record_collection_schemas`, `record_tx_head`, `record_versions`, `record_snapshots`, `record_erasures`; `CREATE TABLE IF NOT EXISTS` style like 057 so a re-run is a no-op. Forward-only: rollback is a new forward migration plus a backup restore (spec 048); state this in the migration header.
- Add the immutability trigger on `record_versions` modelled on `067_synthesis_causal_event_truth.sql:450-466`: `UPDATE` or `DELETE` raises `55000` unless the transaction set `smackerel.record_erase = on` with `SET LOCAL`. It is defense in depth, not a security boundary; the boundary is the Go package.
- Implement `RegisterSchema`: canonical bytes = sorted-key compact JSON; `schema_digest = sha256:<hex>`; identical bytes return the existing digest; validate schemas against a meta-schema declaring `x-money`, `x-authorship` (default `derived`), `x-sensitivity`; compatibility rules from `design.md` Schemas (removed required property, changed `type`, changed `x-money`, `person-authored` to `derived` are incompatible and need an explicit owner-approved migration function).
- Add the `records:` section to `config/smackerel.yaml` (`max_body_bytes`, `max_collections_per_namespace`, `snapshot_read_timeout_ms`, `erase_enabled`), projected by `scripts/commands/config.sh` (`required_value` pattern) and read by a Go loader that refuses absence (`internal/config/cardrewards.go` pattern). No default in Go source, no `${VAR:-x}` in compose (Gate G028). Initial values are chosen at delivery with the basis written next to each key and marked provisional; SCOPE-07 replaces them with measured values.
- Register bounded-label metrics `records_writes_total{outcome}`, `records_snapshot_reads_total{outcome}`, `records_erasures_total`, `records_write_head_wait_seconds` through the existing `internal/metrics` pattern. No record ids, field names or namespaces as label values.
- Document the package and tables in `docs/Development.md` (package table) and `docs/Architecture.md` if present.

**Change Boundary**

- Allowed: new `internal/records`, new migration file, `internal/config` (new file), `config/smackerel.yaml` and `scripts/commands/config.sh` (new `records:` keys only), `internal/metrics` (new collectors), docs.
- Excluded and must stay untouched: `internal/cardrewards`, every existing migration, the observed-corpus tables, `internal/api` routes (no HTTP or MCP write surface, R-114-18).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-01-01 | integration | `tests/integration/records_schema_test.go` | **Regression:** SCN-114-009 — V1 records read after V2 is registered, new writes validate against V2, an incompatible V2 is refused without a migration step, identical bytes return the existing digest. | `./smackerel.sh test integration` |
| TP-01-02 | unit | `internal/records/schema_canonical_test.go` | Canonical bytes are stable under key reordering; identical bytes return the existing digest; each incompatible-change rule refuses without a migration function (R-114-03). | `./smackerel.sh test unit` |
| TP-01-03 | integration | `tests/integration/records_immutability_test.go` | `UPDATE` and `DELETE` on `record_versions` outside the erase path raise `55000`; the same statements succeed only inside the erase switch (adversarial case required by design). | `./smackerel.sh test integration` |
| TP-01-04 | unit | `internal/config/records_test.go` | The loader refuses each absent `records.*` key and has no code default (SST rule). | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-114-009 — Schema evolution keeps old records readable: records stored under V1 stay readable after a compatible V2 is registered and new writes validate against V2. Its persistent regression test (`tests/integration/records_schema_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Migration `068` applies on a fresh disposable database and re-applies as a no-op; evidence is the `./smackerel.sh test integration` output recorded in `report.md`.
- [ ] An `UPDATE` or `DELETE` on `record_versions` outside the erase switch raises `55000` (adversarial case).
- [ ] Every `records.*` key is read fail-loud from `config/smackerel.yaml`; an absent key stops start-up and no default exists in Go source or compose.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 2: Validated writes with provenance and exact money (SCOPE-02)

**Status:** Not Started
**Depends On:** SCOPE-01
**Requirements:** R-114-04, R-114-05, R-114-08, R-114-16 (read rule), R-114-17, R-114-18, R-114-19 (satisfied by absence of a browser write path)
**Scenarios:** SCN-114-001, SCN-114-002, SCN-114-003
**Surfaces:** `internal/records` (service, validator, money, clock), `internal/metrics`; no route, no MCP tool

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-001 — A valid write is stored with provenance
  Given a collection "offers" with schema version V1
  When the owner writes an offer that satisfies V1
  Then a new record version is stored
    And it names the owner as writer, a valid-time range and a transaction time
```

```gherkin
Scenario: SCN-114-002 — An invalid write is refused and stores nothing
  Given a collection with schema version V1 requiring "rate" as a non-negative decimal
  When a write carries "rate" as "abc"
  Then the write is refused with the field name
    And the record count and history are unchanged
```

```gherkin
Scenario: SCN-114-003 — Money never becomes a float
  Given a field declared as money
  When a write supplies a binary floating-point number
  Then the write is refused
```

### Implementation Plan

- `RecordService.Put(ctx, Write)` in one transaction: resolve namespace and collection, validate the body with `jsonschema/v6` (`go.mod:19`), enforce `x-money` (`minor_units` must be a JSON integer; `decimal` must match `^-?[0-9]+(\.[0-9]+)?$`), build the version with writer identity, source artifact ids, schema digest, valid time, transaction time and `content_digest` over canonical body bytes.
- Decode with `json.Decoder.UseNumber` so a float is never produced and then compared. Refusal vocabulary: `invalid_field`, `money_not_exact`, `field_protected`, `conflict`, `namespace_denied`; each names the field or version, and nothing is stored on refusal.
- Inject a `Clock` interface (no config default) so tests and the app runtime replay (spec 115) control time. Sensitivity: store `sensitivity_tier` as `low|medium|high` or NULL; document that a reader applying a ceiling treats NULL as `high` (R-114-16; the enforcement point is spec 111).
- State in code review notes and in tests that the store never writes the observed corpus and mounts no route: a boundary test asserts the artifact tables are untouched by any service call and that the router registers no records write path (R-114-17, R-114-18). Browser-originated writes are out of this spec until F-114-AUTH-01 is closed (R-114-19).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-02-01 | integration | `tests/integration/records_write_test.go` | **Regression:** SCN-114-001 — a valid write stores a new version naming its writer, valid-time range and transaction time; the version reads back from PostgreSQL. | `./smackerel.sh test integration` |
| TP-02-02 | integration | `tests/integration/records_write_test.go` | **Regression:** SCN-114-002 — a write with rate "abc" is refused with the field name; record count and history are unchanged (the unit-level refusal naming is covered in `internal/records/validate_test.go`). | `./smackerel.sh test integration` |
| TP-02-03 | unit | `internal/records/money_test.go` | **Regression:** SCN-114-003 — `1.5`, `1e2` and `15.0` are refused for `x-money: minor_units`; `"15.50"` is accepted for `decimal`; numbers are decoded with `UseNumber` so no float is produced. | `./smackerel.sh test unit` |
| TP-02-04 | integration | `tests/integration/records_boundary_test.go` | Record service calls leave the observed-corpus tables byte-identical; the HTTP router and MCP registry expose no records write path (R-114-17, R-114-18). | `./smackerel.sh test integration` |
| TP-02-05 | unit | `internal/records/sensitivity_test.go` | Unset sensitivity is stored as NULL and a ceiling reader treats it as `high`; per-property `x-sensitivity` raises the version tier to the maximum (R-114-16). | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-114-001 — A valid write is stored with provenance: a write that satisfies schema V1 is stored as a new version carrying writer identity, valid time and transaction time, and reads back from the live test database. Its persistent regression test (`tests/integration/records_write_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-002 — An invalid write is refused and stores nothing: an invalid field value is refused with the field name and the record count and history are unchanged. Its persistent regression test (`tests/integration/records_write_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-003 — Money never becomes a float: a binary floating-point value for a money field is refused and exact forms are accepted. Its persistent regression test (`internal/records/money_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The record service never writes the observed corpus and no HTTP or MCP route can write a record; the boundary test asserts both.
- [ ] Sensitivity is stored as the spec 111 ladder value or NULL and an unset value reads as the most restrictive.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 3: Namespaces, authorship protection and optimistic concurrency (SCOPE-03)

**Status:** Not Started
**Depends On:** SCOPE-02
**Owner decisions pending (default used, not blocking a start):** OD-114-5 (head-lock serialisation vs sequence plus fence): plan default head lock; SCOPE-07 measures it.
**Requirements:** R-114-01, R-114-06, R-114-07, P-SEPARATE, P-PROTECT
**Scenarios:** SCN-114-006, SCN-114-007, SCN-114-013
**Surfaces:** `internal/records` (authorize, authorship, head lock)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-006 — Regeneration keeps person-authored fields
  Given a record whose field "activated" the owner set to true
  When a new app version recomputes derived fields for that record
  Then "activated" is still true
    And the derived fields are new versions with the app version as provenance
```

```gherkin
Scenario: SCN-114-007 — An app cannot write another namespace
  Given apps A and B with separate namespaces
  When app A attempts to write a record in B's namespace
  Then the write is refused
```

```gherkin
Scenario: SCN-114-013 — Concurrent writers do not lose an update
  Given two writers read version N of a record
  When both submit a change based on N
  Then exactly one succeeds
    And the other is refused with a conflict that names version N
```

### Implementation Plan

- Implement the writer classes `person`, `agent`, `app_run`, `approved_proposal`, `migration` and the service-level matrix from `design.md` Security And Authorization; an `agent` writer may register a schema on a branch only and never `Put` live.
- Namespace ownership: an `app_run` writer carries an app id that must equal the namespace app; `person`, `approved_proposal` and `migration` writers may name any app namespace; platform namespaces are created by the core only.
- Authorship: `x-authorship` per property (default `derived`); an `app_run` or `agent` write that changes a `person-authored` field is refused (`field_protected`); the new version copies unchanged person-authored values forward from the latest version so a regenerated app that omits them cannot erase them; `field_authorship` records the last writer class per field (OD-114-6 default).
- Write order: `UPDATE record_tx_head SET seq = seq + 1 RETURNING seq` takes a row lock held to commit, then compare `expected_version_no` with the latest version; a mismatch returns `conflict` naming the current version. This makes `tx_seq` order equal commit order, which spec 114 snapshots rely on (SCOPE-05).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-03-01 | integration | `tests/integration/records_authorship_test.go` | **Regression:** SCN-114-006 — `activated` set by the owner stays true after an `app_run` recompute; derived fields are new versions naming the app version digest; an `app_run` write that changes `activated` is refused with `field_protected`. | `./smackerel.sh test integration` |
| TP-03-02 | unit | `internal/records/namespace_test.go` | **Regression:** SCN-114-007 — an `app_run` writer carrying app A is refused when it targets a collection in namespace B; the service-level writer matrix is checked cell by cell. | `./smackerel.sh test unit` |
| TP-03-03 | integration | `tests/integration/records_concurrency_test.go` | **Regression:** SCN-114-013 — two writers read version N and both submit: exactly one succeeds and the other gets `conflict` naming version N. | `./smackerel.sh test integration` |
| TP-03-04 | integration | `tests/integration/records_writer_matrix_test.go` | Every cell of the writer-class matrix: allowed cells store, refused cells return the named refusal (design Security matrix). | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-114-006 — Regeneration keeps person-authored fields: a person-authored field survives a regenerated app recompute and derived fields become new versions with the app version as provenance. Its persistent regression test (`tests/integration/records_authorship_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-007 — An app cannot write another namespace: a write into another app namespace is refused. Its persistent regression test (`internal/records/namespace_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-013 — Concurrent writers do not lose an update: two writers based on the same version cannot both succeed and the loser is told the current version. Its persistent regression test (`tests/integration/records_concurrency_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Every cell of the writer-class matrix in `design.md` is asserted, allowed and refused.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 4: Bitemporal reads (SCOPE-04)

**Status:** Not Started
**Depends On:** SCOPE-02
**Owner decisions pending (default used, not blocking a start):** OD-114-1 (the bitemporal rule is a design invention beyond the spec text; the plan uses the four-step rule as written in `design.md`).
**Requirements:** R-114-09, R-114-10, P-HISTORY
**Scenarios:** SCN-114-008
**Surfaces:** `internal/records` (read path)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-008 — Bitemporal correction
  Given a record that was recorded on day 5 as valid from day 1
  When a correction on day 9 says it was actually valid from day 3
  Then a query "as known on day 6" returns valid-from day 1
    And a query "as known on day 10" returns valid-from day 3
```

### Implementation Plan

- Implement `AsOf(txCursor, validAt)`: take versions with `tx_seq <= txCursor`; drop any version named by another version's `corrects_version_no`; keep versions with `valid_from <= validAt` and (`valid_to` NULL or `valid_to > validAt`); return the greatest `valid_from`, ties to the greatest `version_no`; a `tombstone` result means absent.
- `Get` and `List` default to `AsOf(current head, now)`. An ordinary update has no `corrects_version_no` and starts a new segment at `valid_from = tx_time` unless the caller supplies one.
- Use integer cursors, never RFC3339 second-precision text (spec 111 finding at `internal/api/capture.go:388`).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-04-01 | integration | `tests/integration/records_bitemporal_test.go` | **Regression:** SCN-114-008 — day-5 record valid from day 1, day-9 correction valid from day 3: "as known day 6" returns valid-from day 1 and "as known day 10" returns valid-from day 3; tie-break and tombstone cases included. | `./smackerel.sh test integration` |
| TP-04-02 | unit | `internal/records/asof_test.go` | Table-driven rule check: tie-break by `version_no`, tombstone means absent, correction removes the corrected version, integer cursor only. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-114-008 — Bitemporal correction: the four-step bitemporal read rule returns valid-from day 1 as known on day 6 and valid-from day 3 as known on day 10. Its persistent regression test (`tests/integration/records_bitemporal_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The bitemporal read rule has table-driven unit coverage for tie-break, tombstone and correction cases.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 5: Sealed snapshots (SCOPE-05)

**Status:** Not Started
**Depends On:** SCOPE-03, SCOPE-04
**Requirements:** R-114-11, R-114-12, P-SNAPSHOT
**Scenarios:** SCN-114-004
**Surfaces:** `internal/records` (snapshot)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-004 — A snapshot read is repeatable
  Given a sealed snapshot S over a collection
  When later writes change the collection
    And the snapshot is read again
  Then the bytes returned equal the first read
    And the snapshot identity is unchanged
```

### Implementation Plan

- `SealSnapshot(namespace, collections)` reads the head `seq` under a share lock on the head row, builds canonical snapshot bytes (records ordered by `(collection, record_id)`, sorted-key JSON, integers for money, microsecond integers for times, one line per record joined with newline), stores `tx_cursor`, schema identities and `snapshot_digest`.
- `ReadSnapshot(id)` re-reads each record `AsOf(tx_cursor, sealed time)`, recomputes the digest and compares: mismatch returns `snapshot_corrupt`, unknown id `snapshot_unknown`. No other snapshot is ever substituted. The `snapshot_erased` path is delivered in SCOPE-06.
- `SnapshotHandle` carries `snapshot_id`, `snapshot_digest`, `schema_identities`, provenance (writer classes and app version digests present) and `sealed_at`. Expiry is added by spec 116 when it issues the Ozhiva resource handle (shared contract "Snapshot binding").
- Canonical form: spec 111 D2 rule wins on any disagreement; the alignment check runs in SCOPE-08 when 111 delivers its canonicaliser.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-05-01 | integration | `tests/integration/records_snapshot_test.go` | **Regression:** SCN-114-004 — seal, read, write to the collection, read again: bytes, digest and snapshot identity are equal; includes a read racing a concurrent writer. | `./smackerel.sh test integration` |
| TP-05-02 | integration | `tests/integration/records_snapshot_race_test.go` | A snapshot read racing a concurrent writer returns identical bytes on every repeat (the case the head-lock decision exists for). | `./smackerel.sh test integration` |
| TP-05-03 | integration | `tests/integration/records_snapshot_corrupt_test.go` | A stored-digest mismatch returns `snapshot_corrupt` and the bytes are never served; an unknown id returns `snapshot_unknown`. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-114-004 — A snapshot read is repeatable: a sealed snapshot returns identical bytes and an unchanged identity after later writes, including a read that races a writer. Its persistent regression test (`tests/integration/records_snapshot_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A snapshot read that races a writer returns identical bytes on every repeat (adversarial case).
- [ ] A digest mismatch returns `snapshot_corrupt` and never serves the bytes; an unknown id returns `snapshot_unknown`.
- [ ] `SnapshotHandle` exposes identity, digest, schema identities, provenance and sealed time (R-114-12); expiry is left to spec 116.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 6: Erasure and honest snapshot refusal (SCOPE-06)

**Status:** Not Started
**Depends On:** SCOPE-05
**Owner decisions pending (default used, not blocking a start):** OD-114-3 (erase scope over snapshots; keep or drop the erased digest). Plan default: invalidate every snapshot holding the record and replace the digest with `erased`. Owner decision.
**Requirements:** R-114-15, P-ERASE, F-114-ERASE-01
**Scenarios:** SCN-114-012, SCN-114-005
**Surfaces:** `internal/records` (erase), trigger switch in migration `068`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-012 — Erasure removes values, not the fact of erasure
  Given a record with three versions
  When the owner erases it
  Then no version value is readable from the store, history or snapshots
    And a tombstone records the time, the actor and the record id only
```

```gherkin
Scenario: SCN-114-005 — An unknown or erased snapshot is refused honestly
  Given a snapshot id that does not exist, or whose values were erased
  When it is read
  Then the read fails with a named reason
    And no other snapshot is substituted
```

### Implementation Plan

- `Erase(record)` in one transaction: `SET LOCAL smackerel.record_erase = on`; for every version set `body = NULL`, `op = erased`, clear `source_artifact_ids` and `field_authorship`, replace `content_digest` with `erased`; mark every snapshot that included the record `erased_at = now`; insert one `record_erasures` row naming time, actor, record id, counts and invalidated snapshot ids, and no value; delete nothing else.
- Only `person` (owner) may erase (security matrix). The transaction rolls back whole on failure.
- `ReadSnapshot` returns `snapshot_erased` for an erased snapshot. Whole-corpus delete through spec 111 reuses this path per namespace (SCOPE-08).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-06-01 | integration | `tests/integration/records_erase_test.go` | **Regression:** SCN-114-012 — after erasing a three-version record no value is readable from versions, history or snapshots; the tombstone holds time, actor and record id only. | `./smackerel.sh test integration` |
| TP-06-02 | integration | `tests/integration/records_snapshot_test.go` | **Regression:** SCN-114-005 — unknown, erased and digest-mismatched snapshots each fail with a named reason (`snapshot_unknown`, `snapshot_erased`, `snapshot_corrupt`) and no other snapshot is returned. | `./smackerel.sh test integration` |
| TP-06-03 | integration | `tests/integration/records_erase_interrupt_test.go` | An interrupted erase rolls back whole and leaves every value and snapshot intact. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-114-012 — Erasure removes values, not the fact of erasure: erasure removes every value from versions, history and snapshots and leaves a value-free tombstone. Its persistent regression test (`tests/integration/records_erase_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-005 — An unknown or erased snapshot is refused honestly: an unknown or erased snapshot is refused with a named reason and no other snapshot is substituted. Its persistent regression test (`tests/integration/records_snapshot_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] An interrupted erase rolls back whole; no partial erasure is observable.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 7: Stress measurement and configuration limits (SCOPE-07)

**Status:** Not Started
**Depends On:** SCOPE-06
**Owner decisions pending (default used, not blocking a start):** OD-114-5 outcome.
**Requirements:** NFR performance and storage (spec section 9), OD-114-5
**Scenarios:** none in spec.md; scope is traced to the requirements above
**Surfaces:** `tests/stress`, `config/smackerel.yaml`

### Implementation Plan

- Add a stress test that measures write throughput under the head lock, head wait time, and snapshot read time for one namespace under 10,000 records on the disposable test stack. No threshold is claimed in advance; the measured numbers and their basis are written to `report.md` and become the `records.*` values.
- If contention is unacceptable, record that as a finding for `bubbles.design` (sequence plus commit-order fence is the named alternative); do not weaken the snapshot guarantee.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-07-01 | stress | `tests/stress/records_test.go` | Records write-head throughput, head wait and 10,000-record snapshot read time are measured and recorded; `records.*` limits are set from the measurement. | `./smackerel.sh test stress` |

### Definition of Done

- [ ] Measured write-head throughput, head wait and snapshot read time are recorded in `report.md` with the command and exit code, and the `records.*` values reference that measurement.
- [ ] The head-lock decision (OD-114-5) is recorded as kept or routed back to design, with the numbers.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 8: Manifest registration and export, import, erase round trip (SCOPE-08)

**Status:** Blocked
**Depends On:** SCOPE-06; spec 111 SCOPE-01 (manifest and exhaustive check) and SCOPE-03, SCOPE-04, SCOPE-05 (export, import, round trip), SCOPE-06 (delete)
**Blocked by:** `[111]` spec 111 is `in_progress` and undelivered. Its `design.md` decides D1 to D8, but its `scopes.md` still lists `F-111-MANIFEST-01` as blocking, and no manifest, export, import or delete code exists. No `[OWNER]` item.
**Owner decisions pending (default used, not blocking a start):** OD-114-4 plan disposition (see Open Items).
**Requirements:** R-114-13, R-114-14, R-114-15 (corpus delete path), P-MANIFEST, P-ERASE
**Scenarios:** SCN-114-010, SCN-114-011
**Surfaces:** spec 111 manifest and bundle code, `internal/records`, `internal/db`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-114-010 — A record class missing from the export manifest is reported
  Given a collection that is not registered in the portability manifest
  When the manifest completeness check runs
  Then it reports that collection by name
    And the check fails
```

```gherkin
Scenario: SCN-114-011 — Export and import round trip preserves history
  Given a namespace with records, several versions each, and a sealed snapshot
  When the corpus is exported and imported into an empty instance
  Then every record version, provenance and snapshot identity compares equal
```

### Implementation Plan

- Class the tables as `design.md` D-114-9 states: structure tables and `record_snapshots`, `record_erasures` as `corpus`; `record_versions` as `corpus` with `deleteRule: independent`; `record_tx_head` as `operational` (import re-bases it above the highest imported `tx_seq`).
- Import preserves `tx_seq` order by one monotone offset so snapshot cursors stay valid (PROPOSED in design; the round-trip test is the proof).
- Run the alignment check that the snapshot digest canonical form equals the spec 111 export hash canonical form (D2 wins on disagreement).
- Whole-corpus delete through spec 111 uses the SCOPE-06 erase path per namespace.
- Ordering hazard and plan disposition: whichever of 111 and 114 lands second owns the classification rows for the other's tables. Neither has landed. This scope is therefore a `Blocked` follow-up, not a failing-by-design check landed early (see OD-114-4 in Open Items).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-08-01 | integration | `tests/integration/records_manifest_test.go` | **Regression:** SCN-114-010 — a record table absent from the spec 111 manifest is named and the completeness check fails (uses the spec 111 harness once it exists). | `./smackerel.sh test integration` |
| TP-08-02 | integration | `tests/integration/records_roundtrip_test.go` | **Regression:** SCN-114-011 — export a namespace with several versions per record and a sealed snapshot, import into an empty instance: every version, provenance and snapshot identity compares equal and snapshot reads still verify. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-114-010 — A record class missing from the export manifest is reported: a collection not registered in the portability manifest is reported by name and the completeness check fails. Its persistent regression test (`tests/integration/records_manifest_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-114-011 — Export and import round trip preserves history: export then import into an empty instance preserves every record version, provenance and snapshot identity. Its persistent regression test (`tests/integration/records_roundtrip_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The snapshot digest canonical form equals the spec 111 export hash canonical form, shown by a shared-vector test.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Open Items And Owner Decisions

| Id | Item | Plan default | Route |
|---|---|---|---|
| OD-114-1 | Bitemporal read rule (four steps) is a design invention beyond spec text. Accept? | Four-step rule as designed | `bubbles.analyst` / owner |
| OD-114-2 | Is `person-authored` declared in the schema or in the app manifest? | In the schema (`x-authorship`), so the store enforces it | `bubbles.design` for 115 |
| OD-114-3 | Erase scope over snapshots; keep or drop an erased value digest. | Invalidate all snapshots holding the record; drop the digest | Owner |
| OD-114-4 | Wait for spec 111 delivery or land a check that fails by design. | **Plan decision (reversible):** do not land a failing check. Scopes 01 to 07 land first; scope 08 follows 111. If 111 lands first, add `Depends On: spec 111 SCOPE-01` to scope 01 and fold the classification rows into it. | `bubbles.plan` (decided here) |
| OD-114-5 | Head-lock serialisation or sequence plus commit-order fence. | Head lock; SCOPE-07 measures it | `bubbles.plan` after measurement |
| OD-114-6 | (a) general exactness keyword for non-money ratios; (b) last-writer-class protection for extracted-then-edited fields. | Accept both; raised by spec 117 data map | `bubbles.design` |
| F-114-AUTH-01 | `MutationTrustGuard` and `auth.NewRequestAuthenticator` have no non-test caller; BUG-070-001 is `blocked`. Browser-originated record writes cannot be accepted safely. | This packet adds no browser write path; spec 116 SCOPE-09 `[AUTH]` carries the dependency | spec 116, owner of BUG-070-001 |
| F-114-FLAG-01 | No feature flag declared. | `flagsIntroduced: []` | `bubbles.train` |
| F-114-ANNOT-01 | Do annotations (spec 027) later move into records? | Not decided | Owner, later |

## Planning Reconciliations Touching This Packet

Logged in full in [report.md](report.md). `spec.md` was **not** edited (it is owned by `bubbles.analyst`); each item below changes the plan only and is routed for a spec text amendment where noted.

- **PR-06 (spec 111 design status).** `spec.md` section 11 says spec 111 is still at design decisions D1 to D8. `specs/111-corpus-portability-sensitivity/design.md` decides them (1029 lines). What still blocks is delivery: spec 111 `scopes.md` lists `F-111-MANIFEST-01` as BLOCKING and nothing is built. Scope 08 is `Blocked` on delivery (`[111]`), not on a design decision. Spec 111 was not edited.
- **PR-02 (ordering).** Scope numbers are priority; gating is by `Depends On`.
- **PR-11 (live test category).** This packet exposes no HTTP surface, so no `e2e-api` row can exist here (`design.md` Testing). The live-stack category used is `integration` against the disposable test stack; end-to-end proof of record writes arrives through specs 116 and 117.
- **PR-13 (migration number).** `068` is the next free number at planning time; 115 and 116 migrations follow it in delivery order and take their numbers at delivery.

<!-- plan counts: test-plan rows 24, DoD items 43 -->
