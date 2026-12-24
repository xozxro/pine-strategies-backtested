# 50-day breakout with a chandelier exit on XLE: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJDaGFuZGVsaWVyIGJyZWFrb3V0LCBYTEUiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCmJyZWFrb3V0ID0gdGEuaGlnaGVzdChoaWdoLCA1MClbMV0KY2hhbmRlbGllciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjIpIC0gMyAqIHRhLmF0cigyMikKaWYgY2xvc2UgPiBicmVha291dCBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA8IGNoYW5kZWxpZXIKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=XLE&tf=1D&ref=gh-study-chandelier-trend-breakout-xle)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/chandelier-trend-breakout-xle?ref=gh-study-chandelier-trend-breakout-xle)**: trades, years and limits.

50-day breakout with a chandelier exit on XLE, tested Jan 2007 to Dec 2026 on 5,012 daily bars: 51 trades, 41% won, profit factor 1.31, net +42% against +109% for buy and hold.

## Rules

- Entry: the close is above the highest high of the previous 50 days. Buy at the next day's open.
- Exit: the close falls below the highest high of the last 22 days minus 3 times the 22-day average true range (the chandelier stop). Sell at the next day's open.
- Long only. One position, the whole account.

## Results: XLE, 1D bars

| Measure | Result |
|---|---|
| Net profit | $42,123 (+42.1%) |
| Final equity | $142,123 |
| Buy and hold return | +109.0% |
| Yearly growth, strategy | +1.8% |
| Yearly growth, buy and hold | +3.8% |
| Trades | 51 |
| Win rate | 41.2% (21 of 51) |
| Profit factor | 1.31 |
| Max drawdown, strategy | $44,103 (33.2%) |
| Max drawdown, buy and hold | 75.9% |
| Average trade | $826 (+1.03%) |
| Average win | $8,540 |
| Average loss | $4,574 |
| Largest win | $31,266 |
| Largest loss | $10,787 |
| Time in the market | 28% |
| Commission paid | $2,129 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for XLE, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [chandelier-trend-breakout-xle.pine](chandelier-trend-breakout-xle.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
