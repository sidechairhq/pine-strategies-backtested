# Parabolic SAR flip on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJQYXJhYm9saWMgU0FSIGZsaXAiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMiwgbWFyZ2luX2xvbmcgPSA1MCwgbWFyZ2luX3Nob3J0ID0gNTApCi8vIExvbmcgb25seS4gQnV5IHdoZW4gdGhlIFBhcmFib2xpYyBTQVIgKDAuMDIsIDAuMDIsIDAuMikgZHJvcHMgdW5kZXIgcHJpY2UsIHNlbGwgd2hlbiBpdCBqdW1wcyBhYm92ZS4Kc2FyID0gdGEuc2FyKDAuMDIsIDAuMDIsIDAuMikKcGxvdChzYXIsIHN0eWxlID0gcGxvdC5zdHlsZV9jaXJjbGVzLCBjb2xvciA9IGNsb3NlID4gc2FyID8gY29sb3IuZ3JlZW4gOiBjb2xvci5yZWQpCmlmIGNsb3NlID4gc2FyCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlIDwgc2FyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-parabolic-sar)**: no account needed.

## Rules

Long only. Buy when the Parabolic SAR (0.02, 0.02, 0.2) drops under price, sell when it jumps above.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +78.3% |
| Buy and hold | +227.2% |
| Trades | 121 |
| Win rate | 51.24% |
| Profit factor | 1.410 |
| Max drawdown | 24.02% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [parabolic-sar.pine](parabolic-sar.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
