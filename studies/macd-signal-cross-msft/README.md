# MACD signal-line cross on MSFT: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJNQUNEIGNyb3NzLCBNU0ZUIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQpbbWFjZExpbmUsIHNpZ25hbCwgaGlzdF0gPSB0YS5tYWNkKGNsb3NlLCAxMiwgMjYsIDkpCmNyb3NzVXAgPSB0YS5jcm9zc292ZXIobWFjZExpbmUsIHNpZ25hbCkKY3Jvc3NEb3duID0gdGEuY3Jvc3N1bmRlcihtYWNkTGluZSwgc2lnbmFsKQppZiBjcm9zc1VwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjcm9zc0Rvd24KICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=MSFT&tf=1D&ref=gh-study-macd-signal-cross-msft)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/macd-signal-cross-msft?ref=gh-study-macd-signal-cross-msft)**: trades, years and limits.

MACD signal-line cross on MSFT, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 199 trades, 40% won, profit factor 1.05, net +23% against +1,312% for buy and hold.

## Rules

- MACD: 12-day EMA minus 26-day EMA of the close, with a 9-day EMA signal line.
- Entry: the MACD line crosses above the signal line. Buy at the next day's open.
- Exit: the MACD line crosses below the signal line. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: MSFT, 1D bars

| Measure | Result |
|---|---|
| Net profit | $22,617 (+22.6%) |
| Final equity | $122,617 |
| Buy and hold return | +1,311.9% |
| Yearly growth, strategy | +1.0% |
| Yearly growth, buy and hold | +14.2% |
| Trades | 199 |
| Win rate | 39.7% (79 of 199) |
| Profit factor | 1.05 |
| Max drawdown, strategy | $74,005 (43.3%) |
| Max drawdown, buy and hold | 59.1% |
| Average trade | $114 (+0.28%) |
| Average win | $5,853 |
| Average loss | $3,665 |
| Largest win | $24,218 |
| Largest loss | $11,956 |
| Time in the market | 50% |
| Commission paid | $9,009 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for MSFT, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [macd-signal-cross-msft.pine](macd-signal-cross-msft.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
