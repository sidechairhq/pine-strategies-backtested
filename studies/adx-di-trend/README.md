# ADX and DI trend on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJBRFggYW5kIERJIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQovLyBMb25nIG9ubHkuIEJ1eSB3aGVuICtESSBjcm9zc2VzIG92ZXIgLURJIHdoaWxlIEFEWCAoMTQpIGlzIG92ZXIgMjAuIFNlbGwgd2hlbiArREkgY3Jvc3NlcyBiYWNrIHVuZGVyIC1ESS4KW2RpUGx1cywgZGlNaW51cywgYWR4XSA9IHRhLmRtaSgxNCwgMTQpCmlmIHRhLmNyb3Nzb3ZlcihkaVBsdXMsIGRpTWludXMpIGFuZCBhZHggPiAyMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKGRpUGx1cywgZGlNaW51cykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-adx-di-trend)**: no account needed.

## Rules

Long only. Buy when +DI crosses over -DI while ADX (14) is over 20. Sell when +DI crosses back under -DI.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +37.2% |
| Buy and hold | +227.2% |
| Trades | 41 |
| Win rate | 46.34% |
| Profit factor | 2.336 |
| Max drawdown | 10.35% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [adx-di-trend.pine](adx-di-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
