# Turtle 20/10 breakout on USO: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJUdXJ0bGUgMjAvMTAsIFVTTyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKaGggPSB0YS5oaWdoZXN0KGhpZ2gsIDIwKVsxXQpsbCA9IHRhLmxvd2VzdChsb3csIDIwKVsxXQpleGl0TCA9IHRhLmxvd2VzdChsb3csIDEwKVsxXQpleGl0UyA9IHRhLmhpZ2hlc3QoaGlnaCwgMTApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPD0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gaGgpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPj0gMAogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBsbCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGV4aXRMKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuZXhpdCgiRXhpdCBzaG9ydCIsICJTaG9ydCIsIHN0b3AgPSBleGl0UykK&symbol=USO&tf=1D&ref=gh-study-turtle-20-10-breakout-uso)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/turtle-20-10-breakout-uso?ref=gh-study-turtle-20-10-breakout-uso)**: trades, years and limits.

Turtle 20/10 breakout on USO, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 306 trades, 28% won, profit factor 1.19, net +172% against -68% for buy and hold.

## Rules

- Long entry: price trades above the highest high of the previous 20 days. A stop order at that level.
- Short entry: price trades below the lowest low of the previous 20 days. A stop order at that level.
- Long exit: price trades below the lowest low of the previous 10 days. Short exit: above the highest high of the previous 10 days.
- No volatility sizing and no pyramiding: one position, the whole account.

## Results: USO, 1D bars

| Measure | Result |
|---|---|
| Net profit | $172,219 (+172.2%) |
| Final equity | $266,253 |
| Buy and hold return | -67.8% |
| Yearly growth, strategy | +5.1% |
| Yearly growth, buy and hold | -5.5% |
| Trades | 306 |
| Win rate | 28.1% (86 of 306) |
| Profit factor | 1.19 |
| Max drawdown, strategy | $191,707 (56.5%) |
| Max drawdown, buy and hold | 98.2% |
| Average trade | $563 (-0.55%) |
| Average win | $12,277 |
| Average loss | $4,016 |
| Largest win | $110,052 |
| Largest loss | $28,692 |
| Time in the market | 79% |
| Commission paid | $12,875 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for USO, split-adjusted. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [turtle-20-10-breakout-uso.pine](turtle-20-10-breakout-uso.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
