# Opening Range Breakout Backtest on ES

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJPcGVuaW5nIHJhbmdlIGJyZWFrb3V0LCBFUyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5maXhlZCwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxLCBtYXJnaW5fbG9uZyA9IDUsIG1hcmdpbl9zaG9ydCA9IDUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24uY2FzaF9wZXJfY29udHJhY3QsIGNvbW1pc3Npb25fdmFsdWUgPSAyLjUsIHNsaXBwYWdlID0gMSkKCnJhbmdlQmFycyA9IGlucHV0LmludCgyLCAiT3BlbmluZyByYW5nZSBiYXJzICgxNSBtaW4gZWFjaCkiLCBtaW52YWwgPSAxLCBtYXh2YWwgPSA0KQp0YXJnZXRSICAgPSBpbnB1dC5mbG9hdCgyLjAsICJUYXJnZXQsIGluIG9wZW5pbmcgcmFuZ2VzIiwgbWludmFsID0gMC41LCBzdGVwID0gMC41KQoKbWlucyAgID0gaG91ciAqIDYwICsgbWludXRlCmluUnRoICA9IG1pbnMgPj0gNTcwIGFuZCBtaW5zIDwgOTYwCmJhck5vICA9IG1hdGguZmxvb3IoKG1pbnMgLSA1NzApIC8gMTUpCm5ld0RheSA9IGRheW9mbW9udGggIT0gZGF5b2Ztb250aFsxXQoKdmFyIGZsb2F0IG9ySGkgPSBuYQp2YXIgZmxvYXQgb3JMbyA9IG5hCnZhciBib29sIGRvbmUgPSBmYWxzZQppZiBuZXdEYXkKICAgIG9ySGkgOj0gbmEKICAgIG9yTG8gOj0gbmEKICAgIGRvbmUgOj0gZmFsc2UKCmlmIGluUnRoIGFuZCBiYXJObyA8IHJhbmdlQmFycwogICAgb3JIaSA6PSBuYShvckhpKSA_IGhpZ2ggOiBtYXRoLm1heChvckhpLCBoaWdoKQogICAgb3JMbyA6PSBuYShvckxvKSA_IGxvdyA6IG1hdGgubWluKG9yTG8sIGxvdykKCnJuZyAgICAgID0gb3JIaSAtIG9yTG8KY2FuVHJhZGUgPSBpblJ0aCBhbmQgYmFyTm8gPj0gcmFuZ2VCYXJzIC0gMSBhbmQgbWlucyA8IDkzMCBhbmQgbm90IG5hKHJuZykKCmlmIGNhblRyYWRlIGFuZCBub3QgZG9uZSBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSBvckhpKQogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBvckxvKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplICE9IDAKICAgIGRvbmUgOj0gdHJ1ZQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMAogICAgc3RyYXRlZ3kuY2FuY2VsKCJTaG9ydCIpCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBvckxvLCBsaW1pdCA9IG9ySGkgKyB0YXJnZXRSICogcm5nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuY2FuY2VsKCJMb25nIikKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgc2hvcnQiLCAiU2hvcnQiLCBzdG9wID0gb3JIaSwgbGltaXQgPSBvckxvIC0gdGFyZ2V0UiAqIHJuZykKaWYgaW5SdGggYW5kIG1pbnMgPj0gOTMwCiAgICBzdHJhdGVneS5jYW5jZWxfYWxsKCkKICAgIHN0cmF0ZWd5LmNsb3NlX2FsbCgpCgpwbG90KGluUnRoIGFuZCBiYXJObyA-PSByYW5nZUJhcnMgPyBvckhpIDogbmEsICJSYW5nZSBoaWdoIiwgY29sb3IgPSBjb2xvci5ncmVlbiwgc3R5bGUgPSBwbG90LnN0eWxlX2xpbmVicikKcGxvdChpblJ0aCBhbmQgYmFyTm8gPj0gcmFuZ2VCYXJzID8gb3JMbyA6IG5hLCAiUmFuZ2UgbG93IiwgY29sb3IgPSBjb2xvci5yZWQsIHN0eWxlID0gcGxvdC5zdHlsZV9saW5lYnIpCg&symbol=ES&tf=15m&ref=gh-study-opening-range-breakout-es-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/opening-range-breakout-es-backtest?ref=gh-study-opening-range-breakout-es-backtest)**: trades, years and limits.

A 30 minute opening range breakout on ES, Oct 19 to Dec 16, 2026: 40 trades, 43% winners, +0.01 average R, 9.5% max drawdown after costs. Average R stayed small after costs. Buy and hold returned -8.6% over the window. Hypothetical results.

## Rules

- The range is the high and low of the first two 15 minute bars after the 9:30 Eastern open.
- A buy stop sits at the range high and a sell stop at the range low. The first one hit opens the trade, the other is cancelled.
- The stop is the other side of the range. The target is two ranges from the break.
- One trade a day. Anything still open is closed at the 15:45 bar's open.

## Results: ES, 15m bars

| Measure | Result |
|---|---|
| Trades | 40 |
| Win rate | 43% |
| Avg R | +0.015 |
| Profit factor | 1.46 |
| Net | +15.0% |
| Max drawdown | 9.5% |
| Buy and hold | -8.6% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- $2.50 commission per contract on each side and 1 tick (0.25 points, $12.50) of slippage on each fill, 1 contract.

Source: [opening-range-breakout-es-backtest.pine](opening-range-breakout-es-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
