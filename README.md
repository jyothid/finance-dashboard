# Personal Finance Dashboard

A fast, mobile-friendly expense tracker that runs entirely in the browser: no server, no database, no sign-up.

**Live demo:** https://jyothi-finance-dashboard.netlify.app/

![Finance dashboard in dark mode: monthly overview, budget pace chart, spending by category and category budgets](screen_shot.png)

## Features
- **Monthly overview:** income, spending, balance and savings rate, each compared with last month
- **Budget pace chart:** cumulative spending against your monthly budget line, with a month-end projection
- **Category budgets:** progress meters with alerts at 80% and 100% of each budget
- **Interactive chart:** hover, tap or use arrow keys to see each day's spending and how far you are ahead of or behind your budget pace; click a day to list its transactions
- **Spending breakdown:** donut chart by category; hover to preview, click a slice or a budget bar to filter
- **Transactions:** add, edit, repeat and delete (with undo), plus search, filters (category, day, income/expense), sorting and removable filter chips
- **Smart entry:** start typing a note to reuse a past transaction; its category and amount are filled in
- **Savings goals:** progress rings, quick "add money" amounts, withdraw, undo, and a confetti burst when a goal is reached
- **Keyboard shortcuts:** `N` new transaction, `/` search, `Esc` clear filters, `Alt`+`←`/`→` change month
- **CSV import and export** so your data is portable
- **Private by design:** data is saved in your browser with `localStorage`
- Dark mode by default, with a light-mode toggle in the header; keyboard accessible, responsive down to 360px

## Tech
- HTML, CSS and vanilla JavaScript, with no frameworks or build step
- Hand-drawn SVG chart that redraws on resize (`ResizeObserver`)
- `Intl.NumberFormat` for Indian rupee formatting
- Built with AI-assisted development (Claude Code)

## Run locally
Open `index.html` in any browser.

## Deploy for free
- **Netlify:** drag this folder onto https://app.netlify.com/drop
- **GitHub Pages:** push to a repo, then Settings → Pages → Deploy from branch → `main` / root
