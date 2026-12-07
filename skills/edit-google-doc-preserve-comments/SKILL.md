---
name: edit-google-doc-preserve-comments
description: "Safely update a user-authorized Google Doc while retaining existing images, comment threads, and their exact text anchors; includes inserting new sections, lists, and native tables via the Docs API."
---

# Update Google Docs without disturbing comments or images

Use only when the user explicitly authorizes document edits. Do not create, resolve, delete, or rewrite comments unless separately authorized.

## Snapshot and protect

1. Use the authenticated API access procedure in `read-google-docs-with-comments`. Capture an existing OAuth token without displaying or saving it.
2. Fetch Docs JSON with `includeTabsContent=true` and `suggestionsViewMode=SUGGESTIONS_INLINE`. Save the revision ID and tab ID. Fetch Drive file metadata with `supportsAllDrives=true` and `capabilities(canEdit)`.
3. Read all Drive comments/replies, including IDs, content, quote, anchor, resolved/deleted state, authors and timestamps. Save a snapshot.
4. Export DOCX. It contains `word/comments.xml` and actual `w:commentRangeStart` / `w:commentRangeEnd` markers in `word/document.xml`. Walk document text between these markers to capture each comment's actual anchor text. Some anchors include the paragraph newline. Save embedded `word/media/*` bytes too.
5. Build a paragraph map from Docs JSON, including start/end indices, full text, style, table location and inline-object IDs. Protect the WHOLE paragraph for each comment, plus every image paragraph. Find unique quoted passages, decoding HTML entities in Drive's quotedFileContent. If uncertain, protect more or stop rather than guessing.
6. Inspect pending suggestions. Do not silently accept/reject or overwrite them.

If the API rejects `commentsViewMode`, use Drive comments and DOCX anchors.

## Prepare surgical changes

- Keep protected passages verbatim and explain that those few sentences may intentionally differ from the target text.
- Use one authorized writer per document; reviewers can prepare and audit edit plans.
- Use UTF-16 indices from Docs. JS string indices use UTF-16. Python code-point length is not generally interchangeable (`len(s.encode("utf-16-le"))//2`).
- Prefer common-prefix/suffix text diffs within each unprotected paragraph. Retain paragraph terminal newlines. Keep an empty separating paragraph between adjacent native tables.
- TextRun U+E907 may represent an opaque non-text object. InsertText strips BMP private-use characters. Do not delete and reinsert opaque markers or assume they can be edited in isolation.
- Whole-table deletion is supported using complete structural ranges. Never delete a partial table or its preceding newline alone.
- Reject any text/style range overlapping a protected paragraph. An insertion at a protected paragraph's start is also inside that paragraph. An insertion after its terminal newline may be outside it.
- Apply text edits in descending original-index order. Include tabId in every Range/Location. Do not use document-wide replace/import operations.

## Structural inserts: sections, lists, tables

- **Insert whole sections as one `insertText`** (paragraphs joined by `\n`) either at `endIndex-1` of the preceding paragraph ("after", text starts with `\n`) or at `startIndex` of the following paragraph ("before", text ends with `\n`). Then `updateTextStyle` the whole span with `textStyle:{}` and fields `bold,italic,underline,strikethrough,smallCaps,link,foregroundColor,backgroundColor,fontSize,weightedFontFamily,baselineOffset` to strip inherited link/bold, then apply per-paragraph `updateParagraphStyle` (copy `namedStyleType`/`spaceBelow` from an existing heading/body sample, fields `*`) and per-run bold/link styles.
- **Bullets inherit from the split paragraph.** To retain a custom bullet style and nesting level, split an existing item at that level. Use `deleteParagraphBullets` for non-list paragraphs inserted inside a list.
- **Links:** external `{"link":{"url":...}}`; in-doc heading links `{"link":{"heading":{"id":<paragraphStyle.headingId>,"tabId":...}}}`. Match the target document’s existing link style.
- **Tables:** insert a placeholder paragraph (e.g. `⟦TABLE0⟧`) with the section text; later, per table: `deleteContentRange` the placeholder text (keep its newline) + `insertTable{rows,columns,location}` in one batch; refetch; populate cells in descending `content[0].startIndex` order with insertText + style resets + bold header row; refetch and delete the now-empty paragraph after the table only if another paragraph follows. Equal-width columns squeeze text: set `updateTableColumnProperties` with `widthType FIXED_WIDTH` and explicit PT widths per column.
- Verify by exporting `text/markdown` and diffing against the local source after normalizing Docs escapes (`\-`, `\+`, `\_`, `\$`, `| :---- |`, `{#anchor}` heading suffixes).

## Apply and format

1. Immediately before writing, recheck the revision and complete comment snapshot.
2. Use `writeControl.requiredRevisionId` on each atomic `documents:batchUpdate`. A stale revision or invalid request should reject the whole batch. Re-read before fixing a rejected operation.
3. A timeout is an ambiguous result, not proof of failure. Fetch the actual document and comments before retrying.
4. Re-fetch indices after text or structural changes. Add native table rows through insertTableRow, then fetch their empty paragraph indices and populate cells in descending order.
5. Format only changed, unprotected paragraphs. Avoid bulk style ranges next to protected content. Removing bullets can leave indentation, so reset indentation where appropriate.
6. The Docs numbered-list preset is `NUMBERED_DECIMAL_ALPHA_ROMAN`, not the Slides-style `NUMBERED_DIGIT_ALPHA_ROMAN`. Inspect the live Docs discovery schema when enum names are uncertain.

## Verify before delivery

- Re-read Drive comments and compare full thread records with the snapshot.
- Export DOCX again and compare comment author/date/content AND actual anchored text. Do not rely solely on cached Drive quotes.
- Compare embedded image bytes, inline-object ID, dimensions, crop, and other properties. Ignore expiring contentUri values when comparing metadata.
- Confirm code examples remain byte-equivalent after accounting for existing document object markers.
- Export PDF, `pdftoppm -r 60 -png`, and visually inspect the image page and rewritten sections/tables.
- Report what changed and any protected-text exceptions. Keep snapshots session-local. Discard temporary token references after completion.
