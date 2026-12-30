# Skip the weekend on SPY, QQQ and IWM

Buy the week's first close. Sell Friday's close. Sit out the weekend.  
It made money on all three and trailed buy and hold on all three.  
It still trailed with costs set to zero.  
Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=SPY&tf=1D&ref=gh-strat-skip-the-weekend)**: no account needed.

## Published result

[French (1980)](https://econbiz.de/Record/stock-returns-and-the-weekend-effect-french-kenneth/10002164190) is the classic study of weak weekend and Monday returns.
In 1999 [Peter Fortune at the Boston Fed](https://www.bostonfed.org/-/media/Documents/neer/neer599a.pdf) found the gap between weekend and weekday drift had gone for large caps after 1987, and shrunk but stayed for small caps.

Here, from 2017 to 2026, sitting out weekends didn't help on large caps (SPY) or small caps (IWM).
This rule is a trading test, not a rerun of either study.

## Rules

- Buy at the first close of the week, usually Monday.
- Sell at Friday's close.
- If Friday is a market holiday, the position stays in until the next Friday.
- Long only, one position.

## Results: daily bars, Jan 3, 2017 to Dec 29, 2026

| Market | Return | Return with no costs | Buy and hold | Closed trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +86.0% | +130.8% | +227.2% | 503 | 58.25% | 1.163 | 20.24% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=SPY&tf=1D&ref=gh-strat-skip-the-weekend) |
| QQQ | +161.8% | +228.6% | +465.5% | 503 | 57.26% | 1.173 | 30.12% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBRUVEiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=QQQ&tf=1D&ref=gh-strat-skip-the-weekend) |
| IWM | +18.6% | +51.4% | +95.3% | 503 | 51.09% | 1.034 | 25.77% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBJV00iLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=IWM&tf=1D&ref=gh-strat-skip-the-weekend) |

Returns include the last week's trade, still open and marked at the Dec 29 close. Win rate, profit factor, drawdown and trades are with costs.

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. Buy and hold is fully invested.
- Commission: 0.02% of trade value on each side. The no-cost column sets it and slippage to zero.
- Slippage: 1 tick against you on every fill.
- Orders fill at the close of the signal bar.
- Max drawdown is the worst fall from a closing high to a later close, open trades included.
- Cash earns nothing over the weekend. Taxes are left out.

Source: [skip-the-weekend-spy-qqq-iwm.pine](skip-the-weekend-spy-qqq-iwm.pine) is the SPY script; the QQQ and IWM links differ only in the title. Read Dec 30, 2026.

[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
