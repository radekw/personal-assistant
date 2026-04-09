Read `.assistant/session-context.md` and `.assistant/task-index.md`.

Check `tasks/recurring.md` for any recurring tasks due today. Match entries by the `every:` field against today's day of week and date (e.g. "monday", "friday", "1st").

Score and rank all open tasks from the task index using this priority order:
1. **Overdue** — past their due date (most urgent)
2. **Due today** — due date equals today
3. **Goal alignment** — tasks in projects linked to G1 goals rank above G2/G3/unaligned
4. **Project priority** — tasks in P1 projects rank above P2/P3 projects
5. **Task priority** — P1 tasks above P2, P2 above P3
6. **Age** — older open tasks surface above newer ones

Select approximately the top 10 tasks (always include all overdue and due-today tasks even if that exceeds 10). Add any recurring tasks due today at the end.

If `daily/YYYY-MM-DD.md` already exists for today, do not overwrite it — tell the user it exists and offer to show it.

Otherwise, create `daily/YYYY-MM-DD.md` with the following structure:

```
---
date: YYYY-MM-DD
type: daily
tags: [daily]
---

## Focus

(one-line intention for the day — derive from the top priority task or ask the user)

## Tasks

(ranked task list — one line per task in format: `- [ ] [P?] Description ([[project]], due: YYYY-MM-DD)`)
(add overdue marker for past-due tasks: `⚠ overdue`)

## Meetings

<!-- Add meeting blocks during the day:
### Meeting Title
attendees: [[name1]], [[name2]]

Notes here -->

## Notes

<!-- Free-form: research snippets, things to remember, references -->

## End of Day

<!-- Filled in by /day-end -->
```

After creating the file, print a brief briefing to the user:
- **Overdue:** list any overdue tasks with how many days overdue
- **Today's top priorities:** the top 3–5 tasks from the ranked list
- **Goal alignment:** a one-line note on which G1/G2 goals today's work serves
- **Recurring tasks added:** list any recurring tasks included today

---

## Final step — Append to activity log

Append one row to `.assistant/log.md`:
```
| YYYY-MM-DD | day-start | created daily/YYYY-MM-DD.md — N tasks ranked, N recurring added |
```
