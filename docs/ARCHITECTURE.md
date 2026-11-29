# Architecture

SpendTrack is a browser app with no backend of its own. Everything a screen shows comes from a data engine that owns one document in the browser's storage. Sync is an optional layer on top of that engine. This page is the tour; [tech-stack.md](engineering/tech-stack.md) is the reference.

## The layers

```mermaid
flowchart TB
  subgraph Browser
    direction TB
    S["Screens: Pulse, Ledger, Insights, Settings<br/><code>src/features</code>"]
    Z["Stores: expenses, sync, UI<br/><code>src/stores</code>"]
    subgraph Engine["Data engine (lazy chunk, preloaded at boot)"]
      C["Core: pure functions<br/>ops, merge, codec, clock, dates<br/><code>src/data/core</code>"]
      L["Local: storage, undo, recovery, migration<br/><code>src/data/local</code>"]
    end
    Y["Sync engine (loaded on first use)<br/><code>src/stores/syncEngine.ts</code>"]
    D[("localStorage<br/><code>st5:db</code>")]
  end
  R[("Supabase relay<br/><code>supabase/migrations</code>")]
  S --> Z --> L --> D
  L --> C
  Z -. opt-in .-> Y
  Y --> C
  Y <-. "ciphertext, HTTPS + realtime" .-> R
```

| Layer        | Knows about                    | Never knows about                                     |
| ------------ | ------------------------------ | ----------------------------------------------------- |
| Screens      | the store's views and actions  | how a change is stored or merged                      |
| Stores       | the engine's actions and views | how a change is saved or merged                       |
| Core         | plain data in, plain data out  | storage, the DOM, the clock on the wall               |
| Local engine | storage and other tabs         | the network                                           |
| Sync engine  | the core, the code and its key | the database's tables (it goes through the transport) |
| Transport    | the relay row and realtime     | what a payload means: it never reads one              |

The core has no I/O, so the same code runs in the app, in the unit tests and in a simulator that drives several devices at once.

## What happens when you add an expense

```mermaid
sequenceDiagram
  participant U as You
  participant P as Parser
  participant E as Data engine
  participant S as localStorage
  participant Y as Sync engine
  U->>P: "grab 12 yesterday"
  P-->>U: pills: Grab, 12.00, Transportation, 28 Nov
  U->>E: add
  E->>E: validate, stamp each field, record the undo
  E->>S: write one checked envelope
  E-->>U: new totals, "Added" with Undo
  E-->>Y: (only if sync is on) something changed
  Y->>Y: wait for 1.5 s of quiet, push only what the relay lacks
```

## The document

Each expense is a record of six registers (name, amount, category, date with day, notes, extras). Every register carries its own stamp from a hybrid logical clock, so two devices that change different fields of the same entry both keep their change, and two that change the same field agree on the newest. Deletions are dated tombstones; categories, renames, budgets and preferences merge the same way. The tests hold the laws: merging is commutative and idempotent, and associative apart from a category rename in flight ([laws.test.ts](../src/data/__tests__/props/laws.test.ts)), and a stale device cannot undo a newer change.

**Dates.** An entry stores the owner's calendar day. It is never derived again from an instant, so a purchase made at 11 pm stays on that day in every time zone. The unit suite runs in UTC+8, UTC−10 and UTC+14 to keep it so.

**Storage.** One envelope with a digest, written through on every change, plus a rollback copy an older release can still read. Anything unreadable is set aside under "Needs attention" and never deleted. A snapshot is taken before a mass removal, a delete-all and an import; a single delete or edit can be undone. Two open tabs merge.

## Sync

A relay row holds one encrypted copy. Each device pulls it, merges it into its own copy, and pushes only when the relay lacks something. On a private sync, one `ST5-` code is the only secret: HKDF-SHA256 derives both the AES-GCM-256 key and the row's id from it, with the browser's own WebCrypto. The relay sees an id and ciphertext. The SQL exposes three functions and no table access.

[Cross-device sync](SYNC.md) explains the behaviour, [PRIVATE-SYNC.md](brain/overhaul/PRIVATE-SYNC.md) is the design, and [supabase/README.md](../supabase/README.md) lists the relay's known limits.

## Fast, and kept fast

- The first paint needs only the shell. Ledger, Insights, Settings, the palette, the Add sheet and the sync engine are separate chunks.
- `npm run size` limits all JS and CSS. `npm run size:relay` limits what loads at startup, and fails if sync code leaks into it.
- Motion is CSS and the Web Animations API. Springs are sampled into `linear()` tokens, so there is no animation library to load.
- The service worker precaches the build, and an update waits until you accept it.

## Kept correct

| What is held                                                              | By                                                                                          |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Merging gives the same result in any order, and twice is the same as once | Property tests: [laws.test.ts](../src/data/__tests__/props/laws.test.ts)                    |
| Simulated devices that edit, crash, go offline and merge end up the same  | The simulator, over fixed seeds: [sim](../src/data/__tests__/sim)                           |
| The sync engine loses no write, beside older releases too                 | A fake relay, frozen old clients and real old builds: [e2e/data-engine](../e2e/data-engine) |
| The relay's SQL refuses what it should                                    | The migrations on a real Postgres (PGlite): [sql](../src/__tests__/sql)                     |
| A broken change is noticed                                                | Mutation suites that must turn tests red: [mutate-core.mjs](../scripts/mutate-core.mjs)     |
| A day never moves                                                         | The whole unit suite in UTC+8, UTC−10 and UTC+14                                            |
| Every screen can be used by keyboard and screen reader                    | axe and keyboard specs: [e2e](../e2e)                                                       |

## Decisions worth knowing

| Decision                           | Alternative                     | Why this one                                                                                                                                                    |
| ---------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Local-first storage in the browser | A hosted database               | Nothing to sign in to, nothing to wait for, and it works on a plane.                                                                                            |
| Own per-field merge                | A CRDT library (Automerge, Yjs) | Considered and turned down in the [2026 audit](brain/overhaul/FINDINGS.md): six registers and tombstones are enough for a ledger, and the size budget is tight. |
| A pairing code, no accounts        | Email sign-in                   | Nothing to breach, nothing to reset, and no personal details anywhere. The price: lose the code on every device and the copy on the relay is unreadable.        |
| Supabase as a relay only           | A custom server                 | Postgres and realtime without running anything. The relay could be swapped, because it never reads the data.                                                    |
| PWA                                | Native apps                     | One codebase for iPhone, Android and desktop, installable without a store.                                                                                      |
