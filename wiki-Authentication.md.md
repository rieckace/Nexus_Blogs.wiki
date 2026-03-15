# Authentication

Nexus Blogs uses **JWT stored in HttpOnly cookies**.

---

## Endpoints

- `POST /auth/register` – `{ email, password }`
- `POST /auth/login` – `{ email, password }` → sets cookies + returns user object
- `GET /auth/me` – returns the current user (requires cookies)
- `POST /auth/refresh` – refreshes access token (requires refresh cookie)
- `POST /auth/logout` – clears cookies + invalidates refresh token

---

## How it works (practical)

1. User logs in via `POST /auth/login`
2. Backend sets HttpOnly cookies (commonly `access_token` + `refresh_token`)
3. Frontend makes authenticated requests with cookies automatically included by the browser

### Frontend requirement
Your frontend fetch/axios calls must send cookies:

- Fetch: `credentials: 'include'`
- Axios: `withCredentials: true`

---

## Common pitfalls

- Using an IP address instead of `http://localhost` can cause cookie issues in dev.
- CORS must allow credentials.
- SameSite/Secure cookie settings must match your deployment (HTTPS vs HTTP).