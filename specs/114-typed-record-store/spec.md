# Feature: 114 Typed Record Store

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L2 corpus), §3 Phase 1, §6 step 1.1, and the shared contracts section
**Date:** 2026-12-15

---

## 1. Problem Statement

Smackerel today stores two kinds of data. The **observed corpus** (artifacts, edges, digests) is ingested and immutable in spirit. Everything else a person or an agent authors lives in feature-specific tables: card rewards in ten tables (`internal/db/migrations/057_card_rewards.sql`), plus separate tables for lists, expenses, recipes, meal plans and annotations. There is no generic place for an app to keep authored, typed state.

Evidence:

| Claim | Source |
|---|---|
| Card-rewards state is a bespoke schema: `card_catalog`, `card_runs`, `user_cards`, `card_offers`, `card_selections`, `signup_bonuses`, `rotating_category_observations`, `rotating_categories`, `category_aliases`, `card_recommendations` | `internal/db/migrations/057_card_rewards.sql` (CREATE TABLE lines 16-188) |
| Card-rewards money is integer cents and a flag such as `Offer.Activated` is edited in place; no history of who changed it | `internal/cardrewards/types.go` (`Offer`), `internal/cardrewards/service.go` `UpdateOffer` |
| The direction needs authored records kept apart from app definitions so regenerating an app never overwrites a person's data | `docs/Direction.md` §2 binding rule 2 |
| Rollback must mean re-running older code on a data snapshot, which needs addressable snapshots | `docs/Direction.md` §2 binding rule 5 |
| The shared contract "Snapshot binding" needs a record read at one snapshot with a stable identity | `docs/Direction.md` shared contracts |
| Export, import and delete of the whole corpus is an open requirement; new record classes must join it from day one | `specs/111-corpus-portability-sensitivity/spec.md` (F-111-MANIFEST-01, SCN-111-A02) |

Without a generic typed store, every app would repeat the card-rewards pattern: new tables, new migrations, new export gaps, no history, no snapshots.

---

## 2. Outcome Contract

**Intent:** Any app or agent-authored process can keep authored, typed, history-preserving records in one generic store, read them at a named snapshot, and trace every value to who wrote it, when it was true, and when it was recorded. App definitions and records never overwrite each other.

**Success Signal:** The card-rewards data (wallet, offers, selections, bonuses, categories, recommendations) is held as records under one app namespace. A read at snapshot S returns the same bytes on every repeat, even after later writes. A value a person edited by hand survives a regenerated app version unchanged. An export of the corpus contains these records.

**Hard Constraints:**
- Records are separate from app definitions and from the observed corpus. This store never writes the observed corpus.
- Only the Go core writes records. Python and the browser never write directly.
- A write is checked against the collection's schema version before it is stored. Observed text never becomes a record value except through a schema-validated value.
- Money is exact: integer minor units or decimal strings, never binary floating point.
- Every record class is in the spec 111 export, import and delete manifest from its first version.
- Local-first: no record leaves the host except through an effect the authority plane approved.

**Failure Condition:** The feature fails if two reads at one snapshot differ, if a regenerated app overwrites a person-authored value, if a record class exists that export omits, or if "delete" leaves the old value readable in history. It also fails if card-rewards can only be ported by adding new bespoke tables.

---

## 3. Existing Specs Checked For Overlap

| Spec | Relation | Decision |
|---|---|---|
| 111 corpus portability and sensitivity (`in_progress`, planning) | Owns the export/import/delete manifest and artifact sensitivity | **Depend on it.** Records must register in its manifest. This spec adds a record class, not a second export path. Sensitivity for records follows 111's vocabulary. |
| 027 user annotations (done) | Annotations are person-authored data on artifacts | **No overlap now.** Annotations stay as they are. Folding them into records is a later decision (open finding). |
| 028 actionable lists, 034 expenses, 035 recipes, 036 meal plans | Bespoke authored data | **No change.** They retire when a replacing app reaches parity (Direction §5). Not ported here. |
| 083, 092, 097 card rewards (done) | Source of the first records | **Source only.** Their data moves in spec 117. This spec does not touch `internal/cardrewards`. |
| 109 MCP knowledge server (in delivery, read-only) | Reads the corpus | **Unchanged.** App-scoped MCP writes are a later follow-up spec (Direction §3 Phase 1) and are NOT part of this spec. |
| 108 corpus grant enforcement (blocked on OBSERVE window) | Grants for corpus reads | **Consume the vocabulary only.** Record read/write grants are defined with the authority plane, not here. |
| `_archive/112` capability registry | Superseded | Not used. |

---

## 4. Domain Capability Model

### 4.1 Primitives

| Primitive | Meaning |
|---|---|
| `Namespace` | The owner of a set of collections. One per app, plus reserved platform namespaces. Records never cross namespaces by write. |
| `Collection` | A named set of records with one current schema identity. |
| `SchemaVersion` | An immutable, content-addressed JSON Schema for a collection. Collections move forward by adding versions. |
| `Record` | One logical entity identified by a stable id inside a collection. |
| `RecordVersion` | One immutable state of a record. It carries valid time, transaction time, schema version, provenance and a content digest. |
| `Provenance` | Who wrote it (person, agent identity, or app version and run), from which source artifacts, and under which grant. |
| `Snapshot` | A named, immutable point in transaction time over a set of collections, with a stable snapshot identity. |
| `Authorship` | A per-field marker: `person-authored` or `derived`. Person-authored fields are protected from app regeneration. |

### 4.2 Lifecycle

`RecordVersion`: `proposed (validating) -> stored -> superseded`. A record is `current` if its latest version is not a tombstone, else `deleted`. Versions are never edited. A correction is a new version. A true erasure (Principle 11) is a separate, audited `erase` operation that removes values, not a version.
`SchemaVersion`: `registered -> in use -> retired`. A retired version still reads old records.
`Snapshot`: `open (transaction-time cursor) -> sealed`. A sealed snapshot is immutable.

### 4.3 Policies every implementation must obey

1. **P-SEPARATE** Records never overwrite app definitions, and app promotion never rewrites records.
2. **P-VALIDATE** No write is stored unless it validates against the collection's current schema version.
3. **P-PROTECT** A `person-authored` field is changed only by a person-attributed write or an approved proposal. App regeneration, extractors and agents cannot change it directly.
4. **P-HISTORY** Both valid time and transaction time are kept. "What did we believe on date X about date Y" is answerable.
5. **P-SNAPSHOT** A read names a snapshot or "latest". A named snapshot returns the same bytes forever, until erasure.
6. **P-PROVENANCE** Every record version names its writer and, for derived values, its source artifact ids.
7. **P-EXACT** Money, dates and ratios use exact representations. A float field is refused for money.
8. **P-MANIFEST** Every collection is part of the spec 111 manifest. A collection missing from it is reported, not silently skipped.
9. **P-ERASE** Erasure removes values from every version and from snapshots that held them, and leaves a tombstone that says what was erased, when and by whom, but not the values.

### Single-Capability Justification

Not applicable. Triggers apply: this is a new capability with no existing foundation, and at least two later consumers share one contract (card-rewards now; retirement-tax-plan, diet-health, returns, market-models later per Direction §4). The model above is the provider-neutral foundation; card-rewards is the first consumer only.

---

## 5. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Owner | The single human owner of the instance | See and edit their data; export or erase it | Read all; write person-authored fields; erase |
| Authoring agent (Claude, Hermes) | Writes app definitions and may propose record changes | Define collections and schemas on a branch; propose record changes | Register schema versions on a branch; no direct live writes |
| App runtime (spec 115) | Runs a frozen app version | Read at a snapshot; write derived records | Write only inside its own namespace and only `derived` fields |
| Approval queue (spec 116) | Executes owner-approved proposals | Apply an approved change to person-authored fields | Write via an approved proposal only |
| Operator / auditor | Same person acting on the platform | Inspect history and provenance | Read history |

---

## 6. Use Cases

### UC-114-001 Register a collection and schema version
- **Actor:** Authoring agent or owner. **Pre:** a namespace exists. **Flow:** 1. Submit a schema. 2. The store content-addresses it and checks compatibility with the prior version. 3. The collection starts using it. **Alt:** an incompatible change requires an explicit migration step. **Post:** old records still read under their stored version.

### UC-114-002 Write a record
- **Actor:** Owner, app runtime, or approved proposal. **Flow:** validate against the schema, check authorship rules, store a new version with provenance. **Alt:** validation failure returns a refusal naming the field; nothing is stored.

### UC-114-003 Read at a snapshot
- **Actor:** App runtime, shell. **Flow:** request a snapshot, receive its identity and the records; repeat later and get identical bytes.

### UC-114-004 Ask "what did we know then"
- **Actor:** Owner. **Flow:** query a record at a valid time and a transaction time; receive the version that was current.

### UC-114-005 Regenerate an app without losing edits
- **Actor:** Authoring agent. **Flow:** promote a new app version; the store keeps all person-authored fields; derived fields may be recomputed as new versions.

### UC-114-006 Export, import and erase
- **Actor:** Owner. **Flow:** the corpus export includes record classes; import restores them with history; erase removes values and keeps a tombstone.

---

## 7. Business Scenarios

#### SCN-114-001 A valid write is stored with provenance
```gherkin
Given a collection "offers" with schema version V1
When the owner writes an offer that satisfies V1
Then a new record version is stored
  And it names the owner as writer, a valid-time range and a transaction time
```

#### SCN-114-002 An invalid write is refused and stores nothing
```gherkin
Given a collection with schema version V1 requiring "rate" as a non-negative decimal
When a write carries "rate" as "abc"
Then the write is refused with the field name
  And the record count and history are unchanged
```

#### SCN-114-003 Money never becomes a float
```gherkin
Given a field declared as money
When a write supplies a binary floating-point number
Then the write is refused
```

#### SCN-114-004 A snapshot read is repeatable
```gherkin
Given a sealed snapshot S over a collection
When later writes change the collection
  And the snapshot is read again
Then the bytes returned equal the first read
  And the snapshot identity is unchanged
```

#### SCN-114-005 An unknown or erased snapshot is refused honestly
```gherkin
Given a snapshot id that does not exist, or whose values were erased
When it is read
Then the read fails with a named reason
  And no other snapshot is substituted
```

#### SCN-114-006 Regeneration keeps person-authored fields
```gherkin
Given a record whose field "activated" the owner set to true
When a new app version recomputes derived fields for that record
Then "activated" is still true
  And the derived fields are new versions with the app version as provenance
```

#### SCN-114-007 An app cannot write another namespace
```gherkin
Given apps A and B with separate namespaces
When app A attempts to write a record in B's namespace
Then the write is refused
```

#### SCN-114-008 Bitemporal correction
```gherkin
Given a record that was recorded on day 5 as valid from day 1
When a correction on day 9 says it was actually valid from day 3
Then a query "as known on day 6" returns valid-from day 1
  And a query "as known on day 10" returns valid-from day 3
```

#### SCN-114-009 Schema evolution keeps old records readable
```gherkin
Given records stored under V1
When V2 is registered with a compatible change
Then V1 records are still readable
  And new writes validate against V2
```

#### SCN-114-010 A record class missing from the export manifest is reported
```gherkin
Given a collection that is not registered in the portability manifest
When the manifest completeness check runs
Then it reports that collection by name
  And the check fails
```

#### SCN-114-011 Export and import round trip preserves history
```gherkin
Given a namespace with records, several versions each, and a sealed snapshot
When the corpus is exported and imported into an empty instance
Then every record version, provenance and snapshot identity compares equal
```

#### SCN-114-012 Erasure removes values, not the fact of erasure
```gherkin
Given a record with three versions
When the owner erases it
Then no version value is readable from the store, history or snapshots
  And a tombstone records the time, the actor and the record id only
```

#### SCN-114-013 Concurrent writers do not lose an update
```gherkin
Given two writers read version N of a record
When both submit a change based on N
Then exactly one succeeds
  And the other is refused with a conflict that names version N
```

---

## 8. Requirements

**Namespaces and collections**
- **R-114-01** The store SHALL hold records in namespaces, one per app and reserved platform namespaces. A write outside the caller's namespace SHALL be refused.
- **R-114-02** A collection SHALL have a current schema version and keep every prior version readable.
- **R-114-03** Schemas SHALL be content-addressed and immutable. Registering a changed schema SHALL create a new version.

**Writes**
- **R-114-04** Every write SHALL validate against the collection's current schema version before storage.
- **R-114-05** Every stored version SHALL carry writer identity, source artifact ids (for derived values), schema version, valid time, transaction time and a content digest.
- **R-114-06** Fields marked `person-authored` SHALL change only through a person-attributed write or an approved proposal.
- **R-114-07** Updates SHALL use optimistic concurrency by version number.
- **R-114-08** Money fields SHALL be exact. A floating-point value for a money field SHALL be refused.

**History and snapshots**
- **R-114-09** The store SHALL be append-only for versions. A correction SHALL be a new version.
- **R-114-10** The store SHALL support queries by valid time and by transaction time.
- **R-114-11** A snapshot SHALL have a stable identity and SHALL return identical bytes on every read until erasure.
- **R-114-12** A snapshot read SHALL expose its digest, schema identities and identity so a host can bind it (shared contract "Snapshot binding").

**Portability and sensitivity**
- **R-114-13** Every collection SHALL be registered in the spec 111 manifest. Registration SHALL be derived from the store, not hand-listed.
- **R-114-14** Export and import SHALL preserve versions, provenance and snapshot identity.
- **R-114-15** Erasure SHALL remove values from versions and snapshots and SHALL leave a value-free tombstone.
- **R-114-16** Records SHALL carry a sensitivity value from spec 111's vocabulary; an unset value SHALL read as the most restrictive.

**Boundaries**
- **R-114-17** This store SHALL NOT write the observed corpus.
- **R-114-18** This spec SHALL NOT add an MCP write surface. Writes come from the Go core callers only (owner UI, app runtime, approval queue).
- **R-114-19** Mutations from a browser SHALL be covered by the product mutation trust guard once it is mounted (see Open Findings F-114-AUTH-01).

---

## 9. Non-Functional Requirements

- **Performance:** a snapshot read of one app namespace under 10,000 records completes within a threshold design sets and a test measures. No number is claimed here.
- **Storage:** PostgreSQL only, behind the Go core, consistent with constitution Principle 2 and the existing `pgx` store pattern. No second datastore.
- **Configuration:** limits (record size, collection count) come from `config/smackerel.yaml`; no code defaults (SST rule).
- **Observability:** writes, refusals, conflicts and erasures emit metrics with bounded labels.
- **Accessibility:** not applicable (no UI in this spec).

---

## 10. Non-Goals

1. App-scoped MCP writes (later follow-up to spec 109).
2. Any UI. Screens are spec 116.
3. Porting card-rewards data (spec 117).
4. Moving annotations, lists, expenses, recipes or meal plans.
5. The authority plane's grant and policy model (specs 115/116 define what they need).
6. Search or embedding of records (a later decision).

---

## 11. Dependencies

| Needs | From | Note |
|---|---|---|
| Portability manifest and sensitivity vocabulary | spec 111 | Open: 111 is still at design decisions D1-D8; F-111-MANIFEST-01 is blocking. Order is a real dependency. |
| Mutation trust guard mounted for browser writes | BUG-070-001 (blocked) | See F-114-AUTH-01. Not needed for the store itself, needed before any browser write path. |
| Required by | 115 (reads and writes), 116 (queue applies writes), 117 (data migration) | |

---

## 12. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-114-DESIGN-01 | Bitemporal model, tombstone and erasure design, and the snapshot mechanism (transaction-time cursor vs materialised) are undecided. | `bubbles.design` |
| F-114-AUTH-01 | `MutationTrustGuard` (`internal/api/mutation_trust_guard.go`) and `auth.NewRequestAuthenticator` (`internal/auth/request_authenticator.go`) have no non-test caller; BUG-070-001 is `blocked`. Browser-originated record writes cannot be accepted safely until they are mounted. | `bubbles.plan` / owner of BUG-070-001 |
| F-114-ERASE-01 | Principle 11 requires unconditional erase; append-only history conflicts unless erasure is a distinct audited operation. Confirm the design. | `bubbles.design` |
| F-114-FLAG-01 | No feature flag is declared. A flag needs bundle entries owned by `bubbles.train`. | `bubbles.train` |
| F-114-ANNOT-01 | Whether annotations (spec 027) later move into records is undecided. | owner, later |

---

## Product Principle Alignment

- Principle 11 (local-first, unconditional exit): export and erase are in scope (R-114-13..15).
- Principle 8 (trust through transparency): provenance on every version (R-114-05).
- Direction binding rules 2, 3 and 5 are R-114-01, R-114-04/17 and R-114-11.

---

## Release Train

Targets `next` (`config/release-trains.yaml`). Train assignment is proposed here and is owned by `bubbles.train`. `flagsIntroduced: []` by design (F-114-FLAG-01).

---

## Exposure Contract

| Capability | Surface class | Surface id | Status | Plan |
|---|---|---|---|---|
| Record read and write | internal | Go record-store service package, called by the app runtime (115), shell (116) and migration (117) | planned | This spec, delivery packet under a delivery-capable mode |
| Snapshot read | internal | same service, consumed by the host adapter (116) | planned | This spec |
| Corpus export/import/erase of records | httpRoute | spec 111 export, import and delete endpoints | planned | Spec 111 delivery, with this spec's class registered |

No row is `delivered`. Nothing here has been built.
