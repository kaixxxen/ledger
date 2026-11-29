# Ledger v136 — pastel stacked cards + geometric typography

Starting point: v135. Updates are limited to the Cards look and app typography.

- Stacked Apple Wallet-like cards with exposed clickable upper portions. Card detail pages, long-press edit/delete/cancel and expenses remain unchanged.
- Soft issuer-neutral pastel palette, deterministically selected per saved card ID, with dark text and monochrome network markings.
- Outfit font via Google Fonts: a free, commercially usable lookalike to Gilroy. **This is not the actual paid Gilroy font.**
- No auth, database, settlement, or Routes code changes. No migration required.

Replace: index.html, styles.css, app.js, sw.js. Keep existing config.js and Google Picker config. Keep v135 rollback.
