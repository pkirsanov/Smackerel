# Design: 116 App Shell And Approval Queue

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Owner of this artifact:** `bubbles.design`
**Design pass run:** 2026-12-15 by `bubbles.design`, against the Smackerel working tree at `d200fde5` and a read-only view of the Ozhiva repository · **Amended:** 2026-12-16 by `bubbles.design` against `a026ab44` plus the uncommitted `bubbles.ux` sections (owner decisions 1, 4, 5 and 6: D-116-7 rewritten as the network-exposure design, S9 to S11 rewritten for the pre-release channel, release inputs, rendering tiers and the development-candidate mode, MCP Apps later-shape note)
**Requirements:** [spec.md](spec.md) · **Plan of record:** [docs/Direction.md](../../docs/Direction.md) §2 L5, §9 shared contracts, §10 dependencies

**No source file was changed and no test was run by either pass.** Smackerel references are `path:line` reads. Ozhiva references are read-only reads of `/Users/philippekirsanov/Projects/Ozhiva` and nothing in that repository was touched. Nothing here is execution evidence. Statements about wazero come from general knowledge and are **UNVERIFIED** until the proof step. Items marked **PROPOSED** need an owner or peer decision. No earlier design.md exists.

---

## Design Brief

### Current State

There is no approval queue. The nearest code is a conversation-bound confirm card (`internal/assistant/confirm/machine.go:1-40`, three outcomes over `assistant_conversations.pending_confirm`, payload table `043_assistant_confirm_pending.sql`) and a photo action token (`internal/api/photos_actions.go`). Neither keeps arguments and a digest for a later cross-surface decision. Nothing in Smackerel consumes Ozhiva (`go.mod` has no Ozhiva or wazero entry; `grep -i ozhiva internal cmd` is empty). The web login with username and password verifies credentials and then sets the cookie to the shared token, `token = d.AuthToken` (`internal/api/web_login.go:186`). `webAuthMiddleware` admits only that shared token from the header or the cookie (`internal/api/router.go:915-956`, comparison at `:937`). The per-user authenticator (`internal/auth/request_authenticator.go:118`) and the mutation guard (`internal/api/mutation_trust_guard.go:130,314`) have no non-test caller, and BUG-070-001 is `blocked`. There is no server-sent-event code in Smackerel (`grep text/event-stream internal cmd` is empty).

### Target State

A first-party, server-rendered Go shell mounted under `/shell`, with a persisted approval queue behind it. The queue holds argument values and their digest, shows them in a host-rendered confirmation, executes once, links a receipt, and works with no agent, no model and no Telegram. The core is safe on any network: it starts only when the SST declares its exposure and the preconditions for that exposure hold (D-116-7). Rendering Ozhiva surfaces is added later by a Go host adapter and the released host kit, consumed from a pinned pre-release; a dev-only development-candidate mode exercises rendering before that on non-production hosts (D-116-15). Unblocked scopes come first.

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

D-116-1 to D-116-17 below. Added 2026-12-16: D-116-7 (network exposure, rewritten), D-116-10 (release pin, rewritten), D-116-15 (consumption modes and the development candidate), D-116-16 (how the verified layout reaches the host), D-116-17 (release tool bundle platform).

### Open Questions

Auth posture before BUG-070-001 (OD-116-1), how a consumer obtains the release tool (OD-116-3, from Ozhiva DG-030-004; D-116-17 states what Smackerel needs), the PWA retirement list (F-116-RETIRE-01, owner), the share route under `private_network` (F-116-SHARE-01, owner), and the development-candidate sunset date (OD-116-7, owner). OD-116-2 and OD-116-6 are resolved. See [Open Decisions](#open-decisions).

---

## What Is Blocked, And What Is Not

State this first and order scopes by it.

| Scope (proposed order) | Blocked on an Ozhiva release? | Blocked on BUG-070-001? | Needs owner input? |
|---|---|---|---|
| S1 Approval queue core: tables, state machine, digest, execute-once, receipts, audit | No | No | No |
| S2 Canonical digest library and Ozhiva-compatibility vectors (test side) | Final proof needs a release or vectors | No | No |
| S3 Shell chrome: sign-in redirect, app list, queue page, confirmation page, SSE for queue changes | No | Needs session seam (D-116-3) | OD-116-1 |
| S4 Auth wiring: per-user session plus mutation guard on `/shell` | No | **Yes** (or OD-116-1 interim) | Yes |
| S5 Share-to-capture regression guard, exposure-readiness gate over the whole router, cookie and rate-limit rules, CSP | No | The `public` preconditions need per-user auth, so a `public` start cannot pass until BUG-070-001 closes; `private_network` is not blocked | F-116-SHARE-01 (`private_network` only) |
| S6 Optional alert (Telegram) | No | No | No |
| S7 Retirement inventory and replacement plan | No | No | F-116-RETIRE-01 |
| S8 Wazero host proof: core module under Go with the ABI | Mechanism provable against a development candidate (D-116-15) on a non-production host; shipped build needs a release | No | No |
| S9 Release pin and verification at start-up, consumption modes | Release mode needs a pre-release to run against; logic buildable against a local layout; development-candidate mode needs an Ozhiva development candidate kit (proposed X7) | No | HC-1 to HC-7, HC-9 (Ozhiva); OD-116-7 sunset date |
| S10 Go Ozhiva host adapter and host-kit serving | **Yes** (X1) | No | Same |
| S11 Rendering app screens and `actions.prepare` from surfaces | **Yes** | No | Same |
| S12 Old page retirement at parity | Partly (pages tied to rendered screens wait) | No | Per page |

S1, S2, S5, S6, S7 and S8 can start now. S3 and S4 start now only up to the auth seam. S9 to S11 cannot finish without a release. A test-key candidate is not a release. **Superseded 2026-12-16:** the earlier sentence "a dev-only exception to consume one is a PROPOSAL the owner has not approved" no longer holds. Owner decision 4 delegated it ("same as 3", that is "design for best long term and what makes sense in v1", owner-stated 2026-12-16), and D-116-15 designs it as the development-candidate mode. Evidence produced in that mode never closes a release DoD item.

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
 browser (phone / second machine; any network the deploy adapter exposes; first deployment: the tailnet)
   │  HTTPS (deploy adapter's edge terminates TLS, adds HSTS)        no AI-authored script
   ▼
 Smackerel core (Go; loopback or private bind; exposure-readiness gate at start-up)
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

**Foundation policies:** P-HOSTCONFIRM, P-DIGEST, P-ONCE, P-EXPIRE, P-CLASS, P-NOSCRIPT, P-PIN, P-TRUST, P-OPTIONAL, P-EXPOSURE-READY (replaces P-DEFAULTPRIVATE, owner decision 6), P-TESTTIER (spec 116 §5.3).

**Extension points:** `AlertSink` implementations, action registry entries from app manifests, `SurfaceHost` implementations (Ozhiva now; MCP Apps later, not in this spec, see [Later: MCP Apps](#later-mcp-apps-not-v1)), app-neutral platform pages contributed by other platform specs (spec 118's captures-due section and Sources page mount under `/shell` with the same session and guard).

## Concrete Implementations

| Consumer | Implementation |
|---|---|
| Alert channel | `TelegramAlertSink` calling `Bot.SendAlertMessage` (`internal/telegram/bot.go:1290`) |
| Surface host | `OzhivaHost` in `internal/ozhivahost` (blocked half) |
| First app | card-rewards `activate-offer` action (spec 117) |

### Variation Axes

- **Decision source:** owner session, or recorded owner policy (class `none`/`self` only).
- **Proposal origin:** first-party shell control (S1 to S6) or Ozhiva `actions.prepare` from a rendered surface (S11).
- **Alert channel:** none, Telegram, or a later sink.
- **Surface host:** none (first-party pages only), Ozhiva host, or (later, not v1) an MCP Apps projection.
- **Network exposure:** `private_network` or `public`. Differs in the start-up preconditions, the share route's auth and the health detail (D-116-7).
- **Ozhiva consumption mode:** `release` (pre-release or public channel) or `dev-candidate`. Differs in integrity basis, allowed environments and the page notice (D-116-15).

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
6. Run the action Function (spec 115, pure, bounded by `apps.run_wall_time_ms`). Validate the returned write set against the target schemas. (2026-12-16) The executor allocates the `receipt_id` before this call and passes an execution context `{proposal_id, decision_id, receipt_id, decided_at, actor_class}` as a recorded input, so a write can carry the provenance of the decision that caused it (spec 117 `offer.record_activation` needs this). The context is part of the Run's recorded input, so replay is unchanged.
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
| `/shell/apps/{app}` | GET | App screen (S11; before then the Tier 1 first-party record view, R-116-35) | session |
| `/shell/captures`, `/shell/sources`, `POST /shell/captures/{app}/{source}/skip` | GET, POST | Spec 118 platform pages (captures due, acquisition status, skip); handlers owned by spec 118 design D-118-12, mounted here | session (+ guard on POST) |
| `/pwa/share` | POST | Share target, behaviour unchanged; auth per `pwa.share_requires_session` (D-116-7g) | none today (spec 033); session under `public` |

The shell mounts outside `/api` so the `/api` throttle (`router.go:80`) does not govern long-lived SSE. All pages are server-rendered with `html/template`; CSP is `default-src 'self'; script-src 'self'` with no inline script and no `unsafe-eval` (P-NOSCRIPT). The only script a page loads is first-party shell JS served from the core; once S11 lands, the released Ozhiva host-kit module is added from the pinned release path (D-116-9).

### D-116-3 Auth seam

The shell asks for a `ShellSession` through one interface (`Session(r) (ShellSession, ok)`), so the same handlers work with either authenticator. Two states:

- **Target (spec R-116-09):** per-user session from `RequestAuthenticator`, plus `MutationTrustGuard` on every mutating `/shell` route. This needs BUG-070-001 closed: login must mint the proof and set `smackerel_csrf`, the guard needs the `csrf_signing_key` from SST, and the config accessor is the open coordination item. The route-level mount belongs to spec 116; the login minting and key accessor belong to BUG-070-001.
- **Interim (OD-116-1, PROPOSED, not approved):** `webAuthMiddleware` session (shared token) plus a guard instance fed by `StaticCSRFKeyProvider` from an SST key and a proof minted by a shell-only sign-in step. Weaker: every shared-token session is one identity, the proof binds `sub = "shared"` with an empty `jti` (`session.go:36-48`), so Decision `actor_id` can only say `owner` with `auth_source = shared_token`. It is acceptable only under `network.exposure: private_network` and only if the owner says so. Under `public` the exposure-readiness gate refuses to start while the shared-token browser path is on (D-116-7), so the interim posture cannot run there. (Text corrected 2026-12-16: it said "single-owner tailnet-only instance", which owner decision 6 replaced.)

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

### D-116-7 Network exposure (P-EXPOSURE-READY; rewritten 2026-12-16, resolves OD-116-2)

**Superseded text.** The 2026-12-15 version of this decision was "Tailnet-only default (P-DEFAULTPRIVATE)": refuse a wildcard bind unless `shell.allow_public_bind` is `true`. Owner decision 6 replaced it. `shell.allow_public_bind` is withdrawn; exposure is declared, never inferred from the bind.

**Owner decision 6, owner-stated 2026-12-16** (verbatim except that the host name is replaced by a placeholder, because the product deployment boundary forbids it in this repository): "we need normal network operations in general, starting from tailscale network as `<deploy-host>` hosted there".

**Principle.** The core is safe on any network it is placed on. Network position is never trust: no route skips authentication because of the peer's address. The deploy adapter (knb) chooses the exposure and owns the edge (TLS, certificate, DNS name, proxy). The product enforces the preconditions for the exposure the adapter declares, and refuses to start when they are not met. The first deployment is `private_network` on the tailnet on the owner's deploy host: the core binds loopback (`runtime.host_bind_address`, `config/smackerel.yaml:40-53`) and the knb-owned deploy adapter's host reverse proxy on the tailnet interface terminates TLS with a Tailscale certificate and adds HSTS (deploy adapter, checked 2026-12-16).

#### D-116-7a SST keys (answers F-116-NET-01 and UX-116-R5)

| Key | Values | Purpose | Set by |
|---|---|---|---|
| `network.exposure` | `private_network` \| `public` | The declared exposure. No default; absent fails start-up. | Deploy adapter |
| `network.internal_peer_cidrs` | list of CIDRs | Peers that may reach the core over plain HTTP besides loopback and the edge (the compose network, for internal service calls and metric scrapes). They still authenticate; this is a transport rule, not trust. | Deploy adapter |
| `runtime.trusted_proxies` (existing, `config/smackerel.yaml:86`) | list of CIDRs | The edge proxy as the core sees it. Required non-empty under `public`; every entry must parse under any exposure. | Deploy adapter |
| `shell.allowed_origins` | list of `https://` origins | Mutation guard origin allowlist and the shell's public origin(s). Every entry must be `https://` under any exposure; no wildcard. | Deploy adapter |
| `auth.shared_token_browser_enabled` (new) | `true` \| `false` | Whether a browser session may carry the shared token: the `webAuthMiddleware` shared-token admission (`internal/api/router.go:924-941`) and the credential login that sets the cookie to the shared token (`internal/api/web_login.go:186`). No default. | Deploy adapter |
| `auth.production_shared_token_fallback_enabled` (existing) | `true` \| `false` | Bearer API fallback to the shared token in production (`router.go` branch 2 comment at `:967-970`). | Deploy adapter |
| `auth.enabled` and `auth.signing.active_private_key` (existing) | | Per-user PASETO is active exactly when both are set (`perUserActive`, `router.go:1007`). | Deploy adapter (key is a managed secret) |
| `auth.csrf_signing_key` | secret | Mutation guard key; its accessor is BUG-070-001's open item. | Deploy adapter (managed secret) |
| `pwa.share_requires_session` (new) | `true` \| `false` | Whether `POST /pwa/share` needs a signed-in session. No default. `true` is required under `public`; under `private_network` the owner decides (F-116-SHARE-01) and today's behaviour is `false`. | Deploy adapter, from the owner's decision |
| `http.rate_limits.*` | integers | D-116-7e. | Deploy adapter (values live in the SST, not in code) |

#### D-116-7b Start-up exposure-readiness gate (R-116-22, R-116-31, SCN-116-011)

The gate runs after the router is built and before the listener opens. It evaluates every precondition, collects **every** unmet item, prints them in the `RefusalMessage` shape from spec.md "Start-up refusal messages", logs the same text, increments `startup_refusals_total{reason}`, and exits non-zero. Secret values and hostnames are never printed. Order: exposure declared, then consumption mode (D-116-15), then the preconditions below.

| # | Precondition | `private_network` | `public` | Key named in the refusal |
|---|---|---|---|---|
| 1 | Exposure declared | required | required | `network.exposure` |
| 2 | Some authentication is configured: not (`runtime.auth_token` empty and per-user inactive). This removes the dev admit-all branches (`router.go:924-927` web, `:1009-1032` bearer) from any declared exposure. | required | required | `runtime.auth_token`, `auth.enabled` |
| 3 | Every `shell.allowed_origins` entry is `https://`, non-empty, no wildcard | required | required | `shell.allowed_origins` |
| 4 | Every `runtime.trusted_proxies` and `network.internal_peer_cidrs` entry parses (today a bad entry is logged and dropped, `internal/api/realip.go:55-68`) | required | required | `runtime.trusted_proxies`, `network.internal_peer_cidrs` |
| 5 | Every route is in the inventory (D-116-7g); an un-inventoried route without an auth middleware refuses | required | required | "code: not a config value" |
| 6 | Mutation guard mounted on every cookie-authenticated mutating route (checked from the same inventory) | required once BUG-070-001 closes; reported as a warning before | required | "code: not a config value" |
| 7 | Per-user auth active | warning in production | required | `auth.enabled` |
| 8 | Shared-token browser path off | warning in production; `/shell/*` never accepts it in any exposure | required | `auth.shared_token_browser_enabled`, `auth.production_shared_token_fallback_enabled` |
| 9 | Trusted proxies non-empty | not required | required | `runtime.trusted_proxies` |
| 10 | Share route authenticated | owner decision (F-116-SHARE-01) | required | `pwa.share_requires_session` |
| 11 | Session cookies Secure | follows from 3 and D-116-7d | required (reported if 3 fails) | `shell.allowed_origins` |
| 12 | Guard key set | required once BUG-070-001 closes | required | `auth.csrf_signing_key` |
| 13 | Ozhiva consumption mode is `release` | not required | required (a development candidate is never public, D-116-15) | `ozhiva.consumption_mode` |

**Decision on F-116-NET-01 (shared-token browser path under `private_network` in production).** It is not refused at start-up yet, because today it is the only browser sign-in for the 29 kept pages (`webAuthMiddleware`, `router.go:915-956`) until BUG-070-001 makes per-user sessions work there. The gate logs a warning and counts `exposure_gate_warnings_total{item="shared_token_browser"}`. The shell (`/shell/*`) never accepts a shared-token session in any exposure (R-116-09). When BUG-070-001 closes, the adapter sets `auth.shared_token_browser_enabled: false` for production and item 8 becomes required for `private_network` too; `bubbles.plan` records that as a step of the scope that closes on BUG-070-001.

#### D-116-7c TLS at the edge, plain HTTP only from known peers (R-116-23)

- The core never terminates TLS. The edge terminates TLS and adds HSTS. Under `public` the certificate must be publicly trusted and the DNS name owned by the adapter. Tailscale HTTPS publishes machine names in public Certificate Transparency logs (https://tailscale.com/kb/1153/enabling-https, checked 2026-12-16); choosing it is the adapter's call.
- A request is accepted only from: a loopback peer; a peer in `runtime.trusted_proxies` that sends `X-Forwarded-Proto: https`; or a peer in `network.internal_peer_cidrs`. Anything else gets `421` with code `direct_peer_refused`, is logged and counted. This is how "the core does not serve plain HTTP to non-loopback peers" works when the edge reaches the core through a container network.
- `realip.go` today overwrites `r.RemoteAddr` and loses the TCP peer (`internal/api/realip.go:77-90`). It is changed to keep the original peer and a "via trusted proxy" flag in the request context, so the HTTPS decision and the audit can use them.

#### D-116-7d Cookies (R-116-26, SCN-116-025; closes OD-116-6)

- A request is secure when `r.TLS != nil` or it came via a trusted proxy with `X-Forwarded-Proto: https`. The `runtime.environment` value no longer decides `Secure` (today: `web_login.go:89`).
- On a secure request the session cookie is `__Host-smackerel_session` and the guard's companion cookie is `__Host-smackerel_csrf` (today `smackerel_csrf`, `mutation_trust_guard.go:73`): `Secure`, `HttpOnly` (session cookie), `SameSite=Lax`, `Path=/`, no `Domain` (https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie, checked 2026-12-16).
- On a plain-HTTP loopback request (a developer laptop) the names drop the prefix and `Secure`. Such a request can only come from loopback (D-116-7c).
- The old name `auth_token` (`web_login.go:57`) is not read after the change: no fallback. The owner signs in once more after the upgrade. Readers to change: the cookie fallback in `extractBearerToken` and the cookie check in `webAuthMiddleware` (`router.go:937`).
- `SameSite=Lax`, not `Strict`, so the queue link in an alert opens signed in; cross-site POSTs are stopped by `SameSite=Lax` and the mutation guard.

#### D-116-7e Rate limits (R-116-27, SCN-116-026)

| Key | Applies to | Keyed on | Today |
|---|---|---|---|
| `http.rate_limits.oauth_per_ip_per_min` | `/auth/{provider}/start`, `/auth/{provider}/callback`, `/v1/connectors/drive/oauth/callback` | client IP | 10/min hard-coded on the first two (`router.go:450`); none on the drive callback (`router.go:661`) |
| `http.rate_limits.web_auth_per_ip_per_min` | `POST /v1/web/login`, `/v1/web/logout`, `/v1/web/register` | client IP | 20/min hard-coded (`router.go:464`) |
| `http.rate_limits.share_per_ip_per_min` | `POST /pwa/share` | client IP | none |
| `http.rate_limits.public_probe_per_ip_per_min` | `/ping`, `/readyz`, `/api/health`, `/login`, `/register`, `/assistant`, static files | client IP | none |
| `http.rate_limits.mutation_per_principal_per_min` | every authenticated mutating route under `/api`, `/v1` and `/shell` | principal | none |
| `http.rate_limits.decision_per_principal_per_min` | `POST /shell/queue/{id}/decision` (in addition to the mutation limit) | principal | new route |

- The existing values (10 and 20) move into the SST unchanged; code has no default.
- **Client IP.** `realip.go` takes `True-Client-IP`, then `X-Real-IP`, then the **leftmost** `X-Forwarded-For` entry (`internal/api/realip.go:122-147`). A client controls the leftmost entry when the edge appends to the header, so it can dodge a per-IP limit. Changed to: ignore `True-Client-IP` and `X-Real-IP`; take the rightmost `X-Forwarded-For` entry that is not inside `runtime.trusted_proxies`. Whether the adapter's proxy appends or overwrites the header is UNVERIFIED; the rightmost-untrusted rule is correct either way.
- **Principal.** The per-user session's user id. A shared-token session keys on `shared:<client IP>`; a bootstrap session on `bootstrap`.
- The global `middleware.Throttle(100)` on `/api` (`router.go:80`) stays as a concurrency cap; it is not a rate limit.
- Library: the existing `go-chi/httprate` (`router.go:13`), `LimitByIP` and a principal key function. It is per process, which fits one core instance. Refusals count `http_rate_limited_total{limit}`.

#### D-116-7f Trusted proxies (R-116-28)

`runtime.trusted_proxies` must name the edge as the core sees it (on the first deployment, the container network address of the host proxy). Required under `public`. Under any exposure a malformed entry refuses start-up instead of being dropped.

#### D-116-7g Unauthenticated surface inventory (R-116-29)

Every route is registered through an inventory helper that records `(method, pattern, auth_kind, guard)`. At start-up `chi.Walk` lists the mounted routes; a route missing from the inventory refuses start-up (gate item 5). The public part of the inventory, with a decision per exposure:

| Route | Source | `private_network` | `public` |
|---|---|---|---|
| `/ping` | `router.go:45` (`middleware.Heartbeat`) | keep | keep; probe rate limit |
| `/metrics` | `router.go:73` (unauthenticated today) | keep (internal scrape) | **bearer with scope `metrics:read`**; the adapter configures the scrape credential |
| `/readyz` | `router.go:77` | keep | keep; probe rate limit |
| `/api/health` | `router.go:83`; returns per-service detail (`internal/api/health.go:459` onward) | keep detail | unauthenticated callers get `{"status":...}` only; detail needs a session |
| `/auth/{provider}/start`, `/auth/{provider}/callback` | `router.go:451-452` | keep; per-IP limit | keep; per-IP limit |
| `/v1/connectors/drive/oauth/callback` | `router.go:661` | keep; add per-IP limit | keep; per-IP limit |
| `POST /v1/web/login`, `/v1/web/logout`, `/v1/web/register` | `router.go:465-469` | keep; per-IP limit | keep; per-IP limit |
| `/login`, `/register` pages | `router.go:476,480` | keep | keep; probe rate limit |
| `/assistant` (302 to the PWA page) | `router.go:486` | keep | keep |
| `/admin_ui_static/*`, `/pwa/*` static files | `router.go:487,547` | keep (static, no data) | keep |
| `POST /pwa/share` | `router.go:546` | `pwa.share_requires_session` (owner, F-116-SHARE-01) | session required; per-IP limit |

Everything else is authenticated. A new route that is meant to be public is added to this table by a design change, not by a code change alone.

**Open technical point on the share route.** Whether the installed PWA's OS share sheet sends the `SameSite=Lax` session cookie with its `POST /pwa/share` navigation is UNVERIFIED. If it does not, a `public` deployment's share target would land on the sign-in page and lose the shared text. S5 includes an e2e check on the owner's phone browser before `public` is used; until it passes, the adapter must not declare `public`.

#### D-116-7h ML sidecar and infrastructure ports (R-116-30)

The product documents, in `docs/Deployment.md` at delivery, that the ML sidecar, PostgreSQL, NATS and other infrastructure ports must stay inside the private network under every exposure. The deploy adapter currently makes the ML sidecar reachable on the tailnet with basic auth; that is deploy-adapter scope (F-116-EDGE-01, knb), not product code.

#### D-116-7i Audit (R-116-32)

Authentication events (login success and failure, logout, token refusal, guard refusal, rate-limit refusal, `direct_peer_refused`) log `auth_event` with actor (user id, `shared` or `anonymous`), client IP, TCP peer, route family and outcome. `approval_decisions` gets `source_addr`. Tokens, cookies and passwords are never logged.

### D-116-8 PWA installability

The existing manifest (`start_url /pwa/`, service worker scope `/pwa/`, `web/pwa/app.js:12`) is left alone because it owns `share_target`. The shell gets its own manifest (`start_url /shell/`, `scope /shell/`) and no service worker caching of authority pages, so SSE and approvals are never served from cache. Two installable apps on one origin is acceptable; whether the owner wants one is OD-116-4. R-116-12 is "MAY", so this is deferrable.

### Share-to-capture (S5)

No change to the share handler's behaviour (`internal/api/router.go:545-547`, `pwa.go`). Add regression tests: `POST /pwa/share` with form fields still renders the capture page with its nonce CSP; the same request with a foreign Origin is still served (spec 033 behaviour); mounting the guard on `/shell` does not touch `/pwa/*`. (2026-12-16) The route gains one switch, `pwa.share_requires_session` (D-116-7g): `true` is required under `public`; under `private_network` the value is the owner's (F-116-SHARE-01) and `false` keeps today's behaviour. S5 also carries the exposure-readiness gate (D-116-7b), the cookie rule (D-116-7d), the rate limits (D-116-7e) and the realip change (D-116-7c, D-116-7e).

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

1. A built `ozhiva_embedding_bridge.wasm` and its contract. The wasm is built by `./ozhiva.sh` (`ozhiva.sh:231`); `dist/` is not present in the Ozhiva tree today. For the proof, a development candidate consumed in `dev-candidate` mode on a non-production host is enough (D-116-15). A shipped build needs the released bytes.
2. A Go implementation of the loader's protocol, in this repository, from the public contract: instantiate with no imports (`index.ts:75`); check the nine exports (`boundary.ts:35-60`); read `ozhiva_abi_version` first and refuse on mismatch; grow one page of memory for scratch (`boundary.ts:189`); call `ozhiva_abi_contract` and read the (address, length) pair; compare boundary name and version; then `ozhiva_instance_create` with the canonical create request (`actions`, `configuration`, `contract`, `hostApplicationPolicy`, `resources`, `demo/core.mjs:422-431`); `ozhiva_call` per request; `ozhiva_inventory`; free after every crossing; treat a trap as poisoning the module (`boundary.ts:502,531,667`).
3. Ozhiva's own conformance vectors for the host wire contract (spec 030, FR-030-004/005) so the Go implementation is checked against language-neutral data, not against my reading of TypeScript. Until they exist, the proof can only compare Go output with Node-loader output on the same requests, which is weaker.
4. Measurements: instantiate time, call latency, allocation balance returning to its start value after each call (`ozhiva_allocation_balance`).

**Pass:** the Go adapter binds the module, creates an instance, runs the demo's call set with byte-identical responses to the Node loader, returns `ozhiva_allocation_balance` to its pre-call value, and refuses a version-mismatched module with no allocation. **Fail:** route to design with the fallbacks below. wazero's ability to run a no-import module with exported memory and `memory.grow` is **UNVERIFIED** here; the proof settles it.

**Fallbacks if wazero cannot run it.** (a) A second pure-Go engine is not assumed to exist and none is named here. (b) Run the Node demo-style loader as a sidecar process: rejected by constitution Principle 2 unless the owner explicitly amends it, so it is an owner decision, not a fallback this design may take. (c) Wait for Ozhiva to provide a native host runtime (Ozhiva spec 003 is the native host runtime; its scope is not assessed here). The proof records which.

Loader duplication risk: the Go adapter re-implements the loader's negotiation rules. A divergent re-implementation is a real risk. Mitigation is the conformance vectors in item 3; OD-116-5 asks Ozhiva to publish ABI-level vectors, not only wire-level ones (Ozhiva DG-030-003).

### S9 Release pin and verification (D-116-10, rewritten 2026-12-16)

**Owner decisions used here, owner-stated 2026-12-16.** Decision 5, verbatim: "private would be just pre-release available to smackerel". Decision 4, verbatim: "same as 3", where decision 3 is "design for best long term and what makes sense in v1".

- **Pre-release channel (decision 5, closes F-116-RELEASE-01).** The release Smackerel consumes in v1 is a full Ozhiva release (immutable, owner production key, release profile) distributed only through the owner's private registry as a pre-release; Ozhiva's public release comes later and is Ozhiva's. The channel is a distribution property, not a version suffix: Ozhiva's version type is a strict `MAJOR.MINOR.PATCH` with "no pre-release or build suffix" (Ozhiva `crates/ozhiva-release-contract/src/baseline/version.rs:10-11`, read 2026-12-16). Smackerel pins and verifies a pre-release exactly like a public release (R-116-34, SCN-116-027). `ozhiva.release_channel` is shown in the footer and written to the audit; it never changes the verdict.
- **Release inputs (R-116-33), all from the SST, no defaults, fail loud when rendering is enabled:** `ozhiva.release_root_digest`, `ozhiva.trust_policy_ref`, `ozhiva.signer_policy_ref`, `ozhiva.release_channel` (`pre-release` \| `public`), `ozhiva.registry_coordinate` (supplied by the deploy adapter as an opaque string for display and audit; the core never dials it and no hostname appears in this repository), `ozhiva.release_tool_digest`, plus the delivery paths of D-116-16.
- **Verification** is done by Ozhiva's own released tool with `release consume --source layout:<dir> --root <digest>` under the release profile with the production trust policy and signer policy (Ozhiva 031 design "Network and Consumer Path", v1 path step 2; `--source layout:` parsing at Ozhiva `crates/ozhiva-release-tool/src/publish_cli.rs:83`; profile handling at `:50-75`; documented in Ozhiva `docs/Release_Consumption.md`), not re-implemented in Go. Signature and trust logic are not duplicated. Before running the tool the core checks its SHA-256 against `ozhiva.release_tool_digest` and refuses on mismatch. The core refuses to render unless a consume receipt exists for the configured root digest and the bytes it serves match the receipt's file digests (a hash check, not a signature check).
- A test key is refused under the release profile with `anchor_untrusted_test_key` (Ozhiva `crates/ozhiva-release-tool/src/trust.rs:378-384`), so a development candidate can never pass this path (SCN-116-014).
- The pinned bytes are served from the content-addressed directory the consume step writes (`ozhiva.consume_cache_dir/<root digest>/`), never from a copy checked into this repository (R-116-15, R-116-17). The registry lives on the owner's host and is knb's work (X6).
- How Smackerel obtains the release tool without Ozhiva source stays open (OD-116-3, Ozhiva DG-030-004). D-116-17 states what Smackerel needs from that answer.

### Rendering tiers (owner decision 4; R-116-35 to R-116-39)

| Tier | Mode and keys | Where | What its evidence can close |
|---|---|---|---|
| 1 Contract | `ozhiva.rendering_enabled: false`. Render output validated against the local operation-kind stub (spec 115 D-115-9); `/shell/apps/{app}` shows a first-party record view. No Ozhiva code runs. | Any host | Render function, snapshot binding, queue. Never rendering. |
| 2 Development candidate | `ozhiva.rendering_enabled: true`, `ozhiva.consumption_mode: dev-candidate` (D-116-15) | Developer and disposable test hosts only | The Go host adapter and the browser mechanism. Never a release DoD item. |
| 3 Release | `ozhiva.rendering_enabled: true`, `ozhiva.consumption_mode: release` | Any host, including production | Everything, including the v1 rendering DoD |

### D-116-15 Consumption modes and the development candidate (aligned with the Ozhiva coordinator's design, brief section G)

- **Key.** `ozhiva.consumption_mode` with values `release` \| `dev-candidate`, no default. It is required at every start-up, also when rendering is off, so the mode is always explicit. (spec.md R-116-36 to R-116-38 still say `ozhiva.consumption_profile` with `release` \| `test` and an "Unreleased test build" banner; the design uses the Ozhiva-aligned names that `bubbles.ux` already drew. Routed to `bubbles.analyst` as UX-116-R1.)
- **What a development candidate is.** Ozhiva's "development candidate kit": a verified candidate layout signed with test keys under one fixed public label, plus a development tool bundle built with the Cargo feature `release-test-support`, each named by digest, delivered only through a separate `ozhiva/dev-candidates` registry repository or a layout copy (Ozhiva coordinator design, not yet committed in Ozhiva; `release-test-support` itself is verified at Ozhiva `crates/ozhiva-release-tool/Cargo.toml:22` and the `test:<label>` profile at `publish_cli.rs:60-72`).
- **Integrity rests only on pinned digests.** Test keys derive from public labels (`TestKeyAuthority::derive(label, ...)`, `publish_cli.rs:63`), so a test signature proves nothing. The core pins `ozhiva.dev_candidate_root_digest` and `ozhiva.dev_tool_digest`, checks the tool's SHA-256 before running it, runs `release consume --profile test:<ozhiva.dev_candidate_label> --source layout:<dir>`, and then requires the consumed root digest to equal the pin. A mismatch refuses rendering.
- **Refused at start-up** when `runtime.environment` is `production` (SCN-116-022), when `network.exposure` is `public` (gate item 13), or when the current date is past `ozhiva.dev_candidate_sunset_date`. Each refusal uses the `RefusalMessage` shape. **Deploy-adapter obligation:** the knb production adapter refuses to set `dev-candidate` mode (Ozhiva 031 design "Smackerel-side controls" item 5; spec.md R-116-36). This is knb's work, not product code, and the core's own refusals hold whatever the adapter does.
- **Persistent notice.** Every `/shell` page, including sign-in and error pages, shows the first-party `ShellNotice` "Development candidate, not a release" with the candidate root digest (12 characters) and "Nothing shown here counts as v1 acceptance evidence", rendered by the shell, never by a surface, with no dismiss control (spec.md wireframe "Development candidate notice"). The footer shows `Ozhiva: dev-candidate · <digest>`; under `release` it shows `Ozhiva: <version> · <channel> · <digest>`.
- **Every rendered revision** records `consumption_mode` and the consumed root digest next to `(app version digest, snapshot identity)`.
- **Evidence never closes a release DoD item (R-116-39, SCN-116-024).** The mechanism: every test that backs a release DoD item (SCN-116-013 to SCN-116-017, plan SCOPE-12 to SCOPE-14 completion) asserts the footer mode `release` and a consume receipt under the release profile as its first step. Run on a development-candidate host, those tests fail by design. `bubbles.plan` writes that assertion into those DoD items.
- **Sunset.** The exception ends when the first pre-release is published or on `ozhiva.dev_candidate_sunset_date`, whichever comes first. The Ozhiva coordinator proposes 2027-03-31; that date is **PROPOSED, the owner sets it** (OD-116-7; Ozhiva OD-031-7). After the first pre-release, a scope removes the `dev-candidate` mode and its keys.

### D-116-16 How the verified layout reaches the Smackerel host (decided: deploy adapter step)

**Decision.** Transport is a deploy-adapter (knb) step; verification is a Smackerel start-up step. This is the v1 consumer path in Ozhiva 031 design "Network and Consumer Path" (Ozhiva FR-031-017; spec.md R-116-34). The adapter copies the pinned root and every referrer with an OCI client over the tailnet, with TLS, from the read-only edge into a dedicated local OCI image layout (one layout per root), and places it and the pinned tool bundle in read-only directories it mounts into the core container: `ozhiva.layout_dir` and `ozhiva.tool_dir`. At start-up the core checks the tool digest, runs `release consume --source layout:<ozhiva.layout_dir> --root <pinned root digest>` with the production trust policy and signer policy, compares the consumed root digest with the pin, and writes the receipt into `ozhiva.consume_cache_dir`. It never trusts the adapter's own checks. Verification does not depend on the network: an object altered in transit refuses on any network (Ozhiva FR-031-017, BS-031-017).

**Caveat (not yet proven).** That a layout written by a standard OCI client consumes is Ozhiva proof PS-031-18, not yet run. The layout must meet LR-1 to LR-5 (Ozhiva `specs/031-single-owner-release-enablement/design.md`, "Layout written by another tool"): blobs named by their SHA-256 with no symlinks (LR-1), nothing else in `blobs/sha256/`, so no partial files or `.DS_Store` (LR-2), every blob at most 512 MiB (LR-3), referrers copied with their `subject` naming the root (LR-4; a client that skips referrers refuses), and original bytes with no manifest conversion (LR-5). Until PS-031-18 passes, the adapter's copy step names no client; once it passes, the adapter uses the clients and flags PS-031-18 records.

**Why not a Smackerel start-up fetch.**

1. Ozhiva's registry client is loopback-only (Ozhiva Direction P9, per the Ozhiva coordinator), and no registry client change is on the v1 path; a fetch from the core would need a new client.
2. Transport details are deployment-specific (host names, ports, credentials). They must not enter this repository; the adapter already owns them.
3. Integrity does not depend on transport: `release consume` verifies the root digest and signatures, and the pins live in the SST.
4. The core restarts with no outbound network and no registry availability dependency.
5. It keeps the core's egress list short; the core gains no registry egress to approve.

**Cost.** A new layout needs an adapter run before a restart. That is acceptable: a pin change is a deliberate deploy action anyway.

### D-116-17 Release tool bundle platform

The core image is `FROM alpine:3.22 AS core` (`Dockerfile:42`), a musl system. Smackerel needs the release tool and the development tool bundle for `linux-amd64` and `linux-arm64`, statically linked against musl, so they run in that image without extra libraries and on both host architectures the owner uses (the Linux amd64 host and arm64 Docker on the MacBook, spec 115 design proof step). The Ozhiva coordinator proposes exactly these two platforms. The bundle is delivered by the adapter (D-116-16), pinned by digest, and not baked into the Smackerel image, so a pin change does not need a Smackerel rebuild. Ozhiva decided these two tuples, statically linked against musl (Ozhiva FR-031-018), with source-free delivery (Ozhiva FR-031-014), on 2026-12-17; the bundle producer is still Ozhiva's to build and prove (OD-116-3, partly answered).

### S10 and S11 Adapter and rendering (blocked)

- `internal/ozhivahost` owns: one core instance per shell session (state is in memory; core state is lost on restart, so the host rebuilds the surface from records on demand), the action registration built from live app manifests (`actionId`, `argumentSchemaId`, `requiredArgumentKeys`, `demo/core.mjs:389-407`), the resource handle (digest, schema identity, snapshot identity, provenance, expiry, from spec 114's `SnapshotHandle`), and the frame stream endpoint per Ozhiva spec 030's wire contract.
- Render path: shell asks spec 115 for `render(snapshot)` operations; the host submits them to the core; the host serves the DOM/SVG profile output and host-kit module to the browser. Spec 030 FR-030-009 makes "who builds the profile projection request from a core document" blocked on Ozhiva spec 028 scopes 6 and 7. That is a further dependency on X1 and is stated, not assumed.
- Every rendered revision stores `(app version digest, snapshot identity, consumption mode, consumed root digest)` (SCN-116-016, SCN-116-023).
- Prepare from a surface: the core's `actions.prepare` takes the arguments, returns a proposal with `argument_digest`; the host stores values in `approval_proposals`, compares the core's digest with its own `canonjson` digest and refuses on mismatch, and links the Ozhiva proposal id. After execution the host calls `actions.link-receipt` with the receipt reference.
- Failure to bind, pin mismatch or a poisoned module: the shell serves the first-party pages and a named "rendering unavailable" notice; the queue keeps working (SCN-116-007). The owner-facing reason is one of the three lines in spec.md "Rendering unavailable notice"; digests and codes go to the log.

## Later: MCP Apps (not v1)

A design note only. No scope, no route and no spec is created now.

**Settled shape, owner decision 1, owner-stated 2026-12-16** (verbatim): "the MCP App runs Ozhiva's released renderer inside the chat, fed by the same app render function, so it stays script-free. Buttons in it only prepare/queue an ActionProposal; confirmation still happens in the Smackerel shell."

Conditions the later spec must meet (the Ozhiva coordinator's conditions, brief section G, recorded as notes):

1. The `ui://` document contains only released Ozhiva bytes plus first-party host glue from the pinned release. No app-supplied script.
2. The postMessage JSON-RPC bridge is first-party.
3. The default CSP `connect-src 'none'` means frames reach the iframe through the MCP Apps bridge, so the later packet needs a transport binding of `OzhivaHostWire/1`.
4. A chat host's approval of a UI tool call is not consequential confirmation. It can only prepare or queue a proposal through `approvals.Prepare`.
5. The iframe shows no Confirm control. The proposal waits in the queue and is decided only at `POST /shell/queue/{id}/decision`.

This fits the foundation as one more `SurfaceHost` implementation and one more proposal origin (`mcp_app`, added to `approval_proposals.origin` by that later spec).

---

## Configuration (SST)

New `network:`, `http:`, `shell:`, `approvals:`, `pwa:` and `ozhiva:` keys in `config/smackerel.yaml`, projected by `scripts/commands/config.sh`, loaded fail-loud (both files are another session's protected files today; the edits are delivery work, not this pass):

| Key | Purpose | Required when |
|---|---|---|
| `network.exposure` | `private_network` \| `public` (D-116-7a) | always |
| `network.internal_peer_cidrs` | Plain-HTTP peers besides loopback and the edge (D-116-7c) | always (may be an empty list, but must be present) |
| `runtime.trusted_proxies` (existing) | Edge proxy CIDRs (D-116-7f) | always present; non-empty under `public` |
| `http.rate_limits.oauth_per_ip_per_min`, `.web_auth_per_ip_per_min`, `.share_per_ip_per_min`, `.public_probe_per_ip_per_min`, `.mutation_per_principal_per_min`, `.decision_per_principal_per_min` | Rate limits (D-116-7e) | always |
| `auth.shared_token_browser_enabled` (new) | Shared token as a browser session (D-116-7a, gate item 8) | always |
| `auth.enabled`, `auth.signing.*`, `auth.production_shared_token_fallback_enabled` (existing) | Per-user auth and the API fallback | as today; checked by the gate |
| `auth.csrf_signing_key` | Guard key; the SST accessor is BUG-070-001's open item | once BUG-070-001 closes; always under `public` |
| `pwa.share_requires_session` (new) | Share route auth (D-116-7g) | always; `true` under `public` |
| `approvals.proposal_ttl_s` | Proposal expiry | always |
| `shell.allowed_origins` | Guard origin allowlist and public origins; `https://` only | always |
| ~~`shell.allow_public_bind`~~ | **Withdrawn 2026-12-16**; exposure replaces it | never |
| `shell.sse_heartbeat_s` | SSE keep-alive | always |
| `shell.alerts_enabled`, `shell.alert_sinks` | Optional alerts | always |
| `ozhiva.rendering_enabled` | Tier 1 (`false`) or Tiers 2 and 3 (`true`) | always |
| `ozhiva.consumption_mode` | `release` \| `dev-candidate` (D-116-15) | always |
| `ozhiva.release_root_digest`, `ozhiva.trust_policy_ref`, `ozhiva.signer_policy_ref`, `ozhiva.release_channel`, `ozhiva.registry_coordinate`, `ozhiva.release_tool_digest` | Release inputs (R-116-33, R-116-34) | rendering on and mode `release` |
| `ozhiva.dev_candidate_root_digest`, `ozhiva.dev_tool_digest`, `ozhiva.dev_candidate_label`, `ozhiva.dev_candidate_sunset_date` | Development candidate pins and sunset (D-116-15) | rendering on and mode `dev-candidate` |
| `ozhiva.layout_dir`, `ozhiva.tool_dir`, `ozhiva.consume_cache_dir` | Adapter-delivered layout and tool, consume output (D-116-16) | rendering on |

No values are chosen here; no `${VAR:-x}` fallback (Gate G028). Every value that names a host, a path on the deploy host or a registry comes from the deploy adapter; none appears in this repository.

## Observability

Metrics with bounded labels: `approvals_proposals_total{class,status}`, `approvals_decisions_total{decision,actor_class}`, `approvals_refusals_total{reason}` (`digest|expired|unregistered|schema`), `approvals_execute_seconds`, `shell_sse_clients`, `shell_mutation_guard_total{outcome}` (reuses the guard's bounded observer), `ozhiva_host_bind_total{outcome}`. Added 2026-12-16: `startup_refusals_total{reason}` (one closed reason per gate item and per consumption-mode refusal), `exposure_gate_warnings_total{item}`, `http_rate_limited_total{limit}` (one value per `http.rate_limits` key), `http_direct_peer_refused_total`, `auth_events_total{event,outcome}`, `ozhiva_consume_total{mode,outcome}`. No argument values, ids, addresses or app names as label values. Audit rows and `auth_event` logs are the detailed trail.

## Security

- P-TRUST: every mutating `/shell` request passes session authentication and the guard (S4), except under the interim OD-116-1 which is weaker, labelled, and impossible under `public`.
- P-EXPOSURE-READY: the start-up gate (D-116-7b) refuses a declared exposure whose preconditions are unmet; network position never grants access (D-116-7).
- Cookie attributes (closes OD-116-6): `Secure` and the `__Host-` prefix on every secure request regardless of `runtime.environment`; `HttpOnly`; `SameSite=Lax` (D-116-7d). Today `Secure` depends on `Environment == production` (`web_login.go:83-90`); that rule is replaced.
- Plain HTTP only from loopback, the declared edge and declared internal peers (D-116-7c).
- Rate limits per IP on every unauthenticated entry point and per principal on authenticated mutations and decisions (D-116-7e); the client IP cannot be set by the client (rightmost untrusted `X-Forwarded-For`).
- `/metrics` needs a scoped bearer under `public`; `/api/health` detail needs a session under `public` (D-116-7g).
- A development candidate never runs in production or under `public`, always shows its notice, and its evidence never closes a release DoD item (D-116-15).
- Argument values appear only on the authenticated confirmation page and in `approval_proposals`. They never appear in alerts, SSE events, logs or metric labels.
- The shell sets CSP as above; templates use `html/template` auto-escaping.
- Anti-confusion: the confirmation page is a separate route and never embedded in a surface frame (`X-Frame-Options: DENY`, `frame-ancestors 'none'`).

### Authorization matrix

| Endpoint | Owner session | No session | Cross-origin page | Rate limit |
|---|---|---|---|---|
| GET `/shell`, `/shell/queue`, `/shell/queue/{id}`, `/shell/apps/{app}`, `/shell/events`, `/shell/captures`, `/shell/sources` | 200 | redirect to `/login` (browser) or 401 (API/SSE) | n/a | none (read) |
| POST `/shell/queue/{id}/decision` | 200 | 401 | 403 from the guard | mutation and decision, per principal |
| POST `/shell/api/proposals`, POST `/shell/captures/{app}/{source}/skip` | 200 / 201 | 401 | 403 from the guard | mutation, per principal |
| Any `/shell/*` route with a shared-token session | 401 in every exposure (R-116-09) | 401 | n/a | n/a |
| POST `/pwa/share` | 200 | 200 when `pwa.share_requires_session: false` (`private_network` only); 303 to `/login` when `true` | served (spec 033 behaviour; no guard) | share, per IP |
| GET `/metrics` | n/a | 200 under `private_network`; 401 under `public` unless a bearer with `metrics:read` | n/a | none |
| GET `/api/health` | detail | detail under `private_network`; `{"status":...}` only under `public` | n/a | probe, per IP |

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
| `network.exposure` absent, or a `public` precondition unmet | Start-up refused; every unmet item listed with its SST key; non-zero exit |
| Request from an unknown peer over plain HTTP | 421 `direct_peer_refused`; logged and counted |
| Edge forwards without `X-Forwarded-Proto: https` | Treated as an unknown peer; 421 |
| Malformed `runtime.trusted_proxies` entry | Start-up refused (no longer silently dropped) |
| Tool digest or layout root digest differs from the pin | Rendering disabled with "release check failed"; queue unaffected |
| `dev-candidate` in production, under `public`, or past the sunset date | Start-up refused with the reason |
| Cookie name change after upgrade | Old `auth_token` cookie ignored; the owner signs in once |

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
| SCN-116-011 | unit + integration | `internal/api/exposure/gate_test.go`, `tests/integration/exposure_gate_test.go` | Exposure unset: refused naming `network.exposure`; `private_network` with auth configured: starts; `public` with shared-token path on, share route open and proxies empty: refused listing all three with their keys |
| SCN-116-011 (route inventory) | unit | `internal/api/route_inventory_test.go` | A route mounted without an inventory entry refuses start-up |
| SCN-116-012 | e2e-api | `pwa_share_regression_test.go` | `/pwa/share` unchanged with guard on `/shell` and `pwa.share_requires_session: false` |
| SCN-116-013 to E05 | integration | `internal/ozhivahost/*_test.go` | Blocked on release; E05 first runs against a development candidate for the proof only; release-DoD tests first assert footer mode `release` |
| SCN-116-022 | unit | `internal/api/exposure/consumption_mode_test.go` | `dev-candidate` with `runtime.environment: production` refused naming both keys; also refused under `public` and past the sunset date |
| SCN-116-023 | e2e-ui | `web/pwa/tests/shell_dev_candidate_notice.spec.ts` | Notice on sign-in, queue, confirmation and error pages; no dismiss control; revision row records mode and digest |
| SCN-116-024 | integration | `tests/integration/release_evidence_gate_test.go` | A release-DoD test run on a `dev-candidate` host fails at its first assertion |
| SCN-116-025 | e2e-api | `tests/e2e/shell_cookie_test.go` | Through a test edge sending `X-Forwarded-Proto: https`, with `runtime.environment: development`: `Set-Cookie` is `__Host-smackerel_session` with `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, no `Domain` |
| SCN-116-026 | e2e-api | `tests/e2e/rate_limit_proxy_test.go` | Two clients behind one trusted proxy: one exceeds the sign-in limit and gets 429, the other is served; a spoofed leftmost `X-Forwarded-For` does not change the key |
| SCN-116-027 | integration | `internal/ozhivahost/consume_test.go` | A pre-release layout with channel `pre-release` verifies with the release profile; changing the channel value changes the footer and audit only |
| Unknown peer | integration | `tests/integration/direct_peer_test.go` | Plain HTTP from a peer outside loopback, trusted proxies and internal CIDRs gets 421 |
| Share route under `public` on a phone | e2e-ui (manual-assisted on the owner's phone) | `web/pwa/tests/share_public_session.spec.ts` | The share sheet POST carries the session cookie; recorded before `public` is ever declared (D-116-7g open point) |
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
| Exposure-readiness gate over the whole router plus a route inventory | Check only the bind address | The bind does not say how the core is reached; a gate over every route catches an unauthenticated route added later. |
| Rightmost-untrusted client IP | Keep the leftmost `X-Forwarded-For` entry | The leftmost entry is client-controlled when the edge appends; per-IP limits would be bypassable. |
| Adapter-delivered layout plus start-up consume | Start-up fetch from the registry | See D-116-16. |
| Development-candidate mode with its own keys and refusals | No pre-release rendering at all | The Go host adapter could not be exercised before a release; the owner delegated a v1-sensible answer (decision 4). |

## Alternatives Considered

| Option | Rejected because |
|---|---|
| Telegram-first approvals | Reversed by the owner (Direction §8, §9). |
| Core in the browser | Authority would sit in the browser; contradicts the demo and Ozhiva Principle 6. |
| Node sidecar running the demo host | Violates Principle 2 unless the owner amends it. |
| MCP Apps first | Breaks the no-AI-authored-script rule when apps supply HTML (Direction §9 corrections). The later shape (released renderer only, prepare-only buttons) is recorded in [Later: MCP Apps](#later-mcp-apps-not-v1). |
| One decision UI in the surface | A surface can only prepare (`action.rs:9-14`). |
| Tailnet-only forever (the 2026-12-15 default) | Replaced by owner decision 6: normal network operations. |
| Trust requests from the tailnet without auth | Network position is never trust (P-EXPOSURE-READY). |
| Core terminates TLS itself | Certificates and DNS are the adapter's (non-goal 2); the core would need key material and renewal logic. |
| Keep reading the old `auth_token` cookie name as a fallback | The repository forbids fallbacks; a one-time sign-in is the cost. |
| Bake the Ozhiva tool into the Smackerel image | Couples a Smackerel build to an Ozhiva artifact; a pin change would need a rebuild (D-116-17). |

## Open Decisions

| Id | Question | Default in this design | Who |
|---|---|---|---|
| OD-116-1 | Ship the shell on the shared-token session plus a guard before BUG-070-001 closes? | No: wait; interim described, not approved | Owner |
| OD-116-2 | Network exposure | **Resolved 2026-12-16 (owner decision 6):** normal network operations; exposure declared in `network.exposure`, enforced by the start-up gate; first deployment `private_network` on the tailnet (D-116-7) | closed |
| OD-116-3 | How Smackerel obtains `release consume` without Ozhiva source | Partly answered 2026-12-17: tool bundles for `linux-amd64` and `linux-arm64`, statically linked with musl (Ozhiva FR-031-018), delivered source-free (Ozhiva FR-031-014); pinned by digest and delivered by the adapter (D-116-17). The bundle producer is not yet built | Ozhiva 030 DG-030-004, owner |
| OD-116-4 | One installable shell app or two | Two manifests | Owner |
| OD-116-5 | Ozhiva to publish ABI-level vectors so the Go loader is checked against data | Requested | Ozhiva 030 |
| OD-116-6 | `Secure` cookie only in production mode (`web_login.go:89`) | **Closed 2026-12-16:** `Secure` and `__Host-` on every secure request regardless of environment (R-116-26, D-116-7d) | closed |
| OD-116-7 | Development-candidate sunset date | PROPOSED 2027-03-31 (the Ozhiva coordinator's proposal, Ozhiva OD-031-7); the owner sets `ozhiva.dev_candidate_sunset_date`. The exception also ends at the first pre-release | Owner |
| OD-116-8 | Whether `/metrics` should also need a bearer under `private_network` | No, to avoid a regression in internal scraping; required under `public` | Owner |
| F-116-NET-01 | Key names, shared-token path under `private_network` in production, health detail per exposure | **Resolved 2026-12-16** in D-116-7a, D-116-7b and D-116-7g | closed |
| F-116-DESIGN-NET-01 | design.md still had the tailnet-only framing | **Resolved in design 2026-12-16** (D-116-7, OD-116-2, OD-116-6 updated). `bubbles.plan` still has to update SCOPE-06 and its title | `bubbles.plan` |
| F-116-RETIRE-01 | Page-by-page retirement | Cards only, others stay | Owner |
| F-116-SHARE-01 | Auth posture of `/pwa/share` | **Partly resolved:** session required under `public` (`pwa.share_requires_session: true`). Under `private_network` the owner decides; `false` keeps today's behaviour | Owner (`private_network` only) |
| F-116-RELEASE-01 | "public" versus private release | **Closed 2026-12-16 (owner decision 5):** the private-registry release is a pre-release channel consumed by Smackerel (S9) | closed |
| F-116-EDGE-01 | ML sidecar reachable on the tailnet with basic auth | Deploy-adapter scope; must stay private under every exposure (D-116-7h) | knb |
| F-116-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |

## Conflicts Found In spec.md

1. Section 1 says "Sign in with the existing web login" yields a session. It yields the shared token (`web_login.go:186`), so identity in audit rows is not per user until BUG-070-001. R-116-09 already says this; SCN-116-009 and the Success Signal read as if sign-in alone suffices.
2. Section 4 lists specs 054/055 as a "candidate for the optional alert". They are inbound only; F-116-ALERT-01 is resolved to Telegram's existing sender.
3. Section 3 table row "Interactions through `actions.prepare`" and R-116-20 depend on Ozhiva spec 028 scopes 6 and 7 (spec 030 FR-030-009), which the spec does not name.
4. R-116-12 "installable as a PWA" conflicts in practice with the single existing manifest and service worker scope; resolved by a second manifest (OD-116-4).
5. SCN-116-017 says "passes the host wire conformance vectors". Those vectors are a deliverable of Ozhiva spec 030 that does not exist yet (the spec file exists, vectors do not); the proof can compare against the Node loader only until then.
6. Spec 116 treats `/cards` pages as the only parity candidate, but `/admin/invites` (spec 093) is mounted by the card-rewards handler; see spec 117 design.

Added 2026-12-16 (routes to `bubbles.analyst`; spec.md is not edited here):

7. **UX-116-R1 (agreed).** R-116-36, R-116-37, R-116-38, SCN-116-022, SCN-116-023, §3.1 Tier 2, P-TESTTIER, §9 "Test build notice" and §11 use `ozhiva.consumption_profile` (`release` \| `test`), "test profile" and "Unreleased test build". The design uses `ozhiva.consumption_mode` (`release` \| `dev-candidate`), "development candidate" and "Development candidate, not a release" (D-116-15), as `bubbles.ux` drew and the Ozhiva coordinator asked. R-116-37 should also name the pinned dev tool digest and the sunset (OD-116-7).
8. **UX-116-R2 (agreed).** SCN-116-001's example action "activate offer" should be `offer.record_activation` (spec 117 R-117-08).
9. **UX-116-R3 (agreed).** The Success Signal's "sees the offer marked activated" should read "sees the offer marked Activation recorded".
10. **UX-116-R4 (agreed).** "Rendering unavailable" has a design and a wireframe but no requirement or scenario.
11. **R-116-23 wording.** "The core SHALL NOT serve plain HTTP to non-loopback peers" cannot hold when the edge reaches the core through a container network. The design allows plain HTTP from loopback, the declared edge (with `X-Forwarded-Proto: https`) and declared internal peers (D-116-7c). Suggested wording: "...to peers other than loopback, the declared edge proxies and declared internal service networks".
12. **R-116-29 inventory is incomplete.** It names `/api/health`, `/readyz`, `/pwa/share` and the OAuth callback. The router also serves `/metrics` (`router.go:73`), `/ping` (`:45`), `/v1/connectors/drive/oauth/callback` (`:661`), `/v1/web/login`, `/logout`, `/register` (`:465-469`), `/login`, `/register`, `/assistant` (`:476-486`) and static files (`:487`, `:547`) without authentication. D-116-7g covers them all.
13. **R-116-31 and SCN-116-011** list "cookies Secure" as a precondition. Cookie security is a per-request rule (D-116-7d), so the gate checks its config cause (`shell.allowed_origins` all `https://`) and reports it under that key.

UX-116-R5 (SST key names for the public preconditions) is answered in D-116-7a and D-116-7b.

## Scope Order (input to `bubbles.plan`)

S1 queue core, S2 canonical digest, S5 share regression, exposure-readiness gate, route inventory, cookie rule, realip change, rate limits and CSP, S6 alert, S7 inventory, S8 wazero proof (against a development candidate on a non-production host), S3 shell chrome behind the auth seam, S4 auth wiring (after BUG-070-001 or OD-116-1; the step that flips `auth.shared_token_browser_enabled` to `false` in production belongs here), then S9 consumption modes and release pin (the `dev-candidate` half can run once an Ozhiva development candidate kit exists, proposed X7; the `release` half needs the pre-release), S10, S11, S12, and finally the removal of the `dev-candidate` mode after the first pre-release. S1 to S3, S5 to S8 need no owner input and no release. For `bubbles.plan`: SCOPE-06's title and DoD change from "tailnet bind" to the exposure-readiness gate and its SCN-116-011 rows; SCOPE-11 and SCOPE-12's "dev-only exception the owner has not approved" blocker text is superseded by D-116-15.
