# Agent Governance Gateway — Design Docs

An MCP / function-calling governance gateway for enterprises. Design-only; no application code.

**Core promise:** limited, measured risk plus audit-ready evidence. Never zero risk, never "compliant".

**Working assumption:** single-tenant data plane in the customer environment; vendor control plane only for licensing/signed policy templates.

## Architecture artifacts (start here)

**▶ [ALL DIAGRAMS IN ONE FILE](ARCHITECTURE-DIAGRAMS.md)** — 18 diagrams, context → sequence → policy → taint → audit → failure → end-to-end.

| # | Artifact | What it gives you |
|---|---|---|
| A | [Component architecture](docs/04-component-architecture.md) | Modules, request pipeline, objects, failure matrix |
| B | [Tool surfaces](docs/appendix-a-tool-surfaces.md) | Screens, CLI, config files, block message |
| C | [Mockup](mockups/surfaces.html) | Clickable HTML: approvals, detail, trace, evidence pack, config |
| D | [Interfaces & data model](docs/appendix-b-interfaces-and-data-model.md) | API contracts, event schema, hash rule, SQL DDL |
| E | [Sequence diagrams](docs/05-sequence-diagrams.md) | Benign, blocked, approval, monitor-only, config reload |
| F | [Context & trust boundaries](docs/02-system-context-trust-boundaries.md) | Trust zones, network choke point, data classification |
| G | [Threat model](docs/03-threat-model.md) | Threat → control → residual risk |

## Stage plan

| Stage | Document | Status |
|---|---|---|
| 1 | [Customer journey](docs/01-customer-journey.md) | Draft |
| 2 | [System context & trust boundaries](docs/02-system-context-trust-boundaries.md) | Draft |
| 3 | [Threat model](docs/03-threat-model.md) | Draft |
| 4 | [Component architecture](docs/04-component-architecture.md) | Draft |
| 5 | [Sequence diagrams](docs/05-sequence-diagrams.md) | Draft |
| 6 | Provenance design | Not started |
| 7 | Policy model | Not started |
| 8 | Audit & compliance design | Not started |
| 9 | Deployment & failure behaviour | Not started |
| 10 | Evaluation design | Not started |
| 11 | ADRs, risks, open questions, build order | Not started |

## System in one line

`agent → pep → idn → registry → scanner → taint → pdp → tool`, with approval and hash-chained audit on the side. Monitor and enforce share one pipeline; they differ only at the final effect step.

```
agg init → agg connect → agg policy lint → agg run → agg report
```
