# Installation

## Requirements

- Python ≥ 3.8
- `requests` (installed automatically)

## Install

```bash
pip install tradeflags
```

## Get an API key

1. Sign in at https://tradeflags.com and open the account dashboard.
2. Issue a key. Keys are named `tf_live_...` and are per-organisation.
3. The Free tier is 1,000 calls/month; higher tiers add quota and features.

The same key serves all three interfaces — MCP, REST and this SDK — and they
share one call quota.

## Configure

Pass the key to the client:

```python
import tradeflags

client = tradeflags.Client(api_key="tf_live_YOUR_KEY")
```

Or set it in the environment and use the module-level convenience functions
(no client object):

```bash
export TRADEFLAGS_API_KEY="tf_live_YOUR_KEY"
```

```python
import tradeflags

r = tradeflags.universe__list()   # module-level shortcut
```

## Optional: pandas

```bash
pip install "tradeflags[pandas]"
```

Adds `client.to_frame(...)` to turn a tool's rows into a `DataFrame`.

## Install from source (development)

```bash
pip install "tradeflags @ git+https://github.com/a3igner/tradeflags-sdk.git"
```
