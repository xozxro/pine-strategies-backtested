# Turtle 55/20 breakout on GLD: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJ0bGUgNTUvMjAsIEdMRCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKaGggPSB0YS5oaWdoZXN0KGhpZ2gsIDU1KVsxXQpsbCA9IHRhLmxvd2VzdChsb3csIDU1KVsxXQpleGl0TCA9IHRhLmxvd2VzdChsb3csIDIwKVsxXQpleGl0UyA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPD0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gaGgpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPj0gMAogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBsbCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGV4aXRMKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBleGl0UykK&symbol=GLD&tf=1D&ref=gh-study-turtle-55-20-breakout-gld)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/turtle-55-20-breakout-gld?ref=gh-study-turtle-55-20-breakout-gld)**: trades, years and limits.

Turtle 55/20 breakout on GLD, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 173 trades, 33% won, profit factor 1.24, net +42% against +427% for buy and hold.

## Rules

- Long entry: price trades above the highest high of the previous 55 days. A stop order at that level.
- Short entry: price trades below the lowest low of the previous 55 days. A stop order at that level.
- Long exit: price trades below the lowest low of the previous 20 days. Short exit: above the highest high of the previous 20 days.
- No volatility sizing and no pyramiding: one position, the whole account.

## Results: GLD, 1D bars

| Measure | Result |
|---|---|
| Net profit | $42,443 (+42.4%) |
| Final equity | $156,266 |
| Buy and hold return | +427.0% |
| Yearly growth, strategy | +1.8% |
| Yearly growth, buy and hold | +8.7% |
| Trades | 173 |
| Win rate | 32.9% (57 of 173) |
| Profit factor | 1.24 |
| Max drawdown, strategy | $33,604 (29.9%) |
| Max drawdown, buy and hold | 45.5% |
| Average trade | $245 (-0.41%) |
| Average win | $3,884 |
| Average loss | $1,543 |
| Largest win | $33,753 |
| Largest loss | $9,476 |
| Time in the market | 67% |
| Commission paid | $5,046 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for GLD, split-adjusted. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [turtle-55-20-breakout-gld.pine](turtle-55-20-breakout-gld.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
