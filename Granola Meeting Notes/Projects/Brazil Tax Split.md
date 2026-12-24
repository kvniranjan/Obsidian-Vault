---
type: project
tags:
  - project
  - brazil
  - tax-split
  - gl
  - flexcube
---
# Brazil Tax Split

## Overview
Itemized tax entries for incoming transactions from payment processors (Express, Alto, RU) into FlexCube Brazil. CPX sends additional GL legs for tax alongside the existing nostro/DDA legs (one master, three details). Open topics include volume impact on file handoff and batch processing, the ~2-day float between the GL credit and Alto's outbound payment to the federal authority, and whether a D-1 backdated value date is acceptable.

## Related Projects
- [[FlexCube Brazil Payments]]
- [[GL Reclassification]]

## Meetings
- [[2026-12-23 Split Payment Estimates and Resource Allocation]]
- [[2026-12-23 Brazil Split Payment Reconciliation and Testing Approach]]
- [[2026-12-21 CK Split Tax Payment Flow and Effort Estimate]]
- [[2026-12-17 LMS 2027 Roadmap and Brazil Requirements]]
- [[2026-11-23 Tax Entries and GL Leg Posting]]
