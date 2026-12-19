# Pega Blueprint Input (Draft)

| Field | Value |
|-------|-------|
| Status | **Proposed design. A Blueprint has NOT been generated yet.** |
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |

## Prototype link
| Item | Link | Note |
|------|------|------|
| Public prototype (Netlify) | `https://YOUR-SITE-NAME.netlify.app` | Replace after deploying. Anyone can open it. See [Netlify guide](../04-Product-Prototype/NET_Deploy-to-Netlify_v1.0.md). |
| Public prototype (GitHub Pages) | `https://bapov-lab.github.io/Airport-Buddy-Demo/04-Product-Prototype/app/` | Works once GitHub Pages is on |
| Claude-hosted preview | https://claude.ai/artifact/71tFPSyTwG6GM3twkb5awg | Private to the owner unless shared from the Share button |

Reference the prototype in Pega Blueprint as the visual and flow reference for the six modules. Test it with the [usage scenarios](../04-Product-Prototype/SCN_Usage-Scenarios_v1.0.md).

## 1. Prompt to paste into Pega Blueprint
> Build an application called Airport Buddy that helps first-time flyers in India prepare for and complete an airport journey. It is not a booking app. Passengers add a flight (flight number, travel date, PNR), receive a personalised checklist, follow first-time flyer steps, check baggage allowance, find directions inside the airport and search airport facilities. The case type is "Passenger Journey". Stages: Prepare, Check-in, Airport, Board, Arrive. Mark all simulated or unverified data clearly. Do not store passport or ID numbers. Support English, Hindi and Tamil. Personas: First-time flyer, Family with children, Senior citizen, Content administrator.

## 2. Proposed case type design
| Stage | Steps (proposed) | Related requirements |
|-------|------------------|----------------------|
| Prepare | Add flight; generate checklist; tick documents and baggage; check allowance | FR-003, FR-004, FR-007, FR-008, FR-011, FR-012 |
| Check-in | Web check-in guidance; save boarding pass | FR-006 |
| Airport | First-time flyer steps; directions; facilities | FR-009, FR-010, FR-013 to FR-016 |
| Board | Gate and boarding reminders | FR-005, FR-006 |
| Arrive | Baggage belt information | FR-005 |

## 3. Proposed data model
| Data object | Key fields |
|-------------|------------|
| Passenger | Name, age, language, accessibility, emergency contact |
| Flight | Number, date, PNR, airline, route, times, terminal, gate, verification status |
| Checklist item | Group, text, done, source, last updated |
| Baggage rule | Airline, route, class, cabin kg, check-in kg, source |
| Facility | Category, name, location, hours |

## 4. Personas and channels
| Persona | Channel | Key views |
|---------|---------|-----------|
| First-time flyer | Mobile | Home, checklist, guided steps |
| Family with children | Mobile | Checklist, facilities |
| Senior citizen | Mobile | Large text, accessibility settings |
| Content administrator | Web portal | Rule and map maintenance with source and date |

## 5. Scenario coverage in the proposed design
| Scenario (prototype) | Case type path | Rule or decision |
|----------------------|----------------|------------------|
| 1 First domestic flight | Prepare, Check-in, Airport, Board | Domestic steps |
| 2 International trip | Prepare, Check-in, Airport (adds immigration), Board, Arrive | Route type decision (FR-010) |
| 3 Unknown flight | Prepare | Verification status = Not verified; no status shown |
| 4 Senior in Hindi | Profile | Language pack; accessibility preferences; no ID numbers |
| 5 No baggage data | Prepare | Baggage rule lookup returns none: warning |

## 6. Requirement-to-Blueprint mapping
See [BP_Requirement-Mapping_v0.1.csv](BP_Requirement-Mapping_v0.1.csv). It is a plan, not evidence of a generated Blueprint.
