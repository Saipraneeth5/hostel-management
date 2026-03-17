# HostelHub — Hostel Management System

A full-stack web application to digitize and streamline hostel operations.
Built with Spring Boot (backend) and React (frontend), deployed on Render.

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

## Live Demo

- **Frontend:** https://hostel-management-frontend-25ar.onrender.com
- **Backend API:** https://hostel-management-backend-cudg.onrender.com

## Demo Credentials

| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin |


## Setup

Clone both repositories and follow their individual READMEs:
```bash
git clone https://github.com/Saipraneeth5/hostel-management-backend.git
git clone https://github.com/Saipraneeth5/hostel-management-frontend.git
```
| warden | warden123 | Warden |
| student1 | (set during registration) | Student |
