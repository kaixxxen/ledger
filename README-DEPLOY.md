# Ledger v158 — Home spacing and modal sizing

Baseline: v157. No database or stored-data changes.

Replace in GitHub: `styles.css` and `sw.js`. `app.js` is included unchanged.

Changes:
- Consistent 16px spacing between Home's main surfaces and matching 18px padding for the payment and itinerary cards.
- Full-width credit-card payments panel on desktop, matching Upcoming itineraries.
- Native content height for short modals; tall forms scroll within a 75dvh maximum.
- Specific scroll handling for the separate Itinerary preview and estimated-cost dialogs.

Reload the published app to refresh the v158 service worker cache.
