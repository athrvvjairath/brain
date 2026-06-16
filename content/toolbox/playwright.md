---
title: Playwright
tags:
  - tools
---

A library for **automating a real web browser** with code — clicking, typing, navigating, scraping — as if a person were driving it. Made by Microsoft, with a [[python|Python]] API (also JS and others).

## What it's for
- **Automation**: log in, fill forms, post content, download files — on sites with no API.
- **Testing**: drive your own web app and check it behaves.
- **Scraping**: pull data from pages that need a real browser to render.

## Where I use it
**[[substack-bot]]** drives the browser to post to Substack. It's the "act in the world" muscle of that project — the same idea as an [[ai-agents|AI agent]]'s tools, just hand-coded.

> [!warning] Browser automation is brittle: when a site changes its HTML, your selectors break (I learned this the hard way — see [[substack-bot]]). Where a real **API** exists, prefer it; it's far more stable than poking at a page.

Back to [[toolbox]]. Built with [[python]], versioned with [[git]].
