# RSI(14) 30/70 reversal on JPM: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJSU0koMTQpIDMwLzcwLCBKUE0iLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCnIgPSB0YS5yc2koY2xvc2UsIDE0KQpjcm9zc1VuZGVyMzAgPSB0YS5jcm9zc3VuZGVyKHIsIDMwKQpjcm9zc092ZXI3MCA9IHRhLmNyb3Nzb3ZlcihyLCA3MCkKaWYgY3Jvc3NVbmRlcjMwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjcm9zc092ZXI3MAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=JPM&tf=1D&ref=gh-study-rsi-14-oversold-overbought-jpm)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/rsi-14-oversold-overbought-jpm?ref=gh-study-rsi-14-oversold-overbought-jpm)**: trades, years and limits.

RSI(14) 30/70 reversal on JPM, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 19 trades, 79% won, profit factor 3.30, net +191% against +508% for buy and hold.

## Rules

- Entry: the 14-period RSI of the close crosses below 30. Buy at the next day's open.
- Exit: the 14-period RSI crosses above 70. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: JPM, 1D bars

| Measure | Result |
|---|---|
| Net profit | $190,815 (+190.8%) |
| Final equity | $290,815 |
| Buy and hold return | +508.4% |
| Yearly growth, strategy | +5.5% |
| Yearly growth, buy and hold | +9.5% |
| Trades | 19 |
| Win rate | 78.9% (15 of 19) |
| Profit factor | 3.30 |
| Max drawdown, strategy | $109,476 (65.4%) |
| Max drawdown, buy and hold | 70.1% |
| Average trade | $10,019 (+6.68%) |
| Average win | $18,200 |
| Average loss | $20,663 |
| Largest win | $36,434 |
| Largest loss | $33,529 |
| Time in the market | 43% |
| Commission paid | $1,386 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for JPM, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [rsi-14-oversold-overbought-jpm.pine](rsi-14-oversold-overbought-jpm.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
