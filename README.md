# Ledger v139 — Desktop-friendly Cards

## Baseline
Built directly from Ledger v138. Changes limited to desktop Cards layout and service worker cache revision.

## What changed
- Removed two obsolete desktop CSS grid rules that belonged to the former Expenses page.
- At 1100px and wider: laid out the Cards workspace in two columns, with the swipeable pastel card on the left and its matching Transactions panel on the right.
- The total-due summary now spans the workspace; panels align vertically and use balanced widths.
- At 900–1099px, uses a comfortably sized single-column presentation rather than squeezing cards.
- At mobile sizes (under 900px), v138 layout and carousel appearance remain unchanged.
- Card swiping/selection, expense forms, card editing, long press, account sync, Google login, Bills, Routes, and Settings logic unchanged.
- Updated service-worker cache name to load new stylesheet after deployment.

## GitHub deployment
Replace styles.css and sw.js.
app.js and index.html are included unchanged as reference, and may be left alone.
Leave config.js, google-picker-config.js, and image/icon assets untouched.

## Tests
- Local Chromium at 320, 390, 768, 900, 1024, 1099, 1100, 1150, 1280, 1440 and 1680px widths: no horizontal overflow in Cards workspace.
- Card selection updated the right-side Transactions panel.
- Adding a ₱75 expense to a ₱1,000 selected card updated it to ₱1,075 and rendered the new entry.
- JavaScript syntax checks passed and app.js + index.html match the v138 versions byte-for-byte.
- Live Supabase multi-device and Google authentication not tested.
