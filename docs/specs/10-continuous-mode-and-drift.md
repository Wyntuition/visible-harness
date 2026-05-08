# Continuous Mode And Drift

## Purpose

This document defines the future contract for headless or continuous execution and drift awareness.

The coding harness starts with an interactive CLI focus, but the spec pack should already describe how the same runtime could later:

- watch for drift
- run periodic checks
- alert without silently acting beyond policy
- enforce bounded autonomous behavior

## Drift Domains

The harness should be able to recognize future drift across:

- policy configuration
- model route or prompt version
- tool availability or schema
- context-management behavior
- cost or latency behavior
- error-rate behavior
- infrastructure or repository state for watched targets

## Normative Requirements

ID: `VH-DRIFT-001`
Normative statement: The future continuous-mode contract MUST treat drift detection as an event-producing observation layer, not as silent self-modification.
Priority: High
Rationale: Drift should increase operator visibility first; unsafe autonomous correction must remain policy-gated.
Runtime events: `drift.detected`, `drift.cleared`, `policy.decision_made`
OpenTUI visibility: Live and replay views should surface drift alerts distinctly from ordinary task steps.
CLI/JSON behavior: Headless mode should emit machine-readable drift records and alert outcomes.
Security/redaction behavior: Drift signals should reveal the affected domain without exposing unnecessary sensitive payloads.
Failure modes: Drift causes hidden behavior changes, or automatic remediation occurs without policy review.
Verification method: Drift fixtures produce alerts without side effects unless explicitly permitted.
Implementation phase: Phase 7
Source anchors: `observability-and-llmops.md`

ID: `VH-DRIFT-002`
Normative statement: Continuous mode SHOULD support periodic or trigger-based checks that reuse the same event, policy, verification, and replay contracts as interactive runs.
Priority: Medium
Rationale: Continuous execution should extend the harness rather than invent a second runtime model.
Runtime events: `run.accepted`, `drift.detected`, `verification.*`, `run.completed_or_failed`
OpenTUI visibility: Future operator views should be able to inspect scheduled runs and drift-triggered runs using the same primitives.
CLI/JSON behavior: Headless results should be exportable through the same JSON schema family.
Security/redaction behavior: Background execution must not weaken redaction or approval requirements.
Failure modes: A separate headless path bypasses policy, audit, or replay semantics.
Verification method: Spec review confirms continuous mode reuses existing contracts.
Implementation phase: Phase 7
Source anchors: `agentic-harness-system-design-session.md`, `observability-and-llmops.md`

ID: `VH-DRIFT-003`
Normative statement: Circuit breakers in continuous mode MUST halt or degrade execution when drift is accompanied by cost spikes, repeated verification failures, repeated policy blocks, or unstable tool/provider behavior.
Priority: High
Rationale: Continuous autonomy without breaker logic increases blast radius quickly.
Runtime events: `drift.detected`, `policy.circuit_breaker_tripped`, `run.failed`
OpenTUI visibility: Drift and breaker panes should explain both the trigger and the resulting mode change.
CLI/JSON behavior: Alert payloads should distinguish observation-only drift from halted execution.
Security/redaction behavior: Alerts should summarize categories and thresholds without dumping sensitive payloads.
Failure modes: Continuous mode keeps running through obvious degradation or unsafe behavior.
Verification method: Fault-injection drift fixtures trip breaker policies deterministically.
Implementation phase: Phase 7
Source anchors: `observability-and-llmops.md`, `safety-guardrails-and-governance.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-system-design-session.md`
