# Donchian 20/10 breakout on five markets

Long only, daily bars, stop orders at the 20-day high and 10-day low.  
It made money on all five markets. None lost.  
It lost to buy and hold on four: SPY, QQQ, ES and gold.  
BTC was the one win: +225.4% against +38.7% for holding.

Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbm90IG5hKHVwcGVyKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=SPY&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets)**: no account needed.  
**[See all the backtests](https://sidechair.trading/backtests/matrix?ref=gh-study-donchian-20-10-breakout-five-markets)**

## Rules

- Buy when price trades above the highest high of the previous 20 days.
- Sell when price trades below the lowest low of the previous 10 days.
- Both are stop orders. Long only, one position.

## Results: five markets, daily bars

| Market | Window | Bars | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it | Full report |
|---|---|---|---|---|---|---|---|---|---|---|
| SPY | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +84.1% | +207.8% | 62 | 54.8% | 2.48 | 10.5% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbm90IG5hKHVwcGVyKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=SPY&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-spy?ref=gh-study-donchian-20-10-breakout-five-markets) |
| QQQ | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +123.1% | +430.5% | 66 | 54.5% | 2.09 | 22.9% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgUVFRIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbm90IG5hKHVwcGVyKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=QQQ&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-qqq?ref=gh-study-donchian-20-10-breakout-five-markets) |
| ES | Dec 20, 2016 to Dec 16, 2026 | 2,514 | +80.3% | +211.5% | 64 | 54.7% | 2.35 | 10.8% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgRVMiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCnVwcGVyID0gdGEuaGlnaGVzdChoaWdoLCAyMCkKbG93ZXIgPSB0YS5sb3dlc3QobG93LCAxMCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBub3QgbmEodXBwZXIpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSB1cHBlcikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGxvd2VyKQo&symbol=ES&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-es?ref=gh-study-donchian-20-10-breakout-five-markets) |
| GC | Dec 20, 2016 to Dec 16, 2026 | 2,512 | +31.1% | +222.6% | 58 | 39.7% | 1.37 | 19.4% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgR0MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCnVwcGVyID0gdGEuaGlnaGVzdChoaWdoLCAyMCkKbG93ZXIgPSB0YS5sb3dlc3QobG93LCAxMCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBub3QgbmEodXBwZXIpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSB1cHBlcikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGxvd2VyKQo&symbol=GC&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-gc?ref=gh-study-donchian-20-10-breakout-five-markets) |
| BTC | Jun 27, 2021 to Dec 17, 2026 | 2,000 | +225.4% | +38.7% | 40 | 42.5% | 2.00 | 44.8% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgQlRDIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbm90IG5hKHVwcGVyKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=BTC&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-btc?ref=gh-study-donchian-20-10-breakout-five-markets) |

ES is E-mini S&P 500 futures. GC is COMEX gold futures.

## Same family in this repo

- [Turtle 20/10 on USO](../turtle-20-10-breakout-uso) uses the same channel, but trades short too.
- [Turtle 20/10 on SPY](../../strategies/09-turtle-20-10.pine) buys a daily close and adds a 2 ATR stop.

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick against you on every fill.
- ES and GC use continuous prices, with no contract multiplier, margin or roll cost.
- Max drawdown is the worst fall from a closing high to a later close, open trades included.
- Taxes are left out.

Source: [donchian-20-10-breakout-five-markets.pine](donchian-20-10-breakout-five-markets.pine) is the SPY script. QQQ, ES, GC and BTC run it under their own title.
[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
