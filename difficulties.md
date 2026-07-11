# Difficulties

> Problems discovered that were **not** identified in `design.md` / `architecture.md`. Every Claude
> session appends here when it hits a failed assumption or sharp edge (keep the format). Statuses:
> **open** · **mitigation-planned (Tn)** · **resolved** · **accepted-risk**.
>
> Seeded during Phase-1 planning, 2026-07-07. Facts marked *(verified)* were checked against
> current docs/issues during planning.

---

## D1 — No transactional email provider anywhere in the architecture
**Found:** Phase-1 planning. **Status:** mitigation-planned (T9, human-tasks).
architecture.md's externals list (§15) has no email service, but Better Auth flows (verification,
password reset, MFA recovery) require outbound email. Plan: Resend [PROPOSED] behind a small
delivery interface; console/captured-inbox locally and in tests. Founder must create the account
and add DNS records (SPF/DKIM) — see human-tasks.

## D2 — QuerySpec's `where` is specified as QF, but QF is a Phase-2 deliverable
**Found:** Phase-1 planning. **Status:** mitigation-planned (T6/T8).
§4.2 defines `where` as a formula-language predicate; the QF evaluator doesn't exist until Phase 2.
Building a throwaway string mini-language would violate "nothing is throwaway scaffolding".
Decision: Phase 1 implements a **structured predicate IR** (comparison/and/or/not/null/contains) as
the compiler's input; Phase-2 QF *compiles to this IR*. Clean layering, no rework.

## D3 — WebSocket auth mechanics are implied but unspecified
**Found:** Phase-1 planning. **Status:** mitigation-planned (T10/T12).
§11 mentions "short-lived signed tokens authorize websocket/RPC," but browsers cannot set headers
on WebSocket upgrades, and nothing specifies mint/verify mechanics or key custody. Decision: api
mints short-TTL HMAC tokens (secret `DO_TOKEN_SECRET` shared with user-runtime); token travels via
query param or subprotocol; user-runtime verifies at the edge. Asymmetric keys if planes multiply.

## D4 — The topology diagram's "browser → DO" arrows hide a required edge router
**Found:** Phase-1 planning. **Status:** mitigation-planned (T3/T12).
A public Worker must terminate every request, authenticate, resolve username→accountId, and
forward to the right DO — the diagram treats this as implicit. Decision: **single public origin**
(shell Worker forwards `/api/auth/*` → api, `/ws/*` + `/api/app/*` → user-runtime via service
bindings), keeping local and prod identical instead of relying on zone routes that local dev can't
reproduce.

## D5 — WebSocket upgrades through service bindings have local-dev rough edges *(verified)*
**Found:** Phase-1 planning research. **Status:** open — spike in T4.
Cloudflare documents full request forwarding over service bindings and miniflare upgrades
websockets, but there is no explicit "WS upgrades work through service bindings" guarantee, and
known local-dev bugs exist (custom headers dropped on WS handshake in dev, workers-sdk #10390;
dev-server crash on abrupt WS disconnect via miniflare ECONNRESET, #12047; D1-over-auxiliary-worker
bugs, #8899). T4 must spike this exact path. **Recorded fallback:** route `/ws/*` directly to
user-runtime (vite proxy locally, zone route in prod) — a small, contained parity exception.

## D6 — Passkeys are origin-bound and hard to automate
**Found:** Phase-1 planning. **Status:** accepted-risk (T10/T16).
Passkey credentials bind to the rpID/origin, so localhost and prod need separate credentials, and
Playwright's WebAuthn support is Chromium-CDP-only and brittle. Decision: E2E authenticates via
password + programmatic TOTP; passkeys get unit-level coverage plus a manual prod smoke checklist
(human-tasks). rpID must be env-configured.

## D7 — vitest-pool-workers can't do WebSockets + DOs under isolated storage *(verified)*
**Found:** Phase-1 planning research. **Status:** mitigation-planned (T5/T13).
Documented known issue: ws + Durable Objects don't work with per-test isolated storage (workaround:
`--max-workers=1 --no-isolate`). Plan: a dedicated non-isolated vitest project for ws-level tests
(T13/T14); everything else stays isolated. Keep ws tests few; test protocol logic through
HTTP-level DO calls where possible.

## D8 — vitest-pool-workers is beta and version-coupled *(verified)*
**Found:** Phase-1 planning research. **Status:** accepted-risk (T5).
The pool is labeled open beta, requires vitest ^4.1, and ships lockstep-pinned miniflare/wrangler.
Upgrading wrangler independently can break the test rig. Plan: pin all three together, document the
coupling in TESTING.md, upgrade deliberately as a unit.

## D9 — Better Auth on D1: fine, but D1 has no interactive transactions *(verified)*
**Found:** Phase-1 planning research. **Status:** mitigation-planned (T9).
Good news: Better Auth 1.5 (Feb 2026) has native D1 support (uses `batch()` for atomicity), plus
maintained 2FA and passkey plugins; `nodejs_compat` required. Residual sharp edge: our own
control-plane writes get no interactive transactions on D1 — keep provisioning writes
single-statement or batched, and design for idempotent retry.

## D10 — Username policy is undefined
**Found:** Phase-1 planning. **Status:** mitigation-planned (T9).
`/app/<username>` and `username → accountId` KV are specified, but not validation, reserved names,
or renames. Phase-1 decision: lowercase slug with strict charset, reserved-names list (app, api,
admin, www, …), **immutable in v1** (DO IDs already key off accountId, so renames are possible
later without data movement).

## D11 — No staging means main deploys straight to prod
**Found:** Phase-1 planning (user-confirmed constraint). **Status:** accepted-risk (T3/T16/T17).
Until a staging env exists, the only gates between a merge and prod are CI checks + E2E + the
post-deploy smoke + documented rollback. Accepted for a founder+3 user base; revisit when staging
arrives (config is designed to make that additive).

## D12 — Plan/limit gates are mild but real *(verified)*
**Found:** Phase-1 planning research. **Status:** mitigation-planned (human-tasks).
As of mid-2026: SQLite-backed DOs *are* on the free plan (100k req/day, 5 GB total) and Queues no
longer require paid. Phase 1 would technically run free, but Workers Paid ($5/mo minimum) buys
headroom and removes daily-cap surprises. Recommendation: enable paid from day one.

## D13 — AI Gateway isn't wrangler-managed
**Found:** Phase-1 planning. **Status:** mitigation-planned (T3/T14, human-tasks).
The gateway is created via dashboard/API, not wrangler config, so it sits outside the
single-source-of-truth story. Plan: base-URL env indirection from day one (`AI_GATEWAY_BASE_URL`);
gateway creation is a one-time human task; local dev may call Anthropic directly.

## D14 — TanStack Start on Workers is young *(verified)*
**Found:** Phase-1 planning research. **Status:** accepted-risk (T15).
V1 shipped ~March 2026 and Cloudflare officially documents Start on Workers via the Vite plugin,
but plugin-interop bug reports are recent and ongoing. Mitigation: keep the shell thin (it's mostly
a router + query layer + ws client); escape hatch recorded: plain Vite React SPA on Workers static
assets with the same api/user-runtime backends — nothing else in the architecture depends on Start.

## D15 — Streaming keeps DOs (and their billing clock) active
**Found:** Phase-1 planning. **Status:** accepted-risk (note only).
An AgentDO stays active for the duration of each streaming Anthropic call, so duration-billing
accrues per streamed turn. Negligible at founder+3 scale; worth remembering when batch/overnight
work arrives (Phase 4+ already plans the Batch API for that).
