# Contributing

Thanks for taking a look at SpendTrack. The project is intentionally small, local-first, and focused on daily spending clarity. New here? Read the [architecture tour](docs/ARCHITECTURE.md) first; the [documentation index](docs/README.md) lists the rest. Everyone follows the [code of conduct](CODE_OF_CONDUCT.md).

## Principles

- Keep the app fast and simple.
- Preserve local-first privacy.
- Improve real user workflows before adding new surface area.
- Prefer clear TypeScript and small components.
- Avoid broad refactors unless they remove real complexity.

## Local Setup

```bash
npm ci
npm run dev
```

Optional cloud sync needs a local `.env.local` with `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` and `VITE_SYNC_RELAY=rpc`, plus the SQL in `supabase/migrations/` applied by hand, in order, to your own Supabase project (see [`docs/SELF_HOST.md`](docs/SELF_HOST.md); never `supabase db push`). Leave those variables unset when you only need local-first behavior.

Use Node 22 (`.nvmrc`). The tools need 20.19 or newer on Node 20, or 22.13 or newer on Node 22.

## Before you open a pull request

```bash
npm run verify       # most of what CI's Validate job runs, in order
npm run a11y         # UI changes: axe and keyboard checks (npx playwright install first)
npm run e2e:data     # data or sync changes: this build beside older releases (see below)
```

CI's Validate also runs the unit suite in two more time zones, a production dependency audit and a check on the Playwright image. `npm run e2e:data` builds old releases from their tags, so it needs a full clone (`git fetch --tags`) and, for 0.9.2, that release's dependencies in a folder named by `ST5_E2E_V092_MODULES` (the header of [`scripts/build-mixed.mjs`](scripts/build-mixed.mjs) says how). No set-up? CI runs it for you when data or sync files change ([`e2e-data.yml`](.github/workflows/e2e-data.yml)).

`npm run hooks:install` adds a pre-commit hook that refuses personal backups. Open pull requests against `main`; CI runs on every one, and Validate, the simulation and the browser tests must be green before it merges.

## Branches, titles and commits

- Branch: `<type>/<short-description>`, for example `fix/ledger-total` or `docs/sync-guide`.
- Title: [Conventional Commits](https://www.conventionalcommits.org) with a scope, for example `fix(sync): ...`. Pull requests are squash-merged, so the title becomes the commit.
- A release bumps `version` in `package.json`, adds a [changelog](CHANGELOG.md) entry and is tagged `v<version>`.

## Where things are

| You want to change               | Look in                                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| How a line of text is read       | `src/utils/parseExpense.ts`                                                                          |
| A total, chart or forecast       | `src/lib/analytics.ts`, `src/utils/insights.ts`                                                      |
| What is stored, merged or undone | `src/data/core`, `src/data/local` (read [what must not break](docs/brain/OPERATING-MANUAL.md) first) |
| Sync                             | `src/stores/syncEngine.ts`, `src/services/syncService.ts`, [docs/SYNC.md](docs/SYNC.md)              |
| A screen                         | `src/features/<screen>`, primitives in `src/ui`                                                      |
| The relay's SQL                  | `supabase/` (applied by hand, never `supabase db push`)                                              |

## Pull Requests

Good pull requests usually include:

- a clear problem statement
- screenshots or screen recordings for UI changes
- notes on data/storage impact
- test coverage when behavior changes

## Data Safety

Do not commit real spending exports, `.env` files, browser profiles, screenshots with sensitive data, or generated local backups.

The repo ignores `spendtrack-backup-*.json` by default.
