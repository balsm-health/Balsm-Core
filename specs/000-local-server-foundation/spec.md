# Feature Specification: Local Server Foundation (Phase 0)

**Feature Branch**: `000-local-server-foundation`  
**Created**: 2026-05-29  
**Status**: Partially implemented (audited 2026-10-17): 8 of 24 FRs done, 16 partial, 0 not started. See [Implementation Status](#implementation-status-2026-10-17)  
**Phase**: P000 — Foundation Gate (blocks all .NET phases P001–P021)

---

## Clarifications

### Session 2026-05-30

- Q: Admin password recovery path when single admin is locked out? → A: CLI `balsm admin reset-password` as primary recovery + one-time offline recovery code generated during first-run wizard as secondary fallback.
- Q: Automated backup schedule and retention policy? → A: Configurable interval (default daily at 02:00 local) and configurable retention count (default 30); both admin-editable from admin panel.
- Q: Database restore behavior and surface? → A: Restore available from both admin panel and CLI; during restore the server refuses all non-health API requests (per FR-010 pattern) and automatically restarts on completion.
- Q: Audit log retention and storage? → A: Append-only SQLite table with configurable retention (default 2 years); on prune, expired rows MUST be auto-exported to a dated JSONL archive in the backup directory before deletion.
- Q: Backup file destination? → A: Local filesystem path only (configurable). Remote replication / cloud sync is out of scope for Phase 0 and remains an OS-level admin responsibility.

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — First-Run Server Installation & Setup (Priority: P1)

A pharmacy IT admin (or technically capable owner) installs the Balsm server on their
Windows, macOS, or Linux machine. After running the installer, a guided first-run wizard
in the admin panel walks them through creating an admin account and confirming the workspace
name. When they finish, the server is live, HTTPS is active, and the admin panel is reachable.

**Why this priority**: Nothing else works without a running server. This is the literal starting
point for every downstream pharmacy workflow.

**Independent Test**: Install the package on a fresh OS, open a browser to the local admin URL,
complete the first-run wizard, and confirm the dashboard loads with no errors.

**Acceptance Scenarios**:

1. **Given** a clean Windows/macOS/Linux machine with no Balsm software, **When** the user runs
   the OS-native installer package, **Then** the server process starts automatically, is registered
   as a system service (auto-start on boot), and the admin panel URL is displayed in the installer
   completion dialog AND surfaced via the OS system tray / menu bar icon (and `balsm status` CLI).

2. **Given** the server is freshly installed, **When** the admin visits the admin panel for the
   first time, **Then** a first-run setup wizard is presented requiring admin account creation and
   workspace name confirmation before any other screen is accessible; on completion the wizard
   MUST display a one-time recovery code (per FR-018a) with explicit instructions to store it
   offline before the admin can leave the wizard.

3. **Given** the first-run wizard has been completed, **When** the admin logs into the admin panel,
   **Then** the dashboard shows server status (running / uptime / version), the workspace name, and
   navigation to all management areas.

4. **Given** the server is already running, **When** the OS restarts, **Then** the server resumes
   automatically without any manual intervention.

---

### User Story 2 — Workspace, Entity & Branch Management (Priority: P2)

The admin uses the admin panel to configure the pharmacy's organisational structure: the workspace
(one per server), its main entity (the pharmacy), and any branches (physical locations). Staff
applications use this structure to know which pharmacy and branch they are working in.

**Why this priority**: The workspace/entity/branch hierarchy is the organisational foundation that
all later modules (Inventory, POS, Prescriptions) anchor their data to.

**Independent Test**: Through the admin panel, create a workspace, add an entity with two branches,
edit one branch's address, then deactivate the other branch. Verify the changes persist across a
server restart.

**Acceptance Scenarios**:

1. **Given** a configured server, **When** the admin attempts to create a second workspace,
   **Then** the system rejects the request and explains that only one workspace is allowed per
   server installation.

2. **Given** the single workspace exists, **When** the admin creates an entity with a name, type
   (pharmacy / clinic / hospital), and at least one branch, **Then** the entity and branch appear
   in the entity list with all provided details.

3. **Given** an entity with branches exists, **When** the admin deactivates a branch, **Then** the
   branch is marked inactive and no longer appears in active selections, but its history is preserved
   (soft-delete, not hard-delete).

4. **Given** entity data exists, **When** the admin edits an entity's name or branch details,
   **Then** changes are saved immediately and reflected everywhere the entity is displayed.

---

### User Story 3 — Local Network Discovery (Priority: P3)

A pharmacist on the same local network opens a client application (mobile or desktop). The app
automatically finds the Balsm server without the pharmacist having to type any IP address or
hostname. The app shows the discovered server and lets the pharmacist connect with one tap.

**Why this priority**: Manual IP configuration is a support burden and adoption blocker for
non-technical pharmacy staff.

**Independent Test**: Connect a second device to the same LAN, open a client application (or
a browser using the mDNS hostname), and confirm the server is reachable by name without manually
entering the server's IP.

**Acceptance Scenarios**:

1. **Given** the server is running in Network or Public mode, **When** a client device on the same
   LAN scans for Balsm servers, **Then** the server appears by name (mDNS) within 5 seconds.

2. **Given** the server is running in Standalone mode (localhost-only), **When** a remote device
   attempts mDNS discovery, **Then** the server is NOT discoverable from outside the local machine.

3. **Given** the server hostname changes (e.g., device rename), **When** discovery is performed,
   **Then** the updated hostname is broadcast and clients find the server under the new name.

---

### User Story 4 — Database Backup & Recovery (Priority: P4)

The admin triggers a database backup from the admin panel or CLI. A backup file is saved to a
known local folder. If the database is ever lost or corrupted, the admin can restore from that
backup file and the server returns to the last backed-up state.

**Why this priority**: Data safety is non-negotiable — a pharmacy losing its records is a clinical
and regulatory risk.

**Independent Test**: Trigger a backup via admin panel, locate the backup file, delete the live
database, run the restore command, restart the server, and confirm all prior data is intact.

**Acceptance Scenarios**:

1. **Given** the server is running, **When** the admin clicks "Backup Now" in the admin panel or
   runs the CLI backup command, **Then** a timestamped backup file is created in the designated
   backup directory within 30 seconds.

2. **Given** a backup file exists and the database is empty or corrupt, **When** the admin runs the
   restore command (CLI) or selects the backup in the admin panel and confirms, **Then** the server
   refuses non-health requests during restore, all data from the backup is restored, and the server
   automatically resumes full operation without an OS-level service restart.

3. **Given** multiple backup files exist, **When** the admin views the backup list, **Then** files
   are listed in reverse chronological order with file size and creation timestamp.

---

### Edge Cases

- What happens if the server port is already in use on first launch?
  → Server MUST report the conflict clearly and suggest an alternative port; it MUST NOT silently
  fail or crash.
- What happens when the database file is locked by another process during backup?
  → Backup operation MUST use SQLite's online backup API (no file copy while locked); it MUST
  complete successfully or fail with a clear user-facing error.
- What happens if mDNS is blocked by a firewall on the host machine?
  → Server continues to operate; mDNS failure is logged as a warning, not a fatal error.
- What happens if the server is force-killed during a migration?
  → On next start, the server MUST detect incomplete migrations and re-run or roll back cleanly;
  it MUST NOT serve requests until the database is in a consistent state.
- What happens when two Balsm servers are on the same LAN?
  → Each broadcasts its own mDNS service with a unique instance name derived from workspace name +
  server ID; clients discover both and present them as separate choices.

---

## Requirements *(mandatory)*

### Routing Conventions

All API endpoints defined in this spec follow the conventions documented in [`architecture/routing-best-practices.md`](../architecture/routing-best-practices.md):
- Response envelope format with `data`/`error` + `meta` (requestId, timestamp)
- Error codes follow the `{DOMAIN}_{ERROR_TYPE}` naming pattern
- HTTP status codes per the quick-reference table (200, 201, 400, 401, 403, 404, 409, 412, 422, 429, 503)
- Query parameters use the standard names (`page`, `pageSize`, `sort`, `fields`)
- All mutation endpoints (`POST`, `PATCH`) on payment/checkout paths require `Idempotency-Key`
- All responses include `X-Request-ID` for request tracing
- Deprecation uses `Deprecation: true` + `Sunset` headers with 12-month migration window

**API subdomains**: The local server corresponds to `local.balsm.health` (`https://local.balsm.health/v1/...`) for network-accessible deployments. The cloud API subdomain `api.balsm.health` is reserved for future SaaS-hosted Balsm services. All endpoint paths (`/api/v1/...`) relative to localhost (`https://localhost:5061/api/v1/...`) are the development binding; production and LAN deployments use the `local.balsm.health` subdomain. See [`architecture/api-routing-strategy.md`](../architecture/api-routing-strategy.md) and [`architecture/subdomain-route-mapping.md`](../architecture/subdomain-route-mapping.md) for the full mapping.

### Functional Requirements

- **FR-001**: System MUST install as a self-contained package on Windows (`.msi`), macOS (`.pkg`,
  packaged from a `.dmg` distribution image), and Linux (`.deb`) without requiring any separate
  runtime installation by the user. Packages MUST integrate with the host service manager (see
  FR-002); installer formats that cannot register a system service are out of scope for this phase.

- **FR-002**: Server process MUST register as a system service (Windows Service on Windows,
  `launchd` LaunchDaemon on macOS, `systemd` unit on Linux) and auto-start on OS boot without
  user intervention.

- **FR-003**: Admin panel MUST be served at a well-known local URL on a configurable port.
  Default binding is HTTP `:5060` and HTTPS `:5061` (matching the existing
  `Balsm-API-DotNet` Kestrel configuration), with the admin panel exposed at
  `https://localhost:5061/admin` using a locally-issued self-signed certificate after
  installation. Server MUST NOT bind to privileged ports (<1024) by default.
  *Changed 2026-12-06 (Balsm-API-DotNet#42): Standalone's defaults moved from 5050/5051 to
  5060/5061 before first release, so a Cloud-mode API (5050, what the apps use in development)
  and a Standalone one can run on the same machine.*
  *Changed 2026-10-17 (code since `19f371c`, 2026-06-06; see `Balsm-API-DotNet/src/Balsm.API/Program.cs`
  comments): the admin SPA is served at the host root (`https://localhost:5061/`, `https://balsm.local/`),
  not under `/admin`, and the API is also reachable at `api.<host>` (e.g. `api.balsm.local`). Deep
  links such as `/admin/setup` still resolve through the SPA fallback. The port defaults and the
  no-privileged-port rule are unchanged.*

- **FR-004**: On first launch (no admin account present), the server MUST redirect all admin panel
  UI requests to a first-run wizard; the wizard MUST be the only accessible UI until completed.
  Operational endpoints `GET /api/v1/health` and `GET /api/v1/server-info` (FR-009) MUST remain
  accessible during the pre-setup state to allow monitoring and installer verification.

- **FR-005**: System MUST enforce a hard limit of one workspace per server installation; attempts
  to create a second workspace MUST be rejected with an explanatory error.

- **FR-006**: Workspace MUST expose full CRUD operations for entities of a configurable type
  (initial seeded values: pharmacy, clinic, hospital; the type list MUST be extensible without
  schema changes), including soft-delete (deactivation); hard deletion is forbidden.

- **FR-007**: Each entity MUST support one or more branches with name, address, phone, and
  active/inactive status; branches MUST also support soft-delete only.

- **FR-008**: Server MUST broadcast its presence via mDNS on the local network when operating in
  Network or Public mode; the broadcast MUST be observable by a same-LAN client within 5 seconds
  of the server reaching ready state. mDNS MUST be suppressed in Standalone mode.

- **FR-009**: Server MUST expose `GET /api/v1/health` and `GET /api/v1/server-info` endpoints
  returning the server's version, uptime, workspace name, operating mode, and TLS certificate
  fingerprint.

- **FR-010**: Server MUST apply all pending database schema migrations automatically on startup;
  `EnsureCreated` MUST NOT be used in any production code path. Server MUST refuse to accept
  any non-health API requests while migrations are pending, in progress, or in a failed state.

- **FR-010a**: If the server is terminated mid-migration, on next start it MUST detect the
  incomplete migration via a transaction journal or migration-state table, attempt to resume or
  roll back to the last consistent schema version, and MUST NOT serve non-health requests until
  the database reaches a known-good state.

- **FR-011**: Admin MUST be able to trigger a full database backup via the admin panel and via a
  CLI command using SQLite's online backup API (never a raw file copy of a live database);
  backup MUST complete within 30 seconds for databases up to 1 GB on minimum-spec hardware.
  Backup files MUST be written to a configurable local filesystem directory (default
  `<install-dir>/backups/`). Remote replication, cloud storage targets, and off-site sync are
  out of scope for Phase 0; admins MAY use OS-level tooling (rsync, file-sync agents) against
  the backup directory.

- **FR-011a** (scheduled backups + retention): Server MUST run an automatic full backup on a
  configurable interval, defaulting to daily at 02:00 server-local time. Both the schedule
  (cron-style expression or simple interval selector) and the retention count MUST be editable
  from the admin panel. Retention defaults to the most recent 30 successful backup files; older
  files MUST be deleted automatically after a new successful backup brings the count above the
  configured retention. A scheduled backup failure (disk full, permission error, etc.) MUST be
  surfaced in the admin dashboard, written to the audit log (FR-016), and MUST NOT cause
  retention pruning to delete the most recent known-good backup.

- **FR-011b** (restore): Admin MUST be able to restore from a backup file via both the admin panel
  (selecting a file from the backup list) and the CLI (`balsm db restore <path>`). Both surfaces
  MUST require an explicit confirmation step. While a restore is in progress the server MUST
  refuse all non-health/non-server-info requests with HTTP 503, mirroring the migration-pending
  behavior in FR-010. On successful completion the server MUST restart its application-level
  state automatically (no OS-level service restart required) and emit an audit log entry
  (FR-016) including the backup file fingerprint and the admin actor. A failed restore MUST
  leave the previous database untouched (atomic swap) and surface the failure on the dashboard.

- **FR-012**: Server MUST start and be ready to accept connections within 10 seconds on a machine
  meeting minimum hardware specifications.

- **FR-013**: Server MUST support three operating modes — Standalone (localhost-only), Network
  (LAN-accessible), and Public (internet-exposed via an outbound reverse tunnel provider; specific
  provider selection is a planning-phase decision). Mode MUST be configurable from the admin panel.
  Mode changes MAY trigger an automatic in-process restart orchestrated by the host's service
  manager (Windows Service / launchd / systemd), but MUST NOT require the operator to manually
  restart the OS service, log in to a shell, or re-run installation; the restart MUST complete
  within 10 seconds and the admin panel MUST reload without the admin re-authenticating.

- **FR-014**: A status indicator (system tray icon or CLI `status` command) MUST allow the admin
  to see whether the server is running and open the admin panel from the OS taskbar or terminal.

- **FR-015**: Deletion operations on all domain tables MUST be implemented as soft-delete
  (marking a row inactive); hard `DELETE` is forbidden in production code paths.

- **FR-016**: Every create, update, soft-delete, mode change, backup, restore, recovery, and
  authentication-state-change operation MUST emit a structured audit log entry containing actor
  (admin user id or `system`), action verb, target entity type and id, timestamp (UTC, ISO 8601),
  originating module, and source IP / interface. Entries MUST be stored in an append-only SQLite
  table — no UPDATE or DELETE statements are permitted by application code outside the retention
  pruning job defined in FR-016a.

- **FR-016a** (audit retention + export): Audit log retention MUST be configurable from the
  admin panel; default is 2 years. A daily prune job MUST identify rows older than the retention
  threshold, export them to a dated JSONL archive file (e.g.,
  `audit-YYYYMM.jsonl`) in the configured backup directory, verify the archive is written and
  fsync-flushed, and only then delete the pruned rows from the table. Archive files MUST follow
  the same retention semantics as backup files for storage planning but are NEVER auto-deleted
  by this job.

- **FR-017** (security baseline): TLS MUST be 1.2 minimum with modern cipher suites only; admin
  passwords MUST be hashed with a memory-hard algorithm (Argon2id or equivalent); the first-run
  wizard and admin login endpoints MUST rate-limit failed attempts (lockout or exponential backoff
  after 5 consecutive failures from the same source); admin sessions MUST expire after a
  configurable idle period (default 30 minutes).

- **FR-018**: Exactly one admin user MAY exist during Phase 0; the API MUST reject attempts to
  create a second admin until a future phase introduces multi-admin support.

- **FR-018a** (admin recovery): System MUST provide two independent recovery paths for a
  locked-out or password-lost admin: (1) a CLI command `balsm admin reset-password` runnable by a
  user with local OS administrator / root privileges on the host machine, which sets a new
  password and clears any active lockout; and (2) a one-time recovery code generated during the
  first-run wizard, displayed to the admin exactly once, stored only as a salted hash, and usable
  through the admin panel to reset the password. Successful use of either path MUST invalidate
  all existing admin sessions and emit an audit log entry (FR-016). Using the recovery code MUST
  immediately retire it and prompt generation of a fresh code on next login.

- **FR-019** (localization): Admin panel UI MUST support English and Arabic, with right-to-left
  layout for Arabic; locale MUST be selectable in the first-run wizard and persisted per admin user.

### Certification Compliance

| Standard     | Applies? | Obligation |
|--------------|----------|------------|
| HL7 FHIR R4  | No       | No clinical resources exposed at this phase |
| LOINC        | No       | No lab or observation data |
| SNOMED CT    | No       | No clinical findings or diagnoses |
| ICD-10       | No       | No diagnosis codes |
| RxNorm       | No       | No medication data |
| DPG Standard | Yes      | Admin account and workspace entity data constitute personal data; data MUST be exportable on request |
| Egypt PDPL   | Yes      | Admin credentials and entity contact details are personal data; consent and data minimisation principles apply |

**New compliance obligations this feature introduces**: Admin user account (name, email, password
hash) and entity contact details (pharmacy name, address, phone) are personal data subject to
Egypt PDPL Law 151/2020. No PHI is collected at this phase.

### Key Entities

- **Server Instance**: Represents the installed server process. Attributes: version, mode
  (Standalone / Network / Public), port, TLS certificate fingerprint, uptime. Certificate
  fingerprint is exposed via `/api/v1/server-info` (FR-009) for client trust pinning.
- **Workspace**: The single logical container for all pharmacy operations on this server.
  Attributes: name, created-at, status. One-to-one with Server Instance.
- **Entity**: A registered health facility (pharmacy, clinic, hospital). Attributes: name, type,
  registration number (optional), active/inactive. Belongs to Workspace.
- **Branch**: A physical operating location of an Entity. Attributes: name, address, phone,
  active/inactive. Belongs to Entity; Entity has 1–N Branches.
- **Admin User**: The system administrator. Attributes: email, hashed password (Argon2id per
  FR-017), display name, role, preferred locale (en / ar per FR-019). Created during first-run
  wizard; FR-018 enforces a single admin in Phase 0.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Server installs successfully on all three operating systems (Windows, macOS, Linux)
  in under 10 minutes on standard consumer hardware, with zero manual dependency installation steps.

- **SC-002**: Server is fully operational (accepting connections, migrations applied, admin panel
  reachable) within 10 seconds of OS boot completion on minimum-spec hardware.

- **SC-003**: A first-time admin user with no prior Balsm experience completes the first-run setup
  wizard and creates the first entity with one branch in under 5 minutes.

- **SC-004**: All client applications on the same local network discover the server automatically
  via mDNS within 5 seconds — zero manual IP configuration required.

- **SC-005**: Admin initiates and receives a complete database backup file within 30 seconds for
  databases up to 1 GB via admin panel or CLI; the backup file can be used to fully restore the
  server to that state.

- **SC-006**: Database sustains 50 concurrent read connections issuing a steady read workload
  (≥10 requests/second/connection) for at least 60 seconds with zero timeouts, zero connection
  errors, and p95 read latency under 100 ms on minimum-spec hardware.

- **SC-007**: All database schema changes are applied automatically on server startup with no
  manual steps; the server refuses to serve requests if migrations are incomplete.

- **SC-008**: Zero hard-deletions occur in any domain database table — all deactivation operations
  use soft-delete (FR-015); audit log entries (FR-016) are present for 100% of create / update /
  soft-delete / mode-change / backup / restore operations sampled in acceptance testing.

---

## Assumptions

- The server is installed on a pharmacy-owned machine (Windows 10+, macOS 12+, or Ubuntu 20.04+
  LTS equivalent); server-grade hardware is not required.
- Minimum hardware specification: 4 GB RAM, dual-core CPU, 20 GB free disk space.
- The installing user has local administrator / root privileges on the target machine.
- The pharmacy has a local area network (router + switch) connecting workstations and mobile
  devices; internet connectivity is not required for core server operation.
- The server operates in Standalone mode by default; Network/Public modes are opt-in.
- No PHI or clinical records are stored at this phase — the data managed is organisational
  (workspace, entities, branches) and administrative (admin user account).
- The mDNS service name format is `balsm-<workspace-slug>._balsm._tcp.local` once the first-run
  wizard sets the workspace slug. Prior to first-run completion, the server broadcasts a
  pre-setup instance name `balsm-setup-<short-server-id>._balsm._tcp.local` so initial clients
  can discover the server and reach its first-run wizard.
- The admin panel is the primary management interface; a CLI is a secondary interface for
  scripting and recovery scenarios (e.g., backup/restore).

---

## Implementation Status (2026-10-17)

Audited against `Balsm-API-DotNet` branch `feature/phase-01/mvp`. Code paths are relative to the
`Balsm-API-DotNet/` repo root. Task-level evidence is in [tasks.md](./tasks.md): 89 / 173 tasks done.
The requirements text above is unchanged except for the dated FR-003 note. Where the code falls
short of a requirement, the gap is listed here as open work, and no security requirement has been
relaxed to match the code.

**Summary**: 8 FRs done, 16 partial, 0 not started (24 FRs including the lettered sub-requirements).
SC: 1 met, 6 partial or unverified, 1 not met.

### Functional requirements

| FR | Status | Evidence / gap |
|----|--------|----------------|
| FR-001 | Partial | Self-contained single-file publish: `scripts/publish-standalone.sh`, `scripts/publish-all.sh`. macOS `.pkg`: `packaging/macos/build-pkg.sh`. Linux `.deb`: `packaging/linux/build-deb.sh`. **No Windows `.msi`**: Windows ships PowerShell installers (`packaging/windows/install*.ps1`). SC-001 not measured. |
| FR-002 | Done | `UseWindowsService()` + `UseSystemd()` in `src/Balsm.API/Program.cs`. Windows: `sc.exe create … start= auto`. macOS: `packaging/macos/com.balsm.api.plist` (RunAtLoad/KeepAlive). Linux: `packaging/linux/balsm-api.service` + `systemctl enable` in `debian/postinst`. |
| FR-003 | Partial | Kestrel binds HTTP `:5060` + HTTPS `port+1` with a self-signed cert (`src/Balsm.Supervisor/Security/CertificateService.cs`); dev defaults are 5060/5061 in `src/Balsm.API/appsettings.json`. **The packaged installers write `:5000`** (HTTPS 5001) in `packaging/linux/debian/postinst`, `packaging/macos/scripts/postinstall` and `packaging/windows/install*.ps1`. The admin SPA is at the host root (see the *Changed 2026-10-17* note on FR-003). |
| FR-004 | Done | The SPA shows only the wizard until setup completes (`admin-ui/src/App.tsx`). `src/Balsm.Supervisor/Middleware/AdminAuthMiddleware.cs` returns 403 "Setup required" on every `/api/v1/admin/*` route until then. `/api/v1/health` and `/api/v1/server-info` bypass every gate. |
| FR-005 | Done | `CreateWorkspaceCommandHandler` returns `Workspace.AlreadyExists` (409); the DB enforces it with the `SingletonKey` unique index in `WorkspaceConfiguration.cs`. Covered by `tests/Balsm.API.Tests/Entity/WorkspaceHandlerTests.cs`. |
| FR-006 | Partial | Entity CRUD + deactivate/reactivate (soft-delete) live in `src/Modules/Entity/`. Entity types are a seeded table (no schema change needed to extend), but `EntityTypesController` exposes **GET only**, so there is no API to add a type. The SPA has no entity screens: they were deleted in `e9d8a7a`, and `admin-ui/src/api.ts` entity clients target non-existent `/api/v1/entities` routes. |
| FR-007 | Done | `Branch` aggregate (name, address, city, governorate, phone; soft-delete) and `BranchesController` (DELETE returns 405). Phone format is not validated. |
| FR-008 | Partial | `src/Balsm.Supervisor/Services/MdnsService.cs` advertises the pre-setup/post-setup instance names with the full TXT set, and re-broadcasts on IP change. **Drift**: the service type is `_http._tcp` on port 5060, not the contract's `_balsm._tcp` on HTTPS 5061. **Not suppressed in local (Standalone) mode**: only `Supervisor:EnableMdns` gates it. The 5 s visibility target was never measured. |
| FR-009 | Partial | `HealthController` returns version/uptime/ready. `ServerInfoController` returns version, workspace_name, certificate_sha256 and uptime, but `mode` comes from `DeploymentMode` (`Standalone`), not the operating mode (local/network/public). |
| FR-010 | Done | `src/Balsm.Infrastructure/Lifecycle/MigrationRunner.cs` migrates every registered `DbContext` behind `ReadinessGate` + `MigrationGateMiddleware` (503). No `EnsureCreated` anywhere in `src/`. On a failed migration the process aborts startup instead of staying up returning 503, which still meets "refuse to serve" (behavior chosen in the `MigrationRunner` comments). |
| FR-010a | Partial | `MigrationRecoveryService` only stamps orphaned `MigrationStateRecord` rows, and nothing writes those rows. Recovery in practice relies on EF Core's transactional migrations. |
| FR-011 | Partial | `SqliteOnlineBackupService` (online backup API + SHA-256) behind `POST /api/v1/admin/backups` and the Backups page. **No CLI** (`balsm backup` is unhandled in `src/Balsm.Supervisor/Cli/CliRouter.cs`). The 30 s / 1 GB target was never measured. |
| FR-011a | Partial | `BackupScheduler` (NCrontab, `backup_cron` / `backup_retention`, editable via `PUT /backups/schedule`). **Retention only soft-deletes rows; files stay on disk.** The cron is evaluated in UTC, not server-local time. Failures are only logged: no dashboard surfacing, no audit entry. |
| FR-011b | Partial | Panel restore with the `RESTORE` confirmation; `RestoreOrchestrator` checks SHA-256 and runs `integrity_check` + `foreign_key_check`, then calls `File.Replace` with a `.rollback` copy. **Missing**: CLI `balsm db restore`; the audit entry; application-state restart (the gate stays closed and the server keeps returning 503 until an external restart that nothing triggers); preserving audit rows newer than the backup; handling WAL/SHM side files. |
| FR-012 | Partial | `src/Balsm.Infrastructure/Lifecycle/StartupTimingObserver.cs` warns past the 10 s budget; a dev cold start measured about 0.8 s (`84dfcd9`). Not measured on minimum-spec hardware. |
| FR-013 | Partial | `PUT /api/v1/admin/mode` (`ModeController`) → `ServerStatusService.SwitchModeAsync` rewrites config, audits `ModeChanged` and calls `StopApplication()`. The Public mode tunnel is `CloudflareTunnelService` + `tunnel-registry/`. Code calls the modes `local/network/public`. **Gaps**: no step-up re-auth for Public; the systemd unit (`Restart=on-failure`) and the Windows `sc.exe failure` actions do not restart a clean exit, so the automatic restart probably works only on macOS (`KeepAlive`). |
| FR-014 | Partial | `balsm status` CLI (`src/Balsm.Supervisor/Cli/StatusCommand.cs`). **No tray / menu-bar icon** (`Supervisor/Tray/` does not exist). |
| FR-015 | Done | Global `IsDeleted` filter in `BaseDbContext`. No `Remove`/`ExecuteDelete` in the Entity/Identity modules. Branch DELETE returns 405; entities deactivate via POST. |
| FR-016 | Partial (mostly missing) | The `AuditLogs` table, `IAuditLogWriter` and `AuditContext` exist, but only the mode change writes a row. `AuditSaveChangesInterceptor` is attached only to `PlatformDbContext` and runs after EF has accepted the changes, so entity CRUD is probably not audited. Auth, backup, restore and recovery events are not audited. `Actor` is never populated for admin requests. Append-only is not enforced (no triggers). On SQLite, the `Sequence` column has no value generator, so inserts may fail (unverified). |
| FR-016a | Partial | `AuditRetentionJob` + `AuditExportSink` (JSONL, fsync, SHA-256, `AuditArchive` row). It **soft-deletes (UPDATEs) rows** instead of deleting them, hard-codes the `backups/` path, and probably fails computing the SHA-256 while the `FileShare.None` writer is still open (unverified). The retention setting is editable (`PUT /audit/retention`). |
| FR-017 | Partial | Done: Argon2id hashing with lazy PBKDF2 upgrade (`src/Balsm.Supervisor/Auth/`); 5-failure / 15-min account lockout persisted in the credential file; HTTP 423. **Open**: the session idle timeout is a hard-coded **8 h**, not a configurable 30 min (`AdminSessionService.cs`); rate limiting is in-memory and covers `/auth/login` only, not setup or recovery; TLS 1.2+ is not pinned explicitly (OS defaults). |
| FR-018 | Done | A single file-backed credential; `SetupAsync` and `POST /auth/setup` reject a second setup, and no endpoint creates an admin. The DB-level mirror cap (T058) is ineffective, but nothing depends on it. |
| FR-018a | Partial | Recovery code generated at the end of the wizard, shown once, consumed via `POST /auth/recovery/use`, and all sessions invalidated afterwards. **Open**: the code is stored as an **unsalted SHA-256** (the requirement says salted hash); no email binding; **lockout is not cleared**; no audit entry; no fresh-code prompt on next login; **CLI `balsm admin reset-password` is missing**. |
| FR-019 | Done | EN/AR with RTL (`document.documentElement.dir` in `admin-ui/src/App.tsx`), a locale step in the wizard, and the locale persisted per admin (`AdminCredentials.Locale`, `PUT /auth/me/locale`). Strings are inline EN/AR literals, not the i18next bundles in the plan (T066–T070). |

### Success criteria

| SC | Status | Evidence / gap |
|----|--------|----------------|
| SC-001 | Not verified | No recorded install runs (T164). The Windows path is not an `.msi`. |
| SC-002 | Partial | Startup timing observer exists; the only measurement is a dev cold start of about 0.8 s. |
| SC-003 | Not verified | The entity/branch UI is missing, so the "first entity with one branch" path cannot be done in the panel. |
| SC-004 | Partial | mDNS broadcasts work, but the service type differs from the contract and timing was never measured. |
| SC-005 | Partial | Backup works; restore is incomplete (FR-011b); no timing data. |
| SC-006 | Partial | `tests/Balsm.API.Tests/Entity/SqliteConcurrentReadTests.cs` checks 50 concurrent WAL readers once each. That is not the 60 s, ≥10 rps per connection, p95 < 100 ms workload. |
| SC-007 | Met | `MigrationRunner` + `MigrationGateMiddleware` (FR-010). |
| SC-008 | Not met | Soft-delete holds, but audit coverage is far from 100% (FR-016). |

### Open security items (none waived)

1. **Setup hijack**: no non-loopback `setup_token` gate on `POST /api/v1/admin/auth/setup` (T055/T055a). In Network mode, any LAN host can claim a fresh server.
2. **Cleartext HTTP**: in Standalone the `:5060` listener serves the full admin API; no HTTPS redirect, no HSTS (T038a). The session cookie is `Secure` only on HTTPS requests (T038b).
3. **No CSRF header defense** (`X-Balsm-Csrf`) in `AdminAuthMiddleware` or the SPA (T038b, T075).
4. **Local CLI token bypass is too broad**: `src/Balsm.Supervisor/Middleware/LocalOsTrustMiddleware.cs` grants full admin access (restore and mode included) for any loopback request carrying the token. The comparison is not constant-time, there is no route allowlist, tunnel-forwarded requests are not rejected, and the token never rotates (T155/T156).
5. **Public mode**: no client-IP handling via forwarded headers (T038c); no step-up re-auth on switching to Public (T126); `server-info` does not redact in Public mode (T036).
6. **Recovery code**: unsalted hash, no email binding, lockout not cleared, not audited (T046/T047). CLI reset path is missing (T076).
7. **Session idle timeout**: 8 h hard-coded instead of a configurable 30 min (FR-017).
8. **Backups and audit archives are plaintext**: no AES-256-GCM at rest, and the backup directory is not 0700 (T127/T129).
9. **Audit log is not append-only, and most events are missing** (FR-016, T028/T028a).
10. **Credential file**: no atomic write, no Windows ACL, no startup permission check (T043a).

### Other notable gaps / drift

- **Likely SPA/API JSON casing regression**: `8868f88` (2026-07-18) switched the API to snake_case request/response JSON, and its commit message asks for the SPA to be checked. The SPA still sends and reads camelCase multi-word fields (`recoveryCode`, `newPassword`, `confirmPhrase`, `retentionYears`, `setupComplete`, `lockoutRemaining`, …), so restore, recovery and setup-status handling probably break. Needs runtime verification.
- **Naming**: the ops store is `src/Balsm.Infrastructure/Platform/` → `PlatformDbContext` (schema `platform`), with `LockoutRecord` inside it (unused). The 2026-07-11 `Operations`/`ops` rename, and moving `LockoutRecord` to Identity, are still open.
- **Entity module DDD gaps**: no FluentValidation validators; domain events are defined but never raised; no `ChangeSlug` / `ChangeWorkspaceSlugCommand`; no paging; no `CreateEntityTypeCommand`.
- **`AdminUserMirror` is never populated**, so `GET /api/v1/admin/users/me` returns 404 (T062).
- **CLI**: only `status`, `version` and `logs` exist (`src/Balsm.Supervisor/Cli/CliRouter.cs`). `docs/backup-and-restore.md` describes the HTTP API as the only management surface. The spec still requires CLI backup, restore and reset; that requirement is not relaxed.
- **Additions beyond the spec** (kept): the `AdminPortal:Enabled` kill switch, which removes the whole admin surface on cloud runs (`d932550`); the `/api/v1/admin/logs` endpoints plus the Logs page; reactivate endpoints for entities and branches (`1fab8b2`, already in the contract).
