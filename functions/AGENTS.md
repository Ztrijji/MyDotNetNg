# EDGE API KNOWLEDGE BASE

## OVERVIEW

`functions/` contains Cloudflare Pages Functions. Its file layout defines the deployed `/api` routes and uses the D1 binding `env.DB`.

## STRUCTURE

```text
functions/
`- api/
   |- health.js       GET /api/health
   `- tasks/
      |- index.js     GET, POST, OPTIONS /api/tasks
      `- [id].js      GET, PUT, DELETE, OPTIONS /api/tasks/:id
```

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| Collection behavior | `api/tasks/index.js` | Lists newest tasks and inserts new tasks. |
| Single-task behavior | `api/tasks/[id].js` | Validates positive integer IDs before D1 queries. |
| Availability check | `api/health.js` | GET-only health endpoint. |
| Schema | `../migrations/0001_create_tasks_table.sql` | D1 table has numeric `id` and `created_at`. |
| Binding/deployment | `../wrangler.toml` | Exposes D1 as `DB`. |

## CONVENTIONS

- Export method-specific handlers as `onRequestGet`, `onRequestPost`, and peers; Pages derives routes from filenames.
- Use parameterized D1 statements with `.prepare(...).bind(...)`.
- Return JSON responses with `Content-Type: application/json` and the existing CORS headers.
- Keep `OPTIONS` method/header declarations synchronized with the implemented HTTP methods.

## ANTI-PATTERNS

- Do not substitute Mongo-style `_id` or `createdAt` fields for D1's `id` and `created_at` fields.
- Do not hard-code D1 credentials or database IDs in handlers; obtain the binding through `context.env`.
- Do not rely on `server/` routes for deployed Pages behavior.
