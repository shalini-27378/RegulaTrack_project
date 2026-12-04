# 03 — How to Run RegulaTrack on Windows (VS Code & Browser)

## Prerequisites Check (Verified on This System)

| Requirement | Required | Detected on This PC | Status |
| :--- | :--- | :--- | :---: |
| **Java JDK** | 17+ | OpenJDK 17.0.20 (Temurin) | Ready |
| **Apache Maven** | 3.9+ | Apache Maven 3.9.16 (`mvn`) | Ready |
| **Node.js & npm** | Node 18+ | Node v24.11.0 / npm 11.6.1 | Ready |
| **VS Code** | Any recent | `code` CLI installed | Ready |
| **Docker** *(Optional)* | Docker Desktop | Not installed | Use Local Mode below |

---

## Step 1 — Open the Project in VS Code

From PowerShell or Command Prompt:
```powershell
code "C:\Users\ASUS\OneDrive\Desktop\regular track"
```
Or open **VS Code** → **File → Open Folder...** → select `C:\Users\ASUS\OneDrive\Desktop\regular track`.

---

## Step 2 — Install Frontend Dependencies (First Time Only)

In a VS Code terminal (`Ctrl + `` `), run:
```powershell
cd "C:\Users\ASUS\OneDrive\Desktop\regular track\frontend"
npm install
```
*(You only need to do this once unless `package.json` changes.)*

---

## Step 3 — Start Backend & Frontend in VS Code

### Option A — One-Key VS Code Launch (Recommended)
This project now includes `.vscode/tasks.json` and `.vscode/launch.json`:
- **Press `Ctrl + Shift + B`** (or **Terminal → Run Build Task...**): Starts both **Start Backend (Spring Boot)** (`8080`) and **Start Frontend (Vite React)** (`5173`) together in split VS Code terminals.
- **Press `F5`** (Run and Debug → **Open RegulaTrack in Chrome** or **Open RegulaTrack in Edge**): Starts both servers automatically and opens `http://localhost:5173` in your browser.
  - *(Note: If the servers are already running in the background on ports `8080`/`5173`, stop them first before running `F5` / `Ctrl + Shift + B`, or simply open `http://localhost:5173` in your browser.)*

### Option B — Manual Two-Terminal Launch in VS Code
Open **two split terminals** inside VS Code (click the split terminal icon or press `Ctrl + Shift + 5`):

1. **Terminal 1 — Start Spring Boot Backend (Port `8080`)**
   ```powershell
   cd "C:\Users\ASUS\OneDrive\Desktop\regular track\backend"
   mvn spring-boot:run
   ```
   Wait until you see:
   - `RegulaTrack database seeding complete.`
   - `Started RegulaTrackApplication`

   *(Tip: System `mvn` is recommended on this PC because `mvnw.cmd` tries to download an older `maven-wrapper.jar` over HTTPS, which can fail if the wrapper URL is blocked/deprecated.)*

2. **Terminal 2 — Start React + Vite Frontend (Port `5173`)**
   ```powershell
   cd "C:\Users\ASUS\OneDrive\Desktop\regular track\frontend"
   npm run dev
   ```
   Wait until Vite prints:
   - `Local: http://localhost:5173/`

---

## Step 4 — Open in Your Web Browser

| Service | URL | Notes |
| :--- | :--- | :--- |
| **RegulaTrack Web App** | `http://localhost:5173` | Main React UI (click a Quick Demo Login button: `Branch Officer`, `Compliance Officer`, or `Admin`) |
| **Backend REST API** | `http://localhost:8080/api` | Spring Boot 3 API |
| **Swagger / OpenAPI UI** | `http://localhost:8080/swagger-ui.html` | Interactive REST API docs |
| **H2 Database Console** | `http://localhost:8080/h2-console` | JDBC URL: `jdbc:h2:mem:regulatrack_db` \| User: `sa` \| Password: *(empty)* |

---

## Running Automated Backend Tests

RegulaTrack includes JUnit 5 & Mockito tests in `backend/src/test/java/com/regulatrack/` (`AlertWorkflowTest`, `DailySummaryServiceTest`, `PdfReportServiceTest`, `ReportServiceTest`, `RiskAnalysisServiceTest`, `Sha256UtilTest`).

Run them with:
```powershell
cd "C:\Users\ASUS\OneDrive\Desktop\regular track\backend"
mvn test
```

---

## Optional Production Modes (Reference)

1. **Local MySQL 8 Mode:**
   - Start MySQL 8 locally and run Spring Boot with `mvn spring-boot:run "-Dspring-boot.run.profiles=mysql"` (see `backend/src/main/resources/application-mysql.properties`).
2. **Docker Compose Mode (if Docker Desktop is installed later):**
   ```powershell
   cd "C:\Users\ASUS\OneDrive\Desktop\regular track"
   copy .env.example .env
   docker compose up --build
   ```
   This starts `mysql`, `backend`, and `frontend` (Nginx on port `80`).
3. **AWS S3 Archival:**
   - By default `aws.s3.enabled=false`, so PDFs save safely to `backend/reports/`.
   - To enable real S3 uploads, set `AWS_S3_ENABLED=true`, `AWS_S3_BUCKET`, `AWS_S3_REGION`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY`.

---

## Troubleshooting

- **`mvnw.cmd` fails with `MavenWrapperMain` / `WebClient` download error:** Use system Maven (`mvn spring-boot:run`) instead of `.\mvnw.cmd spring-boot:run`.
- **Port `8080` or `5173` already in use:** Stop the old terminal process (`Ctrl + C`), or check what is listening with `netstat -ano | findstr :8080`.
- **Data resets after backend restart:** This is expected in default H2 in-memory mode (`jdbc:h2:mem:regulatrack_db`)—which is ideal for interviews because `DataSeeder` restores a clean, predictable state every restart.
- **Login returns network error:** Make sure the backend terminal finished printing `Started RegulaTrackApplication` before signing in on `http://localhost:5173`.
