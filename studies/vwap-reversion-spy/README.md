# VWAP reversion on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJWV0FQIHJldmVyc2lvbiwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxLCBwcm9jZXNzX29yZGVyc19vbl9jbG9zZSA9IHRydWUpClt2dywgdXBwZXIsIGxvd2VyXSA9IHRhLnZ3YXAoaGxjMywgc2Vzc2lvbi5pc2ZpcnN0YmFyLCAxLjUpClt2dzMsIHVwcGVyMywgbG93ZXIzXSA9IHRhLnZ3YXAoaGxjMywgc2Vzc2lvbi5pc2ZpcnN0YmFyLCAzKQptaW5zSW4gPSAoaG91ciAtIDkpICogNjAgKyBtaW51dGUgLSAzMApsYXN0QmFyID0gbWluc0luID49IDM3NSBvciBzZXNzaW9uLmlzbGFzdGJhcgpjYW5UcmFkZSA9IG1pbnNJbiA-PSAzMCBhbmQgbm90IGxhc3RCYXIKaWYgY2FuVHJhZGUgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgY2xvc2UgPCBsb3dlcgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjYW5UcmFkZSBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBjbG9zZSA-IHVwcGVyCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIChjbG9zZSA-PSB2dyBvciBjbG9zZSA8PSBsb3dlcjMpCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPCAwIGFuZCAoY2xvc2UgPD0gdncgb3IgY2xvc2UgPj0gdXBwZXIzKQogICAgc3RyYXRlZ3kuY2xvc2UoIlNob3J0IikKaWYgbGFzdEJhcgogICAgc3RyYXRlZ3kuY2xvc2VfYWxsKCkK&symbol=SPY&tf=15m&ref=gh-study-vwap-reversion-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/vwap-reversion-spy?ref=gh-study-vwap-reversion-spy)**: trades, years and limits.

VWAP reversion on SPY, tested Jan 2024 to Dec 2026 on 19,208 15-minute bars: 1,417 trades, 56% won, profit factor 0.58, net -59% against +46% for buy and hold.

## Rules

- VWAP: the volume-weighted average price of the regular session so far, reset each day. Bands at 1.5 standard deviations.
- Long: after 10:00 New York time, a 15-minute close below the lower band. Short: a close above the upper band.
- Exit: the close crosses back to VWAP. Stop: a close 1 band-width beyond the entry band, taken as 3 standard deviations from VWAP.
- Flat at the close of the day's last 15-minute bar, early closes included. No overnight positions.

## Results: SPY, 15m bars

| Measure | Result |
|---|---|
| Net profit | -$58,696 (-58.7%) |
| Final equity | $41,304 |
| Buy and hold return | +45.8% |
| Yearly growth, strategy | -25.9% |
| Yearly growth, buy and hold | +13.6% |
| Trades | 1,417 |
| Win rate | 56.4% (799 of 1,417) |
| Profit factor | 0.58 |
| Max drawdown, strategy | $59,256 (58.9%) |
| Max drawdown, buy and hold | 21.1% |
| Average trade | -$41 (-0.07%) |
| Average win | $100 |
| Average loss | $225 |
| Largest win | $1,844 |
| Largest loss | $3,943 |
| Time in the market | 12% |
| Commission paid | $35,794 on $100,000 starting capital |

Figures from the study page, updated December 30, 2026. Net profit counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included. The account has to cover each position in full, so part of one was closed 1 time; each part counts as a trade.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a bar's close fills at that close.
- Bars: 15-minute bars for SPY, regular session only, 9:30 to 16:00 New York time. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [vwap-reversion-spy.pine](vwap-reversion-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
