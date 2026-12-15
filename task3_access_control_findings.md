# Task 3: Access Control & IDOR Assessment

## 1. Scope & Method
- **Authenticated Context:** `CUSTOMER` JWT (`user_id = 1`, `damikaanupama@gmail.com`) routed through Burp Suite (`127.0.0.1:8080`) to `http://127.0.0.1:3000/api/v1/*`.
- **Evidence:** `evidence/task3_http_evidence.txt`.

## 2. Findings

### Finding 1 (High): IDOR on User Profile Retrieval (`GET /api/v1/user/:id`)
- **Impact:** Any logged-in borrower can walk sequential user IDs `1..N` to harvest every borrower and staff account's full PII (full name, email, phone number, address, DOB) and bcrypt password hash (confirmed with `borrower_a` `user_id = 39` pulling `borrower_b` `user_id = 40` with `200 OK`, as well as `ADMIN` `user_id = 2`). Returning the bcrypt hash turns an authorization bypass into an offline password-cracking target, enabling full account takeover.
- **Root Cause:** `routes/user.router.js` passes `req.params.id` straight to `users.getById(req.params.id)` without comparing against `req.user_id` or checking privileged role membership.

### Finding 2 (High): IDOR on Account & Transaction Page Data (`GET /api/v1/transaction/pageDetails/:id`)
- **Impact:** Any logged-in borrower can walk sequential user IDs `1..N` to pull other users' account IDs, account/saving types, branch names, and balances (confirmed with `borrower_a` `user_id = 39` querying `/api/v1/transaction/pageDetails/2` for `200 OK` returning `account_id` `1000001` / balance `423057562.67` and `account_id` `1000025` / balance `53797024.12`).
- **Root Cause:** `routes/transaction.router.js` passes `req.params.id` directly to `account.getByUserId(req.params.id)` without verifying ownership.

### Finding 3 (High): Missing Role Restriction on Unapproved Loans (`GET /api/v1/loan/unapproved-loans`)
- **Impact:** A standard `CUSTOMER` can view pending/unapproved loans for other customers (`customer_id` `7`, `13`, `15`).
- **Root Cause:** `routes/loan.router.js` lacks role/authorization middleware restricting staff/manager operations.

### Finding 4 (Medium-High): Missing Role Restriction on Manager Endpoints (`GET /api/v1/manager/:id`)
- **Impact:** A `CUSTOMER` token can access manager lookup routes (`/api/v1/manager/2`).
- **Root Cause:** `routes/manager.router.js` does not enforce role-based access control (`req.user_type` / database role check).

## 3. Remediation
- Enforce object-level ownership checks (`Number(req.params.id) === req.user_id` or authorized role) on user, account, loan, and transaction routes.
- Enforce role-based middleware on `/api/v1/manager/*`, `/api/v1/branch/*`, and staff loan workflows.
