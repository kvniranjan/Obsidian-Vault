---
date: 2026-12-29
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-engineering, ai-assisted-ba, stakeholder-analysis, decision-management, business-case, enterprise-architecture]
source: GitHub
---

# ArcKit - AI-Powered Enterprise Architecture Governance Toolkit

## What is it?
ArcKit is an open-source command library for AI coding assistants (Claude Code, Gemini CLI, GitHub Copilot, Codex CLI) that drafts architecture-governance and business-analysis documents from standardized templates. The core plugin ships 76 commands covering requirements, business cases, stakeholder maps, risk registers, and architecture decision records, with 20 optional overlays for specific countries, sectors, and methods (TOGAF, arc42, UK Green Book/Orange Book).

## Why it matters for Business Analysts
ArcKit turns an AI assistant into a structured BA drafting partner rather than a free-form chatbot: every output is a versioned Markdown document with a document ID, owner, status, and review date, stored directly in the project's git repository alongside the code it describes. Requirements get `BR-`, `FR-`, and `NFR-` identifiers that carry through to design and backlog items, and a built-in traceability command flags requirements nothing yet covers - closing a gap that spreadsheets and wikis routinely miss. Because business cases, risk registers, and stakeholder maps follow recognized public-sector frameworks (Green Book five-case model, Orange Book risk principles), the outputs are structured enough to withstand governance review, not just internal brainstorming.

## How to use it in BA Workflows
1. **Requirements drafting with traceability** - Generate business, functional, non-functional, integration, and data requirements with consistent IDs, then run `/arckit:traceability` to surface requirements with no downstream coverage before a release review.
2. **Business case authoring** - Draft a Strategic Outline Business Case using the five-case model (strategic, economic, commercial, financial, management) to support investment or project approval decisions.
3. **Stakeholder analysis** - Produce a stakeholder map that captures each group's drivers, goals, and measurable outcomes, useful groundwork for RACI matrices and communication plans.
4. **Decision and risk management** - Create architecture decision records and risk registers aligned to recognized risk-management principles, giving BAs a lightweight way to log and justify decisions for audit trails.
5. **Supporting artefacts and diagrams** - Generate data models, DPIA drafts, statements of work, vendor evaluations, roadmaps, Wardley Maps, and Mermaid/PlantUML diagrams from the same command set, keeping all BA deliverables in one consistent format.

## Key Features
- 76 core commands spanning requirements, business cases, stakeholder analysis, risk, and architecture decisions
- Document IDs (`BR-`, `FR-`, `NFR-`) that thread through from requirement to design to backlog for traceability
- `/arckit:traceability` command to detect uncovered or orphaned requirements
- 20 optional overlays for country/sector-specific methods (e.g., TOGAF, arc42, UK Green Book/Orange Book, government cloud)
- Research-backed drafting: commands cite sources to justify recommendations
- Explicit `DRAFT` status and "does not do" disclosures so outputs are clearly marked for human review, not final decisions

## Technology Stack
- **Languages:** Python 3.11+, Node.js (for hooks and helper scripts), Markdown output with Mermaid/PlantUML diagrams
- **Dependencies:** Git (recommended), `uv` package manager, Claude Code v2.1.319+ (primary platform; also supports Gemini CLI, GitHub Copilot, Codex CLI)
- **License:** MIT (core plugin and most overlays); one proprietary overlay (`arckit-uk-gcloud`); arc42 templates under CC BY-SA 4.0

## GitHub Resources
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) - Enterprise architecture governance commands for AI coding assistants that draft requirements, business cases, and design reviews

## Related Skills
- [[Stakeholder Analysis Framework]]
- [[Use Case Writer - AI-Powered Use Case Specification Tool for Business Analysts]]
- [[CAIRIS - Security-Driven Requirements and Persona Modeling Platform]]
- [[OpenFastTrace - Requirements Traceability Suite]]
- [[Lore RAC-Core - Requirements as Code for AI-Assisted BA Workflows]]
