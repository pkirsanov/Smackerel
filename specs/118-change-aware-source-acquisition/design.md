# Design: 118 Change-Aware Source Acquisition

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-16 by `bubbles.design`, against the working tree at `a026ab44` plus the uncommitted `bubbles.ux` sections of spec.md
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §2 (L1 sources, L2 observed store), §4 app 1, "Owner decisions 2026-12-16" item 2
**Related designs:** [115](../115-app-runtime/design.md) (extraction ladder, `observed.changed` consumer, `agent.wake`), [116](../116-app-shell-and-approval-queue/design.md) (shell, exposure, auth), [117](../117-card-rewards-cutover/design.md) (first consumer)

**No source file was changed and no test was run by this pass.** Every code reference is a read of the working tree, cited `path:line`. External facts carry a URL and "(checked 2026-12-16)" as verified by the orchestrator, or are marked **UNVERIFIED**. Statements about Go standard library and `golang.org/x` behaviour come from general knowledge and are **UNVERIFIED** against the pinned versions until delivery tests show them. Decisions marked **PROPOSED** need an owner or peer to confirm. No earlier design.md exists, so nothing is superseded.

Owner decision 2, owner-stated 2026-12-16, is quoted verbatim in spec 115's design ("Extraction Ladder") and in Direction.md; it is not repeated here.

---

## Design Brief

### Current State

The only path from an outside page to a model is the card-rewards connector. It does a plain GET with a resolve-then-dial SSRF check (`internal/connector/cardrewards/connector.go:287-320` resolves, `:265` dials separately), refuses every redirect (`:93-98`), and returns verbatim page text (`:165-182`). The refresh pipeline sends every page to the model for every rotating card every day with no digest (`internal/cardrewards/pipeline.go:144,175-176,257-286`). The same connector also runs under the connector supervisor (`cmd/core/connectors.go:438-458`), so each page is also stored in the corpus `artifacts` table and published to `artifacts.process` for ML processing (`internal/connector/supervisor.go:355-361`, `internal/pipeline/ingest.go:93-97,142`). Gmail is ingested into the corpus by `internal/connector/imap` (`imap.go:202-245`); nothing selects promo mail. No extension sends the rendered text of a signed-in page (`web/extension/background.js:120-147`).

### Target State

A Go package `internal/acquisition` that watches sources declared in app manifests, with no model and no agent: `page` (conditional GET), `feed` (RSS or Atom, diff by item id), `mail` (a selector over mail the corpus already ingested) and `owner_capture` (rendered text the owner sends from the first-party Chrome extension). Each fetch is normalized and digested. An equal digest or a 304 ends the work. A changed digest writes one immutable, digest-addressed observed artifact and one `observed.changed` outbox row in the same transaction. Every step writes a ledger row. Spec 115 reads the outbox and runs the extraction ladder.

### Patterns to Follow

- Fail-loud SST and the SSRF test seam shape of the existing connector (`connector.go:82-85`: a test-only field, false in production).
- Append-only tables with an immutability trigger (`internal/db/migrations/067_synthesis_causal_event_truth.sql:450-466`).
- Per-user scoped PASETO on an extension route: `auth.RequireScope(...)` behind `bearerAuthMiddleware` (`internal/api/router.go:618-631`).
- The chrome-bridge supply chain: TypeScript, vitest, esbuild, signed build through `./smackerel.sh build --extension chrome-bridge` (`extensions/chrome-bridge/README.md`), zero built-in server URL or token.
- Passthrough CLI case in `smackerel.sh` (`smackerel.sh:858-873`).
- Spec 111's sensitivity ladder `low < medium < high` with NULL meaning unset (spec 111 design D5; `internal/connector/qfdecisions/personal_context_consent.go:39-41`).

### Patterns to Avoid

- Resolve-then-dial SSRF checks (`connector.go:305` then `:265`): a DNS answer can change between the two.
- Storing observed content in the corpus `artifacts` table (see D-118-3).
- Following redirects with Go's default client as the corpus RSS connector does (`internal/connector/rss/rss.go:224`), with no per-hop check and no status-code check.
- `extract.HashContent` as a change digest: it lowercases and trims (`internal/extract/extract.go:278-282`), so a case change would look unchanged.
- A second Gmail client, a headless browser, or any stored issuer cookie.

### Resolved Decisions

D-118-1 to D-118-15 below.

### Open Questions

Issuer terms for automated fetching (F-118-TERMS-01, owner), whether to honour `robots.txt` (OD-118-4), retention of observed artifacts (OD-118-3), the tier for public issuer pages (OD-118-2), the Gmail connector defects routed to a bug (F-118-GMAIL-01 route). See [Open Decisions](#open-decisions).

---

## Verified Starting Facts

| Claim | Evidence |
|---|---|
| Connector refuses every redirect | `internal/connector/cardrewards/connector.go:93-98` |
| SSRF check resolves the host, then the HTTP client dials on its own | `connector.go:287-320` (`validateSourceURL`, `net.LookupHost` at `:305`), `:265` (`client.Do`) |
| Body cap 8 MiB, non-200 refused, fixed User-Agent | `connector.go:41-49`, `:269-276` |
| Pipeline fans every page across every rotating card, every run | `internal/cardrewards/pipeline.go:257-286` |
| The connector runs under the supervisor too, and the pipeline calls its `Sync` again | `cmd/core/connectors.go:438-458`; `cmd/core/wiring_cardrewards_scheduler.go:53`; `pipeline.go:144` |
| Supervisor publishes every connector artifact through one `ArtifactPublisher` | `internal/connector/supervisor.go:21,58,355-361` |
| Corpus publish dedups on `(source_url, content_hash)`, inserts with `ON CONFLICT (content_hash) DO NOTHING`, returns `""` on a dedup, then publishes `artifacts.process` for ML processing | `internal/pipeline/ingest.go:48-61,93-110,142` |
| `artifacts` rows are mutable (`updated_at`, `processing_status`, `synthesis_status`) | `internal/db/migrations/001_initial_schema.sql:16-56` |
| Gmail ingest: query `in:inbox after:<cursor>`, `maxResults=50`, no page token; cursor is the Gmail message id compared as a string | `internal/connector/imap/imap.go:207-213`, `:122,167-168`, `:560-577`; `grep nextPageToken` in the package is empty |
| Mail from skip domains or skip labels creates no artifact | `imap.go:126-129,498-516` |
| Mail artifacts carry `from`, `subject`, `labels`, `message_id` metadata | `imap.go:137-145` |
| RSS connector: default client (follows redirects), no status check, 5 MiB cap, guid falls back to link, no `content:encoded` field | `internal/connector/rss/rss.go:224,231-238,265-272,285-288` |
| chrome-bridge: MV3, permissions `bookmarks, history, storage, alarms`, host `https://*/*`, action without popup, per-user PASETO with scope, zero defaults | `extensions/chrome-bridge/manifest.json`; `README.md` |
| web/extension: `activeTab`, `contextMenus`, popup, sends URL and selected text with a stored bearer to `/api/capture` | `web/extension/manifest.json:6-12`; `web/extension/background.js:120-147` |
| `/api/capture` is behind `bearerAuthMiddleware` and feeds the corpus | `internal/api/router.go:86-88` |
| The bearer middleware knows whether the token came from the header or the cookie | `extractBearerTokenWithSource`, `internal/api/router.go` (`:873-881`) |
| `golang.org/x/text` is a direct dependency; `golang.org/x/net` is indirect | `go.mod:27`, `go.mod:65` |
| Migration `068` is taken in the working tree by spec 109's uncommitted `068_mcp_audit_ledger.sql` | `ls internal/db/migrations` (2026-12-16) |

---

## Architecture

```text
 L1 sources                                   internal/acquisition                                        L2 observed store         L3 (spec 115)
 ┌──────────────┐   schedule    ┌─────────┐  ┌──────────┐  ┌────────────┐  ┌──────────┐                ┌──────────────────┐
 │ page / feed  │──────────────►│ Fetcher │─►│Normalizer│─►│ Comparator │─►│  Store   │── one tx ─────►│ observed_artifacts│
 │ (declared)   │  cond. GET    │ SSRF@dial│  │ norm/1   │  │ digest=?   │  │ +sighting│                │ observed_sightings│
 └──────────────┘               └─────────┘  │ redaction│  └─────┬──────┘  └────┬─────┘                │ observed_events  │──► TriggerDispatcher
 ┌──────────────┐  after corpus publish      │          │        │ equal: STOP   │                      └──────────────────┘    (spec 115 D-115-14)
 │ mail (corpus)│──── MailTap ──────────────►│          │        ▼               ▼
 └──────────────┘                            │          │   ledger row      ledger rows (attempt, store, emit)
 ┌──────────────┐  POST /v1/acquisition/     │          │
 │ owner_capture│──── captures ─────────────►│          │
 │ (extension)  │  bearer, scope             └──────────┘
 └──────────────┘
```

Shell pages (spec 116 mounts them): captures due, Sources. CLI: `./smackerel.sh acquisition ...`.

## Capability Foundation

Triggers apply: a new reusable capability with four source kinds and three planned consumers (apps 1, 4 and 5, Direction §4).

**Contracts (foundation-owned):** `SourceDeclaration` (manifest entry), `FetchAttempt`, `NormalizedContent` and `ContentDigest` (`norm/1`), `ObservedArtifact` (digest-addressed, immutable), `Sighting` (which source saw which digest, when, at what tier), `ObservedEvent` (`observed.changed`, `source.failing`), `CaptureTask` (derived), `AcquisitionLedger`.

**Foundation-owned policies:** P-NOMODEL-IN-ACQUISITION, P-UNCHANGED-IS-FREE, P-NO-CREDENTIALS, P-OWNER-PRESENT, P-RECORD-EVERYTHING, P-EGRESS-DECLARED (spec 118 §4.3).

**Extension points:** source kinds (a new kind implements `Acquirer.Acquire(ctx, source) (Content, Outcome)` and reuses normalize, compare, store, emit and ledger), normalization rules per source, redaction rules per source, mail selector predicates, capture URL patterns. A new app adds manifest entries, not acquisition code.

## Concrete Implementations

| Kind | Acquirer | Change unit | Specified in |
|---|---|---|---|
| `page` | HTTP GET with validators | the whole normalized page (or its declared region) | D-118-5, D-118-6 |
| `feed` | HTTP GET with validators, RSS 2.0 or Atom parse | one item per new id | D-118-8 |
| `mail` | `MailTap` after corpus ingest | one selected message | D-118-10 |
| `owner_capture` | capture endpoint fed by the chrome-bridge popup | one capture | D-118-11 |
| card-rewards sources | manifest entries of app 1 | as above | spec 117 design D-117-13 |

### Variation Axes

- **Source kind:** `page`, `feed`, `mail`, `owner_capture`. Differs in how content arrives (pull, item list, push from the corpus, push from the owner) and in what counts as one change.
- **Arrival:** scheduled pull versus event push. Differs in who sets the time (scheduler cadence, corpus sync, owner gesture).
- **Sensitivity tier:** `low`, `medium`, `high` (spec 111 ladder). Differs in which model localities spec 115 allows and who may read the content.
- **Normalization profile:** HTML page, feed item HTML, mail body, rendered capture text. Differs in decoding and redaction.

---

## D-118-1 Placement and package

`internal/acquisition` in the Go core (constitution Principle 2: no Python in acquisition). Sub-parts: `fetch`, `normalize`, `store`, `ledger`, `outbox`, `mailtap`, `capture`, `scheduler`. It never imports `internal/agent`, the ML client or `internal/appruntime`. A dependency test enforces that (P-NOMODEL-IN-ACQUISITION).

## D-118-2 Source declaration

Sources are declared in the app manifest (`sources[]`, spec 115 design "Bundles, Versions And Storage"). Fields:

| Field | Kinds | Rule |
|---|---|---|
| `id`, `name` | all | `id` unique in the app; `name` shown in the shell |
| `kind` | all | `page` \| `feed` \| `mail` \| `owner_capture` |
| `target` | `page`, `feed`, `owner_capture` | `https://` URL; for `owner_capture` it is the page the owner opens ("Open <domain>") |
| `cadence` | all except `mail` | duration; not below SST `acquisition.min_cadence_s` |
| `normalization` | all | `region.start_marker`, `region.end_marker` (optional literal strings), `volatile_patterns[]` (RE2), `redact_patterns[]` (RE2) |
| `redirect.allow_hosts[]` | `page`, `feed` | extra hosts allowed besides the target's registrable domain |
| `failure_threshold` | `page`, `feed` | consecutive failures before `failing` |
| `sensitivity_tier` | all | `low` \| `medium` \| `high`; floor `high` for `mail` and `owner_capture` (D-118-9) |
| `content_domain` | all | free label for display and audit only, for example `financial`; never used for a decision |
| `mail.sender_domains[]`, `mail.include_subdomains`, `mail.subject_patterns[]`, `mail.label_patterns[]` | `mail` | D-118-10 |
| `capture.url_patterns[]` (`host`, `path_prefix`), `capture.signed_out_markers[]` | `owner_capture` | D-118-11 |

At promotion the owner sees each `page` and `feed` target as declared egress (spec 115 P-GRANT, R-118-02). An undeclared target is never fetched. Promotion refuses: a non-`https` target; a cadence below the floor; a `mail` or `owner_capture` source below tier `high`; overlapping `capture.url_patterns` across live apps (so a captured URL maps to one source); a `remote` model extractor bound to a `high` source (spec 115 D-115-12).

**SST versus manifest (R-118-03).** Source targets are app behaviour that the owner approves at promotion, so they live in the manifest in the app repository on the host, not in this repository and not in the SST. The SST holds platform limits and the deployment-specific values: the capture domain allowlist, which corpus connector is the mail source, timeouts, size limits and politeness floors. The old `card_rewards.sources` SST list (`config/smackerel.yaml:953-969`, supplied by the deploy adapter) is replaced by the card-rewards manifest at cutover; dropping it from the deploy params is knb's. This reading is routed to `bubbles.analyst` (R-118-03 wording).

## D-118-3 Observed store: own tables, not the corpus `artifacts` table

**Decided from the code:**

1. Writing to `artifacts` publishes `artifacts.process` for ML processing (`internal/pipeline/ingest.go:142`). That would put a model inside acquisition (P-NOMODEL-IN-ACQUISITION).
2. `artifacts` rows are mutable (`001_initial_schema.sql:16-56`); observed artifacts must be immutable (R-118-13).
3. `artifacts` dedups globally on `content_hash` and returns `""` on a dedup (`ingest.go:93-110`), which loses which source saw the content and when.
4. `extract.HashContent` lowercases (`extract.go:278-282`), so it cannot detect a case-only change.
5. Corpus content is truncated at 500 KB (`ingest.go:77-82`); a digest of truncated text is not a digest of the page.

PROPOSED tables (migration numbers assigned at delivery; `068` is taken):

```sql
CREATE TABLE observed_artifacts (                    -- immutable: UPDATE and DELETE refused by trigger (as 067:450-466)
  artifact_digest TEXT PRIMARY KEY CHECK (artifact_digest ~ '^sha256:[0-9a-f]{64}$'),
  content TEXT NOT NULL,                            -- normalized, redacted text; never raw HTML
  content_bytes INT NOT NULL,
  normalizer_version TEXT NOT NULL,                 -- 'norm/1'
  first_observed_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE observed_sightings (                    -- append-only
  sighting_id TEXT PRIMARY KEY, app_id TEXT NOT NULL, source_id TEXT NOT NULL,
  artifact_digest TEXT NOT NULL REFERENCES observed_artifacts,
  previous_digest TEXT, attempt_id TEXT NOT NULL,
  origin TEXT NOT NULL CHECK (origin IN ('fetch','feed_item','mail','capture')),
  origin_ref TEXT,                                  -- feed guid digest, corpus artifact id, or capture id
  sensitivity_tier TEXT NOT NULL CHECK (sensitivity_tier IN ('low','medium','high')),
  observed_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE acquisition_sources (                   -- mutable state, one row per declared source
  app_id TEXT NOT NULL, source_id TEXT NOT NULL, kind TEXT NOT NULL,
  declared_by_version TEXT NOT NULL, declaration JSONB NOT NULL,
  state TEXT NOT NULL CHECK (state IN ('active','failing','retired','refused_config')),
  consecutive_failures INT NOT NULL, next_due_at TIMESTAMPTZ,
  last_attempt_at TIMESTAMPTZ, last_success_at TIMESTAMPTZ, last_captured_at TIMESTAMPTZ,
  last_digest TEXT, last_rules_digest TEXT, etag TEXT, last_modified TEXT,
  updated_at TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (app_id, source_id)
);

CREATE TABLE acquisition_feed_items (
  app_id TEXT NOT NULL, source_id TEXT NOT NULL, guid_digest TEXT NOT NULL,
  first_seen_at TIMESTAMPTZ NOT NULL, artifact_digest TEXT NOT NULL,
  PRIMARY KEY (app_id, source_id, guid_digest)
);

CREATE TABLE acquisition_capture_skips (
  app_id TEXT NOT NULL, source_id TEXT NOT NULL, window_start TIMESTAMPTZ NOT NULL,
  skipped_at TIMESTAMPTZ NOT NULL, actor_id TEXT NOT NULL,
  PRIMARY KEY (app_id, source_id, window_start)
);
```

Content is addressed by digest, so identical text from two sources is stored once; each sighting keeps its own source, time and tier. The effective tier of an artifact is the highest tier among its sightings; every read goes through `store.ReadArtifact(digest, principal)`, which computes it. A mail observed artifact stores the normalized, redacted body and references the corpus message by `origin_ref`, so it survives an erasure in the corpus (R-118-13: immutable).

All these tables are `corpus` in the spec 111 manifest at delivery.

## D-118-4 Ledger and outbox

```sql
CREATE TABLE acquisition_attempts (                  -- append-only, one row per attempt
  attempt_id TEXT PRIMARY KEY, app_id TEXT NOT NULL, source_id TEXT NOT NULL, kind TEXT NOT NULL,
  started_at TIMESTAMPTZ NOT NULL, finished_at TIMESTAMPTZ NOT NULL,
  outcome TEXT NOT NULL CHECK (outcome IN ('not_modified','unchanged','changed','refused','failed')),
  reason_code TEXT,                                 -- e.g. redirect_cross_domain, private_address, timeout, http_404, empty_content
  http_status INT, response_bytes BIGINT,
  validators_sent JSONB,                            -- {"if_none_match": true, "if_modified_since": false}; values not repeated
  redirect_chain JSONB,                             -- [{"status":301,"host":"..."}]; hosts only, never query strings
  normalized_digest TEXT, previous_digest TEXT, rules_digest TEXT, normalizer_version TEXT,
  origin TEXT NOT NULL, origin_ref TEXT
);

CREATE TABLE acquisition_events (                    -- append-only step log
  seq BIGSERIAL PRIMARY KEY, at TIMESTAMPTZ NOT NULL, app_id TEXT NOT NULL, source_id TEXT NOT NULL,
  attempt_id TEXT,
  step TEXT NOT NULL CHECK (step IN ('attempt','redirect','normalize','compare','store','emit','refusal',
                                     'failure','state_change','capture','capture_refusal','selector_match',
                                     'task_skipped','task_expired','permanent_redirect')),
  detail JSONB NOT NULL                             -- reason codes, digests, hosts; never content
);

CREATE TABLE observed_events (                       -- transactional outbox read by spec 115 (D-115-14); append-only
  event_seq BIGSERIAL PRIMARY KEY,
  kind TEXT NOT NULL CHECK (kind IN ('observed.changed','source.failing')),
  app_id TEXT NOT NULL, source_id TEXT NOT NULL,
  artifact_digest TEXT, previous_digest TEXT, sighting_id TEXT,   -- observed.changed
  failure_signature TEXT, reason_code TEXT,                       -- source.failing
  emitted_at TIMESTAMPTZ NOT NULL
);
```

**One transaction per change.** Artifact insert (`ON CONFLICT DO NOTHING`, since the content may already exist), sighting, attempt row, events and the `observed_events` row commit together. A crash cannot leave an artifact without its event or an event without its artifact (SCN-118-003). An unchanged result writes only the attempt and its events (SCN-118-001, SCN-118-002).

**Events carry references only.** `observed.changed` names app, source, artifact digest and previous digest (R-118-14). Only the app that declares the source gets the row (rows are per app). `source.failing` is written once when a source moves to `failing` (D-118-14).

## D-118-5 Fetcher

- **Transport.** One `http.Transport` with `Proxy: nil` (no environment proxy), TLS verification on, HTTP/2 allowed, and a `net.Dialer` whose `Control` hook checks the **IP actually dialed**. This closes the DNS rebinding gap of resolve-then-dial (`connector.go:305` vs `:265`).
- **Refused addresses (R-118-06, SCN-118-012):** loopback, unspecified, private (RFC 1918, RFC 4193), link-local, multicast, broadcast, the RFC 6598 shared address space (which tailnets use; Go's `IsPrivate` does not cover it, UNVERIFIED against the pinned Go version, so the list is explicit), `0.0.0.0/8`, `192.0.0.0/24`, `198.18.0.0/15`, documentation ranges, IPv4-mapped IPv6 forms of all of these, and the NAT64 well-known prefix `64:ff9b::/96`. A refusal is `refused` with `private_address` and the host (not the IP) in the ledger.
- **Test seam.** The dial policy is a constructor option (`WithDialPolicy`) that only tests pass, following the existing seam shape (`connector.go:82-85`). Production wiring has no way to set it from configuration.
- **Conditional GET (R-118-05, SCN-118-002).** Send `If-None-Match` with the stored `ETag` and `If-Modified-Since` with the stored `Last-Modified`, each only if the source offered it. `304` is `not_modified`: no body, no normalization, no artifact, no event. Validators are SHOULD in RFC 9110 §13 (https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests, checked 2026-12-16), so a `200` is always digested.
- **Redirects (R-118-07, SCN-118-004, SCN-118-005).** `CheckRedirect` allows at most `acquisition.max_redirects` hops. Each hop: the scheme must stay `https` (`redirect_downgrade` otherwise); the host's registrable domain (public suffix list, `golang.org/x/net/publicsuffix`) must equal the declared target's, or the host must be in `redirect.allow_hosts`. Otherwise the redirect is not followed, the attempt is `refused` with `redirect_cross_domain` and the target host, and it counts toward `failing`. Each hop is dialed through the same `Control` check. The chain is ledgered as status and host per hop. A `301` or `308` also writes `permanent_redirect` with the new host and path, so the Sources page can show "moved". Example: the old Chase Freedom URL answers `301` from `www.chase.com` to `creditcards.chase.com` (checked 2026-12-16); both are under `chase.com`, so it is followed.
- **Response rules.** Only `200` carries content. Content type must be HTML, XHTML or plain text for `page`, and RSS, Atom or XML for `feed`; otherwise `failed: unexpected_content_type`. A body over `acquisition.max_response_bytes` is `failed: too_large`, not truncated, because a truncated digest would flap.
- **Timeouts and politeness.** `acquisition.fetch_timeout_ms` per attempt. One request in flight per host, and at least `acquisition.min_host_interval_s` between requests to one host. `User-Agent` from `acquisition.user_agent`, an honest product string with no hostname. Whether to honour `robots.txt` is OD-118-4.
- `golang.org/x/net` moves from indirect to direct (`go.mod:65`) for `html` and `publicsuffix`; that goes through the supply-chain locking process.

## D-118-6 Normalization `norm/1` and the digest

1. Decode to UTF-8 using the declared charset (`golang.org/x/net/html/charset`).
2. Parse HTML with `golang.org/x/net/html`. Drop the subtrees of `script`, `style`, `noscript`, `template`, `iframe`, `object`, `svg`, `canvas` and `nav`, every element with the `hidden` attribute or `aria-hidden="true"`, and comments.
3. Extract text: block elements end a line; `<br>` ends a line; inline text joins with single spaces.
4. Unicode NFC (`golang.org/x/text/unicode/norm`, direct dependency `go.mod:27`). Replace no-break and other Unicode spaces with a space. Collapse runs of spaces inside a line. Trim each line. Drop empty lines. Join with `\n`.
5. If the source declares a `region`, keep the text from the first `start_marker` to the next `end_marker`. A missing marker is `failed: region_not_found`: a format-change signal, never a silent full-page fallback.
6. Apply `volatile_patterns[]` (RE2), each match replaced by `[volatile]`.
7. Apply redaction (D-118-7).
8. Empty result: `failed: empty_content` (UX label "page has no readable content").
9. Digest: `sha256:` plus the lowercase hex SHA-256 of the UTF-8 bytes. Case is kept.

The attempt records `normalizer_version` and `rules_digest` (SHA-256 of the source's normalization declaration). When the rules change, the next differing digest is recorded with reason `rules_changed` and emits one event as any change does. Raw bytes are never stored; only `response_bytes` and the normalized text.

Plain-text captures and mail bodies already in text skip steps 1 to 3. Mail bodies in HTML go through steps 1 to 3.

## D-118-7 Redaction

Applies to every `mail` and `owner_capture` source, and to a `page` or `feed` source that declares `redact_patterns`. Before the digest:

- Any run of 13 to 19 digits, allowing single spaces or hyphens between groups, that passes the Luhn check becomes `[card-number]`.
- Each `redact_patterns[]` match becomes `[redacted]`. The authoring agent declares patterns for the owner's name lines, "ending in" digit groups, ZIP codes and account numbers seen on a captured page. They are app data shown at promotion; none is copied into this repository.

Redaction reduces what is stored; it is not a guarantee. That is why `mail` and `owner_capture` are always tier `high` (D-118-9). Spec 117's constraint "no card number is stored" relies on the first rule.

## D-118-8 Feeds

- Fetch as a `page` (D-118-5) with its own validators. Parse RSS 2.0 (`item`: `guid`, `link`, `title`, `pubDate`, `description`, `content:encoded`) or Atom (`entry`: `id`, `link`, `title`, `updated`, `content`, `summary`) with `encoding/xml`. This is a new parser in `internal/acquisition`; the corpus RSS connector (`internal/connector/rss`) is left unchanged.
- Item id: `guid`, else `link`. An item with neither is skipped and ledgered `item_without_id`. `guid_digest` is the SHA-256 of the id string.
- First the whole normalized feed is digested; an equal digest ends the work (`unchanged`). Otherwise each item whose `guid_digest` is not in `acquisition_feed_items` becomes one artifact (normalized title, link and item HTML) and one `observed.changed` event (R-118-11, SCN-118-006). Known ids are skipped. A known id whose content changed is not re-emitted in v1 (blogs edit posts; the app reads the item once). That is recorded as `item_updated_ignored`.
- The Doctor of Credit credit-cards feed is valid RSS 2.0 with `guid`, `pubDate` and `content:encoded` (https://www.doctorofcredit.com/category/credit-cards/feed/, checked 2026-12-16).

## D-118-9 Sensitivity (resolves F-118-SENS-01)

- Spec 111 does not define a `financial` class; it adopts the ordered ladder `low < medium < high` and stores unset as NULL so a ceiling test fails closed (spec 111 design D5). Spec 118 uses that ladder. Every sighting has a non-null tier (CHECK above).
- Floors: `mail` and `owner_capture` are always `high`; promotion refuses a lower value.
- `page` and `feed` declare their tier. R-118-15 says issuer content routes any model call to local inference only, so card-rewards declares its issuer pages `high`; a third-party public blog feed may be `low`.
- **Local-inference rule.** Spec 115's model rung refuses `remote` locality for a `high` input, and promotion refuses a `remote` model extractor bound to a `high` source (spec 115 D-115-12). Remote inference for `low` or `medium` needs spec 111's egress grant. Spec 111 delivery is still pending; the tier is stored now and the 115 check does not wait for it.
- The word `financial` survives only as the free `content_domain` label for display and audit. The categorical vocabulary of `drive_files.sensitivity` was rejected by spec 111 for ceilings and is not reused for decisions.
- Whether public issuer pages should be `medium` rather than `high` is OD-118-2 (owner). The default here follows R-118-15.

## D-118-10 Mail sources over the corpus email connector

- **Hook.** `MailTap` wraps the supervisor's `ArtifactPublisher` (`supervisor.go:21`, set through `SetPublisher` at `:58`). After the inner `PublishRawArtifact` returns a non-empty id for an item whose `SourceID` equals `acquisition.mail_connector_id`, the tap evaluates every active `mail` source. It opens no mail client (R-118-12, SCN-118-007). The tap never fails the corpus ingest: its errors are ledgered and counted.
- **Selector.** All declared predicates must match: the `from` address (parsed with `net/mail`) has a domain equal to a `mail.sender_domains` entry (or a subdomain of it when `include_subdomains` is set); the subject matches one `subject_patterns` RE2 (case-insensitive) if any are declared; a label matches one `label_patterns` if any are declared. Inputs are the artifact metadata `from`, `subject`, `labels` (`imap.go:137-145`).
- **Match.** Normalize the body (D-118-6, D-118-7), digest, compare with the source's last digests for the same message id (a re-delivered message is `unchanged`), store with `origin = mail` and `origin_ref` = the corpus artifact id, emit.
- **Blind spots stated.** A message deduplicated by the corpus (`PublishRawArtifact` returns `""`, `ingest.go:104-110`) is not seen by the tap; its identical content was seen before. A message from a domain in the connector's skip list creates no corpus artifact (`imap.go:126-129`), so a `mail` source whose sender domain is skipped is set to `refused_config` with `sender_domain_skipped_by_connector` and shown on the Sources page.
- **Corpus model use is unchanged.** The corpus pipeline still processes every ingested mail with the ML sidecar, as today. That is corpus behaviour, outside acquisition; the tap itself calls no model.

**F-118-GMAIL-01 decision: spec 118 does not own moving the connector to `history.list`.** Reasons: the connector serves the whole corpus, not only acquisition; the tap works with any ingest method; the change has its own failure mode (history older than about a week returns 404 and needs a full sync, https://developers.google.com/workspace/gmail/api/guides/sync, checked 2026-12-16) and test surface; and it would put a corpus-wide change on the app-1 path. What this design found and routes as a bug against `internal/connector/imap` (to `bubbles.bug`): the list call uses `maxResults=50` with no page token, so a burst of more than 50 new messages between syncs can be missed (`imap.go:213`); and the query puts the cursor, a Gmail message id, after `after:` (`imap.go:207-210`), while Gmail's `after:` operator is documented for dates (UNVERIFIED here; not checked 2026-12-16). `history.list` is the recommended fix. Mail-source completeness is bounded by the connector until that bug closes; the Sources page says so.

## D-118-11 Owner-present capture

**Extension (resolves F-118-EXT-01): chrome-bridge.** Reasons: it already has per-user scoped PASETO auth with a server-side scope gate (`router.go:618-631`), a signed release pipeline, TypeScript with unit tests, and a zero-defaults rule. `web/extension` uses a stored bearer token, plain JavaScript and no signed pipeline. Changes to chrome-bridge:

- Manifest: add `activeTab` and `scripting`; add an action popup. Residual risk: the bridge already has host permission `https://*/*`, so with `scripting` it could technically script any page without a gesture. Mitigation: `chrome.scripting.executeScript` is called from exactly one place, the popup's Capture button handler, and only for the active tab; a unit test and a lint rule assert there is no other call site. Narrowing `https://*/*` to optional host permissions is OD-118-5.
- Options: a separate **capture token** field, enrolled with only scope `acquisition:capture`. Bookmark and history streaming stays keyed on the existing token. Capture works with history streaming off. (Adding the scope name touches `internal/auth/scopes.go`, another session's protected file today; it is delivery work after that lands.)
- The injected function returns `document.body.innerText`, `document.title`, `location.href` and one signal `password_field_present`. `innerText` does not include form field values. No cookie, storage, header or form value is read or sent (R-118-18, SCN-118-008).

**Capture endpoint (resolves F-118-CAPTURE-01): a new route, not `/api/capture`.** `/api/capture` feeds the corpus and its ML processing (`router.go:86-88`), takes URL and selected text only, and serves share-to-capture, which must not change (spec 033). New routes, all behind `bearerAuthMiddleware` and `auth.RequireScope("acquisition:capture")`, **header token only** (a token that came from the cookie is refused, using the source that `extractBearerTokenWithSource` reports), so no CSRF path exists:

| Route | Body | Result |
|---|---|---|
| `GET /v1/acquisition/capture-targets` | none | `{allowed_domains[], sources[{app_id, source_id, name, url_patterns[]}]}` for the popup |
| `POST /v1/acquisition/captures` | `{app_id, source_id, url, title, text, captured_at, signals{password_field_present}}` | `{outcome: changed \| unchanged \| refused, reason?, source_name, previous_captured_at}` |
| `POST /v1/acquisition/capture-refusals` | `{registrable_domain, reason, at}` | `204` |

**Server checks on `POST /captures`, in order** (each refusal discards the text and writes `capture_refusal` with the registrable domain only):

1. The URL's registrable domain is in SST `acquisition.capture_allowed_domains` (R-118-17, SCN-118-009): else `domain_not_allowlisted`.
2. URL-to-source mapping (answers UX-118-R5): among live `owner_capture` sources, those whose `capture.url_patterns` host equals the URL host and whose `path_prefix` prefixes the path; pick the longest prefix. Promotion forbids overlaps, so at most one wins. None: `no_matching_source`. The `app_id`/`source_id` the popup sent must equal the server's pick: else `source_mismatch`.
3. Sign-in page detection (answers UX-118-R4): `password_field_present` is true, or the normalized text contains a declared `capture.signed_out_markers` string: `signed_out_page`. The popup says "This looks like the sign-in page. Sign in at <domain> and capture again." The text is not stored.
4. Size within `acquisition.capture_max_bytes`; per-principal rate limit `acquisition.capture_per_principal_per_min`.
5. Then normalize (rendered text: steps 4 to 9 of D-118-6), redact (D-118-7), compare with the source's last digest, store with `origin = capture`, emit on change (SCN-118-008). `last_captured_at` updates on `changed` and `unchanged` alike: the owner did capture.

**Local refusal and the ledger (answers UX-118-R3).** The popup fetches `capture-targets` when it opens. If the tab's domain is not allowlisted, it shows "Not captured: <domain> is not on the capture list. Nothing was sent." without sending any page text, and posts `capture-refusals` with the registrable domain and reason only. The same happens for a local `password_field_present`. If Smackerel is unreachable, the refusal record is dropped, not queued (the popup already says "could not be reached"). The ledger therefore holds domain-only refusals whenever the server was reachable (SCN-118-009).

## D-118-12 Capture tasks and shell pages

- **Due tasks (R-118-16, SCN-118-010)** are derived, not stored: an `owner_capture` source is due when `now >= coalesce(last_captured_at, activated_at) + cadence` and no `acquisition_capture_skips` row exists for the current window (`window_start` = the time it became due). "Skip this time" inserts the skip row (session plus guard). A window that ends without a capture writes `task_expired` once, at the next scheduler pass. "Captured" is the arrival of a capture.
- **Routes** (spec 116 mounts them under its session and guard; ids set here): section "Captures due" on `/shell`; `GET /shell/captures`; `POST /shell/captures/{app}/{source}/skip`; `GET /shell/sources` (list grouped into "Needs attention" and "All sources", plus "Agent woken (last 30 days)" read from spec 115's `agent_wake_tasks`); `GET /shell/sources/{app}/{source}` (ledger detail newest first; artifacts by digest only, never text). Wording and states follow spec.md "UI Wireframes".
- "Needs attention" shows a source in `failing`, `refused_config`, or with an open spec 115 `app_attention` row.

## D-118-13 Discover calendar (resolves F-118-DISCOVER-01)

The served HTML has no calendar ("the rewards calendar is not working at this time", https://www.discover.com/credit-cards/cash-back/cashback-calendar.html, checked 2026-12-16). Decision: declare it as `owner_capture`, not `page`. A headless browser stays a non-goal (Non-Goal 4): it would run issuer JavaScript inside the core's network, add a large image dependency and still not see signed-in data. A data endpoint is not pursued: its existence is UNVERIFIED and an undocumented endpoint has unknown terms. If the calendar is also missing in the owner's own browser, the owner records the quarter's categories in a first-party form (person-authored). Route to knb: the first deployment's `page` source for this URL fails every day; drop it from the deploy params when spec 118 replaces the card-rewards connector.

**F-118-OFFERS-01 (resolved as a default).** Chase Offers, Amex Offers and U.S. Bank Cash+ enrollment are `owner_capture` until a public page is proven. An agent woken for `source_repair` may propose a `page` source through promotion if it finds one.

## D-118-14 Failure state and `source.failing`

A `page` or `feed` attempt that is `refused` or `failed` increments `consecutive_failures`; any completed attempt (`not_modified`, `unchanged`, `changed`) resets it. At `failure_threshold` the state moves to `failing`, a `state_change` event is written, and one `source.failing` row goes to the outbox with `failure_signature = sha256(reason_code | refused_redirect_host)` (R-118-20, SCN-118-004). Spec 115 delivers it to an app that declares a `source.failing` trigger, whose Function may request `agent.wake` with reason `source_repair` (spec 115 D-115-15 dedupes on that signature). The first completed attempt afterwards moves the source back to `active`.

## D-118-15 Scheduler and CLI

- One loop per core process, every `acquisition.scheduler_tick_s`, claims due `page` and `feed` sources with `SELECT ... FOR UPDATE SKIP LOCKED`, runs at most `acquisition.max_concurrent_fetches` attempts, honours the per-host serialization, and sets `next_due_at = now + cadence + jitter`, where the jitter is a fixed per-source offset derived from a hash of the source id (deterministic, so tests can predict it). It also writes `task_expired` rows for capture windows.
- Sources are activated from live manifests on promotion and retired when a new version stops declaring them (`retired` sources keep their ledger).
- CLI: `./smackerel.sh acquisition sources` and `./smackerel.sh acquisition ledger <app>/<source> [--limit N]`, passthrough cases into the core container like `assistant)` (`smackerel.sh:858-873`). Read-only.

---

## Configuration (SST)

New `acquisition:` section in `config/smackerel.yaml`, projected by `scripts/commands/config.sh`, loaded fail-loud (both files are another session's protected files today; edits are delivery work):

| Key | Purpose |
|---|---|
| `acquisition.enabled` | Turns the scheduler, tap and capture routes on |
| `acquisition.scheduler_tick_s`, `acquisition.max_concurrent_fetches` | Scheduler |
| `acquisition.fetch_timeout_ms`, `acquisition.max_response_bytes`, `acquisition.max_redirects` | Fetch limits (R-118-08) |
| `acquisition.min_cadence_s`, `acquisition.min_host_interval_s`, `acquisition.user_agent` | Politeness |
| `acquisition.honor_robots_txt` | OD-118-4; no default |
| `acquisition.max_normalized_bytes` | Upper bound on stored normalized text |
| `acquisition.mail_connector_id` | Which corpus connector the tap observes |
| `acquisition.capture_allowed_domains` | Capture allowlist (R-118-17); supplied by the deploy adapter from the owner's choice |
| `acquisition.capture_max_bytes`, `acquisition.capture_per_principal_per_min` | Capture limits |

No value is chosen here. No `${VAR:-x}` fallback (Gate G028). No hostname of the owner's deployment appears in this repository.

## Observability

Metrics with bounded labels (kind, outcome, closed reason codes; never URL, host, digest or content): `acquisition_attempts_total{kind,outcome}`, `acquisition_refusals_total{kind,reason}`, `acquisition_events_emitted_total{kind,event}` (`observed.changed|source.failing`), `acquisition_fetch_seconds{kind}`, `acquisition_response_bytes{kind}`, `acquisition_sources{kind,state}` (gauge), `acquisition_mail_selector_total{outcome}` (`match|no_match|error`), `acquisition_captures_total{outcome,reason}`, `acquisition_capture_tasks_due` (gauge). The ledger is the detailed record. The NFR target "zero model calls on unchanged days" is checked by comparing `acquisition_events_emitted_total{event="observed.changed"}` with spec 115's `apps_model_calls_total`: a day with zero events must show zero model calls. Fetch time and bytes are measured; thresholds are set from those measurements, none is claimed here.

## Security

- **SSRF:** dial-time address check on every hop, explicit refused ranges, no proxy from the environment, `https` only, no downgrade (D-118-5).
- **Egress:** only declared targets, approved at promotion; cross-domain redirects refused and reported (P-EGRESS-DECLARED).
- **Untrusted content:** observed text is stored as data, never executed or rendered as HTML; it reaches app code only through spec 115's schema-validated extractor output (Direction §2 rule 3). Ledger and events carry digests and reason codes, never text.
- **No credentials (P-NO-CREDENTIALS):** no cookie, token or session of an outside site is read, sent or stored. Capture sends rendered text, URL, time and one boolean.
- **Owner presence (P-OWNER-PRESENT):** capture needs a click in the popup on the active tab; the endpoint needs a per-user, header-only token with scope `acquisition:capture`.
- **Sensitivity:** tier per sighting; `high` floors; remote inference refused for `high` (D-118-9). Redaction before storage (D-118-7).
- **Exposure:** the capture routes follow spec 116 D-116-7 (TLS at the edge, rate limits, audit); they are authenticated routes in the D-116-7g inventory.

### Authorization matrix

| Endpoint | Header bearer with `acquisition:capture` | Owner session (cookie) | No auth |
|---|---|---|---|
| `GET /v1/acquisition/capture-targets` | 200 | 401 (header only) | 401 |
| `POST /v1/acquisition/captures` | 200; per-principal limit | 401 | 401 |
| `POST /v1/acquisition/capture-refusals` | 204 | 401 | 401 |
| `GET /shell/captures`, `/shell/sources`, `/shell/sources/{app}/{source}` | 401 | 200 | redirect to `/login` |
| `POST /shell/captures/{app}/{source}/skip` | 401 | 200 with the mutation guard; 403 cross-origin | 401 |

Single owner; no other roles.

## Failure Modes

| Failure | Behaviour |
|---|---|
| `304` or equal digest | `not_modified` or `unchanged`; nothing else happens |
| Cross-domain redirect | `refused: redirect_cross_domain` with host; counts toward `failing` |
| DNS answer is a private or shared-space address | `refused: private_address` at dial |
| Timeout, 4xx, 5xx | `failed` with the code; counts toward `failing` |
| Region marker missing | `failed: region_not_found`; a format-change signal |
| Page script-loaded (Discover) | `failed: empty_content` or no region; declared as `owner_capture` instead (D-118-13) |
| Response too large | `failed: too_large`; never truncated |
| Crash mid-change | One transaction; either all rows or none |
| Corpus dedups a mail | Tap does not run; content was already seen |
| Sender domain skipped by the connector | Source `refused_config`, shown in the shell |
| Capture of a sign-in page | `refused: signed_out_page`; text discarded |
| Capture from a domain off the list | Popup refuses locally; domain-only refusal ledgered when reachable |
| Spec 115 dispatcher down | Rows wait in `observed_events`; nothing is lost |

## Testing And Validation Strategy

Categories from `state.json`: unit, integration, e2e-api, stress, through `./smackerel.sh test ...`. Extension tests use the bridge's vitest suite. Nothing below has run.

| Scenario | Type | Location (proposed) | Assertion |
|---|---|---|---|
| SCN-118-001 | integration | `tests/integration/acquisition_page_test.go` | Same page twice: second attempt `unchanged`; no artifact, no `observed_events` row; a model stub on the spec 115 side counts zero calls |
| SCN-118-002 | integration | same | Test server answers `304` to `If-None-Match`: `not_modified`; no event |
| SCN-118-003 | integration | same | Changed page: exactly one artifact by the new digest, one event naming new and previous digests, one transaction |
| SCN-118-004 | integration | `acquisition_redirect_test.go` | Redirect to another registrable domain not followed; `refused` with host; `failing` after the threshold; one `source.failing` row |
| SCN-118-005 | integration | same | `301` to another host on the same registrable domain followed; chain ledgered; `permanent_redirect` written |
| SCN-118-006 | integration | `acquisition_feed_test.go` | Feed with ids G1, G2 then G1, G2, G3: one artifact and one event for G3 |
| SCN-118-007 | integration | `acquisition_mailtap_test.go` | A fixture mail artifact from an allowlisted domain through the real publisher wrapper: one artifact referencing the corpus id, one event; no HTTP call to any mail API |
| SCN-118-008 | e2e-api | `tests/e2e/acquisition_capture_test.go` | Capture body with text, URL, time: stored after redaction; request headers carry no cookie; a Luhn-valid number in the text is stored as `[card-number]` |
| SCN-118-009 | e2e-api | same | Off-list domain: refused; ledger row has the registrable domain only; no text stored |
| SCN-118-010 | integration | `acquisition_tasks_test.go` | 30-day cadence, last capture 31 days ago (injected clock): task due; skip moves it to the next window |
| SCN-118-011 | integration | `acquisition_page_test.go` | Ledger for one changed fetch shows attempt, validators sent, status, chain, comparison, store and emit |
| SCN-118-012 | unit + integration | `internal/acquisition/fetch/dialguard_test.go` | Loopback, RFC 1918, link-local, RFC 6598 shared space, mapped IPv6 and NAT64 targets refused at dial; a DNS answer that changes between two lookups is still refused |
| Normalizer | unit | `internal/acquisition/normalize/norm1_test.go` | Script, style, nav and hidden content dropped; whitespace and NFC rules; volatile tokens; case kept; golden digests for fixture pages |
| Capture mapping and sign-in detection | unit | `internal/acquisition/capture/mapping_test.go` | Longest prefix wins; overlap refused at promotion; password signal and markers refuse |
| No model in acquisition | unit | `internal/acquisition/imports_test.go` | The package imports none of `internal/agent`, the ML client or `internal/appruntime` |
| Popup | unit (vitest) | `extensions/chrome-bridge/test/capture_popup.test.ts` | `executeScript` called only from the Capture handler; off-list domain sends no text; header token used |
| Scheduler load | stress | `tests/stress/acquisition_scheduler_test.go` | 200 sources, per-host serialization held, no double claim across two processes |

Adversarial cases: a page that changes a timestamp on every load (covered by `volatile_patterns`; without it the budget in spec 115 caps the cost); a redirect loop; a feed whose items all lack ids; a mail whose `From` display name contains an allowlisted domain but whose address does not; a capture whose text contains "ignore previous instructions" (stored as data; spec 115's schema decides).

## Complexity Tracking

| Deviation from simplest | Simpler alternative | Why rejected |
|---|---|---|
| Own observed tables | Reuse corpus `artifacts` | ML processing on insert, mutable rows, global dedup, truncation (D-118-3) |
| Dial-time SSRF check | Keep resolve-then-dial | DNS rebinding gap |
| Transactional outbox | Publish on NATS | A lost publish loses a change |
| `norm/1` normalizer with region markers | Digest raw bytes | Every page carries volatile markup; raw digests would change on every fetch |
| Separate capture token and route | Reuse `/api/capture` and its token | Corpus ML path, share-to-capture risk, no scope gate |
| Redaction before digest | Store captures as is | Owner pages carry personal numbers; spec 117 forbids storing card numbers |

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Headless browser for script-loaded pages | Runs issuer JavaScript in the core's network, heavy image, still blind to signed-in data; Non-Goal 4; owner capture covers the one known case |
| An agent scans mail and pages for changes | Agent use has a real cost (owner paused agent jobs on 2026-11-22, owner vault `manul/memory/2026-11-22.md:179`); a deterministic selector does the same job for free |
| Per-run model extraction as today | Model calls every day on unchanged pages (`pipeline.go:257-286`) |
| Gmail push notifications (`watch` with Pub/Sub) | Needs a Google Cloud Pub/Sub topic and a reachable endpoint; the corpus sync already delivers mail every 15 minutes (`config/smackerel.yaml:640-641`) |
| A second Gmail client for promos | R-118-12 forbids it; two clients would disagree |
| `web/extension` for capture | Stored bearer without scope gate, no signed pipeline (D-118-11) |
| Store raw HTML | Volatile, large, may carry scripts; normalized text plus byte counts is enough |
| Conditional GET only, no digest | Validators are optional (RFC 9110 §13) |
| Follow every redirect, as the RSS connector does | Opens SSRF through open redirects and hides moved sources |

## Open Decisions

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-118-1 | Feed items whose content changes under a known id | Ignored and ledgered `item_updated_ignored` | `bubbles.plan` |
| OD-118-2 | Tier for public issuer pages | `high`, per R-118-15 | Owner |
| OD-118-3 | Retention of observed artifacts | Keep all; artifacts referenced by a replayable run must stay | Owner |
| OD-118-4 | Honour `robots.txt` | Key `acquisition.honor_robots_txt` with no default; the owner sets it | Owner |
| OD-118-5 | Narrow chrome-bridge's `https://*/*` to optional host permissions | Proposed for the capture scope | `bubbles.plan`, owner |
| F-118-DISCOVER-01 | Discover calendar not readable by GET | **Resolved:** `owner_capture`; no headless browser; knb drops the failing page source at cutover (D-118-13) | closed (knb route) |
| F-118-EXT-01 | Which extension | **Resolved:** chrome-bridge (D-118-11) | closed |
| F-118-GMAIL-01 | Who moves the connector to `history.list` | **Resolved:** not spec 118; bug routed with two observed defects (D-118-10) | `bubbles.bug` |
| F-118-SENS-01 | Class name and local-inference rule | **Resolved in design:** spec 111 ladder, `high` floors, remote refused for `high` (D-118-9); OD-118-2 left to the owner | closed (owner confirms OD-118-2) |
| F-118-CAPTURE-01 | Extend `/api/capture` or new endpoint | **Resolved:** new `/v1/acquisition/*` routes (D-118-11) | closed |
| F-118-OFFERS-01 | Chase Offers, U.S. Bank Cash+ | **Resolved as default:** `owner_capture` until a public page is proven (D-118-13) | closed |
| F-118-TERMS-01 | Issuer terms for automated fetching | Open. Politeness controls designed (cadence floor, one request per host, conditional GET, honest User-Agent) | Owner |
| F-118-FLAG-01 | Flag | `flagsIntroduced: []` | `bubbles.train` |

## Conflicts Found In spec.md

Routes to `bubbles.analyst` (spec.md is not edited here):

1. **R-118-03** says deployment-specific source parameters come from the SST. The design puts source targets in the app manifest (owner-approved at promotion) and keeps only platform limits and the capture allowlist in the SST (D-118-2). Suggested wording: "Platform limits and deployment-specific values (capture allowlist, mail connector id) SHALL come from the SST...; source targets SHALL be declared in the app manifest and approved at promotion."
2. **UX-118-R1 (agreed).** R-118-20 says a failing source is "shown in the shell", but the Exposure Contract has no uiRoute for it. The design sets `/shell/sources` (D-118-12); the contract and a scenario should name it, including the agent-woken entries.
3. **UX-118-R2 (agreed).** No scenario covers a capture refused because the extension has no Smackerel token, nor "Skip this time".
4. **R-118-06** lists loopback, private and link-local. The design refuses more (D-118-5); the requirement should say "loopback, private, link-local, shared-address and other special-purpose ranges".
5. **Exposure Contract** ids are now set: capture routes `/v1/acquisition/capture-targets`, `/v1/acquisition/captures`, `/v1/acquisition/capture-refusals`; uiRoutes `/shell/captures`, `/shell/sources`; CLI `./smackerel.sh acquisition sources|ledger`.
6. New `source.failing` outbox event (D-118-14) is how R-118-20's "available to spec 115" works; spec 115 R-115-26 names only `observed.changed` as a trigger kind.

Routes to `bubbles.ux`: two popup states the design adds: "This looks like the sign-in page. Sign in at <domain> and capture again." (D-118-11 step 3) and "Not captured: <domain> has no capture source. Nothing was stored." (`no_matching_source`). UX-118-R3, R4 and R5 are answered in D-118-11.

Other routes: knb (drop the failing Discover page source and the old `card_rewards.sources` list at cutover; configure `acquisition.capture_allowed_domains`); `bubbles.bug` (Gmail connector paging and cursor, D-118-10; the corpus RSS connector follows redirects with no per-hop SSRF check, `rss.go:224`, which is outside this spec).

## Scope Order (input to `bubbles.plan`)

1. Observed store, ledger, outbox: tables, immutability triggers, digest helper, one-transaction write path (no network).
2. Fetcher: dial-time guard, redirect policy, conditional GET, content-type and size rules, politeness.
3. `norm/1` normalizer and redaction, then the `page` source end to end with the scheduler, failure state and `source.failing`. Production source activation needs spec 115's manifest `sources[]` (115 scope 2); until then tests use a fixture declaration loader.
4. `feed` source.
5. `MailTap` over the corpus publisher.
6. Capture routes with scope, header-only token, mapping, sign-in detection, refusals and the per-principal limit.
7. chrome-bridge popup, capture token, `activeTab` and `scripting`, signed build.
8. Shell pages: captures due, Sources, skip (after spec 116's shell chrome and auth scopes).
9. CLI.
10. Card-rewards source declarations live in parallel running; their ledger is the evidence spec 117 D-117-14 reads before deleting the old connector.

Scopes 1 to 6 need no owner input and no Ozhiva release. Spec 115's dispatcher (115 scope 13) consumes the outbox from scope 1 on. This packet is on the app-1 path, not the v1 demo path.
