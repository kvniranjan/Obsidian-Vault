---
date: 2026-12-31
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, stakeholder-analysis, systems-engineering, process-modeling]
source: GitHub
---

# Ephemeris - Systems Engineering and Requirements Management Desktop App

## What is it?
Ephemeris is an open-source desktop application for systems engineering and requirements management. It lets a team model stakeholders, requirements, functions, and products as linked elements of a single project, then derive diagrams, specifications, and schedules directly from those relationships.

## Why it matters for Business Analysts
Ephemeris covers two core BA disciplines in one tool: capturing and linking stakeholders to the requirements they own, and tracing requirements through to the functions and products that satisfy them. Because diagrams, text specifications, and interface matrices are generated from the underlying model rather than drawn by hand, a BA can keep documentation consistent as requirements change instead of maintaining separate Word/Visio artifacts. The built-in meeting panel, Kanban view, and Gantt/capacity planning also make it useful for running requirements workshops and tracking elicitation follow-up actions end to end.

## How to use it in BA Workflows
1. **Stakeholder and requirement modeling** - Register stakeholders and link each requirement to the stakeholder who raised it, giving instant traceability from "who asked for this" to "what was delivered."
2. **Requirements elicitation in meetings** - Use the meeting panel to capture requirements and action items live during stakeholder interviews or workshops, avoiding a separate notes-to-backlog transcription step.
3. **Requirements-to-design traceability** - Link requirements to functions and products to produce an auditable chain from business need to solution component, supporting impact analysis when scope changes.
4. **Auto-generated specifications and diagrams** - Generate overview diagrams, ERDs, mind maps, and text specifications straight from the project model, cutting down manual documentation effort and drift between diagrams and requirements.
5. **Verification and validation planning** - Run V&V against the requirement set to confirm each requirement has been checked, and use the interface matrix to document cross-component dependencies that BAs often get asked to clarify.
6. **Delivery scheduling** - Use Gantt charts and capacity planning to turn a validated requirements set into a delivery plan, and track next actions in the Kanban view.

## Key Features
- Linked data model connecting stakeholders, requirements, functions, and products
- Meeting panel for capturing requirements and actions during live sessions
- Auto-generated overview diagrams, ERDs, and mind maps from project relations
- Text specification generation from the model
- Interface matrices for documenting cross-component dependencies
- Verification and validation (V&V) tracking
- Gantt charts and capacity planning for scheduling
- Kanban view for next actions
- Import support for ArchiMate files and custom CSV scripts
- Attachments (pictures and documents) on products and requirements

## Technology Stack
- **Languages:** JavaScript, built on NW.js (desktop packaging)
- **Dependencies:** npm-managed build (`npm install`, `npm run build`), gulp-based build pipeline
- **License:** MIT

## GitHub Resources
- [shuart/ephemeris](https://github.com/shuart/ephemeris) - Open-source systems engineering and requirements management desktop app

## Related Skills
- [[OSRMT - Open Source Requirements Management Tool]]
- [[Stakeholder Analysis Framework]]
- [[rmToo - Git-Native Requirements Management Tool]]
- [[Sphinx-Needs - Docs-as-Code Requirements Management for Sphinx]]
