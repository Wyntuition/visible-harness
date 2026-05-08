# Event Log And Trace Schema

## Purpose

This document defines the compliance-grade action log and runtime trace contract.

The event log is responsible for:

- preserving the authoritative record of runtime facts
- supporting replay and debugging
- supporting operator UI projections
- supporting compliance exports and audit review
- preserving provenance for actions, approvals, and outcomes

## Event Model

Every event should be append-only and immutable after persistence.

Minimum event envelope:

- `event_id`
- `run_id`
- `session_id`
- `event_type`
- `occurred_at`
- `sequence_number`
- `actor_type`
- `actor_id`
- `source_component`
- `payload`
- `redaction_status`
- `prev_event_hash`
- `event_hash`

## Required Event Families

- `run.*`
- `prompt.*`
- `context.*`
- `model.*`
- `tool.*`
- `mcp.*`
- `policy.*`
- `approval.*`
- `verification.*`
- `artifact.*`
- `recommendation.*`
- `budget.*`
- `drift.*`
- `ui.*` for operator-only projections where needed

## Provenance Fields

The action log should preserve enough provenance to answer:

- who requested the action
- which policy version applied
- which prompt version or route produced the action proposal
- which model and tool versions were involved
- what context slice or evidence led to the action
- whether a human approved or denied it
- what the result was

## Trace Relationship

The event log is not identical to tracing, but it should map cleanly to trace spans.

```mermaid
flowchart TD
    run[Run] --> step[AgentStep]
    step --> llm[LLMSpan]
    step --> tool[ToolSpan]
    step --> policy[GuardrailSpan]
    step --> verify[VerifierSpan]
    llm --> events[EventLog]
    tool --> events
    policy --> events
    verify --> events
```

## Normative Requirements

ID: `VH-EVT-001`
Normative statement: The harness MUST persist every material runtime fact as an append-only event before the fact is considered part of the official run history.
Priority: Critical
Rationale: Replay, auditability, and UI correctness all depend on durable event-first recording.
Runtime events: All required families in this document
OpenTUI visibility: All projected operator views derive from persisted or stream-bound events.
CLI/JSON behavior: Machine-readable output must reflect persisted event facts, not inferred narratives.
Security/redaction behavior: Sensitive event fields may be redacted, but event existence, type, and redaction state must remain visible.
Failure modes: Missing events, post hoc synthesized timelines, unverifiable action sequences.
Verification method: Replay fixtures can reconstruct terminal outcomes using only events and referenced artifacts.
Implementation phase: Phase 1
Source anchors: `visible-agent-harness.md`, `observability-and-llmops.md`

ID: `VH-EVT-002`
Normative statement: The compliance-grade action log MUST capture every command run, file read, file write, API call, MCP call, approval, denial, recommendation, verification result, context compaction, and terminal outcome with provenance fields.
Priority: Critical
Rationale: Enterprise review and post-incident analysis require full provenance for both actions and decisions.
Runtime events: `tool.called`, `tool.completed`, `context.file_read_boundary`, `context.compacted`, `mcp.requested`, `mcp.completed`, `approval.*`, `verification.*`, `run.*`
OpenTUI visibility: Audit panes must show provenance summaries and drill into relevant detail.
CLI/JSON behavior: Exportable JSON records must preserve provenance and timestamps.
Security/redaction behavior: Sensitive arguments, payloads, and secrets must be masked while preserving action identity and blast-radius understanding.
Failure modes: Auditors cannot answer who approved what, or why a dangerous action was taken.
Verification method: Audit-export fixture includes all required action categories with provenance fields populated.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`, `observability-and-llmops.md`

ID: `VH-EVT-003`
Normative statement: Each persisted event MUST participate in a hash chain or equivalent tamper-evident integrity mechanism.
Priority: High
Rationale: Compliance-grade logs must make undetected retroactive modification difficult.
Runtime events: `event.integrity_recorded`, or envelope fields carrying hash metadata
OpenTUI visibility: Audit views should indicate whether integrity validation passes for the current run.
CLI/JSON behavior: Export formats must include integrity metadata or an accompanying manifest.
Security/redaction behavior: Redacted fields must not break integrity validation semantics.
Failure modes: Action logs can be silently modified or selectively removed.
Verification method: Integrity-check fixture detects a simulated modified event.
Implementation phase: Phase 6
Source anchors: `safety-guardrails-and-governance.md`

ID: `VH-EVT-004`
Normative statement: The event schema MUST distinguish between raw payload presence, redacted payload presence, summarized payload presence, and absent payloads.
Priority: High
Rationale: Operators and auditors need to know whether details are hidden, summarized, or never recorded.
Runtime events: Any event carrying `redaction_status` and payload metadata
OpenTUI visibility: Detail panes should explain when data is summarized or withheld.
CLI/JSON behavior: JSON exports must carry explicit payload-state metadata.
Security/redaction behavior: Redaction must preserve operator trust by signaling what was hidden and why.
Failure modes: Users assume details never existed, or assume complete details are available when they are not.
Verification method: Fixture exports show all payload state variants.
Implementation phase: Phase 6
Source anchors: `visible-agent-harness.md`, `safety-guardrails-and-governance.md`

ID: `VH-EVT-005`
Normative statement: The trace model SHOULD map agent, LLM, tool, policy, verifier, and MCP activity to `OpenTelemetry GenAI` and/or `OpenInference` semantic conventions without making either standard a hidden implementation dependency.
Priority: Medium
Rationale: Standards-aligned telemetry improves future interoperability and observability tooling reuse.
Runtime events: `model.called`, `tool.called`, `policy.decision_made`, `verification.started`, `mcp.requested`
OpenTUI visibility: Not directly required, but consistent span types improve timeline grouping.
CLI/JSON behavior: Export manifests should identify span-kind mappings when available.
Security/redaction behavior: Tracing exports must respect the same redaction rules as native events.
Failure modes: Telemetry becomes bespoke and difficult to integrate or analyze.
Verification method: Schema review maps event families to planned span kinds and key attributes.
Implementation phase: Phase 1
Source anchors: `observability-and-llmops.md`

## Event Taxonomy Starter Set

Suggested initial event types:

- `run.accepted`
- `run.state_changed`
- `prompt.assembled`
- `context.injected`
- `context.compacted`
- `context.file_read_boundary`
- `model.called`
- `model.completed`
- `tool.called`
- `tool.completed`
- `mcp.requested`
- `mcp.completed`
- `policy.decision_made`
- `approval.requested`
- `approval.approved`
- `approval.denied`
- `verification.started`
- `verification.passed`
- `verification.failed`
- `verification.skipped`
- `artifact.created`
- `recommendation.issued`
- `budget.threshold_reached`
- `run.completed`
- `run.failed`
- `run.cancelled`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
