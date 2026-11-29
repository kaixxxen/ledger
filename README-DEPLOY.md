Ledger v155 — Home payment redesign & modal sizing (v154 baseline)

Deploy app.js, styles.css, sw.js. Keep existing index.html, config.js, assets and Supabase data.

- Modals size to content but cap at 75dvh; center vertically and scroll inside.
- Card noise overlay removed; metallic reflection only.
- Home credit card payment rows rebuilt: only bank, card name, due date, amount and status. No cutoff or next-cycle text.
- Flat bottom dock with five matching SVG icons (Home, Cards, Bills, Itinerary, Settings).
- Hover areas spaced away from separators and card edges.
- Cards header count hidden.
- Figtree retained: “third font” needs a specific font family name; Settings third option means text size, not a font.
- No database changes. No user data migration.
