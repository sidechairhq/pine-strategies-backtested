# 20/50 EMA cross on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIyMC81MCBFTUEgY3Jvc3MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCi8vIExvbmcgb25seS4gQnV5IHdoZW4gdGhlIDIwIEVNQSBjcm9zc2VzIGFib3ZlIHRoZSA1MCBFTUEsIHNlbGwgd2hlbiBpdCBjcm9zc2VzIGJhY2sgYmVsb3cuCmZhc3QgPSB0YS5lbWEoY2xvc2UsIDIwKQpzbG93ID0gdGEuZW1hKGNsb3NlLCA1MCkKcGxvdChmYXN0LCBjb2xvciA9IGNvbG9yLmdyZWVuKQpwbG90KHNsb3csIGNvbG9yID0gY29sb3IucmVkKQppZiB0YS5jcm9zc292ZXIoZmFzdCwgc2xvdykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihmYXN0LCBzbG93KQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-ema-20-50)**: no account needed.

## Rules

Long only. Buy when the 20 EMA crosses above the 50 EMA, sell when it crosses back below.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +78.8% |
| Buy and hold | +227.2% |
| Trades | 17* |
| Win rate | 52.94% |
| Profit factor | 3.609 |
| Max drawdown | 23.50% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.
The tester flags this result: only 17 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ema-20-50.pine](ema-20-50.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
