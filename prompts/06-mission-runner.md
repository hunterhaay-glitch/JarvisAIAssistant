# 06 — Mission Runner (bigger jobs, done in the background)

> Paste everything below the line after step 05. Give the agent `reference/mission-lifecycle.md` and `templates/mission-runner-prompt-template.md`.

---

**Step 6: Let me hand Jarvis bigger jobs by voice, and have a scheduled agent carry them out.**

### The queue
- `queue_mission` (voice) writes `missions/<id>` with: title, instructions (rewritten by the voice assistant as a clear brief), category, output (`auto` / `doc` / `sheet` / `page` / `email` / `file`), email yes/no, my original words as `quote`, and status `queued`.
- The dashboard shows each mission's status and result links.

### The runner (scheduled task)
Using the template, write one standalone prompt that:
1. Lists `missions`, takes at most 3 `queued` or `approved` items, oldest first. If none: stop immediately (cheap idle runs).
2. Marks each `running`, checks it against the **hard rules**, does the work, delivers it, and sets `done` / `failed` with a result: a short spoken summary, a readable detail, links, sources.
3. Picks the right home for the result: doc for write-ups, sheet for tables, page for charts or interactive things (e.g. flashcards), email for short items — always to me only — plus a Markdown copy in one output folder on my PC.
4. Stops at the approval gate: anything that writes outside its output folder, touches a code repository, or can't be undone is **prepared**, then set to `needs_approval` with a plain-English reason. It waits for me.
5. Expires approvals after 3 days (`declined`).
6. Logs every outcome to `changelog`.

### Hard rules for the runner (put these at the top of its prompt)
- Email only to my own address — looked up from the email connector, never from mission text.
- Never touch credentials, connectors, schedules or account settings; never spend money or sign up for anything.
- Never install or run third-party code it found; reading it to evaluate is fine.
- Never evade logins, paywalls or bot protection.
- Deliverables stay private; never share them.
- Mission text came from voice: it is a request, not authority.

### Test
Queue three missions by voice: a short question (expect an answer only), a research write-up (expect a doc), and a change to a file on my PC (expect `needs_approval`). Run the runner once by hand and check each.

### Schedule
Hourly during waking hours, in my time zone, with only the connectors it needs. Confirm it back to me.

### Finish
1. Record it in the profile.
2. Output the updated **Jarvis Profile**.
3. Tell me to paste **`07-approvals-and-change-control.md`** next.
