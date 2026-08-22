# CLIENT KNOWLEDGE BASE

## OVERVIEW

`src/` is the React 18/Vite/Tailwind client that consumes the relative Cloudflare API at `/api/tasks`.

## STRUCTURE

```text
src/
|- src/          React entry point, application state, and components
|- public/       Static Cloudflare Pages headers
|- vite.config.js
|- tailwind.config.js
`- .eslintrc.cjs
```

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| Bootstrap the client | `src/main.jsx` | Mounts `App` under `React.StrictMode`. |
| Coordinate task state/API calls | `src/App.jsx` | Owns fetch, add, update, delete, loading, error, and dark mode. |
| Change task UI | `src/components/` | `TaskForm`, `TaskList`, and `TaskItem` split responsibility. |
| Global styling | `src/index.css` | Tailwind directives and global rules. |
| Build/lint/deploy | `package.json` | Node 18+; deploy commands target Cloudflare Pages. |

## CONVENTIONS

- Use function components, hooks, JSX, semicolons, and single-quoted strings.
- Style through Tailwind classes; dark mode is controlled by the `dark` class on `document.documentElement`.
- Preserve the existing prop flow: `App` owns mutations and passes callbacks down to presentational task components.
- Keep API calls relative to `/api/tasks`; deployed routing is provided by sibling `functions/`.

## ANTI-PATTERNS

- Do not change the frontend task identity assumption (`_id`) without coordinating with the deployed D1 API (`id`); these layers currently differ.
- Do not place generated output in source control; Vite emits `dist/`.

## COMMANDS

```bash
npm run dev
npm run build
npm run lint
npm run preview
```
