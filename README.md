# Ledger v138 — Horizontal Card Carousel

Baseline: v137. The Cards page now presents one horizontally swipable pastel credit card at a time. Selecting a card by swipe, tap or pagination dot updates the *single Transactions section below the carousel*. Add expense, Mark paid, and transaction deletion apply only to the selected card.

**Unchanged:** stored card records, original card product/network/last four digits, account synchronization data format, Bill Splitter, Routes, Google login and Supabase configuration, Settings, card long-press edit/delete actions, and typography (native Apple font on iOS; Inter elsewhere). No SQL migration.

**GitHub:** Replace `app.js`, `index.html`, `styles.css`, and `sw.js`; keep the original `config.js`, `google-picker-config.js`, and images.

## Tests
Local Chromium (sample data; no cloud connection): 320px, 390px, 768px, 1280px; created three cards; selected middle card by tap; added expense; checked total increased for middle card only; selected first and last cards via horizontal scroll and checked transactions changed; no JavaScript exceptions or page horizontal overflow. Long-press action sheet tested on mobile emulation. Browser snapshots: `preview_cards_390.png`, `preview_selected_transactions_390.png`, and `preview_cards_after_swipe_390.png`.

**Not verified:** Live Google authentication, Supabase synchronization across devices, native iOS Safari touch gestures. Retain a v137 backup.
