# Ledger v133 — Cards page (v130 baseline)

Replace `app.js`, `index.html`, `styles.css`, and `sw.js`. Leave `config.js`, `google-picker-config.js`, manifest and image assets unchanged.

- Expenses tab becomes Cards; input and edit bank, exact card product/type, Visa/Mastercard/JCB/Amex network, optional last four, statement total due, due date.
- Multiple cards from the same bank have independent IDs, dues and payment status.
- Card balances are entered manually. Historical transaction data is preserved in storage but hidden and not counted in new card totals.
- Home credit-card totals/reminders reference manual card dues, not transactions. Old charts are hidden rather than showing stale figures.
- Existing Bill Splitter and Routes unchanged.
- Cards use issuer-associated color and text treatments, with card-network symbols. These are NOT verified official bank image assets: no remote logos or tracking are introduced.
- Payment status is reset when amount or due date is updated.

No SQL migration; user data is saved in the existing private ledger data record. Live Google/Supabase tests are not performed here. Keep v130 backup for rollback.
