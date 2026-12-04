---
date: 2026-12-04
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-engineering, enterprise-architecture, decision-management, stakeholder-analysis, ai-assisted-ba-workflows, github]
source: GitHub
---

# ArcKit - Enterprise Architecture Governance Commands for AI Coding Assistants

## What is it?
ArcKit is an open-source plugin of 76 slash commands for AI coding assistants (Claude Code, Gemini CLI, GitHub Copilot, Codex CLI, OpenCode, and others) that drafts enterprise architecture governance artefacts — requirements, business cases, risk registers, stakeholder analyses, architecture decision records, and design reviews — from standardized templates. Every output is explicitly marked DRAFT with a document ID, version, owner, and cited sources, pending review by a qualified person. It ships 20 optional overlays for specific sectors, countries, and methods (TOGAF ADM, arc42, UK NHS, UK government finance).

## Why it matters for Business Analysts
ArcKit turns the AI assistant a BA already uses for coding-adjacent work into a governance document generator, replacing scattered Word files, Confluence pages, and slide decks with one consistent, traceable structure. It assigns stable requirement IDs (BR-, FR-, NFR-) that carry through from elicitation into the data model, design reviews, and backlog, and a dedicated traceability command surfaces any requirement with no downstream coverage — closing a gap BAs usually chase manually across tools. Because templates follow recognized frameworks (UK Green Book five-case model, Orange Book risk guidance, TOGAF ADM), BAs working in regulated or public-sector contexts get audit-ready structure out of the box. The explicit DRAFT-until-reviewed discipline keeps AI-generated governance artefacts honest about needing human sign-off, which matters for compliance-sensitive BA work.

## How to use it in BA Workflows
1. **Requirements Elicitation and Drafting** - Run the requirements commands to produce business, functional, non-functional, integration, and data requirements with stable IDs directly from stakeholder input, instead of hand-building a requirements catalogue from scratch.
2. **Requirements Traceability Audits** - Use the traceability command to trace BR-/FR-/NFR- IDs through to the data model, design, and backlog, and flag any requirement with no implementation or test coverage before a review gate.
3. **Business Case Development** - Draft a Strategic Outline Business Case using the Green Book five-case model (strategic, economic, commercial, financial, management) for investment or project approval decisions.
4. **Architecture Decision Records** - Generate ADRs as part of the strategy stage to capture and justify key architectural or process decisions with their rationale, supporting decision management across a project's lifecycle.
5. **Stakeholder Analysis and Risk Registers** - Produce stakeholder analysis and risk register documents alongside design reviews, keeping governance artefacts for a change initiative in one consistent, versioned set.

## Key Features
- 76 commands in the core plugin covering requirements, business cases, risk, stakeholder analysis, ADRs, and design reviews, plus 20 sector/method overlays (TOGAF ADM, arc42, UK NHS, UK finance).
- Stable requirement IDs (BR-, FR-, NFR-) that propagate through the data model, design reviews, and backlog, with a traceability command to find coverage gaps.
- Every draft includes a document ID, version, owner, and cited sources, and stays marked DRAFT pending human review.
- Templates aligned to recognized frameworks: UK Green Book, Orange Book, Technology Code of Practice, and TOGAF ADM.
- Works across multiple AI coding assistants beyond Claude Code: Gemini CLI, GitHub Copilot, Codex CLI, OpenCode, Mistral Vibe, Kimi Code CLI, and Google Antigravity (experimental).
- Bundles MCP servers for AWS, Microsoft Learn, Google, and other reference sources to ground generated content.

## Technology Stack
- **Languages:** JavaScript (plugin/commands), Python 3.11+ (CLI), Node.js (hooks and helper scripts)
- **Dependencies:** Claude Code v2.1.319+ (or another supported AI coding assistant), Markdown templates with Mermaid/PlantUML diagrams, bundled MCP servers
- **License:** MIT (core plugin); arc42 overlay templates are CC BY-SA 4.0; the `arckit-uk-gcloud` overlay is proprietary and not MIT

## GitHub Resources
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) - Enterprise architecture governance commands for Claude Code and other AI coding assistants; drafts requirements, business cases, and design reviews.

## Related Skills
- [[RequirementLinter - AI-Powered User Story and Requirements Quality Reviewer]]
- [[Sphinx-Needs - Docs-as-Code Requirements Management for Sphinx]]
- [[OpenFastTrace - Requirements Traceability Suite]]
- [[Stakeholder Analysis Framework]]
