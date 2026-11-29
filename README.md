# Ledger v141 — Standard credit-card proportions

Baseline: v140 Premium Cards.

Changes:
- Removed the duplicate Add Card button from the top of the Cards page.
- Kept the global floating + dock's Add Card action unchanged.
- Resized the horizontally swipeable credit cards to the standard ISO/IEC 7810 ID-1 ratio of 85.60 mm × 53.98 mm (approximately 1.586:1).
- Tightened the card's internal spacing and chip size without removing the bank, card type, network, masked number, due date, or total due.
- Preserved desktop two-column layout and mobile carousel.

Files: app.js, index.html, styles.css, sw.js. Replace all four files to ensure the HTML and updated service-worker cache remain in sync. Keep config.js, google-picker-config.js, and your own images unchanged.

Preview images: preview_390.png, preview_1440.png, preview_320.png, preview_768.png. These are isolated renders of v141 stylesheet and matching card markup using illustrative data—not a live authenticated Ledger screenshot.

Tests: JavaScript syntax, card aspect ratio and content overflow at 320/390/768/1440px, ZIP integrity. Live Google OAuth, Supabase synchronization, and native iOS Safari were not tested.
