# LEGACY API KNOWLEDGE BASE

## OVERVIEW

`server/` is the legacy local Express/Mongoose implementation of the task API; Cloudflare Pages deploys `functions/`, not this directory.

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| Server startup, database connection, and routes | `index.js` | Single Express application file. |
| Local commands and dependencies | `package.json` | `start` uses Node; `dev` uses nodemon. |
| Legacy API contract | `../docs/API.md` | Describes Mongo-style `_id` and `createdAt` values. |

## CONVENTIONS

- Load configuration with `dotenv`; `MONGODB_URI` defaults to the local `taskmanager` database and `PORT` defaults to 5000.
- The Mongoose `Task` model owns `title`, `description`, `completed`, and `createdAt`.
- Keep CRUD routes under `/api/tasks` and the health endpoint under `/api/health` when maintaining local compatibility.

## ANTI-PATTERNS

- Do not use this implementation as evidence for the deployed D1 schema: IDs and timestamp field names differ.
- Do not add production deployment assumptions here; the active deployment workflow builds `src/` and publishes Cloudflare Pages Functions.
- Do not commit local database credentials.

## COMMANDS

```bash
npm start
npm run dev
```
