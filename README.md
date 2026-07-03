# Student Market

A student marketplace for buying, selling, and renting campus items.

## Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js HTTP server
- Database: PostgreSQL

## Local Setup

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file from `.env.example`

3. Update `DATABASE_URL` to point at your PostgreSQL database

4. Start the app:

```bash
npm start
```

Then open:

```text
http://localhost:3000
```

The server creates the tables it needs automatically and seeds starter products on first run.

## Environment Variables

Use [.env.example](C:/Users/pmpiy/Documents/Codex/2026-04-25/hi/.env.example):

- `PORT`: server port
- `DATABASE_URL`: PostgreSQL connection string
- `DB_SSL`: set to `true` or `require` for hosted PostgreSQL providers that need SSL

## Deployment (Netlify + PostgreSQL)

This project is ready for Netlify deployment using:

- static frontend from project root
- backend API via `netlify/functions/api.js`
- PostgreSQL database (Supabase/Neon/Render Postgres)

### Netlify build config

`netlify.toml` is already included:

- publish directory: project root (`.`)
- functions directory: `netlify/functions`
- `/api/*` requests redirected to Netlify function

### Netlify environment variables

Set these in Netlify Site Settings -> Environment Variables:

- `DATABASE_URL` = your PostgreSQL connection string
- `DB_SSL` = `true` (recommended for hosted Postgres)

### Deploy steps

1. Push this project to GitHub
2. In Netlify, create a new site from that GitHub repo
3. Keep build command empty (or use `echo "static site"`)
4. Publish directory: `.`
5. Add env vars above
6. Deploy

After deploy, registration/login/listing/cart will run via Netlify Functions and your PostgreSQL DB.

## Database Schema

The schema is included in [db-schema.sql](C:/Users/pmpiy/Documents/Codex/2026-04-25/hi/db-schema.sql).

Tables:

- `users`
- `sessions`
- `products`
- `cart_items`

