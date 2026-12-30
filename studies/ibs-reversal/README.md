# IBS reversal: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-strat-ibs-reversal)**

## Rules

- IBS is where the close sits in the day's range, 0 to 1.
- Buy when it closes under 0.2.
- Sell when it closes over 0.8.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Jan 3, 2017 to Dec 29, 2026.
BTC: Jul 9, 2021 to Dec 29, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|
| SPY | +43.8% | +227.2% | 273 | 60.44% | 1.265 | 26.56% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-strat-ibs-reversal) |
| QQQ | +173.5% | +465.5% | 286 | 63.64% | 1.501 | 17.75% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-strat-ibs-reversal) |
| IWM | +44.0% | +95.3% | 283 | 58.66% | 1.140 | 26.74% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=IWM&tf=1D&ref=gh-strat-ibs-reversal) |
| GLD | +61.2% | +195.8% | 238 | 60.50% | 1.302 | 19.04% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=GLD&tf=1D&ref=gh-strat-ibs-reversal) |
| BTC | +70.8% | +46.1% | 172 | 66.86% | 1.136 | 53.16% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKcm5nID0gaGlnaCAtIGxvdwppYnMgPSBybmcgPiAwID8gKGNsb3NlIC0gbG93KSAvIHJuZyA6IDAuNQppZiBpYnMgPCAwLjIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgaWJzID4gMC44CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=BTC&tf=1D&ref=gh-strat-ibs-reversal) |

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

Source: [ibs-reversal.pine](ibs-reversal.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
