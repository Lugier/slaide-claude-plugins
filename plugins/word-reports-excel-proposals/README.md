# Word Reports & Excel Proposals by Slaide

Generate editable client proposals, executive reports, business plans (`.docx`), and formula-ready Excel workbooks (`.xlsx`) directly from Claude conversations using Slaide.

## Capabilities

- **Editable Word Proposals & Reports (`.docx`):** Turn call notes, RFPs, or attached files into structured proposals, research reports, or business plans with headings, lists, and tables.
- **Live Formula-Backed Excel Workbooks (`.xlsx`):** Build structured financial sheets, pricing breakdowns, and multi-sheet spreadsheets exportable as `.xlsx`.
- **Direct Revisions & Brand Consistency:** Update specific sections or table values while keeping the rest of the document intact.

## Privacy & Remote Data Handling

Connects via OAuth 2.1 to Slaide (`https://app.slaide.de/api/mcp`). Only briefs, explicit source content, or files you choose to send for a document request are processed under your own authenticated Slaide account.

- Documentation: https://www.slaide.de/ai-assistants
- Privacy Policy: https://www.slaide.de/privacy
- Support: info@slaide.de

## Install in Claude Code

```text
/plugin install word-reports-excel-proposals --marketplace slaide-claude-plugins
```
