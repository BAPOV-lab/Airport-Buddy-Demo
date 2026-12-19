# Stakeholder Analysis

| Field | Value |
|-------|-------|
| Project | Airport Buddy – BA Case Study |
| Version | 1.0 |
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |

Influence and interest ratings are **[Assumption]** based on the desk research, to be validated.

## 1. Stakeholder Register

| ID | Stakeholder / Group | Role | Interest in Project | Influence | Interest | Expectations | Engagement Strategy | Communication |
|----|--------------------|------|---------------------|-----------|----------|--------------|---------------------|---------------|
| STK-01 | First-time flyers and families | End users | Easy, safe airport journey | M | H | Simple, accurate, free | Keep informed; test with pilot users | Pilot interviews, survey |
| STK-02 | Airport operator (for example DIAL, BIAL) | Source of maps, facilities, queue and operational data | Better passenger experience | H | M | Accurate use of their data, no extra load | Keep satisfied | Formal meeting, as needed |
| STK-03 | Airlines | Source of check-in, baggage rules, flight status | Fewer passenger errors at check-in | H | M | Correct rules, no misleading advice | Keep satisfied | Partnership talks if live data is needed |
| STK-04 | Airports Authority of India (AAI) | Operates many airports | Passenger services | H | M | Alignment with official services | Keep satisfied | Formal outreach later |
| STK-05 | BCAS, CISF and security stakeholders | Security procedures | Correct security guidance | H | L | No wrong security instructions | Monitor; follow official sources | Official publications |
| STK-06 | DGCA / Ministry of Civil Aviation | Regulation and passenger rights | Official guidance is followed | H | L | Accuracy, no impersonation of official advice | Monitor | Official publications |
| STK-07 | Map and flight-data providers | Data and API supply | Commercial licence | M | M | Fair usage and payment | Keep informed | Contracts, if live data is chosen |
| STK-08 | Legal and privacy advisers | Compliance | Data protection | H | M | Minimal data, clear consent | Manage closely before real data is handled | Review sessions |
| STK-09 | Product owner / BA (Lalit Chanchar) | Defines and delivers requirements | Successful case study | H | H | Clear, traceable requirements | Manage closely | Ongoing |

## 2. Power / Interest Grid

| | **Low Interest** | **High Interest** |
|---|---|---|
| **High Power** | Keep Satisfied: STK-05, STK-06 | Manage Closely: STK-08, STK-09 (also STK-02, STK-03, STK-04 once live data is planned) |
| **Low Power** | Monitor: none | Keep Informed: STK-01, STK-07 |

## 3. RACI Matrix

| Deliverable | Business Analyst | Product Owner | Legal / Privacy | Airport / Airline (later) | Pilot users |
|-------------|------------------|---------------|-----------------|---------------------------|-------------|
| BRD | R | A | C | I | C |
| FRS and user stories | R | A | C | I | C |
| Content verification | R | A | I | C | I |
| Prototype | R | A | I | I | C |
| UAT | R | A | I | I | R |
| Privacy review | C | A | R | I | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed. In this case study the BA and product owner roles are held by the author.*

## 4. Risks and Notes

| Ref | Note / Risk | Mitigation |
|-----|-------------|------------|
| 1 | Formal partnership is not needed for a basic educational guide, but is likely for live proprietary airport data | Start with static, verified guidance |
| 2 | Security-related integrations may need consultation or approvals; an ordinary public guide is different | Link to official sources, no operational integrations in the MVP |
| 3 | Real passenger or booking data needs a privacy review first | Do not store IDs or passport numbers; use sample data |
