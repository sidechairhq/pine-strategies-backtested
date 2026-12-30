# Sell in May (Halloween) rule on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTZWxsIGluIE1heSwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQppbldpbnRlciA9IG1vbnRoID49IDExIG9yIG1vbnRoIDw9IDQKaWYgbW9udGggPT0gMTEgYW5kIG1vbnRoWzFdID09IDEwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5vdCBpbldpbnRlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-sell-in-may-halloween-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/sell-in-may-halloween-spy?ref=gh-study-sell-in-may-halloween-spy)**: trades, years and limits.

Sell in May (Halloween) rule on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 19 trades, 68% won, profit factor 3.64, net +127% against +389% for buy and hold.

## Rules

- Entry: the close of the first trading day of November triggers a buy at the next day's open.
- Exit: the close of the first trading day of May triggers a sell at the next day's open.
- Long only. Cash from May to October. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $127,117 (+127.1%) |
| Final equity | $227,117 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +4.2% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 19 |
| Win rate | 68.4% (13 of 19) |
| Profit factor | 3.64 |
| Max drawdown, strategy | $64,388 (34.5%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $7,610 (+5.49%) |
| Average win | $15,339 |
| Average loss | $9,135 |
| Largest win | $38,968 |
| Largest loss | $19,070 |
| Time in the market | 48% |
| Commission paid | $1,183 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [sell-in-may-halloween-spy.pine](sell-in-may-halloween-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
