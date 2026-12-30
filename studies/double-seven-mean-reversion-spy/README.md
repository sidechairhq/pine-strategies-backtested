# Double 7s mean reversion on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb3VibGUgN3MsIFNQWSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKdHJlbmQgPSB0YS5zbWEoY2xvc2UsIDIwMCkKbG93NyA9IHRhLmxvd2VzdChjbG9zZSwgNykKaGlnaDcgPSB0YS5oaWdoZXN0KGNsb3NlLCA3KQppZiBjbG9zZSA-IHRyZW5kIGFuZCBjbG9zZSA8PSBsb3c3IGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID49IGhpZ2g3CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-double-seven-mean-reversion-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/double-seven-mean-reversion-spy?ref=gh-study-double-seven-mean-reversion-spy)**: trades, years and limits.

Double 7s mean reversion on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 191 trades, 72% won, profit factor 1.82, net +134% against +389% for buy and hold.

## Rules

- Trend filter: the close is above its 200-day simple moving average.
- Entry: the close is the lowest close of the last 7 days. Buy at the next day's open.
- Exit: the close is the highest close of the last 7 days. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $134,157 (+134.2%) |
| Final equity | $234,157 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +4.4% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 191 |
| Win rate | 72.3% (138 of 191) |
| Profit factor | 1.82 |
| Max drawdown, strategy | $24,984 (13.5%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $702 (+0.49%) |
| Average win | $2,162 |
| Average loss | $3,098 |
| Largest win | $7,473 |
| Largest loss | $9,315 |
| Time in the market | 29% |
| Commission paid | $11,268 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [double-seven-mean-reversion-spy.pine](double-seven-mean-reversion-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
