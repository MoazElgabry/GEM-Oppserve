# Staff identity provider decision

**Status:** Google Cloud project, OAuth branding, and a local-development Web OAuth client created without billing. The owner previously approved adding two testing accounts and an additional local development origin. Local Google identity integration is implemented and its token-validation/role-mapping path passes synthetic tests with a local key resolver. This session has not rechecked the current Google Console state; browser sign-in and Google's hosted JWKS have not been tested. No client ID or secret is committed, and no Worker is deployed.
**Last reviewed:** 2026-12-02

## Requirements

- Public readers must not need accounts. Their discovery preferences remain on their devices.
- Only a small, explicitly invited editor/administrator group signs in.
- The server decides roles from its own allowlist. Provider claims never grant roles.
- Prefer a no-card, no-cost service. Do not store staff email, name, profile photo, password, or provider token unless a later concrete requirement justifies it.
- Require MFA for administrators where the identity provider supports it, and retain a way to revoke access promptly.

## Current implementation

`web/worker/identity/staff-access.ts` defines a provider-neutral verifier contract and resolves verified identities to internal staff principals and roles in D1. When `GOOGLE_OAUTH_CLIENT_ID` is configured, protected routes use Google's signed ID token; the Worker validates its RS256 signature, issuer, audience and expiry with `jose`. It derives a versioned HMAC-SHA-256 account reference from verified `sub` and stores only that reference, provider name, internal principal, role and active state. It does not store profile claims or ID tokens. The browser holds the ID token in memory only and sends it as a bearer token; page reload or token expiry requires another sign-in. If Google is not configured, the existing Cloudflare Access adapter remains available as a migration fallback, but the no-card constraint means it is not the pilot route.

## Provider assessment

| Candidate | Evidence and fit | Status |
|---|---|---|
| Cloudflare Access / Zero Trust Free | The Cloudflare account dashboard is on the Workers Free plan, but Access is not configured. Cloudflare's current setup guide says selecting Zero Trust Free still requires entering payment details. That conflicts with the strict no-payment-card requirement. | Do not select unless the owner changes the no-card requirement. No payment details were inspected or entered. |
| Google Sign-In / OpenID Connect | A dedicated Google Cloud project, OAuth branding, and a Web OAuth client named `Oppserve local development` were created without a payment prompt; billing and the free trial remain off. In prior setup, the owner approved two testing accounts and `http://127.0.0.1:5174` in addition to the `http://localhost:5173` local origin; this session did not recheck the console. No production origin or redirect URI was added. The external audience remains in testing mode. The owner handled the one-time client secret; no credential was copied into Cloudflare or committed to this repository. | Selected for local implementation. The local preview contains the OAuth client ID and HMAC key in ignored `.dev.vars`; neither value is committed. No browser sign-in or hosted JWKS check has been run, and no Worker is deployed. |

Google sign-in would share the login event and account identity with Google; it does not make the login anonymous. It would apply only to editors and administrators, not public readers. Do not request Drive access for sign-in. Keep any requested scopes to the minimum supported by the selected flow, discard unused claims, and disclose the identity provider in the staff-facing privacy notice.

## Local validation and next gate

Preserve the strict no-card constraint. The project, OAuth branding, and local-development Web OAuth client are complete. `npm run smoke:editorial:local` uses locally signed synthetic ID tokens and a local JWKS resolver to test claim/signature failures, provider-unavailable behavior, HMAC subject mapping, role checks, and revocation without contacting Google or requiring credentials. This validates the verifier contract and authorization mapping, but not the browser sign-in flow, Google-hosted key service, or current account configuration. The owner has already allowed two testing accounts and the additional local origin; do not sign in with them or provision real staff records until the project reaches its live-account approval gate. Keep production origins and deployment behind that gate. If any step requires payment details, stop and return with alternatives rather than relaxing the constraint.

Before any live use, the implementation must:

1. Before live use, separately exercise Google browser sign-in and its hosted JWKS with an explicitly approved test account and synthetic D1 data. The local synthetic tests already verify invalid signature, issuer, audience, expiry/age, uninvited subjects, role separation, revocation and provider-unavailable handling; they do not replace the hosted integration check.
2. Keep only a versioned HMAC account reference derived from verified `sub` in D1. Never accept roles from the browser or token profile; audit rows continue using internal random staff principal IDs.
3. Keep the Google ID token in browser memory only, send it as a bearer token, and validate it on every request. The code uses no application session cookie or refresh token; reload and expiry require another sign-in. Keep same-origin checks on mutations and keep tokens out of logs.
4. Before live use, define HMAC-key backup and rotation, first-admin recovery, external Google testing-mode restrictions, revocation and expiry behavior. The account-reference format is versioned, but key rotation is not implemented.
5. Review the Google Identity Services CSP additions and staff-identity privacy notice before adding test users.

## References

- [Cloudflare One setup](https://developers.cloudflare.com/cloudflare-one/setup/) — Free Zero Trust onboarding still requests payment details.
- [Google Identity Services setup](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid) — OAuth client and consent configuration.
- [Google server-side ID-token validation](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token) — signature, audience, expiry, and stable `sub` requirements.
- [Google ID-token backend guidance](https://developers.google.com/identity/sign-in/web/backend-auth) — send and verify the signed token before trusting identity claims.
- [Google Identity Services CSP guidance](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid) — required script, frame and connection sources.
- [jose](https://jsr.io/@panva/jose/doc) — JWT/JWKS verification library with Cloudflare Workers support.
