# FAQ and troubleshooting

- [Questions](#questions)
- [Troubleshooting](#troubleshooting)

## Questions

<details>
<summary><b>Do I need an account?</b></summary>
<br/>
No. SpendTrack has no built-in account system. Sync is opt-in and runs against <i>your own</i> Supabase project — you own the data, end-to-end.
</details>

<details>
<summary><b>Where is my data stored?</b></summary>
<br/>
By default: in your browser's <code>localStorage</code> on the device you're using. Nothing leaves the device. If you opt into sync, a copy is also stored in your Supabase project's <code>sync_buckets</code> table: for a plain sync, under a row keyed by your sync code; for a private sync, encrypted on the device, under an id derived from the code.
</details>

<details>
<summary><b>What happens if I edit on two devices at the same time?</b></summary>
<br/>
Each field of an entry (name, amount, category, date, notes) carries its own stamp, and the newer change wins per field, so an amount edited on one device and a category changed on the other both survive. Deletions are dated, so a deleted entry does not come back, and an Undo or a Restore travels too.
</details>

<details>
<summary><b>What if I'm offline?</b></summary>
<br/>
The app works fully offline — every action writes to <code>localStorage</code> immediately. Cloud sync waits patiently. The moment you're online again, queued changes push and any remote changes merge in.
</details>

<details>
<summary><b>What if I lose my sync code?</b></summary>
<br/>
Copy it from another linked device (Settings → Sync → <b>Copy</b>, or <b>Show</b>). A device you disconnected remembers it for 30 days and offers <b>Reconnect</b>. Generating a new code starts a separate sync; the old bucket stays in your Supabase project until <code>prune_stale_sync_buckets()</code> removes it (90 days, if you scheduled it).
</details>

<details>
<summary><b>Can I install it on my phone like a real app?</b></summary>
<br/>
Yes — it's a PWA. <b>iOS:</b> open the site in Safari → Share → <i>Add to Home Screen</i>. <b>Android:</b> Chrome menu → <i>Install app</i>. The installed version runs fullscreen, has its own home-screen icon, and works offline exactly like a native app.
</details>

<details>
<summary><b>Does this work on multiple platforms? (iOS / Android / desktop)</b></summary>
<br/>
Yes. One codebase, every platform. The PWA is installable from any modern browser; sync works the same across all of them.
</details>

<details>
<summary><b>How do I move my data to a new browser without sync?</b></summary>
<br/>
Settings → Backup → <b>Download JSON backup</b>. On the new browser, Settings → Backup → <b>Import JSON backup</b>, check the preview, then <b>Restore</b>. Categories, budgets, item picks and expenses transfer in full, and Restore never deletes anything already there.
</details>

<details>
<summary><b>Can I switch themes or change the currency?</b></summary>
<br/>
Yes. Settings → <b>Appearance</b> offers <b>Light</b>, <b>Dark</b>, and <b>System</b> (follows your OS). The palette is warm and soft, and stays WCAG-AA legible in both themes. Currency is a separate setting with 8 options (USD, SGD, EUR, GBP, JPY, AUD, CAD, and more) — amounts reformat instantly everywhere.
</details>

<details>
<summary><b>Is my data encrypted?</b></summary>
<br/>
In transit (HTTPS to Supabase): yes. In <code>localStorage</code>: no, it's plain JSON. On the relay: a private sync (0.21.0, on the relay's sync functions) is encrypted on the device and only a device with the code can read it; a plain sync is plain JSON, and on a relay without migration 005 anyone with this app's public key could read it. Your sync code is what it takes to change it, so share it only with your own devices.
</details>

## Troubleshooting

<details>
<summary><b>"Sync failed" — what now?</b></summary>
<br/>
The pill in the top bar is tappable when sync fails. Tap it to retry. Local data is always safe — the failure only means the cloud copy is behind. The app also retries automatically with exponential backoff.
</details>

<details>
<summary><b>I generated a sync code but my phone says "Could not reach sync server"</b></summary>
<br/>

1. Confirm both devices run a build with <code>VITE_SUPABASE_URL</code>, <code>VITE_SUPABASE_ANON_KEY</code> and <code>VITE_SYNC_RELAY</code> set, with the same values (they are read at build time: redeploy after a change).
2. Run <code>supabase/checks/000_preflight_readonly.sql</code> in the SQL editor: its verdict must be <code>GO</code> and its <code>stage</code> <code>005 applied</code> (or <code>004 applied</code>). After 005 the table refuses the public key, so a build without <code>VITE_SYNC_RELAY</code> (and any SpendTrack older than 0.11.0) says "The sync server refused access." Never turn RLS on by hand. <a href="SELF_HOST.md#5-troubleshooting">The guide's troubleshooting</a> explains each message.
3. Reload both devices. The Supabase JS SDK is lazy-loaded only when sync is configured, so an offline cold start looks like silent failure — a refresh re-triggers the load.
</details>

<details>
<summary><b>"Not saved: storage is full · Download a backup"</b></summary>
<br/>
Browser <code>localStorage</code> caps around 5–10 MB. SpendTrack catches the quota error, never shows "Saved" for a change it could not keep, and retries. Download a JSON backup first; then delete entries you no longer need in the Ledger, or move to a different browser profile and import the backup there.
</details>

<details>
<summary><b>The app feels stale after I deploy a new version</b></summary>
<br/>
A new version installs in the background and waits: the app shows a banner, and the update applies when you accept it. If no banner shows, hard reload (Ctrl+Shift+R / Cmd+Shift+R), or close and reopen the installed PWA.
</details>

<details>
<summary><b>Pulse / Insights flash blank momentarily?</b></summary>
<br/>
This was a real bug fixed in v0.5.0 (PR #9). If you see it on the deployed site, you may be on a cached old SW — hard reload to pick up the fix.
</details>
