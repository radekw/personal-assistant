# Personal Assistant - Claude Code Project Design

## Overview

A Claude Code project for daily and long-term task/work tracking with Obsidian-compatible markdown storage.

---

## Requirements

1. All data stored in markdown files compatible with Obsidian.
2. Each day starts with a new daily file containing a structured task list. User marks tasks done, adds tasks, and adds free-form notes (meeting notes, things to remember, etc.) throughout the day.
3. At end of day (command), the assistant reads the daily file and moves information into categorized memory and task lists.
4. All directories use progressive disclosure to minimize token use: frontmatter, tags, and summaries on every file.
5. Store and retrieve: tasks, meetings, teams and team members, research, notes.
6. Tasks have priority (P1–P3) and due dates (relative or absolute).
7. Projects have priorities; tasks belong to projects.
8. When starting a day, all undone tasks are considered by priority, due date, and project relationship.
9. Recall a meeting by date and/or topic.
10. Recall notes by tag or topic.
11. Report completed tasks by time period (relative or absolute date range).
12. Maintain a list of yearly goals (position, personal, project-related). The assistant must consider goal alignment at all times — when reviewing tasks, planning the day, and setting weekly focus — to ensure work stays aligned with what matters most.
13. Build a compounding knowledge base: ingest external sources (articles, papers, URLs) into structured notes, automatically creating and updating synthesis pages that accumulate cross-cutting knowledge over time.
14. Maintain an append-only activity log so the history of sessions, ingests, and operations is queryable.
15. Provide a periodic health check (lint) to catch orphaned links, index drift, stale data, and topics that warrant synthesis pages.

---

## Directory Structure

```
~/assistant/
├── CLAUDE.md               # Project context, conventions, session-start instructions
├── .claude/
│   └── commands/           # Skill files — one per slash command
│       ├── day-start.md
│       ├── day-end.md
│       ├── week-start.md
│       ├── task-add.md
│       ├── recall-meeting.md
│       ├── recall-notes.md
│       ├── report-done.md
│       └── project-status.md
├── goals/                  # One file per year: 2026.md
├── daily/                  # One file per day: 2026-03-24.md
├── weekly/                 # One file per week: 2026-W13.md
├── tasks/                  # Active tasks, one file per project or context
│   └── recurring.md        # Recurring tasks (weekly standups, etc.)
├── projects/               # One file per project
├── meetings/               # One file per meeting
├── people/                 # One file per person or team
├── ingest/                 # Drop folder for local files to ingest (gitignored — never committed)
├── notes/                  # Notes organized by category subdirectory
│   ├── research/
│   ├── decisions/
│   ├── reference/
│   └── synthesis/          # Cross-cutting topic pages (LLM-maintained, grow over time)
├── archive/                # Completed tasks, old dailies (mirrored structure)
│   ├── daily/
│   ├── tasks/
│   └── meetings/
└── .assistant/             # Indexes and session context (not user-edited)
    ├── session-context.md  # Always-loaded summary: active projects, pending tasks
    ├── task-index.md       # Flat index of all active tasks
    ├── project-index.md    # All projects with priority and status
    ├── meeting-index.md    # Date, tags, file path for each meeting
    ├── notes-index.md      # Date, category, tags, summary, file path for each note
    └── log.md              # Append-only activity log (day-start/day-end/week-start/ingest)
```

---

## CLAUDE.md

The `CLAUDE.md` file is the entry point for this Claude Code project. Claude reads it at session start. It contains:

- Instruction to always read `.assistant/session-context.md` at session start
- File format conventions (date format, tag style, wikilink patterns)
- Directory structure overview
- Rules for file naming and tag conventions

**CLAUDE.md does not define slash commands.** Commands are implemented as skill files (see below).

---

## Session Context

`.assistant/session-context.md` is rebuilt by `/day-end` and `/week-start`. It is loaded at the top of every session to give Claude immediate working context without reading all files.

```markdown
---
updated: 2026-03-24
---

## Goals 2026 (summary)
- [G1] Grow team 4→6 engineers
- [G1] k8s upgrade + workload migration by Q3
- [G1] Complete perf reviews by Q2
- [G2] SLO dashboards, architecture review process, observability
- [G2/G3] Public speaking, cloud cert

## Active Projects (by priority)
- [[platform-infra]] P1 — 3 open tasks, next due 2026-03-25 → goals: k8s upgrade, observability
- [[k8s-upgrade]] P2 — 5 open tasks → goals: k8s upgrade by Q3

## Overdue Tasks
- [P1] Fix ingress rate limiting (platform-infra, due 2026-03-23) → tasks/platform-infra.md

## This Week's Focus
(set manually or by /week-start)

## Recent Decisions
- 2026-03-22: Chose cilium over calico → notes/decisions/egress-network-choice.md
```

---

## File Formats

### Goals File (`goals/2026.md`)

One file per year, edited by the user. Goals are categorized (position, projects, personal growth) and have an optional priority weight. Claude reads this file whenever planning or reviewing — never modifies it unless explicitly asked.

```markdown
---
year: 2026
type: goals
---

## Position & Leadership

- [ ] [G1] Grow the platform team from 4 to 6 engineers
- [ ] [G1] Complete performance reviews for all direct reports by Q2
- [ ] [G2] Establish a quarterly architecture review process

## Projects

- [ ] [G1] Complete k8s upgrade and migrate all workloads by Q3
- [ ] [G2] Deliver platform-infra observability improvements (SLO dashboards)

## Personal Growth

- [ ] [G2] Improve public speaking — present at one external event
- [ ] [G3] Complete cloud architecture certification
```

Goals use `G1`/`G2`/`G3` labels (distinct from task priority) to avoid conflation. Claude maps projects and tasks to goals using the `goals:` frontmatter field on project files and the goal text when reasoning about alignment.

---

### Daily File (`daily/2026-03-24.md`)

Created by `/day-start`. User edits freely during the day. **Section headers are fixed** so `/day-end` can parse reliably.

```markdown
---
date: 2026-03-24
type: daily
tags: [daily]
---

## Focus

Top intention for the day (one line — set by /day-start or user).

## Tasks

- [ ] [P1] Fix ingress rate limiting config ([[platform-infra]], due: 2026-03-25)
- [ ] [P2] Review PR for cilium egress changes ([[platform-infra]])
- [ ] [P3] Research node pool autoscaling options ([[k8s-upgrade]])

## Meetings

<!-- Each meeting block: heading + attendees line + free notes -->

### Infra Sync
attendees: [[alice]], [[bob]]

- Agreed on Q2 timeline for node pool migration
- Action: Bob to write RFC by Friday

### 1:1 with Alice
attendees: [[alice]]

- Discussed cilium upgrade blockers

## Notes

<!-- Free-form: research snippets, things to remember, references -->

## End of Day

<!-- Filled in by /day-end: summary, what moved where -->
```

**Parsing contract for `/day-end`:**
- `## Tasks` → task items processed back to `tasks/`
- `## Meetings` → each `###` sub-heading becomes a meeting file
- `## Notes` → extracted to `notes/` with tags inferred by Claude
- `## End of Day` → written by Claude as a summary

---

### Task File (`tasks/platform-infra.md`)

One file per project or context. Frontmatter for quick scanning without reading body.

```markdown
---
project: platform-infra
priority: P1
active_count: 3
tags: [k8s, networking, ingress]
updated: 2026-03-24
---

## Active

- [ ] [P1] Fix ingress rate limiting (due: 2026-03-25)
  - context: nginx annotation approach not working, try limit-req-zone
- [ ] [P2] Review cilium egress PR (due: 2026-03-28)
- [ ] [P3] Research node pool autoscaling

## Done

- [x] [P2] Cilium egress HA doc (done: 2026-03-22)
- [x] [P1] Set up cluster monitoring (done: 2026-03-10)
```

Due dates accept absolute (`2026-03-25`) or relative (`next friday`, `in 2 weeks`, `end of month`) formats. `/task-add` and `/day-end` normalize relative dates to absolute (`YYYY-MM-DD`) before writing to task files. The daily file may retain the user's original wording during the day; normalization happens at write-back.

Done tasks stay in the task file for 30 days, then move to `archive/tasks/platform-infra.md`. Archiving is triggered automatically by `/day-end`.

**Note on recurring tasks:** Recurring tasks live only in `tasks/recurring.md`. `/day-start` pulls relevant recurring tasks directly into the daily file. Task files do not have a `## Recurring` section — this avoids duplication.

### Recurring Tasks File (`tasks/recurring.md`)

```markdown
---
type: recurring
---

- [ ] Weekly: Prepare standup notes (every: monday, project: general)
- [ ] Weekly: Review open PRs (every: friday, project: platform-infra)
- [ ] Monthly: Update project status docs (every: 1st, project: all)
```

---

### Meeting File (`meetings/2026-03-24-infra-sync.md`)

Created by `/day-end` from `## Meetings` section of daily file. Frontmatter enables recall by date, tag, or attendee.

```markdown
---
date: 2026-03-24
type: meeting
tags: [platform, infra, weekly]
attendees: [[[alice]], [[bob]]]
project: [[platform-infra]]
summary: Agreed on Q2 node pool migration timeline; Bob to write RFC by Friday
---

## Notes

- Agreed on Q2 timeline for node pool migration
- Action: [[bob]] to write RFC by Friday

## Actions

- [ ] [bob] Write node pool RFC (due: 2026-03-28)
```

---

### Project File (`projects/platform-infra.md`)

```markdown
---
name: Platform Infrastructure
priority: P1
status: active
tags: [k8s, networking]
goals: [k8s upgrade by Q3, observability improvements]
updated: 2026-03-24
task_count: 3
---

## Objective

Brief description of what this project is trying to achieve.

## Key Decisions

- 2026-03-20: Chose cilium over calico for egress → [[notes/decisions/egress-network-choice]]

## Milestones

- [ ] Q2 2026: Node pool migration complete
- [x] Q1 2026: Monitoring setup

## People

- Lead: [[alice]]
- Stakeholder: [[bob]]
```

---

### People File (`people/alice.md`)

```markdown
---
name: Alice
team: platform
role: Senior Engineer
tags: [platform, networking]
---

## Context

- Owns cilium migration
- Prefers async communication; slow to respond in meetings

## Projects

- [[platform-infra]]

## Meeting History

(populated by /day-end when she appears as attendee)
- [[meetings/2026-03-24-infra-sync]]
- [[meetings/2026-03-20-cilium-review]]
```

---

### Notes Files

Notes live in `notes/<category>/` subdirectories. Categories: `research/`, `decisions/`, `reference/`, or user-defined. File name is a slug of the topic.

```markdown
---
type: note
category: decision
tags: [networking, k8s, cilium]
project: [[platform-infra]]
date: 2026-03-20
summary: Why we chose cilium over calico for egress networking
---

## Decision: Cilium over Calico

Full notes here...
```

---

### Synthesis File (`notes/synthesis/<topic>.md`)

LLM-maintained pages that accumulate knowledge about a topic across multiple sessions. Unlike raw notes (single-session captures), synthesis pages are updated by `/day-end` and `/ingest` whenever new relevant material arrives. Created automatically when a topic appears in 3+ distinct files.

```markdown
---
type: synthesis
topic: cilium
tags: [networking, k8s]
updated: 2026-03-28
sources: [notes/decisions/egress-network-choice, meetings/2026-03-24-infra-sync, meetings/2026-03-28-cilium-review]
---

## Summary

Accumulated synthesis of everything known about cilium in this context.

## Key Points

- Chosen over calico for egress networking (2026-03-20)
- HA configuration requires specific node affinity settings
- Upgrade to v1.15 blocked by kernel version on worker nodes

## Open Questions

- Node kernel upgrade timeline unclear — blocks cilium v1.15

## Sources

- [[notes/decisions/egress-network-choice]] — why we chose cilium over calico
- [[meetings/2026-03-24-infra-sync]] — Q2 migration timeline set
- [[meetings/2026-03-28-cilium-review]] — HA config discussion
```

---

## Index Files (`.assistant/`)

Rebuilt by `/day-end`. Claude reads these before drilling into specific files. All four indexes must be kept in sync.

**`task-index.md`** — flat list of all active tasks sorted by priority + due date:
```
| priority | due        | task                              | project         | file                       |
|----------|------------|-----------------------------------|-----------------|----------------------------|
| P1       | 2026-03-25 | Fix ingress rate limiting         | platform-infra  | tasks/platform-infra.md    |
| P2       | —          | Review cilium egress PR           | platform-infra  | tasks/platform-infra.md    |
```

**`project-index.md`** — all projects with priority, status, open task count:
```
| priority | project        | status | open_tasks | file                        |
|----------|----------------|--------|------------|-----------------------------|
| P1       | platform-infra | active | 3          | projects/platform-infra.md  |
```

**`meeting-index.md`** — date, summary, tags, file path:
```
| date       | summary                              | tags              | file                                   |
|------------|--------------------------------------|-------------------|----------------------------------------|
| 2026-03-24 | Q2 node pool migration timeline      | platform, weekly  | meetings/2026-03-24-infra-sync.md      |
```

**`notes-index.md`** — date, category, tags, summary, file path:
```
| date       | category  | tags              | summary                               | file                                          |
|------------|-----------|-------------------|---------------------------------------|-----------------------------------------------|
| 2026-03-20 | decision  | networking, k8s   | Why we chose cilium over calico       | notes/decisions/egress-network-choice.md      |
```

**`log.md`** — append-only chronological activity log:
```
| date       | command    | summary                                                              |
|------------|------------|----------------------------------------------------------------------|
| 2026-03-24 | day-start  | created daily/2026-03-24.md — 8 tasks ranked, 1 recurring added     |
| 2026-03-24 | day-end    | 3 tasks synced, 2 meetings extracted, 1 note saved, 1 synthesis upd  |
| 2026-03-25 | ingest     | research/cilium-ha.md created — 2 related pages updated              |
| 2026-03-25 | week-start | created weekly/2026-W13.md — 1 goal gap flagged                      |
```

Never rewritten or truncated — only rows are appended. Provides a queryable audit trail across sessions.

---

## Slash Commands (Skills)

Each command is a self-contained markdown file in `.claude/commands/`. Commands appear in the slash command palette and are loaded on demand — not from session memory. All commands begin by reading `.assistant/session-context.md`.

Arguments are passed via `$ARGUMENTS` (e.g. `/recall-meeting cilium` → `$ARGUMENTS = "cilium"`).

Commands added from the LLM Wiki pattern: `/ingest` (compounding knowledge ingestion) and `/lint` (knowledge base health check).

### `.claude/commands/day-start.md`

```markdown
Read `.assistant/session-context.md` and `.assistant/task-index.md`.
Check `tasks/recurring.md` for tasks due today (day of week / date).
Score and rank all open tasks:
  1. Overdue (past due date)
  2. Due today
  3. Goal alignment (tasks tied to G1 goals rank higher than unaligned tasks)
  4. Project priority (P1 project tasks rank higher than P3)
  5. Task priority within project
  6. Age (older unfinished tasks bubble up)
Create `daily/YYYY-MM-DD.md` using the daily file template with the top ~10 tasks.
Print a brief briefing: overdue items, today's priorities, and a one-line note on which goals today's work serves.
```

### `.claude/commands/day-end.md`

```markdown
Read today's `daily/YYYY-MM-DD.md`. If the file does not exist, stop and report an error.
This command is idempotent — safe to re-run if interrupted.

Process each section in order:

1. ## Tasks: For each task, find its entry in the appropriate `tasks/<project>.md` file and
   update it in place (find-and-replace by task text — do not append). Mark done tasks with
   `done: YYYY-MM-DD`. Normalize any relative due dates to absolute dates before writing.
   Carry forward incomplete tasks unchanged.

2. ## Meetings: Extract each ### sub-heading block into `meetings/YYYY-MM-DD-<slug>.md` with
   inferred frontmatter (tags, attendees, project, summary). Update `people/<name>.md` meeting
   history for each attendee listed — this is inferred from meeting attendees, not a separate
   section.

3. ## Notes: Extract each note to `notes/<inferred-category>/<slug>.md` with inferred tags
   and frontmatter.

3b. Synthesis pass: check `notes/synthesis/` for pages whose topic overlaps with today's meetings
    and notes. Update matching pages (append new source links, update `updated:` date). If a topic
    now appears in 3+ files with no synthesis page, create one.

4. Update `updated` and `task_count` in affected project files. For each project with meeting
   decisions today, append those decisions to the `## Key Decisions` section of the project file.

5. Rebuild all indexes:
   - `.assistant/task-index.md`
   - `.assistant/meeting-index.md`
   - `.assistant/project-index.md`
   - `.assistant/notes-index.md`

6. Archive old data:
   - Tasks with `done:` dates older than 30 days → move done entry to `archive/tasks/<project>.md`
   - Daily files older than 90 days → move to `archive/daily/`

7. Rebuild `.assistant/session-context.md`.

8. Write a brief `## End of Day` summary into today's daily file.

9. Append one row to `.assistant/log.md`.
```

### `.claude/commands/week-start.md`

```markdown
Read `.assistant/session-context.md`, `task-index.md`, `project-index.md`, and `goals/YYYY.md`.
Review which G1/G2 goals have no active tasks or projects this week — flag gaps.
Create `weekly/YYYY-WNN.md` with: weekly goal (ask user), key tasks by project, milestones due this week, and a goal alignment summary (which goals the week's work serves, which are neglected).
Update the "This Week's Focus" field in `.assistant/session-context.md`.
```

### `.claude/commands/task-add.md`

```markdown
Arguments: $ARGUMENTS (optional task description)
Ask for any missing: description, priority (P1–P3), project, due date (optional).
Normalize any relative due date to absolute (YYYY-MM-DD) before writing.
Append task to the appropriate `tasks/<project>.md` file.
Update `.assistant/task-index.md`.
```

### `.claude/commands/task-done.md`

```markdown
Arguments: $ARGUMENTS (task description or partial match)
Read `.assistant/task-index.md` to find the matching task.
If multiple tasks match, list them and ask which to mark done.
Mark the task done (with today's date) in the appropriate `tasks/<project>.md` file
by finding and updating the exact task entry in place.
Update `.assistant/task-index.md`.
If there is an open daily file for today, mark the task done there too.
```

### `.claude/commands/recall-meeting.md`

```markdown
Arguments: $ARGUMENTS (date, date range, topic, person, or tag)
Read `.assistant/meeting-index.md`.
Match rows against $ARGUMENTS (date parse, tag match, summary keyword, attendee name).
Open and display matched meeting files. If multiple matches, list summaries first and ask which to open.
```

### `.claude/commands/recall-notes.md`

```markdown
Arguments: $ARGUMENTS (tag, category, or topic keyword)
Read `.assistant/notes-index.md`.
Match rows against $ARGUMENTS (tag match, category match, summary keyword).
Display matched note summaries. Open full file on request.
```

### `.claude/commands/report-done.md`

```markdown
Arguments: $ARGUMENTS (e.g. "last week", "this month", "2026-03-01 to 2026-03-24")
Parse $ARGUMENTS into a date range.
Scan `tasks/` and `archive/tasks/` for tasks with `done:` dates within the range.
Group by project. Report count and list per project. Include total.
```

### `.claude/commands/project-status.md`

```markdown
Arguments: $ARGUMENTS (project name or partial match)
Read `.assistant/project-index.md` to find the project file.
Read `projects/<name>.md` and the corresponding `tasks/<name>.md`.
Display: objective, priority, open tasks by priority, milestones, recent decisions, last meeting.
```

### `.claude/commands/ingest.md`

```markdown
Arguments: $ARGUMENTS (URL or file path; optional topic hint after a space)

1. Read/fetch the source. If no argument provided, ask the user.
2. Summarize key takeaways (3–7 bullets). Confirm with user unless --batch.
3. Create notes/<category>/<topic-slug>.md with full frontmatter (source URL, tags, summary).
4. Search notes-index and project-index for related content (up to 5 related files).
5. Update any matching synthesis pages in notes/synthesis/; create one if topic appears 3+ times.
6. If source is relevant to a project or person, add a link in their file.
7. Append to .assistant/notes-index.md.
8. Append one row to .assistant/log.md.
```

### `.claude/commands/lint.md`

```markdown
Run 7 checks and output a prioritized issue list:

High:   1. Orphaned wikilinks (target file missing)
        2. Index drift (files in meetings/ or notes/ not in their index)

Medium: 3. Missing synthesis pages (topic in 3+ files, no synthesis page exists)
        4. Tasks without project wikilinks
        5. Stale session-context.md (updated: older than 3 days)

Low:    6. Stale active projects (no task activity in 30+ days)
        7. Empty or incomplete project files (missing Objective or Milestones)

For each issue: show specific file(s). Note categories with no issues as clean.
```

---

## Progressive Disclosure Strategy

Token efficiency is achieved in layers:

1. **Session context first**: `.assistant/session-context.md` gives Claude working state in ~50 lines
2. **Indexes second**: `task-index.md`, `meeting-index.md` for filtered lookup before file reads
3. **Frontmatter before body**: Parse YAML frontmatter to confirm relevance before loading body
4. **Wikilinks for navigation**: `[[file]]` links allow targeted file reads instead of directory scans
5. **Summaries in frontmatter**: Each file's `summary:` field surfaces key info without reading body
6. **Synthesis pages**: `notes/synthesis/` provides accumulated, cross-session knowledge on recurring topics — one read instead of many
7. **Archive old data**: Completed tasks move after 30 days; daily files move after 90 days

---

## Obsidian Compatibility

- All files are standard markdown with YAML frontmatter (Obsidian native)
- `tags:` frontmatter field maps directly to Obsidian tags (not `labels:`)
- `[[wikilinks]]` throughout for Obsidian graph view and cross-navigation
- Task format uses standard checkboxes (`- [ ]` / `- [x]`) — compatible with Obsidian Tasks plugin
- Date format: ISO 8601 (`YYYY-MM-DD`) and week format (`YYYY-WNN`) throughout
- The `.assistant/` directory can be excluded from Obsidian's graph view via `.obsidianignore`

---

## Implementation Order

1. Create `CLAUDE.md` — project conventions, session-start instructions, directory overview
2. Create `goals/2026.md` — seed with annual goals before first use
3. Create `.assistant/` index templates — `session-context.md`, `task-index.md`, `project-index.md`, `meeting-index.md`, `notes-index.md`
4. Create `.claude/commands/day-start.md` — daily file creation
5. Create `.claude/commands/day-end.md` — core parsing, distribution, archiving, and index rebuild
6. Create `.claude/commands/task-add.md` — task entry
7. Create `.claude/commands/task-done.md` — mark a task complete outside of day-end
8. Create `.claude/commands/recall-meeting.md` — meeting recall via index
9. Create `.claude/commands/recall-notes.md` — note recall via notes-index
10. Create `.claude/commands/report-done.md` — done task report
11. Create `.claude/commands/week-start.md` and `.claude/commands/project-status.md`
12. Create `.claude/commands/ingest.md` — external knowledge ingestion
13. Create `.claude/commands/lint.md` — knowledge base health check
14. Create `.assistant/log.md` — append-only activity log
15. Create `notes/synthesis/` directory
16. Seed initial data: create first project files (with `goals:` links), people files, and run `/day-start`
