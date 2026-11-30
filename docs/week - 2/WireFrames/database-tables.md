# EduTrack — Database Table List

> **Project:** EduTrack  
> **Database:** PostgreSQL  
> **Module:** Database Planning  
> **Project Phase:** Week 2 — Database & System Design

---

## 1. Database Overview

EduTrack will use a relational database to store and manage student information, teacher profiles, courses, enrollments, assignments, submissions, attendance and academic marks.

The database will maintain relationships between different entities through primary keys and foreign keys to ensure structured and consistent data management.

### Planned Database Tables

| No. | Table Name | Purpose |
|---|---|---|
| 1 | Users | Stores common user information and login credentials |
| 2 | Students | Stores student academic profiles |
| 3 | Teachers | Stores teacher profiles |
| 4 | Courses | Stores course information |
| 5 | Enrollments | Connects students with courses |
| 6 | Assignments | Stores course assignments |
| 7 | Submissions | Stores student assignment submissions |
| 8 | Attendance | Stores student attendance records |
| 9 | Marks | Stores academic marks and assessment records |

---

## 2. Database Schema

### Table 1 — Users

**Purpose:** Stores common information for all system users, including Admin, Teacher and Student accounts.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| user_id | SERIAL | PK | Unique user identifier |
| name | VARCHAR(100) | — | Full name of the user |
| email | VARCHAR(150) | UNIQUE | User email address |
| password | VARCHAR(255) | — | Hashed password |
| role | VARCHAR(20) | — | User role (Admin, Teacher, Student) |

**Relationships:**
- One user can be linked to one Student profile.
- One user can be linked to one Teacher profile.
- User accounts are used for authentication and role identification.

---

### Table 2 — Students

**Purpose:** Stores student-specific academic information connected to the Users table.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| student_id | SERIAL | PK | Unique student identifier |
| user_id | INTEGER | FK | References Users table |
| branch | VARCHAR(50) | — | Academic branch |
| semester | INTEGER | — | Current semester |

**Foreign Key:**

`user_id → Users(user_id)`

**Relationships:**
- Each student profile belongs to a user account.
- Students can enroll in multiple courses.
- Students can have multiple attendance records.
- Students can submit multiple assignments.
- Students can receive multiple marks records.

---

### Table 3 — Teachers

**Purpose:** Stores teacher-specific information connected to the Users table.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| teacher_id | SERIAL | PK | Unique teacher identifier |
| user_id | INTEGER | FK | References Users table |
| branch | VARCHAR(50) | — | Academic branch |
| semester | INTEGER | — | Assigned academic semester, if applicable |

**Foreign Key:**

`user_id → Users(user_id)`

**Relationships:**
- Each teacher profile belongs to a user account.
- Teachers can be assigned to courses.
- Teachers can manage assignments, attendance and marks for their assigned courses.

---

### Table 4 — Courses

**Purpose:** Stores course details and information about academic subjects.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| course_id | SERIAL | PK | Unique course identifier |
| course_name | VARCHAR(100) | — | Name of the course |
| course_code | VARCHAR(30) | UNIQUE | Unique course code |
| description | TEXT | — | Course description |

**Relationships:**
- Courses can have multiple student enrollments.
- Courses can contain multiple assignments.
- Courses can be assigned to teachers.

---

### Table 5 — Enrollments

**Purpose:** Connects students with courses and maintains enrollment status.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| enrollment_id | SERIAL | PK | Unique enrollment identifier |
| student_id | INTEGER | FK | References Students table |
| course_id | INTEGER | FK | References Courses table |
| status | VARCHAR(20) | — | Enrollment status |

**Foreign Keys:**

- `student_id → Students(student_id)`
- `course_id → Courses(course_id)`

**Relationships:**
- A student can have multiple enrollment records.
- A course can have multiple enrolled students.
- This table resolves the many-to-many relationship between Students and Courses.

---

### Table 6 — Assignments

**Purpose:** Stores assignment details created for different courses.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| assignment_id | SERIAL | PK | Unique assignment identifier |
| course_id | INTEGER | FK | References Courses table |
| title | VARCHAR(150) | — | Assignment title |
| due_date | TIMESTAMP | — | Assignment deadline |
| description | TEXT | — | Assignment instructions |

**Foreign Key:**

`course_id → Courses(course_id)`

**Relationships:**
- Each assignment belongs to a course.
- A course can have multiple assignments.
- Assignments can have multiple student submissions.
- Assignment marks can be recorded for students.

---

### Table 7 — Submissions

**Purpose:** Stores student submissions for course assignments.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| submission_id | SERIAL | PK | Unique submission identifier |
| assignment_id | INTEGER | FK | References Assignments table |
| student_id | INTEGER | FK | References Students table |
| submission_date | TIMESTAMP | — | Submission date and time |
| file_url | TEXT | — | Location of submitted file |

**Foreign Keys:**

- `assignment_id → Assignments(assignment_id)`
- `student_id → Students(student_id)`

**Relationships:**
- Each submission belongs to an assignment.
- Each submission belongs to a student.
- An assignment can receive multiple submissions.
- A student can submit multiple assignments.

---

### Table 8 — Attendance

**Purpose:** Stores attendance records for students in different courses and class sessions.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| attendance_id | SERIAL | PK | Unique attendance identifier |
| student_id | INTEGER | FK | References Students table |
| course_id | INTEGER | FK | References Courses table |
| attendance_date | DATE | — | Date of the class |
| status | VARCHAR(20) | — | Present or Absent |

**Foreign Keys:**

- `student_id → Students(student_id)`
- `course_id → Courses(course_id)`

**Relationships:**
- Each attendance record belongs to a student.
- Each attendance record belongs to a course.
- Students can have multiple attendance records.
- Attendance can be maintained for individual class sessions.

---

### Table 9 — Marks

**Purpose:** Stores student assessment marks and academic performance records.

| Column Name | Data Type | Key | Description |
|---|---|---|---|
| marks_id | SERIAL | PK | Unique marks identifier |
| student_id | INTEGER | FK | References Students table |
| assignment_id | INTEGER | FK | References Assignments table |
| marks_obtained | DECIMAL(5,2) | — | Marks received by student |
| max_marks | DECIMAL(5,2) | — | Maximum marks for assessment |
| remarks | TEXT | — | Teacher's feedback |

**Foreign Keys:**

- `student_id → Students(student_id)`
- `assignment_id → Assignments(assignment_id)`

**Relationships:**
- Each marks record belongs to a student.
- Each marks record is linked to an assessment.
- Students can have multiple marks records.
- Teachers can record and update assessment marks.

---

## 3. Primary Key & Foreign Key Summary

| Table | Primary Key | Foreign Keys |
|---|---|---|
| Users | user_id | — |
| Students | student_id | user_id |
| Teachers | teacher_id | user_id |
| Courses | course_id | — |
| Enrollments | enrollment_id | student_id, course_id |
| Assignments | assignment_id | course_id |
| Submissions | submission_id | assignment_id, student_id |
| Attendance | attendance_id | student_id, course_id |
| Marks | marks_id | student_id, assignment_id |

---

## 4. Database Relationships

| Relationship | Type | Description |
|---|---|---|
| Users → Students | 1:1 | One user account is linked to one student profile |
| Users → Teachers | 1:1 | One user account is linked to one teacher profile |
| Students → Enrollments | 1:M | One student can have multiple enrollment records |
| Courses → Enrollments | 1:M | One course can have multiple enrollment records |
| Students ↔ Courses | M:N | Students can enroll in multiple courses and courses can have multiple students |
| Courses → Assignments | 1:M | One course can contain multiple assignments |
| Assignments → Submissions | 1:M | One assignment can receive multiple submissions |
| Students → Submissions | 1:M | One student can submit multiple assignments |
| Students → Attendance | 1:M | One student can have multiple attendance records |
| Courses → Attendance | 1:M | One course can have multiple attendance records |
| Students → Marks | 1:M | One student can have multiple marks records |
| Assignments → Marks | 1:M | One assignment can have marks records for multiple students |

---

## 5. Database Constraints

The following constraints are planned to maintain database consistency.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each record |
| FOREIGN KEY | Maintains relationships between tables |
| UNIQUE | Prevents duplicate email addresses and course codes |
| NOT NULL | Ensures required information is provided |
| CHECK | Validates values such as marks and status |
| ON DELETE | Defines how related records are handled when records are removed |

### Planned Validation Rules

- User emails must be unique.
- Course codes must be unique.
- Enrollment records should not be duplicated for the same active course and student.
- Marks obtained must not exceed maximum marks.
- Attendance status must contain a valid value.
- Required fields must not contain empty values.
- Foreign keys must reference existing records.

---

## 6. Database Relationship Flow

```mermaid
flowchart TD
    U[Users] --> S[Students]
    U --> T[Teachers]

    S --> E[Enrollments]
    C[Courses] --> E

    C --> A[Assignments]
    A --> SUB[Submissions]
    S --> SUB

    S --> AT[Attendance]
    C --> AT

    S --> M[Marks]
    A --> M

    T --> C
```

---

## 7. Database Design Considerations

- The Users table will manage authentication and common user details.
- Students and Teachers will store role-specific academic information.
- Enrollments will connect Students and Courses.
- Assignments will be associated with Courses.
- Submissions will store student assignment submission records.
- Attendance will be recorded according to student, course and class date.
- Marks will be linked to the relevant student and assessment.
- Foreign keys will maintain relational consistency.
- Database tables will be designed to reduce duplicate information.

---
