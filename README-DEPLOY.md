Ledger v160 — Home heading parity, Apple font, installed-app PDF export

Use v159 as the baseline.
Replace app.js, styles.css and sw.js in GitHub. No changes to index.html, Supabase or configs.

Changes:
- Upcoming Itineraries heading matches credit-card payments heading.
- Apple operating systems use native system font; others retain Figtree.
- Installed PWA or mobile PDF button creates a downloadable/shareable A4 PDF (local, no server needed).
- Desktop browser keeps the existing detailed HTML print layout with margins.
- Generated mobile PDF uses a simplified text/timeline layout, not a screenshot of the preview. Rare non-Latin characters may be substituted in the built-in PDF font.
- Data remains private in browser; the PDF is generated client-side.

On iOS PWA: tap PDF, then choose Save to Files via the system Share sheet.
On Android PWA: tap PDF, then share/download (depending on browser).
On desktop: tap PDF and choose Save as PDF from print dialog.
