# Ledger V13 — Code Reading Guide

This folder contains the same Ledger V13 app, with the JavaScript statements spaced out and section comments added. The app's behaviour and security design have not intentionally been changed.

## Files

- `index.html` — the complete app: page layout, CSS, and JavaScript.
- This guide — a map of where to look first.

## A sensible reading order

1. **HTML body** — search for `<body>`. This is the visible interface: dashboard, transaction form, accounts, planning, achievements, goals, and the security dialog.
2. **CSS** — inside `<style>`. It controls colours, spacing, responsive layout, charts, cards, and dark mode.
3. **App state and helpers** — JavaScript section 1. `db` is the in-memory Ledger data object. `KEY` is the LocalStorage key.
4. **Navigation and notifications** — section 2. `showPage()` switches tabs; `toast()` displays short messages.
5. **Dashboard calculations** — section 3. `accountBalance()` calculates account balances; `renderAll()` refreshes dashboard figures, tables, and charts.
6. **Transaction form** — section 4. The submit handler adds a transaction to `db.transactions`, then calls `save()`.
7. **Planning** — section 5. Budgets, recurring items, and calendar-related rendering live here.
8. **Personal goals** — section 6. Goal creation, progress, completion, and deletion are handled here.
9. **Achievements** — section 7. Milestones are checked in `checkAchievements()` and displayed by `renderAchievements()`.
10. **Security** — section 8. Start with the functions below.

## Important security functions

- `startLedgerSecurity()` — decides whether to show setup, unlock, or V12 migration.
- `createVault()` — creates a random AES vault key and protects it with both the chosen PIN and the recovery PIN.
- `wrapVaultKey()` / `unwrapVaultKey()` — protect and recover the vault key using a credential.
- `encryptVault()` / `decryptVault()` — encrypt and decrypt the Ledger database.
- `persistVault()` — writes an encrypted vault envelope to LocalStorage.
- `save()` — the normal app save path. It encrypts a snapshot before writing.
- `migrateLegacyV12()` — decrypts the old V12 passphrase-based vault and creates a V13 PIN-based vault.
- `resetLedgerIdle()` — starts the five-minute inactivity lock.
- `randomRecoveryPin()` — generates the 12-digit recovery PIN.

## Follow the data flow

**Add transaction:** form submit → update `db.transactions` → `save()` → `encryptVault()` → LocalStorage.

**Open Ledger:** `startLedgerSecurity()` → enter PIN → `unwrapVaultKey()` → `decryptVault()` → render the pages.

**Forgot PIN:** Recovery button → enter recovery PIN → `unwrapVaultKey()` → decrypt vault → choose a new PIN → save new PIN and replacement recovery PIN wraps.

## A few JavaScript basics used here

- `const` — a variable binding that cannot be reassigned.
- `let` — a variable that can be reassigned.
- `function name(...) {}` — defines a reusable function.
- `async` / `await` — lets code wait for encryption and storage operations.
- `=>` — arrow-function syntax, often used for short callbacks.
- `map()` — transforms each item in an array.
- `filter()` — keeps only matching items.
- `find()` — returns the first matching item.
- `JSON.stringify()` — converts an object to text.
- `JSON.parse()` — converts JSON text back into an object.
- `localStorage` — browser storage used by this local app.

## Important note

This is a readability pass, not a security audit or a complete browser test. Keep your existing working V13 ZIP and a separate backup unchanged while you study this copy. Do not edit the encryption or migration functions until you understand the data flow and have a test backup.

## Failed PIN protection
- Ledger stores a small failed-attempt counter in browser LocalStorage, separate from the encrypted finance database.
- Each incorrect normal PIN increments the counter. After three failures, Ledger switches directly to the 12-digit recovery PIN screen.
- The recovery screen cannot return to normal PIN entry while the three-attempt lock is active.
- A successful normal unlock or successful recovery followed by saving a new PIN clears the counter.
- The counter survives refreshes and browser restarts, but because this is a local browser app, a technically capable person with access to browser storage can still tamper with or clear it.
