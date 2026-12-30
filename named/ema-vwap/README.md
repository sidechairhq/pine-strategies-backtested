# 9 EMA / 20-day VWAP cross

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYW5kIHNob3J0LiBUaGUgOSBFTUEgY3Jvc3NpbmcgYSAyMC1kYXkgcm9sbGluZyBWV0FQIGZsaXBzIHRoZSBwb3NpdGlvbi4Kc3RyYXRlZ3koIjkgRU1BIC8gMjAtZGF5IFZXQVAgY3Jvc3MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgplID0gdGEuZW1hKGNsb3NlLCA5KQp2ID0gdGEuc21hKGhsYzMgKiB2b2x1bWUsIDIwKSAvIHRhLnNtYSh2b2x1bWUsIDIwKQpwbG90KGUpCnBsb3QodiwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIHRhLmNyb3Nzb3ZlcihlLCB2KQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKGUsIHYpCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkK&symbol=SPY&tf=1D&ref=gh-strat-ema-vwap)**: no account needed.

## Rules (our version)

- Go long when the 9 EMA crosses above VWAP.
- Go short when it crosses below.
- VWAP here is a rolling 20-day one.
- Orders fill at the next bar.

The intraday idea resets VWAP each session. Daily bars need a rolling one, so this uses 20 days.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −1.8% |
| Buy and hold | +227.2% |
| Closed trades | 105 |
| Win rate | 33.33% |
| Profit factor | 0.984 |
| Max drawdown | 31.47% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-vwap.pine](ema-vwap.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
