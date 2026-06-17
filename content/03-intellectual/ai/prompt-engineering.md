---
title: Prompt engineering
tags:
  - ai
---

**Writing inputs that get reliable, useful outputs from an [[large-language-models|LLM]].** Less mystical than it sounds — mostly it's just being clear, specific, and giving examples.

## What actually moves the needle
- **Be specific about the task, format, and audience.** "Summarise this in 3 bullet points for a beginner" beats "summarise this."
- **Give examples** (few-shot). Showing two or three input→output pairs often beats any amount of describing.
- **Let it think.** Asking the model to reason step by step before answering ("chain of thought") improves hard tasks a lot.
- **Assign a role and constraints.** "You are a careful editor. Don't change meaning." sets useful guardrails.
- **Iterate.** Treat the prompt like code: try, observe, refine.

## Why it works
You're not "programming" the model — you're steering a [[tokens-and-context-windows|context]] of next-token prediction toward the region you want. Better context, better predictions.

> [!tip] If output is bad, the prompt is usually underspecified, not the model dumb. Add the missing constraint.

This is the human-facing half of building with AI. The system-facing half is [[ai-agents]] and [[retrieval-augmented-generation]]. [[anthropic]] publishes detailed prompting guides for [[claude]] worth reading.
