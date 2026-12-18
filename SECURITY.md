# Security Policy

## Supported versions

Killer Sudoku is a small open-source web game. Security fixes are applied to
the latest code on the `main` branch and the live deployment; older forks,
clones, and deployments are not separately maintained.

## Reporting a vulnerability

Please **do not** open a public GitHub issue for a security problem, and do
not paste credentials, tokens, or private player data anywhere public.

Instead, report it privately to the maintainer through GitHub
([@femisowems](https://github.com/femisowems)) — for example via GitHub's
private vulnerability reporting on this repository if it is enabled, or by
contacting the maintainer directly. Include:

- What the issue is and where it occurs (page, feature, or file).
- Steps to reproduce, without including anyone's real credentials or
  private data.
- The impact you believe it has (for example, access to another player's
  account or statistics).

You should receive an acknowledgement, and fixes for confirmed issues will be
prioritised over feature work. Please give the maintainer a reasonable chance
to fix the issue before disclosing it publicly.

## Accounts and data

- Accounts and cloud-synced statistics are handled by Supabase (Auth and
  database). Passwords are managed by Supabase Auth; this app never stores
  plaintext passwords.
- The browser app only uses the Supabase public anon/publishable key
  (`VITE_SUPABASE_ANON_KEY`). That key is public by design and is bundled
  into the client; data protection depends on Supabase Row Level Security
  (RLS) policies, so reports about RLS bypasses or cross-account data access
  are especially welcome.
- A Supabase **service-role or secret key must never** be used in this
  client-side app or committed to this repository. If you ever find one
  exposed here or anywhere else in the project, treat it as compromised,
  report it privately as above, and do not use it.

## Good practice for contributors and self-hosters

- Keep your `.env` file local and uncommitted (it is git-ignored; use
  `.env.example` as the template).
- Use your own Supabase project with RLS enabled on every table that holds
  player data, and test that one account cannot read or modify another
  account's rows.
- Keep dependencies reasonably up to date and review Dependabot/CI results
  before merging.
