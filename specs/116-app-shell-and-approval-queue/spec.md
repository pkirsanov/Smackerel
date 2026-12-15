# Feature: 116 App Shell And Approval Queue

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L5, authority plane), shared contracts, dependency table, critical path
**Date:** 2026-12-15

---

## 1. Problem Statement

The owner wants to open one generic Smackerel page from a browser on another machine or a phone, see an agent-authored app's screens, interact with them, and approve or deny proposed changes, with no agent running and with Telegram optional.

Today Smackerel has none of the pieces:

| Claim | Source |
|---|---|
| There is no approval queue. The nearest things are a per-conversation confirm card state machine and a photo-action token, neither of which persists arguments for a later owner decision across surfaces. | `internal/assistant/confirm/machine.go` (three outcomes over a pending row), `internal/api/photos_actions.go` |
| Nothing in Smackerel consumes Ozhiva. | `grep -i ozhiva internal cmd go.mod` returns no match (2026-12-15) |
| The web UI is several disjoint surfaces: static PWA files, server-rendered pages, and card-rewards templates. | `web/pwa/` (about 60 files), `internal/web/templates.go`, `internal/web/cardrewards_templates.go`, `specs/100-*/spec.md` |
| The share-to-capture target is a PWA manifest entry served by an **unauthenticated** route, and its page posts to `/api/capture` with the same-origin cookie. | `web/pwa/manifest.json` (`share_target`), `internal/api/router.go:545-547`, `internal/api/pwa.go:318-370` |
| `webAuthMiddleware` admits only the shared token (header or cookie) and is the middleware in front of `/cards`. The per-user session authenticator and the product CSRF/Origin guard exist but have no non-test caller; BUG-070-001 is `blocked`. | `internal/api/router.go:915-950`, `internal/auth/request_authenticator.go:115`, `internal/api/mutation_trust_guard.go`, `specs/070-*/bugs/BUG-070-001-*/state.json` |
| The configured host bind is loopback; a deploy adapter supplies tailnet bind and TLS. | `config/smackerel.yaml:53` (`host_bind_address: "127.0.0.1"`), `specs/042-tailnet-edge-bind-pattern/spec.md` |
| `/mcp` read-only delivery is in progress and its write-proposal lifecycle is deferred. | `specs/109-mcp-knowledge-server/scopes.md` scope table note |

Ozhiva facts this spec depends on, checked 2026-12-15 in the Ozhiva repository:

| Claim | Source |
|---|---|
| In the demo, the WebAssembly core runs in the host server. The browser loads only the DOM/SVG profile and talks to the host over HTTP and server-sent events. | `demo/core.mjs:421` (`loader.instantiateFromBytes`), `demo/viewer.html`, `demo/server.mjs` |
| The demo server binds `127.0.0.1` only and calls itself not a product server. It is Node. | `demo/server.mjs:14,59` |
| The core module imports nothing, so a Go host may be able to run it. Unproven. | `packages/ozhiva-core-loader/src/index.ts:75` (`NO_IMPORTS`) |
| `ActionProposal` has prepare, inspect, cancel and link-receipt only. It holds an argument digest, never values. | `crates/ozhiva-surface-core/src/action.rs` (header comment, `argument_digest`) |
| Templates re-bind resource references only. | `crates/ozhiva-surface-core/src/template.rs` |
| A host consumes one public, immutable release and may not vendor, fork, copy, path-reference or patch. No release exists. | Ozhiva `README.md` "Host And Consumer Boundary" |

---

## 2. Outcome Contract

**Intent:** The owner opens one generic Smackerel shell, from any browser on the tailnet, sees a frozen app's screens rendered by a pinned, released Ozhiva, acts on them, and approves or denies each resulting proposal in a confirmation the host owns, with no AI agent and no Telegram.

**Success Signal:** From a second machine, the owner opens the shell, signs in with the existing web login, sees the card-rewards wallet screen, taps an offer activation, sees a pending proposal in the queue, approves it in the shell's own confirmation, and sees the offer marked activated with a receipt. Stopping every agent, the model gateway and the Telegram bot changes none of this.

**Hard Constraints:**
- Fully self-contained: screens, interactions and approvals work in the shell. Telegram is optional alerts only, never required.
- No AI-authored script runs in the browser. Only released Ozhiva code and first-party shell code run there.
- Confirmation is host-rendered trusted UI outside any surface. A surface can only prepare a proposal, never confirm or execute (shared contract "ActionProposal", constitution Principle 6 of Ozhiva).
- The host keeps argument values and checks them against the digest before executing, executes at most once, and links a receipt.
- Smackerel consumes one immutable Ozhiva release by root digest and never vendors, copies, path-references or patches Ozhiva source. A test-key candidate is not a release.
- Smackerel's Go core is the only orchestrator. The host side is implemented in Go.
- Network exposure is **tailnet-only by default** (a DEFAULT the owner can change). No concrete hostnames in Smackerel; the deploy adapter supplies bind and TLS.
- Share-to-capture keeps working.

**Failure Condition:** The feature fails if an approval can be given from inside a surface, if an argument can change between approval and execution without refusal, if the shell needs Telegram or an agent, if any Ozhiva source is copied into this repository, or if the share target stops capturing.

---

## 3. What Is Blocked On An Ozhiva Release And What Is Not

This is a hard dependency and is stated plainly.

- **Rendering scopes CANNOT complete** without a published Ozhiva release that contains the host kit (Ozhiva spec 030, proposed) and without owner inputs HC-1 to HC-7 and HC-9 (Ozhiva `docs/Release_Consumption.md` "What Remains External"). A test-key candidate is not a release. A dev-only exception to consume an unreleased candidate is listed below as a PROPOSAL only. It is not planned work and needs the owner's explicit approval.
- **Everything else is NOT blocked** and goes first: the persisted approval queue, host-owned confirmation, the first-party shell chrome and queue page, auth wiring and CSRF, share-to-capture, tailnet default, optional Telegram alert.

| Part | Blocked on release? |
|---|---|
| Approval queue: persisted proposals, argument digest, confirm, execute-once, receipt, audit | No |
| First-party shell chrome: sign-in, app list, queue page, confirmation page (server-rendered, first-party) | No |
| Auth wiring: per-user session and mutation trust guard for shell routes | No (depends on BUG-070-001) |
| Share-to-capture preserved | No |
| Tailnet-only default, deploy adapter contract | No |
| Optional Telegram alert | No |
| Release consumption gate (`release consume` under trust and signer policy) | Needs a release to run against; design and the gate itself can be built with a local layout |
| Go host adapter: running the Ozhiva core in Go (wazero) incl. proof step | Mechanism can be proven against test candidates; the shipped build needs the release |
| Rendering app screens with the host kit module in the browser | **Yes** |
| Interactions through Ozhiva `actions.prepare` | **Yes** (queue accepts proposals from first-party shell controls before that) |
| Old PWA page retirement at parity | **Partly**: pages whose parity depends on rendered app screens (card wallet) wait |

**PROPOSAL (needs owner approval, not planned work):** allow a clearly marked dev-only path that consumes an unreleased test-key candidate on a developer host so rendering can be exercised before HC items close. It would not satisfy the host boundary and must never run on the owner's production instance.

---

## 4. Existing Specs Checked For Overlap

| Spec | Relation | Decision |
|---|---|---|
| 100 unified journey UI (done, superseded), 105, 106 (in progress, superseded) | Previous shell and navigation work | **Superseded by Direction.** No new work on them. The shell here does not extend them. 106's CSRF/Origin contract is the origin of the mutation guard this spec needs. |
| 073 web/mobile assistant frontend, 069 assistant HTTP transport | Assistant client | **Unchanged.** The assistant front door stays "decide later" (Direction §5). |
| 033 mobile capture (done) | Owns share target and capture offline queue | **Preserve.** This spec must not break its behaviour. Share-to-capture is a Hard Constraint. |
| 042 tailnet edge bind (done), 044 per-user bearer auth, 060 scope claim, 070 web login (done), BUG-070-001 (blocked) | Network and auth foundations | **Consume.** BUG-070-001 is a prerequisite for browser mutations (F-116-AUTH-01). |
| 057 browser login redirect | Login redirect | **Consume.** |
| 061 conversational assistant (`internal/assistant/confirm`) | Confirm-card state machine bound to one conversation | **Do not extend.** It is conversation-scoped with a timeout; the queue needs persistent proposals with argument digest and receipts. Whether to share code is a design question (F-116-CONFIRM-01). |
| 077 PWA browser test harness | Playwright harness | **Reuse** for shell browser tests. |
| 109 MCP knowledge server (read-only, in delivery) | Agent reads | **Unchanged.** MCP Apps is secondary and after the first version; not in this spec. |
| 114 typed record store, 115 app runtime | Data and declared actions | **Depends on both.** |
| 117 card-rewards cutover | First app and parity | **Consumer.** |
| 054/055 notification handler and ntfy adapter | Existing notification delivery | **Candidate for the optional alert** (design decides; F-116-ALERT-01). |
| 043 ollama test infra, 099 preflight | Unrelated | None. |
| Ozhiva specs 030 (host kit, proposed), 031 (release enablement, proposed), 025, 027 | Provide the release | **External dependency** (X1 to X3 in Direction.md). |

---

## 5. Domain Capability Model

### 5.1 Primitives

| Primitive | Meaning |
|---|---|
| `Shell` | The one generic, first-party web application served by the Go core. Contains no app-specific code. |
| `AppSurface` | The rendered result of one app's render function at one snapshot. |
| `Proposal` | A request to run a declared action: app, version digest, snapshot identity, action name, argument values held by the host, argument digest, side-effect class, expiry, status. |
| `Decision` | The owner's approve or deny, made in host-rendered UI, recorded with actor and time. |
| `Receipt` | The record that an approved proposal ran exactly once, with outcome. |
| `ReleasePin` | The Ozhiva release root digest the host runs, plus trust and signer policy identities. |
| `Alert` | An optional outbound notice that a proposal is waiting. Never an approval channel. |

### 5.2 Lifecycle

`Proposal: prepared -> approved -> executing -> executed | failed` or `prepared -> denied | cancelled | expired`. A proposal never goes back. Execute is at most once. `Decision` is separate from `Proposal` so the record shows who decided what.

### 5.3 Policies every implementation must obey

1. **P-HOSTCONFIRM** Confirmation is rendered by the host, outside any surface. A surface's input can only prepare or cancel.
2. **P-DIGEST** Execution first recomputes the digest of the stored argument values and refuses on mismatch.
3. **P-ONCE** An approved proposal executes at most once. A second attempt reports the first Receipt.
4. **P-EXPIRE** An expired proposal cannot be approved.
5. **P-CLASS** `outbound` proposals always wait for a human decision. `none` and `self` may be auto-approved only by a recorded owner policy.
6. **P-NOSCRIPT** The shell serves no script that an agent authored. Pages load first-party shell code and, for rendering, released Ozhiva code only.
7. **P-PIN** The host runs exactly one pinned release and refuses to start rendering if verification fails.
8. **P-TRUST** Every state-changing request from a browser passes session authentication and the mutation trust guard.
9. **P-OPTIONAL** Removing Telegram or alerts changes no capability.
10. **P-DEFAULTPRIVATE** The default bind is tailnet-only. Public exposure needs an explicit owner change.

### Single-Capability Justification

Not applicable. Triggers apply: a new capability (approval queue) and multiple later consumers (apps 1 to 6, MCP Apps projection, Telegram alert). The model is surface-neutral and channel-neutral.

---

## 6. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Owner | The single human owner | See apps, act, decide | Sign in; approve or deny; change policy |
| Browser on another machine or phone | The same owner | Reach the shell remotely | Same, via tailnet |
| Frozen app (115) | A promoted version | Provide screens and declared actions | Prepare proposals only |
| Approval executor | Core component | Execute once after approval | Call the action Function |
| Authoring or awakened agent | Not part of runtime | None in the shell | No access; MCP only |
| Alert recipient | Telegram or ntfy, optional | Be told something waits | Receives no approval power |
| Deploy adapter (knb) | Another repository | Provide tailnet bind and TLS | Out of scope here |

---

## 7. Use Cases

### UC-116-001 Open the shell remotely
Owner opens the tailnet address in a phone browser, signs in with the existing web login, sees the app list.

### UC-116-002 View an app screen
Shell asks the app runtime for the render function's operations at a snapshot; the host adapter hands them to the Ozhiva core; the browser draws the DOM/SVG profile output. **Blocked on a release.**

### UC-116-003 Prepare a proposal from a screen
An interaction on a screen prepares a proposal for a host-registered action.

### UC-116-004 Review and decide
Owner opens the queue, sees action, app version, argument values and side-effect class in host-rendered UI, and approves or denies.

### UC-116-005 Execute once and receive a receipt
Approved proposal executes; the receipt is linked; the surface shows the new state.

### UC-116-006 Be told something waits (optional)
An alert says a proposal is pending. The owner still decides in the shell.

### UC-116-007 Share to capture
A phone share sheet sends a link to Smackerel; it is captured as today.

### UC-116-008 Retire an old page
When a shell screen reaches parity, the old PWA page is removed.

---

## 8. Business Scenarios

#### SCN-116-001 A proposal persists arguments and a digest
```gherkin
Given an app action "activate offer" with an argument schema
When a proposal is prepared with offer id O
Then the host stores the argument values and their digest
  And the proposal is "prepared" with an expiry
```

#### SCN-116-002 Approval is made only in host UI
```gherkin
Given a rendered surface with a button labelled "Approve"
When the owner activates it
Then no approval is recorded
  And the host's own confirmation page is the only place that records a Decision
```

#### SCN-116-003 A tampered argument is refused
```gherkin
Given an approved proposal whose stored values were altered after approval
When execution starts
Then the digest check fails
  And nothing executes
  And the refusal is recorded
```

#### SCN-116-004 Execution happens once
```gherkin
Given an approved proposal
When two executions race
Then exactly one runs
  And the other returns the first Receipt
```

#### SCN-116-005 An expired proposal cannot be approved
```gherkin
Given a prepared proposal past its expiry
When the owner opens it
Then approve is unavailable
  And the status reads expired
```

#### SCN-116-006 Outbound proposals never auto-approve
```gherkin
Given an action classed outbound and an auto-approve policy for self actions
When the action is proposed
Then it waits for a human decision
```

#### SCN-116-007 The queue works with no agent, no model, no Telegram
```gherkin
Given the model gateway, every agent and the Telegram bot are stopped
When the owner approves a pending proposal
Then it executes and a receipt is shown
```

#### SCN-116-008 An alert is optional
```gherkin
Given alerts are not configured
When a proposal is prepared
Then it appears in the queue
  And no error about alerts is raised
```

#### SCN-116-009 Unauthenticated access is refused
```gherkin
Given no session
When any shell route or queue API is requested
Then a browser navigation is redirected to sign-in
  And an API call gets 401
```

#### SCN-116-010 A forged cross-site approval is refused
```gherkin
Given a signed-in owner and a page on another origin
When that page submits an approval request
Then the mutation trust guard refuses it
  And no Decision is recorded
```

#### SCN-116-011 Default exposure is tailnet-only
```gherkin
Given a default configuration
When the bind address is resolved
Then it is not a public interface
  And a change to a public bind requires an explicit owner setting
```

#### SCN-116-012 Share-to-capture still works
```gherkin
Given the installed PWA share target
When a URL is shared from a phone
Then it is captured as before
```

#### SCN-116-013 The release pin is verified before rendering (blocked on release)
```gherkin
Given a configured release root digest
When the host starts
Then it verifies the release under the trust and signer policy
  And refuses to render if verification fails
```

#### SCN-116-014 A test-key candidate is refused as a release (blocked on release)
```gherkin
Given a candidate signed with a test key
When the host verifies it as a release
Then verification fails
```

#### SCN-116-015 Only released and first-party code runs in the browser (blocked on release)
```gherkin
Given a rendered app screen
When the page is inspected
Then every script is first-party shell code or released Ozhiva code
  And no app-supplied script is present
```

#### SCN-116-016 A screen shows the version and snapshot it was drawn from (blocked on release)
```gherkin
Given a rendered surface
When the revision is recorded
Then it names the app version digest and the snapshot identity
```

#### SCN-116-017 The Go host runs the core (blocked on a release, proof step first)
```gherkin
Given the pinned core module
When the Go host instantiates it with no imports
Then it passes the host wire conformance vectors
  And if it cannot, the design records the failure and the fallback
```

#### SCN-116-018 Old pages retire only at parity
```gherkin
Given an old PWA page and its shell replacement
When an acceptance comparison passes
Then the old page and its route are removed
  And a page with no replacement stays
```

---

## 9. UI Scenario Matrix

| Scenario | Actor | Entry point | Steps | Expected outcome | Screen(s) |
|---|---|---|---|---|---|
| Sign in | Owner | Tailnet shell address | Enter credentials | App list | Sign-in, App list |
| Review a proposal | Owner | Queue | Open item, read arguments, approve | Receipt | Queue, Confirmation |
| Deny | Owner | Queue | Open item, deny | Proposal denied | Queue, Confirmation |
| View app screen | Owner | App list | Open app | Rendered surface (blocked on release) | App surface |
| Prepare from screen | Owner | App surface | Tap control | Pending item (blocked on release before first-party controls exist) | App surface, Queue |
| Empty queue | Owner | Queue | Open | "Nothing waiting" | Queue |
| Expired item | Owner | Queue | Open expired | Approve unavailable | Confirmation |
| Phone width | Owner | Any | Open on narrow screen | No horizontal scroll; confirmation readable | All |

UX direction is owned by `bubbles.ux`. The confirmation must show argument values in plain text, side-effect class and app version.

---

## 10. Requirements

**Approval queue (not blocked)**
- **R-116-01** The store SHALL persist each proposal with app id, version digest, snapshot identity, action name, argument values, argument digest, side-effect class, expiry and status.
- **R-116-02** Argument values SHALL be stored by the host. The digest SHALL be computed with the same canonical rule as Ozhiva's `arguments_digest`. Compatibility is verified against Ozhiva conformance vectors when a release exists (F-116-DIGEST-01).
- **R-116-03** Approval and denial SHALL be possible only in host-rendered pages or API calls that carry an authenticated session and a valid mutation proof.
- **R-116-04** Execution SHALL re-check the digest, run at most once, and link a receipt.
- **R-116-05** Every proposal, decision and execution SHALL be audited with actor, time and outcome.
- **R-116-06** `outbound` actions SHALL NOT be auto-approved. Auto-approval of `none` and `self` needs an explicit, recorded owner policy.
- **R-116-07** The queue SHALL apply writes through the record store (114) and the action Function (115) only.

**Shell and auth (not blocked)**
- **R-116-08** The shell SHALL be one generic first-party web app with no app-specific code.
- **R-116-09** Sign-in SHALL use the existing web login. Shell routes SHALL use per-user session authentication and the mutation trust guard. This requires BUG-070-001 to be closed (F-116-AUTH-01); `webAuthMiddleware` alone is not sufficient.
- **R-116-10** The shell SHALL be reachable from another machine only through the deploy adapter's tailnet bind. The default SHALL be tailnet-only and SHALL be a configuration value in the SST. No concrete hostnames in this repository.
- **R-116-11** Share-to-capture (`web/pwa/manifest.json` `share_target` and `POST /pwa/share`) SHALL keep working. Its auth posture is out of scope except that it must not regress.
- **R-116-12** The shell MAY be installable as a PWA.
- **R-116-13** An optional alert MAY notify that a proposal waits. It SHALL carry no approval power and SHALL be removable without effect on other capabilities.

**Rendering (blocked on a release)**
- **R-116-14** The host SHALL verify one pinned release with `release consume` under a trust policy and signer policy before rendering, and SHALL refuse otherwise.
- **R-116-15** The host adapter SHALL be written in Go. It SHALL NOT vendor, copy, path-reference or patch Ozhiva source.
- **R-116-16** Before building the adapter, a proof step SHALL show that the pinned core module runs in a Go engine and passes the host wire conformance vectors. A failed proof SHALL route to design with a fallback.
- **R-116-17** The browser SHALL load only released Ozhiva browser code (the host kit module) and first-party shell code. The shell SHALL serve those from the release, not from a copy.
- **R-116-18** The host SHALL read records at one snapshot, issue an immutable resource handle (digest, schema identity, snapshot identity, provenance, expiry) and record the app version and snapshot identity on every rendered revision (shared contract "Snapshot binding").
- **R-116-19** The core runs in the host server, and the browser runs the DOM/SVG profile. This differs from the owner's 2026-12-15 wording "wasm core and profile in the browser" and follows the demo. The owner may override (Direction.md owner items).
- **R-116-20** Interactions SHALL be prepared as `ActionProposal/v1` for host-registered actions through Ozhiva `actions.prepare`, and SHALL never confirm or execute.

**Retirement**
- **R-116-21** An old PWA page SHALL be retired only when a shell replacement passes an acceptance comparison. A page with no replacement SHALL stay. A parity inventory is required before any retirement scope (F-116-RETIRE-01).

---

## 11. Non-Functional Requirements

- **Security:** CSRF/Origin guard on all browser mutations; session cookies HttpOnly and Secure in production; the shell sets a content security policy that allows only first-party and released-Ozhiva script sources; no secrets in alerts.
- **Accessibility:** the confirmation page works with keyboard and screen reader and does not rely on color alone. Surface accessibility is the Ozhiva profile's responsibility.
- **Mobile:** layouts work at phone width without horizontal scroll.
- **Performance:** queue page and confirmation render time and surface refresh latency are measured in design; no number is claimed.
- **Availability:** the queue works when the model gateway and Telegram are down.
- **Configuration:** bind address, expiry durations, alert settings and release pin come from `config/smackerel.yaml` and bundles; fail loud on absence.
- **Observability:** proposals, decisions, refusals and executions emit bounded-label metrics.

---

## 12. Non-Goals

1. MCP Apps projection (secondary, after the first version).
2. Public internet exposure.
3. Any approval inside an Ozhiva surface.
4. Telegram approvals (an alert only).
5. Multi-user roles (single owner).
6. A native mobile app.
7. Authoring tools for agents.
8. Spec 029 slices (PNG, rasterizer, font): not needed for the card wallet.
9. Weakening the Ozhiva host boundary.

---

## 13. Dependencies

| Needs | From | Id |
|---|---|---|
| Record store and snapshots | spec 114 | X4 |
| Declared actions, render functions, run ledger | spec 115 | X4 |
| Host kit in a published release | Ozhiva spec 030 | X1 |
| A published release | Ozhiva 025 (audit findings closed), 031, 027, owner HC items | X2 |
| Release role for host kit | Ozhiva 025 manifest amendment | X3 |
| Private registry on the owner's host | knb deploy adapter | X6 |
| Per-user auth and mutation guard mounted | BUG-070-001 | F-116-AUTH-01 |

---

## 14. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-116-AUTH-01 | BUG-070-001 is `blocked`; `NewRequestAuthenticator` and `MutationTrustGuard` have no non-test caller. Shell mutations need them. | `bubbles.plan`, bug owner |
| F-116-RETIRE-01 | The old PWA has about 60 files of pages (assistant, wiki, photos, drive, connectors, model connections) with no replacement app. "Old PWA pages retire" cannot mean all of them at parity. Needs a page-by-page inventory and an owner decision per page. | owner, `bubbles.plan` |
| F-116-CONFIRM-01 | Reuse of `internal/assistant/confirm` vs a new persisted queue. | `bubbles.design` |
| F-116-DIGEST-01 | Digest compatibility with Ozhiva `arguments_digest` can only be proven against a release or vectors. | `bubbles.design` |
| F-116-WAZERO-01 | Running the Ozhiva core in Go is plausible but unproven; wazero is not yet in `go.mod`. | `bubbles.design` |
| F-116-SHARE-01 | `/pwa/share` is served without authentication by design (spec 033). Whether that stays is outside this spec; it must not regress. | owner |
| F-116-ALERT-01 | Reuse of spec 054/055 notification delivery vs a new alert path. | `bubbles.design` |
| F-116-FLAG-01 | No flag declared; bundle edits belong to `bubbles.train`. | `bubbles.train` |
| F-116-RELEASE-01 | Ozhiva README says "public" release; Direction says private registry. Wording tension, not resolved here. | owner |

---

## Product Principle Alignment

- Constitution Principle 5 (explicit on action) is the queue.
- Principle 11 (local-first): self-contained, tailnet-only default.
- Principle 6 (invisible by default): alerts are optional and quiet.

---

## Release Train

Targets `next`. Assignment proposed; owned by `bubbles.train`. `flagsIntroduced: []` by design (F-116-FLAG-01).

---

## Exposure Contract

| Capability | Surface class | Surface id | Status | Plan |
|---|---|---|---|---|
| Approval queue page and confirmation | uiRoute | shell queue and confirmation routes (ids set in design) | planned | This spec, unblocked scopes first |
| Queue API (prepare, list, decide) | httpRoute | queue endpoints (ids set in design) | planned | This spec |
| App list and shell chrome | uiRoute | shell root route | planned | This spec |
| Rendered app surface | uiRoute | shell app route | planned | This spec, blocked on release |
| Share-to-capture | uiRoute | `/pwa/share` | delivered | Existing (spec 033); must not regress |
| Optional alert | internal | alert dispatcher called by the queue | planned | This spec |

Only the share route is `delivered`, and it is preserved here, not built here.
