---
title: build-or-not
date: 2026-12-23
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/damjangataric/build-or-not
repo: damjangataric/build-or-not
status: recommended
---

# build-or-not

## Verdict

This is genuinely worth a product owner's time if the recurring problem is deciding whether a feature, epic, or product deserves investment before a team commits. It gives a usable evidence ledger, four-risk assessment, flip facts, review loop, and shareable HTML output. It is still a Claude-centered, zero-star project with author-run evaluations, so treat it as a disciplined decision aid, not a validated product standard.

## Repository

- Repository: [damjangataric/build-or-not](https://github.com/damjangataric/build-or-not)
- Primary language: Python
- License: MIT
- Stars: 0
- Forks: 0
- Open issues: 1
- Created: 2026-12-16
- Last pushed: 2026-12-23
- Topics: agent-skills, claude-code, claude-skills, decision-making, prioritization, product-management, product-strategy
- Latest release: [v0.2.3](https://github.com/damjangataric/build-or-not/releases/tag/v0.2.3), published 2026-12-23

## Why This Repo Was Picked

It addresses a high-cost PO decision that the other candidates do not cover as directly: whether to commit scarce delivery capacity at all. The repository has a concrete saved-state schema, validation and rendering scripts, feature/epic/product levels, explicit evidence strength from assumption to tested, four product risks, alternatives including do nothing, a revisit workflow, and printable decision pages. It also documents its own evaluation weakness instead of pretending that a higher score proves better decisions.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [damjangataric/build-or-not](https://github.com/damjangataric/build-or-not) | Evidence-rated build/no-build decisions, risk assessment, review loop, rendered decision pages | Won because it creates a reusable decision record before roadmap commitment |
| [mainresult/backlogcraft](https://github.com/mainresult/backlogcraft) | Product definition, epics and stories, Jira sync | Useful delivery workflow, but beta, Claude Code-dependent, and Portuguese-first templates |
| [github1bvs/Product-Metrics-and-Analytics](https://github.com/github1bvs/Product-Metrics-and-Analytics) | North Star metrics, instrumentation, funnels, retention and experimentation guidance | Relevant, but a short guide with no executable workflow, release history, or adoption evidence |
| [bronz3beard/ai.tech-lead-stack](https://github.com/bronz3beard/ai.tech-lead-stack) | Agent workflows, feature discovery, specs, plans and review reports | Broader engineering workflow with substantial setup, external services and write-capable surfaces |
| [QuackbackIO/quackback](https://github.com/QuackbackIO/quackback) | Self-hosted customer support and feedback platform with roadmaps | Stronger software maturity, but already covered in the vault and solves feedback operations rather than investment decisions |

## What It Is

It is a Claude skill plus a small Python toolchain, not a standalone product management system. The skill gathers context, records claims and sources in `decision.json`, rates value/usability/feasibility/viability risk, compares alternatives, identifies flip facts, and renders a self-contained HTML decision page that can print to PDF. It also includes schemas, tests, CI, sample decisions, evaluation cases, brand styling, and a revisit script that carries earlier checks into a new decision version.

## Why It Is Useful For Product Owners

- Backlog refinement: pressure-test a large feature or epic before turning it into delivery work.
- Prioritization: compare build, smaller test, buy/partner, process fix, and do nothing with the evidence visible.
- Discovery: separate assumptions, opinions, anecdotes, data, and tested evidence instead of treating every stakeholder request equally.
- Stakeholder alignment: share one decision page with the call, risk ratings, sources, alternatives, and what would change the call.
- Roadmap planning: record opportunity cost, success metrics, kill criteria, and a first step before placing work on the roadmap.
- Experimentation: use `build-smaller` to define the smallest test, its metric, and the evidence needed to move to a larger commitment.
- AI product work: draft an explicit quality bar and failure modes before handing an AI-feature decision to a ship-readiness workflow.

## How I Would Actually Use It

1. Run it on every proposed roadmap item above a defined effort threshold and require a source for each reason supporting the call.
2. Start from a Jira key, Confluence page, PRD, or pasted research, then let the skill identify missing evidence rather than asking the PO to restate the documents.
3. Use the `build-smaller` call for a risky epic and put the proposed slice, metric, kill criterion, and one-way-door concerns in the decision page.
4. Before portfolio review, export the HTML page to PDF and circulate the alternatives and flip facts with the recommendation.
5. Revisit the saved JSON after a beta or experiment to check whether the original flip facts and kill criteria held.
6. For an AI feature, define failure modes and pass rates before implementation, then use the resulting quality bar as the handoff contract.

## Limitations / Watch Outs

- It is built for Claude apps or Claude Code. The README does not establish equivalent behavior in other agent runtimes.
- Jira and Confluence access is read only. It does not replace Jira, a roadmap system, analytics, experimentation infrastructure, or a source-of-truth document store.
- The repository has 0 stars and 0 forks, only 1 open issue, and no independent adoption or outcome evidence.
- Its round-one evaluation reports 26/27 with the skill versus 18/27 without it, but the author explicitly says the baseline reached the right call in all 8 cases and that the skill improves consistency and documentation more than reasoning quality.
- The workflow is opinionated around four risks and evidence labels. Teams may need to adapt the taxonomy, governance, and approval rules to their context.
- A polished decision page can create false confidence if the underlying evidence is weak. The PO still owns source quality, tradeoffs, and the final call.
- The project is moving quickly, with five releases in its first week. Pin a version and review changelog changes before standardizing it.

## Best Starting Points

- [README and quick-start examples](https://github.com/damjangataric/build-or-not#readme)
- [Core skill instructions](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/SKILL.md)
- [Evidence-strength rules](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/references/evidence.md)
- [Assessment criteria](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/references/criteria.md)
- [Review loop and flip facts](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/references/review.md)
- [Decision schema](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/schemas/decision.schema.json)
- [Sample rendered decision page](https://damjangataric.github.io/build-or-not/)
- [Changelog](https://github.com/damjangataric/build-or-not/blob/main/CHANGELOG.md)
- [Round-one evaluation results](https://github.com/damjangataric/build-or-not/blob/main/build-or-not/evals/RESULTS.md)

## Metadata

- Scan date: 2026-12-23
- Canonical repository URL: https://github.com/damjangataric/build-or-not
- Duplicate detection uses the canonical GitHub repository URL, normalized to lowercase owner/repo and stripped of a trailing `.git`.
