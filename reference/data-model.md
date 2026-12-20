# Data Model (dashboard database)

Collections and documents. Field names are suggestions; keep them stable once agents depend on them.

| Path | Written by | Read by | Contents |
|---|---|---|---|
| `jarvis/latest` | Morning brief | Page, voice | `updated`, `objectives[]`, `status[]`, `vitals{}`, `training{}`, `feeds[]`, `inbox{}`, `advice[3]`, `unacted[]`, `coach{}` |
| `jarvis/config` | **Me** (on the page) | Everyone | Current phase, study domains ticked, exam date |
| `jarvis/settings` | Approved changes only | Brief, voice | Style notes for the brief (ranked below hard rules) |
| `jarvis/workouts` | Morning brief | Voice | Recent workouts, copied as-is from the sync |
| `history/<date>` | Morning brief | Brief | That day's advice and study domain (for rotation) |
| `actions/<date>` | Page / voice | Brief | `{done: ["a0","a1","a2","coach"]}` |
| `missions/<id>` | Voice (create), runner (progress) | Page, voice | See `mission-lifecycle.md` |
| `changes/<id>` | Voice (propose), me (approve) | Page | Proposed setting change: path, old, new, status |
| `backups/<timestamp>` | Apply step | Undo | Copy of the value before a change |
| `changelog/<timestamp>_<type>` | Everyone | Page, me | `{at, type, id, description, by}` |

## Rules
- Every write to an existing document passes the version you last read; on conflict, re-read and retry.
- Agents never write `jarvis/config`, `jarvis/settings`, `actions`, `changes` or `backups` directly.
- Missing values are `null` and shown as UNAVAILABLE.
- Example structures with fake values: `templates/config.example.json`.
