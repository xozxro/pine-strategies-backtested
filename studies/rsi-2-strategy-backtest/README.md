# RSI(2) Strategy Backtest on SPY

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJSU0koMikgcHVsbGJhY2siLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBtYXJnaW5fbG9uZyA9IDUwLCBtYXJnaW5fc2hvcnQgPSA1MCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMSwgc2xpcHBhZ2UgPSAxKQoKcnNpTGVuICAgPSBpbnB1dC5pbnQoMiwgIlJTSSBsZW5ndGgiLCBtaW52YWwgPSAyKQpidXlCZWxvdyA9IGlucHV0LmZsb2F0KDEwLCAiQnV5IHdoZW4gUlNJIGlzIGJlbG93IiwgbWludmFsID0gMSwgbWF4dmFsID0gNTApCnRyZW5kTGVuID0gaW5wdXQuaW50KDIwMCwgIlRyZW5kIFNNQSBsZW5ndGgsIDAgZm9yIG5vbmUiLCBtaW52YWwgPSAwKQpleGl0TGVuICA9IGlucHV0LmludCg1LCAiRXhpdCBTTUEgbGVuZ3RoIiwgbWludmFsID0gMikKCnJzaSAgICA9IHRhLnJzaShjbG9zZSwgcnNpTGVuKQp0cmVuZCAgPSB0YS5zbWEoY2xvc2UsIG1hdGgubWF4KHRyZW5kTGVuLCAyKSkKZXhpdE1hID0gdGEuc21hKGNsb3NlLCBleGl0TGVuKQoKaWYgKHRyZW5kTGVuID09IDAgb3IgY2xvc2UgPiB0cmVuZCkgYW5kIHJzaSA8IGJ1eUJlbG93CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlID4gZXhpdE1hCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCgpwbG90KHRyZW5kTGVuID4gMCA_IHRyZW5kIDogbmEsICJUcmVuZCBTTUEiLCBjb2xvciA9IGNvbG9yLm9yYW5nZSkKcGxvdChleGl0TWEsICJFeGl0IFNNQSIsIGNvbG9yID0gY29sb3IudGVhbCkK&symbol=SPY&tf=1D&ref=gh-study-rsi-2-strategy-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/rsi-2-strategy-backtest?ref=gh-study-rsi-2-strategy-backtest)**: trades, years and limits.

RSI(2) on SPY, bought below 10 above the 200 day average, Dec 2016 to Dec 2026: 82 trades, 74% winners, +0.15 average R, 14.4% max drawdown after costs. Average R stayed clearly positive after costs. Buy and hold returned +209.1% over the window. Hypothetical results.

## Rules

- Go long at the next open when the 2 bar RSI closes below 10 and the close is above the 200 day average.
- Sell at the next open after a close above the 5 day average.
- Long only, one position, all of the account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Trades | 82 |
| Win rate | 74% |
| Avg R | +0.146 |
| Profit factor | 1.80 |
| Net | +32.3% |
| Max drawdown | 14.4% |
| Buy and hold | +209.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 0.01% commission on each side and 1 tick (0.01) of slippage on each fill, 100% of equity per trade.

Source: [rsi-2-strategy-backtest.pine](rsi-2-strategy-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
