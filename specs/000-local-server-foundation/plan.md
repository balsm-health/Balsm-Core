# Implementation Plan: Local Server Foundation (Phase 0)

**Branch**: `000-local-server-foundation` (planning performed from `main` per the user's standing override) | **Date**: 2026-05-30 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/000-local-server-foundation/spec.md` and the live state of `Balsm-API-DotNet`.
**Status**: Partially implemented (audited 2026-10-17): 89 / 173 tasks done; FRs: 8 done, 16 partial. See [§Implementation Status](#implementation-status-2026-10-17) and [spec.md §Implementation Status](./spec.md#implementation-status-2026-10-17).

## Summary

Phase 0 extends the existing `Balsm-API-DotNet` repository, which is already past the scaffolding stage. The plan reuses every existing capability and limits new code to the smallest delta required by the spec. Confirmed-existing capabilities (cited by file path):

- **Single-process Standalone host**: `src/Balsm.API/Program.cs` already calls `UseWindowsService()` + `UseSystemd()`, generates a self-signed cert via `Balsm.Supervisor.Security.CertificateService.EnsureCertificate(...)`, binds Kestrel to HTTP `:5050` + HTTPS `:5051` (the canonical default), and **loads `Balsm.Supervisor` as an in-process library** via `AddSupervisorModule(...)` + `AddApplicationPart(typeof(SupervisorRegistration).Assembly)`. Foundation phase therefore ships **one** OS service in Standalone mode; the second `balsm-supervisor.service` unit in `packaging/linux/` is reserved for split-process Network/Public deployments and is not a Phase 0 concern.
- **Modular monolith skeleton**: 13 modules exist in-tree (`src/Modules/{Account,Auth,Customer,Deletion,Disclosure,EmergencyQr,Entity,Geofence,Identity,Inventory,POS,Prescription,Sessions}/` — see `architecture/bounded-contexts/README.md` §Module → Context Mapping). The original six (`Customer,Entity,Identity,Inventory,POS,Prescription`) each contain four projects (`{Module}.{Api,Application,Domain,Infrastructure}`); the seven added by P001 (`Account,Auth,Sessions,Deletion,Disclosure,Geofence,EmergencyQr` — Identity & Access / Personal Health contexts) are out of Phase 0 scope; each Application layer already has `DependencyInjection.cs` registering MediatR + FluentValidation via `RegisterServicesFromAssembly(AssemblyReference.Assembly)`; each Api layer has `ModuleRegistration.cs` exposing `Add{Module}Module`; each Infrastructure layer has `DependencyInjection.cs` exposing `Add{Module}Infrastructure(IConfiguration)` that calls `services.AddDbContext<{Module}DbContext>(o => o.ConfigureDatabase(dbOptions))`. Domain + Application directories are empty except for `AssemblyReference.cs`.
- **SharedKernel building blocks**: `BaseEntity` (`Guid Id`, `CreatedAt/By`, `UpdatedAt/By`, `IsDeleted`, `DeletedAt/By`), `AggregateRoot` (domain events), `Result` + `Result<T>` + `Error`, `IRepository<T>`, `IUnitOfWork`, `PagedList<T>`, `PagingParams`, `IDomainEvent` + `IDomainEventDispatcher` + `DomainEventDispatcher`.
- **Shared infrastructure**: `Balsm.Infrastructure.DependencyInjection.AddSharedInfrastructure(...)` registers `IDomainEventDispatcher` and binds `DatabaseOptions`; `BaseDbContext` applies a **global query filter on `BaseEntity.IsDeleted`** and sets audit timestamps in `SaveChangesAsync`; `BaseRepository` provides EF Core CRUD; `CorrelationIdMiddleware` + `ExceptionHandlingMiddleware` already in the pipeline.
- **Supervisor (in-process)**: `Balsm.Supervisor` ships `FirstRunService` (browser-opening BackgroundService that writes a sentinel and currently invokes `https://localhost:<httpsPort>/admin/setup`), `MdnsService` (`Makaretu.Dns.Multicast 0.27.0`, registers `_balsm._tcp.local.` + responds to `<MdnsHostname>.local` A-queries), `CloudflareTunnelService` (FR-013 Public mode), `NetworkDiscoveryService`, `ConnectionInfoService`, `ServerStatusService` (status payload + mode-switch that rewrites `appsettings.Production.json`), `SelfUpdateService`, `FederationService` + `FileFederationStore`, `SyncService`. Auth: `AdminAuthService` with **PBKDF2 100k iterations**, 5-fail / 15-min lockout (matches Constitution §II); `AdminSessionService` + cookie `balsm_admin_session`; `FileCredentialStore` JSON file. Middleware: `AdminSetupRedirectMiddleware`, `AdminAuthMiddleware` (whitelists `/api/v1/admin/auth/{setup,login,status}`), `FederationAuthMiddleware`. Public-facing surface lives under `/api/v1/admin/*` and is cookie-authenticated; setup/login/status are exempted.
- **Existing endpoints in scope**: `Balsm.API.Controllers.HealthController` (`/api/v1/health`), `VersionController` (`/api/v1/version`); `Balsm.Supervisor.Controllers` provides `Auth`, `Connect`, `Control`, `FederationAdmin`, `Federation`, `Network`, `Status`, `Tunnel`, `Update` (all `/api/v1/admin/*`). `Modules.Identity.Api.Controllers.UsersController` has a placeholder `/api/v1/users/ping`. `Modules.Entity.Api.Controllers/` is empty.
- **Cross-platform packaging**: `packaging/windows/{install.ps1, install-standalone.ps1, start.bat, uninstall*.ps1}`; `packaging/macos/{build-pkg.sh, com.balsm.api.plist, com.balsm.supervisor.plist, scripts/}` (produces a `.pkg` shipped inside a `.dmg`); `packaging/linux/{balsm-api.service, balsm-supervisor.service, build-deb.sh, debian/}`.
- **Admin SPA**: `admin-ui/` (React 19 + Vite + TypeScript) with `App.tsx`, `api.ts`, `pages/{SetupPage, LoginPage, DashboardPage}`, `components/{StatusCard, ModeCard, NetworkCard, FederationCard, TunnelCard, UpdateCard, SettingsCard}`. Build output is copied to `Balsm.API/wwwroot/admin/` and served as static files (verified in `Program.cs` `UseStaticFiles` + `MapFallbackToFile`). *Changed 2026-10-17 (code since `19f371c`, 2026-06-06): the SPA is served at the host root (`RequestPath = ""`), not under `/admin`, through `UseStaticFiles` + `MapFallback`. The API is also reachable at `api.<host>`, and the SPA calls it cross-origin with `credentials: 'include'`.*
- **Central package pinning** (`Directory.Packages.props`): MediatR 14.1.0, FluentValidation 12.1.1, EF Core 10.0.5 (Sqlite + Postgres providers), Serilog 10.0.0, `Microsoft.Extensions.Hosting.{WindowsServices, Systemd}` 10.0.0, `Makaretu.Dns.Multicast 0.27.0`, xUnit 2.9.3, FluentAssertions 8.3.0.

The delta required by the spec is therefore: (1) fill the empty Entity + Identity Domain / Application layers with the Workspace, EntityRoot, EntityType, Branch, AdminUserMirror aggregates/entities + the Identity-owned `LockoutRecord`, and the CQRS handlers + validators + controllers (commands are intent-revealing and mutate only via aggregate methods); (2) add cross-cutting `Balsm.Infrastructure.{Lifecycle, Backup, Audit, Operations, Localization}` namespaces + an `AuditSaveChangesInterceptor` + a `MigrationGateMiddleware` + WAL PRAGMA wiring in `DatabaseServiceExtensions`; (3) extend `AdminAuthService` from PBKDF2 to Argon2id (lazy migration on next login) and add a one-time recovery code surface (recovery-code material is credential-file state managed by a Supervisor `RecoveryCodeService` — NOT a domain aggregate; Identity & Access is a Generic subdomain and stays lightweight per Constitution Principle IV); (4) add system-tray UI cards / pages (Entities, Backups, Audit, Recovery) to `admin-ui/` plus i18n bundles for English + Arabic with RTL; (5) wire two new hosted services (`BackupScheduler`, `AuditRetentionJob`) into the existing `AddSharedInfrastructure` registration.

## Module & Bounded Context Mapping

*Retrofitted 2026-07-11 per Constitution 1.8.0 Principle IV (20 canonical contexts,
three data-ownership planes) and `architecture/bounded-contexts/` canvases
([entity-management.md](../../architecture/bounded-contexts/entity-management.md),
[identity-access.md](../../architecture/bounded-contexts/identity-access.md)).*

| Bounded Context | Plane (ADR-10) | Repo | Module | Sub-module / Layer | New/Existing |
|-----------------|----------------|------|--------|--------------------|--------------|
| Entity Management | Provider | Balsm-API-DotNet | src/Modules/Entity | Domain (Workspace, EntityRoot, EntityType, Branch aggregates + WorkspaceStatus + domain events) + Application (intent-revealing CQRS) + Api (controllers) | Existing skeleton, filled in-place |
| Identity & Access | Cross-plane | Balsm-API-DotNet | src/Modules/Identity | Domain (AdminUserMirror, LockoutRecord) + Application + Infrastructure (IdentityDbContext) | Existing skeleton, filled in-place |
| Identity & Access | Cross-plane | Balsm-API-DotNet | src/Balsm.Supervisor | Auth (AdminAuthService PBKDF2→Argon2id, FileCredentialStore, AdminSessionService, RecoveryCodeService — file-store credential material, no domain aggregate) + Middleware | Existing, extended |
| — (shared kernel / infra, sanctioned non-context value `infrastructure`) | — | Balsm-API-DotNet | src/Balsm.Infrastructure | Lifecycle, Backup, Audit, Operations (EF schema `ops` — NOT "Platform", reserved for the canonical Platform plane), Localization namespaces; AuditSaveChangesInterceptor; MigrationGateMiddleware; WAL wiring | New namespaces |
| — (admin surface of the two contexts above) | Provider | Balsm-API-DotNet | admin-ui/ | pages/ + components/ (Entities, Backups, Audit, Recovery) + ar/en i18n RTL | Existing, extended |

**Primary (owning) context**: **Entity Management** (Supporting, Provider
plane) — Workspace / Entity / Branch is the phase's domain deliverable;
Identity & Access carries the single-admin auth surface.
**Cross-context interactions**: `AdminUserMirror` mirrors the file-backed admin
credential (Identity & Access) for audit-join purposes only — referenced by ID
from audit entries; no cross-module DB access; no domain events cross the two
modules in this phase.
**Detection notes**: matches Structure Decision ("no new module, no new
bounded context, no new process"); dormant module skeletons (Customer,
Inventory, POS, Prescription) stay untouched and map to their own contexts in
later phases (P006–P013).

## Technical Context

**Language/Version**: .NET 10.0 (C#) for `Balsm.API`, `Balsm.Supervisor`, `Balsm.Infrastructure`, `Balsm.SharedKernel`, and all `Modules/*` projects. TypeScript 5.8 + React 19 for `admin-ui/`. PowerShell for `packaging/windows/install*.ps1`. Bash for `packaging/macos/build-pkg.sh` and `packaging/linux/build-deb.sh`.

**Primary Dependencies (already pinned in `Directory.Packages.props` — keep)**: MediatR 14.1.0 (CQRS), FluentValidation 12.1.1, EF Core 10.0.5 + Sqlite + Postgres providers, Serilog.AspNetCore 10.0.0, `Microsoft.Extensions.Hosting.{WindowsServices, Systemd}` 10.0.0, `Makaretu.Dns.Multicast 0.27.0`.

**Primary Dependencies (new — to be added to `Directory.Packages.props`)**:
- `Konscious.Security.Cryptography.Argon2` 1.3.1 — replaces PBKDF2 in `AdminAuthService` (FR-017 memory-hard requirement).
- `NCrontab` 3.3.3 — cron expression parsing for `BackupScheduler` (FR-011a) and `AuditRetentionJob` (FR-016a).

**Frontend-side new dependencies (`admin-ui/package.json`)**: `react-i18next` 14.x, `i18next` 23.x, `i18next-browser-languagedetector` 8.x — FR-019 admin UI Arabic + English with RTL.

**Storage**: SQLite (`balsm.db`) for domain data, accessed via per-module EF Core DbContexts that all derive from `Balsm.Infrastructure.Data.BaseDbContext`. Backups written under a configurable directory (default `<install-dir>/backups/`). Audit JSONL archives written to the same directory. Admin credential file remains the canonical secret store at the path managed by `Balsm.Supervisor.Auth.FileCredentialStore`; this file's JSON shape (`AdminCredentials`) gets four new fields (`passwordHashAlgorithm`, `recoveryCodeHash`, `recoveryCodeCreatedAt`, `recoveryCodeUsedAt`, `recoveryCodeRetiredAt`) — backwards-compatible with the existing layout.

**Testing**: xUnit + `WebApplicationFactory` integration tests in `tests/Balsm.API.Tests/` and `tests/Balsm.Supervisor.Tests/` (both projects already present). New integration tests use a real in-process SQLite database per Constitution §VI (no DB mocks); cover migration gate, backup/restore atomic swap, audit retention prune+export, FR-018 single-admin enforcement, recovery-code one-time-use. Admin SPA gets Vitest unit tests + Playwright end-to-end for the wizard, recovery-code, and entity flows.

**Target Platform**: Windows 10+ (registers `BalsmApi` Windows Service via `packaging/windows/install.ps1`), macOS 12+ (loads `com.balsm.api.plist` LaunchDaemon via `packaging/macos/build-pkg.sh` postinstall), Ubuntu 20.04 LTS+ Linux (`balsm-api.service` systemd unit via `packaging/linux/build-deb.sh`). Minimum hardware: 4 GB RAM, dual-core CPU, 20 GB free disk.

**Project Type**: Existing modular monolith (web application) with the Supervisor library co-hosted in the single Standalone process and a React SPA frontend served from `Balsm.API/wwwroot/admin/`.

**Performance Goals**: identical to spec (SC-002, SC-006, FR-008, FR-011).

**Constraints**:
- Reuse the existing `DatabaseOptions` (SQLite/Postgres switch) and `BaseDbContext` (soft-delete query filter, audit timestamps). Do **not** introduce a second DI registration pattern.
- Reuse cookie auth (`balsm_admin_session`) for `/api/v1/admin/*`. Do **not** introduce JWT for the local admin panel at Phase 0 — JWT remains for Federation / Network / Public clients outside the foundation surface. The cookie MUST be `HttpOnly; Secure; SameSite=Strict; Path=/`, and because it is a cookie-authenticated SPA, `AdminAuthMiddleware` MUST require a custom `X-Balsm-Csrf: 1` header on every state-changing `/api/v1/admin/*` request (custom-header CSRF defense; T038b).
- Plain HTTP `:5050` MUST serve only `307 → HTTPS` redirects + `/api/v1/health`; credentials/API traffic never transit cleartext (HSTS on `:5051`). The mDNS `http_port` field is a discovery hint, not an API fallback.
- Secrets/logging: Serilog MUST NEVER log request/response bodies of `/api/v1/admin/auth/*` (passwords, one-time recovery codes). Backups are AES-256-GCM-encrypted at rest (or FDE is a documented prerequisite); the backup + audit-archive directory is `0700`/service-user-only; the credential file is `0600`/SYSTEM-only.
- IP-derived controls (rate limit, lockout, audit `SourceIp`) MUST use the real client IP via `ForwardedHeadersMiddleware` trusting only the tunnel hop in Public mode — never the loopback proxy address.
- Default ports remain `:5050` (HTTP) / `:5051` (HTTPS). Spec FR-003 already aligns.
- Existing `AdminAuthMiddleware` whitelist (`/api/v1/admin/auth/{setup,login,status}`) governs all new wizard / recovery endpoints — new public endpoints MUST be added to the whitelist explicitly.
- All new endpoints under `/api/v1/admin/*` to inherit the existing cookie middleware automatically.
- No `EnsureCreated` in any production code path.
- No hard deletes on domain tables — the existing `BaseEntity.IsDeleted` query filter is sufficient.

**Scale/Scope**: 1 workspace × 1 entity × 1..N branches × 1 admin per server install.

**Routing Conventions**: All endpoints follow [`architecture/routing-best-practices.md`](../architecture/routing-best-practices.md):
- Standard response envelope (`data`/`error` + `meta.requestId`)
- Pagination via `page`/`pageSize` query params with `links.first/prev/self/next/last`
- Status codes: 200/201 for success, 400/404/409/412/422 for client errors, 429 for rate limits, 503 for service unavailable
- Error codes follow `{DOMAIN}_{ERROR_TYPE}` pattern (e.g., `WORKSPACE_ALREADY_EXISTS`)
- `Idempotency-Key` header on backup/restore endpoints to prevent double-triggers
- `X-Request-ID` on all responses for traceability
- **API subdomains**: `local.balsm.health` for the local server, `api.balsm.health` for future cloud SaaS. Development uses `localhost:5051`. See [`architecture/api-routing-strategy.md`](../architecture/api-routing-strategy.md) §Subdomain Strategy.

## Constitution Check

| Principle | Status | Evidence / Notes |
|-----------|--------|------------------|
| I. Patient Safety First | N/A | No clinical data at Phase 0 |
| II. Security & Privacy by Design | PASS | `AdminAuthService` already enforces 5/15 lockout. Soft-delete enforced by `BaseDbContext`. PBKDF2 → Argon2id swap satisfies FR-017 |
| III. Regulatory Compliance | PASS | DPG + PDPL covered. Audit JSONL archive provides data-portability |
| IV. Modular Monolith with DDD | PASS | New work strictly inside existing module boundaries (`Modules/Entity`, `Modules/Identity`) plus cross-cutting infra namespaces; no cross-module DB access. Contexts mapped in §Module & Bounded Context Mapping — Entity Management (primary, Provider plane) + Identity & Access (Cross-plane) per `architecture/bounded-contexts/` canvases; aggregates small (Workspace, EntityRoot, Branch, AdminUserMirror), cross-aggregate refs by ID, invariants + domain events on the model, commands intent-revealing (`RenameWorkspaceCommand`, `ChangeWorkspaceSlugCommand`, `Deactivate…`/`Reactivate…`). Identity & Access is Generic — kept lightweight: recovery-code = credential-file material via `RecoveryCodeService`, no aggregate; `LockoutRecord` state owned by the Identity module. Ops state is namespaced `Operations`/`ops`, avoiding collision with the canonical Platform plane |
| V. Offline-First, Cloud-Enhanced | PASS | Standalone default. `CloudflareTunnelService` already provides Public mode |
| VI. Test-First Discipline | PASS | Existing test projects extended with real in-process SQLite |
| VII. Performance as a Feature | PASS | SC-002, SC-006 quantified; `AsNoTracking()` and pagination enforced by repo standards |
| VIII. Multi-Platform Consistency | **DEVIATION (2)** | (a) Linux drops `.AppImage`. (b) macOS installer is `.pkg` (existing build), not `.dmg`. See Complexity Tracking |
| IX. Ubiquitous Language | PASS | Canonical "entity" / "workspace" / "branch"; .NET command/query naming (`CreateEntityCommand`, `GetWorkspaceQuery`) per existing repo CLAUDE.md |
| X. AI Governance | N/A | No AI at Phase 0 |
| XI. Certifications & Standards Compliance | PASS | No FHIR / LOINC / SNOMED / RxNorm / ICD-10 resources introduced |

**Certification compliance gate**: identical to prior pass — no clinical resources; `/metadata` CapabilityStatement update not required.

**Gate result**: PASS with two documented deviations (installer matrix).

## Project Structure

### Documentation

```text
specs/000-local-server-foundation/
├── plan.md          # This file
├── research.md      # Phase 0
├── data-model.md    # Phase 1
├── quickstart.md    # Phase 1
├── contracts/
│   ├── http-admin-api.yaml
│   ├── cli-commands.md
│   └── mdns-service.md
└── checklists/requirements.md
```

### Source code in `Balsm-API-DotNet/` (extension, not new project)

Annotation: **(existing)** = present today; **(empty scaffold)** = directory exists but no `.cs` files beyond `AssemblyReference.cs`; **(new)** = to be added.

```text
Balsm-API-DotNet/
├── Directory.Packages.props                                                # (existing) — add Konscious.Security.Cryptography.Argon2 + NCrontab
├── src/
│   ├── Balsm.API/                                                          # (existing) single Standalone host
│   │   ├── Program.cs                                                      # (existing) — register MigrationGate, BackupScheduler, AuditRetentionJob hosted services; add RateLimitMiddleware + AuditEnricherMiddleware to pipeline
│   │   ├── Controllers/{Health,Version}Controller.cs                       # (existing) — extend Health payload (ready flag) + add /api/v1/server-info endpoint via new ServerInfoController in Balsm.API/Controllers
│   │   └── wwwroot/admin/                                                  # (existing) compiled SPA destination
│   ├── Balsm.Supervisor/                                                   # (existing — in-process library in Standalone)
│   │   ├── SupervisorRegistration.cs                                       # (existing) AddSupervisorModule — extend to register RecoveryCodeService + IPasswordHasher + Argon2idHasher
│   │   ├── Auth/
│   │   │   ├── AdminAuthService.cs                                         # (existing) PBKDF2 → Argon2id swap; lazy migration on next login; recovery-code consume path
│   │   │   ├── AdminCredentials.cs                                         # (existing) add five new fields (passwordHashAlgorithm + recovery-code fields)
│   │   │   ├── AdminSessionService.cs                                      # (existing) wire idle-timeout from ServerConfig.session_idle_minutes
│   │   │   ├── FileCredentialStore.cs                                      # (existing) extend JSON read/write; default-fill missing fields
│   │   │   ├── ICredentialStore.cs / LoginResult.cs                        # (existing)
│   │   │   ├── IPasswordHasher.cs                                          # (new) abstraction over hashers
│   │   │   ├── Pbkdf2Hasher.cs                                             # (new) verify-only path for legacy hashes
│   │   │   └── Argon2idHasher.cs                                           # (new) verify + hash path (Konscious)
│   │   ├── Controllers/
│   │   │   ├── AuthController.cs                                           # (existing) — add /recovery/use + /recovery/regenerate endpoints; update whitelist
│   │   │   ├── ConnectController.cs / ControlController.cs                 # (existing)
│   │   │   ├── FederationAdminController.cs / FederationController.cs     # (existing)
│   │   │   ├── NetworkController.cs / StatusController.cs                  # (existing) — Status extended with cert SHA-256 + workspace name
│   │   │   ├── TunnelController.cs / UpdateController.cs                   # (existing)
│   │   ├── Middleware/
│   │   │   ├── AdminSetupRedirectMiddleware.cs                             # (existing) FR-004 redirect — unchanged
│   │   │   ├── AdminAuthMiddleware.cs                                      # (existing) cookie auth — extend public-path whitelist with /api/v1/admin/auth/recovery/*
│   │   │   └── FederationAuthMiddleware.cs                                 # (existing)
│   │   ├── Security/CertificateService.cs                                  # (existing) — add public `GetFingerprint()` returning SHA-256
│   │   ├── Services/
│   │   │   ├── FirstRunService.cs                                          # (existing) — extend to call RecoveryCodeService.GenerateAsync at setup completion and surface in the response
│   │   │   ├── MdnsService.cs                                              # (existing) — add pre-setup instance name flip + react to mode change events from ControlController
│   │   │   ├── CloudflareTunnelService.cs                                  # (existing) — refactor behind new ITunnelProvider abstraction
│   │   │   ├── ServerStatusService.cs                                      # (existing) — payload extension
│   │   │   ├── NetworkDiscoveryService.cs / ConnectionInfoService.cs       # (existing)
│   │   │   ├── SelfUpdateService.cs / FederationService.cs / FileFederationStore.cs / SyncService.cs   # (existing)
│   │   │   ├── ITunnelProvider.cs                                          # (new) FR-013 abstraction
│   │   │   ├── NullTunnelProvider.cs                                       # (new) used in Standalone + Network modes
│   │   │   └── RecoveryCodeService.cs                                      # (new) FR-018a generate / verify / retire
│   │   └── Tray/                                                           # (new) cross-platform tray surface for FR-014 + US1 AS#1
│   ├── Balsm.Infrastructure/                                               # (existing) cross-cutting
│   │   ├── DependencyInjection.cs                                          # (existing) AddSharedInfrastructure — extend to register MigrationGate, AuditSaveChangesInterceptor, BackupScheduler, AuditRetentionJob, BackupOptions, AuditOptions
│   │   ├── Configuration/
│   │   │   ├── DatabaseOptions.cs                                          # (existing)
│   │   │   └── DatabaseServiceExtensions.cs                                # (existing) — extend with SQLite PRAGMA initializer (WAL, busy_timeout, etc.)
│   │   ├── Data/
│   │   │   ├── BaseDbContext.cs                                            # (existing) soft-delete + audit fields — keep unchanged
│   │   │   └── BaseRepository.cs                                           # (existing) — keep unchanged
│   │   ├── Middleware/
│   │   │   ├── CorrelationIdMiddleware.cs / ExceptionHandlingMiddleware.cs # (existing) — keep
│   │   │   ├── MigrationGateMiddleware.cs                                  # (new) FR-010 / FR-010a / FR-011b — 503 while pending
│   │   │   ├── RateLimitMiddleware.cs                                      # (new) FR-017 wizard + login throttling (composite (email, source-ip) key)
│   │   │   └── AuditEnricherMiddleware.cs                                  # (new) populate AsyncLocal AuditContext (actor + IP)
│   │   ├── Lifecycle/                                                      # (new)
│   │   │   ├── MigrationRunner.cs                                          # (new) IHostedService — apply pending EF migrations on startup; populate ReadinessGate
│   │   │   ├── MigrationRecoveryService.cs                                 # (new) FR-010a recovery for interrupted migrations
│   │   │   └── ReadinessGate.cs                                            # (new) thread-safe boolean read by Health / MigrationGate
│   │   ├── Backup/                                                         # (new)
│   │   │   ├── SqliteOnlineBackupService.cs                                # (new) FR-011 via Microsoft.Data.Sqlite BackupDatabase
│   │   │   ├── BackupScheduler.cs                                          # (new) FR-011a — NCrontab + IHostedService
│   │   │   ├── RestoreOrchestrator.cs                                      # (new) FR-011b — atomic File.Replace + integrity_check
│   │   │   └── BackupOptions.cs                                            # (new) bound from ServerConfig
│   │   ├── Audit/                                                          # (new)
│   │   │   ├── AuditContext.cs                                             # (new) AsyncLocal ambient context (actor, source IP, correlation id)
│   │   │   ├── AuditLogWriter.cs                                           # (new) append-only writer
│   │   │   ├── AuditSaveChangesInterceptor.cs                              # (new) EF Core interceptor — captures Added / Modified / IsDeleted-flip on BaseEntity
│   │   │   ├── AuditRetentionJob.cs                                        # (new) FR-016a daily prune + JSONL export
│   │   │   └── AuditExportSink.cs                                          # (new) JSONL writer + SHA-256 + fsync
│   │   ├── Operations/                                                     # (new) local-server ops state — EF schema `ops` (NOT "Platform": reserved for the canonical Platform plane)
│   │   │   ├── ServerConfigEntry.cs                                        # (new) key→value config store (data-model A.10)
│   │   │   ├── OperationsDbContext.cs                                      # (new) DbSets: ServerConfigEntry, BackupFile, AuditLog, AuditArchive, MigrationStateRecord
│   │   │   ├── OperationsSeedData.cs                                       # (new) 13 seeded ServerConfig keys
│   │   │   └── Configurations/                                             # (new) EF configurations for the ops entities
│   │   └── Localization/                                                   # (new) FR-019 server-side locale resolution
│   ├── Balsm.SharedKernel/                                                 # (existing) — keep
│   │   ├── Domain/{BaseEntity, AggregateRoot, ValueObject}.cs              # (existing) — IDs are Guid
│   │   ├── Events/{IDomainEvent, IDomainEventDispatcher, DomainEventDispatcher, IDomainEventHandler}.cs  # (existing)
│   │   ├── Pagination/{PagedList, PagingParams}.cs                         # (existing) — reuse in list endpoints
│   │   ├── Repositories/{IRepository, IUnitOfWork}.cs                      # (existing)
│   │   └── Results/{Result, Error}.cs                                      # (existing) — return type for all command handlers
│   └── Modules/
│       ├── Entity/
│       │   ├── Balsm.Entity.Domain/                                        # (empty scaffold) — add Workspace, EntityRoot, EntityType, Branch + Events
│       │   ├── Balsm.Entity.Application/                                   # (empty scaffold) — add Commands {Create,Update,Deactivate}{Workspace,Entity,Branch}Command : IRequest<Result<…>> + handlers + Queries (GetWorkspace, ListEntities, GetEntityById, ListBranches) + Validators + DTOs; DI already registers MediatR + FluentValidation
│       │   ├── Balsm.Entity.Infrastructure/                                # (existing) — extend EntityDbContext with DbSets + Configurations; add Migrations/InitialEntitySchema + repositories implementing SharedKernel IRepository<>
│       │   └── Balsm.Entity.Api/Controllers/{Workspace,Entities,Branches,EntityTypes}Controller.cs  # (new) controllers under /api/v1/admin/* using MediatR + Result mapping
│       ├── Identity/
│       │   ├── Balsm.Identity.Domain/                                      # (empty scaffold) — add AdminUserMirror (no password material) + LockoutRecord (lockout is Identity & Access language — data-model A.11)
│       │   ├── Balsm.Identity.Application/                                  # (empty scaffold) — add EnforceSingleAdminPolicy + UpdateAdminLocaleCommand
│       │   ├── Balsm.Identity.Infrastructure/                              # (existing) IdentityDbContext — extend with AdminUserMirror (filtered unique index) + LockoutRecord entities
│       │   └── Balsm.Identity.Api/Controllers/UsersController.cs           # (existing /ping) — extend with /me endpoint returning AdminUserMirror projection
│       ├── Customer / Inventory / POS / Prescription                        # (existing — untouched at Phase 0; map to Customer Relations / Inventory / Point of Sale / Prescriptions contexts)
│       ├── Account / Auth / Sessions / Deletion / Disclosure / Geofence     # (existing — P001 Identity & Access modules; untouched at Phase 0)
│       ├── EmergencyQr                                                      # (existing — P001 Personal Health module; untouched at Phase 0)
├── admin-ui/                                                                # (existing) React SPA
│   ├── package.json                                                         # (existing) — add react-i18next + i18next + i18next-browser-languagedetector
│   ├── src/
│   │   ├── App.tsx                                                          # (existing) — extend route map; mount HtmlDirSync
│   │   ├── api.ts                                                           # (existing) — extend with typed clients for Workspace/Entity/Branch/Backup/Audit/Recovery (generated from contracts/http-admin-api.yaml or hand-written; choice is implementation-phase)
│   │   ├── pages/
│   │   │   ├── SetupPage.tsx                                                # (existing) — extend with locale picker + recovery-code display step
│   │   │   ├── LoginPage.tsx                                                # (existing) — extend with 423 Locked surface
│   │   │   ├── DashboardPage.tsx                                            # (existing) — extend cards with workspace name + cert fingerprint
│   │   │   ├── EntityManagementPage.tsx                                     # (new)
│   │   │   ├── BackupsPage.tsx                                              # (new)
│   │   │   ├── AuditLogPage.tsx                                             # (new)
│   │   │   └── RecoveryPage.tsx                                             # (new)
│   │   ├── components/                                                      # (existing cards) — add EntityCard, BranchListCard, BackupListCard, AuditTable
│   │   └── i18n/                                                            # (new) en + ar JSON bundles; dir="rtl" toggle
│   └── tests/                                                               # (new) Vitest + Playwright
├── packaging/                                                                # (existing — keep)
│   ├── linux/{balsm-api.service, balsm-supervisor.service, build-deb.sh, debian/}     # (existing) — drop AppImage in debian/
│   ├── macos/{build-pkg.sh, com.balsm.api.plist, com.balsm.supervisor.plist, scripts/} # (existing) — produces .pkg
│   └── windows/{install.ps1, install-standalone.ps1, start.bat, uninstall*.ps1}        # (existing)
├── tunnel-registry/                                                         # (existing) Cloudflare Worker
├── scripts/{publish-all.sh, publish-standalone.sh}                          # (existing)
└── tests/
    ├── Balsm.API.Tests/                                                     # (existing) — extend
    └── Balsm.Supervisor.Tests/                                              # (existing) — extend
```

**Structure Decision**: Phase 0 work is an in-place extension of `Balsm-API-DotNet`. There is no new module, no new bounded context, no new process. Standalone mode runs a single Kestrel host (`Balsm.API`) with the `Balsm.Supervisor` library loaded; FR-002 is satisfied for the single OS service (`balsm-api.service` / `BalsmApi` / `com.balsm.api.plist`). All admin endpoints introduced this phase live under `/api/v1/admin/*` so they inherit `AdminAuthMiddleware` cookie auth automatically. Public endpoints (`/api/v1/health`, `/api/v1/server-info`) live outside the `/admin` prefix and bypass cookie auth. The empty `Modules/Entity` Domain + Application + Api directories are filled in-place; the empty `Modules/Identity` Domain + Application are filled with a `Guid`-keyed `AdminUserMirror` that mirrors the file-backed admin credentials for audit-join purposes only.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Linux drops `.AppImage` (Constitution §VIII) | FR-002 mandates systemd registration; the existing repo already ships `balsm-api.service` + `balsm-supervisor.service` for `.deb`; AppImage is a portable image that cannot register a system service | Shipping AppImage would either no-op service registration (violates FR-002) or duplicate the install flow with two parallel paths — no end-user benefit at this phase |
| macOS uses `.pkg` (Constitution §VIII says `.dmg`) | The existing `packaging/macos/build-pkg.sh` produces a `.pkg` that runs `pkgbuild`-style postinstall scripts to load both LaunchDaemons — only `.pkg` can register `launchd` plists at install time; `.dmg` is a disk-image wrapper, not an installer | Switching to a pure `.dmg` (drag-to-install) would force the operator to manually run a shell script to `launchctl bootstrap` the daemons, breaking FR-002's "without user intervention". The current convention is to ship the `.pkg` inside a `.dmg` for the user-facing distribution image; spec wording was updated to match |

Admin UI is React (`admin-ui/`) — not a deviation, scope of "four Flutter apps" excludes the server-resident admin SPA.

## Implementation Status (2026-10-17)

Audited against `Balsm-API-DotNet` branch `feature/phase-01/mvp`. Task-level evidence is in
[tasks.md](./tasks.md); FR/SC status and the open security list are in
[spec.md §Implementation Status](./spec.md#implementation-status-2026-10-17).

### Delivered as planned (high level)

- Single-process Standalone host, with Supervisor in-process and the admin portal behind `AdminPortal:Enabled`.
- `ReadinessGate` + `MigrationRunner` + `MigrationGateMiddleware`.
- WAL PRAGMAs (`src/Balsm.Infrastructure/Configuration/SqlitePragmaInterceptor.cs`).
- Argon2id hashing with lazy PBKDF2 upgrade.
- Recovery-code endpoints; HTTP 423 lockout response.
- Workspace / EntityRoot / Branch / EntityType aggregates, repositories, migrations and controllers.
- mDNS instance naming, TXT records and re-broadcast on IP change.
- Online backup, scheduler, restore orchestrator (partial), audit retention job (partial).
- Backups / Audit / Mode / Logs admin pages; wizard with locale and recovery-code steps.

### Changed (code deliberately differs from this plan)

- *Changed 2026-10-17*: the admin SPA is served at the host root (`https://<host>:5051/`), not at `/admin` (see the Summary note and spec FR-003).
- *Changed 2026-10-17*: `MigrationRunner` aborts startup on a failed migration or an unreachable database, instead of staying up returning 503. This still meets FR-010's "refuse to serve" (see the comments in `src/Balsm.Infrastructure/Lifecycle/MigrationRunner.cs`).
- *Changed 2026-10-17*: `MigrationGateMiddleware` also passes the `/openapi` and `/scalar` metadata routes during cold boot, because they need no database.
- *Changed 2026-10-17*: mode switching is `GET/PUT /api/v1/admin/mode` (`AdminModeController`, `1fab8b2`), and entities/branches gained reactivate endpoints. Both already appear in `contracts/http-admin-api.yaml`.
- *Changed 2026-10-17*: the `AdminPortal:Enabled` kill switch (`d932550`, 2026-07-22) removes the whole Supervisor/admin surface from cloud runs. This is an addition.
- *Changed 2026-10-17*: wire JSON is snake_case (`8868f88`, 2026-07-18). The SPA was not updated in lockstep, so this is an open regression (see spec).

### Not delivered / drifted (still open; plan text above is the target)

- **Operations naming**: the code ships `Balsm.Infrastructure/Platform/` with `PlatformDbContext`, schema `platform`, and `LockoutRecord` inside it. The `Operations`/`ops` naming and the Identity-owned `LockoutRecord` in this plan are still the target.
- **`Localization/`** and **`Supervisor/Tray/`** namespaces do not exist. **`ITunnelProvider`** / **`NullTunnelProvider`** do not exist: `TunnelController` depends on `CloudflareTunnelService` directly.
- **i18n**: `react-i18next`/`i18next` are installed but unused. Strings are inline EN/AR literals. Either adopt the bundles (T066–T070) or amend the plan; no decision is recorded.
- **Entity SPA** (`EntityManagementPage`, `EntityCard`, `BranchListCard`) was deleted in `e9d8a7a` (2026-06-06) with no rationale; `admin-ui/src/api.ts` entity clients point at non-existent routes.
- **CLI**: only `status` / `version` / `logs`. Backup, restore, verify, admin reset, mode and audit export are missing.
- **Security constraints in §Technical Context that the code does not meet yet**:
  - HTTP `:5050` → 307-only, plus HSTS
  - Cookie `Secure` + `X-Balsm-Csrf`
  - Forwarded-header client IP in Public mode
  - Backup encryption at rest + 0700 directory
  - Credential-file ACL / atomic write
  - Serilog auth-path redaction test

  These constraints stand as written.
- **Session idle timeout**: `AdminSessionService` uses a fixed 8 h, not `ServerConfig.session_idle_minutes` (default 30).
- **Tests**: no Vitest/Playwright suite (`admin-ui/tests/` absent). No backup/restore/audit or recovery-code integration tests. Entity tests are handler-level on real SQLite (`tests/Balsm.API.Tests/Entity/`), not `WebApplicationFactory`.
