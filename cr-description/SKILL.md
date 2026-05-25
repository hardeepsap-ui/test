---
name: cr-description
description: Writes CR descriptions. Use when creating a CR,
  writing a CR, or when the user asks to summarize changes for a CR.
---

When writing a CR description:

1. Run `git diff main...HEAD` to see all changes
2. Write a description in this format:

## What
One sentence explaining what this CR does.

## Why
Brief context on why this change is needed.

## Changes
- Bullet points of specific changes made

# This skill was tested via feature/test-skill branch