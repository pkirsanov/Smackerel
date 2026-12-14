# Smackerel corpus pivot — options analysis

Date: 2026-12-14 · Session: DSH (lead) · Repo: /Users/pkirsanov/Projects/smackerel (HEAD 3d182a59, 2026-11-22)
Companion to: dsh/reports/2026-12-14-smackerel-vs-muse-review.md (recommendation #1)
Provenance: copied verbatim from the agent-knowledge vault (dsh/reports/2026-12-14-smackerel-corpus-pivot-options.md) on 2026-12-14; verified identical to the session analysis.
Verified today against the working tree; all state claims cite files read in this session.

> **Correction (2026-12-14, same day, post-commit 5241e6c5):** three state claims below were
> wrong; corrected inline after re-verification against the working tree and git history.
> (1) Spec 108 is NOT "zero production consumers": Scopes 01-04 shipped 2026-08-11..13
> (c7667d99, a0721209, 7f6f51bd, c73591da). The OBSERVE gate (internal/api/corpus_grant_gate.go)
> is mounted on all sixteen corpus route groups (internal/api/router.go:131-200), the ENFORCE
> RequireScope mount is stage-conditional (router.go:132-135), and the stage resolves fail-loud
> (cmd/core/wiring_corpus_grant.go). specs/108-corpus-grant-enforcement/state.json records
> "Engineering is complete and green" (unit 145 pkgs / 0 fail, integration 1992 / 0 fail, e2e
> 3 phases / 0 fail); status is blocked-on-operator for three DoD items only: start the
> >=14-day production OBSERVE window, rotate principals with unknowable grants, run the
> go/no-go query. (2) D25 is FIXED: the retrieval tool gates on GateGlobalCorpusRead(sess)
> from the authenticated session (internal/agent/tools/retrieval/tool.go:192); no
> model-supplied user_id remains. (3) The "Activity since 2026-08-10" paragraph omitted the
> August auth/108 commits. Consequence for the packages below: Package A steps 1-2 are
> already done; step 3 (109) is the live work. The options analysis is unaffected: 109
> remains the pivot and remains zero-code.

## 0. Framing: the pivot is already half-ratified

Recommendation #1 ("kill the product, keep the corpus — reposition Smackerel as a context
server for the agent ecosystem") is not a new direction to invent. It is spec 109
(mcp-knowledge-server), the most thoroughly designed unimplemented spec in the repo:

- 109 problem statement (spec.md §1): "The operator's actual working day happens somewhere
  else — inside VS Code, inside a coding agent, inside a general-purpose chat client...
  none of them can see a single artifact Smackerel has captured." The fix named there is an
  MCP server. That IS the pivot.
- 109 §18: seven product decisions RATIFIED by operator delegation 2026-07-29 under the
  standing instruction "pick the best option for long term, no shortcuts" — including
  D1 (local-inference default; remote-inference only via per-client audited grant, with a
  binding honesty constraint on claim wording).
- 109 status: `specs_hardened`, release train `next`, flag `mcpKnowledgeServer`, ZERO code
  (no internal/mcp exists; verified).

So the decision the user made ("I like #1") mostly reduces to: accept 109 as the product
line, 105/106 as a parked console, and choose scope + sequencing + safety prerequisites
from the options below.

## 1. State of play (verified 2026-12-14)

| Spec | Status | What exists | What is missing |
|---|---|---|---|
| 104 universal ask-self-knowledge | done | internal/assistant/selfknowledge (ingestor, corpus, derive); `smackerel_self` namespace | nothing |
| 108 corpus grant enforcement | blocked-on-operator (engineering complete) — corrected 2026-12-14 | Scopes 01-04 shipped 2026-08-11..13: OBSERVE gate (internal/api/corpus_grant_gate.go) mounted on all 16 corpus groups (router.go:131-200), ENFORCE RequireScope stage-conditional, fail-loud stage resolution (cmd/core/wiring_corpus_grant.go); green per state.json | nothing in code; three operator DoD items: start >=14-day production OBSERVE window, rotate unknowable-grant principals, go/no-go query |
| 109 MCP knowledge server | specs_hardened | 693-line design: internal/mcp at /mcp, audience-bound credential, closed projection struct that cannot carry content_raw, pull-only, gate order audience -> toolset∩scope∩data-scope -> readiness -> egress, dedicated audit table, write plane via confirm.Machine | all code; also F-109-004: tokens carry no audience; F-109-006: SearchResult has no source_id; internal/retrieval/routing exists with zero live consumers |
| 110 retrieval quality | not_started (train=mvp) | spec with 12 verified current-state facts; 10 open design decisions (D-110-1..10) | everything; evidence-first: first step is executing a query plan against a realistic corpus |
| 111 corpus portability | in_progress | design pass 2026-08-20 answered D1–D8 | implementation; operator-input decisions recorded in design |
| 112 capability registry | not_started | half-built registry: config/smackerel.yaml product_experience -> catalog.gen.json, 20 surfaces, all carry capability_id | "nothing is on the other end of that reference" (design brief); no consumer |

Security findings (Product_Direction_2026-07-31.md §12; re-verified):
- D25 FIXED (corrected 2026-12-14): retrieval tool gates on GateGlobalCorpusRead(sess)
  from the authenticated session (internal/agent/tools/retrieval/tool.go:192); no
  model-supplied user_id remains in the package.
- D27 open (severity corrected 2026-08-10).
- D28 partially addressed (corrected 2026-12-14): the shared-token/bootstrap bypass in
  scope_middleware.go (~lines 70-80) is still present, but no longer unmonitored: the 108
  OBSERVE gate records bypassed sessions in their own series (SEC-108-03, 7f6f51bd), the
  108 design treats it as documented behavior behind the default-false
  production_shared_token_fallback_enabled flag, and bootstrap is one-shot enrollment.
  Removing it entirely is now an operator policy call, deferred to the 108 OBSERVE window.

Activity since 2026-08-10 (git log; corrected 2026-12-14 — the original omitted the
August auth work): spec-108 corpus grant Scopes 01-04 (c7667d99 2026-08-11; a0721209,
7f6f51bd, c73591da 2026-08-13), auth hardening (34274e95 2026-08-12 per-user verification
on capability; 525d7bad 2026-08-26 session on every web admit path), synthesis work
(80326059, dc452ee4, fda66f06, 2667acf3), model min-set standardization (44244dfd,
50956bbf), Go/CVE bumps (b7a6e253). Still no MCP (no internal/mcp) and no retrieval-routing
consumers.

Deploy posture (config/smackerel.yaml): tailnet-first — host bind 127.0.0.1, Caddy on
tailnet bind, ops via `tailscale ssh`. An MCP endpoint on /mcp behind the same front is
operationally natural; agents on the tailnet (macbook-pro, macbook-max) are the natural
first clients.

## 2. Decision axes

### Axis 1 — Serving shape (how agents reach the corpus)

- **S1. Build spec 109 as designed** (internal/mcp on the core listener, /mcp mount,
  audience-bound credential, closed projection type, pull-only, own authorizer, own audit
  table).
  Pro: design hardened + operator-ratified; threat model already names the two real risks
  (prompt-injection via attacker-controlled prose in the corpus; corpus exfiltration to
  hosted models); projection safety is a compile-time property, not a review property.
  Con: biggest build in the pivot (new package + audience wiring in internal/auth + audit
  table + gate order).
- **S2. Thin HTTP bridge**: expose existing corpus APIs (search/recent/artifact/
  context-for) with scoped bearer tokens; agents call them via an HTTP tool.
  Pro: days, not weeks. Con: no audience binding (tokens have none — F-109-004), no
  projection safety (raw excerpts reach agent context — the exact prompt-injection vector
  109 §1 describes), no audit trail, and calling internal/api/search.go handlers
  re-enters bearerAuthMiddleware (F-109-006). A stopgap that builds trust-debt.
- **S3. No server**: agents stay vault-only (Obsidian). Pro: zero cost. Con: abandons the
  entire passive-capture + semantic-search value — the one thing Muse demonstrably cannot
  do (see comparison report §5).

### Axis 2 — Safety prerequisites (what must be fixed before exposing)

- **P1. Fix all debt first** (D25 + D27 + D28 + 108 OBSERVE→ENFORCE), then expose.
  Pro: cleanest. Con: delays the shippable sliver; 108 ENFORCE may break first-party
  clients that relied on unscoped reads (that is why 108 is two-stage OBSERVE first).
- **P2. Fix only what 109 needs, expose MCP read-only, leave human surfaces as-is.**
  109's design is explicitly decoupled from 108 (different authorizer, different mount,
  no shared mutable state — design §7 pattern list). MCP gets its own audience-bound
  credential; the unscoped corpus routes remain an internal-only exposure on a
  single-user tailnet. Pro: fastest honest path. Con: D25 (model-supplied identity) still
  matters even for MCP if the write plane ever lands, and the bypass (D28) should be
  closed regardless because it is small.
- **P3. 108 first because it is the cheapest real fix**: mount the EXISTING
  auth.RequireScope chi middleware on the corpus route group, OBSERVE stage (telemetry,
  allow) then ENFORCE (403). Design already written. Plus close the D28 bypass or give
  shared-token/bootstrap sources an explicit scope set.
  Note: 108 does not unblock 109 (decoupled), it protects the human-facing surfaces.

### Axis 3 — What agents get (corpus surface)

- **W1. Pull-only search + artifact read** (109 D4). Processed content only; projection
  structurally excludes content_raw. Smallest, safest, matches "context server".
- **W2. + graph traversal** (topics, neighbors, provenance chains). Medium; the graph is
  where Smackerel beats vault-grep most.
- **W3. + write plane** (agents capture findings back into the corpus via confirm.Machine
  Propose→Confirm→Sweep lifecycle, which 109 designs as a domain service consumption).
  More work, more risk (injection via agent-authored content), needs its own review.
  Recommendation: W1 now; W2 next; W3 only when a concrete agent workflow demands it.

### Axis 4 — Retrieval quality (110)

- **Q1. Design + build 110 first**, then expose. Pro: agents get good search on day one.
  Con: delays the sliver; 110 has zero design decisions made and is evidence-first.
- **Q2. Expose current item-level search, iterate later.** Pro: fastest. Con: agent trust
  is earned once; bad search kills adoption permanently.
- **Q3 (recommended middle).** Run only 110's evidence step first — execute the query plan
  against the real corpus (D-110-1, finding F-110-PLAN-01) — a bounded measurement task.
  Defer chunking/fusion/migration decisions until the MCP client reports actual quality
  pain. This keeps 110 honest without gating the pivot on it.

### Axis 5 — Ingestion scope (connectors)

- **C1. Keep all 19 running** (code exists; cost is operational, not developmental).
- **C2. Prune duplicates**: Gmail/Calendar/Drive/Tasks are natively connected to the
  agents already; Smackerel's copies only earn their keep if corpus-scale search over
  mail is wanted.
- **C3. Convert some connectors into agent-side tools.**
- Recommendation: C1 now — passive ingestion (browsing, location, purchases/receipts,
  YouTube, bookmarks, RSS) is precisely what agents cannot do themselves, and data keeps
  accumulating while the serving layer is built. Revisit C2 after agents have used the
  corpus for ~60 days and the duplicate-connector cost is felt.

### Axis 6 — Product surfaces

- **F1 (recommended). Park 105/106** (explorer UI, PWA coherence) at current state; keep
  the Telegram digest surface running (cheap, works, is a delivery channel agents lack);
  stop PWA build pressure entirely.
- F2. Retire surfaces entirely. Con: digests/proactive surfacing is real value (and the
  one pillar-B thing Muse does too — but via a channel Smackerel already has).
- F3. Keep building surfaces. Con: this is the path that stalled at Stage 0 twice.

## 3. Packages (sequenced options)

### Package A — "Context-server sliver" (recommended)

1. ~~Close D28 bypass + mount 108 OBSERVE on corpus routes~~ DONE (corrected 2026-12-14):
   108 OBSERVE is mounted on all 16 corpus groups and green; the remaining D28 question
   (remove the shared/bootstrap bypass?) is an operator policy call deferred to the OBSERVE
   window.
2. ~~Fix D25 (search tool identity from session, not model output)~~ DONE (corrected
   2026-12-14): retrieval gates on the session's corpus grant (tool.go:192).
3. Implement 109 read-only: internal/mcp at /mcp; audience-bound credential (wire the
   Audience type to issuance, F-109-004); closed projection (no content_raw); pull-only;
   own authorizer + audit table; honor the seven ratified decisions incl. D1 locality
   defaults.
4. First client: connect one agent over tailnet (Hermes on macbook-max, or DSH sessions).
   Real usage becomes the acceptance signal and the quality feedback loop.
5. 110 evidence run (query-plan measurement, D-110-1) in parallel; fund the rest of 110
   only if the client reports quality pain or the measurement shows a scan-instead-of-index.

Parked: 105/106 surfaces, 112 registry, W3 write plane, C2 pruning.
Exit criteria for "pivot succeeded": the chosen agent uses corpus search weekly and it
displaces at least one manual context re-explanation per week.

### Package B — "Full pillar C" (only after A is consumed daily)

A + W2 graph traversal + 112 capability registry (so tools/list advertises real
capabilities instead of the 19 fabricated ones 109 F-109-005 warns about) + W3 write
plane with its own review.

### Package C — "Frozen corpus" (the honest fallback)

Stop feature development; keep ingestion + storage running read-only; agents stay
vault-only. Revisit trigger: corpus-scale search or passive capture becomes felt pain
(e.g., an agent task repeatedly fails for lack of historical context). This is the right
answer if Package A's step 3 estimate turns out to exceed ~a month of real effort.

## 4. Effort and risk notes

- 109 is the big build: 693-line design, new package, audience wiring in internal/auth
  (currently unwired — F-109-004), new audit table, gate-order middleware chain. Under the
  bubbles workflow (design ceiling specs_hardened -> planning -> build) this is weeks, not
  days. It is nevertheless the cheapest path to a SAFE exposure, because the design already
  paid for the security thinking.
- ~~108 + D25 + D28 are small and well-located; together they are days.~~ Corrected
  2026-12-14: they are done (108 Scopes 01-04 shipped 2026-08-11..13; D25 fixed). The live
  Package A work is step 3 (109) onward.
- Stall risk: the project has stalled at Stage 0 repeatedly (Aug 2026 delivery position;
  no pillar movement since). Mitigation: Package A defines a shippable sliver with a real
  consumer at step 4 — the first time the repo would have a user that is not its own test
  suite. Time-box step 3; if the estimate balloons, drop to Package C consciously.
- Prompt injection: the corpus contains attacker-controlled prose by design (109 §1).
  The no-raw projection mitigates exfiltration, but agents consuming served summaries must
  still treat them as untrusted data — an agent-side rule, not a server property.
- Operational weight: Postgres + Neo4j + Qdrant + Redis + NATS + ml sidecar for one user.
  A later option is trimming the serving stack to what /mcp actually queries; out of scope
  for Package A, note it as a Package C/B decision.

## 5. Recommendation

Package A, in the order listed, with 110's evidence run alongside. It honors the
operator-ratified 109 decisions (2026-07-29), pays security debt exactly where the exposure
boundary needs it (instead of everywhere), and produces a consumer-visible deliverable —
an agent querying the personal corpus over MCP — within one package instead of three years
of stage-gated product building.