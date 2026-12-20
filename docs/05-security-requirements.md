# Security and privacy requirements
- UK GDPR, data minimisation, transparent privacy notices, retention/deletion process and consent for public photos/player profiles; extra care for minors and safeguarding.
- Supabase Auth and secure sessions; least-privilege role model for visitor/member/captain/editor/treasurer/admin.
- Enforce club-scoped API authorisation and PostgreSQL RLS; automated negative cross-tenant tests.
- No credentials or real member/payment data in source, prompts or synthetic fixtures; secrets in managed configuration.
- Stripe webhook signature verification, idempotency, audit logging and treasurer-only bank transfer approvals.
- Secure uploads, file type/size validation, private document access, backups and tested restoration.
- Rate limiting, input validation, dependency scanning, logs without sensitive data, incident/recovery runbook.
- Production readiness gate: test access control, reconciliation, backups, data export, monitoring and failure recovery.

## Phase 1 public website controls

### Content and gallery authorisation

- Administrators may manage authorised public content.
- Captains may manage only assigned team news, team galleries and relevant match content.
- Treasurers have no publishing authority unless separately assigned.
- Members cannot publish general public content.
- Every published, unpublished, deleted or permission-changing operation requires server-side authorization and audit metadata.

### Upload security

- Require authenticated, role-authorized uploads.
- Validate file type, size and decoded image format; reject unsafe or unsupported files.
- Store images in external persistent object storage rather than Hostinger local storage.
- Use least-privilege upload credentials and unique, non-user-controlled object keys.
- Maintain upload audit history and removability.

### Consent and safeguarding

- Require publication consent/safeguarding review before displaying child or sensitive photography.
- Support caption/description review, image removal and consent withdrawal.
- Do not expose private or restricted images through predictable public URLs.
- Draft privacy and safeguarding pages require club review before launch.

### Enquiry forms

- Validate fields server-side and protect submission endpoints with rate limits and spam controls.
- Store only the minimum enquiry data required for review and follow-up.
- Restrict administrative review; expose status and deletion operations only to authorized roles.
- Propose 90-day deletion for unresolved general enquiries as provisional policy, subject to approved separate retention rules.
- Never retain safeguarding or financial records solely under general enquiry retention.
- Configure notification recipients using secure environment settings.

### Public-data minimisation

- Do not publish captain surnames, contact details or training schedules until approved.
- Do not publish real sponsor records, achievements or fixtures unless supplied and verified.
- Clearly label synthetic records in development and prevent them from entering production datasets.

## Phase 1B secure submission and management controls

### Enquiry security

- Submit forms exclusively through authenticated TLS API routes, never mailto links.
- Validate full name, email, optional international mobile number, form data, message and privacy acknowledgement on the server.
- Enforce rate limits, spam/honeypot controls and duplicate protection.
- Store only necessary personal data and do not expose API credentials or SMTP secrets.
- Use `CLUB_CONTACT_EMAIL` and SMTP secrets exclusively in server-side environment configuration.
- Preserve persisted enquiries when email delivery fails and record controlled retry/delivery status.
- Restrict enquiry review and deletion to authorised administrators.
- Automatic 90-day deletion is not enabled until the UK GDPR retention policy is approved.

### Authentication and role controls

- Use Supabase Auth for the initial administrator and captain login flow.
- Initial administrator: `j.deep04@gmail.com`; create it only through approved Supabase setup, not with an invented password or corporate identity.
- Do not invent captain email addresses. Invitations require approved captain addresses.
- Server-side checks must cover all news, gallery, enquiry and role mutations.
- Club Secretary, administrators and permitted captains are the approved gallery reviewers.
- Captain permissions must be team-scoped and cannot override missing consent or safeguarding restrictions.

### Upload security

- Require authenticated, role-authorised uploads.
- Limit originals to 15 MB and batches to 20 images.
- Permit only JPEG, PNG and WebP; validate actual decoded content, dimensions and corruption.
- Optimise photographs to a 1920px maximum, WebP 80–85%, thumbnails up to 400px and remove EXIF/GPS metadata.
- Do not retain originals by default.
- Store private objects before publication and use short-lived upload permissions with no browser R2 credentials.
- Maintain upload and deletion audit history.

### Consent and publication approval

- Uploaded and pending images remain private.
- Require one authorised reviewer for approval: Club Secretary, Club Administrator or relevant authorised Captain.
- Record reviewer identity, decision, timestamp and rejection reason.
- Missing or disputed consent prevents approval regardless of reviewer role.
- Support unpublishing and photo-removal procedures, including children's images.

### News scheduling security

- Only authorised administrators/captains may create or edit permitted news.
- Server-side publish checks must reject publication before `scheduled_for` in UTC.
- UI and scheduling calculations must use Europe/London while storing UTC.
- Record author, publication actor and timestamps; never rely on UI state alone.

## Phase 1B activation security gates

### Supabase identity activation

- Invite `j.deep04@gmail.com` as the initial personal administrator only after the Supabase project and verification redirect settings are configured.
- Invite `captain.hunters@swindonhunters.co.uk`, `captain.hunters2@swindonhunters.co.uk` and `captain.hunters3@swindonhunters.co.uk` only after the club confirms those captain identities.
- Verify email ownership and invitation acceptance before assigning roles.
- Assign administrator and team captain roles through server-authorised role management; never grant roles solely by submitted email address.
- Preserve role and team-assignment audit history.

### Secret configuration

- Store the rotated Supabase secret under `SUPABASE_SECRET_KEY` only in server environments.
- Store SMTP credentials only in server environments.
- Store rotated R2 keys only in server environments.
- Never commit or log any secret value.

### R2 activation

- Bucket `swindon-hunters-r2` must remain private by default.
- Public delivery is not enabled until URL, consent and approval controls are validated.
- Unpublished and pending-review objects must not be retrievable through predictable public URLs.
- Old R2 credentials must be revoked and replaced before activation.

### Privacy and production activation

- Development can use synthetic personal data and synthetic photographs.
- Real enquiries or photographs must not be activated until privacy, safeguarding, photo consent/removal and retention documents are club-reviewed.
- Automatic enquiry deletion remains disabled.
