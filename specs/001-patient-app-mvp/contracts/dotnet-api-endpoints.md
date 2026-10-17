# .NET API Contract — P001 Consumer Patient App

**Version**: 1.1 · **Date**: 2026-10-17 (aligned to the as-built API: `Balsm-API-DotNet/docs/api/openapi/v1/all.json` + module controllers on `feature/phase-01/mvp`; v1.0 2026-06-17)
**Replaces**: Supabase Edge Function interface map (removed per 2026-06-17 pivot).
**Base URL**: `{BALSM_API_BASE_URL}` (dev: `http://localhost:5000`, staging/prod: TBD at deployment phase)
**Auth**: `Authorization: Bearer <access_token>` (JWT, 15-min expiry). Refresh via `POST /auth/refresh`.

**Token signing / key management**: access tokens carry a `kid` header and the validator keeps a dual-key (current + previous) window so signing keys can rotate without a flag day. Signing keys load from a managed secret store (never a committed env file). Access tokens also carry a `session_id` claim bound to an `ActiveSession` row; the auth middleware rejects (401) a token whose session was revoked, so revocation takes effect within one request rather than waiting out the 15-min expiry. The recovery-token signing key (see `/auth/recovery/claim`) is a DISTINCT key with its own `typ`, never the access-token key.

*As built (2026-10-17)*: `JwtService` issues HS256 access tokens without a `kid` / dual-key window or a `session_id` claim, so session revocation does not cut in-flight access tokens; the recovery flow uses an HMAC support token (`Recovery:Secret`) rather than a signed recovery JWT. Kept as the target — see gaps.

All responses follow:
```json
{ "data": <payload>, "error": null }
{ "data": null, "error": { "code": "...", "message": "...", "correlationId": "..." } }
```

*As built (2026-10-17)*: success bodies are `{ "data": … }` (no `error: null` key). Expected failures that a controller maps itself answer `{ "error": { "code": "…" } }`; anything else falls through `Balsm.Infrastructure` `ExceptionHandlingMiddleware` and answers RFC 7807 `application/problem+json` (`ArgumentException`→400, `UnauthorizedAccessException`→401, `KeyNotFoundException`→404, `InvalidOperationException`→409) carrying `correlationId`. Error codes named below that the code does not emit are noted per endpoint.

**Out of P001 scope (cross-references only)**: `/care-team/providers` (GET/POST/DELETE — patient care-team cloud mirror) → spec 003; `/care/entities`, `/care/pins`, `/care/packs` (public care directory + offline map packs) → CareDirectory spec; app-update check is a static manifest (`<brand host>/version/<brand>.json`, see `balsm_app/docs/app-update.md`), not an API endpoint. `GET /status` (Sessions module, anonymous health/status for the public status page) and per-module `GET /<module>/health` probes also exist.

---

## Auth Module

### `POST /auth/otp/request`
Request email OTP. Rate-limited: 3/10min per email, 10/60min per IP, 10k/60min global.
```json
Request:  { "email": "user@example.com", "country_code": "EG", "captcha_token": "...|null", "purpose": "continue|reset|delete", "language": "ar|en|ar-EG (optional)" }
Response: { "data": { "expires_in_seconds": 600 } }
Errors:   400 InvalidPurpose, 429 RateLimitExceeded (+ Retry-After; per-email/IP/global), 423 AccountLocked (+ Retry-After), 403 CountryDenied
```
- *Changed 2026-08-02*: `purpose` is required — email OTP is no longer a login path (quota); it was `register|reset`.
- *Changed 2026-09-25*: `continue` replaces `register` (the merged email+password entry falls back to an emailed code). `continue` sends a code whether or not the address has an account and never reveals which; `register` is still accepted on the wire as an alias of `continue`. `reset` sends nothing for an unknown address and still answers 200 (anti-enumeration).
- *Changed 2026-10-12*: `delete` purpose (aliases `delete_account`) — proves mailbox ownership from the public delete-account page; nothing is sent for an unknown address. Optional `language` selects the email's language (falls back to `Accept-Language`, then `en`); the email wording differs per purpose.
- Every code email also carries a **magic link** (*Changed 2026-07-30*): `{Otp:LinkBaseUrl}/auth/otp/link?t=<link token>[&p=reset|delete]` — see `GET /auth/otp/link`. Only hashes of the code and link token are stored (`otp_challenge`, data-model §1.1a); a new request supersedes any unconsumed challenge for the email.
- *Changed 2026-06-19 (as implemented)*: error codes are `RateLimitExceeded` / `CountryDenied` rather than `TooManyRequests` / `GeofenceBlocked`.

### `POST /auth/otp/verify`
Verify OTP and issue JWT pair.
```json
Request:  { "email": "user@example.com", "code": "123456", "device_id": "<uuid>", "device_label": "iPhone 15", "client_account_id": "<uuidv7, optional>" }
Response: { "data": { "access_token": "...", "refresh_token": "...", "user_id": "<uuid>", "is_new_user": true, "adopted_client_id": false } }
Errors:   400 InvalidCode, 410 CodeExpired, 423 AccountLocked (+ Retry-After header)
```
- *Changed 2026-09-25*: verify signs an **existing** account in (`is_new_user: false`) instead of failing with `AccountAlreadyExists`; it creates the account otherwise. Verify never touches the password. The fixed dev code (`Otp:DevCode`) is refused in Production.
- *Changed 2026-09-30*: optional `client_account_id` — the offline-created account id (UUIDv7, see `balsm_app/docs/offline-account.md`). Adopted only when the email is new and the id is unused (*2026-10-01*: never one still held by a purged user's identity); `adopted_client_id` reports whether it was.
- *As built*: an invalid or expired code answers `401` (problem+json) — the distinct `400 InvalidCode` / `410 CodeExpired` / `423 AccountLocked` codes are not emitted (see gaps).

### `GET /auth/otp/link?t=<token>[&p=reset|delete]` *(public — Changed 2026-07-30)*
Magic-link target from the code email. Does **not** validate the token. Redirects (302) to the native scheme `{Otp:AppLinkScheme}://auth/link?t=…[&p=…]`; when `Otp:WebAppUrl` is configured it instead serves a small HTML interstitial that tries the native app and falls back to `{WebAppUrl}/auth/link?…`, so one link works on device and in a browser. `p` is passed through only when it is `reset` or `delete`.

### `POST /auth/otp/verify-link` *(Changed 2026-07-30)*
Magic-link counterpart of `/auth/otp/verify` — exchanges the single-use link token for a session; same issuance rules (incl. the 2026-09-25 sign-in-existing change).
```json
Request:  { "token": "<link token>", "device_id": "<uuid>", "device_label": "..." }
Response: { "data": { "access_token": "...", "refresh_token": "...", "user_id": "<uuid>", "is_new_user": true } }
Errors:   401 (invalid or expired link)
```

### `POST /auth/password/sign-in` *(Changed 2026-07-19)*
Email + password sign-in (Argon2 hash on `user_identities.password_hash`).
```json
Request:  { "email": "...", "password": "...", "device_id": "<uuid>", "device_label": "..." }
Response: { "data": { "access_token": "...", "refresh_token": "...", "user_id": "<uuid>", "is_new_user": false } }
Errors:   401 Auth.InvalidCredentials (uniform — never reveals whether the account exists)
```

### `POST /auth/password` *(auth required — Changed 2026-07-19)*
Set or change the signed-in user's password (≥8 chars). *Changed 2026-09-25*: revokes every unrevoked refresh token of the user.
```json
Request:  { "password": "..." }
Response: { "data": { "password_set": true } }
Errors:   400 (too short), 404 (no email identity)
```

### `POST /auth/password/reset` *(Changed 2026-07-19)*
Reset a forgotten password with the code from `POST /auth/otp/request` (`purpose: "reset"`). *Changed 2026-09-25*: revokes every unrevoked refresh token of the user.
```json
Request:  { "email": "...", "code": "123456", "new_password": "..." }
Response: { "data": { "password_reset": true } }
Errors:   400 (too short), 401 (invalid/expired code), 404 (no email identity)
```

### `POST /auth/google`
Exchange Google ID token for Balsm JWT.
```json
Request:  { "id_token": "<google_id_token>", "device_id": "<uuid>", "device_label": "...", "country_code": "EG" }
Response: { "data": { "access_token": "...", "refresh_token": "...", "user_id": "<uuid>", "is_new_user": true } }
Errors:   401 (token validation failed), 403 CountryDenied, 423 AccountLocked
```
*Changed 2026-06-19 (as implemented)*: `country_code` is required on both OIDC endpoints (geofence + new-account country); invalid tokens answer 401, geofence `403 CountryDenied`.

### `POST /auth/apple`
Exchange Apple ID token for Balsm JWT. Accepts `hide-my-email` relay.
```json
Request:  { "id_token": "<apple_id_token>", "device_id": "<uuid>", "device_label": "...", "country_code": "EG" }
Response: { "data": { "access_token": "...", "refresh_token": "...", "user_id": "<uuid>", "is_new_user": true } }
```
*Changed 2026-06-19 (as implemented)*: the server binds no `authorization_code` (the client still sends it; it is ignored). Same `country_code` / error mapping as Google.

### `POST /auth/refresh`
Refresh access token using refresh token. **Rotation semantics (mandatory)**: refresh is single-use — the presented token is revoked atomically as the new pair is issued; presenting an already-rotated (superseded) token is reuse-detection and MUST return `401 TokenRevoked` AND revoke the entire token family for that `device_id` (the device is re-authenticated from scratch). `refresh_token` is stored server-side only as a SHA-256 hash of a ≥256-bit random value.
```json
Request:  { "refresh_token": "...", "device_id": "<uuid>" }
Response: { "data": { "access_token": "...", "refresh_token": "..." } }
Errors:   401 TokenExpired, 401 TokenRevoked (includes reuse-of-rotated-token → family revoked)
```
*As built*: unknown token → `401 TokenNotFound`; inactive → `401 TokenRevoked`. Rotation is single-use, but reuse does not yet revoke the device's token family (see gaps).

### `POST /auth/sign-out`
Revoke refresh token for current device.
```json
Request:  {} (auth header required)
Response: { "data": { "signed_out": true } }
```
*As built*: the server binds `{ "device_id": "<uuid>" }` (required) and revokes that device's refresh tokens; the client still sends `{}` — open divergence, see gaps.

### `POST /auth/recovery/claim` *(unauthenticated — account-takeover surface; hardened)*
Claim a support-issued recovery token (FR-046c). This endpoint transfers the account to `new_email` and re-keys DOB, so it is the platform's highest-value takeover target and MUST enforce:
- `recovery_token` is a ≥128-bit random value, signed with a signing key/`typ` DISTINCT from the access-token key, TTL ≤72h (support tooling issues 1h by default).
- **Single-use**: the token's `jti` is persisted and burned on first successful claim; a replay of a burned/used token returns `401 TokenReplayed`.
- Rate-limited per-IP and globally (same policy family as OTP); excess → `429`.
- Every attempt (success and failure) writes an audit row; on success a security notification is sent to the quarantined (old) identity.
```json
Request:  { "recovery_token": "...", "new_email": "...", "device_id": "<uuid>", "device_label": "..." }
Response: { "data": { "access_token": "...", "refresh_token": "..." } }
Errors:   400 InvalidToken, 401 TokenReplayed, 410 TokenExpired, 409 CoolingOffActive, 429 TooManyRequests
```
*As built (not adopted into this contract — see gaps)*: the server binds `{ "email", "support_token", "device_id", "device_label" }`, where `support_token` = `"{unix_ts}:{HMAC-SHA256(email:unix_ts, Recovery:Secret)}"` valid 1 h; it answers `{ access_token, refresh_token, user_id }`, `403 InvalidSupportToken`, `404 IdentityNotFound`. No jti burn, rate limit, audit row, re-keying to a new email, or quarantine is implemented, and the client (`balsm_api` `RecoveryClaimRequest`) still sends `recovery_token` / `new_email`.

---

## Account Module

### `GET /account/self`
Get current user account. Returns the stored **derived** `dob_year` column (persisted at DOB-set time) — it does NOT decrypt the DOB ciphertext on every call. Full-DOB decryption (and its FR-048 audit row) happens only where the actual date is needed (age-gate evaluation), keeping key usage and audit volume bounded.
```json
Response: { "data": { "user_id": "...", "first_name": "...", "last_name": "...", "handle": "...", "display_name": "...", "bio": "...", "gender": "...", "nationality": "...", "phone": "...", "country_code": "EG", "preferred_language": "ar-EG", "deletion_state": "ACTIVE", "dob_year": 1990, "date_of_birth": "1990-03-15", "national_id": "..." } }
```
- *Changed 2026-07-21*: the account carries the full self-editable identity profile — `bio`, `gender`, `nationality`, `phone`, and the decrypted `date_of_birth` + `national_id` (both AES-256-GCM field-encrypted at rest); each decrypting read writes a `user_account_audit_log` row (FR-048).
- *Changed 2026-07-30*: `first_name` / `last_name` added; `display_name` is derived from them (legacy rows split `display_name` on read).
- *As built*: there is no stored `dob_year` column — every self-read with a DOB decrypts it (see gaps); the derived-column design above remains the target.

### `PATCH /account/profile` *(Changed 2026-07-21; names 2026-07-30)*
Partial update of the identity profile: a `null` field is left unchanged, `""` clears it. DOB is encrypted and 18+ gated (same rule as `POST /account/dob`); `national_id` is encrypted.
```json
Request:  { "first_name": "...", "last_name": "...", "bio": null, "gender": null, "nationality": null, "phone": null, "date_of_birth": "1990-03-15", "national_id": null }
Response: { "data": { "updated": true } }
Errors:   422 UnderEighteen
```

### `POST /account/handle/claim`
Claim a globally-unique handle (FR-002, FR-003).
```json
Request:  { "handle": "noor.health" }
Response: { "data": { "handle": "noor.health", "claimed_at": "..." } }
Errors:   409 HandleTaken, 409 HandleReserved, 422 HandleInvalidFormat
          (on 409 HandleTaken: suggestions array with 3 alternatives per FR-008)
```
*Changed 2026-06-19 (as implemented)*: response is `{ "data": { "handle": "…" } }` (no `claimed_at`); conflicts answer `409 { "error": { "code": "HandleTaken", "suggestions": [...] } }`.

### `POST /account/handle/check` *(auth required)*
Check handle availability. Requires a valid bearer token (handle claim happens post-signup, so the caller is always authenticated) and is per-user + per-IP rate-limited with uniform response timing — otherwise it is an unauthenticated oracle for enumerating the handle namespace (`available=false` ⇒ account exists).
```json
Request:  { "handle": "noor.health" }
Response: { "data": { "available": true, "reason": "...|null" } }
Errors:   401 Unauthorized, 429 TooManyRequests
```
*Changed 2026-06-19 (as implemented)*: response adds `reason` (why unavailable). Auth is enforced; the per-user/per-IP rate limit and uniform timing are not yet (see gaps).

### `POST /account/dob`
Set date of birth (encrypted at .NET layer before insert, FR-047).
```json
Request:  { "date_of_birth": "1990-03-15" }
Response: { "data": { "set": true } }
Errors:   422 UnderEighteen (soft-block per FR-301a)
```
*Changed 2026-06-19 (as implemented)*: response key is `set`, not `dob_set`.

### `PATCH /account/country`
Change country (requires re-auth via `reauth_token` from prior OTP/OIDC verify, FR-302).
```json
Request:  { "country_code": "SA", "reauth_token": "...", "disclosure_acceptance_id": "..." }
Response: { "data": { "country_code": "SA" } }
Errors:   401 ReauthRequired, 409 DisclosureNotAccepted
```
*As built (not adopted — see gaps)*: server and client exchange `{ "country_code" }` only; neither re-auth nor the disclosure-acceptance check is enforced.

### `PATCH /account/language`
Change preferred language (no re-auth, FR-301).
```json
Request:  { "language": "ar-SA" }
Response: { "data": { "preferred_language": "ar-SA" } }
```
*Changed 2026-06-19 (as implemented)*: the request key is `language` (server `ChangeLanguageRequest` and client `balsm_api` agree).

---

## Emergency QR Module

### `POST /emergency-qr/mint`
Mint a new QR token. Revokes prior active token. Age-gated (FR-301b). `jti` is a 128-bit CSPRNG value (UUIDv4 — NOT a timestamp-prefixed UUIDv7). `ciphertext` is capped at 16 KB (reject larger → 422) to prevent storage abuse. `ttl_seconds: 0` mints a **permanent** token — `expires_at` comes back `null` and the token resolves until revoked. `token_id` is the offline-first path: a client-generated CSPRNG UUIDv4; the call is idempotent per token_id (retry refreshes the ciphertext of the existing active token), and another user's token_id is rejected.
```json
Request:  { "ciphertext": "<base64, ≤16KB>", "profile_etag": "<hex8>", "ttl_seconds": 86400, "token_id": "<uuid, optional>" }
Response: { "data": { "token_id": "<uuid>", "expires_at": "...|null" } }
Errors:   403 AgeGateBlocked, 422 InvalidTtl, 422 CiphertextTooLarge
```
*Changed 2026-09-14*: `ttl_seconds: 0` (permanent) and client-supplied `token_id` (offline-first, idempotent). *As built*: `422 EmergencyQr.InvalidTtl` and the not-owned `token_id` → `404 EmergencyQr.NotFound` are emitted; the age gate (`403 AgeGateBlocked`) and the 16 KB cap (`422 CiphertextTooLarge`) are not yet enforced server-side (see gaps).

### `PUT /emergency-qr/{jti}/ciphertext`
Replace an active token's encrypted snapshot in place (permanent-QR data refresh — the QR URL never changes while scans decrypt to current data). Owner-scoped; the client re-encrypts with the same device-held key, so the server still sees ciphertext only.
```json
Request:  { "ciphertext": "<base64, ≤16KB>", "profile_etag": "<hex8>" }
Response: { "data": { "updated": true } }
Errors:   404 NotFound (unknown/not-owned jti), 409 TokenInactive (revoked or expired)
```
*Changed 2026-09-14* (new endpoint, permanent-QR refresh). Error codes on the wire are `EmergencyQr.NotFound` / `EmergencyQr.TokenInactive`.

### `GET /emergency-qr/active`
Get current user's active QR token summary. `expires_at` is `null` for a permanent token (`ttl_seconds: 0`).
```json
Response: { "data": { "token_id": "...", "expires_at": "...|null", "ttl_seconds": 86400 } | null }
```

### `POST /emergency-qr/{jti}/revoke`
Revoke a QR token. Owner-scoped: a `jti` not owned by the caller returns `404` (not 403) so it cannot be used to probe token existence.
```json
Response: { "data": { "revoked": true } }
Errors:   404 NotFound (unknown or not-owned jti)
```

### `GET /emergency-qr/resolve/{jti}` *(public, no auth)*
Resolve a QR token for the public `/t/{jti}` page (spec v2.0 envelope). Per-IP rate-limited (unauthenticated scraping/DoS guard) and returns `Cache-Control: no-store` so the ciphertext is never cached by intermediaries. The AES key is never in this response — it lives only in the URL fragment the server never receives. Revoked, expired, and unknown tokens all answer a **uniform 404** with an identical body, so a prober cannot learn that a jti once existed. Language is inside the encrypted payload — the server no longer stores or returns it.
```json
Response: { "data": { "v": 1, "type": "profile", "expires_at": "...|null", "ciphertext_base64": "<base64>" } }
Errors:   404 NotFound (unknown, revoked, or expired — indistinguishable), 429 TooManyRequests
```
*Changed 2026-09-15* (spec v2.0 envelope + uniform 404; `410` for revoked/expired retired). *As built*: `Cache-Control: no-store` is set; no per-IP rate limit is applied to this endpoint yet (see gaps).

### `GET /emergency-qr/scans`
*Changed 2026-09-15* (new endpoint). Owner's own scan history (spec v2.0): each successful public resolve as {when, coarse client class, country when geo is configured} — never the scanner's identity. Newest first, capped at 50. Failed resolves are not recorded.
```json
Response: { "data": { "scans": [ { "token_id": "<uuid>", "resolved_at": "2025-01-01T00:00:00Z", "client": "web", "country": null } ] } }
Errors:   401 Unauthorized
```

---

## Sessions Module

### `GET /sessions`
List active sessions for the current user (FR-035).
```json
Response: { "data": [ { "id": "...", "device_id": "...", "device_label": "...", "device_type": "phone", "first_seen_at": "...", "last_activity_at": "...", "is_current": true } ] }
```
*Changed 2026-06-19 (as implemented)*: the session key is `id` (server `SessionDto` and client `SessionResponse` agree). *As built*: `is_current` is not emitted (the client defaults it to `false`), and no auth path creates `active_session` rows yet, so the list is empty (see gaps).

### `DELETE /sessions/{session_id}`
Revoke a session (FR-035). Owner-scoped: a `session_id` not owned by the caller returns `404` (not 403) to prevent existence probing. Revoking a session invalidates its in-flight access tokens within one request via the `session_id` claim check (see Auth key-management note).
```json
Response: { "data": { "revoked": true } }
Errors:   400 CannotRevokeCurrentSession (use sign-out instead), 404 NotFound (unknown or not-owned session)
```
*As built (not adopted — see gaps)*: unknown → `409` and not-owned → `401` (problem+json); `CannotRevokeCurrentSession` is not checked.

### `DELETE /sessions`
Revoke all sessions except current (FR-036).
```json
Response: { "data": { "revoked_count": 3 } }
```
*As built (not adopted — see gaps)*: the server answers `{ "data": { "revoked": true } }`; the client calls `POST /sessions/revoke-all`, which does not exist.

---

## Deletion Module

### `POST /deletion/intake`
Enter deletion grace period (FR-031, FR-032). Requires a fresh server-validated `reauth_token` (from a recent OTP/OIDC verify) — a bare access token is not sufficient, so a stolen token alone cannot schedule deletion. **NOT age-gated**: account erasure is a data-subject right (PDPL) and MUST NOT be blocked by the age gate or by a missing/undecryptable DOB. Revokes QR tokens immediately (FR-034).
```json
Request:  { "reauth_token": "...", "reason_code": "user_request (optional)" }
Response: { "data": { "deletion_state": "DELETION_REQUESTED", "grace_until": "...", "apple_revoke_queued": true } }
Errors:   401 ReauthRequired
```
- *Changed 2026-10-12*: the body is optional (the apps send none); `reason_code` is optional; a client `country_code` is accepted only as a fallback for an account without a country — the logged country is the account's own. Intake is idempotent while `DELETION_REQUESTED`.
- *As built*: the response is `{ "data": { "grace_until": "…" } }` only. `reauth_token` is not required/validated, and QR tokens / sessions are not revoked at intake (see gaps). *2026-09-24*: the purge also removes the user's care-team rows and audit trail.

### `POST /deletion/cancel`
Cancel deletion during grace period (FR-032).
```json
Request:  {} (auth required — user signed back in)
Response: { "data": { "deletion_state": "ACTIVE" } }
Errors:   409 GracePeriodExpired
```
*Changed 2026-06-19 (as implemented)*: response `{ "data": { "cancelled": true } }`; failure `409 CancellationFailed`.

---

## Disclosure Module

### `POST /disclosure/accept`
Record a disclosure acceptance (cloud mirror, FR-040).
```json
Request:  { "disclosure_id": "onboarding_consolidated", "version": "2.1.0", "country_code": "EG", "supervisory_authority": "PDPC", "language": "ar-EG" }
Response: { "data": { "acceptance_id": "<uuid>", "already_accepted": false } }
```
*Changed 2026-06-19 (as implemented)*: request keys `supervisory_authority` / `language` (server and client agree); response `{ acceptance_id, already_accepted }` — idempotent per `(user, disclosure_id, version)`.

---

## Geofence

Geofence check is enforced server-side at auth endpoints (not a standalone endpoint). Returns `403 GeofenceBlocked` with `{ "country_code": "IR", "reason": "ofac" }` when signup attempted from a denied country.

*As built*: the denied answer is `403 { "error": { "code": "CountryDenied" } }` (no `country_code`/`reason`), and only `/auth/google` + `/auth/apple` run the check — `/auth/otp/request`, `/auth/otp/verify`, `/auth/otp/verify-link` and `/auth/password/*` do not (see gaps). There is no `GET /geofence/denied-countries`, although `balsm_api` `ApiRoutes.geofence_denied_countries` calls it.
