# TradingView Futures Prop Firm Risk & Session Diagnostics (Pine Script v5)

An open-source Pine Script v5 analytical overlay for CME, COMEX, and NYMEX futures traders operating under prop firm Daily Loss Limits (Apex, Topstep, Tradeify). Zero buy/sell signals.

## What It Computes on Your Chart

- **Automatic Contract Spec Lookup (15 Roots):** Detects tick value and point value for `/ES`, `/MES`, `/NQ`, `/MNQ`, `/YM`, `/MYM`, `/RTY`, `/M2K`, `/GC`, `/MGC`, `/CL`, `/MCL`, `/6E`, `/ZB`, and `/ZN`, with exchange metadata fallback and manual overrides.
- **Max Safe Contracts Formula:**
  - `Trade Risk Budget = Daily Loss Limit * (Max Risk % / 100)`
  - `Risk per Contract = (Planned SL Ticks * Tick Value) + Round-Turn Fee`
  - `Max Safe Contracts = floor(Trade Risk Budget / Risk per Contract)`
- **Stop / ATR Ratio Diagnostic:** Compares your planned Stop Loss distance against live `ATR(14)` (`< 0.50x` red inside intraday noise, `0.50x-0.99x` amber, `>= 1.00x` green).
- **Session Range & Levels:** Plots intraday Session High, Session Low, and Session Mid stepline levels plus optional NY Regular Trading Hours (`09:30-16:00 America/New_York`) shading without future-bar lookahead.

## How to Use (Works on Free TradingView Plan)

1. Open any futures chart on TradingView (for example `NQ1!` or `ES1!` on `15m`).
2. Open **Pine Editor** at the bottom, paste the full contents of `Futures_Prop_Risk_Session_Diagnostics.pine`, and click **Save**.
3. Click **Add to chart** and adjust your Daily Loss Limit (`$`), Max Risk (`%`), Stop Loss (`Ticks`), and Round-Turn Fee (`$`) in the indicator settings.

## Full Offline Strategy & Portfolio Evaluator for Windows

Need to export your TradingView Strategy Tester "List of Trades" (CSV/XLSX), Tradovate, NinjaTrader 8, or TopstepX logs to audit Apex Intraday Trailing (`+$100` safety lock) vs Topstep EOD, run 5,000 Monte Carlo simulations, and combine up to 20 strategies?

![Futures Backtest & Prop Firm Evaluator](preview_futures_prop.png)

- **Windows Desktop App:** [Microsoft Store (`Futures Backtest & Prop Firm Evaluator`)](https://apps.microsoft.com/detail/9NP8DQZ70T4V) / [Gumroad Free](https://aipid.gumroad.com/l/tv-futures-prop-free)
- **Web Utilities Hub:** [Online Trading & Forensics Tools](https://mt5-forensics-tools.pages.dev/)
