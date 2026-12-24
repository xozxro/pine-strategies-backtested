# 30-minute opening range breakout on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIzMC1taW51dGUgT1JCLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKdmFyIGZsb2F0IG9ySGlnaCA9IG5hCnZhciBmbG9hdCBvckxvdyA9IG5hCnZhciBib29sIHRyYWRlZCA9IGZhbHNlCm1pbnNJbiA9IChob3VyIC0gOSkgKiA2MCArIG1pbnV0ZSAtIDMwCmlmIHNlc3Npb24uaXNmaXJzdGJhcgogICAgb3JIaWdoIDo9IGhpZ2gKICAgIG9yTG93IDo9IGxvdwogICAgdHJhZGVkIDo9IGZhbHNlCmVsc2UgaWYgbWluc0luIDwgMzAKICAgIG9ySGlnaCA6PSBtYXRoLm1heChvckhpZ2gsIGhpZ2gpCiAgICBvckxvdyA6PSBtYXRoLm1pbihvckxvdywgbG93KQpsYXN0QmFyID0gaG91ciA9PSAxNSBhbmQgbWludXRlID49IDU1CmNhblRyYWRlID0gbWluc0luID49IDMwIGFuZCBub3QgbGFzdEJhciBhbmQgbm90IHRyYWRlZCBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCmlmIGNhblRyYWRlIGFuZCBjbG9zZSA-IG9ySGlnaAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQogICAgdHJhZGVkIDo9IHRydWUKaWYgY2FuVHJhZGUgYW5kIGNsb3NlIDwgb3JMb3cKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgdHJhZGVkIDo9IHRydWUKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIlN0b3AgbG9uZyIsICJMb25nIiwgc3RvcCA9IG9yTG93KQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuZXhpdCgiU3RvcCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBvckhpZ2gpCmlmIGxhc3RCYXIKICAgIHN0cmF0ZWd5LmNsb3NlX2FsbCgpCg&symbol=SPY&tf=5m&ref=gh-study-opening-range-breakout-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/opening-range-breakout-spy?ref=gh-study-opening-range-breakout-spy)**: trades, years and limits.

30-minute opening range breakout on SPY, tested Jan 2024 to Dec 2026 on 57,666 5-minute bars: 737 trades, 41% won, profit factor 0.83, net -21% against +46% for buy and hold.

## Rules

- Opening range: the high and low of the first six 5-minute bars of the regular session, 9:30 to 10:00 New York time.
- After 10:00, the first 5-minute close above the range high goes long; the first close below the range low goes short. One trade a day.
- Stop: the opposite side of the opening range.
- Flat at the close of the last 5-minute bar of the day (15:55 to 16:00). No overnight positions.

## Results: SPY, 5m bars

| Measure | Result |
|---|---|
| Net profit | -$21,453 (-21.5%) |
| Final equity | $78,547 |
| Buy and hold return | +45.8% |
| Yearly growth, strategy | -7.9% |
| Yearly growth, buy and hold | +13.6% |
| Trades | 737 |
| Win rate | 41.1% (303 of 737) |
| Profit factor | 0.83 |
| Max drawdown, strategy | $29,888 (29.9%) |
| Max drawdown, buy and hold | 21.1% |
| Average trade | -$29 (-0.03%) |
| Average win | $342 |
| Average loss | $288 |
| Largest win | $2,105 |
| Largest loss | $1,607 |
| Time in the market | 13% |
| Commission paid | $23,440 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a bar's close fills at that close. A stop order fills at its price, or at the open if a bar gaps through it.
- Bars: 5-minute bars for SPY, regular session only, 9:30 to 16:00 New York time. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [opening-range-breakout-spy.pine](opening-range-breakout-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
