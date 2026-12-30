# 30-minute opening range breakout on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIzMC1taW51dGUgT1JCLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKdmFyIGZsb2F0IG9ySGlnaCA9IG5hCnZhciBmbG9hdCBvckxvdyA9IG5hCnZhciBib29sIHRyYWRlZCA9IGZhbHNlCm1pbnNJbiA9IChob3VyIC0gOSkgKiA2MCArIG1pbnV0ZSAtIDMwCmlmIHNlc3Npb24uaXNmaXJzdGJhciBvciBtaW5zSW4gPT0gMAogICAgb3JIaWdoIDo9IGhpZ2gKICAgIG9yTG93IDo9IGxvdwogICAgdHJhZGVkIDo9IGZhbHNlCmVsc2UgaWYgbWluc0luID4gMCBhbmQgbWluc0luIDwgMzAKICAgIG9ySGlnaCA6PSBtYXRoLm1heChvckhpZ2gsIGhpZ2gpCiAgICBvckxvdyA6PSBtYXRoLm1pbihvckxvdywgbG93KQpsYXN0QmFyID0gbWluc0luID49IDM4NSBvciBzZXNzaW9uLmlzbGFzdGJhcgpjYW5UcmFkZSA9IG1pbnNJbiA-PSAzMCBhbmQgbm90IGxhc3RCYXIgYW5kIG5vdCB0cmFkZWQgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAppZiBjYW5UcmFkZSBhbmQgY2xvc2UgPiBvckhpZ2gKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIHN0cmF0ZWd5LmV4aXQoIlN0b3AgbG9uZyIsICJMb25nIiwgc3RvcCA9IG9yTG93KQogICAgdHJhZGVkIDo9IHRydWUKaWYgY2FuVHJhZGUgYW5kIGNsb3NlIDwgb3JMb3cKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgc3RyYXRlZ3kuZXhpdCgiU3RvcCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBvckhpZ2gpCiAgICB0cmFkZWQgOj0gdHJ1ZQppZiBsYXN0QmFyCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQo&symbol=SPY&tf=5m&ref=gh-study-opening-range-breakout-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/opening-range-breakout-spy?ref=gh-study-opening-range-breakout-spy)**: trades, years and limits.

30-minute opening range breakout on SPY, tested Jan 2024 to Dec 2026 on 57,624 5-minute bars: 737 trades, 41% won, profit factor 0.83, net -21% against +46% for buy and hold.

## Rules

- Opening range: the high and low of the first six 5-minute bars of the regular session, 9:30 to 10:00 New York time.
- After 10:00, the first 5-minute close above the range high goes long; the first close below the range low goes short. One trade a day.
- Stop: the opposite side of the opening range.
- Flat at the close of the day's last 5-minute bar, early closes included. No overnight positions.

## Results: SPY, 5m bars

| Measure | Result |
|---|---|
| Net profit | -$20,734 (-20.7%) |
| Final equity | $79,266 |
| Buy and hold return | +45.8% |
| Yearly growth, strategy | -7.6% |
| Yearly growth, buy and hold | +13.6% |
| Trades | 737 |
| Win rate | 41.4% (305 of 737) |
| Profit factor | 0.83 |
| Max drawdown, strategy | $29,208 (29.1%) |
| Max drawdown, buy and hold | 21.1% |
| Average trade | -$28 (-0.03%) |
| Average win | $341 |
| Average loss | $289 |
| Largest win | $2,105 |
| Largest loss | $1,617 |
| Time in the market | 12% |
| Commission paid | $23,553 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a bar's close fills at that close. A stop order fills at its price, or at the open if a bar gaps through it.
- Bars: 5-minute bars for SPY, regular session only, 9:30 to 16:00 New York time. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [opening-range-breakout-spy.pine](opening-range-breakout-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
