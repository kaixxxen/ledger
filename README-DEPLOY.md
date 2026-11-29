Ledger v154 — All-page render recovery (based on v153)

ROOT CAUSE
The v153 renderAll() function used an ID-only helper (`$`) with a CSS selector:
  const homeMonth=$('#page-home > .top .mnav')[0];
That returns null, and reading [0] throws. renderAll() aborts, leaving the Cards panel empty and other page content unrendered.

FIX
Uses document.querySelector() instead, with a null check. No other application functionality or design has been modified.

GITHUB DEPLOY
Replace only app.js and sw.js with files from this ZIP.
Keep your existing index.html, styles.css, config.js, Google Picker config, images, and Supabase setup.
The service-worker cache key was bumped to ledger-v154-render-recovery. Hard refresh or reopen the PWA.

VALIDATION
node --check: PASS.
A local Chromium browser test reproduced the v153 null[0] runtime failure and showed it absent with v154; Home, Cards, and Bills rendered in a simplified local test harness. Live Supabase and deployed-device verification not performed.
