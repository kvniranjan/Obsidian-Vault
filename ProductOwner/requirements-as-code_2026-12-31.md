---
title: requirements-as-code
date: 2026-12-31
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/krish240574/requirements-as-code
repo: krish240574/requirements-as-code
status: recommended
---

# requirements-as-code

## Verdict

Worth a small pilot for a PO whose product team already works in Git and Markdown. RAC gives requirements, decisions, roadmaps, prompts, and design artifacts a shared structure, then adds inspection and indexing to expose missing context. It is still early, has zero stars and forks, and does not replace Jira, analytics, research evidence, or stakeholder judgment.

## Repository

- Repository: [krish240574/requirements-as-code](https://github.com/krish240574/requirements-as-code)
- Primary language: Python, based on `pyproject.toml` and the `src/rac` package; GitHub's language panel was not exposed
- License: MIT
- Stars: 0
- Forks: 0
- Open issues: Not exposed on the accessible GitHub page
- Created date: Not exposed on the accessible GitHub page
- Last pushed date: Not exposed on the accessible GitHub page
- Visible history: 146 commits
- Main topics: None listed on the accessible GitHub page

## Why This Repo Was Picked

The useful part is not the phrase "requirements as code." It is the narrow operating loop: create a requirement in Markdown, inspect it for missing context, improve it, and index the repository so humans and tools can find the product knowledge. That directly supports requirements quality, decision traceability, roadmap context, and AI handoff without forcing a PO to adopt a hosted application. The repository won over broader prompt libraries because it has an executable CLI, examples, tests, and a clear Git-based system-of-record model.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [krish240574/requirements-as-code](https://github.com/krish240574/requirements-as-code) | Python CLI for requirements, decisions, roadmaps, prompts, designs, inspection, improvement, and indexing | Won because it turns product artifacts into a repeatable, inspectable Git workflow with low vendor lock-in |
| [amermalas/PM-Discovery-Repo](https://github.com/amermalas/PM-Discovery-Repo) | Large vendor-neutral discovery and delivery skill stack with templates and an AI front door | Stronger discovery breadth, but larger adoption surface and more dependent on an AI skill workflow |
| [deanpeters/AI-Augmented-Product-Discovery-Lab](https://github.com/deanpeters/AI-Augmented-Product-Discovery-Lab) | Ten discovery skills, prompts, canvases, and use-case evaluations | Useful for discovery workshops, but less suitable as a durable product-knowledge system of record |
| [messeb/skills](https://github.com/messeb/skills) | Product discovery, research, requirements, stakeholder, and validation skills | Already covered in the vault and broader than the focused artifact workflow needed here |
| [specscore/specscore](https://github.com/specscore/specscore) | Structured Markdown and YAML specifications with requirements, acceptance criteria, plans, and tasks | Already covered in the vault; more execution-spec oriented and less focused on decisions, roadmaps, and product context |

## What It Is

RAC is a Python CLI toolkit, not a backlog application or a template-only repository. It stores product artifacts as plain Markdown, supports types such as requirements, decisions, roadmaps, prompts, and designs, and provides commands to initialize, inspect, improve, index, and explore those artifacts. The repository includes a `rac` package, examples, tests, a terminal explorer, and GitHub workflow files.

## Why It Is Useful For Product Owners

- Backlog refinement: inspect a proposed requirement before it reaches engineering and identify missing context, scope, or acceptance detail.
- User stories and acceptance criteria: keep a requirement's context and observable criteria in a versioned file instead of leaving the rationale in chat.
- Prioritization: connect a decision or roadmap artifact to the reason a work item exists, then review that reasoning in the same change history.
- Stakeholder alignment: use decision files as a reviewable record of alternatives, constraints, and the chosen direction.
- Roadmap planning: store roadmap artifacts beside requirements so a roadmap item can be traced back to the product knowledge behind it.
- Delivery coordination: give engineers and coding agents a stable Markdown context source without pretending that the CLI is a project tracker.
- AI handoff: inspect and index the product context before an AI tool consumes it, reducing the chance that an agent works from incomplete or scattered instructions.

## How I Would Actually Use It

1. Install RAC in a small product repository and run `rac init requirement` for one upcoming feature, not the whole backlog.
2. Write the problem, user, constraints, non-goals, and acceptance criteria in the generated Markdown file.
3. Run `rac inspect` on that file during refinement and turn every missing-context finding into a PO follow-up question or an explicit assumption.
4. Create a decision artifact for a disputed trade-off and review it through Git so the chosen option and rejected alternatives remain visible.
5. Add a roadmap artifact that links a near-term outcome to the requirements and decisions supporting it.
6. Run `rac inspect .` and `rac index --json` in CI or a weekly review to find orphaned, incomplete, or hard-to-discover product artifacts.
7. Give the indexed Markdown context to a coding agent only after a human PO review confirms that the requirement and decision files are current.

## Limitations / Watch Outs

- This is an early project with zero stars, zero forks, no visible release section, and no independent evidence of adoption or delivery outcomes.
- Git is the system of record. That is useful for engineering teams, but it is a poor substitute for Jira, Linear, a roadmap tool, customer research storage, or analytics.
- The repository is forked from `asdecided/core`, so teams should review whether the fork's direction, package naming, and compatibility fit their needs.
- The README says the project is evolving quickly. The PyPI package name has also changed to `rac-core` in the upstream project's changelog, so installation guidance should be checked before rollout.
- Inspection can identify missing structure and context, but it cannot judge whether the problem is important, the evidence is credible, or the chosen priority is politically and commercially sound.
- A Markdown repository can become another documentation graveyard if the PO does not make artifact review part of refinement, decision, and release routines.
- The accessible GitHub page did not expose open-issue count, created date, last-pushed date, language statistics, or repository topics, so those fields are recorded as unavailable rather than guessed.

## Best Starting Points

- [README](https://github.com/krish240574/requirements-as-code/blob/main/README.md) for the artifact model, commands, and installation
- [Examples](https://github.com/krish240574/requirements-as-code/tree/main/examples) for sample product artifacts
- [`rac` CLI package](https://github.com/krish240574/requirements-as-code/tree/main/rac) for command behavior and entry points
- [Source package](https://github.com/krish240574/requirements-as-code/tree/main/src/rac) for the implementation of inspection and indexing
- [Tests](https://github.com/krish240574/requirements-as-code/tree/main/tests) for the supported behavior that is actually checked
- [License](https://github.com/krish240574/requirements-as-code/blob/main/LICENSE) for reuse terms

## Metadata

- Scan date: 2026-12-31
- Canonical repository URL: https://github.com/krish240574/requirements-as-code
- Duplicate detection uses the canonical GitHub repository URL, normalized by lowercase owner and repository name, across all Markdown files in the Obsidian vault.
- Evidence note: repository facts and workflow claims were checked against the accessible GitHub repository page, README, repository tree, and upstream changelog search result on 2026-12-31.
