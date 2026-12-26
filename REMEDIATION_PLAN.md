# Remediation Plan

## Scope & Auth Gate Note
- `401` responses on `POST /api/v1/loan/online` or `POST /api/v1/user/auth` from missing/malformed tokens are auth gates, not injection findings.
- Do not rely on browser/UI validation or route renaming to close server-side flaws.

## Findings & Fixes

| ID | Finding | Target File & Lines (fill from grep) | Root Cause | Server-Side Fix | Regression Test & Rollback |
| --- | --- | --- | --- | --- | --- |
| F-01 | Loan / input injection & XSS canary | `services/<file>.js:L?` / `routes/loan*.js:L?` | Pending line-level verification of SQL/query builder and response serialization | Use parameterized queries/bound parameters (`?` / prepared statements) for DB writes; enforce schema allowlists and `Content-Type: application/json` + `X-Content-Type-Options: nosniff` | Unit/integration test with canary payload asserting no SQL execution; revert commit on regression |
| F-02 | Auth token & session handling | `routes/user.router.js:15-62` | Verify JWT signing secret, expiry, and error handling on auth failures | Keep middleware checks server-side; reject invalid/expired tokens consistently without leaking stack traces | Auth middleware test suite; revert middleware diff if lockout occurs |
