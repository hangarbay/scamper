# Ranch

**A supervised cockpit for terminal coding agents: the sandboxed agent owns nearly the whole screen while a single status line at the bottom surfaces blocked network and filesystem requests, and one keypress allows it live, stages it, or writes it into policy** | *SCAMPER: Combine fence-style OS sandboxing with a Little Snitch-like in-the-moment approval loop, adapted to the terminal, by embedding the live agent PTY (via Charmbracelet's CVT emulator) as the main view instead of bolting a dashboard onto a sandbox; minify the audit footer to one line so the agent, not the wrapper, gets the screen.*

## Customer and problem

Individual developers who run coding agents (Crush, Claude Code, Codex, OpenCode) from their terminal with `--yolo`-style autonomy, plus small teams standardizing on agent guardrails. Today they choose between two bad settings: broad host permissions with per-tool prompts they dismiss reflexively, or an enforced OS sandbox whose policy was guesswork. When a hand-written `fence.json` is too tight, the run dies on an invisible violation and the loop is read-log, edit-config, relaunch, and re-drive the agent back to where it died. Observed pattern (assumption, not yet evidence): sandbox tools see adoption then abandonment when first-run friction outweighs safety confidence.

## The offer

`ranch crush --yolo` launches the agent inside a fence sandbox, rendered full-fidelity in the terminal: the agent's own TUI is emulated by a virtual terminal (charm.land/cvt) fed from a PTY, so raw-mode, alt-screen, and query-response conflicts between two TUIs are handled by the emulator, not by the user. The chrome is exactly **one line**: a persistent status row under the agent showing sandbox state and a rolling summary of blocked requests (kind, target, count), deduplicated by target. It never scrolls the agent off-screen and never grows on its own; when a violation needs attention the line lights up, and a dedicated key (`ctrl-]`) temporarily expands a review panel over the bottom rows for approve/stage/dismiss, collapsing back to the single line when done. Violations are sourced from three feeds: the filtering proxies fence runs in-process, a macOS unified-log monitor for seatbelt denials, and a ranch-owned gate proxy that receives all grey-zone traffic. Approval semantics are honest about the platform: network denials can be allowed live (the gate's decision list is in-process and takes effect on retry); filesystem denials cannot (seatbelt profiles are frozen at exec), so allowing one stages the rule, persists it, and can emit a ready-made `fence.jsonc` so the next run starts already correct. Over time that one line *is* the policy editor.

```
┌──────────────────────────────────────────────┐
│                                              │
│        crush (full PTY, everything else)     │
│                                              │
├──────────────────────────────────────────────┤
│ ⛨ sandboxed · 2 blocked: figma.com ×3  ⌃]   │  ← 1 row, always
└──────────────────────────────────────────────┘
```

## SCAMPER exploration

- **Substitute:** Replace pre-written allowlists with per-run negotiation; replace "sandbox or not" with graduated supervision.
- **Combine:** OS-enforced sandbox + live audit feed + approval UX in one terminal surface; adopt Little Snitch's per-connection grant model for CLI agents.
- **Adapt:** Borrow tmux's prefix/mode separation so the wrapper's keys never fight the embedded agent's keys.
- **Modify:** Minify v1 to network-live-allow plus fs-rule-staging; magnify trust by showing enforcement provenance (seatbelt deny vs proxy deny) per event.
- **Put to another use:** The denial stream doubles as a per-repo dependency probe, usable to pre-seed a project's first policy without extra tooling.
- **Eliminate:** Remove the config-editing round-trip entirely; no separate log file, no relaunch.
- **Reverse:** Instead of the human anticipating needs in config, the sandbox reports needs as they occur and the human answers.

## First execution

Build a thin prototype: fence's Go library in-process, a gate proxy for grey-zone traffic, a PTY + CVT embed of one agent (Crush), a one-line status footer, and an on-demand expand panel with allow-live (network) and stage (fs) actions. Test the hard feasibility assumption first — an embedded TUI driving a nested full-screen agent TUI without input corruption, including paste, resize, and cursor queries. Then have 6-10 developers who already use agents run real tasks for a week and measure: whether violations on a single quiet line are actually noticed and reviewed (vs silently ignored — the failure mode is now neglect, not click-through fatigue), relaunch-free task completion vs plain fence, and whether staged fs rules make their next run visibly smoother. Continue only if in-the-moment approval measurably beats the edit-and-rerun loop.

## Path to monetization

Open-source the local cockpit to earn adoption and audit trust in a security-adjacent tool. Test paid team layers: shared policy packs and approval baselines across machines, async approval handoff (approve from phone while the agent works), and audit history of what was allowed when. Individual tier could be a paid hosted sync of per-repo policies. Avoid metering the safety mechanism itself; charge for coordination and evidence.

## Riskiest assumption to test

With the UI compressed to one line, do developers still notice and act on violations, or does the compact footer make them invisible and everything runs unsupervised anyway? The trade being tested: screen real estate vs supervisory salience. The failure mode shifts from prompt fatigue to out-of-sight compliance; the design must make the single line genuinely hard to miss (persistent count, state color, wake on new block) and must log what went unreviewed rather than assume attention.

## Validation status

**Unvalidated concept.** Every building block exists as standard tooling (fence's Go API, PTY + CVT embedding, in-process proxies, macOS unified-log monitoring), so this is integration risk, not research risk. Two mechanism constraints are load-bearing and verified in fence's implementation, not marketing: live network allow requires ranch to own grey-zone routing through its own proxy; live filesystem allow is impossible under seatbelt and must ship as staged-policy-with-next-run-effect rather than pretending otherwise.

## Sources

- fence: https://github.com/fencesandbox/fence (Go library, proxy-based network filtering, seatbelt/bubblewrap wrapping, `-m` monitor)
- cvt virtual terminal emulator: https://pkg.go.dev/charm.land/cvt
- Crush agent CLI: https://github.com/charmbracelet/crush
