# Lab 5 Notes

## Lab Focus
This lab focused on building a full-stack application with AI assistance.

## What I Did
I built a Task Manager application with a React frontend, Vite tooling, Node.js/Express backend, and MongoDB/Mongoose persistence. The app supported creating, reading, updating, deleting, filtering, and completing tasks.

## AI Tool Used
AI coding assistant

## Main Prompts Used
- Generate a React frontend and Node/Express backend structure for a Task Manager app using MongoDB.
- Create React components: `TaskForm`, `TaskFilter`, `TaskList`, and `TaskItem`.
- Create frontend API service functions using `fetch`.
- Connect the frontend to the backend.
- Review the frontend/backend task contract for mismatches.
- Create frontend unit tests, backend integration tests, and an end-to-end testing plan.

## Code or Output Evidence
- Stack: React, Vite, Node.js, Express, MongoDB, Mongoose.
- API routes: `GET /api/tasks`, `POST /api/tasks`, `PUT /api/tasks/:id`, `DELETE /api/tasks/:id`.
- Frontend tests used Vitest and React Testing Library.
- Backend tests used Jest and Supertest.
- End-to-end tests used Playwright.
- [Placeholder: Add screenshots of the Task Manager app and test output.]

## Challenges
The first backend pattern used an in-memory array, which did not satisfy the persistence requirement. Another issue was a contract mismatch between MongoDB `_id` and the frontend `id`. I fixed this by transforming `_id` into `id` in API responses and aligning the task model fields.

## What I Learned
I learned that full-stack AI-assisted development requires system-level thinking. The frontend, backend, database, and tests must agree on the same data contract and behavior.
