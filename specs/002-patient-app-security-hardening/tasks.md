---
description: "002 task list — Patient App Security Hardening (P001 remediation), with implementation status as audited 2026-10-17"
---

# Tasks: Patient App Security Hardening (002)

**Input**: [spec.md](./spec.md). Seeded from the `SEC-D01–09` and `SEC-F01–10` stubs in
`001-patient-app-mvp/tasks/dotnet.md` and `001-patient-app-mvp/tasks/flutter.md` (those stubs stay
unchecked there; this file is the tracking copy for 002).
**Prerequisites**: no `plan.md` was produced (`/speckit.plan` was never run for 002). Work landed as
ordinary commits on the P001 branches, not through `/speckit.implement`.

**Audit baseline (2026-10-17)**: `balsm_app` branch `feature/mvp` (HEAD `8dc919c`, Release 0.1.0) and
`Balsm-API-DotNet` branch `feature/phase-01/mvp` (HEAD `ea96fc3`). Status was established by reading
the code, not from commit messages. Paths are repo-relative.

**Status legend**: `[x]` Done · `[~]` Partial (what is missing is listed) · `[ ]` Not started ·
`[s]` Superseded (design changed; says by what).

**Format**: `[ID] [Repo] [Severity] [FR] Description` followed by **Status** and **Evidence**.

---

## Summary

| Status | Count | Tasks |
|---|---|---|
| Done | 0 | — |
| Partial | 12 | SEC-D01, D02, D03, D05, D06, D08, D09, SEC-F02, F03, F06, F07, F09 |
| Not started | 6 | SEC-D04, D07, SEC-F01, F04, F05, F08 |
| Superseded | 1 | SEC-F10 |
| New (found in audit, not started) | 4 | SEC-D10, D11, D12, D13 |

SEC-F01 and SEC-F08 are not started because the feature they harden has not shipped (no medication
reminder notifications, no lock-screen widget). They are not vulnerabilities today, but they MUST be
done before either feature ships.

---

## .NET API (`Balsm-API-DotNet`)

- [~] SEC-D01 [DotNet] [HIGH] [FR-001] Recovery claim: harden `POST /auth/recovery/claim` — recovery
  token ≥128-bit, signed with a key/`typ` DISTINCT from the access-token key, TTL ≤72h, `jti` persisted
  + burned on first use (replay → `401 TokenReplayed`), per-IP + global rate limit (extend
  `OtpRateLimitPolicies`), audit row per attempt, security notification to the quarantined identity.
  - **Status**: Partial. Done: separate secret (`Recovery:Secret`, not `Jwt:Secret`), 1-hour TTL,
    constant-time HMAC compare. Missing: the token is `"{unix_ts}:HMAC(email:ts)"` with no `jti`, so
    it can be replayed any number of times inside its hour (no `401 TokenReplayed`); no rate limit;
    no audit row (log line only); no security notification; the 30-day quarantine of the original
    identity is a TODO in the handler.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/RecoveryClaimHandler.cs`,
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Api/Controllers/AuthController.cs` (`RecoveryClaim`).

- [~] SEC-D02 [DotNet] [HIGH] [FR-021] Refresh-token store ownership: assign `user_refresh_token`
  (token_hash = SHA-256 of ≥256-bit random) to the Auth module, own its EF migration, and add it to the
  module table-ownership list; ensure sign-out / session-revoke / `401 TokenRevoked` are backed by real
  rows.
  - **Status**: Partial. Done: `user_refresh_token` is configured and migrated by the Auth module;
    refresh tokens are 512-bit random, stored only as SHA-256 hex with a unique index; sign-out
    revokes the device's rows; `401 TokenRevoked` comes from a real row. Missing: session-revoke is
    not backed by anything — `ActiveSession` rows are never created (see SEC-D11), so
    `DELETE /sessions/{id}` revokes neither a session nor a refresh token.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Configuration/UserRefreshTokenConfiguration.cs`,
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Migrations/20260619160405_InitialCreate.cs`,
    `Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/JwtService.cs` (`IssueRefreshToken`),
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/SignOutHandler.cs`.

- [~] SEC-D03 [DotNet] [MEDIUM] [FR-021] Refresh rotation + reuse detection: `POST /auth/refresh` is
  single-use — revoke the presented token atomically on issue; reuse of a rotated token returns
  `401 TokenRevoked` AND revokes the whole device token family.
  - **Status**: Partial. Done: the presented token is revoked and a new one issued in one
    `SaveChanges`; a reused token returns `401 TokenRevoked`. Missing: reuse does not revoke the
    device's token family, so a thief who refreshed first keeps a live chain; no concurrency check, so
    two parallel refreshes of the same token can both succeed.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/RefreshTokenHandler.cs`.

- [ ] SEC-D04 [DotNet] [MEDIUM] [FR-020] Session-bound access tokens: embed a `session_id` claim; the
  auth middleware validates it against a live `ActiveSession` each request so revoke takes effect ≤2s
  (SC-013). Add a per-request session-touch update to `active_session.last_activity_at`.
  - **Status**: Not started. Access tokens carry only `sub`, `email`, `jti` (15-minute lifetime);
    the JWT bearer setup has no `OnTokenValidated` session check. A revoked session's or signed-out
    device's access token stays valid until it expires.
  - **Evidence**: `Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/JwtService.cs` (`IssueAccessToken`),
    `Balsm-API-DotNet/src/Balsm.API/Program.cs` (`AddJwtBearer`).

- [~] SEC-D05 [DotNet] [MEDIUM] [FR-041, FR-054, FR-020] Key management: load all signing/encryption
  keys from a managed secret store (never committed env files); JWT gains a `kid` header + dual-key
  validation window; `DobEncryptionService` uses a master key + per-user HKDF subkey + random 96-bit
  per-encryption nonce stored with the ciphertext + a `dob_key_version` column with rotate-on-read.
  Persist the derived `dob_year` at set-time so `GET /account/self` never decrypts on read.
  - **Status**: Partial. Done: every DOB (and national-id) encryption uses a fresh random 96-bit nonce
    stored in the blob (`nonce‖tag‖ciphertext`); production keys come from the platform's environment
    variables, not a committed file (`appsettings.Production.json` holds none; local overrides live in
    the git-ignored `appsettings.Local.json`). Missing: no JWT `kid` and only one signing key (no
    rotation window); no master-key/HKDF hierarchy (one flat `DobEncryption:Key` for all users);
    no `dob_key_version`; `GET /account/self` decrypts DOB on every read to compute `dob_year`; no
    documented rotation procedure. `appsettings.Development.json` is committed with dev-only
    placeholder secrets (named `dev-only-insecure-…`).
  - **Evidence**: `Balsm-API-DotNet/src/Balsm.Infrastructure/Encryption/DobEncryptionService.cs`,
    `Balsm-API-DotNet/src/Modules/Account/Balsm.Account.Infrastructure/Handlers/GetSelfHandler.cs`,
    `Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/JwtService.cs`,
    `Balsm-API-DotNet/config/manifest.yaml`, `Balsm-API-DotNet/docs/ops/hosting-services.md` (row 5).

- [~] SEC-D06 [DotNet] [MEDIUM] [FR-030] Deletion intake: require a fresh server-validated
  `reauth_token`; REMOVE the age gate from `POST /deletion/intake` (erasure is a data-subject right).
  Add a `deletion_log` expiry sweep to `DeletionPurgeJob` (drop rows past `purge_at`).
  - **Status**: Partial. Done: intake is `[Authorize]` only — no age gate (the `AgeGate` policy is not
    applied to any endpoint); `DeletionPurgeJob` deletes `deletion_log` rows past `purge_at`. Missing:
    the server does not require or validate a `reauth_token`. The app re-authenticates with an email
    OTP before calling intake, but that is client-side only — a stolen bearer token can still
    schedule deletion directly.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Deletion/Balsm.Deletion.Api/Controllers/DeletionController.cs`,
    `Balsm-API-DotNet/src/Modules/Deletion/Balsm.Deletion.Infrastructure/Jobs/DeletionPurgeJob.cs`,
    `balsm_app/app/lib/brands/balsm/main_balsm.dart` (`_AuthReauthPort`).

- [ ] SEC-D07 [DotNet] [MEDIUM] [FR-033] Targeted-lockout DoS: a failed attempt from an unverified
  source requires passing CAPTCHA before it counts toward per-identifier lockout; a lockout event MUST
  NOT shift `deletion_grace_until`.
  - **Status**: Not started. `captcha_token` is accepted on `POST /auth/otp/request` but never
    verified. `AccountLockout.RecordFailure()` is never called, so no failure path (OTP verify,
    password sign-in) ever locks anything; the lockout check on OTP request is dead. The
    "lockout must not shift deletion grace" clause holds only because no lockout exists.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/RequestOtpHandler.cs`,
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Domain/Entities/AccountLockout.cs`.

- [~] SEC-D08 [DotNet] [MEDIUM] [FR-033] Trusted proxy: configure `ForwardedHeadersMiddleware` (trust
  only the tunnel hop) so audit `source_ip`, rate-limit keys, and lockout keys use the real client IP,
  never the proxy address.
  - **Status**: Partial. Done: in Cloud mode `UseForwardedHeaders` applies `X-Forwarded-For`/`-Proto`.
    Missing: `KnownProxies` and `KnownIPNetworks` are cleared, so the header is trusted from any
    source rather than only the proxy hop. With the default single hop the right-most address is
    used, which is the client only when exactly one proxy sits in front; with Cloudflare in front of
    Railway it may be the Cloudflare edge. Not applied at all in Standalone (Public-mode tunnel) — the
    case FR-033 names.
  - **Evidence**: `Balsm-API-DotNet/src/Balsm.API/Program.cs` (`ForwardedHeadersOptions`, inside `if (!isStandalone)`).

- [~] SEC-D09 [DotNet] [LOW] [FR-031, FR-032, FR-051, FR-052] Endpoint hardening per
  `contracts/dotnet-api-endpoints.md`: `/account/handle/check` requires auth + rate limit + uniform
  timing; `/emergency-qr/resolve` per-IP rate limit + `Cache-Control: no-store`; mint `ciphertext`
  ≤16 KB; owner-scoped `/emergency-qr/{jti}/revoke` and `DELETE /sessions/{id}` return 404 (not 403)
  for non-owned ids; OTP verify gets a per-IP limiter and the OTP HMAC pepper loads from the secret
  store distinct from `JWT_SIGNING_KEY`.

  | Sub-item | Status | Evidence |
  |---|---|---|
  | handle/check requires auth | Done | `Balsm-API-DotNet/src/Modules/Account/Balsm.Account.Api/Controllers/AccountController.cs` (class-level `[Authorize]`) |
  | handle/check rate limit + uniform timing | Not started | same file |
  | resolve `Cache-Control: no-store` | Done | `Balsm-API-DotNet/src/Modules/EmergencyQr/Balsm.EmergencyQr.Api/Controllers/EmergencyQrController.cs` (`Resolve`); 404 is uniform for unknown/revoked/expired |
  | resolve per-IP rate limit | Not started | same file — only the care directory and OTP request use `IRateLimitStore` |
  | mint / update ciphertext ≤16 KB | Not started | no size check in mint or `PUT …/ciphertext` |
  | `/emergency-qr/{jti}/revoke` 404 for not-owned | Done | `Balsm-API-DotNet/src/Modules/EmergencyQr/Balsm.EmergencyQr.Infrastructure/Handlers/RevokeEmergencyQrHandler.cs` |
  | `DELETE /sessions/{id}` 404 for not-owned | Not started | `Balsm-API-DotNet/src/Modules/Sessions/Balsm.Sessions.Infrastructure/Handlers/SessionsHandlers.cs` throws, and there is no exception mapping, so unknown and not-owned both return 500 (see SEC-D12) |
  | OTP verify per-IP limiter | Not started | `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/VerifyOtpHandler.cs` (see SEC-D10) |
  | OTP pepper distinct from JWT key | Done | `Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/OtpService.cs` (`Otp:HmacSecret`) |

### New tasks found in the 2026-10-17 audit

- [ ] SEC-D10 [DotNet] [HIGH] [FR-051, FR-033] OTP verify brute-force: cap failed attempts per
  challenge (e.g. 5, then the challenge is burned), add the per-IP limiter from SEC-D09, and record
  failures toward per-identifier lockout (SEC-D07). Same for `POST /auth/password/sign-in`. Today a
  6-digit code with a 10-minute life can be guessed with unlimited tries, and password sign-in has no
  attempt limit either.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/VerifyOtpHandler.cs`,
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Domain/Entities/OtpChallenge.cs` (no attempt counter),
    `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/PasswordSignInHandler.cs`.

- [ ] SEC-D11 [DotNet] [MEDIUM] [FR-020] Create an `ActiveSession` row on every token issue (OTP,
  magic link, password, Google, Apple, recovery) linked to its refresh token, and make
  `DELETE /sessions/{id}` / `DELETE /sessions` revoke that refresh token. Prerequisite for SEC-D04.
  - **Evidence**: `ActiveSession.Create` in `Balsm-API-DotNet/src/Modules/Sessions/Balsm.Sessions.Domain/Entities/ActiveSession.cs`
    has no caller; `Balsm-API-DotNet/src/Modules/Sessions/Balsm.Sessions.Infrastructure/Handlers/SessionsHandlers.cs`.

- [ ] SEC-D12 [DotNet] [LOW] [FR-032] Map expected failures to their contract codes. Handlers throw
  `InvalidOperationException` / `UnauthorizedAccessException` (sessions revoke, OTP verify, OIDC
  exchange) and there is no exception handler, so they surface as 500. Move them to the `Result`
  pattern the EmergencyQr module uses, or add one handler.
  - **Evidence**: no `IExceptionHandler` / `UseExceptionHandler` in `Balsm-API-DotNet/src/Balsm.API/Program.cs`.

- [ ] SEC-D13 [DotNet] [MEDIUM] [FR-011] Server crash scrub: add a Sentry `SetBeforeSend` that redacts
  exception `value` content (Arabic clinical terms, Eastern-Arabic-Indic and Extended-Arabic-Indic
  digit identifiers, `DD/MM/YYYY`). `PhiLeakGuardMiddleware` is a pass-through and its deny patterns
  are ASCII-only and not wired to Sentry. `SendDefaultPii=false` and request-body capture off are
  already in place.
  - **Evidence**: `Balsm-API-DotNet/src/Balsm.API/Middleware/PhiLeakGuardMiddleware.cs`,
    `Balsm-API-DotNet/src/Balsm.API/Program.cs` (`UseSentry`).

---

## Flutter (`balsm_app`)

- [ ] SEC-F01 [Flutter] [CRITICAL] [FR-010] Notification PHI: verify the shipped
  `medication_scheduler.dart` emits ONLY the fixed localized title/body ("Time for your medication" /
  «موعد دوائك») with the drug name/dose confined to the `meds.today?highlightDoseId=` deep-link payload
  (never in `title`/`body`/`subtitle`/`summary`/wearable preview), per the rewritten
  `contracts/medication-scheduler.md`. Extend the T175 PHI fuzz corpus with notification-payload
  assertions.
  - **Status**: Not started — no exposure today. There is no `medication_scheduler.dart` and no
    reminder notification: `flutter_local_notifications` is declared but never imported, and
    `balsm_app/docs/medications.md` states "There are no notifications yet". Blocking for whichever
    change first ships reminders.
  - **Evidence**: `balsm_app/packages/core/pubspec.yaml`, `balsm_app/docs/medications.md`.

- [~] SEC-F02 [Flutter] [HIGH] [FR-002] OIDC account linking: in `sign_up_use_case.dart` / OIDC
  handlers, ensure Google/Apple identities link by `(provider, providerSubject)` only and never merge
  into an existing account by email unless the provider asserts `emailVerified=true`; surface the
  server's 403 on unverified email. Add a test.
  - **Status**: Partial. Done (server side, where linking happens): Google and Apple validators pin
    `aud` to the configured client id; both exchanges look up identities by `(provider,
    provider_subject)` only and never merge by email — an unknown subject always creates a new account,
    and `email_verified` only sets the confirmed flag. Missing: no `403` for `email_verified=false` (an
    unverified identity is accepted as a new account rather than rejected); no client handling or test
    for that 403. Apple sign-in is not wired in the app; Google ships on Android/macOS only.
  - **Evidence**: `Balsm-API-DotNet/src/Modules/Auth/Balsm.Auth.Infrastructure/Handlers/ExchangeGoogleTokenHandler.cs`,
    `…/ExchangeAppleTokenHandler.cs`, `Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/GoogleOidcValidator.cs`,
    `…/AppleOidcValidator.cs`, `balsm_app/app/lib/balsm_app/screens/auth_flow.dart` (`_signInGoogle`).

- [~] SEC-F03 [Flutter] [HIGH] [FR-003] Backup key: rework `core/lib/src/backup/*` so the blob is sealed
  with a random 256-bit DEK, the DEK wrapped by Argon2id(user backup recovery code ≥80 bits), and the
  wrapped DEK stored alongside the blob; restore path = recovery code → unwrap DEK → decrypt. Remove any
  OTP-derived key material. Add a new-device restore-path test (SC-002a).
  - **Status**: Partial. Done: no OTP-derived key material; the key is Argon2id (64 MiB, t=3) over a
    random Crockford-base32 recovery code of about 150 bits with a per-backup salt in the blob header;
    the code is shown once and never leaves the device; a restore-with-recovery-code test exists.
    Missing: no DEK — the blob key is derived directly from the code, so there is no wrapped DEK
    beside the blob. Offline brute force is still infeasible at ~150 bits; the gap is the design shape
    (rotating the code re-encrypts the whole blob). Not recorded as a decision anywhere, so the FR is
    left as written.
  - **Evidence**: `balsm_app/packages/core/lib/src/backup/backup_key_derivation.dart`,
    `…/recovery_code.dart`, `…/blob_codec.dart`, `…/backup_service.dart`,
    `balsm_app/packages/core/test/backup/backup_service_test.dart`.

- [ ] SEC-F04 [Flutter] [MEDIUM] [FR-030 (scope)] Age gate on OIDC: on first Google/Apple sign-in with
  no stored DOB, require DOB submission before a full session is used (route under-18 to the
  soft-block screen). Confirm no age gate blocks the deletion-intake path.
  - **Status**: Not started for OIDC. The under-18 soft block runs only in the email sign-up flow
    (`_createAccount`); a new Google user goes from token exchange to the disclosure gate to the app
    with no DOB. The deletion half holds: nothing age-gates deletion on either side.
  - **Evidence**: `balsm_app/app/lib/balsm_app/screens/auth_flow.dart` (`_signInGoogle`,
    `enterAfterSignIn`, `_createAccount`).

- [ ] SEC-F05 [Flutter] [MEDIUM] [RR-004] Deletion residuals: add `delete(String key)` to
  `BackupAdapter`; on deletion confirm (and on post-grace sign-in denial) wipe `AppDatabase` + secure
  storage and call `BackupAdapter.delete`. (RR-004.)
  - **Status**: Not started. `BackupAdapter` has `upload`/`download`/`hasBackup` only. Confirming
    deletion of an online account shows the grace countdown and wipes nothing. (Removing a
    device-only account does wipe rows, files and keys via `DeviceAccountRemover`, but that is a
    different flow and does not touch the cloud backup either.)
  - **Evidence**: `balsm_app/packages/core/lib/src/backup/backup_adapter.dart`,
    `balsm_app/modules/deletion/lib/src/presentation/screens/deletion_confirm_screen.dart`,
    `balsm_app/app/lib/balsm_app/auth/device_account_remover.dart`.

- [~] SEC-F06 [Flutter] [MEDIUM] [FR-012] Fragment leak: Sentry `beforeSend`/`beforeBreadcrumb` MUST
  strip URL fragments + tokenized path segments from every captured URL; the public resolve screen MUST
  `history.replaceState` to drop `#k=` after reading it; extend the T175 corpus with URL-fragment
  vectors.
  - **Status**: Partial. Done: `beforeSend`, `beforeBreadcrumb` and `beforeSendFeedback` scrub
    breadcrumb data and reduce `transaction` and `request.url` to route templates (`redactUrl`: no
    query, no fragment, opaque path segments masked; unparseable input redacted whole), dropping
    `queryString`/`fragment`; the fuzz suite has "URL secrets" tests for `#k=` and `?t=`. Missing:
    nothing removes `#k=` from browser history or the address bar after the resolve screen reads it.
  - **Evidence**: `balsm_app/packages/core/lib/src/crash/sentry_init.dart`,
    `balsm_app/packages/balsm_api/lib/src/transport/non_phi_allowlist.dart` (`redactUrl`),
    `balsm_app/test/phi_leak_fuzz_test/sentry_allowlist_test.dart`, `balsm_app/app/lib/balsm_app/deep_links.dart`.

- [~] SEC-F07 [Flutter] [MEDIUM] [FR-040] UUID encoding: align `ProfileDao` (and any BLOB writer) to
  store ALL UUID columns as canonical TEXT per data-model §2 (closes gaps.md G13); add a
  write→read→join round-trip integrity test.
  - **Status**: Partial. Done: every id/FK column in the on-device PHI schema is `TEXT`; no BLOB
    columns or `Uint8List` writers remain in the DB layer; the nullable `health_profile_id` anchor +
    backfill (spec scope note) is in and tested. Missing: the dedicated write→read→join round-trip test
    across every PHI table (incl. the `medication_dose_event.parent_event_id` chain) does not exist.
  - **Evidence**: `balsm_app/packages/core/lib/src/db/app_database.dart`,
    `balsm_app/packages/core/test/db/app_database_test.dart`.

- [ ] SEC-F08 [Flutter] [MEDIUM] [FR-013] Lock-screen widget: default the iOS WidgetKit widget /
  Android tile to disabled; enabling requires explicit in-app opt-in recording a disclosure snapshot;
  set the iOS app-group container file protection to `.completeUntilFirstUserAuthentication`.
  - **Status**: Not started — no exposure today. No WidgetKit extension, Android tile, or app group
    exists in `balsm_app/app/ios` or `balsm_app/app/android`. Blocking for whichever change first ships
    the widget.

- [~] SEC-F09 [Flutter] [LOW] [FR-050] SQLCipher key: generate a 256-bit CSPRNG DB key on first launch;
  store in iOS Keychain `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` (non-synchronizable) /
  Android Keystore (StrongBox where available).
  - **Status**: Partial. Done (2026-09-30, `a10e005`): 32 bytes from `Random.secure()`, applied via
    `PRAGMA key`, stored under `balsm.db.key.v2`; the never-applied v1 key is deleted. Missing: the
    secure store passes no `IOSOptions`, so the plugin default accessibility applies (not
    `…ThisDeviceOnly`, so the key can travel in an encrypted device backup); Android uses
    `encryptedSharedPreferences` with no StrongBox request.
  - **Evidence**: `balsm_app/packages/core/lib/src/db/db_key.dart`,
    `balsm_app/packages/core/lib/src/secure_storage/secure_storage_wrapper.dart`.

- [s] SEC-F10 [Flutter] [LOW] [FR-053] Web build scope: the web release build serves ONLY
  `/emergency/*`, `/account/delete*`, `/status`; disable authenticated flows on web in P001
  (`flutter_secure_storage` degrades to XSS-readable localStorage on web).
  - **Status**: Superseded 2026-10-10 by `13eb166` ("the web build is the full signed-in app"). The web
    build is now the full app. The concern behind the task is handled differently: the
    `flutter_secure_storage` web backend is replaced, and tokens, DB key and file keys are sealed with
    a **non-extractable** WebCrypto AES-GCM key in IndexedDB; the DB is SQLite3 Multiple Ciphers (WASM)
    and refuses to open unencrypted. Residual (documented in `balsm_app/docs/web-app.md`): script
    injected into the origin can still *use* the key. The app shell sends no Content-Security-Policy
    (`balsm_app/app/web/_headers`), so XSS hardening is open — tracked as FR-053's residual in spec.md.
  - **Evidence**: `balsm_app/packages/core/lib/src/secure_storage/web_secure_storage.dart`,
    `balsm_app/packages/core/lib/src/db/database_connection_web.dart`, `balsm_app/docs/web-app.md`.

---

## Related hardening shipped outside 002

Recorded so it is not re-specified; not part of the 002 task set. From `balsm_app/CHANGELOG.md`
(Security): staging/production builds obfuscated with the symbol files kept off the artifact;
production builds fail closed on source maps / no-shrink / debug flags; Android app-data backup and
device transfer off; Android cleartext HTTP off and only system CAs trusted. API: the fixed staging
OTP is fenced to staging + an email-domain allowlist (`Balsm-API-DotNet/src/Balsm.Infrastructure/Auth/DevOtpCodePolicy.cs`);
OTP request no longer reveals whether an account exists.
