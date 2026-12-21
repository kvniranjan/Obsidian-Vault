---
date: 2026-12-21
type: skill
category: Business Analysis
tags: [business-analyst, skill, bpmn, process-modeling, workflow-automation, low-code]
source: GitHub
---

# ProcessMaker - Open-Source Low-Code BPM and Workflow Management Suite

## What is it?
ProcessMaker (BPM Core) is an open-source, browser-based workflow management suite built on Laravel/PHP. It lets organizations model BPMN processes, design forms, generate documents, assign roles and routing rules, and automate end-to-end business workflows without client-side installation.

## Why it matters for Business Analysts
ProcessMaker gives BAs a single environment to go from "as-is" process discovery straight to a runnable "to-be" process, closing the usual gap between process documentation and implementation. Its drag-and-drop BPMN modeler and form designer let BAs prototype and validate workflows with stakeholders without writing code, while the REST API and routing-rule engine make it easy to hand off a validated design to developers for deeper integration. The built-in multitenancy and metrics (Prometheus/Grafana) support also make it practical for BAs documenting governance and SLA requirements across multiple business units.

## How to use it in BA Workflows
1. **Rapid process prototyping** - Model a discovered business process directly in BPMN notation and demo the clickable workflow to stakeholders in the same session, shortening requirements validation cycles.
2. **Form-driven requirements capture** - Use the form designer to turn data-capture requirements (intake forms, approval forms) into working artifacts that double as functional specs for developers.
3. **Routing and RACI documentation** - Configure roles, users, and routing rules to formalize who does what at each process step, producing an executable version of a RACI matrix.
4. **Timer-based SLA modeling** - Use BPMN timer start/intermediate events to model and test SLA and escalation requirements (e.g., "escalate if unapproved after 48 hours") before handing them to engineering.
5. **API-first handoff to development** - Export the OpenAPI 3.0-documented REST API spec so BAs can hand a precise, testable interface contract to the build team instead of a prose requirements document.

## Key Features
- Visual BPMN 2.0 process modeler with timer start/intermediate timer events
- Form designer and automated document generation
- User, role, and conditional routing-rule management
- OpenAPI 3.0 REST API with Swagger UI for live testing
- Nayra execution engine with RabbitMQ/Kafka message broker support
- Real-time notifications via Laravel Echo Server
- Prometheus and Grafana metrics integration for process monitoring
- Multitenancy for serving multiple business units from one installation

## Technology Stack
- **Languages:** PHP 8.1 (backend), JavaScript (frontend)
- **Dependencies:** Laravel (Horizon, Dusk, Homestead), Composer 2, Node.js/NPM, Nginx + PHP-FPM, MySQL 8.0, Redis, Docker/Kubernetes
- **License:** AGPL-3.0

## GitHub Resources
- [processmaker/processmaker](https://github.com/processmaker/processmaker) - Open-source BPM core: BPMN process modeling, forms, and workflow automation suite

## Related Skills
- [[Camunda - BPMN Process Orchestration Framework]]
- [[Flowable Engine - BPMN and BPM Workflow Automation Platform]]
- [[Activiti - Lightweight BPMN 2 Workflow and BPM Engine]]
- [[SpiffArena - BPMN Workflow Automation Platform]]
- [[formsflow.ai - Open-Source Forms Workflow and Analytics Platform]]
