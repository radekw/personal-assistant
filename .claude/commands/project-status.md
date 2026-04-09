Show the status of a project. Arguments: `$ARGUMENTS` (project name or partial match).

Steps:

1. Read `.assistant/project-index.md`.
2. Find the row where project name matches `$ARGUMENTS` (partial, case-insensitive).
3. If no match: list all projects from the index and ask the user to clarify.
4. If multiple matches: list them and ask which one.

Once matched, read both:
- `projects/<name>.md` — for objective, milestones, decisions, people
- `tasks/<name>.md` — for open and recent done tasks

Display the following:

---
**Project:** <name>
**Priority:** P?  |  **Status:** active/paused/done
**Goals:** <linked goals from frontmatter>

**Objective:**
<content of ## Objective section>

**Open Tasks** (<count>):
<grouped by priority — P1 first>
  - [P1] Task (due: date) — overdue if applicable
  - [P2] Task

**Milestones:**
<content of ## Milestones section — mark overdue milestones>

**Recent Completions** (last 30 days):
<done tasks from ## Done with done dates in the last 30 days>

**Key Decisions:**
<last 3–5 entries from ## Key Decisions section>

**People:**
<## People section content>

**Last updated:** <updated frontmatter value>
---

If no task file exists for the project, note that and suggest running `/task-add` to create the first task.
