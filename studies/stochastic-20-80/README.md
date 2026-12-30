# Stochastic 20/80 cross on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTdG9jaGFzdGljIDIwLzgwIGNyb3NzIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQovLyBMb25nIG9ubHkuIEJ1eSB3aGVuICVLIGNyb3NzZXMgdXAgdGhyb3VnaCAlRCB3aGlsZSBib3RoIGFyZSB1bmRlciAyMC4gU2VsbCB3aGVuICVLIGNyb3NzZXMgZG93biB0aHJvdWdoICVEIGFib3ZlIDgwLgprID0gdGEuc21hKHRhLnN0b2NoKGNsb3NlLCBoaWdoLCBsb3csIDE0KSwgMykKZCA9IHRhLnNtYShrLCAzKQppZiB0YS5jcm9zc292ZXIoaywgZCkgYW5kIGsgPCAyMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKGssIGQpIGFuZCBrID4gODAKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-stochastic-20-80)**: no account needed.

## Rules

Long only. Buy when %K crosses up through %D while both are under 20. Sell when %K crosses down through %D above 80.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +48.9% |
| Buy and hold | +227.2% |
| Trades | 23* |
| Win rate | 78.26% |
| Profit factor | 2.585 |
| Max drawdown | 28.74% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.
The tester flags this result: only 25 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [stochastic-20-80.pine](stochastic-20-80.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
