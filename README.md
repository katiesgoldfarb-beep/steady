# Steady — a calm co-pilot for trading and auction decisions

**Live demo:** https://katiesgoldfarb-beep.github.io/steady/

Under pressure, people panic-sell, chase hype and overbid. Steady makes you check the numbers
before you act, and tells you what to do.

## What it does
- **Emotion check** — scores a decision 0–10 from your mood and the words in your reason; 6+ triggers a cool-down you can't skip past.
- **Stock advisor (paper trading)** — trend, momentum, RSI and volatility → rating, 1-month target, stop, position size from your risk budget. Includes a backtest scoreboard and a scorecard that grades its own past calls.
- **Auction advisor (Treasure Wars rules built in)** — true expected value per chest colour, trading fees, wealth tax, late-bidding surcharge, chest clocks, scouting value, and a price ceiling that accounts for all of it.
- **Ask Steady** — an offline assistant. Ask "why did it say Hold?", "what's the most I can bid on Chest 3?", "what if the top bid goes to 40?" or "what is RSI?". Answers come from Steady's own engine and glossary — no AI service, no invented numbers.
- **Live market data (optional)** — paste your own free Twelve Data and Finnhub keys to replace simulated prices with real daily history plus a latest price that refreshes about every 30 seconds. Add any ticker; the advisor, backtest and risk desk run on the real prices. Saving your keys loads a starter watchlist (SPY, AAPL, NVDA, TSLA). A desk briefing shows whether the US market is open, the day's moves and the tone of the index. A market-regime filter stops new buys when SPY is in a downtrend. Real calls are saved and graded on real closes 10 trading days later. A one-click market scan loads about 30 large companies across sectors. Ranking is trader-style: trend and momentum, then strength against SPY, volume and breakouts, with one pick per sector and no buying laggards. A backtest card compares the Buy signals the filters kept against the ones they blocked, so you can see whether the filters actually helped (it tests the market and relative-strength filters; volume, sector and earnings rules can't be tested on free data). Earnings dates come from Finnhub's free calendar: Steady skips new buys within 3 trading days of a report.
- **Decision journal and dashboard** — logs every call, records outcomes, shows accuracy, money saved by following the advice, and your personal tilt pattern.

## Run it
It's one file with no dependencies. Open `index.html` in any modern browser — or host it on any static host (GitHub Pages, Netlify).

## Privacy
All data stays in your browser (localStorage). There is no account, backend or tracking. Live data is off by default; if you add API keys they are stored only in this browser, kept out of your journal, backups and CSV exports, and sent only to Twelve Data and Finnhub. Use Journal → Backup / Restore to move your data between devices.

## Honest limits
- Without keys, stock prices are simulated. Live prices come from free plans, so they can be delayed, stop when the market is closed, and are rate-limited (Twelve Data 8/min, 800/day). On simulated (random) prices the "predictions" are practice only; the backtest shows ~50%, as it should.
- Not financial advice. Paper trading only.
