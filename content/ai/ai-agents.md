---
title: AI agents
tags:
  - ai
---

An **AI agent** is an [[large-language-models|LLM]] given **tools and a loop**, so it can take actions in the world instead of only producing text. The model decides *what to do next*, does it, sees the result, and repeats until the task is done.

## The loop
```
think → call a tool → observe the result → think again → ... → finish
```
The "tools" might be: search the web, run code, read and write files, call an API, query a database. Each turn, the model picks a tool and arguments; the system runs it and feeds the output back.

## Why it's a big deal
A plain LLM can *tell you* how to fix a bug. An agent can read your files, make the edit, run the tests, and check it worked — which is exactly what **Claude Code** did to build [[this-online-brain]]. Action, not just advice.

## Where it gets hard
> [!warning] Agents compound errors. One wrong step feeds the next, so a small mistake early can derail the whole run. They need good [[prompt-engineering]], guardrails, and often a human checkpoint on risky actions.

## Building blocks
- **Tool use / function calling** — the model emits a structured request to run a tool.
- **[[retrieval-augmented-generation|RAG]]** — a common tool: fetch relevant documents.
- **Memory** — notes or storage so the agent doesn't forget across steps.

My [[substack-bot]] is a simple agent-ish automation: decide content, then act (post it). [[claude]] and other frontier models are the engines that make real agents work.
