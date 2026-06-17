---
title: Claude
tags:
  - ai
---

**Claude** is the family of [[large-language-models|large language models]] built by [[anthropic|Anthropic]]. It's the model I use most — including to set up [[this-online-brain]]. The name is generally taken as a nod to **Claude Shannon**, father of information theory.

## The model tiers
Anthropic ships Claude in tiers that trade capability against speed and cost. The long-running naming:
- **Opus** — the most capable, for hard reasoning and long tasks.
- **Sonnet** — the balanced workhorse for most jobs.
- **Haiku** — the fast, cheap one for high-volume, simple tasks.
- **Fable** — a newer addition to the family.

> [!info] Model versions move fast. As of writing, the current line includes Opus 4.8, Sonnet 4.6, Haiku 4.5, and Fable 5 — but always check Anthropic's docs for the live list and exact context limits rather than trusting a note. (See [[meta]] on why I date my claims.)

## What it's good at
Long [[tokens-and-context-windows|context]], coding, careful writing and analysis, following instructions, and **tool use** — which is what makes [[ai-agents|agents]] like Claude Code possible.

## How you reach it
- **claude.ai** — the chat app.
- **The API** — for building things into your own software (how [[substack-bot]] could generate content).
- **Claude Code** — an agent that works in your terminal and edited the files in this very brain.

It's trained to be helpful, harmless, and honest using [[constitutional-ai]]. The company and its strategy are in [[anthropic]] — which is also my [[the-internal-assessment|IA]] subject.
