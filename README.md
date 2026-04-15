# 📚 Learning Management System (LMS)

A full-stack web application that enables institutions to manage courses, students, assignments, and progress tracking — built to handle concurrent multi-user access in a cloud-native environment.

---

## 🚀 Live Demo
> Deployed on AWS EC2 — [add your link here if available]

---

## 🧩 Features

- **Course Management** — Create, update, and organize courses with structured content
- **Student Enrollment** — Register and manage student access per course
- **Assignment Submission** — Students submit assignments; instructors review and grade
- **Progress Tracking** — Real-time visibility into student progress across courses
- **Role-Based Access Control (RBAC)** — Separate dashboards and permissions for instructors and students
- **Secure Authentication** — JWT-based login with password hashing for safe user management
- **Scalable Backend** — Designed to support concurrent users without performance degradation

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js, Express.js |
| Database | MongoDB (optimized schemas for fast retrieval) |
| Authentication | JWT, bcrypt password hashing |
| Cloud | AWS EC2 |
| Monitoring | AWS CloudWatch |
| CI/CD | GitHub Actions (automated deployment) |
| Version Control | Git / GitHub |

---

## 🏗️ Architecture Overview

```
Client (Browser)
      │
      ▼
 REST API Layer (Node.js + Express)
      │
      ├── Auth Service (JWT + RBAC)
      ├── Course Service
      ├── Enrollment Service
      └── Assignment Service
            │
            ▼
       MongoDB Database
            │
            ▼
     AWS EC2 (Production)
     + CloudWatch Monitoring
```

---

## ⚙️ Getting Started

### Prerequisites
- Node.js v16+
- MongoDB (local or Atlas)
- AWS account (for deployment)

### Installation

```bash
# Clone the repository
git clone https://github.com/Sravani-44/learning-management-system.git
cd learning-management-system

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your MongoDB URI, JWT secret, and AWS credentials

# Start the server
npm start
```

### Environment Variables

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
AWS_REGION=us-east-1
```

---

## 👥 Team

Built by a team of 3 as a collaborative full-stack project.
- Backend API & Authentication — Sravani V
- Database Design & Optimization — Team
- Frontend & Deployment — Team

---

## 📈 Key Highlights

- Handles **concurrent multi-user sessions** without performance issues
- **Zero-downtime deployments** via automated CI/CD pipeline
- **Optimized MongoDB schemas** for efficient course and user data retrieval
- Full **observability** with AWS CloudWatch monitoring from day one

---

## 📄 License

MIT License — feel free to use and modify.
