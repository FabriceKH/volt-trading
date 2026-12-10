<p align="center"><img src="assets/volt-logo.png" alt="Volt" width="260"></p>

# Volt Trading · Team 6 · Pro

Test any trading strategy on real prices, your own code or one of our tested strategies. Then let it trade for you. A desktop app for Mac and Windows, for everyday traders who want to know if a strategy really works before they trust it.

## What we solve
Volt solves **blind trust in trading bots** for **everyday traders**. For example:

- **Prop-firm limits:** My dad invests in trading projects and is preparing a 100k prop-firm challenge. One day with more than 5% loss and the account is gone. Volt tests a strategy against these exact limits before it can trade.
- **Fake backtests:** Strategies sold online show perfect backtests. We tested many of them, and every single one failed with real prices and real costs. Volt re-checks every strategy in the MetaTrader 5 strategy tester. Only if both results match can it become a bot.
- **Silent disconnects:** A bot loses its connection at night and nobody notices. Volt reconnects by itself and keeps the bot running.

## How we built it
- **Tools:** ChatGPT, Claude Code (several AI agents), VS Code, Rust, React + Tauri, Python, MetaTrader 5, GitHub.
- **How we used the AI:** all the first prompts came from ChatGPT. It helped us turn ideas into clear instructions. Claude Code then built, tested and fixed the app with several AI agents.
- **What we gave the AI:** written specs of every strategy, our trading rules, MT5 test reports, screenshots of errors and our own prompts.
- **The AI got it wrong when…** the app kept disconnecting. The AI said it was a permission problem. But one click on *Reconnect* always fixed it, so that could not be the cause. We pushed back, and the real bug was found: when the sign-in check on our server was slow, the app treated it as a final "no". Now Volt retries by itself. Tested by restarting the server and switching Wi-Fi off: it reconnects in about 20 seconds.
- **Our rule for the AI:** never trust one result. Volt's backtest and the MT5 tester must match before a strategy can become a bot, and real-money orders stay locked in the code.

## How it works inside
**What people see → the rules → the data**

| Part | What it does |
|---|---|
| **What people see** | Desktop app for Mac and Windows (Tauri + React): Overview, Bot, Markets, Backtesting (Volt strategies or your own imported code), History, Trading Account, Volt Impact |
| **The rules** | Our own engine in Rust: signals, risk per trade, orders. Real-money orders are locked in the code, demo accounts only |
| **The data** | Your broker's real prices and costs, read through MetaTrader 5; trades and history in the app; sign-in with Supabase |
| **Where it lives** | The app runs on your computer. MetaTrader 5 and the bot run on Volt's Windows server, 24/7, even when your computer is off |
| **AI inside** | AI agents on the server search and test strategies. Only strategies that pass our tests can become bots |

**Tradeoff:** MetaTrader 5 runs only on our server, not on every computer. One stable setup for everyone, but the app needs internet to trade.

**Safety:** demo accounts only, real money locked, no secrets in the repo, account numbers shown only as •••• 1234. Over 2,100 automated tests.

## What we learned and next steps
- **Finding a strategy was the hardest part:** two AI agents tested strategies day and night for a week and found not one profitable strategy. Then we changed how we search: better prompts, a second AI that checks the first one, research on the internet and social media, and hard tests with real ticks, real costs and random-twin tests.
- **Who tried it, and what we changed:** My dad, who invests in trading projects, used Volt every day. His log showed 18 disconnects in under two weeks. We also found that the bot's clock was one hour off. Now Volt reconnects automatically and has an automatic broker clock (summer and winter time).
- **What works:** Our bot **Volt Gold Mix** (three gold modules) made about 680 USD/month on a 100k account in Volt's backtest (Nov 2021 – Oct 2025, real ticks). In our own MetaTrader 5 test it made about 640 USD/month. Module C runs live on a demo account. On our broker's real ticks it made +4,611 USD on 100k from 15 Aug 2025 to 9 Dec 2026 (profit factor 1.43, max drawdown 2.9%, 55 trades). A 12-month backtest takes about 1 second in 1-minute mode.
- **What's still broken:** one bot per demo account, so only one Gold Mix module trades live for now. One market at a time. Backtests on real ticks still take about 35 seconds.
- **Next steps:** several bots on one account, then a portfolio mode with shared risk limits; a prop-firm check in the backtest ("would your strategy pass?"); new tested strategies; every language.

> All figures are backtests. Past results do not guarantee future results. Volt trades demo accounts only.

## Try it
**See the app:** [What is Volt – screenshots](https://claude.ai/artifact/Q6gEzbpxfwxES1aFQkJCTJ)
**Watch our story (5 min):** [The Volt Story](https://claude.ai/artifact/BztR6jEyPZoHv8RsVxZiLz)

**Demo Day slides (PDF):** [Volt_DemoDay.pdf](Volt_DemoDay.pdf) · also as [PowerPoint](materials/Volt_DemoDay.pptx), the [A4 poster](materials/Volt_Plakat_A4.pdf) and the [story page](materials/Volt_Story.html) to download

**Live demo:** On our laptop: backtest a strategy in seconds → our bot trading on a demo account → Volt Impact.

**How to run it on your computer:**
1. **Download Volt** (version 0.10.5): [Releases page](https://github.com/FabriceKH/volt-trading/releases/latest)
   - Windows: `Volt-Setup.exe`. Windows may show a SmartScreen warning the first time: click **More info → Run anyway**.
   - Mac: `Volt.dmg` (Apple silicon and Intel). The first time, open it with **right-click → Open**.
2. Install it and sign in with your Volt account (ask us for a test login).
3. Open **Backtesting**, pick **Volt Gold Mix · C Night Momentum** (or import your own code), market XAUUSD, "Last 12 months", and press **Run Backtest**.
4. To let a bot trade, connect a MetaTrader 5 **demo** account under **Trading Account**. It runs on Volt's server, so nothing else needs to be installed.

The source code is in a private repository. The jury can get access on request.

*Team 6 · Fabrice · Hecho en Osa Demo Day 2026*
