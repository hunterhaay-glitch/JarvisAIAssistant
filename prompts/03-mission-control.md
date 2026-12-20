# 03 — Mission Control (the dashboard and its database)

> Paste everything below the line after step 02. Give the agent `reference/data-model.md`.

---

**Step 3: Build my private mission-control page.** This is Jarvis's system of record: everything the brief, the voice and the runner know is stored here.

### Build
1. Publish **one private, self-contained page** (in Claude: an artifact with a database). Dark, readable on a phone. Keep it private; I decide later whether to share anything.
2. Create the database collections from `reference/data-model.md`. Start with: `jarvis/latest`, `jarvis/config`, `jarvis/settings`, `history`, `actions`, `missions`, `changes`, `backups`, `changelog`.
3. Sections on the page, top to bottom:
   - **Objectives** with progress bars (computed with my formulas from step 01 — show the formula on tap)
   - **Today's 3 priorities**, each with evidence and "if ignored…", and a DONE button that writes to `actions/<date>`
   - **Vitals** (readiness trend, sleep, HRV, resting HR vs my baseline) and **Training** (volume vs targets, load ratio)
   - **Feeds** (newsletters, my news topics) with source, date and link
   - **Study coach**: today's question, tap to reveal the answer, DONE when answered
   - **Missions**: queue, status, results with links; an approve/decline control for anything waiting
   - **Changelog**: the last 20 entries
4. Where data is missing, show UNAVAILABLE — never placeholder numbers.

### Controls on the page
- `jarvis/config` (phase, domains studied, exam date) is edited by me on the page; agents only read it.
- Every write the page makes on my behalf adds a `changelog` entry.
- No external scripts or trackers on the page.

### Test
Seed `jarvis/latest` with a clearly fake sample (labelled SAMPLE), check every section renders on my phone, then clear it.

### Finish
1. Add the dashboard link (private) and collections to the profile.
2. Output the updated **Jarvis Profile**.
3. Tell me to paste **`04-voice-jarvis.md`** next.
