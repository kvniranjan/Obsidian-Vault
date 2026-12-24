---
date: 2026-12-23
project: Brazil Tax Split
granola: https://notes.granola.ai/d/not_j4lvf7m01b0s16
tags:
  - meeting
  - brazil
  - tax-split
  - reconciliation
  - tlm
  - testing
---
# Brazil Split Payment Reconciliation and Testing Approach

**Date:** 2026-12-23
**Projects:** [[Brazil Tax Split]], [[FlexCube Brazil Payments]]

## Context and Core Problem

- Brazil regulatory change introduces a new taxation model affecting reconciliation testing
- Key challenge: payment processors run UAT on the current date (e.g., Dec 23, 2026), while Full Suite UAT runs on a fixed co-op date (Sep 30, 2026 for the February release)
- Mismatched dates across source systems would prevent TLM from auto-matching transactions
- Go-live deadline: March 1, 2026 (regulatory), so the February release is the target
  - Team already flagged as late on Jira submission for Full Suite impact assessment

## Date Sync Resolution

- TLM needs no date adjustments on its end: it reconciles whatever date it receives, as long as all sources match
  - Confirmed by Ramesh: previous CPX outgoing tests (Aug 27, Sep 14) all used synced value dates across systems
  - Co-op date need not be today's date; back-value dates are fine as long as all systems align
- **Solution: all payment processors (CPX, PGH, WP) and Flexcube adjust their feeds to match Full Suite's co-op date**
  - Precedent: Flex tech team previously adjusted file dates for Full Suite integration in past projects
  - Simone confirmed the Full Suite co-op date for the February release is Sep 30, 2026
- No development changes required in Full Suite; regression testing only

## Action Items

- [ ] Carlos — Submit Jira request for Full Suite impact assessment urgently (triggers downstream assessment with Genesys, Optima and other consumers)
- [ ] Carlos — Schedule a reconciliation alignment call with all CQEs, TLM and Full Suite at the start of January
- [ ] Ramesh — Confirm the prior Full Suite testing contact who provided the file feed in previous CPX outgoing tests
