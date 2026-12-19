---
date: 2026-11-23
project: Brazil Tax Split
granola: https://notes.granola.ai/d/not_04vieougfityqk
tags:
  - meeting
  - brazil
  - tax-split
  - gl
  - cpx
---
# Tax Entries and GL Leg Posting

**Date:** 2026-11-23
**Projects:** [[Brazil Tax Split]], [[FlexCube Brazil Payments]]

## Itemized Tax Entries — Architecture

- CPX splits transactions into nostro leg and DDA leg; sends four legs total
  - CAP handles the split; no change required on the account posting side
  - Tax entries (two additional GL legs) come alongside the existing legs
- Structure under discussion: one master, three details for GL (account + two tax entries)
  - One master + eight details already tested in UAT for another partner — confirmed working
  - Consolidated flow: ~150k/day max volume increase (worst case)
  - Non-consolidated / other partners: ~100k max (~25k per partner × ~3)
- No downstream mapping impact; reference number visible for reconciliation
- No SLA on tax entries (current consultation model already sends tags after ~30 mins)
- File handoff generation and batch processing will take additional time due to volume

## Tax Entry Lifecycle and Value Date

- Flow: CPX sends tax credit to FlexCube GL → ops transfers to sundry DDA → Alto triggers outbound payment to federal authority
  - Net GL and account balance is zero, but ~2-day timing gap
  - No debit/credit interest on the DDA, so the float has no financial cost
- Yuvaraj's concern: balance won't be clean in Flex during the 2-day float
  - Suggestion: ask Alto to send the debit backdated to the original tax entry value date
  - Constraint: system only allows 1 business day backdated posting, not 2
  - Current stance: ops reconciles manually; internal DDA transfer is out of scope
- Agreed to raise with business/ops whether a D-1 backdated value date is acceptable

## Open Items

- CPX itemized flow still a question mark — needs discussion with CPX team before committing to scope
- Scope to be defined at two levels: overall scope vs. what goes to dev (likely no dev needed for consolidated path)

## Action Items

- [ ] Niranjan — ask Praveen to include CAP team in the CPX discussion (Krishna's call)
- [ ] Raise backdated (D-1) value date question with ops/business (owner unassigned)
- [ ] Attach Deepak's UT scenarios to the Jira ticket (owner unassigned)
