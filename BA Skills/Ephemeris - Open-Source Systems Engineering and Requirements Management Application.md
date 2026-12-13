---
date: 2026-12-13
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, stakeholder-analysis, systems-engineering, mbse]
source: GitHub
---

# Ephemeris - Open-Source Systems Engineering and Requirements Management Application

## What is it?
Ephemeris is an open-source desktop application for systems engineering and requirements management, built on NW.js. It lets teams capture stakeholders, requirements, functions, and products in a single model and link them together, then generate diagrams, specifications, and traceability views directly from that model.

## Why it matters for Business Analysts
Ephemeris covers much of the core BA requirements lifecycle in one free, self-hosted tool: stakeholder capture, requirement elicitation and linking, meeting-based requirement recording, and verification and validation (V&V) tracking. Because it is open source and runs locally, BAs and analysis teams can inspect, extend, or self-host it without recurring licensing costs tied to commercial requirements-management suites. Its ability to generate ERDs, mind maps, and text specifications straight from the underlying model reduces the manual effort of keeping diagrams and documentation in sync with evolving requirements. The built-in interface matrices and project breakdown structure also support impact analysis and dependency management on larger, multi-stakeholder initiatives.

## How to use it in BA Workflows
1. **Stakeholder and requirements capture** - Create stakeholders, requirements, functions, and products as linked model elements, giving BAs a single source of truth instead of scattered spreadsheets.
2. **Meeting-driven elicitation** - Use the "meeting" panel to record requirements and action items live during stakeholder interviews or workshops, keeping elicitation notes tied to the model.
3. **Requirements traceability and impact analysis** - Link requirements to functions, products, and interfaces, then use the interface matrix and relations network view to trace dependencies and assess change impact.
4. **Specification generation** - Produce text specifications and ERD/mind-map diagrams directly from the model, cutting down on manually maintained requirements documents.
5. **Verification, validation, and delivery tracking** - Run V&V checks against requirements, and use the Gantt chart, capacity planning, and Kanban views to track delivery of requirements-driven work.

## Key Features
- Unified model linking stakeholders, requirements, functions, and products
- Meeting panel for live requirement and action-item capture
- Project breakdown structure for decomposing large initiatives
- Auto-generated overview diagrams, ERDs, and mind maps from model relations
- Text specification generation from the model
- Interface matrices for analyzing dependencies between project parts
- Attachments (pictures, documents) linked to products and requirements
- Verification and validation (V&V) tracking
- Gantt charts and capacity planning for scheduling
- Kanban board for next-action tracking
- Import support for ArchiMate files and CSV data (via custom scripts)

## Technology Stack
- **Languages:** JavaScript
- **Dependencies:** npm, NW.js (desktop packaging)
- **License:** MIT

## GitHub Resources
- [shuart/ephemeris](https://github.com/shuart/ephemeris) - System engineering and requirements management desktop application

## Related Skills
- [[OSRMT - Open Source Requirements Management Tool]]
- [[rmToo - Git-Native Requirements Management Tool]]
- [[Stakeholder Analysis Framework]]
- [[Sphinx-Needs - Docs-as-Code Requirements Management for Sphinx]]
