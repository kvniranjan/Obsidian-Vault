---
date: 2027-01-01
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-engineering, stakeholder-analysis, enterprise-architecture, ai-assisted-ba, traceability]
source: GitHub
---

# ArcKit - AI-Assisted Enterprise Architecture Governance and Requirements Drafting

## What is it?
ArcKit is a free, open-source set of commands for AI coding assistants (Claude Code, Gemini CLI, GitHub Copilot, Codex CLI) that draft architecture governance documents from templates. Each command produces one artefact - requirements, a stakeholder analysis, a risk register, a business case, or a design review - as Markdown stored directly in the project's git repository instead of scattered Word files, Confluence pages, or slide decks. Outputs are explicitly drafts for qualified people to review and approve, not final governance decisions.

## Why it matters for Business Analysts
ArcKit directly automates the document-heavy side of the BA role: eliciting and numbering business, functional, and non-functional requirements (`BR-`, `FR-`, `NFR-` identifiers), building stakeholder maps with drivers and measurable outcomes, and drafting business cases and risk registers using recognized frameworks (HM Treasury Green Book five-case model, Orange Book risk principles). Because every artefact carries a document ID, version, owner, and review date with a DRAFT status until sign-off, it gives BAs a lightweight, git-native document control system. A dedicated traceability command also flags requirements with no downstream coverage, which is a recurring pain point in manual requirements management. For BAs already using AI-assisted workflows, it turns ad-hoc LLM prompting into a repeatable, auditable command set.

## How to use it in BA Workflows
1. **Requirements Drafting** - Run `/arckit:requirements` with a short project description to generate structured business, functional, integration, and data requirements with consistent IDs, ready for stakeholder review.
2. **Stakeholder Analysis** - Use `/arckit:stakeholders` to produce a stakeholder map capturing each group's drivers, goals, and measurable outcomes, replacing manual RACI/power-interest spreadsheets.
3. **Requirements Traceability** - Run the traceability command to trace requirement IDs through to the data model, design reviews, and backlog, and surface gaps in coverage before they reach delivery.
4. **Business Case and Risk Documentation** - Draft a Strategic Outline Business Case and a risk register in one pass, useful for BAs supporting investment decisions or governance boards.
5. **Project Discovery** - Use `/arckit:navigator` at the start of an engagement to see what governance artefacts already exist in a repo and what to generate next, useful when picking up a BA workstream mid-project.

## Key Features
- Template-driven commands for requirements, stakeholder analysis, risk registers, business cases, and design reviews
- Requirement traceability across data models, design reviews, and backlogs with gap detection
- Document control metadata (ID, version, owner, review date, DRAFT status) on every generated artefact
- Research commands that cite sources read during drafting
- 20 optional overlay plugins for other sectors/methods (e.g., TOGAF ADM, arc42, NHS clinical safety) and UK public-sector assessments (GDS Service Standard, Secure by Design, AI Playbook)
- Works across multiple AI coding assistants, not locked to one vendor

## Technology Stack
- **Languages:** JavaScript, with Python 3.11+ and Node.js powering hooks and helper scripts
- **Dependencies:** Git, uv (package management), Mermaid/PlantUML for diagrams, bundled MCP servers for cloud and government data sources; an AI coding assistant such as Claude Code (v2.1.319+), Gemini CLI, GitHub Copilot, or Codex CLI
- **License:** MIT (core project and most overlays); the `arckit-uk-gcloud` overlay is proprietary, and arc42 templates are CC BY-SA 4.0

## GitHub Resources
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) - AI coding assistant commands that draft requirements, business cases, stakeholder analyses, and design reviews with traceability

## Related Skills
- [[Stakeholder Analysis Framework]]
- [[RequirementLinter - AI-Powered User Story and Requirements Quality Reviewer]]
- [[OpenFastTrace - Requirements Traceability Suite]]
- [[MetaGPT - Multi-Agent Requirements and Document Generation Framework]]
