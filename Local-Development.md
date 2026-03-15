# Local Development  
This page covers running **Nexus Blogs** locally in development mode.

---

## Prerequisites

- Node.js (LTS recommended)
- npm
- MongoDB (Atlas or local) connection string

---

## Install + Run

### 1) Backend (Express API)

```bash
cd backend
npm install
npm run dev
```

Default backend URL: `http://localhost:4000`

### 2) Frontend (React)

```bash
cd frontend
npm install
npm start
```

Default frontend URL: `http://localhost:3000`

---

## Demo account

- Email: `demo@test.com`
- Password: `demo@123`

If needed, create/reset the demo user:

```bash
cd backend
npm run seed:demo
```

---

## Dev workflow notes

- The frontend calls the backend API and must send cookies using `credentials: 'include'`.
- If you see auth issues, confirm cookies exist in the browser for `localhost`.