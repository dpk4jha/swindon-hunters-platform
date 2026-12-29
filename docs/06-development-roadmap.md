# Swindon Hunters Digital Platform: Development Roadmap and Delivery Plan

**Repository path:** `docs/06-development-roadmap.md`  
**Project:** Swindon Hunters Cricket Club | **Domain:** `swindonhunters.co.uk`  
**Owner:** Deepak Jha | **Baseline:** 2026-12-19 | **Status:** Proposed delivery plan, not a committed schedule

> **Authority:** This is the delivery plan, not a replacement for requirements or accepted architecture decisions. Read `docs/01-project-overview.md`, `docs/02-functional-requirements.md`, `docs/03-architecture.md`, `docs/04-payment-workflows.md`, `docs/05-security-requirements.md`, `docs/07-design-system.md`, `docs/08-decision-register.md`, and `docs/decisions/ADR-001-hosting-strategy.md` before implementing. If documents disagree, flag the conflict; accepted ADRs and explicit decisions govern architecture. Do not silently resolve consequential conflicts.

## 1. Vision, users and scope

Build a mobile-first, accessible public website and authenticated Progressive Web App (PWA) for one club with three WCCL teams and approximately 40+ members. User groups: visitor/prospective member, member/player, captain, treasurer, editor and club administrator. Design club-scoped data boundaries for possible future multi-club use, but implement **one club first**. Future native clients should consume reusable APIs.

**Not in initial MVP:** custom cricket scoring engine, full chat platform, AI team selection, multi-club self-service onboarding, native app-store launches. Do not invent official club colours, logos, WCCL data, member details or Play-Cricket API permissions. Use clearly labelled synthetic fixtures for tests/demos.

## 2. Decision baseline and non-negotiable constraints

| Area | Baseline | Status / constraint |
|---|---|---|
| Initial hosting | Hostinger Business Web Hosting (paid through Jan 2028) | Accepted; Phase 0 PoC validated, later feature checks remain |
| Migration target | Google Cloud Run | Accepted future target, no fixed migration date |
| Architecture | Modular monolith, stateless HTTP application | Accepted principle |
| App stack | Next.js + React + TypeScript + Tailwind; PWA | Preferred; validate versions/Hostinger support |
| API | Next.js route handlers plus reusable application/domain services | Preferred; avoid route-handler business logic |
| Database | Supabase PostgreSQL | Approved for Phase 1B; backup, restore and shared-database risks remain |
| Auth | Supabase Auth | Approved and implemented for initial administration; validate hosted settings |
| Storage | External object storage, Cloudflare R2 Standard | Approved for media; integration and activation pending |
| Online payments | Stripe hosted Checkout, verified signed webhooks | Required workflow; account/provider details to validate |
| Bank transfers | Member claim, treasurer verification, immutable/auditable receipt | Required control |
| CI/CD | GitHub Actions, tests, reproducible Docker build | Accepted principle |
| Mobile | PWA first; Expo/React Native later | Preferred/future |

**Cloud portability:** no Hostinger- or GCP-specific business logic; config/secrets from environment; Docker image supporting `PORT` and `0.0.0.0`; external database, storage and sessions; versioned migrations. Hostinger may use a native Node.js deployment. Never assume Docker, persistent workers, inbound WebSockets or unrestricted request durations on shared hosting.

## 3. Delivery approach and timeline

Assumption: one developer using GitHub Copilot, approximately **10–15 focused hours per week**, with timely content and stakeholder review. Estimates are **elapsed ranges, not commitments**, and phases may overlap only after dependency gates are met.

| Phase | Goal / release | Estimate | Dependency / exit gate |
|---|---|---|---|
| 0 | Foundation and Hostinger/Supabase PoC | 1–2 weeks | Hostinger compatibility, local + CI + Docker build, safe config |
| 1 | Public website release | 2–3 weeks | Approved content/branding, SSL, accessible public pages |
| 1B | Public website functional completion | 1 week | Phase 1 review, database/auth/storage/email validation, privacy/safeguarding review, public deployment approval |
| 2 | Member and captain operations | 3–5 weeks | Auth, RBAC, club isolation, fixtures/availability/selection tests |
| 3 | Treasurer and payments | 3–4 weeks | Verified payment flows, reconciliation, backups, security review |
| 4 | Cricket integration and engagement | 2–4 weeks | Official data access, consent, storage, editorial review |
| 5 | Production hardening and full launch | 1–2 weeks | Release checklist, restore test, accessibility, rollback |
| 6 | Native apps, multi-club, AI enhancements | Later, separately estimated | New ADRs/requirements and proven club adoption |

**Planning envelope:** approximately 12–20 weeks for phases 0–5, subject to discovery and re-estimation. A public-site-only launch can occur after phase 1; authenticated and finance capabilities have separate production gates. Do not make payments live merely because the public website is live.

## 3A. Phase 1B: Public website functional completion

Phase 1B is mandatory before Phase 2. It completes public submission, CMS, storage and publication workflows without adding membership or finance functionality.

### Phase 1B scope

1. Supabase development configuration and versioned schema.
2. Minimal administrator authentication and role assignment.
3. Contact, Join and Sponsorship enquiry API routes and React forms.
4. Hostinger SMTP adapter and delivery-status tracking.
5. News creation, editing, categorisation, cover images and Europe/London scheduling.
6. Browser/server image optimisation and Cloudflare R2 storage.
7. Gallery upload, album, category, consent, review, publication and deletion workflows.
8. `/admin/content` dashboard for news, galleries, enquiries, events and sponsors.
9. Privacy, safeguarding and photo-consent review gates.

### Approved providers

- Database: Supabase PostgreSQL.
- Authentication: Supabase Auth.
- Email: Hostinger SMTP initially; Resend retained as a provider-portable alternative.
- Storage: Cloudflare R2 Standard.
- Frontend: Next.js/React/TypeScript/Tailwind.
- Hosting: Hostinger first, Cloud Run-ready.

### Phase 1B external configuration

- `CLUB_CONTACT_EMAIL=club-contact@swindonhunters.co.uk`.
- Hostinger SMTP host, port, secure flag, username, password and from address.
- Supabase URL, anonymous key and service-role key.
- R2 account, bucket, access key, secret and approved public delivery configuration.
- Initial administrator personal email `j.deep04@gmail.com`.
- Captain email addresses remain pending.

No credential is committed or exposed to browser code. No paid resource is activated before approval.

### Implementation acceptance

- Enquiries submit via HTTPS and persist in Supabase; SMTP failures preserve records and status.
- Mobile number validation and privacy acknowledgement are enforced.
- Rate limiting and duplicate protection operate under tests.
- Draft news is private and scheduled UTC publication does not occur early.
- Gallery images remain private until approved with valid consent.
- One approved reviewer is sufficient when authorised.
- Uploads meet 15 MB/batch 20 limits and content-format validation.
- Optimised files use 1920px maximum, WebP, 80–85%, 400px thumbnails and EXIF/GPS removal where supported.
- Content mutations pass server-side role/team checks.
- Production build and test suites report actual results.

### Phase 1B validation baseline — 2026-12-20 (historical)

- Enquiry, scheduling and gallery unit tests: 34 tests passed across 9 test files.
- Lint: passed.
- TypeScript: passed.
- Production build: passed.
- `/api/enquiries`, `/admin/content` and public form routes compiled successfully.

At this baseline, live Supabase, Supabase Auth, Hostinger SMTP credentials and Cloudflare R2 configuration were pending. See the later progress update below for the current reported enquiry status.

### Phase 1B progress and review checklist — 2026-12-21 (historical)

This is the historical 21 December snapshot. Later auth, fixture and player-foundation work supersedes its statements that those capabilities are absent; see [current status](#phase-1b-current-status--2026-12-29).

**Overall: in progress; Phase 1B is not complete.** The owner reports that the enquiry form now works, following a reported remote database update and Turnstile configuration. This is a user report, not independent confirmation of every form, delivery outcome or deployment setting. No deployment, database update or live-service test was performed as part of this documentation update.

| Area | Current status and review |
|---|---|
| Public pages | Homepage, About, three team pages, fixtures/results, news, gallery, events, Join, Contact, sponsors, privacy and safeguarding routes exist. Review wording, team details, navigation, responsive layouts and accessibility. |
| Fixtures and results | Public page provides a configurable Play-Cricket link or an empty state; no official data integration is implemented. Confirm the configured link and official source permissions. |
| News and sponsors | Public pages use explicitly labelled synthetic records, not a live publishing system. Replace previews with approved material before public launch. |
| Gallery and events | Public routes currently show empty states; they do not provide managed albums or event publishing. |
| Enquiries | Contact, Join and Sponsorship forms use a server API, validation, Supabase persistence and Hostinger SMTP notification status. Owner reports the form works; independently verify all three forms, database records and email delivery with synthetic data. SMTP failure preserves the enquiry. |
| Enquiry abuse controls | Turnstile, honeypot, bounded input, shared database-backed global/email limits, duplicate detection and notification throttling are implemented. Verify the deployed configuration and abuse cases. Per-IP limiting is not enabled because proxy trust is unverified; global limits can temporarily affect legitimate visitors. |
| Notification recovery and retention | Failed or suppressed notifications are stored but are not automatically retried or summarised. An authorised manual review/recovery process and enquiry deletion/retention procedure are still required; automatic 90-day deletion is deferred. |
| Database and authentication | Versioned schema and role/RLS foundations exist; the owner reports a remote database update. Verify migration history and review RLS/grants, including profile role-update permissions, before authenticated real-data access. Supabase Auth sign-in, role assignment and authorised administration remain to be implemented and validated. |
| Content dashboard | `/admin/content` is a placeholder: news, gallery, enquiry, event and sponsor management actions are not enabled. Implement server-side role and team checks and audit for management operations. |
| News management | Scheduling validation exists as a foundation, but draft, edit, category, cover-image, publish/unpublish, archive and Europe/London scheduling workflows are not operational. |
| Media and gallery management | File-validation helpers exist, but R2 upload/storage, image optimisation, albums, batch limits, consent, review, approval, rejection, publication and deletion workflows are not operational. Validate private storage and approved reviewer permissions before use. |
| Privacy and safeguarding | Privacy and safeguarding pages are drafts; photo consent/removal needs an approved, usable process. Club review, retention approval and safeguarding approval remain outstanding. |

The previous enquiry implementation work reported lint, typecheck and build passing and 67 automated tests passing; those checks were not rerun for this documentation-only update. Live SMTP, Turnstile and remote database behaviour were not independently tested by the assistant.

Before moving to Phase 2, complete the outstanding workflows above and review each against the Phase 1B acceptance criteria. Also verify the actual proxy and edge protections, arrange secure review of failed/suppressed notifications, validate auth/storage/email/database configuration, and obtain privacy, safeguarding and public deployment approvals. See the web application's anti-spam rollout checklist for detailed security checks.

### Teams and competition progress — 2026-12-22

- The web application's current feature branch adds responsive, keyboard-operable Saturday League (3), T20 (1) and Indoor (1) tabs to Teams and corresponding filters to Fixtures & Results. Saturday is the default and the existing 2027 WCCL details are preserved.
- The T20 tab describes the LMS Swindon Sunday League and links to the supplied team profile and league page. The Indoor tab shows the supplied SICA competition, captain, winter season, competition venue and official links. Confirmed details and URLs are recorded in [functional requirements](02-functional-requirements.md#competition-formats).
- Content is currently version-controlled in the web application, with competition entries separate from the Saturday team details. No player records, rosters, fixtures, results or inferred shared squads were created; external links are not an integrated fixture feed.
- The web-app migration `202612220001_competitions.sql` proposes a separate public-read LMS league identity and was tested in an isolated local database. It has **not** been applied to the user's databases by the assistant. The website does not read the proposed table; database-backed participation/player relationships and synchronisation remain future work. Review migration history, RLS and access controls before any explicitly approved application.
- Latest team-feature validation reported lint, typecheck and build passing, 69 automated tests passing, and a 320px mobile browser check. An earlier local `npm run start` check returned missing static assets; verify and resolve that startup path before relying on it. No deployment was performed by the assistant.

Review before release:

- [ ] Check the three tabs, counts, keyboard navigation and team details on mobile and desktop.
- [ ] Verify the supplied external links and the venue wording; do not represent external pages as an integrated fixture feed.
- [ ] Review and approve any future migration separately; preserve team relationships, player identities and RLS.
- [ ] Recheck the local production startup/static asset issue and verify the actual deployment environment.

### Phase 1B current status — 2026-12-29

**Overall: in progress, not production-complete.** Implementation status below describes the checked-in/current local web-app code; hosted migration, configuration and deployment state have not been independently verified. Earlier reported owner observations of working enquiries and administrator login are not a complete current production validation.

| Area | Status and remaining work |
|---|---|
| Public pages and competitions | Responsive Saturday, T20 and Indoor selectors exist. Saturday fixtures have three team choices, home/away indicators and per-division attribution below the list. Review current content, accessibility and source links. |
| Enquiries | Server validation, Turnstile, persistence, duplicate/admission controls and SMTP delivery status are implemented. Failed/suppressed notifications have no automatic retry or completed review UI; approve and test manual recovery and retention. Per-IP limiting is not enabled. |
| Authentication and roles | Supabase email-link sign-in, secure cookies, server permission checks, audit and role/team management are implemented. Review verified-email invitation setup, hosted RLS/grants, proxy origin checks and legacy roles. `profiles.role` is deprecated. |
| Fixture sync | The WCCL adapter, admin sync/review/publish flow, audited five-minute super-admin override, confirmed-ground registry, CSV export and public published-fixture view are implemented. The sync flag defaults off. Validate written source permission and review all pending migrations before activation. |
| Fixture limitations | The earlier ±20% prior-count abort is **not implemented**: current validation warns on counts other than 18. Manual CSV/fixture import, results and scorecards are not implemented. Resolve these release requirements before treating the workflow as complete. |
| Player foundation | Player directory, offline consent metadata and team-season grants are implemented locally with `202612290003_player_foundation.sql` for review only. Do not deploy dependent code before a separately approved schema application; authenticated pages otherwise may fail. |
| Content and media | News, gallery, event and sponsor management, R2 upload/publication and enquiry review remain unimplemented; permission names or dashboard entries alone do not mean those workflows exist. |
| Later phases | Player registration, member dashboard, availability, scorecard import, statistics and finance are not part of this increment. |
| Privacy and operations | Club privacy, safeguarding, retention, evidence handling, source permission, monitoring, backup/restore and rollback reviews remain release gates. Sandbox and production share a hosted database. |

Latest player-foundation validation on 29 December: `npm run lint`, `npm run typecheck`, `npm test` (23 files, 116 tests), and `npm run build` passed. The build used an isolated copy with synthetic configuration and logged that fixtures were unavailable at the synthetic endpoint. The full migration chain and fixture/player SQL suites passed in a disposable local PostgreSQL database. These results do not verify hosted Supabase or live WCCL.

Current deployment review:

- [ ] Inspect the correct linked Supabase target and pending migrations; sandbox and production share its data. Obtain explicit approval before applying any migration, deploying or enabling sync.
- [ ] Review the fixture sync and override migrations, player-foundation migration, RLS/grants, audit and backup/restore plan. Inspect any unexpected legacy `admin` role before migrating its grants.
- [ ] Confirm the 2027 WCCL season ID and verify results links; retain fixture-page provenance for division IDs 336, 344 and 340.
- [ ] Decide the count-safeguard discrepancy and implement the authorised manual fallback.
- [ ] Add season scope to fixture/future stats checks before using season-specific captain grants, and provide an assignment-management workflow if required.
- [ ] Obtain privacy, safeguarding, offline evidence/retention and written WCCL permission approvals before real-data activation.

### Phase 1B exit gate

Do not start Phase 2 until database/auth/storage/email configuration is validated, privacy/safeguarding review is complete, and the club approves a public deployment.

### Phase 1B activation inputs (historical; revalidate)

Confirmed:

- Supabase project URL and reference.
- Initial administrator personal email.
- Captain names and mailbox addresses.
- Hostinger SMTP settings and club mailbox.
- R2 account and bucket names.
- Development-only privacy/safeguarding approval.

Activation requirements recorded at the earlier baseline (some may have since been configured; verify rather than assuming):

- Configure and rotate Supabase publishable/secret values securely.
- Apply the reviewed Phase 1B migration to Supabase explicitly.
- Invite and verify the administrator and captains.
- Configure SMTP password and send/test club notifications.
- Revoke old R2 credentials and configure rotated keys securely.
- Verify R2 private upload, optimisation and deletion behaviour.
- Complete club privacy/safeguarding production review.
- Approve a public deployment and real enquiry activation.

## 4. Complete feature inventory

### Public website (phase 1 core; phase 4 enhancements)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| PUB-01 | Homepage: club intro, join CTA, upcoming matches, latest news | 1 | Mobile-first, meaningful empty state, accurate copy |
| PUB-02 | About, club history, committee, contact details | 1 | Approved content, no invented names |
| PUB-03 | Three WCCL team pages and Saturday, T20 and Indoor competition tabs | 1 | Correct entries, accessible filters, approved details and editable data |
| PUB-04 | Fixtures, results, official scorecard links | 1 | Competition filtering, working official links; official data labelled and attributed |
| PUB-05 | Join Us enquiry form | 1 | Validation, spam controls, safe handling/retention |
| PUB-06 | Contact page/form | 1 | Validation, no email credentials in client |
| PUB-07 | News/announcements | 1 | Approved publishing workflow; public visibility rules |
| PUB-08 | Privacy, safeguarding, consent information | 1 | Club-approved UK-facing notices |
| PUB-09 | Training, grounds, venue information | 1 | Accessible directions and accurate locations |
| PUB-10 | SEO: metadata, sitemap, robots, canonical URLs | 1 | Index intended public pages only |
| PUB-11 | Match reports, league tables, scorecards/stats | 4 | Official data rights, attribution and fallback |
| PUB-12 | Galleries and player profiles | 4 | Consent, minors/safeguarding review, removals |
| PUB-13 | Events/social calendar and sponsors | 4 | Editor workflow, safe outbound links |

### Member PWA (phase 2; fee views in phase 3)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| MEM-01 | Registration, login/logout, verification, password recovery | 2 | Secure session and redirect handling |
| MEM-02 | Profile and team association | 2 | Member edits only own allowed fields |
| MEM-03 | Dashboard: upcoming fixtures, announcements | 2 | Relevant to member and team |
| MEM-04 | Availability yes/no/maybe with deadlines | 2 | Correct deadline and edit policy |
| MEM-05 | View published XI/reserves and notifications | 2 | Draft selections remain private |
| MEM-06 | View own membership/match obligations and payment history | 3 | Only own records; verified vs pending clear |
| MEM-07 | Personal official statistics and club events | 4 | Consent and source availability |
| MEM-08 | Installable mobile-first PWA | 2 | Responsive, installability tested where supported |

### Captain (phase 2; fee tracking in phase 3)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| CAP-01 | Team and authorised cross-team availability | 2 | Team-scoped permissions |
| CAP-02 | Select XI and reserves; save draft | 2 | Duplicate/invalid selection prevention |
| CAP-03 | Publish selection and notify members | 2 | Explicit publish action; audit actor/time |
| CAP-04 | Availability and selection reminders | 2 | Opt-outs and notification delivery errors |
| CAP-05 | Track match-fee obligations | 3 | Read-only status; no receipt editing/approval |

### Treasurer and finance (phase 3)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| FIN-01 | Season/team fee definitions and obligations | 3 | Correct amount, currency, allocation, audit |
| FIN-02 | Member bank-transfer declaration | 3 | Claim stays pending, no automatic receipt |
| FIN-03 | Treasurer verify/reject/request clarification | 3 | No self-approval; record actor, reason, timestamp |
| FIN-04 | Stripe Checkout and signed webhooks | 3 | Idempotency; amount/currency/club/obligation matching |
| FIN-05 | Cash/manual receipts, partial payments, waivers | 3 | Explicit permissions and balancing |
| FIN-06 | Refunds, disputes and corrections | 3 | Reversals/audit, no silent mutation |
| FIN-07 | Expected/received/outstanding dashboard | 3 | Reconciles with underlying ledger |
| FIN-08 | CSV exports, reconciliation and audit trail | 3 | Restricted access, safe export handling |

### Admin/editor (phases 1–4)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| ADM-01 | News and public content publishing | 1 | Editor permissions and approval |
| ADM-02 | Member approvals, teams, roles and club settings | 2 | Server-side authorisation, audit |
| ADM-03 | Manage fixtures/announcements/events | 2/4 | Source ownership and validation |
| ADM-04 | Gallery consent, moderation, sponsors | 4 | Consent withdrawal and safeguarding |

### Integrations and future (phases 4–6)

| ID | Feature | Phase | Acceptance focus |
|---|---|---|---|
| INT-01 | Official Play-Cricket API/widgets where access granted | 4 | Confirmed access; cache/error fallback |
| INT-02 | Transactional email, later push | 2/4/6 | Delivery, consent, rate limits |
| FUT-01 | Expo Android/iOS apps | 6 | Shared API, separate release plan |
| FUT-02 | Multi-club onboarding, branding, custom domains | 6 | Tenant isolation and security review |
| FUT-03 | AI-assisted draft reports/captions/club assistant | 6 | Human review before publication |

## 5. Prerequisites, accounts, connectivity and security

| When | Prerequisite | Validation / owner action |
|---|---|---|
| Now / 0 | GitHub repository, VS Code, GitHub Copilot access | Resolve `Language model unavailable` before Agent Mode implementation; ensure correct account/plan/network |
| 0 | Hostinger Business, Dynadot domain | Confirm active plan, DNS control, Node.js/Next.js runtime and limits; avoid early live DNS cutover |
| 0 | Node.js/npm, Git, Docker Desktop locally | `node --version`, `npm --version`, `git --version`, `docker version`; pin supported runtime |
| 0 | Hostinger web app and Git connection | Preview deployment, build/start commands, environment secrets, logs and restart behavior |
| 0/1 | Domain, SSL/TLS and HTTPS | Validate `https://swindonhunters.co.uk`, certificate renewal, redirect, secure cookies; use preview before cutover |
| 0/2 | Supabase account/project | Approved for Phase 1B; validate region, secure keys, local/Hostinger connectivity and operational limits |
| 0/2 | Database operations | Versioned migrations, RLS/server authorization, off-site backups, successful test restore; Free pausing risk |
| 1 | Club-approved content and brand assets | Logo/colours, team names/divisions, grounds, contact, policies; no fabricated official data |
| 1/2 | Email delivery provider and club mailbox | Auth confirmation/reset, SPF/DKIM/DMARC where relevant, deliverability and quotas |
| 2 | Auth configuration | Allowed origins/redirect URLs, session strategy, RBAC matrix, rate limiting |
| 3 | Stripe account in test mode | Account approval, test keys, Stripe CLI/local forwarding, public HTTPS webhook at launch, signing secret |
| 3 | Club fee policy and treasurer | Rates, concessions, bank-transfer references, reconciliation and refund authority |
| 4 | External object storage | R2 Standard approved for media; validate least-privilege keys, file size/type and private/public policy before activation |
| 4 | Play-Cricket/WCCL official access | API/widget permission and terms; links-only fallback |
| Later | GCP account and Cloud Run | Only when migration warranted; IAM, billing caps/alerts, container, DNS and rollback |

**Connectivity flows:** browser ↔ Hostinger over HTTPS; Hostinger ↔ external PostgreSQL using TLS; browser ↔ selected Auth API over HTTPS as required; server ↔ Stripe/Play-Cricket/email/storage over HTTPS; Stripe ↔ public HTTPS webhook; CI ↔ deployment provider via narrowly scoped credentials. Confirm actual egress, TLS, DNS and provider rate limits rather than assuming they work.

**Supabase Free caution:** possible inactivity pausing and no managed downloadable backups. Do not put real production finance data on an untested backup/recovery arrangement. Evaluate a paid plan or independent automated backup approach before finance go-live.

## 6. Phase execution plans and acceptance gates

### Phase 0: foundation and deployment proof of concept

**Stories:** As the sole developer, I can build, test and deploy one portable app; as an operator, I can diagnose a failed deployment without exposing secrets.

**Implementation scope:** inspect repo; create Next.js/TypeScript/Tailwind skeleton without overwriting docs; accessible placeholder homepage; `GET /api/health` returning `{ "status": "ok" }`; `.env.example`; Dockerfile/.dockerignore; GitHub Actions lint/typecheck/tests/build/image build; README; Hostinger deployment notes; basic logging. Add minimal synthetic external DB/auth connectivity checks only after provider decision and safe credential setup. **Do not build member/finance features.**

**Acceptance:** local dev works; CI green; Docker starts on configured `PORT`; no secrets committed; Hostinger SSR/API/HTTPS/deployment and outbound database connectivity tested; auth redirect feasibility confirmed; rollback path documented. If critical Hostinger limitations exist, amend ADR-001 before proceeding.

**Tests/commands (adapt to actual package scripts):** `npm ci`, `npm run lint`, `npx tsc --noEmit`, `npm test -- --run`, `npm run build`, `docker build -t swindon-hunters:phase0 .`, run container and request `/api/health`. Report skipped commands and reasons. Do not claim success without execution.

**Rollback:** feature branch/PR; revert deployment to previous known-good release; never change live DNS without an approved cutover plan.

### Phase 1: public website MVP — revised approved scope

**Stories:** Visitors can learn about the club and teams, find fixtures/results, enquire about joining or sponsoring, and read approved club content; authorised users can manage news, galleries and sponsor data after the management foundation is approved.

**Approved design:** final JPEG logo at `C:\scripts\hunter\images\shcc-logo.jpg`; blue-dominant/red-accent brand; Manrope headings and Inter UI/body via `next/font/google`; mobile-first WCAG 2.2 AA target.

**Confirmed team data for 2027:**

- Swindon Hunters — WCCL Division 4 — captain Chandan — Grittleton Cricket Ground.
- Swindon Hunters 2 — WCCL Division 8 — captain Anirudh — Grittleton Cricket Ground.
- Swindon Hunters 3 — WCCL Division 10 — captain Sujay — Croft Cricket Ground, Swindon.

Additional confirmed entries are LMS Swindon Sunday League and Swindon Indoor Cricket League, one Swindon Hunters entry each; see [competition formats](02-functional-requirements.md#competition-formats). Do not assume their squads are the Saturday first team.

Verify Grittleton Cricket Ground and published location links before launch. Saturday captain surnames, contact details and training schedules remain unconfirmed.

**Public scope:** `/`, `/about`, `/teams`, `/teams/[slug]`, `/fixtures`, `/results`, `/news`, `/news/[slug]`, `/gallery`, `/events`, `/join`, `/contact`, `/sponsors`, `/become-a-sponsor`, `/privacy`, `/safeguarding`.

**Content scope:** approved club history, inclusive player-recruitment copy, sponsorship opportunity copy, three WCCL team pages and Saturday/T20/Indoor competition entries, public social links, draft privacy/safeguarding pages and clearly labelled synthetic content until real information is supplied.

**Forms:** Contact, Join the Club and Sponsorship Enquiry. Add validation, spam/rate controls, confirmation state, restricted administrative review/status and deletion/retention support. The notification recipient remains environment-configured and unconfirmed. Propose 90-day retention for unresolved general enquiries, subject to approved separate retention rules.

**Management scope:** secure draft/publish/archive news, image/uploaded galleries, events, team information and sponsor management. Administrators receive full authorised management. Captains receive assigned team news/gallery/match permissions. Treasurers receive no publishing rights unless separately assigned. Every mutation requires server-side permission and audit metadata.

**Fixture scope:** the locally implemented WCCL fixture workflow uses controlled server-side reads and review before publication; written permission and rollout approval remain open. Investigate Play-Cricket access without assuming an API grant. Manual fallback and graceful external-service failure states remain requirements.

**Media scope:** external object storage, secure authenticated uploads, type/size validation, image optimisation, album/caption/visibility controls, consent/safeguarding review and upload audit history. R2 Standard is approved for media; private integration and production activation remain pending.

**Social scope:** publish and validate official Facebook, Instagram and X links. Use official embeds/APIs or manually managed links; do not scrape restricted social content.

**Acceptance:** final approved logo and contrast-tested palette, 2027 team details, accurate supplied history, inclusive recruitment copy, prominent join/sponsor actions, responsive gallery and sponsor presentation, secure forms, draft legal/safeguarding review gates, no fabricated sponsor/fixture/news/player data, public routes without login, metadata/sitemap/robots, keyboard and screen-reader checks, and no live finance functionality.

**Rollout gate:** content and photography review, Grittleton location verification, form destination confirmation, privacy/safeguarding review and explicit public deployment approval.

### Phase 1B: public website functional completion

**Stories:** Visitors can learn about the club and teams, find fixtures/results, enquire about joining or sponsoring, and read approved club content; authorised users can manage news, galleries and sponsor data after the management foundation is approved.

**Scope:** Supabase development configuration and versioned schema, minimal administrator authentication and role assignment, Contact/Join/Sponsorship enquiry API routes and React forms, Hostinger SMTP adapter and delivery-status tracking, news creation/editing/categorisation/cover images and Europe/London scheduling, browser/server image optimisation and Cloudflare R2 storage, gallery upload/album/category/consent/review/publication/deletion workflows, `/admin/content` dashboard for news/galleries/enquiries/events/sponsors, privacy/safeguarding/photo-consent review gates.

**Approved providers:** Database: Supabase PostgreSQL; Authentication: Supabase Auth; Email: Hostinger SMTP initially, Resend retained as a provider-portable alternative; Storage: Cloudflare R2 Standard; Frontend: Next.js/React/TypeScript/Tailwind; Hosting: Hostinger first, Cloud Run-ready.

**External configuration:** `CLUB_CONTACT_EMAIL=club-contact@swindonhunters.co.uk`; Hostinger SMTP host, port, secure flag, username, password and from address; Supabase URL, anonymous key and service-role key; R2 account, bucket, access key, secret and approved public delivery configuration; initial administrator personal email `j.deep04@gmail.com`; captain email addresses remain pending.

**Acceptance:** enquiries submit via HTTPS and persist in Supabase; SMTP failures preserve records and status; mobile number validation and privacy acknowledgement are enforced; rate limiting and duplicate protection operate under tests; draft news is private and scheduled UTC publication does not occur early; gallery images remain private until approved with valid consent; one approved reviewer is sufficient when authorised; uploads meet 15 MB/batch 20 limits and content-format validation; optimised files use 1920px maximum, WebP, 80–85%, 400px thumbnails and EXIF/GPS removal where supported; content mutations pass server-side role/team checks; production build and test suites report actual results.

### Phase 2: member, captain and admin operations

**Stories:** Members register, view fixtures and respond to availability; captains draft/publish XI and reserves; admins approve members and assign roles.

**Scope:** MEM-01–05/08, CAP-01–04, ADM-02/03. UI: `/login`, `/register`, `/dashboard`, `/matches`, `/availability`, `/selection`, `/announcements`, `/profile`, `/captain/*`, `/admin/*`. Design public/authenticated layouts separately.

**Data/API:** users/profiles, clubs, teams, memberships, roles, fixtures, availability, selections, announcements, notification events. Add `club_id` to club-owned records; version migrations; ensure authenticated, role-checked APIs; use RLS where appropriate. Use a single club seed only; negative cross-club tests with synthetic second-club records.

**Permissions:** member own profile/availability; captain assigned team and permitted cross-team view; admin role management; draft selections not visible to general members. Never rely only on hidden UI controls.

**Acceptance:** email confirmation/recovery, secure session handling, deadline behavior, no duplicate XI, explicit publish event, audit of role changes, authorization negative tests, responsive PWA. Do not introduce paid notification providers without decision.

**Rollback:** reversible deployment and forward-compatible database migration plan; never destructively roll back live member data without backup.

### Phase 3: finance and payment integrity

**Stories:** Members see fee obligations and submit bank-transfer claims; treasurer verifies real receipts and reconciles balances; members pay online through hosted Checkout.

**Scope:** FIN-01–08, MEM-06, CAP-05. UI: `/fees`, `/payments`, `/treasurer/verification`, `/treasurer/outstanding`, `/treasurer/reconciliation`, `/treasurer/exports`.

**Data/API:** `fee_definition`, `fee_obligation`, `payment_attempt`, `payment_claim`, `payment_receipt`, `allocation`, `refund`, `waiver`, `audit_event`, all club scoped. Separate unverified claims from verified receipts. Store currency/amount precisely; immutable or reversing entries for corrections. Webhook validates Stripe signature, idempotency, obligation/club/amount/currency; never trust checkout redirect as payment confirmation.

**Permissions:** member own obligations/claims; captain authorised team fee status only; treasurer verification and reconciliation; prohibit self-approval; financial exports only to authorised roles.

**Edge cases:** duplicate/replayed/out-of-order webhook; expired session; partial/overpayment; conflicting claims; refund/dispute; manual correction; concurrent verification; bank transfer with wrong reference; rejected claim.

**Acceptance:** automated ledger reconciliation and access-control tests; successful backup/restore; test-mode Stripe events; audit trace for every financial mutation; reviewed refund and exception handling; production-readiness sign-off **before live money**.

**Rollback:** stop payment acceptance safely, preserve events/ledger, reconcile before redeploy; do not erase verified receipts.

### Phase 4: cricket integrations, content and engagement

**Stories:** Visitors and members see official cricket information and approved media; editors manage galleries/events and publish reviewed match reports.

**Scope:** PUB-11–13, MEM-07, ADM-04, INT-01/02. UI: `/stats`, `/gallery`, `/events`, `/sponsors`, `/news/[slug]` as appropriate.

**API/data:** source attribution, cached external fixtures/stats, consent records, media metadata, event/news content. Use server-side integration adapter and timeout/retry/cache policy. No unofficial score replication when official links suffice.

**Acceptance:** documented Play-Cricket access; graceful external API failure; consent and removal workflow (especially minors); secure uploads; alt text; human approval of AI-generated drafts.

### Phase 5: production hardening and full club launch

**Scope:** end-to-end role journeys; WCAG 2.2 AA checks; mobile/browser tests; vulnerability/dependency scanning; rate limiting; privacy notice/retention/deletion; incident runbook; monitored health/error rates; tested off-site backups/restores; rollback rehearsal; security review; finance reconciliation; club admin training.

**Go/no-go:** no unresolved critical security defects; authorisation and cross-tenant tests pass; backups restored in test; payment ledger reconciles; HTTPS and webhooks verified; club approves content/policies; deployment owner and recovery steps documented.

### Phase 6: future expansion (not authorised by this plan)

Native Expo apps, push notifications, self-service multi-club onboarding/custom domains, advanced analytics, AI assistant and report drafting. Each requires separate requirements, cost/security review and ADR where appropriate. Cloud Run migration is triggered by measured needs, not automatically by phase number.

## 7. UX and design specification for GitHub Copilot

**Identity:** friendly community cricket, mobile-first, real approved club colours/logo only; placeholder branding must be labelled. Target WCAG 2.2 AA, keyboard navigation, contrast, touch targets, focus states and screen-reader labels.

**Public nav:** Home, Teams, Fixtures & Results, News, Gallery, Events, Join Us, About. Show only implemented destinations or mark future pages clearly; avoid broken links. Homepage hero should prioritise Join Us and upcoming fixtures.

**Member nav:** Dashboard, Matches, Availability, Fees, Announcements, Profile. **Captain:** Availability, Selection, Fee Status. **Treasurer:** Verification Queue, Outstanding, Reconciliation, Exports. **Admin:** Members, Teams/Roles, Content, Settings.

**Reusable UI:** fixture card, team card, availability status badge, fee obligation card, approval queue row, accessible form, responsive data table, gallery, confirmation dialog, toast/error banner. Every workflow must define loading, empty, error, validation and success states. Financial status labels must distinguish *pending claim*, *verified receipt*, *outstanding* and *refunded*.

**Initial screens:** (1) public homepage with hero, fixtures, three teams, news, Join Us; (2) member dashboard with next match/availability; (3) captain availability grid and draft XI; (4) treasurer verification queue with approve/reject/request clarification. Produce wireframes in code only when that phase is authorised; no fake production member/financial data.

## 8. Permissions baseline

| Operation | Visitor | Member | Captain | Treasurer | Admin/editor |
|---|---|---|---|---|---|
| Read public pages | Yes | Yes | Yes | Yes | Yes |
| Edit own profile/availability | No | Own | Own | Own | Own |
| View private team availability | No | Limited own | Assigned/permitted teams | Only if separately authorised | Explicit role |
| Draft/publish XI | No | No | Assigned teams | No unless captain | Explicit role |
| View own fees | No | Own | Own | Own | Own |
| View team fee status | No | No | Assigned teams | Club scope | Explicit role |
| Verify bank transfer | No | No | No | Yes, no self-approval | Only with explicit finance permission |
| Change fee definitions/export ledger | No | No | No | Yes | Only with explicit finance permission |
| Manage members/roles | No | No | No | No unless separately authorised | Admin |
| Publish public content | No | No | No | No unless editor | Editor/admin |

People may hold multiple roles, but sensitive operations require the corresponding explicit permission. Define exact role matrix before Phase 2 implementation.

## 9. Implementation task contract for GitHub Copilot Agent Mode

For **each** scoped story, GitHub Copilot must:

1. Read relevant docs, accepted ADRs and `.github/copilot-instructions.md`; inspect current code before editing.
2. State feature IDs, goal, assumptions, dependencies and files to create/modify.
3. Propose schema/migration, API routes, UI screens/states and permission checks; identify privacy and cost impact.
4. Implement one small vertical slice on a branch, using synthetic labelled data only.
5. Add unit, API, integration and/or end-to-end tests proportionate to risk; include negative role/tenant tests.
6. Run lint, typecheck, tests and production build; report exact commands, outcomes and unexecuted checks.
7. Document local setup, environment variable names (placeholders only), manual validation, deployment and rollback.
8. Update roadmap task status and relevant docs; do not silently change accepted decisions.
9. Stop after the authorised phase/task; do not deploy publicly, create paid resources, change DNS or enable real payments without explicit approval.

**Task completion record:** Feature ID | PR/commit | changed files | tests and evidence | security checks | manual validation | known limitations | next step.

## 10. First copy-ready Agent Mode task: Phase 0

```text
You are implementing Phase 0 of the Swindon Hunters Cricket Club platform (swindonhunters.co.uk).
Read .github/copilot-instructions.md and docs/01-project-overview.md through docs/08-decision-register.md, especially docs/06-development-roadmap.md and docs/decisions/ADR-001-hosting-strategy.md. Inspect the repository before changing anything. Accepted ADR-001: Hostinger first, Cloud Run-ready; Hostinger compatibility is still a gate. Do not silently resolve conflicting docs.

Implement ONLY a minimal Next.js/React/TypeScript/Tailwind modular-monolith foundation with a responsive accessible placeholder homepage, GET /api/health returning {"status":"ok"}, .env.example with placeholders, production Dockerfile/.dockerignore, GitHub Actions lint/typecheck/test/build checks, and local/Hostinger deployment documentation. Preserve existing docs and agent configuration. No auth, member schema, payments, real data, paid cloud resources or live DNS changes.

Portability: configurable PORT, bind 0.0.0.0, stateless app, no persistent local uploads, no embedded secrets, no provider-specific business logic. Do not assume Hostinger runs Docker; document native Node.js deployment validation.

Add tests for homepage and health endpoint. Run available lint/typecheck/tests/build and Docker build/run checks, reporting exact outcomes and skips. Document Hostinger SSR/API/SSL/secrets/logging/egress/limits and future Supabase connectivity checks. Work in a feature branch if possible; no public deployment without approval. Provide changed files, commands, test evidence, security risks, rollback and unresolved questions. Stop after Phase 0.
```

## 11. Backlog and decision governance

**Status:** Backlog → Ready → In Progress → Review → Tested → Done. A task is Done only when acceptance criteria, permissions, relevant automated tests, documentation and deployment checks pass.

**Before phase starts:** confirm prerequisites, owner approvals, current costs and any provisional provider decision. Create ADR for material new architecture choice; do not overwrite ADR-001. Record unresolved choices in `docs/08-decision-register.md`.

**Current immediate actions:**
- [ ] Review the [current Phase 1B status and deployment gates](#phase-1b-current-status--2026-12-29).
- [ ] Approve real public content, privacy/safeguarding and operating procedures.
- [ ] Confirm target environment, backup/restore, rollback, migration history and source permissions before a release.

**Document maintenance:** Update this roadmap after each accepted milestone. Keep `docs/02-functional-requirements.md` authoritative for feature behaviour, `docs/07-design-system.md` for UX detail, `docs/05-security-requirements.md` for security controls and `docs/08-decision-register.md` for decision status. Correct any lingering singular club name/domain references to **Swindon Hunters** / **swindonhunters.co.uk**.
