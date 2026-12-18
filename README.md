# My security fixes

Security bugs and hardening issues I found and reported privately, written up once the maintainers have fixed them.

Each write-up says what was affected, what the bug could do, how it was fixed, and how to check your own code for the same mistake. I publish only after the maintainers have fixed the issue (normally in a release; earlier only if they've made it public themselves), and I hold back full exploit scripts and extra attack detail so people have time to update.

| Date | Project | Bug | Fixed in | CVE | Credit | Write-up |
|---|---|---|---|---|---|---|
| Dec 2026 | TruLens (groundedness) | The trivial-statement filter ran the LLM judge's reply through `eval()`, so a reply from an untrusted judge endpoint could run code on the evaluating machine | [2.17.2](https://github.com/truera/trulens/releases/tag/trulens-2.17.2) via [#3197](https://github.com/truera/trulens/pull/3197) | — | Release notes | [Read](2026/trulens-groundedness-judge-reply-eval.md) |
| Dec 2026 | Upstash Context7 (`ctx7` CLI) | `setup`/`remove --project` followed symlinks and wrote or deleted files outside the project | [0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2) | — | Release notes | [Read](2026/context7-ctx7-project-symlinks.md) |
| Dec 2026 | Apache Struts (`CookieInterceptor`, JSON plugin) | Cookies whose names failed validation were logged with their value, so session and login tokens could reach application logs (hardening) | `main` via [#2222](https://github.com/apache/struts/pull/2222); unreleased, Jira targets 7.6.0 / 6.14.0 | — | [WW-5906](https://issues.apache.org/jira/browse/WW-5906) reporter | [Read](2026/struts-cookieinterceptor-logged-cookie-values.md) |
| Dec 2026 | bunny.net Terraform provider | With provider logging at `INFO`/`DEBUG`/`TRACE`, the provider wrote credentials (storage zone and sub-user passwords, pull zone secrets, registry tokens) to its logs | [v0.21.0](https://github.com/BunnyWay/terraform-provider-bunnynet/blob/main/CHANGELOG.md#0210---2026-12-01) | — | Changelog | [Read](2026/bunny-terraform-provider-credentials-in-logs.md) |
| Dec 2026 | Obot (MCP gateway) | A user with access to a shared vMCP could reach its component servers directly and call tools an administrator had not granted them | v0.29.0 | Awaited | [GHSA-j4vr-8r3p-jmp9](https://github.com/obot-platform/obot/security/advisories/GHSA-j4vr-8r3p-jmp9) reporter | [Read](2026/obot-vmcp-tool-grant-bypass.md) |
| Dec 2026 | UK AISI Inspect (`inspect_ai`) | Dataset records could copy any host file into the sandbox; the advisory adds that they could also run setup commands on the host | [0.3.297](https://pypi.org/project/inspect-ai/0.3.297/) | Awaited | [GHSA-842h-2m37-r4xw](https://github.com/UKGovernmentBEIS/inspect_ai/security/advisories/GHSA-842h-2m37-r4xw) reporter (shared) | [Read](2026/inspect-ai-dataset-records-host-access.md) |
| Dec 2026 | UK AISI Inspect (`inspect view`) | The log viewer followed symlinks out of its log directory, so files outside it could be downloaded or deleted | [0.3.296](https://pypi.org/project/inspect-ai/0.3.296/) via [#6912](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6912) | — | Named in #6912 | [Read](2026/inspect-ai-log-viewer-symlinks.md) |
| Dec 2026 | UK AISI Inspect (`.eval` logs) | Reading a log's header could expand a small file into gigabytes of memory (denial of service) | [0.3.297](https://pypi.org/project/inspect-ai/0.3.297/) via [#6909](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6909) | — | Named in #6909 (shared) | [Read](2026/inspect-ai-eval-header-zip-bomb.md) |
| Dec 2026 | SecureDrop Workstation | During the 2.0.0 upgrade, catch-all qrexec denies stopped matching existing VMs until they were retagged (hardening; no security impact per FPF) | `main` via [#2033](https://github.com/freedomofpress/securedrop-workstation/pull/2033); unreleased, milestone 2.0.0 | — | Fix PR author, [#2032](https://github.com/freedomofpress/securedrop-workstation/issues/2032) reporter | [Read](2026/securedrop-workstation-upgrade-policy-window.md) |
| Dec 2026 | Agenta | A member who could edit a scheduled workflow could point it at their own URL and receive the schedule creator's token | 0.133.2 | Awaited | [GHSA-hqpf-3469-47c8](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-hqpf-3469-47c8) reporter | [Read](2026/agenta-scheduled-workflow-owner-rights.md) |
| Dec 2026 | Agenta | After another member changed an automation's workflow, it still ran with the owner's rights, so their code ran as the owner; the local runner also exposed the admin key | [0.133.5](https://github.com/Agenta-AI/agenta/releases/tag/v0.133.5) | Awaited | [GHSA-56p2-v837-6fpq](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq) reporter | [Read](2026/agenta-scheduled-workflow-owner-rights.md) |
| Dec 2026 | Perplexity numbat (Kiro hook) | Kiro v3 `read_file` calls weren't mapped to `file.read`, so `.env` read rules, including enforce rules, didn't fire | `main` via [#122](https://github.com/perplexityai/numbat/pull/122) | — | Fix PR author; thanked in [#127](https://github.com/perplexityai/numbat/pull/127) | [Read](2026/perplexity-numbat-kiro-v3-read-file.md) |
| Dec 2026 | Orca (OMP chats) | Orca's own loader for OMP's MCP config skipped OMP's `mcp.allowedServers`, so a repo's MCP servers that the user's allowlist left out still reached OMP chats | `main` via [#72586](https://github.com/stablyai/orca/pull/72586); unreleased (after v1.4.313) | — (Orca doesn't request CVEs) | `Reported-by:` in the fix commit | [Read](2026/orca-omp-mcp-allowlist-ignored.md) |
| Dec 2026 | Apache Pinot (cursors) | A saved cursor result only recorded its main table, so a user blocked from a `LOOKUP` table could read its values through someone else's cursor | 1.6.1 via [#20459](https://github.com/apache/pinot/pull/20459) | [CVE-2026-145482](https://www.cve.org/CVERecord?id=CVE-2026-145482) | ASF advisory and CVE, finder | [Read](2026/apache-pinot-lookup-cursor-authorization.md) |

## Other fixes I've written up

Not security bugs, but fixes worth explaining.

| Date | Project | Bug | Fixed in | Write-up |
|---|---|---|---|---|
| Dec 2026 | UK AISI Inspect (`model_graded_qa`) | With custom grading instructions, a grader reply of `GRADE: Cannot determine` was scored as correct | `main` via [#6834](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6834) | [Read](2026/inspect-ai-grader-cannot-determine.md) |

More coming as fixes ship.

Sunny Raghvendra Singh ([@beartester34](https://github.com/beartester34))
