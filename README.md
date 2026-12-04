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
