<h1 align="center">💸 ExpenseFlow</h1>
<p align="center"><b>A clean, private expense tracker that runs entirely in your browser.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/No%20Backend-100%25%20Client--Side-2E9EF7?style=flat-square" />
  <img src="https://img.shields.io/badge/Storage-localStorage-22c55e?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" />
</p>

No sign-up. No server. No database. No tracking. Your transactions are stored only in your own browser's `localStorage` — open the page, add a transaction, close the tab, come back tomorrow and it's still there. Nothing ever leaves your device.

## 📸 Preview

![ExpenseFlow preview](preview.svg)

## ✨ Features

- 💰 **Track income & expenses** — quick add form with category, date, and an optional note
- 📊 **Spending breakdown** — a live donut chart showing where your money goes by category
- 🔍 **Filter** transactions by all / income / expenses
- 🗑️ **Delete** individual transactions, or clear everything at once
- ⬇️ **Export to CSV** — take your data with you any time, no lock-in
- 🌙 Clean dark-mode interface, fully responsive on mobile
- ⚡ Zero dependencies, zero build step — a single HTML file

## 🚀 Try it

Just open `index.html` in any browser — no install, no build, no server:

```bash
git clone https://github.com/maroofsangi/expenseflow.git
cd expenseflow
open index.html   # or just double-click it
```

Or enable GitHub Pages on this repo (Settings → Pages → Deploy from branch) to get a shareable live link.

## 🛠️ Tech

Plain HTML, CSS, and JavaScript. No frameworks, no npm install, no build tooling — the whole app is one file that works offline. Categories, totals, and the chart are all computed client-side from data in `localStorage`.

## 📄 License

MIT — see [LICENSE](LICENSE).

---

Built by [Maroof Ahmed](https://github.com/maroofsangi).
