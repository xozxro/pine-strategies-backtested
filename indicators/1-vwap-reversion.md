# VWAP Deviation Bands with Reversion Stats

This indicator plots an anchored VWAP with three standard-deviation bands. It also measures, on your own chart, how often price comes back to VWAP after closing outside a band, before the period ends.

WHAT IT SHOWS
- VWAP that resets each day, week or month (your choice).
- Three bands at 1, 2 and 3 volume-weighted standard deviations (editable).
- A table with, for each band: how many times a bar closed beyond it, how many of those excursions came back to VWAP in the same period, and the rate.

HOW IT WORKS
VWAP and its deviation come from running sums of price x volume and price^2 x volume that restart at the start of each anchor period. An excursion starts when a bar closes above the upper band or below the lower band. It counts as reverted if a later bar in the same period trades back to VWAP: the low reaches VWAP after an upside excursion, or the high reaches it after a downside one. Excursions still open when the period ends are not counted as reverted. Each band is tracked separately, so one move can count for band 1 and band 2.

HOW TO USE IT
- Use it on intraday charts with real volume. On symbols without volume every bar gets equal weight.
- Read the table before trading a band touch. A high reversion rate on this symbol and timeframe means fades toward VWAP have worked here. A low rate means moves beyond the band tended to keep going.
- Alerts are included for a close crossing above band 2, below band 2, and across VWAP.

WHY IT IS DIFFERENT
Most VWAP band scripts only draw the bands. This one also keeps score of what price did after leaving them, so the bands come with their own history on the exact chart you are looking at.

LIMITATIONS
- The stats only cover the bars loaded on your chart, so they change with timeframe and history length. They describe the past, not a forecast.
- Early in each period the bands are narrow and based on few bars.
- No repainting: everything is computed on closed bars, except that the live bar updates as it forms, like any VWAP.
