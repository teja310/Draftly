# Draftly

Ever wondered what it takes to build the document editor you use every day? Draftly is a from-scratch rebuild of the core Google Docs workflow: open a blank page, type, format, let it save itself, share it with a teammate, and pick it up again later. The editing surface is built on the open-source TipTap/ProseMirror toolkit. The product around it is written here: the API, access control, autosave, conflict handling, file import and sharing.

> **Live demo:** https://ajaia-docs-74n2.onrender.com (free tier; first load after idling can take 30–60 s)
> **Demo accounts** (password for all: `demo1234`):
> `alice@draftly.test` · `bob@draftly.test` · `carol@draftly.test`
> Alice owns a seeded "Welcome" document that is already shared with Bob as an editor.

![Editor](docs/screenshots/editor.png)

## The idea

The best part of a tool like Google Docs is that you never think about it. Nothing asks you to press save, nobody overwrites your work by accident, and shared documents respect who is allowed to do what. Behind that sit a handful of hard problems, and Draftly rebuilds the ones that matter most for a small team:

1. **Sharing has to be real.** Hiding a button isn't access control. A "view only" user must be refused by the server, not just by the interface.
2. **Two people, one document.** If both save, the second save must not silently wipe out the first.
3. **Your content is already somewhere.** Notes live in `.txt`, `.md` and `.docx` files, and they should come in with their formatting intact.

## How Draftly solves it

| Challenge | Approach |
|---|---|
| Real sharing | One server-side gate (`assertRole`) is called by every document route. Viewers get 403 on writes, and people with no access get 404, so a document's existence isn't leaked. Covered by tests for every role boundary. |
| Concurrent edits | Optimistic versioning. Every save carries the version the client last saw, and the server only updates if it still matches. On a mismatch the editor freezes and offers "Reload latest" instead of overwriting. |
| Bringing files in | Upload `.txt`, `.md` or `.docx` (up to 2 MB) to create a new document, or append to an existing one. Imports are converted to HTML and sanitized through the same whitelist as the editor. |

## Features

| Area | Behaviour |
|---|---|
| Documents | Create, rename (inline title), edit, delete; autosave ~0.8 s after you stop typing; `Ctrl/⌘+S` saves immediately |
| Dashboard | Card grid with live content previews, title search, grid/list toggle (remembered per browser) |
| Formatting | Bold, italic, underline, strikethrough, H1–H3, bulleted & numbered lists, block quote, undo/redo, keyboard shortcuts |
| File import | `.txt`, `.md`, `.docx` up to 2 MB, as a new document or appended to the current one |
| Sharing | Owner shares with another user as *View only* or *Can edit*; can change role or revoke. Dashboard splits **My documents** / **Shared with me** with role badges |
| Concurrency | "Newer version exists" banner instead of a silent overwrite |
| Persistence | SQLite (`server/data.db`, created and seeded on first run). Content stored as sanitized HTML |
| Security basics | bcrypt password hashes, signed httpOnly session cookie, server-side HTML sanitization, zod validation |

## Tech stack

TypeScript end to end: React + Vite with [TipTap](https://tiptap.dev) (ProseMirror) for the editor, Express for the API, SQLite (better-sqlite3) for storage, Vitest + Supertest for API tests, Playwright for a browser smoke test. One Node service serves both the API and the built SPA.

## Run locally

Requires **Node 20+** (developed on Node 24).

```bash
npm install
npm run dev
```

- App: <http://localhost:5173> (Vite dev server, proxies `/api` to the server)
- API: <http://localhost:3001>

The SQLite file `server/data.db` is created and seeded automatically. Delete it to reset.

### Production mode

```bash
npm run build                    # builds client/dist
NODE_ENV=production npm start    # Express serves API + built SPA on $PORT (default 3001)
```

### Tests

```bash
npm test        # API tests (Vitest + Supertest, in-memory SQLite)
npm run test:ui # browser smoke test of the full user flow (needs Google Chrome installed + app running on :3999)
```

To run the UI test: `PORT=3999 DATABASE_FILE=/tmp/e2e.db npm start` in one terminal (delete `/tmp/e2e.db` first), then `npm run test:ui` in another. It logs in as all three users, formats a document, imports a file, shares, verifies read-only access, triggers a save conflict and writes screenshots to `e2e/screenshots/`.

### Environment variables

| Var | Default | Notes |
|---|---|---|
| `PORT` | `3001` | |
| `DATABASE_FILE` | `server/data.db` | Use `:memory:` for a throwaway DB |
| `SESSION_SECRET` | dev default | Set in production (Render generates one) |
| `NODE_ENV` | | `production` enables secure cookies + SPA serving |

## Deploy (Render)

`render.yaml` describes a single free web service. Push to GitHub → Render Dashboard → *New → Blueprint* → pick the repo. Build is `npm ci --include=dev && npm run build`, start is `npm start`.

**Known limitation of the free tier:** the disk is ephemeral, so the SQLite file resets whenever the service redeploys or restarts after idling. Seed accounts and the welcome doc are recreated on boot. For durable storage, attach a Render persistent disk (paid) and set `DATABASE_FILE=/data/data.db`, or swap `server/src/db.ts` for Postgres.

## Project layout

```
server/src
  app.ts         Express app factory (used by tests and index.ts)
  db.ts          schema, migrations, seed data
  auth.ts        login/logout/me + requireUser middleware
  access.ts      getRole/assertRole: the single access-control gate
  routes/        documents, shares, uploads
  lib/           sanitize (HTML whitelist), convert (txt/md/docx → HTML)
server/test      API tests + .docx fixture
client/src
  pages/         Login, Dashboard, DocumentPage
  components/    Toolbar, ShareDialog, UploadButton, Header
  useAutosave.ts debounced save + conflict handling
  api.ts         typed fetch wrapper
e2e/             Playwright smoke test
docs/            ARCHITECTURE.md, AI_WORKFLOW.md, screenshots
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for design decisions and trade-offs, and [docs/AI_WORKFLOW.md](docs/AI_WORKFLOW.md) for how AI tools were used while building it.

## How close is it to the real thing?

**Rebuilt:** the everyday loop of creating, renaming, formatting, autosaving, importing, sharing with viewer/editor roles, and a dashboard of your own and shared documents.

**Not rebuilt (yet):** the parts that need a much larger system, namely real-time multi-cursor co-editing, comments, version history, export, images/tables and public links.

**Roadmap:** Yjs + WebSocket live collaboration (TipTap has first-class support), version snapshots on each save, `.docx`/PDF export, Postgres for durable hosting.
