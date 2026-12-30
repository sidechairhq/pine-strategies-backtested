# Turtle 55/20 breakout on GLD: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJ0bGUgNTUvMjAsIEdMRCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKaGggPSB0YS5oaWdoZXN0KGhpZ2gsIDU1KQpsbCA9IHRhLmxvd2VzdChsb3csIDU1KQpleGl0TCA9IHRhLmxvd2VzdChsb3csIDIwKQpleGl0UyA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApCmlmIG5vdCBuYShoaCkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZywgc3RvcCA9IGhoKQogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBsbCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGV4aXRMKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBleGl0UykK&symbol=GLD&tf=1D&ref=gh-study-turtle-55-20-breakout-gld)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/turtle-55-20-breakout-gld?ref=gh-study-turtle-55-20-breakout-gld)**: trades, years and limits.

Turtle 55/20 breakout on GLD, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 115 trades, 30% won, profit factor 1.37, net +80% against +427% for buy and hold.

## Rules

- Long entry: price trades above the highest high of the previous 55 days. A stop order at that level.
- Short entry: price trades below the lowest low of the previous 55 days. A stop order at that level.
- Long exit: price trades below the lowest low of the previous 20 days. Short exit: above the highest high of the previous 20 days.
- No volatility sizing and no pyramiding: one position, the whole account.

## Results: GLD, 1D bars

| Measure | Result |
|---|---|
| Net profit | $80,310 (+80.3%) |
| Final equity | $180,310 |
| Buy and hold return | +427.0% |
| Yearly growth, strategy | +3.0% |
| Yearly growth, buy and hold | +8.7% |
| Trades | 115 |
| Win rate | 30.4% (35 of 115) |
| Profit factor | 1.37 |
| Max drawdown, strategy | $53,647 (39.2%) |
| Max drawdown, buy and hold | 45.5% |
| Average trade | $560 (-0.41%) |
| Average win | $6,812 |
| Average loss | $2,176 |
| Largest win | $38,883 |
| Largest loss | $11,227 |
| Time in the market | 65% |
| Commission paid | $3,519 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included. The account has to cover each position in full, so part of one was closed 31 times; each part counts as a trade.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for GLD, split-adjusted. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [turtle-55-20-breakout-gld.pine](turtle-55-20-breakout-gld.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
