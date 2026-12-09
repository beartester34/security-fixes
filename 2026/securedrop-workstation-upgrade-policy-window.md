# SecureDrop Workstation: catch-all qrexec denies dropped out during the 2.0.0 upgrade

**Project:** [SecureDrop Workstation](https://github.com/freedomofpress/securedrop-workstation) (`freedomofpress/securedrop-workstation`), Freedom of the Press Foundation's Qubes-based workstation for journalists using SecureDrop
**Affected:** pre-release code on `main` (2.0.0-rc1, also called 1.10.0~rc1); no released version
**Fixed in:** `main` via [#2033](https://github.com/freedomofpress/securedrop-workstation/pull/2033), merged 9 Dec 2026; unreleased, milestone 2.0.0
**Advisory:** none
**CVE:** none
**Credit:** author of the merged fix PR, reporter of [#2032](https://github.com/freedomofpress/securedrop-workstation/issues/2032)
**Type:** hardening; Freedom of the Press Foundation assessed it as having no security impact

This never reached a release, so there's nothing to upgrade.

## The bug

SecureDrop Workstation uses Qubes qrexec policy files to deny cross-VM actions it doesn't want, such as copying files, sharing the clipboard or running commands between its VMs. On 1.9.2 those catch-all denies matched VMs by the tag `sd-workstation`.

The 2.0.0 code moved them into new files keyed on a new tag, `sd-journalist`, and stopped shipping the old files. Existing VMs only get the new tag when the updater's post-upgrade Salt run reaches them. So during an upgrade from 1.9.2, the package upgrade removed the old deny files before any VM was retagged, and for that window none of SecureDrop's catch-all denies matched an existing VM.

## What that could do

Requests then fell through to Qubes' compatibility rules and defaults. As far as I could tell, most of those become dom0 prompts rather than silent denies, which is the friction the deny rules are there to prevent. The window normally lasted as long as the Salt run, but after a failed run it could stay open until a later full run succeeded.

I reported it to Freedom of the Press Foundation's security address first. Kunal Mehta confirmed it had no security impact and asked me to file it publicly, so it's here as hardening, not as a vulnerability.

## The fix

The fix keeps shipping the two old policy files at their 1.9.x paths, with the same denies but keyed on `sd-workstation`. Because they stay at the same paths, the package upgrade replaces them in place and there's no gap. Every SecureDrop VM tagged `sd-workstation` is also tagged `sd-journalist` or `sd-admin`, and both already carry the same denies, so the files add no new restrictions once migration is done. They can be dropped once upgrades from 1.9.x are no longer supported.

## Timeline

| Date | What happened |
|---|---|
| Early Dec 2026 | Reported privately to Freedom of the Press Foundation's security address; told it had no security impact and could be filed publicly |
| 3 Dec 2026 | Opened issue #2032 and fix PR #2033 |
| 9 Dec 2026 | #2033 merged into `main` for 2.0.0 |

Thanks to Kunal and deeplow for the quick, thoughtful review. I contribute here because I like what the Freedom of the Press Foundation stands for.

## Check your own code for this

- **Renaming a security rule is a migration, not an edit.** If you move a deny from an old selector to a new one, something has to match during the switch-over.
- **Packages and config management don't run at the same moment.** When a package upgrade removes files that a later step replaces, the gap between the two is real, and a failed later step makes it longer.
- **Keep the old rule until everything carries the new label.** Shipping a transitional copy at the old path lets the upgrade replace it in place.
