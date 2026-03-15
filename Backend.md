# Backend

Backend is built with:

- Node.js
- Express
- MongoDB (Mongoose)

---

## Running the backend

```bash
cd backend
npm install
npm run dev
```

Default URL: `http://localhost:4000`

---

## Key responsibilities

- Authentication (register/login/refresh/logout)
- Authorization (ensure only owners can edit/delete their blogs; enforce comment rules)
- Blog CRUD + visibility rules
- Comments, likes, bookmarks
- Profile editing + avatar upload
- Subscription + contact forms persistence

---

## Environment variables

See: [[Environment Variables|Environment-Variables]]