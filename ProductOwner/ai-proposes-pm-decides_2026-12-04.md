---
title: ai-proposes-pm-decides
date: 2026-12-04
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/richard-pmcollab/ai-proposes-pm-decides
repo: richard-pmcollab/ai-proposes-pm-decides
status: recommended
---

# ai-proposes-pm-decides

## Verdict

This is worth a product owner's time if the team already uses n8n and email-based approvals. It turns recurring PM work into importable workflows while keeping the human decision and audit trail explicit. It is too immature to treat as a dependable operating system: adoption is minimal, there are no releases, and Jira, Asana, and tracker write-back are still roadmap items.

## Repository

- Repository: [richard-pmcollab/ai-proposes-pm-decides](https://github.com/richard-pmcollab/ai-proposes-pm-decides)
- Primary language: JavaScript
- License: MIT
- Stars: 1
- Forks: 0
- Open issues: 0
- Created: 2026-11-26
- Last pushed: 2026-12-04
- Releases: none
- Main topics: `agentic-ai`, `ai-agents`, `human-in-the-loop`, `n8n`, `pmo`, `project-management`

## Why This Repo Was Picked

It is a runnable workflow collection, not another prompt or template library. The seven agents cover status reporting, meeting actions, stakeholder communication, request triage, retrospectives, schedule slips, and a multi-agent PM team. The approval form, draft-only email behavior, deterministic rules for priority and status, and audit log address the main risk in automating product operations: an AI output being written or sent without accountable review. It also has sample data, an installer, an offline self-test, and a beginner manual path.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [richard-pmcollab/ai-proposes-pm-decides](https://github.com/richard-pmcollab/ai-proposes-pm-decides) | Seven n8n PM agents with approval gates and audit logs | Won because it is immediately runnable and covers recurring coordination work with human control |
| [davilafon-popm/story-forge](https://github.com/davilafon-popm/story-forge) | Claude plugin for scoped user stories and acceptance criteria | Already covered; narrower and dependent on Claude-based authoring |
| [mariogarcias/product-team-ai-toolkit](https://github.com/mariogarcias/product-team-ai-toolkit) | AI-assisted product team workflows and templates | Already covered; more document-oriented and less operationally executable |
| [JijoyPoulose/PRODUCT-OWNER-TOOLKIT](https://github.com/JijoyPoulose/PRODUCT-OWNER-TOOLKIT) | PO templates, story linting, backlog checks, and GitHub automation | Already covered; useful governance layer, but not a live coordination workflow |
| [mthuth/codex-sdlc](https://github.com/mthuth/codex-sdlc) | Standards and agent guidance for product delivery | Already present in the vault; documentation-only evidence and no comparable runnable workflow bundle |

## What It Is

This is an open-source n8n workflow collection for project and product coordination. It contains seven single-purpose agents plus a flagship orchestrator, shared setup tables, sample inputs, an installer, Claude Code skills, and an offline self-test. The workflows gather information, apply fixed rules and AI drafting, email a proposal to the PM, wait for approve or reject, and then create drafts or write audit records. It is a workflow automation tool, not a backlog system, roadmap database, analytics product, or replacement for Jira or Linear.

## Why It Is Useful For Product Owners

- Backlog refinement: intake triage classifies requests by type, priority, size, owner, and possible duplicate before routing them.
- User stories and acceptance criteria: the meeting and intake workflows preserve decisions, actions, owners, dates, and evidence instead of reducing everything to a vague summary.
- Stakeholder alignment: the translator creates executive, team, and client versions of one update, with a leak checker before the PM sends anything.
- Delivery coordination: the weekly status and daily slip agents surface RAG changes, milestone movement, knock-on risks, and response options.
- Retrospectives: the anonymous feedback workflow turns themes into a small set of measurable actions rather than an unowned list of complaints.
- Governance: approval, rejection, comments, generated proposal, and resulting write-back are recorded in an audit log.
- Human accountability: the AI proposes; the product owner decides, edits, and sends the final communication.

## How I Would Actually Use It

1. Import the intake triage workflow and route feature requests from a shared form into a daily review email. Approve only the items that have a clear owner and a plausible duplicate check.
2. Paste a discovery or refinement transcript into the meeting-to-actions workflow. Turn the output into a short decision record with owners, dates, unresolved questions, and supporting quotes.
3. Run the stakeholder translator on one approved product update. Compare the executive, delivery-team, and customer versions before sending any of them.
4. Use the daily slip alert against milestone data each weekday. Add only confirmed slips to the RAID log and reject speculative alerts.
5. Run the retro synthesizer after a sprint or release. Require each proposed action to have an owner, a measurable outcome, and a review date.
6. Trial the flagship PM Agent Team on fictional data first, then connect only read access to real project inputs until privacy and failure handling are understood.
7. Keep the approval email and audit record as evidence for stakeholder reviews, while copying accepted actions into the team's real system of record.

## Limitations / Watch Outs

- Setup is substantial: n8n, a Gemini API key, and Outlook are required. The manual path is documented as about 45 minutes; the one-command installer needs paid or self-hosted n8n.
- The repository is very young, has one contributor, one star, no releases, and no independent adoption evidence. The README's end-to-end tests are author-reported and use fictional data.
- It is project-manager oriented. It does not provide a product backlog, prioritization model tied to outcomes, roadmap view, experiment tracking, product analytics, or customer evidence repository.
- Jira, Asana, and Google Sheets connectors with write-back are listed as future work. The current design is email-first, so accepted work still needs manual transfer to the system of record.
- AI output can still misclassify requests, summarize a meeting incorrectly, expose sensitive text, or produce a misleading stakeholder draft. Human approval does not replace source-data controls or review quality.
- Outlook drafts and audit tables create operational data that needs retention, access, and deletion policies. Do not connect confidential customer or employee material until those controls are explicit.

## Best Starting Points

- [README and quick start](https://github.com/richard-pmcollab/ai-proposes-pm-decides#readme)
- [Installation guide](https://github.com/richard-pmcollab/ai-proposes-pm-decides/blob/main/INSTALL.md)
- [Intake triage workflow](https://github.com/richard-pmcollab/ai-proposes-pm-decides/tree/main/04-intake-triage)
- [Meeting to actions workflow](https://github.com/richard-pmcollab/ai-proposes-pm-decides/tree/main/02-meeting-to-actions)
- [Flagship PM agent team](https://github.com/richard-pmcollab/ai-proposes-pm-decides/tree/main/agent-team)
- [Offline installer self-test](https://github.com/richard-pmcollab/ai-proposes-pm-decides/blob/main/installer/selftest.mjs)
- [Roadmap and known gaps](https://github.com/richard-pmcollab/ai-proposes-pm-decides#roadmap)

## Metadata

- Scan date: 2026-12-04
- Canonical repository URL: https://github.com/richard-pmcollab/ai-proposes-pm-decides
- Duplicate detection uses the canonical GitHub repository URL across all Markdown files in the vault.
