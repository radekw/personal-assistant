Start the week. Read the following files:
- `.assistant/session-context.md`
- `.assistant/task-index.md`
- `.assistant/project-index.md`
- `goals/YYYY.md` (current year)

Determine the current ISO week number and year (e.g. `2026-W14`).

If `weekly/YYYY-WNN.md` already exists for this week, do not overwrite — show the user what's there.

**Goal gap analysis:** For each G1 goal in `goals/YYYY.md`, check whether there are active tasks or projects that contribute to it. Flag any G1 goals with no active work. Do the same for G2 goals. Report gaps clearly.

Ask the user: "What is your primary focus this week?" (one sentence). Use their answer as the weekly goal; if they don't provide one, derive it from the highest-priority work with G1 alignment.

Create `weekly/YYYY-WNN.md`:

```
---
week: YYYY-WNN
type: weekly
goals_served: [list goal labels]
updated: YYYY-MM-DD
---

## Weekly Goal

(user's stated focus or derived focus)

## Goal Alignment

### Covered this week
(list G1/G2 goals with tasks/projects contributing)

### Gaps — no active work
(list G1/G2 goals with nothing planned this week — flag these clearly)

## Key Tasks This Week

(top tasks by project, grouped under project headings, sorted by priority and due date)

## Milestones Due This Week

(any project milestones with due dates in this calendar week)

## Notes

```

Update the `## This Week's Focus` field in `.assistant/session-context.md` with the weekly goal text.

Print a summary to the user: weekly goal, goal gaps to address, and this week's top 5 tasks.

---

## Final step — Append to activity log

Append one row to `.assistant/log.md`:
```
| YYYY-MM-DD | week-start | created weekly/YYYY-WNN.md — N goal gaps flagged |
```
