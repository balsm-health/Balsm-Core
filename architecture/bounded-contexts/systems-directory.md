# Systems Directory — Bounded Context

| | |
|---|---|
| **Plane** | Platform |
| **Classification** | Supporting |
| **Phases** | Unphased — added 2026-11 with the website marketplace (`balsm.health/marketplace`). Needs a slot in `PHASED_DELIVERY_STEPS.md`. |
| **Repo mapping** | `Balsm-API-DotNet`: `Modules/SystemsDirectory` (planned). `website`: `/marketplace` (UI built; currently browser-only state, to be switched to this module's API). |
| **PHI posture** | None. Company, organisation and product data only. Legal-verification documents are business records (commercial register, tax card), not PHI, but are private: stored in a non-public bucket and readable only by Balsm reviewers. |

## Purpose

A public directory of health **software systems** (HIS, EHR, pharmacy, lab, billing, patient apps, …) published by software companies, so health facilities in the region can find systems that fit them (Arabic, offline, FHIR, self-hosting). Software companies sign in with their Balsm account, set up a publisher workspace, add their organisations, optionally verify them, and submit system listings that Balsm staff review before they go public.

Distinct from **Marketplace** (P022): Marketplace distributes sandboxed *add-ons* that run inside Balsm under Platform Access scopes. The Systems Directory lists *external products* and runs nothing. The website labels this page "Marketplace" (سوق الأنظمة); the domain term is Systems Directory so the two contexts never share a name in code.

Distinct from **Provider Directory**: that lists *health facilities* for patients; this lists *software products* for facilities.

## Ubiquitous Language

| Term | Meaning in this context |
|---|---|
| Publisher Workspace | A group of organisations and people who manage listings together (UI: مساحة عمل / "workspace"). A user may belong to several. **Not** the Entity Management `Workspace` (one per server) — the code name is always `PublisherWorkspace`. |
| Workspace Member | A user's membership in a publisher workspace, with a role: `owner`, `admin`, `editor` |
| Workspace Invite | A pending invitation of an email address into a publisher workspace with a role |
| Directory Organization | A company or facility added to a publisher workspace: type (`software`, `hospital`, `clinic`, `pharmacy`, `lab`, `org`), name, country, website, work email |
| Email Confirmation | Proof that the organisation's work email is on its website's domain and reachable (6-digit code) |
| Legal Verification | Balsm staff review of commercial-register documents; approval shows the "Verified" (موثّقة) badge |
| System Listing | One software product's public entry: name, short and long description, website, YouTube video, images, care areas, platforms, compatibility, customers |
| Listing Review | Submission → Balsm staff approve or reject → published / returned |

## Aggregates

| Aggregate Root | Contents | Key invariants |
|---|---|---|
| `PublisherWorkspace` | name, handle, members (user id + role), invites (email + role) | Handle unique; exactly one `owner` at all times; only owner/admin invite or change roles; the owner can't be removed; an invite email is unique per workspace and not an existing member |
| `DirectoryOrganization` | workspace id, type, name, country, website, work email, email-confirmed flag, legal status (`unverified` → `pending` → `verified` / `rejected`), private document keys | Work email must be on the website's domain and not a personal provider; only `software` organisations can publish listings; legal status moves forward only via a reviewer decision |
| `SystemListing` | publisher organisation id, name, short (≤140) and long description, website, YouTube id, images (≤8, PNG/JPG/WebP ≤5 MB, first = cover), care-area tags, platforms, compatibility, customers (≤20), review status (`pending` → `published` / `rejected`), review note | Publisher must be a `software` organisation in a workspace where the caller is owner/admin/editor; only `published` listings are publicly readable; editing a published listing returns it to `pending` |

Soft-delete only, per platform rule. Every state change (membership, role, invite, org verification, listing review) writes an audit row with actor, previous and new value, and timestamp.

## Integration Events

**Published:** `SystemListingPublished`, `SystemListingRejected`, `DirectoryOrganizationVerified` (consumed by Messaging & Notifications for emails once that context exists; until then the module sends its own transactional emails through the shared email sender).

**Consumed:** none.

## Relationships

| With | Direction | Pattern | Contract |
|---|---|---|---|
| Identity & Access | downstream | C-S (OHS/PL) | Sign-in reuses the existing Balsm account (Auth module: email code to register, password to sign in, JWT). Workspace membership here is directory-local and does not grant anything in other contexts. |
| Messaging & Notifications | upstream (future) | Published events | Invite, confirmation-code and review-outcome emails |
| Marketplace | none | Separate Ways | No shared model; may later link a listing to an add-on |

## Hard rules

- No PHI, ever. Customers on a listing are organisation names the publisher chooses to show.
- Public reads (published listings only) are anonymous; every write requires a signed-in user and a workspace-role check.
- Legal documents are never served from a public URL.

## Feature Reference

| Phase | Deliverable |
|---|---|
| (unphased) | Systems directory: public browse/filter/detail; sign-in with Balsm account; publisher workspaces with members, roles and invites; organisations with email confirmation and optional legal verification; listing submission with staff review |

Modules: `Balsm-API-DotNet/src/Modules/SystemsDirectory` (planned).
