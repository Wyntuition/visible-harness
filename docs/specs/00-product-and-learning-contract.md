# Product And Learning Contract

## Purpose

This document defines what `visible-harness` is for, what this spec milestone covers, and what kind of learning outcome the project is optimizing for.

The project goal is not to write abstract essays about agents. It is to produce a spec package that teaches how a production-grade agentic coding harness should behave while staying concrete enough to implement later without reinterpretation.

## Product Definition

`visible-harness` is a specs-first design for an observability-first agent harness for coding workflows.

The first implementation target is expected to be:

- local-first
- terminal-native
- CLI driven
- OpenTUI-inspired for the reference operator experience
- event-sourced
- policy-gated
- verification-first

## Primary Scenario

The reference scenario for all v1 specs is a local software-engineering agent that can:

- inspect a repository
- read files and report read boundaries
- run shell commands through a controlled gateway
- write or propose code changes through controlled tools
- request approvals for mutating or risky actions
- verify work before reporting success
- expose its operational state live while it is running

## Learning Outcomes

The spec pack should help an implementer learn:

- what an agent harness is beyond a prompt wrapper
- where operational visibility must come from
- how context, tool use, approvals, and verification interact
- why replay and provenance matter
- what enterprise buyers and governance reviewers expect
- which requirements are foundational versus deferrable

## v1 Scope

In scope for this spec milestone:

- runtime lifecycle and state machine
- compliance-grade event log and trace schema
- context and prompt visibility rules
- policy, autonomy, approval, and circuit-breaker contracts
- verification and evidence requirements
- MCP boundary definitions
- CLI and OpenTUI operator experience
- storage, redaction, replay, and export behavior
- policy-as-code and compliance hooks
- continuous mode and drift requirements at the spec level
- phased implementation order

Out of scope for this milestone:

- actual runtime implementation
- production deployment topology
- vendor-specific model integrations beyond boundary requirements
- full enterprise GUI design
- final policy language or DSL implementation
- final persistence engine choice

## Product Principles

1. Visibility over vibes.
2. Verification over self-reported completion.
3. Deterministic evidence over persuasive narration.
4. Policy before side effects.
5. Replay before retrospective explanation.
6. Redaction by design, not as an afterthought.
7. Open protocol boundaries over bespoke lock-in.

## Normative Requirements

ID: `VH-GEN-001`
Normative statement: The spec package MUST define a future harness whose operator-visible behavior can be reconstructed from append-only events and stored artifacts without relying on hidden provider internals.
Priority: Critical
Rationale: The project exists to learn inspectable harness design, not to outsource runtime truth to opaque model behavior.
Runtime events: `run.accepted`, `run.state_changed`, `prompt.assembled`, `tool.called`, `policy.*`, `verification.*`, `run.completed`, `run.failed`
OpenTUI visibility: Timeline, details panes, and replay views are projections of recorded events.
CLI/JSON behavior: `--json` and replay exports must represent recorded runtime facts rather than inferred summaries.
Security/redaction behavior: Hidden reasoning text or secret-bearing raw payloads cannot become required to understand what happened.
Failure modes: UI shows a story that cannot be reproduced from events; debugging depends on ephemeral in-memory state.
Verification method: Review all later specs for event-sourced traceability and absence of hidden control planes.
Implementation phase: Phase 1
Source anchors: `visible-agent-harness.md`, `agentic-harness-system-design-session.md`

ID: `VH-GEN-002`
Normative statement: The v1 reference scenario MUST remain a local CLI software-engineering harness with an OpenTUI reference experience, even where later phases introduce headless or service-like extensions.
Priority: High
Rationale: A stable reference scenario keeps requirements concrete and comparable across files.
Runtime events: `run.accepted`, `ui.view_changed`, `tool.called`, `verification.passed_or_failed`
OpenTUI visibility: The default operator surface is terminal-native and live-updating.
CLI/JSON behavior: Non-TTY and JSON modes must still represent the same core runtime facts.
Security/redaction behavior: Local-first constraints should minimize unnecessary network assumptions and support offline-safe artifacts.
Failure modes: Specs drift into generic platform prose with no testable operator workflow.
Verification method: Review each spec for explicit applicability to the coding-harness scenario.
Implementation phase: Phase 0
Source anchors: `agentic-harness-engineering.md`, `cli-app-engineering.md`

ID: `VH-GEN-003`
Normative statement: Every normative requirement in this package MUST use stable IDs, testable language, explicit verification methods, and at least one source anchor.
Priority: High
Rationale: This is the minimum bar for standards-informed executable specs.
Runtime events: None required directly
OpenTUI visibility: Not applicable
CLI/JSON behavior: Not applicable
Security/redaction behavior: Not applicable
Failure modes: Narrative-only requirements, duplicate IDs, or unverifiable rules.
Verification method: Document review against the template in `README.md`.
Implementation phase: Phase 0
Source anchors: `ISO/IEC/IEEE 29148`, `README.md`

ID: `VH-GEN-004`
Normative statement: The spec package MUST explicitly cover the imperative enterprise-readiness gaps of audit trail, configurable autonomy, MCP-native integration, policy/compliance mapping, and future drift detection.
Priority: Critical
Rationale: These gaps are expensive and risky to retrofit and materially affect enterprise viability.
Runtime events: `audit.export_requested`, `policy.*`, `mcp.*`, `drift.*`
OpenTUI visibility: Audit, policy, and future drift surfaces must have a place in the reference UI.
CLI/JSON behavior: Export and machine-readable views must preserve these domains.
Security/redaction behavior: Compliance-grade evidence must be exportable without leaking secrets.
Failure modes: Spec pack is educational but not production-grade; enterprise blockers appear after implementation starts.
Verification method: Cross-check coverage in specs `02`, `04`, `06`, `08`, `09`, and `10`.
Implementation phase: Phase 0
Source anchors: `safety-guardrails-and-governance.md`, `observability-and-llmops.md`

## Non-Goals

This project is not trying to:

- promise raw chain-of-thought access
- define every possible agent domain
- standardize enterprise policy semantics for every industry
- force a server-first architecture
- optimize for the smallest possible implementation

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/cli-applications/cli-app-engineering.md`
