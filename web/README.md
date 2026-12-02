# Oppserve

A discovery-first catalogue for public research opportunities across cultural heritage. Local preview cards are illustrative; they have not been verified against live sources.

## Local setup

```powershell
cd D:\Github\GEM-Oppserve\web
npm install
npm run dev:ui
```

The full app is a React + TypeScript + Vite single-page interface wired to Cloudflare's Vite plugin and Worker entry point. It requests the public catalogue from `GET /api/catalogue` without sending reader preferences. Readers may separately opt in to anonymous shared save counts; the browser stores a random token and the Worker stores only a one-way per-opportunity digest. Preferences and the shortlist remain local. Admins can mark a published opportunity as verified by an Oppserve administrator; this does not imply GEM endorsement. In local development only, the app falls back to a clearly labeled fictional catalogue. `npm run dev` starts the Cloudflare local runtime; `npm run dev:ui` is a frontend-only preview without Worker routes or Cloudflare bindings. `npm run build` creates the production bundle.

For the isolated D1 path, `npm run db:migrate:local` applies the checked-in migrations to Wrangler's local database and `npm run dev:d1` selects `wrangler.local.jsonc`, which binds `CATALOGUE_DB` to local-only storage. The command pins local persistence to ignored `.wrangler/local-d1` and includes `--local`; never use this file for deployment. Local D1 workflow checks use disposable databases.

A separate SQLite-level schema check applied the initial five migrations to `.wrangler/schema-validation.sqlite` with Node's built-in SQLite module. Current schema validation uses the disposable D1 workflow smoke scripts and all 18 checked-in migrations. Local checks do not validate Cloudflare hosted D1 behavior.

## First prototype slice

- First visit asks for broad fields, then interests and opportunity formats.
- Choices and saved opportunities are stored in this browser only (`localStorage`). Shared save counts require a separate opt-in. No reader account, preference API, external font request, or analytics is connected.
- Explore is the primary view. Browse/search and a saved shortlist are secondary.
- Opportunity details show the funding/support status and explain uncertainty. All records are synthetic examples; no source has been checked.

## Current development note

Deployment is authorized but currently blocked because Wrangler reports that it is unauthenticated. No hosted database, production OAuth origin, or production secrets are configured. The initial deployment must keep crawling, AI inference, and Telegram delivery disabled. See `../docs/BUILD_RUNBOOK.md` and `../docs/PILOT_READINESS.md` for current gates.
