# Incident Response Runbook (2 a.m. On-Call)

## 1. Containment
- Revoke or rotate compromised JWT signing keys/secrets and invalidate active sessions if token abuse is suspected.
- Block offending source IPs or abusive API tokens at the reverse proxy/WAF; keep auth middleware enforced on `POST /api/v1/loan/online` and `POST /api/v1/user/auth`.
- Disable or rate-limit risky paths cleanly without renaming production routes or relying on UI-only checks.

## 2. Evidence Gathering
- Snapshot raw HTTP access/error logs, request headers (redacting secrets), timestamps, and reverse-proxy configs before mutating state.
- Record active Node/MariaDB process state, open connections, and SHA-256 hashes of suspect files into an immutable incident folder.
- Preserve database audit/transaction rows needed for forensics without altering production schemas mid-incident.

## 3. Communication
- Escalate immediately to the client's designated Security Lead (on-call security contact) and Backend Owner (service maintainer on the repo) on confirmed auth bypass, data exfiltration, or active injection/RCE; replace with named contacts in the private incident ticket.
- Post status updates every 30 minutes during active containment and every 2 hours during monitoring.
- Hand off a concise timeline logged in UTC (with PKT offset noted as UTC+5), affected endpoints, mitigation applied, and open follow-ups at each 8-hour on-call handoff (rotating between primary and backup on-call engineers).
