# 01 — Project Overview

## What Is RegulaTrack?

**RegulaTrack** is a full-stack **Financial Transaction Monitoring & Regulatory Compliance Reporting Platform** designed for banks and fintech institutions.

In real banking operations, compliance teams cannot manually inspect every transaction. RegulaTrack solves this by:
1. **Screening transactions in real time** against 6 deterministic Anti-Money Laundering (AML) rules and each customer's historical transaction baseline.
2. **Automatically creating and routing alerts** to the least-loaded Compliance Officer with a **24-hour statutory review SLA**.
3. **Enforcing Separation of Duties (SoD)** across three distinct roles so the person who enters a transaction cannot clear their own alert or alter audit logs.
4. **Generating statutory PDF reports** (SAR/STR and CTR) with **Apache PDFBox**, sealing them with **SHA-256 checksums** for tamper detection, and archiving them to **AWS S3** (or a local `./reports` fallback directory).

---

## Verified Tech Stack (From `backend/pom.xml` & `frontend/package.json`)

| Layer | Technologies |
| :--- | :--- |
| **Backend Core** | Java 17, Spring Boot 3.2.5, Spring Web, Bean Validation |
| **Security & Auth** | Spring Security 6 (Stateless), JWT (`io.jsonwebtoken:jjwt` 0.12.5), BCrypt password hashing |
| **Persistence** | Spring Data JPA, Hibernate, H2 In-Memory DB (default `dev` profile), MySQL 8 (`mysql-connector-j`) |
| **PDF & Crypto** | Apache PDFBox 2.0.30, Java `MessageDigest` (`SHA-256`) |
| **Cloud Storage** | AWS SDK for Java v2 (`software.amazon.awssdk:s3` 2.25.16) with local filesystem fallback |
| **API Docs** | Springdoc OpenAPI 3 (`2.3.0`) — Swagger UI at `/swagger-ui.html` |
| **Frontend** | React 18.3, Vite 5.2, React Router DOM v7, Axios, Lucide React, Tailwind CSS 3.4 + custom `App.css` |
| **Testing** | JUnit 5, Mockito, Spring Security Test (`backend/src/test/java/com/regulatrack/`) |
| **Containerization** | Docker & Docker Compose (MySQL 8 + Spring Boot + Nginx SPA/reverse proxy) |

---

## Three Roles & Separation of Duties (`SecurityConfig.java`)

RegulaTrack enforces **Role-Based Access Control (RBAC)** both at the Spring Security HTTP filter level and with `@PreAuthorize` annotations on controllers:

| Feature / Endpoint Area | `ROLE_BRANCH_OFFICER` | `ROLE_COMPLIANCE_OFFICER` | `ROLE_ADMIN` |
| :--- | :---: | :---: | :---: |
| **Onboard & Edit Customers (`/api/customers`)** | Create & Update + Read | No Access | Read-Only |
| **Record Transactions (`POST /api/transactions`)** | Create + View Own (`/my`) | View All Ledger | View All Ledger |
| **Review Flagged Alerts (`PUT /api/alerts/{id}/review`)** | No Access | Review Assigned Cases | Read All + Extend Expired |
| **Extend Expired Alerts (`PUT /api/alerts/{id}/extend`)** | No Access | No Access | Grant 1× 24h Extension |
| **Generate / Download / Verify PDF Reports (`/api/reports`)** | No Access | Full Access | No Access |
| **Daily Compliance Summaries (`/api/daily-summaries`)** | No Access | Read | Read |
| **Manage Users, Risk Rules, Watchlist, Audit Logs** | No Access | No Access | Full Access |

---

## Pre-Seeded Demo Data (`DataSeeder.java`)

Every time the backend starts in default H2 mode, `DataSeeder` automatically populates:

### 1. User Accounts (Autofill buttons exist on the Login screen)
| Role | Username | Password | Display Name |
| :--- | :--- | :--- | :--- |
| **Branch Officer** | `branch` | `branch123` | Ramesh Patel |
| **Compliance Officer** | `officer` | `officer123` | Sunita Rao |
| **Compliance Officer 2** | `officer2` | `officer123` | Amitabh Sen |
| **Administrator** | `admin` | `admin123` | Chief System Administrator |

### 2. Sample Customers & Baselines
| Customer | Account | PAN | Type | Historical Avg | Demo Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vikram Sharma** | `ACC-100201` | `ABCDE1234F` | Individual | ₹20,000.00 | **Primary 10× Anomaly demo** (₹2,00,000 vs ₹20,000) |
| **Priya Sundaram** | `ACC-100202` | `BKFPS8821K` | Individual | ₹35,000.00 | Pre-seeded `< 4h left` (RED) open alert |
| **Apex Global Logistics Pvt Ltd** | `ACC-900301` | `AABCA5541L` | Business | ₹2,50,000.00 | Pre-seeded `> 8h left` (GREEN) high-value alert |
| **Rajesh Khanna** | `ACC-100204` | `CDEFG5678H` | Individual | ₹15,000.00 | Pre-seeded `4–8h left` (ORANGE) open alert |
| **Ananya Deshmukh** | `ACC-100205` | `XYZAB9012M` | Individual | ₹50,000.00 | **Watchlist match demo** (PAN `XYZAB9012M` is watchlisted) |

### 3. Pre-Seeded Alerts & Daily Summaries
- **4 Alerts** assigned to `officer` covering every SLA visual state:
  - **1 `EXPIRED` alert** (Vikram Sharma, ₹2,50,000, `extensionCount = 0`) — ready for the Admin "Grant 1 More Day" demo.
  - **1 Due Soon (`< 4h`, RED)** alert (Priya Sundaram).
  - **1 Warning (`4–8h`, ORANGE)** alert (Rajesh Khanna).
  - **1 Fresh (`> 8h`, GREEN)** alert (Apex Global Logistics).
- **3 Daily Summaries** from the past 3 days, including a certified **`NIL REPORT`** (0 flagged transactions).
