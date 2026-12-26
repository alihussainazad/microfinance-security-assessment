# Remediation Plan

## Scope & Auth Gate Note
- `401` responses on `POST /api/v1/loan/online` or `POST /api/v1/user/auth` from missing/malformed tokens are auth gates, not SQL/XSS findings.
- Browser/UI validation and route renaming are explicitly rejected as fixes.

## Findings & Fixes

| ID | Finding | Exact File & Lines | Root Cause / Current State | Server-Side Fix | Regression Test & Rollback |
| --- | --- | --- | --- | --- | --- |
| F-01 | User listing `LIMIT` string interpolation | `Bank-Transaction-And-Loan-Processing-System-Backend/services/users.js:75-76, 91-92` | `offset` and `config.listPerPage` are template-interpolated into `LIMIT` rather than strictly bound/cast | Coerce `page`/`limit` to positive integers with an upper cap server-side before query execution, and pass bound parameters (`LIMIT ?, ?`) where supported by the driver | Integration test with non-numeric/negative `page` asserting `400` and no SQL error; revert commit on regression |
| F-02 | Loan creation input & XSS canary | `Bank-Transaction-And-Loan-Processing-System-Backend/routes/loan.router.js:58-132`, `services/loan_basic_detail.js:62-79` | DB writes in `create()` already use `?` placeholders (lines 68-79), so SQLi is not the primary gap; missing strict type/schema allowlisting on `req.body` and output-encoding guarantees | Enforce server-side schema/type validation before `loan_basic_detail.create()` and `online_loan.create()`; keep responses as `application/json` with `X-Content-Type-Options: nosniff` | Replay `POST /api/v1/loan/online` with canary payload; revert middleware/validator diff if valid clients break |
| F-03 | Auth token & session handling | `Bank-Transaction-And-Loan-Processing-System-Backend/routes/user.router.js:15-62` | Auth middleware gates requests; verify secret/expiry handling and generic error responses | Keep JWT verification server-side; return uniform `401` without stack traces or internal details | Auth middleware unit tests; revert commit if lockout occurs |
