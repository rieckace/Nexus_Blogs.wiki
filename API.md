# API Reference

Base URL (dev): `http://localhost:4000`

> Many endpoints require authentication (cookies). If not authenticated, expect `401`.

---

## Auth

- `POST /auth/register`
- `POST /auth/login`
- `GET /auth/me`
- `POST /auth/refresh`
- `POST /auth/logout`

---

## Blogs

- `GET /blogs/` – public feed
- `GET /blogs/mine` – my posts (public + private)
- `GET /blogs/bookmarks` – saved posts
- `GET /blogs/search?query=...` – search
- `POST /blogs/create` – create blog
- `PUT /blogs/:id` – update blog (owner only)
- `DELETE /blogs/:id` – delete blog (owner only)
- `POST /blogs/:id/like` – like/unlike
- `POST /blogs/:id/bookmark` – save/unsave
- `GET /blogs/:id/comments` – list comments
- `POST /blogs/:id/comments` – add comment
- `DELETE /blogs/:blogId/comments/:commentId` – delete comment

---

## Profile

- `GET /profile/:username`
- `PUT /profile/:username`
- `POST /profile/:username/avatar` (multipart form field: `avatar`)