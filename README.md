# Task Manager

A full-stack task management app where users sign up, log in and manage their own tasks with status, priority and due dates.

## Features

- Register and log in with **JWT authentication**; passwords are hashed with **bcrypt**
- Create, view, update and delete tasks (full CRUD)
- Each task has a **status** (`todo`, `in-progress`, `completed`), a **priority** (`low`, `medium`, `high`), a due date and a description
- Task routes are protected, so users only work with their own tasks
- Separate React pages for login, registration and the dashboard

## Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React, React Router, Axios |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth | JWT, bcryptjs |

## API

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in and receive a JWT |
| GET | `/api/tasks` | List your tasks |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## Project Structure

```text
task-manager/
├── backend/
│   ├── middleware/auth.js   # JWT check
│   ├── models/              # User, Task
│   ├── routes/              # auth, tasks
│   └── server.js
└── frontend/
    └── src/pages/           # Login, Register, Dashboard
```

## Run Locally

```bash
# backend
cd backend
cp .env.example .env      # fill in MONGO_URI and JWT_SECRET
npm install
node server.js

# frontend (new terminal)
cd frontend
npm install
npm start
```
