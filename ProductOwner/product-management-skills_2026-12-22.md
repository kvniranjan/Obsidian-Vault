---
title: product-manager-skill
date: 2026-12-28
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/Dengk3Li/product-manager-skill
repo: Dengk3Li/product-manager-skill
status: recommended
---

# product-manager-skill

## Verdict

Worth a focused trial for a PO working with coding agents, especially when requirements drift between a product decision and implementation. It gives a usable boundary between product ownership and engineering work, with explicit scope, non-goals, acceptance, evidence, and release review. It is not proven software: the repository has zero stars, one fork, no declared open-source license, and no independent evidence that the workflow improves delivery outcomes.

## Repository

- Repository: [Dengk3Li/product-manager-skill](https://github.com/Dengk3Li/product-manager-skill)
- Primary language: Not reported on the accessible GitHub page
- License: No open-source license declared in the repository
- Stars: 0
- Forks: 1
- Open issues: Not reported on the accessible GitHub page
- Created date: Not exposed on the accessible GitHub page
- Last pushed date: Not exposed on the accessible GitHub page
- Latest visible release: [v0.3.1](https://github.com/Dengk3Li/product-manager-skill/releases/tag/v0.3.1), released 08 Sep
- Main topics: `agent-skills`, `codex`, `product-management`, `product-requirements`

## Why This Repo Was Picked

Most candidates in this scan were broad PM prompt libraries, lifecycle template collections, or tools that require a full hosted application. This repository is narrower and more useful for daily product work with an agent: it separates Direct, Coordinated, and Controlled planning; keeps required scope distinct from optional scope and non-goals; and provides a requirements traceability checker that can report delivery coverage, blockers, evidence, and human acceptance. It also explicitly refuses to let product clarification silently authorize code changes or task creation.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [Dengk3Li/product-manager-skill](https://github.com/Dengk3Li/product-manager-skill) | Four agent skills for decisions, grilling, roadmaps, and requirements traceability | Won because it has the clearest product-authority and evidence boundary with a small setup footprint |
| [quitecommlt/product-manager-skill](https://github.com/quitecommlt/product-manager-skill) | Claude Code skill for PRDs, prioritization, roadmaps, metrics, and stakeholder artifacts | Useful but broad and one-commit; less explicit about requirement-to-delivery traceability |
| [guhcostan/product-superpowers](https://github.com/guhcostan/product-superpowers) | 18 composable skills spanning discovery, PRDs, stories, prioritization, and launch | Strong coverage, but larger workflow surface, Claude Cowork emphasis, and no product description or topics on GitHub |
| [dhanesh/manifold](https://github.com/dhanesh/manifold) | CLI workflow and 13 PM templates for opportunity, MVP, launch, experiments, and roadmaps | More process-heavy and better suited to teams adopting its whole document workflow |
| [tpasson/sw-atlas](https://github.com/tpasson/sw-atlas) | Self-hosted collaborative timeline and roadmap planner with dependencies and change requests | A real planning application, but Docker, Go, Vue, PostgreSQL, and admin setup are too much for this scan's PO workflow target |

## What It Is

This is an Agent Skills package, not a backlog system or a general PM application. It contains four focused skills: product decisions, product grilling, product roadmaps, and product requirements. It also includes examples, plugin metadata, tests, a JSON requirements-traceability template, and a Python checker for report, align, delivery, and acceptance phases.

## Why It Is Useful For Product Owners

- Backlog refinement: turn a vague request into an outcome, required scope, optional scope, non-goals, and observable acceptance before creating work.
- User stories and acceptance criteria: give requirements durable IDs and link them to evidence instead of treating a polished story as proof of readiness.
- Prioritization: compare opportunities using evidence, confidence, risk, and opportunity cost rather than silently scoring guesses.
- Stakeholder alignment: use product grilling to surface the current decision frontier, trade-offs, owners, and unresolved material choices.
- Roadmap planning: create an evidence-based Now/Next/Later roadmap without inventing dates or treating every request as a commitment.
- Delivery coordination: split multi-part work into independently valuable packages with explicit dependencies while keeping architecture and task administration outside PO ownership.
- Release acceptance: audit coverage, blockers, verification, and human acceptance, then leave unverified required outcomes visible.

## How I Would Actually Use It

1. Paste a stakeholder request into `product-manager` and ask whether it needs a PRD, a smaller direct decision, or a controlled release boundary.
2. Use `product-grilling` on a medium-sized feature to force answers on target user, outcome, alternatives, risk, authority, and the decision that still needs a human.
3. Ask `product-manager` to produce required scope, optional scope, explicit non-goals, and acceptance for the next release before the team estimates it.
4. Use `product-roadmap` to convert validated opportunities into Now, Next, and Later outcomes, retaining confidence and evidence instead of made-up dates.
5. Create a requirements-traceability JSON file from the included template and run the checker during delivery to find missing implementation coverage or verification evidence.
6. Run the checker at acceptance and review only the required outcomes that remain unverified or lack the release-level human decision.
7. After launch, compare observed results with the original hypothesis and record whether the product decision worked, not merely whether the code shipped.

## Limitations / Watch Outs

- The repository has zero stars, one fork, six visible commits, and no independent adoption or outcome evidence.
- No open-source license is declared. Treat reuse, modification, and redistribution rights as unresolved until the author clarifies them.
- The accessible GitHub page did not expose created date, last pushed date, primary language, or an open-issue count, so those fields are recorded as unavailable rather than guessed.
- It is an agent workflow, not a Jira, Linear, roadmap, analytics, or customer-feedback system of record. You still need your real tools and source data.
- The requirements checker can verify structure and evidence links, but it cannot decide whether the user problem matters or whether the evidence is good.
- The four-skill boundary is sensible, but the workflow still depends on a compatible agent host, disciplined context files, and a human willing to make the consequential product decisions.
- The latest visible release is documentation and packaging focused. That is maintenance evidence, not proof of a new product capability or benchmark result.

## Best Starting Points

- [README](https://github.com/Dengk3Li/product-manager-skill/blob/main/README.md) for the operating model and installation commands
- [Product Manager skill](https://github.com/Dengk3Li/product-manager-skill/tree/main/skills/product-manager) for decisions, scope, and prioritization
- [Product Grilling skill](https://github.com/Dengk3Li/product-manager-skill/tree/main/skills/product-grilling) for dependency-aware product questions
- [Product Roadmap skill](https://github.com/Dengk3Li/product-manager-skill/tree/main/skills/product-roadmap) for evidence-based roadmap work
- [Product Requirements skill](https://github.com/Dengk3Li/product-manager-skill/tree/main/skills/product-requirements) for traceability and acceptance
- [Requirements traceability checker](https://github.com/Dengk3Li/product-manager-skill/blob/main/skills/product-requirements/scripts/check_requirements_traceability.py) for the delivery and acceptance audit
- [Release notes](https://github.com/Dengk3Li/product-manager-skill/releases/tag/v0.3.1) for the latest documented change

## Metadata

- Scan date: 2026-12-28
- Canonical repository URL: https://github.com/Dengk3Li/product-manager-skill
- Duplicate detection uses the canonical GitHub repository URL, normalized by lowercase owner and repository name, across all Markdown files in the Obsidian vault.
- Evidence note: repository facts were checked against the accessible GitHub repository page, README, release page, and repository files on 2026-12-28.
