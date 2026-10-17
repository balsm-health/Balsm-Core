# Care-team contact import — remaining work

**Design**: DesignSync project `50dccb01-9a43-45e3-b077-cb8d0be4a1f3` (“Balsm App”), file
`care-import.jsx`. Read it with the DesignSync tool — it is the live source of truth; the
local reference prototype is stale.

**Done** (commit `7b912a2`, 15/15 tests): `modules/profile/.../domain/entities/imported_contact.dart`
— `ImportedContact`, `guessCareProviderType`, `contactPhoneKey`, `toCareProvider`,
`isAlreadyOnTeam`. Exported from `profile.dart`.

> **Status 2026-10-17: sections 1–5 are done** in `balsm_app` (`9baacfd`, `392b99b`, `b18165b`,
> `159016f`, `efea0f8`, `2378c29`, `09fb931`). On 2026-10-17 these passed:
> `modules/profile/test/import_care_contacts_test.dart`, `care_contact_import_test.dart`, and
> `app/test/care_import_sheet_test.dart`. What is still open is listed under
> [Still open](#still-open-2026-10-17) at the end.

## Decision already taken

**Native OS picker, no contacts permission.** The design ships two paths: an in-app
address-book list (needs `READ_CONTACTS` / `NSContactsUsageDescription`, and a
“Contacts” collection declaration in both app stores) and the `initial` “Review
contacts” path fed by the OS picker. We build the second.

Rationale: this is the PHI-heaviest repo and care team now syncs to Balsm servers
(RR-005). The OS picker needs no permission at all, so nothing new appears in a
data-safety filing. Cost: bulk “Select all” over the whole address book is not
reachable; native pick is one contact at a time (Android `ACTION_PICK` is
single-select), so the user repeats to add more and adjusts types in one review sheet.

If the product decision later reverses to the in-app list, that is a new
data-safety declaration and belongs with the compliance owner, not in a code change.

*Refined 2026-09-24 (`159016f`, `efea0f8`)*: the picker itself needs no permission on
either platform. Reading phone and email from the picked contact works on iOS but
**requires `READ_CONTACTS` on Android**, and the app does not request it. On Android
the adapter retries without permission and imports the name alone.
*Changed 2026-10-11 (`09fb931`)*: App Store Connect rejected the upload (90683) until
`NSContactsUsageDescription` was present, so `balsm_app/app/ios/Runner/Info.plist` now
carries a purpose string ("Only the contact you choose is used"). The app still never
reads the address book, and no Android `READ_CONTACTS` is declared.

## 1. Picker port + adapter — Done

*As built*: the port method is `pick()`, not `pickOne()`. `flutter_contacts` is `^2.5.0`, because 1.1.9 crashed iOS at launch. 2.x uses `FlutterContacts.native.showPicker`, not `openExternalPick`. `contactPickerProvider` is declared beside the adapter in `native_contact_picker.dart` and overridden with a fake in tests. No override in `main_balsm.dart` was needed.


- Port: `modules/profile/lib/src/application/ports/contact_picker.dart`
  ```dart
  abstract class ContactPicker {
    /// Opens the OS picker. Null when the platform has none; empty when cancelled.
    Future<List<ImportedContact>?> pickOne();
    bool get isAvailable;
  }
  ```
- Adapter: `modules/profile/lib/src/infrastructure/contacts/native_contact_picker.dart`
  using `flutter_contacts` `FlutterContacts.openExternalPick()` — **verify it needs no
  runtime permission on both platforms before shipping**; that is the whole basis of
  the decision above.
- Add `flutter_contacts` to `modules/profile/pubspec.yaml`, then `melos bootstrap`.
- Riverpod provider in the module; override in `main_balsm.dart` like the other adapters.
- Test with a fake implementing the port. Do **not** test the plugin itself.

## 2. Review sheet — Done (copy open)

*As built*: `balsm_app/app/lib/balsm_app/screens/care_import_sheet.dart` (`CareImportSheet`), not `care_team_import_sheet.dart`. It has search, Select all / Clear, the on-team badge at 55% opacity, the empty state, "Choose more contacts" (above the list, as in the design), "Add N", and "Add manually". It builds its own sheet chrome on the app kit (`efea0f8`). **Copy still open**: see Still open #1.


`app/lib/balsm_app/screens/care_team_import_sheet.dart`, modelled on the design's
`initial` branch:

- Title “Review contacts” / «مراجعة جهات الاتصال».
- Copy: “Check each contact's type, then add them.” — the design's on-device line
  (“Every record stays on your device”) is now **false**: care team syncs to Balsm.
  Write new copy that says where the data goes, or the pre-confirm screen and this
  sheet contradict each other.
- Per row: checkbox, initials avatar (`ciInitials` → strip `Dr.`/`د.`, two letters),
  name, formatted first number + `+N` when more, type chip opening the
  `PROVIDER_TYPES` picker inline.
- Rows already on the team: 55% opacity, “On your team” badge, not selectable.
- Search, “Select all / Clear”, empty state.
- Footer: primary “Add N to care team”, disabled at zero; ghost “Choose more
  contacts” (re-invokes the picker); ghost “Not in your contacts? Add manually”
  → existing `AddCareProviderSheet`.
- Use `SubScreen`/`showAppSheet` and the existing kit, not the design's inline styles.

## 3. Entry point — Done

*Changed 2026-09-27 (`2378c29`)*: it started as a body button (`b18165b`). The design port then routed the FAB itself to the import sheet, and manual add is reached from inside the sheet.


`care_team_screen.dart` — the FAB currently goes straight to `AddCareProviderSheet`.
Offer both routes (the design's empty state leads with contacts import).

## 4. Save path — Done

*As built*: `ImportCareContactsUseCase` (`392b99b`) writes through `putBulk`. It skips contacts already on the team, blank names, and anything past the 100-provider ceiling, and emits one `HealthProfileUpdated` per batch.


Selected drafts → `toCareProvider(profileId, createdAt: DateTime.now())` →
`CareProvidersDataSource.putBulk`. That already enqueues one outbox entry per row, so
imports sync like any other write. Do **not** bypass the data source.

## 5. Strings — Done

`care_import_*` keys in both bundles (`b18165b`).


`app/lib/balsm_app/i18n/strings.i69n.jsonc` + `strings_ar...` — every string above.
Then `fvm dart run build_runner build --delete-conflicting-outputs` in `app/`.
No inline `ar ? … : …` ternaries (CLAUDE.md).

## 6. Watch out for

*(Notes for whoever touches this code next. The tree-state remarks are from 2026-09-24 and may be stale.)*


- **Widget tests need `material_ui`'s `MaterialApp`**, not Flutter's — this repo's
  Material layer is `material_ui` and its `RefreshIndicator`/`debugCheckHasMaterialLocalizations`
  will fail otherwise. See `app/test/care_team_test.dart`.
- Two Bash calls per commit: stage, then commit. The docs-with-code guard reads the
  index *before* the command runs.
- A real `dart format` pre-commit hook rejects unformatted staged Dart.
- Never `git add -A`: the working tree carries 55 pre-staged marketing files plus
  `.env.staging.example` that are not ours.

## Still open (2026-10-17)

1. **Copy versus rollout.** `care_import_note` ("Care-team records sync to your Balsm
   account so they survive losing this phone.") and `care_add_note` in
   `balsm_app/app/lib/balsm_app/i18n/strings.i69n.jsonc` (and `strings_ar…`) are shown
   unconditionally. Care-team sync now ships **off** behind flags `sync` + `sync_care`
   (`balsm_app/docs/feature-flags.md`), so in release 0.1.0 both strings are false, and
   they contradict the "this device only" pill on the same screen. They should follow
   `cloudSyncOn(DataCategory.care, …)` and the patient's switch.
2. **Android imports name only.** Without `READ_CONTACTS`, an Android pick brings no
   phone or email. That is accepted by the decision above. Requesting the permission
   is a compliance call (Play data-safety), not a code change.
3. **iOS purpose string.** It is present because App Store Connect requires it. Have the
   compliance owner confirm the App Privacy answers stay as filed (picked contact →
   care team, which reaches Balsm only when `sync_care` is on). Tie this to FR-515 / RR-005.
4. **Not built, by decision:** the in-app address-book list and bulk "Select all" over the
   whole address book.
