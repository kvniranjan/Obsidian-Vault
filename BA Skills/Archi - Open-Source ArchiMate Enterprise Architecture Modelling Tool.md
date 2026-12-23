---
date: 2026-12-23
type: skill
category: Business Analysis
tags: [business-analyst, skill, enterprise-architecture, archimate, stakeholder-analysis, requirements-management, modeling]
source: GitHub
---

# Archi - Free, Open-Source ArchiMate Enterprise Architecture Modelling Tool

## What is it?
Archi is a free, open-source, cross-platform desktop tool for creating ArchiMate models — the open modelling language maintained by The Open Group for describing enterprise architecture. It covers the full ArchiMate metamodel, including the Business, Application, Technology, and Motivation layers, and provides a model repository plugin (coArchi) for Git-based collaborative modelling.

## Why it matters for Business Analysts
ArchiMate's Motivation layer gives BAs first-class modelling elements for stakeholders, drivers, goals, requirements, and constraints — letting analysts trace a requirement directly to the business process, application service, or capability it affects. The Business layer models business actors, roles, collaborations, processes, functions, and services, so BAs can produce current-state and target-state views that both business and technical stakeholders understand. Because it is free and vendor-neutral, teams can adopt rigorous enterprise architecture practice (e.g., within TOGAF) without the licensing cost of commercial EA tools, and share editable models across the organization via Git.

## How to use it in BA Workflows
1. **Stakeholder and motivation mapping** - Model stakeholders, their drivers, assessments, goals, outcomes, and requirements using the Motivation layer to make the "why" behind a change explicit and traceable.
2. **Current-state vs. target-state analysis** - Build baseline and target architecture views of business processes, capabilities, and application landscapes to scope transformation and migration initiatives.
3. **Requirements traceability** - Link requirements elements to the business processes, services, and application components they realize, giving impact-analysis views when a requirement changes.
4. **Business process and capability modelling** - Diagram business functions, processes, and capability maps that feed directly into process-improvement or BPMN handoff work.
5. **Collaborative architecture repositories** - Use the coArchi model-repository plugin to version and share ArchiMate models in Git, enabling multiple BAs/architects to co-author models with history and merge support.

## Key Features
- Full ArchiMate 3.x metamodel support across Business, Application, Technology, Motivation, Strategy, and Implementation & Migration layers
- Multiple concurrent views/diagrams per model, with drag-and-drop element reuse across views
- Model repository (coArchi) plugin for Git-backed collaborative modelling and version history
- Validation and model-checking features to catch inconsistent or orphaned relationships
- Import/export support (e.g., Open Exchange format, CSV) for integration with other EA and documentation tooling
- Active plugin ecosystem (jArchi scripting, reporting plugins) for automation and custom exports

## Technology Stack
- **Languages:** Java (Eclipse RCP platform)
- **Dependencies:** Eclipse RCP/SWT, Maven/Tycho build, optional JGit (for coArchi model repository plugin)
- **License:** MIT License

## GitHub Resources
- [archimatetool/archi](https://github.com/archimatetool/archi) - Archi: ArchiMate Modelling Tool, ~1.3k stars
- [archimatetool/archi-modelrepository-plugin](https://github.com/archimatetool/archi-modelrepository-plugin) - Git-based collaborative model repository plugin (coArchi)

## Related Skills
- [[Modelio - Open-Source Enterprise Architecture and BPMN Modeling Suite]]
- [[Gaphor - Simple UML SysML and Requirements Modeling Tool]]
- [[Stakeholder Analysis Framework]]
- [[CAIRIS - Security-Driven Requirements and Persona Modeling Platform]]
- [[ContextMapper DSL - Domain-Driven Design Context Mapping and Service Decomposition]]
