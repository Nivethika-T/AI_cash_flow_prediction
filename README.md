# GramCash — AI Cash Flow Guardian for Rural Micro-Enterprises

**Theme:** AI for Rural Finance
**Problem statement:** AI-Driven Cash Flow Prediction & Risk Flagging System for Rural Micro Enterprises

GramCash turns a rural shopkeeper's daily passbook (khata) into a 14-day cash flow forecast, flags financial risks before they happen, and scores loan readiness — all running entirely in the browser, with no backend and no internet connection required after the page loads.

---

## The problem

Rural micro-enterprises — kirana stores, dairy farms, tailoring shops — run almost entirely on cash and memory. There's no forecasting, no early warning for a cash shortage, and no easy way for a lender to assess risk. A festival slump, a monsoon dip in supply, or an EMI due date can catch an owner by surprise.

## The solution

GramCash reads a business's transaction history the way an owner already thinks about it — as a passbook — and layers three things on top:

1. **A 14-day cash flow forecast**, so a shortage is visible days in advance instead of the day it happens.
2. **Automatic risk flags** for the patterns that actually cause rural cash crunches: shortage, high burn rate, irregular income, and missed loan repayments.
3. **A loan readiness score**, so the same forecast data can support a lending decision.

---

## Pages

| Page | What it does |
|---|---|
| **Home** | Introduces the problem and lists all tracked enterprises with a live risk badge on each. |
| **Dashboard** | Passbook ledger, current balance, an actual-vs-forecast chart, risk stamps, and a suggested action. |
| **Add entry** | Logs a new day's income/expense for any enterprise, with a live preview of the resulting balance before saving. |
| **Loan readiness** | A 0–100 cash flow health score, a factor breakdown (stability, expense discipline, trend, risk flags), and a suggested working-capital loan amount. |
| **How it works** | Plain-language explanation of the forecasting algorithm and risk rules. |

---

## How the AI forecast works

No cloud model and no external API calls — everything runs client-side in JavaScript, which matters for areas with patchy rural connectivity. The forecast is a lightweight, fully explainable pipeline rather than a black-box model:

1. **Trend** — linear regression over the last 21 days of net cash flow, to see whether the business is drifting up or down.
2. **Seasonality** — average net flow per day-of-week (e.g. market day, Sunday) computed from the full history, so recurring highs and lows repeat correctly in the forecast.
3. **Smoothing** — a weighted moving average over the last 10 days dampens one-off spikes so a single big sale doesn't distort the projection.

These three signals combine to project the daily cash balance for the next 14 days.

### Risk rules

| Risk | Trigger |
|---|---|
| Cash shortage | Forecasted balance dips below a ₹1,500 safety buffer within 14 days |
| High burn | Average expenses exceed 85% of average income over the last 14 days |
| Irregular income | Coefficient of variation of daily income over 30 days exceeds 0.5 |
| Loan repayment risk | A known upcoming due date (e.g. EMI) exceeds the projected balance on that date |

### Loan readiness score

A 0–100 score built from the same forecast data:

- Income stability (up to 30 pts) — lower day-to-day income variance scores higher
- Expense discipline (up to 30 pts) — lower expense-to-income ratio scores higher
- Cash flow trend (up to 20 pts) — positive 21-day trend scores higher
- Base credit (20 pts) — awarded for having a trackable transaction history
- Risk flag penalty — −15 per active high-risk flag, −7 per medium-risk flag

Score bands: **70+** Eligible · **45–69** Needs review · **below 45** Not recommended. The suggested loan amount is derived from average monthly net cash flow, scaled down by the score.

---

## Data

All transaction data is **simulated** for three sample rural enterprises (a grocery shop, a dairy farm, a tailoring shop), each with a different income pattern — steady daily trade, seasonal/monsoon dips, and festival-driven spikes — generated with a seeded random function so the numbers are reproducible on every load. Adding a new entry through the Add entry page appends real data to that enterprise's in-memory ledger for the rest of the session.

---

## Tech stack

- Plain HTML, CSS, and JavaScript — no build step, no dependencies to install
- [Chart.js](https://www.chartjs.org/) (loaded via CDN) for the forecast line chart
- Google Fonts: Rozha One (display), Inter (body), JetBrains Mono (figures)

## How to run

Open `gramcash.html` in any modern browser. That's it — no server, no install.

```
double-click gramcash.html
```

## File structure

```
gramcash.html   — the entire application (markup, styles, and logic in one file)
README.md       — this file
```

---

## Suggested demo flow (for a screen recording)

1. **Home** — state the problem, point out the risk badges already visible on each enterprise card.
2. **Dashboard** (Kirana store) — show the passbook, the actual-vs-forecast chart, and explain the dashed forecast line.
3. **Dashboard** (Dairy farm) — point out the loan repayment risk stamp tied to an upcoming EMI.
4. **Add entry** — log a transaction live, show the balance preview update, save it, and show the toast confirmation on the dashboard.
5. **Loan readiness** — switch between enterprises, show how the score, eligibility badge, and suggested loan amount change.
6. **How it works** — close on the explanation of the offline, explainable algorithm.

---

## Future improvements

- Persist ledger entries (currently reset on page reload)
- Support manual entry of known upcoming liabilities (loans, rent, supplier dues)
- Multi-language support for regional languages
- Export a readiness report as PDF for lender submission
- Replace simulated data with real transaction import (SMS/UPI parsing, POS integration)