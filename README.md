Ledger v145 — Tall portrait cards (baseline v144)

CHANGED
- styles.css: new v145 block at the end. Portrait cards with a peeking next card, engraved ripple lines,
  grain, card name in the app font, soft rounded Transactions sheet with a pill action bar and tinted activity icons.
- app.js: card markup and Recent activity rows only (walletCardMarkup, walletDetailMarkup, one is-single flag).
- index.html: unchanged font setup (iOS system font on Apple devices, Inter elsewhere). No extra fonts.
- sw.js: cache version bumped to v145.

UNCHANGED
- Authentication, Supabase sync, wallet data, pin/reorder/hold menu, Add Expense, Mark paid.

UPLOAD TO GITHUB: styles.css, app.js, index.html, sw.js (replace the existing ones).
Do NOT replace config.js or google-picker-config.js.
After upload, hard-refresh Ledger (or close and reopen the iPhone app) so the new cache loads.
