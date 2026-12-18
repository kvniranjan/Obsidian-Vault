---
date: 2026-12-18
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, enterprise-architecture, stakeholder-analysis, ai-assisted-ba-workflows, decision-management]
source: GitHub
---

# ArcKit - AI-Assisted Enterprise Architecture and Requirements Governance Toolkit

## What is it?
ArcKit is a free, open-source set of over 76 commands for AI coding assistants (Claude Code, Gemini CLI, GitHub Copilot, Codex CLI, and others) that draft enterprise architecture governance documents from structured templates. Each command produces a DRAFT artifact - business case, requirements catalog, risk register, ADR, stakeholder analysis, and more - that a qualified person must review before it is finalized. It keeps all governance work in git with document IDs, versions, owners, and review dates instead of scattered Word files and slide decks.

## Why it matters for Business Analysts
BAs routinely produce business cases, requirements specifications, stakeholder analyses, and traceability matrices across disconnected tools, which makes it hard to keep documents consistent and auditable. ArcKit gives BAs AI-assisted, repeatable commands to draft these artifacts directly inside their coding/documentation workflow, with built-in traceability linking requirement IDs across documents. Its Green Book five-case business case model and stakeholder driver/goal/outcome analysis map closely onto core BABOK deliverables, while its optional TOGAF ADM and arc42 overlays extend it to enterprise architecture engagements. Because outputs are version-controlled Markdown, BAs get a lightweight, auditable alternative to heavyweight requirements tools.

## How to use it in BA Workflows
1. **Business case drafting** - Run the business case command to generate a Strategic Outline Business Case following the Green Book five-case model (strategic, economic, commercial, financial, management), then refine with stakeholders before formal review.
2. **Requirements elicitation and cataloging** - Use the requirements commands to capture business, functional, non-functional, integration, and data requirements in a structured, traceable catalog tied to unique requirement IDs.
3. **Stakeholder analysis** - Generate a stakeholder analysis document that captures each stakeholder group's drivers, goals, and desired outcomes, useful for planning engagement and communication strategy.
4. **Design and solution review** - Use the review commands to produce structured feedback on high-level and detailed designs, helping BAs validate that proposed solutions trace back to approved requirements.
5. **Traceability and audit** - Rely on the built-in traceability matrix to confirm every requirement ID is linked across business case, requirements, design, and risk documents, supporting governance and compliance sign-off.

## Key Features
- 76+ commands spanning business cases, requirements, risk registers, ADRs, data models, Wardley Maps, diagrams, and procurement documents
- Document metadata (IDs, versions, owners, review dates) with all artifacts version-controlled in git
- Built-in traceability matrix linking requirement IDs across governance documents
- Optional overlays for different jurisdictions, sectors, and methods (TOGAF ADM, O-AA, arc42, UK government assessments)
- DRAFT-by-default outputs that explicitly require qualified human review before use

## Technology Stack
- **Languages:** Python (3.11+), Node.js
- **Dependencies:** `uv` for Python package management, Claude Code/Gemini CLI/Copilot/Codex CLI as host AI assistants, Mermaid and PlantUML for diagrams
- **License:** MIT (one optional overlay, `arckit-uk-gcloud`, is proprietary and excluded from the MIT grant)

## GitHub Resources
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) - Enterprise architecture governance commands for AI coding assistants, covering requirements, business cases, and design reviews

## Related Skills
- [[Stakeholder Analysis Framework]]
- [[Use Case Writer - AI-Powered Use Case Specification Tool for Business Analysts]]
- [[RequirementLinter - AI-Powered User Story and Requirements Quality Reviewer]]
- [[GitHub Spec-Kit - AI-Powered Spec-Driven Development Toolkit]]
