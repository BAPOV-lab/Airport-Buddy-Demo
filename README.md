# Airport Buddy – BA Case Study

> A Business Analyst portfolio case study documenting the end-to-end analysis, design and validation of **Airport Buddy**, a travel companion app for first-time flyers in India.

| | |
|---|---|
| **Author** | Lalit Chanchar |
| **Role** | Business Analyst |
| **Status** | In Progress (analysis and prototype done; testing, UAT and Blueprint pending) |
| **Last Updated** | 19-Dec-2026 |
| **Working Prototype** | Netlify: `https://YOUR-SITE-NAME.netlify.app` or GitHub Pages: `https://bapov-lab.github.io/Airport-Buddy-Demo/04-Product-Prototype/app/` (replace with your real link after deploying) |
| **Pega Blueprint** | Not yet generated. A ready-to-use input is in [05-Blueprint](05-Blueprint/README.md) |

> **How to read this repository:** Content marked **[Researched]** comes from desk research. Content marked **[Assumption]** or **[Illustrative]** is a worked example that shows the BA method and has **not** been validated with real users. Nothing here claims interviews, test results or sign-offs that have not happened.

---

## 1. Project Introduction

Airport Buddy is a mobile-first travel assistance app for first-time air travellers in India. It is **not** a booking app. It turns a flight booking into a personalised, step-by-step journey plan covering preparation, check-in, security, navigation, boarding and arrival. I chose this case study because the first airport journey is a real, relatable process problem. It lets me show the full BA lifecycle, from discovery to testing and communication, on one product.

## 2. Problem Statement

First-time flyers, families with children, senior citizens and passengers who need local-language help do not know the airport sequence (web check-in, entry, bag drop, security, boarding, baggage restrictions). Guidance is scattered across airline apps, airport apps, blogs and forums, and is often outdated or not tailored to the passenger's itinerary. This can cause stress, missed steps and, at worst, a missed flight.

> **Evidence reference:** [01-Problem-Discovery](01-Problem-Discovery/README.md). The evidence so far is desk research plus one public forum thread. No primary interviews have been done yet.

## 3. Business Objectives

| ID | Objective | Success Measure (SMART) | Target |
|----|-----------|-------------------------|--------|
| BO-01 | Help first-time flyers complete the airport journey without avoidable mistakes | % of pilot users who complete the pre-flight checklist before departure | Target to be set after pilot (proposed: 80%) |
| BO-02 | Give plain-language guidance in the user's language | % of pilot users who rate the guidance "easy to follow" in a short survey | Proposed: 85% within a 3-month pilot |
| BO-03 | Build a trusted, source-labelled information base for one pilot airport | % of guidance items with a named official source and last-updated date | 100% before pilot launch |

## 4. Target Users

| User Group | Description | Key Needs | Source of Insight |
|------------|-------------|-----------|-------------------|
| First-time flyer | Adult flying for the first time, domestic or international | Step-by-step sequence, simple words | Assumption + public forum thread |
| Family with children | Parents travelling with kids | Document and baggage reminders, family facilities | Assumption |
| Senior citizen | Older traveller, may need assistance | Larger text, accessibility support, emergency contact | Assumption |
| Multilingual passenger | Prefers Hindi or another Indian language | Interface in local language | Assumption |

## 5. Proposed Solution

A mobile app with six modules and a first-time flyer mode. The user adds a flight, gets a personalised checklist and walkthrough, finds their way through a sample airport map, and searches facilities. All data in the prototype is simulated and clearly labelled. Live data (gate changes, queues, flight alerts) is deliberately left for later, until a reliable source is secured.

**In Scope:** six modules, first-time flyer mode, English/Hindi/Tamil interface, baggage calculator (verified data only), one pilot airport with manually checked content.
**Out of Scope:** booking and payments, storing passport or ID numbers, live queue times, turn-by-turn indoor navigation, disruption alerts without a reliable data source.

## 6. Application Modules

| Module | Purpose | Key Features | Priority (MoSCoW) |
|--------|---------|--------------|-------------------|
| Home Dashboard | Single starting point | Upcoming flight, preparation progress, quick links, reminders | Must |
| My Flight | Know the flight details and what to do next | Add flight, status, check-in steps, boarding pass, reminders | Must |
| Documents and Checklist | Be ready before leaving home | ID guidance, cabin and check-in baggage lists, restricted items, baggage calculator | Must |
| Airport Navigation | Find the way | Airport choice, sample map, destination chips, step directions, journey progress | Should |
| Airport Facilities | Find services | Search and category filters (food, lounge, medical, ATM, transport) | Should |
| My Profile | Personalise | Name, language, accessibility, emergency contact, saved trips, help | Should |
| First-time flyer mode | Guided walkthrough | 7-step sequence with progress | Must |

## 7. Technology and Tools Used

| Category | Tool | Used For |
|----------|------|----------|
| Prototyping | HTML, CSS, JavaScript (single-file clickable prototype) | Working prototype with sample data |
| Process Modelling | Mermaid diagrams (in Markdown) | AS-IS, TO-BE and app flow diagrams |
| Documentation | Markdown, GitHub | Version-controlled project documentation |
| Hosting | GitHub Pages | Public link for the prototype |
| AI assistance | Claude | Drafting documents, building the prototype and screen recordings |
| Low-code / Blueprinting | Pega Blueprint (planned) | Not used yet |
| Testing | Manual test cases (CSV) | Designed, not yet executed |
| Content / Social | Instagram Reels (planned) | Scripts drafted, not published |

## 8. Project Lifecycle

```
Problem Discovery → Business Analysis → Process Design → Prototype → Blueprint → Testing → Content
      (01)               (02)               (03)           (04)         (05)       (06)      (07)
```

| Phase | Folder | Outcome | Status |
|-------|--------|---------|--------|
| 1. Discover | `01-Problem-Discovery` | Problem, research, stakeholder analysis | Done (desk research) |
| 2. Analyse | `02-Business-Analysis` | BRD, FRS, user stories, acceptance criteria, gap analysis | Draft done |
| 3. Design | `03-Process-Design` | AS-IS and TO-BE process models, app flow | Draft done |
| 4. Prototype | `04-Product-Prototype` | Working prototype, screenshots, demo videos | Done (v1) |
| 5. Blueprint | `05-Blueprint` | Pega Blueprint input and mapping | Input drafted, Blueprint not generated |
| 6. Test | `06-Testing` | Test cases, UAT plan, defect log | Designed, **not executed** |
| 7. Communicate | `07-Content` | Reel scripts, LinkedIn post | Scripted, not published |

## 9. Repository Navigation

| Folder | Description | Key Files |
|--------|-------------|-----------|
| [01-Problem-Discovery](01-Problem-Discovery/README.md) | Research, problem framing, stakeholders | Problem statement, competitor analysis, stakeholder analysis, assumptions and risks |
| [02-Business-Analysis](02-Business-Analysis/README.md) | Requirements and gap analysis | BRD, FRS, user stories, acceptance criteria, gap analysis, traceability |
| [03-Process-Design](03-Process-Design/README.md) | Process mapping | AS-IS / TO-BE process, app flow |
| [04-Product-Prototype](04-Product-Prototype/README.md) | Prototype and screens | Live app, screenshots, videos, screen inventory |
| [05-Blueprint](05-Blueprint/README.md) | Pega Blueprint artefacts | Blueprint input, requirement mapping |
| [06-Testing](06-Testing/README.md) | Test and UAT artefacts | Test cases, UAT plan, defect log |
| [07-Content](07-Content/README.md) | Portfolio and social content | Reel scripts, LinkedIn post |

## 10. Working Prototype

**URL:** Netlify `https://YOUR-SITE-NAME.netlify.app` or GitHub Pages `https://bapov-lab.github.io/Airport-Buddy-Demo/04-Product-Prototype/app/`
**Scenarios to try:** [usage scenarios](04-Product-Prototype/SCN_Usage-Scenarios_v1.0.md) (also available as the **Try a scenario** card on the Home screen)
**Access notes:** No login is needed. On a laptop the app opens inside a phone frame. Tap **30s demo** on the Home screen for an automatic walkthrough. All flight data is simulated.

## 11. Pega Blueprint Reference

**Blueprint link / ID:** Not yet generated.
**Summary of what the Blueprint will cover:** a "Passenger Journey" case type with stages from preparation to arrival. See [05-Blueprint](05-Blueprint/README.md).

## 12. Document Control

| Version | Date | Author | Change Summary |
|---------|------|--------|----------------|
| 0.1 | 19-Dec-2026 | Lalit Chanchar | Repository created from template |
| 0.2 | 19-Dec-2026 | Lalit Chanchar | All folders populated with Airport Buddy content; prototype, screenshots and videos added |

---

*This repository is a portfolio case study. Do not publish confidential or personal data. All sample data (names, PNRs, gates) is fictional.*
