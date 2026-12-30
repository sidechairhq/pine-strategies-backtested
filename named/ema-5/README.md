# 5 EMA alert candle short

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIFNob3J0IG9ubHkuIEFuIGFsZXJ0IGNhbmRsZSBzaXRzIGFib3ZlIHRoZSA1IEVNQTsgc2hvcnQgdGhlIGNsb3NlIHVuZGVyIGl0cyBsb3csIHN0b3AgYXQgaXRzIGhpZ2gsIDNSIHRhcmdldC4Kc3RyYXRlZ3koIjUgRU1BIGFsZXJ0IGNhbmRsZSBzaG9ydCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCmUgPSB0YS5lbWEoY2xvc2UsIDUpCnBsb3QoZSkKdmFyIGZsb2F0IGFMbyA9IG5hCnZhciBmbG9hdCBhSGkgPSBuYQppZiBsb3cgPiBlCiAgICBhTG8gOj0gbG93CiAgICBhSGkgOj0gaGlnaAppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIG5vdCBuYShhTG8pIGFuZCBjbG9zZSA8IGFMbyBhbmQgY2xvc2VbMV0gPj0gYUxvCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKICAgIHN0cmF0ZWd5LmV4aXQoIlhTIiwgIlNob3J0Iiwgc3RvcCA9IGFIaSwgbGltaXQgPSBjbG9zZSAtIDMgKiAoYUhpIC0gY2xvc2UpKQo&symbol=SPY&tf=1D&ref=gh-strat-ema-5)**: no account needed.

## Rules (our version)

- Wait for a candle entirely above the 5 EMA.
- Short when a close breaks under its low.
- Stop at its high.
- Target is 3 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −56.4% |
| Buy and hold | +227.2% |
| Closed trades | 184 |
| Win rate | 19.02% |
| Profit factor | 0.579 |
| Max drawdown | 58.37% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-5.pine](ema-5.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
