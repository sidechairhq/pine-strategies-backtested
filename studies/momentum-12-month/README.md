# 12-month momentum: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-momentum-12-month)**

## Rules

- Check once a month, on the first bar of the month.
- Buy if the close beats the close 252 bars ago.
- Sell if it's below.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Jan 3, 2017 to Dec 29, 2026.
BTC: Jul 9, 2021 to Dec 29, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|
| SPY | +79.1% | +227.2% | 3* | 33.33% | 1.193 | 33.66% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-momentum-12-month) |
| QQQ | +170.2% | +465.5% | 4* | 50.00% | 4.744 | 28.00% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-strat-momentum-12-month) |
| IWM | −9.9% | +95.3% | 8* | 37.50% | 0.374 | 37.53% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=IWM&tf=1D&ref=gh-strat-momentum-12-month) |
| GLD | +136.3% | +195.8% | 6* | 50.00% | 11.948 | 28.12% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=GLD&tf=1D&ref=gh-strat-momentum-12-month) |
| BTC | +130.5% | +46.1% | 3* | 33.33% | 2.463 | 48.04% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwKQoKbmV3TW9udGggPSBtb250aCAhPSBtb250aFsxXQpwYXN0ID0gY2xvc2VbMjUyXQpwbG90KHBhc3QsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBuZXdNb250aCBhbmQgY2xvc2UgPiBwYXN0CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA8IHBhc3QKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-strat-momentum-12-month) |

Read December 30, 2026, on finished daily bars.
Max drawdown is the worst fall from a closing high to a later close, open trades included.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.
BTC trades every day, so 252 bars is about eight months there.
\* The tester flags fewer than 30 trades as too few to trust.

Hypothetical results.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily, from Sidechair's own market data.
- Taxes are left out.

Source: [momentum-12-month.pine](momentum-12-month.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
