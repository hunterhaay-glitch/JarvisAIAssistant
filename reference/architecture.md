# Architecture

| | |
|---|---|
| **Owner** | Repo maintainer |
| **Last reviewed** | 20 December 2026 |
| **Next review** | March 2027 |

Jarvis is five parts around one system of record.

## 1. Mission control (system of record)
A private web page with its own small database (in Claude: an artifact that declares a database). It is the **only** shared state. Everything else reads from it and writes to it, with a version check on every write so two writers never silently overwrite each other.

## 2. Voice Jarvis (front end)
Runs inside the page. It answers from the database and acts only through a fixed list of tools (`reference/tool-catalog.md`). It never sends email, never changes connections and never deletes. Anything long becomes a mission.

## 3. Morning brief (daily batch job)
A scheduled agent run, ~30 minutes after the data sync:
`load state → scout (fitness, newsletters, news) → coach (study question) → advisor (3 priorities) → update mission control → email me`.
Fixed HTML template for the email, so the model fills content but doesn't redesign the layout each day. The original build saves the brief JSON to the PC and runs a small Python renderer (`render_brief.py brief.json brief.html`) that builds a table-based layout with inline styles and `bgcolor` attributes, because Gmail strips most CSS; the agent then sends that file.

## 4. Mission runner (on-demand batch job)
A scheduled agent run, hourly in waking hours. Picks up `queued`/`approved` missions, does the work, delivers to me, and stops at the approval gate for anything that writes outside its output folder, touches a repository or can't be undone. See `reference/mission-lifecycle.md`.

## 5. Data sync (optional, on your PC)
A script run by the OS scheduler each morning pulls your fitness data into local files: one Markdown file per day and per activity, plus compact JSON summaries for the agents. A one-click "sync now" batch file (it just triggers the scheduled sync task) and a one-off "backfill history" batch file (asks how many days to pull) are handy. A second small script condenses the full history into `athlete_summary.json` (targets, weekly volume, load ratio, tests, race countdown) and `workouts_recent.json` (last 60 days). Credentials stay in a local file outside any repo.

## Data flow

| From | To | What | Access |
|---|---|---|---|
| Fitness account | PC folder | Daily metrics, activities | Read (sync script) |
| PC folder | Brief, runner | Summaries | Read; runner writes only to its output folder |
| Email inbox | Brief | Named newsletters | Read |
| Brief / runner | Email | Brief, mission results | Send to **my address only** |
| Brief | Mission control | `latest`, `history` | Write |
| Voice | Mission control | `actions`, `missions`, `changes` | Write (logged) |
| Runner | Mission control | `missions`, `changelog` | Write |
| Me | Mission control | `config`, approvals | Write |
| Runner | Code repository | Prepared patch only | No credentials; push happens later from my chat after approval |

## Why this shape
- **One system of record** makes it auditable: the changelog tells you who did what.
- **Narrow front end, powerful back end:** the thing you talk to casually has the least power; the thing with power runs on a fixed, reviewed prompt.
- **Batch jobs start fresh** every run — no drift from long conversations; the prompt is the control.
