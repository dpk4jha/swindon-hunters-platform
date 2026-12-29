# Project overview
**Product:** Swindon Hunters Digital Platform  
**Domain:** swindonhunters.co.uk  
**Owner / solo developer:** Deepak Jha  
**Club:** Swindon Hunters Cricket Club, Swindon, Wiltshire, UK  
**Current scale:** Three WCCL Saturday league teams for the 2027 season, one LMS T20 entry and one indoor cricket entry; approximately 40+ members.

## Confirmed 2027 teams

| Team | WCCL division | Captain | Home ground |
|---|---|---|---|
| Swindon Hunters | 4 | Chandan | Grittleton Cricket Ground |
| Swindon Hunters 2 | 8 | Anirudh | Grittleton Cricket Ground |
| Swindon Hunters 3 | 10 | Sujay | Croft Cricket Ground, Swindon |

Saturday league captain surnames and training schedules are outstanding. Grittleton Cricket Ground's exact official spelling/location and a verifiable location link must be confirmed before publishing.

## Additional competition entries

- **T20:** One Swindon Hunters entry in the Last Man Stands (LMS) Swindon Sunday League, an 8-a-side amateur social cricket format.
- **Indoor:** One Swindon Hunters entry in the Swindon Indoor Cricket League, organised by Swindon Indoor Cricket Association (SICA). Captain: Srinivas Panguluri; season: winter. Croft Sports Centre, Swindon is one of the competition venues.

These are competition entries, not evidence that the same squad plays in each format. See [functional requirements](02-functional-requirements.md#competition-formats) for the supplied official links.

## Confirmed history

- 2025: Club began competing in the Wiltshire County Cricket League with one team in Division 5.
- 2026: The first team remained in Division 5 and a second team joined in Division 8.
- 2027: The first team was promoted to Division 4, the second team continues in Division 8, and a third team joins Division 10.

Do not add trophies, championships or individual achievements unless separately supplied and verified.

## Purpose
Create an engaging public club website, practical member-management PWA and later native apps. Help recruit players, communicate news, manage availability and team selection, publish fixtures/results, and collect and reconcile fees. Initially built voluntarily for this club, with optional future multi-club adoption.

## Constraints
Lowest practical recurring cost; existing Hostinger Business hosting through Jan 2028; one developer using GitHub Copilot; strong security and reliable payment records; simple maintenance; cloud portability and future growth.

## Current delivery status — 29 December 2026

Phase 1B is in progress. The web application implements enquiry submission, email-link authentication and role management, plus review-gated WCCL fixture synchronisation. A player and offline-consent foundation is implemented locally for review, not yet approved for hosted application. See the [roadmap status](06-development-roadmap.md#phase-1b-current-status--2026-12-29) for evidence, unimplemented work and rollout gates.

Sandbox and production share a hosted database; a database change affects both. Hosting remains Hostinger-first and Cloud Run-ready under [ADR-001](decisions/ADR-001-hosting-strategy.md). A working local feature does not imply it is deployed or approved for real data.

## Product audiences
Visitors/prospective members, registered players, captains, treasurer, club editors, committee/admins, and eventual other clubs.

## Approved public-recruitment and sponsorship direction

The public website will welcome players of different ages, backgrounds, experience levels and abilities, including experienced players, returning players, new players and junior players with a parent/guardian enquiry route. It will promote local sponsorship partnerships without publishing fixed prices or guaranteed benefits unless subsequently approved.

## Out of scope for initial MVP
Custom cricket scoring engine, full chat system, automatic AI team selection, complex multi-club onboarding, native app-store releases and live financial functionality. Live finance must remain separate from public website delivery.
