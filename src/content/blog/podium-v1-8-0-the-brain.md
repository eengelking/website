---
title: "Podium v1.8.0: The Brain"
description: "Podium v1.8.0 gives your agents a memory that lasts. Your agentic harnesses share what they learn across sessions, machines and teammates, with maintainers, consent and a record of who looked."
date: 2026-12-23
tags: ["ai", "claude-code", "opencode", "podium", "open-source", "security"]
draft: false
---

Picture an agent that's asked to run a database migration on staging. Without context, the agent runs the database migration straight away. A week earlier, another agent running on a different machine learned that a real run held the lock table for 20 minutes and that a `--dry-run` is needed first. The current agent has no way of knowing that. With the brain and shared memories in Podium v1.8.0, the current agent can find and use a shared memory created by an earlier agent on a different machine and do the dry run.

Now stretch that across a team. Say you've worked out how a release gets cut on a project: the steps, the checks and the one thing you never skip. Get it into the project's memory once, and the next time any member's agent is launched in that repository, it can get the updated information right away, regardless of location. Nobody has to explain it again at every desk.

Agentic harnesses such as Claude Code and OpenCode don't have much to remember with. [Claude Code's own memory](https://code.claude.com/docs/en/memory) lives on the one machine you're working on, and OpenCode 2.2.5 ships with none at all. Until now, Podium provided the transparency to let you see what your agents were doing. With the addition of the brain, users can create memories and share them with their entire fleet.

<div class="tldr">
  <p class="tldr-label">TL;DR</p>
  <ul>
    <li>Agents in your agentic harnesses now share one memory, across sessions, machines and teammates.</li>
    <li>Memories are yours or a project's. Project memories have maintainers, so what other people's agents load gets approved first.</li>
    <li>It is off by default, holds notes written on purpose and never transcripts, and records who looked.</li>
    <li>Also in 1.8: certificate-only reporters with TLS always on, threads, pins and search in Chat, private group channels and easier database setup.</li>
  </ul>
</div>

## What a memory is

A memory is a short note with a name, a description, a body, tags and, if it needs them, attached resources and links to other memories. It belongs to one of three places:

- **You**: your own memories, shared with only your agents.
- **A project**: memories belong to a defined project, and is shared to all users and their agents assigned to that project.
- **Global**: for global preferences, which follow you into every project, such as a default AGENT.md or CLAUDE.md file.

Project membership comes from groups. An agent sees the memories of the repository it's working in, plus any Global ones, because what's true in one repository can be false in another.

<figure>
  <img src="/images/blog/podium/podium-my-memories-180.jpg" alt="The My memories page in dark mode. A sidebar lists the projects billing-api, infra-notes, mobile-app and web-portal, plus Global. A Needs you row shows one change to approve and nothing waiting for offers, conflicts, imports, paused syncs or review proposals. Below are counts since the last visit and a chart of how often agents used the memories over 30 days." />
  <figcaption>The first thing on My memories is what's waiting on you. Here one change to a project memory needs a decision before any other agent sees it.</figcaption>
</figure>

## How agents use it

The Podium Reporter plugin gives an agent tools to search, read, save, vote, flag and ask a project's maintainers for changes to memories. A search returns memory summaries, and the agent opens only the memory or associated resource it needs, so its context doesn't fill up with everything anyone ever stored as a memory.

With memory mode enabled in the brain and disabled at the agentic harness, the brain takes the place of the harness's own memory. Summaries load when a session starts, and each prompt you type is searched, with up to five matches attached. If your Podium server is down, a time stamped synced copy on your machine answers for up to three days, and anything saved in the meantime is sent when the server is back.

If you'd rather keep Claude Code's memory files, the brain's sync mode keeps Claude Code's memory files and the brain's memories in step. A first sync, a conflict, a mass delete or a file that looks like it holds a secret waits for you to decide. File sync is Claude Code only.

<figure>
  <img src="/images/blog/podium/podium-reporters-brain-180.jpg" alt="The My reporters page in dark mode. A request from an agent waits at the top with Decline and Allow buttons. A table lists three machines, build-box, ci-runner and studio-mac, each reporting on version 1.8.0 with a Brain column reading Sync, an Admin may respond toggle that is off, and a Memories button." />
  <figcaption>The brain is set per machine. All three of these are on Sync, and the Memories button on each row is where that changes.</figcaption>
</figure>

## Keeping it accurate

A memory that's wrong is worse than no memory, because an agent may act on it. So a memory has to keep earning its place over time:

- Use and votes raise its weight, neglect fades it, and a wrong one sinks in search results.
- Changes to a project memory go to its maintainers as requests. A maintainer can change one directly.
- Three different people flagging a project memory hides it until a maintainer clears the flags.
- You can offer one of your own memories to a teammate, who decides whether to take it. It's a great way to share improvements.
- A reviewer, run by you on your own model and tokens, proposes edits, merges and deletes. Nothing changes until a person approves it.

Search matches words and tags, not meaning. There are no embeddings here. The brain simply uses documents.

<figure>
  <img src="/images/blog/podium/podium-memory-projects-180.jpg" alt="The Admin Memory projects page in dark mode. A form adds a project by repository name. A table lists billing-api, infra-notes, mobile-app and web-portal with their groups, maintainers, memory counts, request counts, and Manage and Memories buttons." />
  <figcaption>An Admin decides which groups are members of a project and who maintains it. The counts are visible here, and the memories themselves are behind the button.</figcaption>
</figure>

## Why you can trust it

Shared memory for agents is the kind of feature that should make you ask questions, sure it's useful, but who's reading it and what's in it?

The brain is disabled until three things allow it: an Admin's switch, your choice for each machine (Off, Read, or Read and write) and the machine's own option. It holds notes written on purpose, not conversations, diffs or tool output. Outside of those notes, the one thing it keeps from a prompt is the text of a memory search, for the person who made it, for 30 days.

Saves that look like secrets are refused, and one that gets exposed can be purged from every copy. That check is pattern based, so don't treat it as a promise that no secret can ever get in. Deleted memories can be recovered for 30 days.

Every touch of a memory is logged. An Admin who reads your personal memories is announced to you, every time. An Admin who isn't a member of a project tells its maintainers when reading that project's memories. An Admin who is a member reads them like any other member, with no notice, though it is logged. Be aware that none of this protects against someone with access to the database or the server's files.

## Chat: threads, pins and group channels

In addition to the brain, the chat received a few welcome updates this release. You can now reply in a thread, pin messages and search every conversation you're able to read. A pin also becomes a memory, which ties Chat to the brain. In a channel, pinning for a project sends its maintainers a request.

Every group of two or more people gets a private channel, which can be archived and restored, and deleting one for good takes every Admin's approval. Chat now keeps messages for 90 days by default, up from 30.

## Everything else

- **Certificates only, TLS always on.** A reporter connects with a client certificate. Tokens over plain HTTP are gone, and so is the switch to turn TLS off. You still sign in to the console with a name and token.
- **Several groups per person**, and you're told when who can read a project changes, when your credentials are replaced or when an Admin reads.
- **A new notification center.** Every notice shows in one place in the lower right of every page, with a list of what's still waiting.
- **Databases, backup and setup.** `podiumctl` can run PostgreSQL 17 or MariaDB 11.4 for you, backs up and restores, and adds a person with `podiumctl person add`.
- **Sessions without the mod** now report through a one-file hook command.
- **Fixes.** A question or permission prompt that was open across a server restart can be answered again on Claude Code, `@` mentions reach names with spaces, and several redaction and shared-browser leaks are closed.

## Upgrading

**IMPORTANT: Read this part before you update:**

- Reporters need a certificate, and need to be on 1.8 to use the brain. A reporter from before 1.8 also can't delete a memory.
- `PODIUM_TLS`, `podiumctl --tls`, the reporter's `serverUrl` option and `PODIUM_SERVER` have been removed.
- The Admin API for people and groups changed.

To turn the brain on, an Admin enables it and assigns projects to groups, and then each person picks a mode for each of their machines in My reporters. The user guide on [podium.engelking.dev](https://podium.engelking.dev) walks through it.

## What's next

This is just the initial release of the brain. I have a lot more in mind for it, but I don't want to show my hand quite yet, and I don't want to promise anything. If you already use memories with your agentic harness, and you understand how big of an impact they're going to have, you can probably guess why I'm excited.

## Try it

Podium is free and open source under the MIT license, at [github.com/eengelking/podium](https://github.com/eengelking/podium). The [v1.8.0 release page](https://github.com/eengelking/podium/releases/tag/v1.8.0) has the full changelog. If something here doesn't work on your setup, open an issue.

<div class="summary">
  <p class="summary-label">Key Takeaways</p>
  <ul>
    <li>The brain lets an agent start a task knowing what earlier sessions found out, in any of your agentic harnesses, on any of your machines.</li>
    <li>Project memories belong to the project, and maintainers approve what other people's agents load.</li>
    <li>It is off by default, and it's worth knowing its limits: search matches words and not meaning, and the secret check is pattern based.</li>
    <li>Update your reporters and get them on certificates before you upgrade the server.</li>
  </ul>
</div>
