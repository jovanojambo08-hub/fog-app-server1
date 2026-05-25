# FOG — Full-Stack Package

This folder contains the complete FOG app: the API server **and** the frontend
bundled together. One `node` command serves everything.

## Requirements

- Node.js 18+
- PostgreSQL database

## Setup

1. Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
# edit .env with your DATABASE_URL and SESSION_SECRET
```

2. Install dependencies:

```bash
npm install
```

3. Create the database tables (first run only):

```bash
npx drizzle-kit push
```

> Or run the SQL manually against your database.

4. Start the server:

```bash
npm start
```

The app will be available at `http://localhost:8080`.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `SESSION_SECRET` | Yes | JWT signing secret (any long random string) |
| `VAPID_PUBLIC_KEY` | Yes | Web Push public key (pre-filled in .env.example) |
| `VAPID_PRIVATE_KEY` | Yes | Web Push private key (pre-filled in .env.example) |
| `PORT` | No | Port to listen on (default 8080) |

## What's included

- `dist/index.mjs` — compiled API server (Express 5, JWT auth, Drizzle ORM)
- `dist/public/` — compiled React frontend (PWA with service worker)
- `package.json` — npm start script
- `.env.example` — environment variable template
