# Fear & Greed daily log (CNN Fear & Greed + VIX)

A plain daily record of two market mood gauges, the **CNN Fear & Greed Index** and the **Cboe Volatility Index (VIX)**, with a simple risk-discipline rule for each day.

It is a **daily log, not advice**. Nothing here says where any price will go next, and nothing here is a trading signal.

## Data

[`data/daily.csv`](data/daily.csv), one row per US trading day, oldest first:

| column | meaning |
|---|---|
| `date` | US trading day the readings refer to (YYYY-MM-DD) |
| `fear_greed` | CNN Fear & Greed Index at that day's close (0-100). Blank where no free historical value was available |
| `fg_label` | Extreme Fear (0-24), Fear (25-44), Neutral (45-55), Greed (56-75), Extreme Greed (76-100) |
| `vix` | Cboe VIX daily close |
| `vix_band` | Descriptive band only, not a forecast: `calm` (below 15), `unsettled` (15 to 25), `strong fear` (25 and above) |
| `rule_of_the_day` | A general risk-discipline reminder chosen from the two bands (lot size, daily stop, no chasing). Not a recommendation to buy or sell anything |

A new row is added every weekday morning (Europe) after the US close. History before 14 December 2026 was back-filled: VIX from the Cboe daily history file; Fear & Greed only on the days where a free historical reading was available, so most older rows have that column blank.

## Sources and attribution

- **Fear & Greed Index**: CNN Business, <https://edition.cnn.com/markets/fear-and-greed> (read via the public page at feargreedmeter.com). Fear & Greed Index is a CNN product; this repository is not affiliated with CNN.
- **VIX**: Cboe Global Markets, daily history file <https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv>. VIX is a trademark of Cboe Exchange, Inc.; this repository is not affiliated with Cboe.

The index values belong to their publishers. This log only records the published daily figures.

## Why

Most rule-breaking in trading happens on emotional days: an oversized lot to "catch the bottom", a stop moved "just this once". The log puts the day's mood next to one boring rule. How the rules are chosen, and how to turn them into a daily loss limit: <https://spectarfx.com/fear-and-greed-daily-loss-limit?utm_source=github>

## Licence

The data in `data/` is published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**, see [LICENSE](LICENSE). Please credit "Spectar FX fear-greed-daily-log" and the original publishers (CNN, Cboe).

## Disclaimer

Not financial advice. Trading involves risk. Past index readings say nothing reliable about future prices.

Maintained by Spectar FX, <https://spectarfx.com/?utm_source=github>
