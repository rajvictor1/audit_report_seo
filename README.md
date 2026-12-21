# audit_report_seo

Traffic-drop audit for a content site: the report, the exports it was built from, and the checks made on each claim.

Open `report/index.html` in a browser to read the full report. The numbered points below follow the report's sections.

Live report (opens for people with access to the artifact): https://claude.ai/artifact/9JCxWD9p51cpYVuuRbhgCA

## Key points

1. **Short version.** Tracked organic visits fell from 1,486 to 1,004 (down 32%) across 920 keywords. 228 keywords lost all visits, and 190 of them had been in the top 3.
2. **Weekly trend.** Weekly organic traffic fell from 1,796 (week of 14 September) to 646 (week of 21 December), down 64%. The 3,482 figure for the week of 7 September was a one-week spike, so it is not a reliable baseline.
3. **Likely causes.**
   - Google core updates: most likely. Partly supported. The fall was steady, not sharp at each update.
   - Thin country and course guides: possible. Pattern only; thin content is not measured.
   - December spam update: possible. Its effect on the site is not visible in the files.
   - Server or firewall blocking (503 errors to non-browser requests): not checked. This is the first thing to rule out.
4. **Next steps.** Check server responses in Search Console (Crawl stats, URL Inspection). Get a dated Search Console export. Refresh the top-loss guide. Review the pages that stopped ranking. Prepare for the January 2027 core update.
5. **Pages that lost the most.** The top 15 pages lost 451 visits a month between 1 October and 21 December. Six of them now get no traffic. The single largest loss was one guide, down 156 visits (367 to 211).
6. **Keywords.** Three high-volume UK and Ireland terms went from position 1 to no ranking. "What is LOR" kept its position but lost clicks (90 to 34 visits).
7. **Backlinks.** 41 of 44 backlinks are flagged as spam. 30 of the 32 links lost in December were spam. Referring domains were flat from November to December (731 to 733).
8. **Search Console, six months.** Top queries: 623 clicks and 145,348 impressions (0.43% click rate). Top pages: 5,340 clicks. The export has no dates, so it cannot show when anything changed.
9. **Claims checked.** Core update dates are supported (10 to 24 November, 2 to 18 December). The server 503 claim, the Ahrefs 200 claim and the "8,600 searches" claim are not verified or not supported by the exports.
10. **Still needed.** A dated Search Console export by page and query. Server response data. Monthly Ahrefs traffic history. Manual-actions status.

Also in the report: AI visibility counts by platform (section 8b), an overall search and AI strategy (section 11), and a page check of the top-loss guide for AI Overviews and generative search (section 12).

## Contents

- `report/index.html`: the full report.
- `data/search-console-6-months.xlsx`: Search Console export, six months (Top Queries and Top Pages sheets).
- `data/ahrefs-organic-keywords.csv`: Ahrefs organic keyword export (UTF-16, tab-delimited).
- `data/ahrefs-top-pages.csv`: Ahrefs top pages export (UTF-16, tab-delimited).
- `data/ahrefs-backlinks.csv`: Ahrefs backlink export (UTF-16, tab-delimited).
- `data/ahrefs-referring-domains-history.csv`: Ahrefs referring-domain history by month.

## Notes

- Ahrefs traffic figures are estimates.
- AI visibility figures come from a tracker whose comparison period is not confirmed.
- Causes are patterns, not proven causes, until dated search data and the server check are in.

## Licence

MIT. See `LICENSE`.
