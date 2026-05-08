# Implementation Order

## Purpose

This document turns the spec pack into an execution sequence.

The ordering principle is simple:

- build truth surfaces before convenience surfaces
- build policy boundaries before broad autonomy
- build replay before advanced runtime cleverness
- build auditability before enterprise claims

## Phase 0: Specs And Fixtures Only

Deliverables:

- this spec pack
- requirement ID scheme
- initial fake run fixtures
- event taxonomy review

Exit criteria:

- every major domain has at least one critical normative requirement
- the team can name what the first implementation will not do

## Phase 1: Events, Runtime Skeleton, JSON, Doctor

Deliverables:

- explicit run state machine
- append-only event envelope
- fake replay projector
- stable `--json`
- `doctor`
- budget and failure classification basics

Why first:

- everything else depends on shared runtime truth
- debugging is impossible if event capture arrives later

## Phase 2: Context Visibility

Deliverables:

- prompt-assembly summary
- context ledger
- file-read boundary reporting
- compaction events
- artifact handles for large outputs

Why second:

- coding agents fail early on context misunderstandings
- visible file boundaries and compaction are central trust features

## Phase 3: Tools, MCP, Policy, Circuit Breakers

Deliverables:

- tool gateway
- MCP client boundary
- policy decision point
- configurable autonomy modes
- approval previews
- circuit breakers
- compliance-grade action log coverage for tool activity

Why third:

- side effects should not outpace governance
- integrations without protocol and policy boundaries become debt quickly

## Phase 4: Verification And Evidence

Deliverables:

- verifier contract
- evidence bundle format
- deterministic checks for coding workflows
- verification skip rules
- success gate enforcement

Why fourth:

- before polishing the UI, the runtime must know what counts as real completion

## Phase 5: OpenTUI Reference Experience

Deliverables:

- event-projected panes
- timeline, prompt, context, tool, approval, verification, audit, and budget views
- progressive disclosure patterns

Why fifth:

- OpenTUI should visualize stable runtime contracts rather than define them

## Phase 6: Storage, Redaction, Replay Hardening

Deliverables:

- persistence layout
- redaction policy enforcement across surfaces
- hash-chain or tamper-evident integrity
- offline replay
- export manifests
- retention classes

Why sixth:

- early UI and runtime work can use provisional storage, but enterprise hardening cannot remain implicit

## Phase 7: Compliance, Drift, Evals, Extensions

Deliverables:

- policy-as-code mappings
- compliance evidence bundles
- continuous-mode contracts
- drift detection
- adversarial and regression evals
- future multi-agent extensions

Why seventh:

- these capabilities depend on stable runtime, event, policy, and replay primitives

## Normative Requirements

ID: `VH-ORD-001`
Normative statement: The first implementation phase MUST establish runtime events, JSON output, diagnostics, and replay scaffolding before adding broad tool autonomy or advanced UI behavior.
Priority: Critical
Rationale: Trust and debuggability foundations are cheap early and expensive late.
Runtime events: `run.*`, `prompt.assembled`, `replay.generated`
OpenTUI visibility: OpenTUI should wait on stable event contracts rather than invent them.
CLI/JSON behavior: `--json` and `doctor` are phase-one deliverables.
Security/redaction behavior: Early contracts should already reserve redaction states and masked diagnostics.
Failure modes: UI or tool integrations arrive first, leaving no reliable substrate for debugging or governance.
Verification method: Implementation checklist blocks later phases until phase-one contracts exist.
Implementation phase: Phase 1
Source anchors: `visible-agent-harness.md`, `cli-app-engineering.md`

ID: `VH-ORD-002`
Normative statement: Tool execution and integration expansion MUST NOT ship before policy decisions, approval pathways, and circuit-breaker semantics are specified and instrumented.
Priority: Critical
Rationale: Side effects without guardrails create avoidable safety and enterprise-readiness failures.
Runtime events: `policy.decision_made`, `approval.*`, `policy.circuit_breaker_tripped`, `tool.*`
OpenTUI visibility: Approval and policy panes should ship with or before broad tool support.
CLI/JSON behavior: Tool results must be paired with policy outcomes in exports and replay.
Security/redaction behavior: Policy and tool traces must share redaction behavior from the beginning.
Failure modes: Unsafe autonomy, weak approvals, and incomplete audit trails.
Verification method: Phase gate review blocks broader tool rollout until policy artifacts exist.
Implementation phase: Phase 3
Source anchors: `safety-guardrails-and-governance.md`, `agentic-harness-engineering.md`

ID: `VH-ORD-003`
Normative statement: Enterprise-facing claims about compliance, autonomy, or continuous operation SHOULD wait until replay, redaction, evidence, and policy identifier contracts are implemented.
Priority: Medium
Rationale: Capability claims should lag proof, not lead it.
Runtime events: `audit.export_requested`, `verification.*`, `drift.*`
OpenTUI visibility: Audit/replay surfaces should be available before enterprise trust claims are made.
CLI/JSON behavior: Export contracts should exist before compliance or automation claims are marketed.
Security/redaction behavior: Claims are unsafe if redaction/export semantics are still undefined.
Failure modes: Sales or design claims outpace the actual governance substrate.
Verification method: Release checklist ties claims to implemented requirement groups.
Implementation phase: Phase 7
Source anchors: `safety-guardrails-and-governance.md`, `observability-and-llmops.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/cli-applications/cli-app-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/safety-guardrails-and-governance.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
