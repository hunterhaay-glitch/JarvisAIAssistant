# 07 — Approvals & Change Control

> Paste everything below the line after step 06.

---

**Step 7: Make every change to Jarvis itself go through approval, with a backup and an undo.** In audit terms: change management on your own assistant.

### Settings changes (voice → proposal → approval → apply)
1. `propose_setting_change` writes `changes/<id>` with: what would change, the old value, the new value, who proposed it, status `proposed`. It changes nothing yet.
2. The dashboard shows proposals with Approve / Decline. Voice can approve only when I say so explicitly ("approve change …").
3. On approval: write a copy of the current value to `backups/<timestamp>`, apply the change, set the proposal `applied`, add a `changelog` entry.
4. **Undo:** restore from the matching backup, log it.
5. Some things can never be changed by proposal: the email recipient, the hard rules, connectors and schedules. Those I change myself, in the AI app.

### Mission approvals
- Missions in `needs_approval` show the exact reason ("Create 12 files in repo X: …"). I approve by voice or tap; the runner then does exactly that and nothing more.
- For code repositories: the runner prepares a patch file and a summary; the push happens later from my own interactive chat after I've read it. The scheduled runner never holds repository credentials.

### Evidence
Add a "Controls" panel to the dashboard showing: pending approvals, last 5 applied changes with backup links, and the last runner and brief run times.

### Test
Propose "make the brief shorter" by voice → approve → check the backup exists → undo → check it's restored.

### Finish
1. Record approvals and backup design in the profile under Controls.
2. Output the updated **Jarvis Profile**.
3. Tell me: "Jarvis is live. Use `08-tune-and-maintain.md` to change things and `09-offboarding.md` to pause or shut it down." Optionally invite me to report a pilot run (`PILOT.md`, no personal data).
