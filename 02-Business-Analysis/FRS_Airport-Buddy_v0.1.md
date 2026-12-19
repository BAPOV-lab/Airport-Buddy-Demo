# Functional Requirements Specification (FRS)

| Field | Value |
|-------|-------|
| Project | Airport Buddy – BA Case Study |
| Document ID | FRS-001 |
| Version | 0.1 |
| Author | Lalit Chanchar |
| Related BRD | BRD-001 |
| Status | Draft |
| Date | 19-Dec-2026 |

## 1. Purpose
This document says what Airport Buddy must do. It turns the business requirements in the [BRD](BRD_Airport-Buddy_v0.1.md) into testable functions. The "Status" column also shows what the current [prototype](../04-Product-Prototype/README.md) already does.

## 2. System Overview
A mobile-first app with six modules (Home, My Flight, Checklist, Navigate, Facilities, Profile) and a first-time flyer mode. The prototype runs on sample data. Screens are listed in the [screen inventory](../04-Product-Prototype/README.md#screen-inventory).

## 3. User Roles
| Role | Description | Permissions |
|------|-------------|-------------|
| Passenger | First-time flyer, family member or senior | Add flight, use checklist, navigate, search, edit own profile |
| Content administrator (future) | Maintains verified rules, maps, facilities | Edit content with source and date; cannot see passenger data |

## 4. Functional Requirements
| ID | Module | Requirement Description | BRD Ref | User Story | Priority | Status |
|----|--------|-------------------------|---------|-----------|----------|--------|
| FR-001 | Home | The system shall show a greeting with the passenger's first name, an Add flight button, and an upcoming flight summary (or an empty state if none). | BR-001 | US-001 | Must | In prototype |
| FR-002 | Home | The system shall show preparation progress equal to ticked checklist items divided by total items. | BR-002 | US-003 | Must | In prototype |
| FR-003 | My Flight | The system shall accept flight number, travel date and a 6-character PNR. | BR-001 | US-001 | Must | In prototype |
| FR-004 | My Flight | The system shall validate each field and show a message saying what to fix. | BR-001 | US-001 | Must | In prototype |
| FR-005 | My Flight | The system shall show airline, route, times, terminal, gate and status, marked Sample or Not verified. | BR-003, BR-004 | US-002 | Must | In prototype |
| FR-006 | My Flight | The system shall show check-in instructions, a boarding pass section and boarding reminder toggles. | BR-001 | US-002 | Should | In prototype |
| FR-007 | Checklist | The system shall provide groups (ID, ticket, cabin bag, check-in bag, restricted items) whose items can be ticked and un-ticked. | BR-002 | US-003 | Must | In prototype |
| FR-008 | Checklist | The system shall update progress immediately and share it with Home. | BR-002 | US-003 | Must | In prototype |
| FR-009 | First-time mode | The system shall show one step at a time with Back, Next and a progress bar. | BR-001 | US-004 | Must | In prototype |
| FR-010 | First-time mode | The system shall adapt the steps to domestic or international flights (immigration only for international). | BR-002 | US-004 | Should | Planned (prototype shows the same 7 steps) |
| FR-011 | Baggage calculator | The system shall return cabin and check-in allowance for the chosen airline, route and class from a verified table. | BR-010 | US-005 | Must | In prototype (sample values) |
| FR-012 | Baggage calculator | If no verified data exists, the system shall show "No verified data" and point to the airline's website. | BR-010 | US-005 | Must | In prototype |
| FR-013 | Navigation | The system shall let the user choose an airport and a destination and show step-by-step directions on a map. | BR-007 | US-006 | Should | In prototype (sample map) |
| FR-014 | Navigation | The system shall let the user mark steps done and show journey progress. | BR-007 | US-006 | Should | In prototype |
| FR-015 | Facilities | The system shall provide text search and category filters that work together. | BR-007 | US-007 | Should | In prototype |
| FR-016 | Facilities | The system shall show a helpful message when nothing matches. | BR-007 | US-007 | Should | In prototype |
| FR-017 | Profile | The system shall let the user switch between English, Hindi and Tamil, with all screens in that language. | BR-005 | US-008 | Must | Partial (navigation and main headings only) |
| FR-018 | Profile | The system shall let the user edit name, age and emergency contact and pick accessibility preferences. | BR-006 | US-009 | Should | In prototype |
| FR-019 | All | The system shall display a notice wherever data is simulated or unverified. | BR-004 | US-010 | Must | In prototype |
| FR-020 | All | The system shall show a source and last-updated date for every rule or instruction. | BR-003 | US-010 | Must | Planned (production) |
| FR-021 | My Flight | The system shall offer delay and cancellation alerts only when a reliable data source is connected; otherwise the toggle is disabled with an explanation. | BR-008 | US-011 | Could | In prototype (disabled) |
| FR-022 | Profile | The system shall let the user save the current trip and list saved trips. | BR-001 | US-012 | Could | In prototype |
| FR-023 | Privacy | The system shall not collect passport or ID numbers. | BR-009 | US-009 | Must | In prototype (by design) |

## 5. Non-Functional Requirements
| ID | Category | Requirement | Measure |
|----|----------|-------------|---------|
| NFR-001 | Performance | Screens respond quickly on a mid-range phone | Target: a tap shows the next screen in under 1 second (to be measured) |
| NFR-002 | Security | Protect any stored personal data; encrypt data in transit | Security review before real data is used |
| NFR-003 | Usability / Accessibility | Mobile-first layout, readable type, sufficient contrast, visible keyboard focus, light and dark theme | Checked in UAT |
| NFR-004 | Availability | Core guidance works with an unreliable connection (offline-friendly later) | To be defined |
| NFR-005 | Privacy | Minimal data, defined retention and deletion | Legal review under DPDP Act, 2023 and 2025 Rules |
| NFR-006 | Content freshness | Every rule has a source and date | 100% before pilot |

## 6. Data Requirements
| Entity | Attributes | Source | Validation Rules |
|--------|------------|--------|-------------------|
| Passenger | Name, age, language, accessibility, emergency contact | User | Age numeric; no ID numbers |
| Flight | Number, date, PNR, airline, route, times, terminal, gate, belt, verification status | User + sample table | Flight number: 2 characters + 2 to 4 digits; PNR: 6 letters or numbers |
| Checklist item | ID, group, text, done, source, last-updated | Content team | Source required in production |
| Baggage rule | Airline, route, class, cabin kg, check-in kg, source, last-updated | Airline websites | Show only if verified |
| Place | Airport, terminal, name, type, coordinates, directions | Verified maps | Manually checked |
| Facility | Category, name, location, hours, note | Airport sources | Manually checked |
| Trip | Route, date | User | Needs a flight |

## 7. Interface Requirements
| ID | Interface | Type | Description |
|----|-----------|------|-------------|
| IR-001 | Mobile web / app screens (11 screens) | UI | See screen inventory |
| IR-002 | Flight data feed | API (future) | Live status, only after a reliable source is secured |
| IR-003 | Airport map data | Integration (future) | Verified indoor maps |

## 8. Business Rules and Validations
| ID | Rule | Applies To |
|----|------|-----------|
| BRL-001 | PNR must be exactly 6 letters or numbers | FR-004 |
| BRL-002 | Flight number is 2 characters followed by 2 to 4 digits | FR-004 |
| BRL-003 | Immigration step appears only for international flights | FR-010 |
| BRL-004 | Baggage allowance is shown only for verified combinations | FR-011, FR-012 |
| BRL-005 | Progress % = ticked items ÷ total items | FR-002, FR-008 |

## 9. Error Handling and Notifications
| Scenario | System Response | Message |
|----------|-----------------|---------|
| Flight number format wrong | Block add; focus on problem | "Enter a flight number like 6E2041." |
| No date chosen | Block add | "Choose your travel date." |
| PNR not 6 characters | Block add | "PNR must be 6 letters or numbers." |
| Unknown flight number | Add with blanks; label Not verified | "Not verified" tag |
| No baggage data | Show warning, no numbers | "No verified data for this combination. Please check the airline's website." |
| No facility match | Show hint | "Nothing found. Try another word or choose All." |
| Live data not connected | Disable alert toggle | "Alerts are off. They need a reliable live flight-data source." |

## 10. Requirements Traceability
Full matrix: [RTM_Airport-Buddy_v1.0.csv](RTM_Airport-Buddy_v1.0.csv). Example row:

| Business Objective | BRD Req | FRS Req | User Story | Test Case |
|--------------------|---------|---------|------------|-----------|
| BO-01 | BR-002 | FR-007, FR-008 | US-003 | TC-004, TC-005 |

## 11. Revision History
| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 19-Dec-2026 | Lalit Chanchar | Initial draft filled from template |
