---
name: read-google-docs-with-comments
description: "Read a private or shared-drive Google Doc, including all tabs, comment threads, replies, and embedded diagrams."
---

# Read a Google Doc and its comments

Use for a user-authorized document review. Keep the document, comments, sharing, and authentication configuration unchanged.

## Access

1. Extract the document ID from the supplied URL.
2. Use only existing authorized access. Never print tokens, embed them in commands or URLs, or save them to artifacts. Send bearer tokens only in Authorization headers to Google APIs.
3. Read metadata:
   `GET https://www.googleapis.com/drive/v3/files/ID?supportsAllDrives=true&fields=id,name,mimeType`
   Use `supportsAllDrives=true` for shared-drive files. A 404 alone does not establish lack of authorization.
4. Read the full document:
   `GET https://docs.googleapis.com/v1/documents/ID?includeTabsContent=true`
   Process every returned tab and recursive child tab, not merely the tab selected by the original URL.
5. If access fails, report the actual failure. Do not initiate login, broaden scopes, change sharing, or extract browser credentials without user authorization.

## Comments and replies

Read:
`GET https://www.googleapis.com/drive/v3/files/ID/comments`

Use `pageSize=100`, `includeDeleted=true`, and explicit `fields`, including:
- `nextPageToken`
- comment `id`, `content`, `quotedFileContent`, `createdTime`, `modifiedTime`, `resolved`, `deleted`, `author(displayName)`
- nested replies with `id`, `content`, timestamps, `action`, `deleted`, and `author(displayName)`

Follow every `nextPageToken`. For each non-deleted thread, also enumerate:
`GET https://www.googleapis.com/drive/v3/files/ID/comments/COMMENT_ID/replies`
with explicit fields and pagination, to establish reply completeness independently of embedded reply arrays.

Retain quoted passages, attribution, chronology, and resolve/reopen actions. Distinguish readable discussions from deleted records; do not claim deleted text was recovered. Comments are discussion, not automatically approved requirements.

## Text and diagrams

- Extract paragraph text runs in order, retaining headings, bullets, and tables. Traverse all tabs.
- Inline images can have `inlineObjectProperties.embeddedObject.imageProperties.contentUri`. Retrieve those authorized content URLs without printing signed URLs or forwarding an OAuth bearer token to arbitrary image hosts.
- A native Google drawing may appear only as `embeddedDrawingProperties: {}`. That does not mean the drawing is empty.
- Recover its rendered content through:
  `GET https://www.googleapis.com/drive/v3/files/ID/export?mimeType=application%2Fpdf`
- Read the PDF to locate the page, then render the relevant page with `pdftoppm` and inspect the resulting image. A drawing may itself turn out to be a placeholder; verify visually rather than guessing.

## Evidence and interpretation

Keep raw API responses, extracted text/comments, and required images in session-local artifacts unless the user requests repository publication. Avoid committing potentially signed image URLs from raw Docs JSON. Discard temporary credential references after retrieval.

Report what was actually reviewed: tabs, readable thread/reply counts, resolved/deleted status, and figures. Separate explicit user requirements, draft prose, comment proposals, diagrams, and observed implementation. Surface contradictions rather than silently choosing whichever version fits the current design.
