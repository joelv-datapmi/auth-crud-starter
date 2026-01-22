# auth-crud-starter
# React Frontend Assignment – RBAC Project Dashboard

## Overview

This assignment is to build a **React frontend** for an existing backend API that implements **CRUD operations with Role-Based Access Control (RBAC)**.

The application is a **Project Management Dashboard** where users can create, view, update, and (if permitted) delete projects.  
UI behavior must change based on the logged-in user’s role.

---

## Objectives

By completing this assignment, you should demonstrate:

- Ability to integrate a frontend with REST APIs
- Understanding of authentication and authorization
- Role-based UI rendering
- Clean React component architecture
- Basic TypeScript usage and best practices

---

## Tech Stack

You may use the following:

- React + TypeScript
- Vite or Create React App
- React Router
- fetch
- Tailwind CSS (preferred)

Optional but encouraged:
- React Query / TanStack Query
- Context API for auth state
- ShadCN UI + form controller
- React hook form
- zod for validation

---

## User Roles

| Role | Permissions |
|----|------------|
| admin | Full access (including delete) |
| manager | Can manage all projects, cannot delete |
| user | Can manage only own projects |

The frontend **must respect these rules**.

---

## Features to Implement

### 1. Authentication

**Page**
- `/login`

**Requirements**
- Login using backend JWT authentication
- Store access token securely (in memory or context)
- Redirect to dashboard on successful login
- Handle `401 Unauthorized` properly

---

### 2. Dashboard

**Route**
- `/dashboard`

**Requirements**
- Display logged-in user role
- List projects in a table
- Fetch projects from the backend

**Role-based behavior**
- `admin`, `manager`: see all projects
- `user`: see only own projects

---

### 3. Project List

**API**
```
GET /api/v1/projects
```

**UI**
- Table with:
  - Title
  - Status
  - Owner
  - Created At
  - Actions

**Actions**
- View project
- Edit project (if permitted)
- Delete project (admin only)

---

### 4. Create Project

**Route**
- `/projects/new`

**API**
```
POST /api/v1/projects
```

**Form Fields**
- Title (required)
- Description (optional)

**Rules**
- Owner is automatically set by backend
- Status defaults to `draft`

---

### 5. View Project

**Route**
- `/projects/:id`

**APIs**
```
GET /api/v1/projects/{id}
```

**Rules**
- Show backend error messages clearly

---

### 6. Delete Project (Admin Only)

**API**
```
DELETE /api/v1/projects/{id}
```

**Requirements**
- Delete button visible only to `admin`
- Confirmation dialog before delete
- Remove project from UI after success

---

## UI Authorization Rules

Do **not** rely only on backend errors.

The UI should:
- Hide buttons the user is not allowed to use
- Disable form fields when required
- Show helpful messages such as:
  - “You do not have permission to perform this action”


---

## Error Handling

Handle and display the following where applicable:

- 401 – Unauthorized
- 403 – Forbidden
- 404 – Not Found
- 422 – Validation errors
- 400 – Invalid state transitions


---

## Submission Guidelines

- Push code to a GitHub repository
- Include a clear commit history
- Add a short README section explaining:
  - How to run the project
  - Any assumptions made

---


