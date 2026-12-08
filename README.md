# My security fixes

Security bugs I found and reported privately, written up after the fix was released.

Each write-up says what was affected, what the bug could do, how it was fixed, and how to check your own code for the same mistake. I publish only after the maintainers have shipped a fix, and I hold back full exploit scripts and extra attack detail so people have time to update.

| Date | Project | Bug | Fixed in | Credit | Write-up |
|---|---|---|---|---|---|
| Dec 2026 | Upstash Context7 (`ctx7` CLI) | `setup`/`remove --project` followed symlinks and wrote or deleted files outside the project | [0.13.2](https://github.com/upstash/context7/releases/tag/ctx7%400.13.2) | Release notes | [Read](2026/context7-ctx7-project-symlinks.md) |

More coming as fixes ship.

Sunny Raghvendra Singh ([@beartester34](https://github.com/beartester34))
