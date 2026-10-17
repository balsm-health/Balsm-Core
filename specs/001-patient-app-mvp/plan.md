# Implementation Plan: P001 — Consumer Patient App MVP

**Branch**: `001-patient-app-mvp` | **Date**: 2026-06-17 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-patient-app-mvp/spec.md`
**Status**: Implemented, with open gaps. Shipped as app 0.1.0 (balsm_app `feature/mvp` == `main`; Balsm-API-DotNet `feature/phase-01/mvp`). Store submission is pending: App Store 1.0 (build 7) was rejected on 2026-10-14 under guidelines 2.3.7 and 2.2. Audited 2026-10-17; open bugs and unfinished items are in [gaps.md](./gaps.md).

> **As-built deltas to this plan (2026-10-17)**
> - **Backend location**: the backend lives in the sibling repo **`Balsm-API-DotNet/`**, not `Balsm-Core/src/`. It uses the 4-project DDD split per module (`Balsm.{Module}.{Api,Application,Domain,Infrastructure}`) with one `DbContext` per module. Modules: Auth, Account, Sessions, Deletion, Disclosure, EmergencyQr, Geofence, plus CareTeam (spec 003) and CareDirectory. Migrations come in a SQLite set and an Npgsql set and run on boot.
> - **Toolchain**: .NET SDK 10.0.101 (`global.json`); Flutter 3.47.4 / Dart 3.13 via fvm (`.fvmrc`, since 2026-09-14).
> - **Flutter layout**: 16 packages.
>   - `packages/{core,balsm_api,balsm_boundary_lint}`.
>   - 12 modules under `modules/`: account, auth, deletion, disclosure, emergency_card, geofence_block, medications, prescriptions, profile, records, self_report, sessions.
>   - The `app/` shell, which absorbed `home` (2026-07-11).
>   - The client reaches the API only through `packages/balsm_api` (abstract `XxxApi` + dio implementations; 2026-07-02). There is no `BalsmApiClient` in core.
>   - Navigation is the app shell's own route state (`app/lib/balsm_app/routes.dart`), not one app-wide `go_router`.
> - **Auth**: password + one email-code entry (OTP purposes `continue`/`reset`/`delete`) + OIDC (switched off on the client). Custom HS256 JWT. Spec FR-001 has the details.
> - **Flavors**: brand × environment (`app/lib/brands/balsm/main_balsm.dart`, `env/<brand>/<env>.json` + `env/shared.json`, `HOST_SUFFIX`). This replaces `main_<flavor>.dart`. A Dev Config overlay opens by shake in every flavor.
> - **Storage**: on-device schema is raw SQL in `packages/core/lib/src/db/app_database.dart` with TEXT UUIDs. The DB key is a random 32-byte key in secure storage, and SQLCipher comes from the sqlite3 build hook (2026-09-30 / 2026-10-01). The web build uses SQLite3MC WASM over IndexedDB.
> - **Web**: the full signed-in app at `app.balsm.health` (Cloudflare Worker, 2026-10-10), not only public routes.
> - **Telemetry and flags**: Sentry (SaaS) + PostHog EU behind `AnalyticsLogger` (scrubbed, deny-by-default allowlist); feature flags via PostHog.
> - **Release tooling**: update check / forced update (`balsm_app/docs/app-update.md`).
> - **Descoped**: OS medication reminders (2026-09-10).
> - **Localization**: Arabic + English only (2026-10-11).

> **Architecture pivot 2026-06-17**: Cloud backend is **.NET 10.0 ASP.NET Core** (not Supabase Edge Functions + Supabase Auth). Database remains PostgreSQL via EF Core 10. Flutter client calls the .NET API directly via `dio`. `supabase_flutter` SDK removed. Rationale: aligns with Constitution §Technology Stack, eliminates Supabase vendor lock-in, enables local-offline mode per Principle V. Research decisions updated in `research.md §26–§33`.

---

## Summary

Consumer patient app for Egypt, KSA, UAE. Passwordless 3-channel auth (email OTP + Google + Apple) issued by a .NET 10.0 (SDK 10.0.300) ASP.NET Core API. Cloud non-PHI stored in PostgreSQL via EF Core 10.0.8; PHI lives on-device in drift/SQLCipher. Flutter 3.41.9 / Dart 3.11 melos monorepo with 12 packages. Emergency QR, medication reminders offline ≥7 days, self-service deletion with 7-day grace, active sessions management, RTL-native 4-locale UI. Public routes (emergency QR resolver, account deletion, status page) served by Flutter Web.

---

## Module & Bounded Context Mapping

*Retrofitted 2026-07-11 per Constitution 1.8.0 Principle IV (20 canonical contexts,
three data-ownership planes) and `architecture/bounded-contexts/` canvases
([personal-health.md](../../architecture/bounded-contexts/personal-health.md),
[identity-access.md](../../architecture/bounded-contexts/identity-access.md)).*

| Bounded Context | Plane (ADR-10) | Repo | Module | Sub-module / Layer | New/Existing |
|-----------------|----------------|------|--------|--------------------|--------------|
| Personal Health | Consumer | balsm_app | modules/profile | domain (HealthProfile aggregate) + PHI drift tables | New |
| Personal Health | Consumer | balsm_app | modules/medications | domain (Medication aggregate, DoseEvent append-only) + scheduler | New |
| Personal Health | Consumer | balsm_app | modules/emergency_card | domain (EmergencyCardSnapshot) + WidgetKit / QuickSettings | New |
| Personal Health | Consumer | Balsm-Core (backend `src/`) | Modules/EmergencyQr | Commands / Queries / Infrastructure (token surface only — zero PHI) | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Auth | Commands / Domain (AuthSession, AccountLockout) / Infrastructure | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Account | Commands / Queries / Domain / Infrastructure | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Sessions | ActiveSession CRUD + revoke | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Deletion | FSM ACTIVE → DELETION_REQUESTED → purge | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Disclosure | cloud mirror of disclosure_acceptance | New |
| Identity & Access | Cross-plane | Balsm-Core (backend `src/`) | Modules/Geofence | denied_country_blocklist read-side | New |
| Identity & Access | Cross-plane | balsm_app | modules/auth, sessions, account, deletion, disclosure, geofence_block | application/use_cases + presentation per module | New |
| — (shared kernel, no context ownership) | — | Balsm-Core / balsm_app | Balsm.SharedKernel, Balsm.Infrastructure; packages/core, app shell, home (orchestration), balsm_boundary_lint (tooling) | value objects (UuidV7, CountryCode, Bcp47Tag), http/db/backup infra | New |
| — (published language, no context ownership) | — | balsm_app | packages/balsm_api | typed API contracts + DTOs (pure Dart) — the client-side published language / ACL for the cloud API surface | New |

**Primary (owning) context**: **Personal Health** (Core, Consumer plane) — the
patient-owned health record is the phase's differentiating deliverable;
Identity & Access (Generic, Cross-plane) is its enabling surface.
**Cross-context interactions**: Flutter `home` reacts to cross-module domain
events via the `core` event bus (e.g., `DisclosureAccepted`,
`MedicationScheduled`); backend contexts share nothing but SharedKernel
contracts — no cross-module DB access. Emergency QR resolve crosses
Consumer → cloud via a tokenized, PHI-free published surface.
**Detection notes**: mapping matches the canvases' Repo mapping rows verbatim;
`disclosure` is Identity & Access (consent-to-terms lifecycle), while clinical
data consent artifacts remain on-device in Personal Health. No provisional
context touched.

---

## Technical Context

**Language/Version**: Dart 3.11 (3.11.5) / Flutter 3.41.9 stable (client) · C# / .NET 10.0 SDK 10.0.300 `net10.0` (backend) — latest installed SDKs as of 2026-06-17 *(as-built 2026-10-17: Flutter 3.47.4 / Dart 3.13; .NET SDK 10.0.101)*
**Primary Dependencies**:
- Backend: ASP.NET Core 10, EF Core 10.0.8 + Npgsql.EntityFrameworkCore.PostgreSQL 10.0.x, MediatR 14.1, FluentValidation 12.1, Serilog 10.0, Microsoft.AspNetCore.Authentication.JwtBearer, Microsoft.AspNetCore.RateLimiting, Resend .NET SDK (or direct HttpClient), BouncyCastle.Cryptography (AES-256-GCM DOB encryption), Google/Apple OIDC token validation
- Client: Flutter 3.41.9, melos ^7, drift 2.29, sqlcipher_flutter_libs, flutter_secure_storage ^9.x, dio ^5.x, flutter_local_notifications ^17.x, permission_handler ^11.x, cloud_kit (iOS backup), googleapis_auth (Android backup), sentry_flutter ^9.0, go_router ^14.x, riverpod ^2.x
**Storage**: PostgreSQL 16 (cloud non-PHI, EF Core 10.0.8 + Npgsql) · SQLite/SQLCipher (on-device PHI, drift 2.29) · iCloud Drive (iOS backup blob) · Google Drive (Android backup blob)
**Testing**: Flutter test / integration_test · xUnit + WebApplicationFactory (ASP.NET Core integration tests) · Docker Compose test DB
**Target Platform**: iOS 16+ · Android 13+ (SDK 33+) · Flutter Web (public routes) · .NET hosted service on Linux/Docker
**Project Type**: Mobile app (iOS/Android/Web) + REST API (.NET)
**Performance Goals**: SC-001a signup ≤90s wall-time · SC-001b OTP ≤30s P50 · SC-014 QR revocation ≤2s · SC-301 language switch ≤200ms · SC-013 session revoke ≤2s · SC-002a restore ≤30s P50
**Constraints**: Offline ≥7 days (medication reminders) · PHI never on wire plaintext · DOB field-level AES-256-GCM encrypted at application layer · ASP.NET Core RateLimiting handles per-email/per-IP OTP throttle · 4 first-class locales RTL-native · single global account (no per-country sharding in P001 except UAE row residency)
**Scale/Scope**: ~10k DAU Egypt-primary launch · 12 Flutter packages · 7 .NET modules · ~50 screens · ~20 API endpoints

---

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design — all pass.*

**Certification compliance gate**:
- [x] Read `CERTIFICATIONS.md Section 3` — P001 ships ICD-10 optional free-text field only; no FHIR surfaces, no LOINC, no SNOMED, no RxNorm coded values in P001 (cert table: all deferred to P002)
- [x] System URIs: not applicable in P001 (no coded clinical values required in this phase)
- [x] Free-text permitted: allergies, conditions, medications stored verbatim → lossless P002 SNOMED/RxNorm enrichment per forward-compat decision §19
- [x] FHIR resources: N/A in P001 — no FHIR surfaces shipped per spec Certification Compliance table
- [x] Anti-corruption layer: N/A (no FHIR ↔ domain translation in P001)
- [x] `/metadata` CapabilityStatement update: **No** — not required in P001 (cert table)
- [x] New personal data collected: **Yes** — email, country, language, encrypted DOB, handle. Consent captured via `disclosure_acceptance` with supervisory authority snapshot (FR-040)
- [x] Data exportable as FHIR Bundle: **Deferred to P002** per 2026-06-15 directive (no in-app export in P001; DPG Standard compliance tracked in cert register)

**MENA jurisdiction gate**:
- [x] Target jurisdictions: Egypt, KSA, UAE (multi-jurisdiction, FR-300..FR-305)
- [x] Data residency: UAE-resident users provisioned on UAE-resident PostgreSQL instance (FR-049); all others on EU-region instance; encrypted DOB pinned at signup — known gap RR-001 documented in `docs/compliance-risks.md`
- [x] Telemedicine licensing: **N/A** — P001 is patient self-management only, no telemedicine surfaces
- [x] National exchange integration: Riayati/Malaffi/NPHIES/EHA: **N/A in P001** — deferred to P002 per cert table
- [x] DHA/DOH ADHICS: in-scope P001 surfaces reviewed; MOHAP/DHA/DOH ADHICS controls met per spec Certification Compliance table

**Open-source ecosystem gate** (Principle XII):
- [x] All new .NET modules licensed AGPL-3.0-or-later (Balsm-Core repository)
- [x] No PHI in public artifacts — `beforeSend` Sentry scrub + Dio PHI-interceptor + test fixtures use synthetic data only
- [x] Data export path: deferred to P002; `deletion_log` is anonymous; on-device PHI stays user-owned (iCloud/Drive)
- [x] Third-party dependencies pinned — EF Core 10.0.8, Npgsql.EntityFrameworkCore.PostgreSQL 10.0.x, MediatR 14.1, FluentValidation 12.1, all OSS-compatible licenses
- [x] Reproducible builds: .NET SDK pinned via `global.json`; Flutter SDK pinned via `fvm`; Docker base image pinned to SHA
- [x] DCO `Signed-off-by:` policy reaffirmed per Principle XII

**Domain modeling gate** (Principles IV & IX — retrofitted 2026-07-11):
- [x] "Module & Bounded Context Mapping" section completed — all modules mapped, no unmappable module
- [x] Owning bounded context identified: **Personal Health** (Core, Consumer plane); secondary: Identity & Access (Generic, Cross-plane); no cross-context table or internal-class access (enforced by `balsm_boundary_lint` + per-module DbContexts)
- [x] Canvases consulted: `architecture/bounded-contexts/personal-health.md`, `identity-access.md`; mapping consistent with context-map README
- [x] Subdomain classification matched to modeling depth: Personal Health = Core (rich aggregates, append-only DoseEvent timeline); Identity & Access = Generic (thin CQRS, no over-engineering)
- [x] Aggregates identified and kept small: `HealthProfile`, `Medication` (+ `DoseEvent` append-only), `EmergencyCardSnapshot` (Personal Health); `AuthSession`, `AccountLockout`, `ActiveSession`, `DeletionRequest` (FSM), `DisclosureAcceptance` (Identity & Access) — cross-aggregate references by ID only
- [x] Consistency boundaries: transactional within each aggregate; cross-module flows eventual via domain events on the `core` event bus (Flutter) / MediatR notifications (.NET)
- [x] Value Objects immutable: `UuidV7`, `CountryCode`, `Bcp47Tag`, `Money` in shared kernels; invariants live on the model (e.g., DeletionRequest FSM transitions), services orchestrate only
- [x] Domain events past-tense facts (`DisclosureAccepted`, `MedicationScheduled`, `SessionRevoked`); integration events cross the Consumer→cloud boundary only via the PHI-free published API surface
- [x] Repository interfaces in domain layer, implementations in infrastructure (drift on-device; EF Core cloud); names speak ubiquitous language
- [x] No naming smells: no `Manager`/`Helper`/`Processor` domain types in the structure above

---

## Project Structure

### Documentation (this feature)

```text
specs/001-patient-app-mvp/
├── plan.md              # This file
├── research.md          # Phase 0 — all decisions inc. .NET pivot (§26-§33)
├── data-model.md        # Phase 1 — DB schema (updated for .NET auth tables)
├── quickstart.md        # Phase 1 — local dev setup
├── contracts/
│   ├── crash-allowlist.json
│   ├── medication-scheduler.md
│   ├── module-package-boundaries.md
│   ├── supabase-schema.sql       # Kept as PostgreSQL reference schema (EF migrations are authoritative)
│   └── dotnet-api-endpoints.md   # NEW — .NET REST API contract (replaces Supabase Edge Function map)
└── tasks.md             # Phase 2 output (/speckit.tasks — NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# .NET Backend — Balsm-Core/
src/
├── Balsm.API/                    # ASP.NET Core 10 web host; minimal API + controllers
│   ├── Controllers/
│   │   ├── AuthController.cs     # OTP request/verify, Google/Apple OIDC token exchange
│   │   ├── AccountController.cs  # handle claim, profile meta, country/language change
│   │   ├── EmergencyQrController.cs
│   │   ├── SessionsController.cs
│   │   └── DeletionController.cs
│   ├── Middleware/
│   │   ├── CorrelationIdMiddleware.cs
│   │   ├── PhiLeakGuardMiddleware.cs  # blocks non-allowlisted fields from log
│   │   └── AgeGateFilter.cs
│   └── Program.cs
├── Balsm.Infrastructure/         # EF Core 10 + Npgsql, DI registrations
│   ├── Data/
│   │   ├── BalsmDbContext.cs      # Multi-module DbContext composition
│   │   └── Migrations/
│   ├── Auth/
│   │   ├── JwtService.cs         # JWT issue + validation
│   │   ├── OtpService.cs         # 6-digit OTP generation + Resend delivery
│   │   ├── GoogleOidcValidator.cs
│   │   └── AppleOidcValidator.cs
│   ├── Encryption/
│   │   └── DobEncryptionService.cs  # AES-256-GCM DOB encrypt/decrypt; key from env
│   └── RateLimit/
│       └── OtpRateLimitPolicy.cs    # per-email + per-IP + global policies
├── Balsm.SharedKernel/           # Result<T>, domain exceptions, value objects
│   ├── Domain/
│   │   ├── CountryCode.cs
│   │   ├── Bcp47Tag.cs
│   │   └── UuidV7.cs
│   └── Infrastructure/
│       └── BaseDbContext.cs
└── Modules/
    ├── Auth/                     # AuthSession aggregate, OTP flow, lockout
    │   ├── Commands/
    │   │   ├── RequestOtpCommand.cs
    │   │   ├── VerifyOtpCommand.cs
    │   │   ├── ExchangeGoogleTokenCommand.cs
    │   │   └── ExchangeAppleTokenCommand.cs
    │   ├── Domain/
    │   │   ├── AuthSession.cs
    │   │   └── AccountLockout.cs
    │   └── Infrastructure/
    │       └── AuthDbContext.cs
    ├── Account/                  # user_account, handle, country/language
    │   ├── Commands/
    │   ├── Queries/
    │   ├── Domain/
    │   └── Infrastructure/
    ├── EmergencyQr/              # mint, resolve, revoke
    │   ├── Commands/
    │   ├── Queries/
    │   └── Infrastructure/
    ├── Sessions/                 # ActiveSession CRUD, revoke
    │   └── ...
    ├── Deletion/                 # FSM: ACTIVE → DELETION_REQUESTED → purge
    │   └── ...
    ├── Disclosure/               # Cloud mirror of disclosure_acceptance
    │   └── ...
    └── Geofence/                 # denied_country_blocklist read-side

tests/
├── Balsm.API.IntegrationTests/  # WebApplicationFactory + TestContainers PostgreSQL
├── Modules/
│   ├── Auth.Tests/
│   ├── Account.Tests/
│   ├── EmergencyQr.Tests/
│   └── Deletion.Tests/
└── Shared/
    └── TestFixtures/

# Flutter Client — balsm_app/
packages/
├── core/                  # Shared kernel: event bus, i18n, HTTP client (dio), value objects
│   ├── lib/src/
│   │   ├── domain/        # UuidV7, CountryCode, Bcp47Tag, Money
│   │   ├── infrastructure/
│   │   │   ├── http/      # BalsmApiClient (dio wrapper), auth interceptor
│   │   │   ├── db/        # SQLCipher drift setup, key derivation
│   │   │   └── backup/    # BackupAdapter, iCloudBackupAdapter, DriveBackupAdapter
│   │   └── notifications/ # permission_state_provider, notification scheduler
│   └── test/
├── auth/                  # AuthSession aggregate, OTP/Google/Apple flows
│   ├── lib/src/
│   │   ├── application/use_cases/
│   │   └── presentation/screens/
│   └── test/
├── profile/               # HealthProfile aggregate + PHI drift tables
├── medications/           # Medication aggregate + DoseEvent append-only
├── emergency_card/        # EmergencyCardSnapshot, QR mint + WidgetKit/QuickSettings
├── sessions/              # ActiveSession list + revoke
├── account/               # CountryCode, Bcp47Tag value objects; country/language change
├── deletion/              # DeletionRequest FSM client side
├── disclosure/            # DisclosureAcceptance; on-device canonical
├── geofence_block/        # Denied-country read + blocked signup screen
├── home/                  # Orchestration: nudges react to cross-module events
└── balsm_boundary_lint/   # custom_lint rules enforcing module boundaries

app/                       # Runnable Flutter shell (iOS/Android/Web)
├── lib/
│   ├── main_dev.dart
│   ├── main_staging.dart
│   └── main_prod.dart
└── integration_test/

# Supabase (retained for PostgreSQL migrations toolchain only in P001)
supabase/
└── supabase/
    └── migrations/        # SQL migration files applied to PostgreSQL (EF migrations primary)
```

**Structure Decision** *(as-built: backend in `Balsm-API-DotNet/`, Flutter modules under `balsm_app/modules/`, no `supabase/` directory — see As-built deltas at top)*: Option 3 (Mobile + API). .NET backend in `Balsm-Core/src/` + `Balsm-Core/tests/`. Flutter monorepo at `balsm_app/`. `supabase_flutter` SDK replaced by `core` package `BalsmApiClient` (dio). Supabase Auth replaced by `Balsm.Infrastructure.Auth` (custom JWT + OTP + OIDC validation). RLS replaced by ASP.NET Core policy-based authorization. `supabase/migrations/` directory retained as the SQL source-of-truth for schema migrations run against the managed PostgreSQL instance.

---

## Complexity Tracking

> No constitution violations requiring justification in this plan. All abstractions follow DDD Principle IV (aggregates + domain events), performance Principle VII (EF Core projections, async everywhere, pagination at DB), and offline-first Principle V (client holds PHI, .NET API holds non-PHI only).

*(Table intentionally empty — no unjustified complexity introduced.)*
