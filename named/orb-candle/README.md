# First candle of the week

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIFRoZSBmaXJzdCBkYWlseSBjYW5kbGUgb2YgYSB3ZWVrIHNldHMgZGlyZWN0aW9uLiBTdG9wIGF0IGl0cyBvdGhlciBlbmQsIDEwUiB0YXJnZXQsIGZsYXQgb24gRnJpZGF5LgpzdHJhdGVneSgiRmlyc3QgY2FuZGxlIG9mIHRoZSB3ZWVrIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3V2VlayA9IHRhLmNoYW5nZSh0aW1lKCJXIikpICE9IDAKaWYgbmV3V2VlayBhbmQgY2xvc2UgPiBvcGVuCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCiAgICBzdHJhdGVneS5leGl0KCJYTCIsICJMb25nIiwgc3RvcCA9IGxvdywgbGltaXQgPSBjbG9zZSArIDEwICogKGNsb3NlIC0gbG93KSkKaWYgbmV3V2VlayBhbmQgY2xvc2UgPCBvcGVuCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKICAgIHN0cmF0ZWd5LmV4aXQoIlhTIiwgIlNob3J0Iiwgc3RvcCA9IGhpZ2gsIGxpbWl0ID0gY2xvc2UgLSAxMCAqIChoaWdoIC0gY2xvc2UpKQppZiBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLmZyaWRheQogICAgc3RyYXRlZ3kuY2xvc2VfYWxsKCkK&symbol=QQQ&tf=1D&ref=gh-strat-orb-candle)**: no account needed.

## Rules (our version)

- Take the direction of the week's first daily candle.
- Stop at the other end of that candle.
- Target is 10 times the risk.
- Close whatever is open on Friday.
- Orders fill at the next bar.

The original idea uses the first 5-minute candle of a day. On daily bars, the week plays the day.

## Tested on QQQ, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −51.9% |
| Buy and hold | +465.5% |
| Closed trades | 511 |
| Win rate | 29.75% |
| Profit factor | 0.819 |
| Max drawdown | 57.64% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [orb-candle.pine](orb-candle.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
