# Turtle 20/10 breakout on USO: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJ0bGUgMjAvMTAsIFVTTyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKaGggPSB0YS5oaWdoZXN0KGhpZ2gsIDIwKQpsbCA9IHRhLmxvd2VzdChsb3csIDIwKQpleGl0TCA9IHRhLmxvd2VzdChsb3csIDEwKQpleGl0UyA9IHRhLmhpZ2hlc3QoaGlnaCwgMTApCmlmIG5vdCBuYShoaCkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZywgc3RvcCA9IGhoKQogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBsbCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGV4aXRMKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBleGl0UykK&symbol=USO&tf=1D&ref=gh-study-turtle-20-10-breakout-uso)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/turtle-20-10-breakout-uso?ref=gh-study-turtle-20-10-breakout-uso)**: trades, years and limits.

Turtle 20/10 breakout on USO, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 303 trades, 26% won, profit factor 1.08, net +61% against -68% for buy and hold.

## Rules

- Long entry: price trades above the highest high of the previous 20 days. A stop order at that level.
- Short entry: price trades below the lowest low of the previous 20 days. A stop order at that level.
- Long exit: price trades below the lowest low of the previous 10 days. Short exit: above the highest high of the previous 10 days.
- No volatility sizing and no pyramiding: one position, the whole account.

## Results: USO, 1D bars

| Measure | Result |
|---|---|
| Net profit | $60,920 (+60.9%) |
| Final equity | $160,920 |
| Buy and hold return | -67.8% |
| Yearly growth, strategy | +2.4% |
| Yearly growth, buy and hold | -5.5% |
| Trades | 303 |
| Win rate | 26.1% (79 of 303) |
| Profit factor | 1.08 |
| Max drawdown, strategy | $236,139 (63.0%) |
| Max drawdown, buy and hold | 98.2% |
| Average trade | $213 (-0.72%) |
| Average win | $11,270 |
| Average loss | $3,687 |
| Largest win | $81,455 |
| Largest loss | $28,006 |
| Time in the market | 77% |
| Commission paid | $11,038 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included. The account has to cover each position in full, so part of one was closed 92 times; each part counts as a trade.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for USO, split-adjusted. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [turtle-20-10-breakout-uso.pine](turtle-20-10-breakout-uso.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
