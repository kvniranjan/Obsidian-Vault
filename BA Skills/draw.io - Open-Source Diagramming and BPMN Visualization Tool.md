---
date: 2026-11-29
type: skill
category: Business Analysis
tags: [business-analyst, skill, process-modeling, bpmn, diagramming, visualization]
source: GitHub
---

# draw.io - Free Open-Source Diagramming and BPMN Visualization Tool

## What is it?
draw.io (also known as diagrams.net) is a free, open-source, client-side JavaScript diagramming editor that runs entirely in the browser, as a desktop app, or embedded inside tools like Confluence, Jira, GitHub, and VS Code. It supports flowcharts, BPMN-style process diagrams, UML, ER diagrams, org charts, swimlane diagrams, and mind maps, all without sending diagram data to any server.

## Why it matters for Business Analysts
Visual modeling is core to BA work — process flows, BPMN diagrams, decision trees, swimlanes, org charts, and data flow diagrams all need to be drawn, shared, and iterated with stakeholders. draw.io gives BAs a professional, Visio-equivalent diagramming tool at zero licensing cost, with built-in BPMN notation shapes and the integrations (Confluence, Jira, Google Drive, SharePoint) that most enterprise BA toolchains already rely on. Its fully client-side architecture also makes it attractive in regulated or security-conscious environments where diagram content cannot leave the organization's systems.

## How to use it in BA Workflows
1. **Process Flow Documentation** - Draw end-to-end business process flowcharts and BPMN swimlane diagrams to document current-state ("as-is") and future-state ("to-be") processes for stakeholder review.
2. **Requirements Visualization** - Translate written requirements into ER diagrams, data flow diagrams, or UML use-case diagrams to validate shared understanding with technical teams.
3. **Stakeholder and Org Mapping** - Build org charts and relationship maps to clarify decision-making authority, RACI structures, and communication lines during stakeholder analysis.
4. **Confluence/Jira-Embedded Diagrams** - Embed live-editable draw.io diagrams directly inside Confluence pages or Jira tickets so process diagrams stay versioned alongside requirements documentation.
5. **Decision Tree and Rule Modeling** - Sketch decision trees and business rule flows ahead of formal DMN modeling, giving stakeholders an accessible visual before handing off to a rules engine.

## Key Features
- General-purpose diagramming: flowcharts, BPMN notation, UML, ER diagrams, network/org charts, mind maps
- Fully client-side — no diagram data sent to a server, works offline, strong privacy/security posture
- Import/export to standard formats (XML/mxGraph, SVG, PNG, PDF, Visio .vsdx)
- Deep integrations: Confluence/Jira plugins, GitHub/GitLab, Google Drive, OneDrive/SharePoint, VS Code extension
- Extensive shape libraries, including BPMN notation and cloud architecture icon sets (AWS/Azure/GCP)
- Desktop app available via the companion Electron-based drawio-desktop project

## Technology Stack
- **Languages:** JavaScript (core editor), with legacy Java heritage from the underlying mxGraph library
- **Dependencies:** mxGraph graph-drawing library; Electron for desktop builds; SVG/Canvas rendering in-browser
- **License:** Apache License 2.0 (source code); "draw.io" name and logo are separately trademark-restricted

## GitHub Resources
- [jgraph/drawio](https://github.com/jgraph/drawio) - Free, open-source, client-side diagramming editor supporting BPMN, UML, flowcharts, and more

## Related Skills
- [[Drawio-Skill - AI-Powered Natural Language Diagram Generation]]
- [[Drawio-AI-Kit - AI-Powered Draw.io Diagram Generation with BPMN Support]]
- [[BPMN Process Designer - Vue.js Extended BPMN Modeler Built on bpmn-js]]
- [[PlantUML - Diagrams-as-Code for Business Analysts]]
