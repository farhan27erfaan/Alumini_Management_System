<div align="center">

# Alumni Management System

### A full-stack platform for connecting students, alumni, and administrators through mentoring, opportunities, events, messaging, analytics, and an integrated assistant.

[![React](https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=for-the-badge&logo=react&logoColor=0b1720)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/API-Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

</div>

---

## Preview

This repository contains a role-based alumni portal with:

| Student Experience | Alumni Experience | Admin Experience |
| --- | --- | --- |
| Discover alumni matches | Manage student connection requests | Approve pending users |
| View recommended opportunities | Post jobs and internships | Graduate final-year students |
| Apply to opportunities | Manage posted opportunities | Detect and merge duplicates |
| Message alumni | Message students | Manage events and reports |
| Ask AlumniBot for help | Register for events | View platform statistics |

> Add screenshots or GIFs here after deployment for an even stronger GitHub first impression.

---

## Table of Contents

- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Default Admin Login](#default-admin-login)
- [Available Scripts](#available-scripts)
- [API Highlights](#api-highlights)
- [Interactive Walkthrough](#interactive-walkthrough)
- [Future Enhancements](#future-enhancements)

---

## Core Features

### Authentication and Roles

- Secure registration and login with JWT authentication.
- Password hashing with `bcryptjs`.
- Role-based routing for `student`, `alumni`, and `admin`.
- Protected API access through bearer tokens.

### Student Dashboard

- Browse alumni profiles.
- View smart alumni and opportunity recommendations.
- Send connection requests to alumni.
- Track opportunity applications.
- Read notifications and continue conversations.

### Alumni Dashboard

- Accept or reject student connection requests.
- Post job and internship opportunities.
- Manage posted opportunities.
- View platform events.
- Message connected students.

### Admin Dashboard

- Review pending student approvals.
- Manage student and alumni records.
- Graduate final-year students.
- Bulk graduate eligible students.
- Detect duplicate accounts and merge them.
- Create, edit, and delete events.
- Generate platform reports and insights.

### AlumniBot Assistant

- Floating chatbot on authenticated pages.
- Role-aware prompt suggestions.
- Chat history storage and clearing.
- Intent-based responses for alumni discovery, events, jobs, approvals, and platform help.

---

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | React, React Router, Axios, React Icons |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Assistant / Matching Logic | Natural language helpers with `natural` |
| Dev Tools | Nodemon, Create React App |

---

## Architecture

```mermaid
flowchart LR
    User["User Browser"] --> React["React Frontend<br/>localhost:3000"]
    React --> API["Express API<br/>localhost:5000"]
    API --> Auth["JWT Auth Middleware"]
    Auth --> Controllers["Routes and Business Logic"]
    Controllers --> Mongo["MongoDB<br/>alumni_db"]
    Controllers --> Bot["AlumniBot<br/>Intent + History"]
    Controllers --> Recs["Recommendation Engines"]

    subgraph Roles
      Student["Student Dashboard"]
      Alumni["Alumni Dashboard"]
      Admin["Admin Dashboard"]
    end

    React --> Student
    React --> Alumni
    React --> Admin
```

---

## Project Structure

```text
alumni_mg - Copy/
|-- backend/
|   |-- server.js          # Express API, schemas, routes, chatbot, recommendations
|   |-- fixAdmin.js        # Utility script to recreate the default admin account
|   |-- package.json       # Backend dependencies and scripts
|
|-- public/
|   |-- assets/
|   |   `-- login.png      # Login page asset
|
|-- src/
|   |-- App.js             # App routes and chatbot wrapper
|   |-- context/
|   |   `-- AuthContext.js # Login, register, auth state
|   |-- components/
|   |   |-- Login.js
|   |   |-- Registration.js
|   |   |-- StudentDashboard.js
|   |   |-- AlumniDashboard.js
|   |   |-- AdminDashboard.js
|   |   |-- Chatbot.js
|   |   `-- Navbar.js
|
|-- package.json           # Frontend dependencies and scripts
`-- README.md
```

---

## Getting Started

### Prerequisites

Install these before running the project:

- Node.js
- npm
- MongoDB running locally, or a MongoDB Atlas connection string

### 1. Clone the Repository

```bash
git clone https://github.com/kirubakaran232/Alumni-management-system.git
cd alumni_mg
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure the Backend

Create a `.env` file inside `backend/`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/alumni_db
JWT_SECRET=replace-this-with-a-strong-secret
```

### 5. Start the Backend

```bash
cd backend
npm run dev
```

The API will run at:

```text
http://localhost:5000
```

### 6. Start the Frontend

Open a second terminal from the project root:

```bash
npm start
```

The React app will run at:

```text
http://localhost:3000
```

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PORT` | No | `5000` | Backend server port |
| `MONGODB_URI` | No | `mongodb://127.0.0.1:27017/alumni_db` | MongoDB database connection |
| `JWT_SECRET` | Recommended | `your-secret-key` | Secret used to sign JWT tokens |

---

## Default Admin Login

The backend creates a default admin account on startup if it does not already exist.

```text
Email: admin@college.edu
Password: admin123
Role: admin
```

You can also recreate the admin user with:

```bash
cd backend
node fixAdmin.js
```

---

## Available Scripts

### Frontend

| Command | Description |
| --- | --- |
| `npm start` | Starts the React development server |
| `npm run build` | Creates a production build |
| `npm test` | Runs the test runner |
| `npm run eject` | Ejects Create React App configuration |

### Backend

| Command | Description |
| --- | --- |
| `npm start` | Starts the Express server |
| `npm run dev` | Starts the server with Nodemon |
| `node fixAdmin.js` | Recreates the default admin account |

---

## API Highlights

<details>
<summary><strong>Authentication</strong></summary>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Login and receive a token |
| `GET` | `/api/auth/me` | Get the authenticated user |

</details>

<details>
<summary><strong>Student</strong></summary>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/student/dashboard` | Load student dashboard data |
| `GET` | `/api/student/recommendations` | Get alumni and opportunity recommendations |
| `GET` | `/api/alumni/profiles` | Browse alumni profiles |
| `POST` | `/api/connections/request` | Send an alumni connection request |
| `GET` | `/api/student/connections` | View student connections |

</details>

<details>
<summary><strong>Alumni</strong></summary>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/alumni/dashboard` | Load alumni dashboard data |
| `GET` | `/api/connections/requests` | View pending requests |
| `POST` | `/api/connections/:connectionId/respond` | Accept or reject a request |
| `POST` | `/api/opportunities` | Create a job or internship |
| `DELETE` | `/api/opportunities/:id` | Delete an opportunity |

</details>

<details>
<summary><strong>Admin</strong></summary>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/admin/stats` | View system statistics |
| `GET` | `/api/admin/pending-approvals` | View pending users |
| `POST` | `/api/admin/approve-student/:userId` | Approve a student |
| `GET` | `/api/admin/final-year-students` | View graduation candidates |
| `POST` | `/api/admin/bulk-graduate` | Graduate multiple students |
| `GET` | `/api/admin/duplicates` | Find duplicate accounts |
| `POST` | `/api/admin/merge-accounts` | Merge duplicate accounts |
| `GET` | `/api/admin/insights` | View analytics insights |

</details>

<details>
<summary><strong>Events, Messages, Notifications, and Chatbot</strong></summary>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/events` | View public events |
| `POST` | `/api/events/:id/register` | Register for an event |
| `POST` | `/api/messages/send` | Send a message |
| `GET` | `/api/messages/conversations` | View conversations |
| `GET` | `/api/notifications` | View notifications |
| `PUT` | `/api/notifications/:id/read` | Mark notification as read |
| `POST` | `/api/chatbot/message` | Send a message to AlumniBot |
| `GET` | `/api/chatbot/history` | Load chatbot history |
| `DELETE` | `/api/chatbot/history` | Clear chatbot history |

</details>

---

## Interactive Walkthrough

### Student Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant UI as React App
    participant API as Express API
    participant DB as MongoDB

    S->>UI: Login
    UI->>API: POST /api/auth/login
    API->>DB: Validate user
    API-->>UI: JWT + user role
    S->>UI: Open alumni recommendations
    UI->>API: GET /api/student/recommendations
    API->>DB: Read profile, skills, alumni, opportunities
    API-->>UI: Ranked matches
    S->>UI: Send connection request
    UI->>API: POST /api/connections/request
    API->>DB: Save request + notification
```

### Admin Flow

```mermaid
sequenceDiagram
    participant A as Admin
    participant UI as Admin Dashboard
    participant API as Express API
    participant DB as MongoDB

    A->>UI: Review pending approvals
    UI->>API: GET /api/admin/pending-approvals
    API->>DB: Fetch pending students
    API-->>UI: Pending list
    A->>UI: Approve student
    UI->>API: POST /api/admin/approve-student/:userId
    API->>DB: Update status
    API-->>UI: Approval complete
```

---

## Future Enhancements

- Add production deployment instructions.
- Add screenshots for each role dashboard.
- Add seed data for demo users, opportunities, and events.
- Add automated API tests.
- Move backend schemas into separate model files as the API grows.
- Add rate limiting and stronger production security headers.

---

<div align="center">

Built to make alumni networks easier to discover, manage, and grow.

</div>
