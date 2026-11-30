# MediSynth

**MediSynth** is a hospital management system with **Synthetix**, a synthetic patient-data engine. Patients book appointments, doctors run consultations, lab technicians process tests, admins approve staff and manage datasets, and researchers get access to privacy-safe synthetic data instead of real patient records.

**Live demo:** https://medisynth-three.vercel.app/

| | |
|---|---|
| Course | UCS503 – Software Engineering, Thapar Institute of Engineering and Technology |
| Group | 3C55 |
| Instructor | Ms. Nisha Thakur |

**Team**

| Name | Roll No. |
|---|---|
| Aryan Sharma | 1024030787 |
| Brahmdeep Singh Khanuja | 1024030792 |
| Keerat Singh Brar | 1024030793 |

---

## Development Status

| Module | Status |
|---|---|
| Authentication (register, login, JWT, role-based access) | Implemented |
| Admin bootstrap and registration approvals | Implemented |
| Patient module (profile, dashboard, appointments) | Implemented |
| Doctor module (dashboard, consultations, medical records) | Implemented |
| Appointment booking (30-minute slots, double-booking prevention) | Implemented |
| Lab technician module (test queue, results) | Implemented |
| Researcher module (dataset catalogue, access requests) | Implemented |
| Synthetix engine (generation, evaluation, lifecycle, CSV download) | Implemented |
| Audit logging | Implemented |
| Prescriptions, pharmacy and billing screens | Implemented |
| Database migrations (Flyway V1–V3) | Implemented |
| Automated tests (unit and integration) | Implemented |
| Deployment (Vercel, Render, Neon) | Implemented |

---

## Features

- **Roles:** Patient, Doctor, Admin, Lab Technician, Researcher.
- **Secure registration:** patients are active immediately; doctors, lab technicians and researchers stay pending until an admin approves them. The role is never taken from the client.
- **Appointments:** 30-minute slots, states PENDING / CONFIRMED / CANCELLED / COMPLETED, double-booking blocked by database constraints, and a doctor can complete a consultation only after its start time.
- **Lab tests:** doctors order tests, technicians work the queue and submit results, patients and doctors see them.
- **Synthetix:** generates 500 to 50,000 synthetic patient records, scores them for fidelity, clinical relationships, validity and privacy (k-anonymity, k = 5), and regenerates failed datasets with a new seed.
- **Researcher access:** researchers request a dataset, an admin approves, and only then can they preview and download the CSV.
- **Audit log:** registrations, approvals, dataset actions and admin changes are recorded.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5, React Router 6, Lucide icons, plain CSS |
| Backend | Java 21, Spring Boot 4.1.1, Spring Security (stateless JWT), Spring Data JPA, Flyway |
| Database | PostgreSQL |
| Hosting | Vercel (frontend), Render (backend), Neon (database) |

---

## Architecture

```
Browser ──► React app (Vercel) ──REST/JSON + Bearer JWT──► Spring Boot API (Render) ──JDBC──► PostgreSQL (Neon)
```

The backend is layered: controller → service → repository → database. Synthetix is pure Java inside the backend and has no Spring dependency.

---

## Synthetix: how the data is generated

1. An admin requests a dataset size and a seed.
2. The generator reads only grouped counts from the hospital's data (ten-year age bands and gender shares). Groups with fewer than 5 patients are suppressed, and below 50 patients built-in priors are used. No real row, name or ID reaches the generator.
3. For each synthetic patient it samples age and gender, then BMI and smoking, then a diagnosis (10 ICD-10 codes), then vitals, labs, visits and admission. Ages of 90 and over are top-coded, and IDs are shuffled (`SYN-0000001`).
4. The evaluator computes an overall score: 0.35 marginal fidelity + 0.20 relationships + 0.15 validity + 0.30 privacy.
5. A dataset becomes READY only if the overall score is at least 0.90, validity is at least 0.999, at least 95% of records are in k ≥ 5 groups, at most 1% are unique, there are no duplicate rows, and at least 6 of 8 relationship checks pass. Otherwise it is marked NEEDS_REGENERATION.

The generator is rule-based, not a machine-learning model.

---

## Project Structure

```
medisynth/
├── backend/            Spring Boot API (src/main/java/com/personal/medisynth)
│   ├── controller/     REST controllers
│   ├── service/        business rules
│   ├── repo/           Spring Data repositories
│   ├── model/          JPA entities
│   ├── synthetix/      synthetic data engine and evaluator
│   ├── config/         security, JWT filter, rate limiting
│   └── resources/db/migration/   Flyway V1–V3
└── frontend/           React + Vite app
    └── src/            pages, components, services, context
```

---

## Run Locally

**Requirements:** JDK 21, PostgreSQL 14+, Node 18+.

### Backend

```bash
cd backend
createdb -U postgres medisynth
cp .env.example .env            # then fill in the values below
chmod +x mvnw
./mvnw spring-boot:run
curl http://localhost:8080/api/health
```

| Variable | Meaning |
|---|---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL connection |
| `JWT_SECRET` | Base64 of at least 32 random bytes (`openssl rand -base64 48`) |
| `JWT_EXPIRATION_MS` | Token lifetime, default 3600000 (1 hour) |
| `ADMIN_BOOTSTRAP_SECRET` | First-admin secret, 32+ characters. Empty disables the endpoint |
| `CORS_ALLOWED_ORIGINS` | Comma-separated exact origins (no wildcards) |

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev                     # http://localhost:5173
```

| Variable | Meaning |
|---|---|
| `VITE_API_BASE_URL` | Backend URL, e.g. `http://localhost:8080` |
| `VITE_USE_MOCKS` | `false` for the real backend, `true` for an offline demo |

Never put secrets in `VITE_*` variables. They are public in the built JavaScript.

### Tests

```bash
createdb -U postgres medisynth_test
export DB_PASSWORD='your-postgres-password'
./mvnw test
```

---

## Deployment

| Part | Platform | Notes |
|---|---|---|
| Frontend | **Vercel** | Live at https://medisynth-three.vercel.app/ |
| Backend | **Render** | Docker web service, health check path `/api/health` |
| Database | **Neon** | Managed PostgreSQL, schema created by Flyway on first start |

### 1. Database: Neon

1. Create a project and a database named `medisynth` at neon.tech.
2. Note the host, user and password. The JDBC URL is:
   `jdbc:postgresql://<neon-host>/medisynth?sslmode=require`

### 2. Backend: Render

1. Create a **Web Service** from the backend repository with runtime **Docker** (it uses the `Dockerfile`).
2. Set the environment variables:

   | Key | Value |
   |---|---|
   | `DB_URL` | the Neon JDBC URL above |
   | `DB_USERNAME`, `DB_PASSWORD` | from Neon |
   | `JWT_SECRET` | output of `openssl rand -base64 48` |
   | `ADMIN_BOOTSTRAP_SECRET` | output of `openssl rand -hex 24` |
   | `CORS_ALLOWED_ORIGINS` | `https://medisynth-three.vercel.app` |

3. Set the health check path to `/api/health` and deploy.

### 3. Frontend: Vercel

1. Import the frontend repository into Vercel (Vite is detected; `vercel.json` handles page refresh on deep links).
2. Set the environment variables:

   | Key | Value |
   |---|---|
   | `VITE_API_BASE_URL` | the Render backend URL (no `/api`, no trailing slash) |
   | `VITE_USE_MOCKS` | `false` |

3. Deploy.

### 4. First admin

1. Open https://medisynth-three.vercel.app/developer/admin-setup and create the admin using `ADMIN_BOOTSTRAP_SECRET`.
2. Remove `ADMIN_BOOTSTRAP_SECRET` from Render and redeploy. This disables the endpoint.

The Render free plan sleeps after about 15 minutes idle, so the first request after a pause can take around a minute.

---

## Security

- Passwords hashed with BCrypt (strength 12); password length 10 to 72 characters.
- Stateless JWT (HS256) with signature, expiry and issuer checks; tokens last 1 hour and are sent as `Authorization: Bearer`.
- Role and account status are re-read from the database on every request. A suspended account loses access immediately, and token role claims are ignored.
- Role-based URL rules plus ownership checks in the services.
- Exact-origin CORS; no wildcards.
- Rate limiting on login, registration, status check and admin bootstrap.
- One-time admin bootstrap protected by a server-side secret, row locking and an audit entry.
- Flyway owns the schema, and Hibernate only validates it.
- Secrets live only in server environment variables, never in frontend code.

---

## API Overview

56 endpoints in 11 controllers. Main groups:

| Group | Examples |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` |
| Admin | `/api/admin/registration-requests`, `/api/admin/datasets`, `/api/admin/audit-logs` |
| Patients and doctors | `/api/patients/me`, `/api/doctors`, `/api/doctors/me` |
| Appointments | `POST /api/appointments`, `GET /api/appointments/my`, `PATCH /api/appointments/{id}/status` |
| Lab | `POST /api/lab-tests`, `/api/lab/tests` |
| Research | `/api/research/requests`, dataset catalogue and CSV download |

Full details are in `backend/docs/API.md`.

---

## License

Academic project, built for coursework at Thapar Institute of Engineering and Technology.
