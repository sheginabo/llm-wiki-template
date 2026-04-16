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

## Special files

- **`wiki/index.md`** — Content catalog. Every page listed with a link and one-line summary, organized by type. Read this first when answering any query.
- **`wiki/log.md`** — Chronological activity log. Append-only. Each entry: `## [YYYY-MM-DD] type | description`. Parseable with `grep "^## \[" wiki/log.md | tail -10`.
- **`wiki/overview.md`** — High-level synthesis of the domain. Evolves as knowledge grows.

## Operations

Four slash commands are available in `.claude/skills/`:

- **`/ingest <path>`** — Process a raw source into the wiki
- **`/query <question>`** — Search and answer from the wiki
- **`/lint`** — Health-check the wiki for issues
- **`/save <title>`** — Save a valuable answer as a wiki page
