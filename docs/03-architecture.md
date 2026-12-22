# Architecture: Swindon Hunters Digital Platform

**Project:** Swindon Hunters Cricket Club
**Website:** swindonhunters.co.uk
**Last Updated:** 2026-12-18
**Status:** Architecture baseline - hosting strategy accepted,
remaining technology decisions subject to validation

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

**Decision Status:** Accepted, conditional on Hostinger
compatibility validation.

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
| Web application | Responsive PWA | Preferred |
| Backend | Next.js API layer | Preferred |
| Database | PostgreSQL | Preferred |
| Database provider | Supabase Free | Provisional |
| Authentication | Supabase Auth | Provisional |
| Object storage | Cloudflare R2 | Provisional |
| Containerisation | Docker | Accepted principle |
| CI/CD | GitHub Actions | Accepted principle |
| Initial hosting | Hostinger | Accepted, conditional |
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

Supabase Free PostgreSQL is the preferred initial provider.

The final provider decision remains subject to validation.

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

## 7. Authentication and Authorisation

Supabase Auth is the preferred authentication provider.

Final authentication and session architecture remain open.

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

Cloudflare R2 is the preferred candidate for
persistent object storage.

The final storage provider remains open.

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

Before full MVP development, complete a Hostinger
deployment proof of concept.

Validation checklist:

- [ ] Node.js runtime compatibility
- [ ] Next.js production deployment
- [ ] Server-side rendering
- [ ] API route execution
- [ ] Environment variable support
- [ ] External PostgreSQL connectivity
- [ ] Authentication callbacks
- [ ] HTTPS support
- [ ] Stripe webhook compatibility
- [ ] Logging and error visibility
- [ ] Deployment automation
- [ ] Resource and performance limits
- [ ] Reproducible Docker build
- [ ] Cloud Run container compatibility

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
- The current Teams and Fixtures & Results tabs use static competition-format records and separate participation entries in the web application. Saturday team details remain unchanged; the T20 and indoor entries do not imply shared squads or create player records.
- A proposed, unapplied web-app migration, `202612220001_competitions.sql`, adds a separate public-read LMS league identity. The website does not yet read that table and no team-to-competition or player-to-participation relationship is implemented. Review migration history, RLS/grants and data consistency before approving any application; do not assume the migration is deployed.
- Future database-backed participation must preserve existing team-slug assignments and content permissions, represent competition and participation separately, reuse player identities, and include appropriate club-scoped authorisation and isolation tests. No database changes are authorised by this documentation update.
- Database-backed news, galleries, events, teams and sponsors are proposed behind application services rather than route-handler business logic.
- External persistent object storage is mandatory for uploaded media.
- Cloudflare R2 remains provisional and must not be assumed.
- No public route may expose private member or financial records.

### Integrations

- Play-Cricket/WCCL access must be verified and encapsulated behind a server-side adapter.
- Manual fixture entry is the required fallback.
- Form notification delivery must use environment configuration and must not embed recipient credentials or addresses in browser code.
- Social embeds/APIs should be used only when officially supported; do not add scraping.

### Public management security

- Supabase/Auth provider decisions remain provisional.
- Administrator and captain permissions must be checked on the server.
- Captain permissions must be scoped to assigned teams and approved content types.
- Uploads require authentication, MIME/size validation, image validation and external storage.
- Enquiries require restricted access, status tracking and retention controls.

## 18. Open Architecture Decisions

The following remain unresolved:

- Database provider final confirmation
- Database ORM: Prisma vs Drizzle
- Authentication session design
- Object storage provider
- Email provider
- Push notification provider
- Deployment environment separation
- Backup and restore implementation
- Application monitoring provider
- Native mobile application timeline

Hostinger versus Cloud Run is no longer an
open initial-hosting decision.

Hostinger compatibility validation remains outstanding.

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

## 16. Phase 1B Approved Platform Services

Phase 1B adds database-backed public enquiries and authorised content operations to the modular monolith.

### Supabase PostgreSQL

- Use Supabase PostgreSQL for enquiry persistence and future CMS records.
- Store club-owned records with club/role/team scope where applicable.
- Use versioned migrations and an approved ORM.
- Preserve server-side authorisation in application services even where RLS is enabled.

### Supabase Auth

- Supabase Auth is approved for initial administrator/captain authentication.
- Personal administrator identity: `j.deep04@gmail.com`.
- Captain identities remain pending and must be invited, not fabricated.
- The session layer must support future Expo/mobile clients.

### Hostinger SMTP and portability

- Initial email provider: Hostinger SMTP through `smtp.hostinger.com`, port 465 SSL/TLS or port 587 STARTTLS.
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
- Delivery status, retry state and timestamps are stored.
- Failure preserves the enquiry rather than returning it to a retry loop that duplicates data.

This architecture introduces no provider-specific business logic and does not conflict with ADR-001.

## 17. Phase 1B Activation Configuration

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