---
date: 2026-11-30
type: skill
category: Business Analysis
tags: [business-analyst, skill, process-mining, process-modeling, bpmn, ai, llm, data-analysis, event-log]
source: GitHub
---

# ProMoAI - LLM-Powered Process Mining and Model Generation

## What is it?
ProMoAI is an open-source process mining suite developed by Fraunhofer FIT that uses large language models to bridge natural language and formal process models. It has two modules: **ProMoAI**, which generates BPMN, Petri net, or POWL process models directly from plain-language descriptions or XES event logs and lets you refine them conversationally, and **PMAx**, a multi-agent system (an "Engineer" and an "Analyst" agent) that answers natural-language business questions about event logs and produces tables, charts, and narrative reports.

## Why it matters for Business Analysts
BAs routinely translate interview notes, system logs, and stakeholder descriptions into formal process diagrams — a slow, manual step that ProMoAI automates by generating a first-draft BPMN or Petri net model straight from text or raw event data. PMAx extends this to analysis: instead of writing SQL or Python to answer "where are the bottlenecks?" or "what's the most common deviation?", a BA can ask in plain English and get a chart and written explanation back. The tool is privacy-conscious — only column names and types are sent to the LLM, with raw event data and code execution staying local — which matters when working with sensitive operational data.

## How to use it in BA Workflows
1. **Text-to-Model Drafting** - Describe a process in plain language (from a stakeholder interview or process walkthrough) and generate an initial BPMN or Petri net diagram instantly, skipping the manual modeling step.
2. **Event-Log-to-Model Discovery** - Upload an XES event log exported from an ERP, CRM, or ticketing system to auto-discover the as-executed process model, then refine it through chat to clean up noise or merge rare variants.
3. **Conversational Model Refinement** - Iterate on an existing BPMN or Petri net by chatting changes ("add an approval gateway after review", "merge these two branches") instead of manually editing diagram elements.
4. **Rule-Based Discovery with DECLARE** - Use DECLARE constraints to discover a POWL model when a stricter, rule-driven view of the process is needed for compliance or audit purposes.
5. **Natural-Language Event-Log Q&A (PMAx)** - Ask business questions directly about an event log ("which case variant has the longest cycle time?") and receive an auto-generated chart plus a written narrative insight, without writing analysis code.

## Key Features
- **Text-to-BPMN/Petri-net generation** - Converts natural-language process descriptions into formal, valid diagrams
- **XES event-log model discovery** - Auto-discovers process models from real system logs, then allows LLM-assisted refinement
- **DECLARE-based rule discovery** - Produces POWL models from declarative constraints for stricter, rule-driven process views
- **Multi-agent analytics (PMAx)** - An Engineer agent writes and runs local code; an Analyst agent turns results into charts and narrative reports
- **Privacy-by-design** - Only column names/types reach the LLM; raw data and code execution stay local
- **Flexible deployment** - Runs as a hosted Streamlit app, locally via `streamlit run`, or installable as the `promoai` pip package

## Technology Stack
- **Languages:** Python (3.11+)
- **Dependencies:** Streamlit (UI), pm4py-style process mining primitives, LLM provider APIs (e.g., OpenAI, Gemini)
- **License:** AGPL-3.0

## GitHub Resources
- [fit-process-mining/ProMoAI](https://github.com/fit-process-mining/ProMoAI) - AI suite for text/log-to-model generation and agentic event-log analytics

## Related Skills
- [[PM4Py - Process Mining for Business Analysts]]
- [[Cortado - Interactive Process Mining and Discovery Tool]]
- [[BPMN Assistant (LLM-Powered)]]
