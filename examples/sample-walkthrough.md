[← Back to README](../README.md) &nbsp;/&nbsp; [简体中文](sample-walkthrough_CN.md)

# Full Walkthrough: Reshaping a Doomed Extension Pitch Before Line 1 of Code (Fictional)

> **Note**: This is a **100% fictional walkthrough** showing how `zero-to-launch` catches hidden traps early, sets pre-registered validation thresholds, freezes buildable engineering specs, and structures post-launch ops.

---

## Starting Point (Stage 0: Real Constraints)

- **Builder (Fictional)**: Alex, a full-time frontend engineer with 10 hours/week for 10 weeks (100 raw hours, discounted to **70 realistic hours** after a 30% buffer for debugging and life), **4 hours/week** max post-launch maintenance, a **$400** budget cap, zero social following, and a hard no on camera videos or cold calls.
- **Initial Pitch**: *"A $19/mo Chrome extension that scrapes social profiles and auto-sends AI cold DMs for sales reps."*

---

## Step 1: Reality Check Before Code (Stage 1)

A default coding agent would start generating `manifest.json` immediately. `zero-to-launch` checks current platform rules against Alex's constraints first:

1. **Account bans**: Automated scraping and auto-DMs violate the target platform's ToS. Users lose accounts, triggering refunds and chargebacks.
2. **Store & payment blocks**: Chrome Web Store heavily scrutinizes broad permissions reading logged-in profiles, and major Merchant-of-Record (MoR) payment processors prohibit automated social outreach bots.
3. **Security trap**: Scraped bios can embed hostile instructions that hijack unsupervised auto-DMs.
4. **Maintenance overload**: Frequent DOM changes will blow past a 4-hour/week part-time cap.

**Result**: The pain is real (B2B consultants hate paying $30–$50/mo subscriptions just to fix robotic AI outreach drafts), but the scraping/auto-DM wrapper is unviable.

Alex pivots to a **V1 web app concept (`BriefLint`)**: a manual-paste outreach rewriter with CRM contact sync, initially pitched at `$19/mo` on a familiar hobby host and free database.

---

## Step 2: Multi-Angle Red-Team & V2 Redesign (Stage 2)

The V1 web draft still fails the weighted scorecard (`4.83 / 10`, with two hard vetoes on unit economics and scope/retention fit):

- **Wrong billing model**: Episodic outreach buyers churn fast on monthly subscriptions, and recurring billing adds extra consumer-law overhead.
- **Scope creep**: CRM sync blows past a 70-hour effective budget without strengthening the core pitch.
- **Hidden hosting traps**: The planned hobby tier prohibits commercial SaaS, and the free database auto-pauses after 7 idle days with zero backups ($45/mo Pro upgrades would break the $400 cap).

**Redesigned V2 (`7.38 / 10`, passed)**:
- **Cut**: CRM sync, monthly billing, and non-commercial free hosting.
- **Switched to**: A commercially permitted `$0–$5/mo` stack (Cloudflare Workers + Static Assets + D1 with automatic point-in-time backups + stateless Workers AI + Resend custom-domain email + an individual-friendly MoR).
- **Pricing & wedge**: A free, zero-login 8-rule draft linter to attract organic shares, plus a **$29 one-time pack of 200 AI rewrites** (~90%+ gross margin depending on gateway fees).

---

## Step 3: Pre-Registered 7-Day Behavioral Test (Stage 3)

Before writing production code, the skill locks the budget and pass/kill bar up front (polite praise from friends scores zero):

- **Validation budget**: Max 10 active hours and $12 for a domain.
- **Pre-registered pass bar**: Manually rewrite 3–5 real drafts in niche threads with genuine adoption, collect **10+ real work emails** requesting the $29 early-access pack from a disposable prototype, and pass a 15-minute MoR Acceptable Use Policy check in Sandbox. Miss the bar, and pivot or kill immediately.

**Illustrative run**:
1. Rewrote 5 real drafts in niche communities with zero self-promo links; most were adopted with follow-up asks for a tool.
2. Put up a throwaway static prototype in an isolated folder (zero production keys); within a week it cleared the pre-registered work-email bar and passed Sandbox payment review.

With the gate cleared, Alex commits to a fresh production build and queues deletion of the throwaway prototype folder before launch.

---

## Step 4: 6 Concrete Specs & Guarded Build (Stage 4)

The initializer writes 6 spec files under `.zero-to-launch/spec/`, filled verbatim so even another coding agent without `zero-to-launch` installed can pick up from `RUN_THIS_PLAN.md`:

- **`RUN_THIS_PLAN.md`**: Standalone manual with OS-safe command rules, required real command output before checking off tasks, a 3-attempt stop rule on repeated errors, and at most 2 batched human setup stops.
- **`PRD.md`**: Exact 4 user flows plus explicit scope boundaries so the coding agent does not invent features:
  ```markdown
  ## Explicit Non-Goals (Do Not Build in MVP)
  - No social profile scraping or browser extension
  - No CRM integration or team workspace
  - No monthly recurring subscription billing
  ```
- **`ARCHITECTURE.md`**: Ready-to-run 7-table D1 SQL schema, 1:1 UI-to-API JSON contracts, and 4 production defenses wired in from Day 1:
  - Magic Links verify via a confirmation-page `POST` instead of bare `GET` (so corporate email security scanners do not burn one-time tokens);
  - Streaming 16KB body-size cap runs before auth;
  - Conditional atomic SQL prevents negative credit balances under concurrent requests;
  - Payment webhooks symmetrically grant credits on checkout and revoke them on refunds or disputes.
- **`TASKS.md` & `HUMAN_HANDOFF.md`**: Dependency-ordered coding tasks inside `LAUNCH_BLOCKERS`, plus 2 batched human stops (DNS SPF/DKIM/DMARC, live secrets via CLI, monthly spend caps with auto-reload off) with an explicit top warning never to paste plaintext keys.
- **`DEPLOY_RUNBOOK.md`**: Staging load tests, non-polluting Production smoke tests, and non-destructive rollback commands.

---

## Steps 5 & 6: Offline Pre-Launch Check, Cold Start & Weekly Ops

- **Pre-Launch Check (Stage 5)**: `check_launch_gate.py --mode full` confirms zero placeholders, zero unchecked blockers, zero leaked keys across code and archives, proper `.env`/`.dev.vars`/private-note exclusions in Git, and deploy-ignore coverage. Real external-inbox email delivery and a Staging rollback dry-run pass before shipping live.
- **Cold Start & Weekly Ops (Stage 6)**:
  - **Day 0 audit**: Checks 5-second homepage clarity, zero-login free tool friction, and pricing/refund transparency before posting anywhere.
  - **Staged rollout**: Days 1–3 open quietly to waitlist leads to watch live email delivery and webhooks; Weeks 1–2 share practical teardown posts in niche threads.
  - **Honest weekly ledger**: Deducts gateway fees, AI inference cost, and prorated domain cost from gross revenue, and tracks real weekly ops hours against the 4-hour cap.
  - **Clear keep-or-cut gate**: Freezes new features while traffic is still low; scales once net margin and a repeatable channel hold for 2+ weeks, or runs the 6-step graceful sunset checklist (advance notice + proactive refunds) if traction stalls.
