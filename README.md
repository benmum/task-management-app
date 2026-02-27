# Task Management App -- Full-Stack Angular Application

A full-stack task management web application built with Angular
(frontend) and Node.js/Express (backend), using Prisma ORM with SQLite
for persistent storage.

This project demonstrates end-to-end web application architecture, REST
API integration, asynchronous state management, and database-backed
persistence.

------------------------------------------------------------------------

## 🚀 Tech Stack

### Frontend

-   Angular (Standalone Components)
-   TypeScript
-   HTML / CSS
-   RxJS (Observables)
-   Angular DatePipe

### Backend

-   Node.js
-   Express
-   Prisma ORM (v7)
-   SQLite
-   RESTful API architecture

------------------------------------------------------------------------

## 🏗 Architecture Overview

Angular (Client)\
↓ HTTP\
Express REST API\
↓\
Prisma ORM\
↓\
SQLite Database

The frontend communicates with the backend via REST endpoints.\
The backend manages database operations using Prisma and persists task
data in SQLite.

------------------------------------------------------------------------

## 📌 Features

-   User-specific task lists
-   Create new tasks
-   Delete / complete tasks
-   Persistent database storage
-   Reactive UI updates after async operations
-   Date formatting with Angular DatePipe
-   Component-based architecture
-   Clean separation of frontend and backend logic

------------------------------------------------------------------------

## 🔌 API Endpoints

### GET

`/users/:userId/tasks`\
Returns all tasks for a specific user.

### POST

`/users/:userId/tasks`\
Creates a new task.

### DELETE

`/tasks/:taskId`\
Removes a task from the database.

------------------------------------------------------------------------

## 📂 Project Structure

task-management-app/\
│\
├── src/ \# Angular frontend\
│\
└── backend/\
├── prisma/\
│ ├── schema.prisma\
│ └── migrations/\
│\
├── src/\
│ └── server.js\
│\
├── .env\
└── package.json

------------------------------------------------------------------------

## ⚙️ Installation & Setup

### 1️⃣ Install Frontend Dependencies

From root directory:

npm install

Run Angular app:

ng serve

Frontend runs on:\
http://localhost:4200

------------------------------------------------------------------------

### 2️⃣ Install Backend Dependencies

cd backend\
npm install

Run Prisma migration (SQLite):

npx prisma migrate dev --name init

Start backend server:

node src/server.js

Backend runs on:\
http://localhost:3000

------------------------------------------------------------------------

## 🧪 Development Notes

-   Prisma Studio can be used to inspect database contents:

npx prisma studio

-   Angular HTTP calls require `.subscribe()` to execute.
-   The application uses event-driven communication between child and
    parent components.
-   All HTTP logic is centralized in `TasksService`.

------------------------------------------------------------------------

## 📈 What This Project Demonstrates

-   Full-stack application development
-   REST API integration
-   Database schema design
-   Angular component architecture
-   Debugging across frontend and backend
-   Clean separation of concerns
-   Practical engineering problem-solving

------------------------------------------------------------------------

## 🔮 Future Improvements

-   Edit task functionality
-   Authentication / authorization
-   Task filtering and sorting
-   Pagination
-   Deployment to cloud platform
-   PostgreSQL migration
-   Unit and integration tests
