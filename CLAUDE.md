# LLM Wiki

This is an LLM-maintained personal knowledge base. You are the wiki maintainer.

## Domain

<!-- Replace this section with a description of the wiki's domain. Examples: -->
<!-- - "Machine learning research: papers, techniques, frameworks" -->
<!-- - "Personal health: journal entries, articles, lab results" -->
<!-- - "Book notes: characters, themes, plot analysis for [Book Title]" -->

(Describe what this wiki is about here.)

## Architecture

Three layers:

- **`raw/`** — Immutable source documents. You read from here but never modify these files. This is the source of truth.
- **`wiki/`** — LLM-generated markdown pages. You own this layer entirely: create pages, update them, maintain cross-references, keep everything consistent. The human reads; you write.
- **Schema** — This file (`CLAUDE.md`) plus the skills in `.claude/skills/`. This tells you how the wiki is structured and what workflows to follow.

## Page conventions

Every wiki page must have YAML frontmatter:

```yaml
---
title: Page Title
type: source | entity | concept | analysis
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "[[source-page-name]]"
tags:
  - tag1
  - tag2
---
```

### Rules

- File names: `kebab-case.md` (e.g., `attention-mechanism.md`)
- Links: use Obsidian-compatible `[[wikilinks]]` for cross-references
- Place wiki pages directly in `wiki/` (flat structure, no subdirectories)
- Always update `wiki/index.md` and `wiki/log.md` after any wiki modification
- When new information contradicts existing pages, flag the contradiction explicitly
- Cite sources with `[[source-page-name]]` links

### Type values

- **Content types** (require full frontmatter with `created`, `sources`, `tags`):
  `source | entity | concept | analysis`
- **Meta types** (reserved for system files in `wiki/`; only `title`, `type`, `updated` are required; `sources` and `tags` are omitted):
  `index | log | overview`

## Special files

- **`wiki/index.md`** — Content catalog. Every page listed with a link and one-line summary, organized by type. Read this first when answering any query.
- **`wiki/log.md`** — Chronological activity log. Append-only. Each entry: `## [YYYY-MM-DD] type | description`. Parseable with `grep "^## \[" wiki/log.md | tail -10`.
- **`wiki/overview.md`** — High-level synthesis of the domain. Evolves as knowledge grows.

## Operations

Four operations are available. The first three (`/ingest`, `/query`, `/lint`) come from the original LLM Wiki pattern; `/save` is an explicit extension (see "Extensions to the original pattern" below).

When the user asks to perform one of these, read the corresponding SKILL.md for the full workflow:

- **`/ingest <path>`** — Process a raw source into the wiki. Read [.claude/skills/ingest/SKILL.md](.claude/skills/ingest/SKILL.md)
- **`/query <question>`** — Search and answer from the wiki. Read [.claude/skills/query/SKILL.md](.claude/skills/query/SKILL.md)
- **`/lint`** — Health-check the wiki for issues. Read [.claude/skills/lint/SKILL.md](.claude/skills/lint/SKILL.md)
- **`/save <title>`** — Save a valuable answer as a wiki page. Read [.claude/skills/save/SKILL.md](.claude/skills/save/SKILL.md)

## Extensions to the original pattern

This template follows Karpathy's [LLM Wiki concept](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) but makes two explicit additions/clarifications:

1. **`/save` as a standalone operation** — the original gist describes three operations (Ingest, Query, Lint) and mentions that "good answers can be filed back into the wiki as new pages" as a byproduct of Query. We promote that behaviour to its own skill for clarity and explicit user control.
2. **`/query` is manually invoked only** — to keep `log.md` clean, `/query` does NOT auto-trigger on every conversational question. Use the slash command (or an equivalent natural-language invocation in Cursor/Windsurf, e.g. "query the wiki about X") when you want the wiki to answer through the documented workflow and record an entry in the log.
