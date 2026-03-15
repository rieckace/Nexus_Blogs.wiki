# Environment Variables

---

## Backend (`backend/.env`)

Create a file at `backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
PORT=4000
CLIENT_URL=http://localhost:3000
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me-too
```

### Notes

- `CLIENT_URL` is used for CORS. In dev, the backend also allows `http://localhost:<any-port>`.

---

## Frontend (`frontend/.env`) (optional)

Create a file at `frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:4000
```

If you do not set `REACT_APP_API_URL`, the frontend defaults to `http://localhost:4000`.