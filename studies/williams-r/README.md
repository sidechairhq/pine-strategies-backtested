# Williams %R reversal on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJXaWxsaWFtcyAlUiByZXZlcnNhbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKLy8gTG9uZyBvbmx5LiBJbiBhbiB1cHRyZW5kIChjbG9zZSBvdmVyIHRoZSAyMDAtZGF5IGF2ZXJhZ2UpLCBidXkgd2hlbiBXaWxsaWFtcyAlUiAoMTQpIGRyb3BzIGJlbG93IC05MC4KLy8gU2VsbCB3aGVuIGl0IHJpc2VzIGFib3ZlIC0zMC4Kd3IgPSB0YS53cHIoMTQpCnRyZW5kID0gdGEuc21hKGNsb3NlLCAyMDApCmlmIGNsb3NlID4gdHJlbmQgYW5kIHdyIDwgLTkwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHdyID4gLTMwCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-williams-r)**: no account needed.

## Rules

Long only. In an uptrend (close over the 200-day average), buy when Williams %R (14) drops below -90. Sell when it rises above -30.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +17.3% |
| Buy and hold | +227.2% |
| Trades | 38 |
| Win rate | 78.95% |
| Profit factor | 1.447 |
| Max drawdown | 31.07% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [williams-r.pine](williams-r.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
