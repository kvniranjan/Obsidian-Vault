---
date: 2026-12-21
project: Brazil Tax Split
granola: https://notes.granola.ai/d/not_l0d8uvieinely5
tags:
  - meeting
  - brazil
  - tax-split
  - ibs-cbs
  - effort-estimate
---
# CK Split Tax Payment Flow and Effort Estimate

**Date:** 2026-12-21
**Projects:** [[Brazil Tax Split]], [[FlexCube Brazil Payments]]

## Meeting Purpose

- Niranjan walked Rubert through the CK effort estimation requirement for split tax handling in Flexcube
- Reference artifact (flow diagram) shared via email during the call

## Phase 1 Scope (March)

- Partners in scope: Alto and RU (via Zebra posting flow)
- Incoming payments split into 2 tax GLs: **IBS and CBS** (Brazilian tax equivalents of CGST/IGST)
  - Upstream partner (Alto) calculates and sends tax amounts; Flexcube only receives the accounting entry
  - Transaction codes for the split not yet finalized; GLs identified and detailed in the Epic
- End-of-day flow:
  - $1,000 transaction example: $980 credited to DDA, $20 split into IBS and CBS GLs (branch-level)
  - Next day: operations manually consolidates branch-wise GL balances and posts to IBS and CBS tax accounts in 001 branch
  - Auto-trigger then sends consolidated amount to the federal authority
- Validation scope for CQ: transaction posting confirmed, common balance flowing to FFS

## Phase 2 Scope (May)

- RU migrates from web service (SOAP) to Zebra posting flow (JSON-based), similar to how Alto currently works
- Balance transfer from IBS/CBS GLs to tax accounts becomes automatic (Flexcube-triggered, not manual)
- Book-to-book entries: CPX part handled by Deepak's team; Rubert's scope is the incoming credit side
- Flexcube posts offset for consolidated amount (consolidated by reference number, per country requirement)

## Key Open Items

- Transaction codes for IBS/CBS split: operations yet to confirm which codes to use
- IBS and CBS tax accounts: not yet finalized

## Action Items

- [ ] Rubert — Share CQ effort estimate (align with Sarath first; expected within 30 minutes or by tomorrow at latest)
- [ ] Operations (owner unassigned) — Confirm transaction codes that map to the IBS and CBS GL split
