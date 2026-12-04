# Stage 2 — System Context & Trust Boundaries

**Design assumption used here:** single-tenant data plane inside the customer's environment; optional vendor control plane for policy/report sync only. If you choose fully self-hosted, delete CP-01..CP-04 below — the rest of the design is unchanged.

---

## 1. What crosses the tool-call boundary

A modern agent talks to tools through one of two shapes. We sit at the exact point where the agent hands us arguments and waits for a result.

```mermaid
flowchart LR
    subgraph A["Agent runtime (unmodified)"]
        M["Model + orchestrator"]
        AD["Agent's MCP client / function-call caller"]
    end
    M --> AD
    AD -->|"1. tool call: name + arguments + session id"| GW
    GW["AGG data plane"]
    GW -->|"2. allowed call, possibly masked"| T["Existing internal tool / MCP server"]
    T -->|"3. result"| GW
    GW -->|"4. result, possibly masked"| AD
    AD --> M
```

We change **only the endpoint the agent points at**. No SDK in the model, no wrapper around the tool. That is the whole integration trick.

---

## 2. System context

```mermaid
flowchart TB
    subgraph EXT["External / untrusted"]
        ATT["Malicious or manipulated content<br/>(web pages, tickets, docs, emails)"]
        AG["AI agent<br/>(built by customer or vendor)"]
    end

    subgraph CUST["Customer environment (trust authority)"]
        IDP["Identity provider / OIDC<br/>(humans + agent service identities)"]
        REG["Tool registry<br/>(tool names, schemas, risk tags)"]
        TOOLS["Internal tools / MCP servers<br/>(CRM, payments, EHR, search, code, email...)"]
        DATA[(Customer data stores)]
        GW["AGG DATA PLANE<br/>single tenant, in-VPC"]
        LOG[(Append-only decision log<br/>customer-controlled storage)]
        APPROVER["Approver workstation<br/>(browser or chat)"]
        SIEM["Existing SIEM / log export"]
        ADMIN["Platform / security engineer"]
        REPORT["Report generator + evidence pack"]
    end

    subgraph VENDOR["Vendor / operator (optional)"]
        CP["Control plane<br/>policy templates, license, telemetry"]
    end

    ATT -->|"indirect prompt injection"| AG
    AG -->|"MCP / function call"| GW
    GW -->|"look up identity, policy, schema"| IDP
    GW --> REG
    GW -->|"allow / deny / mask"| TOOLS
    TOOLS --> DATA
    TOOLS -->|"result"| GW
    GW -->|"decision + redacted payload metadata"| LOG
    GW -->|"async alert"| SIEM
    GW <-->|"approval request / decision"| APPROVER
    ADMIN --> REG
    ADMIN --> GW
    LOG --> REPORT
    REPORT --> CP
    CP -->|"signed templates (optional)"| GW
```

### Context elements

| ID | Element | Owner | Trusted for what | **Not** trusted for what |
|---|---|---|---|---|
| AG | AI agent | Product team | Sending well-formed tool calls | Intent, safety, or truthful text in arguments |
| ATT | External content | Nobody | Nothing | Must be treated as hostile input; can steer the agent |
| GW | AGG data plane | Customer ops | Enforcing the loaded policy faithfully | Knowing the model's hidden context or true user intent |
| REG | Tool registry | Platform team | Authoritative tool names, schemas, data-class tags | Runtime argument values |
| IDP | Identity provider | Security | Human/agent identity, group membership | What a tool call actually does |
| TOOLS | Internal tools | Tool owners | Returning results | Resisting indirect prompt injection themselves |
| LOG | Decision log | Customer | Tamper-evident record **after** hash chain verified | Completeness if calls bypass the gateway |
| APPROVER | Human approver | Business | Contextual judgement | Unbounded authority; must be scoped by policy |
| CP | Vendor control plane | Vendor | Distributing templates and reports | Holding customer payloads in MVP |

---

## 3. Trust boundaries (numbered)

```mermaid
flowchart TB
    A["Agent runtime<br/>UNTRUSTED intent"] ---|"TB-1<br/>MCP / function-call API"| B["AGG data plane<br/>TRUSTED enforcement point"]
    B ---|"TB-2<br/>policy distribution"| C["Policy store<br/>signed, customer-controlled"]
    B ---|"TB-3<br/>connector"| D["Tool / MCP server<br/>SEMI-TRUSTED<br/>(may be compromised)"]
    B ---|"TB-4<br/>approval channel"| E["Human approver<br/>TRUSTED identity,<br/>fallible judgement"]
    B ---|"TB-5<br/>append-only sink"| F["Audit log + report generator"]
    B ---|"TB-6<br/>optional sync"| G["Vendor control plane<br/>LOW TRUST"]
    ID["Identity provider"] ---|"TB-7"| B
```

| # | Boundary | Crossing data | What must be assumed hostile / controlled |
|---|---|---|---|
| **TB-1** | Agent → gateway | Tool name, arguments, session/turn id, caller identity | Arguments may contain injected instructions, PII, secrets, over-wide parameters. Agent can be tricked. |
| **TB-2** | Policy source → gateway | Policy bundles, risk tiers, allow/deny rules | Unsigned or stale policy = fail-closed or last-known-good (Stage 9). Policy edits need two-person review for enforce changes. |
| **TB-3** | Gateway → tool / MCP server | Sanitized arguments, tool credentials | Tool may be malicious, over-privileged, or return hostile text carrying a second-stage injection. Tool credentials must be scoped per tool, never shared with the agent. |
| **TB-4** | Gateway ↔ approver | Request context, redacted payload, decision | Approver can be phished, rushed, or coerced. Require step-up auth for irreversible actions; record who approved and what they saw. |
| **TB-5** | Gateway → log | Decision record, hashes | Log must be append-only, verified independently. If the gateway and log share an admin, chain is weaker — document this. |
| **TB-6** | Gateway ↔ vendor CP | Policy templates, license, aggregate telemetry | Never send raw payloads or unredacted PII. CP cannot be the enforcement authority at runtime. |
| **TB-7** | IdP → gateway | Tokens, group claims | Token validation must be local and strict; never trust a self-declared agent role from the call. |

### Why "semi-trusted tool" matters

Most designs treat the tool as the safe endpoint. Here the tool result is an attack surface: a document fetched by a "read file" tool can contain instructions that steer the next tool call (indirect prompt injection). The gateway sees the *next* call and can taint it, but cannot prove the model read the malicious text. That is the provenance uncertainty designed in Stage 6.

---

## 4. Required placement in the network

```mermaid
flowchart LR
    U["User / system request"] --> AG["Agent"]
    AG -->|"MCP endpoint re-pointed to AGG"| GW["AGG"]
    GW -->|"only egress path to protected tools"| T["Protected tools"]
    AG -.->|"Direct network path MUST be blocked"| T
```

**Hard deployment requirement:** the agent's network identity must not be able to reach protected tools directly. Otherwise the gateway is advisory and the evidence incomplete. This is a network-policy task, not an AGG feature — call it out in the install checklist.

---

## 5. Data classification of what AGG handles

| Data | Seen by AGG? | Stored in MVP? | Default treatment |
|---|---|---|---|
| Tool name + argument keys | Yes | Yes (metadata) | Indexed for policy and evidence |
| Argument values | Yes, at TB-1 | Only if needed for evidence; redacted by default | Mask PII before store/tool/approver |
| Tool result | Yes, at TB-3 | No by default; metadata + risk signals only | Scan for taint and PII, then forward (masked in enforce if configured) |
| Model prompt / system message | **No** | No | State this limitation in every report |
| Hidden model context | **No** | No | Provenance is approximate, not proof |
| Human approver identity + justification | Yes | Yes | Audit record |
| Policy files | Yes | Yes (versioned) | Signed hashes |
| Raw file contents / images | Not by default | No | Only metadata; document blind spot |

---

## 6. What this design does not solve

- Prompt injection that stays inside the model and never produces a tool call — invisible to us.
- A tool the agent can reach by another route — bypasses our evidence.
- Malicious tool results that are never used in a subsequent call — no taint signal, no block.
- Data the customer never tagged in the registry — PII detection is pattern-based and approximate.

These are not caveats for the paper's appendix; they are input to its measured false-negative rate.

---

*Next: Stage 3 (threat model) or Stage 4 (component architecture) — your call.*
