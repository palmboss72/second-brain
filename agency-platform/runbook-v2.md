# Agency Platform — Execution Runbook (v2)

Every move, in order. Do Part A first — it starts clocks that run while you do everything else.

**Before Part B, pick your track and stay on it:**
- **TRACK 1 — Desktop app** (no terminal; recommended if you're not comfortable in a command line): do Part A, then skip Parts B and C entirely and follow **Part B-ALT** below, then continue at D2.
- **TRACK 2 — Terminal**: Parts A → B → C → D in order, as written.

Commands in Track 2 are given for **Windows PowerShell** and **Mac/Linux Terminal** where they differ.

---

## PART A — Accounts & registrations (browser, ~1 hour, TODAY)

### A1. Anthropic
Go to claude.ai → Settings → upgrade to a paid plan if not already (Claude Code requires one; Max tier fits daily heavy use). Nothing to install yet.

### A2. GitHub
github.com → create account if needed. That's it for now.

### A3. Supabase
1. supabase.com → Sign in with GitHub → **New project**
2. Name: `agency-platform` · Region: US West · Generate a strong DB password and **save it in your password manager now** — you can't view it later
3. Once provisioned: Project Settings → Data API → copy **Project URL** and **anon key**; Settings → Database → copy the **connection string (URI)**. Park all three in your password manager under "agency-platform env".

### A4. Vercel
vercel.com → **Sign up with GitHub** (this matters — it's how repo import works later). Stop there.

### A5. Twilio — start the longest clock
1. twilio.com → sign up → upgrade out of trial (trial numbers can't do real traffic)
2. Phone Numbers → Buy a Number → one local voice+SMS number (this becomes your first test workspace's number)
3. **Messaging → Regulatory Compliance → 10DLC: register your Brand today** (your LLC/EIN, or sole-prop path), then a **Campaign** (use case: "mixed" or "low-volume mixed" for agency conversational traffic; sample messages: appointment reminders + lead replies). Expect questions/rejections — respond fast, the review queue restarts on each edit.

### A6. Postmark
1. postmarkapp.com → sign up
2. Add your first **sending domain** (a domain you control at Hostinger — for testing, a subdomain like `mail.yourdomain.com` is fine)
3. Postmark shows DKIM + Return-Path DNS records → Hostinger hPanel → your domain → DNS Zone → add them → back in Postmark, click Verify
4. In your Postmark server, note there are separate **Transactional** and **Broadcast** message streams — you'll use both stream IDs later. Park the **Server API token** in the password manager.

### A7. Defer (but calendar them)
- **Cal.com** — create account when you reach Phase 4
- **Meta developer app / LinkedIn / TikTok** — if social posting matters within 2 months, create the Meta developer account + app **today** and start app review; otherwise calendar it for Phase 5 time
- **Hostinger KVM VPS** — buy when you reach Part E (mid–Phase 0). KVM 2 (8 GB) tier.

---

## PART B-ALT — Desktop app track (replaces Parts B and C; no terminal)

### B-ALT-1. Install the Claude desktop app
claude.com → download Claude Desktop for your OS → install → sign in with your paid claude.ai account.

### B-ALT-2. Create the project folder
File Explorer (Windows) / Finder (Mac) → your home folder → create a new folder named `agency-platform` → inside it, create a folder named `docs` → move the four spec documents into `docs`.

### B-ALT-3. Open a LOCAL session on that folder
Desktop app → new Claude Code session → choose the option meaning **on this computer / local folder** — NOT a cloud environment. (Cloud sessions clone from GitHub via the Claude GitHub App and will fail on a private repo unless that app is granted access; the local session sidesteps all of it.) Select the `agency-platform` folder.

### B-ALT-4. Let Claude Code do the git setup — paste this:

```
Create a file named CLAUDE.md in this folder. I will paste its contents next.
Then: initialize this folder as a git repository, and walk me through
connecting it to a new PRIVATE GitHub repository named agency-platform under
my account — including any sign-in steps — then push everything. I am not
experienced with git, so give me one step at a time and wait for me to
confirm each.
```

When it asks, paste the CLAUDE.md block from Part C4 below. If you already created an empty `agency-platform` repo on github.com, say so and it will connect instead of creating.

### B-ALT-5. Continue at Part D, step D2
D1 (terminal launch) doesn't apply — you're already in a session. Everything from D2 onward is identical on both tracks. Where the runbook says "run `claude` in the folder," it means: open a local desktop session on the folder.

### If you ever WANT cloud sessions later
github.com → Settings → Applications → Installed GitHub Apps → Claude → Configure → grant access to `agency-platform` → Save. Useful for light tasks from anywhere; keep Phase 0's env-file and local-testing work on local sessions.

---

## PART B — Terminal track: local machine setup (~20 min)

### B1. Install Git and Node
- **Windows:** install Git for Windows from git-scm.com (defaults are fine — Claude Code uses it for its Bash tool), then Node LTS from nodejs.org
- **Mac:** `xcode-select --install` (gives you git), then Node LTS from nodejs.org (or `brew install node` if you use Homebrew)

Verify (either OS):

```
git --version
node --version
```

### B2. Install Claude Code (native installer)
**Windows (PowerShell — prompt shows `PS C:\`):**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Mac/Linux:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Close the terminal, open a new one, verify:

```
claude --version
claude doctor
```

### B3. Authenticate

```
claude
```

First launch opens the browser — sign in with your claude.ai account. When the welcome screen appears, type `/exit`.

### B4. Git identity (once)

```
git config --global user.name "Your Name"
git config --global user.email "you@yourdomain.com"
```

---

## PART C — Create the repo and load the docs (~15 min)

### C1. Create the GitHub repo
github.com → New repository → name `agency-platform` → **Private** → no README → Create.

### C2. Clone it

```bash
cd ~                          # Windows PowerShell: cd $HOME
git clone https://github.com/YOURUSERNAME/agency-platform.git
cd agency-platform
mkdir docs
```

(First push will prompt GitHub auth — approve in browser.)

### C3. Add the four spec documents
Download all four files from this chat and put them in the `docs/` folder:
- `agency-platform-mvp-spec.md`
- `agency-platform-data-model.md`
- `agency-platform-architecture.md`
- `agency-platform-build-plan.md`

### C4. Create CLAUDE.md — paste this exactly
Create a file named `CLAUDE.md` in the repo root with this content:

```markdown
# Agency Ops Platform

Single-tenant agency operations platform (GHL replacement). One owner, multiple
client Workspaces. Everything is specified — do not re-derive decisions.

## Authoritative documents (read before any work)
- docs/agency-platform-mvp-spec.md — scope (v3), 10 modules, what is OUT
- docs/agency-platform-data-model.md — schema; follow it exactly
- docs/agency-platform-architecture.md — hosting, auth map, data flows
- docs/agency-platform-build-plan.md — phases, repo layout, acceptance criteria

If instructions conflict with these docs, STOP and flag it. Docs win.

## Stack
Next.js (apps/web, Vercel) · Node worker (apps/worker, VPS) · Supabase Postgres
+ Auth + Storage · Drizzle ORM · pg-boss (queue in Supabase, consumed by worker)
· monorepo per build plan layout.

## Non-negotiable conventions
1. Every mutation records actor_type (user|ai|workflow|system) and emits an
   event row. No silent writes.
2. ALL outbound SMS/email goes through core/messaging.send() — the only caller
   of Twilio/Postmark. It enforces can_send() (opt-out, DNC, quiet hours) and
   logs the message. Any other send path is a bug.
3. Webhook handlers: verify signature → persist raw payload → enqueue pg-boss
   job → return 200. Nothing else inline.
4. Upsert on provider idempotency keys (Twilio SID, Cal.com booking UID,
   Documenso doc ID) in every webhook processor.
5. Money = integer cents. Phones = E.164. Timestamps = timestamptz.
6. n8n workflow nodes reference tags/pipelines/forms ONLY by platform UUIDs in
   node parameters (cloning rewrites them).
7. AI / long-running work never runs in a request handler — pg-boss job only.
8. The event table is append-only. Never update or delete event rows.
9. Migrations are one-way: never edit an applied migration; add a new one.
10. Secrets only in env; document every new key in infra/.env.example.

## Working style
One phase at a time per docs/agency-platform-build-plan.md. Each phase has a
"done when" — build toward it, then help me run it manually. Prefer vertical
slices over wide scaffolding. Write a seed script early and keep it working.
```

### C5. Commit and push

```bash
git add .
git commit -m "Spec docs and CLAUDE.md"
git push -u origin main
```

---

## PART D — First Claude Code session: Phase 0 (1–3 sessions)

### D1. Start

```bash
cd ~/agency-platform
claude
```

### D2. Kickoff prompt — paste this exactly

```
Read CLAUDE.md and all four documents in docs/. Summarize back to me: the
module list, the four architecture rules, and Phase 0's "done when" criteria —
so I can confirm you've absorbed them before we write any code.
```

Confirm its summary matches the docs. Then paste:

```
Begin Phase 0 per the build plan. Scaffold the monorepo exactly per the repo
layout: apps/web (Next.js), apps/worker (Node pg-boss consumer),
packages/core, packages/db (Drizzle), infra/. Implement: Drizzle schema +
migrations for workspace, app_user, and event per the data model; Supabase
Auth wiring (owner+staff); a minimal UI with login, workspace create/switch,
and a timeline view reading the event table; pg-boss setup with one
"heartbeat" job type enqueued from a button in the web UI and consumed by the
worker, writing an event row when processed. Produce infra/.env.example
documenting every variable. Give me the .env values I need to fill in and
where to get each. Do not build anything from later phases.
```

### D3. Fill in env values
Claude Code will produce `.env.example` and tell you what it needs. Create `apps/web/.env.local` (and the worker's env file) from it using the Supabase URL, anon key, and connection string you parked in A3. **Never commit `.env` files** — Claude Code should have gitignored them; verify.

### D4. Run locally
Claude Code will give you the commands (typically `npm install` then `npm run dev` at the root). Test in the browser: log in → create workspace → switch → see events. Fix issues by describing them in the same session.

### D5. Deploy web to Vercel
1. vercel.com → **Add New → Project** → Import `agency-platform`
2. Root directory: `apps/web` (Claude Code will confirm the exact setting for the monorepo — ask it: *"What Vercel project settings do I need for this monorepo?"*)
3. Add the environment variables from `.env.local` in the Vercel project settings
4. Deploy → confirm login works on the live URL

### D6. Buy the VPS and deploy the worker
1. Hostinger → KVM 2 (8 GB) → Ubuntu 24.04 → note the IP; add an A record `tools.yourdomain.com` → that IP in Hostinger DNS
2. SSH in (Hostinger shows the command, like `ssh root@YOUR_IP`)
3. Install Dokploy on the VPS:

```bash
curl -sSL https://dokploy.com/install.sh | sh
```

4. Open the Dokploy UI at the URL it prints → create admin login → connect your GitHub → create an application pointing at the repo's `apps/worker` (ask Claude Code: *"Write the Dockerfile and Dokploy configuration for apps/worker"*) → set its env vars → deploy.

### D7. Phase 0 acceptance test — do not skip
On the live Vercel site, click the heartbeat button → within seconds an event row appears in the timeline, written by the worker on the VPS. That proves web → Supabase queue → VPS worker end-to-end. **Nothing else proceeds until this passes.** Then:

```bash
git add . && git commit -m "Phase 0 complete" && git push
```

---

## PART E — The loop for every remaining phase

Same rhythm, Phases 1 through 11. Start each session with this template:

```
We are on Phase N of docs/agency-platform-build-plan.md. Re-read that phase,
the relevant sections of the data model and architecture docs, and the current
code. Tell me your implementation plan for this phase before writing code.
The target is the phase's "done when" criteria. Stay inside this phase.
```

Per-phase operator notes (your side of the work, not Claude Code's):
- **Phase 1:** run the CSV import acceptance test with a real export from GHL (Contacts → Export) — it's your migration rehearsal.
- **Phase 2:** needs the Twilio number + Postmark domain from Part A live; webhook URLs point at your Vercel domain. Capture one real payload of each webhook type into `fixtures/` the first time it fires (ask Claude Code to build the capture+replay script first thing this phase).
- **Phase 4:** create the Cal.com account, one event type, and its webhook → your Vercel URL.
- **Phase 5:** ask Claude Code for the n8n docker-compose addition; deploy via Dokploy on the same VPS; `n8n.yourdomain.com` A record.
- **Phase 7:** after the first day of real AI traffic, ask Claude Code: *"Query ai_run and show me token spend by model for the last 24h"* before enabling auto-reply broadly.
- **Phase 8/10:** Documenso and Postiz are more Dokploy deployments on the same box.
- **Migration:** one GHL client at a time after Phase 5 passes; port each phone number LAST.

## When something breaks
Paste the exact error into the same Claude Code session. For webhook mysteries: replay the fixture. For "it worked locally but not deployed": check Vercel function logs and Dokploy container logs first — Claude Code can interpret both if you paste them.
