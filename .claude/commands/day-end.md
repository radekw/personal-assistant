Read today's `daily/YYYY-MM-DD.md`. If the file does not exist, stop and tell the user — suggest running `/day-start` first.

This command is **idempotent**: it is safe to re-run if interrupted. Process each section in order.

---

## Step 1 — Sync tasks back to task files

For each task in the `## Tasks` section of the daily file:
- Determine which `tasks/<project>.md` file owns the task (from the `[[project]]` wikilink or context).
- Find the exact matching task entry in the task file **by its description text** and update it in place — never append a new copy.
- If the task is checked `[x]`: mark it `done: YYYY-MM-DD` (today's date) and move it to the `## Done` section of the task file.
- If the task is still open `[ ]`: leave it in `## Active` unchanged (just update due date if it was relative).
- Normalize any relative due dates (e.g. "next friday", "in 2 weeks") to absolute `YYYY-MM-DD` format.
- If a task exists in the daily file but not yet in any task file (newly added today), create the entry in the appropriate `tasks/<project>.md`.

---

## Step 2 — Extract meetings to meeting files

For each `### Heading` block under `## Meetings` in the daily file:
- Create `meetings/YYYY-MM-DD-<slug>.md` where slug is a lowercase hyphen-separated version of the heading.
- Infer frontmatter: tags (from content), attendees (from `attendees:` line), project (from context or wikilinks), summary (one-sentence summary of key outcome).
- File format:

```
---
date: YYYY-MM-DD
type: meeting
tags: [inferred, tags]
attendees: [[[name1]], [[name2]]]
project: [[project-name]]
summary: One-sentence outcome summary
---

## Notes

(full notes from the daily file block)

## Actions

(any action items mentioned — format: `- [ ] [[person]] Action description (due: YYYY-MM-DD)`)
```

- For each attendee, update their `people/<name>.md` file: append a wikilink to this meeting under `## Meeting History`. Create the people file from template if it does not exist.

---

## Step 3 — Extract notes to note files

For each distinct note or snippet under `## Notes` in the daily file:
- Infer the category: `decisions`, `research`, or `reference` based on content.
- Create `notes/<category>/<topic-slug>.md` with inferred frontmatter (tags, project, summary).
- If a note is just a one-liner reference or reminder that doesn't warrant its own file, skip it.

---

## Step 3b — Update synthesis pages

After extracting meetings and notes, check `notes/synthesis/` for pages whose topic overlaps with today's content:
- For each synthesis page found, append any new references (new meeting or note wikilinks) to its `## Sources` section and update the `updated:` frontmatter date.
- If no synthesis page exists for a topic but that topic now appears in 3 or more distinct files across the knowledge base (notes, meetings, projects), create `notes/synthesis/<topic-slug>.md` from this template:

```
---
type: synthesis
topic: <topic>
tags: [relevant, tags]
updated: YYYY-MM-DD
sources: [path/to/source1, path/to/source2, path/to/source3]
---

## Summary

Accumulated synthesis of everything known about this topic.

## Key Points

- (synthesized across all sources)

## Open Questions

- (gaps or contradictions)

## Sources

- [[path/to/source1]] — one-line annotation
- [[path/to/source2]] — one-line annotation
- [[path/to/source3]] — one-line annotation
```

---

## Step 4 — Update project files

For each project whose tasks changed today:
- Update the `updated:` and `task_count:` fields in `projects/<project>.md` to reflect current open task count.
- If any meeting extracted today (Step 2) recorded decisions for this project, append them to the `## Key Decisions` section of `projects/<project>.md` in the format: `- YYYY-MM-DD: <decision summary> → [[meetings/YYYY-MM-DD-slug]]`.

---

## Step 5 — Rebuild all indexes

Rebuild these four files from scratch by scanning all live data files:

**`.assistant/task-index.md`** — scan all `tasks/*.md` files, collect every open task from `## Active` sections:
```
| priority | due | task | project | file |
```
Sort by: overdue first, then by due date ascending, then by priority.

**`.assistant/project-index.md`** — scan all `projects/*.md` files:
```
| priority | project | status | open_tasks | file |
```
Sort by priority then project name.

**`.assistant/meeting-index.md`** — scan all `meetings/*.md` files for frontmatter:
```
| date | summary | tags | attendees | file |
```
Sort by date descending (newest first).

**`.assistant/notes-index.md`** — scan all `notes/**/*.md` files for frontmatter:
```
| date | category | tags | summary | file |
```
Sort by date descending.

---

## Step 6 — Archive old data

- For each task file in `tasks/`, move any `## Done` entries where `done:` date is older than 30 days into the corresponding `archive/tasks/<project>.md` file (create it if needed, preserving the same `## Done` section format).
- Move any `daily/YYYY-MM-DD.md` files older than 90 days to `archive/daily/`.

---

## Step 7 — Rebuild session context

Rewrite `.assistant/session-context.md` with:
- `updated:` today's date
- **Goals summary** — one line per active goal from `goals/YYYY.md`, grouped by category
- **Active Projects** — top projects by priority with open task count and next due date, with goal links
- **Overdue Tasks** — any tasks past their due date
- **This Week's Focus** — preserve the current value (do not overwrite unless empty)
- **Recent Decisions** — any new decision notes created today, plus up to 5 most recent existing entries

---

## Step 8 — Write End of Day summary

Append a brief summary under `## End of Day` in today's daily file:
- Tasks completed count / total
- Meetings extracted (names)
- Notes saved (count and categories)
- Any overdue items still pending
- One-line reflection on goal progress if notable

---

## Final step — Append to activity log

Append one row to `.assistant/log.md`:
```
| YYYY-MM-DD | day-end | N tasks synced, N meetings extracted, N notes saved, N synthesis pages updated |
```
