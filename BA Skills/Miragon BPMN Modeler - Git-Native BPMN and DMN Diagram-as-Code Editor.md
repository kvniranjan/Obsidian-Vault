---
date: 2026-12-02
type: skill
category: Business Analysis
tags: [business-analyst, skill, bpmn, process-modeling, dmn, diagram-as-code, camunda, version-control]
source: GitHub
---

# Miragon BPMN Modeler - Git-Native BPMN, DMN, and Forms Editor

## What is it?
Miragon BPMN Modeler is an open-source graphical editor for BPMN process diagrams, DMN decision tables, and Camunda Forms that lives inside your code repository instead of a separate modeling server. It ships as a VS Code extension, an IntelliJ IDEA plugin, a desktop app, and a web app (Orca), and it supports Camunda 7, Camunda 8, Operaton, and CIB seven as execution engines.

## Why it matters for Business Analysts
BAs who document processes as BPMN and decision logic as DMN often lose version history and review traceability once diagrams sit outside the codebase. This tool keeps the plain XML/JSON files as the single source of truth, so every process or decision change is committed, diffed, and reviewed exactly like code. The built-in linting catches deployment-blocking errors before a diagram reaches development, and token simulation lets a BA walk through a process flow with stakeholders before handoff. Multi-engine support also means a BA's model isn't locked to one vendor's runtime.

## How to use it in BA Workflows
1. **Diagram-as-code process documentation** - Store BPMN/DMN files alongside requirements and code in the same Git repository, so process changes go through the same pull-request review as everything else.
2. **Element-by-element change review** - Use the BPMN compare feature to show stakeholders exactly which tasks, gateways, or flows changed between two versions of a process, instead of re-explaining the whole diagram.
3. **Pre-deployment validation** - Run the linter on a process model before sign-off to catch structural issues (dangling flows, invalid gateways) a BA might otherwise only discover during developer implementation.
4. **Stakeholder walkthroughs via simulation** - Use token simulation to demonstrate how a process flows under different conditions in a workshop, validating the model with business stakeholders before it's built.
5. **Decision logic capture alongside process** - Model DMN decision tables next to the BPMN diagrams that reference them, keeping business rules and process flow documentation in sync.

## Key Features
- Graphical editor for `.bpmn`, `.dmn`, and `.form` files with View, Design, and Implement modes
- Linting to catch modeling errors before deployment
- Token simulation to walk through process execution interactively
- Element-by-element visual diff/compare between BPMN versions
- One-click deployment to Camunda 7 or Camunda 8 engines
- Engine-specific properties panel and support for custom element templates

## Technology Stack
- **Languages:** TypeScript
- **Dependencies:** bpmn-js, dmn-js, VS Code Extension API, IntelliJ Platform SDK
- **License:** Apache License 2.0

## GitHub Resources
- [Miragon/bpmn-modeler](https://github.com/Miragon/bpmn-modeler) - Git-native BPMN, DMN, and Camunda Forms modeler for VS Code, IntelliJ, desktop, and web

## Related Skills
- [[Camunda Modeler - Desktop BPMN DMN and Forms Modeling Tool]]
- [[Open-BPMN - Extensible BPMN 2.0 Modeler for IDEs and Web]]
- [[bpmn-io Web Modeler]]
- [[Operaton - Community-Driven BPMN Process Automation Engine]]
