# HisabKitab — Expense & Receivable Tracker (PWA)

Personal expense tracker: balance, To Receive / To Pay (udhar), events
(wedding/trip budgets), monthly fixed items + variable bill reminders,
monthly report, Roman Urdu voice entry, PIN lock, offline entry with
automatic sync, CSV/JSON backup.

- **Hosting:** GitHub Pages (this repo). Add to Home Screen for an app icon.
- **Data:** Firebase project `hisabkitab-8baef` (Firestore, asia-south1),
  per-user under `users/{uid}/...`, protected by Firebase Auth
  (email/password) + `firestore.rules` in this repo (owner-only access).
- The Firebase web config in `index.html` is public client config, not a
  secret; security comes from Auth + Firestore rules.

## First use
1. Open the GitHub Pages link.
2. Tap **Create Account**, set email + password.
3. Set opening balance, then set a PIN in Settings (⚙️).
4. Browser menu → **Add to Home Screen**.
