# Book Review Blog (Mini CMS)

Simple blog with posts and reviews requiring admin approval.

## Features
- Public: view posts, submit reviews (pending until approved)
- Admin: login, create posts, approve/reject reviews

## Quickstart
```bash
cp .env.example .env   # set MONGO_URI and ADMIN credentials
npm install
npm run dev
# http://localhost:4100
```
Default admin is created on first run using `.env` values.

## Tech
Express, EJS, Mongoose, bcrypt, express-session.
