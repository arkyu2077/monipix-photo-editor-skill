# Monipix AI Photo Editor (`monipix-photo-editor`)

Precision AI photo editing in ChatGPT: remove objects, edit text in photos, change backgrounds, relight, and retouch with Monipix.

Powered by **Monipix** Remote MCP (`https://photo-editor.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-photo-editor-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-photo-editor-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-photo-editor": {
      "url": "https://photo-editor.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Replace the cluttered background of this product photo with a clean warm studio backdrop and natural contact shadow`
- `Change the storefront sign text in this photo to read MORNING COFFEE while matching the original font`
- `Open Monipix Photo Editor Studio to see edit modes and my recent edits`

## Links
- Product page: https://monipix.com/tools/image-to-image
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
