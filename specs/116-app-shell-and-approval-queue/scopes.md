# Scopes: 116 App Shell And Approval Queue

> **Packet status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next` (proposed; owned by `bubbles.train`)
> **Owner of this artifact:** `bubbles.plan` · **Authored:** 2026-12-15 (planning only; no source, test or config file was changed)
> **Inputs read:** [spec.md](spec.md) (`bubbles.analyst`), [design.md](design.md) (`bubbles.design`, pass of 2026-12-15 at commit `d200fde5`), `state.json`.
> **Amended:** 2026-12-17 by `bubbles.plan` for the 2026-12-16 spec and design additions (D-116-7 rewrite, D-116-10, D-116-15 to D-116-17, SCN-116-011 reworded, SCN-116-022 to SCN-116-028; inputs at commit `5bfb457d`). SCOPE-06 is rewritten to the exposure-readiness gate; scopes 16 to 21 are added.

## What This File Is, And Is Not

This plan converts [spec.md](spec.md) and [design.md](design.md) into fifteen scopes. Scopes 01 to 08 need neither owner input nor an Ozhiva release nor browser authentication work, and they come first. Scopes 09 and 10 wait on BUG-070-001. Scopes 11 to 15 wait on a published Ozhiva release and cannot complete without one. Two gaps the design pass found are planned here: the effect executor with the calendar adapter (scope 04) and queued promotion (scope 10).

**2026-12-17 amendment.** Owner decisions of 2026-12-16 (verbatim answers quoted once in `design.md`): decision 6 replaces the tailnet-only default with normal network operation, declared by `network.exposure` and enforced by a start-up gate; the first deployment is `private_network` on the owner's deploy host (OD-116-2 resolved). Decision 5 makes the private-registry release a pre-release channel that Smackerel verifies exactly like a release (F-116-RELEASE-01 closed). Decision 4 ("same as 3") is designed as the development-candidate consumption mode (D-116-15), a Tier 2 mode whose evidence never closes a release DoD item. Planned here: SCOPE-06 rewritten to the exposure-readiness gate and route inventory; SCOPE-16 secure requests, edge peers and cookies (OD-116-6 closed); SCOPE-17 rate limits and client IP; SCOPE-18 unauthenticated surface decisions; SCOPE-19 consumption modes and the development candidate; SCOPE-20 rendering unavailable keeps the queue working; SCOPE-21 removal of the development-candidate mode after the first pre-release. SCOPE-12 now covers the pre-release channel and the release inputs.

Every Definition-of-Done item below is **unchecked**. No scope has started. No evidence block exists because no scope has run. Every path in a Test Plan row is a **proposed** location taken from `design.md` or derived from repository conventions; **no listed test file exists yet**, and `scenario-manifest.json` therefore carries empty `linkedTests`. Status words follow the repository convention `Not Started` / `In Progress` / `Done` / `Blocked`. Only `Not Started` and `Blocked` appear here.

**Blocked** means the scope cannot start, or cannot reach its stated outcome, until the named item exists. **Not Started** means it can start now; any owner decision listed under it is a pending default, not a blocker. Blocker tokens used in this file:

| Token | Meaning |
|---|---|
| `[REL]` | Needs a published Ozhiva release (cross-repo dependencies X1/X2 in `docs/Direction.md`). Since 2026-12-16 a full release published as a pre-release on the owner's private registry channel counts (owner decision 5). A test-key candidate or a development candidate is not a release. |
| `[DEVKIT]` | Needs an Ozhiva development candidate kit (proposed cross-repo item X7: a test-key candidate layout plus a development tool bundle, each named by digest). Evidence produced with it never closes a release DoD item (D-116-15, SCN-116-024). |
| `[AUTH]` | Needs per-user session authentication and the mutation trust guard mounted (BUG-070-001, status `blocked`). |
| `[111]` | Needs delivery of spec 111 (corpus portability and sensitivity). |
| `[OWNER:id]` | Needs a decision that only the owner can make. The id names the open item. |
| `[PLAT:n]` | Needs a scope of another Smackerel platform packet (114 to 118) that is itself not yet done. Listed under `Depends On`, not treated as an external blocker. |

**Ordering rule used here.** Scope numbers are execution priority: work that needs neither owner input nor an Ozhiva release comes first. Gating is by the `Depends On` edges, not by number alone. A `Blocked` scope does not hold up a later scope unless that later scope lists it under `Depends On`. This relaxes the strictly linear 'N waits for N-1' rule on purpose, so unblocked work is not parked behind blocked work. Recorded in `report.md` (reconciliation PR-02).

## Execution Outline

### Phase Order

1. **SCOPE-01 Canonical argument digest library** (Not Started): `internal/canonjson`: Go port of Ozhiva's public canonical-JSON rule and `sha256:` digest, with its own tests.
2. **SCOPE-02 Approval queue: action registry, prepare and policy** (Not Started): persisted proposals with canonical argument values and digest, action registry from live manifests, outbound never auto-approved.
3. **SCOPE-03 Decide, execute once, receipt and audit** (Not Started): one-transaction decision and execution with digest recheck, expiry, receipt and append-only audit.
4. **SCOPE-04 Effect executor and the calendar write adapter** (Not Started): perform approved effect requests once with a receipt; move the Google Calendar client to a neutral package and keep its credential in the effect layer.
5. **SCOPE-05 Optional alert sink** (Not Started): `AlertSink` with a Telegram implementation over the existing sender; removable with no effect.
6. **SCOPE-06 Exposure-readiness gate, route inventory, content security policy and share-to-capture guard** (Not Started; rewritten 2026-12-17, was "Exposure defaults: tailnet bind, ..."): `network.exposure` declared, every precondition checked at start-up with every unmet item named, every route inventoried, the shell CSP set, and `/pwa/share` pinned by regression tests.
7. **SCOPE-07 Shell chrome: app list, queue and confirmation pages (read side), SSE** (Not Started): server-rendered first-party shell under `/shell` with the auth seam, queue pages, confirmation view and resumable SSE; no mutating route is enabled yet.
8. **SCOPE-08 Page retirement inventory** (Not Started): page-by-page parity inventory of the old PWA and server-rendered pages; the owner confirms each disposition.
9. **SCOPE-09 Mutating shell routes under per-user session and mutation guard** (Blocked): mount decision and prepare routes with session authentication and the product mutation trust guard; first end-to-end proof of the queue with no agent, model or Telegram.
10. **SCOPE-10 Queued app promotion** (Blocked): replace the interim terminal promotion by a promotion proposal decided in the shell.
11. **SCOPE-11 Ozhiva core under Go (wazero proof)** (Blocked): prove the pinned core module runs in a Go engine through the nine exports and passes the host wire conformance vectors. Mechanism provable against a development candidate on a non-production host; closing needs release-profile evidence.
12. **SCOPE-12 Release pin, pre-release channel and verification at start-up** (Blocked): verify one pinned release or pre-release through the released tool before rendering, from the release inputs in the SST and the layout the deploy adapter places; refuse otherwise.
13. **SCOPE-13 Go host adapter and host-kit serving** (Blocked): serve the DOM/SVG profile and the released host-kit module from the pinned release; first-party shell code is the only other script.
14. **SCOPE-14 Rendering app screens and actions.prepare** (Blocked): render app screens from record snapshots via the Ozhiva core and prepare proposals from surfaces, recording version and snapshot on every revision.
15. **SCOPE-15 Old page retirement at parity** (Blocked): remove an old page and route only after its acceptance comparison passes; keep any page with no replacement.
16. **SCOPE-16 Secure requests, edge peers and cookies** (Not Started): a request is secure by TLS or a trusted edge with `X-Forwarded-Proto: https`; `__Host-` Secure cookies on every secure request in any environment; other direct peers refused.
17. **SCOPE-17 Rate limits, client IP and auth audit** (Not Started): SST-driven per-IP and per-principal limits keyed on the real client, the rightmost untrusted `X-Forwarded-For` rule, and `auth_event` audit.
18. **SCOPE-18 Unauthenticated surface decisions per exposure** (Not Started): the per-route decisions of D-116-7g (`/metrics`, `/api/health` detail, `pwa.share_requires_session`) and the infrastructure-ports rule in `docs/Deployment.md`.
19. **SCOPE-19 Consumption modes and the development candidate (Tier 2)** (Blocked): `ozhiva.consumption_mode` with `release` and `dev-candidate`, refusals, the persistent notice, and the rule that this evidence never closes a release DoD item.
20. **SCOPE-20 Rendering unavailable keeps the queue working** (Blocked): a failed verification shows a first-party notice with one reason line while the queue still approves and shows receipts.
21. **SCOPE-21 Remove the development-candidate mode after the first pre-release** (Blocked): delete the `dev-candidate` mode and its keys once the first pre-release is consumed.

### New Types And Signatures

```text
packages: internal/canonjson | internal/approvals | internal/effects, internal/effects/calendar | internal/shell | internal/ozhivahost
type Proposal { ID, IdempotencyKey, AppID, VersionDigest, SnapshotID, ActionName, ArgumentsCanonical, ArgumentDigest, SideEffectClass, Status, ExpiresAt, Origin }
status: prepared -> approved -> executed|failed ; prepared -> denied|cancelled|expired
tables: approval_proposals, approval_decisions, approval_receipts, approval_audit, approval_policies
interfaces: ActionRegistry | ArgumentDigest | AlertSink.Notify(ctx, summary) | EffectAdapter | ShellSession | SurfaceHost
routes: GET /shell, /shell/queue, /shell/queue/{id}, /shell/events, /shell/apps/{app} ; POST /shell/queue/{id}/decision, /shell/api/proposals ; /pwa/share unchanged
SST keys: approvals.proposal_ttl_s, shell.allowed_origins, shell.allow_public_bind, shell.sse_heartbeat_s, shell.alerts_enabled, shell.alert_sinks, ozhiva.rendering_enabled, ozhiva.release_root_digest, ozhiva.trust_policy_ref, ozhiva.signer_policy_ref, auth.csrf_signing_key (BUG-070-001)
changed 2026-12-17: shell.allow_public_bind is WITHDRAWN (D-116-7). Added:
network.exposure (private_network | public) | network.internal_peer_cidrs | runtime.trusted_proxies (existing, now validated) | auth.shared_token_browser_enabled | pwa.share_requires_session
http.rate_limits.{oauth_per_ip_per_min, web_auth_per_ip_per_min, share_per_ip_per_min, public_probe_per_ip_per_min, mutation_per_principal_per_min, decision_per_principal_per_min}
ozhiva.consumption_mode (release | dev-candidate) | ozhiva.release_channel (pre-release | public) | ozhiva.registry_coordinate | ozhiva.release_tool_digest | ozhiva.layout_dir | ozhiva.tool_dir | ozhiva.consume_cache_dir
ozhiva.dev_candidate_root_digest | ozhiva.dev_tool_digest | ozhiva.dev_candidate_label | ozhiva.dev_candidate_sunset_date (removed again by SCOPE-21)
cookies: __Host-smackerel_session, __Host-smackerel_csrf on secure requests ; refusal shape: RefusalMessage ; metric startup_refusals_total{reason}
```

### Validation Checkpoints

- After SCOPE-03: digest, once and expiry scenarios green on the live test stack; spec 117 SCOPE-03 and SCOPE-04 may proceed.
- After SCOPE-04: spec 097 tests still pass unchanged against the moved calendar client.
- After SCOPE-06: `/pwa/share` regression green before any shell route is mounted in scope 07.
- After SCOPE-07: no mutating shell route is reachable in any environment.
- SCOPE-09 is the first checkpoint where the whole queue runs end to end with no agent, no model and no Telegram.
- SCOPE-11 to SCOPE-15 run only against a published release; a test-key candidate never closes them.
- After SCOPE-06 (2026-12-17): the core refuses to start with `network.exposure` absent and names every unmet precondition; every route is inventoried.
- After SCOPE-16 and SCOPE-17: cookies are Secure over HTTPS in any environment and per-IP limits key on the real client behind the edge; only then may the deploy adapter declare `public` (with SCOPE-18 and BUG-070-001 closed).
- SCOPE-19 evidence (development candidate) never closes a DoD item of SCOPE-11 to SCOPE-14; each of their release tests asserts footer mode `release` and a release-profile consume receipt first.

## Scope Summary

| Scope | Name | Status | Depends On | Blocked by | Scenarios |
|---|---|---|---|---|---|
| SCOPE-01 | Canonical argument digest library | Not Started | none (root scope) | - | none (requirement-traced) |
| SCOPE-02 | Approval queue: action registry, prepare and policy | Not Started | SCOPE-01; spec 114 SCOPE-02, SCOPE-03; spec 115 SCOPE-02, SCOPE-05, SCOPE-09 `[PLAT:114,115]` | - | `SCN-116-001`, `SCN-116-006` |
| SCOPE-03 | Decide, execute once, receipt and audit | Not Started | SCOPE-02; spec 114 SCOPE-03, SCOPE-05; spec 115 SCOPE-09 `[PLAT:114,115]` | - | `SCN-116-003`, `SCN-116-004`, `SCN-116-005` |
| SCOPE-04 | Effect executor and the calendar write adapter | Not Started | SCOPE-03; spec 115 SCOPE-03 (effect requests recorded) `[PLAT:115]` | - | `SCN-116-019`, `SCN-116-020` |
| SCOPE-05 | Optional alert sink | Not Started | SCOPE-02 | - | `SCN-116-008` |
| SCOPE-06 | Exposure-readiness gate, route inventory, content security policy and share-to-capture guard | Not Started | none (root scope) | - | `SCN-116-011`, `SCN-116-012` |
| SCOPE-07 | Shell chrome: app list, queue and confirmation pages (read side), SSE | Not Started | SCOPE-02, SCOPE-03, SCOPE-06; spec 114 SCOPE-05 `[PLAT:114]` | - | `SCN-116-009` |
| SCOPE-08 | Page retirement inventory | Not Started | none (root scope) | - | none (requirement-traced) |
| SCOPE-09 | Mutating shell routes under per-user session and mutation guard | Blocked | SCOPE-03, SCOPE-07 | `[AUTH]` BUG-070-001 is `blocked`: `NewRequestAuthenticator` (`internal/auth/request_authenticator.go:118`) and `NewMutationTrustGuard` (`internal/api/mutation_trust_guard.go:130`) have no non-test caller, login does not mint the proof, and the `csrf_signing_key` accessor is an open item. Interim use of the shared-token session (OD-116-1) is a design proposal the owner has not approved and is not planned work. | `SCN-116-010`, `SCN-116-002`, `SCN-116-007` |
| SCOPE-10 | Queued app promotion | Blocked | SCOPE-09; spec 115 SCOPE-05 `[PLAT:115]` | `[AUTH]` as scope 09 (an authority decision needs an authenticated owner session and the guard; a terminal prompt is a convention, not a boundary). | `SCN-116-021` |
| SCOPE-11 | Ozhiva core under Go (wazero proof) | Blocked | none inside Smackerel; Ozhiva spec 030 vectors and a core artifact | **Updated 2026-12-17:** `[DEVKIT]` to run the mechanism proof on a non-production host (D-116-15 supersedes the "dev-only exception the owner has not approved" text below); `[REL]` to close the DoD (SCN-116-024). Original text kept for history: `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. **Host wire conformance vectors do not exist.** They are an Ozhiva spec 030 deliverable (FR-030-004, FR-030-005); the spec is proposed and no host-wire vectors were found in the Ozhiva working tree. A built `ozhiva_embedding_bridge.wasm` also does not exist there (`dist/` absent; built by `ozhiva.sh`). Consuming a developer build for the proof is the dev-only exception the owner has not approved. | `SCN-116-017` |
| SCOPE-12 | Release pin, pre-release channel and verification at start-up | Blocked | SCOPE-11 | `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A pre-release on the owner's private registry channel counts (owner decision 5, F-116-RELEASE-01 closed). A test-key candidate is not a release. Also OD-116-3 (how Smackerel obtains `release consume` without Ozhiva source; Ozhiva DG-030-004; D-116-17 states the static musl `linux-amd64` and `linux-arm64` bundle Smackerel needs) and X6 (private registry on the owner's host, knb). | `SCN-116-013`, `SCN-116-014`, `SCN-116-027` |
| SCOPE-13 | Go host adapter and host-kit serving | Blocked | SCOPE-07, SCOPE-11, SCOPE-12 | `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. The host kit and its release role are Ozhiva spec 030 (X1) and the release-role manifest amendment to Ozhiva spec 025 (X3). | `SCN-116-015` |
| SCOPE-14 | Rendering app screens and actions.prepare | Blocked | SCOPE-13; spec 115 SCOPE-09; spec 114 SCOPE-05 | `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. **Further dependency, stated and not assumed:** Ozhiva spec 030 FR-030-009 (how a host builds a profile projection request from a core document by one released path) is itself blocked until Ozhiva spec 028 Scopes 6 (Renderer Seam Resolution) and 7 (Canonical Drawing Path) land. Both are `Not Started` in the Ozhiva working tree. Until then Part B of spec 030 is not claimed, so a core document is not drawn by any released path. | `SCN-116-016` |
| SCOPE-15 | Old page retirement at parity | Blocked | SCOPE-08, SCOPE-14 | `[REL]` for pages whose parity depends on rendered app screens (the card wallet); `[OWNER:F-116-RETIRE-01]` per page. The removal rule and guard are unblocked in principle, but the scenario needs a real replacement page and the only planned replacement is rendered. | `SCN-116-018` |
| SCOPE-16 | Secure requests, edge peers and cookies | Not Started | SCOPE-06 | - | `SCN-116-025` |
| SCOPE-17 | Rate limits, client IP and auth audit | Not Started | SCOPE-16 | - | `SCN-116-026` |
| SCOPE-18 | Unauthenticated surface decisions per exposure | Not Started | SCOPE-06, SCOPE-17 | - | none (requirement-traced) |
| SCOPE-19 | Consumption modes and the development candidate (Tier 2) | Blocked | SCOPE-06, SCOPE-07 | `[DEVKIT]` the Ozhiva development candidate kit (proposed X7) does not exist yet; the start-up refusals (SCN-116-022) and the evidence rule (SCN-116-024) can be built before it, the pinned-digest consume and the notice on a real candidate (SCN-116-023) cannot. `[OWNER:OD-116-7]` sets `ozhiva.dev_candidate_sunset_date` (PROPOSED 2027-03-31) before the mode is used on any host. | `SCN-116-022`, `SCN-116-023`, `SCN-116-024` |
| SCOPE-20 | Rendering unavailable keeps the queue working | Blocked | SCOPE-09, SCOPE-12 | `[AUTH]` the scenario approves a pending proposal, which needs spec 116 SCOPE-09 (BUG-070-001). A missing or failing release verification is enough to show the notice, so no release is needed. | `SCN-116-028` |
| SCOPE-21 | Remove the development-candidate mode after the first pre-release | Blocked | SCOPE-12, SCOPE-19 | `[REL]` the first pre-release must be published and consumed; the mode also ends on `ozhiva.dev_candidate_sunset_date` (OD-116-7). | none (requirement-traced) |

## Scope Dependency Graph

```text
SCOPE-01 (canonjson) ─> SCOPE-02 (prepare, registry, policy) ─┬─> SCOPE-03 (decide, execute once) ─┬─> SCOPE-04 (effect executor, calendar adapter)
                                                                │                                    └─> SCOPE-07 (shell chrome, read side; also needs 06)
                                                                └─> SCOPE-05 (optional alert)
SCOPE-06 (bind, CSP, share guard)   SCOPE-08 (retirement inventory)
SCOPE-07 ─> SCOPE-09 [Blocked: BUG-070-001] (mutating routes) ─> SCOPE-10 [Blocked: BUG-070-001] (queued promotion)
SCOPE-11 [Blocked: release] ─> SCOPE-12 [Blocked: release] ─> SCOPE-13 [Blocked] ─> SCOPE-14 [Blocked: release, Ozhiva 028 scopes 6-7] ─> SCOPE-15 [Blocked]
(SCOPE-13 also needs SCOPE-07; SCOPE-15 also needs SCOPE-08)

Added 2026-12-17:
SCOPE-06 (exposure gate, inventory) ─> SCOPE-16 (secure requests, cookies) ─> SCOPE-17 (rate limits, client IP, audit) ─> SCOPE-18 (unauthenticated surface)
SCOPE-06, SCOPE-07 ─> SCOPE-19 [Blocked: DEVKIT] (consumption modes, development candidate)
SCOPE-09, SCOPE-12 ─> SCOPE-20 [Blocked: AUTH] (rendering unavailable)
SCOPE-12, SCOPE-19 ─> SCOPE-21 [Blocked: first pre-release] (remove dev-candidate mode)
Design S4 auth step: the production flip of auth.shared_token_browser_enabled to false is a DoD item of SCOPE-09 (closes with BUG-070-001)
```

## What Is Blocked On An Ozhiva Release, Stated Plainly

- **Rendering cannot complete without a published Ozhiva release** (scopes 11 to 15). That release needs: Ozhiva spec 030 host kit in a published release (X1); a published release, which needs Ozhiva spec 025 audit findings closed (verdict `REWORK_REQUIRED`, 2026-12-07), spec 031, spec 027 and owner inputs HC-1 to HC-7 and HC-9 (X2); and the release-role manifest amendment to spec 025 (X3).
- **The host wire conformance vectors do not exist.** `SCN-116-017` names them. They are a deliverable of Ozhiva spec 030 (FR-030-004, FR-030-005); the spec is proposed and no host-wire vectors were found in the Ozhiva working tree (only profile vector files).
- **Rendering also waits on Ozhiva spec 028 Scopes 6 and 7.** Ozhiva spec 030 FR-030-009 (profile projection from a core document by one released path) is blocked until they land; both are `Not Started` in the Ozhiva working tree. Spec 028 Scope 5 is `Done` in that uncommitted tree and is not what is missing.
- **Superseded 2026-12-17 (was: "Not planned work: a dev-only exception to consume an unreleased test-key candidate ... the owner has not approved").** Owner decision 4 ("same as 3", 2026-12-16) delegated it and design D-116-15 designs it as the development-candidate mode. It is now planned work (SCOPE-19): refused in production and under `public`, always marked, and its evidence never closes a release DoD item. A test-key candidate is still not a release.
- **Resolved 2026-12-17 (was: wording tension F-116-RELEASE-01).** Owner decision 5: the private-registry release is a pre-release channel consumed by Smackerel and verified exactly like a release (SCOPE-12, SCN-116-027); Ozhiva's public release comes later.
- **Not blocked:** scopes 01 to 08. The first-party shell, queue, confirmation, SSE, alert, bind default and share-to-capture guard all work with no Ozhiva code.

## Surface Matrix (what each scope touches)

| Surface | Scopes |
|---|---|
| Backend (`internal/approvals`, `internal/effects`, `internal/ozhivahost`) | 01 to 05, 10 to 14 |
| Database migrations | 02 |
| Web UI (first-party shell) | 07, 09, 10, 15, 19, 20 |
| Config and deploy contract | 06, 12, 16 to 19, 21 |
| Telegram (optional alert) | 05 |
| Docs | every scope updates its managed docs |
| Mobile | not applicable (PWA only; share target preserved by scope 06; the share-sheet cookie check before `public` is in scope 18) |
| HTTP edge behaviour (`internal/api` realip, cookies, rate limits) | 16, 17, 18 |

---

## Scope 1: Canonical argument digest library (SCOPE-01)

**Status:** Not Started
**Depends On:** none (root scope)
**Owner decisions pending (default used, not blocking a start):** F-116-DIGEST-01: compatibility with Ozhiva `arguments_digest` is UNPROVEN until it passes Ozhiva language-neutral vectors (spec 030 FR-030-004/005) or a release. Unit tests written from reading the Rust source are weaker evidence and are labelled so.
**Foundation:** `foundation: true` (capability foundation per `design.md` Capability Foundation)
**Requirements:** R-116-02, F-116-DIGEST-01
**Scenarios:** none in spec.md; scope is traced to the requirements above
**Surfaces:** new package `internal/canonjson`

### Implementation Plan

- Port the rule (do not copy source): sorted keys by UTF-8 byte order, compact, `i64` as decimal, strings with only the escapes `\" \\ \b \f \n \r \t` and `\u00xx` below 0x20, non-ASCII raw, digest prefix `sha256:` and lowercase hex. Do not use `encoding/json` for output (Go escapes `<`, `>`, `&`, U+2028, U+2029 by default).
- Floats are refused by the queue argument schema rule (scope 02), so the one place the two languages could differ is never reached.
- A digest mismatch with Ozhiva after scope 14 is a refusal, never a silent repair.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-01-01 | unit | `internal/canonjson/canonjson_test.go` | Escape set, key order by byte, integer form, non-ASCII raw, `<>&` unescaped; labelled "from reading Ozhiva source" until vectors exist (F-116-DIGEST-01). | `./smackerel.sh test unit` |

### Definition of Done

- [ ] The canonical form and digest are implemented without copying Ozhiva source and pass the unit table; the tests are labelled as written from the public rule and not yet checked against Ozhiva vectors.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 2: Approval queue: action registry, prepare and policy (SCOPE-02)

**Status:** Not Started
**Depends On:** SCOPE-01; spec 114 SCOPE-02, SCOPE-03; spec 115 SCOPE-02, SCOPE-05, SCOPE-09 `[PLAT:114,115]`
**Owner decisions pending (default used, not blocking a start):** F-116-CONFIRM-01 resolved in design: new `internal/approvals`, `assistant/confirm` not extended.
**Foundation:** `foundation: true` (capability foundation per `design.md` Capability Foundation)
**Requirements:** R-116-01, R-116-02, R-116-06, P-CLASS
**Scenarios:** SCN-116-001, SCN-116-006
**Surfaces:** new package `internal/approvals`, migration (number assigned at delivery after 114 and 115), `config/smackerel.yaml` (`approvals:`)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-001 — A proposal persists arguments and a digest
  Given an app action "offer.record_activation" with an argument schema
  When a proposal is prepared with offer id O
  Then the host stores the argument values and their digest
    And the proposal is "prepared" with an expiry
```

> 2026-12-17: SCN-116-001 mirrors the text amended in spec.md on 2026-12-16.

```gherkin
Scenario: SCN-116-006 — Outbound proposals never auto-approve
  Given an action classed outbound and an auto-approve policy for self actions
  When the action is proposed
  Then it waits for a human decision
```

### Implementation Plan

- Tables `approval_proposals`, `approval_decisions`, `approval_receipts`, `approval_audit`, `approval_policies` (design section Approval Queue); the last four are append-only by trigger. `approval_policies.side_effect_class` is CHECK-limited to `none` and `self`, so an `outbound` policy row cannot exist.
- `approvals.Prepare`: look up the action in the `ActionRegistry` built from live app manifests (refuse `action_unregistered`); validate arguments against the action schema (strings, 64-bit integers, booleans, null, arrays and objects of those; non-integer numbers refused); canonicalise with `internal/canonjson`; derive `idempotency_key`; insert `prepared` with `expires_at = now + approvals.proposal_ttl_s`.
- A matching owner-recorded policy of class `none` or `self` records an `owner_policy` Decision; `outbound` never matches (R-116-06).
- Register the five tables as `corpus` in the spec 111 manifest at spec 111 delivery (tracked as a follow-up, not a scope dependency).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-02-01 | integration | `tests/integration/approvals_prepare_test.go` | **Regression:** SCN-116-001 — preparing a proposal for the declared action with offer id O stores the canonical argument values and their digest; status is `prepared` with an expiry; an identical prepare returns the existing proposal; an unregistered action is refused. | `./smackerel.sh test integration` |
| TP-02-02 | unit | `internal/approvals/policy_test.go` | **Regression:** SCN-116-006 — an `outbound` action waits for a human even with an auto-approve policy for `self`; the table constraint refuses a policy row of class `outbound`. | `./smackerel.sh test unit` |
| TP-02-03 | unit | `internal/approvals/args_schema_test.go` | Non-integer JSON numbers in queue arguments are refused; an identical prepare returns the existing proposal (idempotency). | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-116-001 — A proposal persists arguments and a digest: the host stores argument values and their digest and the proposal is prepared with an expiry. Its persistent regression test (`tests/integration/approvals_prepare_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-006 — Outbound proposals never auto-approve: an outbound action never auto-approves. Its persistent regression test (`internal/approvals/policy_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Queue argument schemas admit only strings, 64-bit integers, booleans, null, arrays and objects of those, and an identical prepare returns the existing proposal.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 3: Decide, execute once, receipt and audit (SCOPE-03)

**Status:** Not Started
**Depends On:** SCOPE-02; spec 114 SCOPE-03, SCOPE-05; spec 115 SCOPE-09 `[PLAT:114,115]`
**Requirements:** R-116-04, R-116-05, R-116-07, P-DIGEST, P-ONCE, P-EXPIRE
**Scenarios:** SCN-116-003, SCN-116-004, SCN-116-005
**Surfaces:** `internal/approvals`, `internal/records` (as writer class `approved_proposal`), `internal/appruntime` (action Function)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-003 — A tampered argument is refused
  Given an approved proposal whose stored values were altered after approval
  When execution starts
  Then the digest check fails
    And nothing executes
    And the refusal is recorded
```

```gherkin
Scenario: SCN-116-004 — Execution happens once
  Given an approved proposal
  When two executions race
  Then exactly one runs
    And the other returns the first Receipt
```

```gherkin
Scenario: SCN-116-005 — An expired proposal cannot be approved
  Given a prepared proposal past its expiry
  When the owner opens it
  Then approve is unavailable
    And the status reads expired
```

### Implementation Plan

- `approvals.Decide` in one transaction: `SELECT ... FOR UPDATE` the proposal; refuse when not `prepared` (return the recorded outcome and receipt) or past expiry (mark `expired`); insert the Decision; on `deny` set `denied`; on `approve` recompute the digest of `arguments_canonical` and refuse on mismatch with a `refused_digest` receipt; load the action Function and the proposal snapshot (`ReadSnapshot`); run the Function once, bounded by `apps.run_wall_time_ms`; validate the returned write set; commit writes through `records.Put` as `approved_proposal` with the receipt, set `executed`, audit.
- Failure rolls back everything except the refusal audit and a `failed` receipt written in a second short transaction. `approval_receipts.proposal_id UNIQUE` is the backstop for execute-once. No durable `executing` state.
- Static test that the decide and execute path imports no model gateway, agent or Telegram package, plus the integration run with the model gateway container stopped; the full end-to-end proof is SCN-116-007 in scope 09.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-03-01 | integration | `tests/integration/approvals_digest_test.go` | **Regression:** SCN-116-003 — stored argument text altered after approval fails the digest recompute; nothing executes; a `refused_digest` receipt and an audit row are written. | `./smackerel.sh test integration` |
| TP-03-02 | integration | `tests/integration/approvals_once_test.go` | **Regression:** SCN-116-004 — two racing approvals serialise on the row lock: exactly one executes and the second returns the first receipt; the receipt `UNIQUE (proposal_id)` is the backstop. | `./smackerel.sh test integration` |
| TP-03-03 | integration | `tests/integration/approvals_once_test.go` | **Regression:** SCN-116-005 — a proposal past `expires_at` cannot be approved, its status reads `expired`, and the decision is refused. | `./smackerel.sh test integration` |
| TP-03-04 | integration | `tests/integration/approvals_nodeps_test.go` | The decide and execute path runs with the model gateway container stopped and imports no agent, gateway or Telegram package. | `./smackerel.sh test integration` |
| TP-03-05 | stress | `tests/stress/approvals_test.go` | Queue throughput and row-lock wait while a time-bounded wasm call runs inside the transaction are measured and recorded (design accepts this only at single-owner scale and measures it). | `./smackerel.sh test stress` |

### Definition of Done

- [ ] SCN-116-003 — A tampered argument is refused: an argument altered after approval is refused at execution, nothing runs and the refusal is recorded. Its persistent regression test (`tests/integration/approvals_digest_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-004 — Execution happens once: an approved proposal executes at most once and the loser gets the first receipt. Its persistent regression test (`tests/integration/approvals_once_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-005 — An expired proposal cannot be approved: an expired proposal cannot be approved. Its persistent regression test (`tests/integration/approvals_once_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The decide and execute path runs with the model gateway stopped and imports no model, agent or Telegram code.
- [ ] Row-lock wait with a wasm call inside the transaction is measured and recorded in `report.md`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 4: Effect executor and the calendar write adapter (SCOPE-04)

**Status:** Not Started
**Depends On:** SCOPE-03; spec 115 SCOPE-03 (effect requests recorded) `[PLAT:115]`
**Owner decisions pending (default used, not blocking a start):** F-117-CAL-01 (calendar effect class: `self` with an auto-approve policy, `self` queued monthly, or `outbound`): the owner decides. The executor is class-agnostic and does not wait for it. OD-117-1 default (neutral package plus minimal executor in the platform) is adopted here as a plan decision.
**Foundation:** `foundation: true` (capability foundation per `design.md` Capability Foundation)
**Requirements:** R-117-09 (needs a home), design conflict 2 of spec 117, FR-097-07
**Scenarios:** SCN-116-019, SCN-116-020
**Surfaces:** new `internal/effects` and `internal/effects/calendar`; move of `internal/cardrewards/gcal_client.go`; `internal/cardrewards/calendar.go` (`CardCalendarBridge`), `cmd/core/wiring_cardrewards_scheduler.go`, `internal/config/secret_keys.go:42-43` (secret stays)

### Use Cases (Gherkin)

These two scenarios are **planning-added** (see the note under each). Their Given/When/Then is written by `bubbles.plan`, not mirrored from `spec.md`.

```gherkin
Scenario: SCN-116-019 — An approved effect is performed once and receipted
  Given an approved proposal whose action Function returned a "calendar.write" effect request
  When the effect executor runs it
  Then the event is written to the calendar once through the adapter
    And a retry does not create a second event
    And the receipt links the outcome
    And an effect request from a denied, expired or unapproved proposal is never executed
```

> **Planning-added scenario (not in `spec.md`).** Added by `bubbles.plan` because the effect-execution and queued-promotion gaps reported in `design.md` have no scenario. Routed to `bubbles.analyst` to add to spec section 8 (finding F-PLAN-ADD-01). Until then this id exists only in this file and the manifest.

```gherkin
Scenario: SCN-116-020 — The calendar credential stays in the effect layer
  Given the Google Calendar credential is an SST managed secret
  When an effect runs, fails, or is logged
  Then the credential appears in no record, app bundle, proposal argument, receipt, log line or metric label
```

> **Planning-added scenario (not in `spec.md`).** Added by `bubbles.plan` because the effect-execution and queued-promotion gaps reported in `design.md` have no scenario. Routed to `bubbles.analyst` to add to spec section 8 (finding F-PLAN-ADD-01). Until then this id exists only in this file and the manifest.

### Implementation Plan

- Gap being closed: `design.md` of spec 117 found that no packet designs the component that **performs** `calendar.write`, holds the Google credential, retries and links a receipt. Spec 115 only records effect requests; spec 116 executed only record writes. Deleting `internal/cardrewards` would delete the only Google Calendar write client (`gcal_client.go`, 343 lines). This scope gives the capability a home in the packet it belongs to; spec 117 consumes it. Spec 117 Non-goal 1 is read as "no new platform capability beyond 114 to 116", which this scope is part of (reconciliation PR-03).
- Executor: after a Decision approves a proposal, effect requests returned by the action Function are executed once by kind through an `EffectAdapter` registry with an idempotency key; the receipt links the outcome. Requests from denied, expired or unapproved proposals never execute. `outbound` effects always wait in the queue (scope 02).
- Move `gcal_client.go` to `internal/effects/calendar` with `internal/cardrewards` importing it from there, so old card calendar delivery keeps working during parallel running and spec 097 tests pass unchanged. The credential stays the SST secret `CARD_REWARDS_GCAL_CREDENTIALS` read inside the effect layer only; it is never copied into records or the bundle.
- Stable event identifiers keep the existing `RecommendationUID` and `ReEnrollmentUID` rule (`internal/cardrewards/calendar.go:119,125`) so retries do not duplicate.

**Change Boundary and Consumer Impact Sweep**

- Allowed: new `internal/effects/...`; the single move of `gcal_client.go` and its tests; import-path edits in `internal/cardrewards/calendar.go` and `cmd/core/wiring_cardrewards_scheduler.go`.
- Excluded: every other file of `internal/cardrewards`, the REST and web handlers, the migrations, spec 097 test expectations.
- Consumers of the moved client to sweep and prove by compile and test: `internal/cardrewards/calendar.go`, `cmd/core/wiring_cardrewards_scheduler.go`, `internal/scheduler/cardrewards.go`, spec 097 tests. A stale-import scan (`grep -rn "cardrewards.NewGCal"` style) must show zero references to the old location.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-04-01 | integration | `tests/integration/effects_calendar_test.go` | **Regression:** SCN-116-019 — an approved effect request of kind `calendar.write` is performed once through the neutral calendar adapter against a test calendar double at the HTTP boundary, with a stable event identifier; a retry does not create a duplicate; the receipt links the result. | `./smackerel.sh test integration` |
| TP-04-02 | unit | `internal/effects/calendar/credential_test.go` | **Regression:** SCN-116-020 — the Google credential is read from the SST secret inside the effect layer only; it is absent from record bodies, app bundles, proposal arguments, receipts, logs and metric labels. | `./smackerel.sh test unit` |
| TP-04-03 | unit | `internal/effects/consumer_sweep_test.go` | No reference to the moved client remains at the old path; the old `internal/cardrewards` package still builds and its spec 097 tests pass unchanged. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-116-019 — An approved effect is performed once and receipted: an approved calendar effect is performed once and its receipt is linked. Its persistent regression test (`tests/integration/effects_calendar_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-020 — The calendar credential stays in the effect layer: the calendar credential never appears in records, bundles, proposals, receipts, logs or metrics. Its persistent regression test (`internal/effects/calendar/credential_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Consumer impact sweep for the moved Google Calendar client is complete: zero references to the old location remain and the spec 097 tests pass unchanged.
- [ ] The change touched only the allowed file families; collateral cleanup in excluded surfaces is zero.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 5: Optional alert sink (SCOPE-05)

**Status:** Not Started
**Depends On:** SCOPE-02
**Owner decisions pending (default used, not blocking a start):** F-116-ALERT-01 resolved in design: specs 054/055 are inbound only, so the alert reuses `Bot.SendAlertMessage` (`internal/telegram/bot.go:1290`).
**Requirements:** R-116-13, P-OPTIONAL
**Scenarios:** SCN-116-008
**Surfaces:** `internal/approvals` (alert hook), `internal/telegram`, `config/smackerel.yaml` (`shell.alerts_enabled`, `shell.alert_sinks`)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-008 — An alert is optional
  Given alerts are not configured
  When a proposal is prepared
  Then it appears in the queue
    And no error about alerts is raised
```

### Implementation Plan

- `AlertSink.Notify(ctx, summary)`; the message says only that a proposal waits plus action name and class; no argument values and no approving link (a link opens the queue page where the owner signs in).
- With alerts off or the bot absent, prepare succeeds and nothing else changes; delivery failure is logged and counted and never blocks the proposal.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-05-01 | integration | `tests/integration/approvals_alert_test.go` | **Regression:** SCN-116-008 — with alerts unconfigured or the bot absent, prepare succeeds, the proposal is queued and no error is raised; a delivery failure is logged and counted and never blocks the proposal. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-008 — An alert is optional: with alerts not configured a proposal still appears in the queue and no alert error is raised. Its persistent regression test (`tests/integration/approvals_alert_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] An alert message contains no argument values and no link that approves.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 6: Exposure-readiness gate, route inventory, content security policy and share-to-capture guard (SCOPE-06)

**Rewritten 2026-12-17.** Was "Exposure defaults: tailnet bind, content security policy, share-to-capture guard". Owner decision 6 (owner-stated 2026-12-16, quoted in `design.md` D-116-7) replaced the tailnet-only default with normal network operation. The 2026-12-15 plan of this scope (refuse a wildcard bind unless `shell.allow_public_bind` is `true`) is superseded; `shell.allow_public_bind` is withdrawn. The first deployment is `private_network` on the owner's deploy host (a knb-owned target); no hostname appears in this repository.
**Status:** Not Started
**Depends On:** none (root scope)
**Owner decisions pending (default used, not blocking a start):** OD-116-2 is **resolved** (owner decision 6). F-116-SHARE-01 under `private_network` stays the owner's (`pwa.share_requires_session` has no default; `false` keeps today's behaviour). OD-116-8 (`/metrics` bearer under `private_network`): no, by default (SCOPE-18).
**Requirements:** R-116-10, R-116-11, R-116-22, R-116-29 (inventory part), R-116-31, P-EXPOSURE-READY, P-NOSCRIPT (CSP part)
**Scenarios:** SCN-116-011, SCN-116-012
**Surfaces:** `cmd/core` start-up (gate after the router is built and before the listener opens), `internal/api/router.go` (route registration through an inventory helper; `chi.Walk` at start-up), `internal/config` and `config/smackerel.yaml` (`network.exposure`, `network.internal_peer_cidrs`, `shell.allowed_origins`, `auth.shared_token_browser_enabled`, `pwa.share_requires_session`; delivery work after the protected-file edits land), `RefusalMessage` shape from spec.md "Start-up refusal messages"

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id. SCN-116-011 mirrors the text amended in spec.md on 2026-12-16 (it was "Default exposure is tailnet-only").

```gherkin
Scenario: SCN-116-011 Exposure preconditions are enforced
  Given network.exposure is not set
  When the core starts
  Then it refuses to start and names the missing key
  Given network.exposure is "private_network" and per-user auth is on
  When the core starts
  Then it starts
  Given network.exposure is "public"
    And the shared-token browser path is on, or the share route is unauthenticated, or trusted proxies are empty, or an allowed shell origin is not https://
  When the core starts
  Then it refuses to start and names each unmet precondition
    And an origin that is not https:// is reported under shell.allowed_origins, the key that makes cookies Secure
```

```gherkin
Scenario: SCN-116-012 — Share-to-capture still works
  Given the installed PWA share target
  When a URL is shared from a phone
  Then it is captured as before
```

### Implementation Plan

- **Gate (design D-116-7b).** Runs after the router is built and before the listener opens. Evaluates every precondition, collects every unmet item, prints them in the `RefusalMessage` shape, logs the same text, increments `startup_refusals_total{reason}` and exits non-zero. Secret values and hostnames are never printed. Order: exposure declared, then consumption mode (added by SCOPE-19 as gate item 13), then items 2 to 12.
- Items planned here: 1 exposure declared; 2 some authentication configured (removes the dev admit-all branches at `router.go:924-927` and `:1009-1032` from any declared exposure); 3 every `shell.allowed_origins` entry `https://`, non-empty, no wildcard; 4 every `runtime.trusted_proxies` and `network.internal_peer_cidrs` entry parses (today a bad entry is dropped, `internal/api/realip.go:55-68`); 5 every route in the inventory; 6 mutation guard on every cookie-authenticated mutating route (warning until BUG-070-001 closes, then required); 7 per-user auth (warning in production under `private_network`, required under `public`); 8 shared-token browser path off (warning under `private_network`; required under `public`; `/shell/*` never accepts it); 9 trusted proxies non-empty under `public`; 10 share route authenticated under `public`; 11 cookies Secure, reported under `shell.allowed_origins`; 12 guard key set (after BUG-070-001).
- **Route inventory (D-116-7g, inventory half).** Every route registers through a helper that records `(method, pattern, auth_kind, guard)`; at start-up `chi.Walk` lists mounted routes and an un-inventoried route refuses start-up. The per-route public decisions are SCOPE-18.
- **CSP.** Shell CSP `default-src 'self'; script-src 'self'`, no inline script, no `unsafe-eval`; the page that applies it is scope 07.
- **Share-to-capture.** Regression tests only: no change to the handler (`internal/api/router.go:544-548`, `internal/api/pwa.go`) beyond the `pwa.share_requires_session` switch the gate reads; mounting the guard on `/shell` must not touch `/pwa/*`; a wider guard mount by BUG-070-001 must exempt `POST /pwa/share`.

**Change Boundary and Consumer Impact Sweep.** Allowed: start-up wiring, router registration helper, config loader and SST keys, new tests. Excluded: login and session minting (BUG-070-001), cookie attributes (SCOPE-16), rate limits and realip (SCOPE-17). Consumers of the withdrawn `shell.allow_public_bind` key: none exist in code (planned key only); the stale reference sweep covers `scopes.md`, `design.md` and the SST.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-06-01 | integration | `tests/integration/shell_exposure_gate_test.go` | **Regression:** SCN-116-011: with `network.exposure` absent the core refuses and names the key; `private_network` with per-user auth starts; `public` with the shared-token browser path on, an unauthenticated share route, empty trusted proxies and an `http://` origin refuses and names each unmet item in one message, the origin under `shell.allowed_origins`; no secret or hostname is printed. | `./smackerel.sh test integration` |
| TP-06-02 | e2e-api | `tests/e2e/pwa_share_regression_test.go` | **Regression:** SCN-116-012 — `POST /pwa/share` with form fields still renders the capture page with its nonce CSP, a foreign Origin is still served (spec 033 behaviour), and mounting the guard on `/shell` does not touch `/pwa/*`. | `./smackerel.sh test e2e` |
| TP-06-03 | unit | `internal/config/shell_test.go` | The loader refuses absent `network.*`, `shell.*`, `auth.shared_token_browser_enabled` and `pwa.share_requires_session` keys with no code default; a malformed CIDR refuses instead of being dropped. | `./smackerel.sh test unit` |
| TP-06-04 | integration | `tests/integration/route_inventory_test.go` | A route mounted without an inventory entry refuses start-up; every route of the current router has an entry. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-011 Exposure preconditions are enforced: an undeclared exposure refuses start-up, `private_network` with per-user auth starts, and `public` refuses with every unmet precondition named. Its persistent regression test (`tests/integration/shell_exposure_gate_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-012 — Share-to-capture still works: a URL shared from the OS share sheet is captured as before. Its persistent regression test (`tests/e2e/pwa_share_regression_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Every route is inventoried and an un-inventoried route refuses start-up.
- [ ] A regression test records that a future wider guard mount must exempt `POST /pwa/share` (requirement on BUG-070-001).
- [ ] No hostname, tailnet name or address of the owner's deployment appears in this repository (stale-reference and boundary scan recorded in `report.md`).
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 7: Shell chrome: app list, queue and confirmation pages (read side), SSE (SCOPE-07)

**Status:** Not Started
**Depends On:** SCOPE-02, SCOPE-03, SCOPE-06; spec 114 SCOPE-05 `[PLAT:114]`
**Owner decisions pending (default used, not blocking a start):** OD-116-1 (ship on the shared-token session before BUG-070-001 closes?): plan default NO. OD-116-4 (one installable app or two): default two manifests. OD-116-6 (`Secure` cookie only in production mode, `web_login.go:84-89`): flagged.
**Requirements:** R-116-08, R-116-09 (seam only), R-116-12, P-NOSCRIPT, P-TRUST (read side)
**Scenarios:** SCN-116-009
**Surfaces:** new `internal/shell` (handlers, templates, SSE hub), `internal/api/router.go` (new `/shell` group, outside `/api`), `web/pwa` Playwright harness (spec 077), a shell web manifest with `start_url /shell/` and scope `/shell/`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-009 — Unauthenticated access is refused
  Given no per-user session (a shared-token session counts as none on shell routes, R-116-09)
  When any shell route or queue API is requested
  Then a browser navigation is redirected to sign-in
    And an API call gets 401
```

> 2026-12-17: SCN-116-009 mirrors the text amended in spec.md on 2026-12-16.

> (Superseded 2026-12-17; original kept: "Satisfiable with the existing shared-token session (`webAuthMiddleware`). Identity in audit rows is `owner` with `auth_source = shared_token` until BUG-070-001 closes (spec.md section 1 versus `web_login.go:186`; `design.md` conflict 1). Per-user identity is scope 09.") The amended scenario and R-116-09 count a shared-token session as no session on shell routes. The refusal half of this scope is therefore fully testable now, but no browser can view the read pages until per-user sessions exist (SCOPE-09, BUG-070-001). The pages are built and tested behind the auth seam with a test-only per-user session fixture; no shared-token admission is added to `/shell/*`.

### Implementation Plan

- Routes (design Shell And Auth): `GET /shell` app list, `GET /shell/queue`, `GET /shell/queue/{id}` confirmation view (values from `arguments_canonical` in plain text, class, short version digest, snapshot id, expiry, digest-check result), `GET /shell/events` SSE, `GET /shell/apps/{app}` first-party record view (the rendered surface arrives in scope 14).
- Session through one `ShellSession` interface (`Session(r) (ShellSession, ok)`) so the same handlers work with either authenticator (D-116-3). **Mutating routes are not enabled in this scope**: the decision and prepare handlers exist behind the interface but are mounted only by scope 09, because mounting them without the mutation guard would break P-TRUST.
- SSE: event id is `approval_audit.seq`, `Last-Event-ID` replays missed rows from the table, heartbeat `shell.sse_heartbeat_s`, per-connection write deadline extension (`http.NewResponseController`), events carry only `{proposal_id, status, seq}` and never argument values.
- Pages use `html/template` with the scope 06 CSP, `X-Frame-Options: DENY` and `frame-ancestors none`; a separate shell manifest and no service-worker caching of authority pages, so SSE and approvals are never served from cache.
- UI matrix (`bubbles.ux` owns direction): sign-in, app list, queue, confirmation, empty queue ("Nothing waiting"), expired item (approve unavailable), phone width with no horizontal scroll; keyboard operable; state conveyed by text, not colour alone.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-07-01 | e2e-api | `tests/e2e/shell_auth_test.go` | **Regression:** SCN-116-009: with no session, and with a shared-token session (amended 2026-12-17), a browser navigation to any shell route gets a 303 to `/login`, and the queue API and the SSE stream get 401. | `./smackerel.sh test e2e` |
| TP-07-02 | e2e-ui | `web/pwa/tests/shell_queue.spec.ts` | Queue and confirmation pages: empty queue text, expired item with approve unavailable, phone-width no horizontal scroll, keyboard operation, values rendered escaped (HTML in an argument value is shown as text). | `./smackerel.sh test e2e-ui` |
| TP-07-03 | integration | `tests/integration/shell_sse_test.go` | SSE reconnect with a stale `Last-Event-ID` replays missed events from `approval_audit`; events contain no argument values. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-009 — Unauthenticated access is refused: unauthenticated requests are redirected to sign-in or refused with 401. Its persistent regression test (`tests/e2e/shell_auth_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Queue, confirmation, empty and expired states render at phone width with no horizontal scroll, are keyboard operable and convey state by text.
- [ ] SSE resumes from `Last-Event-ID` with no lost event and no argument value in any event.
- [ ] No mutating shell route is mounted by this scope.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 8: Page retirement inventory (SCOPE-08)

**Status:** Not Started
**Depends On:** none (root scope)
**Owner decisions pending (default used, not blocking a start):** F-116-RETIRE-01: the owner confirms the disposition of each page group. The design proposal (card pages retire at parity through spec 117; share-to-capture, assistant, wiki, photos, drive, connectors, model connections, model picker, index and the knowledge-base pages stay) is a PROPOSAL until the owner confirms it.
**Requirements:** R-116-21, F-116-RETIRE-01
**Scenarios:** none in spec.md; scope is traced to the requirements above
**Surfaces:** `web/pwa/*.html`, `internal/web/handler.go`, `internal/web/cardrewards*.go` (read only)

### Implementation Plan

- Produce the inventory as a table in `report.md` at delivery: every page, its replacement (or none), the acceptance comparison that would justify retirement, and the owner disposition. Design records 31 HTML pages under `web/pwa` plus the card pages as Go templates.
- No page is removed by this scope. Removal is scope 15 and spec 117 SCOPE-12.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-08-01 | unit | `internal/shell/inventory_test.go` | Every `web/pwa/*.html` page and every registered shell-adjacent route appears in the inventory; a page absent from it fails the test. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] Every old page has a disposition recorded by the owner and no page lacking a replacement is marked for retirement.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 9: Mutating shell routes under per-user session and mutation guard (SCOPE-09)

**Status:** Blocked
**Depends On:** SCOPE-03, SCOPE-07
**Blocked by:** `[AUTH]` BUG-070-001 is `blocked`: `NewRequestAuthenticator` (`internal/auth/request_authenticator.go:118`) and `NewMutationTrustGuard` (`internal/api/mutation_trust_guard.go:130`) have no non-test caller, login does not mint the proof, and the `csrf_signing_key` accessor is an open item. Interim use of the shared-token session (OD-116-1) is a design proposal the owner has not approved and is not planned work.
**Owner decisions pending (default used, not blocking a start):** OD-116-1 (interim shared-token shell: not planned). OD-116-6 is **closed** (2026-12-16; cookie rule planned in SCOPE-16).
**Requirements:** R-116-03, R-116-09, P-TRUST, P-HOSTCONFIRM, P-OPTIONAL
**Scenarios:** SCN-116-010, SCN-116-002, SCN-116-007
**Surfaces:** `internal/shell`, `internal/api/mutation_trust_guard.go` mount on the `/shell` group only, `internal/auth`, login minting (BUG-070-001)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-010 — A forged cross-site approval is refused
  Given a signed-in owner and a page on another origin
  When that page submits an approval request
  Then the mutation trust guard refuses it
    And no Decision is recorded
```

```gherkin
Scenario: SCN-116-002 — Approval is made only in host UI
  Given a rendered surface with a button labelled "Approve"
  When the owner activates it
  Then no approval is recorded
    And the host's own confirmation page is the only place that records a Decision
```

```gherkin
Scenario: SCN-116-007 — The queue works with no agent, no model, no Telegram
  Given the model gateway, every agent and the Telegram bot are stopped
  When the owner approves a pending proposal
  Then it executes and a receipt is shown
```

### Implementation Plan

- Mount `POST /shell/queue/{id}/decision` and `POST /shell/api/proposals` behind session authentication and the guard on the `/shell` group only; the login minting and key accessor belong to BUG-070-001, the route-level mount belongs here.
- Only the decision route can record a Decision; a surface can only prepare or cancel.
- End-to-end proof with gateway, agents and Telegram stopped (SCN-116-007).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-09-01 | e2e-api | `tests/e2e/shell_auth_test.go` | **Regression:** SCN-116-010 — a signed-in session plus a POST to the decision route from a foreign Origin is refused 403 by the mutation trust guard and no Decision row exists. | `./smackerel.sh test e2e` |
| TP-09-02 | e2e-ui | `web/pwa/tests/shell_confirm.spec.ts` | **Regression:** SCN-116-002 — a surface-like control labelled "Approve" has no route to a Decision; only the host confirmation page posting to the decision route records one; the page shows values, class, short version digest, snapshot id, expiry and digest-check result in plain text. | `./smackerel.sh test e2e-ui` |
| TP-09-03 | e2e-api | `tests/e2e/shell_nomodel_test.go` | **Regression:** SCN-116-007 — with the model gateway container, every agent and the Telegram bot stopped, the owner approves a pending proposal through the decision route, it executes and a receipt is returned. | `./smackerel.sh test e2e` |

### Definition of Done

- [ ] SCN-116-010 — A forged cross-site approval is refused: a forged cross-site approval is refused and no Decision is recorded. Its persistent regression test (`tests/e2e/shell_auth_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-002 — Approval is made only in host UI: approval is recorded only in the host confirmation page. Its persistent regression test (`web/pwa/tests/shell_confirm.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-007 — The queue works with no agent, no model, no Telegram: the queue works with no agent, no model and no Telegram. Its persistent regression test (`tests/e2e/shell_nomodel_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Under per-user authentication the Decision `actor_id` names the user and `auth_source` is the real source, not `shared_token`.
- [ ] (Added 2026-12-17, design D-116-7b decision on F-116-NET-01.) When BUG-070-001 closes, gate items 6, 8 and 12 become required under `private_network`, and the deploy adapter sets `auth.shared_token_browser_enabled: false` for production; a start-up test shows the gate refusing `true` in production after the change. The adapter change itself is knb's and is recorded as a route.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 10: Queued app promotion (SCOPE-10)

**Status:** Blocked
**Depends On:** SCOPE-09; spec 115 SCOPE-05 `[PLAT:115]`
**Blocked by:** `[AUTH]` as scope 09 (an authority decision needs an authenticated owner session and the guard; a terminal prompt is a convention, not a boundary).
**Requirements:** F-115-PROMO-01, UC-115-002, P-HOSTCONFIRM
**Scenarios:** SCN-116-021
**Surfaces:** `internal/approvals` (promotion as a declared platform action), `internal/appruntime` promotion

### Use Cases (Gherkin)

This scenario is **planning-added** (see the note). Its Given/When/Then is written by `bubbles.plan`.

```gherkin
Scenario: SCN-116-021 — A promotion is decided in the shell
  Given a promotion request for an app version
  When the owner opens it in the queue
  Then the diff, requested grants, egress and every action class are shown in the host confirmation
    And approval records the owner session as approver
    And the version becomes live only after that approval
```

> **Planning-added scenario (not in `spec.md`).** Added by `bubbles.plan` because the effect-execution and queued-promotion gaps reported in `design.md` have no scenario. Routed to `bubbles.analyst` to add to spec section 8 (finding F-PLAN-ADD-01). Until then this id exists only in this file and the manifest.

### Implementation Plan

- Promotion becomes a platform action of class `self` whose arguments are the digest, diff digest and approved grants; the confirmation shows the diff, grants, egress and each action class. Once it exists the interim command prints a pointer and stops promoting.
- If the card-rewards calendar effect is classed `outbound` (owner), this scope is the only way to promote the version that carries it.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-10-01 | e2e-api | `tests/e2e/shell_promotion_test.go` | **Regression:** SCN-116-021 — a promotion request for an app version becomes a queued proposal showing diff, grants, egress and action classes, is decided in the shell with session auth and the guard, and records `approver_class = owner_session`. | `./smackerel.sh test e2e` |

### Definition of Done

- [ ] SCN-116-021 — A promotion is decided in the shell: a promotion is queued, decided in the shell and recorded with the owner session as approver. Its persistent regression test (`tests/e2e/shell_promotion_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The interim terminal path no longer promotes after this scope and says why.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 11: Ozhiva core under Go (wazero proof) (SCOPE-11)

**Status:** Blocked
**Depends On:** none inside Smackerel; Ozhiva spec 030 vectors and a core artifact
**Blocked by:** `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. **Host wire conformance vectors do not exist.** They are an Ozhiva spec 030 deliverable (FR-030-004, FR-030-005); the spec is proposed and no host-wire vectors were found in the Ozhiva working tree. A built `ozhiva_embedding_bridge.wasm` also does not exist there (`dist/` absent; built by `ozhiva.sh`). Consuming a developer build for the proof is the dev-only exception the owner has not approved.
**Update 2026-12-17:** the mechanism proof may run against a development candidate on a non-production host (`[DEVKIT]`, design S8 and D-116-15); the sentence above about "the dev-only exception the owner has not approved" is superseded. Closing this scope still needs release-profile evidence (SCN-116-024). The note below that the host wire conformance vectors do not exist still holds (design conflict 5).
**Owner decisions pending (default used, not blocking a start):** OD-116-5 (ask Ozhiva for ABI-level vectors, not only wire-level ones; Ozhiva DG-030-003).
**Requirements:** R-116-16, R-116-15, F-116-WAZERO-01
**Scenarios:** SCN-116-017
**Surfaces:** new `internal/ozhivahost` (loader protocol), `go.mod` (wazero, pinned with spec 115 SCOPE-01)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-017 — The Go host runs the core (blocked on a release, proof step first)
  Given the pinned core module
  When the Go host instantiates it with no imports
  Then it passes the host wire conformance vectors
    And if it cannot, the design records the failure and the fallback
```

> **Cannot be completed today.** The host wire conformance vectors are a deliverable of Ozhiva spec 030 (FR-030-004, FR-030-005) and do not exist: spec 030 is a proposed spec and a search of the Ozhiva working tree found only profile vector files (for example `packages/ozhiva-dom-svg-profile/src/vector.ts`), no host-wire vectors. Until they exist the proof can compare only with Node-loader output, which is weaker evidence. Reconciliation PR-07.

### Implementation Plan

- Implement in Go, from the public contract, the loader protocol: instantiate with no imports, check the nine exports (`memory`, `ozhiva_abi_version`, `ozhiva_abi_contract`, `ozhiva_alloc`, `ozhiva_free`, `ozhiva_instance_create`, `ozhiva_instance_dispose`, `ozhiva_call`, `ozhiva_inventory`, `ozhiva_allocation_balance`), read the ABI version first and refuse a mismatch, grow scratch memory, create the instance from the canonical request, free after every crossing, treat a trap as poisoning the module.
- wazero running a no-import module with exported memory and `memory.grow` is UNVERIFIED; this proof settles it. If wazero cannot run it the failure is routed to design: a Node sidecar is rejected by constitution Principle 2 unless the owner amends it; waiting for an Ozhiva native host runtime (Ozhiva spec 003) is the other path.
- No Ozhiva source is vendored, copied, path-referenced or patched.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-11-01 | integration | `internal/ozhivahost/wazero_proof_test.go` | **Regression:** SCN-116-017 — the Go host binds the nine exports, reads `ozhiva_abi_version` first, creates an instance, runs the call set with byte-identical responses to the recorded Node-loader responses, returns `ozhiva_allocation_balance` to its start value, refuses a version-mismatched module with no allocation, and runs the host wire conformance vectors once they exist. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-017 — The Go host runs the core (blocked on a release, proof step first): the Go host instantiates the pinned core with no imports and passes the host wire conformance vectors, or the failure is recorded with the fallback. Its persistent regression test (`internal/ozhivahost/wazero_proof_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The loader protocol is re-implemented from the public contract with no Ozhiva source copied; the proof states which comparison was used (vectors or Node-loader output only). The host wire conformance vectors do not exist yet (Ozhiva spec 030 deliverable); until they do, the DoD records "Node-loader comparison only".
- [ ] (Added 2026-12-17, SCN-116-024.) The proof test asserts as its first step that it runs under consumption mode `release` with a release-profile consume receipt; a run on a development-candidate host is recorded as mechanism evidence only and does not close this item.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 12: Release pin, pre-release channel and verification at start-up (SCOPE-12)

**Status:** Blocked
**Depends On:** SCOPE-11
**Blocked by:** `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A pre-release published to the owner's private registry channel counts (owner decision 5). A test-key candidate is not a release. Also OD-116-3 (how Smackerel obtains `release consume` without Ozhiva source; Ozhiva DG-030-004) and X6 (private registry on the owner's host, knb). **Resolved 2026-12-17:** the former "public release versus private registry" item (F-116-RELEASE-01) is closed by owner decision 5 (owner-stated 2026-12-16, quoted in `design.md` S9).
**Requirements:** R-116-14, R-116-15, R-116-33, R-116-34, P-PIN
**Scenarios:** SCN-116-013, SCN-116-014, SCN-116-027
**Surfaces:** `internal/ozhivahost` (release pin, tool digest check, consume receipt), `config/smackerel.yaml` (`ozhiva.rendering_enabled`, `ozhiva.release_root_digest`, `ozhiva.trust_policy_ref`, `ozhiva.signer_policy_ref`, `ozhiva.release_channel`, `ozhiva.registry_coordinate`, `ozhiva.release_tool_digest`, `ozhiva.layout_dir`, `ozhiva.tool_dir`, `ozhiva.consume_cache_dir`; delivery work after the protected-file edits land), the shell footer

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-013 — The release pin is verified before rendering (blocked on release)
  Given a configured release root digest
  When the host starts
  Then it verifies the release under the trust and signer policy
    And refuses to render if verification fails
```

```gherkin
Scenario: SCN-116-014 — A test-key candidate is refused as a release (blocked on release)
  Given a candidate signed with a test key
  When the host verifies it as a release
  Then verification fails
```

```gherkin
Scenario: SCN-116-027 A pre-release is verified like a release
  Given a pinned pre-release root digest with channel "pre-release"
  When the host verifies it
  Then it uses the release profile, trust policy and signer policy unchanged
    And the channel is shown and audited but does not change the verdict
```

### Implementation Plan

- Verification is done by Ozhiva's own released tool through `release consume`, not re-implemented in Go. The core refuses to render unless a consume receipt exists for the configured root digest and the bytes it serves match the receipt file digests (a hash check, not a signature check).
- Pinned bytes are served from a content-addressed location the consume step writes, never from a copy in this repository. Logic can be built against a local layout; it cannot be accepted as done without a release.
- **Added 2026-12-17 (D-116-10 rewrite, D-116-16, D-116-17).** Release inputs come from the SST with no default and fail loud when rendering is enabled (R-116-33). The pre-release channel is a distribution property: `ozhiva.release_channel` (`pre-release` or `public`) is shown in the footer (`Ozhiva: <version> · <channel> · <digest>`) and written to the audit, and never changes the verdict (R-116-34). `ozhiva.registry_coordinate` is an opaque display and audit string; the core never dials it.
- Transport is the deploy adapter's (knb): it places the layout and tool bundle in read-only `ozhiva.layout_dir` and `ozhiva.tool_dir`. At start-up the core checks the tool's SHA-256 against `ozhiva.release_tool_digest`, runs `release consume --profile release --source layout:<ozhiva.layout_dir>`, compares the consumed root digest with the pin, and writes the receipt to `ozhiva.consume_cache_dir/<root digest>/`. It never trusts the adapter's own checks and gains no registry egress.
- The tool bundle Smackerel needs is static musl `linux-amd64` and `linux-arm64` (D-116-17); whether Ozhiva can ship it is OD-116-3.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-12-01 | integration | `internal/ozhivahost/release_pin_test.go` | **Regression:** SCN-116-013 — with a configured root digest the host verifies through the released `release consume` receipt and a file-digest check before rendering; a missing or mismatched receipt disables rendering with a named notice while the queue keeps working. | `./smackerel.sh test integration` |
| TP-12-02 | unit | `internal/ozhivahost/release_pin_test.go` | **Regression:** SCN-116-014 — a candidate signed with a test key fails `release consume` under a release profile and the host does not render. | `./smackerel.sh test unit` |
| TP-12-03 | integration | `internal/ozhivahost/release_channel_test.go` | **Regression:** SCN-116-027: a pinned pre-release root digest with channel `pre-release` is verified under the release profile, trust policy and signer policy unchanged; the footer and the audit row show the channel; switching the channel value alone never changes the verdict; a tool whose SHA-256 differs from `ozhiva.release_tool_digest` is refused before it runs. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-013 — The release pin is verified before rendering (blocked on release): the release pin is verified under the trust and signer policy before rendering and rendering is refused otherwise. Its persistent regression test (`internal/ozhivahost/release_pin_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-014 — A test-key candidate is refused as a release (blocked on release): a test-key candidate is refused as a release. Its persistent regression test (`internal/ozhivahost/release_pin_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-027 A pre-release is verified like a release: a pre-release passes or fails exactly as a release would and its channel is shown and audited only. Its persistent regression test (`internal/ozhivahost/release_channel_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Pin keys are fail-loud when rendering is enabled and a failed verification disables rendering with a named notice while the queue keeps working.
- [ ] (Added 2026-12-17, SCN-116-024.) Every test backing this scope's DoD asserts footer mode `release` and a release-profile consume receipt as its first step; development-candidate evidence never closes an item here.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 13: Go host adapter and host-kit serving (SCOPE-13)

**Status:** Blocked
**Depends On:** SCOPE-07, SCOPE-11, SCOPE-12
**Blocked by:** `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. The host kit and its release role are Ozhiva spec 030 (X1) and the release-role manifest amendment to Ozhiva spec 025 (X3).
**Requirements:** R-116-15, R-116-17, R-116-19, P-NOSCRIPT
**Scenarios:** SCN-116-015
**Surfaces:** `internal/ozhivahost`, `internal/shell` (script and CSP wiring)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-015 — Only released and first-party code runs in the browser (blocked on release)
  Given a rendered app screen
  When the page is inspected
  Then every script is first-party shell code or released Ozhiva code
    And no app-supplied script is present
```

### Implementation Plan

- One core instance per shell session; the host rebuilds a surface from records on demand because core state is in memory. Serve host-kit and profile bytes from the pinned release path, never from a copy. The core runs in the host server and the browser runs the DOM/SVG profile; this differs from the owner wording "wasm core and profile in the browser" and follows the demo (R-116-19, owner may override).
- Frame stream endpoint per Ozhiva spec 030 wire contract, a separate event channel from the queue SSE.
- On failure to bind, pin mismatch or a poisoned module the shell serves first-party pages and a named "rendering unavailable" notice.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-13-01 | e2e-ui | `web/pwa/tests/shell_script_inventory.spec.ts` | **Regression:** SCN-116-015 — on a rendered app page every script source is a first-party shell asset or a path under the pinned release; no app-supplied script exists; the CSP allows only those sources. | `./smackerel.sh test e2e-ui` |

### Definition of Done

- [ ] SCN-116-015 — Only released and first-party code runs in the browser (blocked on release): only released Ozhiva code and first-party shell code run in the browser. Its persistent regression test (`web/pwa/tests/shell_script_inventory.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A pin mismatch or poisoned module leaves the queue and first-party pages working and shows a named notice.
- [ ] (Added 2026-12-17, SCN-116-024.) The test backing this scope's scenario asserts footer mode `release` and a release-profile consume receipt as its first step; development-candidate evidence never closes this scope.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 14: Rendering app screens and actions.prepare (SCOPE-14)

**Status:** Blocked
**Depends On:** SCOPE-13; spec 115 SCOPE-09; spec 114 SCOPE-05
**Blocked by:** `[REL]` Needs a published Ozhiva release: cross-repo X1 (Ozhiva spec 030 host kit in a published release) and X2 (a published release: Ozhiva 025 audit findings closed, 031, 027, owner inputs HC-1 to HC-7 and HC-9). A test-key candidate is not a release. **Further dependency, stated and not assumed:** Ozhiva spec 030 FR-030-009 (how a host builds a profile projection request from a core document by one released path) is itself blocked until Ozhiva spec 028 Scopes 6 (Renderer Seam Resolution) and 7 (Canonical Drawing Path) land. Both are `Not Started` in the Ozhiva working tree. Until then Part B of spec 030 is not claimed, so a core document is not drawn by any released path.
**Requirements:** R-116-18, R-116-20, Snapshot binding and ActionProposal shared contracts
**Scenarios:** SCN-116-016
**Surfaces:** `internal/ozhivahost`, `internal/appruntime` (render calls), `internal/approvals`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-016 — A screen shows the version and snapshot it was drawn from (blocked on release)
  Given a rendered surface
  When the revision is recorded
  Then it names the app version digest and the snapshot identity
```

### Implementation Plan

- Shell asks spec 115 for `render(snapshot)` operations; the host submits them to the core; the host issues an immutable resource handle (digest, schema identity, snapshot identity, provenance, expiry) and stores `(app version digest, snapshot identity)` on every rendered revision.
- Prepare from a surface: the core `actions.prepare` returns a proposal with `argument_digest`; the host stores values, compares the core digest with its `canonjson` digest, refuses on mismatch, and links the Ozhiva proposal id; after execution it calls `actions.link-receipt`.
- Supply the operation-kind allowlist to spec 115 from the pinned release operation inventory (UNVERIFIED until a release is read).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-14-01 | integration | `internal/ozhivahost/revision_test.go` | **Regression:** SCN-116-016 — every rendered revision stores the app version digest and the snapshot identity; the resource handle carries digest, schema identity, snapshot identity, provenance and expiry; a proposal prepared from a surface compares the core digest with the host `canonjson` digest and refuses a mismatch. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-016 — A screen shows the version and snapshot it was drawn from (blocked on release): a rendered revision names the app version digest and snapshot identity it was drawn from. Its persistent regression test (`internal/ozhivahost/revision_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] A proposal whose core digest differs from the host digest is refused and never repaired silently.
- [ ] (Added 2026-12-17, SCN-116-023 and SCN-116-024.) Every rendered revision also records the consumption mode and the consumed root digest; the test backing this scope's scenario asserts footer mode `release` and a release-profile consume receipt first, so development-candidate evidence never closes this scope.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 15: Old page retirement at parity (SCOPE-15)

**Status:** Blocked
**Depends On:** SCOPE-08, SCOPE-14
**Blocked by:** `[REL]` for pages whose parity depends on rendered app screens (the card wallet); `[OWNER:F-116-RETIRE-01]` per page. The removal rule and guard are unblocked in principle, but the scenario needs a real replacement page and the only planned replacement is rendered.
**Requirements:** R-116-21
**Scenarios:** SCN-116-018
**Surfaces:** `web/pwa`, `internal/web`, route inventory

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-018 — Old pages retire only at parity
  Given an old PWA page and its shell replacement
  When an acceptance comparison passes
  Then the old page and its route are removed
    And a page with no replacement stays
```

### Implementation Plan

- Retirement step takes the SCOPE-08 inventory as input, refuses to remove a page without a passing acceptance comparison, and never touches `/pwa/share`. The card pages retire through spec 117 SCOPE-12.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-15-01 | e2e-ui | `web/pwa/tests/shell_retirement.spec.ts` | **Regression:** SCN-116-018 — a retirement step removes an old PWA page and route only after its acceptance comparison passes; a page with no replacement is kept; the parity inventory is the input. | `./smackerel.sh test e2e-ui` |

### Definition of Done

- [ ] SCN-116-018 — Old pages retire only at parity: an old page retires only at parity and a page with no replacement stays. Its persistent regression test (`web/pwa/tests/shell_retirement.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] No retirement step can remove `/pwa/share` or the manifest `share_target`.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 16: Secure requests, edge peers and cookies (SCOPE-16)

**Status:** Not Started
**Depends On:** SCOPE-06
**Added:** 2026-12-17 for design D-116-7c and D-116-7d (closes OD-116-6).
**Requirements:** R-116-23, R-116-26, P-EXPOSURE-READY
**Scenarios:** SCN-116-025
**Surfaces:** `internal/api/realip.go` (keep the TCP peer and a "via trusted proxy" flag in the request context), `internal/api/web_login.go` (cookie attributes; today `Secure` depends on `Environment == production` at `:83-90`), `internal/api/mutation_trust_guard.go` (companion cookie name, `:73`), `internal/api/router.go` (`extractBearerToken` cookie fallback and the `webAuthMiddleware` cookie check at `:937`)

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-025 Cookies are Secure over HTTPS in any environment
  Given the shell is served over HTTPS
    And runtime.environment is not "production"
  When the owner signs in
  Then the session cookie is Secure, HttpOnly, SameSite and uses the __Host- prefix
```

### Implementation Plan

- A request is secure when `r.TLS != nil` or it came from a peer in `runtime.trusted_proxies` with `X-Forwarded-Proto: https`. `runtime.environment` no longer decides `Secure`.
- Accept a request only from loopback, a trusted proxy sending `X-Forwarded-Proto: https`, or a peer in `network.internal_peer_cidrs`; anything else gets `421` with `direct_peer_refused`, logged and counted. Network position never skips authentication.
- On a secure request: `__Host-smackerel_session` and `__Host-smackerel_csrf`, `Secure`, `HttpOnly` (session), `SameSite=Lax`, `Path=/`, no `Domain`. On a plain-HTTP loopback request the prefix and `Secure` drop.
- The old cookie name `auth_token` is not read after the change (no fallback; the owner signs in once more). Consumers to sweep: the `extractBearerToken` cookie fallback, the `webAuthMiddleware` cookie check, the guard's companion cookie, PWA and shell e2e helpers that set the old name.

**Change Boundary and Consumer Impact Sweep.** Allowed: the four files above and their tests. Excluded: per-user session minting (BUG-070-001), rate limits (SCOPE-17). Rename of `auth_token` to `__Host-smackerel_session`: every reader is listed above; a stale-reference scan for `auth_token` as a cookie name must find zero first-party readers.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-16-01 | e2e-api | `tests/e2e/shell_cookie_secure_test.go` | **Regression:** SCN-116-025: with `runtime.environment` not `production` and the request arriving via a trusted proxy with `X-Forwarded-Proto: https`, sign-in sets `__Host-smackerel_session` with `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/` and no `Domain`. | `./smackerel.sh test e2e` |
| TP-16-02 | integration | `tests/integration/edge_peer_test.go` | A direct non-loopback peer outside the trusted proxies and internal CIDRs gets `421 direct_peer_refused`; a declared internal peer still has to authenticate; the TCP peer survives the realip step. | `./smackerel.sh test integration` |
| TP-16-03 | unit | `internal/api/cookie_names_test.go` | The old `auth_token` cookie is not read; loopback plain HTTP gets the unprefixed, non-Secure names. | `./smackerel.sh test unit` |

### Definition of Done

- [ ] SCN-116-025 Cookies are Secure over HTTPS in any environment: a secure request in any environment gets `__Host-` Secure, HttpOnly, SameSite cookies. Its persistent regression test (`tests/e2e/shell_cookie_secure_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Direct peers outside the declared set are refused with `421` and counted.
- [ ] Consumer impact sweep complete: zero first-party readers of the old `auth_token` cookie name remain.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 17: Rate limits, client IP and auth audit (SCOPE-17)

**Status:** Not Started
**Depends On:** SCOPE-16
**Added:** 2026-12-17 for design D-116-7e, D-116-7f and D-116-7i.
**Requirements:** R-116-27, R-116-28, R-116-32
**Scenarios:** SCN-116-026
**Surfaces:** `internal/api/realip.go` (client IP rule, `:122-147`), `internal/api/router.go` (limits at `:450`, `:464`, the drive callback at `:661`, the share route, probes, mutating routes, the decision route), `config/smackerel.yaml` (`http.rate_limits.*`, delivery work after the protected-file edits land), audit logging and `approval_decisions.source_addr`

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-026 Per-IP limits key on the client, not the proxy
  Given the core sits behind an edge proxy named in runtime.trusted_proxies
  When one client exceeds the per-IP limit on sign-in
  Then that client is refused
    And another client behind the same proxy is not refused
```

### Implementation Plan

- Client IP: ignore `True-Client-IP` and `X-Real-IP`; take the rightmost `X-Forwarded-For` entry that is not inside `runtime.trusted_proxies`. Whether the adapter's proxy appends or overwrites the header is UNVERIFIED; the rule is correct either way.
- Limits from `http.rate_limits.*` with no code default: the existing 10 per minute (OAuth) and 20 per minute (web auth) move into the SST unchanged; new limits for the drive OAuth callback, `POST /pwa/share`, public probes, every authenticated mutating route (per principal) and the decision route (per principal, in addition). Principal is the per-user id, `shared:<client IP>` for a shared-token session, `bootstrap` for a bootstrap session. Library: the existing `go-chi/httprate`. Refusals count `http_rate_limited_total{limit}`. The global `middleware.Throttle(100)` stays as a concurrency cap.
- `runtime.trusted_proxies` must name the edge as the core sees it; required under `public` (the gate item is in SCOPE-06).
- Audit (D-116-7i): login success and failure, logout, token refusal, guard refusal, rate-limit refusal and `direct_peer_refused` log `auth_event` with actor, client IP, TCP peer, route family and outcome; `approval_decisions` gets `source_addr`. Tokens, cookies and passwords are never logged.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-17-01 | e2e-api | `tests/e2e/rate_limit_client_ip_test.go` | **Regression:** SCN-116-026: two clients behind one trusted proxy; the one that exceeds the sign-in limit is refused `429`, the other is not; a spoofed leftmost `X-Forwarded-For` entry does not change the key. | `./smackerel.sh test e2e` |
| TP-17-02 | unit | `internal/api/realip_test.go` | Rightmost untrusted entry wins; `True-Client-IP` and `X-Real-IP` are ignored; all-trusted chains fall back to the TCP peer. | `./smackerel.sh test unit` |
| TP-17-03 | integration | `tests/integration/auth_audit_test.go` | Each listed auth event writes one `auth_event` with actor, client IP, TCP peer, route family and outcome, and no token, cookie or password. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-026 Per-IP limits key on the client, not the proxy: limits key on the real client behind the edge. Its persistent regression test (`tests/e2e/rate_limit_client_ip_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] Every limit value comes from the SST with no code default, and the existing values moved unchanged.
- [ ] Auth audit rows carry no secret, proven by a test that scans the recorded rows.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 18: Unauthenticated surface decisions per exposure (SCOPE-18)

**Status:** Not Started
**Depends On:** SCOPE-06, SCOPE-17
**Added:** 2026-12-17 for design D-116-7g (decision half) and D-116-7h.
**Owner decisions pending (default used, not blocking a start):** OD-116-8 (`/metrics` bearer under `private_network`): no, to avoid a regression in internal scraping. F-116-SHARE-01 (share route under `private_network`): the owner's; `false` keeps today's behaviour. F-116-EDGE-01 (ML sidecar reachable on the tailnet with basic auth) is deploy-adapter scope (knb).
**Coordination (not a blocker):** the `metrics:read` scope name is added in `internal/auth/scopes.go`, which carries another session's uncommitted edits today; that line is delivery work after those edits land.
**Requirements:** R-116-29, R-116-30
**Scenarios:** none in spec.md; scope is traced to the requirements above (SCN-116-011 covers the gate items that read these decisions)
**Surfaces:** `internal/api/router.go` (`/metrics` at `:73`, `/api/health` at `:83`, `POST /pwa/share` at `:546`), `internal/api/health.go` (detail from `:459`), `docs/Deployment.md`

### Implementation Plan

- Apply the per-exposure table of design D-116-7g: under `public`, `/metrics` needs a bearer with scope `metrics:read` (the adapter configures the scrape credential); unauthenticated `/api/health` returns `{"status":...}` only and the detail needs a session; `POST /pwa/share` needs a session (`pwa.share_requires_session: true`); probes get the probe rate limit (SCOPE-17). Under `private_network` the routes keep today's behaviour except the new per-IP limits.
- A new public route is added to the table by a design change, not by code alone; the inventory (SCOPE-06) enforces it.
- `docs/Deployment.md`: the ML sidecar, PostgreSQL, NATS and other infrastructure ports stay inside the private network under every exposure.
- Before the adapter declares `public`: an e2e check on the owner's phone browser that the installed PWA share sheet sends the `SameSite=Lax` session cookie with `POST /pwa/share` (UNVERIFIED today). Until it passes, `public` must not be declared; the result is recorded in `report.md`.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-18-01 | e2e-api | `tests/e2e/public_surface_test.go` | Under `public`: `/metrics` without a `metrics:read` bearer is `401`; unauthenticated `/api/health` returns status only; `POST /pwa/share` without a session is refused. Under `private_network`: the same routes keep today's responses. | `./smackerel.sh test e2e` |
| TP-18-02 | integration | `tests/integration/route_inventory_test.go` | Every unauthenticated route in the router is listed in the D-116-7g table with a decision per exposure. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] Every unauthenticated route has a per-exposure decision and behaves as decided under both exposures, proven by a recorded test run.
- [ ] `docs/Deployment.md` states the infrastructure-ports rule.
- [ ] The share-sheet cookie check on the owner's phone browser is recorded in `report.md` before any `public` declaration, or `public` stays undeclared.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 19: Consumption modes and the development candidate (Tier 2) (SCOPE-19)

**Status:** Blocked
**Depends On:** SCOPE-06, SCOPE-07
**Added:** 2026-12-17 for design D-116-15 and "Rendering tiers" (owner decision 4, owner-stated 2026-12-16: "same as 3"; quoted in `design.md` S9).
**Blocked by:** `[DEVKIT]` the Ozhiva development candidate kit (proposed X7) does not exist yet. The start-up refusals (SCN-116-022) and the evidence rule (SCN-116-024) can be built before it; the pinned-digest consume and the notice on a real candidate (SCN-116-023) cannot. `[OWNER:OD-116-7]` sets `ozhiva.dev_candidate_sunset_date` (PROPOSED 2027-03-31 by the Ozhiva coordinator) before the mode is used on any host.
**Requirements:** R-116-35 to R-116-39, P-TESTTIER
**Scenarios:** SCN-116-022, SCN-116-023, SCN-116-024
**Surfaces:** start-up gate (item 13 and the consumption-mode check), `internal/ozhivahost` (dev-candidate consume), `internal/shell` (`ShellNotice`, footer), SST `ozhiva.consumption_mode`, `ozhiva.dev_candidate_root_digest`, `ozhiva.dev_tool_digest`, `ozhiva.dev_candidate_label`, `ozhiva.dev_candidate_sunset_date`
**Naming note:** spec.md uses `ozhiva.consumption_mode` (`release` | `dev-candidate`) and "Development candidate, not a release" since UX-116-R1 was resolved on 2026-12-16; the plan uses the same names.

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-022 The development candidate is refused in production
  Given runtime.environment is "production"
    And ozhiva.consumption_mode is "dev-candidate"
  When the core starts
  Then it refuses to start
    And the refusal names the dev-candidate mode and the production environment
```

```gherkin
Scenario: SCN-116-023 A development candidate is always marked
  Given a developer host with ozhiva.consumption_mode "dev-candidate", a pinned candidate root digest and a pinned dev tool digest
  When any shell page is shown, including sign-in and error pages
  Then a first-party "Development candidate, not a release" notice is visible and cannot be dismissed
    And the notice says nothing shown counts as v1 acceptance evidence
    And every rendered revision records the consumption mode and the candidate root digest
```

```gherkin
Scenario: SCN-116-024 Test-tier evidence cannot close a release DoD item
  Given a rendering scope whose DoD needs a verified release
    And evidence recorded under the dev-candidate mode
  When completion of that scope is evaluated
  Then the evidence is not accepted for that item
    And the scope stays incomplete until release-profile evidence exists
```

### Implementation Plan

- `ozhiva.consumption_mode` is required at every start-up, also when rendering is off. Refused at start-up when `runtime.environment` is `production` (SCN-116-022), when `network.exposure` is `public` (gate item 13), or when the date is past `ozhiva.dev_candidate_sunset_date`. Each refusal uses the `RefusalMessage` shape.
- Integrity rests only on pinned digests (test keys derive from public labels): check the dev tool's SHA-256 against `ozhiva.dev_tool_digest`, run `release consume --profile test:<ozhiva.dev_candidate_label> --source layout:<dir>`, require the consumed root digest to equal `ozhiva.dev_candidate_root_digest`; a mismatch refuses rendering.
- Every `/shell` page, including sign-in and error pages, shows the non-dismissable first-party notice with the 12-character root digest and "Nothing shown here counts as v1 acceptance evidence"; the footer shows `Ozhiva: dev-candidate · <digest>`. Every rendered revision records `consumption_mode` and the consumed root digest.
- **Evidence rule.** Every test backing a release DoD item (SCN-116-013 to SCN-116-017, SCOPE-11 to SCOPE-14) asserts footer mode `release` and a release-profile consume receipt as its first step, so it fails by design on a development-candidate host. This scope adds the shared assertion helper and a test proving it refuses dev-candidate evidence. The knb production adapter also refuses to set the mode (deploy side).

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-19-01 | integration | `tests/integration/consumption_mode_gate_test.go` | **Regression:** SCN-116-022: `production` with `dev-candidate` refuses start-up naming both; `public` with `dev-candidate` refuses (gate item 13); a date past the sunset refuses; an absent mode key refuses. | `./smackerel.sh test integration` |
| TP-19-02 | e2e-ui | `web/pwa/tests/shell_dev_candidate_notice.spec.ts` | **Regression:** SCN-116-023: on a developer host in `dev-candidate` mode the notice is on every shell page including sign-in and error pages, has no dismiss control, says nothing counts as v1 acceptance evidence, and each rendered revision records the mode and root digest. | `./smackerel.sh test e2e-ui` |
| TP-19-03 | integration | `internal/ozhivahost/release_evidence_guard_test.go` | **Regression:** SCN-116-024: the release-evidence assertion used by SCOPE-11 to SCOPE-14 rejects a run whose footer mode is `dev-candidate` or whose receipt is not release-profile, with a named reason. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] SCN-116-022 The development candidate is refused in production: the mode is refused in production with both named. Its persistent regression test (`tests/integration/consumption_mode_gate_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-023 A development candidate is always marked: the notice is on every shell page, cannot be dismissed, and revisions record the mode and digest. Its persistent regression test (`web/pwa/tests/shell_dev_candidate_notice.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] SCN-116-024 Test-tier evidence cannot close a release DoD item: dev-candidate evidence is rejected for release items. Its persistent regression test (`internal/ozhivahost/release_evidence_guard_test.go`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] No evidence produced in this mode is recorded against a DoD item of SCOPE-11 to SCOPE-14.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 20: Rendering unavailable keeps the queue working (SCOPE-20)

**Status:** Blocked
**Depends On:** SCOPE-09, SCOPE-12
**Added:** 2026-12-17 for design "S10 and S11" failure handling and UX-116-R4 (now SCN-116-028 in spec.md).
**Blocked by:** `[AUTH]` the scenario approves a pending proposal, which needs SCOPE-09 (BUG-070-001). A missing or failing verification is enough to show the notice, so no Ozhiva release is needed for this scope.
**Requirements:** R-116-07, R-116-14, P-OPTIONAL
**Scenarios:** SCN-116-028
**Surfaces:** `internal/shell` (`/shell/apps/{app}` notice), `internal/ozhivahost` (verification result), the queue pages

### Use Cases (Gherkin)

Mirrored from [`spec.md`](spec.md) section 7, Given/When/Then unchanged, with the `Scenario:` line carrying the id.

```gherkin
Scenario: SCN-116-028 Rendering unavailable keeps the queue working
  Given the pinned release fails verification at start-up
  When the owner opens an app in the shell
  Then a first-party "Rendering unavailable" notice shows one reason line
    And no digest or error code is shown on the page
    And the owner can still open the queue, approve a pending proposal and see its receipt
```

### Implementation Plan

- When verification fails (tool digest mismatch, consume refusal, root digest mismatch, missing receipt, poisoned module), `/shell/apps/{app}` shows the first-party notice with one of the three reason lines in spec.md "Rendering unavailable notice"; digests and codes go to the log only.
- The queue, confirmation and receipt pages do not depend on the Ozhiva host and keep working.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-20-01 | e2e-ui | `web/pwa/tests/shell_rendering_unavailable.spec.ts` | **Regression:** SCN-116-028: with a layout whose verification fails, opening an app shows "Rendering unavailable" with one reason line and no digest or code; the owner then opens the queue, approves a pending proposal and sees its receipt. | `./smackerel.sh test e2e-ui` |

### Definition of Done

- [ ] SCN-116-028 Rendering unavailable keeps the queue working: the notice shows one reason line with no digest or code and the queue still approves and shows receipts. Its persistent regression test (`web/pwa/tests/shell_rendering_unavailable.spec.ts`) fails before the change and passes after it, both runs recorded in `report.md`.
- [ ] The log holds the digest and code for every verification failure shown.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`, and `./smackerel.sh test e2e`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Scope 21: Remove the development-candidate mode after the first pre-release (SCOPE-21)

**Status:** Blocked
**Depends On:** SCOPE-12, SCOPE-19
**Added:** 2026-12-17 for design D-116-15 "Sunset".
**Blocked by:** `[REL]` the first pre-release must be published and consumed through SCOPE-12. The mode also ends on `ozhiva.dev_candidate_sunset_date` (OD-116-7), whichever comes first.
**Requirements:** R-116-37 (sunset), D-116-15
**Scenarios:** none in spec.md; scope is traced to the requirements above
**Surfaces:** the start-up gate, `internal/ozhivahost`, `internal/shell` notice, SST keys `ozhiva.dev_candidate_*` (removal is a contract step: every reader is removed in the same change)

### Implementation Plan

- Remove the `dev-candidate` value of `ozhiva.consumption_mode`, the `ozhiva.dev_candidate_*` keys and `ozhiva.dev_tool_digest`, the dev consume path and the notice. A configuration that still sets the mode refuses start-up with a named reason.
- Consumer sweep: SST, config generation, gate, host, shell, tests, docs.

### Test Plan

| ID | Type | File/Location | What it proves | Command |
|---|---|---|---|---|
| TP-21-01 | integration | `tests/integration/consumption_mode_gate_test.go` | After removal, `dev-candidate` refuses start-up with a named reason and no reader of the removed keys remains. | `./smackerel.sh test integration` |

### Definition of Done

- [ ] The `dev-candidate` mode and its keys are removed and a configuration that sets them refuses start-up.
- [ ] Consumer impact sweep complete: zero first-party references to the removed keys remain.
- [ ] Broader regression suite passes with no previously green test broken: `./smackerel.sh test unit` and `./smackerel.sh test integration`.
- [ ] Build Quality Gate: `./smackerel.sh check`, `./smackerel.sh lint` and `./smackerel.sh format --check` report zero warnings, no skipped or ignored tests, artifact lint clean, and documentation for the touched surface updated (`docs/Development.md` and the managed docs named in the Implementation Plan).

---

## Open Items And Owner Decisions

| Id | Item | Plan default | Route |
|---|---|---|---|
| OD-116-1 | Ship the shell on the shared-token session plus a guard before BUG-070-001 closes? | No: wait. Interim described in design, not approved | Owner |
| OD-116-2 | Network exposure | **Resolved 2026-12-16 (owner decision 6):** normal network operation, declared in `network.exposure` and enforced by the start-up gate; first deployment `private_network` on the owner's deploy host (SCOPE-06, SCOPE-16 to SCOPE-18). The tailnet-only default is superseded | closed |
| OD-116-3 | How Smackerel obtains `release consume` without Ozhiva source | Still open; Smackerel needs a static musl `linux-amd64` and `linux-arm64` bundle pinned by digest and delivered by the adapter (D-116-17) | Ozhiva 030 DG-030-004, owner |
| OD-116-4 | One installable shell app or two | Two manifests | Owner |
| OD-116-5 | Ozhiva to publish ABI-level vectors | Requested | Ozhiva 030 |
| OD-116-6 | `Secure` cookie only in production mode (`web_login.go:84-89`) | **Closed 2026-12-16:** `Secure` and `__Host-` on every secure request regardless of environment (SCOPE-16) | closed |
| OD-116-7 | Development-candidate sunset date | PROPOSED 2027-03-31; the owner sets `ozhiva.dev_candidate_sunset_date` (SCOPE-19 Blocked on it) | Owner |
| OD-116-8 | `/metrics` bearer under `private_network` | No (SCOPE-18) | Owner |
| F-116-RETIRE-01 | Page-by-page retirement list | Cards only, others stay (PROPOSAL) | Owner |
| F-116-SHARE-01 | Auth posture of `/pwa/share` | **Partly resolved 2026-12-16:** session required under `public`; under `private_network` the owner sets `pwa.share_requires_session` (`false` keeps today's behaviour) | Owner (`private_network` only) |
| F-116-EDGE-01 | ML sidecar reachable on the tailnet with basic auth | Deploy-adapter scope; must stay private under every exposure (SCOPE-18 docs) | knb |
| F-116-DESIGN-NET-01 | Plan still had the tailnet-only SCOPE-06 | **Resolved 2026-12-17:** SCOPE-06 rewritten to the exposure-readiness gate | closed |
| F-116-RELEASE-01 | "public" (README) versus private registry (Direction) | **Closed 2026-12-16 (owner decision 5):** the private-registry release is a pre-release channel verified like a release (SCOPE-12, SCN-116-027) | closed |
| F-116-FLAG-01 | No flag | `flagsIntroduced: []` | `bubbles.train` |
| F-PLAN-ADD-01 | Scenarios SCN-116-019 to G03 are planning-added and not in `spec.md` | Kept in scopes and manifest, labelled | `bubbles.analyst` |
| OWNER-MODEL | Model extractor under "no agent" (F-115-EXTRACT-01, F-117-EXTRACT-01) | **Resolved 2026-12-16** in specs 115 and 117; not used by anything in this packet | closed |
| F-PLAN-116-CONF-01 | SCN-116-017's host wire conformance vectors do not exist yet (Ozhiva spec 030 deliverable; design conflict 5) | SCOPE-11 compares with Node-loader output only and says so until the vectors exist | Ozhiva 030 |

## Planning Reconciliations Touching This Packet

Logged in full in [report.md](report.md). `spec.md` was **not** edited (it is owned by `bubbles.analyst`); each item below changes the plan only and is routed for a spec text amendment where noted.

- **PR-03 (effect executor home).** The calendar effect executor and the Google credential have no home once `gcal_client.go` is deleted. Added as scope 04 here (likely home named by the design). Spec 117 Non-goal 1 is read as "no new platform capability beyond 114 to 116".
- **PR-07 (Ozhiva dependency named).** Scopes 11 to 15 name Ozhiva spec 028 Scopes 6 and 7, FR-030-009, and the absence of host wire conformance vectors. Spec 116 design conflicts 3 and 5 are resolved plan-side.
- **PR-08 (interim promotion).** Scope 10 replaces the interim terminal promotion; see spec 115 scope 05.
- **PR-12 (Telegram/alert).** Specs 054/055 are inbound only (design conflict 2); scope 05 reuses the existing sender.
- **PR-02, PR-14.** Priority numbering with dependency gating; spec 115 SCOPE-09 injects the operation allowlist so 115 no longer waits for a 116 fixture.
- **F-116-RETIRE-01 / card pages.** Scope 08 inventories pages; the design list of kept groups is a proposal.
- **PR-16 (2026-12-16 additions, planned 2026-12-17).** SCOPE-06 rewritten from "tailnet bind" to the exposure-readiness gate with SCN-116-011's amended text; scopes 16 to 18 split the cookie, rate-limit and unauthenticated-surface work the design groups under S5, so each has one outcome. SCOPE-12 covers the pre-release channel and release inputs (SCN-116-027). SCOPE-19 is the Tier 2 development-candidate mode; its evidence rule is written into the DoD of SCOPE-11 to SCOPE-14. SCOPE-20 is rendering unavailable (SCN-116-028). SCOPE-21 removes the development-candidate mode after the first pre-release. SCOPE-11's "dev-only exception the owner has not approved" text is superseded by D-116-15 and kept for history. The SCN-116-017 conformance vectors still do not exist.

<!-- plan counts: test-plan rows 45, DoD items 107 (recounted 2026-12-17) -->
