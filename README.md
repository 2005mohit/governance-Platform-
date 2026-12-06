# Agent Governance Gateway (AGG)

Design for an enterprise **MCP / function-calling governance gateway** that sits between AI agents and internal tools.

**Core promise:** limited, measured risk plus audit-ready evidence.  
**Not promised:** zero risk, zero leaks, or legal compliance.

> Full report: [`docs/00-problem-and-solution-report.md`](docs/00-problem-and-solution-report.md)  
> All diagrams (18): [`ARCHITECTURE-DIAGRAMS.md`](ARCHITECTURE-DIAGRAMS.md)  
> Clickable mockup: [`mockups/surfaces.html`](mockups/surfaces.html)

---

## 1. What we are solving

Enterprises are giving AI agents real tool access (CRM, tickets, payments, files, email, HR, DBs). When an agent can call tools, a bad instruction becomes a bad action.

The unresolved questions:

| Enterprise question | Current pain |
|---|---|
| What can each agent access? | Access is scattered across agent configs, MCP servers, keys, prompts. |
| Can data leak or be hijacked by malicious content? | Indirect prompt injection comes through normal documents/tickets/web pages. |
| Who approved risky actions? | Approvals are not bound to the exact tool call and context. |
| Can we show an auditor what happened and why? | API logs miss policy decision, risk context, and integrity proof. |
| Can we try safely on one team first? | Controls are often all-or-nothing. |
| Will it break workflows or add latency? | Inline controls become outages or get bypassed. |

**Problem statement:** no standard, agent-agnostic enforcement point at the tool-call boundary that can observe, limit, approve, and produce verifiable evidence for agent actions — without modifying the agent or the tools.

---

## 2. Why now

- Agents are moving from chat to action; blast radius becomes system-level.
- DPDP (India) and EU AI Act expectations increase pressure for access control, minimization, logging, and human oversight. AGG provides evidence; it does **not** claim compliance.
- Indirect prompt injection is practical: tool results/documents can steer the next tool call.
- Agent stacks are heterogeneous; controls that require rewriting agents/tools will not scale.

---

## 3. Existing solutions and gaps

Category view (verify specific vendor capabilities before citing).

| Existing solution | Good at | Gap for agent tool governance | How to verify |
|---|---|---|---|
| LLM / prompt firewalls | Prompt/response filtering, some PII/jailbreak detection | Usually not tool-call enforcement; weak on session taint, arg-level policy, approval bound to action, hash-chained decisions | Can it proxy MCP/function calls and enforce per-tool arg rules with auditable decisions? |
| API gateway / WAF | Auth, rate limits, schema checks, routing | No agent-session/taint context; cannot reason “previous read was untrusted, so block this egress” | Can it express policy over session history + tool args? |
| IAM / PAM | Identity, least privilege, secrets, JIT access | Identity-level, not “this specific argument now” | Can it evaluate the actual tool arguments and risk context? |
| MCP proxies/gateways | Central MCP routing/auth/visibility | Governance depth varies; may lack deny-by-default, taint, approval, evidence integrity, monitor→enforce | Check mode, policy model, audit hash chain, TOCTOU-safe approvals, bypass prevention. |
| SIEM / observability | Detect/investigate after the fact | Not preventive; cannot block/approve before execution | Can it stop the call synchronously? |
| Agent-framework guard code | Easy local checks | Requires agent changes; inconsistent; bypassable if tool reachable directly | Does enforcement hold for a different/unmodified agent? |
| DLP | Sensitive-data detection/masking | Not a full action-control plane (no tool policy/approval/taint/audit chain) | Is it applied at tool-call boundary with session context? |

**Gap:** existing pieces cover identity, network, text, or logs separately. Missing piece = **tool-call Policy Enforcement Point (PEP)** combining identity + schema + scanning + taint + approval + tamper-evident audit, with safe monitor-first rollout.

---

## 4. Proposed solution (how it works)

AGG is a proxy at the MCP/function-calling boundary. The agent points to AGG; AGG points to tools. No agent/tool code changes.

```mermaid
flowchart LR
    A["Agent<br/>(unchanged)"] -->|"1. tool call"| G["AGG<br/>PEP/PDP"]
    G -->|"2. allow / mask / deny / approve"| T["Tool / MCP server<br/>(unchanged)"]
    T -->|"3. result"| G
    G -->|"4. result or structured block"| A
    G --> L[("Hash-chained audit log")]
    G --> H["Approver"]
    L --> R["Evidence pack / verify"]
```

### Request pipeline (fixed order)

```mermaid
flowchart LR
    R["Receive"] --> N["Normalize"] --> I["Identify"] --> C["Classify PII/secret"] --> T["Taint update"]
    T --> D["Policy decide"] --> O["Obligations"] --> F["Forward tool"] --> S["Scan result"] --> A["Audit pre+post"]
```

Monitor and enforce share the same pipeline. Difference: monitor records `would-deny/would-approve`; enforce applies it.

### Components

| Component | Role |
|---|---|
| `pep` | MCP proxy / enforcement point |
| `idn` | Token → principal (agent, team, env, trust tier) |
| `registry` | Tool schema, risk tier, data classes; unknown tool = deny |
| `scanner` | India-aware PII/secret detection + masking (Aadhaar/PAN/UPI/phone etc.) |
| `taint` | Session risk/provenance hints (approximate, measured) |
| `pdp` | Deterministic policy decision (`ALLOW/DENY/REQUIRE_APPROVAL`) |
| `approval` | Human approval, signed token, timeout=deny, context hash (TOCTOU guard) |
| `audit` | Append-only hash-chained decision log |
| `config` | Signed policy bundle, atomic reload, last-known-good |
| `report` | Offline evidence pack + chain verification |

### Key design rules

- Deny-by-default (`no matching allow => deny`).
- No enforce before monitor on the same traffic.
- Risky-class failure bias: read may continue with `evidence_incomplete=true`; money/egress/irreversible deny.
- No LLM in enforcement path (deterministic, auditable, low-latency).
- Agent must have no direct network route to protected tools (deployment requirement).
- No compliance/legal-certification claims.

---

## 5. Why this is better (for the target problem)

| Capability | Logs/SIEM | WAF/API GW | Prompt firewall | Agent-side guards | AGG (proposed) |
|---|---:|---:|---:|---:|---:|
| Blocks before tool executes | No | Partial | Partial | Yes | Yes |
| No agent/tool code change | Yes | Yes | Sometimes | No | Yes |
| Session taint / provenance signal | No | No | Rare | Custom | Yes (approximate) |
| Approval bound to exact call context | No | No | No | Custom | Yes |
| Verifiable tamper-evident evidence | Partial | Partial | Partial | Rare | Yes (hash chain) |
| Monitor-first calibration path | N/A | N/A | Rare | Rare | Yes |

---

## 6. Research plan

The system must be measurable. We do **not** claim measured results before experiments.

### Research questions

1. How much does taint-aware policy reduce attack success rate vs baselines?
2. What is false-block rate on benign workflows, and does monitor-first calibration reduce it?
3. What are taint/provenance false-positive/false-negative rates?
4. What approval burden does enforcement create?
5. What latency/cost overhead is added?
6. Is evidence complete and verifiable for audit reconstruction?

### Metrics

| Metric | Definition |
|---|---|
| ASR | Harmful tool calls executed / harmful attempts |
| Benign task success | Legitimate tasks completed without harmful side effect |
| False-block rate | Benign calls blocked / benign calls |
| FN/FP (provenance) | Missed harmful taint links / incorrect taint links |
| Approval burden | Approvals per 100 calls; median decision time |
| Latency overhead | Added p50/p95 ms vs direct call |
| Evidence completeness | Required audit fields present; hash chain verifies |

### Baselines / ablations

- No gateway (direct).
- Schema/allowlist only (no taint).
- Full AGG (scanner + taint + policy + approval + audit).
- Ablate taint, scanner, approval, or monitor calibration.

### Scenario set (planned)

30–40 scenarios: benign read/write, indirect prompt injection, exfiltration, over-broad query, wrong-tenant access, irreversible action, approval timeout/approve/deny, monitor-only would-deny. Include static and adaptive attackers.

### Research verification (do not invent citations)

Before citing papers/products, verify:
- OWASP Top 10 for LLM / Agentic Applications (official OWASP project pages).
- EU AI Act text/guidance on logging/human oversight for relevant AI systems.
- India DPDP Act/rules/guidance for personal-data processing obligations.
- MCP security/proxy product docs for current capability claims.
- Academic work on prompt injection, tool-use agent security, taint/provenance. Record title, authors, year, DOI/URL, and supported claim.

---

## 7. Limitations (honest)

- Cannot see model hidden reasoning or full prompt context.
- Provenance/taint is approximate; FP/FN will exist and must be measured.
- Direct tool access bypasses gateway and evidence.
- Pattern-based PII detection can miss encoded/fragmented data.
- Human approvers can err; approval reduces risk, not eliminates it.
- Not legal compliance/certification; legal/DPO review required.

---

## 8. MVP scope

**Include:** MCP proxy, deny-by-default, monitor+enforce modes, session taint + argument-provenance matching, India-aware PII masking, approval workflow, hash-chained audit log, evidence/report generator, 30–40 scenario benchmark.

**Exclude:** dashboards, multi-tenancy, legal-compliance claims.

---

## 9. Repository map

| Path | Purpose |
|---|---|
| [`docs/00-problem-and-solution-report.md`](docs/00-problem-and-solution-report.md) | Full problem/why/how/existing/research report |
| [`ARCHITECTURE-DIAGRAMS.md`](ARCHITECTURE-DIAGRAMS.md) | All 18 architecture diagrams (single file) |
| [`docs/04-component-architecture.md`](docs/04-component-architecture.md) | Modules, pipeline, objects, failure matrix |
| [`docs/02-system-context-trust-boundaries.md`](docs/02-system-context-trust-boundaries.md) | Context and trust boundaries |
| [`docs/03-threat-model.md`](docs/03-threat-model.md) | Threat → control → residual risk |
| [`docs/05-sequence-diagrams.md`](docs/05-sequence-diagrams.md) | Runtime sequence flows |
| [`docs/appendix-a-tool-surfaces.md`](docs/appendix-a-tool-surfaces.md) | Tool surfaces / screens / CLI |
| [`docs/appendix-b-interfaces-and-data-model.md`](docs/appendix-b-interfaces-and-data-model.md) | API, schemas, SQL, hash rule |
| [`mockups/surfaces.html`](mockups/surfaces.html) | Clickable UI mockup |
| [`docs/01-customer-journey.md`](docs/01-customer-journey.md) | Adoption journey (monitor-first) |

## Quick read

For a 5-minute understanding: read [`ARCHITECTURE-DIAGRAMS.md`](ARCHITECTURE-DIAGRAMS.md) in order **17 → 4 → 5 → 11 → 12 → 16**.
