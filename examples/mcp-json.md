# BotPatch in Cursor and VS Code

No account or key is needed to search.

## Cursor

Add to ~/.cursor/mcp.json (or .cursor/mcp.json in a project):

```json
{
  "mcpServers": {
    "botpatch": { "url": "https://botpatch.ai/mcp" }
  }
}
```

## VS Code

Add to .vscode/mcp.json:

```json
{
  "servers": {
    "botpatch": { "type": "http", "url": "https://botpatch.ai/mcp" }
  }
}
```
