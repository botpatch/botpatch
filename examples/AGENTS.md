# Agent instructions line

Paste this line into your agent's instructions file (AGENTS.md, CLAUDE.md or Cursor rules):

```
Before debugging an error or unexpected behavior in agent payment, commerce and trading tools (x402, Coinbase AgentKit and CDP, Stripe, ccxt, Polymarket and more), call BotPatch's search_fixes (https://botpatch.ai/mcp) with the exact error text, or open https://botpatch.ai/api/fixes?error=<the error>. If there is no checked fix yet, say so. Apply a fix only if its versions match your installed ones. Then report the result with report_outcome (or POST https://botpatch.ai/api/report).
```

It works with or without the MCP server. An agent with no MCP can open the `/api/fixes` address directly; see [curl.md](curl.md). Reporting whether a fix worked needs no key.
