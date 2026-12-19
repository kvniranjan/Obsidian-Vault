---
date: 2026-12-19
type: skill
category: Business Analysis
tags: [business-analyst, skill, diagramming, process-modeling, bpmn, flowcharts, visualization]
source: GitHub
---

# draw.io - Open-Source Visual Diagramming and Flowchart Editor

## What is it?
draw.io (the engine behind diagrams.net) is a free, open-source, client-side diagramming and whiteboarding application that runs entirely in the browser with no account or server required. It supports flowcharts, BPMN, UML, ER diagrams, network diagrams, mind maps, and wireframes, and can save files locally, to Git repos, or to cloud storage (Google Drive, OneDrive, Confluence, Jira). It is also embeddable in other tools and ships as a desktop Electron app.

## Why it matters for Business Analysts
BAs constantly need to produce process flows, swimlane diagrams, org charts, data flow diagrams, and wireframes for stakeholders, and draw.io is one of the most widely adopted free tools for exactly this. Because it is standards-based (BPMN shape libraries, UML, ER notation) and file-portable (XML/.drawio files that diff cleanly in Git), it fits naturally into documentation-as-code and version-controlled requirements workflows. Its zero-cost, no-lock-in nature (self-hostable, no SaaS subscription) makes it an easy default for BA teams in regulated or budget-constrained environments, and its broad shape library means a single tool covers most diagramming needs without switching apps. Direct Confluence/Jira embedding also lets BAs keep diagrams live inside existing requirements and story-tracking documentation.

## How to use it in BA Workflows
1. **Process and swimlane mapping** - Use the built-in flowchart and swimlane shapes to document current-state and future-state business processes for stakeholder review.
2. **BPMN modeling** - Draw BPMN 2.0 pools, lanes, gateways, and events using the native BPMN shape library for process documentation that aligns with BPM engines like Camunda or Flowable.
3. **Wireframing and UI mockups** - Use the mockup/wireframe shape set to sketch screens and flows when gathering and validating functional requirements with stakeholders.
4. **Data and system diagrams** - Create ER diagrams, data flow diagrams, and simple architecture diagrams to support data requirements and integration analysis.
5. **Embedded, version-controlled documentation** - Store `.drawio` files alongside requirements docs in Git, or embed diagrams directly in Confluence/Jira so process documentation stays versioned and linked to the artifacts it describes.

## Key Features
- Zero-dependency, client-side editor - works fully offline with no server or account, reducing data-governance concerns for sensitive process documentation.
- Rich shape libraries - BPMN, UML, ER, AWS/Azure/GCP architecture icons, flowcharts, and mind maps out of the box.
- Git- and Markdown-friendly file format - `.drawio` XML diffs reasonably well and can live in the same repo as requirements and specs.
- Multi-platform - web app, desktop (Electron) app, and embeddable widget for Confluence, Jira, and other platforms.
- Import/export interoperability - imports Visio files and exports to PNG, SVG, PDF, and other formats for sharing with stakeholders who don't use draw.io directly.

## Technology Stack
- **Languages:** JavaScript (client-side editor)
- **Dependencies:** mxGraph-derived rendering engine; Electron for the desktop build
- **License:** Apache License 2.0 (source code); separate terms apply to bundled icon/stencil libraries and marketplace distribution

## GitHub Resources
- [jgraph/drawio](https://github.com/jgraph/drawio) - The core draw.io / diagrams.net diagramming and whiteboarding editor.

## Related Skills
- [[Drawio-Skill - AI-Powered Natural Language Diagram Generation]]
- [[Drawio-AI-Kit - AI-Powered Draw.io Diagram Generation with BPMN Support]]
- [[PlantUML - Diagrams-as-Code for Business Analysts]]
- [[Egon.io - Domain Story Modeler for Collaborative Business Process Discovery]]
- [[Drawnix - Open-Source Collaborative Whiteboard with Mind Maps and Flowcharts]]
