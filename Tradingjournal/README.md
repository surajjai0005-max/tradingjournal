# 📊 Trading Journal — Single File Web App

A fully offline, single-file trading journal web app. No server, no database, no install.  
Just open `TradingJournal.html` in any browser and start logging trades.  
All data is saved **locally on your PC** using `localStorage`.

---

## 🚀 Live Demo (GitHub Pages)

> After uploading to GitHub, enable **Settings → Pages → Deploy from `main` branch**  
> Your app will be live at: `https://<your-username>.github.io/<repo-name>/TradingJournal.html`

---

## ✨ Features

### 🏦 Multi-Account Support
- Create unlimited accounts (Zerodha, Forex, Crypto, Prop Firm, Paper Trading…)
- Each account has its own trades, rules, and color
- **"All Accounts" combined view** — see all trades & stats in one dashboard
- Switch accounts instantly from the navbar

### 📋 Dashboard
- 10 live stat cards: Total Trades, Wins, Losses, Win Rate, P&L, Avg R:R, Best/Worst Trade, Rules Followed %, Streak
- P&L Per Trade bar chart
- Equity Curve line chart
- Recent Trades table
- Filter by: All Time / Today / This Week / This Month / This Year

### ➕ Add Trade
- Symbol, Setup/Strategy, Date & Time, Side (Long/Short), Lot Size
- Entry, Exit, Stop Loss, Take Profit
- **Auto-calculates P&L and R:R ratio**
- Outcome selector (Win / Loss / Break Even)
- Star rating (1–5)
- Rules checklist (links to your custom rules)
- Emotional state tracker
- Market condition tracker
- Pre-trade notes & post-trade review
- **Screenshot support**: Upload, Drag & Drop, or Ctrl+V paste

### 📖 Journal
- Full trade log with search & filters
- Filter by outcome, side, sort order
- Click any row → full detail modal with screenshots
- Add/remove screenshots directly from detail view
- Export to **CSV** or **JSON**

### 📈 Analytics
- Win/Loss/BE doughnut chart
- Trades by Day of Week bar chart
- Trades by Hour of Day bar chart
- Full Equity Curve
- P&L breakdown by Symbol
- P&L breakdown by Setup

### 🧠 Insights (Auto-Analysis)
- **Trader Score** (0–100) based on your data
- **Day-of-Week heatmap** — which days make/lose you money
- **Hour-of-Day heatmap** — best & worst trading hours
- **Long vs Short** performance comparison
- **Setups ranked** by P&L + win rate
- **Symbols ranked** by P&L
- **Session performance** (Asian / London / New York)
- **Emotion vs Performance** table
- **Market Condition** analysis
- **Monthly P&L** bar chart
- **Auto-generated tips** — personalized insights from your trade data

### 📜 My Rules
- 4 categories: Entry, Exit, Risk Management, Psychology
- Rules sync to the trade checklist when logging
- Per-account rules

---

## 📁 Files

```
TradingJournal.html   ← The entire app (open this in your browser)
README.md             ← This file
```

---

## 💾 Data Storage

All data is saved in your browser's `localStorage` under the key `tj_v2`.  
**Data stays on your PC only** — nothing is sent to any server.

### Backup your data
- Use **Export JSON** in the Journal page to save a full backup
- Keep this file safe — it contains all your trades and account data

### Restore data
- Open browser DevTools → Console
- Run: `localStorage.setItem('tj_v2', '<paste your JSON here>')`
- Refresh the page

---

## 🖥️ How to Use

1. Download `TradingJournal.html`
2. Open it in Chrome, Firefox, Edge, or any modern browser
3. Create your first account
4. Start logging trades!

> **Tip:** Bookmark the file path or pin the tab for quick access.

---

## 📸 Screenshots

| Dashboard | Insights | Trade Detail |
|-----------|----------|--------------|
| Stats, charts, recent trades | Auto heatmaps & analysis | Full trade info + screenshots |

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Vanilla HTML/CSS/JS | Everything — no framework |
| Chart.js 4.4.1 | All charts (via CDN) |
| Google Fonts | JetBrains Mono + Syne |
| localStorage | Data persistence |

> **Offline note:** Chart.js and fonts load from CDN. For fully offline use, download them and update the `<script>` and `<link>` tags to use local paths.

---

## 🔒 Privacy

- 100% client-side — no data ever leaves your browser
- No analytics, no tracking, no ads
- Works completely offline after first load (except CDN fonts/charts)

---

## 📝 License

MIT License — free to use, modify, and distribute.

---

Made with ❤️ for traders who want to take their journaling seriously.
