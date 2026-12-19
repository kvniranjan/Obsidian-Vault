---
date: 2026-11-23
project: FlexCube Brazil Payments
granola: https://notes.granola.ai/d/not_lb7d3dirxp0qyj
tags:
  - meeting
  - brazil
  - earmarking
  - duplicate-check
  - production-issue
---
# Duplicate Check Enablement for Brazil Flex Queue

**Date:** 2026-11-23
**Projects:** [[FlexCube Brazil Payments]]

## Context and Problem

- Production issue in Brazil: Flex response arriving after SLA timeout, triggering a retry with the same reference
- Retry creates a duplicate earmark scenario — Flex treats it as a modification of an existing earmark
- Amend functionality cannot be removed: it is a base offering, not configurable per country

## Solution Agreed — Duplicate Check for Brazil Flex Queue

- Enable duplicate check in the Brazil Flex Queue only
  - Prevents amend logic from being triggered in production
  - Keeps the global solution consistent
- Argentina already has duplicate check enabled for earmarks; Brazil follows the same approach

## Retry and Timeout Scenario

- Timeout → retry with same reference number needs further analysis
- Brazil request payload to be checked against Argentina's to confirm alignment

## Action Items

- [ ] Niranjan — reference Argentina's duplicate check config, adapt for Brazil-specific changes, and share
- [ ] Ashwathi — analyze timeout retry scenario with same reference number
- [ ] Trina — double-check Brazil request payload against Argentina's
- [ ] Trina — respond to Praveen's ticket confirming Brazil duplicate check as the agreed solution
