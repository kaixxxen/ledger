# Ledger v142 — Card preferences and streamlined Cards page

Based on v141. Cards page only:
- Removed the two swipe instructions and My cards subheader.
- Moved saved-card count beside Cards title.
- Removed redundant three-dot menu; press and hold or right-click a card for options.
- Added a color chooser to Add/Edit Card. Existing cards keep their deterministic color unless changed.
- Added Pin/Unpin and Move earlier/later to the card long-press menu. Pinned cards appear first.
- Card color, pin status and order are stored in existing card records and included in account sync snapshots.
- Preserved carousel and selected-card transaction synchronization.

Replace app.js, index.html, styles.css and sw.js. Do not replace config.js or google-picker-config.js.

Local test credentials/cloud sync not available. Keep v141 backup.
