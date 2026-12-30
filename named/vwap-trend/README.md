# 20-day VWAP trend

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYWJvdmUgYSAyMC1kYXkgcm9sbGluZyBWV0FQLCBzaG9ydCBiZWxvdyBpdC4Kc3RyYXRlZ3koIjIwLWRheSBWV0FQIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKdiA9IHRhLnNtYShobGMzICogdm9sdW1lLCAyMCkgLyB0YS5zbWEodm9sdW1lLCAyMCkKcGxvdCh2LCBjb2xvciA9IGNvbG9yLm9yYW5nZSkKaWYgY2xvc2UgPiB2IGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDw9IDAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgY2xvc2UgPCB2IGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplID49IDAKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQo&symbol=QQQ&tf=1D&ref=gh-strat-vwap-trend)**: no account needed.

## Rules (our version)

- Long while the close is above VWAP.
- Short while it is below.
- VWAP here is a rolling 20-day one.
- Orders fill at the next bar.

The intraday idea resets VWAP each session. Daily bars need a rolling one, so this uses 20 days.

## Tested on QQQ, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −24.9% |
| Buy and hold | +465.5% |
| Closed trades | 264 |
| Win rate | 31.06% |
| Profit factor | 0.914 |
| Max drawdown | 43.78% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [vwap-trend.pine](vwap-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
