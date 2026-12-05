---
name: review-pr
description: review a pull request
disable-model-invocation: true
---

# Review PR

target_pr = $ARGUMENTS

Use the given PR.
If none is given, use the current branch's PR.

Run these checks in parallel:

1. Check code quality and style.
2. Check test coverage.
3. Check docs.
4. Find bugs and security issues.

Summarize findings and suggest fixes.
