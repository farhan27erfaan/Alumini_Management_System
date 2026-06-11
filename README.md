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
alumni_mg/
├── backend/
│   ├── server.js
│   ├── fixAdmin.js
│   └── package.json
├── public/
│   └── assets/
│       └── login.png
├── src/
│   ├── App.js
│   ├── context/
│   │   └── AuthContext.js
│   └── components/
│       ├── Login.js
│       ├── Registration.js
│       ├── StudentDashboard.js
│       ├── AlumniDashboard.js
│       ├── AdminDashboard.js
│       ├── Chatbot.js
│       └── Navbar.js
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following:

- Node.js
- npm
- MongoDB (Local) or MongoDB Atlas

### 1. Clone the Repository

```bash
git clone https://github.com/farhan27erfaan/Alumini_Management_System.git
cd Alumni-management-system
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

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/alumni_db
JWT_SECRET=replace-this-with-a-strong-secret
```

### 5. Start Backend

```bash
cd backend
npm run dev
```

Backend runs on:

```text
http://localhost:5000
```

### 6. Start Frontend

Open another terminal:

```bash
npm start
```

Frontend runs on:

```text
http://localhost:3000
```

---

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Backend server port |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used for JWT tokens |

---

## Default Admin Login

```text
Email: admin@college.edu
Password: admin123
Role: admin
```

To recreate the admin account:

```bash
cd backend
node fixAdmin.js
```

---

## Available Scripts

### Frontend

| Command | Description |
| --- | --- |
| `npm start` | Start development server |
| `npm run build` | Create production build |
| `npm test` | Run tests |
| `npm run eject` | Eject CRA configuration |

### Backend

| Command | Description |
| --- | --- |
| `npm start` | Start Express server |
| `npm run dev` | Start server using Nodemon |
| `node fixAdmin.js` | Recreate admin account |

---

## API Highlights

### Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Student

- `GET /api/student/dashboard`
- `GET /api/student/recommendations`
- `POST /api/connections/request`

### Alumni

- `GET /api/alumni/dashboard`
- `POST /api/opportunities`
- `POST /api/connections/:id/respond`

### Admin

- `GET /api/admin/stats`
- `GET /api/admin/pending-approvals`
- `POST /api/admin/approve-student/:id`
- `POST /api/admin/bulk-graduate`

### Chatbot

- `POST /api/chatbot/message`
- `GET /api/chatbot/history`
- `DELETE /api/chatbot/history`

---

## Future Enhancements

- Add deployment instructions.
- Add screenshots and demo GIFs.
- Add automated API testing.
- Improve security and rate limiting.
- Refactor backend into separate modules.
- Add seed data for demonstrations.

---

<div align="center">

Built to make alumni networks easier to discover, manage, and grow.

</div>