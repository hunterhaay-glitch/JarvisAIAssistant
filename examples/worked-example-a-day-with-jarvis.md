# Worked Example — A day with Jarvis

**Fictional composite user.** The setup pattern is real and has run daily since December 2026; the person and all numbers are invented so no real goals or health information are shown.

## The user ("Alex", fictional)
- Works in technology risk, US Central time
- Objectives: a full-distance triathlon in about 18 months; a professional IT audit certification
- Data: a fitness watch synced each morning to a folder on a personal PC; two newsletters

## The setup
| Piece | Choice |
|---|---|
| Sync | PC script at 5:10 AM writes daily and activity files plus two JSON summaries |
| Morning brief | Scheduled task at 5:40 AM; fixed HTML template; email to Alex only |
| Mission control | Private page with a database; Alex opens it on a phone |
| Voice | Mic on the page; 11 tools from the catalog |
| Mission runner | Scheduled task hourly 6 AM–10 PM |

## 05:40 — The brief
- **Vitals:** sleep and HRV slightly below Alex's own 7-day average (illustrative values only).
- **Training:** bike hours behind the weekly target; load ratio within the normal range.
- **Feeds:** one newsletter item, two professional news items, one AI tools item — each with a link.
- **Coach:** one original question on IT governance.
- **Priorities:** (1) easy ride, not intervals — recovery is down; (2) 20 minutes on the governance domain; (3) book the exam date.

## 07:15 — Voice
> "What's my top priority?" → reads priority 1 with its evidence.
> "Quiz me." → asks the question; Alex answers B; Jarvis explains why C is best; marks the coach item done.

## 12:30 — A mission
> "Queue a mission to compare three spaced-repetition apps for exam study and email me."

The voice assistant writes a clear brief to `missions/…` with output `auto` and email on.

## 13:23 — The runner
Picks it up, researches, writes a doc with a comparison table and sources, emails Alex a link, sets `done` and logs it. Later, Alex asks "mission status?" and Jarvis reads the spoken summary.

## 18:00 — A change
> "Make the brief skip markets news on weekends." → `changes/…` proposed. Alex taps Approve; the old setting goes to `backups/…`; the change is applied and logged. Undo is one tap away.

## What made it work
- One system of record and a changelog for everything
- Hard rules at the top of every prompt
- Approval gates for anything that changes Jarvis or leaves its sandbox
