# 25-day average stretch

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IDIwJSB1bmRlciB0aGUgMjUtZGF5IGF2ZXJhZ2UsIHNlbGwgYmFjayBhdCB0aGUgYXZlcmFnZS4Kc3RyYXRlZ3koIjI1LWRheSBhdmVyYWdlIHN0cmV0Y2giLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgptID0gdGEuc21hKGNsb3NlLCAyNSkKZGV2ID0gKGNsb3NlIC0gbSkgLyBtICogMTAwCnBsb3QobSkKaWYgZGV2IDw9IC0yMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjbG9zZSA-PSBtCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=TQQQ&tf=1D&ref=gh-strat-ma25-stretch)**: no account needed.

## Rules (our version)

- Buy 20% or more under the 25-day average.
- Sell back at the average.
- Long only.
- Orders fill at the next bar.

## Tested on TQQQ, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +46.0% |
| Buy and hold | +1,863.2% |
| Closed trades | 14 |
| Win rate | 50.00% |
| Profit factor | 1.375 |
| Max drawdown | 61.16% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.
Only 22 trades: too few to judge.

Source: [ma25-stretch.pine](ma25-stretch.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
