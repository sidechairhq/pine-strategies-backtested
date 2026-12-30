# Supertrend flip on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTdXBlcnRyZW5kIGZsaXAiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCi8vIExvbmcgb25seS4gQnV5IHdoZW4gdGhlIFN1cGVydHJlbmQgKDEwLCAzKSB0dXJucyB1cCwgc2VsbCB3aGVuIGl0IHR1cm5zIGRvd24uCltzdCwgZGlyXSA9IHRhLnN1cGVydHJlbmQoMywgMTApCnBsb3Qoc3QsIGNvbG9yID0gZGlyIDwgMCA_IGNvbG9yLmdyZWVuIDogY29sb3IucmVkKQppZiB0YS5jaGFuZ2UoZGlyKSA8IDAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY2hhbmdlKGRpcikgPiAwCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-supertrend)**: no account needed.

## Rules

Long only. Buy when the Supertrend (10, 3) turns up, sell when it turns down.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +76.7% |
| Buy and hold | +227.2% |
| Trades | 44 |
| Win rate | 47.73% |
| Profit factor | 1.929 |
| Max drawdown | 16.45% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [supertrend.pine](supertrend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
