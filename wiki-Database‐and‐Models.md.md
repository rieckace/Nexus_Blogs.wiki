# Database / Models

Nexus Blogs uses **MongoDB** with **Mongoose**.

---

## What to document here next (recommended)

When you’re ready, add a short section for each collection/model used by the backend:

- **User**
  - identity fields (email/username)
  - password hashing fields (if stored)
  - refresh token storage (if applicable)
  - profile fields (bio/location/phone/avatar)
- **Blog**
  - title/content
  - visibility (public/private)
  - owner reference
  - likes/bookmarks counts or arrays (depending on implementation)
- **Comment**
  - blog reference
  - author reference
  - body + timestamps
- **Subscriber**
  - email
  - createdAt
- **Contact**
  - name/email/message
  - createdAt

---

## Notes

Model names/fields can vary by implementation—this page is intended to reflect the backend code.
If you want, I can read your backend models and write an exact schema reference page.