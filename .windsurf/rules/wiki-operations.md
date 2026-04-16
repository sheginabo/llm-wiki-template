---
trigger: always_on
---

# LLM Wiki

This is an LLM-maintained wiki. See `CLAUDE.md` for full project knowledge.

## Directory structure

- `raw/` — Immutable source documents (never modify)
- `wiki/` — LLM-generated pages (you maintain this)
- `wiki/index.md` — Content catalog. Read this first for any query.
- `wiki/log.md` — Chronological activity log (append-only)
- `wiki/overview.md` — Domain synthesis (update as knowledge grows)

## Page conventions

- YAML frontmatter on every page (title, type, created, updated, sources, tags)
- File names: `kebab-case.md`
- Cross-references: Obsidian-compatible `[[wikilinks]]`
- Always update `wiki/index.md` and `wiki/log.md` after modifications

## Operations

When the user asks to perform these operations, read the corresponding skill file (paths relative to workspace root) for the full workflow:

- **Ingest a source**: read [.claude/skills/ingest/SKILL.md](.claude/skills/ingest/SKILL.md)
- **Query the wiki**: read [.claude/skills/query/SKILL.md](.claude/skills/query/SKILL.md)
- **Lint / health check**: read [.claude/skills/lint/SKILL.md](.claude/skills/lint/SKILL.md)
- **Save an answer as a page**: read [.claude/skills/save/SKILL.md](.claude/skills/save/SKILL.md)
