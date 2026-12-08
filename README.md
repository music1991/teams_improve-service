# Teams Improve — Services

Companion backend for [Teams Improve](https://github.com/music1991/teams_improve-app), my university thesis project.
It handles the work that does not fit in the Next.js app: **real-time presence over WebSockets**,
**file uploads**, and a **webhook that receives evaluation results from Google Forms**.

## Features

- **Real-time presence** — Socket.IO keeps the list of online users, pushes it to admins and stores
  each session's duration in the database when the user disconnects.
- **Resources** — list, read and upload task resources (files or links).
- **Certifications** — upload certification files for training courses.
- **Evaluations webhook** — receives scores and answers from Google Forms and updates the evaluation in progress;
  also lets the app update the evaluation status.
- **Storage** — Cloudinary when its credentials are configured, local disk otherwise.
- **Database** — PostgreSQL on Neon, with a seed script and index migrations.

## Tech stack

Node.js, Express 5, Socket.IO, PostgreSQL (Neon serverless driver), Multer + Cloudinary, bcryptjs, Vercel.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Health check (uptime, environment, storage type) |
| GET | `/api/online-ids` | Users currently online |
| GET | `/api/resources` | List resources |
| GET | `/api/resources/:id` | Get a resource |
| POST | `/api/resources` | Upload a resource |
| POST | `/api/certifications/upload` | Upload a certification file |
| POST | `/api/form` | Google Forms webhook (email, score, responses) |
| PATCH | `/api/form` | Update an evaluation's status |

**Socket.IO events:** `user:login` (client → server) and `admin:update-list` (server → clients).

## Project structure

```
api/index.js          # Express + Socket.IO server (Vercel entry point)
db.js                 # Neon client and session persistence
seed.js               # demo data for Teams Improve
migrations/           # SQL index migrations
src/
├── config/           # Multer / Cloudinary storage
├── controllers/      # request handling
├── routes/           # resources, form webhook, certifications
├── services/         # business logic and SQL queries
└── sockets/          # presence handler
```

## Getting started

Requirements: Node.js 20+ and a PostgreSQL database.

```bash
npm install
cp .env.example .env   # fill in your own values
npm run seed           # optional: load demo data
npm start              # http://localhost:4000
```

### Environment variables

| Variable | Description |
|---|---|
| `PORT` | HTTP port (default `4000`) |
| `DATABASE_URL` | PostgreSQL connection string |
| `FRONTEND_URL` | Allowed origin for CORS and Socket.IO (the Teams Improve app) |
| `CLOUDINARY_NAME` / `CLOUDINARY_KEY` / `CLOUDINARY_SECRET` | Optional, enables Cloudinary storage |

Secrets are read from environment variables only; `.env` is git-ignored.
