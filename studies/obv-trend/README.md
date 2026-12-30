# On-balance volume trend: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-obv-trend)**

## Rules

- OBV adds volume on up days, subtracts it on down days.
- Buy when it crosses above its 20-bar EMA.
- Sell when it crosses below.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Jan 3, 2017 to Dec 29, 2026.
BTC: Jul 9, 2021 to Dec 29, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|
| SPY | +51.3% | +227.2% | 193 | 40.93% | 1.329 | 27.52% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-obv-trend) |
| QQQ | +172.3% | +465.5% | 186 | 42.47% | 1.586 | 20.71% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-strat-obv-trend) |
| IWM | −3.5% | +95.3% | 218 | 36.70% | 0.987 | 47.95% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=IWM&tf=1D&ref=gh-strat-obv-trend) |
| GLD | +30.1% | +195.8% | 202 | 34.16% | 1.198 | 36.77% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=GLD&tf=1D&ref=gh-strat-obv-trend) |
| BTC | +54.6% | +46.1% | 151 | 21.85% | 1.170 | 50.57% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCgpvYnYgPSB0YS5jdW0obWF0aC5zaWduKG56KHRhLmNoYW5nZShjbG9zZSkpKSAqIHZvbHVtZSkKc2lnID0gdGEuZW1hKG9idiwgMjApCmlmIHRhLmNyb3Nzb3ZlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihvYnYsIHNpZykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-strat-obv-trend) |

Read December 30, 2026, on finished daily bars.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.

Hypothetical results.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily, from Sidechair's own market data.
- Taxes are left out.

Source: [obv-trend.pine](obv-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
