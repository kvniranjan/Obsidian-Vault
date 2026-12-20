---
date: 2026-12-20
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, ai-assisted-ba, prd-generation, spec-driven-development]
source: GitHub
---

# GTPlanner - AI-Powered PRD Generation Tool

## What is it?
GTPlanner is an open-source AI tool that converts natural-language feature descriptions into structured Product Requirements Documents (PRDs) and technical design documentation. It runs as a web UI, CLI, FastAPI service, MCP server, or Claude Code plugin skill, and uses an async workflow engine (PocketFlow) to drive a repeatable requirements-to-design pipeline.

## Why it matters for Business Analysts
BAs spend a large share of their time translating stakeholder conversations into well-structured requirements and design artifacts. GTPlanner automates the first draft of that translation — turning a plain-language ask into a structured PRD with architecture notes, technology recommendations, and exportable documentation — so the BA can focus on validation, refinement, and stakeholder alignment rather than blank-page drafting. Its MCP and Claude Code integrations also let BAs embed PRD generation directly into existing AI-assisted workflows and tools like Cursor or Cherry Studio.

## How to use it in BA Workflows
1. **Rapid PRD drafting** - Feed a stakeholder's plain-language feature request into the web UI or CLI to generate a first-draft PRD, then edit and refine with the business context only a human BA has.
2. **Requirement analysis and clarification** - Use the Claude Code skill's requirement-analysis tooling to surface ambiguous or missing requirements before they reach development.
3. **Technology and architecture scoping** - Leverage the tool's technology-stack recommendation feature to give BAs a starting point for feasibility discussions with engineering.
4. **Deep research for requirements** - Use the deep-research capability (via Jina API) to pull supporting context and precedent when scoping unfamiliar domains.
5. **Multi-format export for stakeholder review** - Export generated PRDs and design documents in shareable formats for circulation to stakeholders and sign-off.

## Key Features
- **Requirements-to-PRD pipeline** - Converts natural language into structured PRDs and SOP-style design documents.
- **Multiple interfaces** - Web UI, interactive CLI, FastAPI service with API docs, and MCP server for use inside other AI tools.
- **Claude Code plugin skill** - Triggered by terms like "PRD" or "design document" for in-editor requirement drafting.
- **Prefab ecosystem** - Reusable, versioned functional modules the planner can recommend and compose into a plan.
- **Deterministic, composable workflow engine** - Built on PocketFlow for predictable, auditable generation steps rather than opaque single-shot LLM output.
- **Flexible LLM backends** - Works with OpenAI, Anthropic, Azure OpenAI, or self-hosted OpenAI-compatible endpoints.

## Technology Stack
- **Languages:** Python 3.10+ (3.11+ recommended)
- **Dependencies:** FastAPI, PocketFlow (async workflow engine), Dynaconf, Docker, MCP (Model Context Protocol), optional Langfuse tracing
- **License:** MIT

## GitHub Resources
- [OpenSQZ/GTPlanner](https://github.com/OpenSQZ/GTPlanner) - AI-powered tool that turns natural-language requirements into structured PRDs and technical design documentation.

## Related Skills
- [[GitHub Spec-Kit - AI-Powered Spec-Driven Development Toolkit]]
- [[OpenSpec - AI-Powered Spec-Driven Development Framework]]
- [[MetaGPT - Multi-Agent Requirements and Document Generation Framework]]
- [[Use Case Writer - AI-Powered Use Case Specification Tool for Business Analysts]]
- [[Lore RAC-Core - Requirements as Code for AI-Assisted BA Workflows]]
