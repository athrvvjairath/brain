---
title: This online brain
tags:
  - projects
---

The site you're reading. A public [[digital-gardening|digital garden]] built on [[quartz|Quartz]], fed from an [[obsidian|Obsidian]] vault. This note is its own build log.

## The stack
- **Write**: [[obsidian]] — the `content/` folder *is* the vault.
- **Publish**: [[quartz]] v5 — turns Markdown into this static site.
- **Version & deploy**: [[git]] + GitHub.

## Setup, start to finish
1. Cloned Quartz into `~/brain`.
2. Hit `command not found: npm` — **Node wasn't installed at all**. Fixed with Homebrew (`brew install node`). This was the *whole* original blocker.
3. `npm install`, then `npx quartz create -t obsidian -X new -l shortest` — obsidian template, empty content, Obsidian-style links.
4. Preview locally: `npx quartz build --serve` → `localhost:8080`.

## Gotchas I hit
> [!bug] Build failed with `Could not resolve ../../.quartz/plugins`. Cause: the init got interrupted before generating the plugin barrel. Fix: `npx quartz plugin install` regenerates it from the lockfile.

> [!info] **v5 ≠ old tutorials.** Config is now `quartz.config.yaml`, not `quartz.config.ts`. The `baseUrl` started as a placeholder (`example.com`) — must change it before deploying.

## Still to do
- Set `baseUrl` to the real domain.
- Deploy via GitHub Pages (`npx quartz sync` + the built-in Action).
- Keep writing. A garden is never "done" — that's the [[digital-gardening|point]].

The method behind the content: [[meta]]. The other build: [[substack-bot]].
