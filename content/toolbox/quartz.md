---
title: Quartz
tags:
  - tools
---

A free, open-source tool (by Jacky Zhao) that turns a folder of Markdown notes — like an [[obsidian|Obsidian]] vault — into a fast static website. It's what publishes **[[this-online-brain]]**.

## What it gives you
- Renders `[[wikilinks]]`, **backlinks**, and a live **graph view**.
- Full-text **search**, dark mode, and a clean reading layout.
- **Static output** — just HTML/CSS/JS, so it's cheap and fast to host (GitHub Pages, Netlify, etc.).

## How I run it
```bash
cd ~/brain
npx quartz build --serve   # local preview at localhost:8080
```
Config lives in `quartz.config.yaml` (note: **v5 uses YAML**, older guides show a `.ts` file). Content lives in `content/`.

## The pipeline
[[obsidian|Write]] in Obsidian → `quartz build` → static site → push with [[git]] → live online. The full story is in [[this-online-brain]].

> [!info] Setup gotcha I hit: a build error `Could not resolve ../../.quartz/plugins` means the generated plugin barrel is missing — `npx quartz plugin install` regenerates it.

Back to [[toolbox]].
