# Ledger v148 — Typography, Headers & Compact Controls

Based on v147. Upload `app.js`, `styles.css`, and `sw.js` to the same GitHub repo paths. Keep your existing `index.html`, Supabase config, and assets unchanged.

- Apple platforms: native system font. Android/Windows and other non-Apple platforms: Plus Jakarta Sans via Google Fonts (internet required; graceful system fallback).
- Shared main header height, typography and top alignment across Home, Cards, Bills, Itinerary and Settings.
- Unified heading/body spacing and compact buttons/inputs with minimum 42px touch targets.
- Page width baseline remains Bills (v147). User text-size preference remains supported.
- No database or business-logic changes.

After publishing, refresh the web app or reopen the installed PWA to pick up the service-worker cache.
