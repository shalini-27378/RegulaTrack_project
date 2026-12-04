# RegulaTrack — Complete Project & Interview Guide

Welcome to your **RegulaTrack** guide folder (`regular track/guide/`). Everything here is written directly from the actual source code in this repository so you can understand the system end-to-end, run it smoothly on your Windows machine, and deliver a confident live demo in technical interviews.

---

## Guide Index

| File | What You Will Learn |
| :--- | :--- |
| [01-PROJECT-OVERVIEW.md](./01-PROJECT-OVERVIEW.md) | What RegulaTrack does, business problem, exact tech stack, 3-role RBAC matrix, and pre-seeded demo accounts & customers. |
| [02-HOW-IT-WORKS.md](./02-HOW-IT-WORKS.md) | End-to-end architecture, JWT security flow, all 6 AML risk rules & scoring math, alert SLA schedulers, PDFBox + SHA-256 integrity, and AWS S3 fallback. |
| [03-HOW-TO-RUN.md](./03-HOW-TO-RUN.md) | Exact steps to start the backend and frontend on Windows (Java 17 + Node.js 24 already detected), URLs, tests, and troubleshooting. |
| [04-INTERVIEW-DEMO-AND-QA.md](./04-INTERVIEW-DEMO-AND-QA.md) | 30-second pitch, 5-minute live click-by-click demo script across all 3 roles, and top technical interview Q&As. |

---

## 30-Second Elevator Pitch

> *"RegulaTrack is a full-stack banking AML (Anti-Money Laundering) transaction monitoring and regulatory compliance platform built with Java 17, Spring Boot 3, Spring Security + JWT, and React 18. Whenever a branch officer records a transaction, a 6-rule deterministic risk engine evaluates it in real time against the customer's historical baseline—such as flagging a ₹2,00,000 transaction against a ₹20,000 average (10× spike)—automatically creates and assigns an alert with a 24-hour SLA countdown, compiles statutory SAR/CTR PDFs using Apache PDFBox, seals them with SHA-256 cryptographic hashes for tamper detection, and archives them to AWS S3 with local fallback."*

---

## Quick Launch Summary (VS Code + Local Dev Mode)

On this Windows machine, **OpenJDK 17**, **Apache Maven 3.9.16**, **Node.js 24 / npm 11**, and **VS Code** are already installed (Docker is not installed, so use the local H2 mode):

1. **Open in VS Code:**
   ```powershell
   code "C:\Users\ASUS\OneDrive\Desktop\regular track"
   ```
2. **First time only (install frontend packages):**
   ```powershell
   cd "C:\Users\ASUS\OneDrive\Desktop\regular track\frontend"
   npm install
   ```
3. **Start both servers (in two VS Code terminals):**
   - Backend: `cd "C:\Users\ASUS\OneDrive\Desktop\regular track\backend"; mvn spring-boot:run`
   - Frontend: `cd "C:\Users\ASUS\OneDrive\Desktop\regular track\frontend"; npm run dev`
4. **Open in browser:**
   - **Web App:** `http://localhost:5173`
   - **Swagger API Docs:** `http://localhost:8080/swagger-ui.html`
   - **H2 Database Console:** `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:regulatrack_db`, User: `sa`, Password: *(blank)*)
