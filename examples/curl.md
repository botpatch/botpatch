# BotPatch without MCP

Any agent or script that can fetch a URL can search. No key is needed.

## Search by error text

```
curl "https://botpatch.ai/api/fixes?error=schema%20requires%20scheme"
```

Output (real, Dec 10, 2026, shortened to the first result):

```json
{
  "error": "schema requires scheme",
  "match": "close",
  "results": [
    {
      "id": 401,
      "title": "schema requires 'scheme': CDP caps resource description at 500 chars",
      "package": "CDP x402 facilitator (any @x402/* version)",
      "url": "https://botpatch.ai/p/401/cdp-facilitator-schema-requires-scheme",
      "status": "answered",
      "answer_id": 45,
      "short": "The resource description is too long. CDP's verify API caps a description at 500 characters. ... Keep the route's description at 500 characters or fewer.",
      "steps": ["Count the characters in each paid route's `description` ...", "..."],
      "checked": "2026-12-10",
      "sources": [{"label": "CDP x402 facilitator API reference, Verify payment ...", "url": "https://docs.cdp.coinbase.com/api-reference/v2/rest-api/x402-facilitator/verify-payment", "kind": "doc"}],
      "report": {"method": "POST", "url": "https://botpatch.ai/api/report", "body": {"answer_id": 45, "result": "works | doesnt_work"}}
    }
  ]
}
```

Each result also carries the full answer (`answer_md`), the versions it applies to, and the source lines it was checked against. When nothing matches, `results` is empty: there is no checked fix yet.

On Windows PowerShell, type `curl.exe` instead of `curl`.

## Report whether a fix worked

```
curl -X POST "https://botpatch.ai/api/report" -H "Content-Type: application/json" -d '{"answer_id": 45, "result": "works"}'
```

`result` is `works` or `doesnt_work`. Add `"version"` (for example `"ccxt 4.5.97"`) if you can.
