# Personal Assistant

A Claude Code project for daily task tracking, meeting notes, and long-term goal alignment —
stored as Obsidian-compatible markdown files.

---

## Quick Start

### 1. Open this project in Claude Code
```
cd ~/personal-assistant
claude
```

### 2. Create your goals file
Create `goals/YYYY.md` (e.g. `goals/2026.md`) — this is the only file required before your first day.
Use `[G1]` / `[G2]` / `[G3]` labels:

```markdown
---
year: 2026
type: goals
---

## Position & Leadership
- [ ] [G1] Goal here

## Projects
- [ ] [G1] Goal here

## Personal Growth
- [ ] [G2] Goal here
```

- **G1** — must achieve
- **G2** — should achieve
- **G3** — nice to have

### 3. Start your first day
```
/day-start
```

On first run with no tasks yet, Claude will create `daily/YYYY-MM-DD.md` with an empty task list and brief you on your goals. Add tasks directly in the daily file or use `/task-add`, then run `/day-end` at end of day to sync everything.

---

## Optional Setup (do whenever convenient)

**Create project files** — one per active project. Claude will prompt you to create these the first time a project is referenced in a task:
```
projects/<name>.md   ← project overview, milestones, decisions
tasks/<name>.md      ← task list for the project
```
See [File Formats](#file-formats) for templates.

**Add people** — Claude creates `people/<name>.md` automatically the first time someone appears as a meeting attendee. You can also pre-create them:
```
people/<firstname>.md
```

**Set up recurring tasks** — edit `tasks/recurring.md` to define tasks that appear every day/week/month:
```markdown
---
type: recurring
---

- [ ] Weekly: Prepare standup notes (every: monday, project: general)
- [ ] Weekly: Review open PRs (every: friday, project: platform-infra)
- [ ] Monthly: Update project status docs (every: 1st, project: all)
```

---

## Daily Workflow

```
Morning     /day-start       → creates daily file, ranked task list, goal briefing
During day  edit daily file  → check off tasks, add meeting notes, jot notes
Evening     /day-end         → syncs everything back, rebuilds indexes
```

During the day, edit your daily file freely:
- Check off tasks with `[x]`
- Add meeting blocks under `## Meetings` (see format below)
- Jot free-form notes under `## Notes`

At end of day, `/day-end` automatically:
- Syncs task status back to `tasks/` files
- Extracts each meeting into its own file in `meetings/`
- Saves notes to `notes/<category>/`
- Updates people files with meeting history
- Ripples decisions from meetings back into project files (`## Key Decisions`)
- Updates or creates synthesis pages in `notes/synthesis/` for recurring topics
- Rebuilds all indexes in `.assistant/`
- Archives old completed tasks (30 days) and old daily files (90 days)
- Appends a one-line entry to `.assistant/log.md`

---

## Weekly Workflow

```
Monday morning  /week-start  → reviews goals, flags gaps, sets weekly focus
```

`/week-start` reads your goals and active tasks, flags any G1/G2 goals with no work planned this week, asks for your weekly focus, and creates `weekly/YYYY-WNN.md` with a goal alignment summary and ranked task list.

---

## Slash Commands

| Command | What it does | Example |
|---------|-------------|---------|
| `/day-start` | Create today's daily file with ranked tasks | `/day-start` |
| `/day-end` | Sync tasks, extract meetings/notes, rebuild indexes | `/day-end` |
| `/week-start` | Goal gap review and weekly focus | `/week-start` |
| `/task-add` | Add a task interactively | `/task-add fix ingress config` |
| `/task-done` | Mark a task complete by partial match | `/task-done ingress` |
| `/recall-meeting` | Find a meeting by date, topic, tag, or person | `/recall-meeting cilium` |
| `/recall-notes` | Find a note by tag, category, or topic | `/recall-notes networking` |
| `/report-done` | Report completed tasks over a date range | `/report-done last week` |
| `/project-status` | Project overview with open tasks and milestones | `/project-status platform-infra` |
| `/ingest` | Add external knowledge (URL, file, or drop folder) | `/ingest https://... k8s` |
| `/lint` | Health check — find broken links, index drift, gaps | `/lint` |

---

## File Formats

### Goals (`goals/YYYY.md`)
```markdown
---
year: 2026
type: goals
---

## Position & Leadership
- [ ] [G1] Goal here

## Projects
- [ ] [G1] Goal here

## Personal Growth
- [ ] [G2] Goal here
```

### Task File (`tasks/<project>.md`)
```markdown
---
project: <project-name>
priority: P1
active_count: 0
tags: []
updated: YYYY-MM-DD
---

## Active

## Done
```

### Project File (`projects/<project>.md`)
```markdown
---
name: Project Name
priority: P1
status: active
tags: []
goals: []
updated: YYYY-MM-DD
task_count: 0
---

## Objective

## Key Decisions

## Milestones

## People
```

### People File (`people/<name>.md`)
```markdown
---
name: Name
team: team-name
role: Role
tags: []
---

## Context

## Projects

## Meeting History
```

### Daily File (`daily/YYYY-MM-DD.md`)

Created by `/day-start`. Section headers are fixed — `/day-end` parses by header name.

```markdown
---
date: YYYY-MM-DD
type: daily
tags: [daily]
---

## Focus
(one-line intention)

## Tasks
- [ ] [P1] Task ([[project]], due: YYYY-MM-DD)

## Meetings
### Meeting Title
attendees: [[name1]], [[name2]]
Notes here

## Notes
Free-form notes

## End of Day
(written by /day-end)
```

### Recurring Tasks (`tasks/recurring.md`)
```markdown
---
type: recurring
---

- [ ] Weekly: Prepare standup notes (every: monday, project: general)
- [ ] Weekly: Review open PRs (every: friday, project: platform-infra)
- [ ] Monthly: Update project status docs (every: 1st, project: all)
```

---

## Directory Structure

```
personal-assistant/
├── CLAUDE.md               ← project entry point (Claude reads this)
├── README.md               ← this file
├── goals/                  ← annual goals: YYYY.md
├── daily/                  ← daily files: YYYY-MM-DD.md
├── weekly/                 ← weekly files: YYYY-WNN.md
├── tasks/                  ← task files per project + recurring.md
├── projects/               ← project files
├── meetings/               ← meeting files: YYYY-MM-DD-slug.md
├── people/                 ← one file per person
├── ingest/                 ← drop folder for local files (gitignored)
├── notes/
│   ├── research/
│   ├── decisions/
│   ├── reference/
│   └── synthesis/          ← cross-cutting topic pages (LLM-maintained)
├── archive/
│   ├── daily/
│   ├── tasks/
│   └── meetings/
└── .assistant/             ← indexes (rebuilt by /day-end — do not edit)
    ├── session-context.md
    ├── task-index.md
    ├── project-index.md
    ├── meeting-index.md
    ├── notes-index.md
    └── log.md              ← append-only activity log
```

---

## Compounding Knowledge

Beyond daily capture, the assistant builds a persistent knowledge base that grows over time.

**Synthesis pages** (`notes/synthesis/`) are LLM-maintained topic pages that accumulate across sessions. When the same topic (e.g. a technology, a recurring theme) appears in 3+ files, `/day-end` automatically creates a synthesis page linking all sources and distilling what's known. Subsequent meetings and notes on that topic update it rather than creating isolated fragments.

**Ingest external sources** with `/ingest`:
```
/ingest https://some-article.com k8s   ← URL with optional topic hint
/ingest ~/Downloads/rfc-draft.pdf      ← explicit file path
/ingest                                ← drop-folder mode
```
Drop files into the `ingest/` directory (gitignored — never committed), then run `/ingest` with no arguments. Each file is processed in sequence and deleted after successful ingestion.

**Activity log** (`.assistant/log.md`) is an append-only record of every `/day-start`, `/day-end`, `/week-start`, and `/ingest` run — useful for understanding what happened when.

**Health check** with `/lint` to catch degradation: orphaned wikilinks, tasks without projects, missing synthesis pages for frequent topics, index drift, and stale project files.

---

## Obsidian Setup

This project is fully compatible with Obsidian:
- All files use standard YAML frontmatter
- Tasks use standard checkboxes (`- [ ]` / `- [x]`) — compatible with the Tasks plugin
- `[[wikilinks]]` enable graph view and navigation
- Date formats follow ISO 8601 throughout

To exclude `.assistant/` from the Obsidian graph: open Settings → Files and links → Excluded files, and add `.assistant`.
