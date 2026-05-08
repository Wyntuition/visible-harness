# Storage, Redaction, And Replay

## Purpose

This document defines how runtime artifacts are stored, how sensitive data is handled, and how replay reconstructs a run.

The harness should preserve enough detail to understand behavior later without turning itself into a secret leak.

## Storage Domains

Recommended storage categories:

- event log
- artifact store
- replay projections
- export manifests
- integrity metadata
- local configuration and policy snapshots

## Redaction States

The storage layer should distinguish:

- raw stored
- raw stored but masked on display
- summarized and raw dropped
- hashed only
- omitted by policy

## Replay Goal

Replay should reconstruct:

- lifecycle timeline
- prompt/context ledger
- tool and MCP activity
- approval history
- verification results
- budgets and cost
- outcome summary

Replay does not require inaccessible provider chain-of-thought.

## Normative Requirements

ID: `VH-STR-001`
Normative statement: The harness MUST define separate storage treatment for events, artifacts, replay projections, and exports rather than treating all runtime data as one undifferentiated log blob.
Priority: High
Rationale: Different retention, redaction, and performance requirements apply to each domain.
Runtime events: `artifact.created`, `audit.export_requested`, `replay.generated`
OpenTUI visibility: Replay and artifact panes should reference domain-specific storage handles.
CLI/JSON behavior: Export manifests should identify which storage domains contributed to the output.
Security/redaction behavior: Each domain must support independent redaction and retention rules.
Failure modes: Over-retention, under-retention, unusable replay, or secrets leaking through raw monolithic logs.
Verification method: Storage-layout review includes domain separation and artifact handle examples.
Implementation phase: Phase 6
Source anchors: `agentic-memory-systems.md`, `safety-guardrails-and-governance.md`

ID: `VH-STR-002`
Normative statement: Secret masking and sensitive-data redaction MUST apply consistently across live UI, CLI output, stored artifacts, replay views, and exports.
Priority: Critical
Rationale: A visible harness that leaks secrets is not production-grade.
Runtime events: `redaction.applied`, `audit.export_requested`
OpenTUI visibility: Masked values should display as masked, not silently omitted.
CLI/JSON behavior: Human and machine outputs must carry equivalent redaction semantics.
Security/redaction behavior: Raw unmasked data should be limited to the minimum allowed by policy and storage class.
Failure modes: Masked live UI but leaking JSON export; replay shows secrets hidden during execution.
Verification method: Redaction fixtures compare multiple surfaces for consistency.
Implementation phase: Phase 6
Source anchors: `cli-app-engineering.md`, `safety-guardrails-and-governance.md`

ID: `VH-STR-003`
Normative statement: Replay MUST be able to reconstruct operator-facing runtime behavior from events and stored artifacts even when integrations or providers are unavailable at replay time.
Priority: Critical
Rationale: Post-mortem analysis cannot depend on live external systems.
Runtime events: `replay.generated`, plus all event families used by the run
OpenTUI visibility: Replay mode should navigate the same core domains as live mode.
CLI/JSON behavior: `--json` replay and audit exports should work offline against persisted data.
Security/redaction behavior: Replay must honor current redaction policy or an auditable replay-specific policy.
Failure modes: Replay requires re-calling tools or models, making history non-deterministic and expensive.
Verification method: Offline replay fixtures succeed without external connectivity.
Implementation phase: Phase 6
Source anchors: `observability-and-llmops.md`, `agentic-harness-system-design-session.md`

ID: `VH-STR-004`
Normative statement: The harness SHOULD define retention classes for short-lived debug data, standard operator artifacts, and long-lived compliance evidence.
Priority: Medium
Rationale: Different users and regulations require different data lifetimes.
Runtime events: `retention.class_applied`, `audit.export_requested`
OpenTUI visibility: Audit and settings views may show retention class summaries.
CLI/JSON behavior: Export manifests should identify the retention class of included artifacts where relevant.
Security/redaction behavior: Longer retention should imply stricter access and masking controls, not looser ones.
Failure modes: Everything is kept forever or deleted too early for audit and debugging needs.
Verification method: Policy review defines retention-class examples and their stored fields.
Implementation phase: Phase 6
Source anchors: `safety-guardrails-and-governance.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-memory-systems.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-system-design-session.md`
