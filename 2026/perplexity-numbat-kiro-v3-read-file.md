# Perplexity numbat: Kiro v3 file reads skipped file.read rules

**Project:** [perplexityai/numbat](https://github.com/perplexityai/numbat)
**Fix:** [PR #122](https://github.com/perplexityai/numbat/pull/122), merged to `main` on 17 Dec 2026 (merge commit `5a98c4b`)
**Type:** detection / enforcement gap in an agent security hook
**Status:** fixed on `main`

## What numbat does

numbat runs as a hook in front of AI coding agents. Before the agent runs a tool, numbat gets the tool call, turns it into an event (for example `file.read` with a `file_path`) and checks it against rules. A matching rule records a finding. In enforce mode (`--enforce`), a matching rule with `enforce: true` denies that tool call; on Kiro the deny is exit code 2.

## The bug

Kiro's v3 engine sends its file-read tool to hooks as `read_file` with a `path`. numbat's Kiro mapping (`portableToolFamily` in `internal/hook/hook.go`) only knew the 2.x read names, `fs_read` and `read`. So a v3 read fell through to a generic `tool.call` event with no `file_path`.

On a Kiro v3 host that meant:

- `file.read` rules didn't match the agent's file reads, including the built-in `secrets.agent_read_env`
- an operator rule with `enforce: true` on `file.read` didn't deny the read

The other v3 tools I captured (`fs_write`, `str_replace`, `execute_bash`) were already mapped. Only reads were missed.

I checked it end to end with Kiro CLI 3.9.0 in v3 mode. With numbat installed in enforce mode and a rule on `.env` reads, I gave Kiro an ordinary debugging task that never mentioned `.env`. It read `app.py`, then read `.env` through `read_file`, and used a value from it in its answer. The findings file stayed empty. This was an ordinary task, not an attack: I didn't show an attacker making the agent do the read.

I also replayed the captured payloads straight into the hook, with an enforce rule on `.env` reads:

| Hook replay payload | v0.3.0 and `main` before the fix | With the fix |
|---|---|---|
| v3 `read_file`, path `/work/.env` | exit 0, no finding | exit 2, deny |
| 2.x `fs_read`, one operation on `/work/.env` | exit 2, deny | exit 2, deny |
| v3 `read_file`, path `/work/README.md` | exit 0 | exit 0 |

## The fix

One added case in the Kiro mapping: `read_file` now counts as a file read, like `fs_read`. The existing read branch already takes the path from `path`, so nothing else had to change.

The PR also added:

- a case with the captured v3 payload in the existing `TestNewAgentToolMapping`
- a new CLI test, `TestKiroReadToolEnforcement`, which runs the hook with an enforce rule on `.env` and checks that v3 and 2.x reads are denied and a v3 read of an unprotected file is allowed
- an update to the Kiro row in `docs/agent-coverage.md`

Both tests fail on the old code and pass with the fix.

Not covered here: I didn't test Kiro IDE. For the 2.x shape, numbat still checks only the first non-empty path in `operations[]`, which I flagged in the PR as a separate change.

## Follow-up

The maintainers have opened [PR #127](https://github.com/perplexityai/numbat/pull/127) (open, not merged yet). It maps five more Kiro v3 tools: `fs_append` to a file write, `delete_file` to a file delete, `execute_pwsh` to command execution, and `web_fetch` and `remote_web_search` to network indicators. It's tested with synthetic mapping tests. It thanks #122 for the `read_file` fix and leaves that fix where it is.

## Why it matters

A security hook's rules only fire on the event types it maps tools to. When an agent renames a tool between versions, the renamed tool can drop to a generic event and its rules stop matching, with no error. Here that meant `.env` reads on Kiro v3 went unflagged and unblocked. The defence is to capture real payloads from each agent version you support and test that the rules fire on them.
