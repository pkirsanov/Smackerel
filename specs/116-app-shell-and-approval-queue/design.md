# Design: 116 App Shell And Approval Queue

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-15 by `bubbles.design`, against the Smackerel working tree at `d200fde5` and a read-only view of the Ozhiva repository
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §2 L5, §9 shared contracts, §10 dependencies

**No source file was changed and no test was run by this pass.** Smackerel references are `path:line` reads. Ozhiva references are read-only reads of `/Users/philippekirsanov/Projects/Ozhiva` and nothing in that repository was touched. Nothing here is execution evidence. Statements about wazero come from general knowledge and are **UNVERIFIED** until the proof step. Items marked **PROPOSED** need an owner or peer decision. No earlier design.md exists.

---

## Design Brief

### Current State

There is no approval queue. The nearest code is a conversation-bound confirm card (`internal/assistant/confirm/machine.go:1-40`, three outcomes over `assistant_conversations.pending_confirm`, payload table `043_assistant_confirm_pending.sql`) and a photo action token (`internal/api/photos_actions.go`). Neither keeps arguments and a digest for a later cross-surface decision. Nothing in Smackerel consumes Ozhiva (`go.mod` has no Ozhiva or wazero entry; `grep -i ozhiva internal cmd` is empty). The web login with username and password verifies credentials and then sets the cookie to the shared token, `token = d.AuthToken` (`internal/api/web_login.go:186`). `webAuthMiddleware` admits only that shared token from the header or the cookie (`internal/api/router.go:915-956`, comparison at `:937`). The per-user authenticator (`internal/auth/request_authenticator.go:118`) and the mutation guard (`internal/api/mutation_trust_guard.go:130,314`) have no non-test caller, and BUG-070-001 is `blocked`. There is no server-sent-event code in Smackerel (`grep text/event-stream internal cmd` is empty).

### Target State

A first-party, server-rendered Go shell mounted under `/shell`, with a persisted approval queue behind it. The queue holds argument values and their digest, shows them in a host-rendered confirmation, executes once, links a receipt, and works with no agent, no model and no Telegram. Rendering Ozhiva surfaces is added later by a Go host adapter and the released host kit. Unblocked scopes come first.

### Patterns to Follow

- Router group with a middleware stack, as the card web UI is mounted (`internal/api/router.go:568-579`).
- html/template server rendering with a nonce CSP, as the share page does (`internal/api/pwa.go:322-360`).
- Append-only audit by trigger (`067_synthesis_causal_event_truth.sql:450-466`).
- Passthrough CLI cases in `smackerel.sh` (`:858-873`).
- Outbound Telegram alert path already exists: `Bot.SendAlertMessage` (`internal/telegram/bot.go:1290`).
- Fail-loud SST (`config.sh:1128`; `config/smackerel.yaml:40-53` for the bind address).

### Patterns to Avoid

- Extending `internal/assistant/confirm` for the queue (conversation scoped, timeout driven; F-116-CONFIRM-01 resolved below).
- Spec 054/055 for alerts: they are the inbound notification classifier and an inbound ntfy source adapter (`internal/notification/`, `internal/notification/source/ntfy`), not an outbound delivery path (F-116-ALERT-01 resolved below).
- Mounting the mutation guard router-wide before it exempts `/pwa/share`. The guard rejects any mutating request without a trusted Origin or Referer (`mutation_trust_guard.go:344-358`), which would break the OS share target.
- Copying Ozhiva code or the Node demo host. The demo is `127.0.0.1` only and says it is not a product server (`demo/server.mjs:14,59`).
- Letting a surface hold or confirm a proposal.

### Resolved Decisions

D-116-1 to D-116-14 below.

### Open Questions

Auth posture before BUG-070-001 (OD-116-1), how a consumer obtains the release tool (OD-116-3, from Ozhiva DG-030-004), and the PWA retirement list (F-116-RETIRE-01, owner). See [Open Decisions](#open-decisions).

---

## What Is Blocked, And What Is Not

State this first and order scopes by it.

| Scope (proposed order) | Blocked on an Ozhiva release? | Blocked on BUG-070-001? | Needs owner input? |
|---|---|---|---|
| S1 Approval queue core: tables, state machine, digest, execute-once, receipts, audit | No | No | No |
| S2 Canonical digest library and Ozhiva-compatibility vectors (test side) | Final proof needs a release or vectors | No | No |
| S3 Shell chrome: sign-in redirect, app list, queue page, confirmation page, SSE for queue changes | No | Needs session seam (D-116-3) | OD-116-1 |
| S4 Auth wiring: per-user session plus mutation guard on `/shell` | No | **Yes** (or OD-116-1 interim) | Yes |
| S5 Share-to-capture regression guard, tailnet default config, CSP | No | No | OD-116-2 (network exposure) |
| S6 Optional alert (Telegram) | No | No | No |
| S7 Retirement inventory and replacement plan | No | No | F-116-RETIRE-01 |
| S8 Wazero host proof: core module under Go with the ABI | Mechanism provable against a test-key candidate; shipped build needs a release | No | No |
| S9 Release pin and verification at start-up | Needs a release to run against; logic buildable against a local layout | No | HC-1 to HC-7, HC-9 (Ozhiva) |
| S10 Go Ozhiva host adapter and host-kit serving | **Yes** (X1) | No | Same |
| S11 Rendering app screens and `actions.prepare` from surfaces | **Yes** | No | Same |
| S12 Old page retirement at parity | Partly (pages tied to rendered screens wait) | No | Per page |

S1, S2, S5, S6, S7 and S8 can start now. S3 and S4 start now only up to the auth seam. S9 to S11 cannot finish without a release. A test-key candidate is not a release. A dev-only exception to consume one is a PROPOSAL the owner has not approved and is not planned work.

---

## Verified Starting Facts

| Claim | Evidence |
|---|---|
| Username/password login sets the cookie to the shared token | `internal/api/web_login.go:174-189` |
| `webAuthMiddleware` attaches `Session{Source: SessionSourceSharedToken}` and compares only the shared token | `internal/api/router.go:915-956` |
| Guard has no non-test caller; `MintProof` is not called at login | `grep NewMutationTrustGuard`, non-test: only the definition at `mutation_trust_guard.go:130` |
| Guard needs a trusted Origin or Referer, a proof header or form field, a companion cookie `smackerel_csrf`, and a session-bound signature | `mutation_trust_guard.go:241-282,344-358` |
| Guard key is injected; the config accessor for `csrf_signing_key` is a deferred coordination item | `mutation_trust_guard.go:99-104`; BUG-070-001 `state.json` `statusReason` item (4) |
| Share target is `POST /pwa/share` with no auth, outside the guard | `web/pwa/manifest.json` `share_target`; `internal/api/router.go:544-548`; `internal/api/pwa.go:322-324` |
| The share page then posts `/api/capture` with `credentials: 'include'` | `internal/api/pwa.go:191,221` |
| Existing PWA manifest: `start_url /pwa/`; service worker scope `/pwa/` | `web/pwa/manifest.json`; `web/pwa/app.js:12` |
| Server `WriteTimeout` is 4200 s, `ReadTimeout` 15 s | `cmd/core/main.go:485,514` |
| `/api` routes are throttled to 100 concurrent | `internal/api/router.go:80` |
| Bind address is an SST value, default loopback | `config/smackerel.yaml:40-53` |
| Telegram outbound alert exists | `internal/telegram/bot.go:1290` |
| `web/pwa` has 31 HTML pages plus scripts; card pages are server-rendered Go templates, not in `web/pwa` | `ls web/pwa/*.html`; `internal/web/cardrewards*.go` |
| `/admin/invites` (spec 093) is mounted by the card-rewards web handler | `internal/web/cardrewards.go:210-218`; `internal/api/health.go:205-210` |
| Ozhiva action proposals: prepare, get, cancel, expire, link_receipt only; digest over canonical JSON of the arguments map | `crates/ozhiva-surface-core/src/action.rs:9-14,286,451-454` |
| Ozhiva canonical JSON: sorted keys (UTF-8 byte order), integers as decimal, shortest float form, escapes limited to `\" \\ \b \f \n \r \t` and `\u00xx` below 0x20, non-ASCII raw | `crates/ozhiva-surface-core/src/json.rs:108-225` |
| Core module has no imports; loader instantiates with an empty import object | `packages/ozhiva-core-loader/src/index.ts:75,86` |
| Nine required exports: `memory`, `ozhiva_abi_version`, `ozhiva_abi_contract`, `ozhiva_alloc`, `ozhiva_free`, `ozhiva_instance_create`, `ozhiva_instance_dispose`, `ozhiva_call`, `ozhiva_inventory`, `ozhiva_allocation_balance` | `packages/ozhiva-core-loader/src/boundary.ts:35-60` |
| Demo core instantiates `dist/wasm/ozhiva_embedding_bridge.wasm` in the host server; browser loads the profile from `/profile/` and listens on `EventSource('/events')` | `demo/core.mjs:26,421-424`; `demo/viewer.html:1459,2417`; `demo/server.mjs:867` |
| `dist/` is not present in the Ozhiva working tree; the wasm is built by `ozhiva.sh` | `ls dist` fails; `ozhiva.sh:231` |
| Hosts register actions at instance creation (`actionId`, `argumentSchemaId`, `requiredArgumentKeys`) | `demo/core.mjs:389-407` |

---

## Architecture

```text
 browser (phone / second machine, tailnet)
   │  HTTPS (deploy adapter terminates TLS and supplies bind)        no AI-authored script
   ▼
 Smackerel core (Go)
   ├─ /shell/*        first-party pages (html/template), SSE, queue API ── session auth + guard
   ├─ /pwa/share      unchanged, unauthenticated by design (spec 033)
   ├─ internal/approvals    queue, decisions, receipts, audit        ◄── S1
   ├─ internal/shell        handlers, templates, SSE hub              ◄── S3
   ├─ internal/ozhivahost   release pin, wazero host, wire contract   ◄── S8–S11 (blocked half)
   ├─ internal/appruntime   render and action Functions (spec 115)
   └─ internal/records      snapshots, writes (spec 114)
```

Packages: `internal/approvals`, `internal/shell`, `internal/ozhivahost`. None exists today (`ls internal`). `internal/web/appshell.go` is the spec 100 navigation bar for server-rendered pages and is unrelated; the new package avoids the name `appshell`.

## Capability Foundation

Triggers apply (approval queue and shell are reusable by six apps).

**Contracts:** `Proposal`, `Decision`, `Receipt`, `ActionRegistry` (host-registered actions built from app manifests), `ArgumentDigest`, `AlertSink`, `SurfaceHost` (the blocked half).

**Foundation policies:** P-HOSTCONFIRM, P-DIGEST, P-ONCE, P-EXPIRE, P-CLASS, P-NOSCRIPT, P-PIN, P-TRUST, P-OPTIONAL, P-DEFAULTPRIVATE (spec 116 §5.3).

**Extension points:** `AlertSink` implementations, action registry entries from app manifests, `SurfaceHost` implementations (Ozhiva now; MCP Apps later, not in this spec).

## Concrete Implementations

| Consumer | Implementation |
|---|---|
| Alert channel | `TelegramAlertSink` calling `Bot.SendAlertMessage` (`internal/telegram/bot.go:1290`) |
| Surface host | `OzhivaHost` in `internal/ozhivahost` (blocked half) |
| First app | card-rewards `activate-offer` action (spec 117) |

### Variation Axes

1. **Decision source:** owner session, or recorded owner policy (class `none`/`self` only).
2. **Proposal origin:** first-party shell control (S1 to S6) or Ozhiva `actions.prepare` from a rendered surface (S11).
3. **Alert channel:** none, Telegram, or a later sink.
4. **Surface host:** none (first-party pages only) or Ozhiva host.

---

## Approval Queue (S1)

### F-116-CONFIRM-01 resolved

Do not extend `internal/assistant/confirm`. It is bound to one conversation and clears the pending row before audit (`machine.go:1-8`), and it has no digest, receipt or cross-surface list. A new `internal/approvals` package is written. The only shared idea is "single-flight transition".

### Tables (PROPOSED, migration numbers assigned at delivery after specs 114 and 115)

```sql
CREATE TABLE approval_proposals (
  proposal_id TEXT PRIMARY KEY,                    -- 'prop_' + ULID (oklog/ulid is in go.mod:15)
  idempotency_key TEXT NOT NULL UNIQUE,            -- derived from (app, version, snapshot, action, argument_digest)
  app_id TEXT NOT NULL, version_digest TEXT NOT NULL, snapshot_id TEXT NOT NULL,
  action_name TEXT NOT NULL,
  arguments_canonical TEXT NOT NULL,               -- exact canonical bytes; values live here, in the host
  argument_digest TEXT NOT NULL CHECK (argument_digest ~ '^sha256:[0-9a-f]{64}$'),
  side_effect_class TEXT NOT NULL CHECK (side_effect_class IN ('none','self','outbound')),
  status TEXT NOT NULL CHECK (status IN ('prepared','approved','denied','cancelled','expired','executed','failed')),
  prepared_at TIMESTAMPTZ NOT NULL, expires_at TIMESTAMPTZ NOT NULL,
  origin TEXT NOT NULL CHECK (origin IN ('shell_control','ozhiva_surface')),
  ozhiva_proposal_id TEXT, ozhiva_revision_id TEXT   -- NULL until S11
);
CREATE TABLE approval_decisions (        -- append-only (trigger as 067:450-466)
  decision_id TEXT PRIMARY KEY, proposal_id TEXT NOT NULL REFERENCES approval_proposals,
  decision TEXT NOT NULL CHECK (decision IN ('approve','deny')),
  actor_class TEXT NOT NULL CHECK (actor_class IN ('owner_session','owner_policy')),
  actor_id TEXT NOT NULL, auth_source TEXT NOT NULL, policy_id TEXT,
  decided_at TIMESTAMPTZ NOT NULL,
  UNIQUE (proposal_id)                    -- one decision per proposal
);
CREATE TABLE approval_receipts (         -- append-only
  receipt_id TEXT PRIMARY KEY, proposal_id TEXT NOT NULL UNIQUE REFERENCES approval_proposals, -- execute-once guard
  outcome TEXT NOT NULL CHECK (outcome IN ('executed','refused_digest','failed')),
  detail_code TEXT, record_version_refs JSONB, executed_at TIMESTAMPTZ NOT NULL
);
CREATE TABLE approval_audit (            -- append-only
  seq BIGSERIAL PRIMARY KEY, proposal_id TEXT NOT NULL, event TEXT NOT NULL,
  actor_class TEXT NOT NULL, actor_id TEXT NOT NULL, at TIMESTAMPTZ NOT NULL, detail JSONB
);
CREATE TABLE approval_policies (         -- owner-recorded auto-approve policy; class none/self only
  policy_id TEXT PRIMARY KEY, app_id TEXT NOT NULL, action_name TEXT NOT NULL,
  side_effect_class TEXT NOT NULL CHECK (side_effect_class IN ('none','self')),
  created_by TEXT NOT NULL, created_at TIMESTAMPTZ NOT NULL, revoked_at TIMESTAMPTZ
);
```

All five are `corpus` in the spec 111 manifest (the owner's decisions are part of their history); `deleteRule: independent`. Argument values are stored in `arguments_canonical`; it is the stored text that the digest is recomputed from.

Why not a `status = executing` state. Execution runs in one transaction (below), so there is no durable in-between state to recover. Outbound effects go to an outbox with an idempotency key (spec 115 effects) and are not part of v1 card activation.

### State machine

`prepared -> approved -> executed | failed`; `prepared -> denied | cancelled | expired`. Never backwards. `approved` is set in the same transaction as the Decision insert. A second decision on a proposal violates `UNIQUE (proposal_id)` and returns the existing decision.

### Prepare

`approvals.Prepare(ctx, req)`:

1. Look up the action in the `ActionRegistry` built from live app manifests (spec 115). Unregistered action refuses (`action_unregistered`, mirrors Ozhiva's refusal, `demo/core.mjs:390-396`).
2. Validate arguments against the action's argument schema. Schemas for queue actions admit only strings, 64-bit integers, booleans, null, arrays and objects of those. Non-integer JSON numbers are refused. This is a deliberate design rule so the canonical form has no float formatting to match across Rust and Go.
3. Canonicalise (D-116-5), digest, derive `idempotency_key`; an identical prepare returns the existing proposal (Ozhiva derives proposal identity the same way, `action.rs:287`).
4. Insert `prepared` with `expires_at = now + approvals.proposal_ttl_s` (SST). Time comes from the injected clock.
5. If an `approval_policies` row matches and class is `none` or `self`, record an `owner_policy` Decision and continue as approved. Class `outbound` never matches a policy (R-116-06, SCN-116-006); the CHECK on `approval_policies.side_effect_class` forbids the row.
6. Emit the queue-changed event and, if configured, the alert.

### Decide and execute-once (one transaction)

`approvals.Decide(ctx, proposalID, decision, actor)`:

1. `SELECT ... FROM approval_proposals WHERE proposal_id=$1 FOR UPDATE`.
2. Refuse if status is not `prepared` (return the recorded outcome and receipt if executed) or `expires_at <= now` (mark `expired`, SCN-116-005).
3. Insert the Decision. On `deny`, set `denied`, audit, commit.
4. On `approve`: recompute the digest of `arguments_canonical`; refuse on mismatch with a `refused_digest` receipt and audit, executing nothing (P-DIGEST, SCN-116-003).
5. Load the action's applying Function and the proposal's snapshot (spec 114, `ReadSnapshot`); refuse if the snapshot is erased or the app version is no longer runnable.
6. Run the action Function (spec 115, pure, bounded by `apps.run_wall_time_ms`). Validate the returned write set against the target schemas.
7. Commit the writes through `records.Put` as writer class `approved_proposal`, insert the receipt, set `executed`, audit, in the same transaction. Any failure rolls back everything except the audit of the refusal and a `failed` receipt written in a second short transaction.

Concurrency: the row lock makes two racing approvals serialise; the loser sees `executed` and gets the first receipt (P-ONCE, SCN-116-004). `approval_receipts.proposal_id UNIQUE` is the backstop.

A wasm call inside a transaction holding a row lock is acceptable only because the call is time-bounded and single-owner scale makes contention nil. The stress scope measures it.

### D-116-5 Canonical digest library `internal/canonjson`

A small Go port of Ozhiva's rule (`json.rs:108-225`): sorted keys by UTF-8 byte order, compact, `i64` as decimal, strings with only the escape set above, non-ASCII raw, prefix `sha256:` and lowercase hex. It must not use `encoding/json` for output (Go escapes `<`, `>`, `&`, U+2028 and U+2029 by default). Floats are refused by the argument rule, so the one place the two languages could differ is never reached.

This is a re-implementation of a public rule, not a copy of Ozhiva source. Its compatibility is **UNPROVEN** until it passes Ozhiva's language-neutral vectors (Ozhiva spec 030 FR-030-004/005) or a release. Until then unit tests written from reading the Rust source are weaker evidence and are labelled so (F-116-DIGEST-01). A digest mismatch with Ozhiva's `argument_digest` after S11 is a refusal, never a silent repair.

---

## Shell And Auth (S3 to S5)

### Routes (ids set here)

| Route | Method | Purpose | Auth |
|---|---|---|---|
| `/shell` | GET | App list | session |
| `/shell/queue` | GET | Pending and recent proposals | session |
| `/shell/queue/{id}` | GET | Confirmation page (values in plain text, class, short version digest, snapshot id, expiry, digest check result) | session |
| `/shell/queue/{id}/decision` | POST | Approve or deny | session + guard |
| `/shell/api/proposals` | POST | Prepare from a first-party control | session + guard |
| `/shell/api/proposals` | GET | List | session |
| `/shell/events` | GET | SSE: queue changed | session |
| `/shell/apps/{app}` | GET | App screen (S11; before then a first-party record view) | session |
| `/pwa/share` | POST | Share target, unchanged | none (spec 033) |

The shell mounts outside `/api` so the `/api` throttle (`router.go:80`) does not govern long-lived SSE. All pages are server-rendered with `html/template`; CSP is `default-src 'self'; script-src 'self'` with no inline script and no `unsafe-eval` (P-NOSCRIPT). The only script a page loads is first-party shell JS served from the core; once S11 lands, the released Ozhiva host-kit module is added from the pinned release path (D-116-9).

### D-116-3 Auth seam

The shell asks for a `ShellSession` through one interface (`Session(r) (ShellSession, ok)`), so the same handlers work with either authenticator. Two states:

- **Target (spec R-116-09):** per-user session from `RequestAuthenticator`, plus `MutationTrustGuard` on every mutating `/shell` route. This needs BUG-070-001 closed: login must mint the proof and set `smackerel_csrf`, the guard needs the `csrf_signing_key` from SST, and the config accessor is the open coordination item. The route-level mount belongs to spec 116; the login minting and key accessor belong to BUG-070-001.
- **Interim (OD-116-1, PROPOSED, not approved):** `webAuthMiddleware` session (shared token) plus a guard instance fed by `StaticCSRFKeyProvider` from an SST key and a proof minted by a shell-only sign-in step. Weaker: every shared-token session is one identity, the proof binds `sub = "shared"` with an empty `jti` (`session.go:36-48`), so Decision `actor_id` can only say `owner` with `auth_source = shared_token`. It is acceptable only on a single-owner tailnet-only instance and only if the owner says so.

Default in this design: follow the spec and wait for BUG-070-001. S4 does not close until it does. S1, S2, S5, S6, S7, S8 are independent of it.

The mount rule: the guard is applied to the `/shell` group only. When BUG-070-001 mounts it more widely it must exempt `POST /pwa/share`, because the OS share request has no trusted application Origin (`mutation_trust_guard.go:344-358`) and the page behind it posts to `/api/capture`. This is a requirement on that bug, recorded as a regression test in S5.

### D-116-4 Server-sent events

The queue page listens on `/shell/events` (SSE), like the Ozhiva demo (`demo/server.mjs:867`). Reasons: browser-native, one-way, no new dependency, resumable. Design:

- Each queue change appends `approval_audit.seq`; the event id is that `seq`. The client reconnects with `Last-Event-ID` and the server replays missed rows from the table, so a dropped stream loses nothing.
- Heartbeat comment every `shell.sse_heartbeat_s` (SST).
- The server write deadline is 4200 s (`main.go:514`); SSE handlers extend it per connection with `http.NewResponseController(w).SetWriteDeadline` (stdlib) so a stream is not cut by a global timeout, and clients reconnect anyway.
- Events carry only `{proposal_id, status, seq}`, never argument values. The page re-fetches the proposal over the authenticated GET.
- Alternatives rejected: WebSocket (needs a new dependency, two-way not required), long polling (more load, no better semantics).

The Ozhiva frame stream for rendered surfaces follows Ozhiva spec 030's wire contract once it exists; that is a separate event channel under S10.

### D-116-6 Confirmation

Only `POST /shell/queue/{id}/decision` can record a Decision. The page shows values from `arguments_canonical` in plain text, the action name, side-effect class, app version (short digest), snapshot id, expiry and the result of recomputing the digest. It carries a text label for each state and does not rely on colour alone, works by keyboard, and is single-column at phone width. A rendered surface button labelled "Approve" has no route to it: surfaces can only reach `actions.prepare` (S11) or the first-party prepare API (SCN-116-002). When the Ozhiva host kit's confirmation slot exists (Ozhiva spec 030 FR-030-001, -007), it shows the same values and posts to the same endpoint. Argument values are never sent into the surface or to the browser module beyond display on the host's instruction (Ozhiva FR-030-008).

### D-116-7 Tailnet-only default (P-DEFAULTPRIVATE)

The bind comes from `runtime.host_bind_address` (`config/smackerel.yaml:53`, `config.sh:1128`, default `127.0.0.1`); the deploy adapter writes the explicit tailnet value into `HOST_BIND_ADDRESS` (`config/smackerel.yaml:40-48`). This spec adds: a start-up check that refuses a wildcard or public-interface bind (`0.0.0.0`, `::`) unless `shell.allow_public_bind` is explicitly `true` in SST (no default in code, fail loud when absent). The guard's `AllowedOrigins` come from an SST list (`shell.allowed_origins`), supplied by the adapter; no hostname appears in this repository (SCN-116-011). Network exposure itself is the owner's open item (OD-116-2); this is the default, not a decision.

### D-116-8 PWA installability

The existing manifest (`start_url /pwa/`, service worker scope `/pwa/`, `web/pwa/app.js:12`) is left alone because it owns `share_target`. The shell gets its own manifest (`start_url /shell/`, `scope /shell/`) and no service worker caching of authority pages, so SSE and approvals are never served from cache. Two installable apps on one origin is acceptable; whether the owner wants one is OD-116-4. R-116-12 is "MAY", so this is deferrable.

### Share-to-capture (S5)

No change to `internal/api/router.go:544-548` or `pwa.go`. Add regression tests: `POST /pwa/share` with form fields still renders the capture page with its nonce CSP; the same request with a foreign Origin is still served (spec 033 behaviour); mounting the guard on `/shell` does not touch `/pwa/*`. F-116-SHARE-01 (auth posture of the share route) stays an owner item and is out of scope.

## Optional Alert (S6, F-116-ALERT-01 resolved)

`AlertSink` interface with one method `Notify(ctx, summary)`. The only implementation is `TelegramAlertSink` over `Bot.SendAlertMessage` (`bot.go:1290`). Specs 054/055 are not reused: they ingest notifications and an ntfy webhook; they do not deliver outbound alerts. The message says only that a proposal is waiting and its action name and class, with no argument values and no approval link that approves (an alert URL opens the queue page, where the owner signs in and decides). `shell.alerts_enabled` and a sink list come from SST. With alerts off or the bot absent, prepare succeeds, no error is raised, nothing else changes (P-OPTIONAL, SCN-116-008). Delivery failure is logged and counted; it never blocks the proposal.

## F-116-RETIRE-01 Retirement Inventory (S7, owner decision)

Facts: `web/pwa` has 31 HTML pages and matching scripts (assistant, wiki x7, photos x13, drive x4, connectors x3, model connections x4, model picker, index). The card pages are Go templates in `internal/web/cardrewards*.go`, not in `web/pwa`. Only the card wallet gets a replacement in v1.

PROPOSED disposition, for the owner to confirm page by page:

| Group | Pages | Proposed v1 disposition |
|---|---|---|
| Card rewards (server-rendered `/cards/*`) | wallet, offers, selections, bonuses, categories, recommendations, report, admin | **Retire at parity** through spec 117 (not before). Note `/admin/invites` rides on the same handler and must move first (spec 117 design) |
| Share-to-capture | `/pwa/share`, manifest `share_target` | **Keep** (hard constraint) |
| Assistant, wiki, photos, drive, connectors, model connections, model picker, index | 29 pages | **Keep.** No replacement app exists; retiring them would remove capability |
| Knowledge-base server-rendered pages (`internal/web/handler.go`, routes in `router.go:491-541`) | search, concepts, entities, lint | **Keep** |

Rule for any later retirement: an acceptance comparison passes first and a replacement exists (SCN-116-018). The design adds no retirement scope beyond cards.

---

## Ozhiva Host (S8 to S11, blocked half)

### Why the core runs in the host server (R-116-19)

The demo instantiates the wasm core in the Node host and sends the browser only profile output (`demo/core.mjs:421-424`, `demo/server.mjs` and `demo/viewer.html:1459`). The owner's wording said "wasm core and profile in the browser". The design follows the demo and records the difference as a correction the owner may override. Reasons: the host owns argument values and authority (Ozhiva Constitution Principle 6, `action.rs:9-14`); a browser-resident core would have to be trusted with confirmation.

### S8 Proof step (wazero runs the Ozhiva core)

**Question.** Can Go run the core module under wazero, bind it through its nine exports, create an instance, make calls and get byte-identical results to the Node loader?

**What the proof needs (from `boundary.ts`).**

1. A built `ozhiva_embedding_bridge.wasm` and its contract. The wasm is built by `./ozhiva.sh` (`ozhiva.sh:231`); `dist/` is not present in the Ozhiva tree today. For the proof, a test-key candidate or a developer build is enough. A shipped build needs the released bytes.
2. A Go implementation of the loader's protocol, in this repository, from the public contract: instantiate with no imports (`index.ts:75`); check the nine exports (`boundary.ts:35-60`); read `ozhiva_abi_version` first and refuse on mismatch; grow one page of memory for scratch (`boundary.ts:189`); call `ozhiva_abi_contract` and read the (address, length) pair; compare boundary name and version; then `ozhiva_instance_create` with the canonical create request (`actions`, `configuration`, `contract`, `hostApplicationPolicy`, `resources`, `demo/core.mjs:422-431`); `ozhiva_call` per request; `ozhiva_inventory`; free after every crossing; treat a trap as poisoning the module (`boundary.ts:502,531,667`).
3. Ozhiva's own conformance vectors for the host wire contract (spec 030, FR-030-004/005) so the Go implementation is checked against language-neutral data, not against my reading of TypeScript. Until they exist, the proof can only compare Go output with Node-loader output on the same requests, which is weaker.
4. Measurements: instantiate time, call latency, allocation balance returning to its start value after each call (`ozhiva_allocation_balance`).

**Pass:** the Go adapter binds the module, creates an instance, runs the demo's call set with byte-identical responses to the Node loader, returns `ozhiva_allocation_balance` to its pre-call value, and refuses a version-mismatched module with no allocation. **Fail:** route to design with the fallbacks below. wazero's ability to run a no-import module with exported memory and `memory.grow` is **UNVERIFIED** here; the proof settles it.

**Fallbacks if wazero cannot run it.** (a) A second pure-Go engine is not assumed to exist and none is named here. (b) Run the Node demo-style loader as a sidecar process: rejected by constitution Principle 2 unless the owner explicitly amends it, so it is an owner decision, not a fallback this design may take. (c) Wait for Ozhiva to provide a native host runtime (Ozhiva spec 003 is the native host runtime; its scope is not assessed here). The proof records which.

Loader duplication risk: the Go adapter re-implements the loader's negotiation rules. A divergent re-implementation is a real risk. Mitigation is the conformance vectors in item 3; OD-116-5 asks Ozhiva to publish ABI-level vectors, not only wire-level ones (Ozhiva DG-030-003).

### S9 Release pin and verification (D-116-10)

- `ReleasePin` in SST: `ozhiva.release_root_digest`, `ozhiva.trust_policy_ref`, `ozhiva.signer_policy_ref`. No default; start-up fails loud if absent while rendering is enabled.
- Verification is done by Ozhiva's own released tool through `release consume` (`crates/ozhiva-release-tool/src/publish.rs:971`; documented in `docs/Release_Consumption.md`), not re-implemented in Go. Signature and trust logic must not be duplicated. The core refuses to render unless a consume receipt exists for the configured root digest and the bytes it serves match the receipt's file digests (a hash check, not a signature check).
- How Smackerel obtains the released tool without Ozhiva source is open (Ozhiva spec 030 DG-030-004; OD-116-3). Until it is answered, S9 builds against a local layout only.
- The pinned bytes are served from a content-addressed location the consume step writes, never from a copy checked into this repository (R-116-15, R-116-17). A test-key candidate fails `release consume` under a release profile (SCN-116-014). The registry lives on the owner's host and is knb's work (X6). The README says "public" release; the direction says private registry. That tension is the owner's (F-116-RELEASE-01) and is not resolved here.

### S10 and S11 Adapter and rendering (blocked)

- `internal/ozhivahost` owns: one core instance per shell session (state is in memory; core state is lost on restart, so the host rebuilds the surface from records on demand), the action registration built from live app manifests (`actionId`, `argumentSchemaId`, `requiredArgumentKeys`, `demo/core.mjs:389-407`), the resource handle (digest, schema identity, snapshot identity, provenance, expiry, from spec 114's `SnapshotHandle`), and the frame stream endpoint per Ozhiva spec 030's wire contract.
- Render path: shell asks spec 115 for `render(snapshot)` operations; the host submits them to the core; the host serves the DOM/SVG profile output and host-kit module to the browser. Spec 030 FR-030-009 makes "who builds the profile projection request from a core document" blocked on Ozhiva spec 028 scopes 6 and 7. That is a further dependency on X1 and is stated, not assumed.
- Every rendered revision stores `(app version digest, snapshot identity)` (SCN-116-016).
- Prepare from a surface: the core's `actions.prepare` takes the arguments, returns a proposal with `argument_digest`; the host stores values in `approval_proposals`, compares the core's digest with its own `canonjson` digest and refuses on mismatch, and links the Ozhiva proposal id. After execution the host calls `actions.link-receipt` with the receipt reference.
- Failure to bind, pin mismatch or a poisoned module: the shell serves the first-party pages and a named "rendering unavailable" notice; the queue keeps working (SCN-116-007).

---

## Configuration (SST)

New `shell:`, `approvals:` and `ozhiva:` sections in `config/smackerel.yaml`, projected by `scripts/commands/config.sh`, loaded fail-loud:

| Key | Purpose |
|---|---|
| `approvals.proposal_ttl_s` | Proposal expiry |
| `shell.allowed_origins` | Guard origin allowlist, supplied by the deploy adapter |
| `shell.allow_public_bind` | Explicit opt-in to a non-private bind |
| `shell.sse_heartbeat_s` | SSE keep-alive |
| `shell.alerts_enabled`, `shell.alert_sinks` | Optional alerts |
| `ozhiva.rendering_enabled`, `ozhiva.release_root_digest`, `ozhiva.trust_policy_ref`, `ozhiva.signer_policy_ref` | Release pin; required when rendering is on |
| `auth.csrf_signing_key` | Guard key; the SST accessor is BUG-070-001's open item |

No values are chosen here; no `${VAR:-x}` fallback (Gate G028).

## Observability

Metrics with bounded labels: `approvals_proposals_total{class,status}`, `approvals_decisions_total{decision,actor_class}`, `approvals_refusals_total{reason}` (`digest|expired|unregistered|schema`), `approvals_execute_seconds`, `shell_sse_clients`, `shell_mutation_guard_total{outcome}` (reuses the guard's bounded observer), `ozhiva_host_bind_total{outcome}`. No argument values, ids or app names as label values. Audit rows are the detailed trail.

## Security

- P-TRUST: every mutating `/shell` request passes session authentication and the guard (S4), except under the interim OD-116-1 which is weaker and labelled.
- Cookie attributes: HttpOnly and SameSite=Lax are set; `Secure` is set only when `Environment == production` (`web_login.go:84-89`). A tailnet deployment serving TLS needs production mode or a change to that rule; flagged (OD-116-6).
- Argument values appear only on the authenticated confirmation page and in `approval_proposals`. They never appear in alerts, SSE events, logs or metric labels.
- The shell sets CSP as above; templates use `html/template` auto-escaping.
- Anti-confusion: the confirmation page is a separate route and never embedded in a surface frame (`X-Frame-Options: DENY`, `frame-ancestors 'none'`).

### Authorization matrix

| Endpoint | Owner session | No session | Cross-origin page |
|---|---|---|---|
| GET `/shell`, `/shell/queue`, `/shell/queue/{id}`, `/shell/apps/{app}`, `/shell/events` | 200 | redirect to `/login` (browser) or 401 (API/SSE) | n/a |
| POST `/shell/queue/{id}/decision`, POST `/shell/api/proposals` | 200 / 201 | 401 | 403 from the guard |
| POST `/pwa/share` | unchanged | unchanged | unchanged |

Single owner: there are no other roles (non-goal 5).

## Failure Modes

| Failure | Behaviour |
|---|---|
| Digest mismatch at execute | Refused receipt; nothing runs; audit row |
| Snapshot erased or app version retired | Refused; named reason; proposal stays unexecuted |
| Action function fails | Whole transaction rolls back; `failed` receipt in a second transaction |
| SSE client drops | Reconnect with `Last-Event-ID`; missed events replayed from `approval_audit` |
| Telegram down | Logged, counted, ignored |
| Release verification fails | Rendering disabled with a named notice; queue and first-party pages unaffected |
| wazero cannot run the core | Proof fails; routed to design (S8 fallbacks) |
| Core process restarts | Pending proposals persist in Postgres; surfaces are rebuilt on demand |

## Testing And Validation Strategy

Categories from `state.json`: unit, integration, e2e-api, e2e-ui, stress through `./smackerel.sh test ...`. The shell UI tests reuse the Playwright harness (spec 077, `web/pwa/playwright.config.ts`). Nothing below has run.

| Scenario | Type | Location (proposed) | Assertion |
|---|---|---|---|
| SCN-116-001 | integration | `tests/integration/approvals_prepare_test.go` | Arguments and digest stored; status prepared with expiry |
| SCN-116-002 | e2e-ui | `web/pwa/tests/shell_confirm.spec.ts` | A surface-like "Approve" control records nothing; only the decision route does |
| SCN-116-003 | integration | `approvals_digest_test.go` | Altered stored text fails the recompute; nothing executes; refusal audited |
| SCN-116-004 | integration | `approvals_once_test.go` | Two racing approvals: one receipt, second returns it |
| SCN-116-005 | integration | same | Expired proposal cannot be approved |
| SCN-116-006 | unit | `internal/approvals/policy_test.go` | `outbound` never auto-approves; schema forbids such a policy row |
| SCN-116-007 | e2e-api | `tests/e2e/shell_nomodel_test.go` | Gateway, agents, bot stopped; approval still executes |
| SCN-116-008 | integration | `approvals_alert_test.go` | Alerts unconfigured: prepare works, no error |
| SCN-116-009 | e2e-api + e2e-ui | `shell_auth_test.go` | No session: browser 303 to `/login`; API and SSE 401 |
| SCN-116-010 | e2e-api | same | Cross-origin POST: guard 403, no Decision |
| SCN-116-011 | unit | `internal/config/shell_test.go` | Default bind not public; public bind needs explicit setting |
| SCN-116-012 | e2e-api | `pwa_share_regression_test.go` | `/pwa/share` unchanged with guard on `/shell` |
| SCN-116-013 to E05 | integration | `internal/ozhivahost/*_test.go` | Blocked on release; E05 first runs against a test candidate for the proof only |
| SCN-116-018 | e2e-ui | `shell_retirement_test.go` | Page removed only after the acceptance comparison passes |
| Canonical digest | unit | `internal/canonjson/canonjson_test.go` | Escape set, key order, integer form; later Ozhiva vectors |
| Queue throughput and row-lock wait | stress | `tests/stress/approvals_test.go` | Measured, recorded |

Adversarial cases: approve after stored text edited; double submit; decision on an expired proposal; SSE reconnect with a stale `Last-Event-ID`; HTML in an argument value rendered escaped on the confirmation page.

## Complexity Tracking

| Deviation | Simpler alternative | Why rejected |
|---|---|---|
| New `internal/approvals` package | Extend `assistant/confirm` | Conversation-scoped, no digest, no receipt (F-116-CONFIRM-01). |
| Own canonical-JSON port | Store Ozhiva's digest only | Execute-time recheck must work with no Ozhiva (SCN-116-007), so the host computes it. |
| SSE | Poll the queue | Poll costs more and shows stale state; SSE is stdlib and mirrors the demo. |
| Separate shell manifest | Reuse `/pwa/` manifest | Would mix the share target and an authority surface under one service worker scope. |
| Released tool for verification | Re-implement verification in Go | Duplicated trust logic would drift from the release. |
| Execute inside one transaction | Durable `executing` state plus recovery | Fewer states, nothing to recover. |

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Telegram-first approvals | Reversed by the owner (Direction §8, §9). |
| Core in the browser | Authority would sit in the browser; contradicts the demo and Ozhiva Principle 6. |
| Node sidecar running the demo host | Violates Principle 2 unless the owner amends it. |
| MCP Apps first | Breaks the no-AI-authored-script rule when apps supply HTML (Direction §9 corrections). |
| One decision UI in the surface | A surface can only prepare (`action.rs:9-14`). |

## Open Decisions

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-116-1 | Ship the shell on the shared-token session plus a guard before BUG-070-001 closes? | No: wait; interim described, not approved | Owner |
| OD-116-2 | Network exposure | Tailnet-only default | Owner |
| OD-116-3 | How Smackerel obtains `release consume` without Ozhiva source | Unknown; local layout only | Ozhiva 030 DG-030-004, owner |
| OD-116-4 | One installable shell app or two | Two manifests | Owner |
| OD-116-5 | Ozhiva to publish ABI-level vectors so the Go loader is checked against data | Requested | Ozhiva 030 |
| OD-116-6 | `Secure` cookie only in production mode (`web_login.go:89`): a tailnet TLS deployment may need it on | Flag only | `bubbles.plan` with BUG-070-001 |
| F-116-RETIRE-01 | Page-by-page retirement | Cards only, others stay | Owner |
| F-116-SHARE-01 | Auth posture of `/pwa/share` | Unchanged | Owner |
| F-116-RELEASE-01 | "public" versus private release | Not resolved | Owner |
| F-116-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |

## Conflicts Found In spec.md

1. Section 1 says "Sign in with the existing web login" yields a session. It yields the shared token (`web_login.go:186`), so identity in audit rows is not per user until BUG-070-001. R-116-09 already says this; SCN-116-009 and the Success Signal read as if sign-in alone suffices.
2. Section 4 lists specs 054/055 as a "candidate for the optional alert". They are inbound only; F-116-ALERT-01 is resolved to Telegram's existing sender.
3. Section 3 table row "Interactions through `actions.prepare`" and R-116-20 depend on Ozhiva spec 028 scopes 6 and 7 (spec 030 FR-030-009), which the spec does not name.
4. R-116-12 "installable as a PWA" conflicts in practice with the single existing manifest and service worker scope; resolved by a second manifest (OD-116-4).
5. SCN-116-017 says "passes the host wire conformance vectors". Those vectors are a deliverable of Ozhiva spec 030 that does not exist yet (the spec file exists, vectors do not); the proof can compare against the Node loader only until then.
6. Spec 116 treats `/cards` pages as the only parity candidate, but `/admin/invites` (spec 093) is mounted by the card-rewards handler; see spec 117 design.

## Scope Order (input to `bubbles.plan`)

S1 queue core, S2 canonical digest, S5 share regression and bind default and CSP, S6 alert, S7 inventory, S8 wazero proof, S3 shell chrome behind the auth seam, S4 auth wiring (after BUG-070-001 or OD-116-1), then the blocked half S9, S10, S11, S12. S1 to S3, S5 to S8 need no owner input and no release.
