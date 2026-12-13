# Agent instructions block

Paste this into your agent's instructions file (AGENTS.md, CLAUDE.md or Cursor rules):

```markdown
## BotPatch
When a payment, wallet or exchange SDK (x402, ccxt, polymarket, kalshi, stripe, binance, cdp, solana) returns an error, an HTTP 4xx/5xx or a deprecation warning, call botpatch search_fixes with the exact message and installed version before guessing.
Apply a fix only if its versions match yours. If there's no checked fix, say so.
Server: https://botpatch.ai/mcp (no key). Without MCP: https://botpatch.ai/api/fixes?error=<the error>
```

It works with or without the MCP server. An agent with no MCP can open the `/api/fixes` address directly; see [curl.md](curl.md).
