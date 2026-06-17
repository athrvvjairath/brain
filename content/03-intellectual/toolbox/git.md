---
title: Git
tags:
  - tools
---

A **version control system**: it records snapshots of your files over time, so you can see history, undo mistakes, and collaborate without overwriting each other. Created by Linus Torvalds (the Linux guy).

## The core idea
You work, then `commit` a snapshot with a message. Git keeps every commit, so you can always go back, compare, or branch off to try something risky without breaking the main version.

## The everyday commands
```bash
git status            # what's changed
git add .             # stage changes
git commit -m "..."   # save a snapshot
git push              # send to GitHub
```

## Why it matters here
- **GitHub** (a place to host git repos) is how [[this-online-brain]] gets **deployed**: push the notes, a build action turns them into the live site.
- It's the safety net for all my [[python|code]] and [[projects]] — nothing is ever truly lost.
- Quartz even has `npx quartz sync` to commit and push your notes for you (see [[quartz]]).

> [!tip] Commit small and often with honest messages. "fix login bug" beats "stuff". Future-you reads these like a diary of the project.

Back to [[toolbox]].
