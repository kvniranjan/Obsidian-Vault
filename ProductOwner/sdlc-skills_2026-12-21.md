---
title: sdlc-skills
date: 2026-12-21
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/arozumenko/sdlc-skills
repo: arozumenko/sdlc-skills
status: recommended
---

# sdlc-skills

## Verdict

This is worth a product owner's time if they work in a git repository and are willing to use an AI agent as a structured discovery assistant. The product-management factory covers the hard middle of PO work, from a raw request to an evidence-backed, prioritized hypothesis with a handoff record, instead of stopping at a polished PRD. It is not a plug-and-play product system: setup is CLI and agent-host dependent, the workflow is opinionated, and the repository does not prove that its evaluations translate into better product outcomes.

## Repository

- Repository: [arozumenko/sdlc-skills](https://github.com/arozumenko/sdlc-skills)
- Primary language: JavaScript
- License: MIT
- Stars: 31
- Forks: 11
- Open issues: 6
- Created: 2026-04-08
- Last pushed: 2026-12-21
- Main topics: none listed
- Current documented version: 0.3.10, dated 2026-12-19 in the changelog; no GitHub release objects were listed

## Why This Repo Was Picked

It fills a gap in the vault: a PO discovery workflow that makes evidence, outcome ratification, prioritization, and handoff explicit in version-controlled Markdown. The `product-management` factory has two clear roles, ten local skills, a seeded discovery folder, generated status boards, and a promotion gate that requires a ratified outcome, verified risky assumptions, prioritization, and feasibility acknowledgement. That is materially more useful for day-to-day product work than another unconnected collection of prompts.

It also has visible maintenance evidence. The repository was pushed on the scan date, the changelog documents frequent versioned changes, and recent commits add or test concrete workflow rules. The selection is still based on repository evidence, not a claim that the agent evaluations establish product impact.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [arozumenko/sdlc-skills](https://github.com/arozumenko/sdlc-skills) | Agent factories and skills for discovery, delivery, QA, and research across AI IDEs | Won because its PO factory links intake, evidence, outcomes, prioritization, and engineering handoff in one usable loop |
| [shaan-ad/pm-os](https://github.com/shaan-ad/pm-os) | 27 Claude Code PM skills covering PRDs, research, planning, status, and launches | Broad and practical, but its last push was in April 2026 and it is more of a command collection than an evidence-gated discovery pipeline |
| [hardiktiwari/PM-operating-OS](https://github.com/hardiktiwari/PM-operating-OS) | Persistent product context, skills, product dossiers, and Cursor onboarding | Useful workspace pattern, but Cursor-specific setup and a May 2026 last push reduce current cross-host value |
| [afterstate-labs/agentic-os](https://github.com/afterstate-labs/agentic-os) | Meta-repo structure for plans, tickets, handovers, verification, and project memory | Strong delivery discipline, but it is engineering-control oriented and does not provide a comparable product discovery team |
| [carlvellotti/carls-product-os](https://github.com/carlvellotti/carls-product-os) | A well-used personal Claude Code workspace for product and business work | Strong adoption signal, but it is a personal operating model with less explicit discovery governance and is already covered in the vault |

## What It Is

This is a JavaScript-based content and installation layer for AI-assisted software delivery. It contains role-based agents, reusable skills, team factories, a registry for internal and external skills, and an `npx` installer that targets Claude Code, Cursor, Windsurf, GitHub Copilot CLI, and Codex.

The relevant part is the `product-management` factory. It installs a `product-owner` agent and a `discovery-researcher` agent, adds ten discovery skills, and seeds a plain-Markdown `docs/discovery/` workspace. It is a workflow framework and agent content repository, not a backlog database, analytics product, or replacement for Jira, Linear, or a research repository.

## Why It Is Useful For Product Owners

- Backlog refinement: turns raw feature requests, complaints, and ideas into explicit Problem and Hypothesis records instead of immediately writing tickets.
- Discovery: creates persona cards, journey maps, opportunity trees, stakeholder interview material, and evidence records.
- Requirements quality: forces an outcome anchor and a testable hypothesis before a solution is treated as ready.
- Prioritization: ranks incubating bets with RICE by default, with WSJF and ICE available, and derives confidence from evidence bands rather than guessing a confidence number.
- Stakeholder alignment: keeps decisions, outcome ratification, assumptions, evidence, and promotion status in readable Markdown that can be reviewed in git.
- Delivery coordination: hands only promoted hypotheses with a ratified outcome to the BA role for groomed backlog work, keeping discovery and implementation responsibilities separate.
- Governance: the read-only discovery status dashboard shows which gate item is missing and what action should happen next.

## How I Would Actually Use It

1. Install the product-management factory into a product repository, then put a support request or sales complaint into `docs/discovery/evidence/intake/`.
2. Run intake triage on a request such as "enterprise customers need PDF exports" and accept the resulting Act Now, Plan Next, Collect More Signal, or Decline-or-Defer verdict.
3. Build the affected persona and journey, then run the journey-to-hypotheses pass to expose missing bets rather than copying the existing backlog uncritically.
4. Use define-outcomes to turn an attractive feature idea into a dated, measurable outcome with an explicit ratification decision.
5. Dispatch the discovery researcher for stakeholder interviews or desk research when a risky assumption needs evidence, and keep the evidence linked to the hypotheses it tests.
6. Run the grill and prioritization steps only after verification, then inspect the generated priority board and discovery-status dashboard before committing work.
7. Hand a promoted hypothesis to the BA or delivery workflow as the brief for user stories and acceptance criteria, while keeping unverified bets out of the committed backlog.

## Limitations / Watch Outs

- Setup is not lightweight. The recommended path uses `npx` to install from GitHub, and npm 12 may require `--allow-git=all`; teams must also understand their target agent host.
- The product-management factory currently targets Claude Code most directly. The repository documents other targets, but cross-host behavior needs local verification.
- It writes a disciplined Markdown workspace, not a system of record. Tracker cross-checks are optional and degrade to `n/a` without the relevant CLI.
- The workflow is opinionated. A team with a different taxonomy, outcome model, or approval process will need to adapt the seeded conventions rather than accept them as truth.
- The repository includes author-run evaluation cases and recent model-generated evaluation claims. Those are useful engineering signals, not independent evidence of improved discovery, prioritization, or shipped product outcomes.
- The factory is adapted from PetroczyP/PO-RnD and draws on other upstream skills. Review attribution and notices before redistributing or substantially modifying the content.
- Recent activity is a positive signal, but it also means churn. Pin a version for team use and read the changelog before updating an existing installation.
- There are six open issues, no GitHub release objects, no listed topics, and modest adoption. Treat it as a promising maintained toolkit, not an established product standard.

## Best Starting Points

- [Repository README](https://github.com/arozumenko/sdlc-skills/blob/main/README.md) for installation paths, target hosts, and the factory catalog
- [Product Management factory README](https://github.com/arozumenko/sdlc-skills/blob/main/bundles/product-management/README.md) for roles, skills, pipeline, and seeded artifacts
- [Product Management onboarding](https://github.com/arozumenko/sdlc-skills/blob/main/docs/onboarding/product-management.md) for greenfield, existing-backlog, and hybrid adoption paths
- [Shared product-management instructions](https://github.com/arozumenko/sdlc-skills/blob/main/bundles/product-management/instructions.md) for sequencing, evidence handling, and the promotion gate
- [Changelog](https://github.com/arozumenko/sdlc-skills/blob/main/CHANGELOG.md) before pinning or updating a version
- [Discovery scaffold](https://github.com/arozumenko/sdlc-skills/tree/main/bundles/product-management/discovery-scaffold) for the files and lifecycle conventions that land in a project

## Metadata

- Scan date: 2026-12-21
- Canonical repository URL: https://github.com/arozumenko/sdlc-skills
- Duplicate detection uses the canonical GitHub repository URL, normalized to the owner/repository key, across all Markdown files in the Obsidian vault.
