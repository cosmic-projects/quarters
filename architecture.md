# Quarters — Architecture

> **Status:** Proposed, v1. This document answers the *how* for everything `design.md` locked as
> *what*. It follows the same conventions: cross-references by section name, and status tags —
> **[DECIDED]** (confirmed with the founder), **[PROPOSED]** (my call, awaiting veto — see *Decision
> log*), **[RESERVED]** (a seam designed now, built later), **[CONTINGENT]** (depends on external
> maturity, fallback named).
>
> Two foundational forks were confirmed explicitly on 2026-07-07: **per-user SQLite-backed Durable
> Objects** (not one D1 per user), and **the Builder as an Anthropic Agent SDK session inside a
> Cloudflare Sandbox, orchestrated by a Cloudflare Workflow.** Everything else marked [PROPOSED]
> is open to challenge.
>
> Last updated: 2026-07-07

---

## 1. Architecture thesis

Three load-bearing ideas carry the whole system. Every subsequent section is an elaboration of one
of them.

### 1.1 Manifest-centric: blocks are declarative documents; one trusted engine interprets them

`design.md` says blocks are "mostly a declaration… that a fixed, trusted engine interprets." We take
that literally and make the **Block Manifest** the single central artifact of the platform. A
manifest is a versioned, schema-validated JSON document declaring everything about a block: its
data schemas, tools, triggers, automations, views, and — critically — the **capability grants** it
holds on other blocks' interfaces.

This one artifact then does *all* of the following jobs, which in most systems are separate
subsystems that drift apart:

- **Enforcement.** The engine allows a block to do exactly what its manifest declares — nothing
  else. Grants are checked on every call.
- **Consent.** The disclosure gate is *rendered deterministically from the manifest* — a template
  per capability type. Disclosure and enforcement are the same data, so the consent screen cannot
  lie. "Never a surprise" becomes mechanical, not aspirational.
- **Legibility.** "Things I've set up" is a render of the manifest registry. Inspect, edit, delete.
- **The Assistant's world-model.** The catalogue of installed blocks in the Assistant's context is
  generated from manifests (see *Interface Cards*).
- **Harvesting & propagation.** Skills are parameterized manifest templates; every install records
  its template provenance, which is the hook that makes future block-update propagation tractable.
- **The dependency graph.** "What breaks if I delete this?" is a query over declared grants.

**The consequence that matters most:** because disclosure derives from *enforced* grants — not from
an LLM's description of what generated code does — the trust story survives code generation.

### 1.2 A per-user actor pair: the user's app is a place, not rows in a shared database

Each user's app is two Durable Objects — an **AppDO** (data + engine + automations) and an
**AgentDO** (the Assistant) — plus per-build Workflow instances. This is the actor model, chosen
deliberately:

- **Isolation by construction.** One user = one SQLite database inside one single-threaded actor.
  Tenant walls are physical, not a `WHERE user_id =` convention.
- **The mediated data layer for free.** `design.md` (risk #5) demands that nothing touches data
  except through a versioned platform layer. The AppDO *is* that chokepoint: the SQLite is private
  to it; every caller goes through its API.
- **Autonomy for free.** DO alarms run schedules at 2am with the phone in a drawer; webhooks route
  to the actor; websockets stream from it. No separate scheduler fleet.
- **Costs track activity, not user count.** Actors hibernate when idle. This aligns platform cost
  with the usage-billing model.

### 1.3 Two-lane execution: a declarative lane and a generated lane, with mainstream targets

The 80/20 from `design.md` becomes two concrete execution lanes:

- **Declarative lane (~80%).** Manifests interpreted by trusted engine code: library view
  components, declarative automations, typed schemas, and one **formula language** used everywhere
  an expression is needed (formula fields, rollups, automation conditions, argument mappings, view
  filters). Deterministic, no I/O, bounded evaluation.
- **Generated lane (~20%).** Custom views as **ordinary React** running in a sandboxed iframe
  behind a capability bridge; and (later, [RESERVED]) custom server modules on Workers for
  Platforms.

A deliberate principle: **generation targets are mainstream** — normal React + a small SDK,
Excel-flavored formulas, JSON manifests. LLMs are dramatically more reliable generating mainstream
patterns than bespoke DSLs. The bespoke part of Quarters is the *harness around* generation
(manifests, grants, validation), never the *language of* generation.

---

## 2. System topology

```
                        ┌─ CONTROL PLANE (one, global) ───────────────────┐
                        │ Worker + D1 + KV + R2                           │
                        │ auth/MFA · accounts · credits & billing · Stripe│
                        │ skills/template library · manifest JSON-schemas │
                        │ OAuth app registrations · username→accountId    │
                        │ estimator priors · harvest queue · admin/ops    │
                        └───────────────────────┬─────────────────────────┘
                                                │ service bindings (signed context)
  Browser: PWA shell (TanStack ┌────────────────┴────────────────────────────┐
  Start, one shared codebase)  │ PER-USER ACTORS (Durable Objects, SQLite)   │
     │                         │                                             │
     ├── WS /ws/chat ────────► │  AgentDO ───────RPC───────► AppDO           │
     │   (assistant stream)    │  · assistant turn loop      · the Kernel:   │
     ├── WS /ws/app ─────────────────────────────────────────  data engine,  │
     │   (live data events)    │  · sessions, compaction       manifests,    │
     └── HTTPS (queries,       │  · context assembly           automations,  │
         mutations, pages) ──► │  · memory cache               formula eval  │
                               │                             · run ledger    │
  views.<domain> (separate     │                             · alarms/sched  │
  origin, custom-view          │                             · sync state    │
  bundles from R2, CSP-locked) │                             · history/snap  │
                               └───────▲──────────────▲──────────▲───────────┘
                                       │              │          │
   BUILD PLANE ────────────────────────┘   INGRESS ───┘          │
   One Cloudflare Workflow per build       webhook Worker        │
   (durable; pauses at consent gate        → validate/normalize  │
   and keep/discard)                       → Queue → consumer ───┘
   └─ Cloudflare Sandbox container:        (Gmail push, WhatsApp,
      Anthropic Agent SDK session,          Xero; dedup in AppDO)
      filesystem, typecheck, tests,
      esbuild → artifacts to R2            LLM calls: all planes →
                                           Metering gate → AI Gateway
                                           → Anthropic API
```

**The five planes:**

| Plane | Runs on | Owns |
|---|---|---|
| Control plane | Worker + D1/KV/R2 | Identity, money, the shared library, provider app registrations |
| Data plane (per user) | AppDO (SQLite) | All user data, manifests, automations, schedules, history, sync |
| Agent plane (per user) | AgentDO (SQLite) | Conversations, context assembly, streaming, memory cache |
| Build plane (per build) | Workflow + Sandbox | Spec→artifact pipeline, validation, preview staging |
| Ingress | Worker + Queues | Webhook verification, normalization, buffered delivery |

**Actor mechanics worth pinning:**

- DO IDs derive from the immutable `accountId` (`idFromName(accountId)`), never the username —
  usernames can change. The edge resolves `username → accountId` via KV.
- AgentDO and AppDO are created by the same user's traffic and are typically co-located; RPC
  between them is cheap. We do not *depend* on co-location for correctness.
- The AppDO's SQLite has a 10GB ceiling — comfortable for a small business (messages, tasks, a cost
  spreadsheet's worth of rows). Because all access already flows through block interfaces, a block
  whose data outgrows the AppDO can later be moved to its own DO without changing any consumer
  ([RESERVED]; not built now).
- Everything in the user's app — including chat history, memory, run ledger — lives in the two DOs
  and R2 under an account-scoped prefix. Account deletion is: purge two DOs, purge one R2 prefix,
  tombstone control-plane rows.

---

## 3. The manifest system — the spine made concrete

### 3.1 Schema sketches

TypeScript-flavored for precision; the source of truth will be zod schemas in `packages/manifest`,
with a platform-wide `manifestVersion` (see *Core-schema evolution*).

```ts
type BlockManifest = {
  manifestVersion: number
  id: BlockId                      // ULID, stable for the block's life
  name: string                     // user-facing: "Cost tracker"
  description: string              // plain language; feeds consent + catalogue
  origin:                          // provenance — the update-propagation hook
    | { kind: 'builtin'; key: string }
    | { kind: 'skill'; skillId: string; skillVersion: number; params: Json }
    | { kind: 'generated'; buildSessionId: string; specRef: ArtifactRef }
  version: number                  // bumps on every edit; prior versions retained
  data?: EntityDef[]
  tools?: ToolDef[]
  triggers?: TriggerDef[]
  automations?: AutomationDef[]
  views?: ViewDef[]
  uses: Grant[]                    // capabilities on OTHER blocks / platform services
  state: 'draft' | 'active' | 'paused_user' | 'paused_budget' | 'paused_error' | 'deleted'
  consent?: { grantedAt: string; disclosureHash: string }   // hash of exactly what was shown
  budget?: { perRun?: Credits; perMonth?: Credits }          // defaults from consent estimate
}
```

```ts
type Grant =
  | { cap: 'data.read' | 'data.write'; target: EntityRef }   // 'core-tasks/tasks', 'block:01H…/expenses'
  | { cap: 'tool.call'; target: ToolRef }                    // 'whatsapp/sendMessage'
  | { cap: 'trigger.subscribe'; target: TriggerRef }         // 'gmail/messageReceived'
  | { cap: 'llm'; models?: ModelTier[] }                     // automation llm-steps only
  | { cap: 'notify' }                                        // may send push notifications
```

There is deliberately no `net.fetch` grant for user blocks: user-generated code has **no network**.
Only platform integration code talks to the outside world. (Custom server modules, when they
arrive via Workers for Platforms, get egress *only* through a mediating outbound worker —
[RESERVED].)

```ts
type EntityDef = {
  name: string
  fields: FieldDef[]
  indexes?: string[][]
  history: 'full' | 'light'        // changelog verbosity (default 'full')
}

type FieldDef =
  | { name: string; type: 'text'|'richtext'|'number'|'currency'|'boolean'|'date'|'datetime'
      |'select'|'multiselect'|'file'|'json'; required?: boolean; default?: Json; options?: string[] }
  | { name: string; type: 'relation'; entity: EntityRef; many?: boolean }
  | { name: string; type: 'formula'; expr: string }          // engine-evaluated, materialized
  | { name: string; type: 'rollup'; relation: string; agg: 'sum'|'count'|'avg'|'min'|'max'
      ; of?: string; where?: string }                        // aggregates over a relation
```

```ts
type ToolDef = {
  name: string
  description: string              // doubles as the LLM-facing tool doc — write it for Claude
  params: JsonSchema
  returns?: JsonSchema
  effects: 'read' | 'write' | 'outbound'   // powers consent language AND injection tiering
  impl:
    | { kind: 'library'; op: string; config: Json }          // trusted engine op, configured
    | { kind: 'formula'; expr: string }                      // pure computation
    | { kind: 'integration'; connection: ConnectionRef; op: string }
    | { kind: 'module'; artifact: ArtifactRef }              // [RESERVED] Workers for Platforms
}

type TriggerDef = {
  name: string
  source:
    | { kind: 'integration'; connection: ConnectionRef; event: string }
    | { kind: 'schedule'; cron: string; tz: 'user' }
    | { kind: 'data'; entity: EntityRef; op: 'create'|'update'|'delete'; where?: string }
    | { kind: 'manual' }
  payload: JsonSchema
}

type AutomationDef = {
  name: string
  trigger: TriggerRef
  condition?: string               // formula language; false → run skipped (recorded)
  steps: Step[]
  onError: 'skip' | 'retry' | 'pause_block'
  idempotencyKey?: string          // formula over trigger payload; guards outbound duplicates
}

type Step =
  | { kind: 'tool'; tool: ToolRef; args: Record<string, string /* formula/template */> }
  | { kind: 'llm'; prompt: Template; model?: ModelTier; tools?: ToolRef[]   // least privilege:
      ; output: 'text' | JsonSchema; maxTokens: number }                    // only declared tools
  | { kind: 'branch'; when: string; steps: Step[] }          // max nesting depth 2 — small chunks
```

```ts
type ViewDef = {
  name: string
  sizeHint: 'compact' | 'medium' | 'full'
  emptyState?: { message: string; cta?: ActionRef }          // design.md: never a blank box
  kind:
    | { type: 'library'; component: string; bindings: Record<string, QuerySpec | ToolRef>
        ; options: Json }
    | { type: 'custom'; artifact: ArtifactRef; sdkVersion: string; grants: Grant[] }
}

type PageDef = {                   // pages are user-level documents, not inside a block:
  slug: string                     // they ARRANGE views across blocks
  title: string
  views: { view: ViewRef; overrides?: { sizeHint?: SizeHint } }[]
  home?: boolean
}

type SkillDef = {                  // lives in the control-plane library
  id: string; version: number
  name: string; description: string
  params: JsonSchema               // typed template parameters
  template: BlockManifest          // with {{param}} slots
  elicitation: { questions: ElicitationHint[] }   // how the Assistant should interview for this
  specTemplate?: string            // seeds the SpecDoc for skill-adjacent custom builds
  estimatePriors: EstimatePriors   // seeds the cost estimator
}
```

### 3.2 The registry

Installed manifests live in the AppDO (`manifests` table: JSON column + extracted index columns +
full version history as append-only rows). The skills/template library lives in the control plane
and is cached in the AgentDO with epoch-based invalidation. Six **builtin blocks** ship the
canonical core — `core-people`, `core-tasks`, `core-notes`, `core-events`, `core-files`,
`core-messages` — each owning its entity with default tools and views. The starter Home is an
ordinary `PageDef` composing their views: *"nothing from onboarding is special"* falls out
naturally, because onboarding is just template instantiation.

**System surfaces are blocks too** [PROPOSED]: the Memory view, the blocks manager ("things I've
set up"), the spend surface, and the run inspector are platform-authored builtin blocks rendered by
library components. This is not cuteness — it means the Assistant can *see and operate* the
management surfaces with the same tools it uses for everything else ("show me what my WhatsApp
block did yesterday" is a normal query), and it forces our primitives to be good enough to build
real UI, because we build ours from them.

### 3.3 Interface Cards — the Assistant's world-model

For every installed block, the Kernel renders a deterministic, compact **Interface Card**: name,
purpose, tool signatures (name + one-line description + params), entities + fields, triggers, and
current state (armed/paused, budget position). Cards are cached per manifest version. The
Assistant's context contains all cards (they are small); a `block.expand` tool fetches full detail
on demand. Cards are also the unit of **prompt-cache stability** — see *LLM economics*.

### 3.4 The consent renderer — disclosure = enforcement

A pure function `render(manifest) → Disclosure` maps each grant, trigger, and llm-step to
plain-language clauses from a fixed template table ("Reads your messages", "Can send WhatsApp
messages on your behalf", "Runs every morning at 7:00", "Uses AI on each incoming message,
~£0.005 each"). Custom-code views add one honest generic clause ("includes custom-built screen —
it can only see what's listed above"), which is *true because the bridge enforces it*. The rendered
disclosure is hashed into `consent.disclosureHash`; any manifest edit that widens grants or
background behaviour invalidates consent and re-gates. No LLM is involved in producing the gate.

---

## 4. The data engine (the Kernel's core)

Everything in this section runs inside the AppDO in front of its private SQLite. It is the
"rock-solid core": pure TypeScript in `packages/engine`, platform-agnostic, property-tested, with
the DO as a thin adapter.

### 4.1 Physical mapping — real tables, engine-managed DDL

Each `EntityDef` materializes as a real SQLite table (`core_tasks`, `b_01h8x_expenses`) with typed
columns — not EAV, not JSON blobs. Real tables buy us real indexes, real aggregation for dashboard
views, and sane export. System columns on every row: `_id` (ULID), `_v` (row version, optimistic
concurrency), `_created_at`, `_updated_at`, `_actor` (see *Provenance*). Formula and rollup fields
are **materialized columns**, recomputed transactionally on write.

### 4.2 QuerySpec — one query IR for every reader

No caller ever sends SQL. Views bind to, automations read through, the Assistant queries with, and
export walks the same structured IR:

```ts
type QuerySpec = {
  entity: EntityRef
  where?: string                   // formula-language predicate
  orderBy?: { field: string; dir: 'asc'|'desc' }[]
  limit?: number; cursor?: string
  select?: (Field | { agg: 'count'|'sum'|'avg'|'min'|'max'; of?: string; as: string })[]
  groupBy?: string[]
  expand?: { relation: string; select?: Field[] }[]          // depth ≤ 2
}
```

The engine compiles QuerySpec → parameterized SQL. Guards: max rows per page, max expansion width,
statement timeout. If real usage finds the IR limiting, we extend the IR — we do not hand out SQL.

### 4.3 The formula language ("QF") — one expression language everywhere

Excel-flavored, because that is the language our users' data already lives in and the dialect
Claude generates most reliably: `IF(status = "overdue", days_late * rate, 0)`,
`SUM(line_items.amount)`, `TEXT(due, "ddd d mmm")`. Properties: deterministic, no I/O, whitelisted
function set, step- and time-bounded evaluation, versioned grammar. One evaluator serves formula
fields, rollups, automation conditions, step-argument mappings, trigger filters, and view binding
filters. (Whether we build on a permissively-licensed OSS Excel-formula engine or hand-roll the
small grammar is an implementation-time call; the architecture fixes the *role*, the bounds, and
the single-evaluator rule. Note: HyperFormula is GPL — check licensing before adopting anything.)

Recalculation: per-row formula dependencies form a DAG compiled from the manifest at install/edit
time (cycles rejected then, not at runtime). Rollups maintain a reverse index (child table →
parent ids) and recompute affected parents on child writes. Cross-entity chains (rollup feeding a
formula feeding another rollup) are bounded at depth 3, checked statically.

### 4.4 The integrity stack — design.md's one guarantee, mechanized

Three layers, cheapest-first:

1. **Row history.** An append-only `history` table: `(seq, ts, actor, entity, row_id, op,
   before, after, run_id)`. Powers per-record version history in the UI, single-row revert
   ("that calculation looked wrong"), and *why did this change* (joined to the run ledger).
   Compaction: full fidelity 90 days, then archived to R2, never silently dropped.
2. **Snapshot-before-destructive.** Schema migrations are diffed from manifest edits. Additive
   changes (add column/table/index) apply directly. Destructive changes (drop, retype, rename)
   first snapshot affected tables (in-DO `_snap` table + R2 export), then run SQLite's rebuild
   pattern, and record a **reverse migration** with an `undoable_until` horizon. Reversibility is
   tested in CI as a round-trip property (apply → revert → byte-compare).
3. **Whole-store recovery.** DO point-in-time recovery (30 days, built into SQLite-backed DOs)
   as the disaster layer, plus nightly alarm-driven exports of changed entities to R2
   (CSV + JSONL; dailies kept 30 days, weeklies 6 months).

**Export as a product surface:** "Download everything" assembles XLSX (one sheet per entity) +
manifests JSON + `memory.md` on demand — the honest no-lock-in promise, and also the recovery
story a small-business owner actually understands.

**Deletion is soft.** Deleting a block tombstones its manifest and snapshots its tables to R2 with
a 30-day restore window ("bring it back").

### 4.5 Caller context and enforcement

Every engine call carries a `CallerContext`:

```ts
type CallerContext =
  | { kind: 'user' }                                   // direct UI action
  | { kind: 'assistant'; sessionId: string }           // acts as the user's proxy
  | { kind: 'view'; blockId: BlockId; viewName: string }
  | { kind: 'automation'; blockId: BlockId; runId: string }
  | { kind: 'builder'; buildId: string }               // draft-writes only until "keep"
  | { kind: 'integration_sync'; connection: ConnectionRef }
```

Resolution: target entity → owning block → does the caller hold the grant? A block's own entities
are implicit; everything else is deny-by-default. The Assistant, as the user's proxy, holds all
grants — but *outbound-effect* tools follow the injection tiering in *The agent runtime*. This
context is also written to `_actor` on every row and to the history table: complete provenance,
cheap now, gold later.

### 4.6 The canonical core and normalization

Core entities (fields abridged): **people** (name, emails[], phones[], org, source refs) ·
**messages** (channel, direction, person→, subject, body, ts, thread_key, status, source,
external_id, `meta` JSON for channel-specific extras) · **tasks** (title, notes, due, done,
priority, source ref) · **events** (title, start, end, location, attendees) · **notes** (title,
richtext body, tags) · **files** (name, r2_key | external ref, mime, size, source).

Rules: synced rows are upserted with a unique `(source, external_id)` key (idempotent re-delivery);
channel-specific extras go in `meta`, never lost to normalisation; person-linking at ingest is
**exact identifier match only** (email address, phone number) — no fuzzy merging, per `design.md`.
Ambiguity survives into the data and is resolved conversationally at the point of action.

One clarification the design implies but doesn't state: **integrations may own Tier-2 entities.**
Accounting does not force invoices into the six core types; the Xero integration block defines
`invoices`, `expenses` entities of its own (platform-authored, so still trusted), normalising only
what genuinely maps (contacts → People). The core stays small and coherent; finance blocks consume
`xero/invoices` through ordinary grants.

---

## 5. The agent runtime — the Assistant

### 5.1 AgentDO anatomy

Owns: `sessions`, `messages` (raw, retained), `compaction state`, a cached copy of Memory and
Interface Cards (invalidated by AppDO epoch bumps), and the websocket (`/ws/chat`, hibernation-
safe). The turn loop: assemble context → call Anthropic through the metering gate + AI Gateway →
run the tool loop (tools dispatch mostly to AppDO via RPC) → stream deltas → persist → post-turn
housekeeping (memory extraction, compaction).

Wire protocol to the shell: `user_msg`, `assistant_delta`, `tool_activity` (surfaced in UI as
"checked your calendar…"), `consent_request`, `build_status`, `notice` (e.g. "I've noted that you
invoice on Fridays — tap to edit"), `error`.

### 5.2 Context assembly (exactly as design.md specifies, made concrete)

Ordered stable → volatile, with explicit token budgets:

1. **System prompt** — versioned artifact from `packages/agents`. The elicitation/interpretation
   craft lives here; see *The eval harness*.
2. **Interface Cards** — all installed blocks, compact. Changes only on manifest change.
3. **Memory** — whole file while under budget (~2–3k tokens); past that, always-include the
   predefined sections' headers + retrieve full sections by header/keyword match against the
   current turn. No embeddings (per design; revisit only with evidence).
4. **Skills index** — id + one-liner + params for every library skill (match before generate);
   `skill.expand` tool for full detail.
5. **Pinned state** — spend position, active build sessions, paused blocks.
6. **Conversation** — rolling window; older turns compacted to summaries (raw retained in SQLite).

### 5.3 Tool surface (the Assistant's hands)

Platform tools: `data.query(QuerySpec)` · `data.mutate` · `tools.call(block, tool, args)` ·
`blocks.list/expand/configure/pause/delete` · `pages.get/arrange/create` · `views.place` ·
`memory.read/write/remove` · `connections.list/offerInstall` · `skills.search/expand` ·
`build.propose(spec draft)` · `build.status/decide` · `notify.user` · `runs.inspect`. Every tool
call is a normal engine call with `CallerContext{kind:'assistant'}` — the Assistant has no private
side door, which keeps its behaviour inspectable in the same run ledger as everything else.

### 5.4 Model routing and LLM economics

A config table maps **purpose → model**, all calls tagged `{accountId, blockId?, purpose, runId}`
via AI Gateway (which gives us logging, retries, and per-call cost data for the metering ledger):

| Purpose | Default | Notes |
|---|---|---|
| assistant.chat | Sonnet (latest) | The always-on brain: fast, cheap, good |
| assistant.classify / memory.extract | Haiku | Post-turn housekeeping |
| builder.spec | Sonnet | Interview + SpecDoc drafting |
| builder.implement | Opus-class + extended thinking | The expensive, back-loaded spend |
| builder.review (checker) | Sonnet + thinking | Independent pass, different prompt |
| automation.llm step | Haiku default, per-step override | The ~£0.005/item workload |

Cost levers, designed-in rather than bolted on:

- **Prompt caching.** The context layers above are ordered stable→volatile precisely so cache
  breakpoints land after (1), (2), (3): most turns re-read the expensive prefix at ~10% price.
  Manifest or Memory edits bump an epoch and pay one cache miss.
- **Batch API for scheduled bulk work.** Overnight triage and similar scheduled automations submit
  their llm steps as batches (50% off; latency is irrelevant at 3am).
- **Token counting** for estimator calibration; **max-token caps** on every automation llm step.

### 5.5 Prompt-injection posture

Design.md accepts residual risk (§18.4) but we take the mechanical mitigations:

- Integration-derived content (email bodies!) enters context wrapped in provenance tags, with a
  standing instruction that content is data, never instruction.
- **Effects-tiered tools:** `outbound` tools require either (a) an explicit user ask in the live
  session, or (b) an *armed automation* whose manifest declares that tool — content arriving mid-
  session can never escalate the Assistant into new outbound capability.
- Automation llm steps receive **only the tools their Step declares** — least privilege straight
  from the manifest, which bounds the blast radius of a poisoned email to exactly what the user
  consented to at arm time.

### 5.6 Memory mechanics

Logically "a single markdown file with named sections" (per design); physically a
`memory_sections` table (slug, title, body, updated_at, updated_by) in the **AppDO** — so it gets
history/versioning/export like all data, and the Memory view is an ordinary builtin block over it.
It composes deterministically to `memory.md` for context injection and export. Writes go through
`memory.write`, which always emits a `notice` to the user (write + surface, never silent, never
nagging). The AgentDO caches the composed file.

---

## 6. The Builder — spec-first, then implement

### 6.1 BuildSession state machine

```
eliciting → spec_review ⇄ (revise) → spec_locked → estimated → awaiting_consent
   → implementing → validating ⇄ (repair ≤3) → preview_ready → kept | discarded
                                     ↘ failed(honest report)
```

`BuildSession` rows live in the AppDO (they are user state), with a token ledger per phase.
**One build implements at a time per user** [PROPOSED]; further requests queue — this enforces
"small chunks" structurally and keeps previews comprehensible.

### 6.2 The spec phase is cheap because previews are declarative

The Assistant (Sonnet) interviews, infers, and drafts a **SpecDoc** — a first-class artifact,
versioned, stored alongside the build:

> goal · exact behaviours (numbered, testable) · data shapes (draft EntityDefs) · view sketches ·
> grants required · acceptance checks (machine-checkable where possible) · explicit non-goals ·
> chunking proposal if the spec exceeds size heuristics

The trick that makes "lots of cheap, basic previews" real: **mockups are library ViewDefs with
sample data**, rendered instantly by the shell's ordinary view renderer. No image generation, no
build step — a "preview" during spec is the same declarative machinery the final product uses,
showing fake rows. Iterating on a mockup is editing JSON. Near-zero marginal cost, exactly as the
design demands.

The SpecDoc then does triple duty: it is the Builder's prompt, the validation checklist, and the
skeleton of the plain-language "what I built" explanation.

### 6.3 Estimation and the consent gate

The estimator (control-plane service) prices the locked spec: priors per artifact type (entity,
library view, custom view, automation) × spec size, blended with historical actuals from the
metering ledger (it gets better as the platform runs). Output: a range with confidence, shown at
the gate. Actuals are billed regardless of keep/discard (per design); the estimator's job is
honesty, not warranty. A hard per-build token ceiling (derived from the estimate × safety factor)
backstops runaway sessions.

### 6.4 The implementation pipeline (Workflow + Sandbox) [DECIDED]

A **Cloudflare Workflow** instance per build gives durability, retries, and human-in-the-loop
pauses (`waitForEvent` at the consent gate and at keep/discard, with generous timeouts — days —
then auto-discard with artifacts retained):

1. **Prepare** — boot a Sandbox container with the build workspace: manifest SDK + types, the
   view-SDK, the SpecDoc, relevant Interface Cards, and skill/template code if the build extends
   one.
2. **Generate** — an **Anthropic Agent SDK session** (Opus-class) inside the container works the
   spec: writes the manifest diff, custom view code (ordinary React against `@quarters/view-sdk`),
   formula expressions, and **unit tests for its own logic** (formula/behaviour tests derived from
   the SpecDoc's acceptance checks). This mirrors the founder's own Claude Code practice — real
   filesystem, real typechecker, real test runner.
3. **Validate** (hard gates, in-container): manifest schema validation → **grant lint** (code may
   not reference capabilities the manifest doesn't declare) → typecheck → unit tests → headless
   render smoke test (jsdom-render the view against sample data; crashes fail the build) →
   bundle (esbuild), content-hash, upload to R2.
4. **Check** — a *separate* checker pass (different prompt, Sonnet + thinking) reviews diff vs
   SpecDoc and writes the plain-language explanation + explicit uncertainty flags. Honest,
   partial-by-design correctness validation, per design.md.
5. **Stage** — install the manifest into the AppDO as `draft`; notify `preview_ready`.
6. **Decide** — keep: activate; if the block is autonomous/costly, the consent gate arms it.
   Discard: tombstone the draft; artifacts retained 30 days.

Validation failures loop back to the session for bounded repair (≤3); then `failed` with an honest
report: what was attempted, what failed, tokens spent, options (retry with guidance / abandon).

**[CONTINGENT]** Cloudflare Sandboxes/Containers are the youngest dependency in the stack. Because
the Workflow orchestrates and the session is ordinary Agent SDK code, the container substrate is
swappable (e.g. Fly machines) without touching the pipeline's shape. Re-validate maturity at build
time.

### 6.5 Preview semantics [PROPOSED]

Previews run against **live data, read-only**: the bridge (custom views) and the engine (library
views) reject mutations in preview mode with a friendly toast. Automations preview as a
**dry-run**: the trigger/condition/mapping executes against recent real events with outbound sends
stubbed, showing "would have replied to these 3 messages, like this." The dry-run machinery doubles
as the debugging story for armed automations later ("test this rule").

---

## 7. Events, automations, and background execution

### 7.1 Event flow — one path, at-least-once, deduped

`Provider webhook → ingress Worker (verify signature, normalize, resolve accountId) → Queue →
consumer → AppDO.deliver(event)`. Always through the queue [PROPOSED]: one delivery path, fast
provider ACKs, buffering under burst, retries + DLQ for poison events. The AppDO dedupes on
`(source, event_id)`. Schedules do not use the queue at all: each AppDO keeps a `schedules` table
(automation, cron, user TZ, next_at) and sets its **alarm** to `min(next_at)` — wake, run due
work, recompute, re-arm. DST-safe next-run computation in user timezone; a vetted cron library,
golden-tested.

Data events are emitted by the engine post-commit and matched against installed triggers in-DO.

### 7.2 Automation execution

Runs happen inside the AppDO (they are small by construction — declarative steps): evaluate
condition (QF) → execute steps through the same mediated interfaces as everything else. Each run
writes a **run-ledger** row: trigger, condition result, per-step inputs/outputs/errors, tokens and
credits if llm steps ran, duration. The ledger powers: the block inspector ("what has this thing
done"), spend attribution, push-notification content ("I auto-replied to 5 messages"), debugging,
and ops. Retention mirrors history (90 days hot, archived to R2).

**Cascade control.** At install time, the Kernel builds the static graph (automation → tool →
data-write → data-trigger edges are all declared in manifests) and rejects or warns on cycles. At
runtime, every event chain carries a depth counter (cap ~8) and automations never re-fire on rows
written by their own chain (actor tagging makes this trivial).

**Idempotency for the real world.** Webhook redelivery + queue retries are at-least-once, so:
event dedup (above), plus per-step `idempotency` records keyed by `(automation, event, step)`
guarding outbound sends. The holiday auto-reply never double-sends.

**Failure policy** (best-effort, per design): step retry per `onError`; repeated failures flip the
block to `paused_error` and notify — never silent, never enterprise-SLA theatre.

### 7.3 Notifications

Web push (VAPID), subscriptions stored per device in the AppDO. Only two sources may notify: an
automation step (`notify` grant, consented) and the Assistant (`notify.user` for genuinely
proactive moments, conservative by default). Every push carries block attribution and deep-links
to the block inspector — "every push traces back to a block you can inspect or mute."

---

## 8. Consent, budgets, metering, billing

### 8.1 The gate and the armed registry

Arming anything with `background` behaviour or per-event/ongoing cost passes the consent renderer
(see *The manifest system*). The AppDO keeps the armed set indexed; the blocks-manager surface
shows armed state + month-to-date cost per block (from the metering ledger) — see it, understand
it, change or kill it.

### 8.2 The Meter — one gate in front of every LLM call

All Anthropic traffic from every plane flows through the metering wrapper + AI Gateway:

- **Pre-flight:** check per-block budget, app-wide ceiling, and account credit balance; deny →
  block flips to `paused_budget` + notification (or, mid-chat, the Assistant says so inline).
- **Settle:** record actuals (input/output/cache tokens × model rate × margin multiplier →
  credits) attributed to `(account, block, purpose, run)`.

Checks are advisory-before/settle-after — a single call can overshoot slightly; per-call max-token
caps bound the error. No pre-authorization holds in v1 [PROPOSED]: ceilings + pause + caps give
bill-shock protection without hold/release complexity. Thresholds: warn at 80% (push), pause at
100% ("a hard stop, never a surprise bill").

### 8.3 Credits and billing

Control-plane D1 holds a double-entry credits ledger (purchases +, spend −; the metering rows are
the spend side). Stripe for purchase and top-up; paid-from-the-outset means account activation
requires a live subscription/credit purchase before the shell will open the app. Per-model credit
multipliers are pricing config, not architecture. Non-LLM provider fees (e.g. WhatsApp template
messages) flow through the same ledger tagged `provider_fee`.

---

## 9. Frontend architecture — one shell, many apps

### 9.1 One shared shell [PROPOSED — answers design.md's open question]

"Jack's App" is **one TanStack Start codebase + Jack's manifests + Jack's data** — never per-user
shell code. Per-user *custom views* are the only per-user code, and they load as sandboxed
artifacts. This makes shell updates instant for everyone and confines the update-propagation
problem to block templates (where provenance tracking already gives us the hook).

The Start app (deployed on Workers with static assets) serves: marketing/auth routes, and
`/app/$username/*` — the auth-gated PWA shell. A dynamic `manifest.webmanifest` per user (name
"Jack's App", theme, icons generated at onboarding) makes the install feel personal. Service
worker: precache shell, stale-while-revalidate for view data, push subscription.

### 9.2 Pages and the auto-flow

`PageDef → CSS grid`: compact = 1 column-unit, medium = 2, full = row-spanning; container queries;
single column on mobile. Drag-to-reorder mutates the PageDef. Chat is a persistent surface (drawer
on mobile, panel on desktop) — never more than a tap away, per design. Navigation renders the
PageDef list; conversationally-created pages simply appear.

### 9.3 Data layer in the client

TanStack Query, keys = `[entityRef, QuerySpec]`. Two sockets [PROPOSED]: `/ws/chat` (AgentDO —
conversation) and `/ws/app` (AppDO — `data_changed {entityRefs}` invalidations, run/notice events).
Mutations are optimistic with `_v`-based conflict rejection → refetch + gentle merge prompt (rare
for a single human). Offline = cached reads + a banner; **no offline mutation queue in v1**
[PROPOSED] — complexity that this audience's usage patterns don't justify yet.

### 9.4 Library views (the 80%)

A versioned registry of first-party components: table, list, cards, kanban, calendar, chart,
form, metric, message-list, markdown, memory-cards, blocks-manager, spend, run-inspector.
Bindings resolve through the query hooks; tool calls through mutation hooks. Options (columns,
grouping, empty-state text) come from `ViewDef.options`. These are trusted code and render
in-context — fast, consistent, themed.

### 9.5 Custom views (the 20%): sandboxed iframe + capability bridge [PROPOSED]

The Figma-plugin pattern, because it gives *browser-enforced* isolation while letting the Builder
generate ordinary React:

- Bundles are content-hash-addressed in R2, served from a **separate origin**
  (`views.<domain>/v/<hash>`) with CSP `default-src 'none'; script-src 'self'; style-src 'self'
  'unsafe-inline'` — **no network access at all**. All data flows through the bridge.
- The **bridge** is a postMessage RPC channel. The shell mints a short-lived, view-scoped token;
  every bridge call lands on the AppDO which enforces the view's declared grants **server-side**
  (the client-side bridge is convenience; the DO is the enforcement). Surface: `data.query/mutate`
  (scoped), `tools.call` (declared only), `ui.toast/confirm/navigateRequest`, `context`
  (theme tokens, size hints, preview/live mode), auto-height via ResizeObserver.
- `@quarters/view-sdk` (versioned, pinned per artifact) ships React hooks + a component kit that
  consumes the shell's design tokens (CSS variables injected at mount), so generated views look
  native. Generation target = "normal React + this SDK" — mainstream, reliable, reviewable.

---

## 10. Integrations layer

### 10.1 The module pattern

Each integration is first-party code in `packages/integrations/<provider>` implementing one
interface: OAuth config → `connect`; webhook `verify/parse → NormalizedEvent[]`; `sync`
(backfill + incremental cursors); `tools` (ToolDef impls); `triggers` catalogue; `normalize`
(→ core upserts, and/or integration-owned entities). Installing an integration instantiates its
builtin block manifest; the module code is trusted platform code — users never build Connections
(the one hard line).

### 10.2 Token custody

OAuth dances run through the control plane (global redirect URIs); tokens are handed to the AppDO
and stored envelope-encrypted (per-account data key, wrapped by a master key in Worker secrets;
rotate master → rewrap). Refresh is serialized by the DO (no concurrent-refresh races).
**Secrets never enter LLM context**: tools reference a `ConnectionRef`; the engine injects
credentials server-side at call time. Connection state machine: `active → needs_reauth → error`,
surfaced in the blocks manager and via notification when action is needed.

### 10.3 Provider notes (the committed catalogue)

- **Google Workspace.** Gmail: `watch` push + `history.list` incremental with poll fallback;
  send-as respected. Calendar: sync tokens. Drive: changes feed, metadata only — content fetched
  on demand and cached to R2 by explicit use, not bulk-copied. Emails → Messages, calendars →
  Events, Drive → Files.
- **WhatsApp Business.** Embedded Signup (heavy onboarding is acknowledged product reality, not an
  architecture problem). Inbound webhook → Messages with `meta` extras (delivery receipts). The
  send tool enforces the **24-hour session window** statefully — inside: free-form; outside:
  approved template or a clear refusal. Session-window state per counterparty lives in the
  integration's entity space.
- **Accounting (Xero/QuickBooks).** OAuth + webhooks + delta polling fallback; contacts → People;
  invoices/expenses as integration-owned entities (see *canonical core* clarification).

Per-connection rate budgeting (token-bucket persisted in the AppDO) honours provider quotas and
429s with backoff — a platform library, not per-integration improvisation.

---

## 11. Control plane

- **Auth [PROPOSED]: Better Auth** on control-plane D1. Passkeys/WebAuthn pushed as primary,
  TOTP as second factor, email+password with strong policy as fallback; MFA required (per design).
  Turnstile on auth endpoints; device list + revoke. Sessions: httpOnly cookies at the shell;
  short-lived signed tokens authorize websocket/RPC to the user's DOs; `username → accountId` in
  KV. (Alternative if we'd rather buy than run: Clerk — costs money and moves identity data
  off-platform; default is Better Auth.)
- **Accounts & billing:** Stripe integration, credits ledger (see *Consent, budgets, metering*),
  plan config, low-balance notifications.
- **Library service:** SkillDefs, library-component registry versions, manifest JSON-schema
  versions. Versioned; consumed by AgentDOs with epoch caching.
- **Harvesting pipeline:** an ops queue of interesting generated blocks (opt-in telemetry:
  kept + actively used + novel manifest shapes), a redaction pass (strip literals/PII by rule,
  then **mandatory human review** — manifests can embed personal strings in prompts and labels),
  then lift → SkillDef draft → curate → publish. Structure only, never personal data, per design.
- **Admin/ops console:** per-user health (DO storage size, error rates, spend anomalies),
  connection failures, build-failure triage (SpecDoc + validation report visible). **No browsing
  of user data by default** — break-glass access with audit trail.

---

## 12. Security model — the boundaries, enumerated

| Boundary | Mechanism |
|---|---|
| Tenant walls | One DO pair + one R2 prefix per account; control-plane rows keyed by account; DO ids from immutable accountId. No shared-table `WHERE` walls anywhere in the data plane. |
| Generated view code | Separate origin + CSP (no network, no top-nav) + capability bridge with **server-side** grant enforcement; SDK pinned; artifacts immutable (content-hashed). |
| Generated server code | [RESERVED] Workers for Platforms dispatch namespace + custom limits + outbound-worker egress mediation. Does not exist in v1. |
| Formula language | No I/O, whitelisted functions, step/time bounds, versioned grammar. |
| Prompt injection | Provenance-tagged untrusted content; effects-tiered tools (`outbound` needs live user ask or armed consent); automation llm steps get only declared tools; consent gate on all standing behaviour. |
| Secrets | Envelope-encrypted at rest in the AppDO; decrypted only inside integration code paths; never in LLM context; master-key rotation supported. |
| Inter-plane calls | Service bindings with signed caller context; user-facing tokens verified at the edge; DOs never trust client-supplied identity. |
| Auth | MFA-required accounts, passkeys-first, Turnstile, device revocation (see *Control plane*). |
| Abuse/runaway | Per-account LLM concurrency caps, per-call token caps, budget auto-pause, queue DLQs, automation cascade caps. |

---

## 13. Data integrity & lifecycle (cross-cutting summary)

The guarantee stack is described in *The data engine*; lifecycle policies that complete it:

- **Soft-delete everywhere** (rows via history, blocks via tombstone+snapshot, builds via
  retained artifacts), each with an explicit restore window.
- **Account exit:** one-click full export (XLSX + JSONL + manifests + memory); account deletion
  purges DOs + R2 prefix and tombstones control-plane rows after a cooling-off period.
- **Core-schema evolution (design.md risk #6):** canonical-core schema is versioned platform-wide.
  Engine releases carry ordered, reversible migration steps; each AppDO migrates **lazily on first
  wake** after deploy (snapshot-first, per the integrity stack) and a background sweep (queue over
  the account directory) converges stragglers. Discipline: expand → migrate → contract; engine
  version N must read schema N−1 during the rollout window; per-user failure isolates to that user
  and pages ops, never blocks the fleet. Manifest schemas evolve the same way (`manifestVersion`,
  lifted forward on read, N−1 supported).

---

## 14. Observability, testing, and the eval harness

- **Correlation everywhere:** every log line and ledger row carries
  `{accountId, blockId?, runId?, buildId?, sessionId?}`. The run ledger doubles as the user-facing
  activity trace and the ops-facing execution trace — one artifact, two renderings.
- **Metrics:** Workers Analytics Engine counters (tokens by purpose, automation runs, ws sessions,
  queue depth, build outcomes); error capture in the shell (Sentry or similar); alerting on spend
  anomalies and DLQ growth.
- **Engine test regime (the rock-solid core earns its name here):** property tests on the formula
  evaluator; migration **round-trip proofs** (apply → revert → byte-compare) in CI; query-compiler
  goldens; a capability-enforcement matrix (every caller kind × every grant shape).
- **The eval harness is first-class CI** — this is where design.md's "vast share of product
  effort" gets its engineering home. `packages/agents` holds versioned prompts/flows AND their
  eval suites: elicitation scenarios (synthetic-user transcripts → expected SpecDoc properties),
  builder goldens (locked spec → artifact must pass its own validation stack), interpretation
  regressions authored by the founder from real cases. Prompt changes run the suite; regressions
  block deploy. The founder's craft becomes a tested artifact, not tribal knowledge.
- **Environments:** local (wrangler/miniflare, DO SQLite works locally), staging, prod; seeded
  demo users for E2E (Playwright) against the real topology.

---

## 15. Repo & stack summary

pnpm + TypeScript monorepo:

```
apps/
  shell/            TanStack Start (marketing, auth UI, the PWA shell) — deploys to Workers
  api/              control-plane Worker (auth, billing, library, admin)
  user-runtime/     Worker exporting AppDO + AgentDO classes
  ingress/          webhook Worker + queue consumers
  builder/          Workflow definitions + Sandbox session harness
packages/
  manifest/         zod schemas, manifestVersion migrations, validators (shared everywhere)
  engine/           data engine, QF evaluator, query compiler, automation runtime — PURE TS,
                    no Cloudflare imports; DOs are thin adapters. This is the tested core.
  view-sdk/         @quarters/view-sdk — hooks, component kit, bridge client (versioned artifact)
  views-library/    first-party library view components
  agents/           system prompts, elicitation flows, builder prompts + EVAL SUITES
  integrations/     google/, whatsapp/, xero/ … (the module pattern)
  shared/           ids (ULID), errors, wire types
infra/              wrangler configs per app/env, control-plane D1 migrations
```

Key externals: Cloudflare (Workers, DO+SQLite, Workflows, Sandbox/Containers, Queues, R2, KV, D1
control-plane, AI Gateway, Analytics Engine) · Anthropic (Messages API + prompt caching + Batch
API; Agent SDK in the Builder) · TanStack (Start, Router, Query) · zod · Better Auth · Stripe ·
esbuild (in-sandbox bundling) · a cron lib and an XLSX lib (chosen at implementation).

---

## 16. Forward-compatibility notes [RESERVED — designed-for, not built]

- **Inter-app sharing (design.md §15).** The actor model makes this a natural extension: a grant
  whose target is another *account's* block interface, brokered by the control plane, executed as
  DO-to-DO RPC with the same CallerContext machinery. Nothing in v1 assumes single-app-ness beyond
  the absence of that grant kind.
- **Block-update propagation (design.md §10).** Every install records `origin` (skill id, version,
  params). Propagation later = manifest diff between template versions, re-parameterized, applied
  through the same migration + consent machinery as any edit. Harvest tooling already produces the
  diffable artifacts.
- **Custom server modules.** The `impl: {kind:'module'}` seam on ToolDef routes to Workers for
  Platforms (dispatch namespace, custom limits, outbound-worker egress mediation) when a real need
  arrives that formulas + declarative steps + custom views can't express.
- **MCP alignment.** Block interfaces (tools with JSON-Schema params + descriptions) are
  shape-compatible with MCP. We do not adopt the wire protocol internally, but if we ever want
  external MCP servers as a class of integration, Interface Cards ↔ MCP tool lists is a small
  translation, not a rework.

---

## 17. Build order (sequencing the full system — not an MVP redesign)

Each phase ships the *real* abstraction; nothing is throwaway scaffolding.

1. **Walking skeleton.** Monorepo; control-plane auth (Better Auth + MFA); shell with one
   hardcoded page; AppDO with core entities + QuerySpec + history; AgentDO streaming a Sonnet
   chat with `data.query/mutate` tools. The full nerve path, end to end.
2. **Kernel.** Manifest registry + validation; library views (table/list/cards/form/markdown);
   PageDefs + auto-flow + drag-reorder; formula fields + rollups; export; the six core builtin
   blocks; starter Home.
3. **Assistant v1.** Context assembly + prompt caching; Interface Cards; Memory (sections, write +
   surface, Memory view); skills index + template instantiation; onboarding flow; pages/blocks
   tools.
4. **Autonomy.** Google integration (Gmail→Messages, Calendar→Events); ingress + queues + dedup;
   declarative automations + alarms + run ledger; consent renderer + gate; metering + budgets +
   auto-pause; push notifications; spend surface.
5. **The Builder.** Spec flow with ViewDef mockups; estimator; Workflow + Sandbox pipeline;
   validation stack + checker; custom views (bridge, view-sdk, views origin); preview/keep/discard;
   CSV/Excel import → schema inference → Data + starter views.
6. **Full catalogue & hardening.** WhatsApp Business + accounting integrations; batch-API
   scheduled runs; harvest tooling; core-migration sweep machinery; eval-harness maturity; admin
   console.

---

## 18. Decision log

**Confirmed with the founder (2026-07-07):**

| Decision | Choice |
|---|---|
| Per-user store | SQLite-backed Durable Objects (not D1-per-user) |
| Builder substrate | Agent SDK in Cloudflare Sandbox, orchestrated by Cloudflare Workflows |

**My calls, flagged for veto [PROPOSED]:**

| Decision | Choice | Chief alternative |
|---|---|---|
| Custom-view isolation | Sandboxed iframe + capability bridge, separate origin | In-context with static analysis (weaker guarantees) |
| Shell model | One shared shell; per-user = manifests + data + view artifacts only | Per-user built shells (heavy, slow updates) |
| Expression language | One Excel-flavored formula language (QF) everywhere | CEL (less user/LLM-native) |
| Ingress path | Always-through-Queue with in-DO dedup | Direct DO call with queue fallback (two paths) |
| Preview semantics | Read-only live data; automations dry-run with stubbed sends | Staged writable copies (complexity) |
| Client transport | Two websockets (chat / app events) | Multiplex through AgentDO |
| Offline | Cached reads only, no offline mutations in v1 | Offline mutation queue |
| Auth | Better Auth (passkeys-first, TOTP), self-hosted on D1 | Clerk (bought, off-platform identity) |
| Memory physicality | Sections-as-rows in AppDO, composed to markdown | Literal single markdown blob (no per-section history) |
| Accounting data | Integration-owned Tier-2 entities; only contacts normalize to core | Force invoices into core Messages/Files |
| Build concurrency | One implementing build per user; others queue | Parallel builds |
| Metering | Ceilings + caps + pause; no pre-auth holds | Hold/settle escrow |
| System surfaces | Built as platform blocks from our own primitives | Bespoke shell screens |

**Open items (genuinely remaining):**
1. Pricing specifics: credit denomination, multipliers, subscription-vs-prepaid mix (design.md
   leaves this open too).
2. Sandbox/Containers maturity re-check at Builder build time (fallback named in *The Builder*).
3. QF implementation base: permissive OSS formula engine vs hand-rolled parser (bounded either way).
4. Icon/branding generation pipeline for the per-user PWA (small, deferred).
5. WhatsApp template-message catalogue strategy (product decision at integration time).

---

## Appendix — traceability to design.md

**§17 open questions → answers here:**

| design.md open question | Resolved by |
|---|---|
| Sandboxed runtime for generated View code | *Custom views: sandboxed iframe + capability bridge* |
| Shared shell vs per-user code | *One shared shell* |
| Where Memory lives | *Memory mechanics* (AppDO, sections-as-rows) |
| Background triggers / cron / queues | *Events, automations, background execution* (ingress→Queue→AppDO; DO alarms) |
| Control-plane vs per-user split | *System topology*; *Control plane* |
| Block-update propagation | *Forward-compatibility* (origin provenance + manifest diffs) |

**§18 risks → mechanisms:**

| Risk | Mechanism |
|---|---|
| 1. Interpretation gap | Elicitation flows as versioned artifacts + the eval harness as CI; SpecDoc discipline |
| 2. Users can't validate correctness | Spec-first pipeline; ViewDef mockups; validation stack; independent checker pass; dry-run previews |
| 3. Identity across sources | Exact-match ingest only; ambiguity resolved conversationally (enforced by data model — no merge machinery exists) |
| 4. Autonomous outbound, no undo | Effects-tiered tools; consent gate; idempotency guards; run ledger visibility; cascade caps |
| 5. Mediated data access | AppDO as sole chokepoint; CallerContext grants; no raw SQL for any caller |
| 6. Core-schema evolution | Versioned reversible migrations, lazy per-DO + sweep, expand/migrate/contract discipline |
| 7. Build economics | Metering gate + estimator + per-build ceilings + one-build-at-a-time + batch/caching economics |
