# TD DeMark Pine Scripts

**LZH4** tracks regular Countdowns and Combos separately. Each completed Setup 9 starts its own regular Countdown. With Combo overlap enabled, a new setup in the same direction lets an older Combo that has printed **C10** continue towards **C13**.

## Which file to use

Both Pine Script v6 files appear as **LZH4** on the chart. Load only the file for your platform. Using the TradingView file in Vela can cause a qualifying C13 to disappear during a live candle.

| Platform | Pine source | Installation |
| --- | --- | --- |
| LuxAlgo Vela | [TD_3.pine](TD_3.pine) | [Install in Vela](#check-the-indicator-in-luxalgo-vela) |
| TradingView | [TD_3_TradingView.pine](TD_3_TradingView.pine) | [Install in TradingView](#tradingview-installation) |

## Shared rules and platform differences

Given the same candles and inputs, both scripts must produce the same Setup counts, regular and aggressive Countdowns, Combo counts, Buy/Sell signals and TDST levels. They share the rules for qualification, overlap, cancellation, expiry and [TDST confirmation, placement and termination](#tdst-support-and-resistance). Different price feeds can still produce [different counts](CHANGELOG.md#spy-daily-comparison).

| Implementation | LuxAlgo Vela | TradingView |
| --- | --- | --- |
| TDST display | Nine separate `plotchar()` calls draw the optional preceding close and Setup bars 1–8. | One `plotchar()` at `offset=-9` and a temporary dashed `line.new()` keep the script within the [64-plot limit](CHANGELOG.md#tradingview-plot-limit). |
| Live candle refresh | Restores the previous candle's Countdown and Combo state on every update and replaces provisional labels. | Relies on Pine's native rollback to restore state and drawings before each update. |
| Calculation time | Keeps explicit snapshots so repeated updates cannot advance the same sequence twice. | Version 7 reuses event arrays, skips inactive sides, passes prices directly and scans for stacked markers only when multiple Countdown events occur. It retains full chart history. |

**Why keep both files?** In a [live Vela comparison](CHANGELOG.md#live-c13-comparison-in-vela), the two engines agreed on the checked counts across 5,000 closed candles. On the open candle, the TradingView implementation lost qualifying Buy and Sell C13 events in Vela. The Vela implementation kept them visible and updated their prices.

**Maintenance rule.** Apply any trading rule change to both files in the same task. Preserve the three differences above and check [live candle behaviour](#live-candles) whenever state handling changes. Follow [AGENTS.md](AGENTS.md) for testing and synchronisation.

## Latest changes

**26 December 2026** — Both scripts keep TDST lines visible through failed breaks and stop extending them after a [three-stage breakout](#when-the-line-ends). See the [QQQ daily checks](CHANGELOG.md#qqq-daily-breakout-checks). TradingView version 7 also reduces the risk of calculation timeouts. See the [delayed SPX and DJI checks](CHANGELOG.md#tradingview-calculation-time).

## Earlier changes

**25 December 2026** — TradingView reported **RE10140** because the original used **72 plot counts** against a limit of **64**. The TradingView version uses a separate drawing method for [TDST support and resistance](#tdst-support-and-resistance) across a completed setup. It uses an estimated **56 plot counts**. Both files apply the same rules to the candles supplied by each platform. See the [plot-count breakdown](CHANGELOG.md#tradingview-plot-limit) and [SPY daily comparison](CHANGELOG.md#spy-daily-comparison).

**19 December 2026** — [TDST support and resistance](#tdst-support-and-resistance) now use true lows and true highs. See the [SMH daily examples](CHANGELOG.md#smh-daily-tdst-checks) for the line prices and start dates.

**14 December 2026** — [Live C13 refresh fix](CHANGELOG.md#dxy-live-combo). In Vela, the magenta C13 and its arrow now stay visible through qualifying price updates. See [Live candles](#live-candles) for when the marker should disappear and how to check it.

If Combo dates appear a day early or tooltip entries run together, see the [LuxAlgo Vela settings](#luxalgo-vela-compatibility) and [QQQ test results](CHANGELOG.md#qqq-daily-verification). Both options default to off.

Earlier examples cover the [DXY C13 on 30 November 2026](CHANGELOG.md#dxy-daily-combo) and [overlapping DXY and ARKK regular Countdowns](CHANGELOG.md#daily-chart-checks).

| Reference file | Chart name | Purpose |
| --- | --- | --- |
| [TD_2.pine](TD_2.pine) | LZH | Pine v2 reference with stricter Combo rules and C10 markers |
| [TD.pine](TD.pine) | TBX-DI | Original Pine v2 reference with simplified Combo rules |

## TDST support and resistance

LZH4 confirms a new TDST level **when Setup 9 closes**. A Buy Setup sets red resistance. A Sell Setup sets green support. Each level stays in effect until a confirmed breakout or a new Setup 9 of the same type. A new level takes priority over a break of the old level on the same bar.

| Completed setup | Value for each candle | TDST level across bars 1–9 |
| --- | --- | --- |
| Buy | True high = `max(high, previous close)` | Highest true high, dashed red |
| Sell | True low = `min(low, previous close)` | Lowest true low, dashed green |

For each candle, use the close of the immediately preceding trading bar. The high or low that sets the level can occur anywhere in the nine bars.

### Where the dashed line starts

Once Setup 9 closes, LZH4 draws the line back to **Setup 1**. It extends the line one trading bar earlier in two cases.

- **Buy Setup** — The preceding close is higher than every high in bars 1–9. Resistance starts at that close.
- **Sell Setup** — The preceding close is lower than every low in bars 1–9. Support starts at that close.

If the preceding close ties the extreme, the line begins at Setup 1. The earlier dashes appear retrospectively. For alerts and historical analysis, the earliest confirmation is the close of Setup 9.

### When the line ends

All three conditions must occur on two consecutive chart bars. Measure the last step from the second bar's open using the symbol's minimum tick.

| Level | First bar closes | Next bar opens | That same next bar trades |
| --- | --- | --- | --- |
| Red resistance | Above resistance | Above resistance | At least one tick above its open |
| Green support | Below support | Below support | At least one tick below its open |

A touch, an equal close or open, or a failed follow-through leaves the dashes continuous. Each close can start another attempt. The **confirmation bar gets the final dash**, even if it closes back inside the level. A later price recovery cannot restart the line. Support and resistance are independent, and their termination does not cancel a Countdown or Combo.

### SMH examples on daily candles

| Setup | Setup 1 through 9 | Extreme within the setup | Previous close and first dash |
| --- | --- | --- | --- |
| Buy | 8–20 Oct 2026 | Highest high $623.07 | **$625.16 on 7 Oct 2026** |
| Sell | 2–14 Jan 2026 | Lowest low $368.95 | **$360.23 on 31 Dec 2025** |

In January, SMH opened above the previous close. All nine lows stayed above $360.23, so the green line starts at the 31 December close. The 31 December low of $360.10 falls outside the setup and does not enter the calculation.

![SMH daily candles in LuxAlgo Vela. Green TDST support starts at the 31 December close of $360.23, below the 2 January low of $368.95.](docs/smh-tdst-support.png)

The chart above uses daily prices from LuxAlgo Vela. See the [verification notes](CHANGELOG.md#smh-daily-tdst-checks) to reproduce both examples.

## How LZH4 counts candles

| Rule | Regular Countdown | Combo |
| --- | --- | --- |
| First eligible candle | Setup 9 | Setup 1, subject to confirmation at Setup 9 |
| Same-direction setups | Each has an independent count | The default 30-bar window applies before C10. Zero disables Combo overlap. |
| Last eligible candle | Setup 9 plus 48 bars by default | Setup 9 plus 48 bars by default |
| Opposite Setup 9 | Cancels before counting | Cancels before counting |

### Combo

Each buy or sell setup gets a provisional Combo from setup bar 1. If the setup fails before bar 9, its provisional Combo is discarded. If it completes, that same Combo continues with its own count, last qualifying close, and deadline. An older Combo completing C13 cannot reset a newer Combo.

C1–C10 use [four strict conditions](#strict-c1-c10-rules). For C11–C13 the close must be higher for a sell or lower for a buy than that Combo's last qualifying close. An equal or less favourable close pauses the count. A candle can advance several active Combos once each.

### Regular Countdown

Buy candles qualify when `close <= low[2]`. Sell candles qualify when `close >= high[2]`. The comparison uses the low or high two bars earlier. Equality qualifies. Setup 9 can count as 1 immediately. A candle that fails the test pauses the count. The same rule applies through 13.

Each sequence stops at 13 or expires after its own deadline. A later setup cannot extend that deadline. The **Max time between setups for overlapping countdowns** input still affects Combo and aggressive counts. It has no effect on regular Countdowns.

The highest count keeps its existing plot, Style settings and 13 arrow. Other distinct counts appear in blue below it. Equal counts share a marker. The script keeps the latest 49 extra labels. Older secondary labels can disappear while the original primary plots and calculations remain available. Custom plot colours do not affect the blue labels.

### Check the indicator in LuxAlgo Vela

1. In [LuxAlgo Vela](https://vela.luxalgo.com/), open the Pine Editor and load the full contents of [TD_3.pine](TD_3.pine).
2. Apply the indicator and check that **LZH4** appears in the chart legend. If you already have an older version on the chart, hide it to avoid duplicate markers.
3. Use daily candles with the default settings. Compare DXY and ARKK with the [dated chart observations](CHANGELOG.md#daily-chart-checks). Use the same feed and load enough history to include both setups.

### LuxAlgo Vela compatibility

These two settings control date and tooltip formatting. They cannot enable Vela's live candle handling in the TradingView file.

Open **LZH4 → Inputs → LuxAlgo Vela compatibility**. The switches work independently. Leave both off in TradingView for exchange dates and standard multiline tooltips. In Vela, enable each option only if you see the corresponding issue. The script uses the selected settings on any platform.

| Setting | When to enable it in Vela | Effect |
| --- | --- | --- |
| **Use UTC for midnight daily bars** | A 1D feed stamps its candles at 00:00 UTC and the Combo dates appear a day early. | Uses the UTC date for those candles in tooltips, setup labels, audit lookups and logs. Other timestamps and timeframes retain exchange time. |
| **Group Combo tooltip rows** | The hover pop-up runs the entries together. | Keeps each count, date and price together in C10 and C13 tooltips. Wrapping depends on the space available in the pop-up. |

Switching the date setting also changes the date used to find a setup in the audit. If an existing filter stops matching, re-enter the **Setup 9** date shown in the tooltip using `YYYY-MM-DD` and ordinary hyphens. Grouping affects the hover text only. Both options preserve qualifying candles, prices and marker positions.

#### Check the QQQ Buy Combo

1. Open **NASDAQ:QQQ** on **1D** in Vela. Load history from before 8 October 2026 and enable both switches.
2. Hover over the magenta **C10 on 5 November 2026**. Check that each entry stays together, from **C1 on 8 October at 747.57** through **C10 on 5 November at 647.77**.
3. Enable **Show Combo audit**, choose **Buy** and enter **2026-10-20** for **Setup 9 date**. Check the C10 row against the tooltip. The audit can include later counts because it follows the sequence beyond the C10 candle.

To restore the original display, turn both switches off. The [four combinations tested in Vela](CHANGELOG.md#qqq-daily-verification) show how each one affects this example.

### TradingView installation

1. Copy the full contents of [TD_3_TradingView.pine](TD_3_TradingView.pine) into TradingView's Pine Editor. If **LZH4** already shows **RE10140**, open that instance's source and replace its contents.
2. Save the script. Use **Update on chart** for an existing instance or **Add to chart** for a new one.
3. Check that **LZH4** displays setup numbers without a runtime error. Leave both [Vela compatibility options](#luxalgo-vela-compatibility) off in TradingView.
4. Save the chart layout.

The full indicator title is **LZH_4- DeMark Time Indicator Independent Combo**.

### Chart markers

- **A13** remains black text without an arrow for both buys and sells.
- **C10** appears in magenta (`#FF00FF`) without an arrow for both buy and sell Combos.
- **C13** uses the same magenta text and font size as C10. Its native arrow points up in green for buys and down in red for sells, matching the corresponding Countdown 13 arrow size.
- Each sequence gets a separate C10/C13 label, including same-bar and consecutive-bar completions. Marker tooltips show the originating setup and qualifying-candle trail.
- Simultaneous C13s in the same direction share one native arrow and keep separate captions, tooltips and counts. Each direction's arrow uses its first C13 caption as the reference. On the rightmost candle, the arrow sits below the caption to keep both visible.
- The script retains up to 450 Combo labels. Native buy/sell C13 arrows and the four Data Window fields for per-bar buy/sell C10/C13 event totals remain available over the loaded history, beyond that label limit.

### Combo overlap and cancellation

LZH4 checks for cancellation and expiry **before** a candle can advance the count. These rules apply to both buy and sell Combos, in this order.

1. **Opposite Setup 9.** A completed Buy Setup 9 cancels active Sell Combos and vice versa. A partial opposite setup does not cancel them.
2. **Expiry.** Each Combo can count through its own Setup 9 plus **Max time to complete countdown** (48 bars by default). The next bar expires it. Later setups cannot extend this deadline.
3. **Same-direction Setup 9.** The **Max time between setups for overlapping countdowns** setting compares the gap in chart bars between consecutive Setup 9s in the same direction. The table shows what happens to each older confirmed Combo, using its count at the start of the new Setup 9 candle.

| Overlap setting and gap | Below C10 | At C10, C11 or C12 |
| --- | --- | --- |
| Positive window, gap below the limit (e.g. 29 of 30 bars) | Continue | Continue |
| Positive window, gap at or above the limit (e.g. 30 of 30 bars) | Replace | Continue |
| Window set to 0, any gap | Replace | Replace |

An older Combo that continues can qualify on the new Setup 9 candle itself. A replaced Combo stops permanently. Previously printed C10 labels remain visible. A Combo that reaches C13 finishes without resetting newer sequences. These are LZH4's custom rules for overlapping setups.

### Inspect an originating setup

1. Open LZH4's Inputs and enable **Show Combo audit**.
2. Set **Direction** to **Sell**.
3. Enter the **Setup 9 date (YYYY-MM-DD)** shown in the marker tooltip. For the [14 December DXY refresh check](CHANGELOG.md#dxy-live-combo), use **2026-11-20** on the tested Vela feed. The [30 November DXY overlap example](CHANGELOG.md#dxy-daily-combo) uses **2026-10-06** on its original feed. For the earlier USO example, use **2026-08-20**.
4. Check the status and qualifying closes. The Data Window field **Sell Combo C13 events** counts all sell completions on that candle. The audit identifies the sequence for the selected setup.

The table lists the setup's starting date, completion date, status, Combo count, and the date/close of every qualifying candle. **Include setup date on Combo markers** adds the originating date directly to C10/C13 labels. **Write selected setup audit to Pine Logs** also logs the selected sequence on the last historical bar and each live update.

A blank audit date selects the latest completed setup of the chosen direction. The audit retains the latest 100 retired sequences; an older date may no longer be available. Chart history must include the setup's first candle. Use the same symbol/feed and adjustment settings when comparing charts.

### Live candles

Regular Countdowns and Combos recalculate each price update from the previous candle's saved state. Each candle can advance a given sequence only once. Live C10 and C13 markers are provisional until the candle closes. No new setting is required.

For an active Combo at C12, compare the latest price with **that sequence's C12 close**. The [expiry and cancellation rules](#combo-overlap-and-cancellation) still apply first.

| Live price relative to C12 | Sell Combo | Buy Combo |
| --- | --- | --- |
| Higher | Show C13 | Stay at C12 |
| Equal | Stay at C12 | Stay at C12 |
| Lower | Stay at C12 | Show C13 |

If the price stops qualifying, the marker disappears and the audit returns to C12. If the price qualifies again on the same candle, C13 returns. A refresh alone should never remove a qualifying marker. Only the final result carries into the next candle.

To check a refresh, open the [Combo audit](#inspect-an-originating-setup) and watch the same setup through several price changes. While it qualifies, the C13 price should follow the latest update, earlier rows should stay fixed and the trail should contain one C13. A **Completed** status on a **live bar** is still provisional.

### Historical validation of earlier versions

On 13 September 2026, the native buy C13 arrow update compiled and was saved in TradingView as TD_3 version 13. On ORCL daily, the 1 July and 20 July C13 arrows were visually compared with the 13 July Buy Countdown 13 arrow at the same chart zoom. They now use the same native upward symbol and default size. The original C13 caption positions, font sizes, and tooltips are preserved. Editor readback matched the local source. Local checks confirmed that all 24 legacy equations, the Combo engine, and existing non-Combo displays remain unchanged.

On 11 September 2026, the A13 text-only update compiled and was saved in TradingView as TD_3 version 12. Editor readback matched the local source. The sell A13 captions on 11 August and 11 September 2026 were checked without their red arrows. The buy A13 on 24 April 2025 was checked without its green arrow; the Data Window still reported Aggressive 13 Buy = 1. Setup 9, regular Countdown 13, and C13 arrows remain visible. Local checks confirmed that the only Pine changes were the two A13 arrow colours and that all calculations remain unchanged.

On 10 September 2026, the production script compiled and ran in TradingView. A local Pine regression harness using the exact production Combo engine passed **46 assertions**, covering both directions, qualification conditions, independent references, overlap boundaries, simultaneous/consecutive completions, expiry, cancellation, and snapshot isolation. The test harness and detailed evidence remain in the development workspace and are not included in this repository.

Before hiding B/S, local source checks confirmed preservation of the 24 non-Combo equations and 50 non-Combo plot calls. This was a source comparison, not an exhaustive historical comparison of every non-Combo output. The later C10 text-only display update also compiled and was visually checked in TradingView. The source copied back from Pine Editor matched the local file after normalising line endings.

The B/S display update only comments out those two plot calls; all other Pine source lines remain unchanged. TradingView saved and applied this update as TD_3 version 8 on 11 September 2026. Editor readback confirmed that only lines 320 and 321 changed. The USO daily chart was visually checked: the 24 August S is absent, while setup numbers, countdowns, C10/C13 labels, and arrows remain.

On 11 September 2026, the native sell C13 arrow update compiled and was saved as TD_3 version 11. The 10 September C13 arrow was visually checked on USO daily against the 20 August Setup 9 and 12 August Countdown 13 arrows: they use the same native symbol and default size. The C13 caption font is unchanged. Editor readback verified the updated source; local checks confirmed that the Combo engine and all 24 legacy equations remain unchanged.

On the USO daily chart, the sell setup starting **10 August** and completing **20 August** reached C10 on **3 September**, C11 on **8 September**, C12 on **9 September**, and **C13 on 10 September**. The last candle was still live during validation, so that day's result was provisional.

## Earlier versions: TD.pine and TD_2.pine

The comparison below describes the two Pine v2 reference versions.

### Core Difference

The main behavioral difference is how each script qualifies TD Combo countdown bars.

`TD.pine` applies the same simplified conditions to every Combo count from C1 through C13.

For a Buy Combo, a bar qualifies when:

```text
close <= low two bars earlier
close < previous qualifying Combo close
```

For a Sell Combo, a bar qualifies when:

```text
close >= high two bars earlier
close > previous qualifying Combo close
```

`TD_2.pine` separates C1-C10 from C11-C13.

### Strict C1-C10 Rules

For Buy Combo C1-C10, all four conditions must be true:

```text
close <= low two bars earlier
low < previous bar's low
close < previous bar's close
close < previous qualifying Combo close
```

For Sell Combo C1-C10, all four conditions must be true:

```text
close >= high two bars earlier
high > previous bar's high
close > previous bar's close
close > previous qualifying Combo close
```

### C11-C13 Rules

For Buy Combo C11-C13, each qualifying close only needs to be lower than the previous qualifying Combo close.

For Sell Combo C11-C13, each qualifying close only needs to be higher than the previous qualifying Combo close.

The other C1-C10 tests are not applied to C11-C13 in `TD_2.pine`.

### Chart Markers

| Marker | `TD.pine` | `TD_2.pine` |
| --- | --- | --- |
| Buy Combo C10 | Not plotted | Green upward marker labelled `C10` |
| Sell Combo C10 | Not plotted | Red downward marker labelled `C10` |
| Buy Combo C13 | Plotted | Plotted |
| Sell Combo C13 | Plotted | Plotted |

### Indicator Name

| File | Full title | Short title |
| --- | --- | --- |
| `TD.pine` | Thaisignal - DeMark Time Indicator | TBX-DI |
| `TD_2.pine` | LZH- DeMark Time Indicator Strict Combo | LZH |

### Unchanged Logic

The following behavior is the same in both files:

- Buy and Sell Setup counts 1-9
- Traditional TD Sequential countdown
- Aggressive countdown
- Green `B` and red `S` reversal signals
- Setup trend lines
- Countdown time limits
- Nested setup and countdown handling

Because `TD_2.pine` applies more conditions to C1-C10, it may reject bars accepted by `TD.pine`. Its Combo count can therefore progress more slowly or reach C10 and C13 on different dates.
