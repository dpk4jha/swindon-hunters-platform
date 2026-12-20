# Phase 1 visual design proposal

**Status:** Approved direction; implementation remains authorisation-gated  
**Baseline:** 2026-12-19  
**Brand asset:** `C:\scripts\hunter\images\shcc-logo.jpg` — final approved JPEG

## 1. Visual direction

- Mobile-first, modern and premium cricket identity based on the supplied Swindon Hunters logo.
- Professional, approachable and energetic, while remaining calm and readable.
- Blue is dominant. Red is limited to important buttons, highlights, selected navigation indicators and small decorative accents.
- Preserve the original logo proportions and clear space. Do not redesign or recolour it.
- Do not claim any transparent or SVG derivative is a true vector unless properly vectorised. The original JPEG remains the authoritative source.

## 2. Approved visual system

| Token | Proposed value | Use |
|---|---:|---|
| `--club-navy` | `#0B1F3A` | Main text, dark areas, footer |
| `--club-blue` | `#123B78` | Primary brand surfaces and navigation |
| `--club-blue-strong` | `#0A4FA3` | Primary actions and links |
| `--club-blue-soft` | `#EAF2FB` | Pale section/card backgrounds |
| `--club-sky` | `#6FA7D8` | Secondary decorative accents |
| `--club-red` | `#D72B34` | Limited important highlights and CTA accents |
| `--club-white` | `#FFFFFF` | Main/card surfaces |
| `--club-ink` | `#172033` | Accessible body text |
| `--club-muted` | `#64748B` | Secondary text after contrast testing |
| `--club-border` | `#D8E1EC` | Dividers and card boundaries |

Final Tailwind combinations require WCAG 2.2 AA verification. Normal text requires at least 4.5:1 contrast and large text/UI boundaries at least 3:1.

## 3. Typography

- Headings: **Manrope**; 800 for homepage hero, 700 for page headings, 600–700 for section headings.
- Body/UI: **Inter**; 400 for body copy, 500–600 for navigation and controls.
- Financial figures use Inter, 500–700 weight and tabular numerals.
- Implement with `next/font/google`, variable fonts where practical and system fallbacks.
- Homepage hero: 48–64px desktop / 32–40px mobile.
- Page headings: 36–40px desktop / 28–32px mobile.
- Section headings: 24–30px desktop / 22–26px mobile.
- Body: 16px with approximately 1.6 line height.

## 4. Homepage layout

1. Photographic hero: approved logo, club title, recruitment message, **Join the Hunters** and **Explore Our Teams**.
2. Welcome: club growth and community purpose.
3. Upcoming matches.
4. Three 2027 team cards: Swindon Hunters Division 4, Swindon Hunters 2 Division 8, Swindon Hunters 3 Division 10.
5. Latest news.
6. Photo gallery.
7. Upcoming events.
8. Sponsor recognition and **Become a Sponsor**.
9. Player recruitment panel.
10. Sponsorship opportunity panel.
11. Footer with official social links, contact, privacy and safeguarding.

## 5. Confirmed club content

Use only supplied information. Grittleton Cricket Ground location links must be verified. Captain surnames, contact information and training schedules remain unconfirmed and must not be invented.

Recruitment: welcome experienced, returning, new, senior and junior players and families. Junior enquiries require an appropriate parent/guardian route, and no junior programme may be implied until confirmed.

## 6. Components and responsiveness

Use reusable `PageContainer`, `SectionHeader`, `Button`, `LinkButton`, `HeroSection`, `FixtureCard`, `TeamCard`, `NewsCard`, `EventCard`, `PhotoGallery`, `SponsorGrid`, `SponsorCard`, `StatusBadge`, `AccessibleFormField`, `EmptyState`, `LoadingState` and `ErrorState` components.

Use 4px/8px spacing, 44–48px touch targets, restrained card shadows and purposeful motion with reduced-motion support. Below `md`, use single-column layouts and compact navigation. Gallery and sponsor grids adapt across breakpoints.

## 7. Accessibility

Target WCAG 2.2 AA. Provide visible keyboard focus, semantic landmarks, labelled forms, meaningful alt text, skip navigation and accessible mobile-menu disclosure. Status and validation must not rely on colour alone.

## 8. Remaining implementation gates

- Exact Grittleton Cricket Ground name/location verification.
- Approved/consented photography and team imagery.
- Real sponsor data and formal sponsorship package details if any.
- Real fixture source credentials or manual fallback approval.
- Submission destination email and retention implementation details.
- Privacy/safeguarding review before production.
- External storage and authentication provider decisions are not yet approved by the public website task.
