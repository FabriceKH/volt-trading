<p align="center"><img src="assets/volt-logo.png" alt="Volt" width="260"></p>

# Volt Trading · Team 6 · Pro

**Fabrice & Wolfgang**

A desktop app that finds, tests and runs trading bots, for traders who only want to automate what really passed the test.

> All figures are backtests. Past results do not guarantee future results. Volt trades demo accounts only.

## What we solve
Volt solves **blind trust in trading bots** for **everyday traders**. For example:

- **Prop-firm limits:** My dad Wolfgang trades a 100k prop-firm account. One day with more than 5% loss and the account is gone. Volt tests every strategy against these exact limits before it can trade.
- **Fake backtests:** Bots sold online show perfect backtests and fail with real prices. Volt backtests every strategy on the broker's real tick data and re-checks it in the MetaTrader 5 strategy tester. Only if both agree can it become a bot.
- **Silent disconnects:** A bot loses its connection at night and nobody notices. Volt reconnects by itself, and the bot keeps running on our server.

## How we built it
- **Tools:** Claude Code (several AI agents), VS Code, Rust, React + Tauri, Python, MetaTrader 5, GitHub.
- **What we gave the AI:** written specs of every strategy, our trading rules, MT5 test reports, screenshots of errors and our own prompts.
- **The AI got it wrong when…** the app kept disconnecting. The AI said it was a permission problem. But one click on *Reconnect* always fixed it, so that could not be the cause. We pushed back, and the real bug was found: when the sign-in check on our server was slow, the app treated it as a final "no". Now Volt retries after 5, 10, 20, 40 and 60 seconds by itself. Tested by restarting the server and by switching Wi-Fi off: Volt was back without a click within about 20–40 seconds.
- **Our rule for the AI:** never trust one result. Volt's backtest and the MT5 tester must agree before a strategy can become a bot, and real-money orders stay locked in the code.

## How it works inside
**What people see → the rules → the data**

| Part | What it does |
|---|---|
| **What people see** | Desktop app (Tauri + React): Backtest, Bots, History, Impact Pool |
| **The rules** | Our own engine in Rust: signals, risk per trade, orders. Real-money orders are locked in the code (`LIVE_TRADING_ENABLED = false`), demo accounts only |
| **The data** | Trades and history in the app; gold tick data and research results on the VPS; sign-in with Supabase |
| **Where it lives** | The app runs on our PCs. MetaTrader 5, a Python data service and the bot runner (`volt-botd`) run on a Windows VPS, 24/7 |
| **AI inside** | Research agents on the VPS search and test gold strategies around the clock. Only strategies that pass our checks can become bots |

**Tradeoff:** MetaTrader 5 runs only on our VPS, not on every PC. One stable setup for everyone, but the app needs internet to trade.

**Safety:** demo accounts only, real money locked in the code, no secrets in the code (full git history scanned with gitleaks: clean).

## What we learned and next steps
- **Who tried it, and what we changed:** Wolfgang, My dad, used Volt every day. His log showed 18 disconnects in under two weeks, four of them lasting from 8 to 71 minutes. We also found that a bot's clock was one hour off. Now Volt reconnects automatically and reads the broker's clock itself (summer/winter time).
- **What works:** Our bot **Volt Gold Mix** (three gold trend modules from Volt's own research) made about 680 USD/month on a 100k account in the backtest (Nov 2021 – Oct 2025, real ticks), with a profit factor of 1.45. We cross-checked it in the MetaTrader 5 tester: 94–96 % of the entries are the same (MT5 used ticks generated from 1-minute data, as the broker has no tick history for those years), max drawdown in MT5 5.1 %. We also checked the mix ourselves on **real FTMO ticks** in MetaTrader 5 (our test P67, Nov 2021 – Nov 2026): about 640 USD/month on 100k. Status: **preliminary**, demo only. Our bot runner already traded a MetaTrader 5 demo account by itself in a smoke test: 6 of 6 trades identical in MT5 and Volt, with stop loss and take profit on every trade. If the connection to the server's sign-in check is lost for 5 minutes, we now get a phone alert.
- **What's still broken:** One bot per demo account, so only one Gold Mix module (C, night momentum) trades live for now; modules A and B we show in the backtest. One market at a time. The Windows app is not code-signed yet. Gold Mix is still marked preliminary.
- **Next steps:** Several bots on one account (each with its own order tag, on a hedging account), then portfolio mode with shared risk limits. Three account types (normal, funded/prop-firm, amplified). Spanish and German.

## Try it
**Desktop app, demo on request – we show it live on Demo Day.** Volt is a desktop app, not a website, and it is invitation-only. Screenshots of every page are in [`screenshots/`](screenshots/).

**Demo on Demo Day:** We show the app on our laptop: backtest → the bot on the MT5 demo account (same trades in MT5 and Volt) → Impact Pool → Wi-Fi off, and Volt reconnects by itself. Gold is closed on Saturdays, so we show the week's real bot trades.

**Source code:** Volt's source is in a private repository (it contains our server setup).
