# Ledger v147 — UI consistency update (from uploaded v146)

## What changed
- Physical credit card grain and decorative patterns are subtler.
- Transaction action buttons have clean, untextured fills.
- All five pages use Bills’ 760px maximum content width, shared page gutters and header alignment.
- User-visible section navigation uses Bills and Itinerary. Internal IDs `split` and `journeys` and saved data remain untouched.

## Deploy
Replace `app.js`, `styles.css`, and `sw.js` in your existing GitHub repository, retaining your existing `index.html`, `config.js`, and other assets. The uploaded files did not include `index.html`; the renamed headings and navigation labels therefore update at runtime through `app.js`.

## Validation
JavaScript syntax and ZIP integrity checked. The layout was not verified on a deployed iPhone. No Supabase migration.
