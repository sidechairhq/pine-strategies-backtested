# 50/200 moving average cross on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCI1MC8yMDAgY3Jvc3MsIFFRUSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKZmFzdCA9IHRhLnNtYShjbG9zZSwgNTApCnNsb3cgPSB0YS5zbWEoY2xvc2UsIDIwMCkKY3Jvc3NVcCA9IHRhLmNyb3Nzb3ZlcihmYXN0LCBzbG93KQpjcm9zc0Rvd24gPSB0YS5jcm9zc3VuZGVyKGZhc3QsIHNsb3cpCmlmIGNyb3NzVXAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNyb3NzRG93bgogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-study-golden-cross-50-200-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/golden-cross-50-200-qqq?ref=gh-study-golden-cross-50-200-qqq)**: trades, years and limits.

50/200 moving average cross on QQQ, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 12 trades, 75% won, profit factor 33.04, net +808% against +1,370% for buy and hold.

## Rules

- Entry: the 50-day simple moving average of the close crosses above the 200-day. Buy at the next day's open.
- Exit: the 50-day crosses back below the 200-day. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | $807,815 (+807.8%) |
| Final equity | $907,815 |
| Buy and hold return | +1,370.2% |
| Yearly growth, strategy | +11.7% |
| Yearly growth, buy and hold | +14.4% |
| Trades | 12 |
| Win rate | 75.0% (9 of 12) |
| Profit factor | 33.04 |
| Max drawdown, strategy | $207,460 (27.5%) |
| Max drawdown, buy and hold | 53.6% |
| Average trade | $67,318 (+23.24%) |
| Average win | $92,558 |
| Average loss | $8,404 |
| Largest win | $272,175 |
| Largest loss | $19,529 |
| Time in the market | 75% |
| Commission paid | $1,346 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [golden-cross-50-200-qqq.pine](golden-cross-50-200-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
