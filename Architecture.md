# Architecture

Nexus Blogs is a classic 3‑tier full‑stack app:

- **React SPA** (Create React App) + React Router
- **Express API** (Node.js)
- **MongoDB** via **Mongoose**

---

## High-level request flow

1. User interacts with the React UI (browser).
2. React calls the backend API (typically `http://localhost:4000` in dev).
3. Backend reads/writes MongoDB and returns JSON responses.
4. Authentication is cookie-based, so the browser stores HttpOnly cookies set by the backend.

---

## Separation of concerns

- Frontend: routing, pages, components, calling API endpoints, rendering UI
- Backend: authentication, authorization, validation, business logic, persistence
- Database: users, blogs, comments, subscriptions, contact messages, etc.

---

## Key design choices

### Cookie-based auth
- JWTs are stored in **HttpOnly cookies** (not localStorage).
- This improves resilience against some XSS token theft patterns.
- Requires correct CORS + cookie configuration in development and deployment.