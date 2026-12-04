# Stage 1 — Customer Journey

**Product:** Agent Governance Gateway (working name, "AGG")
**Status:** Draft for review
**Scope of this stage:** How a mid-size regulated company discovers AGG, installs it, runs a monitor-only trial, and earns the right to enforce policy. No architecture or code yet.

---

## 0. The one-sentence promise

> "Connect your existing AI agents to internal systems without changing the agents or the tools. Start in observe-only mode, see exactly what they touch, then block what you don't want — with evidence an auditor can follow."

Two honesty constraints shape the whole journey:

1. We never say "safe", "compliant", or "leak-proof". We say **limited, measured risk, plus evidence**.
2. The gateway sees tool calls, not the model's reasoning. Provenance is **approximate** and we tell the customer that on the first call, not in the fine print.

---

## 1. Who is on the journey

| Role | What they want | What they fear | Their moment of value |
|---|---|---|---|
| **CISO** (economic buyer) | A defensible answer to "what can our agents do?" | Buying shelfware; a breach traced to an ungoverned agent | The shadow-mode report listing every tool an agent touched, ranked by risk |
| **Compliance officer** (co-signer) | Evidence for DPDP / EU AI Act readiness and internal audit | Being told "we're compliant" by a vendor | The evidence pack: who approved what, when, and why |
| **CTO / Head of Platform** (budget + veto) | No workflow breakage, no latency tax, no agent rewrite | A gateway that becomes a new single point of failure | Seeing production traffic flow through with measured overhead |
| **Platform engineer** (installer, day-to-day owner) | A boring, debuggable proxy with clear logs | Opaque magic; having to patch agents or tools | 30-minute install, one config file, readable decision logs |
| **Security engineer** (policy author) | Precise rules, no alert flood | 10,000 "suspicious" alerts a day | Tuning one policy and watching false blocks drop |
| **Agent owner / product team** (pilot host) | Their agent keeps working | Being the guinea pig for a blocker | Their agent runs unchanged; approvals are rare |
| **Approver** (on-call human) | Low-noise queue with context | Rubber-stamping at 2 a.m. | A queue where every item has the data needed to decide |

Note the split: **the CISO buys the evidence, the CTO buys the non-disruption, the platform engineer decides whether it actually gets installed.** A journey that only sells to security stalls at install.

---

## 2. The "aha" moment (design anchor)

Most security products sell prevention. AGG's first value is **visibility with proof**, because the customer cannot currently answer "what can each agent access?" (Worry #1).

Therefore the journey is deliberately ordered:

```
observe -> understand -> tune -> enforce one team -> expand -> audit
```

Not:

```
install -> enforce -> explain outages
```

**Design rule:** no customer reaches enforce mode without first passing through monitor mode on the same traffic. This is a product rule, not just a sales motion — it is what makes the false-block and false-positive numbers measurable (Stage 10).

---

## 3. Journey map

| # | Phase | Trigger / entry | Key actors | What they do | What they see | Friction to design away | Artifact produced |
|---|---|---|---|---|---|---|---|
| 0 | **Discover** | Board question, DPDP prep, EU AI Act reading, red-team finding, or a peer mentions "agent gateway" | CISO, CTO | Read the "what this does and does not do" page; check deployment model and data residency | Honest limitations page, threat-model summary, sample evidence pack | Category confusion ("is this an LLM firewall?") | Shortlist |
| 1 | **Qualify & trust** | Shortlist | CISO, security architect | Security questionnaire, architecture walkthrough, deployment options | Reference architecture, data-flow diagram, failure-mode doc, DPA/subprocessor list | 6-week security review kills momentum | Signed pilot / design-partner agreement |
| 2 | **Install & connect** | Pilot approved | Platform engineer | Deploy gateway (container/VM) in their environment; connect **one** agent and **3–5 read-only tools**; import tool schemas; wire identity | Install checklist, connection health, tool inventory | Agent or tool changes required (there are none — verify this claim in Stage 3) | Running proxy, tool inventory, baseline traffic |
| 3 | **Monitor-only trial** | Gateway passing traffic | Platform engineer, security engineer | Run 1–2 weeks of real (or replayed) traffic with **no blocking**; review what was seen | Shadow report: tools used, data classes touched, taint events, would-be denials, latency | Alert flood; unclear "so what?" | Risk-ranked access map + draft policy + measured latency |
| 4 | **Calibrate & rehearse** | Shadow report accepted | Security engineer, compliance, approvers | Tighten policy, set risk tiers, define approvers, run approvals in **simulation** (logged, not enforced) | Policy diff, simulated approval queue, false-positive review | Approver fatigue discovered too late | Approved policy v1, approver rota, tuning log |
| 5 | **Pilot enforce (one team)** | Policy v1 signed off | Agent owner, security, approver | Enforce read tools first; write/irreversible tools go **approval-gated**; canary a subset of traffic; kill switch ready | Live decision log, block reasons, approval queue, rollback button | First blocked call breaks a workflow and trust dies | Enforced pilot with SLOs, incident log |
| 6 | **Expand** | Pilot metrics hit agreed thresholds | CISO, platform | Add agents/teams; add write tools; quarterly access review; drift detection on tool schemas | Coverage dashboard (not in MVP UI — export only), access-review packet | Policy sprawl; orphaned rules | Multi-agent coverage, access-review record |
| 7 | **Audit & renew** | Internal audit, DPDP review, customer questionnaire | Compliance, CISO | Export evidence pack; verify hash chain; answer auditor questions | Evidence pack + verification instructions | Auditor can't reproduce or verify | Audit-ready evidence bundle |

### Mermaid: end-to-end journey

```mermaid
flowchart TD
    A["Trigger:<br/>board question / DPDP prep /<br/>red-team finding"] --> B["Discover:<br/>honest limitations page"]
    B --> C{"Security review<br/>passes?"}
    C -- "No" --> C1["Answer questionnaire,<br/>architecture walkthrough"]
    C1 --> C
    C -- "Yes" --> D["Install gateway<br/>(no agent/tool changes)"]
    D --> E["Connect 1 agent +<br/>3-5 read-only tools"]
    E --> F["MONITOR-ONLY<br/>1-2 weeks"]
    F --> G["Shadow report:<br/>access map + risk +<br/>would-be denials"]
    G --> H{"Customer accepts<br/>findings?"}
    H -- "No" --> H1["Extend monitoring,<br/>fix integration"]
    H1 --> F
    H -- "Yes" --> I["Calibrate policy +<br/>rehearse approvals"]
    I --> J["ENFORCE on one team<br/>read tools first"]
    J --> K{"Pilot thresholds<br/>met?"}
    K -- "No" --> K1["Tune or roll back<br/>to monitor-only"]
    K1 --> F
    K -- "Yes" --> L["Expand agents/teams"]
    L --> M["Evidence pack<br/>for audit"]
    M --> N["Renew / expand"]
```

---

## 4. Phase detail

### Phase 0 — Discover

The buyer is usually reacting to something: a regulator circular, a board question, an internal red-team demo where an agent was talked into a bad action, or a peer saying "we have no idea what our copilots can reach."

What they search for is unclear because the category is unsettled. Our landing content should therefore lead with the **job**, not the category: *"See and limit what your AI agents can do in your systems — without changing the agents."*

**Discovery asset that does the most work:** a redacted sample evidence pack. Compliance buyers believe artifacts, not claims.

**Anti-pattern:** leading with "AI firewall" or "zero trust for agents". Both imply prevention guarantees we cannot make.

---

### Phase 1 — Qualify and build trust

This phase is where honest positioning is a sales asset. Regulated buyers have been burned by vendors who overclaimed. Publishing a **Limitations and Assumptions** document (what the gateway cannot see, where provenance is approximate, what "compliance-ready" does and does not mean) shortens security review because the reviewer's objections are pre-answered.

What security review will ask (design for these now):
- Where does traffic terminate? Can we keep it in our VPC / in-country?
- What do you store, for how long, and can we turn off payload capture?
- What happens when the gateway is down? (Stage 9)
- How do you authenticate agents and humans? (Stage 4)
- Can we verify the audit log wasn't edited? (Stage 8)
- What is your false-positive rate, measured how? (Stage 10)

**Exit criteria:** signed pilot with a named executive sponsor, a named platform engineer, one chosen agent, and an agreed definition of success.

---

### Phase 2 — Install and connect

The promise "no changes to agent or tools" is load-bearing. Installation is therefore **re-pointing the agent's MCP/function-call endpoint at the gateway** and giving the gateway credentials/connectors for the downstream tools.

Keep the first install deliberately small:
- one agent (low-stakes, ideally internal-facing)
- three to five **read-only** tools
- observe-only mode from the first packet

**Why read-only first:** the first impression must be "nothing broke". Write tools introduce approval flows and side effects before the customer trusts the observations.

**Exit criteria:** traffic visible, tool inventory complete enough to author policy, baseline latency recorded.

---

### Phase 3 — Monitor-only trial (the core of the sale)

Monitor-only is not "off". The full pipeline runs — policy evaluation, taint tracking, provenance matching, PII detection — but the **decision is recorded, not enforced**. Every would-be block is a finding, not an outage.

What the customer gets at the end:
1. **Access map** — agent → tools → data classes actually touched.
2. **Risk findings** — e.g. "this agent read a document containing an Aadhaar number, then called an outbound tool in the same session" (taint + egress signal).
3. **Would-be denials** — what deny-by-default *would* have stopped, with the exact argument that triggered it.
4. **Measured overhead** — latency distribution, not a marketing number.
5. **Draft policy** — generated from observed access, then human-edited. Least privilege proposed from evidence, not guesswork.

**The honesty check happens here:** the shadow report must include a "what we may have missed" section — sampling limits, encoded/obfuscated data we could not classify, calls that bypassed the gateway. This is the moment we either earn trust or lose it permanently.

**Exit criteria:** customer signs off on policy v1 and accepts the stated limitations.

---

### Phase 4 — Calibrate and rehearse

Enforce mode fails for organizational reasons more often than technical ones: nobody agreed who approves what, so the queue rots.

So approvals are **rehearsed before they are real**:
- define risk tiers (read / write-reversible / write-irreversible / money-moving / data-egress)
- name approvers per tier and a fallback
- run the queue in simulation, measure how long approvals take and how often the approver lacks context
- review every would-be denial and classify it true positive / false positive / unclear

The "unclear" bucket is the most important product signal. It becomes the backlog for Stage 6 (provenance) and Stage 10 (false-positive measurement).

---

### Phase 5 — Enforce on one team

Sequence inside the pilot:
1. read tools → enforce
2. write-reversible tools → enforce with approval
3. data-egress tools → approval + taint requirement
4. money-moving / irreversible → approval, or remain monitor-only by customer choice

Operational must-haves on day one of enforcement:
- **kill switch** to monitor-only, one action, no redeploy
- **break-glass** allow for a named incident commander, logged and reviewed
- **block message that helps**: what was blocked, which policy, what to do next (request approval / contact owner)

**Exit criteria:** agreed thresholds met for a defined window (thresholds set with the customer; see Stage 10 for how they're measured).

---

### Phase 6 — Expand

Growth is gated on evidence, not enthusiasm: coverage, approval burden per unit of traffic, false-block rate, and unresolved "unclear" findings.

Add **quarterly access review** as a first-class artifact, because "what can each agent access?" is a recurring question, not a one-time report.

---

### Phase 7 — Audit and renew

The customer's auditor asks:
- What did the agent do? (decision log)
- Who approved the risky calls? (approval records with identity + timestamp + justification)
- How do you know the log is intact? (hash chain + verification instructions)
- What could this system not see? (limitations statement, signed)

**This phase is why the product exists.** If the evidence pack is not reproducible by a third party, the whole value proposition collapses.

---

## 5. Design decisions baked into the journey

| ID | Decision | Rationale | Trade-off accepted |
|---|---|---|---|
| J1 | Monitor-only is mandatory before enforce | Produces the only credible false-positive baseline; protects first impression | Slower time-to-enforcement |
| J2 | Deny-by-default is active from install, but "simulated" in monitor mode | Policy semantics stay identical across modes; no mode-specific ruleset drift | Report complexity |
| J3 | First pilot uses read-only tools | Proves non-disruption before side effects | Less impressive demo |
| J4 | Policy v1 is generated from observed traffic, then human-approved | Least privilege grounded in evidence | Risk of encoding existing over-privilege — mitigated by review |
| J5 | Approvals are rehearsed in simulation | Approval fatigue is the top predicted failure mode | Extra week in the journey |
| J6 | Kill switch to monitor-only is one action | Trust requires an exit ramp | Attackers could try to trigger it (rate-limit + alert) |
| J7 | Limitations are published, not hidden | Regulated buyers reward candor; reduces security-review cycles | Competitive messaging discomfort |
| J8 | Evidence pack is verifiable without our software | Audit value must survive vendor removal | We must document the log format openly |
| J9 | No dashboard in MVP; exports + reports instead | Scope control; buyers consume PDF/JSON evidence first | Weaker "demo wow" |

---

## 6. Journey metrics (to be baselined in Stage 10)

These are **hypotheses with placeholder targets**, not measured facts. Stage 10 defines how each is measured and what counts as pass/fail.

| Metric | Definition | Provisional target | Why it matters |
|---|---|---|---|
| Time to first shadow report | Install start → first risk-ranked report | same working day | Proves value before patience runs out |
| Shadow coverage | % of observed tool calls auto-classified (tool, data class, risk tier) | high; exact target TBD from baseline | Unclassified calls hide risk |
| Would-be denial rate | % of calls that deny-by-default would block | expected non-trivial; if ~0, policy is too loose | Sanity check on deny-by-default |
| Approval burden | approvals per 100 tool calls in pilot | low; TBD per customer | Predicts adoption failure |
| Approval latency | request → decision | within business-hours SLA set with customer | Queue rot |
| Added latency | p50/p95 at gateway, excluding upstream tool time | target set per deployment; must be measured, not claimed | Worry #6 |
| False-block rate | blocked benign calls / all benign calls | TBD; must fall across pilot | Trust |
| Evidence completeness | % of required audit fields present per decision | target high; see Stage 8 score | Audit value |
| Rollback count | enforce → monitor reversions | trending to zero | Product-market fit signal |

---

## 7. Predicted journey failure modes

| Failure | Early signal | Mitigation designed in |
|---|---|---|
| Alert flood in monitor mode | Customer stops opening reports | Rank by risk + data class; cap daily findings; group by agent/tool |
| Approval fatigue | Queue age grows; rubber-stamping | Tiered approvals; batch low-risk; rehearse before enforce |
| First blocked call breaks a workflow | Angry agent owner, escalation | Read-only first, canary, kill switch, helpful block message |
| "Nothing broke, so why pay?" | Pilot ends with no enforcement | Frame value as evidence + access map, not just blocking |
| Security review stalls | Questionnaire loops | Limitations doc, reference architecture, verifiable log format |
| Provenance false positives erode trust | Many "unclear" findings | Publish error rates; let customer tune sensitivity; Stage 6 measurement |
| Gateway becomes single point of failure | Latency spikes / outage anxiety | Stage 9 failure modes + documented fail-open/closed per tool class |

---

## 8. Explicitly out of scope for MVP

- Dashboards and visual policy editors (exports and reports only)
- Multi-tenancy / MSSP mode
- Any claim of legal compliance or certification
- Automatic remediation of agent behaviour
- Model-side prompt hardening (we sit at the tool boundary; that is a different product)

---

## 9. Open questions for you

1. **Primary first buyer:** evidence-first (CISO/compliance pulls it in, platform engineer installs) or tooling-first (platform team adopts it as infrastructure, security follows)? This changes packaging, the install path, and which artifact leads the demo. My recommendation: evidence-first, with the platform engineer as the install hero.
2. **Deployment shape for MVP:** fully customer-hosted single-tenant, or a managed control plane with the data plane inside the customer's environment? This affects Stage 2 trust boundaries and Stage 9 failure behaviour.
3. **Which vertical gets the first policy pack and benchmark scenarios:** fintech/payments (money-moving, UPI, PAN) or BPO/customer support (PII-heavy, high volume, lower-stakes tools)? Stage 7 needs one concrete industry pack.

---

*Next: Stage 2 — System context and trust boundaries.*
