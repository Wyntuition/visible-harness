# Harness Runtime

## Purpose

This document defines the top-level runtime contract for a single visible-harness run.

The runtime is responsible for:

- accepting work
- assembling context
- delegating to model and tool boundaries
- enforcing budgets and policy
- requiring verification before success
- emitting append-only events for every material fact

## Runtime Shape

The runtime should be a small explicit state machine rather than an implicit prompt loop.

```mermaid
stateDiagram-v2
    [*] --> accepted
    accepted --> preparing
    preparing --> planning
    planning --> acting
    acting --> awaitingApproval
    awaitingApproval --> acting
    acting --> verifying
    verifying --> completed
    verifying --> failed
    accepted --> cancelled
    preparing --> failed
    planning --> failed
    acting --> failed
    awaitingApproval --> cancelled
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

## State Definitions

- `accepted`: run request is valid and has a `run_id`
- `preparing`: runtime gathers config, policy mode, model route, and prompt context inputs
- `planning`: runtime decides the next step or agent/tool action
- `acting`: runtime is calling the model, tools, MCP clients, or internal projectors
- `awaitingApproval`: runtime is blocked on a human decision for a guarded action
- `verifying`: runtime is checking evidence and deterministic outcomes
- `completed`: run may report success
- `failed`: run is terminal with failure details
- `cancelled`: run is intentionally stopped

## Run Envelope

Every run should have:

- `run_id`
- `session_id`
- `requester`
- `objective`
- `requested_mode`
- `policy_mode`
- `budget_envelope`
- `environment_scope`
- `created_at`
- `prompt_version`
- `policy_version`

## Normative Requirements

ID: `VH-RT-001`
Normative statement: The runtime MUST implement a finite, explicit run state machine with named transitions for acceptance, preparation, planning, acting, approval wait, verification, completion, failure, and cancellation.
Priority: Critical
Rationale: Explicit states make the harness auditable, replayable, and easier to harden than an opaque reasoning loop.
Runtime events: `run.accepted`, `run.state_changed`, `run.cancel_requested`, `run.completed`, `run.failed`
OpenTUI visibility: Status line and timeline must show current state and previous transitions.
CLI/JSON behavior: JSON mode must expose the current state and terminal outcome; stderr should show state changes in human mode.
Security/redaction behavior: State transitions must not depend on hidden provider internals.
Failure modes: Silent hangs, impossible-to-debug loops, unverifiable completion paths.
Verification method: State-machine fixtures cover all legal transitions and reject illegal ones.
Implementation phase: Phase 1
Source anchors: `agentic-harness-engineering.md`, `agentic-harness-system-design-session.md`

ID: `VH-RT-002`
Normative statement: Every run MUST carry a budget envelope covering at least max steps, max input tokens, max output tokens, max wall-clock duration, and max cost.
Priority: Critical
Rationale: Budget ceilings are both safety controls and operational guarantees.
Runtime events: `run.accepted`, `budget.updated`, `budget.threshold_reached`, `run.failed`
OpenTUI visibility: Budget pane should show current usage and thresholds by step, time, and cost.
CLI/JSON behavior: JSON summaries must include consumed versus allowed budgets.
Security/redaction behavior: Budget enforcement must trigger before unsafe runaway behavior, not after post hoc analysis.
Failure modes: Infinite loops, cost burn, sessions that never terminate.
Verification method: Fixture runs intentionally exceed each budget and prove deterministic stop behavior.
Implementation phase: Phase 1
Source anchors: `agentic-harness-engineering.md`, `observability-and-llmops.md`

ID: `VH-RT-003`
Normative statement: The runtime MUST classify terminal failures at minimum as `transient`, `persistent`, `policy_blocked`, `verification_failed`, `budget_exhausted`, `cancelled`, or `fundamental_impossibility`.
Priority: High
Rationale: Clear failure classes improve retry behavior, UX, and audit usefulness.
Runtime events: `error.classified`, `run.failed`
OpenTUI visibility: Failure views should show class, cause chain, and recommended next action.
CLI/JSON behavior: Exit codes and machine-readable outcomes must distinguish failure classes.
Security/redaction behavior: Raw secrets or credentials in provider/tool errors must be masked before display.
Failure modes: Misleading retries, user confusion, policy blocks misreported as model failures.
Verification method: Failure fixtures map representative cases to expected classes.
Implementation phase: Phase 1
Source anchors: `agentic-harness-engineering.md`, `cli-app-engineering.md`

ID: `VH-RT-004`
Normative statement: The runtime MUST require a verification phase before any successful terminal outcome, unless an explicit recorded skip rule allows success without deterministic verification.
Priority: Critical
Rationale: The harness exists to prevent success-by-assertion.
Runtime events: `verification.started`, `verification.passed`, `verification.failed`, `verification.skipped`, `run.completed`
OpenTUI visibility: Verification pane must show current check set and terminal result.
CLI/JSON behavior: Success output must include verification evidence or a skip reason.
Security/redaction behavior: Verification evidence may be summarized, but the existence of checks cannot be hidden.
Failure modes: Agent claims completion without tests, checks, or supporting evidence.
Verification method: Run fixtures cannot enter `completed` without one of the required verification events.
Implementation phase: Phase 4
Source anchors: `visible-agent-harness.md`, `agentic-harness-engineering.md`

ID: `VH-RT-005`
Normative statement: Cancellation MUST be first-class, operator-visible, and safe, with a bounded shutdown path that restores terminal state and records partial outcomes.
Priority: High
Rationale: A CLI harness must stop predictably under user control without corrupting audit data or leaving the operator blind.
Runtime events: `run.cancel_requested`, `run.state_changed`, `run.cancelled`
OpenTUI visibility: The operator must see whether cancellation is pending, acknowledged, or forced.
CLI/JSON behavior: Interactive mode should surface cancellation progress on stderr; terminal outcome should be machine-readable in JSON mode.
Security/redaction behavior: Partial artifacts created before cancellation should still respect redaction and retention rules.
Failure modes: Stuck shutdown, missing terminal cleanup, loss of audit trail for cancelled runs.
Verification method: Signal-handling fixtures verify graceful cancel and forced termination behavior.
Implementation phase: Phase 1
Source anchors: `cli-app-engineering.md`, `agentic-harness-engineering.md`

## Notes

- The runtime is allowed to delegate work to model/tool/MCP boundaries.
- The runtime is not allowed to hide important lifecycle facts from the event log.
- The runtime should stay small enough that later implementations can keep it readable.

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-system-design-session.md`
- `/home/wyn/dev/apps/learning-fleet/library/cli-applications/cli-app-engineering.md`
