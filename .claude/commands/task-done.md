Mark a task as complete. Arguments: `$ARGUMENTS` (task description or partial match).

Steps:

1. Read `.assistant/task-index.md`.
2. Find rows where the task description contains `$ARGUMENTS` (case-insensitive).
3. If no matches: tell the user, suggest checking the task index or using `/recall-notes`.
4. If multiple matches: list them with project and due date, ask the user which to mark done.
5. If exactly one match: confirm with the user before marking done (show the task description and project).

Once confirmed:
- Open the task's file (from the `file` column in the index).
- Find the exact task entry in `## Active` **by its description text**.
- Change `- [ ]` to `- [x]` and append `(done: YYYY-MM-DD)` using today's date.
- Move the entry from `## Active` to `## Done`.
- Update the `updated:` and `active_count:` frontmatter fields.

Update `.assistant/task-index.md`: remove the completed task's row.

If there is an open daily file for today (`daily/YYYY-MM-DD.md`) and the task appears in its `## Tasks` section, mark it done there too (`- [x]`).

Print confirmation: task description, project, and done date.
