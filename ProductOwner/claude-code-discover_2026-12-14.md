---
title: claude-code-discover
date: 2026-12-14
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/shinpr/claude-code-discover
repo: shinpr/claude-code-discover
status: recommended
---

# claude-code-discover

## Verdict

This is worth a product owner's time if discovery quality is the bottleneck before engineering starts. It turns product questions into opportunities, testable hypotheses, risk-appropriate validation, and reviewed PRDs that retain evidence and open risks. It is not a backlog system, research repository, or team collaboration product, and the Claude Code requirement makes it a pilot for teams already using that environment.

## Repository

- Repository: [shinpr/claude-code-discover](https://github.com/shinpr/claude-code-discover)
- Primary language: Not reported by GitHub
- License: MIT
- Stars: 12
- Forks: 2
- Open issues: 0
- Created: 2026-03-23
- Last pushed: 2026-08-29
- Main topics: `ai-agents`, `claude-code`, `claude-code-plugin`, `claude-code-skill`, `developer-tools`, `hypothesis-testing`, `product-discovery`, `product-management`
- Releases: v0.4.1 latest; five releases listed

## Why This Repo Was Picked

It covers a real PO failure point: teams writing a PRD before testing the assumption that could change the decision. The repository has separate recipes for vision, personas, discovery, validation, product blueprints, reflection, and PRD definition, plus agents for independent review, hypothesis verification, codebase analysis, and learning extraction. It beat broader PM skill catalogs because its workflow is narrower, more traceable, and directly connected to discovery decisions rather than merely generating more product documents.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [shinpr/claude-code-discover](https://github.com/shinpr/claude-code-discover) | Claude Code discovery recipes for hypotheses, validation, prototypes, and reviewed PRDs | Won: strongest evidence-to-decision loop for discovery with a manageable surface |
| [rajann44/pm-skills](https://github.com/rajann44/pm-skills) | One broad PM skill with strategy, discovery, execution, metrics, and templates | Useful, but broader and more framework-heavy; its validation is mostly author-provided scenarios |
| [naderelewa/Product-to-Prod](https://github.com/naderelewa/Product-to-Prod) | Evidence-tagged requirements, portfolio scoring, GTM, and release verification | Stronger end-to-end controls, but already covered in the vault and more plugin-oriented |
| [Waddling-Penguin/mogkit](https://github.com/Waddling-Penguin/mogkit) | Local review skills, discovery corpus tools, and a CLI workflow library | Practical, but its center of gravity is critique and interrogation rather than hypothesis validation |
| [falkgottlob/product-builder-toolkit](https://github.com/falkgottlob/product-builder-toolkit) | Large collection of PM templates, agent blueprints, and AI workflows | Broad and active, but the catalog is easier to browse than to operationalize as one discovery method |

## What It Is

`claude-code-discover` is a Claude Code plugin made of Markdown skills and separate agents. It is a repository-based product discovery workflow, not a hosted application. Recipes keep vision, personas, opportunities, hypotheses, validation results, prototypes, learnings, and PRDs under `docs/`, so later sessions can recover the evidence and decisions behind the current direction.

## Why It Is Useful For Product Owners

- Discovery: turn interviews, product ideas, or an existing product into opportunities and explicit hypotheses.
- Prioritization: rank validation work by the risk most likely to change the product decision, instead of testing whatever is easiest.
- Requirements: define a PRD only after evidence, scope, exclusions, and remaining assumptions are visible.
- User research: create evidence-backed personas and preserve validation results with the hypotheses they update.
- Experimentation: select a value, usability, feasibility, or viability test and record the result against the assumption.
- Stakeholder alignment: keep product principles, outcomes, decisions, and open risks in repository files that can be reviewed.
- Delivery coordination: hand a reviewed PRD and any self-contained prototype to an implementation workflow without losing the discovery trail.

## How I Would Actually Use It

1. Start with `/discover:recipe-discover` on a feature request and require the output to name the opportunity, assumptions, and validation priorities before anyone writes a PRD.
2. Run `/discover:recipe-validate` on the assumption most likely to change scope, using interviews, market research, a code spike, or a prototype according to the risk type.
3. Use `/discover:recipe-persona` on interview notes, support evidence, or usage context, then challenge any persona claim that lacks a source.
4. Generate the self-contained HTML prototype only for a usability question, test it with users, and attach the result to the hypothesis rather than treating the mockup as evidence by itself.
5. Run `/discover:recipe-reflect` after a validation cycle so the learning becomes reusable instead of disappearing in a meeting transcript.
6. Use `/discover:recipe-define` only when the evidence is sufficient to make an implementation decision, then review the PRD's scope, exclusions, assumptions, and traceability before handoff.

## Limitations / Watch Outs

- Claude Code with plugin marketplace and Skills support is a hard prerequisite for the intended workflow. Other assistants require manual adaptation.
- It does not replace Jira, Linear, a research repository, analytics, experiment infrastructure, or a roadmap system.
- The last GitHub push was 2026-08-29, so the five releases show useful history but do not prove current maintenance.
- Evidence traceability does not make the evidence representative, causal, or correct. A well-linked bad interview sample is still bad evidence.
- The generated prototype is a testing aid, not production UI, accessibility validation, or an experiment platform.
- The repository's public adoption is modest at 12 stars and 2 forks, and there is no independent outcome evidence that the recipes improve product decisions.
- Repository-based discovery can become process overhead if the team uses every recipe for small, reversible decisions.

## Best Starting Points

- [README](https://github.com/shinpr/claude-code-discover#readme) for installation, recipe selection, and the workflow model
- [Skills directory](https://github.com/shinpr/claude-code-discover/tree/main/skills) for the actual discovery recipes
- [Agents directory](https://github.com/shinpr/claude-code-discover/tree/main/agents) for independent review and verification roles
- [Latest release v0.4.1](https://github.com/shinpr/claude-code-discover/releases/tag/v0.4.1) for the current packaged version
- [Repository](https://github.com/shinpr/claude-code-discover) for the current source and release history

## Metadata

- Scan date: 2026-12-14
- Canonical repository URL: https://github.com/shinpr/claude-code-discover
- Duplicate detection uses the canonical GitHub repository URL as the unique key across all Markdown files in the vault.
