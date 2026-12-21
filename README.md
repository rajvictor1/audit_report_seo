# audit_report_seo

Traffic-drop audit: the report, the source exports it was built from, and the checks made against each claim.

## Contents

- `report/index.html`: the client-readable report (open in a browser).
- `data/search-console-6-months.xlsx`: Search Console export, six months (Top Queries and Top Pages sheets).
- `data/ahrefs-organic-keywords.csv`: Ahrefs organic keyword export (UTF-16, tab-delimited).
- `data/ahrefs-top-pages.csv`: Ahrefs top pages export (UTF-16, tab-delimited).
- `data/ahrefs-backlinks.csv`: Ahrefs backlink export (UTF-16, tab-delimited).
- `data/ahrefs-referring-domains-history.csv`: Ahrefs referring-domain history by month.

## Notes

- Search Console data has no dates and no prior period, so it cannot show when rankings changed.
- Ahrefs traffic figures are estimates.
- AI visibility figures in the report come from a tracker whose comparison period is not confirmed.
- Server responses (503 claim) are not verified.

## Licence

MIT. See `LICENSE`.
