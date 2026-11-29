Ledger v134 — per-card expenses (based on v133)

Replace app.js, index.html, styles.css and sw.js. Keep config.js, google-picker-config.js and assets unchanged.

Each card has Add expense, and a collapsible history of expenses entered for that card. The amount due = the manually-entered starting due balance + this card’s entered expenses. To calculate the total entirely from these card entries, enter 0 as Starting balance / due. Existing manual due amounts and older stored transactions remain intact; the old transactions are NOT automatically re-imported or counted twice. Removing an entry updates totals. Adding/removing expenses clears the paid flag.

Important: all entries stored on the card contribute to its running total until manually deleted; payment tracking is a paid flag, not an automatic per-statement ledger.

No SQL migration. Live Supabase login and iOS device testing not performed.
