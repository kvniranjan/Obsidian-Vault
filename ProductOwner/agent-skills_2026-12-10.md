---
title: agent-skills
date: 2026-12-10
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/magnus919/agent-skills
repo: magnus919/agent-skills
status: recommended
---

# agent-skills

## Verdict

This is worth a product owner's time if the team already uses an AI coding or agent workspace and wants a reusable operating method, not another chat prompt pack. The strongest parts are the product-discovery and product-methodology skills, which connect evidence, prioritization, specifications, stakeholder communication, experiments, and measurement. It is too broad to adopt wholesale, and it does not replace Jira, discovery research, analytics, or accountable product judgment.

## Repository

- Repository: [magnus919/agent-skills](https://github.com/magnus919/agent-skills)
- Primary language: Python
- License: MIT
- Stars: 212
- Forks: 26
- Open issues: 6
- Created: 2026-07-11
- Last pushed: 2026-12-09
- Main topics: agent-skills, agentskills, ai-agents, automation, llm
- Latest visible release: [v0.10.0](https://github.com/magnus919/agent-skills/releases/tag/v0.10.0), published 2026-11-27

## Why This Repo Was Picked

It covers concrete PO work across the lifecycle instead of stopping at PRD drafting. `product-discovery` separates customer evidence from internal requests, provides stakeholder mapping and interview references, and preserves interpretation gaps. `product-methodology` supplies RICE, MoSCoW, opportunity solution trees, decision logs, specs, and audience-specific communication. The repository also has product experimentation and analytics skills, reusable templates, evals, release history, and a host-neutral Agent Skills format.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [magnus919/agent-skills](https://github.com/magnus919/agent-skills) | Agent skills for discovery, methodology, experimentation, metrics, governance, and delivery | Won: broad PO coverage with explicit boundaries, templates, MIT license, and recent releases |
| [amermalas/PM-Discovery-Repo](https://github.com/amermalas/PM-Discovery-Repo) | Vendor-neutral discovery and delivery skills, templates, scripts, and synthetic examples | Strong alternative, but no recent push since 2026-09-24 and no adoption evidence |
| [falkgottlob/product-builder-toolkit](https://github.com/falkgottlob/product-builder-toolkit) | Large collection of PM templates, prompts, evals, and operating guides | Useful copy material, but more library-like, less coherent as an operating workflow, and only 3 stars |
| [aakarsh-hub/product-strategy-framework](https://github.com/aakarsh-hub/product-strategy-framework) | Discovery, validation, GTM, and strategy frameworks with templates | Static foundation last pushed in 2025, with no visible release or community proof |
| [evanish/reusable-PM-templates](https://github.com/evanish/reusable-PM-templates) | Reusable PM templates and methods for AI-assisted work | Already covered in the vault and narrower than the selected lifecycle workflow |

## What It Is

It is a large Agent Skills open-format repository: each skill is a folder with a `SKILL.md`, references, templates, and sometimes evals or scripts. It is closer to a versioned workflow and knowledge-pack library than a standalone product application. It can be selectively installed or read by compatible agent frameworks; the PO-relevant subset is mainly documentation and templates, not a product-system integration.

## Why It Is Useful For Product Owners

- Discovery: map knowledge holders and authority holders, plan interviews, separate reported preference from stronger evidence, and preserve unresolved gaps.
- Backlog refinement: use the product-methodology routing and spec template to clarify problem, scope, non-goals, edge cases, dependencies, and open questions before work enters delivery.
- Prioritization: use RICE for comparable proposals, MoSCoW for a constrained release, and opportunity solution trees to avoid jumping from a desired outcome directly to one solution.
- Stakeholder alignment: use the decision log and audience-specific communication guidance to make rationale, tradeoffs, ownership, and expected outcomes explicit.
- Experimentation: map risky assumptions, choose the lightest useful test, define guardrails and stopping rules, and record the decision impact.
- Metrics: define outcome trees, leading and lagging indicators, countermetrics, event contracts, and instrumentation QA instead of treating a dashboard number as automatically trustworthy.

## How I Would Actually Use It

1. Start a discovery brief for a feature request, identify the knowledge holders and authority holders, and schedule interviews before writing requirements.
2. Run the `product-discovery` artifact-first review against an existing PRD, asking one consequential question at a time and recording interpretation gaps rather than polishing weak assumptions.
3. Convert validated evidence into an opportunity solution tree, then compare candidate branches with RICE or scope one branch with MoSCoW.
4. Copy the spec template for a refinement session and force explicit success metrics, non-goals, edge cases, dependencies, and deferred decisions.
5. Create a decision log entry for a roadmap tradeoff, including rejected options, evidence, decision owner, and expected outcome.
6. Turn the riskiest assumption into an experiment brief, choose an interview, prototype, concierge test, fake door, feature flag, or A/B test, and define guardrails before running it.
7. Use the analytics skill to review whether the proposed success metric has a clear definition, owner, source, identity rule, and instrumentation QA plan.

## Limitations / Watch Outs

- It is an agent skill library, not a backlog, roadmap, analytics, or customer-research system of record.
- The repository is broad. Installing the full catalog creates choice overload and can bury the few workflows a PO actually needs.
- Most value depends on an agent correctly loading the right skill and the PO supplying real evidence. Templates can create the appearance of rigor without validating customer demand.
- The repository's own guidance is mostly method and documentation, with limited independent evidence that teams achieve better product outcomes by using it.
- Some skills route into a much larger technical catalog, so the practical setup and context burden can grow quickly.
- Frameworks such as RICE, opportunity solution trees, and experiment ladders are decision aids, not objective truth. Do not let a score substitute for judgment or customer evidence.
- The latest release is v0.10.0, so release churn and compatibility with a chosen agent host remain maintenance risks.

## Best Starting Points

- [README workflow router](https://github.com/magnus919/agent-skills#find-a-workflow)
- [Product discovery skill](https://github.com/magnus919/agent-skills/tree/main/product-discovery)
- [Product methodology skill](https://github.com/magnus919/agent-skills/tree/main/product-methodology)
- [RICE framework](https://github.com/magnus919/agent-skills/blob/main/product-methodology/references/rice-framework.md)
- [Opportunity solution trees](https://github.com/magnus919/agent-skills/blob/main/product-methodology/references/opportunity-solution-trees.md)
- [Spec template](https://github.com/magnus919/agent-skills/blob/main/product-methodology/references/spec-template.md)
- [Product experimentation skill](https://github.com/magnus919/agent-skills/tree/main/product-experimentation)
- [Product analytics and measurement skill](https://github.com/magnus919/agent-skills/tree/main/product-analytics-and-measurement)
- [Releases](https://github.com/magnus919/agent-skills/releases)

## Metadata

- Scan date: 2026-12-10
- Canonical repository URL: https://github.com/magnus919/agent-skills
- Duplicate detection uses the canonical GitHub repository URL, normalized by owner and repository rather than note filename or title.
