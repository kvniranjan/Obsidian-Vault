---
title: TeamOSTemplate
date: 2026-12-08
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/AndyMelnykov/TeamOSTemplate
repo: AndyMelnykov/TeamOSTemplate
status: recommended
---

# TeamOSTemplate

## Verdict

Worth a product owner's time if the team has scattered discovery evidence, PRDs, decisions, and delivery context. This is a serious version-controlled product operating model, not a polished backlog application, and it requires adaptation to the team's tools and vocabulary. The useful part is the explicit chain from signal to hypothesis to validation to PRD to handoff, with integrity checks that expose missing links.

## Repository

- Repository: [AndyMelnykov/TeamOSTemplate](https://github.com/AndyMelnykov/TeamOSTemplate)
- Primary language: Python
- License: CC BY-NC 4.0, according to the repository LICENSE file; GitHub has no SPDX license classification
- Stars: 3
- Forks: 0
- Open issues: 0
- Created: 2026-07-19
- Last pushed: 2026-12-08
- Main topics: agent-skills, AI-native, AI workflows, Claude Code, context engineering, knowledge management, organizational knowledge, product development, product discovery, product management, product management system, product operations
- Releases: none listed

## Why This Repo Was Picked

It won because it gives a PO a usable operating spine rather than another isolated PRD template. The repository includes a realistic example product, signal and hypothesis stores, experiment artifacts, a feature join table, canonical PRD and ticket handoff paths, analytics sweep workflows, integrity checks, decision records, and install guidance for both greenfield and existing products. It is also unusually honest about what is partial, planned, out of scope, or still manual.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
| --- | --- | --- |
| [AndyMelnykov/TeamOSTemplate](https://github.com/AndyMelnykov/TeamOSTemplate) | Version-controlled product context connecting evidence, hypotheses, validation, PRDs, handoff, and metrics | Won: strongest end-to-end PO workflow, concrete files and checks, low infrastructure burden, and candid limits |
| [stylusnexus/agent-plugins](https://github.com/stylusnexus/agent-plugins) | 12 agent plugins covering product strategy, shipping, reviews, security, and go-to-market | Useful, but broad and agent-execution focused; the PO operating model is only one pack inside a much larger marketplace |
| [roy-tong/Askovo](https://github.com/roy-tong/Askovo) | CLI, MCP, and agent skill for empirical research, demand validation, counterevidence, and decision replay | Strong discovery candidate, but narrower than the selected repo and more dependent on research execution and external evidence acquisition |
| [codalio/codalio-blueprint](https://github.com/codalio/codalio-blueprint) | PRD, MVP, GTM, backlog-document generation, code review, and delivery measurement skills | Practical, but optimized for coding-agent planning and review rather than an enduring product knowledge system |
| [MarieEilers/product-skills](https://github.com/MarieEilers/product-skills) | Product-owner coaching skill for challenging assumptions and giving direct feedback | Promising and easy to try, but currently one main skill with little evidence of a broader workflow or durable artifact model |

## What It Is

TeamOSTemplate is a version-controlled product operating system and context template, not a web application and not a system-of-record integration. It contains Markdown documentation, CSV and YAML structures, Python scripts, GitHub Actions, Claude Code commands and skills, templates, tests, a seeded example product, and evaluation materials. Its central design is a structured tree with routers, naming conventions, a feature-index join table, shared reference definitions, raw evidence beside derived summaries, and explicit human approval boundaries.

The operating loop is signals, hypotheses, validation, prototyping, PRDs, engineering handoff, rollout, measurement, and new signals. The repository owns the product context and PRD-to-ticket handoff; engineering execution and most external-tool adapters remain outside its scope.

## Why It Is Useful For Product Owners

- Backlog refinement: trace a proposed item to the signal, hypothesis, PRD, acceptance criteria, tickets, and open questions instead of refining an orphaned ticket.
- User stories and acceptance criteria: use the canonical PRD and handoff path so acceptance criteria become an input to specifications, tickets, and tests.
- Prioritization: keep hypotheses, reach, validation status, risk, and evidence visible before ranking work; the structure does not pretend that a score is objective.
- Discovery: capture customer calls, feature requests, analytics shifts, and research as signals, then promote only selected signals into explicit hypotheses and validation work.
- Stakeholder alignment: use shared vocabulary, decision records, human approval gates, and source references to separate evidence, interpretation, ownership, and unresolved disagreement.
- Roadmap planning: connect features through the join table and inspect whether their PRDs, RFCs, designs, tickets, experiments, and rollout artifacts actually exist.
- Metrics and experimentation: define metric watches, experiment artifacts, expected results, and analytics sweeps that can turn a missed target or sharp movement into a new signal.
- Delivery coordination: hand approved PRDs through to specs and tickets while keeping engineering implementation out of the PO context model's ownership boundary.

## How I Would Actually Use It

1. Clone the repo and replace the seeded `example_product` vocabulary with one real product area, keeping the directory shape until the team has a reason to change it.
2. Log the next five customer requests and call summaries as signals, preserving source references and distinguishing repeated evidence from one-off opinions.
3. Promote one recurring problem to a hypothesis, record the proposed validation path, and attach the experiment or research result before allowing a PRD to move beyond draft.
4. Use the feature-index join table during refinement to identify a feature's PRD, design link, RFC, tickets, metrics, experiments, and bug investigations, then create only the missing artifacts.
5. Draft a PRD with the repository's canonical template, review acceptance criteria with engineering, and use the `to-spec` and `to-tickets` paths for a consistent handoff.
6. Run the reference and integrity checks in CI so broken links, missing join-table entries, malformed artifacts, and stale workflow assumptions become visible instead of silently spreading.
7. Adapt the analytics sweep to one real metric watch, review the generated signal weekly, and record what changed in the decision rather than treating the dashboard as the conclusion.

## Limitations / Watch Outs

- This is not Jira, Linear, a roadmap UI, a support desk, a CRM, or an analytics warehouse. The team still needs adapters or links to those systems.
- The loop is only partly closed. Support-desk ingestion is not implemented, rollout outcomes beyond watched metrics are manual, and some planned signal intake remains unfinished.
- The repository is tuned to one example product and one team's taxonomy. Copying the folders wholesale will create ceremony unless the team deliberately trims them.
- It is Claude Code-centered in its commands and skills, even though the underlying Markdown, CSV, YAML, and scripts can be used manually or with other agents.
- The system detects missing or inconsistent artifacts but does not resolve them automatically. A feature index can still become stale, and content conflicts or staleness are not fully detected.
- The seeded metrics and research are examples. The repository's evaluation reports author-run results, not independent proof that the model improves real product outcomes.
- There is no release history, adoption proof is modest at 3 stars, and the non-commercial license needs review before any commercial reuse or redistribution.
- Setup is lighter than running a product platform but still requires a clone, vocabulary migration, discipline around canonical writes, and enough Git or scripting comfort to keep the context maintained.

## Best Starting Points

- [README and adoption overview](https://github.com/AndyMelnykov/TeamOSTemplate#readme)
- [Product loop definition and stage status](https://github.com/AndyMelnykov/TeamOSTemplate/blob/main/reference/product-loop.md)
- [Install an existing product](https://github.com/AndyMelnykov/TeamOSTemplate/blob/main/docs/install-existing-product.md)
- [Install from scratch](https://github.com/AndyMelnykov/TeamOSTemplate/blob/main/docs/install-from-scratch.md)
- [Example product context](https://github.com/AndyMelnykov/TeamOSTemplate/tree/main/product-development)
- [Templates](https://github.com/AndyMelnykov/TeamOSTemplate/tree/main/templates)
- [Evaluation task set and results](https://github.com/AndyMelnykov/TeamOSTemplate/tree/main/evaluation)
- [Integrity checks](https://github.com/AndyMelnykov/TeamOSTemplate/tree/main/scripts/integrity-checks)
- [Release history](https://github.com/AndyMelnykov/TeamOSTemplate/releases)

## Metadata

- Scan date: 2026-12-08
- Canonical repository URL: https://github.com/AndyMelnykov/TeamOSTemplate
- Duplicate detection uses the canonical GitHub repository URL, normalized to owner/repo identity, across all Markdown files in the vault.
