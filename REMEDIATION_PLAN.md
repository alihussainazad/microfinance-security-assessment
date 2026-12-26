# Remediation Plan

| Finding | Route / File | Root Cause | Developer Fix | Verification |
| --- | --- | --- | --- | --- |
| Auth gate on loan route | `POST /api/v1/loan/online` | Missing/malformed bearer token returns `401` (not an injection flaw) | Keep JWT middleware enforced; document auth error codes separately from input findings | Replay with valid borrower token |
| Input validation / XSS canary | Loan & auth handlers | Untrusted string fields lack strict schema/output encoding | Validate with allowlists/schemas server-side; encode/escape on output | Regression test with canary payload |
