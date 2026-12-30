# CCI 100 trend on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJDQ0kgMTAwIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQovLyBMb25nIG9ubHkuIEJ1eSB3aGVuIHRoZSAyMC1wZXJpb2QgQ0NJIGNyb3NzZXMgdXAgdGhyb3VnaCArMTAwLiBTZWxsIHdoZW4gaXQgZmFsbHMgYmFjayB1bmRlciAwLgpjY2kgPSB0YS5jY2koY2xvc2UsIDIwKQppZiB0YS5jcm9zc292ZXIoY2NpLCAxMDApCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoY2NpLCAwKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-study-cci-100)**: no account needed.

## Rules

Long only. Buy when the 20-period CCI crosses up through +100. Sell when it falls back under 0.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +135.6% |
| Buy and hold | +465.5% |
| Trades | 71 |
| Win rate | 46.48% |
| Profit factor | 2.076 |
| Max drawdown | 15.66% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [cci-100.pine](cci-100.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
