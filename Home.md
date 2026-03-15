# Nexus Blogs — Wiki

Welcome to the **Nexus Blog (Full‑Stack)** project wiki. Nexus Blogs is a full‑stack blog application featuring **email/password authentication**, blog CRUD, public/private visibility, likes, comments, bookmarks, subscriptions/contact forms, and a user profile page (edit details + avatar + logout).

> Repository: `rieckace/Nexus_Blogs`  
> Frontend: React (Create React App) + React Router  
> Backend: Node.js + Express  
> Database: MongoDB (Mongoose)

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Quick Start (Local Development)](#quick-start-local-development)
- [Environment Variables](#environment-variables)
- [Demo Login](#demo-login)
- [Backend API (Endpoints)](#backend-api-endpoints)
- [Authentication Notes (Cookies + JWT)](#authentication-notes-cookies--jwt)
- [Troubleshooting](#troubleshooting)
- [Deployment (Single Shareable URL)](#deployment-single-shareable-url)
- [Screenshots](#screenshots)
- [Suggested Wiki Pages](#suggested-wiki-pages)

---

## Features

- Register / Login (**email + password**)
- Create, list, search, update, delete blog posts (per-user ownership)
- Public/private visibility for posts
- Likes, comments, and saved posts (bookmarks)
- Profile page
  - View & edit profile details (email/location/phone/bio)
  - Upload avatar (stored in MongoDB as a **data URL**)
  - Logout (inside Profile)
- Subscribe form (stores subscriber email)
- Contact form

---

## Project Structure

```text
backend/     # Express API
frontend/    # React UI
screenshots/ # App screenshots referenced in README
```

---

## Quick Start (Local Development)

### Prerequisites
- Node.js (LTS recommended)
- npm
- MongoDB connection string (MongoDB Atlas or local)

### Start the backend
```bash
cd backend
npm install
npm run dev
```
Backend default URL: `http://localhost:4000`

### Start the frontend
```bash
cd frontend
npm install
npm start
```
Frontend default URL: `http://localhost:3000`

---

## Environment Variables

### Backend (`backend/.env`)
```env
MONGO_URI=your_mongodb_connection_string
PORT=4000
CLIENT_URL=http://localhost:3000
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me-too
```

### Frontend (`frontend/.env`) (optional)
```env
REACT_APP_API_URL=http://localhost:4000
```

---

## Demo Login

- Email: `demo@test.com`
- Password: `demo@123`

Reset/create demo user:
```bash
cd backend
npm run seed:demo
```

---

## Backend API Endpoints

Base URL: `http://localhost:4000`

### Auth
- `POST /auth/register` – `{ email, password }`
- `POST /auth/login` – `{ email, password }`
- `GET /auth/me`
- `POST /auth/refresh`
- `POST /auth/logout`

### Blogs
- `GET /blogs/`
- `GET /blogs/mine`
- `GET /blogs/bookmarks`
- `GET /blogs/search?query=...`
- `POST /blogs/create`
- `PUT /blogs/:id`
- `DELETE /blogs/:id`
- `POST /blogs/:id/like`
- `POST /blogs/:id/bookmark`
- `GET /blogs/:id/comments`
- `POST /blogs/:id/comments`
- `DELETE /blogs/:blogId/comments/:commentId`

### Profile
- `GET /profile/:username`
- `PUT /profile/:username`
- `POST /profile/:username/avatar`

---

## Authentication Notes (Cookies + JWT)

Auth uses JWT stored in **HttpOnly cookies**. The frontend sends requests with `credentials: 'include'`. If cookies are blocked/not set, protected endpoints return `401`.

---

## Troubleshooting

- `EADDRINUSE: 4000`: stop the process using port 4000.
- CORS on `/auth/login`: confirm frontend is `http://localhost:3000` and backend `CLIENT_URL` is correct.
- Still unauthorized after login: verify cookies exist for `localhost`.

---

## Deployment (Single Shareable URL)

Recommended: serve the built React frontend from the Express backend (same origin) so cookie auth works reliably.

### Render (recommended)
Root Directory: `backend`

Build:
```bash
npm install
cd ../frontend && npm install && npm run build
```

Start:
```bash
npm start
```

Env vars:
- `MONGO_URI`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`

Seed demo user after deploy:
```bash
cd backend
npm run seed:demo
```

---

## Screenshots

See `screenshots/` in the main repo.

---

## Suggested Wiki Pages

- Architecture Overview
- Frontend
- Backend
- Database / Mongoose Models
- Deployment Guides
- Contributing