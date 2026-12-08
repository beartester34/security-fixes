# Apache Struts logged cookie values when cookie names failed validation

**Project:** [Apache Struts](https://github.com/apache/struts), `CookieInterceptor` (and two messages in the JSON plugin's `JSONInterceptor`)
**Confirmed affected:** cookie message present in 7.5.1 and 6.13.0; JSON messages present in 7.5.1 and absent in 6.13.0. Other versions not checked.
**Fixed in:** `main` via [PR #2222](https://github.com/apache/struts/pull/2222), merged 8 Dec 2026. Not yet in a release: the ticket targets 7.6.0 and 6.14.0. The Struts team asked for this to be handled in public, so I'm writing it up now rather than waiting for the release.
**Ticket:** [WW-5906](https://issues.apache.org/jira/browse/WW-5906), with me named as the reporter
**Type:** CWE-532, sensitive information in a log file
**How Struts classed it:** hardening, not a vulnerability. It was handled as a public bug after I reported it privately.

**If you use the cookie interceptor, update once a release with WW-5906 is out. Until then, check your logs for `was rejected!` lines that carry cookie values.**

## What the cookie interceptor does

`CookieInterceptor` copies request cookies onto your action, so a cookie named `theme` can set `setTheme(...)`. You choose which cookies it binds with `cookiesName`.

Because cookie names are used as property paths, the interceptor first checks every name against an accepted pattern and an excluded pattern. A name that fails is rejected and logged.

The interceptor is declared in `struts-default.xml` but is not part of any default stack. Only applications that add it to their own stack were affected.

## The bug

When a cookie's **name** failed the check, the interceptor logged the name **and the value**, at WARN:

```java
LOG.warn("Cookie name [{}] with value [{}] was rejected!", name, value);
```

Three things made this worse than it looks:

- **The default accepted pattern has no hyphen.** It is `[a-zA-Z0-9\.\]\[_'\s]+`. So very common cookie names fail it: `__Host-session`, `remember-me`, and others like them. Those cookies often hold session and login tokens.
- **The check runs on every cookie of the request.** It happens before `cookiesName` is consulted, so the cookie did not have to be one the application asked the interceptor to bind. The Struts team spotted this. It made the bug wider than my report said.
- **Nothing was normalized.** Neither the name nor the value went through `normalizeSpace`, unlike the request-derived log messages fixed in WW-5752.

The Parameters Interceptor already logs a rejected parameter name without its value, so the cookie path was the odd one out.

The JSON plugin had the same pattern in two WARN messages that included the rejected value. Those are only reached when an application configures `excludedValuePatterns` or `acceptedValuePatterns` for the JSON interceptor.

## What that could do

I tested this with a unit test built the same way as Struts' own `CookieInterceptorTest`, using the default pattern checkers and made-up values. I did not run it through a servlet container.

A request carrying `__Host-session=CANARY-SESSION-9f3a` produced this line at WARN:

```text
Cookie name [__Host-session] with value [CANARY-SESSION-9f3a] was rejected!
```

A second cookie named `remember-me` was logged the same way.

So an application using the interceptor could write its users' session and login tokens into its own logs, at the default log level, on every request that carried such a cookie. Anyone who can read those logs then holds the tokens: people with log access, a log shipping pipeline, a third-party log service, a support bundle.

The limits: a remote attacker gains nothing directly. They cannot read your logs through this. The exposure is to whoever already reads your logs. That is why Struts classed it as hardening rather than a vulnerability, and I agree.

## The fix

[PR #2222](https://github.com/apache/struts/pull/2222):

- The cookie rejection now logs the name only, passed through `normalizeSpace`: `Cookie name [remember-me] was rejected!`. It stays at WARN, as the ticket asked.
- The DEBUG and TRACE messages that mention a cookie name or value pass them through `normalizeSpace`, and the DEBUG ones only do that work when DEBUG is on. Note that `normalizeSpace` only collapses whitespace and line breaks; it does not redact anything. With DEBUG on, an *accepted* cookie's value is still logged, as before. Keep DEBUG off in production for this logger.
- The two JSON messages keep the parameter name and the reason, and drop the value.
- New tests capture the log output. They check that rejected values never appear, that accepted cookies and JSON values still bind, and that a value containing a line break is logged on one line. With the old code put back, exactly those new tests fail.

Struts maintainer Łukasz Lenart reviewed it, re-ran the tests and the old-code check himself, and merged it the same day.

## Timeline

| Date | What happened |
|---|---|
| 5 Dec 2026 | Reported privately to the Struts security team, with the test output and a suggested fix |
| 8 Dec 2026 | Struts confirmed it, classed it as hardening, and opened public ticket WW-5906 crediting me |
| 8 Dec 2026 | I sent the fix as PR #2222 |
| 8 Dec 2026 | Reviewed, approved and merged into `main` |

Three days from report to merge. The Struts team were quick, precise and easy to work with. Thank you.

## Check your own code for this

Any code that rejects input and logs why can make the same mistake.

- **Log what was rejected and why, not the value.** The name of the field and the rule it broke are enough to debug. The value is often the secret.
- **Look at your rejection paths first.** Search for log calls near words like `reject`, `invalid`, `not allowed` or `excluded`, and check whether a value is passed in.
- **Remember the default rules.** If a default allow-list rejects common names (here, anything with a hyphen), the "rare" log line fires on every request.
- **Check what runs before your filters.** A check that runs on all input before you narrow it down will log input you never meant to touch.
- **Leave sensitive data out first, then encode what's left.** For untrusted fields you do log, handle line breaks and control characters in a way that suits your log format (whitespace normalization like `normalizeSpace` covers line breaks, but it is not redaction and not full encoding). Change only the logged copy, never the value your application uses.
- **Test the log, not just the behaviour.** Capture the log output in a test and assert that a canary value never shows up.

A quick test: send a request with a cookie like `remember-me=CANARY-123`, then grep your logs for `CANARY-123`. Read the result with care: no match can also mean the interceptor never ran, WARN was switched off, or you looked at the wrong log; a match can come from unrelated request logging. The reliable check is a test that captures the log, confirms the rejection line was written, and asserts the canary value is not in it.
