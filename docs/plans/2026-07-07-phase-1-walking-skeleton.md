# Quarters Phase 1 — Walking Skeleton: Task Plan

> **For Claude:** Each numbered task below is sized for one focused Claude Code session. Run one
> task per session, in a fresh context. Kick off a session with:
> *"Read docs/plans/2026-07-07-phase-1-walking-skeleton.md (task TN), the architecture.md sections
> it references, and difficulties.md. Then execute task TN."*
> Within a session use the superpowers discipline: executing-plans, test-driven-development,
> verification-before-completion. This plan deliberately specifies **what and why**, not file-level
> code — the executing session owns the detailed design, with `architecture.md` as the authority.

**Goal:** architecture.md §17 Phase 1 — the full nerve path end to end (register → MFA login →
one hardcoded page → streaming assistant chat that reads/writes real data in the user's AppDO) —
running **locally and in prod**, with CI and the right tests in between.

**Architecture:** see `architecture.md` (authoritative). Phase 1 slice: control-plane Worker
(Better Auth + MFA on D1), user-runtime Worker (AppDO: core entities + QuerySpec + history;
AgentDO: streaming Sonnet chat with `data.query`/`data.mutate` tools), TanStack Start shell with
one hardcoded page.

**Tech stack:** pnpm + TypeScript monorepo · Cloudflare Workers + Durable Objects (SQLite) + D1 +
KV · wrangler for local dev **and** deploys · Better Auth (≥1.5, native D1) · TanStack
Start/Query · Anthropic Messages API (AI Gateway in prod) · Vitest + @cloudflare/vitest-pool-workers
+ fast-check + Playwright · GitHub Actions.

---

## Cross-cutting duties for every session

1. **Track difficulties.** If you discover a problem, failed assumption, or sharp edge not already
   recorded, append it to `difficulties.md` (same format as existing entries).
2. **Track human tasks.** If you need something only the founder can do (account, secret, DNS,
   dashboard click), append it to `human-tasks.md` and continue with a stub/mock where possible.
3. **Definition of done includes:** all test lanes green in CI, work committed, README/docs updated
   if commands or workflows changed, and the task's "Done when" independently verified.
4. **Don't start the next task in the same session.** Finish, summarize, stop.
5. Tests-first bias per our strategy below: integration tests by default, unit/property tests for
   the engine core and security-critical pure logic.

---

## Deployment & environment strategy [PROPOSED — founder veto point]

**Decision: wrangler-first. No Terraform for now.**

- Each app owns a `wrangler.jsonc` that is the **single source of truth**, read by *both* local dev
  (`wrangler dev` / Cloudflare Vite plugin) and deploys (`wrangler deploy --env production`). Same
  bindings, same code path → the smallest possible local/prod delta, which is the stated goal.
- **Why not Terraform:** the Cloudflare provider's Durable Object migration support has serious
  open bugs (migrations are write-only and not tracked in state; DO class upgrades break), and
  Cloudflare's own IaC docs recommend keeping Worker deploys in wrangler. Later phases (Workflows,
  Sandbox) are exactly where provider coverage is weakest. Terraform would also be a second config
  source that `wrangler dev` can't read — *increasing* env drift.
- Account-level one-timers (D1 database, KV namespace, AI Gateway, domain/zone) are few. They live
  in `infra/bootstrap` — an idempotent script using the wrangler CLI where possible — plus
  documented dashboard steps in `human-tasks.md`.
- **Environments:** two for now. *Local* = everything in one dev process, fully offline except
  real-LLM calls. *Prod* = `--env production` blocks (names, routes, bindings). Adding *staging*
  later = add `env.staging` blocks + rerun bootstrap with a `-staging` suffix. Additive, no
  redesign.
- **Revisit trigger:** when staging arrives or account-level resources grow past ~a dozen, adopt
  IaC for the account layer only (Terraform or Alchemy — Alchemy is TS-native with good DO support
  but still beta), keeping wrangler.jsonc for Worker config.

**Topology decision: single public origin.** All browser traffic enters the shell Worker; it
forwards `/api/auth/*` → api Worker and `/ws/*` + `/api/app/*` → user-runtime Worker via service
bindings. Local dev and prod are then identical (no zone-route divergence), and DOs are reachable
only through this authenticated path. *Known risk:* WebSocket upgrades through service bindings
have local-dev rough edges — T4 spikes this, and the recorded fallback is routing `/ws/*` to
user-runtime directly (zone route in prod, vite proxy locally). See difficulties D5.

---

## Testing strategy

- **Integration-first** (founder's directive): the default test runs inside workerd via
  `@cloudflare/vitest-pool-workers` against real DO SQLite / D1 / KV bindings with per-test
  isolated storage. UI golden path via Playwright. Depth lives in the workers-pool suites; the E2E
  lane stays small (golden path + a few negative/security paths).
- **Unit/property tests are reserved for the rock-solid core:** `packages/engine` (QuerySpec
  compiler, history invariants, optimistic concurrency), IDs, token sign/verify. fast-check for
  properties; committed goldens for spec→SQL.
- **No real LLM calls in CI.** A purpose-built fake Anthropic SSE harness (including tool_use
  rounds) powers AgentDO integration tests, and a `FAKE_LLM` mode powers E2E. Real-model checks are
  an opt-in local/nightly smoke script.
- **Known constraint:** WebSockets + DOs don't work under the pool's per-test isolated storage;
  ws-level tests live in a dedicated non-isolated vitest project (see difficulties D7).

---

## Task DAG

```
Foundations   T1 → T2 → T3 → T4 → T5
Engine lane   T6 → T7 → T8            (pure TS; can start after T1, tests need T5)
Auth lane     T9 → T10                (needs T3–T5; parallel with engine lane)
Actors        T11(←T7,T8) → T12(←T10,T11) → T13 → T14
Face          T15(←T10,T12,T14) → T16 → T17
```

Two lanes (engine, auth) can run as parallel Claude sessions in separate worktrees if desired.
First prod deploy: T3 (hello-world). Full nerve path local: T15. Phase 1 done: T17.

---

## T1 — Monorepo scaffold & toolchain baseline

**Read:** architecture.md §15.

**Goal:** a fresh clone installs, builds, lints, type-checks, and runs a trivial test in every
workspace with single top-level commands.

**Scope:**
- Initial commit(s): `design.md`, `architecture.md`, this plan, `difficulties.md`,
  `human-tasks.md`, `.gitignore`, README with a quickstart section.
- pnpm workspaces; toolchain pinning (`packageManager` field + corepack, `.node-version`, engines).
- Create only the Phase-1 workspaces: `apps/shell`, `apps/api`, `apps/user-runtime`,
  `packages/shared`, `packages/manifest`, `packages/engine`, `packages/agents`, `infra/`.
  Later-phase packages (view-sdk, views-library, integrations, builder) arrive with their phases.
- Strict shared tsconfig; build/typecheck orchestration (Turborepo [PROPOSED]; plain `pnpm -r`
  scripts are an acceptable simpler call — executing session decides and records it).
- Biome for lint + format [PROPOSED]. Root scripts: `build`, `typecheck`, `lint`, `test`, `dev`
  (dev is a placeholder until T4).
- Vitest wired at the root with per-package projects (plain node pool for now; workers pool lands
  in T5). Each workspace gets one trivial passing test to prove the harness.

**Out of scope:** anything Cloudflare (T3), CI (T2).

**Done when:** fresh clone → `pnpm install && pnpm typecheck && pnpm lint && pnpm test &&
pnpm build` all pass; README documents them.

---

## T2 — CI pipeline (GitHub Actions)

**Goal:** every PR and push to main runs the full check lane; main is protected.

**Scope:**
- Workflow: pnpm-cached install → typecheck → lint → unit tests → build. Concurrency-cancel on
  stale pushes. Toolchain versions read from the repo pins (never hardcoded in the workflow).
- Placeholder job slots for the integration and E2E lanes (filled by T5/T16) so later tasks only
  flip a switch.
- Append to `human-tasks.md`: create the GitHub repo, push, enable branch protection with these
  required checks, and (later, for T3) add `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`
  secrets.

**Done when:** a PR with a deliberately failing test is blocked; a green PR completes in a few
minutes.

---

## T3 — Cloudflare wiring & the prod deploy pipeline

**Read:** architecture.md §2, §15; strategy section above.

**Goal:** hello-world versions of shell/api/user-runtime are live in prod, deployed by CI, with the
single-origin topology, bootstrap script, and secrets conventions in place.

**Scope:**
- `wrangler.jsonc` per app: service bindings (shell→api, shell→user-runtime), placeholder AppDO +
  AgentDO classes exported with SQLite DO migrations (`new_sqlite_classes`), D1 + KV bindings on
  api, `nodejs_compat` where needed, `env.production` blocks (names, routes). Top-level config =
  local dev.
- `infra/bootstrap`: idempotent script (wrangler CLI) that creates the prod D1 database and KV
  namespace(s) and prints/records their IDs; documented for rerun with a `-staging` suffix later.
- Secrets & vars conventions: `.dev.vars.example` per app; a documented inventory (names, not
  values): secrets `ANTHROPIC_API_KEY`, `BETTER_AUTH_SECRET`, `RESEND_API_KEY`, `DO_TOKEN_SECRET`;
  vars `APP_BASE_URL`, `AI_GATEWAY_BASE_URL`, `FAKE_LLM`. Founder sets prod values via
  `wrangler secret put` (human-tasks).
- `/healthz` on each worker returning version/commit; deploy workflow on green main: D1 migrations
  apply → deploy user-runtime → api → shell (each app deployed explicitly — `wrangler deploy` only
  deploys one worker) → curl smoke of all three healthz **through the public origin**.
- Deploy policy [PROPOSED]: auto-deploy on green main (no staging yet); rollback = redeploy
  previous commit / `wrangler rollback` (runbook stub now, full runbook in T17).
- Deploy job skips gracefully when Cloudflare secrets are absent, so CI stays green before the
  founder finishes account setup. Deploy to `*.workers.dev` first; custom-domain routes flip on
  when the zone is ready (human task).

**Done when:** merge to main → CI deploys → public `/healthz` (and proxied api/user-runtime
healthz) return the deployed commit SHA.

---

## T4 — Local dev environment ("one command up")

**Goal:** `pnpm dev` boots the whole system locally in one process — shell + api + user-runtime
with working service bindings, DO SQLite, D1, KV — and state survives restarts.

**Scope:**
- **Spike first, decide, record:** Cloudflare Vite plugin with api + user-runtime as
  `auxiliaryWorkers` [PROPOSED] vs multi-config `wrangler dev -c … -c …`. Verify explicitly:
  (a) service-binding fetch across workers locally, (b) **WebSocket upgrade forwarded through the
  shell's service binding** (known rough edges — see difficulties D5; if flaky, adopt the recorded
  fallback: dev proxy + prod zone route for `/ws/*`), (c) local persistence across restarts
  (persist path pinned and gitignored), (d) D1 + KV state shared correctly. Write the outcome into
  difficulties.md D5.
- Finalize `.dev.vars.example`; local runs fully offline except real-LLM mode.
- `pnpm seed`: stub that will grow — for now creates/validates local state; from T9 it creates a
  verified dev user (email verification bypassed locally) with a deterministic TOTP secret.
- README "day one" section: prerequisites, `pnpm dev`, where state lives, how to reset it.

**Done when:** fresh clone → `pnpm i && pnpm dev` → sign-in placeholder page on localhost; all
three healthz reachable through the single local origin; kill + restart preserves D1/KV/DO state.

---

## T5 — Test harness & conventions

**Goal:** all three test lanes exist with exemplar tests and a conventions doc, wired into CI.

**Scope:**
- `@cloudflare/vitest-pool-workers` project(s) for `apps/*`: per-test isolated storage, miniflare
  config derived from each app's wrangler config. Exemplar: a DO storage round-trip test. Pin and
  document the vitest↔pool↔wrangler version coupling (difficulties D8). Add the dedicated
  **non-isolated** project reserved for future ws+DO tests (difficulties D7) with a README note.
- fast-check in `packages/engine`; one exemplar property test.
- **Fake Anthropic harness** (test utility package or folder): a builder that produces
  Messages-API-shaped SSE streams — text deltas, tool_use blocks, multi-round tool loops, error
  frames — plus `fetchMock` wiring for the workers pool. Exemplar test streams through it. (This is
  the foundation T14 and T16 rely on; budget real effort here.)
- Playwright skeleton: boots or reuses `pnpm dev`, one smoke spec (placeholder page renders); CI
  lane wiring (can be a separate job; flips to required in T16).
- `TESTING.md`: which layer gets which kind of test; the no-real-LLM-in-CI rule; how to run each
  lane locally; how to use the fake-Anthropic builder.

**Done when:** `pnpm test:unit`, `pnpm test:integration`, `pnpm test:e2e` run locally and in CI;
TESTING.md exists.

---

## T6 — Shared kernel: types, IDs, wire protocol, core entity definitions

**Read:** architecture.md §3.1 (EntityDef/FieldDef), §4.2 (QuerySpec), §4.5 (CallerContext),
§4.6 (core entities), §5.1 (wire protocol).

**Goal:** `packages/shared` and `packages/manifest` carry the Phase-1 contracts every other task
imports.

**Scope:**
- `shared`: ULID generation (monotonic within a process), typed error taxonomy (platform error →
  wire-safe shape), structured logger with correlation fields `{accountId, sessionId, runId?}`
  (§14 demands correlation from day one), websocket wire-protocol types (`user_msg`,
  `assistant_delta`, `tool_activity`, `notice`, `error`, `done`, …).
- `manifest`: zod schemas for the Phase-1 subset — EntityDef/FieldDef (scalar types + relation;
  formula/rollup shapes typed but explicitly unimplemented), QuerySpec including a **structured
  predicate IR** for `where` (see difficulties D2 — QF compiles to this IR in Phase 2), and
  CallerContext. A platform-wide `manifestVersion` constant.
- Core entity definitions for all six `core-*` entities per §4.6, as data consumed by the engine
  bootstrap. `files` is schema-only (no upload flow in Phase 1).
- Unit/property tests: ULID ordering, schema fixtures accept/reject correctly.

**Done when:** engine and DOs can build against these; tests green; zero Cloudflare imports.

---

## T7 — Engine A: schema materialization, CRUD, history

**Read:** architecture.md §4.1, §4.4 (layer 1 only), §4.5.

**Goal:** the pure-TS engine materializes core entities into real SQLite tables and performs
mutations with optimistic concurrency, actor provenance, and complete row history. This is the
rock-solid core — it earns the extensive unit/property budget.

**Scope:**
- A narrow `SqlExec` port compatible with DO `SqlStorage`; engine keeps **zero Cloudflare
  imports** (add a CI check that fails if `packages/engine` gains one).
- DDL from EntityDefs: real tables, system columns (`_id`,`_v`,`_created_at`,`_updated_at`,
  `_actor`), declared indexes. Idempotent bootstrap + `schema_version` table (full migration
  machinery is a later phase; Phase 1 is versioned idempotent bootstrap only).
- Mutations: insert/update/delete with `_v` optimistic-concurrency rejection; CallerContext →
  `_actor`; append-only history rows (seq, ts, actor, entity, row id, op, before/after) written
  transactionally with the mutation. Hard delete + history row is the Phase-1 soft-delete story
  (per §13, "rows via history").
- **Property tests (the point of this task):** every accepted mutation produces exactly one
  history row; folding history reconstructs current state; concurrent-write conflicts rejected
  deterministically; typed values round-trip including edge values. Tests run in the workers pool
  against real DO SQLite for dialect fidelity.

**Out of scope:** formula/rollup evaluation, snapshots/R2 archival, QuerySpec (T8).

**Done when:** property suite green in CI; purity check enforced.

---

## T8 — Engine B: QuerySpec compiler

**Read:** architecture.md §4.2; difficulties D2.

**Goal:** the full QuerySpec IR compiles to parameterized SQL over engine tables, with guards.

**Scope:**
- Structured predicate IR for `where` (comparisons, and/or/not, null checks, contains) — record the
  layering note that Phase-2 QF compiles *to this IR*, so nothing here is throwaway.
- Multi-key `orderBy` with a stable `_id` tiebreak; limit + cursor (keyset) pagination; `select`
  fields + aggregates + `groupBy`; `expand` (relations) depth ≤ 2, width-capped; guards: max page
  size, max expansion width, statement-timeout hook.
- **Golden tests:** committed spec→(SQL, params) pairs. **Property tests:** pagination yields every
  row exactly once under random data; every value is bound (fuzz field names/values — no string
  can reach SQL unparameterized); aggregates match a naive in-memory reference implementation.

**Done when:** goldens + properties green; guard violations produce typed errors.

---

## T9 — Auth A: Better Auth core + account provisioning

**Read:** architecture.md §11, §2 (actor mechanics); design.md §14.

**Goal:** the control-plane Worker provides register/verify/login/logout/reset with sessions, and
provisions account identity (immutable accountId, username→accountId in KV).

**Scope:**
- Better Auth (≥1.5) on D1 using its **native D1 support**; `nodejs_compat`; schema managed through
  `wrangler d1 migrations` so local and prod take the identical path. Note: D1 has no interactive
  transactions (Better Auth uses batch) — keep our own writes single-statement or batched.
- Email+password with required email verification and password reset. Email delivery behind a tiny
  interface: Resend in prod [PROPOSED], console/captured-inbox locally and in tests (E2E-readable).
- Provisioning on signup: `accountId` = ULID (immutable), username claim (lowercase slug rules,
  reserved-names list, immutable in v1 — difficulties D10), KV `username → accountId`.
- Session cookie settings for the single-origin topology; basic rate limiting on auth endpoints;
  healthz enriched with migration status.
- Grow `pnpm seed`: create a verified local dev user.
- Integration tests (workers pool, real D1): register/verify/login/reset, username rules,
  duplicates, rate-limit behavior.

**Out of scope:** Turnstile (deferred until untrusted signups — record decision), Stripe/billing
(later phase by design), TOTP/passkeys (T10).

**Done when:** auth integration suite green; manual local sign-up works in `pnpm dev`.

---

## T10 — Auth B: MFA + DO-access token minting

**Read:** architecture.md §11, §12 (inter-plane calls); design.md §14.

**Goal:** MFA per design (TOTP as the required second factor, passkeys offered), plus the
short-lived signed token that authorizes websocket/HTTP access to the user's DOs.

**Scope:**
- TOTP enrolment + challenge (Better Auth 2FA plugin), enforced at login; recovery codes; passkey
  registration/login (passkey plugin; rpID per environment — see difficulties D6).
- Token mint endpoint: MFA-complete session → short-TTL signed token carrying accountId + explicit
  claims (aud, exp). HMAC with `DO_TOKEN_SECRET` shared between api and user-runtime [PROPOSED —
  move to asymmetric keys if planes multiply].
- Unit tests on sign/verify/expiry/tamper (pure logic — this is a unit-test-worthy core). 
  Integration tests: login without MFA rejected; enrolment flow; mint requires MFA-complete
  session.
- Seed user gains a deterministic TOTP secret (E2E logs in programmatically).
- Append to human-tasks: manual passkey smoke checklist for prod (Playwright passkey automation is
  Chromium-CDP-only and brittle — E2E uses the TOTP path; difficulties D6).

**Done when:** MFA-gated login + token minting fully covered by tests.

---

## T11 — AppDO: the kernel actor

**Read:** architecture.md §1.2, §2, §4, §9.3.

**Goal:** the AppDO hosts the engine: core entities bootstrapped on first wake, `data.query` /
`data.mutate` served with CallerContext, `data_changed` events emitted.

**Scope:**
- AppDO class in `apps/user-runtime` wrapping the engine over real `SqlStorage`; first-wake
  bootstrap guarded by `schema_version`.
- Internal surface (called by AgentDO and the edge router): `query(QuerySpec, ctx)`,
  `mutate(op, ctx)`, and a minimal recent-history read.
- Phase-1 enforcement posture: `user` and `assistant` contexts get full access to core entities;
  every other CallerContext kind is denied (deny-by-default now; the grant machinery arrives with
  manifests in Phase 2).
- `/ws/app` minimal: authenticated hibernation-ready socket broadcasting `data_changed
  {entityRefs}` after commits. *Stretch:* if it threatens the session budget, ship without it and
  record that the shell falls back to refetch-after-turn (update this plan + difficulties).
- Integration tests: bootstrap idempotence (double first-wake), CRUD + history through the DO,
  cross-entity queries, `_v` conflicts under concurrent mutations, event emission, denied contexts.

**Done when:** integration suite green; tests can create and query tasks purely through the DO
surface.

---

## T12 — user-runtime edge: routing & auth handshake

**Read:** architecture.md §2 (actor mechanics), §12.

**Goal:** the user-runtime Worker's fetch handler is the only door to the DOs: it verifies tokens,
resolves username→accountId, and routes.

**Scope:**
- Routes: `/ws/chat`, `/ws/app` (upgrades), `/api/app/query|mutate` (HTTP). All require a valid
  DO-access token (browser WS can't set headers — token via query param or subprotocol, short TTL);
  `idFromName(accountId)`; reject username↔account mismatches; origin checks; structured logs with
  correlation fields.
- Zod-validate QuerySpec/mutations at the edge before they reach a DO.
- Wire the shell→user-runtime forwarding path end to end through the T3/T4 topology (including the
  WS fallback decision recorded in D5).
- **Security-matrix integration tests:** missing/expired/tampered tokens, cross-account probing
  (token for A, username B), ws upgrade auth, malformed payloads. This matrix is the Phase-1 seed
  of §14's capability-enforcement matrix — make it easy to extend.

**Done when:** matrix tests prove cross-account access is impossible; authenticated round-trip
works through the single local origin.

---

## T13 — AgentDO A: sessions, websocket, turn plumbing (no LLM)

**Read:** architecture.md §5.1; wire protocol from T6.

**Goal:** chat plumbing without intelligence: hibernation-ready `/ws/chat`, session/message
persistence, protocol lifecycle.

**Scope:**
- AgentDO tables: `sessions`, `messages` (raw retained). Create/resume session; hibernatable
  websocket handlers from day one (retrofitting hibernation is worse than starting with it).
- Protocol loop with a canned/echo assistant: `user_msg` → streamed `assistant_delta` frames →
  `done`; `error` frames; abort on disconnect.
- Reconnect resumes the session and replays bounded recent history.
- Integration tests: connect/auth/send/stream/disconnect/reconnect/persistence. Use the
  non-isolated vitest project for ws+DO tests (difficulties D7); test through HTTP-level DO calls
  where ws isn't strictly needed. Record any miniflare hibernation gaps in difficulties.

**Done when:** a scripted ws client round-trips echo turns with persistence across reconnects, in
tests.

---

## T14 — AgentDO B: Anthropic streaming + the tool loop

**Read:** architecture.md §5.2–§5.5 (Phase-1 subset), §17.1.

**Goal:** the real turn loop: streaming Sonnet with `data.query`/`data.mutate` tools dispatching
to the AppDO.

**Scope:**
- `packages/agents`: system prompt v0 as a versioned artifact (assistant identity + tool guidance;
  the elicitation craft arrives Phase 3) and the purpose→model config seed (§5.4:
  `assistant.chat` = Sonnet latest).
- Anthropic Messages API streaming via base-URL env indirection: AI Gateway URL in prod, direct
  API locally, fake server under `FAKE_LLM` (tests/E2E). Cache-friendly context ordering can wait
  (Phase 3) but keep the system prompt stable at the front from day one.
- Tool loop: `tool_use` → dispatch to AppDO with `CallerContext{kind:'assistant'}` → `tool_result`
  → continue; stream `assistant_delta` + `tool_activity` frames; persist turns including tool
  calls; record per-turn token usage rows (the metering seed — no billing).
- Bounds: max tool rounds per turn, max output tokens, abort upstream call on client disconnect.
- Integration tests on the fake-Anthropic harness: multi-round tool loop that mutates the AppDO
  and confirms; tool error surfaced honestly; upstream 429/5xx → bounded retry then clean error
  frame. A `pnpm smoke:llm` script does one real-API round-trip (needs a key; never in CI).

**Done when:** in tests, "add a task called X" produces a task row via the tool loop plus a
streamed confirmation; token-usage rows exist per turn.

---

## T15 — Shell: auth UI, guarded app route, the hardcoded page, chat drawer

**Read:** architecture.md §9 (Phase-1 subset); design.md §11 (the floor).

**Goal:** the human-visible skeleton: sign-up/sign-in with MFA, `/app/$username` guarded, one
hardcoded page showing real data, and a chat drawer streaming the assistant.

**Scope:**
- TanStack Start on Workers (official Cloudflare guide + Vite plugin). Minimal, clean styling —
  this is not the design pass.
- Routes: `/` (marketing stub), sign-up/sign-in, MFA enrol/challenge, `/app/$username` (auth
  guard + username↔session-account check, token mint + ws bootstrap).
- The hardcoded page: Tasks list + Notes list via `/api/app/query` (TanStack Query, keys =
  `[entityRef, QuerySpec]` per §9.3) and an add-task form via mutate. Shape the bindings like
  §9.4 library views so Phase 2 slots in — but no registry, no PageDef machinery yet.
- Chat drawer (persistent surface): ws client with streaming text, `tool_activity` lines
  ("checked your tasks…"), error + reconnect handling. Refetch affected queries on `done`, or on
  `data_changed` if T11 shipped `/ws/app`.
- PWA manifest/service worker explicitly **out** (later phase).

**Done when:** the manual golden path works locally end to end (fake or real LLM): register → MFA
→ login → see the page → "add a task to call Dave tomorrow" → task appears without a manual
refresh.

---

## T16 — E2E golden path + prod smoke

**Goal:** the golden path is an automated gate locally and after every deploy.

**Scope:**
- Playwright against `pnpm dev` with `FAKE_LLM`: register (captured verification email) → TOTP
  enrol (programmatic secret) → login → page renders → chat "add a task" → task appears. Negative
  specs: unauthenticated `/app/*` redirects; cross-username access denied.
- CI: E2E lane becomes a required check; traces uploaded on failure.
- Post-deploy prod smoke job: healthz assertions + synthetic login with a seeded smoke account +
  one chat round-trip. Decide and record how the prod round-trip avoids fake-LLM (a tiny
  cheap-model call is acceptable; a no-LLM ping frame is the alternative).
- Failing smoke → visible alert (GH notification) + rollback command documented inline.

**Done when:** E2E green and required in CI; deploy workflow runs the smoke and reports.

---

## T17 — Phase-1 close-out: security & parity review, runbook, reconciliation

**Goal:** Phase 1 declared done honestly.

**Scope:**
- Security pass over the Phase-1 rows of §12: token handling, origin checks, secrets never logged,
  auth rate limits, cross-account matrix rerun. Fix or file each finding.
- Local/prod drift review: diff configs; document every intentional difference (target: secrets
  values, `FAKE_LLM`, base URLs — nothing else).
- Runbook: deploy, rollback, tail logs, rotate each secret, D1 migration, DO state inspection,
  "prod is down" first steps.
- Reconcile `difficulties.md` (close resolved items, give carry-forwards an owner task) and
  `human-tasks.md`. Seed the Phase-2 backlog (manifest registry, library views, QF, PageDefs …) as
  issues.
- Founder demo on prod with a fresh real account; capture friction notes as Phase-2 input.

**Done when:** demo done; runbook merged; both tracker files current; Phase-2 backlog exists.

---

## Phase-1 definition of done (roll-up)

- Fresh clone → `pnpm i && pnpm dev` → full golden path locally (fake or real LLM).
- Merge to main → checks + E2E → prod deploy → smoke green, on the workers.dev or custom domain.
- Register → MFA → login → page → chat-mutates-data works in prod for a real account.
- Engine invariants (history, concurrency, query compiler) property-tested; caller security matrix
  integration-tested; no real-LLM calls in CI.
- `difficulties.md` + `human-tasks.md` current; runbook exists.

## Explicitly deferred (do not build in Phase 1)

Manifest registry/consent/grants beyond the deny-default posture · QF formula language · library
view registry · PageDefs/auto-flow · Memory · skills library · integrations, ingress, queues ·
automations, alarms, run ledger · metering, budgets, billing, Stripe · the Builder (Workflows,
Sandbox) · custom views, view-sdk, views origin · R2 exports/snapshots · PWA/service
worker/push · staging environment · Turnstile · admin console.
