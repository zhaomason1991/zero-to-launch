<p align="center">
  <img src="docs/images/logo.png" width="76" height="76" alt="zero-to-launch logo" />
</p>

<h1 align="center">zero-to-launch</h1>

<p align="center">
  <strong>Open Agent Skill (<code>SKILL.md</code>) + 7-stage playbooks + 2 offline Python 3.9+ launch-safety scripts.</strong>
</p>

<p align="center">
  <a href="https://github.com/zhaomason1991/zero-to-launch/actions/workflows/validate-skill.yml"><img src="https://github.com/zhaomason1991/zero-to-launch/actions/workflows/validate-skill.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent%20Skills-agentskills.io-2ea44f.svg" alt="Agent Skills Standard" /></a>
</p>

<p align="center">
  <strong>English</strong> &nbsp;/&nbsp; <a href="README_CN.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/images/hero-banner.png" alt="zero-to-launch: Kill weak ideas first. Ship the survivor." />
</p>

Coding with AI is fast enough now that you can pitch a Friday-night idea, watch your agent cheer you on, and finish building a site or extension by Sunday. Then Monday hits: zero buyers, a platform ToS ban, a rejected payment application, a free database that pauses after seven idle days, or `.env` keys nearly pushed to GitHub.

**`zero-to-launch`** plugs into **Antigravity, Claude Code, Cursor, Codex CLI, and Gemini CLI** (1 compact `SKILL.md` router, 7 stage playbooks, 1 cross-border compliance module, 7 Markdown templates, and 2 zero-dependency offline Python 3.9+ scripts). Whether you are building a paid SaaS, a browser extension, a free open-source CLI, or an internal team tool, it keeps your agent grounded across three phases:

1. **Challenge the idea first:** Checks your real time and budget, live competitors, hosting/payment traps, and real stranger demand before writing code.
2. **Freeze 6 concrete build specs:** Turns a surviving plan into six standalone Markdown blueprints so coding stays on track across sessions or tools.
3. **Catch launch mistakes & get initial users:** Runs an offline pre-ship check script, then guides your landing-page audit, manual first-user outreach, and weekly keep-or-cut reviews.

Speak in any language. The skill replies and writes docs in your language while keeping YAML state keys in English for the gate script.

---

## Example: Default Agent vs. `zero-to-launch`

Suppose you have 4 hours/week part-time and type:

> **"I want to build a $19/mo Chrome extension that scrapes social profiles and auto-sends AI cold DMs for sales reps."**

**Default coding agent:**
> "Great idea! Sales outreach is a huge market. Let me scaffold a Chrome extension and scraping script, starting with `manifest.json`..."
>
> *Two weekends later: the extension runs, then triggers platform account bans, gets rejected by Merchant-of-Record payment processors, and breaks whenever the target site changes its DOM.*

**Agent running `zero-to-launch`:**
> "Hold off on coding. Three things will kill this as pitched:
> 1. Automated scraping plus auto-DMs violate platform ToS. Users lose accounts and trigger refunds and chargebacks.
> 2. Major MoRs list automated social outreach bots as prohibited businesses.
> 3. Target sites change DOM structure constantly, which will blow past a 4-hour/week maintenance cap.
>
> The underlying pain is real, though: consultants hate paying $40/mo just to fix robotic AI outreach drafts. Cut scraping and auto-sending completely. Pivot to a **manual-paste web linter: free instant checks plus a $29 one-time pack of 200 AI rewrites**. That avoids platform-automation bans, and this weekend you can manually rewrite 5 real drafts in niche threads to see if strangers leave work emails for early access."
>
> *Instead of burning two weekends on a banned extension, you spend five minutes finding an angle you can actually test.*

Read the full **fictional** walkthrough (BriefLint) in [examples/sample-walkthrough.md](examples/sample-walkthrough.md) ([简体中文版](examples/sample-walkthrough_CN.md)).

---

## Quick Start

### 1. Install

```bash
npx skills add zhaomason1991/zero-to-launch
```

Prefix with `DO_NOT_TRACK=1` (macOS/Linux) to opt out of `skills` CLI telemetry. On Windows PowerShell where `.ps1` scripts are restricted by default, use `npx.cmd` instead of weakening ExecutionPolicy:

```powershell
$env:DO_NOT_TRACK="1"; npx.cmd skills add zhaomason1991/zero-to-launch
```

<details>
<summary>Prefer no npx? Manual Git / ZIP install paths for all supported agents</summary>

Clone this repository (or download a release ZIP) and copy `skills/zero-to-launch/` into your agent's skills directory:

| Agent / Tool | Project-Level Path | User-Level Path (Global) |
| :--- | :--- | :--- |
| **Antigravity (Skill)** | `.agents/skills/zero-to-launch/` | `~/.gemini/config/skills/zero-to-launch/` *(Windows: `%USERPROFILE%\.gemini\config\skills\zero-to-launch\`)* |
| **Antigravity (Plugin)** | `.agents/plugins/zero-to-launch/` *(entire repo)* | `~/.gemini/config/plugins/zero-to-launch/` *(entire repo)* |
| **Claude Code** | `.claude/skills/zero-to-launch/` | `~/.claude/skills/zero-to-launch/` |
| **Cursor** | `.cursor/skills/zero-to-launch/` *(or `.agents/skills/`)* | `~/.cursor/skills/zero-to-launch/` |
| **Codex CLI** | `.codex/skills/zero-to-launch/` *(or `.agents/skills/`)* | `~/.codex/skills/zero-to-launch/` |
| **Gemini CLI** | `.gemini/skills/zero-to-launch/` | `~/.gemini/skills/zero-to-launch/` |

</details>

### 2. Jump In Wherever You Are

You do not need to run all 7 stages from scratch. Open your agent inside a project folder and pick the entry that fits:

| Situation | Prompt to paste |
| :--- | :--- |
| **Stress-test an idea first** *(5-min tryout)* | *"Use zero-to-launch to stress-test my idea for a paid changelog generator for indie devs. Don't write code yet; tell me if it's worth building."* |
| **Ready to ship (read-only audit)** *(30-sec check)* | *"Run zero-to-launch read-only on this repo to check for leaked keys, auth gaps, and deploy-ignore mistakes. Don't edit my files."* |
| **No idea yet (start from zero)** | *"Use zero-to-launch. I have about an hour on weeknights and a $300 cap. Help me find, test, build, and ship a small web tool or extension."* |
| **Already live, zero traction** | *"My product is live but barely getting signups. Use zero-to-launch Stage 6 to audit the homepage and plan outreach to my first real users."* |

---

## How It Works

A full run moves through three parts, pausing for your sign-off at each step (and resuming across sessions via `.zero-to-launch/STATE.md`):

<table>
  <tr>
    <td width="33.3%"><img src="docs/images/card-1-redteam.png" alt="Stages 0 to 3: 6-dimension red-team scorecard and behavioral validation" /></td>
    <td width="33.3%"><img src="docs/images/card-2-specpack.png" alt="Stage 4: Standalone 6-file spec pack anchored by RUN_THIS_PLAN.md" /></td>
    <td width="33.3%"><img src="docs/images/card-3-launchgate.png" alt="Stages 5 to 6: 5-layer offline security gate and weekly growth cadence" /></td>
  </tr>
  <tr>
    <td valign="top"><b>Part 1: Score &amp; filter before code</b><br/><sub>Scores 6 dimensions with strict evidence caps (unverified facts block pass), scores verbal praise at <code>0</code>, and gates Go / Pivot / Kill.</sub></td>
    <td valign="top"><b>Part 2: Freeze 6 portable specs</b><br/><sub>Compiles scope, schema, APIs, tasks, and manual setup into 6 files centered on <code>RUN_THIS_PLAN.md</code> for any coding agent.</sub></td>
    <td valign="top"><b>Part 3: Pass 5 checks &amp; ship</b><br/><sub>All 5 offline checks (specs, keys, <code>.env</code>, Git allowlist, packaging) must exit 0 before ship, followed by Day 0 audit and weekly ops.</sub></td>
  </tr>
</table>

Specifically, the 7 stages cover:

0. **Constraints intake:** One short question at a time covering goal, cash cap, realistic hours (`70%` of raw hours to leave room for debugging), weekly maintenance ceiling, country/region (for API and payment eligibility), and hard no's (no camera, no cold calls).
1. **Discovery or reality check:** Audits an existing idea against free substitutes and platform rules, or digs through 1–3 star paid-tool reviews and repetitive paid work to propose 3 concrete candidates.
2. **Multi-angle red-team:** Challenges the plan across buyer, distribution, engineering, cost, and compliance angles. Flags hidden traps early: hobby tiers banning commercial SaaS, built-in auth email capped at 2 messages/hour, or region-blocked APIs.
3. **Low-cost behavioral proof:** Locks pass/pivot/kill numbers before outreach starts, then spends a few days testing real stranger actions (manual concierge runs, demos, real work emails).
4. **6-file spec pack & guarded build:** Probes what runtimes are actually installed on your machine, writes all 6 specs, requires real command output before checking off tasks, and stops after 3 failed fixes on the same error instead of spiraling.
5. **Pre-launch check & ship:** Runs the offline gate script across secrets, Git tracking, `MOCK_AI`/`MOCK_PAYMENT`/`MOCK_EMAIL=true` prod flags, and deploy ignores, then verifies Staging smoke tests and non-destructive rollback before production deploy.
6. **Cold start & weekly review:** Checks 5-second homepage clarity before launch posts, guides manual outreach to your first 10 users, freezes new features while traffic is still low, and runs a weekly net-margin review to scale, iterate, or shut down with proactive refunds.

<details>
<summary>Technical details: scorecards, cross-border compliance, and CI checks</summary>

- **Three 100%-weight 6-dimension scorecards** tuned for commercial products, free open source, and internal tools. Missing desk facts hard-cap a dimension at `<= 5.0` (blocking pass); unproven behavioral assumptions cap at `<= 7.5`; max 2 redesign rounds prevent score inflation.
- **On-demand cross-border compliance (`module-cross-border-compliance.md`)**: Loads when `cross_border: true` to live-check developer region eligibility for AI/cloud/payment vendors, MoR indirect tax vs. founder income tax boundaries, GDPR Art. 17 tiered erasure, truthful AI retention disclosures, and GPL/AGPL license checks.
- **Offline gate script (`check_launch_gate.py`)**: Blocks shipping on unlocked `tbd` state enums, unresolved `{{FILL:...}}` tokens, unpaired `LAUNCH_BLOCKERS` tags, unchecked blockers, 5 classes of secrets (including archive folders and `NEXT_PUBLIC_*SECRET*` leaks, redacted in output), `MOCK_AI`/`MOCK_PAYMENT`/`MOCK_EMAIL=true` in prod configs, tracked or unignored `.env*`/`.dev.vars*`, non-allowlisted `.zero-to-launch/` files in Git, missing `.dockerignore`/PaaS ignores, and `dist/.zero-to-launch` build leaks.
- **4-environment CI**: `scripts/validate_repo.py --release` runs metadata, link, privacy, and isolated unit tests across Ubuntu (`24.04` / `latest`) and `windows-latest` on Python `3.9` and `3.12`.

</details>

---

## What Gets Created

Inside your project folder, `init_workspace.py` creates `.zero-to-launch/` with a `.gitignore` set to `*`, keeping your personal constraints, notes, and strategy out of `git add .` by default.

<p align="center">
  <img src="docs/images/real-output.png" alt="Workspace layout created by init_workspace.py and excerpt from check_launch_gate.py" />
</p>
<p align="center">
  <sub>Left: generated private workspace and 6 spec files. Right: actual <code>check_launch_gate.py</code> output blocking unfilled specs and unchecked launch blockers until the gate exits 0.</sub>
</p>

Once Stage 4 freezes `.zero-to-launch/spec/`, those six files work standalone. Even on another machine **without** `zero-to-launch` installed, tell any coding agent:

> *"Read `.zero-to-launch/spec/RUN_THIS_PLAN.md` and follow its steps and checks to build, test, and deploy this project."*

---

## Safety Boundaries & What It Will Not Do

**Local safety guarantees**
- **Code-enforced script write boundary:** `init_workspace.py` actively refuses filesystem roots, `~`, OS folders, AI global config folders, UNC paths, and `SKILL_DIR` in Python code (while `SKILL.md` instructs the agent to write only inside your confirmed project directory).
- **Zero hidden dependencies:** Helper scripts use **Python 3.9+ standard library only** (no `pip` installs), make **zero network requests**, and redact detected secrets in output. They never edit IDE config files or Windows PowerShell ExecutionPolicy.
- **Simple removal:** Delete the `zero-to-launch/` folder from your agent's skills/plugins directory to uninstall (and optionally remove `.zero-to-launch/` inside any project folder).

**What `zero-to-launch` will NOT do**
- It does **not** guarantee revenue or product-market fit. It reduces the odds of spending weeks on avoidable mistakes.
- It does **not** talk to real customers for you. It drafts outreach, sets pass/fail bars, and helps analyze feedback while you interact with real people.
- It does **not** spend money, register domains, create payment accounts, or ship to production without your explicit approval.

---

## Inspiration & Standard

Draws on product practices from *The Mom Test* (Rob Fitzpatrick), *Pre-Mortem Analysis* (Gary Klein), and *Customer Development & Lean Startup* (Steve Blank & Eric Ries). Built to the open [Agent Skills specification](https://agentskills.io).

---

Made by [@zhaomason1991](https://github.com/zhaomason1991) (X: [@Shanchargo](https://x.com/Shanchargo)). [MIT License](LICENSE). See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [CHANGELOG.md](CHANGELOG.md).
