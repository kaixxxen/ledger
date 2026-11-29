# Ledger v140 — Premium Credit Cards

Based on v139. Replace index.html, styles.css, app.js and sw.js on GitHub. Keep your existing config.js, google-picker-config.js, logo and manifest files unchanged.

- Realistic gradient card faces, chip, contactless mark, clear issuer/product/network, masked digits, due date and total due. No new permissions or external image dependencies.
- Removed total due across cards tile and the redundant selected card total-due panel. Home retains its credit-card total and reminder logic.
- Retains horizontal swipe and dynamic per-card transaction list, Add Expense, Mark Paid, and long-press editing/deletion.
- Card colors are deterministic and independent of bank. Mastercard artwork is a simplified visual indicator rather than a verified licensed logo.
- No database changes. Live Supabase/Google sign-in not tested.
