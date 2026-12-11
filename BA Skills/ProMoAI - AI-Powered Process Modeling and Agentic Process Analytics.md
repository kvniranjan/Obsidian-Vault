---
date: 2026-12-11
type: skill
category: Business Analysis
tags: [business-analyst, skill, process-modeling, process-mining, bpmn, ai-assisted-ba, data-analysis]
source: GitHub
---

# ProMoAI - AI-Powered Process Modeling and Agentic Process Analytics

## What is it?
ProMoAI is an open-source process mining suite that uses large language models to turn natural language descriptions or raw event logs into formal process models (BPMN diagrams and Petri nets). It ships two components: ProMoAI for model generation and refinement, and PMAx, an agentic analytics layer that answers business questions about event logs by writing and running its own analysis code.

## Why it matters for Business Analysts
BAs routinely translate stakeholder narratives and operational logs into process diagrams and insight reports, work that is slow and error-prone by hand. ProMoAI lets a BA describe a process in plain English and get a reviewable BPMN model back, or point the tool at an XES event log and get an AI-discovered baseline model to refine through chat instead of a modeling tool. The PMAx analytics agent extends this further by generating narrative, chart-backed answers to ad hoc process questions while only sending metadata (column names and types) to the LLM, which matters for analysts working with sensitive process data.

## How to use it in BA Workflows
1. **Rapid process model drafting** - Describe a process narrative in natural language and have ProMoAI generate an initial BPMN or Petri net model, cutting first-draft modeling time before a formal review session.
2. **Model refinement via chat** - Upload an existing BPMN/PNML model from stakeholder interviews and iteratively adjust it through conversational prompts instead of manual diagram editing.
3. **Data-grounded process discovery** - Feed an XES event log to generate a discovery baseline model, then use DECLARE constraint checks (support/confidence/repair) to validate the model against actual process execution.
4. **Ad hoc process analytics** - Use PMAx's Engineer/Analyst agent pair to answer business questions about an event log, producing tables, charts, and written explanations without writing analysis code manually.
5. **Privacy-aware AI analysis** - Rely on PMAx's metadata-only approach when exploring sensitive operational data, since raw records stay local while only column names/types reach the LLM.

## Key Features
- Text-to-model generation of BPMN or PNML models from natural language descriptions
- Conversational model refinement for existing BPMN/Petri net diagrams
- Rule-based POWL discovery from DECLARE constraints with support, confidence, and repair inspection
- PMAx agentic analytics with a divide-and-conquer Engineer/Analyst architecture
- Generates local Python code to compute metrics, tables, charts, and narrative reports
- Streamlit-based interactive app alongside a pip-installable `promoai` package

## Technology Stack
- **Languages:** Python (3.11+)
- **Dependencies:** Streamlit, POWL process modeling library, PM4Py-adjacent process mining stack, LLM APIs (OpenAI, Gemini, Copilot), BPMN/PNML/XES format support
- **License:** AGPL-3.0

## GitHub Resources
- [fit-process-mining/ProMoAI](https://github.com/fit-process-mining/ProMoAI) - AI-powered process mining suite combining LLM-based model generation with agentic event log analytics

## Related Skills
- [[PM4Py - Process Mining for Business Analysts]]
- [[BPMN Assistant (LLM-Powered)]]
- [[Cortado - Interactive Process Mining and Discovery Tool]]
- [[DeepAnalyze - Agentic LLM for Autonomous Data Science and Reporting]]
