# Design: 114 Typed Record Store

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-15 by `bubbles.design`, against the working tree at commit `d200fde5`
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §2, §3 Phase 1, §9 shared contracts

**No source file was changed and no test was run by this pass.** Every code reference is a read of the working tree, cited `path:line`. Nothing here is execution evidence. Nothing is certified, no DoD item is checked, and no status moved. Decisions marked **PROPOSED** need an owner or a later agent to confirm. There is no earlier design.md for this packet, so nothing is superseded.

---

## Design Brief

### Current State

Authored state lives in feature tables. Card rewards uses ten tables in `internal/db/migrations/057_card_rewards.sql` (CREATE TABLE at lines 16, 37, 58, 73, 97, 115, 133, 154, 176, 188). `Offer.Activated` is edited in place by `Service.UpdateOffer` (`internal/cardrewards/service.go:250`) and the web toggle (`internal/web/cardrewards.go:487`), with only `updated_at` as history. No migration in the repository is bitemporal: a search of `internal/db/migrations/*.sql` for `valid_from`, `tstzrange`, `EXCLUDE USING` and `btree_gist` finds nothing (checked 2026-12-15). Append-only tables exist, enforced by trigger (`067_synthesis_causal_event_truth.sql:450-466`) and by convention (`062_model_usage_ledger.sql:9`). The latest migration is `067_...sql`; `049` is unused. Migrations run in filename order under advisory lock 42 (`internal/db/migrate.go:17-47`), so the next file is `068_`.

### Target State

One generic, history-keeping record store in PostgreSQL behind the Go core: namespaces, collections, content-addressed schema versions, append-only record versions with valid time and transaction time, sealed snapshots with a stable identity and digest, person-authored field protection, and a value-free erasure tombstone. Card rewards is the first consumer (spec 117). The store is a Go package, called in process. It adds no HTTP write surface and no MCP write surface.

### Patterns to Follow

- pgx store pattern with explicit SQL: `internal/cardrewards/store.go`, `internal/db/postgres.go`.
- Immutability by trigger: `067_synthesis_causal_event_truth.sql:450-466` (`reject_synthesis_run_event_mutation`).
- JSON Schema validation with the dependency already in `go.mod:19` (`github.com/santhosh-tekuri/jsonschema/v6`), used as `compiledExtractionSchema` in `internal/cardrewards/extract.go:76-78,181`.
- Fail-loud config through `config/smackerel.yaml` then `scripts/commands/config.sh` (`required_value`, `config.sh:1128`) then a Go loader that refuses absence (`internal/config/cardrewards.go`).
- Manifest as an exhaustive partition of tables with a start-up completeness check: spec 111 `design.md` D1 (`specs/111-corpus-portability-sensitivity/design.md:111-125`).
- Optimistic concurrency by version number: annotation `If-Match` precondition (`055_annotation_actor_and_version.sql:3-6`).

### Patterns to Avoid

- One table per feature (the 057 shape). It is what this spec exists to stop.
- `float64` for amounts. `cardrewards.Offer.Rate` is `float64` (`internal/cardrewards/types.go:80`) and `CardRecommendation.Rate` too (`:212`). The store must not inherit that. Cents fields are `int` and migrate exactly.
- Editing a flag in place with no actor (`UpdateOffer`).
- A hand-written include list for export (spec 111 D1 rejects it).
- RFC3339 second-precision text as a cursor (spec 111 design `internal/api/capture.go:388` finding). Snapshot and version cursors here are integers.

### Resolved Decisions

D-114-1 to D-114-9 below. Summary: PostgreSQL only; a global write-order sequence allocated under a row lock; snapshots as sealed transaction-sequence cursors with a digest; a closed bitemporal read rule; JSON Schema plus three extension keywords; erasure as a separate audited path; records classed `corpus` with `deleteRule: independent` in the spec 111 manifest.

### Open Questions

See [Open Decisions](#open-decisions-requiring-owner-or-peer-input). Four are real: the valid-time semantics rule (D-114-4), whether `person-authored` is declared per schema or per app manifest (D-114-6), the erase scope over snapshots (D-114-8), and the sequencing against spec 111.

---

## Verified Starting Facts

| Claim | Evidence |
|---|---|
| Highest migration is 067; 049 unused; runner sorts by filename and records each in `schema_migrations` | `ls internal/db/migrations`; `internal/db/migrate.go:46-95` |
| No bitemporal precedent | grep of migrations, 2026-12-15 |
| Immutability-by-trigger precedent | `067_synthesis_causal_event_truth.sql:450-466` |
| `jsonschema/v6` already a dependency | `go.mod:19` |
| Postgres image is `pgvector/pgvector:pg16` | `docker-compose.yml:6` |
| Spec 111 design is decided (D1 to D8), 1029 lines; spec 114 section 11 and 111 `state.json` still call it undecided | `specs/111-corpus-portability-sensitivity/design.md:111,284,316`; spec 114 `spec.md` section 11 |
| Spec 111 sensitivity ladder is `low < medium < high`, unset is SQL NULL | `specs/111-corpus-portability-sensitivity/design.md:318-322` |
| Card-rewards `Rate` is `float64`, cents are `int` | `internal/cardrewards/types.go:80,212`; `057_card_rewards.sql` columns `limit_cents INT`, `rate NUMERIC` |

---

## Architecture

```text
 callers (Go, in process)                    internal/records  (new package)
 owner UI path (116)   ──┐                   ┌────────────────────────────────────────┐
 app runtime (115)     ──┼──► RecordService ─┤ Validate (JSON Schema + x-money, x-authorship)
 approval executor(116)──┘      │            │ Authorize (namespace, writer class, field authorship)
 migration job (117)            │            │ Append (one tx: head lock → tx_seq → insert version)
                                │            │ Snapshot (seal cursor + digest) · Read · Erase
                                ▼            └───────────────┬────────────────────────┘
                         PostgreSQL (pgx)  record_* tables ◄──┘     spec 111 manifest registers them
```

Only the Go core writes (constitution Principle 2, `.specify/memory/constitution.md` Amendment). There is no route that writes records in this spec (R-114-18). Browser-driven writes arrive through spec 116 handlers, which call `RecordService` after session auth and the mutation trust guard (F-114-AUTH-01).

Package: `internal/records` (no existing package of that name; `ls internal` checked). Vocabulary avoids `agent`, `scenario`, `tool`, which `internal/agent` owns (F-115-NAME-01).

## Capability Foundation

Triggers apply (new reusable capability; later consumers per Direction §4). This section is the foundation contract.

**Contracts (foundation-owned):** `RecordService` interface (`RegisterSchema`, `Put`, `Tombstone`, `Get`, `List`, `AsOf`, `SealSnapshot`, `ReadSnapshot`, `Erase`), `Writer` identity (`person`, `agent`, `app_run`, `approved_proposal`, `migration`), `SnapshotHandle` (identity, digest, schema identities, provenance), and the refusal vocabulary below.

**Foundation-owned policies:** P-SEPARATE through P-ERASE from spec 114 §4.3, enforced inside `RecordService`, not by callers.

**Extension points:** schema keywords (`x-money`, `x-authorship`, `x-sensitivity`), writer classes, and per-namespace collections. A new app adds collections and schemas. It adds no tables and no migration.

## Concrete Implementations

| Consumer | Layered on the foundation | Where specified |
|---|---|---|
| card-rewards namespace `app.card-rewards` | Ten collections mapped from 057 | spec 117 design, [Card-Rewards Data Map](../117-card-rewards-cutover/design.md) |
| App runtime derived writes | `app_run` writer class, derived fields only | spec 115 |
| Approval executor | `approved_proposal` writer class, person-authored fields | spec 116 |

### Variation Axes

1. **Writer class** (person, app run, approved proposal, migration): changes which fields are writable (P-PROTECT).
2. **Schema shape** per collection: changes validation, money handling and sensitivity.
3. **Namespace** (app or platform): changes the write boundary (R-114-01).
4. **Read mode** (latest, as-of, snapshot): changes which version a reader sees.

---

## Data Model (PostgreSQL, migration `068_typed_record_store.sql`)

All tables are new. DDL below is the design target. Final column names are fixed by the scope that writes the migration; the shapes and constraints are decisions.

```sql
-- 068_typed_record_store.sql  (design target, not applied)
CREATE TABLE record_namespaces (
  namespace_id  TEXT PRIMARY KEY CHECK (namespace_id ~ '^[a-z][a-z0-9.-]{1,62}$'),
  kind          TEXT NOT NULL CHECK (kind IN ('app','platform')),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE record_schema_versions (
  schema_digest TEXT PRIMARY KEY CHECK (schema_digest ~ '^sha256:[0-9a-f]{64}$'),
  schema_text   TEXT NOT NULL,            -- canonical JSON bytes; digest is over exactly these bytes
  registered_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE record_collections (
  namespace_id  TEXT NOT NULL REFERENCES record_namespaces,
  collection    TEXT NOT NULL CHECK (collection ~ '^[a-z][a-z0-9_]{0,62}$'),
  current_schema_digest TEXT NOT NULL REFERENCES record_schema_versions,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (namespace_id, collection)
);

CREATE TABLE record_collection_schemas (      -- every version a collection ever used, in order
  namespace_id TEXT NOT NULL, collection TEXT NOT NULL,
  schema_digest TEXT NOT NULL REFERENCES record_schema_versions,
  seq BIGINT NOT NULL, adopted_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (namespace_id, collection, seq),
  FOREIGN KEY (namespace_id, collection) REFERENCES record_collections
);

CREATE TABLE record_tx_head (singleton BOOLEAN PRIMARY KEY DEFAULT true CHECK (singleton), seq BIGINT NOT NULL);

CREATE TABLE record_versions (
  namespace_id   TEXT NOT NULL, collection TEXT NOT NULL,
  record_id      TEXT NOT NULL,                 -- stable id inside the collection (UUID text for migrated rows)
  version_no     BIGINT NOT NULL CHECK (version_no >= 1),
  tx_seq         BIGINT NOT NULL UNIQUE,        -- global write order, allocated under the head lock
  tx_time        TIMESTAMPTZ NOT NULL,          -- from the injected clock, microsecond precision
  valid_from     TIMESTAMPTZ NOT NULL,
  valid_to       TIMESTAMPTZ,
  corrects_version_no BIGINT,                   -- this version replaces that earlier belief (D-114-4)
  op             TEXT NOT NULL CHECK (op IN ('put','tombstone','erased')),
  schema_digest  TEXT NOT NULL REFERENCES record_schema_versions,
  body           JSONB,                         -- NULL when op <> 'put'
  content_digest TEXT NOT NULL,                 -- sha256 over canonical body bytes; recorded even after erase? see D-114-8
  writer_class   TEXT NOT NULL CHECK (writer_class IN ('person','agent','app_run','approved_proposal','migration')),
  writer_id      TEXT NOT NULL,
  app_version_digest TEXT, run_id TEXT, proposal_id TEXT, grant_ref TEXT,
  source_artifact_ids TEXT[] NOT NULL DEFAULT '{}',
  field_authorship JSONB NOT NULL DEFAULT '{}'::jsonb,   -- field -> 'person-authored'|'derived', last writer class per field
  sensitivity_tier TEXT CHECK (sensitivity_tier IN ('low','medium','high')),  -- NULL reads as most restrictive (R-114-16)
  PRIMARY KEY (namespace_id, collection, record_id, version_no),
  FOREIGN KEY (namespace_id, collection) REFERENCES record_collections,
  CHECK (valid_to IS NULL OR valid_to > valid_from),
  CHECK ((op = 'put') = (body IS NOT NULL) OR op = 'erased')
);
CREATE INDEX record_versions_latest ON record_versions (namespace_id, collection, record_id, tx_seq DESC);
CREATE INDEX record_versions_tx ON record_versions (tx_seq);

CREATE TABLE record_snapshots (
  snapshot_id   TEXT PRIMARY KEY,               -- 'snap_' + ULID
  namespace_id  TEXT NOT NULL REFERENCES record_namespaces,
  collections   TEXT[] NOT NULL,                -- sorted
  tx_cursor     BIGINT NOT NULL,                -- highest tx_seq included
  schema_identities JSONB NOT NULL,             -- collection -> [schema_digest...] in the snapshot
  snapshot_digest TEXT NOT NULL,                -- sha256 over canonical snapshot bytes at seal time
  sealed_at     TIMESTAMPTZ NOT NULL,
  erased_at     TIMESTAMPTZ                     -- set by erasure; reads then refuse (D-114-8)
);

CREATE TABLE record_erasures (                  -- value-free tombstone (P-ERASE)
  erasure_id TEXT PRIMARY KEY, namespace_id TEXT NOT NULL, collection TEXT NOT NULL, record_id TEXT NOT NULL,
  erased_at TIMESTAMPTZ NOT NULL, actor_class TEXT NOT NULL, actor_id TEXT NOT NULL,
  versions_erased INT NOT NULL, snapshots_invalidated TEXT[] NOT NULL DEFAULT '{}'
);
```

Constraints that carry policy:

- `record_versions` is immutable except through the erase path. A trigger modelled on `067_...sql:450-466` raises `55000` on `UPDATE` or `DELETE` unless the transaction set `smackerel.record_erase = 'on'` with `SET LOCAL`. Only `RecordService.Erase` sets it. This is defense in depth, not a security boundary: the same database role runs both paths. The boundary is the Go package.
- `record_versions` has no `updated_at`. A correction is a new version.
- `record_namespaces.kind='platform'` namespaces are reserved and created by the core, never by an app.

Migration strategy. Up: one forward file, `CREATE TABLE IF NOT EXISTS` style like 057, so a re-run is a no-op. Down: the repository has no down-migration convention (the runner only goes forward, `migrate.go:46-95`), so rollback is a new forward migration plus a backup restore (spec 048, `scripts/commands/backup.sh`). This is stated, not hidden.

## Write Path

`RecordService.Put(ctx, Write)` runs one transaction:

1. Resolve namespace and collection. Refuse a namespace the caller does not own (`namespace_denied`, SCN-114-007). Ownership: an `app_run` writer carries an app id that must equal the namespace's app. A `person` or `approved_proposal` writer is allowed on any app namespace it names. The `agent` class may only `RegisterSchema` on a branch and may not `Put` live (spec 114 §5).
2. Validate the body against the collection's current schema with `jsonschema/v6`. Refusal names the field (`invalid_field`, SCN-114-002) and nothing is stored.
3. Enforce money. A property with `x-money: "minor_units"` must be a JSON integer; `x-money: "decimal"` must be a string matching `^-?[0-9]+(\.[0-9]+)?$`. A JSON number with a fraction or exponent for a money property is refused (`money_not_exact`, SCN-114-003). The decoder reads numbers with `json.Decoder.UseNumber` so a float is never produced and then compared.
4. Enforce authorship. `x-authorship` per property is `person-authored` or `derived`. A writer class of `app_run` or `agent` that changes a `person-authored` field is refused (`field_protected`, P-PROTECT, SCN-114-006). The new version copies unchanged `person-authored` values forward from the latest version, so a regenerated app that omits them cannot erase them.
5. Optimistic concurrency. The caller passes `expected_version_no`. `UPDATE record_tx_head SET seq = seq + 1 RETURNING seq` takes a row lock held to commit; then the service reads the latest `version_no` and compares. Mismatch returns `conflict` naming the current version (R-114-07, SCN-114-013).
6. Insert the version with `tx_seq` from step 5, `tx_time` from the injected clock, `content_digest`, writer identity and provenance. If the schema's collection requires `source_artifact_ids` for derived writers, an empty list is refused (P-PROVENANCE).

Why a head row lock (D-114-2). A plain `SEQUENCE` hands out numbers in allocation order, not commit order. A snapshot taken at cursor N could then miss a version with a lower number that commits later, and the same snapshot would read differently twice. Taking the head row lock makes `tx_seq` order equal commit order. The cost is that all record writes serialise. For one owner and at most thousands of records that is acceptable. This is a PROPOSED trade-off and is measured in the stress scope, not assumed.

Clock. Time comes from an injected `Clock` interface so tests and the app runtime replay (spec 115 P-REPLAY) control it. The default wiring uses the host clock. There is no config default for it.

## Bitemporal Read Rule (D-114-4, PROPOSED)

Spec 114 requires valid time and transaction time and scenario SCN-114-008. It does not fix the rule that combines them. This design fixes it.

For a record, a read `AsOf(txCursor, validAt)` is:

1. `S` = versions of the record with `tx_seq <= txCursor`.
2. Remove from `S` every version whose `version_no` is named by `corrects_version_no` of another version in `S`.
3. Among what remains, keep versions with `valid_from <= validAt` and (`valid_to IS NULL` or `valid_to > validAt`).
4. Return the one with the greatest `valid_from`; ties go to the greatest `version_no`. If its `op` is `tombstone`, the record is absent at that point.

Check against SCN-114-008. Day 5: v1 (`valid_from` day 1). Day 9: v2 (`valid_from` day 3, `corrects_version_no = 1`). As known day 6: `S = {v1}`, result valid-from day 1. As known day 10: `S = {v1, v2}`, v1 removed by step 2, result valid-from day 3. This matches the scenario.

Ordinary updates (activate an offer today) have no `corrects_version_no`. They start a new segment from `valid_from = tx_time` unless the caller gives one. "Latest" is `AsOf(current head, now)`.

Alternative rejected: a version row per closed interval `[valid_from, valid_to)` with an exclusion constraint. It needs `btree_gist` and `tstzrange`, which no migration uses today, and it makes a correction rewrite neighbouring rows, which the append-only rule forbids.

## Snapshots (D-114-3)

A snapshot is a sealed transaction-sequence cursor, not a copy.

- `SealSnapshot(namespace, collections)` reads the head `seq` under a share lock on the head row, computes the canonical snapshot bytes (below), stores `tx_cursor`, the schema identities and `snapshot_digest`, and returns a `SnapshotHandle`.
- `ReadSnapshot(id)` reads each record's `AsOf(tx_cursor, now-at-seal)` view, recomputes the digest and compares it with the stored one. A mismatch returns `snapshot_corrupt`. An `erased_at` value returns `snapshot_erased`. An unknown id returns `snapshot_unknown`. No other snapshot is ever substituted (SCN-114-005).
- Because versions are append-only and `tx_seq` order is commit order (D-114-2), two reads of the same cursor return the same bytes until erasure (R-114-11, SCN-114-004).

Canonical bytes: records ordered by `(collection, record_id)`; each rendered as sorted-key JSON with integers for money and microsecond integers for times, one line per record, then joined with `\n`. This follows the rule spec 111 D2 uses for hashes (`design.md:74`). Where the two disagree on a detail, spec 111's rule wins, so the snapshot digest and the export hash use one canonical form. That alignment is checked when spec 111 delivers its canonicaliser.

The `SnapshotHandle` carries `snapshot_id`, `snapshot_digest`, `schema_identities`, `provenance` (writer classes and app version digests present), and `sealed_at`. Spec 116 adds expiry when it issues the Ozhiva resource handle (shared contract "Snapshot binding"). This spec supplies everything except the expiry (R-114-12).

Alternative rejected: materialise each snapshot as a copy of rows. It gives no stronger guarantee, costs space per snapshot, and makes erasure touch copies. Rejected for the single-owner scale.

## Schemas (D-114-5)

- A schema is JSON Schema (draft supported by `jsonschema/v6`). Its canonical bytes are sorted-key compact JSON. `schema_digest = "sha256:" + hex(SHA-256(canonical bytes))`. Registering identical bytes returns the existing digest (R-114-03).
- Three extension keywords, all declared in a meta-schema the service validates schemas against: `x-money` (`"minor_units"` or `"decimal"`), `x-authorship` (`"person-authored"` or `"derived"`, default for an unmarked property is `derived`), `x-sensitivity` (`low`, `medium`, `high`).
- Compatibility check on a new version: a property that was required and is removed, a changed `type`, a changed `x-money`, or a changed `x-authorship` from `person-authored` to `derived` is incompatible. Incompatible changes need an explicit migration function (a Go callback run by an owner-approved step, UC-114-001 alternate flow). Adding an optional property is compatible (SCN-114-009).
- Old versions stay in `record_schema_versions` forever; a record version always names the schema it was validated against (R-114-02).

## Erasure (D-114-8, `F-114-ERASE-01`)

Erasure is a separate audited operation, not a version. `RecordService.Erase(record)`:

1. In one transaction, `SET LOCAL smackerel.record_erase = 'on'`.
2. For every version of the record: set `body = NULL`, `op = 'erased'`, clear `source_artifact_ids` and `field_authorship`, and replace `content_digest` with the fixed string `erased`. Keeping the old digest would let anyone who guessed a value confirm it. (PROPOSED: the owner may prefer to keep it for audit. The default here favours unconditional exit, Principle 11.)
3. Mark every snapshot that included the record: `erased_at = now`. Do not rewrite snapshot digests.
4. Insert one `record_erasures` row naming time, actor, record id, counts and invalidated snapshot ids, and no value (SCN-114-012).
5. Delete nothing else. The version rows remain so counts and ordering stay valid.

Not decided here, because it is the owner's: whether erasing a record should also invalidate snapshots that merely saw an earlier value of a field. This design invalidates any snapshot containing the record, which is the safe reading. Whole-corpus delete through spec 111 uses the same path per namespace.

## Portability (spec 111 manifest, D-114-9)

Spec 111 D1 makes the manifest an exhaustive partition of tables; an unclassified table fails start-up (`specs/111-.../design.md:111-125`). So this spec's tables are classed:

| Table | Class | Reason |
|---|---|---|
| `record_namespaces`, `record_collections`, `record_collection_schemas`, `record_schema_versions` | `corpus` | Structure the owner's records depend on; schema identity must survive import. |
| `record_versions` | `corpus`, `deleteRule: independent` | Authored data; independent of any artifact (spec 111 D4). |
| `record_snapshots`, `record_erasures` | `corpus` | Snapshot identity must compare equal after import (SCN-114-011). |
| `record_tx_head` | `operational` | Instance-local counter; import re-bases it above the highest imported `tx_seq`. |

R-114-13 ("registration derived from the store, not hand-listed") is met by spec 111's exhaustive check, not by a second registry here. Import preserves `tx_seq` order by remapping all sequences by one monotone offset so snapshot cursors stay valid (PROPOSED; to be proven in the round-trip test).

Sequencing. Spec 111 is `in_progress` with its design pass written. Spec 111 `state.json` and spec 114 section 11 still describe that design as undecided. They are stale against `design.md`. If 111's delivery is not ready when 114 delivers, the 114 migration lands with its manifest rows in a table the manifest checker reads, and the first scope owns a failing-by-design check until 111 merges. Whether to wait is a planning question.

## Sensitivity (R-114-16)

`sensitivity_tier` follows spec 111's ladder `low < medium < high`, NULL meaning unset (`specs/111-.../design.md:318-322`). A reader that applies a policy ceiling treats NULL as `high`. Schemas may set a per-property `x-sensitivity`; the version's tier is the maximum of its properties' tiers. Spec 111 owns the enforcement point; this spec only stores and exposes the value.

## Configuration (SST, no hidden defaults)

New keys under a `records:` section of `config/smackerel.yaml`, projected by `scripts/commands/config.sh` and read by a Go loader that fails loud (pattern: `internal/config/cardrewards.go`, `config.sh:1128`). No default in Go source, no `${VAR:-x}` in compose (Gate G028; `config/smackerel.yaml:43-44`).

| Key | Purpose | Value |
|---|---|---|
| `records.max_body_bytes` | Reject oversize versions (spec 114 §9) | Set by the first scope from measurement; not claimed here |
| `records.max_collections_per_namespace` | Spec 114 §9 | Same |
| `records.snapshot_read_timeout_ms` | Bound a snapshot read | Same |
| `records.erase_enabled` | Whether `Erase` is callable from a given surface | `true`; present so the loader has no implicit value |

I do not invent the numbers. A scope sets them from the stress test.

## Observability

Prometheus metrics (existing `internal/metrics` pattern) with bounded labels only: `records_writes_total{outcome}` where outcome is one of `stored|invalid_field|money_not_exact|field_protected|conflict|namespace_denied`; `records_snapshot_reads_total{outcome}` with `ok|unknown|erased|corrupt`; `records_erasures_total`; `records_write_head_wait_seconds` histogram. No record ids, field names or namespaces as label values. Logs carry ids, never bodies.

## Failure Modes

| Failure | Behaviour |
|---|---|
| Head lock contention | Writers wait; bounded by `statement_timeout`; the caller sees a retryable refusal. |
| Crash mid-write | One transaction: nothing stored, no `tx_seq` consumed (the head update rolls back). |
| Snapshot digest mismatch on read | `snapshot_corrupt`; never serve the bytes. |
| Schema registered but collection not switched | No effect on writes until `current_schema_digest` is moved in the same transaction. |
| Erase interrupted | One transaction; rolls back whole. |

## Security And Authorization

No HTTP endpoint is added, so no endpoint matrix. The service-level matrix:

| Operation | person | agent | app_run | approved_proposal | migration |
|---|---|---|---|---|---|
| `RegisterSchema` live | yes (owner) | branch only | no | no | yes |
| `Put` person-authored field | yes | no | no | yes | yes |
| `Put` derived field | yes | no | own namespace | no | yes |
| `Tombstone` | yes | no | own namespace, derived-only records | yes | no |
| `Erase` | yes (owner) | no | no | no | no |
| `ReadSnapshot` | yes | via MCP read only (spec 109) | own namespace | yes | yes |

Browser-originated writes need session authentication and the mutation trust guard. Today `webAuthMiddleware` (`internal/api/router.go:915-956`) admits only the shared token (`:937`), `NewRequestAuthenticator` (`internal/auth/request_authenticator.go:118`) and `NewMutationTrustGuard` (`internal/api/mutation_trust_guard.go:130`) have no non-test caller, and BUG-070-001 is `blocked`. The store does not depend on them. No browser write path may be added to this spec until they are mounted (F-114-AUTH-01, R-114-19).

## Testing And Validation Strategy

Test types follow `state.json` `policySnapshot.testCategories`: unit, integration, e2e-api, stress, all through `./smackerel.sh test ...`. Integration tests run against the disposable test stack, never the owner's data.

| Scenario | Test type | Location (proposed) | Assertion |
|---|---|---|---|
| SCN-114-001 | integration | `tests/integration/records_write_test.go` | Version stored; writer, valid time, tx time present |
| SCN-114-002 | unit + integration | `internal/records/validate_test.go` | Refusal names the field; row count and history unchanged |
| SCN-114-003 | unit | `internal/records/money_test.go` | `1.5`, `1e2`, `15.0` refused for `x-money: minor_units`; `"15.50"` accepted for `decimal` |
| SCN-114-004 | integration | `tests/integration/records_snapshot_test.go` | Read, write, read again: bytes and identity equal |
| SCN-114-005 | integration | same | unknown, erased, corrupt each fail with named reason; no substitute |
| SCN-114-006 | integration | `records_authorship_test.go` | `activated` stays true after `app_run` recompute; derived fields are new versions with app version digest |
| SCN-114-007 | unit | `internal/records/namespace_test.go` | App A write into B refused |
| SCN-114-008 | integration | `records_bitemporal_test.go` | Day-5/day-9 case returns day 1 then day 3 |
| SCN-114-009 | integration | `records_schema_test.go` | V1 records read after V2 registered; new writes use V2 |
| SCN-114-010 | integration | manifest completeness test (spec 111 harness) | Unregistered table is named and the check fails |
| SCN-114-011 | integration | `records_roundtrip_test.go` | Export, import to empty instance: versions, provenance, snapshot ids equal |
| SCN-114-012 | integration | `records_erase_test.go` | No value readable in versions, history or snapshots; tombstone has no values |
| SCN-114-013 | integration | `records_concurrency_test.go` | Two writers on version N: one succeeds, one `conflict` naming N |
| Write-head throughput and snapshot read time | stress | `tests/stress/records_test.go` | Measured and recorded; sets the SST limits |
| Live-stack user flow | e2e-api | via spec 116/117 | Not owned here; no HTTP surface in this spec |

Adversarial regression cases required: a snapshot read racing a writer (the case D-114-2 exists for); an `UPDATE` on `record_versions` outside the erase path must raise `55000`.

No assertion above is evidence. None has run.

## Complexity Tracking

| Deviation from the simplest approach | Simpler alternative considered | Why rejected |
|---|---|---|
| Head-row lock serialises all writes (D-114-2) | `SEQUENCE` for `tx_seq` | Allocation order is not commit order; a sealed snapshot could change on re-read, which is the spec's failure condition. |
| `corrects_version_no` plus a four-step read rule (D-114-4) | Last-write-wins with `updated_at` | SCN-114-008 needs "as known on day 6" to differ from "day 10". |
| Cursor snapshots plus digest (D-114-3) | No digest | R-114-12 needs a digest a host can bind; recompute-on-read detects corruption. |
| Immutability trigger with an erase switch | Application-only append discipline | One immutable-by-trigger precedent exists (`067:450`) and an `UPDATE` bug would silently rewrite history. |

None of these adds a second datastore or a new dependency.

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Event-sourcing log plus projections | More moving parts; every reader needs a projection; no requirement needs it. |
| Temporal tables via a Postgres extension | Adds an extension to a pinned image (`pgvector/pgvector:pg16`, `docker-compose.yml:6`) with no gain at this scale. |
| One JSONB table without schema versions | Fails R-114-02 and R-114-04. |
| A document database or SQLite for records | Violates one-datastore rule (spec 114 §9, constitution Principle 2). |

## Open Decisions Requiring Owner Or Peer Input

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-114-1 | Bitemporal rule (D-114-4) is a design invention beyond the spec text. Accept? | The four-step rule above | `bubbles.analyst` / owner |
| OD-114-2 | Is `person-authored` declared in the schema (`x-authorship`) or in the app manifest (spec 115)? | In the schema, so the store enforces it with no runtime help | `bubbles.design` for 115 |
| OD-114-3 | Erase scope over snapshots (see Erasure) and whether to keep an erased value's digest | Invalidate all snapshots holding the record; drop the digest | Owner |
| OD-114-4 | Wait for spec 111 delivery, or land with a manifest check that fails until 111 merges | Land first, check fails by design | `bubbles.plan` |
| OD-114-5 | Head-lock serialisation acceptable, or use a sequence plus a commit-order fence | Head lock; revisit if the stress scope shows contention | `bubbles.plan` after measurement |
| OD-114-6 | From spec 117 data map: (a) rename `x-money` to a general exactness keyword so non-money rates and confidences are exact decimals (spec P-EXACT says money, dates and ratios); (b) protect a field that was extracted then hand-edited by last-writer class, not only by the schema marker | Accept both; update D-114-5 and D-114-6 | `bubbles.design` / `bubbles.analyst` |
| F-114-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |
| F-114-ANNOT-01 | Annotations into records later | Not decided here | Owner |

## Conflicts Found In spec.md

1. Section 11 and `state.json` of spec 111 say its design is undecided; `specs/111-corpus-portability-sensitivity/design.md` is 1029 lines and decides D1 to D8. Spec 114 section 11 are stale on that point. Not edited (owner of spec.md is `bubbles.analyst`).
2. R-114-16 says "unset SHALL read as the most restrictive". Spec 111 D5 stores unset as NULL and says unset is not a vocabulary member. Compatible, but the reader rule belongs to spec 111's enforcement point; this design stores NULL and documents the rule.
3. Spec section 4.2 lists `RecordVersion: proposed -> stored -> superseded` and a `deleted` state. The design models deletion as an `op = 'tombstone'` version and does not store `superseded` (it is derived by reading a later version).

## Scope Order (input to `bubbles.plan`)

1. Schema registry and migration `068`, unit tests for schema canonicalisation and compatibility. 2. Write path, money, authorship, concurrency. 3. Bitemporal reads. 4. Snapshots. 5. Erasure. 6. Manifest registration and round trip (depends on spec 111). 7. Stress and SST limits. Scopes 1 to 5 need no owner input and no Ozhiva release.
