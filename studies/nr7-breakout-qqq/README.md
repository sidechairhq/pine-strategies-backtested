# NR7 narrow-range breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJOUjcgYnJlYWtvdXQsIFFRUSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKcm5nID0gaGlnaCAtIGxvdwpucjcgPSBybmcgPD0gdGEubG93ZXN0KHJuZywgNykKdmFyIGludCBoZWxkID0gMApoZWxkIDo9IHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwID8gaGVsZCArIDEgOiAwCmlmIG5yNyBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSBoaWdoICsgc3ltaW5mby5taW50aWNrKQogICAgc3RyYXRlZ3kuZXhpdCgiU3RvcCIsICJMb25nIiwgc3RvcCA9IGxvdykKZWxzZQogICAgc3RyYXRlZ3kuY2FuY2VsKCJMb25nIikKaWYgaGVsZCA-PSAzCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-study-nr7-breakout-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/nr7-breakout-qqq?ref=gh-study-nr7-breakout-qqq)**: trades, years and limits.

NR7 narrow-range breakout on QQQ, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 413 trades, 41% won, profit factor 1.05, net +13% against +1,370% for buy and hold.

## Rules

- Setup: a day whose high-low range is the smallest of the last 7 days (NR7).
- Entry: a stop order to buy one tick above the NR7 day's high, good for the next day only.
- Stop: the low of the NR7 day, live from the fill. Time exit: after the third close in the trade, sell at the next day's open.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | $13,283 (+13.3%) |
| Final equity | $113,283 |
| Buy and hold return | +1,370.2% |
| Yearly growth, strategy | +0.6% |
| Yearly growth, buy and hold | +14.4% |
| Trades | 413 |
| Win rate | 41.2% (170 of 413) |
| Profit factor | 1.05 |
| Max drawdown, strategy | $19,184 (17.7%) |
| Max drawdown, buy and hold | 53.6% |
| Average trade | $32 (+0.04%) |
| Average win | $1,652 |
| Average loss | $1,101 |
| Largest win | $6,662 |
| Largest loss | $4,984 |
| Time in the market | 15% |
| Commission paid | $16,619 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [nr7-breakout-qqq.pine](nr7-breakout-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
