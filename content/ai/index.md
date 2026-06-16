---
title: AI
tags:
  - moc
  - ai
---

Notes on large language models and the tools I build with them. This region overlaps with [[projects]] (things I've actually shipped) and [[business]] (my [[the-internal-assessment|IA]] is on [[anthropic|Anthropic]]).

## Foundations
- [[large-language-models]] — what an LLM actually is and isn't
- [[tokens-and-context-windows]] — how models read and how much they can hold
- [[prompt-engineering]] — getting useful output reliably

## The ecosystem
- [[claude]] — the model family I use most
- [[anthropic]] — the company behind Claude (and my IA subject)

## Building with them
- [[ai-agents]] — models that take actions, not just answer
- [[retrieval-augmented-generation]] — giving a model your own documents

## The mental model
An LLM is a very good *next-token predictor* ([[large-language-models]]) wrapped in tools. Everything else — agents, RAG, prompting — is plumbing to point that prediction at something useful. Keep that frame and the hype gets easier to read.

See my builds in [[projects]]: [[substack-bot]] uses an LLM for content; [[this-online-brain]] was set up with one.
