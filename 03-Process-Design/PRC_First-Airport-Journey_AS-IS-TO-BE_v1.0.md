# AS-IS / TO-BE Process: First-Time Airport Journey

| Field | Value |
|-------|-------|
| Process Name | First-time flyer airport journey |
| Process Owner | Passenger (the person flying); app owner is the product owner |
| Version | 1.0 |
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |
| Evidence | AS-IS steps and pain points are **[Assumption]**, based on a public forum thread and desk research. Times are **[Illustrative]** and have not been measured. |

## 1. Process Overview
| Item | Detail |
|------|--------|
| Objective | Get a first-time flyer from booking to boarding with no missed step |
| Trigger | The passenger has a booked ticket |
| Inputs | Ticket or PNR, ID, baggage |
| Outputs | Passenger boarded; later, bag collected |
| Actors / Roles | Passenger, airline staff, security staff, airport staff |
| Systems Involved | Airline app or website, airport signs and screens, search engines, forums |

## 2. AS-IS Process (Current State)

```mermaid
flowchart TD
  A[Book ticket] --> B[Search blogs, forums and videos for what to do]
  B --> C[Guess documents and baggage rules]
  C --> D[Find airline site for web check-in]
  D --> E[Travel to airport]
  E --> F{Unsure about entry, bag drop or security?}
  F -- Yes --> G[Ask staff or other passengers]
  F -- No --> H[Go through security]
  G --> H
  H --> I[Look for gate on screens]
  I --> J[Board flight]
```

| Step | Actor | Activity | System / Tool | Time Taken | Pain Point |
|------|-------|----------|---------------|------------|------------|
| 1 | Passenger | Search for what to do at the airport | Search, blogs, forums | Illustrative: 30 to 60 min | PP-01, PP-02 |
| 2 | Passenger | Work out documents and baggage limits | Airline site, guesswork | Illustrative: 20 min | PP-03 |
| 3 | Passenger | Find and complete web check-in | Airline app or site | Illustrative: 15 min | PP-04 |
| 4 | Passenger | Reach the airport and find the entry | Signs | Varies | PP-05 |
| 5 | Passenger | Bag drop and security | Staff, signs | Varies | PP-05, PP-06 |
| 6 | Passenger | Find the gate and wait | Screens | Varies | PP-07 |

### AS-IS Pain Points
| ID | Pain Point | Impact | Evidence Source |
|----|------------|--------|-----------------|
| PP-01 | Advice is scattered and may be outdated | Confusion, distrust | Desk research, forum thread |
| PP-02 | No single ordered sequence | Missed steps | Forum thread |
| PP-03 | Baggage rules differ by airline and class | Fees or repacking | Assumption |
| PP-04 | Web check-in is hard to find or time | Delays at the counter | Assumption |
| PP-05 | Unsure what to do at entry, bag drop and security | Stress | Forum thread |
| PP-06 | Restricted items not known | Items removed at security | Assumption |
| PP-07 | Gate and facilities hard to locate | Rushing | Assumption |

## 3. TO-BE Process (Future State)

```mermaid
flowchart TD
  A[Open Airport Buddy and add flight] --> B[App builds personal checklist]
  B --> C[Passenger ticks documents and baggage items]
  C --> D[Check baggage allowance]
  D --> E[Web check-in guided, boarding pass saved]
  E --> F[Travel to airport with first-time flyer steps]
  F --> G[Follow map directions to check-in and security]
  G --> H[Find gate, food, lounge and washrooms]
  H --> I[Board flight]
  I --> J[Arrival: baggage belt information]
```

| Step | Actor | Activity | System / Tool | Automation? | Pain Point Addressed |
|------|-------|----------|---------------|-------------|----------------------|
| 1 | Passenger | Add flight (number, date, PNR) | Airport Buddy | Yes (details filled) | PP-01, PP-02 |
| 2 | App | Build checklist and steps | Airport Buddy | Yes | PP-02, PP-06 |
| 3 | Passenger | Tick items and watch progress | Airport Buddy | Partly | PP-03, PP-06 |
| 4 | Passenger | Check baggage allowance | Calculator | Yes | PP-03 |
| 5 | Passenger | Follow check-in steps | Airport Buddy | Partly | PP-04 |
| 6 | Passenger | Follow guided steps and map | Airport Buddy | Yes | PP-05, PP-07 |
| 7 | Passenger | Use facilities search | Airport Buddy | Yes | PP-07 |

## 4. Comparison
| Aspect | AS-IS | TO-BE | Expected Improvement |
|--------|-------|-------|----------------------|
| Number of places to look | Many (blogs, apps, forums) | One app | Estimate: far fewer sources |
| Handoffs between sources | Several | None | Estimate: simpler journey |
| Preparation time | Illustrative 60+ min | Illustrative 15 min | Not measured; test in pilot |
| User effort | High | Lower | To be measured in usability test |
| Error risk | Higher | Lower if content is verified | Depends on verified content |

*Values marked Illustrative or Estimate are not measured.*

## 5. Business Rules and Exceptions
| ID | Rule / Exception | Handling |
|----|------------------|----------|
| BR-01 | International flights add immigration | Show immigration step only when route is international |
| BR-02 | No verified baggage data | Show no numbers; direct to airline |
| BR-03 | Information is simulated | Show a clear notice |
| BR-04 | Live data unavailable | Alerts stay off and explained |

## 6. Assumptions and Open Questions
| ID | Item | Owner | Status |
|----|------|-------|--------|
| Q-01 | Which airport is the pilot? | Product owner | Open |
| Q-02 | Who maintains the verified rules? | Product owner | Open |
| Q-03 | Real AS-IS times from user interviews | BA | Open |
