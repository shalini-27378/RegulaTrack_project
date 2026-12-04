# 04 — Interview Demo Script & Technical Q&A

## Pre-Demo Checklist (Do This 2 Minutes Before the Call)

1. Start both servers (`start-all.bat` or two terminals) and confirm `http://localhost:5173` loads the **RegulaTrack** login page.
2. Open a second browser tab to `http://localhost:8080/swagger-ui.html` (great for showing API structure if asked).
3. Keep `backend/src/main/java/com/regulatrack/service/RiskAnalysisService.java` open in your IDE/editor in case the interviewer asks to inspect code.

---

## 5-Minute Live Demo Walkthrough (All 3 Roles)

Tell the story chronologically as a real banking transaction moves from intake → compliance investigation → regulatory filing → administrative governance.

### Act 1 — Branch Officer: Real-Time AML Anomaly Detection (`branch` / `branch123`)
1. On `/login`, click the **Branch Officer** quick demo button and click **Sign In**.
2. Briefly point out the **Branch Dashboard** (customer onboarding & transaction monitoring).
3. Click **Add Transaction** in the top navbar (`/branch/add-transaction`).
4. Point out that **Vikram Sharma (`ACC-100201`)** has a historical baseline average of **₹20,000.00**.
5. Click the blue preset button: **`10× Anomaly: Rs 2,00,000 vs Rs 20,000`** (or type `200000` manually).
   - Point out the live **Computed Ratio vs Baseline** box turning red at **`10.0×`**.
6. Click **Process / Record Transaction**.
7. **Key Talking Point:**
   - Show the immediate red verdict: **Score `60 / 100`, `MEDIUM` Risk, Flagged** with exact reason: `"Amount is 10.0x higher than customer average (Rs 20,000.00)"`.
   - Explain that an alert was simultaneously created and auto-assigned to the **least-loaded Compliance Officer** with a **24-hour statutory countdown**.
8. Click **Logout**.

*(Optional extra demo here: Switch customer to **Ananya Deshmukh (`ACC-100205`)** with any small amount like `5000` to show **Rule 6 Watchlist Match** triggering `+50` pts automatically on PAN `XYZAB9012M`!)*

---

### Act 2 — Compliance Officer: SLA Countdown, Investigation & PDF/SHA-256 (`officer` / `officer123`)
1. Click the **Compliance Officer** quick demo button and **Sign In**.
2. On **Officer Dashboard** & **Alerts** (`/officer/alerts`), point out the **color-coded 24h SLA countdown badges** seeded by `DataSeeder`:
   - **Red (`< 4h left`, Due soon)**, **Orange (`4–8h left`)**, **Green (`> 8h left`)**, and **Dark Red (`EXPIRED`)**.
3. Open the newly created alert for **Vikram Sharma** (**Review Case**).
4. Under **Review Disposition**:
   - Select **`UNDER_REVIEW`**, enter remarks: `"Contacted branch manager to verify commercial invoice"`, and submit.
   - Then select **`ESCALATED`**, enter remarks: `"Customer unable to substantiate fund source. Escalating for STR filing."`, and submit.
   - Point out the **Case Audit Timeline** updating chronologically with actor, old status → new status, remarks, and timestamp.
5. Click **Daily Summaries** (`/officer/daily-summaries`) in the navbar:
   - Point out the automated 11:00 PM EOD summaries and highlight the green **`NIL REPORT`** badge (proving statutory compliance reporting even on days with 0 violations).
6. Click **Reports** (`/officer/reports`) in the navbar:
   - Keep **`Suspicious Activity Report (SAR / STR)`** selected and click **Generate Report**.
   - Click **Download PDF** and open the downloaded file to show the **Apache PDFBox** double-bordered regulatory certificate, transaction table, baseline comparison, and 3-party signature block.
   - Back in the UI, click **Verify Hash** on that report row:
     - Show **`CRYPTOGRAPHIC VERIFICATION PASSED: NON-REPUDIATED & TAMPER-PROOF`** with matching **Stored SHA-256 Hash** and **Recalculated SHA-256 Hash**.
7. Click **Logout**.

---

### Act 3 — Administrator: Governance, Extensions & Audit Trail (`admin` / `admin123`)
1. Click the **Admin** quick demo button and **Sign In**.
2. Click **Expired Alerts** (`/admin/expired-alerts`):
   - Explain that an automated scheduler (`AlertExpiryScheduler`) expires cases unreviewed after 24 hours.
   - Click extend on the pre-seeded expired alert for Vikram Sharma, enter a mandatory audit reason (e.g., `"Officer awaiting SWIFT KYC response from correspondent bank"`), and submit.
   - Point out that it grants **one single 24-hour extension** (`extensionCount = 1`) and resets status to `OPEN`.
3. Click **Risk Rules** (`/admin/rules`) & **Watchlist** (`/admin/watchlist`):
   - Show that AML thresholds/points are database-driven (editable at runtime without redeploying code) and watchlist PAN/account surveillance is centralized here.
4. Click **Audit Logs** (`/admin/audit-logs`):
   - Show the end-to-end immutable trail of logins, transaction recording, alert assignment, case transitions, report generation, SHA-256 verification, and deadline extension.

---

## Top Technical Interview Questions & Crisp Answers

### 1. Why did you use a rule-based scoring engine instead of ML?
- *"Regulatory banking systems (under RBI / FIU-IND / PMLA guidelines) require deterministic, 100% explainable decisions. Every point in `RiskAnalysisService` maps to an auditable rule code (`RULE_DEVIATION`, `RULE_HIGH_VALUE`, `RULE_STRUCTURING`, `RULE_RAPID_ACTIVITY`, `RULE_NEW_CUSTOMER`, `RULE_WATCHLIST`) and produces a human-readable `flagReason` that compliance officers and regulators can defend."*

### 2. How does the 10× anomaly detection work without crashing on new customers?
- *"In `RiskAnalysisService.evaluateRule1Deviation`, we divide the transaction amount by `customer.getAverageMonthlyTransaction()`. If `historicalAvg` is `null` or `<= 0` (first-time customer), the rule safely returns `0` to avoid division-by-zero—while `RULE_NEW_CUSTOMER` covers large transactions on accounts less than 7 days old."*

### 3. If a customer gets one ₹2,00,000 spike, doesn't that ruin their ₹20,000 baseline?
- *"We update the baseline with exponential smoothing (`0.8 * oldAvg + 0.2 * newAmount` in `updateCustomerMetrics`), so a single outlier shifts the baseline gradually rather than replacing the historical average overnight."*

### 4. How do you enforce Separation of Duties (SoD)?
- *"In `SecurityConfig` and `@PreAuthorize` annotations: `ROLE_BRANCH_OFFICER` can onboard customers and record transactions, `ROLE_COMPLIANCE_OFFICER` can investigate only alerts assigned to them and generate/verify regulatory PDFs, and `ROLE_ADMIN` manages users, rules, watchlist, audit logs, and single-use alert extensions—with no transaction creation or alert-clearing privileges."*

### 5. How are alerts distributed across multiple compliance officers?
- *"`AlertService.createAndAssignAlert()` queries all enabled `ROLE_COMPLIANCE_OFFICER` accounts and picks the officer with the minimum `countByAssignedToAndStatus(officer, AlertStatus.OPEN)`. That implements least-loaded queue balancing."*

### 6. How does SHA-256 verification prove a report wasn't tampered with?
- *"When `ReportService.generateReport()` creates the PDF bytes via Apache PDFBox, `Sha256Util` computes the SHA-256 digest of the exact byte stream and stores it in the database before archiving the file. Later, `verifyReport()` fetches the archived bytes from S3 or local storage, recomputes SHA-256 via `MessageDigest`, and compares both 64-character hex strings. Modifying even one byte changes the hash completely."*

### 7. What happens if AWS S3 isn't configured or fails?
- *"`StorageService` uses `ObjectProvider<S3Client>`. When `aws.s3.enabled=false` (local/demo mode) or if an S3 upload throws an exception, it seamlessly falls back to writing/reading from `storage.local-dir` (`./reports`), so the platform never breaks offline."*

### 8. How do your background schedulers handle deadlines?
- *"We have three `@Scheduled` jobs: `AlertReminderScheduler` (flags `OPEN` alerts past 20h), `AlertExpiryScheduler` (moves unreviewed `OPEN`/`UNDER_REVIEW` alerts past 24h to `EXPIRED`), and `DailySummaryScheduler` (runs via cron at 11:00 PM to aggregate daily metrics or emit a certified `NIL REPORT`)."*

### 9. Why use `BigDecimal` instead of `double` for money?
- *"Floating-point types (`double`/`float`) suffer binary rounding errors in base-10 currency arithmetic. All monetary fields (`amount`, `averageMonthlyTransaction`, `totalAmount`) use `BigDecimal` with explicit `RoundingMode.HALF_UP`."*

### 10. How did you test the backend?
- *"We wrote JUnit 5 and Mockito unit tests covering `RiskAnalysisServiceTest`, `AlertWorkflowTest`, `ReportServiceTest`, `PdfReportServiceTest`, `DailySummaryServiceTest`, and `Sha256UtilTest`, runnable via `.\mvnw.cmd test`."*
