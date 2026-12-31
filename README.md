# Microfinance Lending Platform Security Assessment

## Task 1: Scope Definition & Local Lab Setup

### Scope & Rules of Engagement (ROE)
- **Target:** `Bank-Transaction-And-Loan-Processing-System-Backend` (Node.js/Express API with MariaDB `bank` database, 13 tables imported from `Dump20240216.sql`).
- **In Scope:** Local API endpoints (`/api/v1/*`) and local database schema/configuration during authorized lab testing.
- **Out of Scope:** External networks, LAN hosts on `192.168.18.0/24`, host OS services outside port `3000`/`3306`, and denial-of-service testing.
- **Rules of Engagement:** Test strictly on localhost (`127.0.0.1`) using local lab data only; keep changes non-destructive and reproducible.

### Network Isolation & Verification
- Updated `index.js` (line 159) to bind explicitly to `127.0.0.1` instead of all interfaces.
- Loopback check (`127.0.0.1:3000`) returned `HTTP/1.1 200 OK` with `{"message":"ok"}` (`evidence/curl_localhost.txt`).
- Interface IP check (`192.168.18.211:3000`) returned `Connection refused` (`evidence/curl_vm_ip_refused.txt`).

### Setup Steps & Evidence Commands
- Source Repository: Cloned Bank-Transaction-And-Loan-Processing-System-Backend into the local assessment workspace.
- Database Import: Started the MariaDB service, created the bank database, and imported the 13-table schema and seed data from Dump20240216.sql.
- Server Startup & Isolation: Updated index.js (line 159) to bind exclusively to 127.0.0.1 on port 3000, started the backend server, and verified the loopback socket bind.
- Loopback Evidence Command (evidence/curl_localhost.txt): curl -i http://127.0.0.1:3000/ > evidence/curl_localhost.txt
- Interface IP Refusal Command (evidence/curl_vm_ip_refused.txt): curl -v http://192.168.18.211:3000/ > evidence/curl_vm_ip_refused.txt 2>&1

## Task 5 Deliverables
- [Remediation Plan](./REMEDIATION_PLAN.md)
- [Incident Response Runbook](./RUNBOOK.md)

## Closing Note

This assessment covers `Bank-Transaction-And-Loan-Processing-System-Backend` across auth/session handling, access control, and input/error handling (7 findings: **3 High, 3 Medium, 1 Low**). Top risks: logged-out or pre-reset tokens remain valid, and loans can be created and auto-approved without amount bounds. See `REMEDIATION_PLAN.md` for finding severities and developer fixes.
