# TruLens groundedness ran the judge's reply through `eval()`

**Project:** [TruLens](https://github.com/truera/trulens), Snowflake's open-source LLM evaluation library (`trulens-feedback`)
**Confirmed affected:** TruLens 2.17.1 and earlier versions with the trivial-statement filter
**Fixed in:** [TruLens 2.17.2](https://github.com/truera/trulens/releases/tag/trulens-2.17.2) via [#3197](https://github.com/truera/trulens/pull/3197)
**Credit:** "Reported by Sunny Raghvendra Singh (beartester34)." in the release notes
**Type:** CWE-95, eval injection

**If you run TruLens groundedness checks, update to 2.17.2 or later.**

## What the code was doing

TruLens grades an LLM app's answers with another LLM, the judge. Its groundedness metric splits an answer into statements and checks each one against the source text.

Before that, a step called the trivial-statement filter asks the judge to drop statements that say nothing ("Sure, here you go"). The prompt asks for the reply as "a python list of strings". TruLens then read that reply with Python's built-in `eval()`.

The filter is on by default for `groundedness_measure_with_cot_reasons` and its answerability variant.

## The bug

`eval()` doesn't just read a list. It runs any Python expression. So whatever text came back from the judge endpoint was run as code on the machine doing the evaluation, with that process's permissions.

The judge's reply isn't trusted input. It comes from a model or an API endpoint, and it is shaped by the answer being graded, which is often the output of the very app under test.

## What that could do

With a stand-in judge that returned code instead of a list, the code ran on the evaluating machine.

The limits, stated plainly:

- In my tests with real models (several hosted and local), none ran injected code end to end. Most judges dropped the injected text or quoted it as a string. One small local model did put the injected code inside its list, but a code fence around its reply stopped `eval()` from parsing it.
- So the clearest risk is a judge endpoint you don't fully control: a third-party or self-hosted model server, a proxy in between, or one that has been tampered with. Any of those could make the evaluation box run its code.

Evaluation jobs often run in CI or on machines with API keys and data, so code running there matters even when the route to it is narrow.

## The fix

2.17.2 parses the reply with `ast.literal_eval()`, which accepts Python literals (a list of strings) and nothing else. Expressions and calls now raise inside the existing `try`, so the filter warns and keeps every statement, as it already did for prose or broken replies. It also now checks that every item in the list is a string. Tests for the parsing were added.

## Timeline

| Date | What happened |
|---|---|
| 27 Nov 2026 | Reported privately to Snowflake Security and the TruLens maintainers, with a fix suggestion |
| 3 Dec 2026 | Followed up privately, with a patch and tests |
| 14 Dec 2026 | Fixed in TruLens 2.17.2, with credit in the release notes |

Thanks to Josh Reini and the TruLens team for fixing it and for the credit.

## Check your own code for this

Any LLM-as-judge or agent code that asks a model for "a Python list" or "a dict" is at risk of the same mistake.

- **Search for it.** `grep -rn "eval(" .` and look at every hit that reads model or API output. Watch for `exec()` too.
- **Parse data as data.** Use `json.loads()` (ask the model for JSON) or `ast.literal_eval()` for Python literals. Neither runs code.
- **Check the shape.** After parsing, check you got the type you asked for (a list, and every item a string) before using it.
- **Fail closed.** If the reply doesn't parse, log it and fall back to safe default behaviour instead of trying harder to make it run.
- **Treat the judge as untrusted.** Its reply is shaped by the text it grades, and it travels over an endpoint you may not control.

Sunny Raghvendra Singh ([@beartester34](https://github.com/beartester34))
