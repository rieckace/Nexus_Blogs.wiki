# Troubleshooting

---

## Backend crashes with `EADDRINUSE: 4000`

Port `4000` is already in use.

- Stop the process using port 4000, then restart `npm run dev`.

---

## CORS error calling `/auth/login`

- Confirm frontend is running on `http://localhost:3000`
- Confirm backend is running on `http://localhost:4000`
- Check `CLIENT_URL` in `backend/.env` (optional but helpful)

---

## “Authentication required” even after login

This app uses JWT stored in **HttpOnly cookies**.

- Use `http://localhost` (not a random IP) for local testing
- In DevTools → Application → Cookies, confirm cookies (often `access_token` / `refresh_token`) exist for `localhost`
- Log out and log in again if needed

---

## Render cold start (first load takes ~30–40s)

On Render free tier, the backend may sleep after inactivity.

- The first request can take ~30–40 seconds
- Consider a paid instance or an external uptime ping hitting `GET /health` (if present)

---

## Profile photo not reflecting

- Profile page updates instantly with a preview; once uploaded it persists
- Avatar upload size limit is 2MB