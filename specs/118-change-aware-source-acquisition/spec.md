# Feature: 118 Change-Aware Source Acquisition

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L1 sources, L2 observed store), §4 app 1, "Owner decisions 2026-12-16" item 2
**Date:** 2026-12-16

---

## 1. Problem Statement

Apps need outside content: issuer pages, blog feeds, promo mail, and pages only the owner can see while signed in. Today the only path is the card-rewards connector. It fetches every configured page every day, has no notion of "changed", and hands every page to a model for every rotating card. A page that has not changed still costs model calls. A source that moved to a new URL fails silently.

The owner asked for the best design that keeps model and agent use to a minimum (owner decision 2, 2026-12-16, quoted in Direction.md "Owner decisions 2026-12-16"). This spec is the L1-to-L2 half of that design: fetch deterministically, detect change, and store only changed content as observed artifacts. Spec 115 owns the L3 half: the extraction ladder, its cache, the `observed.changed` trigger and the bounded `agent.wake` contract.

### 1.1 What exists today

| Claim | Source |
|---|---|
| The card-rewards connector is fetch-only. It keeps verbatim page text, has an SSRF guard and a per-source timeout, and refuses every redirect. | `internal/connector/cardrewards/connector.go:88-101`, `:140-215`, `:251-320` |
| Sources come from the SST key `card_rewards.sources`. | `config/smackerel.yaml:953-969` |
| The daily refresh is connector sync, then extract, then reconcile, then lifecycle. It fans every fetched page out across every rotating catalog card on every run. No content digest and no change detection exist in the path. | `internal/cardrewards/pipeline.go:132-208`, `:257-286` |
| Extraction is a schema-bound model call through the ML sidecar with a strict JSON Schema and an echo check. It extracts rotating categories only, not offers. | `internal/cardrewards/extract.go:54-74`, `:190-197` |
| Offers are written only by import and the manual UI. No card-rewards code reads email. | `internal/cardrewards/types.go:73-92`; `grep -i 'gmail\|imap\|email'` over non-test files in `internal/cardrewards` and `internal/connector/cardrewards` returns no match (checked 2026-12-16) |
| The corpus already ingests Gmail through the Gmail REST API (`messages.list?q=...`, then `messages.get?format=full`) with a cursor, every 15 minutes. | `internal/connector/imap/imap.go:202-245`, `config/smackerel.yaml:640-641` |
| The chrome-bridge extension (spec 058) is MV3 with permissions bookmarks, history, storage and alarms, and host permission `https://*/*`. | `extensions/chrome-bridge/manifest.json` |
| The capture extension sends only the URL and selected text to `POST /api/capture`. Neither extension sends the rendered content of a signed-in page today. | `web/extension/manifest.json` (activeTab, contextMenus), `web/extension/background.js:120-147` |
| On the first deployment, card rewards is enabled with three sources: the Discover cashback calendar page, the Chase Freedom Flex page and the Doctor of Credit credit-cards category page. | deploy adapter params (knb), checked 2026-12-16 |

### 1.2 Source inventory (what each source exposes)

| Source | What it exposes | Deterministic reach | Evidence |
|---|---|---|---|
| Chase Freedom Flex page | The quarterly 5% calendar as plain text in the HTML: previous, current and next quarter, categories, "Activate starting <date>". | Plain GET, parseable by a deterministic parser. | https://creditcards.chase.com/cash-back-credit-cards/freedom/flex (checked 2026-12-16) |
| Old Chase Freedom URL | Returns 301 to the host above. The current connector refuses every redirect, so a source set to this URL fails. | Needs a declared redirect rule. | https://www.chase.com/personal/credit-cards/freedom/freedomfive (checked 2026-12-16); `connector.go:96-98` |
| Chase activation form | A public form asking for last name, last 4 digits and ZIP code, with no sign-in. It shows the activation quarter's categories and deadline in plain text. Submission was not tested. | Plain GET for the text. Submitting is out of scope (spec 117 Non-Goals). | https://www.chasebonus.com/ (checked 2026-12-16) |
| Discover cashback calendar | The served HTML does not contain the calendar ("the rewards calendar is not working at this time"). Content is script-loaded or broken. | **Not reachable by plain GET.** Whether a data endpoint exists: UNVERIFIED. | https://www.discover.com/credit-cards/cash-back/cashback-calendar.html (checked 2026-12-16) |
| Doctor of Credit credit-cards feed | Valid RSS 2.0. Items carry guid, pubDate and content:encoded. A third-party blog: discovery and corroboration, not issuer authority. | Feed poll, diff by guid. | https://www.doctorofcredit.com/category/credit-cards/feed/ (checked 2026-12-16) |
| Amex Offers | Logged-out visitors see a few featured offers. The full list and "Add to Card" need log-in. PARTLY VERIFIED (from a page summary, not verbatim). | Only by owner capture. | https://www.americanexpress.com/en-us/benefits/offers/ (checked 2026-12-16) |
| Chase Offers | Both tried URLs returned 404. Whether they need sign-in: UNVERIFIED. | Unknown; owner capture assumed until proven. | checked 2026-12-16 |
| U.S. Bank Cash+ | "Cardmember must enroll each quarter into categories of their choice." How (site, app, sign-in): UNVERIFIED. | Product page by plain GET; enrollment state only by owner capture. | https://www.usbank.com/credit-cards/cash-plus-visa-signature-credit-card.html (checked 2026-12-16) |
| Issuer promo mail | In one 11-day sample, about 201 messages matched issuer names. The 40 sampled were mostly transaction alerts, statements and shopping-portal promos. The card promo emails seen were teasers ("It's time to choose your categories ... Log in") or carried an activation link. Mail alone is often not rich enough. | Deterministic selector over mail the corpus already ingests. | owner vault: `manul/goals/ccmanager-monthly-best-card-update/hidden_files/2026-12-01-gmail-triage-nov20-30.json` |
| Owner practice | Chase Freedom quarterly activation worked through chasebonus.com with no login. An emailed Chase "Spend and Get" link opened an account page in a signed-in browser. Discover stopped at sign-in. | Shows which sources need owner presence. | owner vault: `manul/goals/ccmanager-monthly-best-card-update/hidden_files/2026-11-20-run-log.md` |

### 1.3 External behaviour this spec relies on

| Claim | Source |
|---|---|
| `If-None-Match` and `If-Modified-Since` allow a 304 response. Validators are SHOULD, not MUST, so a content digest is still needed. | RFC 9110 §13, https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests (checked 2026-12-16) |
| Gmail incremental sync uses `history.list` with `startHistoryId`. History is "typically available for at least one week"; a too-old id returns HTTP 404 and needs a full sync. | https://developers.google.com/workspace/gmail/api/guides/sync (checked 2026-12-16) |

---

## 2. Outcome Contract

**Intent:** An app declares the outside sources it needs. Smackerel fetches them without any model or agent, notices when their content really changed, and hands only changed content to the app as an immutable observed artifact with one `observed.changed` event. Pages that need the owner's sign-in are captured by the owner in his own browser, with no credential ever stored.

**Success Signal:** On a day when no declared card-rewards source changed, the acquisition ledger shows every source as `unchanged` or `not_modified`, no `observed.changed` event is emitted, and no model is called. When the Chase Freedom Flex page changes, exactly one observed artifact and one event appear, and the app's parser extracts the new quarter with no model call.

**Hard Constraints:**
- No model and no agent run anywhere in acquisition (fetch, normalize, digest, store, emit).
- Unchanged content produces no event and no downstream work.
- Smackerel never stores or uses an issuer credential, cookie or session, and never signs in anywhere (owner standing rules, Direction.md "Owner decisions 2026-12-16").
- Signed-in pages enter only through an owner-present capture with a user gesture.
- Every fetch target is declared egress the owner approved (spec 115 P-GRANT). The SSRF guard stays.
- Every step writes a ledger row.
- No concrete deployment hostnames in this repository.

**Failure Condition:** The feature fails if an unchanged source triggers extraction, if a model or agent is called during acquisition, if a credential or cookie is stored, if a redirect to an undeclared host is followed, or if a source failure is not visible in the ledger.

---

## 3. Existing Specs Checked For Overlap

| Spec | Relation | Decision |
|---|---|---|
| 083 card rewards companion (done) | Owns `internal/connector/cardrewards` and today's pipeline | **Replace at app-1 completion.** The connector stays as an L1 source until a 118 `page` source replaces it (spec 117 R-117-12). |
| 058 chrome extension bridge (done) | MV3 extension, signed supply chain, history and bookmarks | **Candidate** for owner capture. Which extension carries capture is a design decision (F-118-EXT-01). |
| 033 mobile capture (done) | Share target and `POST /api/capture` with URL and text | **Reuse the idea, not the route.** Capture today sends no rendered page. Whether owner capture extends `/api/capture` or adds an endpoint is a design decision. Share-to-capture must not regress. |
| IMAP / Gmail connector (`internal/connector/imap`) | Ingests mail into the corpus | **Consume.** `mail` sources select from mail already ingested. No second Gmail client. Moving the connector to `history.list` sync is a recommended improvement; ownership is open (F-118-GMAIL-01). |
| 111 corpus portability and sensitivity | Stores and consults sensitivity classes; leaves which classes exist to operator policy (`specs/111-corpus-portability-sensitivity/spec.md:591`) | **Consume.** Every observed artifact carries a class. The class name for issuer content is open (F-118-SENS-01). |
| 114 typed record store | Records | **No overlap.** This spec writes the observed store, never records (R-114-17 is the mirror rule). |
| 115 app runtime | Extraction ladder, cache, `observed.changed` trigger, `agent.wake` | **Consumer.** 115 consumes this spec's events and artifacts. Declared egress and grants follow 115 P-GRANT. |
| 117 card-rewards cutover | First consumer | **Consumer** for app-1 completion. Not on the v1 demo path. |
| 042 tailnet edge bind, 116 shell | Edge and auth for the capture endpoint and the due-capture list | **Consume.** The capture endpoint follows spec 116 R-116-22 to R-116-32. |

---

## 4. Domain Capability Model

### 4.1 Primitives

| Primitive | Meaning |
|---|---|
| `Source` | A declared outside input: id, kind, target, cadence, normalization rules, redirect rule, sensitivity class, owning app. Declared in an app manifest and approved with its egress at promotion. |
| `SourceKind` | `page` (a public HTTP page), `feed` (RSS or Atom), `mail` (a deterministic selector over mail the corpus email connector already ingested), `owner_capture` (a signed-in page the owner captures himself). |
| `FetchAttempt` | One try to read a source: time, request validators sent, status, bytes, redirect chain, outcome. |
| `NormalizedContent` | Deterministic text from a fetch: scripts, styles and navigation dropped, whitespace collapsed, per-source volatile tokens removed. |
| `ContentDigest` | SHA-256 of the normalized content. Equal digest means unchanged. |
| `ObservedArtifact` | Immutable, digest-addressed stored content of a changed source. Untrusted. Carries source id, digest, time and sensitivity class. |
| `ChangeEvent` | `observed.changed`: one per new artifact, naming source id, artifact digest and previous digest. |
| `FailingEvent` | `source.failing`: written once when a source moves to `failing`, naming source id, reason code and a failure signature. Carries no content. |
| `CaptureTask` | A "due" reminder for an `owner_capture` source whose last capture is older than its cadence. |
| `AcquisitionLedger` | Append-only record of every attempt, normalization, digest comparison, store, event, refusal and capture. |

### 4.2 Lifecycle

`FetchAttempt: scheduled -> fetching -> not_modified | unchanged | changed | refused | failed`. Only `changed` creates an `ObservedArtifact` and a `ChangeEvent`. `CaptureTask: due -> captured | skipped | expired`. A `Source` is `active -> failing -> active` or `retired`; a source that keeps failing is reported (and may lead spec 115 to emit `agent.wake` with reason `source_repair`).

### 4.3 Policies every implementation must obey

1. **P-NOMODEL-IN-ACQUISITION** No model and no agent is called in fetch, normalization, digest, store or emit.
2. **P-UNCHANGED-IS-FREE** A 304 response or an equal content digest ends the work for that source. No artifact, no event, no extraction.
3. **P-NO-CREDENTIALS** No credential, cookie, token or session for an outside site is stored, forwarded or used. Smackerel never signs in.
4. **P-OWNER-PRESENT** Signed-in content enters only through an owner gesture in the owner's own browser, from an allowlisted domain.
5. **P-RECORD-EVERYTHING** Every step writes a ledger row, including refusals and failures.
6. **P-EGRESS-DECLARED** A fetch reaches only a declared target. A redirect is followed only to the same registrable domain or a declared host; any other redirect is refused and reported.

### 4.4 Placement (why a new packet)

- Direction §2 puts connectors and capture in L1 and the observed store in L2, not in the L3 runtime.
- Spec 115 has a time box and kill trigger (Direction §7) that this work must not dilute.
- Spec 117 may not add platform capabilities (117 Hard Constraints).
- Apps 4 (returns: "wakes an agent only on new mail") and 5 (market-models: "declared egress for public data, freshness rules") reuse it (Direction §4). Card rewards pays for it first (Direction §2 rule 6).

The model is provider-neutral: a `page`, `feed`, `mail` or `owner_capture` source of any app uses the same primitives.

---

## 5. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Owner | The single human owner | Current offers with no busywork; nothing signs in for him | Approves source declarations and egress at app promotion; performs captures; reads the ledger |
| Deploy adapter (knb) | Another repository | Supply deployment-specific source parameters | Sets SST values for its target; no product code |
| App (spec 115) | A promoted app | Receive changed content only | Declares sources; receives `observed.changed` for its own sources only |
| Corpus email connector | `internal/connector/imap` | Keep ingesting mail | Its ingested mail is the input of `mail` sources; unchanged by this spec unless design decides (F-118-GMAIL-01) |
| Capture extension | A first-party Smackerel browser extension (which one is F-118-EXT-01) | Send rendered text of the current page on a gesture | activeTab on a user gesture; issuer-domain allowlist; per-user auth |

---

## 6. Use Cases

### UC-118-001 Declare a source
An agent adds a source to an app manifest: kind, target, cadence, normalization rules, redirect rule, sensitivity class. At promotion the owner sees the egress and approves or rejects it.

### UC-118-002 Watch a page
On its cadence the source is fetched with stored validators. A 304 or an equal digest ends the work. A changed digest stores an artifact and emits one event.

### UC-118-003 Watch a feed
The feed is fetched. Items with a guid not seen before become artifacts and events. Known guids are skipped.

### UC-118-004 Select mail
When the corpus ingests a new message, each `mail` source's selector (sender domain allowlist, subject or label patterns) is evaluated. A match becomes an artifact and an event. No second Gmail client is opened.

### UC-118-005 Owner captures a signed-in page
The shell lists due capture tasks. The owner opens the issuer page in his own signed-in browser and presses Capture in the Smackerel extension. The rendered text is sent to the capture endpoint and enters at normalization. Nothing about the session is sent or stored.

### UC-118-006 Report a failing source
A source that fails repeatedly (refused redirect, 404, timeout) is marked `failing` and reported in the ledger and the shell. Spec 115 may wake an agent with reason `source_repair`.

### UC-118-007 Audit acquisition
The owner or an agent reads the ledger for a source and sees every attempt, outcome, digest and event.

---

## 7. Business Scenarios

#### SCN-118-001 An unchanged page emits nothing
```gherkin
Given a page source whose last stored digest is D
When the page is fetched and its normalized content digest is D
Then the ledger records "unchanged"
  And no observed artifact is stored
  And no observed.changed event is emitted
  And no extractor or model runs
```

#### SCN-118-002 A 304 emits nothing
```gherkin
Given a page source with a stored ETag
When the fetch sends If-None-Match and the server answers 304
Then the ledger records "not_modified"
  And no observed.changed event is emitted
```

#### SCN-118-003 A changed page yields one artifact and one event
```gherkin
Given a page source whose last stored digest is D1
When the page is fetched and its normalized content digest is D2
Then exactly one observed artifact addressed by D2 is stored
  And exactly one observed.changed event names the source, D2 and D1
```

#### SCN-118-004 A cross-host redirect is refused and reported
```gherkin
Given a page source with no declared redirect host
When the server redirects to a host on a different registrable domain
Then the redirect is not followed
  And the ledger records "refused" with the redirect target host
  And the source is reported as failing after the declared number of tries
```

#### SCN-118-005 A same-domain redirect is followed
```gherkin
Given a page source configured with an old URL on the issuer's domain
When the server answers 301 to another host on the same registrable domain
Then the redirect is followed
  And the ledger records the redirect chain
```

#### SCN-118-006 A feed item with a new guid becomes one event
```gherkin
Given a feed source whose seen guids are G1 and G2
When the feed now lists G1, G2 and G3
Then exactly one observed artifact for G3 is stored
  And exactly one observed.changed event is emitted
```

#### SCN-118-007 A mail selector match becomes one event
```gherkin
Given a mail source that selects messages from an allowlisted issuer sender domain
When the corpus email connector ingests a message from that domain
Then one observed artifact referencing the ingested message is stored
  And one observed.changed event is emitted
  And no second mail client is opened
```

#### SCN-118-008 Owner capture of a signed-in page stores no credential
```gherkin
Given the owner is signed in to an issuer site in his own browser
  And the issuer's domain is on the capture allowlist
When the owner presses Capture in the Smackerel extension
Then only the rendered page text, URL and time reach Smackerel
  And no cookie, token or session value is sent or stored
  And the text enters normalization and digest like any other source
```

#### SCN-118-009 Capture from a non-allowlisted domain is refused
```gherkin
Given a page whose domain is not on the capture allowlist
When the owner presses Capture
Then the capture is refused
  And the ledger records the refusal with the domain
```

#### SCN-118-010 A due capture task is shown
```gherkin
Given an owner_capture source with a 30-day cadence last captured 31 days ago
When the owner opens the shell
Then a due capture task names the source and links to the issuer page
```

#### SCN-118-011 The ledger records every step
```gherkin
Given a page source fetched once with a changed digest
When the owner reads the ledger for that source
Then it shows the attempt, validators sent, status, redirect chain, digest comparison, stored artifact and emitted event
```

#### SCN-118-012 A private address target is refused
```gherkin
Given a source whose target resolves to a loopback or private address
When it is fetched
Then the SSRF guard refuses it
  And the ledger records the refusal
```

#### SCN-118-013 A capture with no Smackerel credential is refused
```gherkin
Given the Smackerel extension holds no valid capture token
  And the owner is on an allowlisted issuer page
When the owner presses Capture
Then Smackerel refuses the capture
  And no page text is stored
  And the popup says "Not captured: sign in to Smackerel first." and that nothing was stored
  And the message never asks the owner to sign in at the issuer
```

#### SCN-118-014 "Skip this time" hides a due capture until the next window
```gherkin
Given an owner_capture source whose capture task is due
When the owner chooses "Skip this time" in the shell
Then the task leaves the due list as skipped
  And the ledger records the skip
  And the task is due again when the next cadence window starts
```

#### SCN-118-015 The Sources page shows a failing source and agent wakes
```gherkin
Given a page source that has failed the declared number of times in a row
  And spec 115 recorded a source_repair wake for it
When the owner opens /shell/sources
Then the source is listed under "Needs attention" with its reason code
  And the "Agent woken" list shows the wake with its reason and whether it was deduplicated
  And no observed text is shown on the page
```

#### SCN-118-016 A failing source emits one source.failing event
```gherkin
Given a page source with a failure threshold of 3
When its third attempt in a row is refused or fails
Then the source moves to failing
  And exactly one source.failing event is written with a failure signature and no content
  And a fourth failing attempt writes no second event
  And the next completed attempt returns the source to active
```

---

## UI Wireframes

Added 2026-12-16 by `bubbles.ux` for owner decision 2 (owner-present capture and acquisition status). Narrow pass, phone width (about 36 columns). Shared parts (`StatusLabel`, `ExternalLink`, `ShellNotice`) are defined in spec 116 "UI Primitives". Design language: none selected. Route ids below are placeholders; design sets them (Exposure Contract).

### Status words

| Ledger outcome or state | Label | Glyph |
|---|---|---|
| `not_modified` | Unchanged (server said not modified) | `=` |
| `unchanged` | Unchanged | `=` |
| `changed` | Changed | `▲` |
| `refused` | Refused: <reason> | `✕` |
| `failed` | Failed: <reason> | `✕` |
| Source `failing`, or spec 115 `needs_attention` | Needs attention | `!` |
| `CaptureTask` `due` | Due | `!` |
| Owner capture result equal to the last digest | Captured, no change | `=` |
| Owner capture result with a new digest | Captured, new content | `▲` |

Reasons are short plain phrases, for example "redirect to another site refused (<host>)", "page not found (404)", "timed out", "private address blocked", "page has no readable content". The raw code is shown next to it in monospace for audit.

### Screen: Captures due

**Actor:** Owner | **Route:** section on the shell home `/shell`, plus its own page (id set in design) | **Status:** New

```text
┌──────────────────────────────────┐
│ Smackerel     [Queue (0)] [Menu] │
├──────────────────────────────────┤
│ Captures due (2)                 │
│ These pages need you signed in.  │
│ Smackerel never signs in.        │
├──────────────────────────────────┤
│ Amex Offers · card-rewards       │
│ ! Due: last capture is older     │
│   than every 30 days             │
│ Last captured <date>             │
│ [Open americanexpress.com        │
│  (opens in a new tab) ↗]         │
│ [Skip this time]                 │
├──────────────────────────────────┤
│ U.S. Bank Cash+ enrollment       │
│ ! Due: never captured            │
│ Last captured: never             │
│ [Open usbank.com                 │
│  (opens in a new tab) ↗]         │
│ [Skip this time]                 │
├──────────────────────────────────┤
│ How: open the page, sign in      │
│ there if asked, then press       │
│ Capture in the Smackerel         │
│ extension.                       │
└──────────────────────────────────┘
```

**Interactions:**
- `Open <domain>` is an `ExternalLink` to the source's declared target. The owner signs in at the issuer himself, in his own browser.
- `Skip this time` moves the task to `skipped` (session plus mutation guard). It comes back at the next cadence.
- When a capture for the source arrives, the task leaves the list. The shell updates through `/shell/events` (spec 116 design) or on the next load, and shows a one-line `role="status"` message: "Captured Amex Offers: new content" or "Captured Amex Offers: no change".

**States:**
- None due: "No captures due." The section stays as one line so the owner knows it was checked.
- Loading: section frame only.
- Error: "Captures due could not be loaded." The rest of the home page still works.

**Responsive:** a list at all widths; on wide screens the due reason and last captured date sit on one line.

**Accessibility:** a level-2 heading with the count; each task is a list item whose name starts with the source name; "Due" is a word, not a colour; the external link says it opens a new tab.

### Screen: Smackerel extension capture popup

**Actor:** Owner | **Route:** the first-party extension's action popup (which extension is F-118-EXT-01) | **Status:** New

```text
┌────────────────────────────┐
│ Smackerel capture          │
├────────────────────────────┤
│ Page: americanexpress.com  │
│ Source: Amex Offers        │
│                            │
│ Sends the text you see on  │
│ this page, its address and │
│ the time. No cookies, no   │
│ passwords.                 │
│                            │
│ [ Capture this page ]      │
└────────────────────────────┘
```

Results, shown in the same popup:

```text
│ ▲ Captured: new content    │
│   for Amex Offers.         │
```

```text
│ = Captured: no change since│
│   <date>.                  │
```

```text
│ ✕ Not captured: <domain> is│
│   not on the capture list. │
│   Nothing was sent.        │
```

```text
│ ✕ Not captured: sign in to │
│   Smackerel first.         │
│   [Open Smackerel sign-in ↗]│
│   Nothing was stored.      │
```

```text
│ ✕ Not captured: Smackerel  │
│   could not be reached.    │
│   Try again.               │
```

**Interactions:**
- Capture runs only on the button press (user gesture, activeTab). The popup never captures on open.
- "Not on the capture list": the popup shows this before sending page text when the domain is not allowlisted (no page text leaves the browser). How the refusal reaches the ledger with only the domain (SCN-118-009) is a design point (UX-118-R3).
- "Sign in to Smackerel first" means the extension has no valid Smackerel session (per-user auth, R-118-17). It never refers to the issuer's sign-in.

**States:** idle (as drawn), sending ("Capturing..."), one of the five results. The button is disabled while sending so one press makes one capture.

**Accessibility:** the button is focused when the popup opens; the result is a `role="status"` region; result words carry the meaning; glyphs hidden from screen readers.

### Screen: Sources (acquisition status)

**Actor:** Owner | **Route:** shell page (id set in design) | **Status:** New (see UX-118-R1)

```text
┌──────────────────────────────────┐
│ ‹ Menu               Sources     │
├──────────────────────────────────┤
│ Needs attention (1)              │
├──────────────────────────────────┤
│ Discover calendar · page         │
│ ✕ Failed: page has no readable   │
│   content  [empty_content]       │
│ ! Needs attention: 3 failures    │
│   in a row                       │
│ Last check <date time>           │
├──────────────────────────────────┤
│ All sources (4)                  │
├──────────────────────────────────┤
│ Chase Freedom Flex · page        │
│ = Unchanged                      │
│ Last check <date time>           │
├──────────────────────────────────┤
│ Doctor of Credit · feed          │
│ ▲ Changed: 2 new items           │
│ Last check <date time>           │
├──────────────────────────────────┤
│ Amex Offers · owner capture      │
│ ! Due · last captured <date>     │
├──────────────────────────────────┤
│ Agent woken (last 30 days)       │
├──────────────────────────────────┤
│ <date> · source_repair           │
│ Discover calendar keeps failing  │
│ Deduplicated: yes · [Details]    │
├──────────────────────────────────┤
│ <date> · wake deferred           │
│ Daily wake budget used           │
└──────────────────────────────────┘
```

**Interactions:**
- Tapping a source opens its ledger detail: newest first, one row per step (attempt, validators sent, status, redirect chain, digest comparison, stored artifact, emitted event) as in SCN-118-011. No observed text is shown inline; artifacts are referenced by digest.
- `Details` on an agent-woken entry shows the reason code, the plain reason, the dedupe key, the artifact references and the task status. It shows no raw observed text (spec 115 P-WAKE).
- The page is read-only. Fixing a source happens through a manifest change and promotion (spec 115 R-115-27).

**Agent-woken reasons, plain words:** `extractor_repair` "a changed page could not be read by the parser or the model"; `source_repair` "the source keeps failing to fetch"; `classification` "allowed mail could not be classified". A deferred wake reads "wake deferred: daily wake budget used".

**States:** no sources "No sources declared"; nothing needs attention, the "Needs attention" group is hidden and the page says "All sources OK"; loading shows group frames; error "Sources could not be loaded".

**Responsive:** one column on phones; two columns (list and detail) on wide screens.

**Accessibility:** groups have level-2 headings with counts; each source is a list item; outcome and attention are words with hidden glyphs; times are `<time>` elements with full text for screen readers.

## User Flows

### User Flow: Owner-present capture

```mermaid
stateDiagram-v2
    [*] --> CapturesDue: shell lists a due owner_capture source
    CapturesDue --> IssuerPage: owner opens the issuer page in a new tab
    CapturesDue --> Skipped: Skip this time
    IssuerPage --> IssuerPage: owner signs in at the issuer himself
    IssuerPage --> Popup: owner presses Capture in the extension
    Popup --> RefusedDomain: domain not on the capture list
    Popup --> RefusedAuth: no Smackerel session
    Popup --> Normalize: text, URL and time sent
    Normalize --> CapturedNoChange: digest equals last digest
    Normalize --> CapturedNew: new digest, one artifact, one event
    CapturedNoChange --> CapturesDue: task cleared
    CapturedNew --> CapturesDue: task cleared
    RefusedDomain --> [*]: nothing sent
    RefusedAuth --> [*]: nothing stored
```

### Routed from UX (not changed here)

| Item | Conflict or gap | Route |
|---|---|---|
| UX-118-R1 | R-118-20 says a failing source is "shown in the shell", but the Exposure Contract has no uiRoute for a sources or acquisition status view (only a CLI ledger read), and no scenario covers it or the agent-woken entries from spec 115. | `bubbles.analyst`; **resolved 2026-12-16**, see §12 |
| UX-118-R2 | No scenario covers a capture refused because the extension has no Smackerel session, nor the "Skip this time" move to `skipped`. | `bubbles.analyst`; **resolved 2026-12-16**, see §12 |
| UX-118-R3 | SCN-118-009 records a refusal with the domain in the ledger. If the extension refuses locally (so no page text leaves the browser), design must say how the domain-only refusal reaches the ledger. | `bubbles.design` |
| UX-118-R4 | A capture taken while the owner is signed out of the issuer stores the issuer's sign-in page. Whether acquisition detects that and says "sign in at the issuer and capture again" is open. | `bubbles.design` |
| UX-118-R5 | Mapping a captured URL to a declared `owner_capture` source (the popup's "Source:" line) when an allowlisted domain has no matching source. | `bubbles.design` |

---

## 8. Requirements

**Declaration**
- **R-118-01** A source SHALL be declared in an app manifest with id, kind (`page`, `feed`, `mail`, `owner_capture`), target, cadence, normalization rules, redirect rule and sensitivity class.
- **R-118-02** A source's egress SHALL be shown and approved at app promotion (spec 115 R-115-03, P-GRANT). An undeclared target SHALL be refused.
- **R-118-03** Platform limits and deployment-specific values (for example the capture allowlist and the mail connector id) SHALL come from the SST, supplied by the deploy adapter, with no code default. Source targets SHALL be declared in the app manifest and approved at promotion (R-118-01, R-118-02). No concrete deployment hostname SHALL appear in this repository.

**Fetch**
- **R-118-04** `page` and `feed` fetches SHALL be deterministic HTTP GETs with no model and no agent.
- **R-118-05** A fetch SHALL send stored `ETag` and `Last-Modified` validators when the source offered them, and SHALL treat 304 as `not_modified`.
- **R-118-06** The SSRF guard SHALL stay: targets in loopback, private, link-local, shared-address and other special-purpose ranges SHALL be refused, on every redirect hop.
- **R-118-07** A redirect SHALL be followed only to the same registrable domain or to a host the source declares. Any other redirect SHALL be refused, recorded with its target host, and counted toward the source's failure state.
- **R-118-08** Fetches SHALL have per-source timeouts and size limits from the SST.

**Change detection**
- **R-118-09** Fetched content SHALL be normalized deterministically: script, style and navigation removed, whitespace collapsed, per-source volatile-token rules applied.
- **R-118-10** The content digest SHALL be SHA-256 of the normalized content. An equal digest SHALL end the work with `unchanged`.
- **R-118-11** A `feed` source SHALL diff by item guid. Only unseen guids SHALL produce artifacts.
- **R-118-12** A `mail` source SHALL be a deterministic selector (sender domain allowlist, subject or label patterns) over mail the corpus email connector already ingested. It SHALL NOT open a second mail client.

**Store and emit**
- **R-118-13** A changed source SHALL produce exactly one immutable, digest-addressed observed artifact, tagged untrusted and with its sensitivity class.
- **R-118-14** Each new artifact SHALL produce exactly one `observed.changed` event naming source id, artifact digest and previous digest. Only apps that declare the source SHALL receive it (spec 115 R-115-26).
- **R-118-15** Issuer content SHALL be tagged with a sensitivity class that routes any later model call to local inference only (spec 111). The class name is open (F-118-SENS-01).

**Owner capture**
- **R-118-16** The shell SHALL list due capture tasks: `owner_capture` sources whose last capture is older than their cadence.
- **R-118-17** Capture SHALL need a user gesture in a first-party Smackerel extension with activeTab, SHALL be limited to an issuer-domain allowlist from the SST, SHALL send only rendered text, URL and time, and SHALL be authenticated per user (spec 116 R-116-24).
- **R-118-18** No credential, cookie, token or session value SHALL be sent, stored or used by Smackerel or an agent.

**Ledger and failures**
- **R-118-19** Every attempt, normalization, digest comparison, store, event, refusal and capture SHALL write an append-only ledger row.
- **R-118-20** A source that fails the declared number of times in a row SHALL be marked `failing` and shown on the shell Sources page (`/shell/sources`). The move to `failing` SHALL write exactly one `source.failing` event, with a failure signature and reason code and no content, to the same outbox as `observed.changed`; that event is how the fact reaches spec 115 (R-115-26) for `agent.wake` with reason `source_repair`. The first completed attempt afterwards SHALL return the source to `active`.
- **R-118-21** The shell Sources page SHALL list every declared source with its kind, last outcome and last check, group failing sources under "Needs attention", and list agent-woken entries from spec 115 for the last 30 days with reason, dedupe status and task status. It SHALL be read-only and SHALL show no observed text; artifacts appear by digest only.
- **R-118-22** A due capture task SHALL offer "Skip this time". Skipping SHALL need the owner's session and the mutation guard, SHALL write a ledger row, and SHALL hide the task until the source's next cadence window.
- **R-118-23** A capture sent without a valid Smackerel capture credential SHALL be refused with nothing stored, and the extension SHALL tell the owner to sign in to Smackerel, never to the issuer.

---

## 9. Non-Functional Requirements

- **Security:** SSRF guard on every fetch; declared egress only; cross-host redirects refused; no credential of any outside site stored; observed content is untrusted and reaches code only through spec 115's schema-validated extractor output (Direction §2 rule 3); the capture endpoint follows spec 116's exposure rules.
- **Sensitivity:** issuer content carries a spec 111 class that forces local inference for any later model call.
- **Performance:** fetch time, bytes, and the share of `unchanged` and `not_modified` outcomes are measured. Thresholds are set in design from measured values; none is claimed here. The expected outcome, zero model calls on unchanged days, is a target to prove with the ledger, not a claim.
- **Observability:** metrics with bounded labels (source kind, outcome; never URL or content): attempts, outcomes, refusals, events emitted, captures, due tasks.
- **Configuration:** cadences, timeouts, size limits, redirect allowlists, capture allowlist and source parameters come from the SST; fail loud when absent.
- **Politeness:** cadences are per source and not more frequent than the declared value. Whether each issuer's terms allow automated fetching is UNVERIFIED and is listed as a finding.

---

## 10. Non-Goals

1. Any agent in acquisition.
2. Any model in acquisition. Extraction is spec 115.
3. Signing in to any site, storing a session, or replaying cookies.
4. A headless browser in the first version of this spec, unless design proves a declared source needs one. The Discover calendar is the known case (F-118-DISCOVER-01).
5. A new Gmail client, unless design decides 118 owns the email connector change (F-118-GMAIL-01).
6. Activating offers or submitting any form (spec 117 Non-Goals).
7. Writing records. That is spec 114 through an app.

---

## 11. Dependencies

| Needs | From |
|---|---|
| App manifest, declared egress and promotion | spec 115 |
| Consumer of `observed.changed` (ladder, cache, wake) | spec 115 |
| Sensitivity classes and local-inference rule | spec 111 |
| Shell surface for due capture tasks; per-user auth and exposure rules for the capture endpoint | spec 116 |
| Ingested mail | the corpus email connector (`internal/connector/imap`) |
| First consumer | spec 117 (app-1 completion, not the v1 demo) |
| Deployment-specific source parameters | knb deploy adapter (SST values only) |

This packet is **not on the v1 demo path** (v1 = card-rewards wallet in the shell plus activation approval). It is on the app-1 "done when" path (Direction §4).

---

## 12. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-118-DISCOVER-01 | The Discover cashback calendar is not in the served HTML; plain GET cannot read it. A data endpoint is UNVERIFIED. Options: find a data endpoint, owner capture, or a headless browser (Non-Goal 4 unless proven needed). The first deployment configures this source today. | `bubbles.design` |
| F-118-EXT-01 | Which extension carries owner capture: chrome-bridge (spec 058, signed supply chain, broad host permission) or `web/extension` (activeTab, contextMenus). | `bubbles.design` |
| F-118-GMAIL-01 | Whether this spec owns moving the corpus email connector to Gmail `history.list` incremental sync, or it stays the connector's own improvement. | `bubbles.design` |
| F-118-SENS-01 | Spec 111 does not name a "financial" class; it leaves classes to operator policy. The class name for issuer content and its local-inference rule must be set. | `bubbles.design`, owner |
| F-118-CAPTURE-01 | Whether owner capture extends `POST /api/capture` or adds an endpoint, without regressing share-to-capture (spec 033). | `bubbles.design` |
| F-118-OFFERS-01 | Chase Offers URLs returned 404 and sign-in need is UNVERIFIED. U.S. Bank Cash+ enrollment path is UNVERIFIED. Both default to `owner_capture` until proven. | `bubbles.design` |
| F-118-TERMS-01 | Whether issuer terms allow automated fetching of public pages: UNVERIFIED. | owner |
| F-118-FLAG-01 | No flag declared; bundle edits belong to `bubbles.train`. | `bubbles.train` |

**Resolved routes 2026-12-16** (design.md "Conflicts Found In spec.md"; amended by `bubbles.analyst`):

- Item 1: resolved. R-118-03 puts source targets in the manifest and keeps platform limits and deployment values in the SST.
- Item 2 (UX-118-R1): resolved. `/shell/sources` is in the Exposure Contract; new R-118-21 and SCN-118-015 cover the page, including agent-woken entries.
- Item 3 (UX-118-R2): resolved. New R-118-22, R-118-23, SCN-118-013 and SCN-118-014.
- Item 4: resolved. R-118-06 names shared-address and other special-purpose ranges.
- Item 5: resolved. The Exposure Contract carries the design's route, uiRoute and CLI ids.
- Item 6: resolved. `FailingEvent` in §4.1, R-118-20 and new SCN-118-016; spec 115 R-115-26 now names `source.failing`.
- Not resolved here: the two popup states routed to `bubbles.ux`; the knb and `bubbles.bug` routes. F-118-EXT-01, F-118-CAPTURE-01 and F-118-GMAIL-01 are answered in design.md (D-118-10, D-118-11) but were not routed to the analyst; their rows stay for the design owner to close.

---

## Product Principle Alignment

- Product Principle 1 (Observe First, Ask Second): sources are watched; the owner is asked only for captures that need his sign-in.
- Product Principle 4 (Source-Qualified Processing): every artifact keeps its source, digest and sensitivity class.
- Product Principle 6 (Invisible By Default): unchanged sources produce nothing.
- Product Principle 8 (Trust Through Transparency): the acquisition ledger records every step.
- Product Principle 11 (Local-First Data Ownership): no credential leaves the owner's browser; issuer content uses local inference only.
- Constitution Principle 2: the Go core fetches and stores; no Python in acquisition.
- Constitution Principle 5: acquisition is passive; nothing acts at an issuer.
- Constitution Principle 8: every parameter comes from the SST.

---

## Release Train

Targets `next`. Assignment proposed; owned by `bubbles.train`. `flagsIntroduced: []` by design (F-118-FLAG-01).

---

## Exposure Contract

| Capability | Surface class | Surface id | Status | Plan |
|---|---|---|---|---|
| Scheduled page and feed watching | internal | acquisition scheduler, called by the core scheduler | planned | This spec |
| Mail selection | internal | selector evaluated after corpus email ingest | planned | This spec |
| `observed.changed` and `source.failing` emission | internal | outbox writer, consumed by spec 115's trigger dispatcher | planned | This spec; consumer spec 115 |
| Owner capture: allowlist and source targets for the popup | httpRoute | `GET /v1/acquisition/capture-targets` | planned | This spec |
| Owner capture: submit a capture | httpRoute | `POST /v1/acquisition/captures` | planned | This spec |
| Owner capture: record a local refusal | httpRoute | `POST /v1/acquisition/capture-refusals` | planned | This spec |
| Due capture tasks | uiRoute | `/shell/captures` (also a section on `/shell`) | planned | This spec, after spec 116 shell |
| Skip a due capture | httpRoute | `POST /shell/captures/{app}/{source}/skip` | planned | This spec, after spec 116 shell |
| Source status, ledger detail and agent-woken entries | uiRoute | `/shell/sources` (detail `/shell/sources/{app}/{source}`) | planned | This spec, after spec 116 shell |
| Source list read | cliCommand | `./smackerel.sh acquisition sources` | planned | This spec |
| Acquisition ledger read | cliCommand | `./smackerel.sh acquisition ledger` | planned | This spec |

No row is `delivered`. Nothing here has been built.
