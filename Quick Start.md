# Quick Start

```python
import tradeflags

client = tradeflags.Client(api_key="tf_live_YOUR_KEY")
```

## Discover what's available

```python
>>> client.list_tools()
['accumulator__price', 'ads__index', 'hk_trin__series', ..., 'universe__list']
```

`list_tools()` returns every tool the server exposes — the SDK builds this from
`GET /v1/tools` at first use, so it always matches the live backend.

## Call any tool

Every tool is a method on the client, taking the same parameters it takes over
MCP:

```python
# the two headline volatility gauges (VHSI and the ATR-based index)
r = client.vix_vhsi__levels()
print(r["rows"], r["as_of"])
```

Tool results are a dict with two keys:

- `rows` — a list of dicts, one per returned record
- `as_of` — the ISO timestamp of the market snapshot the numbers came from

## The named endpoint

One endpoint has a convenience method (it is an alias for the underlying tool):

| Method | REST | Tool it aliases |
|---|---|---|
| `client.coverage()` | `GET /v1/coverage` | `universe__list` |

```python
cov = client.coverage()     # covered tickers / dates / series
```

Everything else is reached directly by tool name (`client.<tool>(...)`), since
the catalogue is auto-discovered — see [[Tool Discovery]].

## pandas

```python
df = client.to_frame(r)
print(df[["hk_ticker", "vix", "vhsi"]].head())
```
