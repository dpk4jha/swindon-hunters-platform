# ADR-001: Hosting Strategy - Hostinger First, Cloud Run Ready

- **Project:** Swindon Hunters Cricket Club Digital Platform
- **Domain:** swindonhunters.co.uk
- **Date:** 2026-12-18
- **Phase 0 validation:** 2026-12-19
- **Status:** Accepted, validated on Hostinger compatibility proof of concept
- **Owner:** Deepak Jha

> Historical baseline: the original preference statements and unchecked Phase 0 items below record the decision at that time. P1B-001/002/003/008 in the [decision register](../08-decision-register.md) subsequently approved Supabase PostgreSQL, Supabase Auth, Hostinger SMTP and R2 Standard for their stated Phase 1B uses. Their implementation, hosted configuration and production approvals remain separate.

## 1. Context

Swindon Hunters is building a web-first, mobile-friendly platform for three cricket teams and 40+ members, with possible future support for other clubs.

Development is led by one developer with GitHub Copilot.

The primary priorities are:

- Low recurring cost
- Low operational overhead
- Security
- Maintainability
- Scalability
- Cloud portability
- Future mobile application support

Hostinger Business Web Hosting is already paid for through January 2028.

Google Cloud Run is the preferred future deployment target if scaling, operational, or hosting requirements justify migration.

## 2. Decision

The following architectural decisions have been accepted.

1. **Use Hostinger Business Web Hosting for the initial deployment**, provided a technical proof of concept confirms that the plan can securely and reliably run the required application.

2. **Design and build for future deployment on Google Cloud Run** without rewriting core business logic.

3. Use a **modular monolith**, not microservices or Kubernetes for the MVP.

4. Prefer **Next.js, React, TypeScript and a web-first PWA**, with backend APIs suitable for future Expo mobile clients.

5. Keep application data and identity separate from the web-hosting provider.

6. **Supabase PostgreSQL and Supabase Auth are preferred**, but not yet finally approved.

7. Maintain a production-ready **Dockerfile** and reproducible build, even if Hostinger uses a native Node.js deployment mechanism.

8. Use **GitHub Actions** for build, test and deployment automation, with deployment-specific workflows and configuration.

9. Use environment-based configuration and external persistent storage.

10. Cloudflare R2 is a candidate for object storage, not an accepted decision.

## 3. Architecture Constraints for GitHub Copilot

GitHub Copilot must follow these constraints when proposing or implementing changes.

### 3.1 Application Architecture

- Keep domain and business logic independent of Hostinger, GCP and deployment tooling.
- Use a modular monolithic application architecture.
- Expose standards-based HTTP APIs.
- Build stateless HTTP services.
- Do not rely on local disk for durable uploads, sessions or application data.
- Avoid unnecessary microservices and Kubernetes complexity.
- Maintain clear separation between presentation, business logic and data access.

### 3.2 Configuration and Secrets

- Use environment variables for application configuration.
- Use a secure secret store or hosting secret facility for credentials.
- Never commit secrets to GitHub.
- Support environment-specific configuration.
- Do not hard-code hosting-provider-specific values.

### 3.3 Runtime Requirements

- Support a configurable PORT.
- Provide a health-check endpoint.
- Support graceful shutdown.
- Provide production logging.
- Avoid dependencies on persistent local filesystem storage.
- Ensure the application can run as a container.

### 3.4 Database

- Use PostgreSQL as the preferred database.
- Keep database schema and migrations version controlled.
- Avoid hosting-specific SQL assumptions.
- Use standard database connection configuration.
- Keep the database independent of the application hosting platform.

### 3.5 External Integrations

Encapsulate third-party integrations behind clear application interfaces where practical.

Examples include:

- Authentication
- Object storage
- Email
- Play-Cricket
- Payments
- Notifications

### 3.6 Security

- Enforce server-side authorisation.
- Implement role-based access control.
- Enforce club-scoped data access.
- Test cross-club isolation before enabling multiple clubs.
- Never expose credentials in application code.
- Validate Stripe payment outcomes using verified webhook events.
- Do not treat browser redirects as payment confirmation.
- Treat bank-transfer claims as pending until treasurer verification.

### 3.7 Hosting Independence

- Do not assume Hostinger shared hosting supports Docker.
- Do not assume Hostinger supports persistent processes or background workers.
- Validate supported Next.js features before implementation.
- Do not introduce GCP-only application dependencies solely to prepare for Cloud Run.

## 4. Options Considered

### Option 1: Hostinger Business Web Hosting

**Advantages**

- Reuses the existing prepaid hosting plan.
- Potentially lowest incremental hosting cost.
- Avoids introducing unnecessary cloud infrastructure.
- Suitable for initial MVP if runtime requirements are supported.

**Disadvantages**

- Runtime restrictions may apply.
- Deployment options may be limited.
- Resource restrictions require validation.
- Not all Next.js features may be supported.

**Decision:** Selected as initial hosting platform, subject to compatibility validation.

### Option 2: Google Cloud Run

**Advantages**

- Managed container runtime.
- Automatic scaling.
- Container-based deployments.
- Deployment revisions and rollback support.
- Reduced infrastructure maintenance.
- Suitable for future application growth.

**Disadvantages**

- Usage-based billing.
- Additional cloud configuration.
- Monitoring and billing controls required.
- Potential additional networking and operational costs.

**Decision:** Preferred future hosting platform.

### Option 3: AWS or Azure Managed Containers

**Advantages**

- Portable container deployment.
- Mature cloud infrastructure.
- Managed services and scaling capabilities.

**Disadvantages**

- Additional configuration.
- Additional operational complexity.
- Separate cost evaluation required.

**Decision:** Not selected for MVP.

### Option 4: VPS or Kubernetes

**Advantages**

- Greater infrastructure control.
- Flexible deployment architecture.

**Disadvantages**

- Higher operational overhead.
- More maintenance responsibility.
- Unnecessary complexity for a single developer.

**Decision:** Not selected.

## 5. Mandatory Hostinger Compatibility Proof of Concept

Before committing to full MVP implementation, demonstrate the following capabilities.

### Runtime

- [x] Supported Node.js version — Node.js 22.x confirmed.
- [x] Next.js production runtime.
- [x] Server-side rendering.
- [x] Next.js API routes — `/api/health` running successfully.
- [x] HTTPS support.

### Configuration

- [x] Secure environment variable configuration — validated in hPanel.
- [x] Secret management — hosting secret/environment mechanism is available; no production secrets are stored in Git.
- [ ] External PostgreSQL connectivity — deferred until a database provider is approved and credentials are safely configured.

### Authentication

- [ ] Authentication callbacks — deferred until Supabase/Auth provider is approved.
- [ ] Secure sessions — deferred until authentication implementation.
- [ ] Authentication integration with the selected provider — not part of Phase 0.

### Payments

- [ ] Reachable webhook endpoint — not implemented in Phase 0.
- [ ] Secure webhook signature verification — not implemented in Phase 0.
- [ ] Reliable webhook retry and idempotency handling — not implemented in Phase 0.

### Deployment

- [x] Supported deployment mechanism — native Hostinger Node.js deployment confirmed.
- [x] Application logging.
- [x] Health checks — `/api/health` returns `{ "status": "ok" }`.
- [x] Application restart behaviour.
- [x] Acceptable resource limits.

### Portability

- [x] Reproducible local application build.
- [x] Production Docker image.
- [x] Docker image compatible with Cloud Run by container standard, subject to final Cloud Run run-time validation.
- [x] No application business-logic changes required between native Hostinger runtime and container runtime.

### Fallback Decision

If the existing Hostinger plan fails a critical compatibility or security requirement, revisit the initial hosting decision before proceeding.

Do not weaken application security or functional requirements merely to force Hostinger compatibility.

## 5A. Phase 0 Validation Record (2026-12-19)

The Phase 0 Next.js web application is hosted on Hostinger Business Web Hosting and is running successfully.

The Hostinger compatibility proof of concept confirms the following:

- The hPanel Node.js application support is available.
- The Next.js framework is supported.
- Node.js 22.x is the confirmed runtime.
- The application is deployed and running successfully on Hostinger.
- HTTPS, deployment, restart behavior, environment configuration, SSH/Git/SFTP or GitHub deployment options, logs, resource limits, outbound HTTPS, proxy routing, native modules, background jobs/cron and rollback options were assessed positively.
- All 18 Hostinger capability checks recorded in `docs/hostinger-deployment.md` are positive.
- The application remains stateless and provider-independent in application business logic.
- No public DNS cutover or live production change is recorded as approved by this validation.

This validation establishes Hostinger as the working Phase 0 runtime. It does not approve production live-data integrations, paid resources, authentication, databases or payments.

## 6. Migration Strategy

Migration to Google Cloud Run should primarily involve infrastructure and deployment configuration changes.

### Migration Steps

1. Build and test the existing application container.
2. Provision Google Cloud Run.
3. Configure runtime identity and secrets.
4. Configure database and network connectivity.
5. Configure monitoring and billing alerts.
6. Deploy the same application version using environment-specific configuration.
7. Validate authentication redirects.
8. Validate external database connectivity.
9. Validate object storage.
10. Validate email integrations.
11. Validate payment webhooks.
12. Test access controls and application performance.
13. Validate backup, restore and rollback procedures.
14. Configure the custom domain.
15. Perform controlled DNS cutover.

### Migration Success Criteria

- No significant application business-logic rewrite.
- No mandatory database migration solely because hosting changes.
- Existing member accounts remain intact.
- Existing application data remains accessible.
- Authentication remains functional.
- Payment processing remains functional.
- Public URLs and SEO are preserved where possible.
- Rollback procedures are documented and tested.

The objective is minimal application code change, not zero migration effort.

Database and authentication providers do not need to change solely because web hosting changes.

## 7. Consequences and Trade-offs

### Benefits

- Reuses prepaid Hostinger hosting.
- Limits initial operating cost.
- Avoids premature infrastructure complexity.
- Preserves future cloud migration flexibility.
- Reduces application hosting vendor lock-in.
- Supports future scaling.
- Allows gradual infrastructure evolution.

### Costs and Risks

- Maintaining a Docker build adds some development effort.
- Separate deployment configuration introduces some complexity.
- Hostinger runtime limitations may force earlier migration.
- External database and storage services require separate management.
- External services may introduce additional costs.
- Backup, security and availability requirements must be managed independently.

### Accepted Trade-off

A small amount of additional development and testing effort is acceptable to preserve future hosting flexibility.

However, portability must not introduce unnecessary architectural complexity.

## 8. Migration Triggers

Reconsider migration to Google Cloud Run when:

- Hostinger performance becomes insufficient.
- Application availability requirements increase.
- Scaling requirements increase.
- Hosting restrictions prevent required features.
- Operational maintenance becomes excessive.
- Cloud Run provides a demonstrably better cost or reliability profile.
- Expansion to multiple clubs materially increases application demand.

Migration will be based on measured requirements rather than a predetermined date.

## 9. Review Triggers

Review this ADR:

- After the Hostinger proof of concept.
- Before the first production launch.
- When material hosting limitations are discovered.
- Before introducing multi-club capabilities.
- Before migrating to Google Cloud Run.

## 10. Related Documents

- docs/01-project-overview.md
- docs/02-functional-requirements.md
- docs/03-architecture.md
- docs/05-security-requirements.md
- docs/06-development-roadmap.md
- docs/08-decision-register.md
- docs/decisions/

## 11. Implementation Instructions for GitHub Copilot

For any feature, application architecture or infrastructure change:

1. Read this ADR before proposing implementation.
2. Treat the accepted hosting strategy as a binding architectural constraint.
3. Maintain Hostinger compatibility where technically feasible.
4. Preserve Google Cloud Run portability.
5. Avoid provider-specific dependencies in core business logic.
6. Maintain Docker compatibility.
7. Keep infrastructure configuration separate from application code.
8. Flag proposed changes that conflict with this ADR.
9. Request an explicit ADR amendment before introducing architectural changes that violate this decision.

## 12. Final Decision Summary

**Initial Hosting:** Hostinger Business Web Hosting

**Future Hosting:** Google Cloud Run

**Architecture:** Modular monolith

**Application Stack:** Next.js, React, TypeScript

**Database:** PostgreSQL (Supabase preferred)

**Authentication:** Supabase Auth preferred

**Containerisation:** Docker

**CI/CD:** GitHub Actions

**Primary Objective:** Minimise initial costs while preserving security, scalability, maintainability and cloud portability.

**Decision Status:** Accepted, subject to Hostinger compatibility validation.