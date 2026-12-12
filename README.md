# MarketMind AI

Android-first, installable Forex analysis dashboard for HFM MT5 users.

## Current build
- Progressive Web App (PWA), usable in Android Chrome and installable from the browser menu.
- External market candles via a user-supplied Twelve Data API key.
- H1 trend + M15/M30 technical checks; outputs BUY, SELL, or WAIT candidates.
- Position-size calculator with a strict 0.5% per-trade planning ceiling and broker-minimum-volume rejection.
- Local trade journal and optional browser alerts.
- **Analysis and manual planning only.** It does not connect to HFM, read account balances, send orders, or run automated execution.

## First use
1. Open the GitHub Pages site over HTTPS.
2. Create a free market-data account with a supported provider and obtain an API key.
3. Paste the key into the dashboard and save it. It is stored in local browser storage on this device.
4. Start with EUR/USD. Review the H1 and M15 alignment.
5. Check the position-size calculator. If it says REJECT, do not trade.
6. Verify the quote, spread, pip value, minimum volume, volume step and stop rules inside HFM MT5 before any manual order.

## Important limits
- Provider data is not HFM's broker bid/ask feed and may be delayed or quota-limited.
- The technical score is not a probability of winning and is not a promise of profitability.
- At a $100 balance, a 0.5% risk budget is $0.50. If HFM's minimum trade size risks more than that, the correct output is no trade.
- No live trading credentials, API tokens for order execution, or automatic-order bridge are included.
- The local journal and saved API key stay in this browser unless browser data is cleared.

This is educational software, not financial advice.