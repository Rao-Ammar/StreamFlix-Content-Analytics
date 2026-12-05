# StreamFlix Content Analytics

Data analytics project for a fictional streaming service, StreamFlix: roughly 979,000 records across 6 linked tables (15,000 subscribers, 9,000 titles, 650,000 viewing sessions, plus ratings, reviews and watchlists), covering March 2017 to May 2026.

The goal: clean the data, explore it, calculate the business KPIs leadership asks about, and present the results in a dashboard and a plain-language report for the CEO.

## Headline results

- **Platform health:** 74.7% of subscribers active, 25.3% churn, 65.3% average completion, 46.2% watchlist conversion. All four targets met.
- **Subscription revenue:** $175,869 per month from active accounts ($15.70 per active subscriber).
- **Biggest risk:** Basic with Ads churn is 34.3%, against 24.1% for Standard and 18.1% for Premium.
- **Unexplained jump:** viewing in May 2026 is about 25x May 2025, driven by sessions per viewer, not new subscribers. About 20% of sessions are dated after the subscriber cancelled.
- **Content efficiency:** Originals are 22% of titles and 38% of spend but 27% of watch hours (0.11 hours per $1K vs 0.19 for licensed).

## Repository structure

```
StreamFlix-Content-Analytics/
├── notebooks/
│   ├── Phase1_DataCleaning_RaoAmmarHaider.ipynb   # data quality checks and report
│   ├── Phase2_EDA_RaoAmmarHaider.ipynb            # exploratory charts
│   └── Phase3_KPIs_RaoAmmarHaider.ipynb           # 10 KPIs + cohort retention
├── charts/                                         # PNG charts exported from Phase 2
├── dashboard/
│   └── screenshots/                                # one image per dashboard page
├── report/
│   └── Phase4_Report_RaoAmmarHaider.docx           # management summary for the CEO
├── data/README.md                                  # where to put the CSV files
└── .gitignore
```

## Dashboard (Power BI, 5 pages)

1. Engagement Overview: watch-hours trend, sessions per viewer, KPI cards
2. Content Performance: genre hours, top 10 titles, completion by genre
3. Subscriber Insights: plan mix, churn by plan, top 10 countries, new subscribers per month
4. Experience: device usage, rating distribution, review sentiment
5. Catalogue and Investment: Originals vs licensed, hours per $1K by genre, licence expiries

## How to reproduce

1. Put the six CSV files in a `project_materials/` folder at the repository root (see `data/README.md`).
2. Install the libraries: `pip install pandas numpy matplotlib seaborn pillow jupyter`
3. Run the notebooks in order (Phase 1, then 2, then 3). Phase 2 saves its charts to `phase2_charts/`; copy them into `charts/`.

## Tools

Python (pandas, matplotlib), Jupyter, Power BI Desktop, DAX.

## Author

Rao Ammar Haider, [github.com/Rao-Ammar](https://github.com/Rao-Ammar)
