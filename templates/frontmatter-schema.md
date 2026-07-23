---
doc_type: template
template_for: frontmatter-schema
---

# Frontmatter Schema

Every content file in this vault opens with YAML frontmatter. This is the canonical schema. Frontmatter beats filename conventions because filenames are dumb strings and frontmatter is structured data: agents can query it, and notes apps like Obsidian index it natively. Filenames stay human-readable; frontmatter stays machine-queryable.

Before writing a new file, match the frontmatter of existing files in the destination folder. If the folder is empty, use this schema.

## Required fields (every file)

```yaml
---
type: {file-type}    # see "Type values" below
date: YYYY-MM-DD     # when the file was created
status: {status}     # see "Status values" below
---
```

## Status values

- `template` — shipped shape, not yet filled with real content. Agents skip these when reading for context.
- `living` — evergreen, updated in place (context, budget, planning, a booked vendor).
- `active` — an in-flight item still being decided (a vendor you're comparing).
- `archived` — kept for the record, no longer current (a vendor you passed on).

## Type values

Keep this vocabulary tight:

| Value | Use for |
|---|---|
| `context` | The hub file (`context.md`) |
| `vision` | The early vision file (`vision.md`) |
| `planning` | Event schedule + deadline/payment calendar (`planning.md`) |
| `budget` | The money file (`budget.md`) |
| `guest-list` | Guest tracking (`guest-list.md`) |
| `tasks` | The open to-do list (`tasks.md`) |
| `vendor` | A file in `vendors/` |
| `travel` | Destination logistics (`travel-logistics.md`) |
| `ceremony` | Vows, ceremony script, speeches (`ceremony-and-speeches.md`) |
| `thank-you` | Thank-you note tracking (`thank-you-notes.md`) |
| `voice` | The opt-in writing-voice file (`our-voice.md`) |
| `reference` | Shared reference material in `reference/` (ships filled) |
| `index` | A folder README |

If none fit, propose a new type to the couple and add it here when they agree. Don't invent types silently.

## Optional fields (use when relevant)

```yaml
last_updated: YYYY-MM-DD    # for files that change often, like context.md
vendor_status: booked | in-progress | not-started | passed   # on vendor files
tags: [tag-1, tag-2]
```
