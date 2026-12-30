# VWAP Reversion Backtest on NQ

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJWV0FQIHJldmVyc2lvbiwgTlEiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kuZml4ZWQsIGRlZmF1bHRfcXR5X3ZhbHVlID0gMSwgbWFyZ2luX2xvbmcgPSA1LCBtYXJnaW5fc2hvcnQgPSA1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLmNhc2hfcGVyX2NvbnRyYWN0LCBjb21taXNzaW9uX3ZhbHVlID0gMi41LCBzbGlwcGFnZSA9IDEpCgptdWx0ICAgID0gaW5wdXQuZmxvYXQoMi4wLCAiQmFuZCB3aWR0aCwgaW4gc3RhbmRhcmQgZGV2aWF0aW9ucyIsIG1pbnZhbCA9IDAuNSwgc3RlcCA9IDAuNSkKc3RvcEF0ciA9IGlucHV0LmZsb2F0KDIuMCwgIlN0b3AsIGluIEFUUnMiLCBtaW52YWwgPSAwLjUsIHN0ZXAgPSAwLjUpCgptaW5zICAgICAgID0gaG91ciAqIDYwICsgbWludXRlCmluUnRoICAgICAgPSBtaW5zID49IDU3MCBhbmQgbWlucyA8IDk2MApuZXdTZXNzaW9uID0gaW5SdGggYW5kIG1pbnMgPT0gNTcwClt2dywgaGksIGxvXSA9IHRhLnZ3YXAoaGxjMywgbmV3U2Vzc2lvbiwgbXVsdCkKYXRyID0gdGEuYXRyKDE0KQoKLy8gVGhlIHN0b3AgZGlzdGFuY2UgaW4gdGlja3MsIHNldCB3aGVuIHRoZSB0cmFkZSBpcyBzaWduYWxsZWQuCnZhciBmbG9hdCByaXNrUHRzID0gbmEKY2FuVHJhZGUgPSBpblJ0aCBhbmQgbWlucyA-PSA2MDAgYW5kIG1pbnMgPCA5MzAgYW5kIG5vdCBuYShoaSkgYW5kIG5vdCBzZXNzaW9uLmlzbGFzdGJhcgoKaWYgY2FuVHJhZGUgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgaWYgY2xvc2UgPCBsbwogICAgICAgIHJpc2tQdHMgOj0gc3RvcEF0ciAqIGF0ciAvIHN5bWluZm8ubWludGljawogICAgICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIGlmIGNsb3NlID4gaGkKICAgICAgICByaXNrUHRzIDo9IHN0b3BBdHIgKiBhdHIgLyBzeW1pbmZvLm1pbnRpY2sKICAgICAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKLy8gVGhlIHN0b3AgaXMgYSBkaXN0YW5jZSBmcm9tIHRoZSBmaWxsLCBzbyBpdCB3b3JrcyBmcm9tIHRoZSBmaXJzdCBiYXIuIFRoZSB0YXJnZXQgZm9sbG93cyB0aGUgVldBUCBsaW5lLgppZiBpblJ0aCBhbmQgbm90IG5hKHJpc2tQdHMpCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIGxvc3MgPSByaXNrUHRzLCBsaW1pdCA9IHZ3KQogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBzaG9ydCIsICJTaG9ydCIsIGxvc3MgPSByaXNrUHRzLCBsaW1pdCA9IHZ3KQppZiBtaW5zID49IDkzMCBvciBzZXNzaW9uLmlzbGFzdGJhcgogICAgc3RyYXRlZ3kuY2FuY2VsX2FsbCgpCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoaW1tZWRpYXRlbHkgPSBzZXNzaW9uLmlzbGFzdGJhcikKCnBsb3QoaW5SdGggPyB2dyA6IG5hLCAiVldBUCIsIGNvbG9yID0gY29sb3Iub3JhbmdlLCBzdHlsZSA9IHBsb3Quc3R5bGVfbGluZWJyKQpwbG90KGluUnRoID8gaGkgOiBuYSwgIlVwcGVyIGJhbmQiLCBjb2xvciA9IGNvbG9yLmdyYXksIHN0eWxlID0gcGxvdC5zdHlsZV9saW5lYnIpCnBsb3QoaW5SdGggPyBsbyA6IG5hLCAiTG93ZXIgYmFuZCIsIGNvbG9yID0gY29sb3IuZ3JheSwgc3R5bGUgPSBwbG90LnN0eWxlX2xpbmVicikK&symbol=NQ&tf=15m&ref=gh-study-vwap-reversion-nq-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/vwap-reversion-nq-backtest?ref=gh-study-vwap-reversion-nq-backtest)**: trades, years and limits.

Fading two standard deviation VWAP bands on NQ, Oct 19 to Dec 16, 2026: 74 trades, 58% winners, -0.11 average R, 35.8% max drawdown after costs. Average R was negative after costs. Buy and hold returned -10.0% over the window. Hypothetical results.

## Rules

- VWAP and its two standard deviation bands restart at the 9:30 Eastern open.
- From 10:00 to 15:30, buy the next open after a close under the lower band, sell short after a close over the upper band.
- Exit at the VWAP line, or at a stop two ATRs (14 bars) from the entry. Anything open is closed at the 15:45 bar's open, or at the last bar of a short day.

## Results: NQ, 15m bars

| Measure | Result |
|---|---|
| Trades | 74 |
| Win rate | 58% |
| Avg R | -0.111 |
| Profit factor | 0.70 |
| Net | -29.3% |
| Max drawdown | 35.8% |
| Buy and hold | -10.0% |

Figures from the study page, updated December 30, 2026. Net counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- $2.50 commission per contract on each side and 1 tick (0.25 points, $5.00) of slippage on each fill, 1 contract.

Source: [vwap-reversion-nq-backtest.pine](vwap-reversion-nq-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
