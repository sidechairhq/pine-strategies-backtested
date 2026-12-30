# Keltner channel breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJLZWx0bmVyIGNoYW5uZWwgYnJlYWtvdXQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCi8vIExvbmcgb25seS4gQnV5IG9uIGEgY2xvc2UgYWJvdmUgdGhlIHVwcGVyIEtlbHRuZXIgYmFuZCAoMjAgRU1BLCAyIHggQVRSIDEwKS4gU2VsbCBvbiBhIGNsb3NlIGJlbG93IHRoZSBtaWRkbGUgbGluZS4KW21pZCwgdXBwZXIsIGxvd2VyXSA9IHRhLmtjKGNsb3NlLCAyMCwgMikKcGxvdChtaWQsIGNvbG9yID0gY29sb3IuZ3JheSkKcGxvdCh1cHBlciwgY29sb3IgPSBjb2xvci5ncmVlbikKaWYgY2xvc2UgPiB1cHBlcgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjbG9zZSA8IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-study-keltner-breakout)**: no account needed.

## Rules

Long only. Buy on a close above the upper Keltner band (20 EMA, 2 x ATR 10). Sell on a close below the middle line.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +67.2% |
| Buy and hold | +465.5% |
| Trades | 46 |
| Win rate | 54.35% |
| Profit factor | 2.061 |
| Max drawdown | 18.06% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [keltner-breakout.pine](keltner-breakout.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
