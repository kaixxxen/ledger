Ledger v150 — Recurring statements and modal consistency (based on v149)

GitHub: Replace app.js, styles.css and sw.js. Keep your current index.html and config.js.

- Credit-card statement field now selects the recurring day of each month (1–31).
- Short months clamp the statement day to that month's last calendar day.
- Current statement cycle is recalculated from the calendar; due dates retain the days-after-statement rule and Philippine holidays/weekend adjustment for PHP.
- Legacy v149 statement dates are migrated via their day-of-month without deleting balances or transactions.
- Across existing modal button groups, Delete/Leave/Undo appear before Cancel; Cancel is last, including dynamically created wallet edit buttons.
- Hover backgrounds use the existing rounded radii and inset spacing.

Notes: Philippine holiday list requires maintenance for future proclamations; confirm issuer policy for bank due-date treatment. No Supabase SQL changes.
