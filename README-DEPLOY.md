# Ledger v151 — Numeric statement days

Based on v150. The credit-card Statement day dropdown now displays numbers only (1 through 31) without st/nd/rd/th suffixes.

Replace `app.js` and `sw.js` in GitHub. `styles.css` is unchanged from v150 and included for convenience. Keep your existing `index.html`, `config.js`, assets, and Supabase configuration.

No database changes required. The recurring statement-date and Philippine working-day calculations remain unchanged.
