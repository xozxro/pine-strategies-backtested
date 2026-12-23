# Liquidity sweep reversal

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZhZGUgYSBzd2VlcCBvZiB0aGUgMjAtYmFyIGhpZ2ggb3IgbG93LiBTdG9wIGF0IHRoZSBzd2VlcCB0aXAsIDJSIHRhcmdldC4Kc3RyYXRlZ3koIkxpcXVpZGl0eSBzd2VlcCByZXZlcnNhbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKbG8gPSB0YS5sb3dlc3QobG93LCAyMClbMV0KaGkgPSB0YS5oaWdoZXN0KGhpZ2gsIDIwKVsxXQpwbG90KGxvLCBjb2xvciA9IGNvbG9yLnJlZCkKcGxvdChoaSwgY29sb3IgPSBjb2xvci5ncmVlbikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBsb3cgPCBsbyBhbmQgY2xvc2UgPiBsbwogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQogICAgc3RyYXRlZ3kuZXhpdCgiWEwiLCAiTG9uZyIsIHN0b3AgPSBsb3csIGxpbWl0ID0gY2xvc2UgKyAyICogKGNsb3NlIC0gbG93KSkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBoaWdoID4gaGkgYW5kIGNsb3NlIDwgaGkKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgc3RyYXRlZ3kuZXhpdCgiWFMiLCAiU2hvcnQiLCBzdG9wID0gaGlnaCwgbGltaXQgPSBjbG9zZSAtIDIgKiAoaGlnaCAtIGNsb3NlKSkK&symbol=SPY&tf=1D&ref=gh-strat-liquidity-sweep)**: no account needed.

## Rules (our version)

- Watch the 20-bar high and low.
- Price pokes past one, then closes back inside.
- Trade against the poke.
- Stop at its tip, target 2 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −42.4% |
| Buy and hold | +224.1% |
| Closed trades | 345 |
| Win rate | 22.90% |
| Profit factor | 0.684 |
| Max drawdown | 47.94% |

Read Dec 23, 19:21 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [liquidity-sweep.pine](liquidity-sweep.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
