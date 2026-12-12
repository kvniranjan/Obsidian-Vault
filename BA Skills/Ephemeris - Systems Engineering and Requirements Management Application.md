---
date: 2026-12-12
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, stakeholder-analysis, systems-engineering, traceability]
source: GitHub
---

# Ephemeris - Systems Engineering and Requirements Management Application

## What is it?
Ephemeris is an open-source desktop and web application for systems engineering and requirements management. It lets a team manage stakeholders, requirements, functions, and products in a single model and link them to one another, then generate diagrams, specifications, and traceability artifacts directly from that model.

## Why it matters for Business Analysts
Most requirements tools focus on a single artifact type (a backlog, a diagram, or a document), but Ephemeris keeps stakeholders, requirements, functions, and products in one connected model, which is exactly how a BA actually works during elicitation and analysis. Its meeting panel for capturing requirements and actions live, its project breakdown structure, and its verification-and-validation (V&V) support map directly onto core BA deliverables: a requirements register, a stakeholder register, and a traceability/V&V matrix. Because it auto-generates text specifications, ERDs, mind maps, and interface matrices from the underlying model, a BA can keep one source of truth instead of hand-maintaining separate documents that drift out of sync. It is free, self-hosted, and MIT-licensed, making it a low-friction option for a BA team or a single analyst who wants structured requirements tooling without a vendor contract.

## How to use it in BA Workflows
1. **Stakeholder and requirements modeling** - Capture stakeholders, functions, and requirements as linked entities in one project model, then trace which stakeholder drove which requirement and which function satisfies it.
2. **Live elicitation capture** - Use the built-in meeting panel during stakeholder workshops or requirements interviews to log requirements and action items as they are raised, rather than transcribing notes afterward.
3. **Specification generation** - Produce text specifications, entity-relationship diagrams, and mind maps directly from the project model so the requirements document stays consistent with the underlying data.
4. **Verification and validation tracking** - Run V&V against the project model to check that requirements are covered and confirm closure before sign-off, functioning as a lightweight traceability matrix.
5. **Project breakdown and scheduling** - Build a project breakdown structure, generate Gantt charts with capacity planning, and track next actions on a Kanban board to tie BA deliverables into delivery planning.

## Key Features
- Linked model of stakeholders, requirements, functions, and products in a single project
- Meeting panel for capturing requirements and action items during live sessions
- Auto-generated overview diagrams, ERDs, and mind maps from project relations
- Text specification generation and interface matrices
- Verification and validation (V&V) workflow for requirements coverage
- Gantt-based scheduling with capacity planning and a Kanban view of next actions
- Import support for ArchiMate files and CSV data via custom scripts
- Attachment of pictures and documents to products and requirements

## Technology Stack
- **Languages:** JavaScript (packaged as a desktop app via NW.js)
- **Dependencies:** NW.js, npm-managed build tooling
- **License:** MIT

## GitHub Resources
- [shuart/ephemeris](https://github.com/shuart/ephemeris) - Systems engineering and requirements management desktop/web application

## Related Skills
- [[OSRMT - Open Source Requirements Management Tool]]
- [[Stakeholder Analysis Framework]]
- [[Sphinx-Needs - Docs-as-Code Requirements Management for Sphinx]]
- [[CAIRIS - Security-Driven Requirements and Persona Modeling Platform]]
