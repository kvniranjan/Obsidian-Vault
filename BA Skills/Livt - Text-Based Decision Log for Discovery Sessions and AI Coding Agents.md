---
date: 2026-12-03
type: skill
category: Business Analysis
tags: [business-analyst, skill, user-story-mapping, requirements-management, ai-assisted-ba-workflows, living-documentation]
source: GitHub
---

# Livt - Text-Based Decision Log for Discovery Sessions and AI Coding Agents

## What is it?
Livt is an open-source CLI that turns the outcomes of discovery sessions — User Story Mapping boards, Example Mapping sessions — into versioned, plain-text records stored directly in a git repository. It renders that text back as the visual board it came from via a local web server, and it is explicitly designed to feed those recorded decisions as context to AI coding agents that later implement them.

## Why it matters for Business Analysts
Discovery workshops typically produce sticky notes, whiteboard photos, or slide exports that decay or get lost once the meeting ends. Livt gives BAs a durable, diffable, git-native record of what was actually decided — not a full spec of the product, just the opportunity and decisions a session produced — so requirements traceability survives past the workshop. Because the output is plain text next to the code, BAs and developers share one source of truth instead of a wiki page nobody updates. It is one of the first tools purpose-built to bridge BA discovery artifacts (story maps, example maps) directly into the context window of AI coding agents, which is increasingly how implementation work gets kicked off.

## How to use it in BA Workflows
1. **Capturing a story mapping session** - After a User Story Mapping workshop, hand your coding agent a photo of the board, an exported file, or pasted sticky-note text; the agent records it as structured Markdown/YAML in the `stories/` and `discoveries/usm/` folders of the repo.
2. **Running Example Mapping with developers and QAs** - Record BDD-style Example Mapping sessions (rules, examples, questions) as YAML under `discoveries/example-mappings/`, keeping acceptance criteria linked to the story they clarify.
3. **Reviewing decisions as a living board** - Run `livt serve` to view the recorded discovery artifacts rendered back as the board they came from, giving stakeholders a visual review without re-opening the original whiteboard tool.
4. **Briefing AI coding agents with real context** - Install the `livt-discovery` agent plugin so a coding agent can read the committed discovery text directly, ensuring implementation work matches what was actually agreed in the workshop rather than a stale ticket description.
5. **Maintaining requirements traceability over time** - Because every session's output is a versioned text file, BAs can diff how a story map or decision evolved across sprints using normal git history instead of hunting through chat logs or whiteboard exports.

## Key Features
- **Git-native decision log** - Discovery outputs live as plain text/YAML inside the repository, versioned alongside the code they inform.
- **Board rendering (`livt serve`)** - Reconstructs the visual story map / example map from the stored text at `localhost:3000` for stakeholder review.
- **Agent plugins** - Ships installable plugins (e.g., `livt-discovery`) that let coding agents both write and read discovery records.
- **Multiple discovery formats** - Supports User Story Mapping boards and BDD Example Mapping sessions out of the box.
- **Lightweight distribution** - Installable via `mise`, GitHub Releases binaries, or `go install`, with signed/verifiable releases documented in SECURITY.md.

## Technology Stack
- **Languages:** Go
- **Dependencies:** mise (optional installer), static site renderer for `livt serve`
- **License:** MIT

## GitHub Resources
- [boykush/livt](https://github.com/boykush/livt) - CLI that records User Story Mapping and Example Mapping discovery outcomes as text and serves them as a living board for teams and AI coding agents.

## Related Skills
- [[Storymaps.io - Real-Time Collaborative User Story Mapping Tool]]
- [[Featmap - User Story Mapping]]
- [[DDD Toolbox - EventStorming and Domain Storytelling Strategic Design Tool]]
- [[RequirementLinter - AI-Powered User Story and Requirements Quality Reviewer]]
