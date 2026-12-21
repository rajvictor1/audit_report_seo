# Data folder

- Raw exports (top level of `data/`): Search Console workbook and four Ahrefs exports.
- `derived/`: tables built from the exports and the report.
  - `weekly_organic_traffic.csv`: 16-week series from the Ahrefs weekly chart.
  - `top15_pages_loss_since_1oct.csv`: the 15 pages with the biggest loss since 1 October.
  - `stopped_ranking_pages.csv`: 34 pages that ranked on 1 October and now get no traffic.
  - `ai_visibility_tracker.csv`: AI visibility counts from the tracker screenshot. The comparison period is not confirmed.
  - `key_figures_and_status.csv`: each key figure with its source and verification status.
  - `keyword_movers.csv`, `backlinks.csv`, `top_pages.csv`, `referring_domains.csv`, `gsc_queries.csv`, `gsc_pages.csv`: the dashboard's underlying tables.
- `screenshots/`: the screenshots supplied during the review (AI prompts panel, weekly table, and others).
