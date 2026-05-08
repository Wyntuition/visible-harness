# Visible Harness Specs

This directory is the specification package for `visible-harness`.

The package is intentionally standards-informed and implementation-ready:

- Requirements use `MUST`, `SHOULD`, and `MAY` as defined by `RFC 2119`.
- Requirement quality and traceability follow the spirit of `ISO/IEC/IEEE 29148`.
- Quality attributes are organized using `ISO/IEC 25010`.
- AI governance, safety, and auditability align with `ISO/IEC 42001`, `NIST AI RMF`, and OWASP agentic/LLM risk models.
- Trace and event contracts are designed to map cleanly to `OpenTelemetry GenAI` and `OpenInference`.

## Purpose

`visible-harness` is a specs-first project for learning how production-grade agent harnesses should behave before implementing one.

The primary reference scenario is:

- a local CLI software-engineering agent
- with an OpenTUI-style operator experience
- with full structured event capture
- with progressive operator visibility
- with strict policy, verification, replay, and redaction behavior

## Core Invariant

The append-only event log is the system of record.

OpenTUI, CLI summaries, JSON mode, replay views, compliance exports, and future dashboards all project from the event log. No UI state, in-memory cache, or provider narrative is allowed to become a hidden source of truth.

## Spec Index

- [`00-product-and-learning-contract.md`](00-product-and-learning-contract.md)
- [`01-harness-runtime.md`](01-harness-runtime.md)
- [`02-event-log-and-trace-schema.md`](02-event-log-and-trace-schema.md)
- [`03-context-and-prompt-visibility.md`](03-context-and-prompt-visibility.md)
- [`04-tool-policy-and-approvals.md`](04-tool-policy-and-approvals.md)
- [`05-verification-and-evidence.md`](05-verification-and-evidence.md)
- [`06-mcp-and-integration-boundaries.md`](06-mcp-and-integration-boundaries.md)
- [`07-cli-and-opentui-operator-experience.md`](07-cli-and-opentui-operator-experience.md)
- [`08-storage-redaction-and-replay.md`](08-storage-redaction-and-replay.md)
- [`09-policy-as-code-and-compliance.md`](09-policy-as-code-and-compliance.md)
- [`10-continuous-mode-and-drift.md`](10-continuous-mode-and-drift.md)
- [`11-implementation-order.md`](11-implementation-order.md)

## Requirement Format

Every normative requirement in this package should use this template.

```text
ID:
Normative statement:
Priority:
Rationale:
Runtime events:
OpenTUI visibility:
CLI/JSON behavior:
Security/redaction behavior:
Failure modes:
Verification method:
Implementation phase:
Source anchors:
```

## Requirement ID Scheme

Use stable, human-readable IDs:

- `VH-GEN-*` shared/spec-pack rules
- `VH-RT-*` runtime lifecycle and orchestration
- `VH-EVT-*` event log, spans, replay, provenance
- `VH-CTX-*` context, prompt assembly, compaction, file boundaries
- `VH-POL-*` policy, autonomy, approvals, circuit breakers
- `VH-VER-*` verification and evidence
- `VH-MCP-*` MCP and integration boundaries
- `VH-CLI-*` CLI and OpenTUI operator experience
- `VH-STR-*` storage, redaction, retention, export
- `VH-CMP-*` compliance and policy-as-code
- `VH-DRIFT-*` continuous mode and drift handling
- `VH-ORD-*` implementation ordering and phase gates

## Traceability Rules

Each requirement should be:

- uniquely identifiable
- testable without guessing intent
- mapped to one or more runtime events
- mapped to an implementation phase
- anchored to at least one source document or standards reference

Each future implementation artifact should be able to trace back to one or more requirement IDs.

## Source Anchor Conventions

Preferred source anchors for this spec pack:

- `learning-fleet` decision records for durable harness principles
- `learning-fleet` design notes for runtime shape and tradeoffs
- `learning-fleet` primers for detailed rationale on harnesses, memory, safety, observability, evals, and CLI behavior
- current public standards and protocol conventions named in this package

When a claim is uncertain or directional rather than hard contract, mark it as guidance instead of a normative requirement.

## Quality Attributes

The package is expected to cover these quality dimensions explicitly:

- reliability
- observability
- security
- privacy
- usability
- maintainability
- portability
- performance efficiency
- auditability
- governance

## Phase Map

```mermaid
flowchart TD
    phase0[Phase0SpecsOnly] --> phase1[Phase1EventsAndFixtures]
    phase1 --> phase2[Phase2ContextVisibility]
    phase2 --> phase3[Phase3ToolsPolicyMCP]
    phase3 --> phase4[Phase4Verification]
    phase4 --> phase5[Phase5OpenTUIOperatorUI]
    phase5 --> phase6[Phase6StorageReplayRedaction]
    phase6 --> phase7[Phase7ComplianceDriftEvals]
```

## Acceptance Standard

This spec package is complete enough when a future implementer can answer, from the docs alone:

- what happens during a run
- what exact events must be emitted
- what the operator sees live
- what must be verified before success
- what is redacted, retained, exported, or replayed
- what policies gate tool execution
- where MCP is required versus optional
- which enterprise-readiness gaps are covered now versus later phases
