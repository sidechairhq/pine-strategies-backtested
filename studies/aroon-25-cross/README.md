# Aroon 25 cross: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-aroon-25-cross)**

## Rules

- Aroon Up tracks how recent the 25-bar high is.
- Aroon Down does the same for the low.
- Buy when Up crosses above Down.
- Sell when Up crosses below Down.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Jan 3, 2017 to Dec 29, 2026.
BTC: Jul 9, 2021 to Dec 29, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|
| SPY | +109.3% | +227.2% | 35 | 60.00% | 3.300 | 15.90% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-aroon-25-cross) |
| QQQ | +191.5% | +465.5% | 38 | 52.63% | 2.596 | 21.75% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-strat-aroon-25-cross) |
| IWM | +86.4% | +95.3% | 46 | 47.83% | 1.772 | 23.03% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=IWM&tf=1D&ref=gh-strat-aroon-25-cross) |
| GLD | +84.0% | +195.8% | 50 | 50.00% | 2.025 | 19.32% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=GLD&tf=1D&ref=gh-strat-aroon-25-cross) |
| BTC | +94.8% | +46.1% | 38 | 36.84% | 1.412 | 45.23% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKCnVwID0gMTAwICogKHRhLmhpZ2hlc3RiYXJzKGhpZ2gsIDI2KSArIDI1KSAvIDI1CmRuID0gMTAwICogKHRhLmxvd2VzdGJhcnMobG93LCAyNikgKyAyNSkgLyAyNQppZiB0YS5jcm9zc292ZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKHVwLCBkbikKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-strat-aroon-25-cross) |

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

Source: [aroon-25-cross.pine](aroon-25-cross.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
