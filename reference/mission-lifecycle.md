# Mission Lifecycle

```
queued ──▶ running ──▶ done
   │          │  └───▶ failed
   │          └──────▶ needs_approval ──▶ approved ──▶ running ──▶ done / ready_to_push
   │                         └──(3 days)──▶ declined
   └──▶ on_hold / cancelled   (set by me)
```

## Mission document
`{id, at, atIso, title, instructions, category, output, email, quote, status, startedAt?, finishedAt?, approval?: {reason, at}, result?: {summary, detail, links[], sources[], file, patch?}, heard?}`

- `summary` — ≤60 words, written to be spoken; says where the result is.
- `detail` — readable plain text, ≤6000 characters.
- `links` — every deliverable, main one first (`doc`, `sheet`, `page`, `github`, `link`).
- `sources` — https only.

## Statuses the runner must leave alone
`on_hold`, `ready_to_push`, `done`, `failed`, `cancelled`, `declined`.

## What needs approval
- Writing, moving or editing files outside the runner's output folder
- Any change to a code repository (prepared as a patch first)
- Anything that can't be undone

The approval reason states exactly what will happen. After approval the runner does exactly that — nothing more.

## Duplicates
If two queued missions ask for the same thing, handle one and finish the other pointing to it.

## Repository changes (two-key flow)
1. Runner (no credentials) clones the public repo, makes the change, scans the staged diff for secrets and personal data, saves the patch and sets `needs_approval`.
2. I read the summary and approve.
3. Runner re-checks the patch still applies and sets `ready_to_push`.
4. I ask my interactive AI chat (which has repository access) to push it.
