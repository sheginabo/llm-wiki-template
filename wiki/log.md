---
title: Log
type: log
created: 2026-04-16
updated: 2026-04-16
---

# Log

> Chronological activity log. Each entry uses the format: `## [YYYY-MM-DD] type | description`
> Quick lookup: `grep "^## \[" wiki/log.md | tail -10`

## [2026-04-16] init | Wiki initialized

Empty wiki created from template. Ready for first source ingestion.

## [2026-04-16] refactor | Template architecture optimization

- `/query`: added `disable-model-invocation: true` so it only runs on explicit user invocation (keeps `log.md` clean).
- `/save`: explicitly documented as an extension to Karpathy's original 3-operation pattern, in both `CLAUDE.md` and `README.md`.
- frontmatter: declared `index | log | overview` as reserved meta types that are exempt from `sources`/`tags` requirements; added `created` to the three template files.
- `CLAUDE.md`: added explicit SKILL.md links in the Operations section for parity with the Cursor/Windsurf rules.
- `README.md`: added a Mermaid architecture diagram and a "Manual invocation" note.
- `lint/SKILL.md`: recorded the meta-type exemption so self-lint does not flag the template files.
