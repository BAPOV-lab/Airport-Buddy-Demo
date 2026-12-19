# User Acceptance Testing (UAT)

| Field | Value |
|-------|-------|
| Project | Airport Buddy – BA Case Study |
| UAT Version | 1.0 (plan only) |
| UAT Coordinator | Lalit Chanchar |
| UAT Period | Not scheduled |
| Environment | Prototype URL in the main README |

## 1. UAT Objectives
Confirm that a first-time flyer can add a flight, finish the checklist, check baggage allowance, find the gate and understand the guidance without help.

## 2. Scope
**In scope:** Home, My Flight, Checklist, Baggage calculator, Navigation, Facilities, Language.
**Out of scope:** live data, real bookings.

## 3. UAT Participants
| Name | Role | Responsibility |
|------|------|----------------|
| To be recruited (5 people) | First-time flyers, mixed ages | Execute scenarios, give feedback |
| Lalit Chanchar | UAT coordinator | Observe, log defects |
| Product owner | Approver | Sign-off |

## 4. Entry and Exit Criteria
**Entry criteria**
- [ ] System testing completed
- [ ] UAT environment and data ready
- [ ] UAT participants briefed

**Exit criteria**
- [ ] All critical and high defects resolved or accepted
- [ ] Agreed percentage of scenarios passed (proposed: 90%)
- [ ] Sign-off obtained

## 5. UAT Scenarios
| UAT ID | Business Scenario | Linked Requirement / Story | Steps | Expected Outcome | Actual Outcome | Result | Tester | Date | Comments |
|--------|-------------------|----------------------------|-------|------------------|----------------|--------|--------|------|----------|
| UAT-001 | "I am flying for the first time; add my flight" | FR-003, US-001 | Add flight with sample button | Flight appears on Home | Enter after test | Not Run | | | |
| UAT-002 | "Am I ready to leave home?" | FR-007, FR-008, US-003 | Tick items, check progress | Progress is clear | Enter after test | Not Run | | | |
| UAT-003 | "How much can I carry?" | FR-011, FR-012, US-005 | Use calculator for two airlines | Allowance or a clear warning | Enter after test | Not Run | | | |
| UAT-004 | "Where do I go after I enter the airport?" | FR-013, FR-014, US-006 | Choose Gate and follow steps | I understand the route | Enter after test | Not Run | | | |
| UAT-005 | "Where can I get coffee?" | FR-015, US-007 | Search coffee | Result found in under 10 seconds | Enter after test | Not Run | | | |
| UAT-006 | "I prefer Hindi" | FR-017, US-008 | Switch language | I can follow the main screens | Enter after test | Not Run | | | |

## 6. UAT Summary (complete after execution)
| Metric | Value |
|--------|-------|
| Total scenarios | 6 planned |
| Passed | Not run |
| Failed | Not run |
| Blocked | Not run |
| Open defects | 3 open, 1 closed (from prototype review, see defect log) |

## 7. Issues and Defects
Record in [DEF_Defect-Log_v1.0.csv](DEF_Defect-Log_v1.0.csv). Current references: DEF-001, DEF-002, DEF-003.

## 8. UAT Sign-Off
| Name | Role | Decision | Signature | Date |
|------|------|----------|-----------|------|
| Pending | Product owner | Not yet reviewed | | |

**Conditions / Comments:** None. UAT has not started.
