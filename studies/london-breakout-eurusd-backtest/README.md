# London Breakout Backtest on EURUSD

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJMb25kb24gYnJlYWtvdXQsIEVVUlVTRCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LmZpeGVkLCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMDAwLCBtYXJnaW5fbG9uZyA9IDUsIG1hcmdpbl9zaG9ydCA9IDUsIHNsaXBwYWdlID0gMTApCgp0YXJnZXRSID0gaW5wdXQuZmxvYXQoMS4wLCAiVGFyZ2V0LCBpbiBBc2lhbiByYW5nZXMiLCBtaW52YWwgPSAwLjUsIHN0ZXAgPSAwLjUpCmVuZEhvdXIgPSBpbnB1dC5pbnQoMTYsICJDbG9zZSBvcGVuIHRyYWRlcyBhdCAoTG9uZG9uIGhvdXIpIiwgbWludmFsID0gOSwgbWF4dmFsID0gMjApCgpuZXdEYXkgPSBkYXlvZm1vbnRoICE9IGRheW9mbW9udGhbMV0KdmFyIGZsb2F0IGFzSGkgPSBuYQp2YXIgZmxvYXQgYXNMbyA9IG5hCnZhciBib29sIGRvbmUgPSBmYWxzZQppZiBuZXdEYXkKICAgIGFzSGkgOj0gbmEKICAgIGFzTG8gOj0gbmEKICAgIGRvbmUgOj0gZmFsc2UKCi8vIEFzaWFuIHJhbmdlOiB0aGUgTG9uZG9uLXRpbWUgaG91cnMgMCB0byA3LiBPcmRlcnMgcmVzdCBmcm9tIHRoZSAwNzowMCBiYXIncyBjbG9zZSB1bnRpbCAxMTowMC4KaWYgaG91ciA8IDcKICAgIGFzSGkgOj0gbmEoYXNIaSkgPyBoaWdoIDogbWF0aC5tYXgoYXNIaSwgaGlnaCkKICAgIGFzTG8gOj0gbmEoYXNMbykgPyBsb3cgOiBtYXRoLm1pbihhc0xvLCBsb3cpCmlmIGhvdXIgPT0gNwogICAgYXNIaSA6PSBtYXRoLm1heChhc0hpLCBoaWdoKQogICAgYXNMbyA6PSBtYXRoLm1pbihhc0xvLCBsb3cpCgpybmcgICAgICA9IGFzSGkgLSBhc0xvCmNhblRyYWRlID0gaG91ciA-PSA3IGFuZCBob3VyIDwgMTAgYW5kIGRheW9md2VlayA-PSBkYXlvZndlZWsubW9uZGF5IGFuZCBkYXlvZndlZWsgPD0gZGF5b2Z3ZWVrLmZyaWRheSBhbmQgbm90IG5hKHJuZykgYW5kIHJuZyA-IDAKCmNsb3NlZCAgID0gc3RyYXRlZ3kuY2xvc2VkdHJhZGVzCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgIT0gMCBvciBjbG9zZWQgPiBueihjbG9zZWRbMV0pCiAgICBkb25lIDo9IHRydWUKCi8vIEJvdGggc3RvcHMgc2hhcmUgb25lIGdyb3VwLCBzbyBhIGZpbGwgY2FuY2VscyB0aGUgb3RoZXIuIEVhY2ggZXhpdCBpcyBwbGFjZWQgd2l0aCBpdHMgZW50cnkgYW5kIHdvcmtzIGZyb20gdGhlIGZpbGwuCmlmIGNhblRyYWRlIGFuZCBub3QgZG9uZQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gYXNIaSwgb2NhX25hbWUgPSAicmFuZ2UiLCBvY2FfdHlwZSA9IHN0cmF0ZWd5Lm9jYS5jYW5jZWwpCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCwgc3RvcCA9IGFzTG8sIG9jYV9uYW1lID0gInJhbmdlIiwgb2NhX3R5cGUgPSBzdHJhdGVneS5vY2EuY2FuY2VsKQogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBsb25nIiwgIkxvbmciLCBzdG9wID0gYXNMbywgbGltaXQgPSBhc0hpICsgdGFyZ2V0UiAqIHJuZykKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgc2hvcnQiLCAiU2hvcnQiLCBzdG9wID0gYXNIaSwgbGltaXQgPSBhc0xvIC0gdGFyZ2V0UiAqIHJuZykKaWYgaG91ciA-PSAxMAogICAgc3RyYXRlZ3kuY2FuY2VsKCJMb25nIikKICAgIHN0cmF0ZWd5LmNhbmNlbCgiU2hvcnQiKQppZiBob3VyID49IGVuZEhvdXIgLSAxCiAgICBzdHJhdGVneS5jYW5jZWxfYWxsKCkKICAgIHN0cmF0ZWd5LmNsb3NlX2FsbCgpCgpwbG90KGhvdXIgPj0gOCBhbmQgaG91ciA8IGVuZEhvdXIgPyBhc0hpIDogbmEsICJBc2lhbiBoaWdoIiwgY29sb3IgPSBjb2xvci5ncmVlbiwgc3R5bGUgPSBwbG90LnN0eWxlX2xpbmVicikKcGxvdChob3VyID49IDggYW5kIGhvdXIgPCBlbmRIb3VyID8gYXNMbyA6IG5hLCAiQXNpYW4gbG93IiwgY29sb3IgPSBjb2xvci5yZWQsIHN0eWxlID0gcGxvdC5zdHlsZV9saW5lYnIpCg&symbol=EURUSD&tf=1h&ref=gh-study-london-breakout-eurusd-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/london-breakout-eurusd-backtest?ref=gh-study-london-breakout-eurusd-backtest)**: trades, years and limits.

The London breakout on EURUSD hourly bars, Dec 2025 to Dec 2026: 211 trades, 56% winners, +0.02 average R, 1.9% max drawdown after costs. Average R stayed small after costs. Buy and hold returned -9.1% over the window. Hypothetical results.

## Rules

- The Asian range is the high and low from midnight to 08:00 London time.
- From 08:00 to 11:00, a buy stop rests at the range high and a sell stop at the range low. The first one hit opens the trade.
- The stop is the other side of the range. The target is one range from the break.
- One trade a day, weekdays only. Anything open is closed at 16:00 London time.

## Results: EURUSD, 1h bars

| Measure | Result |
|---|---|
| Trades | 211 |
| Win rate | 56% |
| Avg R | +0.017 |
| Profit factor | 1.14 |
| Net | +2.7% |
| Max drawdown | 1.9% |
| Buy and hold | -9.1% |

Figures from the study page, updated December 30, 2026. Net counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- 1 pip (10 ticks) of slippage on each fill as the spread and slippage allowance, no commission, 10,000 units (0.1 lot).

Source: [london-breakout-eurusd-backtest.pine](london-breakout-eurusd-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
