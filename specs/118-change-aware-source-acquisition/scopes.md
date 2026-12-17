# Scopes: 118 Change-Aware Source Acquisition

> **Packet status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed; owned by `bubbles.train`)
> **Owner of this artifact:** `bubbles.plan` · **Authored:** 2026-12-17 (planning only; no source, test or config file was changed)
> **Inputs read:** [spec.md](spec.md) (`bubbles.analyst`, 2026-12-16), [design.md](design.md) (`bubbles.design`, 2026-12-16), `state.json`.

## What This File Is, And Is Not

This plan converts [spec.md](spec.md) and [design.md](design.md) into eleven scopes for change-aware source acquisition (owner decision 2, owner-stated 2026-12-16, quoted in `design.md` and spec 115 design "Extraction Ladder"). It follows the design's "Scope Order" with one split: design item 3 (normalizer, page source, scheduler, failure state) became scopes 03 and 04, so each scope keeps one outcome and at most three scenarios. Design items 4 to 10 therefore carry plan numbers 05 to 11. Scopes 01 to 08 and 10 need no owner input and no Ozhiva release. Scope 09 waits on per-user session authentication (spec 116 SCOPE-09). Scope 11 is production parallel running for card rewards and waits on owner inputs and the deploy adapter. This packet is on the app-1 path, not the v1 demo path.

Every Definition-of-Done item below is **unchecked**. No scope has started. No evidence block exists because no scope has run. Every path in a Test Plan row is a **proposed** location taken from `design.md` or derived from repository conventions; **no listed test file exists yet**, and `scenario-manifest.json` therefore carries empty `linkedTests`. Status words follow the repository convention `Not Started` / `In Progress` / `Done` / `Blocked`. Only `Not Started` and `Blocked` appear here.

**Blocked** means the scope cannot start, or cannot reach its stated outcome, until the named item exists. **Not Started** means it can start now; any owner decision listed under it is a pending default, not a blocker. Blocker tokens used in this file:

| Token | Meaning |
|---|---|
| `[AUTH]` | Needs per-user session authentication and the mutation trust guard mounted (BUG-070-001, status `blocked`; spec 116 SCOPE-09). |
| `[OWNER:id]` | Needs a decision that only the owner can make. The id names the open item. |
| `[DEPLOY]` | Needs a deploy-adapter change owned by knb (for example the capture allowlist value). No deployment value is written in this repository. |
| `[PLAT:n]` | Needs a scope of another Smackerel platform packet (114 to 117) that is itself not yet done. Listed under `Depends On`, not treated as an external blocker. |

**Ordering rule used here.** Scope numbers are execution priority: work that needs neither owner input nor an Ozhiva release comes first. Gating is by the `Depends On` edges, not by number alone. A `Blocked` scope does not hold up a later scope unless that later scope lists it under `Depends On`. This is the same rule specs 114 to 117 use (their reconciliation PR-02).

**Protected files.** `config/smackerel.yaml`, `scripts/commands/config.sh`, `internal/config/*`, `internal/auth/*`, `internal/db/migrations/*` and `docs/Development.md` carry another session's uncommitted edits today. Every scope below that needs one of them (the `acquisition:` SST section, the `acquisition:capture` scope name, migrations) does that work at delivery, after those edits land. Planning touched none of them.

## Execution Outline

### Phase Order

1. **SCOPE-01 Observed store, ledger and outbox** (Not Started): tables, immutability triggers, the `sha256:` digest helper and the one-transaction write path; no network.
2. **SCOPE-02 Fetcher with dial-time guard, redirects and conditional GET** (Not Started): one transport, dial-time address check, same-registrable-domain redirects, validators, content-type and size rules, politeness.
3. **SCOPE-03 `norm/1`, redaction and the page source end to end** (Not Started): normalize, redact, digest, compare and store; unchanged content costs nothing.
4. **SCOPE-04 Scheduler, failure state and `source.failing`** (Not Started): due-source claiming, the failure threshold, one `source.failing` row per move to `failing`.
5. **SCOPE-05 Feed source** (Not Started): RSS 2.0 and Atom parse, one artifact and one event per unseen item id.
6. **SCOPE-06 Mail sources over the corpus email connector (`MailTap`)** (Not Started): deterministic selector after corpus ingest; no second mail client.
7. **SCOPE-07 Capture routes** (Not Started): `/v1/acquisition/*` with scope, header-only token, URL-to-source mapping, sign-in detection, refusals and the per-principal limit.
8. **SCOPE-08 chrome-bridge capture popup and capture token** (Not Started): `activeTab` and `scripting`, one `executeScript` call site, capture token, signed build.
9. **SCOPE-09 Shell pages: captures due, Sources, skip** (Blocked): `/shell/captures`, `/shell/sources`, the skip mutation.
10. **SCOPE-10 Acquisition CLI and the ledger read** (Not Started): `./smackerel.sh acquisition sources|ledger`, read-only.
11. **SCOPE-11 Card-rewards source declarations in parallel running** (Blocked): the card-rewards manifest declares its sources; their ledger is the evidence spec 117 D-117-14 reads.

### New Types And Signatures

```text
package internal/acquisition (sub-parts fetch, normalize, store, ledger, outbox, mailtap, capture, scheduler)
interface Acquirer { Acquire(ctx, source) (Content, Outcome) }
types: SourceDeclaration | FetchAttempt | NormalizedContent | ContentDigest ("sha256:<hex>", norm/1) | ObservedArtifact | Sighting | ObservedEvent | CaptureTask (derived)
outcomes: not_modified | unchanged | changed | refused | failed ; source state: active | failing | retired | refused_config
tables: observed_artifacts, observed_sightings, acquisition_sources, acquisition_feed_items, acquisition_capture_skips, acquisition_attempts, acquisition_events, observed_events (outbox: observed.changed | source.failing)
routes: GET /v1/acquisition/capture-targets ; POST /v1/acquisition/captures ; POST /v1/acquisition/capture-refusals (header bearer, scope acquisition:capture)
shell: GET /shell/captures ; POST /shell/captures/{app}/{source}/skip ; GET /shell/sources ; GET /shell/sources/{app}/{source}
CLI: ./smackerel.sh acquisition sources | acquisition ledger <app>/<source> [--limit N]
SST: acquisition.enabled, scheduler_tick_s, max_concurrent_fetches, fetch_timeout_ms, max_response_bytes, max_redirects, min_cadence_s, min_host_interval_s, user_agent, honor_robots_txt, max_normalized_bytes, mail_connector_id, capture_allowed_domains, capture_max_bytes, capture_per_principal_per_min
```

### Validation Checkpoints

- After SCOPE-01: the outbox exists; spec 115 SCOPE-14 (dispatcher) may read fixture rows from it.
- After SCOPE-02: every refused address class and the redirect rules are green before any real page is fetched.
- After SCOPE-03: a second fetch of an unchanged page writes no artifact and no event, and a spec 115 model stub counts zero calls.
- After SCOPE-04: one `source.failing` row per move to `failing`; spec 115 SCOPE-15 may consume it.
- After SCOPE-07: every capture refusal stores no text; only then is the popup (SCOPE-08) wired to the route.
- SCOPE-11 runs on the owner's deploy host only after the owner sets OD-118-4 and the adapter supplies the capture allowlist.

## Scope Summary

| Scope | Name | Status | Depends On | Blocked by | Scenarios |
|---|---|---|---|---|---|
| SCOPE-01 | Observed store, ledger and outbox | Not Started | none (root scope; foundation) | - | none (requirement-traced) |
| SCOPE-02 | Fetcher with dial-time guard, redirects and conditional GET | Not Started | SCOPE-01 | - | `SCN-118-012`, `SCN-118-002`, `SCN-118-005` |
| SCOPE-03 | `norm/1`, redaction and the page source end to end | Not Started | SCOPE-01, SCOPE-02 | - | `SCN-118-001`, `SCN-118-003` |
| SCOPE-04 | Scheduler, failure state and `source.failing` | Not Started | SCOPE-03 | - | `SCN-118-004`, `SCN-118-016` |
| SCOPE-05 | Feed source | Not Started | SCOPE-03 | - | `SCN-118-006` |
| SCOPE-06 | Mail sources over the corpus email connector (`MailTap`) | Not Started | SCOPE-03 | - | `SCN-118-007` |
| SCOPE-07 | Capture routes | Not Started | SCOPE-03 | - | `SCN-118-008`, `SCN-118-009` |
| SCOPE-08 | chrome-bridge capture popup and capture token | Not Started | SCOPE-07 | - | `SCN-118-013` |
| SCOPE-09 | Shell pages: captures due, Sources, skip | Blocked | SCOPE-04, SCOPE-07; spec 116 SCOPE-07, SCOPE-09 `[PLAT:116]`; spec 115 SCOPE-13, SCOPE-15 `[PLAT:115]` | `[AUTH]` "Skip this time" needs the owner's session and the mutation guard (R-118-22); spec 116 SCOPE-09 is Blocked on BUG-070-001. | `SCN-118-010`, `SCN-118-014`, `SCN-118-015` |
| SCOPE-10 | Acquisition CLI and the ledger read | Not Started | SCOPE-03 | - | `SCN-118-011` |
| SCOPE-11 | Card-rewards source declarations in parallel running | Blocked | SCOPE-03 to SCOPE-08; spec 115 SCOPE-02, SCOPE-05, SCOPE-11 `[PLAT:115]`; spec 117 SCOPE-04 `[PLAT:117]` | `[OWNER:OD-118-4]` `acquisition.honor_robots_txt` has no default and a production start needs the owner's value. `[DEPLOY]` the adapter supplies `acquisition.capture_allowed_domains` and later drops the old `card_rewards.sources` list and the failing Discover page source (knb). | none (requirement-traced) |

## Scope Dependency Graph

```text
SCOPE-01 (store, ledger, outbox; foundation) ─> SCOPE-02 (fetcher) ─> SCOPE-03 (norm/1, page end to end)
SCOPE-03 ─┬─> SCOPE-04 (scheduler, failing, source.failing)
          ├─> SCOPE-05 (feed)
          ├─> SCOPE-06 (MailTap)
          ├─> SCOPE-07 (capture routes) ─> SCOPE-08 (chrome-bridge popup)
          └─> SCOPE-10 (CLI, ledger read)
SCOPE-04, SCOPE-07 + spec 116 SCOPE-07/09 + spec 115 SCOPE-13/15 ─> SCOPE-09 [Blocked: AUTH] (shell pages)
SCOPE-03..08 + spec 115 SCOPE-02/05/11 + spec 117 SCOPE-04 ─> SCOPE-11 [Blocked: OWNER OD-118-4, DEPLOY] (card-rewards sources live)
Consumers outside this packet: spec 115 SCOPE-14 reads observed_events from SCOPE-01 on; spec 117 SCOPE-08 and SCOPE-12 read SCOPE-11's ledger.
```

## Surface Matrix (what each scope touches)

| Surface | Scopes |
|---|---|
| Backend (`internal/acquisition`) | 01 to 07, 10, 11 |
| Database migrations | 01 (numbers assigned at delivery; `068` is taken) |
| HTTP API (`/v1/acquisition/*`) | 07 |
| Browser extension (`extensions/chrome-bridge`) | 08 |
| Web UI (first-party shell pages) | 09 |
| CLI (`smackerel.sh acquisition`) | 10 |
| Config (`acquisition:` SST section) | 02, 04, 06, 07 (delivery work after the protected-file edits land) |
| Corpus email connector | 06 (wraps the publisher; connector code unchanged) |
| Docs | every scope updates its managed docs |
| Mobile | not applicable |

---

## Scope 1: Observed store, ledger and outbox (SCOPE-01)

**Status:** Not Started
**Depends On:** none (root scope; foundation)
**Foundation:** `foundation:true`. Every source kind (scopes 03 to 07) is a concrete implementation over these contracts (design "Capability Foundation").
**Owner decisions pending (default used, not blocking a start):** OD-118-3 (retention of observed artifacts): keep all; artifacts referenced by a replayable run must stay.
**Requirements:** R-118-13, R-118-14, R-118-19, P-RECORD-EVERYTHING, P-NOMODEL-IN-ACQUISITION
**Scenarios:** none in spec.md; scope is traced to the requirements above (the scenarios that exercise this store are mapped to scopes 02 to 07)
**Surfaces:** new `internal/acquisition/store`, `internal/acquisition/ledger`, `internal/acquisition/outbox`; new migration (number assigned at delivery)

### Implementation Plan

- Tables per design D-118-3 and D-118-4: `observed_artifacts` (immutable: UPDATE and DELETE refused by trigger, following the pattern of `067:450-466`), `observed_sightings` (append-only), `acquisition_sources`, `acquisition_feed_items`, `acquisition_capture_skips`, `acquisition_attempts` (append-only), `acquisition_events` (append-only step log), `observed_events` (append-only transactional outbox, kinds `observed.changed` and `source.failing`).
- Digest helper: `sha256:` plus the lowercase hex SHA-256 of the UTF-8 bytes; case kept (design D-118-6 step 9). Not `extract.HashContent`, which lowercases.
- One write path, one transaction per change: artifact insert with `ON CONFLICT DO NOTHING`, sighting, attempt row, step events and the `observed_events` row commit together. An unchanged result writes only the attempt and its events.
- `store.ReadArtifact(digest, principal)` computes the effective tier as the highest tier among the artifact's sightings; every read goes through it.
- Dependency rule: the package imports none of `internal/agent`, the ML client or `internal/appruntime`; a unit test enforces it.
- Classify every new table as `corpus` in the spec 111 manifest at delivery.

**Change Boundary.** Allowed: `internal/acquisition/{store,ledger,outbox}`, one new migration file, the spec 111 manifest classification. Excluded: the corpus `artifacts` table and `internal/pipeline` (design D-118-3 rejects reuse), every connector.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-01-01 | integration | `tests/integration/acquisition_store_test.go` | One change commits artifact, sighting, attempt, events and one `observed_events` row together; a fault injected before commit leaves none of them; a second sighting of identical content stores the artifact once and keeps both sightings with their own source, time and tier. | `./smackerel.sh test integration` |
| TP-01-02 | integration | `tests/integration/acquisition_store_test.go` | UPDATE and DELETE on `observed_artifacts`, `observed_sightings`, `acquisition_attempts`, `acquisition_events` and `observed_events` are refused by trigger. | `./smackerel.sh test integration` |
| TP-01-03 | unit | `internal/acquisition/imports_test.go` | The package imports none of `internal/agent`, the ML client or `internal/appruntime` (P-NOMODEL-IN-ACQUISITION). | `./smackerel.sh test unit` |
| TP-01-04 | unit | `internal/acquisition/store/digest_test.go` | The digest keeps case (a case-only change gives a different digest) and has the `sha256:` prefix and 64 lowercase hex characters. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] The one-transaction write path commits all rows of a change or none, proven by a fault-injection test recorded in `report.md`.
- [ ] The immutable and append-only tables refuse UPDATE and DELETE by trigger.
- [ ] The effective tier of an artifact is the highest tier among its sightings and every read goes through `store.ReadArtifact`.
- [ ] The import test proves acquisition reaches no model, agent or app runtime package.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 2: Fetcher with dial-time guard, redirects and conditional GET (SCOPE-02)

**Status:** Not Started
**Depends On:** SCOPE-01
**Owner decisions pending (default used, not blocking a start):** OD-118-4 (honour `robots.txt`): the key `acquisition.honor_robots_txt` has no default; tests set it explicitly; the owner sets the production value (see SCOPE-11). F-118-TERMS-01 (issuer terms for automated fetching) stays open with the owner; this scope builds the politeness controls.
**Requirements:** R-118-04, R-118-05, R-118-06, R-118-07, R-118-08, P-EGRESS-DECLARED
**Scenarios:** SCN-118-012, SCN-118-002, SCN-118-005
**Surfaces:** new `internal/acquisition/fetch`; `go.mod` (`golang.org/x/net` from indirect to direct, through supply-chain locking)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-012 A private address target is refused
  Given a source whose target resolves to a loopback or private address
  When it is fetched
  Then the SSRF guard refuses it
    And the ledger records the refusal
```

```gherkin
Scenario: SCN-118-002 A 304 emits nothing
  Given a page source with a stored ETag
  When the fetch sends If-None-Match and the server answers 304
  Then the ledger records "not_modified"
    And no observed.changed event is emitted
```

```gherkin
Scenario: SCN-118-005 A same-domain redirect is followed
  Given a page source configured with an old URL on the issuer's domain
  When the server answers 301 to another host on the same registrable domain
  Then the redirect is followed
    And the ledger records the redirect chain
```

### Implementation Plan

- One `http.Transport` with `Proxy: nil`, TLS verification on, and a `net.Dialer` whose `Control` hook checks the IP actually dialed (closes the resolve-then-dial gap at `internal/connector/cardrewards/connector.go:305` versus `:265`).
- Refused ranges as listed in design D-118-5, including the RFC 6598 shared address space, IPv4-mapped IPv6 forms and `64:ff9b::/96`, as an explicit list. A refusal is `refused: private_address` with the host (not the IP) in the ledger.
- `WithDialPolicy` is a constructor option only tests pass; production wiring cannot set it from configuration.
- Conditional GET: send `If-None-Match` and `If-Modified-Since` only when the source offered them; `304` is `not_modified` with no body, no normalization, no artifact and no event.
- Redirects: at most `acquisition.max_redirects` hops; scheme stays `https` (`redirect_downgrade` otherwise); host's registrable domain (public suffix list) equals the target's or the host is in `redirect.allow_hosts`; otherwise `refused: redirect_cross_domain` with the target host. Each hop is dialed through the same check. Chain ledgered as status and host per hop. `301` and `308` also write `permanent_redirect`.
- Response rules: only `200` carries content; content type per kind; a body over `acquisition.max_response_bytes` is `failed: too_large`, never truncated. Per-attempt timeout; one request in flight per host; `acquisition.min_host_interval_s` between requests to a host; honest `acquisition.user_agent` with no hostname.

**Change Boundary.** Allowed: `internal/acquisition/fetch`, `go.mod` and `go.sum` for `golang.org/x/net`. Excluded: `internal/connector/cardrewards` and `internal/connector/rss` (the RSS connector's redirect gap at `rss.go:224` is routed to `bubbles.bug`, not fixed here).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-02-01 | unit | `internal/acquisition/fetch/dialguard_test.go` | Unit half of the private-address refusal: loopback, RFC 1918, link-local, RFC 6598 shared space, IPv4-mapped IPv6 and NAT64 targets are refused at dial; a DNS answer that changes between two lookups is still refused. | `./smackerel.sh test unit` |
| TP-02-02 | integration | `tests/integration/acquisition_redirect_test.go` | **Regression:** SCN-118-012: a source whose target resolves to a private address is refused and the ledger holds `refused: private_address` with the host only. | `./smackerel.sh test integration` |
| TP-02-03 | integration | `tests/integration/acquisition_page_test.go` | **Regression:** SCN-118-002: the test server answers `304` to `If-None-Match`; the attempt is `not_modified`, validators sent are ledgered without their values, and no `observed_events` row exists. | `./smackerel.sh test integration` |
| TP-02-04 | integration | `tests/integration/acquisition_redirect_test.go` | **Regression:** SCN-118-005: a `301` to another host on the same registrable domain is followed, the chain is ledgered as status and host per hop, and `permanent_redirect` is written. | `./smackerel.sh test integration` |
| TP-02-05 | unit | `internal/acquisition/fetch/response_test.go` | Redirect loop, `https` downgrade, unexpected content type and an oversize body each give their named outcome; nothing is truncated. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-012 A private address target is refused: every listed address class is refused at dial time and the refusal is ledgered with the host only. Its persistent regression test (`tests/integration/acquisition_redirect_test.go`, with the unit dial-guard test beside it) fails before the change and pass after it, both runs recorded in `report.md`.
- [ ] SCN-118-002 A 304 emits nothing: a `304` answer records `not_modified` and emits no event. Its persistent regression test (`tests/integration/acquisition_page_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-005 A same-domain redirect is followed: a same-registrable-domain redirect is followed and its chain ledgered. Its persistent regression test (`tests/integration/acquisition_redirect_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] No production code path can set the dial policy from configuration.
- [ ] `golang.org/x/net` moved to a direct dependency through the supply-chain locking process.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 3: `norm/1`, redaction and the page source end to end (SCOPE-03)

**Status:** Not Started
**Depends On:** SCOPE-01, SCOPE-02
**Owner decisions pending (default used, not blocking a start):** OD-118-2 (tier for public issuer pages): `high`, per R-118-15.
**Requirements:** R-118-09, R-118-10, R-118-13, R-118-14, R-118-15, P-UNCHANGED-IS-FREE
**Scenarios:** SCN-118-001, SCN-118-003
**Surfaces:** new `internal/acquisition/normalize`; a fixture declaration loader for tests (production source activation needs spec 115 SCOPE-02 `sources[]`, consumed in SCOPE-11)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-001 An unchanged page emits nothing
  Given a page source whose last stored digest is D
  When the page is fetched and its normalized content digest is D
  Then the ledger records "unchanged"
    And no observed artifact is stored
    And no observed.changed event is emitted
    And no extractor or model runs
```

```gherkin
Scenario: SCN-118-003 A changed page yields one artifact and one event
  Given a page source whose last stored digest is D1
  When the page is fetched and its normalized content digest is D2
  Then exactly one observed artifact addressed by D2 is stored
    And exactly one observed.changed event names the source, D2 and D1
```

### Implementation Plan

- `norm/1` per design D-118-6: charset decode, HTML parse, drop listed subtrees and hidden content, text extraction, NFC and whitespace rules, optional region markers (missing marker is `failed: region_not_found`, never a silent fallback), `volatile_patterns`, redaction, `failed: empty_content` on an empty result, digest.
- Redaction per design D-118-7: Luhn-valid 13 to 19 digit runs become `[card-number]`; each `redact_patterns` match becomes `[redacted]`. Applied to every `mail` and `owner_capture` source and to a `page` or `feed` source that declares patterns.
- The attempt records `normalizer_version` and `rules_digest`; a rules change that changes the digest is recorded with reason `rules_changed` and emits one event.
- Page acquirer: fetch (SCOPE-02), normalize, compare with `last_digest`, store and emit on change through the SCOPE-01 write path. Raw bytes are never stored.
- Sensitivity: every sighting carries a non-null tier from the declaration (design D-118-9).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-03-01 | integration | `tests/integration/acquisition_page_test.go` | **Regression:** SCN-118-001: the same page fetched twice; the second attempt is `unchanged`, no artifact and no `observed_events` row are written, and a spec 115 model stub counts zero calls. | `./smackerel.sh test integration` |
| TP-03-02 | integration | `tests/integration/acquisition_page_test.go` | **Regression:** SCN-118-003: a changed page stores exactly one artifact by the new digest and one event naming the new and previous digests, in one transaction. | `./smackerel.sh test integration` |
| TP-03-03 | unit | `internal/acquisition/normalize/norm1_test.go` | Script, style, nav and hidden content are dropped; whitespace and NFC rules hold; volatile tokens are replaced; case is kept; golden digests for fixture pages are stable; a missing region marker fails with `region_not_found`. | `./smackerel.sh test unit` |
| TP-03-04 | unit | `internal/acquisition/normalize/redact_test.go` | A Luhn-valid card number with spaces or hyphens becomes `[card-number]`; a Luhn-invalid run is kept; declared patterns become `[redacted]`. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-001 An unchanged page emits nothing: an equal digest ends the work with `unchanged`, no artifact, no event and no model call. Its persistent regression test (`tests/integration/acquisition_page_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-003 A changed page yields one artifact and one event: a changed digest stores one artifact and emits one event naming both digests. Its persistent regression test (`tests/integration/acquisition_page_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] `norm/1` golden digests and the redaction rules are covered by unit tests, including the adversarial cases in design "Testing And Validation Strategy" (timestamp that changes on every load, prompt-injection text stored as data).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 4: Scheduler, failure state and `source.failing` (SCOPE-04)

**Status:** Not Started
**Depends On:** SCOPE-03
**Requirements:** R-118-07, R-118-20, P-RECORD-EVERYTHING
**Scenarios:** SCN-118-004, SCN-118-016
**Surfaces:** new `internal/acquisition/scheduler`; core start-up wiring (`cmd/core`, delivery work after the protected-file edits land)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-004 A cross-host redirect is refused and reported
  Given a page source with no declared redirect host
  When the server redirects to a host on a different registrable domain
  Then the redirect is not followed
    And the ledger records "refused" with the redirect target host
    And the source is reported as failing after the declared number of tries
```

```gherkin
Scenario: SCN-118-016 A failing source emits one source.failing event
  Given a page source with a failure threshold of 3
  When its third attempt in a row is refused or fails
  Then the source moves to failing
    And exactly one source.failing event is written with a failure signature and no content
    And a fourth failing attempt writes no second event
    And the next completed attempt returns the source to active
```

### Implementation Plan

- One loop per core process every `acquisition.scheduler_tick_s`; claims due `page` and `feed` sources with `SELECT ... FOR UPDATE SKIP LOCKED`; at most `acquisition.max_concurrent_fetches`; per-host serialization; `next_due_at = now + cadence + jitter` with a deterministic per-source jitter from a hash of the source id.
- Failure state per design D-118-14: `refused` or `failed` increments `consecutive_failures`; any completed attempt resets it. At `failure_threshold` the state moves to `failing`, a `state_change` event is written and one `source.failing` row goes to the outbox with `failure_signature = sha256(reason_code | refused_redirect_host)`. The first completed attempt afterwards returns the source to `active`.
- Sources are activated from live manifests on promotion and retired when a new version stops declaring them; `retired` sources keep their ledger. Until spec 115 SCOPE-02 exists, the fixture declaration loader from SCOPE-03 feeds the scheduler in tests.
- The scheduler also writes `task_expired` rows for capture windows (used by SCOPE-09).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-04-01 | integration | `tests/integration/acquisition_redirect_test.go` | **Regression:** SCN-118-004: a redirect to another registrable domain is not followed, the attempt is `refused: redirect_cross_domain` with the target host, and the source is `failing` after the declared threshold with one `source.failing` row. | `./smackerel.sh test integration` |
| TP-04-02 | integration | `tests/integration/acquisition_failing_test.go` | **Regression:** SCN-118-016: with threshold 3, the third failure moves the source to `failing` and writes exactly one `source.failing` row with a signature and no content; a fourth failure writes none; the next completed attempt returns it to `active`. | `./smackerel.sh test integration` |
| TP-04-03 | stress | `tests/stress/acquisition_scheduler_test.go` | 200 sources, two scheduler processes: no double claim, per-host serialization held; fetch time and bytes are measured and recorded (no threshold is claimed). | `./smackerel.sh test stress` |

### Definition of Done

- [ ] SCN-118-004 A cross-host redirect is refused and reported: a cross-domain redirect is refused with its host and counts toward `failing`. Its persistent regression test (`tests/integration/acquisition_redirect_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-016 A failing source emits one source.failing event: exactly one event per move to `failing`, none on later failures, and recovery to `active`. Its persistent regression test (`tests/integration/acquisition_failing_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The stress run shows no double claim across two processes, with measured numbers recorded in `report.md`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test stress`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 5: Feed source (SCOPE-05)

**Status:** Not Started
**Depends On:** SCOPE-03
**Owner decisions pending (default used, not blocking a start):** OD-118-1 (feed items whose content changes under a known id): ignored and ledgered `item_updated_ignored`. Decided here for v1 as the design default.
**Requirements:** R-118-04, R-118-11, R-118-13, R-118-14
**Scenarios:** SCN-118-006
**Surfaces:** `internal/acquisition` feed acquirer (new parser; the corpus RSS connector `internal/connector/rss` is unchanged)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-006 A feed item with a new guid becomes one event
  Given a feed source whose seen guids are G1 and G2
  When the feed now lists G1, G2 and G3
  Then exactly one observed artifact for G3 is stored
    And exactly one observed.changed event is emitted
```

### Implementation Plan

- Fetch as a page with its own validators; parse RSS 2.0 or Atom with `encoding/xml`. Item id is `guid`, else `link`; an item with neither is skipped and ledgered `item_without_id`. `guid_digest` is the SHA-256 of the id string.
- The whole normalized feed is digested first; an equal digest ends the work. Otherwise each unseen `guid_digest` becomes one artifact (normalized title, link and item HTML) and one event; known ids are skipped; a changed known item is `item_updated_ignored`.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-05-01 | integration | `tests/integration/acquisition_feed_test.go` | **Regression:** SCN-118-006: a feed with ids G1, G2 then G1, G2, G3 stores one artifact and emits one event, for G3 only. | `./smackerel.sh test integration` |
| TP-05-02 | unit | `internal/acquisition/feed/parse_test.go` | RSS 2.0 and Atom fixtures parse; items without `guid` or `link` are skipped and ledgered; a changed known item is `item_updated_ignored`. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-006 A feed item with a new guid becomes one event: only unseen item ids produce artifacts and events. Its persistent regression test (`tests/integration/acquisition_feed_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The corpus RSS connector is unchanged (no diff under `internal/connector/rss`).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 6: Mail sources over the corpus email connector (`MailTap`) (SCOPE-06)

**Status:** Not Started
**Depends On:** SCOPE-03
**Owner decisions pending (default used, not blocking a start):** F-118-GMAIL-01 is resolved as "not spec 118"; the connector paging and cursor defects are routed to `bubbles.bug` and bound mail-source completeness until fixed (the Sources page in SCOPE-09 says so).
**Requirements:** R-118-12, R-118-13, R-118-14, R-118-15, R-118-18
**Scenarios:** SCN-118-007
**Surfaces:** new `internal/acquisition/mailtap` wrapping the supervisor `ArtifactPublisher` (`supervisor.go:21`, `SetPublisher` at `:58`); `acquisition.mail_connector_id`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-007 A mail selector match becomes one event
  Given a mail source that selects messages from an allowlisted issuer sender domain
  When the corpus email connector ingests a message from that domain
  Then one observed artifact referencing the ingested message is stored
    And one observed.changed event is emitted
    And no second mail client is opened
```

### Implementation Plan

- `MailTap` wraps the publisher. After the inner `PublishRawArtifact` returns a non-empty id for an item whose `SourceID` equals `acquisition.mail_connector_id`, it evaluates every active `mail` source. It never fails the corpus ingest; its errors are ledgered and counted.
- Selector per design D-118-10: `from` address parsed with `net/mail`, domain equal to a `sender_domains` entry (or a subdomain when `include_subdomains`), optional subject and label patterns (RE2, case-insensitive). A display name that contains an allowlisted domain does not match.
- Match: normalize and redact the body, digest, compare per message id, store with `origin = mail` and `origin_ref` = the corpus artifact id, emit. Tier floor `high`.
- A `mail` source whose sender domain is in the connector's skip list is set to `refused_config` with `sender_domain_skipped_by_connector`.

**Change Boundary.** Allowed: `internal/acquisition/mailtap`, the publisher wiring in the core. Excluded: `internal/connector/imap` (bug routed, not fixed here), the corpus pipeline.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-06-01 | integration | `tests/integration/acquisition_mailtap_test.go` | **Regression:** SCN-118-007: a fixture mail artifact from an allowlisted domain through the real publisher wrapper stores one artifact referencing the corpus id and emits one event; no HTTP call to any mail API is made. | `./smackerel.sh test integration` |
| TP-06-02 | unit | `internal/acquisition/mailtap/selector_test.go` | Display-name spoofing does not match; subdomains match only with `include_subdomains`; subject and label predicates must all match; a re-delivered message is `unchanged`. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-007 A mail selector match becomes one event: a selected ingested message becomes one artifact and one event with no second mail client. Its persistent regression test (`tests/integration/acquisition_mailtap_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A tap error never fails a corpus ingest (fault-injection test recorded in `report.md`).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 7: Capture routes (SCOPE-07)

**Status:** Not Started
**Depends On:** SCOPE-03
**Coordination (not a blocker):** the scope name `acquisition:capture` is added in `internal/auth/scopes.go`, which carries another session's uncommitted edits today; that line is delivery work after those edits land.
**Requirements:** R-118-17, R-118-18, R-118-19, R-118-23, P-NO-CREDENTIALS, P-OWNER-PRESENT
**Scenarios:** SCN-118-008, SCN-118-009
**Surfaces:** new `internal/acquisition/capture`; route mounts in `internal/api/router.go` behind `bearerAuthMiddleware` and `auth.RequireScope("acquisition:capture")`; SST `acquisition.capture_allowed_domains`, `capture_max_bytes`, `capture_per_principal_per_min`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-008 Owner capture of a signed-in page stores no credential
  Given the owner is signed in to an issuer site in his own browser
    And the issuer's domain is on the capture allowlist
  When the owner presses Capture in the Smackerel extension
  Then only the rendered page text, URL and time reach Smackerel
    And no cookie, token or session value is sent or stored
    And the text enters normalization and digest like any other source
```

```gherkin
Scenario: SCN-118-009 Capture from a non-allowlisted domain is refused
  Given a page whose domain is not on the capture allowlist
  When the owner presses Capture
  Then the capture is refused
    And the ledger records the refusal with the domain
```

### Implementation Plan

- Routes per design D-118-11: `GET /v1/acquisition/capture-targets`, `POST /v1/acquisition/captures`, `POST /v1/acquisition/capture-refusals`. Header token only: a token that came from the cookie is refused (using the source `extractBearerTokenWithSource` reports), so no CSRF path exists. These routes enter the spec 116 route inventory (D-116-7g) as authenticated routes.
- Server checks on `POST /captures`, in order: registrable domain on the allowlist (`domain_not_allowlisted`); URL-to-source mapping by host and longest `path_prefix` (`no_matching_source`, `source_mismatch`); sign-in page detection (`signed_out_page`); size and per-principal rate limit. Each refusal discards the text and writes `capture_refusal` with the registrable domain only. Then normalize (rendered text path), redact, compare, store with `origin = capture`, emit on change; `last_captured_at` updates on `changed` and `unchanged`.
- A capture without a valid Smackerel capture credential is refused with nothing stored (server half of SCN-118-013; the popup half is SCOPE-08).
- Promotion check (with spec 115 SCOPE-11): overlapping `capture.url_patterns` across live apps are refused.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-07-01 | e2e-api | `tests/e2e/acquisition_capture_test.go` | **Regression:** SCN-118-008: a capture body with text, URL and time is stored after redaction; the request carries no cookie and the stored rows hold no cookie, token or session value; a Luhn-valid number in the text is stored as `[card-number]`; the text goes through normalize and digest. | `./smackerel.sh test e2e` |
| TP-07-02 | e2e-api | `tests/e2e/acquisition_capture_test.go` | **Regression:** SCN-118-009: a capture from an off-list domain is refused, the ledger row holds the registrable domain only, and no text is stored. | `./smackerel.sh test e2e` |
| TP-07-03 | e2e-api | `tests/e2e/acquisition_capture_auth_test.go` | Authorization matrix of design "Security": header bearer with the scope succeeds; cookie session, missing scope and no auth get `401`; a capture with no valid credential stores nothing. | `./smackerel.sh test e2e` |
| TP-07-04 | unit | `internal/acquisition/capture/mapping_test.go` | Longest prefix wins; overlap refused at promotion; password signal and declared signed-out markers refuse with `signed_out_page`. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-008 Owner capture of a signed-in page stores no credential: only rendered text, URL and time are accepted and stored, after redaction. Its persistent regression test (`tests/e2e/acquisition_capture_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-009 Capture from a non-allowlisted domain is refused: the refusal stores no text and ledgers the registrable domain only. Its persistent regression test (`tests/e2e/acquisition_capture_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The authorization matrix rows for the three capture routes pass as written in design "Security".
- [ ] The capture routes are registered through the spec 116 route inventory (consumer impact: the exposure-readiness gate refuses an un-inventoried route).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 8: chrome-bridge capture popup and capture token (SCOPE-08)

**Status:** Not Started
**Depends On:** SCOPE-07
**Owner decisions pending (default used, not blocking a start):** OD-118-5 (narrow chrome-bridge's `https://*/*` to optional host permissions): proposed for this scope; the owner confirms. The two popup states the design adds are routed to `bubbles.ux` (design "Conflicts Found In spec.md").
**Requirements:** R-118-17, R-118-18, R-118-23, P-OWNER-PRESENT
**Scenarios:** SCN-118-013
**Surfaces:** `extensions/chrome-bridge` (manifest `activeTab` and `scripting`, action popup, options capture-token field), its vitest suite and signed release pipeline (spec 058)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-013 A capture with no Smackerel credential is refused
  Given the Smackerel extension holds no valid capture token
    And the owner is on an allowlisted issuer page
  When the owner presses Capture
  Then Smackerel refuses the capture
    And no page text is stored
    And the popup says "Not captured: sign in to Smackerel first." and that nothing was stored
    And the message never asks the owner to sign in at the issuer
```

### Implementation Plan

- Manifest: add `activeTab`, `scripting` and an action popup. `chrome.scripting.executeScript` is called from exactly one place, the popup's Capture handler, for the active tab only; a unit test and a lint rule assert there is no other call site.
- Options: a separate capture token field, enrolled with only scope `acquisition:capture`; bookmark and history streaming stay on the existing token; capture works with streaming off.
- The injected function returns `document.body.innerText`, `document.title`, `location.href` and `password_field_present`. No cookie, storage, header or form value is read or sent.
- The popup fetches `capture-targets` when it opens; an off-list domain or a local `password_field_present` is refused locally with no page text sent, and a domain-only refusal is posted; if Smackerel is unreachable the refusal is dropped, not queued.
- Signed build through the existing pipeline.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-08-01 | unit | `extensions/chrome-bridge/test/capture_popup.test.ts` | **Regression:** SCN-118-013: with no valid capture token the server refusal is shown as "Not captured: sign in to Smackerel first." with the nothing-stored line, and no message asks for an issuer sign-in. | `./smackerel.sh test unit` |
| TP-08-02 | e2e-api | `tests/e2e/acquisition_capture_auth_test.go` | Server half of the no-credential refusal: a capture with no valid capture credential is refused and no page text is stored. | `./smackerel.sh test e2e` |
| TP-08-03 | unit | `extensions/chrome-bridge/test/capture_popup.test.ts` | `executeScript` is called only from the Capture handler; an off-list domain sends no text; the header token is used. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-118-013 A capture with no Smackerel credential is refused: nothing is stored and the popup tells the owner to sign in to Smackerel, never to the issuer. Its persistent regression test (`extensions/chrome-bridge/test/capture_popup.test.ts`, with the server-half e2e test beside it) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] One `executeScript` call site, enforced by a test and a lint rule.
- [ ] The extension build is signed through the existing pipeline and its digest recorded in `report.md`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 9: Shell pages: captures due, Sources, skip (SCOPE-09)

**Status:** Blocked
**Depends On:** SCOPE-04, SCOPE-07; spec 116 SCOPE-07 (shell chrome), SCOPE-09 (mutating routes) `[PLAT:116]`; spec 115 SCOPE-13 (attention rows), SCOPE-15 (wake ledger) `[PLAT:115]`
**Blocked by:** `[AUTH]` "Skip this time" needs the owner's session and the mutation guard (R-118-22). Spec 116 SCOPE-09 is Blocked on BUG-070-001. The read pages can be built behind spec 116's auth seam, but the scope's outcome includes the skip.
**Requirements:** R-118-16, R-118-20, R-118-21, R-118-22
**Scenarios:** SCN-118-010, SCN-118-014, SCN-118-015
**Surfaces:** `internal/shell` pages mounted by spec 116 under its session and guard; route ids set in design D-118-12

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-010 A due capture task is shown
  Given an owner_capture source with a 30-day cadence last captured 31 days ago
  When the owner opens the shell
  Then a due capture task names the source and links to the issuer page
```

```gherkin
Scenario: SCN-118-014 "Skip this time" hides a due capture until the next window
  Given an owner_capture source whose capture task is due
  When the owner chooses "Skip this time" in the shell
  Then the task leaves the due list as skipped
    And the ledger records the skip
    And the task is due again when the next cadence window starts
```

```gherkin
Scenario: SCN-118-015 The Sources page shows a failing source and agent wakes
  Given a page source that has failed the declared number of times in a row
    And spec 115 recorded a source_repair wake for it
  When the owner opens /shell/sources
  Then the source is listed under "Needs attention" with its reason code
    And the "Agent woken" list shows the wake with its reason and whether it was deduplicated
    And no observed text is shown on the page
```

### Implementation Plan

- Due tasks are derived (design D-118-12): due when `now >= coalesce(last_captured_at, activated_at) + cadence` and no skip row exists for the current window. "Skip this time" inserts the skip row under session plus guard and writes `task_skipped`.
- Routes: "Captures due" section on `/shell`; `GET /shell/captures`; `POST /shell/captures/{app}/{source}/skip`; `GET /shell/sources` (groups "Needs attention" and "All sources", plus "Agent woken (last 30 days)" read from spec 115's `agent_wake_tasks`); `GET /shell/sources/{app}/{source}` (ledger detail newest first; artifacts by digest only).
- "Needs attention" lists sources in `failing`, `refused_config`, or with an open spec 115 `app_attention` row. Wording and states follow spec.md "UI Wireframes"; the mail-source completeness note from SCOPE-06 is shown.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-09-01 | e2e-ui | `web/pwa/tests/shell_captures_due.spec.ts` | **Regression:** SCN-118-010: with an injected clock, a 30-day `owner_capture` source last captured 31 days ago shows a due task naming the source with a link to the issuer page, at desktop and phone width. | `./smackerel.sh test e2e-ui` |
| TP-09-02 | e2e-ui | `web/pwa/tests/shell_captures_due.spec.ts` | **Regression:** SCN-118-014: "Skip this time" removes the task as skipped, writes a `task_skipped` ledger row, and the task is due again in the next window; a cross-origin skip POST is refused `403`. | `./smackerel.sh test e2e-ui` |
| TP-09-03 | e2e-ui | `web/pwa/tests/shell_sources.spec.ts` | **Regression:** SCN-118-015: a source at its failure threshold appears under "Needs attention" with its reason code; the "Agent woken" list shows a `source_repair` wake with reason and dedupe status; the page holds no observed text. | `./smackerel.sh test e2e-ui` |
| TP-09-04 | integration | `tests/integration/acquisition_tasks_test.go` | Due-task derivation and `task_expired` at the next scheduler pass with an injected clock. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-118-010 A due capture task is shown: a due `owner_capture` source appears as a task with its issuer link. Its persistent regression test (`web/pwa/tests/shell_captures_due.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-014 "Skip this time" hides a due capture until the next window: skip needs session and guard, is ledgered, and expires at the next window. Its persistent regression test (`web/pwa/tests/shell_captures_due.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-118-015 The Sources page shows a failing source and agent wakes: failing sources and agent wakes are listed and no observed text is shown. Its persistent regression test (`web/pwa/tests/shell_sources.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The authorization matrix rows for the shell routes pass as written in design "Security".
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 10: Acquisition CLI and the ledger read (SCOPE-10)

**Status:** Not Started
**Depends On:** SCOPE-03
**Requirements:** R-118-19, UC-118-007
**Scenarios:** SCN-118-011
**Surfaces:** `smackerel.sh` passthrough case into the core container (pattern `smackerel.sh:858-873`), a read-only core subcommand

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-118-011 The ledger records every step
  Given a page source fetched once with a changed digest
  When the owner reads the ledger for that source
  Then it shows the attempt, validators sent, status, redirect chain, digest comparison, stored artifact and emitted event
```

### Implementation Plan

- `./smackerel.sh acquisition sources` lists declared sources with kind, state, last outcome and last check. `./smackerel.sh acquisition ledger <app>/<source> [--limit N]` prints the attempt rows and step events newest first: digests, hosts and reason codes, never content. Read-only.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-10-01 | integration | `tests/integration/acquisition_page_test.go` | Store side of the ledger read: one changed fetch leaves ledger rows for attempt, validators sent, status, redirect chain, comparison, store and emit. | `./smackerel.sh test integration` |
| TP-10-02 | e2e-api | `tests/e2e/acquisition_cli_test.go` | **Regression:** SCN-118-011 through the CLI: `./smackerel.sh acquisition ledger` for that source prints each of those steps and no content. | `./smackerel.sh test e2e` |

### Definition of Done

- [ ] SCN-118-011 The ledger records every step: the ledger read shows each step of a changed fetch and no content. Its persistent regression test (`tests/e2e/acquisition_cli_test.go`, with the store-side integration test beside it) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Both CLI commands are read-only (no write path reachable from them).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 11: Card-rewards source declarations in parallel running (SCOPE-11)

**Status:** Blocked
**Depends On:** SCOPE-03 to SCOPE-08; spec 115 SCOPE-02 (manifest `sources[]`), SCOPE-05 (promotion), SCOPE-11 (ladder and `sources[]` checks) `[PLAT:115]`; spec 117 SCOPE-04 (the card-rewards app exists) `[PLAT:117]`
**Blocked by:** `[OWNER:OD-118-4]` `acquisition.honor_robots_txt` has no default and a production start needs the owner's value. `[DEPLOY]` the deploy adapter supplies `acquisition.capture_allowed_domains`, and at cutover drops the old `card_rewards.sources` list and the failing Discover page source (knb, design D-118-13).
**Owner decisions pending (default used, not blocking a start):** OD-118-2 (issuer pages tier `high`), F-118-TERMS-01 (issuer terms for automated fetching), OD-118-3 (retention).
**Requirements:** R-118-01, R-118-02, R-118-03, spec 117 R-117-18, spec 117 D-117-13 and D-117-14
**Scenarios:** none in spec.md; scope is traced to the requirements above. The scenario that consumes this scope's evidence is SCN-117-019 in spec 117 SCOPE-12.
**Surfaces:** the card-rewards app manifest (`sources[]`, in the app repository at SST `apps.repo_path`); deploy params (knb); no Smackerel code beyond scopes 01 to 08

### Implementation Plan

- Declare the card-rewards sources from spec 117 design D-117-13 in the app manifest: Chase Freedom Flex page (`page`, `high`), Chase activation page (`page`, GET only, `high`), Doctor of Credit credit-cards feed (`feed`, `low`), issuer promo and reminder mail (`mail`, `high`; sender domains chosen by the authoring agent and shown at promotion, not written in this repository), Discover cashback calendar and the offer pages (`owner_capture`, `high`).
- Promote through spec 115 (egress shown and approved). Run in parallel with the old connector: the old connector keeps feeding only the old pipeline (spec 117 D-117-14); nothing feeds its output into the observed store.
- The ledger of each declared `page` source is the evidence spec 117 SCOPE-12 reads: at least one completed attempt within its cadence window for each entry of the deployment's old `card_rewards.sources` list, or a recorded retirement reason.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-11-01 | integration | `tests/integration/acquisition_cardrewards_sources_test.go` | With the card-rewards manifest fixture promoted on the test stack, every declared source is activated with its tier floor, a `remote` model extractor bound to a `high` source is refused at promotion, and each page source's ledger shows a completed attempt within its cadence window. | `./smackerel.sh test integration` |
| TP-11-02 | integration | `tests/integration/acquisition_cardrewards_sources_test.go` | The replacement query spec 117 D-117-14 runs returns "replaced" for a source with a completed attempt and "not replaced" for one without, reading the ledger only. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] Every card-rewards source of spec 117 D-117-13 is declared in the manifest, approved at promotion and active, with the tier floors enforced.
- [ ] The ledger read that spec 117 D-117-14 uses is proven on the test stack and its output for the owner's deploy host is recorded in `report.md` after the owner sets OD-118-4.
- [ ] No deployment value, sender domain or personal pattern is written in this repository.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Open Items And Owner Decisions

| Id | Item | Plan default | Route |
|---|---|---|---|
| OD-118-1 | Feed items whose content changes under a known id | Ignored and ledgered `item_updated_ignored` (decided here for v1, SCOPE-05) | `bubbles.plan` (closed in plan) |
| OD-118-2 | Tier for public issuer pages | `high`, per R-118-15 | Owner |
| OD-118-3 | Retention of observed artifacts | Keep all | Owner |
| OD-118-4 | Honour `robots.txt` | Key with no default; SCOPE-11 is Blocked until the owner sets it | Owner |
| OD-118-5 | Narrow chrome-bridge `https://*/*` to optional host permissions | Proposed in SCOPE-08 | Owner |
| F-118-TERMS-01 | Issuer terms for automated fetching | Open; politeness controls built in SCOPE-02 | Owner |
| F-118-GMAIL-01 | Corpus Gmail connector paging and cursor | Not spec 118; bug routed | `bubbles.bug` |
| F-118-FLAG-01 | Flag | `flagsIntroduced: []` | `bubbles.train` |
| F-PLAN-118-01 | Design scope item 3 split into SCOPE-03 and SCOPE-04 | Split for scope size; design items 4 to 10 are plan scopes 05 to 11 | `bubbles.design` (for information) |
| F-PLAN-118-02 | SCN-118-011 is mapped to the CLI scope, not the page scope the design table names | The CLI is the owner's read path; an integration row stays as well | `bubbles.design` (for information) |

## Planning Reconciliations Touching This Packet

`spec.md` and `design.md` were **not** edited. Items routed by the design pass (R-118-03 wording, R-118-06 ranges, UX popup states, knb and `bubbles.bug` routes) are recorded in `design.md` "Conflicts Found In spec.md" and are not repeated here.

<!-- plan counts: test-plan rows 35, DoD items 57 (recounted 2026-12-17) -->
