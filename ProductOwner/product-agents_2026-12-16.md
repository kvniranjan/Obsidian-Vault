---
title: Product Agents
date: 2026-12-16
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/cetsell/product-agents
repo: cetsell/product-agents
status: recommended
---

# Product Agents

## Verdict

This is worth a product owner's time if the team already works in Git and is willing to maintain a product knowledge base. It is more than a prompt pack: it connects bets, evidence, metrics, decisions, tickets, experiments, sprint health, and recurring rituals, with files that remain reviewable after the chat ends. The blunt downside is that it is an early, Claude Code-centered operating layer with only 2 stars, no forks, no releases, and no independent adoption evidence.

## Repository

- Repository: [cetsell/product-agents](https://github.com/cetsell/product-agents)
- Owner/repo: `cetsell/product-agents`
- Primary language: Not reported by GitHub. The repository is mostly Markdown and YAML, with JavaScript validation scripts.
- License: MIT
- Stars: 2
- Forks: 0
- Open issues: 0
- Created: 2026-05-08
- Last pushed: 2026-10-29
- Main topics: None listed on GitHub

## Why This Repo Was Picked

The vault already contains many AI product skill collections, PRD templates, discovery frameworks, and lightweight operating systems. This repository won because it closes more of the operating loop: its skills leave dated artifacts, its context files connect product decisions to evidence and metrics, and its proactive runs can turn freshness, roadmap, signals, and sprint checks into reviewable issues or pull requests. It also has static checks, behavioral eval fixtures, explicit human approval before issue-tracker writes, and a zero-MCP fallback that can continue from pasted exports.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
| --- | --- | --- |
| [cetsell/product-agents](https://github.com/cetsell/product-agents) | 31 PM skills, product context, evidence loops, metrics, experiments, cadence, and proactive runs | Won because it connects decision quality to an ongoing operating loop and leaves inspectable artifacts. |
| [aakashg/product-growth-team-os](https://github.com/aakashg/product-growth-team-os) | Team OS starter kit, analytics registries, five shared skills, adoption playbook, and migration path | Stronger community signal with 48 stars and 22 forks, but narrower skill coverage and more starter-kit than operating-loop depth. |
| [huntsyea/product-skills](https://github.com/huntsyea/product-skills) | Four Claude skills for discovery, JTBD, Shape Up, and story mapping | Useful for focused discovery, but it does not cover metrics, delivery cadence, evidence storage, or recurring team operations. |
| [tomershahar/team-foundry](https://github.com/tomershahar/team-foundry) | Cross-tool CLI that scaffolds outcomes, decisions, quality bars, and team context | More portable and operationally mature, but it is a context scaffold rather than a PO workflow library with decision and measurement skills. |
| [mattgierhart/PRD-driven-context-engineering](https://github.com/mattgierhart/PRD-driven-context-engineering) | Gated PRD lifecycle, typed IDs, knowledge graph, hooks, and agent memory | Ambitious and interesting, but more engineering-heavy and Claude-oriented than the selected repository's day-to-day PO coverage. |

## What It Is

This is a Claude Code plugin and Git repository template for a product team's shared operating layer. It provides 31 skills, three agents, product and team context files, templates, analytics definitions, roadmap and betting artifacts, signals intake, proactive routines, GitHub workflow hooks, and evaluation fixtures. It is not a backlog or analytics system of record, and it does not contain application source code or meeting recordings.

## Why It Is Useful For Product Owners

- Backlog refinement: `/issue-creator` turns a problem, criteria, hypothesis, and analytics need into a ticket draft that an engineer can start from.
- User stories and acceptance criteria: `/pm-super-agent` scopes a small buildable version and proposes a ticket list inside a PRD artifact.
- Prioritization: `/strategy` and the betting table force the team to name the bet, the evidence, and the assumption that would change the decision.
- Discovery: `/evidence-loop`, `/judge`, and signals triage separate facts, assumptions, open questions, and decisions with cited sources.
- Roadmap planning: roadmap, current-bet, decision, and experiment templates connect planned work to outcomes and dated baselines.
- Stakeholder alignment: decision records and principles reduce repeated taste and scope debates, while the human approval guardrail keeps external writes explicit.
- Metrics and experimentation: `/data-analyst`, `/ab-test-setup`, `/eval-runner`, and analytics definitions create a path from hypothesis to metric, test plan, result, and decision.
- Delivery coordination: `/sprint-health`, cadence notes, freshness checks, and launch gates expose stale tickets, blockers, and missing evidence before the sprint or launch is over.

## How I Would Actually Use It

1. Fill `product/context.md` with the North Star, three product pillars, dated baselines, team ownership, and the source of truth for each key question.
2. Use `/triage` on a weekly export of support requests, bugs, and stakeholder asks; require every item to become a named bet, a declined request with a reason, or an open decision.
3. Run `/strategy` before roadmap commitment and preserve the ranked call, evidence appendix, and assumption that would reverse it.
4. Run `/pm-super-agent` on the winning bet, then inspect the generated PRD and ticket list for scope, measurable outcomes, and missing acceptance detail.
5. Use `/issue-creator` to draft implementation tickets with the product hypothesis and instrumentation requirements before an engineer starts work.
6. Register an experiment with `/ab-test-setup`, including the primary metric, guardrails, sample-size logic, end date, and ship-or-kill rule.
7. Run `/sprint-health` and `/check-artifacts` before the weekly decision meeting so stale tickets, missing baselines, and launch-gate gaps become an explicit agenda.

## Limitations / Watch Outs

- Adoption evidence is weak: GitHub shows 2 stars, 0 forks, 0 releases, and no independent case studies.
- The repository is Claude Code-centered. The files are portable in principle, but the plugin commands, model frontmatter, hooks, and eval workflow are not a turnkey Codex or Jira experience.
- Setup still requires disciplined context maintenance, repository conventions, optional MCP servers, and possibly Anthropic and Linear secrets for automated runs.
- The behavioral evaluation is author-run on a fictional product; the README says the official `claude plugin eval` command has not yet been run.
- It creates artifacts and drafts, not truth. Weak baselines, biased signals, or stale context can make bad decisions look well documented.
- It does not replace Jira, Linear, a warehouse, customer research storage, or a release system. The team still owns synchronization and permissions.
- The 31-skill surface can create choice overload. Start with context, strategy, evidence-loop, issue-creator, sprint-health, and check-artifacts instead of installing everything mentally at once.
- Automated routines can touch sensitive product, customer, and analytics material. Review the repository's data-handling rules before adding real exports or credentials.

## Best Starting Points

- [README](https://github.com/cetsell/product-agents#readme): installation, repo map, skill catalog, quality checks, and limitations.
- [Product context template](https://github.com/cetsell/product-agents/blob/master/product/context.md): the first file to adapt.
- [Templates](https://github.com/cetsell/product-agents/tree/master/templates): bet briefs, decision records, feature specs, retrospectives, and weekly updates.
- [Product skills](https://github.com/cetsell/product-agents/tree/master/.claude/skills): inspect `strategy`, `evidence-loop`, `issue-creator`, `sprint-health`, and `check-artifacts` first.
- [Proactive runs](https://github.com/cetsell/product-agents/blob/master/proactive/runs.yml): see what can become scheduled or trigger-based work.
- [Evaluation summary](https://github.com/cetsell/product-agents/blob/master/evals/summary.md): understand the scope and limits of the reported skill checks.
- [Maintenance guide](https://github.com/cetsell/product-agents/blob/master/MAINTENANCE.md): determine the ongoing ownership burden before adopting it.

## Metadata

- Scan date: 2026-12-16
- Canonical repository URL: https://github.com/cetsell/product-agents
- Duplicate detection uses the canonical GitHub repository URL, normalized by owner and repository name, across all Markdown files in the vault.
