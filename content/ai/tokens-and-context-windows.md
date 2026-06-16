---
title: Tokens and context windows
tags:
  - ai
---

Two ideas you need to use [[large-language-models|LLMs]] well.

## Tokens
Models don't read words or letters — they read **tokens**, chunks of text that are often a word or part of a word. Roughly, **1 token ≈ 4 characters ≈ ¾ of a word** in English. "Tokenisation" is just how text gets cut into those chunks.

Everything is priced and measured in tokens: input tokens (your prompt) and output tokens (the reply) usually cost different amounts.

## Context window
The **context window** is the maximum number of tokens a model can consider at once — prompt + conversation + reply, all of it. Think of it as the model's working memory. Modern models hold very large windows (hundreds of thousands of tokens), enough for whole books or codebases.

> [!warning] Two consequences:
> - Past the window, the model literally cannot see earlier text — long chats silently "forget" the start.
> - Models can lose track of details buried in the *middle* of a huge context ("lost in the middle"). Put the important stuff near the start or end.

## Why this matters
- It's why [[retrieval-augmented-generation]] exists: you can't paste your entire knowledge base every time, so you fetch only the relevant bits.
- It's a core lever in [[prompt-engineering]]: spend your tokens on what matters.

See [[claude]] for one family's actual limits, and [[anthropic]]'s docs for the real numbers (they change often — verify before quoting).
