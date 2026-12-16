# Black Flag Alert MCP Server

[![PyPI](https://img.shields.io/pypi/v/bfa-mcp)](https://pypi.org/project/bfa-mcp/)
[![Glama MCP Server](https://glama.ai/mcp/servers/lorquaid/black-flag-alert-mcp/badges/score.svg)](https://glama.ai/mcp/servers/lorquaid/black-flag-alert-mcp)
[![Glama MCP Connector](https://glama.ai/mcp/connectors/com.blackflagalert/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.blackflagalert/mcp)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lorquaid-black-flag-alert-mcp-ce6d64e2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lorquaid-black-flag-alert-mcp-ce6d64e2)

UK company credit-risk intelligence as native tools for your AI agent — Claude,
Cursor, Windsurf, Cline, ChatGPT connectors, Gemini, or any Model Context
Protocol client.

Black Flag Alert scores every limited company registered in England & Wales with
the R-Score (0–100) — filed accounts, filing behaviour, charges, CCJs and High
Court winding-up activity combined into one score — and serves it through one
hosted MCP endpoint or local stdio wrapper.

- Hosted MCP endpoint: https://blackflagalert.com/api/mcp (Streamable HTTP, MCP 2025-06-18; unauthenticated `initialize` and `tools/list` supported)
- OAuth protected-resource metadata (RFC 9728): https://blackflagalert.com/.well-known/oauth-protected-resource
- API discovery index: https://blackflagalert.com/.well-known/apis.json
- Free 14-day trial API key (100 calls + 20 contact lookups/day, no card): https://blackflagalert.com/developers
- Coverage: England & Wales (5.1M companies, ~3.64M R-Scored). SC/NI/R/FC/OE prefixes are out of coverage.
- Methodology & benchmarks: https://blackflagalert.com/methodology

## Inspect & Try Online (Glama)

Listed and independently graded on [Glama MCP Servers](https://glama.ai/mcp/servers/lorquaid/black-flag-alert-mcp)
and as a [Glama Remote MCP Connector](https://glama.ai/mcp/connectors/com.blackflagalert/mcp), where you can:

- browse all 6 tool definitions and check the server quality score
- test the tools online using [Glama MCP Inspector](https://glama.ai/mcp/inspector)

## Tools

| Tool | What it does | Metering |
|---|---|---|
| `search_companies` | Find a company's 8-char number from its name (up to 20 matches) | free |
| `get_company` | Full profile: R-Score, financials, charges, CCJs, directors, narrative | calls |
| `get_risk_narrative` | Fast plain-English risk summary only (cheapest call) | calls |
| `get_contacts` | SMTP-verified emails, phone, domain | contact lookups |
| `batch_enrich` | Up to 50 companies in one call: score, status, overdue, exposure | calls |
| `usage` | Your key's rolling-24h usage vs limits | free |

## Quickstart: Get a free API key

```bash
curl -X POST https://blackflagalert.com/api/v2/signup \
  -H "Content-Type: application/json" \
  -d '{"email": "you@company.com"}'
```

Your trial key is returned immediately (14 days, 100 calls + 20 contact lookups per 24h).

## Connect (remote, no install)

Works with any client that supports remote Streamable HTTP MCP servers:

```json
{
  "mcpServers": {
    "black-flag-alert": {
      "type": "http",
      "url": "https://blackflagalert.com/api/mcp",
      "headers": {
        "Authorization": "Bearer bfa_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```

ChatGPT: Settings → Connectors → Create (paste the URL). Claude web: Settings →
Connectors → Add custom. Claude Code: `claude mcp add --transport http
black-flag-alert https://blackflagalert.com/api/mcp --header "Authorization:
Bearer <key>"`. Gemini: Settings → Apps → Connections.

## Install locally (stdio)

```bash
uv tool install bfa-mcp
# or run without installing:
uvx bfa-mcp
# or with pip:
pip install bfa-mcp
```

```json
{
  "mcpServers": {
    "black-flag-alert": {
      "command": "bfa-mcp",
      "env": { "BFA_API_KEY": "bfa_live_..." }
    }
  }
}
```

## Environment variables

| Variable | Required | Default |
|---|---|---|
| `BFA_API_KEY` | yes | — |
| `BFA_BASE_URL` | no | `https://blackflagalert.com` |

## Example

> **You:** "Should we extend £20k credit to Kimmeridge Projects?"
>
> **Agent:** `search_companies("Kimmeridge Projects")` → `04466987` →
> `get_company("04466987")` → "R-Score 93.87 (Very Low risk), no CCJs, no
> outstanding charges, net assets £254K. Suggested exposure: £24,000."

## License

MIT
