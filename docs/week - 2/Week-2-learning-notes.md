# EduTrack — Week 2 Learning Notes

> **Project:** EduTrack  
> **Cohort:** AETHER Cohort 03  
> **Week:** 2  
> **Focus:** UI/UX Planning, System Design & Database Planning

---

## 1. Week 2 Overview

Week 2 of the EduTrack project focused on planning the system before beginning frontend development. The main objective was to understand the structure, functionality, navigation and data requirements of the application.

This phase involved designing wireframes, planning user workflows, understanding database relationships and outlining the API structure required for future development.

Instead of starting with coding, the focus was on building a clear foundation for the project.

---

## 2. Learning Objectives

During Week 2, the following objectives were focused on:

- Understanding the importance of UI/UX planning before development.
- Designing wireframes for different user roles.
- Planning dashboard navigation and functionality.
- Understanding Entity Relationship Diagrams (ERD).
- Identifying database entities, attributes and relationships.
- Understanding Primary Keys and Foreign Keys.
- Planning REST API endpoints.
- Understanding how frontend, backend and database communicate.

---

## 3. UI/UX Planning

The UI/UX planning phase involved designing the layout and structure of the EduTrack application before writing frontend code.

Wireframes were created to visualize the placement of elements, navigation, buttons, tables, forms and dashboard components.

### Wireframes Planned & Designed

| Screen | Purpose |
|---|---|
| Login Page | Provides authentication for system users |
| Admin Dashboard | Allows administrative management |
| Teacher Dashboard | Provides teaching and academic management tools |
| Student Dashboard | Displays student academic information |
| Student List | Displays student records |
| Course Details | Displays course information |
| Attendance Entry | Allows attendance recording |
| Assignment Management | Allows assignment creation and management |
| Marks Entry | Allows teachers to record academic marks |

### Design Considerations

- Clear navigation between different pages.
- Separate dashboards for each user role.
- Organized data presentation.
- Accessible actions and buttons.
- Consistent layout and interface structure.
- Simple and user-friendly navigation.

---

## 4. User Workflow Planning

The system workflow was planned according to the responsibilities and permissions of Admin, Teacher and Student.

### Admin Workflow

- Login to the system.
- Access the Admin Dashboard.
- Manage students and teachers.
- Manage courses and enrollments.
- Monitor academic information.
- Navigate to relevant management pages.

### Teacher Workflow

- Login to the system.
- Access the Teacher Dashboard.
- View assigned courses and students.
- Create and manage assignments.
- Record attendance.
- Enter and update marks.

### Student Workflow

- Login to the system.
- Access the Student Dashboard.
- View enrolled courses.
- Check assignments and deadlines.
- Submit assignments.
- View attendance and marks.

---

## 5. ER Diagram Learning

An Entity Relationship Diagram (ERD) was planned and designed to visualize the database structure of EduTrack.

The diagram helped identify entities, attributes, primary keys, foreign keys and relationships between different components of the system.

### Identified Entities

| Entity | Purpose |
|---|---|
| Users | Stores common user information |
| Students | Stores student-specific details |
| Teachers | Stores teacher-specific details |
| Courses | Stores course information |
| Enrollments | Connects students with courses |
| Assignments | Stores course assignment details |
| Submissions | Stores student assignment submissions |
| Attendance | Stores attendance records |
| Marks | Stores academic marks |

### Concepts Learned

- **Entity:** Represents an object or data category within the system.
- **Attribute:** Represents a property of an entity.
- **Primary Key (PK):** Uniquely identifies a record within a table.
- **Foreign Key (FK):** Connects one table with another table.
- **One-to-One (1:1):** One record is associated with one related record.
- **One-to-Many (1:M):** One record can be associated with multiple records.
- **Many-to-Many (M:N):** Multiple records from two entities can be related to each other.

### Understanding Database Relationships

- Users are connected with Student and Teacher profiles.
- Students and Courses are connected through Enrollments.
- Courses can contain multiple Assignments.
- Assignments can have multiple Submissions.
- Students can have multiple Attendance records.
- Students can receive multiple Marks records.

---

## 6. Database Planning

The database structure was planned according to the entities and relationships identified in the ER Diagram.

The purpose of this phase was to identify the required tables, their columns, data types, primary keys and foreign keys before database implementation.

### Database Planning Activities

- Identifying database tables.
- Listing table attributes.
- Identifying Primary Keys and Foreign Keys.
- Understanding relationships between tables.
- Planning data validation and constraints.
- Identifying possible database refinements.

### Database Design Considerations

- User accounts will be separated from role-specific profiles.
- Student-course relationships will be managed through the Enrollments table.
- Attendance records will be maintained separately.
- Marks will be linked with students and assessments.
- Foreign Keys will maintain relationships between records.
- Constraints will help maintain data consistency.

---

## 7. API Planning

API planning focused on understanding how the frontend would communicate with the backend and database.

The proposed system will use REST APIs to handle user requests, retrieve information, create records and update academic data.

### Planned API Modules

| Module | Planned Functionality |
|---|---|
| Authentication | Login, logout and user authentication |
| Users | User account management |
| Students | Student profile management |
| Teachers | Teacher profile management |
| Courses | Course management |
| Enrollments | Student-course enrollment |
| Assignments | Assignment management |
| Submissions | Assignment submission management |
| Attendance | Attendance recording and retrieval |
| Marks | Academic marks management |
| Dashboards | Role-based dashboard information |

### API Concepts Learned

- REST API structure.
- HTTP methods such as GET, POST, PUT and DELETE.
- API endpoints and routes.
- JSON request and response formats.
- Authentication and authorization.
- Role-based access control.
- API validation and error handling.

### Example API Operations

| HTTP Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create new records |
| PUT | Update existing records |
| DELETE | Remove or deactivate records |

---

## 8. System Architecture Understanding

During this phase, the overall communication structure of the application was planned.

The frontend will display the interface and collect user input. The backend will process requests, validate information and communicate with the database. The database will store and retrieve the required records.

### Planned System Flow

```mermaid
flowchart TD
    A[User] --> B[Frontend Interface]
    B --> C[REST API]
    C --> D[Backend Logic]
    D --> E[PostgreSQL Database]
    E --> D
    D --> F[API Response]
    F --> B
```

### Components

| Component | Responsibility |
|---|---|
| Frontend | User interface and interaction |
| API | Communication between frontend and backend |
| Backend | Application logic and request processing |
| Database | Data storage and retrieval |

---

## 9. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Figma / Excalidraw | Wireframe and interface planning |
| GitHub | Project documentation and version control |
| PostgreSQL | Planned relational database |
| Node.js | Planned backend runtime |
| Express.js | Planned backend framework |
| REST API | Planned frontend-backend communication |
| Mermaid | Visualizing workflows and system diagrams |

---

## 10. Challenges & Understanding

During the planning phase, the project required understanding how different modules would connect with each other.

### Areas That Required Understanding

- Identifying the correct relationships between database entities.
- Understanding how students and courses are connected.
- Separating user information from student and teacher profiles.
- Planning separate dashboard functionalities.
- Understanding how API endpoints would connect with frontend pages.
- Identifying which operations should be available to each user role.

### Learning Approach

These concepts were approached through diagram planning, documentation, workflow visualization and reviewing the relationships between different modules.

---

## 11. Key Learnings

By the end of Week 2, the following concepts were better understood:

- System planning should be completed before development begins.
- Wireframes help visualize application structure and navigation.
- Different user roles require different interfaces and permissions.
- ER diagrams help visualize database relationships.
- Primary Keys and Foreign Keys maintain database structure.
- Relational databases organize data into connected tables.
- REST APIs provide communication between frontend and backend.
- Backend validation and role-based access are important.
- Database planning helps avoid structural problems during implementation.
- Documentation provides a clear reference during development.

---

## 12. Week 2 Deliverables

| Deliverable | Status |
|---|---|
| Login Page Wireframe | Completed |
| Admin Dashboard Wireframe | Completed |
| Teacher Dashboard Wireframe | Completed |
| Student Dashboard Wireframe | Completed |
| Student List Wireframe | Completed |
| Course Details Wireframe | Completed |
| Attendance Entry Wireframe | Completed |
| Assignment Management Wireframe | Completed |
| Marks Entry Wireframe | Completed |
| User Workflow Planning | Completed |
| ER Diagram | Completed |
| Database Table List | Completed |
| API Plan | Completed |
| Learning Notes | Completed |

---
