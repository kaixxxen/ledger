# Ledger v149 — editable card transactions + PH credit-card due dates + smooth carousel

Based on v148. Upload `app.js`, `styles.css`, `sw.js`; keep existing `index.html`, `config.js`, and assets. No new Supabase SQL.

- Tap a transaction in Cards to edit it; reuse the existing expense sheet and delete there. Colored initials removed from the list.
- Credit card editor uses statement date and bank calendar-day interval. The read-only due date is rolled to the next working day for PHP when landing on a Saturday, Sunday or known PH national non-working holiday. The previously saved due amount is preserved for EXISTING cards, to avoid silently discarding historical balances; new cards start at 0 and activity adds to balances.
- Official holiday baselines: 2026 Proclamations 1006, 1189, 1264; 2027 Proclamation 1427. Newly proclaimed, local, movable Eid, and years after 2027 are not automatically loaded. For those dates verify the actual bank deadline.
- Smooth per-frame carousel interpolation instead of binary scale transitions.
- The original HTML is unchanged: newly required form inputs are inserted by app.js at runtime, making this compatible with the existing uploaded v148 package that contained no index.html.
- After updating GitHub, hard refresh the installed app to bust cache.
