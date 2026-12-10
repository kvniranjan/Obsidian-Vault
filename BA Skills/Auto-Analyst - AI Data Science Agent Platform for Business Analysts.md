---
date: 2026-12-10
type: skill
category: Business Analysis
tags: [business-analyst, skill, data-analysis, ai-assisted, llm, python, dspy, business-intelligence]
source: GitHub
---

# Auto-Analyst - AI Data Science Agent Platform for Business Analysts

## What is it?
Auto-Analyst is an open-source, modular AI system from FireBird Technologies that automates end-to-end data science work — data cleaning, statistical analysis, machine learning, and visualization — through a chat interface. A planner agent routes natural-language questions to specialized sub-agents (preprocessing, statistics, scikit-learn modeling, and Plotly visualization), or a user can address an agent directly with an `@mention`. It is LLM-agnostic, works with a user's own API key, and has over 700 GitHub stars.

## Why it matters for Business Analysts
BAs are often handed raw exports (CSV/XLSX, CRM pulls, ad platform data, SQL tables) and asked to turn them into evidence for requirements, business cases, or acceptance criteria — without always having a data scientist on hand. Auto-Analyst lets a BA upload a dataset, describe it in plain language, and ask business questions directly, with specialized agents handling cleaning, statistical testing, light ML, and chart generation automatically. Its planner-based multi-agent design keeps each step traceable (which agent ran, what code it generated), which matters when evidence needs to be defensible in a stakeholder review. Native connectors for CRM (HubSpot, Salesforce), ad platforms (Google/Meta/LinkedIn Ads), and SQL databases (Postgres, MySQL, Oracle, DuckDB) mean BAs can go from a live business system to an answer without a separate ETL step.

## How to use it in BA Workflows
1. **Requirements Validation via Data** - Connect a CRM or SQL source and ask the planner business questions ("What % of leads convert within 30 days by region?") to check whether a proposed requirement matches actual data patterns before it's written into a spec.
2. **Data Quality and Migration Scoping** - Use `@preprocessing_agent` to surface nulls, type mismatches, and duplicate records in a source extract, feeding directly into data-mapping and migration gap analysis.
3. **KPI and Acceptance Criteria Baselining** - Use `@statistical_analytics_agent` to run correlation, regression, or ANOVA tests against historical data so acceptance criteria and target KPIs are grounded in measured baselines rather than guesses.
4. **Stakeholder-Ready Visual Evidence** - Use `@data_viz_agent` to generate Plotly charts on demand during a workshop ("chart incident volume by category for 2025") and drop them straight into a business case or steering-committee deck.
5. **Lightweight Predictive What-Ifs** - Use `@sk_learn_agent` to run quick classification/clustering (e.g. customer segmentation with KMeans) to inform a solution option's feasibility before committing to a full data-science engagement.

## Key Features
- **Planner-routed multi-agent architecture** - A planner agent interprets each query and dispatches it to one or more specialized agents, or a user can tag an agent directly (e.g. `@sk_learn_agent`)
- **DSPy-based agents** - Each agent is a DSPy signature, making the pipeline modular, inspectable, and customizable without rewriting prompts from scratch
- **LLM-agnostic, bring-your-own-key** - Works with OpenAI, Anthropic, Deepseek (via Groq), or other providers; users pay only for their own usage
- **Chat-based UI with code editor** - Generated code is shown and editable inline, with AI-assisted edits and auto-fixing of broken code
- **Built-in business data connectors** - Native integrations for ad platforms (Google, Meta, LinkedIn Ads), CRM (HubSpot, Salesforce), and SQL databases (Postgres, MySQL, Oracle, DuckDB)
- **Guardrails** - Built-in checks aimed at making generated analysis more reliable and interpretable
- **Enterprise features** - Usage dashboard, credits/limits, role-based permissions, and scheduled/auto-regenerating reports (enterprise tier)

## Technology Stack
- **Languages:** Python (backend/agents), with a separate web frontend
- **Dependencies:** DSPy (agent orchestration), pandas, NumPy, statsmodels, scikit-learn, Plotly
- **License:** MIT

## GitHub Resources
- [FireBird-Technologies/Auto-Analyst](https://github.com/FireBird-Technologies/Auto-Analyst) - Open-source, multi-agent AI data science platform with a chat interface; 700+ stars

## Related Skills
- [[PandasAI - Conversational AI Data Analysis for Business Analysts]]
- [[DeepAnalyze - Agentic LLM for Autonomous Data Science and Reporting]]
- [[Apache Superset - Data Exploration and Visualization Platform]]
- [[Evidence - SQL and Markdown Business Intelligence Reporting Platform]]
