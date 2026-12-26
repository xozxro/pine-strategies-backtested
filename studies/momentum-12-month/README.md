# 12-month momentum: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-momentum-12-month)**

## Rules

- Check once a month, on the first bar of the month.
- Buy if the close beats the close 252 bars ago.
- Sell if it's below.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Dec 28, 2016 to Dec 24, 2026.
BTC: Jul 5, 2021 to Dec 26, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Tester drawdown | Worst fall, daily closes | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +87.5% | +226.7% | 3* | 33.33% | 1.439 | 28.10% | 33.70% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-momentum-12-month) |
| QQQ | +186.4% | +462.4% | 5* | 40.00% | 8.634 | 11.17% | 28.42% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-strat-momentum-12-month) |
| IWM | −7.5% | +95.8% | 10* | 30.00% | 0.398 | 30.65% | 37.57% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-strat-momentum-12-month) |
| GLD | +139.8% | +206.7% | 6* | 50.00% | 13.446 | 10.95% | 28.21% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=GLD&tf=1D&ref=gh-strat-momentum-12-month) |
| BTC | +130.5% | +41.3% | 5* | 20.00% | 2.463 | 31.30% | 48.01% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQ2hlY2tlZCBvbiB0aGUgZmlyc3QgYmFyIG9mIGVhY2ggbW9udGggYWdhaW5zdCB0aGUgY2xvc2UgMjUyIGJhcnMgYmFjay4Kc3RyYXRlZ3koIjEyLW1vbnRoIG1vbWVudHVtIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpuZXdNb250aCA9IG1vbnRoICE9IG1vbnRoWzFdCnBhc3QgPSBjbG9zZVsyNTJdCnBsb3QocGFzdCwgY29sb3IgPSBjb2xvci5vcmFuZ2UpCmlmIG5ld01vbnRoIGFuZCBjbG9zZSA-IHBhc3QKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgbmV3TW9udGggYW5kIGNsb3NlIDwgcGFzdAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=BTC&tf=1D&ref=gh-strat-momentum-12-month) |

Read Dec 26, 01:11 to 01:17 UTC.
BTC's last bar was still open. Stock and GLD bars had closed.
Tester drawdown runs from the closed-trade peak.
Worst fall marks open positions daily.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.
The tester counts margin-call trims as trades, which lowers the win rate.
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
