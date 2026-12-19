# App Flow: Airport Buddy User Journey

```mermaid
flowchart TD
  A[Open app] --> B[Profile: language and access needs]
  B --> C[Home dashboard]
  C --> D[First-time flyer mode]
  C --> M1[My Flight]
  C --> M2[Checklist]
  C --> M3[Navigate]
  C --> M4[Facilities]
  M1 --> O1[Boarding pass and gate]
  M2 --> O2[Baggage allowance]
  M3 --> O3[Route progress]
  M4 --> O4[Facility information]
  O1 --> Z[Ready to board]
  O2 --> Z
  O3 --> Z
  O4 --> Z
```

## Use case summary
| UC | Name | Actor | Main flow | Linked stories |
|----|------|-------|-----------|----------------|
| UC-01 | Add flight | Passenger | Enter number, date, PNR; app validates and shows details | US-001, US-002 |
| UC-02 | Complete checklist | Passenger | Tick items; progress updates on Home | US-003 |
| UC-03 | Check baggage | Passenger | Choose airline, route, class; see allowance or "No verified data" | US-005 |
| UC-04 | Navigate to gate | Passenger | Choose destination; follow and tick directions | US-006 |
| UC-05 | Find facility | Passenger | Search or filter; read details | US-007 |
| UC-06 | Switch language | Passenger | Choose language; labels change | US-008 |

## Decision rules
| ID | Decision | Outcome |
|----|----------|---------|
| DR-01 | Is the flight number in the verified sample table? | Yes: details shown. No: "Not verified" tag |
| DR-02 | Is baggage data verified for this combination? | Yes: show kg. No: show warning |
| DR-03 | Is a reliable live data source connected? | Yes: alerts available. No: alerts disabled |
