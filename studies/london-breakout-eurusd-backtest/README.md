# London Breakout Backtest on EURUSD

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJMb25kb24gYnJlYWtvdXQsIEVVUlVTRCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LmZpeGVkLCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMDAwLCBtYXJnaW5fbG9uZyA9IDUsIG1hcmdpbl9zaG9ydCA9IDUsIHNsaXBwYWdlID0gMTApCgp0YXJnZXRSID0gaW5wdXQuZmxvYXQoMS4wLCAiVGFyZ2V0LCBpbiBBc2lhbiByYW5nZXMiLCBtaW52YWwgPSAwLjUsIHN0ZXAgPSAwLjUpCmVuZEhvdXIgPSBpbnB1dC5pbnQoMTYsICJDbG9zZSBvcGVuIHRyYWRlcyBhdCAoTG9uZG9uIGhvdXIpIiwgbWludmFsID0gOSwgbWF4dmFsID0gMjApCgpuZXdEYXkgPSBkYXlvZm1vbnRoICE9IGRheW9mbW9udGhbMV0KdmFyIGZsb2F0IGFzSGkgPSBuYQp2YXIgZmxvYXQgYXNMbyA9IG5hCnZhciBib29sIGRvbmUgPSBmYWxzZQppZiBuZXdEYXkKICAgIGFzSGkgOj0gbmEKICAgIGFzTG8gOj0gbmEKICAgIGRvbmUgOj0gZmFsc2UKCi8vIEFzaWFuIHJhbmdlOiB0aGUgTG9uZG9uLXRpbWUgaG91cnMgMCB0byA3LiBPcmRlcnMgcmVzdCBmcm9tIHRoZSAwNzowMCBiYXIncyBjbG9zZSB1bnRpbCAxMTowMC4KaWYgaG91ciA8IDcKICAgIGFzSGkgOj0gbmEoYXNIaSkgPyBoaWdoIDogbWF0aC5tYXgoYXNIaSwgaGlnaCkKICAgIGFzTG8gOj0gbmEoYXNMbykgPyBsb3cgOiBtYXRoLm1pbihhc0xvLCBsb3cpCmlmIGhvdXIgPT0gNwogICAgYXNIaSA6PSBtYXRoLm1heChhc0hpLCBoaWdoKQogICAgYXNMbyA6PSBtYXRoLm1pbihhc0xvLCBsb3cpCgpybmcgICAgICA9IGFzSGkgLSBhc0xvCmNhblRyYWRlID0gaG91ciA-PSA3IGFuZCBob3VyIDwgMTEgYW5kIGRheW9md2VlayA-PSBkYXlvZndlZWsubW9uZGF5IGFuZCBkYXlvZndlZWsgPD0gZGF5b2Z3ZWVrLmZyaWRheSBhbmQgbm90IG5hKHJuZykgYW5kIHJuZyA-IDAKCmlmIGNhblRyYWRlIGFuZCBub3QgZG9uZSBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSBhc0hpKQogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQsIHN0b3AgPSBhc0xvKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplICE9IDAKICAgIGRvbmUgOj0gdHJ1ZQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMAogICAgc3RyYXRlZ3kuY2FuY2VsKCJTaG9ydCIpCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IGxvbmciLCAiTG9uZyIsIHN0b3AgPSBhc0xvLCBsaW1pdCA9IGFzSGkgKyB0YXJnZXRSICogcm5nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplIDwgMAogICAgc3RyYXRlZ3kuY2FuY2VsKCJMb25nIikKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgc2hvcnQiLCAiU2hvcnQiLCBzdG9wID0gYXNIaSwgbGltaXQgPSBhc0xvIC0gdGFyZ2V0UiAqIHJuZykKaWYgaG91ciA-PSBlbmRIb3VyCiAgICBzdHJhdGVneS5jYW5jZWxfYWxsKCkKICAgIHN0cmF0ZWd5LmNsb3NlX2FsbCgpCgpwbG90KGhvdXIgPj0gOCBhbmQgaG91ciA8IGVuZEhvdXIgPyBhc0hpIDogbmEsICJBc2lhbiBoaWdoIiwgY29sb3IgPSBjb2xvci5ncmVlbiwgc3R5bGUgPSBwbG90LnN0eWxlX2xpbmVicikKcGxvdChob3VyID49IDggYW5kIGhvdXIgPCBlbmRIb3VyID8gYXNMbyA6IG5hLCAiQXNpYW4gbG93IiwgY29sb3IgPSBjb2xvci5yZWQsIHN0eWxlID0gcGxvdC5zdHlsZV9saW5lYnIpCg&symbol=EURUSD&tf=1h&ref=gh-study-london-breakout-eurusd-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/london-breakout-eurusd-backtest?ref=gh-study-london-breakout-eurusd-backtest)**: trades, years and limits.

The London breakout on EURUSD hourly bars, Dec 2025 to Dec 2026: 255 trades, 52% winners, +0.01 average R, 3.0% max drawdown after costs. Average R stayed small after costs. Buy and hold returned -9.1% over the window. Hypothetical results.

## Rules

- The Asian range is the high and low from midnight to 08:00 London time.
- From 08:00 to 11:00, a buy stop rests at the range high and a sell stop at the range low. The first one hit opens the trade.
- The stop is the other side of the range. The target is one range from the break.
- One trade a day, weekdays only. Anything open is closed at 16:00 London time.

## Results: EURUSD, 1h bars

| Measure | Result |
|---|---|
| Trades | 255 |
| Win rate | 52% |
| Avg R | +0.006 |
| Profit factor | 1.06 |
| Net | +1.5% |
| Max drawdown | 3.0% |
| Buy and hold | -9.1% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- 1 pip (10 ticks) of slippage on each fill as the spread and slippage allowance, no commission, 10,000 units (0.1 lot).

Source: [london-breakout-eurusd-backtest.pine](london-breakout-eurusd-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
