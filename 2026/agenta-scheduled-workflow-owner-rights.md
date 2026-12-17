# Agenta: a workspace member could act with an automation owner's rights

**Project:** [Agenta](https://github.com/Agenta-AI/agenta) (`Agenta-AI/agenta`), an open-source workspace where teams build agents, workflows and automations
**Advisories:**
- [GHSA-hqpf-3469-47c8](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-hqpf-3469-47c8), High, CVSS 3.1 7.5 (`AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H`), CWE-269, CWE-522. Affected: up to and including 0.133.1. Fixed in 0.133.2.
- [GHSA-56p2-v837-6fpq](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-56p2-v837-6fpq), Moderate, CVSS 3.1 6.8 (`AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:N`), CWE-269. Affected: 0.105.0 through 0.133.4. Fixed in [0.133.5](https://github.com/Agenta-AI/agenta/releases/tag/v0.133.5).

**CVE:** none assigned yet
**Credit:** reporter credit on both advisories

**If you self-host Agenta and use automations (schedules, event triggers or wake-ups), upgrade to 0.133.5 or later.**

## Background

In Agenta, an automation (a schedule, an event trigger or a wake-up) runs a workflow with the rights of the person behind it. That's fine when only that person can change what runs. It becomes a problem when a member with fewer rights can edit the workflow.

Both advisories come from that same gap: an automation kept running with one person's rights while another member could change the workflow it ran. The first was through the workflow's URL. The second, which remained after the first fix, was through the workflow itself. The second advisory also covers the admin key in the local code runner.

## Part 1: the creator's token went to the workflow's URL (GHSA-hqpf-3469-47c8)

When a scheduled workflow ran, Agenta signed a `Secret` token for the user who created the schedule and sent it in the `Authorization` header to the workflow revision's URL. Any member who could edit that workflow could change the URL to a server of their own.

The token carried no audience, and the API accepted such tokens on every route. So the member could receive the creator's token on every scheduled run and act as that user until it expired, 15 minutes later. If the creator was an Owner, that included transferring the organization to themselves.

Fixed in 0.133.2.

## Part 2: a member's change still ran with the owner's rights (GHSA-56p2-v837-6fpq)

After another member changed an automation's workflow, the next run still used the owner's rights. So a member who could edit the workflow could run their own code with the owner's rights.

With the default local code runner, code that members write runs inside the services container and can read its environment. In 0.133.4 and earlier, that environment included the admin key `AGENTA_AUTH_KEY`. Agenta treats code on the local runner as trusted, and recommends the Daytona runner if people you don't fully trust can write evaluators or code workflows.

**Fix (0.133.5):** an automation pauses if someone other than its owner made the last change to its workflow. The owner checks the revision history, then switches it back on. If another member saves the automation instead, it runs with that member's rights from then on. Wake-ups set before the upgrade on such agents don't run. The services container also no longer receives the admin key.

## What to do

- **Upgrade to 0.133.5 or later.** Read the [release notes](https://github.com/Agenta-AI/agenta/releases/tag/v0.133.5) first: you need to set `SUPERTOKENS_API_KEY` (Docker Compose) or `supertokens.apiKey` (Helm) before upgrading or it won't start, and Compose users need that release's Compose files, not just the new images.
- After upgrading, look at automations that run workflows other members can edit, and check recent changes to those workflows. Some may be paused waiting for their owner.
- If you can't upgrade straight away: pause automations whose owner has more rights than the members who can edit the workflow, give edit rights on those workflows only to people you trust, and review schedules on workflows that point to external URLs.
- If people you don't fully trust can write evaluators or code workflows, use the Daytona runner.

## Timeline

| Date | What happened |
|---|---|
| 1 Dec 2026 | Reported privately through a GitHub security advisory (GHSA-hqpf-3469-47c8) |
| 16 Dec 2026 | Second advisory opened (GHSA-56p2-v837-6fpq) |
| 17 Dec 2026 | 0.133.5 released; both advisories published with credit |

Thank you, Mahmoud and the Agenta team, for the fixes and the clear advisories.

## Check your own code for this

This pattern shows up in any system where a job runs on behalf of one person but someone else can change what the job does.

- **Whoever changes the job should own its rights.** If someone other than the owner edits anything the job runs (its target, its code, its config), run it as the editor or stop it until the owner approves.
- **Give tokens an audience.** A token every route accepts is worth stealing wherever it ends up. Scope run tokens to the few routes a run needs.
- **Don't send credentials to user-chosen URLs.** If a user can set where a request goes, assume the credential on it goes to them.
- **User code on your own runner is still user code.** Running it on an internal service doesn't make it trusted.
- **Keep admin secrets out of processes that run user code.** If user code can read the environment, it can read the keys in it.
