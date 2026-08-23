# PROJECT KNOWLEDGE BASE

**Generated:** 2026-08-22T04:39:32+02:00
**Commit:** c35b93b
**Branch:** master

## OVERVIEW

Task Manager is a React/Vite frontend deployed to Cloudflare Pages, with Pages Functions backed by Cloudflare D1. A separate Express/MongoDB server remains for legacy/local use.

## STRUCTURE

```text
.
|- src/          React 18/Vite client and its build configuration
|- functions/    Cloudflare Pages Functions API
|- migrations/   D1 schema migrations
|- server/       Legacy Express/Mongoose API
|- docs/         User-facing API and usage documentation
|- wrangler.toml Cloudflare Pages and D1 binding configuration
`- .github/      Pages deployment workflow
```

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| Change client behavior or styling | `src/` | React components live in `src/src/`. |
| Change deployed task API | `functions/api/tasks/` | File routing maps `index.js` and `[id].js` to endpoints. |
| Change task persistence | `migrations/` and `functions/` | D1 binding is `env.DB`; schema uses numeric `id`. |
| Work on the old local API | `server/` | Express/Mongoose path, not the Cloudflare deployment target. |
| Update deployment | `.github/workflows/deploy.yml`, `wrangler.toml` | CI builds `src/` and publishes `src/dist`. |

## CODE MAP

| Symbol | Type | Location | Role |
|---|---|---|---|
| `App` | React component | `src/src/App.jsx` | Owns task state and `/api/tasks` client calls. |
| `onRequestGet` / `onRequestPost` | Function handlers | `functions/api/tasks/index.js` | Collection handlers for D1-backed tasks. |
| `onRequestGet` / `onRequestPut` / `onRequestDelete` | Function handlers | `functions/api/tasks/[id].js` | Item handlers with numeric ID validation. |
| `app` | Express application | `server/index.js` | Legacy MongoDB REST API. |

LSP and codegraph services are not installed for the repository's JS/C# sources; reference centrality was not measured.

## CONVENTIONS

- Client code uses JSX, semicolons, single-quoted strings, function components, and Tailwind utility classes.
- The frontend calls relative `/api/tasks` endpoints; preserve that contract when changing either deployed layer.
- Cloudflare Functions return JSON and currently include permissive CORS headers; keep collection and item route behavior aligned.
- D1 task fields are `id`, `title`, `description`, `completed`, and `created_at`; the legacy Mongo API instead exposes `_id` and `createdAt`.

## ANTI-PATTERNS (THIS PROJECT)

- Do not treat `server/` as the production Cloudflare API path.
- Do not expose the legacy .NET/Angular artifacts publicly without resolving the vulnerabilities documented in `SECURITY.md`.
- Never commit secrets; Cloudflare credentials are GitHub Actions secrets.
- Do not report security vulnerabilities through public GitHub issues.

## COMMANDS

```bash
npm run dev       # Run Vite via src/
npm run build     # Install/build client via src/
npm run lint      # Lint client via src/
npm run db:init   # Apply the D1 schema migration
cd server && npm start  # Run legacy Express server
```

## NOTES

- Deployment CI uses Node 18, `npm ci` in `src/`, then publishes `src/dist`.
- Existing docs contain historical .NET/Angular references; verify against the current source tree before relying on them.
