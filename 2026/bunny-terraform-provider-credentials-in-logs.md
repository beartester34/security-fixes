# bunny.net's Terraform provider wrote credentials to its logs

**Project:** [bunny.net Terraform provider](https://github.com/BunnyWay/terraform-provider-bunnynet) (`BunnyWay/terraform-provider-bunnynet`)
**Confirmed affected:** v0.20.3 (commit `42aff06`). bunny.net's changelog says every version before v0.21.0 might be affected.
**Fixed in:** [v0.21.0](https://github.com/BunnyWay/terraform-provider-bunnynet/blob/main/CHANGELOG.md#0210---2026-12-01), released 1 Dec 2026 (fix commit [`f33ed3a`](https://github.com/BunnyWay/terraform-provider-bunnynet/commit/f33ed3ac768fb7f7653736b49a43f04fca1b613e), "security fix: do not log HTTP bodies")
**Credit:** "Thank you Sunny Raghvendra Singh for reporting this issue." in the v0.21.0 changelog
**Type:** CWE-532, sensitive information in a log file

**If you use this provider, update to v0.21.0 or later. Then check any logs you kept from runs where provider logging included `INFO`, `DEBUG` or `TRACE` (through `TF_LOG`, a provider-specific log setting, or JSON logging), and rotate the credentials listed below if they could be in there.**

## Where Terraform logs go

Terraform providers write their own logs. You normally don't see them, because Terraform's diagnostic logging is off by default. When something breaks, people turn logging up with `TF_LOG=DEBUG` (or `INFO`, or `TRACE`), and that output often ends up somewhere it stays: CI job logs, a log platform, a support ticket, a bug report pasted into an issue.

So a provider should never write reusable credentials to these logs. (Logs can hold other sensitive details too, so review them before sharing.)

## The bug

Several functions in the provider's API client logged the full body of HTTP requests or responses, with no redaction. Some of those bodies contain credentials.

These are the ones I reproduced on v0.20.3:

| Log level | What ran | What ended up in the log |
|---|---|---|
| `INFO` | Creating a sub-user (`bunnynet_account_subuser`) | The sub-user's password, from the request. The provider's schema marks this field `Sensitive` and `WriteOnly`, so Terraform itself hides it, but the provider logged it anyway. |
| `INFO` | Looking up a pull zone by name (the pull zone data source) | The full search response, including the pull zone's token authentication key, S3 signing secret and log forwarding token |
| `DEBUG` | Reading a storage zone (also reached from storage file operations) | The storage zone's password and read-only password |
| `DEBUG` | Creating or updating a container registry | The registry token |

From reading the code, the compute script response logged at `DEBUG` also included the script's deployment key.

bunny.net's changelog lists the same kinds of credential: storage zone passwords, sub-user passwords, pull zone secrets (security key, S3 signing secret, log forwarding token), container registry tokens and compute script deployment keys. It also confirms that `TRACE` was affected and `WARN` was not.

Not everything leaked. As far as I could tell, the account API key header, the stream library API keys, the JWT exchange and compute script secret values were not logged.

## What that could do

I tested with Go tests that run the provider's real API client against a fake local server, capture the provider's logs, and look for made-up "canary" values. No bunny.net account or real secrets were involved.

On v0.20.3, all four tests found their canary values in the captured logs.

That means anyone who could read logs from a run with logging turned up could recover these credentials. A storage zone password lets you read, write and delete files in that storage zone; the read-only password lets you read them. A pull zone's token authentication key can be used to sign URLs for content that is meant to be protected. A registry token allows whatever that token is scoped to do in the registry.

The limits: exposure needs an affected operation to run, provider logging verbose enough (`INFO`, `DEBUG` or `TRACE`), and someone with access to the resulting logs. The affected log calls are not written at `WARN`. One more caveat: my pull zone test used a fake server response. I did not check against a live account whether bunny.net's real API returns those pull zone secrets unmasked in search results.

## The fix

v0.21.0 removes the log calls that wrote HTTP bodies. The commit takes body logging out of 19 files in the provider's API client.

I retested on 9 Dec 2026 against v0.21.0 with the same four tests. None of the canary values appeared in the logs. (v0.21.0 renamed the function that looks up a pull zone by name, so for that one test I called the new function, which sends the same search request.)

The same release also includes a separate, public fix of mine, [#108](https://github.com/BunnyWay/terraform-provider-bunnynet/pull/108), ("Mark secret attributes sensitive and preserve pullzone data-source sensitivity"), so Terraform hides those values in its own output.

## Timeline

| Date | What happened |
|---|---|
| 27 Nov 2026 | Reported privately to the provider's maintainer, with a reproduction and a suggested fix |
| 27 Nov 2026 | bunny.net acknowledged it the same day |
| 30 Nov 2026 | bunny.net said the fix would ship the next day |
| 1 Dec 2026 | v0.21.0 released with the fix and credit in the changelog |
| 9 Dec 2026 | I retested on v0.21.0: fixed |

Four days from report to release. bunny.net were quick and easy to work with. Thank you.

I'm not publishing the reproduction tests for now.

## Check your own code for this

This is easy to get wrong in any API client, and Terraform providers in particular, because logging the raw request and response is the quickest way to debug them.

- **Don't log request or response bodies.** Log the method, the route, the resource ID and the status code. That's usually enough to debug.
- **`Sensitive` in the schema doesn't protect your logs.** It stops Terraform showing the value in plan output and the CLI. It does nothing about what your own code passes to `tflog`.
- **If you must log structured data, mask it.** `terraform-plugin-log` can mask field values by key or by pattern (for example `tflog.MaskFieldValuesWithFieldKeys`). Use the context it returns for your later log calls. Key-based masking only applies to structured log fields; it does not look inside JSON that is part of a message or a body string. Masking is a backstop, though. Not logging the body is safer, because a new secret field added later won't be caught by an old mask list.
- **Lowering the level is not a fix.** Moving body logs to `TRACE` only means fewer people see them. Someone debugging still turns `TRACE` on.
- **Test the log, not just the behaviour.** Capture the provider's logs in a test (`tflogtest.RootLogger` does this), send a canary value through each API call, and fail if it shows up.

If you run Terraform yourself: set `TF_LOG` only for the run you're debugging, don't leave it on in CI, and treat debug logs from any provider as if they contain secrets.
