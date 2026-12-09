# Task 2: Authentication & Session Management Assessment

## 1. Target & Scope
- **Target:** `Bank-Transaction-And-Loan-Processing-System-Backend` (Node.js/Express on `127.0.0.1:3000`, MariaDB `bank`).
- **Evidence:** Raw HTTP request/response captures in `evidence/task2_http_evidence.txt` and `evidence/baseline_login.xml` recorded via Burp Suite (`127.0.0.1:8080`).

## 2. Findings

### 1. User Enumeration via Distinct Authentication Responses (Low-Medium)
- **Endpoint:** `POST /api/v1/user/auth`
- **Behavior:** Submitting an unregistered email address returns `404 Not Found` (`USER_NOT_FOUND`), whereas submitting a registered email with an incorrect password returns `401 Unauthorized` (`INVALID_PASSWORD`).
- **Impact:** Attackers can enumerate valid customer and staff email accounts prior to password-guessing attacks.
- **Remediation:** Return a uniform `401 Unauthorized` status and generic error message (e.g., `"Invalid email or password"`) regardless of whether the email exists.

### 2. Pre-Login Token Acceptance & Concurrent Session Token Reuse (Medium)
- **Endpoints:** `POST /api/v1/user/auth`, `GET /api/v1/user/1`
- **Behavior:** `POST /api/v1/user/auth` accepts login requests even when an active `Authorization: Bearer` token is already present in the request headers, issuing a JWT without invalidating or rotating the prior token. Replaying the existing token against `GET /api/v1/user/1` continues to return `200 OK`.
- **Impact:** Active tokens are not rotated or invalidated upon re-authentication, allowing concurrent session reuse.
- **Remediation:** Invalidate or rotate existing active tokens upon re-authentication and bind session state to a server-side token version or session ID.

### 3. Missing Server-Side Logout & Session Revocation (Medium)
- **Endpoints:** `POST /api/v1/user/logout` (unimplemented), `GET /api/v1/user/1`
- **Behavior:** `routes/user.router.js` defines no logout or token-revocation route (`POST /api/v1/user/logout` returns `404 Not Found` / `Route not found`). Issued JWTs remain statelessly valid for their full 2-hour (`7200s`) lifetime, and replaying a token after a logout attempt still grants `200 OK` access to authenticated routes.
- **Impact:** A compromised token cannot be revoked server-side when a user logs out or suspects account compromise.
- **Remediation:** Implement a server-side `POST /api/v1/user/logout` endpoint backed by a token denylist or active session store checked during `jwt.verify`.

## 3. Controls Verified
- Requests to `GET /api/v1/user/1` without an `Authorization` header are rejected with `401 Unauthorized` (`MISSING_AUTH_HEADER`).
- `jwt.verify` enforces `{ algorithms: ['HS256'] }`.
