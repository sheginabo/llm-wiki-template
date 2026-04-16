---
name: lint
description: >-
  Health-check the wiki. Finds contradictions, orphan pages, missing
  cross-references, stale content, and suggests improvements. Use when the
  user says "lint", "health check", or "review the wiki".
disable-model-invocation: true
---

# Lint

Perform a comprehensive health check on the wiki.

## Workflow

1. **Read `wiki/index.md`** to get the full page inventory.

2. **Read all wiki pages** and check for:

   ### Contradictions
   - Claims in one page that conflict with another
   - Data points that don't match across pages
   - Report each with: page A says X, page B says Y

   ### Orphan pages
   - Pages with no inbound `[[wikilinks]]` from other pages
   - These may need cross-references added, or may be candidates for merging

   ### Missing pages
   - `[[wikilinks]]` that point to pages that don't exist yet
   - Important concepts mentioned in text but lacking their own page

   ### Stale content
   - Pages whose claims have been superseded by newer sources
   - Check `updated` dates in frontmatter against source dates

   ### Missing cross-references
   - Pages that discuss the same topic but don't link to each other
   - Entity pages that should reference each other

   ### Index consistency
   - Pages that exist in `wiki/` but aren't listed in `wiki/index.md`
   - Entries in `wiki/index.md` that point to non-existent pages

   ### Frontmatter issues
   - Pages missing required frontmatter fields
   - Inconsistent tags or types
   - **Exemption**: pages with `type: index | log | overview` are system meta files and only require `title`, `type`, `updated` (plus `created` once set). Do NOT flag them for missing `sources` or `tags`.

3. **Generate a lint report** organized by severity:
   - **Errors**: contradictions, broken links, missing index entries
   - **Warnings**: orphan pages, stale content, missing cross-references
   - **Suggestions**: new pages to create, new sources to investigate, questions to explore

4. **Ask the user** which issues to fix. Don't auto-fix without confirmation.

5. **Append to `wiki/log.md`**:
   ```
   ## [YYYY-MM-DD] lint | Wiki health check
   Errors: <count>, Warnings: <count>, Suggestions: <count>
   ```

## Tips

- Suggest new questions the user might want to investigate
- Suggest new sources that could fill knowledge gaps
- Recommend merging pages that overlap significantly
