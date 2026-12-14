---
name: ai-presentation-maker
description: Use when the user asks to create or convert a topic, brief, URL, notes, or attached file into an editable PowerPoint (.pptx) presentation with Slaide.
---

# AI Presentation Maker Workflow (Slaide)

1. For a **new** presentation from a topic, notes, URLs, or attached files: call Slaide's `create_document` with `document_type: "presentation"`, passing the user's goal in `instruction`, raw facts/data in `provided_content`, optional `source_urls`, and any uploaded `files` untouched.
2. Do NOT manually draft slide-by-slide layout markup yourself unless the user supplied an explicit slide outline — let Slaide's presentation agent design the `.pptx` with the user's saved brand kit.
3. For an **existing** deck: search with `search_documents`, inspect with `get_document`, and update selectively with `update_document` (`expected_version`).
4. When finished or requested, export native editable PowerPoint via `export_document` (`format: "pptx"`).
