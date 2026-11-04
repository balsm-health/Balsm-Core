# Identity & Access — Bounded Context

| | |
|---|---|
| **Plane** | Cross-plane (single identity truth across consumer, provider, platform) |
| **Classification** | Generic — standard auth patterns; buy/lean on Supabase Auth, custom PBAC layer on top |
| **Phases** | P001 (consumer auth + deletion), P004 (cloud-first auth + local fallback), P010 (JWT bridge), P014 (permissions engine) |
| **Repo mapping** | Supabase: `auth.users`, `public.profiles`, `public.deletion_log`; `Balsm-API-DotNet`: `Modules/Identity`, Supervisor admin auth (`FileCredentialStore`); `balsm_app`: `auth`, `sessions`, `account`, `deletion`, `disclosure`, `geofence_block` packages; Balsm Cloud Auth API (P004) |
| **PHI posture** | None. Identity metadata only: username, display_name, bio, avatar, `dob_year`. Phone/email live in `auth.users` for login only. `deletion_log` stores hashed user_id + reason code (2-year retention). |

## Purpose

One source of identity truth for every plane. Supabase issues the JWTs; everything else — the .NET cloud API (P016), the local server (P010, cached public key, offline-capable) — validates them. No auth migration, ever (ADR-03). Wraps workspace membership, device registry, roles → full permissions engine (P014), account deletion lifecycle, geo-fencing (ADR-09), and caregiver/guardianship for family profiles.

## Ubiquitous Language

| Term | Meaning in this context |
|---|---|
| Username | `@handle`, 3–30 chars `[a-z0-9_.]`, globally unique case-insensitive, business data in `public.profiles` (ADR-07) — not a Supabase Auth concern |
| Session | One authenticated device binding, remotely revocable |
| Deletion Request | The 7-day-grace FSM: confirm → logged out + queued → day-7 purge (or cancel via re-login) |
| Workspace Membership | A user's role binding inside a workspace (Owner/Admin/Member; custom roles at P014) |
| Caregiver / Guardianship | The consent relationship allowing one account to manage a dependent's profile |
| Invite Code | One-time 6-char alphanumeric workspace join token, configurable expiry |

## Aggregates

| Aggregate Root | Contents | Key invariants |
|---|---|---|
| `UserAccount` | profile row (username, display_name, bio, avatar, dob_year), reserved-name check | Username from reserved blocklist unregisterable; released back to pool only on final purge |
| `Session` / `Device` | device registry, tokens, last-seen | Revocation immediately blocks API calls (P004 exit criterion) |
| `DeletionRequest` | state (requested → grace → purged / cancelled), reason code, re-auth proof | Re-auth before queue; Apple token revoke on confirm; purge ≤30 days (PDPL); grace = locked out, login = cancel flow only |
| `WorkspaceMembership` | user ↔ workspace, role | One workspace per server (P000) |
| `Role` / `PermissionGroup` | P004: 3 hard-coded roles; P014: custom groups, per-action grants | Permission lookup abstraction swappable (P004) → engine (P014); every endpoint checks permission |
| `Guardianship` | guardian ↔ dependent profile, consent record | Full dependent management (legal guardianship, audit) at P014 |
| `InviteCode`, `GeofencePolicy`, `DisclosureAcceptance` | join codes; ADR-09 Egypt-only signup fence; on-device canonical disclosure acceptance | Brute-force lockout: 5 fails → 15 min |

## Integration Events

**Published:** `UserRegistered`, `SessionRevoked`, `AccountDeletionConfirmed` (→ Personal Health local wipe), `AccountPurged` (→ username release, Supabase row hard-delete), `MembershipGranted`.

**Consumed:** `AccountDataWiped` (Personal Health confirms local wipe).

## Published Language / OHS

- **JWT bridge (ADR-03):** Supabase-signed JWT + published public keys. Validated by local .NET server (P010, cached key — offline after first sync) and .NET cloud (P016). This is the platform's single most important published language.
- Cloud Auth API (P004): `register` / `token` / `refresh` / `logout`; offline registrations queue and sync on reconnect.

## Relationships

| With | Direction | Pattern | Contract |
|---|---|---|---|
| Every context | upstream | OHS/PL | JWT + permission checks |
| Customer Relations | upstream | C-S | Claim matching (phone/email/national ID → `supabase_user_id`) |
| Personal Health | upstream | C-S | Deletion FSM orders local wipe; guardianship gates family-profile access |
| Supabase / Apple / Google sign-in | downstream of external | ACL | Auth SDKs wrapped; `auth.users` is a foreign model — ours is `profiles` + sessions |

## Feature Reference

| Phase | Deliverable |
|---|---|
| P001 | Registration: email/phone + password, Google, Apple; username (@handle, reserved blocklist); multi-device sessions + remote logout |
| P001 | Account deletion: in-app + web entry, re-auth, 7-day grace, Apple token revoke, purge ≤30 days, deletion_log retention, username release |
| P001 | Egypt geo-fence at signup (ADR-09); disclosure acceptances |
| P004 | Balsm Cloud Auth API: register/token/refresh; PostgreSQL registry; growth dashboard |
| P004 | Local fallback auth: cached-credential JWT issuance offline; queued registrations sync on reconnect |
| P004 | Device registry + revocation; invite codes; brute-force lockout (5 → 15 min); 3 hard-coded roles; secure token storage (Keychain/EncryptedSharedPreferences/keyring) |
| P010 | Supabase JWT validation in local .NET server (cached public key, offline-capable); no re-registration at clinics |
| P014 | Full permissions engine: custom roles, per-action grants at every endpoint, group templates (Receptionist, Nurse, Pharmacist, Branch Manager, Department Head) |

Modules: .NET `Account`, `Auth`, `Sessions`, `Deletion`, `Disclosure`, `Geofence`, `Identity`; Flutter `auth`, `sessions`, `account`, `deletion`, `disclosure`, `geofence_block` (planned); Supabase `auth.users`, `public.profiles`, `public.deletion_log`.

## Boundary Notes

- Dual-mode auth (P004): cloud-first, local JWT fallback with cached credentials — one context, two deployments; queued offline registrations reconcile to cloud.
- 100% test coverage constitutional for auth endpoints, both paths.
- Web deletion entry (`balsm.health/account/delete`) is part of this context's surface (Google Play requirement).

## Family linking (P003b — implemented alongside Mother & Child)

Adding a family member who has their own Balsm account: the requester scans
the other person's profile QR, the recipient approves in their own app, and
the two accounts are linked. Domain home: **this context** — the `FamilyLink`
aggregate (the `Caregiver` / `Guardianship` link lifecycle) lives in the API's
Identity module (`IdentityDbContext`, tables `family_link`,
`family_link_consent`, `family_link_card_share`, `family_link_audit`); the app
side is the `family_link` module behind the `family_link` flag (default off).
Design: `Balsm-API-DotNet/docs/architecture/c4/family-link/`.

**Lifecycle:** `pending → linked | declined | cancelled`, `linked → unlinked`.
Rows are never hard-deleted; status carries the history.

**The jti is a request handle, not an identity.** On create the server resolves
the scanned profile-QR `jti` to the owning account once, through the
SharedKernel contract `IProfileQrOwnerResolver` (implemented by EmergencyQr);
unknown, revoked and expired tokens answer one uniform `404`. From then on the
link **binds to the two account ids**, so the recipient rotating or revoking
their QR does not affect it. Names come from Account through
`IAccountDisplayNameReader` (@handle + display name only — never DOB or other
profile fields); the requester sees none of them until the recipient approves.

**Consent both ways:** creating the request records the requester's consent;
approving records the recipient's. Decline, cancel and unlink withdraw them.
Every transition — and every read of a sealed card — writes an audit row
(actor, time, from → to, correlation id). No push channel: the recipient learns
of a request by pulling (app start / resume / Family screen).

**Endpoints** (`/api/v1/family-links`, patient JWT; any non-party gets `404`):

| Route | Who | Does |
|---|---|---|
| `POST /` `{id, jti, relation, public_key?}` | requester | opens a pending link; idempotent on the client id; `409` self-link or an open request/link for the pair; rate-limited per account |
| `GET /incoming`, `GET /outgoing` | recipient / requester | paged lists of links |
| `GET /{id}` | either party | one link (other side's key and account id once linked) |
| `POST /{id}/approve` · `POST /{id}/decline` | recipient | pending → linked / declined |
| `DELETE /{id}` | requester (cancel) or either (unlink) | ends the link; purges both cards |
| `PUT /{id}/keys` | either party | uploads the device's X25519 public key |
| `PUT /{id}/card` · `GET /{id}/card` · `DELETE /{id}/card` | owner / viewer / owner | sealed emergency card share |

**Opt-in sealed emergency card.** Off by default, per link, per direction. Each
app holds a device **X25519** key pair (private key in the platform secure
store). The owner seals the card for the viewer's public key (ephemeral X25519
→ HKDF-SHA256 → AES-256-GCM, AAD binds link, owner and version); the server
stores only `{version, ephemeral key, nonce, ciphertext}` (≤ 16 KB) and refuses
older versions. Stopping the share, unlinking, or the account's deletion purges
the ciphertext (`IAccountFamilyLinkEraser`, called by the nightly account
purge); the audit rows stay.
