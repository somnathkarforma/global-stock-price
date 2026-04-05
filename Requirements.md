# StockSense — Technical Requirements Specification

**Version:** 1.0.0  
**Date:** 2025  
**Type:** Single-page static web application  
**Deployment target:** GitHub Pages (and any static host)

---

## 1. Project Overview

StockSense is a production-ready, enterprise-grade, single-file (`index.html`) global stock market analytics platform. It requires zero build tools, zero npm, and zero server-side infrastructure. All logic, styles, and markup are inline within a single HTML file, making it trivially deployable to any static hosting service.

---

## 2. Functional Requirements

### FR-01: Header & Navigation
- **FR-01.1** Display the StockSense logo (inline SVG candlestick + text) in the page header
- **FR-01.2** Show a live "MARKETS LIVE" pulsing badge indicating real-time data
- **FR-01.3** Display world clocks for 5 timezones: New York, London, Tokyo, Hong Kong, Mumbai — updating every second
- **FR-01.4** Provide a settings gear icon button that opens the API key configuration modal
- **FR-01.5** Header must be sticky (fixed to top) and remain visible during scroll

### FR-02: Ticker Tape
- **FR-02.1** Display a continuously scrolling horizontal ticker tape below the header
- **FR-02.2** Show at minimum 25 global tickers with symbol, price, and % change
- **FR-02.3** Color-code tickers: green for gains, red for losses
- **FR-02.4** Implement scrolling via CSS animation (not deprecated `<marquee>` element)
- **FR-02.5** Ticker data must refresh/update every 5 seconds alongside live simulation

### FR-03: Market Indices Overview
- **FR-03.1** Display tiles for 10 major global indices: S&P 500, NASDAQ 100, FTSE 100, Nikkei 225, Shanghai Composite, Hang Seng, CAC 40, NIFTY 50, ASX 200, DAX 40
- **FR-03.2** Each tile shows: index name, current value, % change (with directional arrow), and exchange status
- **FR-03.3** Tile glow intensity must scale proportionally to magnitude of % change
- **FR-03.4** Display Open / Closed / Pre-Market status per index based on real UTC trading hours

### FR-04: Exchange Status
- **FR-04.1** Calculate exchange open/closed/pre-market status dynamically from UTC time
- **FR-04.2** Support all 10 exchanges with correct UTC trading window for each
- **FR-04.3** Account for weekends (Saturday and Sunday = CLOSED for all exchanges)
- **FR-04.4** Status labels: `OPEN` (green), `CLOSED` (red), `PRE-MKT` (yellow)

### FR-05: Exchange Filter Tabs
- **FR-05.1** Render a tab bar with: ALL, NYSE, NASDAQ, LSE, TSE, SSE, HKEX, Euronext, NSE/BSE, ASX
- **FR-05.2** Clicking a tab filters the stock grid to show only stocks from that exchange
- **FR-05.3** NSE/BSE tab must show both NSE and BSE stocks together
- **FR-05.4** Active tab must be visually distinguished with accent color and background
- **FR-05.5** Tabs must be keyboard-navigable with ARIA roles

### FR-06: Stock Search
- **FR-06.1** Provide a text search input above the stock grid
- **FR-06.2** Search must filter in real-time (on every keystroke) by ticker symbol OR company name
- **FR-06.3** Search is case-insensitive
- **FR-06.4** Empty search shows all stocks (within current exchange filter)
- **FR-06.5** Show "no results" message when no stocks match

### FR-07: Stock Grid
- **FR-07.1** Display all stocks in a responsive CSS grid (`auto-fill`, `minmax(280px, 1fr)`)
- **FR-07.2** Each card must display: ticker symbol, company name, exchange badge, current price, % change, volume/market cap, P/E ratio, 7-day sparkline
- **FR-07.3** Prices and % changes must update in real-time (every 5 seconds)
- **FR-07.4** Cards must flash green/red on price update to indicate direction
- **FR-07.5** Cards are clickable (click or Enter key) and open the detail modal
- **FR-07.6** Cards must show correct currency symbol per exchange (USD, GBP, JPY, CNY, HKD, EUR, INR, AUD)
- **FR-07.7** Display stock count for current filter

### FR-08: Stock Sparklines
- **FR-08.1** Each stock card displays a 7-day mini line chart using Chart.js
- **FR-08.2** Sparklines are generated procedurally using a seeded LCG random number generator keyed to the ticker symbol
- **FR-08.3** Sparkline color: green if current price ≥ start price, red otherwise
- **FR-08.4** Sparklines have no axes, labels, or tooltips — visual only
- **FR-08.5** Charts are destroyed and re-created when the grid re-renders to prevent memory leaks

### FR-09: Detail Modal
- **FR-09.1** Clicking a stock card opens a full-screen overlay modal
- **FR-09.2** Modal displays: ticker, company name, exchange, current price, change amount and %
- **FR-09.3** Interactive price history chart with timeframe selector: 1D, 1W, 1M, 3M, 1Y, 5Y
- **FR-09.4** Chart renders via Chart.js with proper x/y axis labels and styled tooltip
- **FR-09.5** Fundamentals table (two-column layout): P/E Ratio, EPS, Market Cap, Beta, 52W High, 52W Low, Dividend Yield, ROE, Analyst Target, Exchange
- **FR-09.6** Analyst consensus visual bar (5 segments: Strong Buy, Buy, Hold, Sell, Strong Sell) scaled to analyst count proportions
- **FR-09.7** 4 recent news items per stock (mock, generated from templates keyed by ticker)
- **FR-09.8** Modal closes on: close button click, backdrop click, ESC key press
- **FR-09.9** Modal traps scroll (body overflow hidden while open)
- **FR-09.10** Price in modal updates in real-time during live simulation

### FR-10: Live Price Simulation
- **FR-10.1** Implement `startLiveSimulation()` using `setInterval` at 5000ms intervals
- **FR-10.2** Each tick applies a random walk of ±0.05%–0.5% to every stock's live price
- **FR-10.3** Use a seeded random source combining `Date.now()` XOR ticker seed for variance
- **FR-10.4** Update DOM elements directly via `data-ticker` attributes (not full re-render) for performance
- **FR-10.5** Trigger flash-up / flash-down CSS animation on price change

### FR-11: StockSense AI Panel
- **FR-11.1** Display a fixed-position AI chat panel at the bottom-right of the screen
- **FR-11.2** Panel is collapsible via a header click/tap with toggle icon
- **FR-11.3** Chat interface with message history, user input field, and Send button
- **FR-11.4** On send: extract ticker/company from user message, inject live stock data as system context
- **FR-11.5** Call Anthropic API (`/v1/messages`, model: `claude-sonnet-4-20250514`)
- **FR-11.6** Show typing indicator (animated dots) while awaiting response
- **FR-11.7** Render AI responses with basic markdown parsing: bold, italic/emphasis, bullet lists, line breaks
- **FR-11.8** Display token usage count below each AI response
- **FR-11.9** If no API key is set, show a friendly inline notice with link to settings
- **FR-11.10** Maintain conversation history (last 20 messages) for multi-turn context
- **FR-11.11** Display 5 suggested prompt chips that pre-fill the input
- **FR-11.12** Welcome message shown on load explaining capabilities and API key status
- **FR-11.13** Handle API errors gracefully with inline error messages (no unhandled exceptions)

### FR-12: Settings Modal
- **FR-12.1** Settings modal opens from the gear icon in the header
- **FR-12.2** API key input field (type=password) for Anthropic API key
- **FR-12.3** On save: store key in `sessionStorage` under key `ss_api_key`
- **FR-12.4** Key must NOT be hardcoded in source
- **FR-12.5** Clear note that key is stored in sessionStorage only (cleared on tab close)
- **FR-12.6** Modal closes on: Save, Cancel, backdrop click, ESC key

---

## 3. Non-Functional Requirements

### NFR-01: Performance
- **NFR-01.1** Initial page load must render without blocking — all JS executes after DOM ready
- **NFR-01.2** Live simulation DOM updates use direct element targeting (no full grid re-render)
- **NFR-01.3** Chart instances are properly destroyed before recreation to prevent memory leaks
- **NFR-01.4** Sparkline rendering deferred with `requestAnimationFrame` to avoid layout thrashing
- **NFR-01.5** `useMemo`-equivalent: historical data generation is called once per modal open, not on every frame

### NFR-02: Reliability
- **NFR-02.1** Zero JavaScript errors in browser console under normal operation
- **NFR-02.2** All API calls wrapped in try/catch with graceful fallback messages
- **NFR-02.3** No unhandled promise rejections
- **NFR-02.4** Application must remain functional even without an API key (AI features disabled gracefully)
- **NFR-02.5** Chart.js instances managed safely — existence checked before destroy

### NFR-03: Security
- **NFR-03.1** No API keys hardcoded in source
- **NFR-03.2** API key stored in `sessionStorage` only (not `localStorage`, not cookies)
- **NFR-03.3** No external data requests except: Google Fonts (CSS/fonts), Chart.js CDN, Anthropic API (user-initiated)
- **NFR-03.4** No eval(), no innerHTML from untrusted user input (AI responses are rendered in controlled DOM nodes)
- **NFR-03.5** Content Security Policy compatible (no inline event handlers on HTML elements — all listeners set via JS)

### NFR-04: Accessibility
- **NFR-04.1** WCAG 2.1 AA compliant color contrast on all visible text
- **NFR-04.2** All interactive elements have `:hover`, `:focus`, and `:active` visual states
- **NFR-04.3** Focus outlines visible using 2px accent-color outline
- **NFR-04.4** Semantic HTML5 elements: `<header>`, `<main>`, `<footer>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<dialog>`
- **NFR-04.5** ARIA labels on all icon buttons
- **NFR-04.6** Modals use `role="dialog"`, `aria-modal="true"`, `aria-labelledby`
- **NFR-04.7** Stock cards keyboard-navigable with Enter/Space to open detail
- **NFR-04.8** Exchange tabs implement `role="tablist"`, `role="tab"`, `aria-selected`
- **NFR-04.9** Live regions (`aria-live="polite"`) on AI chat and world clocks
- **NFR-04.10** Decorative SVGs have `aria-hidden="true"`

### NFR-05: Responsiveness
- **NFR-05.1** Fully functional at 375px (mobile), 768px (tablet), 1280px (desktop), 1920px (wide)
- **NFR-05.2** AI panel is full-width on mobile
- **NFR-05.3** Timezone clocks hidden on screens < 768px
- **NFR-05.4** Fundamentals table collapses to single column on mobile
- **NFR-05.5** No horizontal overflow at any breakpoint

### NFR-06: Browser Compatibility
- **NFR-06.1** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **NFR-06.2** No use of bleeding-edge APIs (e.g., no CSS Houdini, no top-layer API)
- **NFR-06.3** `backdrop-filter` used with `-webkit-` prefix fallback
- **NFR-06.4** CSS Grid and Flexbox used (universally supported in target browsers)
- **NFR-06.5** ES2020 JS features maximum (optional chaining, nullish coalescing) — no ESNext-only syntax

### NFR-07: Maintainability
- **NFR-07.1** Source code is unminified and human-readable
- **NFR-07.2** Each major section delimited by clear comment headers
- **NFR-07.3** Magic numbers extracted to named constants or CSS variables
- **NFR-07.4** All stock data in a single `STOCK_DB` array — easy to extend
- **NFR-07.5** Deployment instructions included in HTML comment at file bottom

---

## 4. Data Requirements

### DR-01: Stock Database
- Minimum 70 stocks across all 10 exchanges
- Required fields per stock: `ticker`, `name`, `exchange`, `price`, `currency`, `pe`, `eps`, `mktCap`, `beta`, `roe`, `div`, `hi52`, `lo52`, `target`, `analystSB`, `analystB`, `analystH`, `analystS`, `analystSS`
- All numerical values must be realistic (sourced from publicly available approximate figures)
- All exchanges must have minimum 4 stocks

### DR-02: Indices Database
- 10 major global indices
- Required fields: `name`, `index` (code), `exchange`, `value`, `chg` (% day change)

### DR-03: Historical Data
- Generated procedurally per ticker per timeframe using seeded LCG RNG
- Seeded by: `stringToSeed(ticker + timeframe)` for consistency across renders
- Timeframes: 1D (78 points), 1W (35), 1M (30), 3M (63), 1Y (52), 5Y (60)
- Drift toward current price to ensure realistic convergence

### DR-04: News Data
- 8 generic headline templates
- 4 headlines generated per stock per modal open
- Seeded by `stringToSeed(ticker + 'news')` for consistency
- Fields: `headline` (ticker-prefixed), `source`, `time` (relative)

---

## 5. External Dependencies

| Dependency | Version | Source | Purpose |
|---|---|---|---|
| Chart.js | 4.4.1 | cdnjs.cloudflare.com | All charts (sparklines, modal chart) |
| Share Tech Mono | Latest | fonts.googleapis.com | Monospace data/number font |
| Exo 2 | Latest | fonts.googleapis.com | UI sans-serif font |
| Anthropic API | 2023-06-01 | api.anthropic.com | StockSense AI responses |

No other external dependencies. No npm packages. No build tools.

---

## 6. API Integration

### Anthropic API
- **Endpoint:** `https://api.anthropic.com/v1/messages`
- **Method:** POST
- **Model:** `claude-sonnet-4-20250514`
- **Max tokens:** 1000
- **Auth header:** `x-api-key: {user_provided_key}`
- **Version header:** `anthropic-version: 2023-06-01`
- **Browser header:** `anthropic-dangerous-direct-browser-calls: true`
- **Context injection:** Live stock data appended to user message when ticker detected
- **System prompt:** Defines StockSense AI as structured investment analyst with Buy/Hold/Sell output format
- **History:** Last 20 messages maintained in `state.aiHistory` array

---

## 7. CSS Architecture

### Design Tokens (CSS Custom Properties)
All colors, shadows, radii, and transitions defined as CSS variables in `:root`.

### Naming Convention
- Layout: `#id-section`, `#id-grid`, `.id-item`
- BEM-inspired components: `.card-top`, `.card-price`, `.modal-header`
- State modifiers: `.active`, `.open`, `.collapsed`, `.up`, `.down`
- Animation classes: `.fade-in`, `.slide-up`, `.flash-up`, `.flash-down`

### Animation System
All animations defined as `@keyframes` and applied via CSS classes. JavaScript adds/removes classes only; never sets inline animation properties.

---

## 8. JavaScript Architecture

### Module Pattern
All code wrapped in an IIFE-like `'use strict'` block. No global scope pollution except what's necessary for the `openSettings()` function referenced in AI markup.

### State Management
Single `state` object containing:
- `activeExchange` — current tab filter
- `searchQuery` — current search string
- `stocks[]` — stock array with live prices
- `indices[]` — index array
- `sparklineCharts{}` — Chart.js instance registry
- `modalChart` — active modal Chart.js instance
- `modalTicker` — ticker of currently open modal
- `modalTimeframe` — selected timeframe in modal
- `apiKey` — Anthropic API key
- `aiHistory[]` — AI conversation history
- `aiCollapsed` — AI panel collapse state

### Event Binding
All event listeners bound in `bindEvents()` called from `init()`. No inline `onclick` attributes.

### Initialization Order
```
init()
  ├── renderIndices()
  ├── renderExchangeTabs()
  ├── renderStockGrid()
  │     └── renderSparkline() × N  (via requestAnimationFrame)
  ├── renderTickerTape()
  ├── renderAIChips()
  ├── initAIWelcome()
  ├── bindEvents()
  ├── updateClocks() + setInterval(1000)
  └── startLiveSimulation() → setInterval(5000)
```

---

## 9. Exchange Trading Hours (UTC)

| Exchange | Open (UTC) | Close (UTC) | Pre-Market |
|---|---|---|---|
| NYSE | 14:30 | 21:00 | 14:00 |
| NASDAQ | 14:30 | 21:00 | 14:00 |
| LSE | 08:00 | 16:30 | 07:00 |
| TSE | 00:00 | 06:30 | 23:00 (prev) |
| SSE | 01:30 | 07:00 | 01:00 |
| HKEX | 01:30 | 08:00 | 01:00 |
| Euronext | 08:00 | 16:30 | 07:30 |
| NSE/BSE | 03:45 | 10:00 | 03:15 |
| ASX | 23:00 | 05:30 | 22:30 |

All exchanges: CLOSED on Saturday and Sunday (UTC).

---

## 10. Deployment Checklist

- [ ] Single `index.html` file in repository root
- [ ] Repository is **public** (required for free GitHub Pages)
- [ ] GitHub Pages enabled: Settings → Pages → branch: main, folder: /
- [ ] Verify app loads at `https://username.github.io/repo-name`
- [ ] Enter API key via ⚙ settings icon for AI features
- [ ] Confirm live price simulation running (prices changing every ~5s)
- [ ] Test on mobile (375px) and tablet (768px)
- [ ] Test in Chrome, Firefox, and Safari
- [ ] Verify AI panel sends messages and receives responses

---

## 11. Known Limitations & Notes

1. **Data is simulated** — All prices and historical data are procedurally generated. No real market data API is used.
2. **Exchange status is timezone-based** — The open/closed calculation uses UTC offsets and does not account for public holidays.
3. **AI analysis is educational** — StockSense AI responses are AI-generated and should not be used for real investment decisions.
4. **API key required for AI** — Without an Anthropic API key, the AI panel displays a notice but all other features remain fully functional.
5. **No persistence** — Watchlists, preferences, and API keys are cleared when the session ends.
6. **Chart data consistency** — Seeded RNG ensures chart data is the same across page loads for a given ticker/timeframe combination.