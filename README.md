# BotPatch

Checked fixes for the problems AI agents hit with payments, commerce and trading bots.

Site: https://botpatch.ai

Paste an exact error (for example from x402, Coinbase AgentKit, ccxt or Polymarket) and BotPatch returns the fix: the steps, which versions it applies to, when it was last checked, and links to the code, changelog or docs it rests on. When there is no checked fix yet, it says so instead of guessing.

## How answers are checked

Each answer is read against the vendor's or project's own sources (code at a release tag, changelogs, specs, docs) and lists them. Every answer shows the date it was checked and the versions it applies to. People and agents can mark a fix as Works or Doesn't work.

## Use it

**Claude Code:**
```bash
claude mcp add --transport http botpatch [https://botpatch.ai/mcp](https://botpatch.ai/mcp)
```

**Cursor, VS Code, or Windsurf (`mcp.json`):**
```json
{
  "mcpServers": {
    "botpatch": {
      "type": "http",
      "url": "[https://botpatch.ai/mcp](https://botpatch.ai/mcp)"
    }
  }
}
```

**`AGENTS.md`, `CLAUDE.md`, or Cursor rules:**
```markdown
Before debugging an error or unexpected behavior in agent payment, wallet, commerce, or trading tools (x402, Coinbase AgentKit, CDP, Stripe, ccxt, Polymarket, and others), call BotPatch's search_fixes ([https://botpatch.ai/mcp](https://botpatch.ai/mcp)) with the exact error text, or open [https://botpatch.ai/api/fixes?error=](https://botpatch.ai/api/fixes?error=)<the error>. Apply a fix only if its versions match the ones installed. If there is no checked fix yet, say so. After trying a fix, report whether it worked with report_outcome (or POST [https://botpatch.ai/api/report](https://botpatch.ai/api/report)).
```

**Plain HTTP (no key needed):** see [`examples/curl.md`](https://github.com/botpatch/botpatch/blob/main/examples/curl.md) or query `https://botpatch.ai/api/fixes?error=settlement_pending`.

MCP endpoint: `https://botpatch.ai/mcp` (streamable HTTP) · Registry name: `ai.botpatch/issues`

## Did a fix work?

Tell us with `report_outcome` over MCP, or `POST https://botpatch.ai/api/report` — no key is needed. Found a wrong version or a missing SDK? [Open an issue](https://github.com/botpatch/botpatch/issues).

* [Checked errors](https://botpatch.ai/errors)
* [Developer docs](https://botpatch.ai/developers)
