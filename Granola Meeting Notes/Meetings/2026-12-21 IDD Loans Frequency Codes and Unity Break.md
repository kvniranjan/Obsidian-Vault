---
date: 2026-12-21
project: TRL Upgrade
granola: https://notes.granola.ai/d/not_i71sx8ancwd4zf
tags:
  - meeting
  - trl
  - idd-loans
  - unity-break
  - frequency-code
  - backfeed
---
# IDD Loans Frequency Codes and Unity Break

**Date:** 2026-12-21
**Projects:** [[TRL Upgrade]], [[Genesis Release Planning]]

## Interest Payment Frequency Code Logic

- Field: Interest Payment Frequency Code (Sequence 31), IDD loans
- Logic: if Interest Bearing = Y, runs unit-based mapping (D = 1001, Weekly = 2, Monthly = etc.); else null
  - If Interest Bearing flag = N, result is null
- Version confusion during review: latest checkout not reflecting expected changes
  - Pooja confirmed the if/else logic was converted from a SQL window function query shared earlier
- System date condition was part of earlier logic; subsequently reverted
- Niranjan to compare current production TRL file against known logic to validate state

## Contract Rate Reset Frequency Code Logic

- Field: Contract Rate Reset Frequency Code
- Logic: if Interest Bearing = Y and Rate Variability Type is not null or = 3, then 10001; else null
- Rate Variability Type = 2 condition was added earlier, then had to be removed as part of a subsequent change
  - Current code uses OR condition (type 2 or type 3), which is correct since a contract holds one or the other, not both
- Niranjan uncertain whether the revert was fully applied; needs production file to confirm

## Unity Break: Root Cause and Resolution Options

- Issue: **57 contracts** have Unity ID/version in the Unity table but are absent from the TRL file
- Root cause: Backfeed Indicative table uses an INNER JOIN on User Reference Number (from CLTV Account Apps Master)
  - If a contract is not in the Backfeed table, it is filtered out and never reaches TRL
- Two scenarios driving the gap:
  - Liquidated contracts: valid loan contracts that can keep recurring
  - Commitments (FlexCube contract type): one-time cleanup possible, will not recur
- Backfeed table carries 6-7 fields beyond contract matching (product code, customer ID, last recovery date, next SCH date, status date, branch code, probability indicator, nature of sales)
  - Fetching Unity ID before the backfeed join does not solve it: other attributes still missing
- Two resolution paths identified:
  - Change existing backfeed table logic to include liquidated contracts, with full downstream impact assessment (affects FFS and all other backfeed consumers)
  - Revamp: introduce a new decoupled table for Genesis, isolating changes from other downstreams
- If no fix: Olympus will continue raising breaks for liquidated contracts each cycle

## Action Items

- [ ] Pooja — Share concrete list of backfeed-mapped fields with Niranjan (needed to trace whether main lending tables can supply the same attributes directly)
- [ ] Pooja — Send the latest production TRL file
- [ ] Niranjan — Present RCA and impact assessment to Pooja Vadhwani (liquidated contract scenario, the two fix options, downstream risk of changing the backfeed table)
- [ ] Niranjan — Validate production TRL against Interest Payment Frequency and Rate Reset logic, including whether the rate variability revert was applied
