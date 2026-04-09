Arguments: $ARGUMENTS (URL or file path; optional topic hint after a space, e.g. "https://... k8s")

Ingest an external source into the knowledge base. This is the primary command for adding articles, papers, documentation, or other reference material so the knowledge compounds over time.

Drop-folder mode: place one or more files in the `ingest/` directory and run `/ingest` with no arguments — all files will be processed in sequence and deleted after successful ingestion.

---

## Step 1 — Read the source

**If $ARGUMENTS is provided:**
- If it is a URL: fetch and read its content.
- If it is a file path: read the file.

**If no argument is provided — drop-folder mode:**
- List all files in `ingest/` (ignore `.gitkeep`).
- If the directory is empty: tell the user and stop.
- If files are present: process each file in sequence using Steps 2–7 below.
  After successfully completing Steps 3–7 for a file, **delete it from `ingest/`**.
  Print a summary at the end: how many files were processed, how many pages were updated.
- In drop-folder mode, skip the interactive discussion in Step 2 (treat as `--batch`).

---

## Step 2 — Discuss takeaways

Summarize the key points of the source (3–7 bullet points). Present the summary to the user. Ask:
- "Does this look right? Anything to add or deprioritize?"
- "Which project or topic is this most relevant to?" (if not obvious from content)

If the user is in batch mode (passed `--batch` or says "just save it"), skip the discussion and proceed directly.

---

## Step 3 — Create the note file

Infer the best category: `research`, `decisions`, or `reference`.
Create `notes/<category>/<topic-slug>.md`:

```
---
type: note
category: <category>
tags: [inferred, tags]
project: [[project-name]]   (omit if not project-specific)
date: YYYY-MM-DD
source: <original URL or file path>
summary: One-sentence summary of the source
---

## Summary

(3–7 bullet point takeaways)

## Key Points

(expanded notes — direct quotes, data, conclusions worth keeping)

## Relevance

(1–2 sentences on why this matters in your current context)
```

---

## Step 4 — Find related pages

Read `.assistant/notes-index.md` and `.assistant/project-index.md`.
Identify up to 5 existing files whose tags or topics overlap significantly with this source.

For each related file found:
- If it is a `notes/synthesis/<topic>.md` file → update it (see Step 5).
- If it is a `projects/<name>.md` file → add a wikilink to the new note under a `## Reference` or `## Resources` section (create that section if absent).
- If it is a `people/<name>.md` file and the source is about that person's area — no change needed.

---

## Step 5 — Update synthesis pages

Check `notes/synthesis/` for any existing synthesis page whose topic matches the source content.

- If a matching synthesis page exists: update its `## Key Points` or `## Sources` section with a reference to the new note. Update the `updated:` frontmatter date. Update `sources:` frontmatter list.
- If no matching synthesis page exists but the ingest adds a third or later document on this topic: create `notes/synthesis/<topic-slug>.md`:

```
---
type: synthesis
topic: <topic>
tags: [relevant, tags]
updated: YYYY-MM-DD
sources: [notes/<category>/<slug1>, notes/<category>/<slug2>, notes/<category>/<new-slug>]
---

## Summary

Accumulated synthesis of everything known about this topic.

## Key Points

- (synthesized from all sources — not just this one)

## Open Questions

- (gaps or contradictions across sources)

## Sources

- [[notes/<category>/<slug1>]] — one-line annotation
- [[notes/<category>/<slug2>]] — one-line annotation
- [[notes/<category>/<new-slug>]] — one-line annotation
```

---

## Step 6 — Update indexes

Append the new note to `.assistant/notes-index.md`:
```
| YYYY-MM-DD | <category> | <tags> | <summary> | notes/<category>/<slug>.md |
```

---

## Step 7 — Append to activity log

Append one row to `.assistant/log.md`:
```
| YYYY-MM-DD | ingest | <slug>.md created — <N> related pages updated |
```
