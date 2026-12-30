# Turtle 20/10 breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgYWJvdmUgdGhlIDIwLWRheSBoaWdoLgovLyBTZWxsIGEgY2xvc2UgYmVsb3cgdGhlIDEwLWRheSBsb3cgb3IgMiBBVFIgdW5kZXIgdGhlIHNpZ25hbCBjbG9zZS4Kc3RyYXRlZ3koIlR1cnRsZSAyMC8xMCBicmVha291dCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCmhpID0gdGEuaGlnaGVzdChoaWdoLCAyMClbMV0KbG8gPSB0YS5sb3dlc3QobG93LCAxMClbMV0KbiA9IHRhLmF0cigyMCkKdmFyIGZsb2F0IHN0b3BQeCA9IG5hCnBsb3QoaGksIGNvbG9yID0gY29sb3IuZ3JlZW4pCnBsb3QobG8sIGNvbG9yID0gY29sb3IucmVkKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGNsb3NlID4gaGkKICAgIHN0b3BQeCA6PSBjbG9zZSAtIDIgKiBuCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCAoY2xvc2UgPCBsbyBvciBjbG9zZSA8IHN0b3BQeCkKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-turtle)**: no account needed.

## Rules (our version)

- Buy when the close beats the highest high of 20 days.
- Sell when the close drops under the 10-day low.
- Sell too if it closes 2 ATR under the signal.
- Long only.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +99.1% |
| Buy and hold | +227.2% |
| Closed trades | 47 |
| Win rate | 53.19% |
| Profit factor | 3.028 |
| Max drawdown | 9.68% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [turtle.pine](turtle.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
