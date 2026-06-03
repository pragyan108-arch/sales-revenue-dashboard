# Sales & Revenue Analysis Dashboard

A fully interactive, single-file web dashboard for analyzing sales and revenue data. Built with HTML, CSS, and JavaScript — no backend or installation required.

## Features

- **KPI Cards** — Total Revenue, Total Orders, Average Order Value, Profit Margin
- **Monthly Revenue Trend** — Line/Bar chart with Revenue vs Target comparison
- **Revenue by Category** — Doughnut chart showing category-wise share
- **Top Performing Products** — Ranked table with revenue share progress bars
- **Sales by Region** — Bar chart for regional revenue distribution
- **Filters / Slicers** — Filter by Quarter, Category, and Region (all charts update live)
- **CSV Import** — Upload your own Excel-exported CSV; columns are auto-detected
- **CSV Export** — Download the currently filtered data

## How to Use

1. Open `index.html` in any browser — it works offline
2. Sample data (60 records, 5 categories, 4 regions, full year) is loaded by default
3. Use the filter dropdowns to slice data by Period / Category / Region
4. Click **Import CSV** (sidebar) to load your own data
5. Click **Export CSV** to download filtered data

## CSV Format (for Import)

Your CSV should have columns similar to these names (case-insensitive):

| Column | Accepted Names |
|--------|---------------|
| Month  | month, date, period |
| Product | product, item, name |
| Category | category, type, dept |
| Region | region, area, zone |
| Units | unit, qty, quantity |
| Revenue | revenue, sales, amount, total |
| Cost | cost, expense, cogs |
| Quarter | quarter, q |

## Tech Stack

- **Chart.js 4.4** — All charts
- **PapaParse 5.4** — CSV parsing
- **Google Fonts** — Syne + DM Sans
- Pure HTML/CSS/JS — zero frameworks, zero build tools

## Project Structure

```
sales-dashboard/
└── index.html   ← entire app in one file
└── README.md    ← this file
```

## Submission Info

**Task:** Sales & Revenue Analysis Dashboard  
**Platform:** Thiranex  
**Outcome:** Data visualization, KPI tracking, business insight generation
