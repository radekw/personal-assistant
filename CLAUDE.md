# Personal Assistant

A Claude Code project for daily and long-term task, meeting, and notes tracking.
All data is stored in Obsidian-compatible markdown files.

---

## Session Start

**Always read `.assistant/session-context.md` at the start of every session.**
This gives you immediate working context: active projects, overdue tasks, weekly focus,
and goal alignment — without reading the entire data directory.

---

## Conventions

### Dates
- Format: ISO 8601 — `YYYY-MM-DD`
- Week format: `YYYY-WNN` (e.g. `2026-W13`)
- Always normalize relative dates ("next friday", "in 2 weeks") to absolute dates
  before writing to any task, meeting, or project file.

### Tags
- Lowercase, hyphen-separated (e.g. `k8s`, `platform-infra`, `networking`)
- Always in `tags:` frontmatter array

### Wikilinks
- Use `[[filename]]` (no extension) for cross-references between files
- People, projects, and meetings are always referenced by wikilink

### Task Format
```
- [ ] [P1] Task description ([[project]], due: YYYY-MM-DD)
- [x] [P2] Task description (done: YYYY-MM-DD)
```
- Priority: **P1** (high / blocking), **P2** (normal), **P3** (low / nice-to-have)

### Goal Labels
- **G1** — must achieve, **G2** — should achieve, **G3** — nice to have
- Used in `goals/YYYY.md` and on `goals:` frontmatter field in project files
- Distinct from task priority (P1/P2/P3)

---

## Directory Overview

| Directory | Contents |
|-----------|----------|
| `goals/` | One file per year: `YYYY.md` |
| `daily/` | One file per day: `YYYY-MM-DD.md` |
| `weekly/` | One file per week: `YYYY-WNN.md` |
| `tasks/` | One file per project + `recurring.md` |
| `projects/` | One file per project |
| `meetings/` | One file per meeting: `YYYY-MM-DD-slug.md` |
| `people/` | One file per person |
| `notes/research/` | Research notes |
| `notes/decisions/` | Decision records |
| `notes/reference/` | Reference material |
| `ingest/` | Drop folder for local files to ingest — gitignored, never committed |
| `notes/synthesis/` | Cross-cutting topic pages — LLM-maintained, grow over time |
| `archive/` | Completed tasks and old dailies (mirrors live structure) |
| `.assistant/` | Indexes and session context — rebuilt by `/day-end` |
| `.assistant/log.md` | Append-only activity log — updated by `/day-start`, `/day-end`, `/week-start`, `/ingest` |

---

## Slash Commands

| Command | What it does |
|---------|-------------|
| `/day-start` | Create today's daily file with goal-aligned, ranked task list |
| `/day-end` | Process daily file: sync tasks, extract meetings/notes, rebuild indexes |
| `/week-start` | Create weekly file with goal gap analysis and focus setting |
| `/task-add` | Interactively add a new task |
| `/task-done` | Mark a task complete by partial description match |
| `/recall-meeting` | Find meetings by date, topic, tag, or attendee |
| `/recall-notes` | Find notes by tag, category, or topic |
| `/report-done` | Report completed tasks over a date range |
| `/project-status` | Show project overview with open tasks and milestones |
| `/ingest` | Add an external source (URL or file) — creates note, updates synthesis pages |
| `/lint` | Health check: orphaned links, index drift, missing synthesis, stale data |

---

## File Naming Rules

- Task files: `tasks/<project-name>.md`
- Meeting files: `meetings/YYYY-MM-DD-<title-slug>.md`
- Note files: `notes/<category>/<topic-slug>.md`
- People files: `people/<firstname>.md` (lowercase)
- Project files: `projects/<project-name>.md`

---

## Hard Rules

- **Never modify `goals/YYYY.md`** unless explicitly asked.
- **Never modify `.assistant/` files directly** — they are rebuilt by `/day-end` and `/week-start`. Exception: `.assistant/log.md` is append-only; never rewrite or truncate it.
- When updating tasks: always **find-and-replace in place** — never append a new copy.
- When a project or task file for the target project doesn't exist, create it from the
  appropriate template before writing.
