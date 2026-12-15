# Task 3: Access Control & IDOR Findings

## Impact Ranking

1. **Rank #1 — IDOR on `GET /api/v1/transaction/pageDetails/:id` (Cross-Account Financial & Account Exposure):** Exposes account IDs, account/saving types, branch names, and balances across user IDs (`1..N`) to any authenticated user without ownership verification.
2. **Rank #2 — IDOR on `GET /api/v1/user/:id` (Cross-User PII & Bcrypt Password Hash Exposure):** Allows any logged-in borrower to enumerate user IDs (`1..N`) and retrieve other users' profile details and bcrypt password hashes for offline cracking.

Ranked #1 ahead of #2 because exposing live account balances and account identifiers across users—including an `ADMIN` account (`user_id = 2`)—presents immediate financial exposure without requiring offline password cracking first.

---

## Finding 1 (Ranked #1): Cross-Account Financial & Account Exposure via IDOR

- **Endpoint:** `GET /api/v1/transaction/pageDetails/:id`
- **Authorization / Ownership Check:** Missing (`Authorization: Bearer <JWT>` is validated, but `:id` is not checked against the authenticated user's `user_id` or role).
- **Evidence & Ownership Proof:**
  - Requesting `GET /api/v1/transaction/pageDetails/2` using `borrower_a`'s token (`user_id = 39`, `CUSTOMER`) returned `200 OK` with `account_id = 1000001` (`CURRENT`, `ORGANIZATION`, branch `Delong`, balance `423057562.67`) and `account_id = 1000025` (`SAVING`, `ORGANIZATION`, branch `Shanghudi`, balance `53797024.12`).
  - Querying `bank.account` confirmed both `account_id = 1000001` and `account_id = 1000025` belong to `user_id = 2` (`agerlghyg0`, `type = ADMIN` in `bank.user`), not `borrower_a` (`user_id = 39`) or `borrower_b` (`user_id = 40`).
- **Evidence Log Reference:** See `evidence/task3_http_evidence.txt` under `ADDENDUM: Second IDOR Verification on GET /api/v1/transaction/pageDetails/:id` (`GET /api/v1/transaction/pageDetails/2` with `borrower_a` token `user_id = 39` -> `200 OK` and response body with accounts `1000001` and `1000025`).
- **Impact:** Any logged-in borrower can walk sequential user IDs `1..N` to pull other users' account IDs, account/saving types, branch names, and balances without ownership checks.

---

## Finding 2 (Ranked #2): Cross-User PII & Bcrypt Password Hash Exposure via IDOR

- **Endpoint:** `GET /api/v1/user/:id`
- **Authorization / Ownership Check:** Missing (authenticates the bearer token, then queries/returns the requested `:id` record without verifying ownership or administrative privilege).
- **Evidence:**
  - Using `borrower_a`'s token (`user_id = 39`, `CUSTOMER`) to request `GET /api/v1/user/40` (`borrower_b`, `CUSTOMER`) returned `200 OK` with `borrower_b`'s full record (`user_id: 40`, `username: "borrower_b"`, `fullname: "Borrower B"`, `type: "CUSTOMER"`, `gender: "FEMALE"`, `dob: "1999-08-20T05:00:00.000Z"`, `address: "Kandy"`, `email: "borrower_b@example.com"`, `contact_no: "0722222222"`, and bcrypt password hash `$2b$10$ZWPwmOkw88QmdxfimnTLIOFbpN8/E1/v08dck7gF2BmwBRVoyGmQq`).
  - Also verified against `user_id = 2` (`ADMIN`), returning `200 OK` with full account fields and bcrypt hash.
- **Evidence Log Reference:** See `evidence/task3_http_evidence.txt` under `ADDENDUM: Two-Borrower Cross-Account IDOR Verification (Borrower A -> Borrower B)` (`GET /api/v1/user/40` with `borrower_a` token `user_id = 39` -> `200 OK` and Borrower B response body) and the `GET /api/v1/user/:id` request/response log for `user_id = 2`.
- **Impact:** Any logged-in borrower can walk sequential user IDs `1..N` to harvest every borrower and staff account's full PII (full name, email, phone number, address, DOB) and bcrypt password hash. Returning the bcrypt hash turns an authorization bypass into an offline password-cracking target, enabling full account takeover.
