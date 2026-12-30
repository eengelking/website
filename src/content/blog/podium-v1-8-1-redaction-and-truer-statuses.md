---
title: "Podium v1.8.1: Tighter Redaction and a Truer Wall"
description: "A security patch for Podium. Both reporters miss fewer secrets, a background build no longer shows as done, and memories render as Markdown. Update your server and your reporters."
date: 2026-12-29
tags: ["ai", "claude-code", "opencode", "podium", "open-source", "security"]
draft: false
---

Picture a subagent that starts a long build in a shell and then ends its turn. In Podium v1.8.0, its row could read done while the build was still running, and you might move on to the next step with nothing built yet. In v1.8.1, the row stays running and reads "waiting on shell" until the build ends.

That's one of the fixes in this patch release. The bigger reason to update is a security advisory about secrets the reporter could miss.

<div class="tldr">
  <p class="tldr-label">TL;DR</p>
  <ul>
    <li>Both reporters miss fewer secrets. Update the server and the reporter, because the advisory is about the reporter.</li>
    <li>A subagent or fork with its own shell or monitor still running no longer shows as done.</li>
    <li>Memories are drawn as Markdown, and messages you send from Podium are no longer cut at 300 characters in Activity.</li>
  </ul>
</div>

## Please update now

The Podium Reporter is the part that removes secrets before anything is sent to your Podium server, and there were line shapes where it missed them. It's published as [GHSA-cm7x-wwvq-7fg5](https://github.com/eengelking/podium/security/advisories/GHSA-cm7x-wwvq-7fg5), medium severity, affecting versions before 1.8.1. Claude Code and OpenCode share that code, so both are affected.

Two related changes come with it:

- Recognized secrets in a message, answer or plan feedback that you send from Podium now show as `[redacted]` in Activity, both in the live feed and in stored history. The session still receives what you typed.
- A mistyped `PODIUM_DB` could print the database password. It no longer does.

The secret check is pattern based, so it won't catch every secret. Treat it as a safety net and keep secrets out of your prompts where you can.

## What the wall shows correctly now

- The "waiting on shell" fix covers Claude Code and OpenCode, and a subagent starting up no longer clears its parent's waiting state.
- The context bar on a Claude Code session now counts against the window Claude Code compacts at, not the model's maximum, so it agrees with Claude Code's own meter.
- On Claude Code, a permission prompt you answer from the console after a longer server outage now takes.

## Memories and messages

A memory's text is now drawn as Markdown, with tables, code, links, quotes and headings. At phone width, each table row becomes a card.

Activity also keeps the whole text of what you sent from Podium instead of cutting it at 300 characters.

Chat `@` mentions are stricter. A mistyped address could reach an agent you didn't name, or every agent, and now it's refused or shown as not delivered. One habit to pick up: if the text after a name has its own `@`, put a comma after the name, as in `@Tester, run ssh admin@db-1`.

## Everything else

- When an Admin reads something of yours again, or reads it after it changed, you're told again.
- The `/podium config` window in Claude Code now says which keys work.
- Reports and My usage handle midnight correctly.
- Chat keeps up while an Admin reads a conversation.
- OpenCode shows fresh server details in `/podium`, keeps request toasts and no longer names new sessions with a generated slug.
- The atlas is current and works on a phone.
- Dependencies are updated, including three Dependabot alerts on the docs site.

## Upgrading

**Update both the server and the reporter.** Updating only the server leaves the gap in the advisory open.

Back up your database first, as with any upgrade. It gets one new column at the first start. If `podiumctl` runs your MariaDB, it also moves to 11.4.14 at its next start.

For the server, pull the new release, then run `podiumctl build` and `podiumctl restart`.

For Claude Code, run this in a shell, then `/reload-plugins` in each running session:

```sh
claude plugin marketplace update eengelking-marketplace && claude plugin update podium-reporter@eengelking-marketplace
```

For an OpenCode reporter installed from Git:

```sh
opencode plugin update
opencode service restart
```

If you installed from the zip, or you run a plain Node server, the [user guide on updating](https://podium.engelking.dev) covers those too. The [v1.8.1 release page](https://github.com/eengelking/podium/releases/tag/v1.8.1) has the full changelog, and if something doesn't work on your setup, open an issue.

<div class="summary">
  <p class="summary-label">Key Takeaways</p>
  <ul>
    <li>Update the server and every reporter. The advisory is about the reporter.</li>
    <li>A background shell or monitor now keeps its subagent's row running until the work ends.</li>
    <li>Redaction is better, and it's still pattern based, so don't count on it to catch everything.</li>
  </ul>
</div>
