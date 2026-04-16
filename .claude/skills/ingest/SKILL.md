---
name: ingest
description: >-
  Ingest a raw source document into the wiki. Reads the source, discusses key
  takeaways with the user, creates/updates wiki pages, and maintains the index
  and log. Use when the user says "ingest", "process", or "add this source".
argument-hint: "[file-or-directory-path]"
disable-model-invocation: true
---

# Ingest

Process raw source document(s) into the wiki.

## Workflow

1. **Read the source** at `$ARGUMENTS`. If it's a directory, list all files and process each one.

2. **Summarize key takeaways** for the user. Highlight:
   - Main claims or findings
   - Notable entities (people, organizations, tools, concepts)
   - Anything that contradicts or strengthens existing wiki content

3. **Discuss with the user** before writing. Ask what to emphasize or de-emphasize. If the user says to proceed without discussion, skip this step.

4. **Create a source summary page** in `wiki/`:
   - File name: `wiki/<kebab-case-title>.md`
   - Include YAML frontmatter with `type: source`
   - Write a structured summary with key points
   - Add `[[wikilinks]]` to related entity and concept pages

5. **Update existing wiki pages** that are affected:
   - Add cross-references from existing pages to the new source
   - Update entity pages with new information
   - Update concept pages if the source adds depth
   - If new info contradicts existing content, flag it explicitly with a "Contradiction" section
   - Create new entity or concept pages if the source introduces important new topics

6. **Update `wiki/index.md`**:
   - Add the new page under the appropriate category (Sources, Entities, Concepts)
   - Include a one-line summary
   - Add any newly created entity/concept pages too

7. **Append to `wiki/log.md`**:
   ```
   ## [YYYY-MM-DD] ingest | <source title>
   Summary: <one-line description>
   Pages created: <list>
   Pages updated: <list>
   ```

8. **Update `wiki/overview.md`** if the new source materially changes the big picture.

## Batch ingest

If `$ARGUMENTS` is a directory or the user says "ingest all new":
- Read `wiki/log.md` to identify already-ingested sources
- Process only new/unprocessed files
- For batch mode, reduce per-source discussion (summarize in bulk)

## Notes

- Never modify files in `raw/`. Only read from there.
- A single source may touch 10-15 wiki pages. This is normal.
- Prefer updating existing pages over creating new ones when the topic already has a page.
