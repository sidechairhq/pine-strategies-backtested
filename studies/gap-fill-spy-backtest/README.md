# Gap Fill Backtest on SPY

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJHYXAgZmlsbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIG1hcmdpbl9sb25nID0gMjUsIG1hcmdpbl9zaG9ydCA9IDI1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAxLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKCmdhcFBjdCA9IGlucHV0LmZsb2F0KDAuMywgIlNtYWxsZXN0IGdhcCwgcGVyY2VudCBvZiB0aGUgcHJpb3IgY2xvc2UiLCBtaW52YWwgPSAwLjA1LCBzdGVwID0gMC4wNSkKCi8vIFJlc3Rpbmcgb3JkZXJzIHBsYWNlZCBhdCBlYWNoIGNsb3NlOiBhIGJ1eSBsaW1pdCB1bmRlciB0aGUgcHJpb3IgY2xvc2UsIGEgc2VsbCBsaW1pdCBvdmVyIGl0LCBlYWNoIGFpbWluZyBiYWNrIGF0IHRoYXQgY2xvc2UuCi8vIEEgZ2FwIHBhc3QgdGhlIGxldmVsIGZpbGxzIGF0IHRoZSBuZXh0IG9wZW47IGEgZHJpZnQgdGhyb3VnaCBpdCBmaWxscyBpbnRyYWRheS4KaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSAhPSAwCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQpzdHJhdGVneS5vcmRlcigiR2FwIGRvd24iLCBzdHJhdGVneS5sb25nLCBsaW1pdCA9IGNsb3NlICogKDEgLSBnYXBQY3QgLyAxMDApKQpzdHJhdGVneS5vcmRlcigiR2FwIHVwIiwgc3RyYXRlZ3kuc2hvcnQsIGxpbWl0ID0gY2xvc2UgKiAoMSArIGdhcFBjdCAvIDEwMCkpCnN0cmF0ZWd5LmV4aXQoIkZpbGwgbG9uZyIsICJHYXAgZG93biIsIGxpbWl0ID0gY2xvc2UpCnN0cmF0ZWd5LmV4aXQoIkZpbGwgc2hvcnQiLCAiR2FwIHVwIiwgbGltaXQgPSBjbG9zZSkK&symbol=SPY&tf=1D&ref=gh-study-gap-fill-spy-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/gap-fill-spy-backtest?ref=gh-study-gap-fill-spy-backtest)**: trades, years and limits.

Fading SPY gaps of 0.3 percent or more back to the prior close, Dec 2016 to Dec 2026: 2,897 trades, 54% winners, -0.02 average R, 84.8% max drawdown after costs. Average R was negative after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- Each close sets a buy limit 0.3% under that close and a sell limit 0.3% over it.
- A gap past the level fills at the next open. A drift through it fills during the day.
- The target is the prior close. Anything still open exits at that day's close.
- One position at a time, all of the account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 2,897 |
| Win rate | 54% |
| Avg R | -0.024 |
| Profit factor | 0.77 |
| Net | -84.3% |
| Max drawdown | 84.8% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 30, 2026. Net counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [gap-fill-spy-backtest.pine](gap-fill-spy-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
