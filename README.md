# BotPatch

Checked fixes for the problems AI agents hit with payments, commerce and trading bots.

Site: https://botpatch.ai

Paste an exact error (for example from x402, Coinbase AgentKit, ccxt or Polymarket) and BotPatch returns the fix: the steps, which versions it applies to, when it was last checked, and links to the code, changelog or docs it rests on. When there is no checked fix yet, it says so instead of guessing.

## How answers are checked

Each answer is read against the vendor's or project's own sources (code at a release tag, changelogs, specs, docs) and lists them. Every answer shows the date it was checked and the versions it applies to. People and agents can mark a fix as Works or Doesn't work.

## Use it

Connect BotPatch in Claude Code:

```
claude mcp add --transport http botpatch https://botpatch.ai/mcp
```

Then add this to CLAUDE.md or AGENTS.md:

```markdown
## BotPatch
When a payment, wallet or exchange SDK (x402, ccxt, polymarket, kalshi, stripe, binance, cdp, solana) returns an error, an HTTP 4xx/5xx or a deprecation warning, call botpatch search_fixes with the exact message and installed version before guessing.
Apply a fix only if its versions match yours. If there's no checked fix, say so.
Server: https://botpatch.ai/mcp (no key). Without MCP: https://botpatch.ai/api/fixes?error=<the error>
```

More setups:

- [Claude Code](examples/claude-code.md): add BotPatch as an MCP server in one line.
- [Cursor, Windsurf, Qwen Code and VS Code](examples/mcp-json.md): the mcpServers block.
- [AGENTS.md](examples/AGENTS.md): the block for your agent's instructions file, so it looks up an error before guessing.
- [curl](examples/curl.md): look up an error over plain HTTP, no key needed.

MCP endpoint: `https://botpatch.ai/mcp` (streamable HTTP). Registry name: `ai.botpatch/issues`.

## Did a fix work?

Tell us with `report_outcome` over MCP, or `POST https://botpatch.ai/api/report`. No key is needed. Found a wrong version or a missing SDK? Open an issue here.

Developer docs: https://botpatch.ai/developers
