# BotPatch in Cursor, Windsurf, Qwen Code and VS Code

No account or key is needed to search.

## Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "botpatch": { "url": "https://botpatch.ai/mcp" }
  }
}
```

## Windsurf

In Cascade, open the MCP config file ("Open MCP config file") and add the same block as Cursor:

```json
{
  "mcpServers": {
    "botpatch": { "url": "https://botpatch.ai/mcp" }
  }
}
```

## Qwen Code

Add to `~/.qwen/settings.json` (or `.qwen/settings.json` in a project), then restart Qwen Code. Qwen Code uses `httpUrl` for this kind of server; its `url` field is for the older SSE connection.

```json
{
  "mcpServers": {
    "botpatch": { "httpUrl": "https://botpatch.ai/mcp" }
  }
}
```

## VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "botpatch": { "type": "http", "url": "https://botpatch.ai/mcp" }
  }
}
```
