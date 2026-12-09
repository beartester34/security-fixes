# Inspect dataset records could read host files into the sandbox

**Project:** [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) (`UKGovernmentBEIS/inspect_ai`), the UK AI Security Institute's framework for evaluating large language models; security reports go to Meridian Labs
**Affected:** versions before 0.3.297
**Fixed in:** [0.3.297](https://pypi.org/project/inspect-ai/0.3.297/), released 9 Dec 2026 (fix commit [`f1adb3a`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/f1adb3aa6f961a067da88f56aef4e81a799af8bb))
**Advisory:** [GHSA-842h-2m37-r4xw](https://github.com/UKGovernmentBEIS/inspect_ai/security/advisories/GHSA-842h-2m37-r4xw), High
**CVE:** requested by Meridian Labs, awaiting assignment
**Credit:** reporter credit on the advisory (accepted on GitHub), shared with the researcher who reported it first
**Type:** CWE-22 (path traversal), CWE-829 (inclusion of functionality from an untrusted source)

**If you run Inspect evaluations on datasets you didn't write yourself, upgrade to 0.3.297 or later.**

## What I found

When Inspect loads a sample from a data file (`json_dataset`, `csv_dataset`, `hf_dataset` and so on), it used to take the sample's `files` field straight from the data. A row could say `files: {"x.txt": "/any/host/path"}`, and Inspect would read that file from the machine running the evaluation and copy it into the sandbox. Nothing checked that the path stayed inside the dataset's own folder.

This happened even when the task was pinned to a Docker sandbox with no network. Inspect's own code on the host read the file and copied it into the sandbox, and the container's isolation did nothing to restrict that host-side read.

## What that could do

Say you write your own task and point it at someone else's dataset from Hugging Face. One row could name your SSH key or an API key file. Inspect copies it into the container, an agent with a file tool reads it, and from there it goes back to the model provider in the conversation.

Meridian Labs' advisory found more than I reported. The same dataset fields included `sandbox` and `setup`, so for a task that declared no sandbox, a record could ask for `"sandbox": "local"` with a `setup` script that Inspect then ran on the host as the evaluating user. Media in a record's input (images, audio, video, documents) could also point at any host file, which Inspect read and sent to the model provider. That's why the advisory is rated High.

## The fix

Meridian Labs went further than the containment check I suggested:

- `sandbox`, `files` and `setup` are no longer read from dataset records by default. A task gets them only if its author maps them explicitly, for example with `FieldSpec(sandbox="sandbox", files="files", setup="setup")`, or sets them in its own `record_to_sample` function. Unmapped fields are ignored and a warning is logged.
- Media in a record's input that Inspect reads itself must be a data URI, an http(s) URL, or a path inside the dataset's directory. Hugging Face datasets have no directory, so only data URIs and URLs are accepted there. Input built by a task's own `record_to_sample` function is not checked.

A task that maps these fields explicitly is treated as trusting that dataset, the same way it trusts its own code, and the paths in a `files` field it maps are not restricted. This is a breaking change for datasets that relied on the old default, and the release notes say so.

## Timeline

| Date | What happened |
|---|---|
| 1 Dec 2026 | Reported privately to Meridian Labs' security address, with a reproduction |
| 2 Dec 2026 | Confirmed as in scope; another researcher had reported it shortly before me, and I was offered shared credit |
| 9 Dec 2026 | 0.3.297 released with the fix; advisory published with credit; CVE requested |

Eight days from report to a published advisory. Meridian Labs were clear and kind throughout, including about the duplicate. Thank you.

I'm not publishing the reproduction.

## Check your own code for this

Any tool that loads data and then acts on paths or settings inside it has a trust boundary to enforce.

- **Data is not config.** If a data file can choose which host files get read, what runs, or where it runs, the data's author gets power you meant only the task's author to have. Make those fields opt-in from code.
- **Contain paths to where the data came from.** If data must reference files, resolve each path (following symlinks) and refuse anything outside the dataset's own directory.
- **A sandbox doesn't help if the host does the work.** Copying files into a container is done by code on the host, with the host user's access. The container's isolation never applies to it.
- **Watch every field that takes a path,** not just the obvious one. Here the media fields in a record's input could read host files too.
