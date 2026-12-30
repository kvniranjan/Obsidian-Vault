---
title: product-discovery-skills
date: 2026-12-30
tags:
  - product-owner
  - product-management
  - github
source: https://github.com/Elsevanderberg1/product-discovery-skills
repo: Elsevanderberg1/product-discovery-skills
status: recommended
---

# product-discovery-skills

## Verdict

This is worth a product owner's time if customer interviews exist but decisions still depend on anecdotes and whoever speaks loudest. It turns Markdown transcripts into an ICP-screened, phase-mapped, clustered, and importance-by-prevalence-ranked opportunity set, with customer quotes retained as evidence. It is a Claude Code skill collection, not a validated research system, so use it to expose and challenge patterns, not to outsource discovery judgment.

## Repository

- Repository: [Elsevanderberg1/product-discovery-skills](https://github.com/Elsevanderberg1/product-discovery-skills)
- Primary language: Not exposed in the accessible GitHub repository page; the repository is primarily Markdown and shell installation files.
- License: MIT
- Stars: 43
- Forks: 9
- Open issues: 1
- Created: Not exposed in the accessible GitHub repository page
- Last pushed: Not exposed in the accessible GitHub repository page
- Main topics: assumptions, claude-code, customeropportunities, icp, opportunity-discovery, product, productdiscovery, testing
- Releases: None shown on the accessible repository page

## Why This Repo Was Picked

It won because it addresses the problem between raw discovery evidence and a product decision. The six shipped skills preserve interviewee and quote links, keep opportunities partitioned by JTBD phase, surface misfits instead of silently discarding them, and rank clusters using importance and prevalence. That is materially more useful for a PO than another repository of generic templates, and it is not already covered by the vault's existing repository notes.

## Shortlist Considered

| Repo | What it offers | Why it did not win or why it won |
|---|---|---|
| [Elsevanderberg1/product-discovery-skills](https://github.com/Elsevanderberg1/product-discovery-skills) | Claude Code pipeline from interview transcripts to prioritized opportunities | Won: strongest evidence-to-opportunity workflow and clear intermediate artifacts |
| [saviossouto-claudeai/pbb-master](https://github.com/saviossouto-claudeai/pbb-master) | PBB Canvas, backlog revival, story slicing, and Markdown export | Useful after discovery, but Claude-specific and focused on backlog construction rather than evidence collection |
| [mreider/agilemarkdown](https://github.com/mreider/agilemarkdown) | Git-backed Markdown backlog with XP workflow coaching | Already referenced in the vault and more focused on execution mechanics than discovery |
| [messeb/skills](https://github.com/messeb/skills) | Broad Claude plugin marketplace with discovery and requirements skills | Broader and more setup-heavy; the product-discovery plugin is one part of a much larger engineering-oriented marketplace |
| [priankr/prd-templates](https://github.com/priankr/prd-templates) | Curated PRD and one-pager templates | Easy to reuse, but starts after the harder problem of deciding which customer opportunity deserves attention |

## What It Is

This is a collection of Claude Code skills, not a standalone product or database. The intended pipeline is `icp-screener`, `phase-map-analyst`, `opportunity-analyst`, `opportunity-clusterer`, and `opportunity-sizer`, with `opportunity-analyst-reset` supporting clean reruns. Each stage reads or writes Markdown artifacts in a TEMP folder, so the handoff between stages is inspectable and diff-friendly.

The workflow is rooted in JTBD and Opportunity Solution Tree concepts. It filters transcripts against an ICP, maps the job into phases, extracts opportunities in the customer's voice, clusters them by phase, and scores clusters using importance multiplied by prevalence. The README explicitly says the pipeline is a convention rather than a runtime, and that the skills can also be invoked independently.

## Why It Is Useful For Product Owners

- Discovery: screen a large interview folder before spending time on transcripts outside the target customer profile.
- User research: preserve the interviewee and quote behind each opportunity instead of accepting an untraceable summary.
- Stakeholder alignment: review one phase map and one opportunity list with design, engineering, sales, or support.
- Prioritization: compare customer importance with prevalence instead of using frequency alone.
- Roadmap planning: select a problem area before proposing a feature or epic.
- Experimentation: use the ranked opportunity as the input to solution generation and test planning.
- Backlog refinement: reject solution-shaped backlog items that have no clear customer problem or evidence trail.

## How I Would Actually Use It

1. Export a batch of interview notes as Markdown and run `icp-screener` against the agreed ICP definition.
2. Review the screened folder and remove obvious transcript-quality problems before running downstream skills.
3. Run `phase-map-analyst` on one JTBD and treat its 3 to 8 phases as a working hypothesis, not settled truth.
4. Run `opportunity-analyst`, then inspect the appended sections in each transcript and challenge any opportunity without a clear customer quote.
5. If misfits cluster around a phase, rerun the phase-map step, use `opportunity-analyst-reset`, and regenerate stale analyst output.
6. Run `opportunity-clusterer` to create a phase-partitioned list with supporting interviewees and verbatim quotes.
7. Run `opportunity-sizer`, then take the top opportunity and its evidence into a product-trio decision or a focused experiment brief.

## Limitations / Watch Outs

- It requires Claude Code and a local skills installation. There is no web UI, Jira integration, analytics connector, or system-of-record write-back.
- The repository is small, with 14 visible commits, 1 open issue, no visible release history, and no independent evidence that the workflow improves product outcomes.
- Transcript extraction is not research validation. The model can misread context, flatten disagreement, or turn a weak signal into a confident opportunity.
- Importance is inferred only when stated, while prevalence depends on the transcript set. Small or biased samples can produce a precise-looking but unreliable ranking.
- The author explicitly treats the phase map as revisable and warns that parts of the process are simplified. A PO still needs to inspect source transcripts and make the decision.
- The skills mutate transcript files in the analyst and reset stages. Work on copies or version-controlled inputs so reruns are recoverable.
- The method is opinionated around JTBD phases and Teresa Torres-style opportunity mapping. It may fit poorly for operational backlogs, regulatory work, or products with little interview data.

## Best Starting Points

- [README](https://github.com/Elsevanderberg1/product-discovery-skills/blob/main/README.md)
- [Install script](https://github.com/Elsevanderberg1/product-discovery-skills/blob/main/install.sh)
- [ICP screener skill](https://github.com/Elsevanderberg1/product-discovery-skills/tree/main/skills/icp-screener)
- [Phase map analyst skill](https://github.com/Elsevanderberg1/product-discovery-skills/blob/main/skills/phase-map-analyst/SKILL.md)
- [Opportunity analyst skill](https://github.com/Elsevanderberg1/product-discovery-skills/tree/main/skills/opportunity-analyst)
- [Opportunity clusterer skill](https://github.com/Elsevanderberg1/product-discovery-skills/blob/main/skills/opportunity-clusterer/SKILL.md)
- [Opportunity sizer skill](https://github.com/Elsevanderberg1/product-discovery-skills/tree/main/skills/opportunity-sizer)

## Metadata

- Scan date: 2026-12-30
- Canonical repository URL: https://github.com/Elsevanderberg1/product-discovery-skills
- Duplicate detection uses the canonical GitHub repository URL across all Markdown files in the vault.
