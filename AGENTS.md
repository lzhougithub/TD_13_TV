# Pine Script testing

Use [LuxAlgo Vela](https://vela.luxalgo.com/) for Pine Script testing and chart checks in this project. Use TradingView only if the user explicitly requests it. If Vela cannot run a check, report that limitation.

# TD_3 trading logic and drawing methods

Whenever you change trading logic in `TD_3.pine` (LuxAlgo Vela), apply the same change to `TD_3_TradingView.pine` (TradingView) in the same task. Keep Setup, regular and aggressive Countdown, Combo, signal and TDST calculations identical for the same candles and inputs. This includes the rules that determine when a TDST level is confirmed and where it starts.

Keep the platform-specific TDST drawing code separate. Never overwrite one platform's entire script with the other.

- **LuxAlgo Vela** uses separate `plotchar()` calls for the preceding close and Setup bars 1–8.
- **TradingView** uses one `plotchar()` with `offset=-9` and a temporary dashed `line.new()` to stay within the 64-plot limit. Copying Vela's drawing block caused the 72-plot runtime error RE10140.

Before finishing, compare the two scripts to verify that the shared logic matches and each drawing method is intact. Keep each file in the project root synchronized with its same-named copy in `TD_13_TV/`.
