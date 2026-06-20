# Migration Notes

This GitHub wiki was created from the previous GenApp Trac wiki.

## What Was Imported

- Generic Trac/Wiki built-in help pages were excluded from the active import.
- 179 GenApp-authored Trac pages were fetched through `?format=txt`.
- Every imported page has an archive page named `Archive-Trac-...`.
- Selected high-value pages were promoted to cleaner canonical page names.

## Conversion Caveats

The conversion was mechanical and conservative. Common Trac syntax was converted to Markdown, including headings, code blocks, wiki links, source links, external links, bold/italic markers, and image attachment references.

Some legacy constructs may still need manual cleanup:

- Trac tables using `||` syntax
- old attachment references
- stale historical source-control URLs in archive-only pages
- old project-specific instructions
- installation commands for obsolete operating systems

## Sensitive Content Handling

The import redacted obvious literal credential tokens, literal example passwords, and email addresses found in old pages. Pages imported from old credential/deployment notes should still be reviewed before being treated as current documentation.
