---
title: product-management-skills
date: 2026-12-22
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/jpoindexter/product-management-skills
repo: jpoindexter/product-management-skills
status: recommended
---

# product-management-skills

## Verdict

This is genuinely worth a product owner's time if they use Codex or Claude and want repeatable decision workflows instead of generic framework summaries. The `/pm` router covers discovery, strategy, prioritization, roadmaps, PRDs, metrics, experiments, launch, stakeholders, and AI risk, with explicit inputs, outputs, quality gates, and escalation rules. It is still an early, single-contributor project with one star, so treat it as a useful operating kit to pilot, not an established standard.

## Repository

- Repository: [jpoindexter/product-management-skills](https://github.com/jpoindexter/product-management-skills)
- Primary language: Python
- License: MIT
- Stars: 1
- Forks: 0
- Open issues: 0
- Created: 2026-07-22
- Last pushed: 2026-12-10
- Main topics: agent-skills, ai-agents, claude-code, codex, experimentation, llm, product-discovery, product-management, product-strategy
- Releases: [v0.1.0](https://github.com/jpoindexter/product-management-skills/releases/tag/v0.1.0)
- Contributors shown by GitHub: 1 human contributor

## Why This Repo Was Picked

It won because it turns product methods into executable decision procedures rather than collecting disconnected templates. The repository has a `/pm` router, 15 named product skills across discovery, strategy, measurement, planning, launch, and AI products, an installer for both Codex and Claude, and a validation script. It is new to this vault, and its workflow contract is more useful for daily product decisions than the broader but more static template libraries considered.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
| --- | --- | --- |
| [jpoindexter/product-management-skills](https://github.com/jpoindexter/product-management-skills) | Operational skills and a `/pm` router for product decisions | Won: broad PO coverage, explicit quality gates, Codex support, new to the vault |
| [Josh-Amp/user-story-checker](https://github.com/Josh-Amp/user-story-checker) | Python and MCP checker for INVEST stories and Gherkin criteria | Useful but narrow: strong refinement tool, weak coverage beyond story quality |
| [DipakMajhi/product-management-skills](https://github.com/DipakMajhi/product-management-skills) | 83 Claude Code skills covering the PM lifecycle | Already covered and last pushed 2026-03-16; broader but stale for this scan |
| [Dengk3Li/product-manager-skill](https://github.com/Dengk3Li/product-manager-skill) | Four skills for decisions, roadmaps, grilling, and requirements traceability | Already covered; good traceability focus but smaller scope and no declared license |
| [Uxcel-Lab/product-skills](https://github.com/Uxcel-Lab/product-skills) | 21 PM skills plus 38 UX skills for AI assistants | Already covered; stronger adoption but last pushed 2026-07-02 and partly UX-focused |

## What It Is

This is a skill library for Codex and Claude, not a backlog application or product-management system of record. Each skill is a Markdown procedure that defines the required inputs, decision steps, output contract, quality gates, failure modes, and escalation rules for a specific product decision. The `/pm` command routes a product question to one primary skill and up to two companion skills, while `install.sh` creates links for Codex and Claude skill and command locations.

The repository includes `commands`, `skills`, `scripts`, an installer, a README, and a validator. It contains procedures and attribution to named product methods, not copied source books or a connected analytics, Jira, Linear, or roadmap database.

## Why It Is Useful For Product Owners

- Discovery: turn an ambiguous request into a problem, evidence needs, opportunity framing, and customer interview work before committing to a solution.
- Prioritization: compare initiatives with explicit value, confidence, risk, and opportunity cost instead of treating RICE or WSJF as automatic truth.
- Requirements: produce a PRD with a problem statement, scope, user stories, success metrics, risks, and open decisions.
- Roadmapping: convert feature lists into outcome-oriented Now, Next, Later or theme-based plans without inventing dates.
- Stakeholder alignment: make decision rights, trade-offs, assumptions, and unresolved disagreements visible.
- Measurement and experimentation: define metrics, guardrails, hypotheses, and result-based launch or iteration decisions.
- AI product work: assess AI fit, evaluation needs, and AI-specific risk before adding a model to a product.

## How I Would Actually Use It

1. Run `/pm Which onboarding problem should we investigate first?` with customer evidence and known constraints, then use the discovery and interview outputs to select the next research step.
2. Give `/pm` a backlog export and ask which items deserve the next discovery cycle. Require the output to show confidence, risk, opportunity cost, and missing evidence for every ranking.
3. Use the PRD skill on one approved opportunity, then reject any requirement that lacks a measurable outcome, explicit non-goal, or unresolved decision owner.
4. Turn an output-based roadmap into an outcome roadmap with `/pm`, checking that each theme has a target user outcome and a way to measure progress.
5. Before launching a feature, ask for an experiment plan with a primary metric, guardrails, decision thresholds, and a stop or iterate rule.
6. For an AI feature request, run the AI-fit and AI-risk skills before writing implementation requirements. Compare the AI option with a simpler non-AI alternative.
7. Add the repository validator to a small internal fork or CI job so broken skill metadata, router targets, and unresolved placeholders fail early.

## Limitations / Watch Outs

- Adoption evidence is weak: GitHub shows one star, no forks, no open issues, one release, and one visible human contributor.
- The last push was 2026-12-10, so the project is active enough to inspect but not demonstrably maintained by a broad community.
- Installation creates symlinks in user-level Codex and Claude directories. Review the installer before running it in a work environment.
- The procedures produce structured judgment aids, not verified customer evidence. A polished output can still encode weak assumptions or bad source data.
- It does not connect to Jira, Linear, product analytics, customer-feedback systems, or a roadmap system of record. Copying outputs into those tools remains manual.
- The framework set is opinionated and may create false precision if teams treat scores, gates, or evidence labels as substitutes for product judgment.
- The repository is primarily documented through Markdown skills, so teams must maintain local context, terminology, and decision records themselves.
- Source grounding is attribution to named methods, not independent validation that every workflow works in a specific organization.

## Best Starting Points

- [README and capability map](https://github.com/jpoindexter/product-management-skills#readme)
- [Install script](https://github.com/jpoindexter/product-management-skills/blob/main/install.sh)
- [Router command](https://github.com/jpoindexter/product-management-skills/blob/main/commands/pm.md)
- [Skills directory](https://github.com/jpoindexter/product-management-skills/tree/main/skills)
- [Product discovery skill](https://github.com/jpoindexter/product-management-skills/tree/main/skills/product-discovery)
- [Product prioritization skill](https://github.com/jpoindexter/product-management-skills/tree/main/skills/product-prioritization)
- [Product experiment skill](https://github.com/jpoindexter/product-management-skills/tree/main/skills/product-experiment)
- [Validation script](https://github.com/jpoindexter/product-management-skills/blob/main/scripts/validate.py)
- [Release history](https://github.com/jpoindexter/product-management-skills/releases)

## Metadata

- Scan date: 2026-12-22
- Canonical repository URL: https://github.com/jpoindexter/product-management-skills
- Duplicate detection uses the canonical GitHub repository URL, normalized as the unique owner/repository key across all Markdown files in the vault.
