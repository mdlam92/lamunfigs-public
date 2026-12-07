---
name: insert-google-doc-image-privately
description: "Insert a local diagram into an authorized Google Doc without public sharing, using a temporary private DOCX import and revision-guarded image insertion."
---

# Insert a local image into Google Docs privately

Use after the user authorizes editing a Google Doc. Read `skill://edit-google-doc-preserve-comments` and `skill://read-google-docs-with-comments` first. Follow their comment, suggestion, image, and revision protections.

## Problem

Docs `insertInlineImage` takes an image URI, rather than an upload body. A local PNG has no such URI. Do not make a Drive file public or place OAuth credentials in a URL.

## Private transfer

1. Snapshot the target Docs JSON, comments/replies, and DOCX. Confirm edit capability and identify an unprotected insertion point. Keep snapshots private and outside the repository.
2. Create an image-only DOCX in memory. A minimal ZIP needs `[Content_Types].xml`, `_rels/.rels`, `word/document.xml`, `word/_rels/document.xml.rels`, and `word/media/diagram.png`. The document has one DrawingML inline picture referring to the image relationship. Size in EMUs is points times 12,700.
3. Import it using `POST https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart`. Metadata has a unique temporary name and `mimeType: application/vnd.google-apps.document`. The media part has the DOCX MIME type. Use default private My Drive storage, no sharing changes, and inspect permissions to confirm owner-only access.
4. Fetch the temporary document through Docs with `includeTabsContent=true`. Obtain the imported picture's `embeddedObject.imageProperties.contentUri`. Keep that signed URI in memory only. Do not print it or copy it into repository files.
5. Immediately recheck the target revision and complete comment snapshot. Use `documents:batchUpdate` with `writeControl.requiredRevisionId`. To insert before an existing paragraph, insert a newline at its start and then `insertInlineImage` at the same index, using the target `tabId`. Set an aspect-preserving size within the content width. Do not replace or re-import the target document.
6. Re-fetch the target and export DOCX/PDF. Verify unchanged prose, comments and actual comment anchors, preserved existing images, and exactly the intended added image. Render its PDF page and inspect placement.
7. Delete only the temporary file ID returned by this operation, after checking its name and verifying successful insertion. Re-export the target to establish that the embedded picture persists independently of the scratch document.
8. Discard OAuth token and temporary signed-URI references. Retain only protected session snapshots as needed.

## Verification caveat

Google may resize or re-encode an imported image, so the exported image’s byte hash may differ from the source. Verify dimensions and aspect ratio, compare decoded pixels against an appropriately resized source, and visually inspect the PDF export. After deleting the temporary file, confirm the target image still exports with the same bytes.

## Safety

All bearer tokens go only in Authorization headers to Google APIs. Never broaden scopes, alter sharing, expose an image publicly, or replace the whole target document to work around insertion. A timeout after a write is ambiguous: read actual state before retrying.
