---
title: product-team-ai-toolkit
date: 2026-12-02
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/mariogarcias/product-team-ai-toolkit
repo: mariogarcias/product-team-ai-toolkit
status: recommended
---

# product-team-ai-toolkit

## Verdict

This is worth a product owner's time if the team already uses Claude Code and wants a concrete story-to-release handoff. The backlog agent, acceptance-criteria skill, QA traceability, worked walkthrough, and reusable templates are more actionable than a generic prompt dump. It is not proven software: the repository is new, has zero stars and forks, and its workflow is tightly coupled to Claude Code and project-specific `CLAUDE.md` context.

## Repository

- Repository: [mariogarcias/product-team-ai-toolkit](https://github.com/mariogarcias/product-team-ai-toolkit)
- Primary language: Python
- License: MIT
- Stars: 0
- Forks: 0
- Open issues: 0
- Created: 2026-11-13
- Last pushed: 2026-11-19
- Main topics: ai-agents, claude-code, claude-code-agents, claude-code-plugin, clean-architecture, supabase, testing, user-stories
- Release: [v1.0.0](https://github.com/mariogarcias/product-team-ai-toolkit/releases/tag/v1.0.0), published 2026-11-19

GitHub API metadata and repository contents were checked on 2026-12-02. The README and checked-in walkthrough are the evidence for what the toolkit actually does.

## Why This Repo Was Picked

It won because it demonstrates a complete, usable handoff rather than merely listing PM prompts. `product-backlog` creates a user story, testable Given/When/Then criteria, edge cases, dependencies, size, and a suggested branch; `qa-test-plan` maps every criterion to tests; the walkthrough shows the same feature moving through QA, TDD, review, PR description, and release notes. The repository also has a plugin install path, templates, CI validation, a security policy, and a project-context pattern that can be adapted through `CLAUDE.md`.

The alternatives were either less complete, less maintained, more narrowly focused, or more obviously dependent on an unproven browser or agent setup.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [mariogarcias/product-team-ai-toolkit](https://github.com/mariogarcias/product-team-ai-toolkit) | Claude Code agents and skills from backlog refinement through QA, development, review, and release | Won: recent v1.0.0 release, real feature walkthrough, explicit PO and QA handoff, and reusable templates |
| [deanpeters/MITRE-ITK-Skills](https://github.com/deanpeters/MITRE-ITK-Skills) | 27 product-oriented discovery, stakeholder, ideation, evaluation, and retrospective skills | Strong discovery library, but last pushed 2026-07-21 and less connected to backlog execution or delivery handoff |
| [viswanathan-paramasivan/ba-po-toolkit](https://github.com/viswanathan-paramasivan/ba-po-toolkit) | Six browser tools for vision, stakeholder mapping, INVEST, RICE/WSJF, current state, and traceability | Very low setup burden, but no license, no visible maintenance after 2026-10-22, and weaker evidence of an integrated workflow |
| [marking/copilot-po-toolkit](https://github.com/marking/copilot-po-toolkit) | Azure DevOps prompts and Copilot agent configuration for backlog and sprint work | Useful for ADO teams, but requires VS Code, Copilot, and ADO tooling and is less portable than the selected repo |
| [falkgottlob/product-builder-toolkit](https://github.com/falkgottlob/product-builder-toolkit) | Large collection of product templates, agent blueprints, discovery kits, and measurement guides | Broad and potentially useful, but it is a static index pointing to a hosted library with no recent maintenance or integrated execution path |

## What It Is

This is a Claude Code plugin and file-based agent library for product, QA, engineering, and release work. It contains 11 agents, 2 skills, product and QA templates, a project-context example, installation scripts, CI checks, and a case-study walkthrough. It is not a backlog database, hosted product platform, analytics system, or tracker integration.

The product-facing pieces are `product-backlog`, `qa-test-plan`, `release-notes`, `acceptance-criteria`, and `bug-report`. The other agents extend the handoff into TDD, unit tests, code review, design patterns, documentation, Git, and pull requests.

## Why It Is Useful For Product Owners

- Backlog refinement: turn an idea into a bounded story with value, dependencies, size, edge cases, and a definition of ready.
- User stories and acceptance criteria: produce observable Given/When/Then criteria and explicitly list out-of-scope behavior.
- Prioritization: make the agent state the ordering method, value, effort, risk, dependencies, and Now/Next/Later grouping instead of hiding judgment behind a score.
- Discovery and stakeholder alignment: force missing product context, user roles, domain risks, and assumptions into the shared `CLAUDE.md` before writing work.
- Delivery coordination: hand a ready story directly to QA and engineering with traceable criteria, test cases, branch guidance, and a release checklist.
- Metrics and experimentation: use the structure as a review prompt for outcomes and risks, but bring actual product metrics and experiment design yourself because the repo does not provide an analytics layer.
- Release communication: convert completed work into role-aware, user-facing release notes rather than technical commit summaries.

## How I Would Actually Use It

1. Create a small `CLAUDE.md` for one product area with user roles, domain risks, commands, conventions, and ticket rules before installing the agents.
2. Give `product-backlog` one vague request and require a story with value, 3 to 6 testable criteria, edge cases, dependencies, size, and an explicit out-of-scope section.
3. Run the `acceptance-criteria` skill against an existing ticket during refinement, then reject any criterion that cannot map to an observable test.
4. Pass the resulting story to `qa-test-plan` and inspect the criterion-to-test traceability matrix before sprint commitment.
5. Use the walkthrough for a team exercise: run one small feature through backlog, QA, implementation, review, PR, and release-note handoffs, then compare the outputs with the team's current process.
6. Copy the included templates into the team's existing tracker or docs repository instead of creating a second system of record.
7. Use `release-notes` after a sprint, but verify every claim against the shipped behavior and add the customer impact and rollout limits manually.

## Limitations / Watch Outs

- Adoption proof is effectively absent: GitHub reports 0 stars, 0 forks, and 0 open issues.
- Maintenance is concentrated in a short burst around the 2026-11-19 v1.0.0 release. There is no long release history to establish durability.
- Claude Code is a hard dependency for the intended agent and plugin experience. The files can be read elsewhere, but the workflow is not tool-agnostic.
- The agents rely on a correct, maintained `CLAUDE.md`. Bad product context will produce confidently structured but wrong stories, priorities, or risk judgments.
- The examples are built around an iOS and Supabase project. The repository says it is project-agnostic, but teams with different systems still need to rewrite commands, risks, roles, and conventions.
- The agents do not connect to Jira, Azure DevOps, GitHub Projects, product analytics, customer research, experiment platforms, or release controls. Manual copy and verification remain necessary.
- Model choice does not remove product accountability. Acceptance criteria can be internally consistent while solving the wrong problem, and the repository's own case study is author-reported evidence rather than independent validation.
- Installing globally can change a user's Claude configuration. Review `install.sh`, plugin permissions, and backup behavior before using it in a shared environment.

## Best Starting Points

- [README](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/README.md)
- [Feature walkthrough](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/examples/marito-detailing/walkthrough.md)
- [Product backlog agent](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/agents/product-backlog.md)
- [QA test plan agent](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/agents/qa-test-plan.md)
- [Acceptance criteria skill](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/skills/acceptance-criteria/SKILL.md)
- [Product and QA templates](https://github.com/mariogarcias/product-team-ai-toolkit/tree/main/templates)
- [Case study](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/docs/case-study-marito-detailing.md)
- [Security policy](https://github.com/mariogarcias/product-team-ai-toolkit/blob/main/SECURITY.md)

## Metadata

- Scan date: 2026-12-02
- Canonical repository URL: https://github.com/mariogarcias/product-team-ai-toolkit
- Duplicate detection uses the canonical GitHub repository URL, normalized for case and trailing slash, across every Markdown file in the Obsidian vault.
