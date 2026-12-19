# Usage Scenarios

Use these scenarios to try every important path in the prototype. On the **Home** screen, the **Try a scenario** card loads each one in a tap. All flight, gate and baggage data is simulated.

| Field | Value |
|-------|-------|
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |
| Status | Written and each button checked once after the build (by script, no JavaScript errors). Formal test execution is still pending. |

## Scenario summary

| # | Scenario | Persona | Try-a-scenario button | Requirements | Test cases |
|---|----------|---------|-----------------------|--------------|------------|
| 1 | First domestic flight | First-time flyer | First domestic flight | FR-001, FR-003, FR-005, FR-009 | TC-001, TC-003, TC-006 |
| 2 | International trip | Traveller flying abroad | International trip | FR-005, FR-010, FR-011 | TC-003, TC-007, TC-008 |
| 3 | Unknown flight number | Any user | Unknown flight | FR-005, FR-019 | TC-019 |
| 4 | Senior in Hindi | Senior citizen | Senior, Hindi | FR-017, FR-018 | TC-014, TC-015 |
| 5 | No baggage data | Any user | No baggage data | FR-012 | TC-009 |
| 6 | Reset | Tester | Reset | none | none |

## Scenario 1: First domestic flight (IndiGo 6E2041, Delhi to Mumbai)
**Story:** "I am flying for the first time and want to know what to do."
1. On Home, tap **First domestic flight**.
2. See the flight details: airline, terminal, gate, status, check-in steps and a sample boarding pass.
3. Go to **Home** and use **First-time flyer mode**: tap Next step through the 7 steps.
4. Go to **Checklist** and tick items. Watch progress go up. Return to Home to see the same percentage.
5. Go to **Navigate**, choose Gate and mark each step done.

**Expected:** every screen shows a "sample data" notice; progress matches on Home and Checklist.

## Scenario 2: International trip (Air India AI101, Delhi to London)
1. On Home, tap **International trip**.
2. See terminal 3, gate and arrival information.
3. Open **Checklist**, scroll to the baggage calculator: it is set to Air India, International, Economy.
4. Change the class to Business and compare the kilograms.

**Expected:** baggage values shown with a "confirm on the airline's website" warning.
**Known limit (DEF-002):** the first-time steps still list the same 7 steps, including immigration, for all flights.

## Scenario 3: Unknown flight number
1. On Home, tap **Unknown flight**. This adds flight XY9999, which is not in the sample table.
2. See the **Not verified** tag, blank details and status **Unknown**.

**Expected:** the app does not invent details or an on-time status.

## Scenario 4: Senior citizen, Hindi interface
1. On Home, tap **Senior, Hindi**.
2. The app switches to Hindi and opens Profile.
3. Wheelchair assistance and Priority boarding are selected.
4. Edit the emergency contact. Note there is no field for passport or ID numbers (by design).

**Expected:** navigation labels and main headings in Hindi.
**Known limit (DEF-001):** body text stays English.

## Scenario 5: No verified baggage data
1. On Home, tap **No baggage data**. It opens the calculator at SpiceJet, Domestic, Economy.
2. See the warning: no numbers, check the airline's website.
3. Switch to IndiGo to see values.

## Scenario 6: Reset
Tap **Reset** on Home to clear the flight, checklist and language.

## Manual paths without buttons
| Path | Steps | Expected |
|------|-------|----------|
| Add a flight by hand | Flight tab, enter 6E2041, a date and PNR ABC123 | Flight added |
| Wrong PNR | Enter PNR ABCDE | Message "PNR must be 6 letters or numbers." |
| Wrong flight number | Enter "12" | Message "Enter a flight number like 6E2041." |
| Missing date | Leave date empty | Message "Choose your travel date." |
| Facility search | Facilities tab, type "coffee" | Coffee Corner |
| Search with no match | Type "zzzz" | "Nothing found" message |
| Delay alerts | Flight tab | Alert toggle is disabled, with an explanation |
| Save trip | Profile tab, Save current trip | Trip appears in Saved trips |
| Demo | Home, tap 30s demo | Automatic walkthrough |
