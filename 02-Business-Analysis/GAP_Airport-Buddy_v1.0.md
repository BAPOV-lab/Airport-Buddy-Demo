# Gap Analysis

| Field | Value |
|-------|-------|
| Project | Airport Buddy – BA Case Study |
| Version | 1.0 |
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |

## 1. Purpose
Compare what first-time flyers get today with what Airport Buddy aims to give, and compare the current prototype with the FRS. Market-side findings are **[Researched]**; prototype gaps are from reviewing the built prototype.

## 2. Gap Summary
| ID | Area | Current State (AS-IS) | Desired State (TO-BE) | Gap | Impact | Recommended Action | Priority | Owner | Status |
|----|------|-----------------------|-----------------------|-----|--------|--------------------|----------|-------|--------|
| GAP-01 | Beginner guidance | Advice scattered across apps, blogs, forums | One ordered journey | No single beginner guide | H | Build first-time flyer mode | Must | BA | In progress |
| GAP-02 | Cross-airport help | Airport apps work at one airport; airline apps follow their own journey | Guidance that works across airports | Coverage limited | H | Start with one airport, add more later | Should | Product owner | Open |
| GAP-03 | Personalisation | Generic checklists | Checklist matched to the flight | Not tailored | M | Adapt steps to domestic/international (FR-010) | Should | BA | Open |
| GAP-04 | Language | Mostly English | Hindi, Tamil and more | Partial coverage | H | Translate all text, not only headings (FR-017) | Must | BA | Open (prototype partial) |
| GAP-05 | Trust | Unclear source and date of rules | Source and date on every rule | No source labels yet | H | Content audit, FR-020 | Must | BA | Open |
| GAP-06 | Live data | No live gate, queue or alerts | Reliable live alerts | No data source | M | Seek airport/airline partnership; keep alerts off until then | Could | Product owner | Open |
| GAP-07 | Indoor navigation | Sample map only | Verified indoor maps for pilot airport | Static, not verified | M | Verify one airport by hand | Should | BA | Open |
| GAP-08 | Privacy compliance | No review yet | DPDP Act, 2023 and 2025 Rules reviewed | Legal review missing | H | Get legal advice before real data | Must | Legal adviser | Open |
| GAP-09 | Testing | Test cases designed, not run | Executed tests and UAT | No evidence yet | H | Run tests and UAT | Must | BA | Open |
| GAP-10 | Business model | One trip per user is likely | Clear revenue or partner model | Unproven | M | Test free + paid help or B2B | Should | Product owner | Open |

## 3. Gap Categories
| Category | Gap IDs |
|----------|---------|
| Process | GAP-01, GAP-03 |
| People / Skills | GAP-10 |
| Technology | GAP-02, GAP-06, GAP-07 |
| Data | GAP-05, GAP-06 |
| Policy / Compliance | GAP-08, GAP-04 (language access), GAP-09 |

## 4. Closing the Gaps
| Gap ID | Option | Pros | Cons | Selected? |
|--------|--------|------|------|-----------|
| GAP-06 | A: wait for licensed live data | Accurate | Delays launch | Yes |
| GAP-06 | B: scrape unofficial sources | Fast | Unreliable, legal risk | No |
| GAP-07 | A: one verified airport map | Accurate | Narrow | Yes |
| GAP-07 | B: GPS-based indoor guidance | Wide | Unreliable indoors | No |
| GAP-04 | A: professional translation review | Quality | Cost | Yes |
| GAP-04 | B: machine translation only | Cheap | Errors in safety advice | No |

## 5. Findings and Recommendations
1. The clearest opportunity is **a guided, beginner-first sequence**, not another list of facilities.
2. Trust is the main risk. Source labels and clear simulation notices must come before more features.
3. Start with one airport, static verified content and manual upkeep. Add live data only with a reliable source.
4. Close the prototype gaps (full translation, domestic/international steps) before user testing.
