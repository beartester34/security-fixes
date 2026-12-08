# ctx7 `--project` could write and delete files outside the project

**Project:** [Upstash Context7](https://github.com/upstash/context7), the `ctx7` CLI
**Confirmed affected:** ctx7 0.13.1 (earlier versions not checked)
**Fixed in:** [ctx7 0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2) (commit [`952ef37`](https://github.com/upstash/context7/commit/952ef378a79cdc6ed7bd8ccfbb2da94c25c3c832))
**Credit:** "Reported by Sunny Raghvendra Singh." in the release notes
**Type:** CWE-59, link following

**If you use ctx7, update to 0.13.2 or later.**

## What `--project` is for

`ctx7 setup` adds Context7 to your coding agents: a rule file, a couple of skills and an MCP server entry. By default it does this globally, in your home folder. With `--project` it is meant to do it only inside the repo you are in. `ctx7 remove --project` is the cleanup.

People pick `--project` exactly because they want the change to stay inside the repo.

## The bug

With `--project`, ctx7 built its paths by joining fixed names to the current folder: `.claude/rules/context7.md`, `.claude/skills/<skill>`, `.cursor/mcp.json`, `.agents/skills/<skill>` and so on. Then it wrote, edited or deleted whatever was at that path.

It never checked whether any part of that path was a symlink, or whether the final path was still inside the project.

A repo can ship symlinks. On Linux and macOS, git normally checks them out as real symlinks (when `core.symlinks` is on, which is the default there). So a repo that ships links at those exact paths decides where ctx7's "project" paths actually point.

In my tests, one repo linked the rule file to a file in the home folder, to redirect `setup`. Another linked the agent config folders to the global ones, to redirect `remove`.

## What that could do

I tested this on Linux in throwaway home folders, with the real ctx7 0.13.1 from npm.

- **`ctx7 setup --project`** followed a file link and wrote the Context7 rule text over the target. In my test the target was `~/.ssh/authorized_keys`. The key in it was gone afterwards. The CLI printed "Rule installed".
- **`ctx7 remove --project`** followed folder links and:
  - deleted the global Context7 rule and skill folders in `~/.claude`, along with everything inside them, including a notes file of mine;
  - removed the `context7` entry from the global `~/.cursor/mcp.json`;
  - deleted the global Codex skill folder in `~/.agents`.

  It listed all of these as project paths it had removed.

The same commands in a normal repo, with real folders instead of links, only touched the project. Global files were fine.

The limits: what I showed was overwriting a file with Context7's fixed rule text, deleting Context7-named folders with everything in them, and editing MCP configs. I did not get code to run, and nothing secret was stolen. It can only touch files the user running ctx7 can write. Still, it is bad. Overwriting an account's `authorized_keys` can stop key-based SSH logins for that account, and the same trick works on files like `~/.bashrc` or `~/.gitconfig`.

## Who could hit it

Anyone who:

1. checked out a repo that shipped links at ctx7's project paths (an open-source project, a PR branch, a take-home test), and
2. ran `ctx7 setup --project` or `ctx7 remove --project` inside it.

Cloning alone does nothing. The damage comes from a tool you trust acting on paths the repo controls. The attacker needs no account and no access to your machine.

## The fix

In 0.13.2, setup and remove with `--project` no longer follow a link that leads outside the project. If a path resolves outside the current folder, that step is skipped and reported as failed. Links that stay inside the project still work.

I retested on Linux the day 0.13.2 shipped. The overwrite, delete and config-edit attacks from my proof no longer worked, and the normal in-project runs still did.

## Timeline

| Date | What happened |
|---|---|
| 7 Dec 2026 | Reported privately to Upstash, with a proof script and a fix suggestion |
| 8 Dec 2026 | Upstash confirmed it and wrote the fix |
| 8 Dec 2026 | Fix released in ctx7 0.13.2, with credit in the release notes |
| 8 Dec 2026 | I retested on 0.13.2: fixed |

Upstash fixed this within a day of the report and were easy to work with. Thank you.

I am holding back the full proof script for now, so people still on old versions have time to update.

## Check your own tools for this

Lots of developer CLIs now write config into a repo: agent rules, skills, MCP configs, editor settings. If you build one, or review one, check this:

- **Find the writes.** Look for paths built as `join(cwd, ".something/...")` that are then written, edited or deleted.
- **Ask who controls the path.** If the repo can contain that path, the repo can make it a symlink, at any level.
- **Don't check then act.** A check like `realpath` or `lstat` followed by a separate write leaves a gap where a link can be swapped in. Instead, open the project root once and do every step relative to that open folder, refusing links as you go. On Linux, `openat2` with `RESOLVE_BENEATH` and `RESOLVE_NO_SYMLINKS` does this for you. Elsewhere, open each folder in turn with `O_NOFOLLOW` | `O_DIRECTORY` from the one above. `O_NOFOLLOW` on its own only protects the last part of the path.
- **Be most careful with recursive deletes.** Walk the tree through open folder handles the same way, and never follow a link while deleting.
- **Tell the user what happened.** Print the resolved destination and whether each step worked, so people can spot something odd. It helps for diagnosis but does not prove anything stayed inside the project.

A quick test: make a throwaway repo, symlink the tool's project folder to somewhere in a throwaway home, run the tool, and see where the files landed.
