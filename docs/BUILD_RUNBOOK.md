# GEM-Oppserve Build Runbook

**Purpose:** Turn the approved design in IMPLEMENTATION_PLAN.md into an ordered, reviewable build that an executor can follow and check against the design.
**Repository:** D:\Github\GEM-Oppserve
**Current state (2026-12-03):** The app includes opt-in anonymous shared save counts, an administrator-controlled verification mark, and an aggregate daily write guard for interest marks. The public API returns active counts and admin-verification status. D1 stores only a per-opportunity SHA-256 digest for each opt-in mark; additions pause when a new mark would exceed 70% of the default 1,000-mark daily cap. The admin resource panel shows aggregate usage. Removals and private local saves remain available. Migration 0019 tolerates migration-first rollout and initializes aggregate usage on legacy inserts; marks from before the migration have no timestamp for budget backfill. The administrator verification route is restricted to administrator capability and audits changes. All 19 migrations apply in isolated local D1. All six workflow smoke suites pass against disposable D1. Public GitHub `main` contains the source and source-check note; the daily-budget, admin-meter, and migration-compatibility changes are prepared locally. Wrangler OAuth timed out without authorization; no production resource or deployment has been created. The owner authorized a free, no-card deployment. Stop if account setup requires payment details or a paid plan. No production D1 ID, Google client/HMAC secrets, production OAuth origin, or admin bootstrap secret is configured. Keep source collection, AI inference, and Telegram off for the initial web deployment.
**Implementation mode:** The owner has authorized deployment through the existing GitHub and Cloudflare accounts, with no paid plan or payment card. Continue preparing and validating locally, then create only the required free Worker and D1 resources after account authentication is available. Do not commit `.dev.vars`, preview outputs, credentials, or local databases. A public deployment must not use the local OAuth client ID as a production secret; register the final `*.workers.dev` origin with Google before staff sign-in, and generate a separate production HMAC key and one-time bootstrap token.

**Deployment checkpoint (2026-12-03):** the public GitHub repository has source on `main`; Cloudflare Wrangler reports unauthenticated. The user authorized a free, no-card deployment and asked for the product name `Oppserve`; the Worker is named `oppserve`. Wrangler's OAuth attempt timed out before approval; its consent screen requested broad account writes including billing. No Cloudflare resource was created. The remaining gate is an owner-approved authentication path and confirmation that the account can use the required Worker and D1 on Free without adding a card. The production config has no Cron Trigger or Workers AI binding so optional collection, inference, and notifications cannot run during the initial web deployment. Before publishing, add the real D1 binding and production secrets, register the deployed Google OAuth origin, and seed only source-checked opportunities.

**Build artifact handling:** `npm run build` currently emits the local preview variables into the ignored `web/dist/oppserve/.dev.vars` Worker preview bundle. The Cloudflare Vite plugin also generates `web/dist/client/.assetsignore` and the Worker config points static assets at `../client`, so this file is not part of the public client asset directory. Keep `dist/` out of version control and do not package or publish the Worker preview output; use deployment secrets/configuration only through the separately reviewed hosted setup.

**Identity update (2026-12-02):** Cloudflare Access cannot meet the strict no-card constraint, so local staff sign-in now supports Google Identity Services. The Worker verifies signed ID tokens with `jose`, stores a versioned HMAC account reference instead of the raw Google subject, and resolves permissions from the existing D1 role map. The token remains in tab memory only. Local `.dev.vars` contains the OAuth client ID and HMAC key for development preview; it is ignored by Git and must never be copied into a public package. No hosted staff identity has signed in and no deployment secret is configured. The production build and synthetic Google token/role-validation suite pass; hosted Google sign-in and JWKS remain unverified.

**Latest local checkpoint (2026-12-03):** all five existing disposable workflow suites (`smoke:editorial:local`, `smoke:ingestion:local`, `smoke:ai:local`, `smoke:operations:local`, and `smoke:telegram:local`) and the new `smoke:interest-verification:local` suite pass. The new suite verifies idempotent anonymous save/unsave, public counts, same-origin checks, editor denial, admin verification/removal and audit. `npm run build` passes for Worker and browser bundles. `npm run lint` exits successfully with existing warnings. These checks use synthetic data and disposable D1; no hosted account, live source, model call, bot, subscriber or published opportunity has been connected. Hosted Google sign-in/JWKS, deployed roles, Cloudflare quota telemetry and production secrets remain unverified; see `PILOT_READINESS.md`.

**Historical validation note (2026-12-02; superseded by the latest local checkpoint above):** `npm run db:migrate:local` reports no migrations pending, confirming all 17 checked-in migrations are applied to the isolated local D1 database. The existing local Worker at `127.0.0.1:5174` returned HTTP 200 for `/api/catalogue` and `/api/discovery` with empty data, and HTTP 401 for anonymous `/api/admin/operations`. A clearly labeled local-only catalogue fixture returned one published synthetic record with six evidence rows, matched the `archaeology` filter, appeared in recent sections, and did not expose its accompanying private draft; cleanup returned the shared local catalogue to empty. The `npm run smoke:editorial:local` harness applies all 17 migrations to a disposable D1 database, then verifies anonymous and unmapped identities are denied, an editor cannot access admin operations, an administrator can, and an editor can create a private draft, save evidence-backed claims for review, receive a conflict for a stale publish request, publish successfully, and see the verified record in the public catalogue. It also verifies that editor revocation applies to the next request. The `npm run smoke:ingestion:local` harness now composes the source collector with the editorial and public-catalogue handlers: a mocked feed item enters the editor queue, stays private through promotion and evidence-backed review, rejects stale publication, and appears in the public catalogue only after the current version is approved. This exposed and fixed a missing title-evidence fixture; verified publication requires title, organizer, date, deadline, eligibility, cost/funding evidence as applicable. The harnesses inject synthetic Access identity context into route handlers; this tests application role mapping and D1 behavior, not Cloudflare Access JWT validation or deployed Access policies. A real D1 limit on compound `SELECT` statements was discovered during the editorial flow and fixed by using a `VALUES` CTE for guarded multi-row inserts.

The `npm run smoke:ingestion:local` harness applies all migrations to a separate disposable database and uses only mocked RSS and robots responses. It verifies collection stays disabled without its deployment switch, a trusted source is collected through the scheduler, robots-disallowed pages are blocked, redirects cannot escape approved hosts, duplicate feed items remain single candidates in `needs_review`, and candidates are not published automatically. It also runs one synthetic candidate through the editor queue, private draft promotion, evidence-backed review, stale-write rejection, publication, and public catalogue read. With a two-scan budget, one scan completes and further due sources are deferred before the app cap. This check exposed that D1 `meta.changes` includes budget-counter trigger writes; insert and settle checks were updated across source, AI and Telegram reservations to accept any positive count. Source policy, budget, collection, and source-to-public editorial behavior are runtime-checked with local synthetic data; source HTML/PDF extraction and live sources remain outside this milestone. AI reservation behavior is runtime-checked by the synthetic runner harness below, while Telegram remains for its dedicated local milestone.

The new `npm run smoke:ai:local` harness runs the provider-neutral extraction runner against isolated local D1 with synthetic adapters and content; it makes no model/API call. It verifies administrator pause prevents reservation and inference, matched evidence remains review-only, unsupported quotes become unknown, concurrent reservations stop at the 85% cooldown boundary, provider failures retain candidates and settle the conservative estimate, and completed reservations clear. This validates the local budget and evidence contract, not Workers AI model quality, provider response behavior, account availability, or model selection. The six-case hand-scored evaluation set remains synthetic; no real model benchmark has been run.

The new `npm run smoke:telegram:local` harness uses a synthetic private chat and a mocked Telegram API against disposable D1. It verifies deployment gating, short-lived challenge, below-70% daily link cooldown with Retry-After, webhook secret validation, group-chat rejection, encrypted chat routing without a stored raw ID, policy-version capture, `/stop` deletion while paused, the delivery pause switch, daily delivery-budget cooldown, eligible evidence-backed funding digest delivery, stale delivery-reservation recovery, delivery budget settlement, expired-lease uncertainty handling, and duplicate-send prevention. It does not contact Telegram or use a real bot/account/subscriber. Retention policy, live key management, and provider delivery behavior still require owner decisions and a separately controlled live-account gate. A temporary synthetic administrator preview was also inspected at desktop and 390 px phone width: staff sections render in task order, the review queue is the first work panel, and operations/staff access follow the editorial areas. A separate 430 × 932 px phone preview confirmed the Telegram chooser's new two-column topic layout, larger labels and controls, and single scroll container. These are presentation checks only; they do not validate Access, staff permissions, or live administrative data.

The `npm run smoke:operations:local` harness applies all migrations to disposable D1 and uses synthetic editor/administrator identities, a fictional source and aggregate budget rows. It verifies anonymous and editor denial, administrator access, aggregate catalogue/run counts, 70% protect states across source, inference, Telegram-link and Telegram-delivery meters, all five inference meter bands at their threshold boundaries, and the absence of staff/chat identity values from the response. It also verifies same-origin and strict payload checks, role-protected control changes, audit rows, fail-closed deployment gates, unsupported methods and routes. All four control updates remain disabled because no deployment gates or provider credentials are supplied. This validates the application route and local D1 behavior, not Cloudflare Access authentication, provider telemetry, deployed account limits, or end-to-end quota behavior under a live service.

All disposable smoke harnesses remove their temporary database state after each run. No remote database, live source, external account, or real user data was used. Historical progress entries retain the state known when written and must not be treated as current where this note supersedes them.

**Local fixture commands:** from `web/`, run `npm run db:fixture:local` to insert the clearly labeled synthetic public record and private draft into isolated local D1, and `npm run db:fixture:local:clear` to remove only those fixed fixture IDs and their claim/evidence links. Both commands hard-code `--local`, use `wrangler.local.jsonc`, and preserve the local runtime wrapper. The public response labels the record as synthetic; never copy it into a real deployment or use it as actual opportunity content.

**Editorial smoke command:** `npm run smoke:editorial:local` creates a uniquely named temporary D1 state beneath ignored `.wrangler/runtime-tmp`, applies the repository migrations, calls the existing Worker handlers with synthetic identities and removes that temporary state. It validates request authorization, editor/admin capability separation, draft creation and review, evidence validation, optimistic conflict handling, publication, public visibility, and role revocation. The mock identity context does not validate Cloudflare Access authentication or route policy configuration; do not treat this as a deployment check.

**Verification replay (2026-12-02):** `npm run smoke:editorial:local` passed: 17 migrations applied in disposable local D1; anonymous and unmapped identities were denied; editor/admin capability checks passed; evidence-backed draft publication and public visibility passed; stale publication was rejected; editor revocation took effect on the next request. The harness removed its disposable database on completion. This is a pass for the local editorial route path, not for the whole source-to-public workflow or deployed Access.

**Integrated verification replay (2026-12-02):** `npm run smoke:ingestion:local` passed its mocked source-policy, robots, redirect, deduplication, and daily budget checks, then exercised a feed candidate through review queue → private draft → synthetic evidence → stale publication rejection → verified publication → public catalogue. The first integrated run correctly rejected publication because the synthetic evidence did not cover the required title claim; the fixture now supplies title evidence. `npm run smoke:editorial:local`, `npm run lint`, and `npm run build` also passed. At that checkpoint lint reported control-character validation expressions, React state updates in effects, hook dependencies, and a render-time date read; the date read and Browse dependency were fixed in the latest checkpoint above. These passes validate local application behavior only and do not complete deployment identity, source coverage, AI/model quality, or live-service gates.

**Readiness replay (2026-12-02):** all five local smoke suites passed, with the updated editorial, ingestion, AI, operations, and Telegram suites rerun after their latest changes. AI output remains quote-bound, review-only, and budget-gated; concurrent scan and inference reservations stay within their D1 thresholds; operations exposes aggregate-only counts and keeps the public catalogue readable while optional deployment gates are closed; Telegram uses mocked provider calls and verifies concurrent link and send cooldowns, encrypted opt-in, `/stop`, stale reservation recovery, expired-lease uncertainty, and no duplicate sends. The runbook's updated Telegram panel is tied to the shared design tokens and now presents “Already connected?” as a disclosure after the topic choices, with named checkbox groups, a live selection count, phone-width single-column topics, and sticky actions. Build and lint pass after these edits; lint warnings remain. The browser is unavailable in this turn, so current visual/keyboard behavior of the edited panel is not yet verified.

**Independent UI review (2026-12-02):** a code-only review across the public, alert, editor, and administrator styles found one concrete narrow-screen gap: the staff roster hid its column headings without replacing them in phone rows. The row now shows “Access user UUID”, “Role”, “Status”, and “Actions” labels below tablet width; the reviewer confirmed the fix preserves the existing table-cell roles. The browser preview was unavailable, so visual rendering and assistive-technology behavior of the updated roster remain unverified. The pilot stop conditions and all live-service gaps are summarized in [PILOT_READINESS.md](PILOT_READINESS.md).

**Ingestion smoke command:** `npm run smoke:ingestion:local` creates a separate disposable D1 state and supplies mock feed/robots responses directly to the collector. It does not make network requests. It checks source enablement, allowlisted fetching, robots restrictions, redirects, candidate deduplication and review-only state, plus the daily source-scan cooldown.

**AI runner smoke command:** `npm run smoke:ai:local` creates a separate disposable D1 state and injects synthetic model adapters into the provider-neutral runner. It does not call a model or external API. It checks administrator pause, quote binding, unknown-on-mismatch behavior, budget cooldown, usage settlement and candidate retention on provider failure.

**Telegram smoke command:** `npm run smoke:telegram:local` creates a disposable D1 state and replaces global network fetch with a strict Telegram API mock. It checks opt-in, the below-70% daily link cooldown with `Retry-After`, encrypted routing, group rejection, `/stop`, delivery pause/resume, delivery budget cooldown, stale reservation settlement, one synthetic digest, expired-lease uncertainty handling, and duplicate prevention. It does not use a real account or subscriber.

**Latest milestone (2026-12-02):** the local D1 runtime is now working on Windows: all 17 migrations apply to an isolated database, the Worker starts with remote bindings disabled, public catalogue/discovery reads return HTTP 200, and an anonymous admin read returns HTTP 401. The source registry, collection-policy editor, candidate-to-private-draft path, structured draft editor, and evidence-backed publication route are implemented locally. Editors can suggest official HTTPS homepages; administrators can approve, pause, reject, or restore them and configure exact-host/path feed policies, with server-side role checks and audit events. Approval alone never enables collection. Enabling a policy requires explicit review confirmations, a collection URL inside both allowlists, and a supported RSS/Atom or JSON Feed fetch type; deployment-wide and administrator switches still gate scheduled runs. Migration `0010_unique_source_homepages.sql` prevents duplicate homepage registration. Evidence page links must use the linked source's homepage host or an administrator-approved host, checked when drafts are saved and again before publication. Non-empty D1 public reads are now smoke-checked with synthetic data; protected editorial writes/publication, positive Access authorization, and source runtime behavior remain unvalidated.

The draft editor now lets editors attach an already trusted and enabled organizer, publisher, or funder source to an open private draft, and detach a source when no evidence cites it and at least one source remains. Both actions recheck draft version/state and editor role, advance the draft version, and record an audit event; attaching also rechecks source trust and enabled state. Attaching a source does not verify any opportunity claim. These source-link paths are build-checked only and still need isolated non-empty D1 and positive editor-authorization validation.

**First-slice status:** `npm run build` succeeds, including the Worker and client bundles. The first-run screen and discovery flow have been inspected at a 390 px mobile viewport. The Explore screen includes a responsive empty state when no reviewed catalogue entries are available; it explains the source-evidence and funding-status policy without inserting fictional records into the public API. `npm run db:migrate:local` applies all 17 migrations to the ignored local database; a repeat run reports none pending. `npm run dev:d1` starts the Worker locally with `remoteBindings: false` and the same `.wrangler/local-d1` persistence directory. Public API behavior has been checked against empty and clearly labeled synthetic data. `scripts/run-local-runtime.mjs` directs Wrangler's temp/cache directories into ignored `.wrangler/runtime-tmp`, avoiding the Windows `miniflare-email-store` access-denied failure. The local config has no AI binding, and no model was called. The frontend-only `npm run dev:ui` preview uses fictional records and labels them as illustrative; D1 preview data is empty. Device-local settings have guarded reads/writes, JSON export and clearing controls, and a per-visit fallback when browser storage is unavailable; storage failure behavior has not been walked through. The user chose a practical accessibility baseline for now and deferred the formal WCAG 2.2 AA target decision; no conformance claim is made. Protected editorial writes, positive authorization, and cooldown behavior remain unvalidated.

**Current implementation trace:** `web/src/domain/taxonomy.ts`, `opportunity.ts`, `catalogue.ts`, `preferences.ts`, and `candidate.ts` define the field taxonomy, validated catalogue/evidence and source-candidate contracts, deterministic filters, and device-local preference parsing. The candidate contract stores only a source reference, optional item link/identifier, short text excerpt, observation time, parser kind, and source-scoped SHA-256 deduplication fingerprint; it does not publish candidates. `web/src/data/illustrativeCatalogue.ts` contains fictional opportunity scenarios. The supplied event names now have a separate, dated draft registry in `web/src/data/initialSourceReviewQueue.ts`, linked to official organizer pages where identified; it does not configure trusted sources or enable collection. The local admin preview exposes these leads as review items and labels the rest of its figures/candidates as synthetic. `web/src/App.tsx` and `web/src/App.css` implement onboarding, a discovery feed, Browse/search, saved shortlist, opportunity details, and responsive layouts. The Explore feed includes an on-device field/interest-matched short list, approaching deadlines, confirmed funding, recently checked items, and recently added items. In live catalogue mode, `/api/discovery` returns up to three IDs per section from one bounded selection query (deadline within 60 days, confirmed funding, checked within 30 days, and created within 30 days), then hydrates the deduplicated records through shared catalogue reads. Migration `0004_catalogue_discovery_indexes.sql` adds partial indexes for recent checked and recent additions. The endpoint accepts no reader preferences; matching and ranking remain on-device. Local illustrative mode derives these sections from its bundled records. The catalogue and discovery routes have been smoke-checked against an empty local D1 database; query plans, row-read cost, non-empty data correctness, caching, and query volume remain unvalidated. Cards expose open, closed, or unclear status. `web/src/domain/shareUrl.ts` stores public view state and Browse refinements in the URL fragment (not sent in HTTP requests), and `web/worker/catalogue-api.ts` supports direct lookup of one published opportunity so copied detail links work beyond the initial result page. Reader interests and saved IDs are excluded. Browse includes server-filtered, paginated field, type, funding, open-state, location, search, and sort refinements, with a short search debounce; page results are labeled as a page and load-more continues the same filter set. The app requests catalogue data without sending preferences; only local development uses the clearly labeled illustrative bundle as fallback. Preferences and saves use versioned browser `localStorage` keys; no reader account or preference API exists. The anonymous catalogue read route is bounded and parameterized. `web/worker/ingestion/source-policy-store.ts` loads validated collection policies only where the source and collection policy are both enabled and the source is trusted; policies include an explicit collection URL. `web/worker/ingestion/safe-fetch.ts` checks robots.txt before fetching a page, revalidates page and robots redirects against approved hosts/paths, limits duration and response size, and checks content types; `web/worker/ingestion/robots.ts` evaluates agent groups, longest-match allow/disallow rules, wildcards and end anchors with bounded input and rule counts; `web/worker/ingestion/xml-feed-parser.ts` parses RSS and Atom into bounded, review-only candidates with DTD rejection and entity expansion disabled; `web/worker/ingestion/json-feed-parser.ts` accepts JSON Feed 1.0/1.1 only, caps input at 512 KiB and 50 items, stores short text excerpts, ignores HTML content, and does not follow item links or pagination; `web/worker/ingestion/candidate-store.ts` drafts source-fetch run records and idempotent candidate persistence, with trust-state rechecks and no page-body storage. `web/worker/ingestion/collect-source.ts` connects these steps for a single configured RSS/Atom or JSON Feed source, while `scheduler.ts` selects at most three due feeds under an opt-in flag; an hourly Cron Trigger is configured for expired pairing-challenge cleanup, while source collection remains disabled. `web/worker/editorial/candidate-review-store.ts` provides a keyset-paginated review queue, audited dismiss/mark-duplicate actions, and bounded exact-title hints across pending records from other sources; migration `0013_source_candidate_title_index.sql` indexes that lookup; `web/worker/identity/cloudflare-access.ts` now reads only the Access `user_uuid` from the platform-authenticated Worker context; `web/worker/identity/staff-access.ts` resolves its editor/admin role server-side. Protected candidate-review routes in `web/worker/editorial/routes.ts` and administrator-only staff allowlist routes in `web/worker/identity/admin-routes.ts` enforce capabilities and audit successful changes. Migration `0007_last_admin_guard.sql` prevents deactivation, demotion, or deletion of the final active administrator. The responsive `/admin` console in `web/src/admin/StaffConsole.tsx` now consumes these APIs, paginates the candidate queue, and shows the role roster only to administrators. It displays an explicit unavailable state in frontend-only preview. These routes remain unusable until Access path policies, D1, and an initial administrator mapping are configured; the initial bootstrap and runtime validation remain missing. The run store enforces the per-source cadence, one active run per source, a 15-minute global scan reservation recovery window, and an app-level daily scan ceiling. The collection path is wired to a scheduled handler but has no configured cron; it has not had runtime behavior checks and no editorial route calls it. `web/migrations/0001_catalogue_core.sql` drafts normalized catalogue/evidence tables, source allowlists, source-fetch run/candidate tables, review metadata, policy review state, and a minimal staff-role mapping; all 15 migrations are applied in isolated local D1, but editorial transactions and row integrity have not been runtime-validated. `web/worker/ingestion/extraction-contract.ts`, `inference-budget.ts`, `inference-budget-store.ts`, and `run-extraction.ts` provide quote-bound, review-only suggestions and D1 budget reservation; the provider worker is connected only through a protected editor-triggered route. Its D1 reservation behavior and AI provider behavior remain unvalidated, and the local Worker has no AI binding. Candidate retention remains a data-handling gate before live collection. See `docs/SECURITY_PRIVACY_MODEL.md` for the privacy and security baseline.

The RSS/Atom parser uses `fast-xml-parser` pinned to `5.12.1`; parsing explicitly disables entity processing, rejects DTD/entity declarations, and bounds body size and nesting. `npm audit` currently reports no vulnerabilities after pinning the transitive `ws` dependency to patched `8.23.0`. These dependency checks do not replace runtime parser behavior checks.

## 1. How to use this runbook

Work one stage at a time, in order, unless a stage is explicitly marked optional or deferred. Each stage has prerequisites, expected files, deliverables, and acceptance checks. The executor should:

1. Read this runbook and IMPLEMENTATION_PLAN.md before changing code.
2. Confirm actual repository state and existing instructions. Preserve unrelated work.
3. Implement the smallest complete vertical slice for the current stage.
4. Check the slice against the design traceability table in Section 5.
5. Report files changed, validations performed, unresolved design decisions, and any deviation before starting a stage that depends on an unresolved decision.
6. Use synthetic fixtures and local bindings by default. Never put secrets or real reader/editor/subscriber data in source control, test fixtures, logs, or screenshots.
7. Stop at a decision gate instead of choosing an identity provider, data retention period, legal interpretation, authoritative-source conflict rule, or accessibility commitment on the owner's behalf.

Do not silently widen scope. Future popularity and informational-content features are extension stages, not requirements for the first pilot.

## 2. Baseline design decisions and constraints

Treat these as the current implementation baseline:

- The opportunity catalogue is public. Ordinary readers do not create accounts.
- Reader preferences stay in the browser by default. Optional Drive sync is a later, opt-in feature.
- Do not create reader accounts for discovery. Keep preferences and saved IDs local and non-identifying; keep any future alert subscription separately opted in and separated from local discovery settings.
- Staff sign-in is limited to explicitly provisioned editors and administrators. The identity provider is not yet selected; keep its mapping minimal, enforce every permission on the server, and never store passwords or provider tokens.
- Treat encryption as layered: HTTPS and provider-managed encryption at rest are baseline controls; localStorage is not encrypted by the app; future Telegram routing IDs need a separate application-encryption design and key-rotation plan before storage.
- First release includes opt-in Telegram alerts. The server stores only data needed to route and deduplicate opted-in messages.
- Keep alert sending behind a small channel interface; Telegram is the first implementation. WhatsApp Cloud API is optional and gated on approved templates, Meta business-number setup, and acceptance of message costs.
- Editors review unfamiliar sources and uncertain/material changes. AI never publishes directly.
- Admins can see operational health and resource use, and can activate resource-protection controls. Editors cannot change operational budgets or feature switches.
- Build with React, TypeScript, Vite, Cloudflare Workers Static Assets and Worker API; use D1 as the initial database candidate with automatic location and read replication disabled. Confirm current account availability and settings before connecting live services.
- Keep database access behind domain modules so an approved change of data store does not spread through UI code.
- Use a modular monolith. Do not introduce microservices, a paid search service, a message queue, or reader accounts without a measured need and an explicit design update.
- AI is used for scheduled source extraction/classification only. Normal browsing, search, and filtering do not call an AI model.
- Zero-cost/no-card operation is a product constraint. Do not enable paid plans, prepaid credits, or automatic billing. Reconfirm current service limits at implementation time.
- Use synthetic records and test identities until retention/deletion choices and the real-data path are documented by the project owner.
- No activity analytics that identify or profile readers. Admin dashboard counters are aggregate and operational. Security logs must exclude credentials, tokens, reader preferences, alert identifiers, and full request payloads.

## 3. Target code layout

Adapt this layout to the actual Cloudflare React/Vite scaffold. Do not force a path that conflicts with generated starter conventions.

    src/
      app/                  routing, page shell, global error/loading states
      components/           shared accessible UI primitives and design tokens
      features/
        catalogue/          search, filters, cards, detail, local preferences
        editorial/          source registry, candidates, review and correction
        admin/              operations dashboard, budgets, control switches
        alerts/              Telegram setup/status and opt-in preferences
        guides/              later curated information library
      domain/
        opportunity/        domain types, validation and ranking rules
        source/              source contracts and collection policy
        identity/            editor roles and authorization policy
        resource-policy/     budget modes, degradation rules and control state
      server/
        routes/              public, editorial, admin and Telegram webhook routes
        stores/              domain data-access interfaces and D1 adapters
        ingestion/           fetch, parse, normalize, deduplicate, validate
        notifications/       digest, outbox, Telegram adapter, deduplication
        observability/       low-cardinality counters, health and reset windows
      db/
        schema.ts             if using Drizzle
        migrations/           reviewed SQL migrations
        seed/                 synthetic fixtures only
      public/
        icons, manifest assets, static fallback catalogue if implemented
      tests/                  focused domain and integration checks as approved
    docs/
      IMPLEMENTATION_PLAN.md
      BEST_PRACTICES_REVIEW.md
      BUILD_RUNBOOK.md
      DATA_INVENTORY.md       add in Stage 0/1
      OPERATIONS.md           add in Stage 9

The exact layout is a starting point. Prefer fewer, deeper modules with small interfaces over many thin wrappers. Keep domain rules out of page components and provider-specific details out of domain types.

## 4. Ordered implementation stages

### Stage 0 — Lock the execution baseline

**Depends on:** none.

**Work:**
- Review repository instructions, remote state, and existing files; record any pre-existing changes.
- Create a short decision record for the selected deployment route, D1 automatic placement/read-replication setting, no-card requirement, and current known open decisions.
- Create DATA_INVENTORY.md with data element, purpose, location/provider, access, retention decision status, and deletion path.
- Verify the current Cloudflare starter and D1/Workers AI availability using current official documentation and the actual account only if the owner authorizes account access. Do not create a live resource just to investigate.
- Keep the current editor login method, formal retention periods, final uncertainty labels, and WCAG commitment as explicit decision gates.

**Deliverables:** decision record, data inventory template, confirmed local-only development plan.

**Acceptance:** no credentials or real data exist in the repository; all open decisions are labeled rather than guessed; the data inventory covers preferences, editor identities, logs, AI input/output, Telegram routing, and future interest signals.

### Stage 1 — Scaffold and local developer workflow

**Depends on:** Stage 0.

**Work:**
- Generate the official React + Vite + Worker starter under `web/`; keep the app, API, and static assets together in that one deployable project.
- Add TypeScript strictness, lint/format/build scripts, environment-type generation, and a concise README for local setup.
- Add a PWA manifest and a narrowly scoped service worker. Cache only the app shell and static build assets; never cache API responses or reader-specific data. Add an approved public catalogue snapshot only as a separate, explicitly stale-labeled feature.
- Add an example local configuration file with placeholder names only. Keep real secrets in local secret storage and ignore files.
- Add a friendly empty/error/offline shell and a prominent stale-data timestamp.
- Establish baseline security headers and a clear public/admin route split.
- Define visual tokens for color, typography, spacing, borders, focus, status, and motion. Use a refined editorial direction with restrained warm-neutral surfaces, dark readable text, one deep blue/teal primary, and one muted accent; validate contrast before treating these colors as final.
- Keep typography system-based or self-hosted so rendering does not require a third-party font request. Avoid analytics, trackers, and requests that send reader preferences to a third party.
- Bundle fonts locally where possible. Add one consistent outline icon set and a few lightweight, original vector illustrations for onboarding/discovery/empty states. Use illustrations purposefully; no generic themed clip art, emoji as interface icons, or GEM logo/official brand marks without authorization.

**Files:** starter config and package files, src/app, public assets, README, .gitignore, DATA_INVENTORY.md.

**Acceptance:** clean local install/build; app shell loads on desktop and phone sizes; typography and color tokens are consistent; illustrations are lightweight; icons are coherent and not color-only; reduced motion is respected; offline shell does not expose stale privileged data; the starter's static assets and API routing work locally; no secret is committed.

**Progress:** web/public/manifest.webmanifest now defines the install name, scope, display mode, colors, and generated 192/512-pixel icons. web/public/sw.js caches the root shell and its direct static assets, uses network-first navigation with the cached shell as an offline fallback, and bypasses all /api/ requests. web/src/main.tsx registers it only in production builds. The generic PWA plugin was removed after its current dependency tree introduced four moderate audit findings; the custom worker keeps the same small scope without that build dependency. In addition, web/src/App.tsx keeps schema-validated responses from exactly the unfiltered first catalogue page and the public discovery endpoint in a separate Cache Storage namespace. If the catalogue API is unavailable, it labels the copy with its saved timestamp, serves it read-only, and applies Browse filters locally; it never caches personalized, filtered, privileged, or alert responses. Cache expiry currently depends on refresh or browser site-data deletion. This is compile-checked, not install/runtime-tested. The worker cache namespace must be reviewed when offline behavior changes. Static-asset headers are defined in `web/public/_headers` and appear in the built client output; the Worker adds separate headers to API/error responses through `web/worker/security-headers.ts`. The build confirms these files are emitted and type-checked, but header delivery and CSP compatibility have not been verified in a running browser/Worker.

### Stage 2 — Domain model and synthetic catalogue

**Depends on:** Stage 1.

**Work:**
- Define typed opportunity, source, evidence, broad-field taxonomy, suggested sub-interest taxonomy, opportunity-type interest, editorial-state, and funding-status contracts.
- Use stable IDs, UTC timestamps, controlled specialty/type/format/status values, and explicit nullable/unknown/conflicting states.
- Add synthetic records covering a conference, journal call, poster/presentation, funding confirmed, funding not found, uncertain date, expired record, and unfamiliar source candidate.
- Implement deterministic filtering and transparent sorting for specialty, type, location/online, deadline, funding status, open/closed state, and freshness.
- Add runtime validation at data boundaries. AI/network output is untrusted even when TypeScript types compile.
- Add domain-level rule checks for status/date transitions and duplicate candidates.

**Files:** src/domain, src/features/catalogue fixtures/types, src/db/seed.

**Acceptance:** every sample record renders without fabricated facts; unknown is distinct from “not found”; a conflicting date remains visible as uncertain; sorting can be explained; bad dates/URLs/status values are rejected.

**Progress:** Public browsing now serializes the current view, query, type, field, funding state, open state, location, sort order, and selected opportunity into a URL fragment, so that view state is not sent with the initial page request. Detail links use an ID-only public API lookup and do not depend on the item being in the first catalogue page. Reader preferences and saved IDs are not encoded. Browse filters now run against the full server-side result set with bounded 50-record pages; load-more preserves the active filters, and search is debounced. A one-character query remains client-filtered on the current page because the API rejects single-character scans. The Explore screen now adds deadline, confirmed funding, recently checked, and recently added sections. In live mode, `/api/discovery` uses one D1 selection statement and hydrates at most 12 deduplicated opportunities through the shared catalogue loader (up to 10 statements total, versus up to 40 when this initially called four catalogue endpoints). Two partial indexes support recent checked and newly added records. Field/interest matching still happens locally. All 17 migrations are applied to isolated local D1. Local synthetic API checks cover empty responses, a published record with accepted evidence, filtering, discovery placement, and private-draft isolation. The editorial and ingestion workflow suites additionally verify publication and public visibility through the Worker handlers. Query plans, provider row-read cost, exhaustive filtered-pagination behavior, hosted caching, real-device support, and accessibility acceptance remain unverified. On an empty catalogue, Explore explains the review and evidence gates and distinguishes “no published records” from “nothing matches this focus.” Prior 390 px preview checks covered onboarding, the discovery feed, cards, catalogue controls, and advanced-filter disclosure; the latest changes still need a rendered browser/keyboard pass.

**Mobile discovery revision (2026-12-02):** after review, the Explore screen now puts the personalized feed first, followed by newly announced items, approaching deadlines, and confirmed support; empty secondary sections no longer repeat filler blocks. The editorial card surfaces now have a white fill, stronger border and shadow against the warm page surface. On phones, the catalogue keeps search, opportunity type, and field visible, while funding/status/location/sort are behind one expandable “More filters” control with active-count feedback. Navigation labels are Discover, All opportunities, and Saved. At widths below 520 px, the welcome panel is shorter and its duplicate Browse link is hidden so the first opportunity appears sooner; the persistent navigation and feed link still lead to the catalogue. A 390 px frontend-only preview was checked for onboarding, the discovery feed, opportunity cards, catalogue controls, and the advanced-filter disclosure. This confirms visual behavior at that size, not formal WCAG conformance or real-device/browser support. The user selected a practical accessibility baseline and deferred a formal WCAG 2.2 AA target until the pilot decision.

**Additional progress (2026-12-02):** the opportunity detail panel now shows the catalogue's last source-check date alongside the evidence links. Synthetic records state that they have no live source check. This makes freshness visible without implying a stale threshold that has not been agreed. A later local D1 migration run reported no migrations pending, correcting the earlier note above that a post-0015 repeat run had not been recorded.

### Stage 3 — Public mobile-first discovery and local preferences

**Depends on:** Stage 2.

**Work:**
- Make the home route an exploration feed for people who arrive without a target event or search term. Include sections for new/updated, approaching deadlines, funding/fee support, and browse by specialty/format.
- On first visit, invite the reader to select one or more broad fields from a pre-made list. Then suggest narrower interests and opportunity types based on those fields; let the reader accept, edit, select “not sure,” or skip. Store the choices locally by default, explain that choice, and provide edit/reset controls.
- Seed a draft cross-disciplinary field list: Archaeology and Egyptology; Conservation and Heritage Science; Collections and Curatorial Practice; Museum Studies and Cultural Heritage; History, Anthropology and Material Culture; Architecture and Built Heritage; Digital Heritage, Imaging and Documentation; Education and Public Engagement; Archives, Publishing and Research Practice. Treat these as draft browse terms, not GEM department names; keep the taxonomy data-driven so it can be refined without rewriting matching logic.
- Derive the first Explore feed from the reader's local fields/interests, while keeping the general feed available. Do not call AI or send preferences to the server to personalize the feed.
- Build separate Browse/search, list, detail, filter, sort, and empty-result views. Put the most decision-relevant information first: deadline/date, format, eligibility, cost/funding state, source freshness, and evidence links.
- On each card, show a short summary, deadline, format, funding/support status, and a plain-language “Why this may interest you” reason. On detail, show the fuller funding amount/currency, what support covers, eligibility, application steps/deadline, evidence links, and any uncertainty; never imply support the source does not confirm.
- Apply the shared type, color, spacing, card, icon, and illustration system consistently. Use graphics to orient and invite exploration, not to decorate every record; keep titles, deadlines, funding states, and source evidence visually dominant.
- On narrow screens, make Discover the primary view; keep Browse, Saved, and Alerts reachable through simple navigation. Use a filter drawer or sheet in Browse with a clear applied-filter count, reset action, keyboard focus management, and results announcement.
- Use URL parameters only for intentionally shareable catalogue query state. Store personal defaults, saved IDs, and hidden IDs locally in the browser; provide clear/reset/export controls.
- Use localStorage for the small settings record; add IndexedDB only if offline catalogue size requires it.
- Display source labels and uncertainty clearly; never make confirmed or popular badges that exceed the evidence. Show plain-language reasons for “matching your interests” and discovery ordering.
- Make cards and sections shareable by public URL. Prepare a shareable public weekly roundup as a low-data outreach option for later editorial review; do not message external groups automatically.
- Introduce semantic HTML and reusable responsive design tokens. Use an accessible primitive library only for interaction-heavy controls that need it.

**Files:** src/features/catalogue, src/components, src/app routes.

**Acceptance:** first-run asks about fields and interests; multiple fields work; suggestions can be edited; “not sure” and skip reach a useful general feed; choices persist locally and can be cleared; no reader profile/API call is created; every tailored card explains its match; funding status and supporting information are clear without overstating evidence; discovery, detail, and Browse flows work with keyboard, screen-reader labels, zoom and reflow; public facts always link to their supporting source.

### Stage 4 — Database, public API and cache behavior

**Depends on:** Stages 1–3 and the data-location decision in Stage 0.

**Progress:** `web/wrangler.local.jsonc` and the `dev:d1` / `db:migrate:local` scripts provide a separate local-only D1 binding with an obvious placeholder ID; the migration command hard-codes `--local` and stores persistence under ignored `.wrangler/local-d1`. The normal build/deploy config remains unbound. `scripts/run-local-runtime.mjs` directs Wrangler and Workerd temporary/cache locations into ignored `.wrangler/runtime-tmp`, resolving the Windows `miniflare-email-store` directory-creation failure. All 17 migrations are applied to isolated local D1, and a repeat migration check reports none pending. The Worker starts with remote bindings disabled and its local config intentionally omits Workers AI. Local route/smoke evidence covers empty and synthetic non-empty public reads, private-draft isolation, editorial writes/publication/archive/reopen, role checks, source collection/review, AI budget behavior with a synthetic adapter, operations data, and notification behavior against mocks. The build succeeds. Hosted cache behavior, Cloudflare Access JWT/policies, provider row-read cost, and deployment behavior remain unverified. The application's local data flow is exercised; the placeholder binding is not deployment-ready.

**Work:**
- Create versioned SQL migrations for opportunities, sources, source-opportunity links, field evidence observations, opportunity revisions, specialties/vocabularies, editorial candidates, audit events, and minimal editor role mappings.
- If D1 remains selected, use automatic primary placement, explicitly keep read replication disabled for the pilot, and keep D1-specific queries inside store adapters. Use Drizzle only if its migration output is understood and reviewable; apply migrations through Wrangler.
- Use constraints for stable IDs/uniqueness/relationships and indexes for observed query paths. Keep the schema normalized; do not add user-specific columns to opportunity rows.
- Add public read routes that return only published opportunities and accepted evidence from trusted sources. Add pagination and bounded query parameters. The initial `GET /api/catalogue` route exists; it still needs an approved D1 binding and runtime/data-integrity validation.
- Cache/version public catalogue responses; never cache privileged or personalized routes. Include a published snapshot/static fallback so the public catalogue can work read-only if the API is paused.
- Add standard error response shapes and safe logs without tokens or personal data.

**Files:** src/db, src/server/stores, src/server/routes/public, migrations, wrangler config.

**Acceptance:** public requests cannot read drafts, identities, internal audit details, or Telegram rows; invalid/oversized queries fail safely; filtered queries use indexes; cache keys and headers cannot mix public and privileged responses; migrations can create and update a clean local database. Do not call this stage complete until the migration and API have been run and checked against a clean local D1-compatible database.

### Stage 5 — Source registry and collection pipeline

**Depends on:** Stage 4.

**Additional progress (2026-12-02):** source suggestions now include a controlled source category and optional broad-field tags, reusing the opportunity taxonomy. Migrations `0014_source_classification.sql` and `0015_source_profile_version.sql` seed/store the shared vocabulary and provide versioning for administrator profile corrections. Tags are coverage hints, not reliability decisions; trust approval and fetch policy remain independent. Administrators can edit category/tags in a version-checked, audited route. Both migrations applied to isolated local D1. The disposable source smoke now verifies source suggestion, administrator classification, trust approval, policy save/readback, and budgeted manual collection; other registry update/error paths remain unvalidated.

**Additional progress (2026-12-02):** the editor queue now suggests exact `item_url` matches between pending candidates and feed candidates already promoted to draft, in-review, or published opportunities, alongside cross-source exact-title hints. URL matches rank ahead of title matches and remain review-only; editors must compare editions and dates. The duplicate-review action rechecks that the target is still pending or linked to an eligible opportunity. Exact-title matches against existing catalogue records are also shown as inspection hints; they do not mark a candidate duplicate. No migration was needed. The Worker and frontend production build passes; D1 behavior and populated-queue results were not runtime-validated.

**Progress:** The initial policy/schema/fetch boundary exists in `web/src/domain/source.ts`, `web/src/domain/candidate.ts`, `web/worker/ingestion/source-policy-store.ts`, `web/worker/ingestion/safe-fetch.ts`, and `web/worker/ingestion/robots.ts`. The helper retrieves and evaluates robots.txt, then checks the requested page and redirects. `web/worker/ingestion/xml-feed-parser.ts` parses RSS and Atom into a bounded list of unreviewed candidates and does not follow their links. `web/worker/ingestion/candidate-store.ts` drafts idempotent D1 candidate writes and aggregate fetch-run status records; it rechecks source trust and enabled state, enforces source cadence, prevents concurrent runs for one source, and closes runs stuck beyond 30 minutes. `web/worker/ingestion/collect-source.ts` connects the fetch, parser, and store for one configured RSS/Atom source. `web/worker/ingestion/scheduler.ts` adds a sequential, three-source maximum due-feed selector and scheduled handler, disabled unless `SOURCE_COLLECTION_ENABLED=enabled`. A daily app-level scan budget now uses `source_scan_budget_windows` and reservation records; SQLite triggers refuse reservations that reach the 70% low-priority-work cutoff, and stale reservations recover after 15 minutes. The cap defaults to 12 scans per UTC day and may be lowered with `SOURCE_SCAN_DAILY_BUDGET`; this is a project-level guardrail, not a representation of Cloudflare account-wide usage. `web/src/data/initialSourceReviewQueue.ts` now holds the seven requested event leads with official reference links where identified, current research notes, a possible CRE duplicate, and the CIPEG date disagreement. Every lead remains unapproved and collection-disabled. An hourly Cron Trigger is configured for expired pairing-challenge cleanup, but `SOURCE_COLLECTION_ENABLED` remains off and no source policy is configured, so source collection remains disabled. `web/worker/editorial/candidate-review-store.ts` adds a bounded review queue, audited dismiss/mark-duplicate decisions, and exact-title hints across pending records from other sources, exact-title matches against draft, in-review, or published opportunities, and exact item-URL hints for pending candidates and candidates promoted to draft, in-review, or published opportunities. Migration `0013_source_candidate_title_index.sql` supports the bounded lookup; hints never change candidate state, and an editor still checks edition and dates before marking a duplicate. Title-only catalogue matches are inspection hints and do not create a duplicate relationship; exact URL matching against manual records without a promoted feed candidate is still absent. The queue is wired to protected routes and the staff interface. All migrations, including `0003_source_scan_budget.sql`, have been applied to isolated local D1, but the disposable source smoke now validates candidate persistence, the budget trigger, stale reservation recovery, and counter settlement. Candidate retention, HTML extraction, and enabling a source schedule remain missing. JSON Feed 1.0/1.1 parsing is connected for review-only candidates. The checked robots paths remain a human-reviewed restriction in addition to current robots rules. Do not call Stage 5 complete on this basis.

**Work:**
- Verify official URLs for the initial named sources before enabling collection. Store each source's approved hosts, allowed paths, method, cadence, timeout/response-size cap, redirect policy, and trust state.

**Additional progress (2026-12-02):** `web/worker/editorial/source-registry.ts` and `/api/editorial/sources` let editors propose public HTTPS homepages and administrators set audited suggested/pending/trusted/paused/rejected status. Trust controls whether the source may back catalogue evidence; automated collection separately requires an enabled, reviewed `source_collection_policies` row and deployment/admin gates. The responsive staff console lists the registry and exposes role-appropriate actions. The scheduled Worker calls source and Telegram sweeps hourly, but deployment/database gates and source policies remain closed. A private structured draft editor saves opportunity fields, source excerpts and claim links through protected D1 routes. Editors can also create a private draft from a trusted source by entering its title, exact page URL, and a short excerpt; this manual route validates the host and records no automated fetch or scan-budget use. Editors can preserve conflicting dates, eligibility, costs, or funding statements with separate source evidence. Publication rechecks staff role, source trust, evidence state, domain validation, and each evidence URL's allowed source host. This increment is build-checked only; no D1 or Access runtime behavior was tested, and no real candidate was promoted or published.
- Implement collection as separate functions: scheduled selection → safe fetch → parse candidate → normalize/deduplicate → deterministic validation → evidence capture → review/publish decision.
- Restrict fetches to configured hosts and paths; revalidate every redirect; reject private/local network destinations; use timeouts and body limits; honor robots.txt and published source terms; do not bypass access controls.
- Prefer feeds/APIs and conditional requests. Use conservative per-source cadence and record last success/failure.
- Preserve source evidence and observations. Material deadline, eligibility, fee, and funding changes require review until trusted-source auto-publish rules are explicitly validated.
- Show stale sources, failures, duplicates and review backlog to editors.

**Files:** src/domain/source, src/server/ingestion, editorial API and screens, source fixtures/config.

**Acceptance:** no arbitrary URL fetch is possible; unfamiliar sources never auto-publish; every candidate links to a source and observation; a blocked/failed fetch is visible; duplicate handling is explainable; a human can correct/publish a candidate.

**Additional progress (2026-12-02):** a candidate whose item link points to a different HTTPS host can prefill that host's origin in the source-suggestion form. An editor must supply/confirm the organization name and official homepage; the suggestion remains untrusted, is not fetched, and cannot enable collection. This gives aggregators a human-reviewed path to propose original organizers without making their links authoritative. The source registry still lacks category/specialty metadata, and this interaction is build-checked only.

**Correction and additional progress (2026-12-02):** later work added source category/specialty tags, administrator classification correction, and trusted-source attachment/removal on private drafts; the earlier sentence above saying the registry lacks classification metadata is superseded. The source registry also now has an administrator-only “Check feed now” action for trusted sources with an enabled reviewed policy. It runs the same safe fetch/parser/candidate persistence path as scheduled work, uses the global scan budget, records an audit event, and may run before the normal per-source cadence. The deployment and administrator collection gates still apply. The disposable ingestion smoke validates D1, role authorization, mocked fetch policy, and budget usage for this action. Real source terms, current robots policies, and hosted behavior remain unverified.

If the external collection completes but the daily budget reservation cannot be settled, the route now records the manual trigger with a `budget_unsettled` outcome before returning a service error. This preserves operator visibility into an uncertain accounting result; the specific external-fetch-plus-settlement-failure branch remains runtime-unvalidated.

**Validation checkpoint (2026-12-02):** `npm run smoke:ingestion:local` passed serially against disposable local D1 with synthetic RSS data and a strict fetch stub. It verified default-off collection, scan budget protection, robots blocking, redirect confinement, duplicate handling, review-only candidate persistence, evidence-backed publication, source suggestion/trust/policy setup, budgeted manual collection, and concurrent/stale reservation recovery. The stub throws on any unexpected URL, so no real source was contacted. This does not verify live source terms, current robots behavior, HTML/PDF extraction, or hosted scheduling.

**Additional progress (2026-12-02):** `docs/SOURCE_NETWORK_CANDIDATES.md` records the advisory aggregators, specialist organizations, funders, and metadata services as an unverified planning inventory. Migration `0016_evidence_authority_role.sql` and the editorial/public views now store and display each citation as an original authority, discovery source, or not assessed, independently of source category and trust. Claim evidence pickers warn when linked evidence is only a discovery citation or has no assessed role, including each alternative in a conflict. The role is descriptive and does not grant trust, verify claims, or bypass publication review. The inventory does not seed the active registry or authorize collection; the first reviewed source batch remains to be selected and verified.

**Additional progress (2026-12-02):** the candidate queue API now includes each registered source's reviewed category. Aggregators and newsletters are visibly marked as discovery leads, with a reminder to verify decision-critical facts against the original authority when available. This does not change trust, fetch policy, or publication permissions; the disposable ingestion smoke confirms a populated review-queue item retains its reviewed category. Rendered staff UI behavior remains unverified.

**Additional progress (2026-12-02):** candidate promotion and manual draft creation now initialize evidence from an aggregator/newsletter source as `discovery`; evidence from other source categories remains `unknown` until reviewed. Editors can correct each citation's role. This conservative default depends on the administrator-reviewed source category and does not auto-approve or publish claims. The disposable ingestion smoke confirms an aggregator excerpt retains the `discovery` role after promotion into a private draft; no claim is auto-approved or published.

**Additional progress (2026-12-02):** candidate promotion now attaches the excerpt to the collected source page URL, not a possibly external linked item URL. This keeps evidence provenance consistent with the source ID and lets draft host checks pass without treating an unreviewed organizer link as evidence from the aggregator. Editors can still open the item URL during triage and add the verified original source separately. The disposable ingestion workflow validates this path with synthetic D1 records.

**Additional progress (2026-12-02):** the private draft detail now retains a safely revalidated HTTPS item link from the promoted candidate, labeled as an unverified discovery lead. This gives editors a path to inspect the original announcement and attach its verified source after promotion, without changing the evidence URL or granting that host trust. The disposable ingestion workflow confirms the link survives D1 write/read; rendered editor behavior remains for the browser review.

**Additional progress (2026-12-02):** migration `0017_candidate_promoted_opportunity_index.sql` adds a partial index for the promoted-opportunity lookup used to retain that discovery link. It is applied to isolated local D1; no remote database was touched.

### Stage 6 — AI extraction behind a budgeted adapter

**Depends on:** Stage 5.

**Progress:** `web/worker/ingestion/extraction-contract.ts` defines a strict provider-neutral suggestion schema and binds quotes to transient source text. Missing quotes downgrade a field to `unknown`; source identity, URL, and observation time come from trusted code, and every result remains review-only. `inference-budget.ts` applies the design's 50/70/85/95% modes; `inference-budget-store.ts` reserves before a call, settles reported usage and recovers stale reservations. Migration `0002_inference_budget.sql` enforces the 85% reservation boundary. The Workers AI adapter offers GLM 4.7 Flash and Gemma 4 with bounded text-only prompts and provider usage accounting. A protected, editor-triggered route runs the existing candidate excerpt through the selected model and returns quote-checked suggestions without persisting them. After promotion, the page-session result can accompany the private draft; an editor may explicitly add a matched quote as unreviewed evidence. Each call requires the administrator control, a deployment gate, and a D1 budget reservation; the admin dashboard exposes the pause switch. No model is preselected: compare candidates against a human-checked corpus before selecting a default. Synthetic adapters and disposable D1 validate quote binding, review-only behavior, reservations, cooldowns, recovery, and provider-failure handling; no hosted model is called locally, and real model quality or usage is not measured. Cardless access still requires account-level confirmation. Stage 6 remains incomplete until a representative model evaluation is performed and reviewed.

**Additional progress (2026-12-02):** `docs/AI_EXTRACTION_EVALUATION.md` now contains six synthetic, manually scored cases for explicit dates, injection text, fee waivers, conflicting dates, stale calls, and explicit negative funding/fee statements. It specifies quote and safety scoring without storing model outputs. No model has been run or selected.

**Additional progress (2026-12-02):** `docs/AI_MODEL_AVAILABILITY.md` records current official Cloudflare status, pricing, free-plan availability, retention, and the account-specific cardless uncertainty. GLM-5.3 Flash is excluded because the documented shutdown date has passed; GLM-4.7 Flash and Gemma 4 remain evaluation candidates. This does not establish which is more accurate or whether this account can use Workers AI without a card.

**Work:**
- Add one model adapter with configuration isolated from domain code. The Worker fetches approved public pages; the model cannot crawl, call tools, publish, or access secrets.
- Use a strict output schema with field-level evidence and explicit unknown/conflict states.
- Build a small human-checked evaluation set from synthetic or permission-appropriate public pages. Include ambiguous deadlines, fee waivers, funding claims, prompt-injection text, malformed content, stale data, and conflicting sources.
- Compare eligible no-card models for decision-field correctness, evidence support, latency, and neuron use. Choose a default only after review.
- Set a daily inference budget below the provider allocation. At the warning threshold, reduce low-priority scans; at cooldown, stop model calls and retain candidates for later/manual review.
- Never run inference during ordinary search or page viewing.

**Files:** src/server/ingestion/model-adapter, schema validation, evaluation fixtures/report, resource policy.

**Acceptance:** malformed output is rejected; claims without evidence are unknown/review-required; extraction errors preserve candidates; budget exhaustion pauses extraction and is visible; no AI response directly publishes.

### Stage 7 — Editor/admin sign-in and editorial dashboard

**Depends on:** Stage 4 and a configured identity provider with explicit protected-path policies; the initial administrator must be provisioned before role-management routes can be used. Google OIDC is the local implementation choice; Cloudflare Access remains a no-card-incompatible fallback unless the constraint changes.

**Progress:** The local staff authorization layer maps verified provider subjects to server-side roles without storing emails or names. Anonymous and unmapped identities fail closed; editors cannot read administrator operations; administrator staff changes and protected editorial actions are audited. The one-time first-admin bootstrap is tested locally with a synthetic secret: absent platform identity and wrong/missing token are denied; an induced audit-write failure leaves no administrator row; success creates and audits the first administrator; and replay is rejected. This exercises D1 batch rollback locally but does not validate hosted identity-provider policies or secret storage. The staff console includes candidate review, drafts, source trust decisions, evidence-backed publication, published and archived lists, archive/reopen actions, operations summaries, and administrator-only role management. The frontend-only preview reports unavailable staff APIs instead of inventing a signed-in session. `npm run smoke:editorial:local` verifies bootstrap, role separation/revocation, private draft and publication flow, public visibility, archive removal, stale-version rejection, reopen as a private draft, reset evidence approval, and audit events against disposable local D1. Synthetic Google ID tokens now exercise local signature/claim validation, provider-unavailable handling, HMAC subject mapping, role separation, and revocation without contacting Google. Stage 7 still requires browser sign-in/hosted JWKS verification, the identity/MFA policy, hosted secret handling, and rendered review with a synthetic staff session; no provider account, staff account, or live database is connected.

**Work:**
- On the local synthetic path, verify invalid/missing identity, wrong/missing bootstrap secret, successful creation/audit, and replay denial. Before any hosted use, configure and validate identity-provider policies and secret storage for the bootstrap; do not offer public registration or self-assignment.

**Additional progress (2026-12-02):** the `/api/editorial/sources` registry endpoint and staff UI now support source suggestions and administrator-only trust-state decisions, with audit entries and server-side role checks. Editors cannot approve a source. Trusting a source does not enable fetching; an administrator must configure and explicitly enable a separately reviewed host/path policy. Build succeeds; source-registry D1 queries and authorization have not been runtime-validated.
**Additional progress (2026-12-02):** `/api/editorial/published` lists only verified public records to staff. A local D1 workflow now verifies that archive removes a record from the public catalogue while retaining it for staff, and records the audit event. Archive/reopen versions advance monotonically even when actions happen within the same second; stale reopen is rejected. This closes the earlier whole-second version collision found during the workflow check.

**Additional progress (2026-12-02):** the same local workflow verifies reopening as a private in-review draft, evidence review reset, continued absence from the public catalogue, and the audit event. Reopening never republishes; ordinary trusted-source and evidence gates run again. Cloudflare Access identity-provider behavior and rendered staff workflow remain outside the local D1 check.
- Configure Access policies and verify unauthenticated, editor, and administrator behavior on every protected route. Add MFA through the chosen Access identity provider if supported.
- Walk the populated editor workflow and evidence comparison at phone/tablet widths using a synthetic staff session; verify keyboard and assistive-technology behavior.
- Record role, source approval, correction, publication, and configuration changes in the audit log.
- Keep user data out of editorial pages unless the task explicitly requires subscription deletion/management; show pseudonymous internal IDs rather than raw Telegram IDs.

**Files:** `web/src/admin/StaffConsole.tsx`, `web/worker/identity/`, `web/worker/editorial/`, Access path policies, and initial-admin bootstrap documentation/tooling.

**Acceptance:** unauthenticated and editor-level users cannot execute admin actions; role changes take effect; privileged actions are attributable; source/candidate changes retain evidence and history; session cookies are secure and no token appears in browser storage or logs.

### Stage 8 — Admin operations dashboard and resource guardrails

**Depends on:** Stages 4, 6 and 7.

**Progress:** `web/src/admin/StaffConsole.tsx` and `StaffConsole.css` now provide a responsive `/admin` console that combines editorial candidate review, the administrator-only staff roster, and aggregate operations status. `web/worker/identity/operations-route.ts` serves `GET /api/admin/operations` only to staff with `operations.view`; it batches source freshness, editorial backlog, published/unpublished catalogue totals, today's source-run outcomes, source and Telegram budget windows, queue outcomes, configured AI budget usage, and seven-day aggregate counts for publication, draft updates, candidate review, source changes, staff access, and safety-control changes. These activity counts omit actor IDs and event details. Migration `0008_operational_feature_controls.sql` adds audited, administrator-only pause/resume settings for source collection, Telegram opt-ins, Telegram delivery, and AI extraction. The corresponding PUT routes require `operations.control`, same-origin JSON, and a strict bounded payload. Scheduled work checks both D1 controls and deployment-level gates; absent settings or database errors fail closed. Delivery requires an additional retention-policy version, bot credentials, routing keys, and public HTTPS URL. The UI shows configured and effective state and explains deployment/retention gates. The Telegram opt-in switch stops new linking while preserving `/stop` deletion; the delivery switch pauses sending. The dashboard shows app-level message use and queued/retry/uncertain/blocked counts, not Cloudflare account-wide billing and limits; it does not collect reader activity or preferences. `web/worker/ingestion/source-scan-budget.ts` and migration `0003_source_scan_budget.sql` add aggregate UTC-day counters, atomic reservations, a database-enforced 70% pause boundary for optional source scans, and 15-minute recovery for abandoned reservations. The scheduler records attempted scans against a conservative default of 12/day (configurable through `SOURCE_SCAN_DAILY_BUDGET`); Telegram uses a 30-message default cap with standard sends stopped at 70% and urgent deadlines allowed into a protected reserve below 85%. Migration `0012_telegram_link_creation_budget.sql` adds a default 50-link daily ceiling that pauses at 70%, a cap of 12 active pairing links, D1-enforced insert guards, `Retry-After` cooldown responses, and aggregate usage reporting in the admin dashboard. These are application estimates, not Cloudflare account-wide usage. The Staff Console was visually inspected in frontend-only preview and reports unavailable APIs because that preview has no Worker bindings; the Worker/client production build succeeds. All migrations are applied to isolated local D1. The operations smoke validates synthetic SQL cooldown modes, role gates, audited controls, and aggregate counters; Cloudflare Access JWT/policy behavior and deployed counters remain unconfigured or unvalidated. The initial-admin bootstrap is now validated locally through the editorial smoke, but hosted Access and secret behavior remain pending. Write controls for future interest signals and provider quota integration remain incomplete. Stage 8 remains incomplete.

**Additional progress (2026-12-02):** the seven-day aggregate activity panel now includes archived and reopened-for-review opportunities. It reports counts only and still excludes staff IDs and event-level details.

**Additional progress (2026-12-02):** migration 0011_editorial_workflow_indexes.sql adds state/update ordering for draft and archive queues plus a partial index for the verified published list. It is applied to isolated local D1; index plans and editorial query behavior remain unvalidated.

**Additional progress (2026-12-02):** aggregate budget meters now include a simple linear pace estimate through midnight UTC. It is computed from the existing day counters without adding request-level logs or reader data, and is explicitly labeled as an estimate. It does not model bursts, predict future campaigns, or represent Cloudflare account-wide usage; threshold enforcement still uses the existing per-resource server-side gates. The estimate has build evidence only and needs visual and operational review with real aggregate counter values.

**Additional progress (2026-12-02):** the seven-day operations activity summary now counts manual source-check triggers separately from trust and policy edits. It exposes only an aggregate count, with no source actor or per-event detail.

**Work:**
- Add /admin/operations with separate view/control capabilities.
- Show current mode (Normal, Protect, Cooldown, Core-only), reset windows, app-estimated resource use, forecast, budget cap, source freshness/backlog, AI status, notification backlog/failures, and recent aggregate editorial/system activity.
- Link to Cloudflare's dashboard for authoritative account-wide usage. Do not place a broad Cloudflare API token in the Worker only to reproduce provider metrics.
- Use low-cardinality, batched counters; never write one analytics row per public request.
- Configure a reserve below provider hard limits and the initial notice/protect/cooldown/core-only thresholds. Tune after synthetic load measurement.
- Enforce feature switches in server modules, not only by hiding UI controls. Admins can pause/resume AI, low-priority source checks, interest submissions, nonurgent alert digests, and dynamic write routes.
- Preserve a public read-only catalogue snapshot and show its last update time if API functions are limited.
- Apply short, operation-specific rate limits to expensive writes. Anonymous Telegram opt-in link creation now uses aggregate D1 caps without per-reader identifiers. Avoid blanket throttles for ordinary browsing or shared IP blocks.
- Audit every budget or feature-control change.

**Files:** `web/src/admin/StaffConsole.tsx`, `web/src/admin/StaffConsole.css`, `web/worker/identity/operations-route.ts`, `web/worker/identity/admin-routes.ts`, `web/worker/ingestion/source-scan-budget.ts`, migrations `0002_inference_budget.sql` and `0003_source_scan_budget.sql`, plus shared capability definitions and runbook/privacy inventory.

**Acceptance:** simulated usage triggers each mode before the configured hard cap; dashboard distinguishes app estimates from provider account totals; editors cannot adjust budgets; AI and low-priority tasks stop first; recovery does not duplicate notifications; no raw reader profiles or identifiers appear.

### Stage 9 — Telegram opt-in alerts

**Depends on:** Stages 4, 7 and 8; retention/deletion choice documented before real subscriptions.

**Progress:** `web/migrations/0005_telegram_subscription_storage.sql` defines a separate active-subscription table with ciphertext, 12-byte IV, encryption-key version, keyed lookup digest/version, selected alert categories, and consent/update timestamps; it has no raw chat-ID column. `web/worker/notifications/telegram-routing-crypto.ts` adds AES-GCM encryption/decryption with subscription-bound additional authenticated data and a separate HMAC-SHA-256 lookup key. `web/worker/notifications/telegram-bot-api.ts` adds a private-chat-only sender, response-size and timeout bounds, safe error codes, bounded `retry_after` handling, and an uncertain outcome for network ambiguity to avoid blind duplicate retries. Migration `0006_telegram_opt_in_linking.sql` adds a 15-minute one-time link challenge and consent-policy version. Migration `0012_telegram_link_creation_budget.sql` adds aggregate per-day creation counts, a below-70% daily stop, and an active-challenge cap enforced by D1. `web/worker/notifications/telegram-opt-in.ts` implements the same-origin link-request endpoint, cooldown response, a secret-header-protected Telegram webhook for private `/start` and `/stop` commands, encrypted chat-ID storage only after the user starts the bot, and hourly cleanup of expired challenges and old aggregate windows. Migrations `0008_operational_feature_controls.sql` and `0009_telegram_delivery_queue.sql` add a separate admin pause control, minimal event/digest state and app-level send budget. `web/worker/notifications/telegram-delivery.ts` builds opt-in daily digests for new opportunities, confirmed funding and deadlines within seven days; it limits the batch and item count, paces private chats, reserves budget atomically, rechecks current publication/evidence/preferences before sending, cancels stale items, and avoids blindly retrying an ambiguous outcome. `/api/admin/operations` reports aggregate Telegram queue, delivery-budget, and link-creation usage, with administrator-only pause/resume controls. The scheduler invokes delivery hourly but digest items are due at the next 09:00 UTC slot. Linking and delivery remain disabled without deployment switches, approved retention-policy version, keys/secrets, HTTPS app URL, applied migrations and explicit dashboard controls. The new `npm run smoke:telegram:local` validates the flow using only synthetic D1 records and a strict API mock: deployment and delivery gates, category/policy capture, webhook secret, group rejection, encrypted routing, `/stop`, evidence-backed funding delivery, budget settlement, and duplicate prevention pass. No real subscriber or message has been used. Retention periods, live secret/key handling and rotation, uncertain-send reconciliation, Cloudflare scheduling, and actual provider behavior remain open before activation; Stage 9 is locally validated but not ready for live accounts. Automated blind retry is intentionally absent.

**Additional progress (2026-12-02):** the Telegram settings panel explains that a fresh setup link updates categories on the same private chat without an app account or another stored user identifier. The bot confirmation follows the observatory's service and operator settings. The disposable smoke harness now exercises opt-in through scheduled delivery and `/stop` without contacting Telegram.

**Work:**
- Implement Telegram linking as a deliberate opt-in flow. Do not send a message until a user completes the flow and chooses categories.
- Store an internal subscription ID, encrypted chat identifier and keyed lookup digest, selected categories/reminder type, consent/update timestamps, and minimal delivery/deduplication state. Keep the bot token and encryption keys in server-side secrets.
- Allow category changes by completing a fresh setup link for the same private chat; `/stop` unsubscribes and deletes the routing record. Keep the privacy notice clear. Do not store phone, username, name, location or reader browsing history.
- Send scheduled digests in bounded batches. Apply per-chat pacing, honor retry responses, re-check opportunity status before sending, and use a stable deduplication key.
- Defer low-priority/popularity messages in protection mode; keep high-priority deadline alerts only if budget reserve permits. Never silently discard due items.
- Use synthetic test accounts and mock Telegram API in local tests. Do not expose real bot tokens or test with real subscribers before the data decision.

**Files:** src/features/alerts, src/server/notifications, Telegram webhook/scheduled handlers, secrets example names only.

**Acceptance:** no unsolicited message can be sent; opt-out deletes routing data; duplicate event/retry does not create an alert storm; stale/expired opportunities are not sent as current; cooldown/resume preserves due alerts and priorities; bot token and chat IDs do not appear in logs.

### Stage 10 — Operational readiness and pilot

**Depends on:** Stages 1–9; Drive can remain deferred.

**Work:**
- Add OPERATIONS.md for deployments, migrations, adding trusted sources, reviewing candidates, recovering failed scans, rotating secrets, disabling features, quota reset behavior, and restoring service.
- Run a synthetic load/cooldown exercise for each resource and test reset/recovery.
- Review no-card account state and current provider limits. Do not attach a card or enable paid billing.
- Review applicable accessibility guidance in plain language with the owner and confirm the pilot target.
- Verify retention/deletion controls for editor accounts, audit logs, Telegram subscribers, AI traces, and preferences before real data.
- Pilot with a small opt-in group; review extraction errors, stale dates, notifications, source failures, accessibility, device behavior, quota burn and support workload.

**Progress:** `docs/OPERATIONS.md` records local workflows, privacy boundaries, resource controls, and remaining operational gaps. `docs/PILOT_READINESS.md` distinguishes disposable synthetic validation from the outstanding hosting/no-card, identity/bootstrap, retention, real source approval, optional model evaluation, Telegram key/account, rendered accessibility, and live operations gates. Current synthetic smoke scripts cover editorial lifecycle, reviewed source intake, AI safeguards without calling a model, aggregate operations and guardrails, and private Telegram behavior against a strict mock. These checks do not authorize remote services; Stage 10 remains incomplete.

**Acceptance:** dashboard accurately shows operations and mode; public catalogue survives optional subsystem failure; operator can stop ingestion/AI/alerts; deletion paths are demonstrated; no unresolved high-risk security or data handling issue is hidden; all known limitations are documented.

### Stage 11 — Optional Drive sync

**Depends on:** Stage 3 and separate OAuth setup.

**Work:** request only Google Drive app-data scope, store preferences only in the app-specific folder, keep OAuth access/refresh tokens out of D1, add reconnect/disconnect/delete flow, and preserve local-only use if OAuth fails.

**Gate:** do not add Drive OAuth until the owner decides cross-device sync is worth its additional permissions, provider dependency, and maintenance.

**Acceptance:** authorization scope is minimal; disconnect and deletion work; no sync token or preference content appears in application logs; the feature is optional and can be disabled.

### Stage 12 — Post-pilot interest signal, popularity digest and content library

**Depends on:** pilot feedback and explicit design decisions.

**Work:**
- Prototype “I’m interested” before star-rating: agree what it measures and how counts are worded.
- If approved, one pseudonymous per-device-per-opportunity signal; store only keyed digest, allow change/remove, keep individual signals private, aggregate publicly, suppress very small counts, rate-limit submissions, and document the multi-device/abuse limitation.
- Add popularity reminders only as an explicit opt-in digest using aggregate signals and the subscriber's separate alert categories.
- Add guides/FAQs/glossary/preparation information as reviewed content with citations, content owner, status, last-reviewed date, version history, related opportunities and tags. AI drafts require human approval.
- Recheck write load and budget burn; keep interest writes/digests under resource policy.

**Acceptance:** popularity means reader interest, not event quality or funding; no cross-opportunity reader behavior profile is created; public endpoints return aggregates only; reminders are deduplicated and can be disabled; guides are cited and editorially reviewed.

### Stage 13 — Optional WhatsApp adapter

**Depends on:** owner accepts potential per-message charges and completes Meta's business account/phone setup. This stage is outside the strict no-card pilot unless Meta confirms the exact use case can stay within an available free allowance.

**Work:** verify a test WhatsApp Business Platform account and number; create and submit the necessary alert templates; add a WhatsApp opt-in flow, verified webhook and channel adapter; store only the WhatsApp identifier, consent, categories and minimal delivery state; support STOP/unsubscribe and deletion; honor template, quality, rate and cost limits; include per-channel budget and dashboard counters.

For a zero-cost fallback, add only a user-initiated “Share via WhatsApp” action that opens a prepared roundup link for the user to send. Do not automate a personal WhatsApp account or imply that a manually shared link is a bot alert.

**Acceptance:** no user is messaged before explicit WhatsApp opt-in; business-initiated templates are approved; the system halts or degrades before an owner-defined spend cap; opt-out removes the subscription; WhatsApp is independently switchable from Telegram; if the adapter is disabled, catalogue and Telegram remain unaffected.

## 5. Design traceability and review matrix

For each stage, the executor must record the implementation evidence and any deviation.

| Design requirement | Implementation evidence to inspect |
|---|---|
| Public catalogue; no reader account | Public route guards, UI navigation, schema contains no general reader table |
| Shareable public browsing | `web/src/domain/shareUrl.ts`, detail copy-link control, direct ID lookup in `web/worker/catalogue-api.ts` |
| Discovery-first outreach | Landing feed surfaces new/updated, deadline, funding-support and specialty routes; Browse/search is secondary; public cards are shareable |
| First-run personalization | Field selection and suggested interests are optional, editable, stored locally, and used for transparent on-device matching |
| Funding clarity | Cards summarize the support state; detail view carries amount, coverage, eligibility, deadline and evidence without claiming unsupported funding |
| Preferences local by default | Preference storage module and browser controls; no preference API call in default use |
| Evidence-backed opportunity facts | Domain contract, evidence table, public detail UI, source link on decision-critical fields |
| Trusted-source workflow | Source allowlist, candidate status transitions, editor review screen |
| AI cannot auto-publish unsupported claims | Model schema, deterministic validation, review gate, model failure behavior |
| Admin/editor distinction | Server-side role checks, admin-only dashboard/control routes, negative authorization evidence |
| Telegram explicit opt-in | Pairing flow, subscription schema, message sender gate, unsubscribe/delete behavior |
| Resource protection | Budget config, warning/auto-degrade modes, server-side enforcement, cooldown/recovery evidence |
| Minimize user data | Schema/log review, data inventory, deletion controls, no reader profile |
| Responsive and accessible UI | Narrow-screen screenshots/manual walkthrough, keyboard/focus checks, screen-reader checks at pilot gate |
| Refined visual system | Consistent type/color/spacing tokens, purposeful lightweight graphics and one icon family; desktop/mobile screenshots show clear hierarchy and no decorative overload |
| Scale only when measured | Baseline usage metrics and recorded trigger before adding queues/search providers/database split |
| Future ratings/content | Extension module/schema seams and documented post-pilot gates; do not implement prematurely |

**Design comparison procedure:**
1. For the stage's acceptance criteria, cite exact file(s), route(s), schema table(s), or observed behavior that satisfies each one.
2. Mark each requirement Pass, Partial, Fail, or Not in scope.
3. For Partial/Fail, list the smallest corrective action and owner; do not describe the stage as complete.
4. Record any design change in IMPLEMENTATION_PLAN.md first, including why it changes, affected user data/resource cost, and acceptance impact.
5. Do not substitute a passing build for behavior validation. A successful compile does not prove authorization, responsive layout, data minimization, or cooldown behavior.

## 6. Executor completion report

At the end of each stage, return:

- Stage and status.
- Files changed.
- User-visible and operational behavior delivered.
- Commands/build checks run and outcomes; do not claim checks that were not run.
- Design traceability results: Pass/Partial/Fail/Not in scope with evidence.
- Data and resource impact.
- Decisions or gates needing owner input.
- Known limitations and smallest safe next step.

A stage is complete only when its acceptance checks pass, the traceability review is recorded, and no unresolved design decision was silently guessed.







