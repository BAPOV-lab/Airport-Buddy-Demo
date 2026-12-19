# Assumptions and Risks Log

| Field | Value |
|-------|-------|
| Version | 1.0 |
| Author | Lalit Chanchar |
| Date | 19-Dec-2026 |

## Assumptions **[Assumption]** (none validated yet)

| ID | Assumption | Validated? |
|----|------------|------------|
| A-01 | First-time flyers want a guided sequence rather than a list of facilities | No (supported only by one public forum thread) |
| A-02 | Users will trust the app if every rule shows its source and date | No |
| A-03 | Official rules can be gathered and kept up to date by hand for one airport | No |
| A-04 | Many users will prefer Hindi or another Indian language | No |
| A-05 | A basic educational guide does not need an aviation licence | No (confirm with legal advice) |

## Risks (from desk research)

| ID | Risk | Likelihood | Impact | Mitigation |
|----|------|------------|--------|------------|
| R-01 | Incorrect travel instructions (baggage rule, security, check-in deadline) cause a missed flight | M | H | Use official airline, airport and government sources; show source and last-updated time; send booking-specific questions to the airline |
| R-02 | No access to real-time operational data (queues, gate changes) | H | M | Start with static, verified guidance; add live features only when dependable data is secured |
| R-03 | Privacy and cyber risk (names, PNRs, location, mobility needs) | M | H | Collect minimal data; do not store passport or ID; define retention and deletion; assess obligations under India's DPDP Act, 2023 and the 2025 Rules |
| R-04 | Indoor navigation accuracy (weak GPS indoors, outdated maps) | H | M | Launch with landmarks and manually checked maps for one airport |
| R-05 | Users treat the app as official instructions (liability and trust) | M | H | Cite official sources, show timestamps, label estimates, tell users to follow staff and announcements |
| R-06 | Weak commercial model (one trip per user) | H | M | Test a free consumer model with optional paid help or partnerships, or a B2B model |

## Illustrative research plan (not yet run)

| Method | Sample | Key questions |
|--------|--------|---------------|
| Interviews | 8 to 10 first-time flyers, mixed ages | What worried you most? Which step was confusing? Where did you look for help? |
| Survey | 30 or more respondents | Confidence before the first flight, preferred language, most useful feature |
| Usability test | 5 users on the prototype | Can they add a flight and finish the checklist unaided? |
