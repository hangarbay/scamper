# Threadline

**Local-first event bus and session-resumption layer for coding agents** | *SCAMPER: Combine durable agent mailboxes with resumable chat sessions and rearrange coding work into event-driven specialist handoffs.*

## Customer and problem

Software developers and small engineering teams increasingly use multiple coding agents or harnesses for implementation, review, and testing. They need these roles to hand work to one another asynchronously, but a message queue alone cannot continue the implementer's existing chat. Review comments and test failures may arrive after a process exits, while restarting a chat can lose the original conversation and decisions. Hosted agent factories can also be a poor fit when teams want repository work and orchestration to remain on their own machines.

## The offer

Threadline is a local-first coordinator that connects coding harnesses through durable, named inboxes and an event log. A developer starts an implementation session for an issue; Threadline records the harness's session identifier and working directory, then routes review requests, human comments, and test results to the appropriate role. When feedback arrives, an adapter resumes the same author chat where the harness supports it. Separate reviewer and tester agents can run in isolated worktrees or sandboxes and return structured findings. The author revises, the review and test cycle repeats, and a human approves the merge before Threadline starts the next issue in a fresh session.

The coordinator is a local binary and keeps messages, workflow state, and session metadata on the developer's machine by default. Harness adapters use documented session APIs or CLI commands where available and report capabilities explicitly. If a harness cannot resume a session, Threadline starts a new one with a traceable handoff bundle containing the task, prior decisions, branch/worktree, comments, and test results; it must not claim that this is the original conversation. A mailbox delivers work but does not itself guarantee that a harness can resume, and Threadline does not silently commit or merge changes.

## First execution

Interview 8-12 developers who use more than one coding agent or run multi-round code review. Prototype a local coordinator with a durable SQLite event log, named inboxes, acknowledgements, and one adapter for a harness with a supported resume mechanism. Demonstrate one issue moving through author, independent reviewer, tester, feedback-to-same-session, repeated review, and human-approved merge. Record session IDs and event history so interrupted coordinators can recover without duplicate work. Use a disposable repository and isolated worktrees; test process restarts, duplicate deliveries, stale comments, harness timeouts, and a reviewer or test agent failing. Compare against manually copying findings between chats, measuring lost context, intervention time, and successful resumption. Add other harnesses only after verifying their real APIs and permissions.

## Path to monetization

Begin as an open-source local developer tool and test willingness to pay for dependable harness adapters, workflow templates, and team policy features. Potential team offerings include shared event history, role-based approvals, audit export, and optional self-hosted coordination across machines. Keep repository content and messages local by default; any hosted relay, telemetry, or model-provider connection must be explicit and opt-in.

## Riskiest assumption to test

Can a local event coordinator reliably resume the same chat across useful coding harnesses and reduce multi-agent handoff friction enough that developers adopt it, despite differences in session APIs, permissions, and lifecycle behavior?

## SCAMPER exploration

**Starting point:** coding harnesses already support individual chat sessions, while message brokers and agent mailboxes deliver asynchronous work. **Combine** those primitives with harness adapters that preserve session identity; **rearrange** a coding task into durable implementation, review, test, and approval events rather than one long chat or manual prompt-copying loop. The distinct value depends on real session resumption, not merely relaying messages.

## Sources

- [AgentBus](https://github.com/jahwag/agentbus), durable mailbox primitive for cooperating agents.
- [MCP Agent Mail](https://github.com/Dicklesworthstone/mcp_agent_mail_rust), messaging and coordination tools for coding-agent teams.
- [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream), durable messaging substrate.
- [GitHub Agentic Workflows](https://github.github.com/gh-aw/), event-triggered agent workflows.
- [Strands Factory](https://github.com/strands-agents/devtools/tree/main/strands-factory), event-driven agent software-factory reference, oriented around AWS infrastructure.
