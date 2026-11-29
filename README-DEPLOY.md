Ledger v156 — Home month selector restored (v155 baseline)

Replace app.js, styles.css, and sw.js. Keep your existing index.html, config.js, icons, and Supabase data.

- Restores previous/next month selector in Home header.
- Hero Total credit card due and Home credit-card payment rows both follow the SELECTED DUE MONTH, using each card’s statement-day, bank-days, and Philippine holiday rules.
- Transactions are allocated to their correct statement cycle. A legacy manually entered starting balance is only attached to the active statement instead of being repeated every month.
- Clicking a Home due row opens its month-specific payment details.
- Does not modify card records or underlying data.

Limit: the current data model stores only one last-paid cycle per card, not a full payment history. Older months can therefore be shown as unpaid after a later month is marked paid. Future dated purchases are calculated from currently saved data.

No SQL migration required.
