---
name: word-and-excel-docs
description: Use when the user asks for an editable Word proposal, executive report (.docx), or formula-backed Excel workbook (.xlsx) created or updated in Slaide.
---

# Word Reports & Excel Workbooks Workflow (Slaide)

1. For **Word client proposals, memos, business plans, or executive reports**: call Slaide's `create_document` with `document_type: "document"` and export via `export_document` (`format: "docx"` or `"pdf"`).
2. For **Excel spreadsheets or financial models**: call `create_document` with `document_type: "spreadsheet"`, inspect sheet previews with `get_document`, and export via `export_document` (`format: "xlsx"`).
3. Pass all source notes, numbers, or attached documents explicitly through `provided_content` or `files` without inventing figures.
