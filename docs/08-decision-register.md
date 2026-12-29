# Swindon Hunters - Architecture and Product Decision Register

**Project:** Swindon Hunters Cricket Club Digital Platform
**Website:** swindonhunters.co.uk
**Last Updated:** 2026-12-29

## 1. Purpose

This register tracks confirmed requirements,
accepted architectural decisions, preferred
technologies and outstanding decisions.

It provides a common reference for:

- Microsoft 365 Copilot planning
- GitHub Copilot implementation
- Architecture reviews
- MVP development
- Future platform evolution

## 2. Decision Status Definitions

| Status | Meaning |
|--------|---------|
| Confirmed | Established project fact or requirement |
| Accepted | Architecture or product decision approved |
| Preferred | Current recommended approach, not final |
| Provisional | Candidate requiring further validation |
| Open | Decision not yet made |
| Future | Planned for later consideration |

## 3. Project Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| PRJ-001 | Club name | Swindon Hunters Cricket Club | Confirmed | None |
| PRJ-002 | Website domain | swindonhunters.co.uk | Confirmed | Configure deployment |
| PRJ-003 | Club structure | Three WCCL league teams | Confirmed | Verify current team details |
| PRJ-004 | Membership | Approximately 40+ members | Confirmed | Verify before launch |
| PRJ-005 | Development model | Solo developer using AI assistance | Confirmed | Maintain clear project documentation |
| PRJ-006 | Planning | Microsoft 365 Copilot | Accepted | Maintain planning documents |
| PRJ-007 | Implementation | GitHub Copilot in VS Code | Accepted | Maintain repository instructions |
| PRJ-008 | Initial club scope | Swindon Hunters only | Accepted | Design for future multi-club support |

## 4. Hosting and Infrastructure Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| ARC-001 | Initial hosting | Hostinger Business Web Hosting | Accepted - Phase 0 validated | Proceed under approved rollout plan |
| ARC-002 | Future hosting | Google Cloud Run | Accepted target | Reassess when migration triggers arise |
| ARC-003 | Hosting portability | Avoid provider-specific business logic | Accepted | Enforce during implementation |
| ARC-004 | Containerisation | Maintain production Dockerfile | Accepted | Validate Cloud Run-compatible build |
| ARC-005 | CI/CD | GitHub Actions | Accepted | Implement build/test/deploy workflows |
| ARC-006 | Architecture pattern | Modular monolith | Accepted | Define module boundaries |
| ARC-007 | Infrastructure portability | Environment-based configuration | Accepted | Implement secure configuration |
| ARC-008 | Existing hosting subscription | Hostinger paid through January 2028 | Confirmed | Validate runtime compatibility |
| ARC-009 | Kubernetes | Not required for MVP | Accepted | Reassess only if justified |
| ARC-010 | Migration timing | Requirements-driven, no fixed date | Accepted | Monitor migration triggers |

### Hosting Decision Reference

ADR-001:
docs/decisions/ADR-001-hosting-strategy.md

**Decision Summary:**

Hostinger is validated for the Phase 0 web application and will be used initially. The application remains designed for future migration to Google Cloud Run without significant changes to business logic.

## 5. Application Technology Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| APP-001 | Frontend | Next.js + React | Preferred | Validate deployment compatibility |
| APP-002 | Language | TypeScript | Preferred | Establish project configuration |
| APP-003 | Styling | Tailwind CSS | Preferred | Validate design system |
| APP-004 | Web strategy | Mobile-first PWA | Preferred | Prototype |
| APP-005 | Backend | Next.js API layer | Preferred | Validate runtime and API design |
| APP-006 | Native mobile | Expo / React Native | Future | Reassess after MVP |
| APP-007 | Public SEO | Search-engine-friendly rendering | Confirmed | Validate public page performance |
| APP-008 | Accessibility | Accessible responsive interfaces | Confirmed | Define and test acceptance criteria |

## 6. Data and Authentication Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| DATA-001 | Database engine | PostgreSQL | Preferred | Validate provider and schema |
| DATA-002 | Database provider | Supabase PostgreSQL | Approved for Phase 1B | Validate limits, backups and costs |
| DATA-003 | Authentication | Supabase Auth | Approved for initial admin/captain flow | Validate hosted security and sessions |
| DATA-004 | ORM | Prisma or Drizzle | Open | Compare implementation options |
| DATA-005 | Database migrations | Version-controlled migrations | Accepted | Select tooling |
| DATA-006 | Club data isolation | Club-scoped authorisation | Accepted | Design and test isolation |
| DATA-007 | Row Level Security | PostgreSQL RLS where appropriate | Preferred | Validate security model |
| DATA-008 | Multi-club capability | Design for future expansion | Accepted | Implement single club first |
| DATA-009 | Backup and restore | Required | Confirmed | Define provider and recovery process |

## 7. Storage and Integration Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| INT-001 | Object storage | Cloudflare R2 Standard for media | Approved; integration pending | Validate private access, limits and costs |
| INT-002 | Storage architecture | External persistent storage | Accepted | Implement storage abstraction |
| INT-003 | Cricket information | Official Play-Cricket data/widgets preferred | Preferred | Confirm available access |
| INT-004 | Email provider | Hostinger SMTP initially; Resend alternative | Approved | Validate secure configuration and delivery |
| INT-005 | Push notifications | Not selected | Future | Reassess with mobile roadmap |
| INT-006 | Integration design | Server-side adapters where practical | Accepted | Define interfaces |

## 8. Payment Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| PAY-001 | Membership fees | Required | Confirmed | Define fee model |
| PAY-002 | Match fees | Required | Confirmed | Define collection workflow |
| PAY-003 | Online payments | Stripe Checkout preferred | Preferred | Validate account, fees and integration |
| PAY-004 | Bank transfers | Treasurer-verified payments | Accepted | Define verification workflow |
| PAY-005 | Payment confirmation | Verified Stripe webhooks | Accepted principle | Implement signature verification |
| PAY-006 | Payment audit history | Required | Confirmed | Define audit schema |
| PAY-007 | Refunds and waivers | Required | Confirmed | Define permissions and workflows |

### Payment Security Principles

- Stripe browser redirects are not authoritative
  payment confirmation.
- Verified webhook events establish payment outcomes.
- Bank-transfer claims remain pending until
  treasurer verification.
- Financial changes require appropriate audit history.

## 9. Security and Operational Decisions

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| SEC-001 | Role-based authorisation | Required | Confirmed | Define permission matrix |
| SEC-002 | Server-side permission checks | Required | Confirmed | Implement security tests |
| SEC-003 | Secret management | No secrets in GitHub | Accepted | Configure secure secrets |
| SEC-004 | Cross-club isolation | Required before multi-club launch | Accepted | Implement isolation tests |
| SEC-005 | Application monitoring | Provider not selected | Open | Evaluate low-cost options |
| SEC-006 | Health checks | Required | Accepted | Implement health endpoint |
| SEC-007 | Application logging | Required | Accepted | Define logging strategy |
| SEC-008 | Disaster recovery | Backup and restore required | Confirmed | Define recovery procedures |

## 10. Outstanding Decisions

The following decisions require further evaluation.

### Before Full MVP Development

1. Database ORM selection.
2. Sandbox/production database separation and migration safety.
3. Future member/mobile authentication and ownership.
4. Private media storage implementation and activation.

### During MVP Development

1. Monitoring and alerting implementation.
2. Backup and recovery implementation.
3. Stripe integration and fee model.
4. Play-Cricket integration availability.

### Future

1. Native mobile application release.
2. Multi-club onboarding.
3. Push notifications.
4. Cloud Run migration timing.
5. Additional hosting providers if required.

## 11. Accepted Architecture Decision Records

| ADR | Title | Status |
|-----|-------|--------|
| ADR-001 | Hosting Strategy - Hostinger First, Cloud Run Ready | Accepted - conditional |

### ADR-001 Summary

**Initial Hosting:** Hostinger Business Web Hosting

**Future Hosting:** Google Cloud Run

**Architecture:** Modular monolith

**Containerisation:** Docker-compatible application

**CI/CD:** GitHub Actions

**Portability:** Mandatory architectural principle

**Validation:** Hostinger deployment PoC required

## 12. GitHub Copilot Implementation Rules

GitHub Copilot must:

1. Review accepted ADRs before architectural changes.
2. Follow the current architecture baseline.
3. Distinguish accepted decisions from provisional choices.
4. Preserve Hostinger and Cloud Run portability.
5. Avoid provider-specific business logic.
6. Maintain Docker compatibility.
7. Use secure environment configuration.
8. Avoid introducing unnecessary infrastructure complexity.
9. Flag conflicts with accepted architectural decisions.
10. Request explicit approval for changes that require
    a new or amended ADR.

## 13. Decision Governance

Accepted decisions should not be silently overridden
during implementation.

When a proposed implementation conflicts with an
accepted decision:

1. Identify the conflict.
2. Explain the reason for the proposed change.
3. Evaluate cost, security, maintenance and portability.
4. Propose an ADR amendment or replacement.
5. Obtain approval before implementation.

Preferred and provisional decisions may be revisited
based on technical validation and project requirements.

## 14. Next Actions

- [ ] Update ADR-001 in GitHub.
- [ ] Update architecture documentation.
- [ ] Update GitHub Copilot repository instructions.
- [ ] Complete Hostinger deployment proof of concept.
- [ ] Validate Docker compatibility with Cloud Run.
- [ ] Confirm database and authentication providers.
- [ ] Define initial MVP implementation backlog.

## 15. Approved Phase 1 Requirements

| ID | Topic | Current Decision | Status | Next Action |
|----|-------|------------------|--------|-------------|
| P1-001 | Official logo | Approved JPEG at `C:\scripts\hunter\images\shcc-logo.jpg` | Confirmed | Optimise/copy for web; preserve original |
| P1-002 | Primary/accent colours | Blue dominant; red limited to important actions, highlights and selected indicators | Confirmed | Verify exact hex/accessibility contrast |
| P1-003 | Heading/body fonts | Manrope / Inter via `next/font/google` | Confirmed | Implement approved responsive scales |
| P1-004 | 2027 Team 1 | Swindon Hunters, WCCL Division 4, captain Chandan, Grittleton Cricket Ground | Confirmed | Verify Grittleton location spelling/link |
| P1-005 | 2027 Team 2 | Swindon Hunters 2, WCCL Division 8, captain Anirudh, Grittleton Cricket Ground | Confirmed | Obtain captain surname only if approved for publication |
| P1-006 | 2027 Team 3 | Swindon Hunters 3, WCCL Division 10, captain Sujay, Croft Cricket Ground, Swindon | Confirmed | Confirm any venue address/link |
| P1-007 | Club history | 2025 one team, 2026 two teams, 2027 three teams and first-team promotion | Confirmed | Use only supplied facts; no invented achievements |
| P1-008 | Recruitment | Inclusive experienced, returning, new, senior and junior player messaging | Confirmed | Add parent/guardian route for junior enquiries |
| P1-009 | Sponsorship | Sponsor profiles, website links, recognition and enquiry capability; no fixed prices or guaranteed reach | Confirmed | Supply real sponsor data later |
| P1-010 | Fixture source | Admin-triggered reads of the three WCCL division pages, with WCCL credited; authorised manual fallback | Verbal agreement; written confirmation pending | No bulk republication or assumed API access; retain manual fallback and request written confirmation |
| P1-011 | Gallery management | Authenticated administrator/captain upload and album management | Confirmed requirement | Provider/auth decision and consent workflow remain open |
| P1-012 | News management | Draft, edit, schedule, publish, archive and cover-image workflow | Confirmed requirement | Auth/content workflow decision remains open |
| P1-013 | Sponsor management | Add, edit, upload logo, link, categorise, remove and control visibility | Confirmed requirement | Implement after CMS foundation decision |
| P1-014 | Social links | Facebook, Instagram and X official profile URLs | Confirmed | Validate links resolve to official profiles |
| P1-015 | Enquiry forms | Contact, Join the Club and Sponsorship Enquiry with validation, spam/rate controls and review | Confirmed requirement | Submission destination email remains open |
| P1-016 | General enquiry retention | Propose 90 days for unsuccessful/unresolved enquiries | Provisional club policy | Final club approval and separate legal/safeguarding/finance rules |
| P1-017 | Privacy/safeguarding | Draft UK GDPR-aware policies and photo consent/removal pages | Required draft | Club and qualified review before launch |
| P1-018 | Accessibility | WCAG 2.2 AA target | Confirmed | Automated and manual validation |
| P1-019 | Object storage | External storage required; Cloudflare R2 Standard selected for media by P1B-008 | Superseded by P1B-008 | Validate cost, private access and activation |
| P1-020 | Public implementation boundary | Public website only; no member, payment or multi-club implementation in this task | Confirmed | Defer to later phases |
| P1-021 | Competition formats | Three Saturday league entries, one LMS T20 entry and one indoor entry | Confirmed | Keep accessible filters and the supplied competition details; see [requirements](02-functional-requirements.md#competition-formats) |
| P1-022 | Indoor cricket | SICA Swindon Indoor Cricket League; captain Srinivas Panguluri; winter season | Confirmed | Verify supplied links and venue wording before release |
| P1-023 | Competition data model | Separate competition identities from participation; do not duplicate player identities or infer shared squads | Confirmed requirement | Review proposed migration and future relationships/RLS before approval |

## 16. Outstanding Phase 1 Information

- Exact Grittleton Cricket Ground spelling and official location link.
- Approved cricket and team photographs, with publication/consent confirmation.
- Real sponsor names, logos, descriptions, categories and website links.
- Submission destination email and approved privacy/retention details.
- Social profile link validation.
- Real news content or approval to remain on synthetic placeholders until launch.
- Play-Cricket access and written WCCL source permission.
- Private storage implementation and activation checks.

## 17. Phase 1 Public Implementation Recommendation

Implement the public website in small vertical increments:

1. Replace placeholder homepage with approved design and confirmed static/team content.
2. Add About, team detail, sponsor, safeguarding and draft privacy routes.
3. Replace placeholder news/fixtures with approved static or version-controlled content models.
4. Add validated Contact, Join and Sponsorship forms with environment-configured delivery.
5. Add an authenticated content-management foundation only after database/auth/storage decisions are approved.
6. Add secure galleries and media uploads after storage selection and consent controls.
7. Add Play-Cricket/WCCL integration behind an adapter only after permissions are verified.

Do not provision paid services or deploy publicly without explicit approval.

## 18. Phase 1B Approved Decisions

| ID | Topic | Decision | Status | Next Action |
|----|-------|----------|--------|-------------|
| P1B-001 | Database | Supabase PostgreSQL | Approved | Create or confirm project and database URL |
| P1B-002 | Authentication | Supabase Auth | Approved | Configure personal administrator account and roles |
| P1B-003 | Initial email provider | Hostinger SMTP | Approved | Configure secrets and verify SPF/DKIM/DMARC/SMTP |
| P1B-004 | Email alternative | Resend | Approved alternative | Implement only if provider portability is needed later |
| P1B-005 | Email abstraction | Provider-independent `EmailProvider` interface | Approved | Implement Hostinger SMTP adapter first |
| P1B-006 | Email mailbox | `club-contact@swindonhunters.co.uk` | Approved | Confirm mailbox credentials and sending limits |
| P1B-007 | Email subscription expiry | 2028-04-01 | Confirmed | Track renewal and provider migration |
| P1B-008 | Object storage | Cloudflare R2 Standard | Approved | Configure private bucket and signed uploads |
| P1B-009 | Image input limit | 15 MB per original image | Approved | Enforce server-side and browser-side |
| P1B-010 | Upload batch limit | 20 images | Approved | Enforce API limits |
| P1B-011 | Supported formats | JPEG, PNG and WebP | Approved | Reject unsupported/corrupted content |
| P1B-012 | Optimised photograph | 1920px longest side, WebP, 80–85% quality | Approved | Generate thumbnails up to 400px |
| P1B-013 | HEIC/HEIF | Deferred evaluation | Open | Revisit after JPEG/PNG/WebP support |
| P1B-014 | Gallery approval | One administrator, club secretary or authorised captain | Approved | Do not publish missing-consent images |
| P1B-015 | News scheduling | Required with Europe/London UI and UTC storage | Approved | Implement no-persistent-worker-safe scheduling |
| P1B-016 | Enquiry retention | 90-day automatic deletion deferred | Pending club approval | Add manual deletion and future configurable retention |
| P1B-017 | Initial administrator | Deepak Jha / `j.deep04@gmail.com` | Approved personal identity | Invite through Supabase Auth; do not use corporate identity |
| P1B-018 | Captain identities | Chandan, Anirudh and Sujay | Confirmed roles/names only | Collect captain email addresses before invitation |
| P1B-019 | Gallery reviewer | Club Secretary, Club Administrator or authorised Captain | Approved | Server-side team and reviewer permissions |
| P1B-020 | Privacy/safeguarding | Review required before production | Confirmed gate | Draft policies and approve retention/consent controls |

## 19. Phase 1B Environment Requirements

Current application configuration (names only; verify the web application's `.env.example`):

- Public/build-time: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY`.
- Server-only: `SUPABASE_URL` when used, `SUPABASE_SECRET_KEY`, `TURNSTILE_SECRET_KEY`, `TURNSTILE_ALLOWED_HOSTNAMES`, `ENQUIRY_FINGERPRINT_SECRET`, `WCCL_SYNC_ENABLED`, `WCCL_REQUIRE_SEPARATE_PUBLISHER`, and the following email and future media settings:
- `EMAIL_PROVIDER=hostinger`
- `SMTP_HOST=smtp.hostinger.com`
- `SMTP_PORT=465`
- `SMTP_SECURE=true`
- `SMTP_USER`
- `SMTP_PASSWORD`
- `SMTP_FROM_EMAIL`
- `CLUB_CONTACT_EMAIL=club-contact@swindonhunters.co.uk`
- `R2_ACCOUNT_ID`
- `R2_BUCKET_NAME`
- `R2_ACCESS_KEY_ID`
- `R2_SECRET_ACCESS_KEY`
- `R2_PUBLIC_BASE_URL` if approved public delivery is enabled

No SMTP, Supabase service-role, R2 or database credentials may be exposed through `NEXT_PUBLIC_*` variables.

## 20. Phase 1B Implementation Status — historical 2026-12-20

This section records the earlier baseline, not the current state. See [current decisions](#22-fixture-and-player-foundation-decisions--2026-12-29) and the [roadmap status](06-development-roadmap.md#phase-1b-current-status--2026-12-29).

- Server-side enquiry API: implemented in `src/app/api/enquiries/route.ts`.
- Contact, Join and Sponsorship forms: replaced with secure API submission components.
- Hostinger SMTP adapter: provider-independent interface implemented with direct Node.js TLS SMTP support.
- Supabase REST persistence: implemented behind an enquiry repository; credentials are required to activate it.
- Supabase migration: `supabase/migrations/202612200001_phase1b.sql` created for profiles, roles, enquiries, news, galleries and audit events.
- News scheduling validation: UTC conversion boundary and future publication checks implemented for testing.
- Gallery upload validation: JPEG/PNG/WebP, 15 MB and decoded-content checks implemented as foundation modules.
- `/admin/content`: route created with authentication-required state and no unauthorised mutation controls exposed.
- R2 signed-upload and real Supabase Auth session implementation remain pending account configuration.
- Enquiry automatic retention remains pending and is not implemented.

### Actual validation on 2026-12-20

- ESLint: passed.
- TypeScript: passed.
- Vitest: 9 test files passed, 34 tests passed.
- Next.js production build: passed, including `/api/enquiries` and `/admin/content`.

No paid services were provisioned and no public deployment was performed.

## 21. Supabase and Activation Configuration

| ID | Confirmed detail | Status | Activation requirement |
|----|------------------|--------|------------------------|
| ACT-001 | Project URL `https://jrjhswqscphsgkcvqqfa.supabase.co` | Confirmed | Configure `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_URL` |
| ACT-002 | Project reference `jrjhswqscphsgkcvqqfa` | Confirmed | Use for Supabase CLI/project linking |
| ACT-003 | JWKS endpoint `/auth/v1/.well-known/jwks.json` | Confirmed | Use for external JWT verification if added |
| ACT-004 | Publishable key | Awaiting secure configuration | Set `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in `.env.local` |
| ACT-005 | Secret key | Previously shared key must be rotated | Set rotated `SUPABASE_SECRET_KEY` only server-side |
| ACT-006 | Migration application | Historical baseline; remote state not independently checked | Inspect the linked target and migration history; approval is required for each new application |
| ACT-007 | Administrator | `j.deep04@gmail.com` | Create/invite only after Supabase Auth setup |
| ACT-008 | Team 1 captain | Chandan, `captain.hunters@swindonhunters.co.uk` | Invite and verify team assignment |
| ACT-009 | Team 2 captain | Anirudh, `captain.hunters2@swindonhunters.co.uk` | Invite and verify team assignment |
| ACT-010 | Team 3 captain | Sujay, `captain.hunters3@swindonhunters.co.uk` | Invite and verify team assignment |
| ACT-011 | Hostinger SMTP | Approved initial provider | Configure SMTP password and test delivery |
| ACT-012 | R2 account/bucket | Account `ae776eff5a75f3f86f039995c730257a`, bucket `swindon-hunters-r2` | Revoke old credentials and configure rotated keys privately |
| ACT-013 | Privacy/safeguarding | Development approved; production pending club review | Do not activate real enquiries or publish real photographs |
| ACT-014 | Enquiry retention | Automatic deletion not approved | Add manual deletion and future configurable retention only |

Never copy passwords, publishable/secret keys or R2 credentials into project documentation or source control.

## 22. Fixture and player foundation decisions — 2026-12-29

These decisions describe the current increment and do not claim a hosted deployment or migration. The WCCL source agreement in P1-010 is verbal; written confirmation and approved rollout remain outstanding.

| ID | Topic | Decision / current state | Status and next action |
|---|---|---|---|
| P1B-021 | Fixture publication | Authorised sync stages a diff; explicit review and publication precede public visibility. The public website reads published database fixtures only. | Implemented locally; verify target migration and release approval |
| P1B-022 | Source identity | Three fixed 2027 fixture-page IDs: division 4 `336`, division 8 `344`, division 10 `340`; club team IDs `2146`, `2147`, `2148` respectively. | Captured from 2027 fixture pages on 29 Dec 2026; results links unverified |
| P1B-023 | Repeated fixtures | Use internal fixture identities and date-aware matching; resolve ambiguous reschedules manually. | Implemented in review workflow |
| P1B-024 | Sync frequency | Five-minute limit, with automatic audited super-administrator override; concurrent sync remains blocked. | Implemented with separate review-only override migration; verify hosted migration status |
| P1B-025 | Separate publisher | Optional separate-publisher check defaults off; when enabled, a super administrator is exempt. | Implemented; deployment configuration needs explicit approval |
| P1B-026 | Fixture counts | An earlier request specified aborting changes outside ±20% of the previous accepted count. Current code instead warns when a division count differs from 18. | **Open discrepancy:** decide and implement the required release safeguard; do not describe ±20% as enforced |
| P1B-027 | Grounds and registry | Maintain verified team IDs and home grounds separately; unconfirmed grounds display `Venue TBC`. Updates need a reason and enter fixtures through a later reviewed sync. | Implemented; verify individual opponent grounds before publication |
| P1B-028 | Manual fallback | An authorised manual fixture/result fallback remains required. CSV export does not satisfy this requirement. | Not implemented; source approval and fallback remain release gates |
| P1B-029 | Canonical roles | `super_admin`, `moderator`, `secretary`, `captain`, `member`; route checks use permissions. Existing checked-in roles already use `super_admin`. | Implemented locally; inspect unexpected hosted legacy `admin` grants before migration |
| P1B-030 | Captain scope | Preserve permanent team grants; add separate team-season grants that work only with matching explicit season. Checks without season ignore season grants. | Foundation implemented locally; fixture/stats scope integration and assignment UI remain open |
| P1B-031 | Player identity | A club-owned player and team identity persists independently of season-specific WCCL IDs; former players need no login. | Review-only migration; 2027 season ID unconfirmed |
| P1B-032 | Consent | Consent is collected offline; authorised officials record append-only `public_stats` grant/withdrawal metadata. The latest recorded event determines status, not the latest date given. Do not store scanned evidence or collect consent online. | Foundation implemented locally; assess backdated-entry handling and require authorised approval and applicable consent/safeguarding review before public stats |
| P1B-033 | Junior protection | Only super administrators may change a player's junior flag; player/consent changes are audited. | Implemented locally; privacy and safeguarding review before real data |
| P1B-034 | Scope boundary | No player registration, member dashboard, availability, scorecard import or statistics publication in the foundation increment. | Future work requires a separate approved scope |

Seeded seasons are 2025 (`20`), 2026 (`21`) and 2027 (WCCL season ID unknown). The review-only division/team-season seed is documented in the migration; 2027 division IDs above have fixture-page provenance, not verified results links. A WCCL team ID may change between seasons.

| Season | Team | Division (WCCL division ID) | WCCL team ID |
|---|---|---|---|
| 2025 | Swindon Hunters | 5 (`315`) | `2146` |
| 2026 | Swindon Hunters | 5 (`334`) | `2146` |
| 2026 | Swindon Hunters 2 | 8 (`330`) | `2122` |
| 2027 | Swindon Hunters | 4 (`336`) | `2146` |
| 2027 | Swindon Hunters 2 | 8 (`344`) | `2147` |
| 2027 | Swindon Hunters 3 | 10 (`340`) | `2148` |

The hosted sandbox and production share a database. Inspect the target, pending migration history and backups before any approved operation; applying a migration can affect both sites. The player-foundation migration intentionally stops on an unexpected legacy `admin` role rather than renaming hosted grants automatically.

## 23. Administrator role model and multi-club direction — 2026-12-29

The owner accepted this direction. It supersedes P1B-029 where they differ, and any earlier proposal that made `super_admin` the global owner.

### Roles today

| Role | Purpose | Who should hold it now |
|---|---|---|
| `super_admin` | Full control of Swindon Hunters, including users and roles | Owner's main account |
| `platform_admin` | Intended global owner; only partly working | Not needed until multi-club support works |
| `secretary` | Enquiries, content approval, fixture sync and publication | Club secretary |
| `moderator` | News, events, sponsors, gallery and fixtures | Content editor |
| `captain` | Assigned teams only | Team captains |
| `member` | No administration access | Ordinary players |

`club_admin` does **not** exist in the application yet.

### Target roles

| ID | Decision | Status |
|---|---|---|
| ROLE-001 | `platform_admin` is the global owner role: any club, any data, including support for other clubs. | Accepted; partly implemented |
| ROLE-002 | `club_admin` is each club's own administrator, with full control of that club only. It may grant and revoke `moderator`, `secretary`, `captain` and `member` there, but not `club_admin`, `super_admin` or `platform_admin`. | Accepted; not implemented |
| ROLE-003 | Retire `super_admin`: move its club-level holders to `club_admin` and the owner to `platform_admin`. Until then, keep it and keep it active for the owner. | Accepted; not started |

### Current limitations

- The local application code gives `platform_admin` the same permissions as `super_admin`, for Swindon Hunters only. This is not a deployment claim.
- Database functions and RLS in the active migrations require a club-specific grant, so they do not recognise a global `platform_admin` grant.
- Swindon Hunters is hard-coded in the application, and database defaults and functions assume it. Some uniqueness rules span all clubs. A second club cannot be hosted safely yet.
- The application currently lets `platform_admin` grant and revoke `super_admin`.
- `supabase/review/202612290004_role_tenancy_part_a.sql` is an unapplied draft. Reconcile it with ROLE-001 to ROLE-003 before use.

### Multi-club delivery order

Proposed; each step needs approval, and no hosted change is authorised here.

1. Add tests recording current Swindon Hunters behaviour.
2. Give `platform_admin` global database access and add isolation tests with a synthetic second club.
3. Resolve the selected club in the application and database functions.
4. Remove default-club assumptions and make slugs unique per club.
5. Add per-club public pages and branding, then onboard a second club.

Complete steps 1–3 before building more member or player features. For ROLE-003, confirm the replacement administrator can sign in and act before revoking `super_admin`; revoke grants, never delete them.

### Open items

- Decide who may grant and revoke `platform_admin`. Recommendation: only an existing `platform_admin`.
- Require multi-factor sign-in and cross-club audit records before `platform_admin` is used across clubs.
- Approve the exact `club_admin` permission list.