# BotPatch in Claude Code

Add the MCP server:

```bash
claude mcp add --transport http botpatch https://botpatch.ai/mcp
```

No account or key is needed to search.

## Try it

Start Claude Code and paste an error, for example:

```
My Node client fails on an x402 endpoint with UND_ERR_HEADERS_OVERFLOW. Look it up in BotPatch.
```

Claude calls `search_fixes` with the error text and gets back the fix steps, the versions it applies to, when it was checked, and the source links. After you try the fix, it can report whether it worked with `report_outcome`.

To check the server is connected, run `claude mcp list`.
