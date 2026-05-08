# Policy-As-Code And Compliance

## Purpose

This document reserves the future contract for policy-as-code, compliance mapping, and enterprise evidence generation.

The immediate goal is not to fully automate regulatory interpretation. The goal is to ensure the harness data model can support it later without redesigning events, approvals, or evidence storage.

## Compliance Model

The harness should be able to represent:

- policy IDs
- control IDs
- applicable environments
- decision outcomes
- evidence references
- exceptions
- approver identity
- policy version

## Normative Requirements

ID: `VH-CMP-001`
Normative statement: The policy model MUST reserve stable identifiers for policy rules, policy versions, and mapped controls so that approvals, denials, and blocks can be tied to explicit governance references.
Priority: High
Rationale: Enterprise review requires more than "the system decided no."
Runtime events: `policy.decision_made`, `approval.requested`, `approval.approved`, `approval.denied`
OpenTUI visibility: Policy details should show rule IDs and version references where available.
CLI/JSON behavior: Machine-readable outputs must preserve policy and control identifiers.
Security/redaction behavior: Policy identifiers should remain visible even when decision payloads are redacted.
Failure modes: Decisions cannot be tied to rules, audits become narrative-only, compliance mapping is retrofitted awkwardly.
Verification method: Policy schema review includes IDs and version references.
Implementation phase: Phase 7
Source anchors: `safety-guardrails-and-governance.md`

ID: `VH-CMP-002`
Normative statement: The harness SHOULD support compliance evidence bundles that combine action log entries, policy decisions, approvals, verification artifacts, and replay references into a portable export.
Priority: Medium
Rationale: Enterprises often need one package that explains what happened and why it was allowed.
Runtime events: `audit.export_requested`, `artifact.shared`
OpenTUI visibility: Audit/export pane should indicate which evidence domains will be included.
CLI/JSON behavior: Exports should produce machine-readable manifests plus human-readable summaries.
Security/redaction behavior: Export generation must apply export-scope-specific redaction and minimization rules.
Failure modes: Raw logs exist but cannot be assembled into an auditable package without manual forensics.
Verification method: Export-spec fixture defines minimum evidence bundle shape.
Implementation phase: Phase 7
Source anchors: `observability-and-llmops.md`, `safety-guardrails-and-governance.md`

ID: `VH-CMP-003`
Normative statement: The spec pack MUST leave room for human-authored compliance interpretation notes where policy automation is incomplete or intentionally deferred.
Priority: Medium
Rationale: Early enterprise pilots often need manual interpretation layered over system evidence.
Runtime events: `artifact.created`, `audit.export_requested`
OpenTUI visibility: Compliance summaries may reference manual notes but must distinguish them from automated checks.
CLI/JSON behavior: Export manifests should identify human-authored compliance notes explicitly.
Security/redaction behavior: Manual notes inherit the same export controls as other compliance artifacts.
Failure modes: The system pretends to automate compliance conclusions it cannot actually support.
Verification method: Compliance export template includes optional manual interpretation sections.
Implementation phase: Phase 7
Source anchors: `ISO/IEC 42001`, `NIST AI RMF`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
