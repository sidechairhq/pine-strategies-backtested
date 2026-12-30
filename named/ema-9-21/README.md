# 9/21 EMA cross

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IHRoZSA5LzIxIEVNQSBjcm9zcyB1cCwgc2VsbCB0aGUgY3Jvc3MgZG93bi4Kc3RyYXRlZ3koIjkvMjEgRU1BIGNyb3NzIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKZmFzdCA9IHRhLmVtYShjbG9zZSwgOSkKc2xvdyA9IHRhLmVtYShjbG9zZSwgMjEpCnBsb3QoZmFzdCwgY29sb3IgPSBjb2xvci5ncmVlbikKcGxvdChzbG93LCBjb2xvciA9IGNvbG9yLnJlZCkKaWYgdGEuY3Jvc3NvdmVyKGZhc3QsIHNsb3cpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoZmFzdCwgc2xvdykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-ema-9-21)**: no account needed.

## Rules (our version)

- Buy when the 9 EMA crosses above the 21.
- Sell when it crosses back below.
- Long only.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +106.9% |
| Buy and hold | +227.2% |
| Closed trades | 42 |
| Win rate | 47.62% |
| Profit factor | 2.542 |
| Max drawdown | 18.52% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-9-21.pine](ema-9-21.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
