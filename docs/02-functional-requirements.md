# Functional requirements

## Public website — Phase 1

Public pages: Home, About, three team pages, Fixtures, Results, News and announcements, Gallery, Events, Join Us, Sponsors, Become a Sponsor, Contact, Privacy and Safeguarding.

### Confirmed 2027 team information

- Swindon Hunters: WCCL Division 4; captain Chandan; home Grittleton Cricket Ground.
- Swindon Hunters 2: WCCL Division 8; captain Anirudh; home Grittleton Cricket Ground.
- Swindon Hunters 3: WCCL Division 10; captain Sujay; home Croft Cricket Ground, Swindon.

Saturday league captain surnames, contact details and training schedules remain unconfirmed.

### Homepage

- Use the approved Swindon Hunters logo and blue-led visual system.
- Include prominent **Join the Hunters** and **Explore Our Teams** actions.
- Include a prominent **Become a Sponsor** opportunity.
- Show welcome, three teams, upcoming matches, news, gallery, events and sponsor sections.
- Recruitment copy must be inclusive of experienced, returning, new, senior and junior players.
- Junior enquiries must provide a parent/guardian route and must not imply an unconfirmed junior programme.

### Team pages

Display team name, confirmed 2027 division, captain, home ground and approved team photograph. Fixtures, results, scorecard links and player information should appear where available. Do not invent teams, player records or achievements.

### Competition formats

- Organise the Teams page with accessible, responsive tabs: Saturday League (3), T20 (1) and Indoor (1), with Saturday League selected by default. Preserve the three confirmed WCCL team details.
- **T20:** Swindon Hunters participates in the Last Man Stands (LMS) **Swindon Sunday League**, an 8-a-side amateur T20 social cricket competition in Swindon, Wiltshire, UK. Link to the [official LMS team profile](https://www.lastmanstands.com/lms-cricket-team/16119) and [league fixtures and results](https://www.lastmanstands.com/lms-cricket-league/home/1818/182).
- **Indoor:** Swindon Hunters participates in the **Swindon Indoor Cricket League**, organised by **Swindon Indoor Cricket Association (SICA)**. Captain: [Srinivas Panguluri](https://swindonhunters.play-cricket.com/player_stats/batting/7132839?rule_type_id=328); format: indoor cricket; season: winter. Croft Sports Centre, Swindon is one of the competition venues, not necessarily every match's venue. Link to the [official team profile](https://swindonhunters.play-cricket.com/Teams/253742), [competition details](https://swindonhunters.play-cricket.com/teams_comps_divisions/253742) and [organising association](https://swindonindoorca.play-cricket.com/).
- Open external competition and profile links in a new tab. Do not invent captains, divisions, rosters, fixtures, results or achievements.
- Keep competitions distinct from team participation; do not infer shared squads or duplicate player identities across competitions.

### Fixtures and results

- Present the same competition-format filters, preserving honest empty states and official external links where supplied. External links do not constitute a connected fixture feed.
- Investigate official Play-Cricket API/widget access and WCCL-approved data access.
- Do not assume API access or scrape restricted websites.
- Support fixtures by team/season and publication of opponents, dates, venues, results and official scorecard links.
- Preferred: documented official synchronisation.
- Required fallback: authorised manual fixture/result entry.
- Handle external-data and integration failures without breaking public pages.
- Report source, authentication, permissions and update behaviour before integration implementation.

## Content management — Phase 1/2

The public website must be maintainable through a secure management interface.

### News and announcements

Authors with permission must be able to create, edit, save drafts, publish/unpublish, schedule where practical, archive, categorise and upload cover images. Categories include Club Announcements, Match Reports, Team News, Player Recruitment, Events, Sponsorship and Community News. Latest approved news appears on the homepage. Synthetic examples must remain clearly labelled and must not reach the live website.

### Galleries

Administrators and captains may upload and manage multiple photographs only when explicitly authorised. Required operations: create albums, categorise, add captions, assign to matches/events, edit descriptions, publish/unpublish, delete, set a cover and control visibility. Categories include Match Day, Team Photos, Training, Club Events, Community Activities and Other. Uploads require authentication, file type/size validation, image optimisation, external persistent storage, audit history and safeguarding/consent review.

### Other managed content

Administrators may manage selected public content, team information, sponsors and manual fixture information. Captains may manage assigned team news, team galleries and relevant match content only. Treasurers receive no publishing rights unless separately assigned. All mutations require server-side authorisation and audit timestamps.

## Forms

Create Contact Us, Join the Club and Sponsorship Enquiry forms.

Requirements:

- Appropriate field validation and spam/rate controls.
- Secure submission and confirmation state.
- Restricted administrative review and status tracking.
- Deletion capability and documented retention.
- Provisional general-unresolved enquiry retention: 90 days.
- Separate justified rules for membership, safeguarding and financial records.
- Never invent or expose a production recipient email; configure it through environment settings.

## Sponsors

Create Our Sponsors, Become a Sponsor and Sponsorship Enquiry pages. Development uses clearly labelled sample records only. No fixed sponsorship prices, guaranteed exposure or audience statistics may be published until approved. Sponsor administration must support add, edit, logo upload, website link, category, remove and visibility control without code changes.

## Social and news integrations

Official links are required for Facebook, Instagram and X. Social posts may be displayed only with official embeds/APIs or manually managed links. Do not assume unrestricted access or use fragile scraping.

## Policies

Create draft Privacy, Safeguarding and photo consent/removal pages. Documents require club review before production. Include UK GDPR-aware collection purposes, privacy enquiries, access/deletion procedures, consent, child/safeguarding controls and approved photo-removal handling. Drafting policy text does not claim legal compliance.

## Member PWA

Registration/login, profile, upcoming fixtures, availability (yes/no/maybe with deadlines), team selections and notifications, personal fees/history, announcements, events and consent-based official statistics.

## Captain

View authorised availability, select XI and reserves, publish selections and track permitted fee status. Draft selection must remain private; cannot approve own unverified bank transfer claims or edit verified receipts.

## Treasurer

Fees and obligations, verified bank-transfer review, reconciliation, refunds/waivers/manual receipts and exports. Live payment functionality is separate from public website delivery.

## Administrator/editor

Member approvals, club/team roles, settings, public content, galleries and moderation.

## Integrations

Official Play-Cricket/WCCL data preferred where access is granted; Stripe hosted Checkout and signed webhooks for later finance; email for later notification; external object storage for media. Do not duplicate official scoring data unnecessarily.

## Future

Native Android/iOS via Expo, multi-club onboarding and branding, AI-assisted draft publishing with human review.

## Phase 1B — Public website functional completion

### Server-side enquiry submission

Contact Us, Join Us and Sponsorship Enquiry forms must submit to HTTPS Next.js API routes. Mailto submission is not acceptable.

Required fields:

- Full name
- Email address
- Optional mobile number with international validation
- Form-specific information
- Message
- Explicit privacy acknowledgement

Server-side requirements:

- Validate and normalise all fields.
- Reject missing consent and invalid input.
- Apply spam controls and rate limits.
- Detect duplicate submissions using a submission idempotency key and appropriate data checks.
- Persist through Supabase PostgreSQL where configured.
- Send using a provider-independent email service.
- Initialise Hostinger SMTP as `EMAIL_PROVIDER=hostinger`.
- Preserve the enquiry and record delivery status if SMTP fails.
- Retry controlledly without duplicate records or duplicate notifications.
- Return loading, success and clear error states to the visitor.

Tracked enquiry fields include submission ID, form type, name, email, optional mobile number, form-specific data, message, privacy acceptance, creation time, delivery status and update timestamp. Do not collect unnecessary personal data.

### Enquiry retention

Automatic deletion after 90 days is deferred and not implemented. Enquiries require secure storage, administrator-only access, manual deletion and future configurable retention. UK GDPR and safeguarding reviews must approve the production retention period before launch.

### News management

Administrators and assigned captains may create and manage authorised news. News supports drafts, immediate publication, scheduled publication, editing, unpublishing, archives, categories and cover images.

The UI uses Europe/London. Stored publication timestamps use UTC. Scheduling must prevent early publication and support cancellation or editing. A shared-hosting-compatible implementation must not rely on persistent background workers.

### Gallery management

Administrators and permitted captains may upload JPEG, PNG or WebP photographs up to 15 MB each, with a 20-image batch maximum. Browser optimisation is preferred, while server-side validation remains mandatory.

Process photographs to 1920px maximum longest side, convert to WebP at approximately 80–85%, generate thumbnails up to 400px, remove unnecessary EXIF/GPS metadata and do not upscale. Originals are not retained by default.

Images remain private in `Uploaded` or `Pending Review` state and require approval by one authorised administrator, club secretary or relevant captain. Approval also requires valid consent. Rejection requires a reason and support for removal and unpublishing.

### Content dashboard

The `/admin/content` area manages news, galleries, enquiries, events and sponsors. It requires Supabase Auth and server-side role checks. Captain actions are team-scoped. Treasurer/member roles receive no implicit publishing rights.
