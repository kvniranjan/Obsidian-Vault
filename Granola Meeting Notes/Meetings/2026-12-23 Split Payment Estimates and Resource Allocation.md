---
date: 2026-12-23
project: Brazil Tax Split
granola: https://notes.granola.ai/d/not_vvtbohnz6lst9m
tags:
  - meeting
  - tax-split
  - estimates
  - resource-allocation
  - budget
---
# Split Payment Estimates and Resource Allocation

**Date:** 2026-12-23
**Projects:** [[Brazil Tax Split]], [[FlexCube Brazil Payments]]

## Context and Purpose

- Niranjan is collating estimates for the tax split project and needs to provide dollar amounts to Korevo for funding
- Magali walked through her GOC estimation template to help structure the numbers
- Two phases: Phase 1 due March 1st (config only, minimal Flexcube dev); Phase 2 covers performance and SLA work

## Estimation Approach

- Template uses FTE value per hour (USD) multiplied by duration and allocation percentage
- Mandays to hours: mandays × 40 (or × 8 for working days)
- GOC rates for 2027 updated in PTS (via Global Directory SOA ID lookup):
  - US-based: ~$200/hr
  - Chennai/India (core banking): ~$30/hr
- Worst-case (US-based) rates used where location is uncertain

## Component Estimates

- CQE (non-instant payment flow): 8 mandays given, but Magali flagged it as an underestimate
  - Recommended: 1.5 resources for 3 weeks (120 hrs) covering both CPX and non-CPX flows
  - Instant payment / CPX estimates still pending from the team
- CIP development: 21 working days (~168 hrs); Magali used 168 hrs for all roles except CQE and Avinash
  - Avinash (change preparation): fixed at 2 weeks
- Flexcube development (Phase 2): 1 month, half resource (~160 hrs), US-based assumed
  - Phase 1: ~0.5 months, configuration only
- Resource allocations in template:
  - Niranjan: 80% (primary since day 1)
  - UV (US dev): 50%
  - Scrum Master (Arnab or Praveen): 10% per project
  - RTE: Nissan for non-IP; IP RTE TBD

## Estimate Structure and Recommendation

- Niranjan to provide two scenarios: if the Flexcube instant payment solution is approved, and if it is not approved (higher effort)
- **Magali's advice: always submit the worst-case budget for reservation** — unused budget is not charged, but re-requesting mid-year is not feasible
- Breakdown format: Phase 1 total, Phase 2 total, combined total

## Action Items

- [ ] Niranjan — Adjust and finalize estimates using Magali's shared template (update durations, allocations and GOC rates per component; add approved vs. not-approved Flexcube solution scenarios)
- [ ] Niranjan — Collect remaining CQE estimates for instant payment and CPX flows (non-instant CQE is 8 days; CPX/instant estimates outstanding)
