Report completed tasks over a time period. Arguments: `$ARGUMENTS` (e.g. `last week`, `this month`, `2026-03-01 to 2026-03-24`, `march`).

Steps:

1. Parse `$ARGUMENTS` into a start and end date (inclusive). If no arguments, default to the current calendar week. Supported formats:
   - `today` — just today
   - `yesterday` — just yesterday
   - `last week` — Mon–Sun of the previous calendar week
   - `this week` — Mon to today
   - `last month` — full previous calendar month
   - `this month` — 1st of this month to today
   - `YYYY-MM-DD to YYYY-MM-DD` — explicit range
   - Month name (e.g. `march`, `march 2026`) — full calendar month

2. Scan all `tasks/*.md` files and `archive/tasks/*.md` files. Collect every task entry where:
   - The task has `[x]` (done) checkbox AND
   - The `done: YYYY-MM-DD` date falls within the parsed range.

3. Group results by project. Sort projects by priority (P1 first). Within each project, sort by done date descending.

4. Display the report:

```
Completed tasks: YYYY-MM-DD to YYYY-MM-DD
Total: N tasks across M projects

### Project Name (P1)
- [P1] Task description (done: YYYY-MM-DD)
- [P2] Task description (done: YYYY-MM-DD)

### Another Project (P2)
- [P2] Task description (done: YYYY-MM-DD)
```

If no tasks were completed in the range, say so and show what the next upcoming tasks are instead.
