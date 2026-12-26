---
date: 2026-12-26
type: skill
category: Business Analysis
tags: [business-analyst, skill, process-modeling, bpmn, process-mining, ai-assisted-ba, decision-management]
source: GitHub
---

# ProMoAI - AI-Powered Process Model Generation and Agentic Process Mining

## What is it?
ProMoAI is an open-source suite from the Fraunhofer FIT process mining group that uses large language models to turn natural-language process descriptions into formal process models (BPMN or Petri nets), and to run autonomous agents over event logs to produce data-grounded analytical reports. It ships as a Streamlit app (with a hosted demo) and as an installable Python library (`pip install promoai`), and its approach was published and peer-reviewed at IJCAI 2024.

## Why it matters for Business Analysts
ProMoAI collapses the gap between a stakeholder's plain-English description of "how the process works" and a reviewable, standards-compliant BPMN diagram — no modeling tool fluency required to get a first draft. Its chat-based refinement loop lets a BA iterate on a model the way they'd iterate on requirements text, while its companion agentic module (PMAx) lets a BA ask natural-language analytical questions of an event log and get back tables, charts, and narrative insight without writing process-mining code themselves. Because only column names/types (not raw event data) are sent to the LLM, it's a more defensible option for BAs working with sensitive operational data. It's also useful for rapid "as-is vs. to-be" modeling: discover the as-is model from logs, then chat-edit toward the to-be state.

## How to use it in BA Workflows
1. **Draft BPMN from stakeholder interviews** - Paste a written description of a process (from a workshop transcript or elicitation notes) into ProMoAI and get a generated BPMN diagram as a starting point for validation with stakeholders, instead of drawing it manually.
2. **Discover as-is models from system logs** - Feed an XES event log (exported from a workflow/BPM system) to discover the actual as-is process model, surfacing real execution paths a BA can compare against the documented process.
3. **Iteratively refine models via chat** - Upload an existing BPMN or Petri net and use conversational prompts ("add an approval step before X", "merge these two gateways") to evolve the model, keeping a BA's edits traceable to plain-language rationale.
4. **Encode business rules as DECLARE constraints** - Describe compliance or business rules in natural language to generate rule-constrained POWL models with support/confidence metrics, useful for documenting policy-driven exceptions in a process.
5. **Run agentic root-cause and bottleneck analysis** - Use the PMAx Engineer/Analyst agent pair to interrogate an event log ("where are the biggest delays in this process?") and receive narrative reports and charts for inclusion in a process-improvement business case.

## Key Features
- Natural-language-to-BPMN/PNML generation for rapid first-draft process modeling
- Chat-based iterative refinement of uploaded BPMN or Petri net models
- XES event log discovery with LLM-assisted refinement of the discovered model
- DECLARE-constraint-based rule modeling with repair metrics (event, trace, edit-distance)
- PMAx agentic analytics: multi-agent (Engineer/Analyst) pipeline that generates and runs local Python analysis code against event logs
- Privacy-conscious design: only schema metadata (not raw event rows) is sent to the LLM
- Hosted Streamlit demo alongside a locally runnable app and installable Python package

## Technology Stack
- **Languages:** Python (3.11+)
- **Dependencies:** Streamlit (app UI), POWL/pm4py-family process mining libraries, LLM API access (OpenAI/Gemini-class providers referenced in repo topics)
- **License:** AGPL-3.0

## GitHub Resources
- [fit-process-mining/ProMoAI](https://github.com/fit-process-mining/ProMoAI) - AI-powered process mining suite converting natural language to process models and running agentic event-log analysis

## Related Skills
- [[PM4Py - Process Mining for Business Analysts]]
- [[BPMN Assistant (LLM-Powered)]]
- [[Open-BPMN - Extensible BPMN 2.0 Modeler for IDEs and Web]]
- [[Cortado - Interactive Process Mining and Discovery Tool]]
- [[DeepAnalyze - Agentic LLM for Autonomous Data Science and Reporting]]
