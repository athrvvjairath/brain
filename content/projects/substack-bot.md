---
title: Substack bot
tags:
  - projects
---

An automation that posts to my Substack on a schedule, so publishing happens without me babysitting it. A build log of what worked and (mostly) what didn't.

## The idea
Generate a short piece of content, then publish it automatically — turning "I should post" into a thing that just happens.

## The evolution (and the lessons)
> [!bug] **v1 — browser automation.** Drove the site with [[playwright]], clicking through the editor. It worked until Substack's HTML changed and every selector broke. Lesson: UI automation is brittle (see [[playwright]]).

> [!bug] **v2 — the rebuild.** Started over after the selector failures. Hunted for the *real* network endpoints the site calls and posted directly over **HTTP** instead of clicking a browser — far more stable. Also had to get past Cloudflare protection to do it.

The throughline: **where a real API exists, use it.** Poking at a rendered page is a last resort, not a first one.

## The stack
- [[python]] for the logic and HTTP calls.
- An LLM for drafting content.
- [[git]] + scheduled automation to run it hands-off.

## What it taught me
This is a tiny [[ai-agents|agent]]: decide what to post, then act. The hard part was never the "decide" — it was making the "act" reliable against a site that doesn't want to be automated.

Compare with the calmer build: [[this-online-brain]]. Back to [[projects]].
