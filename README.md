# EduTrack

A web-based **Student Learning & Performance Management System** for Admins, Teachers and Students.

## Tech stack

| Layer    | Technology                          |
| -------- | ----------------------------------- |
| Frontend | React (Vite), React Router, Recharts |
| Backend  | Node.js, Express                    |
| Database | PostgreSQL                          |

## Folder structure

```
EduTrack/
├── frontend/          React app (Vite)
│   └── src/
│       ├── components/   Navbar, Sidebar, Header, DashboardLayout, StatCard, PageContainer
│       ├── pages/        Login, Admin/, Teacher/, Student/
│       ├── styles/       CSS files
│       ├── App.jsx
│       └── main.jsx
├── backend/           Express API
│   ├── db/schema.sql     Database tables
│   ├── src/
│   │   ├── config/       Database connection
│   │   ├── controllers/
│   │   └── routes/
│   ├── server.js
│   └── .env.example
└── README.md
```

## Getting started

**Requirements:** Node.js 18+ and PostgreSQL.

### 1. Database

Create a database and load the tables:

```bash
psql -U postgres -c "CREATE DATABASE edutrack;"
psql -U postgres -d edutrack -f backend/db/schema.sql
```

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env      # Windows: copy .env.example .env
# open .env and fill in your PostgreSQL password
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

## API

| Method | Endpoint         | Description                              |
| ------ | ---------------- | ---------------------------------------- |
| GET    | `/api/health`    | Checks that the API is running           |
| GET    | `/api/health/db` | Checks that the database is connected    |

## Database tables

| Table        | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `users`      | Common info for every user (name, email, role)       |
| `students`   | Student details, linked to one user                  |
| `teachers`   | Teacher details, linked to one user                  |
| `courses`    | Courses, each taught by a teacher                    |
| `enrolments` | Connects students and courses (many-to-many)         |

## Status (Week 3)

- [x] React app with Login and Admin, Teacher and Student dashboards (sample data)
- [x] Express server with health endpoint
- [x] PostgreSQL connected, core tables created
- [ ] Starter deployment: _add URL or blocker here_

Authentication and role permissions are planned for Week 4. The dashboards currently show sample data.

## Security

Database credentials live in `backend/.env`, which is **never** committed to GitHub.