# GEM-Oppserve Implementation Plan

**Status:** Implementation in progress  
**Repository:** https://github.com/MoazElgabry/GEM-Oppserve  
**Local checkout:** `D:\Github\GEM-Oppserve`  
**Scope:** This plan remains the architectural baseline. A local React/TypeScript/Cloudflare scaffold and an initial discovery-interface prototype now exist under `web/`. No hosted services, accounts, secrets, live opportunity records, or deployment have been created.

## 1. Product goal

Build a responsive web/PWA observatory that actively introduces Grand Egyptian Museum researchers to verified opportunities to publish or present research, including conferences, journals, calls for papers, posters, fellowships, funding, and fee waivers. The default experience should support awareness and exploration even when someone does not know an event name or arrive ready to search.

The system should monitor trusted sources automatically, place unfamiliar sources in an editorial review queue, and preserve evidence for each important claim. Researchers should be able to filter opportunities without creating a profile or sending their preferences to the observatory.

## 1.1 User decisions captured (2026-12-01)

- The catalogue may be publicly readable; opportunity information is public.
- Ordinary researchers do not need observatory accounts. A small set of editors/admins will need authenticated access. The Research and Publications department or project team can own content decisions; technical administrators manage application access/configuration.
- Bread & Batch currently works on Cloudflare without a payment card, according to the user. This supports trying Cloudflare, but does not yet verify D1, Workers AI, or the newer Workers deployment route on the same no-card terms.
- Personalized Telegram alerts are wanted in the first version, with explicit opt-in.
- When source dates or names disagree, preserve the disagreement and show that it is unclear. Final user-facing labels can be chosen after the prototype is testable.
- Final retention periods need more consideration after a working build. Use synthetic data during development; decide and document retention/deletion rules before storing real editor or Telegram subscriber data in a pilot or production.
- Use a practical accessibility baseline during the prototype; the user deferred a formal WCAG 2.2 AA target decision. Do not claim conformance, and revisit the target before a pilot.
- **Deployment recommendation:** try Cloudflare Workers Builds with Static Assets, so one Worker project can serve the React app, API, and scheduled tasks. Cloudflare recommends Workers Builds for new Git-connected apps. Keep Pages as a fallback because it is already familiar and has worked card-free for Bread & Batch.

## 2. Proposed architecture

- **Frontend:** React + TypeScript + Vite, responsive web app and installable PWA.
- **Preferred Cloudflare route:** Deploy React/Vite static assets and the API Worker together using the Cloudflare Vite plugin, Workers Static Assets, D1/AI bindings, and Workers Builds from this GitHub repository. Cloudflare's current guidance recommends Workers Builds for new Git-connected applications. Keep Pages as a fallback if account feasibility or review favors it.
- **Backend:** The Worker serves API routes, scheduled source checks, and optional Telegram bot handling.
- **Shared database:** A relational database for opportunities, sources, evidence, review state, and audit records. D1 is the pilot candidate, conditional on confirming cardless feasibility and deciding that its data location is acceptable for each data category. If it is not, choose another suitable store for editor identities and Telegram subscriptions while keeping the public catalogue architecture unchanged.
- **AI:** Provider-neutral, optional extraction/classification after the Worker fetches an approved source. The Worker performs source discovery, retrieval, parsing, and change detection; a model does not independently crawl the web. Compare local CPU open-weight models before selecting any production provider. See [Open-weight AI evaluation and provider strategy](OPEN_WEIGHT_AI_EVALUATION.md).
- **Researcher preferences:** Browser-local by default. Optional Google Drive sync stores a small preference document in the user's app-specific `appDataFolder`; it does not copy those preferences into D1.
- **Notifications:** First-version, opt-in personalized Telegram delivery. Store only a Telegram chat identifier and alert categories for users who explicitly opt in. A shared channel remains a lower-data fallback.
- **Potential WhatsApp channel:** Keep notification delivery behind a channel adapter so an official WhatsApp Business Platform integration can be evaluated later. Do not promise automated WhatsApp alerts as part of the no-card pilot; see Section 16.

Cloudflare's published free quotas may fit a small pilot. The user reports that the existing Pages app works without a card; confirm that the chosen Workers deployment, D1, and any Workers AI use can also be enabled without adding one before production. Static asset requests are documented as free and unlimited; Worker/API and AI use remain subject to their separate limits. Cloudflare currently lists 10,000 Workers AI neurons/day in its Free allocation; exceeding the available allowance stops inference until reset unless paid billing is enabled. GLM-5.3 Flash is excluded because Cloudflare's published deprecation date was 2026-11-20 and requests to deprecated models now fail. GLM-4.7 Flash and Gemma 4 remain hosted comparison candidates, but the requested sub-3B open-weight models are not available as Workers AI models in the current catalog. Compare these hosted candidates against CPU open-weight models before choosing any default. Free-plan model availability does not by itself confirm cardless access for this account, and inference must remain optional. Recheck model availability, pricing, retention, and no-card access before launch because catalog and terms change. The Workers Static Assets Vite integration does not expose `ctx.access` to the Worker, so API authorization must use a separately verified identity/session flow; an Access gateway may be an additional boundary, not the sole role check.

## 3. Product and data model

### Opportunity

Store a stable ID, title, organizer, canonical source URL, opportunity type, specialties, location/online format, dates, deadline, eligibility, fee/currency, funding or waiver status, last checked time, publication status, and change history.

For each factual field that affects a decision—especially deadline, eligibility, cost, and funding—retain source evidence: the page URL, supporting excerpt or structured-data location, retrieval time, and extraction confidence. Funding should use explicit values such as **Confirmed**, **Not found**, and **Unknown**; never infer that funding is available from vague wording.

### Source

Store name, official URL/domain, trust status, fetch method, check cadence, last successful check, and failure state. Only approved/trusted sources may publish automatically. New sources and low-confidence changes enter review. If authoritative sources disagree, preserve both evidence records and expose an interim “details conflict / still checking” state; choose polished user-facing wording after pilot feedback.

Treat source role as part of the evidence workflow: each citation records whether it is an original authority, a discovery source, or not yet assessed. An aggregator or newsletter is a discovery channel, while the original organizer, publisher, or funder is the preferred authority for dates, eligibility, fees, and support. Keep both source links when useful and show which one supports each claim. The citation role is descriptive: it does not establish that a claim is correct, make a source trusted, or bypass human evidence review. A link on a candidate may be proposed as a new source, but it remains an untrusted suggestion until a human confirms the organization and official homepage and an administrator approves it. Never auto-trust or fetch a newly discovered host. Retain concise attributed excerpts and original links; do not mirror whole newsletters. Explicitly check whether Egyptian applicants and institutions qualify before presenting funding as relevant.

The registry records a suggested source category and relevant specializations, using the same broad-field taxonomy as opportunities, so editors can review coverage and gaps. These are editor-supplied classifications, not evidence of trust or authority; an administrator can correct them through a versioned, audited profile edit. Keep the first monitored set small and diverse; expand after observing freshness, source quality, and daily scan use. HTML pages, PDFs, newsletter parsing, sitemaps, and APIs are future collection methods that each need a reviewed bounded parser and policy. An aggregator source tier must never bypass source approval, evidence, or publication checks.

### Review and audit

Record who approved/rejected an unfamiliar source or edited/published an opportunity, when it happened, and what changed. Archive expired opportunities; do not silently erase their history.

### User data

- Readers: no observatory account/profile by default.
- Local preferences: specialties, filters, saved and hidden opportunity IDs in browser storage.
- Optional Drive preferences: same minimal preference set in the user's Drive app-data folder.
- Editors/admins: authenticated identity and role only.
- Editors/admins: minimum identity and role data needed to protect editorial actions.
- Personalized Telegram alerts: Telegram chat identifier plus alert categories, only after opt-in.

Do not collect researcher names, emails, department, research interests, or Google identity for ordinary browsing unless a later institutional requirement makes it necessary.

## 4. Source discovery and AI workflow

The focused implementation path is assessed in [CRAWLER_ARCHITECTURE_ASSESSMENT.md](CRAWLER_ARCHITECTURE_ASSESSMENT.md): retain the bounded Worker collector for RSS/API and likely small approved HTML/sitemap checks; because no local machine will run jobs, use public-repository GitHub Actions for a manually dispatched benchmark and optional bounded Python/open-weight batch processing. Keep Workers as the authoritative source registry, routine feed checker, D1 writer and review/publishing service. Use a narrow authenticated handoff/import API for Actions work; do not grant Actions direct D1 access or publish model results. Discovery Levels A and one-hop B are pilot-feasible. Open-ended discovery is a later bounded research process, not an exhaustive free crawler. Store source/document provenance and short claim evidence by default, not permanent full-page snapshots. Public source text is low-confidentiality data, but service integrity, secrets, editor access, user-linked alert data, safe URL handling, source terms, and crawl politeness still require protection.

1. Maintain an initial curated registry of the official sources named in the exploration: ICE XIV, CRE Bonn Annual Meeting, CIPEG Annual Meeting, ICOM General Conference Rotterdam, AIC Annual Meeting, CRE Annual Meeting, and IIC Biennial Congress. Resolve duplicate or ambiguous labels such as CRE Annual Meeting versus CRE Bonn Annual Meeting during source verification.
2. Define a collection contract per source: approved hostnames and paths, fetch method, cadence, timeout and response-size limits, redirect rules, and contact/escalation route. Check and honor applicable published robots.txt rules; robots.txt is not authorization to access a site. Do not bypass authentication, access blocks, or source restrictions. If a source disallows automated collection, use an approved feed/API or editor-assisted updates.
3. Poll official RSS/Atom feeds, calendars, APIs, sitemaps, structured metadata, or event pages at conservative intervals. Prefer structured feeds where available. Use conditional requests (ETag/Last-Modified) when supported to avoid unnecessary traffic.
4. Normalize and deduplicate candidate items by canonical URL, organizer, title, and event date. Record an observation/change ID, content hash where appropriate, fetch/parser version, timestamp, and before/after field values. Retain full page snapshots only when source terms, retention policy, and storage budget permit.
5. Use AI to return schema-constrained fields and specialty tags with field-level source evidence. Treat fetched page content as untrusted input, including embedded instructions; the model gets no publishing authority, secrets, or arbitrary tools. Record model, prompt, and schema version for generated fields.
6. Validate dates, time zones, URLs, currencies, required fields, evidence links, and redirect destinations with deterministic code. Conflicting dates, stale deadlines, malformed structured data, or unsupported funding claims must not silently overwrite verified values.
7. Auto-publish only qualifying updates from trusted sources when the decision-critical fields have evidence and pass deterministic checks. Route unfamiliar sources, material changes to deadlines/fees/funding, conflicts, and low-confidence extractions to editor review.
8. Keep the collector useful if AI is unavailable: retain candidates or mark the scan incomplete rather than inventing or dropping facts silently. Record source failures and surface stale-source status in editorial views.

Model decision update (checked against Cloudflare's official catalog on 2026-12-02): GLM-5.3 Flash is excluded because Cloudflare's November 5 notice states that requests to it stopped returning responses on 2026-11-20 and now fail with HTTP 410. The first evaluation queue is `@cf/zai-org/glm-4.7-flash`, followed by `@cf/google/gemma-4-26b-a4b-it`. Cloudflare lists both among models available on the Workers Free plan and marks both as zero-data-retention models. Their current neuron rates differ: GLM-4.7 Flash 5,500 input / 36,400 output neurons per million tokens; Gemma 4 9,091 / 27,273. GLM is cheaper on input but more expensive on output, so total cost depends on prompt/output mix. Free-plan availability does not establish cardless setup on the user's account, and this does not establish which model is more accurate or “smarter” for GEM opportunity extraction. Keep model ID and rates in the adapter registry, use provider usage token counts for app-side neuron estimates, cap the app below the account's available daily allocation, and select a default only after representative evaluation. Recheck model availability, pricing, no-card access, and retention before launch. Sources: [planned model deprecations](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/), [GLM-4.7 Flash model page](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/), [Gemma 4 model page](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/), [Workers AI free-plan model availability](https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/), and [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/).

## 5. Discovery, search and relevance

On first visit, invite the reader to choose one or more fields from a pre-made list, then show suggested sub-interests and opportunity types based on those fields. Keep the choice optional, allow “not sure” and skip, and save it on-device by default. Use those choices to shape a discovery feed immediately; explain why an opportunity is shown and keep the general feed available.

The draft field list should cover broad cross-disciplinary areas such as Archaeology and Egyptology; Conservation and Heritage Science; Collections and Curatorial Practice; Museum Studies and Cultural Heritage; History, Anthropology and Material Culture; Architecture and Built Heritage; Digital Heritage, Imaging and Documentation; Education and Public Engagement; and Archives, Publishing and Research Practice. Treat this as a starter taxonomy to refine with actual use, not an official GEM department list. For each chosen field, suggest a small set of narrower interests and opportunity types (publication, presentation/poster, funding/travel support, training/workshop); allow users to edit the suggestions rather than assuming every person in a field wants the same things.

Surface useful routes into the catalogue: newly found or materially updated opportunities, deadlines approaching, funding/fee-support opportunities, and browse-by-specialty or format. Search and detailed filters remain available as a secondary “Browse” task for people who already know what they want.

Use ordinary database fields and indexes for exact filters: specialty, format, deadline window, location, funding status, and open/closed state. Order discovery sections with transparent rules such as freshness, deadline proximity, confirmed support, and a local field/interest match. Explain the sort and match reasons. Do not present algorithmic ranking as editorial endorsement or as a quality/eligibility judgment.

Do not use generative AI to decide eligibility or assert funding. Add semantic/vector search only if a pilot shows that keywords and structured filters miss useful results. User preference matching should happen in the browser by default.

Use opt-in Telegram alerts and digests to proactively reach researchers who choose that channel. Also make opportunity cards and discovery sections easy to share as public links; consider a shareable weekly roundup that editors can circulate through existing communication channels without the observatory collecting those channels' recipient lists.

### Visual direction

Aim for a polished, refined editorial feel: modern, warm, and confident, with generous spacing and a strong typographic hierarchy. Use a restrained museum-adjacent palette (warm neutral surfaces, ink-like text, one deep blue/teal primary, and a muted sand/brass accent); reserve a clear high-contrast warning color for deadlines and errors. Treat these as starting tokens to review in a visual prototype, not a fixed brand identity.

Use a distinctive but readable heading face with a highly legible body/UI face, preferably bundled locally to avoid unnecessary third-party requests. Add a small number of purposeful vector illustrations for first-run field selection, discovery sections, empty states, and editorial guidance. A consistent outline icon family can help users scan opportunity type, format, deadlines, funding, and source status; pair icons with text labels where meaning matters. Avoid decorative icons on every card, excessive badges, heavy shadows, generic Egypt-themed clip art, and any use of GEM logos or official brand elements without authorization. Use only images with clear reuse rights and attribution where needed.

Keep illustrations lightweight and responsive, respect reduced-motion preferences, and never rely on color alone for status. Decorative graphics should not compete with the opportunity title, deadline, funding state, or evidence. The admin dashboard may be denser, but should use the same tokens and keep health/resource states immediately scannable.

## 6. Authentication and permissions

The catalogue is public and readers browse without accounts. Protect only editorial and administrative operations. Keep sign-in limited to a small, explicitly authorized editor/admin group; do not create public registration or reader accounts. The authorization core accepts a verified identity-provider adapter, while current protected route wiring is specifically coupled to Cloudflare Access.

Protect editor/admin routes and enforce authorization in the Worker for every privileged operation. Suggested roles:

- **Researcher:** browse and manage local preferences.
- **Editor:** approve sources, review candidates, publish and correct opportunities.
- **Administrator:** assign privileged roles, manage configuration, view the operations/resource dashboard, and activate resource-protection controls.

Require MFA for privileged users, use least privilege, keep a server-side role allowlist/table, and audit role and publication changes. Hiding admin buttons in the UI is not authorization. Cloudflare Access is not the assumed pilot provider: its current Zero Trust onboarding requires payment details even for the $0 Free plan, conflicting with the no-card requirement. Google OIDC is a candidate only; verify account setup and no-card eligibility before selecting it. Preserve a provider-neutral staff subject mapping and change the protected route composition only after that gate is resolved.

## 7. Privacy and security controls

Use OWASP ASVS 5.0 Level 2 as a verification checklist, not as a certification claim. Before launch:

- Use HTTPS; keep Worker and Telegram secrets in server-side secret storage.
- Restrict D1 access to server-side code. Never put database credentials or privileged tokens in frontend code or Git.
- Use D1's provider-managed encryption at rest and TLS in transit, while still enforcing application-level authorization.
- Do not cache personalized responses in public service-worker caches.
- Keep analytics off unless the project owner chooses a privacy-preserving option with a clear need.
- Minimize log contents and retention; exclude preference values, OAuth tokens, Telegram IDs, and sensitive query details.
- Provide clear controls to disconnect Drive, clear local preferences, unsubscribe from alerts, and delete the associated alert record.
- Protect ingestion against hostile pages and prompt injection: allowlist source domains, restrict fetch methods, validate destinations/redirects, rate-limit requests, escape displayed content, and never let model output publish directly.
- Before any real-user pilot, review hosting, identity, log retention, incident response, applicable law, and platform terms as the project owner.

Google Drive sync should request only the app-specific `drive.appdata` scope, explain the permission, keep tokens out of the observatory database, and provide disconnect/delete behavior. Google OAuth configuration and any verification or Workspace administrator approval must be checked during setup. The app-data folder is hidden from normal Drive browsing and has API-specific deletion constraints; implement and verify deletion using a supported Drive API operation rather than assuming files can be trashed.

## 8. Implementation phases and acceptance gates

### Phase 0 — Decisions and feasibility

Confirm the editor identity method and role-management path, test cardless setup for Workers Builds/D1/Workers AI, verify the initial source list and English-only scope, and prepare the data inventory. Public catalogue access and first-version opt-in Telegram alerts are confirmed.

Create a data inventory covering browser preferences, Drive sync, editor identities, logs, AI requests, and Telegram subscriptions. Record purpose, data elements, processor/storage location, access, and deletion path; leave retention periods explicitly undecided until the working build is reviewed. Test whether Workers Builds, D1, and Workers AI can be enabled without a card. Use Workers Builds + Static Assets as the planned route; fall back to the familiar Pages route if the new route cannot meet the no-card constraint.

**Gate:** No production service or billing method is enabled until cardless feasibility is checked and the project owner has documented the data handling and hosting choices.

### Phase 1 — Repository foundation and discovery interface

Add project documentation, React/Vite app shell, responsive navigation, first-run field and interest onboarding, a discovery-led home/feed, browse/search and filter views, opportunity detail views with expanded funding evidence, taxonomy, local preferences, sample records, and PWA shell. Keep opportunity data in a typed contract from the start.

**Acceptance:** Desktop and phone layouts work; first-time visitors are invited to choose fields and suggested interests before seeing a tailored Explore feed; users can choose multiple fields, edit suggested interests, select “not sure,” or skip; choices persist locally with a clear reset option; browse/search remains easy to reach; no reader account or preference API exists. Opportunity cards show a plain-language match reason and a concise funding/support state; the detail view shows fuller amounts, eligibility, what is covered, evidence and uncertainty where available. Follow a practical accessibility baseline during the prototype; the formal WCAG 2.2 AA target is deferred until the pilot decision.

### Phase 2 — Shared API and catalogue

Add Worker API and D1 schema for sources, opportunities, evidence, review status, and audit events. Seed only verified source metadata and sample opportunity records clearly marked as fixtures.

**Acceptance:** Public/read API returns only published items; review records and editorial operations cannot be read or written by ordinary requests.

### Phase 3 — Collection and editorial review

Add scheduled fetching, deduplication, field validation, failure tracking, and candidate review screens. Start with a small subset of official sources before expanding to the whole list.

**Acceptance:** Unfamiliar sources are not published automatically; each candidate retains field-level evidence and an observation/change record; source outages and freshness are visible; duplicate detection is explainable; the collector honors its per-source contract and records blocked or failed fetches without bypass attempts.

### Phase 4 — AI extraction

Add Workers AI behind an adapter so model IDs can be changed without changing the domain model. Evaluate at least two eligible model choices against a small, human-checked corpus containing varied pages, deadlines, fee/waiver statements, and ambiguous cases.

**Acceptance:** Schema validation rejects malformed output; unsupported claims are marked unknown or sent to review; quotas/errors do not corrupt or silently suppress records; model use stays within the approved no-card limit. The evaluation corpus includes prompt-injection text, conflicting/stale dates, ambiguous eligibility, unsupported funding/waiver wording, and malformed page metadata. Measure field-level correctness and evidence support; model confidence alone never authorizes publication.

### Phase 5 — Editor/admin access

Choose a sign-in method for the small editor/admin group (for example, a protected allowlist or identity provider), assign editor/admin roles, protect server routes, and add audit logging and privileged MFA. Include an administrator operations dashboard for source health, publishing activity, alert delivery, resource usage, and feature cooldown status. Do not create accounts for ordinary readers.

**Acceptance:** Unauthenticated users cannot perform editorial actions; editors cannot use administrator-only controls; role removal takes effect; admin actions are attributable; dashboard data excludes raw reader preference and Telegram identifier values.

### Phase 6 — First-version Telegram alerts and optional Drive sync

Implement individualized Telegram alerts with explicit opt-in, alongside local preference storage. Add Google Drive preferences sync as an optional separate feature. Keep the catalogue and local-only filters functional if either integration is unavailable.

**Acceptance:** Telegram stores only the opted-in chat ID/categories; unsubscribe deletes the subscription; no message is sent before opt-in. Drive stores only the preference document in app data; disconnect works. Use synthetic Telegram accounts during development. Do not enable real subscriber data in a pilot until retention and deletion choices are documented.

### Phase 7 — Pilot and operations

Pilot with a small editor group and representative researchers. Review false positives, stale deadlines, funding evidence, source failures, accessibility, mobile usability, cost/quota behavior, and deletion/retention paths. Include negative authorization checks for every role and confirm logs/cache do not expose preferences, OAuth tokens, or alert-routing data. Exercise each resource cooldown, verify recovery after its reset window, and confirm the public read-only catalogue remains available. Publish an operations guide for the dashboard, budget controls, trusted source list, and flagged items.

**Acceptance:** Editors can correct bad extraction; users can verify claims from evidence links; system health and source freshness are visible; security/privacy review findings are resolved before wider rollout.

## 9. Open decisions

1. Which sign-in method should protect the small editor/admin group, and who can add or remove those accounts?
2. Do Workers Builds, D1, and Workers AI work on the existing account without adding a payment card?
3. Who will own content review: the Research and Publications department, the project team, or both?
4. What retention periods and deletion responsibilities should the project owner set before real editor/subscriber data is stored?
5. Which visible labels best explain conflicting or uncertain dates and opportunity details? Decide after the prototype is testable.
6. Before the pilot, revisit whether to adopt WCAG 2.2 AA as a formal target; the current choice is a practical accessibility baseline while building.
7. Does the initial source list and English-only scope still fit?

## 10. Best-practice review

The prioritized external review and its cited primary sources are recorded in [BEST_PRACTICES_REVIEW.md](BEST_PRACTICES_REVIEW.md). The recommendations now integrated here include collection contracts and safe redirect handling, source/model/version provenance, an adversarial extraction corpus, a data inventory with retention/deletion paths, concrete accessibility acceptance checks, and a feasibility comparison of Cloudflare Workers Builds/Static Assets with Pages.

These references guide design and verification; they do not establish legal compliance or conformance. The project owner must check applicable laws, platform terms, and any requirements that arise if GEM later formally adopts or hosts the service.
## 11. Reuse strategy: start from proven scaffolds

The GitHub repository was empty when this plan was prepared. Reuse established scaffolds and the existing Bread & Batch UI/PWA patterns rather than writing deployment, offline-shell, or editorial tooling from scratch.

| Area | Reuse | Adaptation and limit |
|---|---|---|
| React + Worker foundation | Cloudflare's React + Vite + Worker API scaffold, created with `npm create cloudflare@latest -- GEM-Oppserve --framework=react`; it includes the Vite/Workers integration and an API route pattern. | Add the opportunity domain, source registry, review workflow, and D1/AI bindings. The starter does not provide those product rules. [Cloudflare React + Vite guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/react/), [Static Assets guide](https://developers.cloudflare.com/workers/static-assets/) |
| PWA shell | `vite-plugin-pwa` generates a web manifest and service worker for Vite/React apps. | Configure cache rules deliberately: precache the app shell, avoid caching identity, preference-sync, and alert API responses, and make stale public opportunity data visibly stale. [vite-plugin-pwa](https://github.com/vite-pwa/vite-plugin-pwa) |
| Existing app patterns | Reuse/adapt the responsive layout, navigation, visual components, manifest, and local preference/export ideas from `D:\Github\Sour dough app`. | Do not carry over Bread & Batch's baking domain model or entire monolithic app state. Its local IndexedDB approach is useful for preferences, but it is not the shared opportunity catalogue. Prefer the PWA plugin over copying its hand-written service worker. |
| Editorial workflow | For an early version, use protected GitHub branches and reviewed pull requests to maintain `sources.json` and normalized public opportunity data. | This can avoid a custom admin dashboard and new editor accounts while editors are few and comfortable with GitHub. It does not give ordinary GEM researchers GitHub accounts or replace an institutional staff login if the catalogue must be private. |
| Search and sorting | Use ordinary typed fields, database indexes or a static JSON index, and transparent ranking rules. | No search framework or generative model is needed for basic specialty/type/deadline filters. Add fuzzy or semantic search only after pilot feedback shows a real gap. |
| Source/AI pipeline | Start with official feeds, APIs, and page templates; reuse Cloudflare Worker scheduling and Workers AI binding examples where the Cloudflare account permits them. | Generic snippets cannot determine GEM's trusted sources, specialties, funding semantics, or evidence policy. Keep model output schema-constrained and subject to the review/validation rules in Sections 4 and 8. |

### Static catalogue alternative (not the current preferred design)

Because reader preferences stay on-device or in the reader's Drive, a catalogue-only first release could use a public, versioned JSON feed generated by GitHub Actions. That would remove the shared D1 catalogue, staff console, source-candidate review APIs, and Telegram routing now represented in this build. It is retained only as a fallback if the project deliberately reduces scope; it is not the recommended path for the current design. Actions may generate enrichment suggestions, but the Worker/D1 workflow remains the canonical data and publishing path.
## 12. Scalability and feature expansion

Build the first release as a modular application, not a collection of services. Keep the public catalogue, source collection, editorial review, alert delivery, and optional personalization as distinct modules with stable interfaces. A single Cloudflare Worker deployment and D1 database can support the pilot; do not introduce microservices, queues, or a separate search platform until measured volume or reliability needs justify them.

Keep the data model ready for growth without collecting future-feature data early:

- Give opportunities, sources, evidence observations, editorial revisions, and content pages stable IDs. Keep source evidence and change history separate from the current published opportunity so corrections do not erase provenance.
- Keep alert subscriptions, future ratings/interactions, and editorial permissions in separate records. Avoid a broad researcher profile that accumulates identity, specialties, browsing history, and behavior.
- Version API and data contracts where needed; use explicit, reviewed database migrations. Add indexes for fields actually used by filtering, alert matching, and moderation.
- Separate public catalogue reads from private editorial and alert operations. Cache only published public data, paginate larger lists, and ensure personalized responses and subscription endpoints are never stored in shared caches or the public service-worker cache.
- Measure source freshness, scan failures, response time, notification volume, database size, and AI usage against the pilot's agreed service expectations. Tune scan cadence, caching, pagination, and AI use before considering a larger infrastructure change.
- Keep model access behind an adapter and deterministic validation/ranking outside the model. Future AI providers or search methods should not require changing the public opportunity contract.

### Later feature: user interest and ratings

Treat ratings and other interest signals as a post-pilot feature. First decide what people are rating (for example, “interested,” save/follow, or a usefulness rating), what the aggregate should communicate, and how it will be used. A popularity signal should mean that users expressed interest; it must not be presented as quality, eligibility, or evidence that funding is available.

There is a privacy trade-off: with a public catalogue and no reader accounts, a rating can be limited to one browser/device using a random opaque identifier, but it cannot reliably prevent repeat voting across devices or prove a unique person. Linking ratings to an account or Telegram identity improves uniqueness but collects more identity data. Make that choice explicit before implementing ratings. If ratings are added, keep individual submissions private, return only aggregate counts or bands publicly, allow a user to change or remove their submission, rate-limit submissions, and provide basic abuse/brigading controls. Do not retain IP addresses or detailed browsing histories as a shortcut for uniqueness.

### Later feature: popularity reminders

Extend Telegram subscriptions only through a clear opt-in setting. A subscriber can choose whether they want ordinary specialty-matched alerts, a low-frequency “popular with GEM readers” digest, or both. Popularity matching can use published aggregate signals and opted-in alert categories; do not infer interests from browsing behavior. A browser-only preference cannot drive a server-sent Telegram message, so the subscriber must separately provide the minimum categories and reminder choice needed for Telegram delivery.

Add notification deduplication and a delivery record sufficient to prevent repeated messages and diagnose failures. Define thresholds, digest cadence, quiet hours, and deletion/retention after seeing pilot use. Include clear unsubscribe and preference-edit controls in every version of the alert workflow. Avoid real-time alerts for every popularity change; digests and thresholds reduce noise.

### Later feature: expanding informational content

Keep guides, glossaries, FAQs, proposal-preparation notes, and event-specific practical information as curated content linked to opportunity IDs and specialty tags. Store editorial status, authoring/review responsibility, last-reviewed date, version history, and citations separately from opportunity facts. AI may help draft summaries, but informational content should require human review before publication and should distinguish official organizer guidance from GEM-authored advice.

### Suggested growth sequence

1. **Pilot:** public catalogue, transparent structured filters, local preferences, editor review, and opt-in Telegram alerts. Collect operational metrics and feedback without reader behavioral tracking.
2. **Interest-signal design:** test a small prototype of “interested”/save or rating UI, agree what the signal means, and decide the anonymous uniqueness/privacy trade-off before storing submissions.
3. **Aggregate popularity:** add a private submission endpoint and public aggregate only after abuse controls, deletion behavior, and user wording are reviewed.
4. **Popular reminders:** add an opt-in Telegram digest using aggregate signals and the subscriber's separately stored alert categories; monitor duplicates, complaints, and unsubscribe rates.
5. **Content library and scale tuning:** add reviewed guides as demand appears; use measured catalogue size, traffic, source volume, and notification delivery to decide whether any cache, schema, or infrastructure changes are needed.

### Growth readiness checks

- A new feature can add its own data and permission rules without expanding the default reader profile.
- Public APIs expose only approved opportunity facts and aggregate interest, never voter identifiers or alert-routing details.
- Any rating/reminder behavior has a user-visible purpose, opt-in where appropriate, correction/deletion path, abuse handling, and a documented retention decision before real data is collected.
- Popularity is labeled as an interest signal and never substitutes for evidence, source authority, or editorial review.
- New editorial guides have an owner, review status, citations, and a last-reviewed date.
- Scale changes are triggered by measured limits or service goals, not speculative traffic assumptions.

## 13. Feasibility review: choices to make before implementation

### Feasibility conclusion

The planned growth—filters, interest counts, Telegram digests, and curated guidance—is feasible without a reader-account system, microservices, a graph database, or a dedicated search engine. It is reasonable to begin with one responsive React PWA, one Worker API, and a relational schema, provided you as the project owner accept where personal data will be processed and stored and the setup meets applicable requirements.

The high-impact caveat is Cloudflare D1 data location. Its current location guidance lists supported hints in North America, Europe, Asia-Pacific, and Oceania, but not Africa or the Middle East. A location hint is not a guarantee; jurisdiction restrictions are only EU, US, and FedRAMP. Since a Telegram chat identifier and editor identity are personal data, do not treat “Cloudflare encrypts data” as a statement that the database is located in Egypt. Decide whether the available location and processing model are acceptable for this independent project, taking applicable requirements into account. [D1 data location](https://developers.cloudflare.com/d1/configuration/data-location/)

### Database: concrete starting recommendation and limits

If you decide Cloudflare's data handling is acceptable for the relevant records, use D1 as the pilot relational database. The catalogue, sources, evidence, editorial workflow, alert subscriptions, and later interest signals fit relational data and benefit from constraints and joins. D1 is suitable for the expected small editorial team and a museum-focused audience; it should not be described as unlimited scale.

The current Free limits are 500 MB per database, 5 GB account storage, and 10 databases per account; Free-plan daily row-read/write limits are enforced. Each database processes queries serially, so a burst of ratings or alerts can queue writes. A D1 database has a 10 GB maximum on Paid plans too. These constraints do not rule it out, but they favor caching public reads, batching writes, avoiding polling per browser, and watching actual read/write metrics. Recheck the live limits and cardless account eligibility at setup. [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 index and query guidance](https://developers.cloudflare.com/d1/best-practices/use-indexes/)

Use one database initially if approved, but keep logical modules separate in code and in tables. Avoid creating a D1 database per user or a database per feature. Create a second physical store only if data-location policy or measured write contention requires it. Keep the data-access seam narrow so the subscription store can use a different approved adapter without rewriting the public catalogue or UI.

### Data structure to establish now

Use normalized tables and stable IDs rather than embedding one-off lists in opportunity rows:

- opportunities: current approved public record and publication state.
- sources: official source metadata and trust/review status.
- opportunity_sources: many-to-many links between records and sources.
- evidence_observations: field-level evidence, observation time, extractor/schema version, and conflict state.
- opportunity_revisions: editor and system changes with before/after values and actor/time.
- specialties, opportunity_specialties, and controlled vocabularies for type, format, and funding status.
- staff_access: internal random staff principal, identity-provider name and opaque subject mapping, role, active flag, and creation timestamp. Never store passwords or provider tokens; keep provider details and the principal out of the public catalogue.
- telegram_subscriptions: only after opt-in; keep its fields and access separate from editorial and public catalogue queries.
- Later, interest_signals and content_pages with their own access, deletion, and review rules.

Use database constraints for uniqueness and valid relationships; index the actual filter and lookup paths, not every field. Keep timestamps in UTC and expose a stable, versioned public opportunity shape. Apply reviewed, versioned SQL migrations. Drizzle supports D1 and can provide typed query/schema helpers; keep generated SQL migrations as the reviewable source of schema changes and run them through Wrangler's migration process. If you decide D1 is not suitable for personal data, keep the domain/data-access interface and evaluate another relational provider before committing to a provider-specific ORM. [Drizzle + D1](https://orm.drizzle.team/docs/sqlite/connect-cloudflare-d1), [D1 migrations](https://developers.cloudflare.com/d1/reference/migrations/)

### Privacy and security implications of future signals

The detailed implementation baseline for data boundaries, staff access, encryption, sessions, logs, and readiness gates is in [SECURITY_PRIVACY_MODEL.md](SECURITY_PRIVACY_MODEL.md). Apply it to every stage below; it does not claim legal compliance or security certification.

Do not add a general reader account or behavior profile just to support popularity. The best initial signal is likely an “I’m interested” action rather than a star rating: it directly measures likely participation and avoids implying that an event is high quality. Keep the label and aggregate wording explicit (“readers interested”), never “best” or “recommended.”

If GEM later accepts anonymous device-level signals, use a random token held on that device and store only a keyed digest with the opportunity ID. Enforce one active signal per token/opportunity, allow replacement/removal, and do not reuse a single public voter ID across all opportunities. This is pseudonymous data, not proof of one person: users can clear storage or use multiple devices. A challenge such as Turnstile may reduce automation but cannot establish unique people; it is another processor to disclose and evaluate. Turnstile offers free modes and documents WCAG 2.2 AA accessibility, but adding it should follow a demonstrated abuse problem and privacy review. [Turnstile overview and accessibility](https://developers.cloudflare.com/turnstile/)

For Telegram, store no username, phone number, or researcher name unless a later need is justified. Recommended fields are an internal random subscription ID, an encrypted chat identifier, a keyed lookup digest, selected alert categories, selected reminder types, opt-in/update timestamps, and the minimum delivery state needed to avoid repeats. Keep the encryption key as a Worker secret; never log the identifier or digest. App-level encryption can reduce exposure from a database-only copy, but it does not change the provider's data location or protect a compromised running Worker. Tell users Telegram receives their messages and account identifiers. STOP/unsubscribe must remove the active subscription and its lookup record.

### Notifications and workload

For the first release, a scheduled Worker can select due alerts in bounded batches and write a minimal delivery/outbox record with a stable deduplication key. Keep each batch short, retry transient failures, and expose failed deliveries to an administrator without putting chat IDs in logs. Do not send a message on every interest-count change: compute a digest or threshold crossing.

If traffic later makes scheduled batches unreliable or too slow, move the work to a queue behind the same notification module. Queues provide at-least-once delivery, so consumers must deduplicate; a rare duplicate remains possible if Telegram accepts a message but the Worker fails before recording success. A dead-letter queue and operator retry path become worthwhile when message volume justifies them. [Queues delivery guarantees](https://developers.cloudflare.com/queues/reference/delivery-guarantees/), [Queues dead-letter queues](https://developers.cloudflare.com/queues/configuration/dead-letter-queues/)

### Libraries and frontend structure

Keep the baseline React + TypeScript + Vite + Cloudflare Vite/Workers integration. Choose a small number of maintained libraries with direct purpose:

- **Database:** Drizzle ORM/Kit only if D1 is approved; use versioned SQL migrations and keep database access behind domain modules such as OpportunityStore, SubscriptionStore, and InterestStore.
- **Runtime validation:** a schema validator such as Zod at API and AI-output boundaries. TypeScript types alone do not validate untrusted network/model data at runtime.
- **Navigation and filters:** use URL parameters for shareable catalogue filters and pagination; keep local-only preferences (saved items, specialty defaults, hidden items) on-device. Use localStorage for the small preference record and IndexedDB only if offline catalogue caching needs it.
- **UI primitives:** use semantic HTML for the core list/detail/filter views. For dialogs, menus, comboboxes, and other interaction-heavy controls, consider React Aria Components rather than hand-building keyboard and screen-reader behavior. Style these with the app's own small design-token layer so the museum interface is not locked to a large visual theme. Component primitives help but do not establish WCAG conformance; retain the planned keyboard, zoom, touch, and assistive-technology review. [React Aria / Spectrum accessibility and adaptive interaction](https://react-spectrum.adobe.com/)
- **Search:** start with indexed structured filters and an accessible filter drawer on mobile; do not add Algolia, Elasticsearch, vector storage, or a large search framework until observed catalogue size or search feedback demonstrates a need.

Organize UI by product areas—catalogue, opportunity detail, preferences/alerts, editorial review, and future guides—with shared typed records and components. Keep future popularity counts as a small, optional element on cards and detail pages; do not let them replace deadline, fee/funding status, evidence, or source freshness. Add dedicated settings for alert types and digest cadence instead of making the catalogue screen carry account-like settings. Curated guidance should have its own listing/detail views and link back to related opportunities.

### Choices: make now vs defer

**Make now:** stable opportunity/source/evidence IDs; normalized specialties and formats; versioned migrations; data-access seams; public/private route separation; URL-based filters; no reader profile; opt-in alert data separated from public facts; mobile-first shared UI primitives; a written data inventory.

**Defer until pilot evidence:** ratings versus “interested”; vote uniqueness strength; popularity threshold; digest cadence/quiet hours; anonymous abuse controls; semantic search; separate queue; separate database/provider; full CMS; advanced personalization; user accounts.

**Gate before live personal data:** You, as project owner, choose the identity provider and data location/processing approach, document encryption/key ownership and retention/deletion, and provide a clear Telegram disclosure. This plan does not assume GEM approval is required for your independent build. Revisit the gate if GEM later formally adopts, hosts, or requires integration with the service.

## 14. Resource guardrails and administrator operations dashboard

### Resource budget model

Design to the Free service limits, but do not use the provider's hard limit as the application's target. Cloudflare currently documents Workers Free at 100,000 Worker requests per day (with a 10 ms CPU limit per request), D1 Free at 5 million rows read and 100,000 rows written per day plus 500 MB per database, and Workers AI at 10,000 neurons per day. D1 and Workers/AI usage have their own counters and windows; the D1 and Workers limits apply at account scope, so other projects can consume part of the same allowance. Recheck these values before launch. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [D1 pricing and quotas](https://developers.cloudflare.com/d1/platform/pricing/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)

For each resource, configure a lower observatory budget based on the actual remaining account allowance after other projects and an explicit reserve. Treat the percentages below as starting defaults to tune during a synthetic load trial, not permanent guarantees:

- **Notice (50% of the observatory budget):** show a dashboard warning and forecast whether usage will reach the cap before reset.
- **Protect (70%):** reduce nonessential work, such as slowing low-priority source checks and postponing nonurgent alert digests.
- **Cooldown (85%):** pause AI extraction and popularity/interest writes; defer low-priority notifications.
- **Core-only reserve (95%):** stop optional writes and scheduled jobs, keep cached public catalogue and essential admin health views available where the platform still serves them.

Use both percentage thresholds and a burn-rate forecast. If usage is rising fast enough to reach the project cap before the quota window resets, enter the relevant protection mode early. Keep a reserve for account-wide use, errors, and recovery. Do not make the application depend on a paid upgrade, automatic billing, or a payment card to recover.

Until provider-level metrics are connected, the dashboard may show a simple straight-line projection from aggregate current-day usage. Label it as a pace estimate, not a prediction: early-day bursts and future demand can make it inaccurate. Compute it from the existing counters so forecasting adds no per-request records or user data.

D1 and Workers Free daily quotas currently hard-fail requests after the account limit is reached until reset at midnight UTC. The app-level guardrail must act before that point. If provider metrics are delayed or unavailable, respond safely to quota errors, suspend optional jobs, and keep the last published catalogue available as static/cached data where possible. Show the actual reset time converted to Africa/Cairo, and identify it as a forecast if the provider quota status is not directly confirmed. [D1 quota enforcement](https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/)

### Degradation order

When demand exceeds the planned budget, degrade optional features in this order:

1. Cache/paginate public reads, cap page size and query length, and avoid repeat queries for every keystroke.
2. Pause AI extraction first; retain fetched candidates and mark them pending or incomplete for later/editor review.
3. Reduce scan cadence for low-priority sources; preserve critical trusted-source checks and show freshness clearly.
4. Pause popularity aggregation and user-interest submissions temporarily.
5. Delay popular-opportunity digests, then lower-priority Telegram digests. Preserve deduplication state and never silently drop a message marked as due.
6. If abusive request patterns appear, rate-limit the affected API operation and return a retry time. Do not broadly block normal catalogue browsing because several readers may share a museum network.
7. If dynamic reads become unavailable, serve the last published public catalogue snapshot in read-only mode with a visible “last updated” time. Editors/admins see that automation is paused.

The core experience should remain a fast, mostly static catalogue with structured filters. AI search, live popularity counts, and frequent messaging are optional. Do not send an AI request for ordinary browsing or filtering.

### Administrator dashboard

Add a protected, responsive /admin/operations area, with server-side authorization for every data and control action. Use separate capabilities for editorial work and operational administration:

- **Resources:** observatory-specific estimates and trends for Worker requests/CPU, D1 rows read/written and storage, Workers AI neurons, source fetch volume, and Telegram sends/retries. Show period, cap, consumed amount, forecast, reserve, and reset time.
- **Scope and confidence:** clearly label application estimates versus Cloudflare account-wide usage. The provider dashboard remains authoritative for account quotas shared with other projects. Link to it rather than placing a broad Cloudflare account token in the Worker solely to reproduce its dashboard.
- **Health:** source last checked/success/failure/staleness, candidate review backlog, last successful AI extraction, pending alerts, failed/retried deliveries, catalogue last-published time, and current app mode.
- **Activity:** counts and trends for source changes, editor approvals/corrections, published opportunities, alert sends/failures/unsubscribes, and aggregate interest signals. Do not display browsing histories, individual saved items, raw rating tokens, Telegram chat IDs, or per-person preference profiles.
- **Controls:** set observatory-specific budgets and warning thresholds; pause/resume AI, low-priority source checks, popularity signals, and nonurgent alert digests; force temporary read-only mode; restore features after review. Make each switch state, reason, actor, and expiry/reset time visible.
- **Audit:** record privileged control changes, role changes, and editorial publish/correction actions with actor, time, action, and affected record ID. Exclude secrets and personal values.

Do not write a D1 metric row for every request; that creates the workload the dashboard is meant to control. Prefer provider analytics for account-level usage and low-cardinality, batched daily/hourly observatory counters for feature activity. If an estimate is incomplete, label it as such. Do not add a Cloudflare API token with account-wide write permission to the application.

### Cooldown and recovery behavior

Use a small explicit app mode state: Normal, Protect, Cooldown, Core-only. The server—not only the UI—enforces these modes. Every unavailable action returns a standard machine-readable reason and retry/reset time; the UI explains the temporary limit plainly, keeps existing catalogue browsing working, and offers no endless retry loop. Admins can see and override the mode, but a manual override cannot exceed a provider hard limit.

Use per-feature request limits and short cooldowns for costly writes. A limit applies to the operation or suspicious client behavior, not to ordinary human reading. Avoid long-lived IP tracking; if edge rate controls use network signals, do not retain those signals in application logs. Configure Telegram throughput conservatively, batch sends, honor 429 retry information, and stop a batch rather than repeatedly retrying into a limit.

Telegram pairing-link creation uses an aggregate daily budget and an active-challenge cap, enforced in D1 without storing a reader IP or device identifier. It pauses below 70% of its configured daily cap, expires challenges after 15 minutes, returns a retry time, and reports only counts to administrators. This bounds write volume, but cannot guarantee per-person fairness without introducing a separately reviewed rate-limit signal or edge service.

**Acceptance:** A synthetic load trial can trigger each mode before the provider hard limit; the dashboard identifies the exhausted or forecast resource; AI and low-priority messaging pause first; admin controls are audited; reset/recovery restores jobs without duplicate notifications; public catalogue browsing remains available from its latest published snapshot. The dashboard shows which figures are application estimates and which are provider account totals.

**UI hierarchy refinement (2026-12-02):** In the local Operations development preview, put the next editorial action directly below the page heading, then show summary metrics and resource/automation panels; keep the long source-lead list collapsed until requested. This responds to an independent code review that found the review queue buried under monitoring content and follows the existing task-first dashboard guidance. It changes presentation only: no data collection, resource use, permissions, or dashboard acceptance criteria change. Verify at desktop and phone widths before calling the responsive UI review complete.

**Contextual staff-page heading refinement (2026-12-02):** The protected console renders one selected section at a time. Its main heading and introduction now follow the selected section, so the navigation state, page purpose, and main content agree for Review queue, Drafts, Sources, Published, Archived, System health, and Staff access. Presentation-only change; no data, permissions, or resource impact. Acceptance: exactly one visible `h1` clearly names the selected section for editors and administrators, including narrow-screen navigation.

**Admin hierarchy and responsive polish (2026-12-02):** Use the GOV.UK Design System's summary-card guidance as a reference for meaningful grouping: give each group a short unique heading, place only actions relevant to that group with it, and avoid wrapping small unrelated facts into more cards. The operations page keeps activity, automation controls, and source status collapsed while showing key health metrics and daily budgets. Keep the staff page heading aligned with the selected task, use readable navigation labels, and stack editor headings/actions on phone widths. Local Chromium with browser-injected synthetic read responses verified review, system health, and staff access at 1440, 720, 430, and 320 CSS px without horizontal overflow at the checked widths. The pass removed repeated page/panel headings, compacted the role indicator, fixed the signed-out page title, and added a staff workspace skip link. Synthetic previews did not test authentication or API behavior; full keyboard traversal, actual 200% zoom/reflow, and screen-reader review remain open. [GOV.UK summary list and summary card guidance](https://design-system.service.gov.uk/components/summary-list/)

**Admin overview hierarchy revision (2026-12-02):** The earlier operations layout still presented several metric panels at equal weight. Reorder it around immediate editorial and source follow-up, and keep activity, detailed resource meters, automation controls, and configured-source status in clearly named disclosures. Preserve a compact peak-budget-used figure in the disclosure label so admins can judge whether to open it. Raise nested source configuration controls to the same readable size and minimum target height as the rest of the staff console. This follows dashboard guidance to present only high-level indicators first and offer a clear path into detail; no data model, access policy, resource behavior, or controls change. [GOV.UK dashboard guidance](https://brand.design-system.service.gov.uk/data/dashboards/), [Carbon dashboard guidance](https://www.carbondesignsystem.com/building-blocks/data-visualization/dashboards)

**Admin preview alignment (2026-12-02):** Bring the development-only synthetic Operations preview into the same hierarchy and readable type scale as the protected console. Open with editorial queue, source freshness, and budget summaries; place detailed resource meters, automation state, and unapproved source leads in expandable groups. Provide a development-only query route that mounts the fixed-sample preview without mounting the application or issuing catalogue/discovery requests. It must not connect to real sign-in, user records, controls, or subscriptions. Validate desktop and phone widths before accepting the UI stage.

## 16. Optional WhatsApp one-to-one notifications

The official automation route is Meta's WhatsApp Business Platform Cloud API, which can send a private one-to-one message to an opted-in WhatsApp user. It is not a bot attached to a personal WhatsApp account. Direct setup requires a Meta Business portfolio, a WhatsApp Business Account, a business phone number, an app, and a webhook endpoint; an integration provider may add its own fees. Do not use unofficial WhatsApp Web automation.

A low-friction opt-in flow can start with a “Get updates on WhatsApp” link that opens a chat with the bot's business number. The person sends a start message, the webhook receives it, and the bot explains the service and asks them to confirm the alert categories they want. Store only the WhatsApp identifier, explicit consent, categories, and delivery state needed by the channel; provide an immediate stop/unsubscribe and deletion path. Never message a number merely because it appears in an address book or was entered for another purpose. Meta requires explicit opt-in and approved message templates when the business initiates a conversation; ordinary free-form replies are limited to the 24-hour customer-service window after the user writes. Do not imply an official GEM affiliation without authorization. [WhatsApp Business Policy](https://whatsappbusiness.com/policy/), [Cloud API setup requirements](https://www.postman.com/meta/whatsapp-business-platform/documentation/wlk6lh4/whatsapp-cloud-api)

This is not a dependable zero-cost channel for recurring proactive alerts. Meta charges by delivered business message, category, and recipient market. Its current monthly free tier applies to the first 1,000 non-template service messages per business number; it does not make recurring business-initiated template alerts free. If no payment method is configured, Meta says service messages beyond that free tier will not be delivered. Utility/authentication/marketing template rates vary by country and category, and Meta can review or reject templates. Check the live Egypt rate card and account eligibility before enabling this feature. [Current WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing), [WhatsApp Platform FAQ](https://whatsappbusiness.com/resources/faq/)

Recommendation: keep Telegram as the automated first-version alert channel. Design the notification module with a small channel interface so a WhatsApp adapter can be added later if the owner accepts account setup and a message budget. For zero-cost WhatsApp reach in the meantime, add a “Share via WhatsApp” action that opens a prepared roundup link in the user's WhatsApp compose screen; the user chooses the recipient and sends it. This is user-initiated sharing, not a bot sending a private reminder.

**WhatsApp implementation gate:** test Meta business-account/number onboarding with a test number; confirm the message category and current Egypt rate; decide how billing is funded and capped; create and get approval for templates; configure webhook verification and secrets; then implement only after the owner accepts that costs or post-free-tier delivery failures are possible.

## 15. Build execution

The design-to-implementation sequence, dependencies, target code layout, stage deliverables, acceptance checks, and design traceability process are specified in [BUILD_RUNBOOK.md](BUILD_RUNBOOK.md). Follow its stages in order and record any proposed design deviation here before implementing it.
