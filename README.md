# HostelHub — Hostel Management System

A full-stack web application to digitize and streamline hostel operations.
Built with Spring Boot (backend) and React (frontend), deployed on Render.

## Live Demo
- **Frontend:** https://hostel-management-frontend-25ar.onrender.com
- **Backend API:** https://hostel-management-backend-cudg.onrender.com

## Repositories

| | Repository | Link |
|---|---|---|
| 🔧 | Backend — Spring Boot REST API | [hostel-management-backend](https://github.com/Saipraneeth5/hostel-management-backend) |
| 🎨 | Frontend — React SPA | [hostel-management-frontend](https://github.com/Saipraneeth5/hostel-management-frontend) |

## Features
- **Authentication** — JWT-based login with role-based access (Admin, Warden, Student)
- **Student Management** — Add, update, assign rooms and track student status
- **Room Management** — Manage rooms by block, type, capacity and availability
- **Complaints** — Students raise complaints, staff update status and add remarks
- **Payments** — Track room rent, mess fees, fines with payment history
- **Mess Menu** — Weekly menu management with daily meal-wise view
- **Notifications** — Send global or user-specific notifications

## Tech Stack

**Backend**
- Java 17, Spring Boot 3.2
- Spring Security + JWT
- Spring Data JPA + PostgreSQL
- Docker

**Frontend**
- React 18 + React Router v6
- Axios with JWT interceptor
- Recharts for dashboard analytics
- react-hot-toast for notifications

## Roles & Access

| Role | Access |
|---|---|
| Admin | Full access — all modules including user creation and deletion |
| Warden | Manage students, rooms, complaints, payments, notifications |
| Student | Own profile, raise complaints, view payments, mess menu, notifications |

## Demo Credentials

| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin |
| warden | warden123 | Warden |
| student1 | student123 | Student |

## Setup

Clone both repositories and follow their individual READMEs:
```bash
git clone https://github.com/Saipraneeth5/hostel-management-backend.git
git clone https://github.com/Saipraneeth5/hostel-management-frontend.git
```

### Backend
```bash
cd hostel-management-backend
# Add your .env file with DB_URL, DB_USERNAME, DB_PASSWORD, JWT_SECRET, FRONTEND_URL
mvn spring-boot:run
```

### Frontend
```bash
cd hostel-management-frontend
# Add your .env file with REACT_APP_API_BASE_URL
npm install
npm start
```
