# JarvisAIAssistant

**Build your own "Jarvis": a voice-driven personal assistant with a mission-control dashboard, a daily morning brief, and a background agent that runs bigger jobs for you — with audit-grade controls built in.**

You paste these prompts into your AI agent (built and tested with Claude) one at a time. The agent interviews you, works out what it can actually reach, and helps you build each piece: a private dashboard with its own small database, a voice assistant that talks to that dashboard through a fixed set of tools, a scheduled morning brief, and a scheduled "mission runner" that carries out longer tasks you queue by voice.

> Think of it as building a small, well-controlled system: define the objectives, identify the data in scope, build the system of record (the dashboard), give the front end (voice) only narrow, logged tools, put the batch jobs (brief and missions) on a schedule, and gate every change behind approval — with backups, a changelog and a clean way to decommission it.

> **Personal project.** Not affiliated with, sponsored by, or endorsed by any employer, accounting firm, device maker or AI provider. Not medical, legal or financial advice.

---

## Who this is for

- Anyone who wants an assistant that knows their goals and nudges them every day — in this build: endurance training, a professional certification (e.g. CISA), and staying current on their field
- People in technology risk, IT audit and similar roles who want to see what "least privilege, approval and change control" look like on a personal AI agent
- Readers of the sister project [AverageAIAthlete](https://github.com/hunterhaay-glitch/AverageAIAthlete), which covers the fitness-data side in more depth

## What Jarvis does

| Piece | What it does | Runs |
|---|---|---|
| **Mission control** | A private dashboard page with a small database: objectives and progress, three ranked priorities, recovery vitals, training volume vs targets, news feeds, a daily study question, the mission queue and a changelog | Always (you open it) |
| **Voice Jarvis** | Talk to the dashboard. It answers from the dashboard data and uses a fixed list of tools: read priorities, mark them done, track progress, quiz you, look up a workout, queue a mission, propose a settings change | When you talk to it |
| **Morning brief** | A scheduled agent reads your fitness data, your newsletters and the news, writes a study question and three priorities, updates the dashboard and emails you a brief | Daily |
| **Mission runner** | A scheduled agent that picks up missions you queued by voice ("research X", "make me a study page", "draft a post") and delivers a doc, sheet, page or email to you | Hourly in waking hours |
| **Controls** | Email only to yourself; settings changes need your approval, with a backup and undo; GitHub changes are prepared as a patch and pushed only after you approve | Always |

## Before you start — read this once

**Use personal accounts and personal devices only.** Never connect work email, work calendars, work laptops or work AI tools. Full details in [`reference/guardrails.md`](reference/guardrails.md).

**Never put client, employer or work-confidential details into Jarvis.** Its prompts tell it to ignore and refuse them; don't test that.

**Check your AI app's privacy settings** (chat history, memory, model training) before sharing health data.

---

## How to use it

### Option A — Paste prompts in order (works in Claude; other agents for the conversation steps)

1. Create a **Project** in your personal AI account called "Jarvis" so everything stays together.
2. Paste the contents of [`prompts/00-kickoff.md`](prompts/00-kickoff.md). The agent will tell you when to paste the next file.
3. Work through the steps in order. Each step ends with the agent updating your **Jarvis Profile** — a short summary you keep privately and reuse.

| Step | File | What happens | Time |
|---|---|---|---|
| 0 | [`00-kickoff.md`](prompts/00-kickoff.md) | Sets the rules and checks what your agent can actually do | 5 min |
| 1 | [`01-objectives.md`](prompts/01-objectives.md) | Interview: your 2–3 long-term objectives, routines, news you care about | 15 min |
| 2 | [`02-data-sources.md`](prompts/02-data-sources.md) | Inventory and connect data: fitness device, newsletters, files on your PC | 15–60 min |
| 3 | [`03-mission-control.md`](prompts/03-mission-control.md) | Build the dashboard page and its database | 30 min |
| 4 | [`04-voice-jarvis.md`](prompts/04-voice-jarvis.md) | Add the voice assistant and its tool list | 30 min |
| 5 | [`05-morning-brief.md`](prompts/05-morning-brief.md) | Write, dry-run and schedule the morning brief | 20 min |
| 6 | [`06-mission-runner.md`](prompts/06-mission-runner.md) | Add the mission queue and schedule the runner | 30 min |
| 7 | [`07-approvals-and-change-control.md`](prompts/07-approvals-and-change-control.md) | Approval-gated settings changes, backups, undo, changelog | 20 min |
| 8 | [`08-tune-and-maintain.md`](prompts/08-tune-and-maintain.md) | Adjust, add tools, periodic access review | as needed |
| 9 | [`09-offboarding.md`](prompts/09-offboarding.md) | Pause or shut it all down | 15 min |

### Option B — Let an agent read the repo (Claude Code, Cursor, Claude with GitHub access)

Clone the repo or download it as a ZIP (green **Code** button → **Download ZIP**). Then tell your agent:

> Read `prompts/00-kickoff.md` and follow it. Walk me through each prompt file in order. Use the files in `reference/` and `templates/` as you go.

---

## What's in the repo

```
prompts/        The guided build, in order (00 → 09)
reference/      What the agent consults: architecture, guardrails, the data model,
                the voice tool catalog, the mission lifecycle
templates/      Blank Jarvis Profile, example config, the brief and runner prompt templates
examples/       A worked example: a day with Jarvis (fictional)
PILOT.md        Test status by AI tool, and how to report a pilot run
CHANGELOG.md    What changed and when
```

## Architecture at a glance

```
 You (voice / tap)
       │
       ▼
 ┌──────────────────────────┐        reads / writes        ┌──────────────────────────┐
 │  Mission control page    │ ───────────────────────────▶ │  Dashboard database      │
 │  + Voice Jarvis (tools)  │                               │  latest · config ·       │
 └──────────────────────────┘                               │  settings · missions ·   │
                                                            │  actions · history ·     │
 ┌──────────────────────────┐  daily, writes "latest"       │  changes · backups ·     │
 │  Morning brief (sched.)  │ ────────────────────────────▶ │  changelog               │
 │  fitness files · Gmail · │                               └──────────────────────────┘
 │  web news → email to you │                                          ▲
 └──────────────────────────┘                                          │ picks up queued
 ┌──────────────────────────┐  hourly, reads/writes "missions"         │ missions
 │  Mission runner (sched.) │ ─────────────────────────────────────────┘
 │  → doc / sheet / page /  │
 │    email to you only     │
 └──────────────────────────┘
 Your PC: a sync script writes fitness data to a local folder each morning (optional)
```

More detail in [`reference/architecture.md`](reference/architecture.md).

## What you'll end up with

Typical result after an afternoon:

- A private **mission control** page you open on your phone or laptop
- A **morning brief** in your personal inbox and on the dashboard: recovery trend vs your own baseline, training volume vs targets, 1–3 news items per topic with links, one original practice question, and three ranked priorities with the evidence behind each
- **Voice Jarvis** you can ask "what's my top priority?", "quiz me", "how did yesterday's ride go?" or "queue a mission to research…"
- A **mission runner** that turns those queued missions into docs, sheets or pages within the hour
- A **changelog** of everything Jarvis did and every change you approved

## Tested with

Built and tested end to end with **Claude** (Dec 2026): artifacts with a database, scheduled tasks, Gmail and Docs connectors, and a Windows PC folder linked through the Claude desktop app. Other agents are expected to work for the conversation steps but haven't been piloted — see [`PILOT.md`](PILOT.md).

## Not professional advice

Jarvis produces summaries and suggestions, not medical, legal or financial advice. If your data shows something that worries you, talk to a professional.

## Contributing

Ideas welcome — especially new voice tools, mission types and pilot results. See [`CONTRIBUTING.md`](CONTRIBUTING.md). Never commit your filled-in profile, config, tokens or any personal data.

## License

MIT — see [`LICENSE`](LICENSE).
