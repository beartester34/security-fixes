# My security fixes

Security bugs and hardening issues I found and reported privately, written up once the maintainers have fixed them.

Each write-up says what was affected, what the bug could do, how it was fixed, and how to check your own code for the same mistake. I publish only after the maintainers have fixed the issue (normally in a release; earlier only if they've made it public themselves), and I hold back full exploit scripts and extra attack detail so people have time to update.

| Date | Project | Bug | Fixed in | CVE | Credit | Write-up |
|---|---|---|---|---|---|---|
| Dec 2026 | Upstash Context7 (`ctx7` CLI) | `setup`/`remove --project` followed symlinks and wrote or deleted files outside the project | [0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2) | — | Release notes | [Read](2026/context7-ctx7-project-symlinks.md) |
| Dec 2026 | Apache Struts (`CookieInterceptor`, JSON plugin) | Cookies whose names failed validation were logged with their value, so session and login tokens could reach application logs (hardening) | `main` via [#2222](https://github.com/apache/struts/pull/2222); unreleased, Jira targets 7.6.0 / 6.14.0 | — | [WW-5906](https://issues.apache.org/jira/browse/WW-5906) reporter | [Read](2026/struts-cookieinterceptor-logged-cookie-values.md) |
| Dec 2026 | bunny.net Terraform provider | With provider logging at `INFO`/`DEBUG`/`TRACE`, the provider wrote credentials (storage zone and sub-user passwords, pull zone secrets, registry tokens) to its logs | [v0.21.0](https://github.com/BunnyWay/terraform-provider-bunnynet/blob/main/CHANGELOG.md#0210---2026-12-01) | — | Changelog | [Read](2026/bunny-terraform-provider-credentials-in-logs.md) |
| Dec 2026 | Obot (MCP gateway) | A user with access to a shared vMCP could reach its component servers directly and call tools an administrator had not granted them | v0.29.0 | Awaited | [GHSA-j4vr-8r3p-jmp9](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9) reporter | [Read](2026/obot-vmcp-tool-grant-bypass.md) |

More coming as fixes ship.

Sunny Raghvendra Singh ([@beartester34](https://github.com/beartester34))
