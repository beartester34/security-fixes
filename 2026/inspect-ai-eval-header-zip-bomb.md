# Opening an Inspect .eval log could expand its header into gigabytes of memory

**Project:** [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) (`UKGovernmentBEIS/inspect_ai`), the UK AI Security Institute's LLM evaluation framework; security reports go to Meridian Labs
**Affected:** reproduced on 0.3.294 and the `main` branch of 2 Dec 2026; earliest affected version not established
**Fixed in:** [0.3.297](https://pypi.org/project/inspect-ai/0.3.297/), released 9 Dec 2026 (fix PR [#6909](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6909))
**Advisory:** none; fixed as a public PR
**CVE:** none
**Credit:** named in #6909, alongside another researcher who reported it independently
**Type:** CWE-409, improper handling of highly compressed data (denial of service)

**If you open `.eval` logs from people you don't trust, upgrade to 0.3.297 or later.**

## The bug

An `.eval` log is a ZIP file. Reading just its header (`read_eval_log(path, header_only=True)`) inflated the whole `header.json` member into memory before parsing it, with no limit on how big it could expand.

A 64 KB `.eval` file cost about 141 MB of memory just to read its header. It scales linearly, so a file of a few MB could take gigabytes. The header then failed validation, but only after the memory was spent.

## What that could do

Anything that reads headers of logs it didn't create, such as a shared log viewer or a script that lists a folder of logs, could be knocked over by one small file. It's a denial of service, not data access.

## The fix

Inspect's Python log readers now limit each header member to 256 MiB decompressed by default. The limit is enforced while decompressing, the sizes declared in the ZIP's directory aren't trusted, and it covers reads from both file paths and streams. Samples, summaries and reductions aren't limited, since they can legitimately be very large, and the log viewer's in-browser reader is separate code that this fix didn't change.

## Timeline

| Date | What happened |
|---|---|
| 2 Dec 2026 | Reported privately to Meridian Labs' security address, with a proof on 0.3.294 |
| 2 Dec 2026 | Confirmed; another researcher had reported it too, so it went through as a public fix with shared credit |
| 9 Dec 2026 | Fix merged in #6909; 0.3.297 released |

## Check your own code for this

- **Don't trust the sizes a ZIP file declares.** The directory can say anything. Count bytes as you decompress and stop at a limit.
- **Cap every member you read fully into memory,** especially small ones you expect to be tiny, like headers and manifests.
- **Fail before the cost, not after.** Validating the content after inflating it means the attacker has already won.
