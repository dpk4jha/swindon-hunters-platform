---
applyTo: "**/*"
---

# Swindon Hunters: GitHub Copilot Delivery Instructions

This is a repository-wide supplemental instruction. Do not replace existing `.github/copilot-instructions.md`.

## Sources of truth

Before planning or implementing features, read `.github/copilot-instructions.md`, `docs/06-development-roadmap.md`, `docs/02-functional-requirements.md`, `docs/03-architecture.md`, `docs/04-payment-workflows.md`, `docs/05-security-requirements.md`, `docs/07-design-system.md`, `docs/08-decision-register.md`, and accepted ADRs under `docs/decisions/`. If the task touches only one area, read the relevant subset plus roadmap, decision register and ADR-001. Flag conflicts, never invent decisions.

## Delivery rules

- Correct name/domain: **Swindon Hunters Cricket Club**, `swindonhunters.co.uk`.
- Hostinger first (conditional on PoC), future Cloud Run-ready. Keep business logic provider-independent; Docker portable; no microservices/Kubernetes for MVP.
- Respect **Accepted / Preferred / Provisional / Open** status. Do not treat Supabase, Cloudflare R2, auth session design or email provider as approved without confirmation.
- Implement **one phase/task at a time**, using IDs in the roadmap. Do not jump ahead or deploy live without explicit instruction.
- Never use real member data, payment details, secrets or invented official fixtures. Label test/demo data synthetic.
- Enforce server-side roles and club isolation; test negative authorisation cases.
- Stripe payment success requires verified signed webhook events and idempotency. Bank-transfer claims remain pending until treasurer verification; prevent self-approval; audit financial changes.
- Preserve WCAG 2.2 AA target, responsive PWA, public SEO, and explicit loading/empty/error/success states.
- Use official Play-Cricket data only with verified access; use official links as fallback.
- Human review is required for AI-generated public content, member communications and sensitive financial changes.

## For each implementation request

1. Summarise the story, feature IDs, scope, assumptions, dependencies and acceptance criteria.
2. List affected files, UI states, API/schema changes, role/tenant permissions and edge cases.
3. Implement the smallest working vertical slice with appropriate tests.
4. Run available lint, typecheck, unit/integration/E2E tests and build; never claim unrun tests passed.
5. Report exact commands/results, security/cost implications, manual checks, deployment and rollback steps.
6. Update documentation and task status; request an ADR change rather than silently violating accepted architecture.
7. Stop after the authorised task; no paid provisioning, production payment enablement, DNS changes or public deployment without approval.
