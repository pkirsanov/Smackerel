# Feature: 116 App Shell And Approval Queue

**Status:** `not_started` · **Workflow mode:** `product-to-planning` · **Release train:** `next`
**Authored by:** `bubbles.analyst` (requirements only; no source file changed, no test run)
**Plan of record:** [`docs/Direction.md`](../../docs/Direction.md) §2 (L5, authority plane), shared contracts, dependency table, critical path
**Date:** 2026-12-15 · **Amended:** 2026-12-16 by `bubbles.analyst` (owner decisions 1, 4, 5 and 6: MCP Apps later shape, three rendering tiers, pre-release channel, normal network exposure; see Direction.md "Owner decisions 2026-12-16")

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
| The configured host bind is loopback; a deploy adapter supplies the external bind and TLS. On the first deployment the adapter puts a host reverse proxy on the tailnet interface that terminates TLS with a Tailscale certificate and adds HSTS; the core stays on loopback. | `config/smackerel.yaml:40-53` (`host_bind_address: "127.0.0.1"`), `.github/copilot-instructions.md:231-277`, `specs/042-tailnet-edge-bind-pattern/spec.md`; the knb-owned deploy adapter (checked 2026-12-16) |
| `/api` has `middleware.Throttle(100)`: a global concurrency cap, not a per-client limit. Per-IP limits exist only on OAuth (10/min) and web login, logout and register (20/min). | `internal/api/router.go:79-80`, `:447-453`, `:456-466` |
| Forwarded headers are trusted only from `runtime.trusted_proxies`. | `internal/api/router.go:34-40` |
| The auth cookie is `Secure` only when `Environment == "production"`. | `internal/api/web_login.go:83-90` |
| `/api/health` and `/readyz` are unauthenticated. | `internal/api/router.go:77-83` |
| `/mcp` read-only delivery is in progress and its write-proposal lifecycle is deferred. | `specs/109-mcp-knowledge-server/scopes.md` scope table note |

Ozhiva facts this spec depends on, checked 2026-12-15 in the Ozhiva repository:

| Claim | Source |
|---|---|
| In the demo, the WebAssembly core runs in the host server. The browser loads only the DOM/SVG profile and talks to the host over HTTP and server-sent events. | `demo/core.mjs:421` (`loader.instantiateFromBytes`), `demo/viewer.html`, `demo/server.mjs` |
| The demo server binds `127.0.0.1` only and calls itself not a product server. It is Node. | `demo/server.mjs:14,59` |
| The core module imports nothing, so a Go host may be able to run it. Unproven. | `packages/ozhiva-core-loader/src/index.ts:75` (`NO_IMPORTS`) |
| `ActionProposal` has prepare, inspect, cancel and link-receipt only. It holds an argument digest, never values. | `crates/ozhiva-surface-core/src/action.rs` (header comment, `argument_digest`) |
| Templates re-bind resource references only. | `crates/ozhiva-surface-core/src/template.rs` |
| A host consumes one public, immutable release and may not vendor, fork, copy, path-reference or patch. No release exists. (Owner decision 5, 2026-12-16: the private-registry release Smackerel consumes is a pre-release channel; see R-116-34.) | Ozhiva `README.md` "Host And Consumer Boundary" |
| `--profile test:<label>` exists only in builds with the Cargo feature `release-test-support` and derives test anchors from the label. `release consume` uses the same profile context. A test key is refused in the release profile with `anchor_untrusted_test_key`. | Ozhiva `crates/ozhiva-release-tool/src/publish_cli.rs:50-75`, `:259-296`, `Cargo.toml:22`, `crates/ozhiva-release-tool/src/trust.rs:378-384` |

---

## 2. Outcome Contract

**Intent:** The owner opens one generic Smackerel shell, from any browser that can reach the deployment (the first deployment is on the tailnet on the owner's deploy host), sees a frozen app's screens rendered by a pinned, released Ozhiva, acts on them, and approves or denies each resulting proposal in a confirmation the host owns, with no AI agent and no Telegram.

**Success Signal:** From a second machine, the owner opens the shell, signs in with the existing web login and holds a per-user session (R-116-09; the shared-token session is not accepted on shell routes), sees the card-rewards wallet screen, taps to record an offer's activation, sees a pending proposal in the queue, approves it in the shell's own confirmation, and sees the offer marked "Activation recorded" with a receipt. Stopping every agent, the model gateway and the Telegram bot changes none of this.

**Hard Constraints:**
- Fully self-contained: screens, interactions and approvals work in the shell. Telegram is optional alerts only, never required.
- No AI-authored script runs in the browser. Only released Ozhiva code and first-party shell code run there.
- Confirmation is host-rendered trusted UI outside any surface. A surface can only prepare a proposal, never confirm or execute (shared contract "ActionProposal", constitution Principle 6 of Ozhiva).
- The host keeps argument values and checks them against the digest before executing, executes at most once, and links a receipt.
- Smackerel consumes one immutable Ozhiva release by root digest and never vendors, copies, path-references or patches Ozhiva source. A test-key candidate is not a release. In v1 that release is a pre-release on the owner's private registry (owner decision 5); it is verified exactly like a public release.
- Smackerel's Go core is the only orchestrator. The host side is implemented in Go.
- **Normal network operations (owner decision 6, 2026-12-16).** The shell and APIs are safe on any network they are placed on. Network position is never trust. The deploy adapter chooses the exposure; the product enforces the preconditions for it (§10 "Network exposure"). The first deployment is on the tailnet on the owner's deploy host. No concrete hostnames in Smackerel.
- Share-to-capture keeps working.

**Failure Condition:** The feature fails if an approval can be given from inside a surface, if an argument can change between approval and execution without refusal, if the shell needs Telegram or an agent, if any Ozhiva source is copied into this repository, or if the share target stops capturing.

---

## 3. What Is Blocked On An Ozhiva Release And What Is Not

This is a hard dependency and is stated plainly.

- **Rendering scopes CANNOT complete** without a published Ozhiva release that contains the host kit (Ozhiva spec 030, proposed) and without owner inputs HC-1 to HC-7 and HC-9 (Ozhiva `docs/Release_Consumption.md` "What Remains External"). A test-key candidate is not a release. Rendering can be exercised earlier on developer and test hosts through the dev-only development-candidate tier below, but evidence from that tier never completes a rendering scope.
- **Everything else is NOT blocked** and goes first: the persisted approval queue, host-owned confirmation, the first-party shell chrome and queue page, auth wiring and CSRF, share-to-capture, the exposure-readiness gate, optional Telegram alert.

| Part | Blocked on release? |
|---|---|
| Approval queue: persisted proposals, argument digest, confirm, execute-once, receipt, audit | No |
| First-party shell chrome: sign-in, app list, queue page, confirmation page (server-rendered, first-party) | No |
| Auth wiring: per-user session and mutation trust guard for shell routes | No (depends on BUG-070-001) |
| Share-to-capture preserved | No |
| Network exposure preconditions and start-up exposure-readiness gate, deploy adapter contract | No |
| Tier 1 contract rendering (first-party record view, no Ozhiva) | No |
| Tier 2 dev-only development candidate (`dev-candidate` mode on developer and test hosts) | Needs an Ozhiva development candidate kit, including a development tool build, that a consumer can obtain without source (X7: Ozhiva 031 development candidate kit, FR-031-016) |
| Optional Telegram alert | No |
| Release consumption gate (`release consume` under trust and signer policy) | Needs a release to run against; design and the gate itself can be built with a local layout |
| Go host adapter: running the Ozhiva core in Go (wazero) incl. proof step | Mechanism can be proven against test candidates; the shipped build needs the release |
| Rendering app screens with the host kit module in the browser | **Yes** |
| Interactions through Ozhiva `actions.prepare` | **Yes** (queue accepts proposals from first-party shell controls before that). Also depends on Ozhiva spec 028 scopes 6 and 7 through Ozhiva spec 030 FR-030-009, as design.md states (not re-verified here). |
| Old PWA page retirement at parity | **Partly**: pages whose parity depends on rendered app screens (card wallet) wait |

### 3.1 Three rendering tiers (owner decision 4, 2026-12-16, design delegated)

The owner delegated this: "design for best long term and what makes sense in v1". This supersedes the earlier "PROPOSED, needs owner approval" dev-only paragraph.

| Tier | What it is | Where it may run | What it can prove |
|---|---|---|---|
| **1 Contract** | Render functions emit operations validated against the local schema stub (spec 115). The shell shows a first-party record view at the shell app route. No Ozhiva code runs. | Anywhere | The render function, snapshot binding and queue work. Not rendering. |
| **2 Development candidate** | Under `ozhiva.consumption_mode: dev-candidate` the host consumes an Ozhiva development candidate (a test-key candidate layout) with `release consume --profile test:<label>`, using a pinned development tool build that has `release-test-support`. The layout is materialized into a content-addressed cache outside the repository, never vendored. | Developer and disposable test hosts only. Start-up refuses it when `runtime.environment` is `production` or `network.exposure` is `public`; the knb production adapter also refuses it (deploy-adapter obligation, R-116-36). | The Go host adapter and browser rendering mechanism work. Never release acceptance. |
| **3 Release** | The pinned pre-release (v1) or public release, verified with `release consume` under the release profile, trust policy and signer policy. | Any host, including the owner's production instance | Everything, including the v1 rendering DoD. |

Long-term law is unchanged: the host verifies one pinned release under the release profile (R-116-14). A test-key candidate is never a release. Nothing is vendored or copied. Tier 2 integrity rests only on the pinned candidate root digest and tool digest: test keys derive from public labels, so their signatures prove nothing.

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
| 054/055 notification handler and ntfy adapter | Inbound notification classifier and inbound ntfy source adapter, not an outbound delivery path | **Not used for the alert.** The optional alert uses Telegram's existing sender (F-116-ALERT-01, resolved in design.md). |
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
10. **P-EXPOSURE-READY** (replaces P-DEFAULTPRIVATE, owner decision 6). Network position is never trust. The exposure is an explicit SST value with no default. The core refuses to start when the preconditions for the declared exposure are not met.
11. **P-TESTTIER** The `dev-candidate` mode never runs in production or under `public` exposure, always shows its "Development candidate, not a release" notice, records its mode on every revision, and never produces evidence that closes a release DoD item.

### Single-Capability Justification

Not applicable. Triggers apply: a new capability (approval queue) and multiple later consumers (apps 1 to 6, MCP Apps projection, Telegram alert). The model is surface-neutral and channel-neutral.

---

## 6. Actors & Personas

| Actor | Description | Key Goals | Permissions |
|---|---|---|---|
| Owner | The single human owner | See apps, act, decide | Sign in; approve or deny; change policy |
| Browser on another machine or phone | The same owner | Reach the shell remotely | Same, over whatever network the deployment exposes (first deployment: the tailnet) |
| Frozen app (115) | A promoted version | Provide screens and declared actions | Prepare proposals only |
| Approval executor | Core component | Execute once after approval | Call the action Function |
| Authoring or awakened agent | Not part of runtime | None in the shell | No access; MCP only |
| Alert recipient | Telegram or ntfy, optional | Be told something waits | Receives no approval power |
| Deploy adapter (knb) | Another repository | Choose the exposure; provide the bind, TLS edge, certificate, DNS name and trusted-proxy list | Sets `network.exposure`; out of scope here otherwise |
| Developer or test host | A non-production instance | Exercise rendering before a release | May use the Tier 2 `dev-candidate` mode; never production |

---

## 7. Use Cases

### UC-116-001 Open the shell remotely
Owner opens the shell address in a phone browser (first deployment: an address on the tailnet), signs in with the existing web login, sees the app list.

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
Given an app action "offer.record_activation" with an argument schema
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
Given no per-user session (a shared-token session counts as none on shell routes, R-116-09)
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

#### SCN-116-011 Exposure preconditions are enforced
```gherkin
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

SCN-116-019 to SCN-116-021 are defined by `bubbles.plan` in `scenario-manifest.json`. The scenarios below were added 2026-12-16.

#### SCN-116-022 The development candidate is refused in production
```gherkin
Given runtime.environment is "production"
  And ozhiva.consumption_mode is "dev-candidate"
When the core starts
Then it refuses to start
  And the refusal names the dev-candidate mode and the production environment
```

#### SCN-116-023 A development candidate is always marked
```gherkin
Given a developer host with ozhiva.consumption_mode "dev-candidate", a pinned candidate root digest and a pinned dev tool digest
When any shell page is shown, including sign-in and error pages
Then a first-party "Development candidate, not a release" notice is visible and cannot be dismissed
  And the notice says nothing shown counts as v1 acceptance evidence
  And every rendered revision records the consumption mode and the candidate root digest
```

#### SCN-116-024 Test-tier evidence cannot close a release DoD item
```gherkin
Given a rendering scope whose DoD needs a verified release
  And evidence recorded under the dev-candidate mode
When completion of that scope is evaluated
Then the evidence is not accepted for that item
  And the scope stays incomplete until release-profile evidence exists
```

#### SCN-116-025 Cookies are Secure over HTTPS in any environment
```gherkin
Given the shell is served over HTTPS
  And runtime.environment is not "production"
When the owner signs in
Then the session cookie is Secure, HttpOnly, SameSite and uses the __Host- prefix
```

#### SCN-116-026 Per-IP limits key on the client, not the proxy
```gherkin
Given the core sits behind an edge proxy named in runtime.trusted_proxies
When one client exceeds the per-IP limit on sign-in
Then that client is refused
  And another client behind the same proxy is not refused
```

#### SCN-116-027 A pre-release is verified like a release
```gherkin
Given a pinned pre-release root digest with channel "pre-release"
When the host verifies it
Then it uses the release profile, trust policy and signer policy unchanged
  And the channel is shown and audited but does not change the verdict
```

#### SCN-116-028 Rendering unavailable keeps the queue working
```gherkin
Given the pinned release fails verification at start-up
When the owner opens an app in the shell
Then a first-party "Rendering unavailable" notice shows one reason line
  And no digest or error code is shown on the page
  And the owner can still open the queue, approve a pending proposal and see its receipt
```

---

## 9. UI Scenario Matrix

| Scenario | Actor | Entry point | Steps | Expected outcome | Screen(s) |
|---|---|---|---|---|---|
| Sign in | Owner | Shell address (first deployment: on the tailnet) | Enter credentials | App list | Sign-in, App list |
| Development candidate notice | Developer | Any page on a Tier 2 host | Open | Non-dismissable "Development candidate, not a release" notice | All |
| Review a proposal | Owner | Queue | Open item, read arguments, approve | Receipt | Queue, Confirmation |
| Deny | Owner | Queue | Open item, deny | Proposal denied | Queue, Confirmation |
| View app screen | Owner | App list | Open app | Rendered surface (blocked on release) | App surface |
| Prepare from screen | Owner | App surface | Tap control | Pending item (blocked on release before first-party controls exist) | App surface, Queue |
| Empty queue | Owner | Queue | Open | "Nothing waiting" | Queue |
| Expired item | Owner | Queue | Open expired | Approve unavailable | Confirmation |
| Phone width | Owner | Any | Open on narrow screen | No horizontal scroll; confirmation readable | All |
| Rendering unavailable | Owner | App surface | Open an app while the renderer cannot run | Named notice; queue still works | App surface |
| Start-up refusal | Operator | Core start-up | Start with an unmet precondition | Core exits; message names each unmet precondition and its SST key | None (log output) |
| Record an activation | Owner | Queue or wallet | Open item, read statement, approve | Receipt; offer shows "Activation recorded" (spec 117) | Confirmation |

UX direction is owned by `bubbles.ux`. The confirmation must show argument values in plain text, side-effect class and app version.

---

## UI Wireframes

Added 2026-12-16 by `bubbles.ux` for the owner decisions of 2026-12-16. Narrow pass: only the notices and refusals those decisions introduce. Wireframes are drawn at phone width (about 36 columns). Terminology follows the Ozhiva-aligned naming in the orchestrator brief section G ("development candidate", `ozhiva.consumption_mode` with values `release` or `dev-candidate`). Where this differs from the requirement wording above, the requirement is not changed here; the conflict is listed under "Routed from UX" below.

Design language: none selected. Local UI rules only.

### UI Primitives

These are shared by this spec, spec 117 (wallet row, confirmation) and spec 118 (captures due, sources view). They are first-party shell parts.

| Primitive | What it is | Used by | Rules |
|---|---|---|---|
| `StatusLabel` | A state shown as a word plus a shape glyph | Queue list, confirmation status, 117 offer row, 118 captures due and sources view | The word carries the meaning. The glyph is `aria-hidden`. Colour may be added but never carries meaning alone. Glyph set: `○` not done, `◐` recorded by you, `●` confirmed, `∅` not needed, `=` unchanged, `▲` changed, `✕` failed or refused, `!` needs you. |
| `ShellNotice` | A first-party bar at the top of the page, above the shell header | Development candidate notice, rendering unavailable notice | Rendered by the shell, never by a surface. Plain text. Has a heading so screen readers can jump to it. |
| `ExternalLink` | A link to an outside site the owner opens himself | 117 issuer activation link, 118 "Open <issuer>" | Opens in a new tab (`target="_blank"`, `rel="noopener noreferrer"`). The visible label names the domain and says "opens in a new tab". https only. Smackerel adds nothing to the URL. |
| `RefusalMessage` | Operator-facing start-up refusal text on standard error | Exposure-readiness gate, development candidate in production, missing consumption mode | Fixed shape (below). Lists every unmet precondition, not only the first. Names the SST key and allowed values. Never prints a secret value or a hostname. Non-zero exit. |
| `ReceiptPanel` | The outcome of a decision | Confirmation page (116, 117) | States what changed and what did not. Receives focus after a decision. |

### Screen: Development candidate notice (every shell page)

**Actor:** Developer on a developer or disposable test host | **Route:** every `/shell` page, including sign-in and error pages | **Status:** New (replaces the earlier "Unreleased test build" banner wording; see routes)

```text
┌──────────────────────────────────┐
│ DEVELOPMENT CANDIDATE,           │
│ NOT A RELEASE                    │
│ Candidate <root digest, 12 chars>│
│ Nothing shown here counts as v1  │
│ acceptance evidence.             │
├──────────────────────────────────┤
│ Smackerel     [Queue (2)] [Menu] │
├──────────────────────────────────┤
│                                  │
│  <page content>                  │
│                                  │
├──────────────────────────────────┤
│ Ozhiva: dev-candidate · <digest> │
└──────────────────────────────────┘
```

**Interactions:**
- No close, hide or snooze control. The notice cannot be dismissed (R-116-38).
- The footer line shows the consumption mode and digest. Under `release` the footer shows `Ozhiva: <version> · pre-release · <digest>` (or `public`), and the notice above the header is absent (R-116-34: channel shown for display and audit only).

**States:**
- `dev-candidate`: notice on every page, on every load, before any other content.
- `release`: no notice.

**Responsive:** the notice wraps; it never truncates the words "not a release". On wide screens it is one line.

**Accessibility:** rendered as `<aside aria-labelledby>` with a level-2 heading "Development candidate, not a release". It is not a live region, so it is not re-announced on every update. Contrast at least 4.5:1. Meaning is in the words, not a colour stripe.

### Screen: Rendering unavailable notice

**Actor:** Owner | **Route:** `/shell/apps/{app}` | **Status:** New (named in `design.md` D-116 host adapter failure handling and `scopes.md` SCOPE for the host adapter; no spec scenario yet, see routes)

```text
┌──────────────────────────────────┐
│ Smackerel     [Queue (1)] [Menu] │
├──────────────────────────────────┤
│ ! RENDERING UNAVAILABLE          │
│ App screens cannot be drawn      │
│ right now.                       │
│ Reason: release check failed     │
│ Your queue and approvals still   │
│ work.                            │
│ [Open queue]                     │
├──────────────────────────────────┤
│ Card rewards: record view        │
│ <first-party record view, if the │
│  app has one (R-116-35)>         │
└──────────────────────────────────┘
```

**Interactions:**
- `[Open queue]` goes to `/shell/queue`. Nothing on this page retries rendering; reloading the page re-checks.

**States (owner-facing reason, one line each):**
- Pin or verification failed: "Reason: release check failed".
- Engine could not start the renderer: "Reason: the renderer could not start".
- Module rejected as unsafe or altered: "Reason: the renderer was rejected".
- Operator detail (digests, error codes) goes to the log, not to this page.

**Responsive:** same layout at all widths; the record view below follows its own layout.

**Accessibility:** a `ShellNotice` with heading "Rendering unavailable", `role="status"`, placed before the record view in reading order. The `!` glyph is hidden from screen readers.

### Screen: Start-up refusal messages (operator, no browser)

**Actor:** Operator or deploy adapter | **Route:** none; core start-up, standard error | **Status:** New

Fixed shape of every `RefusalMessage`:

```text
smackerel: start-up refused
  reason: <one sentence>
  <n>. <precondition in plain words>
     SST key: <key>  (allowed: <values>)
     now: <current non-secret value | not set>
  fix: <one line; who sets it>
```

Exposure not declared (SCN-116-011, R-116-22):

```text
smackerel: start-up refused
  reason: the network exposure is not declared.
  1. network exposure is not set
     SST key: network.exposure
       (allowed: private_network | public)
     now: not set
  fix: the deploy adapter sets this value.
       The core never guesses it from the
       bind address.
```

Exposure `public` with unmet preconditions (SCN-116-011, R-116-31). Every unmet item is listed; met items are not.

```text
smackerel: start-up refused
  reason: network.exposure is "public" and
          3 preconditions are not met.
  1. shared-token browser sign-in is on
     SST key: <set in design, F-116-NET-01>
     now: on
  2. trusted proxies are empty; per-IP
     limits would key on the proxy
     SST key: runtime.trusted_proxies
     now: not set
  3. the share route accepts requests
     without sign-in
     SST key: <set in design, F-116-NET-01>
     now: unauthenticated
  fix: set these in the SST, or use
       network.exposure: private_network.
```

The other preconditions of R-116-31 use the same shape: per-user authentication off, mutation trust guard not mounted (reported as "code: not a config value" when it has no key), session cookies not Secure.

Development candidate in production (SCN-116-022, R-116-36):

```text
smackerel: start-up refused
  reason: a development candidate is not a
          release and never runs in
          production.
  1. consumption mode is dev-candidate
     SST key: ozhiva.consumption_mode
       (allowed: release | dev-candidate)
     now: dev-candidate
  2. environment is production
     SST key: runtime.environment
     now: production
  fix: set ozhiva.consumption_mode: release
       and pin a release (R-116-33 inputs).
```

Consumption mode not set: same shape, item "consumption mode is not set", `now: not set`, fix "set it explicitly; there is no default".

**Rules:** one precondition per numbered item; key names and allowed values always shown; secret values, tokens and hostnames never printed; exit code non-zero; one bounded-label metric per refusal reason (R-116 Observability); the same text goes to the structured log.

### Routed from UX (not changed here)

| Item | Conflict | Route |
|---|---|---|
| UX-116-R1 | R-116-36, R-116-37, R-116-38, SCN-116-022, SCN-116-023, §3.1 Tier 2 row, P-TESTTIER, §9 "Test build notice" row and §11 Configuration use `ozhiva.consumption_profile` (`release` or `test`), "test profile" and the banner "Unreleased test build". Brief section G (Ozhiva-aligned) uses `ozhiva.consumption_mode` (`release` or `dev-candidate`), "development candidate" and the notice "development candidate, not a release", plus "nothing rendered under it is v1 acceptance evidence". The wireframes above use section G. | `bubbles.analyst`; **resolved 2026-12-16**, see §14 |
| UX-116-R2 | SCN-116-001 names the example action "activate offer". Spec 117 names it `offer.record_activation` and says it does not act at the issuer. "Activate offer" suggests an issuer action. | `bubbles.analyst`; **resolved 2026-12-16**, see §14 |
| UX-116-R3 | The Success Signal says the owner "sees the offer marked activated". Under spec 117 §4.1 the v1 state is "Activation recorded", not activated or confirmed. | `bubbles.analyst`; **resolved 2026-12-16**, see §14 |
| UX-116-R4 | "Rendering unavailable" exists in `design.md` and `scopes.md` but has no business scenario or requirement in this spec. | `bubbles.analyst`; **resolved 2026-12-16**, see §14 |
| UX-116-R5 | R-116-31 preconditions "per-user auth on", "shared-token browser path off", "cookies Secure" and "share route authenticated" have no SST key names yet, so a refusal cannot name its key. | `bubbles.design` (F-116-NET-01) |

## User Flows

### User Flow: Start-up gates

```mermaid
stateDiagram-v2
    [*] --> ReadSST
    ReadSST --> Refused: network.exposure not set
    ReadSST --> ModeCheck: exposure set
    ModeCheck --> Refused: consumption mode not set
    ModeCheck --> Refused: dev-candidate and environment production
    ModeCheck --> ExposureCheck: mode allowed
    ExposureCheck --> Refused: public and a precondition unmet
    ExposureCheck --> Serving: private_network, or public with all preconditions
    Serving --> RenderingUnavailable: pin, engine or module fails
    RenderingUnavailable --> Serving: restart with a good release
    Refused --> [*]: exit non-zero, every unmet item listed
```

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
- **R-116-10** (Rewritten 2026-12-16, owner decision 6.) The shell SHALL be reachable from another machine only through the deploy adapter's edge, over whatever network the adapter exposes. The exposure SHALL be the SST value of R-116-22, never inferred from the bind address. No concrete hostnames in this repository.
- **R-116-11** Share-to-capture (`web/pwa/manifest.json` `share_target` and `POST /pwa/share`) SHALL keep working. Under `network.exposure: public` it SHALL require authentication (R-116-29). Under `private_network` its posture stays an owner item (F-116-SHARE-01) and must not regress.
- **R-116-12** The shell MAY be installable as a PWA.
- **R-116-13** An optional alert MAY notify that a proposal waits. It SHALL carry no approval power and SHALL be removable without effect on other capabilities.

**Network exposure (not blocked; owner decision 6, 2026-12-16)**
- **R-116-22** The SST SHALL hold `network.exposure` with values `private_network` or `public` and no default. The deploy adapter sets it. Start-up SHALL fail loud when it is absent. The exact key name is set in design.
- **R-116-23** Any non-loopback exposure SHALL have TLS at the edge with HSTS. The core SHALL NOT serve plain HTTP to peers other than loopback, the declared edge proxies (which forward `X-Forwarded-Proto: https`) and declared internal service networks. `public` SHALL need a publicly trusted certificate and DNS name, both owned by the deploy adapter. Tailscale HTTPS publishes machine names in public Certificate Transparency logs (https://tailscale.com/kb/1153/enabling-https, checked 2026-12-16); the adapter owns that choice.
- **R-116-24** Every non-public route SHALL use per-user authentication (BUG-070-001 must close). The shared-token browser session SHALL be refused when exposure is `public`. Whether it is also refused for `private_network` in production is a design decision (F-116-NET-01).
- **R-116-25** Every browser mutation SHALL pass the mutation trust guard (Origin and CSRF). Allowed origins SHALL come from the SST (`shell.allowed_origins` or the name design picks).
- **R-116-26** Session cookies SHALL be `Secure` whenever served over HTTPS, regardless of `runtime.environment`, SHALL use the `__Host-` prefix, and SHALL be HttpOnly with SameSite set. (`__Host-` requires Secure, no Domain and Path=/: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie, checked 2026-12-16.) This closes OD-116-6.
- **R-116-27** Rate limits SHALL be per-IP on every unauthenticated entry point (login, register and OAuth exist; add share and any exposed health detail) and per-principal on authenticated mutating APIs and the approval decision route. The global `Throttle(100)` concurrency cap is not enough on its own.
- **R-116-28** `runtime.trusted_proxies` SHALL name the edge proxy whenever the core sits behind one. Otherwise per-IP limits would key on the proxy address.
- **R-116-29** The product SHALL keep an inventory of every unauthenticated route with a decision per exposure: `/ping`, `/metrics` (scoped bearer under `public`), `/readyz`, `/api/health` (minimal versus detail), the OAuth start and callback routes, the Drive connector OAuth callback, the web login, logout and register endpoints, the `/login`, `/register` and `/assistant` pages, the static file routes, and `/pwa/share` (authenticated under `public`). design.md D-116-7g holds the per-route table. A route not in the inventory SHALL be authenticated.
- **R-116-30** The ML sidecar and infrastructure ports SHALL never be exposed beyond the private network. The product SHALL document this as a precondition for the deploy adapter.
- **R-116-31** When `network.exposure` is `public`, the core SHALL refuse to start unless per-user auth is on, the shared-token browser path is off, the mutation guard is mounted, every allowed shell origin is `https://` (so session cookies are Secure on every request, R-116-26), trusted proxies are set, the share route is authenticated and the Ozhiva consumption mode is `release`. The refusal SHALL name each unmet precondition.
- **R-116-32** Authentication events and approval decisions SHALL be logged with actor and source address.

**Rendering (blocked on a release)**
- **R-116-14** The host SHALL verify one pinned release with `release consume` under a trust policy and signer policy before rendering, and SHALL refuse otherwise.
- **R-116-15** The host adapter SHALL be written in Go. It SHALL NOT vendor, copy, path-reference or patch Ozhiva source.
- **R-116-16** Before building the adapter, a proof step SHALL show that the pinned core module runs in a Go engine and passes the host wire conformance vectors. A failed proof SHALL route to design with a fallback.
- **R-116-17** The browser SHALL load only released Ozhiva browser code (the host kit module) and first-party shell code. The shell SHALL serve those from the release, not from a copy.
- **R-116-18** The host SHALL read records at one snapshot, issue an immutable resource handle (digest, schema identity, snapshot identity, provenance, expiry) and record the app version and snapshot identity on every rendered revision (shared contract "Snapshot binding").
- **R-116-19** The core runs in the host server, and the browser runs the DOM/SVG profile. This differs from the owner's 2026-12-15 wording "wasm core and profile in the browser" and follows the demo. The owner may override (Direction.md owner items).
- **R-116-20** Interactions SHALL be prepared as `ActionProposal/v1` for host-registered actions through Ozhiva `actions.prepare`, and SHALL never confirm or execute. This depends on Ozhiva spec 028 scopes 6 and 7 (Ozhiva spec 030 FR-030-009), per design.md.
- **R-116-33** Release inputs SHALL come from the SST with no defaults, failing loud: release root digest pin, trust policy ref, signer policy ref, channel, and registry coordinate. The registry coordinate SHALL be supplied by the deploy adapter, never a hostname in this repository. OD-116-3 is partly answered (2026-12-17): Ozhiva tool bundles are `linux-amd64` and `linux-arm64`, statically linked with musl (Ozhiva specs/031 design, "Source-Free Tool Delivery and Platforms", FR-031-018); the consumer pins the tool bundle digest and the root digest. How Smackerel obtains the bundle without source stays as Ozhiva states it (Ozhiva FR-031-014, DG-030-004).
- **R-116-34** (Owner decision 5, 2026-12-16.) In v1 the consumed release SHALL be a pre-release on the owner's private registry: a real release signed with the owner's key under the release profile. Smackerel SHALL pin and verify a pre-release exactly like a public release. The SST channel value (`pre-release` or `public`) SHALL be used for display and audit only and SHALL NOT change verification. A pre-release is not a test-key candidate. v1 consumer path: the host SHALL copy the pinned root and its referrers with an OCI client over the tailnet into a local layout, then run `release consume --source layout:<dir>`; verification SHALL NOT depend on the network used. Caveat: Ozhiva's proof PS-031-18 (a layout written by a standard OCI client consumes) is not yet run, and this path depends on it.

**Rendering tiers (owner decision 4, 2026-12-16, design delegated)**
- **R-116-35** Tier 1 contract rendering SHALL show a first-party record view for an app at the shell app route, using render output validated against the local schema stub. It SHALL run no Ozhiva code.
- **R-116-36** The SST SHALL hold `ozhiva.consumption_mode` with values `release` or `dev-candidate` and no default. Start-up SHALL refuse `dev-candidate` when `runtime.environment` is `production` or `network.exposure` is `public`, and SHALL name the reason. The knb production adapter SHALL also refuse `dev-candidate`; this is a deploy-adapter obligation recorded here (Ozhiva 031 design, "Smackerel-side controls" item 5), not product code.
- **R-116-37** Under `dev-candidate`, the host SHALL consume an Ozhiva development candidate with `release consume --profile test:<label>` using a development tool build with `release-test-support`, pinned by candidate root digest and by the dev tool digest, which SHALL be checked before the tool runs. The mode SHALL end at its sunset: when the first pre-release is published or on the SST sunset date, whichever comes first; start-up SHALL refuse it after that date. The sunset date is the owner's (OD-116-7 in Smackerel, OD-031-7 in Ozhiva; proposed 2027-03-31). The layout SHALL be materialized into a content-addressed cache outside the repository and SHALL NOT be vendored.
- **R-116-38** Under `dev-candidate`, every shell page, including sign-in and error pages, SHALL show a first-party, non-dismissable "Development candidate, not a release" notice that says nothing shown counts as v1 acceptance evidence, and every rendered revision SHALL record the consumption mode and the candidate root digest.
- **R-116-39** Evidence produced under `dev-candidate` SHALL NOT close any DoD item that needs a release (SCN-116-013, SCN-116-014, and completion of the rendering scopes).

- **R-116-40** When rendering cannot run (the release check fails, the renderer cannot start, or the module is rejected), the shell app route SHALL show a first-party "Rendering unavailable" notice with one owner-facing reason line, SHALL still show the first-party record view when the app has one (R-116-35), and the queue, confirmation and execution SHALL keep working. Digests and error codes SHALL go to the log, never to the page.

**Retirement**
- **R-116-21** An old PWA page SHALL be retired only when a shell replacement passes an acceptance comparison. A page with no replacement SHALL stay. A parity inventory is required before any retirement scope (F-116-RETIRE-01).

---

## 11. Non-Functional Requirements

- **Security:** CSRF/Origin guard on all browser mutations; session cookies HttpOnly, `__Host-` prefixed and Secure whenever served over HTTPS (R-116-26); TLS at the edge for any non-loopback exposure (R-116-23); per-IP and per-principal rate limits (R-116-27); start-up exposure-readiness gate (R-116-31); the shell sets a content security policy that allows only first-party and released-Ozhiva script sources; no secrets in alerts.
- **Accessibility:** the confirmation page works with keyboard and screen reader and does not rely on color alone. Surface accessibility is the Ozhiva profile's responsibility.
- **Mobile:** layouts work at phone width without horizontal scroll.
- **Performance:** queue page and confirmation render time and surface refresh latency are measured in design; no number is claimed.
- **Availability:** the queue works when the model gateway and Telegram are down.
- **Configuration:** bind address, `network.exposure`, allowed origins, trusted proxies, rate limits, expiry durations, alert settings, `ozhiva.consumption_mode` and release inputs come from `config/smackerel.yaml` and bundles; fail loud on absence.
- **Observability:** proposals, decisions, refusals and executions emit bounded-label metrics. Rate-limit refusals and exposure-gate refusals are metrics with bounded labels.
- **Audit:** authentication events and decisions are logged with actor and source address (R-116-32).

---

## 12. Non-Goals

1. MCP Apps projection (secondary, after the first version). **Settled later shape (owner decision 1, 2026-12-16):** the MCP App runs Ozhiva's released renderer inside the chat host, fed by the same app render function and snapshot binding, so it stays script-free. Its buttons only prepare or queue an ActionProposal. Confirmation happens only in the Smackerel shell. No spec is created now.
2. Choosing or operating the public edge (certificate, DNS name, proxy): that is the deploy adapter's (knb). The product's preconditions for public exposure are in scope (R-116-22 to R-116-32).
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
| Ozhiva 031 development candidate kit, including a development tool bundle a consumer can obtain without source (development candidate mode only, FR-031-016) | Ozhiva. Shared dependency row X7 (updated 2026-12-17) | X7 |
| The edge: TLS, certificate, DNS, trusted-proxy list, `network.exposure` value | knb deploy adapter | none (deploy boundary) |

---

## 14. Open Findings (routed, not resolved here)

| Id | Finding | Route |
|---|---|---|
| F-116-AUTH-01 | BUG-070-001 is `blocked`; `NewRequestAuthenticator` and `MutationTrustGuard` have no non-test caller. Shell mutations need them. | `bubbles.plan`, bug owner |
| F-116-RETIRE-01 | The old PWA has about 60 files of pages (assistant, wiki, photos, drive, connectors, model connections) with no replacement app. "Old PWA pages retire" cannot mean all of them at parity. Needs a page-by-page inventory and an owner decision per page. | owner, `bubbles.plan` |
| F-116-CONFIRM-01 | Reuse of `internal/assistant/confirm` vs a new persisted queue. | `bubbles.design` |
| F-116-DIGEST-01 | Digest compatibility with Ozhiva `arguments_digest` can only be proven against a release or vectors. | `bubbles.design` |
| F-116-WAZERO-01 | Running the Ozhiva core in Go is plausible but unproven; wazero is not yet in `go.mod`. | `bubbles.design` |
| F-116-SHARE-01 | `/pwa/share` is served without authentication by design (spec 033). **Partly resolved 2026-12-16 (owner decision 6):** under `network.exposure: public` it must be authenticated (R-116-11, R-116-29, R-116-31). Under `private_network` whether it stays unauthenticated is still an owner item; it must not regress. | owner (`private_network` only) |
| F-116-ALERT-01 | Reuse of spec 054/055 notification delivery vs a new alert path. **Resolved 2026-12-16 by design:** 054/055 are inbound only; the optional alert uses Telegram's existing sender (design.md "Optional Alert"). §4 row amended. | closed |
| F-116-FLAG-01 | No flag declared; bundle edits belong to `bubbles.train`. | `bubbles.train` |
| F-116-RELEASE-01 | **Resolved 2026-12-16 (owner decision 5).** The private-registry release Smackerel consumes is a pre-release channel; the public release stays Ozhiva's eventual public release. Specified in R-116-34. Ozhiva-side wording is Ozhiva's. | closed |
| F-116-NET-01 | Exact SST key names (`network.exposure`, allowed origins), whether the shared-token browser path is also refused for `private_network` in production, and the health detail exposed per exposure. | `bubbles.design` |
| F-116-EDGE-01 | The deploy adapter currently makes the ML sidecar reachable on the tailnet with basic auth. That stays inside the private network today. R-116-30 requires it to stay there if the shell is ever exposed publicly. This is deploy-adapter scope, not product code. | knb (deploy adapter owner) |
| F-116-TIER-01 | Development candidate mode needs the Ozhiva 031 development candidate kit (FR-031-016). **Partly resolved 2026-12-17:** X7 is in the shared dependency table; the identical edit in Ozhiva's `docs/Direction.md` is pending, and the sunset date is still the owner's (OD-116-7, OD-031-7). | coordinator, Ozhiva, owner |
| F-116-DESIGN-NET-01 | design.md D-116-7 (tailnet-only default), OD-116-2, OD-116-6 and SCOPE-06 still carry the old tailnet-only framing and must be updated to R-116-22 to R-116-39. | `bubbles.design`, `bubbles.plan` |

**Resolved routes 2026-12-16** (design.md "Conflicts Found In spec.md"; amended by `bubbles.analyst`):

- Item 7 (UX-116-R1): resolved. `ozhiva.consumption_mode` (`release` or `dev-candidate`) and the notice "Development candidate, not a release" now appear in §3, §3.1, P-TESTTIER, §6, SCN-116-022 to SCN-116-024, §9, R-116-36 to R-116-39 and §11. R-116-37 names the pinned dev tool digest and the sunset (OD-116-7).
- Item 8 (UX-116-R2): resolved. SCN-116-001 uses `offer.record_activation`.
- Item 9 (UX-116-R3): resolved. The Success Signal says "Activation recorded".
- Item 10 (UX-116-R4): resolved. New R-116-40 and SCN-116-028.
- Item 11: resolved. R-116-23 uses the design's wording.
- Item 12: resolved. R-116-29 lists every route in D-116-7g.
- Item 13: resolved. R-116-31 and SCN-116-011 check `shell.allowed_origins` instead of "cookies Secure".
- Item 1: resolved as a wording defect. The Success Signal and SCN-116-009 now require a per-user session.
- Item 2: resolved. §4 row and F-116-ALERT-01 match the design.
- Item 3: resolved. §3 row and R-116-20 name the Ozhiva spec 028 dependency, citing design.md.
- Items 4, 5 and 6: not spec wording defects; left open. Item 4 waits on OD-116-4 (owner). Item 5 is a timing fact of SCN-116-017 that `bubbles.plan` must carry into its DoD. Item 6 belongs to the parity inventory (F-116-RETIRE-01) and spec 117.

---

## Product Principle Alignment

- Constitution Principle 5 (explicit on action) is the queue.
- Principle 11 (local-first): self-contained; works on any network without depending on a third-party service; network position is never trust (P-EXPOSURE-READY).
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
| Start-up exposure-readiness gate | internal | core start-up check over the whole router | planned | This spec |
| Unauthenticated health and readiness | httpRoute | `/api/health`, `/readyz` | delivered | Existing; this spec decides their detail per exposure (R-116-29) |
| Tier 1 record view | uiRoute | shell app route (first-party view) | planned | This spec |

Only the share route and the health and readiness routes are `delivered`. They are preserved here, not built here.
