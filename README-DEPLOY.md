Ledger v159 — Itinerary PDF margins
Baseline: v158.

Replace only styles.css and sw.js in GitHub.
No app.js or index.html changes; no Supabase SQL.

PRINT CHANGES
- Standard A4 page with 20 mm top/bottom and 19 mm left/right CSS page margins on each printed page.
- Additional 2 mm content inset and white paper background.
- Applies only when printing the itinerary; app UI remains unchanged.
- Uses @page margins so later pages have the same margins, not just page one.

Export from Itinerary > Trip itinerary > Print/Save as PDF.
The browser/OS may apply its own paper size, margins, or headers/footers.
For the intended layout, use A4 and Default margins; optional browser headers/footers can be disabled.
