# GEM-Oppserve Security and Privacy Model

**Status:** Implementation baseline for the local prototype. This is not a compliance certification, legal opinion, or approval to process live personal data.
**Last updated:** 2026-12-02

## Privacy objective

Keep public discovery useful without creating reader accounts or sending a reader's selected fields, interests, browsing, or saved list to the server. Shared save counts are an additional, explicit opt-in: the Worker receives an opportunity ID and a random first-party device token, then stores only a SHA-256 digest scoped to that opportunity. Collect identity data only for restricted editorial/admin access and other reader-linked data only through separate opt-ins.

## Data boundaries

| Area | Data permitted | Default boundary | Control |
|---|---|---|---|
| Public catalogue | Published opportunity facts, source links, and public evidence | Public API and cache | Never include drafts, staff accounts, audit records, private alerts, or unpublished evidence in public responses. |
| Reader discovery | Selected fields/interests/types and saved public opportunity IDs | This browser only | No reader account, profile, analytics identifier, or personalization API. Provide edit, clear, and optional export controls. |
| Shared save counts (opt-in) | Per-opportunity digest for a browser token and active mark | D1 `opportunity_interest_marks`; the raw token and save list stay in the browser | The reader chooses whether saves contribute. The Worker stores no account, email, IP address, user agent, preferences, raw token, or event history. Removing a save deletes that mark. Counts are active shared saves, not verified unique people, trust, endorsement, or importance. Clearing browser storage can leave orphaned marks. |
| Administrator verification | Admin verification state, timestamp, and internal staff principal ID | Opportunity row; change event in restricted audit table | Only an administrator can add or remove the green “Admin verified” mark. It means an Oppserve administrator checked the listing against its linked source; it does not mean GEM endorsement or certify opportunity quality. |
| Staff access | Versioned HMAC account reference derived from verified Google `sub`, provider key, internal random staff principal ID, role, active state, and timestamps | Server-only `staff_access` mapping | The Worker accepts identity only from a verified provider adapter; it does not trust identity headers supplied by the browser. Do not persist the raw Google subject, email, display name, IP address, password, or provider token. Explicitly provision a small allowlist; no public signup. |
| Editorial audit | Internal random staff principal ID, action, target, timestamp, and minimal structured result | Server-only audit store | No raw identity token, request body, opportunity preference, contact data, or secret in audit details. Keep audit and security-event retention decision open until operations are designed. |
| Telegram alerts (not activated) | Pairing challenge, then an explicitly opted-in Telegram routing identifier and chosen alert categories | Separate D1 subscription/challenge tables and Worker handlers; no D1 binding or secrets are configured | The link endpoint stores only selected categories, a digest of a random one-time code, and a random subscription ID for a 15-minute pairing window. After the user starts the bot, the chat ID is application-encrypted; only ciphertext, IV, key versions, HMAC lookup digest, categories, consent-policy version, and timestamps are stored. `/stop` deletes the active row. No full browser preference profile is copied. |
| Operations | Aggregate request counts, quota use, job outcomes, review backlog, and coarse health state | Admin dashboard | Prefer totals and bounded windows; avoid reader-level event trails and detailed browsing analytics. |

## Reader preferences and optional sync

- `localStorage` is convenient and persists preferences on one browser, but the values are **not application-encrypted**. Keep them limited to non-identifying interest choices and public record IDs; do not place contact details, credentials, staff identity, or sensitive notes there. The current UI catches storage read/write failures, uses in-memory settings for that visit, and labels that temporary state; users can download a JSON copy of settings and their shortlist or clear both locally. Failure behavior still needs a browser-level walkthrough.
- Same-origin JavaScript and anyone with access to the browser profile can read these values. The app now sends a restrictive content-security policy for static assets and Worker responses; dependency control and XSS prevention reduce exposure but do not turn browser storage into a secret vault. Header delivery still needs runtime verification after deployment.
- Device-only storage is the default because it avoids a server-side reader identity and avoids transferring preferences to another provider.
- Google Drive sync is optional future work, not the default. It introduces Google OAuth, a Google account link, and another copy of the preference document. If built, request only the narrow application-data scope, explain the transfer at consent, keep access tokens out of the app database/logs, support revoke and delete, and test the documented deletion behavior.
- Telegram personalization is a distinct opt-in. The server may receive only the alert categories needed to produce the requested messages; it must not silently import or synchronize the full discovery profile.
- Shared save-count participation is independent of local save behavior. The first save asks whether it should count; readers can change this in the data/settings area. Turning it off removes that browser's currently saved marks. The Worker stores a one-way digest scoped to each opportunity and a single aggregate UTC-day counter; additions pause when a new mark would exceed 70% of the configured daily limit. Clearing browser storage can leave a mark behind, and a determined caller can create random tokens up to the app-wide daily cap. This is not a per-person rate limit. Counts are approximate and must not be used as a security signal or proof of human readership.

## Staff identity, roles, and sessions

- Separate public readers from staff authorization. The authorization core accepts a verified identity-provider adapter and resolves roles from the server-side allowlist. When a Google client ID is configured, the Worker verifies the signed ID token and then checks the active `staff_access` mapping. Without a configured Google client ID, the existing Cloudflare Access adapter remains a migration fallback; Cloudflare Access is not the no-card pilot route.
- A dedicated Google Cloud project, OAuth branding configuration, and local-development Web OAuth client were created without enabling billing or the free trial. In prior setup, the owner approved two testing accounts and an additional `http://127.0.0.1:5174` local origin alongside `http://localhost:5173`; this session did not recheck Google Console. The local OAuth client ID and HMAC key are in ignored `.dev.vars`, not committed. The local Google flow is implemented; no browser login or hosted JWKS request has been performed. The shared local D1 contains two active administrator mappings and two audit rows from the earlier owner-approved local-only setup; no hosted staff identity is active.
- Require administrator MFA where available and explicit server-side subject allowlisting. The Worker verifies Google's token signature, issuer, audience and expiry, then keeps only a versioned HMAC account reference derived from `sub`; it discards email/name/profile claims. The browser holds the ID token in memory only and sends it as a bearer token; no application session cookie or refresh token is stored. The Worker resolves roles on every protected request. Never accept client-supplied role claims.
- Provision editors and administrators explicitly; deny by default and do not expose public signup or self-assignment. Only an authenticated administrator can change the server-side role allowlist through the `/admin` staff console and protected API. Verify authentication and authorization on every protected server route, not only by hiding buttons in the UI.
- Keep roles small: **editor** can manage sources, candidates, evidence, and publication workflow; **administrator** can also manage staff access and resource-protection controls. The code-level capability map is `web/src/domain/staffAccess.ts`. Recheck authorization for each operation and keep same-origin checks on state-changing requests.
- Store only the provider key, versioned HMAC account reference, internal principal, role and active state. Do not store the raw Google subject, provider tokens, email, name, or contact details. Resolve roles from the server-side allowlist and use internal principal IDs in audit records.
- Use HTTPS and `Cache-Control: no-store` for protected responses. The current browser token is tab-memory-only; sign-out clears it and a reload/token expiry requires a new Google sign-in. Keep identity tokens, authorization headers and sensitive payloads out of logs. HMAC-key rotation/recovery is not implemented and must be decided before live accounts.

## Encryption and key handling

- Use HTTPS for browser-to-Worker traffic and provider transport encryption for Worker-to-database/API traffic.
- Cloudflare currently documents automatic AES-256-GCM encryption at rest for D1 and TLS for transfers. This is provider-managed encryption; it does not mean data is stored in Egypt, make data end-to-end encrypted, or protect against a compromised authorized Worker/account. Recheck location, account, and plan terms before live data.
- Keep API tokens, identity secrets, Telegram bot tokens, and future data-encryption keys in Worker Secrets, never source code, ordinary configuration variables, D1 rows, browser bundles, or logs.
- `web/worker/notifications/telegram-routing-crypto.ts` provides AES-GCM encryption and a versioned HMAC-SHA-256 lookup digest. The active subscription table stores no raw chat-ID column. `web/worker/notifications/telegram-opt-in.ts` adds a gated one-time pairing endpoint and secret-header-protected webhook; it accepts only positive numeric private-chat IDs, writes the encrypted routing record only after `/start`, and deletes it after `/stop`. The sender bounds response size and duration, maps 429 `retry_after` into a bounded result, and does not log provider response text or token-bearing URLs. The migration is unapplied, no secrets or subscriber rows exist, and no API/UI caller, D1 runtime, rate limit, or delivery scheduler is connected. The hourly cleanup handler purges expired pairing challenges after deployment; runtime expiry, deletion, and cryptographic behavior remain unverified. Before enabling it, review the implementation, document key rotation/recovery/re-encryption and subscription retention, add abuse/rate controls, and verify keys are provisioned as Worker Secrets.
- Do not claim local preferences are encrypted. Their privacy protection is data minimization and device/browser security, not cryptography.

## Secure build and operations baseline

Use the current OWASP Application Security Verification Standard (ASVS) as a requirements and review checklist. Start with the controls appropriate to a small public application, then add stricter checks for authenticated editorial/admin and contact-routing features. This project will not claim an ASVS level or certification without a deliberate, evidenced verification exercise.

For the restricted routes, implement least privilege, input/output validation, bounded request bodies and queries, rate limits, safe error messages, secure response headers, no-store caching, dependency review, secret scanning, and audit events for privileged changes. The static app sets a restrictive CSP with narrowly scoped Google Identity Services sources for the staff sign-in button, plus frame restrictions, no-referrer policy, MIME sniffing protection, and disabled camera/microphone/location permissions in `web/public/_headers`; Worker-generated responses apply a separate restrictive CSP and the corresponding security headers through `web/worker/security-headers.ts`. These are baseline headers, not a complete security review, and their delivery has not been runtime-verified. Log security-relevant authentication and authorization outcomes with only the fields needed to investigate abuse. Keep user content, tokens, Telegram identifiers, full IP histories, and full request/response bodies out of application logs.

Treat fetched pages and feeds as untrusted input. The current RSS/Atom parser disables XML entity processing, rejects DTD/entity declarations, caps input size, nesting depth, candidate count, excerpt length, and link length, and emits review-only candidates. The JSON parser accepts only JSON Feed 1.0/1.1, caps input to 512 KiB and 50 items, stores short text excerpts, ignores HTML fields, and emits review-only candidates. Neither parser follows links found inside a feed. Keep these limits at every later parse/extraction step, and do not pass feed text to an AI model as instructions; it is data only.

For future AI extraction, accept only the strict provider-neutral schema in `web/worker/ingestion/extraction-contract.ts`. The model must have no crawl, tool, or publish access. Bind quotes to the exact transient fetched text; stamp source identity, URL, and observation time in trusted code, not model output. Unmatched quotes become `unknown`; conflicts remain explicit. Every suggestion is review-only because quote matching proves only that text occurs in the source, not that the interpretation is correct. Do not persist full pages or log prompts/responses. Provider selection and provider-side retention review remain gates before any live model call.

Admin resource dashboards should report aggregate system behavior and thresholds. They must not become reader-tracking dashboards. Apply staged degradation before a free-service quota is exhausted, and avoid storing per-reader usage counters unless a concrete abuse-control requirement demonstrates the need.

## Gates before live accounts, alerts, or real opportunity ingestion

1. Before using the already configured Google testing accounts for browser sign-in, obtain explicit approval to cross the live-account gate. Review role provisioning, MFA/account recovery, revocation, HMAC-key rotation and Google's testing-mode restrictions. The local test-account allowlist and role rows do not authorize hosted login or deployment.
2. Decide permitted data location/processing, and document account ownership and secret recovery.
3. Define separate retention/deletion rules for staff mappings, audit/security events, Telegram subscriptions, source evidence, and operational counters.
4. Threat-review public/private route separation, session behavior, webhook verification, encryption-key rotation, and abuse/rate-limit behavior.
5. Confirm the privacy notice accurately describes every external processor and opt-in data transfer.
6. Review the applicable OWASP ASVS checklist and record evidence; this is a development review, not legal advice or certification.

## References

- [OWASP Application Security Verification Standard (ASVS)](https://asvs.owasp.org/) and [ASVS 5.0.0 downloads](https://asvs.owasp.org/downloads/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Cloudflare D1 data security](https://developers.cloudflare.com/d1/reference/data-security/)
- [Cloudflare Workers Secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Google Drive API scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) and [app-data folder](https://developers.google.com/workspace/drive/api/guides/appdata)



