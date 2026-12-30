# Weekly opening range breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZpcnN0IGNsb3NlIG91dHNpZGUgdGhlIHdlZWsncyBmaXJzdCBkYWlseSBiYXIuIFN0b3AgYXQgdGhlIG90aGVyIHNpZGUsIDJSIHRhcmdldCwgZmxhdCBvbiBGcmlkYXkuCnN0cmF0ZWd5KCJXZWVrbHkgb3BlbmluZyByYW5nZSBicmVha291dCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCm5ld1dlZWsgPSB0YS5jaGFuZ2UodGltZSgiVyIpKSAhPSAwCnZhciBmbG9hdCBvckggPSBuYQp2YXIgZmxvYXQgb3JMID0gbmEKdmFyIGJvb2wgZG9uZSA9IGZhbHNlCmlmIG5ld1dlZWsKICAgIG9ySCA6PSBoaWdoCiAgICBvckwgOj0gbG93CiAgICBkb25lIDo9IGZhbHNlCmxhc3QgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLmZyaWRheQppZiBub3QgbmV3V2VlayBhbmQgbm90IGRvbmUgYW5kIG5vdCBsYXN0IGFuZCBjbG9zZSA-IG9ySAogICAgZG9uZSA6PSB0cnVlCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCiAgICBzdHJhdGVneS5leGl0KCJYTCIsICJMb25nIiwgc3RvcCA9IG9yTCwgbGltaXQgPSBjbG9zZSArIDIgKiAoY2xvc2UgLSBvckwpKQppZiBub3QgbmV3V2VlayBhbmQgbm90IGRvbmUgYW5kIG5vdCBsYXN0IGFuZCBjbG9zZSA8IG9yTAogICAgZG9uZSA6PSB0cnVlCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKICAgIHN0cmF0ZWd5LmV4aXQoIlhTIiwgIlNob3J0Iiwgc3RvcCA9IG9ySCwgbGltaXQgPSBjbG9zZSAtIDIgKiAob3JIIC0gY2xvc2UpKQppZiBsYXN0CiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQo&symbol=GLD&tf=1D&ref=gh-strat-gold-orb)**: no account needed.

## Rules (our version)

- Mark the high and low of the week's first day.
- Trade the first close outside that range.
- Stop at the other side, target 2 times the risk.
- Close whatever is open on Friday.
- Orders fill at the next bar.

The original idea uses the first 15-minute bar of a day. On daily bars, the week plays the day.

## Tested on GLD, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −32.6% |
| Buy and hold | +195.8% |
| Closed trades | 481 |
| Win rate | 38.67% |
| Profit factor | 0.833 |
| Max drawdown | 48.91% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [gold-orb.pine](gold-orb.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
