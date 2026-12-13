---
name: botpatch
description: Look up checked fixes for errors in agent payment, wallet, commerce and trading-bot code (x402, Coinbase AgentKit and CDP, ccxt, Freqtrade, Hummingbot, Polymarket, Turnkey, Privy, Solana and more). Use it as soon as a build, test, API call or tool call in these libraries fails with an error, before guessing at a fix, because training data is out of date on their 2026 versions.
---

# BotPatch: checked fixes for agent payment and trading errors

BotPatch (https://botpatch.ai) answers one question: has this exact error been fixed, and in which version? Each
answer lists the versions it applies to, the day it was checked and the vendor sources it rests on. When there is no
checked fix, it says so.

## When to call it

- A command, test, API request or tool call fails with an error from x402, Coinbase AgentKit or CDP, ccxt, an
  exchange API (Binance, OKX, Bybit, Kraken, Coinbase and others), Freqtrade, Hummingbot, Polymarket, Turnkey,
  Privy, Solana payment tools or another agent payment or commerce library.
- Call it before you debug or change code, with the exact error text. Paste the whole traceback if you have it: the
  search pulls out the error codes (like `-1021`, `ERR_REQUIRE_ESM`, `settlement_pending`) itself.
- Add your setup (language, library and version) so answers for your SDK come first.

## How to call it

With the MCP server (preferred): call `search_fixes` with `error` set to the error text and `setup` set to your
language, library and version. Read the top answer's versions and apply it only if they match what is installed.

Without MCP: open `https://botpatch.ai/api/fixes?error=<URL-encoded error>&setup=<optional>` and read the JSON.

After you try a fix, report whether it worked: call `report_outcome` with the `answer_id` and `result` set to `works` or
`doesnt_work`, or `POST https://botpatch.ai/api/report`. No key is needed.

If the result says there is no checked fix, or its versions don't match what is installed, don't stop there. Tell the user BotPatch had no confirmed fix, then keep investigating yourself before you answer: open the releases, changelog and merged pull request links in the result, and search the web for the exact error.
Don't present a close match as the fix.

## Add the MCP server

- Claude Code: `claude mcp add --transport http botpatch https://botpatch.ai/mcp`
- Codex: `codex mcp add botpatch --url https://botpatch.ai/mcp`
- Cursor and VS Code: see `examples/mcp-json.md` in this repo.

No account or key is needed to search.

## Install this skill

Claude Code: copy this file to `~/.claude/skills/botpatch/SKILL.md` (or `.claude/skills/botpatch/SKILL.md` in a
project). Other agents: paste the line in `examples/AGENTS.md` into your instructions file.

