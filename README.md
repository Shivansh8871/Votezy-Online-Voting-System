# Votezy – Online Voting System

Spring Boot 3 (Java 21) + MySQL + JWT backend and a React (Vite) frontend.
One voter = one vote per election, enforced by a row lock **and** a database unique constraint.

```
Votezy-Online-Voting-System/
├── backend/      Spring Boot project (open THIS folder in IntelliJ)
├── frontend/     React + Vite project
├── database/     SQL scripts (create database, reference schema, useful queries)
├── postman/      Postman collection
└── docs/         API.md and ARCHITECTURE.md (ER + architecture diagrams)
```

## 0. Install once (Windows)
| Tool | Version | Check in Command Prompt |
|---|---|---|
| JDK | 21 (Temurin/Oracle) | `java -version` |
| MySQL Server + Workbench | 8.x | open Workbench, connect |
| Node.js | 20 or 22 LTS | `node -v` and `npm -v` |
| IntelliJ IDEA | Community or Ultimate | |
| Maven | **not needed** – IntelliJ bundles it | |

## 1. Extract the ZIP
Right-click `Votezy-Online-Voting-System.zip` → **Extract All…** → choose a short path such as `C:\Projects\`.
You get `C:\Projects\Votezy-Online-Voting-System\`.

## 2. Create the database
1. Open **MySQL Workbench**, connect to your local server.
2. File → Open SQL Script → `database\01_create_database.sql` → run (⚡).
   (The tables are created automatically by the app on first start; `02_schema.sql` is for reference.)

## 3. Create secrets (never commit these)
Generate a JWT secret in **PowerShell**:
```powershell
$b = New-Object byte[] 48; [System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```
Copy the printed text – this is your `JWT_SECRET`.

## 4. Run the backend in IntelliJ IDEA
1. **File → Open** → select `Votezy-Online-Voting-System\backend` (the folder containing `pom.xml`) → *Trust Project*.
2. Wait for Maven to download dependencies (bottom-right progress bar). **File → Project Structure → Project SDK = 21** (download JDK 21 from the dropdown if missing).
3. Open `src/main/java/com/votezy/VotezyApplication.java`, click the green ▶ next to `main` once (it will fail – that is fine, it creates the run configuration).
4. **Run → Edit Configurations → VotezyApplication → Environment variables** → click the icon at the right and add:

| Name | Value |
|---|---|
| `DB_USERNAME` | your MySQL user (e.g. `root`) |
| `DB_PASSWORD` | your MySQL password |
| `JWT_SECRET` | the Base64 text from step 3 |
| `ADMIN_EMAIL` | e.g. `admin@votezy.local` (first admin account) |
| `ADMIN_PASSWORD` | a password of your choice, 8+ characters |

5. Click ▶ Run. Success looks like `Started VotezyApplication` and `Admin account created for ...`.
6. Open **http://localhost:8080/swagger-ui.html** to try the API.

*Different MySQL host/port?* also set `DB_URL`, e.g. `jdbc:mysql://localhost:3307/votezy?serverTimezone=UTC`.

## 5. Run the frontend
In IntelliJ's **Terminal** tab (or Command Prompt):
```bat
cd ..\frontend
npm install
npm run dev
```
Open **http://localhost:5173**.

## 6. Try the full flow
1. Register a **Candidate** and a **Voter** (Register page), then log in as the admin (`ADMIN_EMAIL`).
2. Admin dashboard → create an election whose start is in the past and end in the future (so it is ACTIVE).
3. Log in as the candidate → *Submit nomination* for that election.
4. Admin → *Candidates* → **Approve**.
5. Log in as the voter → Vote → watch **Results** update (auto-refresh every 5 s).
6. Try voting again: the API answers `409 Already voted`.

## 7. Run the tests
In IntelliJ: right-click `src/test/java` → *Run 'All Tests'*, or in a terminal inside `backend`: `mvnw` is not included, so use IntelliJ's Maven tool window → *Lifecycle → test*.
Tests use an in-memory H2 database (no MySQL needed) and cover: registration, login, logout, admin permissions, successful vote, duplicate vote, inactive election, unapproved candidate, result calculation and **8 simultaneous duplicate votes**.

## 8. Postman
Import `postman\Votezy.postman_collection.json`. Set collection variables `adminEmail` / `adminPassword`, then run the folders top-to-bottom; login requests store the tokens automatically.

## Troubleshooting
| Symptom | Fix |
|---|---|
| `Could not resolve placeholder 'DB_USERNAME'` | environment variables not set in the Run Configuration (step 4.4) |
| `Access denied for user` | wrong `DB_USERNAME`/`DB_PASSWORD` |
| `Illegal base64` / `key length` error | `JWT_SECRET` must be the Base64 text from step 3 (≥ 32 bytes) |
| `release version 21 not supported` | set Project SDK **and** Maven's JDK (Settings → Build Tools → Maven → Runner) to 21 |
| Frontend shows network error | backend not running, or backend not on `localhost:8080` → copy `frontend\.env.example` to `.env` and edit |
| Port 8080 in use | add `SERVER_PORT=8081` to the environment variables and set `VITE_API_URL` accordingly |

## Security notes
No secrets are stored in the repository: database login, JWT key and admin credentials come from environment variables. Passwords are BCrypt-hashed. Public registration cannot create admins. See `docs/ARCHITECTURE.md` for design trade-offs.
