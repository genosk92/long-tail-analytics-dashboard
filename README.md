# Long Tail Radar — Solana Tokens & Tokenized Stocks

Live analytics dashboard for the long tail of Solana: tokenized stocks, small-cap
Solana-ecosystem tokens, and trending coins — powered by the CoinGecko API.

Built for the **Long Tail — CoinGecko API Hackathon on Solana** (1–15 Dec 2026),
track **Analytics, data and media**.

- **Live demo:** https://muse.ai/s/long-tail-analytics-dashboard-dxz709xrykxu7xn/Ri2AYtOiNMh_k58Y-qquHWtPzs9N1jTRHJmZGcKl6LY
- **Hackathon listing:** https://superteam.fun/earn/hackathon/long-tail/

## What it does

- **Tokenized Stocks** — live prices, 24h change, 7-day sparklines, market cap and
  volume for tokenized stocks trading on Solana (xStocks, bStocks, Ondo and more).
- **Solana Long Tail explorer** — Solana-ecosystem tokens with market-cap filters
  (All / under $100M / under $10M) to surface small-cap opportunities.
- **Trending** — live trending coins from CoinGecko.
- **Token detail** — 7-day price chart, 24h high/low, market stats, link to CoinGecko.
- **Search** any token, **60-second auto-refresh**, and a clearly labelled
  sample-data fallback when the API rate-limits.

## How to run

No build step, no server, no API key. Just open the file:

```bash
open long-tail-analytics-dashboard.html
```

or serve it with any static host (GitHub Pages, Netlify, Vercel...).

## Data & attribution

All market data comes live from the CoinGecko **keyless public API**
(`https://api.coingecko.com/api/v3`) — no API key exists anywhere in the code, so
nothing can leak.

Every screen that shows data carries the **"Data by CoinGecko API"** attribution,
as required by the hackathon rules.

## Why it matters

Tokenized stocks and long-tail Solana tokens are fragmented across issuers
(xStocks, bStocks, Ondo, Remora...) with no single live view. Long Tail Radar
puts them in one live dashboard — with the long tail, not just the top 10,
front and center.

## Tech

Single self-contained HTML file (~55 KB): HTML + CSS + vanilla JS, no framework,
no dependencies, no build. Fetches the CoinGecko keyless public API directly
from the browser (CORS-enabled).
