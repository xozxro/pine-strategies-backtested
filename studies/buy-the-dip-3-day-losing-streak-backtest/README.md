# Buy the Dip After 3 Down Days: Backtest

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCdXkgdGhlIGRpcCwgbG9zaW5nIHN0cmVhayIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAxLCBzbGlwcGFnZSA9IDEpCgpzdHJlYWtMZW4gPSBpbnB1dC5pbnQoMywgIkRvd24gY2xvc2VzIGluIGEgcm93IiwgbWludmFsID0gMSkKbWF4SG9sZCAgID0gaW5wdXQuaW50KDUsICJNb3N0IGJhcnMgdG8gaG9sZCIsIG1pbnZhbCA9IDEpCnRyZW5kTGVuICA9IGlucHV0LmludCgwLCAiVHJlbmQgU01BIGxlbmd0aCwgMCBmb3Igbm9uZSIsIG1pbnZhbCA9IDApCgp2YXIgaW50IHN0cmVhayA9IDAKc3RyZWFrIDo9IGNsb3NlIDwgY2xvc2VbMV0gPyBzdHJlYWsgKyAxIDogMAp2YXIgaW50IGhlbGQgPSAwCmhlbGQgOj0gc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgPyBoZWxkICsgMSA6IDAKCnRyZW5kT2sgPSB0cmVuZExlbiA9PSAwIG9yIGNsb3NlID4gdGEuc21hKGNsb3NlLCB0cmVuZExlbikKCmlmIHN0cmVhayA-PSBzdHJlYWtMZW4gYW5kIHRyZW5kT2sgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgKGNsb3NlID4gY2xvc2VbMV0gb3IgaGVsZCA-PSBtYXhIb2xkKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-buy-the-dip-3-day-losing-streak-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/buy-the-dip-3-day-losing-streak-backtest?ref=gh-study-buy-the-dip-3-day-losing-streak-backtest)**: trades, years and limits.

Buying SPY after three lower closes in a row, Dec 2016 to Dec 2026: 132 trades, 63% winners, +0.06 average R, 24.5% max drawdown after costs. Average R stayed small after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- After three closes each lower than the one before, buy at the next open.
- Sell at the next open after the first close higher than the day before, or after 5 bars, whichever comes first.
- Long only, all of the account, no trend filter.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 132 |
| Win rate | 63% |
| Avg R | +0.062 |
| Profit factor | 1.30 |
| Net | +17.7% |
| Max drawdown | 24.5% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [buy-the-dip-3-day-losing-streak-backtest.pine](buy-the-dip-3-day-losing-streak-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
