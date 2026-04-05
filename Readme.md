# StockSense — Global Market Intelligence

> Real-time global stock market analytics platform with AI-powered investment guidance.
> Deployable on GitHub Pages — zero build tools, zero npm, zero install.

![StockSense Dashboard](https://img.shields.io/badge/status-live-00ff88?style=flat-square&labelColor=0a0e1a)
![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-00bfff?style=flat-square&labelColor=0a0e1a)
![No Dependencies](https://img.shields.io/badge/dependencies-zero-00ff88?style=flat-square&labelColor=0a0e1a)
![License](https://img.shields.io/badge/license-MIT-white?style=flat-square&labelColor=0a0e1a)

---

## Overview

StockSense is a single-file, production-ready stock market dashboard that runs entirely in the browser. It tracks 75+ global stocks across 10 major exchanges, simulates live price updates, renders interactive historical charts, and includes an AI analyst powered by Claude (Anthropic API).

---

## Features

### Live Market Data
- **75+ global stocks** across NYSE, NASDAQ, LSE, TSE, SSE, HKEX, Euronext, NSE, BSE, ASX
- **Real-time price simulation** — random walk updates every 5 seconds with visual flash indicators
- **Scrolling ticker tape** — 25 live tickers with price and % change
- **Global market indices** — S&P 500, FTSE 100, Nikkei 225, Hang Seng, DAX, CAC 40, NIFTY 50, ASX 200, and more

### Exchange & Market Status
- **Live Open/Closed/Pre-Market status** per exchange, calculated from real UTC trading hours
- **Exchange filter tabs** — filter the stock grid by exchange instantly
- **World clock** — live time in New York, London, Tokyo, Hong Kong, and Mumbai

### Stock Cards & Detail View
- **Responsive stock grid** — auto-fill layout, works on all screen sizes
- **7-day sparkline** per card using Chart.js
- **Detail modal** with:
  - Interactive price chart (1D / 1W / 1M / 3M / 1Y / 5Y timeframes)
  - Full fundamentals table (P/E, EPS, Market Cap, Beta, 52W range, ROE, Dividend Yield, Analyst Target)
  - Analyst consensus bar (Strong Buy → Strong Sell)
  - 4 recent mock news headlines

### StockSense AI
- Conversational AI analyst powered by **Claude claude-sonnet-4-20250514**
- Detects stock tickers and company names in plain English
- Injects live stock data as context for accurate analysis
- Returns structured **Buy/Hold/Sell recommendations** with confidence %
- **API key stored in sessionStorage only** — never persisted, never hardcoded

### Design
- Terminal-inspired dark theme (`#0a0e1a` background, `#00ff88` green accent, `#00bfff` blue accent)
- Scanline texture overlay via CSS
- `Share Tech Mono` for data/numbers, `Exo 2` for UI text
- Full CSS animations — no JS animation libraries
- WCAG AA compliant color contrast

---

## Quick Start — GitHub Pages

1. **Create a public GitHub repository** (e.g. `stocksense`)
2. **Upload `index.html`** to the repository root
3. **Enable GitHub Pages:**
   - Go to `Settings` → `Pages`
   - Source: `Deploy from a branch`
   - Branch: `main` | Folder: `/ (root)`
   - Click **Save**
4. **Your app is live** at `https://YOUR_USERNAME.github.io/REPO_NAME`

> ⏱ GitHub Pages typically deploys within 1–2 minutes.

---

## Enabling StockSense AI

1. Get a free API key at [console.anthropic.com](https://console.anthropic.com)
2. In StockSense, click the **⚙ gear icon** (top right)
3. Paste your API key (starts with `sk-ant-`)
4. Click **Save Settings**

> 🔒 Your API key is stored in `sessionStorage` only. It is automatically cleared when the browser tab closes and is never sent anywhere except the Anthropic API.

---

## Local Development

No build step required. Simply open the file in your browser:

```bash
# Option 1: Direct file open
open index.html

# Option 2: Local server (recommended to avoid CORS issues with fonts)
npx serve .
# or
python3 -m http.server 8080
```

---

## File Structure

```
stocksense/
├── index.html        # Entire application — HTML + CSS + JS in one file
├── README.md         # This file
└── REQUIREMENTS.md   # Full technical specification
```

---

## Data & Exchanges Covered

| Exchange | Region | Currency | Stocks |
|---|---|---|---|
| NYSE | United States | USD ($) | JPM, BAC, WMT, XOM, KO, DIS, PFE, GS |
| NASDAQ | United States | USD ($) | AAPL, MSFT, NVDA, GOOGL, META, AMZN, TSLA, NFLX, AMD, INTC, PYPL |
| LSE | United Kingdom | GBP (£) | HSBA, BP, RIO, AZN, SHEL, ULVR |
| TSE | Japan | JPY (¥) | 7203, 6758, 9984, 6861, 8306 |
| SSE | China | CNY (¥) | 601318, 601988, 600519, 601857 |
| HKEX | Hong Kong | HKD (HK$) | 0700, 0941, 0005, 1299, 0388 |
| Euronext | Europe | EUR (€) | ASML, LVMH, SAN, AIR, TTE |
| NSE | India | INR (₹) | RELIANCE, TCS, INFY, HDFCBANK, WIPRO |
| BSE | India | INR (₹) | SENSEX, ITC |
| ASX | Australia | AUD (A$) | BHP, CBA, CSL, RIO, WES |

---

## Technical Architecture

| Concern | Solution |
|---|---|
| Charts | Chart.js 4.4.1 (CDN) |
| Fonts | Google Fonts (`Share Tech Mono`, `Exo 2`) |
| AI | Anthropic API (`claude-sonnet-4-20250514`) |
| State | Vanilla JS module pattern |
| Routing | None — single view with modals |
| Data persistence | `sessionStorage` (API key only) |
| Price updates | `setInterval` random walk (5s) |
| Chart data | Seeded LCG procedural generation |
| Animations | CSS keyframes only |
| Build | None — static HTML |

---

## Browser Support

| Browser | Supported |
|---|---|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Edge 90+ | ✅ |
| Mobile Safari | ✅ |
| Chrome Android | ✅ |

---

## Responsive Breakpoints

| Breakpoint | Layout |
|---|---|
| 375px | Single column grid, simplified header |
| 768px | Multi-column grid, clock hidden |
| 1280px | Full layout, all features visible |
| 1920px+ | Extended padding, larger grid columns |

---

## Disclaimer

> StockSense uses **simulated market data** for educational and demonstration purposes only. All prices, historical data, and AI analysis are not real and should not be used for actual investment decisions. Always consult a qualified financial advisor before investing. Past performance does not guarantee future results.

---

## License

MIT — free to use, modify, and deploy.