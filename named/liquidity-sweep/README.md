# Liquidity sweep reversal

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZhZGUgYSBzd2VlcCBvZiB0aGUgMjAtYmFyIGhpZ2ggb3IgbG93LiBTdG9wIGF0IHRoZSBzd2VlcCB0aXAsIDJSIHRhcmdldC4Kc3RyYXRlZ3koIkxpcXVpZGl0eSBzd2VlcCByZXZlcnNhbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCmxvID0gdGEubG93ZXN0KGxvdywgMjApWzFdCmhpID0gdGEuaGlnaGVzdChoaWdoLCAyMClbMV0KcGxvdChsbywgY29sb3IgPSBjb2xvci5yZWQpCnBsb3QoaGksIGNvbG9yID0gY29sb3IuZ3JlZW4pCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbG93IDwgbG8gYW5kIGNsb3NlID4gbG8KICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIHN0cmF0ZWd5LmV4aXQoIlhMIiwgIkxvbmciLCBzdG9wID0gbG93LCBsaW1pdCA9IGNsb3NlICsgMiAqIChjbG9zZSAtIGxvdykpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgaGlnaCA-IGhpIGFuZCBjbG9zZSA8IGhpCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKICAgIHN0cmF0ZWd5LmV4aXQoIlhTIiwgIlNob3J0Iiwgc3RvcCA9IGhpZ2gsIGxpbWl0ID0gY2xvc2UgLSAyICogKGhpZ2ggLSBjbG9zZSkpCg&symbol=SPY&tf=1D&ref=gh-strat-liquidity-sweep)**: no account needed.

## Rules (our version)

- Watch the 20-bar high and low.
- Price pokes past one, then closes back inside.
- Trade against the poke.
- Stop at its tip, target 2 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −43.0% |
| Buy and hold | +227.2% |
| Closed trades | 314 |
| Win rate | 24.84% |
| Profit factor | 0.679 |
| Max drawdown | 47.72% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [liquidity-sweep.pine](liquidity-sweep.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
