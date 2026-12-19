---
type: project
tags:
  - project
  - brazil
  - green-zone
  - cpx
  - earmarking
  - architecture
---
# Green Zone Acknowledgment Signal

## Overview
Replacing the fixed wait before green zone (today a blind wait to 11:45 PM EST, originally a 30-minute buffer) with a CPX completion acknowledgment back to Flex/CIP. Covers the pre-green zone signal (008) → extended earmark → green zone signal (003) flow, extended/partial earmark edge cases, and two release options: CIP-side watcher (preferred) vs. Flex-side table watcher (fallback). This would be the first two-way signal in Flex's Kafka-based signaling, so it needs DAG/architecture forum approval before payload design.

## Related Projects
- [[FlexCube Brazil Payments]]

## Meetings
- [[2026-11-25 CPX Green Zone Optimization and Flex Job Release]]
- [[2026-11-25 Extended Earmark and Green Zone Signal Design for Brazil]]
