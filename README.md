# EduTrack

A web-based **Student Learning & Performance Management System** for Admins, Teachers and Students.

## Tech stack

| Layer    | Technology                                |
| -------- | ----------------------------------------- |
| Frontend | React (Vite), React Router, Recharts      |
| Backend  | Node.js, Express, JWT, bcrypt             |
| Database | PostgreSQL                                |

## What works today

- **Login** against the real database (bcrypt password check, JWT token).
- **Three role dashboards** (Admin, Teacher, Student) with a shared layout, role-specific sidebar and responsive design.
- **All sidebar pages** for every role: Admin (Users, Courses, Attendance & Marks, Reports, Settings), Teacher (Students, Courses, Attendance, Assignments, Marks, Reports, Settings) and Student (Courses, Attendance, Assignments, Performance, Reports, Settings).
- **Express API** with health checks and the login endpoint.
- **PostgreSQL schema** with the core tables.

> **Note:** apart from login, the pages currently show **sample data** that lives in the frontend code. Connecting them to the API is the next step.

## Folder structure

```
EduTrack/
├── frontend/              React app (Vite)
│   ├── .env.example
│   └── src/
│       ├── components/    Sidebar, Header, DashboardLayout, StatCard, PageContainer, ProtectedRoute
│       ├── pages/         Login, Admin/, Teacher/, Student/
│       ├── styles/        CSS files
│       ├── App.jsx        Routes
│       └── main.jsx
├── backend/               Express API
│   ├── db/
│   │   ├── schema.sql     Database tables
│   │   └── seed.js        Demo users
│   ├── src/
│   │   ├── config/        Database connection
│   │   ├── controllers/   health, auth
│   │   └── routes/        health, auth
│   ├── server.js
│   └── .env.example
├── docs/                  Week 1 and Week 2 documents
└── README.md
```

## Getting started

**Requirements:** Node.js 18+ and PostgreSQL.

### 1. Database

```bash
psql -U postgres -c "CREATE DATABASE edutrack;"
psql -U postgres -d edutrack -f backend/db/schema.sql
```

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env      # Windows: copy .env.example .env
```

Open `backend/.env` and fill in:

- `DB_PASSWORD` - your PostgreSQL password
- `JWT_SECRET` - a long random string. Generate one with:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

Create the demo users, then start the server:

```bash
npm run seed
npm run dev
```

The API runs at http://localhost:5000

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at http://localhost:5173

To point the frontend at a different backend, copy `frontend/.env.example` to `frontend/.env` and change `VITE_API_URL`.

## Demo logins

Created by `npm run seed`. Choose the matching role on the login screen.

| Role    | Email                  | Password       |
| ------- | ---------------------- | -------------- |
| Admin   | admin@edutrack.com     | Edutrack@123   |
| Teacher | teacher@edutrack.com   | Edutrack@123   |
| Student | student@edutrack.com   | Edutrack@123   |

These are demo accounts only. Change them before any real use.

## API

| Method | Endpoint           | Description                                         |
| ------ | ------------------ | --------------------------------------------------- |
| GET    | `/api/health`      | Checks that the API is running                      |
| GET    | `/api/health/db`   | Checks that the database is connected               |
| POST   | `/api/auth/login`  | Logs in with `email`, `password` and `role`; returns a JWT |

## Database tables

| Table        | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `users`      | Common info for every user (name, email, role)       |
| `students`   | Student details, linked to one user                  |
| `teachers`   | Teacher details, linked to one user                  |
| `courses`    | Courses, each taught by a teacher                    |
| `enrolments` | Connects students and courses (many-to-many)         |

## Status

- [x] React app with Login and all role dashboards and pages
- [x] Express server, health endpoints and login API
- [x] PostgreSQL connected, core tables and demo data
- [ ] Pages connected to the API (currently sample data)
- [ ] Role-based API protection (token check on the server)
- [ ] Deployment: _add URL here_

## Security

Secrets (database password, `JWT_SECRET`) live in `backend/.env`, which is **never** committed to GitHub. Use `.env.example` as the template.