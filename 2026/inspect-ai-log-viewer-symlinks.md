# Inspect's log viewer followed symlinks out of its log directory

**Project:** [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) (`UKGovernmentBEIS/inspect_ai`), the UK AI Security Institute's LLM evaluation framework; security reports go to Meridian Labs
**Affected:** reproduced on 0.3.294 and the `main` branch of 2 Dec 2026; earliest affected version not established
**Fixed in:** [0.3.296](https://pypi.org/project/inspect-ai/0.3.296/), released 9 Dec 2026 (fix PR [#6912](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6912))
**Advisory:** none; Meridian Labs keep advisories for their most critical issues and fixed this as a public PR
**CVE:** none
**Credit:** named in the description of #6912
**Type:** CWE-59, link following

**If you serve a shared or copied-in log directory with `inspect view`, upgrade to 0.3.296 or later.**

## The bug

`inspect view` serves the eval logs in one directory, and its download and delete routes are meant to stay inside that directory. The check refused `..` and compared path prefixes, but never resolved symlinks.

So if `<log_dir>/alias` was a symlink to a folder somewhere else, `<log_dir>/alias/secret.txt` passed the check. The download route returned the outside file's contents, and the delete route deleted it. Asking for the same file by its real path was correctly refused.

## What that could do

This worked on the default setup: the standalone viewer on `127.0.0.1:7575`, no sign-in.

The catch is that someone has to be able to put a symlink inside a local log directory the viewer serves. Log directories on remote filesystems were not affected. That's realistic for a team log directory several people write to, or one that receives copied or extracted log folders. Anyone who could then reach the viewer could read or delete files outside it with the viewer's own access.

Inspect's security policy lists path traversal in the log viewer as in scope.

## The fix

The viewer now resolves symlinks before checking that a path is inside the log directory, for both download and delete.

There's still a small gap between checking a path and opening it, so a symlink swapped in at the right moment could still slip through. Meridian Labs treat no-follow opens as follow-up hardening.

## Timeline

| Date | What happened |
|---|---|
| 2 Dec 2026 | Reported privately to Meridian Labs' security address, with a proof on 0.3.294 |
| 2 Dec 2026 | Confirmed |
| 8 Dec 2026 | Fix merged in #6912 with credit |
| 9 Dec 2026 | 0.3.296 released; Meridian Labs said the details no longer need to stay private |

## Check your own code for this

- **Resolve before you compare.** A prefix check on the path the user sent proves nothing if any part of it is a symlink. Resolve both the root and the target with `realpath()`, then check containment by path components (for example `os.path.commonpath`), not by string prefix, since `/logs-old` starts with `/logs`.
- **Then close the race.** Even after resolving, a link can be swapped in between the check and the use. `O_NOFOLLOW` only protects the last component of a path; to cover every directory on the way, open relative to a trusted directory handle (on Linux, `openat2` with `RESOLVE_BENEATH` or `RESOLVE_NO_SYMLINKS`). Deletes need the same care: checking an opened file doesn't protect a later delete by pathname, so delete relative to the directory handle too.
- **Reads and deletes both need strict containment.** One leaks data, the other destroys it; which is worse depends on what's in reach.
- **Think about who can write into the directory you serve.** Shared and copied-in folders are where symlinks come from.
