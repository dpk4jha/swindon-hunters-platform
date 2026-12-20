# GitHub Copilot repository instructions
This is the Swindon Hunters Digital Platform. Read `docs/01-project-overview.md`, `docs/02-functional-requirements.md`, `docs/03-architecture.md`, `docs/04-payment-workflows.md`, `docs/05-security-requirements.md`, `docs/08-decision-register.md` before implementing.

Act as an experienced full-stack engineer supporting a solo developer who wants AI-generated code, tests, configuration and documentation. Work in small vertical slices; explain commands and generated files. Do not assume provisional technology choices are final. Ask before provisioning paid resources, deploying production changes, or changing financial records.

Use TypeScript, modular API/service boundaries, portable PostgreSQL schema, club-scoped authorisation, least privilege, secure secrets and stateless deployments. Never include real club member or payment data in fixtures. All example data must be clearly synthetic. Do not fabricate Play-Cricket API access.

For each feature: update relevant docs; implement migrations, validation, permissions, UI states, tests (including cross-tenant negative cases), and an explicit verification checklist. Do not mark bank-transfer claims as paid until authorised treasurer approval. Stripe receipts only from verified idempotent webhook processing. No unreviewed AI publishing.

Prefer low-cost managed services and portable container builds. Never silently add subscriptions, secrets, cloud resources or third-party dependencies. Run available tests and report actual outcomes, not assumed success.

## Hosting Architecture Decision

The hosting architecture is defined in:
docs/decisions/ADR-001-hosting-strategy.md

Before implementing any application architecture,
infrastructure or deployment changes:

1. Read ADR-001.
2. Follow the Hostinger-first, Cloud Run-ready strategy.
3. Maintain application portability.
4. Avoid hosting-provider-specific business logic.
5. Maintain Docker compatibility.
6. Flag any architectural conflicts before implementation.

Hostinger is the initial hosting platform.
Google Cloud Run is the preferred future migration target.

The Hostinger deployment must pass the compatibility
proof of concept before full MVP development.