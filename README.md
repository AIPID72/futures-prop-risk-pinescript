# TradingView Futures Prop Firm Risk & Session Diagnostics (Pine Script v5)

An open-source Pine Script v5 analytical overlay for CME, COMEX, and NYMEX futures traders operating under prop firm Daily Loss Limits (Apex, Topstep, Tradeify). Zero buy/sell signals.

## What It Computes on Your Chart

![TradingView Futures Prop Risk and Session Diagnostics Demo](assets/demo_futures_prop_hud.gif)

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

## AI Agent Skills (Agensi.io)

- **Creator Storefront:** [AIPID on Agensi.io](https://www.agensi.io/creators/aipid)
- **Free Skill (`$0`):** [Futures Prop Risk Pinescript](https://www.agensi.io/skills/futures-prop-risk-pinescript)
- **Related Live Skills:** [Prop Firm & Multi-Strategy Monte Carlo Auditor (`$9`)](https://www.agensi.io/skills/prop-firm-monte-carlo-auditor) | [Trading Strategy Overfitting & DSR Validator (`$0`)](https://www.agensi.io/skills/trading-strategy-overfitting-dsr-validator)

## Full Offline Strategy & Portfolio Evaluator + Windows Suite (Microsoft Store Live `5/5`)

Need to export your TradingView Strategy Tester "List of Trades" (CSV/XLSX), Tradovate, NinjaTrader 8, or TopstepX logs to audit Apex Intraday Trailing (`+$100` safety lock) vs Topstep EOD, run 5,000 Monte Carlo simulations, and combine up to 20 strategies?

![Futures Backtest & Prop Firm Evaluator](preview_futures_prop.png)

- **Web Utilities Hub (`100%` Client-Side):** [mt5-forensics-tools.pages.dev](https://mt5-forensics-tools.pages.dev)

| Windows Offline Utility (by AIPID) | Microsoft Store (Live) | Gumroad Free |
| :--- | :--- | :--- |
| **Futures Backtest & Prop Firm Evaluator** | [Microsoft Store (`9NP8DQZ70T4V`)](https://apps.microsoft.com/detail/9NP8DQZ70T4V) | [Gumroad](https://aipid.gumroad.com/l/tv-futures-prop-free) |
| **MT5/MT4 Backtest & Portfolio Forensics** | [Microsoft Store (`9P76PR240BHM`)](https://apps.microsoft.com/detail/9P76PR240BHM) | [Gumroad](https://aipid.gumroad.com/l/aipid-forensics-free) |
| **MT4/MT5/cTrader Tax FIFO & Prop Payout Ledger** | [Microsoft Store (`9NVSWJXGX051`)](https://apps.microsoft.com/detail/9NVSWJXGX051) | [Gumroad](https://aipid.gumroad.com/l/tradetax-ledger-free) |
| **PDF Bank Statement to XLSX & QBO Offline** | [Microsoft Store (`9P7ZL1J95X1X`)](https://apps.microsoft.com/detail/9P7ZL1J95X1X) | [Gumroad](https://aipid.gumroad.com/l/statement-reconcile-free) |
| **DemoForge Offline** | [Microsoft Store (`9P4XTPWSZ0N5`)](https://apps.microsoft.com/detail/9P4XTPWSZ0N5) | [Gumroad](https://aipid.gumroad.com/l/demoforge-offline-free) |

## Recommended GitHub Topics SEO

`agent-skills`, `claude-code`, `pinescript`, `tradingview`, `futures`, `prop-firm`, `quant-trading`

## Feedback, Broken Formats & Ratings

- **Report a broken TradingView / Tradovate / NinjaTrader 8 / TopstepX CSV or XLSX:** Open a [Broken Format Issue](.github/ISSUE_TEMPLATE/broken_format.md) with the sanitized header row (no account numbers) or a [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md).
- **Found this useful?** Star this repository so other quants can find it, and if you use the Windows offline utility (**Futures Backtest & Prop Firm Evaluator**), an honest rating on [Microsoft Store (`9NP8DQZ70T4V`)](https://apps.microsoft.com/detail/9NP8DQZ70T4V) helps guide the next release.
- **Windows Terminal Install (WinGet / Microsoft Store):** `winget install 9NP8DQZ70T4V --source msstore`
