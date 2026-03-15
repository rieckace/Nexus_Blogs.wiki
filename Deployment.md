# Deployment

Goal: a **single shareable URL** that serves both frontend and backend, so cookie auth works reliably.

Recommended pattern:
- Express serves the built React app
- Frontend calls API via same-origin routes (`/auth`, `/blogs`, etc.)

---

## Option A: Render (recommended)

1. Push repo to GitHub
2. Render → **New → Web Service** → connect repo
3. **Root Directory**: `backend`

### Build Command

```bash
npm install
cd ../frontend && npm install && npm run build
```

### Start Command

```bash
npm start
```

### Environment variables
Set in Render dashboard:

- `MONGO_URI`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`

### Seed demo user (after first deploy)

```bash
cd backend
npm run seed:demo
```

---

## Option B: Azure App Service (Node)

1. Create App Service (Linux, Node LTS)
2. Set environment variables:
   - `MONGO_URI`
   - `JWT_ACCESS_SECRET`
   - `JWT_REFRESH_SECRET`
3. Deploy the repo (GitHub Actions or ZIP deploy)
4. Ensure a build step runs the React build (same idea as Render build command)