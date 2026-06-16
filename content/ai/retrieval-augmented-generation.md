---
title: Retrieval-augmented generation
tags:
  - ai
---

**RAG** gives an [[large-language-models|LLM]] access to your own documents at answer-time, instead of relying on what it memorised during training. You *retrieve* relevant text and *augment* the prompt with it before the model *generates* a reply.

## Why you need it
LLMs have two limits RAG fixes:
1. **A training cutoff** — they don't know recent or private information.
2. **Hallucination** — asked about something they don't know, they often make it up confidently.

RAG hands the model the actual source, so it answers *from* your data rather than from fuzzy memory. You can even show citations.

## How it works
1. Chop your documents into chunks and store them (often as **embeddings** — vectors capturing meaning).
2. When a question comes in, find the chunks most similar to it.
3. Paste those chunks into the [[tokens-and-context-windows|context window]] alongside the question.
4. The model answers using them.

> [!info] This is, funnily enough, a digital brain for a machine — the same instinct as a [[zettelkasten]]: don't memorise everything, store it well and retrieve it on demand.

Related: [[ai-agents]] (retrieval as a tool), [[prompt-engineering]] (how you frame the retrieved context). Back to [[ai]].
