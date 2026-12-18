# Contributing to Killer Sudoku

Thanks for your interest in Killer Sudoku — a React/Vite implementation of the
cage-sum variant of Sudoku, with Supabase accounts and cloud-synced stats.
Bug reports, puzzle-logic fixes, accessibility improvements, and UI polish
are all welcome.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) before taking part.

## Before you start

- **Bugs and ideas:** open a GitHub issue describing what happened, what you
  expected, and how to reproduce it (difficulty, browser/device, and steps
  help a lot). A screenshot of the board is welcome — but never paste
  credentials, API keys, tokens, or private account data into an issue.
- **Security issues:** do not open a public issue. See
  [SECURITY.md](SECURITY.md).
- **Accessibility issues:** see [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Local setup

You will need Node.js 18 (the version CI uses) and npm.

```bash
git clone https://github.com/femisowems/killer-sudoku-project.git
cd killer-sudoku-project
npm install
cp .env.example .env   # then fill in your own Supabase values
npm run dev
```

The app expects a Supabase project for accounts and synced statistics. Get
your project URL and public anon/publishable key from the Supabase dashboard
(Settings → API) and put them in `.env` as described in `.env.example`.
Never commit `.env`, and never use a Supabase service-role or secret key in
this client-side app — only the public anon/publishable key, protected by
Row Level Security.

## Checks

Run these before opening a pull request — CI runs the same commands:

```bash
npm test        # Vitest
npm run lint    # ESLint
npm run build   # Vite production build
```

Puzzle logic (generation, cage layout, solving, validation) lives in
`src/logic/` with colocated `*.test.js` files. If you change cage
generation, difficulty scaling, or validation rules, please add or update
tests covering the change — for example, that cages sum correctly, digits do
not repeat inside a cage, and generated puzzles stay solvable.

## Branch and pull request workflow

- Do not push directly to `main`. Create a short-lived branch for your change,
  named like `feature/<slug>`, `fix/<slug>`, or `docs/<slug>`.
- Keep each pull request focused on one change, with a clear title and a
  description of what changed and how you tested it.
- Make sure tests, lint, and build pass; CI must be green before merging.
- Branches are deleted once their pull request merges.

### Copilot co-author trailer

Commits in this project carry a Copilot co-author trailer. Please include it
on your commits:

```
Co-authored-by: Copilot <copilot@github.com>
```

For example:

```bash
git commit -m "Fix cage sum validation for single-cell cages" \
  -m "Co-authored-by: Copilot <copilot@github.com>"
```

No Copilot subscription is needed for the trailer.

## Style notes

- Follow the existing code style (Prettier config is in `.prettierrc`;
  ESLint config is in `eslint.config.js`).
- Prefer small, readable components; game state lives in the context/hooks
  under `src/context/` and `src/hooks/`.
- Keep the game playable by keyboard and readable at small sizes where you
  can — see [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Licence

By contributing, you agree that your contributions will be licensed under the
[MIT License](LICENSE).
