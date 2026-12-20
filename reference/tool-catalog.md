# Voice Tool Catalog

Each tool lists what it reads, what it writes, and whether it needs approval. Add new tools in the same shape.

| Tool | Says / does | Reads | Writes | Approval |
|---|---|---|---|---|
| `get_priorities` | Today's 3 priorities with evidence | `jarvis/latest.advice` | — | No |
| `mark_done` | Marks a priority or the study question done | — | `actions/<date>`, changelog | No |
| `get_progress` | Objective progress and what moves it | `jarvis/latest.objectives`, `jarvis/config` | — | No |
| `get_vitals` | Recovery vs baseline, training vs targets | `jarvis/latest.vitals`, `.training` | — | No |
| `quiz_me` | Asks today's question (or a new original one), checks the answer, explains | `jarvis/latest.coach` | `actions/<date>` when answered | No |
| `get_workout` | Details of a workout by date or sport | `jarvis/workouts` | — | No |
| `get_news` | Reads headlines from today's feeds | `jarvis/latest.feeds` | — | No |
| `queue_mission` | Turns a request into a mission brief | — | `missions/<id>`, changelog | No (the runner gates risky work) |
| `mission_status` | Status and spoken summary of missions | `missions` | `heard: true` | No |
| `approve_mission` | Approves a waiting mission when I say so explicitly | `missions/<id>` | status `approved`, changelog | **It is the approval** |
| `propose_setting_change` | Proposes a change to settings | `jarvis/settings` | `changes/<id>` | Yes — applied only after approval |

## Never give voice
Sending email, changing connectors or schedules, deleting anything, writing files on the PC, repository access.
