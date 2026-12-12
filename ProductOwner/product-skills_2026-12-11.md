---
title: product-skills
date: 2026-12-11
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/Piheros/product-skills
repo: Piheros/product-skills
status: recommended
---

# product-skills

## Verdict

This is worth a product owner's time if they already use Claude Code or can work from copied skill folders. It is unusually practical for a new repository: 30 skills cover discovery, definition, delivery, launch, and measurement, and each skill includes a template, checklist, worked example, and explicit handoff. It is not a product management system, and the Jira, Figma, and browser-dependent parts still require external tools and human judgment.

## Repository

- Repository: [Piheros/product-skills](https://github.com/Piheros/product-skills)
- Primary language: Python
- License: MIT
- Stars: 8
- Forks: 1
- Open issues: 0
- Created: 2026-12-01
- Last pushed: 2026-12-10
- Main topics: agent-skills, ai-agents, anthropic, claude, claude-code, claude-code-plugin, claude-skills, figma, jira, okr, pdlc, prd, product-discovery, product-management, user-stories
- Releases: v0.6.0 is referenced by the latest commit; the latest published GitHub release visible in the API is v0.5.0 from 2026-12-04.

## Why This Repo Was Picked

It beat broader PM prompt collections because it provides executable workflow instructions rather than a loose catalog of advice. The shared `product/product.yaml` carries stable IDs and context from interviews through requirements, Jira stories, KPIs, and measurement. Quality checklists, fictional worked examples, approval gates, and a recent v0.6.0 workflow-chain change make it immediately testable, while the MIT license keeps reuse simple.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [Piheros/product-skills](https://github.com/Piheros/product-skills) | 30 Claude skills across discovery, definition, delivery, design, launch, and measurement | Won because the lifecycle coverage, artifacts, handoffs, and checklists are unusually complete and current |
| [rickbowman-br/compass](https://github.com/rickbowman-br/compass) | OST-based discovery and delivery platform with evidence, experiments, roadmap, and MCP API | Strong concept, but self-hosting requires Node 22, pnpm, PostgreSQL, and more operational commitment |
| [IshanMehta04/signal-feedback-intelligence](https://github.com/IshanMehta04/signal-feedback-intelligence) | Local feedback theme analysis and RICE prioritization workspace | Useful prototype, but it is single-user, has no license metadata, and covers a much narrower workflow |
| [guilherme-braga4/claude-product-engineering-skills](https://github.com/guilherme-braga4/claude-product-engineering-skills) | Claude skills for product-as-is, PRDs, readiness, architecture, and roadmap execution | Relevant, but more engineering and delivery oriented, with heavier project-specific assumptions and no stated license |
| [Product-School-Platform/product-management-template](https://github.com/Product-School-Platform/product-management-template) | Certification-style template for taking one concept from problem to launch | Less reusable as a day-to-day operating toolkit and offers weaker evidence of maintained workflow automation |

## What It Is

This is a Claude Code plugin marketplace containing four plugin groups: product management, design, data, and marketing. It is a versioned prompt and workflow library, not a standalone product management application. Skills can run individually or chain through `product/product.yaml`, and some can write to Jira, Confluence, Figma, or deployment tools only when the relevant connectors and explicit approval are available.

## Why It Is Useful For Product Owners

- Discovery: turn interviews, personas, journeys, process maps, and competitive research into explicit evidence, assumptions, and open questions.
- Requirements: draft BRDs and PRDs with scope, requirements, acceptance criteria, and traceable IDs instead of free-form notes.
- Prioritization: use RICE with sources and sensitivity checks, then connect the result to an outcome-based Now, Next, Later roadmap.
- Backlog refinement: generate epics and Given/When/Then stories, challenge estimates, and run batch compliance or priority reviews.
- Stakeholder alignment: use scoping decks, OKRs, decision questions, and approval gates to expose unresolved tradeoffs before delivery.
- Delivery coordination: carry context from requirements to Jira stories, UAT, defects, documentation, release notes, and readiness checks.
- Metrics and experimentation: define KPIs, launch readiness, measurement reports, and next-cycle decisions with formulas and guardrails.

## How I Would Actually Use It

1. Install only the product-management plugin and ask `using-product-skills` to map a vague intake request into a discovery-to-delivery workflow before accepting any feature work.
2. Feed a set of interview notes to `user-interviews`, then pass the resulting insights into `personas` and `user-journeys` while checking every claim against its source.
3. Convert one approved problem into a BRD and PRD, then run `rice-prioritization` with explicit reach, impact, confidence, and effort assumptions plus a sensitivity check.
4. Use `jira-user-story` on one epic and inspect its Given/When/Then criteria, validation tests, out-of-scope items, analytics events, and unresolved questions before creating anything in Jira.
5. Run `roadmap` and `okr` together for a quarterly planning cycle, then use `kpi-definition` to make the success measures operational rather than aspirational.
6. Before release, combine `jira-uat-tester`, `launch-plan`, and `release-notes`, keeping connector writes behind approval and recording any failed acceptance scenario as a bug.
7. After launch, use `measurement-report` to compare actuals with targets and send the evidence back into `product-lifecycle` for the next decision cycle.

## Limitations / Watch Outs

- The repository is Claude-centered. The skills may be readable elsewhere, but the plugin installation and automatic routing are not a neutral cross-model standard.
- Fourteen skills need only Claude, while others require Jira, Confluence, Figma, browser automation, Python packages, or deployment tools. Connector setup can outweigh the value for a small team.
- The shared YAML context is useful but creates a local convention that a team must maintain. It does not replace Jira, an analytics warehouse, a research repository, or a source of truth for customer evidence.
- The worked examples use one fictional field-technician product. They demonstrate structure, not proof that the process improves real product outcomes.
- Frameworks such as RICE, INVEST, Gherkin, HEART, and BABOK can make artifacts more legible without making the underlying decision correct. Weak evidence will still produce weak prioritization.
- Adoption proof is modest: 8 stars, 1 fork, and no open issues. Recent activity and releases are encouraging, but there is no independent evidence of production use.
- External writes are potentially consequential. Review every generated Jira, Confluence, Figma, or deployment change, and do not put credentials or sensitive customer data into prompts.

## Best Starting Points

- [README and lifecycle overview](https://github.com/Piheros/product-skills#readme)
- [Using Product Skills entry skill](https://github.com/Piheros/product-skills/tree/main/plugins/product-management/skills/using-product-skills)
- [Workflow handoffs](https://github.com/Piheros/product-skills/blob/main/plugins/product-management/skills/using-product-skills/references/workflows.md)
- [PRD skill](https://github.com/Piheros/product-skills/tree/main/plugins/product-management/skills/prd)
- [RICE prioritization skill](https://github.com/Piheros/product-skills/tree/main/plugins/product-management/skills/rice-prioritization)
- [Jira user story skill and example](https://github.com/Piheros/product-skills/tree/main/plugins/product-management/skills/jira-user-story)
- [Latest published release](https://github.com/Piheros/product-skills/releases/tag/v0.5.0)
- [Tests](https://github.com/Piheros/product-skills/tree/main/tests)

## Metadata

- Scan date: 2026-12-11
- Canonical repository URL: https://github.com/Piheros/product-skills
- Duplicate detection uses the canonical GitHub repository URL, normalized by owner and repository name across all Markdown files in the vault.
