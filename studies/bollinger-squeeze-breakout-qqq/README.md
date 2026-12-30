# Bollinger squeeze breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgc3F1ZWV6ZSBicmVha291dCwgUVFRIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQpbbWlkLCB1cHBlciwgbG93ZXJdID0gdGEuYmIoY2xvc2UsIDIwLCAyKQp3aWR0aCA9ICh1cHBlciAtIGxvd2VyKSAvIG1pZApzcXVlZXplID0gd2lkdGggPD0gdGEubG93ZXN0KHdpZHRoLCAxMjApCnJlY2VudCA9IHRhLmJhcnNzaW5jZShzcXVlZXplKSA8PSA1CmlmIHJlY2VudCBhbmQgY2xvc2UgPiB1cHBlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA8IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-study-bollinger-squeeze-breakout-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/bollinger-squeeze-breakout-qqq?ref=gh-study-bollinger-squeeze-breakout-qqq)**: trades, years and limits.

Bollinger squeeze breakout on QQQ, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 20 trades, 40% won, profit factor 1.00, net +0% against +1,370% for buy and hold.

## Rules

- Squeeze: the 20-day Bollinger Band width (2 standard deviations) is the lowest of the last 120 days.
- Entry: within 5 days of a squeeze, the close is above the upper band. Buy at the next day's open.
- Exit: the close falls below the 20-day moving average. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | $61 (+0.1%) |
| Final equity | $100,061 |
| Buy and hold return | +1,370.2% |
| Yearly growth, strategy | +0.0% |
| Yearly growth, buy and hold | +14.4% |
| Trades | 20 |
| Win rate | 40.0% (8 of 20) |
| Profit factor | 1.00 |
| Max drawdown, strategy | $16,028 (13.8%) |
| Max drawdown, buy and hold | 53.6% |
| Average trade | $3 (+0.04%) |
| Average win | $2,672 |
| Average loss | $1,776 |
| Largest win | $5,898 |
| Largest loss | $3,562 |
| Time in the market | 6% |
| Commission paid | $773 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [bollinger-squeeze-breakout-qqq.pine](bollinger-squeeze-breakout-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
