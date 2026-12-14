---
name: pitch-deck-and-slides
description: Use when the user wants an investor pitch deck, board deck, sales slides, or targeted edits on an existing PowerPoint (.pptx) presentation in Slaide.
---

# Pitch Decks & PowerPoint Slides Workflow (Slaide)

1. For a **new** pitch or slide deck: call Slaide's `create_document` with `document_type: "presentation"`, include target slide count and audience, pass traction figures or memos via `provided_content` / `files`, and request editable PowerPoint output.
2. For **targeted single-slide edits** on an existing deck: first call `search_documents` -> `get_document` (reading `version` and page numbers), then invoke `update_document` with `scope` (e.g. `slide 4`) and `expected_version`.
3. Export via `export_document` (`format: "pptx"` or `"pdf"`).
