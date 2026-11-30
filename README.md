<div align="center">

<img src="public/favicon.svg" alt="" width="72" height="72" />

# SpendTrack

**Type `coffee 4.50 yesterday`. Know where your money goes.**

A spending tracker that lives on your device, works offline, and syncs between your phone and laptop with end-to-end encryption, if you want it to.

[![CI](https://github.com/ShadeNKB/spending-budgeting-tracker/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ShadeNKB/spending-budgeting-tracker/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/ShadeNKB/spending-budgeting-tracker?label=release&color=0e7490)](https://github.com/ShadeNKB/spending-budgeting-tracker/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-0e7490)](LICENSE)
![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178c6)
![React 19](https://img.shields.io/badge/React-19-149eca)
![Installable PWA](https://img.shields.io/badge/PWA-installable-5a0fc8)

[**Try the live demo**](https://spendtrack-demo.vercel.app) · [Run your own](docs/SELF_HOST.md) · [User guide](docs/USER_GUIDE.md) · [Architecture](docs/ARCHITECTURE.md) · [Changelog](CHANGELOG.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png" />
  <img src="docs/assets/hero-light.png" alt="SpendTrack's Pulse screen on a laptop and a phone: month total, pace ring, 30-day trend, top categories and activity heatmap (sample data)" width="100%" />
</picture>

</div>

## Why it exists

Most finance apps want an account, your bank login and a subscription, and then you stop opening them. SpendTrack does one job: **log an expense in one line, and show at once whether the month is on track.** There is no account, no analytics and no server in the way. Your data stays in your browser unless you turn on sync, which runs through a database you own.

<div align="center">
  <img src="docs/assets/quick-add.gif" alt="Typing 'chicken rice 4.50 yesterday' into the quick bar: the amount and date are picked out as you type, then the entry is added with an Undo" width="820" />
  <br /><sub>One line in, with the amount and the date read as you type. Every change can be undone.</sub>
</div>

## What it does

|                             |                                                                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Quick entry**             | One line of plain English becomes an amount, a date and a category. Income and refunds too.                          |
| **Pulse**                   | Month total, pace ring, what is left to spend, 30-day trend, top categories, 14-week heatmap, budget against actual. |
| **Ledger**                  | Search, filter, edit, swipe, undo. Filters live in the URL. Long lists are virtualised.                              |
| **Insights**                | Recurring charges and the ones due soon, a 14-day forecast, week-on-week changes, budget warnings.                   |
| **Budgets**                 | Per category, for the whole month, or marked "not spending" for money you only move.                                 |
| **Offline and installable** | A PWA on iPhone, Android and desktop. Light, dark and system themes. Eight currencies.                               |
| **Your data**               | JSON and CSV export, import with a preview, undo, snapshots before mass removals and imports, a recovery centre.     |
| **Private sync (optional)** | Pair devices with one code. Encrypted on the device with AES-GCM-256. The relay stores only ciphertext.              |

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/phone-dark.png" />
  <img src="docs/assets/phone-light.png" alt="Four phone screens: Pulse, the Add sheet, Ledger and Insights (sample data)" width="100%" />
</picture>
</div>

<details>
<summary><b>Desktop screens</b></summary>
<br />

| Pulse                                                        | Ledger                                                         | Insights                                                           |
| ------------------------------------------------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| <img src="docs/assets/pulse.png" alt="Pulse on a desktop" /> | <img src="docs/assets/ledger.png" alt="Ledger on a desktop" /> | <img src="docs/assets/insights.png" alt="Insights on a desktop" /> |

</details>

## Try it

- **In the browser:** open the [demo](https://spendtrack-demo.vercel.app). It starts with sample data, and what you change stays on your device. Sync needs a database of your own, so it does not work in the demo.
- **On your phone:** open the demo, then Share › **Add to Home Screen** (Safari) or **Install app** (Chrome). **Settings › Backup › Clear sample data** makes it yours.
- **Your own copy:** needs Node 20.19 or 22.13 or newer.

```bash
git clone https://github.com/ShadeNKB/spending-budgeting-tracker.git
cd spending-budgeting-tracker
npm ci
npm run dev        # http://localhost:5173, no settings needed
```

Deploy the `dist/` folder from `npm run build` to any static host. To sync your devices, set up a free Supabase project: [Run your own SpendTrack](docs/SELF_HOST.md) has every step and what each one should show.

## How it is built

```mermaid
flowchart LR
  UI["Screens<br/>Pulse · Ledger · Insights · Settings"] --> ST["Zustand stores<br/>(thin facades)"]
  ST --> EN["Data engine<br/>validated ops · undo · merge · migration"]
  EN --> LS[("localStorage<br/>one checked envelope<br/>+ rollback copy")]
  EN -. opt-in .-> SY["Sync engine<br/>(lazy chunk)"]
  SY -. "encrypted on the device" .-> RL[("Your Supabase relay<br/>ciphertext only")]
  RL -. realtime .-> SY
```

The interesting parts, and why they are the way they are:

| Decision                                        | Why                                                                                                              | Where                                                    |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **The device is the source of truth**           | No server in the hot path: every action is saved locally first, and the app opens offline.                       | [Architecture](docs/ARCHITECTURE.md)                     |
| **Per-field merge with a hybrid logical clock** | Change the amount on your phone and the category on your laptop, and both survive. Deletes and undos travel too. | [`src/data/core`](src/data/core)                         |
| **Private sync without accounts**               | One code derives the key (HKDF-SHA256) and the row id. The database never sees the code or the data.             | [Design](docs/brain/overhaul/PRIVATE-SYNC.md)            |
| **A failure is shown, not swallowed**           | Checked writes, quarantine instead of deletion, snapshots, a recovery ladder, storage-full handling.             | [`src/data/local`](src/data/local)                       |
| **The calendar day is the truth**               | Dates are the owner's day, not a UTC instant, so a purchase never moves to another day across time zones.        | [`dates.ts`](src/data/core/dates.ts)                     |
| **Size is a budget, not a hope**                | CI fails when JS, CSS or startup weight passes its limit. There is no animation library for that reason.         | [`check-bundle-size.mjs`](scripts/check-bundle-size.mjs) |

More: [Architecture](docs/ARCHITECTURE.md) · [Sync](docs/SYNC.md) · [Tech stack](docs/engineering/tech-stack.md)

## How it is tested

Every pull request runs all of this. Validate (marked V), the simulation and the browser tests must be green before anything merges. The numbers are from [this run on `main`](https://github.com/ShadeNKB/spending-budgeting-tracker/actions/runs/46337197803) (30 Nov 2026).

| Gate                         | What it proves                                                                                                                         | Result                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Unit and component tests (V) | 217 files, the whole suite run in three time zones (UTC+8, UTC−10, UTC+14)                                                             | 4,581 passed                                    |
| Data-engine simulation       | The data layer's 816 tests again (they are in the 4,581), with its simulated devices at 150 fixed seeds                                | 816 passed                                      |
| Browser tests                | Chromium and iPhone WebKit against the production build, with axe accessibility and keyboard checks                                    | 633 passed, 1 on a retry, 60 skipped by project |
| Sync on real Postgres (V)    | The relay's SQL and permissions, run on PGlite inside the unit suite                                                                   | included above                                  |
| Size budgets (V)             | All JS without sync: 687.9 of 740 KB, uncompressed. Built with sync: 979.6 KB in lazy parts, where the startup part has its own budget | within budget                                   |
| Static checks (V)            | TypeScript strict, ESLint with zero warnings, Prettier, production dependency audit, no tracked backups                                | clean                                           |

```bash
npm run verify     # typecheck, lint, format, unit tests, build, size budgets, smoke
npm run e2e        # Playwright: Chromium and iPhone WebKit, with the accessibility gate
npm run e2e:data   # this build syncing beside archived older releases (needs set-up: see CONTRIBUTING)
```

## Built with

React 19 · TypeScript (strict) · Vite · Zustand · Tailwind CSS · React Router · Supabase (optional) · Workbox · Vitest · Playwright and axe-core · PGlite · GitHub Actions · Vercel

<details>
<summary><b>Project structure</b></summary>

```text
src/
  app/          shell, routing, banners, service-worker updates
  data/         the data engine: core (pure merge and ops), local (storage), sync
  features/     one folder per surface: pulse, ledger, insights, entry, settings
  stores/       Zustand stores and the sync engine
  services/     the one safe storage writer, the sync transport
  ui/           primitives, motion and overlay helpers
  lib/ utils/   analytics, formatting, natural-language parsing
  __tests__/    shared harnesses: fake relay, Postgres relay, old clients
e2e/            Playwright specs, the accessibility gate, the mixed-version gate
supabase/       relay migrations, rollbacks and their checks
scripts/        size budgets, guards, mutation suites, smoke test
docs/           guides, architecture, engineering notes
```

</details>

## Documentation

| For              | Read                                                                                                                                    |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Using it         | [User guide](docs/USER_GUIDE.md) · [FAQ and troubleshooting](docs/FAQ.md)                                                               |
| Running it       | [Run your own](docs/SELF_HOST.md) · [Cross-device sync](docs/SYNC.md)                                                                   |
| Understanding it | [Architecture](docs/ARCHITECTURE.md) · [Private sync design](docs/brain/overhaul/PRIVATE-SYNC.md) · [All documentation](docs/README.md) |
| Changing it      | [Contributing](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)                                                     |
| Trusting it      | [Security policy](SECURITY.md) · [Known limits](docs/SELF_HOST.md#3-what-you-get-and-what-you-dont)                                     |

## Contributing

Issues and pull requests are welcome: start with [CONTRIBUTING.md](CONTRIBUTING.md), and please follow the [code of conduct](CODE_OF_CONDUCT.md). Never put real spending data in an issue or a screenshot. Security problems go through a [private report](SECURITY.md).

## Acknowledgements

SpendTrack stands on open source: [React](https://react.dev), [Vite](https://vite.dev), [Zustand](https://zustand.docs.pmnd.rs), [Tailwind CSS](https://tailwindcss.com), [Supabase](https://supabase.com), [TanStack Virtual](https://tanstack.com/virtual), [Fuse.js](https://www.fusejs.io), [date-fns](https://date-fns.org), [Lucide](https://lucide.dev), [Vitest](https://vitest.dev), [Playwright](https://playwright.dev) and [axe-core](https://github.com/dequelabs/axe-core). Type is set in [IBM Plex Sans](https://github.com/IBM/plex) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/), both under the SIL Open Font License.

## License

[MIT](LICENSE) © 2026 Ng Kee Boon ([ShadeNKB](https://github.com/ShadeNKB)). The screenshots show sample data.
