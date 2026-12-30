# Connors RSI pullback on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJDb25ub3JzIFJTSSBwdWxsYmFjayIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKLy8gTG9uZyBvbmx5LiBJbiBhbiB1cHRyZW5kIChjbG9zZSBvdmVyIHRoZSAyMDAtZGF5IGF2ZXJhZ2UpLCBidXkgd2hlbiBDb25ub3JzIFJTSSBkcm9wcyBiZWxvdyAxMC4KLy8gU2VsbCB3aGVuIHRoZSBjbG9zZSBpcyBiYWNrIGFib3ZlIGl0cyA1LWRheSBhdmVyYWdlLgpzdHJlYWsgPSAwLjAKc3RyZWFrIDo9IGNsb3NlID4gY2xvc2VbMV0gPyAoc3RyZWFrWzFdID4gMCA_IHN0cmVha1sxXSArIDEgOiAxKSA6IGNsb3NlIDwgY2xvc2VbMV0gPyAoc3RyZWFrWzFdIDwgMCA_IHN0cmVha1sxXSAtIDEgOiAtMSkgOiAwCmNyc2kgPSAodGEucnNpKGNsb3NlLCAzKSArIHRhLnJzaShzdHJlYWssIDIpICsgdGEucGVyY2VudHJhbmsodGEucm9jKGNsb3NlLCAxKSwgMTAwKSkgLyAzCnRyZW5kID0gdGEuc21hKGNsb3NlLCAyMDApCmV4aXRNYSA9IHRhLnNtYShjbG9zZSwgNSkKaWYgY2xvc2UgPiB0cmVuZCBhbmQgY3JzaSA8IDEwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlID4gZXhpdE1hCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-connors-rsi)**: no account needed.

## Rules

Long only. In an uptrend (close over the 200-day average), buy when Connors RSI drops below 10. Sell when the close is back above its 5-day average.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +14.0% |
| Buy and hold | +227.2% |
| Trades | 26* |
| Win rate | 73.08% |
| Profit factor | 2.276 |
| Max drawdown | 10.58% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.
The tester flags this result: only 27 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [connors-rsi.pine](connors-rsi.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
