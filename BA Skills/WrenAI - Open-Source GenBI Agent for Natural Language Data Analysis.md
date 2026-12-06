---
date: 2026-12-06
type: skill
category: Business Analysis
tags: [business-analyst, skill, data-analysis, text-to-sql, business-intelligence, ai-assisted-ba-workflows, decision-management]
source: GitHub
---

# WrenAI - Open-Source GenBI Agent for Natural Language Data Analysis

## What is it?
WrenAI (Canner/WrenAI) is an open-source Generative BI (GenBI) agent that lets people ask natural-language questions and get back trusted SQL, charts, and dashboards. It sits on top of 20+ data sources (BigQuery, Snowflake, PostgreSQL, ClickHouse, Redshift, Databricks, and more) through a governed semantic layer rather than replacing the warehouse or BI stack already in place.

## Why it matters for Business Analysts
BAs are routinely the bridge between stakeholders who need answers from data and the SQL/BI tooling required to get them. WrenAI removes the SQL bottleneck: a BA can ask a question in plain English and get a verifiable query plus a chart, instead of waiting on a data engineer or hand-writing SQL. Because the semantic layer encodes business definitions (models, metrics, relationships) once, answers stay consistent across requests — which is exactly the kind of shared "single source of truth" a BA is normally asked to defend. It also gives BAs a fast way to prototype data requirements and validate assumptions with real numbers before writing them into a formal spec.

## How to use it in BA Workflows
1. **Ad-hoc stakeholder Q&A** - Connect WrenAI to a reporting warehouse and let BAs or even business stakeholders ask follow-up questions directly ("what was churn by region last quarter?") without opening a BI tool or filing a data request.
2. **Requirements validation with real data** - Before finalizing a requirement or acceptance criterion that depends on a metric, use WrenAI to quickly check what the underlying data actually shows, surfacing data-quality or definition gaps early.
3. **Semantic layer as a living data dictionary** - Model key business entities, metrics, and relationships once in WrenAI's Modeling Definition Language (MDL); this becomes a documented, enforced definition of terms BAs would otherwise track in a spreadsheet glossary.
4. **Rapid dashboard drafting** - Generate first-pass charts and dashboards from a conversation to use as discussion artifacts in stakeholder workshops, then hand off the validated query to engineering for a production dashboard.
5. **Decision support packs** - Pull supporting evidence (trends, breakdowns, comparisons) on demand while preparing a decision document, so recommendations are backed by live queries rather than stale exports.

## Key Features
- Natural-language-to-SQL across 20+ data sources, including major warehouses and query engines
- Governed semantic layer (MDL) defining models, columns, relationships, views, cubes, and metrics for consistent answers
- AI context layer (memory, examples, unstructured business knowledge) layered on top of the semantic layer
- Auto-generated charts and dashboards from conversational queries
- MCP (Model Context Protocol) support so other AI agents can query the semantic layer directly
- Deployable self-hosted via Docker, keeping data and queries inside the organization's own infrastructure

## Technology Stack
- **Languages:** Python (backend/AI services), Rust (Wren Engine core), TypeScript (UI)
- **Dependencies:** LLM providers (OpenAI, Azure OpenAI, and others), vector store for semantic context, Docker for deployment, connectors for BigQuery/Snowflake/PostgreSQL/ClickHouse/Databricks/Redshift and other warehouses
- **License:** Mixed — core/SDK components under Apache-2.0, with AGPL-3.0 and CC-BY-4.0 covering other parts of the repo (check each component's LICENSE file)

## GitHub Resources
- [Canner/WrenAI](https://github.com/Canner/WrenAI) - Open-source GenBI agent turning natural-language questions into governed SQL, charts, and dashboards

## Related Skills
- [[PandasAI - Conversational AI Data Analysis for Business Analysts]]
- [[DeepAnalyze - Agentic LLM for Autonomous Data Science and Reporting]]
- [[Evidence - SQL and Markdown Business Intelligence Reporting Platform]]
- [[Apache Superset - Data Exploration and Visualization Platform]]
