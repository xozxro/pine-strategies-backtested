# IBS reversal: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-ibs-reversal)**

## Rules

- IBS is where the close sits in the day's range, 0 to 1.
- Buy when it closes under 0.2.
- Sell when it closes over 0.8.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Dec 28, 2016 to Dec 24, 2026.
BTC: Jul 5, 2021 to Dec 26, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Tester drawdown | Worst fall, daily closes | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +47.2% | +226.7% | 302 | 55.30% | 1.284 | 26.94% | 24.50% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-strat-ibs-reversal) |
| QQQ | +178.2% | +462.4% | 347 | 52.74% | 1.510 | 19.28% | 17.93% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-strat-ibs-reversal) |
| IWM | +49.1% | +95.8% | 345 | 48.41% | 1.153 | 27.72% | 26.34% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=IWM&tf=1D&ref=gh-strat-ibs-reversal) |
| GLD | +69.1% | +206.7% | 290 | 49.66% | 1.318 | 20.58% | 19.33% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=GLD&tf=1D&ref=gh-strat-ibs-reversal) |
| BTC | +77.4% | +41.7% | 216 | 53.24% | 1.136 | 54.21% | 53.11% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgaW4gdGhlIGJvdHRvbSBmaWZ0aCBvZiB0aGUgYmFyLCBzZWxsIG9uZSBpbiB0aGUgdG9wIGZpZnRoLgpzdHJhdGVneSgiSUJTIHJldmVyc2FsIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpybmcgPSBoaWdoIC0gbG93CmlicyA9IHJuZyA-IDAgPyAoY2xvc2UgLSBsb3cpIC8gcm5nIDogMC41CmlmIGlicyA8IDAuMgogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBpYnMgPiAwLjgKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-strat-ibs-reversal) |

Read Dec 26, 01:05 to 01:33 UTC.
BTC's last bar was still open. Stock and GLD bars had closed.
Tester drawdown runs from the closed-trade peak.
Worst fall marks open positions daily.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.
The tester counts margin-call trims as trades, which lowers the win rate.

Hypothetical results.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily, from Sidechair's own market data.
- Taxes are left out.

Source: [ibs-reversal.pine](ibs-reversal.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
