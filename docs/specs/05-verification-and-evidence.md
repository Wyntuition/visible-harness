# Verification And Evidence

## Purpose

This document defines the proof standard for reported success.

The verifier is not a decorative second opinion. It is the gate that decides whether the run may safely complete, must retry, must escalate, or must fail.

## Verification Model

Preferred order of trust:

1. deterministic checks
2. source artifacts and evidence handles
3. policy results
4. model-generated semantic checks
5. user-visible skip rules where deterministic verification is unavailable

## Evidence Bundle

Every successful run should be able to point to an evidence bundle containing:

- required checks performed
- artifacts created or consulted
- tool results referenced
- unresolved risks
- skipped checks and why
- freshness or staleness notes where relevant

## Normative Requirements

ID: `VH-VER-001`
Normative statement: The harness MUST require verification before success and MUST treat deterministic checks as higher authority than model narration whenever the two conflict.
Priority: Critical
Rationale: A coding harness that trusts persuasive text over tests or schema checks is unsafe by design.
Runtime events: `verification.started`, `verification.passed`, `verification.failed`
OpenTUI visibility: Verification pane should separate deterministic checks from model-assisted checks.
CLI/JSON behavior: Success output must identify the checks that passed.
Security/redaction behavior: Evidence summaries should preserve check identity even if raw outputs are masked.
Failure modes: Agent says code works while tests fail; invalid JSON accepted because narrative sounds confident.
Verification method: Fixtures show deterministic failures overriding narrative success.
Implementation phase: Phase 4
Source anchors: `agentic-harness-engineering.md`, `visible-agent-harness.md`

ID: `VH-VER-002`
Normative statement: A successful run MUST emit or reference an evidence bundle sufficient for an operator to understand why the harness believed completion was justified.
Priority: Critical
Rationale: Verification without inspectable evidence does not build trust or support audit.
Runtime events: `artifact.created`, `verification.passed`, `run.completed`
OpenTUI visibility: Verification pane should link to evidence artifacts and check summaries.
CLI/JSON behavior: JSON output must include evidence handles or embedded summaries.
Security/redaction behavior: Evidence bundles must inherit redaction rules and note when content is summarized or masked.
Failure modes: Success is technically verified but impossible to inspect or explain.
Verification method: Completion fixtures require evidence references before terminal success.
Implementation phase: Phase 4
Source anchors: `visible-agent-harness.md`, `observability-and-llmops.md`

ID: `VH-VER-003`
Normative statement: The harness MUST record explicit skip reasons whenever a required verification step is not run, and skip rules MUST be narrow, operator-visible, and policy-auditable.
Priority: High
Rationale: Some checks may be unavailable, but silent skipping destroys the meaning of success.
Runtime events: `verification.skipped`, `policy.decision_made`, `run.completed`
OpenTUI visibility: Verification pane must show skipped checks distinctly from passed checks.
CLI/JSON behavior: Machine-readable summaries must include skip reasons and scope.
Security/redaction behavior: Skip reasons should not reveal protected internal details unnecessarily.
Failure modes: Missing verification masquerades as verified completion.
Verification method: Fixtures enforce presence of structured skip metadata.
Implementation phase: Phase 4
Source anchors: `visible-agent-harness.md`

ID: `VH-VER-004`
Normative statement: For coding workflows, the verifier SHOULD support deterministic checks such as test execution, linting, type checking, schema validation, diff inspection, or file-state assertions depending on task scope.
Priority: High
Rationale: Coding agents need domain-appropriate proof, not a single generic verification story.
Runtime events: `verification.started`, `tool.called`, `verification.passed`, `verification.failed`
OpenTUI visibility: Verification details should show which checks were considered relevant and which were run.
CLI/JSON behavior: JSON evidence should list check type, status, duration, and artifacts.
Security/redaction behavior: Raw command output may be summarized while preserving pass/fail and reference handles.
Failure modes: Verification remains vague and non-specific to code change risk.
Verification method: Spec review ensures coding-specific check categories are encoded.
Implementation phase: Phase 4
Source anchors: `agentic-harness-engineering.md`, `evaluation-and-testing.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/evaluation-and-testing.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
