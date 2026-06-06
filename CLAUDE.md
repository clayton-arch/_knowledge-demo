# Personal Knowledge Base

This is a personal knowledge base: a structured store of raw source material and an
AI-maintained wiki distilled from it. Raw documents land in `raw/`, get processed into
clean, cross-linked wiki pages under `wiki/`, and any generated deliverables go to `outputs/`.

## Folder Structure

- `raw/` — Original source documents, dropped in as-is. The intake surface.
- `raw/_processed.md` — Intake ledger tracking what has been processed and what was
  intentionally skipped.
- `wiki/` — The AI-maintained knowledge wiki, distilled from `raw/`.
  - `wiki/index.md` — The wiki's table of contents, organized by category.
  - `wiki/sources/` — Pages summarizing individual source documents.
  - `wiki/entities/` — Pages about people, organizations, products, and places.
  - `wiki/concepts/` — Pages about ideas, topics, and concepts.
  - `wiki/log.md` — Narrative log of ingest activity over time.
- `outputs/` — Generated deliverables (reports, exports, summaries).
- `clients/` — One subfolder per client, each holding records for that engagement.
  - `clients/<client-name>/overview.md` — Client overview: what they do, current
    status, key contacts, and active projects.

## Rules

- **Never modify `raw/`.** Source documents are immutable. Read from them, never edit them.
- **`wiki/` is maintained by AI.** Wiki pages are generated and curated by the assistant,
  not hand-edited by the user.
- **Always update `wiki/index.md` when adding a wiki page.** Every new page under `wiki/`
  must get a corresponding entry in the index under the appropriate category header.
