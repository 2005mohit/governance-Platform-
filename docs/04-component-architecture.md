# Stage 4 — Component Architecture (the actual system design)

Deployment assumption: **single-tenant data plane inside the customer's environment**. No SaaS data plane in MVP. Optional vendor control plane for licensing and signed policy templates only — it never sits in the request path.

---

## 1. Process topology

```mermaid
flowchart TB
    subgraph EDGE["Agent host (unmodified)"]
        AG["Agent / MCP client"]
    end

    subgraph DP["AGG data plane — customer VPC, 2 pods active/standby"]
        direction TB
        PXY["pep: MCP proxy\n(stateless, N replicas)"]
        IDN["idn: identity resolver\n(JWKS cache)"]
        REG["registry: tool catalog\n(read-mostly)"]
        PDP["pdp: policy engine\n(pure function)"]
        TNT["taint: session state\n(stateful)"]
        SCN["scanner: PII/secret\n(CPU-bound)"]
        APR["approval: queue + tokens\n(stateful)"]
        AUD["audit: hash-chain writer\n(append-only)"]
        CFG["config: loader/validator\n(atomic swap)"]
    end

    subgraph CUST["Customer-managed"]
        IDP["IdP / OIDC"]
        KMS["KMS / signing keys"]
        LOG[("Append-only store\n(S3 Object Lock / WORM / append table)")]
        REDIS[("Session store\n(Redis / Postgres)")]
        TOOLS["Protected tools / MCP servers"]
        SIEM["SIEM"]
        APPROVER["Approver channel\n(chat / email / CLI)"]
    end

    AG -->|"MCP call"| PXY
    PXY --> IDN --> PDP
    PXY --> REG
    PXY --> SCN
    PXY --> TNT
    PDP --> APR
    PXY -->|"forward"| TOOLS
    TOOLS -->|"result"| PXY
    PXY --> AUD
    AUD --> LOG
    AUD --> SIEM
    TNT --> REDIS
    APR --> APPROVER
    CFG --> KMS
    IDN --> IDP
```

**Design principle:** the request path (`pep → idn → reg → scan → taint → pdp → forward`) is synchronous and dependency-light. Approval, audit export, and reporting are asynchronous. Nothing on the synchronous path calls an LLM or the internet.

---

## 2. Request pipeline (order is a security decision)

```mermaid
flowchart LR
    R["1 receive"] --> N["2 normalize\nagainst schema"]
    N --> I["3 identify\n+ authorize caller"]
    I --> C["4 classify args\n(PII/secret/injection)"]
    C --> T["5 taint update\n(session)"]
    T --> D["6 decide\n(pdp)"]
    D --> O["7 obligations\n(mask/approve/log)"]
    O --> F["8 forward"]
    F --> B["9 scan result\n+ taint"]
    B --> L["10 audit\n(pre+post)"]
```

Why this order:
- **Normalize before classify** — prevents scanner bypass via type confusion or duplicated keys.
- **Identify before classify** — no work (or cost) for unauthenticated callers.
- **Classify before decide** — the PDP needs findings, not raw guesses.
- **Decide before forward** — single choke point; no "check then call" race.
- **Audit pre and post** — an executed call and its result are separate evidence events.

---

## 3. Modules: purpose, interface, failure

| Module | Purpose | Input | Output | Interface | Failure mode |
|---|---|---|---|---|---|
| **pep** | Terminate agent connection, enforce final effect, forward to tool | MCP request/response | MCP response or structured error | MCP server (agent side) + MCP client (tool side) | Per tool risk class (see §7) |
| **idn** | Turn token into `Principal` | JWT/mTLS identity, session headers | `{agent_id, team, env, trust_tier, session_id}` | OIDC JWKS, local validation | Reject call |
| **registry** | Authoritative tool descriptors | Tool schema file/bundle | `ToolDescriptor{name, version, risk_tier, data_classes, egress, irreversible, schema}` | Versioned YAML/JSON, reload on change | Unknown tool ⇒ deny |
| **pdp** | Deterministic decision | `EvalContext` | `Decision{effect, reasons[], obligations[], policy_id, version, simulated}` | Pure function, no I/O | No allow match ⇒ deny |
| **scanner** | Detect PII/secrets/injection markers | Normalized args/result | `Finding[]`, redacted value, mask map | In-process detectors | Error on write/egress ⇒ deny; on read ⇒ configurable |
| **taint** | Session-level risk memory | Findings, tool data classes, result meta | Updated `SessionState{taints[], provenance_hints, risk_score}` | Key-value store, per-session | Store down ⇒ stateless rules + `evidence_incomplete=true` |
| **approval** | Human decision for risky calls | Pending decision + redacted context | `ApprovalToken{granted, approver, justification, expiry, sig}` | Async queue + webhook/chat/CLI | Timeout/no approver ⇒ deny |
| **audit** | Tamper-evident record | `AuditEvent` | Append + `hash`/`prev_hash` | Append-only write; offline verify | Write fails ⇒ deny for irreversible, else configurable |
| **config** | Safe policy/registry rollout | Signed bundle | Active snapshot | File watch / pull / push | Invalid ⇒ keep last-known-good |
| **report** | Build evidence pack | Log range | JSON/CSV/Markdown pack + chain verification | Offline CLI/job, read-only | No runtime impact |

---

## 4. Core objects (implementation-ready shape)

```mermaid
classDiagram
    class Principal {
      +string agent_id
      +string owner_team
      +string env
      +string trust_tier
      +string session_id
    }
    class ToolDescriptor {
      +string name
      +string version
      +enum risk_tier  read write_reversible write_irreversible money egress
      +string[] data_classes
      +bool egress
      +bool irreversible
      +json schema
    }
    class Decision {
      +enum effect  ALLOW DENY REQUIRE_APPROVAL
      +bool simulated
      +string[] reasons
      +string[] obligations
      +string policy_id
      +string policy_version
    }
    class AuditEvent {
      +string event_id
      +string session_id
      +string prev_hash
      +string hash
      +timestamp ts
      +string principal_id
      +string tool_name
      +string args_digest
      +string args_redacted
      +Decision decision
      +Finding[] findings
      +string approval_id
      +string result_digest
      +bool evidence_incomplete
    }
    class SessionState {
      +string session_id
      +string[] taints
      +map provenance_hints
      +int risk_score
      +timestamp updated_at
    }
    Principal --> Decision
    ToolDescriptor --> Decision
    Decision --> AuditEvent
    SessionState --> Decision
```

`args_digest` = keyed hash (HMAC with customer key) so values can be matched later without storing plaintext.

---

## 5. Policy evaluation contract

**EvalContext (all local):**

```json
{
  "principal": {"agent_id": "support-bot", "team": "support", "env": "prod", "trust_tier": "standard"},
  "tool": {"name": "payments.refund", "risk_tier": "money", "egress": false, "irreversible": true},
  "args": {"amount": 1200, "currency": "INR", "customer_ref": "hmac:9f..."},
  "findings": ["pan_in_args"],
  "taints": ["pii.pan", "untrusted.external"],
  "session_risk": 7,
  "mode": "enforce"
}
```

**Decision:**

```json
{
  "effect": "REQUIRE_APPROVAL",
  "simulated": false,
  "reasons": ["irreversible_tool", "tainted:pii.pan"],
  "obligations": ["mask:pan", "step_up_auth", "record_justification"],
  "policy_id": "fintech-payments",
  "policy_version": "1.3.0"
}
```

**Fixed precedence:** `DENY` > `REQUIRE_APPROVAL` > `ALLOW` > implicit `DENY`.

**DEFAULT_DENY rule:** if no rule matches `(principal, tool, args-predicate, taints)`, effect is `DENY` with reason `no_matching_allow`. This is not configurable in MVP.

---

## 6. Data flow: what is stored vs transient

| Item | Transient | Stored | Protection |
|---|---|---|---|
| Raw args | yes | no (default) | in-memory only |
| Args redacted summary | — | yes | PII masked, values HMAC'd |
| Raw tool result | yes | no | forwarded, not persisted |
| Result metadata (hash, size, data classes) | — | yes | hash only |
| Findings | — | yes | class + span offsets, no values |
| Session taint | — | yes (TTL) | session id pseudonymized |
| Approvals | — | yes | approver id, justification, timestamp |
| Policy bundles | — | yes | signed, versioned |

---

## 7. Failure matrix (summary; full treatment in Stage 9)

| Failure | read tool | write_reversible | money / irreversible | egress |
|---|---|---|---|---|
| PDP unavailable | configurable (default deny) | deny | deny | deny |
| Taint store unavailable | allow + `evidence_incomplete` | deny | deny | deny |
| Scanner error | allow + flag | deny | deny | deny |
| Audit write fails | allow + buffer | deny | deny | deny |
| Approval service down | n/a | deny | deny | deny |
| Policy invalid at load | keep last-known-good; if none, deny all | same | same | same |

The unifying rule: **uncertainty resolves toward denying the risky class, not toward denying everything.** That is how you get safety without turning the gateway into an outage.

---

## 8. Module → research-layer mapping

| Module | Ablation in Stage 10 | Metric affected |
|---|---|---|
| taint+provenance | on/off | ASR, false-block, false-negative |
| scanner (PII) | on/off, per-pattern | exfil detection, benign utility |
| approval | tiered vs all-write | approval burden, latency |
| policy strictness | deny-all-unknown vs generated | false-block, utility |
| audit | on/off | evidence completeness |
| mode | monitor vs enforce | measured vs actual ASR |

This mapping is what makes the paper's ablations mechanically possible rather than hand-wavy.

---

## 9. What is intentionally absent

- No LLM judge in the decision path (latency, nondeterminism, new attack surface).
- No UI/dashboard in MVP (reports + exports only).
- No shared multi-tenant data plane.
- No auto-learned enforce rules without human sign-off.
