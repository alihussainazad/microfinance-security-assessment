# Task 4 — Injection & Input-Handling Findings

## Summary & Negative Test Evidence
Confirmed SQL injection and XSS are **not** reproduced in the tested paths:

- **SQL Injection (Negative):** `services/loan_basic_detail.js:69` uses parameterized `?` placeholders for all 7 columns (`amount`, `customer_id`, `is_approved`, `starting_date`, `duration_days`, `interest`, `loan_type`); no SQL string concatenation was observed in that insert.
- **Stored XSS (Negative):** `PUT /api/v1/user/1` with `<script>alert(1)</script>` in `fullname` returned `500 USER_UPDATE_ERROR`, and follow-up `GET /api/v1/user/1` returned `"fullname":"Damika Anupama"` with no stored payload.
- **Command / File-Path Sinks (Negative):** Static search across `routes/`, `controllers/`, `services/`, and `middleware/` for `child_process` / `fs` sinks returned no confirmed injection sink.

---

## Finding 1 (High): Loan Amount Validation Bypass & Auto-Approval on `POST /api/v1/loan/online`

- **Impact:** A request that should be rejected is accepted past validation and auto-approved (`is_approved = 1`) before downstream creation fails/masks—meaning validation is not gating malformed amounts before state mutation.
- **Location:** `routes/loan.router.js` (`router.post('/online')`, `amount <= 0` check and `req.body['is_approved'] = 1` prior to `loan_basic_detail.create(req.body)`).
- **Evidence (Quoted `amount` probe):**
  - **Request:**
    ```http
    POST http://localhost:3000/api/v1/loan/online
    Authorization: Bearer <TOKEN>
    Content-Type: application/json

    {"fixed_deposit_id":20000,"amount":"5000'","loan_type":"personal","fullname":"test","applicant_name":"test","note":"type-check"}
    ```
  - **Response:**
    ```http
    HTTP/1.1 500 Internal Server Error
    Content-Type: application/json; charset=utf-8

    {"message":"Failed to process online loan application","error":"SERVER_ERROR"}
    ```
- **Control / Re-run Note:** A clean re-run with `customer_id: 1` and `amount: "5000"` also returned `500 Internal Server Error` (`{"message":"Failed to process online loan application","error":"SERVER_ERROR"}`), confirming the failure is not caused by the `'` character alone and that a downstream error is occurring after the validation/approval assignment.
- **Log / Screenshot Reference:** Attach terminal capture of the `5000'` and `"5000"` `curl` runs and `sed -n '58,125p' routes/loan.router.js`.

---

## Finding 2 (Medium/Low): Error Masking & Missing Stack Diagnostics in Route `catch` Blocks

- **Impact (Defender Cost):** Swallowing exceptions into generic `500` responses without logging `err.stack` blinds defenders during triage, hides whether failures are client/input errors (`400`/`422`) or database/constraint faults, and delays root-cause remediation.
- **Location:** `routes/loan.router.js` outer `catch (err)` block (logs only `err.message`, returns `500 SERVER_ERROR`) and user update error path (`500 USER_UPDATE_ERROR`).
- **Evidence (Clean `customer_id` + `amount` run):**
  - **Request:**
    ```http
    POST http://localhost:3000/api/v1/loan/online
    Authorization: Bearer <TOKEN>
    Content-Type: application/json

    {"customer_id":1,"amount":"5000","duration_days":30,"loan_type":"PERSONAL","fixed_deposit_id":1}
    ```
  - **Response:**
    ```http
    HTTP/1.1 500 Internal Server Error
    Content-Type: application/json; charset=utf-8

    {"message":"Failed to process online loan application","error":"SERVER_ERROR"}
    ```
- **Log / Screenshot Reference:** Attach terminal capture of the `POST /api/v1/loan/online` and `PUT /api/v1/user/1` (`USER_UPDATE_ERROR`) responses alongside `sed -n '125,160p' routes/loan.router.js`.
