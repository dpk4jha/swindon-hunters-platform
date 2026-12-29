# Architecture: Swindon Hunters Digital Platform

**Project:** Swindon Hunters Cricket Club
**Website:** swindonhunters.co.uk
**Last Updated:** 2026-12-29
**Status:** Hostinger-first architecture accepted; implementation and deployment status are tracked separately below.

## 1. Architecture Overview

Swindon Hunters is developing a web-first digital platform
for managing club activities, members, teams, matches,
availability, selection and payments.

The platform initially supports one cricket club with
three WCCL teams and approximately 40+ members.

The architecture must support:

- Low initial and recurring costs
- Simple development and maintenance
- Mobile-first user experience
- Secure member authentication
- Role-based authorisation
- Future native mobile applications
- Potential multi-club expansion
- Cloud portability
- Automated deployment
- Scalability without major application redesign

The project is developed by a single developer using
GitHub Copilot for implementation.

## 2. Hosting Strategy

**Decision Reference:**
docs/decisions/ADR-001-hosting-strategy.md

**Decision Status:** Accepted; the Phase 0 Hostinger compatibility proof of concept was validated. Feature-specific operational and security checks remain.

### Initial Hosting

Hostinger Business Web Hosting will be used for the
initial deployment.

The existing subscription is paid through January 2028.

The application will use the supported Hostinger deployment
mechanism, subject to technical validation.

Docker deployment on Hostinger is not assumed.

### Future Hosting

Google Cloud Run is the preferred future migration target.

The application must be designed to support migration
without significant changes to business logic.

Migration will be based on application requirements,
performance, scalability, reliability and operating costs.

There is no fixed migration date.

### Portability Requirements

The application must:

- Avoid Hostinger-specific business logic.
- Avoid Google Cloud-specific business logic.
- Support containerised deployment.
- Use environment-based configuration.
- Use external persistent storage.
- Maintain independent database connectivity.
- Support stateless application execution.
- Expose standard HTTP APIs.
- Support configurable runtime ports.
- Include application health checks.

## 3. Application Architecture

### Preferred Technology Stack

| Component | Technology | Status |
|-----------|------------|--------|
| Frontend | Next.js + React | Preferred |
| Language | TypeScript | Preferred |
| Styling | Tailwind CSS | Preferred |
| Web application | Responsive website; PWA | Website implemented; PWA future |
| Backend | Next.js API layer | Preferred |
| Database | PostgreSQL | Preferred |
| Database provider | Supabase PostgreSQL | Approved for Phase 1B; operations and backup validation remain |
| Authentication | Supabase Auth | Approved for initial admin/captain authentication; implemented |
| Object storage | Cloudflare R2 Standard | Approved for media; integration and activation pending |
| Containerisation | Docker | Accepted principle |
| CI/CD | GitHub Actions | Accepted principle |
| Initial hosting | Hostinger | Accepted; Phase 0 validated |
| Future hosting | GCP Cloud Run | Accepted target |
| Native mobile | Expo / React Native | Future |

Technology selections marked Preferred or Provisional
must be validated before being treated as final.

### Architectural Pattern

The application will follow a modular monolithic architecture.

Suggested logical layers:

1. Presentation layer
2. API layer
3. Application services
4. Domain and business logic
5. Data access layer
6. External integration adapters

Business logic must remain independent of hosting providers.

Microservices and Kubernetes are not required for the MVP.

## 4. Frontend Architecture

The frontend will use:

- Next.js
- React
- TypeScript
- Tailwind CSS
- Responsive design
- Progressive Web App capabilities

Requirements:

- Mobile-first user experience
- Accessible UI components
- Search engine optimisation for public pages
- Secure authenticated member pages
- Reusable UI components
- Consistent design system

Public pages should use appropriate rendering strategies
to support SEO and performance.

## 5. Backend Architecture

The backend will initially use Next.js API routes
or route handlers.

The API layer must support:

- Web application clients
- Future Expo mobile applications
- Authentication and authorisation
- Member management
- Team management
- Match availability
- Team selection
- Fee management
- Payment processing
- Administrative operations

Business logic must not be tightly coupled to
Next.js route handlers.

Application services should remain reusable if the
API hosting implementation changes.

## 6. Database Architecture

### Preferred Database

PostgreSQL.

Supabase PostgreSQL is approved for Phase 1B. Provider limits, backup/restore and the separation of deployment environments still need operational validation.

### Database Requirements

- Version-controlled database migrations
- Standard PostgreSQL connectivity
- Environment-based database configuration
- Secure access controls
- Backup and restore procedures
- Data integrity constraints
- Appropriate indexing
- Transaction management

Prisma and Drizzle remain ORM candidates.

### Multi-Club Readiness

The initial implementation will serve Swindon Hunters.

The data model should support future multi-club expansion.

Club-owned records should include a club_id or equivalent
tenant identifier where appropriate.

Security must include:

- Server-side authorisation
- Club-scoped queries
- Cross-club isolation testing
- PostgreSQL Row Level Security where appropriate

Do not enable multi-club functionality before the
necessary security controls have been tested.

The platform cannot safely host a second club yet. The accepted administrator
roles, current gaps and delivery order are recorded in the
[decision register](08-decision-register.md#23-administrator-role-model-and-multi-club-direction--2026-12-29).

## 7. Authentication and Authorisation

Supabase Auth is approved for the initial administrator/captain flow. The application implements email-link sign-in, secure HTTP-only cookies, session refresh, server-side permission checks and role-grant loading on each request. Public registration and member self-service are not part of this implementation. Hosted configuration and proxy behaviour must be verified before relying on them for a release.

Requirements:

- Secure member registration
- Secure login and logout
- Role-based access control
- Server-side permission enforcement
- Secure session handling
- Configurable authentication callbacks
- Future mobile application compatibility

Authentication must remain independent of the
application hosting provider.

## 8. Object Storage

Cloudflare R2 Standard is approved for future media storage, but the application does not yet implement the complete private upload and publication workflow.

Requirements:

- External persistent storage
- Secure file access
- Configurable storage credentials
- Storage adapter abstraction
- File validation
- Appropriate access permissions

Do not rely on the application container or
Hostinger local filesystem for durable uploads.

## 9. Payment Architecture

The platform will support:

- Membership fees
- Match fees
- Stripe Checkout payments
- Direct bank-transfer payment recording
- Treasurer verification
- Refunds and waivers
- Financial audit history

### Stripe Payments

Payment success must be established through
verified Stripe webhook events.

Browser redirects must not be treated as
authoritative payment confirmation.

Webhook processing must support idempotency.

### Bank Transfers

Member-submitted bank-transfer claims must remain
pending until verified by the treasurer.

Payment obligations, claims and verified receipts
must be recorded separately.

## 10. External Integrations

Potential integrations include:

- Play-Cricket
- Stripe
- Email provider
- Object storage provider
- Future push notification provider

Integrations should use application adapters where practical.

Official Play-Cricket API availability and access
must be verified before implementation.

## 11. Containerisation

A production-compatible Dockerfile must be maintained.

Requirements:

- Reproducible Docker builds
- Production-ready runtime
- Configurable PORT
- Non-root container execution
- No embedded credentials
- Stateless application execution
- Health-check endpoint
- Graceful shutdown

The Docker image must support future deployment
to Google Cloud Run.

Hostinger may use native Node.js deployment
if Docker execution is unavailable.

## 12. CI/CD Architecture

GitHub Actions will be used for:

- Code validation
- Linting
- Automated testing
- Application builds
- Docker image builds
- Security checks
- Deployment automation

Deployment configuration must be separated
from application business logic.

### Initial Deployment

GitHub Actions to Hostinger using a supported
deployment mechanism.

### Future Deployment

GitHub Actions to Google Cloud Run using
container-based deployment.

Deployment workflows must use secure credentials
and environment-specific configuration.

## 13. Environment Configuration

The application should support:

- Local development
- Test/staging where feasible
- Production

Configuration must be externalised.

Requirements:

- Environment variables
- Secure secret management
- No hard-coded credentials
- Separate environment configuration
- Controlled database migrations

## 14. Monitoring and Operations

The application must provide:

- Application logs
- Error reporting
- Health checks
- Basic performance monitoring
- Deployment visibility
- Backup and restore procedures
- Incident troubleshooting information

Cloud Run migration should additionally include:

- Cloud logging
- Cloud monitoring
- Billing alerts
- Runtime resource monitoring

Monitoring solutions should be selected based on
operational simplicity and cost.

## 15. Hosting Compatibility Validation

The Phase 0 Hostinger compatibility proof of concept was completed; see [ADR-001](decisions/ADR-001-hosting-strategy.md). That validation does not establish production readiness for every later feature. Revalidate hosted database connectivity, authentication callbacks, proxy origin checks, backups, deployment and rollback for each release. Stripe webhook and actual Cloud Run runtime validation remain future work.

If Hostinger fails a critical compatibility or
security requirement, the hosting decision must
be revisited.

## 16. Cloud Run Migration Strategy

The future migration should involve:

1. Build the existing Docker image.
2. Provision Google Cloud Run.
3. Configure environment variables and secrets.
4. Configure external database connectivity.
5. Configure storage and authentication.
6. Configure monitoring and billing alerts.
7. Deploy and test the application.
8. Validate payments and webhook integrations.
9. Validate performance and security.
10. Configure the custom domain.
11. Perform controlled DNS migration.
12. Validate rollback procedures.

Migration should not require significant
application business-logic changes.

## 17. Public Website and Content Management Extension

Phase 1 adds public presentation and content-management requirements while preserving the accepted modular monolith and Hostinger/Cloud Run portability.

### Presentation

- Next.js App Router public pages and reusable Tailwind components.
- `next/font/google` for Manrope and Inter assets.
- Optimised official logo, favicon and consent-cleared cricket photography.
- Responsive, SEO-friendly public routes and accessible shared layouts.

### Data and services

- Version-controlled public seed models may support initial launch content.
- The Teams and Fixtures & Results selectors use version-controlled competition-format records. Published Saturday fixtures are read from the database, not the source website; T20 and indoor entries do not imply shared squads or create player identities.
- Web-app migration `202612220001_competitions.sql` defines a separate public-read LMS league identity. The website does not read that table and no player-to-participation relationship is implemented. Hosted migration status has not been independently checked.
- Future database-backed participation must preserve existing team-slug assignments and content permissions, represent competition and participation separately, reuse player identities, and include appropriate club-scoped authorisation and isolation tests. No database changes are authorised by this documentation update.
- Database-backed news, galleries, events, teams and sponsors are proposed behind application services rather than route-handler business logic.
- External persistent object storage is mandatory for uploaded media.
- Cloudflare R2 Standard is approved for media, but upload and publication remain unimplemented and must not be assumed active.
- No public route may expose private member or financial records.

### Integrations

- Play-Cricket/WCCL access must be verified and encapsulated behind a server-side adapter.
- Manual fixture entry remains a required, unimplemented fallback.
- Form notification delivery must use environment configuration and must not embed recipient credentials or addresses in browser code.
- Social embeds/APIs should be used only when officially supported; do not add scraping.

### Public management security

- Supabase Auth is approved for initial administrative authentication; activation and operational checks remain separate.
- Administrator and captain permissions must be checked on the server.
- Captain permissions must be scoped to assigned teams and approved content types.
- Uploads require authentication, MIME/size validation, image validation and external storage.
- Enquiries require restricted access, status tracking and retention controls.

## 18. Open Architecture Decisions

The following remain unresolved:

- Database ORM: Prisma vs Drizzle
- Future member/mobile authentication and ownership design
- Media upload/storage activation and delivery design
- Push notification provider
- Deployment environment separation: sandbox and production currently share a hosted database
- Backup and restore implementation
- Application monitoring provider
- Native mobile application timeline

Hostinger versus Cloud Run is no longer an
open initial-hosting decision.

Phase 0 Hostinger compatibility was validated; feature-specific checks and actual Cloud Run runtime validation remain.

## 19. Architecture Governance

All implementation work must follow:

docs/decisions/ADR-001-hosting-strategy.md

GitHub Copilot must:

- Read accepted ADRs before architectural changes.
- Preserve hosting portability.
- Avoid provider-specific business logic.
- Maintain Docker compatibility.
- Flag architectural conflicts.
- Avoid treating provisional decisions as final.

Architectural changes that conflict with accepted
ADRs require an explicit decision review.

## 20. Phase 1B Approved Platform Services

Phase 1B adds database-backed public enquiries and authorised content operations to the modular monolith.

### Supabase PostgreSQL

- Use Supabase PostgreSQL for enquiry persistence and future CMS records.
- Store club-owned records with club/role/team scope where applicable.
- Use versioned migrations. The current application uses server-side REST/RPC calls; an ORM is not selected.
- Preserve server-side authorisation in application services even where RLS is enabled.

### Supabase Auth

- Supabase Auth is approved for initial administrator/captain authentication.
- Personal administrator identity: `j.deep04@gmail.com`.
- Captain identities remain pending and must be invited, not fabricated.
- The session layer must support future Expo/mobile clients.

### Hostinger SMTP and portability

- Initial email provider: Hostinger SMTP through `smtp.hostinger.com`, port 465 implicit TLS. The current adapter does not support STARTTLS.
- Mailbox: `club-contact@swindonhunters.co.uk`.
- Implement a provider-independent `EmailProvider` interface and a Hostinger SMTP adapter.
- Resend is an approved alternative for a future adapter, not a second active provider.
- SMTP credentials remain server-only environment variables.

### Cloudflare R2

- Cloudflare R2 Standard is approved for gallery, news cover, team and sponsor media.
- Files remain private until approved/published.
- Browser upload validation is supplemented by server-side content and metadata validation.
- Browser clients receive no R2 credentials.
- Use short-lived upload permissions and a storage adapter abstraction.

### News scheduling

- Store scheduled publication timestamps in UTC and render in Europe/London.
- Honour `published_at`, `scheduled_for`, draft state and cancellation fields.
- Shared hosting must use request-time/reconciliation scheduling or an approved external scheduled job; persistent workers are not assumed.

### Enquiry workflow

- API validates input, applies rate limits and idempotency checks.
- The service persists the submission and then invokes the email provider.
- Delivery status and timestamps are stored; failed and suppressed notifications require authorised manual recovery, not automatic retry.
- Failure preserves the enquiry rather than returning it to a retry loop that duplicates data.

This architecture introduces no provider-specific business logic and does not conflict with ADR-001.

## 21. Phase 1B Activation Configuration

Supabase project:

- URL: `https://jrjhswqscphsgkcvqqfa.supabase.co`
- Reference: `jrjhswqscphsgkcvqqfa`
- Browser publishable key: `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- Server secret key: `SUPABASE_SECRET_KEY`
- Database URL: `DATABASE_URL`

Do not use or commit Supabase legacy/rotated secret values. The `.env.example` file stores names only.

### Migration gate

The existing `202612200001_phase1b.sql` migration must be reviewed for the target project. Applying it is not automatic. Before application:

1. Run Supabase CLI link and migration status review.
2. Validate club/team, role, enquiry, news, gallery and audit relationships.
3. Confirm RLS helper functions and management policies.
4. Execute the migration only after explicit approval.
5. Verify schema and synthetic-role negative tests.

### Email activation

Hostinger SMTP remains server-only and provider-independent. Required secrets are `SMTP_USER`, `SMTP_PASSWORD` and `SMTP_FROM_EMAIL`, plus the approved host/port settings. No SMTP password is stored in source or documentation.

### R2 activation

Cloudflare R2 account `ae776eff5a75f3f86f039995c730257a` and bucket `swindon-hunters-r2` are approved candidates. Rotated `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` values must be supplied only through secure environment configuration.

## 22. Implemented workflows and review-only player foundation

The web application is a Next.js modular monolith with server actions and route handlers, reusable domain modules and Supabase REST/RPC adapters. Supabase service credentials remain server-only; service-role calls bypass RLS, so actions check permissions and sensitive database functions recheck the actor. Database RLS remains a separate defence. See the [security requirements](05-security-requirements.md) and web application's README for operational details.

```text
Browser ── HTTPS ──> Hostinger / Next.js modular monolith
                       ├─ enquiry API ──> Supabase PostgreSQL ──> server SMTP notification
                       ├─ auth/admin ───> Supabase Auth + permission checks + audit
                       ├─ fixture sync ─> fixed WCCL sources ─> staged review ─> published view
                       └─ player admin ─> player/season records + offline-consent metadata
Public fixture page ────────────────────────────────────────> published database view only
```

WCCL is contacted only by an explicitly enabled, authorised sync. The diagram does not imply public access to admin/player tables or that media, results, stats, payments or a PWA are implemented. Cloud Run is a future hosting target for the portable application, not an active dependency.

### Enquiries

Contact, Join and Sponsorship forms submit to the server for validation, Turnstile verification and database-backed admission controls. An accepted enquiry is stored before SMTP notification; failures and suppression remain recorded for authorised manual recovery. There is no automatic notification retry or completed enquiry-review UI. Proxy IP headers are not trusted for per-IP limiting.

### Fixture review and publication

Only an enabled, authorised server-side sync fetches the three configured WCCL fixture pages; it stages validated differences. Reviewers resolve ambiguous repeated pairings and approve/reject changes; publication is transactional. The public page reads the published database view and never requests WCCL. Team IDs and ground confirmation are maintained separately, CSV is an export only, and results/scorecards and manual import are not implemented. See the [decision register](08-decision-register.md#22-fixture-and-player-foundation-decisions--2026-12-29) for source permission, rate limits and the unresolved count-safeguard discrepancy.

### Seasons, players and consent

The review-only `202612290003_player_foundation.sql` reuses `clubs` and maps new `club_team` identities to existing teams. It adds club-scoped seasons, divisions, team-seasons, players, append-only offline public-stat consent and separate team-season assignments. WCCL team IDs are season-specific external identifiers, never permanent player/team identity. The seed includes 2025–2027; the 2027 season ID and results links remain unverified. Consent status is the latest **recorded** event, not the greatest date given; backdated form entry needs special care.

Permanent captain grants remain unchanged; season grants require an explicit matching season. The player administration screen is implemented locally but depends on this unapplied migration. No registration, statistics import, availability or member dashboard is included. Recording offline consent metadata neither stores a form nor publishes statistics.

### Deployment boundary

Sandbox and production share a hosted database. Do not equate local migrations/tests with hosted state or assume migration history. Review target, backups, RLS, grants and pending migrations and obtain explicit approval before application or deployment. The new player grant lookup requires its migration before deploying dependent code; otherwise authenticated pages can fail.