# Golden Cross Backtest on SPY

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJHb2xkZW4gY3Jvc3MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMSwgc2xpcHBhZ2UgPSAxKQoKZmFzdExlbiA9IGlucHV0LmludCg1MCwgIkZhc3QgU01BIiwgbWludmFsID0gMikKc2xvd0xlbiA9IGlucHV0LmludCgyMDAsICJTbG93IFNNQSIsIG1pbnZhbCA9IDMpCgpmYXN0ID0gdGEuc21hKGNsb3NlLCBmYXN0TGVuKQpzbG93ID0gdGEuc21hKGNsb3NlLCBzbG93TGVuKQoKaWYgdGEuY3Jvc3NvdmVyKGZhc3QsIHNsb3cpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoZmFzdCwgc2xvdykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikKCnBsb3QoZmFzdCwgIkZhc3QgU01BIiwgY29sb3IgPSBjb2xvci50ZWFsKQpwbG90KHNsb3csICJTbG93IFNNQSIsIGNvbG9yID0gY29sb3Iub3JhbmdlLCBsaW5ld2lkdGggPSAyKQo&symbol=SPY&tf=1D&ref=gh-study-golden-cross-spy-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/golden-cross-spy-backtest?ref=gh-study-golden-cross-spy-backtest)**: trades, years and limits.

The 50 over 200 day golden cross on SPY, Dec 2016 to Dec 2026: 3 trades, 67% winners, +4.75 average R, 23.7% max drawdown after costs. Too few trades to call it an edge. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- Buy at the next open after the 50 day average crosses above the 200 day average.
- Sell at the next open after it crosses back below.
- Long only, all of the account, no stop.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 3 |
| Win rate | 67% |
| Avg R | +4.747 |
| Profit factor | 7.59 |
| Net | +58.8% |
| Max drawdown | 23.7% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [golden-cross-spy-backtest.pine](golden-cross-spy-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
