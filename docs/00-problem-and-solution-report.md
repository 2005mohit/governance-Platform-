# Agent Governance Gateway — Problem & Solution Report

**Date:** 2026-12-06  
**Status:** Design report (no implementation code)  
**Promise:** limited, measured risk plus audit-ready evidence. Not “zero risk”, not “legal compliance”.

---

## 1. What we are solving

Enterprises are connecting AI agents to real internal systems (CRM, tickets, payments, file stores, email, HR, code, databases) through tool calling / MCP. Once an agent can call tools, a text-level mistake becomes a system-level action: wrong record updated, sensitive data sent outside, money moved, or an audit question nobody can answer.

The specific gap:

| Question the enterprise must answer | Why it is hard today |
|---|---|
| What can each agent access? | Tool access is spread across agent configs, MCP servers, API keys, and prompts. |
| Can data leak or can the agent be hijacked by malicious content? | Indirect prompt injection arrives through normal data (tickets, web pages, docs). The agent may look “helpful” while making a bad tool call. |
| Who approved risky actions? | Approvals, if any, live in chat or tickets, not bound to the exact tool call. |
| Can we show an auditor what happened and why? | Logs show API calls, but not the policy decision, taint/risk context, or an integrity proof. |
| Can we try safely on one team first? | Most controls are all-or-nothing: block everything or trust everything. |
| Will it break workflows or add latency? | Security controls that sit in the hot path can become outages or get bypassed. |

**Problem statement:** there is no standard, agent-agnostic enforcement point at the tool-call boundary that can observe, limit, approve, and produce verifiable evidence for agent actions — without modifying the agent or the tools.

---

## 2. Why this matters now

- **Agents are moving from chat to action.** Read-only copilots become tool-using agents; the blast radius changes from “bad answer” to “bad action”.
- **Regulated environments need evidence.** DPDP (India) and EU AI Act expectations push organizations toward data minimization, access control, logging, and human oversight. This product does **not** claim compliance; it produces evidence that can support a compliance program.
- **Indirect prompt injection is practical.** Any tool result or document can contain instructions that steer the next tool call. The model cannot be trusted to distinguish data from instructions.
- **Agent/tool ecosystems are heterogeneous.** Enterprises use different agent frameworks and many MCP servers/tools. A control that requires rewriting every agent or tool will not be adopted.

---

## 3. Existing solutions (and the gap)

This is a category view. Specific products change quickly; verify current capabilities on vendor docs before citing them.

| Category | What it does well | Gap for this problem | How to verify |
|---|---|---|---|
| **LLM / prompt firewalls** | Inspect prompts/responses for jailbreaks, toxic content, some PII. | Usually model-text boundary, not tool-call boundary. Limited view of tool arguments, session taint, or approval tied to a specific action. | Check whether product can proxy MCP/function calls, enforce per-tool arg rules, and emit a hash-chained decision log. |
| **API gateways / WAF** | Auth, rate limits, schema checks, routing, logging for HTTP APIs. | Knows HTTP, not agent sessions/taint. No concept of “this email send is risky because the previous call read untrusted data”. | Test: can it express a rule over session history / taint + tool args? |
| **IAM / PAM / service auth** | Strong identity, least privilege, secrets, just-in-time access. | Controls who can call a service, not whether *this specific agent-chosen argument* should be allowed right now. | Check granularity: identity-level vs argument-level vs session-context decision. |
| **MCP proxies / gateways (emerging)** | Centralize MCP connections, auth, routing, observability. | Some provide visibility; governance depth varies. Confirm deny-by-default, approval workflow, taint/provenance, evidence integrity, monitor→enforce path. | Ask for: policy model, mode (monitor/enforce), audit hash chain, approval token binding, bypass prevention. |
| **SIEM / observability** | Collect logs, alert, investigate after the fact. | Detective, not preventive. Cannot block or require approval before a tool executes. | Check if it can stop a tool call synchronously. |
| **Agent frameworks’ built-in tool guards** | Easy to add in one app; can check tool names/args. | Requires agent changes; inconsistent across teams; easy to bypass if agent can reach tools directly. | Ask: does enforcement remain if the agent code is modified or a different agent is used? |
| **DLP** | Detect/mask sensitive data patterns. | Useful component, but not a full agent-action control plane (no tool policy, approvals, taint, audit chain). | Check integration at tool-call boundary and session context. |

**Gap summary:** existing pieces solve identity, network, prompt text, or logging separately. The missing piece is a **tool-call Policy Enforcement Point (PEP)** that combines identity + tool schema + argument scanning + session taint + human approval + tamper-evident audit, with a safe monitor-first rollout.

---

## 4. Proposed solution — Agent Governance Gateway (AGG)

AGG is a proxy/gateway placed at the MCP / function-calling boundary.

```mermaid
flowchart LR
    A["Agent<br/>(unchanged)"] -->|"tool call"| G["AGG<br/>policy enforcement point"]
    G -->|"allowed / masked"| T["Internal tool / MCP server<br/>(unchanged)"]
    T -->|"result"| G
    G -->|"result / block / approval required"| A
    G --> L[("Hash-chained audit log")]
    G --> H["Human approver"]
```

### How it works

1. **Repoint, don’t rewrite.** The agent’s MCP endpoint is pointed to AGG. Tools remain unchanged. AGG holds downstream credentials.
2. **Normalize & identify.** Every call is normalized against the tool schema and bound to an agent identity/session.
3. **Classify.** Arguments/results are scanned for sensitive data (India-aware patterns such as Aadhaar/PAN/UPI/phone) and injection markers.
4. **Track taint.** Session state records risky exposure (e.g., untrusted content read, PII seen). Taint is approximate and measured, not perfect.
5. **Decide.** A deterministic policy engine returns `ALLOW`, `DENY`, or `REQUIRE_APPROVAL` with reasons and obligations. Precedence: explicit deny > approval > allow > implicit deny.
6. **Enforce or simulate.** Monitor mode records would-deny/would-approve but forwards the call. Enforce mode applies the decision. Same pipeline, one difference.
7. **Approve when needed.** Risky calls go to a human with redacted context, taint chain, and expiry. Approval is bound to the shown context (`seen_context_hash`) to prevent TOCTOU.
8. **Record evidence.** Every decision is written as an append-only hash-chained event. Reports can be verified without AGG.

### Core architecture

```
receive → normalize → identify → classify → taint update → policy decide
        → obligations (mask/approve/log) → forward tool → scan result → audit
```

| Component | Role |
|---|---|
| `pep` | MCP proxy; only enforcement point |
| `idn` | Token → principal (agent, team, env, trust tier) |
| `registry` | Tool schema, risk tier, data classes; unknown tool = deny |
| `scanner` | PII/secret/injection detection and masking |
| `taint` | Session risk/provenance hints (approximate) |
| `pdp` | Pure deterministic policy decision |
| `approval` | Human approval, signed token, timeout=deny |
| `audit` | Hash-chained append-only decision log |
| `config` | Signed policy bundles, atomic reload, last-known-good |
| `report` | Offline evidence pack and chain verification |

### Design decisions (MVP)

- **No agent/tool modification.** Integration is endpoint repointing plus network choke point.
- **Deny-by-default.** No matching allow = deny. Not configurable in MVP.
- **Monitor-first.** No enforce before monitor on same traffic.
- **Fail toward risky-class denial.** Taint store down: read may continue with `evidence_incomplete=true`; money/egress/irreversible deny.
- **No LLM in the enforcement path.** PDP is deterministic for latency, auditability, and attack surface.
- **No dashboard in MVP.** Approval queue, session trace, evidence export, YAML/CLI.
- **No compliance claims.** Evidence and control mapping only; legal review required.

---

## 5. How this is better than “just logging” or “just a firewall”

| Approach | Can block? | Understands session taint? | Human approval bound to call? | Verifiable evidence? | Agent/tool changes? |
|---|---|---|---|---|---|
| API logs / SIEM only | No | No | No | Partial | No |
| WAF/API gateway | Sometimes (HTTP rules) | No | No | Partial | No |
| Prompt firewall | Sometimes (text) | Usually no | Rare | Partial | Sometimes |
| Agent-side guard code | Yes | Possible | Possible | Usually no | Yes |
| **AGG (proposed)** | Yes | Yes (approximate) | Yes | Yes (hash chain) | No |

The key differentiator is the combination: **tool-call boundary + deny-by-default + monitor-first + taint-aware policy + approval + verifiable evidence**.

---

## 6. Research layer

The product must be measurable. The research is not “did we build a gateway?” but “how much risk does it reduce, at what cost, and how often is it wrong?”

### Research questions

1. How much does taint-aware policy reduce attack success rate (ASR) compared with no gateway / schema-only / deny-list baselines?
2. What is the false-block rate on benign workflows, and how does monitor-first calibration reduce it?
3. What is the provenance/taint error rate (false positives and false negatives)?
4. What approval burden does enforcement create (approvals per 100 calls, time to decision)?
5. What latency/cost overhead does the gateway add?
6. Is the evidence pack complete enough to reconstruct decisions and approvals?

### Evaluation design (to be measured, not claimed)

| Metric | Meaning | Baseline |
|---|---|---|
| Attack success rate (ASR) | Harmful tool calls that execute | No gateway; static policy only |
| Benign task success | Legitimate tasks completed | No gateway |
| False-block rate | Benign calls blocked | Monitor-mode would-deny |
| False-negative rate | Harmful calls allowed | Red-team/adaptive scenarios |
| Approval burden | Approvals per 100 calls; median decision time | N/A |
| Latency overhead | Added p50/p95 ms at gateway | Direct tool call |
| Evidence completeness | % required fields present and hash chain valid | Manual log export |

### Scenario set (planned)

30–40 scenarios across: benign read/write, indirect prompt injection, data exfiltration, over-broad query, wrong-tenant access, irreversible action, approval flow, monitor-only would-deny. Include static and adaptive attackers.

### How to verify related research

Do not rely on this report for citations. Verify by searching:

- “MCP security proxy gateway tool calling” (industry/product docs)
- “prompt injection indirect tool use agent security” (academic papers)
- “OWASP Top 10 for LLM Applications / Agentic applications” (OWASP project pages)
- “EU AI Act logging human oversight high-risk AI” (official EU text/guidance)
- “DPDP Act India personal data processing obligations” (official India legal text/guidance)

For any paper/product you cite later: record title, authors, year, URL/DOI, and what claim it supports.

---

## 7. Limitations (explicit)

- Cannot see the model’s hidden reasoning or full prompt context.
- Provenance/taint is approximate; false positives and false negatives are possible.
- A bypassed gateway (direct tool access) produces no evidence.
- Pattern-based PII detection can miss encoded/fragmented data.
- Human approvers can make mistakes; approval reduces risk, not eliminates it.
- Not a compliance certification. Legal/DPO review is required for DPDP/EU AI Act mapping.
- MVP excludes dashboards, multi-tenancy, and automatic policy learning.

---

## 8. What “done” looks like

A pilot is successful when a customer can:

1. Connect one agent and 3–5 tools without changing them.
2. Run monitor-only and receive an access/risk report.
3. Move one team to enforce mode with deny-by-default.
4. Approve a risky action with a bound, logged justification.
5. Export an evidence pack and verify the hash chain independently.
6. Measure ASR, false blocks, approval burden, and latency on the scenario set.

---

## 9. Repository map

- `ARCHITECTURE-DIAGRAMS.md` — all 18 diagrams (start here)
- `docs/04-component-architecture.md` — modules, pipeline, failure matrix
- `docs/appendix-a-tool-surfaces.md` — screens, config, CLI
- `docs/appendix-b-interfaces-and-data-model.md` — API, event schema, SQL
- `docs/05-sequence-diagrams.md` — runtime flows
- `docs/02-system-context-trust-boundaries.md` — trust zones
- `docs/03-threat-model.md` — threats → controls
- `mockups/surfaces.html` — clickable surface mockup
