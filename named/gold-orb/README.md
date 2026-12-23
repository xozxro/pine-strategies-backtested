# Weekly opening range breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZpcnN0IGNsb3NlIG91dHNpZGUgdGhlIHdlZWsncyBmaXJzdCBkYWlseSBiYXIuIFN0b3AgYXQgdGhlIG90aGVyIHNpZGUsIDJSIHRhcmdldCwgZmxhdCBvbiBGcmlkYXkuCnN0cmF0ZWd5KCJXZWVrbHkgb3BlbmluZyByYW5nZSBicmVha291dCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKbmV3V2VlayA9IHRhLmNoYW5nZSh0aW1lKCJXIikpICE9IDAKdmFyIGZsb2F0IG9ySCA9IG5hCnZhciBmbG9hdCBvckwgPSBuYQp2YXIgYm9vbCBkb25lID0gZmFsc2UKaWYgbmV3V2VlawogICAgb3JIIDo9IGhpZ2gKICAgIG9yTCA6PSBsb3cKICAgIGRvbmUgOj0gZmFsc2UKbGFzdCA9IGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CmlmIG5vdCBuZXdXZWVrIGFuZCBub3QgZG9uZSBhbmQgbm90IGxhc3QgYW5kIGNsb3NlID4gb3JICiAgICBkb25lIDo9IHRydWUKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIHN0cmF0ZWd5LmV4aXQoIlhMIiwgIkxvbmciLCBzdG9wID0gb3JMLCBsaW1pdCA9IGNsb3NlICsgMiAqIChjbG9zZSAtIG9yTCkpCmlmIG5vdCBuZXdXZWVrIGFuZCBub3QgZG9uZSBhbmQgbm90IGxhc3QgYW5kIGNsb3NlIDwgb3JMCiAgICBkb25lIDo9IHRydWUKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgc3RyYXRlZ3kuZXhpdCgiWFMiLCAiU2hvcnQiLCBzdG9wID0gb3JILCBsaW1pdCA9IGNsb3NlIC0gMiAqIChvckggLSBjbG9zZSkpCmlmIGxhc3QKICAgIHN0cmF0ZWd5LmNsb3NlX2FsbCgpCg&symbol=GLD&tf=1D&ref=gh-strat-gold-orb)**: no account needed.

## Rules (our version)

- Mark the high and low of the week's first day.
- Trade the first close outside that range.
- Stop at the other side, target 2 times the risk.
- Close whatever is open on Friday.
- Orders fill at the next bar.

The original idea uses the first 15-minute bar of a day. On daily bars, the week plays the day.

## Tested on GLD, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −32.2% |
| Buy and hold | +203.8% |
| Closed trades | 607 |
| Win rate | 30.81% |
| Profit factor | 0.837 |
| Max drawdown | 49.14% |

Read Dec 23, 19:19 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [gold-orb.pine](gold-orb.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
