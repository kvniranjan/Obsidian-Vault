---
date: 2026-12-08
type: skill
category: Business Analysis
tags: [business-analyst, skill, AI-agent, PRD, requirements, document-generation, LLM, automation]
source: GitHub
---

# GTPlanner - AI-Powered PRD Generation Tool

## What is it?
[GTPlanner](https://github.com/OpenSQZ/GTPlanner) is an open-source tool that turns natural-language feature descriptions into structured Agent PRDs — step-by-step standard operating procedures (SOPs) that an AI agent (or a development team) can follow to build the feature. It is built by the OpenSQZ organization on top of PocketFlow, an async workflow engine, and ships with a Web UI, CLI, REST API, and MCP server so it can slot into whatever toolchain a team already uses.

## Why it matters for Business Analysts
BAs routinely translate a stakeholder's one-line ask into a detailed requirements document, and GTPlanner automates the first draft of that translation, producing a sectioned plan (scope, steps, tools needed) in minutes instead of hours. Its "Composable Prefabs" concept — reusable functional modules that plug into a plan — maps naturally onto a BA's reusable requirement templates and process patterns, letting a team build up a library of proven planning blocks. Because it exposes the same planning engine through a Web UI, CLI, API, and MCP, a BA can draft a plan interactively, then hand the same artifact to developers' AI coding tools (Cursor, Windsurf, Copilot) without re-authoring it. Multi-format export also makes it easy to circulate drafts to stakeholders for review before work begins.

## How to use it in BA Workflows
1. **Rapid PRD drafting** - Feed a one- or two-sentence feature request into the Web UI or CLI and get back a structured Agent PRD with scope, steps, and required tools, which the BA then edits and refines with stakeholders.
2. **Reusable planning blocks (Prefabs)** - Capture recurring BA patterns (e.g., "approval workflow", "data import step") as Prefabs so future PRDs for similar features start from a vetted template instead of a blank page.
3. **Bridging BA output to dev tooling** - Export a finalized plan in a format consumable by AI coding assistants, keeping the requirements artifact as the single source of truth between business and engineering.
4. **API-driven intake automation** - Call the REST API from an intake form or chatbot so incoming stakeholder requests are auto-converted into a first-draft plan the BA reviews rather than writes from scratch.
5. **MCP integration for live elicitation** - Use the MCP server inside tools like Cursor or Cherry Studio during requirements workshops to generate and iterate on a plan in real time as stakeholders talk through a feature.

## Key Features
- **Deterministic planning** - Produces clear, ordered SOPs intended to make the resulting execution path predictable rather than open-ended.
- **Composable Prefabs** - Reusable AI functional modules that can be mixed into new plans, with a community registry (`community-prefabs.json`) for sharing them.
- **Multiple interfaces** - Web UI, CLI, FastAPI-based REST API, MCP server, and a Claude Code plugin skill all drive the same planning engine.
- **Multi-format export** - Plans can be shared with teams in formats suited to further editing or handoff.
- **Pluggable LLM backends** - Works with OpenAI, Anthropic, Azure OpenAI, or any self-hosted OpenAI-compatible endpoint, so requirement content can stay within an organization's chosen infrastructure.

## Technology Stack
- **Languages:** Python (≥3.10, 3.11+ recommended)
- **Dependencies:** PocketFlow (async workflow engine), FastAPI, Dynaconf for configuration, `uv` as package manager, optional Langfuse tracing and Jina API for research tooling
- **License:** MIT License

## GitHub Resources
- [OpenSQZ/GTPlanner](https://github.com/OpenSQZ/GTPlanner) - AI-powered tool that converts natural-language requirements into structured Agent PRDs via Web UI, CLI, API, or MCP.

## Related Skills
- [[MetaGPT - Multi-Agent Requirements and Document Generation Framework]]
- [[GitHub Spec-Kit - AI-Powered Spec-Driven Development Toolkit]]
- [[OpenSpec - AI-Powered Spec-Driven Development Framework]]
- [[Use Case Writer - AI-Powered Use Case Specification Tool for Business Analysts]]
- [[RequirementLinter - AI-Powered User Story and Requirements Quality Reviewer]]
