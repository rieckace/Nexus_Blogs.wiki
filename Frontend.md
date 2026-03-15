# Frontend

Frontend is built with:

- React (Create React App)
- React Router

---

## Running the frontend

```bash
cd frontend
npm install
npm start
```

Default URL: `http://localhost:3000`

---

## API base URL

Optionally set `frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:4000
```

If not set, the frontend defaults to `http://localhost:4000`.

---

## Auth / cookies

Because auth is cookie-based, the frontend must send requests with credentials enabled (`credentials: 'include'` or `withCredentials: true`).