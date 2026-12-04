# Agent Governance Gateway — Design Docs

An MCP / function-calling governance gateway for enterprises. Design-only; no application code.

**Core promise:** limited, measured risk plus audit-ready evidence. Never zero risk, never "compliant".

**Working assumption:** single-tenant data plane in the customer environment; vendor control plane only for licensing/signed policy templates.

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

## Architecture in one line

Agent → `pep` (MCP proxy) → identity → registry → scan → taint → `pdp` → forward to tool, with approval and hash-chained audit on the side. Monitor and enforce share one pipeline; they differ only at the final effect step.

## Reading order for an engineer

1. `04-component-architecture.md` — modules, interfaces, objects, failure matrix
2. `05-sequence-diagrams.md` — benign, blocked, approval, monitor-only, config reload
3. `02-system-context-trust-boundaries.md` — what is trusted and where the network choke point is
4. `03-threat-model.md` — threat → control → residual risk
