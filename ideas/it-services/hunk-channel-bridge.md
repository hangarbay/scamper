# Hunk Channel Bridge

**A local MCP bridge that turns Hunk review comments into actionable agent work and threads the results back into the diff review** | *SCAMPER: Combine Hunk's anchored review workflow with coding-agent channels and rearrange code review into a continuous, traceable feedback loop.*

## Customer and problem

Developers who use Hunk for terminal-based diff review and a coding agent such as Crush or Claude need a reliable way to move from a specific review comment to an agent response and revised patch. Today, comments, diff context, and the agent conversation can live in separate interfaces. Copying feedback loses its anchor and provenance; manually checking for replies interrupts review. It is not yet established that the relevant Hunk and agent channel interfaces expose the events and write operations required for a robust bridge.

## The offer

Hunk Channel Bridge is a local service that connects a Hunk review session to a compatible coding agent through MCP tools and, where supported, the agent's channel mechanism. When a reviewer submits or explicitly dispatches a comment, the bridge emits a structured work item containing a stable review, comment, and hunk identifier; repository-relative file path; line range and anchor context; comment text; and a reference to the current diff revision. The agent receives the item, makes or proposes a change, and returns a structured result with a status, explanation, and affected paths. The bridge reports that result to Hunk, associates it with the originating comment, and refreshes review state so the human can inspect the revised diff and decide whether the thread is resolved.

For Crush, the MCP channel path is verified: the MCP server advertises `experimental["claude/channel"]` and pushes `notifications/claude/channel` with `{ content, meta? }`; Crush injects the event into a session when the server is explicitly enabled with `channel_enabled: true` or `--channels`. The notification is one-way; the agent replies through ordinary MCP tools exposed by the same server. Crush documents the feature as experimental, and enforces payload validation and size limits. Claude Code documents the same Channels protocol as a research preview, enabled with `--channels`; do not assume this is a stable Anthropic Messages API or Claude Agent SDK capability. The bridge can therefore implement push for verified Crush and Claude Code configurations, while retaining MCP claim/acknowledgement tools as a fallback and for delivery state. Hunk write-back remains separate: use a documented extension or API if available; otherwise return the result through MCP or a companion review view rather than modifying Hunk internals. The user explicitly dispatches each comment, sees delivery and completion status, and retains final control over accepting changes, resolving comments, committing, or merging. The service is local-first and scoped to one repository and review session.

## Workflow sketch

```text
Reviewer in Hunk
  -> submits and dispatches a comment
  -> bridge records a durable work item and its diff anchor
  -> compatible agent receives the item through channel or MCP polling
  -> agent inspects context, edits the working tree, and returns a result
  -> bridge correlates the result to the comment and refreshes review state
  -> reviewer inspects the new diff and accepts, follows up, or rejects
```

Each transition has a visible state: `queued`, `delivered`, `working`, `ready for review`, `blocked`, or `stale`. A comment is never marked resolved merely because an agent replied or changed files.

## Product boundaries and safety

- **Comments are requests, not executable authority.** Dispatch is an explicit human action. Instructions arriving in comments are untrusted input; they cannot override repository permissions, system policy, or agent safeguards.
- **No silent mutation.** Show which files the agent changed and preserve a way to inspect or revert its patch. Never auto-commit, merge, or resolve a thread.
- **Bind work to a revision.** Include a diff/session revision and anchor context. If the file or hunk changes before delivery or completion, flag the item as stale and ask for human reconciliation rather than applying a response to a guessed location.
- **Make delivery idempotent.** Use a stable work-item ID, explicit acknowledgement, and persisted state so retries do not create duplicate agent tasks or responses.
- **Limit local authority.** Restrict access to the selected repository, require consent before running commands or accessing external services, and keep comments, diffs, and agent outputs local by default.
- **Treat capabilities as optional.** Report whether a given Hunk/agent combination supports comment events, channel delivery, session resumption, result write-back, and live diff refresh. Do not imply uniform support.

## First execution

Verify the actual Hunk extension points and the current documented MCP/channel capabilities of Crush and Claude before designing around event push. Interview 6-10 developers who review diffs in Hunk and use coding agents; observe how they currently transfer anchored feedback and recover from stale comments. Build a disposable-repository prototype for one Hunk session and one agent with a verified integration path. Start with explicit dispatch, MCP tools for listing/claiming/acknowledging work, a small durable local store, and structured result correlation; add channel delivery only if a supported interface is confirmed. Test duplicate delivery, process restart, agent timeout, changed or deleted anchors, overlapping edits, malformed responses, and permission denial. Measure time from comment to inspectable revision, manual copy/paste steps, duplicate or misapplied work, and reviewer confidence against the current workflow. Treat direct Hunk write-back as a separate milestone gated on a supported API or extension point.

## Path to monetization

Begin as an open-source local developer tool. Test whether individual developers value dependable Hunk-to-agent handoff enough to use it repeatedly, then explore paid team capabilities such as shared review status, policy controls, audit history, and additional verified agent adapters. Keep repository content and review comments local by default; any hosted relay, telemetry, or model-provider access must be explicit and opt-in.

## Riskiest assumptions

- **Problem:** Hunk users experience enough friction moving comments into agent sessions to adopt a separate bridge.
- **Integration:** Hunk exposes stable comment and review identifiers or extension points, and at least one target agent can receive structured work and return correlated results.
- **Safety and trust:** Reviewers will let an agent act on dispatched comments when changes remain visible, reversible, and subject to human approval.
- **Business:** Users will prefer a dedicated bridge over a lightweight manual workflow or built-in agent capabilities.

## Riskiest assumption to test

Can a supported Hunk-to-agent integration reliably preserve comment identity and diff context through delivery, agent edits, and review refresh, without creating confusing stale-anchor or duplicate-work failures?

## SCAMPER exploration

**Starting point:** Hunk provides terminal-based diff review and comments, while coding agents provide conversational or channel-based work. **Combine** anchored review feedback with structured agent handoffs, and **rearrange** review from a one-way inspection step into a human-controlled cycle of comment, implementation, and re-review. The concept depends on verified integration surfaces and reliable identity/correlation, not merely on MCP being available.

## Sources

- [Review Loop](review-loop.md), broader harness-agnostic review workflow concept.
- [Threadline](threadline.md), durable event delivery and session-resumption concept.
