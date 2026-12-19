# Business Requirements Document (BRD)

| Field | Value |
|-------|-------|
| Project | Airport Buddy – BA Case Study |
| Document ID | BRD-001 |
| Version | 0.1 |
| Author | Lalit Chanchar |
| Reviewer / Approver | Not yet assigned (case study) |
| Status | Draft |
| Date | 19-Dec-2026 |

## 1. Executive Summary
Airport Buddy is a mobile-first travel companion for first-time air travellers in India. It is not a booking app. It turns a flight booking into a personalised, step-by-step journey plan, with verified guidance and airport navigation wherever supported. Expected benefits are fewer avoidable mistakes, less stress and clearer guidance in the passenger's language.

## 2. Business Background and Problem Statement
Indian airports handle a large and growing number of passengers (about 42 crore movements in the latest period against 400.78 million in 2024, about 4.8% growth; 338.91 million domestic, 81.13 million international) **[Researched, re-verify before external use]**. Many are new to flying. Guidance is scattered across airline apps, airport apps, blogs and forums. A public forum thread (r/indiasocial, April 2026) shows first-timers asking for the journey in order: web check-in, entry, bag drop, security, boarding and baggage restrictions. See [problem statement](../01-Problem-Discovery/PS_Problem-Statement_v0.1.md).

## 3. Business Objectives
| ID | Objective | Success Criteria | Measure |
|----|-----------|------------------|---------|
| BO-01 | Help first-time flyers complete the airport journey without avoidable mistakes | Pilot users finish the pre-flight checklist | % of pilot users completing checklist before departure (target to be set; proposed 80%) |
| BO-02 | Give plain-language guidance in the user's language | Pilot users find guidance easy | % rating "easy to follow" (proposed 85%) |
| BO-03 | Build a trusted, source-labelled information base for one pilot airport | Every rule shows source and date | % of guidance items with named official source and date (100%) |

## 4. Scope
### 4.1 In Scope
- Six modules: Home, My Flight, Documents and Checklist, Airport Navigation, Airport Facilities, My Profile
- First-time flyer mode
- English, Hindi and Tamil interface
- Baggage allowance calculator using verified data only
- One pilot airport with manually verified content
- Clear labelling of simulated, estimated or unverified information

### 4.2 Out of Scope
- Flight booking or payments
- Storing passport or ID numbers
- Live queue times and live gate changes (until reliable data access exists)
- Turn-by-turn indoor navigation
- Disruption alerts without a reliable data source

## 5. Stakeholders
See [Stakeholder Analysis](../01-Problem-Discovery/STK_Stakeholder-Analysis_v1.0.md).

## 6. Business Requirements
| ID | Requirement | Objective Ref | Priority | Source | Status |
|----|-------------|---------------|----------|--------|--------|
| BR-001 | Guide a passenger through the full journey (prepare, airport, boarding, arrival) in plain language | BO-01, BO-02 | Must | Forum thread, gap analysis | Proposed |
| BR-002 | Personalise the checklist to the passenger's flight (domestic or international) | BO-01 | Must | Gap analysis | Proposed |
| BR-003 | Show source and last-updated time for every rule | BO-03 | Must | Risk R-01, R-05 | Proposed |
| BR-004 | Clearly mark simulated, estimated or unverified information | BO-03 | Must | Risk R-05 | Proposed |
| BR-005 | Support English, Hindi and Tamil at launch, more languages later | BO-02 | Must | Target users | Proposed |
| BR-006 | Support seniors, families and accessibility needs through profile preferences | BO-02 | Should | Target users | Proposed |
| BR-007 | Provide airport maps and facility search, verified for one airport first | BO-03 | Should | Risk R-04 | Proposed |
| BR-008 | Offer live flight alerts only after a reliable data source is connected | BO-03 | Could | Risk R-02 | Proposed |
| BR-009 | Minimise personal data and review compliance with the DPDP Act, 2023 and the 2025 Rules | BO-03 | Must | Risk R-03 | Proposed |
| BR-010 | Show baggage allowance only where verified data exists | BO-03 | Must | Risk R-01 | Proposed |

## 7. Business Rules
| ID | Rule | Source |
|----|------|--------|
| RULE-01 | Official airline, airport and government sources override anything in the app | Risk R-01 |
| RULE-02 | Booking-specific questions are directed to the airline | Risk R-01 |
| RULE-03 | Passport and ID numbers are not collected in the MVP | Risk R-03 |
| RULE-04 | Passengers are told to follow airport staff and official announcements | Risk R-05 |

## 8. Assumptions
| ID | Assumption | Owner | Validated? |
|----|------------|-------|------------|
| A-01 | First-timers want a guided sequence | BA | No |
| A-02 | Showing sources builds trust | BA | No |
| A-03 | One airport's rules can be kept up to date by hand | BA | No |
(Full list in the [assumptions and risks log](../01-Problem-Discovery/RSK_Assumptions-and-Risks_v1.0.md).)

## 9. Constraints
| ID | Constraint | Type |
|----|------------|------|
| C-01 | No access to live airport or airline data in the MVP | Technical |
| C-02 | Passenger data must follow India's DPDP Act, 2023 and the 2025 Rules | Regulatory |
| C-03 | Content must be verified against official sources | Regulatory |

## 10. Dependencies
| ID | Dependency | Owner | Impact if Not Met |
|----|------------|-------|--------------------|
| D-01 | Access to official baggage and airport rules for the pilot airport | BA | Guidance cannot be marked verified |
| D-02 | Licence or partnership for live flight or airport data | Product owner | No live alerts or queue times |
| D-03 | Legal and privacy review | Legal adviser | Cannot handle real passenger data |

## 11. Risks
Six risks are analysed in [RSK_Assumptions-and-Risks_v1.0.md](../01-Problem-Discovery/RSK_Assumptions-and-Risks_v1.0.md): incorrect instructions, no real-time data, privacy and cybersecurity, indoor navigation accuracy, liability and trust, weak commercial model.

## 12. Success Metrics / KPIs
| KPI | Baseline | Target | Measurement Method |
|-----|----------|--------|--------------------|
| Checklist completion before departure | Not measured | To be set after pilot | In-app progress |
| First-time flyer steps completed | Not measured | To be set | In-app step tracking |
| Guidance rated easy to follow | Not measured | Proposed 85% | Short survey |
| Guidance items with source and date | 0% (prototype) | 100% for pilot airport | Content audit |

## 13. Approval
| Name | Role | Signature / Date |
|------|------|-------------------|
| Pending | Product owner | Not signed |

## 14. Revision History
| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 19-Dec-2026 | Lalit Chanchar | Initial draft filled from template |
