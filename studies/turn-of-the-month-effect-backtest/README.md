# Turn of the Month Effect Backtest

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJuIG9mIHRoZSBtb250aCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAxLCBzbGlwcGFnZSA9IDEpCgpkYXlzQmVmb3JlID0gaW5wdXQuaW50KDEsICJTZXNzaW9ucyBoZWxkIGJlZm9yZSB0aGUgbW9udGggZW5kcyIsIG1pbnZhbCA9IDEsIG1heHZhbCA9IDUpCmRheXNBZnRlciAgPSBpbnB1dC5pbnQoMywgIlNlc3Npb25zIGhlbGQgYWZ0ZXIgdGhlIG1vbnRoIHN0YXJ0cyIsIG1pbnZhbCA9IDEsIG1heHZhbCA9IDUpCgovLyBXZWVrZGF5cyBzdGlsbCB0byBjb21lIHRoaXMgbW9udGggYWZ0ZXIgdG9kYXkuIEEgbWFya2V0IGhvbGlkYXkgb24gYSB3ZWVrZGF5IGNvdW50cyBhcyBhIHNlc3Npb24gaGVyZS4KZGF5c0luTW9udGggPSBkYXlvZm1vbnRoKHRpbWVzdGFtcCh5ZWFyLCBtb250aCArIDEsIDEsIDEyLCAwKSAtIDg2NDAwMDAwKQppbnQgd2Vla2RheXNMZWZ0ID0gMAppZiBkYXlvZm1vbnRoIDwgZGF5c0luTW9udGgKICAgIGZvciBkID0gZGF5b2Ztb250aCArIDEgdG8gZGF5c0luTW9udGgKICAgICAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIG1vbnRoLCBkLCAxMiwgMCkpCiAgICAgICAgaWYgZG93ICE9IGRheW9md2Vlay5zYXR1cmRheSBhbmQgZG93ICE9IGRheW9md2Vlay5zdW5kYXkKICAgICAgICAgICAgd2Vla2RheXNMZWZ0ICs9IDEKCnZhciBpbnQgc2Vzc2lvbk9mTW9udGggPSAwCnNlc3Npb25PZk1vbnRoIDo9IG1vbnRoICE9IG1vbnRoWzFdID8gMSA6IHNlc3Npb25PZk1vbnRoICsgMQoKdmFyIGludCBlbnRyeU1vbnRoID0gbmEKaWYgd2Vla2RheXNMZWZ0ID09IGRheXNCZWZvcmUgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgZW50cnlNb250aCA6PSBtb250aAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgbW9udGggIT0gZW50cnlNb250aCBhbmQgc2Vzc2lvbk9mTW9udGggPj0gZGF5c0FmdGVyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-turn-of-the-month-effect-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/turn-of-the-month-effect-backtest?ref=gh-study-turn-of-the-month-effect-backtest)**: trades, years and limits.

Holding SPY from the last session of a month through the third of the next, Dec 2016 to Dec 2026: 116 trades, 64% winners, +0.10 average R, 10.8% max drawdown after costs. Average R stayed small after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- Buy at the open of the month's last weekday session.
- Sell at the open after the third session of the new month.
- Long only, all of the account, about four sessions a month in the market.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 116 |
| Win rate | 64% |
| Avg R | +0.099 |
| Profit factor | 1.54 |
| Net | +45.2% |
| Max drawdown | 10.8% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 30, 2026. Net counts any open trade. Max drawdown is the worst fall from a closing high to a later close, open trades included.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [turn-of-the-month-effect-backtest.pine](turn-of-the-month-effect-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
