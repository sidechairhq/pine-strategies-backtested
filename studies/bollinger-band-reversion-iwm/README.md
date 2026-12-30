# Bollinger Band reversion on IWM: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgQmFuZCByZXZlcnNpb24sIElXTSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKW21pZCwgdXBwZXIsIGxvd2VyXSA9IHRhLmJiKGNsb3NlLCAyMCwgMikKaWYgY2xvc2UgPCBsb3dlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA-IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-study-bollinger-band-reversion-iwm)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/bollinger-band-reversion-iwm?ref=gh-study-bollinger-band-reversion-iwm)**: trades, years and limits.

Bollinger Band reversion on IWM, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 101 trades, 73% won, profit factor 1.46, net +84% against +228% for buy and hold.

## Rules

- Entry: the close is below the lower Bollinger Band (20 days, 2 standard deviations). Buy at the next day's open.
- Exit: the close is above the 20-day moving average (the middle band). Sell at the next day's open.
- Long only. One position, the whole account.

## Results: IWM, 1D bars

| Measure | Result |
|---|---|
| Net profit | $83,668 (+83.7%) |
| Final equity | $183,668 |
| Buy and hold return | +228.5% |
| Yearly growth, strategy | +3.1% |
| Yearly growth, buy and hold | +6.1% |
| Trades | 101 |
| Win rate | 73.3% (74 of 101) |
| Profit factor | 1.46 |
| Max drawdown, strategy | $69,264 (36.7%) |
| Max drawdown, buy and hold | 59.5% |
| Average trade | $828 (+0.76%) |
| Average win | $3,590 |
| Average loss | $6,741 |
| Largest win | $10,064 |
| Largest loss | $44,712 |
| Time in the market | 23% |
| Commission paid | $5,455 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for IWM, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [bollinger-band-reversion-iwm.pine](bollinger-band-reversion-iwm.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
