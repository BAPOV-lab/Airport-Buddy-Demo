# Acceptance Criteria (Given / When / Then)

Covers four key stories. Author: Lalit Chanchar. Date: 19-Dec-2026.

## US-001 Add my flight (FR-003, FR-004) · Test cases TC-001, TC-002

**Scenario 1: Valid flight**
- **Given** I am on the My Flight screen with no flight added
- **When** I enter flight 6E2041, a travel date and PNR ABC123 and tap Add flight
- **Then** the flight details screen opens
- **And** the Home screen shows the flight summary

**Scenario 2: Unknown flight number**
- **Given** I enter a correctly formatted number that is not in the sample table
- **When** I tap Add flight
- **Then** the flight is added with blank details and a "Not verified" tag

**Scenario 3: Invalid PNR**
- **Given** I enter a PNR with 5 characters
- **When** I tap Add flight
- **Then** no flight is added
- **And** I see "PNR must be 6 letters or numbers."

## US-003 Tick my checklist (FR-002, FR-007, FR-008) · TC-004, TC-005

**Scenario 1: Tick an item**
- **Given** 0% progress
- **When** I tick one of the 15 items
- **Then** the item shows a tick and strike-through
- **And** progress shows 7% (1 ÷ 15, rounded)

**Scenario 2: Progress on Home**
- **Given** I ticked three items
- **When** I open Home
- **Then** progress shows 20%

**Scenario 3: Un-tick**
- **Given** an item is ticked
- **When** I tap it again
- **Then** it is un-ticked and progress goes down

## US-005 Baggage allowance (FR-011, FR-012) · TC-008, TC-009

**Scenario 1: Verified combination**
- **Given** the calculator is open
- **When** I choose Air India, Domestic, Economy
- **Then** I see the cabin and check-in kilograms
- **And** a note says to confirm on the airline's website

**Scenario 2: No verified data**
- **Given** I choose SpiceJet, Domestic, Economy
- **When** the calculator runs
- **Then** no numbers appear
- **And** I see "No verified data for this combination. Please check the airline's website."

## US-008 Language (FR-017) · TC-014

**Scenario 1: Switch to Hindi**
- **Given** the app is in English
- **When** I choose Hindi in the header or profile
- **Then** the navigation labels and main headings appear in Hindi

**Known limit:** in the prototype, body text such as checklist items is still English. Full translation is a requirement for production.

## Non-Functional Criteria
- Layout works from a small phone width to a tablet.
- Colours keep readable contrast in light and dark theme.

## Review Checklist
- [x] Each criterion is testable
- [x] Happy, alternate and exception paths covered
- [ ] Criteria agreed with the product owner (pending)
