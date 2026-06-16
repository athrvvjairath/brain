---
title: Large language models
tags:
  - ai
---

A **large language model (LLM)** is a neural network trained to predict the next [[tokens-and-context-windows|token]] in a sequence. Train that objective on a huge slice of text and the model has to learn grammar, facts, reasoning patterns, and style as *side effects* of getting good at prediction.

## The one-sentence version
It's autocomplete trained on the internet — but scaled so far that "just predict the next word" turns into something that can write code, summarise documents, and hold a conversation.

## How they're built
1. **Pretraining** — predict the next token over trillions of tokens of text. Slow, expensive, done once.
2. **Fine-tuning / alignment** — shape the raw model into a helpful assistant. [[anthropic]] uses [[constitutional-ai]] for this part.
3. **Inference** — what happens when you actually use it: your [[prompt-engineering|prompt]] goes in, tokens come out one at a time.

## What they're good and bad at
> [!success] Good at: language, summarising, drafting, translation, code, pattern-matching, explaining.
> [!failure] Bad at: knowing what's true (they *predict*, they don't *look up*), exact arithmetic, anything past their training cutoff, knowing what they don't know.

That last weakness — confident wrongness, "hallucination" — is why [[retrieval-augmented-generation]] and tool use exist: give the model real sources instead of trusting its memory.

The transformer architecture (2017, "Attention Is All You Need") made all of this practical. See [[claude]] for a specific family, [[ai-agents]] for what you build on top.
