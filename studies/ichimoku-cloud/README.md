# Ichimoku cloud trend on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJJY2hpbW9rdSBjbG91ZCB0cmVuZCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCkKLy8gTG9uZyBvbmx5LiBCdXkgd2hlbiB0aGUgY2xvc2UgaXMgYWJvdmUgdGhlIGNsb3VkIGFuZCB0aGUgVGVua2FuIGlzIGFib3ZlIHRoZSBLaWp1bi4KLy8gU2VsbCB3aGVuIHRoZSBjbG9zZSBkcm9wcyBiZWxvdyB0aGUgS2lqdW4uCmRvbmNoaWFuTWlkKGxlbikgPT4gKHRhLmhpZ2hlc3QoaGlnaCwgbGVuKSArIHRhLmxvd2VzdChsb3csIGxlbikpIC8gMgp0ZW5rYW4gPSBkb25jaGlhbk1pZCg5KQpraWp1biA9IGRvbmNoaWFuTWlkKDI2KQpzcGFuQSA9ICh0ZW5rYW5bMjZdICsga2lqdW5bMjZdKSAvIDIKc3BhbkIgPSBkb25jaGlhbk1pZCg1MilbMjZdCmNsb3VkVG9wID0gbWF0aC5tYXgoc3BhbkEsIHNwYW5CKQpwbG90KGtpanVuLCBjb2xvciA9IGNvbG9yLm9yYW5nZSkKcGxvdChjbG91ZFRvcCwgY29sb3IgPSBjb2xvci50ZWFsKQppZiBjbG9zZSA-IGNsb3VkVG9wIGFuZCB0ZW5rYW4gPiBraWp1bgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjbG9zZSA8IGtpanVuCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-study-ichimoku-cloud)**: no account needed.

## Rules

Long only. Buy when the close is above the cloud and the Tenkan is above the Kijun. Sell when the close drops below the Kijun.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Jan 3, 2017 to Dec 29, 2026.

| Measure | Result |
|---|---|
| Return | +123.6% |
| Buy and hold | +465.5% |
| Trades | 93 |
| Win rate | 49.46% |
| Profit factor | 1.791 |
| Max drawdown | 24.55% |

Read December 30, 2026, on finished daily bars. Return counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ichimoku-cloud.pine](ichimoku-cloud.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
