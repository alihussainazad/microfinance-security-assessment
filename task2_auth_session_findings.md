# Task 2: Authentication & Session Management Assessment

## 1. Target & Scope
- **Target:** `Bank-Transaction-And-Loan-Processing-System-Backend` (Node.js/Express on `127.0.0.1:3000`, MariaDB `bank`).
- **Evidence:** `evidence/baseline_login.xml` and `evidence/task2_http_evidence.txt` captured via Burp Suite proxy (`127.0.0.1:8080`).

## 2. Findings
1. **Hardcoded / Weak Default JWT Secret (High):** `.env` uses `JWT_SECRET=your-secret-key-here` with `HS256` (`routes/user.router.js`, `index.js`), allowing offline cracking and token forgery.
2. **Bcrypt Password Hash Exposed in User Retrieval (High):** `GET /api/v1/user/1` returns `"password":"$2b$10$..."` in the `200 OK` JSON response.
3. **No Session Revocation / 2-Hour Stateless Lifetime (Medium):** Tokens carry `expiresIn: "2h"` (`7200s`) with no logout/denylist or token version check.
4. **No Rate Limiting on Login (Medium):** `POST /api/v1/user/auth` lacks rate limiting or brute-force throttling.
5. **User Enumeration via Error Responses (Low-Medium):** `POST /api/v1/user/auth` returns `404 USER_NOT_FOUND` for unknown emails vs `401 INVALID_PASSWORD` for wrong passwords.

## 3. Controls Verified
- Missing `Authorization` header on `GET /api/v1/user/1` returns `401 Unauthorized` (`MISSING_AUTH_HEADER`).
- `jwt.verify` in `index.js` enforces `{ algorithms: ['HS256'] }`.
