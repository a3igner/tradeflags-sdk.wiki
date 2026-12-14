# TradeFlags Python SDK

A thin, typed client for the **TradeFlags API** — HK/US market breadth,
volatility, cross-asset risk and accumulator pricing. It wraps the same kernel
the MCP server and the REST API serve, so a script, a notebook and an AI agent
all return identical numbers, sharing one API key, one call quota and one audit
log.

- **Install:** `pip install tradeflags`
- **Repo:** https://github.com/a3igner/tradeflags-sdk
- **Site:** https://tradeflags.com
- **API base:** https://api.tradeflags.com

## Why three interfaces, one kernel

Every calculation (breadth composites, volatility surfaces, term-structure
ratios, accumulator pricing, network valuation) happens in **one place** on the
server. The MCP server, the REST API and this SDK are three *skins* over that
kernel — they differ only in how a client speaks to it:

| Interface | Who uses it |
|---|---|
| MCP server (`/mcp`) | AI agents (Claude, Hermes, Cursor) |
| REST API (`/v1/...`) | services, scripts, any HTTP client |
| Python SDK (`pip install tradeflags`) | notebooks, desks, automation |

Because the SDK auto-discovers the tool catalogue from `/v1/tools` on first
use, it can never drift from the server: a tool added to the backend is
available immediately, with no SDK upgrade.

## Pages

- [[Installation]] — install, authenticate, get a key
- [[Quick Start]] — first call, the named endpoint, pandas
- [[Tool Discovery]] — how the SDK mirrors the server catalogue
- [[Error Handling]] — the exception model and what each code means
- [[Examples]] — worked recipes for common workflows
