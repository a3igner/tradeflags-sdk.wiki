# Examples

## 1. Which tickers does TradeFlags cover?

```python
import tradeflags

client = tradeflags.Client(api_key="tf_live_YOUR_KEY")
cov = client.coverage()
print(len(cov["rows"]), "names covered")
print(cov["rows"][0])   # {'hk_ticker': '0001', 'hk_name_en': 'CK HUTCHISON ...', ...}
```

## 2. The two headline volatility gauges, into pandas

```python
r = client.vix_vhsi__levels()
df = client.to_frame(r)
print(df[["date", "vix", "vhsi"]].tail())
```

## 3. Price an accumulator (OTC structure)

```python
px = client.accumulator__price(hk_ticker="0700", strike_pct=0.97)
print(px["rows"], px["as_of"])
```

## 4. Read the VIX/VIX3M inverse-volatility regime

```python
ratio = client.vix_vix3m__ratio()
print(ratio["rows"][-1])   # latest ratio and its signal state
```

## 5. Loop the catalogue safely

```python
for name in client.list_tools():
    doc = client.tools[name]["description"]
    print(f"{name}: {doc[:80]}")
```

## 6. Module-level shortcuts (no client object)

```bash
export TRADEFLAGS_API_KEY="tf_live_YOUR_KEY"
```

```python
import tradeflags
r = tradeflags.universe__list()
```

## 7. Staging / custom endpoint

```python
client = tradeflags.Client(api_key="...", base_url="https://staging.tradeflags.com")
```
