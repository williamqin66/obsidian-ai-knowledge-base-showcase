# Ingest Workflow V1

Use this workflow only when the user explicitly asks to ingest one or more sources.

## Inputs

- Source path or URL:
- Inbox intake channel, if applicable:
- Intended source category:
- User's research question or emphasis:
- Whether an Inbox item may be moved:
- Expected output scope:

## 1. Preflight

1. Read root `AGENTS.md`.
2. Run `git status --short --branch`.
3. Identify unrelated changes and preserve them.
4. For a large ingest, ensure a recoverable Git snapshot exists.
5. Read recent entries in `90 System/Logs/ingest-log.md`.
6. Confirm the task does not require installing a plugin.

## 2. Preserve and classify the source

1. If the source is under `00 Inbox/`, record its intake channel (`Newledge/`, `RSS/`, `Bilibili/`, `Apple Books/`, `Web/`, `Mobile/`, or `Manual/`) only as provenance. The channel is temporary routing metadata, not a final knowledge or source classification. Under `Apple Books/`, treat `Current/` as the active plugin-managed snapshot and `Current-bk-*` directories as recovery backups rather than independent Inbox items.
2. Determine the correct `10 Sources/` category from the material itself:
   - `Clippings/` for webpages, articles, newsletters, and other faithful web captures, including read-later exports in Markdown.
   - `Papers/` for academic papers and source-faithful paper notes.
   - `Books/` for books and chapter-level source material.
   - `Documents/` for reports, white papers, official documents, course materials, and similar reference documents.
   - `Notes/` for user-authored source notes used as evidence inputs.
3. Classify by provenance and content type rather than intake channel or file format. A PDF paper arriving through `00 Inbox/Web/` still belongs in `10 Sources/Papers/`; a web-downloaded white paper may belong in `10 Sources/Documents/`. Do not create a standalone PDF category.
4. Preserve the original source exactly. Do not modify, summarize, normalize, translate, or rewrite content while it remains in Inbox or after it becomes a Source.
5. During an explicitly authorized ingest, if an Inbox source has been successfully classified, prefer moving it to the verified canonical `10 Sources/` destination instead of retaining a duplicate copy. Verify byte/content completeness and link targets before considering the move successful.
6. If the source is an attachment, keep it in the appropriate `10 Sources/` category or `99 Assets/` and create an accompanying Source note only when useful.
7. Do not delete an Inbox item as cleanup without explicit approval; an authorized and verified move into `10 Sources/` is not treated as deletion.
8. For a suspected duplicate, first verify that the canonical Source exists and represents the same source identity. Compare hashes when possible. If export wrappers differ, compare the normalized original body and confirm that the differences are limited to intake metadata, export headings, blank lines, or equivalent formatting; do not treat files with unique annotations, attachments, or source content as duplicates.
9. Before deleting a verified duplicate, report the Inbox path, canonical Source path, and comparison evidence to the owner. Delete only after explicit owner approval. If equivalence cannot be established confidently, retain both files.

### Inbox Normalize

- Markdown from Newledge, Web Clipper, mobile apps, and manual imports may use different YAML, title formats, and metadata fields.
- Read and interpret available metadata during an authorized ingest, but do not rewrite the original merely to impose a common format.
- Preserve original source and provenance metadata whenever possible.
- Apply the consistent Wiki template only to pages in `20 Wiki/`.
- Do not require Newledge and Web Clipper to produce identical Markdown structures.
- The arrival of a new Inbox file is not authorization to ingest it. Wait for an explicit user request.

### Newledge-linked content

When an authorized ingest includes material from `00 Inbox/Newledge/`:

1. Determine whether each item is a complete external article or webpage, a Highlight, or a user-authored Note / Annotation. Use metadata, title structure, content, and related-content fields together; do not assume every Markdown file is an independent article.
2. Route complete external content to the appropriate canonical Source category based on the material itself, commonly `10 Sources/Clippings/` but also `Papers/`, `Books/`, or `Documents/` when applicable.
3. Route Highlights, Notes, and Annotations to `10 Sources/Notes/` as user annotation while preserving their original body and provenance metadata.
4. Parse `关联内容` and equivalent metadata fields. Resolve the referenced item to its canonical `10 Sources/` path and preserve the relationship. Establish bidirectional discoverability without rewriting original bodies by using a permitted companion/relationship record with an explicit `[[wikilink]]` from the annotation to the Source and Obsidian backlinks or an equivalent sidecar relation from the Source side.
5. When ingesting a Source, search the Newledge Inbox for explicitly associated Highlights, Notes, and Annotations and read them together with that Source. Do not pull unrelated Newledge items into the ingest.
6. Treat Highlights as signals of user attention that guide synthesis priorities, not as factual evidence. Important external claims must still cite the underlying external Source.
7. Keep user Notes clearly attributed and separate from external Source claims. Stable, reusable ideas from a Note may be integrated into an existing canonical Wiki page with provenance recorded as user annotation.
8. Do not create a Wiki page for each Highlight or short Note. A pure Highlight normally creates no standalone Wiki page. Consider a new canonical Wiki page only when a user Note itself has independent explanatory value, is likely to support multiple pages, or is expected to accumulate knowledge over time.
9. Do not normalize or rewrite Newledge bodies merely to match another tool's Markdown format.

### RSS synchronized content

When an authorized ingest includes material from `00 Inbox/RSS/`:

1. Treat the item as a user-curated external-source candidate. Automatic synchronization into Inbox is allowed, but it does not itself authorize Source or Wiki changes.
2. Preserve the synchronized note body and all available provenance metadata. Keep `rss_hash` and `url` intact so the import identity and original page remain auditable.
3. Classify the item by its actual provenance and content. A typical article belongs in `10 Sources/Clippings/`; a paper, book chapter, report, or user-authored note may belong elsewhere.
4. Before moving the note out of Inbox, check whether it remains in the reader's saved stream. The installed plugin's duplicate index is scoped to its output folder, so moving an item that remains starred can cause a later automatic sync to import it again.
5. If moving would create an unresolved re-import risk, leave the note in `00 Inbox/RSS/` and report the pending handling choice rather than creating an untracked duplicate.
6. Re-check this behavior after plugin updates; do not assume a newer version retains the same duplicate and synchronization semantics.

### Bilibili synchronized content

When an authorized ingest includes material from `00 Inbox/Bilibili/`:

1. Treat the note as a user-selected video transcript candidate. Saving it through Bilibili Obsidian Clipper authorizes Inbox creation only and does not itself authorize Source or Wiki changes.
2. Preserve the generated Markdown body, timestamps, canonical video URL, and all available provenance metadata. Keep `bvid` and `cid` intact so the video and current part remain auditable.
3. Use `bvid` plus `cid` as the primary duplicate identity. Do not treat an export date in the filename as evidence that a second note represents different source content.
4. Treat hot comments, when intentionally included, as audience reaction rather than claims by the author. Keep extension-generated AI summaries or conversations separate from the source-faithful transcript and label them as synthesis.
5. Route a typical transcript to `10 Sources/Clippings/` as a faithful web/audiovisual capture. Use `Papers/`, `Documents/`, `Books/`, or `Notes/` only when the material itself genuinely belongs there.
6. Before moving or copying a transcript, search the target Source category for the same `bvid` and `cid`. If an equivalent canonical Source already exists, follow the normal duplicate comparison and approval policy.
7. Re-check output-path, overwrite, frontmatter, and localhost credential behavior after either the clipper or Local REST API plugin is upgraded.

### Apple Books incremental content

When an authorized ingest includes `00 Inbox/Apple Books/Current/`:

1. Treat `Current/` as a mutable, plugin-managed active snapshot. Read it in place and leave every snapshot file unchanged; never move it to `10 Sources/` or delete it after ingest.
2. Exclude every `00 Inbox/Apple Books/Current-bk-*` directory from inventory, counts, candidate selection, comparisons, and ingest. These are recovery backups, not independent inputs.
3. Load `90 System/State/apple-books-ingest-state.json`. For each annotation, prefer the stable Apple Books Highlight Link (`bookId#highlightLocation`) as its identifier. When absent, compute a deterministic SHA-256 fingerprint from the normalized book identity, chapter, context, highlight, and note fields.
4. On a book's first tracked run, search `10 Sources/` and recent ingest-log entries for previously absorbed annotations before treating every snapshot record as new.
5. Process only identifiers not already recorded. Copy the exact new annotation block, with Apple Books provenance and locator intact, into an appropriate canonical Source; do not create a fresh full-book snapshot on every import.
6. Route source-faithful book excerpts and highlights to `10 Sources/Books/`. Route clearly user-authored standalone Notes or Annotations to `10 Sources/Notes/`, and keep them distinct from the book author's claims.
7. Use Highlights as attention signals and source evidence only to the extent supported by the underlying book text. Do not create a Wiki page per highlight or short note.
8. Update Wiki and MOC pages only under the normal canonical-page rules. Record the processed identifier in the state file only after Source, Wiki, links, and ingest-log changes have passed validation.
9. If a previously processed annotation disappears or changes in a later `Current/` snapshot, do not delete or silently rewrite canonical Sources or Wiki content. Report the difference for owner review.
10. Never use `Current-bk-*` to fill a gap automatically. Recovery from a backup is a separate, explicitly authorized operation.

## 3. Understand the source

1. Read the source thoroughly, including relevant figures or attachments.
2. Identify major claims, concepts, entities, evidence, limitations, contradictions, and open questions.
3. Separate direct source claims from Codex inference.
4. Record locators such as page, section, chapter, or timestamp where useful.

## 4. Search before writing

Search `20 Wiki/` and `30 MOC/` for:

- Exact and variant titles.
- YAML aliases.
- Headings and key phrases.
- Existing canonical pages in adjacent domains.
- Related pages that should be updated.

Prefer updating an existing canonical page. Create a new Wiki page only if no page adequately represents the concept and the concept meets at least one of these conditions:

- It has independent explanatory value.
- It is likely to be referenced by multiple pages.
- It is expected to accumulate knowledge over time.

Otherwise, integrate the concept into an existing canonical page to avoid excessive fragmentation.

## 5. Plan Wiki changes

Before editing, list:

- Existing Wiki pages to update.
- New Wiki pages genuinely required.
- MOC links to add or adjust.
- Source citations to add.
- Related Newledge Highlights or user Notes, with their role marked as attention signal or user annotation rather than external evidence.
- Contradictions or uncertainty requiring user review.

A single source may update several Wiki pages. Do not force all information into one summary page.

## 6. Update the Wiki

1. Use `90 System/Templates/Wiki.md` for new pages.
2. Integrate new knowledge into existing structure instead of appending disconnected summaries.
3. Add `[[wikilinks]]` to related canonical pages.
4. Link important claims to `10 Sources/`.
5. Preserve conflicting claims and explain their evidence instead of silently choosing one.
6. Update `updated`; do not change `created` on existing pages.

## 7. Update navigation

1. Add canonical pages to the relevant MOC.
2. Use a one-line navigation annotation when it improves scanning.
3. Do not move detailed content into MOCs.
4. Update `30 MOC/Home.md` only when top-level navigation changes.

## 8. Log the ingest

Append to `90 System/Logs/ingest-log.md` using:

```markdown
## [YYYY-MM-DD HH:mm] ingest | Source title

- Source: [[10 Sources/...|Source title]]
- Action: added / classified / re-ingested
- Created: ...
- Updated: ...
- MOCs: ...
- Findings: ...
- Open questions: ...
- Git: pending
```

Do not rewrite previous log entries.

## 9. Validate and hand off

1. Check Wiki links and source paths.
2. Confirm no original source content was modified.
3. Review the Git diff and ensure only intended files are included.
4. Commit with a descriptive message and push when authorized.
5. Update the log entry with the commit hash if practical.
6. Report every created and updated file, plus unresolved questions.
