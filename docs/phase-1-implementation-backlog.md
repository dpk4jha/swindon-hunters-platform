# Phase 1 implementation backlog

**Baseline:** 2026-12-19  
**Status:** Historical initial backlog; see the [current roadmap status](06-development-roadmap.md#phase-1b-current-status--2026-12-29) for implementation progress and remaining release gates.

**Scope boundary:** Public website and authenticated public-content management only. No member PWA, finance, Stripe, payments or multi-club functionality.

## Confirmed requirements

- Final approved logo JPEG: `C:\scripts\hunter\images\shcc-logo.jpg`.
- Blue-dominant/red-accent visual direction.
- Manrope headings and Inter body/UI through `next/font/google`.
- Three 2027 WCCL Saturday teams and captains:
  - Swindon Hunters — Division 4 — Chandan — Grittleton Cricket Ground.
  - Swindon Hunters 2 — Division 8 — Anirudh — Grittleton Cricket Ground.
  - Swindon Hunters 3 — Division 10 — Sujay — Croft Cricket Ground, Swindon.
- One LMS Swindon Sunday League T20 entry and one Swindon Indoor Cricket League entry; see [competition formats](02-functional-requirements.md#competition-formats) for approved details and links.
- Approved club history for 2025–2027.
- Inclusive player-recruitment copy and a junior parent/guardian enquiry route.
- Sponsor presentation and enquiry functionality, without fixed prices or guaranteed benefits.
- News, galleries, events, team information and sponsors managed by authorised users.
- Contact, Join the Club and Sponsorship Enquiry forms.
- Privacy, safeguarding and photo-consent draft pages.
- Official Facebook, Instagram and X links.
- Play-Cricket/WCCL investigation and official-data adapter requirements.
- External storage, authenticated uploads and server-side permissions.
- WCAG 2.2 AA target and responsive mobile-first implementation.

## Ready to implement

1. Optimised logo asset and favicon.
2. Logo-led Tailwind design tokens and fonts.
3. Responsive header, navigation and footer.
4. Homepage and reusable public components.
5. About and team detail pages using confirmed 2027 content.
6. Static/version-controlled news and fixture models with labelled synthetic development data.
7. Sponsor grid with clearly labelled sample records.
8. Gallery route using approved sample data until authenticated uploads exist.
9. Events route and card components.
10. Join, contact and sponsorship pages.
11. Draft privacy and safeguarding pages.
12. SEO metadata, sitemap and robots rules.

## Requires external integration or approval

- Play-Cricket API/widget credentials and usage permissions.
- WCCL-approved data access or manual fixture maintenance.
- Database/authentication provider for content management.
- External object storage provider and least-privilege upload credentials.
- Submission delivery method and recipient email.
- Club-approved privacy, safeguarding and retention copy.
- Spam/rate-limit implementation provider and operational limits.
- Social embeds/APIs, if approved and technically available.

## Remaining club information

- Exact Grittleton Cricket Ground spelling and location link.
- Saturday league captain surnames and training schedules, where publication is approved.
- Team and cricket action photographs with publication consent.
- Real sponsor names, logos, descriptions, categories and URLs.
- Real news/fixture/event material or approval to retain synthetic samples only in development.
- Club submission recipient email and form-retention approval.

## Recommended content architecture

Use a modular monolith with version-controlled public seed content and later database-backed publishing for managed content.

### Proposed entities

- `Team`: slug, name, division, captain display name, home ground, season, published image, publish state.
- `Competition` and `Participation`: separate competition identity from club/team entry; support multiple entries and reuse player identities without assuming shared squads. Database-backed participation remains future work.
- `Fixture`: season, team, opponent, date/time, venue, competition, status, result, scorecard URL, source, source ID.
- `NewsPost`: slug, title, summary, body, category, cover image, author, draft/published/archive state, publication schedule.
- `GalleryAlbum`: title, category, description, cover image, visibility, team/event/match associations.
- `GalleryImage`: storage key, caption, display order, consent status, visibility, author, audit history.
- `Event`: title, type, date/time, venue, description, status and image.
- `Sponsor`: name, slug, description, logo storage key, website URL, category, display order, visibility.
- `EnquirySubmission`: type, validated fields, status, review notes, created/updated/deleted timestamps, retention metadata.
- `ContentAuditEvent`: entity, action, actor, timestamp and safe change summary.

Do not store sensitive identity or financial documents in public-content tables.

## Proposed API endpoints

Public read endpoints:

- `GET /api/public/teams`
- `GET /api/public/fixtures`
- `GET /api/public/news`
- `GET /api/public/events`
- `GET /api/public/gallery`
- `GET /api/public/sponsors`

Public submission endpoints:

- `POST /api/public/enquiries/contact`
- `POST /api/public/enquiries/join`
- `POST /api/public/enquiries/sponsorship`

Authorised management endpoints:

- `GET/POST/PATCH/DELETE /api/admin/news`
- `GET/POST/PATCH/DELETE /api/admin/albums`
- `POST/DELETE /api/admin/gallery-images`
- `GET/POST/PATCH/DELETE /api/admin/events`
- `GET/POST/PATCH/DELETE /api/admin/teams`
- `GET/POST/PATCH/DELETE /api/admin/sponsors`
- `GET/PATCH /api/admin/enquiries`

Application services should remain independent of Next.js route handlers and external storage/auth providers.

## Role permissions

- Visitor: read only public published content and submit validated enquiries.
- Member: read published content; no general publishing until separately implemented.
- Captain: manage assigned team news, team gallery, relevant match content and explicitly assigned permissions.
- Administrator: manage authorised club content, teams, galleries, events, news and sponsors.
- Treasurer: no public-publishing rights unless separately assigned.

Use server-side authorization on every management operation. UI hiding is not an authorization control.

## Security checklist

- Validate and normalise all form input and file metadata.
- Add spam protection, rate limiting and anti-abuse controls.
- Use external persistent object storage with least-privilege credentials.
- Validate file MIME type, size and image decoding; strip or reject unsafe metadata.
- Store media outside the public source tree and serve optimized derivatives.
- Protect private enquiry state and upload audit history.
- Add content security and outbound-link review for rich text.
- Log actor, action and timestamp without secrets or sensitive form content.
- Add consent/safeguarding review before publication of child or sensitive photography.
- Add deletion/unpublish workflows and documented retention execution.
- Do not expose provider keys in browser code or source control.

## Testing plan

- Unit tests for team/history/fixture and content model validation.
- Component tests for responsive pages and labelled synthetic states.
- Form tests for required fields, invalid values, spam/rate failures and confirmation states.
- Authorization tests for visitor/member/captain/admin/treasurer roles.
- Negative tests for other-team gallery/news access and unpublished content.
- Upload tests for invalid MIME, oversize files, duplicate names and unauthorized attempts.
- External fixture-adapter tests with mocked official responses, timeout and unavailable-source states.
- Social-link resolution tests with manual status capture.
- Accessibility tests for keyboard navigation, names, contrast, headings and form errors.
- Production build, lint, typecheck and test suite verification.

## Implementation order

1. Design tokens, fonts, logo assets and reusable page shell.
2. Homepage and confirmed static team/about content.
3. Team, news, gallery, event, sponsor and legal pages.
4. Seed data and public read models with synthetic labels in development only.
5. Contact/join/sponsor forms with secure delivery and retention metadata.
6. Authentication and database foundation if approved.
7. News/gallery/sponsor management and server-side role checks.
8. Fixture adapter/manual fallback after official source validation.
9. Accessibility, SEO, security and integration testing.
10. Club content and publication review before deployment approval.

## Public implementation definition of done

- Approved logo and blue/red visual system are used correctly.
- 2027 team names, divisions and captains are correct.
- Club history contains only supplied facts.
- Recruitment and sponsorship copy are inclusive and not overpromising.
- Official social links are validated.
- Gallery/news/sponsor features enforce server-side permissions.
- Forms are secure and submitted data is protected/reviewable/deletable.
- Draft policies are clearly labelled and not represented as approved legal advice.
- Relevant tests pass and the actual test/build results are reported.
