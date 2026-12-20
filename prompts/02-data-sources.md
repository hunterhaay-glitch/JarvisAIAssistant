# 02 — Data Sources (connect and test the feeds)

> Paste everything below the line after step 01. For fitness devices, the sister repo [AverageAIAthlete](https://github.com/hunterhaay-glitch/AverageAIAthlete) has a full connection matrix.

---

**Step 2: Connect the data Jarvis needs, and prove each feed works.** Don't rely on a feed you haven't tested.

### Inventory
Ask me which of these I want, then propose the simplest connection for each:

| Source | Typical path | Least access |
|---|---|---|
| Fitness device (sleep, HRV, resting HR, workouts) | A hosted connector in my AI app, or a sync script on my personal PC that writes files to a folder the AI can read | Read-only |
| Newsletters | Email connector, searching only named senders | Read + send to me only |
| News | The AI's web search | — |
| Files on my PC | A linked folder (desktop app) | Read; write only into one output folder |
| Documents | Docs/Sheets connector or the AI's own docs | Create my own docs only |

### If I choose a PC sync script (advanced)
Help me design — not install — a script that runs every morning via the OS scheduler and writes:
- one Markdown file per day (sleep, HRV, resting HR, readiness),
- one Markdown file per activity,
- a compact `athlete_summary.json` (targets, weekly volume, load ratio, recent tests, race date) and `workouts_recent.json` (last 60 days, per-workout detail).
How the original build did it (Windows, Garmin): a Python script using the open-source `garminconnect` library (version pinned in `requirements.txt`), run read-only by a Windows Task Scheduler task each morning; a `run_sync_now.bat` that simply triggers that task on demand; and a `backfill_history.bat` that asks how many days to pull (default 90) and runs the script once.
Rules: credentials live in a local file outside any repo; the script never deletes data; summaries carry a `generated` timestamp so Jarvis can tell when the sync didn't run. If I want to use an open-source library for my device's data, help me check it first (maintainer, recent activity, license, what it stores) and remind me to read my device provider's terms.

### Connection test
For each source, pull and show me — from real data, not memory:
- Freshness: the newest date you can see
- 3 sample values (e.g. last night's sleep, yesterday's workout, the newest newsletter subject)
- Gaps: anything I asked for that you can't see

### Finish
1. Mark each source "tested [date]" in the profile, and record gaps under Open items.
2. Output the updated **Jarvis Profile**.
3. Tell me to paste **`03-mission-control.md`** next.
