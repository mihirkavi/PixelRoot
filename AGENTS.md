# Agent guide: PixelRoot

Research on sensor-level image provenance, plus a console to register and verify images. See [`README.md`](README.md).

## Commands

- Install: `npm install` and `npm --prefix client install`
- Run: `npm run dev`
- Tests: `npm test`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Paper numbers must match the experiment results: never edit a result by hand.

## Folders

- `assets/`: Images used by the README.
- `client/`: Vite and React console, with its own `package.json`.
- `paper/`: The PixelRoot paper: LaTeX, Markdown and PDF versions.
- `reports/`: Reviews of the paper and landscape reports.
- `research_notes/`: Background research, one folder per topic.
- `server/`: Node server: image registration, verification and storage, with tests alongside.

Each has its own `AGENTS.md`, as do their subfolders.
