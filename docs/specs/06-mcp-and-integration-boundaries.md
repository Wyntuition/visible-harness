# MCP And Integration Boundaries

## Purpose

This document defines where `visible-harness` uses `MCP` and where it deliberately does not overfit to bespoke integrations.

The design goal is:

- MCP-native where tool/data interoperability matters
- stable internal runtime contracts where harness control must stay readable
- future-friendly export or server boundaries for enterprise orchestrators

## Boundary Model

```mermaid
flowchart TD
    runtime[HarnessRuntime] --> toolGateway[ToolGateway]
    toolGateway --> mcpClient[MCPClientBoundary]
    toolGateway --> localTools[LocalNativeTools]
    runtime --> exportBoundary[MCPServerOrExportBoundary]
```

## Design Rules

- MCP is the preferred protocol for external tool and data integrations.
- Internal runtime state transitions remain harness-native and event-driven.
- The harness should not require every internal component to become an MCP server.
- The harness should reserve a future MCP server or equivalent export boundary for enterprise orchestration and interoperability.

## Normative Requirements

ID: `VH-MCP-001`
Normative statement: The harness MUST specify MCP as the default integration protocol for external tool and data source connectivity in future implementations.
Priority: Critical
Rationale: MCP reduces custom integration debt and aligns with the emerging tool ecosystem for agents.
Runtime events: `mcp.requested`, `mcp.completed`, `mcp.failed`
OpenTUI visibility: Operator views should distinguish MCP-backed actions from native local tools.
CLI/JSON behavior: JSON exports must record protocol type and integration identity.
Security/redaction behavior: MCP inputs and outputs must follow the same policy, audit, and redaction rules as native tools.
Failure modes: Tool surface becomes a growing pile of bespoke adapters that are hard to govern and replace.
Verification method: Integration-contract review reserves MCP client semantics in tool definitions and event taxonomy.
Implementation phase: Phase 3
Source anchors: `agentic-harness-engineering.md`, `agent-swarms-and-fleets.md`

ID: `VH-MCP-002`
Normative statement: The harness MUST preserve an internal event-driven control plane instead of using MCP as the source of truth for runtime lifecycle, policy, verification, or replay.
Priority: High
Rationale: External integration protocol should not replace the harness's own control and audit model.
Runtime events: `run.*`, `policy.*`, `verification.*`, `mcp.*`
OpenTUI visibility: Runtime state and MCP activity should appear related but distinct.
CLI/JSON behavior: Replay must remain possible even when integrations are unavailable.
Security/redaction behavior: Internal control decisions should not be delegated to opaque third-party protocol behavior.
Failure modes: Runtime truth becomes fragmented across remote tools, making replay and policy enforcement unreliable.
Verification method: Architecture review ensures runtime authority stays with the event log and state machine.
Implementation phase: Phase 3
Source anchors: `agentic-harness-system-design-session.md`

ID: `VH-MCP-003`
Normative statement: The harness SHOULD reserve a future MCP server or equivalent export boundary that can expose run artifacts, approvals, events, and replay metadata to enterprise orchestrators without leaking hidden internal-only data.
Priority: Medium
Rationale: Enterprise ecosystems increasingly expect standards-based orchestration and evidence sharing.
Runtime events: `export.requested`, `artifact.shared`, `audit.export_requested`
OpenTUI visibility: Export actions and resulting shares should be visible in audit views.
CLI/JSON behavior: Headless and JSON modes should support machine-readable export manifests.
Security/redaction behavior: Exported artifacts must be filtered by policy, redaction rules, and sharing scope.
Failure modes: Useful harness data exists but cannot be integrated cleanly into enterprise workflows.
Verification method: Export-boundary schema reserves scoped resource types and access rules.
Implementation phase: Phase 7
Source anchors: `agent-swarms-and-fleets.md`, `visible-agent-harness.md`

ID: `VH-MCP-004`
Normative statement: Any non-MCP custom integration MUST declare why MCP is insufficient, what capability gap exists, and how the custom path preserves equivalent audit, policy, and replay semantics.
Priority: High
Rationale: Exceptions should be conscious, reviewable decisions rather than accidental drift.
Runtime events: `integration.custom_path_used`
OpenTUI visibility: Audit details should show when a custom adapter was used.
CLI/JSON behavior: Exports should identify custom-path usage explicitly.
Security/redaction behavior: Custom adapters must not bypass guardrails or event capture.
Failure modes: Silent protocol fragmentation and inconsistent governance across tools.
Verification method: Exception review documented in implementation artifacts and ADRs.
Implementation phase: Phase 3
Source anchors: `agentic-harness-engineering.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agent-swarms-and-fleets.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
