# 1 percent candle rule

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgMS0zJSBncmVlbiBjYW5kbGUsIHRyYWlsIHVuZGVyIHRoZSBwcmlvciBsb3cuCnN0cmF0ZWd5KCIxIHBlcmNlbnQgY2FuZGxlIHJ1bGUiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpib2R5ID0gKGNsb3NlIC0gb3BlbikgLyBvcGVuICogMTAwCnZhciBmbG9hdCB0cmFpbCA9IG5hCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgYm9keSA-PSAxIGFuZCBib2R5IDw9IDMKICAgIHRyYWlsIDo9IGxvdwogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMAogICAgdHJhaWwgOj0gbWF0aC5tYXgodHJhaWwsIGxvd1sxXSkKICAgIGlmIGNsb3NlIDwgdHJhaWwKICAgICAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=BTC&tf=1D&ref=gh-strat-one-percent)**: no account needed.

## Rules (our version)

- Buy after a green candle of 1% to 3%.
- Trail the stop under the prior bar's low.
- Sell on a close under the trail.
- Long only.
- Orders fill at the next bar.

## Tested on BTC, daily bars

Jul 9, 2021 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +64.7% |
| Buy and hold | +46.1% |
| Closed trades | 205 |
| Win rate | 33.66% |
| Profit factor | 1.098 |
| Max drawdown | 58.00% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [one-percent.pine](one-percent.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
