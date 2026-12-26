# Pine Script testing

Use [LuxAlgo Vela](https://vela.luxalgo.com/) for Pine Script testing and chart checks in this project. The read-only installation check below is a standing request for both platforms. All other TradingView use requires an explicit user request. If Vela cannot run a check, report that limitation.

# TD_3 shared trading rules

Maintain two separate LZH4 scripts. Use `TD_3.pine` for LuxAlgo Vela and `TD_3_TradingView.pine` for TradingView. Never overwrite one platform's entire script with the other.

Whenever trading logic changes in **either** script, apply the same rule change to both in the same task. For identical candles and inputs, both must produce the same Setup counts, regular and aggressive Countdowns, Combo counts, Buy/Sell signals and TDST levels. Keep qualification, overlap, cancellation and expiry rules in sync. For TDST, this includes the true high or low, starting bar, Setup 9 confirmation, replacement and three-stage breakout termination.

## Preserve these three implementation differences

1. **TDST display.** Vela uses separate `plotchar()` calls for the preceding close and Setup bars 1–8. TradingView uses one `plotchar()` with `offset=-9` and a temporary dashed `line.new()` at the chart's right edge. Copying Vela's drawing block into TradingView produced 72 plot counts, exceeding the 64-plot limit (RE10140).
2. **Live candle refresh, especially Combo C13.** Vela explicitly restores the previous candle's Countdown and Combo state on each update and replaces provisional labels. TradingView relies on native rollback of ordinary `var` state and drawings. On both platforms, a qualifying C13 must stay visible and track the latest price, disappear if qualification fails and return if it qualifies again. Repeated updates must never advance a sequence more than once per candle.
3. **TradingView performance.** Preserve the version 7 optimisations that reduce calculation timeouts. Reuse event arrays, skip inactive sides until their start bar, pass prices directly and use the full Countdown stacking logic only for multiple events. Keep full chart history and all valid signals. Retain Vela's explicit snapshots even where TradingView can avoid copying state.

## Before finishing a TD_3 change

Compare the shared rules and verify all three platform-specific implementations. For changes affecting live state, check repeated updates on the same candle, including C13 and overlapping counts. Historical agreement alone cannot verify live refresh behaviour. Report any checks you could not run.

Keep each Pine file in the project root synchronized with its same-named copy in `TD_13_TV/`.

## Verify installed LZH4 scripts against GitHub

Whenever either Pine script changes, verify both installations before reporting the update complete. Repeat the check after any subsequent push or installation for that update.

1. Confirm the GitHub commit that contains the update. Use that commit's `TD_3.pine` for Vela and `TD_3_TradingView.pine` for TradingView.
2. Open the source directly from LZH4 on each chart. Confirm the editor shows the applied version with no unsaved script edits or pending chart update.
3. Compare the full UTF-8 source byte for byte or by SHA-256. Normalise only CRLF to LF. Preserve all other whitespace, comments and the final newline.
4. Report the commit SHA and each platform's result separately. Describe any mismatch. If the update is unpublished or the applied source cannot be confirmed, mark the affected check as unverified and explain why. This check alone does not authorise pushing, saving or reinstalling scripts.
