---
title: Constitutional AI
tags:
  - ai
---

**Constitutional AI (CAI)** is [[anthropic|Anthropic's]] method for training a model to be helpful and harmless using an explicit set of written principles — a "constitution" — instead of relying only on humans to label every harmful output.

## The problem it solves
The standard way to align a model is **RLHF** (reinforcement learning from human feedback): humans rate outputs, the model learns to produce highly-rated ones. But having humans review huge volumes of harmful content is slow, costly, and grim.

## The trick
CAI has the model help supervise *itself*:
1. The model generates a response.
2. It **critiques its own response** against the constitution's principles (e.g. "is this harmful or deceptive?").
3. It **revises** the response to better follow those principles.
4. That self-revision becomes training data — so a model learns from AI feedback (RLAIF), guided by stated rules, with far less human labelling.

## Why it matters
It makes the values **explicit and auditable** — you can read the principles — rather than buried implicitly in millions of human ratings. It's a concrete example of [[anthropic]]'s safety-first pitch and is what shapes how [[claude]] behaves.

Back to [[ai]]. Related: [[large-language-models]] (the alignment stage).
