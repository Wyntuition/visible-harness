# CLI And OpenTUI Operator Experience

## Purpose

This document defines the operator-facing contract for interactive and machine-readable use.

The operator experience must support:

- terminal-native work
- progressive disclosure
- clean machine-readable output
- live auditability
- approval and verification workflows
- replay and post-mortem inspection

## Output Contract

Follow the Unix split:

- `stdout`: program result data and `--json` output
- `stderr`: progress, logs, warnings, approvals, and operator notices

## OpenTUI Reference Surface

The reference TUI should be a projection of runtime events with panes for:

- run timeline
- chat/task buffer
- context ledger
- prompt inspector
- tool and MCP activity
- approval queue
- verification and evidence
- budget and cost
- policy and autonomy mode
- replay/audit detail

```mermaid
flowchart TD
    eventStream[EventStream] --> timeline[RunTimelinePane]
    eventStream --> buffer[TaskBufferPane]
    eventStream --> context[ContextLedgerPane]
    eventStream --> prompt[PromptInspectorPane]
    eventStream --> tools[ToolAndMCPPane]
    eventStream --> approvals[ApprovalPane]
    eventStream --> verify[VerificationPane]
    eventStream --> budget[BudgetPane]
    eventStream --> audit[ReplayAuditPane]
```

## Normative Requirements

ID: `VH-CLI-001`
Normative statement: The CLI MUST keep machine-readable result data on `stdout` and operator progress, prompts, approvals, warnings, and debug details on `stderr`.
Priority: Critical
Rationale: This is the core composability contract for terminal tools and CI usage.
Runtime events: `run.state_changed`, `approval.requested`, `verification.*`
OpenTUI visibility: Not directly applicable, but the same event model powers interactive views.
CLI/JSON behavior: `--json` output must be valid JSON without mixed progress text.
Security/redaction behavior: Both streams must respect redaction rules.
Failure modes: Broken pipes, invalid JSON, unusable scripting behavior.
Verification method: CLI subprocess fixtures assert clean separation of `stdout` and `stderr`.
Implementation phase: Phase 1
Source anchors: `cli-app-engineering.md`, `visible-agent-harness.md`

ID: `VH-CLI-002`
Normative statement: The harness MUST provide a stable `--json` mode and a `doctor` contract, even before the full interactive TUI exists.
Priority: High
Rationale: Machine-readable output and diagnostics are foundational, not optional polish.
Runtime events: `run.accepted`, `run.completed_or_failed`, `doctor.generated`
OpenTUI visibility: TUI may reuse the same underlying diagnostics and summary data.
CLI/JSON behavior: `--json` must be stable and documented; `doctor` must mask secrets and surface effective configuration and trace locations.
Security/redaction behavior: Diagnostic outputs must redact secrets while showing enough environment detail to debug issues.
Failure modes: Support requires ad hoc reproduction; CI integrations parse unstable output.
Verification method: Golden fixtures cover `--json` and `doctor` output shapes.
Implementation phase: Phase 1
Source anchors: `cli-app-engineering.md`, `visible-agent-harness.md`

ID: `VH-CLI-006`
Normative statement: The CLI MUST define stable exit-code semantics that distinguish success, usage error, execution failure, and cancellation.
Priority: High
Rationale: Scripts, CI, and operators all depend on exit codes as the CLI's primary API.
Runtime events: `run.completed`, `run.failed`, `run.cancelled`
OpenTUI visibility: Not directly applicable, though terminal outcome should map cleanly to exit status.
CLI/JSON behavior: Exit codes must be documented and consistent across human and JSON modes.
Security/redaction behavior: None beyond normal terminal-output masking.
Failure modes: Scripts mis-handle cancellations or usage errors; operator tools cannot distinguish failure classes.
Verification method: CLI subprocess fixtures assert exit codes for representative outcomes.
Implementation phase: Phase 1
Source anchors: `cli-app-engineering.md`

ID: `VH-CLI-007`
Normative statement: In non-TTY or CI contexts, the harness MUST avoid interactive prompts and MUST either use pre-approved policy defaults or fail with a machine-readable explanation.
Priority: Critical
Rationale: Headless environments cannot tolerate hanging approval or input flows.
Runtime events: `approval.requested`, `policy.decision_made`, `run.failed`
OpenTUI visibility: Not applicable in non-TTY mode, but replay should show why interaction was unavailable.
CLI/JSON behavior: JSON mode should clearly indicate that approval could not be collected interactively.
Security/redaction behavior: Failure explanations should not expose masked approval payloads.
Failure modes: CI jobs hang waiting for input; background runs silently auto-approve unsafe actions.
Verification method: Non-TTY fixtures prove promptless behavior under approval-required conditions.
Implementation phase: Phase 1
Source anchors: `cli-app-engineering.md`, `safety-guardrails-and-governance.md`

ID: `VH-CLI-003`
Normative statement: OpenTUI views MUST project from event and artifact state rather than owning hidden authoritative state of their own.
Priority: Critical
Rationale: The UI should remain inspectable and replayable, not become a second control plane.
Runtime events: All event families
OpenTUI visibility: All panes subscribe to projected state derived from events.
CLI/JSON behavior: Replay and JSON exports should be able to represent the same facts the TUI displays.
Security/redaction behavior: Projection logic must honor the same masking and payload-state semantics across surfaces.
Failure modes: TUI displays details that cannot be reconstructed in replay or audit export.
Verification method: Projection tests compare live and replayed state for equivalence on shared facts.
Implementation phase: Phase 5
Source anchors: `visible-agent-harness.md`, `agentic-harness-system-design-session.md`

ID: `VH-CLI-004`
Normative statement: The default operator experience MUST use progressive disclosure: concise live summaries first, expandable detail for prompt, context, tool I/O, policy, and verification domains.
Priority: High
Rationale: A visible harness should be inspectable without becoming unusably noisy.
Runtime events: `prompt.assembled`, `tool.called`, `policy.decision_made`, `verification.*`
OpenTUI visibility: Summary panes with drill-down inspectors.
CLI/JSON behavior: Human mode defaults to concise notices; debug/replay expose more detail without changing the underlying facts.
Security/redaction behavior: Expanded detail remains governed by masking and access rules.
Failure modes: Default output is too noisy to use, or too sparse to trust.
Verification method: UX review fixtures cover summary and expanded states for the same event set.
Implementation phase: Phase 5
Source anchors: `visible-agent-harness.md`, `cli-app-engineering.md`

ID: `VH-CLI-005`
Normative statement: The operator surface SHOULD provide explicit panes or views for audit trail, approval history, verification evidence, and current policy mode, because those are core trust surfaces rather than optional debug views.
Priority: Medium
Rationale: In a visible harness, trust-critical information must be easy to inspect.
Runtime events: `approval.*`, `verification.*`, `policy.*`, `tool.*`
OpenTUI visibility: Dedicated or clearly grouped views for each trust domain.
CLI/JSON behavior: Replay and export summaries should expose the same domains in textual form.
Security/redaction behavior: Trust views should explain when details are masked or summarized.
Failure modes: UI emphasizes chat aesthetics while burying the operational truth.
Verification method: View inventory review confirms trust domains are first-class.
Implementation phase: Phase 5
Source anchors: `safety-guardrails-and-governance.md`, `observability-and-llmops.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/cli-applications/cli-app-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-system-design-session.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/observability-and-llmops.md`
