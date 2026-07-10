# Lexus Padel Open 2026 — Live Dashboard

A single-file live tournament dashboard for the Lexus Padel Open at Artura.
Schedule, brackets, group standings, and a scoring desk — all in one page,
synced live to every viewer via Firebase.

## Deploy

Hosted on **Netlify**, auto-deploying from this repo's `main` branch.
No build step — Netlify serves `index.html` from the root (see `netlify.toml`).

Any commit to `main` redeploys automatically in ~30 seconds.

## How it works

- **Spectators / players / fans:** open the site URL — live, read-only view of
  Schedule, Bracket, and Groups. Updates in real time as the desk scores.
- **Scoring desk:** open the URL → **Desk** → PIN `2626` → score matches.
  Each result syncs to everyone within ~1 second.
- **Status dot** (header): green = live & synced · red = reconnecting · grey = local only.

## Live sync

Uses **Firebase Realtime Database** as the shared source of truth. Config lives
in the `FIREBASE_CONFIG` block near the top of the script in `index.html`.
The Firebase web API key is a public identifier, not a secret — access is
governed by the database rules.

## Updating

Edit `index.html`, commit to `main`, and Netlify redeploys itself.

## Backups

The footer has **Back up results** (downloads a JSON snapshot) and **Restore**.
Take a backup at the end of each competition day as a safety net.
