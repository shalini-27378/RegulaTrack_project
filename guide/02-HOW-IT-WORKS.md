# 02 — How RegulaTrack Works (Architecture & Internals)

## 1. End-to-End Request & Security Flow

```text
React SPA (localhost:5173)
  │  Axios interceptor attaches: Authorization: Bearer <JWT>
  ▼
JwtAuthenticationFilter  ──► Validates HMAC-SHA256 JWT (JwtTokenProvider)
  │                          Loads UserDetails & Role into SecurityContext
  ▼
SecurityConfig (Stateless) ─► Enforces URL-level & @PreAuthorize RBAC
  │
  ▼
REST Controller (/api/...) ─► Validates DTO (@Valid) -> Calls Service Layer
  │
  ▼
Service Layer ─────────────► Business logic, AML engine, PDF, SHA-256, AuditLog
  │
  ▼
Spring Data JPA / Hibernate ─► H2 (dev) or MySQL 8 (prod)
```

- **Stateless Auth (`SecurityConfig.java`):** `SessionCreationPolicy.STATELESS`. No HTTP sessions are stored on the server. Every API request carries a JWT signed with HMAC-SHA256 (`app.jwt.expiration-ms=86400000`, i.e., 24 hours).
- **Frontend Auth (`frontend/src/services/api.js`):** Stores the JWT under `localStorage` key `regulatrack_token`. A response interceptor automatically logs out and redirects to `/login` on HTTP `401`.

---

## 2. Real-Time AML Risk Scoring Engine (`RiskAnalysisService.java`)

When a Branch Officer submits `POST /api/transactions`, `TransactionService.recordTransaction()` calls `RiskAnalysisService.evaluateTransaction(transaction)` **synchronously before saving**.

All 6 rules are loaded dynamically from the `risk_rules` database table (so an Admin can adjust thresholds, points, or enable/disable rules at runtime):

| # | Rule Code | Condition | Default Points | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| 1 | `RULE_DEVIATION` | `amount / historicalAvg >= 10.0` (or `>= 5.0`) | **+60** (10×) / **+40** (5×) | Detects sudden spikes vs customer's normal spending |
| 2 | `RULE_HIGH_VALUE` | `amount >= ₹10,00,000` | **+30** | Statutory Cash Transaction Report (CTR) threshold |
| 3 | `RULE_STRUCTURING` | `>= 3` txns in 24h between `₹9,00,000` and `₹9,99,999` | **+40** | Detects smurfing/splitting amounts to dodge the ₹10L threshold |
| 4 | `RULE_RAPID_ACTIVITY` | `> 5` txns by same customer within 1 hour | **+20** | Detects high-velocity burst activity / account takeover |
| 5 | `RULE_NEW_CUSTOMER` | Account created `< 7 days` ago AND `amount > ₹1,00,000` | **+20** | Flags early large movement on newly onboarded accounts |
| 6 | `RULE_WATCHLIST` | Customer PAN or Account Number matches `watchlist` table | **+50** | Surveillance hit against flagged entities |

### Score & Risk Level Calculation
- Total points are capped at **100**: `finalScore = Math.min(100, totalScore)`
- Classification:
  - **LOW (`< 40`):** `flagged = false` (Cleared automatically)
  - **MEDIUM (`40 – 69`):** `flagged = true` (Creates Compliance Alert)
  - **HIGH (`>= 70`):** `flagged = true` (Creates Compliance Alert)

### Rolling Customer Baseline Update
After evaluating the transaction, `RiskAnalysisService.updateCustomerMetrics()` updates the customer's `averageMonthlyTransaction` using exponential smoothing:
$$\text{newAvg} = (0.8 \times \text{oldAvg}) + (0.2 \times \text{txnAmount})$$
This prevents a single outlier spike from completely overwriting the customer's historical profile while still adapting gradually to legitimate growth. It also elevates the customer's `riskRating` (`LOW -> MEDIUM -> HIGH`) when flagged.

---

## 3. Alert Assignment, SLA Countdown & Schedulers

When `transaction.isFlagged()` is `true`, `AlertService.createAndAssignAlert()` runs:

1. **Least-Loaded Officer Assignment:** Queries all active `ROLE_COMPLIANCE_OFFICER` users (`officer` and `officer2`) and assigns the new alert to whichever officer currently has the **fewest `OPEN` alerts**.
2. **24-Hour Statutory Deadline:** Sets `assignedAt = now`. The UI (`countdown.js`) computes remaining time against `assignedAt + 24 hours`:
   - **Green:** `> 8 hours` left
   - **Orange:** `4–8 hours` left
   - **Red (`Due soon`):** `< 4 hours` left
   - **Dark Red (`EXPIRED`):** Past 24 hours
3. **Allowed Status Transitions (`AlertStatus.java`):**
   - `OPEN` → `UNDER_REVIEW`, `CLEARED`, `ESCALATED`
   - `UNDER_REVIEW` → `CLEARED`, `ESCALATED`
   - `EXPIRED` → `CLEARED`, `ESCALATED` (officers can still resolve expired cases; only the scheduler can set `EXPIRED`)
   - `CLEARED` and `ESCALATED` are **terminal states** (cannot be modified).
   - Every transition appends an entry to `alert_history` (visible as the **Case Audit Timeline**).

### Three Background Schedulers (`backend/src/main/java/com/regulatrack/scheduler/`)
| Scheduler | Schedule | Behavior |
| :--- | :--- | :--- |
| `AlertReminderScheduler` | Every `alert.scheduler.interval` (default 1h) | Flags `OPEN` alerts `> 20h` old with `reminderSent = true` and logs a 4-hour warning. |
| `AlertExpiryScheduler` | Every `alert.scheduler.interval` (default 1h) | Moves unreviewed `OPEN` or `UNDER_REVIEW` alerts `> 24h` old to `EXPIRED`, sets `expiredAt`, writes `AlertHistory` & `AuditLog`. |
| `DailySummaryScheduler` | Daily at `23:00` (`summary.cron=0 0 23 * * *`) | Aggregates daily flagged count, HIGH/MEDIUM breakdown, volume, open/expired counts; generates a **NIL REPORT** if 0 transactions were flagged. |

### Single Admin Deadline Extension (`PUT /api/alerts/{id}/extend`)
- Only `ROLE_ADMIN` can extend an `EXPIRED` alert, and must provide a written `reason`.
- Resets status to `OPEN`, sets `assignedAt = now` (fresh 24-hour SLA), clears `expiredAt`, and sets `extensionCount = 1`.
- A second extension on the same alert is strictly rejected (`extensionCount >= 1`).

---

## 4. Regulatory PDF Compilation, SHA-256 Seal & Storage

Handled by `ReportService.java`, `PdfReportService.java`, `Sha256Util.java`, and `StorageService.java`:

1. **Report Types (`POST /api/reports/generate`):**
   - `SUSPICIOUS_ACTIVITY` (SAR / STR): Queries all flagged transactions in `[startDate, endDate]`.
   - `HIGH_VALUE_SUMMARY` (CTR): Queries all transactions `>= ₹10,00,000` in `[startDate, endDate]`.
2. **Apache PDFBox Generation (`PdfReportService`):**
   - Builds an A4 PDF programmatically (no HTML-to-PDF conversion) with a double-line statutory border, summary metrics, itemized transaction table, 3-month baseline comparison vs current spike, and 3-party sign-off block.
3. **SHA-256 Cryptographic Non-Repudiation (`Sha256Util`):**
   - Computes the 64-character hex SHA-256 digest of the **exact generated PDF byte array** and stores it in `reports.file_hash`.
   - When the Compliance Officer clicks **Verify Hash** (`GET /api/reports/{id}/verify`), `ReportService.verifyReport()` reads the stored file bytes back from storage, recalculates SHA-256, and compares `recalculatedHash.equalsIgnoreCase(report.getFileHash())`. Even a 1-byte modification to the archived PDF immediately triggers a `TAMPERED` verdict.
4. **Hybrid Storage (`StorageService`):**
   - If `aws.s3.enabled=true` and `S3Client` is configured (`AwsS3Config`), uploads to `s3://<bucket>/reports/<filename>` (and falls back locally on error).
   - In local/demo mode (`aws.s3.enabled=false`), writes to `storage.local-dir` (default `./reports` inside `backend/`).

---

## 5. Immutable Audit Trail (`AuditService.java`)

Critical security and compliance actions (`LOGIN`, `RECORD_TRANSACTION`, `ASSIGN_ALERT`, `REVIEW_ALERT`, `ALERT_EXPIRED`, `EXTEND_ALERT`, `GENERATE_REPORT`, `VERIFY_REPORT`, rule/watchlist/user updates) are persisted to `audit_logs` with `username`, `action`, `details`, and `timestamp`, viewable by `ROLE_ADMIN` on the **Audit Logs** page.
