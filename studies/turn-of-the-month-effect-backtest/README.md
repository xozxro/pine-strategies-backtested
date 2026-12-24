# Turn of the Month Effect Backtest

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJuIG9mIHRoZSBtb250aCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAxLCBzbGlwcGFnZSA9IDEpCgpkYXlzQmVmb3JlID0gaW5wdXQuaW50KDEsICJTZXNzaW9ucyBoZWxkIGJlZm9yZSB0aGUgbW9udGggZW5kcyIsIG1pbnZhbCA9IDEsIG1heHZhbCA9IDUpCmRheXNBZnRlciAgPSBpbnB1dC5pbnQoMywgIlNlc3Npb25zIGhlbGQgYWZ0ZXIgdGhlIG1vbnRoIHN0YXJ0cyIsIG1pbnZhbCA9IDEsIG1heHZhbCA9IDUpCgovLyBXZWVrZGF5cyBzdGlsbCB0byBjb21lIHRoaXMgbW9udGggYWZ0ZXIgdG9kYXkuIEEgbWFya2V0IGhvbGlkYXkgb24gYSB3ZWVrZGF5IGNvdW50cyBhcyBhIHNlc3Npb24gaGVyZS4KZGF5c0luTW9udGggPSBkYXlvZm1vbnRoKHRpbWVzdGFtcCh5ZWFyLCBtb250aCArIDEsIDEsIDEyLCAwKSAtIDg2NDAwMDAwKQppbnQgd2Vla2RheXNMZWZ0ID0gMApmb3IgZCA9IGRheW9mbW9udGggKyAxIHRvIGRheXNJbk1vbnRoCiAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIG1vbnRoLCBkLCAxMiwgMCkpCiAgICBpZiBkb3cgIT0gZGF5b2Z3ZWVrLnNhdHVyZGF5IGFuZCBkb3cgIT0gZGF5b2Z3ZWVrLnN1bmRheQogICAgICAgIHdlZWtkYXlzTGVmdCArPSAxCgp2YXIgaW50IHNlc3Npb25PZk1vbnRoID0gMApzZXNzaW9uT2ZNb250aCA6PSBtb250aCAhPSBtb250aFsxXSA_IDEgOiBzZXNzaW9uT2ZNb250aCArIDEKCnZhciBpbnQgZW50cnlNb250aCA9IG5hCmlmIHdlZWtkYXlzTGVmdCA9PSBkYXlzQmVmb3JlIGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAKICAgIGVudHJ5TW9udGggOj0gbW9udGgKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIG1vbnRoICE9IGVudHJ5TW9udGggYW5kIHNlc3Npb25PZk1vbnRoID49IGRheXNBZnRlcgogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-turn-of-the-month-effect-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/turn-of-the-month-effect-backtest?ref=gh-study-turn-of-the-month-effect-backtest)**: trades, years and limits.

Holding SPY from the last session of a month through the third of the next, Dec 2016 to Dec 2026: 116 trades, 64% winners, +0.10 average R, 11.8% max drawdown after costs. Average R stayed small after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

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
| Max drawdown | 11.8% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [turn-of-the-month-effect-backtest.pine](turn-of-the-month-effect-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
