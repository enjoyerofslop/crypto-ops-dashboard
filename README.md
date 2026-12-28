# Crypto Ops Dashboard — BTC & ETH

**Live: https://enjoyerofslop.github.io/crypto-ops-dashboard/**

Single-file, dependency-free dashboard. Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What it shows

- **Live BTC / ETH cards** — price (Kraken WebSocket, ~1s updates), 24h change, high/low, volume, market cap, 24h sparklines
- **Price chart** — 24H / 7D / 30D / 90D / 1Y; Line, Candles (+ volume), and normalized BTC vs ETH Overlay views; linear/log scale toggle; live last candle painted from WS ticks; hover tooltip, period change, volatility, RSI(14), SMA 7/20
- **Trailing returns** — 1h / 24h / 7d / 30d / 90d / YTD for both coins
- **BTC/ETH ratio**, Fear & Greed gauge (+ 30-day history sparkline), combined BTC+ETH market cap / volume
- **BTC Network** — block height, mempool size/count, fee rates (sat/vB) via mempool.space
- **Market Context** — total crypto market cap, 24h volume, BTC/ETH dominance, 24h market-cap change
- **Derivatives** — BTC/ETH perpetual mark price, funding (8h + annualised), open interest via Deribit
- **Order Book & Last Trades** — live Kraken WS book (depth 100, 5–50 levels shown, cumulative size/USD, depth bars, imbalance, cumulative-depth chart), trade tape (up to 50 stored, USD notional, buy/sell totals, VWAP, big-trade ★ flags, session CVD + sparkline, freeze toggle)
- **Settings** — display currency (USD/EUR/GBP via Frankfurter fx, CoinGecko fallback), dark/light theme, big-trade threshold, browser notifications for alerts, auto-refresh interval (all saved in `localStorage`)
- **Holdings calculator** — value, P/L vs avg cost, allocation (saved in `localStorage`)
- **Price alerts** — above/below triggers checked on every WS tick (~1s); toast + browser notification (saved in `localStorage`)
- **Source health bar** — status/latency for all six feeds, plus a header WS connected/reconnecting indicator
- **Shareable view** — coin/range/view/currency/theme encoded in the URL hash (`#coin=ETH&range=1y&view=candles&fiat=GBP&theme=light`); Copy link button
- Keyboard: `B` / `E` select coin, `1`–`5` ranges, `V` cycles chart view, `R` refresh, `P` pause

## Data sources (no API keys)

| Data | Primary | Fallback |
|---|---|---|
| Prices (live) | Kraken WS v1 (`wss://ws.kraken.com`) | Kraken REST ticker → CoinGecko |
| Candles | Kraken REST OHLC | CoinGecko |
| Market cap / 7d / 30d / global | CoinGecko (cached 5 min) | — |
| Fear & Greed | alternative.me (cached 10 min) | — |
| BTC mempool | mempool.space (cached 1 min) | — |
| Perpetuals | Deribit `public/get_order_book` (cached 1 min) | — |
| FX (EUR/GBP) | Frankfurter (cached 10 min) | CoinGecko |

CoinGecko has a circuit-breaker: after an HTTP 429, CoinGecko calls pause for 5 minutes so the free tier isn't hammered. If a source is rate-limited or geo-blocked, the dashboard falls back and keeps the last good data, marked stale.
Not financial advice.

## Possible next improvements (not yet built)

1. **More indicators** — Bollinger Bands, MACD, or EMA on the chart; signal shading.
2. **Export** — download holdings + alerts as JSON (shareable URL state already built).
3. **ETFs & on-chain** — BTC ETF flow (Farside, no API key), exchange whale alerts, BTC vs USD DXY correlation.
4. **PWA / offline** — manifest + service worker so it installs and keeps the last snapshot offline.
5. **Longer history** — 5Y chart range (needs paged OHLC fetches; Kraken caps at 720 candles/request).
