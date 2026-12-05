# Quickstart — Patient App MVP (P001)

> **Updated 2026-10-17** — setup steps rewritten to match what is implemented (`balsm_app` `feature/mvp`, `Balsm-API-DotNet` `feature/phase-01/mvp`). Supabase / Next.js / Deno steps removed (superseded 2026-06-17). Verification steps below that still assume Supabase are flagged ⚠. Decisions behind the changes: `research.md` → "As-built addendum (2026-10-17)".

**Routing conventions**: All API routes consumed by this app follow [`architecture/routing-best-practices.md`](../../architecture/routing-best-practices.md). The `go_router` navigation in the Flutter app uses named routes matching the resource-oriented naming conventions. Web routes (served by the Flutter web build — `app.balsm.health`, or a local `fvm flutter run -d chrome`) follow the website routing patterns in [`architecture/website-routing-strategy.md`](../../architecture/website-routing-strategy.md).

**API subdomains**: The mobile app connects to `api.balsm.health` in production (`api-stg.balsm.health` on staging) for cloud-hosted services (auth, emergency-token resolution, account management). There is **no Supabase** anywhere in the stack (removed 2026-06-17, see `research.md` §26–§33 and the As-built addendum). During local development the Flutter app targets a locally running Balsm-API-DotNet at `http://localhost:5050` (debug builds on a real device find it on the LAN automatically — see step 3). See [`architecture/subdomain-route-mapping.md`](../../architecture/subdomain-route-mapping.md).

Get from cloned repo → "PSO-reviewable demo of the consumer exit-gate scenarios" in a few hours of dev time.

## What this gets you

A running Flutter app on iOS Simulator + Android Emulator (and in a browser), talking to a locally running .NET API. The public pages (emergency QR, account deletion) are served by the Flutter web build itself — there is no separate Next.js site. End-to-end test of all four exit-gate scenarios:

1. Sign-in / sign-up through the single email entry (email + password, then an emailed code when needed) in any of EG / SA / AE / a default-class country. Google / Apple sign-in exist but ship **disabled** behind a flag (see step 3).
2. Emergency-card lock-surface widget + scannable QR resolving to the public web page in the patient's language.
3. Medication reminder fires offline with adherence event written append-only.
4. Self-service deletion via in-app + via the public web route `/delete-account`.

## Prereqs

| Tool | Version | Why |
|---|---|---|
| FVM | 4.x | Pins Flutter per project (`balsm_app/.fvmrc`) |
| Flutter | **3.47.4** (pinned in `.fvmrc`, bumped from 3.41.9 on 2026-09-14) | App |
| Dart | 3.13.x | Bundled with Flutter 3.47.4 |
| .NET SDK | **10.0.101** (`Balsm-API-DotNet/global.json`, `rollForward: latestFeature`) | Local API |
| Xcode | 17+ | iOS build + Simulator + WidgetKit. iOS plugins resolve via Swift Package Manager (CocoaPods only for what SwiftPM doesn't cover) |
| Android Studio | 2026.1+ (Android SDK 36, AGP 9.x) | Android build + emulator + lock-screen tile |
| Docker | optional | Only to run PostgreSQL locally; the API defaults to SQLite |
| Node + wrangler | optional | Only to deploy the web build to Cloudflare (step 5) |

~~Node 22 / pnpm (Next.js `balsm-web`), Deno, Supabase CLI~~ — **no longer needed** (Next.js site dropped 2026-06-16; Supabase dropped 2026-06-17).

## Repo layout (three repos, this dir hosts only specs)

```
balsm_app/        # Flutter melos monorepo — this quickstart's primary
  ├── melos.yaml          # workspace + scripts (sdkPath: .fvm/flutter_sdk)
  ├── .fvmrc              # Flutter version pin
  ├── bin/balsm           # CLI wrapper → tool/build.dart (single source of flavor/target/define wiring)
  ├── packages/
  │   ├── core/                  # shared kernel: domain VOs, event bus, AppDatabase (SQLCipher), ports, i69n localization, design kit, telemetry, backup
  │   ├── balsm_api/             # typed Dio client for Balsm-API-DotNet (the only way modules reach the API)
  │   └── balsm_boundary_lint/   # custom_lint rules (no module-to-module imports, …)
  ├── modules/            # 12 bounded contexts, each domain/ application/ infrastructure/ presentation/ i18n/
  │   ├── account/  auth/  deletion/  disclosure/  emergency_card/  geofence_block/
  │   └── medications/  prescriptions/  profile/  records/  self_report/  sessions/
  ├── app/                # composition root: bootstrap, DI, router, flavors, live UI (app/lib/balsm_app/)
  │   ├── lib/brands/balsm/main_balsm.dart   # entrypoint for brand `balsm`
  │   └── env/            # build-time defines (see step 3)
  └── deploy/web/         # Cloudflare Worker config + deploy script for the web build
Balsm-API-DotNet/ # .NET 10 modular monolith (src/Balsm.API host + src/Modules/<Name>)
Balsm-Core/       # YOU ARE HERE — specs / plan / contracts only
```

~~`balsm-web/` (Next.js) and `supabase/` (migrations + Edge Functions)~~ — do not exist; their responsibilities moved to the Flutter web build and Balsm-API-DotNet respectively.

## Setup steps (first-time only)

> **Removed (superseded 2026-06-17):** the former steps "Start the local Supabase stack", "Apply schema + RLS (`supabase db reset`)", "Configure Supabase Auth providers in Studio", "Deploy Edge Functions", "Generate emergency-token signing keys with Deno" and "Bring up the public web (`pnpm dev`)". None of them apply any more. Schema comes from EF Core migrations that the API applies on startup; auth providers are API configuration; public pages are routes of the Flutter web build.

### 1. Run the API locally (Balsm-API-DotNet)

```bash
cd ../Balsm-API-DotNet
dotnet restore Balsm.API.slnx
dotnet run --project src/Balsm.API --launch-profile cloud   # Cloud mode, Development → http://0.0.0.0:5050
curl http://localhost:5050/api/v1/health
```

- **Database provider**: SQLite by default (`Database:Provider=Sqlite`, plus `CloudDatabase:Provider`) — zero setup. PostgreSQL is wired: set `Database:Provider` / `Database:ConnectionString` (and the `CloudDatabase:*` pair) to point at one. Deployed environments run PostgreSQL 16 from `docker-compose.yml`.
- **Migrations run automatically**: `MigrationRunner` (`src/Balsm.Infrastructure/Lifecycle/`) applies every module DbContext's EF Core migrations at startup and holds the readiness gate until they finish; an unreachable database aborts startup with a "database unreachable" error. Adding a migration: `dotnet ef migrations add <Name> --project src/Modules/<M>/Balsm.<M>.Infrastructure --startup-project src/Balsm.API --context <M>DbContext` (always implement `Down()`).
- **Config layering**: `appsettings.json` → `appsettings.<Environment>.json` → optional, git-ignored `appsettings.Local.json` (per-machine overrides) → environment variables (`Section__Key`). Never commit secrets.
- **Config keys (names only)**: `Database:Provider`, `Database:ConnectionString`, `CloudDatabase:Provider`, `CloudDatabase:ConnectionString`, `Jwt:Secret`, `Jwt:Issuer`, `Jwt:Audience`, `Otp:HmacSecret`, `Otp:DevCode`, `Otp:DevCodeEmails`, `Otp:LinkBaseUrl`, `Otp:AppLinkScheme`, `Otp:WebAppUrl`, `DobEncryption:Key`, `CareTeamEncryption:Key`, `Recovery:Secret`, `Resend:ApiKey`, `Resend:From`, `SocialSignIn:Enabled`, `Google:ClientId`, `Apple:ClientId`, `Cors:AllowedOrigins`, `Sentry:DSN`, `DeploymentMode` (`Standalone` default / `Cloud`), `Deployment:Environment`, `Server:Urls`. In docker-compose these arrive as env vars (`JWT_SECRET`, `OTP_HMAC_SECRET`, `DOB_ENCRYPTION_KEY`, `CARE_TEAM_ENCRYPTION_KEY`, `RECOVERY_SECRET`, `RESEND_API_KEY`, `GOOGLE_CLIENT_ID`, `APPLE_CLIENT_ID`, `CORS_ALLOWED_ORIGINS`, `POSTGRES_*`, `HOST_SUFFIX`, …).
- **Email codes locally**: `appsettings.Development.json` sets a fixed `Otp:DevCode`, accepted on a Development host only (`DevOtpCodePolicy`; on staging it is additionally fenced to `Otp:DevCodeEmails` domains, never in production). Without a `Resend:ApiKey` no email is delivered — use the dev code.
- **For a real phone on the desk**: Cloud mode binds `0.0.0.0:5050` when `Server:Urls` is unset; open the port in the machine's firewall. (Standalone binds `:5060`, admin HTTPS `:5061`, so both can run side by side.)

### 2. Seed the denied-country blocklist (test mode)

Nothing to do: the `denied_country_blocklist` table (Geofence module) is seeded with the OFAC list by EF Core `HasData` in `DeniedCountryBlocklistConfiguration`, so the startup migrations create it already filled. ~~`psql $LOCAL_DB_URL -c "INSERT …"`~~ (Supabase) no longer applies.

### 3. Bring up the Flutter monorepo

```bash
cd ../balsm_app
fvm install                                   # honors .fvmrc (Flutter 3.47.4)
fvm flutter --version                         # → Flutter 3.47.4, Dart 3.13.x
fvm dart pub get                              # resolves the pub workspace incl. melos 7 (melos bootstrap equivalent)
cp app/env/shared.example.json app/env/shared.json   # required, git-ignored; see app/env/README.md
fvm dart run melos run gen                    # = bin/balsm gen: build_runner in every package that uses it (i69n bundles, drift, json)
fvm dart run melos run analyze                # flutter analyze per package
fvm dart run melos run boundaries             # custom_lint module-boundary rules
fvm dart run melos run test                   # flutter test per package

# Run the app (brand `balsm`, environment dev | staging | prod)
bin/balsm run balsm dev                       # or: fvm dart run tool/build.dart run balsm dev [--device=<id>]
```

What `bin/balsm run balsm <env>` expands to (from `app/`): `flutter run --flavor balsm -t lib/brands/balsm/main_balsm.dart --dart-define-from-file=env/balsm/<env>.json --dart-define-from-file=env/shared.json`. Flavors are **brand × environment**: the entrypoint is per brand (`main_<brand>.dart`), the environment is the per-env define file. (The earlier plan's `main_<flavor>.dart` + `env/<flavor>.json` + `API_BASE_URL` scheme is not what shipped.)

- `app/env/<brand>/<env>.json` (tracked, non-secret): `APP`, `FLAVOR`, optional `HOST_SUFFIX` (`stg` on staging → `app-stg.balsm.health` / `api-stg.balsm.health`).
- `app/env/shared.json` (git-ignored, copied from `shared.example.json`): `ENVS` (server presets — `Local` should point at your API, e.g. `http://localhost:5050`), `SENTRY_DSN`, `POSTHOG_API_KEY`, `POSTHOG_HOST` (default PostHog EU), `SOCIAL_SIGN_IN_ENABLED`, `GOOGLE_SERVER_CLIENT_ID`, `GOOGLE_IOS_CLIENT_ID`. Every key may be empty: empty `ENVS` → a single `Local` preset; empty `SENTRY_DSN` disables Sentry; empty `POSTHOG_API_KEY` disables analytics.
- **Real device + `localhost`**: debug builds with a loopback preset sweep the LAN for a host answering `/api/v1/health` on that port (`DevHostLocator` / `DevHostInterceptor`); iOS asks once for local-network permission.
- **i69n**: strings live in each package's `i18n/*.i69n.jsonc` (`messages` + `messages_ar`); after editing a bundle, re-run `gen` (build_runner) in that package. No inline `ar ? … : …` strings.
- Always call the SDK through `fvm flutter …` / `fvm dart …`.

The `app` package is the runnable shell — it depends on `core`, `balsm_api` and every module and composes the router from the modules. Module packages are not directly runnable.

### 4. Dev Config overlay (server switching, flags, bug reports)

- **Shake** the device to open Dev Config in every flavor; in `prod` it is read-only.
- In `dev` and `staging` (`FlavorConfig.current.serverSwitchingEnabled`) it is also reachable from a "Dev config" pill on the welcome screen and a row in Profile. There you switch API server (the `ENVS` presets or a custom URL — persisted across relaunch), run "Check connection" (shows the backend's deployed version and health response), force feature flags on this device (production ignores overrides), and file a bug report with a screenshot.

### 5. Web build + deploy

```bash
bin/balsm web balsm dev                       # build only → output/balsm/web/…
deploy/web/deploy.sh staging                  # build + deploy to app-stg.balsm.health
deploy/web/deploy.sh prod                     # build + deploy to app.balsm.health
deploy/web/deploy.sh staging --dry-run        # build and print, deploy nothing
```

The web build is the **full signed-in app** (SQLite3MultipleCiphers WASM in IndexedDB, one tab at a time — see `balsm_app/docs/web-app.md`), plus the public routes. It is served by a Cloudflare Worker with static assets (`deploy/web/wrangler.jsonc`, `worker.js`), which also serves `/.well-known/*` (AASA / assetlinks), `/version/<brand>.json` (update manifest) and `/whats-new`. The host comes only from `HOST_SUFFIX` in `app/env/<brand>/<env>.json`.

### Boundary lint smoke test

```bash
# Introduce a forbidden import (DO NOT COMMIT)
echo "import 'package:profile/profile.dart';" >> modules/medications/lib/medications.dart
fvm dart run melos run boundaries
# → expected: a balsm_boundary_lint error — medications cannot import profile
git checkout modules/medications/lib/medications.dart
```

(Run the app twice, once for `-d ios` and once for `-d android`.)

## Verify SC-001a — signup-to-home ≤90 s P50

1. Wipe app data.
2. Open the app cold → country picker pre-selects.
3. In the single email entry (there is no separate sign-up door since 2026-09-25), enter `test+eg@balsm.local`.
4. ⚠ (was: Supabase Studio Auth → Logs) Enter a password, tap Continue, accept "Send a code", and enter the fixed `Otp:DevCode` from the API's Development config (or the code from the Resend email when `Resend:ApiKey` is set).
5. Enter the code → consolidated disclosure renders → tap Continue → home.
6. Stopwatch should read ≤ 90 s.

Repeat with KSA + UAE country pre-selects. Google + Apple only once social sign-in is enabled (`SOCIAL_SIGN_IN_ENABLED` in the app, `SocialSignIn:Enabled` in the API — both off by default).

## Verify US2 — emergency card visible + QR resolves

1. Open the post-signup home → tap "Complete emergency card" prompt.
2. Fill blood type `O+`, one allergy `Penicillin`, one chronic condition `Diabetes Type 1`, one emergency contact name `Mom` + phone `+201001234567`.
3. Save → tap "Mint QR" → choose TTL = 24 h.
4. **iOS**: lock the device → swipe to widgets → "Add widget" → pick "Balsm Emergency" → see blood type + top allergies + top conditions + contact name in `preferred_language`.
5. **Android**: lock the device → swipe down for quick-settings → tap the Balsm tile → see the same card.
6. Scan the QR with a second device's camera → the web app's `/t/<jti>#k=<key>` opens (`/emergency/<jti>` is kept as a legacy alias) → labels in `preferred_language` + free-text PHI verbatim + tap-to-call works.
7. In app: revoke the token → scan the old QR again → "This emergency link has expired" within 5 s (SC-014).

## Verify SC-004 — medication reminder fires offline ≥7 d

1. Add three medications:
   - `Med A` daily 08:00.
   - `Med B` weekly Friday 19:00.
   - `Med C` every-other-day 14:00.
2. Put the device in airplane mode.
3. In Xcode (iOS) / `adb shell date` (Android), advance the clock to the next scheduled fire time.
4. Notification should fire within ±60 s.
5. Tap "Taken" → check the medication history → adherence event appears with `outcome='taken'`, `scheduled_at` UTC, `actual_at` UTC.

Repeat for "Skip" (verify reason picker) and "Snooze 15 min".

## Verify US4 — self-service deletion (both paths)

### In-app

1. Settings → Account → Delete account → ≤2 taps from settings root (SC-012).
2. Re-auth (password, or the `delete`-purpose email code since 2026-10-12; Google / Apple when enabled).
3. Pre-confirmation screen lists exactly what is retained / hard-deleted / wiped (FR-031).
4. Tap Confirm → app signs out everywhere → sign back in → only the cancel-deletion flow appears.
5. ⚠ (was: Supabase Studio + `supabase functions invoke account-delete-purge`) Move `deletion_grace_until` into the past in the API's database (SQLite file or Postgres) and let the API's purge job run — the purge is an API hosted job now (`research.md` §31); exact local trigger not re-verified for this update.
6. Verify: identity rows (`user_identities`, replaces `auth.users`) gone, `username_reservation.released_at` set, `emergency_qr_token` rows gone, `deletion_log` row present with `apple_revoke_status` set.

### Web

1. Open the web app's `/delete-account` on a phone that has NEVER installed the app.
2. Same re-auth (email code with purpose `delete`).
3. Same pre-confirmation screen + final screen.

## Verify SC-006 + SC-016 — PHI-leak guardrails

1. Run the CI fuzz harness locally:
   ```bash
   cd balsm_app
   cd app && fvm flutter test ../test/phi_leak_fuzz_test --exclude-tags e2e   # as in .github/workflows/ci.yml
   ```
2. Test exercises ≥50 synthetic PHI payloads through:
   - Sentry `beforeSend` and the telemetry scrubber (deny-by-default `kTelemetryAllowlist` in `packages/core/lib/src/telemetry/`, which also covers PostHog).
   - Dio network interceptor (per research §13).
   - Network capture asserts zero non-allowlisted field names on the wire.

## Verify SC-011 — RTL renders

1. Switch language to `ar-EG` → all screens render right-to-left.
2. Switch to `ar-SA` → same RTL, week starts Sunday, Gregorian DD/MM/YYYY (no Hijri per 2026-06-15 directive).
3. Switch to `en` → LTR.
4. Golden test suite:
   ```bash
   cd app && fvm flutter test ../test/golden
   ```

Note (as-built): the string catalogs are **English + one Arabic bundle** (`messages.i69n.jsonc` / `messages_ar.i69n.jsonc`). `ar-EG` / `ar-SA` / `ar-AE` are registered framework locales (dates, week start) but all render the same Arabic strings — there are no per-dialect string variants.

## Verify Q1 — global signup

1. Set the device locale + SIM to Lebanon (`LB`).
2. Open the app → country picker pre-selects Lebanon → continue → English UI by default → generic phone-pattern in emergency-contact field → signup completes → home renders.
3. Open the disclosure screen → confirms the **global** notice cites Egypt PDPC primary data-controller posture + lists local rights.
4. Set the device locale + SIM to Cuba (denied per OFAC) → "Balsm is not available in your country" — no retry.

## Verify FR-300…FR-305 — single global account

1. Sign up in EG with email `test+global@balsm.local`.
2. Mint emergency QR + save profile + add medication.
3. Sign out.
4. Change device locale + SIM to KSA.
5. Sign in with same email → home renders with `country_code=EG` data + `preferred_language=ar-EG` (last stored values).
6. Open Settings → Country → KSA → re-auth → re-accept SDAIA disclosure → confirm. `country_code` becomes `SA`; handle / emergency QR / medication / sessions are unchanged.

## Smoke tests for each clarification

- **Q1 (global)**: device locale = `FR` → signup completes; device locale = `CU` → blocked.
- **Q2 (single EU region)**: ⚠ (was: `supabase status`) No Supabase project exists. Cloud data lives in the API's PostgreSQL 16 (docker-compose on the Balsm-operated host); confirm residency from that host's region.
- **Q3 (national-ID deferred)**: signup completes without national-ID; emergency-card editor presents the field as optional with the EG / SA / AE country-aware validator only if the user types something.
- **Q4 (UUID v7 PKs)**: `select id from medication_dose_event limit 1;` on the on-device DB → returns a 16-byte BLOB starting with the current millisecond timestamp.
- **Q5 (deferred handle-claim)**: signup lands on home without a handle-claim step in the flow.

## Continuous Integration

- As built (`balsm_app/.github/workflows/ci.yml`): runs on pushes to `main` / `develop` / `release/**` and on PRs targeting them (work branches get CI through their PR):
  1. Hygiene — reject absolute machine paths in tracked files.
  2. `flutter analyze` across all packages (after drift codegen in `core`).
  3. `phi_leak_fuzz_test` — SC-006 + SC-016.
  4. Translation completeness (`test/i18n`) — SC-203.
  5. Web release build + `.well-known` public-route asset validation; Android APK and iOS (no codesign) release builds for `balsm · prod`.
  6. Coverage → Codecov.
- ⚠ Planned but not found as separate CI steps in this update: `denied_country_blocklist` YAML diff, `crash-allowlist.json` schema validation, golden diffs in CI.
- API CI lives in `Balsm-API-DotNet/.github/workflows/` (`ci.yml`, `p001-api-ci.yml`; staging/production deploys via `deploy-staging.yml` / `deploy-production.yml`).

## Reviewers' sign-off checklist (before store submission)

- [ ] Patient Safety Officer (Constitution Principle I LOCKED) signs off on:
  - Silent app-data-wipe UX (clarification 2026-06-14 Q4 of clarifications session).
  - Emergency-card surface.
  - Medication reminder flow.
  - Under-18 age-gate behavior.
- [ ] Legal/PDPL Egypt: PDPC controller registration filed.
- [ ] Legal/PDPL KSA: SDAIA controller registration filed.
- [ ] Legal/PDPL UAE: UAE Data Office controller registration filed.
- [ ] Localization: ≥98% completeness in `ar` and `en` (the two shipped catalogs; ar-EG/SA/AE share the `ar` bundle).
- [ ] Store-submission owner: privacy nutrition label + Data Safety form per regional storefront.
