# Quarters — Design Document

> **Status:** Living draft, in active co-design. This document captures *what* we are building and
> *why*, before we commit to *how*. Sections are marked **[LOCKED]** (validated together),
> **[TENTATIVE]** (recorded from the initial brief, not yet pressure-tested), or **[OPEN]** (a
> decision we still owe ourselves). Cross-references are by section *name* so numbering can change
> freely.
>
> Last updated: 2026-07-07

---

## 1. Thesis — why this exists [LOCKED]

Today, a developer (the founder) does bespoke work for small-business owners: **translating their
needs into Claude Code on top of a solid structure.** The needs have **enormous commonality**, but
each business differs in ways — sometimes small, sometimes large — that traditional software
paradigms can't economically absorb. So everyone reinvents the same wheels and pays a middleman.

**Quarters productizes that translation.** It captures the *commonality* in a platform (a set of
composable primitives plus a growing library of pre-built blocks), and makes the *per-user variation*
cheap and conversational — built on demand, by talking, instead of by hiring a developer.

## 2. Who it's for, the ambition, and our scope stance [LOCKED]

- **Users:** perpetually stressed small-business owners who **barely know what AI is.** Initial
  guinea pigs: the founder + 3 people he knows.
- **What it actually is.** Organising incoming messages, thoughts, and tasks is the obvious thing
  people notice first — but that badly undersells it. Quarters is a **full, bespoke management
  application in its own right — an "anything app," tailored exactly to one user.** If a user wants a
  page that converts his cost-management Excel spreadsheet into a proper UI — a real, complex
  internal tool — that is *in scope and achievable*. The only real ceiling is **how many tokens he's
  willing to spend to get there.** Anything a small business currently runs on a spreadsheet, a
  scattered pile of notes, or a bespoke internal tool is a candidate to live here, built by talking.
  It is not an assistant-with-plugins; it is **personal software**.
- **The core tension we design around:** these users will *never* arrange widgets on a canvas. So
  "the user builds their own app" is the **ceiling** (power that's available), while the **floor** —
  first use, zero effort — must be a genuinely useful app that already exists before they touch
  anything. Every design choice is judged against: *does this work for a stressed person who doesn't
  know what AI is?*
- **Scope stance.** This document designs the **complete, genuinely valuable system** — not a
  minimal slice. Designing an MVP only ever designs an MVP: the genuinely hard problems a system like
  this faces never have to meet reality. We make them meet reality now, on paper, so the design is
  logically tight before any implementation choices are made.

## 3. Core product model [LOCKED]

- Each onboarded user gets a **personal, installable PWA** — "Jack's App" — reached at
  `<domain>/app/<username>`, branded and configured to them.
- **The app is composed of Pages, which are arrangements of Views.** There is no fixed home screen —
  the home is simply whichever **Page** the user has designated. The page/view system isn't *a*
  feature of the app; it **is** the app.
- **Chat is a universal, always-reachable surface** — not necessarily the home, but never more than
  a tap away. It is both how you *ask things* and how you *build things*.
- **Building is conversational-only.** No visual builder. First run greets the user with "What would
  you like help with?" and everything grows from conversation. (They can re-arrange existing things,
  but creation/change happens by asking.)
  - Example request: *"Auto-reply to all my WhatsApp messages that I'm on holiday, except if Steve
    Jones messages."* The assistant's flow: check what's installed → if no WhatsApp integration,
    install it and sign the user in → is there an existing block that does this? If yes,
    use/configure it; if no, build it.
    > ⚠️ **Reality-check (see *Integrations catalogue*):** this exact example
    > assumes personal-WhatsApp access, which WhatsApp does **not** permit. It works only on a
    > *business* WhatsApp number, or re-cast onto email. The *flow* it illustrates is still exactly
    > right — only the channel needs adjusting.

## 4. The object model — the spine [LOCKED]

Two layers. **Users manage Blocks; the engine composes Primitives.** This is what lets the system be
*flexible* (compose anything) while staying *simple* (the user only ever sees named, manageable
things).

### 4.1 Primitives (the machinery; cleanly typed; addressable interfaces)

| Primitive | What it is |
|---|---|
| **Connection** | Auth to an external service (WhatsApp, Google Workspace). |
| **Data** | A typed store (todos, cached messages, notes, state like "I'm on holiday"). |
| **Tool** | A callable action (`addTodo`, `sendWhatsApp`, `markComplete`). |
| **Trigger** | An event source (`whatsapp.messageReceived`, `schedule.daily`, `todo.completed`). |
| **Automation** | A rule: **trigger → conditions → tool calls**. |
| **View** | A render surface bound to data/tools. |

Primitives expose **stable, addressable interfaces**, so any block can consume another block's
primitives. That is the whole basis of interoperability.

### 4.2 Blocks (what the user manages)

A **Block is a named bundle of primitives.** The user never thinks in primitives; they see and manage
blocks. Every block is **conversationally created but concrete: named, listed, inspectable, editable,
deletable.** That legibility is a hard requirement.

Examples:
- **Todo list** = Data + View + Tools(add/complete)
- **WhatsApp** = Connection + Data + Tools + Trigger + View
- **"Reply I'm on holiday except Steve"** = a block that is mostly one Automation
- **"Turn every incoming WhatsApp into a todo"** = an Automation block wiring
  `WhatsApp.messageReceived` → `Todo.add`. (The "is it a view or an integration?" question dissolves
  — it's an automation referencing two other blocks' interfaces.)

### 4.3 Skills

A **Skill = a reusable, parameterizable template for a block** (or for a block's View/Automation).
When the user asks for something, the assistant prefers **matching an existing skill** before
generating anything new. This is where the "Claude has skills" analogy lands.

### 4.4 Data — the canonical core and block-defined data [LOCKED]

Data comes in **two tiers**.

**Tier 1 — the canonical core (built-in, shared by every app).** A small set of shared entities ships
as platform-provided **Data primitives**, each with default blocks/views: **People/Contacts, Tasks,
Notes, Events, Files, Messages.** Everything references these — one shared Task list, one calendar
of Events, one People directory. **People/Contacts are populated from the connected apps themselves**;
the platform does *not* promise a magical cross-source identity-merge engine. Where the same person
plausibly appears in several sources (an email address, a phone number), the **Assistant resolves the
ambiguity conversationally at the point of action** ("you have three Steves — which one?") rather than
auto-merging. This keeps the coherence benefit without over-promising the hard part. The shared core
is what makes the app coherent out of the box (it reconciles with the object model as *primitives we
provide* rather than ones a user's block declares — no new privileged layer).

**Integrations normalise into the core.** Connections feed the canonical entities: emails and
business-WhatsApp messages → **Messages** (each linked to a **Person**); calendars → **Events**;
Drive → **Files**. So a View like "today's messages" or an Automation like "turn each incoming message
into a Task" works **uniformly across channels** — block logic never cares whether something arrived
by email or WhatsApp.
- *Refinement:* the canonical entity holds the **common** fields; channel-specific extras (email
  threading/cc, WhatsApp delivery receipts, …) live in a **source-specific metadata extension** so
  nothing is lost to normalisation.

**Tier 2 — block-defined data (arbitrary, on top).** Any block declares its own typed schema —
tables, fields, relations, and **formula/computed fields** (spreadsheet-style, engine-evaluated) —
and may **link to core entities**. This is what lets one block model an entire cost spreadsheet.

**Ownership & interfaces.** A block **owns** its data and exposes it only through its interface
(Tools/Views). Other blocks read/write **through that interface, never by reaching into tables
directly.** This is what keeps the data-safety floor (see *Autonomy, trust & consent* — versioning,
export, reversible migrations) enforceable in one place.

**Import.** Excel/CSV → inferred schema → Data + starter Views is a first-class capability (the
literal on-ramp for "turn my spreadsheet into an app").

**Storage.** Physically, one D1 database per user (see *Infrastructure sketch*) — but that is a
*how*. The *what* is the two-tier model above.

### 4.5 Pages & layout [LOCKED]

- **A Page is an ordered list of View instances.** One page is **Home**. The user's set of pages *is*
  their app; navigation runs across them, and conversationally-created pages simply appear in the nav.
- **Size-hinted auto-flow.** Each view carries a **size hint — compact / medium / full-width** — and
  the page flows them **responsively** (e.g. a full-width table, then a row of compact cards;
  everything stacks on mobile). No manual breakpoints; the layout cannot break responsively.
- **Conversational control.** Rearranging and re-sizing happen by talking ("put invoices above
  tasks", "make invoices full-width") or light **drag-to-reorder** — never a freeform canvas.
- **Placement.** When the assistant builds a view, it asks or infers *which* page it lands on.
- **Complexity lives inside views, not pages.** Rich internal layout (a cost dashboard's table +
  summary-card row) is encapsulated within a *single generated view*; the page only ever flows
  view-sized tiles. This keeps page layout simple without capping the anything-app ambition.

## 5. How new blocks come to exist [LOCKED]

- **Declarative-first, roughly 80/20.** A block is *mostly a declaration* (which primitives, which
  data schema, which view component, which automation rule) that a fixed, trusted **engine**
  interprets — drawing on a rich, growing library of components and automation patterns we build and
  maintain.
- **Code generation is a first-class ~20% path, not a rare escape hatch.** The real value is in
  new/custom things. Because the primitives already provide data, tools, triggers, and inter-block
  wiring, most generation is *"just build a custom View"* over things that are already connected — a
  much smaller, safer surface than "generate an app."
- **A single block can be a substantial application, not a widget.** The 80/20 is about *how often*
  code generation is needed — not how *big* it is when it is. Converting a cost-management spreadsheet
  into a proper UI is one block: a rich user-defined Data schema, several Views, Tools, and possibly
  an import step. So a code-gen request can be large and token-heavy — which is fine, because it is
  priced through (see *Business model*).
- **The one hard line:** the *only* primitive a user can't conjure is a **Connection** (OAuth to a
  brand-new external service — that stays *our* job). Everything else can be generated and composed.

**[OPEN → deferred to "how"]** The runtime must safely execute per-user *generated View code* — a
sandboxed rendering model, to be designed later.

## 6. The agent runtime [LOCKED]

The brain that operates the whole model. (Model choice, streaming, and where it physically runs are
deferred as *how* — see *Infrastructure sketch*.)

**Two-tier agent** (this is "Claude Code behind the scenes," made precise):
- **The Assistant** — the always-on conversational brain. Fast, cheap, ever-present. It *operates*
  (answers, queries data, calls tools, acts) and *orchestrates*. It decides when a request needs
  building.
- **The Builder** — a heavier, Claude-Code-style process invoked *only* when new or changed
  capability is needed. Slow and token-heavy — which is why its invocation is exactly what trips the
  **cost consent gate** (see *Autonomy, trust & consent*). Building costs money; operating is cheap.

**Two loops:**
- **Operate:** ask → the Assistant uses tools (query canonical Data + other blocks' interfaces +
  integration tools) → responds or acts. A one-off action the user *explicitly asks for in chat*
  ("send this now") is consented **by the asking**; only **standing/background** behaviour needs the
  consent gate.
- **Build:** request needs capability → check installed blocks → match a skill or existing block → if
  match, configure/install. If not, enter the **two-phase build** below.

**The two-phase build — spec first, then implement.** A hard-won principle from the founder's AI-dev
experience: *if the spec is right, things very rarely go wrong.* So token spend is deliberately
**back-loaded**, and the UX front-loads getting the spec exact:

1. **Spec phase (token-light).** The Assistant elicits and interprets (this is where risk #1's
   mitigation lives), showing **lots of cheap, basic previews/mockups** to converge on an **extremely
   exact specification** *before any real building*. Near-all iteration happens here, cheaply. The
   system **encourages and somewhat enforces building in small chunks** — not too much at once —
   because small exact specs rarely fail and are cheap to redo.
2. **Cost consent gate.** Only once the spec is confirmed does the expensive part begin, so the gate's
   estimate covers the *implementation*, against a spec the user has already shaped.
3. **Implementation phase (token-heavy).** The Builder generates from the locked spec, then shows the
   **working result as a final preview → keep/discard.** Because the spec was made exact cheaply,
   misses are rare — but the **user pays for tokens spent either way** (see *Business model*); the
   defence against waste is the exact spec, not a refund.

Kept blocks are fully editable/deletable like any other.

**Context assembly** (each turn, the Assistant sees): **Memory** (whole while small, sectioned as it
grows), the **catalogue of installed blocks + their interfaces** (so it knows what it can compose),
and the **skills library** (to match before generating). It does **not** hold all Data in context —
it **queries Data via tools** on demand.

**Two capabilities carry disproportionate weight (and effort).** Both are deliberately-engineered,
experience-derived prompt/flow designs authored from the founder's own practice — not incidental
features:
- **Requirement elicitation & interpretation (the Assistant).** The founder's real value-add is
  *interpreting* users who can't articulate what they want. The Assistant must replicate this —
  interviewing, inferring, confirming — rather than assuming a clean spec arrives. It can never be
  fully equivalent to a human who knows the person, but the gap can be **massively reduced** by prompt
  and flow design, and **a vast share of product effort lives here.**
- **Correctness validation (the Builder).** Because non-technical users can't verify a complex build,
  the Builder must — *to a degree, and only a degree* — validate its own output: self-checks, a
  plain-language explanation of what it did, and honest flagging of uncertainty. Partial by nature,
  but essential to make "preview → keep" trustworthy.

## 7. Autonomy, trust & consent [LOCKED]

The app **does act on its own** (the "trusted autonomous assistant" posture) — but gated by
disclosure, not by per-action confirmation.

- **Autonomy-by-consent:** whenever the user sets up something that **(a)** runs in the background /
  acts without asking each time, or **(b)** incurs ongoing or per-event cost, activation passes
  through a **standard, reusable disclosure-and-consent gate**: a plain-language "here's what this
  will do on its own" warning **+** a rough cost estimate (e.g. `~£0.005 per item`). The user consents
  **once, at setup**, then it runs free.
- **The consent gate is a platform surface, not bespoke per block.** This is only possible because
  blocks are largely declarative: the platform inspects a block's **manifest** (which
  tools/integrations it uses, whether it runs in the background, its cost profile) and
  **auto-generates an honest disclosure.** Generated-code slices are the part we can inspect least, so
  their disclosures are the "rough" ones — which is acceptable.
- **The management surface ("things I've set up") must show which blocks are *armed* and what each is
  *costing*.** Legibility + consent meet here: see it, understand its risk and cost, change or kill
  it.
- **Governing philosophy:** this is a **thin, best-effort layer — no enterprise-grade guarantees.** It
  *will* do what the user asks. The deal is not safety-on-every-action; the deal is **transparency:
  never a surprise.**
- **The one guarantee — data integrity.** Best-effort applies to *logic and behaviour*, **not to
  data.** All user Data is **versioned, always exportable (Excel/CSV on demand), and never silently
  lost or corrupted**; schema changes made by generated blocks must be reversible against a
  recoverable snapshot, never destructive. The user's data is always theirs and always recoverable. So
  the worst case is *"a calculation looks wrong"* (visible, revertable) — never *"my business data
  vanished."* This split is what makes an anything-app safe to **rely on** without claiming
  enterprise-grade guarantees. (Side effect: always-exportable data is also an honest, non-lock-in
  promise — users can always leave with everything.)

## 8. Memory — the assistant's understanding of you [LOCKED]

**Memory is the assistant's durable understanding of the user — not operational records.**

- **Boundary with Data:** *Memory is fuzzy, narrative, and read by the **assistant** to understand
  you; Data is precise, typed, and read by **blocks/automations** to operate.* So "I'm planning to
  expand to a second van" → Memory; "on_holiday = true" (the flag the auto-reply automation checks) →
  Data. Transient/machine-read state is Data; who you are and how you work is Memory.
- **Shape:** a **single markdown file per user**, organised into **named sections** for retrieval —
  explicitly *not* a knowledge graph. A small set of predefined sections (*About me*, *My business*,
  *Key people*, *How I like to work / preferences*), plus freeform sections the assistant adds as it
  learns.
- **Editing — friendly, never raw markdown:** behind the scenes it is a markdown file; to the user it
  is a **Memory view** showing each section as a readable, editable card in plain language. They can
  rewrite or delete anything, anytime. A non-technical user never has to see a `##`.
- **Population — write + surface:** when the assistant learns something durable, it writes it to
  Memory *and tells the user* ("I've noted that you invoice on Fridays — tap to edit or remove"). Never
  silent (that would violate "never a surprise"); never a per-fact approval prompt (that would nag a
  busy person). Everything written stays editable and deletable.
- **Retrieval — deliberately simple:** while Memory is small, inject the **whole file** into context.
  As it grows past a context budget, retrieve by **relevant section** (header/keyword driven). **No
  embeddings** unless we prove we need them.

## 9. Business model [LOCKED]

- **Paid from the outset — no free tier, no trial.** A user must have a paid account before using the
  app; there is no free entry point. (Whether that is a base subscription, prepaid credits, or both is
  a pricing detail still to set.)
- **Usage-based credits:** we bill out **spent tokens with a multiplier** (a credits/tokens system).
- **The user pays for all tokens spent — including builds they discard.** Consistent with
  tool-not-product: no refunds for a build that missed. The defence against wasted spend is the
  **spec-first build journey** (see *The agent runtime*), which makes misses rare by getting the spec
  exact *cheaply* before implementation spend begins.
- Consequence: expensive generation is fine — it's priced through. But **spend must be legible and
  controllable** to someone who barely knows what AI is (ties directly to the consent gate in
  *Autonomy, trust & consent*).

## 10. The commons — how commonality is captured [LOCKED]

- **Private by default.** User-generated blocks belong to that user and are not shared.
- **Manual harvesting:** we periodically review what's been generated across users and hand-lift good
  *patterns* (structure/logic only — never personal data) into the shared library, so the next user
  with a similar need reuses instead of regenerating.
- **[OPEN → deferred]** "Block update propagation": pushing an improved library template back into
  already-installed private instances. Until that is designed, harvested improvements benefit *future*
  installs only.
- Direction of travel: this can evolve into a more automatic **curated commons**.

## 11. Onboarding & first run [LOCKED]

The floor must be useful *before the user touches anything*, yet these users won't sit through a setup
wizard. So:

- **A useful default exists the instant they arrive.** A **Home** page assembled from default
  **canonical-core views** (Tasks, Notes, today's Messages, Calendar). Never a blank screen — this
  literally satisfies "useful before they touch anything."
- **A warm, skippable invitation to tailor.** Alongside the default: *"Want me to make this yours?
  Tell me a bit about your work."* A **short** conversational exchange (2–4 questions, skippable at any
  point) that does double duty — it **seeds Memory** (*About me*, *My business*, *preferences*)
  **and** tailors the starter app (adds relevant views, offers to connect email). They are never
  blocked from value; only gently invited to personalise.
- **Integrations are offered by value, never as a gate.** "Connect your email and I can start sorting
  your messages" — an invitation in front of a benefit, never a wall in front of the app.
- **Nothing from onboarding is special.** The starter Home and its views are ordinary editable blocks;
  the user changes or bins them by talking, exactly like anything built later.
- **Default views handle the empty state gracefully.** On a fresh app with nothing connected, a view
  like "today's Messages" shows a helpful prompt ("connect your email to fill this in"), never a blank
  box — the floor still *looks* alive before any integration exists.

## 12. Proactive & background execution [LOCKED]

- **Automations and scheduled work run server-side, independent of the app.** The app being closed
  changes nothing — triggers (integration webhooks, schedules, data events) fire in the background.
  The holiday auto-reply must work at 2am with the phone in a drawer. *(Cron / queues /
  durable-objects = deferred "how" — see* Infrastructure sketch*.)*
- **Proactive curation = scheduled autonomous Assistant runs.** An overnight triage that reads new
  Messages and prepares a "Today" surface or brief is just an *armed, consented block on a schedule* —
  nothing new conceptually.
- **Push notifications (web push):** the app reaches out proactively ("3 things need you today", "I
  auto-replied to 5 messages while you were away"). Conservative by default, user-tunable, and **every
  push traces back to a block the user can inspect or mute.**
- **Best-effort execution, guaranteed data:** transient failures may retry; no enterprise SLA (per
  *Autonomy, trust & consent*) — but data integrity still holds.
- **Runaway-spend guardrails.** Autonomy + usage-billing + a bill-shock-averse audience demands hard
  protection beyond the setup-time disclosure:
  - **Per-block budget/cap**, defaulted sensibly from the block's consent-time cost estimate.
  - **An app-wide spend ceiling** (daily/monthly) the user can see and adjust.
  - **Auto-pause on approach:** when either limit is neared, the offending block (or, at the global
    ceiling, all autonomous work) **pauses and asks** before continuing — a hard stop, never a surprise
    bill. Sensible defaults mean the user rarely has to think about it.

## 13. Integrations catalogue [LOCKED]

An **Integration** is a platform-built, platform-maintained **Connection** plus the Tools, Triggers,
and canonical-core normalisation it provides (see *The object model → Data*). Users install and
authorise them; they never build them (the one hard line).

**The committed catalogue:**
- **Google Workspace** — Gmail, Calendar, Drive. The backbone of the "incoming messages" story; fully
  API-accessible, light OAuth friction. Emails → **Messages**, calendars → **Events**, Drive →
  **Files**.
- **WhatsApp (business number)** — a *customer-facing* channel, not personal (see constraint below).
  Inbound → **Messages**; auto-replies within the 24h window are free-form and free.
- **Accounting** — Xero / QuickBooks and similar. Invoices, expenses, and contacts flow into the
  canonical core and finance blocks; high value for cost/finance management.

That is the intended set. The framework is open to more, but this is what we commit to.

> ⚠️ **WhatsApp hard constraint (research 2026-07-07):** you **cannot** read or auto-reply on a user's
> *existing personal* WhatsApp number. The Cloud API requires a **dedicated business number**, and
> registering one **removes it from the normal WhatsApp app**. Gray-market personal-account libraries
> violate Meta's ToS and get numbers banned. So WhatsApp is a **business-number integration** with
> heavy per-user onboarding (Meta business verification, spare number, Embedded Signup, billing) — it
> can never be represented as personal-WhatsApp access.

## 14. Auth & identity [LOCKED]

- **The PWA is fully auth-gated.** Every access to `/app/<username>` requires authentication. So while
  a username is **guessable, that is not a vulnerability** — nothing is reachable without a valid
  authenticated session.
- **Auth must be very solid, with MFA.** These apps hold sensitive business data, so strong
  authentication including **multi-factor** is a requirement, not an option.
- **The outer TanStack shell** handles sign-in / register (not itself a PWA) and issues the session
  that authorises access to the user's app. *(Session/token mechanism = deferred "how".)*
- **One human = one app** (see *Collaboration & multi-user*).

## 15. Collaboration & multi-user [LOCKED]

- **Strictly one human = one app.** There is **no in-app multi-user / team login.** A single app
  belongs to a single person.
- **Collaboration happens by apps sharing data with each other — not by sharing a login.** When
  multi-user need arises, the model is **permissioned inter-app data exchange**: Jack's app shares
  (say) his job schedule with his employee Dave's *own* app, which can read/subscribe to it. This
  preserves per-user isolation (one D1 per user) and keeps every person in their own tailored app.
- **Not built now** — recorded as the deliberate direction for collaboration so nothing we build now
  precludes it. Immediate scope is single-user apps only.

## 16. Infrastructure sketch [TENTATIVE — from the initial brief, not yet pressure-tested]

- Vite + React PWA per user.
- Hosted on Cloudflare Pages; Cloudflare Workers provide API endpoints.
- **One Cloudflare D1 database per user.** URL: `<domain>/app/<username>`.
- A broader **TanStack Start** app as the outer skeleton for sign-in / register (not itself a PWA).
- LLM inference via the Anthropic API from Workers.

> Recorded but **not yet validated**. Key unresolved implications: where generated code lives and how
> it's executed; whether "Jack's App" is different *code* or one shared shell + Jack's *config/data*;
> where Memory lives; how background/proactive work runs (cron/queues/push); and the control-plane vs
> per-user data split.

---

## 17. Open questions still to resolve [OPEN]

**The *what* is now fully specified** — every pillar above is locked, and the two provisional calls
(Memory *write + surface*; spend guardrails *per-block cap + global ceiling + auto-pause*) are
confirmed. What remains is the *how*:

1. **The "how" layer** (deferred by design): the sandboxed runtime for generated View code; whether
   "Jack's App" is a shared shell + per-user config/data or distinct code; where Memory physically
   lives; how background triggers / cron / queues run; the control-plane vs per-user-D1 split; and
   **block-update propagation** (see *The commons*). Most are captured in *Infrastructure sketch*,
   which is itself [TENTATIVE] and needs validation.
2. **Inter-app data sharing** — the detailed design of the collaboration model (see *Collaboration &
   multi-user*), if/when we choose to build it.

---

## 18. Risks & hard problems [ACKNOWLEDGED]

Surfaced in an adversarial pass over the *what*. Recorded with current disposition so none is quietly
forgotten.

1. **The interpretation gap (highest).** Replicating the founder's ability to *interpret* users who
   can't articulate their needs is the crux of whether the product can stand in for the human.
   *Disposition:* the gap can be **massively reduced** by an elicitation/interpretation prompt + flow
   that replicates the founder's own practice; he is best placed to author it. Not equivalent to a
   human, but **a vast share of effort goes here** (see *The agent runtime*).
2. **Non-technical users can't validate correctness.** Preview → keep gives false confidence on
   complex builds (a wrong formula looks fine). *Disposition:* the **primary defence is the spec-first
   build journey** — get the spec exact *cheaply* (lots of basic previews) before implementation,
   because "if the spec's right, things very rarely go wrong" — plus **enforced small chunks** and
   **built-in correctness validation, to a degree only** (Builder self-checks + plain-language
   explanation + honest uncertainty) (see *The agent runtime*).
3. **Identity across sources.** *Disposition:* **de-scoped as a hard merge problem.** People/Contacts
   flow from connected apps; ambiguity is resolved **conversationally at point of action** ("which
   Steve?"), not by an auto-merge engine (see *Data*).
4. **Autonomous outbound actions have no undo, and consent ≠ comprehension.** *Disposition:*
   **accepted as a tool, not an enterprise product.** Mitigated by UX + prompting + constantly
   spelling out what's happening; residual risk deliberately accepted — *"it's a tool; we make it safe
   and clear, and beyond reasonable steps it's on the user."* Consistent with the thin, best-effort
   philosophy.
5. **The data-integrity guarantee forces mediated data access.** Generated code must never get raw DB
   access — all writes route through a platform-mediated, versioned layer. *Disposition:* **agreed;
   deferred to the "how".**
6. **Core-schema evolution across per-user D1s.** Upgrading the canonical core means migrating
   thousands of per-user databases. *Disposition:* **agreed; real; must be grappled with; options
   exist; deferred.**
7. **Economics of builds.** *Who pays for a discarded build:* **the user pays for all tokens spent,
   including discards** — no refunds (tool-not-product). The defence against waste is the spec-first
   journey + small chunks + plenty of warnings, not a refund (see *Business model*, *The agent
   runtime*). *The 80/20 declarative split* remains a **hypothesis to validate** with real usage —
   nothing to decide now.

---

## Glossary

- **Primitive** — the smallest composable machinery unit (Connection, Data, Tool, Trigger, Automation,
  View).
- **Block** — a named bundle of primitives; the unit the user manages.
- **Skill** — a reusable, parameterizable template for a block.
- **View** — a render surface. **Page** — an ordered arrangement of Views. **Home** — the Page the
  user designated.
- **Canonical core** — the shared built-in entities every app has (People, Tasks, Notes, Events,
  Files, Messages).
- **Assistant / Builder** — the fast always-on conversational agent, and the heavy generation agent it
  invokes to build.
- **Memory** — the editable, per-user markdown that shapes the assistant.
- **Consent gate** — the standard disclosure UI shown before arming anything autonomous or costly.
