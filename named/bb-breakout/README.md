# Bollinger Band breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYW5kIHNob3J0LiBBIGNsb3NlIHRocm91Z2ggZWl0aGVyIDIwLCAyIEJvbGxpbmdlciBCYW5kIHNldHMgdGhlIHBvc2l0aW9uLgpzdHJhdGVneSgiQm9sbGluZ2VyIEJhbmQgYnJlYWtvdXQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpbbSwgdSwgbF0gPSB0YS5iYihjbG9zZSwgMjAsIDIpCnBsb3QodSkKcGxvdChsKQppZiB0YS5jcm9zc292ZXIoY2xvc2UsIHUpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoY2xvc2UsIGwpCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkK&symbol=SPY&tf=1D&ref=gh-strat-bb-breakout)**: no account needed.

## Rules (our version)

- Go long on a close above the upper band.
- Go short on a close below the lower band.
- Bands are 20 bars, 2 deviations.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | −50.1% |
| Buy and hold | +227.2% |
| Closed trades | 57 |
| Win rate | 31.58% |
| Profit factor | 0.486 |
| Max drawdown | 56.48% |

Read December 30, 2026, on finished daily bars.
Return counts any open trade.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [bb-breakout.pine](bb-breakout.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
