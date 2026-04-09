Find and display notes. Arguments: `$ARGUMENTS` (tag, category, topic keyword, or project name).

Steps:

1. Read `.assistant/notes-index.md`.
2. Parse `$ARGUMENTS` to determine match type:
   - **Category** (e.g. `decision`, `research`, `reference`): match `category` column exactly.
   - **Tag** (e.g. `k8s`, `networking`): match against `tags` column (substring, case-insensitive).
   - **Project** (e.g. `platform-infra`): match `tags` or `summary` for project name.
   - **Keyword** (anything else): match against `summary` column (substring, case-insensitive).
   - **Mixed** (e.g. `decision networking`): apply all applicable filters.
3. If no arguments: list the 10 most recent notes.

**If no matches:** tell the user and suggest broadening the search or checking the category spelling.

**If one match:** read and display the full note file.

**If multiple matches:** list the matches as a numbered summary:
```
1. 2026-03-20 [decision] networking, k8s — Why we chose cilium over calico
2. 2026-03-15 [research] k8s, autoscaling — Node pool autoscaling options compared
```
Then ask: "Which would you like to open?" Open the selected file.
