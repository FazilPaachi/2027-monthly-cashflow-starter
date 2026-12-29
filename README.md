# Free 2027 Monthly Cashflow Starter (Google Sheets, Excel & Notion)

A lightweight, **100% free** starter template + copy-paste formula cheatsheet for tracking monthly income, expenses, savings rate, and budget status in 2027 — no paid apps or sign-ups required.

---

## What's Inside This Free Repo
- **`2027-monthly-cashflow-starter.csv`** — Clean 1-tab starter ledger with realistic Jan 2027 sample rows (import straight into Google Sheets, Excel, or Notion).
- **`formulas-cheatsheet.md`** — Copy-paste Excel & Google Sheets formulas (`SUMIFS`, dynamic `"All 2027"` vs single-month toggle, `Savings Rate %`, `REPT` progress bars, `IFERROR`).
- **`notion-formula-2.0-snippets.md`** — 4 free-plan Notion Formula 2.0 snippets (budget status badges, `% Used` bar, goal status, habit progress bar).

## Quick Setup (2 Minutes)
1. Download or copy **`2027-monthly-cashflow-starter.csv`**.
2. Open a blank Google Sheet → **File → Import → Upload** (or open directly in Excel).
3. Add a `Month` helper column (`G2`):
   ```excel
   =IF(A2="","",TEXT(A2,"mmm-yyyy"))
   ```
4. Paste the summary formulas from [`formulas-cheatsheet.md`](./formulas-cheatsheet.md) into a small KPI strip at the top (or a second tab).
5. Clear the sample Jan 2027 rows and log your own numbers in 2 minutes a day.

## Currency Tip
Numbers are currency-neutral (`₹`, `$`, `€`, `£`, `AED`). Select the `Amount` column and press **Format → Number → Currency** to display your preferred symbol.

---

## Want the Full Pre-Built 5-Tab System?
If you'd rather skip wiring tabs, charts, and dropdowns yourself, the complete **2027 Personal Finance & Goal OS (v1.0)** includes:
- 5 styled tabs (`Dashboard`, `Transactions` with 500 ready rows, `Monthly Budget` matrix, `Habits & Goals`, `Setup & FAQ`) — **1,009 verified formulas & 8 dropdowns**
- Embedded 12-month Income vs Expenses vs Savings column chart
- Optional 1-click Google Apps Script (`SPARKLINE()` bars + native Sheets chart rebuild)
- Full Notion OS pack (Command Center + 4 importable CSV databases + 8 Formula 2.0 snippets)
- 3-minute Quick Start guide

👉 **Live preview & instant download:** [https://wondrous-kulfi-ba7dad.netlify.app](https://wondrous-kulfi-ba7dad.netlify.app) *(₹349 UPI / $15 Global, one-time)*

---

*MIT License — free to use, modify, and share this starter pack.*
