# Appendix A — Tool Surfaces & Screens

What the operator actually touches. Interactive mockup: [`../mockups/surfaces.html`](../mockups/surfaces.html) (open in a browser).

MVP rule: **no analytics dashboard.** Five surfaces only — approvals, one approval detail, session trace, evidence export, config/CLI.

---

## 1. Surface inventory

| # | Surface | User | When | Tech | In MVP |
|---|---|---|---|---|---|
| S1 | Approval queue | Approver | Enforce mode, pending decisions | Web page (single route) | Yes |
| S2 | Approval detail | Approver | Acting on one request | Web page | Yes |
| S3 | Session trace | Security engineer | Investigating, tuning | Web page (read-only) | Yes |
| S4 | Evidence pack export | Compliance | Audit, DPDP review | CLI/job → files | Yes |
| S5 | Config files + CLI | Platform engineer | Install, operate, rollout | YAML + CLI | Yes |
| — | Dashboards, charts, policy editor | — | — | — | No |
| — | Chat approval card | Approver | Fast path | Webhook adapter | Yes (thin) |

---

## 2. S1 — Approval queue

Columns: `age`, `agent`, `tool`, `risk tier`, `taint`, `why`, `rota`, `action`.

Header strip: open count, oldest age vs SLA, approved-today, timed-out count, approval rate per 100 calls.

Rules:
- Sorted by risk tier desc, then age.
- **Monitor mode: buttons disabled**, rows labelled `would-approve` / `would-deny`.
- Empty state: "No decisions need a human. 1,412 calls auto-decided today → view trace."
- Every row links to S3 for the originating session.

```
┌ AGE     AGENT          TOOL                 RISK    TAINT               WHY                          APPROVER          ┐
│ 4m12s   support-bot    payments.refund      MONEY   pii.pan             irreversible + tainted       payments-oncall   │
│ 1m40s   docs-copilot   drive.share_external EGRESS  untrusted.external  egress + untrusted_source    security-oncall   │
│ 22s     crm-assistant  crm.bulk_export      WRITE   none                row_limit_exceeded 12400>500 data-owner        │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. S2 — Approval detail

Two columns. Left = request facts. Right = evidence. Bottom = decision.

**Approver sees:** tool, risk tier, masked args, policy id + rule id, taint chain (last 3 events), provenance confidence, why it wasn't auto-allowed, justification box, step-up auth, expiry.

**Approver never sees:** raw PII, full tool result bodies, model prompt, other tenants, the agent's hidden reasoning.

```
┌ REQUEST ────────────────────────────┐ ┌ EVIDENCE ─────────────────────────────┐
│ tool      payments.refund  [MONEY]  │ │ taint chain                           │
│ agent     support-bot · support     │ │  t-3 tickets.get   → pii.pan          │
│ session   ses_7c21a9                │ │  t-2 kb.search     → untrusted.external│
│ args      amount 1200 INR           │ │  t-1 payments.refund → require approval│
│           card XXXX-4417 (masked)   │ │                                       │
│ policy    fintech-payments R-114    │ │ provenance confidence  ██████░░ 64%   │
│ decided   irreversible + taint      │ │ (heuristic, not proof)                │
└─────────────────────────────────────┘ └───────────────────────────────────────┘
┌ DECISION ───────────────────────────────────────────────────────────────────────┐
│ justification [ required, stored in audit ]                                     │
│ [ Approve & execute ]  [ Deny ]  [ Escalate ]        expires 10m · timeout=deny  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Chat approval card (same data, 6 fields)

```
AGG approval · payments.refund [MONEY]
support-bot wants to refund ₹1,200 · payment hmac:9f3a
why: irreversible + PAN seen in session
policy: fintech-payments R-114
[Approve] [Deny] [Open detail]      expires 10m
```

---

## 4. S3 — Session trace

Header: agent, call count, would-deny count, taint count, p95 latency, chain verification status.

Table: `#`, `time`, `tool`, `effect`, `reasons`, `obligations`, `hash prefix`.

Below: expandable raw record (the exact JSONL that gets exported) and `prev_hash → hash` link.

Effect vocabulary is fixed: `ALLOW | DENY | REQUIRE_APPROVAL | WOULD_DENY | WOULD_APPROVE | ERROR`.

---

## 5. S4 — Evidence pack

Inputs: period, agents, format, payload mode (redacted default), retention reference.

Output files:

| File | Answers |
|---|---|
| `decisions.jsonl` | What each agent did and why |
| `approvals.csv` | Who approved what, when, with what justification |
| `access_map.md` | What each agent can reach |
| `pii_events.csv` | Where personal data appeared / was masked |
| `limitations.md` | What the evidence cannot show |
| `verify.sh` | Recompute hash chain without AGG |
| `summary.md` | Counts, coverage, completeness score |

Completeness is shown **per field**, not as one number, because one number hides the weak field (provenance).

---

## 6. S5 — Config + CLI

Three files, git-versioned: `gateway.yaml` (runtime + failure policy), `tools.yaml` (registry), `policy.yaml` (rules).

| Command | Does | Output |
|---|---|---|
| `agg init` | Scaffold config, keys, log sink | files |
| `agg connect` | Register agent + tools, health-check upstream | inventory |
| `agg policy lint` | Schema, deny-by-default, conflicts, dead rules | exit code + findings |
| `agg policy diff` | What changes between versions | human diff |
| `agg run` | Start proxy | logs, metrics |
| `agg trace --session` | Print one session | JSONL |
| `agg report` | Build evidence pack | files + verify.sh |
| `agg verify` | Recompute chain | pass/fail + first break |

**Policy lint is the safety rail.** An empty match set or a rule that allows everything must fail CI, not production.

```yaml
# gateway.yaml
mode: monitor            # monitor | enforce
listen: 0.0.0.0:8443
fail_policy: {read: allow_and_flag, write_reversible: deny, money: deny, egress: deny}
audit: {sink: "s3://acme-agg-log", hash: sha256-chain, payload: redacted}
```

```yaml
# policy.yaml
default: deny
rules:
  - {id: R-001, allow: [tickets.get, crm.get, kb.search], when: {agent_team: support}}
  - {id: R-114, effect: require_approval, tool: payments.refund,
     approver: payments-oncall, obligations: [mask:pan, step_up_auth]}
  - {id: R-201, deny: [email.send], when: {taint: untrusted.external}}
```

---

## 7. The block message returned to the agent

This is a surface too — it shapes whether the agent recovers gracefully or loops.

```json
{
  "error": {
    "code": "POLICY_DENIED",
    "reason": "tainted_egress",
    "policy_id": "fintech-payments",
    "rule_id": "R-201",
    "retryable": false,
    "suggested_action": "request_human_approval",
    "approval_endpoint": "/v1/approvals/req_01J8F3K2"
  }
}
```

Design intent: enough for a well-behaved agent to stop or ask, not enough to help an attacker probe rule boundaries. `rule_id` is deliberately coarse.
