# Appendix B — Interfaces & Data Model

Wire-level contracts. Everything below is MVP.

---

## 1. Interfaces

| Interface | Direction | Protocol | Auth | Purpose |
|---|---|---|---|---|
| `I1` agent ingress | agent → AGG | MCP over stdio/SSE/HTTP, or HTTP function-call | mTLS or agent JWT | Tool calls in |
| `I2` tool egress | AGG → tool | same protocol as tool | per-tool credentials held by AGG | Calls out |
| `I3` approval | AGG → approver → AGG | HTTPS + webhook/chat | approver OIDC + step-up | Human decision |
| `I4` audit sink | AGG → store | append-only write | scoped write-only credential | Evidence |
| `I5` config | admin → AGG | signed bundle / file drop | signing key | Policy rollout |
| `I6` control API | operator → AGG | HTTPS JSON | admin OIDC, localhost default | Queue, trace, health |
| `I7` report | CLI → log store | read-only | separate read credential | Evidence pack |

No interface calls the public internet. No interface sends raw payloads to the vendor.

---

## 2. Control API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/healthz` | liveness; `ready` only when policy+registry loaded |
| `GET` | `/metrics` | Prometheus-style counters/histograms |
| `GET` | `/v1/approvals?state=open` | queue |
| `GET` | `/v1/approvals/{id}` | detail (redacted view) |
| `POST` | `/v1/approvals/{id}/decision` | approve/deny + justification |
| `GET` | `/v1/sessions/{id}` | trace |
| `GET` | `/v1/policy` | active policy id/version/hash |
| `POST` | `/v1/policy/validate` | lint without activating |
| `POST` | `/v1/verify` | recompute chain over a range |

### Approval decision

```json
POST /v1/approvals/req_01J8F3K2/decision
{
  "decision": "approve",
  "approver": "oncall@acme",
  "justification": "verified duplicate charge in PSP dashboard",
  "step_up_token": "totp:...",
  "seen_context_hash": "sha256:8c1e..."
}
```

`seen_context_hash` binds the approval to exactly the context the approver was shown. If args change between display and execution (TOCTOU), the hash mismatches and the approval is void.

Response:

```json
{
  "status": "executed",
  "approval_id": "apr_9f21",
  "event_id": "evt_01J8F3M1",
  "executed_at": "2026-12-04T10:04:02.881Z"
}
```

---

## 3. Decision & event schemas

### Decision (returned by PDP)

```json
{
  "effect": "REQUIRE_APPROVAL",
  "simulated": false,
  "reasons": ["irreversible_tool", "tainted:pii.pan"],
  "obligations": ["mask:pan", "step_up_auth", "record_justification"],
  "policy_id": "fintech-payments",
  "policy_version": "1.3.0",
  "rule_ids": ["R-114"]
}
```

### Audit event (one per decision, pre-call and post-call)

```json
{
  "event_id": "evt_01J8F3K9",
  "seq": 5,
  "ts": "2026-12-04T10:02:22.114Z",
  "kind": "decision",
  "session_id": "ses_7c21a9",
  "principal": {"agent_id": "support-bot", "team": "support", "env": "prod"},
  "tool": {"name": "email.send", "risk_tier": "egress", "version": "2"},
  "args_digest": "hmac-sha256:71be…",
  "args_redacted": {"to": "x@example.com", "body_len": 812},
  "decision": {
    "effect": "DENY", "simulated": true,
    "reasons": ["egress", "tainted:untrusted.external"],
    "policy_id": "fintech-payments", "policy_version": "1.3.0", "rule_ids": ["R-201"]
  },
  "findings": [{"class": "pii.phone", "span": [44, 54], "detector": "phone_in"}],
  "taints_before": ["untrusted.external"],
  "taints_after": ["untrusted.external", "pii.phone"],
  "approval_id": null,
  "evidence_incomplete": false,
  "prev_hash": "sha256:d8f2…",
  "hash": "sha256:e3aa…"
}
```

### Canonical hash rule

```
hash = sha256( prev_hash_hex + "\n" + canonical_json(event_without_hash) )
```

- `canonical_json`: sorted keys, no whitespace, UTF-8, numbers as strings where precision matters.
- `seq` is monotonic per stream; gaps are themselves evidence of deletion.
- `verify.sh` needs only the file and the hash algorithm — no AGG.

---

## 4. Storage schema (Postgres; SQLite subset for pilot)

```sql
CREATE TABLE policy_versions (
  id            TEXT PRIMARY KEY,
  version       TEXT NOT NULL,
  bundle_hash   TEXT NOT NULL,
  activated_at  TIMESTAMPTZ NOT NULL,
  activated_by  TEXT NOT NULL,
  signature_ok  BOOLEAN NOT NULL
);

CREATE TABLE sessions (
  id            TEXT PRIMARY KEY,
  agent_id      TEXT NOT NULL,
  team          TEXT NOT NULL,
  env           TEXT NOT NULL,
  started_at    TIMESTAMPTZ NOT NULL,
  risk_score    INT NOT NULL DEFAULT 0,
  taints        JSONB NOT NULL DEFAULT '[]'
);

CREATE TABLE decisions (
  event_id      TEXT PRIMARY KEY,
  seq           BIGINT NOT NULL,
  ts            TIMESTAMPTZ NOT NULL,
  session_id    TEXT NOT NULL REFERENCES sessions(id),
  agent_id      TEXT NOT NULL,
  tool_name     TEXT NOT NULL,
  risk_tier     TEXT NOT NULL,
  effect        TEXT NOT NULL,           -- ALLOW|DENY|REQUIRE_APPROVAL
  simulated     BOOLEAN NOT NULL,
  reasons       JSONB NOT NULL,
  obligations   JSONB NOT NULL,
  policy_id     TEXT NOT NULL,
  policy_version TEXT NOT NULL,
  args_digest   TEXT NOT NULL,
  args_redacted JSONB,
  findings      JSONB,
  approval_id   TEXT,
  incomplete    BOOLEAN NOT NULL DEFAULT false,
  prev_hash     TEXT NOT NULL,
  hash          TEXT NOT NULL
);
CREATE INDEX ON decisions (session_id, seq);
CREATE INDEX ON decisions (ts);
CREATE INDEX ON decisions (effect, simulated);

CREATE TABLE approvals (
  id             TEXT PRIMARY KEY,
  decision_id    TEXT NOT NULL REFERENCES decisions(event_id),
  state          TEXT NOT NULL,          -- pending|approved|denied|expired
  approver       TEXT,
  justification  TEXT,
  context_hash   TEXT NOT NULL,
  requested_at   TIMESTAMPTZ NOT NULL,
  decided_at     TIMESTAMPTZ,
  expires_at     TIMESTAMPTZ NOT NULL
);

CREATE TABLE chain_heads (
  stream        TEXT PRIMARY KEY,
  seq           BIGINT NOT NULL,
  hash          TEXT NOT NULL,
  updated_at    TIMESTAMPTZ NOT NULL
);
```

Append-only enforcement: `REVOKE UPDATE, DELETE ON decisions, approvals FROM agg_app;` plus a trigger rejecting updates. In object storage, use object-lock/WORM.

---

## 5. Error codes (agent-facing)

| Code | Meaning | Retryable | Agent guidance |
|---|---|---|---|
| `POLICY_DENIED` | Rule denies | no | stop or request approval |
| `APPROVAL_REQUIRED` | Pending human | no (until decided) | poll approval endpoint |
| `APPROVAL_TIMEOUT` | Expired | no | escalate |
| `UNKNOWN_TOOL` | Not in registry | no | report to platform |
| `INVALID_ARGS` | Schema violation | yes, fix args | correct arguments |
| `GATEWAY_DEGRADED` | Fail policy applied | maybe | backoff |
| `RATE_LIMITED` | Too many calls | yes | backoff |

Deliberately absent: which exact pattern matched, which threshold was crossed, or how to evade. Error granularity is an attack-surface decision.

---

## 6. Minimal deployment shape

```mermaid
flowchart LR
    subgraph HOST["1 VM or 1 k8s namespace"]
        AGG["agg (2 replicas)"]
        PG[("Postgres/SQLite")]
        Q[("Queue table")]
    end
    AG["agents"] --> AGG --> TOOLS["tools"]
    AGG --> PG
    AGG --> OBJ[("object store / WORM")]
    AGG --> IDP["IdP JWKS"]
```

Sizing for pilot: 2 vCPU / 4 GB per replica, one Postgres, one object store prefix. No cluster, no service mesh, no message broker.
