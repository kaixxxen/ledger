Ledger v157 — Home parity, dock icons and numeric typography

Upload app.js, styles.css, and sw.js to the same GitHub repo paths.
Do not replace index.html, config.js, or Supabase resources.

Changes:
- Upcoming Itineraries adopts the same heading and payment-card row dimensions as Home credit-card reminders.
- Dock: Cards uses a bank-card outline; Bills uses a receipt/split-bill outline.
- Third text-size option (1.2) is the default if no preference was previously saved; user-saved selections remain intact.
- Monetary and numeric content uses proportional Figtree with normal spacing.
- Service worker cache key incremented to v157.

No SQL migration. Test navigation and inspect both Home rows in light and dark mode.
