# Opening Range Breakout Follow-Through Stats

This indicator marks the opening range of each session and keeps a running scorecard of what happened after the first breakout: how often it reached 1x and 2x the range, and how often price closed back inside before getting there.

WHAT IT SHOWS
- Opening range high, low and midpoint once the range window is complete (default: the first 15 minutes of a 09:30-16:00 New York session).
- Target lines at 1x and 2x the range width beyond each side (editable).
- A triangle on the bar of the first close outside the range each session.
- A table: sessions counted, first breakouts up vs down, how many reached target 1 and target 2, how many closed back inside the range first, and the current range width in price and percent.

HOW IT WORKS
The session and its time zone are inputs, so it works for stock, futures and FX sessions. During the first N minutes the high and low are tracked. After that, the first bar that closes above the high or below the low sets the session's direction. From then on each bar is checked for target 1 and target 2 being touched in that direction, and for a close back inside the range before target 1 was reached. Only the first breakout of each session is scored.

HOW TO USE IT
- Use a chart timeframe at or below the opening range length. For a 15-minute range, use 1, 3, 5 or 15 minutes. The table warns you if the timeframe is too high.
- Compare "Reached target 1" with "Closed back inside first" to see whether breakouts on this symbol tend to run or fail.
- Alerts are included for the first close above and below the range.

WHY IT IS DIFFERENT
Instead of only drawing the range, it measures follow-through on the symbol and session you trade, with the same rules every day. That shows whether range breaks have been worth taking here.

LIMITATIONS
- Stats come from the bars loaded on your chart and describe past behaviour only.
- Target touches use bar highs and lows, so on higher timeframes the order of events inside one bar is unknown.
- Half days and sessions with missing bars are counted like normal sessions.
