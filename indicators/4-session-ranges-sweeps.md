# Session Ranges with Sweep Stats (Asia, London, New York)

This indicator draws the Asia, London and New York session ranges and tracks what happens to each session's high and low afterwards. Were they taken, and did the bar that took them close back inside (a sweep)?

WHAT IT SHOWS
- A box for each session as it forms (colors and times are inputs).
- After a session ends, its high and low extend as dashed lines until price trades through them.
- A small "x" where a level was taken but the bar closed back on the original side.
- A table per session: sessions completed, how often the high and the low were later taken, how often that take was a sweep, and which levels from the last session are still untouched (H / L).

HOW IT WORKS
Sessions are read in the time zone you choose. The default is New York time: Asia 20:00-03:00, London 03:00-08:30, New York 09:30-16:00. While a session is active its high and low are tracked. When it ends, both levels become open. The first bar whose high goes above the open high, or whose low goes below the open low, takes that level. If the same bar closes back below the high (or above the low), it counts as a sweep. A level stops being tracked when it is taken or when the same session starts again.

HOW TO USE IT
- Use it on intraday charts. FX, futures and crypto show all three sessions. US stocks with extended hours show the parts of each session that have bars.
- The "taken" rates show how often prior session extremes get run on this market. The sweep rates show how often those runs reverse on the same bar.
- The last column lists levels that are still open right now.

WHY IT IS DIFFERENT
It combines session boxes, liquidity levels and a measured sweep rate in one script. The common idea that session highs and lows get swept can be checked against the chart's own history instead of taken on faith.

LIMITATIONS
- Stats cover only the bars loaded on the chart and describe past behaviour.
- A sweep is defined on one bar's close, so the timeframe changes the count: higher timeframes turn more sweeps into clean breaks, lower ones the reverse.
- Sessions with no bars, such as Asia on a regular-hours stock chart, are not counted.
