---
title: story-forge
date: 2026-12-03
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/davilafon-popm/story-forge
repo: davilafon-popm/story-forge
status: recommended
---

# story-forge

## Verdict

This is worth a product owner's time if the recurring bottleneck is turning requirements and designs into reviewable, testable stories. It goes beyond prompt generation by checking scope, extracting design evidence, separating sourced decisions from assumptions, linting criteria, publishing with safeguards, and learning from sprint bugs. It is still an early Claude plugin with only 2 stars, so treat it as a workflow to pilot, not a trusted replacement for a tracker or product judgment.

## Repository

- Repository: [davilafon-popm/story-forge](https://github.com/davilafon-popm/story-forge)
- Primary language: Python
- License: Apache-2.0
- Stars: 2
- Forks: 0
- Open issues: 0
- Created: 2026-11-20
- Last pushed: 2026-12-02
- Main topics: agile, claude-plugin, gherkin, product-owner, user-stories
- Releases: [v0.3.0](https://github.com/davilafon-popm/story-forge/releases/tag/v0.3.0), published 2026-12-02

GitHub API metadata, README, changelog, examples, connector documentation, and privacy guidance were checked on 2026-12-03.

## Why This Repo Was Picked

It won because it covers a complete story workflow that a PO can actually try: configure team rules, precheck that ticket, requirement, and design agree, write a story, review criteria, publish it, and feed sprint bugs back into the knowledge base. The repository has runnable-looking skills, templates, fictional English and Spanish evaluation cases, CI checks, explicit fallbacks for missing connectors, and a safer publishing path that backs up descriptions, detects concurrent edits, and verifies image embedding.

The selection is deliberately narrow. It improves a high-frequency PO responsibility and produces an artifact that can move into an existing tracker. It does not ask the team to adopt a new backlog database before proving value.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [davilafon-popm/story-forge](https://github.com/davilafon-popm/story-forge) | Claude plugin for requirements, design-aware stories, acceptance criteria, linting, publishing, and sprint retros | Won: strongest end-to-end PO workflow, examples, fallbacks, and recent tagged releases |
| [futin/backlog-manager](https://github.com/futin/backlog-manager) | Claude plugin for Markdown or GitHub issue backlogs, grooming, execution, orchestration, kanban, and retrospectives | More delivery automation than PO discovery, no stated license, and the unattended execution surface creates a much larger control and setup burden |
| [fabricandosuaideia/Spec-Driven-Roadmap](https://github.com/fabricandosuaideia/Spec-Driven-Roadmap) | Claude skill that turns PRDs, interviews, or codebases into dependency-ordered roadmaps | Useful for sequencing, but narrower than story-forge for day-to-day requirements and acceptance-quality work |
| [robertmnyborg/product-thinking](https://github.com/robertmnyborg/product-thinking) | Socratic planning plus strategy, metrics, insight, evaluation, and AI launch skills | Broad and promising, but no release history and less focused on producing a tracker-ready story |
| [github1bvs/Product-Roadmapping](https://github.com/github1bvs/Product-Roadmapping) | Short guide covering outcome roadmaps, prioritization, stakeholder alignment, and templates | Readable but only one README, no license, no implementation, and weak evidence beyond the author's claims |

## What It Is

This is a method and Claude plugin, not a hosted application. The repository contains ten named skills, seven supporting agents, team profiles, knowledge-base rules, story templates, connector references, Python design-reading utilities, fictional evaluation cases, and CI validation. The workflow can use a tracker, wiki, design tool, and web research connector selected in a profile, with manual fallbacks where an integration is unavailable.

The current shipped design-image adapter is Figma to Jira Cloud. Other tracker, wiki, and design tools are documented as expected connector targets, not all as verified adapters.

## Why It Is Useful For Product Owners

- Backlog refinement: turn an ambiguous ticket into a bounded epic or story after checking the requirement and design describe the same flow.
- User stories: produce near-final stories with explicit scope, numbered criteria, named services, edge cases, dependencies, and out-of-scope behavior.
- Acceptance criteria: use Given/When/Then criteria, literal UI text, visual references, blocking questions, and rule citations that QA can inspect.
- Stakeholder alignment: keep a decisions table that distinguishes source-backed decisions, assumptions, and unresolved questions before commitment.
- Delivery coordination: pass a reviewed story to QA and engineering with suggested test cases and traceability from each criterion.
- Discovery and research: use the research skill for sourced external facts, while keeping unsupported product assumptions visible.
- Learning: run the retro skill on sprint bugs to propose reusable writing and behavior rules, subject to PO approval.

## How I Would Actually Use It

1. Configure one team profile with the real tracker, wiki, design tool, languages, markets, and fallback order. Do not paste production credentials into chat.
2. Take one messy ticket and run the precheck against its requirement page and design link. Reject the story if the flow, scope, or source text conflicts.
3. Run `sf-write-story` on a small feature and require the decisions table, blocking questions, edge cases, and explicit out-of-scope section before refinement.
4. Run `sf-lint` against the draft and inspect every finding per criterion. Treat a clean lint result as structure, not proof that the feature is valuable.
5. Compare the generated output with the English or Spanish evaluation case before changing the team's rules or model routing.
6. Publish one approved story to the tracker, first checking the backup, concurrent-edit stop, attachment verification, and session-expiry behavior.
7. At sprint end, use `sf-retro` on bug corrections, then approve only rules that are general, evidence-based, and safe to add to the team knowledge base.

## Limitations / Watch Outs

- Adoption evidence is weak: GitHub shows 2 stars, 0 forks, and 0 open issues, and the project is only weeks old.
- Claude is a hard dependency for the intended plugin and agent experience. The method is tool-agnostic about trackers, not about the AI host.
- Connector claims are uneven. Jira and Confluence were the method's predecessor tools; Azure DevOps, Linear, GitHub Issues, Notion, and others are listed as targets needing contributors or verification.
- The examples are fictional and deliberately structured. A polished story can still encode a wrong product decision, invented priority, or incomplete domain rule.
- The workflow needs a maintained team profile and knowledge base. Bad rules or stale source maps will make outputs consistently wrong in a consistent format.
- Design extraction, browser bridges, API tokens, and image uploads add permissions and operational risk. Review the scripts before enabling automatic publishing.
- It does not provide prioritization models, product analytics, experimentation infrastructure, roadmap storage, or a system of record. Keep those in the team's existing tools.
- The author reports real-project use, but the repository's examples and evaluation checklist are not independent validation.

## Best Starting Points

- [README](https://github.com/davilafon-popm/story-forge/blob/main/README.md)
- [Getting started](https://github.com/davilafon-popm/story-forge/blob/main/docs/getting-started.md)
- [English example](https://github.com/davilafon-popm/story-forge/tree/main/examples/en-scheduled-transfer)
- [Evaluation checklist](https://github.com/davilafon-popm/story-forge/blob/main/examples/evaluation-checklist.md)
- [Connector matrix](https://github.com/davilafon-popm/story-forge/blob/main/plugins/story-forge/CONNECTORS.md)
- [Image upload and publishing safety](https://github.com/davilafon-popm/story-forge/blob/main/docs/image-upload.md)
- [Privacy guidance](https://github.com/davilafon-popm/story-forge/blob/main/docs/privacy.md)
- [Changelog](https://github.com/davilafon-popm/story-forge/blob/main/CHANGELOG.md)

## Metadata

- Scan date: 2026-12-03
- Canonical repository URL: https://github.com/davilafon-popm/story-forge
- Duplicate detection uses the canonical GitHub repository URL, normalized for case, trailing slash, and repository suffix, across every Markdown file in the Obsidian vault.
