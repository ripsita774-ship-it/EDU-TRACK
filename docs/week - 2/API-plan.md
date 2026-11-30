# EduTrack — API Planning & Architecture

> **Project:** EduTrack  
> **Module:** API Planning  
> **Project Phase:** Week 2 — UI/UX & System Planning  
> **API Type:** REST API  
> **Data Format:** JSON

---

## 1. Introduction

The EduTrack API will act as a communication layer between the frontend interface and the backend database. It will allow Admins, Teachers and Students to perform their respective operations through a structured system.

The API will manage authentication, user profiles, courses, enrollments, assignments, submissions, attendance and marks. It will ensure that each user receives access to the features and information permitted according to their role.

### Objectives

- Establish communication between the frontend and backend.
- Manage user authentication and role-based access.
- Provide structured access to academic records.
- Handle course, assignment and attendance operations.
- Connect dashboard data with the database.
- Maintain secure and validated data exchange.

---

## 2. Proposed API Architecture

EduTrack will follow a REST-based architecture in which the frontend sends HTTP requests to backend endpoints. The backend will process the requests, interact with the database and return structured JSON responses.

### Architecture Components

| Component | Responsibility |
|---|---|
| Frontend | Displays dashboards, forms, tables and user interfaces |
| API Layer | Handles HTTP requests and routes them to the appropriate module |
| Authentication | Verifies user identity and access permissions |
| Controllers | Process requests and manage application logic |
| Database | Stores users, courses, academic records and related information |
| Response Layer | Returns success messages, data or error responses |

### Proposed Technology Structure

| Layer | Planned Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | PostgreSQL |
| API Communication | REST API |
| Data Format | JSON |
| Authentication | Token-based authentication |

---

## 3. API Configuration

### Base URL

```text
http://localhost:5000/api
```

### API Conventions

| Property | Description |
|---|---|
| Protocol | HTTP during local development |
| API Prefix | `/api` |
| Request Format | JSON |
| Response Format | JSON |
| Authentication | Token-based |
| Naming Convention | Lowercase, plural resource names |
| HTTP Methods | GET, POST, PUT, DELETE |

### Request Headers

```http
Content-Type: application/json
Authorization: Bearer <auth_token>
```

The Authorization header will be required for protected API endpoints.

---

## 4. User Roles & Permissions

EduTrack will use Role-Based Access Control (RBAC) to determine which APIs and operations are available to each user.

| Role | Responsibilities |
|---|---|
| Admin | Manage users, courses, enrollments and oversee academic records |
| Teacher | Manage assigned courses, assignments, attendance and marks |
| Student | Access enrolled courses, assignments, attendance and marks |

### Permission Structure

- Admin will have access to administrative management APIs.
- Teachers will only manage courses assigned to them.
- Students will only access their own academic records and enrolled courses.
- Public access will be limited to permitted authentication endpoints.
- Unauthorized requests will be rejected by the backend.

---

## 5. Authentication & Authorization APIs

This module will manage login, logout, authentication verification and user session access.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/auth/login` | Authenticate user | Public |
| POST | `/auth/logout` | End current session | Authenticated |
| GET | `/auth/me` | Retrieve logged-in user details | Authenticated |

### Login Request

```json
{
  "email": "user@example.com",
  "password": "user_password"
}
```

### Login Response

```json
{
  "success": true,
  "message": "Login successful",
  "token": "<auth_token>",
  "user": {
    "user_id": 1,
    "name": "Example User",
    "role": "teacher"
  }
}
```

### Authentication Workflow

1. User enters email and password.
2. Frontend sends credentials to the login API.
3. Backend validates the credentials.
4. Backend generates an authentication token.
5. User details and token are returned.
6. Frontend redirects the user to the appropriate dashboard.

---

## 6. User Management APIs

This module will allow the Admin to manage user accounts and their basic information.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/users` | Retrieve all users | Admin |
| GET | `/users/:id` | Retrieve specific user | Admin / Authorized User |
| POST | `/users` | Create new user | Admin |
| PUT | `/users/:id` | Update user details | Admin / Authorized User |
| DELETE | `/users/:id` | Deactivate user | Admin |

### User Data

- User ID
- Name
- Email
- Password
- Role

### Create User Request

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "password": "user_password",
  "role": "student"
}
```

### Functional Requirements

- Admin can create student and teacher accounts.
- Admin can view registered users.
- Admin can update user information.
- Admin can deactivate accounts.
- Duplicate email addresses will not be permitted.

---

## 7. Student Management APIs

This module will manage student profiles and academic information.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/students` | Retrieve student list | Admin / Authorized Teacher |
| GET | `/students/:id` | Retrieve student profile | Admin / Authorized Teacher / Student (own profile) |
| POST | `/students` | Create student profile | Admin |
| PUT | `/students/:id` | Update student profile | Admin |
| DELETE | `/students/:id` | Deactivate student profile | Admin |

### Student Data

- Student ID
- User ID
- Branch
- Semester

### Student List Filters

The student list API may support filters to improve data retrieval.

| Parameter | Purpose |
|---|---|
| `branch` | Filter students by branch |
| `semester` | Filter students by semester |
| `search` | Search students by name or ID |

### Example Request

```http
GET /api/students?branch=BCA&semester=3
```

### Functional Requirements

- Admin can add and manage student records.
- Teachers can view students relevant to their assigned courses.
- Students can access their own profile.
- Student lists can be filtered by academic details.

---

## 8. Teacher Management APIs

This module will manage teacher profiles and their course assignments.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/teachers` | Retrieve teacher list | Admin |
| GET | `/teachers/:id` | Retrieve teacher profile | Admin / Authorized Teacher |
| POST | `/teachers` | Create teacher profile | Admin |
| PUT | `/teachers/:id` | Update teacher profile | Admin |
| DELETE | `/teachers/:id` | Deactivate teacher profile | Admin |
| GET | `/teachers/:id/courses` | Retrieve assigned courses | Admin / Teacher (own courses) |

### Teacher Data

- Teacher ID
- User ID
- Branch
- Semester or academic assignment details, where applicable

### Functional Requirements

- Admin can create teacher profiles.
- Admin can update teacher details.
- Admin can view teacher records.
- Teachers can view their assigned courses.
- Teacher accounts can be deactivated when required.

---

## 9. Course Management APIs

This module will manage course information and course-related data.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/courses` | Retrieve all courses | Authenticated |
| GET | `/courses/:id` | Retrieve course details | Authorized User |
| POST | `/courses` | Create new course | Admin |
| PUT | `/courses/:id` | Update course details | Admin |
| DELETE | `/courses/:id` | Deactivate course | Admin |
| GET | `/teachers/:id/courses` | Retrieve teacher's courses | Admin / Teacher (own courses) |

### Course Data

- Course ID
- Course Name
- Course Code
- Description

### Course Request Example

```json
{
  "course_name": "Data Structures",
  "course_code": "BCA-DSA",
  "description": "Fundamentals of Data Structures"
}
```

### Functional Requirements

- Admin can create and update courses.
- Admin can deactivate courses.
- Teachers can view their assigned courses.
- Students can view courses in which they are enrolled.
- Course details will be displayed on relevant dashboards.

---

## 10. Enrollment Management APIs

This module will manage student enrollment in courses.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/enrollments` | Retrieve enrollment records | Admin |
| GET | `/students/:id/enrollments` | Retrieve student enrollments | Admin / Authorized Teacher / Student (own) |
| POST | `/enrollments` | Enroll student in course | Admin |
| PUT | `/enrollments/:id` | Update enrollment status | Admin |
| DELETE | `/enrollments/:id` | Remove enrollment | Admin |

### Enrollment Data

- Enrollment ID
- Student ID
- Course ID
- Status

### Enrollment Request

```json
{
  "student_id": 12,
  "course_id": 3,
  "status": "active"
}
```

### Functional Requirements

- Admin can enroll students in courses.
- Admin can view enrollment records.
- Enrollment status can be updated.
- Duplicate active enrollments in the same course will be prevented.
- Enrollment records will connect students with their courses.

---

## 11. Assignment Management APIs

This module will allow Teachers to create, update and manage course assignments.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/courses/:id/assignments` | Retrieve course assignments | Authorized Teacher / Enrolled Student |
| GET | `/assignments/:id` | Retrieve assignment details | Authorized Teacher / Enrolled Student |
| POST | `/courses/:id/assignments` | Create assignment | Assigned Teacher |
| PUT | `/assignments/:id` | Update assignment | Assigned Teacher |
| DELETE | `/assignments/:id` | Delete assignment | Assigned Teacher |

### Assignment Data

- Assignment ID
- Course ID
- Title
- Due Date
- Description

### Assignment Request

```json
{
  "title": "Web Technology Assignment",
  "due_date": "2026-12-10",
  "description": "Complete the assigned HTML and CSS tasks."
}
```

### Functional Requirements

- Teachers can create assignments for their courses.
- Teachers can update assignment details.
- Teachers can delete assignments.
- Students can view assignments for enrolled courses.
- Assignment deadlines will be displayed to students.

---

## 12. Assignment Submission APIs

This module will manage student assignment submissions and resubmissions.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/assignments/:id/submissions` | Retrieve assignment submissions | Assigned Teacher |
| GET | `/students/:id/submissions` | Retrieve student submissions | Admin / Authorized Teacher / Student (own) |
| GET | `/submissions/:id` | Retrieve submission details | Authorized Teacher / Submission Owner |
| POST | `/assignments/:id/submissions` | Submit assignment | Enrolled Student |
| PUT | `/submissions/:id` | Update or resubmit assignment | Submission Owner, if permitted |

### Submission Data

- Submission ID
- Assignment ID
- Student ID
- Submission Date
- File URL

### Submission Request

```json
{
  "file_url": "uploads/assignment.pdf",
  "submission_date": "2026-12-10"
}
```

### Functional Requirements

- Students can submit assignments.
- Students can resubmit when permitted.
- Teachers can view submissions for their assignments.
- Submission date will be recorded.
- Submission records will be linked with the assignment and student.

---

## 13. Attendance Management APIs

This module will allow Teachers to record attendance and allow authorized users to view attendance records.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/courses/:id/attendance` | Retrieve course attendance | Admin / Assigned Teacher |
| GET | `/students/:id/attendance` | Retrieve student attendance | Admin / Authorized Teacher / Student (own) |
| POST | `/courses/:id/attendance` | Record class attendance | Assigned Teacher |
| PUT | `/attendance/:id` | Update attendance record | Assigned Teacher / Admin |

### Attendance Data

- Attendance ID
- Student ID
- Course ID
- Date
- Status

### Attendance Request

```json
{
  "student_id": 12,
  "course_id": 3,
  "date": "2026-12-01",
  "status": "present"
}
```

### Attendance Status

| Status | Description |
|---|---|
| Present | Student attended the class |
| Absent | Student did not attend the class |

### Functional Requirements

- Teachers can record attendance for assigned courses.
- Teachers can update attendance records.
- Students can view their attendance history.
- Admin can monitor attendance records.
- Attendance will be stored according to student, course and date.

---

## 14. Marks Management APIs

This module will manage marks and academic performance records.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/courses/:id/marks` | Retrieve course marks | Admin / Assigned Teacher |
| GET | `/students/:id/marks` | Retrieve student marks | Admin / Authorized Teacher / Student (own) |
| POST | `/assignments/:id/marks` | Add marks for assignment | Assigned Teacher |
| PUT | `/marks/:id` | Update marks | Assigned Teacher / Admin |

### Marks Data

- Marks ID
- Student ID
- Assignment ID or Course ID
- Marks Obtained
- Maximum Marks
- Remarks

### Marks Request

```json
{
  "student_id": 12,
  "marks_obtained": 18,
  "max_marks": 20,
  "remarks": "Good work"
}
```

### Functional Requirements

- Teachers can add marks for students.
- Teachers can update marks.
- Students can view their marks.
- Admin can monitor academic records.
- Marks will be associated with the relevant assignment or course.

---

## 15. Dashboard APIs

Dashboard APIs will provide summarized data for each role. This will help the frontend display relevant information without manually combining multiple dashboard requests.

### Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/dashboard/admin` | Retrieve Admin dashboard data | Admin |
| GET | `/dashboard/teacher` | Retrieve Teacher dashboard data | Teacher |
| GET | `/dashboard/student` | Retrieve Student dashboard data | Student |

### Admin Dashboard Data

- Total students
- Total teachers
- Active classes
- Enrollment overview
- Academic management summary

### Teacher Dashboard Data

- Assigned courses
- Total students in assigned courses
- Upcoming assignments
- Attendance overview
- Recent submissions

### Student Dashboard Data

- Enrolled courses
- Pending assignments
- Attendance overview
- Marks summary
- Recent academic activities

### Example Dashboard Response

```json
{
  "success": true,
  "data": {
    "total_courses": 4,
    "pending_assignments": 2,
    "attendance_summary": "85%",
    "recent_activities": []
  }
}
```

---

## 16. API Request & Response Structure

EduTrack APIs will follow a consistent response structure to make frontend integration easier.

### Success Response

```json
{
  "success": true,
  "message": "Data retrieved successfully",
  "data": {}
}
```

### Creation Response

```json
{
  "success": true,
  "message": "Record created successfully",
  "data": {}
}
```

### Error Response

```json
{
  "success": false,
  "message": "Request failed",
  "error": "Validation failed"
}
```

### HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created successfully |
| 400 | Invalid request or validation error |
| 401 | Authentication required |
| 403 | Access denied |
| 404 | Resource not found |
| 409 | Duplicate or conflicting record |
| 500 | Internal server error |

---

## 17. API Validation & Security

Security and validation will be applied across all API modules.

### Security Measures

- Passwords will be stored using secure hashing methods.
- Protected endpoints will require authentication.
- Role-based authorization will control API access.
- Students will only access their own academic records.
- Teachers will only manage assigned courses.
- Admin-only operations will be restricted to Admin accounts.
- Sensitive information will not be exposed in API responses.

### Validation Rules

- Required fields will be checked before database operations.
- Email addresses must follow a valid format.
- Duplicate records will be prevented where applicable.
- Marks must not exceed the maximum marks.
- Attendance status must be valid.
- Assignment submission files must meet permitted file requirements.
- Invalid IDs and missing records will return appropriate errors.

---

## 18. API Workflow

### General Request Workflow

```mermaid
flowchart TD
    A[Frontend Interface] --> B[API Request]
    B --> C[Authentication Middleware]
    C --> D{Authenticated?}
    D -->|No| E[401 Unauthorized]
    D -->|Yes| F[Role Authorization]
    F --> G{Permission Granted?}
    G -->|No| H[403 Forbidden]
    G -->|Yes| I[Controller]
    I --> J[Database Operation]
    J --> K[JSON Response]
    K --> L[Frontend Update]
```

### Workflow Description

1. Frontend sends an API request.
2. Authentication middleware verifies the user's identity.
3. Authorization middleware checks the user's role and permissions.
4. Controller processes the request.
5. Database operation is performed.
6. Backend returns a structured JSON response.
7. Frontend updates the interface.

---

## 19. Frontend & API Integration Plan

The frontend dashboards will use API requests to retrieve and manage data.

| Frontend Page | API Integration |
|---|---|
| Login Page | `/auth/login` |
| Admin Dashboard | `/dashboard/admin` |
| Teacher Dashboard | `/dashboard/teacher` |
| Student Dashboard | `/dashboard/student` |
| Student List | `/students` |
| Student Profile | `/students/:id` |
| Course Details | `/courses/:id` |
| Assignment Management | `/courses/:id/assignments` |
| Assignment Submission | `/assignments/:id/submissions` |
| Attendance Entry | `/courses/:id/attendance` |
| Marks Entry | `/assignments/:id/marks` |

### Integration Process

- Frontend forms will send data to the relevant API endpoints.
- Dashboard components will retrieve data from dashboard APIs.
- Tables will display API-retrieved records.
- Form submissions will trigger POST or PUT requests.
- Successful responses will update the frontend interface.
- Errors will be displayed through appropriate messages.

---


## 20. Development Roadmap

| Phase | Development Task |
|---|---|
| Phase 1 | Backend setup and server configuration |
| Phase 2 | Database connection and configuration |
| Phase 3 | Authentication and authorization |
| Phase 4 | User, Student and Teacher APIs |
| Phase 5 | Course and Enrollment APIs |
| Phase 6 | Assignment and Submission APIs |
| Phase 7 | Attendance and Marks APIs |
| Phase 8 | Dashboard APIs |
| Phase 9 | Frontend and API integration |
| Phase 10 | API testing and validation |

---

## 21. Testing Plan

API testing will be performed during backend development to verify functionality, data handling and access permissions.

| Test Area | Testing Objective |
|---|---|
| Authentication | Verify login and authentication |
| Authorization | Verify role-based access |
| User Management | Test account creation and updates |
| Courses | Test course creation and retrieval |
| Enrollments | Test student-course enrollment |
| Assignments | Test assignment creation and management |
| Submissions | Test student submissions |
| Attendance | Test attendance recording and retrieval |
| Marks | Test marks entry and updates |
| Dashboard | Verify dashboard data |
| Validation | Test invalid and incomplete requests |

### Testing Tools (Planned)

- Postman — API request and response testing.
- Browser — Frontend integration testing.
- PostgreSQL — Database verification.

---

## 22. Database Alignment

The API structure is based on the entities planned in the EduTrack ER Diagram.

| Entity | API Module |
|---|---|
| Users | Authentication & User Management |
| Students | Student Management |
| Teachers | Teacher Management |
| Courses | Course Management |
| Enrollments | Enrollment Management |
| Assignments | Assignment Management |
| Submissions | Submission Management |
| Attendance | Attendance Management |
| Marks | Marks Management |

### Suggested Database Refinements

- Teachers should have a dedicated `teacher_id` primary key.
- Attendance records should include an attendance ID, student ID, course ID, date and status.
- Marks should be linked to the relevant student and assessment.
- Teacher-course assignments should be clearly represented.
- Submission records should be associated with students and assignments.
- Appropriate foreign keys should be used to maintain relationships between entities.

---
