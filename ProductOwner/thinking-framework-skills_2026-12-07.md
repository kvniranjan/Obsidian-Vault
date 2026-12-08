---
title: thinking-framework-skills
date: 2026-12-07
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/product-on-purpose/thinking-framework-skills
repo: product-on-purpose/thinking-framework-skills
status: recommended
---

# thinking-framework-skills

## Verdict

Worth a product owner's time if the problem is weak reasoning, premature solutioning, or unexamined risk. This is not a backlog tool or a substitute for customer evidence, but it turns structured thinking methods into concrete artifacts and labels the strength of their evidence. The active releases and unusually candid caveats make it more useful than another generic prompt pack, provided the PO treats outputs as decision aids rather than proof.

## Repository

- Repository: [product-on-purpose/thinking-framework-skills](https://github.com/product-on-purpose/thinking-framework-skills)
- Primary language: JavaScript
- License: Apache-2.0
- Stars: 31
- Forks: 4
- Open issues: 0
- Created: 2026-05-17
- Last pushed: 2026-12-07
- Main topics: agent-skills, AI agents, Codex, critical thinking, decision-making, evidence-based reasoning, product management, systems thinking, thinking frameworks
- Latest release: [v0.24.0](https://github.com/product-on-purpose/thinking-framework-skills/releases/tag/v0.24.0), published 2026-12-06

## Why This Repo Was Picked

It fills a gap in the vault: decision quality and evidence-aware reasoning between discovery input and a committed product choice. The repository has 66 framework skills, 4 routing or utility tools, 9 recipes, an advisor that proposes a sequence, worked artifacts, and explicit evidence grades from strong to poor or contradictory. It is maintained through frequent releases, supports Codex as well as Claude Code, and is usable by hand from the templates even without an agent.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
| --- | --- | --- |
| [product-on-purpose/thinking-framework-skills](https://github.com/product-on-purpose/thinking-framework-skills) | Evidence-graded thinking skills, advisor, tools, recipes, and artifact templates | Won: strongest balance of PO decision relevance, honest evidence handling, reusable outputs, and current maintenance |
| [lippdev/lippstack](https://github.com/lippdev/lippstack) | Claude Code stack with PO Jira and Confluence skills plus delivery and design plugins | Useful, but more environment-specific and operationally coupled to Claude Code and Atlassian connectors |
| [tarvitave/keelspec](https://github.com/tarvitave/keelspec) | Typed product-as-code artifacts, cross-reference validation, CI drift gates, and intake from GitHub or Jira | Strong requirements-to-delivery control, but heavier engineering setup and narrower than PO decision work |
| [finolabs/vibebiz](https://github.com/finolabs/vibebiz) | Claude Cowork plugin that interviews for a measurable idea, then writes a board deck and PRD | Narrow PRD generation, source-available licensing, and less useful for ongoing prioritization or stakeholder tradeoffs |
| [mobndash/Product-Lifecycle-Workspace](https://github.com/mobndash/Product-Lifecycle-Workspace) | Static lifecycle templates from ideation through launch | Easy to copy, but stale after one 2025 push and less rigorous about evidence or decision quality |

## What It Is

This is an agent-skill library, not a product management system of record. Each skill packages a thinking mechanism such as problem restatement, assumption challenge, option evaluation, premortem, consequence tracing, or stakeholder perspective review. Skills produce artifacts such as a Thinking Plan, option matrix, argument map, risk register, claim ledger, or decision review. Recipes compose several skills, while the Framework Advisor routes a situation to a small sequence. The repository also includes documentation, a live site, templates, tests, and Claude Code, Codex, and skills CLI installation paths.

## Why It Is Useful For Product Owners

- Backlog refinement: restate a ticket as a user or business problem, expose missing assumptions, and identify whether the item is ready for refinement.
- User stories and acceptance criteria: use boundary critique and consequence tracing to identify affected users, excluded cases, dependencies, and failure paths before writing criteria.
- Prioritization: use option evaluation and decision analysis to compare items against outcomes, evidence quality, reversibility, and downside risk instead of pretending that a score is objective.
- Discovery: route an uncertain opportunity through problem framing, divergent options, assumption testing, and evidence review before committing to a solution.
- Stakeholder alignment: create an argument map or parallel-perspectives review that separates facts, inferences, values, and unresolved disagreement.
- Roadmap planning: run premortems and alternative-futures work on a proposed sequence, then attach leading signals, mitigations, owners, and kill criteria.
- Metrics and experimentation: use claim verification and hypothesis or risk artifacts to distinguish a measurable signal from a desired outcome and define what would change the decision.

## How I Would Actually Use It

1. Paste a proposed Q2 roadmap bet into the Framework Advisor and accept only the three or four skills that address the actual uncertainty.
2. Run `think-problem-restatement` on a vague stakeholder request, then turn the chosen frame into a problem statement and discovery question set.
3. Before ranking an epic, run an option-evaluation skill with explicit alternatives, including no-build, and record the evidence gaps that block a confident rank.
4. Run `think-premortem` on a launch plan and copy its risk register into the launch checklist with an owner, leading signal, mitigation, and kill criterion for each material risk.
5. Use a perspectives or boundary review before a cross-team decision to surface who benefits, who carries the cost, and who has decision rights.
6. Use the claim-verification or evidence-oriented skills on a PRD to mark which claims come from interviews, analytics, stakeholder requests, vendor material, or assumptions.
7. Save the resulting artifact beside the PRD or decision record, then revisit it at the review date instead of treating the AI output as a final answer.

## Limitations / Watch Outs

- Most evidence is about human use of thinking methods, not about an AI agent applying them. The repository says this explicitly, but the workflow can still look more validated than it is.
- Evidence grades do not make a framework true or a decision correct. Some popular methods are marked contested or poor and should be skipped unless there is a specific reason to use them.
- It is not a backlog, roadmap, analytics, experiment execution, or stakeholder communication system. Artifacts still need a home and an owner in the team's existing tools.
- The catalog is large. Running every framework would create ceremony and false confidence, so the advisor and a small decision scope matter.
- Installation is easiest through Claude Code or the skills CLI. Manual use is possible, but agent output quality still depends on the context and evidence supplied.
- The project is young and adoption proof is modest: 31 stars, 4 forks, and no open issues are signals, not evidence of production effectiveness.
- Frequent releases can change names, counts, and recipes. Pin a version for a team workflow and review changes before treating an artifact format as stable.

## Best Starting Points

- [README and quick start](https://github.com/product-on-purpose/thinking-framework-skills#readme)
- [Getting started walkthrough](https://github.com/product-on-purpose/thinking-framework-skills/blob/main/docs/getting-started.md)
- [Framework catalog index](https://github.com/product-on-purpose/thinking-framework-skills/blob/main/INDEX.md)
- [Recipes](https://github.com/product-on-purpose/thinking-framework-skills/tree/main/recipes)
- [Framework skills](https://github.com/product-on-purpose/thinking-framework-skills/tree/main/frameworks)
- [Release history](https://github.com/product-on-purpose/thinking-framework-skills/releases)
- [Evidence bibliography on the live site](https://thinking-framework-skills.productonpurpose.com/evidence/bibliography/)

## Metadata

- Scan date: 2026-12-07
- Canonical repository URL: https://github.com/product-on-purpose/thinking-framework-skills
- Duplicate detection uses the canonical GitHub repository URL, normalized to owner/repo identity, across all Markdown files in the vault.
