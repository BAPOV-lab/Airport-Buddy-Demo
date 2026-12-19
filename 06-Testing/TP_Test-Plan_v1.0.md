# Test Plan

| Field | Value |
|-------|-------|
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |
| Status | Designed. **No tests have been executed yet.** |

## 1. Approach
Manual functional testing of the prototype against the FRS, using 19 test cases in [TC_Test-Cases_v1.0.csv](TC_Test-Cases_v1.0.csv). Each case links to a requirement and a user story (see the [traceability matrix](../02-Business-Analysis/RTM_Airport-Buddy_v1.0.csv)).

## 2. Scope
In scope: all six modules, first-time mode, calculator, language switch. Out of scope: live data, performance load, security penetration testing.

## 3. Test types
Functional (happy path), Negative (invalid input), Regression (re-run after fixes).

## 4. Environment
Prototype URL from the main README, on a recent phone browser and a desktop browser. Suggested checks: Android phone, iPhone, laptop.

## 5. Entry and exit
Entry: prototype link works, test data ready. Exit: all Must test cases run, critical and high defects resolved or accepted.

## 6. Rules for recording
Enter only actual results. Leave "Actual Result" blank and status "Not Run" until a case is truly executed.

## 7. Known issues before testing
See [DEF_Defect-Log_v1.0.csv](DEF_Defect-Log_v1.0.csv): DEF-001 to DEF-003 came from review of the prototype, not from executed test cases.
