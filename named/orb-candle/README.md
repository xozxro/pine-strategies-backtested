# First candle of the week

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIFRoZSBmaXJzdCBkYWlseSBjYW5kbGUgb2YgYSB3ZWVrIHNldHMgZGlyZWN0aW9uLiBTdG9wIGF0IGl0cyBvdGhlciBlbmQsIDEwUiB0YXJnZXQsIGZsYXQgb24gRnJpZGF5LgpzdHJhdGVneSgiRmlyc3QgY2FuZGxlIG9mIHRoZSB3ZWVrIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdXZWVrID0gdGEuY2hhbmdlKHRpbWUoIlciKSkgIT0gMAppZiBuZXdXZWVrIGFuZCBjbG9zZSA-IG9wZW4KICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIHN0cmF0ZWd5LmV4aXQoIlhMIiwgIkxvbmciLCBzdG9wID0gbG93LCBsaW1pdCA9IGNsb3NlICsgMTAgKiAoY2xvc2UgLSBsb3cpKQppZiBuZXdXZWVrIGFuZCBjbG9zZSA8IG9wZW4KICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgc3RyYXRlZ3kuZXhpdCgiWFMiLCAiU2hvcnQiLCBzdG9wID0gaGlnaCwgbGltaXQgPSBjbG9zZSAtIDEwICogKGhpZ2ggLSBjbG9zZSkpCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQo&symbol=QQQ&tf=1D&ref=gh-strat-orb-candle)**: no account needed.

## Rules (our version)

- Take the direction of the week's first daily candle.
- Stop at the other end of that candle.
- Target is 10 times the risk.
- Close whatever is open on Friday.
- Orders fill at the next bar.

The original idea uses the first 5-minute candle of a day. On daily bars, the week plays the day.

## Tested on QQQ, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −51.8% |
| Buy and hold | +459.9% |
| Closed trades | 616 |
| Win rate | 24.84% |
| Profit factor | 0.820 |
| Max drawdown | 57.14% |

Read Dec 23, 19:17 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [orb-candle.pine](orb-candle.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
