---
date: 2026-11-25
project: Genesis Release Planning
granola: https://notes.granola.ai/d/not_rmnfxvk62j2zyj
tags:
  - meeting
  - release-planning
  - genesys
  - brazil
  - olympus
---
# January Release Planning and Deployment Readiness

**Date:** 2026-11-25
**Projects:** [[Genesis Release Planning]], [[FlexCube Brazil Payments]]

## Relationship Tenure Feature — Deferred to January

- Pushed to the Jan 23 release (PA 22, ends Jan 26); ticket stays open, date shifted
  - No emergency deployment in the two-week holiday window — Kavita agreed
  - No Genesys certification required; if asked, position as an SRT that didn't go live in November
- Three accounts not receiving Genesys downstream feeds: zero balance, so no transactions sent
  - Last transaction history in June; post-June entries may be recon-related
  - Future activity can't be predicted — accepted as unknown risk
- Wrong script deployed to production: customer-since date used instead of since-date
  - UAT had the correct script from the second run onward (since August migration)
  - Ram Kumar notified; clarification sent on UAT vs. production discrepancy
- UAT changes correct; re-validation required before January sign-off
- Jira updated; artifacts uploaded; epic date to move to Jan 23/24

## November Release Readiness

- All approvals complete except PS sign-off (PS approves Wed/Thu only)
- Oracle, CAP, CDP changes deploying Nov 28 (both CSIs)
  - CDP and CAP: no green zone or toggle needed
  - Flex: green zone may be required
- Deposits and loan feeds: no intraday file at Genesys on Nov 24 — confirmed clear
- Mahesh confirmed all fine; Unity Breaks defect rejected, to be cancelled in Jira

## March/April Release Planning (Brazil, Olympus, Genesys CRs)

- Brazil local product code: epic exists; environment constraints push pre-cert to April
- Olympus April release (working backwards):
  - Files to Olympus by Feb 1
  - CQE needs 3 weeks → testing starts Jan 11
  - Confirm feasibility of handing files to Vanguard by Jan 28
- March pre-cert file comparison: CDP team asked to own validation — disputed as partner testing responsibility
- **Genesys CR policy:** any new CR must be flagged to Genesys ≥ 4 months in advance (SRTs are fine)

## Action Items

- [ ] Vaibhavi — re-validate UAT and sign off relationship tenure item by Dec 16
- [ ] Vaibhavi — discuss Brazil March release scope with Niranjan; confirm Jan 11–28 testing window; report to Kailash by Nov 26
- [ ] Vaibhavi — have Harry schedule pre-cert stakeholder call (Neelam, Ramana, Girija, CDP/CAP leads) before holidays
- [ ] Kailash — raise environment refresh request
- [ ] Update SRT release-affected version for Brazil local product code to April (owner unassigned)
- [ ] Sinod — share CRM list with Kailash
