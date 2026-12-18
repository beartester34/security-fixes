# Orca: OMP chats ignored the user's MCP server allowlist

**Project:** [stablyai/orca](https://github.com/stablyai/orca) (desktop app, OMP chat launch)
**Fix:** [PR #72586](https://github.com/stablyai/orca/pull/72586), merged to `main` on 17 Dec 2026 (commit `ef338478d7`)
**Type:** a security setting the user turned on was skipped
**Status:** fixed on `main`. As of 18 Dec 2026 no release had it yet; the latest tag, v1.4.313, came out before the merge
**Credit:** `Reported-by:` line in the fix commit and the PR description

## What this is about

Orca is a desktop workspace that runs coding agents. One of them is OMP (oh-my-pi). When you start an OMP chat, Orca reads OMP's MCP server config itself and passes the list of servers to OMP when it opens the session.

OMP has a setting, `mcp.allowedServers`, in its `config.yml`. If the list isn't empty, OMP only loads servers whose names are on it. OMP also loads `.omp/mcp.json` from the repo you open (unless you turn project config off), so a repo server whose name you didn't list gets dropped. The list filters by name: a repo entry using a name you did list still loads.

## The bug

Orca's loader (`readOmpMcpServers` in `src/main/omp/omp-mcp-servers.ts`) already followed OMP's other loading rules: project config on or off (`mcp.enableProjectConfig`), disabled servers, project files before user files. It didn't read `mcp.allowedServers`.

So with an allowlist set, OMP chats started from Orca still got server entries that the allowlist leaves out, including ones from the repo's `.omp/mcp.json`.

For a repo's entries to get through, three things had to be true: project MCP config was on (OMP's default), you had a non-empty allowlist, and you started an OMP chat in Orca in that repo. The person who wrote the repo only needed control of its content. The result: a server whose name wasn't on your allowlist could be connected to your agent chat. If the repo's config used `${VAR}` in that server's URL or headers, the loader filled them in from the environment it was given, so those values went to that server.

OMP loading project MCP config by default is how OMP is meant to work; that part isn't the bug. It only affected people who had set an allowlist.

I checked it on Orca v1.4.310 with OMP 19.6.1 on Linux, and the same code was on `main` at the time. I ran Orca's real loader and a real OMP process with fake values and a local test server. I didn't drive the full Electron app.

## The fix

The loader now reads `mcp.allowedServers`, either nested under `mcp:` or as a dotted `mcp.allowedServers` key (the same two ways it already read `enableProjectConfig`). If the list isn't empty, any server not on it is skipped before the check that keeps the first definition of each name (project files come before user files). If it's empty or missing, nothing changes.

The PR adds two tests: a non-empty allowlist loads only the listed server, and an explicit empty list loads everything as before.

This is a sibling of an earlier Orca fix, [`e903dc9673`](https://github.com/stablyai/orca/commit/e903dc96730bbb27b450d0a9f6ede121db33877e) (21 Nov 2026). There, a malformed or unreadable `config.yml` made Orca ignore `mcp.enableProjectConfig: false` and send the repo's servers anyway. Same loader, different setting.

Until a release has the fix: if you rely on the allowlist, don't start OMP chats in Orca in repos you don't trust, or turn off project MCP config.

## How it was handled

I reported this privately through GitHub. The maintainers confirmed it, merged the fix, and credited me in the commit. Orca's security policy says it publishes advisories only for Critical issues and doesn't request CVEs; non-Critical fixes go out in normal releases with credit in the commit and release notes. So there's no public advisory or CVE for this one.

## Why it matters

If a tool reads another tool's config and acts on it, it has to apply all of that tool's settings that limit what gets loaded, not just the ones it already knew about. Here Orca copied OMP's loading rules but missed the allowlist, so the setting quietly stopped working inside Orca. If you build something like this, list every one of the other tool's switches that limit what loads, and write a test for each.
