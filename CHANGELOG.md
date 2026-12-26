# Changelog

## Two LZH4 scripts with shared trading rules — 26 December 2026

Use [TD_3.pine](TD_3.pine) in LuxAlgo Vela and [TD_3_TradingView.pine](TD_3_TradingView.pine) in TradingView. Both use Pine Script v6. Version 7 refers to the saved TradingView revision.

[AGENTS.md](AGENTS.md) now requires trading rule changes in either file to be applied to both in the same task. The [platform comparison](README.md#shared-rules-and-platform-differences) identifies three implementation differences to preserve.

1. **TDST display.** Keep Vela's separate dashes and TradingView's single offset plot with a temporary dashed line. Both confirm, start and end the same levels for identical candles and inputs.
2. **Live candle refresh.** Keep Vela's explicit previous-candle snapshots and TradingView's native rollback. Test C13 and overlapping sequences across repeated updates to one candle.
3. **TradingView performance.** Retain version 7's [calculation optimisations](#tradingview-calculation-time) without shortening chart history or suppressing signals.

### Live C13 comparison in Vela

A temporary copy of TradingView version 7 ran in Vela on Binance BTCUSDT, 15-minute candles. Across 5,000 closed bars, both engines agreed on the Buy and Sell Combo event totals for every bar (31 C10s and 16 C13s in all) and the highest regular Countdown marker in each direction. The comparison included 192 bars with multiple regular Countdown events. It did not compare every secondary label or tooltip.

For the live checks, each engine started with its own copy of a test C12 and an overlapping C10. The starting counts were seeded. Prices came from live updates to the 16:00 UTC candle. Buy and Sell were tested separately, and all prices below still qualified for C13.

| Test | First qualifying price | Later price on the same candle | TradingView version 7 running in Vela | Vela control |
| --- | ---: | ---: | --- | --- |
| Sell | 49,384.04 | 49,385.32 | C13 disappeared. The audit stayed at 49,384.04 and the overlapping count advanced to C12. | C13 tracked 49,385.32 and the overlap stayed at C11. |
| Buy | 49,373.73 | 49,367.69 | C13 disappeared. The audit stayed at 49,373.73 and the overlapping count advanced to C12. | C13 tracked 49,367.69 and the overlap stayed at C11. |

A separate Sell test with no overlap confirmed that both the C13 caption and arrow vanished. Vela carried the TradingView implementation's removal of the completed sequence into the next price update. The Vela control restored the preceding candle's state before recalculating. This is why the [live refresh check](README.md#live-candles) is necessary even when historical counts match.

## TradingView calculation time

On 26 December 2026, TradingView version 3 exceeded the plan's calculation limit on delayed S&P 500 daily candles. The Pine Profiler on the shorter monthly series showed repeated Combo state copies and Countdown marker scans. TradingView applies a [total execution limit across the dataset](https://www.tradingview.com/pine-script-docs/writing/limitations/#script-execution). Longer histories and more overlapping sequences can increase that cost.

Version 7 of [TD_3_TradingView.pine](TD_3_TradingView.pine) uses Pine's [rollback of ordinary var objects](https://www.tradingview.com/pine-script-docs/language/execution-model/) for repeated ticks. It reuses separate event arrays, skips empty sides until their start bar, reads chart prices directly and stacks markers only for multiple Countdown events. Vela keeps its explicit snapshots. Neither version caps chart history. The trading rules, marker retention and TDST drawings are unchanged by this performance update.

### Daily checks with version 7

With inputs 30, 48 and 4, delayed SPX (`SP_DLY:SPX`) rendered after compilation and when revisited. TVC SPX, Spreadex SPX, SPY, AAPL and QQQ also rendered. Delayed DJI (`DJ_DLY:DJI`) timed out once, then rendered on a later attempt with the same script and settings. These checks do not establish a failure rate. A retry can help if a timeout recurs.

The saved TradingView source matched the local file. Local checks compared the calculation rules with Vela and exercised the regular Countdown engines on 30,000 simulated updates. The US daily markets were closed during the TradingView checks. The [BTCUSDT live test](#live-c13-comparison-in-vela) ran separately in Vela.

## TDST breakout termination — 26 December 2026

Both platforms now apply the [three-stage rule](README.md#when-the-line-ends). A close through a level starts an attempt. The next bar must open beyond the level and move at least one tick farther from its open. LZH4 keeps the confirmation dash and clears the level for the next bar. The Setup 9 calculations, start dates and platform-specific drawing methods are unchanged.

### QQQ daily breakout checks

These checks use NASDAQ QQQ daily candles in Vela. Prices can differ between feeds.

| Level | Earlier attempt | Confirming sequence | Last dash | First bar without the old level |
| --- | --- | --- | --- | --- |
| Green $706.80 from 21 May, confirmed 3 Jun | 5 Jun closed at $705.25 but 8 Jun opened at $717.81 | 10 Jun closed at $693.72. On 11 Jun the open was $699.29 and the low was $695.00. | 11 Jun 2026 | 12 Jun 2026 |
| Red $724.32 from 15 Jul, confirmed 27 Jul | 12 Aug reached $727.24 but closed at $723.66 | 13 Aug closed at $732.04. On 14 Aug the open was $733.25 and the high was $734.39. | 14 Aug 2026 | 17 Aug 2026 |

The 11 June close of $716.45 illustrates why a recovery during the confirmation bar does not undo its low. In TradingView, version 3 rendered on SPY daily and Spreadex SPX daily. The delayed SPX daily chart hit a calculation timeout both before and after the update. SPY also timed out once and rendered on retry.

## LZH4 for TradingView — 25 December 2026

Added [TD_3_TradingView.pine](TD_3_TradingView.pine) as a separate TradingView version of [TD_3.pine at commit b80fd03](https://github.com/lzhougithub/TD_13_TV/blob/b80fd0377e689f0528aee97e9946a911c4ed8185/TD_3.pine). [TD_3.pine](TD_3.pine) remains unchanged for LuxAlgo Vela. Both files display **LZH4**. Follow the [installation guide](README.md#which-file-to-use) to select the right file.

### TradingView plot limit

TradingView stopped the original script with **runtime error RE10140**. It reported **72 plot counts**, exceeding the **64** allowed per script. The nine `plotchar()` calls added on 19 December draw the TDST level on Setup 1–8 and, when applicable, the preceding candle. Each uses two counts because both the price and the red or green colour vary by bar. TradingView's [Pine plot limits](https://www.tradingview.com/pine-script-docs/writing/limitations/#plot-limits) explain how series colours contribute to the total.

| Plot counts | Original Vela file | TradingView file |
| --- | ---: | ---: |
| All other plots, including support and resistance from Setup 9 onward | 54 | 54 |
| TDST dashes before Setup 9 | 9 × 2 = 18 | 1 × 2 = 2 |
| Temporary dashed line via `line.new()` | 0 | 0 |
| **Total** | **72 reported** | **56 estimated** |

### What changed in the drawing code

In the 25 December release, the first 525 lines were identical and only the final TDST drawing block differed. The [level calculations](README.md#tdst-support-and-resistance), confirmation at the close of Setup 9, Setup counts, regular and aggressive Countdowns, Combo rules and inputs were unchanged. The 26 December release also introduced differences in state handling and performance.

1. When Setup 9 closes, the TradingView file records the bar index, price and colour. One `plotchar()` at `offset=-9` draws the preceding close immediately if it sets the level.
2. On the next eight bars, the same plot places the dashes for Setup 1 through Setup 8 in order. Completed setups are at least nine bars apart, so each finishes drawing before the next can complete.
3. At the right edge of the chart, one temporary dashed line covers the remaining span as soon as Setup 9 closes. It shortens as the individual dashes appear and disappears after eight bars. The existing support and resistance plots continue to handle Setup 9 and later bars.

The temporary segment can have slightly different dash spacing. The Style panel now has one **TDST Setup** plot in place of **TDST Previous Close** and **Setup Level 1–8**. When updating shared logic, compare both files and preserve their separate drawing blocks.

### SPY daily comparison

On 25 December, TradingView saved the corrected script as version 2 and displayed it on **SPY, 1D** without RE10140. The saved source matched the local file. The same file also ran in Vela. The comparison below used the corrected TradingView file and the original Vela calculations over **88 sessions from 21 August through 24 December 2026**.

- Setup counts agreed on all 88 sessions. Setup and Countdown markers together agreed on 83. Both charts showed Sell A13 on 21 September, Buy Setup 9 with Buy Countdown 1 on 16 December, and Sell Setup 6 on 24 December.
- The five differences affected one regular Sell Countdown. On 18 September, TradingView's close of $761.69 cleared the 16 September high of $761.67. Vela's close of $761.62 fell short of its $761.63 high. Under the shared `close >= high[2]` rule, only TradingView advanced that day.
- The TDST plots appeared on the same sessions. Feed prices differed. For example, the 16 December resistance used the 3 December close of $739.18 on TradingView and $739.08 on Vela.
- Neither feed produced a Combo C10 or C13 in this window, so the comparison could not verify those markers.

| Regular Sell Countdown | TradingView | LuxAlgo Vela |
| --- | ---: | ---: |
| 18 September | 10 | — |
| 21 September | 11 | 10 |
| 22 September | 12 | 11 |
| 2 October | 13 | 12 |
| 5 October | — | 13 |

An em dash means the chart displayed no new regular Sell Countdown marker on that candle.

## LZH4 TDST true highs and true lows — 19 December 2026

[TD_3.pine](TD_3.pine) previously used the highest high or lowest low of the nine setup candles and began plotting at Setup 9. LZH4 now includes the previous close in each candle's [true high or true low](README.md#tdst-support-and-resistance). It confirms resistance on a Buy Setup 9 close and support on a Sell Setup 9 close. Setup qualification, Countdown and Combo rules are unchanged.

### Calculation and drawing

At Setup 9, `close[9]` is the close immediately before Setup 1. The closes of bars 1–8 already fall within those bars' high–low ranges. Only the close before Setup 1 can extend the nine-bar range. This lets the script calculate both levels directly.

- **Buy resistance** = `max(ta.highest(high, 9), close[9])`.
- **Sell support** = `min(ta.lowest(low, 9), close[9])`.

If the earlier close is unavailable, the script uses the nine-bar extreme. On confirmation, it draws the dash at bar 9 even if that candle sets the extreme. Offsets `-8` through `-1` draw bars 1–8. Offset `-9` adds the preceding candle only when its close strictly exceeds the highest high or falls below the lowest low for the corresponding setup. Ties keep the start at Setup 1.

### SMH daily TDST checks

In [LuxAlgo Vela](https://vela.luxalgo.com/), load **NASDAQ:SMH** on **1D** with [LZH4](TD_3.pine). Use the Data Window to compare the preceding close with all nine setup highs or lows. The prices below are from the feed checked on 19 December 2026.

| Check | Buy Setup | Sell Setup |
| --- | --- | --- |
| Setup 1 | 8 Oct 2026 | 2 Jan 2026 |
| Setup 9 and confirmation | 20 Oct 2026 | 14 Jan 2026 |
| Nine-bar extreme | High $623.07 | Low $368.95 |
| Preceding candle | 7 Oct 2026, close $625.16 | 31 Dec 2025, close $360.23 |
| Expected first dash | Red at $625.16 on 7 Oct | Green at $360.23 on 31 Dec |
| Change in level | $2.09 higher | $8.72 lower |

The preceding candle contributes only its close. Using its full range would incorrectly give $625.89 for resistance and $360.10 for support. As a check on the usual start date, the Sell Setup completed on 3 June 2026 kept support at the 21 May Setup 1 low of $557.61.

A temporary Vela check calculated the true high or true low separately for each of the nine candles and compared the result with the indicator. **All 65 completed setups** in the loaded SMH daily history matched. The check covered level prices. The January and October start dates were also checked on the chart. The published script omits the temporary test display. Runtime testing was limited to Vela.

## LZH4 live Combo refresh — 14 December 2026

In [the previous LZH4 version](https://github.com/lzhougithub/TD_13_TV/commit/01cfed2c57a9dbdb939e679b7a282f9967881231), a live C13 could appear briefly in LuxAlgo Vela and vanish on the next refresh even while the price still qualified. The first qualifying tick removed the sequence from the active list. The next tick reused that changed list and had no C13 to draw. The audit retained the first completion price. An overlapping sequence could also count multiple price updates on the same candle.

### How the fix works

- In [TD_3.pine](TD_3.pine), `evaluateComboBar()` uses the previous candle's `ComboFrame` for each refresh. It copies the active buy and sell sequences, including their counts, last qualifying closes and trails. It also preserves the previous Setup 9 references and isolates changes to the retired audit list.
- LZH4 replaces provisional labels from the current candle on each refresh. Only the final evaluation carries into the next candle. A reversal can remove C13 and a recovery can restore it under the [live qualification rules](README.md#live-candles).
- On the rightmost candle, the magenta C13 caption sits below the candle body with its arrow underneath. This keeps the text clear of the candle and regular Countdown in Vela's full-screen view.

The fix applies automatically. The qualification, expiry and cancellation rules, regular and aggressive counts, and both Vela compatibility defaults remain unchanged.

### DXY live Combo

The affected **INDICES:DXY, 1D** Sell Combo started on 10 November 2026 and completed Setup 9 on 20 November. The [audit](README.md#inspect-an-originating-setup) showed the following sequence in Vela.

| Count | December 2026 | Price | Observation |
| --- | --- | ---: | --- |
| C10 | 2 Dec | 104.836 | First magenta milestone |
| C11 | 3 Dec | 105.051 | Higher qualifying close |
| C12 | 10 Dec | 105.698 | Reference close for C13 |
| C13 | 14 Dec | 105.874 | Live sample, subject to the daily close |

**Before the fix**, the audit was stuck at 105.871 and the marker had vanished at 105.872. Both prices exceeded the C12 close of **105.698**.

**After the fix**, the magenta C13 and red arrow remained visible in standard and full-screen views. The tooltip tracked 105.878, 105.876, 105.874 and 105.870. The overlapping provisional Sell Combo stayed at C2. These were live observations. The 14 December candle still needed to close above 105.698 to confirm C13.

**Regression coverage.** The separate Combo suite passed **141 assertions** in Vela. Simulated prices tested repeated qualifying ticks, equality with C12, a dip below the threshold, recovery, simultaneous C10 and C13 events, and the transition to the next candle. The suite also checked mirrored buy cases and reversal of an intrabar cancellation. This release was tested in Vela only.

## LZH4 compatibility options for LuxAlgo Vela — 12 December 2026

[TD_3.pine](TD_3.pine) adds two independent [display settings](README.md#luxalgo-vela-compatibility). Both default to off, preserving the exchange-time dates and multiline tooltip text from [the previous version](https://github.com/lzhougithub/TD_13_TV/commit/6b8a90ca07ace3ac02914de353d4b2f49cfb95e3). The update leaves setup qualification, Countdown and Combo calculations, cancellation, colours and arrows unchanged.

### Why dates and rows changed

- **Use UTC for midnight daily bars** fixes a date mismatch on feeds such as QQQ in Vela. Vela stamped the 8 October daily bar at 00:00 UTC. Formatting that timestamp in New York produced 20:00 on 7 October. With the switch on, `dateText()` uses the UTC calendar date only for 1D bars stamped exactly at midnight UTC. Other bars keep exchange time. Combo tooltips, optional marker dates, audit filters, audit tables and log dates use the same rule.
- **Group Combo tooltip rows** addresses Vela collapsing line breaks into spaces. For buy and sell C10 and C13 markers, `comboTooltip()` uses non-breaking spaces and hyphens to keep each count, date and close together. The pop-up width controls wrapping. The audit table and Pine Logs keep their existing layout.

### QQQ daily verification

All four settings were checked in LuxAlgo Vela on **NASDAQ:QQQ, 1D**, using the **5 November 2026 Buy C10**. Dates below are the dates printed in the tooltip. The chart marker stayed on 5 November in every case.

| UTC dates | Group rows | C1 | Setup 9 | C10 | Tooltip result |
| --- | --- | --- | --- | --- | --- |
| Off | Off | 7 Oct | 19 Oct | 4 Nov | Original text reproduced exactly |
| On | Off | 8 Oct | 20 Oct | 5 Nov | Dates corrected, entries still ran together |
| Off | On | 7 Oct | 19 Oct | 4 Nov | One entry per row, original dates |
| On | On | 8 Oct | 20 Oct | 5 Nov | Correct dates and one entry per row |

All ten closing prices matched across the four checks. With both options enabled, the Buy audit for **2026-10-20** confirmed **C1 at 747.57** and **C10 at 647.77** on the corrected dates. See the [QQQ walkthrough](README.md#check-the-qqq-buy-combo) to repeat the check. Runtime testing for this update was limited to Vela.

## LZH4 Combo fix and magenta labels — 12 December 2026

[TD_3.pine](TD_3.pine) keeps its LZH4 name and existing input defaults. This update follows [the regular Countdown fix](https://github.com/lzhougithub/TD_13_TV/commit/9334a879ab940cbf1e614fbb7137892c115193f8).

- **Combo cancellation.** With overlap enabled, a new Setup 9 in the same direction preserves older buy or sell Combos already at C10–C12. They keep their own qualifying close and deadline. The [overlap window](README.md#combo-overlap-and-cancellation) still applies below C10. Zero still disables all Combo overlap. Opposite Setup 9 cancellation, bar qualification, regular Countdowns and aggressive counts are unchanged.
- **Chart markers.** C10 and C13 captions and optional setup dates now use magenta (`#FF00FF`). C10 remains text only. C13 arrows stay green for buys and red for sells. A13 stays black. Marker positions and sizes are unchanged.

### DXY daily Combo

On the reported TVC:DXY daily chart, the 20 November Sell Setup 9 arrived 33 bars after the 6 October Sell Setup 9. The previous 30-bar rule retired the October Combo at C11. Its C10 label stayed visible, but the sequence could no longer produce C13. The 30 November candle was 39 bars after the October setup, inside its 48-bar deadline.

The updated TradingView screenshot supplied by the chart owner shows **C10 on 18 November** and **C13 with a red down arrow on 30 November**. The later C10 on 1 December and C13 on 10 December are also visible. The earlier screenshot lacked the 30 November marker.

### Combo verification in LuxAlgo Vela

All **80 Combo assertions** passed, covering buy and sell sequences, the 29/30-bar boundary, zero overlap, simultaneous completions, expiry and opposite setups.

Vela's DXY history placed the October Combo at C7 before 18 November. It reached only C9 before the next Sell Setup 9, so the unadjusted feed did not reproduce the reported C10. A separate replay set both versions to C9 just before 18 November and kept the same Vela daily candles. Only the replay changed that starting count.

| November 2026 | Previous rule | Corrected rule |
| --- | --- | --- |
| 18 | C10 | C10 |
| 19 | C11 | C11 |
| 20 | Replaced by the new Sell Setup 9 | Remains at C11 |
| 23 | Inactive | C12 |
| 24–27 | Inactive | Paused at C12 |
| 30 | Inactive | **C13** |

Use the [Combo audit](README.md#inspect-an-originating-setup) to trace the original setup on a matching feed.

## LZH4 independent regular Countdowns — 12 December 2026

[TD_3.pine](TD_3.pine) now displays **LZH4** in the chart legend. The filename, Pine v6 version and input defaults stay the same. This release updates the regular buy and sell Countdowns from [the previous LZH3 revision](https://github.com/lzhougithub/TD_13_TV/commit/d7b32bc5f429a0f9eef0c8a544b75d8a2370d081).

### Why a newer Countdown could disappear

LZH3 used one regular counter per direction and an offset for overlapping setups. If two sell setups completed at least 30 bars apart under the default settings, the older count could reach 13 and erase the newer sequence. The same issue affected buy setups.

Each completed Setup 9 now gets its own count and deadline. One candle can complete an older 13 and start a newer 1. Finishing or expiring one sequence leaves the others intact. Opposite Setup 9 still cancels active counts in the other direction before the candle is evaluated.

### What changes on the chart

- **Overlapping numbers.** The largest regular count keeps its original marker. Smaller distinct counts appear in blue below it. Spacing uses the 14-bar average true range and leaves extra room beneath a 13 arrow. Equal counts share one number while the script tracks each sequence separately.
- **Live candles.** Each price update recalculates the current candle from the previous candle's saved state. In Vela, ARKK had advanced from 6 to 7 and then 8 on one candle. After the fix it held at 6 across the observed qualifying updates.
- **History.** The script retains the latest 49 secondary labels so Combo can keep 450 labels and one temporary slot within the 500-label limit. This limit affects only the visibility of older secondary numbers.
- **Inputs.** The 30-bar overlap setting still applies to Combo and aggressive counts. Regular Countdowns can overlap at any interval. Each can qualify through its own Setup 9 plus 48 bars by default. The input descriptions now explain both settings.

This earlier regular Countdown change left Combo calculations, audit and rendering intact. Setup numbers, aggressive counts, support and resistance levels and hidden B/S signals retained their previous logic. C10 and A13 remained text only. Regular 13 and Combo C13 retained their arrows.

### Daily chart checks

Observed in [LuxAlgo Vela](https://vela.luxalgo.com/) on 11 December 2026 with the default settings. The chart still used the LZH3 name during these checks. Only the title and short title changed afterwards.

| Daily chart | Overlapping counts | Subsequent counts |
| --- | --- | --- |
| DXY (INDICES), sell | Setup 9 completed on 20 November. On 23 November the older count reached 13 and the newer count printed 1. | The newer sequence reached 7 on 10 December and showed 8 on the live 11 December candle. |
| ARKK (BATS), buy | The new 1 appeared below 12 on 25 November. The new 2 appeared below 13 on 4 December. | Counts 3, 4 and 5 appeared on 7, 8 and 10 December. The live 11 December candle showed 6. |

On DXY, the 20 November close of 103.807 was below the 18 November high of 103.911. The setup completed that day, but the first qualifying sell close came on 23 November. The 11 December observations were provisional. Other feeds or a later close can give different results.

### Verification

Eight local algorithm tests passed, including comparison with counts reconstructed from 3,200 simulated bars. Coverage included both directions, expiry, cancellation, pauses, concurrent completions and repeated evaluation of a live candle. Source checks covered the 18 retained legacy equations and 48 native non-Combo plot styles.

The original regular Countdown checks in Vela used the production indicator. The [later Combo checks](#combo-verification-in-luxalgo-vela) also ran the separate Combo regression script.
