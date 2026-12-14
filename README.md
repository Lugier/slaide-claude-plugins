# Slaide Plugins for Claude

Three workflow-focused Claude Plugin bundles connecting via OAuth 2.1 to Slaide's hosted Streamable-HTTP MCP server (`https://app.slaide.de/api/mcp`):

1. **`ai-presentation-maker`** (`plugins/ai-presentation-maker`) — General AI presentation maker converting prompts, notes, URLs, or attached files into editable PowerPoint (`.pptx`) decks.
2. **`slides-pitch-decks-powerpoint`** (`plugins/slides-pitch-decks-powerpoint`) — Investor pitch decks, board/sales slides, and surgical single-slide edits (`expected_version`).
3. **`word-reports-excel-proposals`** (`plugins/word-reports-excel-proposals`) — Editable Word client proposals/reports (`.docx`) and formula-ready Excel workbooks (`.xlsx`).

## Install via Claude Code

```text
/plugin marketplace add Lugier/slaide-claude-plugins
/plugin install ai-presentation-maker --marketplace slaide-claude-plugins
/plugin install slides-pitch-decks-powerpoint --marketplace slaide-claude-plugins
/plugin install word-reports-excel-proposals --marketplace slaide-claude-plugins
```

## Privacy & Support

- Documentation: https://www.slaide.de/ai-assistants
- Privacy Policy: https://www.slaide.de/privacy
- Support: info@slaide.de
