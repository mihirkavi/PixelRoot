# AGENTS.md

Image provenance registration/verification console: Express 5 API + React 19/Vite client. Blockchain receipts are simulated. See [README.md](README.md).

## Commands (npm; root and `client/` have separate package.json)
- `npm install && npm --prefix client install`
- `npm run dev` - API (`node server/index.js`, port 5000) + Vite client (port 5173, proxies `/api` and `/uploads` to 5000)
- `npm run build` (client -> `client/dist/`); `npm start` (server only)
- `npm test` - `node --test server/*.test.js`
- No linter, no CI.

## Map
- `server/index.js` - Express routes (`/api/health`, `register`, `verify`, `images`, `stats`); `server/pixelroot.js` - embedding/hash algorithm (default `v2`, legacy `v1` still verifiable); `server/store.js` - Postgres or local JSON store; `server/config.js` - env config; `server/pixelroot.test.js` - tests.
- `client/src/` - React app. `assets/brand/` - logo.
- `paper/` - LaTeX paper (`pixelroot.tex`, `pixelroot_tifs.tex`, `references.bib`, `make_markdown.py`), `contracts/`, `experiments/`, `submission/`. `reports/`, `research_notes/` - reviews and literature notes.
- `PixelRoot.docx`, `replit.md` - background/legacy docs (`replit.md` lists stale files such as `server/db.js`).

## Do not read
- `node_modules/`, `client/node_modules/`, `client/dist/`, `package-lock.json`, `client/package-lock.json`.
- `paper/*.pdf`, `paper/*.log`, `paper/figures/`, `tmp/`, `uploads/`, `research_notes/`, `reports/` unless the task is about the paper.

## Gotchas
- Env vars by name: `DATABASE_URL` (optional; absent -> local JSON store, gitignored `server/data/*.json`), `PORT`, `HOST`. `.env*` is gitignored; never commit it.
- `uploads/` is gitignored runtime storage.

Workspace rules: see ../AGENTS.md.
