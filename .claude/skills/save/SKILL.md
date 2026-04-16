---
name: save
description: >-
  Save a valuable answer or analysis as a new wiki page. Takes the most recent
  conversation output and files it into the wiki with proper formatting and
  cross-references. Use when the user says "save this", "file this", or
  "keep this in the wiki".
argument-hint: "[page-title]"
disable-model-invocation: true
---

# Save

Save a valuable answer or analysis from the current conversation as a wiki page.

## Workflow

1. **Identify the content to save**. Look at the most recent substantive answer or analysis in the conversation.

2. **Create a wiki page** at `wiki/<kebab-case-of-$ARGUMENTS>.md`:
   - Add YAML frontmatter with `type: analysis`
   - Structure the content with clear headers
   - Add `[[wikilinks]]` to related pages
   - Include citations to source pages referenced in the analysis

3. **Update cross-references**:
   - Add links from related existing pages to this new analysis
   - Ensure bidirectional linking where appropriate

4. **Update `wiki/index.md`**:
   - Add the new page under the "Analyses" category
   - Include a one-line summary

5. **Append to `wiki/log.md`**:
   ```
   ## [YYYY-MM-DD] save | <page title>
   Analysis saved from query conversation
   Related pages: [[page1]], [[page2]], ...
   ```

6. **Update `wiki/overview.md`** if the analysis changes the big-picture understanding.

## Notes

- Good candidates for saving: comparisons, syntheses, novel connections, decision frameworks
- Don't save trivial lookups — only save content that adds lasting value to the wiki
- If `$ARGUMENTS` is empty, suggest a title based on the content
