---
date: 2026-12-09
type: skill
category: Business Analysis
tags: [business-analyst, skill, requirements-management, traceability, ai-assisted-ba, mcp]
source: GitHub
---

# RTMX - Requirements Traceability Matrix for AI-Agent-Driven Development

## What is it?
RTMX is an open-source CLI (and MCP server) that keeps a requirements traceability matrix as a plain CSV file in git, then lets both humans and AI coding agents claim, implement, and verify those requirements against the actual codebase. It closes the loop between a written requirement and the test evidence that proves it was delivered, rather than letting the RTM drift into a stale spreadsheet.

## Why it matters for Business Analysts
Traceability matrices are a core BA deliverable, but they rot the moment delivery teams start using AI coding agents that move faster than a human can update a spreadsheet. RTMX gives BAs a traceability artifact that lives in version control next to the code, stays accurate because verification is automated against real test runs, and exposes machine-readable status (`rtmx status`, `rtmx health`, `rtmx backlog`) that a BA can report from directly. It's also a concrete, working example of how requirements management is being adapted for AI-assisted delivery workflows, a trend BAs increasingly need to understand even if they never touch the CLI themselves.

## How to use it in BA Workflows
1. **Author the RTM as structured data** - Write requirements into `.rtmx/database.csv` in the repo instead of a disconnected Excel traceability matrix, so the BA's requirement set is versioned alongside the product it describes.
2. **Hand off prioritized work to delivery** - Use `rtmx next --one` to surface the highest-priority unblocked requirement, giving developers or agents a single, unambiguous next item sourced directly from the BA's backlog.
3. **Get proof of delivery, not just a status update** - Run `rtmx verify` to cross-reference automated test results against each requirement; a requirement is only marked COMPLETE with a verifying attestation, so "done" in the RTM means tested, not just coded.
4. **Report coverage and risk at a glance** - Use `rtmx status`, `rtmx health`, and `rtmx backlog` to pull a live view of requirement coverage, blocked items, and outstanding work for stakeholder updates, without manually reconciling a spreadsheet.
5. **Supervise AI agents against the spec** - Expose the RTM to coding agents (Claude Code, Cursor, Codex) via the built-in MCP server, so agents work against the BA's actual requirements and verification criteria instead of an informal prompt.

## Key Features
- Git-native CSV requirements database - no external database or SaaS lock-in; diffs and history are plain git history.
- Automated test-to-requirement verification - auto-detects 10+ test frameworks (Go, pytest, Cargo, npm, Gradle, Maven, Mix, Swift, Dart, Ruby) to confirm a requirement is actually covered.
- Signed completion attestations (v2.0.0+) - a requirement can't be self-marked complete by an agent; a verifying signature is required, guarding against agents impersonating QA.
- MCP server surface - exposes status, backlog, next, and verify as tools directly inside agentic coding assistants.
- Optional hosted/self-managed "Sync" layer - lets multiple humans and agents claim and coordinate work on the same RTM in near-real time.
- Single static binary - no runtime dependencies, cross-platform (Linux/macOS/Windows, amd64/arm64), GPG-signed releases with SBOM.

## Technology Stack
- **Languages:** Go (CLI and MCP server); legacy Python CLI deprecated and EOL as of September 2026.
- **Dependencies:** Minimal - Cobra (CLI framework) and a YAML parser; CGO disabled for a fully static binary.
- **License:** Apache-2.0

## GitHub Resources
- [rtmx-ai/rtmx](https://github.com/rtmx-ai/rtmx) - Open source client/CLI and MCP server for RTMX Sync, a requirements traceability matrix for closed-loop, AI-agent-driven product development.

## Related Skills
- [[OpenFastTrace - Requirements Traceability Suite]]
- [[TRLC - Treat Requirements Like Code with a Domain-Specific Language]]
- [[rmToo - Git-Native Requirements Management Tool]]
- [[OpenSpec - AI-Powered Spec-Driven Development Framework]]
- [[GitHub Spec-Kit - AI-Powered Spec-Driven Development Toolkit]]
