# RSI(2) mean reversion on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJSU0koMikgbWVhbiByZXZlcnNpb24sIFNQWSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKcnNpMiA9IHRhLnJzaShjbG9zZSwgMikKdHJlbmQgPSB0YS5zbWEoY2xvc2UsIDIwMCkKZXhpdE1hID0gdGEuc21hKGNsb3NlLCA1KQppZiBjbG9zZSA-IHRyZW5kIGFuZCByc2kyIDwgMTAgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgY2xvc2UgPiBleGl0TWEKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-rsi-2-mean-reversion-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/rsi-2-mean-reversion-spy?ref=gh-study-rsi-2-mean-reversion-spy)**: trades, years and limits.

RSI(2) mean reversion on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 153 trades, 73% won, profit factor 1.89, net +69% against +389% for buy and hold.

## Rules

- Trend filter: the daily close is above its 200-day simple moving average.
- Entry: the 2-period RSI of the close is below 10. Buy at the next day's open.
- Exit: the close is above its 5-day simple moving average. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $69,460 (+69.5%) |
| Final equity | $169,460 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +2.7% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 153 |
| Win rate | 72.5% (111 of 153) |
| Profit factor | 1.89 |
| Max drawdown, strategy | $16,275 (14.2%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $454 (+0.38%) |
| Average win | $1,325 |
| Average loss | $1,849 |
| Largest win | $5,105 |
| Largest loss | $10,135 |
| Time in the market | 10% |
| Commission paid | $7,730 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [rsi-2-mean-reversion-spy.pine](rsi-2-mean-reversion-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
