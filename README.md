# BugTracker: Jira-like Issue Tracking System

A full-stack issue tracker where teams manage projects and members, create and assign issues, move them across a Kanban board, and discuss them through comments. Built with **Spring Boot** (Java) and **React**, secured with **JWT** and **role-based access control**.

> **Live demo:** _add link after deployment_
> **Demo video:** _add link_
> **API docs (Swagger):** `http://localhost:8080/swagger-ui/index.html` (when running locally)

## Screenshots

_Add screenshots here: login page, projects list, Kanban board, issue details with comments._

---

## Features

- **Authentication:** register and login with JWT, stateless sessions, BCrypt password hashing
- **Roles:** `ADMIN`, `MANAGER`, `DEVELOPER`, with role- and ownership-based permissions
- **Projects:** create projects (with a unique key like `BUG`), add and remove team members
- **Issues:** create, edit, delete and assign issues with type (Bug / Task / Story), priority and status
- **Kanban board:** drag and drop issues between To Do, In Progress and Done, with optimistic updates and rollback on failure
- **Comments:** add, edit and delete comments on issues (author-only editing)
- **Filters and search:** filter by status, priority, type and assignee; text search; pagination and sorting
- **API documentation:** interactive Swagger UI (OpenAPI)
- **Clean error handling:** consistent JSON error responses (400, 401, 403, 404, 409)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Security, JWT (jjwt), Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| API docs | springdoc-openapi (Swagger UI) |
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios |
| Drag and drop | dnd-kit |
| Build tools | Maven, npm |

## Project Structure

```
bug-tracker/
├── bug-tracker-backend/      # Spring Boot REST API
│   └── src/main/java/com/example/demo/
│       ├── config/           # Security, CORS, OpenAPI config
│       ├── controller/       # REST controllers
│       ├── dto/              # Request / response objects
│       ├── entity/           # JPA entities and enums
│       ├── exception/        # Custom exceptions + global handler
│       ├── repository/       # Spring Data repositories
│       ├── security/         # JWT service and filter
│       ├── service/          # Business logic and permission checks
│       └── specification/    # Dynamic issue filters
└── bug-tracker-frontend/     # React app
    └── src/
        ├── api/              # Axios instance + API modules
        ├── components/       # Reusable UI (board, cards, modals)
        ├── context/          # Auth context
        ├── hooks/
        └── pages/
```

## Getting Started

### Prerequisites

- Java 21
- Node.js 18+ and npm
- PostgreSQL

### 1. Database

Create a database and a user:

```sql
CREATE DATABASE bugtrackerdata;
CREATE USER bugtracker WITH PASSWORD 'choose-a-password';
GRANT ALL PRIVILEGES ON DATABASE bugtrackerdata TO bugtracker;
```

On PostgreSQL 15+, also run (connected to `bugtrackerdata`):

```sql
GRANT ALL ON SCHEMA public TO bugtracker;
```

Tables are created automatically on first run (`spring.jpa.hibernate.ddl-auto=update`).

### 2. Backend

Secrets are read from environment variables, so nothing sensitive is stored in the repo.

| Variable | Required | Default | Description |
|---|---|---|---|
| `DB_PASSWORD` | yes | none | Database password |
| `JWT_SECRET` | yes | none | Long random string (40+ characters) |
| `DB_URL` | no | `jdbc:postgresql://localhost:5432/bugtrackerdata` | JDBC URL |
| `DB_USERNAME` | no | `bugtracker` | Database user |
| `CORS_ORIGINS` | no | `http://localhost:5173` | Allowed frontend origin |

Run it:

```bash
cd bug-tracker-backend

# macOS / Linux
export DB_PASSWORD=your-password
export JWT_SECRET=your-long-random-secret
./mvnw spring-boot:run

# Windows (PowerShell)
$env:DB_PASSWORD="your-password"
$env:JWT_SECRET="your-long-random-secret"
.\mvnw.cmd spring-boot:run
```

The API runs at `http://localhost:8080`. Swagger UI: `http://localhost:8080/swagger-ui/index.html`.

### 3. Frontend

```bash
cd bug-tracker-frontend
cp .env.example .env      # set VITE_API_URL if your backend is not on localhost:8080
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

### 4. Creating the first Admin

Registration only allows the `DEVELOPER` and `MANAGER` roles. To create your first admin, register a user normally, then run:

```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'you@example.com';
```

Admins can then change other users' roles through `PATCH /api/users/{id}/role`.

## Roles and Permissions

| Action | Admin | Manager | Developer |
|---|---|---|---|
| Register | no (set in DB) | yes | yes |
| Create a project | yes | yes | no |
| View projects | all | own and member projects | member projects |
| Edit / delete a project | any | own projects | no |
| Add / remove members | any project | own projects | no |
| Create issues, comment | project members | project members | project members |
| Change issue status | project members | project members | project members |
| Edit an issue | yes | yes | reporter or assignee |
| Delete an issue | yes | yes | reporter only |
| Edit a comment | author only | author only | author only |
| Delete a comment | yes | author or project owner | author only |
| List users / change roles | yes | no | no |
| Search users (to add members) | yes | yes | no |

Permissions are enforced on the backend (`@PreAuthorize` for roles, service-layer checks for ownership and membership). The UI hides actions a user can't perform, but the backend is the real protection.

## API Overview

All endpoints except `/api/auth/**` require the header `Authorization: Bearer <token>`.

**Auth**
- `POST /api/auth/register`
- `POST /api/auth/login`

**Users**
- `GET /api/users/me`
- `GET /api/users/search?email=` (Admin, Manager)
- `GET /api/users` (Admin)
- `PATCH /api/users/{id}/role` (Admin)

**Projects**
- `POST /api/projects` (Admin, Manager)
- `GET /api/projects/my`
- `GET /api/projects/{id}`
- `PUT /api/projects/{id}`
- `DELETE /api/projects/{id}`
- `POST /api/projects/{id}/members`
- `DELETE /api/projects/{id}/members/{userId}`

**Issues**
- `POST /api/projects/{projectId}/issues`
- `GET /api/projects/{projectId}/issues` (filters: `status`, `priority`, `type`, `assigneeId`, `assignedToMe`, `search`, `page`, `size`, `sort`)
- `GET /api/projects/{projectId}/board`
- `GET /api/issues/{id}`
- `PUT /api/issues/{id}`
- `PATCH /api/issues/{id}/assign`
- `PATCH /api/issues/{id}/status`
- `DELETE /api/issues/{id}`

**Comments**
- `POST /api/issues/{issueId}/comments`
- `GET /api/issues/{issueId}/comments`
- `PUT /api/comments/{id}`
- `DELETE /api/comments/{id}`

The full, interactive reference is in Swagger UI.

## Design Decisions

- **DTOs everywhere.** Entities are never returned directly, which avoids infinite JSON recursion and accidental data exposure.
- **Stateless JWT.** A custom filter validates the token on every request; the server keeps no sessions.
- **Permissions in the service layer.** Role checks live on controllers, while ownership and membership rules live in services, so rules apply no matter how an operation is reached.
- **Optimistic UI on the Kanban board.** Cards move instantly and roll back with an error message if the server rejects the change.
- **Self-service roles.** Users can register as Developer or Manager so the permission model is easy to demo; Admin can only be granted by an existing admin or directly in the database. In a production system, elevated roles would be assigned by an admin.

## Roadmap

- Screenshot / attachment upload for issues
- Real-time board updates with WebSocket
- Admin UI for user and role management
- Automated tests (service and controller layers)

## Author

**Khushi Jain**
GitHub: [@jkhush04](https://github.com/jkhush04)