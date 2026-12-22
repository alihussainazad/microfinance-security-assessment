# Task 4: Business Logic, State-Changing Endpoints & Input Validation Assessment

## 1. Scope & Method
- **Target:** `POST /api/v1/transaction/transfer`, `POST /api/v1/user`, `PUT /api/v1/user/:id`, and `services/transfer.js` / `services/users.js`.
- **Evidence:** `evidence/task4_http_evidence.txt`.

## 2. Findings

### Finding 1 (High): Missing Sender Account Ownership & Self-Transfer Checks (`POST /api/v1/transaction/transfer`)
- **Impact:** Authenticated users can supply arbitrary `from_account` and `to_account` IDs without ownership verification against `req.user_id` or self-transfer prevention.
- **Root Cause:** `routes/transaction.router.js` and `services/transfer.js` do not check `account.user_id === req.user_id` or `from_account !== to_account`.

### Finding 2 (High): Non-Atomic Transfer Flow & Unhandled Overdraft Error (`services/transfer.js`)
- **Impact:** `transferFunds` runs separate `INSERT` and `UPDATE` queries without transaction rollback guarantees, and an overdraft attempt (`900000000` from balance `805201666.54`) returns `500 SERVER_ERROR`.
- **Root Cause:** No explicit balance check (`amount <= available_balance`) and no wrapped DB transaction.

### Finding 3 (Medium): Unrestricted `type` Field on User Creation & Update (`routes/user.router.js`, `services/users.js`)
- **Impact:** Caller-supplied `type` values can set privileged roles (`ADMIN`, `MANAGER`, `EMPLOYEE`) if exposed to untrusted input, and `PUT /api/v1/user/:id` lacks ownership/admin checks.
- **Root Cause:** `user.type` is passed directly into `INSERT` and `UPDATE` queries without role validation.

### Finding 4 (Low-Medium): Weak Numeric Type Validation on `amount` (`routes/transaction.router.js`)
- **Impact:** `!amount || amount <= 0` accepts non-numeric strings or edge numeric values rather than strictly validating finite positive numbers.

## 3. Remediation
- Verify `from_account` ownership against `req.user_id`, block `from_account === to_account`, enforce finite positive numeric validation on `amount`, and wrap balance checks + debit/credit/transfer inserts in an atomic DB transaction returning explicit `400`/`422` errors on insufficient funds.
- Restrict `type` assignment during user creation/updates to authorized roles (`ADMIN`) and enforce `req.user_id` ownership on user profile updates.
