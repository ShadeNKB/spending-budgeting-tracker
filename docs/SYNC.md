# Cross-device sync

Sync is optional. Without it, SpendTrack keeps everything in the browser on one device and never contacts a server. With it, each device keeps a full copy and a Supabase project **you own** passes changes between them.

- [Set it up](#set-it-up) · [How it works](#how-it-works) · [Guarantees](#guarantees) · Full set-up guide: [Run your own SpendTrack](SELF_HOST.md) · Design of private sync: [PRIVATE-SYNC.md](brain/overhaul/PRIVATE-SYNC.md)

## Set it up

Sync is **optional**. Skip this section if you only use one device — your data is already saved locally and you can export JSON backups anytime.

If you do want phone ↔ laptop sync, here's the full flow:

### 0 · One-time setup (do this once, on any device)

You need your own free Supabase project. This is what stores the synced data — no third-party sees it. Plan ~20 minutes. [`docs/SELF_HOST.md`](SELF_HOST.md) has every step and what it should show; in short:

1. Sign up at [supabase.com](https://supabase.com) and create a project.
2. In the project's **SQL Editor**, run `001` to `006` from [`supabase/migrations`](../supabase/migrations) by hand, in order, each followed by the check the guide names (never `supabase db push`). On a new project they all go in at one sitting: no waiting between them.
3. From **Project Settings**, copy the **Project URL** and the **anon public** (or publishable) key.
4. Set the build settings on your host (or in `.env.local`):
   ```bash
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-or-publishable-key
   VITE_SYNC_RELAY=rpc
   ```
5. Redeploy. The app now offers sync in Settings.

Already syncing through a relay set up before migration 004? Upgrade it step by step with [the runbook](brain/sync-runbook.md) instead.

### 1 · Generate a sync code (Device A — typically your laptop)

Settings → **Sync** → **Generate sync code for this device**. The code shows masked: tap **Copy**, or **Show** to read it. On a build with the relay's sync functions (`VITE_SYNC_RELAY=rpc` or `auto`) it is a private `ST5-` code; SpendTrack older than 0.21.0 refuses it.

### 2 · Join from Device B (your phone)

Open the same site on your phone. Settings → **Sync** → paste the code under **or join an existing one** → **Join**. SpendTrack reads the synced copy and shows what joining does ("This device: 0 entries · Synced: 120 entries · After joining: about 120 entries"); tap **Join** again and your laptop's data appears on your phone. A mistyped code says "No synced data found for this code" and creates nothing.

### 3 · Use either device

Add an expense on Device A. It appears on Device B within a second via Supabase Realtime. Same in the other direction. Delete on either, it's deleted everywhere. Each device works fully offline; pending changes sync the moment connection is restored.

### 4 · Add a third device — repeat step 2

Tablet, work browser, another browser profile — join the same code in Settings → Sync. There's no device limit, and Settings → Sync → **Devices** lists every device with its version.

> **Share the code only with your own devices.** Anyone with it can change your synced data. A private sync's relay copy is encrypted and only a device with the code can read it; a plain sync's copy is not, and on a relay without the database lockdown (migration 005) anyone with the app's public key could read it. **Disconnect** keeps the code on that device for 30 days (**Reconnect** is one tap); if you lose it, copy it from another linked device. Generating a new code starts a separate sync; old buckets are pruned after 90 days if you schedule `prune_stale_sync_buckets()`.

## How it works

```mermaid
sequenceDiagram
    participant A as Device A
    participant R as Supabase relay
    participant B as Device B
    A->>A: add "Coffee 4.50" (saved locally at once)
    A->>R: push after 1.5 s of quiet (encrypted on a private sync)
    R-->>B: realtime notice
    B->>R: pull
    B->>B: decrypt, then merge field by field
    B->>R: push only what the relay lacks
    R-->>A: realtime notice
    A->>A: merge
```

- **Each device keeps a full copy.** Cloud is a relay between them.
- **Per-field merge**: an amount edited on the phone and a category changed on the laptop both survive; budgets, item picks, renames and the currency merge the same way, so a stale device cannot revert a newer change.
- **Dated deletions**: deleted entries stay deleted, and an Undo or a Restore brings them back on every device.
- **Single in-flight cycle** prevents push-during-pull races.
- **Backoff** on push failure (2 s → 60 s with jitter), paused in the background, and a check every minute while the app is open if Realtime is unavailable.
- **Realtime auto-reconnect** on `CLOSED / CHANNEL_ERROR / TIMED_OUT`, on a hashed topic.
- **Payload guard** pauses sync before a push passes 1 MB (Supabase row limit).
- **No accounts.** A private sync's copy is ciphertext. For a plain sync on a relay without migration 005, the copy is readable with the public anon key; the 122-bit UUID is what it takes to change it. Fine for a personal Supabase relay, not a hardened multi-user SaaS boundary.

## Guarantees

When sync is configured (Supabase settings plus a sync code shared between your devices):

- **Each device keeps a full copy.** Cloud is a relay between them.
- **Per-field merge** (v5 wire, additive over the v4 payload so 0.9.2 devices still read it): each field of an entry, each budget, item pick and category rename converges on its newest change; deletions are dated, so Undo and Restore travel too.
- **Pushes only when the relay lacks something** (digest compare, echo filter): two devices go quiet after one exchange, and beside a 0.9.2 device there is no ping-pong.
- **1.5 s quiet push** on local changes (5 s at most), and at once (with `keepalive`) when the app goes to the background; a pending outbox survives reloads and crashes.
- **Realtime on a hashed topic** (never the code itself): Broadcast between 0.11 devices plus `postgres_changes`, an echo filter and a storm breaker. Only visible tabs subscribe; while visible the app also checks every minute (every 5 minutes while live), and a check that finds the same `updated_at` downloads nothing.
- **Join never creates**: a code is validated before any request, previewed (exact counts, nothing saved), and a code with no synced copy creates nothing.
- **Device registry**: every push carries this device's entry (its version, relay mode, last seen); Settings → Sync lists the devices and says when all of them run this build.
- **Mass-removal guard**: a large removal from another device is snapshotted first and offered back with Undo.
- **Single in-flight cycle** (with a cross-tab lock) prevents push-during-pull races; compare-and-set writes (behind `VITE_SYNC_CAS=on`) stop two crossing pushes from overwriting each other.
- **Backoff** on push failure (2 s × 2ⁿ⁻¹, cap 60 s, ±20 % jitter), paused while hidden or offline; resets on success, `online` and coming back to the app.
- **Payload guard** pauses sync before a push passes 1 MB (Supabase row limit), with a clear message and a size meter from 70 %.
- **Private sync** (0.21.0, where `VITE_SYNC_RELAY=auto` or `rpc`, or `VITE_SYNC_CAS=on`): **Generate** makes an `ST5-` code; each device encrypts what it sends (AES-GCM-256, key derived from the code with HKDF-SHA256, both built into the browser), and the relay row sits under an id derived from the code, never the code. A sync made before that, or on a build without those settings, is a plain sync and is not encrypted.
- **No accounts.** The anon key is public. After the table lockdown (migration 005) it can only call the relay's three sync functions, which need a row id; on a relay without it, the table grants broad anon access and anyone with the key can read a plain sync's copy. A new project set up with [the guide](SELF_HOST.md) is locked down from the start. Do not treat this model as hardened multi-user SaaS security ([`supabase/README.md`](../supabase/README.md) lists its known limits).

The merge logic is in [`src/data/core`](../src/data/core), the cycle in [`src/stores/syncEngine.ts`](../src/stores/syncEngine.ts), and the transport in [`src/services/syncService.ts`](../src/services/syncService.ts).
