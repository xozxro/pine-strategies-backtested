# Gap Fill Backtest on SPY

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJHYXAgZmlsbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIG1hcmdpbl9sb25nID0gNTAsIG1hcmdpbl9zaG9ydCA9IDUwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAxLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKCmdhcFBjdCA9IGlucHV0LmZsb2F0KDAuMywgIlNtYWxsZXN0IGdhcCwgcGVyY2VudCBvZiB0aGUgcHJpb3IgY2xvc2UiLCBtaW52YWwgPSAwLjA1LCBzdGVwID0gMC4wNSkKCi8vIFJlc3Rpbmcgb3JkZXJzIHBsYWNlZCBhdCBlYWNoIGNsb3NlOiBhIGJ1eSBsaW1pdCB1bmRlciB0aGUgcHJpb3IgY2xvc2UsIGEgc2VsbCBsaW1pdCBvdmVyIGl0LCBlYWNoIGFpbWluZyBiYWNrIGF0IHRoYXQgY2xvc2UuCi8vIEEgZ2FwIHBhc3QgdGhlIGxldmVsIGZpbGxzIGF0IHRoZSBuZXh0IG9wZW47IGEgZHJpZnQgdGhyb3VnaCBpdCBmaWxscyBpbnRyYWRheS4KaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiR2FwIGRvd24iLCBzdHJhdGVneS5sb25nLCBsaW1pdCA9IGNsb3NlICogKDEgLSBnYXBQY3QgLyAxMDApKQogICAgc3RyYXRlZ3kuZW50cnkoIkdhcCB1cCIsIHN0cmF0ZWd5LnNob3J0LCBsaW1pdCA9IGNsb3NlICogKDEgKyBnYXBQY3QgLyAxMDApKQogICAgc3RyYXRlZ3kuZXhpdCgiRmlsbCBsb25nIiwgIkdhcCBkb3duIiwgbGltaXQgPSBjbG9zZSkKICAgIHN0cmF0ZWd5LmV4aXQoIkZpbGwgc2hvcnQiLCAiR2FwIHVwIiwgbGltaXQgPSBjbG9zZSkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSAhPSAwCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQo&symbol=SPY&tf=1D&ref=gh-study-gap-fill-spy-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/gap-fill-spy-backtest?ref=gh-study-gap-fill-spy-backtest)**: trades, years and limits.

Fading SPY gaps of 0.3 percent or more back to the prior close, Dec 2016 to Dec 2026: 1,770 trades, 52% winners, -0.03 average R, 77.1% max drawdown after costs. Average R was negative after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- Each close sets a buy limit 0.3% under that close and a sell limit 0.3% over it.
- A gap past the level fills at the next open. A drift through it fills during the day.
- The target is the prior close. Anything still open exits at that day's close.
- One position at a time, all of the account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 1,770 |
| Win rate | 52% |
| Avg R | -0.033 |
| Profit factor | 0.72 |
| Net | -76.1% |
| Max drawdown | 77.1% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [gap-fill-spy-backtest.pine](gap-fill-spy-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
