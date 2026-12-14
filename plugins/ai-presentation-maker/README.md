# AI Presentation Maker by Slaide

Build editable PowerPoint (`.pptx`) presentations directly from Claude conversations using prompts, meeting notes, public URLs, or attached files (PDF, Word, Excel, PowerPoint, CSV, images).

## Capabilities

- **Prompt & Brief to Editable PowerPoint (`.pptx`):** Describe goal, audience, and target slide count; Slaide generates editable shapes, text frames, native tables, speaker notes, and brand-aligned visuals.
- **File Conversion:** Convert attached PDFs, reports, spreadsheets, or existing decks into structured presentations without manual copy-paste.
- **Targeted Edits & Version History:** Revise individual slides via natural language while keeping unchanged slides intact.

## Privacy & Remote Data Handling

This plugin connects to Slaide's remote OAuth 2.1 MCP server at `https://app.slaide.de/api/mcp`. Only the presentation brief, explicit source content/URLs, or chat attachments you choose to send during a presentation request are transmitted to `app.slaide.de` under your own authenticated Slaide account.

- Documentation: https://www.slaide.de/ai-assistants
- Privacy Policy: https://www.slaide.de/privacy
- Support: info@slaide.de

## Install in Claude Code

```text
/plugin install ai-presentation-maker --marketplace slaide-claude-plugins
```
