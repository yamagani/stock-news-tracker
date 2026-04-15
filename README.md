# Stock News Tracker

A self-contained, single-file stock news tracker that monitors 55 stocks across 12 sectors. Auto-refreshes every 15 minutes, detects alerts, scores sentiment, and supports desktop notifications — no build step required.

## Live Demo

Hosted on GitHub Pages: `https://<your-username>.github.io/stock-news-tracker/`

---

## Quick Start

1. **Download or clone this repo**
   ```
   git clone https://github.com/<your-username>/stock-news-tracker.git
   cd stock-news-tracker
   ```

2. **Open `index.html` in your browser** — no server, no build step needed.

3. *(Optional but recommended)* **Paste your free Finnhub API key** into the config box at the top of the app and click **Save Key**. Without a key the app falls back to Yahoo Finance RSS automatically.

---

## Getting a Free Finnhub API Key

1. Go to [https://finnhub.io](https://finnhub.io) and click **Get free API key**.
2. Sign up with an email address (no credit card required).
3. Copy the API key shown on your dashboard.
4. Paste it into the **API Configuration** box in the app and click **Save Key**.

The free tier allows 60 API calls/minute — plenty for this app, which staggers requests at 220 ms per ticker.

---

## News Sources

| Source | How Used | Notes |
|---|---|---|
| **Finnhub** | Primary (if API key set) | Official REST API, best coverage |
| **Yahoo Finance RSS** | Automatic fallback | No key required, works out of the box |
| **Seeking Alpha** | Last-resort fallback | Public/unofficial endpoint via allorigins proxy. Headlines only — full articles require a Seeking Alpha subscription. All results are clearly attributed and link back to seekingalpha.com |

---

## Features

- **55 stocks** across 12 sectors: Technology, Communication, Consumer Cyclical, Consumer Defensive, Financials, Healthcare, Industrials, Energy, Utilities, Real Estate, Materials, Growth
- **Auto-refresh** every 15 minutes with a live countdown timer
- **Sector tabs** and **per-ticker chips** to filter the feed instantly
- **Add custom tickers** that persist across sessions
- **Alert detection** — news containing keywords like FDA, earnings, upgrade, downgrade, acquisition, merger, SEC, recall, PDUFA, etc. are highlighted in amber
- **Sentiment scoring** — Positive / Negative / Neutral badge on every card
- **Alert banner** at the top when new alert-worthy news arrives
- **Desktop notifications** (browser permission required) for new alerts during auto-refresh
- **Browser tab badge** — title updates to `🔔 (N) Stock Alerts`
- **Dark / light mode** toggle, saved to localStorage
- **Export CSV** — download the current filtered feed as a spreadsheet
- **Fully persisted** — API key, custom tickers, muted tickers, and dismissed alerts survive browser restarts

---

## Customising the Watchlist

Open `index.html` in a text editor and find the `CONFIG.SECTORS` array near the top of the `<script>` tag. Each sector looks like this:

```js
{ id: 'tech', label: 'Technology', cls: 's-tech', tickers: ['NVDA','AAPL','MSFT','ORCL','AVGO'] },
```

- Add or remove tickers from the `tickers` array.
- Add a new sector object using one of the existing `cls` values or add a custom CSS class.

You can also add tickers at runtime through the **+ Add** input in the app — they are saved to `localStorage` and persist between sessions.

---

## Deploy to GitHub Pages (free hosting)

1. Push this repo to GitHub (see setup below).
2. In your GitHub repo, go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Choose `main` branch and `/ (root)` folder, then click **Save**.
5. GitHub will publish the app at `https://<your-username>.github.io/stock-news-tracker/` within a minute or two.

Or use the `gh` CLI:
```
gh repo create stock-news-tracker --public --source=. --push
gh api repos/<your-username>/stock-news-tracker/pages -X POST --field source='{"branch":"main","path":"/"}'
```

---

## Running Locally

Just open `index.html` in any modern browser. No Node.js, no npm, no build tool.

```
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

For desktop notifications to work, you need to serve the file from `localhost` or `https://`. A quick way:

```
npx serve .              # Node.js — serves on http://localhost:3000
python3 -m http.server   # Python — serves on http://localhost:8000
```

---

## Rate Limits & Best Practices

- The free Finnhub tier allows 60 requests/minute. With 55+ tickers, the app staggers requests at 220 ms each, completing a full refresh in ~12 seconds — comfortably within limits.
- The 15-minute refresh cycle means at most 4 full sweeps per hour (~220 Finnhub calls/hour), well under the free daily cap of 30,000.
- If you add many custom tickers, consider increasing `CONFIG.API_STAGGER_MS` in the JS config section.

---

## File Structure

```
stock-news-tracker/
├── index.html    ← entire app (HTML + inline CSS + inline JS)
├── README.md     ← this file
└── .gitignore
```

---

## License

MIT — free to use, fork, and modify.
