# Review Loop

**A Charmbracelet TUI where agent changes and human review live side by side** | *SCAMPER: Combine a terminal-native change viewer with any coding harness and make review feedback the next input to the agent.*

## Customer and problem
Software developers using coding agents need to inspect generated changes, explain what is wrong, and ask for targeted revisions. Today, the agent's terminal or chat, the diff viewer, and task notes are often separate. Developers copy context between them, comments lose their connection to the exact change, and each review round risks becoming a fresh prompt rather than a continuous collaboration.

## The offer
Review Loop is a full-screen terminal application built with Charmbracelet's Go tooling, including Bubble Tea for interactive state and Lip Gloss for layout and styling. Its panes bring together the task and harness activity, a navigable file list, and a live diff that refreshes as the working tree changes. A developer selects changed lines or a hunk, leaves an anchored comment, and sends that feedback into the active harness session as its next instruction. The harness revises the code, the diff updates in place, and the developer continues the loop until satisfied or stops the run.

The product is harness-agnostic: it connects to tools such as Pi, Claude Code, Codex, Gemini CLI, Crush, and OpenCode through provider adapters rather than assuming one model vendor or agent protocol. Prefer documented APIs or structured output where available; use a configurable CLI adapter for harnesses without a stable integration surface. Show each harness's capabilities and limits, and do not imply that every harness supports session resumption, streamed events, or permission controls equally. Comments remain attached to their original lines or hunks as later edits shift the diff, with clear indication when an anchor no longer maps cleanly. Each round preserves the request, comment, agent response, and resulting patch so users can see why a change occurred. The developer remains in control: the agent cannot silently treat review comments as approval, commit, or merge changes, and users can inspect and revert each generated patch. Start with one local repository, a working-tree diff, and explicit permission before running commands or accessing external services.

## Interface sketches

**Main review screen**

```text
┌─ Review Loop ───────────────────── repo: api ───── Claude Code ● ─┐
│ Task: Add retry handling to the payment client                     │
├─ Session ────────────────────────┬─ Changes ────────────────────────┤
│ > Add retries for transient      │ src/payment/client.go  +18 -4    │
│   payment errors                 │                                  │
│                                 │   41  func (c *Client) Pay(...)  │
│ Agent: updating client.go       │   42 -  return c.send(req)       │
│ Agent: running tests            │   42 +  for attempt := 0; ...    │
│                                 │   43 +    resp, err := c.send... │
│                                 │   44 +    if err == nil { ...    │
│                                 │   45 +    if !isTransient(err) { │
│                                 │   46 +      return resp, err     │
│                                 │   47 +    }                      │
│                                 │   48 +  }                        │
│                                 │                                  │
│                                 │   49  }                          │
├─────────────────────────────────┴──────────────────────────────────┤
│ j/k navigate · c comment · enter send feedback · space pause · q quit│
└────────────────────────────────────────────────────────────────────┘
```

**Comment becomes the next harness instruction**

```text
┌─ Review comment ─────────────────── src/payment/client.go:45 ──────┐
│ The final attempt should return its error instead of retrying past  │
│ the configured limit.                                               │
├────────────────────────────────────────────────────────────────────┤
│ [Send to Claude Code]  [Edit]  [Cancel]                             │
└────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─ Session ────────────────────────┬─ Changes ────────────────────────┐
│ Feedback sent to harness         │ Diff refreshes as files change   │
│ Agent: revising retry loop       │ Comment anchor follows the hunk  │
│ Agent: running tests             │                                  │
└──────────────────────────────────┴──────────────────────────────────┘
```

**Harness selection**

```text
┌─ Start session ────────────────────────────────────────────────────┐
│ Repository: ~/work/api                                              │
│ Harness:    [Pi        v]                                           │
│             Claude Code · Codex · Gemini CLI · Crush · OpenCode     │
│                                                                     │
│ Task:       Fix transient payment failures                          │
│                                                                     │
│ [Start]   Harness capabilities vary: session resume, streaming,     │
│           and permission controls depend on the selected adapter.   │
└─────────────────────────────────────────────────────────────────────┘
```

## First execution
Interview 8-12 developers who use coding agents and ask them to walk through a recent generated change that took multiple review rounds. Build a Bubble Tea prototype with a navigable live diff, line-anchored comments, and a harness adapter interface. Start with one well-supported harness, then add adapters for Pi, Claude Code, Codex, Gemini CLI, Crush, and OpenCode, testing each against its actual session, streaming, and permission capabilities. Test comments on lines that move, disappear, or are rewritten, as well as overlapping agent edits and interrupted sessions. Compare task completion time, context switching, number of prompt restatements, and user confidence against the developer's current editor-plus-chat workflow. Treat command execution, repository permissions, secrets, and recovery from unintended edits as core safety requirements, not later polish.

## Path to monetization
Begin as a local-first developer tool and test whether individual developers will pay for a polished interface, reliable session history, and support for multiple harnesses. If teams show repeat use, explore shared review sessions, policy controls, and auditable agent activity as a team subscription. Keep repository contents and prompts local by default, and make any hosted synchronization or model-provider integration explicit and opt-in.

## Riskiest assumption to test
Does bringing the live diff and anchored human feedback directly into the agent harness materially reduce review friction and increase developer confidence, or do existing editors and coding-agent interfaces already make this loop convenient enough?
