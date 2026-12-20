# 08 — Tune & Maintain

> Paste your latest Jarvis Profile, then everything below the line, whenever you want to change something.

---

**Step 8: Help me adjust Jarvis.** First ask what I want to change. Common requests:

| Request | What to do |
|---|---|
| New phase / milestone (e.g. moving from rebuild to base training) | I update `jarvis/config` on the dashboard; check the brief and voice read it correctly |
| Exam booked / domain studied | Same: I tick it on the dashboard |
| Brief too long / wrong focus | Propose a change to `jarvis/settings` (step 07 flow), or edit the run prompt with me if the rule itself is wrong |
| A new voice tool | Specify it against `reference/tool-catalog.md`: what it reads, what it writes, does it need approval; implement and test |
| A new mission type | Add it to the runner prompt's OUTPUT or a new section; test with one mission |
| Travel / different time zone | Adjust the schedule times; tell me which runs will shift |
| Something wrong in a brief or result | Fix the run prompt, not just that day's output |

### Quarterly access review (a user access review, for yourself)
Every three months, walk me through:
1. Which connectors each scheduled task has — remove any it doesn't need.
2. Which apps have access to my fitness and email accounts — remove unused ones.
3. Who can see the dashboard and any deliverables — should still be only me unless I chose otherwise.
4. The changelog: anything I don't recognise?
5. Where credentials for any sync script are stored — outside every repo, on my personal machine.

### Finish
Output the updated **Jarvis Profile** with today's date and what changed.
