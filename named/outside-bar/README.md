# Outside bar continuation

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZvbGxvdyBhbiBvdXRzaWRlIGJhciB0aGF0IGNsb3NlcyBiZXlvbmQgdGhlIHByaW9yIHJhbmdlLiBTdG9wIGF0IGl0cyBvdGhlciBlbmQsIDJSIHRhcmdldC4Kc3RyYXRlZ3koIk91dHNpZGUgYmFyIGNvbnRpbnVhdGlvbiIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gaGlnaCA-IGhpZ2hbMV0gYW5kIGxvdyA8IGxvd1sxXSBhbmQgY2xvc2UgPiBoaWdoWzFdCmRuID0gaGlnaCA-IGhpZ2hbMV0gYW5kIGxvdyA8IGxvd1sxXSBhbmQgY2xvc2UgPCBsb3dbMV0KaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCB1cAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQogICAgc3RyYXRlZ3kuZXhpdCgiWEwiLCAiTG9uZyIsIHN0b3AgPSBsb3csIGxpbWl0ID0gY2xvc2UgKyAyICogKGNsb3NlIC0gbG93KSkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBkbgogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQpCiAgICBzdHJhdGVneS5leGl0KCJYUyIsICJTaG9ydCIsIHN0b3AgPSBoaWdoLCBsaW1pdCA9IGNsb3NlIC0gMiAqIChoaWdoIC0gY2xvc2UpKQo&symbol=SPY&tf=1D&ref=gh-strat-outside-bar)**: no account needed.

## Rules (our version)

- Find a candle that engulfs the one before.
- Follow it if it closes beyond that range.
- Stop at its other end, target 2 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −16.9% |
| Buy and hold | +227.2% |
| Closed trades | 107 |
| Win rate | 28.04% |
| Profit factor | 0.849 |
| Max drawdown | 38.05% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [outside-bar.pine](outside-bar.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
