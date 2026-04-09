Find and display meetings. Arguments: `$ARGUMENTS` (date, date range, topic keyword, person name, or tag).

Steps:

1. Read `.assistant/meeting-index.md`.
2. Parse `$ARGUMENTS` to determine the match type:
   - **Date** (e.g. `2026-03-24`, `march 24`): match the `date` column exactly or approximately.
   - **Date range** (e.g. `last week`, `march`, `2026-03-01 to 2026-03-15`): filter rows within the range.
   - **Person** (e.g. `alice`): match the `attendees` column (case-insensitive).
   - **Tag** (e.g. `platform`, `weekly`): match the `tags` column.
   - **Keyword** (anything else): match against the `summary` column (substring, case-insensitive).
   - **Mixed** (e.g. `alice last week`): apply all applicable filters.
3. If no arguments: list the 10 most recent meetings from the index.

**If no matches:** tell the user and suggest broadening the search.

**If one match:** read and display the full meeting file content.

**If multiple matches:** list the matches as a numbered summary:
```
1. 2026-03-24 — Infra Sync — Q2 node pool migration timeline (platform, weekly)
2. 2026-03-20 — Cilium Review — Chose cilium over calico (platform, networking)
```
Then ask: "Which would you like to open?" Open the selected file.
