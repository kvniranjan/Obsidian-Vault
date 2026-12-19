---
date: 2026-11-25
project: Green Zone Acknowledgment Signal
granola: https://notes.granola.ai/d/not_1v6bivn0x3gmah
tags:
  - meeting
  - brazil
  - green-zone
  - earmarking
  - cpx
  - dag
---
# Extended Earmark and Green Zone Signal Design for Brazil

**Date:** 2026-11-25
**Projects:** [[Green Zone Acknowledgment Signal]], [[FlexCube Brazil Payments]]

## Pre-Green Zone Signal Flow

- CPX receives pre-green zone signal (code 008) from Flex, then requests an extended earmark
  - Extended earmark is 4× or 10× the regular earmark amount
  - Request goes CPX → GLS → Flex; success response expected within ~30 minutes (Argentina)
- On success, CPX sends a feedback signal to Flex with a new response code indicating earmark success
  - Flex then sends the full green zone signal (code 003)
- Active earmarks are not released until extended earmark success is confirmed
  - Active and "ready" earmarks released together post-confirmation
  - Partial earmarks also released irrespective of type, based on the response

## Extended Earmark Edge Cases

- If the extended earmark amount is unavailable, partial earmark flag is enabled — available balance is booked instead of NSF
  - NSF not observed so far for partial-enabled earmarks, but zero-balance edge case not fully ruled out
- Scenario: existing advanced earmark holds most of the balance, leaving little for the extended earmark
  - Proposal: create extended earmark → release existing advanced earmarks → create a second extended earmark for the freed balance
- Extended earmark amount is a preconfigured business value (weekend vs. weekday)
  - Customers pre-informed of planned downtime
  - Applies to ~98% HVA accounts, ~2% non-HVA

## Acknowledgment Signal Design

- Current CIP/Flex architecture is one-way broadcast — no acknowledgment mechanism exists
  - Pooja flagged two-way communication has never been implemented for any partner in Flex's Kafka signaling
- The 30-minute wait buffer was a temporary workaround agreed between CPX, Flex, and Praveen/Deepak
  - Goal: replace the fixed wait with a CPX completion acknowledgment to reduce downtime
- **Consensus:** acknowledgment approach needs DAG forum approval before payload design
- Naresh explored a prior feasibility approach (undocumented) and can share inputs

## Action Items

- [ ] Niranjan — discuss end-to-end acknowledgment flow with UV, then document and present to DAG forum
- [ ] Niranjan — involve Sriram in the Flex-side analysis
- [ ] Ashwathi — confirm two-extended-earmark approach with dev team
- [ ] Ashwathi — email to schedule follow-up once Niranjan confirms readiness
