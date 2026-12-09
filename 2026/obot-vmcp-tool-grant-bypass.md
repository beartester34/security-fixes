# Obot users could call vMCP tools an administrator had not granted them

**Project:** [Obot](https://github.com/obot-platform/obot) (`obot-platform/obot`), an open-source MCP gateway and platform
**Affected:** v0.26.0 to v0.28.2
**Fixed in:** v0.29.0, released 4 Dec 2026 (fix commit [`5d8f217`](https://github.com/obot-platform/obot/commit/5d8f2178ca18168d7bff37c9a72a4a4fb5b0f980), "fix: drop the /mcp-connect/{mcp_id}/{rest...} route")
**Advisory:** [GHSA-j4vr-8r3p-jmp9](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9), High, CVSS 3.1 8.1 (`AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`)
**CVE:** requested by Obot, awaiting assignment
**Credit:** reporter credit on the advisory
**Type:** CWE-863, incorrect authorization

**If you run Obot v0.26.0 to v0.28.2 and any shared vMCP limits which tools some of its users can use, upgrade to v0.29.0 or later.**

## What a vMCP is

In Obot, a vMCP (virtual MCP server) bundles several MCP servers, its "components", behind one connection URL. An administrator can share a vMCP with users and choose, per user, which of each component's tools they get. A user might get a component's read tools but not its write or delete tools.

That per-user tool list is the access control. If a user can get past it, they can use tools the administrator deliberately withheld.

## The bug

Obot's connection endpoint for a vMCP accepted extra path segments after the vMCP's ID. The gateway checked only that the user was allowed to connect to that vMCP. It then forwarded the request to whatever path the client had put after the ID, inside Obot, using the vMCP's internal credential.

A user could put the path of their own connection to one of the vMCP's components there. The request then reached that component directly instead of going through the vMCP. The per-user tool filtering lives in the vMCP itself, so on this route it never ran.

## What that could do

A signed-in user who already had access to a shared vMCP could list and call every tool of every component in it, including tools an administrator had withheld from them. The calls ran with the user's own connection and credentials for that component.

Obot's audit log recorded these as normal, successful vMCP calls. An administrator reading the log would not see anything different from calls the user was allowed to make.

The limits, which I checked and Obot's advisory confirms:

- The attacker had to be signed in and already have access to the vMCP.
- It did not reach vMCPs the user had no access to.
- It did not reach other users' connections or credentials.
- Deployments that never limit tools per user on a vMCP were not affected.

## The fix

Obot removed the route that accepted a path after the vMCP's ID, along with its authorization entry and the path rewrite in the gateway. The maintainer described the subpath handling as old and due for removal, so the fix drops arbitrary subpath forwarding entirely. Every request to a vMCP now goes through its per-user tool restrictions.

I checked the merged commit on 4 Dec 2026. Obot's own authorization, gateway and OAuth test packages pass on it. Reading the code, I found no other route or rewrite that lets a client choose the upstream path, including through encoded slashes, dot segments, trailing slashes or the composite route.

One side effect worth knowing about: a legacy SSE client that posts its messages to a subpath under the vMCP's URL will now be refused. I found no client in Obot's own code that does this. If you run an external client that does, use streamable HTTP instead.

## Timeline

| Date | What happened |
|---|---|
| 3 Dec 2026 | Reported privately through a GitHub security advisory, with a reproduction |
| 3 Dec 2026 | Obot accepted it and committed the fix the same day |
| 4 Dec 2026 | v0.29.0 released with the fix; I checked the merged commit and confirmed the fix on the advisory |
| 9 Dec 2026 | Advisory published with credit; Obot requested a CVE |

Under a day from report to fix. Obot were fast and straightforward to work with. Thank you.

I'm not publishing the reproduction.

## Check your own code for this

This shape of bug turns up in any gateway or proxy that enforces access in one layer and forwards to another.

- **Don't let the client steer where the request goes.** A route like `/{id}/{rest...}` that rewrites the upstream path from client input can send the request somewhere the caller was never authorized for. Keep forwarding to authorized upstreams and paths; if you need subpaths, validate them the same way the destination router will read them.
- **Check the thing actually being reached, not just the entry point.** Here the check was "can this user use the vMCP?", but the request ended up at a component. Authorize the final target.
- **Be careful with internal credentials on forwarded requests.** If the gateway attaches its own service token, anything the client can steer that request to gets the gateway's trust.
- **Put filtering where it can't be bypassed.** If per-user tool limits live only in one handler, every other path to the same backend skips them. Enforce them at the backend boundary, or make sure there is only one way in.
- **Log the real target.** If audit logs record only the entry point, a bypass looks like normal use. Record which upstream was actually called.
