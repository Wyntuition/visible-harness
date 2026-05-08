# Context And Prompt Visibility

## Purpose

This document defines how the harness assembles model context and how that process stays visible to the operator.

The goal is not to expose inaccessible chain-of-thought. The goal is to expose operational context facts:

- what was included
- what was omitted
- what was summarized
- what was compacted
- what file ranges were actually read
- what token budgets were consumed

## Context Layers

Recommended prompt assembly order:

1. stable runtime instructions
2. tool and MCP schemas relevant to the turn
3. policy mode and autonomy settings
4. current task input
5. recent event and memory summaries
6. retrieved context and artifact handles
7. current tool results that still matter

## Context Ledger

The harness should maintain a context ledger that records:

- section name
- inclusion reason
- token estimate
- source handle
- redaction state
- whether the content is raw, summarized, or referenced by handle

## File-Read Boundaries

Large codebase exploration is a critical coding-agent behavior. The harness should never pretend a whole file was read when only a slice was read.

The operator must be able to tell:

- path
- offset/range read
- total known length when available
- omitted leading or trailing ranges
- why the range was limited

## Compaction And Tool-Result Clearing

Context management should happen before the window is full.

Allowed context-management actions:

- summarize earlier conversation segments
- clear old tool-result bodies while preserving references
- move large artifacts out of band and leave handles
- compact older turns into a visible summary

Disallowed behavior:

- silent truncation
- silent file-range omission
- silent dropping of prior user decisions

## Normative Requirements

ID: `VH-CTX-001`
Normative statement: The harness MUST emit a visible prompt-assembly record for every model call, including section names, source categories, and token-budget estimates.
Priority: Critical
Rationale: Operators need to understand what the model actually saw, not what developers intended it to see.
Runtime events: `prompt.assembled`, `context.injected`
OpenTUI visibility: Prompt inspector should show layered sections, counts, and handles.
CLI/JSON behavior: Debug and JSON replay outputs must expose the assembled-section summary.
Security/redaction behavior: Secrets may be masked, but masked sections must still appear with reason and source category.
Failure modes: Prompt assembly is invisible; debugging requires reading code instead of runtime facts.
Verification method: Fixture model calls produce stable prompt-assembly summaries.
Implementation phase: Phase 2
Source anchors: `visible-agent-harness.md`, `context-and-prompt-engineering.md`

ID: `VH-CTX-002`
Normative statement: The harness MUST maintain a context ledger that records whether each context contribution is raw, summarized, referenced by handle, or omitted.
Priority: High
Rationale: A visible harness needs a durable explanation of how context pressure was managed.
Runtime events: `context.injected`, `context.compacted`, `context.cleared`
OpenTUI visibility: Context pane should show the ledger with per-section state.
CLI/JSON behavior: Replay and JSON views must preserve ledger entries.
Security/redaction behavior: Ledger metadata should survive even when payloads are redacted.
Failure modes: Operators cannot tell what was compacted or why a missing fact disappeared.
Verification method: Context-management fixtures show ledger evolution over multiple turns.
Implementation phase: Phase 2
Source anchors: `agentic-harness-engineering.md`, `agentic-memory-systems.md`

ID: `VH-CTX-003`
Normative statement: The harness MUST emit a `context.file_read_boundary` event whenever a file read is partial, offset-limited, truncated, summarized, or otherwise incomplete.
Priority: Critical
Rationale: Silent partial reads are a major source of coding-agent misunderstanding and false confidence.
Runtime events: `context.file_read_boundary`
OpenTUI visibility: File-read details should show path, range read, omitted ranges, and reason.
CLI/JSON behavior: JSON and replay outputs must carry the boundary metadata.
Security/redaction behavior: File path may be shown while sensitive file contents are masked or summarized.
Failure modes: Agent reports conclusions as if it saw a whole file when it only saw a slice.
Verification method: Large-file fixtures prove boundary events are emitted before model use.
Implementation phase: Phase 2
Source anchors: `visible-agent-harness.md`, `context-and-prompt-engineering.md`

ID: `VH-CTX-004`
Normative statement: Context compaction MUST be operator-visible and MUST identify what was compacted, what summary replaced it, and whether any decisions were preserved as explicit anchors.
Priority: Critical
Rationale: Compaction is necessary, but invisible compaction destroys trust and makes debugging impossible.
Runtime events: `context.compacted`
OpenTUI visibility: Timeline and context pane should show compaction notices and preserved anchors.
CLI/JSON behavior: Human mode should emit a notice on stderr; replay exports should preserve compaction metadata.
Security/redaction behavior: Summaries should be redacted consistently with the original source content.
Failure modes: Earlier decisions disappear silently; operator has no idea the run lost detail.
Verification method: Long-run fixtures trigger compaction and preserve visible metadata.
Implementation phase: Phase 2
Source anchors: `visible-agent-harness.md`, `agentic-harness-engineering.md`, `context-and-prompt-engineering.md`

ID: `VH-CTX-005`
Normative statement: The harness SHOULD keep large tool outputs and large artifacts out of the main prompt by default and reference them by handles with explicit summaries.
Priority: High
Rationale: This reduces context rot while preserving recoverability and visibility.
Runtime events: `artifact.created`, `context.injected`
OpenTUI visibility: Context and artifact panes should show the handle and injected summary.
CLI/JSON behavior: Replay output should link prompt summaries to artifact handles.
Security/redaction behavior: Artifact contents can be governed independently from summaries and handles.
Failure modes: Prompt bloats with raw output, cost and quality degrade, and replay becomes noisy.
Verification method: Fixtures with large tool output show handle-based injection rather than raw prompt stuffing.
Implementation phase: Phase 2
Source anchors: `agentic-harness-engineering.md`, `agentic-memory-systems.md`

## Source Anchors

- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/context-and-prompt-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-harness-engineering.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/agentic-memory-systems.md`
- `/home/wyn/dev/apps/learning-fleet/library/agent-systems/decisions/visible-agent-harness.md`
