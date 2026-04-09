Run a health check on the knowledge base. Find degradation: broken links, stale data, index drift, and missing synthesis pages. Output a ranked checklist — the user can address or dismiss each item.

---

## Step 1 — Orphaned wikilinks

Scan all files in `tasks/`, `projects/`, `meetings/`, `notes/`, `people/` for `[[wikilink]]` patterns.
For each link, check whether the referenced file exists (try both with and without `.md` extension, and under common directories).
Report: list of broken links with the file that contains them.

---

## Step 2 — Tasks without projects

Scan all `tasks/*.md` files (except `recurring.md`) for open task lines (`- [ ]`).
Flag any task that has no `([[project]])` wikilink in its line.
Report: list of ownerless tasks with file and line.

---

## Step 3 — Stale active projects

Read `.assistant/project-index.md`. For each project with `status: active`:
- Check the `updated:` date in its `projects/<name>.md` file.
- If `updated:` is more than 30 days ago with no recent tasks in `tasks/<name>.md`: flag as stale.
Report: list of projects with last-updated date.

---

## Step 4 — Missing synthesis pages

Identify topics that appear frequently but have no synthesis page:
- For each tag that appears in 3 or more distinct files across `notes/`, `meetings/`, `projects/`: check whether `notes/synthesis/<tag>.md` exists.
- Also check for proper nouns or technology names that recur in meeting notes and task descriptions.
Flag topics with high recurrence and no synthesis page.
Report: list of candidate synthesis topics with occurrence count.

---

## Step 5 — Index drift

Check for files not listed in their corresponding index:
- Files in `meetings/` not in `.assistant/meeting-index.md`
- Files in `notes/**/*.md` (excluding `synthesis/`) not in `.assistant/notes-index.md`
- Files in `projects/` not in `.assistant/project-index.md`
Report: list of unindexed files.

---

## Step 6 — Empty or incomplete project files

Scan all `projects/*.md` files. Flag any that are missing:
- A non-empty `## Objective` section
- At least one entry in `## Milestones`
Report: list of thin project files.

---

## Step 7 — Stale session context

Read `.assistant/session-context.md`. Check the `updated:` frontmatter date.
If it is more than 3 days old, flag it as stale — suggest running `/day-end`.

---

## Output format

Present findings as a prioritized checklist, grouped by severity:

**High** (data loss risk or broken navigation):
- [ ] Orphaned wikilinks
- [ ] Index drift (files not in indexes)

**Medium** (knowledge gaps):
- [ ] Missing synthesis pages
- [ ] Tasks without projects
- [ ] Stale session context

**Low** (quality improvements):
- [ ] Stale active projects
- [ ] Empty project files

For each issue, show the specific file(s) involved so the user can act directly. If no issues are found in a category, note it as clean.
