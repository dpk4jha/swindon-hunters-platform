# Design system brief

**Status:** Approved design direction; exact palette values require accessibility verification.  
**Baseline:** 2026-12-19  
**Brand asset:** `C:\scripts\hunter\images\shcc-logo.jpg` — final approved JPEG  
**Detailed proposal:** `docs/phase-1-design-proposal.md`

## Brand direction

- Mobile-first, modern, premium and approachable community-cricket identity.
- Blue is dominant. The approved red accent is restricted to important buttons, highlights, selected navigation indicators and small decorative accents.
- Use suitable white, pale blue, navy and neutral surfaces for calm, readable layouts.
- Preserve the original logo proportions and clear space. Do not redesign or recolour it.
- PNG/SVG variants may be generated only without changing the approved logo. The original JPEG remains authoritative. Do not represent a raster-to-SVG conversion as a true vector.
- Generate a favicon from the approved logo where appropriate.

## Proposed colour tokens

| Token | Proposed value | Use |
|---|---:|---|
| `--club-navy` | `#0B1F3A` | Main text, dark areas, footer |
| `--club-blue` | `#123B78` | Primary brand surfaces and navigation |
| `--club-blue-strong` | `#0A4FA3` | Primary blue buttons and links |
| `--club-blue-soft` | `#EAF2FB` | Pale section/card backgrounds |
| `--club-sky` | `#6FA7D8` | Secondary accents only |
| `--club-red` | `#D72B34` | Limited important accent actions |
| `--club-white` | `#FFFFFF` | Main and card surfaces |
| `--club-ink` | `#172033` | Accessible body text |
| `--club-muted` | `#64748B` | Secondary text only after contrast testing |
| `--club-border` | `#D8E1EC` | Dividers and card boundaries |

Final hex values must be contrast-tested against both text and surface combinations. Normal text uses at least 4.5:1 contrast and large text/UI boundaries use at least 3:1. Avoid red for general body copy or excessive calls to action.

## Typography

- Headings: **Manrope**
- Body and UI: **Inter**
- Implement through `next/font/google`, variable fonts where practical and system fallbacks.
- Homepage hero: 48–64px desktop / 32–40px mobile.
- Page headings: 36–40px desktop / 28–32px mobile.
- Section headings: 24–30px desktop / 22–26px mobile.
- Body: 16px with approximately 1.6 line height.
- Navigation: 14–16px, 500–600 weight.
- Buttons: 14–16px, 600 weight.
- Financial figures: Inter, 500–700 weight, tabular numerals.

## Homepage structure

1. Cricket hero with approved club title and recruitment copy.
2. Welcome and confirmed club growth context.
3. Upcoming matches.
4. Three team cards using the 2027 confirmed information.
5. Latest news.
6. Photo gallery.
7. Upcoming events.
8. Sponsor recognition and **Become a Sponsor**.
9. **Join the Hunters** player recruitment panel.
10. Sponsorship opportunity panel.
11. Footer with official social links, contact, privacy and safeguarding.

## Spacing and surfaces

- 4px/8px spacing scale.
- 12–20px card radius where appropriate.
- Subtle borders and restrained shadows.
- Minimum 44–48px touch targets.
- Purposeful hover and motion only; support `prefers-reduced-motion`.
- Spacious layouts, strong hierarchy and modern cricket photography.

## Reusable patterns

`PageContainer`, `SectionHeader`, `Button`, `LinkButton`, `SiteHeader`, `MobileNavigation`, `SiteFooter`, `HeroSection`, `FixtureCard`, `TeamCard`, `NewsCard`, `EventCard`, `PhotoGallery`, `SponsorGrid`, `SponsorCard`, `StatusBadge`, `AccessibleFormField`, `EmptyState`, `LoadingState`, `ErrorState` and future dashboard primitives.

## Public navigation

Home, Teams, Fixtures & Results, News, Gallery, Events, Join Us, Sponsors, Become a Sponsor, About, Contact, Privacy, Safeguarding.

## Fixture presentation

Keep accessible competition and Saturday-team selectors. Fixture cards identify home and away with both a symbol and text, display `Venue TBC` when a ground is unconfirmed, and do not repeat source attribution on every card. Put WCCL attribution and official division links below the fixture list. Preserve clear empty and unavailable states.

## Member and role dashboards

Member: Dashboard, Matches, Availability, Fees, Announcements, Profile.  
Captain: Availability, Selection, Fee Status and assigned content/gallery tools.  
Treasurer: Verification Queue, Outstanding, Reconciliation, Exports, without publishing authority unless separately assigned.  
Admin: Members, Teams, Roles, Content, Galleries, Sponsors, Settings.

## Accessibility and responsiveness

- Target WCAG 2.2 AA.
- Mobile-first breakpoints and single-column layouts on compact screens.
- Keyboard-visible focus, semantic landmarks and labelled forms.
- Meaningful alt text and text alternatives for status information.
- Skip navigation and accessible collapsed mobile menus.
- Gallery, fixture and sponsor grids adapt across breakpoints.
- Do not rely on colour alone for status or validation.

## Synthetic content rule

Synthetic teams, fixtures, news, sponsors and photographs must remain clearly labelled and must not represent genuine club information on the live website.

## Primary web logo

- Use `public/images/swindon-hunters-logo-512.webp` in public Next.js components through `next/image`.
- Preserve the logo aspect ratio and transparency.
- Do not crop or stretch the logo.
- Do not load the original 2 MB PNG or the JPEG public copy in public pages.
- The original approved image remains the authoritative source asset.
