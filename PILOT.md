# Pilot status & test log

An assistant is only as good as its worst day. This page records what's been tested, with what, and what broke.

## Status by AI tool

| AI tool | Conversation steps (00–02, 08, 09) | Dashboard + database (03) | Voice tools (04) | Scheduled brief & runner (05–06) | Approvals (07) | Last tested |
|---|---|---|---|---|---|---|
| Claude (web / desktop / mobile) | ✅ Tested | ✅ Tested (artifact with database) | ✅ Tested | ✅ Tested (scheduled tasks + Gmail + Docs connectors) | ✅ Tested | Dec 2026 |
| ChatGPT | ⬜ Not piloted | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Gemini | ⬜ Not piloted | ⬜ | ⬜ | ⬜ | ⬜ | — |
| Claude Code / Cursor (Option B) | ⬜ Not piloted | ⬜ | ⬜ | ⬜ | ⬜ | — |

Legend: ✅ tested and working · ⚠️ works with caveats · ❌ doesn't work · ⬜ not yet tested

## Run a pilot (an afternoon)

1. Follow the README, Option A, from `00-kickoff.md` through `07-approvals-and-change-control.md`.
2. Note every place where the agent asked something confusing, an instruction didn't match what you saw, the agent claimed a capability it didn't have, or a brief or mission result contained anything wrong or made up.
3. Let the schedules run for at least 3 days, and queue at least 2 missions.
4. Report back with the template below (open an issue). **No personal data.**

```
AI tool + plan:
Data sources used:
Pieces built (dashboard / voice / brief / runner / approvals):
What worked:
What broke or confused (step + description):
Anything wrong/made up in a brief or mission (describe, no personal numbers):
Time taken:
```

## Exit criteria for marking a tool ✅
- Completed 00–07 without the maintainer's help
- At least 3 morning briefs delivered on time with no invented data
- At least 2 missions delivered, and one approval-gated change approved and undone successfully
