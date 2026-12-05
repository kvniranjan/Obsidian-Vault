---
date: 2026-12-05
type: skill
category: Business Analysis
tags: [business-analyst, skill, enterprise-architecture, process-modeling, stakeholder-analysis, archimate]
source: GitHub
---

# Archi - Open-Source ArchiMate Enterprise Architecture Modeling Tool

## What is it?
Archi is a free, open-source, cross-platform editor for building ArchiMate enterprise architecture models, built as a Java application on the Eclipse Rich Client Platform. It implements the full ArchiMate open standard (maintained by The Open Group) and is widely used alongside frameworks like TOGAF for modeling an organization's business, application, and technology layers.

## Why it matters for Business Analysts
Business analysts regularly need to map how business capabilities, processes, actors, and stakeholders relate to the applications and technology that support them — exactly what ArchiMate's layered viewpoints are designed for. Archi lets a BA build business process and business function diagrams, stakeholder and motivation views (drivers, goals, requirements, principles), and capability maps without licensing an expensive commercial EA tool. Because it is free and standards-based, it's a practical entry point for BAs doing enterprise architecture, business capability modeling, or impact analysis work alongside architects.

## How to use it in BA Workflows
1. **Business process and function modeling** - Diagram end-to-end business processes, functions, and interactions using ArchiMate's Business Layer notation, complementing BPMN-level detail with a higher-level organizational view.
2. **Stakeholder and motivation modeling** - Use the Motivation extension (stakeholders, drivers, assessments, goals, requirements, principles) to document stakeholder analysis and trace business goals down to concrete requirements.
3. **Capability and value stream mapping** - Build business capability maps and value stream views to support strategic analysis, portfolio planning, and gap analysis between current and target-state architectures.
4. **Application-to-business traceability** - Link business processes and services to the application components and technology that realize them, supporting impact analysis when systems change.
5. **Collaborative model management** - Use the companion coArchi plugin to version and collaborate on ArchiMate models in Git, enabling distributed BA/architecture teams to work on shared models.

## Key Features
- Full implementation of the ArchiMate 3.x open standard across Business, Application, and Technology layers, plus Motivation, Strategy, and Implementation & Migration extensions
- Visual model editor with multiple diagram types (viewpoints) for different audiences — process views, capability maps, stakeholder views, landscape maps
- Model import/export via Open Exchange XML and ArchiMate Model Exchange Format for interoperability with other EA tools
- Extensible plugin architecture (jArchi scripting, coArchi for Git-based collaboration)
- Cross-platform desktop application (Windows, macOS, Linux) with no server or licensing cost

## Technology Stack
- **Languages:** Java
- **Dependencies:** Eclipse Rich Client Platform (RCP); bundled JRE (Java 21 in recent releases)
- **License:** MIT License

## GitHub Resources
- [archimatetool/archi](https://github.com/archimatetool/archi) - The Open Source ArchiMate Modelling Tool

## Related Skills
- [[Stakeholder Analysis Framework]]
- [[ContextMapper DSL - Domain-Driven Design Context Mapping and Service Decomposition]]
- [[ProcessPiper - Python Library for Business Process Diagrams as Code]]
