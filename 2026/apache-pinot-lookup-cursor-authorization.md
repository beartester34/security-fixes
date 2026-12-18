# Apache Pinot: saved cursor results skipped the LOOKUP table's access check

**Project:** [apache/pinot](https://github.com/apache/pinot)
**CVE:** [CVE-2026-145482](https://www.cve.org/CVERecord?id=CVE-2026-145482), credited to Sunny Raghvendra Singh (finder)
**Affected:** Apache Pinot 1.6.0 (queries that use `LOOKUP` with cursors)
**Fix:** [PR #20459](https://github.com/apache/pinot/pull/20459), merged 9 Dec 2026 (UTC), released in 1.6.1
**Advisory:** [ASF advisory](https://lists.apache.org/thread/vhmc6dddvy44fk92vrf832342z5x7bt1), published 17 Dec 2026, rated moderate
**Type:** authorization bypass (read access to a table the caller isn't allowed to read)
**Status:** fixed in 1.6.1; I retested both cursor read routes on 1.6.1

## What Pinot does

Pinot is an open-source database for real-time analytics. Admins can limit which tables each user may read. A query can pull values from a second table with `LOOKUP`, for example team names from a dimension table while reading game rows from a main table. A big result can also be saved on the broker as a **cursor**. You read it back page by page with its request ID from `/responseStore/{requestId}/results`, and `/responseStore/{requestId}` returns the cursor's details (metadata) without the rows.

## The bug

When the `LOOKUP` query runs, Pinot checks both the main table and the `LOOKUP` table. That part worked. A user who wasn't allowed to read the dimension table got a 403 for a direct query on it, and a 403 for the `LOOKUP` query too.

When the result was saved as a cursor, though, it recorded only the main table in `tablesQueried`. When someone later read the saved pages, Pinot checked that stored list and nothing else. The `LOOKUP` table wasn't in it, so it was never checked.

So in 1.6.0, if a user who could read the `LOOKUP` table created a cursor, a user who could read only the main table could open that cursor with its request ID and read the `LOOKUP` table's values.

I tested it on the official `apachepinot/pinot:1.6.0` image with the AUTH quickstart. User `tableonly` may read `baseballStats` but not `dimBaseballTeams`.

| Call (1.6.0) | User | Result |
|---|---|---|
| Direct query on `dimBaseballTeams` | tableonly | 403 |
| `LOOKUP` query, no cursor | tableonly | 403 |
| `LOOKUP` query with a cursor | admin | 200, `tablesQueried=["baseballStats"]` |
| Read a page of admin's saved cursor | tableonly | **200, with a team name from `dimBaseballTeams`** |
| Read the cursor's metadata | tableonly | 200, lists only `baseballStats` |

Limits: the user needed the cursor's request ID. I gave it to them in the test and didn't test how an unauthorized user would find one. I only tested Pinot's single-stage query engine (the default one), not the multi-stage engine.

## The fix

[PR #20459](https://github.com/apache/pinot/pull/20459) makes the broker remember the `LOOKUP` tables it authorized when it creates a cursor and store them with the saved result. Both read routes now check those tables as well as the main one.

Two things to know when you upgrade, from the PR's notes: a cursor saved before the upgrade gets a 403 on an upgraded broker, so the query has to be run again; and if you use a custom response store, it has to save and restore the new list of `LOOKUP` tables.

## Retest on 1.6.1

On `apachepinot/pinot:1.6.1`, with the same setup and a new cursor created after the upgrade:

| Call (1.6.1) | User | Result |
|---|---|---|
| Read a page of admin's `LOOKUP` cursor | tableonly | **403** |
| Read that cursor's metadata | tableonly | **403** |
| Same two reads | admin | 200 |
| Read admin's cursor on a `baseballStats`-only query | tableonly | 200 (the fix doesn't block too much) |

## Why it matters

The access check ran at the right time, when the query ran, but it didn't travel with the result. Once data from a protected table was saved, the saved copy carried a label that named only part of what was inside. If you cache or store query results, store the full list of what they were built from, and check access against all of it when someone reads them back.

## Timeline

- Reported privately to the Apache Pinot PMC
- 9 Dec 2026: fix merged ([#20459](https://github.com/apache/pinot/pull/20459))
- 1.6.1 released with the fix
- 17 Dec 2026: ASF advisory and CVE-2026-145482 published
- 18 Dec 2026: I retested on 1.6.1 and confirmed the fix to the PMC
