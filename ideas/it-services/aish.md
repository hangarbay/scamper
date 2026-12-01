# aish

**A workspace-scoped terminal environment for AI agents** | *SCAMPER: Combine persistent terminal sessions with an explicit filesystem boundary and an MCP interface.*

## Customer and problem
The primary customer is an individual software developer who runs coding agents from a terminal in a repository and wants the agent to edit that project without being able to modify unrelated files in their home directory. A concrete case is asking Crush to update a service and run its tests while ensuring it cannot overwrite `~/.ssh/config`, edit a sibling repository, or change shell startup files. Today, a developer often has to trust the agent client's broad host permissions or manually review every file operation; a project-local instruction is not an enforceable security boundary.

A second use case is a maintainer asking an agent to inspect an untrusted pull request, reproduce a bug, or run project scripts. A malicious prompt or script may try to read credentials, write outside the checkout, or spawn another process to escape a command allowlist. The maintainer needs a clear boundary around the checkout, including subprocesses and MCP calls, not just a promise from the model.

## The offer
aish is an open-source launcher for running an existing AI coding client with the current directory as its fixed workspace root. For example, a developer enters `/work/api` and runs `aish crush`; Crush can inspect and edit files under `/work/api`, but attempts to modify `/work/web`, `/work/api-secrets`, or `~/.ssh/config` are denied. The root is canonicalized at launch and cannot be widened by `cd`, `..`, absolute paths, nested aish sessions, project configuration, or model instructions.

aish provides an MCP server for bounded file and session operations and does not expose a general-purpose shell tool to the model. Its target guarantee is that the agent cannot write outside the launch directory. Reads outside the root should also be denied by default, except for explicitly documented operating-system resources required to start the client. The user starts and controls the session; aish does not restrict actions the user performs outside the agent session.

## Explicit use cases and boundary behavior

| User action or agent request | aish behavior |
| --- | --- |
| Start `aish crush` from `/work/api`, then edit `src/server.go` | Allow the read and write because the target is inside `/work/api`. |
| Write `../web/README.md` or `/work/web/README.md` | Deny because the resolved target is outside the launch root. |
| Write `/work/api/../../.ssh/config` | Deny after canonical resolution; lexical prefix checks are not sufficient. |
| Write through `/work/api/output` when it is a symlink to `/work/web` | Deny the escape; do not follow or create links that redirect writes outside the root. |
| Rename an in-root file to an outside path, apply a patch, or create a temporary file | Apply the same boundary check to both source and destination and to every intermediate operation. |
| Change directory and then request a write | Keep the original root `/work/api`; changing the process working directory does not change authority. |
| Start nested `aish` from `/work/api/subdir` | Inherit `/work/api`; the child cannot reset the root to gain access elsewhere. |
| Ask the model to run `bash`, `zsh`, or an allowed tool that launches a child process | Do not offer arbitrary execution by default. If command execution is enabled, sandbox the executable and all descendants at the OS level; a command allowlist alone is not confinement. |
| Attempt to write outside the root using an MCP tool, a race against symlink validation, or an inherited file descriptor | Reject the operation or prevent the capability from being inherited; test race resistance and descriptor handling explicitly. |
| Run on a platform without a sandbox that can confine arbitrary child processes | Keep bounded MCP file operations available, but disable arbitrary command execution and state the limitation clearly. |

MCP paths are resolved against a canonical launch root. Validation and filesystem access must be race-resistant, including symlinks, renames, temporary files, patch application, and directory creation. The agent must not inherit writable file descriptors or helper processes that can modify paths outside the root. The host user remains outside the agent boundary and can inspect or stop the session.

## Configuration
`aish` can optionally read `~/.aishrc` for user-level defaults, with a project-level `.aishrc` for non-security workspace preferences. Use a small declarative TOML format rather than shell code, so loading configuration cannot execute arbitrary commands. For example:

```toml
[session]
client = "crush"

[mcp]
server = true

[commands]
execution = "disabled"
```

The launch directory remains the enforced workspace root regardless of configuration. Project configuration cannot widen filesystem access, grant new capabilities, or enable command execution. A user-level setting may enable a command sandbox only when the selected OS backend can confine the process tree; command-name allowlists do not provide this guarantee.

## First execution
Prototype `aish crush` from a disposable checkout and verify the use cases above: in-root edits succeed; writes to a sibling checkout, the home directory, or paths reached through `..` and symlinks fail; renames, patches, temporary files, and nested sessions preserve the same root. Then test adversarial MCP requests, concurrent symlink swaps, inherited descriptors, and attempts to start shells or child processes. Keep command execution disabled until a platform-specific OS sandbox has demonstrated that a process and all descendants cannot write outside the checkout. Interview developers who use coding agents, measure which denied attempts are expected versus disruptive, and publish the exact tested platform limits before making security claims.

## Riskiest assumption to test
Can developers complete routine repository tasks through MCP while aish reliably denies every write outside the launch directory, including indirect writes and subprocess attempts, and can each supported OS enforce that boundary without making the workflow unusable?
