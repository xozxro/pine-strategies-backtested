# Donchian 20/10 breakout on five markets

Long only, daily bars, stop orders at the 20-day high and 10-day low.  
It made money on all five markets. None lost.  
It lost to buy and hold on four: SPY, QQQ, ES and gold.  
BTC was the one win: +175.9% against +38.7% for holding.

Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApWzFdCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=SPY&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets)**: no account needed.  
**[See all the backtests](https://sidechair.trading/backtests/matrix?ref=gh-study-donchian-20-10-breakout-five-markets)**

## Rules

- Buy when price trades above the highest high of the previous 20 days.
- Sell when price trades below the lowest low of the previous 10 days.
- Both are stop orders. Long only, one position.

## Results: five markets, daily bars

| Market | Window | Bars | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it | Full report |
|---|---|---|---|---|---|---|---|---|---|---|
| SPY | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +83.3% | +207.8% | 59 | 54.2% | 2.42 | 7.6% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApWzFdCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=SPY&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-spy?ref=gh-study-donchian-20-10-breakout-five-markets) |
| QQQ | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +149.9% | +430.5% | 61 | 52.5% | 2.30 | 19.2% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgUVFRIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApWzFdCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=QQQ&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-qqq?ref=gh-study-donchian-20-10-breakout-five-markets) |
| ES | Dec 20, 2016 to Dec 16, 2026 | 2,514 | +72.0% | +211.5% | 63 | 54.0% | 2.19 | 8.4% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgRVMiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCnVwcGVyID0gdGEuaGlnaGVzdChoaWdoLCAyMClbMV0KbG93ZXIgPSB0YS5sb3dlc3QobG93LCAxMClbMV0KaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSB1cHBlcikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGxvd2VyKQo&symbol=ES&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-es?ref=gh-study-donchian-20-10-breakout-five-markets) |
| GC | Dec 20, 2016 to Dec 16, 2026 | 2,512 | +46.4% | +222.6% | 53 | 43.4% | 1.61 | 17.0% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgR0MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCnVwcGVyID0gdGEuaGlnaGVzdChoaWdoLCAyMClbMV0KbG93ZXIgPSB0YS5sb3dlc3QobG93LCAxMClbMV0KaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSB1cHBlcikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IGxvd2VyKQo&symbol=GC&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-gc?ref=gh-study-donchian-20-10-breakout-five-markets) |
| BTC | Jun 27, 2021 to Dec 17, 2026 | 2,000 | +175.9% | +38.7% | 42 | 38.1% | 1.83 | 36.2% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb25jaGlhbiAyMC8xMCwgQlRDIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp1cHBlciA9IHRhLmhpZ2hlc3QoaGlnaCwgMjApWzFdCmxvd2VyID0gdGEubG93ZXN0KGxvdywgMTApWzFdCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nLCBzdG9wID0gdXBwZXIpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBsb3dlcikK&symbol=BTC&tf=1D&ref=gh-study-donchian-20-10-breakout-five-markets) | [Report](https://sidechair.trading/backtests/matrix/donchian-20-10-breakout-btc?ref=gh-study-donchian-20-10-breakout-five-markets) |

ES is E-mini S&P 500 futures. GC is COMEX gold futures.

## Same family in this repo

- [Turtle 20/10 on USO](../turtle-20-10-breakout-uso) uses the same channel, but trades short too.
- [Turtle 20/10 on SPY](../../strategies/09-turtle-20-10.pine) buys a daily close and adds a 2 ATR stop.

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick against you on every fill.
- ES and GC use continuous prices, with no contract multiplier, margin or roll cost.
- Max drawdown runs from the closed-trade peak. Open profit given back isn't counted.
- Taxes are left out.

Source: [donchian-20-10-breakout-five-markets.pine](donchian-20-10-breakout-five-markets.pine) is the SPY script. QQQ, ES, GC and BTC run it under their own title.
[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
