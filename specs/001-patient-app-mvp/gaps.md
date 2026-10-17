# P001 — Requirements ↔ Implementation Gap Analysis

> **Refreshed**: 2026-10-17. This refresh audits the code against balsm_app `feature/mvp` (== `main`, app 0.1.0) and Balsm-API-DotNet `feature/phase-01/mvp`, and it covers both client and backend. The original analysis was generated 2026-06-28 against an older Flutter tree (`Balsm-Draft/balsm_app/`, with modules under `packages/`); its sections are kept below with a status line added to each.
> **Method**: each FR/SC/US was traced to code; findings come from reading the code and git history (no app or test run). Paths are repo-relative: `balsm_app/...`, `Balsm-API-DotNet/...`.
> **Gap vs decision**: a divergence is recorded as a *decision* only when a commit, the CHANGELOG or a doc shows it was intended. Those are written into `spec.md` as "Changed YYYY-MM-DD" and are not gaps. Everything else below is a bug or an unfinished item.
> **Release status (not a gap in this spec)**: App Store submission of 1.0 (build 7) was rejected on 2026-10-14 under guideline 2.3.7 (price in screenshots) and guideline 2.2 (beta appearance; cf. the `beta_banner` flag).
> **Related**: the security items (N1–N4, N11, N17, N22, G8, G12) overlap spec **002-patient-app-security-hardening**, which owns the SEC-D/SEC-F remediation. Care-team cloud sync is spec **003**.
> **Not in scope here**: design-track artifact gaps — see `design/GAPS.md` and `tasks/design.md`. The live design source is DesignSync, not the local `design/` files.

---

## How to read this

Severity:
- **Critical** — breaks a P1/P2 user story end-to-end, causes guaranteed app-store rejection, or is an exploitable security hole.
- **High** — a mandated FR is absent or non-functional; story works only partially.
- **Medium** — FR implemented partially or behind a stub; degraded but not blocking.
- **Low** — divergence / tech-debt / hygiene; correct behavior reachable.

Status: **Open** · **Partial** (partly closed) · **Closed** (with evidence) · **Closed by decision** (requirement changed in spec.md).

---

## Summary table (2026-10-17)

| # | Gap | Requirements | Severity | Status 2026-10-17 |
|---|---|---|---|---|
| G1 | Disclosure acceptance never persists | FR-040, SC-205, US1 | Critical | **Closed**. Persisted on-device (`balsm_app/packages/core/lib/src/db/app_database.dart`, gate in `balsm_app/app/lib/balsm_app/screens/auth_flow.dart`; `650cc2a`, 2026-07-17). See N16 (per-device, not per-account). |
| G2 | Localization not wired into the app | FR-201, FR-205, FR-207, FR-301; SC-203, SC-301 | Critical | **Closed**. Delegates and locale wired (`balsm_app/app/lib/balsm_app/shell.dart`); i69n bundles; ar/en only by decision (FR-201). |
| G3 | Age-gate / DOB never collected or enforced | FR-301a, FR-301b; SC-301a | Critical | **Partial**. DOB is collected in Personal details by decision (FR-301a, `45fc414`); 422 under-18 on save. FR-301b is still open (N3). |
| G4 | Hardcoded English strings | FR-205, FR-207; SC-203 | High | **Partial**. App shell externalised and ar/en parity gated in CI. English literals remain in deletion, sessions, the public emergency page and `NotFoundScreen`; the gate cannot see literals. |
| G5 | Backup/restore not usable (iCloud stub) | FR-009a–e, US1b; SC-002a–c | High | **Open (wider)**. iCloud is still a stub (`balsm_app/packages/core/lib/src/backup/icloud_backup_adapter.dart`). The storage picker offers Local only (`balsm_app/app/lib/balsm_app/storage_target.dart`). `backupDebouncerProvider` and `ConcurrentConflictResolver` are never used. There is no restore prompt. |
| G6 | Public `/status` page missing | FR-046a, FR-046b; SC-011a | High | **Partial**. `GET /status` (DB probe) plus in-app `StatusScreen` (`balsm_app/packages/core/lib/src/kit/status_screen.dart`). No public web route, no incident feed, no link from lockout (lockout is an inline "retry in N s" line, `auth_flow.dart`). |
| G7 | `chronic_condition` omits ICD-10 + onset year | FR-010 | Medium | **Closed**. Columns and UI present (2026-07-17; `balsm_app/app/lib/balsm_app/screens/profile_subscreens.dart`). |
| G8 | reCAPTCHA Enterprise not integrated | FR-045c; SC-016a | Medium | **Open**. Client stub returns null (`balsm_app/packages/core/lib/src/config/recaptcha_adapter.dart`); the server accepts `CaptchaToken` and never verifies it. |
| G9 | Timezone-shift modal missing | FR-023, US3.6 | Medium | **Closed by decision**. Reminders descoped 2026-09-10 (`e8ac1c4`). |
| G10 | Native lock-screen widget / QS tile missing | US2.5 | Medium | **Open**. Swift/Kotlin stubs are not registered in the app projects, and nothing writes their data. |
| G11 | Sessions list missing location + metadata | FR-035 | Medium | **Open (worse)**. See N2: no session rows are ever created. No `approx_location` anywhere. |
| G12 | Account-recovery claim not wired | FR-046c–e | Medium | **Open**. Claim/explainer screens deleted (`34225a4`). The API `recovery/claim` is a 1-hour HMAC token with no quarantine, DOB re-key, single-use burn, rate limit or audit (`Balsm-API-DotNet/src/Modules/Auth/.../RecoveryClaimHandler.cs`). Client request fields mismatch (N18). |
| G13 | PHI raw SQL; UUID BLOB/TEXT mismatch | data-model | Medium | **Closed**. TEXT UUIDs everywhere; raw-SQL convention documented (`balsm_app/docs/architecture.md`). |
| G14 | Handle suggestions not conflict-aware | FR-008 | Low | **Partial**. Server returns suggestions on 409; live UI never shows them (see N5). |
| G15 | Out-of-scope prototype app committed | Out-of-scope list | Low | **Closed by decision (inverted)**. The prototype became the live UI (`4a31521`, 2026-08-13); see the spec.md Out of Scope note. |
| N1 | Sign-in lockout never engages; OTP verify and password sign-in unthrottled | FR-007, FR-046; SC-011 | **Critical** | **Open** |
| N2 | Sessions never created; revoke ineffective; no `session_id` claim; refresh-reuse doesn't revoke family | FR-035, FR-036, FR-305; SC-013 | High | **Open** |
| N3 | `AgeGate` policy applied nowhere and passes a missing DOB | FR-301b | High | **Open** |
| N4 | Deletion incomplete (no QR revoke, partial purge, Apple revoke dead, no device wipe) | FR-031, FR-032, FR-034, US4.5–6 | High | **Open** |
| N16 | Disclosure acceptance is per device, not per account; no re-disclosure on country change | FR-040, FR-044, SC-205 | High | **Open** |
| N5 | Handle rules: server rejects `.`, claim skips reserved check, old handle not released | FR-002, FR-003, FR-008 | Medium | **Open** |
| N6 | Public emergency page English-only; `#k=` never dropped from history | FR-216, SC-202, FR-013 | Medium | **Open** |
| N7 | Allergy severity forced to `mild` | FR-010, US1a.3 | Medium | **Open** |
| N8 | In-app deletion has no re-auth and no typed "DELETE" | FR-031, US4.3 | Medium | **Open** |
| N9 | Cloud row holds national-ID ciphertext + phone/nationality/name beyond the DOB exception; no validators | FR-009, FR-047, FR-211 | Medium | **Open (needs decision)** |
| N10 | Country is a local travel setting: no sign-up picker, geofence effectively bypassed, country change not wired | FR-005, FR-044, FR-203, FR-218, FR-302; SC-302 | Medium | **Open** |
| N15 | Controlled-substance flag not settable, no badge | FR-020, US3.4 | Medium | **Open** |
| N17 | Backend hardening items still open | SC-006, SC-016, contract | Medium | **Open** |
| N18 | Client ↔ API contract mismatches | contracts/dotnet-api-endpoints.md | Medium | **Open** |
| N19 | Android App Links can't verify (`assetlinks.json` placeholder) | deep links | Medium | **Open** |
| N20 | Tests/CI don't gate: E2E skipped, package tests non-blocking, quickstart run never done | SC-*, T181–T190 | Medium | **Open** |
| N11 | Key management + alerting: no DOB key rotation/versioning, no JWT `kid`, global-cap breach only logs, DOB audit gaps | FR-045b, FR-047, FR-048; SC-306, SC-307 | Low | **Open** |
| N12 | Doc drift outside this folder | — | Low | **Open** |
| N13 | Dead module screens + test fakes exported in release builds | — | Low | **Open** |
| N14 | Localized 404 screen exists but is never used | SC-404 | Low | **Open** |
| N21 | On-device schema inconsistencies | data-model §2 | Low | **Open** |
| N22 | SQLCipher key storage + backup key wrapping weaker than specified | SEC-F03, SEC-F09 | Low | **Open** |

---

## Original gaps G1–G15 (analysis of 2026-06-28; status added 2026-10-17)

> File:line citations in this section refer to the 2026-06-28 tree and may no longer resolve.

## Critical gaps

### G1 — Disclosure acceptance never persists; the accept flow always fails
> **Status 2026-10-17: Closed** (see summary table; follow-up N16).
**Requirements**: FR-040 (record snapshots of country/authority/language/version/accepted_at), SC-205 (100% of acceptance records carry valid snapshots), US1 (accept disclosure → reach home).

**Expected**: Accepting the consolidated disclosure persists an on-device `disclosure_acceptance` record (data-model marks on-device as canonical) and lets the user reach home.

**Actual**:
- `packages/disclosure/lib/src/infrastructure/drift/disclosure_dao.dart:18-37` — both `insert(...)` and `watchAcceptance(...)` `throw UnimplementedError('… awaiting schema migration M002')`.
- `packages/disclosure/lib/src/application/use_cases/accept_disclosure_use_case.dart:40-46` — "Step 1: persist on-device" calls `_dao.insert(acceptance)`, the throw is caught, and the use case returns `AppResult.failure(StorageFailure(...))`.
- Net effect: the **on-device persist step always fails**, so `AcceptDisclosureUseCase.execute` returns failure even though the cloud POST may succeed. No acceptance snapshot is stored locally; there is no `disclosure_acceptance` table in `core/.../app_database.dart` `_phiSchema`.

**Impact**: US1 acceptance scenario ("tap Accept → reach home") cannot complete cleanly; SC-205 (valid local snapshot) is 0%. Country-change re-disclosure (FR-044/FR-302) inherits the same failure.

**Remediation**: Add a `disclosure_acceptance` table to `_phiSchema` (or generated Drift), implement `DisclosureDao.insert/watchAcceptance` with raw SQL like the profile/medication DAOs, and confirm the disclosure screen advances on success.

---

### G2 — Localization is not wired into the running app
> **Status 2026-10-17: Closed** (see summary table).
**Requirements**: FR-201 (4 first-class locales en, ar-EG, ar-SA, ar-AE), FR-205 (≥98% key coverage), FR-207 (fallback to `en` without breakage), FR-301 (language changeable at any time without re-auth), SC-203 (CI gate ≥98%), SC-301 (language change re-renders ≤200ms). The entire spec is "RTL-native".

**Expected**: App-level locale state drives `MaterialApp` with `localizationsDelegates`, `supportedLocales`, and a `locale`; switching locale re-renders the whole UI (incl. RTL).

**Actual**:
- `app/lib/app.dart:60-66` — `MaterialApp.router` has **no** `localizationsDelegates`, **no** `supportedLocales`, **no** `locale`. No `flutter_localizations`, no `Directionality` driven by locale at the root.
- No Flutter gen-l10n setup at all: there is **no `l10n.yaml` and no `.arb` files** anywhere in the repo.
- Localization is a custom `TranslationCatalog` (`packages/core/lib/src/localization/translation_catalog.dart`) that loads JSON from `packages/core/assets/i18n/<locale>.json`. Those four files exist but hold only **~83 keys each** — far short of full-UI coverage.
- `TranslationCatalog.load(...)` is **never called** anywhere in `app/` or `packages/` (only the class definition and `translate` calls exist). With `load()` un-invoked, `_bundles` stays empty and `translate()` returns the **key string** as fallback.
- `translate()` is referenced in only **two** screens — `auth/.../lockout_screen.dart` and `disclosure/.../consolidated_disclosure_screen.dart`. Every other screen renders literal `Text('...')`.
- The account module has `change_language_use_case.dart` + `language_settings_screen.dart`, but because `MaterialApp` has no reactive `locale`, a language change cannot re-render the app (SC-301 unmeasurable).

**Impact**: The product's headline "multi-locale, RTL-native" is not functional in the app. FR-201/205/207/301 unmet; SC-203/SC-301 cannot pass.

**Remediation**: Add `flutter_localizations` + a locale provider; set `localizationsDelegates`/`supportedLocales`/`locale` on `MaterialApp.router`; call `TranslationCatalog.load([...])` during `bootstrap()`; route all UI strings through the catalog (or migrate to gen-l10n `.arb`); add the SC-203 CI coverage gate.

---

### G3 — Age-gate / DOB collection is dead code; never enforced
> **Status 2026-10-17: Partial**. Signup DOB was changed by decision (spec FR-301a); FR-301b is tracked as N3.
**Requirements**: FR-301a (collect DOB at signup, validate ≥18, soft-block under-18 to a P002 waitlist screen), FR-301b (validate the in-app DOB against cloud-side encrypted DOB on every age-gated action — emergency-card mint, medication add, deletion intake — fail closed), SC-301a (100% of <18 signups soft-blocked, zero reach home).

**Expected**: Signup captures DOB; `AgeGateUseCase` runs at signup and before each age-gated action.

**Actual**:
- `packages/auth/lib/src/application/use_cases/age_gate_use_case.dart` exists and correctly computes `age < 18`, but a repo-wide search finds **no callsite** — it is invoked nowhere.
- `packages/auth/lib/src/presentation/screens/email_sign_up_screen.dart` collects **no DOB**; `sign_up_use_case.dart` has **no `dateOfBirth` parameter** in any of its email/Google/Apple flows.
- The `/auth/under-18` route and `auth_under_eighteen_screen.dart` exist but are **unreachable** (nothing navigates to them).
- FR-301b cross-checks at med-add / card-mint / deletion intake: **absent** (no age-gate calls in `medications/`, `emergency_card/`, or `deletion/`).

**Impact**: Under-18 users are not blocked (SC-301a = 0%); a documented store/compliance requirement (PDPL + the 2026-06-17 Q1 clarification) is unmet.

**Remediation**: Add a DOB field to signup, call `AgeGateUseCase` at signup (route to `/auth/under-18` on fail), and add fail-closed DOB checks before emergency-card mint, medication add, and deletion intake (FR-301b).

---

## High gaps

### G4 — Hardcoded English strings across most screens
> **Status 2026-10-17: Partial** (see summary table).
**Requirements**: FR-205 (≥98% coverage per first-class locale), FR-207 (fallback without breakage), SC-203 (CI gate).

**Actual** (examples): `auth/.../auth_recovery_claim_screen.dart:41,48,49,71,80`, `auth/.../auth_recovery_explainer_screen.dart:41-46`, `home/.../home_screen.dart:180` all use literal `Text('...')` English. This is the UI-level symptom of G2 and remains even if the catalog is wired until strings are externalized. No CI coverage check exists.

**Remediation**: Externalize all user-facing strings into the catalog/`.arb`; add the SC-203 release gate.

---

### G5 — iCloud backup adapter is a stub; iOS is forced onto Google Drive
> **Status 2026-10-17: Open (wider)**. Even the Drive path is not reachable from the live UI (see summary table).
**Requirements**: FR-009a (multi-device restore via user-owned cloud — **iCloud Drive on iOS**, Google Drive on Android), US1b (restore on a new device). Spec Assumption: "iOS users have an Apple ID with iCloud Drive enabled."

**Actual**:
- `packages/core/lib/src/backup/icloud_backup_adapter.dart:11-22` — `upload`/`download` `throw UnimplementedError('iCloud backup pending a maintained plugin.')`; `hasBackup` returns `false`.
- `app/lib/bootstrap.dart:48-66` — both `backupServiceProvider` and `restoreServiceProvider` are wired with `DriveBackupAdapter()` on **all platforms** (comment: "Google Drive on both platforms (iCloud adapter deferred)").

**Impact**: An iOS user without a Google account cannot back up or restore (US1b acceptance #1/#2 fail on iOS as specified). Diverges from FR-009a and from the sub-processor disclosures the spec assumes (iCloud on iOS).

**Remediation**: Implement an iCloud adapter (CloudKit / `NSUbiquitousKeyValueStore` via platform channel) and select it on iOS; until then, document the divergence in `docs/compliance-risks.md` and the data-safety filings.

---

### G6 — Public `/status` page is missing
> **Status 2026-10-17: Partial** (see summary table).
**Requirements**: FR-046a (every hard-blocking screen exposes a support channel reachable without app auth), FR-046b (public `{BASE_URL}/status` with service health + incident feed), SC-011a (support email **or** status page reachable in ≤2 taps from lockout). Q4 (2026-06-16) wired `/status` alongside `/emergency/{token}` and `/account/delete`.

**Actual**: No `/status` route exists in any `presentation/routes.dart` or in `app/lib/router.dart`; `_publicPrefixes` lists `/auth`, `/emergency/public/`, `/account/delete`, `/account/delete-cancelled` — **no `/status`**. No status screen widget exists.

**Impact**: FR-046b unmet; SC-011a partially met only via `mailto:` (status-page leg absent). The lockout/blocked/404 screens cannot link to status.

**Remediation**: Add a public `/status` Flutter Web route + screen (service health + incident feed) and link it from `auth-lockout`, `auth-blocked`, and `not-found`.

---

## Medium gaps

### G7 — `chronic_condition` omits ICD-10 code + onset year
> **Status 2026-10-17: Closed**. The `is_controlled_substance` misplacement note below is superseded; the flag lives on `medications` (see N15).
**Requirements**: FR-010 (chronic conditions with **optional ICD-10 code + onset year**); SCREEN-INVENTORY `profile-editor` cites FR-010.

**Actual**: `core/.../app_database.dart` `_phiSchema` `chronic_condition` table has only `id, health_profile_id, name, created_at`. `profile/.../profile_dao.dart` `_getConditions`/`addCondition` read/write **only `name`**. The `ChronicCondition` aggregate and the editor therefore cannot persist ICD-10 or onset year.

**Remediation**: Add `icd10_code TEXT` + `onset_year INTEGER` columns, map them in `ProfileDao`, and surface them in the profile editor.

> Note: `allergy` carries an `is_controlled_substance` column — controlled-substance is a **medication** attribute (FR-020), not an allergy attribute. Likely schema mis-placement; verify against `data-model.md`.

---

### G8 — reCAPTCHA Enterprise not integrated
> **Status 2026-10-17: Open**, now confirmed on the server side as well.
**Requirements**: FR-045c (invisible CAPTCHA on the email signup form when per-email/per-IP rate exceeded in prior 24h), SC-016a (≥99.5% complete with no challenge).

**Actual**: `packages/core/lib/src/config/recaptcha_adapter.dart:7` — `getToken` is a `TODO: integrate flutter_recaptcha_enterprise SDK` and `return null`. No auth screen invokes it; `balsm_auth_adapter.dart:36` only comments that `captcha_token` "is added by the interceptor / caller if needed" — no caller adds it.

**Remediation**: Integrate the reCAPTCHA Enterprise SDK, gate it on the throttle signal, and attach `captcha_token` to `/auth/otp/request`.

---

### G9 — Timezone-shift detection + confirmation modal missing
> **Status 2026-10-17: Closed by decision**. Reminders were removed 2026-09-10 (spec FR-017 group).
**Requirements**: FR-023 / US3 scenario 6 (on app foreground after a timezone shift, present a confirmation modal asking whether to recompute reminder times); SCREEN-INVENTORY `meds-tz-shift`.

**Actual**: The `timezone` package is used by `medications/.../medication_scheduler.dart` and `core/.../notification_service.dart` for scheduling, but there is **no foreground TZ-shift detector and no confirm modal**. The `medications` screen set has no `tz_shift` screen (`add`, `today`, `dose_history`, `list`, `schedule_format` only).

**Remediation**: On foreground, compare current device TZ to the last-stored TZ; if changed, show a recompute-confirm modal and re-schedule on accept.

---

### G10 — Native lock-screen widget / Quick Settings tile missing
> **Status 2026-10-17: Open**.
**Requirements**: US2 scenario 5 (iOS 16+ Lock Screen widget showing blood type + top allergies/conditions + primary contact); spec Assumption/Edge Case (Android Quick Settings tile; widgets read from shared app group / SharedPreferences without launching the app). Lock-screen widgets are explicitly **in scope** (only watchOS/WearOS native apps are out).

**Actual**: No iOS WidgetKit extension and no Android Quick Settings tile exist under `app/ios` or `app/android`. `emergency_card/.../widgets/emergency_lock_screen_widget.dart` is an **in-app Flutter widget**, not a native home/lock-screen surface, and does not satisfy the "render without app open" edge case.

**Remediation**: Add a native iOS WidgetKit extension and an Android QS tile that read a snapshot from a shared app group / SharedPreferences.

---

### G11 — Sessions list missing approximate location + device metadata
> **Status 2026-10-17: Open**, superseded by N2.
**Requirements**: FR-035 (list active sessions with device label, **type, first-seen, last-activity, approximate location**), US5.

**Actual**: `sessions/.../domain/aggregates/active_session.dart` models `deviceLabel`, `deviceType`, `firstSeenAt`, `lastActivityAt`, but has **no location field**. `sessions/.../presentation/screens/sessions_screen.dart:231` renders only a relative "Active <time>" string — device type, first-seen, and approximate location are not displayed.

**Remediation**: Add an `approxLocation` field to `ActiveSession`/its JSON contract and render type + first-seen + approximate location per row.

---

### G12 — Account-recovery claim screen is a TODO
> **Status 2026-10-17: Open** (see summary table).
**Requirements**: FR-046c/FR-046d/FR-046e (support-mediated recovery: claim via deep link, re-key DOB, no PHI restore).

**Actual**: `packages/auth/lib/src/presentation/screens/auth_recovery_claim_screen.dart:28` — `// TODO: call RecoveryClaimUseCase with widget.token → navigate to home on success.` The `RecoveryClaimUseCase` and adapter (`/auth/recovery/claim`) exist, but the screen does not call them, so the deep-link claim path is inert. (The explainer screen exists with hardcoded English copy — see G4.)

**Remediation**: Wire the claim screen to `RecoveryClaimUseCase` and handle success/error + navigation.

---

### G13 — PHI persisted via raw SQL; profile vs medication ID type mismatch
> **Status 2026-10-17: Closed**.
**Requirements**: `data-model.md` + `contracts/` describe the on-device schema; FR-019 append-only dose events.

**Actual**:
- `core/.../app_database.dart:9` — `@DriftDatabase(tables: [])` is empty; all PHI tables are created in `beforeOpen` via raw `_phiSchema` and queried with `customSelect/customInsert` (DAOs note "TODO: drift table annotations + build_runner"). Functional, but no generated, type-safe Drift layer.
- **ID type inconsistency**: `profile_dao.dart` writes/reads UUIDs as **BLOB** (`Variable.withBlob(profile.id.toBytes())`, `row.read<Uint8List>('id')`) while the `_phiSchema` declares `id TEXT`; `medication_dao.dart` writes UUIDs as **TEXT** (`m.id.toString()`). Mixed BLOB/TEXT storage in TEXT-affinity columns plus `ProfileDao._uuidFromBlob` reconstructing hex and calling `UuidV7.fromString(hex)` is a correctness/round-trip risk and diverges from a single data-model contract.
- Positive: append-only is enforced at the storage layer via `dose_events_no_update` / `dose_events_no_delete` triggers (FR-019 ✓).

**Remediation**: Pick one UUID storage encoding across all PHI tables; either complete the generated Drift migration or document the raw-SQL schema as the contract and align the DAOs.

---

## Low gaps

### G14 — Handle suggestions derived from display name, not taken/reserved context
> **Status 2026-10-17: Partial**.
**Requirements**: FR-008 (suggest **3 alternative handles when a chosen handle is taken or reserved**).

**Actual**: `account/.../handle_claim_screen.dart:103` `_suggestions(displayName)` derives up to 3 suggestions from the display name regardless of whether the typed handle is taken/reserved. Spec intent is server-context-aware alternatives on a conflict.

**Remediation**: Generate/fetch suggestions in response to a taken/reserved result (ideally from the API on conflict).

---

### G15 — Parallel out-of-scope prototype app committed
> **Status 2026-10-17: Closed by decision (inverted)**. The prototype is now the live app shell `balsm_app/app/lib/balsm_app/`.
**Requirements**: P001 "Out of Scope" list (no trends, appointments, map, prescriptions, records, quick-log, body-map).

**Actual**: `app/lib/patient_app/` contains a second, separate UI (`screens/{trends,appointments,map_screen,prescriptions,records,quicklog_sheet,...}`, `shell.dart` with `_Placeholder` tabs) — the React reference-port prototype. It is **not wired into `app/lib/router.dart`** (the real P001 app) and implements out-of-scope surfaces.

**Impact**: Dead/divergent code that can confuse progress signals and bloat the build. Matches the `design/GAPS.md` note that `reference-prototype/` is a porting reference, not P001.

**Remediation**: Remove or quarantine `app/lib/patient_app/` (and its `main_patient.dart` entrypoint) once any needed BalsmKit widgets are ported, to keep one source of truth.

---

## New gaps (found 2026-10-17)

API paths are under `Balsm-API-DotNet/src/`; app paths are under `balsm_app/`.

### N1 — Sign-in lockout never engages (Critical, security)
`AccountLockout.RecordFailure()`/`RecordSuccess()` (`Modules/Auth/Balsm.Auth.Domain/Entities/AccountLockout.cs:16,29`) have no callers. `RequestOtpHandler` only reads the lockout row. Consequences:
- OTP verify (`VerifyOtpHandler.cs`) has no attempt cap and no rate limit, so a 6-digit code can be brute-forced within its 10-minute window.
- Password sign-in (`PasswordSignInHandler.cs`) is unthrottled.
- The 423 + countdown flow (FR-007, US5.1) can never occur.

**Fix**: record failures on OTP verify, verify-link and password sign-in; add a per-code attempt cap and a per-IP limiter on verify.

### N2 — Sessions are never created (High)
Nothing calls `ActiveSession.Create` (`Modules/Sessions/.../ActiveSession.cs:17`), so `GET /sessions` is always empty. Further defects:
- Revoke and revoke-all do not revoke refresh tokens (`SessionsHandlers.cs`).
- Access JWTs have no `session_id` claim (`Balsm.Infrastructure/Auth/JwtService.cs`).
- Refresh-token reuse returns 401 but does not revoke the token family (`RefreshTokenHandler.cs`).
- A non-owned id returns 401 instead of 404, and there is no `CannotRevokeCurrentSession` check.

### N3 — Age gate not enforced on age-gated actions (High)
The `AgeGate` policy is registered (`Balsm.API/Program.cs:306`) but no endpoint uses it. Emergency-QR mint is plain `[Authorize]` (`Modules/EmergencyQr/.../EmergencyQrController.cs:25`). The handler also lets a null DOB through (`Balsm.API/Authorization/AuthorizationPolicies.cs:86-91`). New OIDC accounts get a session with no DOB.

### N4 — Account deletion is incomplete (High)
Server:
- Intake does not revoke QR tokens or refresh tokens, and nothing consumes `DeletionRequested` (`Modules/Deletion/.../DeletionHandlers.cs`).
- The nightly purge (`Jobs/DeletionPurgeJob.cs`) removes only the account, handle and care team. Identities, refresh tokens, sessions, QR ciphertext (name and DOB), disclosures and OTP challenges remain.
- `AppleRevokeService` is never called. It sends the Apple `sub` instead of a refresh token, which is not stored, and its user-hash encoding differs from intake's, so its status row is never found (`AppleRevokeService.cs:56`).
- There is no `reauth_token` on intake.

Client: `BackupAdapter` has no `delete`, and confirming a deletion wipes nothing on the device (RR-004 still applies).

### N5 — Handle rules diverge (Medium)
- The server regex `^[a-z0-9_]{3,30}$` (`Modules/Account/.../CheckHandleHandler.cs:12`) rejects `.`, but the spec and client allow it (`app/lib/balsm_app/screens/personal_details.dart`).
- Claim skips the format and reserved-name checks, so `admin` can be claimed.
- The previous handle is not released, and `handle_normalized` as primary key blocks reclaiming a released handle.
- Fewer than 3 suggestions may come back, and the live UI never shows them.

### N6 — Public profile-QR page (Medium)
`modules/emergency_card/.../public_emergency_resolve_screen.dart` is hard-coded English and ignores the payload language (FR-216, SC-202). No `history.replaceState` exists anywhere, so the `#k=` key stays in the address bar and browser history (SEC-F06). Sentry/PostHog URL scrubbing (`redactUrl`) is in place.

### N7 — Allergy severity forced to `mild` (Medium)
`app/lib/balsm_app/screens/profile_subscreens.dart:189-197` always writes `mild`, so US1a.3 fails.

### N8 — In-app deletion confirm is weak (Medium)
`modules/deletion/.../deletion_confirm_screen.dart` has no re-auth and no typed "DELETE". The public web path re-auths with a `delete`-purpose code but also has no typed confirmation.

### N9 — Cloud PHI beyond the DOB exception (Medium, needs a decision)
Since 2026-07-21 (API `8ce87e1`), `user_account` holds `national_id_ciphertext` plus plaintext `phone`, `nationality`, `gender` and first/last name. `GET /account/self` decrypts DOB and national ID on every read (`Modules/Account/.../GetSelfHandler.cs`). The national-ID field has no country validators (FR-211). This contradicts FR-009, FR-047 and the "DOB is the one cloud PHI field" rule in Balsm-Core AGENTS.md, and it is not in `docs/compliance-risks.md`. Either record a decision and amend the spec and constitution, or move the data on-device.

### N10 — Country handling (Medium)
- Profile's country setting is a local "where are you now" travel setting (`app/lib/balsm_app/screens/profile_screen.dart:667-690`), with no decision record.
- There is no sign-up country picker (FR-218).
- The OTP and password paths never call the geofence: `RequestOtpHandler` ignores `CountryCode`, and new accounts are hard-coded to `EG`/`ar-EG` (`VerifyOtpHandler.cs:67`). The geofence 403 exists only for OIDC, which ships switched off.
- Country change has no live UI. `PATCH /account/country` has no re-auth or disclosure gate (`Modules/Account/.../AccountController.cs`).
- The disclosure authority recorded at accept time is the travel country.

### N15 — Controlled-substance flag (Medium)
The column exists (`app/lib/balsm_app/screens/meds_screen.dart:309`, icon only), but the live add/edit form cannot set it and no "Controlled" badge is shown (FR-020, US3.4).

### N16 — Disclosure acceptance is per device, not per account (High)
On-device `disclosure_acceptance` is `UNIQUE(disclosure_id, version)` with no account column, and sign-out does not clear it (`modules/disclosure/.../disclosure_dao.dart`, `packages/core/lib/src/db/app_database.dart`). A second account on the same device skips the consent gate. The gate checks one fixed id and version, so a country change never re-prompts (FR-044). A failed cloud mirror POST is never retried.

### N17 — Backend hardening still open (Medium)
- `PhiLeakGuardMiddleware` is a pass-through and is not registered; the PHI guard exists only as a test helper. Sentry relies on `SendDefaultPii=false`.
- `ExceptionHandlingMiddleware` still returns ProblemDetails, not the contract envelope.
- `ForwardedHeaders` clears `KnownProxies`/`KnownIPNetworks`, so any hop is trusted (`Balsm.API/Program.cs:443`).
- `/account/handle/check` has no rate limit or uniform timing.
- `/emergency-qr/resolve` has no per-IP limit.
- Mint has no 16 KB ciphertext cap, and the active-token index is not unique (`EmergencyQrTokenConfiguration.cs`).
- The partial unique index on email identities is missing (`UserIdentityConfiguration.cs` comment).
- See also `tasks/dotnet.md` SEC-D01..D09.

### N18 — Client ↔ API contract mismatches (Medium)
- `ApiRoutes.sessions_revoke_all` calls `POST /sessions/revoke-all`; the server has `DELETE /sessions` (`packages/balsm_api/lib/src/api_routes.dart`).
- `modules/geofence_block/.../balsm_geofence_adapter.dart` calls `GET /geofence/denied-countries`, which does not exist.
- Sign-out sends `{}`, but the server requires `device_id` (`packages/balsm_api/.../auth/dio_auth_api.dart:50`).
- `RecoveryClaimRequest` field names differ from the server's `email`/`support_token`.
- `Balsm-API-DotNet/docs/api/insomnia/auth.yaml` still describes verify as "registration only".

### N19 — Android App Links can't verify (Medium)
`app/web/.well-known/assetlinks.json` still contains `PLACEHOLDER_FILLED_BY_CI`, and nothing in CI or deploy fills it.

### N20 — Tests and CI don't gate the release (Medium)
- All `test/e2e_test/*` files are `skip: true`.
- The Patrol sign-in test expects a profile step that `45fc414` removed.
- Package test suites run only in the coverage job with `|| true`.
- There are no golden diffs or drift schema check, and two of three web smoke tests are skipped.
- The API CI runs the EF migration-script step for Auth and Account only.
- The quickstart walkthrough (T190) has never been run or recorded.
- SC-001a/001b/002/003/014/301 have no measurement (no defined PostHog events and no run).

### N11 — Key management and alerting (Low)
- The DOB key is a single static AES key with no version or rotation (SC-307). The JWT has no `kid` and no dual-key window.
- A global OTP-cap breach only logs an error.
- Only `GET /account/self` writes the DOB audit row, with a random correlation id and a null source IP. The age-check decrypts are not audited (FR-048, SC-306).
- Secrets come from config/env rather than a managed store (T035bs2).

### N12 — Doc drift outside this folder (Low)
- Balsm-Core `agents/rules/AGENTS.md` P001 notes have stale details:
  - email OTP is described as "registration and password reset only";
  - the module count omits CareTeam;
  - Sentry is described as "self-hosted";
  - the flavor scheme is out of date.
- `balsm_app/docs/web-app.md` says the care team syncs; the sync is off.
- `Balsm-Core/docs/runbooks/account-recovery.md` describes tooling, a 24-hour token and quarantine that the API does not have.
- `balsm_app/AGENTS.md` has no project notes (T191).

### N13 — Dead code that signals false progress (Low)
These module screens are unmounted but still compile: account settings, medications today/history, the profile editor, the consolidated disclosure screen, backup settings, and module `routes.dart` files. `core.dart` exports test fakes (`fakes.dart`, `fake_apis.dart`) and the "dev-only" server selector unconditionally. `flutter_local_notifications` and `url_strategy` are still declared but unused.

### N14 — 404 screen unused (Low)
`packages/core/lib/src/kit/not_found_screen.dart` exists (hard-coded English), but the app never routes to it (SC-404).

### N21 — On-device schema inconsistencies (Low)
- Timestamps are mixed: ISO TEXT in some tables, int ms in others. `health_profile.updated_at` and the profile child tables' `created_at` are declared TEXT but written as int ms.
- `allergy` lacks `category`/`priority`, and `emergency_contact` lacks priority and an alternate phone.
- `dose_events` has no `parent_event_id` FK or index.
- `emergency_qr_local_snapshot`, the widget/tile feed, is not built.
- Details are in `data-model.md` §2.

### N22 — Key storage weaker than specified (Low)
The SQLCipher key uses `flutter_secure_storage` defaults: not after-first-unlock-this-device-only on iOS, and no StrongBox on Android (SEC-F09). Databases created before 2026-09-30 were unencrypted until the key landed. The backup key is Argon2id over a recovery code with no wrapped random DEK (SEC-F03).

---

## What IS implemented (2026-10-17)

- **Sign-in**: email + password and one email-code entry (`continue`/`reset`/`delete`, localized en/ar email, magic link); JWT access/refresh with rotation; rate limits 3/10 min per email, 10/60 min per IP, 10k/60 min global (`Balsm-API-DotNet/src/Balsm.Infrastructure/RateLimit/OtpRateLimitPolicies.cs`); offline account (`balsm_app/docs/offline-account.md`).
- **Consent**: consolidated disclosure, scroll-to-accept, on-device persistence and cloud mirror (FR-040/041; see N16).
- **On-device PHI**: profile, conditions with ICD-10/onset, contacts, medications and append-only dose events enforced by triggers (FR-019), in SQLCipher on mobile and SQLite3MC WASM on web.
- **Profile QR v2.0**: client-side AES-GCM, key in the URL fragment, permanent token with rotate, scan history, uniform 404 resolve.
- **Deletion**: 7-day grace, cancel and nightly purge (see N4); public `/delete-account` web path with a `delete`-purpose code; reachable in one tap from Profile (SC-012).
- **Localization**: ar/en i69n with CI parity gate; Arabic RTL.
- **Telemetry**: PHI-scrubbed Sentry + PostHog behind `AnalyticsLogger`, with a ≥50-payload PHI fuzz test in CI (SC-006/SC-016).
- **Platform**: feature flags (PostHog), update check / forced update, web = full signed-in app, Dev Config overlay.

## Suggested remediation order (2026-10-17)

1. **N1** — lockout + verify attempt cap (security, Critical).
2. **N16**, **N3**, **N4** — consent per account, age gate, complete deletion (store/compliance).
3. **N2** — create sessions and bind tokens to them (FR-035/036, SC-013).
4. **N9** — decide on the cloud identity/national-ID data; update spec/constitution or move on-device.
5. **N18**, **N19**, **N5** — contract mismatches, App Links fingerprint, handle rules.
6. **G5** — make backup/restore reachable (Drive first, then iCloud).
7. **N6**, **N7**, **N8**, **N10**, **N15**, **G4**, **G6** — public page language + fragment strip, allergy severity, deletion confirm, country handling, controlled badge, strings, public status page.
8. **N20** — make tests/CI gate, run T190.
9. **G8**, **G10**, **G12**, **N11**, **N17**, **N21**, **N22**, **N12–N14** — remaining hardening and hygiene.
