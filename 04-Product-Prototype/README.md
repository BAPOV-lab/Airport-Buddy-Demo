# 04 – Product Prototype

## Purpose
This folder shows the **working, clickable prototype** of Airport Buddy so reviewers can see the requirements in action.

## Prototype Details
| Item | Value |
|------|-------|
| Prototype URL | Netlify `https://YOUR-SITE-NAME.netlify.app` (see [Netlify guide](NET_Deploy-to-Netlify_v1.0.md)) or GitHub Pages `https://bapov-lab.github.io/Airport-Buddy-Demo/04-Product-Prototype/app/` |
| Built with | Single-file HTML, CSS and JavaScript; AI-assisted build with Claude |
| Version / date | v1, 19-Dec-2026 |
| Access instructions | No login. On a laptop it opens inside a phone frame; on a phone it fills the screen. Tap **30s demo** on Home for an automatic walkthrough. |
| Data | All sample data (names, PNRs, gates, baggage values) is simulated and labelled in the app |

## Try it
Quickest way: on Home, use the **Try a scenario** card. Full list: [SCN_Usage-Scenarios_v1.0.md](SCN_Usage-Scenarios_v1.0.md).

1. Open the link, or open `app/index.html` in any browser.
2. Go to **Flight**, tap **Use sample**, then **Add flight**.
3. Open **Checklist** and tick items. Check the **baggage calculator** at the bottom.
4. Open **Navigate**, choose Gate and mark each step done.
5. Open **Facilities** and search "coffee". Switch language in the header.

## Screen inventory
| ID | Screen | Screenshot | Stories | Requirements |
|----|--------|-----------|---------|--------------|
| S01 | Home dashboard | [English](screenshots/SS_S01_Home-Empty_2026-12-19.png), [Hindi](screenshots/SS_S01_Home-Hindi_2026-12-19.png) | US-001, US-004, US-008 | FR-001, FR-002, FR-009, FR-017 |
| S02 | Add flight | [view](screenshots/SS_S02_Add-Flight_2026-12-19.png) | US-001 | FR-003, FR-004 |
| S03 | Flight details, check-in, boarding pass | [view](screenshots/SS_S03_Flight-Details_2026-12-19.png) | US-002 | FR-005, FR-006, FR-021 |
| S05 | Checklist | [view](screenshots/SS_S05_Checklist_2026-12-19.png) | US-003 | FR-007, FR-008 |
| S06 | Baggage calculator | [view](screenshots/SS_S06_Baggage-Calculator_2026-12-19.png) | US-005 | FR-011, FR-012 |
| S07 | Airport navigation | [view](screenshots/SS_S07_Navigation_2026-12-19.png) | US-006 | FR-013, FR-014 |
| S08 | Airport facilities | [view](screenshots/SS_S08_Facilities_2026-12-19.png) | US-007 | FR-015, FR-016 |
| S09 | Profile, saved trips, help | [view](screenshots/SS_S09_Profile_2026-12-19.png) | US-008, US-009, US-012 | FR-017, FR-018, FR-022, FR-023 |

(S04 boarding pass is part of S03 in the prototype.)

## Demo videos
- [Vertical phone-only demo (about 34 s)](video/airport-buddy-demo-vertical.mp4)
- [Wide demo with phone frame (about 35 s)](video/airport-buddy-demo.mp4)

## Known limitations of v1
| Limitation | Related requirement |
|-----------|--------------------|
| Hindi and Tamil cover navigation labels and main headings only, not all body text | FR-017 |
| First-time flyer steps are the same for domestic and international flights | FR-010 |
| No source and last-updated date on each rule yet | FR-020 |
| Map and flight data are samples; baggage values are indicative, not verified | FR-011, FR-013 |
| Data is not saved between visits | Production feature |
| Delay alerts are disabled by design until a reliable live data source exists | FR-021 |

## Design feedback log
| Date | Feedback | Source | Action |
|------|----------|--------|--------|
| 19-Dec-2026 | Show the app inside a phone frame for demonstration | Author | Done |
| 19-Dec-2026 | Use the name Lalit Chanchar for sample passenger | Author | Done |
| Pending | Usability feedback from 5 first-time flyers | Planned | Not yet gathered |

## Contribution to the BA Lifecycle
This is the **Solution Validation** stage. Feedback from real users should update [02-Business-Analysis](../02-Business-Analysis/README.md) and feed [06-Testing](../06-Testing/README.md).

## Status Checklist
- [x] Screens mapped to user stories
- [ ] Wireframes created (the prototype was built directly)
- [x] Prototype built
- [ ] Prototype URL added to main README (replace the placeholder after GitHub Pages is on)
- [ ] Feedback gathered and logged (pending)
