# Skip the weekend on SPY, QQQ and IWM

Buy the week's first close. Sell Friday's close. Sit out the weekend.  
It made money on all three and trailed buy and hold on all three.  
It still trailed with costs set to zero.  
Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=SPY&tf=1D&ref=gh-strat-skip-the-weekend)**: no account needed.

## Published result

[French (1980)](https://econbiz.de/Record/stock-returns-and-the-weekend-effect-french-kenneth/10002164190) is the classic study of weak weekend and Monday returns.
In 1999 [Peter Fortune at the Boston Fed](https://www.bostonfed.org/-/media/Documents/neer/neer599a.pdf) found the gap between weekend and weekday drift had gone for large caps after 1987, and shrunk but stayed for small caps.

Here, from 2016 to 2026, sitting out weekends didn't help on large caps (SPY) or small caps (IWM).
This rule is a trading test, not a rerun of either study.

## Rules

- Buy at the first close of the week, usually Monday.
- Sell at Friday's close.
- If Friday is a market holiday, the position stays in until the next Friday.
- Long only, one position.

## Results: daily bars, Dec 28, 2016 to Dec 24, 2026

| Market | Return | Return with no costs | Buy and hold | Closed trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +86.2% | +131.0% | +226.7% | 504 | 58.13% | 1.162 | 20.03% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=SPY&tf=1D&ref=gh-strat-skip-the-weekend) |
| QQQ | +161.1% | +227.6% | +462.4% | 504 | 57.14% | 1.171 | 30.11% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBRUVEiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=QQQ&tf=1D&ref=gh-strat-skip-the-weekend) |
| IWM | +18.9% | +51.8% | +95.8% | 504 | 50.99% | 1.034 | 27.01% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTa2lwIHRoZSB3ZWVrZW5kLCBJV00iLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSwgcHJvY2Vzc19vcmRlcnNfb25fY2xvc2UgPSB0cnVlKQovLyBCdXkgdGhlIHdlZWsncyBmaXJzdCBjbG9zZSBhbmQgc2VsbCBGcmlkYXkncyBjbG9zZSwgc28gbm8gbW9uZXkgaXMgaW4gdGhlIG1hcmtldCBvdmVyIGEgbm9ybWFsIHdlZWtlbmQuCi8vIEEgd2VlayB3aG9zZSBGcmlkYXkgaXMgYSBtYXJrZXQgaG9saWRheSBzdGF5cyBpbiB1bnRpbCB0aGUgbmV4dCBGcmlkYXkuCmlmIGRheW9md2VlayA9PSBkYXlvZndlZWsuZnJpZGF5CiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCmVsc2UgaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCg&symbol=IWM&tf=1D&ref=gh-strat-skip-the-weekend) |

Returns include the last week's trade, still open and marked at the Dec 24 close. Win rate, profit factor, drawdown and trades are with costs.

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. Buy and hold is fully invested.
- Commission: 0.02% of trade value on each side. The no-cost column sets it and slippage to zero.
- Slippage: 1 tick against you on every fill.
- Orders fill at the close of the signal bar.
- Max drawdown runs from the closed-trade peak. Open profit given back isn't counted.
- Cash earns nothing over the weekend. Taxes are left out.

Source: [skip-the-weekend-spy-qqq-iwm.pine](skip-the-weekend-spy-qqq-iwm.pine) is the SPY script; the QQQ and IWM links differ only in the title. Read Dec 26, 2026.

[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
