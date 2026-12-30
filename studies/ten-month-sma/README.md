# 10-month moving average on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIxMC1tb250aCBtb3ZpbmcgYXZlcmFnZSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKLy8gTG9uZyBvbmx5LiBUaGUgY2xhc3NpYyBtb250aGx5IHRpbWluZyBydWxlIG9uIGRhaWx5IGJhcnM6IGhvbGQgd2hpbGUgdGhlIGNsb3NlIGlzIGFib3ZlIGl0cyAyMTAtZGF5IGF2ZXJhZ2UsIG90aGVyd2lzZSBzaXQgaW4gY2FzaC4KbWEgPSB0YS5zbWEoY2xvc2UsIDIxMCkKcGxvdChtYSwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIGNsb3NlID4gbWEKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgY2xvc2UgPCBtYQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-ten-month-sma)**: no account needed.

## Rules

Long only. The classic monthly timing rule on daily bars: hold while the close is above its 210-day average, otherwise sit in cash.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +89.1% |
| Buy and hold | +227.2% |
| Trades | 29* |
| Win rate | 31.03% |
| Profit factor | 3.298 |
| Max drawdown | 20.62% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ten-month-sma.pine](ten-month-sma.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
