# Human tasks — founder to-do list

> Things Claude cannot do for you: accounts, payments, DNS, dashboard clicks, secrets, and
> physical-device testing. Grouped by **when they block work**. Claude sessions append here as new
> needs surface; tick items off as done.
>
> Created during Phase-1 planning, 2026-07-07.

---

## A. Now — unblocks T1–T3 (repo, CI, first prod deploy)

- [ ] **Create the GitHub repository** (private), push this repo to it.
- [ ] After T2 lands: **enable branch protection on `main`** with the CI checks marked required
      (the T2 session will list the exact check names).
- [ ] **Cloudflare account**: create/confirm the account; **enable the Workers Paid plan** (~$5/mo
      — recommended for headroom even though Phase 1 fits free limits; see difficulties D12).
- [ ] **Create a Cloudflare API token** for deploys (Workers Scripts, D1, KV, Durable Objects,
      Workers Routes edit permissions; account-scoped) and add GitHub Actions secrets:
      `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
- [ ] **Local wrangler login**: run `wrangler login` on your machine (needed for
      `infra/bootstrap` and any manual deploys).
- [ ] **Decide the product domain** (e.g. `quarters.app`) and add it as a zone on Cloudflare
      (nameserver change at your registrar). *Not blocking:* first deploys use `*.workers.dev`;
      tell Claude when the zone is live so routes can flip. Consider also reserving the future
      views domain (e.g. `quartersviews.com` or a subdomain plan) — needed in Phase 5, cheap now.
- [ ] **Local toolchain**: install Node LTS + pnpm via the versions pinned in the repo after T1
      (corepack handles pnpm), plus a recent wrangler.

## B. Before the auth work (T9–T10)

- [ ] **Pick/confirm email provider — Resend is the recommendation** (free tier covers founder+3
      easily). Create the account, **verify the sending domain** (add the SPF/DKIM records it gives
      you into Cloudflare DNS), choose the sender address (e.g. `no-reply@<domain>`), and create an
      API key.
- [ ] **Set prod secrets** once T3's conventions exist (Claude will give you the exact commands):
      `BETTER_AUTH_SECRET`, `RESEND_API_KEY`, `DO_TOKEN_SECRET` (generate long random values; store
      them in your password manager).
- [ ] **Authenticator app** on your phone (any TOTP app) for MFA testing, and a passkey-capable
      device/browser profile for the manual passkey checks.
- [ ] **A second email address** for test registrations (plus-addressing like `you+test1@…` works).

## C. Before the LLM work (T14)

- [ ] **Anthropic API key**: create at console.anthropic.com, **set a monthly spend limit** (start
      low — $20 is plenty for Phase 1), provide it as: prod secret `ANTHROPIC_API_KEY` and in your
      local `.dev.vars` for real-LLM local chat.
- [ ] **Create an AI Gateway** in the Cloudflare dashboard (name e.g. `quarters`), note its base
      URL for the prod `AI_GATEWAY_BASE_URL` var (see difficulties D13). Optional but recommended
      from day one (free logging + retries, feeds the Phase-4 metering story).

## D. Before/at first real prod use (T16–T17)

- [ ] **Run the founder demo** on prod with a fresh real account (T17 provides the checklist);
      note every point of friction — that list seeds Phase 2.
- [ ] **Manual passkey smoke test** on prod (register + login with a real passkey) — automated E2E
      covers TOTP only (difficulties D6).
- [ ] **Enable 2FA on the accounts that hold the kingdom**: Cloudflare, GitHub, Anthropic, Resend,
      registrar.
- [ ] **Confirm the standing budget**: ~$5/mo Cloudflare + domain (~$10–20/yr) + Anthropic usage
      (capped by you) + Resend free tier.

## E. Standing decisions — [PROPOSED], veto anytime (silence = proceed)

1. **Deploys: wrangler-first, no Terraform for now** (revisit at staging or ~a dozen account-level
   resources). See the plan's strategy section for reasoning.
2. **Single public origin**: all traffic enters the shell Worker; api/user-runtime reached via
   service bindings (WS fallback route documented in difficulties D5).
3. **Auto-deploy to prod on green main** (no staging yet; gates = CI + E2E + post-deploy smoke +
   rollback runbook).
4. **Resend** for transactional email.
5. **GitHub Actions** as the CI platform.
6. **Usernames: immutable in v1**, strict slug rules, reserved list (difficulties D10).
7. **Turnstile deferred** until signups open beyond people you know.
8. **Biome + Turborepo** for lint/format and task orchestration (T1 session may simplify to plain
   pnpm scripts; either is fine).

## F. Explicitly NOT needed yet — don't spend time on these

- Stripe / billing setup (later phase by design).
- Staging environment resources (config is designed so adding it later is additive).
- WhatsApp/Meta business verification, Xero/QuickBooks developer accounts (Phase 4+).
- Cloudflare Sandbox/Workflows maturity checks (Phase 5; architecture already names the fallback).
- Turnstile keys (see E7).
