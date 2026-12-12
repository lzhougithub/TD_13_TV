# Changelog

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
