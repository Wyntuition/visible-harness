# Tool Policy And Approvals

## Purpose

This document defines how the harness controls side effects and configurable autonomy.

The policy system should answer:

- which actions are auto-allowed
- which actions require approval
- which actions are blocked
- when the runtime must trip a circuit breaker
- what blast radius is shown before approval
- when rollback expectations apply

## Policy Inputs

Policy decisions may depend on:

- tool category
- action type
- environment scope
- path or resource scope
- requester role
- session autonomy mode
- organization policy
- budget state
- prior failures or anomaly signals

## Approval Flow

```mermaid
flowchart TD
    proposed[ProposedAction] --> classify[PolicyDecision]
    classify -->|auto| execute[Execute]
    classify -->|confirm| review[ApprovalRequest]
    classify -->|block| blocked[BlockedOutcome]
    review --> approved[Approved]
    review --> denied[Denied]
    approved --> execute
```

## Normative Requirements

ID: `VH-POL-001`
Normative statement: The harness MUST classify tool actions into at least `auto`, `confirm`, and `block` policy outcomes before any side effect occurs.
Priority: Critical
Rationale: Approval after execution is documentation, not governance.
Runtime events: `policy.decision_made`, `approval.requested`, `approval.approved`, `approval.denied`, `tool.called`
OpenTUI visibility: Approval pane must show pending, approved, denied, and blocked actions.
CLI/JSON behavior: Human mode should print approval prompts to stderr; JSON mode must expose policy outcomes explicitly.
Security/redaction behavior: Approval previews must redact secrets while preserving blast-radius comprehension.
Failure modes: Destructive tools execute before approval, or blocked actions are merely warned about.
Verification method: Policy fixtures prove side-effectful actions cannot bypass decision points.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`, `agentic-harness-engineering.md`

ID: `VH-POL-002`
Normative statement: The harness MUST support configurable autonomy levels scoped by organization, team, session, environment, and action category.
Priority: Critical
Rationale: Enterprise users need to decide what is autonomous in staging, production, CI, or local workflows.
Runtime events: `policy.mode_set`, `policy.decision_made`
OpenTUI visibility: Policy pane should show active autonomy mode and why it applies.
CLI/JSON behavior: `doctor` and JSON summaries should surface effective autonomy settings with masking where needed.
Security/redaction behavior: Higher-autonomy modes must still remain visible and auditable.
Failure modes: One global approval mode forces either unsafe automation or unusable friction.
Verification method: Policy fixtures cover multiple environments and autonomy modes.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`

ID: `VH-POL-003`
Normative statement: Approval requests MUST include action intent, affected scope, blast-radius summary, rollback expectation, policy version, and the minimum evidence needed to make a safe decision.
Priority: High
Rationale: Approvers cannot safely authorize actions from opaque yes/no prompts.
Runtime events: `approval.requested`
OpenTUI visibility: Approval drawer should show a concise preview with expandable details.
CLI/JSON behavior: TTY prompts should show a readable preview; JSON mode should serialize the same fields.
Security/redaction behavior: Sensitive parameters should be masked, but risk-relevant shape must remain visible.
Failure modes: Approval fatigue, rubber stamping, denied trust, or missing change context.
Verification method: Approval fixtures validate required preview fields.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`, `cli-app-engineering.md`

ID: `VH-POL-004`
Normative statement: The harness MUST provide circuit breakers for cost, duration, failure rate, and repeated unsafe-action proposals, with deterministic halt behavior and recorded reasons.
Priority: Critical
Rationale: Circuit breakers limit runaway costs and cascading unsafe behavior.
Runtime events: `budget.threshold_reached`, `policy.circuit_breaker_tripped`, `run.failed`
OpenTUI visibility: Operator view should show breaker state, cause, and whether recovery is possible.
CLI/JSON behavior: Terminal results should distinguish breaker trips from ordinary failures.
Security/redaction behavior: Breaker telemetry should not leak sensitive payload contents.
Failure modes: Agent loops continue after repeated failures or escalating cost/risk signals.
Verification method: Fault-injection fixtures trip each breaker class and stop execution deterministically.
Implementation phase: Phase 3
Source anchors: `agentic-harness-engineering.md`, `observability-and-llmops.md`

ID: `VH-POL-005`
Normative statement: For mutating infrastructure or system-changing actions, the policy contract SHOULD capture whether rollback, dry-run, or reversible alternatives are required before approval can succeed.
Priority: Medium
Rationale: Not every action is reversible, but the harness should make reversibility explicit as early as possible.
Runtime events: `policy.decision_made`, `approval.requested`, `tool.called`
OpenTUI visibility: Approval detail should show rollback posture when relevant.
CLI/JSON behavior: JSON exports should include rollback posture metadata for audited actions.
Security/redaction behavior: Rollback references should not expose secret-bearing payloads.
Failure modes: Dangerous actions appear equivalent to reversible edits; approver lacks rollback context.
Verification method: Policy review fixture includes rollback posture fields for mutating actions.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/cli-applications/cli-app-engineering.md`
