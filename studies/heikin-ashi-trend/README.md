# Heikin Ashi color change on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJIZWlraW4gQXNoaSBjb2xvciBjaGFuZ2UiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCi8vIExvbmcgb25seS4gQnV5IHdoZW4gdGhlIEhlaWtpbiBBc2hpIGNhbmRsZSB0dXJucyBncmVlbiBhZnRlciBhIHJlZCBvbmUsIHNlbGwgd2hlbiBpdCB0dXJucyByZWQuCmhhQ2xvc2UgPSAob3BlbiArIGhpZ2ggKyBsb3cgKyBjbG9zZSkgLyA0CnZhciBmbG9hdCBoYU9wZW4gPSBuYQpoYU9wZW4gOj0gbmEoaGFPcGVuWzFdKSA_IChvcGVuICsgY2xvc2UpIC8gMiA6IChoYU9wZW5bMV0gKyBoYUNsb3NlWzFdKSAvIDIKZ3JlZW4gPSBoYUNsb3NlID4gaGFPcGVuCmlmIGdyZWVuIGFuZCBub3QgZ3JlZW5bMV0KICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbm90IGdyZWVuIGFuZCBncmVlblsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-heikin-ashi-trend)**: no account needed.

## Rules

Long only. Buy when the Heikin Ashi candle turns green after a red one, sell when it turns red.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +13.5% |
| Buy and hold | +227.2% |
| Trades | 330 |
| Win rate | 43.33% |
| Profit factor | 1.044 |
| Max drawdown | 30.22% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [heikin-ashi-trend.pine](heikin-ashi-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
