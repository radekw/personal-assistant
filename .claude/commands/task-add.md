Add a new task. Arguments: `$ARGUMENTS` (optional — task description or partial details).

Collect the following information, using `$ARGUMENTS` as a starting point. Ask for anything missing:

1. **Description** — what is the task? (required)
2. **Priority** — P1, P2, or P3 (required; ask if not provided)
3. **Project** — which project does this belong to? (required; use "general" if no specific project)
4. **Due date** — optional; accept relative ("next friday", "end of month") or absolute (`YYYY-MM-DD`)

Once all required fields are collected:
- Normalize any relative due date to absolute `YYYY-MM-DD`.
- Determine the target file: `tasks/<project>.md`.
- If the file does not exist, create it from this template:

```
---
project: <project>
priority: <highest task priority>
active_count: 0
tags: []
updated: YYYY-MM-DD
---

## Active

## Done
```

- Append the new task to the `## Active` section:
  `- [ ] [P?] Description (due: YYYY-MM-DD)` — omit due date if not provided.

- Update `.assistant/task-index.md`: add a row for the new task. Keep the table sorted (overdue/soonest due first, then by priority).

- If there is an open daily file for today (`daily/YYYY-MM-DD.md`), ask the user: "Add this task to today's daily file too?" If yes, append it to the `## Tasks` section.

Confirm by printing the task as it was written.
